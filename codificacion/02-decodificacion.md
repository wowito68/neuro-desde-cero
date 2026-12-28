---
title: "02 · Decodificación de poblaciones"
layout: default
nav_order: 2
permalink: /codificacion/decodificacion/
parent: "02 · Codificación neuronal"
---
# 02 · Decodificación de poblaciones

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 6 y la segunda la lectura y las secciones 8 a 11.

**Requisitos previos:** clase 01 de este módulo; senos, cosenos y logaritmos.

**Herramientas:** papel y calculadora; Python recomendado.

## Cómo leer esta clase

Las secciones 1 a 5 plantean el problema de leer un estímulo a partir de las espigas de una población y lo resuelven de dos maneras: con el vector poblacional y con máxima verosimilitud. Haz a mano el cálculo del vector poblacional de la sección 3 antes de correr el código de la sección 6. La sección 7 es una lectura de Laplace, de 1814, con el principio que permite "remontarse de los sucesos a las causas", la base de toda decodificación probabilística. Las secciones 8 a 11 sacan consecuencias: la distribución posterior, el papel de lo que se sabe de antemano, el límite que ningún decodificador puede superar y las interfaces que hoy permiten mover un brazo robótico con la actividad de la corteza. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Modelar una población de neuronas con curvas de sintonía coseno.
- Leer el estímulo de un solo ensayo con el vector poblacional.
- Plantear la decodificación por máxima verosimilitud para conteos de Poisson.
- Comparar los dos métodos y explicar por qué el error baja con más tiempo y más neuronas.
- Leer el sexto principio de Laplace y escribirlo como el teorema de Bayes.
- Calcular la distribución posterior de un ensayo y un intervalo que contenga la dirección con probabilidad dada.
- Explicar cuándo una previa cambia la estimación y cuándo no.
- Usar la cota de Cramér–Rao para saber cuánto puede mejorar un decodificador.

## 1. El problema inverso

La clase anterior iba del estímulo a la respuesta: dada una orientación, ¿cuántas espigas esperamos? El cerebro tiene el problema contrario. Una neurona de la corteza motora o de un área visual superior solo ve las espigas de otras neuronas y tiene que actuar como si supiera el estímulo. A eso se le llama **decodificar**.

Con una sola neurona ruidosa es imposible: un conteo de 10 espigas puede venir de dos orientaciones distintas, una a cada lado del pico, y de muchas otras por puro ruido. Con una **población** de neuronas que prefieren estímulos distintos, la ambigüedad desaparece.

Conviene distinguir dos preguntas que suelen mezclarse. Una es qué información hay en las espigas, que es una propiedad de la población y del ruido, y que la clase 01 midió con la información de Fisher. La otra es cómo la lee un decodificador concreto, que puede aprovecharla toda o solo una parte. Un decodificador malo puede hacer creer que una población lleva poca información, y uno muy elaborado puede encontrar información que el cerebro no usa. Esta clase compara dos decodificadores con el límite de lo posible, y la sección 10 mide qué tan cerca llegan.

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

La sintonía coseno tiene una propiedad que la hace especialmente cómoda: la tasa de cada neurona es, salvo el recorte, una función lineal de las dos componentes del movimiento, cos s y sin s. Georgopoulos la interpretó así: cada neurona mide la proyección del movimiento sobre su propia dirección preferida, como una brújula que solo sabe decir "cuánto hacia mi lado". Medidas posteriores mostraron que muchas neuronas motoras responden también a la velocidad, a la fuerza y a la posición del brazo, y que la "dirección preferida" cambia según la postura, así que el coseno es una primera aproximación útil y no una ley.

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

Que dé exactamente 60° no es casualidad, sino una consecuencia de que las direcciones preferidas estén repartidas de manera uniforme alrededor del círculo y de que las curvas tengan todas la misma forma. Si las direcciones preferidas se amontonaran en un lado, el vector poblacional se inclinaría hacia ese lado aunque no hubiera ruido, y habría que corregirlo. Emilio Salinas y Larry Abbott mostraron en 1994 cómo hacerlo con el **estimador lineal óptimo**, que en lugar de usar las direcciones preferidas como pesos elige los pesos que minimizan el error a partir de los datos. En la práctica, los decodificadores lineales de las interfaces cerebro–computadora de la sección 11 se parecen más a ese estimador que al voto original de Georgopoulos.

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

