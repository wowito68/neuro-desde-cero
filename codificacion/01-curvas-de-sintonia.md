---
title: "01 · Curvas de sintonía"
layout: default
nav_order: 1
permalink: /codificacion/curvas-de-sintonia/
parent: "02 · Codificación neuronal"
---
# 01 · Curvas de sintonía

**Duración sugerida:** 90–110 minutos.

**Requisitos previos:** clase 03 del módulo 01 (tasa de disparo y procesos de Poisson).

**Herramientas:** papel y calculadora; Python recomendado.

## Qué aprenderás

- Describir la respuesta de una neurona a un estímulo con una curva de sintonía.
- Simular ensayos con variabilidad de Poisson y estimar la curva a partir de ellos.
- Medir con d′ (d prima) qué tan bien distingue una neurona dos estímulos parecidos.
- Explicar por qué una neurona distingue mejor en el flanco de su curva que en su pico.

## 1. De la neurona al estímulo

En 1959, David Hubel y Torsten Wiesel registraron neuronas de la corteza visual primaria de un gato mientras le mostraban barras de luz. Cada neurona respondía con fuerza a una orientación concreta, por ejemplo barras verticales, cada vez menos a orientaciones cercanas y casi nada a las perpendiculares.

Esa relación entre el estímulo s y la tasa media r(s) es la **curva de sintonía** de la neurona. Hay curvas de sintonía para la orientación de una barra, la dirección de un movimiento, la frecuencia de un sonido, la posición del animal en una habitación o la posición del brazo antes de moverlo. Es la forma más común de resumir qué "codifica" una neurona.

## 2. Un modelo de curva

Para la orientación se usa a menudo una campana gaussiana sobre una tasa de fondo:

$$
r(s) = r_0 + (r_{\max} - r_0)\,\exp\!\left(-\frac{(s - s_{\text{pref}})^2}{2\sigma^2}\right)
$$

- r_0: tasa de fondo, la que tiene la neurona sin estímulo preferido (aquí 2 Hz).
- r_max: tasa en la orientación preferida (40 Hz).
- s_pref: orientación preferida (90°, una barra vertical).
- σ: ancho de la curva (20°).

Ejemplo a mano, para s = 70°: (70 − 90)² / (2 · 20²) = 400 / 800 = 0.5, y exp(−0.5) ≈ 0.607. Entonces r(70) = 2 + 38 · 0.607 ≈ 25.0 Hz.

| Orientación (°) | 0 | 45 | 70 | 90 | 110 | 135 | 180 |
|---|---|---|---|---|---|---|---|
| r(s) (Hz) | 2.0 | 5.0 | 25.0 | 40.0 | 25.0 | 5.0 | 2.0 |

En una orientación real, 0° y 180° son la misma barra; con σ = 20° la campana ya vale prácticamente r_0 en los extremos, así que no hace falta tratar esa vuelta.

## 3. La respuesta no se repite

Si mostramos la misma barra muchas veces, la neurona no da siempre el mismo número de espigas. Un buen primer modelo, el de la clase 03 del módulo 01, es que el conteo n en una ventana de T segundos sigue una distribución de Poisson con media r(s) · T. Su varianza es igual a su media.

Por eso, un experimento real estima la curva promediando muchos ensayos. Con 30 ensayos de 0.5 s:

| Orientación (°) | Tasa estimada (Hz) | Tasa real (Hz) |
|---|---|---|
| 45 | 4.7 | 5.0 |
| 70 | 25.9 | 25.0 |
| 90 | 41.9 | 40.0 |

El error relativo es mayor donde la tasa es baja: con pocas espigas, cada una pesa más.

## 4. ¿Distingue dos estímulos?

Imagina que el cerebro tiene un solo ensayo de esta neurona y debe decidir si la barra estaba a 70° o a 80°. Las dos distribuciones de conteos se solapan; cuanto menos se solapan, más fácil es decidir. Una medida estándar del solapamiento es **d′**:

$$
d' = \frac{\lvert \mu_2 - \mu_1 \rvert}{\sqrt{(\sigma_1^2 + \sigma_2^2)/2}}
$$

