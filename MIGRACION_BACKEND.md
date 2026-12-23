# Migración del backend a Puesto Uno

`Code.gs` es el código fuente de un backend nuevo e independiente que trabaja con el libro operativo compartido.

## Configuración requerida en Google

1. Abrir el libro operativo y crear un proyecto nuevo **vinculado a esa hoja** desde **Extensiones > Apps Script**. Este proyecto es independiente de la implementación web anterior.
2. Reemplazar el contenido inicial por `Code.gs`. Crear archivos HTML de Apps Script llamados `CorreoGerencia` y `OperacionesApp`, y copiar en ellos el contenido de `CorreoGerencia.html` y `OperacionesApp.html`, respectivamente. Copiar también los permisos de `appsscript.json` al manifiesto del proyecto. La página de operaciones debe servirse desde Apps Script para usar `google.script.run` con la sesión autenticada en lugar de `fetch` entre dominios. Apps Script pasa la sección seleccionada como variable de plantilla (`initialSection`), ya que la URL interna del iframe no conserva los parámetros de `/exec`. Al estar vinculado al libro, el menú **Puesto Uno** puede aparecer en la hoja. El monitor de voz de repartos se aloja aparte en el proyecto Apps Script de `EGRESO 2026 PUESTO 3`; seguir la sección **Alerta de voz de repartos** para instalarlo allí.
3. En **Configuración del proyecto > Propiedades del script**, establecer `SPREADSHEET_ID` en `1PDKeKnVIAPv7o221z5lnjhqWUTlzyMWVtmZhk-lAE-0`.
4. En el editor de Apps Script del mismo proyecto vinculado al libro, seleccionar `abrirRegistroCorreosGerencia` y pulsar **Ejecutar**. Esto crea la pestaña `REGISTRO CORREOS GERENCIA` con sus encabezados y la abre, sin enviar un correo. También se puede abrir desde el menú **Puesto Uno > Abrir registro de correos a Gerencia** de la hoja.
5. En el mismo editor, seleccionar `autorizarMiCuentaParaCorreoGerencia` y pulsar **Ejecutar** usando la cuenta que debe enviar informes. Autoriza esa cuenta para `ALLOWED_USERS` y `EDITORS`, conserva las demás direcciones y muestra el correo agregado en el registro de ejecución.
6. Guardar y autorizar los permisos de Google solicitados.
7. Desplegar como **Aplicación web**, ejecutando como **el usuario que accede** y restringiendo el acceso a usuarios con cuenta Google. Los usuarios autorizados necesitan permisos adecuados en el libro.
8. Copiar la URL `/exec` de la implementación y colocarla en `CONFIG_API_URL` y en el enlace del formulario seguro en `operaciones.html`.
9. En **Implementar > Gestionar implementaciones**, editar la implementación web existente, seleccionar **Nueva versión** y desplegarla. La URL `/exec` puede conservarse; la versión desplegada no cambia automáticamente al guardar código o HTML.
10. Probar lecturas y escrituras y abrir `URL/exec?vista=correo`. El formulario se muestra en el espacio de trabajo de Puesto Uno y requiere que la respuesta `doGet` use `HtmlService.XFrameOptionsMode.ALLOWALL` para permitir su inclusión en iframe. El formulario muestra qué cuenta Google detectó y si falta en `ALLOWED_USERS` o en `EDITORS`. Hacer el primer envío únicamente a un destinatario de prueba controlado.

El backend solo admite las pestañas incluidas en `ALLOWED_SHEETS`, requiere identidad Google autorizada, agrega filas para `ESCRIBIR` y actualiza únicamente las filas de turnos (2, 5, 8, ...) para `ACTUALIZAR_MATRIZ`, conservando las filas de encabezados y totales. Solo `EDITORS` puede editar el cronograma o enviar informes a Gerencia. El informe técnico del menú toma el último registro de `TAREAS TECNICAS`; el formulario **Envío Formal de Correo** carga desde `CorreoGerencia.html` en una página de Apps Script y llama al servidor con `google.script.run`, evitando la autenticación por `fetch` entre dominios. Genera un mensaje HTML y texto alternativo con asunto, clasificación, prioridad, fecha, sector, responsable, descripción, acciones y solicitud a Gerencia. Permite agregar destinatarios marcados como `Para` o `CC`; el saludo toma el nombre inicial de la primera dirección principal cuando se puede inferir del usuario del correo y permite corregirlo manualmente. Cada intento crea un registro en la pestaña `REGISTRO CORREOS GERENCIA`, que se crea automáticamente al primer envío; guarda el informe, destinatarios Para y CC, cuenta que envía, fecha de registro y estado (`EN PROCESO`, `ENVIADO` o `FALLIDO`). La dirección se completa manualmente; las últimas ocho direcciones se sugieren desde el almacenamiento local del navegador y no se envían al servidor como historial.

## Estado y limitación

La URL `/exec` y las cuentas autorizadas deben configurarse y desplegarse desde la cuenta de Google propietaria del libro. No se guarda un token público en la interfaz. El envío desde la web está separado de las llamadas `fetch` del portal: estas no envían las cookies de Google en una solicitud entre dominios, por lo que no sirven para identificar a quien envía el mensaje.

