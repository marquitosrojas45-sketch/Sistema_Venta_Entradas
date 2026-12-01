[Anterior](../01-vision-general/03-matriz-microservicios.md) | [Índice del README](../INDICE.md) | [Siguiente](../02-concurrencia-y-seguridad/05-seguridad-jwt-bcrypt-rbac.md)

---

# 4. Control de Concurrencia: Lock Distribuido en Redis

### Principio de Propiedad del Dato (*Data Ownership*):
En la arquitectura final, **el Lock de Redis pertenece exclusivamente a `inventory-service`**. Como `inventory-service` es el único dueño de la base de datos de stock, la lógica de exclusión mutua que protege ese dato debe encapsularse adentro de él:
1. `checkout-service` está completamente desacoplado de Redis; solo solicita la reducción de stock vía HTTP REST (`PUT /api/inventario/reducir`).
2. Cualquier petición que intente descontar stock pasa obligatoriamente por el cerrojo distribuido de Redis, garantizando en un único lugar que el stock jamás quede negativo.

### Diagrama del Flujo de Compra y Exclusión Mutua:

```
[ Cliente HTTP ]
       │
       │ POST /api/comprar (Bearer JWT)
       ▼
┌──────────────────────────────────────────────┐
│             CHECKOUT SERVICE (:3002)         │
│  - Valida firma y expiración del JWT         │
│  - Orquesta la compra con Timeout de 3000ms  │
└──────────────────────┬───────────────────────┘
                       │
                       │ PUT /api/inventario/reducir
                       │ Headers: Authorization: Bearer <token>
                       ▼
┌────────────────────────────────────────────────────────┐
│             INVENTORY SERVICE (:3001)                  │
│  - Dueño del catálogo y stock de entradas              │
│  - Valida rol autorizado (USER o ADMIN)                │
│  - 1. Adquiere Lock en Redis (SET NX PX 5000)          │
│       -> Si ocupado: responde 409 Conflict (Fail-Fast) │
│  - 2. Descuenta en MongoDB atómicamente ($inc: -1)     │
│  - 3. Libera Lock en Redis mediante Script Lua seguro  │
└────────────┬─────────────────────────────┬─────────────┘
             │                             │
             ▼                             ▼
     ┌───────────────┐             ┌───────────────┐
     │  Redis Mutex  │             │ Inventory DB  │
     │ (Locks Stock) │             │   (MongoDB)   │
     └───────────────┘             └───────────────┘
```

### ¿Por qué se libera el Lock con un Script Lua?
Para evitar borrar por error el lock de otro proceso si una compra sufre una demora superior al TTL de 5 segundos. El Script Lua evalúa de forma 100% atómica dentro de Redis:
```lua
if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
else
    return 0
end
```
Solo elimina la clave si el `ownerId` (UUID) coincide con quien la adquirió originalmente.

---

[Anterior](../01-vision-general/03-matriz-microservicios.md) | [Índice del README](../INDICE.md) | [Siguiente](../02-concurrencia-y-seguridad/05-seguridad-jwt-bcrypt-rbac.md)