La fórmula de log L tiene una lectura intuitiva. El primer término, nᵢ · log(rᵢ T), premia a las direcciones en las que las neuronas que dispararon mucho tenían una tasa alta. El segundo, −rᵢ T sumado sobre las neuronas, castiga a las direcciones que predicen muchas espigas en total. Para curvas que cubren el círculo de manera uniforme, ese segundo término casi no depende de s, y lo que queda es una suma de los conteos pesados por el logaritmo de la tasa: un vector poblacional con pesos más inteligentes. La sección 7 muestra que este decodificador es un caso particular de una idea más general.

## 5. Comparación sobre muchos ensayos

Un ensayo puede ser suerte. Repetimos con 500 direcciones al azar y medimos el error angular medio:

| Ventana T | Vector poblacional | Máxima verosimilitud |
|---|---|---|
| 0.2 s | 11.4° | 11.3° |
| 1.0 s | 5.1° | 4.1° |

Dos lecciones. La primera: más tiempo significa más espigas y menos error relativo; con cinco veces más tiempo el error baja a menos de la mitad, cerca de √5 ≈ 2.2 veces. La segunda: con pocas espigas los dos métodos casi empatan, pero cuando hay suficiente información, máxima verosimilitud la aprovecha mejor. Se puede demostrar que, con muchos datos, ningún decodificador sin sesgo puede ser más preciso que lo que permite la información de Fisher de la población, y máxima verosimilitud se acerca a ese límite.

Medir el error angular medio sobre 500 direcciones al azar es una elección razonable, pero no la única. Un decodificador puede tener un error medio pequeño y unos pocos errores enormes, por ejemplo cuando confunde una dirección con la opuesta, y para mover un brazo esos errores grandes son los peligrosos. Por eso se suelen reportar también la mediana y la fracción de ensayos con errores mayores que un umbral. Con distribuciones de error que se parecen a una campana, como las de esta clase, el error medio absoluto es unas 0.8 veces la desviación típica, una relación que la sección 10 usa para comparar con la cota teórica.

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

## 7. Lectura: Laplace y la probabilidad de las causas

**Contexto.** Pierre-Simon Laplace fue uno de los matemáticos más influyentes de su tiempo, conocido sobre todo por su mecánica celeste. Desde 1774 trabajó también en lo que llamó la "probabilidad de las causas por los sucesos": dado lo que se observó, ¿qué tan probable es cada una de las causas que pudieron producirlo? Es exactamente el problema inverso de la sección 1. El reverendo Thomas Bayes había llegado a una idea parecida, publicada después de su muerte en 1763, pero fue Laplace quien la enunció en general y la usó en problemas reales, desde la proporción de nacimientos de niños y niñas hasta las órbitas de los cometas. En 1814 publicó un *Ensayo filosófico sobre las probabilidades*, escrito sin fórmulas para un público amplio, que empieza con diez principios generales. Los que siguen son el tercero, el sexto y el séptimo, con dos de sus ejemplos.

