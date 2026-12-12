---
title: "05 · Codificación temporal"
layout: default
nav_order: 5
permalink: /codificacion/codificacion-temporal/
parent: "02 · Codificación neuronal"
---
# 05 · Codificación temporal: cuándo importa el momento de cada espiga

**Duración sugerida:** 100–120 minutos.

**Requisitos previos:** clases 01 a 04 de este módulo; el proceso de Poisson de la clase 03 del módulo 01.

**Herramientas:** calculadora; Python recomendado.

## Qué aprenderás

- Distinguir un código de tasa de un código temporal.
- Simular un tren de espigas con una tasa que cambia en el tiempo.
- Decodificar un estímulo con el conteo, con la latencia de la primera espiga y con el patrón en ventanas de tiempo.
- Medir con una prueba de desplazamiento aleatorio, llamada *jitter*, a qué escala de tiempo importa el momento de las espigas.
- Reconocer dos códigos temporales del cerebro: la latencia y la fase respecto a una oscilación.

## 1. Intuición: contar no es lo único que se puede leer

Las clases anteriores leyeron el estímulo a partir del **número** de espigas en una ventana. Eso es un **código de tasa**. Pero un tren de espigas tiene más información que su conteo: cada espiga ocurre en un momento concreto. Si el estímulo cambia cuándo ocurren las espigas, y no cuántas, un código de tasa no lo puede ver.

Hay buenas razones para pensar que el cerebro usa el momento de las espigas. En la retina y en la corteza visual, la primera espiga después de un estímulo llega con una precisión de pocos milisegundos. Y un ser humano reconoce una imagen en unos 150 milisegundos, tiempo en el que cada neurona del camino solo puede disparar una o dos espigas: no hay tiempo para promediar una tasa.

## 2. Una tasa que cambia en el tiempo

Para modelar el momento de las espigas, la tasa se vuelve una función del tiempo, r(t). Un tren de Poisson con tasa variable se simula con el método de **adelgazamiento**: se generan espigas candidatas a la tasa máxima y cada una se acepta con probabilidad r(t) entre la tasa máxima.

En el ejemplo de esta clase hay dos estímulos y una ventana de 200 ms:

- Estímulo A: 40 Hz en los primeros 100 ms y 10 Hz en los siguientes 100 ms.
- Estímulo B: al revés, 10 Hz y luego 40 Hz.

Los dos dan en promedio 4 + 1 = 5 espigas. Un decodificador de conteo no tiene nada que hacer aquí.

## 3. Tres decodificadores

1. **Conteo:** decide A si hay más de 5 espigas y B si hay menos; con 5 exactas, echa una moneda. Acierta el 50 %.
2. **Latencia:** decide A si la primera espiga llega antes de un umbral τ. Usa una sola espiga.
3. **Dos ventanas:** cuenta las espigas de la primera mitad, n₁, y de la segunda, n₂, y decide A si n₁ > n₂. Con conteos de Poisson, comparar n₁ con n₂ es justo lo que hace la máxima verosimilitud de la clase 02, así que es el mejor decodificador posible con esta información.

## 4. Ejemplo a mano: la mejor latencia

Si la tasa es constante e igual a r, la probabilidad de que la primera espiga llegue antes de τ es 1 − e^(−rτ). Para τ menor que 100 ms, esto vale 1 − e^(−40τ) con A y 1 − e^(−10τ) con B. La exactitud del decodificador de latencia es

$$
P(\text{acierto}) = \tfrac{1}{2}\left[\bigl(1 - e^{-40\tau}\bigr) + e^{-10\tau}\right] = \tfrac{1}{2} + \tfrac{1}{2}\left(e^{-10\tau} - e^{-40\tau}\right).
$$

Derivando e igualando a cero, el mejor umbral cumple e^(30τ) = 4, es decir τ = ln 4 / 30 ≈ 46 ms, y la exactitud es 0.5 + 0.5 (0.630 − 0.157) ≈ 0.74. Con una sola espiga, el cerebro ya sabe algo que el conteo completo no dice.

