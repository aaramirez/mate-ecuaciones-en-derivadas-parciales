---
titulo: "La función de Green"
curso: "Ecuaciones en derivadas parciales"
posicion: "Capítulo 12 de 13"
url: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La función de Green

*Apoya un dedo sobre una cuerda tensa: en un solo punto, con una sola fuerza. La forma que toma responde mucho más que esa pregunta. Cualquier carga repartida es una suma de dedos, así que quien conoce la respuesta a una fuente puntual conoce la respuesta a todas. Esa respuesta es la función de Green.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html.

El material de Matemática está en proceso de curado: puede tener errores.

Toma una cuerda tensa, sujeta en sus dos extremos, y empújala hacia abajo con un dedo en un punto $\xi$. No se curva en ningún otro sitio: queda hecha de dos tramos rectos que se juntan bajo el dedo, como una tienda de campaña al revés. Muévelo hacia un extremo y la tienda se achata; llévalo al medio y es cuando más cede.

*Diagrama: **Una fuente puntual.** Toda la fuerza entra por un punto. Fuera de él la cuerda no tiene ninguna fuerza transversal, así que es recta.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-diagrama-1))

¿Qué ecuación cumple? Sea $u(x)$ cuánto baja la cuerda (en metros), $T$ su tensión (en newtons) y $q(x)$ la fuerza hacia abajo por unidad de longitud (en N/m). Sobre un tramo $[a,b]$, con pendientes pequeñas como en la [cuerda vibrante](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html), los vecinos tiran verticalmente con $T\,u'(b)-T\,u'(a)$. En equilibrio, eso más la carga suma cero:

$$
Tu'(b)-Tu'(a)+\int_a^bq\,dx=0 .
$$

El tramo es cualquiera, así que $-T\,u''=q$. Dividiendo por $T$ queda $-u''=f$, con $f=q/T$. Es la misma ecuación que la temperatura de equilibrio de una barra con un calefactor, $-k\,u''=Q$ ([cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html)). En este capítulo resolverla para un solo dedo basta para resolverla siempre.

## El teorema de Green y la idea de la fuente puntual

> **Imagínalo así.** Para saber cómo suena una sala en cualquier sitio y con cualquier orquesta, un técnico da una palmada en un punto y graba lo que llega a otro. Una orquesta es una suma de muchísimas palmadas, en distintos lugares y momentos. Si la sala responde linealmente, la respuesta a la suma es la suma de las respuestas.

La herramienta que convierte esta idea en una fórmula es la **segunda identidad de Green** (*Green's second identity*), demostrada en el [cap. 8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html) a partir del [teorema de Green](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html). En una dimensión es solo integrar por partes dos veces:

$$
\begin{aligned}
&\int_0^L\big(v\,u''-u\,v''\big)\,dx\\
&\qquad=\big[v\,u'-u\,v'\big]_0^L .
\end{aligned}\tag{12.1}
$$

Mira el miembro izquierdo con $-u''=f$. Si encontramos una $v$ cuya $-v''$ esté **concentrada por completo en un punto** $\xi$, con peso total $1$, entonces $\int u\,(-v'')\,dx$ devuelve $u(\xi)$, y lo demás son datos conocidos: la carga $f$ y los valores en los extremos.

Esa «carga de peso $1$ en un punto» es la **delta de Dirac** (*Dirac delta*), $\delta(x-\xi)$. No es una función: ninguna función vale $0$ fuera de un punto y tiene integral $1$. Es un límite. Tomemos pulsos cada vez más angostos y altos,

$$
\delta_\varepsilon(x-\xi)=\begin{cases}\dfrac1{2\varepsilon}, & |x-\xi|<\varepsilon,\\[2pt] 0, & \text{fuera.}\end{cases}
$$

**Proposición 12.1** (qué hace la delta). Si $\varphi$ es continua en $\xi$, entonces $\displaystyle\int\delta_\varepsilon(x-\xi)\,\varphi(x)\,dx\to\varphi(\xi)$ cuando $\varepsilon\to0$.

**Demostración · [Proposición 12.1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-pulsos).** La integral es el promedio de $\varphi$ en $(\xi-\varepsilon,\xi+\varepsilon)$. Como el pulso tiene área $1$, su diferencia con $\varphi(\xi)$ es $\int\delta_\varepsilon(x-\xi)\,(\varphi(x)-\varphi(\xi))\,dx$, que en valor absoluto no pasa del máximo de $|\varphi(x)-\varphi(\xi)|$ en el intervalo. Por continuidad, ese máximo tiende a $0$.

∎

Por eso, cuando escribimos $\int\delta(x-\xi)\,\varphi(x)\,dx=\varphi(\xi)$, queremos decir ese límite. La manera rigurosa de tratar a $\delta$ como objeto propio es la teoría de distribuciones; aquí nos basta el límite.

*Diagrama: **Del pulso al punto.** Todos los pulsos tienen área $1$. Las formas que producen en la cuerda se van pegando a una tienda con un quiebre en $\xi=0{,}3$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-diagrama-2))

¿Qué significa $-G''=\delta(x-\xi)$? Que $G''=0$ fuera de $\xi$, que $G$ es continua (la cuerda no se rompe) y que la pendiente **salta**. Integrando $-G_\varepsilon''=\delta_\varepsilon$ en un intervalo que contenga al pulso, $-G_\varepsilon'$ crece exactamente en $1$. En el límite:

$$
G'(\xi^+)-G'(\xi^-)=-1 .\tag{12.2}
$$

Ese quiebre es el dedo.

## La función de Green para la ecuación de Poisson

La **ecuación de Poisson** (*Poisson equation*) es $-\Delta u=f$: equilibrio con fuentes, en el plano o en el espacio. Primero, qué hace una fuente puntual sola, sin bordes. Buscamos una solución que dependa solo de la distancia $r$ al punto y que deje salir un flujo total $1$.

**Definición 12.2** (solución fundamental). La **solución fundamental** (*fundamental solution*) de $-\Delta$ es $\Phi(r)=-\dfrac{\ln r}{2\pi}$ en el plano y $\Phi(r)=\dfrac1{4\pi r}$ en el espacio, con $r=|\mathbf x-\boldsymbol\xi|$.

**Teorema 12.3** (la solución fundamental del plano). En el plano, $\Phi=-\ln r/(2\pi)$ es **armónica** (*harmonic*) para $r\ne0$ y su flujo saliente $\oint-\dfrac{\partial\Phi}{\partial n}\,ds$ vale $1$ en toda circunferencia centrada en $\boldsymbol\xi$. Además es, salvo una constante, la única radial con esas dos propiedades. Y si $\varphi\in C^2$ es cero fuera de un disco, $\displaystyle\iint\Phi\,(-\Delta\varphi)\,dA=\varphi(\boldsymbol\xi)$.

