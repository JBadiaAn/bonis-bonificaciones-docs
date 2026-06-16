# Bonificaciones I+D+i — Manual operativo

## 1. Qué hace el sistema

<p class="section-intro">El proceso de Bonificaciones I+D+i revisa automáticamente, cada mes, las evidencias de trabajo que los empleados adjuntan a sus hojas de horas, y prepara la documentación que justifica las bonificaciones a la Seguridad Social.</p>

Para cada empleado con etiqueta de bonificación en Odoo (*Bonificació I+D* o *Bonificació I+D+i*), el sistema:

1. **Lee de Odoo** su hoja de horas del mes y los ficheros de evidencia adjuntos.
2. **Revisa cada evidencia con IA**: comprueba que se vea el nombre del trabajador, la fecha y el proyecto (CA).
3. **Emite un veredicto** por cada fichero: válida (OK), válida con anotación, o no válida (KO) con el motivo.
4. **Archiva el fichero en Google Drive**, ordenado por año, mes y empleado.
5. **Apunta el resultado en el Excel del mes**, que es el panel de trabajo del equipo funcional.

Cuando termina con todos los empleados, envía a los responsables un **correo-resumen con la lista de evidencias KO y un botón de aprobación**. Los avisos individuales a los empleados **no salen solos**: solo se envían cuando un responsable, tras revisar la lista, pulsa el botón.

<div class="callout no-break">
  <div class="callout-title">LA REGLA DE ORO DEL PROCESO</div>
  <p>El sistema propone, las personas deciden. Ningún empleado recibe un aviso de evidencia incorrecta sin que un responsable haya revisado la lista y pulsado el botón de aprobación.</p>
</div>

### 1.1. Qué hace falta para que una evidencia sea válida

En la captura o documento adjunto se debe poder ver con claridad:

- El **nombre del trabajador**.
- La **fecha** (dentro del mes que se justifica).
- El **nombre del proyecto o el código CA** (p. ej. `B-LEI-079-095`).

No se admiten **carpetas comprimidas** (ZIP, RAR) como evidencia preferente: mejor capturas de pantalla en imagen o PDF. Si a una evidencia válida le falta alguno de los datos pero se puede deducir, el sistema lo **sobreimprime en el fichero** (veredicto "OK con anotación") y la da por buena.

## 2. Calendario automático

<div class="stats-grid">
  <div class="stat-tile">
    <div class="stat-value">Día 10</div>
    <div class="stat-label">Pasada mensual</div>
    <div class="stat-sub">a las 07:00, automática</div>
  </div>
  <div class="stat-tile green">
    <div class="stat-value">−2 meses</div>
    <div class="stat-label">Mes procesado</div>
    <div class="stat-sub">en julio se revisa mayo</div>
  </div>
  <div class="stat-tile coral">
    <div class="stat-value">1 clic</div>
    <div class="stat-label">Aprobación de avisos</div>
    <div class="stat-sub">tras revisar el Excel</div>
  </div>
</div>

El sistema se ejecuta solo, sin intervención de nadie, **una vez al mes**:

| Cuándo | Qué hace |
|---|---|
| **Día 10, 07:00** | Procesa el mes correspondiente (dos meses atrás: el 10 de julio procesa **mayo**, el 10 de agosto procesa **junio**…). Al terminar envía el correo-resumen con el botón. |

Si hace falta repetir el mes (fallos puntuales, evidencias corregidas), se relanza a mano (apartado 5). Cada relanzamiento envía un **nuevo correo-resumen actualizado**: trabajad siempre sobre el último recibido.

## 3. El Excel mensual

<p class="section-intro">Cada mes tiene su propio Excel, llamado <strong>Bonificaciones_Evidencias_AAAA_MM</strong> (por ejemplo, Bonificaciones_Evidencias_2026_04 para abril de 2026). Es el panel de revisión del equipo.</p>

