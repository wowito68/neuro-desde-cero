---
title: "03 · Información en las espigas"
layout: default
nav_order: 3
permalink: /codificacion/informacion/
parent: "02 · Codificación neuronal"
---
# 03 · Información en las espigas

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 6 y la segunda la lectura y las secciones 8 a 11.

**Requisitos previos:** clases 01 y 02 de este módulo; logaritmos y probabilidad condicional.

**Herramientas:** papel y calculadora; Python recomendado.

## Cómo leer esta clase

Las secciones 1 a 5 presentan la entropía y la información mutua, y las usan para medir cuánto dice el conteo de espigas de una neurona sobre el estímulo. Haz a mano las cuentas de las secciones 2 y 4 antes de correr el código de la sección 6. La sección 7 es una lectura de Gibbs, de 1902, con una paradoja sobre una tinta que se mezcla y que enseña que la entropía depende de la resolución con que se mira. Las secciones 8 a 11 aplican esa lección a las espigas: la entropía de un tren según la resolución, la información que lleva el momento de las espigas, el sesgo que aparece al estimar la información con pocos ensayos y la idea de codificación eficiente. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Definir la entropía de una distribución y calcularla en bits.
- Separar la variabilidad de una respuesta en la parte que depende del estímulo y la que es ruido.
- Calcular la información mutua entre un estímulo y un conteo de espigas.
- Relacionar la información con el error de la mejor decisión posible.
- Leer la paradoja de la mezcla de Gibbs y explicar por qué la entropía depende de la resolución.
- Calcular la entropía por segundo de un tren de espigas con distintas resoluciones.
- Mostrar con un ejemplo que el momento de las espigas puede llevar información que el conteo no ve.
- Reconocer el sesgo de las estimaciones de información con pocos ensayos.

## 1. Una pregunta con unidades

Las clases anteriores midieron qué tan bien se distingue un estímulo con d′, con la información de Fisher o con el error de un decodificador. Cada medida depende de una pregunta concreta. Claude Shannon propuso en 1948 una medida general, sin elegir decodificador: la **información**, que se mide en **bits**. Un bit es lo que aprendes al conocer el resultado de una moneda justa.

Shannon trabajaba en los laboratorios Bell, y su artículo, "A Mathematical Theory of Communication", trataba de cuántos mensajes se pueden enviar por un cable telefónico con ruido. La idea llegó muy pronto a la neurofisiología. En 1952, Donald MacKay y Warren McCulloch calcularon cuánta información podría transmitir como máximo una neurona, tratando cada tren de espigas como un mensaje, y llegaron a cifras de cientos de bits por segundo o más, si el tiempo de cada espiga se aprovechara con precisión de fracciones de milisegundo. La pregunta de si las neuronas se acercan a ese máximo, o desperdician casi toda su capacidad, recorre esta clase y la clase 05.

## 2. Entropía

La entropía de una variable con probabilidades p_1, …, p_k mide cuánta incertidumbre hay antes de conocer su valor:

$$
H = -\sum_i p_i \log_2 p_i
$$

- Moneda justa (0.5, 0.5): H = 1 bit.
- Moneda cargada (0.9, 0.1): H ≈ 0.469 bits. Casi siempre sabes qué saldrá.
- Ocho opciones igual de probables: H = log₂ 8 = 3 bits. Necesitas tres preguntas de sí o no.

La entropía es máxima cuando todas las opciones son igual de probables y es cero cuando el resultado es seguro.

Una propiedad de la entropía la hace especialmente natural: para variables independientes, se suma. Dos monedas justas tienen 2 bits, igual que cuatro opciones igual de probables, porque saber las dos monedas es lo mismo que saber cuál de las cuatro combinaciones salió. Por eso el logaritmo: es la única función, salvo una constante, que convierte un producto de probabilidades en una suma de incertidumbres. Si se usa el logaritmo natural en lugar del de base 2, la entropía se mide en **nats**, y un nat vale unos 1.44 bits.

## 3. Variabilidad útil y ruido

