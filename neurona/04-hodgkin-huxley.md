---
title: "04 · Hodgkin–Huxley"
layout: default
nav_order: 4
permalink: /neurona/hodgkin-huxley/
parent: "01 · La neurona como sistema dinámico"
---
# 04 · Hodgkin–Huxley: canales iónicos y potencial de acción

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** clases 01 y 02; ecuaciones diferenciales con el método de Euler.

**Herramientas:** papel y calculadora; Python recomendado.

## Cómo leer esta clase

Las secciones 1 a 5 construyen el modelo de Hodgkin y Huxley pieza por pieza: la corriente de un canal, las compuertas y la secuencia de una espiga. Haz a mano la cuenta de la sección 5 antes de correr el código. Las secciones 6 y 7 lo simulan y muestran su curva f–I. La sección 8 es una lectura de Julius Bernstein, de 1912, con la teoría de la membrana que Hodgkin y Huxley pusieron a prueba: acertó en el reposo y se equivocó en la espiga. Las secciones 9 a 12 cuentan cómo se descubrió el error y qué vino después: el papel del sodio, el pinzamiento de voltaje con el que se midieron las compuertas, el costo de una espiga y su propagación por el axón. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Explicar el potencial de acción como el resultado de dos corrientes iónicas, de sodio y de potasio.
- Escribir la corriente de un canal como conductancia × fuerza impulsora.
- Interpretar las variables de compuerta m, h y n y su valor de equilibrio.
- Simular el modelo de Hodgkin–Huxley con el método de Euler.
- Distinguir el umbral del modelo LIF, que es una regla añadida, del umbral de Hodgkin–Huxley, que emerge de la dinámica.
- Leer la teoría de la membrana de Bernstein y explicar qué parte sigue vigente y cuál no.
- Reproducir con el modelo el experimento de sustitución de sodio de Hodgkin y Katz.
- Explicar el pinzamiento de voltaje y calcular las conductancias de sodio y potasio con el voltaje fijo.
- Estimar cuánto sodio entra en una espiga y compararlo con el mínimo necesario.
- Describir cómo viaja la espiga por un axón y qué cambia la mielina.

## 1. Lo que el LIF deja fuera

En la clase 02 la espiga era una regla: cuando V cruza −50 mV anotamos una espiga y devolvemos V al reinicio. Funciona para contar espigas, pero no explica por qué la membrana se dispara ni de dónde sale la forma de la espiga, que sube a unos +40 mV y regresa en un par de milisegundos.

En 1952, Alan Hodgkin y Andrew Huxley respondieron esa pregunta con experimentos en el axón gigante del calamar. Midieron por separado la corriente de sodio y la de potasio a distintos voltajes y escribieron ecuaciones que las reproducían. Su modelo predijo la forma y la velocidad del potencial de acción antes de que se conocieran las proteínas de los canales, y les valió el Nobel de 1963.

El trabajo tenía detrás una pregunta de medio siglo. Desde 1902, la teoría de la membrana de Julius Bernstein explicaba el reposo con el potasio y la espiga con una pérdida general de selectividad de la membrana, y nadie había podido comprobarla porque hacía falta medir el voltaje dentro de una fibra. El axón gigante del calamar, de hasta un milímetro de diámetro, permitió meter un alambre por dentro y medir, y luego controlar, el voltaje a través de la membrana. La sección 8 lee a Bernstein, y las secciones 9 y 10 cuentan lo que encontraron Hodgkin y Huxley.

## 2. Corriente de un canal: conductancia por fuerza impulsora

Cada tipo de ion tiene un **potencial de reversión** E: el voltaje en el que la difusión del ion y la fuerza eléctrica se equilibran y la corriente neta es cero. Para el sodio E_Na ≈ +50 mV y para el potasio E_K ≈ −77 mV. La corriente de cada canal es:

$$
I_{\text{ion}} = g_{\text{ion}}\,(V - E_{\text{ion}})
$$

g es la **conductancia** (cuántos canales están abiertos) y V − E es la **fuerza impulsora**. Con nuestra convención de signo, una corriente positiva sale de la célula y baja el voltaje. En reposo (V = −65 mV) el sodio tiene una fuerza impulsora de −115 mV: si se abren canales de sodio, entra corriente y la membrana sube. El potasio tiene +12 mV: si se abren canales de potasio, sale corriente y la membrana baja.

