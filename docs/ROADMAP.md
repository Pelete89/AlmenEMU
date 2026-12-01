# Roadmap hacia v1.0

> **Versión del documento:** 1.0
> **Fecha:** 2026-12-01
> **Estado:** **ACTIVO — Fase A cerrada, Fase B pendiente.**
> **Alcance:** secuencia ejecutable desde el estado actual (`main`, tras la Fase A) hasta
> v1.0. Fusiona tres fuentes: el backlog de [`PLAN.md`](PLAN.md) (M0–M7 y los IDs `V-`, `C-`,
> `I-`, `U-`, `D-`, `P-`, `Q-`, `L-`), las cinco fases de
> [`REMEDIATION.md`](REMEDIATION.md) (`F1`–`F5`) y los catorce hallazgos de la revisión de
> código de 2026-11-30 (`R-01`…`R-14`, en el anexo A).
> **No sustituye** a `PLAN.md`: los IDs, los gates de release (§8.1) y la Definition of Done
> (§8.2) siguen ahí. Este documento dice **en qué orden** se hacen las cosas y **qué hay que
> decidir** antes de hacerlas.

---

## 0. Cómo leer este documento

- **Fase A…G** — orden de ejecución. Cada fase tiene entregables, IDs cubiertos, criterio de
  salida y una forma de verificarla **en esta máquina** o una lista explícita de lo que
  necesita hardware externo.
- `F2`, `C-11`, `R-03`… — misma convención que los documentos de origen. Un trabajo puede
  aparecer con tres identificadores; es el mismo trabajo.
- Esfuerzos en días-persona, indicativos, en la misma unidad que `PLAN.md`.
- Regla heredada de `REMEDIATION.md`: ningún formato de fichero cambia sin número de versión
  y sin migración, y toda escritura de datos de usuario usa el helper de escritura atómica.

---

## 1. Estado verificado (2026-12-01)

Comandos ejecutados, no asumidos:

| Comprobación | Resultado |
|---|---|
| `cmake --preset linux && cmake --build --preset linux --parallel` | correcta, sin avisos con `-DALMENEMU_WERROR=ON` |
| `ctest --test-dir build-linux` | 2/2 tests, 0 fallos |
| `./build-linux/almenemu_tests ./build-linux/fake_libretro.so` | **152** comprobaciones, 0 fallos |
| `./build-linux/almenemu_video_tests` | **54** comprobaciones, 0 fallos |
| `cmake --preset linux-asan` + `ctest` con `ASAN_OPTIONS`/`UBSAN_OPTIONS` | 2/2, sin informes de ASan/UBSan |
| `cmake --preset windows` en Linux | rechazado por `condition` (antes reutilizaba un cache de Windows) |

`docs/REMEDIATION.md` se escribió sobre `d847cf3`, donde `cmake --preset linux` **fallaba**.
Esa fase (`F1`) ya está hecha, así que el resto de fases parte de una base que compila y se
prueba igual en local y en la CI.

---

## 2. Mapa de fases

| Fase | Qué resuelve | IDs cubiertos | Depende de | Verificable aquí |
|---|---|---|---|---|
| **A** — Endurecimiento del host | Un core cargado con `dlopen()` es entrada no confiable; presets rotos; el audio no era medible | `F1`, `R-01`–`R-05`, `R-09`, `R-11`, `R-13` | — | sí |
| **B** — Fundamentos de datos y sincronía | Savestate sin atomicidad ni versión, host acoplado a claves de Azahar, descartes de audio sin política, `Application.cpp` de 1423 líneas | `F2`, `F5`, `F3`, `M2.5`, `C-11`, `C-10`, `V-11`, `V-08`, `Q-12`, `R-06`–`R-08`, `R-10`, `R-14` | A | sí (salvo la matriz manual de GPU) |
| **C** — Persistencia de configuración | Solo sobrevive `recent.txt`; opciones, vídeo, audio e input se pierden al cerrar | `F4`, `D-01`, `D-02`, `D-03`, `D-04`, `D-06`, `C-03`, `C-04`, `Q-08` | B (helper atómico) + **ADR-01** | sí |
| **D** — Input completo y UX | Sin pantalla táctil real, sin remapeo ni perfiles, CLI silencioso, sin onboarding | `I-01`, `I-02`, `I-03`, `I-07`, `I-08`, `U-04`, `U-05`, `U-07`, `R-04`, `R-12` | B (perfil de core) | en parte: la entrada táctil se valida con el core simulado; la sensación táctil, no |
| **E** — macOS: Vulkan/MoltenVK y distribución | Azahar en macOS no tiene OpenGL 4.3; sin `.app` firmado ni notarizado | `M3`, `V-03`, `P-03`, `P-04`, `P-09`, `P-12` | A | **no**: requiere Mac físico/Apple Silicon, Metal y cuenta de desarrollador |
| **F** — Biblioteca y empaquetado | Sin biblioteca, carátulas ni artefactos instalables | `U-01`–`U-03`, `P-01`, `P-02`, `P-05`, `P-08`, `P-11`, `M5`, `M6` | C | en parte: AppImage/Flatpak sí; MSI, DMG y notarización no |
| **G** — Calidad y v1.0 | Matriz de compatibilidad, presupuestos de rendimiento, documentación y GPL | `M7`, `Q-04`, `Q-05`, `Q-09`, `Q-12`, `L-01`–`L-07` | B–F | en parte |

