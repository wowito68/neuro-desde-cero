---
title: "02 · Codificación neuronal"
layout: default
nav_order: 3
permalink: /codificacion/
---
# 02 · Codificación neuronal

El módulo 01 explicó cómo produce espigas una neurona. Este módulo pregunta qué dicen esas espigas: cómo depende la respuesta de una neurona del estímulo, cómo se puede leer el estímulo a partir de la actividad de muchas neuronas y cuánta información cabe en un tren de espigas.

## Objetivos del módulo

Al terminar podrás describir una neurona con su curva de sintonía, medir qué tan bien distingue dos estímulos, decodificar un estímulo a partir de una población con el vector poblacional y con máxima verosimilitud, y calcular en bits la información que lleva un conteo de espigas.

## Secuencia de clases

1. Curvas de sintonía: respuesta media, variabilidad de Poisson y discriminación.
2. Decodificación de poblaciones: vector poblacional y máxima verosimilitud.
3. Información: entropía, ruido e información mutua de un conteo de espigas.
4. Variabilidad y correlaciones: factor de Fano y ruido compartido entre neuronas.
5. Codificación temporal: cuándo importa el momento exacto de cada espiga.

## Convención de cada clase

Objetivos → intuición biológica → modelo matemático → ejemplo a mano → simulación en código → ejercicios → respuestas → conexión con la investigación.

## Notación

Usamos s para el estímulo, r(s) para la tasa media en espigas por segundo (Hz), T para la ventana de conteo en segundos y n para el número de espigas contadas. Con un proceso de Poisson, el conteo tiene media r(s) · T y varianza igual a la media.

**Clases disponibles**

- [01 Curvas de sintonía]({{ "/codificacion/curvas-de-sintonia/" | relative_url }})
- [02 Decodificación de poblaciones]({{ "/codificacion/decodificacion/" | relative_url }})
- [03 Información en las espigas]({{ "/codificacion/informacion/" | relative_url }})
- [04 Variabilidad y correlaciones]({{ "/codificacion/variabilidad-y-correlaciones/" | relative_url }})
- [05 Codificación temporal]({{ "/codificacion/codificacion-temporal/" | relative_url }})

Cada clase incluye lecturas gratuitas específicas y libros comerciales opcionales. No necesitas comprar libros para seguir el curso.

[Ir a la primera clase]({{ "/codificacion/curvas-de-sintonia/" | relative_url }})
