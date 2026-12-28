---
title: "04 · Variabilidad y correlaciones"
layout: default
nav_order: 4
permalink: /codificacion/variabilidad-y-correlaciones/
parent: "02 · Codificación neuronal"
---
# 04 · Variabilidad y correlaciones: el ruido que comparten las neuronas

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 6 y la segunda la lectura y las secciones 8 a 11.

**Requisitos previos:** clases 01 a 03 de este módulo; media, varianza y covarianza.

**Herramientas:** calculadora; Python recomendado.

## Cómo leer esta clase

Las secciones 1 a 5 miden la variabilidad de una neurona con el factor de Fano, la explican con un modelo de ganancia compartida y calculan cuánto limita esa variabilidad compartida a una población. Haz a mano las cuentas de las secciones 3 y 4 antes de correr el código de la sección 6. La sección 7 es una lectura de Galton, de 1907, sobre ochocientas personas que estimaron el peso de un buey: el mismo problema de promediar estimaciones ruidosas, con un resultado que sus propios números permiten examinar. Las secciones 8 a 11 sacan consecuencias: por qué el daño de una correlación depende de cómo se lea la población, por qué medir correlaciones es difícil, cómo las cambia la atención y de dónde vienen. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Medir la variabilidad de una neurona con el factor de Fano y compararla con la de Poisson.
- Explicar de dónde sale una variabilidad mayor que la de Poisson.
- Definir la correlación de ruido entre dos neuronas y calcularla en datos simulados.
- Calcular cuánto ayuda promediar muchas neuronas cuando su ruido es independiente y cuando es compartido.
- Explicar por qué unas correlaciones pequeñas pueden limitar la precisión de una población entera.
- Leer el análisis de Galton de 1907 y estimar con sus números la correlación de los errores de una multitud.
- Explicar por qué la misma correlación de ruido limita mucho a un lector y poco a otro.
- Estimar cuántos ensayos hacen falta para medir una correlación pequeña.
- Describir cómo cambian las correlaciones con la atención y de dónde provienen.

## 1. Intuición: el mismo estímulo, respuestas distintas

Si presentas el mismo estímulo muchas veces, una neurona cortical casi nunca da el mismo número de espigas. Hasta ahora modelamos esa variabilidad con Poisson: cada neurona por su lado, con varianza igual a la media. La clase 02 sacó de ahí una conclusión optimista: con suficientes neuronas, el promedio de la población es tan preciso como se quiera.

Los registros de muchas neuronas a la vez cuentan otra historia. Las neuronas cercanas suben y bajan **juntas** de un ensayo a otro, porque reciben parte de las mismas entradas y porque el estado del cerebro, la atención o el nivel de alerta, cambia de un ensayo a otro. Esta clase mide ese ruido compartido y su costo.

Conviene separar dos tipos de correlación que se confunden con facilidad. La **correlación de señal** mide si dos neuronas tienen preferencias parecidas: si las dos responden más a los mismos estímulos, sus curvas de sintonía están correlacionadas. La **correlación de ruido** mide otra cosa: si, ante un mismo estímulo repetido, las dos se desvían de su media en la misma dirección en los mismos ensayos. Dos neuronas pueden tener curvas de sintonía opuestas y ruido positivamente correlacionado, y viceversa. Esta clase trata sobre todo de la segunda, pero la sección 8 muestra que su efecto depende de la primera.

## 2. El factor de Fano

Para el conteo n de espigas en una ventana, el **factor de Fano** es la varianza entre la media:

$$
F = \frac{\operatorname{Var}(n)}{\operatorname{E}[n]}.
$$

Para Poisson, F = 1. En la corteza, los valores medidos suelen estar entre 1 y 1.5, y bajan cuando aparece un estímulo. Hay dos mecanismos que mueven F en direcciones opuestas:

- El **periodo refractario** obliga a dejar un hueco entre espigas, hace el disparo más regular y baja F por debajo de 1.
- Una **ganancia variable**, una tasa que cambia de un ensayo a otro, suma su propia variabilidad y sube F por encima de 1.

