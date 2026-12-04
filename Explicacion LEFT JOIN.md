# Diferencia entre filtrar en `WHERE` y en `ON` dentro de un `LEFT JOIN`

La diferencia principal entre ambas consultas está en **cuándo** evalúa SQL la condición `p.estado = 'completado'`:

- **En `WHERE`:** filtra **después** de hacer el `LEFT JOIN` (elimina filas que no cumplan la condición, anulando el efecto conservador del `LEFT JOIN` sobre esas filas).
- **En `ON ... AND`:** filtra **durante** el `LEFT JOIN` (decide qué filas de `pedidos` pueden unirse, pero mantiene todas las filas de `clientes` aunque no haya coincidencia).

---

## Datos de ejemplo

### Tabla `clientes`
| `id` | `nombre` |
| :---: | :--- |
| 1 | Ana |
| 2 | Luis |
| 3 | Marta |

### Tabla `pedidos`
| `id` | `cliente_id` | `estado` |
| :---: | :---: | :--- |
| 10 | 2 | `'pendiente'` |
| 11 | 3 | `'completado'` |
| 12 | 3 | `'cancelado'` |

- **Ana** no tiene pedidos.
- **Luis** solo tiene un pedido `'pendiente'`.
- **Marta** tiene un pedido `'completado'` y otro `'cancelado'`.

---

## 1. Filtro en `WHERE` (después del `LEFT JOIN`)

```sql
SELECT c.nombre, p.estado
FROM clientes c
LEFT JOIN pedidos p ON c.id = p.cliente_id
WHERE p.estado = 'completado';
```

1. **Resultado intermedio del `LEFT JOIN`:**
   - Ana → `NULL`
   - Luis → `'pendiente'`
   - Marta → `'completado'`
   - Marta → `'cancelado'`
2. **Filtro `WHERE p.estado = 'completado'`:** descarta cualquier fila cuyo estado no sea `'completado'` (incluidos los `NULL`).

### Resultado final
| `c.nombre` | `p.estado` |
| :--- | :--- |
| Marta | `'completado'` |

Desaparecen **Ana** (sin pedidos) y **Luis** (pedido pendiente). En la práctica actúa como un `INNER JOIN`.

---

## 2. Filtro en `ON ... AND` (durante el `LEFT JOIN`)

```sql
SELECT c.nombre, p.estado
FROM clientes c
LEFT JOIN pedidos p ON c.id = p.cliente_id
AND p.estado = 'completado';
```

1. **Búsqueda de coincidencias en `pedidos`:** SQL solo une filas de `pedidos` que cumplan `cliente_id = c.id` **y** `estado = 'completado'`.
   - **Ana:** sin pedidos completados → se conserva por `LEFT JOIN` con `p.estado = NULL`.
   - **Luis:** su pedido es `'pendiente'`, no `'completado'` → no hay match válido, pero se conserva por `LEFT JOIN` con `p.estado = NULL`.
   - **Marta:** el pedido 11 (`'completado'`) sí coincide; el pedido 12 (`'cancelado'`) no coincide y no se une.

### Resultado final
| `c.nombre` | `p.estado` |
| :--- | :--- |
| Ana | `NULL` |
| Luis | `NULL` |
| Marta | `'completado'` |

---

## Resumen

- Usa **`ON ... AND`** cuando quieras **todos los clientes** y solo los pedidos que cumplan la condición (poniendo `NULL` si no tienen).
- Usa **`WHERE`** sobre la tabla derecha cuando quieras **filtrar el resultado final** tras el join.