La ecuación de la membrana es la de la clase 01 con tres corrientes en lugar de una:

$$
C\,\frac{dV}{dt} = I_{\text{ext}} - I_{\text{Na}} - I_{\text{K}} - I_{\text{L}}
$$

I_L es una corriente de fuga pequeña, como la del modelo pasivo.

Los potenciales de reversión del sodio y del potasio corresponden, aproximadamente, a los potenciales de Nernst de la sección 7 de la clase 01 con las concentraciones del axón del calamar: el potasio está mucho más concentrado dentro y el sodio fuera. El de la fuga, en cambio, no corresponde a ningún ion. Hodgkin y Huxley lo eligieron, −54.4 mV, para que la suma de las tres corrientes fuera cero justo en el reposo, y representa una mezcla de corrientes pequeñas que no lograron separar. Conviene recordar también la convención de voltaje: Hodgkin y Huxley midieron los voltajes como desplazamientos desde el reposo y con el signo contrario al de hoy, y las funciones de la sección 6 están reescritas en la convención moderna, con el reposo en −65 mV.

## 3. Compuertas que se abren y se cierran

La novedad de Hodgkin y Huxley fue que g_Na y g_K **dependen del voltaje y del tiempo**. Las describieron con variables de compuerta entre 0 y 1:

$$
g_{\text{Na}} = \bar g_{\text{Na}}\, m^3 h, \qquad g_{\text{K}} = \bar g_{\text{K}}\, n^4
$$

ḡ es la conductancia máxima. Puedes pensar m, h y n como la fracción de compuertas abiertas de cada tipo:

- **m** (activación del sodio): se abre rápido cuando V sube.
- **h** (inactivación del sodio): se cierra lento cuando V sube; tapa el canal de sodio aunque m siga abierta.
- **n** (activación del potasio): se abre lento cuando V sube.

Cada compuerta obedece la misma ecuación:

$$
\frac{dx}{dt} = \alpha_x(V)\,(1 - x) - \beta_x(V)\,x
$$

α es la tasa de apertura y β la de cierre, ambas medidas en 1/ms y ambas dependientes de V. Con V fijo, x tiende a su **valor de equilibrio** x_∞ = α / (α + β). En reposo, a −65 mV: m_∞ ≈ 0.053, h_∞ ≈ 0.596 y n_∞ ≈ 0.318.

La otra cantidad que importa es la **constante de tiempo**, 1 / (α + β), que dice qué tan rápido llega cada compuerta a su equilibrio. En reposo vale unos 0.24 ms para m, 8.5 ms para h y 5.5 ms para n. La diferencia de casi cuarenta veces entre m y h es lo que hace posible la espiga: el sodio se abre mucho antes de que su inactivación alcance a cerrarlo. Si las dos compuertas fueran igual de rápidas, el canal se cerraría a la vez que se abre y no habría retroalimentación.

Hay una lectura probabilística de las compuertas que hoy es la estándar. Cada canal tiene varias partes que se mueven al azar entre dos posiciones, y α y β son las probabilidades por milisegundo de cada cambio. La variable n es la fracción de esas partes que están en posición abierta en un trozo de membrana con miles de canales, y n⁴ es la probabilidad de que las cuatro partes de un canal estén abiertas a la vez. Con pocos canales, como en un axón muy delgado, esa fracción fluctúa, y el modelo determinista se vuelve un promedio de algo ruidoso.

## 4. La secuencia de una espiga

Con esas piezas, el potencial de acción es una historia en cuatro pasos:

1. Una corriente externa sube V unos milivoltios.
2. **m** responde en décimas de milisegundo: entran iones de sodio, V sube más y m se abre más. Esa retroalimentación positiva es el disparo.
3. V se acerca a E_Na. Mientras tanto, **h** se cierra y **n** se abre, ambas en alrededor de un milisegundo.
4. Sin sodio y con mucho potasio saliendo, V cae por debajo del reposo. Mientras h se recupera, la membrana es difícil de excitar: es el **período refractario**, que en la clase 02 tuvimos que añadir a mano.

