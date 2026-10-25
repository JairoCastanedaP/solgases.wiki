# Calidad y despliegue: cómo se construyó, validó y desplegó SOLGASES

> **En esta página:** cómo una API para una empresa de seguridad industrial llegó desde un `CLAUDE.md` con reglas de trabajo hasta un pipeline de Jenkins que despliega en WebLogic. Se explica qué se decidió, cómo se comprobó y qué evidencia falta todavía. Cada dato indica su alcance y su fuente.

SOLGASES es una empresa de seguridad industrial de Sogamoso (Boyacá, Colombia). El **MVP 1** es una API REST (Java 21, Spring Boot 3.5, MySQL) para gestionar catálogo, inventario, usuarios, roles y permisos. Se desarrolló como proyecto final de un curso de desarrollo de software asistido por IA. Una persona tomó las decisiones y la IA se usó como herramienta de implementación y análisis dentro de reglas escritas.

**Quien lea esta página podrá comprobar:**

- que la arquitectura limpia no solo se declara: una suite ArchUnit la verifica en cada build;
- que la seguridad tiene pruebas concretas para 401, 403, tokens manipulados y expirados;
- que el pipeline compila, prueba, mide, analiza y despliega sin intervención manual;
- qué se puede afirmar sobre el uso de IA con evidencia del repositorio, y qué no.

---

## 1. La arquitectura en un minuto