El control de temperatura se abre desde el portal principal en la implementación independiente `https://script.google.com/macros/s/AKfycbypYUCXF-tKg9TImO7AdKTLewmr01NMXLG3kFHKinSrbgzAUu5P9ExIcTE3aKQ_L7_c/exec`, que contiene el formulario y sus automatizaciones; no utiliza el formulario legado de `OperacionesApp.html`. Al seleccionar el control, el botón **Abrir DATASENSE** abre el tablero de sensores en una ventana separada y redimensionable para visualizarlo a la vez que el formulario. El recordatorio horario de temperatura se ejecuta en `index.html`, fuera de los módulos cargados en iframe, y se programa cada hora durante las 24 horas, al minuto 15 de cada hora según la hora local del dispositivo. La alerta incluye un botón para abrir el formulario. El sonido requiere interacción del usuario por las restricciones de reproducción automática del navegador; el botón al pie del portal permite habilitar o silenciar los recordatorios.

La alerta de voz de repartos consulta la aplicación logística vinculada a `EGRESO 2026 PUESTO 3` (implementación cuyo ID comienza con `AKfycbx_y9vn6mWZ...`), no el backend operativo de Puesto Uno. En el proyecto Apps Script de EGRESO, añadir la función `leerSalidasNuevasParaAlerta(lastSeenRow)` y modificar el `doGet(event)` existente para que, cuando `event.parameter.vista` sea `salida-monitor`, entregue el HTML `SalidaMonitor`; para las demás solicitudes debe conservar la vista logística `Index`. Copiar también `SalidaMonitor.html` al proyecto EGRESO y actualizar su implementación web. El monitor lee únicamente la marca temporal de la columna A y la ruta de la columna D de `Respuestas de formulario 1`; la columna C contiene la patente. La primera lectura establece la línea base y no anuncia registros anteriores. En las lecturas siguientes obtiene todas las filas nuevas desde la última consulta, incluso si se registraron varios repartos dentro del intervalo de 15 segundos. Cada evento se identifica por fila, marca temporal y ruta, por lo que rutas repetidas también se anuncian.

El portal principal carga el monitor de EGRESO en un iframe oculto. Al detectar una fila nueva, muestra una notificación del navegador y, si se activaron los avisos, lee «Salida de reparto [ruta] con éxito». La implementación logística debe ejecutarse con autorización de la cuenta propietaria del libro y tener acceso a la hoja; el endpoint solo devuelve ruta y marca temporal para el sondeo. Las notificaciones y la voz solo funcionan mientras el portal está abierto; el navegador solicitará permiso para las notificaciones y requiere un clic para habilitar avisos de voz. Después de guardar los cambios en el proyecto Apps Script de EGRESO y actualizar su despliegue, abrir o recargar `index.html`, pulsar **Activar avisos de salidas** y permitir las notificaciones. Al publicar cambios de módulos operativos, actualizar también `OperacionesApp.html` en Apps Script y desplegar una nueva versión para evitar que el temporizador interno genere avisos duplicados.

Para adaptar el `doGet(event)` actual del proyecto EGRESO:

```javascript
function doGet(event) {
  const view = String(event && event.parameter && event.parameter.vista || "").toLowerCase();
  if (view === "salida-monitor") {
    return HtmlService
      .createHtmlOutputFromFile("SalidaMonitor")
      .setTitle("Avisos de salidas")
      .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL);
  }

  return HtmlService.createTemplateFromFile("Index")
    .evaluate()
    .setTitle("MONITOR DE LOGÍSTICA")
    .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)
    .addMetaTag("viewport", "width=device-width, initial-scale=1");
}
```

Añadir también esta función al proyecto EGRESO:

```javascript
function leerSalidasNuevasParaAlerta(lastSeenRow) {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName("Respuestas de formulario 1");
  if (!sheet) {
    throw new Error('No existe la pestaña "Respuestas de formulario 1".');
  }

  const lastRow = sheet.getLastRow();
  if (lastSeenRow === null || lastSeenRow === undefined) {
    return { lastSeenRow: lastRow, departures: [] };
  }

  const previousRow = Math.max(0, Math.floor(Number(lastSeenRow) || 0));
  if (lastRow <= previousRow) {
    return { lastSeenRow: previousRow, departures: [] };
  }

  const startRow = Math.max(2, previousRow + 1);
  const rows = sheet.getRange(startRow, 1, lastRow - startRow + 1, 4).getDisplayValues();
  const departures = [];

  rows.forEach((row, index) => {
    const fechaHora = row[0].trim();
    const reparto = row[3].trim();
    if (!reparto) return;

    const rowNumber = startRow + index;
    departures.push({
      fechaHora,
      reparto,
      fingerprint: `${rowNumber}:${fechaHora}:${reparto}`
    });
  });

  return { lastSeenRow: lastRow, departures };
}
```

El control de Acceso restringido de Puesto Uno es solo una barrera visual. La seguridad de los datos la imponen la autenticación y los permisos de Google configurados para el libro y la aplicación web.
