# Carro micros · Robot móvil ESP32 (Proyecto Final)

Robot de tracción diferencial basado en **ESP32**, con chasis y electrónica de diseño propio. Funciona en modo **manual**
(comandos de voz desde una app Streamlit o un control remoto propio con ESP32 vía ESP-NOW) y en modo
**autónomo**: sigue la pista, se orienta con una **brújula digital QMC5883L**, detecta en tiempo real los
**cambios de color** de la superficie (negro, blanco, rojo, amarillo, verde, azul) con un TCS34725 y
**esquiva obstáculos** con un HC-SR04 sobre servo, para luego retomar el trayecto. Un chatbot
**J.A.R.V.I.S.** explica el proyecto y las variables en tiempo real.

📄 **Informe (formato UMNG):** [`docs/informe_umng/Informe_Carro.pdf`](docs/informe_umng/Informe_Carro.pdf)  
🎞️ **Simulación completa:** [`docs/informe_umng/simulacion_completa.gif`](docs/informe_umng/simulacion_completa.gif)  
🔧 **Guía de montaje paso a paso:** [`docs/MONTAJE.md`](docs/MONTAJE.md)  

![Dashboard](docs/img/app_dashboard.png)

## Estructura

```
Carro-micros/
├── firmware/
│   ├── robot_esp32/        firmware del robot (Arduino-ESP32 core >= 3.0)
│   │   ├── config.h          pines, umbrales, ganancias, red
│   │   ├── motors.h          TB6612FNG, mezcla diferencial
│   │   ├── compass.h         QMC5883L + calibración hard/soft-iron (NVS)
│   │   ├── color_sensor.h    TCS34725, clasificación de 6 colores
│   │   ├── sensors.h         HC-SR04 + servo, TCRT5000, batería
│   │   └── robot_esp32.ino   lazo 20 Hz, máquina de estados, API HTTP, ESP-NOW
│   ├── control_remoto/     control propio: ESP32 + joystick (ESP-NOW)
│   └── pruebas_modulos/    sketch de pruebas por módulo para el montaje (menú serie)
├── app/
│   ├── app.py              dashboard Streamlit (control, voz, brújula polar, J.A.R.V.I.S.)
│   ├── commands.py         intérprete de comandos de voz en español
│   ├── robot_client.py     cliente de la API del robot
│   ├── jarvis.py           chatbot (Claude API o motor de reglas local)
│   ├── simulator.py        gemelo digital con la MISMA API del firmware (niveles 1–3)
│   └── tests/              pytest (intérprete de voz + simulador)
├── hardware/cad/           chasis.scad (OpenSCAD paramétrico), DXF corte láser, STL impresión 3D
└── docs/
    ├── informe_umng/       informe (PDF y LaTeX), simulación completa (GIF)
    ├── img/                diagramas de bloques, esquemas y capturas
    ├── MONTAJE.md          guía de montaje
    └── generar_diagramas.py  diagramas de bloques y esquemas
```

## Puesta en marcha

### 1. Firmware
1. Arduino IDE → instalar *esp32 by Espressif* (≥ 3.0). Placa: **ESP32 Dev Module**.
2. Abrir `firmware/robot_esp32/robot_esp32.ino`, revisar `config.h` y cargar.
3. El robot crea la red **ROBOT-ESP32** (clave `robot1234`); API en `http://192.168.4.1`.
   Sin la app, `http://192.168.4.1/` muestra un control de respaldo.
4. Control remoto: cargar `firmware/control_remoto/control_remoto.ino` en el segundo ESP32.

### 2. App Streamlit
```bash
cd app
pip install -r requirements.txt
streamlit run app.py              # conectado a la red ROBOT-ESP32
```
Para J.A.R.V.I.S. con Claude: `export ANTHROPIC_API_KEY=...` (sin clave usa un motor de reglas local).
El reconocimiento de voz usa el servicio de Google (requiere internet en el equipo que corre la app).

### 3. Sin hardware: gemelo digital
```bash
cd app
python simulator.py --nivel 2                         # nivel 1, 2 o 3 de la meta final
ROBOT_URL=http://localhost:8000 streamlit run app.py
python -m pytest -q tests                             # 22 pruebas
```

### 4. Regenerar figuras, CAD e informe
```bash
python docs/generar_diagramas.py      # requiere graphviz, schemdraw, matplotlib
python docs/generar_informe.py        # requiere reportlab
openscad -D 'PARTE="base_2d"' -o hardware/cad/placa_base.dxf hardware/cad/chasis.scad
```

## API del robot (ESP32 y simulador)

| Endpoint | Parámetros | Acción |
|---|---|---|
| `GET /api/state` | — | Telemetría JSON (rumbo actual/deseado, distancia, color, línea, motores, batería, estado, eventos) |
| `GET /api/cmd` | `move=forward\|backward\|left\|right\|stop`, `speed`, `ms` | Movimiento manual por pulsos |
| `GET /api/mode` | `m=auto\|manual\|pausa\|reanudar`, `nav=linea\|rumbo` | Modo de operación |
| `GET /api/heading` | `deg` o `rel` | Dirección polar deseada |
| `GET /api/speed` | `v=20..100` | Velocidad autónoma |
| `GET /api/calibrate` | `what=compass` o `what=color&name=rojo` | Calibración |

## Conexiones principales

| Señal | GPIO | | Señal | GPIO |
|---|---|---|---|---|
| PWMA/AIN1/AIN2 | 25/26/27 | | SDA/SCL (brújula + color) | 21/22 |
| PWMB/BIN1/BIN2 | 14/16/32 | | TRIG/ECHO (divisor 1k/2k) | 18/19 |
| STBY | 13 | | Servo | 23 |
| IR izq/centro/der | 34/35/39 | | LED del sensor de color | 4 |
| VBAT (100k/33k) | 36 | | LED de estado | 2 |
| Termistor NTC (10k/10k) | 33 | | | |

## Resultados en simulación (5 min de recorrido)

| Pista | Pliegos | Conos | 1.ª vuelta | Evasiones / colisiones |
|---|---|---|---|---|
| Práctica | 1 | 0 | 7 s | 0 / 0 |
| Nivel 1 | 2 | 4 | 32 s | 40 / 0 |
| Nivel 2 | 4 | 6 | 39 s | 44 / 0 |
| Nivel 3 | 6 | 8 | 54 s | 46 / 0 |

![Simulación](docs/informe_umng/fig/simulacion_pliegos.png)