Secuencia: **A → B → C → D**, con **E** en paralelo en cuanto exista hardware Mac, **F** detrás
de C y **G** cerrando. `PLAN.md` §6 mantiene las dependencias entre hitos.

---

## 3. Fase A — Endurecimiento del host · **cerrada 2026-12-01**

### 3.1 Qué entró

- `SET_HW_RENDER` se rechaza cuando el frontend tiene el hardware deshabilitado (`--software`).
  Antes la opción solo se filtraba por `GET_PREFERRED_HW_RENDER` y `citra_graphics_api`, así que
  un core que pidiera OpenGL de forma incondicional conseguía un contexto hardware no deseado
  (`R-01`).
- `RunFrame()` ya no salta `retro_run()` cuando el `context_reset` diferido falla, y solo busca
  el aviso de recrecido si hay un core con render hardware activo. Con el aviso pendiente y un
  backend que lo conserva, el bucle del core quedaba congelado el resto de la sesión (`R-02`).
- Un aviso de FBO recrecido ya no sobrevive a `DestroyHardwareContext()` (`R-02`).
- `HandleEnvironment` valida los payloads `NULL` antes de desreferenciarlos, con las
  excepciones que el API documenta (`GET_VARIABLE` como sonda de soporte, `SHUTDOWN`). ASan
  lo confirmaba con un `SEGV` al cargar un core malformado (`R-03`).
- `GET_VARIABLE` con `key == nullptr` ya no escribe a través de un puntero nulo;
  `SET_VARIABLES` con payload nulo ya no borra las opciones (eso solo lo indican
  `SET_CORE_OPTIONS` y `SET_CORE_OPTIONS_V2`) (`R-03`).
- `Initialize()` reinicia el estado del core (`pixel_format_`, `av_info_`, `target_fps_`,
  `system_info_`, botones, analógicos y opciones): al recargar un core se heredaba el formato
  de píxel y la resolución de la sesión anterior (`R-05`).
- El frontend deja de forzar `citra_enable_mouse_touchscreen=enabled`. Sin
  `RETRO_DEVICE_POINTER` entregado, activar la pantalla táctil del core solo hacía que
  preguntase por un dispositivo que siempre devuelve 0. La eliminación real del acoplamiento va
  en `F5`/`R-04` (`R-04`, mitigación parcial).
- Métricas de audio en `LibretroHost`: muestras encoladas, descartadas, errores de `SDL_PutAudioStreamData`
  y bytes en cola, visibles con `ALMENEMU_LOG_AUDIO=1` y en el panel "Estado". Sin estos
  contadores no hay forma de medir el presupuesto `< 1 underrun/min` de `PLAN.md` §9.4, que es
  el criterio de salida de `F3`.
- Presets de CMake por plataforma (`build-windows/`, `build-linux/`, `build-macos/`) con
  `condition` por SO, preset `linux-asan` idéntico al job `sanitize` y `testPresets`; opción
  `ALMENEMU_WERROR`; `ALMENEMU_VERSION` derivada de `PROJECT_VERSION`; la CI usa los presets y
  las carpetas por plataforma (`F1`, `R-09`).
- `README.md` deja de anunciar un número fijo de comprobaciones; `docs/ARCHITECTURE.md`
  describe el conversor RGBA real y los diez escenarios de `host_tests` (`R-11`, `R-13`).

