---
title: "03 · Trenes de espigas y tasa de disparo"
layout: default
nav_order: 3
permalink: /neurona/trenes-de-espigas/
parent: "01 · La neurona como sistema dinámico"
---
# 03 · Trenes de espigas y tasa de disparo

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 6 y la segunda la lectura y las secciones 8 a 11.

**Requisitos previos:** clase 02; media, varianza y desviación estándar.

**Herramientas:** papel y calculadora; Python opcional.

## Cómo leer esta clase

Las secciones 1 a 6 presentan las medidas básicas de un tren de espigas, la tasa, los intervalos, el coeficiente de variación y el factor de Fano, y el modelo de referencia para la irregularidad, el proceso de Poisson. Calcula a mano los intervalos de la sección 3 antes de correr el código. La sección 7 es una lectura de Siméon Denis Poisson, de 1837, donde aparece por primera vez la distribución que lleva su nombre, deducida para contar sucesos raros. Las secciones 8 a 11 sacan consecuencias: cuántas espigas caben en una ventana, cómo cambia el modelo con un período refractario, cómo simular y estimar una tasa que cambia en el tiempo y en qué se apartan los datos reales de Poisson. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Representar la actividad de una neurona como un tren de espigas.
- Calcular la tasa de disparo y los intervalos entre espigas.
- Medir la regularidad de un tren con el coeficiente de variación.
- Describir el proceso de Poisson como modelo de disparo irregular.
- Medir la variabilidad entre repeticiones con el factor de Fano.
- Leer el texto de Poisson y deducir de él la distribución del número de espigas.
- Calcular probabilidades de conteos y estimar cuántas espigas hacen falta para medir una tasa.
- Corregir el modelo de Poisson con un tiempo muerto y calcular su coeficiente de variación.
- Simular un proceso de Poisson con tasa variable y construir un histograma peri-estímulo.
- Reconocer las desviaciones de Poisson más comunes en datos reales.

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

Hay una ambigüedad en la palabra "tasa" que conviene aclarar desde ahora. La tasa de un solo tren, contada en una ventana larga, es un promedio en el tiempo. La tasa de un histograma peri-estímulo es un promedio entre repeticiones, ventana por ventana. Las dos coinciden si la neurona responde siempre igual y su tasa no cambia, pero en general son cosas distintas: un PSTH puede mostrar un pico de 100 Hz que dura 20 ms, aunque en cada repetición individual haya habido solo dos espigas en ese tiempo. La tasa del PSTH no es algo que la neurona "tenga" en una repetición, sino la probabilidad de disparar en cada instante, estimada sobre muchas.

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

Con cuatro intervalos, por supuesto, esa estimación es muy poco confiable: un solo intervalo largo, como el de 33 ms, la mueve mucho. En la práctica el CV se calcula con cientos de intervalos. También importa que la tasa no cambie durante el registro, porque un tren cuya tasa sube y baja lentamente tiene intervalos cortos en unas partes y largos en otras, y su CV sale alto aunque la neurona sea regular en cada momento. Para esos casos se usan versiones locales del CV, como el CV2 de Gary Holt y sus colaboradores, de 1996, que compara solo cada par de intervalos consecutivos.

## 4. El proceso de Poisson

Las neuronas de la corteza, registradas en animales despiertos, suelen disparar de forma mucho más irregular que un LIF con corriente constante. Un modelo de referencia para esa irregularidad es el **proceso de Poisson**: en cada intervalo diminuto Δt la neurona dispara con probabilidad r · Δt, independientemente de lo que haya pasado antes. r es la tasa.

De esa definición se deducen tres propiedades:

- Los ISI siguen una **distribución exponencial** con media 1 / r. Los intervalos cortos son los más probables, pero hay intervalos largos de vez en cuando.
- El CV de los ISI es **1**.
- Si repetimos un experimento muchas veces, el número de espigas en una ventana de duración T tiene media r · T y **varianza también igual a r · T**.

El modelo no tiene memoria, y eso es poco realista justo después de una espiga, cuando el período refractario impide disparar. Aun así describe bien muchos datos a escalas de decenas de milisegundos y es el punto de partida para modelos más ricos.

