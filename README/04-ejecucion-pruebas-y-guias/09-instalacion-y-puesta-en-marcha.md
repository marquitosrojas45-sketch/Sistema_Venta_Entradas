[Anterior](../03-red-resiliencia-y-datos/08-persistencia-volumenes-docker.md) | [Índice del README](../INDICE.md) | [Siguiente](../04-ejecucion-pruebas-y-guias/10-paso-a-paso-jwt-y-endpoints.md)

---

# 9. Instalación y Puesta en Marcha

### Requisitos Previos:
* **Docker Desktop** (con soporte WSL 2 en Windows) o Docker Engine en Linux.
* **Node.js LTS** (v18 o v20) para ejecutar las pruebas automatizadas desde el host.

### 1. Configurar Entorno:
```bash
cp .env.example .env
```

### 2. Levantar los 6 Contenedores:
```bash
docker compose up -d --build
```

### 3. Verificar Estado de Salud:
```bash
docker compose ps
```
*(Todos los contenedores deben figurar en estado `healthy`).*

### 4. Portales Swagger UI Interactivos:
* **User Service:** [http://localhost:3000/api-docs](http://localhost:3000/api-docs)
* **Inventory Service:** [http://localhost:3001/api-docs](http://localhost:3001/api-docs)
* **Checkout Service:** [http://localhost:3002/api-docs](http://localhost:3002/api-docs)

---

[Anterior](../03-red-resiliencia-y-datos/08-persistencia-volumenes-docker.md) | [Índice del README](../INDICE.md) | [Siguiente](../04-ejecucion-pruebas-y-guias/10-paso-a-paso-jwt-y-endpoints.md)
