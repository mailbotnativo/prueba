## Por qué

Definir la guía de prioridades de despacho correspondiente a la solución C.

## Descartado

Ninguno.

## Decisiones

- **D1.** C solo crea docs/prioridad-despacho.md y no depende de ninguna tarea previa.
- **D2.** La guía recoge únicamente estos valores: Recibido → 1, En preparación → 2, Enviado → 0 y Cancelado → 0; cero significa que el pedido no se despacha.
- **D3.** Las dos specs ya están repartidas y registradas; D espera a C y su construcción no se publica hasta que se fusione la PR de C.
- **D4.** Este borrador corresponde a C, «Con repositorio», y a su guía de prioridades de despacho.
- **D5.** El repositorio es mailbotnativo/prueba y la fuente es la propia solicitud.
- **D6.** C no tiene requisitos de CI; se verifica leyendo la guía y ejecutando python3 -B -m pytest.

## Notas para la implementación

- **ea6be2f7-e966-4621-8c71-378be02d732a** · medium · scope

El alcance no exige que C cambie únicamente la guía. Una entrega que también modifique otros archivos podría satisfacer AC1.

- **6f9ae8b4-5858-4669-9358-896554d529c9** · medium · outcome_contract

La prueba de AC1 solo busca los cuatro estados y valores: no detectaría una guía que añadiera otro estado con prioridad, pese a la respuesta de limitarla a esos cuatro.

- **8ea417a3-1dd0-4300-a14f-04f877b95344** · medium · outcome_contract

Falta exigir la ejecución de python3 -B -m pytest. Una entrega que pase la búsqueda de AC1 pero falle esa comprobación no quedaría excluida.

- **501513ce-9fc6-46a9-b092-43e3bc2c8b90** · low · outcome_contract

La prueba de AC1 no verifica el significado de cero: encontrar los estados y valores no detectaría una explicación que dijera que un pedido con prioridad cero sí se despacha.