La propiedad de no tener memoria tiene una consecuencia curiosa, que se puede comprobar con la distribución exponencial. Si una neurona de Poisson lleva 200 ms sin disparar, el tiempo que falta hasta la siguiente espiga tiene exactamente la misma distribución que si acabara de disparar: el proceso no "acumula ganas" de disparar. Esto es lo contrario de lo que hace el modelo de integra y dispara, cuyo voltaje sube con el tiempo y hace cada vez más probable la espiga. Por eso el proceso de Poisson describe bien neuronas que reciben entradas muy irregulares, en las que cada espiga la provoca una fluctuación casi independiente de las anteriores, y mal las neuronas que disparan como un marcapasos. Las secciones 7 y 9 desarrollan esta idea.

## 5. Factor de Fano

El CV mide la irregularidad **dentro** de un tren. Para medir cuánto cambia la respuesta **entre repeticiones** del mismo estímulo usamos el **factor de Fano**:

$$
F = \frac{\text{varianza del número de espigas}}{\text{media del número de espigas}}
$$

Para un proceso de Poisson, F = 1. F < 1 indica respuestas más reproducibles que Poisson; F > 1, más variables. En la corteza visual de primates se han medido factores de Fano cercanos a 1, y se ha observado que la variabilidad disminuye cuando aparece un estímulo. Esa variabilidad es un tema de investigación activo: puede reflejar ruido, pero también estados internos del cerebro como la atención.

El factor de Fano depende de la ventana. Para un proceso de Poisson vale 1 con cualquier ventana, pero en datos reales suele crecer con ventanas largas, porque la excitabilidad de la neurona cambia lentamente entre repeticiones, por el estado de alerta del animal, por ejemplo, y esas variaciones lentas se acumulan en conteos largos. Con ventanas cortas, en cambio, el período refractario lo empuja por debajo de 1. Por eso, cuando se reporta un factor de Fano, se reporta también la ventana con la que se calculó.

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

## 7. Lectura: Poisson y los acontecimientos raros

**Contexto.** Siméon Denis Poisson, uno de los grandes matemáticos franceses del siglo XIX, publicó en 1837 un libro sobre un problema que hoy parece lejano a las neuronas: con qué probabilidad un jurado condena a un inocente o absuelve a un culpable. Para responderlo necesitaba contar sucesos raros entre muchísimas ocasiones, como el número de condenas erróneas entre miles de juicios. En el capítulo III, casi de pasada, dedujo la fórmula para la probabilidad de que un suceso de probabilidad muy pequeña ocurra a lo más n veces en un número muy grande de pruebas. Es la distribución que hoy lleva su nombre. Poisson no le dio mucha importancia, y la fórmula pasó casi inadvertida durante sesenta años, hasta que Ladislaus Bortkiewicz la usó en 1898 para contar los soldados prusianos muertos por coces de caballo. Hoy es la base del modelo más usado para las espigas de una neurona.

> En el cálculo precedente excluimos el caso en que una de las dos probabilidades p y q es muy pequeña, que nos queda, en consecuencia, por considerar en particular.
>
> Supongo que q sea una fracción muy pequeña, es decir, que sea el suceso F el que tenga una probabilidad muy débil. En un número muy grande μ de pruebas, la razón entre el número de veces que ocurra F y ese número μ será también una fracción muy pequeña. […] Tendremos, muy aproximadamente,
>
> P = (1 + ω + ω²/1·2 + ω³/1·2·3 + … + ωⁿ/1·2·3⋯n) · e^(−ω)
>
> para la probabilidad de que un suceso cuya probabilidad en cada prueba es la fracción muy pequeña ω/μ no ocurra más de n veces en un número muy grande μ de pruebas.
>
> En el caso de n = 0, este valor de P se reduce a e^(−ω); hay, pues, esa probabilidad e^(−ω) de que el suceso en cuestión no ocurra ni una sola vez en el número μ de pruebas, y en consecuencia la probabilidad 1 − e^(−ω) de que ocurra al menos una vez. En cuanto n deje de ser un número muy pequeño, el valor de P diferirá muy poco de la unidad. […] Si se tiene, por ejemplo, ω = 1, y se supone n = 10, la diferencia 1 − P será más o menos una cienmillonésima, de modo que es casi seguro que un suceso cuya probabilidad muy débil es 1/μ en cada prueba no ocurrirá más de diez veces en el número μ de pruebas.
>
> — Siméon Denis Poisson, *Recherches sur la probabilité des jugements en matière criminelle et en matière civile*, París, Bachelier, 1837, capítulo III, §81, pp. 205–207 (traducción propia desde el francés)

