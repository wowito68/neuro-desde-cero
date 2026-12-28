---
title: "01 · Curvas de sintonía"
layout: default
nav_order: 1
permalink: /codificacion/curvas-de-sintonia/
parent: "02 · Codificación neuronal"
---
# 01 · Curvas de sintonía

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 6 y la segunda la lectura y las secciones 8 a 11.

**Requisitos previos:** clase 03 del módulo 01 (tasa de disparo y procesos de Poisson).

**Herramientas:** papel y calculadora; Python recomendado.

## Cómo leer esta clase

Las secciones 1 a 5 presentan la curva de sintonía, la variabilidad de Poisson entre ensayos y dos medidas de qué tan bien distingue una neurona dos estímulos: d′ y la información de Fisher. Haz a mano las cuentas de las secciones 2 y 4 antes de correr el código de la sección 6. La sección 7 es una lectura de Fechner, de 1860, con la ley de Weber sobre la diferencia apenas perceptible, el problema que esta clase permite plantear en términos de neuronas. Las secciones 8 a 11 sacan consecuencias: cómo pasar de d′ a porcentaje de aciertos, por qué una sola neurona no cumple la ley de Weber y una población sí, y cuántos ensayos hacen falta para medir bien una curva. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Describir la respuesta de una neurona a un estímulo con una curva de sintonía.
- Simular ensayos con variabilidad de Poisson y estimar la curva a partir de ellos.
- Medir con d′ (d prima) qué tan bien distingue una neurona dos estímulos parecidos.
- Explicar por qué una neurona distingue mejor en el flanco de su curva que en su pico.
- Leer el enunciado de la ley de Weber y traducirlo a información de Fisher.
- Convertir un d′ en porcentaje de aciertos en tareas de uno y dos estímulos.
- Explicar cómo una población de neuronas con intensidades medias distintas cumple la ley de Weber.
- Calcular el error estándar de una tasa estimada y cuántos ensayos hacen falta para medirla.

## 1. De la neurona al estímulo

En 1959, David Hubel y Torsten Wiesel registraron neuronas de la corteza visual primaria de un gato mientras le mostraban barras de luz. Cada neurona respondía con fuerza a una orientación concreta, por ejemplo barras verticales, cada vez menos a orientaciones cercanas y casi nada a las perpendiculares.

Esa relación entre el estímulo s y la tasa media r(s) es la **curva de sintonía** de la neurona. Hay curvas de sintonía para la orientación de una barra, la dirección de un movimiento, la frecuencia de un sonido, la posición del animal en una habitación o la posición del brazo antes de moverlo. Es la forma más común de resumir qué "codifica" una neurona.

La idea de que una neurona informa con su tasa de disparo es anterior a Hubel y Wiesel. En 1926, Edgar Adrian e Yngve Zotterman registraron una sola fibra sensorial de un músculo de rana y vieron que, al estirar más el músculo, las espigas no se hacían más grandes, sino más frecuentes. Como cada espiga es todo o nada, como vimos en la clase 02 del módulo 01, la intensidad tiene que ir en el número de espigas por segundo. Hubel y Wiesel encontraron su primera neurona sensible a la orientación casi por accidente: la célula respondió con fuerza no a las manchas de luz que proyectaban, sino al borde de la laminilla de vidrio que las sostenía al deslizarla en el proyector. Recibieron el Nobel en 1981.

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

Cuando la curva es ancha, la vuelta sí importa, y se usa una función que ya es periódica. Para la orientación, que se repite cada 180°, una elección común es la llamada función de von Mises:

$$
r(s) = r_0 + (r_{\max} - r_0)\,\exp\!\bigl(\kappa\,[\cos(2(s - s_{\text{pref}})) - 1]\bigr)
$$

El factor 2 dentro del coseno hace que la curva tenga período de 180°, y κ controla el ancho: un κ grande da una curva estrecha, casi gaussiana cerca del pico. Para la dirección de un movimiento, que sí se repite cada 360°, se quita el 2. Las neuronas de la corteza motora que estudiaremos en la clase 02 tienen curvas aún más simples, casi un coseno puro.

## 3. La respuesta no se repite

