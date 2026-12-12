---
title: "04 · Variabilidad y correlaciones"
layout: default
nav_order: 4
permalink: /codificacion/variabilidad-y-correlaciones/
parent: "02 · Codificación neuronal"
---
# 04 · Variabilidad y correlaciones: el ruido que comparten las neuronas

**Duración sugerida:** 100–120 minutos.

**Requisitos previos:** clases 01 a 03 de este módulo; media, varianza y covarianza.

**Herramientas:** calculadora; Python recomendado.

## Qué aprenderás

- Medir la variabilidad de una neurona con el factor de Fano y compararla con la de Poisson.
- Explicar de dónde sale una variabilidad mayor que la de Poisson.
- Definir la correlación de ruido entre dos neuronas y calcularla en datos simulados.
- Calcular cuánto ayuda promediar muchas neuronas cuando su ruido es independiente y cuando es compartido.
- Explicar por qué unas correlaciones pequeñas pueden limitar la precisión de una población entera.

## 1. Intuición: el mismo estímulo, respuestas distintas

Si presentas el mismo estímulo muchas veces, una neurona cortical casi nunca da el mismo número de espigas. Hasta ahora modelamos esa variabilidad con Poisson: cada neurona por su lado, con varianza igual a la media. La clase 02 sacó de ahí una conclusión optimista: con suficientes neuronas, el promedio de la población es tan preciso como se quiera.

Los registros de muchas neuronas a la vez cuentan otra historia. Las neuronas cercanas suben y bajan **juntas** de un ensayo a otro, porque reciben parte de las mismas entradas y porque el estado del cerebro, la atención o el nivel de alerta, cambia de un ensayo a otro. Esta clase mide ese ruido compartido y su costo.

## 2. El factor de Fano

Para el conteo n de espigas en una ventana, el **factor de Fano** es la varianza entre la media:

$$
F = \frac{\operatorname{Var}(n)}{\operatorname{E}[n]}.
$$

Para Poisson, F = 1. En la corteza, los valores medidos suelen estar entre 1 y 1.5, y bajan cuando aparece un estímulo. Hay dos mecanismos que mueven F en direcciones opuestas:

- El **periodo refractario** obliga a dejar un hueco entre espigas, hace el disparo más regular y baja F por debajo de 1.
- Una **ganancia variable**, una tasa que cambia de un ensayo a otro, suma su propia variabilidad y sube F por encima de 1.

## 3. Un modelo de ganancia compartida

Supón que en cada ensayo una ganancia g multiplica la tasa de todas las neuronas a la vez. La ganancia tiene media 1 y varianza v, y dado g, cada neurona produce un conteo de Poisson con media μg. Con las reglas de la varianza total se obtiene:

$$
\operatorname{Var}(n) = \mu + \mu^2 v, \qquad F = 1 + \mu v.
$$

Las neuronas ya no son independientes. Su **covarianza** es μ² v, y el **coeficiente de correlación de ruido** de dos neuronas con la misma media es

$$
\rho = \frac{\mu v}{1 + \mu v}.
$$

Ejemplo a mano con μ = 10 espigas y v = 0.02: F = 1 + 0.2 = 1.2 y ρ = 0.2/1.2 ≈ 0.17. Ese número es del tamaño de lo que se mide entre neuronas vecinas en la corteza visual, donde las correlaciones de ruido suelen estar entre 0.05 y 0.25.

## 4. Promediar con ruido compartido

Si promedias N neuronas con varianza σ² cada una y correlación ρ entre cada par, la varianza del promedio es

$$
\operatorname{Var}(\bar n) = \frac{\sigma^2}{N}\,\bigl(1 + (N-1)\rho\bigr).
$$

Con ρ = 0, la varianza baja como 1/N, sin límite. Con ρ > 0, cuando N es grande la varianza se acerca a ρσ² y ya no baja más. Ejemplo a mano con σ² = 10 y ρ = 0.1:

| N | Var del promedio |
|---|---|
| 1 | 10 |
| 10 | 1.9 |
| 100 | 1.09 |
| muchas | 1.0 |

Pasar de 10 a 100 neuronas casi no ayudó. La parte del ruido que todas comparten no se cancela al promediar, porque todas se equivocan en la misma dirección.

## 5. El costo para discriminar

Retoma la tarea de la clase 01: decidir entre dos estímulos a partir de la suma de los conteos de N neuronas iguales, que en promedio dan 10 o 12 espigas. Con el modelo de ganancia, d′ es la diferencia de las sumas entre la raíz de su varianza media:

| N | d′ independientes | d′ con v = 0.02 |
|---|---|---|
| 1 | 0.60 | 0.55 |
| 10 | 1.91 | 1.06 |
| 100 | 6.03 | 1.25 |
| 1000 | 19.07 | 1.28 |

Sin correlaciones, mil neuronas distinguen los estímulos casi sin error. Con una correlación de solo 0.17, la población se estanca cerca de d′ = 1.3, que equivale a acertar alrededor del 82 % de las veces al comparar dos ensayos, sin importar cuántas neuronas agregues.

Una precisión importante: no toda correlación hace daño. Aquí perjudica porque la ganancia compartida mueve las respuestas en la misma dirección en que las mueve el estímulo, así que se confunde con él. Si el ruido compartido empujara en una dirección distinta, un decodificador bien hecho podría restarlo. A las correlaciones que sí imitan al estímulo se les llama **correlaciones que limitan la información**.

## 6. Ejemplo en Python sin dependencias

```python
import math
import random

def conteo_poisson(media):
    n, t = 0, random.expovariate(1.0)
    while t < media:
        n += 1
        t += random.expovariate(1.0)
    return n

def media_var(xs):
    m = sum(xs) / len(xs)
    v = sum((x - m) ** 2 for x in xs) / (len(xs) - 1)
    return m, v

def correlacion(xs, ys):
    mx, vx = media_var(xs)
    my, vy = media_var(ys)
    c = sum((x - mx) * (y - my) for x, y in zip(xs, ys)) / (len(xs) - 1)
    return c / math.sqrt(vx * vy)

def ensayo(mu, n_neuronas, v):
    """Un ensayo: una ganancia común con media 1 y varianza v, y Poisson para cada neurona."""
    g = random.gammavariate(1 / v, v) if v > 0 else 1.0
    return [conteo_poisson(mu * g) for _ in range(n_neuronas)]

# 1. Fano y correlación de dos neuronas, sin y con ganancia compartida
random.seed(3)
mu = 10.0
for v in [0.0, 0.02]:
    datos = [ensayo(mu, 2, v) for _ in range(20000)]
    a = [d[0] for d in datos]
    b = [d[1] for d in datos]
    m, var = media_var(a)
    print(f"v = {v}: Fano {var / m:.2f}, correlación {correlacion(a, b):.2f}")
# v = 0.0: Fano 0.98, correlación 0.00
# v = 0.02: Fano 1.18, correlación 0.15

# 2. d' de la suma de n neuronas, con la fórmula de la varianza
def d_prima_poblacion(n, mu1, mu2, v):
    def var_suma(mu):
        return n * (mu + mu * mu * v) + n * (n - 1) * mu * mu * v
    diferencia = n * abs(mu2 - mu1)
    return diferencia / math.sqrt((var_suma(mu1) + var_suma(mu2)) / 2)

for n in [1, 10, 100, 1000]:
    print(n, round(d_prima_poblacion(n, 10, 12, 0.0), 2), round(d_prima_poblacion(n, 10, 12, 0.02), 2))
# 1 0.6 0.55
# 10 1.91 1.06
# 100 6.03 1.25
# 1000 19.07 1.28

# 3. Comprobación por simulación: ¿qué suma es mayor en cada par de ensayos?
random.seed(4)
aciertos = 0
for _ in range(4000):
    s1 = sum(ensayo(10, 100, 0.02))
    s2 = sum(ensayo(12, 100, 0.02))
    aciertos += s2 > s1
print("simulado, 100 neuronas con ruido compartido:", aciertos / 4000)
# simulado, 100 neuronas con ruido compartido: 0.82375
```

