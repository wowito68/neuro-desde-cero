---
title: "01 · La membrana como circuito"
layout: default
nav_order: 1
permalink: /neurona/membrana-como-circuito/
parent: "01 · La neurona como sistema dinámico"
---
# 01 · La membrana como circuito

**Duración sugerida:** 75–90 minutos.

**Requisitos previos:** derivadas y la función exponencial; Python básico.

**Herramientas:** papel y calculadora; Python opcional.

## Qué aprenderás

- Explicar de dónde viene el potencial de reposo de una neurona.
- Representar la membrana como un circuito con un capacitor y una resistencia.
- Escribir la ecuación diferencial del voltaje de una membrana pasiva.
- Calcular el voltaje de equilibrio y la constante de tiempo.
- Simular la ecuación con el método de Euler y compararla con la solución exacta.

## 1. Intuición biológica: una membrana que separa cargas

Una neurona está envuelta por una membrana delgada que separa dos soluciones con iones disueltos: dentro abunda el potasio (K⁺) y fuera, el sodio (Na⁺) y el cloruro (Cl⁻). Unas proteínas, las bombas de sodio y potasio, mantienen esas diferencias de concentración gastando energía. Otras, los **canales iónicos**, dejan pasar ciertos iones.

En reposo, la membrana deja pasar sobre todo potasio. El potasio tiende a salir a favor de su concentración, y cada ion que sale deja el interior un poco más negativo. El equilibrio entre esa tendencia y la atracción eléctrica produce un **potencial de reposo** de alrededor de −70 mV: el interior es más negativo que el exterior. El valor exacto depende del tipo de neurona y suele estar entre −60 y −80 mV.

Todo el módulo trata de cómo cambia ese voltaje cuando llega corriente a la neurona.

## 2. El modelo: un capacitor y una resistencia en paralelo

Como primera aproximación, la membrana se comporta como un circuito eléctrico sencillo:

- La bicapa de lípidos separa cargas como un **capacitor**, de capacitancia C. Para cambiar su voltaje hay que moverle carga, y eso toma tiempo.
- Los canales siempre abiertos dejan escapar corriente como una **resistencia** R, llamada resistencia de membrana o de fuga.
- Esa corriente de fuga empuja el voltaje hacia un valor fijo, el **potencial de reposo** o de fuga, E_L.
- Un experimentador, o una sinapsis, puede inyectar una corriente externa I.

Con la ley de Ohm y la definición de capacitancia, la conservación de la carga da:

$$
C\,\frac{dV}{dt} = -\frac{V - E_L}{R} + I
$$

Multiplicando por R y llamando **τ = R·C** a la constante de tiempo:

$$
\tau\,\frac{dV}{dt} = -(V - E_L) + R\,I
$$

Léela término a término. Si V está por encima de E_L, el primer término es negativo y el voltaje baja; si está por debajo, sube: la fuga siempre lo devuelve al reposo. El término R·I empuja el voltaje en la dirección de la corriente. Este modelo se llama **membrana pasiva** porque todavía no incluye los canales que producen el potencial de acción.

## 3. Equilibrio y constante de tiempo

Con una corriente constante, el voltaje deja de cambiar cuando dV/dt = 0. Despejando:

$$
V_\infty = E_L + R\,I
$$

Usaremos estos valores típicos durante todo el módulo:

<table header-row="true">
<tr>
<td>Parámetro</td>
<td>Valor</td>
</tr>
<tr>
<td>E_L</td>
<td>−70 mV</td>
</tr>
<tr>
<td>R</td>
<td>10 MΩ</td>
</tr>
<tr>
<td>C</td>
<td>1 nF</td>
</tr>
<tr>
<td>τ = R·C</td>
<td>10 ms</td>
</tr>
</table>

Con I = 1.5 nA, R·I = 15 mV y el voltaje se estabiliza en V∞ = −70 + 15 = −55 mV.

¿Qué tan rápido llega? Si parte del reposo cuando se enciende la corriente, la solución exacta de la ecuación es:

$$
V(t) = E_L + R\,I\left(1 - e^{-t/\tau}\right)
$$

Puedes comprobarla derivando: dV/dt = (R·I/τ) · e^(−t/τ), y al sustituir en la ecuación ambos lados coinciden. Después de un tiempo τ el voltaje ha recorrido 1 − e⁻¹ ≈ 63 % del camino: en t = 10 ms vale −70 + 15 · 0.632 ≈ −60.5 mV. Después de 5τ está prácticamente en el equilibrio. La constante de tiempo dice cuánto tarda la membrana en **olvidar** su estado anterior; por eso suma entradas que llegan juntas en el tiempo y no las que llegan separadas.

## 4. Simulación: el método de Euler

Casi ninguna ecuación de neurociencia tiene una solución exacta tan simple. Necesitamos simularlas. La idea más directa sale de la definición de derivada: si dV/dt es la tasa de cambio, en un intervalo pequeño Δt el voltaje cambia aproximadamente Δt · dV/dt.