Aquí el umbral no es un número escrito en el código. Es el voltaje a partir del cual la retroalimentación del sodio le gana al potasio y a la fuga.

Como el umbral emerge de la dinámica, no es un número fijo. Depende de qué tan rápido sube el voltaje, porque una subida lenta le da tiempo a h de cerrarse y a n de abrirse, y del estado de las compuertas en ese momento. Un ejemplo llamativo es el **rebote anódico**, que Hodgkin y Huxley reprodujeron con su modelo: si se hiperpolariza la membrana durante un rato con una corriente negativa y luego se suelta, la neurona puede disparar una espiga sin ningún estímulo positivo. Durante la hiperpolarización, h se abre más y n se cierra más, y al volver al reposo la membrana queda más excitable que antes. Ningún modelo con un umbral fijo, como el LIF, puede producir algo así.

## 5. Unidades de este modelo

Hodgkin y Huxley trabajaron por unidad de área de membrana, así que en esta clase usamos µF/cm² para C, mS/cm² para las conductancias y µA/cm² para las corrientes. Las cuentas siguen cerrando sin factores de conversión: mS/cm² · mV = µA/cm², y (µA/cm²) / (µF/cm²) = mV/ms.

Ejemplo a mano: en reposo, g_K = 36 · 0.318⁴ ≈ 0.367 mS/cm². La corriente de potasio es 0.367 · (−65 − (−77)) ≈ 4.4 µA/cm², hacia afuera. La de sodio es ≈ −1.22 µA/cm² y la de fuga ≈ −3.18 µA/cm², ambas hacia adentro. Sumadas dan cero: por eso −65 mV es el reposo.

Las tasas α y β del modelo son las del calamar a 6.3 °C, la temperatura de los experimentos. Las compuertas se aceleran con la temperatura: Hodgkin y Huxley multiplicaron todas las tasas por un factor de 3 por cada 10 °C. A 18.5 °C, la temperatura de las mediciones de velocidad de la sección 12, el factor es 3 elevado a 1.22, unas 3.8 veces más rápido. Un modelo de una neurona de mamífero a 37 °C necesita sus propias tasas, o al menos ese ajuste, y por eso al comparar modelos siempre hay que preguntar a qué temperatura se midieron sus parámetros.

## 6. Ejemplo en Python sin dependencias

```python
import math

C = 1.0                                  # µF/cm²
g_Na, g_K, g_L = 120.0, 36.0, 0.3        # mS/cm²
E_Na, E_K, E_L = 50.0, -77.0, -54.387    # mV

def a_m(V): return 0.1 * (V + 40) / (1 - math.exp(-(V + 40) / 10))
def b_m(V): return 4.0 * math.exp(-(V + 65) / 18)
def a_h(V): return 0.07 * math.exp(-(V + 65) / 20)
def b_h(V): return 1 / (1 + math.exp(-(V + 35) / 10))
def a_n(V): return 0.01 * (V + 55) / (1 - math.exp(-(V + 55) / 10))
def b_n(V): return 0.125 * math.exp(-(V + 65) / 80)

def simular(I, T=100.0, dt=0.01):
    V = -65.0
    m = a_m(V) / (a_m(V) + b_m(V))       # compuertas en equilibrio
    h = a_h(V) / (a_h(V) + b_h(V))
    n = a_n(V) / (a_n(V) + b_n(V))
    espigas, V_max, arriba = [], V, False
    for paso in range(int(T / dt)):
        I_Na = g_Na * m**3 * h * (V - E_Na)
        I_K = g_K * n**4 * (V - E_K)
        I_L = g_L * (V - E_L)
        V += dt * (I - I_Na - I_K - I_L) / C
        m += dt * (a_m(V) * (1 - m) - b_m(V) * m)
        h += dt * (a_h(V) * (1 - h) - b_h(V) * h)
        n += dt * (a_n(V) * (1 - n) - b_n(V) * n)
        V_max = max(V_max, V)
        if V > 0 and not arriba:         # una espiga = cruzar 0 mV hacia arriba
            espigas.append(round((paso + 1) * dt, 2))
        arriba = V > 0
    return espigas, V_max

for I in (0, 2, 5, 6.5, 10, 20):         # µA/cm²
    espigas, V_max = simular(I)
    print(I, len(espigas), round(V_max, 1), espigas[:3])
# 0 0 -65.0 []
# 2 0 -60.0 []
# 5 1 39.5 [2.97]
# 6.5 6 40.0 [2.48, 20.43, 38.41]
# 10 7 40.7 [1.89, 16.73, 31.3]
# 20 9 41.7 [1.26, 13.26, 24.8]
```