El primer mecanismo se puede cuantificar con lo que vimos en la clase 03 del módulo 01. Para un proceso que dispara con un periodo refractario y luego al azar, el factor de Fano en ventanas largas se acerca al cuadrado del coeficiente de variación de los intervalos. Con el CV de 0.905 que obtuvimos allí, F tiende a 0.82. Las ventanas cortas, del orden del periodo refractario, también bajan F, porque en ellas casi nunca caben dos espigas. El segundo mecanismo, en cambio, crece con la ventana, como explica la sección 9: las fluctuaciones lentas de la ganancia se acumulan en conteos largos.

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

La regla de la varianza total, que da estas fórmulas, dice que la varianza de un conteo es la varianza promedio que hay con la ganancia fija más la varianza que produce el cambio de la ganancia. Con la ganancia fija, el conteo es de Poisson, y su varianza es su media, μg; en promedio, μ. El cambio de la ganancia mueve la media μg, cuya varianza es μ²v. En el código de la sección 6, la ganancia sigue una distribución gamma con media 1 y varianza v, una elección cómoda porque siempre es positiva. El resultado no depende de esa elección, solo de la media y la varianza de g.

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

Una manera de resumir la fórmula es preguntar a cuántas neuronas independientes equivale una población correlacionada. El promedio de N neuronas con correlación ρ tiene la misma varianza que el de N / (1 + (N − 1) · ρ) neuronas independientes. Con ρ = 0.1, cien neuronas equivalen a unas 9.2 independientes, mil a unas 9.9, y ninguna población, por grande que sea, a más de 1 / ρ = 10. Diez es el número efectivo de neuronas de una población infinita con esa correlación. La sección 7 hace la misma cuenta con las tarjetas de Galton.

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

Ehud Zohary, Michael Shadlen y William Newsome llegaron a esta conclusión en 1994 a partir de datos. Registraron pares de neuronas del área MT mientras monos decidían hacia dónde se movía una nube de puntos, y encontraron correlaciones de ruido de alrededor de 0.12 entre neuronas con preferencias parecidas. Con ese valor, calcularon que una población de unas cien neuronas ya rendía casi tanto como una infinita, lo que explicaba por qué el mono no era mucho mejor que sus mejores neuronas individuales, el rompecabezas de la sección 8 de la clase 01. La sección 8 de esta clase muestra que la conclusión depende de cómo se supone que se leen las neuronas.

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

## 7. Lectura: Galton y el peso del buey

**Contexto.** Francis Galton, primo de Charles Darwin, fue explorador, inventor del método para clasificar huellas digitales y uno de los fundadores de la estadística moderna: a él se deben las ideas de regresión y de correlación. A fines de 1906, a los 84 años, visitó una feria de ganado en Plymouth, en el suroeste de Inglaterra, donde los asistentes pagaban seis peniques por apostar el peso de un buey una vez sacrificado y limpio. Galton pidió prestadas las tarjetas y analizó las estimaciones. Publicó el resultado en marzo de 1907 en la revista *Nature*, con el título latino "Vox populi", la voz del pueblo. Es uno de los textos fundadores de lo que hoy se llama "la sabiduría de las multitudes", y un ejemplo perfecto del problema de esta clase: cuánto se gana promediando muchas estimaciones ruidosas.

