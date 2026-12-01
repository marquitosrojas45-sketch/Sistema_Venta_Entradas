# Índice de Evidencias del Proyecto

Todas las capturas de funcionamiento del sistema están clasificadas en 3 carpetas temáticas con nombres descriptivos para ubicarlas rápidamente durante una defensa o revisión.

---

## 1. Docker, Contenedores, Persistencia y Healthchecks (`01-docker-y-healthchecks/`)

| Archivo | Qué demuestra |
| :--- | :--- |
| [`01-docker-verificacion-hello-world.jpeg`](01-docker-y-healthchecks/01-docker-verificacion-hello-world.jpeg) | Verificación inicial del motor Docker (`docker run --rm hello-world`). |
| [`02-estado-inicial-git-y-docker-vacio.png`](01-docker-y-healthchecks/02-estado-inicial-git-y-docker-vacio.png) | Estado limpio de la rama `main` y verificación previa sin contenedores activos (`docker compose ps`). |
| [`03-docker-compose-build-microservicios.png`](01-docker-y-healthchecks/03-docker-compose-build-microservicios.png) | Compilación de imágenes Docker (`docker compose up -d --build`) de los 3 microservicios sobre `node:20-alpine`. |
| [`04-docker-compose-up-6-contenedores-healthy.png`](01-docker-y-healthchecks/04-docker-compose-up-6-contenedores-healthy.png) | Los 6 contenedores levantados y en estado `(healthy)` en `docker compose ps`. |
| [`05-docker-reinicio-persistencia-volumenes.png`](01-docker-y-healthchecks/05-docker-reinicio-persistencia-volumenes.png) | Ciclo `docker compose down` + `docker compose up -d` verificando persistencia con volúmenes. |
| [`06-healthcheck-user-service-200-ok.jpg`](01-docker-y-healthchecks/06-healthcheck-user-service-200-ok.jpg) | `GET http://localhost:3000/health` devolviendo `200 OK` (`user-service`). |
| [`07-healthcheck-inventory-service-200-ok.jpg`](01-docker-y-healthchecks/07-healthcheck-inventory-service-200-ok.jpg) | `GET http://localhost:3001/health` devolviendo `200 OK` (`inventory-service`). |
| [`08-healthcheck-checkout-service-200-ok.jpg`](01-docker-y-healthchecks/08-healthcheck-checkout-service-200-ok.jpg) | `GET http://localhost:3002/health` devolviendo `200 OK` (`checkout-service`). |

---

## 2. Autenticación JWT, Usuarios, Roles y MongoDB (`02-autenticacion-jwt-y-usuarios/`)

| Archivo | Qué demuestra |
| :--- | :--- |
| [`01-registro-usuario-exitoso-201-created.jpg`](02-autenticacion-jwt-y-usuarios/01-registro-usuario-exitoso-201-created.jpg) | `POST /auth/register` creando usuario con hash `bcrypt` y rol `USER` (`201 Created`). |
| [`02-registro-usuario-duplicado-409-conflict.jpg`](02-autenticacion-jwt-y-usuarios/02-registro-usuario-duplicado-409-conflict.jpg) | `POST /auth/register` rechazando DNI o mail repetido (`409 Conflict`). |
| [`03-login-exitoso-emision-jwt-200-ok.jpg`](02-autenticacion-jwt-y-usuarios/03-login-exitoso-emision-jwt-200-ok.jpg) | `POST /auth/login` devolviendo `accessToken` JWT (`Bearer`, `expiresIn: "1h"`). |
| [`04-login-password-incorrecta-401-unauthorized.jpg`](02-autenticacion-jwt-y-usuarios/04-login-password-incorrecta-401-unauthorized.jpg) | `POST /auth/login` rechazando contraseña errónea (`401 Unauthorized`). |
| [`05-login-consola-token-generado.png`](02-autenticacion-jwt-y-usuarios/05-login-consola-token-generado.png) | Prueba en consola PowerShell (`Invoke-RestMethod`) confirmando emisión de token JWT. |
| [`06-login-respuesta-json-payload-jwt.png`](02-autenticacion-jwt-y-usuarios/06-login-respuesta-json-payload-jwt.png) | Estructura JSON completa devuelta por `/auth/login` (`accessToken`, `tokenType`, `expiresIn`, `usuario`). |
| [`07-mongodb-coleccion-usuarios-con-roles.png`](02-autenticacion-jwt-y-usuarios/07-mongodb-coleccion-usuarios-con-roles.png) | Consulta directa con `mongosh` en `users-db` (`tp6_usuarios`) mostrando usuarios con roles `USER` y `ADMIN`. |
| [`08-listar-usuarios-rol-admin-200-ok.png`](02-autenticacion-jwt-y-usuarios/08-listar-usuarios-rol-admin-200-ok.png) | `GET /api/usuarios` con token JWT de `ADMIN` obteniendo el listado global (`200 OK`). |
| [`09-tp6-alta-usuario-201-created.jpg`](02-autenticacion-jwt-y-usuarios/09-tp6-alta-usuario-201-created.jpg) | Etapa previa TP6: alta de usuario en `user-service` (`201 Created`). |
| [`10-tp6-usuario-duplicado-409-conflict.jpg`](02-autenticacion-jwt-y-usuarios/10-tp6-usuario-duplicado-409-conflict.jpg) | Etapa previa TP6: rechazo por usuario duplicado (`409 Conflict`). |
| [`11-tp6-consulta-usuarios-consola.jpeg`](02-autenticacion-jwt-y-usuarios/11-tp6-consulta-usuarios-consola.jpeg) | Etapa previa TP6: consulta de usuarios en `user-service` desde consola. |

