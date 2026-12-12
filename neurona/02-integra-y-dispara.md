---
title: "02 · Integra y dispara con fuga"
layout: default
nav_order: 2
permalink: /neurona/integra-y-dispara/
parent: "01 · La neurona como sistema dinámico"
---
# 02 · Integra y dispara con fuga

**Duración sugerida:** 90–110 minutos.

**Requisitos previos:** clase 01; logaritmo natural.

**Herramientas:** papel y calculadora; Python opcional.

## Qué aprenderás

- Describir el potencial de acción como un evento todo o nada.
- Añadir un umbral y un reinicio a la membrana pasiva para obtener el modelo de integra y dispara con fuga.
- Calcular la corriente mínima que hace disparar a la neurona.
- Deducir la frecuencia de disparo para una corriente constante y construir la curva frecuencia–corriente.
- Simular el modelo y explicar por qué la simulación y la fórmula difieren un poco.

## 1. Intuición biológica: espigas todo o nada

Si inyectas suficiente corriente en una neurona real, su voltaje no se queda en un equilibrio: cuando pasa de cierto valor, alrededor de −50 mV en muchas neuronas, se dispara un **potencial de acción**. El voltaje sube hasta unos +30 mV en menos de un milisegundo y regresa casi igual de rápido. A ese evento se le llama también **espiga** (*spike*).

Las espigas de una misma neurona tienen casi siempre la misma forma. Lo que cambia con el estímulo es **cuántas** hay y **cuándo** ocurren. Esa observación justifica un atajo: no modelar la forma de la espiga, solo el momento en que sucede.

## 2. El modelo de integra y dispara con fuga

El modelo LIF (*leaky integrate-and-fire*) toma la membrana pasiva de la clase 01 y le añade una regla:

$$
\tau\,\frac{dV}{dt} = -(V - E_L) + R\,I
$$

```text
si V ≥ V_umbral:
    registrar una espiga en ese instante
    V ← V_reinicio
```

- **Integra:** la membrana acumula la corriente que recibe.
- **Fuga:** sin corriente, el voltaje regresa a E_L.
- **Dispara:** al cruzar el umbral se registra una espiga y el voltaje se reinicia.

Usaremos los parámetros de la clase 01 (E_L = −70 mV, R = 10 MΩ, τ = 10 ms) con V_umbral = −50 mV y V_reinicio = −70 mV.

Es un modelo **híbrido**: una ecuación diferencial continua más una regla discreta. La regla es una simplificación enorme, pero captura lo esencial del código neuronal y es tan barata de simular que permite redes de millones de neuronas.

## 3. La corriente mínima para disparar

Con corriente constante, sin umbral, el voltaje se acercaría a V∞ = E_L + R·I. La neurona dispara solo si ese equilibrio queda **por encima** del umbral:

$$
E_L + R\,I > V_{\text{umbral}} \iff I > \frac{V_{\text{umbral}} - E_L}{R} = \frac{20\ \text{mV}}{10\ \text{M}\Omega} = 2\ \text{nA}
$$

Ese valor, 2 nA, se llama **reobase**. Con I = 1.5 nA la membrana se queda en −55 mV y nunca dispara. Con exactamente 2 nA tampoco: el voltaje se acerca al umbral para siempre sin alcanzarlo.

## 4. ¿Cada cuánto dispara?

Por encima de la reobase, después de cada espiga el voltaje parte de −70 mV y sigue la misma curva de la clase 01 hasta alcanzar el umbral. Si V_reinicio = E_L, buscamos el tiempo T en que:

$$
E_L + R\,I\left(1 - e^{-T/\tau}\right) = V_{\text{umbral}}
$$

Despejando:

$$
T = \tau\,\ln\!\left(\frac{R\,I}{R\,I - (V_{\text{umbral}} - E_L)}\right)
$$

La frecuencia de disparo es f = 1 / T. Con T en milisegundos, f = 1000 / T espigas por segundo (Hz).

<table header-row="true">
<tr>
<td>I (nA)</td>
<td>R·I (mV)</td>
<td>T (ms)</td>
<td>f (Hz)</td>
</tr>
<tr>
<td>2.5</td>
<td>25</td>
<td>10 · ln 5 ≈ 16.09</td>
<td>62.1</td>
</tr>
<tr>
<td>3.0</td>
<td>30</td>
<td>10 · ln 3 ≈ 10.99</td>
<td>91.0</td>
</tr>
<tr>
<td>4.0</td>
<td>40</td>
<td>10 · ln 2 ≈ 6.93</td>
<td>144.3</td>
</tr>
</table>

La gráfica de f contra I es la **curva frecuencia–corriente** (curva f–I). En este modelo vale cero hasta la reobase y luego crece de golpe: es una función continua, pero con pendiente infinita justo en la reobase. Muchas neuronas corticales reales tienen curvas f–I de este tipo; otras empiezan a disparar directamente con una frecuencia distinta de cero, y esa diferencia, que estudiaremos con los planos de fase, tiene nombre: excitabilidad de tipo I y de tipo II.

## 5. Período refractario

Tal como está, la frecuencia del modelo crece sin límite al aumentar la corriente. Una neurona real no puede disparar de nuevo inmediatamente después de una espiga: hay un **período refractario** de uno a varios milisegundos. La forma más simple de incluirlo es mantener V fijo en el reinicio durante un tiempo t_ref después de cada espiga. Entonces:

$$
f = \frac{1}{t_{\text{ref}} + T}
$$