Los valores simulados, 1.18 y 0.15, quedan cerca de los teóricos, 1.2 y 0.17; la diferencia es ruido de muestreo de 20 000 ensayos. La última línea confirma el estancamiento: con d′ = 1.25, la teoría predice que la suma mayor corresponde al estímulo mayor en el 81 % de los pares, y la simulación da 82 %.

## 7. Ejercicios

1. Una neurona da en diez ensayos los conteos 4, 6, 5, 7, 3, 5, 6, 4, 5 y 5. Calcula su factor de Fano. ¿Es más regular o más irregular que Poisson?
2. Con el modelo de ganancia, μ = 20 y v = 0.05, calcula F y ρ.
3. Con σ² = 4 y ρ = 0.05, ¿cuál es la varianza del promedio de 1, 20 y muchísimas neuronas?
4. ¿Cuántas neuronas independientes harían falta para igualar la varianza del promedio de infinitas neuronas con ρ = 0.05 del ejercicio anterior?
5. En el código, cambia v a 0.005. ¿Dónde se estanca ahora d′ para N grande? Compara con la fórmula límite Δμ/(μ√v), usando μ = 11.
6. Explica con tus palabras por qué una ganancia compartida perjudica la discriminación, y da un ejemplo de ruido compartido que no perjudicaría.

## 8. Respuestas razonadas

1. La media es 5 y la varianza, con n − 1 en el denominador, es 12/9 ≈ 1.33. F ≈ 0.27: mucho más regular que Poisson, como una neurona con un periodo refractario largo o un disparo muy marcado por el reloj del estímulo.
2. μv = 1, así que F = 2 y ρ = 1/2.
3. Con 1 neurona, 4. Con 20, (4/20)(1 + 19 · 0.05) = 0.2 · 1.95 = 0.39. Con muchísimas, ρσ² = 0.2.
4. Con neuronas independientes la varianza es 4/N, que vale 0.2 con N = 20. Un número infinito de neuronas correlacionadas rinde lo mismo que 20 independientes.
5. Se estanca cerca de 2/(11 · √0.005) ≈ 2.57: menos ruido compartido sube el techo, pero sigue habiendo techo.
6. La ganancia sube o baja todos los conteos a la vez, que es justo lo que hace un estímulo más fuerte o más débil. El decodificador no tiene forma de saber si la población respondió más por el estímulo o por la ganancia. Un ruido que sube unas neuronas y baja otras, en una dirección que el estímulo nunca produce, se podría identificar y restar, así que no limitaría la información.

## 9. Conexión con la investigación

El factor de Fano bajando con el inicio del estímulo es uno de los hallazgos más generales de la corteza: Churchland y colaboradores lo mostraron en 2010 en muchas áreas y especies. Las correlaciones de ruido se estudian desde los trabajos de Zohary, Shadlen y Newsome en 1994, que ya notaron que limitan el beneficio de promediar. Moreno-Bote y colaboradores mostraron en 2014 que solo las correlaciones que imitan al estímulo limitan la información en poblaciones grandes. Los modelos de ganancia compartida, como el de Goris, Movshon y Simoncelli de 2014, explican buena parte de la variabilidad cortical con una sola señal que fluctúa de un ensayo a otro, como el modelo de esta clase.

## Recursos para profundizar

**Gratuitos**

- [Gerstner, Kistler, Naud y Paninski, *Neuronal Dynamics*, en línea](https://neuronaldynamics.epfl.ch/online/index.html) — el capítulo 7 trata la variabilidad de los trenes de espigas y el factor de Fano (inglés).

**Libro comercial opcional**

- Dayan y Abbott, *Theoretical Neuroscience* — el capítulo 1 define el factor de Fano y el capítulo 3 trata la información de Fisher en poblaciones (inglés).
