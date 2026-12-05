# Ritmo y Quema

Aplicación web ligera orientada al acondicionamiento físico y la nutrición básica. Permite consultar métodos de entrenamiento, generar rutinas semanales según nivel, objetivo y días disponibles, y calcular de forma orientativa el déficit calórico diario con distribución de macronutrientes y un ejemplo de menú.

## Estructura del proyecto

- `index.html`: Estructura principal de la aplicación enlazada a los recursos optimizados.
- `css/estilos.min.css`: Hoja de estilos minificada.
- `js/app.min.js`: Lógica interactiva minificada para el generador de rutinas y la calculadora de déficit calórico.
- `img/banner-fit.jpg`: Imagen del banner principal.

## Optimización y empaquetado

- Se respaldaron los archivos fuente originales (`estilos.css` y `app.js`) en una carpeta de respaldo independiente antes de aplicar modificaciones.
- Se generaron las versiones minificadas `estilos.min.css` y `app.min.js` en Visual Studio Code y se actualizaron las rutas en `index.html`.
- Se dejó limpia la carpeta de despliegue en Apache y se generó el archivo comprimido `.zip` con la estructura final lista para desplegar.

## Configuración y despliegue en Apache (XAMPP)

1. Copiar la estructura final del proyecto a `C:\xampp\htdocs\RitmoYQuema`.
2. Iniciar el servicio **Apache** desde XAMPP Control Panel.
3. Abrir en el navegador `http://localhost/RitmoYQuema/` y validar el generador de rutinas y la calculadora de déficit calórico sin errores en la consola.
