---
title: "02 · Decodificación de poblaciones"
layout: default
nav_order: 2
permalink: /codificacion/decodificacion/
parent: "02 · Codificación neuronal"
---
# 02 · Decodificación de poblaciones

**Duración sugerida:** 100–120 minutos.

**Requisitos previos:** clase 01 de este módulo; senos, cosenos y logaritmos.

**Herramientas:** papel y calculadora; Python recomendado.

## Qué aprenderás

- Modelar una población de neuronas con curvas de sintonía coseno.
- Leer el estímulo de un solo ensayo con el vector poblacional.
- Plantear la decodificación por máxima verosimilitud para conteos de Poisson.
- Comparar los dos métodos y explicar por qué el error baja con más tiempo y más neuronas.

## 1. El problema inverso

La clase anterior iba del estímulo a la respuesta: dada una orientación, ¿cuántas espigas esperamos? El cerebro tiene el problema contrario. Una neurona de la corteza motora o de un área visual superior solo ve las espigas de otras neuronas y tiene que actuar como si supiera el estímulo. A eso se le llama **decodificar**.

Con una sola neurona ruidosa es imposible: un conteo de 10 espigas puede venir de dos orientaciones distintas, una a cada lado del pico, y de muchas otras por puro ruido. Con una **población** de neuronas que prefieren estímulos distintos, la ambigüedad desaparece.

## 2. Una población de direcciones

En 1982, Apostolos Georgopoulos y sus colegas registraron neuronas de la corteza motora de monos que movían el brazo en ocho direcciones. La tasa de cada neurona seguía aproximadamente un coseno de la diferencia entre la dirección del movimiento y su dirección preferida. Usamos esa forma, recortada para que la tasa nunca baje de la de fondo:

$$
r_i(s) = r_0 + (r_{\max} - r_0)\,\max\bigl(0,\ \cos(s - p_i)\bigr)
$$

con ocho neuronas de direcciones preferidas p_i = 0°, 45°, …, 315°, r_0 = 5 Hz y r_max = 35 Hz. Contamos espigas durante T = 0.2 s.

Para s = 60°, los conteos esperados son 4.0, 6.8, 6.2, 2.55, 1, 1, 1 y 1. En un ensayo simulado la población dio:

```text
n = [2, 10, 3, 4, 4, 1, 1, 1]
```

La neurona que más disparó prefiere 45°, pero la de 90° disparó menos de lo esperado y la de 180°, que no debería responder, dio 4 espigas. Así se ve el ruido de Poisson.

## 3. El vector poblacional

La idea de Georgopoulos: cada neurona "vota" por su dirección preferida con un peso igual a su número de espigas. Sumamos los votos como vectores y tomamos la dirección del resultado:

$$
x = \sum_i n_i \cos p_i, \qquad y = \sum_i n_i \sin p_i, \qquad \hat s = \operatorname{atan2}(y, x)
$$

Ejemplo a mano con el ensayo de arriba (cos 45° = sin 45° ≈ 0.707):

$$
\begin{aligned}
x &= 2 + 10(0.707) + 0 - 4(0.707) - 4 - 1(0.707) + 0 + 1(0.707) \approx 2.24 \\
y &= 0 + 10(0.707) + 3 + 4(0.707) + 0 - 1(0.707) - 1 - 1(0.707) \approx 10.49 \\
\hat s &= \operatorname{atan2}(10.49,\ 2.24) \approx 77.9^\circ
\end{aligned}
$$

El error es de casi 18°: el ruido de unas pocas neuronas basta para desviar el voto. Si no hubiera ruido, con los conteos esperados, el vector poblacional daría exactamente 60°.

## 4. Máxima verosimilitud

El vector poblacional no usa todo lo que sabemos. Conocemos las curvas de sintonía y sabemos que el ruido es de Poisson, así que para cada estímulo candidato s podemos calcular la probabilidad de haber visto exactamente esos conteos:

$$
P(\mathbf{n} \mid s) = \prod_i e^{-r_i(s)\,T}\,\frac{\bigl(r_i(s)\,T\bigr)^{n_i}}{n_i!}
$$

