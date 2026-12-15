# AGENTS.md — LINKIOX Releases (`linkiox-releases`)

Repositorio **público** del canal OTA de LINKIOX. Solo contiene `index.json` y
las publicaciones (binarios firmados y assets de fábrica en GitHub Releases).

## Reglas

- **No agregar código fuente, secretos, claves privadas ni `secrets/`.** Todo
  lo que entra aquí es público.
- Las publicaciones se generan **desde `linkiox-firmware`** con
  `tools/make_release.py` (ver `docs/RELEASING.md` del firmware). No editar
  binarios ni `index.json` a mano.
- Cada release de firmware debe incluir, en la misma carpeta del modelo, la
  app (`linkiox-fw.bin`) y las imágenes de arranque: `bootloader.bin`,
  `partition-table.bin`, `ota_data_initial.bin` (Factory las necesita para el
  flash inicial; ver bloqueo conocido en `docs/ESTADO_ACTUAL.md`).
- El índice se firma con ECDSA P-256 (`key_id` `c3f4154e093a2cb4`); el campo
  `sku` debe coincidir con el equipo (`LXP-RD8`, `LXP-R5I3`, etc.).
- Los cambios se hacen por rama (`feat/<tema>`) e integran a `main` con
  `merge --no-ff`; la otra PC hace `git pull --rebase` antes de empezar.

## Lectura

- `docs/ESTADO_ACTUAL.md` — última publicación y pendientes.
- `linkiox-firmware/docs/RELEASING.md` y `docs/ECOSYSTEM.md` en el repo del
  firmware.

## UTF-8 (obligatorio)

Todo archivo tocado en UTF-8 sin BOM, conservando tildes y símbolos.
