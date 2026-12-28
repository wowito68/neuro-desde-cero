---
title: "05 · Codificación temporal"
layout: default
nav_order: 5
permalink: /codificacion/codificacion-temporal/
parent: "02 · Codificación neuronal"
---
# 05 · Codificación temporal: cuándo importa el momento de cada espiga

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** clases 01 a 04 de este módulo; el proceso de Poisson de la clase 03 del módulo 01.

**Herramientas:** calculadora; Python recomendado.

## Cómo leer esta clase

Las secciones 1 a 5 construyen un ejemplo en el que dos estímulos dan el mismo número de espigas y solo se distinguen por el momento en que ocurren, y comparan tres maneras de leerlos. Haz a mano la cuenta de la sección 4 antes de correr el código de la sección 6. La sección 7 presenta dos códigos temporales del cerebro. La sección 8 es una lectura de Rayleigh, de 1876, sobre cómo sabemos de dónde viene un sonido, un problema que su autor no pudo resolver con la intensidad y que se resolvió con el tiempo. Las secciones 9 a 12 estudian ese caso, el código temporal más preciso que se conoce, y terminan con la fiabilidad de las espigas y los códigos de orden. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Distinguir un código de tasa de un código temporal.
- Simular un tren de espigas con una tasa que cambia en el tiempo.
- Decodificar un estímulo con el conteo, con la latencia de la primera espiga y con el patrón en ventanas de tiempo.
- Medir con una prueba de desplazamiento aleatorio, llamada *jitter*, a qué escala de tiempo importa el momento de las espigas.
- Reconocer dos códigos temporales del cerebro: la latencia y la fase respecto a una oscilación.
- Leer la conferencia de Rayleigh de 1876 y explicar por qué la diferencia de intensidad entre los oídos no basta para los sonidos graves.
- Calcular la diferencia de tiempo entre los oídos con la fórmula de Woodworth.
- Medir la sincronía de fase de un tren de espigas con la fuerza vectorial.
- Construir una fila de detectores de coincidencias, como en el modelo de Jeffress, y ver cómo la población alcanza una precisión de microsegundos.

## 1. Intuición: contar no es lo único que se puede leer

Las clases anteriores leyeron el estímulo a partir del **número** de espigas en una ventana. Eso es un **código de tasa**. Pero un tren de espigas tiene más información que su conteo: cada espiga ocurre en un momento concreto. Si el estímulo cambia cuándo ocurren las espigas, y no cuántas, un código de tasa no lo puede ver.

Hay buenas razones para pensar que el cerebro usa el momento de las espigas. En la retina y en la corteza visual, la primera espiga después de un estímulo llega con una precisión de pocos milisegundos. Y un ser humano reconoce una imagen en unos 150 milisegundos, tiempo en el que cada neurona del camino solo puede disparar una o dos espigas: no hay tiempo para promediar una tasa.

El argumento del tiempo de reconocimiento, que Simon Thorpe y sus colaboradores desarrollaron en varios trabajos, se puede contar así. Entre la retina y las áreas de la corteza donde se reconoce un objeto hay unas diez etapas de procesamiento. Si el reconocimiento tarda unos 150 milisegundos, cada etapa dispone de unos 10 a 15 milisegundos. Una neurona que dispara a menos de 100 espigas por segundo emite, en ese tiempo, a lo sumo una espiga. Cada etapa tiene que decidir con la primera espiga de cada neurona, o con muy pocas. Eso no prueba que el cerebro use un código temporal en todos los casos, pero sí que el código de tasa, entendido como un promedio sobre muchas espigas de una misma neurona, no alcanza para explicar la rapidez de algunas tareas.

## 2. Una tasa que cambia en el tiempo

Para modelar el momento de las espigas, la tasa se vuelve una función del tiempo, r(t). Un tren de Poisson con tasa variable se simula con el método de **adelgazamiento**: se generan espigas candidatas a la tasa máxima y cada una se acepta con probabilidad r(t) entre la tasa máxima.

En el ejemplo de esta clase hay dos estímulos y una ventana de 200 ms:

- Estímulo A: 40 Hz en los primeros 100 ms y 10 Hz en los siguientes 100 ms.
- Estímulo B: al revés, 10 Hz y luego 40 Hz.

Los dos dan en promedio 4 + 1 = 5 espigas. Un decodificador de conteo no tiene nada que hacer aquí.

