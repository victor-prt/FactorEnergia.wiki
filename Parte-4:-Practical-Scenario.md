# Ejercicio 1: Implementation Approach
- **a)** 
  
    Se propone el disparo con un cron que se ejecute a las 3am, debido a que es una hora de baja actividad. También se usa un comando de consola de Yii2 para que se pueda ejecutar cuando se quiera.
- **b)** 
  1. Se calcula el consumo respecto al mes anterior.
  2. Se selecciona solo los contratos activos.
  3. Se mete el proceso de cada contrato en un try/catch para que un fallo en un contrato no tumbe el lote entero.
  4. Se registra el log
  5. Se envía un mail resumen de la facturación.

    En este caso tendríamos dos opciones: o bien ejecutamos el sp de generateInvoice que desarrollamos en el archivo 02_sp_GenerateInvoice.sql en el ejercicio 1.2 o bien podemos implementar el batch llamando directamente al servicio `InvoiceCalculatorService.php` que desarrollamos en el ejercicio 2.2

- **c)**
    Para controlar los errores sin que estos afecten al lote entero, deberemos poner un try/catch por operación en el bucle, ya que así los errores los almacenamos en un array y sefuimos procesando el resto.
- **d)**
    Para evitar duplicados, haremos un indice donde en la tabla invoices solo se pueda tener un único `contract_id` para un único `billing_period`.

# Ejercicio 2: Scalling questions.
- **a)** 
    Para escalar el proceso se podria hacer un particionado del proceso por id de contrato o por país del cliente. Otra opción sería paralelizar los workers, donde varios procesos hagan la facturación de una cola.
- **b)**
    Revisarel tiempo de consulta y bloqueos para tablas compartidas. Diseñar para que cada factura sea una transacción corta.

- **c)**
    Hay mas riesgo, ya que al haber mas usuarios hay más picos de CPU yu posibles errores de inconsistencia al cambiar los datos durante el día.


    