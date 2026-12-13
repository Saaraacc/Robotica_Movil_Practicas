---
title: Resumen
description: Objetivo y enunciado.
sidebar:
  order: 1
---

<!-- EDITA: qué se pide y qué conseguiste, en pocas líneas. -->

## Objetivo

El objetivo de esta práctica es programar un robot que averigüe por sí solo dónde está dentro de una casa cuyo mapa ya conocemos. El robot cuenta con un láser de 180° y con su odometría (HAL.getOdom), que va acumulando error.

Para conseguirlo se implementa el algoritmo de localización MonteCarlo adaptativo. Se reparte una población de partículas por toda la casa, cada particula representa una posible posición y orientación del robot, con un peso. Cuando el robot se mueve, cada partícula se mueve igual según la odometría (modelo de movimiento). Después, cada una compara el láser teórico que vería desde su posición en el mapa con el láser real y así obtiene su peso (modelo de observación). Con el algoritmo de la ruleta, las partículas que más se parecen sobreviven y las demás desaparecen. Si ninguna partícula se parece a lo que ve el láser, se reinicia al azar.

Además, el número de partículas es adaptativo, cuando el robot está perdido usa muchas, y cuando está localizado usa menos para ahorrar cálculo. En cada iteración se muestra la posición estimada del robot para compararla con la real.

## Enunciado

En este apartado podemos comprobar el enunciado de la práctica a realizar:

[MonteCarlo laser-based robot localization · Robotics Academy](https://jderobot.github.io/RoboticsAcademy/exercises/MobileRobots/montecarlo_laser_loc/).


## Ficha de la práctica

| | |
| --- | --- |
| Práctica | P6 · MonteCarlo laser-based robot localization |
| Fecha de entrega | 22/12/2026 |
| Lenguaje | Python |