Está en la carpeta de seguimiento de Google Drive, junto con el Excel-índice del proceso:
**[Carpeta de seguimiento en Drive](https://drive.google.com/drive/folders/<DRIVE_TRACKING_FOLDER>)**

### 3.1. Cómo leer las columnas

| Columna | Significado |
|---|---|
| `id` | Identificador interno del fichero de evidencia. Si empieza por **ERROR-**, ver el apartado 3.3. |
| `Correo` | Email del empleado. |
| `Estado evidencia` | **TRUE** = evidencia válida. **FALSE** = no válida (KO): este empleado aparecerá en el correo-resumen y, si se aprueba el envío, recibirá un aviso. |
| `Enlace fichero (Drive)` | Enlace al fichero archivado (la versión anotada, si la IA añadió datos). |
| `Nombre fichero` | Nombre con el que se archivó. Los KO siguen el patrón `AAAA-M--Nombre--KO--id`. |
| `Fecha actualizacion` | Última vez que el sistema evaluó esta evidencia. |
| `ko_reason` | Para los KO, el motivo en catalán (p. ej. *"No s'ha trobat: data"*). Para los OK pone *"no ko"*. |

<div class="callout info no-break">
  <div class="callout-title">UNA FILA POR FICHERO, NO POR EMPLEADO</div>
  <p>Un empleado con dos evidencias adjuntas genera dos filas. Por eso el número de filas no coincide con el número de empleados procesados.</p>
</div>

### 3.2. Por qué un empleado puede no aparecer

Que alguien no tenga fila en el Excel **no siempre es un problema**. Casos normales:

- **No adjuntó ninguna evidencia** a su hoja de horas del mes. El sistema no tiene nada que revisar (es el caso más frecuente).
- **No tiene hoja de horas del mes**: altas posteriores al mes revisado, bajas o excedencias.
- **Su procesamiento falló** ese día: aparecerá una fila `ERROR-` (apartado 3.3) o se recuperará en la repesca del día 12.

### 3.3. Filas ERROR-

Si el procesamiento de un empleado falla (por ejemplo, un adjunto desorbitadamente grande que Odoo no puede servir), el sistema deja una fila con `id = ERROR-<número>`, el correo del empleado y el motivo técnico en `ko_reason`.

- **Primera opción: relanzar el proceso** (apartado 5) — muchos de estos fallos son puntuales y pasan al segundo intento. El relanzamiento es rápido y seguro.
- Si la fila ERROR- persiste después de relanzar, avisad a soporte técnico (apartado 6) — suele ser un adjunto problemático (demasiado grande o dañado) que conviene sustituir por una captura nueva.

## 4. El circuito de aprobación de correos

<p class="section-intro">Es el corazón del trabajo del equipo funcional: revisar la lista de KOs y decidir cuándo se avisa a los empleados.</p>

<div class="pillar-grid stacked">
  <div class="pillar-card">
    <div class="pillar-num">Paso 01 · Automático</div>
    <div class="pillar-title">Llega el correo-resumen</div>
    <div class="pillar-body">Al terminar cada pasada, los responsables reciben <em>"Bonificacions: Resum d'evidencies KO - [Mes] [Año]"</em> con la tabla de todos los KO (correo y motivo) y un botón verde al pie: <strong>"✅ Revisat — enviar els correus als empleats"</strong>.</div>
  </div>
  <div class="pillar-card">
    <div class="pillar-num">Paso 02 · Manual</div>
    <div class="pillar-title">Revisar y corregir el Excel</div>
    <div class="pillar-body">Abrid el Excel del mes y repasad los FALSE. Si un KO es injusto (la evidencia en realidad es válida), cambiad su <strong>Estado evidencia</strong> a TRUE: ese empleado quedará excluido del envío. Si la evidencia es de verdad incorrecta, dejadla en FALSE.</div>
  </div>
  <div class="pillar-card">
    <div class="pillar-num">Paso 03 · Manual</div>
    <div class="pillar-title">Pulsar el botón</div>
    <div class="pillar-body">Cuando la lista esté revisada, pulsad el botón del correo. En ese momento el sistema <strong>vuelve a leer el Excel</strong> y envía un aviso individual (en catalán) a cada empleado que siga en FALSE, explicándole el motivo y cómo corregir su evidencia.</div>
  </div>
</div>

<div class="callout warning no-break">
  <div class="callout-title">TRES ADVERTENCIAS SOBRE EL BOTÓN</div>
  <p><strong>1. Corregid antes de pulsar.</strong> El botón lee el Excel en el momento del clic: lo que esté en FALSE en ese instante, recibe correo.<br>
  <strong>2. Cada clic envía.</strong> Pulsarlo dos veces significa que los empleados reciben el aviso dos veces. Un solo clic por mes y persona designada.<br>
  <strong>3. No reenviéis el correo-resumen</strong> fuera del equipo: cualquiera con el botón puede disparar el envío.</p>
</div>

### 4.1. Qué recibe el empleado

Un correo en catalán con el asunto *"Acció requerida: Estat de l'evidència - FALS ([Mes] [Año])"* que incluye el motivo del rechazo, los requisitos de una evidencia válida y la instrucción de sustituir el fichero en su hoja de horas. El empleado corrige en Odoo; la siguiente pasada (o un relanzamiento manual) reevaluará la nueva evidencia automáticamente.

## 5. Relanzar el proceso a mano

Normalmente no hace falta: el calendario automático cubre el ciclo. Pero conviene relanzar cuando:

- Varios empleados han corregido sus evidencias y no queréis esperar al mes siguiente.
- Soporte técnico ha resuelto una incidencia y pide reprocesar.

**Cómo:** abrid en el navegador la dirección siguiente, cambiando mes y año:

```
https://flows1.basetis.com/webhook/bonificaciones?month=4&year=2026
```

También hay un enlace **"rerun"** ya preparado en cada fila del Excel-índice (*Bonificaciones_Evidencias_runner*, en la carpeta de seguimiento).

Detalles que conviene saber:

- La página responde al instante ("Workflow got started") pero el proceso tarda **entre 30 minutos y 2 horas** según el mes. No relancéis otra vez por impaciencia: mirad antes si el Excel se está actualizando (columna `Fecha actualizacion`).
- Relanzar es **seguro y barato**: las evidencias ya validadas no se vuelven a procesar. Solo se revisan las nuevas, las KO y las que fallaron.
- Al terminar, llegará un **nuevo correo-resumen con botón** — el envío a empleados sigue requiriendo vuestra aprobación.

## 6. Resolución de incidencias

| Situación | Causa probable | Qué hacer |
|---|---|---|
| Un empleado no aparece en el Excel | Sin evidencias adjuntas o sin hoja de horas ese mes | Comprobar en Odoo que adjuntó ficheros. Si los adjuntó y sigue sin aparecer tras relanzar, avisar a soporte. |
| Fila `ERROR-` que persiste tras relanzar | Adjunto demasiado grande o dañado | Pedir al empleado una captura nueva más ligera (imagen en vez de PDF pesado) y relanzar. |
| Un KO parece injusto | La IA no encontró el dato aunque sea legible | Cambiar `Estado evidencia` a TRUE antes de pulsar el botón (no recibirá aviso). Si queréis que conste como válida con todas las garantías, mejor: que el empleado suba una captura más clara y relanzar. |
| El empleado dice que no le llegó el aviso | El botón aún no se ha pulsado, o su fila estaba en TRUE | Comprobar el Excel y el último correo-resumen. |
| Llega un resumen con un mes que no toca | Relanzamiento manual con mes equivocado | Ignorarlo y, si hay duda, avisar a soporte. No pulsar el botón de un resumen inesperado. |
| En Odoo hay varias etiquetas "Bonificació I+D+i" duplicadas | Duplicados históricos en el desplegable | El sistema las reconoce todas; no afecta al proceso. Aun así, conviene que RR. HH. las unifique. |

<div class="callout success no-break">
  <div class="callout-title">DÓNDE ESTÁ CADA COSA</div>
  <p><strong>Evidencias archivadas:</strong> <a href="https://drive.google.com/drive/folders/<DRIVE_EVIDENCE_ROOT>">carpeta de evidencias en Drive</a>, organizada por año / mes / empleado.<br>
  <strong>Exceles de seguimiento:</strong> <a href="https://drive.google.com/drive/folders/<DRIVE_TRACKING_FOLDER>">carpeta de seguimiento en Drive</a> (un Excel por mes + el índice del proceso).<br>
  <strong>Soporte técnico:</strong> responsable1@basetis.example.</p>
</div>

## 7. Resumen en una página

1. **El día 10 de cada mes**, el sistema revisa solo las evidencias del mes correspondiente (dos meses atrás).
2. Al acabar, os llega el **correo-resumen con los KO y el botón**.
3. **Revisad el Excel del mes**: corregid a TRUE los KO injustos.
4. **Pulsad el botón una sola vez**: los empleados con FALSE reciben su aviso con el motivo.
5. Los empleados corrigen en Odoo; la siguiente pasada (la mensual o una relanzada a mano) los reevalúa.
6. Filas `ERROR-`: relanzar el proceso (apartado 5); si persisten, soporte técnico.
