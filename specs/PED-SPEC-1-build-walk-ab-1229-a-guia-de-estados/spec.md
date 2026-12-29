---
type: feature
id: ccfe9abf-7759-4067-afac-bbe39827405f
solution: PED
public_id: PED-SPEC-1
status: ready
---
## Descripción y alcance

En «Con repositorio», explicar en mailbotnativo/prueba/docs/estados.md qué estados son pendientes. El código actual considera pendientes solo Recibido y En preparación; Enviado y Cancelado no lo son. La guía debe reflejar esa clasificación.[^5]

[^5]: localizado en vivo · mailbotnativo/prueba · orders.py:1-70 · 6ff9583aff5010b5e1f49bd7f5a5162f43454ba0 · git-blob:fc8a311c58c3c712f98f4d3acb5462998a38bc46

## Criterios de aceptación

### AC1
La guía explica que Recibido y En preparación son estados pendientes, y Enviado y Cancelado no lo son; solo Recibido y En preparación cuentan como pendientes.[^1]
- `test`: Revisar la guía y confirmar las cuatro clasificaciones; su lectura fue rechazada y su contenido actual no está verificado.[^2]

### command
```sh
grep -nE "Recibido|En preparación|Enviado|Cancelado" docs/estados.md && python3 -B -m pytest -o junit_family=xunit1 --junitxml=report.xml
```

### contracts
- none

### effects
- none

### sweep
- none: Solo se añade docs/estados.md. README.md, orders.py y test_orders.py ya nombran los mismos estados y no se cambian.


## Fundamentos

## Specs relacionadas

B espera a A solo para ordenar la entrega; ambas specs son construibles por separado y B no depende de que exista la guía.[^3][^4]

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

## Preguntas abiertas

- [P1] A, «Guía de estados», en Con repositorio: explicar en mailbotnativo/prueba/docs/estados.md qué estados son pendientes; comprobar la clasificación de los cuatro estados. A es construible por separado; B espera a A solo para ordenar la entrega. — Buscado en: orders.py, test\_orders.py.
- [P2] La lectura de docs/estados.md fue rechazada; su contenido actual no está verificado. La CI de ambos repositorios tampoco pudo verificarse. — Buscado en: orders.py, test\_orders.py.
- [P3] ¿Qué comando comprueba los criterios? — Sin redactar.
- [P4] ¿Qué comprobaciones de CI se aplican a las rutas solicitadas y cómo se ejecutan? — Buscado en: orders.py, test\_orders.py.
- [P5] ¿Cómo puede verificarse el contenido actual de la guía, cuya lectura fue rechazada? — Buscado en: orders.py, test\_orders.py.
- [P6] ¿Cómo se completarán las declaraciones de contratos, efectos y barrido, dado que no pudieron leerse los archivos de composición o módulos? — Buscado en: orders.py, test\_orders.py.
- [P8] ¿Qué falta por comprobar? — No se pudo leer: No se buscó a las 13:39 UTC. Reintenta la lectura más tarde.

[^1]: localizado en vivo · Nativo-Code/xpectral-tests-pilot-orders · orders.py:1-70 · 1d20aed90519cc6d0b0bcf5c871d4ee55bad068b · git-blob:fc8a311c58c3c712f98f4d3acb5462998a38bc46

[^2]: localizado en vivo · Nativo-Code/xpectral-tests-pilot-orders · test\_orders.py:1-31 · 1d20aed90519cc6d0b0bcf5c871d4ee55bad068b · git-blob:c3e943868c29aa2a7cbc2e9fe53aeb97dc652bc3

[^3]: localizado en vivo · Nativo-Code/xpectral-tests-pilot-orders · orders.py:1-70 · 1d20aed90519cc6d0b0bcf5c871d4ee55bad068b · git-blob:fc8a311c58c3c712f98f4d3acb5462998a38bc46

[^4]: localizado en vivo · mailbotnativo/prueba · orders.py:1-70 · 6ff9583aff5010b5e1f49bd7f5a5162f43454ba0 · git-blob:fc8a311c58c3c712f98f4d3acb5462998a38bc46

- [P9] La lectura de docs/estados.md fue rechazada y su contenido actual no está verificado. ¿Cómo puede verificarse antes de modificar la guía? La CI aplicable a la ruta tampoco pudo verificarse: ¿qué comprobaciones se aplican y cómo se ejecutan? ¿Qué comando comprueba el contenido de la guía? — Buscado en: orders.py, test\_orders.py.

## Resumen del analista

- Secciones redactadas: Descripción y alcance, Criterios de aceptación, Specs relacionadas.
- Preguntas abiertas: P1, P2, P3, P4, P5, P6, P8, P9.
- Índice: cobertura 87 %, 2026-12-29T13:37:34.578148+00:00.
- Índice: cobertura 87 %, 2026-12-29T13:37:34.578148+00:00.
- Índice: cobertura 87 %, 2026-12-29T13:37:34.578148+00:00.
- Índice: cobertura 87 %, 2026-12-29T13:37:34.578148+00:00.
- CI de Nativo-Code/xpectral-tests-pilot-orders: no se sabe qué exige (aún no se ha leído). El Analista no la ha consultado.
- CI de mailbotnativo/prueba: no se sabe qué exige (motivo no disponible).
- Buscado en vivo: orders.py, test\_orders.py.

[Inspección](challenge-digest.md)