Si mostramos la misma barra muchas veces, la neurona no da siempre el mismo número de espigas. Un buen primer modelo, el de la clase 03 del módulo 01, es que el conteo n en una ventana de T segundos sigue una distribución de Poisson con media r(s) · T. Su varianza es igual a su media.

Por eso, un experimento real estima la curva promediando muchos ensayos. Con 30 ensayos de 0.5 s:

| Orientación (°) | Tasa estimada (Hz) | Tasa real (Hz) |
|---|---|---|
| 45 | 4.7 | 5.0 |
| 70 | 25.9 | 25.0 |
| 90 | 41.9 | 40.0 |

El error relativo es mayor donde la tasa es baja: con pocas espigas, cada una pesa más.

La sección 11 hace estas cuentas con cuidado. Conviene saber también que Poisson es solo un primer modelo. En la corteza, la varianza de los conteos suele ser algo mayor que la media, con un factor de Fano entre 1 y 1.5, como vimos en la clase 03 del módulo 01. David Tolhurst y sus colaboradores lo midieron en 1983 en la corteza visual del gato con estímulos repetidos. Un ruido mayor que el de Poisson reduce todos los d′ de esta clase en la raíz cuadrada de ese factor.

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

El d′ viene de la **teoría de detección de señales**, que los ingenieros de radar desarrollaron para decidir si un eco débil era un avión o ruido, y que Wilson Tanner y John Swets llevaron a la psicología en 1954. Su gran aporte fue separar dos cosas que un porcentaje de aciertos mezcla: la sensibilidad, que d′ mide, y el criterio, la tendencia a decir "sí" o "no" cuando hay duda. Un observador cauto y uno impulsivo pueden tener el mismo d′ y porcentajes de aciertos distintos. La sección 8 muestra cómo pasar de uno a otro.

## 5. La pendiente manda

Lo que cuenta para discriminar es cuánto cambia la tasa por grado, la pendiente r′(s), comparada con el ruido. En el pico la pendiente es cero; en el flanco es máxima.

| s (°) | r′(s) (Hz por grado) |
|---|---|
| 50 | 0.514 |
| 70 | 1.152 |
| 90 | 0.000 |

Esta idea tiene una versión precisa, la **información de Fisher**. Para conteos de Poisson vale I_F(s) = T · r′(s)² / r(s), y 1/√I_F aproxima el cambio de estímulo más pequeño que se puede distinguir con d′ = 1. En s = 70° y T = 0.5 s: I_F = 0.5 · 1.152² / 25.05 ≈ 0.0265 por grado², y 1/√0.0265 ≈ 6.1°.

La información de Fisher viene de la estadística: Ronald Fisher la definió en la década de 1920 para medir cuánta información sobre un parámetro hay en unos datos. Su importancia viene de un teorema, la **cota de Cramér–Rao**: ningún método que estime el estímulo a partir de las espigas sin error sistemático puede tener una varianza menor que 1 / I_F. Es un límite para cualquier decodificador, por ingenioso que sea, y por eso es tan útil. Además, si varias neuronas tienen ruidos independientes, sus informaciones de Fisher se suman, como mostraron Michael Paradiso en 1988 y Sebastian Seung y Haim Sompolinsky en 1993. La sección 10 usa esa suma, y la clase 02 la convierte en un decodificador.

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

## 7. Lectura: Weber, Fechner y la diferencia apenas perceptible

**Contexto.** La pregunta de la sección 4, cuánto tiene que cambiar un estímulo para que se note el cambio, es mucho más vieja que la neurofisiología. Ernst Heinrich Weber, profesor de anatomía en Leipzig, la estudió en las décadas de 1830 y 1840 con pesos puestos sobre la mano, líneas dibujadas y tonos, y encontró una regularidad sorprendente. Su colega Gustav Theodor Fechner, físico de formación, la convirtió en 1860 en el punto de partida de una ciencia nueva, la **psicofísica**, que quería medir las sensaciones con la misma exactitud que la física mide los estímulos. Fechner le dio a la regularidad el nombre de "ley de Weber" y la discutió con detalle en el capítulo IX de sus *Elemente der Psychophysik*. El pasaje que sigue reúne su enunciado, la cita que hace de Weber y uno de sus ejemplos.

