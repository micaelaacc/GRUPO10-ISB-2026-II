# EyeTalk · Hardware y adquisición

[← Volver al proyecto](../README.md)

## Equipo de adquisición

| Especificación | Valor |
|---|---|
| Placa | BITalino (r)evolution |
| Sensores | 2 sensores EEG |
| Frecuencia de muestreo | 1000 Hz |
| Resolución del ADC | 10 bits |
| Rango de entrada | ±39,49 µV |
| Ancho de banda | 0,8-48 Hz |
| Ganancia | 41 782 |
| Software | Python y OpenSignals |

> El BITalino con sensores EEG no está diseñado para EOG: su rango de entrada es de ±39,49 µV y la señal ocular puede saturarlo.

## Montaje de los electrodos

El montaje se adaptó de la disposición clásica de EOG, con **todos los electrodos del mismo lado del rostro**:

| Canal | Ubicación | Uso |
|---|---|---|
| **A1** · horizontal | Entre el ojo y la oreja | Mirada a la izquierda y a la derecha |
| **A2** · vertical | En la frente, sobre la ceja | Parpadeos |
| **A3** · referencia | Detrás de la oreja | Referencia |

Esta adaptación se hizo porque, con el montaje clásico, el sensor se saturaba incluso en reposo. La Figura 1 del [informe final](../Informe/Informe_Final_EyeTalk.pdf) muestra el montaje sobre una integrante del equipo.

## Protocolo experimental

- Participaron los **cuatro integrantes** del equipo.
- Cada sesión tuvo **32 ensayos de 7 s**: 2 s de gesto ocular, 3 s de retorno al centro y 2 s de reposo.
- Ocho repeticiones de cada gesto: mirada a la derecha, mirada a la izquierda, parpadeo fuerte y doble parpadeo.
- Dos integrantes grabaron con un programa propio en Python, que guarda la etiqueta del gesto en cada muestra; las otras dos grabaron con OpenSignals, y sus ventanas se etiquetaron después según la forma de la señal.

Como el sensor saturaba con ambos tipos de parpadeo, el parpadeo simple y el doble se unieron en una sola clase, y el reposo se tomó de los tramos sin gesto.

## Conjunto de datos

| Clase | Ventanas |
|---|---|
| Izquierda | 34 |
| Derecha | 32 |
| Parpadeo | 68 |
| Reposo | 106 |
| **Total** | **240** |

División: **196 ventanas para entrenamiento** (20 % de ellas para validación) y **44 para prueba**.
