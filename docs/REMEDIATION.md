# Plan de remediación por fases (F1–F5)

> **Versión del documento:** 1.1
> **Fecha:** 2026-11-25 (actualizado 2026-12-01)
> **Estado:** **F1 completada el 2026-12-01; F2–F5 pendientes.** La sección F1 describe trabajo
> ya hecho en `main`; el resto del documento sigue siendo un plan. La tabla de la sección 0 es
> la evidencia tal como se recogió el 2026-11-25 y ya no refleja el estado de los presets.
> **Alcance:** las cinco prioridades detectadas en la auditoría del 2026-11-25 sobre `main`
> (`d847cf3`).
> **Documentos relacionados:** [`ROADMAP.md`](ROADMAP.md) (orden de ejecución hasta v1.0),
> [`PLAN.md`](PLAN.md) (backlog, hitos, gates),
> [`ARCHITECTURE.md`](ARCHITECTURE.md), [`../CHANGELOG.md`](../CHANGELOG.md).
> **No modifica** el plan maestro: enlaza los IDs existentes (`C-11`, `V-11`, `D-01`, `C-03`,
> `C-04`, `C-10`, `I-03`, `D-02`, `D-03`, `D-04`, `D-06`, `P-05`, `Q-08`, `Q-09`, `Q-12`,
> `ADR-01`, `ADR-02`, `ADR-08`, `ADR-10`).

---

## 0. Contexto y evidencia verificada

Estado del repo en el momento del análisis, con comandos ejecutados (no asumidos):

| Comprobación | Resultado |
|---|---|
| `ctest --test-dir build-linux` | 2/2 tests, 0 fallos |
| `./build-linux/almenemu_tests ./build-linux/fake_libretro.so` | 112 comprobaciones, 0 fallos |
| `./build-linux/almenemu_video_tests` | 54 comprobaciones, 0 fallos |
| `cmake --build --preset linux` | **FALLA** (ver F1) |
| Árbol de trabajo | limpio, `main` = `origin/main` = `d847cf3` |

Los 166 checks que anuncia `README.md` son exactos. La documentación describe el estado real
del repositorio; las cinco fases de este documento son sobre **riesgos de producto**, no sobre
documentación desactualizada.

El proyecto es pequeño (4.907 líneas en `src/` + `tests/`), está bien estratificado
(`LibretroCore` → `LibretroHost` → `VideoBackend` → `OpenGLBackend`, con `src/video/PixelConversion`
como lógica pura testeable sin GPU) y el ciclo de vida de GPU está resuelto con criterio
(`context_destroy` antes de `retro_unload_game()`, FBO *grow-only* con `context_reset` diferido
entre frames). Eso importa para este plan: **las fases F2, F3 y F5 tocan el mismo fichero
(`src/core/LibretroHost.cpp`) que ya está cubierto por tests**, así que cada fase entra con red.

---

## 1. Convenciones de este documento

- **F1…F5** — las cinco fases. **F1.1, F1.2…** — subfases ordenadas dentro de cada fase.
- Cada subfase lleva: **tarea → criterio de aceptación → esfuerzo**.
- Esfuerzos en días-persona, **indicativos**, en la misma unidad que `PLAN.md`.
- **DoD de fase** = la Definition of Done de `PLAN.md` §8.2 **más** lo que añada la fase.
- Ninguna fase toca render Vulkan/MoltenVK (M3), biblioteca (M5) ni empaquetado (M6).
- Regla transversal: **ningún formato de fichero se cambia sin número de versión y sin
  migración** (afecta a F2 y F4).
- Regla transversal: toda escritura de datos de usuario usa un **helper de escritura atómica**
  compartido (lo crea F2, lo reutiliza F4).

### 1.1 Mapa con el backlog de `PLAN.md`

| Fase | Brecha | IDs de `PLAN.md` que cierra o avanza |
|---|---|---|
| F1 | Presets CMake inservibles en local | — (higiene de build, sin ID) |
| F2 | Savestate sin atomicidad ni versión | **C-11**, avanza **C-05**, **Q-12** |
| F3 | Audio con descartes silenciosos, sin sincronía A/V | **V-11**, avanza **V-08** |
| F4 | Sin persistencia de configuración | **D-01**, **C-03**, **D-04**, avanza **C-04**, **I-03**, **D-02**, **D-03**, **Q-08**, **Q-12** |
| F5 | Host acoplado a claves de opciones de Azahar | **ADR-08**, avanza **C-12** |

---

## 2. Resumen ejecutivo

| Fase | Problema en una línea | Prioridad | Esfuerzo | Depende de | Riesgo si se salta |
|---|---|---|---|---|---|
| **F1** | `cmake --preset linux` falla: los 3 presets comparten `binaryDir` y `build/` guarda un cache de Windows | P0 (dev) | 0,5–1 d | nada | El comando documentado no funciona; cada clon nuevo en Linux/macOS tropieza igual |
| **F2** | El savestate se escribe directo al destino final, sin cabecera, sin versión, sin checksum | **P0 (usuario)** | 3–4 d | nada | **Pérdida de datos del usuario** con cada guardado interrumpido; estados incompatibles se aceptan a ciegas |
| **F3** | El audio se descarta en bloque al pasar de ~500 ms y no hay reloj maestro | P1 | 4–6 d | nada | Desincronía A/V acumulativa y cortes audibles; es lo primero que se nota en un juego real |
| **F4** | Solo se persiste `recent.txt`; opciones, vídeo, audio e input se pierden al cerrar | P1 | 6–8 d | helper de F2; decisión **ADR-01** | La app no es de uso diario; cada sesión reconfigura todo |
| **F5** | `ConfigureGraphicsApi()` hardcodea `citra_*`; el README promete "cualquier core libretro" | P2 | 2–3 d | nada | Promesa de producto falsa; el código crece con claves de un solo core |