Usamos dt = 0.01 ms, diez veces menor que en el LIF, porque m cambia en décimas de milisegundo. Con 2 µA/cm² la membrana sube a −60 mV y se queda ahí: no hay espiga. Con 5 µA/cm² hay **una sola espiga** al principio y luego la membrana se asienta en un nuevo equilibrio. A partir de unos 6.2 µA/cm² dispara de forma repetida.

## 7. Una curva f–I con salto

Si simulamos 300 ms y medimos el intervalo entre las últimas espigas, obtenemos la frecuencia sostenida:

| I (µA/cm²) | Intervalo (ms) | Frecuencia (Hz) |
|---|---|---|
| 6.5 | 17.99 | 55.6 |
| 7 | 17.03 | 58.7 |
| 10 | 14.56 | 68.7 |
| 20 | 11.50 | 87.0 |

Compárala con la del LIF. Ahí la frecuencia empezaba en cero y crecía de forma continua desde la reobase. Aquí no hay frecuencias bajas: por debajo de unos 6.2 µA/cm² la neurona no dispara de forma sostenida, y por encima empieza ya a más de 50 Hz. A ese comportamiento se le llama **excitabilidad de tipo II**, y el del LIF es de **tipo I**. La próxima clase explica de dónde sale esa diferencia.

## 8. Lectura: Bernstein y la teoría de la membrana

**Contexto.** Julius Bernstein fue alumno de Emil du Bois-Reymond y de Hermann von Helmholtz, y en 1868 fue el primero en registrar la forma en el tiempo de lo que entonces se llamaba la "variación negativa", lo que hoy llamamos potencial de acción. En 1902 propuso la **teoría de la membrana**: la fibra viva está envuelta por una membrana que deja pasar el potasio pero no a los aniones que lo acompañan, y de esa diferencia de permeabilidad nace el potencial de reposo, con el valor que da la fórmula de Nernst. Durante la excitación, según Bernstein, la membrana se vuelve permeable a todos los iones por igual, y el potencial se desvanece. En 1912, cinco años antes de morir, resumió su teoría en un libro, *Elektrobiologie*, del que proceden estos pasajes. La teoría dominó la fisiología durante casi cuarenta años, y Hodgkin y Huxley la pusieron a prueba directamente.

> Se sabe desde hace mucho que el músculo es rico en sales de potasio, mientras que en el líquido de la sangre y en los líquidos de los tejidos que de él provienen solo hay cantidades muy pequeñas de sales de potasio. La membrana semipermeable de las fibras musculares es, pues, difícil de atravesar para las sales de potasio que están en su interior, e impide de este modo el intercambio por difusión de esas sales con el líquido exterior y la sangre. Si se sigue la concepción de Ostwald, según la cual las membranas semipermeables se comportan como cribas de iones, esto puede deberse a que los iones de potasio de esas sales sí pueden atravesar la membrana, mientras que sus aniones quedan retenidos.
>
> […]
>
> La explicación de la variación negativa de la corriente del músculo y del nervio resulta, según la teoría de la membrana, de que la membrana, como parte de la sustancia viva de las células, participa en los cambios químicos que ocurren durante la excitación. […] Sabemos que, al morir las fibras, el tramo muerto se comporta negativamente respecto del vivo, en el sentido de la teoría de la membrana, porque la membrana se vuelve más permeable para ciertos iones de los electrolitos. De ahí podremos concluir que también durante la excitación de los órganos, por el cambio químico, aumenta la permeabilidad de la membrana para esos iones, y que por eso el tramo excitado se vuelve negativo respecto del no excitado. En otras palabras: el potencial de membrana disminuye con la excitación, tanto más cuanto más fuerte es la excitación. […] Este cambio de la sustancia viva se propaga por la fibra en forma de onda y tiene en cada lugar una cierta duración, y así se origina la onda eléctrica de excitación.
>
> Una consecuencia de esta teoría sería que la variación negativa debería alcanzar un límite máximo, dado por la magnitud del potencial de membrana, y que este no podría invertirse con la excitación. De hecho, esto parece ocurrir según los experimentos de Bernstein con el reótomo en el músculo.
>
> — Julius Bernstein, *Elektrobiologie*, Braunschweig, Vieweg, 1912, capítulo quinto, pp. 94, 104–105 (traducción propia desde el alemán)

