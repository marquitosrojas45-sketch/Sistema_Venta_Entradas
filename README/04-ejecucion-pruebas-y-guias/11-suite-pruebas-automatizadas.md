[Anterior](../04-ejecucion-pruebas-y-guias/10-paso-a-paso-jwt-y-endpoints.md) | [Índice del README](../INDICE.md) | [Siguiente](../04-ejecucion-pruebas-y-guias/12-estructura-proyecto.md)

---

# 11. Suite de Pruebas Reproducibles Automatizadas

Para validar de punta a punta la salud del sistema, la autenticación JWT, la exclusión mutua sin sobreventas y la seguridad RBAC:

```bash
npm test
# o bien: node tests/test-reproducible.js
```

### Qué valida la suite (22 pruebas automáticas):
1. **Healthchecks de Infraestructura:** Comprueba que los 3 microservicios, MongoDB y Redis respondan `200 OK`.
2. **Autenticación y Tokens JWT:** Registra usuarios `ADMIN` y `USER` y valida la emisión de tokens válidos.
3. **Inicialización de Estado:** El administrador fija el stock en exactamente `1` entrada.
4. **Prueba de Concurrencia Real con `Promise.all`:**
   - Dispara 2 compras simultáneas al mismo milisegundo por la única entrada.
   - **Resultado verificado:** Exactamente 1 compra obtiene `200 OK` y la otra es rechazada (`409 Conflict` o `400 Bad Request`).
   - El stock final en MongoDB es exactamente `0` (demostrando cero sobreventas ni números negativos).
5. **Compra con Stock Agotado:** Confirma respuesta `400 Bad Request` ("Stock insuficiente").
6. **Seguridad y RBAC:**
   - Usuario normal intentando modificar stock -> `403 Forbidden`.
   - Petición sin token o con token alterado -> `401 Unauthorized`.
   - Usuario intentando ver perfil de otro cliente -> `403 Forbidden` (regla Anti-IDOR).
   - Usuario consultando su propio perfil -> `200 OK`.

---

[Anterior](../04-ejecucion-pruebas-y-guias/10-paso-a-paso-jwt-y-endpoints.md) | [Índice del README](../INDICE.md) | [Siguiente](../04-ejecucion-pruebas-y-guias/12-estructura-proyecto.md)