El método de adelgazamiento funciona por una propiedad de los procesos de Poisson: si a un proceso de Poisson de tasa constante se le quita cada evento con una probabilidad que depende solo del momento en que ocurre, lo que queda es otro proceso de Poisson, con una tasa igual a la original multiplicada por la probabilidad de conservarlo. Peter Lewis y Gerald Shedler lo propusieron en 1979 como método de simulación, y es el que se usa casi siempre para generar trenes de espigas con tasa variable. Solo exige conocer una cota de la tasa, aquí 40 Hz, y se vuelve lento si la cota es mucho mayor que la tasa típica, porque se descartan casi todas las candidatas.

## 3. Tres decodificadores

1. **Conteo:** decide A si hay más de 5 espigas y B si hay menos; con 5 exactas, echa una moneda. Acierta el 50 %.
2. **Latencia:** decide A si la primera espiga llega antes de un umbral τ. Usa una sola espiga.
3. **Dos ventanas:** cuenta las espigas de la primera mitad, n₁, y de la segunda, n₂, y decide A si n₁ > n₂. Con conteos de Poisson, comparar n₁ con n₂ es justo lo que hace la máxima verosimilitud de la clase 02, así que es el mejor decodificador posible con esta información.

La frontera entre los tres decodificadores es menos nítida de lo que parece. El de latencia pregunta si hubo al menos una espiga antes de τ; eso es lo mismo que contar las espigas de una ventana corta, de 0 a τ, y decidir A si el conteo no es cero. El de dos ventanas es un código de tasa con ventanas de 100 milisegundos. Lo que distingue un código temporal de uno de tasa no es si se cuentan espigas, sino el tamaño de las ventanas en las que se cuentan comparado con la escala en que cambia el estímulo. Por eso la pregunta útil no es si un código es temporal o de tasa, sino a qué escala de tiempo lleva información, que es la pregunta de la sección 5.

## 4. Ejemplo a mano: la mejor latencia

Si la tasa es constante e igual a r, la probabilidad de que la primera espiga llegue antes de τ es 1 − e^(−rτ). Para τ menor que 100 ms, esto vale 1 − e^(−40τ) con A y 1 − e^(−10τ) con B. La exactitud del decodificador de latencia es

$$
P(\text{acierto}) = \tfrac{1}{2}\left[\bigl(1 - e^{-40\tau}\bigr) + e^{-10\tau}\right] = \tfrac{1}{2} + \tfrac{1}{2}\left(e^{-10\tau} - e^{-40\tau}\right).
$$

Derivando e igualando a cero, el mejor umbral cumple e^(30τ) = 4, es decir τ = ln 4 / 30 ≈ 46 ms, y la exactitud es 0.5 + 0.5 (0.630 − 0.157) ≈ 0.74. Con una sola espiga, el cerebro ya sabe algo que el conteo completo no dice.

Para el decodificador de dos ventanas, n₁ y n₂ son conteos de Poisson con medias 4 y 1 bajo A. Sumando las probabilidades de todos los casos con n₁ > n₂, más la mitad de los empates, se obtiene 0.915.

Conviene comprobar las piezas de la cuenta de latencia. Con τ = 46 ms, la probabilidad de que haya al menos una espiga antes del umbral es 1 − e^(−40 · 0.046) ≈ 0.84 con el estímulo A, y la de que no haya ninguna es e^(−10 · 0.046) ≈ 0.63 con el estímulo B. La exactitud es el promedio de las dos, 0.74. El conteo total, en cambio, no ayuda nada: con los dos estímulos es de Poisson con media 5, y la probabilidad de exactamente 5 espigas, el caso en que el decodificador de conteo echa una moneda, es e^(−5) · 5⁵ / 5! ≈ 0.175.

## 5. ¿A qué escala de tiempo importa el momento?

Una prueba muy usada en datos reales consiste en mover cada espiga una cantidad aleatoria pequeña, con desviación σ, y ver cuánto empeora la decodificación. Si la exactitud no cambia con σ = 5 ms, entonces la precisión de milisegundos no se usa; si cae con σ = 20 ms, el patrón a esa escala sí lleva información. En nuestro ejemplo, el patrón vive en una escala de 100 ms, así que hace falta mover las espigas decenas de milisegundos para destruirlo.

La prueba tiene una sutileza. Mover las espigas al azar no solo borra la información de su momento preciso: también cambia un poco la tasa, porque algunas espigas salen de la ventana o pasan de una mitad a la otra. Para separar los dos efectos, los estudios con datos reales comparan la exactitud con la de trenes desplazados que conservan el conteo de cada ensayo, o desplazan las espigas solo dentro de intervalos fijos. Matthew Harrison y Stuart Geman describieron en 2009 una versión que mueve cada espiga dentro de su intervalo y conserva exactamente cuántas espigas caen en cada uno; si la exactitud no cambia, la información está en escalas más gruesas que el intervalo.

