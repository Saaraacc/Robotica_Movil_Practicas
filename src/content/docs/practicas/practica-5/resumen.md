---
title: Resumen
description: Objetivo y enunciado.
sidebar:
  order: 1
---

<!-- EDITA: qué se pide y qué conseguiste, en pocas líneas. -->

## Objetivo

El objetivo de esta práctica es programar un robot que explore por sí solo una nave industrial y, a la vez, construya un mapa de ocupación de ella. El robot solo cuenta con un láser de 360° y con su odometría (`HAL.getOdom`), que va acumulando error.

El mapa es una rejilla en la que cada celda guarda la probabilidad de estar ocupada. Esa probabilidad se actualiza con cada lectura del láser siguiendo la regla de Bayes, con un mecanismo de saturación para que el mapa no se vuelva demasiado "seguro". Para explorar, el robot avanza en línea recta y decide hacia dónde girar fijándose en las zonas del mapa que todavía no conoce y en las que aún no ha recorrido.

Por último, probaremos el mismo código con distintos niveles de ruido en la odometría para ver cómo se deteriora el mapa.


## Enunciado

En este apartado podemos comprobar el enunciado de la práctica a realizar:

[Laser Mapping · Robotics Academy](https://jderobot.github.io/RoboticsAcademy/exercises/MobileRobots/laser_mapping).


## Ficha de la práctica

| | |
| --- | --- |
| Práctica | P5 · Laser Mapping |
| Fecha de entrega | 03/12/2026 |
| Lenguaje | Python |