> En estos días democráticos, cualquier investigación sobre la confiabilidad y las peculiaridades de los juicios populares tiene interés. El material que voy a discutir se refiere a un asunto pequeño, pero muy pertinente.
>
> En la exposición anual de ganado gordo y aves de corral del oeste de Inglaterra, celebrada hace poco en Plymouth, se organizó un concurso de estimación de peso. Se eligió un buey gordo, y los participantes compraban tarjetas selladas y numeradas, a seis peniques cada una, en las que escribían su nombre, su dirección y su estimación de lo que pesaría el buey una vez sacrificado y "preparado". Los que adivinaron mejor recibieron premios. Se emitieron unas 800 tarjetas, que me prestaron amablemente para examinarlas una vez cumplido su propósito inmediato. […] Los participantes incluían carniceros y granjeros, algunos de ellos muy expertos en juzgar el peso del ganado; otros probablemente se guiaron por la información que pudieran recoger y por sus propias fantasías. […]
>
> Después de eliminar trece tarjetas de la colección por defectuosas o ilegibles, quedaron 787 para el análisis. […] Según el principio democrático de "un voto, un valor", la estimación central expresa la "vox populi", pues cualquier otra estimación sería condenada como demasiado baja o demasiado alta por una mayoría de los votantes. Ahora bien, la estimación central es de 1,207 libras, y el peso del buey preparado resultó ser de 1,198 libras; así que la "vox populi" fue en este caso 9 libras, o el 0.8 por ciento del peso total, demasiado alta.
>
> […] Una cuarta parte de ellas se desviaba más de 45 libras por encima de la central (3.7 por ciento), y otra cuarta parte se desviaba más de 29 libras por debajo (2.4 por ciento). […] En otras palabras, el "error probable" de una sola observación puede estimarse en la mitad de 45 más 29, o 37 libras (3.1 por ciento).
>
> […] Este resultado es, creo, más honroso para la confiabilidad de un juicio democrático de lo que podría haberse esperado.
>
> — Francis Galton, "Vox populi", *Nature*, vol. 75, 7 de marzo de 1907, pp. 450–451 (traducción propia desde el inglés)

**Preguntas guía.**

1. Galton usa la estimación central, la mediana, y no el promedio. ¿Por qué le parece la más "democrática"? ¿Qué ventaja tiene frente al promedio si algunas tarjetas son disparatadas?
2. El "error probable" es la distancia que deja la mitad de las estimaciones a cada lado. Para una distribución normal vale 0.6745 desviaciones típicas. ¿Cuál es la desviación típica de una estimación individual?
3. Si los 787 errores fueran independientes, ¿cuánto debería equivocarse típicamente la mediana? Compáralo con las 9 libras que se equivocó.
4. ¿Qué podría hacer que todos los participantes se equivocaran en la misma dirección? Piensa en lo que veían todos a la vez.
5. Galton dice que el participante promedio era tan apto para estimar el peso del buey como el votante promedio para juzgar asuntos políticos. ¿Qué supuesto sobre los errores hace falta para que el promedio de muchos sea mejor que cada uno?

**Comentario.** El resultado de Galton es tan llamativo que se repite en libros de divulgación desde hace un siglo: ochocientas personas, muchas sin experiencia, acertaron entre todas el peso de un buey con un error menor del 1 %. Pero los números del propio Galton permiten una lectura más fina. Con un error probable de 37 libras, cada estimación tenía una desviación típica de unas 55 libras. Si los errores hubieran sido independientes, el promedio de 787 estimaciones tendría un error típico de 55 / √787 ≈ 2 libras, y la mediana, algo menos eficiente, de unas 2.5. La multitud se equivocó en 9, unas tres veces y media más de lo esperado por azar.

Una explicación natural es que los errores no eran independientes. Todos veían el mismo buey, con el mismo pelaje, bajo la misma luz, y probablemente compartían ideas sobre cuánto pesa la carne de un animal así. Con la fórmula de la sección 4, basta una correlación de ρ ≈ (9 / 55)² ≈ 0.027 entre los errores para que el promedio de una multitud infinita se quede, típicamente, a 9 libras del valor real. Una correlación del 3 %, invisible en cualquier par de participantes, fija el límite de toda la multitud. Es exactamente la lección de las secciones 4 y 5, contada con un buey en lugar de neuronas.

La pregunta 5 tiene entonces una respuesta precisa: para que el promedio mejore sin límite, los errores tienen que ser independientes, o al menos no compartir una parte que empuje a todos hacia el mismo lado. Por eso los estudios modernos sobre la sabiduría de las multitudes insisten en la diversidad y en la independencia de las opiniones. Si los participantes hablan entre ellos antes de votar, sus errores se correlacionan y la multitud pierde buena parte de su ventaja. Galton notó también, en el texto completo, que la distribución de las estimaciones no era simétrica, otra señal de que los errores tenían una estructura y no eran puro azar.

