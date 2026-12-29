## Por qué

La especificación y las respuestas están en español.

## Descartado

- Las preguntas con respuestas vacías no aportan decisiones.
- No se toma la lectura rechazada como prueba, por sí sola, de que la guía no existe.
- Se descarta la afirmación general de que no existe CI en ningún servicio: los datos citados no la demuestran de forma inequívoca para el SHA indicado.
- No se usa la fecha futura de consulta como prueba independiente.

## Decisiones

- **D1.** A consiste en documentar en mailbotnativo/prueba/docs/estados.md que solo Recibido y En preparación son pendientes; Enviado y Cancelado no lo son.
- **D2.** A y B pueden construirse por separado; B espera a A únicamente para ordenar la entrega.
- **D3.** Se propone crear la guía nueva: la respuesta aporta la lista de archivos y un enlace a la ruta en el commit 6ff9583aff5010b5e1f49bd7f5a5162f43454ba0, aunque esas pruebas no se han verificado independientemente en esta inspección.
- **D4.** Para revisar la guía, ejecutar grep -nE "Recibido|En preparación|Enviado|Cancelado" docs/estados.md y comprobar manualmente las cuatro clasificaciones frente a is_pending de orders.py; grep solo verifica la presencia de los nombres.
- **D5.** Las pruebas existentes deben seguir pasando; ejecutarlas manualmente desde la raíz con python3 -B -m pytest -o junit_family=xunit1 --junitxml=report.xml.
- **D6.** No se espera una comprobación de CI para esta spec, pero su ausencia no queda confirmada de forma inequívoca: los enlaces de ejecuciones y commits citados no están necesariamente asociados al SHA y no descartan servicios externos.
- **D7.** Se informó de un flujo de pull requests en Nativo-Code/xpectral-tests-pilot-orders, pero su estado no se ha verificado independientemente; la spec modifica únicamente mailbotnativo/prueba.
- **D8.** Según la lista de archivos aportada para el commit citado, no hay archivos de composición ni declaraciones de módulos; no cambian contratos, solo se añade la guía y no se modifican README.md, orders.py ni test_orders.py.
- **D9.** La afirmación del README de que las pull requests ejecutan pruebas se señaló como incorrecta para mailbotnativo/prueba; corregirla queda fuera del alcance.

## Notas para la implementación

Ninguno.