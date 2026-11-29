# TDR-003 — El contrato espera al convenio

**Estado:** aprobado por Jose el 25-nov-2026 («perfecto, a por ello»). **Hecho el 25-nov**: API en
staging (merlin), panel en `develop` del front, manual 138 es/en/pt. Sin probar en el navegador;
nada en producción.
**Componentes:** merlin (`services/merlin/src/soporte/contratos-laborales`: `domain/espera.ts`,
`infrastructure/lecturas.ts`, `infrastructure/tablasConvenio.ts`, router), panel (estado `waiting`
en la ficha del documento y en la línea del empleado).
**Depende de:** TDR-001 (catálogo de convenios) y la lectura del contrato (README de esta carpeta).

## 1. Problema

El 25-nov, con el convenio del Metal de Madrid y un contrato ficticio de Fonteluz: la lectura del
convenio tarda uno o dos minutos (lee el documento entero); la del contrato, quince segundos. Si se
suben seguidos, el contrato termina antes, casa con el convenio (que ya está en el catálogo aunque
esté «leyendo») pero no encuentra tabla: sale «el convenio no tiene tablas leídas: escribe el
precio a mano», sin fila ni precio. Para completarlo hay que pulsar «Volver a leer» (otra llamada
al modelo) o elegir la fila a mano cuando la tabla esté.

Jose: «lo que quiero es que arranque el proceso cuando termine el convenio: termino el convenio,
voy a por los contratos que están en pendiente, los analizo y aviso al terminar».

## 2. Decisión

El contrato **no se lee hasta que la tabla está**. Una sola llamada al modelo, con todo delante.

### 2.1 Al subir el contrato

El disparo automático de la subida (`lanzar(…, automatica = true)`) mira antes los convenios de la
empresa (`candidatosPara`, más el elegido al subir si lo hubo). Si alguno está **en marcha de
verdad** —`reading.status === "processing"` con `startedAt` de hace menos de 10 minutos—, la
lectura del contrato se reserva como `waiting`:

```
entities/{e}/documents/{d}/readings/employment_contract
  {status: "waiting", startedAt, waitingFor: [agreementId…]}
agreements/{agreementId}/waiting/{entityId}_{documentId}
  {entityId, documentId, employeeId, since}
```

El apunte en el convenio es lo que evita buscar: al terminar no hay que recorrer documentos ni
pedir un índice de grupo de colecciones. Reglas puras y probadas en `domain/espera.ts`.

Por qué por empresa y no por convenio citado: qué convenio cita el contrato lo dice el modelo, y
el modelo es justo lo que no queremos llamar todavía. Un contrato que cita un convenio ya leído
espera también si otro de la empresa está en marcha; son un par de minutos.

### 2.2 Al terminar el convenio

`ejecutarLectura` del convenio, **bien o mal**, suelta los contratos apuntados (`soltarEnEspera`):
borra el apunte y vuelve a lanzar cada uno por la puerta automática, uno a uno, un fallo no para a
los demás. La puerta decide de nuevo: si otro convenio sigue en marcha, vuelve a esperar; si
alguien ya lo leyó a mano, nada (`already_done`).

Si el convenio **falló**, los contratos se leen igual: oficio, jornada, fechas y modalidad valen
aunque no haya tabla. Lo que se ahorra es solo el cruce. El aviso lo dice con sus palabras: «El
convenio «X» no se pudo leer y no tiene tablas: elige la fila cuando las tenga o escribe el precio
a mano». Si el convenio se está leyendo (un contrato leído a mano sin esperar): «se está leyendo
todavía: cuando termine, vuelve a leer el contrato o elige la fila».

Cada contrato leído manda el correo de siempre («lo que dice el contrato») y deja el aviso en la
bandeja, que es lo que el panel escucha para refrescar.

### 2.3 Red de seguridad

Una espera de más de **10 minutos** caduca (el mismo plazo que da por muerta una lectura en curso).
La primera consulta del estado del contrato (`GET /:documentId` o la línea del empleado) que la
encuentra caducada, o cuyos convenios ya no están en marcha (un reinicio se llevó el final de la
lectura), la lanza en ese momento y responde ya «leyendo» (`revisarEspera`). Sin cron.

«**Volver a leer**» no espera nunca: es la puerta manual.

### 2.4 Panel

Estado nuevo `waiting` en `GET /:documentId` y en `reading` de la línea del empleado. La ficha del
documento enseña «Hay un convenio de tu empresa leyéndose. El contrato espera a que termine y se
lee después…» con el mismo indicador que «leyendo», y sigue escuchando la bandeja y preguntando
cada minuto como en `processing`. La línea del empleado: «El contrato de trabajo «X» espera a que
termine la lectura de un convenio de la empresa». Nada nuevo que pulsar.

## 3. Lo que NO se hace

- No se lee el contrato a medias para recruzarlo después: una sola llamada.
- No se mete Postgres en merlin para la lista de espera (conexión, variables en dos composes,
  migración a mano en producción, para una tabla que vive minutos). Si algún día hace falta, el
  pool de `shared` está ahí.
- No se afina qué convenio cita el contrato antes de leerlo. Si molesta, se mira el texto del PDF
  contra los nombres de los convenios en marcha.
- No se avisa por correo del fallo de un convenio: el panel ya lo enseña en Convenios y en el
  bloque Convenio del contrato.

## 4. Manual

138 «Lo que dice el contrato de trabajo», paso 3 de «Subir el contrato»: si en ese momento se está
leyendo un convenio de la empresa, el contrato espera y se lee después con las tablas; la ficha lo
dice. En es, en y pt.

## 5. Pruebas

- `domain/espera.ts`: qué convenios cuentan como en marcha (vivo, muerto, sin fecha, leído, sin
  lectura); la decisión de reserva en todas sus ramas; la caducidad; la clave del apunte.
- `estadoEmpleado`: `waiting` llega a la línea.
- `leerTexto`: el aviso de «sin tablas» según el estado del convenio, y sin repetirse.
- En el navegador (Jose): convenio y contrato seguidos en una empresa de prueba; el contrato queda
  en espera, al terminar el convenio se lee solo, llega el correo y la fila sale casada.

## 6. Fases

1. API (merlin): espera, suelta, red de seguridad, avisos; pruebas. **Hecha** (25-nov).
2. Panel: estado `waiting` en la ficha y en la línea del empleado, cinco idiomas. **Hecha** (25-nov).
3. Manual 138 es/en/pt. **Hecha** (25-nov).