> Ante todo puede decirse: una diferencia entre dos estímulos, que también puede entenderse como un incremento positivo o negativo de uno u otro estímulo, se siente siempre igual de grande, o da la misma diferencia de sensación, el mismo incremento de sensación, si su relación con los estímulos entre los que existe, o, si se la entiende como incremento, su relación con el estímulo al que se añade, sigue siendo la misma, por mucho que cambie su magnitud absoluta. De modo que, por ejemplo, un incremento de 1 sobre un estímulo cuya intensidad se expresa por 100 se siente con la misma fuerza que un incremento de 2 sobre un estímulo de intensidad 200, o de 3 sobre un estímulo de intensidad 300, y así sucesivamente.
>
> […]
>
> [Weber escribe:] "He mostrado que el resultado en la determinación de los pesos es el mismo, ya se tomen onzas o medias onzas, pues no importa el número de granos que forman el exceso de peso, sino si el exceso es la trigésima o la quincuagésima parte del peso que se compara con un segundo peso. Lo mismo ocurre al comparar la longitud de dos líneas y la altura de dos tonos. […] Tampoco aquí importa, por lo tanto, el número de vibraciones que un tono tiene de más que el otro, sino la relación entre los números de vibraciones de los dos tonos que comparamos."
>
> "La captación de las relaciones entre magnitudes enteras, sin haber medido esas magnitudes con una escala más pequeña ni haber conocido su diferencia absoluta, es un fenómeno psicológico sumamente interesante. En la música captamos las relaciones entre los tonos sin conocer los números de vibraciones, en la arquitectura las relaciones entre magnitudes espaciales sin haberlas determinado en pulgadas, y del mismo modo captamos las magnitudes de sensibilidad o de fuerza al comparar los pesos."
>
> […]
>
> De noche todo el mundo ve las estrellas; a plena luz del día no se ven ni siquiera estrellas como Sirio y Júpiter. Sin embargo, la diferencia absoluta de brillo entre los lugares del cielo donde están las estrellas y los lugares que los rodean es tan grande como de noche. Solo se ha añadido a la intensidad de ambos, por la luz del día, una misma cantidad.
>
> — Gustav Theodor Fechner, *Elemente der Psychophysik*, primera parte, Leipzig, Breitkopf und Härtel, 1860, capítulo IX, con una cita de Ernst Heinrich Weber, "Der Tastsinn und das Gemeingefühl", 1846 (traducción propia desde el alemán)

**Preguntas guía.**

1. Escribe la ley de Weber como una fórmula: si ΔI es el cambio apenas perceptible sobre un estímulo de intensidad I, ¿qué cantidad permanece constante?
2. Según Weber, un exceso de peso de una trigésima parte apenas se nota. ¿Cuál es entonces el cambio apenas perceptible sobre 300 gramos? ¿Y sobre 3 kilos?
3. ¿Por qué las estrellas desaparecen de día, si su luz sigue llegando igual? Explícalo con la ley de Weber.
4. En la sección 4, la neurona distinguía 70° de 80° con d′ ≈ 1.35. ¿Qué tendría que ser cierto de la curva de sintonía para que distinguiera 140° de 160° igual de bien? ¿Tiene sentido hablar de ley de Weber para la orientación?
5. Weber habla de lo que el sujeto "nota". ¿Qué tendría que pasar en las neuronas para que esa regla se cumpla en la conducta?

**Comentario.** La ley de Weber dice que lo que importa para notar una diferencia no es su tamaño absoluto, sino su tamaño relativo: ΔI / I es constante. Si una trigésima parte apenas se nota, sobre 300 gramos hacen falta unos 10 gramos de más, y sobre 3 kilos unos 100. Fechner fue más lejos. Supuso que cada diferencia apenas perceptible es un escalón igual de sensación, y de ahí dedujo que la sensación crece como el logaritmo del estímulo, la **ley de Fechner**. Esa segunda parte resultó más discutible: en los años cincuenta del siglo XX, Stanley Smith Stevens mostró que cuando se pide a las personas que estimen directamente la intensidad de lo que sienten, la relación se parece más a una potencia que a un logaritmo. Pero la ley de Weber, con sus límites, sigue en pie para muchos sentidos, y Fechner mismo advierte en el capítulo que falla cerca de la oscuridad total y con luces que deslumbran.