la distancia entre las medias en unidades de desviación típica. Con Poisson, σ² = μ. Valores de d′ cercanos a 1 indican una discriminación modesta (alrededor de 70 % de aciertos); cerca de 0, ninguna.

Ejemplo a mano con T = 0.5 s: r(70) ≈ 25.05 Hz da μ₁ ≈ 12.5 espigas; r(80) ≈ 35.5 Hz da μ₂ ≈ 17.8. La diferencia es 5.2 y la raíz de la varianza media es √15.1 ≈ 3.9, así que d′ ≈ 1.35.

| Par de orientaciones | d′ (T = 0.5 s) |
|---|---|
| 40° vs 50° | 1.06 |
| 70° vs 80° | 1.35 |
| 85° vs 95° | 0.00 |

El último caso sorprende: el par está centrado en la orientación preferida y la neurona responde casi lo mismo a los dos, porque la curva es simétrica. Los estímulos que mejor distingue una neurona **no** son los que más la excitan.

## 5. La pendiente manda

Lo que cuenta para discriminar es cuánto cambia la tasa por grado, la pendiente r′(s), comparada con el ruido. En el pico la pendiente es cero; en el flanco es máxima.

| s (°) | r′(s) (Hz por grado) |
|---|---|
| 50 | 0.514 |
| 70 | 1.152 |
| 90 | 0.000 |

Esta idea tiene una versión precisa, la **información de Fisher**. Para conteos de Poisson vale I_F(s) = T · r′(s)² / r(s), y 1/√I_F aproxima el cambio de estímulo más pequeño que se puede distinguir con d′ = 1. En s = 70° y T = 0.5 s: I_F = 0.5 · 1.152² / 25.05 ≈ 0.0265 por grado², y 1/√0.0265 ≈ 6.1°.

## 6. Ejemplo en Python sin dependencias

```python
import math
import random

r_0, r_max = 2.0, 40.0        # Hz: tasa de fondo y tasa máxima
s_pref, sigma = 90.0, 20.0    # grados: orientación preferida y ancho

def sintonia(s):
    """Tasa media (Hz) ante una barra con orientación s (grados)."""
    return r_0 + (r_max - r_0) * math.exp(-(s - s_pref) ** 2 / (2 * sigma ** 2))

def conteo_poisson(media):
    """Número de espigas de Poisson con esa media (clase 03 del módulo 01)."""
    n, t = 0, random.expovariate(1.0)
    while t < media:
        n += 1
        t += random.expovariate(1.0)
    return n

# 1. La curva de sintonía
for s in (0, 45, 70, 90, 110, 135, 180):
    print(s, round(sintonia(s), 1))
# 0 2.0 / 45 5.0 / 70 25.0 / 90 40.0 / 110 25.0 / 135 5.0 / 180 2.0

# 2. Un experimento simulado: 30 ensayos de 0.5 s por orientación
random.seed(5)
T = 0.5
for s in (45, 70, 90):
    conteos = [conteo_poisson(sintonia(s) * T) for _ in range(30)]
    print(s, round(sum(conteos) / len(conteos) / T, 1), round(sintonia(s), 1))
# 45 4.7 5.0 / 70 25.9 25.0 / 90 41.9 40.0

# 3. ¿Distingue esta neurona dos orientaciones separadas 10 grados?
def d_prima(s1, s2, T):
    m1, m2 = sintonia(s1) * T, sintonia(s2) * T
    return abs(m2 - m1) / math.sqrt((m1 + m2) / 2)   # en Poisson, varianza = media

for s1, s2 in ((40, 50), (70, 80), (85, 95)):
    print(s1, s2, round(d_prima(s1, s2, T), 2))
# 40 50 1.06 / 70 80 1.35 / 85 95 0.0

# 4. La pendiente de la curva explica dónde se discrimina mejor
def pendiente(s, h=1e-4):
    return (sintonia(s + h) - sintonia(s - h)) / (2 * h)

for s in (50, 70, 90):
    print(s, round(pendiente(s), 3))
# 50 0.514 / 70 1.152 / 90 0.0
```

