# Etapa 1 · Captura de audio y sistemas lineales

En esta etapa usamos un ESP32-S3 para capturar audio con el micrófono digital INMP441 y reproducirlo mediante el amplificador MAX98357A. Probamos la reproducción directa, el aliasing por diezmado, un efecto de eco y el control de ganancia con un potenciómetro conectado al ADS1115.

## Materiales y programas

- ESP32-S3, micrófono INMP441, amplificador MAX98357A y parlante.
- ADS1115 y potenciómetro para la prueba de ganancia.
- Pulsador, protoboard, cables y un cable USB de datos.
- Arduino IDE con el paquete de placas ESP32.

## Conexiones

| Módulo | Señal | Conexión |
|---|---|---|
| INMP441 | VDD | 3,3 V |
| INMP441 | GND y L/R | GND |
| INMP441 | SCK / WS / SD | GPIO 18 / 17 / 15 |
| MAX98357A | BCLK / LRC / DIN | GPIO 3 / 8 / 16 |
| MAX98357A | SD (habilitación) | GPIO 46 |
| MAX98357A | VIN / GND | 5 V / GND |
| ADS1115 | VDD / GND | 3,3 V / GND |
| ADS1115 | SDA / SCL | GPIO 12 / 10 |
| ADS1115 | ADDR | GND (dirección `0x48`) |
| ADS1115 | A0 | Terminal central del potenciómetro |
| Pulsador | Terminales | GPIO 5 y GND |

Conecta los extremos del potenciómetro a 3,3 V y GND. El pulsador es activo en nivel bajo y GPIO 5 tiene una resistencia de *pull-up* a 3,3 V. Usa una tierra común para todos los módulos.

**Nota sobre BCLK.** El `normal.ino` de este repositorio usa **GPIO 3**. La copia de `normal.ino` incluida en el ZIP original de la etapa 1 usa **GPIO 9**. Si cargas esa copia, conecta BCLK al pin que indica la constante `I2S_SPK_BCLK` del archivo.

## Cómo ejecutar las pruebas

1. Descarga los archivos de `etapa1/firmware/`.
2. Abre en Arduino IDE el `.ino` de la prueba que quieras realizar. Si el IDE te pide moverlo a una carpeta con el mismo nombre, acepta.
3. Selecciona tu placa ESP32-S3 y su puerto USB. Compila y carga el programa.
4. Mantén presionado el pulsador para habilitar el audio. Carga un programa distinto para cada prueba.

| Prueba | Archivo | Qué comprobar |
|---|---|---|
| Reproducción directa | `normal.ino` | Habla frente al micrófono. Deberías escuchar tu voz en el parlante mientras mantienes presionado el pulsador. |
| Aliasing | `codigo_aliasing_final.ino` | Reproduce tonos de 2500 y 3000 Hz cerca del micrófono. Con el diezmado por 4 aparecen componentes a 1500 y 1000 Hz, respectivamente. |
| Eco | `codigo_final_tarea5.ino` | Di una palabra corta y haz una pausa. Deberías escuchar una copia retardada unos 300 ms. Al soltar el pulsador se reinicia el búfer del eco. |
| Control de ganancia | `modificar_ganancia_final.ino` | Gira el potenciómetro mientras hablas para variar la ganancia digital entre 0 y 0,50. |

## Parámetros de las pruebas

- **Reproducción directa.** `normal.ino` trabaja a 16 kHz con entrada y salida I²S de 16 bits y bloques de 512 muestras.
- **Aliasing.** El programa conserva una de cada cuatro muestras y repite su valor hasta la siguiente. La tasa efectiva baja de 16 a 4 kHz y su frecuencia de Nyquist es 2 kHz. El reloj de salida I²S se mantiene a 16 kHz.
- **Eco.** El programa trabaja a 16 kHz. Usa un búfer circular de 4800 muestras y suma a la señal una copia retardada 4799 muestras, multiplicada por 0,80. El retardo es de aproximadamente 300 ms.
- **Ganancia.** El ADS1115 mide la tensión de 0 a 3,3 V del potenciómetro por I²C. El ESP32-S3 convierte esa lectura en un factor de ganancia para el audio.