El ejemplo de las estrellas es de los más claros que se han escrito sobre la percepción. De noche, Sirio añade su luz a un cielo casi negro, y la diferencia relativa es enorme. De día añade exactamente la misma luz a un cielo brillante, y la diferencia relativa se vuelve diminuta, por debajo del umbral. Nada cambió en la estrella; cambió el fondo contra el que se compara.

Lo que Weber y Fechner no podían hacer era buscar la regla dentro del sistema nervioso. Esta clase ya tiene las herramientas para hacerlo. El cambio apenas perceptible es, en el lenguaje de la sección 5, el cambio de estímulo que da d′ ≈ 1, y su tamaño lo fija la información de Fisher. La pregunta 5 tiene entonces una forma precisa: ¿qué curvas de sintonía y qué ruido hacen que 1 / √I_F crezca en proporción a I? Las secciones 9 y 10 la responden. La pregunta 4 recuerda que la ley de Weber tiene sentido para magnitudes que van de cero a mucho, como la intensidad, el peso o la longitud, y no para una magnitud circular como la orientación, donde no hay un "más" y un "menos".

## 8. De d′ a porcentaje de aciertos

Un d′ es fácil de calcular pero difícil de imaginar. Lo que se mide en un experimento de conducta es el porcentaje de respuestas correctas, y la relación entre los dos depende de la tarea. Si el sujeto ve un solo estímulo y tiene que decir cuál de los dos era, y usa el mejor criterio posible, el porcentaje de aciertos es Φ(d′ / 2), donde Φ es la distribución normal acumulada. Si ve los dos estímulos, uno después del otro, y tiene que decir en qué orden llegaron, compara dos medidas y el porcentaje es Φ(d′ / √2).

Para la neurona de esta clase, con T = 0.5 s:

- **40° contra 50°,** con d′ = 1.06: 70.2 % de aciertos con un solo estímulo y 77.3 % con dos.
- **70° contra 80°,** con d′ = 1.35: 75.0 % y 83.0 %.
- **70° contra 80° con T = 2 s,** con d′ = 2.69: 91.1 % y 97.1 %.
- **85° contra 95°,** con d′ = 0: 50 %, el azar, en las dos tareas.

Este paso permite comparar una neurona con un animal. Kenneth Britten, Michael Shadlen, William Newsome y Anthony Movshon lo hicieron en 1992 con monos que decidían hacia dónde se movía una nube de puntos. Construyeron, para cada neurona del área visual MT, una curva **neurométrica**, el porcentaje de aciertos de un observador ideal que solo viera esa neurona, y la compararon con la curva **psicométrica** del mono. Encontraron que muchas neuronas eran, por sí solas, casi tan sensibles como el animal entero. Eso planteó un rompecabezas que la clase 04 retoma: si el mono tiene miles de neuronas así, ¿por qué no es mucho mejor que una sola?

## 9. La ley de Weber en una neurona

Para buscar la ley de Weber en una neurona necesitamos una que codifique intensidad, no orientación. Una forma común de su curva de sintonía, que Ken Naka y William Rushton usaron en 1966 para las respuestas de la retina, es una saturación:

$$
r(I) = r_0 + r_{\max}\,\frac{I}{I + c}
$$

La tasa crece con la intensidad I, llega a la mitad de su rango cuando I = c y se satura para intensidades mucho mayores. Con una tasa de fondo de 2 Hz, una tasa máxima de 60 Hz por encima de ella, c = 10 y T = 0.5 s, la información de Fisher de Poisson da el cambio apenas perceptible para cada intensidad, y su cociente con la intensidad es la **fracción de Weber** de la neurona.

