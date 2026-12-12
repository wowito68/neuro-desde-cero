---
title: "03 · Información en las espigas"
layout: default
nav_order: 3
permalink: /codificacion/informacion/
parent: "02 · Codificación neuronal"
---
# 03 · Información en las espigas

**Duración sugerida:** 100–120 minutos.

**Requisitos previos:** clases 01 y 02 de este módulo; logaritmos y probabilidad condicional.

**Herramientas:** papel y calculadora; Python recomendado.

## Qué aprenderás

- Definir la entropía de una distribución y calcularla en bits.
- Separar la variabilidad de una respuesta en la parte que depende del estímulo y la que es ruido.
- Calcular la información mutua entre un estímulo y un conteo de espigas.
- Relacionar la información con el error de la mejor decisión posible.

## 1. Una pregunta con unidades

Las clases anteriores midieron qué tan bien se distingue un estímulo con d′, con la información de Fisher o con el error de un decodificador. Cada medida depende de una pregunta concreta. Claude Shannon propuso en 1948 una medida general, sin elegir decodificador: la **información**, que se mide en **bits**. Un bit es lo que aprendes al conocer el resultado de una moneda justa.

## 2. Entropía

La entropía de una variable con probabilidades p_1, …, p_k mide cuánta incertidumbre hay antes de conocer su valor:

$$
H = -\sum_i p_i \log_2 p_i
$$

- Moneda justa (0.5, 0.5): H = 1 bit.
- Moneda cargada (0.9, 0.1): H ≈ 0.469 bits. Casi siempre sabes qué saldrá.
- Ocho opciones igual de probables: H = log₂ 8 = 3 bits. Necesitas tres preguntas de sí o no.

La entropía es máxima cuando todas las opciones son igual de probables y es cero cuando el resultado es seguro.

## 3. Variabilidad útil y ruido

Ahora la variable es el conteo de espigas N de una neurona. Supongamos que hay dos estímulos igual de probables: ante A la neurona dispara a 5 Hz y ante B a 20 Hz, con conteos de Poisson en una ventana T.

La entropía total H(N) mide cuánto varía el conteo de un ensayo a otro, mezclando los dos estímulos. Pero parte de esa variabilidad ocurriría aunque el estímulo fuera siempre el mismo: es el ruido de Poisson. Esa parte es la **entropía condicional** H(N | S), el promedio de la entropía de N para cada estímulo. Lo que queda es la variabilidad que se debe al estímulo, la **información mutua**:

$$
I(S; N) = H(N) - H(N \mid S)
$$

I(S; N) responde a: ¿cuántos bits sobre el estímulo aprendo, en promedio, al ver el conteo? Con dos estímulos equiprobables no puede pasar de 1 bit.

## 4. Ejemplo a mano

Con T = 0.1 s, los conteos medios son 0.5 espigas ante A y 2 ante B. La probabilidad de no ver ninguna espiga es e^(−0.5) ≈ 0.607 ante A y e^(−2) ≈ 0.135 ante B. Si en un ensayo no aparece ninguna espiga, por la regla de Bayes:

$$
P(A \mid N = 0) = \frac{0.607}{0.607 + 0.135} \approx 0.82
$$

Un ensayo sin espigas inclina mucho la balanza hacia A, pero no la decide. Con conteos tan pequeños, la mayoría de los ensayos son ambiguos.

## 5. Cuánta información cabe en una ventana

| T (s) | H(N) | H(N \| S) | I(S; N) |
|---|---|---|---|
| 0.05 | 1.545 | 1.387 | 0.158 |
| 0.1 | 2.187 | 1.899 | 0.288 |
| 0.2 | 2.931 | 2.446 | 0.485 |
| 0.5 | 3.963 | 3.168 | 0.794 |
| 1.0 | 4.643 | 3.691 | 0.951 |

Todo en bits. Las dos entropías crecen con T, porque hay más conteos posibles, pero su diferencia crece más despacio y se acerca a 1 bit sin pasarlo. Con 1 s, la neurona casi resuelve la pregunta de A o B.

La misma tendencia aparece en el error de la mejor regla posible, que en este caso es un umbral sobre el conteo:

| T (s) | Error mínimo |
|---|---|
| 0.1 | 0.248 |
| 0.2 | 0.159 |
| 0.5 | 0.055 |
| 1.0 | 0.012 |

Si los estímulos son cuatro (5, 10, 15 y 20 Hz), el máximo es log₂ 4 = 2 bits. Con T = 0.2 s la neurona da solo 0.312 bits; con 1 s, 0.917; con 5 s, 1.704. Distinguir entre más opciones cercanas exige mucho más tiempo.

## 6. Ejemplo en Python sin dependencias