**Demostración · [Teorema 12.3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-flujo).** *Idea:* en polares, el **laplaciano** (*Laplacian*) radial es $\frac1r(r\,\Phi')'$ ([cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html)). Que se anule dice que $r\,\Phi'$ es constante, así que $\Phi=A+B\ln r$. El flujo saliente en el círculo de radio $r$ es $-\Phi'(r)\cdot2\pi r=-2\pi B$: vale $1$ exactamente si $B=-1/(2\pi)$, sea cual sea $r$.

Para lo último, aplicamos la [representación integral del cap. 8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html) a $u=\varphi$ en un disco tan grande que $\varphi$ y sus derivadas valgan cero en su borde. Las integrales de borde desaparecen y queda $\varphi(\boldsymbol\xi)=-\iint\Phi\,\Delta\varphi\,dA$.

∎

Esa última igualdad es el sentido preciso de $-\Delta\Phi=\delta(\mathbf x-\boldsymbol\xi)$. En el espacio, el flujo por una esfera es $\dfrac1{4\pi r^2}\cdot4\pi r^2=1$, y en una dimensión la función que hace lo mismo es $-|x-\xi|/2$, cuya pendiente salta en $-1$.

*Diagrama: **Una fuente, según la dimensión.** En la recta la respuesta es un pico con una esquina en la fuente, donde no se va a infinito; en el plano crece como un logaritmo al acercarse a la fuente y en el espacio como $1/r$. En todos los casos sale un flujo total $1$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-diagrama-4))

Con borde, $\Phi$ no basta: no vale cero en $\partial\Omega$. Se arregla sumando una función **armónica** $h$, que no altera la fuente.

**Definición 12.4** (función de Green de Dirichlet). Sea $\Omega$ un abierto acotado del plano y $\boldsymbol\xi\in\Omega$. La **función de Green** (*Green's function*) es $G(\mathbf x,\boldsymbol\xi)=\Phi(|\mathbf x-\boldsymbol\xi|)+h(\mathbf x)$, con $h$ armónica en $\Omega$, con derivadas segundas continuas hasta el borde, y $h=-\Phi$ en $\partial\Omega$. Así $-\Delta G=\delta(\mathbf x-\boldsymbol\xi)$ dentro y $G=0$ en el borde.

Que exista $h$ es resolver un problema de Dirichlet: en el disco y el semiplano la escribiremos explícitamente. En este curso el signo es siempre **$-\Delta G=\delta$**; muchos libros usan $\Delta G=\delta$, y entonces todo cambia de signo.

**Teorema 12.5** (representación con la función de Green). Sean $\Omega$ acotado con borde suave a trozos, $u\in C^2(\bar\Omega)$ con $-\Delta u=f$ en $\Omega$ y $u=g$ en $\partial\Omega$, y $G$ la de la [Definición 12.4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-green-def). Entonces

$$
\begin{gathered}
u(\boldsymbol\xi)=\iint_\Omega G\,f\,dA\\
-\oint_{\partial\Omega}g\,\frac{\partial G}{\partial n}\,ds .
\end{gathered}\tag{12.3}
$$

Aquí $G=G(\mathbf x,\boldsymbol\xi)$, y las integrales y la derivada normal son en la variable $\mathbf x$.

**Demostración · [Teorema 12.5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-representacion).** La [representación del cap. 8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html) dice que

$$
\begin{gathered}
u(\boldsymbol\xi)=\oint\big(\Phi\,u_n-u\,\Phi_n\big)ds\\
-\iint\Phi\,\Delta u\,dA .
\end{gathered}
$$

La segunda identidad de Green con $u$ y la armónica $h$ (que no tiene singularidad) dice $0=\oint\big(h\,u_n-u\,h_n\big)ds-\iint h\,\Delta u\,dA$. Sumando las dos aparece $\Phi+h=G$:

$$
\begin{gathered}
u(\boldsymbol\xi)=\oint\big(G\,u_n-u\,G_n\big)ds\\
-\iint G\,\Delta u\,dA .
\end{gathered}
$$

En el borde $G=0$, así que desaparece el término con $u_n$, justo el dato que no teníamos. Queda [(12.3)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#eq:edp12-representacion) con $u=g$ y $-\Delta u=f$.

∎

Fíjate en lo que pasó: en el cap. 8 había que conocer en el borde **tanto** $u$ **como** su derivada normal. Al corregir $\Phi$ para que valga cero en el borde, el dato que sobraba se cae. El primer término es la respuesta a las fuentes de dentro, sumadas una a una; el segundo, la respuesta al borde.

## La función de Green de un problema de contorno en una dimensión

En una dimensión se puede construir $G$ a mano para cualquier ecuación de segundo orden de la forma $-(p\,u')'+q\,u=f$ en $[a,b]$, con $p>0$, y una condición homogénea en cada extremo, por ejemplo $\alpha u(a)-\beta u'(a)=0$. Es la forma de Sturm-Liouville ([cap. 10](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html)).

La receta sale de las tres exigencias anteriores. Fuera de $\xi$, $G$ resuelve la ecuación homogénea. A la izquierda tiene que cumplir la condición izquierda, así que es un múltiplo de una solución $y_1$ que la cumple; a la derecha, de otra $y_2$ que cumple la derecha. Ser continua en $\xi$ obliga a escribir $G=c\,y_1(x_<)\,y_2(x_>)$, con $x_<$ el menor de $x$ y $\xi$ y $x_>$ el mayor. La constante $c$ la fija el salto: aquí es $p\,G'$ el que baja en $1$.

*Diagrama: **Construir $G$ en una dimensión.** Si el **wronskiano** (*Wronskian*) se anula, $y_1$ cumple las dos condiciones y no hay función de Green.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-diagrama-5))

**Teorema 12.6** (construcción en una dimensión). Sean $y_1$, $y_2$ soluciones de $-(p\,y')'+q\,y=0$ que cumplen las condiciones izquierda y derecha, con wronskiano $W=y_1y_2'-y_1'y_2\ne0$. Entonces $C=-pW$ es una constante, y con

$$
\begin{gathered}G(x,\xi)={}\\\frac{y_1(x_<)\,y_2(x_>)}{C},\end{gathered}\tag{12.4}
$$

para cada $f$ continua la función $u(x)=\int_a^bG(x,\xi)\,f(\xi)\,d\xi$ es la **única** solución de $-(p\,u')'+q\,u=f$ con las dos condiciones. Además $G(x,\xi)=G(\xi,x)$.

**Demostración · [Teorema 12.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-1d).** *Constante.* $(pW)'=y_1(p\,y_2')'-y_2(p\,y_1')'=y_1\,q\,y_2-y_2\,q\,y_1=0$.

*Es solución.* Con $c=1/C$, la integral se parte en $\xi<x$ y $\xi>x$:

$$
\begin{aligned}
u(x)=c\Big[&y_2(x)\int_a^xy_1f\,d\xi\\
&+y_1(x)\int_x^by_2f\,d\xi\Big].
\end{aligned}
$$

Al derivar, los términos que salen de los límites, $y_2y_1f$ y $-y_1y_2f$, se cancelan y queda $u'=c\big[y_2'\int_a^xy_1f+y_1'\int_x^by_2f\big]$. Se multiplica por $p$ y se deriva otra vez: las integrales dan $c\big[(p\,y_2')'\int_a^xy_1f+(p\,y_1')'\int_x^by_2f\big]=q\,u$, y los límites, $c\,p\,(y_2'y_1-y_1'y_2)\,f=c\,pW\,f=-f$. Luego $(p\,u')'=q\,u-f$.