## 8. No toda correlación es igual

La sección 5 mostró que una ganancia compartida limita a una población de neuronas iguales. Pero el daño depende de cómo esté organizada la población y de cómo se lea. Imaginemos dos tipos de neuronas con preferencias opuestas: las de tipo a dan 10 espigas ante el estímulo 1 y 12 ante el 2, y las de tipo b, al revés. Con la misma ganancia compartida de antes, v = 0.02, un lector que resta la suma de las de tipo b a la suma de las de tipo a obtiene d′ = 0.85 con una neurona de cada tipo, 2.65 con diez, 7.3 con cien y 12.5 con mil.

Compáralo con el techo de 1.28 de la sección 5. La ganancia sube o baja a todas las neuronas a la vez, y al restar las dos sumas buena parte de esa fluctuación se cancela. No desaparece del todo, porque la ganancia multiplica las tasas y, con ellas, la diferencia entre los dos tipos; por eso hay un techo, cerca de 14, pero diez veces más alto. La misma correlación de ruido limita mucho a un lector y poco a otro. Lo que importa no es cuánto ruido comparten las neuronas, sino si ese ruido se parece a la señal que el lector necesita: en el primer caso, el estímulo y la ganancia mueven la suma en la misma dirección; en el segundo, el estímulo mueve la diferencia y la ganancia casi no la toca.

Esta es la idea que Rubén Moreno-Bote, Jeffrey Beck, Ingmar Kanitscheider, Xaq Pitkow, Peter Latham y Alexandre Pouget formalizaron en 2014. En una población grande, solo un tipo de correlación limita la información: la que produce fluctuaciones con la misma forma que el cambio que produce el estímulo. Todas las demás se pueden cancelar con un decodificador adecuado. Por eso dos estudios pueden medir correlaciones parecidas y llegar a conclusiones opuestas sobre su efecto.

## 9. Medir una correlación es difícil

Las correlaciones de ruido de la corteza son pequeñas, del orden de 0.1, y estimarlas bien exige muchos ensayos. El error típico de una correlación estimada con n ensayos es aproximadamente (1 − ρ²) / √n. Con ρ = 0.17 y 100 ensayos, eso da ±0.10: casi tan grande como la correlación misma. Para bajar el error a 0.03 hacen falta unos mil ensayos, y a 0.01, unos diez mil.

La simulación lo confirma. Si se repite 200 veces un experimento de 100 ensayos con el modelo de ganancia de la sección 3, cuya correlación real es 0.17, la mediana de las estimaciones es 0.16, pero el 5 % más bajo queda por debajo de −0.01 y el 5 % más alto por encima de 0.34. Un solo experimento podría hacer creer que las dos neuronas no están correlacionadas o que lo están el doble de lo que lo están en realidad. Por eso los valores que se reportan son casi siempre promedios sobre muchos pares.

La correlación también depende de la ventana de conteo. Wyeth Bair, Ehud Zohary y William Newsome mostraron en 2001 que, en el área visual MT del mono, las correlaciones medidas en ventanas de unos pocos milisegundos son mucho menores que en ventanas de un segundo. Las fluctuaciones compartidas son lentas, como la ganancia del modelo, y solo se acumulan en ventanas largas. Es otro caso de la lección de Gibbs en la clase 03: la cantidad medida depende de la resolución con que se mide.

## 10. El estado del cerebro cambia las correlaciones

Las correlaciones de ruido no son una constante fija de la corteza. En 2009, dos grupos, el de Marlene Cohen y John Maunsell y el de Jude Mitchell, Kristy Sundberg y John Reynolds, registraron muchas neuronas de la corteza visual de monos mientras prestaban atención a un estímulo o a otro. Encontraron que la atención aumentaba un poco las tasas de disparo, pero sobre todo reducía las correlaciones de ruido entre las neuronas que respondían al estímulo atendido, y que esa reducción explicaba la mayor parte de la mejora en la sensibilidad de la población.

