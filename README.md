# Feria Andina

MVP de **Cardón Software** para la cooperativa **«Manos de la Quebrada»**. Resuelve la pérdida de pedidos y la falta de control de stock y ventas, reemplazando el cuaderno y los pedidos por WhatsApp por una aplicación simple que funciona bien en el celular.

## Caso de estudio (Presentación)

### El problema
La cooperativa **«Manos de la Quebrada»** gestionaba sus productos y ventas mediante cuadernos y pedidos por WhatsApp, lo que generaba pérdida de pedidos, falta de control real de stock y dificultad para hacer seguimiento de ventas. El objetivo fue reemplazar ese flujo manual por una aplicación web simple y funcional desde el celular.

### Mi rol
Me desempeñé en **Aseguramiento de Calidad (QA), auditoría de contratos REST y revisión de código**:
- Diseñé la matriz de casos felices y casos borde (`RF1–RF5`) y documenté discrepancias contra `docs/openapi.yaml` en [`docs/qa-matriz.md`](https://github.com/FlorNV/feria-andina-integrador/blob/main/docs/qa-matriz.md) ([PR #32](https://github.com/FlorNV/feria-andina-integrador/pull/32)).
- Ejecuté code reviews técnicos y auditorías de reglas de negocio ([PR #35](https://github.com/FlorNV/feria-andina-integrador/pull/35), [PR #45](https://github.com/FlorNV/feria-andina-integrador/pull/45)), validando códigos de error HTTP (`403`/`409`), ownership por cooperativa y cobertura de pruebas.
- Definí y ejecuté recorridos de validación en vivo documentados en [`docs/guion-demo.md`](https://github.com/FlorNV/feria-andina-integrador/blob/main/docs/guion-demo.md).

### Decisiones técnicas
- **Contract-first (`docs/openapi.yaml`):** utilizamos el contrato OpenAPI 3 como fuente de verdad compartida entre frontend y backend, desacoplando rutas HTTP, servicios con lógica pura tipada y persistencia atómica sobre `api/data/datos.json` (con tests aislados en memoria o archivo temporal).
- **Integridad de stock y transiciones de estado:** validamos el stock disponible y bloqueamos retrocesos en los estados del pedido (`recibido → preparado → entregado`) respondiendo `409 Conflict`, junto con control de ownership por cooperativa (`403 Forbidden`) en cada operación protegida.

### Cómo usamos la IA
- Estandarizamos el trabajo con **skills reutilizables** (`.agents/skills/`) y registro de decisiones en `docs/bitacora.md`.
- Utilizamos asistencia de IA para generar borradores iniciales de casos borde y tests, que luego **auditamos manualmente** contra `docs/openapi.yaml` para descartar casos que no aplicaban y sumar validaciones críticas (como stock negativo/decimal en edición y estados `cargando` en frontend).
- Aplicamos flujos estructurados como `debug-error` (reproduciendo fallos primero con un test en rojo) y `refactor-seguro` (extrayendo funciones puras sin alterar contratos ni romper la suite existente).

### Impacto
- **Estabilidad verificada en CI:** alcanzamos **66 tests automatizados en API y 32 en frontend** pasando en GitHub Actions (`lint-y-tests` obligatorio) antes de cada merge a `main`.
- **Detección temprana de fallos:** la auditoría previa contra OpenAPI permitió corregir desalineaciones de contratos y bordes de persistencia antes de integrar cambios.

### Demo y Pitch
- **Repositorio original del equipo:** [FlorNV/feria-andina-integrador](https://github.com/FlorNV/feria-andina-integrador)
- **Recorrido de validación en vivo:** [`docs/guion-demo.md`](https://github.com/FlorNV/feria-andina-integrador/blob/main/docs/guion-demo.md)
- **Pitch del Módulo 8 (60 s):** [Ver pitch en YouTube](https://www.youtube.com/watch?v=abyDmS7Ndt8)

## Funcionalidades del MVP

- **RF1 · Roles y login simple:** dos roles, `cooperativa` y `comprador`.
- **RF2 · ABM de productos con stock:** alta, baja y modificación de productos.
- **RF3 · Pedidos con límite de stock:** el comprador arma y confirma un pedido; no se puede pedir más que el stock disponible (`409`).
- **RF4 · Estados del pedido:** la cooperativa cambia el estado `recibido → preparado → entregado`.
- **RF5 · Panel de ventas:** ventas por producto y por mes.

## Stack

- **Front (`web/`):** React, TypeScript, Redux Toolkit, Vitest y Testing Library.
- **Back (`api/`):** Node.js, Express y persistencia en archivo JSON `api/data/datos.json` mediante una capa de repositorio tipada en TypeScript estricto.
- **CI:** GitHub Actions (lint + tests en cada PR).
- **Contrato de API:** [`docs/openapi.yaml`](docs/openapi.yaml).

## Estructura

- `web/` frontend.
- `api/` backend; la persistencia es `api/data/datos.json` (seed inicial versionado).
- `docs/` documentación, contrato de API y plan de trabajo.

## Puesta en marcha (carpeta limpia)

Requisitos: **Node.js 20+** (sin motor de base de datos externo). No se necesitan servicios adicionales.

```bash
git clone https://github.com/FlorNV/feria-andina-integrador.git
cd feria-andina-integrador
```

### Instalar dependencias

```bash
cd api && npm install
cd ../web && npm install
```

### Levantar la aplicación

En dos terminales separadas:

```bash
# Terminal 1 · API (http://localhost:3000)
cd api
npm run dev
```

```bash
# Terminal 2 · Web (http://localhost:5173)
cd web
npm run dev
```

### Lint, tipos, tests y build

```bash
# API
cd api
npm run lint
npm run typecheck
npm test
npm run build   # opcional: compila a dist/

# Web
cd web
npm run lint
npm run typecheck
npm test
npm run build
```

> Los tests corren sobre un store en memoria o un archivo temporal y nunca modifican `api/data/datos.json`.

## Credenciales demo (seed)

El seed versionado en `api/data/datos.json` incluye estas cuentas de prueba (contraseña para todas: `demo1234`):

| Rol | Nombre | Email | Cooperativa |
|---|---|---|---|
| `cooperativa` | Rosa Vilte | `rosa@manosdelaquebrada.com` | Manos de la Quebrada |
| `cooperativa` | Marta Quispe | `marta@tejedorasdelnorte.com` | Tejedoras del Norte |
| `comprador` | Lucía Gómez | `lucia@comprador.com` | — |

## Documentación

- [`docs/openapi.yaml`](docs/openapi.yaml) · contrato oficial de la API (OpenAPI 3).
- [`docs/plan.md`](docs/plan.md) · equipo, roles, backlog y sprints.
- [`docs/qa-matriz.md`](docs/qa-matriz.md) · matriz de pruebas y auditoría QA.
- [`docs/bitacora.md`](docs/bitacora.md) · bitácora de uso de IA.
- [`docs/impacto.md`](docs/impacto.md) · medición de impacto.
- [`docs/cheatsheet.md`](docs/cheatsheet.md) · guía rápida del proyecto.
- [`CHANGELOG.md`](CHANGELOG.md) · cambios relevantes.

## Integración continua y protección de `main`

- **Workflow de CI:** [`.github/workflows/ci.yml`](.github/workflows/ci.yml) ejecuta el job requerido **`lint-y-tests`** en Node 20 sobre `push` a `main` y en cada `pull_request`. El job instala dependencias y corre `npm run lint` y `npm test` en `api/` y `web/` (omite una carpeta si aún no tiene `package.json`).
- **Protección activa de `main`:** requiere el check `lint-y-tests` en estado estricto (`strict: true`), exige **1 aprobación** de PR, aplica `enforce_admins` y no permite push directo ni force-push sobre `main`.
- **Flujo de PRs:** trabajar en ramas `feature/<issue>-<nombre>`, abrir PR hacia `main` referenciando la issue con `Closes #<issue>`, esperar la aprobación obligatoria y el check `lint-y-tests` en verde antes de mergear. Commits con **Conventional Commits** (`feat:`, `fix:`, `docs:`, `test:`, `chore:`).

## Equipo y flujo de trabajo

El equipo, roles, backlog priorizado y sprints están en [`docs/plan.md`](docs/plan.md).

## Próximos pasos (fuera del MVP)

- Pagos en línea.
- Envíos con seguimiento.
- Notificaciones.
- App nativa.
