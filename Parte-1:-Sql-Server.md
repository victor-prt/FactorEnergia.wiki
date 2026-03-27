# Ejercicio 1 — Respuesta corregida y propuesta de mejora

## 1.1 Consultas SQL

### a) Listar todos los contratos activos

```sql
SELECT
    c.id AS contract_id,
    cl.full_name AS nombre_cliente,
    t.code AS codigo_tarifa,
    ISNULL(SUM(mr.kwh_consumed), 0) AS total_kwh_anio_actual
FROM dbo.contracts AS c
INNER JOIN dbo.clients AS cl ON cl.id = c.client_id
INNER JOIN dbo.tariffs AS t ON t.id = c.tariff_id
LEFT JOIN dbo.meter_readings AS mr
    ON mr.contract_id = c.id
   AND mr.reading_date >= DATEFROMPARTS(YEAR(GETDATE()), 1, 1)
   AND mr.reading_date < DATEFROMPARTS(YEAR(GETDATE()) + 1, 1, 1)
WHERE c.status = N'active'
GROUP BY
    c.id,
    cl.full_name,
    t.code
ORDER BY total_kwh_anio_actual DESC;
```

### b) Número de contratos activos por país y consumo medio mensual

```sql
SELECT
    p.country,
    ISNULL(n.num_contratos_activos, 0) AS contratos_activos,
    ISNULL(k.total_kwh, 0) / 6.0 AS consumo_medio_mensual_kwh
FROM (VALUES (N'ES'), (N'PT')) AS p(country)
LEFT JOIN (
    SELECT
        cl.country,
        COUNT(*) AS num_contratos_activos
    FROM dbo.contracts AS c
    INNER JOIN dbo.clients AS cl ON cl.id = c.client_id
    WHERE c.status = N'active'
      AND cl.country IN (N'ES', N'PT')
    GROUP BY cl.country
) AS n ON n.country = p.country
LEFT JOIN (
    SELECT
        cl.country,
        SUM(mr.kwh_consumed) AS total_kwh
    FROM dbo.contracts AS c
    INNER JOIN dbo.clients AS cl ON cl.id = c.client_id
    INNER JOIN dbo.meter_readings AS mr
        ON mr.contract_id = c.id
       AND mr.reading_date >= DATEADD(MONTH, -6, CAST(GETDATE() AS DATE))
       AND mr.reading_date <= CAST(GETDATE() AS DATE)
    WHERE c.status = N'active'
      AND cl.country IN (N'ES', N'PT')
    GROUP BY cl.country
) AS k ON k.country = p.country;
```

### c) Clientes que tienen al menos un contrato, pero que no han recibido nunca una factura

```sql
SELECT
    cl.full_name AS nombre_cliente,
    cl.fiscal_id,
    COUNT(DISTINCT c.id) AS num_contratos
FROM dbo.clients AS cl
INNER JOIN dbo.contracts AS c ON c.client_id = cl.id
WHERE NOT EXISTS (
    SELECT 1
    FROM dbo.invoices AS i
    INNER JOIN dbo.contracts AS cx ON cx.id = i.contract_id
    WHERE cx.client_id = cl.id
)
GROUP BY
    cl.id,
    cl.full_name,
    cl.fiscal_id;
```

## 1.2 Proceso de guardado (SP)

La implementación se encuentra en `part1-sql/02_sp_GenerateInvoice.sql`.

Se requieren dos parámetros de entrada: `contract_id` y `billing_period`.  
A la entrada se validan reglas de negocio: el contrato debe existir, estar activo, no tener ya una factura para ese período y que `billing_period` tenga formato `YYYY-MM`.  
Si un contrato tiene un total de `0 kWh` (es decir, no hay lecturas válidas), no se crea la factura.  
Todo está envuelto en `BEGIN TRY ... END TRY / BEGIN CATCH ... THROW` para conservar y manejar correctamente los errores.  
Además, se utiliza `OUTPUT inserted` para que quien invoque el procedimiento reciba inmediatamente la factura generada sin necesidad de otra consulta.

## 1.3 Índices propuestos

Para las consultas anteriores, añadiría los siguientes índices para mejorar el rendimiento:

1. Dado que las consultas y el SP filtran por contrato, restringen por fecha y agregan `kwh_consumed`, añadiría un índice por contrato y fecha en `meter_readings`, incluyendo `kwh_consumed`.

```sql
IF NOT EXISTS (SELECT 1 FROM sys.indexes WHERE name = N'IX_meter_readings_contract_date')
CREATE NONCLUSTERED INDEX IX_meter_readings_contract_date
ON dbo.meter_readings (contract_id, reading_date)
INCLUDE (kwh_consumed);
```

2. Para encontrar rápidamente contratos activos y enlazarlos con cliente/tarifa, crearía un índice en `contracts` orientado a ese patrón de consulta.

```sql
IF NOT EXISTS (SELECT 1 FROM sys.indexes WHERE name = N'IX_contracts_status_client')
CREATE NONCLUSTERED INDEX IX_contracts_status_client
ON dbo.contracts (status, client_id)
INCLUDE (tariff_id, cups, start_date, end_date);
```

3. Para blindar la regla de “una factura por contrato y mes”, implementaría un índice único compuesto en `invoices (contract_id, billing_period)`.

```sql
IF NOT EXISTS (SELECT 1 FROM sys.indexes WHERE name = N'UQ_invoices_contract_period')
CREATE UNIQUE NONCLUSTERED INDEX UQ_invoices_contract_period
ON dbo.invoices (contract_id, billing_period);
```
