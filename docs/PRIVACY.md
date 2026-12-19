# Privacidad

La especificación inicial indica que los archivos virtuales, preferencias y fondos se guardan localmente en el navegador mediante `localStorage`.

- No introduzcas telemetría ni envíos de archivos sin informar claramente al usuario.
- La cámara solo debe activarse tras una acción del usuario y el permiso del navegador.
- Las imágenes capturadas deben permanecer en el dispositivo salvo que el usuario decida exportarlas.
- El modo incógnito y la limpieza de datos del sitio pueden eliminar la información local.
- Si se utilizan recursos externos, documenta qué solicitudes realiza el navegador.

Esta política debe revisarse contra el código real antes de declarar una versión estable.
