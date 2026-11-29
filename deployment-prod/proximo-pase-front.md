# Próximo pase a producción — Panel (documento vivo)

**Abierto:** 2026-10-17
**Repositorio:** `encodebiz-front-saas` · **Cadena:** `develop → staging → main` · **Producción:** Vercel, proyecto `encodebiz-front-saas`, despliega `main`
**Va con:** [proximo-pase-back.md](./proximo-pase-back.md). Este documento es solo el panel; lo
del back aparece como **prerrequisito**, con su número de sección allí.
**Estado:** Abierto. Todo está **PENDIENTE** mientras no lleve fecha y resultado.

---

## 0. Resumen

- **Variables de Vercel: faltan dos, y nada más.** Revisado el 17-oct contra el código de
  `develop`, entrada a entrada de la tabla del proxy y cada `process.env`. Las dos son de la §2
  del back (conector y alta por plantilla). Si faltan, el panel no se rompe: la sección del
  conector dice «no disponible» y el diálogo de importar plantilla da un error. Ver §2.
- **El back va primero, siempre.** Casi todo lo nuevo del panel llama a rutas que hoy solo
  existen en `staging` de la API. Con el panel nuevo y la API vieja, esas pantallas dan error
  (ninguna tumba nada más). Ver §3.
- **Sin cambios de build.** Ni dependencias, ni `package.json`, ni `next.config.ts`.
- **Ramas sanas.** `main` está entero dentro de `staging` y de `develop`. `develop → staging`
  fusiona sin conflictos (`git merge-tree`, 17-oct).
- **Lo que no entra:** ~20 variables de producción siguen apuntando a Cloud Functions mientras
  staging ya usa la API nueva (asignar usuario, alta de empleado y sucursal, entidad, medios…).
  No es un olvido de Vercel: en producción no corren los contenedores `entities` ni `branches`.
  Ver §5.

---

## 1. Qué entra

