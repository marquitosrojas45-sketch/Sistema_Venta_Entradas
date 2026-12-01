# User Service (`user-service` — Puerto `3000`)

Microservicio autónomo encargado de la identidad de usuarios, hashing seguro de contraseñas (`bcryptjs`, 10 rondas), emisión de tokens **JWT (`HS256`)** y administración de cuentas con control de roles (`RBAC`) y propiedad del recurso (`Anti-IDOR`).

> **Documentación completa de responsabilidades y flujos:** [`../documentacion/02-microservicios/responsabilidades-usuarios.md`](../documentacion/02-microservicios/responsabilidades-usuarios.md)

## Almacenamiento y Stack
* **Base propia:** MongoDB `users-db:27017` (`tp6_usuarios`, colección `usuarios`).
* **Librerías:** Express, Mongoose, `bcryptjs`, `jsonwebtoken`, Winston, Swagger UI (`/api-docs`).
* **Dependencias de otros microservicios:** Ninguna.

## Endpoints
* `GET /health` — Estado de salud (Público).
* `POST /auth/register` — Alta de cuenta `USER` o `ADMIN` con hash `bcrypt` (Público).
* `POST /auth/login` — Validación de clave y emisión de JWT válido por `1h` (Público).
* `GET /api/usuarios` — Listado global de usuarios (Solo `ADMIN`).
* `GET /api/usuarios/:id` — Perfil de usuario (Solo el propio `USER` dueño del ID o `ADMIN`).
* `DELETE /api/usuarios/:id` — Baja de cuenta (Solo `ADMIN`).