## 6. Ejemplo en Python sin dependencias

```python
import random

T = 0.2  # segundos

def tasa_a(t):
    return 40.0 if t < 0.1 else 10.0

def tasa_b(t):
    return 10.0 if t < 0.1 else 40.0

def tren(tasa, r_max=40.0):
    """Poisson con tasa variable, por adelgazamiento."""
    espigas, t = [], random.expovariate(r_max)
    while t < T:
        if random.random() < tasa(t) / r_max:
            espigas.append(t)
        t += random.expovariate(r_max)
    return espigas

def decide_conteo(espigas):
    n = len(espigas)
    if n == 5:
        return random.choice("AB")
    return "A" if n > 5 else "B"

def decide_latencia(espigas, umbral=0.046):
    if not espigas:
        return "B"
    return "A" if espigas[0] < umbral else "B"

def decide_ventanas(espigas):
    n1 = sum(1 for t in espigas if t < 0.1)
    n2 = len(espigas) - n1
    if n1 == n2:
        return random.choice("AB")
    return "A" if n1 > n2 else "B"

def con_jitter(espigas, sigma):
    return sorted(t + random.gauss(0, sigma) for t in espigas)

def exactitud(decisor, ensayos=5000, sigma=0.0):
    aciertos = 0
    for _ in range(ensayos):
        for etiqueta, tasa in (("A", tasa_a), ("B", tasa_b)):
            espigas = con_jitter(tren(tasa), sigma) if sigma else tren(tasa)
            aciertos += decisor(espigas) == etiqueta
    return aciertos / (2 * ensayos)

random.seed(7)
conteos_a = [len(tren(tasa_a)) for _ in range(5000)]
conteos_b = [len(tren(tasa_b)) for _ in range(5000)]
print("conteo medio:", round(sum(conteos_a) / 5000, 2), round(sum(conteos_b) / 5000, 2))
# conteo medio: 5.01 5.07

for nombre, decisor in [("conteo", decide_conteo), ("latencia", decide_latencia), ("dos ventanas", decide_ventanas)]:
    print(nombre, round(exactitud(decisor), 3))
# conteo 0.503
# latencia 0.737
# dos ventanas 0.914

for sigma in [0.0, 0.02, 0.05, 0.1]:
    print("jitter", sigma, round(exactitud(decide_ventanas, sigma=sigma), 3))
# jitter 0.0 0.917
# jitter 0.02 0.871
# jitter 0.05 0.788
# jitter 0.1 0.685
```

Las tres exactitudes coinciden con las calculadas a mano: 0.5, 0.74 y 0.915. Con el desplazamiento aleatorio, la exactitud baja poco con 20 ms y mucho con 100 ms, que es la escala del patrón.

## 7. Dos códigos temporales del cerebro

- **Latencia de la primera espiga.** En las neuronas táctiles de la yema de los dedos, el orden en que llegan las primeras espigas de muchas neuronas indica la dirección de la fuerza sobre un objeto antes de que haya tiempo de contar.
- **Fase respecto a una oscilación.** En el hipocampo de la rata, el ritmo theta oscila unas 8 veces por segundo. Una célula de lugar dispara cada vez más temprano en el ciclo a medida que el animal cruza su campo. Este fenómeno, la **precesión de fase**, hace que la fase de la espiga diga dónde está el animal dentro del campo, información que el conteo da con mucha menos precisión.

John O'Keefe y Michael Recce describieron la precesión de fase en 1993. Un ciclo de theta dura unos 125 milisegundos, y mientras la rata cruza el campo de una célula de lugar, en uno o dos segundos, la fase de sus espigas se adelanta casi un ciclo completo. La tasa de la célula sube y luego baja, así que la misma tasa corresponde a dos posiciones, una a la entrada del campo y otra a la salida; la fase las distingue, porque al entrar la célula dispara tarde en el ciclo y al salir, temprano. Los dos códigos se complementan: la tasa dice cerca de dónde está el animal, y la fase dice en qué parte del campo.

Los dos ejemplos trabajan en escalas de tiempo de milisegundos a decenas de milisegundos. El caso más extremo está en la audición, donde el cerebro compara tiempos de llegada con una precisión de microsegundos. Las secciones siguientes lo estudian, empezando por el problema tal como lo planteó un físico del siglo XIX.

## 8. Lectura: Rayleigh y la dirección del sonido

