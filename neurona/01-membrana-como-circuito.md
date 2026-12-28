---
title: "01 · La membrana como circuito"
layout: default
nav_order: 1
permalink: /neurona/membrana-como-circuito/
parent: "01 · La neurona como sistema dinámico"
---
# 01 · La membrana como circuito

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 5 y la segunda la lectura y las secciones 7 a 10.

**Requisitos previos:** derivadas y la función exponencial; Python básico.

**Herramientas:** papel y calculadora; Python opcional.

## Cómo leer esta clase

Las secciones 1 a 5 construyen el modelo más sencillo de una neurona: una membrana que se comporta como un capacitor y una resistencia, con su ecuación, su solución exacta y su simulación. Haz a mano los números de la sección 3 antes de correr el código. La sección 6 es una lectura de Luigi Galvani, de 1791, donde aparece por primera vez la idea de que la fibra viva es una "botella de Leyden", es decir, un capacitor. Las secciones 7 a 10 completan el cuadro con lo que Galvani no sabía: de dónde sale el potencial de reposo, cuánta carga mueve una espiga, cómo se miden la resistencia y la constante de tiempo en el laboratorio y cuándo deja de bastar un solo voltaje para toda la neurona. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Explicar de dónde viene el potencial de reposo de una neurona.
- Representar la membrana como un circuito con un capacitor y una resistencia.
- Escribir la ecuación diferencial del voltaje de una membrana pasiva.
- Calcular el voltaje de equilibrio y la constante de tiempo.
- Simular la ecuación con el método de Euler y compararla con la solución exacta.
- Leer el texto de Galvani sobre la electricidad animal y separar lo que acertó de lo que no.
- Calcular potenciales de equilibrio con la ecuación de Nernst y el potencial de reposo con la de Goldman, Hodgkin y Katz.
- Estimar cuánta carga y cuántos iones mueve un cambio de voltaje.
- Medir la resistencia de entrada y la constante de tiempo a partir de una curva de voltaje.
- Explicar qué es la constante de longitud y cuándo la neurona deja de comportarse como un punto.

## 1. Intuición biológica: una membrana que separa cargas

Una neurona está envuelta por una membrana delgada que separa dos soluciones con iones disueltos: dentro abunda el potasio (K⁺) y fuera, el sodio (Na⁺) y el cloruro (Cl⁻). Unas proteínas, las bombas de sodio y potasio, mantienen esas diferencias de concentración gastando energía. Otras, los **canales iónicos**, dejan pasar ciertos iones.

En reposo, la membrana deja pasar sobre todo potasio. El potasio tiende a salir a favor de su concentración, y cada ion que sale deja el interior un poco más negativo. El equilibrio entre esa tendencia y la atracción eléctrica produce un **potencial de reposo** de alrededor de −70 mV: el interior es más negativo que el exterior. El valor exacto depende del tipo de neurona y suele estar entre −60 y −80 mV.

Todo el módulo trata de cómo cambia ese voltaje cuando llega corriente a la neurona.

Conviene tener una idea de las escalas. La membrana mide unos 4 nanómetros de grosor, unas diez mil veces menos que el cuerpo de una neurona típica, que mide de 10 a 30 micras. Un voltaje de 70 mV a través de un espesor tan pequeño es un campo eléctrico enorme, de unos 17 millones de voltios por metro, varias veces mayor que el que hace saltar una chispa en el aire. Lo que impide que la membrana se perfore es que los lípidos son un aislante excelente. Las bombas de sodio y potasio, por su parte, consumen una parte notable de la energía del cerebro, que a su vez gasta cerca de la quinta parte de la energía del cuerpo en reposo: mantener cargada la membrana es caro.

## 2. El modelo: un capacitor y una resistencia en paralelo

Como primera aproximación, la membrana se comporta como un circuito eléctrico sencillo:

- La bicapa de lípidos separa cargas como un **capacitor**, de capacitancia C. Para cambiar su voltaje hay que moverle carga, y eso toma tiempo.
- Los canales siempre abiertos dejan escapar corriente como una **resistencia** R, llamada resistencia de membrana o de fuga.
- Esa corriente de fuga empuja el voltaje hacia un valor fijo, el **potencial de reposo** o de fuga, E_L.
- Un experimentador, o una sinapsis, puede inyectar una corriente externa I.