La fracción vale 0.78 con I = 1, baja a 0.53 con I = 3 y con I = 10, y vuelve a subir: 0.86 con I = 30, 2.14 con I = 100 y 18.8 con I = 1000. La neurona cumple aproximadamente la ley de Weber solo en un intervalo estrecho, más o menos entre un tercio de su intensidad media c y c misma, donde su curva sube con más fuerza en relación con la intensidad. Por debajo, su respuesta se pierde en la tasa de fondo. Por encima está saturada, y casi no cambia por mucho que suba el estímulo. Una sola neurona no explica que podamos ver tanto con la luz de la luna como con la del mediodía, que es cientos de miles de veces más intensa.

## 10. Una población que cumple la ley de Weber

La solución que usa el sistema nervioso es repartir el trabajo. Si en lugar de una neurona hay muchas, cada una con su intensidad media c en un lugar distinto de la escala, en cualquier intensidad habrá alguna en su intervalo útil. A esta división del rango se le llama a veces **fraccionamiento del rango**, y en la retina tiene una versión famosa: los bastones trabajan con poca luz y los conos con mucha.

Con once neuronas como la de la sección 9, con c de 0.1 a 10,000, dos por cada factor de diez, y suponiendo que sus ruidos son independientes, la información de Fisher se suma. La fracción de Weber de la población resulta de 0.304 con I = 1, 10 y 100, y de 0.311 con I = 1000: constante a lo largo de tres órdenes de magnitud. La ley de Weber, que ninguna neurona cumplía, aparece en el conjunto. Además, la población es más precisa que cualquiera de sus miembros, porque en cada intensidad varias neuronas contribuyen a la vez.

Hay otros mecanismos que ayudan, y en la retina real trabajan juntos. El más importante es la **adaptación**: una misma neurona mueve su intensidad media c según la luz de fondo de los últimos segundos, de modo que su curva se desliza para quedar centrada donde está el estímulo. Con la adaptación, una sola neurona puede cumplir la ley de Weber en un rango mucho mayor, a cambio de olvidar el nivel absoluto de luz. Es la razón por la que, al entrar en un cuarto oscuro, al principio no se ve nada.

El código siguiente, independiente del de la sección 6, calcula los porcentajes de la sección 8 y las fracciones de Weber de estas dos secciones:

```python
import math

def phi(z):
    """Distribución normal acumulada."""
    return 0.5 * (1 + math.erf(z / math.sqrt(2)))

# De d' a porcentaje de aciertos
for d in (0.0, 1.06, 1.35, 2.69):
    print(d, round(phi(d / 2), 3), round(phi(d / math.sqrt(2)), 3))
# 0.0 0.5 0.5 / 1.06 0.702 0.773 / 1.35 0.75 0.83 / 2.69 0.911 0.971

# Una neurona que codifica intensidad (curva de Naka y Rushton)
r_0, r_max, T = 2.0, 60.0, 0.5

def tasa(I, c):
    return r_0 + r_max * I / (I + c)

def fisher(I, cs):
    """Información de Fisher de varias neuronas de Poisson independientes."""
    total = 0.0
    for c in cs:
        pendiente = r_max * c / (I + c) ** 2
        total += T * pendiente ** 2 / tasa(I, c)
    return total

def fraccion_de_weber(I, cs):
    return (1 / math.sqrt(fisher(I, cs))) / I    # cambio apenas notable / I

una = [10.0]
poblacion = [10 ** (k / 2) for k in range(-2, 9)]   # c de 0.1 a 10 000
for I in (1, 3, 10, 30, 100, 1000):
    print(I, round(fraccion_de_weber(I, una), 2), round(fraccion_de_weber(I, poblacion), 3))
# 1 0.78 0.304 / 3 0.53 0.304 / 10 0.53 0.304
# 30 0.86 0.304 / 100 2.14 0.304 / 1000 18.84 0.311
```

## 11. ¿Cuántos ensayos hacen falta?

La tabla de la sección 3 muestra estimaciones que se apartan de la tasa real. ¿Son errores grandes o pequeños? Con conteos de Poisson, la tasa estimada con N ensayos de duración T tiene un **error estándar** de √(r / (N · T)). Con N = 30 y T = 0.5 s:

