# Ejercicio 1: Queries
## a) Listar todos los contratos activos.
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
   AND YEAR(mr.reading_date) = YEAR(GETDATE())
WHERE c.status = N'active'
GROUP BY
    c.id,
    cl.full_name,
    t.code
ORDER BY total_kwh_anio_actual DESC;
```
## b) Número de contratos activos por pais y consuma medio mensual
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

## c) Clientes que tienen al menos un contrato pero que no han recibido nunca una factura.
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
# Ejercicio 2: Proceso de guardado
Podemos observar la implementación en el archivo 02_sp_GenerateInvoice.sql

Se requiere de unos parámetros de entrada 'contract_id' y 'billing_period', que son validados a la entrada (debe existir el contrato y no debe existir factura en el periodo establecido, también se comprueba el formato del periodo de facturacion)