**Contexto.** John William Strutt, tercer barón Rayleigh, fue uno de los grandes físicos del siglo XIX: explicó por qué el cielo es azul, escribió un tratado sobre el sonido que todavía se consulta y recibió el premio Nobel de física en 1904 por el descubrimiento del argón. En abril de 1876 leyó ante la Musical Association de Londres una conferencia sobre una pregunta que parecía sencilla: cómo sabemos de dónde viene un sonido. El ojo tiene una lente que forma una imagen; el oído no tiene nada parecido. Rayleigh hizo experimentos al aire libre y cálculos sobre cómo una esfera del tamaño de una cabeza hace sombra al sonido, y llegó a una conclusión incómoda: los cálculos no explicaban lo que observaba. En la discusión que siguió a la conferencia, el médico W. H. Stone sugirió la pista que décadas después resolvería el problema.

> Las primeras pruebas que hice tenían por objeto determinar con qué exactitud se hace realmente este tipo de juicio. Se colocó a un observador con los ojos cerrados en medio de un prado, y varios ayudantes se movían a su alrededor y, hablando de vez en cuando, le pedían que señalara dónde estaban. Encontramos que, tras un poco de práctica, esto podía hacerse con considerable exactitud, sin que el error pasara de unos pocos grados, a partir de una sola palabra o incluso de una sola vocal. […]
>
> Debemos recordar que la cabeza humana apenas es un obstáculo suficientemente grande, en relación con la longitud de las ondas sonoras ordinarias, como para proyectar algo parecido a una sombra completa de sonido. […] Cuando la circunferencia de la esfera es solo la mitad de la longitud de onda, lo que se acerca más al caso de la cabeza, la intensidad en el polo anterior fue 29, en el posterior 26 y en la región ecuatorial 23, de modo que la diferencia entre 29 y 26 es solo del 10 por ciento, y difícilmente se supondría que basta para fundar en ella una distinción tan delicada. […]
>
> Probé el experimento que he descrito, pero con diapasones mucho más graves que los usados al principio, que daban solo 128 vibraciones por segundo en lugar de 256. […] Encontramos que no había gran dificultad para distinguir entre la derecha y la izquierda. […] Me veo obligado a dejar la cuestión en un estado bastante insatisfactorio, pues mis cálculos están muy lejos de explicar los hechos; de hecho, más bien le quitan fuerza a lo que hasta ahora se suponía que era la explicación. Hubo un momento en que casi me incliné a suponer que no distinguimos con los oídos en absoluto, sino de alguna otra manera misteriosa.
>
> — Lord Rayleigh, "Sobre nuestra percepción de la dirección de una fuente de sonido", conferencia del 3 de abril de 1876, *Proceedings of the Musical Association*, vol. 2, pp. 76–79 (traducción propia desde el inglés)

Y en la discusión, según el acta:

> Había además otro medio que posee el oído y que el ojo no tiene, porque habría una ligera diferencia en el tiempo en que el sonido llega a los dos oídos, ya que las ondas sonoras son mucho más lentas; de modo que una impresión quedaría ligeramente detrás de la otra.
>
> — W. H. Stone, en la discusión de la conferencia anterior, p. 80 (traducción propia desde el inglés)

**Preguntas guía.**

1. ¿Por qué el ojo puede formar una imagen y el oído no? Rayleigh lo explica con la relación entre el tamaño de la lente y la longitud de onda. Haz la cuenta para una voz, con ondas de unos 2.5 metros.
2. Con 128 vibraciones por segundo y una velocidad del sonido de 343 m/s, ¿cuál es la longitud de onda? Compárala con una cabeza de 15 cm de diámetro.
3. ¿Por qué el resultado con diapasones graves le parece a Rayleigh tan desconcertante?
4. La sugerencia de Stone habla de tiempo, no de intensidad. ¿De qué orden es la diferencia de tiempo entre los dos oídos para un sonido que viene de un lado?
5. Si el cerebro usa esa diferencia, ¿con qué precisión tienen que marcar el tiempo las neuronas? Compáralo con la duración de una espiga, de alrededor de un milisegundo.

**Comentario.** El problema de Rayleigh es un problema de codificación. Para sonidos graves, la cabeza es pequeña frente a la longitud de onda, y la diferencia de intensidad entre los dos oídos es casi nula. Su propio cálculo daba un 10 % para una esfera cuya circunferencia es la mitad de la longitud de onda, y apenas un 1 % para la cuarta parte. Con un diapasón de 128 vibraciones por segundo, la longitud de onda es de 2.7 metros y la circunferencia de una cabeza de 15 cm es menos de una quinta parte de eso. Si el único dato fuera la intensidad, la dirección de un sonido grave sería casi imposible de juzgar. Y sin embargo se juzga sin dificultad.

