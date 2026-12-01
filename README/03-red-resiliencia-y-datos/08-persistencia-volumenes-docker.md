[Anterior](../03-red-resiliencia-y-datos/07-disponibilidad-y-resiliencia.md) | [Índice del README](../INDICE.md) | [Siguiente](../04-ejecucion-pruebas-y-guias/09-instalacion-y-puesta-en-marcha.md)

---

# 8. Persistencia y Volúmenes de Docker

Las bases de datos utilizan volúmenes nombrados administrados por Docker para asegurar que la información sobreviva al reinicio de los contenedores:
* `users_mongo_data`: Mantiene persistentes los usuarios registrados y roles.
* `inventory_mongo_data`: Mantiene persistente el catálogo y el stock de entradas.

### Comandos de ciclo de vida:
* Detener conservando los datos: `docker compose down`
* Detener eliminando volúmenes (reinicio de laboratorio limpio): `docker compose down -v`

---

[Anterior](../03-red-resiliencia-y-datos/07-disponibilidad-y-resiliencia.md) | [Índice del README](../INDICE.md) | [Siguiente](../04-ejecucion-pruebas-y-guias/09-instalacion-y-puesta-en-marcha.md)
