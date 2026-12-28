---
title: "05 · Planos de fase"
layout: default
nav_order: 5
permalink: /neurona/planos-de-fase/
parent: "01 · La neurona como sistema dinámico"
---
# 05 · Planos de fase: FitzHugh–Nagumo, puntos fijos y bifurcaciones

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 6 y la segunda la lectura y las secciones 8 a 11.

**Requisitos previos:** clase 04; derivadas parciales; matrices 2 × 2 (determinante).

**Herramientas:** papel, lápiz para dibujar y calculadora; Python recomendado.

## Cómo leer esta clase

Las secciones 1 a 5 presentan el plano de fase con el modelo de FitzHugh–Nagumo: nulclinas, punto fijo, estabilidad, umbral y bifurcación de Hopf. Ten a mano papel para dibujar la N y la recta; casi todo en esta clase se entiende mejor con un dibujo que con una fórmula. La sección 6 hace las cuentas en Python. La sección 7 es una lectura de Henri Poincaré, de 1882, donde aparece por primera vez la idea de ciclo límite. Las secciones 8 a 11 sacan consecuencias: el mapa de retorno, la clasificación de los puntos fijos, las oscilaciones de relajación y el otro camino al disparo, la bifurcación silla-nodo de las neuronas de tipo I. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Reducir un modelo de neurona a dos variables y dibujarlo en un plano de fase.
- Trazar las nulclinas y encontrar el punto fijo donde se cruzan.
- Decidir si un punto fijo es estable con la traza y el determinante de la matriz jacobiana.
- Explicar la excitabilidad y el umbral como propiedades geométricas.
- Reconocer una bifurcación de Hopf y relacionarla con la excitabilidad de tipo II.
- Leer el argumento de Poincaré sobre los ciclos límite y repetirlo con un mapa de retorno.
- Clasificar un punto fijo como nodo, foco, silla o centro.
- Explicar por qué el período de un oscilador de relajación lo fija la variable lenta.
- Comparar la bifurcación de Hopf con la de silla-nodo usando la neurona theta.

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

La agrupación de FitzHugh tiene una base que se puede comprobar con el modelo de la clase 04. Durante un tren de espigas con 10 µA/cm², la suma h + n se mueve solo entre 0.78 y 0.91, con un promedio de 0.84: cuando el potasio se abre, la inactivación del sodio se cierra casi en la misma medida. John Rinzel usó esa relación en 1985 para reducir el modelo de Hodgkin y Huxley a dos variables sin perder los milivoltios. FitzHugh fue más lejos y se quedó solo con la forma de la dinámica. Un año después, en 1962, Jin-ichi Nagumo y sus colaboradores construyeron un circuito electrónico, con un diodo túnel, que obedecía las mismas ecuaciones, y por eso el modelo lleva los dos nombres.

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

Conviene calcular un par de flechas a mano. Con I = 0, en el punto (0, 0) la velocidad de v es 0 − 0 − 0 = 0 y la de w es 0.08 · 0.7 = 0.056: la flecha apunta hacia arriba, y es pequeña. En el punto (2, 0), la velocidad de v es 2 − 8/3 ≈ −0.667 y la de w es 0.08 · 2.7 = 0.216: el estado se mueve hacia la izquierda unas tres veces más rápido de lo que sube. Si dibujas flechas así en una cuadrícula, verás aparecer el plano completo, con el estado corriendo en horizontal lejos de la N y arrastrándose cerca de ella.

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

Los valores propios mismos son (traza ± √(traza² − 4 · det)) / 2, es decir, −0.251 ± 0.212 i. La parte real dice qué tan rápido se apaga la perturbación: se reduce por un factor e en 1 / 0.251, unas 4 unidades de tiempo. La parte imaginaria da la frecuencia del giro: una vuelta completa tarda 2π / 0.212, unas 29.6 unidades. Como la perturbación se apaga mucho antes de completar una vuelta, en la simulación se ve apenas una ondulación, no una espiral de muchas vueltas. La sección 9 usa estos números para clasificar los puntos fijos.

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

