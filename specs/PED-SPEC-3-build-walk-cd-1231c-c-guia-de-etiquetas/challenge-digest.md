## Por qué

Documentar las etiquetas de C y aclarar su alcance, revisión y relación con D.

## Descartado

- Ejecutar pytest o CI para validar C; la comprobación es manual.
- Considerar que faltan por crear o guardar las dos specs.
- Usar la guía para modificar las etiquetas de la lista.

## Decisiones

- **D1.** C solo añade docs/etiquetas-pedidos.md y no tiene dependencias previas.
- **D2.** La división en dos specs ya está registrada; esta es C y D depende de la fusión de su PR.
- **D3.** La guía recoge únicamente estos valores: Recibido → Pendiente; En preparación → En preparación; Enviado → Enviado; Cancelado → Cancelado.
- **D4.** La espera de D ya figura en su spec; C puede avanzar sin esperar a otra solución.
- **D5.** Ambas specs ya están creadas y guardadas; esta corresponde a C y no queda nada por guardar.
- **D6.** C se valida mediante lectura humana, sin pruebas ni CI; D utiliza el trabajo tests.
- **D7.** Antes de congelar la spec, una persona redactará contratos, efectos y barrido; C solo incorpora la guía.
- **D8.** No se requiere ninguna comprobación adicional: una persona revisa la guía, único alcance de C.
- **D9.** Las dos specs ya están guardadas y esta copia no tiene contenido pendiente de guardar.
- **D10.** La guía todavía no existe y se creará durante la construcción de C.
- **D11.** La guía y la lista son independientes: la guía no determina las etiquetas de la lista y PED-1 sigue vigente.

## Notas para la implementación

- **e57615b2-ab63-46ff-bcfe-141d04b3d303** · medium · outcome_contract

AC1 y su revisión permiten una quinta correspondencia: una guía con los cuatro pares pedidos y «Devuelto → Devuelto» pasaría la comprobación, aunque se decidió incluir exactamente los cuatro valores y nada más.

- **2b7619cc-60f2-49a4-9548-6809c45b47b4** · medium · scope

El alcance sigue como pendiente y no incorpora explícitamente que C solo crea la guía y no espera a nada. Una construcción que modificase otro archivo o esperase a D no quedaría descartada por la sección de alcance.

- **693d2a42-19ff-41e9-bcba-1ddb91474a42** · medium · outcome_contract

Faltan las declaraciones de contratos, efectos y barrido que una persona debe escribir antes de congelar la spec. Congelarla con P5, P6 y P7 pendientes dejaría esa condición sin cumplir.