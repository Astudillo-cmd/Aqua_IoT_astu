# Aqua_IoT

Aplicación web demostrativa que acompaña el proyecto de trabajo de grado
**"Sistema IoT para la adquisición remota de parámetros fisicoquímicos de calidad
del agua en la cuenca del río Tuluá"** (Ingeniería Electrónica, UCEVA).

Permite visualizar:
- **Producto:** el gabinete AqualoT Capture y sus componentes.
- **Puntos de muestreo:** mapa de los 10 puntos de validación en la cuenca media del río Tuluá.
- **Dispositivo en boya (3D):** modelo 3D interactivo, modo con cámara y realidad aumentada.
- **Especificaciones:** sensores, electrónica, energía y gabinete.

Demostración:https://astudillo-cmd.github.io/Aqua_IoT_astu/

## Tecnologías
- HTML, CSS y JavaScript sin frameworks.
- [Leaflet](https://leafletjs.com/) para el mapa.
- [model-viewer](https://modelviewer.dev/) para el modelo 3D y la realidad aumentada.
- La realidad aumentada nativa se apoya en ARCore (Android) y ARKit (iOS), que usan SLAM del dispositivo.

## Estado
Prototipo demostrativo, desarrollado con base en los conocimientos y la orientación
del director del trabajo de grado. Las coordenadas de los puntos son ilustrativas
hasta que se confirmen en campo. Los datos validan el prototipo y no constituyen
un diagnóstico oficial de la calidad del agua.

## Licencia
- Código del sitio: MIT. © 2026 Harold Felipe Astudillo Rubiano (Astudillo Studios).
- Documentación e imágenes: todos los derechos reservados, salvo que se indique otra licencia.
- Las imágenes del producto son renders ilustrativos generados con apoyo de IA.
- Librerías incluidas en `vendor/` (Leaflet, model-viewer): conservan su propia licencia.
- https://github.com/Astudillo-cmd/Aqua_IoT_astu/blob/main/Licence