Si miras más de cerca, el salto entre 0.5 y 0.6 tampoco es instantáneo. Con patadas de 0.52 y 0.54 el máximo de v sube a −0.62 y −0.54, y con 0.56 ya es una espiga completa, de 1.64. Entre 0.54 y 0.56 hay respuestas intermedias, de todos los tamaños, para un rango de patadas muy estrecho. FitzHugh lo notó en 1955 con el modelo de Hodgkin y Huxley y lo llamó un **cuasi umbral**: matemáticamente la respuesta es continua, pero tan empinada que en la práctica parece todo o nada. En las neuronas reales el ruido de los canales borra esas respuestas intermedias, y lo que se mide es una probabilidad de disparo que sube rápidamente con la intensidad del estímulo.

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

La traza cruza cero cuando v\*² = 1 − ε·b = 0.936, es decir, v\* ≈ −0.967, lo que ocurre con I ≈ 0.331. Ahí el reposo pierde la estabilidad y aparece una oscilación sostenida: un **ciclo límite**. Este cambio cualitativo al mover un parámetro es una **bifurcación**, y esta en particular, en la que un par de valores propios complejos cruza al lado positivo, se llama **bifurcación de Hopf**. Con I mayor que ≈ 1.419 la traza vuelve a ser negativa: la neurona queda despolarizada pero en silencio, un estado que se llama bloqueo por despolarización.

Fíjate en la frecuencia justo después de la bifurcación: con I = 0.34 el período es de unas 47 unidades de tiempo, no infinito. La oscilación nace con la frecuencia de la espiral que ya existía alrededor del punto fijo. Eso es la **excitabilidad de tipo II** que vimos en Hodgkin–Huxley: no hay frecuencias bajas. En las neuronas de **tipo I**, como el LIF, el disparo empieza por otro tipo de bifurcación (silla-nodo), en la que el reposo desaparece al chocar con otro punto fijo y la frecuencia puede empezar en cero.

Hay un detalle del nacimiento del ciclo que la tabla no muestra. Con I = 0.332, apenas pasada la bifurcación, la oscilación es pequeña: v va de −1.02 a −0.91. Con I = 0.335 ya es una espiga completa, de −1.99 a 1.77. La amplitud crece de casi nada a la espiga entera en un intervalo de corriente de unas milésimas. Este salto, típico de los osciladores con una variable muy lenta, se conoce como **explosión de patos**, por el nombre francés, "canard", que le dieron Éric Benoît, Jean-Louis Callot y Francine y Marc Diener a principios de los años ochenta, porque las trayectorias dibujan algo parecido a un pato. En la práctica significa que una neurona de tipo II casi nunca muestra oscilaciones pequeñas sostenidas: o se queda en reposo, o dispara espigas completas.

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

## 7. Lectura: Poincaré y los ciclos límite

**Contexto.** Henri Poincaré tenía 27 años cuando publicó, entre 1881 y 1886, una memoria en cuatro partes "sobre las curvas definidas por una ecuación diferencial". Hasta entonces, resolver una ecuación diferencial quería decir encontrar una fórmula para su solución. Poincaré se dio cuenta de que casi nunca existe esa fórmula, y se propuso algo distinto: describir la forma de todas las soluciones a la vez, sin calcular ninguna. Es el nacimiento de lo que hoy llamamos teoría cualitativa de las ecuaciones diferenciales, y el plano de fase de esta clase es su herramienta central. Poincaré llama **características** a las trayectorias, y **puntos singulares** a los puntos fijos, que clasifica en nodos, focos, sillas (que él llama "cols", puertos de montaña) y centros. En el capítulo VI de la segunda parte, de 1882, define el objeto que explica una neurona que dispara de forma periódica: el ciclo límite. Su argumento usa un **arco sin contacto**, un trozo de curva que las trayectorias cruzan siempre en el mismo sentido, y el **consecuente** de un punto del arco, el lugar donde la trayectoria que sale de él vuelve a cruzarlo.

