## INSTALACIONES PREVIAS
Es necesario contar con una maqina que tenga `python`, es necesario crear un entorno virutal y sobre el instalar duck db

## Instalar DuckDB: un pip install y nada más
DuckDB se instala como cualquier librería de Python. Asegúrate de tener tu entorno virtual activado (lo creamos en la asignatura correspondiente) y ejecuta:
``` bash
.\venv\Scripts\Activate.ps1
pip install duckdb
python -c "import duckdb; print(f'DuckDB {duckdb.__version__} instalado correctamente')"
```
Eso es todo. No hay servidor que levantar, no hay puerto que configurar, no hay usuario que crear. DuckDB vive dentro de tu proceso de Python. Cuando tu script termina, DuckDB se cierra limpiamente. Es la definición de "zero config".

## DuckDB en Python: conexión y queries
Hay dos modos de conexión: en memoria (los datos desaparecen al cerrar) y persistente (se guardan en un archivo .duckdb). Para explorar y prototipar, usa memoria. Para proyectos reales, usa un archivo:

``` python
import duckdb

# Modo 1: En memoria (datos temporales)
con = duckdb.connect()
result = con.sql("SELECT 42 AS respuesta, CURRENT_DATE AS hoy")
print(result)

# Modo 2: Persistente (se guarda en disco)
con = duckdb.connect('mi_proyecto.duckdb')
con.sql("CREATE TABLE IF NOT EXISTS test (id INTEGER, nombre VARCHAR)")
con.sql("INSERT INTO test VALUES (1, 'Hola DuckDB')")
print(con.sql("SELECT * FROM test"))
```

## generate_series: crear datos de prueba al vuelo
Una de las funciones más útiles de DuckDB es generate_series. Genera secuencias de números que puedes usar para crear tablas de prueba sin necesitar un CSV. Es como un generador de datos bajo demanda:
``` python
import duckdb

con = duckdb.connect()

# Generar 10 clientes ficticios
result = con.sql("""
    SELECT 
        i AS id,
        'Cliente_' || i AS nombre,
        ['Madrid','Barcelona','Valencia','Sevilla','Bilbao'][1 + (i % 5)] AS ciudad,
        (random() * 1000)::INTEGER AS gasto_total
    FROM generate_series(1, 10) AS t(i)
""")
print(result)
```

## Cargar CSVs: donde DuckDB es mágico
En PostgreSQL, cargar un CSV requiere CREATE TABLE con tipos explícitos, COPY FROM, gestionar errores de encoding... En DuckDB, una línea. La función read_csv_auto detecta separadores, tipos de datos, cabeceras y encoding automáticamente:

``` python
import duckdb

con = duckdb.connect()

# Cargar un CSV en una tabla (DuckDB infiere TODO)
con.sql("""
    CREATE TABLE ventas AS 
    SELECT * FROM read_csv_auto('datos/ventas_2024.csv')
""")

# ¿Qué tipos detectó?
con.sql("DESCRIBE ventas").show()

# Primera query analítica
con.sql("""
    SELECT 
        region,
        COUNT(*) AS num_ventas,
        SUM(importe)::INTEGER AS total,
        ROUND(AVG(importe), 2) AS ticket_medio
    FROM ventas
    GROUP BY region
    ORDER BY total DESC
""").show()
```

DuckDB también puede leer Parquet (read_parquet), JSON (read_json) y archivos remotos por HTTP. Incluso puedes hacer ```SELECT * FROM read_csv_auto("https://...url.../datos.csv")``` python. Esto lo exploraremos a fondo en la asignatura correspondiente (Data Lakes).

## Crear tu propia base de datos: ecommerce.duckdb

Vamos a crear una base de datos persistente con datos de un e-commerce. La usarás para practicar fuera de la plataforma web:

``` python
import duckdb

con = duckdb.connect('ecommerce.duckdb')

# Categorías
con.sql("""
    CREATE OR REPLACE TABLE categorias AS
    SELECT * FROM (VALUES
        (1, 'Electrónica', 'Dispositivos y gadgets'),
        (2, 'Hogar', 'Muebles y decoración'),
        (3, 'Ropa', 'Moda y accesorios'),
        (4, 'Deportes', 'Equipamiento deportivo'),
        (5, 'Libros', 'Libros y material educativo')
    ) AS t(id, nombre, descripcion)
""")

# Productos (200 productos con categoria_id)
con.sql("""
    CREATE OR REPLACE TABLE productos AS
    SELECT
        i AS id,
        'Producto_' || i AS nombre,
        ['Electrónica','Hogar','Ropa','Deportes','Libros'][1 + (i % 5)] AS categoria,
        1 + (i % 5) AS categoria_id,
        ROUND(5 + (i * 37) % 200 + ((i * 13) % 100) / 100.0, 2) AS precio,
        10 + (i * 73) % 490 AS stock
    FROM generate_series(1, 200) AS t(i)
""")

# Clientes (1000)
con.sql("""
    CREATE OR REPLACE TABLE clientes AS
    SELECT 
        i AS id,
        'Cliente_' || i AS nombre,
        'cliente' || i || '@email.com' AS email,
        ['Madrid','Barcelona','Valencia','Sevilla','Bilbao'][1 + (i % 5)] AS ciudad,
        DATE '2020-01-01' + INTERVAL (i * 3) DAY AS fecha_registro,
        ['email','google','facebook','organico','referido'][1 + (i % 5)] AS canal_adquisicion,
        (i % 7 = 0) AS es_vip
    FROM generate_series(1, 1000) AS t(i)
""")

# Pedidos (5000 con producto_id)
con.sql("""
    CREATE OR REPLACE TABLE pedidos AS
    SELECT
        i AS id,
        1 + (i % 1000) AS cliente_id,
        1 + (i % 200) AS producto_id,
        1 + (i % 5) AS cantidad,
        DATE '2023-01-01' + INTERVAL (i % 730) DAY AS fecha,
        ROUND(10 + (i * 37) % 491 + ((i * 13) % 100) / 100.0, 2) AS importe,
        CASE WHEN i % 10 < 7 THEN 'completado'
             WHEN i % 10 < 9 THEN 'cancelado'
             ELSE 'devuelto' END AS estado
    FROM generate_series(1, 5000) AS t(i)
""")

# Líneas de pedido (detalle de cada pedido)
con.sql("""
    CREATE OR REPLACE TABLE lineas_pedido AS
    SELECT
        i AS id,
        1 + (i % 5000) AS pedido_id,
        1 + (i % 200) AS producto_id,
        1 + (i % 4) AS cantidad,
        ROUND(5 + (i * 41) % 200 + ((i * 17) % 100) / 100.0, 2) AS precio_unitario
    FROM generate_series(1, 10000) AS t(i)
""")

print('Base de datos creada: ecommerce.duckdb')
for tabla in ['categorias', 'productos', 'clientes', 'pedidos', 'lineas_pedido']:
    n = con.sql(f'SELECT COUNT(*) FROM {tabla}').fetchone()[0]
    print(f"  {tabla}: {n} filas")
```
## Verificación final: un JOIN en tu base local

``` python
import duckdb

con = duckdb.connect('ecommerce.duckdb')

# Si ves resultados, tu entorno local funciona perfectamente
con.sql("""
    SELECT 
        c.ciudad,
        COUNT(DISTINCT c.id) AS clientes,
        COUNT(p.id) AS pedidos,
        SUM(p.importe)::INTEGER AS gasto_total,
        ROUND(AVG(p.importe), 2) AS ticket_medio
    FROM clientes c
    LEFT JOIN pedidos p ON p.cliente_id = c.id
    WHERE p.estado = 'completado'
    GROUP BY c.ciudad
    ORDER BY gasto_total DESC
""").show()
```

