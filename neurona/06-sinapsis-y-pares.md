---
title: "06 · Sinapsis y pares de neuronas"
layout: default
nav_order: 6
permalink: /neurona/sinapsis-y-pares/
parent: "01 · La neurona como sistema dinámico"
---
# 06 · Sinapsis y pares de neuronas

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** clases 02 y 04 (corriente = conductancia × fuerza impulsora).

**Herramientas:** papel y calculadora; Python recomendado.

## Cómo leer esta clase

Las secciones 1 a 6 construyen una sinapsis química con un modelo de conductancia y conectan dos neuronas LIF, primero con excitación y luego con inhibición. Haz a mano las cuentas de las secciones 3 y 6 antes de correr el código de la sección 7. La sección 8 es una lectura de Claude Bernard, de 1864, con los experimentos sobre el curare que mostraron por primera vez que entre el nervio y el músculo hay un punto de paso que se puede bloquear. Las secciones 9 a 12 añaden lo que el modelo simple deja fuera: la liberación en cuantos, el receptor NMDA, la depresión sináptica y las sinapsis eléctricas. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Describir una sinapsis química como una conductancia que se abre con cada espiga presináptica.
- Distinguir sinapsis excitadoras e inhibidoras por su potencial de reversión.
- Simular un potencial postsináptico y explicar por qué las entradas se suman de forma menos que lineal.
- Conectar dos neuronas LIF y estimar cuándo una hace disparar a la otra.
- Explicar por qué la inhibición puede frenar una neurona sin bajar mucho su voltaje.
- Leer los experimentos de Bernard con el curare y localizar en ellos la sinapsis.
- Calcular la respuesta media y la probabilidad de falla de una sinapsis con el modelo binomial.
- Explicar por qué el receptor NMDA detecta coincidencias entre dos neuronas.
- Simular la depresión sináptica y explicar por qué limita lo que transmite una sinapsis.
- Describir una sinapsis eléctrica y calcular su coeficiente de acoplamiento.

## 1. Qué pasa en una sinapsis

Cuando una espiga llega al final del axón de la neurona **presináptica**, se liberan moléculas de neurotransmisor que cruzan un espacio de unos 20 nm y se unen a receptores de la neurona **postsináptica**. Muchos de esos receptores son canales iónicos: al unirse el transmisor, se abren durante unos milisegundos y luego se cierran.

Para el modelo, lo que importa es eso: cada espiga presináptica abre una conductancia que después decae. El tipo de ion que deja pasar el canal decide su efecto:

- **Excitadora** (glutamato, receptores AMPA): deja pasar sodio y potasio; su reversión es E_exc ≈ 0 mV, muy por encima del reposo, así que empuja el voltaje hacia arriba.
- **Inhibidora** (GABA, receptores GABA_A): deja pasar cloruro; su reversión es E_inh ≈ −80 mV, por debajo del umbral, así que empuja hacia abajo o sujeta el voltaje.

Todo esto ocurre muy rápido y en un espacio diminuto. Desde que la espiga llega a la terminal hasta que empieza la respuesta pasa alrededor de medio milisegundo, el **retraso sináptico**, casi todo dedicado a que entre calcio en la terminal y las vesículas se fusionen con la membrana. Cada vesícula lleva unos pocos miles de moléculas de transmisor, que cruzan el espacio sináptico en microsegundos. Una neurona de la corteza recibe del orden de diez mil sinapsis, y la mayor parte del trabajo del cerebro consiste en sumar y comparar esas entradas.

## 2. El modelo de conductancia

Usamos la misma forma que en Hodgkin–Huxley, ahora con el signo de corriente entrante de la clase 02:

$$
I_{\text{sin}}(t) = g(t)\,(E_{\text{sin}} - V), \qquad \frac{dg}{dt} = -\frac{g}{\tau_s}
$$

Además, g salta en Δg con cada espiga presináptica.

Δg es el **peso sináptico**. Lo medimos en microsiemens (µS) para que las unidades del curso sigan cerrando: µS · mV = nA. Tomamos τ_s = 5 ms. La neurona postsináptica es el LIF de la clase 02 (E_L = −70 mV, R = 10 MΩ, τ = 10 ms, umbral −50 mV, reinicio −70 mV) con la corriente sináptica sumada a la externa:

$$
\tau\,\frac{dV}{dt} = -(V - E_L) + R\,(I_{\text{ext}} + I_{\text{sin}})
$$