Con la ley de Ohm y la definición de capacitancia, la conservación de la carga da:

$$
C\,\frac{dV}{dt} = -\frac{V - E_L}{R} + I
$$

Multiplicando por R y llamando **τ = R·C** a la constante de tiempo:

$$
\tau\,\frac{dV}{dt} = -(V - E_L) + R\,I
$$

Léela término a término. Si V está por encima de E_L, el primer término es negativo y el voltaje baja; si está por debajo, sube: la fuga siempre lo devuelve al reposo. El término R·I empuja el voltaje en la dirección de la corriente. Este modelo se llama **membrana pasiva** porque todavía no incluye los canales que producen el potencial de acción.

Vale la pena ver de dónde sale cada término. La corriente que carga el capacitor es C · dV/dt, porque la carga de un capacitor es Q = C · V y la corriente es la tasa de cambio de la carga. La corriente que se escapa por la resistencia es (V − E_L)/R, por la ley de Ohm aplicada a la diferencia entre el voltaje y el potencial de fuga. Y la conservación de la carga dice que lo que entra, I, tiene que repartirse entre lo que carga el capacitor y lo que se escapa. Esa frase, escrita con símbolos, es la ecuación. Toda la neurociencia de modelos de este curso consiste en añadir términos a la derecha: más corrientes, cada una con su propia regla.

## 3. Equilibrio y constante de tiempo

Con una corriente constante, el voltaje deja de cambiar cuando dV/dt = 0. Despejando:

$$
V_\infty = E_L + R\,I
$$

Usaremos estos valores típicos durante todo el módulo:

<table header-row="true">
<tr>
<td>Parámetro</td>
<td>Valor</td>
</tr>
<tr>
<td>E_L</td>
<td>−70 mV</td>
</tr>
<tr>
<td>R</td>
<td>10 MΩ</td>
</tr>
<tr>
<td>C</td>
<td>1 nF</td>
</tr>
<tr>
<td>τ = R·C</td>
<td>10 ms</td>
</tr>
</table>

Con I = 1.5 nA, R·I = 15 mV y el voltaje se estabiliza en V∞ = −70 + 15 = −55 mV.

¿Qué tan rápido llega? Si parte del reposo cuando se enciende la corriente, la solución exacta de la ecuación es:

$$
V(t) = E_L + R\,I\left(1 - e^{-t/\tau}\right)
$$

Puedes comprobarla derivando: dV/dt = (R·I/τ) · e^(−t/τ), y al sustituir en la ecuación ambos lados coinciden. Después de un tiempo τ el voltaje ha recorrido 1 − e⁻¹ ≈ 63 % del camino: en t = 10 ms vale −70 + 15 · 0.632 ≈ −60.5 mV. Después de 5τ está prácticamente en el equilibrio. La constante de tiempo dice cuánto tarda la membrana en **olvidar** su estado anterior; por eso suma entradas que llegan juntas en el tiempo y no las que llegan separadas.

La ecuación también dice qué pasa con una entrada muy breve. Si la corriente dura un tiempo mucho menor que τ, el capacitor no tiene tiempo de descargarse mientras tanto, y el voltaje sube de golpe una cantidad igual a la carga inyectada dividida entre C. Después decae hacia el reposo con la misma constante de tiempo. Las sinapsis rápidas se comportan aproximadamente así, y la sección 9 usa esta idea para calcular cómo se suman dos entradas.

## 4. Simulación: el método de Euler

Casi ninguna ecuación de neurociencia tiene una solución exacta tan simple. Necesitamos simularlas. La idea más directa sale de la definición de derivada: si dV/dt es la tasa de cambio, en un intervalo pequeño Δt el voltaje cambia aproximadamente Δt · dV/dt.

$$
\begin{aligned}
V(t + \Delta t) &\approx V(t) + \Delta t\,\frac{dV}{dt} \\
&= V(t) + \Delta t\,\frac{-\bigl(V(t) - E_L\bigr) + R\,I}{\tau}
\end{aligned}
$$

Repetimos ese paso miles de veces. Es el **método de Euler**: sencillo, fácil de leer y suficiente si Δt es pequeño comparado con τ. Con Δt = 0.1 ms damos 100 pasos por cada constante de tiempo.