**Preguntas guía.**

1. En la sección 4, la neurona dispara en cada intervalo diminuto Δt con probabilidad r · Δt. ¿Qué papel juegan, en ese caso, la "fracción muy pequeña" ω/μ, el número de pruebas μ y la cantidad ω?
2. La fórmula de Poisson da la probabilidad de que el suceso ocurra a lo más n veces. ¿Cómo se obtiene de ella la probabilidad de que ocurra exactamente n veces?
3. ¿Qué es e^(−ω) para una neurona? Calcula su valor para una neurona que dispara a 20 Hz en una ventana de 100 ms.
4. Poisson dice que la cantidad que importa es ω, el producto de la probabilidad pequeña por el número grande de pruebas, y no cada uno por separado. ¿Qué significa eso para la elección de Δt en una simulación?
5. El ejemplo final afirma que, con ω = 1, es casi imposible ver más de diez sucesos. ¿Qué diría eso de una neurona de Poisson de 10 Hz que dispara 11 veces en 100 ms?

**Comentario.** El razonamiento de Poisson es exactamente el que justifica el modelo de la sección 4. Divide una ventana de duración T en μ intervalos diminutos de duración Δt = T/μ. En cada uno, la neurona dispara con probabilidad r · Δt, una "fracción muy pequeña", y los intervalos son independientes. El número de espigas en la ventana es entonces el número de éxitos en μ pruebas, que sigue una distribución binomial. Poisson mostró que cuando μ crece y la probabilidad de cada prueba se achica de modo que su producto ω = r · T quede fijo, la binomial se convierte en la distribución que lleva su nombre. La probabilidad de ver exactamente n espigas es

$$
P(N = n) = \frac{(rT)^n}{n!} \, e^{-rT},
$$

que es la diferencia entre dos sumas consecutivas de la fórmula de Poisson, como pide la pregunta 2. La media y la varianza de esta distribución valen las dos rT, que es la tercera propiedad de la sección 4 y la razón por la que el factor de Fano de un proceso de Poisson es 1.

La pregunta 4 apunta a algo práctico. Como solo importa ω, la elección de Δt no cambia el resultado mientras sea pequeña: dividir la ventana en mil o en un millón de intervalos da casi la misma distribución. Con una tasa de 20 Hz y 100 intervalos de 1 ms en una ventana de 100 ms, la probabilidad binomial de no ver ninguna espiga es 0.98 elevado a 100, unos 0.1326, y la de Poisson es e^(−2), unos 0.1353. La diferencia viene de que con Δt = 1 ms la binomial no permite dos espigas en el mismo milisegundo, algo que de todos modos la neurona no puede hacer por el período refractario. La sección 9 vuelve sobre ese detalle.

La pregunta 5 muestra el uso más importante de la fórmula: decir cuándo algo es demasiado raro para ser azar. Una neurona de 10 Hz que dispara 11 veces en 100 ms ha hecho algo que, según el modelo de Poisson, tiene una probabilidad de una en cien millones. O el modelo es falso para esa neurona en ese momento, o algo, un estímulo, una ráfaga, ha cambiado su tasa. Este tipo de argumento, comparar lo observado con lo que el azar de Poisson produciría, es el que se usa en la práctica para decidir si una neurona responde a un estímulo.

## 8. Cuántas espigas en una ventana

La fórmula de la sección 7 permite contestar preguntas que aparecen en cualquier experimento. Toma una neurona de Poisson a 20 Hz y una ventana de 100 ms, así que rT = 2:

- **Ninguna espiga:** e^(−2), unos 13.5 %. Una de cada siete ventanas queda vacía, aunque la neurona esté activa.
- **Una espiga:** 2 · e^(−2), unos 27.1 %.
- **Dos espigas:** 2 · e^(−2), también 27.1 %.
- **Tres o más:** el resto, unos 32.3 %.

La desviación estándar del conteo es la raíz de 2, unas 1.4 espigas, comparable con la media. Por eso una ventana de 100 ms dice muy poco sobre la tasa de una sola neurona: con dos espigas esperadas, ver cero o cuatro es perfectamente normal. Para estimar la tasa con un error relativo de 10 % hace falta que la desviación estándar, la raíz de rT, sea una décima parte de la media rT, es decir rT = 100: cien espigas. A 20 Hz eso son cinco segundos de registro, o cincuenta repeticiones de una ventana de 100 ms. Esta cuenta, el error relativo es uno entre la raíz del número de espigas, es una de las reglas más útiles para planear experimentos.