**Preguntas guía.**

1. ¿Qué parte de la teoría de Bernstein aparece, casi sin cambios, en la clase 01 de este módulo?
2. Según Bernstein, ¿qué le pasa a la permeabilidad de la membrana durante la excitación? ¿Para qué iones?
3. Si durante la excitación la membrana dejara pasar todos los iones por igual, ¿hacia qué voltaje iría el potencial? ¿Podría pasar de 0 mV?
4. Bernstein deduce una "consecuencia" de su teoría y dice que sus experimentos la confirman. ¿Cuál es, y qué dato de la sección 4 de esta clase la contradice?
5. La última frase dice "parece". ¿Por qué un experimento con electrodos fuera de la fibra, como los de 1912, no podía decidir bien la cuestión?

**Comentario.** La primera mitad de la teoría de Bernstein es correcta y sigue en los libros: el potencial de reposo existe porque la membrana en reposo es mucho más permeable al potasio que a los demás iones, y su valor se acerca al potencial de Nernst del potasio. La clase 01 usó exactamente ese argumento. La segunda mitad, la explicación de la espiga, resultó equivocada en un punto preciso, y la manera en que se descubrió el error es una de las historias más bonitas de la fisiología.

Si durante la excitación la membrana se volviera permeable a todo por igual, el voltaje tendería a cero, porque ningún ion tendría ventaja. El potencial de acción sería entonces una "variación negativa" que, en el mejor de los casos, llevaría el interior de −65 mV a 0 mV, y nunca más allá. Esa es la consecuencia que Bernstein enuncia. Pero en 1939 Alan Hodgkin y Andrew Huxley, y casi al mismo tiempo Kenneth Cole y Howard Curtis, lograron meter un electrodo dentro del axón gigante del calamar y medir el voltaje real a través de la membrana. Encontraron que en el pico de la espiga el interior se vuelve positivo, unos 40 o 50 mV por encima de cero. Este **sobretiro** era imposible en la teoría de Bernstein: la membrana no se vuelve permeable a todo, sino selectivamente al sodio, y por eso el voltaje se acerca al potencial de Nernst del sodio, que es positivo.

La pregunta 5 explica por qué el error duró tanto. Con electrodos sobre la superficie del músculo, como los de Bernstein, solo se medía la diferencia entre una zona excitada y otra que no lo estaba, y esa diferencia nunca podía mostrar si el interior pasaba de cero. Hacía falta una fibra lo bastante grande para meterle un electrodo, y el axón del calamar, de casi un milímetro de diámetro, que John Zachary Young señaló a los fisiólogos en 1936, fue esa fibra. El modelo de esta clase es, en buena medida, la respuesta cuantitativa a la pregunta que Bernstein dejó abierta.

## 9. El sobretiro y el sodio

Hodgkin y Bernard Katz pusieron a prueba la hipótesis del sodio en 1949 con un experimento directo: reemplazaron parte del sodio del agua de mar que rodeaba al axón por un azúcar que no atraviesa la membrana. Si el pico de la espiga se acerca al potencial de Nernst del sodio, al bajar el sodio de fuera el pico debería bajar, unos 58 mV por cada factor de diez, a 18 °C. Eso fue lo que observaron, y sin sodio fuera la espiga desaparecía.

El modelo de la sección 6 permite repetir el experimento cambiando el parámetro $$E_{\text{Na}}$$, que en el código se llama `E_Na`. Con una corriente de 10 µA/cm²:

- **Con 50 mV,** el valor del modelo, el pico llega a 40.7 mV.
- **Con 40 mV:** el pico baja a 31.1 mV.
- **Con 30 mV:** el pico baja a 21.4 mV, y la neurona dispara una sola espiga en lugar de un tren.
- **Con 20 mV:** el pico llega a 11.6 mV.

