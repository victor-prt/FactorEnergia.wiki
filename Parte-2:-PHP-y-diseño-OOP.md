# Ejercicio 1: Revisión decódigo
* **Fallas de seguridad**: Se observan diferentes carencias en la seguridad como son:
    - Inyecciones de SQL: Los valores de `id_contract` y `month` se interpolan directamente en la consulta SQL, esto podría suponer una gran     falla de seguridad, ya que podriamos inyectar sql para alterar nuestra base de datos.
    - Los controles de errores mediante `echo` pueden filtrar detalles internos en entornos mal configurados y no se permite la correcta     gestión de errores.
* **Malas prácticas y errores**:
    -Contro de errores: Hay mucha mezcla de `echo` y `return false`. No hay excepciones ni códigos de error estructurados. Es difícil integrar en logs o de monitorear.