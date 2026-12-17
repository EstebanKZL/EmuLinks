# EmuLinks — pendientes

Lo que conviene hacer después, ordenado por impacto. Lo ya hecho está en
[CHANGELOG.md](CHANGELOG.md). Antes de empezar algo, marcalo en curso con tu
nombre; al terminarlo, sacalo de acá y anotalo en el CHANGELOG.

## Riesgos de datos (prioridad alta)

- [ ] **Juegos con partidas junto a la ROM** (melonDS, mGBA, Snes9x, Mesen…):
  el detector avisa, pero EmuLinks no las protege. Idea: opción "carpeta de
  ROMs" por emulador y copiar solo `*.sav/*.srm` a `_archivos/saves`.
- [ ] **Instalaciones duplicadas** (un disco de respaldo con la misma
  estructura que otro): ya se ven separadas por unidad; falta destildar sola la
  copia ("misma estructura que X") para no crear dos carpetas compartidas.
- [ ] **Ordenar backups viejos**: mover los `<carpeta>_backup_*.zip` sueltos
  dentro de las carpetas de los emuladores a `Backup-EmuLinks`.
- [ ] **Versionado de `_archivos`**: hoy la copia se pisa con la versión más
  nueva; si el emulador corrompe `settings.ini`, la copia buena se pierde.
  Guardar las últimas N versiones con fecha.
- [ ] **Restaurar `_archivos`** desde la UI (hoy hay que copiar a mano).
- [ ] **Comprobar espacio libre** antes de migrar/zipear (`shutil.disk_usage`);
  `dev_hdd0` o `ux0` pueden pesar decenas de GB.
- [ ] **Emulador abierto durante la sincronización**: detectar el proceso
  (`tasklist`/`psutil`) y frenar, para no mover carpetas en uso.
- [ ] **Verificación post-migración**: comparar cantidad y tamaño de archivos
  (o hash) entre origen y compartida antes de borrar el original.
- [ ] Linux: los forks de yuzu guardan la config aparte en `~/.config/<emu>`;
  hoy solo se detecta la carpeta de datos.
- [ ] **Fritchii**: usa la misma carpeta que Eden (`%APPDATA%\eden`) y el mismo
  `lichii.exe` que Lichii, así que hoy no se distingue. Si alguna versión pasa
  a usar su propia carpeta, agregarlo como emulador aparte.

## Funcionalidades nuevas (valor alto)

- [ ] **Modo "solo respaldo"** (sin enlaces): snapshot programado de todas las
  carpetas a un ZIP con fecha, para quien no quiere junctions.
- [ ] **Programador**: sincronizar/respaldar al iniciar sesión o cada X horas
  (Programador de tareas de Windows / systemd timer), con CLI `--sync --quiet`.
- [ ] **CLI** (`python -m emulinks detect|status|sync --json`): habilita
  automatización y pruebas sin GUI.
- [ ] **Exportar / importar perfil**: un `.emulinks.json` con rutas relativas a
  la carpeta compartida para replicar todo en otra PC en un clic.
- [ ] **Nube/NAS**: validar que la compartida esté en OneDrive/Dropbox/Syncthing
  y advertir de conflictos (`* (1).sav`, `.sync-conflict`).
- [ ] **Explorador de partidas por juego**: leer `nand/user/save`, `memcards`,
  `dev_hdd0/home/*/savedata` y mostrar título, fecha y tamaño.
- [ ] **Logros**: mostrar trofeos de RPCS3/Vita3K, tiempo de juego de los forks
  de yuzu, y usuario de RetroAchievements configurado en cada emulador.
- [ ] **Base de emuladores en JSON externo** (`emulators.json`) actualizable sin
  recompilar el .exe, con la versión de la base visible en "Acerca de".

## Interfaz

- [ ] Badges por estado dentro de la tabla (hoy: punto de color + texto).
- [ ] Panel de detalle al seleccionar un emulador: rutas, tamaño por carpeta,
  último backup, botón "Abrir carpeta".
- [ ] Filtro/búsqueda en la tabla de estado y botón "Reparar todo lo dañado".
- [ ] Barra de progreso por carpeta (no solo por emulador) con MB copiados.
- [ ] Bajar el mínimo de 1280×720 o hacer el panel izquierdo colapsable para
  notebooks con escalado al 150 %.

## Código y publicación

- [ ] `ui/main_window.py` (~800 líneas) se puede seguir partiendo: una clase
  por tarjeta (carpeta compartida, emuladores, estado).
- [ ] Firmar los ejecutables (code-signing) para que Windows no muestre
  "Editor desconocido".