76 commits de `develop` que `main` no tiene (39 sin contar merges), 84 ficheros, +5.396 / −636.
Último despliegue de producción: 14-oct, `576a94d3` (PR #102).

| Qué ve el cliente | Merges | Necesita en el back |
|---|---|---|
| Calendario semanal en Gestión de tareas, resumido en el servidor | `08583fed`, `a3460ab4`, `585023c8`, `77c683c3`, `35167ec2` | back §8 (`/tasks/calendar`, `/calendar/cell`, migración 040) |
| Horario semanal o por tareas, solo en el empleado | `3c6020bd`, `26bd3e07` | back §1 |
| Importar cuadrante por plantilla: sucursal y persona; primero en la ficha; semana solo en lunes | `d12ae371`, `a793e510`, `c2224d3e`, `d21f59d6` | back §3 (`/plantilla`, `/lotes` en `cuadrantes_handler`) |
| Conectar con Claude o ChatGPT desde Entorno de trabajo | `94d39ab6` | back §2 (servicio `assistant`) |
| Importar plantilla de empleados y sucursales | (con el conector) | back §2 (`/api/v1/employees/import`, `/welcome`) |
| Material hacia tarea, persona o sucursal | `4ccb774b` | back §4 (migración 034) y rutas `/materials/*` de `inventory` |
| Informes de inventario: nombres y ficheros desde el servidor; el informe sigue a los filtros; historial de almacén en Excel | `3ffeee9f`, `e4d8c94d`, y los de historial | **sin apuntar en el back**: `inventory` con `/warehouses/history-report` y el informe de consumo en Excel. Ver §3 |
| Disponibilidad en Excel desde el servidor | `870d5078` | **sin apuntar en el back**: `checkinbiz`, `availability` con `format=xlsx`. Ver §3 |
| Descargas que avisan si no llega fichero | `22eef410` | nada |
| Buscadores con varias palabras | (fix/buscador-varias-palabras) | nada |
| Dirección del remoto opcional bajo el interruptor; turnos; ocupación al editar | `b6a4a422`, `735d4b26`, `c8ca1823` | nada |
| Alta de empleado sin ausencias y con «Horario semanal» | `e61474a5`, `73258976` | nada |
| QA del 17-oct: #103, #93, #85 y #104 | `2f2ddb5a` | nada |
| Un solo calendario de MUI en toda la app (idioma, semana en lunes, sin selectores nativos) | `da54c2ac` | nada |

---

## 2. Variables de Vercel (producción)

### 2.1 Cómo se revisó (17-oct)

1. Se sacaron de `develop` todas las variables que pide el código: las de `process.env` y las de
   la tabla `BACKEND_PROXY_TARGETS` de `src/lib/http/serverBackendProxy.ts`, que las lee con
   `process.env[envKey]` y que un `grep` de `process.env.` no ve.
2. Se cruzaron con `vercel env ls` del proyecto. Cada entrada del proxy acepta varias claves y
   basta una: se dio por cubierta si existe al menos una en Production.
3. Con `vercel env pull --environment=production` se miró a dónde apunta cada URL de backend.
   Las marcadas *sensitive* salen vacías y no se pueden leer: se comprueban con sondas (§4).

### 2.2 Lo que hay que añadir

| Variable | Valor | Cuándo | Si falta |
|---|---|---|---|
| `NEXT_PUBLIC_ASSISTANT_CONNECTOR_BASE` | `https://api.checkbiz360.com/api/v1/assistant` | **Antes** del build del pase: es pública y se compila dentro | La sección del conector dice «no disponible». Nada más |
| `NEXT_BACKEND_URI_STAFF_IMPORT_HANDLER` | `https://api.checkbiz360.com/api/v1/employees` | Antes del build del pase | El proxy da `403 auth/forbidden` y el diálogo «Importar plantilla» falla |

Las dos en **Production** y en ningún otro entorno. Es el paso 2.15 del back, y depende de
que el back haya abierto las rutas (2.5 y 2.6 allí). Cuidado con dos cosas:

- La base del alta va **sin** `/import`: el panel añade `/import`, `/import/template`,
  `/import/<lote>`, `/import/<lote>/apply` y `/welcome`.
- **No** poner `https://api.checkbiz360.com/api/v1/employees` en ninguna otra variable: el alta,
  la edición y la baja de empleados de producción siguen en Cloud Functions (§5).

### 2.3 Lo que ya está y vale

- Las 66 entradas del proxy, menos la nueva, tienen variable en Production. Las nuevas subrutas de
  `cuadrantes_handler`, `checkinbiz_inventory_handler` y `checkinbiz_tasks_handler` no piden
  variable: van por la misma base. `CUADRANTES_HANDLER` (`…/api/v1/gpt/cuadrantes`) y
  `TASKS_HANDLER` (`…/api/v1/tasks`) apuntan a la API nueva.
- `NEXT_PUBLIC_GA_ID` no está en producción y no hace falta: el código cae a `G-1RKB5RT7NG`.
- Las `NEXT_PUBLIC_FIREBASE_DEV_*` son de desarrollo y en producción no se leen.
- **Corrige una nota del pase de septiembre:** `NEXT_BACKEND_URI_CHECKINBIZ_DOWNLOAD_REPORTS`
  sí está definida en producción desde hace unos 43 días, con `https://api.checkbiz360.com/api`.
  La regla de dejarla sin definir ya no aplica.
- Las variables creadas el 11 y 12 de octubre (panel de hoy, avisos, cobros, inventario, firma)
  ya están compiladas: el despliegue vivo es del 14-oct.

### 2.4 Sin verificar desde aquí

Las *sensitive* no se pueden leer: `CHECKINBIZ_INVENTORY_HANDLER`, `CHECKBIZ360_REPORTS*`,
`CHECKBIZ360_MERLIN*`, `PANEL_OVERVIEW`, `STATS_PANEL`, `DOWNLOAD_DOCUMENTS`, `SIGNING_CA`,
`BILLING_INVOICES`. Las nuevas del panel en inventario e informes de inventario pasan por
`CHECKINBIZ_INVENTORY_HANDLER` y `CHECKBIZ360_REPORTS_INVENTORY`. Se dan por buenas porque las
pantallas que ya están en producción con ellas funcionan, y se confirman en §4.

### 2.5 Preview no es staging

El entorno Preview de Vercel casi no tiene variables (solo `TEAMS_HANDLER` y
`COLLABORATORS_HANDLER`). Un despliegue de rama en Vercel no sirve para probar este pase: se
prueba con el panel local contra `api-staging` (`npm run start:dev`), como hasta ahora.

---

## 3. Orden y dependencias con el back

**Regla:** el panel sube **después** de que el back haya pasado `staging → main` y sus sondas den
bien. Si el panel sube antes, nada se cae, pero estas pantallas dan error:

| Pantalla | Con la API vieja se vería |
|---|---|
| Calendario semanal de tareas | En blanco con un toast de error (`404` en `/tasks/calendar`) |
| Importar cuadrante (descargar plantilla, lotes) | Error al descargar la plantilla (`404`) |
| Conector | La dirección se copia pero no conecta |
| Importar plantilla de empleados | Error en el diálogo (`404` de nginx) |
| Material por destino | Error al cargar el material de la ficha |
| Historial de almacén e informe de consumo en Excel | Aviso de «la descarga no trae fichero» |
| Disponibilidad en Excel | Aviso de «la descarga no trae fichero» (la API vieja ignora `format=xlsx` y devuelve la rejilla) |

**🔴 Falta en el guion del back.** Dos cosas que el panel usa y que solo están en `staging` de
`encodebiz-api` no aparecen en `proximo-pase-back.md`:

- `inventory`: `/warehouses/history-report` y `/warehouses/:id/history-report`, el informe de
  consumo en Excel (`format=xlsx` en el informe de inventario) y `/materials/*`. Este último
  sí está en §4 por su migración, pero no sus rutas.
- `checkinbiz`: la disponibilidad en Excel (`AvailabilityXLSX`, `format=xlsx` en
  `/calendar/availability`).

No piden variable ni nginx nuevos, pero sí que `inventory`, `reports` y `checkinbiz` se
reconstruyan con el código de `staging`. Apuntarlos en §0 del back antes del día.

### Guion, en orden

| # | Paso | Cómo | Estado |
|---|---|---|---|
| F.1 | Back hecho | §1, §3, §8 y §2 del back con sus sondas en verde; como mínimo 1.6, 2.12–2.14, 3.1 y 8.3 | PENDIENTE |
| F.2 | Variables | Añadir las dos de §2.2 en Vercel, solo Production. Comprobar con `vercel env ls production` que salen | **HECHO 17-oct**, por otra sesión, minutos antes de que fuera a añadirlas: las dos en Production y en ningún otro entorno. `NEXT_PUBLIC_ASSISTANT_CONNECTOR_BASE` leída y correcta. `NEXT_BACKEND_URI_STAFF_IMPORT_HANDLER` es *sensitive* y no se puede leer: se confirma en 4.2 (si da `403`, revisar su valor) |
| F.3 | `develop → staging` | Merge `--no-ff` y push. Hoy `develop` lleva 3 commits que `staging` no tiene (calendario MUI, cuadrante solo lunes, cuadrante primero). `staging` tiene `aa225e38`, que es la copia del hotfix #102 que `main` y `develop` ya tienen: el merge no da conflicto | PENDIENTE |
| F.4 | Comprobación en local contra staging | `npm run start:dev` con `staging` y una vuelta por las pantallas de §1 | PENDIENTE |
| F.5 | `staging → main` | PR `staging → main` y merge. Vercel despliega solo. Antes, `git rev-list --count origin/staging..origin/main` debe dar `0`: si alguien metió un hotfix en `main`, reconciliar primero como en septiembre | PENDIENTE |
| F.6 | Build | En Vercel, el despliegue de `main` en `Ready`. Su `created` tiene que ser posterior a F.2; si no, *Redeploy* sin caché | PENDIENTE |
| F.7 | Sondas y prueba con sesión | §4 | PENDIENTE |

---

## 4. Comprobación en producción

En la empresa de pruebas, nunca en la de un cliente.

| # | Qué | Bien si | Estado |
|---|---|---|---|
| 4.1 | Entorno de trabajo → «Conectar con Claude o ChatGPT» | Sale la dirección `https://api.checkbiz360.com/api/v1/assistant/mcp/e/<entityId>`, no el aviso de «no disponible». Si sale el aviso, F.2 no llegó al build | PENDIENTE |
| 4.2 | Empleados → «Importar plantilla» → descargar | Baja el Excel. Un `403` es la variable; un `404`, nginx del back | PENDIENTE |
| 4.3 | Gestión de tareas → «Calendario semanal» | Carga la semana; prueba 8.6 del back | PENDIENTE |
| 4.4 | Sucursal → «Importar cuadrante» (primer bloque) → descargar plantilla | Baja el Excel; el calendario solo deja lunes; prueba 3.5 del back | PENDIENTE |
| 4.5 | Inventario → historial de un almacén y de todos; informe de consumo en Excel | Bajan los ficheros | PENDIENTE |
| 4.6 | Horarios → Disponibilidad → Excel | Baja el fichero | PENDIENTE |
| 4.7 | Material de una sucursal o persona | Columna «En el centro» / «En su poder» con datos | PENDIENTE |
| 4.8 | Calendarios | En español y en inglés, la semana empieza en lunes; fechas con hora en crear tarea | PENDIENTE |
| 4.9 | QA del 17-oct | Tabla de sucursales con búsqueda: empleados y paginación bien (#104); quitar sucursal a un empleado dice «Quitar» (#93); sin «Hoy» en reportes (#85); onboarding sin la frase (#103) | PENDIENTE |

## 5. Lo que sigue en Cloud Functions, y por qué no entra

En producción, estas variables apuntan a Cloud Functions (`apiv100-firebaseentryhttp-…`). En
`.env.development` apuntan a la API nueva de staging. **No hay que cambiarlas en este pase**: en
producción no hay nada detrás de la ruta nueva.

| Variable de producción | En staging va a | Servicio | En prod |
|---|---|---|---|
| `ASSING_USER` (invitar colaborador) | `/api/v1/entities/collaborators` | `entities` | no corre |
| `CREATE_ENTITY`, `UPDATE_ENTITY`, `UPDATE_BRANDNG_ENTITY` | `/api/v1/entities…` | `entities` | no corre |
| `CREATE_USER`, `RECOVERY_PASS` | `/api/v1/users…` | `entities` | no corre |
| `UPLOAD_MEDIA`, `DELETE_MEDIA`, `NEXT_PUBLIC_…UPLOAD_MEDIA` | `/api/v1/media` | `entities` | no corre |
| `CREATE_SUCURSAL`, `UPDATE_SUCURSAL`, `DELETE_SUCURSAL` | `/api/v1/branches…` | `branches` | **MIGRADO el 2026-10-20** (ver nota abajo) |
| `CHECKINBIZ_CREATE/UPDATE/DELETE/VALIDATE_EMPLOYEE`, `RESPONSABILITY_HANDLER` | `/api/v1/employees…` | `employees` | **MIGRADO el 2026-10-20 salvo `VALIDATE_EMPLOYEE`** (ver nota abajo). Antes: corre, pero nginx solo abre `/teams` (y §2.6 abrirá `/import` y `/welcome`) |
| `CHECKINBIZ_ENABLE2AF_EMPLOYEE`, `CHECKINBIZ_VERIFY2AF_EMPLOYEE` | `/api/v1/checkinbiz/auth/2fa/…` | `checkinbiz` | por comprobar |
| `CHECKINBIZ_STATS` | `/api/analytics/heuristic` | `analytics` | por comprobar |
| `CREATE_WEBHOOK`, `DELETE_WEBHOOK` | — (no están en dev) | — | — |
| `DELETE_ENTITY` | Cloud Function también en dev | — | — |

**Corte de empleados y sucursales, 2026-10-20 (Claude, con el «hazlo» de Jose).**
1. Validación: la suite `qa/` pasó contra staging los 45 casos de `35-responsabilidades`,
   `36-sucursales` y `37-empleados`; `nginx -t` correcto en local.
2. API: `nginx/nginx.conf` de prod abre `/api/v1/employees/` y `/api/v1/branches/` enteros, con
   `/delegated/*` cerrado (404). Merge `1f94e92` a `main`, despliegue «Production CI/CD» bien.
   Sondas sin sesión: editar empleado, responsabilidades y sucursales → 401; `/delegated/x` →
   404; resto de la API igual. El mismo commit, por cherry-pick, en `staging` y `develop`.
3. Vercel (producción): `CHECKINBIZ_CREATE/UPDATE/DELETE_EMPLOYEE`, `RESPONSABILITY_HANDLER` y
   `CHECKINBIZ_CREATE/UPDATE/DELETE_SUCURSAL` a `https://api.checkbiz360.com/api/v1/…`, las mismas
   rutas que `.env.development`. Redespliegue del deployment de producción tal cual (mismo código).
4. HECHO 2026-10-20: Jose lo probó en el panel de prod (editar empleado, responsabilidades y sucursales) y pasó todo.
5. Vuelta atrás: devolver esas siete variables a las Cloud Functions de `.env.production` y
   redesplegar; revertir `1f94e92` en `main` si hace falta cerrar las rutas.

`VALIDATE_EMPLOYEE` no se tocó: no es asignación y sigue en Cloud Functions.

**Por qué asignar usuario tira a Firebase.** La invitación completa (crear la cuenta si no
existe y mandar el correo) está portada en `services/entities`, ruta
`/api/v1/entities/collaborators`. El núcleo (`checkinbiz`, `POST /collaborators`) solo da asiento
a quien ya tiene cuenta, y por eso el panel no puede usarlo para invitar. `entities` no está en
el `docker-compose.yml` ni en el `nginx/nginx.conf` de producción: es el corte de la fase 2 de la
salida del monolito, que el back deja fuera de este pase a propósito. Quitar un colaborador sí va
ya por la API nueva (`COLLABORATORS_HANDLER`).

**Para migrarlo**, en un pase propio:

1. Back: arrancar `entities` en producción y abrir en nginx al menos
   `location /api/v1/entities/collaborators`, sin abrir el resto del prefijo. Sonda sin token →
   `401`, no `404`.
2. Vercel: `NEXT_BACKEND_URI_ASSING_USER=https://api.checkbiz360.com/api/v1/entities/collaborators`
   y redeploy (no hace falta código: el panel ya lo usa así en staging).
3. Prueba: invitar a un correo sin cuenta y a uno con cuenta en la empresa de pruebas; los dos
   reciben el correo y aparecen en Colaboradores.
4. Vuelta atrás: devolver la variable a la Cloud Function y redeploy.

El resto de la tabla va igual, servicio a servicio, cuando el back abra cada uno.

---

## 6. Si algo falla

- **Una pantalla nueva da error:** casi siempre es el back sin desplegar (§3). Mirar primero la
  sonda del back, no el panel.
- **`403 auth/forbidden` en el proxy:** antes que la sesión, la variable del handler. La
  comprobación de la variable va antes que la del token.
- **Volver atrás el panel entero:** en Vercel, *Promote to Production* del despliegue anterior
  (`encodebiz-front-saas-8grdmyvmu`, 14-oct). Es inmediato y no toca variables. Después, revertir
  el merge en `main` para que el siguiente despliegue no lo vuelva a subir.
- **Volver atrás una variable:** borrarla en Vercel y *Redeploy*: sin redeploy el build vivo la
  sigue llevando.

---

## Registro del día del pase

Vacío hasta el día del pase.

| Paso | Hora (UTC) | Quién | Resultado y lo que se vio |
|---|---|---|---|

## Alertas por correo en Herramientas — EJECUTADO el 2026-10-29 (#125, solo el commit del modal; Vercel Ready en saas.encodebiz.com)

Herramientas → «Alertas por correo»: modal con el interruptor, la hora del resumen y una casilla
por aviso (DOCS `ingenieria/alertas-por-correo` §6). Necesita en el back la API de
`feat/alertas-pendientes` (pase back §28) desplegada antes.

- Vercel, producción: `NEXT_BACKEND_URI_CHECKINBIZ_ALERT_EMAILS=https://api.checkbiz360.com/api/analytics/panel/alert-emails`.
  Sin ella el proxy da 403 y el modal enseña «No se han podido cargar las alertas».
- `.env.development` (staging en el portátil) ya la lleva, apuntando a `api-staging`.

## Hotfixes del panel en producción (sin variables ni back)

Todos van de una rama `release/` sacada de `main` con un PR a `main`. Vercel desplegó cada uno
a saas.encodebiz.com y ninguno necesita variables ni despliegue del back.

- **#124, 2026-10-29 (`cc41640c`): ya no te saca a inicio con la tarea a medias.** Firebase
  renueva el token cada hora y `entityContext` volvía a resolver la entidad, lo que mandaba a
  inicio en mitad de un alta. Ahora solo resuelve cuando cambia el usuario. La cookie de la 2FA
  (`twoFASessionCookie.ts`) vive 12 h más que la sesión de 1 h, así que el proxy da «sesión
  caducada» (el modal para volver a autenticarse) y no «sin sesión» (la redirección a `/auth/2fa`).
- **#127, 2026-11-03 (`693b9aa6`): «Disponibilidad de la semana» en inicio.** Antes crecía sin
  tope cuando había muchas sucursales. Ahora enseña las 5 peores con «Ver todos (n)», que abre la
  tabla completa en un diálogo. Textos en es/en/de/fr/pt.
- **#128, 2026-11-04 (`54145be4`): política de privacidad.** Antes decía que la ubicación se
  guardaba solo lo necesario para validar. Ahora dice que la posición del fichaje se conserva con
  el registro (mínimo 4 años) y añade las tareas con ubicación propia. Solo cambia
  `/legal/privacy-policy`; la landing lleva el mismo cambio (guía y FAQ en es/en/pt).
- **#129, 2026-11-04 (`521fd523`): Merlin avisa de informar al equipo.** Es lo primero que dice
  al dueño de una cuenta nueva, antes de la bienvenida y del pago. Le explica que tiene que
  informar por escrito a cada persona antes de su primer fichaje y guardar una firma de
  «enterado». También le dice que nadie está obligado a fichar con su móvil, y enlaza a la guía de
  conservación y protección de datos. Solo se cierra con «Entendido». Se guarda en el
  `localStorage` del onboarding (`dataNoticeAt`), así que sale una vez por navegador. También
  está en `develop` (`7e6ce526`).

## Contrato y tarea con ida y vuelta, y «Sin contrato» de verdad — PENDIENTE; en `develop` el 2026-11-11 (back §67)

Va con la cartera de clientes (back §50.7) y **después** de `customers` del back §67.1.

- `56b3146e`: «Tareas (n)» en la ficha del contrato, de 5 en 5 y de la más reciente, con enlace a
  cada tarea. En la tarea, el contrato enlaza a la ficha del cliente con ese contrato abierto.
  - El proxy (`serverBackendProxy.ts`, `checkinbiz_customers_handler`) deja pasar
    `/contracts/{id}/tasks`.
  - Sin variable nueva en Vercel: usa `NEXT_BACKEND_URI_CHECKINBIZ_CUSTOMERS_HANDLER` (§50.6 del
    back).
- `8f7ca749`: el desplegable de contrato de la tarea sale con un solo contrato, y «Sin contrato»
  se guarda.
- `c4add60b` con `9c6df608`, `256d96b3`, `cd4d18a1` y `8c277e76`: la ficha del contrato con el
  diseño nuevo, el margen legible y los avisos explicados. No dependen del back.

**Si el panel sube antes que `customers`:** el apartado «Tareas» del contrato dice «No se han
podido cargar las tareas». Lo demás funciona.

**Prueba:** la de back §67.3, desde el panel.

## Cliente disponible en todas las sucursales — EJECUTADO el 2026-11-17 (#160, merge `ebd64e3`; Vercel Production `success` 12:31 UTC); en `develop` el mismo día (back §76)

- Rama `hotfix/cliente-todas-las-sucursales` (`5a92853c`), desde `main`; en `develop` como `254c4e47`.
- Check «Disponible en todas las {sucursales}» en el alta y en «Editar sucursales», con su aviso; «Todas las
  {sucursales}» en lista y ficha; al subir un documento a un cliente general se elige Plantilla o
  Administración. Textos en los 5 idiomas.
- Sin variable nueva en Vercel.

**Orden:** después de back §76.2. **Si el panel sube antes:** ver back §76.4.

**Prueba:** en local contra staging, con navegador y sesión de propietario en la empresa de QA: las cinco
pantallas bien. Falta repetirla en producción con una empresa de prueba.

## Editar cliente: sus sucursales en el formulario — EJECUTADO el 2026-11-17 (#161, merge `41627878`; Vercel Production `success` 12:54 UTC; orden de Jose: «bájalo a prod»); en `develop` el mismo día

- Sigue a #160. Jose lo vio en producción: «al editar no me deja editar sucursales ni lo nuevo». «Editar cliente»
  solo las enseñaba en el alta; desde la lista no se podían cambiar.
- Rama `hotfix/cliente-editar-sucursales` (`697d0f62`), desde `main`; en `develop` como `acc9a62c`. Solo panel.
- Probado en local contra staging, guardando de verdad (12 comprobaciones). En producción no se probó con sesión.

## Calendario de tareas: el cliente en el resumen lateral — EJECUTADO el 2026-11-17 (#162, merge `4d013019`; Vercel Production `success`; orden de Jose: «bájalos si es seguro»); en `develop` el mismo día (back §77)

- Rama `hotfix/calendario-tarea-cliente` (`7adb6561`), desde `main`; en `develop` como `fb34bfcd`.
- Fila «Cliente» con el nombre, que abre su ficha. Sin variable nueva en Vercel.
- **Orden:** después de back §77.2, y así se hizo. La comprobación «Vercel» de la PR sale en rojo como en #160 y #161 (es la vista previa); la de producción salió bien.
- Probado en local contra staging con navegador: con cliente, sin cliente y el enlace.

## Inicio: solicitudes e incidencias sin atender en las alertas — EJECUTADO el 2026-11-17 (#163, merge `737efa83`; Vercel Production `success`; orden de Jose: «sí»); en `develop` el mismo día (back §78)

- Rama `feat/alertas-pendientes-en-panel` (`7c8c13a3`), desde `develop`; en `develop` como `b47e269f`.
- Dos alertas nuevas en «Requiere atención», `requests_pending` e `issues_open`, que llevan a su pestaña de Incidencias. Textos en los cinco idiomas. Sin variable nueva en Vercel.
- **Orden:** después de back §78.2. Si el back sube antes, Inicio enseña la clave en vez del texto hasta que suba esto.
- Compila; sin probar en navegador.

## Eje de tareas: Inicio, Análisis y fichas de sucursal y empleado — EJECUTADO el 2026-11-18 (#164, merge `5de91b13`; Vercel Production `success`; orden de Jose: «up to prod»); en `develop` el mismo día (`abb981e1`); back §82

Tarjeta «Tareas del mes» en Inicio, tarjeta de cumplimiento de tareas en Análisis (bajo la de ubicación) con
columna Tareas en el cruce, y la misma tarjeta en la ficha de sucursal y de empleado (mes en curso: las fichas
no tienen selector de mes). Todo por `checkinbiz_panel_overview` con `sections=tasks`: sin variables nuevas en
Vercel. Sin mirar en pantalla antes de subir; de y pt sin revisión nativa.

## Eje de tareas: cajón «sin plazo válido» y 15 min de margen en las ayudas — EJECUTADO el 2026-11-18 (#165, merge `3f9d3dd9`; Vercel Production `success`; orden de Jose: «sí, arregla y sube en hotfix»); en `develop` el mismo día (`08406990`); back §83

## La tarea con incidencia se marca en listado, detalle y calendario — EJECUTADO el 2026-11-27 (#170, merge `7a425269`; Vercel Production `success` 10:32 UTC; orden de Jose: «abre», y lo fusionó él); en `develop` el mismo día (`f7073924`, `2a1ac567`)

Hotfix desde `main`. La tarea que tiene o ha tenido incidencia lleva el triángulo de aviso con
tres casos (abierta, resuelta, cancelada por la incidencia): pastilla encima del título en el
listado, pastilla con las demás en el detalle y marca en la esquina de la ficha del calendario,
que con la incidencia abierta va roja entera. El calendario lee `incidentStatus` del resumen, en
prod desde el mismo día (API #309, `bdb1ff3`). Sin variables ni cambios de build. El check de
Vercel del PR (Preview) falló, como en los hotfixes anteriores; el de producción terminó bien.
Sin ver en producción desde la sesión que lo escribió.

---

## Pase de RRHH: contrato de trabajo, convenios, puestos y complementos, moneda — EJECUTADO el 2026-11-29 (#172, merge `258672c9`; Vercel Production `Ready`; orden de Jose: «dale», y lo fusionó él)

**Registro del 29-nov.** El back subió primero (API `main 54f7964`, reglas de Firestore y
migraciones 071/072; back §98) y avisó con «API arriba». Después, con la orden de Jose:

1. Las cuatro variables de la §2, añadidas en Vercel Production (base `https://api.checkbiz360.com`).
2. PR #172, de `release/pase-2026-11-29` (`16990f03` = `develop afecf078` + `main 7a425269`) a `main`.
3. Jose lo fusionó; despliegue de producción `Ready` en 53 s, sirviendo `saas.encodebiz.com`.
4. `main` de vuelta en `develop` (`36ac751d`), sin cambios de contenido.

**Sin comprobar al cierre:** ninguna pantalla nueva vista con sesión en producción. Las sondas
sin sesión dan 401 `auth/2fa_required` en los cuatro handlers, igual que en uno inexistente, así
que no prueban que las variables se lean. Queda la §5 por recorrer.

**Fuera de este pase:** las etiquetas sin «€» (`develop e140a2fb`), para el siguiente.

Lo que sigue es el documento tal como se preparó antes del pase.

Lo que `develop` tiene y `main` no, revisado el 26-nov contra `origin/main` (`d410eebd`, hotfix
#168 del 20-nov) y contra las variables de producción de Vercel. Nada de esto estaba en
producción al prepararlo.

### 0. Resumen

- **Faltan cuatro variables en Vercel (producción).** Comprobado con `vercel env ls production`
  el 26-nov: no existe ninguna de las cuatro. Sin ellas el proxy responde `auth/forbidden`
  (no es la sesión: es que falta la variable) y las pantallas nuevas no cargan. Ver §2.
- **El back va primero, y el panel el mismo día.** Todo lo nuevo llama a rutas que hoy solo
  existen en `staging` de la API (back §86 a §92; guion conjunto en back §93). Con el panel
  nuevo y la API vieja **se pierden datos**: los puestos adicionales se guardan sin error y la
  API vieja no los conoce. Ver §3.
- **`develop` no fusiona limpio en `main`: cinco conflictos.** Los hotfixes del 17 al 20-nov
  entraron en `main` por su cuenta y `develop` los tiene con otros commits. Se resuelve en una
  rama `release/`, como el 11-nov. Ver §4.
- **Sin cambios de build.** Ni `package.json`, ni `package-lock.json`, ni `next.config.ts`.
- **La rama `staging` del panel no existe en el remoto.** Solo queda una copia local. El paso
  intermedio de la cadena es, de hecho, la rama `release/` (ver §4).
- **Nada de esto se ha visto en el navegador desde la sesión que lo preparó.** Los cambios del
  26-nov (estilos, moneda, «Importar tareas») pasan tipos y lint; la prueba en pantalla es de
  Jose, en local contra staging.

### 1. Qué entra

72 commits de `develop` que `main` no tiene (42 sin contar merges). Diferencia real de
contenido: 107 ficheros, +7.433 / −479.

| Qué ve el cliente | Merges en `develop` | Necesita en el back |
|---|---|---|
| **Contrato de trabajo**: se lee al subirlo; «Lo que dice el contrato» y «Aplicar a la ficha» en la ficha del documento; avisos en Inicio | `ff08fabe`, `16fe13ec`, `0ccaeba1` | back §86: merlin, `/api/v1/gpt/contratos-laborales` (`merlin`, `documents`, `entities`) |
| **Contrato desde el empleado** (TDR-002): una línea en la ficha, y «Aplicar» crea el puesto si no existe | `8b7fe8b2` | back §91: la misma ruta, `GET /empleado/{id}` |
| **«Esperando al convenio»** (TDR-003) en la ficha del documento y en la línea del empleado | `6981791a` | back §91 |
| **Convenios colectivos** (TDR-001): pantalla en Gestión documental, «Referenciar convenio», detalle con tablas, bloque «Convenio» en la lectura y selector al subir | `de6a4e3f`, `29f0f079`, `40ef074e`, `bcf8c71e` | back §87: `entities`, `/api/v1/agreements`; ruta nueva de nginx (87.1) |
| **Puestos y complementos** (TDR-010): varios puestos por persona y sucursal en una lista, complementos en tarea y turno, catálogo en Configuración de la empresa y en modal | `7ead315f`, `def98034`, `04ee7254`, `ef258b1e`, `b8169512`, `96257ba4`, `6aa86323`, `61ddced2` | back §89: `employees`, `/api/v1/employees/supplements`; migraciones 071 y 072; ocho servicios |
| **La moneda es de la empresa** (ADR-0003): los importes del panel llevan la moneda configurada; sin moneda, el número a secas. Incluye complementos, precio del puesto y contrato de trabajo | `6962f7d4`, `c975df7e` | back §90: `currency` de la empresa y el script de relleno (90.2) |
| **Bandeja de avisos** en todo el panel (burbuja) | `ff08fabe`, `da60f3a6` | back §86: `entities` sirve `PATCH /api/v1/inbox/{id}` (nginx 86.2); la burbuja lee `entities/{e}/inbox` de Firestore, con reglas nuevas (86.1) |
| Cartera: clientes por fecha de alta; cambiar el PDF al editar un contrato; la ficha del cliente se relee entre bloques | `028d1911`, `1a37c9d7`, `d019fdc0`, `502f67f9` | back §92: `customers`. El refresco entre bloques es solo del panel |
| El aviso del horario por tareas dice quién y por qué (el error de la API conserva `details`) | `75a540d9` | nada: el código de error ya está en `main` de la API |
| **«Importar tareas»** en la cabecera de Gestión de tareas: el importador general, por sucursal | `2cc4a1cb` | nada nuevo: back §3 (cuadrantes por plantilla), en prod desde el 17-oct |
| Equipos: la columna Acciones centrada | `b65a91eb` | nada |
| Modales y formularios nuevos con el armazón y los espacios del panel; «Catálogo de complementos» como acción secundaria | `5d0e4a8d`, `6aa86323`, `61ddced2` | nada |
| Incidencias: contador de las que están sin atender en su pestaña; el aviso dice «Tienes requerimientos sin atender» | `cb845931` | nada |
| Panel: el rechazo de fichaje por franja es un mapa de calor en rejilla, con totales | `cb845931` | nada |

**Ya en producción, no entra otra vez:** el nicho de la empresa (hotfix #167 y #168, 20-nov), el
eje de tareas (#164, #165) y los cuatro hotfixes del 17-nov (#160 a #163). `develop` los tiene
con otros commits: de ahí los conflictos de la §4.

### 2. Variables de Vercel (producción)

Las cuatro faltan hoy. El valor es la base de la API de producción más la ruta. Las cuatro
rutas están **confirmadas por el back** el 26-nov.

| Variable | Handler del proxy | Base esperada | Si falta |
|---|---|---|---|
| `NEXT_BACKEND_URI_CHECKINBIZ_SUPPLEMENTS_HANDLER` | `checkinbiz_supplements_handler` | `/api/v1/employees/supplements` | el catálogo de complementos no carga; tareas y turnos no ofrecen complementos |
| `NEXT_BACKEND_URI_CONTRATOS_LABORALES` | `contratos_laborales_handler` | `/api/v1/gpt/contratos-laborales` | «Lo que dice el contrato» da error; la línea del contrato del empleado no sale |
| `NEXT_BACKEND_URI_AGREEMENTS` | `agreements_handler` | `/api/v1/agreements` | la pantalla de convenios da error; sin bloque «Convenio» ni selector al subir |
| `NEXT_BACKEND_URI_INBOX` | `inbox_handler` | `/api/v1/inbox` | los avisos se ven, pero no se pueden descartar ni dar por resueltos |

- El nicho no necesita variable: cae en `NEXT_BACKEND_URI_ENTITY_DELETION_REQUEST`, que ya está
  en producción (comprobado el 26-nov).
- Cambiar variables pide **redeploy**: no las recoge un despliegue ya hecho.
- Se añaden solo en Production. Preview no es staging (§2.5 de arriba).

### 3. Orden y dependencias con el back

Contestado por la sesión de la API el 26-nov; el detalle está en `proximo-pase-back.md`, §86 a
§94. Lo que el panel necesita saber:

- **Todo está solo en `staging` de la API.** En prod, `supplements`, `agreements`, `inbox` y
  `contratos-laborales` darían hoy 404: el código no ha subido.
- **La nota del 20-oct de este documento (§5) está vieja en dos puntos:** nginx de prod publica
  `/api/v1/employees/` entero, no solo `/teams`, y `entities` sí corre.
- **nginx de prod: faltan dos rutas**, `/api/v1/inbox` y `/api/v1/agreements`. Van en el merge
  del back.
- **Migraciones 071 y 072**, a mano (back §89). Como cambia `shared`, el día del pase se
  construyen todas las imágenes (back §93). La 071 reescribe `checklogs_raw` con bloqueo:
  medida en prod el 26-nov, 5.251 filas y 11 MB (13 MB con índices), así que el bloqueo
  estimado es de un segundo o menos y no pide ventana propia (back 89.1).
- **Corte previsto:** menos de un minuto, al cambiar los contenedores. Es estimación del back
  a partir del pase del 11-nov, no una medida.
- **Reglas de Firestore, antes que el código** (back 86.1): `readings` cerrada y
  `entities/{e}/inbox` de solo lectura para propietario y administradores. Comprobado en el
  panel el 26-nov:
  - La burbuja solo se monta para `owner` y `admin` (`AdminLayout.tsx`), y el apartado del
    contrato, que es el otro sitio que escucha la bandeja, solo lo ve quien puede eliminar
    documentos. Un miembro normal no abre esa escucha.
  - El panel **no lee de Firestore** `readings`, `agreements`, `agreement_gaps` ni `ai_usage`:
    los convenios y la lectura van siempre por el proxy. Cerrarlas (back 87.5) no rompe nada.
- **Sin comprobar por el back:** si el alta de empresa (`createEntity`, Cloud Functions) escribe
  `currency` (back 90.3). Sin moneda, el panel enseña el número a secas.

**Guion, en orden (back §93):**

1. Back: reglas de Firestore, migraciones 071 y 072, merge `staging → main`, `.env`, construir,
   levantar, nginx, sondas (cada base nueva sin token da **401**, no 404 ni 502) y el script de
   moneda.
2. El back avisa: «API arriba».
3. Vercel: añadir las cuatro variables de la §2 en Production.
4. Panel: rama `release/`, conflictos, PR a `main` (§4). El despliegue ya lleva las variables.
5. Comprobación en producción (§5).

**El orden no se puede invertir.** Si el panel sube antes:

- los puestos adicionales de una persona **se guardan sin error y se pierden** (la API vieja no
  conoce `jobs`);
- complementos, convenios y «Lo que dice el contrato» dan 404;
- la burbuja de avisos sale vacía.

Al revés es seguro: el panel viejo aguanta la API nueva. La única ventana es que, con API nueva
y panel viejo, quien suba un contrato recibe un correo y un aviso que su panel aún no enseña;
por eso el panel sube **el mismo día** (back 86.6).

**No entra o espera a Jose (back §94):** la cobertura de convenios («por sembrar», apagada), el
mínimo legal y la siembra de convenios, releer los contratos ya subidos en prod, la campaña
in-app de complementos (se enciende con el panel ya en prod, destino `/entity?tab=supplements`)
y el apartado de RRHH, sin decidir. **Sin hacer:** el QA del §10 de TDR-010 y la prueba en
navegador de TDR-002 y TDR-003.

### 4. Ramas: cinco conflictos al fusionar `develop` en `main`

`git merge-tree origin/main origin/develop`, 26-nov:

| Fichero | Por qué |
|---|---|
| `customers/[id]/detail/page.tsx` | hotfix #160/#161 en `main`; refresco entre bloques en `develop` |
| `customers/components/CustomerDocumentsSection.tsx` | lo mismo |
| `customers/page.controller.tsx` | hotfix del cliente en `main`; orden por fecha de alta en `develop` |
| `documents/components/DocumentUploadModal.tsx` | cliente en todas las sucursales en `main`; convenio y contrato de trabajo en `develop` |
| `entity/tabs/tabEntity/NicheSettings.tsx` | añadido en los dos lados (hotfix #167 y `develop`) |

`develop` ya contiene los hotfixes y lo de después: **se resuelven a favor de `develop`**, como
el 11-nov (`release/pase-2026-11-11`). Guion:

1. `release/pase-AAAA-MM-DD` desde `develop`.
2. `git merge origin/main`, conflictos a favor de `develop`.
3. `npm run lint` y `npx tsc --noEmit` en la rama.
4. PR de la rama a `main`. Vercel despliega al fusionar.
5. Después, `main → develop` para que no vuelva a pasar.

### 5. Comprobación en producción

Con una empresa de prueba, propietario:

- **Configuración de la empresa → Complementos:** crear uno fijo y uno por hora. Con moneda
  configurada sale con símbolo; sin ella, el número a secas.
- **Empleado → sucursal:** dos puestos, el primero predeterminado; guardar y volver a abrir.
- **Tarea:** «Asignar trabajadores» ofrece «Como» y complementos; «Catálogo de complementos»
  abajo a la izquierda. En la ficha, «Puesto y complementos» de una persona asignada.
- **Gestión documental → Convenios:** la lista carga; «Referenciar convenio» con un enlace del
  BOE; el detalle enseña las tablas.
- **Subir un contrato de trabajo** a un empleado: aviso de lectura, ficha con «Lo que dice el
  contrato», bloque «Convenio» y «Aplicar a la ficha». En la ficha del empleado, la línea.
- **Burbuja de avisos:** aparece al terminar la lectura y se puede descartar.
- **Gestión de tareas → Importar tareas:** elige sucursal y abre el importador.
- **Incidencias:** contador en la pestaña. **Inicio:** mapa de calor del rechazo de fichaje.

### 6. Si algo falla

- **`auth/forbidden` en una pantalla nueva:** falta la variable del handler o no se ha hecho
  redeploy. No es la sesión.
- **404 o 502 en una ruta nueva:** el servicio o su ruta de nginx no está en prod. Es del back.
- **Riesgo sobre lo que ya funciona:** el alta de tarea, «Asignar» y el editor de turnos piden
  ahora el catálogo de complementos y los puestos de cada persona. Si esas llamadas fallan no
  enseñan nada de complementos y el resto sigue; conviene comprobarlo en el paso 4 del guion.
- **Vuelta atrás:** en Vercel, promover el despliegue anterior de `main`. Las variables nuevas
  no molestan al código viejo.

### Validado en staging

- **«Importar tareas» — 26-nov, por Jose en el panel local contra staging.** Cuidama Servicios,
  sucursal Distrito Carabanchel, una pestaña (una persona en «Por tareas»), semana del 30-nov
  al 6-dic, 14 filas. La propuesta dio solo avisos (domingo libre, viaje frente a la tolerancia
  de entrada, clientes fuera de la cartera) y, tras confirmar, las 14 tareas existen en staging
  con su fecha, hora, dirección y estado «asignada» (comprobado por el conector). Sin probar: el
  salto del selector con una sola sucursal y la sucursal preseleccionada desde el filtro.

### 7. Abierto, para Jose

- **Textos en francés:** faltan los cuatro del mapa de calor y el del contador de incidencias.
- **Contrato de trabajo sin moneda configurada:** antes enseñaba «€» siempre; ahora el número a
  secas. Si se quiere «€» por defecto ahí, se cambia antes del pase.
- **«Importar tareas»:** el importador de dentro se sigue titulando «Importar cuadrante de
  {sucursal}», y el botón lo ve cualquiera que entre en Gestión de tareas.
- **Enlace al catálogo de complementos:** abajo a la izquierda en «Asignar» y en «Puesto y
  complementos»; en el alta de tarea y en el editor de turnos sigue dentro del cuerpo.
