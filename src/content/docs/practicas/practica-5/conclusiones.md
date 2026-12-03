---
title: Conclusiones
description: Logros.
sidebar:
  order: 4
---

## Logros

He conseguido programar un robot que explora un almacén por sí solo y construye un mapa de ocupación probabilístico usando únicamente la odometría y el láser. Cada celda del mapa guarda la probabilidad de estar ocupada en forma de log-odds, y se actualiza con la regla de Bayes cada vez que el láser la ve.

El robot recorre el almacén sin chocar con las paredes ni con las estanterías altas, se mete por los pasillos y busca siempre las zonas que todavía no ha explorado. Sin ruido, el mapa del almacén sale completo y limpio. Con ruido el robot sigue explorando igual de bien, pero el mapa se tuerce porque depende de la odometría.

Cada parte del algoritmo ha aportado algo concreto. Dar más peso al "ocupado" que al "libre" evitó que las paredes se borraran, y la saturación permite que el mapa se corrija si llega información nueva. Integrar solo los escaneos en los que el robot se ha movido hace que las observaciones sean independientes. Para la exploración, mirar la franja del ancho del robot en lugar de un cono le permitió entrar en los pasillos estrechos. Elegir el giro según la zona gris y las casillas visitadas lo lleva siempre hacia lo desconocido. Por último, detectar los atascos fue clave para descubrir las estanterías bajas que el láser no ve.

La principal limitación es que el mapa no corrige los errores de posición del robot, así que con mucho ruido sale deformado. Para solucionarlo haría falta localizar al robot a la vez que se construye el mapa.