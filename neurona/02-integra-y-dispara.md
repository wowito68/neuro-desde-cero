---
title: "02 · Integra y dispara con fuga"
layout: default
nav_order: 2
permalink: /neurona/integra-y-dispara/
parent: "01 · La neurona como sistema dinámico"
---
# 02 · Integra y dispara con fuga

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 6 y la segunda la lectura y las secciones 8 a 11.

**Requisitos previos:** clase 01; logaritmo natural.

**Herramientas:** papel y calculadora; Python opcional.

## Cómo leer esta clase

Las secciones 1 a 6 convierten la membrana pasiva de la clase anterior en una neurona que dispara, con una sola regla añadida, y deducen su curva frecuencia–corriente. Haz a mano la tabla de la sección 4 antes de correr el código. La sección 7 es una lectura de Keith Lucas, de 1909, con el experimento que estableció que las fibras excitables responden "todo o nada", la idea que justifica el modelo entero. Las secciones 8 a 11 exploran el modelo con más detalle: cómo se comporta la curva cerca y lejos de la reobase, cómo una población de unidades todo o nada produce una respuesta graduada, qué hace el ruido con el umbral y qué variantes del modelo se usan hoy. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Describir el potencial de acción como un evento todo o nada.
- Añadir un umbral y un reinicio a la membrana pasiva para obtener el modelo de integra y dispara con fuga.
- Calcular la corriente mínima que hace disparar a la neurona.
- Deducir la frecuencia de disparo para una corriente constante y construir la curva frecuencia–corriente.
- Simular el modelo y explicar por qué la simulación y la fórmula difieren un poco.
- Leer el experimento de Lucas sobre el "todo o nada" y relacionarlo con el modelo.
- Aproximar la curva f–I cerca de la reobase y lejos de ella.
- Explicar cómo una población de neuronas con umbrales distintos codifica la intensidad.
- Añadir ruido al modelo y describir cómo cambia la curva f–I.
- Nombrar las variantes más usadas del modelo y lo que añade cada una.

## 1. Intuición biológica: espigas todo o nada

Si inyectas suficiente corriente en una neurona real, su voltaje no se queda en un equilibrio: cuando pasa de cierto valor, alrededor de −50 mV en muchas neuronas, se dispara un **potencial de acción**. El voltaje sube hasta unos +30 mV en menos de un milisegundo y regresa casi igual de rápido. A ese evento se le llama también **espiga** (*spike*).

Las espigas de una misma neurona tienen casi siempre la misma forma. Lo que cambia con el estímulo es **cuántas** hay y **cuándo** ocurren. Esa observación justifica un atajo: no modelar la forma de la espiga, solo el momento en que sucede.

La propiedad de responder completo o no responder se llama ley del **todo o nada**. La analogía clásica es la de un arma de fuego: apretar el gatillo un poco más fuerte no hace que la bala salga más rápido; o se alcanza la presión que dispara, o no pasa nada. La sección 7 presenta el experimento que la estableció para el músculo, y la clase 04 explica de dónde viene, en los canales de sodio que se abren en cadena una vez que el voltaje cruza el umbral. Por ahora basta con aceptarla como un hecho y aprovecharla.

## 2. El modelo de integra y dispara con fuga

El modelo LIF (*leaky integrate-and-fire*) toma la membrana pasiva de la clase 01 y le añade una regla:

$$
\tau\,\frac{dV}{dt} = -(V - E_L) + R\,I
$$

```text
si V ≥ V_umbral:
    registrar una espiga en ese instante
    V ← V_reinicio
```

- **Integra:** la membrana acumula la corriente que recibe.
- **Fuga:** sin corriente, el voltaje regresa a E_L.
- **Dispara:** al cruzar el umbral se registra una espiga y el voltaje se reinicia.

Usaremos los parámetros de la clase 01 (E_L = −70 mV, R = 10 MΩ, τ = 10 ms) con V_umbral = −50 mV y V_reinicio = −70 mV.