El salto instantáneo seguido de un decaimiento exponencial es la versión más simple. En una sinapsis real la conductancia sube en unas décimas de milisegundo y baja después, y muchos modelos usan una suma de dos exponenciales, o la "función alfa" que Wilfrid Rall propuso en 1967, para describir la subida. Los tiempos de decaimiento también cambian mucho según el receptor: unos 2 ms para los AMPA, de 5 a 10 ms para los GABA_A y de decenas a cientos de milisegundos para los NMDA de la sección 10. Usamos 5 ms como un valor intermedio que hace las cuentas fáciles.

## 3. Un potencial postsináptico

Una sola espiga excitadora con Δg = 0.01 µS (10 nS), con la neurona en reposo, produce un **potencial postsináptico excitador** (PEPS) de **1.73 mV**, con su máximo unos 6.7 ms después de la espiga. Es un tamaño realista: en la corteza, un PEPS individual suele medir entre 0.5 y 2 mV. Para pasar de −70 a −50 mV hacen falta muchas entradas juntas.

Ejemplo a mano: justo después de la espiga, la corriente es 0.01 µS · (0 − (−70)) mV = 0.7 nA. Si esa corriente se mantuviera, la membrana subiría hacia R · I = 7 mV, pero dura poco: la conductancia cae a la mitad en unos 3.5 ms y la membrana solo recorre una parte del camino.

Otra manera de verlo es contar la carga. La conductancia total, sumada sobre todo el tiempo, es Δg · τₛ = 0.01 · 5 = 0.05 µS·ms. Con una fuerza impulsora de unos 70 mV, la carga que entra es de unos 3.5 pC. La capacitancia de la neurona es τ / R = 10 ms / 10 MΩ = 1 nF, así que esa carga, si nada se escapara, subiría el voltaje 3.5 mV. El PEPS real mide la mitad, 1.73 mV, porque mientras la carga entra la fuga ya la va sacando: τₛ y τ son del mismo orden, y ninguna de las dos gana claramente.

## 4. Suma menos que lineal

¿Qué pasa con varias entradas simultáneas?

| Entradas simultáneas | PEPS (mV) | n × 1.73 |
|---|---|---|
| 1 | 1.73 | 1.73 |
| 2 | 3.41 | 3.46 |
| 4 | 6.60 | 6.92 |
| 8 | 12.41 | 13.84 |

Ocho entradas dan menos de ocho veces una. La razón está en la fuerza impulsora: cuanto más sube V, más se acerca a E_exc = 0 mV y menos corriente pasa por cada canal abierto. Es una diferencia importante con los modelos que tratan la sinapsis como una corriente fija.

En un modelo de corriente, ocho entradas darían exactamente 13.84 mV, ocho veces 1.73. La diferencia de 1.4 mV parece pequeña, pero crece con el número de entradas y con lo cerca que esté el voltaje del potencial de reversión. En una neurona real el efecto depende también de dónde llegan las entradas: dos sinapsis en la misma rama delgada de una dendrita comparten el mismo voltaje local y se saturan mucho más que dos sinapsis en ramas distintas, que se suman casi linealmente. Rall estudió estas reglas con la teoría del cable de la clase 01.

## 5. Inhibición: poco voltaje, mucho efecto

La misma espiga con una sinapsis inhibidora (E_inh = −80 mV) hace algo muy distinto según el voltaje de partida:

- desde el reposo, −70 mV: el **PIPS** (potencial postsináptico inhibidor) mide solo −0.25 mV, porque la fuerza impulsora es de 10 mV;
- desde −60 mV: mide −0.50 mV, con una fuerza impulsora de 20 mV.

Parece poco, pero mientras la conductancia inhibidora está abierta la membrana tiene más canales por donde perder carga: su resistencia efectiva baja y cualquier excitación produce menos cambio de voltaje. A este efecto se le llama **inhibición por derivación** (*shunting*). Lo veremos en la red de la sección 6.

El potencial de reversión de la inhibición no es una constante de la naturaleza, sino que depende de cuánto cloruro hay dentro de la célula. En las neuronas maduras la concentración de cloruro interna es baja y el potencial queda cerca de −80 mV. En las neuronas inmaduras, en cambio, el cloruro interno es más alto y el GABA despolariza: Yehezkel Ben-Ari y sus colaboradores lo mostraron en 1989 en el hipocampo de ratas recién nacidas. El mismo transmisor puede así excitar o inhibir según el estado de la célula, y en el modelo eso se reduce a cambiar un número, E_inh.

## 6. Un par de neuronas

Conectamos dos neuronas. A recibe 3 nA constantes y, como en la clase 02, dispara cada 11 ms (90 Hz). B solo recibe las espigas de A.