Para el decodificador de dos ventanas, n₁ y n₂ son conteos de Poisson con medias 4 y 1 bajo A. Sumando las probabilidades de todos los casos con n₁ > n₂, más la mitad de los empates, se obtiene 0.915.

## 5. ¿A qué escala de tiempo importa el momento?

Una prueba muy usada en datos reales consiste en mover cada espiga una cantidad aleatoria pequeña, con desviación σ, y ver cuánto empeora la decodificación. Si la exactitud no cambia con σ = 5 ms, entonces la precisión de milisegundos no se usa; si cae con σ = 20 ms, el patrón a esa escala sí lleva información. En nuestro ejemplo, el patrón vive en una escala de 100 ms, así que hace falta mover las espigas decenas de milisegundos para destruirlo.

## 6. Ejemplo en Python sin dependencias

```python
import random

T = 0.2  # segundos

def tasa_a(t):
    return 40.0 if t < 0.1 else 10.0

def tasa_b(t):
    return 10.0 if t < 0.1 else 40.0

def tren(tasa, r_max=40.0):
    """Poisson con tasa variable, por adelgazamiento."""
    espigas, t = [], random.expovariate(r_max)
    while t < T:
        if random.random() < tasa(t) / r_max:
            espigas.append(t)
        t += random.expovariate(r_max)
    return espigas

def decide_conteo(espigas):
    n = len(espigas)
    if n == 5:
        return random.choice("AB")
    return "A" if n > 5 else "B"

def decide_latencia(espigas, umbral=0.046):
    if not espigas:
        return "B"
    return "A" if espigas[0] < umbral else "B"

def decide_ventanas(espigas):
    n1 = sum(1 for t in espigas if t < 0.1)
    n2 = len(espigas) - n1
    if n1 == n2:
        return random.choice("AB")
    return "A" if n1 > n2 else "B"

def con_jitter(espigas, sigma):
    return sorted(t + random.gauss(0, sigma) for t in espigas)

def exactitud(decisor, ensayos=5000, sigma=0.0):
    aciertos = 0
    for _ in range(ensayos):
        for etiqueta, tasa in (("A", tasa_a), ("B", tasa_b)):
            espigas = con_jitter(tren(tasa), sigma) if sigma else tren(tasa)
            aciertos += decisor(espigas) == etiqueta
    return aciertos / (2 * ensayos)

random.seed(7)
conteos_a = [len(tren(tasa_a)) for _ in range(5000)]
conteos_b = [len(tren(tasa_b)) for _ in range(5000)]
print("conteo medio:", round(sum(conteos_a) / 5000, 2), round(sum(conteos_b) / 5000, 2))
# conteo medio: 5.01 5.07

for nombre, decisor in [("conteo", decide_conteo), ("latencia", decide_latencia), ("dos ventanas", decide_ventanas)]:
    print(nombre, round(exactitud(decisor), 3))
# conteo 0.503
# latencia 0.737
# dos ventanas 0.914

for sigma in [0.0, 0.02, 0.05, 0.1]:
    print("jitter", sigma, round(exactitud(decide_ventanas, sigma=sigma), 3))
# jitter 0.0 0.917
# jitter 0.02 0.871
# jitter 0.05 0.788
# jitter 0.1 0.685
```

Las tres exactitudes coinciden con las calculadas a mano: 0.5, 0.74 y 0.915. Con el desplazamiento aleatorio, la exactitud baja poco con 20 ms y mucho con 100 ms, que es la escala del patrón.

## 7. Dos códigos temporales del cerebro

- **Latencia de la primera espiga.** En las neuronas táctiles de la yema de los dedos, el orden en que llegan las primeras espigas de muchas neuronas indica la dirección de la fuerza sobre un objeto antes de que haya tiempo de contar.
- **Fase respecto a una oscilación.** En el hipocampo de la rata, el ritmo theta oscila unas 8 veces por segundo. Una célula de lugar dispara cada vez más temprano en el ciclo a medida que el animal cruza su campo. Este fenómeno, la **precesión de fase**, hace que la fase de la espiga diga dónde está el animal dentro del campo, información que el conteo da con mucha menos precisión.

