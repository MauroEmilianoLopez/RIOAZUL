# Complejo Río Azul · demo
Sitio estático de muestra para las cabañas de Ruta Provincial 173 km 23,90, Valle Grande, San Rafael.

## Archivos
- index.html: página completa, autocontenida y lista para publicar en Vercel.
- styles.css: estilos editables; el HTML también los incluye para que se pueda abrir solo.
- script.js: menú desplegable y año del pie.

## Galería editable
- `gallery.json`: fotos del carrusel, títulos, texto alternativo y orden.
- `editor.html`: editor visual para preparar cambios, reordenar fotos, importar y descargar JSON. Guarda borradores localmente; no es un panel autenticado y no publica directamente.
- Para publicar, reemplazá el contenido de `gallery.json` desde GitHub. Vercel desplegará la configuración actualizada.
- Las imágenes iniciales están incluidas como respaldo en `index.html` para que la galería también se vea sin conexión al archivo de configuración al abrir el HTML localmente.

## Fotografías
Las imágenes están alojadas en `assets/` para que no dependan del dominio anterior ni de un proxy remoto. La única foto identificada del complejo es la imagen de [la ficha municipal de Cabañas Río Azul 2](https://sanrafaelturismo.gov.ar/servicio/565-caba-as-r-o-azul-2--2-estrellas-valle-grande). Las otras cuatro imágenes corresponden a [Valle Grande y sus actividades](https://www.sanrafaelturismo.gov.ar/destino/valle-grande) y están rotuladas como fotos del destino. El rótulo anterior de la foto institucional se oculta mediante recorte en la presentación de la página y se sustituye por el texto «Cabañas y restaurante», sin recrear ni alterar la fotografía original. Confirmar autorización de uso y reemplazar por fotos actuales del complejo antes de convertir la demo en su sitio definitivo.

## Abrir
Abrir index.html directamente en Chrome o cualquier navegador, manteniendo la carpeta assets junto al archivo.

## Publicar en Vercel
Importar el repositorio de GitHub como proyecto estático, sin comando de build y con la raíz del proyecto como directorio de salida.

## Contacto enlazado
WhatsApp principal: +54 9 260 420-4781. Instagram: @rioazulvallegrande.
La ficha turística municipal identifica este Instagram y teléfono para Cabañas Río Azul 2. La dirección vigente confirmada por Vanina es Ruta Provincial 173, km 23,90 (Valle Grande, San Rafael). Hasta recibir el pin exacto no se presentan coordenadas como verificadas; el botón de Maps busca por la dirección y se ofrece solicitar el punto de llegada por WhatsApp.

Demo promocional; confirmar con el complejo disponibilidad, precios y datos antes de sustituir el sitio actual.