| Peso A → B (µS) | Frecuencia de B (Hz) |
|---|---|
| 0.05 | 0 |
| 0.07 | 0 |
| 0.08 | 29 |
| 0.10 | 67 |

Una forma de entenderlo es la **conductancia media**: ⟨g⟩ = Δg · tasa · τ_s. Con Δg = 0.08 µS, ⟨g⟩ = 0.08 · (1 / 11) · 5 ≈ 0.036 µS. Si g fuera constante, B se asentaría en

$$
V = \frac{E_L + R\,\langle g\rangle\,E_{\text{exc}}}{1 + R\,\langle g\rangle} = \frac{-70}{1.36} \approx -51.3\ \text{mV}
$$

justo por debajo del umbral. B dispara de todos modos porque g no es constante: sube en cada espiga de A y las fluctuaciones alrededor de la media cruzan el umbral. Con Δg = 0.1 µS la media ya queda en ≈ −48.1 mV y B dispara con regularidad.

Ahora invertimos el papel de la sinapsis: B recibe 2.5 nA propios (62 Hz sin entrada) y A la **inhibe**.

| Peso A → B inhibidor (µS) | Frecuencia de B (Hz) |
|---|---|
| 0 | 62 |
| 0.01 | 54 |
| 0.02 | 45 |
| 0.05 | 0 |

Un PIPS de una fracción de milivoltio desde el reposo basta para quitarle a B una parte importante de sus espigas: mientras B sube hacia el umbral, la fuerza impulsora de la inhibición crece y la derivación le roba corriente.

Es tentador pensar que la derivación divide la respuesta de la neurona, como si bajara la ganancia de su curva f–I. Para neuronas que disparan, el efecto suele parecerse más a una resta: la inhibición mueve la curva f–I hacia corrientes mayores sin cambiar mucho su pendiente. Gary Holt y Christof Koch lo explicaron en 1997: cuando la neurona dispara, su voltaje pasa casi todo el tiempo entre el reinicio y el umbral, y en ese rango la corriente inhibidora es casi constante. Para dividir de verdad hacen falta otros ingredientes, como el ruido de muchas entradas a la vez.

## 7. Ejemplo en Python sin dependencias

```python
E_L, R, tau = -70.0, 10.0, 10.0   # mV, MΩ, ms (lo mismo que en la clase 02)
V_umbral, V_reinicio = -50.0, -70.0
tau_s, dt = 5.0, 0.1              # ms

def postsinaptica(entradas, peso, E_sin, I_ext=0.0, T=1000.0):
    """entradas: tiempos de las espigas presinápticas (ms); peso en µS."""
    llegadas = {round(t / dt) for t in entradas}
    V, g = E_L, 0.0
    espigas, traza = [], []
    for paso in range(1, int(round(T / dt)) + 1):
        if paso in llegadas:
            g += peso                                  # salto de conductancia
        I_sin = g * (E_sin - V)                        # µS · mV = nA
        V += dt * (-(V - E_L) + R * (I_ext + I_sin)) / tau
        g -= dt * g / tau_s                            # decaimiento exponencial
        if V >= V_umbral:
            espigas.append(round(paso * dt, 1))
            V = V_reinicio
        traza.append(V)
    return espigas, traza

# Un PEPS: una espiga en t = 10 ms con 10 nS
_, tr = postsinaptica([10.0], 0.01, 0.0, T=60)
print(round(max(tr) - E_L, 2))                         # 1.73 (mV)

# Suma de entradas simultáneas: menos que lineal
for n in (1, 2, 4, 8):
    _, tr = postsinaptica([10.0], 0.01 * n, 0.0, T=60)
    print(n, round(max(tr) - E_L, 2))
# 1 1.73 / 2 3.41 / 4 6.6 / 8 12.41

# El mismo PIPS desde dos voltajes distintos (espiga en t = 100 ms)
for I in (0.0, 1.0):
    _, tr = postsinaptica([100.0], 0.01, -80.0, I_ext=I, T=160)
    print(round(tr[998], 2), round(min(tr[999:]) - tr[998], 2))
# -70.0 -0.25 / -60.0 -0.5

# Par de neuronas: A dispara cada 11 ms (LIF con 3 nA de la clase 02)
A = [11.0 * k for k in range(1, 91)]
for peso in (0.05, 0.07, 0.08, 0.1):
    print("excitación", peso, len(postsinaptica(A, peso, 0.0)[0]))
# 0.05 0 / 0.07 0 / 0.08 29 / 0.1 67
for peso in (0.0, 0.01, 0.02, 0.05):
    print("inhibición", peso, len(postsinaptica(A, peso, -80.0, I_ext=2.5)[0]))
# 0.0 62 / 0.01 54 / 0.02 45 / 0.05 0
```

