---
title: "06 · Sinapsis y pares de neuronas"
layout: default
nav_order: 6
permalink: /neurona/sinapsis-y-pares/
parent: "01 · La neurona como sistema dinámico"
---
# 06 · Sinapsis y pares de neuronas

**Duración sugerida:** 100–120 minutos.

**Requisitos previos:** clases 02 y 04 (corriente = conductancia × fuerza impulsora).

**Herramientas:** papel y calculadora; Python recomendado.

## Qué aprenderás

- Describir una sinapsis química como una conductancia que se abre con cada espiga presináptica.
- Distinguir sinapsis excitadoras e inhibidoras por su potencial de reversión.
- Simular un potencial postsináptico y explicar por qué las entradas se suman de forma menos que lineal.
- Conectar dos neuronas LIF y estimar cuándo una hace disparar a la otra.
- Explicar por qué la inhibición puede frenar una neurona sin bajar mucho su voltaje.

## 1. Qué pasa en una sinapsis

Cuando una espiga llega al final del axón de la neurona **presináptica**, se liberan moléculas de neurotransmisor que cruzan un espacio de unos 20 nm y se unen a receptores de la neurona **postsináptica**. Muchos de esos receptores son canales iónicos: al unirse el transmisor, se abren durante unos milisegundos y luego se cierran.

Para el modelo, lo que importa es eso: cada espiga presináptica abre una conductancia que después decae. El tipo de ion que deja pasar el canal decide su efecto:

- **Excitadora** (glutamato, receptores AMPA): deja pasar sodio y potasio; su reversión es E_exc ≈ 0 mV, muy por encima del reposo, así que empuja el voltaje hacia arriba.
- **Inhibidora** (GABA, receptores GABA_A): deja pasar cloruro; su reversión es E_inh ≈ −80 mV, por debajo del umbral, así que empuja hacia abajo o sujeta el voltaje.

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

## 3. Un potencial postsináptico

Una sola espiga excitadora con Δg = 0.01 µS (10 nS), con la neurona en reposo, produce un **potencial postsináptico excitador** (PEPS) de **1.73 mV**, con su máximo unos 6.7 ms después de la espiga. Es un tamaño realista: en la corteza, un PEPS individual suele medir entre 0.5 y 2 mV. Para pasar de −70 a −50 mV hacen falta muchas entradas juntas.

Ejemplo a mano: justo después de la espiga, la corriente es 0.01 µS · (0 − (−70)) mV = 0.7 nA. Si esa corriente se mantuviera, la membrana subiría hacia R · I = 7 mV, pero dura poco: la conductancia cae a la mitad en unos 3.5 ms y la membrana solo recorre una parte del camino.

## 4. Suma menos que lineal

¿Qué pasa con varias entradas simultáneas?

| Entradas simultáneas | PEPS (mV) | n × 1.73 |
|---|---|---|
| 1 | 1.73 | 1.73 |
| 2 | 3.41 | 3.46 |
| 4 | 6.60 | 6.92 |
| 8 | 12.41 | 13.84 |

Ocho entradas dan menos de ocho veces una. La razón está en la fuerza impulsora: cuanto más sube V, más se acerca a E_exc = 0 mV y menos corriente pasa por cada canal abierto. Es una diferencia importante con los modelos que tratan la sinapsis como una corriente fija.

## 5. Inhibición: poco voltaje, mucho efecto

La misma espiga con una sinapsis inhibidora (E_inh = −80 mV) hace algo muy distinto según el voltaje de partida:

- desde el reposo, −70 mV: el **PIPS** (potencial postsináptico inhibidor) mide solo −0.25 mV, porque la fuerza impulsora es de 10 mV;
- desde −60 mV: mide −0.50 mV, con una fuerza impulsora de 20 mV.

Parece poco, pero mientras la conductancia inhibidora está abierta la membrana tiene más canales por donde perder carga: su resistencia efectiva baja y cualquier excitación produce menos cambio de voltaje. A este efecto se le llama **inhibición por derivación** (*shunting*). Lo veremos en la red de la sección 6.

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