Se puede ver con una cuenta por qué el paso tiene que ser pequeño. Si llamas D a la distancia al equilibrio, V − V∞, un paso de Euler la multiplica por 1 − Δt/τ. Mientras ese número esté entre 0 y 1, la distancia se encoge en cada paso, como debe. Si Δt es mayor que τ, el número es negativo y la distancia cambia de signo en cada paso: la simulación salta de un lado al otro del equilibrio. Si Δt es mayor que 2τ, el número es menor que −1 y la distancia crece: la simulación explota. La solución exacta, en cambio, multiplica la distancia por e^(−Δt/τ), que siempre está entre 0 y 1. Para esta ecuación se puede usar esa regla directamente, V(t + Δt) = V∞ + (V(t) − V∞) · e^(−Δt/τ), y se obtiene un método exacto con cualquier paso, llamado **Euler exponencial**. Muchos simuladores de redes de neuronas lo usan por eso.

## 5. Ejemplo en Python sin dependencias

```python
import math

E_L, R, tau = -70.0, 10.0, 10.0  # mV, MΩ, ms
I = 1.5                          # nA
dt, T = 0.1, 50.0                # ms

V = E_L
for paso in range(1, int(round(T / dt)) + 1):
    dVdt = (-(V - E_L) + R * I) / tau
    V = V + dt * dVdt
    t = paso * dt
    if paso in (100, 200, 500):  # t = 10, 20 y 50 ms
        exacto = E_L + R * I * (1 - math.exp(-t / tau))
        print(f"t={t:4.0f} ms  Euler={V:7.2f}  exacto={exacto:7.2f}")

# t=  10 ms  Euler= -60.49  exacto= -60.52
# t=  20 ms  Euler= -57.01  exacto= -57.03
# t=  50 ms  Euler= -55.10  exacto= -55.10
```

La diferencia entre Euler y la solución exacta es de unas centésimas de milivoltio. Si aumentas dt a 1 ms el error crece; si dt supera τ, la simulación oscila alrededor del equilibrio, y si supera 2τ, diverge. Elegir el paso de integración es la primera decisión de cualquier simulación; más adelante veremos métodos más precisos, como Runge–Kutta.

## 6. Lectura: Galvani y la botella de Leyden

**Contexto.** En 1791 Luigi Galvani, profesor de anatomía en Bolonia, publicó en latín un comentario de casi sesenta páginas sobre las fuerzas de la electricidad en el movimiento muscular. Llevaba más de diez años haciendo experimentos con ranas preparadas: una pata con su nervio, que se contraía cuando saltaba una chispa en una máquina eléctrica cercana, cuando estallaba un rayo durante una tormenta o cuando se unían el nervio y el músculo con un arco de metal. De ahí sacó la conclusión que da su fama al texto: los animales tienen una electricidad propia, que él llamó "animal". En la cuarta parte, la de las conjeturas, intenta imaginar dónde está guardada esa electricidad. El único aparato que conocía capaz de guardar carga era la botella de Leyden, un frasco de vidrio forrado de metal por dentro y por fuera, que hoy llamaríamos un capacitor. Galvani propone que cada fibra muscular es una pequeña botella de Leyden. Es la primera vez que alguien describe un tejido vivo como un circuito, y la idea, corregida en casi todos sus detalles, es la de esta clase.