### 3.2 Cuatro escenarios nuevos en `host_tests`

1. `SET_HW_RENDER` rechazado con el hardware apagado aunque el backend soporte OpenGL.
2. Un aviso de recrecido obsoleto (backend que lo conserva) no congela `retro_run()`.
3. Nueve comandos de entorno con `data == nullptr`, `GET_VARIABLE(NULL)`, una clave nula y
   `SHUTDOWN`: el proceso sigue vivo y `ShouldQuit()` pasa a `true`.
4. Un core que declara `RGB565` seguido de otro que no declara formato: el backend recibe
   `XRGB8888`, no el formato anterior.

Los tres primeros se verificaron **en negativo**: al quitar solo los arreglos de
`LibretroHost.cpp`, el escenario 1 falla en cinco aserciones y el 3 aborta con
`runtime error: store to null pointer of type 'const char *'` y `SEGV` en `HandleEnvironment`.
El escenario 2 falla con `frames: esperado 2, obtenido 1` al volver al `RunFrame` anterior.
Con los arreglos puestos, 152 + 54 comprobaciones, 0 fallos.

### 3.3 Lo que la Fase A **no** tocó

Render, Vulkan, configuración persistente, savestates, empaquetado y entrada táctil siguen
como estaban. Ningún trabajo de las Fases B–G depende de decisiones pendientes: la Fase B
puede empezar sin preguntas.

---

## 4. Fase B — Fundamentos de datos y sincronía · P0

Cuatro trabajos que comparten el mismo fichero (`src/core/LibretroHost.cpp`, ya cubierto por
tests) y el mismo criterio: **no perder datos del usuario ni mentir sobre el rendimiento**.

### 4.1 M2.5 — Despiece de `src/app/Application.cpp` (2–3 d)

No estaba en `PLAN.md`. `Application.cpp` tiene 1423 líneas y mete en una clase rutas,
ficheros de recientes, pacing de frames, atajos, diálogo de opciones y render de UI. Cada
cambio de configuración o de audio toca ese fichero, así que las Fases C y D lo pisan entero.
Extraer primero cinco piezas con tests propios:

| Pieza | Qué se lleva | IDs |
|---|---|---|
| `src/host/Paths` | rutas por plataforma, `--portable`, carpetas de datos | `D-03`, `D-02` |
| `src/host/RecentList` | `config/recent.txt`, dedupe y límites | `D-04` |
| `src/app/FramePacer` | límite de ~60 Hz y frames de core por tiempo transcurrido | `V-08`, `R-06` (el umbral OpenGL 4.3 deja de estar duplicado) |
| `src/host/AtomicFile` | escribir `tmp` + `rename`, reutilizable por savestates y configuración | base de `F2`/`F4` |
| `src/app/Hotkeys` | tabla de atajos y su conflicto con el input del juego | `I-03` |

Criterio de salida: `Application.cpp` por debajo de ~900 líneas, las cinco piezas con tests en
`almenemu_tests`, y el mismo comportamiento medido (`ALMENEMU_LOG_FPS` sigue dando 60 Hz de UI
con el core a velocidad).

### 4.2 F2 — Savestate atómico y versionado · P0 usuario (3–4 d)

`C-11`. El guardado escribe directo al destino final, sin cabecera, sin versión y sin checksum:
un corte a media escritura destruye la partida y dos cores distintos se aceptan a ciegas.
El diseño (`REMEDIATION.md` §4) define `AlmenState v1` con cabecera mágica, versión, longitud
del bloque del core y CRC32, y escritura atómica con `AtomicFile`.

Criterio de salida: un guardado interrumpido deja intacto el estado anterior; un estado de otra
versión o de otro core se rechaza con mensaje en la UI y no se intenta `retro_unserialize`.
Tests: estado truncado, cabecera inválida, `retro_serialize_size()` que cambia entre sesiones
(`R-14`), y escritura bajo ASan.

### 4.3 F5 — Perfil de core (2–3 d)

`ADR-08`, avanza `C-12`. `ConfigureGraphicsApi()` y la negociación de opciones hardcodean claves
`citra_*`; el README promete "cualquier core libretro". Un perfil declarativo por core (API
preferida, claves conocidas, dispositivos que el frontend entrega) cierra `R-04` del todo:
mientras no exista `RETRO_DEVICE_POINTER` (`I-01`), el frontend no debe activar la pantalla
táctil de ningún core.

