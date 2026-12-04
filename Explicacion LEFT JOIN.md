# Diferencia paso a paso entre filtrar en `WHERE` y en `ON` dentro de un `LEFT JOIN`

La diferencia principal entre ambas consultas está en **cuándo** evalúa SQL la condición `p.estado = 'completado'`:

- **En `WHERE`:** filtra **después** de hacer el `LEFT JOIN` (elimina filas que no cumplan la condición, anulando el efecto conservador del `LEFT JOIN` sobre esas filas).
- **En `ON ... AND`:** filtra **durante** el `LEFT JOIN` (decide qué filas de `pedidos` pueden unirse, pero mantiene todas las filas de `clientes` aunque no haya coincidencia).

---

## 1. Datos de partida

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

- **Ana (id 1):** no tiene filas en `pedidos`.
- **Luis (id 2):** tiene el pedido `10` en `'pendiente'`.
- **Marta (id 3):** tiene el pedido `11` en `'completado'` y el pedido `12` en `'cancelado'`.

---

## 2. Consulta A: filtro en `WHERE` (se aplica después del `LEFT JOIN`)

```sql
SELECT c.nombre, p.estado
FROM clientes c
LEFT JOIN pedidos p ON c.id = p.cliente_id
WHERE p.estado = 'completado';
```

### Paso A1: se ejecuta `FROM clientes c LEFT JOIN pedidos p ON c.id = p.cliente_id`
SQL toma cada fila de `clientes` y busca coincidencias en `pedidos` solo por `c.id = p.cliente_id`:

1. **Ana (id 1):** no hay pedidos con `cliente_id = 1` → se conserva con columnas de `pedidos` en `NULL` (`Ana`, `NULL`, `NULL`).
2. **Luis (id 2):** coincide con pedido `10` (`'pendiente'`) → genera (`Luis`, `10`, `'pendiente'`).
3. **Marta (id 3):** coincide con pedido `11` (`'completado'`) → genera (`Marta`, `11`, `'completado'`).
4. **Marta (id 3):** coincide con pedido `12` (`'cancelado'`) → genera (`Marta`, `12`, `'cancelado'`).

#### Tabla intermedia tras el `LEFT JOIN`
| `c.nombre` | `p.id` | `p.estado` |
| :--- | :---: | :--- |
| Ana | `NULL` | `NULL` |
| Luis | `10` | `'pendiente'` |
| Marta | `11` | `'completado'` |
| Marta | `12` | `'cancelado'` |

### Paso A2: se evalúa `WHERE p.estado = 'completado'` fila por fila
El filtro actúa sobre la tabla intermedia anterior y **descarta** cualquier fila donde la condición no sea verdadera:

1. **Fila (`Ana`, `NULL`, `NULL`):** `NULL = 'completado'` resulta `UNKNOWN` (no verdadero) → **se descarta**.
2. **Fila (`Luis`, `10`, `'pendiente'`):** `'pendiente' = 'completado'` es `FALSE` → **se descarta**.
3. **Fila (`Marta`, `11`, `'completado'`):** `'completado' = 'completado'` es `TRUE` → **se conserva**.
4. **Fila (`Marta`, `12`, `'cancelado'`):** `'cancelado' = 'completado'` es `FALSE` → **se descarta**.

### Resultado final de la Consulta A
| `c.nombre` | `p.estado` |
| :--- | :--- |
| Marta | `'completado'` |

---

## 3. Consulta B: filtro en `ON ... AND` (se aplica durante el `LEFT JOIN`)

```sql
SELECT c.nombre, p.estado
FROM clientes c
LEFT JOIN pedidos p ON c.id = p.cliente_id
AND p.estado = 'completado';
```

### Paso B1: se evalúa cada fila de `clientes` contra `pedidos` exigiendo AMBAS condiciones (`c.id = p.cliente_id` Y `p.estado = 'completado'`)

1. **Cliente Ana (id 1):**
   - Revisa `pedidos` buscando `cliente_id = 1` y `estado = 'completado'`.
   - No encuentra ninguna fila.
   - Como es `LEFT JOIN`, **no se descarta a Ana**: se emite una fila de relleno con `NULL` → (`Ana`, `NULL`).

2. **Cliente Luis (id 2):**
   - Revisa pedido `10` (`cliente_id = 2`, `estado = 'pendiente'`): cumple `c.id = p.cliente_id`, pero **no** cumple `p.estado = 'completado'` → ese emparejamiento **se descarta**.
   - No quedan más pedidos para Luis. Como es `LEFT JOIN` y no hubo ningún emparejamiento válido, **no se descarta a Luis**: se emite una fila de relleno con `NULL` → (`Luis`, `NULL`).

3. **Cliente Marta (id 3):**
   - Revisa pedido `11` (`cliente_id = 3`, `estado = 'completado'`): cumple `c.id = p.cliente_id` **y** cumple `p.estado = 'completado'` → **se conserva** (`Marta`, `'completado'`).
   - Revisa pedido `12` (`cliente_id = 3`, `estado = 'cancelado'`): cumple `c.id = p.cliente_id`, pero **no** cumple `p.estado = 'completado'` → ese emparejamiento **se descarta** (no se une ni genera fila).
   - Como Marta ya tuvo un emparejamiento válido (pedido `11`), no necesita fila de relleno `NULL`.

### Resultado final de la Consulta B
| `c.nombre` | `p.estado` |
| :--- | :--- |
| Ana | `NULL` |
| Luis | `NULL` |
| Marta | `'completado'` |

---

## 4. Comparación rápida fila a fila

| Cliente / Pedido | Consulta A (`WHERE p.estado = 'completado'`) | Consulta B (`ON ... AND p.estado = 'completado'`) |
| :--- | :--- | :--- |
| **Ana** (sin pedidos) | **Descartada** en el `WHERE` (`NULL` no cumple) | **Conservada** como `Ana \| NULL` (`LEFT JOIN`) |
| **Luis** (pedido `10` `'pendiente'`) | **Descartado** en el `WHERE` (`'pendiente'` no cumple) | **Conservado** como `Luis \| NULL` (pedido descartado en `ON`, cliente conservado por `LEFT JOIN`) |
| **Marta** (pedido `11` `'completado'`) | **Conservada** como `Marta \| 'completado'` | **Conservada** como `Marta \| 'completado'` |
| **Marta** (pedido `12` `'cancelado'`) | **Descartada** en el `WHERE` (`'cancelado'` no cumple) | **Descartada** en el `ON` (no entra en el join) |