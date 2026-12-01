[Anterior](../01-vision-general/01-integrantes-y-responsabilidades.md) | [Índice del README](../INDICE.md) | [Siguiente](../01-vision-general/03-matriz-microservicios.md)

---

# 2. Descripción General de la Arquitectura
El sistema implementa una arquitectura distribuida basada en **microservicios contenerizados con Docker Compose**, diseñada para la venta concurrente de entradas a eventos de alta demanda evitando sobreventas (*overselling*) y caídas en cascada.

### Pilares del Sistema:
1. **Database-per-Service:** Cada microservicio gestiona exclusivamente su propia base de datos (MongoDB `tp6_usuarios` e `tp6_inventario`), garantizando un bajo acoplamiento de datos.
2. **Exclusión Mutua Distribuida en el Propietario del Dato:** `inventory-service` centraliza la gestión del stock y encapsula su propio coordinador de locks en Redis (`SET NX PX 5000` + Script Lua) para serializar compras simultáneas en milisegundos.
3. **Seguridad Stateless con JWT y RBAC:** Autenticación sin sesiones en memoria RAM. Cada microservicio valida criptográficamente el token JWT recibido y aplica control de accesos basado en roles (`USER` y `ADMIN`).
4. **Resiliencia y Aislamiento de Red:** Comunicación interna en red privada de Docker (`backend-net`) con timeouts explícitos de 3000ms y códigos de estado semánticos (`200`, `400`, `401`, `403`, `404`, `409`, `503`).

### Stack Tecnológico:
* **Runtime & Framework:** Node.js (v20 LTS), Express.js.
* **Bases de Datos:** MongoDB 7 (contenedores `users-db` e `inventory-db`).
* **Concurrencia en Memoria:** Redis 7 Alpine (`inventory-redis`).
* **Seguridad:** JSON Web Tokens (`HS256`), contraseñas hasheadas con `bcryptjs` (10 rondas de sal), RBAC y control de propiedad de recurso (Anti-IDOR).
* **Infraestructura:** Docker y Docker Compose con healthchecks automáticos y red tipo bridge (`backend-net`).
* **Observabilidad & Docs:** Logs estructurados con Winston y documentación interactiva OpenAPI 3.0 con Swagger UI.

---

[Anterior](../01-vision-general/01-integrantes-y-responsabilidades.md) | [Índice del README](../INDICE.md) | [Siguiente](../01-vision-general/03-matriz-microservicios.md)
