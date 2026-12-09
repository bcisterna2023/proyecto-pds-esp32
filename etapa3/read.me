# Etapa 3 · Filtros digitales FIR e IIR

En esta etapa diseñamos en MATLAB dos filtros pasabajos y los implementamos en el ESP32-S3. La placa recibe audio del micrófono INMP441, aplica el filtro seleccionado y reproduce la salida mediante el amplificador MAX98357A. El Monitor Serie muestra la atenuación y el tiempo de cálculo del filtro.

## Archivos

Descarga y descomprime `etapa_3.zip`.

| Archivo | Función |
|---|---|
| `configuracion_etapa3.m` | Define la frecuencia de muestreo y las especificaciones de diseño. |
| `ejecutar_todo_etapa3.m` | Ejecuta el diseño y genera los resultados teóricos de ambos filtros. |
| `Etapa3_Filtros_ESP32/Etapa3_Filtros_ESP32.ino` | Programa de captura, filtrado y reproducción en el ESP32-S3. |
| `Etapa3_Filtros_ESP32/coeficientes_filtros.h` | Coeficientes exportados desde MATLAB. El `.ino` incluido contiene su propia copia de estos valores. |

## Conexiones

| Módulo | Señal | Conexión |
|---|---|---|
| INMP441 | VDD | 3,3 V |
| INMP441 | GND y L/R | GND |
| INMP441 | SCK / WS / SD | GPIO 18 / 17 / 15 |
| MAX98357A | BCLK / LRC / DIN | GPIO 9 / 8 / 16 |
| MAX98357A | SD (habilitación) | GPIO 46 |
| MAX98357A | VIN / GND | 5 V / GND |
| Pulsador | Terminales | GPIO 5 y GND |

Usa una tierra común. El pulsador es activo en nivel bajo y se mantiene presionado durante la prueba para habilitar el audio. El reloj **BCLK del MAX98357A va al GPIO 9** en esta etapa.

## Diseño en MATLAB

Abre en MATLAB la carpeta descomprimida y ejecuta `ejecutar_todo_etapa3.m`. El diseño usa las ecuaciones implementadas en los scripts sin requerir Signal Processing Toolbox.

| Parámetro | Valor |
|---|---:|
| Frecuencia de muestreo | 16 kHz |
| Borde de banda de paso | 800 Hz |
| Inicio de banda de rechazo | 2000 Hz |
| Variación máxima en banda de paso | 1 dB |
| Atenuación mínima de diseño en rechazo | 40 dB |

El **FIR de orden 44** usa una ventana Hamming y tiene 45 coeficientes simétricos. Su fase es lineal y su retardo de grupo es de 22 muestras (1,375 ms). El **IIR Butterworth de orden 6** se obtiene mediante la transformada bilineal y se implementa como tres secciones de segundo orden en cascada.

## Cómo ejecutar la prueba en el ESP32-S3

1. Abre `Etapa3_Filtros_ESP32.ino` en Arduino IDE, selecciona la placa ESP32-S3 y carga el programa.
2. Abre el Monitor Serie a **115 200 baudios**. Envía `0` para pasar el audio sin aplicar el FIR ni el IIR, `1` para seleccionar el FIR o `2` para seleccionar el IIR. Puedes ajustar el volumen de salida con `+` y `-`.
3. Reproduce un tono de **500 Hz** cerca del micrófono y mantén presionado el pulsador. Anota la atenuación que muestra el Monitor Serie para cada filtro.
4. Repite con un tono de **2000 Hz**. En las mediciones del informe se descartó la primera lectura de cada pulsación antes de calcular el promedio.

La atenuación se calcula como \(20\log_{10}(\mathrm{RMS}_{entrada}/\mathrm{RMS}_{salida})\) a partir de las muestras antes y después del filtro. El tiempo informado corresponde al cálculo del filtro para **256 muestras**, con **16 ms disponibles por bloque**.

## Resultados de la prueba

| Resultado | FIR Hamming | IIR Butterworth |
|---|---:|---:|
| Atenuación medida a 500 Hz | −0,03 dB | +0,01 dB |
| Atenuación teórica a 2000 Hz | 51,24 dB | 44,23 dB |
| Atenuación promedio medida a 2000 Hz | 40,06 dB | 33,51 dB |
| Tiempo de filtrado por bloque | 2,053 ms | 0,136 ms |

A 2000 Hz, el FIR alcanzó la meta de 40 dB en promedio, con dos de cuatro lecturas sobre la meta. Ambos filtros procesaron cada bloque dentro de los 16 ms disponibles. El IIR necesitó menos tiempo de cálculo.
