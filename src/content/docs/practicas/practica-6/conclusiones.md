---
title: Conclusiones
description: Logros.
sidebar:
  order: 4
---

## Logros

He conseguido programar un robot que averigua por sí solo dónde está dentro de una casa con mapa conocido, usando únicamente la odometría y el láser. Para ello he implementado el algoritmo de localización MonteCarlo adaptativo: una población de partículas, cada una con una posición, una orientación y un peso, que representa todas las posiciones posibles del robot.

El robot empieza sin saber dónde está, con las partículas repartidas por toda la casa y en unos segundos todas se agrupan encima de él. A partir de ahí la posición estimada lo acompaña mientras recorre las habitaciones siguiendo las paredes. Cuando converge en un sitio equivocado, se da cuenta solo y vuelve a empezar.

Cada parte del algoritmo ha aportado algo concreto. El modelo de movimiento mueve las partículas igual que el robot, y el ruido gaussiano evita que todas sean idénticas. En el modelo de observación, comparar varios rayos del láser teórico con el real permite distinguir la posición correcta aunque algún rayo falle por un mueble que no está en el mapa. La ruleta hace que sobrevivan las partículas que bien situadas y el reinicio permite recuperarse cuando ninguna encaja. Actualizar los pesos solo cuando el robot se ha movido lo suficiente evitó que convergiera demasiado pronto en sitios equivocados. Por último, adaptar el número de partículas (500 perdido, 100 localizado) hace que una vez localizado, cada actualización sea unas 5 veces más rápida.

La principal limitación es que el tiempo que tarda en localizarse depende de la suerte del sorteo inicial, si ninguna partícula cae cerca del robot, tiene que equivocarse y reiniciarse antes de encontrarlo. Además, las zonas de la casa que se parecen entre sí pueden confundirlo durante un rato. Para mejorarlo se podría añadir en cada iteración un pequeño porcentaje de partículas aleatorias, de forma que pudiera recuperarse sin esperar a que toda la población degenere.