Ahora la variable es el conteo de espigas N de una neurona. Supongamos que hay dos estímulos igual de probables: ante A la neurona dispara a 5 Hz y ante B a 20 Hz, con conteos de Poisson en una ventana T.

La entropía total H(N) mide cuánto varía el conteo de un ensayo a otro, mezclando los dos estímulos. Pero parte de esa variabilidad ocurriría aunque el estímulo fuera siempre el mismo: es el ruido de Poisson. Esa parte es la **entropía condicional** H(N | S), el promedio de la entropía de N para cada estímulo. Lo que queda es la variabilidad que se debe al estímulo, la **información mutua**:

$$
I(S; N) = H(N) - H(N \mid S)
$$

I(S; N) responde a: ¿cuántos bits sobre el estímulo aprendo, en promedio, al ver el conteo? Con dos estímulos equiprobables no puede pasar de 1 bit.

La información mutua tiene otra forma, que muestra que es simétrica: es la suma, sobre todos los pares de estímulo y conteo, de p(s, n) · log₂ [p(s, n) / (p(s) · p(n))]. Vale cero exactamente cuando el estímulo y el conteo son independientes, y es positiva en cualquier otro caso. A diferencia de la correlación, no supone que la relación sea lineal: una neurona que dispara mucho ante estímulos extremos y poco ante los intermedios puede tener una correlación cercana a cero con el estímulo y, sin embargo, mucha información sobre él.

## 4. Ejemplo a mano

Con T = 0.1 s, los conteos medios son 0.5 espigas ante A y 2 ante B. La probabilidad de no ver ninguna espiga es e^(−0.5) ≈ 0.607 ante A y e^(−2) ≈ 0.135 ante B. Si en un ensayo no aparece ninguna espiga, por la regla de Bayes:

$$
P(A \mid N = 0) = \frac{0.607}{0.607 + 0.135} \approx 0.82
$$

Un ensayo sin espigas inclina mucho la balanza hacia A, pero no la decide. Con conteos tan pequeños, la mayoría de los ensayos son ambiguos.

Con conteos mayores la balanza se inclina mucho más. Si en un ensayo aparecen 3 espigas, la probabilidad es e^(−0.5) · 0.5³ / 6 ≈ 0.0126 ante A y e^(−2) · 2³ / 6 ≈ 0.180 ante B, y por la regla de Bayes P(A ∣ N = 3) ≈ 0.0126 / 0.193 ≈ 0.066. Tres espigas apuntan con bastante claridad a B. La información mutua es justamente el promedio, sobre todos los conteos posibles, de cuánto cambia la incertidumbre sobre el estímulo al ver cada conteo, pesado por lo frecuente que es ese conteo.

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

Las dos tablas cuentan la misma historia de dos maneras, y hay un resultado que las une. La **desigualdad de Fano**, que Robert Fano demostró en 1952, dice que un error pequeño exige mucha información: con dos estímulos, si la información está lejos de 1 bit, ningún decodificador puede tener un error cercano a cero. Por otro lado, la información crece al principio casi en proporción al tiempo, a unos 3.2 bits por segundo con ventanas de 50 ms, y después cada vez más despacio, porque ya no queda mucho por aprender. Ese ritmo inicial, la información por segundo en ventanas cortas, es la cantidad que suele compararse entre neuronas.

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

## 7. Lectura: Gibbs y el líquido que se mezcla

**Contexto.** Josiah Willard Gibbs, profesor de física matemática en Yale, publicó en 1902, un año antes de morir, *Elementary Principles in Statistical Mechanics*, el libro que dio su forma moderna a la mecánica estadística. En él aparece una cantidad que llama el "índice de probabilidad", el logaritmo de la probabilidad de cada estado, y su promedio: con el signo cambiado, es la misma suma de −p · log p que la sección 2 llamó entropía. Medio siglo después, Shannon tomó el nombre de "entropía" de la física, según una anécdota famosa por consejo de John von Neumann. En el capítulo XII, Gibbs se enfrenta a una paradoja: según sus ecuaciones, la entropía de un sistema aislado no cambia con el tiempo, y sin embargo todos vemos que las cosas tienden a mezclarse. Su explicación usa una tinta en un líquido, y es la lectura de esta clase porque lo que dice sobre la tinta vale, palabra por palabra, para las espigas.