El modelo de esta clase permite estimar el efecto. Con μ = 11 y una ganancia de varianza v = 0.02, la correlación es 0.18 y el techo de d′ para la suma de una población grande es 1.29. Si la atención reduce la varianza de la ganancia a la mitad, v = 0.01, la correlación baja a 0.099 y el techo sube a 1.82. Con v = 0.005, la correlación es 0.052 y el techo, 2.57. Reducir a la mitad una correlación ya pequeña mejora el techo en un 40 %, mucho más que cualquier aumento razonable de las tasas. En una población grande, controlar el ruido compartido es una forma muy eficaz de mejorar la precisión.

El código siguiente, independiente del de la sección 6, reproduce las cuentas de Galton, el lector de diferencias de la sección 8 y la variabilidad de las correlaciones estimadas de la sección 9:

```python
import math
import random

# 1. Galton: del error probable a la desviación típica, y lo que cabría esperar
error_probable = 37.0                    # libras
sigma = error_probable / 0.6745          # para una normal, error probable = 0.6745 sigma
n = 787
print(round(sigma, 1), round(sigma / math.sqrt(n), 2))   # 54.9 1.96
# Una correlación pequeña entre los errores basta para explicar 9 libras de error
print(round((9 / sigma) ** 2, 3))                       # 0.027

# 2. Dos tipos de neuronas con preferencias opuestas y una ganancia común
def var_suma(n, mu, v):
    return n * (mu + mu * mu * v) + n * (n - 1) * mu * mu * v

def d_prima_diferencia(n, v):
    """Lector que resta la suma de las neuronas de tipo b a la de tipo a."""
    varianzas = []
    for mu_a, mu_b in ((10, 12), (12, 10)):          # estímulo 1 y estímulo 2
        cov = n * n * mu_a * mu_b * v                # la ganancia común las correlaciona
        varianzas.append(var_suma(n, mu_a, v) + var_suma(n, mu_b, v) - 2 * cov)
    diferencia = abs(n * (10 - 12) - n * (12 - 10))
    return diferencia / math.sqrt(sum(varianzas) / 2)

for n_neuronas in (1, 10, 100, 1000):
    print(n_neuronas, round(d_prima_diferencia(n_neuronas, 0.02), 2))
# 1 0.85 / 10 2.65 / 100 7.3 / 1000 12.52

# 3. ¿Cuánto varía una correlación estimada con 100 ensayos?
def conteo_poisson(rng, media):
    k, t = 0, rng.expovariate(1.0)
    while t < media:
        k += 1
        t += rng.expovariate(1.0)
    return k

def correlacion_estimada(ensayos, rng, mu=10.0, v=0.02):
    a, b = [], []
    for _ in range(ensayos):
        g = rng.gammavariate(1 / v, v)
        a.append(conteo_poisson(rng, mu * g))
        b.append(conteo_poisson(rng, mu * g))
    ma, mb = sum(a) / ensayos, sum(b) / ensayos
    c = sum((x - ma) * (y - mb) for x, y in zip(a, b))
    va = sum((x - ma) ** 2 for x in a)
    vb = sum((y - mb) ** 2 for y in b)
    return c / math.sqrt(va * vb)

rng = random.Random(8)
estimaciones = sorted(correlacion_estimada(100, rng) for _ in range(200))
print(round(estimaciones[10], 2), round(estimaciones[100], 2), round(estimaciones[189], 2))
# -0.01 0.16 0.34   (percentiles 5, 50 y 95 de 200 experimentos)
```

## 11. De dónde viene el ruido compartido