La salida estaba en la observación de Stone. El sonido viaja a unos 343 m/s, y un sonido que viene de un lado llega al oído más lejano unas dos tercias partes de milisegundo después que al más cercano. Rayleigh mismo volvió al problema treinta años después y, en un trabajo de 1907, mostró con experimentos que para los tonos graves lo que usamos es la diferencia de fase entre los dos oídos, y que la diferencia de intensidad solo pesa en los agudos. Es la llamada teoría dúplex, que sigue siendo la base de la audición espacial.

Lo notable, para esta clase, es la escala de tiempo. La pregunta 5 tiene una respuesta asombrosa: una persona distingue diferencias de unos 10 microsegundos entre los dos oídos, cien veces menos que la duración de una espiga. Ningún código de tasa podría hacer eso. El sistema auditivo es el ejemplo más claro de un código temporal en el cerebro, y las secciones siguientes muestran cómo funciona.

## 9. Microsegundos: la diferencia de tiempo entre los oídos

Si la cabeza es una esfera de radio a y el sonido viene de un ángulo θ respecto al frente, el sonido recorre un camino extra hasta el oído lejano: una parte en línea recta y otra rodeando la cabeza. La aproximación clásica, de Robert Woodworth, da una diferencia de tiempo

$$
\Delta t = \frac{a}{c}\,\bigl(\theta + \sin\theta\bigr),
$$

donde c es la velocidad del sonido. Con a = 8.75 cm y c = 343 m/s, la diferencia es 0 para un sonido de frente, 89 microsegundos a 10°, 261 a 30°, 488 a 60° y 656 a 90°, el máximo. Un grado cerca del frente cambia la diferencia en unos 9 microsegundos. Como las personas distinguen diferencias de unos 10 microsegundos, el resultado coincide con lo que Rayleigh observó en el prado: un error de pocos grados.

La diferencia de tiempo tiene un límite que también señaló Rayleigh. Para un tono puro, el oído no compara el momento de llegada de un frente aislado, sino la fase de una onda que se repite. Si el periodo del tono es menor que el doble de la diferencia máxima, una misma diferencia de fase corresponde a dos direcciones distintas, y la pista se vuelve ambigua. Con 656 microsegundos de máximo, eso ocurre por encima de unos 760 Hz, y en la práctica las personas dejan de usar la fase de los tonos puros por encima de unos 1,300 a 1,500 Hz. Para los agudos queda la diferencia de intensidad, que ahí sí es grande porque la cabeza ya proyecta una sombra. Esta división del trabajo entre graves y agudos es la teoría dúplex.

## 10. Sincronía de fase

Para que el cerebro compare fases, las neuronas tienen que disparar en momentos ligados a la fase del sonido. Lo hacen: las fibras del nervio auditivo que responden a un tono grave tienden a disparar siempre en la misma parte del ciclo de la onda, aunque no en cada ciclo. A esto se le llama **sincronía de fase** o enganche de fase. Una fibra puede disparar a 200 espigas por segundo ante un tono de 500 Hz, una espiga cada dos o tres ciclos en promedio, pero casi siempre cerca del mismo punto del ciclo.

La sincronía se mide con la **fuerza vectorial**, propuesta por Jay Goldberg y Paul Brown en 1969. A cada espiga se le asigna la fase φ del tono en el momento en que ocurre, se representa como una flecha de largo 1 en esa dirección y se calcula el largo de la flecha promedio:

$$
R = \frac{1}{n}\left\lvert \sum_{k=1}^{n} e^{i\varphi_k} \right\rvert.
$$

Si todas las espigas caen en la misma fase, R = 1. Si caen al azar a lo largo del ciclo, las flechas se cancelan y R se acerca a 0. En el nervio auditivo del gato, la fuerza vectorial llega a 0.8 o 0.9 para tonos de unos cientos de hercios, baja con la frecuencia y se pierde casi por completo por encima de unos 4 a 5 kHz, porque la membrana y las sinapsis no pueden seguir oscilaciones tan rápidas. En el código de la sección 11, un tren simulado de 370 espigas en dos segundos, con una tasa que sigue la fase de un tono de 500 Hz, tiene una fuerza vectorial de 0.70.

Ninguna fibra dispara en todos los ciclos de un tono de 1,000 Hz, porque eso exigiría mil espigas por segundo. Ernest Wever y Charles Bray propusieron en 1930 el **principio de las andanadas**: varias fibras se reparten los ciclos, cada una dispara en algunos, y entre todas marcan cada ciclo. La población lleva una precisión temporal que ninguna neurona sola tiene, el mismo principio de promediar que vimos en la clase 04, ahora aplicado al tiempo.

## 11. Detectores de coincidencias: el modelo de Jeffress

