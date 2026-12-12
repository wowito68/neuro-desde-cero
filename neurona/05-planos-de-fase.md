---
title: "05 · Planos de fase"
layout: default
nav_order: 5
permalink: /neurona/planos-de-fase/
parent: "01 · La neurona como sistema dinámico"
---
# 05 · Planos de fase: FitzHugh–Nagumo, puntos fijos y bifurcaciones

**Duración sugerida:** 110–130 minutos.

**Requisitos previos:** clase 04; derivadas parciales; matrices 2 × 2 (determinante).

**Herramientas:** papel, lápiz para dibujar y calculadora; Python recomendado.

## Qué aprenderás

- Reducir un modelo de neurona a dos variables y dibujarlo en un plano de fase.
- Trazar las nulclinas y encontrar el punto fijo donde se cruzan.
- Decidir si un punto fijo es estable con la traza y el determinante de la matriz jacobiana.
- Explicar la excitabilidad y el umbral como propiedades geométricas.
- Reconocer una bifurcación de Hopf y relacionarla con la excitabilidad de tipo II.

## 1. De cuatro variables a dos

Hodgkin–Huxley tiene cuatro variables: V, m, h y n. Richard FitzHugh notó en 1961 que se comportan en dos grupos. V y m son **rápidas**: cambian en décimas de milisegundo. h y n son **lentas**: tardan milisegundos y, además, se mueven casi en espejo. Si juntamos cada grupo en una sola variable obtenemos un modelo con dos:

$$
\begin{aligned}
\frac{dv}{dt} &= v - \frac{v^3}{3} - w + I \\
\frac{dw}{dt} &= \varepsilon\,(v + a - b\,w)
\end{aligned}
$$

**v** hace el papel del voltaje y **w** el de la recuperación (sodio inactivado y potasio abierto). Usamos los valores clásicos a = 0.7, b = 0.8 y ε = 0.08. ε pequeño significa que w es lenta. Las unidades son adimensionales: el modelo conserva la forma de la dinámica, no los milivoltios.

El término cúbico −v³/3 da la retroalimentación del sodio: para v intermedio, subir v hace que v suba más rápido. El término −w es el freno que llega después.

## 2. El plano de fase

Con dos variables, el estado de la neurona en cada instante es un punto (v, w) en un plano. Las ecuaciones asignan a cada punto una flecha que dice hacia dónde se mueve. Una simulación es seguir las flechas.

Las curvas más útiles son las **nulclinas**, donde una de las variables deja de cambiar:

$$
\begin{aligned}
&\text{nulclina de } v \ \Bigl(\tfrac{dv}{dt} = 0\Bigr): && w = v - \frac{v^3}{3} + I && \text{una curva en forma de N} \\
&\text{nulclina de } w \ \Bigl(\tfrac{dw}{dt} = 0\Bigr): && w = \frac{v + a}{b} && \text{una recta}
\end{aligned}
$$

Arriba de la nulclina de v, dv/dt < 0 y el estado se mueve hacia la izquierda; abajo, hacia la derecha. Como w es lenta, lejos de la nulclina de v el estado se mueve casi en horizontal, rápido.

## 3. Punto fijo y estabilidad

Donde las dos nulclinas se cruzan nada cambia: es un **punto fijo**, el reposo de la neurona. Con I = 0 está en v* ≈ −1.199, w* ≈ −0.624, sobre la rama izquierda de la N. Con b < 1 la recta y la N se cruzan una sola vez, para cualquier I.

Para saber si el reposo es estable linealizamos alrededor del punto fijo. La **matriz jacobiana** reúne las derivadas parciales:

$$
J = \begin{pmatrix} 1 - v^{*2} & -1 \\ \varepsilon & -\varepsilon\,b \end{pmatrix}
$$

En un sistema de dos variables, el punto fijo es estable si la **traza** (suma de la diagonal) es negativa y el **determinante** es positivo.

Ejemplo a mano con I = 0: 1 − v*² = 1 − 1.438 = −0.438.

$$
\begin{aligned}
\text{traza} &= -0.438 - 0.08 \cdot 0.8 = -0.502 \\
\det J &= (-0.438)(-0.064) - (-1)(0.08) = 0.028 + 0.080 = 0.108
\end{aligned}
$$