Criterio de salida: ninguna cadena `citra_` en el host; el core simulado expone claves falsas y
los tests afirman que el frontend las trata por perfil, no por nombre.

### 4.4 F3 — Política de cola de audio y sincronía A/V (4–6 d)

`V-11`, avanza `V-08`. Hoy `QueueAudio()` descarta bloques enteros al pasar de ~500 ms y eso no
se veía: los contadores de la Fase A permiten medirlo. Falta la política (rebajar la cola con
retresado en lugar de descartar) y el reloj maestro que alinee vídeo y audio.

Criterio de salida medible: `< 1 underrun por minuto` en la matriz manual de `PLAN.md` §9.3,
con los contadores a la vista en la UI; sin descartes en un arranque normal.

### 4.5 Rellenos de la revisión que van en esta fase

- `R-07`: comprobar los retornos de `SDL_SetWindowFullscreen`, `SDL_ResumeAudioStreamDevice` y
  `SDL_GL_SetSwapInterval`; un cambio de pantalla completa o un stream reasumido que falla tiene
  que decirlo, no quedarse en negro.
- `R-08`: `scripts/fetch_core.py` no verifica checksum ni elige el miembro del ZIP por nombre
  exacto (`C-10` pide pin y hash del core).
- `R-10`: `OpenGLBackend::window_` se asigna y nunca se lee.

---

## 5. Fase C — Persistencia de configuración · P1 (6–8 d)

`F4`, `D-01`, `C-03`, `D-04`, avanza `C-04`, `I-03`, `D-02`, `D-03`, `D-06`, `Q-08`, `Q-12`.
Solo se guarda `recent.txt`: las opciones del core, el render, el volumen, los atajos y las
rutas se pierden al cerrar. Necesita el helper atómico de B y **ADR-01** (formato y
dependencia: TOML con `toml++` frente a un escritor propio sin dependencias).

Restricción de libretro que condiciona el diseño: las opciones se leen en
`GET_VARIABLE`/`GET_VARIABLE_UPDATE`, así que la configuración guardada se aplica **antes** de
`retro_load_game`, y cambiar opciones sobre la marcha exige `retro_unload_game()` +
`retro_load_game()` (`C-09`).

Criterio de salida: cerrar y abrir la app conserva opciones, render, rutas y atajos; un archivo
corrupto no impide arrancar (se respalda y se vuelve a valores por defecto, `Q-08`); una
configuración de una versión anterior migra (`Q-12`).

---

## 6. Fase D — Input completo y UX · P1 (3–4 semanas)

`I-01`, `I-02`, `I-03`, `I-07`, `I-08`, `U-04`, `U-05`, `U-07`, y cierra `R-04` y `R-12`.

- `RETRO_DEVICE_POINTER` sobre la pantalla inferior, con coordenadas correctas en los tres
  layouts de Azahar (`I-08`). Esto es lo que hace honesto ofrecer `citra_enable_mouse_touchscreen`.
- C-Stick y circle pad con deadzones (`I-02`), remapeo con perfiles (`I-03`), hotplug de mandos
  (`I-07`).
- Onboarding de primer arranque (`U-04`), ajustes completos (`U-05`), toasts y visor de logs
  (`U-07`).
- `R-12`: la CLI actual ignora en silencio una ruta inexistente o una opción mal formada; debe
  decir qué esperaba y salir con código distinto de cero.

Criterio de salida (de `PLAN.md` M4): se puede jugar, pausar, guardar/cargar y configurar mandos
sin editar archivos, y el touch funciona en homebrew.

---

## 7. Fase E — macOS: Vulkan/MoltenVK y distribución · P0 (2–4 semanas)

`M3`, `V-03`, `P-03`, `P-04`, `P-09`, `P-12`. **No es realizable en esta máquina**: pide macOS
13+ Intel y Apple Silicon, MoltenVK, firma, entitlements de JIT y notarización con cuenta de
desarrollador de Apple. El CI de macOS solo puede compilar y correr los tests sin GPU
(`PLAN.md` §9.6), así que el render hardware se valida en la matriz manual.

