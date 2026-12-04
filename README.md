# Rylon Online — actualizaciones de Android

Este repositorio contiene únicamente artefactos generados automáticamente por GitHub Actions
desde el repositorio privado `mmo-client`. No editar a mano.

- `android.json`: manifiesto de actualización que consume el cliente.
- `RylonOnline-<version>.pck`: paquete de contenido.

El workflow de `mmo-client` publica un release por cada push a `main`.
El cliente lee siempre el último manifiesto en:

https://github.com/SrDyw/rylon-online-updates/releases/latest/download/android.json