> Pareciera, entonces, que podríamos encontrar una especie de medida de la desviación de un conjunto respecto del equilibrio estadístico en el exceso del índice promedio sobre su mínimo. […] Pero hemos visto que el índice de probabilidad es constante en el tiempo para cada sistema del conjunto. El índice promedio es, por lo tanto, constante, y por este método no encontramos ningún acercamiento al equilibrio estadístico con el paso del tiempo.
>
> Sin embargo, aquí debemos tener gran cautela. Una función puede acercarse indefinidamente a otra función, mientras alguna cantidad determinada por la primera no se acerca a la cantidad correspondiente determinada por la segunda. Una línea que une dos puntos puede acercarse indefinidamente a la recta que los une, mientras su longitud permanece constante. Podemos encontrar una analogía más cercana con el caso que consideramos en el efecto de agitar un líquido incompresible. […] Supongamos que el líquido contiene cierta cantidad de materia colorante que no afecta sus propiedades hidrodinámicas. […] Si damos al líquido un movimiento cualquiera, sujeto solo a la ley hidrodinámica de la incompresibilidad, […] la densidad de la materia colorante en un mismo punto del líquido no cambiará, y el promedio del cuadrado de esa densidad tampoco cambiará. Sin embargo, ningún hecho nos es más familiar que el de que agitar un líquido tiende a llevarlo a un estado de mezcla uniforme.
>
> La contradicción debe atribuirse a la noción de la densidad de la materia colorante, y al procedimiento con el que se evalúa esa cantidad. Esta cantidad es el cociente límite entre la cantidad de materia colorante en un elemento de espacio y el volumen de ese elemento. […] Pero si tomamos un elemento de espacio de posición y dimensiones fijas, podemos continuar la agitación tanto tiempo que las densidades del líquido coloreado estimadas para estos elementos fijos se acercarán a un límite uniforme, a saber, el de la mezcla perfecta.
>
> El caso es evidentemente uno de aquellos en que el límite de un límite tiene valores distintos según el orden en que apliquemos los procesos de tomar un límite. […] La cuestión es en gran medida de lenguaje y de definición. […] Que el tiempo necesario para este resultado sea largo o corto depende de la naturaleza del movimiento dado al líquido y de la finura de nuestro método para evaluar la densidad.
>
> — J. Willard Gibbs, *Elementary Principles in Statistical Mechanics*, Nueva York, Scribner, 1902, capítulo XII (traducción propia desde el inglés)

**Preguntas guía.**

1. Según Gibbs, si se mide la densidad de la tinta en volúmenes cada vez más pequeños, ¿llega uno a ver la mezcla? ¿Y si se miden volúmenes de tamaño fijo y se agita cada vez más?
2. ¿Qué quiere decir que "el límite de un límite tiene valores distintos según el orden"? Da un ejemplo con dos números que dependan de dos parámetros.
3. Traduce la analogía a un tren de espigas. ¿Qué hace el papel de la "finura de nuestro método para evaluar la densidad"?
4. Gibbs dice que la cuestión es "en gran medida de lenguaje y de definición". ¿Significa eso que no importa? ¿Qué decisión tiene que tomar alguien que mide la información de una neurona?
5. En el ejemplo de la tinta, la información sobre dónde estaba la tinta al principio no se pierde, pero se vuelve inaccesible para un observador con volúmenes fijos. ¿Cómo se parece esto a la información que lleva una neurona y que el cerebro no puede leer?

**Comentario.** La paradoja de Gibbs tiene una solución que es una lección de método. A nivel microscópico, la tinta nunca se mezcla: cada gota se estira en hilos cada vez más finos, que siguen siendo tinta pura, rodeada de agua pura. Si se mira con un microscopio cada vez más fino, la distribución sigue tan ordenada como al principio, y su entropía no cambia. Pero cualquier observador real mira con volúmenes de un tamaño fijo, y para él, cuando los hilos se vuelven más finos que sus volúmenes, la tinta se ve mezclada y la entropía sube. Las dos descripciones son correctas. Lo que cambia es la resolución, y la entropía es siempre la entropía de algo medido con cierta resolución.