`tr[998]` es el voltaje justo antes de que llegue la espiga en t = 100 ms: con I_ext = 1 nA, a esa hora la membrana ya se asentó en −60 mV.

## 8. Lectura: Claude Bernard y el curare

**Contexto.** Claude Bernard es una de las figuras fundadoras de la fisiología experimental: a él se deben la idea del "medio interior", que el cuerpo mantiene constante, y el estudio de la función del hígado en el azúcar de la sangre. En 1844 recibió unas flechas envenenadas con curare, el veneno que algunos pueblos de la Amazonia y de la Guayana preparaban con lianas, y durante veinte años lo usó como un instrumento. Su idea, que expone al principio de su ensayo, era que un veneno que mata de una manera muy precisa sirve para separar las piezas de la "máquina viva". El ensayo apareció en 1864 en la *Revue des deux Mondes*, una revista para un público culto, y Bernard lo reunió en 1878, el año de su muerte, en el libro *La Science expérimentale*. Los pasajes que siguen describen sus dos experimentos decisivos con ranas.

> En el mes de junio de 1844 hice mi primer experimento con el curare: introduje bajo la piel del lomo de una rana un pequeño fragmento de curare seco y observé al animal. En los primeros momentos, la rana iba y saltaba como antes, con la mayor agilidad; después se quedó tranquila. Al cabo de cinco minutos, las patas delanteras cedieron, y el cuerpo se aplanó y se hundió poco a poco. A los siete minutos la rana estaba muerta, es decir, se había vuelto blanda, flácida, y el pellizco de la piel ya no le provocaba ninguna reacción vital.
>
> […]
>
> Al abrir la rana envenenada, vi que su corazón seguía latiendo. Su sangre enrojecía al aire y presentaba sus propiedades fisiológicas normales. Me serví después de la electricidad como el excitante más adecuado para despertar y provocar la reacción fisiológica de los elementos nerviosos y musculares. Actuando directamente sobre los músculos, el excitante eléctrico producía contracciones violentas en todas las partes del cuerpo; pero actuando sobre los nervios mismos ya no había ninguna reacción. Los nervios, es decir, los tubos nerviosos que los componen, estaban pues completamente muertos, mientras que los demás elementos orgánicos de los músculos, de la sangre, de las mucosas, etc., estaban muy vivos y conservaban todavía sus propiedades fisiológicas durante un gran número de horas, como se ve sobre todo en los animales de sangre fría.
>
> […]
>
> En una rana muy vivaz intercepté el paso de la sangre arterial a las patas traseras mediante la ligadura de las arterias, cuidando mucho de dejar intactos los nervios que comunican esos miembros con la médula espinal. Después de esta operación, la rana había conservado toda su agilidad, y saltaba y nadaba como de costumbre. Entonces la envenené introduciéndole un pequeño fragmento de curare bajo la piel del lomo. A los cinco minutos la rana se hundió, sus patas delanteras, que habían perdido su fuerza, se separaron, y la mandíbula inferior del animal descansaba sobre la mesa. A los siete u ocho minutos la rana estaba muerta e inmóvil. Cuando se pellizcaba la piel de la cabeza, del cuerpo o de las patas delanteras, no había ningún movimiento ni ninguna reacción vital en esas partes envenenadas; pero la rana agitaba enseguida con violencia sus dos patas traseras, que habían quedado protegidas del envenenamiento por la ligadura de las arterias. Este resultado era constante, aun con los más ligeros pinchazos en la parte envenenada del cuerpo. Cuando se ponía la rana en el agua y se excitaba una parte cualquiera de su cuerpo, nadaba perfectamente con sus dos patas traseras, que empujaban por delante al resto del cuerpo, completamente inmóvil, aunque sensible.
>
> — Claude Bernard, "Études physiologiques sur quelques poisons américains. Le curare", en *La Science expérimentale*, París, Baillière, 1878, pp. 285–287 y 293–295 (traducción propia desde el francés)

**Preguntas guía.**

1. En el primer experimento, ¿qué tres partes del sistema prueba Bernard por separado con la electricidad? ¿Cuál falla?
2. En el segundo experimento, las patas traseras se mueven cuando se pellizca la cabeza, que está envenenada. ¿Qué le dice eso sobre los nervios sensitivos, la médula espinal y los nervios motores de la cabeza?
3. Bernard concluye que los nervios motores están "muertos". ¿Qué otra explicación es compatible con el primer experimento, si el veneno actuara justo en el punto donde el nervio toca al músculo?
4. ¿Por qué la ligadura de las arterias protege a las patas traseras, si los nervios siguen conectados?
5. Un animal envenenado con curare muere por asfixia con el corazón latiendo. ¿Cómo se podría mantener vivo hasta que el veneno se elimine?

