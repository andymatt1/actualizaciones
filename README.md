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

## Anuncios (pre-roll en películas y series)

Los anuncios se controlan desde la carpeta `ads/` de este repositorio, **sin
tener que recompilar la APK**:

- `ads/ads.json`: configuración del anuncio.
- `ads/anuncio.jpg`: imagen que se muestra (1920x1080 recomendado).

Campos de `ads.json`:

- `enabled`: `true` para mostrar anuncios, `false` para apagarlos.
- `alAbrir`: `true` para mostrarlo al abrir la app.
- `antesDeReproducir`: `true` para mostrarlo antes de películas/series.
- `imagen`: URL pública de la imagen (la de este repo por defecto).
- `titulo` / `texto`: textos opcionales sobre la imagen (vacío = no mostrar).
- `enlace`: sitio que se abre con el botón "Ver más" (por defecto Telegram).
- `segundos`: duración total del anuncio.
- `saltarEn`: a los cuántos segundos se habilita "Saltar".
- `intervaloMin`: minutos mínimos entre anuncios (evita spam).

Para cambiar el anuncio desde GitHub: entra en `ads/`, abre `anuncio.jpg`,
pulsa el lápiz/Upload files y sube la nueva imagen. Para cambiar textos o
tiempos, edita `ads/ads.json`. Los usuarios Pro no ven anuncios.

## Licencias Pro

El archivo `licenses.json` (se crea con el script local) contiene los códigos
de activación **hasheados**, atados al ID del dispositivo y firmados con RSA.
La app solo incluye la clave pública, así que nadie puede generar códigos
válidos copiando el APK.
