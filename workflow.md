# Flujo de Git

`develop` reúne y prueba las versiones. `main` es la rama de publicación: solo recibe un PR de `develop` cuando el usuario decide publicar.

Cada commit, push, PR, fusión y etiqueta se pregunta antes al usuario, en los dos repositorios. Los pasos de este documento dicen cómo y en qué orden se hacen, no dan permiso para hacerlos.

1. **Trabajar.** Una rama `version-X.Y.Z` por versión, creada desde `develop`, y otra con el mismo nombre en `docs/`. No hay ramas por fase ni por feature.
2. **Integrar.** Con el CI en verde y la guía manual hecha, fusiona la rama de `docs/` en su `main`, actualiza el puntero en la rama de la versión y fusiona el PR de la versión en `develop`. El PR puede estar abierto antes como borrador para que el CI pruebe la rama.
3. **Acumular.** `develop` puede reunir varias versiones sin pasar por `main`.
4. **Ensayar.** Antes del PR a `main`, prepara el número y las notas, genera los instaladores desde `develop` y el usuario los prueba.
5. **Publicar.** PR de `develop` a `main`, fusión y etiqueta sobre el commit de `main`.

Los pasos 4 y 5 se detallan en [Publicar una versión](#publicar-una-versión).

## Dos repositorios

La app y su documentación viven separadas desde el 2026-11-22:

| Repositorio | Contenido |
|---|---|
| `Gomonsoft/shinobi-karaoke` | Código (`app/`, `worker/`), CI y `lanzamientos/` (notas de versión, botones de descarga y plantilla del README). |
| `Gomonsoft/shinobidocs` | Esta documentación y `docs/spikes/`. Se monta en la app como submódulo en `docs/`. |

Un cambio que toca documentación son dos commits:

1. En `docs/` (este repositorio): confirma y sube a la rama `version-X.Y.Z` de la versión en curso. Se fusiona en `main` al integrar la versión.
   ```sh
   cd docs
   git add -A && git commit -m "…" && git push
   ```
2. En la app: confirma el puntero nuevo junto con el código al que acompaña.
   ```sh
   cd ..
   git add docs && git commit -m "…"
   ```

El puntero de `develop` y de `main` de la app debe apuntar siempre a un commit ya subido de `main` de este repositorio. El CI de la app no descarga el submódulo: nada de lo que construye o prueba puede leer de `docs/`.

## Versiones y publicación

Cada versión publicada tiene su *Release* en GitHub, creada por el workflow `empaquetado.yml` al subir una etiqueta `v*` ([ADR 0020](adr/0020-publicacion-en-github-releases-y-politica-de-versiones.md)).

**Número de versión** (provisional mientras [0036](preguntas/0036-numero-de-version-y-politica-de-versiones.md) siga abierta): uno solo para app y worker, en SemVer. Las versiones preliminares llevan sufijo numerado: `0.2.0-alpha.1`, `0.2.0-alpha.2`, `0.2.0-beta.1`, `0.2.0-rc.1`. Con sufijo, la *Release* es *pre-release* y no pasa a "Latest". Un número publicado no se reutiliza: un error se corrige con el siguiente.

### Publicar una versión
1. En la rama de la versión, antes de integrarla en `develop`, sube el número y revisa el cambio. Si `develop` reúne varias versiones, hazlo en la última:
   ```sh
   cd app
   npm run version:subir -- 0.2.0-alpha.1
   npm run version:comprobar
   ```
   Cambia `app/package.json`, `app/package-lock.json`, `worker/pyproject.toml`, `worker/shinobi_worker/__init__.py` y `worker/uv.lock` (en el worker con la forma PEP 440: `0.2.0a1`).
2. Escribe las novedades en `lanzamientos/notas/<X.Y.Z>/<versión>.md` (plantilla de la [spec 09 §3](ux/09-descarga-e-instalacion.md#3-notas-de-cada-release), con "Sin probar en esta versión"). Son **obligatorias**: con una etiqueta, el workflow falla si no existen o si conservan una línea `> Borrador`. «Qué cambió», «Todos los cambios» y «Compilación» los añade el workflow debajo.
3. Con todo en `develop`, ensaya con `gh workflow run empaquetado.yml --ref develop`: genera los instaladores sin crear la *Release* de la versión. El resumen de la ejecución muestra los instaladores, `SHA256SUMS.txt` y las notas tal como saldrán; el artefacto `publicacion-<versión>` los contiene. Con el [canal de desarrollo](#canal-de-compilaciones-de-desarrollo) configurado, además los publica allí. El usuario prueba los instaladores; si algo falla, se corrige en una rama, se integra en `develop` y se repite el ensayo.
4. Con el ensayo aprobado por el usuario, abre el PR de `develop` a `main` y fusiónalo. La etiqueta tiene que apuntar a un commit contenido en `main`; si no, el workflow falla sin construir.
5. Crea y sube la etiqueta anotada sobre ese commit:
   ```sh
   git switch main && git pull
   git tag -a v0.2.0-alpha.1 -m "Shinobi Karaoke 0.2.0-alpha.1"
   git push origin v0.2.0-alpha.1
   ```
6. Sigue la ejecución (`gh run watch`). Si todo pasa, aparece la *Release* con los 4 instaladores, `SHA256SUMS.txt`, las notas y los archivos de código fuente. Si falla antes de `publicar`, no se ha publicado nada: corrige, sube la siguiente versión y etiqueta de nuevo (no muevas la etiqueta si ya hay *Release*).

7. Justo después de publicar `vX.Y.Z-pre.N`, sube `develop` a la siguiente previa (`-pre.N+1`) con `npm run version:subir` y abre un PR propio hacia `develop` ([ADR 0020](adr/0020-publicacion-en-github-releases-y-politica-de-versiones.md), fase 10 §2). Así ninguna compilación de desarrollo lleva el número de una versión ya publicada.

### Canal de compilaciones de desarrollo
Cada compilación de `develop` se publica como una *Release* en `Gomonsoft/shinobi-karaoke-builds`, un repositorio público aparte, para que las *Releases* de este repositorio sean solo versiones y su «Latest» siga siendo la última versión. Es el mismo `empaquetado.yml`: construye y prueba los instaladores y, si el canal está configurado, publica con el título `<versión>-<N>` y la etiqueta `build-<SHA de 40>` ([ADR 0020](adr/0020-publicacion-en-github-releases-y-politica-de-versiones.md), fase 10 §1 y §4; [spec 09 §3b](ux/09-descarga-e-instalacion.md#3b-canal-de-compilaciones-de-desarrollo-fase-10)).

- **Cuándo.** Cada noche (04:23 UTC) sobre la cabeza de `develop`, solo si ese commit aún no tiene su compilación. Sin canal configurado o sin cambios, la ejecución termina en verde tras `comprobar-version` y el resumen dice por qué. `schedule` solo corre desde el archivo de `main` y se desactiva tras 60 días sin actividad en el repositorio (se reactiva en la pestaña Actions).
- **A mano.** `gh workflow run empaquetado.yml --ref develop` construye y, con el canal configurado, publica. Contra otra rama (`--ref alpha-2`) hace un ensayo: construye, prueba y sube el artefacto `compilacion-<versión>-<N>` sin publicar. El archivo tiene que estar en `main`.
- **Misma app.** Una compilación se instala en lugar de la versión publicada y usa la misma carpeta de datos (provisional, [0143](preguntas/0143-canal-de-desarrollo-configuracion-y-carpeta-de-datos.md)); el cuerpo de cada compilación pide copiar la carpeta `biblioteca` antes.
- **Pasos del usuario para activarlo** (hasta entonces no se publica nada):
  1. Crea el repositorio **público** `Gomonsoft/shinobi-karaoke-builds` con un commit inicial cuyo README sea [`versiones/0.2.0/compilaciones-README.md`](versiones/0.2.0/compilaciones-README.md). Opcional: *immutable releases*.
  2. Crea un token *fine-grained*: propietario `Gomonsoft`, acceso solo a `shinobi-karaoke-builds`, permiso **Contents: Read and write**, caducidad de un año como máximo. Si la organización pide aprobación, apruébalo.
  3. En este repositorio (Settings → Secrets and variables → Actions) crea el secreto `COMPILACIONES_TOKEN` con el token y la variable `COMPILACIONES_REPO` = `Gomonsoft/shinobi-karaoke-builds`.
  4. Protege `develop` contra *force push* y borrado: cada compilación enlaza al commit de su código fuente (GPL).
- **Si falla.** Un token caducado o sin permiso hace **fallar** `publicar-desarrollo` (a propósito, para que se vea). Renuévalo antes de que caduque. Si una ejecución publica y otra se adelantó, la segunda avisa y termina en verde.

### Ajustes del repositorio (los hace el usuario)
- Variable `PUBLICACION_BORRADOR` (Settings → Secrets and variables → Actions → Variables): con `true`, la *Release* se queda en borrador hasta publicarla a mano. Sin la variable, se publica sola ([0140](preguntas/0140-publicar-las-alfas-como-pre-release-publica.md)).
- Variable `COMPILACIONES_REPO` y secreto `COMPILACIONES_TOKEN` (mismo sitio): activan el canal de compilaciones de desarrollo. El secreto solo lo lee el trabajo `publicar-desarrollo`, que no hace `checkout` ni ejecuta código del repositorio. Pasos en [Canal de compilaciones de desarrollo](#canal-de-compilaciones-de-desarrollo).
- Recomendado: protección de `develop` contra *force push* y borrado (Settings → Rules → Rulesets).
- Recomendado: *immutable releases* (Settings → General → Releases) y una regla de etiquetas `v*` que solo permita a administradores crearlas, moverlas o borrarlas (Settings → Rules → Rulesets).

### Sin firma de código
Los instaladores no llevan firma comercial ([0001](preguntas/0001-firma-de-codigo-instaladores.md), ADR 0012): Windows muestra SmartScreen y no permite instalar con el Control inteligente de aplicaciones activo ([0044](preguntas/0044-control-inteligente-de-aplicaciones-en-windows.md)); macOS muestra el aviso de Gatekeeper para el DMG con firma *ad hoc*; el AppImage puede arrancar sin el sandbox del sistema en Ubuntu ≥ 24.04 ([0045](preguntas/0045-appimage-sin-sandbox-en-ubuntu.md)). La cabecera de las notas remite a `INSTALAR.md` ([spec 09](ux/09-descarga-e-instalacion.md)).