**Comentario.** Los experimentos de Bernard son un ejemplo perfecto de disección funcional. El primero separa el nervio del músculo: el músculo responde a la electricidad, pero el nervio no logra hacerlo contraer. El segundo muestra que el veneno no afecta la sensibilidad ni la médula, porque un pellizco en la cabeza envenenada viaja por los nervios sensitivos, pasa por la médula y llega a las patas protegidas. Lo único que falla es el paso del nervio motor al músculo, y solo donde llegó la sangre envenenada.

La respuesta a la pregunta 3 es la que la historia confirmó. El curare no mata el nervio, que sigue conduciendo espigas con normalidad. Actúa en el sitio donde el nervio se encuentra con el músculo, la placa motora, que Willy Kühne describió con el microscopio en 1862. El sitio tuvo nombre en 1897, cuando Charles Sherrington llamó **sinapsis** al punto de contacto entre dos células excitables, y el mecanismo se aclaró en las décadas siguientes. Otto Loewi mostró en 1921 que el nervio vago libera una sustancia química que frena el corazón, esa sustancia resultó ser la acetilcolina, y Henry Dale y sus colaboradores mostraron en 1936 que la placa motora usa el mismo transmisor. El curare se une a los receptores de acetilcolina del músculo sin abrirlos y bloquea el paso de la señal. En el modelo de esta clase, el curare hace que el salto Δg sea cero.

La pregunta 5 tiene una respuesta que Bernard conocía: con respiración artificial, un animal curarizado sobrevive hasta que su cuerpo elimina el veneno. En 1942, Harold Griffith y Enid Johnson usaron por primera vez una forma purificada del curare en una operación en Montreal, para relajar los músculos del paciente durante la anestesia, y sus derivados se siguen usando en los quirófanos. El veneno de las flechas se volvió medicina, como Bernard predijo en su ensayo.

## 9. Una sinapsis en cuantos

En el modelo de la sección 2, cada espiga presináptica produce siempre el mismo salto de conductancia. Una sinapsis real no es tan regular. Paul Fatt y Bernard Katz registraron en 1952, en la placa motora de la rana, pequeños potenciales espontáneos de alrededor de medio milivoltio, que aparecían al azar aunque no hubiera espigas. Dos años después, José del Castillo y Katz mostraron que la respuesta a una espiga está hecha de esas mismas unidades: el transmisor se libera en paquetes, las vesículas, y cada espiga libera un número entero y variable de ellas. A cada paquete lo llamaron un **cuanto**.

El modelo más simple es binomial. La terminal tiene n sitios de liberación, cada uno libera una vesícula con probabilidad p cuando llega una espiga, y cada vesícula produce una respuesta de tamaño q. La respuesta media es n · p · q, y la probabilidad de que la espiga no produzca nada, una **falla**, es (1 − p) elevado a n. Con n = 5, p = 0.3 y q = 0.4 mV, la respuesta media es de 0.6 mV y las fallas ocurren en el 16.8 % de las espigas. La simulación del bloque de la sección 11, con 2,000 espigas, da 17.2 % de fallas y una media de 0.603 mV.

En la placa motora, n es de cientos y la respuesta casi nunca falla: la sinapsis está hecha para no equivocarse, porque de ella depende que el músculo se contraiga. En la corteza, en cambio, muchas sinapsis tienen uno o pocos sitios y probabilidades de liberación bajas, y fallan la mayoría de las veces. Esta variabilidad es una de las fuentes del ruido que la clase 03 midió en los trenes de espigas, y también una palanca de aprendizaje: muchas formas de plasticidad cambian p, no q.

## 10. Una sinapsis que depende del voltaje

Los receptores AMPA del modelo dejan pasar corriente a cualquier voltaje, en proporción a la fuerza impulsora. El glutamato abre también otro receptor, el **NMDA**, que se comporta de forma muy distinta. A voltajes cercanos al reposo, un ion de magnesio del líquido de fuera se mete en el poro del canal y lo tapa. Cuando la membrana se despolariza, el magnesio sale y el canal conduce. Philippe Ascher y Linda Nowak, y Mark Mayer y Gary Westbrook, lo descubrieron de forma independiente en 1984.

Craig Jahr y Charles Stevens resumieron el efecto en 1990 con una fórmula para la fracción de canales destapados, con el magnesio en 1 mM:

$$
B(V) = \frac{1}{1 + \frac{1}{3.57}\, e^{-0.062\,V}}
$$

Con V en mV, la fracción vale 0.044 a −70 mV, 0.23 a −40 mV y 0.78 a 0 mV. En reposo, el receptor NMDA está tapado en más del 95 %, y para que conduzca hacen falta dos cosas a la vez: glutamato liberado por la neurona presináptica y una despolarización de la postsináptica. Por eso se dice que el NMDA es un **detector de coincidencias**. Además deja pasar calcio, que dentro de la célula pone en marcha los cambios de la plasticidad sináptica, y se cierra lentamente, con constantes de tiempo de decenas a cientos de milisegundos, en lugar de los pocos milisegundos del AMPA. El módulo 03 vuelve sobre él, porque es la pieza molecular más cercana a la regla de Hebb.

## 11. Sinapsis que se cansan

Si la neurona presináptica dispara muchas veces seguidas, las vesículas listas para liberarse se agotan y las respuestas se hacen más pequeñas. Misha Tsodyks y Henry Markram propusieron en 1997 un modelo con una sola variable, la fracción x de recursos disponibles. Cada espiga usa una fracción U de lo que queda, con una respuesta proporcional a U · x, y entre espigas x se recupera hacia 1 con una constante de tiempo $$\tau_{\text{rec}}$$, del orden de cientos de milisegundos.

Con U = 0.5 y $$\tau_{\text{rec}}$$ = 800 ms, la primera respuesta vale 0.5 en unidades relativas, y la segunda, a 10 Hz, ya baja a 0.279. Después de 20 espigas, la respuesta vale 0.317 a 2 Hz, 0.105 a 10 Hz, 0.057 a 20 Hz y 0.024 a 50 Hz. Si multiplicas esa respuesta por la tasa, para obtener la conductancia media que recibe la neurona postsináptica por segundo, el resultado casi no cambia por encima de 10 Hz: 1.05 a 10 Hz, 1.14 a 20 Hz y 1.20 a 50 Hz, acercándose a un límite de 1 / $$\tau_{\text{rec}}$$, es decir, 1.25 por segundo. Más allá de cierta tasa, la sinapsis transmite lo mismo por mucho que la neurona presináptica dispare.

Ese límite tiene una consecuencia útil. Una sinapsis con depresión no transmite bien la tasa sostenida, pero sí sus cambios: cuando la tasa salta de 10 a 50 Hz, las primeras respuestas a la nueva tasa son grandes, porque los recursos estaban recuperados, y luego se ajustan. Larry Abbott, Juan Varela, Kamal Sen y Sacha Nelson propusieron ese mismo año que esto permite a la corteza responder a cambios relativos de actividad, en proporción a la tasa anterior. Otras sinapsis hacen lo contrario, y sus respuestas crecen durante un tren: es la **facilitación**, que el mismo modelo describe con una variable más.

El bloque siguiente simula la liberación cuántica de la sección 9 y la depresión de esta sección:

```python
import math, random

# Liberación cuántica: n sitios, cada uno libera con probabilidad p
def ensayos(n, p, q, repeticiones, semilla=1):
    rng = random.Random(semilla)
    amplitudes = []
    for _ in range(repeticiones):
        k = sum(rng.random() < p for _ in range(n))   # vesículas liberadas
        amplitudes.append(k * q)                      # q: tamaño de un cuanto (mV)
    return amplitudes

amp = ensayos(n=5, p=0.3, q=0.4, repeticiones=2000)
fallas = sum(a == 0 for a in amp) / len(amp)
media = sum(amp) / len(amp)
print(round(fallas, 3), round(media, 3))       # 0.172 0.603
print(round((1 - 0.3) ** 5, 3), round(5 * 0.3 * 0.4, 3))  # 0.168 0.6

# Depresión a corto plazo: cada espiga usa una fracción U de los recursos x
def amplitudes_tren(tasa, U=0.5, tau_rec=800.0, espigas=20):
    x, intervalo, lista = 1.0, 1000.0 / tasa, []
    for _ in range(espigas):
        lista.append(round(U * x, 3))                 # amplitud relativa
        x -= U * x                                    # se gastan recursos
        x = 1 - (1 - x) * math.exp(-intervalo / tau_rec)   # recuperación
    return lista

for tasa in (2, 10, 20, 50):
    a = amplitudes_tren(tasa)
    print(tasa, a[:3], a[-1], round(a[-1] * tasa, 2))
# 2 [0.5, 0.366, 0.33] 0.317 0.63
# 10 [0.5, 0.279, 0.182] 0.105 1.05
# 20 [0.5, 0.265, 0.155] 0.057 1.14
# 50 [0.5, 0.256, 0.137] 0.024 1.2
```