*Condiciones.* En $x=a$ solo queda la segunda integral: $u(a)$ y $u'(a)$ son los de $y_1$ por una misma constante, así que cumplen la condición izquierda. En $b$, igual con $y_2$.

*Unicidad.* La diferencia $v$ de dos soluciones cumple la homogénea con la condición izquierda, así que $v=A\,y_1$ (esas soluciones forman un espacio de dimensión $1$). Si $A\ne0$, $y_1$ cumpliría también la condición derecha y sería proporcional a $y_2$, con $W=0$. Luego $v=0$.

*Simetría.* $x_<$ y $x_>$ no cambian al intercambiar $x$ y $\xi$.

∎

**Ejemplo 12.7** (la barra con extremos a cero). Para $-G''=\delta(x-\xi)$ en $[0,1]$ con $G(0)=G(1)=0$: $y_1=x$, $y_2=1-x$, $W=x\cdot(-1)-1\cdot(1-x)=-1$ y $C=1$. Así

$$
\begin{gathered}G(x,\xi)={}\\\begin{cases}x\,(1-\xi), & x\le\xi,\\ \xi\,(1-x), & x\ge\xi.\end{cases}\end{gathered}\tag{12.5}
$$

Es la tienda de la cuerda empujada: el vértice está bajo el dedo y mide $\xi(1-\xi)$. Con $f=1$, la integral da $u=x(1-x)/2$ y $u(\tfrac12)=0{,}125$.

**Observación 12.8** (La galería). **La función de Green de la barra** (entra aquí): $-G''=\delta(x-\xi)$ en $[0,1]$ con los extremos a $0$. Con $\xi=0{,}3$ el vértice mide $0{,}21$, y $G(0{,}6;\,0{,}3)=G(0{,}3;\,0{,}6)=0{,}12$. En los dibujos, la fuente puntual va en color cálido y lleno (la leyenda está en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html)).

La simetría dice algo que no es evidente: lo que baja la cuerda **en $x$ al empujar en $\xi$** es lo que baja en $\xi$ al empujar con la misma fuerza en $x$. Se llama **reciprocidad** (*reciprocity*).

*Diagrama: **La tabla de todas las respuestas.** Cada línea horizontal del mapa es una tienda, la de una fuente en $\xi$. El mapa entero es simétrico respecto de la diagonal.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-diagrama-6))

¿Y la tienda es de verdad el límite de los pulsos? Sí: la solución con $\delta_\varepsilon$ es $u_\varepsilon(x)=\int G(x,\eta)\,\delta_\varepsilon(\eta-\xi)\,d\eta$, el promedio de $G(x,\eta)$ para $\eta$ cerca de $\xi$. Como $G(x,\eta)$ tiene pendiente en $\eta$ de valor absoluto a lo sumo $1$ (y sigue así si se extiende con ceros fuera de la barra),

$$
\begin{gathered}
|u_\varepsilon(x)-G(x,\xi)|\\
\le\frac1{2\varepsilon}\int_{-\varepsilon}^{\varepsilon}|s|\,ds=\frac\varepsilon2 .
\end{gathered}
$$

> **Laboratorio interactivo: Green en una barra: mueve la fuente puntual y mira la tienda y su simetría**
>
> Arrastra sobre la gráfica o usa los deslizadores. El botón intercambia la fuente y el punto de medida: mira que el valor no cambia. Sube el ancho del pulso $\varepsilon$: la solución con carga repartida (guiones) redondea el vértice, y la lectura compara su distancia a la tienda con $\varepsilon/2$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-lab-1

Con $G$ en la mano, cualquier fuente se resuelve con una sola integral. La razón es la [superposición](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html): $f(x)$ es un continuo de fuentes puntuales de intensidad $f(\xi)\,d\xi$.

*Diagrama: **Muchos dedos.** Con tres fuentes puntuales la suma ya se parece a la forma bajo una carga pareja; con más, converge a ella.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-diagrama-3))

> **Laboratorio interactivo: Superposición: dibuja una distribución de fuentes y mira la solución armarse con respuestas puntuales**
>
> Elige una fuente o dibújala con el dedo en la primera gráfica. Sube $N$: la fuente se parte en tiras, cada tira se reemplaza por una fuente puntual, y la suma de las $N$ tiendas (guiones) se pega a la integral $\int G\,f$ (línea continua). Con $f=1$ la lectura arranca en $u(0{,}5)=0{,}125$. Prueba dos pulsos de signo contrario.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-lab-2

### Práctica (en la terminal): La función de Green contra `solve_bvp`

En la carpeta `edp` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html), con el entorno activado:

```
# Windows
cd $HOME\edp
.venv\Scripts\activate

# macOS y Linux
cd ~/edp
source .venv/bin/activate
```

1. Guarda este programa como `green.py`.

