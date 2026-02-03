# bcds

## Formato de fechas en SQL (YYYY-MM-DD a DD/MM/YYYY)

Guarda las fechas como `DATE/TIMESTAMP` y solo formatea al mostrar.
Ejemplos para convertir `2020-01-02` a `DD/MM/YYYY`:

### MySQL / MariaDB
```sql
SELECT DATE_FORMAT('2020-01-02', '%d/%m/%Y') AS fecha; -- 02/01/2020
```

### PostgreSQL
```sql
SELECT TO_CHAR(DATE '2020-01-02', 'DD/MM/YYYY') AS fecha; -- 02/01/2020
```

### SQL Server
```sql
SELECT CONVERT(VARCHAR(10), CAST('2020-01-02' AS date), 103) AS fecha;
-- 103 = dd/mm/yyyy
```

### Oracle
```sql
SELECT TO_CHAR(DATE '2020-01-02', 'DD/MM/YYYY') AS fecha; -- 02/01/2020
```

> Nota: `2020-01-02` es 2 de enero de 2020, por eso se muestra como `02/01/2020`.
> Si necesitas una fecha distinta (por ejemplo `01/02/2026`), primero crea esa fecha
> y luego formatea su salida.