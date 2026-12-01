[Anterior](../04-ejecucion-pruebas-y-guias/09-instalacion-y-puesta-en-marcha.md) | [Índice del README](../INDICE.md) | [Siguiente](../04-ejecucion-pruebas-y-guias/11-suite-pruebas-automatizadas.md)

---

# 10. Guía Paso a Paso: Cómo Crear el JWT y Probarlo en los Endpoints

A continuación se detalla cómo registrar cuentas (`ADMIN` y `USER`), generar su **Token JWT** y probar la autenticación, la propagación entre microservicios y los permisos por rol (RBAC).

### Paso 1: Registrar Usuarios (`ADMIN` y `USER`) en `user-service` (`:3000`)

Abrir Swagger UI de Usuarios en [http://localhost:3000/api-docs](http://localhost:3000/api-docs), desplegar **`POST /auth/register`**, hacer clic en **Try it out** y ejecutar con los siguientes cuerpos JSON:

* **Para crear un Administrador (`ADMIN`):**
  ```json
  {
    "nombre": "Admin",
    "apellido": "General",
    "dni": "10000001",
    "telefono": "2614001122",
    "mail": "admin@eventos.com",
    "password": "PasswordAdmin123",
    "role": "ADMIN"
  }
  ```
* **Para crear un Cliente Comprador (`USER`):**
  ```json
  {
    "nombre": "Juan",
    "apellido": "Perez",
    "dni": "20000002",
    "telefono": "2614003344",
    "mail": "juan@correo.com",
    "password": "PasswordJuan123",
    "role": "USER"
  }
  ```
*(Respuesta esperada en ambos casos: **`201 Created`** con los datos del usuario creado y sin exponer `passwordHash`).*

---

### Paso 2: Iniciar Sesión y Obtener el Token JWT (`POST /auth/login`)

En el mismo portal [http://localhost:3000/api-docs](http://localhost:3000/api-docs), desplegar **`POST /auth/login`**, hacer clic en **Try it out** e ingresar las credenciales del usuario que se desea probar:

```json
{
  "mail": "juan@correo.com",
  "password": "PasswordJuan123"
}
```

Al presionar **Execute**, el servicio responde **`200 OK`** con el token firmado (`HS256`, validez de `1h`):

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "tokenType": "Bearer",
  "expiresIn": "1h",
  "usuario": {
    "id": "673cf8b24e12ab34567890ef",
    "mail": "juan@correo.com",
    "role": "USER"
  }
}
```

> **Importante:** Copiar **únicamente el contenido de `accessToken`** (sin las comillas `""`) y guardar también el valor de `usuario.id` para probar la consulta de perfil propio.

---

### Paso 3: Cargar el Token JWT para Autorizar Peticiones

* **Opción A — Desde Swagger UI (Navegador):**
  1. En el portal Swagger del microservicio que se va a probar (`:3000`, `:3001` o `:3002`), hacer clic en el botón **`Authorize`** (candado arriba a la derecha).
  2. En el campo **Value**, pegar **solo el token copiado** (no escribir la palabra `Bearer` adelante, ya que Swagger la antepone automáticamente).
  3. Presionar **Authorize** y luego **Close**. *(Para cambiar de usuario `USER` a `ADMIN`, volver a entrar en `Authorize` -> **Logout** -> pegar el nuevo token).*

* **Opción B — Desde Postman, Thunder Client o REST Client:**
  * En la pestaña **Authorization**, elegir tipo **`Bearer Token`** y pegar el `accessToken`; o bien agregar manualmente en **Headers**:
    ```http
    Authorization: Bearer <PEGAR_AQUI_EL_ACCESS_TOKEN>
    ```

---

### Paso 4: Probar el JWT en los Diferentes Endpoints del Sistema

| Qué probar | Microservicio y Portal | Endpoint y Body JSON | Resultado según Token enviado |
| :--- | :--- | :--- | :--- |
| **1. Cargar o modificar stock** | **Inventory Service**<br>[localhost:3001/api-docs](http://localhost:3001/api-docs) | `POST /api/inventario/stock`<br>`{ "producto": "Entrada Conferencia", "stock": 5 }` | • Con JWT **`ADMIN`** → **`200 OK`** (actualiza el stock).<br>• Con JWT **`USER`** → **`403 Forbidden`** (rol insuficiente).<br>• **Sin JWT** → **`401 Unauthorized`**. |
| **2. Comprar una entrada** *(Propagación de JWT + Lock Redis)* | **Checkout Service**<br>[localhost:3002/api-docs](http://localhost:3002/api-docs) | `POST /api/comprar`<br>`{ "producto": "Entrada Conferencia" }` | • Con JWT **`USER`** o **`ADMIN`** → **`200 OK`** (Checkout valida el JWT y lo propaga a Inventario, descontando 1 unidad).<br>• Con stock en `0` → **`400 Bad Request`**.<br>• **Sin JWT** o token adulterado → **`401 Unauthorized`**. |
| **3. Ver perfil propio vs. ajeno** *(Regla Anti-IDOR)* | **User Service**<br>[localhost:3000/api-docs](http://localhost:3000/api-docs) | `GET /api/usuarios/{id}`<br>*(pasar `id` en la ruta)* | • Con JWT **`USER`** y **su propio `id`** → **`200 OK`**.<br>• Con JWT **`USER`** y el **`id` de otro usuario** → **`403 Forbidden`**.<br>• Con JWT **`ADMIN`** → **`200 OK`** para cualquier `id`. |
| **4. Listar o dar de baja cuentas** | **User Service**<br>[localhost:3000/api-docs](http://localhost:3000/api-docs) | `GET /api/usuarios`<br>`DELETE /api/usuarios/{id}` | • Con JWT **`ADMIN`** → **`200 OK`** (lista global) / **`204`** (baja).<br>• Con JWT **`USER`** → **`403 Forbidden`**. |

> **Prueba rápida desde VS Code:** También están todas estas peticiones listas para ejecutar con un clic en [`tests/pruebas-api.http`](../../tests/pruebas-api.http) (extensión *REST Client*), donde las variables `@adminToken` y `@userToken` se capturan y envían automáticamente.

---

[Anterior](../04-ejecucion-pruebas-y-guias/09-instalacion-y-puesta-en-marcha.md) | [Índice del README](../INDICE.md) | [Siguiente](../04-ejecucion-pruebas-y-guias/11-suite-pruebas-automatizadas.md)
