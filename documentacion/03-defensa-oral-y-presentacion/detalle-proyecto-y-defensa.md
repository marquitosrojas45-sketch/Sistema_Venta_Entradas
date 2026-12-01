# Detalle del Proyecto y Guía de Defensa Oral (Respuestas Claras de 20 a 30 Palabras)

Este documento reúne el **Vocabulario Clave en Lenguaje Simple** y las **30 preguntas de defensa oral** con respuestas directas y concisas (entre **25 y 30 palabras cada una**) para responder con precisión ante el tribunal.

---

## 0. Diccionario Rápido en Lenguaje Simple

* **Concurrencia:** Dos o más usuarios intentando ejecutar una compra exactamente al mismo tiempo sobre el mismo recurso compartido.
* **Condición de Carrera (*Race Condition*):** Error donde dos compras leen `stock: 1` a la vez sin bloqueo y ambas descuentan, generando sobreventa (*stock negativo*).
* **Exclusión Mutua (*Mutex*) y Lock:** Candado temporal que garantiza que solo un proceso modifique el stock a la vez; los demás reciben rechazo o esperan.
* **Redis:** Base de datos en memoria RAM ultrarrápida (`< 1 ms`) usada en `inventory-service` como coordinador central de candados temporales.
* **TTL (*Time To Live*):** Temporizador de autodestrucción del candado (`5000 ms` en Redis) y de caducidad del token JWT (`1h`), evitando bloqueos eternos.
* **Script Lua:** Mini-programa ejecutado de forma 100% atómica dentro de Redis para verificar el dueño (`ownerId`) antes de borrar un lock.
* **Stateless (Sin Estado):** Servidor que no guarda sesiones ni datos en su memoria RAM; cada petición viaja con todo lo necesario (token JWT).
* **JWT (*JSON Web Token*):** Credencial compacta firmada con `HS256` que transporta el ID (`sub`) y rol (`role`) del usuario para validarlo sin consultar base de datos.
* **Bcrypt (`bcryptjs`) y Sal (*Salt*):** Función de hashing unidireccional deliberadamente lenta (10 rondas) con cadena aleatoria única que protege contraseñas contra fuerza bruta.
* **RBAC y Anti-IDOR:** Control de permisos por rol (`USER` vs `ADMIN`) y validación de que un cliente solo consulte su propio ID (`sub === :id`).
* **Timeout (`AbortController`):** Corte automático a los `3000 ms` en `checkout-service` para devolver `503` rápido si `inventory-service` no responde.
* **Fallo Parcial:** Situación donde un servicio confirma un cambio (descuenta stock) pero la red se corta antes de avisar al servicio llamador.

---

## 1. Bloque: Docker, Contenedores y Virtualización

### Pregunta 1: ¿Cuál es la diferencia entre una Imagen y un Contenedor en Docker?
La **imagen** es una plantilla inmutable de solo lectura con el código y librerías; el **contenedor** es la instancia viva y aislada en ejecución creada desde esa imagen. *(28 palabras)*

### Pregunta 2: ¿Cuál es la diferencia entre Virtualización Tradicional (Máquinas Virtuales) y Contenedores (Dockerización)?
Las máquinas virtuales emulan hardware completo mediante un hipervisor con sistema operativo propio; los contenedores comparten el kernel del anfitrión, arrancando en segundos y consumiendo mucha menos memoria. *(28 palabras)*

### Pregunta 3: ¿Cuáles son los comandos esenciales de Docker para el ciclo de vida de imágenes y contenedores?
Usamos `pull` para descargar imágenes, `build` para compilarlas, `run` para crear contenedores, `ps` para listarlos, `stop` y `start` para apagarlos o encenderlos, y `rm` o `rmi` para borrarlos. *(28 palabras)*

### Pregunta 4: ¿Qué diferencia hay entre `docker stop` y `docker rm`?
`docker stop` apaga limpiamente el proceso pero conserva el contenedor en disco para reiniciarlo luego; en cambio, `docker rm` destruye y elimina definitivamente la instancia del contenedor. *(27 palabras)*

### Pregunta 5: ¿Qué diferencia hay entre `docker compose down` y `docker compose down -v`?
`docker compose down` apaga y borra los contenedores pero conserva intactos los datos en volúmenes; agregar `-v` elimina también los volúmenes persistentes, vaciando las bases de MongoDB. *(27 palabras)*

### Pregunta 6: ¿Por qué en `docker-compose.yml` usamos nombres de servicio como `http://inventory-service:3001` y no `localhost`?
Porque cada contenedor tiene su propio `localhost` aislado. Dentro de la red `backend-net`, el DNS interno de Docker resuelve automáticamente el nombre del servicio hacia su IP privada. *(28 palabras)*