- **A 90°,** con r = 40 Hz, el error estándar es √(40 / 15) ≈ 1.63 Hz. La estimación de 41.9 Hz está a 1.16 errores estándar de la tasa real.
- **A 70°,** con r = 25 Hz, es ≈ 1.29 Hz. La estimación de 25.9 Hz está a 0.70 errores estándar.
- **A 45°,** con r = 5 Hz, es ≈ 0.58 Hz. La estimación de 4.7 Hz está a 0.52 errores estándar.

Las tres diferencias son del tamaño que se espera por azar. El error absoluto es mayor donde la tasa es alta, pero el error relativo, el cociente con la tasa, es mayor donde la tasa es baja: un 4 % a 90° y un 12 % a 45°.

La misma fórmula dice cuántos ensayos hacen falta para una precisión dada. Para que el error estándar sea un 10 % de la tasa, hacen falta N = 100 / (r · T) ensayos: 5 ensayos de 0.5 s a 40 Hz, pero 40 a 5 Hz. Por eso los flancos y las colas de una curva de sintonía son lo que más cuesta medir, y por eso muchos experimentos reparten los ensayos de forma desigual, con más repeticiones donde la neurona dispara poco. Y como la sección 5 mostró que los flancos son justo donde la neurona discrimina mejor, medirlos bien no es un detalle.

## 12. Ejercicios
1. Calcula a mano r(60). ¿Por qué r(120) da lo mismo?
2. Con T = 2 s, ¿cuánto vale d′ para 70° vs 80°? Predice el resultado antes de calcularlo: ¿cómo crece d′ con T?
3. Si una neurona tiene r = 25 Hz y contamos 0.5 s, ¿cuál es la desviación típica del conteo? ¿Y la del conteo dividido por T, es decir, de la tasa estimada en un ensayo?
4. Calcula la información de Fisher en s = 50° con T = 0.5 s. ¿Discrimina mejor o peor que en 70°?
5. Una segunda neurona es igual a la primera pero prefiere 70°. Sin calcular, ¿qué d′ tendrá para 65° vs 75°? ¿Será mayor o menor que 1.35 para 70° vs 80°?
6. Cambia σ a 10° en el código. ¿Qué pasa con d′ para 70° vs 80° y para 40° vs 50°? Explica el resultado con la pendiente.
7. Con la fracción de Weber de una trigésima parte para los pesos, ¿qué peso se distingue apenas de 600 g? Si cada diferencia apenas perceptible fuera un escalón igual de sensación, como supuso Fechner, ¿cuántos escalones habría entre 100 g y 1,000 g?
8. En una tarea de dos intervalos, ¿qué d′ hace falta para acertar el 90 % de las veces? ¿Cuánto tendría que durar el conteo para que la neurona de esta clase lo alcance con 70° contra 80°?
9. La neurona de la sección 9 tiene una fracción de Weber de 0.53 con I = 10 y T = 0.5 s. ¿Cuánto vale con T = 2 s? ¿Cambia el intervalo de intensidades donde cumple la ley de Weber?
10. ¿Cuántos ensayos de 0.5 s hacen falta para estimar con un error estándar del 10 % la tasa de fondo de esta neurona, 2 Hz? Compáralo con los 5 ensayos que bastan en el pico.

