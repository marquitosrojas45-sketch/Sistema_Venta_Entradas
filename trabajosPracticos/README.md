# Carpeta de Trabajos Prácticos y Pautas de Evolución (`TP1` a `TP7`)

Esta carpeta concentra los documentos de consignas/pautas que guiaron la construcción evolutiva del proyecto, junto con el resumen de qué pedía cada etapa y cómo se implementó.

---

## Archivos Incluidos

* [`TP3_Desarrollo_Persistencia_y_Logs.pdf`](TP3_Desarrollo_Persistencia_y_Logs.pdf) — Etapa monolítica con MongoDB, Mongoose, rotación de logs con Winston y Swagger UI.
* [`TP4_Consenso_Distribuido_RAFT.pdf`](TP4_Consenso_Distribuido_RAFT.pdf) — Laboratorio independiente de algoritmo de consenso RAFT (elección de líder y quórum; no forma parte del código de microservicios TP5–TP7).
* [`TP5_Consignas_De_API_REST_a_Microservicios.pdf`](TP5_Consignas_De_API_REST_a_Microservicios.pdf) — Consignas oficiales de cátedra para descomponer el monolito en microservicios, definir responsabilidades, acoplamiento y propiedad de datos.
* [`TP6_Consignas_Microservicios_y_Docker.pdf`](TP6_Consignas_Microservicios_y_Docker.pdf) — Consignas oficiales de cátedra para implementar los microservicios con Docker, Docker Compose, red interna, volúmenes, timeouts y análisis de fallos parciales.

---

## Resumen de Pautas por Trabajo Práctico

| Etapa | Objetivo y Pautas Principales | Qué se implementó |
| :--- | :--- | :--- |
| **TP1** | API REST básica segura. | Servidor Node.js + Express, variables de entorno (`dotenv`) y canal HTTPS con certificado local. |
| **TP2** | Concurrencia y exclusión mutua. | Integración de Redis / Memurai para evitar sobreventas concurrentes mediante bloqueos temporales (*locks*). |
| **TP3** | Persistencia documental, observabilidad y contrato OpenAPI. | Persistencia en MongoDB con Mongoose, logging estructurado con `winston` y documentación interactiva en `/api-docs` (`swagger-ui-express`). |
| **TP4** | Consenso distribuido (independiente). | Simulación en carpeta aparte de 3 nodos con algoritmo **RAFT** (`Leader`, `Follower`, `Candidate`). |
| **TP5** | Diseño de descomposición a Microservicios. | Separación en `user-service`, `inventory-service` y `checkout-service`, matrices de acoplamiento ($C_a, C_e, I$), propiedad de datos (*Database-per-Service*) y checklist DDD. |
| **TP6** | Contenerización y Resiliencia Distribuida. | `Dockerfile` por servicio, `docker-compose.yml` con 6 contenedores en `backend-net`, `healthchecks`, volúmenes persistentes, `AbortController` (3000ms) y encapsulación del Lock de Redis + Script Lua en `inventory-service`. |
| **TP7** | Seguridad Distribuida: Autenticación, JWT y RBAC. | Hashing de contraseñas con `bcryptjs` (10 rondas), emisión de tokens **JWT (`HS256`)** en `user-service`, validación *stateless*, propagación del token de Checkout a Inventario, roles `USER`/`ADMIN` y regla Anti-IDOR en perfiles. |

---

## Devoluciones de Cátedra Aplicadas (TP5 y TP6)

1. **Propiedad del Lock de Concurrencia:** Se movió toda la gestión del lock de Redis (`SET NX PX 5000` + liberación atómica con Script Lua) desde `checkout-service` hacia **`inventory-service`**, respetando que el dueño del stock debe encapsular la concurrencia que lo protege.
2. **Higiene del Repositorio:** Se retiraron certificados locales (`.pfx`) y carpetas de logs versionadas, actualizando `.gitignore`.
3. **Documentación y Pruebas Reproducibles:** Se unificaron las fichas y matrices de los 3 servicios y se creó la suite automatizada `npm test` (`tests/test-reproducible.js`) con 22 validaciones E2E y concurrencia real (`Promise.all`).