> Por los hechos conocidos e investigados hasta ahora, me parece que queda suficientemente establecido que en los animales reside una electricidad, a la que, con Bartoloni y otros, nos hemos permitido dar el nombre genérico de "animal". Está contenida, si no en todas, sí en la mayoría de las partes de los animales, pero se hace notar sobre todo en los músculos y en los nervios. […] De ello parece seguirse ante todo dos cosas: que en estas partes hay una electricidad doble, una positiva, como hay que suponer, y otra negativa, y que una es por naturaleza enteramente distinta de la otra; y en segundo lugar, que en el equilibrio no hay movimiento, ni salida de electricidad, ni ningún fenómeno de contracción muscular.
>
> […] Es natural sospechar que el músculo es la sede propia de la electricidad que hemos descubierto, y que el nervio funciona solo como conductor. Admitido esto, quizá sería acertada la hipótesis de que la fibra muscular es, en cierto modo, una pequeña botella de Leyden, u otro cuerpo eléctrico semejante, cargado con una electricidad doble y opuesta, y que el nervio es comparable al conductor de la botella, de modo que todo el músculo se compararía con una batería de botellas de Leyden; con esto quizá no se andaría muy lejos de la verdad.
>
> […] Mucho menos podrá alguien negar la electricidad doble en una misma fibra muscular si ha visto claramente que esa fibra tiene superficies opuestas entre sí, una externa y otra interna […]
>
> Pues o bien los nervios, como creen algunos, son aislantes, y entonces no pueden funcionar en absoluto como conductores, o bien son conductores; ¿cómo podrá entonces suceder que el fluido eléctrico animal se mantenga en ellos y no se pierda ni se reparta por las partes vecinas? Esta objeción y esta dificultad se resolverán fácilmente si se imagina que los nervios están huecos por dentro, o al menos compuestos de una materia apta para el movimiento del fluido eléctrico, y que por fuera están provistos de una sustancia aceitosa u otra semejante, que impide la dispersión y la difusión del fluido eléctrico que corre por ellos. Tal estructura y composición de los nervios hará que puedan funcionar de dos maneras a la vez: conducir el fluido eléctrico nervioso y evitar que se difunda.
>
> — Luigi Galvani, "De viribus electricitatis in motu musculari commentarius", *De Bononiensi Scientiarum et Artium Instituto atque Academia Commentarii* 7 (1791), cuarta parte, pp. 394–399 (traducción propia desde la versión alemana editada por Arthur von Oettingen en 1894; el original está en latín)

**Preguntas guía.**

1. Galvani habla de dos electricidades opuestas en una misma fibra, una en la superficie interna y otra en la externa. ¿Qué cantidad de la sección 2 corresponde a esa separación de cargas?
2. Dice que "en el equilibrio no hay movimiento". En la ecuación de la membrana pasiva, ¿qué es el equilibrio y qué hace que el voltaje se mueva?
3. La botella de Leyden de Galvani se carga con una máquina eléctrica. ¿Qué carga la "botella" de una neurona real? Usa la sección 1.
4. Su descripción del nervio, un interior que conduce rodeado de una sustancia aceitosa que aísla, ¿a qué estructura de las neuronas reales se parece? ¿Qué problema le resuelve?
5. ¿En qué se equivocaba Galvani? Piensa en dónde está la carga y en qué la mueve.

**Comentario.** La intuición de Galvani tiene una parte que sobrevivió intacta y otra que no. Lo que sobrevivió es la idea de que la fibra viva es un aparato que separa cargas con una superficie interna y otra externa, como las dos hojas de metal de una botella de Leyden. Eso es exactamente lo que la sección 2 llama capacitor, y la membrana de una neurona cumple ese papel con una precisión asombrosa: dos capas de lípidos de unos 4 nanómetros de grosor separan el líquido de dentro del de fuera, y guardan en sus caras una pequeña cantidad de carga positiva de un lado y negativa del otro. Galvani también intuyó que un tejido que conduce tiene que estar aislado para no perder lo que transporta, y su "sustancia aceitosa" anticipa la mielina, la vaina de lípidos que envuelve muchos axones y que se describió con el microscopio décadas después.

Lo que no sobrevivió es el mecanismo. Galvani pensaba en un fluido eléctrico que se fabrica en el cerebro y se acumula en el músculo, como la electricidad que se acumula en un frasco frotado por una máquina. Hoy sabemos que la carga que se mueve no es un fluido especial, sino iones ordinarios, potasio y sodio sobre todo, y que lo que mantiene cargada la "botella" no es una máquina sino la diferencia de concentraciones entre dentro y fuera, que las bombas de la membrana reponen sin cesar. La sección 7 explica cómo una diferencia de concentraciones se convierte en un voltaje. El debate que el comentario de Galvani provocó con Alessandro Volta, que sostenía que la electricidad venía de los metales del arco y no del animal, llevó a Volta a construir la pila en 1800, y a Galvani y sus sucesores a probar, con experimentos sin metales, que el tejido sí produce corriente propia. Los dos tenían parte de razón.