Si las correlaciones importan tanto, conviene saber de dónde salen. Hay tres fuentes principales, que actúan a escalas de tiempo distintas. La primera son las **entradas comunes**: dos neuronas vecinas reciben sinapsis de muchas neuronas en común, y las fluctuaciones de esas entradas les llegan a las dos. La segunda son las **conexiones recurrentes**, que propagan la actividad de una neurona a sus vecinas y pueden amplificar o reducir las correlaciones según el balance entre excitación e inhibición. Alfonso Renart, Jaime de la Rocha y sus colaboradores mostraron en 2010 que una red balanceada puede cancelar casi por completo las correlaciones que producirían las entradas comunes, y que en la corteza de la rata anestesiada las correlaciones eran a veces casi nulas.

La tercera fuente son las **fluctuaciones del estado**: el nivel de alerta, la atención, el movimiento del animal o el ciclo de la respiración modulan a muchas neuronas a la vez. Carsen Stringer, Marius Pachitariu y sus colaboradores mostraron en 2019, con registros de más de diez mil neuronas en la corteza visual del ratón, que una parte grande de la variabilidad compartida se explica por los movimientos espontáneos del animal, visibles en una cámara que filmaba su cara. Lo que parecía ruido era, en parte, información sobre el propio cuerpo. Esta observación cambia la pregunta de la clase: la "variabilidad" de una neurona es variabilidad respecto de lo que el experimentador controla, y puede llevar información sobre cosas que el experimentador no midió.

## 12. Ejercicios
1. Una neurona da en diez ensayos los conteos 4, 6, 5, 7, 3, 5, 6, 4, 5 y 5. Calcula su factor de Fano. ¿Es más regular o más irregular que Poisson?
2. Con el modelo de ganancia, μ = 20 y v = 0.05, calcula F y ρ.
3. Con σ² = 4 y ρ = 0.05, ¿cuál es la varianza del promedio de 1, 20 y muchísimas neuronas?
4. ¿Cuántas neuronas independientes harían falta para igualar la varianza del promedio de infinitas neuronas con ρ = 0.05 del ejercicio anterior?
5. En el código, cambia v a 0.005. ¿Dónde se estanca ahora d′ para N grande? Compara con la fórmula límite Δμ/(μ√v), usando μ = 11.
6. Explica con tus palabras por qué una ganancia compartida perjudica la discriminación, y da un ejemplo de ruido compartido que no perjudicaría.
7. Con los números de Galton, una desviación típica de 55 libras por estimación y una correlación de 0.027 entre los errores, calcula el error típico del promedio de 100 participantes y el de 787. ¿Cuánto ganó Galton con tener casi ocho veces más tarjetas?
8. En la población de dos tipos de la sección 8, ¿qué d′ obtiene un lector que suma todas las neuronas, sin distinguir tipos? Explica el resultado.
9. ¿Cuántos ensayos hacen falta, aproximadamente, para que el error típico de una correlación cercana a 0.075 sea de 0.025, lo bastante pequeño para distinguir una correlación de 0.1 de una de 0.05?
10. Con el modelo de ganancia, una neurona tiene μ = 20 y v = 0.02. ¿Cuál es su correlación de ruido con una vecina igual? ¿Y si la atención reduce v a la mitad?

