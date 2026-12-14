# Retro · Sprint del proyecto integrador (Feria Andina)

**Fecha:** 2026-12-14 · **Formato:** Empezar · Dejar · Seguir

> **Dinámica aplicada:** cada uno de los 4 integrantes del equipo (Tech Lead/DevOps, Front, Back y QA) escribió sus notas en silencio durante 5 minutos, sin nombres y enfocadas en hechos observables del sprint, antes de ponerlas en común y agruparlas por tema. Los acuerdos finales fueron decididos por el equipo.

## Empezar

- **Asignar explícitamente 1 revisor al abrir cada PR** y acordar un tiempo máximo de revisión, para evitar que un PR quede esperando sin dueño claro *(4/4 coincidencias)*.
- **Vincular cada issue al Project Board en el momento de crearse** y revisar el tablero con filtro `is:issue` (abiertos + cerrados), para evitar que tarjetas ya cerradas queden afuera por el filtro por defecto `is:open` *(3/4 coincidencias)*.
- **Correr `npm run typecheck` dentro del pipeline de CI** (`.github/workflows/ci.yml`), ya que hoy el script existe en `api/` y `web/` pero solo se ejecuta en local *(3/4 coincidencias)*.
- **Avisar disponibilidad con anticipación en el canal del equipo** al inicio de cada sprint para rebalancear issues a tiempo sin generar cuellos de botella en un solo rol *(2/4 coincidencias)*.

## Dejar

- **Abrir PRs o aplicar cambios generados por IA antes de validar el plan contra `AGENTS.md` y `docs/openapi.yaml`** — al inicio del proyecto un PR generado antes de unificar el stack (PostgreSQL y sin issues) tuvo que cerrarse sin mergear y generó ~15 minutos de retrabajo *(4/4 coincidencias)*.
- **Dejar acuerdos o definiciones operativas únicamente en el chat** sin bajarlas a un documento versionado del repo *(3/4 coincidencias)*.
- **Dar por completos los tests de interfaz sin comprobar explícitamente los estados intermedios (`cargando`)** ni revisar la UI en ancho móvil real (`360px` / `375px`), donde apareció un salto de línea no deseado en el encabezado *(2/4 coincidencias)*.
- **Confiar en que las pruebas manuales no alteran el seed versionado** sin recordar restaurar `api/data/datos.json` al terminar una demo local *(2/4 coincidencias)*.

## Seguir

- **Mantener un contrato único (`docs/openapi.yaml`) y una matriz QA previa (`docs/qa-matriz.md`)**, que permitió detectar 8 ambigüedades antes de escribir código de negocio *(4/4 coincidencias)*.
- **Sostener la disciplina `1 issue = 1 responsable = 1 PR` con `Closes #<issue>`, protección activa de `main` y CI bloqueante sin servicios externos**, lo que mantuvo los 98 tests del cierre del MVP en verde de principio a fin *(4/4 coincidencias)*.
- **Hacer revisiones de PR con evidencia (archivo y línea) y veredicto explícito (`aceptar` / `ajustar` / `descartar`)**, que detectó descalces reales contra OpenAPI (`404` vs `403`, enum `PedidoEstadoInput`) antes del cierre *(3/4 coincidencias)*.
- **Aplicar la práctica de reproducir cada bug con un test en rojo antes del fix** (como ocurrió con la escritura innecesaria en lecturas de `RepositorioJson`) *(3/4 coincidencias)*.

## Acuerdos de acción

| Acuerdo | Responsable | Se revisa |
| --- | --- | --- |
| Al abrir cada PR se asigna explícitamente 1 revisor en GitHub y se comparte el link en el chat; el review (con veredicto `aceptar`/`ajustar`/`descartar`) se completa en un máximo de **12 horas hábiles**, procurando PRs chicos (1 issue acotado o ≤ 300 líneas de código). | Tech Lead / DevOps (`@FlorNV`) | Inicio de la retro del próximo sprint (Clase 7) |
| Todo issue nuevo se vincula al Project Board en el momento de crearse y, antes de cada checkpoint, se verifica el tablero filtrando `is:issue` (abiertos y cerrados) para confirmar que no falte ninguna tarjeta. | Front (`@Leo-apu`) | Inicio de la retro del próximo sprint (Clase 7) |
| Incorporar `npm run typecheck` en el job `lint-y-tests` de `.github/workflows/ci.yml` (en `api/` y `web/`) y exigir que cada bug detectado en QA o pruebas manuales agregue un test que falle antes de aplicar el fix. | QA (`@ElioNRodriguez`) | Inicio de la retro del próximo sprint (Clase 7) |