> De acuerdo con lo que vimos antes, las características pueden dividirse en cuatro categorías: 1.º los ciclos; 2.º las espirales que pueden seguirse indefinidamente en los dos sentidos sin llegar a un nodo ni girar alrededor de un foco, y sin volver al punto de partida; 3.º las características que pueden seguirse indefinidamente en un sentido sin encontrar un nodo ni acercarse a un foco, pero que, en el otro sentido, llegan a un nodo o se acercan infinitamente a un foco; 4.º las que llegan por ambos lados a un nodo o a un foco.
>
> […]
>
> Sea AB uno de estos arcos algebraicos sin contacto. Sea M₀ el punto del que sale la semicaracterística considerada. Sea M₁ el consecuente de M₀, y supongamos que M₁ está a la derecha de M₀. Sea M₂ el consecuente de M₁, M₃ el de M₂, etc.; M₂ estará a la derecha de M₁, M₃ estará a la derecha de M₂, etc. En general, Mₙ₊₁ estará a la derecha de Mₙ, y como, por grande que sea n, Mₙ está siempre sobre el arco AB, Mₙ tenderá a un límite cuando n aumente indefinidamente. Sea H ese límite.
>
> El consecuente de Mₙ, cuando n es infinitamente grande, está infinitamente próximo a Mₙ. Por lo tanto H es su propio consecuente; por lo tanto la característica que pasa por H es un ciclo; lo llamaremos "ciclo límite" de la semicaracterística dada. Se puede seguir sobre la característica que pasa por M₀ un arco lo bastante grande para acercarse tanto como se quiera al punto H.
>
> […]
>
> En resumen, toda semicaracterística de la segunda categoría tiene un ciclo límite.
>
> — Henri Poincaré, "Mémoire sur les courbes définies par une équation différentielle", *Journal de mathématiques pures et appliquées*, 3.ª serie, tomo 8, 1882, capítulo VI, pp. 261–263 (traducción propia desde el francés)

**Preguntas guía.**

1. En el plano de FitzHugh–Nagumo con I = 0.5, ¿a cuál de las cuatro categorías de Poincaré pertenece una trayectoria que sale muy cerca del punto fijo inestable?
2. ¿Por qué es importante que el arco AB sea "sin contacto"? ¿Qué pasaría con el argumento si las trayectorias pudieran cruzarlo en los dos sentidos?
3. El argumento usa solo que los puntos Mₙ avanzan siempre hacia el mismo lado y no pueden salir del arco. ¿Qué teorema del cálculo sobre sucesiones está usando?
4. ¿Qué quiere decir que "H es su propio consecuente"? Tradúcelo al lenguaje de una neurona que dispara.
5. Poincaré nunca calcula una solución. ¿Qué información sobre la neurona obtienes sin calcular nada, y cuál no puedes obtener así?

**Comentario.** El argumento de Poincaré es de una economía asombrosa. Toma una trayectoria que da vueltas sin caer en ningún punto fijo y la corta, una y otra vez, con un segmento atravesado. Las marcas que deja en el segmento forman una sucesión que avanza siempre en la misma dirección, porque dos trayectorias no pueden cruzarse en el plano, y que no puede escapar porque el segmento tiene fin. Toda sucesión monótona y acotada converge, y el límite tiene que ser un punto que vuelve exactamente a sí mismo después de una vuelta. Esa vuelta cerrada es el ciclo límite, y la trayectoria original se enrolla sobre él. Poincaré mismo usó este argumento para encontrar ciclos dentro de regiones encerradas por curvas que las trayectorias cruzan en un solo sentido, e Ivar Bendixson lo convirtió en 1901 en un teorema general: si una región del plano no contiene puntos fijos y las trayectorias que entran en ella no pueden salir, dentro hay un ciclo límite. Es el teorema de Poincaré–Bendixson.

Para una neurona, el ciclo límite es el disparo periódico, y lo que lo hace un objeto tan útil es su robustez: no depende de las condiciones iniciales. Empieza la simulación cerca del reposo inestable o lejos de él, y al cabo de unas vueltas la neurona dispara con el mismo período y la misma forma de espiga. Por eso una neurona que recibe una corriente constante dispara con un ritmo bien definido, aunque la perturbes. La idea del consecuente, además, sobrevivió con otro nombre: la función que lleva cada punto del arco a su consecuente se llama hoy **mapa de Poincaré** o mapa de retorno, y reduce el estudio de un ciclo en el plano al de una función de una variable. La sección siguiente la calcula.