Con las espigas pasa exactamente lo mismo. Un tren de espigas se puede describir por su conteo en una ventana de 0.5 s, por los conteos en ventanas de 10 ms o por los tiempos exactos de cada espiga. Cada descripción tiene su entropía y su información, y no hay una que sea "la verdadera". La sección 8 calcula cómo crece la entropía cuando la resolución se hace más fina, y la sección 9 muestra que la información sobre el estímulo también puede crecer, si el estímulo cambia cuándo ocurren las espigas. La pregunta 4 apunta a la decisión práctica: quien mide la información de una neurona elige una resolución, y debe elegirla pensando en qué resolución podría usar el cerebro. La pregunta 5 apunta a la idea más profunda: información que está en los datos pero que ningún lector puede extraer es, para fines prácticos, como si no estuviera.

## 8. La información depende de la resolución

Tomemos una neurona de Poisson que dispara a 20 Hz y dividamos el tiempo en intervalos de duración Δt. Si los intervalos son tan cortos que casi nunca caen dos espigas en uno, cada intervalo es una moneda cargada que sale "espiga" con probabilidad r · Δt, y la entropía por segundo es la entropía de esa moneda dividida por Δt. Con intervalos de 10 ms la entropía es de 72.2 bits por segundo; con 5 ms, de 93.8; con 2 ms, de 121.1; con 1 ms, de 141.4. No deja de crecer: con una resolución infinitamente fina, el tiempo exacto de cada espiga es un número real con infinitos decimales, y su entropía es infinita. Es la tinta de Gibbs vista con un microscopio cada vez mejor.

La información sobre el estímulo no tiene ese problema. La información mutua es la diferencia entre la entropía total y la entropía del ruido, y las dos crecen juntas al afinar la resolución. Si la precisión con que la neurona coloca sus espigas es limitada, por ejemplo de unos pocos milisegundos, por debajo de esa escala los dos términos crecen igual y su diferencia se estabiliza. Steven Strong, Roland Koberle, Rob de Ruyter van Steveninck y William Bialek usaron esta idea en 1998, con neuronas del sistema visual de la mosca, para medir la información de trenes de espigas sin suponer ningún código: calcularon las dos entropías para resoluciones y ventanas cada vez más finas y extrapolaron. Encontraron que la información seguía creciendo hasta resoluciones de unos pocos milisegundos, una señal de que el tiempo exacto de las espigas lleva información.

## 9. El momento de las espigas

Para ver cómo el tiempo puede llevar información que el conteo no ve, imaginemos dos estímulos que producen, en promedio, el mismo número de espigas en 100 ms, pero repartidas de forma distinta. Ante A, la neurona dispara a 30 Hz en los primeros 50 ms y a 10 Hz en los siguientes; ante B, al revés. El conteo total tiene la misma distribución de Poisson, con media 2, en los dos casos, así que la información del conteo es exactamente cero. Si en cambio el lector cuenta por separado las espigas de cada mitad, la información sube a 0.304 bits.

Un caso extremo lo muestra más claro. Si ante A la neurona dispara a 40 Hz solo en la primera mitad y ante B solo en la segunda, cualquier espiga basta para saber cuál fue el estímulo, y la información con dos mitades es de 0.865 bits. La cifra es justo la probabilidad de ver al menos una espiga, 1 − e⁻², porque los ensayos sin espigas no dicen nada. El ejercicio 6 de la sección 12 hacía esta misma pregunta en palabras; aquí tiene un número. La clase 05 de este módulo estudia cuándo las neuronas reales usan este tipo de código.

## 10. El sesgo de los pocos ensayos

Las informaciones de la sección 5 se calcularon con las distribuciones de Poisson exactas. En un experimento no se conocen esas distribuciones: hay que estimarlas con los conteos de un número limitado de ensayos, y esa estimación tiene un problema serio. Con pocos ensayos, las distribuciones estimadas para cada estímulo parecen más distintas de lo que son, porque el azar las hace diferir, y la información estimada sale más alta que la real.