En 1948 el psicólogo Lloyd Jeffress propuso cómo podría el cerebro leer las diferencias de tiempo. Imaginó una fila de neuronas que reciben una entrada de cada oído. Las fibras de los dos lados llegan a la fila desde extremos opuestos, de modo que cada neurona recibe las dos señales con un retraso distinto, y cada neurona solo dispara cuando las dos entradas llegan casi a la vez: es un **detector de coincidencias**. La neurona cuyo retraso interno compensa exactamente la diferencia entre los oídos es la que más dispara. Así una diferencia de tiempo se convierte en un lugar dentro de la fila: un código temporal se transforma en un código de posición.

Medio siglo después, Catherine Carr y Masakazu Konishi encontraron en 1990, en el núcleo laminar de la lechuza común, axones que funcionan como líneas de retraso y neuronas que detectan coincidencias, casi exactamente como había imaginado Jeffress. En los mamíferos la historia es más complicada: en el gerbo, Antje Brand, David McAlpine y sus colaboradores mostraron en 2002 que la inhibición precisa también ajusta el retraso, y las neuronas de un lado del cerebro parecen codificar la dirección con su tasa más que con su posición en una fila.

El código siguiente, independiente del de la sección 6, calcula las diferencias de tiempo de Woodworth, mide la fuerza vectorial de un tren sincronizado y construye una fila de detectores de coincidencias. Cada detector cuenta cuántas espigas del oído derecho caen a menos de 100 microsegundos de una espiga del izquierdo desplazada por su retraso, y la estimación es el retraso del detector que más cuenta.

```python
import math
import random

C = 343.0      # velocidad del sonido, m/s
A = 0.0875     # radio de la cabeza, m

def itd(grados):
    """Diferencia de tiempo entre oídos, fórmula de Woodworth."""
    t = math.radians(grados)
    return A / C * (t + math.sin(t))

for g in (0, 10, 30, 60, 90):
    print(g, round(itd(g) * 1e6))
# 0 0
# 10 89
# 30 261
# 60 488
# 90 656   (microsegundos)

def tren_sincronizado(f, dur, tasa, kappa, retraso=0.0):
    """Espigas de Poisson cuya tasa sigue la fase de un tono de f Hz."""
    norma = sum(math.exp(kappa * math.cos(2 * math.pi * k / 1000)) for k in range(1000)) / 1000
    espigas, t, r_max = [], 0.0, tasa * math.exp(kappa) / norma
    while True:
        t += random.expovariate(r_max)
        if t > dur:
            return espigas
        r = tasa * math.exp(kappa * math.cos(2 * math.pi * f * (t - retraso))) / norma
        if random.random() < r / r_max:
            espigas.append(t)

def fuerza_vectorial(espigas, f):
    c = sum(math.cos(2 * math.pi * f * t) for t in espigas)
    s = sum(math.sin(2 * math.pi * f * t) for t in espigas)
    return math.hypot(c, s) / len(espigas)

random.seed(3)
F = 500.0
izq = tren_sincronizado(F, 2.0, 200, 2.0)
print(len(izq), round(fuerza_vectorial(izq, F), 2))
# 370 0.7

def jeffress(izq, der, retrasos, ventana=100e-6):
    """Cuenta coincidencias entre izq retrasada y der, para cada retraso."""
    cuentas = []
    for d in retrasos:
        j, n = 0, 0
        for t in izq:
            t2 = t + d
            while j < len(der) and der[j] < t2 - ventana:
                j += 1
            k = j
            while k < len(der) and der[k] <= t2 + ventana:
                n += 1
                k += 1
        cuentas.append(n)
    return cuentas

verdad = itd(30)
retrasos = [k * 10e-6 for k in range(-80, 81)]
for fibras in (1, 10, 100):
    errores = []
    for ensayo in range(20):
        total = [0] * len(retrasos)
        for _ in range(fibras):
            izq = tren_sincronizado(F, 0.2, 200, 4.0)
            der = tren_sincronizado(F, 0.2, 200, 4.0, retraso=verdad)
            for i, n in enumerate(jeffress(izq, der, retrasos)):
                total[i] += n
        mejor = retrasos[total.index(max(total))]
        errores.append(abs(mejor - verdad) * 1e6)
    errores.sort()
    print(fibras, round(verdad * 1e6), round(errores[10]), round(errores[17]))
# 1 261 79 151
# 10 261 29 79
# 100 261 21 41   (fibras, ITD real, error mediano y error en 18 de 20 ensayos, en µs)
```