Es un modelo **híbrido**: una ecuación diferencial continua más una regla discreta. La regla es una simplificación enorme, pero captura lo esencial del código neuronal y es tan barata de simular que permite redes de millones de neuronas.

Conviene ser claros sobre lo que se pierde. Durante una espiga real el voltaje sube a +30 mV y baja de nuevo en uno o dos milisegundos, y en ese tiempo la neurona no integra entradas como antes. El modelo reemplaza todo ese episodio por un salto instantáneo al reinicio. También pierde el hecho de que el umbral real no es un número fijo: depende de qué tan rápido sube el voltaje y de la historia reciente de la neurona. A cambio, el modelo tiene solo cinco parámetros, todos medibles, y una fórmula exacta para su frecuencia, que es lo que permite entenderlo por completo antes de complicarlo.

## 3. La corriente mínima para disparar

Con corriente constante, sin umbral, el voltaje se acercaría a V∞ = E_L + R·I. La neurona dispara solo si ese equilibrio queda **por encima** del umbral:

$$
E_L + R\,I > V_{\text{umbral}} \iff I > \frac{V_{\text{umbral}} - E_L}{R} = \frac{20\ \text{mV}}{10\ \text{M}\Omega} = 2\ \text{nA}
$$

Ese valor, 2 nA, se llama **reobase**. Con I = 1.5 nA la membrana se queda en −55 mV y nunca dispara. Con exactamente 2 nA tampoco: el voltaje se acerca al umbral para siempre sin alcanzarlo.

## 4. ¿Cada cuánto dispara?

Por encima de la reobase, después de cada espiga el voltaje parte de −70 mV y sigue la misma curva de la clase 01 hasta alcanzar el umbral. Si V_reinicio = E_L, buscamos el tiempo T en que:

$$
E_L + R\,I\left(1 - e^{-T/\tau}\right) = V_{\text{umbral}}
$$

Despejando:

$$
T = \tau\,\ln\!\left(\frac{R\,I}{R\,I - (V_{\text{umbral}} - E_L)}\right)
$$

La frecuencia de disparo es f = 1 / T. Con T en milisegundos, f = 1000 / T espigas por segundo (Hz).

<table header-row="true">
<tr>
<td>I (nA)</td>
<td>R·I (mV)</td>
<td>T (ms)</td>
<td>f (Hz)</td>
</tr>
<tr>
<td>2.5</td>
<td>25</td>
<td>10 · ln 5 ≈ 16.09</td>
<td>62.1</td>
</tr>
<tr>
<td>3.0</td>
<td>30</td>
<td>10 · ln 3 ≈ 10.99</td>
<td>91.0</td>
</tr>
<tr>
<td>4.0</td>
<td>40</td>
<td>10 · ln 2 ≈ 6.93</td>
<td>144.3</td>
</tr>
</table>

La gráfica de f contra I es la **curva frecuencia–corriente** (curva f–I). En este modelo vale cero hasta la reobase y luego crece de golpe: es una función continua, pero con pendiente infinita justo en la reobase. Muchas neuronas corticales reales tienen curvas f–I de este tipo; otras empiezan a disparar directamente con una frecuencia distinta de cero, y esa diferencia, que estudiaremos con los planos de fase, tiene nombre: excitabilidad de tipo I y de tipo II.

La distinción la hizo Alan Hodgkin en 1948, registrando axones de cangrejo uno por uno. Algunos podían disparar a frecuencias muy bajas, de unos pocos hercios, si la corriente estaba apenas por encima del umbral; otros, en cuanto disparaban, lo hacían ya a 50 o 75 Hz, y no había manera de hacerlos disparar más despacio. Hodgkin los llamó axones de clase 1 y de clase 2, y añadió una tercera clase que solo disparaba una espiga al principio del estímulo. El modelo de integra y dispara es de tipo I, y la sección 8 muestra con qué rapidez sube su curva cerca de la reobase.

## 5. Período refractario