Para la neurona de la sección 5, con 5 y 20 Hz y T = 0.2 s, la información exacta es de 0.485 bits. Si se estima a partir de 10 ensayos por estímulo, el promedio de 100 repeticiones del experimento da 0.646 bits, un tercio más. Con 100 ensayos por estímulo da 0.502, y con 1,000, el valor exacto. El sesgo es aproximadamente proporcional al número de conteos distintos que aparecen dividido por el número de ensayos, como mostró George Miller en 1955, y crece muy rápido cuando la respuesta se describe con más detalle. Con palabras de espigas en ventanas finas, como en la sección 8, el número de respuestas posibles es enorme, y por eso el método de Strong y sus colaboradores necesitaba registros largos y una extrapolación cuidadosa.

El código siguiente, independiente del de la sección 6, calcula la entropía por segundo de la sección 8, la información de las dos mitades de la sección 9 y el sesgo de esta sección:

```python
import math
import random
from collections import Counter

def entropia(p):
    return -sum(x * math.log2(x) for x in p if x > 0)

def poisson(n, media):
    return math.exp(-media) * media ** n / math.factorial(n)

# 1. La entropía de un tren depende de la resolución con que se mire
r = 20.0                                   # Hz
for dt in (0.010, 0.005, 0.002, 0.001):    # segundos por intervalo
    p = r * dt                             # probabilidad de una espiga por intervalo
    print(dt, round(entropia([p, 1 - p]) / dt, 1))   # bits por segundo
# 0.01 72.2 / 0.005 93.8 / 0.002 121.1 / 0.001 141.4

# 2. El mismo conteo medio, distinto momento: A dispara más al principio, B al final
def info_dos_mitades(medias_A, medias_B, n_max=30):
    pA = {(a, b): poisson(a, medias_A[0]) * poisson(b, medias_A[1])
          for a in range(n_max) for b in range(n_max)}
    pB = {(a, b): poisson(a, medias_B[0]) * poisson(b, medias_B[1])
          for a in range(n_max) for b in range(n_max)}
    mezcla = [0.5 * pA[k] + 0.5 * pB[k] for k in pA]
    return entropia(mezcla) - 0.5 * entropia(pA.values()) - 0.5 * entropia(pB.values())

print(round(info_dos_mitades((1.5, 0.5), (0.5, 1.5)), 3))   # 0.304

# 3. Estimar la información con pocos ensayos la sobrestima
def conteo(rng, media):
    n, t = 0, rng.expovariate(1.0)
    while t < media:
        n += 1
        t += rng.expovariate(1.0)
    return n

def info_estimada(ensayos, semilla, T=0.2, tasas=(5, 20)):
    rng = random.Random(semilla)
    datos = [(s, conteo(rng, tasa * T)) for s, tasa in enumerate(tasas)
             for _ in range(ensayos)]
    total = Counter(n for _, n in datos)
    H = entropia([c / len(datos) for c in total.values()])
    H_ruido = 0.0
    for s in range(len(tasas)):
        c = Counter(n for t, n in datos if t == s)
        H_ruido += entropia([v / ensayos for v in c.values()]) / len(tasas)
    return H - H_ruido

for ensayos in (10, 100, 1000):
    valores = [info_estimada(ensayos, k) for k in range(100)]
    print(ensayos, round(sum(valores) / len(valores), 3))
# 10 0.646 / 100 0.502 / 1000 0.485   (el valor exacto es 0.485)
```

## 11. Bits por espiga y codificación eficiente

Una forma útil de expresar la información es dividirla entre el número medio de espigas, para obtener bits por espiga. En la sección 5, con T = 0.1 s, la neurona da 0.288 bits con un conteo medio de 1.25 espigas: unos 0.23 bits por espiga. Es un código poco eficiente, porque la neurona solo distingue dos tasas y casi todo su conteo es ruido de Poisson. Las neuronas sensoriales que siguen estímulos que cambian rápido llegan a transmitir de 1 a 3 bits por espiga, como reunieron Fred Rieke, David Warland, Rob de Ruyter van Steveninck y William Bialek en su libro *Spikes*, de 1997.