## 9. El período refractario y el tiempo muerto

La sección 4 advirtió que el proceso de Poisson no tiene memoria, y que eso es poco realista justo después de una espiga. Hay una corrección sencilla: el **proceso de Poisson con tiempo muerto**. Después de cada espiga la neurona no puede disparar durante un tiempo fijo t_ref, y luego vuelve a comportarse como un proceso de Poisson con tasa λ. Cada intervalo entre espigas es entonces t_ref más un intervalo exponencial de media 1/λ.

La media de los intervalos es t_ref + 1/λ, y su desviación estándar es solo la de la parte exponencial, 1/λ, porque sumar una constante no cambia la dispersión. Si llamas r a la tasa observada, uno entre la media de los intervalos, el coeficiente de variación es

$$
\mathrm{CV} = \frac{1/\lambda}{t_{\text{ref}} + 1/\lambda} = 1 - r \, t_{\text{ref}}.
$$

Con 50 Hz y un período refractario de 2 ms, el CV es 1 − 0.05 · 2 = 0.9. Con 100 Hz baja a 0.8. Esta es la respuesta cuantitativa al ejercicio 6: el período refractario reduce el CV, y lo reduce más cuanto más alta es la tasa, porque entonces el tiempo muerto ocupa una fracción mayor de cada intervalo. Una simulación con cien mil intervalos, a 50 Hz y con 2 ms de tiempo muerto, da un CV de 0.905, muy cerca de la fórmula.

## 10. Tasas que cambian en el tiempo

En casi todos los experimentos la tasa de una neurona cambia: sube cuando aparece un estímulo y baja cuando desaparece. El modelo correspondiente es el **proceso de Poisson inhomogéneo**, en el que la probabilidad de disparar en cada intervalo diminuto es r(t) · Δt, con una tasa r(t) que depende del tiempo. El número de espigas en una ventana sigue siendo de Poisson, pero con media igual a la integral de r(t) sobre la ventana, en lugar de r · T.

Para simularlo hay un truco elegante, el **adelgazamiento**, que Peter Lewis y Gerald Shedler describieron en 1979. Se genera un tren de Poisson ordinario con la tasa máxima que alcanzará r(t), y después se conserva cada espiga candidata con probabilidad r(t) dividida entre esa tasa máxima. Las espigas que sobreviven forman un tren de Poisson con tasa r(t). El programa siguiente simula 200 repeticiones de una neurona que dispara a 10 Hz, salvo entre 0.2 y 0.4 s, cuando un estímulo la lleva a 60 Hz, y estima la tasa en ventanas de 100 ms promediando todas las repeticiones, que es exactamente un histograma peri-estímulo:

```python
import random

def tren_poisson_variable(tasa, tasa_max, duracion_s):
    t, espigas = 0.0, []
    while True:
        t += random.expovariate(tasa_max)   # candidatos a la tasa máxima
        if t > duracion_s:
            return espigas
        if random.random() < tasa(t) / tasa_max:   # se queda con una fracción
            espigas.append(t)

def tasa(t):  # 10 Hz de fondo y 60 Hz entre 0.2 y 0.4 s
    return 60.0 if 0.2 <= t < 0.4 else 10.0

random.seed(5)
ensayos = [tren_poisson_variable(tasa, 60.0, 0.6) for _ in range(200)]
for inicio in (0.0, 0.1, 0.2, 0.3, 0.4, 0.5):
    n = sum(1 for tren in ensayos for s in tren if inicio <= s < inicio + 0.1)
    print(f"{inicio:.1f} a {inicio + 0.1:.1f} s: {n / (200 * 0.1):5.1f} Hz")
# 0.0 a 0.1 s:   9.2 Hz
# 0.1 a 0.2 s:  10.8 Hz
# 0.2 a 0.3 s:  59.1 Hz
# 0.3 a 0.4 s:  59.8 Hz
# 0.4 a 0.5 s:   9.7 Hz
# 0.5 a 0.6 s:  10.2 Hz
```