El decodificador de **máxima verosimilitud** elige el s que hace más probable lo observado. Es más cómodo maximizar el logaritmo, que convierte el producto en suma; el término n_i! no depende de s y se puede quitar:

$$
\log L(s) = \sum_i \Bigl[\, n_i \log\bigl(r_i(s)\,T\bigr) - r_i(s)\,T \,\Bigr]
$$

En el código lo resolvemos por fuerza bruta: probamos cada grado entero de 0 a 359 y nos quedamos con el mejor. Para el ensayo de arriba, máxima verosimilitud da 70°: 10° de error en vez de 18°. La diferencia está en que también tiene en cuenta que la neurona de 180° tiene una tasa de fondo y que 4 espigas en ella no son tan raras.

## 5. Comparación sobre muchos ensayos

Un ensayo puede ser suerte. Repetimos con 500 direcciones al azar y medimos el error angular medio:

| Ventana T | Vector poblacional | Máxima verosimilitud |
|---|---|---|
| 0.2 s | 11.4° | 11.3° |
| 1.0 s | 5.1° | 4.1° |

Dos lecciones. La primera: más tiempo significa más espigas y menos error relativo; con cinco veces más tiempo el error baja a menos de la mitad, cerca de √5 ≈ 2.2 veces. La segunda: con pocas espigas los dos métodos casi empatan, pero cuando hay suficiente información, máxima verosimilitud la aprovecha mejor. Se puede demostrar que, con muchos datos, ningún decodificador sin sesgo puede ser más preciso que lo que permite la información de Fisher de la población, y máxima verosimilitud se acerca a ese límite.

## 6. Ejemplo en Python sin dependencias

```python
import math
import random

N = 8
preferidas = [k * 360 / N for k in range(N)]      # 0, 45, ..., 315 grados
r_0, r_max = 5.0, 35.0                            # Hz

def tasa(s, pref):
    """Sintonía coseno rectificada: máxima en pref, de fondo en la dirección opuesta."""
    return r_0 + (r_max - r_0) * max(0.0, math.cos(math.radians(s - pref)))

def conteo_poisson(media):
    n, t = 0, random.expovariate(1.0)
    while t < media:
        n += 1
        t += random.expovariate(1.0)
    return n

def vector_poblacional(conteos):
    x = sum(n * math.cos(math.radians(p)) for n, p in zip(conteos, preferidas))
    y = sum(n * math.sin(math.radians(p)) for n, p in zip(conteos, preferidas))
    return math.degrees(math.atan2(y, x)) % 360

def maxima_verosimilitud(conteos, T):
    def log_verosimilitud(s):
        return sum(n * math.log(tasa(s, p) * T) - tasa(s, p) * T
                   for n, p in zip(conteos, preferidas))
    return max(range(360), key=log_verosimilitud)  # prueba cada grado entero

def error_angular(a, b):
    d = abs(a - b) % 360
    return min(d, 360 - d)

# Un ensayo: dirección real 60 grados, ventana de 0.2 s
random.seed(11)
T = 0.2
conteos = [conteo_poisson(tasa(60, p) * T) for p in preferidas]
print(conteos)
print(round(vector_poblacional(conteos), 1), maxima_verosimilitud(conteos, T))
# [2, 10, 3, 4, 4, 1, 1, 1]
# 77.9 70

# 500 ensayos con direcciones al azar, para dos ventanas
for T in (0.2, 1.0):
    random.seed(1)
    e_vp, e_mv = [], []
    for _ in range(500):
        s = random.uniform(0, 360)
        c = [conteo_poisson(tasa(s, p) * T) for p in preferidas]
        e_vp.append(error_angular(vector_poblacional(c), s))
        e_mv.append(error_angular(maxima_verosimilitud(c, T), s))
    print(T, round(sum(e_vp) / 500, 1), round(sum(e_mv) / 500, 1))
# 0.2 11.4 11.3
# 1.0 5.1 4.1
```

## 7. Ejercicios