> Tercer principio. […] Si los sucesos son independientes unos de otros, la probabilidad de que existan todos juntos es el producto de sus probabilidades particulares.
>
> […]
>
> Sexto principio. Cada una de las causas a las que puede atribuirse un suceso observado está indicada con tanta más verosimilitud cuanto más probable es que, supuesta la existencia de esa causa, el suceso tenga lugar; la probabilidad de la existencia de una cualquiera de esas causas es, pues, una fracción cuyo numerador es la probabilidad del suceso resultante de esa causa, y cuyo denominador es la suma de las probabilidades semejantes relativas a todas las causas. Si esas diversas causas, consideradas a priori, son desigualmente probables, hay que emplear, en lugar de la probabilidad del suceso resultante de cada causa, el producto de esa probabilidad por la posibilidad de la causa misma. Es el principio fundamental de esta rama del análisis de los azares que consiste en remontarse de los sucesos a las causas.
>
> […] Vemos sobre una mesa unos caracteres de imprenta dispuestos en este orden: Constantinopla; y juzgamos que esta disposición no es efecto del azar, no porque sea menos posible que las otras, ya que si esa palabra no se usara en ninguna lengua no le sospecharíamos ninguna causa particular, sino porque, siendo esa palabra de uso entre nosotros, es incomparablemente más probable que una persona haya dispuesto así los caracteres que el que esa disposición se deba al azar.
>
> […] De lo anterior debemos concluir en general que cuanto más extraordinario es un hecho, más necesita estar apoyado por pruebas fuertes.
>
> Séptimo principio. La probabilidad de un suceso futuro es la suma de los productos de la probabilidad de cada causa, deducida del suceso observado, por la probabilidad de que, existiendo esa causa, el suceso futuro tenga lugar.
>
> — Pierre-Simon Laplace, *Essai philosophique sur les probabilités*, 1814, "Principios generales del cálculo de probabilidades", pp. 12–24 de la edición de 1840 (traducción propia desde el francés)

**Preguntas guía.**

1. Escribe el sexto principio como una fórmula, con P(n ∣ s) para la probabilidad del suceso observado n bajo la causa s y P(s) para la "posibilidad de la causa misma".
2. ¿Qué principio de Laplace usamos en la sección 4 al escribir la probabilidad de los conteos de ocho neuronas como un producto? ¿Bajo qué condición vale?
3. En el decodificador de máxima verosimilitud, ¿qué hicimos con la "posibilidad de la causa misma"? ¿Cuándo es eso razonable?
4. Explica el ejemplo de "Constantinopla" con el sexto principio. ¿Qué papel juega que la palabra exista en nuestra lengua?
5. El séptimo principio permite predecir. Si un decodificador conoce la probabilidad de cada dirección, ¿cómo predeciría el conteo de una neurona que no usó para decodificar?

**Comentario.** El sexto principio es, en palabras, el teorema que hoy lleva el nombre de Bayes:

$$
P(s \mid \mathbf{n}) = \frac{P(\mathbf{n} \mid s)\,P(s)}{\sum_{s'} P(\mathbf{n} \mid s')\,P(s')}
$$

La probabilidad de cada causa s después de observar los conteos n es proporcional a dos cosas: qué tan bien explica esa causa lo observado, la verosimilitud de la sección 4, y qué tan probable era antes de observar nada, la **previa**. El denominador solo normaliza, para que las probabilidades sumen uno. Laplace lo dice con una precisión notable: cuando las causas son igual de probables a priori, basta comparar verosimilitudes; cuando no lo son, hay que multiplicar por la posibilidad de cada causa.

El decodificador de máxima verosimilitud de la sección 4 es entonces un caso particular: el de una previa plana, en la que todas las direcciones son igual de probables. Es razonable cuando el experimentador elige las direcciones al azar, como en la sección 5, pero no siempre lo es en la vida real, donde algunos estímulos son mucho más comunes que otros. El ejemplo de "Constantinopla" muestra el papel de la previa mejor que cualquier fórmula. Cualquier secuencia de letras es igual de improbable si se tiran al azar, así que la verosimilitud del azar es la misma para "Constantinopla" que para "nlpacsotntoina". Lo que cambia es la otra hipótesis: que alguien escribió la palabra. Esa hipótesis explica la primera secuencia y no la segunda, y por eso concluimos que hubo una causa.

El tercer principio, el de la independencia, es el que nos permitió escribir la verosimilitud como un producto. Es una suposición, no un hecho, y la clase 04 muestra qué pasa cuando las neuronas comparten ruido. Y la frase sobre los hechos extraordinarios, que Carl Sagan haría famosa dos siglos después, es una consecuencia directa del principio: si la previa de una causa es muy pequeña, hace falta una verosimilitud enorme para que la posterior sea grande.

## 8. Del estimador a la distribución posterior

El decodificador de máxima verosimilitud da un solo número. Con el sexto principio de Laplace obtenemos algo más rico: la probabilidad de cada dirección después de ver los conteos. Para el ensayo de la sección 2, con una previa plana, la **distribución posterior** tiene su máximo en 70°, igual que la máxima verosimilitud, pero dice además cuánto debemos confiar en ese valor. La probabilidad de que la dirección esté entre 45° y 75° es de 0.495, apenas la mitad. Las direcciones más probables que juntas acumulan el 90 % de la probabilidad se reparten entre 52° y 109°: con solo 0.2 s de espigas, la población deja una incertidumbre de más de medio cuadrante.

La dirección real, 60°, cae dentro de ese intervalo, como debe pasar nueve de cada diez veces si el modelo es correcto. Esta es la ventaja práctica de la posterior: un decodificador que reporta su incertidumbre permite decidir cuándo actuar y cuándo esperar más espigas. Una interfaz cerebro–computadora, por ejemplo, puede mover el cursor solo cuando la posterior está bastante concentrada.

## 9. Cuándo importa la previa

Supongamos ahora que el mono, en este experimento, se mueve hacia la derecha mucho más a menudo que hacia la izquierda. Una previa que lo refleje puede ser proporcional a e elevado a 2 · cos(s), con su máximo en 0°. Con los mismos conteos, el máximo de la posterior se desplaza de 70° a 65°, más cerca de la dirección favorecida por la previa. En este ensayo el cambio ayuda, porque la dirección real era 60°, pero en un ensayo hacia la izquierda la misma previa empujaría la estimación en la dirección equivocada. La previa reduce el error promedio a cambio de introducir un sesgo hacia lo frecuente.

El peso de la previa depende de cuánta información traen los datos. Con 0.2 s de espigas la verosimilitud es ancha y la previa la mueve; con 1 s, la verosimilitud es mucho más estrecha y la misma previa casi no cambia nada. Konrad Körding y Daniel Wolpert mostraron en 2004 que las personas combinan así la información: en una tarea de alcanzar un objetivo con retroalimentación visual ruidosa, sus respuestas se inclinaban hacia la posición más frecuente en proporción a lo ruidosa que fuera la señal, como predice el teorema de Bayes. Estos experimentos alimentan la hipótesis del **cerebro bayesiano**, según la cual muchas percepciones son estimaciones posteriores que combinan lo que llega de los sentidos con lo que el cerebro ha aprendido del mundo.

## 10. El límite de Cramér–Rao

La clase 01 presentó la información de Fisher y su significado: ningún decodificador sin sesgo puede tener una varianza menor que 1 / I_F. Para la población de esta clase, la información de Fisher se suma sobre las neuronas, con la pendiente de cada curva coseno. Promediando sobre las direcciones, la cota da una desviación típica mínima de 10.8° con T = 0.2 s, que corresponde a un error medio mínimo de unos 8.6°. Con T = 1 s, el mínimo baja a 3.8°.

Compáralo con la tabla de la sección 5. Con 1 s, la máxima verosimilitud tiene un error medio de 4.1°, muy cerca del límite: aprovecha casi toda la información. Con 0.2 s tiene 11.3°, bastante por encima del 8.6° teórico. No es un defecto del método. La cota de Cramér–Rao es exacta solo cuando hay muchos datos, y con un puñado de espigas ningún decodificador la alcanza. Con 0.2 s, la población entera produce en promedio unas 23 espigas.

La cota también dice cómo crece la precisión con el tamaño de la población. Con T = 0.2 s, el error medio mínimo es de 8.6° con 8 neuronas, 6.2° con 16, 4.4° con 32 y 3.2° con 64. Cada vez que la población se duplica, el error baja en un factor cercano a √2, porque la información de Fisher crece en proporción al número de neuronas independientes. La clase 04 muestra por qué esa suma deja de crecer cuando las neuronas comparten ruido, y por qué eso importa para entender un cerebro con millones de neuronas.

El código siguiente, independiente del de la sección 6, calcula la posterior, el efecto de la previa y la cota:

```python
import math

N, r_0, r_max = 8, 5.0, 35.0
preferidas = [k * 360 / N for k in range(N)]

def tasa(s, pref):
    return r_0 + (r_max - r_0) * max(0.0, math.cos(math.radians(s - pref)))

def log_verosimilitud(s, conteos, T):
    return sum(n * math.log(tasa(s, p) * T) - tasa(s, p) * T
               for n, p in zip(conteos, preferidas))

def posterior(conteos, T, log_previa=lambda s: 0.0):
    """Sexto principio de Laplace, grado por grado."""
    lp = [log_verosimilitud(s, conteos, T) + log_previa(s) for s in range(360)]
    m = max(lp)
    pesos = [math.exp(x - m) for x in lp]
    total = sum(pesos)
    return [p / total for p in pesos]

conteos, T = [2, 10, 3, 4, 4, 1, 1, 1], 0.2
post = posterior(conteos, T)
print(max(range(360), key=lambda s: post[s]))                  # 70
print(round(sum(post[s] for s in range(45, 76)), 3))           # 0.495

# Con una previa que favorece los movimientos hacia la derecha (0 grados)
post2 = posterior(conteos, T, lambda s: 2 * math.cos(math.radians(s)))
print(max(range(360), key=lambda s: post2[s]))                 # 65

# Cota de Cramér-Rao: información de Fisher de la población, en radianes
def fisher(s, T, n_neuronas):
    prefs = [k * 360 / n_neuronas for k in range(n_neuronas)]
    total = 0.0
    for p in prefs:
        if math.cos(math.radians(s - p)) > 0:
            pendiente = -(r_max - r_0) * math.sin(math.radians(s - p))
            total += T * pendiente ** 2 / tasa(s, p)
    return total

for T, n_neuronas in ((0.2, 8), (1.0, 8), (0.2, 16), (0.2, 32), (0.2, 64)):
    media = sum(fisher(s, T, n_neuronas) for s in range(0, 360, 5)) / 72
    desv = math.degrees(1 / math.sqrt(media))
    print(T, n_neuronas, round(desv * math.sqrt(2 / math.pi), 2))  # error medio mínimo
# 0.2 8 8.58 / 1.0 8 3.84 / 0.2 16 6.21 / 0.2 32 4.43 / 0.2 64 3.15
```

## 11. Decodificar para mover

La decodificación de poblaciones dejó de ser solo una herramienta de análisis cuando se pudo hacer en tiempo real. En 2006, Leigh Hochberg, John Donoghue y sus colaboradores, del proyecto BrainGate, implantaron una matriz de cien electrodos en la corteza motora de un hombre con tetraplejia y le permitieron mover un cursor en una pantalla con la actividad de sus neuronas. El decodificador era lineal, pariente cercano del vector poblacional de la sección 3. En los años siguientes, otros grupos lograron que personas con parálisis controlaran brazos robóticos con varios grados de libertad, y en 2021 Francis Willett, Jaimie Henderson y Krishna Shenoy decodificaron la escritura imaginada, letra por letra, a unas 90 letras por minuto.

Los decodificadores que funcionan en la práctica añaden dos ingredientes a los de esta clase. El primero es la dinámica: el brazo no salta de una dirección a otra, así que la estimación de cada instante debe parecerse a la anterior. El **filtro de Kalman**, que Wei Wu, Michael Black y sus colaboradores aplicaron a la corteza motora en 2003, hace exactamente eso: combina, en cada paso, una predicción a partir del estado anterior con la evidencia nueva de las espigas, como el séptimo principio de Laplace aplicado una y otra vez. El segundo es el aprendizaje: las curvas de sintonía no se conocen de antemano, sino que se estiman de los datos de una sesión de calibración, y cambian de un día para otro. Los mejores sistemas actuales usan redes neuronales recurrentes que aprenden toda la cadena, de las espigas al movimiento.

## 12. Ejercicios
1. Calcula a mano los conteos esperados de las neuronas que prefieren 45° y 90° cuando s = 60° y T = 0.2 s.
2. Repite el cálculo del vector poblacional con los conteos esperados (4.0, 6.8, 6.2, 2.55, 1, 1, 1, 1). Comprueba que da 60°.
3. ¿Por qué las cuatro neuronas que prefieren 180°, 225°, 270° y 315° tienen el mismo conteo esperado? ¿Qué pasaría con el vector poblacional si su tasa de fondo fuera muy alta?
4. Cambia N a 16 neuronas en el código y repite la comparación con T = 0.2 s. Predice primero si el error bajará.
5. Escribe log L(s) para una sola neurona con conteo n. ¿En qué valor de la tasa esperada r·T es máxima? Interpreta el resultado.
6. ¿Qué supuesto del decodificador de máxima verosimilitud dejaría de cumplirse si las neuronas compartieran ruido, es decir, si todas tendieran a disparar más a la vez en algunos ensayos?
7. Repite el ejemplo de la urna de Laplace: una urna con dos bolas, cada una blanca o negra, de la que se sacaron con reemplazo tres bolas blancas seguidas. ¿Qué probabilidad tiene cada hipótesis? ¿Cuál es la probabilidad de que la cuarta sea blanca?
8. Una neurona que prefiere 0° cuenta durante 0.2 s. Solo hay dos direcciones posibles, 0° y 180°, con conteos esperados de 7 y 1 espigas. Si la neurona da 3 espigas y las dos direcciones son igual de probables, ¿cuál es la probabilidad posterior de 180°? ¿Y si 0° fuera cuatro veces más frecuente que 180°?
9. Con la cota de la sección 10, ¿qué error medio mínimo esperarías con 128 neuronas y T = 0.2 s? Compruébalo con el bloque de la sección 10.
10. Un filtro de Kalman usa la estimación del instante anterior como previa del siguiente. Explica con el sexto y el séptimo principio de Laplace por qué eso reduce el error cuando la dirección cambia despacio, y por qué lo aumenta justo después de un cambio brusco.

## 13. Respuestas razonadas
1. Para 45°: cos(15°) ≈ 0.966, r = 5 + 30 · 0.966 ≈ 34.0 Hz, y 34.0 · 0.2 ≈ 6.8 espigas. Para 90°: cos(−30°) ≈ 0.866, r ≈ 31.0 Hz, 6.2 espigas.
2. x ≈ 4.0 + 6.8·0.707 + 0 − 2.55·0.707 − 1 − 0.707 + 0 + 0.707 ≈ 6.0; y ≈ 6.8·0.707 + 6.2 + 2.55·0.707 − 0.707 − 1 − 0.707 ≈ 10.4. atan2(10.4, 6.0) ≈ 60.0°.
3. Están a 90° o más de 60°, así que el coseno es cero o negativo y el recorte las deja en la tasa de fondo. Sus votos apuntan en direcciones repartidas y en promedio se anulan con los de las otras neuronas en reposo, pero en cada ensayo añaden ruido. Con una tasa de fondo muy alta, ese ruido crecería y el vector poblacional empeoraría; máxima verosimilitud lo resiste mejor porque sabe cuánto debe disparar cada neurona.
4. Baja: con 16 neuronas hay el doble de espigas y cada dirección queda cubierta por más curvas. El código da 8.4° para el vector poblacional y 7.3° para máxima verosimilitud, frente a 11.4° y 11.3°.
5. log L = n · log(μ) − μ, con μ = r · T. Su derivada es n/μ − 1, que se anula en μ = n. La mejor explicación de un conteo, para una sola neurona, es la tasa que lo habría producido en promedio.
6. La independencia: la probabilidad conjunta se escribió como un producto de Poisson independientes. Con ruido compartido, el producto sobrevalora la evidencia, porque cuenta varias veces la misma fluctuación. Es uno de los temas de la clase 04.
7. Con una bola blanca y una negra, la probabilidad de tres blancas seguidas es (1/2)³ = 1/8; con dos blancas, es 1. Con las dos hipótesis igual de probables a priori, sus probabilidades son (1/8) / (1/8 + 1) = 1/9 y 8/9. Por el séptimo principio, la cuarta es blanca con probabilidad 1/9 · 1/2 + 8/9 · 1 = 17/18 ≈ 0.944, más que los 9/10 de Laplace con dos blancas: cada blanca nueva refuerza la segunda hipótesis.
8. La razón de verosimilitudes de 0° contra 180° es e^(−7) · 7³ / (e^(−1) · 1³) = 343 · e^(−6) ≈ 0.85: tres espigas son un poco más probables con media 1 que con media 7. Con previas iguales, P(180° ∣ 3) = 1 / (1 + 0.85) ≈ 0.54. Si 0° es cuatro veces más frecuente, las posibilidades a favor de 0° son 0.85 · 4 = 3.4, y P(180° ∣ 3) ≈ 1 / 4.4 ≈ 0.23. El mismo conteo lleva a conclusiones opuestas según lo que se sabía antes.
9. Con 64 neuronas el mínimo era 3.15°; duplicar la población lo divide entre √2, así que con 128 debería ser unos 2.23°. El bloque, con `(0.2, 128)` añadido a la lista, da 2.23°.
10. Si la dirección cambia despacio, la dirección del instante anterior es una buena previa: concentra la probabilidad cerca de la verdad, y el sexto principio combina esa previa con la evidencia nueva, de modo que pocas espigas bastan para afinar la estimación. Justo después de un cambio brusco, en cambio, la previa apunta a la dirección vieja, que ahora tiene poca verosimilitud, y la posterior queda atrapada entre las dos hasta que se acumulan espigas suficientes para vencer a la previa. Es el mismo compromiso entre sesgo y ruido de la sección 9.

## 14. Conexión con la investigación
La decodificación de poblaciones es la base de las interfaces cerebro–computadora: los sistemas que permiten a personas con parálisis mover un cursor o un brazo robótico leen decenas o cientos de neuronas motoras con decodificadores que empezaron siendo vectores poblacionales y hoy son filtros de Kalman y redes neuronales. También es una pregunta teórica abierta: si el cerebro se comporta como un decodificador de máxima verosimilitud o bayesiano, y cómo lo implementarían redes de neuronas, es un tema central del módulo 05.

Una línea de trabajo reciente pregunta si las poblaciones de neuronas representan no solo una estimación, sino toda la distribución posterior. Wei Ji Ma, Jeffrey Beck, Peter Latham y Alexandre Pouget propusieron en 2006 que, con ruido de tipo Poisson, la actividad de una población codifica automáticamente la posterior: la forma de la distribución de Laplace queda escrita en los conteos, y sumar la actividad de dos poblaciones equivale a combinar dos fuentes de evidencia según el teorema de Bayes. Otras propuestas suponen que la variabilidad de las neuronas es en sí misma un muestreo de la posterior. Distinguir entre estas ideas con datos es uno de los problemas abiertos de la neurociencia teórica.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Laplace, *Essai philosophique sur les probabilités*, "Principes généraux du Calcul des Probabilités", en Wikisource](https://fr.wikisource.org/wiki/Essai_philosophique_sur_les_probabilit%C3%A9s/1b) — los diez principios, con los ejemplos de la lectura (francés).

**Gratuitos**

- [Neuromatch Academy, curso de neurociencia computacional](https://compneuro.neuromatch.io/) — los tutoriales de decodificación y de inferencia bayesiana (inglés).
- [Gerstner et al., *Neuronal Dynamics*, capítulo 7](https://neuronaldynamics.epfl.ch/online/Ch7.html) — trata la variabilidad de las espigas y los códigos de población (inglés).

**Libro comercial opcional**

- [Dayan y Abbott, *Theoretical Neuroscience*](https://mitpressbookstore.mit.edu/book/9780262541855) — el capítulo 3 desarrolla el vector poblacional, la máxima verosimilitud y la información de Fisher.