¿Cuánta información podría llevar una neurona como máximo? Depende de cómo use sus respuestas. Simon Laughlin dio en 1981 un ejemplo célebre con neuronas del ojo de la mosca que responden al contraste de la luz con un voltaje graduado. Midió cuán frecuente era cada nivel de contraste en las escenas naturales donde vuela la mosca y razonó que, si la neurona tiene un rango limitado de respuestas, la información es máxima cuando todas sus respuestas se usan con la misma frecuencia, es decir, cuando la entropía de la respuesta es máxima. Para eso, la curva de respuesta tiene que seguir la distribución acumulada de los contrastes: subir rápido donde los contrastes son comunes y despacio donde son raros. La curva medida en las neuronas coincidía casi exactamente con esa predicción.

Es la hipótesis de la **codificación eficiente** de Horace Barlow, de 1961, en su versión más simple: un sistema sensorial ajusta sus respuestas a la estadística del mundo en el que vive. Conecta con la clase 01, donde una población cubría el rango de intensidades con curvas desplazadas, y con la adaptación, que mueve la curva cuando cambia la estadística del estímulo.

## 12. Ejercicios
1. Calcula a mano la entropía de una variable con probabilidades 0.5, 0.25 y 0.25.
2. ¿Cuánto vale I(S; N) si la neurona disparara a 10 Hz ante A y ante B? Responde sin código.
3. Con T = 0.1 s, calcula a mano la probabilidad de ver N = 0 sin saber el estímulo. ¿Por qué esa probabilidad no es 0.607 ni 0.135?
4. ¿Por qué I(S; N) nunca puede ser mayor que H(S), la entropía del estímulo?
5. Cambia las tasas a 5 y 40 Hz en el código. ¿Necesitas más o menos tiempo para llegar a 0.9 bits?
6. La información de la sección 5 usa solo el número de espigas. Da un ejemplo de dos trenes de espigas con el mismo conteo que podrían llevar información distinta.
7. En el cilindro de Gibbs, un sector de 90° es negro y el resto blanco. Si se elige un punto al azar y se pregunta su color, ¿cuál es la entropía de la respuesta? Después de agitar mucho, un observador con volúmenes fijos ve en cada uno la mezcla de 1 a 3: ¿qué entropía asigna al color de un punto de su volumen? ¿Y uno con un microscopio infinitamente fino?
8. Con la fórmula de la sección 8, calcula la entropía por segundo de una neurona de Poisson a 20 Hz con intervalos de 0.5 ms. ¿Cuánto creció respecto de 1 ms?
9. En el ejemplo extremo de la sección 9, ¿cuánta información llevan las dos mitades si la neurona dispara a 80 Hz en lugar de 40? ¿Por qué no puede pasar de 1 bit?
10. ¿Por qué el sesgo de la sección 10 es positivo, es decir, por qué la información estimada con pocos ensayos sale en promedio mayor y no menor que la real?