```python
import math

def poisson(n, media):
    """Probabilidad de contar n espigas si la media es 'media'."""
    return math.exp(-media) * media ** n / math.factorial(n)

def entropia(p):
    """Entropía en bits de una lista de probabilidades."""
    return -sum(x * math.log2(x) for x in p if x > 0)

print(round(entropia([0.5, 0.5]), 3), round(entropia([0.9, 0.1]), 3),
      round(entropia([1 / 8] * 8), 3))
# 1.0 0.469 3.0

def informacion(tasas, T, n_max=150):
    """Información mutua (bits) entre estímulos equiprobables y el conteo en T s."""
    p_s = 1 / len(tasas)
    p_n_dado_s = [[poisson(n, r * T) for n in range(n_max)] for r in tasas]
    p_n = [sum(p_s * fila[n] for fila in p_n_dado_s) for n in range(n_max)]
    H_N = entropia(p_n)                                       # variabilidad total
    H_N_dado_S = sum(p_s * entropia(fila) for fila in p_n_dado_s)  # ruido
    return H_N, H_N_dado_S, H_N - H_N_dado_S

# Dos estímulos: la neurona dispara a 5 Hz ante A y a 20 Hz ante B
for T in (0.05, 0.1, 0.2, 0.5, 1.0):
    H, H_ruido, I = informacion([5, 20], T)
    print(T, round(H, 3), round(H_ruido, 3), round(I, 3))
# 0.05 1.545 1.387 0.158
# 0.1 2.187 1.899 0.288
# 0.2 2.931 2.446 0.485
# 0.5 3.963 3.168 0.794
# 1.0 4.643 3.691 0.951

# Cuatro estímulos: 5, 10, 15 y 20 Hz (el máximo posible es 2 bits)
for T in (0.2, 1.0, 5.0):
    print(T, round(informacion([5, 10, 15, 20], T)[2], 3))
# 0.2 0.312 / 1.0 0.917 / 5.0 1.704

# Error de la mejor regla posible para adivinar A o B a partir del conteo
def error_minimo(tasas, T, n_max=150):
    return sum(0.5 * min(poisson(n, tasas[0] * T), poisson(n, tasas[1] * T))
               for n in range(n_max))

for T in (0.1, 0.2, 0.5, 1.0):
    print(T, round(error_minimo([5, 20], T), 3))
# 0.1 0.248 / 0.2 0.159 / 0.5 0.055 / 1.0 0.012
```

`n_max = 150` corta la suma de Poisson en 150 espigas. Para las medias de esta clase, hasta 100 espigas con 20 Hz durante 5 s, la probabilidad que queda fuera es despreciable.

## 7. Ejercicios

1. Calcula a mano la entropía de una variable con probabilidades 0.5, 0.25 y 0.25.
2. ¿Cuánto vale I(S; N) si la neurona disparara a 10 Hz ante A y ante B? Responde sin código.
3. Con T = 0.1 s, calcula a mano la probabilidad de ver N = 0 sin saber el estímulo. ¿Por qué esa probabilidad no es 0.607 ni 0.135?
4. ¿Por qué I(S; N) nunca puede ser mayor que H(S), la entropía del estímulo?
5. Cambia las tasas a 5 y 40 Hz en el código. ¿Necesitas más o menos tiempo para llegar a 0.9 bits?
6. La información de la sección 5 usa solo el número de espigas. Da un ejemplo de dos trenes de espigas con el mismo conteo que podrían llevar información distinta.

## 8. Respuestas razonadas

1. H = −(0.5 · log₂ 0.5 + 2 · 0.25 · log₂ 0.25) = 0.5 + 0.5 + 0.5 = 1.5 bits.
2. Cero. Si la distribución de N es la misma para los dos estímulos, H(N) = H(N | S) y ver el conteo no enseña nada sobre el estímulo.
3. P(N = 0) = 0.5 · 0.607 + 0.5 · 0.135 ≈ 0.371. Es la mezcla de los dos casos, porque cada estímulo aparece la mitad de las veces.
4. Porque I(S; N) también se puede escribir como H(S) − H(S | N), y una entropía nunca es negativa. No se puede aprender sobre el estímulo más de lo que había por saber: aquí, 1 bit.
5. Menos. Con tasas más separadas, las dos distribuciones de conteo se solapan menos desde ventanas cortas: `informacion([5, 40], T)` da 0.876 bits con T = 0.2 s y 0.953 con 0.3 s, mientras que con 5 y 20 Hz hacía falta entre 0.5 y 1 s.
6. Diez espigas repartidas de forma regular y diez espigas agrupadas en una ráfaga al principio. Si el estímulo cambia cuándo se producen las espigas y no cuántas, un código de conteo no lo ve. Es la idea de la codificación temporal, la clase 05 de este módulo.

## 9. Conexión con la investigación

La teoría de la información permite comparar códigos muy distintos con la misma unidad. Con ella se ha medido que algunas neuronas sensoriales transmiten alrededor de 1 a 3 bits por espiga, y se ha propuesto la hipótesis de la **codificación eficiente**: los sistemas sensoriales estarían ajustados para transmitir la mayor información posible sobre los estímulos naturales con un gasto de espigas limitado. Esa idea conecta con la codificación predictiva del módulo 05 y con el análisis de datos del módulo 06, donde estimar información a partir de pocos ensayos es un problema difícil por sí mismo.

## Recursos para profundizar

**Gratuitos**

- [Neuromatch Academy, *Model Types*, tutorial 3](https://compneuro.neuromatch.io/tutorials/W1D1_ModelTypes/student/W1D1_Tutorial3.html) — calcula la entropía de los intervalos entre espigas en Python (inglés).
- [MacKay, *Information Theory, Inference, and Learning Algorithms*](https://www.inference.org.uk/mackay/itila/) — el libro completo es de lectura libre en la web de su autor; los capítulos 2 y 8 cubren entropía e información mutua (inglés).

**Libro comercial opcional**

- [Dayan y Abbott, *Theoretical Neuroscience*](https://mitpressbookstore.mit.edu/book/9780262541855) — el capítulo 4 aplica la teoría de la información a las espigas.
