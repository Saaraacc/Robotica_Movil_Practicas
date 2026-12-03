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

### Almacén pequeño sin ruido (SmallLaserMappingWarehouse)

El robot recorre todo el almacén, el mapa sale limpio con las paredes rectas y todas las estanterías en su sitio.

<video controls width="100%" src="https://github.com/user-attachments/assets/b3c5958a-1e22-4046-b266-92544d2c64dd"></video>

<img width="464" height="404" alt="image" src="https://github.com/user-attachments/assets/e9b8c9f0-41e4-49ea-8bde-5ddbb8410504" />

*Mapa final del almacén pequeño sin ruido.*

### Almacén pequeño con ruido medio (SmallLaserMappingWarehouseMediumNoise)

Se reconoce perfectamente el almacén, pero el mapa sale ligeramente torcido, las paredes no son del todo rectas ni paralelas y alguna estantería aparece con una línea doble. Es el error de la odometría, que se va acumulando mientras el robot recorre el almacén.

<video controls width="100%" src="https://github.com/user-attachments/assets/ff691b71-cdbd-4f4b-8f89-820826488cfe"></video>

<img width="486" height="397" alt="image" src="https://github.com/user-attachments/assets/36299971-b36d-43ce-ba9f-83f0e0ec6ee3" />

*Mapa final del almacén pequeño con ruido medio.*

### Almacén pequeño con ruido alto (SmallLaserMappingWarehouseHighNoise)

El mapa sale girado y con partes repetidas, porque el robot se equivoca al calcular hacia dónde mira.

<video controls width="100%" src="https://github.com/user-attachments/assets/01228bf4-2d54-46a9-baea-f3505b62a15d"></video>

<img width="500" height="458" alt="image" src="https://github.com/user-attachments/assets/34b777d5-7b27-4d55-867a-55a30385deb9" />

*Mapa final del almacén pequeño con ruido alto.*

### Almacén grande con ruido bajo (LaserMappingWarehouseLowNoise)

Vídeo en cámara rápida (la exploración duró 32 minutos). El almacén se reconoce bien, aunque algunas paredes salen dobles.

<video controls width="100%" src="https://github.com/user-attachments/assets/ccc32722-c218-493e-9b64-2df607fb73c9"></video>

<img width="574" height="865" alt="image" src="https://github.com/user-attachments/assets/e1b43133-ef66-4035-9e35-addf71b7ceab" />

*Mapa final del almacén grande con ruido bajo.*

### Almacén grande con ruido medio (LaserMappingWarehouseMediumNoise)

Vídeo en cámara rápida (la exploración duró 26 minutos). El almacén se sigue reconociendo, pero el mapa sale más torcido.

<video controls width="100%" src="https://github.com/user-attachments/assets/365161a6-0ece-4036-92d8-99b2c384d587"></video>

<img width="630" height="864" alt="image" src="https://github.com/user-attachments/assets/96edd772-9228-4d9a-b64c-cb53c419005a" />

*Mapa final del almacén grande con ruido medio.*

### Almacén grande con ruido alto (LaserMappingWarehouseHighNoise)

Vídeo en cámara rápida (la exploración duró 18 minutos). El mapa sale tan girado que el almacén ya no se reconoce, solo trozos sueltos.

<video controls width="100%" src="https://github.com/user-attachments/assets/657e1252-9b43-4a77-bf7b-9b9cb54ea9c4"></video>

<img width="668" height="863" alt="image" src="https://github.com/user-attachments/assets/856d1d92-9f6c-40bc-9ecc-cc9542e1b600" />

*Mapa final del almacén grande con ruido alto.*
