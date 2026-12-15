# Estado actual — LINKIOX Releases (`linkiox-releases`)

Foto al **15/12/2026**. Repositorio **público** del canal OTA.

## Puntos de referencia

```text
Repositorio:  https://github.com/devSmartSolutionsLabs/linkiox-releases  (publico, rama main)
Último commit: 51ad3b5 "release: 1.4.6 rotacion HMAC y politica de EEPROM" (2026-11-11)
Contenido:    index.json + README.md (los binarios van en GitHub Releases)
Firma:        ECDSA P-256, key_id c3f4154e093a2cb4, esquema de indice 2
```

## Modelos

| Modelo | SKU | MCU |
|---|---|---|
| RAIDI8 | `LXP-RD8` | ESP32-S3 |
| R5I3 | `LXP-R5I3` | ESP32 clásico |

## Últimas publicaciones

- **1.4.6** (2026-11-11): rotación HMAC y política de EEPROM.
- Ver historial en `git log` y `index.json`.

## Pendientes / bloqueos conocidos

- `raidi8/1.0.7/` está incompleta: solo tiene el `.bin` de la app; faltan
  `bootloader.bin`, `partition-table.bin` y `ota_data_initial.bin`.
  `tools/make_release.py` (en `linkiox-firmware`) aún no los copia.

## Cómo se publica

Desde `linkiox-firmware` con `python tools/make_release.py` (ver
`docs/RELEASING.md`). No editar binarios ni `index.json` a mano en este repo.

## Flujo de ramas entre PCs

`main` es la rama integrada; ninguna PC trabaja directo en `main`.

```powershell
git checkout main; git pull --rebase
git checkout -b feat/<tema>
# ... cambios ...
git push -u origin feat/<tema>
git checkout main; git pull --rebase
git merge --no-ff feat/<tema> -m "merge: <tema>"
git push origin main
git branch -d feat/<tema>
```
