---
type: feature
id: 8b609f4a-0887-4c71-bb13-419729a8934a
solution: PED
public_id: PED-SPEC-3
status: ready
---
## Descripción y alcance

Pendiente: P1.

## Criterios de aceptación

Pendiente: P4, P5, P6.

### AC1
docs/prioridad-despacho.md dice, para cada estado, lo que pide la solicitud: Recibido → 1, En preparación → 2, Enviado y Cancelado → 0. Cero indica que un pedido no se despacha.
- `test`: small. Al buscar Recibido, En preparación, Enviado y Cancelado en docs/prioridad-despacho.md, cada estado aparece con el valor pedido.

### command
```sh
grep -nE "Recibido|En preparación|Enviado|Cancelado" docs/prioridad-despacho.md && python3 -B -m pytest -o junit_family=xunit1 --junitxml=report.xml
```

### contracts
- none

### effects
- none

### sweep
- none: Solo se añade docs/prioridad-despacho.md. Ningún otro archivo cambia.


## Fundamentos

## Specs relacionadas

Pendiente: P7.

## Decisiones
- **D1.** C solo crea docs/prioridad-despacho.md y no depende de ninguna tarea previa.
- **D2.** La guía recoge únicamente estos valores: Recibido → 1, En preparación → 2, Enviado → 0 y Cancelado → 0; cero significa que el pedido no se despacha.
- **D3.** Las dos specs ya están repartidas y registradas; D espera a C y su construcción no se publica hasta que se fusione la PR de C.
- **D4.** Este borrador corresponde a C, «Con repositorio», y a su guía de prioridades de despacho.
- **D5.** El repositorio es mailbotnativo/prueba y la fuente es la propia solicitud.
- **D6.** C no tiene requisitos de CI; se verifica leyendo la guía y ejecutando python3 -B -m pytest.

## Preguntas abiertas

- [P1] C, «Con repositorio»: crear \`mailbotnativo/prueba/docs/prioridad-despacho.md\`, una guía breve: Recibido → 1, En preparación → 2, Enviado y Cancelado → 0. Cero indica que un pedido no se despacha. Sus propios archivos deben cambiar. — Sin redactar.
- [P4] C: la guía documenta Recibido → 1, En preparación → 2, Enviado y Cancelado → 0, y que cero indica que un pedido no se despacha. — Sin redactar.
- [P7] Repartir en exactamente dos specs pequeñas, una por solución: C «Con repositorio» y D «Pilot orders». D espera a C. No publicar la construcción de D hasta que la PR de C se fusione. — Sin redactar.
- [P8] ¿Qué spec de las dos está asignada a este borrador? — Sin redactar.
- [P9] ¿Cuáles son los identificadores de los repositorios y dónde está el material de la solicitud para poder leerlos y citar las secciones? — Sin redactar.
- [P10] ¿Qué requisitos de CI y pruebas se aplican a los archivos afectados? No se pudieron verificar ni guardar las secciones sin fuentes. — Sin redactar.

## Resumen del analista

- Secciones redactadas: ninguna.
- Preguntas abiertas: P1, P4, P7, P8, P9, P10.
- Índice: cobertura 93 %, 2026-12-30T22:00:45.083837+00:00.
- Índice: cobertura 93 %, 2026-12-30T22:00:45.083837+00:00.
- Índice: cobertura 93 %, 2026-12-30T22:00:45.083837+00:00.

[Inspección](challenge-digest.md)
