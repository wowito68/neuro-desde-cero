---
title: "04 · Hodgkin–Huxley"
layout: default
nav_order: 4
permalink: /neurona/hodgkin-huxley/
parent: "01 · La neurona como sistema dinámico"
---
# 04 · Hodgkin–Huxley: canales iónicos y potencial de acción

**Duración sugerida:** 110–130 minutos.

**Requisitos previos:** clases 01 y 02; ecuaciones diferenciales con el método de Euler.

**Herramientas:** papel y calculadora; Python recomendado.

## Qué aprenderás

- Explicar el potencial de acción como el resultado de dos corrientes iónicas, de sodio y de potasio.
- Escribir la corriente de un canal como conductancia × fuerza impulsora.
- Interpretar las variables de compuerta m, h y n y su valor de equilibrio.
- Simular el modelo de Hodgkin–Huxley con el método de Euler.
- Distinguir el umbral del modelo LIF, que es una regla añadida, del umbral de Hodgkin–Huxley, que emerge de la dinámica.

## 1. Lo que el LIF deja fuera

En la clase 02 la espiga era una regla: cuando V cruza −50 mV anotamos una espiga y devolvemos V al reinicio. Funciona para contar espigas, pero no explica por qué la membrana se dispara ni de dónde sale la forma de la espiga, que sube a unos +40 mV y regresa en un par de milisegundos.

En 1952, Alan Hodgkin y Andrew Huxley respondieron esa pregunta con experimentos en el axón gigante del calamar. Midieron por separado la corriente de sodio y la de potasio a distintos voltajes y escribieron ecuaciones que las reproducían. Su modelo predijo la forma y la velocidad del potencial de acción antes de que se conocieran las proteínas de los canales, y les valió el Nobel de 1963.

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

## 4. La secuencia de una espiga

Con esas piezas, el potencial de acción es una historia en cuatro pasos:

1. Una corriente externa sube V unos milivoltios.
2. **m** responde en décimas de milisegundo: entran iones de sodio, V sube más y m se abre más. Esa retroalimentación positiva es el disparo.
3. V se acerca a E_Na. Mientras tanto, **h** se cierra y **n** se abre, ambas en alrededor de un milisegundo.
4. Sin sodio y con mucho potasio saliendo, V cae por debajo del reposo. Mientras h se recupera, la membrana es difícil de excitar: es el **período refractario**, que en la clase 02 tuvimos que añadir a mano.

Aquí el umbral no es un número escrito en el código. Es el voltaje a partir del cual la retroalimentación del sodio le gana al potasio y a la fuga.

## 5. Unidades de este modelo

Hodgkin y Huxley trabajaron por unidad de área de membrana, así que en esta clase usamos µF/cm² para C, mS/cm² para las conductancias y µA/cm² para las corrientes. Las cuentas siguen cerrando sin factores de conversión: mS/cm² · mV = µA/cm², y (µA/cm²) / (µF/cm²) = mV/ms.

Ejemplo a mano: en reposo, g_K = 36 · 0.318⁴ ≈ 0.367 mS/cm². La corriente de potasio es 0.367 · (−65 − (−77)) ≈ 4.4 µA/cm², hacia afuera. La de sodio es ≈ −1.22 µA/cm² y la de fuga ≈ −3.18 µA/cm², ambas hacia adentro. Sumadas dan cero: por eso −65 mV es el reposo.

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

## 8. Ejercicios

1. Calcula la fuerza impulsora del sodio y del potasio cuando V = +30 mV. ¿Qué corriente domina la bajada de la espiga?
2. Con ḡ_Na = 120 mS/cm², ¿cuánto vale g_Na en reposo? (m_∞ = 0.053, h_∞ = 0.596).
3. Si α_n = 0.2 /ms y β_n = 0.05 /ms a cierto voltaje, ¿cuánto vale n_∞? ¿Y la constante de tiempo τ_n = 1 / (α_n + β_n)?
4. ¿Por qué el modelo usa dt = 0.01 ms y no 0.1 ms como el LIF?
5. Un fármaco como la tetrodotoxina bloquea los canales de sodio. ¿Qué parámetro cambiarías para simularlo y qué esperas ver?
6. Modifica `simular` para guardar h y explica por qué la neurona no dispara una segunda espiga con I = 5 µA/cm².

## 9. Respuestas razonadas

1. Sodio: 30 − 50 = −20 mV, pequeña y hacia adentro. Potasio: 30 − (−77) = 107 mV, grande y hacia afuera. Con n abierta y h cerrada, domina el potasio y la membrana baja.
2. 120 · 0.053³ · 0.596 ≈ 0.0106 mS/cm², casi nada: en reposo los canales de sodio están cerrados.
3. n_∞ = 0.2 / 0.25 = 0.8 y τ_n = 1 / 0.25 = 4 ms.
4. Porque m cambia en décimas de milisegundo. Con pasos de 0.1 ms, Euler da saltos tan grandes que la simulación se vuelve inexacta o incluso inestable.
5. Haz ḡ_Na = 0. Ya no hay retroalimentación positiva, así que no hay espigas: la membrana solo se desplaza hacia un nuevo equilibrio, como en el modelo pasivo. Con 20 µA/cm² no pasa de unos −50 mV.
6. Después de la primera espiga, h baja. Con 5 µA/cm² la membrana se asienta en unos −61.7 mV, donde h solo se recupera hasta ≈ 0.48 (en reposo vale 0.60). Sin sodio disponible no hay retroalimentación, y la neurona se queda en un equilibrio sin disparar.

## 10. Conexión con la investigación

El formalismo de Hodgkin y Huxley es la base de casi todos los modelos detallados actuales. Simuladores como NEURON describen cada parte de una neurona con ecuaciones de este tipo, y proyectos de reconstrucción de la corteza los usan con decenas de tipos de canales. Cuando se descubre un canal nuevo o una mutación que causa epilepsia, se describe con sus propias α y β. El precio es el costo: cuatro ecuaciones acopladas y un paso de tiempo pequeño por neurona. Por eso la próxima clase reduce el modelo a dos variables, que además se pueden dibujar en un plano.

## Recursos para profundizar

**Gratuitos**

- [Hodgkin y Huxley (1952), artículo original en PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC1392413/) — la parte final compara el modelo con las espigas medidas (inglés).
- [Gerstner et al., *Neuronal Dynamics*, capítulo 2](https://neuronaldynamics.epfl.ch/online/index.html) — canales iónicos y el modelo de Hodgkin–Huxley (inglés).

**Libro comercial opcional**

- [Dayan y Abbott, *Theoretical Neuroscience*](https://mitpressbookstore.mit.edu/book/9780262541855) — el capítulo 5 deriva el modelo y sus variantes.