La respuesta a la pregunta 5 marca el límite del método. El plano de fase dice que hay un ciclo y que atrae a las trayectorias vecinas, pero no dice cuánto dura una vuelta ni qué tan grande es la espiga. Para eso hay que simular, o aproximar. Poincaré lo sabía, y en su obra sobre la mecánica celeste combinó los dos enfoques: el cualitativo para saber qué buscar y el cuantitativo para medirlo.

## 8. El mapa de retorno en la práctica

El argumento de Poincaré se puede repetir en la computadora. Tomamos como arco la semirrecta vertical que baja desde el punto fijo, y anotamos cada vez que la trayectoria la cruza de izquierda a derecha. Para ver bien el proceso conviene elegir una corriente cercana a la bifurcación de Hopf, I = 0.36, donde el reposo es inestable pero apenas: su traza vale 0.047. El punto fijo está en v ≈ −0.943, w ≈ −0.303.

Si empezamos a 0.01 a la derecha del punto fijo, las distancias de los cruces sucesivos al punto fijo son 0.0042, 0.0072, 0.0121, 0.0198, 0.0318, y a partir de ahí 0.0499, sin cambiar. La sucesión crece, como en el texto de Poincaré, y se detiene en un límite, el punto H, por el que pasa el ciclo límite. Si empezamos lejos, un punto de distancia por debajo del punto fijo, el primer cruce ya cae en 0.0499: desde fuera, la trayectoria se pega al ciclo en una sola vuelta.

Al principio los cruces crecen en una proporción casi fija, de unas 1.65 veces por vuelta. La linealización de la sección 3 lo predice. Los valores propios del punto fijo son complejos, con parte real igual a la mitad de la traza, 0.0236, y parte imaginaria de 0.269. Una vuelta de la espiral tarda 2π / 0.269, unas 23.4 unidades de tiempo, y en ese tiempo la distancia crece por un factor e elevado a 0.0236 · 23.4, es decir, unas 1.74 veces. La diferencia con el 1.65 medido se debe a que la espiral real ya no es exactamente la lineal. En cuanto la distancia deja de ser pequeña, el término cúbico frena el crecimiento y la sucesión se detiene en el ciclo.

El código, que es independiente del de la sección 6, calcula estos cruces y, para la sección 11, el período de otro modelo:

```python
import math

a, b, eps = 0.7, 0.8, 0.08

def derivadas(v, w, I):
    return v - v**3 / 3 - w + I, eps * (v + a - b * w)

def retornos(v, w, I, v_corte, w_corte, n=8, dt=0.001):
    # cruces de la semirrecta v = v_corte, w < w_corte, de izquierda a derecha
    lista = []
    for paso in range(int(3000 / dt)):
        dv, dw = derivadas(v, w, I)
        v2, w2 = v + dt * dv, w + dt * dw
        if v < v_corte <= v2 and w < w_corte:
            lista.append(round(w_corte - w, 4))
            if len(lista) == n:
                break
        v, w = v2, w2
    return lista

# punto fijo con I = 0.36 (calculado con punto_fijo de la sección 6)
v_f, w_f = -0.9428, -0.3035
print(retornos(v_f + 0.01, w_f, 0.36, v_f, w_f))
# [0.0042, 0.0072, 0.0121, 0.0198, 0.0318, 0.0499, 0.0499, 0.0499]

def periodo_theta(I, dt=0.001, T=400.0):
    theta, cruces = -math.pi / 2, []
    for paso in range(int(T / dt)):
        nuevo = theta + dt * ((1 - math.cos(theta)) + (1 + math.cos(theta)) * I)
        if theta < math.pi <= nuevo:        # una espiga = theta pasa por pi
            cruces.append((paso + 1) * dt)
            nuevo -= 2 * math.pi
        theta = nuevo
    return round(cruces[-1] - cruces[-2], 2) if len(cruces) > 2 else None

for I in (0.25, 0.04, 0.01, 0.0025, -0.01):
    print(I, periodo_theta(I))
# 0.25 6.28 / 0.04 15.71 / 0.01 31.42 / 0.0025 62.83 / -0.01 None
```

## 9. Nodos, focos, sillas y centros

La traza y el determinante de la sección 3 no solo dicen si el punto fijo es estable. Junto con el discriminante, traza² − 4 · det, dicen qué forma tienen las trayectorias cerca de él, y esa es exactamente la clasificación de Poincaré:

- **Silla** (el "col" de Poincaré): determinante negativo. Las trayectorias llegan por una dirección y se van por otra, como el agua en un puerto de montaña. Siempre es inestable.
- **Nodo:** determinante positivo y discriminante positivo. Los valores propios son reales y las trayectorias llegan o se van sin girar. Es estable si la traza es negativa.
- **Foco:** determinante positivo y discriminante negativo. Los valores propios son complejos y las trayectorias giran en espiral. Es estable si la traza es negativa.
- **Centro:** traza cero y determinante positivo. Las trayectorias cercanas son órbitas cerradas. Es el caso frontera entre un foco estable y uno inestable, y es justo lo que se cruza en una bifurcación de Hopf.

En FitzHugh–Nagumo el determinante es siempre positivo cuando b < 1, así que nunca aparece una silla, en acuerdo con el ejercicio 3: con un solo punto fijo, no hay con quién formar una. Lo que cambia con la corriente es el tipo. Con I = 0 el reposo es un foco estable: traza −0.503 y discriminante −0.180. Con I = 0.5 es un foco inestable, con traza 0.288 y discriminante −0.147, rodeado por el ciclo límite. Con I = 1.0 el punto fijo ha pasado a la parte media de la N, en v ≈ 0.409, y es un nodo inestable, con discriminante 0.484. Con I = 2.0 vuelve a ser estable, pero ahora como nodo, con traza −0.844 y discriminante 0.192: la neurona despolarizada regresa a su equilibrio sin oscilar.

Este vocabulario sirve para leer los registros. Una neurona cuyo reposo es un foco estable "zumba" después de una perturbación pequeña, con oscilaciones amortiguadas a una frecuencia propia, y responde mejor a entradas que llegan a esa frecuencia. Es el fenómeno de la **resonancia** que se mide en muchas neuronas corticales. Una neurona cuyo reposo es un nodo estable vuelve sin oscilar, y no tiene una frecuencia preferida.

## 10. Oscilaciones de relajación

Con ε = 0.08 la espiga de FitzHugh–Nagumo tiene dos ritmos muy distintos: saltos rápidos entre las ramas de la N y deslizamientos lentos a lo largo de ellas. Un oscilador así se llama **de relajación**, nombre que le puso el ingeniero holandés Balthasar van der Pol en 1926, al estudiar un circuito con una válvula de vacío. FitzHugh partió precisamente de la ecuación de van der Pol, a la que añadió la corriente I y el término a − b·w, y por eso al modelo también se le llama de Bonhoeffer–van der Pol.

En un oscilador de relajación el período lo fija casi por completo la parte lenta. La simulación de la sección 6 con I = 0.5 da un período de 39.5 unidades de tiempo. Si haces a w el doble de lenta, con ε = 0.04, el período sube a 68.0, y con ε = 0.02 a 122.1. Cada vez que ε se divide entre dos, el período casi se duplica, y en el límite de ε muy pequeño crece exactamente como 1 / ε: el estado pasa casi todo el tiempo arrastrándose por las ramas, a la velocidad de w, y los saltos no cuentan.

El período también cambia con la corriente, pero mucho menos. Con ε = 0.08 vale 46.8 con I = 0.34, 42.4 con I = 0.4, 39.5 con I = 0.5, 36.7 con I = 1.0 y vuelve a subir a 45.6 con I = 1.4, cerca de la segunda bifurcación de Hopf. Triplicar la corriente, de 0.34 a 1.0, sube la frecuencia apenas un 27 por ciento. Esta curva f–I estrecha y sin frecuencias bajas es la firma del tipo II.

## 11. El otro camino: silla-nodo y el tipo I

La sección 5 mencionó que las neuronas de tipo I empiezan a disparar por otra bifurcación, la de **silla-nodo**. El modelo más simple que la muestra es la neurona theta, que Bard Ermentrout y Nancy Kopell propusieron en 1986. Tiene una sola variable, un ángulo θ que da vueltas a un círculo, y una espiga cada vez que θ pasa por π:

$$
\frac{d\theta}{dt} = (1 - \cos\theta) + (1 + \cos\theta)\, I
$$