La pregunta 2 merece una respuesta precisa, porque ahí la ecuación de la sección 2 dice algo más fino que Galvani. En la membrana pasiva sí hay corriente en el equilibrio: los iones siguen pasando por los canales de fuga, y las bombas los devuelven a su lado. Lo que no cambia es el voltaje, porque las corrientes se equilibran exactamente. Un equilibrio de este tipo, en el que las cosas se mueven pero el resultado neto es cero, se llama **estado estacionario**, y es el que describe el reposo de una neurona.

## 7. De dónde sale el potencial de reposo

La sección 1 dijo que el potencial de reposo viene de que la membrana deja pasar sobre todo potasio. Esa frase se puede convertir en un número.

Imagina una membrana que solo deja pasar potasio, con 140 milimolar de potasio dentro y 5 milimolar fuera. El potasio sale a favor de su concentración y deja el interior negativo. Pero conforme el interior se vuelve negativo, atrae al potasio de regreso. El voltaje en el que las dos tendencias se equilibran, en el que el flujo neto de potasio es cero, se llama **potencial de equilibrio** o **potencial de Nernst** del potasio, por Walther Nernst, que dedujo la fórmula en 1889 a partir de la termodinámica de las soluciones:

$$
E_{\text{ion}} = \frac{RT}{zF} \, \ln \frac{[\text{ion}]_{\text{fuera}}}{[\text{ion}]_{\text{dentro}}}
$$

Aquí R es la constante de los gases, T la temperatura absoluta, F la constante de Faraday y z la carga del ion, +1 para el potasio y el sodio y −1 para el cloruro. A la temperatura del cuerpo, 37 °C, el cociente RT/F vale 26.7 mV. Con los números de arriba:

- **Potasio:** 26.7 · ln(5/140) = 26.7 · (−3.33), unos −89 mV.
- **Sodio,** con 145 mM fuera y 12 mM dentro: 26.7 · ln(145/12), unos +67 mV.
- **Cloruro,** con 110 mM fuera, 10 mM dentro y z = −1: −26.7 · ln(11), unos −64 mV.

El potencial de reposo real, de −65 a −70 mV, no coincide con ninguno, porque la membrana deja pasar un poco de cada ion. David Goldman en 1943 y Alan Hodgkin y Bernard Katz en 1949 dieron la fórmula para ese caso, que pesa cada ion por su **permeabilidad**, la facilidad con que atraviesa la membrana:

$$
V_{\text{reposo}} = \frac{RT}{F} \, \ln \frac{p_K [K]_{\text{f}} + p_{Na} [Na]_{\text{f}} + p_{Cl} [Cl]_{\text{d}}}{p_K [K]_{\text{d}} + p_{Na} [Na]_{\text{d}} + p_{Cl} [Cl]_{\text{f}}}
$$

El cloruro aparece con fuera y dentro intercambiados porque su carga es negativa. Con las permeabilidades relativas que Hodgkin y Katz midieron en el axón del calamar, 1 para el potasio, 0.04 para el sodio y 0.45 para el cloruro, la fórmula da unos −67 mV. El potencial de reposo queda cerca del potasio porque el potasio es el que más pasa, pero el poco sodio que entra lo empuja unos 20 mV hacia arriba.

Esta es la pieza que le faltaba a Galvani. La "botella" de la neurona no se carga con una máquina: se carga sola, porque las concentraciones son distintas a cada lado y la membrana prefiere a unos iones sobre otros. El circuito de la sección 2 resume todo esto en dos números, el potencial de fuga y la resistencia de fuga. El potencial de fuga es el promedio pesado de los potenciales de Nernst, y la resistencia de fuga es el inverso de la suma de las conductancias de todos los canales abiertos en reposo.

## 8. Cuánta carga hace falta

Una pregunta natural es si el voltaje de la membrana cambia las concentraciones de los iones. La respuesta es que casi nada, y verlo con números ayuda a entender por qué el modelo del circuito funciona tan bien.

La membrana tiene una **capacitancia específica** casi igual en todas las células, cerca de 1 microfaradio por centímetro cuadrado, porque todas están hechas de la misma bicapa de lípidos con el mismo grosor. Hugo Fricke la estimó en 1925, Kenneth Cole y Howard Curtis la midieron con precisión en el axón del calamar a finales de la década de 1930, y es uno de los números más estables de la biología. Una neurona esférica de 20 micras de diámetro tiene un área de 4π · (10 μm)², unos 1.26 · 10⁻⁵ cm², así que su capacitancia es de unos 12.6 pF.