**Secuencia recomendada:** `F1 → F2 → F3 → F5 → F4`.

F4 va la última porque necesita el helper de escritura atómica de F2 y una decisión de
dependencia (ADR-01). F5 va antes que F4 porque toca la capa de opciones que F4 persiste:
mejor persistir un modelo ya desacoplado que persistir claves `citra_*`.

---

## 3. F1 — Presets de CMake por plataforma

> **Estado (2026-12-01): completada.** F1.1, F1.2, F1.3 y F1.4 están en `main`. Cada preset
> escribe en `build-windows/`, `build-linux/` o `build-macos/` y lleva `condition` por
> `hostSystemName`, así que `cmake --preset windows` en Linux se rechaza en lugar de reutilizar
> un cache ajeno. La CI usa `cmake --preset <plataforma>` y las rutas de artefacto y de `ctest`
> del directorio correspondiente. Se añadió además el preset `linux-asan`, que es exactamente el
> ajuste del job `sanitize`, y `testPresets`. En `src/` ya no queda ningún literal `0.1.0`:
> `ALMENEMU_VERSION` viene de `PROJECT_VERSION`.
> Verificado aquí: `cmake --preset linux` + compilación sin avisos con `-DALMENEMU_WERROR=ON`,
> `ctest` 2/2 y `cmake --preset linux-asan` + `ctest` bajo ASan/UBSan, también 2/2.
> Lo único pendiente de F1.3 es borrar el `build/` heredado, que no forma parte del árbol
> versionado.

### 3.1 Evidencia

`CMakePresets.json` define tres `configurePresets` (`windows`, `linux`, `macos`) y **los tres
con `"binaryDir": "${sourceDir}/build"`** (líneas 9, 15, 24). En esta máquina,
`build/CMakeCache.txt` quedó creado en Windows:

```text
CMAKE_GENERATOR:INTERNAL=Visual Studio 17 2022
CMAKE_HOME_DIRECTORY:INTERNAL=C:/Users/adria/Desktop/AlmenEMU
```

Consecuencia observada:

```text
$ cmake --build --preset linux
CMake Error: The current CMakeCache.txt directory .../build/CMakeCache.txt is different
than the directory c:/Users/adria/Desktop/AlmenEMU/build where CMakeCache.txt was created
Error: could not create CMAKE_GENERATOR "Visual Studio 17 2022"
```

CMake rechaza reutilizar un cache generado en otro directorio y en otra plataforma. El
workaround en uso (`build-linux/`, configurado a mano) funciona, pero **no es lo que documenta
el README**, y la CI no lo detecta porque cada runner empieza limpio.

### 3.2 Diseño propuesto

Un directorio de build por plataforma, con condición explícita de sistema:

| Preset | `binaryDir` | `condition` |
|---|---|---|
| `windows` | `${sourceDir}/build-windows` | `${hostSystemName}` == `Windows` |
| `linux` | `${sourceDir}/build-linux` | `${hostSystemName}` == `Linux` |
| `macos` | `${sourceDir}/build-macos` | `${hostSystemName}` == `Darwin` |

`condition` es soportado desde presets v4 (el fichero está en v6) y hace determinista lo que
hoy depende del filtrado implícito por generador: hoy `cmake --list-presets` en Linux ya oculta
`windows`, pero por compatibilidad de generador, no por regla explícita.

Ventajas: se pueden tener los tres árboles de build a la vez, el cache cruzado deja de ser
posible, y `.gitignore` **ya** cubre `/build*/`, así que no hay nada que limpiar.

### 3.3 Subfases

| ID | Tarea | Criterio de aceptación | Esfuerzo |
|---|---|---|---|
| F1.1 | `binaryDir` por plataforma + `condition` en los 3 presets | `cmake --preset linux && cmake --build --preset linux` termina sin borrar nada del árbol Windows | 0,25 d |
| F1.2 | Actualizar `.github/workflows/build.yml`: `artifact`, `artifact_name`, `run_cmd` y `ctest --test-dir` al directorio de cada plataforma (hoy los tres apuntan a `build/`) | CI verde en las tres plataformas con la nueva ruta | 0,25 d |
| F1.3 | Alinear `README.md` (sección *Compilar* y *Tests*) y `docs/PLAN.md` con los directorios reales; documentar que `build/` es el directorio heredado y se puede borrar | Copiar/pegar los comandos del README en una máquina limpia funciona | 0,25 d |
| F1.4 (opcional) | **P-05**: la versión `0.1.0` está duplicada — `CMakeLists.txt:2` (`project(... VERSION 0.1.0)`) frente a literales en `Application.cpp:99` (`--help`) y `Application.cpp:1386` (diálogo *Acerca de*) | Pasar `ALMENEMU_VERSION` por `target_compile_definitions` desde `PROJECT_VERSION`; `grep -rn "0\.1\.0" src/` sin coincidencias | 0,25 d |

### 3.4 Pruebas

No hay lógica que testear; el criterio es **ejecutar la secuencia documentada tal cual**.
Añadir a la CI un paso que corra exactamente la secuencia del README (configurar → compilar →
`ctest` → `--help`) para que la documentación quede verificada en cada PR.

### 3.5 Riesgos y rollback

- **Riesgo:** olvidar F1.2 rompe la subida de artefactos (el `if-no-files-found: error` de
  `upload-artifact` fallará). Por eso F1.1 y F1.2 van en el **mismo commit**.
- **Rollback:** revertir el commit. No hay datos de usuario implicados.

---

## 4. F2 — Savestate con escritura atómica y cabecera versionada

Cierra **C-11** (*"Versión, escritura atómica y aviso de incompatibilidad"*).

### 4.1 Evidencia

`LibretroHost::SaveState` (`src/core/LibretroHost.cpp:263-301`):

1. Pide `retro_serialize_size()`, reserva, serializa.
2. Abre `std::ofstream` **directamente sobre la ruta final** y escribe.