Con I negativa hay dos puntos fijos en el círculo, cerca de θ = 0: un nodo estable, que es el reposo, y una silla, que hace de umbral. Por ejemplo, con I = −0.01 están en θ ≈ ±0.199. Al subir I, los dos puntos fijos se acercan, y en I = 0 chocan y desaparecen. Ya no hay nada que detenga a θ, que empieza a dar vueltas: la neurona dispara.

Lo notable es la frecuencia. Justo después del choque, θ pasa muy despacio por el lugar donde estaban los puntos fijos, porque ahí la velocidad casi se anula. Por eso el período empieza siendo enorme, y la frecuencia empieza en cero. La cuenta exacta da un período de π / √I. La simulación del bloque de la sección 8 lo confirma: 6.28 con I = 0.25, 15.71 con I = 0.04, 31.42 con I = 0.01 y 62.83 con I = 0.0025. Cada vez que la corriente se divide entre cuatro, el período se duplica, y con I = −0.01 no hay espigas. Compáralo con FitzHugh–Nagumo, que empieza con un período de unas 47 unidades y no pasa de ahí.

Esta ley de la raíz cuadrada es universal para cualquier silla-nodo de este tipo, y aparece en neuronas reales: muchas neuronas piramidales de la corteza disparan a frecuencias muy bajas cuando la corriente apenas pasa la reobase, igual que el LIF de la clase 02. Alan Hodgkin las distinguió en 1948, mucho antes de que se conociera su explicación geométrica, al clasificar los axones del cangrejo en tres clases según cómo respondían a corrientes sostenidas. Los nombres de tipo I y tipo II vienen de esa clasificación.

## 12. Ejercicios
1. Escribe la nulclina de v para I = 0.5. ¿Cuánto vale w en v = 0?
2. Verifica con la jacobiana que el punto fijo es inestable si v* = 0 (ignora qué I hace falta).
3. ¿Por qué con b < 1 las nulclinas solo se cruzan una vez? Pista: compara la pendiente de la recta, 1 / b, con la pendiente máxima de la N, que vale 1 en v = 0.
4. Calcula el I de la segunda bifurcación de Hopf usando v* = +0.967.
5. En el plano de fase, ¿por qué la espiga es rápida y la recuperación lenta?
6. Un estudiante dice que el umbral de FitzHugh–Nagumo es v = −0.7. ¿Qué le responderías?
7. Con la traza y el determinante de la tabla de la sección 5, clasifica el punto fijo de FitzHugh–Nagumo con I = 0.3 según la sección 9. ¿Qué verías si le das una patada pequeña?
8. Con I = 0.34 la traza vale 0.0143 y el determinante 0.0750. Usa la linealización, como en la sección 8, para predecir cuánto crece la distancia al punto fijo en cada vuelta. Compruébalo cambiando la corriente en el bloque de la sección 8.
9. En la neurona theta, ¿cuál es el período con I = 0.09? ¿Cuánta corriente hace falta para duplicar la frecuencia?
10. El argumento de Poincaré usa que dos trayectorias del plano no pueden cruzarse. ¿Por qué no funciona en un sistema de tres variables, como el de Hodgkin–Huxley reducido a V, n y h?