Con `random.seed(5)` obtendrás los mismos números que en la tabla de la sección 3; con otra semilla cambiarán un poco, que es justo el punto.

## 7. Ejercicios

1. Calcula a mano r(60). ¿Por qué r(120) da lo mismo?
2. Con T = 2 s, ¿cuánto vale d′ para 70° vs 80°? Predice el resultado antes de calcularlo: ¿cómo crece d′ con T?
3. Si una neurona tiene r = 25 Hz y contamos 0.5 s, ¿cuál es la desviación típica del conteo? ¿Y la del conteo dividido por T, es decir, de la tasa estimada en un ensayo?
4. Calcula la información de Fisher en s = 50° con T = 0.5 s. ¿Discrimina mejor o peor que en 70°?
5. Una segunda neurona es igual a la primera pero prefiere 70°. Sin calcular, ¿qué d′ tendrá para 65° vs 75°? ¿Será mayor o menor que 1.35 para 70° vs 80°?
6. Cambia σ a 10° en el código. ¿Qué pasa con d′ para 70° vs 80° y para 40° vs 50°? Explica el resultado con la pendiente.

## 8. Respuestas razonadas

1. (60 − 90)² / 800 = 1.125 y exp(−1.125) ≈ 0.325, así que r(60) ≈ 2 + 38 · 0.325 ≈ 14.3 Hz. r(120) es igual porque la campana es simétrica alrededor de 90°: 120 está 30° del otro lado.
2. Las dos medias y la varianza crecen con T, así que la diferencia crece como T y la desviación típica como √T: d′ crece como √T. Con T = 2 s, cuatro veces más tiempo que 0.5 s, d′ se duplica: 2.69.
3. La media es 12.5 espigas y la desviación típica √12.5 ≈ 3.5. Dividida por T: 3.5 / 0.5 ≈ 7.1 Hz. Un solo ensayo da una tasa muy ruidosa: 25 ± 7 Hz.
4. r(50) ≈ 7.14 Hz y r′(50) ≈ 0.514, así que I_F = 0.5 · 0.514² / 7.14 ≈ 0.0185 por grado² y 1/√I_F ≈ 7.3°. Peor que en 70° (6.1°), pero no por mucho: la pendiente es menor, aunque el ruido también.
5. Para 65° vs 75°, d′ = 0: el par está centrado en su pico. Para 70° vs 80°, menor: uno de los dos estímulos está en el pico, donde la pendiente es cero, y el código da d′ ≈ 0.51. La misma pareja de estímulos es fácil para una neurona y difícil para otra.
6. Con σ = 10° la curva es más estrecha y más empinada en sus flancos, pero cae a la tasa de fondo mucho antes. El d′ de 70° vs 80° sube de 1.35 a 3.16, porque ese par cae ahora en el flanco más empinado; el de 40° vs 50° baja de 1.06 a 0.01, porque los dos quedan en la tasa de fondo. Las curvas estrechas discriminan mejor, pero en un rango más pequeño.

## 9. Conexión con la investigación

Las curvas de sintonía son la descripción básica de casi cualquier registro de neuronas sensoriales y motoras. La información de Fisher es la herramienta con la que se estudia cuánta precisión puede tener una población y cómo la reducen las correlaciones de ruido entre neuronas, un tema que retomaremos en la clase 04. También es el punto de partida de la siguiente clase: si cada neurona da una respuesta ruidosa, el estímulo hay que leerlo a partir de muchas a la vez.

## Recursos para profundizar

**Gratuitos**

- [Hubel y Wiesel, *Receptive fields of single neurones in the cat's striate cortex* (1959)](https://pmc.ncbi.nlm.nih.gov/articles/PMC1363130/) — el artículo original (inglés).
- [Neuromatch Academy, curso de neurociencia computacional](https://compneuro.neuromatch.io/) — tutoriales en Python sobre modelos de codificación (inglés).

**Libro comercial opcional**

- [Dayan y Abbott, *Theoretical Neuroscience*](https://mitpressbookstore.mit.edu/book/9780262541855) — el capítulo 1 presenta las curvas de sintonía y el capítulo 3 la discriminación.
