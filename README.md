# EmuLinks

Junta las partidas, BIOS, logros y configuraciones de tus emuladores en una
**carpeta compartida** y deja en el lugar original un enlace (junction en
Windows, symlink en Linux). Al reinstalar un emulador o cambiar de PC, apuntás a
esa carpeta y no se pierde nada. **Lo más importante: no perder nunca partidas,
logros ni configuración.**

Windows 7 a 11 (32 y 64 bits) y Linux · español e inglés · tema oscuro y claro.

## Instalar y abrir

**Para usarlo:** bajar el instalador o el portable de
[Releases](https://github.com/EstebanKZL/EmuLinks/releases). No hace falta
instalar Python ni nada más. Cuál elegir y cómo instalar: [Install.md](Install.md).

**Para desarrollar** (Python 3.10 o más nuevo):

```bash
python -m venv .venv
.venv\Scripts\activate              # en Linux: source .venv/bin/activate
pip install -r requirements.txt -r requirements/dev.txt
python main.py                      # o: python -m emulinks
```

Para la línea Windows 7/8 y 32 bits: Python 3.8 + `requirements/legacy.txt` (PySide2).

## Cómo se usa

1. Elegir la **carpeta compartida** (donde van a vivir los datos reales).
2. **Autodetectar** (Ctrl+D) los emuladores instalados y portables.
3. **Verificar estado** (F5) para ver qué falta enlazar.
4. **Sincronizar** (Ctrl+E): mueve los datos a la compartida y deja el enlace.

| Parte de la ventana | Para qué sirve |
|---|---|
| Carpeta compartida | Dónde quedan los datos; **Abrir** la muestra en el explorador |
| Emuladores | Lista con Añadir, Editar, Eliminar y **Autodetectar** |
| Opciones | Backup antes de enlazar, zip, cuántos backups guardar, modo simulación |
| Estado | Tabla con cada carpeta y archivo, y los botones para sincronizar |
| Actividad | Registro de lo que se movió, enlazó o falló |
| Configuración (Ctrl+,) | Tema, idioma, registros y carpetas extra de búsqueda |

El detalle de cada pantalla, opción y estado está en [Usage.md](Usage.md).

## Qué hay en cada carpeta

```
main.py                 punto de entrada (python main.py)
VERSION                 la versión, en un solo lugar
emulinks/               el código de la app
  core/                 lógica sin interfaz: config, enlaces, backups, detección
  core/emulators_db.py  la base de emuladores conocidos
  ui/                   la interfaz (ventana, diálogos, tema, íconos)
  locales/              los textos en español e inglés
  assets/               el ícono de la ventana
assets/                 ícono maestro (icon.svg) y sus versiones .ico y .png
scripts/                build.py (arma los ejecutables) y make_icons.py
packaging/              instalador de Windows (windows/) y AppImage (linux/)
requirements.txt        dependencias para usar la app
requirements/           dependencias para compilar, desarrollar y para Windows 7
tests/                  las pruebas
licenses/               licencias de terceros (ver THIRD-PARTY.md)
.github/workflows/      la compilación y publicación en GitHub
```

**No se suben** (están en `.gitignore`): `build/` y `dist/` (salen de compilar),
`.venv/` y `__pycache__/` (se regeneran), tu `config.json` y los backups (son
tus datos), los logs, y las notas de trabajo de asistentes de IA (`CLAUDE.md`).

## Comandos

```bash
python -m pytest -q tests          # pruebas (también corren en GitHub)
python main.py                     # abrir la app
pip install -r requirements.txt -r requirements/build.txt
python scripts/build.py            # arma los ejecutables (ver abajo)
python scripts/make_icons.py       # regenerar los íconos si cambiás assets/icon.svg
```

## Ejecutables

Se compilan con **Nuitka**: el código va como binario, sin `.py` ni `.pyc`
legibles, y no hace falta instalar nada para usarlos.

| Archivo | Para |
|---|---|
| `EmuLinks-<versión>-win-x64-setup.exe` / `-portable.zip` | Windows 10/11, 64 bits |
| `EmuLinks-<versión>-win7-x64-setup.exe` / `-portable.zip` | Windows 7 a 11, 64 bits |
| `EmuLinks-<versión>-win7-x86-setup.exe` / `-portable.zip` | Windows 7 a 11, 32 bits |
| `EmuLinks-<versión>-linux-x86_64.AppImage` / `-linux-i686.AppImage` | Linux 64 / 32 bits |

- **Dónde quedan:** todos juntos en `dist/ejecutables_v<versión>/` (por ejemplo
  `dist/ejecutables_v6.7.0/`), con un `SHA256SUMS.txt` que tiene el código de
  cada uno para comprobar que no cambiaron. Dejá solo la carpeta de la versión
  actual; `build.py` avisa si quedaron de otras.
- **Cómo se arman:** GitHub arma **todos** en cada cambio y, al publicar una
  versión, los sube al Release. A mano, `python scripts/build.py` arma el de
  la PC donde corre: con Python 3.12 de 64 bits sale `win-x64`; con Python 3.8
  (32 o 64 bits) y `requirements/legacy.txt`, los `win7`. El instalador
  necesita Inno Setup 6.
- **Nunca van a git** (`dist/` está en `.gitignore`): se publican como archivos
  del Release de su versión.

## Publicar una versión

1. Anotar los cambios en [CHANGELOG.md](CHANGELOG.md), bajo el número nuevo.
2. Cambiar el número en `VERSION` (formato `MAYOR.MENOR.PARCHE`).
3. Commit y push a `main`; esperar que GitHub compile y pruebe todo en verde.
4. Crear y subir la etiqueta: `git tag v<versión>` y `git push origin v<versión>`.
5. GitHub compila los ejecutables, prueba que cada uno arranque y publica el
   Release con los archivos, `SHA256SUMS.txt` y las notas del CHANGELOG.
6. Para tener la copia local en `dist/ejecutables_v<versión>/`:
   `gh release download v<versión> -D dist/ejecutables_v<versión>`.

## Colaborar

- Una rama por tarea (`feat/…`, `fix/…`) y Pull Request contra `main`.
- Que pasen las pruebas; si cambiás algo visible, agregá o ajustá una.
- Windows 7/8 y los 32 bits usan **Python 3.8** y PySide2: nada de sintaxis o
  funciones de Python más nuevas. Chequeo: `vermin -t=3.8- --violations emulinks`.
- Todo texto de la interfaz sale de `tr("clave")`, con la clave en
  `locales/es.py` **y** `locales/en.py`. Colores de `THEME`, espaciados de `SP`
  y ayuda (`set_help`) en cada control.
- Para sumar un emulador: `emulinks/core/emulators_db.py`, con rutas genéricas
  (`{APPDATA}`, `{XDG_DATA}`…), nunca rutas de tu PC.
- Mensajes de commit neutros, en presente ("Agrega…", "Corrige…").
- Comentarios y textos en español rioplatense ("tildá", "revisalo").

**Reglas de datos que no se negocian** (todo cambio que toque enlaces, backups o
borrado tiene que respetarlas):

1. Antes de borrar una carpeta se llama a `assert_safe_to_remove()`: nunca se
   toca la carpeta compartida ni algo que la contenga.
2. En Windows `Path.is_symlink()` no ve los junctions: usar `is_link_like()`, y
   para quitar un enlace `remove_link()`, nunca `rmtree`.
3. Backup **antes** de reemplazar una carpeta por un enlace; si el backup falla,
   la carpeta no se toca.
4. El modo simulación no toca el disco.
5. La detección solo **agrega** a la config, nunca quita.
6. Un enlace que apunta fuera de una carpeta compartida de EmuLinks no se sigue
   ni se mueve.

Las pruebas usan carpetas temporales: **nunca** pruebes la sincronización sobre
tus emuladores reales ni sobre tu `config.json`. Detectar y verificar estado son
de solo lectura y se pueden correr sobre la PC real.

## Seguridad y privacidad

- Nunca se suben claves, tokens, contraseñas ni archivos `.env`; tampoco tu
  `config.json`, rutas de tu PC, nombres de equipos, correos personales ni
  capturas con datos reales. Para ejemplos, rutas genéricas.
- GitHub revisa cada cambio buscando secretos (gitleaks). Antes de cada commit:
  `pre-commit install` (una vez) y revisar `git status`.
- Para reportar un problema de seguridad: [SECURITY.md](SECURITY.md).

## Licencia

[GPL-3.0](LICENSE): podés usarlo, estudiarlo y modificarlo; si distribuís una
versión modificada, va con el código y la misma licencia. Al aportar código
aceptás que se distribuya así. Componentes de terceros:
[THIRD-PARTY.md](THIRD-PARTY.md). Cambios por versión: [CHANGELOG.md](CHANGELOG.md).
Lo que falta hacer: [ROADMAP.md](ROADMAP.md).