`LibretroHost::LoadState` (`src/core/LibretroHost.cpp:303-329`): lee el fichero completo y pasa
los bytes crudos a `retro_unserialize()` sin validar nada.

Problemas concretos:

| # | Problema | Consecuencia |
|---|---|---|
| 1 | Sin escritura atómica | Un fallo a mitad (disco lleno, señal, portátil desmontada, `kill`) deja **el único save corrupto**. El estado anterior no existe. |
| 2 | Sin cabecera ni versión | Un estado de otra versión de AlmenEMU, de otra versión de Azahar o de **otro juego** se pasa a `retro_unserialize()` sin avisar. El core decide; puede corromper la partida en RAM. |
| 3 | Sin checksum | Un fichero truncado o corrupto en disco es indistinguible de uno válido. |
| 4 | Clave por `stem` (`Application.cpp:916-922`: `states_dir_/<nombre>.state`) | Dos juegos con el mismo nombre de fichero en carpetas distintas **comparten savestate**. |
| 5 | `RETRO_ENVIRONMENT_SET_SERIALIZATION_QUIRKS` se acepta y se ignora (`LibretroHost.cpp:530`, en el bloque `return true;` genérico) | Devolver `true` afirma que el host soporta los *quirks*. El core puede anunciar que el tamaño de serialización varía o que el estado no es portable; el host lo desoye y guarda igualmente. |

### 4.2 Formato de fichero propuesto (`AlmenState v1`)

Cabecera fija, little-endian, sin padding; payload a continuación:

```text
offset  size  campo
0       8     magic  "ALMENST1"
8       4     header_size (bytes hasta el payload, incluido este campo)
12      4     flags (reservados, 0)
16      4     libretro API version (RETRO_API_VERSION del build)
20      4     core name (longitud) + bytes UTF-8
24..          core version (longitud) + bytes UTF-8
..            game id (longitud) + bytes UTF-8   ← hash de ruta + tamaño + mtime de la ROM
..            u64  timestamp (epoch segundos)
..            u64  payload_size
..            u32  checksum CRC32 del payload
..            u32  reserved
payload         bytes de retro_serialize()
```

Reglas:

- **`header_size`** permite a un lector futuro saltar la cabecera sin conocer sus campos.
- **`game id`** resuelve el problema 4: el estado se asocia a la ROM, no al nombre de fichero.
- **`checksum`** sobre el payload: un fichero truncado se rechaza con mensaje claro.
- **`core name`/`version`**: si difieren de las actuales, **aviso explícito** y carga
  **opt-in** (el usuario decide), no carga silenciosa.
- Versiones anteriores sin magic se tratan como **v0**: se permite cargarlas con aviso durante
  un release y se retira el soporte en el siguiente (documentar en `CHANGELOG.md`).

### 4.3 Escritura atómica

Helper nuevo, **sin dependencias de GL/SDL de más** para que F4 lo reutilice:

`src/common/AtomicFile.{h,cpp}` → `bool WriteAtomic(const std::filesystem::path&, span<const byte>, std::string& error)`

1. Escribir en `<destino>.tmp.<pid>` **en el mismo directorio** (mismo sistema de ficheros; si
   no, `rename` no es atómico).
2. `flush` + cierre + **fsync** del fichero (`_commit` en MSVC, `fsync` en POSIX).
3. `std::filesystem::rename` sobre el destino (sobrescribe de forma atómica en POSIX y en
   Windows vía `MoveFileEx`).
4. Rotar: mover el destino previo a `<destino>.bak` **antes** del rename, conservando **una**
   generación.

`fsync` del directorio padre es deseable en POSIX; si resulta engorroso en Windows, documentar
la asimetría en el header del helper.

### 4.4 Subfases

| ID | Tarea | Criterio de aceptación | Esfuerzo |
|---|---|---|---|
| F2.1 | `src/common/AtomicFile` + tests de unidad (ruta en fs distinta, destino preexistente, `.bak` rotado) | Tests pasan en Linux y Windows; el destino nunca queda a medias tras un cierre forzado | 0,5–1 d |
| F2.2 | Escritor `AlmenState v1` en `SaveState` (cabecera + payload + checksum + atómico) | Guardar y volver a guardar deja `.bak` íntegro; `SaveState` no escribe nunca directamente al destino final | 1 d |
| F2.3 | Lector con validación en `LoadState`: magic → versión → checksum → `game id` | Fichero truncado, byte corrupto, versión de core distinta y estado de otro juego producen **cuatro mensajes distintos**; en los tres primeros no se llama a `retro_unserialize()` | 1 d |
| F2.4 | V0 → V1: cargar estados sin magic con aviso; reescribirlos en v1 al guardar | Un `.state` de la revisión actual carga tras el cambio | 0,5 d |
| F2.5 | `game id` en `StatePath` (hash de ruta normalizada + tamaño + mtime) y colisión de `stem` resuelta | Dos ROMs con el mismo nombre de fichero no comparten estado | 0,5 d |
| F2.6 | Leer `SET_SERIALIZATION_QUIRKS` (`LibretroHost.cpp:530`) y honrarlo: si el core anuncia que el tamaño varía, revalidar `retro_serialize_size()` justo antes de serializar; si anuncia estado no portable, avisar en la UI | El host no devuelve `true` por defecto a un comando que no procesa | 0,5 d |

### 4.5 Pruebas

Ampliar `tests/test_host.cpp` (el core simulado ya expone `retro_serialize`/`retro_unserialize`):

- Round-trip completo y bytes del payload idénticos.
- Truncar el fichero a la mitad → rechazado con mensaje de checksum/tamaño.
- Voltear un bit del payload → rechazado.
- Cabecera con `core version` falsa → aviso y **no** carga por defecto.
- Estado con `game id` de otra ROM → rechazado.
- Fichero v0 (sin magic) → cargado con aviso.
- `WriteAtomic` deja `.tmp` huérfano (simulado) → destino final intacto.

