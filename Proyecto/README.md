# EyeTalk

**Clasificación de movimientos oculares a partir de señales EOG registradas con BITalino para la comunicación asistida**

*EyeTalk: Eye-Movement Classification from EOG Signals Recorded with a BITalino for Assisted Communication*

Proyecto final del curso **Introducción a Señales Biomédicas** (UPCH, semestre 2026-II) · Grupo 10 · Lima, diciembre de 2026

📄 [Informe final (PDF)](Informe/Informe_Final_EyeTalk.pdf) · 🔬 [Proyecto público en Edge Impulse](https://studio.edgeimpulse.com/public/1176289/live)

---

## Resumen

La esclerosis lateral amiotrófica (ELA) quita de forma progresiva el habla y el movimiento de las manos, pero el movimiento ocular suele conservarse. **EyeTalk** es un prototipo de bajo costo que registra electrooculografía (EOG) con una placa **BITalino (r)evolution** y la usa para elegir mensajes hablados.

- Dos sensores EEG colocados como canal EOG **vertical** y **horizontal** (1000 Hz, 10 bits).
- Los cuatro integrantes grabaron **240 ventanas etiquetadas** de cuatro clases: **izquierda, derecha, parpadeo y reposo**.
- Filtrado pasabanda Butterworth de 0,1-15 Hz y notch de 60 Hz.
- En Edge Impulse, **56 características wavelet** (rbio3.1, nivel 1) por ventana de 2 s alimentan una **red neuronal densa** con dos capas ocultas (20 y 10 neuronas).
- Exactitud de **90,0 % en validación** y **81,8 % (36/44 ventanas) en prueba**, con F1 ponderado de 0,86 y área bajo la curva ROC de 0,97. La mirada a la derecha fue la clase más difícil (60 %).
- Se construyó una **interfaz para Windows** con seis mensajes hablados; por ahora detecta los gestos con umbrales calibrados.

**Palabras clave:** electrooculografía, esclerosis lateral amiotrófica, comunicación aumentativa y alternativa, BITalino, transformada wavelet, red neuronal.

## Planteamiento del problema

Una persona con ELA avanzada puede perder el habla y el uso de las manos, pero seguir entendiendo y queriendo comunicarse. Los sistemas comerciales de seguimiento ocular son costosos y dependen de cámaras, de la iluminación y de la posición de la cabeza. La EOG es una alternativa más barata, pero tiene tres dificultades técnicas:

- La señal es pequeña y se mezcla con deriva de línea base, interferencia de la red eléctrica y actividad muscular.
- La forma de onda cambia entre personas y sesiones, por lo que un umbral fijo no siempre funciona.
- El equipo disponible, un BITalino con sensores EEG, no está diseñado para EOG: su rango de entrada es de ±39,49 µV y la señal ocular puede saturarlo.

## Objetivo general

Desarrollar un prototipo que adquiera señales EOG con un BITalino, las procese y clasifique en cuatro gestos (mirada a la izquierda, mirada a la derecha, parpadeo y reposo), y ofrezca una interfaz de comunicación con mensajes de voz.

## Arquitectura

```
BITalino (r)evolution        Procesamiento               Clasificación (Edge Impulse)        Interfaz
2 sensores EEG como EOG  ->  ADC -> µV                ->  ventanas de 2 s (H y V)          ->  tablero de 6 mensajes
 A1: horizontal              pasabanda 0,1-15 Hz          wavelet rbio3.1 (56 caract.)          con voz en español
 A2: vertical                notch 60 Hz (Q = 30)         red densa 56-20-10-4                  (gestos por umbrales
 A3: referencia                                                                                  calibrados)
```

## Estructura de esta carpeta

| Carpeta | Contenido |
|---|---|
| [`Hardware/`](Hardware/README.md) | Equipo de adquisición, montaje de electrodos y protocolo experimental. |
| [`Software/`](Software/README.md) | Procesamiento de la señal, extracción de características, clasificación, interfaz de comunicación y resultados. |
| [`Informe/`](Informe/Informe_Final_EyeTalk.pdf) | Informe final en PDF. |

El planteamiento inicial del proyecto está en [Laboratorio 5](../Laboratorios/Laboratorio%205/readme.md) y el segundo avance en [Laboratorio 8](../Laboratorios/Laboratorio%208/).

## Resultados principales

| Configuración (misma división de datos) | Validación | Prueba |
|---|---|---|
| **Características espectrales (wavelet) + red densa 20/10** | **90,0 %** | **81,8 %** |
| Señal aplanada + red densa | 85,0 % | -- |
| Señal cruda + red convolucional 1D | 80,3 % | 75,8 % |
| Espectrograma + red densa | 55,0 % | -- |

Como referencia, responder siempre «reposo» (la clase más frecuente) acertaría el 45,5 % de la prueba. El detalle (prueba t, matriz de confusión y análisis de errores) está en [`Software/README.md`](Software/README.md#resultados).

## Conclusiones

- Un BITalino con dos sensores EEG, colocados como canales EOG vertical y horizontal, permite distinguir cuatro gestos oculares: el modelo acertó 81,8 % en prueba, frente a 45,5 % de la referencia.
- Con pocos datos, las características wavelet con una red densa pequeña funcionaron mejor que la señal cruda o el espectrograma.
- El principal límite es el hardware: el sensor EEG satura con los gestos oculares. Un sensor EOG o una ganancia menor permitirían separar el parpadeo simple del doble y mejorar la mirada a la derecha.
- La interfaz ya permite elegir y decir mensajes con gestos detectados por umbrales. El siguiente paso es integrar el modelo, grabar más datos con etiqueta precisa y probarlo en tiempo real con personas nuevas y, luego, con pacientes.

## Equipo

| Integrante | Aporte al proyecto |
|---|---|
| Jhamil Alessandro Soto Vera | Grabó sesiones EOG etiquetadas con el script de adquisición en Python; hizo el análisis espectral y la comparación estadística entre mirada a la izquierda y a la derecha. |
| Bárbara Kassy Zevallos Chávez | Grabó sesiones EOG etiquetadas con el script de adquisición en Python; construyó los primeros modelos en Edge Impulse y desarrolló la interfaz de escritorio EyeTalk. |
| Micaela Alejandra Caro Córdova | Grabó sesiones EOG con OpenSignals y entrenó la red neuronal final con características wavelet en Edge Impulse. |
| Franccesca Jazmín Solís Díaz | Grabó y etiquetó sesiones EOG con OpenSignals; contribuyó a la preparación de datos y al diseño del protocolo de adquisición. |

**Docente:** Moisés Meza

## Referencias

1. D. Beukelman, S. Fager, and A. Nordness, "Communication support for people with ALS," *Neurology Research International*, vol. 2011, Art. no. 714693, 2011, doi: [10.1155/2011/714693](https://doi.org/10.1155/2011/714693).
2. R. Barea, L. Boquete, J. M. Rodríguez-Ascariz, S. Ortega, and E. López, "Sensory system for implementing a human-computer interface based on electrooculography," *Sensors*, vol. 11, no. 1, pp. 310-328, 2011, doi: [10.3390/s110100310](https://doi.org/10.3390/s110100310).
3. E. Iáñez, J. M. Azorín, and C. Pérez-Vidal, "Using eye movement to control a computer: A design for a lightweight electro-oculogram electrode array and computer interface," *PLoS ONE*, vol. 8, no. 7, Art. no. e67099, 2013, doi: [10.1371/journal.pone.0067099](https://doi.org/10.1371/journal.pone.0067099).
4. A. Bulling, J. A. Ward, H. Gellersen, and G. Tröster, "Eye movement analysis for activity recognition using electrooculography," *IEEE Trans. Pattern Anal. Mach. Intell.*, vol. 33, no. 4, pp. 741-753, Apr. 2011, doi: [10.1109/TPAMI.2010.86](https://doi.org/10.1109/TPAMI.2010.86).
5. H. P. da Silva, J. Guerreiro, A. Lourenço, A. Fred, and R. Martins, "BITalino: A novel hardware framework for physiological computing," in *Proc. Int. Conf. Physiological Computing Systems (PhyCS)*, Lisbon, Portugal, 2014, pp. 246-253.
6. Edge Impulse, "EyeTalk," public project. [Online]. Available: https://studio.edgeimpulse.com/public/1176289/live