Tal como está, la frecuencia del modelo crece sin límite al aumentar la corriente. Una neurona real no puede disparar de nuevo inmediatamente después de una espiga: hay un **período refractario** de uno a varios milisegundos. La forma más simple de incluirlo es mantener V fijo en el reinicio durante un tiempo t_ref después de cada espiga. Entonces:

$$
f = \frac{1}{t_{\text{ref}} + T}
$$

y la frecuencia nunca supera 1 / t_ref.

El período refractario real tiene dos partes. Durante el período **absoluto**, de uno o dos milisegundos después de la espiga, ninguna corriente, por grande que sea, produce otra espiga, porque los canales de sodio que la causaron están todavía inactivados. Durante el período **relativo**, de varios milisegundos más, sí se puede producir otra espiga, pero hace falta más corriente de lo normal. El modelo con t_ref solo representa la parte absoluta. La parte relativa se puede imitar haciendo que el umbral suba después de cada espiga y vuelva poco a poco a su valor, un truco que se usa en varios modelos de la sección 11.

## 6. Ejemplo en Python sin dependencias

```python
import math

E_L, R, tau = -70.0, 10.0, 10.0   # mV, MΩ, ms
V_umbral, V_reinicio = -50.0, -70.0
dt, T = 0.1, 1000.0               # ms

def simular(I):
    V = E_L
    espigas = []
    for paso in range(1, int(round(T / dt)) + 1):
        V = V + dt * (-(V - E_L) + R * I) / tau
        if V >= V_umbral:
            espigas.append(round(paso * dt, 1))
            V = V_reinicio
    return espigas

def frecuencia_teorica(I):
    if R * I <= V_umbral - E_L:
        return 0.0
    periodo = tau * math.log(R * I / (R * I - (V_umbral - E_L)))
    return 1000 / periodo

for I in (1.5, 2.0, 2.5, 3.0, 4.0):
    espigas = simular(I)
    print(f"I={I} nA  simulada={len(espigas):3d} Hz  teórica={frecuencia_teorica(I):6.1f} Hz")
# I=1.5 nA  simulada=  0 Hz  teórica=   0.0 Hz
# I=2.0 nA  simulada=  0 Hz  teórica=   0.0 Hz
# I=2.5 nA  simulada= 62 Hz  teórica=  62.1 Hz
# I=3.0 nA  simulada= 90 Hz  teórica=  91.0 Hz
# I=4.0 nA  simulada=144 Hz  teórica= 144.3 Hz

print(simular(3.0)[:3])  # [11.0, 22.0, 33.0]
```

Como simulamos 1000 ms, el número de espigas es la frecuencia en Hz. La simulación da 90 espigas con 3 nA y no 91 por dos razones: el método de Euler aproxima la curva, y el umbral solo se revisa cada 0.1 ms, así que cada espiga se detecta en el primer paso después del cruce. Con 3 nA el intervalo simulado es 11.0 ms en lugar de 10.99. Con un dt más pequeño la diferencia se reduce.

## 7. Lectura: Keith Lucas y el "todo o nada"

**Contexto.** La idea de que una célula excitable responde completa o no responde se le ocurrió primero a Henry Bowditch en 1871, estudiando el corazón de la rana: un golpe eléctrico producía un latido entero o ninguno, sin término medio. Pero el músculo de las patas parecía contradecirla, porque se contrae más o menos según la fuerza del estímulo. Keith Lucas, un fisiólogo de Cambridge que también diseñaba sus propios instrumentos, resolvió la contradicción con un experimento elegante: buscó un músculo de la rana, el "cutaneus dorsi", que recibe solo ocho o nueve fibras nerviosas, y midió cómo crecía su contracción al aumentar poco a poco el estímulo. En 1909 publicó el resultado. Lucas murió en 1916, a los 37 años, en un accidente de avión durante la Primera Guerra Mundial, y su alumno Edgar Adrian llevó la idea del todo o nada a las fibras nerviosas, como verás en la clase 03.