### 4.6 Riesgos y rollback

- **Riesgo:** el tamaño de `retro_serialize_size()` de Azahar (~3,7 MB) puede cambiar entre
  frames en algunos cores; validar el tamaño **inmediatamente antes** de serializar, no antes.
- **Riesgo:** `rename` entre sistemas de ficheros (guardado en red, USB). El helper debe
  detectar `EXDEV` y caer a copia+rename con aviso, o rechazar y avisar.
- **Rollback:** el lector acepta v0, así que revertir F2 no inutiliza estados existentes.

**Fuera de alcance de F2:** slots múltiples, miniaturas y autosave (**C-05**, M5). F2 deja el
terreno listo, no los implementa.

---

## 5. F3 — Sincronización A/V y política de cola de audio

Cierra **V-11** (*"Audio y vídeo sin desfase; dynamic rate control"*), avanza **V-08**.

### 5.1 Evidencia

`LibretroHost::QueueAudio` (`src/core/LibretroHost.cpp:916-933`):

```cpp
const int max_queued = audio_sample_rate_ * bytes_per_frame / 2; // ~500 ms
const int queued = SDL_GetAudioStreamQueued(audio_stream_);
if (queued > max_queued) {
    return;                       // ← se descartan TODOS los frames de la tanda
}
```

`OpenAudio` (`LibretroHost.cpp:881-905`) abre el stream con la frecuencia de `av_info`
(32.768 Hz en Azahar) y no fija una latencia objetivo.

Bucle principal (`src/app/Application.cpp:389-405`): acumulador de frames del core con tope de
4 frames por iteración y reinicio del acumulador si supera 3,0. El ritmo de la UI es un lazo
abierto a 60 Hz con `SDL_DelayPrecise` y vsync desactivado.

Diagnóstico:

| # | Problema | Consecuencia |
|---|---|---|
| 1 | Descarte **en bloque** y **silencioso** al pasar el tope | Cada descarte elimina un trozo de audio. El vídeo no se ajusta → **desfase progresivo** y hueco audible. El tope de 500 ms es enorme: el desfase ya es inaceptable cuando se alcanza. |
| 2 | Sin reloj maestro | Nada obliga a vídeo y audio a compartir línea de tiempo. El lazo de UI es un lazo abierto: si el core va al 99 % de velocidad, el desfase crece ~0,6 s por minuto. |
| 3 | `SET_FRAME_TIME_CALLBACK` se rechaza (`LibretroHost.cpp:603`, en el bloque `default: return false`) | El core no puede autorregularse; Azahar pierde su mecanismo de *time feedback*. |
| 4 | Sin métricas | No hay forma de saber si hay *underruns*. El presupuesto de `PLAN.md` §9.4 (*< 1 underrun/min*) no es medible hoy. |

### 5.2 Diseño propuesto

Separar la **política** (lógica pura, testeable sin SDL ni dispositivo de audio, igual que
`src/video/PixelConversion`) del **transporte** (SDL):

`src/audio/AudioClock.{h,cpp}` — puro, sin SDL:

- `OnProduced(frames)` / `OnQueued(bytes)` / `TargetLatencyMs()` / `MaxLatencyMs()`
- Devuelve una decisión: `Enqueue` · `DropOldest(n)` · `RateRatio(r)` · `SkipVideoFrame` · `RunVideoFrame`
- Control de *drift* con histéresis: ratio de frecuencia en `[1.000, 1.020]` para drenar la cola
  sin cortes audibles; **nunca** descartar por debajo del objetivo.

Transporte en `LibretroHost`: aplica la decisión. Para drenar la cola, la vía natural en SDL3 es
`SDL_SetAudioStreamFrequencyRatio` (**verificar la disponibilidad y semántica exactas en SDL3
3.4.20 antes de comprometer el diseño**; si no existiera, el plan B es un anillo propio delante
del stream con lectura con *stretch* manual, o un `SDL_AudioStream` de salida con frecuencia
ligeramente distinta).

### 5.3 Subfases

| ID | Tarea | Criterio de aceptación | Esfuerzo |
|---|---|---|---|
| F3.1 | **Métricas primero:** contadores de *underruns*, bytes encolados, frames de core, caídas de lazo; visibles en el panel y con `ALMENEMU_LOG_AUDIO` (mismo patrón que `ALMENEMU_LOG_FPS`, `Application.cpp:441`) | Una partida de 10 min deja un registro utilizable; el presupuesto §9.4 pasa a ser medible | 0,5 d |
| F3.2 | `src/audio/AudioClock` (puro) + tests de unidad | Con productor al 100 % no se descarta nada; con productor al 101 % la cola converge al objetivo sin descartes; con consumidor detenido la cola no supera el máximo | 1–1,5 d |
| F3.3 | Sustituir el `return` de `QueueAudio` por la decisión de `AudioClock`; latencia objetivo configurable (20–120 ms, máx. = 2× objetivo) | Ninguna tanda se descarta entera; el peor caso es *stretch* de 2 % | 1 d |
| F3.4 | Implementar `SET_FRAME_TIME_CALLBACK` (devolver `true`) y pasar el tiempo de frame medido | El core recibe *time feedback*; con el core simulado se observa la llamada | 1 d |
| F3.5 | Audio como reloj maestro del vídeo (el lazo de UI pregunta a `AudioClock` si toca frame de core) detrás de un flag | Desfase medido < 1 frame/min con el core simulado y con Azahar + homebrew | 1–2 d |
| F3.6 | Ajustar el acumulador del lazo (`Application.cpp:389-405`): el tope de 4 frames y el reinicio en 3,0 son arbitrajos sin documentación | Comportamiento documentado y con test de la lógica de ritmo | 0,5 d |

### 5.4 Pruebas