## 13. Respuestas razonadas
1. w = v − v³/3 + 0.5; en v = 0, w = 0.5.
2. Con v* = 0, traza = 1 − 0.064 = 0.936 > 0: inestable, aunque el determinante, 0.08 · (1 − 0.8) = 0.016, sea positivo.
3. La recta tiene pendiente 1.25, mayor que la de la N en cualquier punto. La diferencia entre la recta y la N es estrictamente creciente, así que solo puede valer cero una vez.
4. I = (v + a) / b − v + v³/3 = 1.667 / 0.8 − 0.967 + 0.301 ≈ 2.084 − 0.967 + 0.301 ≈ 1.418, que coincide con 1.419 salvo redondeo.
5. Porque ε = 0.08 hace a w unas doce veces más lenta que v. Lejos de la nulclina de v, el estado cruza el plano casi en horizontal y en poco tiempo; la recuperación ocurre deslizándose junto a la rama de la N, al ritmo de w.
6. Que el umbral depende de w, no solo de v. Una misma v puede llevar o no a una espiga según cuánta recuperación quede. Lo que separa las respuestas es la rama del medio de la N, una curva del plano y no un número.
7. El discriminante es 0.051² − 4 · 0.079 ≈ −0.313, negativo, y la traza es negativa: es un foco estable, aunque por poco. Una patada pequeña produce oscilaciones amortiguadas que tardan mucho en apagarse, porque la parte real de los valores propios, −0.026, es casi cero. Es el aviso de que la bifurcación de Hopf está cerca.
8. La parte real es 0.0143 / 2 ≈ 0.0071 y la parte imaginaria √(0.0750 − 0.0071²) ≈ 0.274. Una vuelta tarda 2π / 0.274 ≈ 23.0, y la distancia crece por un factor e elevado a 0.0071 · 23.0, unas 1.18 veces. La simulación da cruces de 0.0032, 0.0037, 0.0043, 0.0051 y 0.0060, con cocientes entre 1.16 y 1.19. Como la espiral crece tan despacio, hacen falta muchas más vueltas que con I = 0.36 para llegar al ciclo.
9. El período es π / √0.09 = π / 0.3 ≈ 10.47. Como la frecuencia es proporcional a √I, para duplicarla hay que multiplicar la corriente por cuatro, hasta 0.36.
10. En tres dimensiones una trayectoria puede pasar por encima o por debajo de otra sin tocarla, así que los cruces sucesivos con una superficie ya no tienen por qué avanzar en orden. La sucesión puede ir y venir sin converger, y aparecen comportamientos que en el plano son imposibles, como el caos que Edward Lorenz encontró en 1963 en un sistema de tres variables. Por eso el teorema de Poincaré–Bendixson es exclusivo del plano, y una razón más para reducir los modelos a dos variables cuando se puede.

## 14. Conexión con la investigación
El análisis de planos de fase y bifurcaciones es el lenguaje con el que se clasifican hoy las neuronas según cómo empiezan a disparar, y explica fenómenos medidos en el laboratorio como la resonancia a ciertas frecuencias, los disparos de rebote tras una inhibición y el bloqueo por despolarización en algunas formas de epilepsia. Las mismas herramientas se aplican a redes de neuronas y a modelos de masa neural, donde cada variable representa la actividad promedio de una región. Antes de llegar a las redes, la última clase del módulo conecta dos neuronas mediante una sinapsis.

La clasificación por bifurcaciones se ha vuelto una herramienta de diagnóstico. Eugene Izhikevich mostró en 2000 y en su libro de 2007 que, para una neurona que empieza a disparar a partir del reposo, solo hay cuatro bifurcaciones posibles, y que cada una deja una huella medible: si la frecuencia empieza en cero, si hay biestabilidad entre reposo y disparo, si la neurona resuena a una frecuencia. Con esas huellas se puede saber, a partir de un registro, qué tipo de dinámica tiene una célula sin conocer sus canales. Y la idea de Poincaré, el mapa de retorno, es la base de la **curva de respuesta de fase**, que mide cuánto adelanta o retrasa la siguiente espiga un pulso que llega en cada momento del ciclo, y que permite predecir cuándo dos neuronas que disparan de forma periódica terminan sincronizadas.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Poincaré, "Mémoire sur les courbes définies par une équation différentielle", segunda parte (1882), en Numdam](https://www.numdam.org/item/JMPA_1882_3_8__251_0) — el capítulo VI, sobre los ciclos límite, empieza en la p. 261 (francés).

**Gratuitos**

- [Gerstner et al., *Neuronal Dynamics*, capítulo 4](https://neuronaldynamics.epfl.ch/online/index.html) — reducción a dos dimensiones y análisis en el plano de fase (inglés).
- [Modelo de FitzHugh–Nagumo en Wikipedia](https://en.wikipedia.org/wiki/FitzHugh%E2%80%93Nagumo_model) — resumen de las ecuaciones con figuras del plano de fase (inglés).

**Libro comercial opcional**

- [Izhikevich, *Dynamical Systems in Neuroscience*](https://mitpressbookstore.mit.edu/book/9780262514200) — el texto de referencia sobre bifurcaciones y tipos de excitabilidad.