> En un trabajo publicado en 1905 mostré que la contracción de un músculo estriado de rana excitado directamente no aumenta de manera continua desde cero hasta su máximo cuando aumenta la corriente excitadora. La contracción aumenta en escalones bruscos, a los que un aumento mayor de la corriente añade poco o nada, hasta que se alcanza un nuevo escalón. Como el número de escalones nunca resultó mayor que el número de fibras que componen el músculo, saqué la conclusión de que cada escalón representaba la adición de una fibra nueva, o de un grupo de fibras, a las que ya estaban excitadas. Y como la altura de cada escalón aumentaba muy poco o nada al aumentar la corriente excitadora, se seguía que en cada fibra la contracción producida por la excitación eléctrica debe ser siempre máxima, o casi. En un músculo excitado directamente, entonces, la gradación de la contracción se obtiene casi por completo por la adición sucesiva de más y más fibras a las excitadas, y el hecho de que tal gradación sea posible depende de una diferencia en la intensidad de corriente necesaria para excitar fibras distintas.
>
> […]
>
> El pequeño número de fibras nerviosas motoras, de 8 a 9, que inervan el músculo "cutaneus dorsi" de la rana ofrece la oportunidad de investigar si es posible, graduando el estímulo aplicado a una fibra nerviosa, obtener contracciones graduadas de las fibras musculares que cada fibra nerviosa inerva. Se encuentra que, cuando se envía al nervio de ese músculo una serie de estímulos de intensidad creciente, la contracción del músculo aumenta en unos pocos escalones definidos. Una vez alcanzado un escalón, un aumento mayor del estímulo no produce ningún aumento de la contracción hasta que se alcanza un nuevo escalón.
>
> Presumiblemente, cada escalón en el aumento de la contracción significa que otra fibra nerviosa, o un grupo de fibras nerviosas de igual excitabilidad, ha sido excitada, y que las fibras musculares a las que llega han contraído en consecuencia. Se sigue que en cada fibra muscular la contracción es siempre máxima, sea cual sea la intensidad del estímulo que excita a la fibra nerviosa. […] La contracción "submáxima" de un músculo esquelético es la contracción máxima de menos que todas sus fibras.
>
> — Keith Lucas, "The 'all or none' contraction of the amphibian skeletal muscle fibre", *Journal of Physiology* 38 (1909), pp. 113 y 132–133 (traducción propia desde el inglés)

**Preguntas guía.**

1. ¿Por qué el argumento de Lucas necesita un músculo con pocas fibras nerviosas? ¿Qué habría visto con un músculo que recibe cientos?
2. Lucas deduce que cada fibra responde al máximo a partir de que el número de escalones no supera al de fibras. ¿Qué otra explicación de los escalones habría que descartar?
3. ¿Qué parte del modelo de integra y dispara corresponde a la "diferencia en la intensidad de corriente necesaria para excitar fibras distintas"?
4. La última frase dice que la contracción "submáxima" del músculo es la contracción máxima de menos fibras. ¿Cómo se diría lo mismo de una población de neuronas que reciben la misma corriente?
5. En la página 132, que no está en el fragmento, Lucas advierte que sus experimentos no deciden si el impulso nervioso mismo es todo o nada. ¿Por qué no basta con ver que el músculo responde al máximo?

**Comentario.** El experimento de Lucas es el fundamento empírico del atajo de la sección 1. Si cada unidad responde completa o no responde, entonces lo único que importa de ella es si respondió y cuándo, y se puede olvidar la forma de la respuesta. El modelo de integra y dispara toma esa idea literalmente: la espiga no tiene forma, es solo un instante en una lista. Lucas mostró algo más, que la sección 9 desarrolla: una respuesta graduada puede construirse con unidades todo o nada, siempre que tengan umbrales distintos. El músculo entero se contrae más cuanto más fuerte es el estímulo, no porque cada fibra se contraiga más, sino porque se suman más fibras. Hoy a esto se le llama **reclutamiento**, y es una de las dos maneras en que el sistema nervioso codifica la intensidad.