1. Calcula a mano los conteos esperados de las neuronas que prefieren 45° y 90° cuando s = 60° y T = 0.2 s.
2. Repite el cálculo del vector poblacional con los conteos esperados (4.0, 6.8, 6.2, 2.55, 1, 1, 1, 1). Comprueba que da 60°.
3. ¿Por qué las cuatro neuronas que prefieren 180°, 225°, 270° y 315° tienen el mismo conteo esperado? ¿Qué pasaría con el vector poblacional si su tasa de fondo fuera muy alta?
4. Cambia N a 16 neuronas en el código y repite la comparación con T = 0.2 s. Predice primero si el error bajará.
5. Escribe log L(s) para una sola neurona con conteo n. ¿En qué valor de la tasa esperada r·T es máxima? Interpreta el resultado.
6. ¿Qué supuesto del decodificador de máxima verosimilitud dejaría de cumplirse si las neuronas compartieran ruido, es decir, si todas tendieran a disparar más a la vez en algunos ensayos?

## 8. Respuestas razonadas

1. Para 45°: cos(15°) ≈ 0.966, r = 5 + 30 · 0.966 ≈ 34.0 Hz, y 34.0 · 0.2 ≈ 6.8 espigas. Para 90°: cos(−30°) ≈ 0.866, r ≈ 31.0 Hz, 6.2 espigas.
2. x ≈ 4.0 + 6.8·0.707 + 0 − 2.55·0.707 − 1 − 0.707 + 0 + 0.707 ≈ 6.0; y ≈ 6.8·0.707 + 6.2 + 2.55·0.707 − 0.707 − 1 − 0.707 ≈ 10.4. atan2(10.4, 6.0) ≈ 60.0°.
3. Están a 90° o más de 60°, así que el coseno es cero o negativo y el recorte las deja en la tasa de fondo. Sus votos apuntan en direcciones repartidas y en promedio se anulan con los de las otras neuronas en reposo, pero en cada ensayo añaden ruido. Con una tasa de fondo muy alta, ese ruido crecería y el vector poblacional empeoraría; máxima verosimilitud lo resiste mejor porque sabe cuánto debe disparar cada neurona.
4. Baja: con 16 neuronas hay el doble de espigas y cada dirección queda cubierta por más curvas. El código da 8.4° para el vector poblacional y 7.3° para máxima verosimilitud, frente a 11.4° y 11.3°.
5. log L = n · log(μ) − μ, con μ = r · T. Su derivada es n/μ − 1, que se anula en μ = n. La mejor explicación de un conteo, para una sola neurona, es la tasa que lo habría producido en promedio.
6. La independencia: la probabilidad conjunta se escribió como un producto de Poisson independientes. Con ruido compartido, el producto sobrevalora la evidencia, porque cuenta varias veces la misma fluctuación. Es uno de los temas de la clase 04.

## 9. Conexión con la investigación

La decodificación de poblaciones es la base de las interfaces cerebro–computadora: los sistemas que permiten a personas con parálisis mover un cursor o un brazo robótico leen decenas o cientos de neuronas motoras con decodificadores que empezaron siendo vectores poblacionales y hoy son filtros de Kalman y redes neuronales. También es una pregunta teórica abierta: si el cerebro se comporta como un decodificador de máxima verosimilitud o bayesiano, y cómo lo implementarían redes de neuronas, es un tema central del módulo 05.

## Recursos para profundizar

**Gratuitos**

- [Neuromatch Academy, curso de neurociencia computacional](https://compneuro.neuromatch.io/) — los tutoriales de decodificación y de inferencia bayesiana (inglés).
- [Gerstner et al., *Neuronal Dynamics*, capítulo 7](https://neuronaldynamics.epfl.ch/online/Ch7.html) — trata la variabilidad de las espigas y los códigos de población (inglés).

**Libro comercial opcional**

- [Dayan y Abbott, *Theoretical Neuroscience*](https://mitpressbookstore.mit.edu/book/9780262541855) — el capítulo 3 desarrolla el vector poblacional, la máxima verosimilitud y la información de Fisher.
