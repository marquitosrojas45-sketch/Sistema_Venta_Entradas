# Índice Maestro de Documentación (`documentacion/`)

Esta carpeta organiza toda la documentación técnica, de defensa oral, de modificaciones prácticas y de estudio teórico en **5 subcarpetas temáticas sin archivos duplicados**, para encontrar cualquier tema en segundos.

---

## 1. Arquitectura y Diseño del Sistema (`01-arquitectura-y-diseno/`)
Documentos sobre desacoplamiento, límites de dominio (DDD), comunicación entre servicios, fallos parciales, tiempos/timeouts y métricas.

* [`diagrama-arquitectura.drawio`](01-arquitectura-y-diseno/diagrama-arquitectura.drawio) — Diagrama editable en Draw.io de la topología final con `backend-net`, microservicios, bases MongoDB y Redis.
* [`analisis-acoplamiento.md`](01-arquitectura-y-diseno/analisis-acoplamiento.md) — Evolución desde el monolito, desacoplamiento de datos/concurrencia/identidad, matriz de propiedad de datos y métricas ($C_a, C_e, I$).
* [`checklist-validacion-limites.md`](01-arquitectura-y-diseno/checklist-validacion-limites.md) — Validación de 9 criterios Domain-Driven Design (DDD) aplicada a cada microservicio.
* [`comunicacion-servicios.md`](01-arquitectura-y-diseno/comunicacion-servicios.md) — Contratos HTTP REST, diagramas de secuencia, semántica de errores (`400`, `404`, `409`, `503`) y análisis de fallos parciales.
* [`TEORIA_Y_ARQUITECTURA_PROYECTO.md`](01-arquitectura-y-diseno/TEORIA_Y_ARQUITECTURA_PROYECTO.md) / [`.pdf`](01-arquitectura-y-diseno/TEORIA_Y_ARQUITECTURA_PROYECTO.pdf) — Especificación técnica integral, tabla de **todos los tiempos/TTLs/Timeouts del código**, estrategia para **miles de peticiones simultáneas** y **métricas de rendimiento**.

---

## 2. Documentación Completa de Cada Microservicio (`02-microservicios/`)
Especificación simple, clara y completa de cada servicio (responsabilidades, qué queda fuera, tecnologías, flujos paso a paso, endpoints RBAC y variables):

* [`responsabilidades-usuarios.md`](02-microservicios/responsabilidades-usuarios.md) — `user-service` (`:3000`, Bcrypt 10 rondas, emisión JWT y Anti-IDOR).
* [`responsabilidades-inventario.md`](02-microservicios/responsabilidades-inventario.md) — `inventory-service` (`:3001`, MongoDB, Lock en Redis con TTL 5s y Script Lua).
* [`responsabilidades-checkout.md`](02-microservicios/responsabilidades-checkout.md) — `checkout-service` (`:3002`, orquestador *stateless*, propagación JWT y timeout 3s).

---

## 3. Defensa Oral y Presentación — Fase 1 (`03-defensa-oral-y-presentacion/`)
Material específico para las preguntas orales y la exposición del Trabajo Práctico Integrador:

* [`detalle-proyecto-y-defensa.md`](03-defensa-oral-y-presentacion/detalle-proyecto-y-defensa.md) / [`.pdf`](03-defensa-oral-y-presentacion/detalle-proyecto-y-defensa.pdf) — Diccionario simple + las **30 preguntas y respuestas cortas (26 a 30 palabras cada una)** divididas en 7 bloques.
* [`Guia_Preguntas_Defensa.pdf`](03-defensa-oral-y-presentacion/Guia_Preguntas_Defensa.pdf) — Hoja imprimible (2 carillas) únicamente con los enunciados numerados (`P.1` a `P.30`) y casillas `[ ]` para autoevaluarse.
* [`Presentacion_Venta_Simple.pdf`](03-defensa-oral-y-presentacion/Presentacion_Venta_Simple.pdf) — Presentación ejecutiva visual de 4 diapositivas del proyecto.
* [`GUIA_README.md`](03-defensa-oral-y-presentacion/GUIA_README.md) — Índice rápido por número de línea para ubicar cada sección del [`README.md`](../../README.md) principal.

---

## 4. Estudio Teórico para el Examen Final (`04-estudio-teorico-examen-final/`)
Resumen de toda la teoría de la cátedra (Unidades I a VIII), guía completa de comandos de MongoDB (`mongosh`) y tecnologías aplicadas en el proyecto (`bcrypt`, Lua en Redis, RBAC, Docker Compose, CAP, Ley de Little):

* [`ResumenFinalProgramacionDistribuida.pdf`](04-estudio-teorico-examen-final/ResumenFinalProgramacionDistribuida.pdf) — Resumen completo en PDF manteniendo su formato original.
* [`RESUMEN_FINAL_PROGRAMACION_DISTRIBUIDA.md`](04-estudio-teorico-examen-final/RESUMEN_FINAL_PROGRAMACION_DISTRIBUIDA.md) — Versión en Markdown con buscador rápido (`Ctrl + F`).

---

## 5. Casos de Modificación en Vivo y Mapa de Código — Fase 2 del Oral (`05-casos-modificacion-oral/`)
Instructivo práctico para cuando el tribunal pide tocar un parámetro del código o entorno en vivo, ubicar dónde está cada archivo técnico, mostrar cómo reacciona el sistema y restaurarlo:

* [`mapa-archivos-codigo.md`](05-casos-modificacion-oral/mapa-archivos-codigo.md) / [`.pdf`](05-casos-modificacion-oral/mapa-archivos-codigo.pdf) — Mapa completo de qué contiene cada `index.js`, `logger.js`, `.env`, `docker-compose.yml`, `Dockerfile`, `package.json` y `tests/` con líneas exactas.
* [`guia-modificaciones-en-vivo.md`](05-casos-modificacion-oral/guia-modificaciones-en-vivo.md) / [`.pdf`](05-casos-modificacion-oral/guia-modificaciones-en-vivo.pdf) — **14 casos prácticos** con archivo y número de línea exactos (priorizando `checkout-service`, más `inventory-service`, `user-service`, `.env` y `docker-compose.yml`), comando `--build`, reacción HTTP esperada y solución.

---

## Accesos Rápidos de la Raíz
* [`README/` (Versión modular dividida en subcarpetas)](../README/INDICE.md)
* [`evidencias/` (30 capturas renombradas y clasificadas)](../evidencias/README.md)
* [`trabajosPracticos/` (Consignas y evolución TP1–TP7)](../trabajosPracticos/README.md)