$$
\begin{aligned}
V(t + \Delta t) &\approx V(t) + \Delta t\,\frac{dV}{dt} \\
&= V(t) + \Delta t\,\frac{-\bigl(V(t) - E_L\bigr) + R\,I}{\tau}
\end{aligned}
$$

Repetimos ese paso miles de veces. Es el **método de Euler**: sencillo, fácil de leer y suficiente si Δt es pequeño comparado con τ. Con Δt = 0.1 ms damos 100 pasos por cada constante de tiempo.

## 5. Ejemplo en Python sin dependencias

```python
import math

E_L, R, tau = -70.0, 10.0, 10.0  # mV, MΩ, ms
I = 1.5                          # nA
dt, T = 0.1, 50.0                # ms

V = E_L
for paso in range(1, int(round(T / dt)) + 1):
    dVdt = (-(V - E_L) + R * I) / tau
    V = V + dt * dVdt
    t = paso * dt
    if paso in (100, 200, 500):  # t = 10, 20 y 50 ms
        exacto = E_L + R * I * (1 - math.exp(-t / tau))
        print(f"t={t:4.0f} ms  Euler={V:7.2f}  exacto={exacto:7.2f}")

# t=  10 ms  Euler= -60.49  exacto= -60.52
# t=  20 ms  Euler= -57.01  exacto= -57.03
# t=  50 ms  Euler= -55.10  exacto= -55.10
```

La diferencia entre Euler y la solución exacta es de unas centésimas de milivoltio. Si aumentas dt a 1 ms el error crece; si dt supera τ, la simulación oscila alrededor del equilibrio, y si supera 2τ, diverge. Elegir el paso de integración es la primera decisión de cualquier simulación; más adelante veremos métodos más precisos, como Runge–Kutta.

## 6. Ejercicios

1. Una neurona tiene R = 50 MΩ y C = 0.2 nF. ¿Cuál es su constante de tiempo?
2. Con los parámetros de la tabla, ¿en qué voltaje se estabiliza la membrana si I = −0.5 nA?
3. Con I = 1.5 nA, ¿cuánto vale V en t = 5 ms según la solución exacta?
4. ¿Cuánto tiempo tarda el voltaje en recorrer la mitad del camino hacia V∞?
5. Comprueba que MΩ · nA da mV y que MΩ · nF da ms.
6. Si apagas la corriente cuando V = −55 mV, ¿qué hace el voltaje después? Escribe la solución.

## 7. Respuestas razonadas

1. τ = 50 · 0.2 = 10 ms.
2. V∞ = −70 + 10 · (−0.5) = −75 mV. Una corriente negativa **hiperpolariza** la membrana.
3. V = −70 + 15 · (1 − e^(−0.5)) ≈ −70 + 15 · 0.393 ≈ −64.1 mV.
4. 1 − e^(−t/τ) = 0.5 implica t = τ · ln 2 ≈ 6.93 ms.
5. Mega es 10⁶ y nano es 10⁻⁹: MΩ · nA = 10⁻³ V = 1 mV, y MΩ · nF = 10⁻³ s = 1 ms.
6. Sin corriente, el equilibrio vuelve a ser E_L. El voltaje decae exponencialmente: V(t) = −70 + 15 · e^(−t/τ), midiendo t desde que se apaga la corriente.

## 8. Conexión con la investigación

El modelo pasivo describe bien la respuesta de una neurona a corrientes pequeñas, y los experimentos con electrodos (*patch clamp*) miden R y τ de esta forma. Sus límites son claros: una neurona real tiene dendritas extensas donde el voltaje varía de un punto a otro, y canales que cambian con el voltaje. La próxima clase añade la pieza mínima que falta para producir espigas: un umbral.

## Recursos para profundizar

**Gratuitos**

- [Gerstner, Kistler, Naud y Paninski, ](https://neuronaldynamics.epfl.ch/online/index.html)[*Neuronal Dynamics*](https://neuronaldynamics.epfl.ch/online/index.html) — libro en línea gratuito; el capítulo 1 desarrolla la membrana pasiva y el integra y dispara (inglés).
- [Neuromatch Academy: Computational Neuroscience](https://compneuro.neuromatch.io/) — curso abierto con cuadernos de Python; el tutorial de modelos de neurona simula esta misma ecuación (inglés).

**Libros comerciales opcionales**

- [Dayan y Abbott, ](https://mitpressbookstore.mit.edu/book/9780262541855)[*Theoretical Neuroscience*](https://mitpressbookstore.mit.edu/book/9780262541855) — el capítulo 5 trata la membrana y los modelos de neurona.
- [Kandel et al., ](https://www.mheducation.com/highered/mhp/product/principles-neural-science-sixth-edition.html)[*Principles of Neural Science*](https://www.mheducation.com/highered/mhp/product/principles-neural-science-sixth-edition.html)[, 6.ª ed.](https://www.mheducation.com/highered/mhp/product/principles-neural-science-sixth-edition.html) — referencia de biología para el potencial de reposo y los canales iónicos. Ambos son complementarios.