## 8. Ejercicios

1. Con el estímulo A, ¿cuál es la probabilidad de que no haya ninguna espiga en toda la ventana? Usa que la media total es 5.
2. Repite el cálculo de la exactitud de latencia con τ = 20 ms. ¿Es mejor o peor que con 46 ms?
3. ¿Por qué el decodificador de dos ventanas supera al de latencia, si los dos usan el momento de las espigas?
4. Cambia el código para que el estímulo A tenga 25 Hz y 15 Hz, y el B 15 Hz y 25 Hz. ¿Qué pasa con la exactitud de los tres decodificadores?
5. En un experimento real, la exactitud de un decodificador no cambia al mover las espigas 5 ms, pero cae a la mitad del camino hacia el azar al moverlas 15 ms. ¿Qué concluyes sobre la escala de tiempo del código?
6. Explica por qué la precesión de fase es un código temporal y no un código de tasa.

## 9. Respuestas razonadas

1. El conteo total es Poisson con media 5, así que P(0) = e^(−5) ≈ 0.0067: menos del 1 % de los ensayos.
2. Con τ = 0.02, e^(−0.2) ≈ 0.819 y e^(−0.8) ≈ 0.449, así que la exactitud es 0.5 + 0.5 (0.819 − 0.449) ≈ 0.685. Es peor: con un umbral tan corto, muchos ensayos de A todavía no han tenido su primera espiga.
3. El decodificador de latencia solo mira la primera espiga y tira las demás. El de dos ventanas usa todas las espigas, y cada una aporta un poco de evidencia sobre en qué mitad la tasa era alta.
4. El conteo sigue en 50 %, porque las medias totales siguen siendo iguales. Los otros dos bajan mucho, a cerca de 0.59 la latencia y 0.67 las dos ventanas, porque la diferencia de tasas entre las dos mitades es menor y el ruido de Poisson pesa más. Si cambias la tasa máxima del adelgazamiento a 25 Hz, la simulación es más rápida y da lo mismo.
5. La información vive en una escala de unos 10 a 15 ms: el patrón no necesita precisión de 5 ms, pero se destruye cuando se mezclan las espigas dentro de unos 15 ms.
6. La célula puede disparar el mismo número de espigas en cada ciclo de theta mientras el animal cruza su campo. Lo que cambia es la fase del ciclo en la que dispara. Un decodificador que solo cuente espigas no ve ese cambio.

## 10. Conexión con la investigación

La discusión entre códigos de tasa y códigos temporales es antigua y sigue abierta, y hoy se piensa más en términos de escalas de tiempo que de una dicotomía. Thorpe, Fize y Marlot mostraron en 1996 la rapidez del reconocimiento visual que obliga a usar pocas espigas. Johansson y Birznieks mostraron en 2004 que la latencia de las primeras espigas en las neuronas táctiles basta para leer la dirección de una fuerza. O'Keefe y Recce describieron la precesión de fase en el hipocampo en 1993. La prueba del desplazamiento aleatorio es estándar para decidir en qué escala de tiempo lleva información un tren de espigas, y se usa junto con las medidas de información de la clase 03.

## Recursos para profundizar

**Gratuitos**

- [Gerstner, Kistler, Naud y Paninski, *Neuronal Dynamics*, en línea](https://neuronaldynamics.epfl.ch/online/index.html) — el capítulo 7 compara códigos de tasa y códigos temporales, con la latencia y la fase (inglés).

**Libros comerciales opcionales**

- Rieke, Warland, de Ruyter van Steveninck y Bialek, *Spikes: Exploring the Neural Code* — la referencia clásica sobre la información que lleva el momento de cada espiga (inglés).
- Dayan y Abbott, *Theoretical Neuroscience* — el capítulo 1 trata los trenes de espigas con tasa variable (inglés).