```
"""Función de Green de -u'' = f en [0, 1] con u(0) = u(1) = 0, comparada con solve_bvp."""
import sys

import matplotlib.pyplot as plt
import numpy as np
from scipy.integrate import solve_bvp

sys.stdout.reconfigure(encoding="utf-8")

def G(x, xi):
    return np.where(x <= xi, x * (1 - xi), xi * (1 - x))

x = np.linspace(0, 1, 401)
matriz = G(x[:, None], x[None, :])          # fila: dónde se mide; columna: dónde está la fuente
pesos = np.full(x.size, x[1] - x[0])        # regla del trapecio
pesos[[0, -1]] /= 2

print("G(0,6; 0,3) =", round(float(G(0.6, 0.3)), 4), " G(0,3; 0,6) =", round(float(G(0.3, 0.6)), 4))

fuentes = {
    "1": lambda s: np.ones_like(s),
    "sen(3πx)": lambda s: np.sin(3 * np.pi * s),
    "exp(x)": np.exp,
    "100 exp(-200(x-0,3)²)": lambda s: 100 * np.exp(-200 * (s - 0.3) ** 2),
}
fig, ejes = plt.subplots(1, len(fuentes), figsize=(13, 3))
for eje, (nombre, f) in zip(ejes, fuentes.items()):
    u = matriz @ (pesos * f(x))             # u(x) = integral de G(x, ξ) f(ξ)
    sol = solve_bvp(lambda s, y: np.vstack([y[1], -f(s)]),
                    lambda a, b: np.array([a[0], b[0]]),
                    x, np.zeros((2, x.size)), tol=1e-8, max_nodes=20000)
    v = sol.sol(x)[0]
    print(f"f = {nombre:24s} u(0,5) = {u[200]:.6f}   solve_bvp = {v[200]:.6f}   "
          f"máxima diferencia = {np.abs(u - v).max():.1e}")
    eje.plot(x, u, label="con G")
    eje.plot(x, v, "--", label="solve_bvp")
    eje.set_title("f = " + nombre, fontsize=9)
    eje.legend()
plt.tight_layout()
plt.savefig("green.png", dpi=120)
plt.show()
```

2. Ejecútalo.

```
python green.py
```

En esta máquina imprimió esto y guardó `green.png`:

```
G(0,6; 0,3) = 0.12  G(0,3; 0,6) = 0.12
f = 1                        u(0,5) = 0.125000   solve_bvp = 0.125000   máxima diferencia = 7.1e-16
f = sen(3πx)                 u(0,5) = -0.011258   solve_bvp = -0.011258   máxima diferencia = 5.2e-07
f = exp(x)                   u(0,5) = 0.210420   solve_bvp = 0.210420   máxima diferencia = 1.1e-07
f = 100 exp(-200(x-0,3)²)    u(0,5) = 1.879967   solve_bvp = 1.879967   máxima diferencia = 5.2e-05
```

3. Agrega tu propia `f` al diccionario y vuelve a correrlo.

**Qué observar:** la matriz `G` es la misma para todas las fuentes: se calcula una vez y cada solución es un producto de matriz por vector. `solve_bvp` vuelve a resolver la ecuación cada vez, y las dos coinciden salvo el error de la integración numérica, mayor para el pulso angosto.

## La ecuación de Helmholtz y las ondas estacionarias

Ahora la fuente vibra. Una cuerda de longitud $1$ forzada obedece $u_{tt}=c^2u_{xx}+F(x)\cos\omega t$. Buscamos una respuesta que oscile al mismo ritmo, $u=U(x)\cos\omega t$: una **onda estacionaria** (*standing wave*) que sube y baja sin desplazarse. Sustituyendo, $-\omega^2U=c^2U''+F$, o sea

$$
\begin{gathered}-U''-k^2U=f,\\k=\frac\omega c,\qquad f=\frac F{c^2}.\end{gathered}\tag{12.6}
$$

Es la **ecuación de Helmholtz** (*Helmholtz equation*). **Aviso de notación:** en este capítulo $k$ es el **número de onda** (*wavenumber*), los radianes de fase por unidad de longitud; no es la difusividad térmica de la ecuación del calor.

**Observación 12.9** (La galería). **La cuerda** (entró en el [cap. 6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html), en $[0,\pi]$ y con $c=1$) reaparece con el largo reescalado a $1$. Sus frecuencias $\omega=n$ de allí corresponden aquí a $k=n\pi$.

**Teorema 12.10** (Green de Helmholtz). Si $\operatorname{sen}k\ne0$, la función de Green de $-G''-k^2G=\delta(x-\xi)$ en $[0,1]$ con $G(0)=G(1)=0$ es

$$
\begin{gathered}G(x,\xi)={}\\\frac{\operatorname{sen}kx_<\,\operatorname{sen}k(1-x_>)}{k\,\operatorname{sen}k}.\end{gathered}\tag{12.7}
$$

**Demostración · [Teorema 12.10](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-helm).** Es el [Teorema 12.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-1d) con $p=1$, $q=-k^2$, $y_1=\operatorname{sen}kx$ e $y_2=\operatorname{sen}k(1-x)$. El wronskiano es $W=-k\big[\operatorname{sen}kx\cos k(1-x)+\cos kx\,\operatorname{sen}k(1-x)\big]=-k\operatorname{sen}k$, y $C=-W$.

∎

Con $\xi=0{,}3$, en el punto $x=0{,}5$: con $k=1$, $G=0{,}168372$; con $k=3$, $1{,}845627$; con $k=3{,}1$, $6{,}217582$; con $k=3{,}2$, $-4{,}383588$. Cerca de $k=\pi$ la respuesta se dispara y luego cambia de signo: la cuerda pasa de moverse **con** la fuente a moverse **contra** ella. Es la **resonancia** (*resonance*), y ocurre en $k=n\pi$, justo cuando $k^2$ es un **autovalor** (*eigenvalue*) de $-d^2/dx^2$. Cerca de $k=n\pi$ se tiene $G\approx2\,\operatorname{sen}(n\pi x)\operatorname{sen}(n\pi\xi)/(n^2\pi^2-k^2)$: domina el [modo](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html) $n$.

*Diagrama: **Los picos de resonancia.** La curva se dispara junto a $\pi$ y $3\pi$. Junto a $2\pi$ no, porque el punto de medida, $x=0{,}5$, es un nodo del modo $2$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-diagrama-7))

¿Qué pasa **exactamente** en la resonancia? El [Teorema 12.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-1d) ya no aplica ($W=0$), pero hay una respuesta completa.

**Teorema 12.11** (la alternativa en resonancia). Sea $k=n\pi$, $\varphi_n=\operatorname{sen}n\pi x$ y $f$ continua. El problema $-u''-k^2u=f$, $u(0)=u(1)=0$, tiene solución **si y solo si** $\displaystyle\int_0^1f\,\varphi_n\,dx=0$. En ese caso hay infinitas: una particular más cualquier múltiplo de $\varphi_n$.

