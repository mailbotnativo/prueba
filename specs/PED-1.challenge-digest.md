---
type: spec-complement
public_id: PED-SPEC-2
solution: PED
spec: b8f2b22c-66a0-42a2-93f7-af492ecf1430
path: specs/PED-1.md
spec_body: c91f1f45f2782fade79b4ec64ec737e1f839ec2b1da6a5083d057fcf42989ff4
---
## Criterios de aceptación

### AC1
Dado un pedido cancelado, cuando se abre la lista, entonces su estado dice «Anulado».
- `test`: Prueba propuesta: Dado un pedido cancelado, cuando se abre la lista, entonces su estado dice «Anulado».[^1]

### AC2
Dado un pedido de otro estado, cuando se abre la lista, entonces su estado no cambia.
- `test`: Prueba propuesta: Dado un pedido de otro estado, cuando se abre la lista, entonces su estado no cambia.[^1]

[^1]: localizado en vivo · mailbotnativo/prueba · specs/PED-1.md:1-11 · ee42cb93dc891d15c46b188066dc7af3ee8ad659 · git-blob:276ec27405a43c90192d7e178258cd97bfcdd55f

### command
```sh
python3 -B -m pytest -o junit_family=xunit1 --junitxml=report.xml
```

### contracts
- none

### effects
- none

### sweep
- none: la etiqueta de cada estado se escribe en un solo sitio de orders.py.


## Decisiones
- **D1.** Limitar el cambio a mostrar «Anulado» en los pedidos cancelados; mantener los demás estados. La respuesta no aporta un comando.
- **D2.** Se solicita el comando exacto de comprobación, pero no se ha especificado; queda pendiente.
- **D3.** Añadir pruebas automatizadas de la lista para pedidos cancelados; aclarar los demás casos, pues la respuesta está incompleta.

## Preguntas abiertas

- [P1] ¿Qué comando comprueba los criterios? — Sin redactar.

## Resumen del analista

- Secciones redactadas: Criterios de aceptación.
- Preguntas abiertas: P1.
- Índice: cobertura 95 %, 2026-12-31T09:34:54.718165+00:00. No se pudieron situar 4 fragmentos.
- Índice: cobertura 95 %, 2026-12-31T09:34:54.718165+00:00. No se pudieron situar 1 fragmentos.
- CI de mailbotnativo/prueba: revisión 1, al día; sin exigencias para una PR.
- Buscado en vivo: specs/PED-1.md.

## Por qué

Verificar la etiqueta de los pedidos cancelados sin alterar los demás estados.

## Descartado

Ninguno.

## Decisiones

- **D1.** Limitar el cambio a mostrar «Anulado» en los pedidos cancelados; mantener los demás estados. La respuesta no aporta un comando.
- **D2.** Se solicita el comando exacto de comprobación, pero no se ha especificado; queda pendiente.
- **D3.** Añadir pruebas automatizadas de la lista para pedidos cancelados; aclarar los demás casos, pues la respuesta está incompleta.

## Notas para la implementación

Ninguno.