El pico sigue al potencial del sodio casi milivoltio por milivoltio, unos 10 mV por debajo, porque en el momento del pico las corrientes de potasio y de fuga ya tiran hacia abajo. El modelo reproduce así el resultado de Hodgkin y Katz sin haber sido ajustado para eso. Que deje de disparar en tren con un potencial del sodio más bajo también tiene sentido: una corriente de sodio más débil necesita más ayuda de la corriente externa para ganarle al potasio.

## 10. Cómo se midieron m, h y n

Las funciones α y β de la sección 6 parecen sacadas de la nada, pero cada una es el ajuste de una serie de mediciones. La técnica que lo hizo posible fue el **pinzamiento de voltaje**, que Kenneth Cole y George Marmont desarrollaron en 1947 y 1949. Un circuito de retroalimentación inyecta en el axón la corriente necesaria para mantener el voltaje fijo en el valor que elige el experimentador. Como el voltaje no cambia, el capacitor no se carga ni se descarga, y la corriente inyectada es exactamente la corriente iónica que atraviesa la membrana. El problema circular del potencial de acción, en el que el voltaje abre canales y los canales cambian el voltaje, queda roto.

Con el voltaje fijo, la ecuación de cada compuerta es la de la clase 01: una exponencial hacia su valor de equilibrio con una constante de tiempo propia. Si se salta de −65 a 0 mV, las constantes de tiempo del modelo son de 0.24 ms para m, 1.03 ms para h y 1.65 ms para n. Las conductancias que resultan, calculadas con las mismas funciones del modelo, muestran los dos comportamientos que Hodgkin y Huxley midieron:

- **El sodio** sube rápido, llega a un máximo de 29.4 mS/cm² a los 0.61 ms y después cae casi a cero, porque h se cierra aunque el voltaje siga alto. Esto es la **inactivación**.
- **El potasio** sube más despacio, con un retraso en forma de S que viene del exponente 4 de n⁴, y se queda alto: a los 5 ms vale 21.7 mS/cm², y tiende a 24.5.

Para separar las dos corrientes, Hodgkin y Huxley repitieron cada salto con el sodio de fuera reemplazado por colina, que no atraviesa los canales: la diferencia entre los dos registros era la corriente de sodio. Los exponentes 3 y 4 de m³h y n⁴ los eligieron porque eran las potencias más bajas que reproducían la forma de las curvas, y los interpretaron como el número de partículas que debían moverse para abrir cada canal. Décadas después, cuando se conocieron las proteínas, resultó que el canal de potasio tiene cuatro subunidades y el de sodio cuatro dominios, una coincidencia asombrosa con su interpretación, aunque los detalles de la apertura son más complicados.

## 11. Lo que cuesta una espiga

Cada espiga deja entrar sodio y salir potasio, y las bombas de la membrana tienen que devolverlos a su lugar gastando ATP. Por eso es natural preguntar cuánto sodio entra por espiga.

El mínimo es fácil de calcular, como en la clase 01: para subir el voltaje unos 106 mV, de −65 a +41 mV, hay que meter una carga de C · ΔV, unos 106 nC/cm². Si integras la corriente de sodio del modelo durante una espiga, encuentras unos 1,400 nC/cm², trece veces más. La diferencia viene de que en el modelo de Hodgkin y Huxley, con sus parámetros de 6.3 °C, la corriente de potasio empieza a salir mientras la de sodio todavía entra, y buena parte del sodio que entra se cancela con potasio que sale sin cambiar el voltaje. Las medidas de Richard Keynes en 1951, con sodio radiactivo en axones de jibia, dieron unos 3.5 picomoles de sodio por centímetro cuadrado por espiga, cerca de 340 nC/cm², algo más de tres veces el mínimo.

Este derroche no es igual en todas las neuronas. Henrik Alle, Arnd Roth y Jörg Geiger mostraron en 2009 que los axones de las neuronas del hipocampo de la rata, a temperatura corporal, tienen corrientes de sodio y de potasio mucho menos superpuestas, y gastan apenas 1.3 veces el mínimo. Estas cuentas importan porque la señalización eléctrica consume una parte grande de la energía del cerebro, y las estimaciones de cuántas espigas por segundo puede permitirse una neurona, el llamado presupuesto energético, dependen de ellas.

