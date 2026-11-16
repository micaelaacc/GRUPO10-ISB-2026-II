# Laboratorio 11 — Tratamiento de señales EEG

**Curso:** Introducción a las Señales Biomédicas (ISB) · UPCH · 2026-II
**Grupo:** 10

![Infografía del laboratorio](Infografía.jpeg)

## Objetivo

Procesar los registros EEG de nuestro grupo para revisar su calidad, filtrarlos, estudiar la potencia de los ritmos cerebrales, limpiar transitorios con Wavelet-ICA y obtener una tabla de **22 características por época** lista para machine learning. Además, exploramos una clasificación y respondimos cinco preguntas de comparación.

Todo el análisis está en el cuaderno [`LAB11_EEG_GRUPO_COMPLETO.ipynb`](LAB11_EEG_GRUPO_COMPLETO.ipynb). Los archivos originales vienen incorporados (comprimidos) dentro del cuaderno, así que funciona en Colab sin montar Google Drive.

## Registros

Se grabaron cuatro condiciones con un mismo BITalino (un canal EEG frontal), en este orden:

| Archivo | Condición | Saturación (%) | Paquetes perdidos |
|---|---|---|---|
| `lectura_basal.txt` | Basal | 0.40 | 0 |
| `parpadeo.txt` | Parpadeo | 0.75 | 0 |
| `preguntas.txt` | Preguntas | 2.65 | 0 |
| `musica.txt` | Música | 3.54 | 0 |

- Frecuencia de muestreo: **1000 Hz** (Nyquist 500 Hz).
- Conversión del ADC de 10 bits a µV con la ganancia del sensor EEG de BITalino (41 782).
- Se consideró saturación todo valor en 0 o cerca de 1018.

## Parte A — Revisión de las mediciones

- **Señal cruda:** se graficaron 10 s de cada registro para detectar cambios grandes de amplitud y puntos en los límites del ADC.
- **Espectro (Welch):** como Fs = 1000 Hz, la interferencia de red aparecería en 60 Hz (no en 40 Hz como en el ejemplo de clase con Fs = 100 Hz). La relación pico de 60 Hz / vecinos fue de 0.78 a 1.30, es decir, **no hay un pico de red significativo**.
- **Decisión:** preguntas y música superan el 1 % de saturación. Se usaron los cuatro archivos, pero se retiraron los primeros 4 s y se descartaron las épocas con muestras saturadas.

## Parte B — Procesamiento

### Filtrado
Butterworth pasabanda de **1 a 45 Hz**, aplicado hacia adelante y atrás (sin desfase). El notch de 60 Hz se dejó desactivado porque no hubo pico de red y esa frecuencia ya queda fuera del pasabanda (el código permite activarlo si hiciera falta).

### Potencia relativa por bandas (%)

| Condición | Delta | Theta | Alfa | Beta | Gamma (30–45 Hz) |
|---|---|---|---|---|---|
| Basal | 62.2 | 12.2 | 7.8 | 12.6 | 2.8 |
| Parpadeo | 71.2 | 11.2 | 5.7 | 7.7 | 1.9 |
| Preguntas | 74.6 | 11.7 | 4.9 | 5.3 | 1.3 |
| Música | 77.0 | 10.1 | 4.5 | 5.1 | 1.2 |

Delta domina en todas las condiciones, y su proporción crece del basal a la música. Estas potencias son descriptivas: el montaje frontal y los artefactos oculares y musculares pueden influir en delta, beta y gamma, y por sí solas no indican estrés ni relajación.

### Limpieza con Wavelet-ICA
Como solo hay un canal, la señal se descompuso en seis sub-bandas wavelet y se aplicó FastICA sobre esas componentes virtuales, corrigiendo transitorios en las de curtosis elevada.

| Condición | Componentes corregidas | Varianza corregida (%) |
|---|---|---|
| Basal | 1, 2, 4, 5, 6 | 1.44 |
| Parpadeo | 1, 2, 4, 5, 6 | 0.07 |
| Preguntas | 1–6 | 0.26 |
| Música | 1, 2, 4, 5, 6 | 0.22 |

