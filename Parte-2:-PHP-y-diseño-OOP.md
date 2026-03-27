# Ejercicio 1: Revisión de código
* **Fallas de seguridad**: Se observan diferentes carencias en la seguridad como son:
    - Inyecciones de SQL: Los valores de `id_contract` y `month` se interpolan directamente en la consulta SQL, esto podría suponer una gran     falla de seguridad, ya que podriamos inyectar sql para alterar nuestra base de datos.
    - Los controles de errores mediante `echo` pueden filtrar detalles internos en entornos mal configurados y no se permite la correcta     gestión de errores.
* **Malas prácticas y errores**: Se observan malas prácticas en el código:
*     -Control de errores: Hay mucha mezcla de `echo` y `return false`. No hay excepciones ni códigos de error estructurados. Es difícil integrar en logs o de monitorear.

    -Inserciones en la base de datos: Las transacciones se deberían realizar para proteger la aplicación de la inconsistencia de datos en el caso de que un insert falle en mitad del proceso.
    - Duplicado de facturas: No se realiza la comprobación de si ya existe una factura para el mismo contrato y periodo antes de insertar.
* **Mantenibilidad y diseño**: Vulnerabilidades en el diseño del código:
    -Violación de responsabilidad única: una sola clase realiza todas las operaciones.
    -Cadena de if/else infinita: Una nueva tarifa obliga a modificar el método, aumentando la complejidad y teniendo que mantener constantemente el método.
    -Tenemos un acople directo en el `file_get_contents` y la url fija, esta url no está en un archivo de configuraciones, por lo que deberiamos buscar siempre el archivo para modificarla, lo que complica la gestión de las configuraciones al no estar centralizadas.