Antes de empezar hay que decidir si **v1.0 incluye macOS**. Si no lo incluye, `M3`/`P-03`/
`P-04`/`P-09` salen del alcance de v1.0 y pasan a v1.1, y el README debe decir que macOS está
sin soporte en vez de listar tres plataformas.

---

## 8. Fase F — Biblioteca y empaquetado · P1 (2–3 semanas)

`U-01`–`U-03`, `P-01`, `P-02`, `P-05`, `P-08`, `P-11`, hitos `M5`/`M6`. Escáner de carpetas,
grid con búsqueda y favoritos, carátulas locales sin assets con copyright, ZIP/MSI en Windows,
AppImage/Flatpak en Linux, `.app` universal en macOS (Fase E), checksums, SBOM y tarball de
fuente en cada release, release desde tag.

AppImage y Flatpak se pueden construir y probar aquí; MSI, DMG y la notarización no.

---

## 9. Fase G — Calidad y v1.0 · P1 (4–6 semanas, solapada)

`M7`, `Q-04`, `Q-05`, `Q-09`, `Q-12`, `L-01`–`L-07`: matriz de compatibilidad con homebrew y
juegos propios, benchmarks de frame time y underruns de audio, auditoría de licencias SPDX y
SBOM, guía de usuario, `SECURITY.md`/`CONTRIBUTING.md`, y la checklist GPL de `PLAN.md` §13.

Los gates de `PLAN.md` §8.1 deciden v1.0: sin bugs P0/P1 abiertos, CI verde en las plataformas
declaradas y documentación que permita compilar y usar la app sin ayuda.

---

## 10. Decisiones que bloquean

| Decisión | Bloquea desde | Opción recomendada |
|---|---|---|
| **ADR-01**: formato de configuración y dependencia | Fase C | TOML con `toml++`, pero solo si se acepta una cabecera más en el binario; si se quiere cero dependencias, un escritor propio con esquema versionado |
| **¿v1.0 incluye macOS?** | Fases E y F, y el texto del README | No: v1.0 = Windows + Linux; macOS con Vulkan/MoltenVK y notarización en v1.1. Requiere hardware Mac y cuenta de desarrollador |
| **Ventana de soporte Linux** | Fases C y F (AppImage/Flatpak) | Ubuntu 22.04+ y Fedora reciente, como en la matriz de `PLAN.md` §9.3 |
| **Cuántos cores** | Fase B (`C-08`) | Uno para v1.0 (Azahar); el perfil de core de `F5` deja la puerta abierta sin pagar el coste de un segundo core |

---

## 11. Estimación

Supuestos: una persona, dedicación completa, con acceso a Windows y Linux (verificado en esta
máquina) y **sin** acceso todavía a macOS físico.

| Fase | Días estimados |
|---|---|
| B — M2.5 + F2 + F5 + F3 | 13–18 |
| C — F4 y su migración | 6–8 |
| D — input y UX | 15–20 |
| E — macOS (si entra en v1.0) | 10–20 |
| F — biblioteca y empaquetado | 10–15 |
| G — calidad y cierre | 20–30 (solapada con el resto) |

**Total honesto: 18–23 semanas** de una persona a tiempo completo con macOS incluido, y
**15–18 semanas** si macOS se mueve a v1.1. `PLAN.md` anunciaba rangos por hito que suman
menos porque no contemplaban ni `M2.5` ni la revisión de código; este número sí.

---

## 12. Riesgos

- **`Application.cpp` como punto de encuentro.** Si la Fase B no termina el despiece, las
  Fases C y D se pisan y cada arreglo multiplica el fichero. Es el riesgo de calendario real.
- **La sincronía A/V no se puede verificar sin juego real.** Los contadores de la Fase A dan
  el número; la percepción sigue necesitando la matriz manual.
- **macOS es un muro duro.** Sin hardware y sin cuenta de desarrollador, la Fase E no empieza;
  declararla dentro de v1.0 sin ese acceso hace el plan falso desde el principio.
- **Cores de terceros sin firmar.** `fetch_core.py` descarga y ejecuta un binario con
  `dlopen()`. Hasta `C-10` (pin y hash) la superficie de ataque sigue abierta; la Fase A cerró
  la parte de memoria, no la de procedencia.
- **Presupuesto de rendimiento sin medir.** El límite de `< 1 underrun/min` y el de RAM no se
  han medido nunca en un juego comercial; la Fase G puede abrir bugs P1 tarde.