La corrección fue pequeña. Con un solo canal no hay información espacial, así que el método no garantiza eliminar parpadeos ni contracciones continuas.

### Épocas
Épocas de **2 s (2000 muestras)**, descartando las que tienen alguna muestra saturada. No se normalizó la señal antes de la tabla principal para conservar la amplitud en µV.

| Condición | Total | Válidas | Rechazadas |
|---|---|---|---|
| Basal | 22 | 20 | 2 |
| Parpadeo | 20 | 16 | 4 |
| Preguntas | 123 | 84 | 39 |
| Música | 69 | 53 | 16 |
| **Total** | **234** | **173** | **61** |

### 22 características por época

| Familia | Características |
|---|---|
| Potencia | 5 absolutas (log) y 5 relativas por banda |
| Cocientes | theta/beta y alfa/beta |
| Espectrales | frecuencia de pico, SEF90 y entropía espectral |
| Hjorth | actividad, movilidad y complejidad |
| Estadísticas | desviación estándar, asimetría, curtosis y pico a pico |

El entregable es un **CSV con una fila por época válida** (173 filas) con las 22 características más la condición, el archivo, el dispositivo y el tiempo.

### Clasificación exploratoria
Se probaron cinco clasificadores con validación por bloques de 10 s (para que épocas vecinas no caigan a la vez en entrenamiento y prueba) y escalado dentro de cada partición.

| Modelo | F1 macro | Desv. |
|---|---|---|
| Árbol de decisión | 0.308 | 0.101 |
| Regresión logística | 0.299 | 0.095 |
| KNN | 0.263 | 0.030 |
| Random Forest | 0.253 | 0.037 |
| SVM | 0.180 | 0.024 |

Con cuatro clases el azar es ≈ 0.25, así que el desempeño es bajo. Además, hay un solo registro por condición y un solo participante: un F1 alto podría reflejar diferencias entre sesiones, contacto de electrodos o artefactos, no estados cerebrales generalizables.

## Cuestionario final

1. **Preguntas vs. música:** potencias relativas muy parecidas (delta 38.1 vs. 36.7 %, beta 17.6 vs. 16.9 %). Al clasificar solo estas dos clases, KNN llegó a F1 = 0.544 y Árbol a 0.494. Son diferencias entre dos grabaciones concretas, no prueba de emoción o estrés.
2. **Efecto de Wavelet-ICA:** cambios mínimos en desviación estándar, pico a pico y curtosis (p. ej., curtosis en parpadeo 1.268 → 1.252). El F1 de SVM casi no cambió (0.185 sin ICA vs. 0.180 con ICA).
3. **¿Hace falta notch de 60 Hz?** No. Tras el pasabanda, la diferencia RMS con y sin notch fue de solo 0.017–0.022 µV.
4. **Normalización z-score:** elimina la escala absoluta. El F1 de SVM pasó de 0.18 a 0.297, pero se pierde la información de amplitud en µV.
5. **Duración de las épocas:** hay un compromiso entre resolución espectral y número de épocas.

| Duración | Muestras | Resolución | Épocas válidas | F1 SVM |
|---|---|---|---|---|
| 1 s | 1000 | 1.00 Hz | 390 | 0.166 |
| 2 s | 2000 | 0.50 Hz | 173 | 0.180 |
| 4 s | 4000 | 0.25 Hz | 68 | 0.149 |

## Conclusiones

- Revisar la saturación fue clave, sobre todo en preguntas y música, que perdieron más épocas.
- Con Fs = 1000 Hz el alias de 40 Hz del ejemplo de clase no aplica; tampoco hubo interferencia de red relevante, así que bastó el pasabanda de 1–45 Hz.
- Wavelet-ICA permite explorar la limpieza de un solo canal, pero su capacidad de separar artefactos es limitada.
- El resultado principal es la tabla de 22 características por época, lista para análisis posteriores.
- **Limitación principal:** un canal y un registro por condición. Sirve para aprender el procedimiento, pero no basta para atribuir las diferencias solo a la actividad cerebral ni para validar un clasificador generalizable.
