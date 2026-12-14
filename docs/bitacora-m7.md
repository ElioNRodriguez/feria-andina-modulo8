# Bitácora M7 · Antes y después

Registro del trabajo en equipo de **Cardón Software** (`@FlorNV`, `@Leo-apu`, `@GaffRivolta`, `@ElioNRodriguez`) sobre un cambio real de **Feria Andina**, usando la IA como editora y no como autora.

> **Nota previa de repositorio:** antes de crear el issue se sumaron las plantillas `.github/ISSUE_TEMPLATE/bug.md` y `.github/pull_request_template.md` en la rama por defecto (`main`) mediante el PR dedicado [#49](https://github.com/FlorNV/feria-andina-integrador/pull/49), para mantener un solo propósito por PR.

---

## Issue ([#50](https://github.com/FlorNV/feria-andina-integrador/issues/50))

- **Mi borrador:**

  > **Título:** Fix - sincronización de stock en el carrito (error 409)
  >
  > solucionar el Problema de sincronización de stock en el carrito (error 409)
  >
  > Cuando un comprador arma un pedido y mientras tanto la cooperativa baja el stock del producto, al confirmar sale el error de falta de stock y en el catálogo se actualiza, pero en el carrito sigue mostrando el stock viejo y deja seguir sumando unidades de más.
  >
  > - En una ventana normal entrá como Lucía (cuenta demo compradora, `[contraseña demo del README omitida]`) y agregá 5 unidades de "Bufanda de llama" (Manos de la Quebrada, stock inicial 10). No confirmes todavía.
  > - En incógnito entrá como Rosa (cuenta demo cooperativa, `[contraseña demo del README omitida]`), andá a productos y bajale el stock de "Bufanda de llama" de 10 a 2.
  > - Volvé a la ventana de Lucía sin recargar y tocá "Confirmar pedido".
  > - Vas a ver que sale el error 409 y el catálogo abajo sí se actualiza a "Poco stock (2)", PERO adentro del panel "Tu pedido" sigue diciendo "máx. 10" y el botón "+" sigue habilitado dejando subir hasta 10 aunque solo quedan 2.
  >
  > Debería actualizarse el stock también en el carrito para que no deje agregar más de lo que hay.
  > Las cantidades en el carrito deben actualizarse.
  >
  > responsable: Leo-apu · rama: `fix/<issue>-sincronizar-stock-carrito-409`

- **Prompt de revisión:**

  ```text
  Revisá este issue como si lo tuvieras que resolver vos.
  Marcá qué falta para poder reproducirlo y qué frases son ambiguas.
  No lo reescribas: devolveme una lista de preguntas.
  ```

- **Qué le sumé por la IA:**
  - Título específico con qué falla y dónde: `[Bug]: El panel "Tu pedido" no actualiza el stock máximo en el carrito tras error 409`.
  - Sección **Entorno y evidencia** completa: entorno local (`api/` en `localhost:3000` y `web/` en `localhost:5173`), seed limpio `api/data/datos.json`, roles involucrados, navegador/SO (`Brave` en `Windows 10`), rama `main` y evidencia exacta del `HTTP 409`.
  - Referencia a las cuentas demo del `README.md` sin escribir contraseñas literales en el issue.
  - Pantallas y acciones exactas en pasos numerados (catálogo público, `/panel/productos`, botón *Editar* y *Guardar cambios*, confirmación sin recargar).
  - Resolución de la ambigüedad de *"Las cantidades en el carrito deben actualizarse"*: se especificó en **Resultado esperado** que el tope visible pasa de `máx. 10` a `máx. 2`, el botón `+` queda deshabilitado y la cantidad elegida (`5`) se mantiene visible para que el comprador la baje manualmente o quite el ítem.
  - Caso borde de stock `0` o producto dado de baja (`máx. 0` y `+` deshabilitado).
  - Se retiró la metadata interna de responsable/rama del cuerpo técnico y se cargó en **Assignees** y **Labels** (`bug`) de GitHub.

- **Qué descarté y por qué:**
  - **Pregunta descartada de la IA:** *"¿La actualización del carrito debe ocurrir solo después del 409, o también mientras el comprador aún no confirma el pedido?"*
  - **Motivo:** actualizar el carrito en vivo antes de confirmar requeriría *polling* periódico o WebSockets desde el servidor, lo cual excede un bugfix acotado y está fuera del alcance del MVP definido en `AGENTS.md`. Se dejó explícito en **Contexto** que el issue cubre únicamente la sincronización tras el error `409`.

- **Versión final:** publicada en [Issue #50](https://github.com/FlorNV/feria-andina-integrador/issues/50) usando la plantilla `.github/ISSUE_TEMPLATE/bug.md` con las 5 secciones completas (*Contexto*, *Pasos para reproducir*, *Resultado esperado*, *Resultado obtenido* y *Entorno y evidencia*).

---

## PR ([#51](https://github.com/FlorNV/feria-andina-integrador/pull/51))

- **Qué tuve que aclarar para que se entienda sin mí:**
  Durante la revisión del PR #51 por parte de `@GaffRivolta` (quien lo evaluó como alguien fuera de la conversación del bug #50), surgieron dos aclaraciones concretas que se incorporaron a la descripción del PR:
  1. **Fuera de alcance funcional en *Para revisar*:** la versión inicial solo listaba qué archivos no se modificaban (`api/`, `docs/openapi.yaml`, `api/data/datos.json`, `PanelCarrito.tsx`), pero no dejaba explícito que **no se agrega sincronización en tiempo real ni *polling* antes de confirmar** y que el carrito solo se actualiza al recargarse el catálogo de la cooperativa.
  2. **Regla en caso intermedio (`10 → 2` con `5` unidades) y sincronización de `precioUnitario`/`nombre` en *Qué cambia*:** la descripción inicial solo explicitaba que se conserva la cantidad elegida visible cuando el stock baja a `0`, dejando implícito el caso intermedio (`10 → 2`) en los pasos manuales; además se agregó el motivo de actualizar también `precioUnitario` y `nombre` (evitar datos desactualizados si la cooperativa editó el producto en paralelo al stock).

---

## Mensaje a Rosa

- **Borrador:**

  > Hola Rosa, te queríamos comentar que detectamos un inconveniente técnico en la plataforma y ya estamos trabajando en ello.
  > Sucede que, si una cooperativa reduce el stock de un producto en el mismo momento en que un usuario está armando su carrito, la página no actualiza esa disponibilidad en tiempo real. Como resultado, el sistema intenta procesar una cantidad que ya no existe y bloquea la confirmación del pedido.
  > Ya identificamos la causa y estamos ajustando la validación del stock para que el usuario reciba un aviso inmediato y pueda completar su compra sin problemas. Te avisamos apenas quede resuelto.

- **Prompt de revisión:**

  ```text
  Revisá este borrador de mensaje para Rosa Vilte (coordinadora de la cooperativa Manos de la Quebrada, no es técnica).
  No lo reescribas todavía:
  1. Marcá toda la jerga técnica y las frases confusas.
  2. Indicá si empieza por el cómo técnico en vez de por lo que cambia para ella.
  3. Revisá si supera las 120 palabras, si deja claro si ella tiene que hacer algo y cuándo lo va a ver.
  4. No agregues promesas, plazos, entusiasmo exagerado ni datos que no estén en el borrador.
  ```

- **Qué le sumé por la IA:**
  - Empezar la primera línea directamente por el beneficio para Rosa y quienes compran, en lugar de arrancar por el problema técnico interno.
  - Corregir la contradicción con el alcance real: se sacaron las menciones a *"en tiempo real"* y *"aviso inmediato"* (que prometían algo que el equipo no implementó) y las frases en curso (*"estamos trabajando / te avisamos apenas quede resuelto"*), reflejando que el cambio ya quedó resuelto.
  - Aclarar explícitamente que la cooperativa **no tiene que hacer nada distinto** al cargar productos ni actualizar disponibilidad.
  - Pulir estilo final para evitar repetición (*"ajusta / ajustar"* → *"actualiza / ajustar"*) y reemplazar *"la plataforma"* por *"Feria Andina"*.

- **Qué descarté y por qué:**
  - **Conservar la palabra «stock» en el cierre:** la IA sugirió reemplazar *"stock"* por *"unidades disponibles"* en todo el texto; se usó *"disponibilidad / unidades"* en el cuerpo pero se descartó eliminarla en el cierre (*"actualizar el stock"*) porque Rosa usa esa palabra a diario en la gestión de la cooperativa.
  - **Evitar decir «en la próxima publicación»:** se ajustó a *"ya quedó listo en la nueva versión de Feria Andina"* porque el arreglo ya fue mergeado y evita insinuar un plazo o aviso pendiente que el equipo no comprometió.

- **Versión final (79 palabras):**

  > Hola Rosa, ya quedó resuelto el problema que trababa la confirmación de pedidos cuando bajaba la disponibilidad: ahora, si al confirmar el pedido quedan menos unidades de las pedidas, el resumen actualiza la cantidad máxima disponible y evita sumar de más para que quienes compran puedan ajustar su pedido y confirmar sin trabarse.
  > Esto ya quedó listo en la nueva versión de Feria Andina. Ustedes no tienen que hacer nada distinto al cargar productos ni al actualizar el stock.

- **Jerga que saqué:**
  - `detectamos un inconveniente técnico en la plataforma` → reemplazado por el problema concreto que trababa la confirmación de pedidos.
  - `estamos trabajando en ello` / `estamos ajustando` / `te avisamos apenas quede resuelto` → eliminado por no reflejar el estado real ya resuelto y evitar promesas pendientes.
  - `en tiempo real` / `aviso inmediato` → eliminado (jerga técnica y promesa fuera de alcance).
  - `procesar una cantidad` → reemplazado por pedir más unidades de las que quedan / actualizar la cantidad máxima disponible.
  - `bloquea la confirmación` → traducido a *trababa la confirmación* / *confirmar sin trabarse*.
  - `identificamos la causa` / `validación del stock` → eliminado (lenguaje interno de desarrollo).
  - `usuario` → reemplazado por *quienes compran*.
  - `la plataforma` → reemplazado por *Feria Andina*.