Para mover su voltaje 100 mV, lo que recorre un potencial de acción completo, hay que mover una carga Q = C · V = 12.6 pF · 0.1 V, unos 1.26 · 10⁻¹² coulombs. Dividida entre la carga de un ion, 1.6 · 10⁻¹⁹ coulombs, eso son unos 8 millones de iones. Parece mucho, pero dentro de esa célula hay unos 350 mil millones de iones de potasio. La carga que cambia el voltaje es una fracción de unas dos cienmilésimas del potasio total. Por eso las concentraciones se pueden tratar como constantes durante una espiga, y el potencial de fuga como un número fijo.

Hay otra consecuencia. La resistencia de la membrana también se puede medir por unidad de área: la **resistencia específica**, en ohmios por centímetro cuadrado, que en neuronas típicas está entre 1,000 y 50,000 Ω·cm². Si una célula es el doble de grande, su capacitancia se duplica y su resistencia se reduce a la mitad, porque tiene el doble de canales en paralelo. El producto, la constante de tiempo, no cambia: τ = R · C es igual a la resistencia específica por la capacitancia específica. Con 10,000 Ω·cm² y 1 μF/cm² sale τ = 10 ms, el valor de la tabla, para una célula de cualquier tamaño. La constante de tiempo es una propiedad de la membrana, no de la forma de la neurona.

## 9. Lo que se mide en el laboratorio

La ecuación de la membrana pasiva es la base de las primeras mediciones que se le hacen a una neurona. Un experimentador inyecta un pulso de corriente constante, por ejemplo −0.1 nA durante 100 ms, y registra el voltaje. De la curva salen dos números.

El primero es la **resistencia de entrada**. Cuando el voltaje se estabiliza, el cambio es R · I. Si el voltaje bajó 1 mV con −0.1 nA, la resistencia es 10 MΩ. Se usa una corriente pequeña y negativa para no acercarse al umbral de las espigas y para que los canales que dependen del voltaje, que la clase 04 estudia, no se abran.

El segundo es la **constante de tiempo**. La regla del 63 % de la sección 3 da una estimación rápida, pero hay un método mejor. Durante la subida, la distancia al equilibrio, V∞ − V(t), decae como R·I · e^(−t/τ). Si se dibuja el logaritmo de esa distancia contra el tiempo, se obtiene una recta de pendiente −1/τ. Ajustar una recta usa todos los puntos de la curva, no solo uno, y además sirve de prueba: si los puntos no caen sobre una recta, la membrana no es pasiva, o la neurona no es un solo compartimento, y la sección 10 explica por qué eso pasa a menudo.

La constante de tiempo también decide cómo se suman las entradas. Si cada sinapsis que llega mueve el voltaje 5 mV de golpe, dos entradas separadas por 2 ms dejan el voltaje en 5 · e^(−0.2) + 5, unos 9.1 mV sobre el reposo, porque la primera apenas ha empezado a decaer cuando llega la segunda. Dos entradas separadas por 30 ms dejan solo 5 · e^(−3) + 5, unos 5.25 mV: la primera ya se olvidó. Esta **suma temporal** es la razón por la que la sección 3 decía que la membrana suma lo que llega junto en el tiempo. Una neurona con τ grande integra entradas durante más tiempo; una con τ pequeño solo responde a entradas casi simultáneas, y actúa más como un detector de coincidencias.

## 10. Más allá de un punto: el cable

El modelo de esta clase trata a la neurona como un punto: un solo voltaje para toda la célula. Eso es razonable para el cuerpo celular, pero no para una dendrita larga y delgada, donde la corriente que entra en un extremo se va perdiendo por la membrana antes de llegar al otro. Para ese caso, el circuito se repite a lo largo de la dendrita: cada tramo corto tiene su capacitor y su resistencia de fuga, y los tramos se conectan entre sí por la resistencia del líquido interior.