## 12. Sinapsis eléctricas

No todas las sinapsis usan transmisores. En una **sinapsis eléctrica**, las membranas de dos neuronas se tocan casi por completo y quedan unidas por canales, llamados uniones en hendidura, que conectan los dos citoplasmas. La corriente pasa directamente de una célula a otra, en proporción a la diferencia de voltaje entre ellas:

$$
I_{\text{elec}} = g_c\,(V_{\text{pre}} - V_{\text{post}})
$$

Edwin Furshpan y David Potter las describieron en 1959 en el sistema nervioso del cangrejo de río. No tienen retraso, porque no hay que liberar nada, y en general funcionan en los dos sentidos. Con la neurona LIF de esta clase, una conductancia de acoplamiento de 0.01 µS y una neurona vecina con el voltaje fijo, la neurona postsináptica sigue a su vecina con un **coeficiente de acoplamiento** de R · g_c / (1 + R · g_c) = 0.1 / 1.1 ≈ 0.09: un cambio de 10 mV en la vecina se refleja como unos 0.9 mV. Son comunes entre las interneuronas inhibidoras de la corteza, donde ayudan a que grupos enteros disparen sincronizados.

## 13. Ejercicios
1. Con Δg = 0.02 µS y V = −65 mV, ¿qué corriente produce una sinapsis excitadora (E = 0 mV) justo después de una espiga? ¿Y una inhibidora (E = −80 mV)?
2. ¿Cuánto vale la conductancia sináptica 10 ms después de una espiga, si τ_s = 5 ms y Δg = 0.01 µS?
3. A dispara a 50 Hz y Δg = 0.08 µS. ¿Cuál es la conductancia media en B? ¿En qué voltaje se asentaría B si g fuera constante?
4. Explica con la fuerza impulsora por qué dos PEPS juntos suman menos que el doble de uno.
5. ¿Por qué una sinapsis inhibidora con E_inh = −70 mV, igual al reposo, puede frenar a una neurona aunque no cambie su voltaje en reposo?
6. Modifica el código para que B reciba a la vez la excitación de A (Δg = 0.1 µS) y la inhibición de una neurona C que dispara cada 20 ms (Δg = 0.05 µS). Predice primero si la frecuencia de B será mayor o menor que 67 Hz.
7. Con el modelo binomial de la sección 9, n = 5, p = 0.3 y q = 0.4 mV, ¿cuál es la probabilidad de que una espiga libere exactamente una vesícula? ¿Cuánto mide la respuesta en ese caso?
8. Una sinapsis tiene una respuesta media de 0.6 mV. Compara dos formas de obtenerla: un sitio con p = 1 y q = 0.6 mV, y diez sitios con p = 0.1 y q = 0.6 mV. ¿Cuál falla más? ¿Cuál es más variable?
9. Usa la fórmula de Jahr y Stevens para calcular cuántas veces más conduce un receptor NMDA a −20 mV que a −70 mV, con la misma conductancia abierta.
10. En el modelo de depresión, ¿por qué la conductancia media transmitida deja de crecer con la tasa? Explícalo con lo que pasa con x cuando los intervalos son mucho más cortos que $$\tau_{\text{rec}}$$.