La otra manera es la frecuencia, y es la que describe la curva f–I de la sección 4. Lucas no podía verla con un solo estímulo por ensayo: cada golpe eléctrico producía una sola contracción. Su alumno Adrian, con amplificadores que Lucas no alcanzó a usar, registró en la década de 1920 fibras nerviosas sensoriales individuales y encontró que un estímulo más fuerte no produce espigas más grandes sino más frecuentes. Reclutamiento y frecuencia son, en el lenguaje de este curso, un código de población y un código de tasa, y el módulo 02 los estudia a fondo.

La advertencia de la pregunta 5 es un buen ejemplo de cuidado experimental. Que la fibra muscular responda siempre al máximo no prueba que el impulso del nervio sea siempre igual: podría ser que impulsos de distinto tamaño bastaran todos para producir la contracción máxima del músculo. Lucas lo dejó como pregunta abierta. La respuesta llegó pronto: Adrian, trabajando en su laboratorio, mostró en 1914 que el impulso de una fibra nerviosa tampoco se gradúa.

## 8. La curva f–I de cerca

La fórmula de la sección 4 tiene dos regiones con comportamientos muy distintos, y vale la pena verlas por separado.

Cerca de la reobase, cuando R·I apenas supera los 20 mV del umbral, el periodo es largo, porque el voltaje se acerca muy despacio al umbral. Si llamas ε a lo que R·I excede a los 20 mV, el periodo es aproximadamente

$$
T \approx \tau \, \ln \frac{20\ \text{mV}}{\varepsilon},
$$

que crece sin límite cuando ε tiende a cero, pero muy despacio: como un logaritmo. Con 2.02 nA, ε es 0.2 mV y el periodo es 10 · ln 101, unos 46 ms, es decir 21.7 Hz. Con 2.002 nA, ε es 0.02 mV y el periodo es 10 · ln 1001, unos 69 ms, es decir 14.5 Hz. Una corriente diez veces más cerca de la reobase apenas baja la frecuencia de 22 a 15 Hz. Por eso la curva f–I del modelo arranca casi vertical: la frecuencia cae a cero, pero tan despacio que en la práctica parece saltar de cero a unos 10 Hz.

Lejos de la reobase, cuando R·I es mucho mayor que 20 mV, el voltaje sube casi en línea recta, a una velocidad de R·I/τ milivoltios por milisegundo, y tarda unos 20 τ/(R·I) en recorrer los 20 mV. La frecuencia crece entonces casi en proporción a la corriente:

$$
f \approx \frac{R\,I}{20\ \text{mV} \cdot \tau} - \frac{1}{2\tau}.
$$

Con 10 nA la fórmula aproximada da 500 − 50 = 450 Hz, y la exacta 448 Hz. En esta región la fuga casi no importa: la neurona se comporta como un integrador perfecto, que cuenta la carga que recibe y dispara cada vez que acumula la necesaria. Una neurona real no llega a estas frecuencias, porque el período refractario de la sección 5 la detiene mucho antes.

## 9. Del todo o nada a una respuesta graduada

La lectura de Lucas sugiere un experimento con el modelo. Toma cinco neuronas de integra y dispara idénticas salvo en la resistencia de membrana, que vale 8, 9, 10, 11 y 12 MΩ. Sus reobases son 20 mV entre cada resistencia: 2.5, 2.22, 2.0, 1.82 y 1.67 nA. Si inyectas a todas la misma corriente, cuántas disparan depende de la corriente, en escalones, como en el músculo de Lucas:

- Con 1.6 nA no dispara ninguna.
- Con 1.7 nA dispara la de 12 MΩ.
- Con 1.9 nA disparan dos.
- Con 2.1 nA disparan tres, y con 2.6 nA las cinco.

