# Etapa 2 · FFT y análisis de audio

En esta etapa usamos el ESP32-S3 y el micrófono digital INMP441 para analizar audio. La placa calcula la FFT y envía los espectros al computador mediante el protocolo **PDS3**. Otro programa graba hasta 6 s de audio y los descarga en formato **AUD5** para calcular el espectrograma en MATLAB.

## Materiales y programas

- ESP32-S3, micrófono INMP441, pulsador y cable USB de datos.
- Arduino IDE con soporte para ESP32 y la biblioteca `esp-dsp` para compilar los programas que calculan la FFT.
- MATLAB con acceso al puerto serie. Ajusta el puerto `COM` en el script que vas a usar y cierra el Monitor Serie de Arduino antes de ejecutarlo.

## Conexiones

| Señal del INMP441 | ESP32-S3 |
|---|---|
| VDD | 3,3 V |
| GND | GND |
| L/R | GND |
| SCK | GPIO 18 |
| WS | GPIO 17 |
| SD | GPIO 15 |

El pulsador conecta **GPIO 5 a GND** al presionarlo. Durante el análisis se mantiene silenciado el amplificador MAX98357A a través de GPIO 46.

## Cómo ejecutar las pruebas

Descarga y descomprime `etapa_2.zip`. Abre en Arduino IDE el programa correspondiente a la prueba y cárgalo en el ESP32-S3. Después, abre en MATLAB la carpeta del script indicado. La comunicación serie está configurada a **115 200 baudios**.

| Prueba | Programa del ESP32-S3 | Script de MATLAB |
|---|---|---|
| Comparar la FFT del ESP32-S3 con MATLAB | `Tarea1_FFT_ESP32.ino` | Ejecuta `tarea1_fft_referencia.m`, `tarea1_capturar_usb.m` y `tarea1_validar_esp32.m`, en ese orden. |
| Ver el espectro en vivo | `Tarea3_Analizador_ESP32.ino` | Ejecuta `tarea3_analizador_usb.m` y mantén presionado el pulsador mientras reproduces un tono. |
| Grabar audio y obtener su espectrograma | `Tarea3_Grabacion_ESP32.ino` | Ejecuta `tarea3_grabar_espectrograma.m`, sigue las indicaciones de captura y descarga la grabación. |
| Comparar ventanas | — | Ejecuta `tarea4_ventanas.m` para comparar las ventanas rectangular, Hann y Hamming con un tono de 1030 Hz. |
| Calcular los tiempos de procesamiento | `Tarea3_Analizador_ESP32.ino` | Pasa a `tarea8_analisis_desempeno.m` la ruta del archivo `*_registro.csv` generado por el analizador. |

## Parámetros y resultados

| Parámetro | Valor |
|---|---:|
| Frecuencia de muestreo | 16 kHz |
| Tamaño de la FFT | 1024 muestras |
| Separación entre puntos de la FFT | 15,625 Hz |
| Avance entre ventanas | 256 muestras (16 ms) |
| Solapamiento | 75 % |
| Error relativo de la FFT frente a MATLAB | \(7,04 \times 10^{-7}\) |
| Tiempo promedio de la FFT | 0,532 ms |
| Tiempo promedio del análisis completo | 1,166 ms (7,29 % de los 16 ms disponibles) |
| Tasa de análisis en la placa | 62,5 cuadros/s |
| Tasa de recepción en MATLAB durante la prueba | 3,99 cuadros/s |

La placa actualiza el espectro cada 256 muestras. El envío por USB se limita a unos cuatro espectros por segundo para la visualización en MATLAB.

## Detector de notas

La carpeta `tarea7_matlab/` contiene `tarea7_detector_usb.m` y `frecuencia_a_nota.m`. Estos scripts reciben la frecuencia del pico espectral y muestran la nota musical más cercana. Con el analizador incluido, la frecuencia recibida corresponde al punto de mayor magnitud de la FFT. Para reproducir la captura del informe que muestra **Fa♯5 a 759,28 Hz**, hace falta incorporar la versión del programa del ESP32-S3 que estima la frecuencia entre los puntos de la FFT.