---

## 3. Inventario, Compras Concurrentes, Seguridad RBAC y Resiliencia (`03-inventario-compras-y-rbac/`)

| Archivo | Qué demuestra |
| :--- | :--- |
| [`01-codigo-middlewares-jwt-y-roles-inventario.png`](03-inventario-compras-y-rbac/01-codigo-middlewares-jwt-y-roles-inventario.png) | Inspección de middlewares `autenticarJWT` y `autorizarRoles` en `inventory-service`. |
| [`02-cargar-stock-sin-jwt-rechazado-401.png`](03-inventario-compras-y-rbac/02-cargar-stock-sin-jwt-rechazado-401.png) | `POST /api/inventario/stock` sin token rechazado con `401 Unauthorized`. |
| [`03-cargar-stock-con-jwt-admin-200-ok.png`](03-inventario-compras-y-rbac/03-cargar-stock-con-jwt-admin-200-ok.png) | `POST /api/inventario/stock` con `Bearer Token` de `ADMIN` actualizando stock a 10 (`200 OK`). |
| [`04-compra-exitosa-con-jwt-user-200-ok.png`](03-inventario-compras-y-rbac/04-compra-exitosa-con-jwt-user-200-ok.png) | `POST /api/comprar` en `checkout-service` propagando JWT `USER` y descontando stock a 9 (`200 OK`). |
| [`05-compra-token-invalido-o-expirado-401.png`](03-inventario-compras-y-rbac/05-compra-token-invalido-o-expirado-401.png) | `POST /api/comprar` con token inválido o expirado rechazado con `401 Unauthorized`. |
| [`06-consulta-catalogo-inventario-stock-cero.jpeg`](03-inventario-compras-y-rbac/06-consulta-catalogo-inventario-stock-cero.jpeg) | `GET /api/inventario` verificando stock restante en `0`. |
| [`07-compra-exitosa-cliente-http-200-ok.png`](03-inventario-compras-y-rbac/07-compra-exitosa-cliente-http-200-ok.png) | `POST /api/comprar` exitoso consumiendo la última entrada (`stockRestante: 0`, `200 OK`). |
| [`08-compra-rechazada-stock-insuficiente-400.jpeg`](03-inventario-compras-y-rbac/08-compra-rechazada-stock-insuficiente-400.jpeg) | `POST /api/comprar` con stock agotado devolviendo `400 Bad Request` (`Stock insuficiente`). |
| [`09-secuencia-compra-y-agotamiento-stock-400.jpeg`](03-inventario-compras-y-rbac/09-secuencia-compra-y-agotamiento-stock-400.jpeg) | Secuencia completa en consola: compra exitosa -> stock en `0` -> rechazo posterior por stock insuficiente. |
| [`10-resiliencia-caida-inventario-consola-503.jpeg`](03-inventario-compras-y-rbac/10-resiliencia-caida-inventario-consola-503.jpeg) | Prueba de fallo parcial: `docker stop inventory-service` seguido de compra devolviendo fallo controlado (`503`). |
| [`11-resiliencia-caida-inventario-cliente-http-503.png`](03-inventario-compras-y-rbac/11-resiliencia-caida-inventario-cliente-http-503.png) | Cliente HTTP mostrando `503 Service Unavailable` (`Fallo de comunicación con Inventario o Timeout`). |