y la frecuencia nunca supera 1 / t_ref.

## 6. Ejemplo en Python sin dependencias

```python
import math

E_L, R, tau = -70.0, 10.0, 10.0   # mV, MΩ, ms
V_umbral, V_reinicio = -50.0, -70.0
dt, T = 0.1, 1000.0               # ms

def simular(I):
    V = E_L
    espigas = []
    for paso in range(1, int(round(T / dt)) + 1):
        V = V + dt * (-(V - E_L) + R * I) / tau
        if V >= V_umbral:
            espigas.append(round(paso * dt, 1))
            V = V_reinicio
    return espigas

def frecuencia_teorica(I):
    if R * I <= V_umbral - E_L:
        return 0.0
    periodo = tau * math.log(R * I / (R * I - (V_umbral - E_L)))
    return 1000 / periodo

for I in (1.5, 2.0, 2.5, 3.0, 4.0):
    espigas = simular(I)
    print(f"I={I} nA  simulada={len(espigas):3d} Hz  teórica={frecuencia_teorica(I):6.1f} Hz")
# I=1.5 nA  simulada=  0 Hz  teórica=   0.0 Hz
# I=2.0 nA  simulada=  0 Hz  teórica=   0.0 Hz
# I=2.5 nA  simulada= 62 Hz  teórica=  62.1 Hz
# I=3.0 nA  simulada= 90 Hz  teórica=  91.0 Hz
# I=4.0 nA  simulada=144 Hz  teórica= 144.3 Hz

print(simular(3.0)[:3])  # [11.0, 22.0, 33.0]
```

Como simulamos 1000 ms, el número de espigas es la frecuencia en Hz. La simulación da 90 espigas con 3 nA y no 91 por dos razones: el método de Euler aproxima la curva, y el umbral solo se revisa cada 0.1 ms, así que cada espiga se detecta en el primer paso después del cruce. Con 3 nA el intervalo simulado es 11.0 ms en lugar de 10.99. Con un dt más pequeño la diferencia se reduce.

## 7. Ejercicios

1. ¿Cuál es la reobase si R = 20 MΩ, E_L = −65 mV y V_umbral = −50 mV?
2. Con los parámetros de la clase, ¿qué frecuencia tiene la neurona con I = 6 nA?
3. ¿Qué corriente necesitas para que la neurona dispare a 50 Hz?
4. Añade un período refractario de 2 ms. ¿Cuál es la frecuencia con I = 3 nA? ¿Cuál es la frecuencia máxima posible?
5. Si el reinicio fuera −65 mV en lugar de −70 mV, ¿la neurona dispararía más rápido o más lento con I = 3 nA? Calcula T con la fórmula general T = τ · ln((R·I − (V_reinicio − E_L)) / (R·I − (V_umbral − E_L))).
6. Modifica `simular` para incluir el período refractario del ejercicio 4 y comprueba tu respuesta.

## 8. Respuestas razonadas

1. (−50 − (−65)) / 20 = 15 / 20 = 0.75 nA.
2. R·I = 60 mV, T = 10 · ln(60 / 40) = 10 · ln 1.5 ≈ 4.05 ms y f ≈ 246.6 Hz.
3. T = 20 ms exige ln(R·I / (R·I − 20)) = 2, es decir, R·I / (R·I − 20) = e² ≈ 7.389. Despejando, R·I = 20 · e² / (e² − 1) ≈ 23.13 mV, así que I ≈ 2.31 nA. Una corriente apenas por encima de la reobase ya produce 50 Hz, por la pendiente tan grande de la curva f–I cerca de ese punto.
4. f = 1000 / (2 + 10.99) ≈ 77.0 Hz. El máximo es 1000 / 2 = 500 Hz.
5. Más rápido: el voltaje empieza 5 mV más cerca del umbral. T = 10 · ln(25 / 10) ≈ 9.16 ms, f ≈ 109.1 Hz.
6. Una forma: guarda el instante de la última espiga y, mientras no hayan pasado 2 ms, deja V = V_reinicio en lugar de integrar. Con dt = 0.1 ms deberías obtener 77 espigas en 1000 ms, que coincide con la fórmula.

## 9. Conexión con la investigación

El LIF y sus variantes son el caballo de batalla de las simulaciones de redes grandes y de los chips neuromórficos, y son la neurona básica de las redes neuronales de espigas que se estudian en aprendizaje automático. Variantes como el modelo de Izhikevich o el integra y dispara exponencial añaden una o dos ecuaciones para reproducir ráfagas, adaptación y otros patrones reales. Antes de llegar a ellas, la próxima clase cambia de pregunta: ya no cómo produce espigas una neurona, sino cómo describir y medir una secuencia de espigas.

## Recursos para profundizar

**Gratuitos**

- [Gerstner et al., ](https://neuronaldynamics.epfl.ch/online/index.html)[*Neuronal Dynamics*](https://neuronaldynamics.epfl.ch/online/index.html) — capítulo 1 (integra y dispara) y capítulo 5 (modelos no lineales) (inglés).
- [Brian 2: documentación](https://brian2.readthedocs.io/) — simulador de redes de espigas en Python; su tutorial empieza con este mismo modelo (inglés).

**Libro comercial opcional**

- [Izhikevich, ](https://mitpressbookstore.mit.edu/book/9780262514200)[*Dynamical Systems in Neuroscience*](https://mitpressbookstore.mit.edu/book/9780262514200) — explica la excitabilidad de tipo I y II y prepara las clases de planos de fase.
