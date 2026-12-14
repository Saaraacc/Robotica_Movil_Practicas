---
title: Desarrollo
description: Planteamiento, lógica, decisiones y problemas encontrados.
sidebar:
  order: 2
---

<!-- EDITA: explica la idea en lenguaje natural ANTES de enseñar el código. -->

## Planteamiento

El robot está en una casa cuyo mapa conocemos, pero no sabe en qué punto de ella se encuentra. Para averiguarlo uso un filtro de partículas que son muchas "suposiciones" repartidas por la casa, cada una con una posición, una orientación y un peso que indica lo creíble que es.

En cada iteración el robot se mueve y las partículas hacen el mismo movimiento, de vez en cuando se comparan con lo que ve el láser. Las que encajan sobreviven y las que no, desaparecen. Al final todas acaban juntas encima del robot real.

El robot solo cuenta con la odometría (`HAL.getOdom()`), que acumula error, y con un láser de 180 rayos. En la interfaz las partículas se pintan en azul, la posición estimada con una flecha verde y la real con una roja.

<img width="693" height="906" alt="inicio" src="https://github.com/user-attachments/assets/4617ba54-7180-4f36-87d6-9bc4db7649a0" />

*Al empezar, las partículas están repartidas al azar por todo el suelo libre de la casa: el robot todavía no sabe dónde está.*

## Lógica y Decisiones

### Mapa y láser teórico

El mapa es una imagen de 1012 × 1012 píxeles donde el negro es pared y el blanco suelo libre. Comprobando con `poseToMap` descubrí que 1 metro son 101 píxeles (cada píxel = 1 cm (aprox)), y con eso escribí una función para pasar de coordenadas del mundo a fila y columna de la imagen.

Para saber qué vería el láser desde una partícula, lanzo un rayo desde su posición y avanzo de 5 en 5 cm hasta encontrar un píxel negro. Esa distancia es el láser teórico.

### Modelo de movimiento

En cada iteración calculo con la odometría cuánto ha avanzado y cuánto ha girado el robot. Cada partícula hace ese mismo avance y giro pero en su propia dirección, sumando un poco de ruido gaussiano para que no todas se muevan exactamente igual.

Al principio y para hacer la prueba, puse solo 4 partículas en la posición real del robot mirando al norte, sur, este y oeste.

<img width="322" height="434" alt="4_particulas" src="https://github.com/user-attachments/assets/edb9d400-d7bd-41c2-87b4-d56b2232676c" />

*Prueba del modelo de movimiento: la partícula con la orientación correcta (flecha verde) va pegada al robot, y las otras tres hacen el mismo recorrido pero girado.*

### Modelo de observación

Para dar peso a una partícula comparo 9 rayos (uno cada 20°) de su láser teórico con los mismos rayos del láser real. Hago la media de las diferencias y el peso es `e^(−error / 0,5)`, si se parecen mucho el peso es cercano a 1 y si no, cercano a 0.

<img width="322" height="434" alt="modelo_pesos" src="https://github.com/user-attachments/assets/1f598be3-a2f8-4710-aada-d4098403f9de" />

*Pesos de las 4 partículas de prueba: la que está en la posición correcta tiene un peso unas 10 veces mayor que las demás.*

### Ruleta y reinicio

Para crear la nueva población uso el algoritmo de la ruleta, donde cada partícula tiene una casilla tan ancha como su peso y se tira la bola tantas veces como partículas quiero. Así, las buenas se copian muchas veces y las malas desaparecen. A cada copia le sumo un poco de ruido (ruido térmico) para que no salgan todas idénticas.

Si la mejor partícula tiene un peso menor que 0.1, la población ha degenerado, lo que significa que ninguna está cerca del robot. En ese caso las reinicio todas al azar.

### Número de partículas adaptativo

Mido la dispersión, es decir, la distancia media de las partículas a la posición estimada. Si es menor de 40 cm el robot está localizado y uso 100 partículas. En caso contrario o si se reinicia, uso 500. La posición estimada es la media de las partículas ponderada por su peso.

### Movimiento del robot

Para que el robot recorra la casa sin chocar sigue la pared de su derecha a unos 50 cm con un control proporcional. Si tiene algo delante gira a la izquierda, y si pierde la pared hace una curva cerrada a la derecha para buscarla, lo que le permite entrar en las habitaciones.

## Dificultades y soluciones

* Los bumpers están desactivados. Al principio miraba solo el rayo central para no chocar, pero el robot se chocaba con las esquinas así que lo cambié por un abanico de rayos delante.
* Al principio implemente un movimiento aleatorio pero el robot se quedaba siempre en el salón. Cambié el movimiento para que siga siempre la pared derecha, así recorre casi toda la casa.
* Las partículas no se dibujaban hasta que convertí sus valores a `float` antes de mandarlas a `showParticles`.
* Al principio las partículas se juntaban enseguida en un sitio equivocado porque hacía la ruleta en cada iteración. Lo solucioné actualizando los pesos solo cuando el robot ha avanzado 20 cm o girado 0,2 rad, y usando más partículas al principio.