Con una sola pareja de fibras durante 200 milisegundos, el error mediano al estimar una diferencia de 261 microsegundos es de unos 80 microsegundos, y en 18 de 20 ensayos no pasa de 150. Con 10 parejas baja a 29, y con 100 parejas a unos 20, cerca de la resolución de 10 microsegundos de la fila de detectores. Ninguna fibra marca el tiempo con precisión de microsegundos: en la simulación, cada espiga se dispersa unos 170 microsegundos alrededor de su fase preferida. La precisión aparece al combinar muchas espigas de muchas fibras, como en la sección 10.

## 12. La fiabilidad de una espiga y el orden de llegada

Una objeción frecuente a los códigos temporales es que las neuronas son demasiado ruidosas para marcar el tiempo con precisión. Zachary Mainen y Terrence Sejnowski la pusieron a prueba en 1995 con neuronas de la corteza de la rata. Cuando inyectaban una corriente constante, la primera espiga ocurría casi en el mismo momento en cada ensayo, pero las siguientes se dispersaban cada vez más. Cuando inyectaban una corriente que fluctuaba como ruido, pero era la misma en cada ensayo, las espigas se repetían con precisión de alrededor de un milisegundo a lo largo de todo el estímulo. Las neuronas no son relojes ruidosos: son muy fiables cuando la entrada cambia rápido, y pierden precisión cuando la entrada es constante. La variabilidad de la clase 04 depende, en parte, de lo que se le da a la neurona.

La sección 7 mencionó un segundo código temporal que no necesita ningún reloj: el **orden** en que disparan las neuronas de una población. Simon Thorpe y sus colaboradores propusieron que, en el reconocimiento visual rápido, basta con saber qué neuronas disparan primero. Con 10 neuronas que disparan una vez cada una, hay 10! = 3,628,800 órdenes posibles, unos 21.8 bits, y el orden se lee aunque todas las latencias se adelanten o se retrasen juntas, por ejemplo con el contraste de la imagen. Roland Johansson e Ingvars Birznieks mostraron en 2004 que el orden de las primeras espigas de las neuronas táctiles de la yema de los dedos ya indica la dirección de una fuerza, mucho antes de que haya tiempo de contar espigas.

Rayleigh terminó su conferencia de 1876 suponiendo que la dirección de un sonido dependía de "indicaciones muy pequeñas que, desde un punto de vista a priori, se considerarían del todo insuficientes". Tenía razón, solo que esas indicaciones no estaban en la intensidad, sino en el tiempo, y el sistema nervioso las aprovecha con una precisión que nadie habría esperado de unas células cuya espiga dura un milisegundo.

## 13. Ejercicios
1. Con el estímulo A, ¿cuál es la probabilidad de que no haya ninguna espiga en toda la ventana? Usa que la media total es 5.
2. Repite el cálculo de la exactitud de latencia con τ = 20 ms. ¿Es mejor o peor que con 46 ms?
3. ¿Por qué el decodificador de dos ventanas supera al de latencia, si los dos usan el momento de las espigas?
4. Cambia el código para que el estímulo A tenga 25 Hz y 15 Hz, y el B 15 Hz y 25 Hz. ¿Qué pasa con la exactitud de los tres decodificadores?
5. En un experimento real, la exactitud de un decodificador no cambia al mover las espigas 5 ms, pero cae a la mitad del camino hacia el azar al moverlas 15 ms. ¿Qué concluyes sobre la escala de tiempo del código?
6. Explica por qué la precesión de fase es un código temporal y no un código de tasa.
7. Con la fórmula de Woodworth y a = 8.75 cm, ¿cuál es la diferencia de tiempo entre los oídos para un sonido a 45°?
8. Un gato tiene una cabeza de unos 4 cm de radio. ¿Cuál es su diferencia máxima de tiempo entre los oídos? ¿Por encima de qué frecuencia se vuelve ambigua la fase de un tono puro?
9. Una neurona dispara la mitad de sus espigas exactamente en la fase 0 del tono y la otra mitad exactamente en la fase opuesta. ¿Cuál es su fuerza vectorial? ¿Significa eso que no está sincronizada con el tono?
10. Cinco neuronas disparan una vez cada una. ¿Cuántos bits puede llevar, como máximo, el orden en que disparan? ¿Qué ventaja tiene leer el orden en lugar de las latencias exactas?