## 12. La espiga que viaja

El modelo de esta clase trata la membrana como un punto, igual que la clase 01. Pero la espiga real viaja a lo largo del axón. Hodgkin y Huxley combinaron sus ecuaciones con la ecuación del cable de la sección 10 de la clase 01 y buscaron una onda que se moviera sin cambiar de forma. Como entonces no había computadoras disponibles para ellos, Huxley resolvió las ecuaciones con una calculadora mecánica de manivela, en un trabajo de varias semanas. La velocidad que obtuvo fue de 18.8 metros por segundo, y la medida en el axón del calamar a la misma temperatura era de 21.2. Fue la confirmación más fuerte del modelo: ninguna parte de las ecuaciones se había ajustado para la propagación.

La velocidad crece con la raíz del diámetro del axón, y por eso el calamar, que necesita reaccionar rápido sin mielina, tiene axones gigantes. Los vertebrados resolvieron el problema de otro modo: envolviendo los axones en mielina, la vaina de lípidos que Galvani intuyó en su "sustancia aceitosa". La mielina reduce la capacitancia y la fuga, y los canales de sodio se concentran en pequeños claros de la vaina, los nodos de Ranvier. La espiga salta de nodo en nodo, una **conducción saltatoria** que Ichiji Tasaki describió en 1939 y Andrew Huxley y Robert Stämpfli confirmaron en 1949. Un axón mielinizado de 10 micras conduce a unos 50 metros por segundo, más del doble que el axón gigante del calamar, con un diámetro cincuenta veces menor.

## 13. Ejercicios
1. Calcula la fuerza impulsora del sodio y del potasio cuando V = +30 mV. ¿Qué corriente domina la bajada de la espiga?
2. Con ḡ_Na = 120 mS/cm², ¿cuánto vale g_Na en reposo? (m_∞ = 0.053, h_∞ = 0.596).
3. Si α_n = 0.2 /ms y β_n = 0.05 /ms a cierto voltaje, ¿cuánto vale n_∞? ¿Y la constante de tiempo τ_n = 1 / (α_n + β_n)?
4. ¿Por qué el modelo usa dt = 0.01 ms y no 0.1 ms como el LIF?
5. Un fármaco como la tetrodotoxina bloquea los canales de sodio. ¿Qué parámetro cambiarías para simularlo y qué esperas ver?
6. Modifica `simular` para guardar h y explica por qué la neurona no dispara una segunda espiga con I = 5 µA/cm².
7. Según la teoría de Bernstein, durante la espiga la membrana se vuelve permeable a todos los iones por igual. ¿Cuál sería entonces el pico máximo del potencial de acción? Compáralo con el que da la simulación con 10 µA/cm².
8. Cambia el valor de `E_Na` en el código y comprueba la lista de la sección 9. ¿Cuánto baja el pico por cada 10 mV que baja ese potencial?
9. Calcula, con las funciones α y β del código, el valor de equilibrio de n a 0 mV y la conductancia de potasio a la que tiende el pinzamiento de la sección 10.
10. Calcula la carga mínima, en nC/cm², para una espiga que sube de −65 a +41 mV. Si cada ion de sodio lleva 1.6 · 10⁻¹⁹ C, ¿cuántos iones por centímetro cuadrado son? ¿Y cuántos entran según el modelo, con 1,400 nC/cm²?

