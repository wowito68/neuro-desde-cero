---
title: "03 · Trenes de espigas y tasa de disparo"
layout: default
nav_order: 3
permalink: /neurona/trenes-de-espigas/
parent: "01 · La neurona como sistema dinámico"
---
# 03 · Trenes de espigas y tasa de disparo

**Duración sugerida:** 90–110 minutos.

**Requisitos previos:** clase 02; media, varianza y desviación estándar.

**Herramientas:** papel y calculadora; Python opcional.

## Qué aprenderás

- Representar la actividad de una neurona como un tren de espigas.
- Calcular la tasa de disparo y los intervalos entre espigas.
- Medir la regularidad de un tren con el coeficiente de variación.
- Describir el proceso de Poisson como modelo de disparo irregular.
- Medir la variabilidad entre repeticiones con el factor de Fano.

## 1. Del voltaje a una lista de instantes

En la clase 02 dejamos de modelar la forma de la espiga y nos quedamos con el momento en que ocurre. Lo mismo hacen muchos experimentos: un electrodo registra el voltaje y un algoritmo detecta las espigas. El resultado es un **tren de espigas**, una lista ordenada de tiempos:

```text
espigas = [12, 31, 45, 78, 90]   (ms)
```

Toda la información que la neurona transmite a otras viaja en esos instantes. La pregunta central de la **codificación neuronal** es qué parte de ellos importa: ¿cuántas espigas hay, cuándo ocurren exactamente, o ambas cosas?

## 2. Tasa de disparo

La medida más simple es la **tasa de disparo**: el número de espigas dividido entre la duración de la ventana.

$$
\text{tasa} = \frac{N}{T} = \frac{5\ \text{espigas}}{0.1\ \text{s}} = 50\ \text{Hz}
$$

La tasa depende de la ventana elegida. Una ventana larga da una estimación estable pero no ve cambios rápidos; una corta sigue los cambios, pero con pocas espigas la estimación es ruidosa. Cuando un estímulo se repite muchas veces, también se puede promediar entre repeticiones en ventanas cortas: eso produce el histograma peri-estímulo (PSTH), una de las gráficas más comunes en neurofisiología.

## 3. Intervalos entre espigas

Las diferencias entre espigas consecutivas son los **intervalos entre espigas** (ISI, *inter-spike intervals*):

```text
espigas = [12, 31, 45, 78, 90]
ISI     = [19, 14, 33, 12]       (ms)
```

Con N espigas hay N − 1 intervalos. Su media es 78 / 4 = 19.5 ms. Para comparar la **regularidad** de trenes con tasas distintas usamos el **coeficiente de variación**:

$$
\mathrm{CV} = \frac{\text{desviación estándar de los ISI}}{\text{media de los ISI}}
$$

El CV no tiene unidades. Un tren perfectamente regular, como el del modelo LIF con corriente constante (11.0, 22.0, 33.0, … ms), tiene todos sus intervalos iguales, desviación estándar 0 y CV = 0. Para los ISI de arriba, la desviación estándar poblacional es aproximadamente 8.20 ms y el CV ≈ 0.42.

## 4. El proceso de Poisson

Las neuronas de la corteza, registradas en animales despiertos, suelen disparar de forma mucho más irregular que un LIF con corriente constante. Un modelo de referencia para esa irregularidad es el **proceso de Poisson**: en cada intervalo diminuto Δt la neurona dispara con probabilidad r · Δt, independientemente de lo que haya pasado antes. r es la tasa.

De esa definición se deducen tres propiedades:

- Los ISI siguen una **distribución exponencial** con media 1 / r. Los intervalos cortos son los más probables, pero hay intervalos largos de vez en cuando.
- El CV de los ISI es **1**.
- Si repetimos un experimento muchas veces, el número de espigas en una ventana de duración T tiene media r · T y **varianza también igual a r · T**.

El modelo no tiene memoria, y eso es poco realista justo después de una espiga, cuando el período refractario impide disparar. Aun así describe bien muchos datos a escalas de decenas de milisegundos y es el punto de partida para modelos más ricos.

## 5. Factor de Fano

El CV mide la irregularidad **dentro** de un tren. Para medir cuánto cambia la respuesta **entre repeticiones** del mismo estímulo usamos el **factor de Fano**:

$$
F = \frac{\text{varianza del número de espigas}}{\text{media del número de espigas}}
$$

