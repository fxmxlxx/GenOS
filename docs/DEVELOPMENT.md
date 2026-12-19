# Guía de desarrollo

## Enfoque técnico
GenOS está diseñado para ejecutarse en el navegador y distribuirse como un único archivo HTML. La implementación final debe mantener HTML, CSS y JavaScript autocontenidos siempre que sea posible.

## Preparación
Cuando se incorpore `index.html`, abre el archivo en un navegador moderno. Para desarrollo, puedes usar un servidor estático local si el navegador limita alguna API al abrir archivos directamente.

## Calidad
- Prueba cada aplicación y comando antes de documentarlo como funcional.
- Maneja errores y estados vacíos.
- No borres datos del usuario sin confirmación.
- Explica qué información se guarda en el navegador.
- Comprueba el diseño en pantallas grandes y pequeñas.

## Almacenamiento
La especificación inicial menciona `localStorage`. Ten en cuenta sus límites y que los datos pueden borrarse desde el navegador. Si se cambia el mecanismo, actualiza esta guía y la política de privacidad.