---

## Anexo A — Hallazgos de la revisión de 2026-11-30

| ID | Hallazgo | Estado |
|---|---|---|
| `R-01` | `--software` no se acataba dentro de `SET_HW_RENDER` | **cerrado** (Fase A) |
| `R-02` | El `context_reset` diferido podía congelar `retro_run()`; el aviso sobrevivía a `DestroyHardwareContext()` | **cerrado** (Fase A) |
| `R-03` | Payloads `NULL` de un core sin validar en `HandleEnvironment` (`SEGV` con ASan) | **cerrado** (Fase A) |
| `R-04` | `citra_enable_mouse_touchscreen` forzado a `enabled` sin entregar `RETRO_DEVICE_POINTER`; `SET_CONTROLLER_INFO` se acepta e ignora | mitigado (Fase A) / **abierto** en `F5` + `I-01` |
| `R-05` | `pixel_format_`, `av_info_`, `target_fps_` y `system_info_` no se reiniciaban al recargar un core | **cerrado** (Fase A) |
| `R-06` | El umbral OpenGL ≥ 4.3 está duplicado en `Application.cpp` y `OpenGLBackend.cpp` | abierto (B, M2.5) |
| `R-07` | Retornos de SDL ignorados en pantalla completa, reasumir el stream de audio y `SDL_GL_SetSwapInterval` | abierto (B) |
| `R-08` | `fetch_core.py` sin checksum ni firma; el miembro del ZIP se elige con `endswith(ext)` | abierto (B, `C-10`) |
| `R-09` | Sin `CMAKE_BUILD_TYPE` por defecto ni `-Werror` | **cerrado** (presets + `ALMENEMU_WERROR`) |
| `R-10` | `OpenGLBackend::window_` se asigna y nunca se lee | abierto (B) |
| `R-11` | `ARCHITECTURE.md` describía la conversión a `0xAARRGGBB` y cinco tests | **cerrado** (Fase A) |
| `R-12` | La CLI traga en silencio rutas inexistentes y opciones mal formadas | abierto (D) |
| `R-13` | `README.md` fijaba "166 comprobaciones" | **cerrado** (Fase A) |
| `R-14` | Huecos de tests: `SHUTDOWN`, `LoadGame` fallando tras aceptar hardware, `retro_serialize_size()` cambiante | en parte (Fase A); resto en B con `F2` |

---

## Anexo B — Cómo verificar cada fase

```bash
# Lo que debe seguir verde en todas las fases (Linux, aquí)
cmake --preset linux -DALMENEMU_BUILD_TESTS=ON -DALMENEMU_WERROR=ON
cmake --build --preset linux --parallel
ctest --test-dir build-linux --output-on-failure

cmake --preset linux-asan -DALMENEMU_BUILD_TESTS=ON -DALMENEMU_WERROR=ON
cmake --build --preset linux-asan --parallel
ASAN_OPTIONS=detect_leaks=1:halt_on_error=1:abort_on_error=1 \
  UBSAN_OPTIONS=print_stacktrace=1:halt_on_error=1 \
  ctest --test-dir build-asan --output-on-failure
```

- **B**: un savestate cortado a la mitad deja el anterior intacto; `ALMENEMU_LOG_AUDIO=1`
  muestra descartes y hay que poder enseñar el número antes y después de `F3`.
- **C**: borrar el binario y volver a arrancar conserva opciones; corromper el archivo de
  configuración no impide el arranque.
- **D**: homebrew que use touch responde en la pantalla inferior en los tres layouts.
- **E/F**: matriz manual de `PLAN.md` §9.3 y artefactos instalables; aquí solo AppImage/Flatpak.
- **G**: gates de `PLAN.md` §8.1 sobre la lista de plataformas finalmente declarada.

---

## Anexo C — Registro de revisiones

| Revisión | Fecha | Cambio |
|---|---|---|
| 1.0 | 2026-12-01 | Documento creado: fusiona el backlog de `PLAN.md`, las fases `F1`–`F5` de `REMEDIATION.md` y los hallazgos `R-01`–`R-14` de la revisión de 2026-11-30. Fase A cerrada con evidencia. Se añade `M2.5` (despiece de `Application.cpp`), que no estaba en `PLAN.md`, y se rebaja la estimación global a 18–23 semanas por esa tarea extra y por la revisión. |
