# Obras y aperturas de tiendas · Alemania

Página estática interactiva para publicar con GitHub Pages. No necesita servidor ni dependencias de compilación.

## Publicar en GitHub

1. Crea un repositorio nuevo en GitHub.
2. Sube `index.html`, `stores.json` y este `README.md` a la raíz del repositorio.
3. En **Settings → Pages**, elige **Deploy from a branch**, selecciona `main` y `/ (root)`, y guarda.
4. Abre la URL que GitHub Pages muestre en esa sección.

La aplicación usa Leaflet y los mosaicos cartográficos de OpenStreetMap desde sus CDN públicos, así que requiere conexión a internet.

## Actualizar los datos

Reemplaza `stores.json` por el nuevo JSON respetando la estructura de los registros. Las fechas deben usar `YYYY-MM-DD`. Los campos mínimos son `city`, `chain`, `start`, `opening` y `coordinates` (`[latitud, longitud]`).

## Criterio de actividad

Una tienda aparece si su periodo entre inicio previsto y apertura prevista se solapa con el año seleccionado. Una apertura sin fecha se considera una obra todavía en curso. Los registros con apertura anterior al inicio se excluyen y se indican al pie de página. El mapa agrupa las tiendas en el centro aproximado de cada ciudad.
