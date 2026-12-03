---
title: Resultados
description: Análisis final.
sidebar:
  order: 3
---

<!-- EDITA: los números y las capturas son lo más valioso de esta página. -->

## Análisis

El robot recorre el almacén sin chocar con las paredes ni con las estanterías altas y construye el mapa completo. En algún rincón se queda unos segundos girando, pero siempre acaba saliendo solo y sigue explorando.

Los parámetros finales del mapa son:

| P(ocupada) si choca | P(ocupada) si atraviesa | Saturación | Avance mín. entre escaneos | Giro mín. entre escaneos | Rango libre sin impacto |
| --- | --- | --- | --- | --- | --- |
| 0,9 (+2,2) | 0,4 (−0,4) | ±4 (p entre 0,02 y 0,98) | 15 cm | 10° | 4 m |

Y los de la exploración:

| V | W | Distancia de frenado | Ancho de la franja | Retroceso | Casillas visitadas |
| --- | --- | --- | --- | --- | --- |
| 0,6 m/s | 0,8 rad/s | 0,8 m | 0,8 m | 35 cm o 2,5 s | 1 m |

El mapa del almacén pequeño sin ruido queda completo en unos 3 minutos.

### Almacén pequeño sin ruido (SmallLaserMappingWareHouse)

El robot recorre todo el almacén, el mapa sale limpio con las paredes rectas y todas las estanterías en su sitio.

videooooo

fotoooooooo

*Mapa final del almacén pequeño sin ruido.*

### Almacén pequeño con ruido medio (SmallLaserMapingWarehouseMediumNoise)

Se reconoce perfectamente el almacén, pero el mapa sale ligeramente torcido, las paredes no son del todo rectas ni paralelas y alguna estantería aparece con una línea doble. Es el error de la odometría, que se va acumulando mientras el robot recorre el almacén.

videooooooo

fotoooooo

*Mapa final del almacén pequeño con ruido medio.*

### Almacén pequeño con ruido alto (SmallLaserMappingWarehouseHighNoise)

El mapa sale girado y con partes repetidas, porque el robot se equivoca al calcular hacia dónde mira.

videooooo

fotooo

*Mapa final del almacén pequeño con ruido alto.*

### Almacén grande con ruido bajo (LaserMappingWarehouseLowNoise)

Vídeo en cámara rápida (la exploración duró 32 minutos). El almacén se reconoce bien, aunque algunas paredes salen dobles.

videooooo

fotoooo

*Mapa final del almacén grande con ruido bajo.*

### Almacén grande con ruido medio (LaserMappingWarehouseMediumNoise)

Vídeo en cámara rápida (la exploración duró 26 minutos). El almacén se sigue reconociendo, pero el mapa sale más torcido.

videooooooo

fotooooo

*Mapa final del almacén grande con ruido medio.*

### Almacén grande con ruido alto (LaserMappingWarehouseHighNoise)

Vídeo en cámara rápida (la exploración duró 18 minutos). El mapa sale tan girado que el almacén ya no se reconoce, solo trozos sueltos.

videooooo

fotooooo

*Mapa final del almacén grande con ruido alto.*