Si además cuentas las espigas, la respuesta de la población se vuelve casi continua: las neuronas que ya disparan aceleran conforme la corriente crece, y las nuevas se van sumando. Este es el principio de los **códigos de población**: la intensidad de un estímulo se lee a la vez en cuántas neuronas responden y en con qué frecuencia lo hacen. En las motoneuronas de la médula espinal, que controlan los músculos, se conoce incluso el orden de reclutamiento: primero se activan las neuronas pequeñas, que tienen mayor resistencia de entrada y por eso menor reobase, y después las grandes. Elwood Henneman lo describió en 1957 y se llama **principio del tamaño**. Es exactamente lo que predice el modelo: a mayor resistencia, menor reobase.

## 10. Umbral con ruido

El modelo dice que con 1.5 nA la neurona nunca dispara. Una neurona real, con esa misma corriente media, a veces sí lo hace, porque su voltaje no es una curva suave: fluctúa por la apertura al azar de los canales y, sobre todo, por las miles de entradas sinápticas que recibe. Se pueden añadir esas fluctuaciones al modelo sumando en cada paso un número al azar, con la escala adecuada para que el resultado no dependa del tamaño del paso. El programa siguiente repite la simulación de la sección 6 con ese término añadido y cuenta las espigas en 10 segundos:

```python
import math
import random

E_L, R, tau = -70.0, 10.0, 10.0   # mV, MΩ, ms
V_umbral, V_reinicio = -50.0, -70.0
dt, T = 0.1, 10000.0              # ms; 10 segundos

def simular_con_ruido(I, sigma, semilla=1):
    azar = random.Random(semilla)
    V, n = E_L, 0
    for _ in range(int(round(T / dt))):
        V += dt * (-(V - E_L) + R * I) / tau + sigma * math.sqrt(dt / tau) * azar.gauss(0, 1)
        if V >= V_umbral:
            n += 1
            V = V_reinicio
    return n / (T / 1000)

for I in (1.5, 1.8, 2.0, 3.0):
    print(f"I={I} nA  {simular_con_ruido(I, 5.0):5.1f} Hz")
# I=1.5 nA   16.0 Hz
# I=1.8 nA   31.7 Hz
# I=2.0 nA   41.4 Hz
# I=3.0 nA   93.9 Hz
```

Con esta forma del ruido, el voltaje sin umbral fluctuaría alrededor de su equilibrio con una desviación de σ/√2 milivoltios, así que σ = 5 mV equivale a unos 3.5 mV de fluctuación. Con ella la neurona dispara a 16 Hz con 1.5 nA y a 41 Hz con 2.0 nA, la reobase, donde sin ruido no dispararía nunca. Con 3 nA, en cambio, el ruido casi no cambia nada: 94 Hz en lugar de 91. El generador usa una semilla fija para que el resultado se pueda repetir; con otra semilla los números cambian un poco.

El ruido suaviza la curva f–I: la esquina de la reobase desaparece y la curva se vuelve una rampa que empieza antes. Esto tiene una consecuencia importante. Sin ruido, una neurona no puede distinguir entre 1 nA y 1.9 nA, porque responde a los dos con silencio. Con ruido, la frecuencia crece con la corriente también por debajo de la reobase, y la neurona transmite información sobre entradas que, solas, no la harían disparar. Este fenómeno, en el que un poco de ruido mejora la detección de señales débiles, se llama **resonancia estocástica**, y se ha observado en receptores sensoriales de cangrejos, grillos y peces. La clase 03 trata la variabilidad de las espigas que produce este ruido.

## 11. Más allá del modelo más simple

El integra y dispara con fuga deja fuera muchas cosas que las neuronas reales hacen. Cada una se puede añadir con poco costo, y el resultado son algunos de los modelos más usados hoy.

- **Adaptación.** Muchas neuronas disparan rápido al principio de un estímulo constante y luego se frenan. Se modela con una segunda variable, una corriente que crece un poco con cada espiga y decae despacio, y que se resta de la corriente de entrada. Con ella la curva f–I depende de cuánto tiempo lleva el estímulo.
- **Integra y dispara exponencial.** En lugar de un umbral duro, se añade a la ecuación un término que crece exponencialmente cerca del umbral, de modo que el voltaje se dispara solo y la espiga tiene un inicio realista. Nicolas Fourcaud-Trocmé y sus colaboradores lo propusieron en 2003 y Romain Brette y Wulfram Gerstner le añadieron adaptación en 2005.
- **Modelo de Izhikevich.** Eugene Izhikevich propuso en 2003 un modelo de dos variables con un término cuadrático que, cambiando cuatro parámetros, reproduce una veintena de patrones de disparo reales: ráfagas, disparo tónico, rebote después de una inhibición.

