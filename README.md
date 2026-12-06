<div align="center">

<img width="1983" height="575" alt="Banner del Grupo 10" src="https://github.com/user-attachments/assets/fd00c29f-6951-4476-a79b-2710afb2b9f0" />

# Bienvenidos al Repositorio del Grupo 10

**Curso:** Introducción a Señales Biomédicas

**Ciclo:** 2026-II

</div>

Este repositorio es el espacio de trabajo colaborativo del Grupo 10 para el curso Introducción a Señales Biomédicas. Aquí se documentan los laboratorios, códigos, resultados y el proyecto final desarrollados a lo largo del ciclo.

## Proyecto final: EyeTalk

**EyeTalk: Clasificación de movimientos oculares a partir de señales EOG registradas con BITalino para la comunicación asistida**

Prototipo de bajo costo pensado para personas con esclerosis lateral amiotrófica (ELA), que pierden el habla y el movimiento de las manos pero suelen conservar el movimiento ocular. EyeTalk registra electrooculografía (EOG) con un **BITalino (r)evolution**, clasifica cuatro gestos oculares (**izquierda, derecha, parpadeo y reposo**) y los usa para elegir mensajes hablados.

| | |
|---|---|
| Adquisición | 2 sensores EEG como canales EOG vertical y horizontal, 1000 Hz, 10 bits |
| Datos | 240 ventanas etiquetadas de 2 s, grabadas por los 4 integrantes |
| Procesamiento | Pasabanda Butterworth 0,1-15 Hz + notch 60 Hz |
| Modelo | 56 características wavelet (rbio3.1) + red neuronal densa 20/10 en Edge Impulse |
| Resultado | **90,0 %** en validación · **81,8 %** en prueba (36/44) · F1 ponderado 0,86 · AUC 0,97 |
| Interfaz | Aplicación para Windows con 6 mensajes hablados (gestos detectados con umbrales calibrados) |

➡️ **[Documentación completa del proyecto](Proyecto/README.md)** · [Hardware](Proyecto/Hardware/README.md) · [Software y resultados](Proyecto/Software/README.md) · [Informe final (PDF)](Proyecto/Informe/Informe_Final_EyeTalk.pdf) · [Edge Impulse](https://studio.edgeimpulse.com/public/1176289/live)

## Estructura del repositorio

```
├── Laboratorios/            Laboratorios del curso (notebooks, datos, infografías y resúmenes)
├── Proyecto/                Proyecto final EyeTalk
│   ├── Hardware/            Equipo, montaje de electrodos y protocolo de adquisición
│   ├── Software/            Procesamiento, clasificación, interfaz y resultados
│   └── Informe/             Informe final en PDF
├── assets/equipo/           Imágenes del equipo
└── CITI program - certificados/
```

### Laboratorios

| Carpeta | Tema |
|---|---|
| [Laboratorio 1](Laboratorios/Laboratorio%201/) | Git y GitHub |
| [Laboratorio 2](Laboratorios/Laboratorio%202/Resumen.md) | Filtros digitales, transformada Z y señales biomédicas |
| [Laboratorio 3](Laboratorios/Laboratorio%203/Resumen.md) | Uso de BITalino para EMG y ECG |
| [Laboratorio 4](Laboratorios/Laboratorio%204/Resume.md) | Adquisición de ECG con BITalino y OpenSignals |
| [Laboratorio 5](Laboratorios/Laboratorio%205/readme.md) | Planteamiento del proyecto EyeTalk |
| [Laboratorio 6](Laboratorios/Laboratorio%206/README.md) | Adquisición de EEG con BITalino y OpenSignals |
| [Laboratorio 7](Laboratorios/Laboratorio%207/Resumen.md) | Filtros adaptativos y transformada wavelet |
| [Laboratorio 8](Laboratorios/Laboratorio%208/) | Avance de proyecto 2 |
| [Laboratorio 9](Laboratorios/Laboratorio%209/readme.md) | Procesamiento y análisis de señales EMG |
| [Laboratorio 10](Laboratorios/Laboratorio%2010/readme.md) | Extracción de características y clasificación de señales ECG |
| [Laboratorio 11](Laboratorios/Laboratorio%2011/Resumen.md) | Tratamiento de señales EEG |

## Nuestro equipo

<table align="center">
  <tr>
    <td align="center" valign="top" width="25%"><img src="assets/equipo/micaela.png" width="130" height="130" alt="Foto de Micaela"/></td>
    <td align="center" valign="top" width="25%"><img src="assets/equipo/franccesca.svg" width="130" height="130" alt="Iniciales de Franccesca"/></td>
    <td align="center" valign="top" width="25%"><img src="assets/equipo/jhamil.png" width="130" height="130" alt="Foto de Jhamil"/></td>
    <td align="center" valign="top" width="25%"><img src="assets/equipo/barbara.png" width="130" height="130" alt="Foto de Bárbara"/></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="25%"><b>Micaela Alejandra Caro Córdova</b></td>
    <td align="center" valign="top" width="25%"><b>Franccesca Jazmín Solís Díaz</b></td>
    <td align="center" valign="top" width="25%"><b>Jhamil Alessandro Soto Vera</b></td>
    <td align="center" valign="top" width="25%"><b>Bárbara Kassy Zevallos Chávez</b></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="25%"><i>Grabó sesiones con OpenSignals y entrenó la red neuronal final.</i></td>
    <td align="center" valign="top" width="25%"><i>Grabó y etiquetó sesiones; apoyó en los datos y el protocolo.</i></td>
    <td align="center" valign="top" width="25%"><i>Grabó sesiones con Python; hizo el análisis espectral y estadístico.</i></td>
    <td align="center" valign="top" width="25%"><i>Grabó sesiones con Python; hizo los primeros modelos y la interfaz.</i></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="25%"><a href="mailto:micaela.caro@upch.pe">micaela.caro@upch.pe</a></td>
    <td align="center" valign="top" width="25%"><a href="mailto:franccesca.solis@upch.pe">franccesca.solis@upch.pe</a></td>
    <td align="center" valign="top" width="25%"><a href="mailto:jhamil.soto@upch.pe">jhamil.soto@upch.pe</a></td>
    <td align="center" valign="top" width="25%"><a href="mailto:barbara.zevallos@upch.pe">barbara.zevallos@upch.pe</a></td>
  </tr>
</table>

Estudiantes de pregrado de la Universidad Peruana Cayetano Heredia (UPCH), Lima, Perú.

## Docentes del curso
- Moises Stevend Meza Rodriguez
- Jose Alonso Cáceres del Aguila
