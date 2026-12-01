[Anterior](../02-concurrencia-y-seguridad/05-seguridad-jwt-bcrypt-rbac.md) | [Índice del README](../INDICE.md) | [Siguiente](../03-red-resiliencia-y-datos/07-disponibilidad-y-resiliencia.md)

---

# 6. Comunicación Interna y Red Docker (`backend-net`)

Los contenedores se comunican dentro de la red privada bridge `backend-net` utilizando la resolución DNS nativa de Docker Compose:

| Origen | Destino | URL en Docker Compose | URL en Ejecución Local |
| :--- | :--- | :--- | :--- |
| **Host (Navegador / Postman)** | Cualquier servicio publicado | `http://localhost:<puerto>` | `http://localhost:<puerto>` |
| **`checkout-service`** | `inventory-service` | `http://inventory-service:3001` | `http://localhost:3001` |
| **`user-service`** | Base de datos de usuarios | `mongodb://users-db:27017/tp6_usuarios` | `mongodb://127.0.0.1:27017/tp6_usuarios` |
| **`inventory-service`** | Base de datos de inventario | `mongodb://inventory-db:27017/tp6_inventario` | `mongodb://127.0.0.1:27017/tp6_inventario` |
| **`inventory-service`** | Coordinador de Locks (Redis) | `redis://redis:6379` | `redis://127.0.0.1:6379` |

### Variables de Entorno sin IPs fijas:
El código fuente no posee IPs fijas ni `localhost` codificado "a fuego". Toda dirección se parametriza mediante variables de entorno (`process.env`), documentadas en `.env.example`.

---

[Anterior](../02-concurrencia-y-seguridad/05-seguridad-jwt-bcrypt-rbac.md) | [Índice del README](../INDICE.md) | [Siguiente](../03-red-resiliencia-y-datos/07-disponibilidad-y-resiliencia.md)
