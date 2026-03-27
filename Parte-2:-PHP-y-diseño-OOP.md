# Ejercicio 1: Revisión de código
* **Fallas de seguridad**: Se observan diferentes carencias en la seguridad como son:
    - Inyecciones de SQL: Los valores de `id_contract` y `month` se interpolan directamente en la consulta SQL, esto podría suponer una gran     falla de seguridad, ya que podriamos inyectar sql para alterar nuestra base de datos.
    - Los controles de errores mediante `echo` pueden filtrar detalles internos en entornos mal configurados y no se permite la correcta     gestión de errores.
* **Malas prácticas y errores**: Se observan malas prácticas en el código:
   - Control de errores: Hay mucha mezcla de `echo` y `return false`. No hay excepciones ni códigos de error estructurados. Es difícil integrar en logs o de monitorear.
    - Inserciones en la base de datos: Las transacciones se deberían realizar para proteger la aplicación de la inconsistencia de datos en el caso de que un insert falle en mitad del proceso.
    - Duplicado de facturas: No se realiza la comprobación de si ya existe una factura para el mismo contrato y periodo antes de insertar.
* **Mantenibilidad y diseño**: Vulnerabilidades en el diseño del código:
    - Violación de responsabilidad única: una sola clase realiza todas las operaciones.
    - Cadena de if/else infinita: Una nueva tarifa obliga a modificar el método, aumentando la complejidad y teniendo que mantener constantemente el método.
    - Tenemos un acople directo en el `file_get_contents` y la url fija, esta url no está en un archivo de configuraciones, por lo que deberiamos buscar siempre el archivo para modificarla, lo que complica la gestión de las configuraciones al no estar centralizadas.

# Ejercicio 2: Refactorizado
## Vulnerabilidades de seguridad
La consulta en SQL crudo es muy peligrosa, pueden meter sql inyect para obtener/modificar o eliminar datos de la base de datos. Se utiliza activeRecord de Yii para hacerlo mas seguro. Para no romper los indices se filtran las fechas sin el 'FORMAT'. Para evitar la inconsistencia de datos, se hacen transacciones de bases de datos, haciendo commit y en caso de fallo abortando la insercion con rollback. Los cambios han sido implementados en `InvoiceCalculatorService.php`.
## Control de errores
Hemos utilizado excepciones en lugar de los `echo` / `false`que se mostraba en el código original.
## Inyección de dependencias en Yii2
Para calcular una factura necesitamos dos dependencias:
1. Acceso a la base de datos
2. Precio para tarifa INDEX (cliente HTTP)

Si hicieramos llamadas fijas, el código quedaría acoplado, ya que el SQL estaria hardcodeado y seria dificil de probar. `En web.php` registramos el servicio InvoiceCalculatorService donde le pasamos las dos dependencias. Como el precio spot se obtiene de una llamada a una API externa, con latencia y posibles fallos, podemos crearnos un "cliente fake" que devuelva datos formateados de igual manera que nos los devuelve la API para evitarnos estos fallos en entornos locales/tests. Esto se puede hacer debido a que hemos creado la interface `SpotClientInterface`.

## Reducción de if/else
Debido a que cada tarifa tiene un comportamiento diferente, se decide implementar un patrón strategy, ya que la interface tariffPricingStrategyInterface nos permite utilizar dicha interfaz para implementar cada una de las tarifas. Así mismo, añadir una nueva tarifa es tan sencillo como añadir una nueva tarifa al patrón strategy, cosa que organiza mejor el código, nos permite no tocar código que ya está funcionando y evita el `if/else` infinito.

## Tests unitarios
Añadiria tests unitarios en todo el patrón de diseño strategy utilizado para desarrollar las tarifas, ya que es la parte mas sensible (descuentos, cáclulo por spot, etc.). De esta manera, si una tarifa cambia o se rompe, lo detectamos rápido con los tests unitarios. En el mismo ambiente, añadiria tests a la clase `TariffStrategyResolver` ya que es la que decide que estrategia utilizar por lo que debe probarse que los codigos conocidos se resuleven correctamente y que el código desconocido falla de manera controlada.
De igual manera, también habria que añadir tests sobre la clase `InvoiceCalculatorService` ya que es la que orquesta todo el proceso de facturación.
Por otro lado, un test unitario no deberia depender de internet, por eso se propone la creación de un "fake client" que se encargue de devolver los datos de igual manera que lo devuelve el cliente Http para evitar los problemas de una red real (inestabilidad, lentitud, latencia)