**Demostración · [Teorema 12.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-resonancia).** *Necesaria.* Multiplica la ecuación por $\varphi_n$ e integra. Por [(12.1)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#eq:edp12-green1d), $\int(-u''-k^2u)\varphi_n=\int u\,(-\varphi_n''-k^2\varphi_n)=0$, porque los términos de borde se anulan ($u$ y $\varphi_n$ valen $0$ en los extremos). Luego $\int f\varphi_n=0$.

*Suficiente.* La variación de constantes da $u_p(x)=-\dfrac1k\displaystyle\int_0^x\operatorname{sen}k(x-s)\,f(s)\,ds$, que cumple $-u_p''-k^2u_p=f$ y $u_p(0)=0$. En el otro extremo, como $\operatorname{sen}(n\pi-n\pi s)=-(-1)^n\operatorname{sen}n\pi s$,

$$
u_p(1)=\frac{(-1)^n}{k}\int_0^1f\,\varphi_n\,ds=0 .
$$

Toda otra solución difiere de $u_p$ en una solución de la homogénea que vale $0$ en $x=0$, es decir, en un múltiplo de $\operatorname{sen}kx$, que también vale $0$ en $x=1$.

∎

Se dice que $f$ debe ser **ortogonal** (*orthogonal*) a la **autofunción** (*eigenfunction*): que no la empuje. Para una fuente puntual, $\int\delta(x-\xi)\varphi_n=\operatorname{sen}n\pi\xi$, así que solo hay solución si $\xi$ es un **nodo** del modo $n$. El caso más claro: una fuente en $\xi=\tfrac12$ no excita el modo $2$. Como $\operatorname{sen}k=2\operatorname{sen}\frac k2\cos\frac k2$, para $x\le\tfrac12$ la fórmula [(12.7)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#eq:edp12-helm) se simplifica a

$$
G\big(x,\tfrac12\big)=\frac{\operatorname{sen}kx}{2k\cos(k/2)},
$$

que en $k=2\pi$ es finita, $-\operatorname{sen}(2\pi x)/(4\pi)$: de las infinitas soluciones, el límite elige la ortogonal al modo.

> **Laboratorio interactivo: Helmholtz: cambia el número de onda y mira la respuesta de la cuerda a una fuente fija**
>
> Mueve $k$ desde $0{,}1$: la respuesta crece al acercarse a $\pi$ y al pasar se invierte. Los botones ponen $k$ exactamente en una resonancia. Prueba $k=2\pi$ con la fuente en $\xi=0{,}3$ y luego en $\xi=0{,}5$. La gráfica de abajo es el tamaño de la respuesta en el punto de medida según $k$, y «Ver oscilar» anima $U(x)\cos\omega t$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-lab-3

## El efecto de las condiciones de frontera y las propiedades generales

La función de Green pertenece a la ecuación **y** a las condiciones de borde. Cambia una y cambia todo. Con el extremo izquierdo fijo y la misma fuente, el [Teorema 12.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-1d) da:

| Extremo derecho | $G(x,\xi)$ |
|---|---|
| fijo, $u(1)=0$ | $x_<(1-x_>)$ |
| libre, $u'(1)=0$ | $x_<$ |
| resorte, $u'(1)+h\,u(1)=0$ | $x_<\,\dfrac{1+h(1-x_>)}{1+h}$ |

Las soluciones usadas son $y_1=x$ y, para $y_2$, $1-x$, $1$ y $1+h(1-x)$. La tercera es la condición de **Robin** (*Robin condition*): con $h\to0$ se vuelve el extremo libre y con $h\to\infty$ el fijo.

*Diagrama: **La misma fuente, tres bordes.** Cuanto menos sujeta el borde, más cede la cuerda.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-diagrama-8))

Con **los dos** extremos libres no hay función de Green: $y_1=y_2=1$ y $W=0$. Tiene una razón física. Si todo el borde está aislado, el calor de una fuente puntual no puede salir, y no hay equilibrio; en la ecuación, $\int_0^1-u''=u'(0)-u'(1)=0$, y no puede igualar a $\int\delta=1$. Se corrige quitando el promedio: una fuente puntual **más** un sumidero repartido.

**Proposición 12.12** (función de Green de Neumann en una dimensión). La función

$$
\begin{gathered}N(x,\xi)={}\\\frac{x^2+\xi^2}2-x_>+\frac13\end{gathered}\tag{12.8}
$$

cumple $-N''=\delta(x-\xi)-1$, $N'(0)=N'(1)=0$, $\int_0^1N\,dx=0$ y es simétrica. Si $\int_0^1f=0$, $u=\int_0^1N(x,\xi)f(\xi)\,d\xi$ resuelve $-u''=f$ con $u'(0)=u'(1)=0$; las demás soluciones difieren en una constante.

**Demostración · [Proposición 12.12](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-neumann).** Para $x\ne\xi$, $N''=1$. A la izquierda $N'=x$ y a la derecha $N'=x-1$: se anula en los extremos y salta $-1$ en $\xi$. La integral en $x$ es $\tfrac16+\tfrac{\xi^2}2-\tfrac{1+\xi^2}2+\tfrac13=0$. Para $u$, como $\int f=0$, los términos sin $x$ o constantes se simplifican, y derivando queda $u'(x)=-\int_0^xf$. Luego $u''=-f$, $u'(0)=0$ y $u'(1)=-\int_0^1f=0$. Dos soluciones difieren en $v$ con $v''=0$ y $v'(0)=0$: constante.

∎

En el plano es igual, con $-\Delta N=\delta-1/|\Omega|$ y $\partial N/\partial n=0$, donde $|\Omega|$ es el área. La condición $\int f=0$ es la [compatibilidad del cap. 8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html) (*compatibility condition*).

### Dos propiedades del problema de Dirichlet

**Teorema 12.13** (simetría y positividad). Sea $\Omega$ acotado, **conexo** (*connected*: de una sola pieza), con borde suave a trozos, y supongamos que la función de Green de Dirichlet existe. Entonces $G(\mathbf a,\mathbf b)=G(\mathbf b,\mathbf a)$ y $G>0$ dentro de $\Omega$.

**Demostración · [Teorema 12.13](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-propiedades).** *Simetría.* Sean $v=G(\cdot,\mathbf a)$ y $w=G(\cdot,\mathbf b)$, con $\mathbf a\ne\mathbf b$. Quita de $\Omega$ un disco de radio $\varepsilon$ alrededor de cada punto. Allí las dos son armónicas y en $\partial\Omega$ valen $0$, así que la segunda identidad de Green deja solo las dos circunferencias chicas, $C_{\mathbf a}$ y $C_{\mathbf b}$:

$$
\oint_{C_{\mathbf a}\cup C_{\mathbf b}}\big(v\,w_n-w\,v_n\big)\,ds=0 .
$$