## 13. Respuestas razonadas
1. La media es 5 y la varianza, con n − 1 en el denominador, es 12/9 ≈ 1.33. F ≈ 0.27: mucho más regular que Poisson, como una neurona con un periodo refractario largo o un disparo muy marcado por el reloj del estímulo.
2. μv = 1, así que F = 2 y ρ = 1/2.
3. Con 1 neurona, 4. Con 20, (4/20)(1 + 19 · 0.05) = 0.2 · 1.95 = 0.39. Con muchísimas, ρσ² = 0.2.
4. Con neuronas independientes la varianza es 4/N, que vale 0.2 con N = 20. Un número infinito de neuronas correlacionadas rinde lo mismo que 20 independientes.
5. Se estanca cerca de 2/(11 · √0.005) ≈ 2.57: menos ruido compartido sube el techo, pero sigue habiendo techo.
6. La ganancia sube o baja todos los conteos a la vez, que es justo lo que hace un estímulo más fuerte o más débil. El decodificador no tiene forma de saber si la población respondió más por el estímulo o por la ganancia. Un ruido que sube unas neuronas y baja otras, en una dirección que el estímulo nunca produce, se podría identificar y restar, así que no limitaría la información.
7. Con 100 participantes, la varianza del promedio es 55² / 100 · (1 + 99 · 0.027) ≈ 30.25 · 3.67 ≈ 111, un error típico de unas 10.5 libras. Con 787, es 55² / 787 · (1 + 786 · 0.027) ≈ 3.84 · 22.2 ≈ 85.4, unas 9.2 libras. Casi ocho veces más tarjetas mejoraron el error en poco más de una libra, porque ya con 100 se estaba cerca del límite de √(0.027) · 55 ≈ 9 libras.
8. Cero. Ante el estímulo 1 la suma de las neuronas de tipo a y b tiene media 10 + 12 = 22 por par, y ante el estímulo 2 tiene media 12 + 10 = 22 también. La suma no cambia con el estímulo, así que no lleva ninguna información, con ruido compartido o sin él. El mismo conjunto de neuronas puede ser muy informativo o completamente inútil según cómo se lea.
9. El error típico es (1 − ρ²) / √n, y con ρ ≈ 0.075 el numerador es casi 1. Para que valga 0.025 hace falta √n ≈ 40, es decir, unos 1,600 ensayos. Con 100 ensayos, como en la sección 9, no se pueden distinguir correlaciones de 0.05 y 0.1.
10. μv = 0.4, así que ρ = 0.4 / 1.4 ≈ 0.29. Con v = 0.01, μv = 0.2 y ρ = 0.2 / 1.2 ≈ 0.17. Las neuronas con tasas altas están más correlacionadas con la misma ganancia, porque la parte compartida de su varianza, μ²v, crece más rápido con μ que la parte de Poisson, μ.

## 14. Conexión con la investigación
El factor de Fano bajando con el inicio del estímulo es uno de los hallazgos más generales de la corteza: Churchland y colaboradores lo mostraron en 2010 en muchas áreas y especies. Las correlaciones de ruido se estudian desde los trabajos de Zohary, Shadlen y Newsome en 1994, que ya notaron que limitan el beneficio de promediar. Moreno-Bote y colaboradores mostraron en 2014 que solo las correlaciones que imitan al estímulo limitan la información en poblaciones grandes. Los modelos de ganancia compartida, como el de Goris, Movshon y Simoncelli de 2014, explican buena parte de la variabilidad cortical con una sola señal que fluctúa de un ensayo a otro, como el modelo de esta clase.

Con los registros de miles de neuronas a la vez, el estudio de las correlaciones ha pasado de los pares a la geometría de la población. En lugar de medir una correlación entre cada par, se describe la actividad conjunta con unas pocas dimensiones que concentran casi toda la variabilidad compartida, y se pregunta si esas dimensiones se alinean con las que usa el estímulo. Varios trabajos recientes encuentran que la variabilidad compartida de la corteza ocupa pocas dimensiones y que, en parte, es ortogonal a la señal, de modo que limita menos de lo que sugerían los primeros cálculos. Es una versión moderna de la pregunta que Galton se hizo con su buey: cuánto se gana al escuchar a muchos, y qué hace falta para que sus errores no se sumen.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Galton, "Vox populi", *Nature*, 1907, en facsímil](https://gwern.net/doc/statistics/prediction/1907-galton.pdf) — las dos páginas originales, con la tabla de las 787 estimaciones (inglés).

**Gratuitos**

- [Gerstner, Kistler, Naud y Paninski, *Neuronal Dynamics*, en línea](https://neuronaldynamics.epfl.ch/online/index.html) — el capítulo 7 trata la variabilidad de los trenes de espigas y el factor de Fano (inglés).

**Libro comercial opcional**

- Dayan y Abbott, *Theoretical Neuroscience* — el capítulo 1 define el factor de Fano y el capítulo 3 trata la información de Fisher en poblaciones (inglés).