Una nota sobre la historia del modelo. Se suele atribuir el integra y dispara a Louis Lapicque, que en 1907 modeló la excitación del nervio con un circuito como el de la clase 01. Pero Lapicque estudiaba sobre todo cuánta corriente, durante cuánto tiempo, hacía falta para excitar al nervio una vez. La regla del reinicio, que convierte el circuito en un generador de trenes de espigas, quedó implícita en su trabajo y se formuló de manera explícita más tarde, y el nombre "integra y dispara con fuga" se generalizó en la década de 1970, en los trabajos de Bruce Knight y otros. Nicolas Brunel y Mark van Rossum revisaron esta historia en 2007.

## 12. Ejercicios
1. ¿Cuál es la reobase si R = 20 MΩ, E_L = −65 mV y V_umbral = −50 mV?
2. Con los parámetros de la clase, ¿qué frecuencia tiene la neurona con I = 6 nA?
3. ¿Qué corriente necesitas para que la neurona dispare a 50 Hz?
4. Añade un período refractario de 2 ms. ¿Cuál es la frecuencia con I = 3 nA? ¿Cuál es la frecuencia máxima posible?
5. Si el reinicio fuera −65 mV en lugar de −70 mV, ¿la neurona dispararía más rápido o más lento con I = 3 nA? Calcula T con la fórmula general T = τ · ln((R·I − (V_reinicio − E_L)) / (R·I − (V_umbral − E_L))).
6. Modifica `simular` para incluir el período refractario del ejercicio 4 y comprueba tu respuesta.
7. Con los cinco modelos de la sección 9, de 8 a 12 MΩ, ¿cuántos disparan con 2.3 nA? ¿Qué corriente mínima hace disparar a los cinco?
8. Calcula la frecuencia exacta y la aproximada de la sección 8 para I = 20 nA. ¿Qué tan buena es la aproximación?
9. ¿Con qué corriente dispara el modelo a 10 Hz? Usa la aproximación cerca de la reobase y compárala con la fórmula exacta.
10. Usa `simular_con_ruido` de la sección 10 con σ = 2 mV y calcula la frecuencia con 1.8 nA. ¿Cambia mucho el resultado si usas las semillas 2, 3, 4 y 5?