En $C_{\mathbf a}$ la normal apunta hacia $\mathbf a$. El término $v\,w_n$ es del orden de $\ln\varepsilon$ por una longitud $2\pi\varepsilon$: tiende a $0$. En el otro, $v_n=1/(2\pi\varepsilon)$ más algo acotado, y $-\oint w\,v_n\to-w(\mathbf a)$. En $C_{\mathbf b}$, con los papeles cambiados, sale $+v(\mathbf b)$. Luego $v(\mathbf b)=w(\mathbf a)$.

*Positividad.* Cerca de $\mathbf a$, $v\to+\infty$. En $\Omega$ menos un disco pequeño alrededor de $\mathbf a$, $v$ es armónica, positiva en la circunferencia chica y nula en $\partial\Omega$: por el [principio del máximo](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html) aplicado a $-v$, $v\ge0$. Si $v$ fuera $0$ en un punto interior, el principio fuerte la haría constante en $\Omega\setminus\{\mathbf a\}$, imposible.

∎

Positividad: una fuente de calor nunca enfría ningún punto, y con $f\ge0$ y borde cero la solución es $\ge0$.

### La función de Green como suma de modos

Sean $\varphi_n$ las autofunciones **normalizadas** ($\int\varphi_n^2=1$) con $-\Delta\varphi_n=\lambda_n\varphi_n$, $\varphi_n=0$ en el borde. Supongamos que $G(\cdot,\boldsymbol\xi)=\sum c_n\varphi_n$. Multiplica $-\Delta G=\delta$ por $\varphi_n$ e integra, pasando el laplaciano a $\varphi_n$ con Green: $\lambda_nc_n=\varphi_n(\boldsymbol\xi)$. Por tanto,

$$
G(\mathbf x,\boldsymbol\xi)=\sum_{n}\frac{\varphi_n(\mathbf x)\,\varphi_n(\boldsymbol\xi)}{\lambda_n}.\tag{12.9}
$$

Este cálculo es **formal**: intercambia sumas, integrales y la delta sin justificarlo, y en el plano la serie no converge absolutamente. En la barra sí es riguroso: $\varphi_n=\sqrt2\operatorname{sen}n\pi x$, la serie $\sum2\operatorname{sen}(n\pi x)\operatorname{sen}(n\pi\xi)/(n^2\pi^2)$ converge uniformemente, y es la [serie de senos](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html) de la tienda, que es continua y suave a trozos. Con Helmholtz el denominador es $n^2\pi^2-k^2$: ahí se ven las resonancias, y por qué un modo con $\varphi_n(\xi)=0$ no aparece. Que las autofunciones formen una base en general es el [teorema espectral](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html); el desarrollo con fuentes se usa en el [cap. 11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html).

## El método de las imágenes: el semiplano y el disco

Para hallar $h$ hay un truco de geometría. El **método de las imágenes** (*method of images*) pone fuentes ficticias **fuera** del dominio. Como están fuera, dentro son armónicas y no cambian $-\Delta G=\delta$; solo sirven para arreglar el borde.

Toma el **semiplano** $y>0$, con una pared en $y=0$ y la fuente en $\boldsymbol\xi=(a,b)$. El candidato natural para la imagen es el punto reflejado $\boldsymbol\xi'=(a,-b)$, porque sobre la pared cada punto está a la misma distancia de los dos. Falta decidir qué se pone allí. Pruébalo.

> **Laboratorio interactivo: La imagen del semiplano: elige la condición de la pared y el signo de la imagen**
>
> Elige qué pide la pared (temperatura cero, o aislada, sin flujo) y luego qué pones en el punto reflejado. Aparecen el campo y, debajo, la cantidad que la pared exige que sea cero. Mueve la fuente, arrastrando o con los deslizadores. Haz tu apuesta antes de cada intento, y prueba las dos paredes.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-lab-4

Con la regla encontrada, la demostración es una línea por cada caso.

**Teorema 12.14** (imágenes en el semiplano). Con $r=|\mathbf x-\boldsymbol\xi|$ y $r'=|\mathbf x-\boldsymbol\xi'|$, la función de Green del semiplano es

$$
\begin{gathered}
\text{Dirichlet:}\\G=\frac1{2\pi}\ln\frac{r'}{r},\\
\text{Neumann:}\\N=-\frac{\ln r+\ln r'}{2\pi}.
\end{gathered}\tag{12.10}
$$

**Demostración · [Teorema 12.14](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-semiplano).** Las dos son $-\ln r/(2\pi)$ más $\pm\ln r'/(2\pi)$, y el segundo sumando es armónico en $y>0$ porque $\boldsymbol\xi'$ está abajo. En $y=0$, $r=r'$, así que $G=0$. Para $N$, la derivada de $\ln r$ en $y$ es $(y-b)/r^2$ y la de $\ln r'$ es $(y+b)/r'^2$. En $y=0$ suman $(-b+b)/r^2=0$.

∎

A temperatura cero va un **sumidero** (signo $-1$, como el reflejo de una carga eléctrica en un conductor a tierra). Para una pared aislada va **otra fuente** igual: por simetría, nada cruza la pared. En un dominio no acotado conviene pedir además cómo crece la solución en el infinito; $G+y$ también se anula en la pared.

*Diagrama: **Las dos imágenes.** A la izquierda, la pared es una isoterma. A la derecha, las isotermas la cortan en ángulo recto: no hay flujo a través de ella.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-diagrama-9))

De $G$ sale enseguida la respuesta al borde. La normal exterior de la pared es $-y$, y

$$
\begin{gathered}-\frac{\partial G}{\partial n}=\frac{\partial G}{\partial y}\Big|_{y=0}\\=\frac1\pi\,\frac{b}{(x-a)^2+b^2},\end{gathered}
$$

que es el **núcleo de Poisson** del semiplano: $u(a,b)=\int_{-\infty}^\infty\dfrac{b\,g(x)\,dx}{\pi\,((x-a)^2+b^2)}$. El [Teorema 12.5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-representacion) se demostró en dominios acotados; aquí la fórmula da la solución acotada para $g$ acotada y continua, y lo anotamos sin demostrarlo.

### El disco

En el disco unidad la imagen de $\boldsymbol\xi\ne0$ es su **punto inverso** (*inverse point*) $\boldsymbol\xi^*=\boldsymbol\xi/|\boldsymbol\xi|^2$: en el mismo radio y a distancia $1/\rho$, con $\rho=|\boldsymbol\xi|$.

**Lema 12.15** (la distancia a la imagen). Si $|\mathbf x|=1$, entonces $\rho\,|\mathbf x-\boldsymbol\xi^*|=|\mathbf x-\boldsymbol\xi|$.