Para un proceso de Poisson, F = 1. F < 1 indica respuestas más reproducibles que Poisson; F > 1, más variables. En la corteza visual de primates se han medido factores de Fano cercanos a 1, y se ha observado que la variabilidad disminuye cuando aparece un estímulo. Esa variabilidad es un tema de investigación activo: puede reflejar ruido, pero también estados internos del cerebro como la atención.

## 6. Ejemplo en Python sin dependencias

```python
import random
import statistics

def tren_poisson(tasa_hz, duracion_s):
    t, espigas = 0.0, []
    while True:
        t += random.expovariate(tasa_hz)  # ISI exponencial
        if t > duracion_s:
            return espigas
        espigas.append(t)

def cv(espigas):
    isi = [b - a for a, b in zip(espigas, espigas[1:])]
    return statistics.pstdev(isi) / statistics.mean(isi)

random.seed(3)
tren = tren_poisson(20, 10)
print(len(tren), round(cv(tren), 2))  # 189 1.01   (con esta semilla)

conteos = [len(tren_poisson(20, 1)) for _ in range(2000)]
fano = statistics.pvariance(conteos) / statistics.mean(conteos)
print(round(statistics.mean(conteos), 1), round(fano, 2))  # 20.0 0.97

regular = [11.0 * k for k in range(1, 91)]  # tren del LIF con 3 nA
print(cv(regular))  # 0.0
```

`random.expovariate(r)` genera intervalos exponenciales con media 1 / r, así que acumulándolos obtenemos un tren de Poisson. Con 10 s a 20 Hz esperábamos unas 200 espigas y obtuvimos 189: la diferencia es la propia variabilidad de Poisson. Con otra semilla los números cambian, pero el CV y el factor de Fano quedan cerca de 1.

## 7. Ejercicios

1. Una neurona dispara 36 espigas en 1.5 s. ¿Cuál es su tasa?
2. Calcula los ISI y su media para el tren [5, 15, 25, 35, 45] ms. ¿Cuál es su CV?
3. Una neurona de Poisson dispara a 10 Hz. ¿Cuál es la media de sus ISI? ¿Cuántas espigas esperas en 3 s, y con qué varianza?
4. Para una neurona de Poisson a 10 Hz, ¿cuál es la probabilidad aproximada de disparar en un intervalo de 1 ms?
5. En diez repeticiones, una neurona dio una media de 12 espigas por ensayo con varianza 4. ¿Cuál es su factor de Fano? ¿Es más o menos variable que Poisson?
6. ¿Por qué el período refractario hace que el CV de una neurona real sea un poco menor que 1 aunque dispare de forma irregular?

## 8. Respuestas razonadas

1. 36 / 1.5 = 24 Hz.
2. Todos los ISI valen 10 ms; la media es 10 ms, la desviación estándar es 0 y el CV es 0: el tren es perfectamente regular.
3. Media de los ISI: 1 / 10 s = 100 ms. En 3 s esperas 10 · 3 = 30 espigas, con varianza 30 (desviación estándar ≈ 5.5).
4. r · Δt = 10 · 0.001 = 0.01, es decir, 1 %.
5. F = 4 / 12 ≈ 0.33. Es menos variable que Poisson: su respuesta es más reproducible.
6. El período refractario elimina los intervalos más cortos, que en una exponencial son los más probables. Sin ellos, los ISI se dispersan menos en relación con su media.

## 9. Conexión con la investigación

Tasa de disparo, ISI, CV y factor de Fano son las primeras medidas que se calculan sobre cualquier registro de espigas, desde un electrodo único hasta miles de neuronas con sondas modernas. Saber qué esperar de un proceso de Poisson permite distinguir estructura real de azar. En las próximas clases volveremos a la neurona individual con Hodgkin–Huxley y, en el módulo 02, usaremos estas medidas para preguntar qué información sobre un estímulo viaja en las espigas.

## Recursos para profundizar

**Gratuitos**

- [Gerstner et al., ](https://neuronaldynamics.epfl.ch/online/index.html)[*Neuronal Dynamics*](https://neuronaldynamics.epfl.ch/online/index.html) — capítulo 7 sobre variabilidad de los trenes de espigas y procesos de Poisson (inglés).
- [Neuromatch Academy: Computational Neuroscience](https://compneuro.neuromatch.io/) — el primer día analiza trenes de espigas reales con Python (inglés).

**Libro comercial opcional**

- [Dayan y Abbott, ](https://mitpressbookstore.mit.edu/book/9780262541855)[*Theoretical Neuroscience*](https://mitpressbookstore.mit.edu/book/9780262541855) — el capítulo 1 trata trenes de espigas, tasas de disparo y estadística de Poisson.
