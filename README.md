# EcoScan Guayaquil

Aplicación web estática para GitHub Pages. No requiere Node, npm, backend ni instalación.

## Publicar en GitHub Pages
1. Descomprime este archivo.
2. Sube `index.html`, `styles.css`, `app.js` y `README.md` a la raíz de un repositorio de GitHub.
3. Abre **Settings → Pages**.
4. En **Build and deployment**, elige **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/ (root)`, guarda.
6. Espera la URL publicada por GitHub Pages.

## Funciones
- Selector de imagen y cámara (la cámara requiere HTTPS; GitHub Pages usa HTTPS).
- Detección de objetos en el navegador con TensorFlow.js COCO-SSD cargado desde CDN.
- Conversión orientativa de objetos reconocidos a familias de materiales; selector manual para corregir.
- Guía de reciclaje y dureza típica referencial.
- Mapa Leaflet con cartografía OpenStreetMap y consulta de puntos `amenity=recycling` / `recycling_type` desde Overpass.

## Límites importantes
- COCO-SSD detecta categorías generales de objetos (por ejemplo, botella o libro), no identifica con certeza la composición química. Algunos objetos no serán reconocidos.
- Una foto no mide dureza, composición, contaminación ni tipo de resina. La dureza mostrada es una referencia típica del material seleccionado.
- El mapa depende de los registros comunitarios de OpenStreetMap y de la disponibilidad de Overpass. No garantiza que cada punto esté activo o reciba todos los materiales.
- Los puntos no tienen precios públicos homogéneos. Por eso la aplicación muestra “consultar” y no inventa pagos. Confirma por teléfono o presencialmente antes de desplazarte.
- Los servicios externos requieren conexión a internet (CDN de librerías, teselas OSM y Overpass). La aplicación no necesita instalar nada, pero no es totalmente offline.

## Créditos
- OpenStreetMap contributors: datos geográficos y cartografía.
- Leaflet: mapa interactivo.
- TensorFlow.js y COCO-SSD: detección visual en el navegador.
