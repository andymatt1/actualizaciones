# Actualizaciones Nebulosa Mod

Este repositorio es **la única fuente de actualizaciones** de la APK modificada.
El actualizador original de la app está bloqueado; la app solo consulta
`version.json` desde aquí.

## Archivos
- `version.json`: versión, SHA-256 y URL de la APK publicada.
- Release `vX.Y.Z`: contiene `nebulosa_modtv_update.apk`.

## Publicar una actualización
1. Subir el `versionCode` en `apktool.yml` (ej. 43405).
2. Recompilar y firmar con la **misma llave** (`modtv_final.jks`).
3. Crear un Release nuevo con la APK.
4. Actualizar `version.json` con el nuevo `versionCode`, URL y SHA-256.

La app compara la versión, descarga la APK, verifica el SHA-256 y abre el
instalador de Android. Si el hash no coincide, no instala nada.