## 13. Respuestas razonadas
1. H = −(0.5 · log₂ 0.5 + 2 · 0.25 · log₂ 0.25) = 0.5 + 0.5 + 0.5 = 1.5 bits.
2. Cero. Si la distribución de N es la misma para los dos estímulos, H(N) = H(N | S) y ver el conteo no enseña nada sobre el estímulo.
3. P(N = 0) = 0.5 · 0.607 + 0.5 · 0.135 ≈ 0.371. Es la mezcla de los dos casos, porque cada estímulo aparece la mitad de las veces.
4. Porque I(S; N) también se puede escribir como H(S) − H(S | N), y una entropía nunca es negativa. No se puede aprender sobre el estímulo más de lo que había por saber: aquí, 1 bit.
5. Menos. Con tasas más separadas, las dos distribuciones de conteo se solapan menos desde ventanas cortas: `informacion([5, 40], T)` da 0.876 bits con T = 0.2 s y 0.953 con 0.3 s, mientras que con 5 y 20 Hz hacía falta entre 0.5 y 1 s.
6. Diez espigas repartidas de forma regular y diez espigas agrupadas en una ráfaga al principio. Si el estímulo cambia cuándo se producen las espigas y no cuántas, un código de conteo no lo ve. Es la idea de la codificación temporal, la clase 05 de este módulo.
7. El color de un punto al azar es negro con probabilidad 1/4, así que la entropía es −(0.25 · log₂ 0.25 + 0.75 · log₂ 0.75) ≈ 0.811 bits. El observador con volúmenes fijos ve en cada volumen la misma mezcla, y para él el color de un punto dentro de su volumen sigue teniendo esa entropía, 0.811 bits, sin que saber en qué volumen está le diga nada. Con un microscopio infinitamente fino, cada hilo es negro o blanco puro, y saber la posición exacta determina el color: la entropía condicional es cero. La información que la posición da sobre el color es de 0.811 bits para uno y de cero para el otro, según la resolución.
8. Con Δt = 0.5 ms, r · Δt = 0.01 y la entropía de la moneda es ≈ 0.0808 bits, que entre 0.0005 s dan unos 161.6 bits por segundo, unos 20 más que con 1 ms. Cada vez que la resolución se divide entre dos, la entropía por segundo crece unos r bits, aquí 20, porque cada espiga necesita un bit más para decir en cuál de las dos mitades del intervalo cayó.
9. Con 80 Hz, la media en la mitad activa es 4 espigas, y la información es la probabilidad de ver al menos una, 1 − e⁻⁴ ≈ 0.982 bits. Nunca puede pasar de 1 bit porque solo hay dos estímulos igual de probables: como dice la respuesta 4, no se puede aprender más de lo que había por saber.
10. La información mutua nunca es negativa, ni siquiera estimada con pocos datos. Si los dos estímulos dieran en realidad la misma distribución, la información real sería cero, pero las distribuciones estimadas con pocos ensayos casi nunca son idénticas por azar, y la información estimada sale positiva. En general, el azar siempre añade diferencias aparentes entre los estímulos y nunca las quita en promedio, así que el error va siempre hacia arriba.

## 14. Conexión con la investigación
La teoría de la información permite comparar códigos muy distintos con la misma unidad. Con ella se ha medido que algunas neuronas sensoriales transmiten alrededor de 1 a 3 bits por espiga, y se ha propuesto la hipótesis de la **codificación eficiente**: los sistemas sensoriales estarían ajustados para transmitir la mayor información posible sobre los estímulos naturales con un gasto de espigas limitado. Esa idea conecta con la codificación predictiva del módulo 05 y con el análisis de datos del módulo 06, donde estimar información a partir de pocos ensayos es un problema difícil por sí mismo.

Medir información con poblaciones grandes es hoy uno de los retos técnicos del campo. El número de respuestas posibles de cien neuronas es astronómico, y ningún experimento puede estimar su distribución directamente. Las soluciones actuales combinan correcciones del sesgo, modelos que describen la población con pocos parámetros, como los modelos de máxima entropía que Elad Schneidman, Michael Berry, Ronen Segev y William Bialek aplicaron a la retina en 2006, y cotas que se calculan con decodificadores: si un decodificador acierta con cierta frecuencia, la desigualdad de Fano da un mínimo para la información que hay en las espigas.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Gibbs, *Elementary Principles in Statistical Mechanics* (1902), en Project Gutenberg](https://www.gutenberg.org/ebooks/50992) — el libro completo en PDF y en TeX; la paradoja de la mezcla está en el capítulo XII (inglés).

**Gratuitos**

- [Neuromatch Academy, *Model Types*, tutorial 3](https://compneuro.neuromatch.io/tutorials/W1D1_ModelTypes/student/W1D1_Tutorial3.html) — calcula la entropía de los intervalos entre espigas en Python (inglés).
- [MacKay, *Information Theory, Inference, and Learning Algorithms*](https://www.inference.org.uk/mackay/itila/) — el libro completo es de lectura libre en la web de su autor; los capítulos 2 y 8 cubren entropía e información mutua (inglés).

**Libro comercial opcional**

- [Dayan y Abbott, *Theoretical Neuroscience*](https://mitpressbookstore.mit.edu/book/9780262541855) — el capítulo 4 aplica la teoría de la información a las espigas.
