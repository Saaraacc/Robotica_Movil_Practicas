---
title: Desarrollo
description: Planteamiento, lógica, decisiones y problemas encontrados.
sidebar:
  order: 2
---

<!-- EDITA: explica la idea en lenguaje natural ANTES de enseñar el código. -->

## Planteamiento

La práctica tiene dos partes que funcionan a la vez en el mismo bucle:
* Construir el mapa con lo que ve el láser.
* Explorar el almacén para que no quede ninguna zona sin ver.

En cada iteración el robot lee los sensores, actualiza el mapa si se ha movido lo suficiente y decide cómo moverse.

El robot solo cuenta con la odometría (`HAL.getOdom()`), que da su posición y orientación aunque va acumulando error, y con un láser de 360 rayos, uno por grado. En la interfaz el mapa se pinta: blanco para lo libre, negro para lo ocupado y gris para lo que aún no se conoce.

<img width="800" height="639" alt="image" src="https://github.com/user-attachments/assets/2e86e490-d2a8-4fe9-8819-4ba6d3d4bd3f" />

*Vista general: a la izquierda el plan del mapa, a la derecha el mapa que va construyendo y abajo el robot Gazebo moviéndose. Lo gris es lo que todavía no ha visto.*

## Lógica y Decisiones

### Mapa de ocupación probabilístico

El mapa es una rejilla de 970 × 1500 celdas de 4,25 cm cada una. En cada celda no se guarda si está libre u ocupada, sino la probabilidad de que esté ocupada, en forma de log-odds: l = log(p / (1 − p)). Si l vale 0 la celda es desconocida (p = 0,5), si es positivo probablemente está ocupada y si es negativo probablemente está libre. Así, la regla de Bayes se queda en una suma muy sencilla donde cada lectura nueva se añade al valor acumulado de la celda.

<img width="796" height="631" alt="evol_mapa" src="https://github.com/user-attachments/assets/5f71efec-836c-4ede-bea7-184d2ceb58f0" />

<img width="750" height="633" alt="evol_2" src="https://github.com/user-attachments/assets/4f204893-70cb-4a2f-aaf0-fcaa2f8c6619" />

*Evolución del mapa: al principio casi todo es gris y, a medida que el robot recorre el almacén, aparecen las paredes (negro) y las zonas libres (blanco).*

### Exploración

La exploración es una máquina de estados sencilla. En `AVANZAR` el robot va recto, en `GIRAR` gira sobre sí mismo hasta el nuevo rumbo y en `RETROCEDER` da marcha atrás 35 cm si se ha atascado.

<img width="941" height="527" alt="MaquinaEstados" src="https://github.com/user-attachments/assets/bd3ff5b5-b166-471c-a5b6-dd8044805f1c" />

*Máquina de estados de la exploración: El robot empieza avanzando. Gira cuando tiene un obstáculo delante o encuentra un pasillo, y retrocede si se atasca. Después de retroceder siempre gira, y cuando llega al nuevo rumbo vuelve a avanzar.*

Para saber si hay sitio delante miro la franja que va a barrer el robot (su ancho más un margen). Si hay algo a menos de 0,8 m en esa franja, decide girar.

Para elegir hacia dónde girar valora la izquierda, la derecha y la media vuelta, y se queda con la dirección libre que tenga más zona gris en el mapa y más casillas por las que todavía no ha pasado (apunta su recorrido en una cuadrícula de 1 m). En el caso de la media vuelta, solo la elige si no hay nada mejor. De esta forma conseguimos que el robot siempre se dirija hacia lo que no ha explorado.

Además, mientras avanza, cada metro mira a los lados. Si encuentra un pasillo despejado de más de 3,5 m con zona gris al fondo, gira y se mete por él (en la consola aparece `PASILLO`). Así consigue entrar entre las estanterías.

<img width="825" height="961" alt="image" src="https://github.com/user-attachments/assets/06852450-84c9-40bc-9f53-8de7dc471937" />

*El robot detecta un pasillo sin explorar a su lado y gira para entrar en él.*

## Dificultades y soluciones

* Las paredes salían en el mapa repetidas como líneas paralelas cada vez que el robot avanzaba. Haciendo pruebas, avanzando y girando y viendo qué rayos cambiaban, descubrí que el rayo 0 apunta hacia delante y no donde indicaba `minAngle`.
* Los rayos que rozaban una pared de lado la iban borrando. Entonces di más peso a la evidencia de ocupado (0,9 frente a 0,4) y dejé de marcar como libres las 2 celdas justo antes del impacto.
* Las estanterías bajas quedan por debajo del láser así que el robot no las veía y se chocaba con ellas. Para detectar estos choques, cada segundo compruebo si el robot sigue avanzando. Puede pasar que no se mueva o que las ruedas giren pero el robot no avance (lo noto porque las distancias del láser no cambian). En ese caso el robot sabe que ha chocado (en la consola aparece `ATASCADO`), da marcha atrás y guarda ese punto como peligroso para no volver a meterse ahí.
* En los pasillos estrechos, mirar un cono del láser hacía que las paredes laterales parecieran un obstáculo delante. Lo cambié por la franja del ancho del robot.
* A veces se quedaba en un rincón girando de un lado a otro. Entonces, añadí un margen extra al elegir el giro y la memoria de casillas visitadas para que no repita recorridos.
