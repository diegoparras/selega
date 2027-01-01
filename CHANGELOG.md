# Changelog

Todos los cambios de Selega, de la versión más nueva a la más vieja. Formato basado en
[Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/); versiones con
[SemVer](https://semver.org/lang/es/). Cada deploy sube el patch y suma acá su sección: sin ella
el build no sale.

## [1.0.11] - 2027-01-01

### Seguridad
- `@xmldom/xmldom` pasa a 0.8.15 (lectura del XML de las firmas): cierra los avisos publicados,
  entre ellos archivos armados a propósito para dejar el servidor ocupado.
- La imagen usa Node 24.24.0, la versión de seguridad del 9/12.

## [1.0.10] - 2026-11-20

### Seguridad
- **La contrasena generada del admin ya no se escribe en los registros del contenedor.** Sin
  `SELEGA_ADMIN_PASS`, queda en `/tmp/selega-admin-clave-inicial` (permisos 0600, solo la app la lee;
  `SELEGA_SECRETOS_DIR` cambia la carpeta) y el log dice como leerla desde la consola del servicio.
  Si el archivo se pierde, fijar `SELEGA_ADMIN_PASS` y reiniciar resetea la contrasena del admin.
- La contrasena generada pasa de 8 a 16 caracteres.

### Cambiado
- Los avisos del arranque dicen "AVISO:" en lugar de un simbolo (sin emojis en la consola).

## [1.0.9] - 2026-11-20

### Nuevo
- **Cada deploy dice versión y qué cambia.** Lo primero que escribe el contenedor al levantar
  (los registros del servicio en EasyPanel) es un cartel con la versión, la fecha y la lista de
  cambios, sacada del CHANGELOG.
- **Novedades** en la interfaz: al entrar después de una actualización aparece una sola vez (por
  navegador) lo que cambió desde la última versión que viste. El historial queda en el menú,
  **Novedades**, y en **Acerca de Selega**, con el enlace **Qué cambió**.
- Cada versión publicada tiene su imagen etiquetada `:X.Y.Z` (además de `:latest`) y su Release
  `vX.Y.Z` en GitHub con estas mismas notas.

### Cambiado
- La imagen corre sobre Node 24 LTS (`node:24-slim`, fijada por digest).
