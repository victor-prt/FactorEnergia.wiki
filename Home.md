# Ejercicio 1: Queries
## a) Listar todos los contratos activos.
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