## 13. Respuestas razonadas
1. (−50 − (−65)) / 20 = 15 / 20 = 0.75 nA.
2. R·I = 60 mV, T = 10 · ln(60 / 40) = 10 · ln 1.5 ≈ 4.05 ms y f ≈ 246.6 Hz.
3. T = 20 ms exige ln(R·I / (R·I − 20)) = 2, es decir, R·I / (R·I − 20) = e² ≈ 7.389. Despejando, R·I = 20 · e² / (e² − 1) ≈ 23.13 mV, así que I ≈ 2.31 nA. Una corriente apenas por encima de la reobase ya produce 50 Hz, por la pendiente tan grande de la curva f–I cerca de ese punto.
4. f = 1000 / (2 + 10.99) ≈ 77.0 Hz. El máximo es 1000 / 2 = 500 Hz.
5. Más rápido: el voltaje empieza 5 mV más cerca del umbral. T = 10 · ln(25 / 10) ≈ 9.16 ms, f ≈ 109.1 Hz.
6. Una forma: guarda el instante de la última espiga y, mientras no hayan pasado 2 ms, deja V = V_reinicio en lugar de integrar. Con dt = 0.1 ms deberías obtener 77 espigas en 1000 ms, que coincide con la fórmula.
7. Con 2.3 nA disparan los de reobase menor que 2.3: los de 9, 10, 11 y 12 MΩ, que tienen 2.22, 2.0, 1.82 y 1.67 nA. Son cuatro. Para que disparen los cinco hace falta superar la reobase del de 8 MΩ, 2.5 nA.
8. Exacta: R·I = 200 mV, T = 10 · ln(200/180) ≈ 1.054 ms, f ≈ 949 Hz. Aproximada: 200/(20 · 10) · 1000 − 50 = 1000 − 50 = 950 Hz. La diferencia es de una décima por ciento, porque con corrientes tan grandes la fuga casi no influye.
9. A 10 Hz el periodo es 100 ms. La aproximación da 100 = 10 · ln(20/ε), es decir ε = 20 · e⁻¹⁰ ≈ 0.0009 mV, y R·I ≈ 20.0009 mV, una corriente de 2.00009 nA. La fórmula exacta da el mismo resultado, porque tan cerca de la reobase la aproximación es casi perfecta: T = 10 · ln(20.0009/0.0009) ≈ 100 ms. Hace falta acercarse a la reobase a menos de una diezmilésima de nanoamperio para bajar a 10 Hz, que es la forma numérica de decir que la curva sube casi vertical.
10. Con la semilla 1 sale 13.8 Hz, 138 espigas en 10 segundos. Con las semillas 2 a 5 obtuve 129, 120, 144 y 119 espigas, es decir entre 12 y 14 Hz. La variación es la esperable: en un conteo de unas 130 espigas al azar, el error típico es del orden de su raíz cuadrada, unas 11 espigas. Sin ruido, con 1.8 nA, el modelo no dispara nunca.

## 14. Conexión con la investigación
El LIF y sus variantes son el caballo de batalla de las simulaciones de redes grandes y de los chips neuromórficos, y son la neurona básica de las redes neuronales de espigas que se estudian en aprendizaje automático. Variantes como el modelo de Izhikevich o el integra y dispara exponencial añaden una o dos ecuaciones para reproducir ráfagas, adaptación y otros patrones reales. Antes de llegar a ellas, la próxima clase cambia de pregunta: ya no cómo produce espigas una neurona, sino cómo describir y medir una secuencia de espigas.

Dos líneas de investigación actuales salen directamente de las secciones 9 y 10. La primera estudia cómo responde una población grande de neuronas de integra y dispara con ruido a una entrada que cambia en el tiempo: Nicolas Brunel y Vincent Hakim mostraron en 1999 que se puede escribir una ecuación para la distribución de voltajes de toda la población, y con ella predecir la actividad de redes de miles de neuronas sin simularlas una por una. La segunda usa el modelo como pieza de las redes neuronales de espigas que se entrenan para tareas de aprendizaje automático. El reinicio, que es una discontinuidad, impide usar directamente el cálculo de gradientes de las redes ordinarias, y la solución más común, los llamados gradientes sustitutos, reemplaza la derivada del umbral por una función suave, de una forma que recuerda al ruido de la sección 10.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Lucas, "The 'all or none' contraction of the amphibian skeletal muscle fibre" (1909), en PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC1533646/) — el artículo completo, con las gráficas de los escalones (inglés).

**Gratuitos**

- [Gerstner et al., ](https://neuronaldynamics.epfl.ch/online/index.html)[*Neuronal Dynamics*](https://neuronaldynamics.epfl.ch/online/index.html) — capítulo 1 (integra y dispara) y capítulo 5 (modelos no lineales) (inglés).
- [Brian 2: documentación](https://brian2.readthedocs.io/) — simulador de redes de espigas en Python; su tutorial empieza con este mismo modelo (inglés).

**Libro comercial opcional**

- [Izhikevich, ](https://mitpressbookstore.mit.edu/book/9780262514200)[*Dynamical Systems in Neuroscience*](https://mitpressbookstore.mit.edu/book/9780262514200) — explica la excitabilidad de tipo I y II y prepara las clases de planos de fase.