El core simulado ya genera un tono determinista. Añadible:

- Productor al 100 %, consumidor al 100 % → **0** muestras descartadas.
- Consumidor lento → la cola se estabiliza en el objetivo, **ningún descarte en bloque**.
- Productor rápido → el ratio drena la cola; el número de muestras entregadas crece.
- `AudioClock` es puro: entra en `almenemu_video_tests`-style como un ejecutable propio sin SDL.

### 5.5 Riesgos y rollback

- **Riesgo alto:** el *stretch* de frecuencia se oye en música y voces. Por eso F3.2 fija el
  umbral de entrada y la histéresis **antes** de tocar el transporte, y F3.3 se valida con
  auriculares en una partida real.
- **Riesgo:** `SDL_OpenAudioDeviceStream` usa `SDL_AUDIO_DEVICE_DEFAULT_PLAYBACK`; si el
  dispositivo cambia (Bluetooth), no hay reconfiguración. Registrarlo como riesgo conocido,
  no resolverlo en F3.
- **Rollback:** F3.5 detrás de flag; F3.1 (métricas) es puro beneficio y no necesita rollback.

**Fuera de alcance:** micrófono (**I-06**), *rumble*, sensores.

---

## 6. F4 — Persistencia de configuración

Cierra **D-01** y **C-03**; avanza **D-04**, **C-04**, **I-03**, **D-02**, **D-03**, **Q-08**,
**Q-12**.

### 6.1 Evidencia

Hoy solo se persiste `config/recent.txt`:

- `Application::LoadRecent` (`Application.cpp:867-879`) y `SaveRecent` (`881-895`): una ruta por
  línea, máximo 12, `std::ofstream` con `trunc` **sin escritura atómica**.
- **Sin escape:** una ruta que contenga un salto de línea rompe el formato y se reinterpreta
  como dos entradas.
- No se persiste **nada más**: opciones del core, `--software`, pantalla completa, panel lateral,
  visibilidad del log, volumen, mapeo de mando, geometría de la ventana, core elegido.

Campos candidatos, tomados del estado de `Application.h:74-125` y `LibretroHost.h:111-149`:

| Sección | Campos | Origen |
|---|---|---|
| `[core]` | `path`, `options` (mapa clave→valor por core+versión) | `core_path_`, `LibretroHost::options_` |
| `[video]` | `hardware_enabled`, `force_software`, `fullscreen`, `backend` | `hardware_enabled_`, `force_software_`, `fullscreen_` |
| `[audio]` | `target_latency_ms`, `max_latency_ms`, `volume` | nuevo (F3) |
| `[input]` | mapeo teclado/mando, deadzone, perfil activo | `keyboard_buttons_`, `gamepad_buttons_` |
| `[ui]` | `side_panel`, `log_panel`, geometría de ventana | `show_side_panel_`, `show_log_` |
| `[recent]` | rutas + favoritos | `recent_` |

### 6.2 Bloqueo previo: ADR-01

`PLAN.md` §14 deja **ADR-01 abierto** (*TOML con `toml++`, esquema versionado*, "antes de M5").
F4 lo necesita decidido. Opciones:

| Opción | Pros | Contras |
|---|---|---|
| **TOML (`toml++`)** — la recomendación de ADR-01 | Legible a mano, comentarios, MIT compatible con GPL | Dependencia nueva vía `FetchContent`; hay que registrarla en `THIRD_PARTY_NOTICES.md` y en la auditoría **Q-09** |
| JSON (`nlohmann`) | Muy conocido | Sin comentarios; el usuario edita a ciegas |
| INI casero | Cero dependencias | Se reinventa un parser y sus casos límite; **Q-08** (fuzz de parser) recae entero en nosotros |

**Recomendación:** cerrar ADR-01 como está redactado (TOML + `toml++`) y asumir la dependencia,
porque F4 necesita un formato que el usuario edite. Si se quiere cero dependencias, F4 crece
~2 días y **Q-08** deja de ser opcional. Esta decisión **bloquea F4.1** y hay que tomarla antes.

### 6.3 Esquema y migración

```toml
schema = 1

[core]
path = "cores/azahar_libretro.so"

[core.options."Azahar 2126.2"]     # clave = library_name + library_version
citra_core=1
citra_region_index=0
```

Reglas:

- **`schema`** obligatorio. Sin `schema` → se intenta migrar desde el formato de `recent.txt`
  (v0) y se reescribe.
- Las opciones del core se guardan **claveadas por core+versión** (coherente con **ADR-02**,
  *pin de versión del core*), para que los valores de Azahar no se apliquen a otro core.
- Claves desconocidas: **conservar, no borrar** (el usuario puede tener secciones de un
  futuro M5).
- Escritura con el helper `AtomicFile` de F2.1.
- Funciones de migración puras (`MigrateV0toV1`, …) con tests → **Q-12**.

### 6.4 Restricción de libretro para aplicar opciones guardadas

Esto no es obvio y condiciona el diseño: el core **declara** sus opciones durante
`retro_load_game()` (`SET_CORE_OPTIONS_V2`) y las **lee** (`GET_VARIABLE`) también durante
`retro_load_game()`, antes de que la UI exista. Por tanto:

- El momento correcto para inyectar valores guardados es **`LibretroHost::AddOption`**
  (`LibretroHost.cpp:818-846`), que se ejecuta al declarar: si hay valor guardado válido, se
  aplica como `current`.
- Después hay que dejar **`variables_dirty_ = true`** para que el core vea el cambio en su
  primera `GET_VARIABLE_UPDATE`.
- La validación ya existe: `AddOption` descarta un `current` que no esté en `values`, y
  `SetOption` (`LibretroHost.cpp:355-381`) rechaza valores fuera de la lista. Un valor guardado
  obsoleto se ignora en silencio → **debe quedar registrado en el log** (D-06), no ser mudo.
