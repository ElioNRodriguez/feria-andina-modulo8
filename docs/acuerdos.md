# Acuerdos de trabajo remoto · Equipo Cardón Software (Feria Andina)

> En remoto, lo que no está escrito no existe. Estos acuerdos complementan `AGENTS.md` y `docs/plan.md`, y se revisan al inicio de cada retrospectiva.

## 1. Horarios de superposición y ritmo de trabajo

- **Horario de superposición del equipo:** **20:00 a 22:00 h (ART)**. En esta franja se concentran los check-ins cortos (máx. 15 min), demos internas, pair programming y destrabes síncronos.
- **Fuera de la franja de superposición:** el trabajo es **100% asíncrono**. Se pueden dejar mensajes, issues o PRs en cualquier horario, sin esperar respuesta inmediata.
- **Aviso de disponibilidad:** si un integrante no puede conectarse en la franja acordada o necesita ceder una historia, avisa en el chat al inicio del día para reasignar el issue a tiempo sin frenar al resto.

## 2. Qué va por cada canal (síncrono vs. asíncrono)

| Canal | Para qué se usa | Qué NO va acá |
| --- | --- | --- |
| **Tablero (GitHub Projects)** | Fuente de verdad de qué está `Todo`, `In Progress` o `Done` y quién es responsable de cada tarjeta. | Conversaciones largas o definiciones técnicas. |
| **Issues y PRs (GitHub)** | Criterios de aceptación, reporte de bugs (`.github/ISSUE_TEMPLATE/bug.md`), descripción estructurada de PR (`.github/pull_request_template.md`), decisiones técnicas con contexto, veredictos QA (`aceptar` / `ajustar` / `descartar`) y cierre con `Closes #<issue>`. | Temas personales o coordinación de horarios. |
| **Chat del equipo (WhatsApp)** | Coordinación rápida del día, aviso de disponibilidad, pedido de review (con link al PR) y alertas de bloqueo. Si surge una decisión técnica en el chat, se pasa al issue o a `docs/`. | Decisiones técnicas sin registro en GitHub ni feedback delicado en público. |
| **Documentación (`docs/`, `AGENTS.md`, `README.md`)** | Memoria compartida del equipo: contrato `docs/openapi.yaml`, matriz QA, acuerdos, plan y bitácora de IA. | Borradores sin validar, críticas con nombres propios o secretos / datos personales. |

- **Regla síncrono vs. asíncrono:** usamos **llamada corta (10–15 min)** solo para destrabar bloqueos que no se resuelven en 2 mensajes, tomar decisiones de arquitectura o conversar temas delicados en privado. Todo lo demás va **asíncrono por escrito**.

## 3. Tiempos máximos de respuesta (SLA internos)

- **Revisión de PRs:** máximo **12 horas hábiles** desde que se abre el PR, se asigna el revisor en GitHub y se comparte el link en el chat (en cierre de sprint, dentro de la franja `20:00–22:00 h`). Quien abre el PR siempre asigna explícitamente a quien revisa.
- **Consultas técnicas en issues o chat (no urgentes):** dentro de la siguiente franja activa (máximo **24 horas hábiles**).
- **Bloqueos críticos** (CI en rojo sobre `main` o dependencia que frena a otro integrante): aviso inmediato en el chat y, si no se destraba rápido, llamada corta en superposición.
- **Feedback entre integrantes:** se da pronto, en privado y usando el modelo **SBI** (*Situación · Comportamiento · Impacto*), enfocado en hechos y nunca en etiquetas personales.

## 4. Definición de Terminado (Definition of Done)

Una historia o tarea se considera **terminada (`Done`)** únicamente cuando cumple todos estos puntos:

1. **Código limpio y seguro:** TypeScript estricto sin `any`, sin `key={index}`, sin secretos ni archivos `.env`, respetando `AGENTS.md`.
2. **Calidad verificada en local:** `npm run lint` (0 warnings), `npm run typecheck` y `npm test` en verde (`api/` y/o `web/`), corriendo sobre store en memoria/temporal sin modificar `api/data/datos.json`.
3. **Reglas probadas:** cada regla de negocio o bug corregido cuenta con un test que falla si se rompe a propósito; en Front, se validan comportamiento (carga, éxito, error) y vista móvil (`360px` / `375px`).
4. **Contrato y documentación al día:** si cambia alguna ruta, campo o código HTTP (`400/401/403/404/409`), `docs/openapi.yaml` se actualiza en el mismo PR.
5. **Revisión y CI obligatorios:** rama `feature/<issue>-<nombre>` (o `fix/`/`docs/`), PR con la plantilla oficial (`.github/pull_request_template.md`), revisor asignado, `Closes #<issue>`, **al menos 1 aprobación** de otro integrante y job **`lint-y-tests` en verde** antes de mergear a `main`.
6. **Tablero sincronizado:** issue cerrado y confirmado en columna `Done` del Project Board.

## 5. Cambios incorporados después de la retro del proyecto integrador

A partir de la retrospectiva documentada en [`docs/retro-sprint.md`](retro-sprint.md), sumamos estos tres acuerdos operativos:

1. **Revisor asignado al abrir el PR + límite de 12 h hábiles** con veredicto explícito (`aceptar` / `ajustar` / `descartar`) y PRs acotados.
2. **Vinculación inmediata al Project Board al crear cada issue** y verificación con filtro `is:issue` (abiertos + cerrados) antes de cada checkpoint.
3. **Ejecución de `npm run typecheck` en CI** (en `api/` y `web/`) y regla de **test fallido previo** ante cualquier bug detectado en QA o pruebas manuales.

> **Revisión de este documento:** revisamos el cumplimiento de estos acuerdos al inicio de cada retrospectiva (próxima revisión: **Clase 7**).
