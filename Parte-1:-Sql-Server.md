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
Podemos observar la implementación en el archivo ```part1-sql/02_sp_GenerateInvoice.sql``

Se requiere de unos parámetros de entrada 'contract_id' y 'billing_period', que son validados a la entrada (debe existir el contrato y no debe existir factura en el periodo establecido, también se comprueba el formato del periodo de facturación). Si un contrato tiene un total de 0kwh, y por lo tanto no tiene lecturas validas, no se crea la factura. Todo va por begin Try.../Begin Catch...throw con tal de conservar y manejar los errores. Utilizamos output inserted con tal de que quien llame al SP reciba inmediatamente la factura generada sin tener que realizar otra consulta.

# Ejercicio 3

Para las consultas anteriores, añadiría los siguientes indices con tal de mejorar el rendimiento.
1. Debido a que las dos consultas y el SP hacen búsqueda por contrato, restringen por fecha y realizan una suma de kwh consumidos, añadiría una agrupación por contrato y rango de fechas, incluyendo los kwh consumidos en la tabla meter_readings.
```sql
IF NOT EXISTS (SELECT 1 FROM sys.indexes WHERE name = N'IX_meter_readings_contract_date')
CREATE NONCLUSTERED INDEX IX_meter_readings_contract_date
ON dbo.meter_readings (contract_id, reading_date)
INCLUDE (kwh_consumed);
``
2. Se debe encontrar rápidamente contratos vinculados a clientes/tarifas, por lo que se crea un indice en la tabla contracts que acelere el filtro de contratos activos para enlazarlos con cliente/tarifa.
```sql
IF NOT EXISTS (SELECT 1 FROM sys.indexes WHERE name = N'IX_contracts_status_client')
CREATE NONCLUSTERED INDEX IX_contracts_status_client
ON dbo.contracts (status, client_id)
INCLUDE (tariff_id, cups, start_date, end_date);
```
3. Con tal de blindar la regla deuna factura por contrato y mes, implementaria un índice único compuesto en invoices (contract_id, billing_period).
```sql
IF NOT EXISTS (SELECT 1 FROM sys.indexes WHERE name = N'UQ_invoices_contract_period')
CREATE UNIQUE NONCLUSTERED INDEX UQ_invoices_contract_period
ON dbo.invoices (contract_id, billing_period);
```