**Decisión.** Separar reglas de negocio, casos de uso y detalles técnicos en tres módulos Maven ([ADR-0001](https://github.com/JairoCastanedaP/solgases/blob/develop/docs/adr/0001-modularidad-clean-architecture.md)).

```mermaid
flowchart LR
  I[infrastructure<br/>REST, JPA, seguridad, configuración] --> A[application<br/>casos de uso y puertos]
  A --> D[domain<br/>modelo y reglas]
  I --> D
```

| Módulo | Responsabilidad |
|---|---|
| `domain` | Modelo y reglas de negocio, sin Spring ni JPA |
| `application` | Casos de uso, puertos de entrada/salida, DTO y frontera transaccional |
| `infrastructure` | API REST, persistencia JPA, seguridad, configuración y adaptadores |

Otras decisiones registradas como ADR:

| ADR | Decisión |
|---|---|
| [0002](https://github.com/JairoCastanedaP/solgases/blob/develop/docs/adr/0002-mysql-y-datasource-jndi.md) | MySQL; en WebLogic la aplicación usa el DataSource JNDI `jdbc/solgases` y las credenciales no van en el WAR |
| [0003](https://github.com/JairoCastanedaP/solgases/blob/develop/docs/adr/0003-jwt-argon2id.md) | JWT HS256 de 15 minutos, sin refresh token, permisos consultados en cada petición y contraseñas con Argon2id |
| [0004](https://github.com/JairoCastanedaP/solgases/blob/develop/docs/adr/0004-jenkins-sonarqube-weblogic.md) | Jenkins + SonarQube y despliegue a WebLogic por SSH/WLST |
| [0005](https://github.com/JairoCastanedaP/solgases/blob/develop/docs/adr/0005-java-21-en-webLogic.md) | Java 21 como versión actual, compatible con el despliegue en WebLogic 15.1.1 |
| [0006](https://github.com/JairoCastanedaP/solgases/blob/develop/docs/adr/0006-limites-arquitectonicos-automatizados.md) | Verificar los límites entre capas con ArchUnit |

El detalle está en [`architecture.md`](https://github.com/JairoCastanedaP/solgases/blob/develop/docs/architecture.md), con diagramas de contexto y de secuencia en Mermaid, y en [`data-model.md`](https://github.com/JairoCastanedaP/solgases/blob/develop/docs/data-model.md).

### Contexto e infraestructura

Diagrama tomado de [`architecture.md`](https://github.com/JairoCastanedaP/solgases/blob/develop/docs/architecture.md), sección “Contexto”:

```mermaid
flowchart LR
    Client[Cliente REST / Swagger] -->|HTTP| WL[WebLogic 15.1.1\nContexto /infrastructure]
    WL --> App[Aplicación SOLGASES\nWAR / Spring Boot]
    App --> DB[(MySQL 8.4\nDataSource JNDI jdbc/solgases)]
    Jenkins[Jenkins] -->|Checkout Git| Repo[GitHub: solgases]
    Jenkins -->|Maven: compile, tests, package| Repo
    Jenkins -->|Análisis| Sonar[SonarQube Community]
    Jenkins -->|SSH + WLST: despliegue WAR| WL
```

El diagrama tiene dos recorridos:

- **Ejecución.** Un cliente REST o Swagger UI llama por HTTP a WebLogic 15.1.1, que publica la aplicación bajo el contexto `/infrastructure`. La aplicación SOLGASES (un WAR de Spring Boot) atiende la petición y lee o escribe en MySQL 8.4 a través del DataSource JNDI `jdbc/solgases`, configurado en el servidor. Así, las credenciales de la base de datos no viajan dentro del WAR.
- **Entrega.** Jenkins obtiene el código del repositorio `solgases` en GitHub y lo compila, prueba y empaqueta con Maven. Después envía el análisis a SonarQube Community y despliega el WAR en WebLogic por SSH y WLST.

---

## 2. Cuatro decisiones con historia

### 2.1 De “las capas se respetan” a “el build falla si no se respetan”

- **Problema.** ADR-0006 registra que la arquitectura definía dependencias hacia el dominio, pero *“no se encontró ArchUnit ni otra suite que verifique automáticamente todas las reglas internas”*. Los POM impiden algunas dependencias, pero no detectan una clase ubicada en el paquete equivocado.
- **Solución.** Se crearon cuatro reglas en [`CleanArchitectureTest.java`](https://github.com/JairoCastanedaP/solgases/blob/develop/infrastructure/src/test/java/com/solgases/infrastructure/architecture/CleanArchitectureTest.java) (commit `867ab47`, 21-oct-2026). Por ejemplo, `domain` solo puede depender de sí mismo y de `java.*`; `application` no puede depender de `infrastructure`.
- **Verificación.** Las reglas se ejecutan en `mvn -B test`, es decir, en la etapa *Tests* de Jenkins. El equipo confirma que las pruebas ArchUnit fueron exitosas.
- **Aprendizaje.** La excepción también queda escrita: `application` usa `spring-tx` (`@Transactional`) y ADR-0006 lo registra como excepción aceptada, no como un descuido.

### 2.2 Seguridad que se puede demostrar

- **Decisión.** Usar JWT sin estado, rechazar por defecto y consultar los permisos vigentes en cada petición. Así, desactivar un usuario o cambiar sus permisos surte efecto en la siguiente petición, sin esperar a que expire el token (ADR-0003).
- **Verificación.** [`SecurityIntegrationTest`](https://github.com/JairoCastanedaP/solgases/blob/develop/infrastructure/src/test/java/com/solgases/infrastructure/security/SecurityIntegrationTest.java) incluye, entre otros, estos casos:
  - `anonymousRequestsAreRejectedWith401ProblemDetail`
  - `authenticatedUserWithoutPermissionsIsDenied` (403)
  - `permissionChangesAndDeactivationApplyToTheNextRequest`
  - `malformedTamperedForeignAndUnsignedTokensAreRejected` y `expiredTokenIsRejected`
  - `storedCredentialIsAnArgon2idHashWithTheMinimumCost`
  - `secretsNeverAppearInResponsesOrLogs`
- **Prueba manual registrada** (`mvp1.md`, 08-oct-2026): un usuario de prueba con rol `VIEWER` obtuvo 200 en categorías y productos, y 403 en usuarios y roles.
- **Hotspot de CSRF.** SonarQube marcó la desactivación de CSRF (`java:S4502`). En vez de silenciarlo, `architecture.md` explica por qué no aplica: la API no usa sesión, cookies ni autenticación Basic o por formulario, y el token solo se lee de la cabecera `Authorization: Bearer`. También indica cuándo habría que reactivarlo.

### 2.3 Del WAR local a WebLogic

- **Problema.** El destino elegido es Oracle WebLogic 15.1.1 (Jakarta EE 9.1). Por eso el proyecto adoptó Java 21 y Spring Boot 3.5.16 empaquetados como WAR (commit `da4367a`, 20-oct-2026).
- **Solución.** Jenkins copia el WAR por SSH, con verificación estricta del host. Después, un script WLST ([`weblogic_deploy.py`](https://github.com/JairoCastanedaP/solgases/blob/develop/deployment/weblogic_deploy.py)) hace *deploy* o *redeploy* y falla si el estado no es `completed`. Las credenciales de WLST, el `JWT_SECRET` y las credenciales de la base de datos están fuera del repositorio y del artefacto.
- **Verificación.** Según [`DevOps.md`](https://github.com/JairoCastanedaP/solgases/blob/develop/docs/DevOps.md), Swagger UI y `/v3/api-docs` respondieron HTTP 200 bajo `/infrastructure`.
- **Aprendizaje.** `DevOps.md` registra los problemas reales que hubo que corregir para que el despliegue quedara en verde: la carga de `JWT_SECRET` en el dominio y la llave SSH. También aclara que *“una UI Swagger accesible no demuestra por sí sola que DB y todas las operaciones funcionen”*.

### 2.4 Discrepancias que se registran en lugar de esconderse

| Tema | Implementación | Guía de evaluación | Estado |
|---|---|---|---|
| Hash de contraseñas | Argon2id (ADR-0003, `mvp1.md`) | Menciona BCrypt | **Pendiente de confirmar con el instructor.** No se ha cambiado el diseño |
| Versión de Java | Java 21 (ADR-0005) | Menciona Java 25 | Pendiente de confirmar; no se migra sin validar WebLogic |

---

## 3. El pipeline: de un commit a WebLogic

Implementado en el [`Jenkinsfile`](https://github.com/JairoCastanedaP/solgases/blob/develop/Jenkinsfile) (job `solgases-ci`, rama `develop`):

```mermaid
flowchart LR
  C[Checkout] --> B[Compile] --> T[Tests<br/>incluye ArchUnit] --> P[Package and coverage<br/>WAR + JaCoCo] --> S[SonarQube analysis] --> Q[Quality Gate] --> W[Deploy to WebLogic<br/>SSH + WLST]
```

El historial de commits muestra cómo se construyó el pipeline en pasos pequeños, del 20 al 21 de octubre de 2026:

| Commit | Paso |
|---|---|
| `3dec2f4` | Pipeline inicial de verificación con Maven |
| `1f4a4db` | Etapas visibles en Jenkins |
| `62f1425` | Análisis SonarQube y Quality Gate |
| `7d3601e` | Despliegue a WebLogic |

**Resultado confirmado por el equipo:** el build **#12** de Jenkins terminó en verde y completó todas las etapas, incluido el despliegue a WebLogic.

> **Nota de diseño.** El Quality Gate está configurado como **no bloqueante**: si no es `OK`, el build queda `UNSTABLE`, pero el despliegue continúa (ADR-0004). Es una decisión documentada del laboratorio, no una política de liberación.

---

## 4. Evidencia de calidad, con su alcance exacto

| Evidencia | Valor | Alcance y fuente |
|---|---|---|
| Quality Gate de SonarQube | **Passed** | Captura confirmada por el equipo |
| Issues nuevos | **0** | Solo **New Code**, no todo el proyecto |
| Issues aceptados | **1** | Solo **New Code** |
| Cobertura | **93.1 %** sobre **431 líneas nuevas** | Solo **New Code** |
| Duplicaciones | **0.0 %** | Solo **New Code** |
| Security hotspots | **0** | Solo **New Code** |
| Cobertura JaCoCo `domain` | **91.7 %** | **Medición anterior**, de distinto alcance; reportada por el equipo |
| Cobertura JaCoCo `application` | **99.1 %** | **Medición anterior**, de distinto alcance; reportada por el equipo |
| Reglas ArchUnit | Exitosas | Etapa *Tests* del pipeline |

**Cómo leer esta tabla:**

- Las métricas de Sonar corresponden a **New Code**. No describen el código completo (*Overall Code*), y esta página no afirma que el proyecto tenga cero issues.
- Las cifras de JaCoCo son de otra medición y no se suman ni se comparan con el 93.1 % de Sonar. La propia `architecture.md` pide reproducirlas con el reporte del build antes de presentarlas como métrica vigente.
- Hay un contexto histórico útil. `DevOps.md` documenta análisis anteriores con Quality Gate **ERROR** (31 incidencias nuevas). El 22-oct-2026 se registraron los commits `068ada3`, `4fd58eb` y `16b1d51` para corregir hallazgos de Sonar. Uno de ellos hace que los comandos de credenciales comparen la contraseña (`char[]`) por contenido y agrega `CredentialCommandEqualityTest`. La captura del build #12 muestra Passed, pero el repositorio no documenta una relación causal entre esos commits y ese resultado.

### Riesgos abiertos que no ocultamos

- **Dependencias.** `mvp1.md` registra que OWASP Dependency-Check sigue en `BUILD FAILURE`: 23 identificadores de Spring, 7 de ellos con CVSS ≥ 9, sin corrección OSS compatible con Spring Boot 3.5 y WebLogic 15.1.1. La decisión está pendiente: soporte comercial, aceptación formal del riesgo o cambio de stack. El documento lo dice sin rodeos: *“El proyecto no puede considerarse libre de vulnerabilidades”*. Este análisis no forma parte del `Jenkinsfile`.
- **Alcance del Checkpoint 8.** Siguen pendientes la imagen Docker, el registro de artefactos, los smoke tests automatizados, el rollback y la política de bloqueo del Quality Gate.
- **Entorno.** Es un laboratorio con una sola VM, HTTP/T3 en una red privada y sin TLS. `DevOps.md` aclara que *“no equivale a certificación de producción”*.

---

## 5. IA en el ciclo de desarrollo

La guía del curso lo resume así: *“La IA acelera tu trabajo; tú respondes por cada decisión.”* Esta sección separa lo que el repositorio demuestra de lo que todavía no está documentado.

### 5.1 Hechos comprobables en el repositorio

**Reglas antes que código.** `CLAUDE.md` se versionó el 19-sep-2026 (commit `c3f1cae`), antes del commit que inicia el backend (`5eac1a8`). Entre sus reglas están:

- no inventar requisitos;
- mantener pendientes las decisiones no aprobadas;
- trabajar solo en el incremento activo;
- compilar y probar antes de afirmar que algo funciona;
- reportar los archivos modificados y los problemas abiertos.

**Primero análisis, después código.** [`prompt_inicial_mvp1.md`](https://github.com/JairoCastanedaP/solgases/blob/develop/docs/prompt_inicial_mvp1.md) conserva el prompt real de la primera interacción con Claude Code. En esa interacción, la IA debía leer la documentación, inspeccionar el repositorio, detectar inconsistencias y proponer una estrategia, sin crear código hasta recibir autorización.

**Roles definidos.** [`lineamientos.md`](https://github.com/JairoCastanedaP/solgases/blob/develop/docs/lineamientos.md) (sección *AI-Assisted Development Rules*) establece que ChatGPT apoya las decisiones y la documentación, y Claude Code implementa el alcance documentado y aprobado.

**Límites de uso por incremento,** escritos en [`mvp1.md`](https://github.com/JairoCastanedaP/solgases/blob/develop/docs/mvp1.md):

| Incremento | Uso de IA permitido | Control exigido |
|---|---|---|
| 6 — Pruebas y calidad | Proponer pruebas y refactorizaciones | Revisión humana; no alterar la arquitectura ni los contratos REST |
| 7 — Seguridad | Apoyar el triage de Dependency-Check | No aplicar actualizaciones de dependencias automáticamente |
| 8 — DevOps | Proponer Dockerfile, Jenkinsfile y scripts | Revisar toda salida antes de integrarla; nunca entregar secretos a la herramienta |

**Coautoría registrada.** El commit `e93469e` (*feat: implement inventory management*) incluye `Co-Authored-By: Claude Sonnet 5`. Es el único commit del historial con una atribución explícita a la IA.

**Validación independiente de quien escribió el código.** Todo cambio pasa por las mismas puertas: pruebas unitarias y de integración, reglas ArchUnit, JaCoCo, SonarQube y un despliegue WLST que falla si no termina en `completed`.

**Decisiones que no se delegaron.** La documentación registra como pendientes del responsable varios temas que una herramienta podría haber “resuelto” por su cuenta:

- BCrypt frente a Argon2id;
- Java 25 frente a Java 21;
- la política del Quality Gate;
- la aceptación del riesgo de dependencias.

### 5.2 Lo que todavía no se puede demostrar

| Evidencia que pide la guía | Estado en el repositorio |
|---|---|
| Bitácora de IA (tarea, asistente, prompt, aceptado, corregido, tiempo) | **No existe** en `docs/` |
| Prompts de cada incremento | Solo está el prompt inicial |
| Código generado aceptado frente a corregido | Sin registro |
| Errores de la IA que hubo que corregir | Sin registro; los commits de corrección no indican quién originó el defecto |
| Tiempo con IA frente a tiempo estimado sin IA | Sin medición |
| Revisión humana formal de los cambios asistidos por IA | `mvp1.md`: *“Pendiente del responsable”* (Inc. 6) y *“Aplazada al cierre del MVP”* (Inc. 7) |
| Revisión OWASP Top 10 asistida por IA | Sin registro de prompt ni de hallazgos |

En resumen, el repositorio demuestra un **marco de trabajo** disciplinado (reglas, alcance, autorización y validación automática) y un resultado verificado. Lo que todavía no documenta es la **traza caso por caso** de la colaboración: qué propuso la IA, qué se aceptó, qué se corrigió y cuánto tiempo se ahorró. Esta página no inventa esos datos.

---

## 6. Aprendizajes técnicos

1. **Una regla de arquitectura solo es real si el build puede fallar por ella.** ArchUnit convirtió una convención en una verificación automática y además documentó la excepción de `spring-tx`.
2. **Una métrica sin alcance confunde.** “93.1 % en código nuevo” y “91.7 % en `domain` en una medición anterior” son datos distintos, y presentarlos juntos sería engañoso.
3. **Un hotspot se resuelve con argumentos verificables, no se silencia.** La justificación de CSRF indica en qué condiciones dejaría de ser válida.
4. **Una pipeline verde no garantiza que la aplicación funcione.** Por eso la documentación pide probar una operación real después del despliegue.
5. **El “no sé” también es documentación.** Las discrepancias (BCrypt, Java 25) y los riesgos (CVE de Spring) quedaron escritos, en lugar de resolverse con suposiciones.

---

## 7. Próximos pasos concretos

**Para completar la evidencia de IA:**

- [ ] Crear `docs/bitacora-ia.md` con el formato de la guía: tarea, asistente, prompt, aceptado, corregido y tiempo. Reconstruir solo las entradas que tengan respaldo (transcripciones de sesión o commits) y registrar las siguientes en el momento.
- [ ] Ejecutar y registrar la revisión humana pendiente de los cambios asistidos por IA (Incrementos 6 y 7).
- [ ] Documentar al menos un caso de corrección real: la propuesta de la IA, el defecto detectado, la prueba que lo detectó y el commit que lo corrigió.
- [ ] Medir desde ahora la duración del build y del pipeline, y el tiempo por tarea.
- [ ] Registrar el prompt y los hallazgos de una revisión OWASP Top 10.

**Para fortalecer la documentación:**

- [ ] Añadir a `docs/` las capturas del build #12 y del Quality Gate (New Code), con fecha y commit analizado.
- [ ] Actualizar `architecture.md` §9 y `DevOps.md`, que todavía describen el Quality Gate como ERROR.
- [ ] Reproducir la cobertura JaCoCo vigente con el reporte archivado por Jenkins y registrar las cifras de Overall Code de Sonar por separado.
- [ ] Aclarar el contenedor MySQL: `inicio_rápido.md` usa `student-mysql`, mientras que `architecture.md` indica no usarlo y `docker-compose.yml` define `solgases-mysql`.
- [ ] Agregar un `README.md` en la raíz con instrucciones de ejecución mediante `docker compose`, como pide la guía.
- [ ] Confirmar con el instructor los temas de BCrypt/Argon2id y Java 25/21, y registrar la respuesta en ADR-0003 y ADR-0005.

---

### Fuentes

[`architecture.md`](https://github.com/JairoCastanedaP/solgases/blob/develop/docs/architecture.md) · [`DevOps.md`](https://github.com/JairoCastanedaP/solgases/blob/develop/docs/DevOps.md) · [`inicio_rápido.md`](https://github.com/JairoCastanedaP/solgases/blob/develop/docs/inicio_r%C3%A1pido.md) · [`mvp1.md`](https://github.com/JairoCastanedaP/solgases/blob/develop/docs/mvp1.md) · [`lineamientos.md`](https://github.com/JairoCastanedaP/solgases/blob/develop/docs/lineamientos.md) · [ADRs](https://github.com/JairoCastanedaP/solgases/tree/develop/docs/adr) · [`Jenkinsfile`](https://github.com/JairoCastanedaP/solgases/blob/develop/Jenkinsfile) · historial de Git de la rama `feature/MVP1_CI_CD`. Las métricas del build #12 y de SonarQube (New Code), y las cifras anteriores de JaCoCo, fueron aportadas por el equipo a partir de capturas que todavía no están en el repositorio.

> **Nota sobre la Wiki:** al preparar esta página no se pudo acceder a la Wiki del repositorio (`solgases.wiki.git` devolvió *Repository not found*), por lo que no se revisó su estructura actual. Los enlaces apuntan a la rama `develop` en GitHub, donde se comprobó que existen los archivos; los enlaces relativos no funcionarían dentro de una Wiki.