Traza negativa y determinante positivo: el reposo es estable. Además, traza² − 4·det = 0.252 − 0.432 < 0, así que los valores propios son complejos: tras una perturbación pequeña, el estado regresa girando en espiral, con una oscilación que se apaga.

## 4. Excitabilidad y umbral en el plano

Ahora damos una patada al voltaje desde el reposo, como un pulso breve de corriente, y miramos el valor máximo que alcanza v:

| Patada en v | v máximo |
|---|---|
| 0.4 | −0.80 |
| 0.5 | −0.67 |
| 0.6 | 1.71 |
| 0.8 | 1.77 |

Hasta 0.5 la respuesta es pequeña y proporcional. Entre 0.5 y 0.6 cambia por completo: v salta a la rama derecha de la N, recorre una espiga completa y vuelve. Una patada mayor produce casi la misma espiga. Es la respuesta **todo o nada** del potencial de acción.

En el plano la explicación es geométrica. La rama del medio de la N separa dos destinos: si la patada deja el estado a su izquierda, vuelve directo al reposo; si lo deja a su derecha, la dinámica rápida lo lanza a la rama derecha antes de que w alcance a frenarlo. El umbral no es un número, es una región del plano.

## 5. Bifurcación de Hopf

Aumentemos la corriente constante I. La recta no se mueve, pero la N sube, y el punto fijo se desliza hacia la parte media de la N, donde 1 − v*² crece:

| I | Traza | Det | Espigas entre t = 100 y 500 |
|---|---|---|---|
| 0.0 | −0.503 | 0.108 | 0 |
| 0.3 | −0.051 | 0.079 | 0 |
| 0.4 | 0.114 | 0.069 | 9 |
| 0.5 | 0.288 | 0.057 | 10 |
| 1.0 | 0.769 | 0.027 | 11 |
| 1.5 | −0.130 | 0.084 | 0 |

La traza cruza cero cuando v*² = 1 − ε·b = 0.936, es decir, v* ≈ −0.967, lo que ocurre con I ≈ 0.331. Ahí el reposo pierde la estabilidad y aparece una oscilación sostenida: un **ciclo límite**. Este cambio cualitativo al mover un parámetro es una **bifurcación**, y esta en particular, en la que un par de valores propios complejos cruza al lado positivo, se llama **bifurcación de Hopf**. Con I mayor que ≈ 1.419 la traza vuelve a ser negativa: la neurona queda despolarizada pero en silencio, un estado que se llama bloqueo por despolarización.

Fíjate en la frecuencia justo después de la bifurcación: con I = 0.34 el período es de unas 47 unidades de tiempo, no infinito. La oscilación nace con la frecuencia de la espiral que ya existía alrededor del punto fijo. Eso es la **excitabilidad de tipo II** que vimos en Hodgkin–Huxley: no hay frecuencias bajas. En las neuronas de **tipo I**, como el LIF, el disparo empieza por otro tipo de bifurcación (silla-nodo), en la que el reposo desaparece al chocar con otro punto fijo y la frecuencia puede empezar en cero.

## 6. Ejemplo en Python sin dependencias

```python
a, b, eps = 0.7, 0.8, 0.08

def derivadas(v, w, I):
    return v - v**3 / 3 - w + I, eps * (v + a - b * w)

def punto_fijo(I):
    # cruce de las nulclinas: v - v³/3 + I = (v + a) / b, por bisección
    f = lambda v: v - v**3 / 3 + I - (v + a) / b
    lo, hi = -3.0, 3.0
    for _ in range(60):
        mid = (lo + hi) / 2
        if f(lo) * f(mid) <= 0:
            hi = mid
        else:
            lo = mid
    v = (lo + hi) / 2
    return v, (v + a) / b

def traza_y_det(I):
    v, _ = punto_fijo(I)
    return 1 - v**2 - eps * b, eps * (1 - b * (1 - v**2))

def simular(v, w, I, T=500.0, dt=0.01):
    v_max, picos, arriba = v, 0, False
    for paso in range(int(T / dt)):
        dv, dw = derivadas(v, w, I)
        v, w = v + dt * dv, w + dt * dw
        v_max = max(v_max, v)
        if v > 1 and not arriba and paso * dt > 100:   # ignora los primeros 100
            picos += 1
        arriba = v > 1
    return v_max, picos

# Excitabilidad: una patada al voltaje desde el reposo con I = 0
v0, w0 = punto_fijo(0.0)
print(round(v0, 3), round(w0, 3))                     # -1.199 -0.624
for patada in (0.4, 0.5, 0.6, 0.8):
    print(patada, round(simular(v0 + patada, w0, 0.0)[0], 2))
# 0.4 -0.8 / 0.5 -0.67 / 0.6 1.71 / 0.8 1.77

# Estabilidad del punto fijo y oscilaciones según la corriente
for I in (0.0, 0.3, 0.4, 0.5, 1.0, 1.5):
    tr, det = traza_y_det(I)
    print(I, round(tr, 3), round(det, 3), simular(v0, w0, I)[1])
# 0.0 -0.503 0.108 0 / 0.3 -0.051 0.079 0 / 0.4 0.114 0.069 9
# 0.5 0.288 0.057 10 / 1.0 0.769 0.027 11 / 1.5 -0.13 0.084 0
```