- `citra_graphics_api` no se aplica en caliente (`LibretroHost.cpp:356`); al cargar la
  configuración hay que aplicarlo **antes** de `LoadGame`, no después.

### 6.5 Subfases

| ID | Tarea | Criterio de aceptación | Esfuerzo |
|---|---|---|---|
| F4.0 | **Cerrar ADR-01** y registrar la dependencia en `THIRD_PARTY_NOTICES.md` | Decisión documentada en `PLAN.md` §14; build de tres plataformas verde con la dependencia fijada | 0,5 d |
| F4.1 | `src/config/Config.{h,cpp}`: carga, guardado atómico, `schema`, migraciones puras | Fichero corrupto → defaults + aviso, **nunca** crash ni escritura destructiva; v0 migra a v1 | 1,5–2 d |
| F4.2 | `[video]`, `[audio]`, `[ui]` persistidos y aplicados en `Init()` | Cerrar y reabrir conserva pantalla completa, panel, log, `--software` y latencia de audio | 1 d |
| F4.3 | `[core.options.<core+versión>]` con inyección en `AddOption` + `variables_dirty_` | Abrir Azahar conserva lo elegido en la pestaña **Core**; un valor ya inexistente se registra en el log y se usa el *default* del core | 1,5–2 d |
| F4.4 | `[recent]` con escape (o TOML nativo), favoritos y **Q-12** de migración desde `recent.txt` | Ruta con espacios y UTF-8 sobrevive al round-trip; migrar desde `recent.txt` no pierde entradas | 1 d |
| F4.5 | `[input]`: mapeo teclado/mando y perfil activo (**I-03**, primera parte) | Remapear y reiniciar conserva el mapeo | 1–1,5 d |
| F4.6 | **D-02** `--portable` (datos junto al ejecutable) y **D-03** revisión de rutas por plataforma | `--portable` deja todo bajo `base_dir_/data`; en Linux la ruta de datos es predecible y documentada | 1 d |

### 6.6 Pruebas

- Parser: fichero vacío, truncado, con claves duplicadas, con secciones desconocidas, UTF-8,
  rutas con saltos de línea → **Q-08** (entradas adversas, sin crash).
- Migración v0 → v1 sin pérdida (incluida una ruta con `#` y `=`).
- Opción guardada con valor ya inválido → se usa el *default* del core y queda en el log.
- Prueba de integración en `host_tests`: el core simulado declara opciones; tras inyectar la
  configuración, `GET_VARIABLE` devuelve el valor guardado.

### 6.7 Riesgos y rollback

- **Riesgo alto:** un parser tolerante a la escritura. Regla: si el fichero no se entiende,
  **no se sobrescribe**; se guarda una copia `.corrupt` y se arranca con defaults.
- **Riesgo:** persistir opciones de core puede arrancar el juego en una configuración que el
  core no acepta. Mitigación: validar contra `values` (ya se hace) y ofrecer "restablecer
  configuración" en el menú (**U-09**).
- **Rollback:** F4.1 es aditivo; borrar el fichero devuelve el comportamiento actual.

**Fuera de alcance:** biblioteca y carátulas (**U-01**…**U-03**), configuración por juego
completa (**C-04**, M5), perfiles de mando con UI de remapeo (segunda parte de **I-03**).

---

## 7. F5 — Desacoplar el host de las claves de opciones de Azahar

Alinea el código con **ADR-08** (*"Arquitectura multi-core, solo Azahar validado"*) y con el
README.

### 7.1 Evidencia

- `LibretroHost::ConfigureGraphicsApi` (`LibretroHost.cpp:848-879`) busca
  `"citra_graphics_api"` y fija su valor; `LibretroHost.cpp:874-879` fuerza
  `"citra_enable_mouse_touchscreen" = "enabled"`.
- `LibretroHost::SetOption` (`LibretroHost.cpp:356`) bloquea en caliente `"citra_graphics_api"`.
- `Application::DrawCoreOptions` (`Application.cpp:1321`) marca esa misma clave como bloqueada
  en la UI.
- `LibretroHost::Initialize` registra `RETRO_DEVICE_JOYPAD` en el puerto 0 sin consultar
  `RETRO_ENVIRONMENT_SET_CONTROLLER_INFO` (que se acepta y se ignora).
- `GET_LANGUAGE` devuelve `RETRO_LANGUAGE_SPANISH` fijo.

El README dice *"Carga dinámica de cualquier core libretro"*. Con un core que no sea Azahar,
nada de lo anterior aplica: no es un fallo de ejecución, es una **promesa de producto más
amplia que el diseño**.

### 7.2 Diseño propuesto: perfil de core

`src/core/CoreProfile.{h,cpp}` — descriptor puro y testeable, seleccionado por
`retro_get_system_info().library_name`:

```text
struct CoreProfile {
    std::string name;                       // "Azahar", "genérico"
    std::string graphics_api_key;           // "" = no forzar
    std::vector<std::string> hw_values;     // {"OpenGL", "hardware", ...}
    std::vector<std::string> sw_values;     // {"Software", "software", ...}
    std::string touchscreen_key;            // "" = no tocar
    std::vector<std::string> restart_keys;  // opciones que exigen reinicio
    bool prefer_hw_via_environment;         // usar solo GET_PREFERRED_HW_RENDER
};
```

- **Perfil Azahar:** los valores actuales, sin cambio de comportamiento.
- **Perfil genérico (por defecto):** `graphics_api_key` vacío → el host **no escribe ninguna
  opción**; la negociación de render se hace solo por la vía estándar de libretro,
  `GET_PREFERRED_HW_RENDER` (ya implementada, `LibretroHost.cpp:472`), que es lo correcto para
  un core desconocido.
- La UI pregunta al perfil qué opciones están bloqueadas, en lugar de comparar contra una
  cadena literal.

### 7.3 Subfases