## 8. Ejercicios

1. Con Δg = 0.02 µS y V = −65 mV, ¿qué corriente produce una sinapsis excitadora (E = 0 mV) justo después de una espiga? ¿Y una inhibidora (E = −80 mV)?
2. ¿Cuánto vale la conductancia sináptica 10 ms después de una espiga, si τ_s = 5 ms y Δg = 0.01 µS?
3. A dispara a 50 Hz y Δg = 0.08 µS. ¿Cuál es la conductancia media en B? ¿En qué voltaje se asentaría B si g fuera constante?
4. Explica con la fuerza impulsora por qué dos PEPS juntos suman menos que el doble de uno.
5. ¿Por qué una sinapsis inhibidora con E_inh = −70 mV, igual al reposo, puede frenar a una neurona aunque no cambie su voltaje en reposo?
6. Modifica el código para que B reciba a la vez la excitación de A (Δg = 0.1 µS) y la inhibición de una neurona C que dispara cada 20 ms (Δg = 0.05 µS). Predice primero si la frecuencia de B será mayor o menor que 67 Hz.

## 9. Respuestas razonadas

1. Excitadora: 0.02 · (0 − (−65)) = 1.3 nA, hacia adentro. Inhibidora: 0.02 · (−80 − (−65)) = −0.3 nA, hacia afuera.
2. g = 0.01 · e^(−10/5) = 0.01 · e^(−2) ≈ 0.00135 µS: queda un 13.5 %.
3. ⟨g⟩ = 0.08 · 0.05 /ms · 5 ms = 0.02 µS. V = −70 / (1 + 10 · 0.02) = −70 / 1.2 ≈ −58.3 mV, lejos del umbral. B no dispara de forma sostenida.
4. La corriente de cada canal es g · (E_exc − V). El primer PEPS sube V y reduce E_exc − V, así que el segundo, aun con la misma conductancia, inyecta menos corriente.
5. Porque cuando la excitación intenta subir V, la inhibición produce una corriente hacia afuera proporcional a V − E_inh, y además baja la resistencia efectiva de la membrana. Su efecto aparece solo cuando hay algo que frenar: es inhibición por derivación pura.
6. Menor. Las espigas de C añaden una conductancia inhibidora media de 0.05 · (1 / 20) · 5 = 0.0125 µS, que tira de V hacia −80 mV y le quita corriente a la excitación. Con dos conductancias, g_e y g_i, cada una con su salto y su decaimiento, y la corriente g_e · (0 − V) + g_i · (−80 − V), B baja de 67 a **44 Hz** en 1 s de simulación. Con Δg = 0.02 µS para C baja a 58 Hz.

## 10. Conexión con la investigación

Con sinapsis de conductancia ya puedes construir cualquier red de neuronas LIF: cada conexión es un peso y un retraso. Así se simulan redes de miles a millones de neuronas, y así funcionan los chips neuromórficos. El balance entre excitación e inhibición que viste en el par es central en la corteza: las redes balanceadas, que veremos en el módulo 04, explican por qué las neuronas corticales disparan de forma tan irregular como un proceso de Poisson. Y los pesos no son fijos: cambian con la actividad, que es el tema de la plasticidad sináptica en el módulo 03. Con esta clase termina el módulo 01; el siguiente pregunta qué información sobre el mundo llevan las espigas.

## Recursos para profundizar

**Gratuitos**

- [Gerstner et al., *Neuronal Dynamics*, capítulo 3](https://neuronaldynamics.epfl.ch/online/index.html) — sinapsis, modelos de conductancia y dendritas (inglés).
- [Brian 2, *Introduction to Brian part 2: Synapses*](https://brian2.readthedocs.io/en/2.5.1/resources/tutorials/2-intro-to-brian-synapses.html) — tutorial de un simulador de redes que usa este mismo tipo de sinapsis (inglés).

**Libro comercial opcional**

- [Dayan y Abbott, *Theoretical Neuroscience*](https://mitpressbookstore.mit.edu/book/9780262541855) — la sección sobre conductancias sinápticas del capítulo 5.
