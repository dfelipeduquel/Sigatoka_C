# AGENTS.md — Estacion_Sigatoka (SIGATOK · Semillero Kilby UTP)

> Contrato técnico compartido para cualquier agente de código (Claude, Gemini, Codex, Cursor, Copilot).

## 1. Rol y Alcance
- **Proyecto:** Estación agrometeorológica y monitoreo foliar **SIGATOK** (Semillero Kilby UTP — independiente de IP corporativa de SalviaBIoT).
- **MCU y Toolchain:** `esp32dev` (ESP32 DevKit v1) · PlatformIO + Arduino Framework · C++17 (`-std=gnu++17`) · `littlefs` · `upload_speed = 921600`.
- **Ancla de Hardware:** Todos los pines de `include/sigatok_config.h` están alineados 1:1 con el firmware heredado operativo en campo (`legacy/micropython/main.py`).

## 2. Pinout Oficial Verificado (`include/sigatok_config.h`)
| Subsistema | Pines GPIO | Notas / Parámetros |
| :--- | :--- | :--- |
| **I2C (`ADS1115 0x48` + `DS1307 0x68`)** | `SDA=27`, `SCL=26` | 400 kHz Fast-Mode, timeout 50 ms |
| **SPI (VSPI MicroSD)** | `SCK=21`, `MOSI=19`, `MISO=18`, `CS_SD=17` | CSV `/MUNDONUEVO.csv`, logs `/logs.txt` |
| **Pluviómetro / Anemómetro** | `GPIO 23` / `GPIO 22` | `0.30 mm/pulso` (150ms debounce) · Factor `0.188f` (60s) |
| **AM2305B / LED Estado** | `GPIO 16` / `GPIO 2` | Protocolo DHT22 / LED onboard |
| **Botón Servicio / Control CAM** | `GPIO 32` / `GPIO 14` | Wakeup `EXT0` nivel bajo / Reservado legado (`SIGATOK_ENABLE_CAM=0`) |

## 3. Calibración, Energía y Reglas
- **ADS1115:** `AIN0` Veleta (`EMA 0.35f`); `AIN1` Humectación foliar (`EMA 0.15f`, seco `3.30V`, saturada `1.10V`, umbral riesgo `70.0%`).
- **Ciclos:** Deep Sleep `30 min` (`1 min` post-servicio), Watchdog `30s`, SoftAP `ESTACION_METEO_DATOS`.
- **Banderas de fase:** Respetar `SIGATOK_ENABLE_LEAF_WETNESS`, `SIGATOK_ENABLE_TELEGRAM`, `SIGATOK_ENABLE_CAM` en `sigatok_config.h`.
- **Validación:** Compilar con `pio run` y verificar preservación de calibraciones y pines antes de cerrar.

## Cifras y estados
- Antes de escribir cualquier dato, cifra o estado de este proyecto, verifícalo en la fuente de verdad del autor (no pública) y usa el verbo exacto: VALIDADO, CONSTRUIDO, EN DESARROLLO, HOJA DE RUTA o DECLARADO.
- Si no tienes acceso a esa fuente, pregunta; no lo afirmes.

## Reportes y trazabilidad
- Este repo es del ámbito `academico`. Todo reporte de sesión, auditoría o decisión (de código o no: visual, de marca, de campo) va al **hub privado de ese ámbito** (`academico-hq`), en `reportes/`; no a este repo ni a la raíz.
- **Escríbelo como archivo, no solo en tu respuesta.** Pasos: (1) lee `ecosistema/mapa.yaml` de `ecosistema-hq` (carpeta `00_Ecosistema_HQ`, hermana de las carpetas de proyectos en `Developer/`) y toma la `ruta` del hub `academico-hq`; (2) copia `plantillas/reporte.md` de ese hub a `reportes/<ID>_<Titulo>_<AAAA-MM-DD>.md` con **todos** sus campos (`id, fecha, tipo: Reporte, ambito, estado, clasificacion`; no inventes otros valores); (3) el `id` es el siguiente libre del prefijo que usa el hub (mira su `INDICE.md`; nunca reutilices uno); (4) ejecuta `python herramientas/cerrar.py` en `ecosistema-hq` y corrige lo que falle. Sin commit ni push salvo orden de Daniel.
- Solo si no tienes acceso al disco de Daniel: entrega el reporte completo en tu respuesta con su *front-matter* y di que debe guardarse en `academico-hq`.
- La documentación técnica propia del repo (README, ARCHITECTURE, `docs/`) sí se queda aquí.