## 14. Respuestas razonadas
1. Sodio: 30 − 50 = −20 mV, pequeña y hacia adentro. Potasio: 30 − (−77) = 107 mV, grande y hacia afuera. Con n abierta y h cerrada, domina el potasio y la membrana baja.
2. 120 · 0.053³ · 0.596 ≈ 0.0106 mS/cm², casi nada: en reposo los canales de sodio están cerrados.
3. n_∞ = 0.2 / 0.25 = 0.8 y τ_n = 1 / 0.25 = 4 ms.
4. Porque m cambia en décimas de milisegundo. Con pasos de 0.1 ms, Euler da saltos tan grandes que la simulación se vuelve inexacta o incluso inestable.
5. Haz ḡ_Na = 0. Ya no hay retroalimentación positiva, así que no hay espigas: la membrana solo se desplaza hacia un nuevo equilibrio, como en el modelo pasivo. Con 20 µA/cm² no pasa de unos −50 mV.
6. Después de la primera espiga, h baja. Con 5 µA/cm² la membrana se asienta en unos −61.7 mV, donde h solo se recupera hasta ≈ 0.48 (en reposo vale 0.60). Sin sodio disponible no hay retroalimentación, y la neurona se queda en un equilibrio sin disparar.
7. Con permeabilidad igual para todos los iones, ninguno tendría ventaja y el voltaje tendería a cero, así que el pico máximo sería 0 mV. La simulación da 40.7 mV: unos 41 mV de sobretiro que la teoría de Bernstein no puede explicar y que el sodio sí.
8. De 50 a 40 mV el pico baja de 40.7 a 31.1, de 40 a 30 baja a 21.4 y de 30 a 20 baja a 11.6. Baja unos 9.6 a 9.8 mV por cada 10 mV, casi uno a uno, como en el experimento de Hodgkin y Katz.
9. A 0 mV, la tasa de apertura vale 0.01 · 55 / (1 − e^(−5.5)) ≈ 0.552 /ms y la de cierre 0.125 · e^(−65/80) ≈ 0.0554 /ms, así que el equilibrio es 0.552 / 0.607 ≈ 0.909. La conductancia tiende a 36 · 0.909⁴ ≈ 24.5 mS/cm², el valor de la sección 10.
10. C · ΔV = 1 µF/cm² · 106 mV = 106 nC/cm², es decir 1.06 · 10⁻⁷ C/cm², que entre 1.6 · 10⁻¹⁹ C dan unos 6.6 · 10¹¹ iones por centímetro cuadrado. Con 1,400 nC/cm² serían unos 8.8 · 10¹², trece veces más. Aun así, comparado con los iones que hay dentro de un axón grande, es una fracción diminuta, y por eso una espiga no cambia de manera apreciable las concentraciones, como ya calculó la clase 01.

## 15. Conexión con la investigación
El formalismo de Hodgkin y Huxley es la base de casi todos los modelos detallados actuales. Simuladores como NEURON describen cada parte de una neurona con ecuaciones de este tipo, y proyectos de reconstrucción de la corteza los usan con decenas de tipos de canales. Cuando se descubre un canal nuevo o una mutación que causa epilepsia, se describe con sus propias α y β. El precio es el costo: cuatro ecuaciones acopladas y un paso de tiempo pequeño por neurona. Por eso la próxima clase reduce el modelo a dos variables, que además se pueden dibujar en un plano.

La pregunta que Bernstein dejó abierta, qué hace que la membrana se vuelva selectiva, tiene hoy una respuesta atómica. Roderick MacKinnon y su grupo obtuvieron en 1998 la estructura de un canal de potasio bacteriano con cristalografía de rayos X, y mostraron el filtro de selectividad, un pasillo estrecho de átomos de oxígeno que imita la capa de agua que rodea a un ion de potasio y deja pasar a ese ion y no al sodio, que es más pequeño. Le valió el Nobel de 2003. Desde entonces, la criomicroscopía electrónica ha resuelto las estructuras de canales de sodio humanos y de las partes que se mueven con el voltaje, y se puede comparar cada compuerta de Hodgkin y Huxley con un movimiento real de la proteína.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Bernstein, *Elektrobiologie* (1912), en Internet Archive](https://archive.org/details/elektrobiologied00bern) — el libro completo; la teoría de la membrana está en el capítulo quinto, y los pasajes de la lectura en las pp. 94 y 104–105 (alemán).

**Gratuitos**

- [Hodgkin y Huxley (1952), artículo original en PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC1392413/) — la parte final compara el modelo con las espigas medidas (inglés).
- [Gerstner et al., *Neuronal Dynamics*, capítulo 2](https://neuronaldynamics.epfl.ch/online/index.html) — canales iónicos y el modelo de Hodgkin–Huxley (inglés).

**Libro comercial opcional**

- [Dayan y Abbott, *Theoretical Neuroscience*](https://mitpressbookstore.mit.edu/book/9780262541855) — el capítulo 5 deriva el modelo y sus variantes.