### Pregunta 7: ¿Por qué las bases de datos (`users-db`, `inventory-db`, `redis`) no exponen puertos hacia la PC anfitriona en `docker-compose.yml`?
Por seguridad y principio de menor privilegio: las bases y Redis solo deben ser accesibles internamente por sus microservicios dueños en `backend-net`, nunca desde el exterior. *(26 palabras)*

---

## 2. Bloque: Arquitectura de Microservicios y Diseño

### Pregunta 8: ¿Por qué eligieron una arquitectura *Database-per-Service* en vez de compartir una sola base de datos de MongoDB?
Para evitar acoplamiento de datos: cada microservicio es dueño exclusivo de su esquema, permitiendo modificarlo, escalarlo o tolerar picos de consultas sin afectar a los demás servicios. *(27 palabras)*

### Pregunta 9: ¿Cómo se relacionan los servicios entre sí si las bases de datos están separadas y no hay *JOINs* relacionales?
Se comunican mediante peticiones HTTP REST internas: `checkout-service` llama a `inventory-service` y le propaga el token JWT, transmitiendo el ID y rol del comprador sin cruzar bases. *(27 palabras)*

### Pregunta 10: ¿Qué significa que `checkout-service` sea un servicio *Stateless* (sin estado)?
Significa que no tiene base de datos propia ni guarda sesiones en memoria RAM; solo valida el JWT y orquesta la compra, permitiendo escalarlo horizontalmente al instante. *(27 palabras)*

---

## 3. Bloque: Concurrencia, Redis y Locks Distribuidos

### Pregunta 11: ¿Por qué el Lock de Redis está en `inventory-service` y NO en `checkout-service`?
Por propiedad del dato y encapsulación: como `inventory-service` es dueño único del stock, centraliza el cerrojo de Redis para proteger las existencias ante cualquier canal de venta. *(27 palabras)*

### Pregunta 12: ¿Por qué para liberar el lock en Redis usan un Script Lua y no simplemente un `redis.del(lockKey)`?
Porque si una compra demora más de 5 segundos y su lock expira, el Script Lua verifica atómicamente el `ownerId` para no borrar accidentalmente el lock de otro comprador. *(29 palabras)*

### Pregunta 13: Si ya tienen el Lock en Redis, ¿por qué además usan `findOneAndUpdate` con `{ stock: { $gt: 0 } }` en MongoDB?
Por defensa en profundidad: Redis frena ráfagas concurrentes en memoria devolviendo `409`, y la condición atómica `{ stock: { $gt: 0 } }` asegura que MongoDB jamás guarde stock negativo. *(30 palabras)*

### Pregunta 14: ¿Qué pasa si una petición adquiere el Lock en Redis y el contenedor de `inventory-service` se apaga de golpe antes de liberarlo?
No ocurre bloqueo eterno (*deadlock*) porque el lock se crea con un TTL de 5000 milisegundos (`PX 5000`); Redis destruye la clave automáticamente a los 5 segundos. *(27 palabras)*

### Pregunta 15: ¿Por qué Redis es ideal para exclusión mutua frente a variables en memoria de Node.js?
Una variable en Node.js solo bloquea un contenedor aislado. Redis es un coordinador externo en memoria RAM de un solo hilo que sincroniza atómicamente todas las réplicas. *(27 palabras)*

---

## 4. Bloque: Seguridad Distribuida, JWT, Bcrypt y RBAC

### Pregunta 16: ¿Cómo funciona la autenticación con JWT y por qué es superior a las sesiones tradicionales en microservicios?
`user-service` firma un token autocontenido con ID y rol del usuario; los demás microservicios verifican esa firma localmente en memoria sin consultar una base de sesiones centralizada. *(27 palabras)*

### Pregunta 17: ¿Los datos dentro de un JWT (payload) están encriptados? ¿Cualquiera puede leerlos?
No están encriptados, solo codificados en Base64Url y cualquiera puede leerlos; por eso no guardamos claves allí. Su seguridad radica en la firma `HS256` que detecta alteraciones. *(27 palabras)*

### Pregunta 18: ¿Qué es `bcrypt`, cuál es su función y cómo lo usamos en el proyecto?
Es una función de hashing unidireccional lenta con sal aleatoria para proteger contraseñas contra fuerza bruta. En registro usamos `bcrypt.hash` con 10 rondas y en login `bcrypt.compare`. *(27 palabras)*

