---
title: "01 · La neurona como sistema dinámico"
layout: default
nav_order: 2
permalink: /neurona/
---
# 01 · La neurona como sistema dinámico

Este módulo construye modelos de una sola neurona, del más simple al más fiel a la biología. La idea que los une es que el voltaje de la membrana es una variable que cambia en el tiempo según una ecuación diferencial: la neurona es un **sistema dinámico**.

## Objetivos del módulo

Al terminar podrás escribir y simular la ecuación de una membrana pasiva, construir un modelo de integra y dispara, analizar trenes de espigas, explicar el potencial de acción con el modelo de Hodgkin–Huxley y leer el comportamiento de una neurona en un plano de fase.

## Secuencia de clases

1. La membrana como circuito: potencial de reposo, capacitancia y constante de tiempo.
2. Integra y dispara con fuga: umbral, reinicio y curva frecuencia–corriente.
3. Trenes de espigas: tasa de disparo, intervalos entre espigas y procesos de Poisson.
4. Hodgkin–Huxley: canales de sodio y potasio y el potencial de acción.
5. Planos de fase: FitzHugh–Nagumo, puntos fijos y bifurcaciones.
6. Sinapsis y pares de neuronas: conductancias sinápticas, excitación e inhibición.

## Convención de cada clase

Objetivos → intuición biológica → modelo matemático → ejemplo a mano → simulación en código → ejercicios → respuestas → conexión con la investigación.

## Unidades

Usamos milivoltios (mV), milisegundos (ms), megaohmios (MΩ), nanoamperios (nA) y nanofaradios (nF). Con ellas, MΩ · nA = mV y MΩ · nF = ms, así que las ecuaciones no necesitan factores de conversión.

**Clases disponibles**

- [01 La membrana como circuito]({{ "/neurona/membrana-como-circuito/" | relative_url }})
- [02 Integra y dispara con fuga]({{ "/neurona/integra-y-dispara/" | relative_url }})
- [03 Trenes de espigas y tasa de disparo]({{ "/neurona/trenes-de-espigas/" | relative_url }})
- [04 Hodgkin–Huxley y el potencial de acción]({{ "/neurona/hodgkin-huxley/" | relative_url }})
- [05 Planos de fase y bifurcaciones]({{ "/neurona/planos-de-fase/" | relative_url }})
- [06 Sinapsis y pares de neuronas]({{ "/neurona/sinapsis-y-pares/" | relative_url }})

Cada clase incluye lecturas gratuitas específicas y libros comerciales opcionales. No necesitas comprar libros para seguir el curso.

[Ir a la primera clase]({{ "/neurona/membrana-como-circuito/" | relative_url }})

Al terminar el módulo, sigue con [02 · Codificación neuronal]({{ "/codificacion/" | relative_url }}).
