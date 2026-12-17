# saltovivo.com · Página Sicilia 2026 → Patagonia 2027

Sitio estático listo para GitHub Pages: `index.html` (inicio), `equipo.html` (equipo 2026) y la carpeta `img/`.

## Publicar en GitHub Pages

1. Subí `index.html`, `equipo.html`, `LEEME.md` y la carpeta `img/` a la raíz del repositorio (rama `main`).
2. En GitHub: **Settings → Pages → Source: Deploy from a branch → main / (root)**.
3. Para usar el dominio saltovivo.com: en esa misma pantalla, en **Custom domain**, escribí `saltovivo.com`. Después cambiá los DNS del dominio para que apunten a GitHub Pages (registros A a 185.199.108.153, 185.199.109.153, 185.199.110.153 y 185.199.111.153, y un CNAME `www` a `TU-USUARIO.github.io`). Ojo: hoy saltovivo.com apunta a Lovable; al cambiar los DNS, deja de mostrar la web vieja.

## Poner el video

En `index.html`, arriba de todo, buscá:

```js
VIDEO_ID: "",
```

y escribí el ID del video de YouTube. Por ejemplo, para `https://www.youtube.com/watch?v=AbC123xyz` va `VIDEO_ID: "AbC123xyz",`. Mientras esté vacío se muestra el espacio reservado.

## Conectar el formulario de correos (5 minutos, gratis)

GitHub Pages no guarda datos, así que los correos van a una Google Sheet tuya mediante Google Apps Script.

1. Creá una hoja de cálculo nueva en Google Drive llamada **Suscriptores Patagonia 2027**.
2. En la hoja: **Extensiones → Apps Script**. Borrá lo que haya y pegá esto:

```js
function doPost(e) {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getSheets()[0];
  if (sheet.getLastRow() === 0) {
    sheet.appendRow(['Fecha', 'Interés', 'Nombre', 'Email', 'País', 'Perfil', 'Mensaje', 'Origen', 'WhatsApp']);
  }
  var p = e.parameter;
  var wa = p.whatsapp ? "'" + p.whatsapp : '';  // el apóstrofo evita que Sheets lea "+57..." como fórmula
  sheet.appendRow([new Date(), p.interes, p.nombre, p.email, p.pais, p.perfil, p.mensaje, p.origen, wa]);
  return ContentService.createTextOutput('ok');
}
```

3. **Implementar → Nueva implementación → tipo: Aplicación web**.
   - Ejecutar como: **Yo**
   - Quién tiene acceso: **Cualquier usuario**
4. Autorizá los permisos y copiá la **URL de la aplicación web** (termina en `/exec`).
5. En `index.html`, pegala en:

```js
SUBSCRIBE_URL: "https://script.google.com/macros/s/.../exec"
```

Cada envío aparece como una fila nueva. La columna **Interés** dice qué eligió la persona: suscripcion, voluntariado, propuesta, colaborar o apadrinar (los cuatro últimos traen también un mensaje). Desde ahí podés exportar la lista a Mailchimp, Brevo o mandar el anuncio desde Gmail.

## Fotos

Las fotos de `img/` son de la carpeta "German - Camara" (Sicilia, septiembre 2026), reducidas para web (100–700 KB cada una). Para cambiar una, reemplazá el archivo manteniendo el mismo nombre.

## Datos para revisar antes de publicar

- Cifras: 20 jóvenes, 4 países (Colombia, México, Italia, España), 2 volcanes (Etna y Vulcano).
- Las frases de los testimonios salen de una transcripción automática: conviene confirmarlas con el audio. Los testimonios en italiano están traducidos.
- La edad de Diego (15) está por debajo del rango "16 a 21".

## Equipo

- Las fotos del equipo están en `img/equipo/`. Para cambiar una, reemplazá el archivo con el mismo nombre.

## Italiano

La versión en italiano está en la carpeta `it/` (`it/index.html` y `it/equipo.html`). El botón ES | IT del encabezado cambia de idioma y recuerda la elección. Si el navegador del visitante está en italiano y nunca eligió idioma, entra directo a la versión italiana.

Si cambiás un texto en español, avisá para regenerar también la versión italiana.