Con 200 repeticiones, cada ventana de fondo acumula unas 200 espigas y su estimación tiene un error de unos 0.7 Hz, como predice la regla de la sección 8; las ventanas del estímulo acumulan unas 1,200 espigas. Con solo 10 repeticiones el histograma seguiría mostrando el estímulo, pero las ventanas de fondo variarían fácilmente entre 6 y 14 Hz. En la práctica, en lugar de ventanas rectangulares se suele promediar con una campana suave, una gaussiana de unos 10 a 50 ms de ancho, y elegir ese ancho es el mismo compromiso de la sección 2 entre ver cambios rápidos y tener poco ruido.

## 11. Más allá de Poisson

El proceso de Poisson es una referencia, no una descripción completa. Los datos reales se apartan de él de varias maneras, y cada desviación cuenta algo sobre la neurona.

- **Procesos de renovación.** Si los intervalos son independientes pero no exponenciales, el tren es un proceso de renovación. La distribución gamma es la elección más común: con un parámetro de forma mayor que 1, los intervalos cortos se vuelven raros, como con el período refractario, y el CV baja de 1. El modelo de integra y dispara con ruido de la clase 02 produce intervalos de este tipo.
- **Ráfagas.** Algunas neuronas disparan en grupos de tres o cuatro espigas muy juntas, separados por silencios largos. Sus intervalos mezclan dos escalas, y el CV puede pasar de 1. Un CV mayor que 1 es casi siempre señal de ráfagas o de una tasa que cambia lentamente.
- **Memoria entre intervalos.** En algunas neuronas un intervalo largo tiende a ir seguido de uno corto, por ejemplo por la adaptación. Esto se mide con la correlación entre intervalos consecutivos, que es cero en cualquier proceso de renovación.

La irregularidad de las neuronas corticales fue durante años un pequeño escándalo teórico. William Softky y Christof Koch señalaron en 1993 que una neurona que suma miles de entradas independientes debería disparar de forma casi regular, como el LIF con corriente constante, porque las fluctuaciones de tantas entradas se promedian. Sin embargo, las neuronas corticales tienen CV cercanos a 1. Michael Shadlen y William Newsome propusieron en 1994 que la explicación es el equilibrio entre excitación e inhibición: si las dos casi se cancelan, la corriente media queda por debajo del umbral y la neurona dispara solo cuando las fluctuaciones la empujan, de forma irregular. Carl van Vreeswijk y Haim Sompolinsky mostraron en 1996 que ese equilibrio surge solo en redes grandes con conexiones fuertes. Es la misma situación que la sección 10 de la clase 02 describió con ruido: una neurona por debajo de la reobase que dispara por azar.

## 12. Ejercicios
1. Una neurona dispara 36 espigas en 1.5 s. ¿Cuál es su tasa?
2. Calcula los ISI y su media para el tren [5, 15, 25, 35, 45] ms. ¿Cuál es su CV?
3. Una neurona de Poisson dispara a 10 Hz. ¿Cuál es la media de sus ISI? ¿Cuántas espigas esperas en 3 s, y con qué varianza?
4. Para una neurona de Poisson a 10 Hz, ¿cuál es la probabilidad aproximada de disparar en un intervalo de 1 ms?
5. En diez repeticiones, una neurona dio una media de 12 espigas por ensayo con varianza 4. ¿Cuál es su factor de Fano? ¿Es más o menos variable que Poisson?
6. ¿Por qué el período refractario hace que el CV de una neurona real sea un poco menor que 1 aunque dispare de forma irregular?
7. Una neurona de Poisson dispara a 10 Hz. En una ventana de 50 ms, ¿cuál es la probabilidad de no ver ninguna espiga? ¿De ver exactamente una? ¿De ver dos o más?
8. Con una tasa de 20 Hz, divide una ventana de 100 ms en 100 intervalos de 1 ms. Calcula la probabilidad binomial de no ver ninguna espiga y compárala con la de Poisson. ¿Por qué no son iguales?
9. Una neurona dispara a 40 Hz con un período refractario de 3 ms. Si se comporta como un proceso de Poisson con tiempo muerto, ¿cuál es su CV? ¿A qué tasa llegaría a 0.5?
10. Comprueba la afirmación de Poisson del final de la lectura: con ω = 1, calcula 1 − P para n = 10 sumando los primeros once términos de la serie.