## 14. Respuestas razonadas
1. El conteo total es Poisson con media 5, así que P(0) = e^(−5) ≈ 0.0067: menos del 1 % de los ensayos.
2. Con τ = 0.02, e^(−0.2) ≈ 0.819 y e^(−0.8) ≈ 0.449, así que la exactitud es 0.5 + 0.5 (0.819 − 0.449) ≈ 0.685. Es peor: con un umbral tan corto, muchos ensayos de A todavía no han tenido su primera espiga.
3. El decodificador de latencia solo mira la primera espiga y tira las demás. El de dos ventanas usa todas las espigas, y cada una aporta un poco de evidencia sobre en qué mitad la tasa era alta.
4. El conteo sigue en 50 %, porque las medias totales siguen siendo iguales. Los otros dos bajan mucho, a cerca de 0.59 la latencia y 0.67 las dos ventanas, porque la diferencia de tasas entre las dos mitades es menor y el ruido de Poisson pesa más. Si cambias la tasa máxima del adelgazamiento a 25 Hz, la simulación es más rápida y da lo mismo.
5. La información vive en una escala de unos 10 a 15 ms: el patrón no necesita precisión de 5 ms, pero se destruye cuando se mezclan las espigas dentro de unos 15 ms.
6. La célula puede disparar el mismo número de espigas en cada ciclo de theta mientras el animal cruza su campo. Lo que cambia es la fase del ciclo en la que dispara. Un decodificador que solo cuente espigas no ve ese cambio.
7. θ = 45° = 0.785 radianes y sen 45° ≈ 0.707, así que Δt = 0.0875 / 343 · (0.785 + 0.707) ≈ 0.000255 · 1.492 ≈ 381 microsegundos.
8. A 90°, Δt = 0.04 / 343 · (1.571 + 1) ≈ 300 microsegundos. La fase se vuelve ambigua cuando el periodo es menor que el doble de esa diferencia, es decir, por encima de 1 / (2 · 0.0003) ≈ 1,670 Hz. Una cabeza más chica da diferencias menores, que son más difíciles de detectar, pero la pista de fase sirve hasta frecuencias más altas.
9. Las flechas de las dos mitades apuntan en direcciones opuestas y se cancelan, así que R = 0. Pero la neurona está perfectamente sincronizada: solo dispara en dos fases precisas de cada ciclo. La fuerza vectorial mide la sincronía con un solo pico por ciclo; para patrones con dos picos habría que calcularla con el doble de la frecuencia. Es un buen recordatorio de que una medida resume, y lo que no captura no es necesariamente ruido.
10. Hay 5! = 120 órdenes posibles, así que como máximo log₂ 120 ≈ 6.9 bits. Leer el orden no requiere saber cuándo empezó el estímulo ni medir tiempos absolutos, y no cambia si todas las latencias se adelantan o se retrasan juntas, por ejemplo cuando el contraste de una imagen sube o baja.

## 15. Conexión con la investigación
La discusión entre códigos de tasa y códigos temporales es antigua y sigue abierta, y hoy se piensa más en términos de escalas de tiempo que de una dicotomía. Thorpe, Fize y Marlot mostraron en 1996 la rapidez del reconocimiento visual que obliga a usar pocas espigas. Johansson y Birznieks mostraron en 2004 que la latencia de las primeras espigas en las neuronas táctiles basta para leer la dirección de una fuerza. O'Keefe y Recce describieron la precesión de fase en el hipocampo en 1993. La prueba del desplazamiento aleatorio es estándar para decidir en qué escala de tiempo lleva información un tren de espigas, y se usa junto con las medidas de información de la clase 03.

El sistema auditivo sigue siendo el laboratorio más claro para los códigos temporales. En los últimos años se ha discutido si los mamíferos usan líneas de retraso como las de la lechuza o un código de dos canales, en el que la tasa de las neuronas de cada lado del tronco cerebral indica la dirección. Los implantes cocleares añaden una pregunta práctica: la mayoría transmite la envolvente del sonido pero no su estructura fina en el tiempo, y las personas que los usan localizan mal los sonidos y entienden peor el habla en ambientes ruidosos. Diseñar estimulaciones que recuperen la información temporal es un problema abierto de ingeniería que depende de entender el código del que trató esta clase.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Rayleigh, "On our perception of the direction of a source of sound", 1876, en Zenodo](https://zenodo.org/records/1856627) — facsímil de la conferencia completa, con la discusión en la que Stone sugiere la diferencia de tiempo (inglés).

**Gratuitos**

- [Gerstner, Kistler, Naud y Paninski, *Neuronal Dynamics*, en línea](https://neuronaldynamics.epfl.ch/online/index.html) — el capítulo 7 compara códigos de tasa y códigos temporales, con la latencia y la fase (inglés).

**Libros comerciales opcionales**

- Rieke, Warland, de Ruyter van Steveninck y Bialek, *Spikes: Exploring the Neural Code* — la referencia clásica sobre la información que lleva el momento de cada espiga (inglés).
- Dayan y Abbott, *Theoretical Neuroscience* — el capítulo 1 trata los trenes de espigas con tasa variable (inglés).
