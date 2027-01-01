---
type: feature
id: 9fc24492-2ff7-4261-badf-b457278c246f
solution: PED
public_id: PED-SPEC-5
status: ready
---
## Descripción y alcance

Se añade docs/glosario-pedidos.md, una guía breve con una línea para cada estado de un pedido: Recibido, En preparación, Enviado y Cancelado. Ningún otro archivo cambia.

## Criterios de aceptación

### AC1
docs/glosario-pedidos.md explica en una línea qué significa cada estado de un pedido: Recibido, En preparación, Enviado y Cancelado.
- `test`: small. El comando comprueba que la guía nombra los cuatro estados.

### command
```sh
grep -nE "Recibido|En preparación|Enviado|Cancelado" docs/glosario-pedidos.md
```

### contracts
- none

### effects
- none

### sweep
- none: Solo se añade docs/glosario-pedidos.md. Ningún otro archivo cambia.


## Fundamentos

## Specs relacionadas

## Decisiones
- **D1.** Se propone añadir docs/glosario-pedidos.md; la respuesta pide únicamente mostrar una cifra junto al título a quienes ya ven el listado y mantener lo demás sin cambios. Su relación con la guía no está clara.
- **D2.** La guía propuesta tendría una línea por estado, pero la misma respuesta sobre la cifra no confirma ese resultado.
- **D3.** La respuesta inicial sobre la cifra no identifica el repositorio; una aclaración posterior sí lo hace.
- **D4.** La respuesta sobre la cifra no define los significados de Recibido, En preparación, Enviado y Cancelado; quedan pendientes.
- **D5.** La respuesta sobre la cifra no especifica cómo verificar la guía ni qué controles de integración continua aplican.
- **D6.** Añadir el archivo al repositorio que mantiene el listado de pedidos.

## Preguntas abiertas

- [P1] Añadir \`docs/glosario-pedidos.md\`, una guía breve que explique en una línea qué significa cada estado de un pedido: Recibido, En preparación, Enviado y Cancelado. — Sin redactar.

- [P2] Existe \`docs/glosario-pedidos.md\` como guía breve, con una línea que explique el significado de cada uno de estos estados: Recibido, En preparación, Enviado y Cancelado. — Sin redactar.

- [P3] ¿En qué repositorio debe añadirse docs/glosario-pedidos.md? — Sin redactar.
- [P4] ¿Qué significado debe explicar la guía para cada estado: Recibido, En preparación, Enviado y Cancelado? — Sin redactar.
- [P5] ¿Cómo debe verificarse la guía y qué controles de integración continua se aplican al archivo? — Sin redactar.

## Resumen del analista

- Secciones redactadas: ninguna.
- Preguntas abiertas: P1, P2, P3, P4, P5.
- Índice: cobertura 95 %, 2026-12-31T09:34:54.718165+00:00. No se pudieron situar 4 fragmentos.
- Índice: cobertura 95 %, 2026-12-31T09:34:54.718165+00:00. No se pudieron situar 2 fragmentos.
- Índice: cobertura 95 %, 2026-12-31T09:34:54.718165+00:00. No se pudieron situar 4 fragmentos.
- Índice: cobertura 95 %, 2026-12-31T09:34:54.718165+00:00. No se pudieron situar 3 fragmentos.
- contracts: sin declaración. effects: sin declaración. sweep: sin declaración.

[Inspección](challenge-digest.md)
