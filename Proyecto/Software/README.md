# EyeTalk · Software, procesamiento y resultados

[← Volver al proyecto](../README.md)

## 1. Procesamiento de la señal

1. **Conversión a microvoltios** con la función de transferencia del sensor:

   V(µV) = (ADC / 2¹⁰ − 0,5) × 3,3 / 41 782 × 10⁶

2. **Filtro pasabanda Butterworth** de orden 2 entre **0,1 y 15 Hz**, que atenúa la deriva y el ruido muscular.
3. **Filtro notch de 60 Hz** (Q = 30) para la red eléctrica.

Ambos filtros se aplican en fase cero. La banda se eligió con la densidad espectral de potencia de Welch, que mostró la energía de los gestos por debajo de 15 Hz y una interferencia de 20 Hz en una grabación.

Para comprobar que la mirada a la izquierda y a la derecha producen señales distintas, se comparó la amplitud media del canal horizontal en los ocho ensayos de cada lado de un integrante, con la prueba t de Student en cinco tramos de 1 s y corrección de Bonferroni.

## 2. Extracción de características y clasificación (Edge Impulse)

Proyecto público: <https://studio.edgeimpulse.com/public/1176289/live>

| Etapa | Configuración |
|---|---|
| Ventana | 2000 ms, sin solapamiento, canales H y V |
| Bloque de procesamiento | Análisis espectral: filtro pasabajo de 3 Hz (orden 6) + transformada wavelet discreta (rbio3.1, nivel 1) |
| Características | 28 por canal (descriptores estadísticos, cruces por cero y entropía) → **56 por ventana** |
| Clasificador | Perceptrón multicapa: 56 entradas → 20 → 10 → 4 salidas |
| Entrenamiento | 100 ciclos, tasa de aprendizaje 0,0005 |

## 3. Interfaz de comunicación

Aplicación para Windows programada en **Python**, con la interfaz en **HTML y JavaScript**. Ofrece:

- Cuentas locales.
- Tablero de **seis mensajes editables** con voz en español.
- Señal en vivo desde OpenSignals (LSL).
- Calibración de 5 s por persona.
- Captura guiada de datos.

**Uso:** mirar a los lados mueve el resaltado entre los mensajes y el **doble parpadeo** confirma la selección.

> En esta versión los gestos se detectan con **umbrales calibrados**; el modelo de Edge Impulse aún no está integrado en la interfaz.

## Resultados

El modelo elegido clasificó correctamente **36 de 44 ventanas de prueba (81,8 %)**, con datos que no vio durante el entrenamiento.

### Diferencia entre izquierda y derecha

Prueba t entre la mirada a la izquierda y a la derecha, canal horizontal (8 ensayos por lado, un integrante):

| Tramo (s) | 1-2 | 1,5-2,5 | 2-3 | 2,5-3,5 | 3-4 |
|---|---|---|---|---|---|
| p | 0,001 | 0,0001 | 0,703 | < 0,0001 | 0,003 |
| p con Bonferroni (×5) | 0,007 | 0,0006 | 1,000 | < 0,0001 | 0,017 |

Cuatro de los cinco tramos muestran una diferencia significativa (p < 0,05 tras la corrección). El tramo de 2-3 s no la muestra, y tampoco el tramo completo de 1,5-3,5 s (p = 0,10). La diferencia está al inicio y al final del gesto, cuando la mirada se desplaza. Al ser datos de una sola persona, el resultado no se puede generalizar.

### Comparación de configuraciones

| Configuración | Validación | Prueba |
|---|---|---|
| **Características espectrales (wavelet) + red densa 20/10** | **90,0 %** | **81,8 %** |
| Señal aplanada + red densa | 85,0 % | -- |
| Señal cruda + red convolucional 1D | 80,3 % | 75,8 % |
| Espectrograma + red densa | 55,0 % | -- |

Las características wavelet superaron a la señal cruda en 9,7 puntos en validación y 6 puntos en prueba. El espectrograma probablemente rindió peor porque los gestos oculares tienen casi toda su energía por debajo de 3 Hz, donde un espectrograma de ventanas cortas tiene poca resolución.

### Desempeño del modelo elegido

| Métrica | Validación | Prueba |
|---|---|---|
| Exactitud | 90,0 % | 81,8 % |
| Pérdida | 0,36 | -- |
| Área bajo la curva ROC | 0,98 | 0,97 |
| F1 | 0,90 | 0,86 (ponderado) |
| Precisión | -- | 0,88 |
| Sensibilidad | -- | 0,86 |

Como referencia, responder siempre «reposo», la clase más frecuente, acertaría el 45,5 % de la prueba.

### Matriz de confusión (prueba, 44 ventanas)

«Incierto»: confianza menor a 60 %.

| Real \ Predicho | Derecha | Izquierda | Parpadeo | Reposo | Incierto |
|---|---|---|---|---|---|
| **Derecha** | **60 %** | 20 % | 0 % | 20 % | 0 % |
| **Izquierda** | 0 % | **75 %** | 0 % | 0 % | 25 % |
| **Parpadeo** | 0 % | 0 % | **81,8 %** | 0 % | 18,2 % |
| **Reposo** | 0 % | 0 % | 0 % | **90 %** | 10 % |

### Análisis de errores

- **Derecha (60 %)** fue la clase más difícil: se confundió con izquierda y con reposo. Tiene pocas ventanas (5 en prueba), así que cada error pesa 20 puntos.
- **Saturación:** los parpadeos fuertes saturan el sensor EEG. Al recortarse la señal se pierde la forma del gesto, y por eso el parpadeo simple y el doble no se pudieron separar.
- **Etiquetado aproximado:** las grabaciones de OpenSignals se etiquetaron después, por lo que algunas ventanas pueden tener el gesto desplazado o incompleto.
- **Caída de validación a prueba (90,0 % a 81,8 %):** la validación usa unas 39 ventanas y la prueba 44, así que ambas cifras tienen un margen de error amplio.

Barea et al. e Iáñez et al. lograron controlar una computadora con EOG, pero con amplificadores diseñados para esta señal, que no saturan con el movimiento ocular. Bulling et al. usaron electrodos integrados en lentes y registros más largos. El resultado de EyeTalk es más modesto, pero muestra que un kit educativo de bajo costo, con un montaje adaptado y características wavelet, ya separa cuatro gestos básicos muy por encima de la referencia de la clase mayoritaria.