### Pregunta 19: ¿Cómo funciona la protección de Propiedad del Recurso (Anti-IDOR) en `GET /api/usuarios/:id`?
El servidor compara el `sub` del token JWT con el `:id` pedido en la URL; si un rol `USER` intenta consultar otro perfil ajeno, responde `403 Forbidden`. *(27 palabras)*

### Pregunta 20: Si los JWT son *stateless*, ¿cómo se revoca un token antes de que expire si a un usuario le roban la cuenta?
Combinando tiempos de expiración cortos con *Refresh Tokens*, e implementando una lista negra (*Blacklist*) en Redis que guarde los tokens revocados hasta que venza su tiempo restante. *(27 palabras)*

---

## 5. Bloque: Resiliencia, Fallos Parciales y Teorema CAP

### Pregunta 21: ¿Qué sucede en el sistema si se cae el contenedor de `user-service`?
Solo se detienen nuevos registros e inicios de sesión; los usuarios que ya tienen su JWT válido siguen comprando normalmente porque Checkout e Inventario validan la firma localmente. *(28 palabras)*

### Pregunta 22: ¿Qué es un Fallo Parcial y cómo lo gestiona nuestro proyecto?
Es cuando Inventario descuenta stock pero la red falla antes de responder. Checkout corta a los 3 segundos con `AbortController` devolviendo `503`; en producción se mitiga con Idempotencia o Saga. *(30 palabras)*

### Pregunta 23: ¿Cómo se posiciona nuestro proyecto frente al Teorema CAP?
En compras e inventario priorizamos **Consistencia (`CP`)**, rechazando ventas dudosas antes que sobrevender; mientras que en validación JWT priorizamos **Disponibilidad (`AP`)**, funcionando aunque caiga el servicio emisor. *(27 palabras)*

### Pregunta 24: ¿Qué significa cada código HTTP que devuelve el sistema (`200`, `201`, `400`, `401`, `403`, `404`, `409`, `503`)?
`200/201` éxito; `400` stock agotado o dato inválido; `401` sin autenticar; `403` sin permisos de rol; `404` inexistente; `409` lock ocupado o duplicado; `503` timeout o servicio caído. *(28 palabras)*

---

## 6. Bloque: Escalabilidad, Métricas y Despliegue en la Nube

### Pregunta 25: ¿Qué diferencia hay entre Escalabilidad Vertical y Horizontal? ¿Por qué nuestros microservicios escalan horizontalmente?
Vertical suma hardware a una máquina con tope físico; horizontal suma contenedores tras un balanceador. Nuestros servicios escalan horizontalmente porque usan JWT stateless y coordinan locks en Redis. *(28 palabras)*

### Pregunta 26: ¿Por qué en sistemas distribuidos se evalúa la latencia con Percentiles ($P95, P99$) y no con el Promedio?
Porque el promedio matemático esconde las demoras extremas; en cambio, los percentiles `P95` y `P99` muestran el tiempo máximo real que sufre el 95% y 99% de usuarios. *(28 palabras)*

### Pregunta 27: ¿Qué es la Ley de Little ($L = \lambda \times W$) y cómo impacta en nuestro microservicio de compras?
Indica que las peticiones acumuladas en memoria (`L`) dependen del tráfico (`λ`) por el tiempo de respuesta (`W`). Por eso cortamos a los 3 segundos evitando saturar memoria. *(28 palabras)*

### Pregunta 28: ¿Qué componentes utilizaríamos para desplegar este proyecto en Producción real en la Nube?
Imágenes en un Registry privado, contenedores autoescalables en Kubernetes o Cloud Run, bases administradas en MongoDB Atlas y Redis gestionado, detrás de un API Gateway con HTTPS. *(27 palabras)*

---

## 7. Bloque: Algoritmo de Consenso RAFT (Tema Teórico del TP4)

### Pregunta 29: ¿Qué es el algoritmo de consenso RAFT y cuáles son sus estados principales?
Es un algoritmo de consenso para mantener datos replicados ante caídas mediante quórum de mayoría. Sus nodos operan en tres estados: **Líder**, **Seguidor** (*Follower*) y **Candidato** (*Candidate*). *(27 palabras)*

### Pregunta 30: ¿Se implementó el algoritmo RAFT en el código del proyecto integrador (TP5, TP6 o TP7)?
No, RAFT fue un laboratorio independiente del TP4. Nuestro proyecto integrador resuelve la concurrencia de compras mediante bloqueos distribuidos en Redis con TTL y liberación atómica en Lua. *(28 palabras)*
