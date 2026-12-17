
---
title: Resultados
description: Análisis final.
sidebar:
  order: 3
---

<!-- EDITA: los números y las capturas son lo más valioso de esta página. -->

## Análisis

El robot recorre la casa siguiendo las paredes sin chocar, sin conocer su posición inicial consigue localizarse en unos segundos. Una vez está localizado la posición estimada acompaña a la real por las distintas habitaciones. Algunas veces converge primero en un sitio equivocado, pero la población se reinicia sola y acaba encontrando la posición correcta.

Los parámetros finales del filtro de partículas son:

| Partículas (perdido / localizado) | Rayos comparados | Peso mínimo (reinicio) | Actualización |
| --- | --- | --- | --- |
| 500 / 100 | 9 (uno cada 20°) | 0,1 | cada 20 cm o 0,2 rad |

### Ejecución completa

Las partículas empiezan repartidas por todo el suelo libre de la casa, se agrupan en pocos sitios y terminan todas encima del robot. A partir de ahí la flecha verde (estimada) va pegada a la roja (real) mientras el robot recorre la casa.

<video controls width="100%" src="https://github.com/user-attachments/assets/7a61dc38-7b48-4ca2-a24e-920b3d1a7e7f"></video>

### Varias hipótesis a la vez

Al principio varias zonas de la casa se parecen entre sí, así que quedan varios grupos de partículas. Cada uno es una posible posición del robot, y se mantienen hasta que el movimiento aporta información suficiente para descartarlos.

<img width="693" height="906" alt="varios_grupos" src="https://github.com/user-attachments/assets/f7c7d27f-7580-4e44-bb60-256450ddd8cf" />

*Varios grupos de partículas en zonas parecidas de la casa.*

### Robot localizado

Los grupos que no encajan con el láser desaparecen en la ruleta hasta que solo queda uno, encima del robot real.

<img width="693" height="906" alt="agrupadas" src="https://github.com/user-attachments/assets/c5718cf4-5ef2-48c3-9b9d-031567ea58ab" />

*Todas las partículas agrupadas encima del robot: la posición estimada coincide con la real.*

### Número de partículas adaptativo

Mientras está perdido usa 500 partículas y, en cuanto se localiza, baja a 100, por lo que cada actualización es unas 5 veces más rápida y el robot se mueve con más fluidez.

<img width="693" height="906" alt="cambio500_100" src="https://github.com/user-attachments/assets/e41d0ae6-45c5-42e7-a961-97c0b5828d07" />

*Cambio de 500 a 100 partículas en la consola al quedar localizado.*

### Reinicio de la población

Si en el sorteo inicial ninguna partícula cae cerca del robot, se agrupan en un sitio equivocado. Al seguir moviéndose, ese grupo deja de encajar con el láser, la población degenera y se reinicia al azar. En el segundo intento encuentra la posición correcta.

<video controls width="100%" src="https://github.com/user-attachments/assets/325a5269-6625-438b-be7a-daffc635e3ab"></video>

<img width="693" height="906" alt="nube_equivocada" src="https://github.com/user-attachments/assets/24b63b35-de9a-4f9e-bf4c-88f0a3bf3d6a" />

*Las partículas agrupadas en una habitación equivocada justo antes de reiniciarse.*

### Secuestro del robot

Para comprobar si el algoritmo se recupera de errores, una vez localizado muevo el robot a mano a otra zona de la casa (problema del secuestro). Las partículas siguen en la posición antigua, así que dejan de encajar con lo que ve el láser y su peso cae. La población degenera, se reinicia al azar por toda la casa y el robot vuelve a localizarse en su nueva posición.

<video controls width="100%" src="https://github.com/user-attachments/assets/46e24101-2596-4c94-9540-1a224fa2cd85"></video>