## 13. Respuestas razonadas
1. 36 / 1.5 = 24 Hz.
2. Todos los ISI valen 10 ms; la media es 10 ms, la desviación estándar es 0 y el CV es 0: el tren es perfectamente regular.
3. Media de los ISI: 1 / 10 s = 100 ms. En 3 s esperas 10 · 3 = 30 espigas, con varianza 30 (desviación estándar ≈ 5.5).
4. r · Δt = 10 · 0.001 = 0.01, es decir, 1 %.
5. F = 4 / 12 ≈ 0.33. Es menos variable que Poisson: su respuesta es más reproducible.
6. El período refractario elimina los intervalos más cortos, que en una exponencial son los más probables. Sin ellos, los ISI se dispersan menos en relación con su media.
7. rT = 10 · 0.05 = 0.5. Ninguna: e^(−0.5) ≈ 0.607. Exactamente una: 0.5 · e^(−0.5) ≈ 0.303. Dos o más: 1 − 0.607 − 0.303 ≈ 0.090. En seis de cada diez ventanas de 50 ms la neurona no dispara nada, aunque su tasa sea de 10 Hz.
8. La binomial da 0.98¹⁰⁰ ≈ 0.1326 y Poisson e^(−2) ≈ 0.1353. La diferencia es pequeña y viene de que la binomial permite a lo más una espiga por milisegundo, mientras que la de Poisson permite cualquier número en cualquier intervalo. Al achicar Δt las dos se acercan, como mostró Poisson.
9. CV = 1 − 40 · 0.003 = 0.88. Para que el CV sea 0.5 hace falta r · t_ref = 0.5, es decir r = 0.5 / 0.003 ≈ 167 Hz. A esa tasa el período refractario ocupa la mitad de cada intervalo, y el tren ya se parece más a un reloj que a un proceso de Poisson.
10. La suma de e^(−1)/k! para k de 0 a 10 vale 0.99999998995…, así que 1 − P ≈ 1.0 · 10⁻⁸, una cienmillonésima, como dice Poisson. El término siguiente, e^(−1)/11!, ya es de unos 9.2 · 10⁻⁹, y casi todo lo que falta está en él.

## 14. Conexión con la investigación
Tasa de disparo, ISI, CV y factor de Fano son las primeras medidas que se calculan sobre cualquier registro de espigas, desde un electrodo único hasta miles de neuronas con sondas modernas. Saber qué esperar de un proceso de Poisson permite distinguir estructura real de azar. En las próximas clases volveremos a la neurona individual con Hodgkin–Huxley y, en el módulo 02, usaremos estas medidas para preguntar qué información sobre un estímulo viaja en las espigas.

Las sondas modernas registran cientos o miles de neuronas a la vez, y con ellas el problema ya no es solo describir cada tren, sino entender cómo varían juntos. Cuando dos neuronas cambian su tasa en la misma dirección de una repetición a otra, decimos que sus conteos están correlacionados, y esa correlación del "ruido" puede limitar o mejorar cuánta información lleva la población. La clase 04 del módulo 02 trata ese tema. Otra línea activa usa los procesos de Poisson inhomogéneos como pieza de modelos estadísticos más completos, los modelos lineales generalizados, en los que la tasa de cada neurona depende del estímulo, de su propia historia de espigas y de las espigas de sus vecinas. Jonathan Pillow y sus colaboradores mostraron en 2008 que estos modelos, ajustados a células de la retina, predicen sus respuestas espiga por espiga.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Poisson, *Recherches sur la probabilité des jugements* (1837), en Internet Archive](https://archive.org/details/recherchessurlap00pois) — el libro completo; la deducción de la distribución está en el capítulo III, §81, pp. 205–207 (francés).

**Gratuitos**

- [Gerstner et al., ](https://neuronaldynamics.epfl.ch/online/index.html)[*Neuronal Dynamics*](https://neuronaldynamics.epfl.ch/online/index.html) — capítulo 7 sobre variabilidad de los trenes de espigas y procesos de Poisson (inglés).
- [Neuromatch Academy: Computational Neuroscience](https://compneuro.neuromatch.io/) — el primer día analiza trenes de espigas reales con Python (inglés).

**Libro comercial opcional**

- [Dayan y Abbott, ](https://mitpressbookstore.mit.edu/book/9780262541855)[*Theoretical Neuroscience*](https://mitpressbookstore.mit.edu/book/9780262541855) — el capítulo 1 trata trenes de espigas, tasas de disparo y estadística de Poisson.
