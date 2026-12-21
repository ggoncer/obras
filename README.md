# Obras y aperturas de tiendas · Alemania

Página estática interactiva para publicar con GitHub Pages. No necesita servidor ni dependencias de compilación.

## Publicar en GitHub

1. Crea un repositorio nuevo en GitHub.
2. Sube `index.html`, `stores-data.js`, `stores.json` y este `README.md` a la raíz del repositorio.
3. En **Settings → Pages**, elige **Deploy from a branch**, selecciona `main` y `/ (root)`, y guarda.
4. Abre la URL que GitHub Pages muestre en esa sección.

La aplicación no requiere claves API ni servicios de mapas externos. El mapa esquemático y sus puntos son parte del propio código. Solo se incluyen registros cuya constructora sea GOA INVEST o PENDIENTE DE ASIGNAR.

## Actualizar los datos

Reemplaza `stores.json` y regenera `stores-data.js` con el contenido JSON actualizado (asignado a `window.STORES`) respetando la estructura de los registros. Las fechas deben usar `YYYY-MM-DD`. Los campos mínimos son `city`, `chain`, `start`, `opening` y `coordinates` (`[latitud, longitud]`).

## Filtros y gráfico de Gantt

Los filtros de año de apertura y año de actividad se pueden combinar. El año de actividad se calcula por el solapamiento entre el inicio previsto y la apertura prevista; las obras sin apertura prevista siguen activas desde el inicio. Los registros con apertura anterior al inicio se excluyen del filtro de actividad y se indican al pie de página. La pestaña **Gráfico de Gantt** usa la misma selección, ajusta la escala desde el primer inicio de obra hasta la última apertura filtrada y permite arrastrar una línea vertical para elegir una fecha y resaltar las obras activas; muestra barras desde el inicio hasta la apertura; la información de tienda se mantiene fija a la izquierda al desplazar la línea de tiempo y no incluye la constructora. Excluye las obras que no tienen fecha de apertura prevista; estas permanecen en la lista y el mapa. El mapa agrupa las tiendas en el centro aproximado de cada ciudad.