**Demostración · [Lema 12.15](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-inversion).** Desarrollando, $\rho^2|\mathbf x-\boldsymbol\xi^*|^2=\rho^2-2\,\mathbf x\cdot\boldsymbol\xi+1$, que es $|\mathbf x|^2-2\,\mathbf x\cdot\boldsymbol\xi+\rho^2=|\mathbf x-\boldsymbol\xi|^2$.

∎

*Diagrama: **El círculo de Apolonio.** Los puntos cuya distancia a $\boldsymbol\xi^*$ es siempre $1/\rho$ veces la distancia a $\boldsymbol\xi$ forman exactamente la circunferencia unidad.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-diagrama-10))

**Teorema 12.16** (imágenes en el disco). La función de Green de Dirichlet del disco unidad es, para $\boldsymbol\xi\ne0$,

$$
\begin{gathered}G(\mathbf x,\boldsymbol\xi)={}\\\frac1{2\pi}\ln\frac{\rho\,|\mathbf x-\boldsymbol\xi^*|}{|\mathbf x-\boldsymbol\xi|},\end{gathered}\tag{12.11}
$$

y para $\boldsymbol\xi=0$ es $-\ln|\mathbf x|/(2\pi)$.

**Demostración · [Teorema 12.16](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-disco).** Es $-\ln r/(2\pi)$ más $h=\ln(\rho\,|\mathbf x-\boldsymbol\xi^*|)/(2\pi)$, que es armónica en el disco porque $\boldsymbol\xi^*$ está fuera. En $|\mathbf x|=1$, por el [Lema 12.15](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-inversion), el cociente es $1$ y $G=0$. Con $\boldsymbol\xi=0$, $-\ln|\mathbf x|/(2\pi)$ ya vale $0$ en el borde.

∎

Con la fuente en $\boldsymbol\xi=(0{,}5;\,0)$, la imagen está en $(2;\,0)$ y en el centro $G(0,\boldsymbol\xi)=\ln2/(2\pi)=0{,}110318$. En un disco de radio $a$, la imagen es $a^2\boldsymbol\xi/|\boldsymbol\xi|^2$ y el cociente lleva además $1/a$.

**Concordancia con el cap. 5.** Escribe $\mathbf x$ en polares $(r,\theta)$ y $\boldsymbol\xi$ como $(\rho,\varphi)$, con $\psi=\theta-\varphi$. Entonces

$$
G=\frac1{4\pi}\ln\frac{1-2r\rho\cos\psi+r^2\rho^2}{r^2-2r\rho\cos\psi+\rho^2}.
$$

Derivando en $r$ y evaluando en $r=1$,

$$
-\frac{\partial G}{\partial r}\Big|_{r=1}=\frac1{2\pi}\,\frac{1-\rho^2}{1-2\rho\cos\psi+\rho^2}.
$$

Es exactamente el núcleo de la [fórmula de Poisson](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html), y el [Teorema 12.5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-representacion) con $f=0$ la devuelve. Lo que allí salió sumando una serie aquí sale de una fuente y su imagen: los pesos de Poisson son el flujo que una fuente puntual deja salir por cada arco del borde.

> **Laboratorio interactivo: La fuente puntual: mueve una carga dentro del disco y mira la función de Green y su imagen**
>
> Arrastra la fuente o usa los deslizadores. Arranca en $(0{,}5;\,0)$, donde $G(0,\boldsymbol\xi)=0{,}110318$. Cambia a «solo la fuente» y mira cómo el borde deja de estar a cero. Abajo, el flujo que sale por cada ángulo del borde: con la imagen es el núcleo de Poisson. Lleva la fuente hacia el borde y sigue el pico.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-lab-5

> **En la práctica.** **Dónde se usa hoy.** El **método de elementos de frontera** (*boundary element method*) escribe la solución con funciones de Green y solo malla el borde; los simuladores de antenas como NEC (*Numerical Electromagnetics Code*) usan el **método de los momentos** (*method of moments*), de la misma familia. En acústica, el método de las fuentes imagen de Allen y Berkley (1979) calcula la respuesta de una sala rectangular reflejando la fuente en las paredes; la biblioteca de Python `pyroomacoustics` lo implementa. Y la reverberación por convolución de los editores de audio es la superposición de este capítulo: la señal de entrada es una suma de impulsos, y cada uno recibe la misma respuesta.

## Ejercicios

**Ejercicio 12.1** ★☆☆. Con la $G$ de la barra, resuelve $-u''=x$ en $(0,1)$, $u(0)=u(1)=0$.

**Pista.** Parte la integral en $\xi<x$ y $\xi>x$.

**Solución.** $u(x)=(1-x)\int_0^x\xi\cdot\xi\,d\xi+x\int_x^1(1-\xi)\,\xi\,d\xi$. Las integrales valen $x^3/3$ y $\tfrac16-\tfrac{x^2}2+\tfrac{x^3}3$, y al sumar queda $u=x(1-x^2)/6$. Se comprueba: $u''=-x$.

**Ejercicio 12.2** ★★☆. Construye la función de Green de $-u''=f$ con $u(0)=0$, $u'(1)=0$ y úsala con $f=1$.

**Pista.** $y_1=x$, $y_2=1$.

**Solución.** $W=-1$, $C=1$ y $G=x_<$. Con $f=1$: $u=\int_0^x\xi\,d\xi+x\int_x^1d\xi=x-x^2/2$. En efecto $u(0)=0$, $u'(1)=0$ y $-u''=1$.

**Ejercicio 12.3** ★★☆. En la barra con extremos a cero, demuestra que si $f\ge0$ entonces $u\ge0$, y que $|u(x)|\le\tfrac18\max|f|$.

**Pista.** $G\ge0$, y calcula $\int_0^1G(x,\xi)\,d\xi$.

**Solución.** $G$ es producto de números no negativos, así que $u=\int Gf\ge0$ si $f\ge0$. Además $\int_0^1G\,d\xi$ es la solución con $f=1$, $x(1-x)/2$, cuyo máximo es $\tfrac18$. Luego $|u|\le\int G\,|f|\le\tfrac18\max|f|$: el problema depende continuamente de los datos.

**Ejercicio 12.4** ★★☆. ¿Para qué constante $c$ tiene solución $-u''-\pi^2u=x-c$, $u(0)=u(1)=0$? Hállalas todas.

**Pista.** Usa la [Teorema 12.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-resonancia). $\int_0^1x\operatorname{sen}\pi x\,dx=1/\pi$.

**Solución.** $\int(x-c)\operatorname{sen}\pi x=(1-2c)/\pi=0$ da $c=\tfrac12$. Una particular de $u''+\pi^2u=\tfrac12-x$ es $(\tfrac12-x)/\pi^2$; para anular los extremos se suma $-\cos(\pi x)/(2\pi^2)$. Todas: $u=\dfrac{\tfrac12-x-\tfrac12\cos\pi x}{\pi^2}+B\operatorname{sen}\pi x$.