| ID | Tarea | Criterio de aceptación | Esfuerzo |
|---|---|---|---|
| F5.1 | `CoreProfile` + perfil Azahar + perfil genérico; tests de unidad (selección por `library_name`) | Cargar el core simulado no escribe ninguna opción; cargar Azahar se comporta igual que hoy | 1 d |
| F5.2 | `ConfigureGraphicsApi` y el bloqueo de `citra_enable_mouse_touchscreen` pasan a leer el perfil | `grep -rn "citra_" src/` solo aparece en la tabla de perfiles | 0,5 d |
| F5.3 | `Application::DrawCoreOptions` pregunta al perfil por las opciones bloqueadas | La UI bloquea en caliente lo que el perfil declara, sin literales | 0,5 d |
| F5.4 | Decisión y documentación: ¿"cualquier core" es objetivo de v1.0? | El README deja escrito **explícitamente** qué cores están validados (solo Azahar) y qué se garantiza para otros; coherente con ADR-08 | 0,25 d |
| F5.5 | `GET_LANGUAGE` desde configuración (F4) en lugar de un literal | Un core internacionalizado no recibe español por defecto si el usuario eligió otro idioma | 0,25 d |

### 7.4 Pruebas

- Con el core simulado (nombre no-Azahar): el log **no** contiene `Graphics API:` ni
  `citra_graphics_api`; `GET_PREFERRED_HW_RENDER` sigue respondiendo.
- Con el perfil Azahar: comportamiento idéntico al actual → los 112 checks de `host_tests`
  no cambian de resultado.
- Tabla de perfiles: unitarios puros, sin SDL.

### 7.5 Riesgos y rollback

- **Riesgo:** romper la negociación de render de Azahar, que es la ruta crítica y la única
  verificada con GPU real. Mitigación: F5.1 y F5.2 no cambian el perfil Azahar; se comprueba
  con `--software` y en hardware antes de cerrar.
- **Rollback:** el perfil es una tabla; quitar el perfil genérico devuelve el estado anterior.

---

## 8. Orden de ejecución y dependencias

```text
F1 (0,5–1 d) ────────────────────────────────┐  sin dependencias, abre la semana
F2 (3–4 d) ── F2.1 helper ──┬──────────────► F4.1 (necesita AtomicFile)
F3 (4–6 d) ─────────────────┤
F5 (2–3 d) ─────────────────┴──► F4 (necesita ADR-01 + F2.1 + modelo de opciones de F5)
```

| Orden | Fase | Motivo del puesto |
|---|---|---|
| 1 | **F1** | Barato, desbloquea el flujo documentado, cero riesgo para el usuario |
| 2 | **F2** | Único riesgo de **pérdida de datos**; su helper lo consume F4 |
| 3 | **F3** | Lo que se oye; métricas primero para poder medir el resto |
| 4 | **F5** | Simplifica el modelo de opciones **antes** de persistirlo |
| 5 | **F4** | El mayor esfuerzo; necesita ADR-01, el helper de F2 y el modelo de F5 |

**Conflictos de fichero:** `src/core/LibretroHost.cpp` lo tocan F2, F3, F5 y F4.3. Por eso van
en ese orden y en **ramas separadas, una fase por PR** (regla de `PLAN.md` §11.2: *un PR = una
intención*). F1 y F3.1 (métricas) se pueden paralelizar con lo demás.

**Commits propuestos** (Conventional Commits, como el historial actual):

```text
build(cmake): give each platform preset its own binaryDir
ci: point build artifacts and ctest at the per-platform build dirs
fix(core): write savestates atomically with a versioned header
fix(core): validate savestate version, checksum and game id
feat(audio): bound the audio queue with a drift controller
feat(core): report frame time feedback to the core
refactor(core): move Azahar option keys into a core profile
feat(config): persist settings, core options and recents in a versioned schema
```

---

## 9. Plan de verificación global

Al cerrar las cinco fases, todo esto debe salir verde:

```bash
# 1. La secuencia que documenta el README, tal cual (F1)
cmake --preset linux && cmake --build --preset linux --parallel
ctest --test-dir build-linux --output-on-failure

# 2. Tests actuales + nuevos (F2, F3, F4, F5)
./build-linux/almenemu_tests ./build-linux/fake_libretro.so   # >112 checks, 0 fallos
./build-linux/almenemu_video_tests                            # 54 checks, 0 fallos

# 3. Sanitizadores, como el job `sanitize` de la CI (F2 y F4 mueven ficheros y buffers)
cmake -S . -B build-asan -G Ninja -DCMAKE_BUILD_TYPE=Debug -DALMENEMU_BUILD_TESTS=ON \
  -DCMAKE_C_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer -g" \
  -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined,alignment,vptr -fno-omit-frame-pointer -g" \
  -DCMAKE_EXE_LINKER_FLAGS="-fsanitize=address,undefined" \
  -DCMAKE_SHARED_LINKER_FLAGS="-fsanitize=address,undefined"
ASAN_OPTIONS=detect_leaks=1:halt_on_error=1:abort_on_error=1 \
  UBSAN_OPTIONS=print_stacktrace=1:halt_on_error=1 \
  ctest --test-dir build-asan --output-on-failure

# 4. Sin warnings nuevos (DoD de PLAN.md §8.2)
cmake --build --preset linux --parallel 2>&1 | grep -i warning
```

Verificación **manual** obligatoria (no hay CI con GPU, `PLAN.md` §9.6):

| Prueba | Fase | Plataforma |
|---|---|---|
| Guardar estado, matar el proceso a mitad del guardado, reabrir | F2 | Linux + Windows |
| Cargar un estado de la revisión actual tras el cambio (v0 → v1) | F2 | Windows |
| 10 min de juego con `ALMENEMU_LOG_AUDIO`: underruns y desfase | F3 | Windows (hardware) |
| Cerrar y reabrir la app: opciones, pantalla completa, recientes | F4 | Las tres |
| Arrancar sin `azahar_libretro` (solo core simulado): sin claves `citra_*` en el log | F5 | Linux |