## 14. Respuestas razonadas
1. Excitadora: 0.02 · (0 − (−65)) = 1.3 nA, hacia adentro. Inhibidora: 0.02 · (−80 − (−65)) = −0.3 nA, hacia afuera.
2. g = 0.01 · e^(−10/5) = 0.01 · e^(−2) ≈ 0.00135 µS: queda un 13.5 %.
3. ⟨g⟩ = 0.08 · 0.05 /ms · 5 ms = 0.02 µS. V = −70 / (1 + 10 · 0.02) = −70 / 1.2 ≈ −58.3 mV, lejos del umbral. B no dispara de forma sostenida.
4. La corriente de cada canal es g · (E_exc − V). El primer PEPS sube V y reduce E_exc − V, así que el segundo, aun con la misma conductancia, inyecta menos corriente.
5. Porque cuando la excitación intenta subir V, la inhibición produce una corriente hacia afuera proporcional a V − E_inh, y además baja la resistencia efectiva de la membrana. Su efecto aparece solo cuando hay algo que frenar: es inhibición por derivación pura.
6. Menor. Las espigas de C añaden una conductancia inhibidora media de 0.05 · (1 / 20) · 5 = 0.0125 µS, que tira de V hacia −80 mV y le quita corriente a la excitación. Con dos conductancias, g_e y g_i, cada una con su salto y su decaimiento, y la corriente g_e · (0 − V) + g_i · (−80 − V), B baja de 67 a **44 Hz** en 1 s de simulación. Con Δg = 0.02 µS para C baja a 58 Hz.
7. La probabilidad es 5 · 0.3 · 0.7⁴ ≈ 0.360: la elección del sitio que libera (5 formas), por la probabilidad de que libere (0.3) y de que los otros cuatro no (0.7⁴). La respuesta mide un cuanto, 0.4 mV. Es el resultado más probable, más que la falla (0.168).
8. El sitio con p = 1 nunca falla y siempre da 0.6 mV: no hay variabilidad. Los diez sitios con p = 0.1 fallan con probabilidad 0.9¹⁰ ≈ 0.349, más de una espiga de cada tres, y su respuesta varía mucho: la varianza es n · p · (1 − p) · q² = 10 · 0.1 · 0.9 · 0.36 ≈ 0.32 mV², una desviación estándar de unos 0.57 mV, casi igual a la media. La misma media puede esconder sinapsis muy confiables o muy ruidosas.
9. La fracción destapada vale 0.508 a −20 mV y 0.044 a −70 mV: unas 11.4 veces más. La corriente crece menos, porque la fuerza impulsora hacia 0 mV baja de 70 a 20 mV: la corriente a −20 mV es unas 11.4 · 20 / 70 ≈ 3.3 veces la de −70 mV.
10. Cuando los intervalos son mucho más cortos que $$\tau_{\text{rec}}$$, x apenas se recupera entre espigas y se queda en un valor pequeño. Cada espiga gasta U · x, y lo que se recupera por unidad de tiempo es aproximadamente (1 − x) / $$\tau_{\text{rec}}$$, casi 1 / $$\tau_{\text{rec}}$$. En el estado estacionario, lo que se gasta por segundo tiene que igualar lo que se recupera, así que la respuesta por segundo tiende a 1 / $$\tau_{\text{rec}}$$, sin importar la tasa. Más espigas solo reparten ese mismo total en respuestas más pequeñas.

## 15. Conexión con la investigación
Con sinapsis de conductancia ya puedes construir cualquier red de neuronas LIF: cada conexión es un peso y un retraso. Así se simulan redes de miles a millones de neuronas, y así funcionan los chips neuromórficos. El balance entre excitación e inhibición que viste en el par es central en la corteza: las redes balanceadas, que veremos en el módulo 04, explican por qué las neuronas corticales disparan de forma tan irregular como un proceso de Poisson. Y los pesos no son fijos: cambian con la actividad, que es el tema de la plasticidad sináptica en el módulo 03. Con esta clase termina el módulo 01; el siguiente pregunta qué información sobre el mundo llevan las espigas.

Las técnicas actuales permiten mirar la sinapsis molécula por molécula. Con sensores fluorescentes de glutamato se ve la liberación de una sola vesícula en una sola espina dendrítica, y con la optogenética se puede activar una vía sináptica concreta y medir sus propiedades en el animal despierto. Los conectomas obtenidos con microscopía electrónica, como el del cerebro completo de la mosca de la fruta publicado en 2024, cuentan cada sinapsis de un cerebro entero, y una pregunta abierta es cuánto se puede predecir de la actividad solo a partir de ese mapa, sin conocer los valores de p, q y U de cada contacto.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Bernard, "Études physiologiques sur quelques poisons américains. Le curare", en Wikisource](https://fr.wikisource.org/wiki/La_Science_exp%C3%A9rimentale/%C3%89tudes_physiologiques_sur_quelques_poisons_am%C3%A9ricains,_le_Curare) — el ensayo completo, tal como apareció en *La Science expérimentale* (1878); los experimentos de la lectura están en las pp. 285–295 (francés).

**Gratuitos**

- [Gerstner et al., *Neuronal Dynamics*, capítulo 3](https://neuronaldynamics.epfl.ch/online/index.html) — sinapsis, modelos de conductancia y dendritas (inglés).
- [Brian 2, *Introduction to Brian part 2: Synapses*](https://brian2.readthedocs.io/en/2.5.1/resources/tutorials/2-intro-to-brian-synapses.html) — tutorial de un simulador de redes que usa este mismo tipo de sinapsis (inglés).

**Libro comercial opcional**

- [Dayan y Abbott, *Theoretical Neuroscience*](https://mitpressbookstore.mit.edu/book/9780262541855) — la sección sobre conductancias sinápticas del capítulo 5.
