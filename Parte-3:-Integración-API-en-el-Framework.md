# Ejercicio 1: Modelado de datos
Hemos visto conveniente la adición de los campos `street`,`city` y `postal_code` a la tabla `client` con tal de poder construir el bloque `supply_address` que se exige en ERSE.

Creamos la tabla `erse_contract_sync`, compuesta por los siguientes campos:
* id: identificador único de la tabla.
* contract_id: Identificador del contrato (relación con la tabla `contracts`)
* erse_id: Identificador que nos devuelve erse alsincronizar un contrato.
* sync_status: Nos indica el estado en el que está la sincronización del contrato, puede ser success, failed o pending.
* erse_response: Respuesta que nos ha devuelto la API.
* created_at: Fecha en la que se ha introducido el valor en la tabla.
* updated_at: Fecha en la que se ha modificado el valor en la tabla.

En esta tabla, podremos observar todos los intentos que se han realizado a la hora de sincronizar un contrato con ERSE. Podemos ver la creación de la tabla mediante la migración de Yii2 en el archivo `m260321_120000_erse_sync_and_client_address.php`.

## Ejercicio 2: Service Class
- En la clase `ErseSyncService` separamos la capa API y la capa de integración para que el controlador solamente valide la entrada/salida HTTP. 
- Antes de cada llamada a ERSE se crea el registro en la tabla `erse_sync_contract` para que luego se actualice según el resultado obtenido de la AP.
- Antes de hacer la llamada a ERSE se comprueba en la tabla si ya ha habido una sincronización exitosa para evitar llamadas innecesarias a la API. 
- Mapeamos los estados externos de ERSE para que tengamos una salida consistente para nuestra API, de este modo tendremos un comportamiento predecible para nuestros consumidores de la API.
- Todas las configuraciones van fuera de la implementación, así todas las configuraciones están en el archivo .env
- Hemos desarrollado un "fake client" para que se pueda probar el flujo con el cliente ERSE_MOCK
- Como refactor extra se ha implementado un sender inyectado bajo un patrón factory para que extraiga el envio HTTP a componentes con tal de quitar hardcode y hacer la integración genñerica y sustituible.

## Ejercicio 3: Controller/Action
En esta parte, desarrollamos el controller para la Api, obteniendo y dando formato a las respuestas para la API de ERSE. El controller se encarga de validar el `contract_id`, que haya un contrato existente y que el cliente sea de Portugal. También registramos la ruta POST en el urlManager y se inyecta el componente erseSync que desarrollamos en apartados anteriores, que ejecuta toda la lógica. Por último el `ErseSyncService` nos devuelve la respuesta y gestionamos los diferentes casos de la respuesta para el estado de la tabla.