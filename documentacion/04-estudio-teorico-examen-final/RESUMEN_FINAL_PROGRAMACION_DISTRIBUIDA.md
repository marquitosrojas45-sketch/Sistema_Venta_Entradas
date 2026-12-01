# GUÍA INTEGRAL DE ESTUDIO Y RESUMEN PARA EXAMEN FINAL: PROGRAMACIÓN DISTRIBUIDA
**Universidad Champagnat — Licenciatura en Sistemas de Información**  
*Materia: Programación Distribuida / Base de Datos 2*

---

## ÍNDICE GENERAL

1. [Primer Parcial: Fundamentos, Comunicación y Sincronización (Unidades I a III)](#1-primer-parcial-fundamentos-comunicación-y-sincronización-unidades-i-a-iii)
   - [1.1. Unidad I: Introducción a la Programación Distribuida y Arquitecturas](#11-unidad-i-introducción-a-la-programación-distribuida-y-arquitecturas)
   - [1.2. Unidad II: Comunicación en Sistemas Distribuidos](#12-unidad-ii-comunicación-en-sistemas-distribuidos)
   - [1.3. Unidad III: Sincronización y Concurrencia en Entornos Distribuidos](#13-unidad-iii-sincronización-y-concurrencia-en-entornos-distribuidos)
2. [Segundo Parcial: Almacenamiento, Nube, Contenedores, Seguridad y Rendimiento (Unidades IV a VIII)](#2-segundo-parcial-almacenamiento-nube-contenedores-seguridad-y-rendimiento-unidades-iv-a-viii)
   - [2.1. Unidad IV: Almacenamiento Distribuido y Algoritmos de Consenso](#21-unidad-iv-almacenamiento-distribuido-y-algoritmos-de-consenso)
   - [2.2. Unidad V: Cloud Computing](#22-unidad-v-cloud-computing)
   - [2.3. Unidad VI: Virtualización y Contenedores](#23-unidad-vi-virtualización-y-contenedores)
   - [2.4. Unidad VII: Seguridad en Programación Distribuida](#24-unidad-vii-seguridad-en-programación-distribuida)
   - [2.5. Unidad VIII: Rendimiento y Escalabilidad](#25-unidad-viii-rendimiento-y-escalabilidad)
3. [Guía Completa y Práctica de MongoDB (Sintaxis, Estructura y Ejemplos de Examen)](#3-guía-completa-y-práctica-de-mongodb-sintaxis-estructura-y-ejemplos-de-examen)
   - [3.1. Gestión de Bases de Datos y Colecciones (DDL)](#31-gestión-de-bases-de-datos-y-colecciones-ddl)
   - [3.2. Inserción de Documentos (Create)](#32-inserción-de-documentos-create)
   - [3.3. Consultas y Búsquedas (Read)](#33-consultas-y-búsquedas-read)
   - [3.4. Consultas en Campos Anidados y Arrays](#34-consultas-en-campos-anidados-y-arrays)
   - [3.5. Actualización de Documentos (Update)](#35-actualización-de-documentos-update)
   - [3.6. Eliminación de Documentos (Delete)](#36-eliminación-de-documentos-delete)
   - [3.7. Framework de Agregación (aggregate)](#37-framework-de-agregación-aggregate)
   - [3.8. Índices en MongoDB](#38-índices-en-mongodb)
   - [3.9. Ejercicios Reales de Parcial Resueltos (Tema 1 y Tema 2)](#39-ejercicios-reales-de-parcial-resueltos-tema-1-y-tema-2)
4. [Conceptos y Tecnologías Aplicadas en el Proyecto Integrador](#4-conceptos-y-tecnologías-aplicadas-en-el-proyecto-integrador)
   - [4.1. Hashing de Contraseñas con Bcrypt (Qué es, Función y Uso)](#41-hashing-de-contraseñas-con-bcrypt-qué-es-función-y-uso)
   - [4.2. Locks Distribuidos en Redis (SET NX PX, UUID y Script Lua)](#42-locks-distribuidos-en-redis-set-nx-px-uuid-y-script-lua)
   - [4.3. Seguridad Aplicada: RBAC, Anti-IDOR y Propagación de JWT](#43-seguridad-aplicada-rbac-anti-idor-y-propagación-de-jwt)
   - [4.4. Resiliencia HTTP, Timeouts (AbortController) y Fallos Parciales](#44-resiliencia-http-timeouts-abortcontroller-y-fallos-parciales)
   - [4.5. Docker Compose: Red Interna, DNS, Healthchecks y Volúmenes](#45-docker-compose-red-interna-dns-healthchecks-y-volúmenes)
   - [4.6. Teorema CAP, Ley de Little, Percentiles y Observabilidad](#46-teorema-cap-ley-de-little-percentiles-y-observabilidad)

---

# 1. PRIMER PARCIAL: FUNDAMENTOS, COMUNICACIÓN Y SINCRONIZACIÓN (UNIDADES I A III)

## 1.1. Unidad I: Introducción a la Programación Distribuida y Arquitecturas

### Conceptos Fundamentales
* **Sistema Distribuido:** Colección de computadoras separadas conectadas por red que el usuario percibe como un único sistema coordinado.
* **Programación Distribuida:** Paradigma donde procesos en múltiples nodos interactúan mediante pasaje de mensajes en red para lograr un objetivo común.
* **Pasaje de Mensajes:** Mecanismo de comunicación y sincronización distribuida mediante primitivas `send(message, destination)` y `receive(message, source)` a través de canales.
* **Transparencia Distribuida:** Propiedad del sistema que oculta al usuario la complejidad de la distribución física, ubicación y acceso a recursos.

---

### Mecanismos de Pasaje de Mensajes y Transparencia
El pasaje de mensajes provee sincronización y transporte de datos. Sus características técnicas comprenden:

* **Primitivas de Comunicación:** `send(message, destination)` y `receive(message, source)`. La sincronización varía entre combinaciones de envío/recepción bloqueante (síncrona) y no bloqueante (asíncrona).
* **Mecanismos de Direccionamiento:**
  * **Directo:** Enlace punto a punto explícito entre el proceso emisor y el receptor (`link`).
  * **Indirecto:** Los mensajes se envían a estructuras intermedias. Puede ser $1$ a $1$, $m$ a $1$ (mediante un puerto `port`), o $m$ a $n$ (mediante un buzón `mailbox`).
* **Estructura Formato del Mensaje:**
  * **Encabezado (*Header*):** Contiene los campos `source` (origen), `destination` (destino), `message length` (longitud), `control information` (información de control) y `message type` (tipo de mensaje).
  * **Cuerpo (*Body*):** Contenido útil de datos en longitud fija o variable.
* **Tipos Principales de Transparencia:**
  * **Transparencia de Acceso:** Permite acceder a recursos locales y remotos usando idénticas operaciones.
  * **Transparencia de Ubicación:** Permite acceder a los recursos sin conocer su localización física en la red.
  * **Transparencia de Replicación:** Oculta la existencia de múltiples copias de un recurso para incrementar la fiabilidad.

---

### Monolito vs. Microservicios
* **Arquitectura Monolítica:** Estructura donde la interfaz de usuario, la lógica de negocio y el acceso a datos forman una única unidad de ejecución.
* **Microservicios:** Arquitectura distribuida que descompone el sistema en servicios independientes y acoplados de forma débil comunicados por APIs o colas.

| Dimensión de Evaluación | El Mega-edificio (Monolítico) | La Ciudad (Microservicios / Distribuido) |
| :--- | :--- | :--- |
| **Complejidad Operativa** | Baja (un solo artefacto de despliegue) | Alta (múltiples nodos, red e infraestructura) |
| **Límites de Escalabilidad** | Limitada al hardware físico de una máquina | Prácticamente infinita (escalado horizontal) |
| **Punto Único de Fallo** | Presente (un error detiene todo el sistema) | Ausente (fallos aislados en nodos independientes) |
| **Agilidad de Despliegue** | Lenta y rígida (despliegue del bloque entero) | Rápida y flexible (despliegues independientes) |

> *El límite físico del hardware en un monolito sucede cuando la demanda del sistema supera la CPU y RAM máximas del nodo único, exigiendo un escalado vertical costoso y limitado.*

---

### Diseño de APIs REST
* **API REST:** Estilo arquitectónico basado en HTTP que gestiona recursos mediante URLs unívocas y datos legibles en formato JSON.

#### Componentes básicos del formato REST:
1. **Punto final URL:** Enlace formateado con sustantivos en plural que representa el recurso accedido (ej. `/surveys`).
2. **Verbo HTTP:** Comando que especifica la acción requerida sobre el recurso.
3. **Cuerpo (*Payload JSON*):** Mensaje con los atributos necesarios para crear o modificar el recurso.

| Verbo HTTP | Función CRUD Correspondiente | ¿Es Idempotente? |
| :--- | :--- | :--- |
| **GET** | Leer / Consultar recursos | **Sí** |
| **POST** | Crear un nuevo recurso | **No** |
| **PUT** | Actualizar recurso completo o crearlo | **Sí** |
| **DELETE** | Eliminar el recurso especificado | **Sí** |
| **PATCH** | Actualizar parcialmente un recurso | **No** |

| Código de Estado HTTP | Significado Exacto |
| :--- | :--- |
| **`200 OK`** | La solicitud fue exitosa. |
| **`301 Moved Permanently`** | El recurso se ha movido permanentemente de ubicación. |
| **`401 Unauthorized`** | El servidor requiere autenticación previa del cliente. |
| **`403 Forbidden`** | Cliente autenticado pero sin permisos para acceder al recurso. |
| **`404 Not Found`** | Recurso no encontrado en el servidor. |
| **`500 Internal Server Error`** | Error interno no controlado en el código del servidor. |
| **`503 Service Unavailable`** | Servidor no disponible por sobrecarga o mantenimiento. |

---

### Idempotencia en Entornos Distribuidos
* **Idempotencia:** Propiedad donde ejecutar una operación múltiples veces produce exactamente el mismo resultado final que ejecutarla una sola vez.

En redes con timeouts o fallas, los reintentos automáticos de peticiones no idempotentes (como `POST /pagar`) generan cobros duplicados, descuento doble de stock e inconsistencias.

**Solución arquitectónica:** Consiste en incluir una cabecera `Idempotency-Key` con un identificador UUID. El servidor valida la clave en base de datos; si no existe, procesa la transacción y la almacena con la restricción `UNIQUE`. Si la clave ya fue registrada, devuelve la respuesta previa sin reejecutar la lógica de negocio.

---

## 1.2. Unidad II: Comunicación en Sistemas Distribuidos

### Patrones de Comunicación en Microservicios
* **API Gateway:** Punto de entrada unificado que centraliza autenticación, balanceo de carga y traducción de protocolos en microservicios.
* **Orquestación (Patrón SAGA):** Modelo con un controlador centralizado que coordina transacciones locales ejecutando acciones compensatorias ante fallos del sistema.
* **Coreografía:** Modelo descentralizado donde los microservicios intercambian eventos de dominio a través de un Message Broker sin orquestador central.

| Enfoque | Comunicación Directa | Comunicación vía API Gateway |
| :--- | :--- | :--- |
| **Arquitectura** | El cliente llama individualmente a cada microservicio. | El cliente interactúa con una entrada unificada centralizada. |
| **Acoplamiento** | Alto entre el cliente y las direcciones IP/puertos. | Débil; aísla la estructura interna de la red. |
| **Punto de Control** | Descentralizado en cada microservicio. | Centralizado (autenticación, balanceo y traducción). |

#### Descubrimiento de Servicios (*Service Discovery*):
* **Server-Side:** Un router o balanceador intermedio recibe la petición, consulta el registro de servicios y redirige el tráfico al nodo disponible.
* **Client-Side:** El cliente consulta el registro de nombres, obtiene las instancias activas y selecciona el destino (ej. Framework Eureka / Ribbon de Netflix).

---

### Procesos Remotos en Java (RMI)
* **Java RMI:** Middleware de objetos distribuidos en Java para invocar métodos remotos con la misma sintaxis que llamadas locales.
* **Stub:** Proxy local en el cliente que empaqueta parámetros y delega llamadas remotas a la capa inferior.
* **Skeleton:** Receptor en el servidor que desempaqueta peticiones, invoca el objeto real y devuelve la respuesta serializada.
* **Marshalling:** Proceso de empaquetar y serializar parámetros u objetos en un flujo binario para su transmisión de red.
* **Unmarshalling:** Proceso de desempaquetar y deserializar un flujo binario para reconstruir objetos en la Máquina Virtual receptora.

#### Arquitectura en 3 capas de RMI:
1. **Capa 1 (*Stubs & Skeletons*):** Intercepción de llamadas a métodos y despacho hacia la red.
2. **Capa 2 (*Remote Reference Layer - RRL*):** Gestión semántica de referencias remotas (comunicación unicast).
3. **Capa 3 (*Transporte TCP/IP y JRMP*):** Conexiones por sockets utilizando el protocolo binario *Java Remote Method Protocol*.

> *El servicio de nombrado **`rmiregistry`** (puerto TCP 1099 por defecto) mantiene un registro de nombres. El servidor asocia su Stub con `bind()` o `rebind()`, y el cliente obtiene la referencia remota ejecutando `lookup()`.*

---

### Estudio Comparativo: HTTP/1.1, HTTP/2, REST y gRPC
* **Limitaciones de HTTP/1.1:** Texto plano ASCII, flujo secuencial de peticiones, sobrecarga por múltiples conexiones TCP y bloqueo de cabeza de línea (*Head-Of-Line Blocking*).
* **Innovaciones de HTTP/2:** Enmarcado binario, compresión de cabeceras HPACK, Server Push y multiplexación para transmitir flujos paralelos en una única conexión TCP.
* **gRPC:** Framework RPC de alto rendimiento desarrollado por Google que emplea HTTP/2 y Protocol Buffers para comunicación.
* **Protocol Buffers (`.proto`):** Lenguaje de definición de interfaz (IDL) que estructura datos en formato binario compacto y genera código nativo.

> **Métrica de Rendimiento:** El uso de gRPC reduce hasta un **90%** el consumo de red en comparación con REST/JSON y disminuye el uso de CPU al evitar el parseo de texto plano.

#### Patrones de Streaming en gRPC:
1. **Flujo Unario:** Petición única y respuesta única.
2. **Server Streaming:** Petición única y flujo continuo de respuestas del servidor.
3. **Client Streaming:** Flujo continuo de peticiones del cliente y respuesta única.
4. **Streaming Bidireccional:** Transmisión simultánea bidireccional entre cliente y servidor.

| Dimensión Técnica | API RESTful | gRPC API |
| :--- | :--- | :--- |
| **Enfoque de Diseño** | Orientado a Entidades (Recursos / URLs) | Orientado a Servicios (Funciones / Métodos) |
| **Protocolo de Red** | HTTP/1.1 (predominante) | HTTP/2 (obligatorio con multiplexación) |
| **Formato Serialización** | JSON / XML (Texto plano) | Protocol Buffers (Binario compacto) |
| **Nivel Acoplamiento** | Débil (Evolución independiente) | Fuerte (Contrato `.proto` compartido) |
| **Modelos Comunicación**| Unario (Petición/Respuesta) | Unario, Server/Client y Streaming Bidireccional |
| **Casos de Uso Óptimos** | APIs públicas e interfaces web frontend | Comunicación inter-microservicios de alto rendimiento |

> **Patrón Arquitectónico:** Usar un **API Gateway** que consuma REST/JSON para clientes externos y traduzca las peticiones a gRPC para la comunicación interna entre microservicios.

* **HTTPS:** Protocolo de comunicación segura que combina HTTP sobre capas TLS/SSL para garantizar cifrado y autenticación de canal.

---

## 1.3. Unidad III: Sincronización y Concurrencia en Entornos Distribuidos

### Relojes Lógicos y Ordenamiento de Eventos
* **Relojes Lógicos de Lamport:** Mecanismo que asigna marcas de tiempo monótonas crecientes a eventos para establecer un ordenamiento causal distribuido.

---

### Exclusión Mutua en Sistemas Distribuidos
* **Exclusión Mutua Distribuida:** Mecanismo que garantiza el acceso exclusivo de un proceso a la sección crítica sin utilizar memoria compartida.
* **Coordinador Central:** Algoritmo donde un servidor único gestiona las peticiones de acceso mediante una cola de solicitudes centralizada.
* **Algoritmo Ricart-Agrawala:** Algoritmo distribuido basado en difusión con marcas de tiempo de Lamport que requiere aprobación de todos los nodos.
* **Algoritmo Basado en Token:** Mecanismo en anillo lógico donde circula un token único que autoriza el acceso a la sección crítica.

#### Requisitos fundamentales:
1. **Exclusión Mutua:** Solo un proceso a la vez en la sección crítica.
2. **Progreso:** Si la sección crítica está libre, un solicitante debe poder ingresar.
3. **Ausencia de Inanición:** Ningún proceso espera indefinidamente.
4. **Equidad:** Las solicitudes se atienden en un orden justo.
5. **Tolerancia a Fallos:** El sistema sobrevive a caídas de nodos o fallas de red.

| Método | Coordinador Central | Cantidad de Mensajes | Tolerancia a Fallos |
| :--- | :--- | :--- | :--- |
| **Coordinador Central** | Sí (Servidor único) | Baja ($3$ mensajes) | Baja (Punto único de fallo) |
| **Ricart-Agrawala** | No (Distribuido) | Alta ($2 \times (N - 1)$) | Media (Un nodo caído bloquea la red) |
| **Basado en Token** | No (Anillo lógico) | Variable ($1$ a $N - 1$) | Media (Pérdida de token requiere regeneración) |

---

### Mecanismos Modernos de Bloqueo Distribuido
Un Mutex local en memoria no previene condiciones de carrera en múltiples contenedores o pods de Kubernetes porque cada instancia posee memoria RAM aislada.

La práctica industrial utiliza un servidor centralizado como **Redis (Redlock)**. El microservicio solicita un candado especificando una clave y un tiempo de expiración (*Time-To-Live - TTL*) que evita bloqueos permanentes (*deadlocks*). El bloqueo se libera obligatoriamente dentro de un bloque `finally`.

* **Sistemas de infraestructura para exclusión mutua:** Redis (Redlock), ZooKeeper, etcd y Consul.

---

# 2. SEGUNDO PARCIAL: ALMACENAMIENTO, NUBE, CONTENEDORES, SEGURIDAD Y RENDIMIENTO (UNIDADES IV A VIII)

## 2.1. Unidad IV: Almacenamiento Distribuido y Algoritmos de Consenso

### Bases de Datos NoSQL
* **Base de Datos NoSQL:** Sistemas de almacenamiento no relacionales diseñados para alta escalabilidad horizontal, alta disponibilidad y esquemas de datos flexibles.
* **MongoDB:** Base de datos NoSQL orientada a documentos JSON/BSON que ofrece consistencia fuerte mediante nodos primarios.
* **Apache Cassandra:** Base de datos NoSQL orientada a columnas anchas con arquitectura Peer-to-Peer y consistencia eventual.

| Característica | MongoDB | Apache Cassandra |
| :--- | :--- | :--- |
| **Modelo de Datos** | Orientado a Documentos (JSON / BSON) | Columnas Anchas (*Wide-Column*) |
| **Arquitectura** | Réplica con nodo Primario y Secundarios | Peer-to-Peer distribuida |
| **Consistencia** | Fuerte (Lecturas y escrituras en el Primario) | Eventual |

> *(Nota: Para el estudio completo y detallado de comandos, operadores y ejercicios prácticos de MongoDB, consultar la [Sección 3: Guía Completa y Práctica de MongoDB](#3-guía-completa-y-práctica-de-mongodb-sintaxis-estructura-y-ejemplos-de-examen)).*

---

### Algoritmos de Consenso Distribuido
* **Consenso Distribuido:** Proceso mediante el cual múltiples nodos independientes de un sistema alcanzan un acuerdo sobre un estado o valor.
* **Algoritmo RAFT:** Algoritmo de consenso distribuido centrado en la elección de un líder para gestionar la replicación de logs.
* **Algoritmo PAXOS:** Algoritmo de consenso distribuido diseñado para alcanzar acuerdos sobre valores en entornos con fallos de red.

| Dimensión | RAFT | PAXOS |
| :--- | :--- | :--- |
| **Diseño y Enfoque** | Orientado a líder fuerte y comprensibilidad | Orientado a fases de propuesta y aceptación |
| **Gestión de Estado** | Replicación de logs secuenciales | Acuerdo sobre valores individuales |

---

## 2.2. Unidad V: Cloud Computing

### Plataformas y Servicios en la Nube
* **Cloud Computing:** Modelo de entrega de recursos de cómputo, almacenamiento y servicios a demanda a través de la red.
* **Nube Pública:** Infraestructura de computación en la nube compartida y gestionada por un proveedor accesible a través de Internet.
* **Nube Privada:** Infraestructura de computación utilizada exclusivamente por una sola organización para mantener el control sobre los recursos.
* **Nube Híbrida:** Entorno que integra nubes públicas y privadas permitiendo compartir datos y aplicaciones según las necesidades.

| Modelo de Servicio | Descripción de Provisión |
| :--- | :--- |
| **IaaS (Infraestructura como Servicio)** | Provisión de recursos fundamentales de cómputo, almacenamiento y redes virtuales. |
| **PaaS (Plataforma como Servicio)** | Entorno de desarrollo y ejecución de aplicaciones sin gestionar la infraestructura subyacente. |
| **SaaS (Software como Servicio)** | Aplicaciones de software completas y listas para consumir por el usuario final. |

* **Proveedores comerciales de la industria:** Amazon Web Services (AWS), Google Cloud Platform (GCP) y Microsoft Azure.

---

## 2.3. Unidad VI: Virtualización y Contenedores

### Virtualización Tradicional vs. Contenedores
* **Virtualización Tradicional:** Abstracción de hardware mediante un Hipervisor para ejecutar múltiples sistemas operativos aislados con recursos reservados.
* **Docker:** Plataforma de software para construir y ejecutar aplicaciones en contenedores portables que comparten el kernel anfitrión.

| Dimensión | Virtualización Tradicional (VMware / VirtualBox) | Contenedores (Docker) |
| :--- | :--- | :--- |
| **Capa de Abstracción** | Hardware completo vía Hipervisor | Kernel del Sistema Operativo anfitrión |
| **Sistema Operativo** | SO Invitado completo por máquina virtual | Comparte el Kernel del anfitrión |
| **Tiempo de Arranque** | Minutos | Segundos |
| **Consumo de Recursos**| Alto (RAM reservada por VM) | Bajo (Comparte recursos anfitrión) |

---

### Arquitectura y Componentes de Docker
* **Imagen:** Plantilla inmutable de solo lectura compuesta por capas que contiene código y dependencias.
* **Contenedor:** Instancia ejecutable aislada creada a partir de una imagen.
* **Dockerfile:** Archivo con instrucciones secuenciales para construir una imagen reproducible.
* **Registro (*Registry*):** Servicio centralizado para almacenar y distribuir imágenes (ej. Docker Hub).
* **Volumen:** Mecanismo para persistir datos fuera del ciclo de vida del contenedor.
* **Red:** Aísla y conecta la comunicación entre contenedores.

$$\text{Ciclo de Vida: Código Fuente} \longrightarrow \text{Dockerfile} \longrightarrow \text{Build (Imagen)} \longrightarrow \text{Registry} \longrightarrow \text{Run (Contenedor)}$$

---

## 2.4. Unidad VII: Seguridad en Programación Distribuida

### Autenticación y Autorización
* **Autenticación:** Proceso de verificación rigurosa para validar la identidad pretendida por un usuario o sistema en la red.
* **Autorización:** Proceso de comprobación de derechos y permisos asignados a una identidad autenticada sobre recursos específicos.

---

### JWT (JSON Web Tokens) en Node.js
* **JWT (JSON Web Token):** Estándar abierto de token compacto y autocontenido firmado criptográficamente para autenticación stateless entre partes.

#### Estructura de un JWT:
1. **Header:** Especifica el algoritmo de firma (`HS256`) y el tipo de token (`JWT`).
2. **Payload:** Contiene las declaraciones (*claims*) con los datos de usuario (`sub`, `role`, `iss`, `iat`, `exp`).
3. **Signature:** Firma digital que garantiza que el token no ha sido alterado.

> **Flujo Stateless en Node.js/Express:** El cliente envía sus credenciales al endpoint de login. El servidor genera un JWT firmado y lo devuelve. En subsiguientes peticiones, el cliente adjunta el token en la cabecera `Authorization: Bearer <token>`. Un middleware de Express valida criptográficamente la firma sin requerir consultas de estado a la base de datos.

---

## 2.5. Unidad VIII: Rendimiento y Escalabilidad

### Escalabilidad en Sistemas Distribuidos
* **Escalabilidad:** Capacidad de un sistema informático para manejar un incremento de carga adaptando sus recursos sin perder rendimiento.
* **Escalabilidad Vertical:** Aumento de CPU y RAM en un servidor único, limitado por hardware físico y altos costos.
* **Escalabilidad Horizontal:** Adición de múltiples nodos a la red distribuida para repartir la carga de procesamiento de forma ilimitada.

---

### Métricas de Rendimiento
* **Latencia:** Tiempo transcurrido entre el envío de una solicitud y la recepción de su respuesta.
* **Ancho de Banda:** Capacidad máxima de transferencia de datos a través de un canal de red.
* **Throughput:** Cantidad de transacciones o peticiones procesadas con éxito por unidad de tiempo.

**Estrategias de Optimización:** Uso de balanceadores de carga para distribuir el tráfico, implementación de capas de almacenamiento en caché para acelerar lecturas repetitivas y redundancia de datos para asegurar tolerancia a fallos.

---

# 3. GUÍA COMPLETA Y PRÁCTICA DE MONGODB (SINTAXIS, ESTRUCTURA Y EJEMPLOS DE EXAMEN)

En MongoDB, la interacción se realiza mediante la consola interactiva (**`mongosh`**). Casi todas las operaciones siguen la regla de oro:

$$\mathbf{db.coleccion.metodo(\; \underbrace{\{ \text{filtro / condición} \}}_{\text{¿A quiénes?}}, \quad \underbrace{\{ \text{acción o proyección} \}}_{\text{¿Qué les hago o qué muestro?}} \;)}$$

---

## 3.1. Gestión de Bases de Datos y Colecciones (DDL)

| Acción | Comando | Ejemplo |
| :--- | :--- | :--- |
| **Listar bases de datos** | `show dbs` | `show dbs` |
| **Crear o seleccionar base** | `use <nombre_db>` | `use universidad` |
| **Ver base actual** | `db` | `db` |
| **Eliminar base actual** | `db.dropDatabase()` | `db.dropDatabase()` |
| **Listar colecciones** | `show collections` | `show collections` |
| **Crear colección explícita** | `db.createCollection("<nombre>")` | `db.createCollection("estudiantes")` |
| **Eliminar una colección** | `db.<coleccion>.drop()` | `db.estudiantes.drop()` |

> **Comportamiento dinámico:** Al ejecutar `use universidad` y realizar un `insertOne`, MongoDB crea la base de datos y la colección automáticamente si no existían previamente.

---

## 3.2. Inserción de Documentos (Create)

### A. Insertar un único documento (`insertOne`)
* **Estructura:**
  $$\mathbf{db.coleccion.insertOne(\{ campo1: valor1, campo2: valor2, \dots \})}$$
* **Ejemplo:**
```javascript
db.estudiantes.insertOne({
  nombre: "juan perez",
  edad: 22,
  email: "juan@gmail.com",
  carrera: "Sistemas"
})
```

### B. Insertar múltiples documentos (`insertMany`)
* **Estructura:**
  $$\mathbf{db.coleccion.insertMany([ \; \{ \dots \}, \; \{ \dots \} \; ])}$$
* **Ejemplo:**
```javascript
db.estudiantes.insertMany([
  { nombre: "maria lopez", edad: 20, email: "maria@gmail.com" },
  { nombre: "carlos gomez", edad: 25, email: "carlos@gmail.com" }
])
```

---

## 3.3. Consultas y Búsquedas (Read)

Estructura general:
$$\mathbf{db.coleccion.find(\; \{ \text{filtro} \}, \; \{ \text{proyección} \} \; )}$$

* **Consultar todos los documentos:**
```javascript
db.estudiantes.find()
db.estudiantes.find().pretty() // Formateado legible
```

* **Buscar el primero que coincida (`findOne`):**
```javascript
db.estudiantes.findOne({ email: "juan@gmail.com" })
```

---

### Operadores de Comparación

| Operador | Significado | Estructura / Ejemplo |
| :--- | :--- | :--- |
| **`$eq`** | Igual a | `{ edad: { $eq: 22 } }` (o `{ edad: 22 }`) |
| **`$ne`** | Distinto de | `{ carrera: { $ne: "Medicina" } }` |
| **`$gt`** | Mayor que ($>$) | `{ edad: { $gt: 21 } }` |
| **`$gte`** | Mayor o igual ($\ge$) | `{ edad: { $gte: 18 } }` |
| **`$lt`** | Menor que ($<$) | `{ edad: { $lt: 25 } }` |
| **`$lte`** | Menor o igual ($\le$) | `{ edad: { $lte: 30 } }` |
| **`$in`** | Dentro del array | `{ ciudad: { $in: ["Mendoza", "San Juan"] } }` |
| **`$nin`** | Fuera del array | `{ edad: { $nin: [18, 19, 20] } }` |

* **Ejemplo de rango (entre 18 y 25 años inclusive):**
```javascript
db.estudiantes.find({
  edad: { $gte: 18, $lte: 25 }
})
```

---

### Operadores Lógicos

| Operador | Estructura | Ejemplo |
| :--- | :--- | :--- |
| **`$and`** | `{ $and: [ {cond1}, {cond2} ] }` | `db.estudiantes.find({ $and: [ { carrera: "Sistemas" }, { edad: { $gte: 20 } } ] })` |
| **`$or`** | `{ $or: [ {cond1}, {cond2} ] }` | `db.estudiantes.find({ $or: [ { edad: { $lt: 18 } }, { edad: { $gt: 60 } } ] })` |
| **`$not`** | `{ campo: { $not: {cond} } }` | `db.estudiantes.find({ edad: { $not: { $gt: 25 } } })` |
| **`$nor`** | `{ $nor: [ {cond1}, {cond2} ] }` | `db.estudiantes.find({ $nor: [ { carrera: "Sistemas" }, { activo: false } ] })` |

---

### Operadores de Elementos y Texto

* **Existencia de un campo (`$exists`):**
```javascript
db.estudiantes.find({ telefono: { $exists: true } })
```

* **Expresiones regulares (`$regex`):**
```javascript
// Nombres que comiencen con "juan" sin distinguir mayúsculas ('i')
db.estudiantes.find({ nombre: { $regex: /^juan/i } })
```

---

### Proyecciones (Filtrar campos visibles)
* `1` = Mostrar | `0` = Ocultar.
* El campo `_id` se muestra siempre por defecto salvo que se declare `_id: 0`.

```javascript
// Mostrar solo nombre y email, excluyendo _id
db.estudiantes.find(
  { carrera: "Sistemas" },
  { nombre: 1, email: 1, _id: 0 }
)
```

---

### Modificadores de Resultados

```javascript
db.estudiantes.find().sort({ edad: -1 })          // Orden descendente (-1) o ascendente (1)
db.estudiantes.find().limit(5)                   // Primeros 5 documentos
db.estudiantes.find().skip(10)                   // Saltear los 10 primeros
db.estudiantes.countDocuments({ edad: { $gte: 18 } }) // Contar cantidad de documentos
```

---

## 3.4. Consultas en Campos Anidados y Arrays

Documento de ejemplo:
```json
{
  "nombre": "Ana Gomez",
  "direccion": { "ciudad": "Mendoza", "cp": 5500 },
  "materias": ["Redes", "Sistemas Distribuidos", "Bases de Datos"]
}
```

* **Campo anidado (*Dot notation* con comillas obligatorias):**
```javascript
db.estudiantes.find({ "direccion.ciudad": "Mendoza" })
```

* **Elemento dentro de un array:**
```javascript
db.estudiantes.find({ materias: "Sistemas Distribuidos" })
```

* **Todos los elementos dentro de un array (`$all`):**
```javascript
db.estudiantes.find({ materias: { $all: ["Redes", "Bases de Datos"] } })
```

* **Longitud del array (`$size`):**
```javascript
db.estudiantes.find({ materias: { $size: 3 } })
```

---

## 3.5. Actualización de Documentos (Update)

Estructura:
$$\mathbf{db.coleccion.updateOne(\; \{ \text{filtro} \}, \; \{ \mathbf{\$operador}: \{ \text{modificaciones} \} \} \; )}$$

### Operadores de Campos

#### A. `$set` (Modifica valor o agrega el campo si no existía)
```javascript
db.estudiantes.updateOne(
  { email: "juan@gmail.com" },
  { $set: { edad: 18, activo: true } }
)
```

#### B. `$unset` (Elimina un campo del documento)
```javascript
db.estudiantes.updateOne(
  { email: "juan@gmail.com" },
  { $unset: { telefono: "" } }
)
```

#### C. `$inc` (Incrementa o decrementa valores numéricos)
```javascript
db.estudiantes.updateOne(
  { email: "juan@gmail.com" },
  { $inc: { edad: 1 } } // -1 para restar
)
```

#### D. `$rename` (Renombra un campo)
```javascript
db.estudiantes.updateMany(
  {},
  { $rename: { "mail": "email" } }
)
```

---

### Operadores de Arrays en Update

| Operador | Acción | Ejemplo |
| :--- | :--- | :--- |
| **`$push`** | Agrega elemento al final | `db.estudiantes.updateOne({ email: "juan@gmail.com" }, { $push: { materias: "Distribuidos" } })` |
| **`$addToSet`** | Agrega solo si **no existe** (evita duplicados) | `db.estudiantes.updateOne({ email: "juan@gmail.com" }, { $addToSet: { materias: "Redes" } })` |
| **`$pull`** | Quita elementos que coincidan | `db.estudiantes.updateOne({ email: "juan@gmail.com" }, { $pull: { materias: "Redes" } })` |
| **`$pop`** | Elimina último (`1`) o primero (`-1`) | `db.estudiantes.updateOne({ email: "juan@gmail.com" }, { $pop: { materias: 1 } })` |

---

### Modificación Masiva y Upsert

* **`updateMany`:** Modifica todos los documentos que cumplan la condición.
```javascript
db.estudiantes.updateMany(
  { carrera: "Sistemas" },
  { $set: { facultad: "Ingeniería" } }
)
```

* **Opción `{ upsert: true }`:** Inserta el documento si no existe ningún registro que coincida con el filtro.
```javascript
db.estudiantes.updateOne(
  { email: "nuevo@gmail.com" },
  { $set: { nombre: "Nuevo Alumno", edad: 19 } },
  { upsert: true }
)
```

---

## 3.6. Eliminación de Documentos (Delete)

* **Eliminar un solo documento (`deleteOne`):**
```javascript
db.estudiantes.deleteOne({ email: "juan@gmail.com" })
```

* **Eliminar múltiples documentos por condición (`deleteMany`):**
```javascript
db.estudiantes.deleteMany({ edad: { $lt: 18 } })
```

* **Vaciar toda la colección:**
```javascript
db.estudiantes.deleteMany({})
```

---

## 3.7. Framework de Agregación (`aggregate`)

Procesa los documentos mediante un pipeline de etapas secuenciales:

$$\mathbf{db.coleccion.aggregate([ \; \{ \mathbf{\$match} \}, \; \{ \mathbf{\$group} \}, \; \{ \mathbf{\$sort} \} \; ])}$$

### Etapas principales:
1. **`$match`:** Filtra los documentos que pasan a la siguiente etapa.
2. **`$group`:** Agrupa por una clave (`_id`) y calcula acumuladores:
   * `$sum: 1` (cuenta documentos) o `$sum: "$campo"` (suma valores).
   * `$avg: "$campo"` (promedio).
   * `$max: "$campo"` / `$min: "$campo"`.
3. **`$sort`:** Ordena el resultado de la agregación.
4. **`$unwind`:** Descompone un array para generar un documento individual por cada elemento.

* **Ejemplo 1: Cantidad de alumnos por carrera:**
```javascript
db.estudiantes.aggregate([
  {
    $group: {
      _id: "$carrera",
      totalAlumnos: { $sum: 1 }
    }
  }
])
```

* **Ejemplo 2: Promedio de edad en la carrera "Sistemas":**
```javascript
db.estudiantes.aggregate([
  { $match: { carrera: "Sistemas" } },
  {
    $group: {
      _id: "$carrera",
      promedioEdad: { $avg: "$edad" },
      edadMaxima: { $max: "$edad" }
    }
  }
])
```

* **Ejemplo 3: Desanidar array con `$unwind`:**
```javascript
db.estudiantes.aggregate([
  { $unwind: "$materias" },
  { $group: { _id: "$materias", cursantes: { $sum: 1 } } }
])
```

---

## 3.8. Índices en MongoDB

* **Crear índice simple:**
```javascript
db.estudiantes.createIndex({ email: 1 })
```
* **Crear índice único (previene duplicados):**
```javascript
db.estudiantes.createIndex({ email: 1 }, { unique: true })
```
* **Ver índices activos:**
```javascript
db.estudiantes.getIndexes()
```
* **Eliminar índice:**
```javascript
db.estudiantes.dropIndex("email_1")
```

---

## 3.9. Ejercicios Reales de Parcial Resueltos (Tema 1 y Tema 2)

### Estructura de datos dada en el examen:
* **Nombre:** `juan perez`
* **Edad:** `22`
* **Email:** `juan@gmail.com`

---

### Solución TEMA 1

**A — Cree una base de datos universidad:**
```javascript
use universidad
```

**B — Cree una colección alumnos:**
```javascript
db.createCollection("alumnos")
```

**C — Inserte un alumno con los datos dados:**
```javascript
db.alumnos.insertOne({
  nombre: "juan perez",
  edad: 22,
  email: "juan@gmail.com"
})
```

---

### Solución TEMA 2

*(Base activa: `use universidad`, colección: `estudiantes`)*

**A — Consultar todos los estudiantes:**
```javascript
db.estudiantes.find()
```

**B — Actualizar edad del documento dado de 22 a 18:**
```javascript
db.estudiantes.updateOne(
  { email: "juan@gmail.com" },
  { $set: { edad: 18 } }
)
```

**C — Eliminar este documento:**
```javascript
db.estudiantes.deleteOne({ email: "juan@gmail.com" })
```

---

# 4. CONCEPTOS Y TECNOLOGÍAS APLICADAS EN EL PROYECTO INTEGRADOR

Esta sección reúne las herramientas y decisiones técnicas implementadas en el proyecto práctico que complementan la teoría general de la materia.

---

## 4.1. Hashing de Contraseñas con Bcrypt (Qué es, Función y Uso)

* **¿Qué es `bcrypt` (`bcryptjs`)?**  
  Algoritmo criptográfico de **hashing unidireccional** diseñado específicamente para proteger contraseñas. Transforma una clave en texto plano en una cadena irreversible de longitud fija (`passwordHash`); a diferencia del cifrado simétrico/asimétrico, **no se puede desencriptar**.

* **¿Cuál es su función y por qué NO usar MD5 o SHA-256?**
  1. **Lentitud deliberada (Factor de costo / Rondas):** MD5 y SHA-256 están diseñados para ser ultrarrápidos, permitiendo que una placa de video (GPU) pruebe miles de millones de claves por segundo. `bcrypt` incorpora un factor de trabajo configurable (`BCRYPT_ROUNDS = 10`, ~80–120 ms por cálculo) que frena los ataques de fuerza bruta.
  2. **Sal aleatoria integrada (*Salt*):** Genera automáticamente una secuencia aleatoria única para cada usuario y la incrusta dentro del mismo hash resultante. Así, si dos usuarios eligen la misma contraseña, sus hashes en la base de datos son completamente distintos, anulando ataques con tablas precalculadas (*Rainbow Tables*).

* **¿Cómo lo usamos en el proyecto (`user-service`)?**
  1. **En el Registro (`POST /auth/register`):** Se ejecuta `await bcrypt.hash(password, 10)` y se persiste únicamente `passwordHash` en MongoDB (`users-db`). La contraseña original jamás se guarda y el campo `passwordHash` se filtra automáticamente al serializar respuestas JSON (`toJSON`).
  2. **En el Login (`POST /auth/login`):** Se ejecuta `await bcrypt.compare(passwordIngresada, usuario.passwordHash)`. La función extrae la sal del hash almacenado, aplica el mismo cálculo a la clave ingresada y devuelve `true` o `false` sin conocer nunca la clave original.

---

## 4.2. Locks Distribuidos en Redis (`SET NX PX`, UUID y Script Lua)

* **Propiedad del Dato (*Data Ownership*):** El cerrojo distribuido vive encapsulado dentro de `inventory-service` porque es el único propietario del stock en MongoDB.
* **Adquisición atómica (`SET lockKey ownerId NX PX 5000`):**
  * `NX` (*Not Exists*): Solo adquiere el candado si ningún otro proceso lo tiene tomado. Si está ocupado, responde de inmediato **`409 Conflict`** (*Fail-Fast*).
  * `PX 5000` (*TTL de 5 segundos*): Autodestruye la clave a los 5 segundos si el contenedor colapsa o se apaga antes de liberarla, evitando bloqueos eternos (*deadlocks*).
  * `ownerId` (`crypto.randomUUID()`): Firma única por cada intento de compra para identificar quién es dueño del candado.
* **Liberación atómica con Script Lua en bloque `finally`:**  
  Si una compra demora más de 5 segundos, su lock expira y otro comprador toma uno nuevo. Un `DEL` directo borraría por accidente el lock del segundo comprador. El **Script Lua** corre de forma **100% atómica** en el hilo único de Redis: verifica que el valor almacenado coincida con el `ownerId` actual y recién entonces ejecuta `DEL`.
* **Defensa en profundidad en MongoDB:** Además del lock en memoria, el descuento usa `findOneAndUpdate({ producto, stock: { $gt: 0 } }, { $inc: { stock: -1 } })`, impidiendo atómicamente en disco que el stock baje de `0`.

---

## 4.3. Seguridad Aplicada: RBAC, Anti-IDOR y Propagación de JWT

* **Diferencia entre `401 Unauthorized` y `403 Forbidden`:**
  * **`401` (Fallo de Autenticación):** El cliente no demostró su identidad (no envió token, está vencido por `exp`, o su firma `HS256` fue alterada).
  * **`403` (Fallo de Autorización):** El token es válido, pero el rol del usuario no tiene permisos para esa acción.
* **RBAC (*Role-Based Access Control*):** El middleware `autorizarRoles` lee el claim `role` (`USER` o `ADMIN`) directamente del JWT verificado en memoria: solo `ADMIN` puede modificar stock (`POST /api/inventario/stock`) o listar/borrar usuarios.
* **Propiedad del Recurso (Regla Anti-IDOR):** En `GET /api/usuarios/:id`, el servidor verifica que `req.user.role === 'ADMIN' || req.user.sub === req.params.id`, impidiendo que un usuario autenticado cambie el ID en la URL para ver perfiles ajenos.
* **Propagación de Token (*Zero-Trust*):** Al recibir `POST /api/comprar`, `checkout-service` valida el JWT y lo reenvía en el header `Authorization: Bearer <token>` hacia `inventory-service`, quien vuelve a verificar la firma y el rol antes de tocar el stock.

---

## 4.4. Resiliencia HTTP, Timeouts (`AbortController`) y Fallos Parciales

* **Corte por Timeout con `AbortController` (`3000 ms`):** `checkout-service` limita la espera hacia `inventory-service` a **3 segundos**. Si Inventario está caído o saturado, cancela la petición y devuelve **`503 Service Unavailable`** evitando colgar hilos y sockets.
* **Relación de diseño `Timeout (3s) < TTL Redis (5s)`:** El corte de Checkout ocurre antes de que expire el candado en Redis, evitando dejar peticiones externas colgadas más allá de la ventana del lock.
* **Fallo Parcial Distribuido:** Ocurre si `inventory-service` descuenta el stock pero la red se corta antes de entregar el `200 OK` a Checkout. Se resuelve productivamente con cabeceras **`Idempotency-Key` (UUID)** y **Patrón Saga** (transacción compensatoria que repone `+1` al stock).

---

## 4.5. Docker Compose: Red Interna, DNS, Healthchecks y Volúmenes

* **Red privada `backend-net` y DNS interno:** Cada contenedor tiene su propio `localhost` aislado. Por eso los servicios se llaman por su **nombre de servicio** (`http://inventory-service:3001`, `mongodb://users-db:27017`, `redis://redis:6379`), resuelto por el DNS interno de Docker. Las bases de datos no publican `ports` al host por seguridad perimetral.
* **Healthchecks y orden de arranque:** Mediante `depends_on` con `condition: service_healthy`, Express recién inicia cuando sus instancias de MongoDB y Redis responden pings saludables.
* **Volúmenes nombrados (`down` vs `down -v`):** `users_mongo_data` e `inventory_mongo_data` persisten los datos fuera del contenedor. `docker compose down` conserva los datos; `docker compose down -v` borra también los volúmenes.

---

## 4.6. Teorema CAP, Ley de Little, Percentiles y Observabilidad

* **Teorema CAP en el sistema:** Ante una partición de red ($P$), el subsistema de compras e inventario prioriza **Consistencia ($CP$)** (prefiere rechazar con `409`/`503` antes que sobrevender), mientras que la validación local de JWT prioriza **Disponibilidad ($AP$)** (permite seguir comprando aunque caiga `user-service`).
* **Ley de Little ($L = \lambda \times W$):** La cantidad de peticiones concurrentes retenidas en memoria ($L$) crece proporcionalmente a la tasa de llegadas ($\lambda$) por el tiempo de respuesta ($W$). Si $W$ sube sin timeouts cortos, el servidor agota su RAM.
* **Percentiles de Latencia ($P95, P99$) vs Promedio:** El promedio esconde demoras extremas; $P95$ y $P99$ miden el tiempo máximo que experimenta el 95% y el 99% del tráfico real.
* **Winston y Swagger UI (OpenAPI 3.0):** `winston` genera logs estructurados (`info`, `warn`, `error`) con marca temporal para trazabilidad distribuida; `swagger-ui-express` documenta contratos y esquemas JWT interactivos en `/api-docs`.
