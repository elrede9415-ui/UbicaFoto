# UbicaFoto

Aplicación web instalable para leer las coordenadas GPS guardadas en fotografías originales, mostrar los puntos en un mapa, compartirlos por WhatsApp o correo y exportarlos a KMZ.

## Publicar en GitHub Pages

1. Descomprime el archivo ZIP.
2. Crea un repositorio nuevo en GitHub.
3. Sube **el contenido de la carpeta** `UbicaFoto` a la raíz del repositorio.
4. En GitHub abre **Settings → Pages**.
5. En **Build and deployment**, selecciona **Deploy from a branch**.
6. Elige la rama `main` y la carpeta `/ (root)`.
7. Guarda y espera a que GitHub muestre el enlace publicado.

## Uso

- Abre la app desde Chrome.
- Selecciona los archivos originales desde `DCIM/Camera`.
- Edita el nombre de cada ubicación.
- Comparte el punto o descarga el KMZ.

La lectura de fotografías y la creación de archivos se realizan en el dispositivo. El mapa base necesita conexión a internet.

## Novedad en la versión 1.1

- Botón **Compartir KMZ** para enviar el archivo por el menú nativo del teléfono, incluyendo WhatsApp, correo, Drive u otras aplicaciones compatibles.
- Si el navegador no permite compartir archivos, el KMZ se descarga automáticamente como alternativa.


## Novedades v1.2
- El archivo KMZ ahora incluye la foto dentro de cada marcador para verla en Google Earth.


## Novedades v1.3
- Nota opcional por fotografía; aparece al compartir y en Google Earth.
- Interruptor para incluir o no las fotografías dentro del KMZ.


## Novedades v1.4
- Bloquea el gesto accidental de deslizar hacia abajo para actualizar.
- Muestra una advertencia del navegador si se intenta cerrar o recargar con fotos cargadas.
- Agrega el botón **Nuevo trabajo**, con confirmación antes de borrar fotos, nombres y notas.


## Novedades v1.5
- Se retiró el botón KML para dejar la interfaz más sencilla.
- La app se enfoca en descargar y compartir KMZ.


## Novedades v1.6
- Rechaza coordenadas vacías 0,0 y las muestra como fotografías sin GPS.
- Permite cambiar el orden de las fotografías con los botones Subir y Bajar.
- El nuevo orden se utiliza en la lista, al compartir y en el archivo KMZ.


## Novedades v1.7
- La información y seguridad se agrupan en una sección compacta desplegable.
- Los fallos al compartir que terminan en descarga se muestran como aviso informativo, no como error rojo.


## Novedades v1.8
- El botón Guardar KMZ abre el selector del sistema en Descargas cuando el navegador lo permite.
- Si compartir falla, el KMZ queda listo y aparecen opciones para guardarlo, reintentar o descargarlo rápidamente.


## Novedades v1.9
- Botón pequeño para buscar y cargar la versión más reciente de UbicaFoto.
- Las instrucciones de cada área están ocultas en botones de ayuda con signo de interrogación.
- Se mantiene la advertencia antes de actualizar cuando hay fotografías cargadas.


## Novedades v1.10
- Lectura GPS reforzada, sin convertir datos ausentes en cero; mantiene el rechazo de 0,0.
- Permite seleccionar fotos originales o archivos ZIP que las contienen, si Android oculta la ubicación al seleccionar fotos.
- Los datos se procesan localmente.
