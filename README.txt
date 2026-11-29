# Mi Patio — primera versión

## Qué incluye
- Catálogo de productos con foto, categoría, referencia, precio y código de barras manual.
- Captura de fotos desde la cámara/galería.
- Escaneo experimental mediante BarcodeDetector cuando el navegador lo soporte; si no, se puede introducir el código manualmente.
- Categorías editables.
- Planificación por fecha, cantidades, unidad, número de pedido y observaciones.
- Totales diarios por producto y detalle individual de cada preparación.
- Recordatorios de llamadas, tareas y avisos.
- Exportación de eventos a Calendario mediante archivo .ics.
- Personalización de color y tema.
- Copia de seguridad y restauración en JSON.
- Almacenamiento local en el navegador del dispositivo.

## Importante
Esta versión es una PWA (aplicación web instalable), no una app nativa de App Store.
Los datos se guardan en el almacenamiento local del navegador. No se sincronizan con otros móviles.
No borres los datos del sitio ni cambies de navegador sin exportar antes una copia.
El escaneo de códigos depende de la compatibilidad del navegador; la entrada manual siempre está disponible.
Las notificaciones se gestionan inicialmente exportando eventos a Calendario. Tras importar el archivo .ics, revisa los avisos en Calendario.
No incluye todavía sincronización entre compañeros.

## Publicarla gratis con GitHub Pages (desde Windows)
1. Crea una cuenta gratuita en GitHub si no tienes una.
2. Crea un repositorio nuevo llamado `mi-patio` y selecciona Public.
3. Descomprime este ZIP en el ordenador.
4. Sube los archivos que están dentro de la carpeta `mi_patio_v1` al nivel principal del repositorio. Deben verse `index.html`, `manifest.webmanifest`, `sw.js` e iconos.
5. En GitHub, entra en Settings > Pages.
6. En Build and deployment, elige Deploy from a branch, selecciona `main` y `/ (root)`, y pulsa Save.
7. Espera a que GitHub muestre la dirección publicada. Ábrela en Safari del iPhone.
8. En Safari, pulsa Compartir > Añadir a pantalla de inicio > Añadir.

GitHub Pages ofrece alojamiento estático gratuito para repositorios públicos, sujeto a sus condiciones y límites. No compartas el enlace si no quieres que otros puedan abrir la aplicación. Aunque el enlace no se anuncie, un repositorio público no es privado.

## Primera prueba recomendada
Añade 2 productos de prueba, crea 2 preparaciones en una misma fecha con el mismo producto y comprueba el total diario. Exporta después una copia de seguridad.