**Ejercicio 12.5** ★★☆. En el semiplano, demuestra que $\int$ del núcleo de Poisson vale $1$, y resuelve Laplace con $g=1$ para $x>0$ y $g=0$ para $x<0$.

**Pista.** Es la derivada de una arcotangente.

**Solución.** $\int\dfrac{b\,dx}{\pi((x-a)^2+b^2)}=\dfrac1\pi\arctan\dfrac{x-a}b$, que entre $-\infty$ e $\infty$ vale $1$. Integrando solo en $x>0$: $u(a,b)=\tfrac12+\tfrac1\pi\arctan\dfrac ab$. En $a=0$ vale $\tfrac12$.

**Ejercicio 12.6** ★★☆. Halla con imágenes la función de Green de Dirichlet del cuadrante $x>0$, $y>0$.

**Pista.** Dos paredes: hacen falta tres imágenes.

**Solución.** Con la fuente en $(a,b)$, se refleja en cada eje y luego en los dos: cargas $-1$ en $(a,-b)$ y $(-a,b)$, y $+1$ en $(-a,-b)$. $G=\dfrac1{2\pi}\ln\dfrac{r_{(a,-b)}\,r_{(-a,b)}}{r_{(a,b)}\,r_{(-a,-b)}}$. En $y=0$ se emparejan distancias iguales y el cociente es $1$; lo mismo en $x=0$.

**Ejercicio 12.7** ★★★. Demuestra que en el disco unidad $\rho^2|\mathbf x-\boldsymbol\xi^*|^2-|\mathbf x-\boldsymbol\xi|^2=(1-|\mathbf x|^2)(1-\rho^2)$ y deduce que $G>0$ dentro.

**Pista.** Desarrolla los dos cuadrados.

**Solución.** $(|\mathbf x|^2\rho^2-2\mathbf x\cdot\boldsymbol\xi+1)-(|\mathbf x|^2-2\mathbf x\cdot\boldsymbol\xi+\rho^2)=(1-|\mathbf x|^2)(1-\rho^2)$. Dentro es positivo, así que el cociente del logaritmo en [(12.11)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#eq:edp12-disco) es mayor que $1$.

**Ejercicio 12.8** ★★★. Con la galería, usa [(12.9)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#eq:edp12-modos) en $x=\xi=\tfrac12$ para sumar $\sum_{j\ge0}1/(2j+1)^2$.

**Pista.** $G(\tfrac12,\tfrac12)=\tfrac14$.

**Solución.** $\tfrac14=\sum_n2\operatorname{sen}^2(n\pi/2)/(n^2\pi^2)=\dfrac2{\pi^2}\sum_{n\ \text{impar}}\dfrac1{n^2}$. Luego la suma es $\pi^2/8$, como en el [cap. 4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html).

## Con la IA

### Prompt para la IA: Construir Green paso a paso

```
Dame un problema de contorno en una dimensión con condiciones homogéneas. Pídeme y1, y2, el wronskiano, la constante y la comprobación del salto de la derivada, de a un paso, y corrígeme sin darme la solución. Incluye un caso en el que no exista función de Green.
```

### Prompt para la IA: Imágenes en otras geometrías

```
Propónme un dominio donde el método de las imágenes funcione (cuadrante, franja, semiespacio, esfera) y uno donde no. Pídeme que ponga las imágenes y sus signos y comprueba conmigo la condición en cada pared.
```

## La idea clave

Una fuente puntual es un pulso de área $1$ llevado al límite, y su respuesta, $G$, se construye pidiendo tres cosas: resolver la ecuación homogénea fuera del punto, cumplir el borde y saltar lo justo en la fuente. Después no queda nada que resolver: cada dato se convierte en una integral contra $G$ o contra su derivada normal. **Si se sabe la respuesta a una fuente puntual, se sabe la respuesta a cualquier fuente: es la función de Green.**

## Pruébate

### Pruébate

- **¿Qué cumple $G$ en $x=\xi$?**
  Respuesta: Es continua y $p\,G'$ baja en $1$.
- **¿Por qué no es $\delta$ una función?**
  Respuesta: Porque ninguna función nula fuera de un punto tiene integral $1$.
- **¿Para qué se corrige la solución fundamental con $h$?**
  Respuesta: Para que $G$ valga cero en el borde y desaparezca el dato que no se conoce.
- **¿Qué pasa en $k=n\pi$ con una fuente fuera de los nodos del modo $n$?**
  Respuesta: No hay solución.
- **¿Por qué no hay función de Green ordinaria con todo el borde aislado?**
  Respuesta: Porque el flujo que sale es cero y no puede igualar a la fuente.
- **¿Qué significa la simetría de $G$?**
  Respuesta: Que fuente y punto de medida se pueden intercambiar.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cuál es la respuesta a una fuerza puntual dentro de un fluido muy viscoso, y para qué sirve al estudiar cómo nadan las bacterias?
   Pista: busca «Stokeslet».
2. ¿Cómo usa la sismología funciones de Green para pasar del deslizamiento de una falla a las ondas que registra una estación?
   Pista: busca «seismic representation theorem Green's function».
3. ¿Qué condición se pide en el infinito a Helmholtz para que una antena solo emita?
   Pista: busca «Sommerfeld radiation condition».
4. ¿Cómo transforma la inversión de Kelvin las funciones armónicas?
   Pista: busca «Kelvin transform».
5. ¿Qué es el teorema de reciprocidad de Maxwell-Betti en estructuras?
   Pista: busca «Betti's theorem».

## Para saber más

### Para saber más

- [Green's function](https://en.wikipedia.org/wiki/Green%27s_function) · definición, construcción y tablas por ecuación, en inglés
- [Dirac delta function](https://en.wikipedia.org/wiki/Dirac_delta_function) · la delta como límite y como distribución, en inglés
- [Method of image charges](https://en.wikipedia.org/wiki/Method_of_image_charges) · las imágenes en electrostática, con el plano y la esfera, en inglés
- [Helmholtz equation](https://en.wikipedia.org/wiki/Helmholtz_equation) · de dónde sale y dónde aparece, en inglés
- [solve_bvp](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_bvp.html) · la función de SciPy que usa la práctica, en inglés
- [Simulación de salas con pyroomacoustics](https://pyroomacoustics.readthedocs.io/en/pypi-release/pyroomacoustics.room.html) · el método de las fuentes imagen en Python, en inglés
- [George Green en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Green/) · su ensayo de 1828, donde aparecen estas funciones, en inglés
