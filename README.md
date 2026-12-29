# orion-data — catálogo de Orion Mine

Datos que consume la app **Orion Mine** (fork personal de Orion Store). Rama `main`, sin build:
son JSON estáticos servidos por `raw.githubusercontent.com` y su espejo en jsDelivr.

| Archivo | Qué es |
|---|---|
| `config.json` | `appsJsonUrl`, `mirrorJsonUrl`, anuncio, redes y perfil que lee la app al arrancar |
| `apps.json` | catálogo: array de apps con `version`, `size` y `downloadUrl` ya resueltos |
| `mirror.json` | histórico de releases por repo (`"owner/repo": [{tag_name, assets, …}]`) |
| `stars.json` | estrellas de GitHub por repo |
| `releases/<h1>/<h2>.json` | buckets de histórico; `h1`/`h2` = FNV-1a/64 de `owner/repo` (`OrionDataPlane.shardOf`) |

**No se edita a mano.** Lo genera `scripts/build_catalog.py`, que vive en el repositorio de la app
(`mesiaspiconadan13-sys/orion_store`, privado) a partir de `catalog/apps_source.json`:

```bash
python scripts/build_catalog.py --out ../orion-data
cd ../orion-data && git add -A && git commit -m "Catalog: refresh" && git push
```

Cada `downloadUrl` apunta al release oficial del repositorio original de la app
(GitHub Releases del proyecto upstream); aquí no se aloja ningún APK. Orion Store y este catálogo
son de `RookieEnough` (GPL-3.0); Orion Mine es un fork sin relación con el autor original.
