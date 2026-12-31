---
type: feature
id: 40d78282-9102-4fa2-9e6f-357bde8ac5c3
solution: PED
public_id: PED-SPEC-3
status: ready
---
## Descripción y alcance

Pendiente: P1, P4.

## Criterios de aceptación

Pendiente: P5, P6, P7.

### AC1
docs/etiquetas-pedidos.md dice, para cada estado, lo que pide la solicitud: Recibido → Pendiente, En preparación → En preparación, Enviado → Enviado, Cancelado → Cancelado.
- `review` Responsable de «Con repositorio»: lee docs/etiquetas-pedidos.md y comprueba que Recibido, En preparación, Enviado y Cancelado aparecen con el valor pedido.

### command
```sh
grep -nE "Recibido|En preparación|Enviado|Cancelado" docs/etiquetas-pedidos.md && python3 -B -m pytest -o junit_family=xunit1 --junitxml=report.xml
```

### contracts
- none

### effects
- none

### sweep
- none: Solo se añade docs/etiquetas-pedidos.md. Ningún otro archivo cambia.


## Fundamentos

## Specs relacionadas

Pendiente: P8.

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

## Preguntas abiertas

- [P1] C, «Con repositorio»: crear mailbotnativo/prueba/docs/etiquetas-pedidos.md, una guía breve con Recibido → Pendiente, En preparación → En preparación, Enviado → Enviado y Cancelado → Cancelado. — Buscado en: orders.py.
- [P4] Dividir en exactamente dos specs pequeñas, una por solución. D espera a C: no publicar la construcción de D hasta que la PR de C se fusione. — Buscado en: orders.py. `review`: comprobar la fusión de la PR de C antes de publicar D.
- [P5] C: la guía breve en docs/etiquetas-pedidos.md recoge Recibido → Pendiente, En preparación → En preparación, Enviado → Enviado y Cancelado → Cancelado. — Buscado en: orders.py, specs/ORD-SPEC-2-build-walk-ab-1229-b-contador-de-pendientes/spec.md.
- [P8] D espera a C. No publicar la construcción de D hasta que la PR de C se fusione; el reparto consta de exactamente dos specs, una por solución. — Buscado en: orders.py, specs/ORD-SPEC-2-build-walk-ab-1229-b-contador-de-pendientes/spec.md. `review`: comprobar la fusión de la PR de C antes de publicar D.
- [P9] Las secciones enviadas no se escribieron: ¿cómo se pueden guardar las dos specs solicitadas? — Buscado en: orders.py, specs/ORD-SPEC-2-build-walk-ab-1229-b-contador-de-pendientes/spec.md.
- [P10] ¿Qué comprobaciones de CI se aplican a las rutas de C y D y cómo se verifica su ejecución? — Buscado en: orders.py, specs/ORD-SPEC-2-build-walk-ab-1229-b-contador-de-pendientes/spec.md.
- [P12] ¿Cómo se completarán las declaraciones de contratos, efectos y barrido sin las lecturas de alcance que fueron rechazadas? — Buscado en: orders.py, specs/ORD-SPEC-2-build-walk-ab-1229-b-contador-de-pendientes/spec.md.
- [P13] ¿Qué falta por comprobar? — No se pudo leer: No se pudo leer ese fichero en la rama actual. Puede que aún no se haya creado o que la organización lo excluya. Si hay que crearlo, indícalo.

- [P14] Las secciones enviadas no se escribieron: ¿cómo se pueden guardar las dos specs solicitadas? No hay secciones asignadas para completar en esta copia. — Buscado en: specs/ORD-SPEC-2-build-walk-ab-1229-b-contador-de-pendientes/spec.md, specs/PED-SPEC-1-build-walk-ab-1229-a-guia-de-estados/spec.md.
- [P15] ¿Cómo puede verificarse el contenido actual de docs/etiquetas-pedidos.md? Se solicita crear el archivo, pero la lectura no permitió verificarlo. — Buscado en: specs/ORD-SPEC-2-build-walk-ab-1229-b-contador-de-pendientes/spec.md, specs/PED-SPEC-1-build-walk-ab-1229-a-guia-de-estados/spec.md.

## Resumen del analista

- Secciones redactadas: ninguna.
- Preguntas abiertas: P1, P4, P5, P8, P9, P10, P12, P13, P14, P15.
- Índice: cobertura 94 %, 2026-12-31T09:34:28.232273+00:00. No se pudieron situar 2 fragmentos.
- Índice: cobertura 94 %, 2026-12-31T09:34:28.232273+00:00. No se pudieron situar 4 fragmentos.
- No se pudo leer ese fichero en la rama actual. Puede que aún no se haya creado o que la organización lo excluya. Si hay que crearlo, indícalo.
- Se ha mirado quién usa los ficheros que cambian en: Nativo-Code/xpectral-tests-pilot-orders, mailbotnativo/prueba.
- Buscado en vivo: specs/ORD-SPEC-2-build-walk-ab-1229-b-contador-de-pendientes/spec.md, specs/PED-SPEC-1-build-walk-ab-1229-a-guia-de-estados/spec.md.

[Inspección](challenge-digest.md)
