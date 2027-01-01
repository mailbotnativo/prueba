## Propósito y uso observado

La solución ofrece una página de pedidos de solo lectura con cuatro registros sintéticos. Muestra el estado de cada pedido y si está pendiente. Las notas del equipo indican que los pedidos se revisan cada mañana antes de preparar los envíos.

`README.md`, `specs/notas.md`
## Alcance visible

La lista conserva tanto los pedidos pendientes como los finalizados; cuando está vacía, muestra «Sin pedidos.». No se documenta aquí una fuente de pedidos reales ni una función de edición.

`README.md`, `orders.py`

¿Quiénes son los usuarios previstos de la lista? El equipo que prepara los envíos: revisa la lista cada mañana.

¿Se prevé usarla con pedidos reales o únicamente con datos sintéticos? Únicamente con datos sintéticos.

¿Durante cuánto tiempo debe mantenerse la solución de solo lectura y qué límites de uso se esperan? No hay fecha de fin: es una lista de prueba que se abre en el propio equipo (127.0.0.1), sin límites de uso fijados.