## 13. Respuestas razonadas
1. (60 − 90)² / 800 = 1.125 y exp(−1.125) ≈ 0.325, así que r(60) ≈ 2 + 38 · 0.325 ≈ 14.3 Hz. r(120) es igual porque la campana es simétrica alrededor de 90°: 120 está 30° del otro lado.
2. Las dos medias y la varianza crecen con T, así que la diferencia crece como T y la desviación típica como √T: d′ crece como √T. Con T = 2 s, cuatro veces más tiempo que 0.5 s, d′ se duplica: 2.69.
3. La media es 12.5 espigas y la desviación típica √12.5 ≈ 3.5. Dividida por T: 3.5 / 0.5 ≈ 7.1 Hz. Un solo ensayo da una tasa muy ruidosa: 25 ± 7 Hz.
4. r(50) ≈ 7.14 Hz y r′(50) ≈ 0.514, así que I_F = 0.5 · 0.514² / 7.14 ≈ 0.0185 por grado² y 1/√I_F ≈ 7.3°. Peor que en 70° (6.1°), pero no por mucho: la pendiente es menor, aunque el ruido también.
5. Para 65° vs 75°, d′ = 0: el par está centrado en su pico. Para 70° vs 80°, menor: uno de los dos estímulos está en el pico, donde la pendiente es cero, y el código da d′ ≈ 0.51. La misma pareja de estímulos es fácil para una neurona y difícil para otra.
6. Con σ = 10° la curva es más estrecha y más empinada en sus flancos, pero cae a la tasa de fondo mucho antes. El d′ de 70° vs 80° sube de 1.35 a 3.16, porque ese par cae ahora en el flanco más empinado; el de 40° vs 50° baja de 1.06 a 0.01, porque los dos quedan en la tasa de fondo. Las curvas estrechas discriminan mejor, pero en un rango más pequeño.
7. Sobre 600 g, una trigésima parte son 20 g, así que se distinguen apenas 600 y 620 g. Cada escalón multiplica el peso por 1 + 1/30, y el número de escalones entre 100 y 1,000 g es ln(10) / ln(1 + 1/30) ≈ 2.303 / 0.0328 ≈ 70. Que el número dependa solo del cociente 1,000 / 100 es justamente la ley de Fechner: la sensación crece con el logaritmo del estímulo.
8. Φ(d′ / √2) = 0.9 pide d′ / √2 ≈ 1.28, es decir, d′ ≈ 1.81. Como d′ crece con √T, hace falta T = 0.5 · (1.81 / 1.35)² ≈ 0.90 s: casi el doble de tiempo de conteo para pasar del 83 % al 90 %.
9. La fracción de Weber es proporcional a 1 / √T, así que con un tiempo cuatro veces mayor baja a la mitad, ≈ 0.27. La forma de la curva de la fracción contra la intensidad no cambia, solo baja entera, así que el intervalo donde es casi constante sigue siendo el mismo: más tiempo da más precisión, pero no más rango.
10. N = 100 / (r · T) = 100 / (2 · 0.5) = 100 ensayos, veinte veces más que en el pico. Por eso la tasa de fondo, que parece el dato más sencillo, suele ser de los peor medidos.

## 14. Conexión con la investigación
Las curvas de sintonía son la descripción básica de casi cualquier registro de neuronas sensoriales y motoras. La información de Fisher es la herramienta con la que se estudia cuánta precisión puede tener una población y cómo la reducen las correlaciones de ruido entre neuronas, un tema que retomaremos en la clase 04. También es el punto de partida de la siguiente clase: si cada neurona da una respuesta ruidosa, el estímulo hay que leerlo a partir de muchas a la vez.

La psicofísica de Weber y Fechner y la fisiología de una sola neurona se encontraron de forma definitiva en los años noventa, con experimentos como el de Britten y sus colaboradores en la sección 8, que registran neuronas mientras el animal hace una tarea de discriminación. Hoy esos experimentos se hacen con cientos de neuronas a la vez y con animales que deciden en cada ensayo, y la pregunta ya no es solo si las neuronas son tan sensibles como la conducta, sino cómo se combinan sus señales para producir la decisión, y por qué la combinación no aprovecha toda la información que hay en ellas. Esa pregunta une esta clase con las clases 02 y 04.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Fechner, *Elemente der Psychophysik* (1860), primera parte, en Projekt Gutenberg](https://projekt-gutenberg.org/authors/gustav-theodor-fechner/books/elemente-der-psychophysik-teil-1/chapter/11/) — el capítulo IX, "Das Weber'sche Gesetz", con un índice de todo el libro (alemán).

**Gratuitos**

- [Hubel y Wiesel, *Receptive fields of single neurones in the cat's striate cortex* (1959)](https://pmc.ncbi.nlm.nih.gov/articles/PMC1363130/) — el artículo original (inglés).
- [Neuromatch Academy, curso de neurociencia computacional](https://compneuro.neuromatch.io/) — tutoriales en Python sobre modelos de codificación (inglés).

**Libro comercial opcional**

- [Dayan y Abbott, *Theoretical Neuroscience*](https://mitpressbookstore.mit.edu/book/9780262541855) — el capítulo 1 presenta las curvas de sintonía y el capítulo 3 la discriminación.