El resultado es la **ecuación del cable**, que William Thomson, el futuro Lord Kelvin, dedujo en 1855 para el telégrafo submarino que se planeaba tender bajo el Atlántico. Un cable de cobre forrado de gutapercha y sumergido en el mar es un conductor rodeado de un aislante rodeado de otro conductor, como el nervio que imaginó Galvani, y Thomson mostró que una señal no viaja por él como una onda sino que se difunde, como el calor en una barra. Un resultado práctico de su análisis fue la "ley de los cuadrados": el retraso de la señal crece con el cuadrado de la longitud del cable. Hacia 1900, Ludimar Hermann y otros fisiólogos aplicaron las mismas ecuaciones a los nervios.

En estado estacionario, el voltaje a lo largo de un cable pasivo largo decae exponencialmente con la distancia, con una **constante de longitud**

$$
\lambda = \sqrt{\frac{R_m \, d}{4 R_i}},
$$

donde $$R_m$$ es la resistencia específica de la membrana, $$R_i$$ la resistividad del interior y d el diámetro. Para una dendrita de 2 micras de diámetro, con 20,000 Ω·cm² y 100 Ω·cm, λ vale 1 mm. Una entrada a 1 mm del cuerpo celular llega con un 37 % de su tamaño; a 3 mm, con un 5 %. Por eso la forma de una neurona importa, y por eso Wilfrid Rall, en las décadas de 1950 y 1960, desarrolló la teoría de cómo se suman las entradas en un árbol de dendritas. Este curso trata a la neurona como un punto, pero conviene saber que es una aproximación, y que la constante de longitud dice cuándo deja de ser buena.

## 11. Ejercicios
1. Una neurona tiene R = 50 MΩ y C = 0.2 nF. ¿Cuál es su constante de tiempo?
2. Con los parámetros de la tabla, ¿en qué voltaje se estabiliza la membrana si I = −0.5 nA?
3. Con I = 1.5 nA, ¿cuánto vale V en t = 5 ms según la solución exacta?
4. ¿Cuánto tiempo tarda el voltaje en recorrer la mitad del camino hacia V∞?
5. Comprueba que MΩ · nA da mV y que MΩ · nF da ms.
6. Si apagas la corriente cuando V = −55 mV, ¿qué hace el voltaje después? Escribe la solución.
7. Calcula el potencial de Nernst del sodio y del cloruro con las concentraciones de la sección 7. ¿Qué pasaría con el voltaje si la membrana dejara pasar solo sodio?
8. Una neurona esférica tiene 30 micras de diámetro. ¿Cuál es su capacitancia, si la específica es 1 μF/cm²? ¿Cuántos iones hay que mover para cambiar su voltaje 20 mV?
9. Dos entradas sinápticas mueven cada una el voltaje 5 mV de golpe, con τ = 10 ms. Calcula el voltaje máximo sobre el reposo si llegan separadas por 2 ms y si llegan separadas por 30 ms. Repite con τ = 2 ms.
10. Calcula la constante de longitud de una dendrita de 1 micra de diámetro, con 20,000 Ω·cm² y 100 Ω·cm. ¿Qué fracción de un voltaje constante llega a 1 mm de distancia?

