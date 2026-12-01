# 🎈 Levitador-Lab: Estudio de Control PID

[![MicroPython](https://img.shields.io/badge/MicroPython-1.20+-blue.svg)](https://micropython.org/)
[![ESP32](https://img.shields.io/badge/ESP32-DevKit-red.svg)](https://www.espressif.com/)
[![MQTT](https://img.shields.io/badge/MQTT-HiveMQ-purple.svg)](https://www.hivemq.com/)

Este proyecto es un **laboratorio remoto** diseñado para la materia *Técnicas Digitales IV* de la **Universidad Nacional de La Matanza (UNLaM)**. 

El objetivo principal es **estudiar el comportamiento de un controlador PID en la vida real**. Mediante un levitador neumático (un ventilador que mantiene una pelota suspendida en el aire), los alumnos pueden experimentar con las constantes proporcional, integral y derivativa (Kp, Ki, Kd) y observar fenómenos como el **error en estado estacionario**, oscilaciones y sobrepicos.

---

## 🚀 ¿Cómo funciona?

El sistema utiliza un **ESP32** como controlador principal. Este lee la distancia de la pelota mediante un sensor ultrasónico (HC-SR04), calcula la acción de control PID y ajusta la velocidad de un ventilador mediante PWM a través de un puente H (L298N).

Toda la telemetría se envía por **MQTT** a un broker público, permitiendo controlar el experimento y visualizar los datos en tiempo real desde cualquier navegador mediante el archivo `Control.html`.

### Modos de operación:
1. **Modo Remoto:** Los parámetros (Setpoint, Kp, Ki, Kd) se controlan desde la interfaz web (HTML). Ideal para clases virtuales.
2. **Modo Manual:** Los parámetros se leen de 4 potenciómetros físicos conectados al ESP32. Se activa mediante un switch o desde la web.

---

## 📂 Estructura del Repositorio

*   📁 **`ESP32/`**: Contiene los archivos de MicroPython que deben cargarse en el microcontrolador.
    *   `boot.py`: Conexión inicial a WiFi con reintentos.
    *   `main.py`: Bucle principal (control PID, lectura de sensores, lógica MQTT).
    *   `pid.py`: Clase del controlador PID con anti-windup y límites de PWM.
*   📄 **`Control.html`**: Interfaz gráfica de usuario (Dashboard). Incluye gestión de turnos de control, gráficos en tiempo real y envío de comandos vía WebSockets.
*   📄 **`README.md`**: Este archivo.

---

## 🛠️ Hardware Necesario

| Componente | Cantidad | Notas |
| :--- | :---: | :--- |
| ESP32 DevKit | 1 | Microcontrolador principal. |
| Puente H L298N | 1 | Manejo del motor DC. |
| Motor DC 12V + Ventilador | 1 | Genera el flujo de aire. |
| Sensor Ultrasónico HC-SR04 | 1 | Mide la altura de la pelota. |
| Potenciómetros 10kΩ | 4 | Para ajuste de Kp, Ki, Kd y Setpoint en modo manual. |
| Fuente Switching 12V | 1 | Alimenta el motor y el step-down. |
| Step-down (12V a 5V) | 1 | Alimenta el ESP32 y el sensor. |
| Switch SPST | 1 | Selección física de Modo Remoto / Manual. |

> ⚠️ **IMPORTANTE:** El pin ECHO del HC-SR04 entrega 5V. **Debe** usarse un divisor de tensión (1kΩ y 2kΩ) antes de conectarlo al GPIO35 del ESP32 para no dañarlo.

---

## 📍 Pinout del ESP32

| GPIO | Función | Componente |
| :--- | :--- | :--- |
| **5** | TRIG | HC-SR04 |
| **18** | PWM Motor | L298N IN3 |
| **19** | Dirección Motor | L298N IN4 (fijo en 0) |
| **23** | Switch Modo | Switch a GND (PULL_UP) |
| **32** | Pot Kp | ADC1_CH4 |
| **33** | Pot Ki | ADC1_CH5 |
| **34** | Pot Kd | ADC1_CH6 (Input only) |
| **35** | ECHO | HC-SR04 (vía divisor de tensión) |
| **36** | Pot Setpoint (Sp) | ADC1_CH0 (Input only) |

---

## 💻 Puesta en Marcha (Cómo usarlo)

### 1. Preparar el ESP32
1. Instalá MicroPython en tu ESP32 usando `esptool.py` o Thonny.
2. Conectá el ESP32 a la PC y abrí tu editor (Thonny, VS Code + Pymakr, etc.).
3. Editá los archivos `boot.py` y `main.py` para configurar el nombre y la contraseña de tu red WiFi (`WIFI_SSID` y `WIFI_PASS`).
4. Subí los 3 archivos de la carpeta `ESP32/` a la memoria del microcontrolador.

### 2. Cablear el hardware
Seguí la tabla de Pinout detallada arriba. Asegurate de que todos los componentes compartan el mismo GND (masa común).

### 3. Abrir la Interfaz Web
1. No necesitás instalar nada. Simplemente abrí el archivo `Control.html` en tu navegador (Chrome, Edge, Firefox).
2. La interfaz se conectará automáticamente al broker MQTT por WebSockets.
3. Hacé clic en **"Solicitar Control"** (para bloquear a otros usuarios).
4. Hacé clic en **"Iniciar Experimento"**.
5. ¡Empezá a mover los sliders para sintonizar el PID!

---

## 🧪 Finalidad Pedagógica: El PID en acción

Este equipo fue construido para que los estudiantes cometan errores de forma segura y aprendan de ellos:

*   **Ki = 0 y Kd = 0:** Al aumentar demasiado la **Kp**, el ventilador reaccionará de forma muy brusca. Podrás ver cómo la pelota oscila violentamente (inestabilidad) o cómo se queda "pegada" abajo sin llegar al Setpoint, demostrando el **error en estado estacionario**.
*   **Ajuste de Ki:** Al agregar acción integral, verás cómo el sistema "aprende" y empuja la pelota hasta el Setpoint exacto, eliminando el error anterior.
*   **Ajuste de Kd:** Si el sistema oscila demasiado, agregar acción derivativa (Kd) amortiguará las oscilaciones y estabilizará la pelota.
*   **Anti-windup:** El código incluye protección para que el integrador no acumule valores infinitos si el motor está saturado al 100%.

---
*Desarrollado para la cátedra de Técnicas Digitales IV - UNLaM.*