Si tienes matplotlib, dibuja las dos nulclinas y la trayectoria (v, w) de `simular` para I = 0.5: verás el ciclo límite rodeando el punto fijo inestable.

## 7. Ejercicios

1. Escribe la nulclina de v para I = 0.5. ¿Cuánto vale w en v = 0?
2. Verifica con la jacobiana que el punto fijo es inestable si v* = 0 (ignora qué I hace falta).
3. ¿Por qué con b < 1 las nulclinas solo se cruzan una vez? Pista: compara la pendiente de la recta, 1 / b, con la pendiente máxima de la N, que vale 1 en v = 0.
4. Calcula el I de la segunda bifurcación de Hopf usando v* = +0.967.
5. En el plano de fase, ¿por qué la espiga es rápida y la recuperación lenta?
6. Un estudiante dice que el umbral de FitzHugh–Nagumo es v = −0.7. ¿Qué le responderías?

## 8. Respuestas razonadas

1. w = v − v³/3 + 0.5; en v = 0, w = 0.5.
2. Con v* = 0, traza = 1 − 0.064 = 0.936 > 0: inestable, aunque el determinante, 0.08 · (1 − 0.8) = 0.016, sea positivo.
3. La recta tiene pendiente 1.25, mayor que la de la N en cualquier punto. La diferencia entre la recta y la N es estrictamente creciente, así que solo puede valer cero una vez.
4. I = (v + a) / b − v + v³/3 = 1.667 / 0.8 − 0.967 + 0.301 ≈ 2.084 − 0.967 + 0.301 ≈ 1.418, que coincide con 1.419 salvo redondeo.
5. Porque ε = 0.08 hace a w unas doce veces más lenta que v. Lejos de la nulclina de v, el estado cruza el plano casi en horizontal y en poco tiempo; la recuperación ocurre deslizándose junto a la rama de la N, al ritmo de w.
6. Que el umbral depende de w, no solo de v. Una misma v puede llevar o no a una espiga según cuánta recuperación quede. Lo que separa las respuestas es la rama del medio de la N, una curva del plano y no un número.

## 9. Conexión con la investigación

El análisis de planos de fase y bifurcaciones es el lenguaje con el que se clasifican hoy las neuronas según cómo empiezan a disparar, y explica fenómenos medidos en el laboratorio como la resonancia a ciertas frecuencias, los disparos de rebote tras una inhibición y el bloqueo por despolarización en algunas formas de epilepsia. Las mismas herramientas se aplican a redes de neuronas y a modelos de masa neural, donde cada variable representa la actividad promedio de una región. Antes de llegar a las redes, la última clase del módulo conecta dos neuronas mediante una sinapsis.

## Recursos para profundizar

**Gratuitos**

- [Gerstner et al., *Neuronal Dynamics*, capítulo 4](https://neuronaldynamics.epfl.ch/online/index.html) — reducción a dos dimensiones y análisis en el plano de fase (inglés).
- [Modelo de FitzHugh–Nagumo en Wikipedia](https://en.wikipedia.org/wiki/FitzHugh%E2%80%93Nagumo_model) — resumen de las ecuaciones con figuras del plano de fase (inglés).

**Libro comercial opcional**

- [Izhikevich, *Dynamical Systems in Neuroscience*](https://mitpressbookstore.mit.edu/book/9780262514200) — el texto de referencia sobre bifurcaciones y tipos de excitabilidad.