## 12. Respuestas razonadas
1. τ = 50 · 0.2 = 10 ms.
2. V∞ = −70 + 10 · (−0.5) = −75 mV. Una corriente negativa **hiperpolariza** la membrana.
3. V = −70 + 15 · (1 − e^(−0.5)) ≈ −70 + 15 · 0.393 ≈ −64.1 mV.
4. 1 − e^(−t/τ) = 0.5 implica t = τ · ln 2 ≈ 6.93 ms.
5. Mega es 10⁶ y nano es 10⁻⁹: MΩ · nA = 10⁻³ V = 1 mV, y MΩ · nF = 10⁻³ s = 1 ms.
6. Sin corriente, el equilibrio vuelve a ser E_L. El voltaje decae exponencialmente: V(t) = −70 + 15 · e^(−t/τ), midiendo t desde que se apaga la corriente.
7. Para el sodio, 26.7 · ln(145/12) ≈ +66.6 mV. Para el cloruro, con z = −1, −26.7 · ln(110/10) ≈ −64.1 mV. Si la membrana dejara pasar solo sodio, el voltaje iría hacia +67 mV: el interior se volvería positivo. Eso es casi lo que pasa en el pico de un potencial de acción, cuando los canales de sodio se abren de golpe, como verás en la clase 04.
8. El área es 4π · (15 μm)², unos 2.83 · 10⁻⁵ cm², y la capacitancia unos 28.3 pF. La carga para 20 mV es 28.3 pF · 0.02 V ≈ 5.65 · 10⁻¹³ C, que entre 1.6 · 10⁻¹⁹ C da unos 3.5 millones de iones.
9. Con τ = 10 ms: separadas por 2 ms, 5 · e^(−0.2) + 5 ≈ 9.09 mV; separadas por 30 ms, 5 · e^(−3) + 5 ≈ 5.25 mV. Con τ = 2 ms: separadas por 2 ms, 5 · e^(−1) + 5 ≈ 6.84 mV; separadas por 30 ms, 5 · e^(−15) + 5, prácticamente 5 mV. Con la constante de tiempo pequeña, hasta 2 ms de separación son bastantes para perder dos tercios de la suma.
10. λ es la raíz de 20,000 · 10⁻⁴ / (4 · 100) cm, la raíz de 0.005 cm², unos 0.0707 cm, es decir 0.71 mm. A 1 mm llega una fracción e^(−1/0.707) ≈ 0.24, un poco menos de la cuarta parte. Una dendrita más delgada pierde la señal más rápido, porque la constante de longitud crece con la raíz del diámetro.

## 13. Conexión con la investigación
El modelo pasivo describe bien la respuesta de una neurona a corrientes pequeñas, y los experimentos con electrodos (*patch clamp*) miden R y τ de esta forma. Sus límites son claros: una neurona real tiene dendritas extensas donde el voltaje varía de un punto a otro, y canales que cambian con el voltaje. La próxima clase añade la pieza mínima que falta para producir espigas: un umbral.

Las medidas de la sección 9 siguen siendo las primeras que se reportan cuando se caracteriza un tipo de neurona. Bases de datos como la del Instituto Allen para la Ciencia del Cerebro registran, para miles de neuronas humanas y de ratón, la resistencia de entrada, la constante de tiempo y el potencial de reposo, medidos con el mismo protocolo de pulsos pequeños de corriente. Con esos tres números ya se pueden distinguir grandes familias de neuronas, y los modelos de las clases siguientes se ajustan a cada familia empezando por ellos. La ecuación de Nernst, por su parte, es la herramienta con la que se estudian enfermedades en las que cambian las concentraciones: cuando el potasio de fuera sube, como en una isquemia, el potencial de reposo se acerca al umbral y las neuronas se vuelven más excitables.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Galvani, "Abhandlung über die Kräfte der Electricität bei der Muskelbewegung" (versión alemana de 1894), en Internet Archive](https://archive.org/details/bub_gb_jh86AQAAIAAJ) — el comentario completo de 1791, con sus láminas; la cuarta parte contiene la hipótesis de la botella de Leyden (alemán).

**Gratuitos**

- [Gerstner, Kistler, Naud y Paninski, ](https://neuronaldynamics.epfl.ch/online/index.html)[*Neuronal Dynamics*](https://neuronaldynamics.epfl.ch/online/index.html) — libro en línea gratuito; el capítulo 1 desarrolla la membrana pasiva y el integra y dispara (inglés).
- [Neuromatch Academy: Computational Neuroscience](https://compneuro.neuromatch.io/) — curso abierto con cuadernos de Python; el tutorial de modelos de neurona simula esta misma ecuación (inglés).

**Libros comerciales opcionales**

- [Dayan y Abbott, ](https://mitpressbookstore.mit.edu/book/9780262541855)[*Theoretical Neuroscience*](https://mitpressbookstore.mit.edu/book/9780262541855) — el capítulo 5 trata la membrana y los modelos de neurona.
- [Kandel et al., ](https://www.mheducation.com/highered/mhp/product/principles-neural-science-sixth-edition.html)[*Principles of Neural Science*](https://www.mheducation.com/highered/mhp/product/principles-neural-science-sixth-edition.html)[, 6.ª ed.](https://www.mheducation.com/highered/mhp/product/principles-neural-science-sixth-edition.html) — referencia de biología para el potencial de reposo y los canales iónicos. Ambos son complementarios.