---

## 10. Riesgos transversales

| Riesgo | Fases | Mitigación |
|---|---|---|
| Cuatro fases tocando `LibretroHost.cpp` → conflictos y regresiones | F2, F3, F5, F4 | Una fase por rama y por PR; los 112 checks actuales son la línea base que no debe cambiar de resultado |
| Cambiar formatos de fichero sin migración rompe instalaciones existentes | F2, F4 | Versiones explícitas, lectura de v0, copia `.corrupt`, **Q-12** |
| El *stretch* de audio se oye | F3 | Umbrales y histéresis en la lógica pura, tests antes del transporte, validación en auriculares |
| Dependencia nueva (TOML) y su cumplimiento GPL | F4 | **ADR-01** explícito, `THIRD_PARTY_NOTICES.md`, auditoría **Q-09** |
| Falsas promesas de "cualquier core" | F5 | Decidir el alcance y escribirlo en el README, no solo en el código |
| Persistir una opción de core que arranca mal el juego | F4 | Validar contra `values`, registrar en el log, "restablecer configuración" (**U-09**) |

---

## 11. Decisiones que hay que tomar antes de empezar

| # | Decisión | Bloquea | Recomendación |
|---|---|---|---|
| 1 | **ADR-01**: formato de configuración | F4.1 | TOML + `toml++`, como ya recomienda `PLAN.md` §14 |
| 2 | ¿"Cualquier core libretro" es objetivo de v1.0, o solo Azahar validado? | F5.4 | Solo Azahar validado; arquitectura abierta (**ADR-08**) y README explícito |
| 3 | ¿Se rompe compatibilidad con los estados v0 existentes? | F2.4 | No: leer v0 con aviso durante un release y retirarlo después |
| 4 | ¿Cuánto *stretch* de audio es aceptable? | F3.2 | ≤ 2 %, con umbral de entrada y histéresis |
| 5 | ¿Se acepta una dependencia de config o se escribe un parser propio? | F4.0 | Aceptarla; el parser propio cuesta ~2 días y hace obligatoria la fuzz |

---

## Anexo A — Ficheros que tocará cada fase

| Fase | Ficheros nuevos | Ficheros que modifica |
|---|---|---|
| F1 | — | `CMakePresets.json`, `.github/workflows/build.yml`, `README.md`, `docs/PLAN.md`, (opcional) `CMakeLists.txt` + `src/app/Application.cpp` para F1.4 |
| F2 | `src/common/AtomicFile.{h,cpp}`, tests | `src/core/LibretroHost.cpp` (`SaveState`/`LoadState`), `src/app/Application.cpp` (`StatePath`), `tests/test_host.cpp`, `CMakeLists.txt` |
| F3 | `src/audio/AudioClock.{h,cpp}`, tests | `src/core/LibretroHost.cpp` (`QueueAudio`/`OpenAudio`/`HandleEnvironment`), `src/app/Application.cpp` (acumulador, métricas, panel), `tests/test_host.cpp`, `CMakeLists.txt` |
| F4 | `src/config/Config.{h,cpp}`, `src/config/Paths.{h,cpp}`, tests | `src/app/Application.cpp` (`Init`, `LoadRecent`, `SaveRecent`, `Shutdown`), `src/core/LibretroHost.cpp` (`AddOption`), `CMakeLists.txt`, `CMakePresets.json` (si `--portable`), `THIRD_PARTY_NOTICES.md` |
| F5 | `src/core/CoreProfile.{h,cpp}`, tests | `src/core/LibretroHost.cpp` (`ConfigureGraphicsApi`, `SetOption`), `src/app/Application.cpp` (`DrawCoreOptions`), `README.md`, `CMakeLists.txt` |

## Anexo B — Criterio de salida del conjunto

Se da por cerrada la remediación cuando:

- [ ] `cmake --preset <plataforma>` funciona en las tres plataformas desde un clon limpio y la CI usa exactamente esa secuencia.
- [ ] Ningún guardado puede corromper el estado previo; los estados llevan versión y checksum.
- [ ] Hay métricas de audio visibles y el presupuesto de `PLAN.md` §9.4 es medible y se cumple.
- [ ] Cerrar y reabrir la app conserva configuración, opciones del core y recientes.
- [ ] El README describe el soporte de cores real, y `src/` no contiene claves de opciones fuera de la tabla de perfiles.
- [ ] `ctest` en verde en las tres plataformas y bajo ASan + UBSan, sin warnings nuevos.
- [ ] `CHANGELOG.md` y `docs/PLAN.md` actualizados con los IDs cerrados (**C-11**, **V-11**, **D-01**, **C-03**, **ADR-01**).

## Anexo C — Registro de revisiones

| Versión | Fecha | Cambios |
|---|---|---|
| 1.0 | 2026-11-25 | Plan inicial de las cinco fases (F1 presets, F2 savestate, F3 sincronía A/V, F4 configuración, F5 desacoplamiento de Azahar), con evidencia verificada, subfases, criterios de aceptación, dependencias y decisiones previas. **Nada implementado.** |
| 1.1 | 2026-12-01 | **F1 completada** (presets por plataforma con `condition`, `testPresets`, preset `linux-asan`, CI apuntando a `build-<plataforma>/` y `ALMENEMU_VERSION` desde `PROJECT_VERSION`). Estado marcado en la cabecera y en la sección 3. Las secciones F2–F5 no cambian: siguen pendientes y su evidencia sigue siendo válida. El orden de ejecución hasta v1.0 pasa a [`ROADMAP.md`](ROADMAP.md), que fusiona este documento con el backlog de `PLAN.md` y los hallazgos `R-01`…`R-14` de la revisión de 2026-11-30. |
