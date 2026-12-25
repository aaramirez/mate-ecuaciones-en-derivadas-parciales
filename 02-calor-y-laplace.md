---
titulo: "Las ecuaciones del calor y de Laplace"
curso: "Ecuaciones en derivadas parciales"
posicion: "Capítulo 02 de 13"
url: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Las ecuaciones del calor y de Laplace

*Una barra de cobre con el centro caliente se enfría de una manera que no se elige: cada punto cambia según lo que hacen sus vecinos. Este capítulo deduce esa regla a partir de dos ideas (la energía no se crea de la nada y el calor va de lo caliente a lo frío), la lleva a la placa y al sólido, escribe el laplaciano en otras coordenadas y pregunta qué queda cuando ya no cambia nada.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html.

El material de Matemática está en proceso de curado: puede tener errores.

Calienta una barra de cobre en el medio con un soplete y apártalo. El centro está muy caliente, los extremos no tanto. Un instante después el pico se ha aplanado un poco, y un poco más tarde otro tanto. Nadie decide cómo: en cada punto, la velocidad a la que cambia la temperatura está fijada por lo que pasa justo al lado. La pregunta de este capítulo es cuál es esa regla, y se contesta con una ecuación en derivadas parciales que sirve igual para una placa, para un sólido, para una gota de tinta y para ciertos precios.

*Diagrama: **El fenómeno.** La barra con el centro caliente y tres perfiles de temperatura, en $t=0$ (guiones), $0{,}05$ y $0{,}2$. El color de la barra usa la convención del curso: rojo caliente, azul frío, y el color del fondo para el neutro (la leyenda completa está en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html)). El tiempo va en unidades que se explican en la primera sección.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-diagrama-1))

Se supone lo de [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html) (derivadas parciales, gradiente, divergencia) y que ya sabes qué es una ecuación en derivadas parciales y una condición de borde, como en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html). No se supone física: cada magnitud se presenta con sus unidades.

## La ecuación del calor en una barra: conservación de la energía y la ley de Fourier

> **Imagínalo así.** Una fila de vasos de agua unidos por tubitos finos. El agua pasa del vaso más lleno al menos lleno, tanto más deprisa cuanto mayor es la diferencia. Si un vaso está más lleno que sus dos vecinos, baja; si está más vacío, sube; y lo que un vaso pierde lo gana otro, así que el agua total no cambia salvo por los grifos de los extremos. La temperatura en una barra se comporta así, con energía térmica en lugar de agua.

La barra es delgada y está envuelta en un aislante por los lados, de modo que el calor solo se mueve a lo largo de ella. Su largo es $L$ y su sección tiene área $A$. La incógnita es $u(x,t)$, la temperatura (en °C) en el punto $x$ en el instante $t$.

Necesitamos tres magnitudes. La **densidad** $\rho$ es la masa por volumen (kg/m³). El **calor específico** (*specific heat*) $c$ es la energía que hay que dar a un kilogramo para subirlo un grado (J/(kg·K); un grado kelvin mide lo mismo que un grado Celsius). Con ellas, la energía térmica por unidad de volumen es $c\rho u$ (J/m³), y la del tramo $[a,b]$ es

$$
\begin{gathered}
E(t)=A\int_a^b c\rho\,u(x,t)\,dx\\
\text{(en J)}.
\end{gathered}\tag{2.1}
$$

La tercera es el **flujo de calor** (*heat flux*) $\phi(x,t)$: la energía que atraviesa una sección por unidad de área y de tiempo (W/m²), contada **positiva cuando va hacia la derecha**. También puede haber una **fuente** (*source*) $q(x,t)$, energía que se genera dentro por unidad de volumen y de tiempo (W/m³): una resistencia eléctrica, una reacción química.

La **conservación de la energía** (*conservation of energy*) dice que la energía del tramo cambia solo por lo que entra, lo que sale y lo que se crea dentro. Por la cara izquierda entra $A\,\phi(a,t)$, por la derecha sale $A\,\phi(b,t)$:

$$
\begin{aligned}
\frac{dE}{dt}={}&A\,\phi(a,t)-A\,\phi(b,t)\\
&+A\int_a^b q(x,t)\,dx .
\end{aligned}\tag{2.2}
$$

*Diagrama: **El balance de un tramo.** El flujo $\phi$ positivo va hacia la derecha: en $a$ mete energía y en $b$ la saca. La fuente la crea dentro.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-diagrama-2))

Falta decir cómo se mueve el calor. La **ley de Fourier** (*Fourier's law*) es un hecho experimental: el flujo es proporcional a la pendiente de la temperatura y va en contra de ella,

$$
\phi=-K_0\,\frac{\partial u}{\partial x},\tag{2.3}
$$

con $K_0>0$ la **conductividad térmica** (*thermal conductivity*, W/(m·K)). El signo menos es lo que dice que el calor va de lo caliente a lo frío: si $u$ crece hacia la derecha ($u_x>0$), el flujo apunta a la izquierda.

**Lema 2.1** (una función continua con integral cero en todo tramo es cero). Si $F$ es continua en $(0,L)$ y $\int_a^bF(x)\,dx=0$ para todo $[a,b]\subset(0,L)$, entonces $F\equiv0$.

**Demostración · [Lema 2.1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-lema-nulo).** Supongamos $F(x_0)>0$. Por continuidad hay un tramo $[a,b]$ alrededor de $x_0$ donde $F\ge F(x_0)/2$. Entonces $\int_a^bF\ge (b-a)F(x_0)/2>0$, contra la hipótesis. El caso $F(x_0)<0$ es igual con $-F$.

∎

**Teorema 2.2** (la ecuación del calor en una barra). Sean $c$, $\rho$ y $K_0$ constantes positivas, $q$ continua y $u$ con $u_t$ y $u_{xx}$ continuas. Si [(2.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-balance) vale en todo tramo y se cumple la ley de Fourier [(2.3)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-fourier), entonces

$$
\begin{gathered}
u_t=k\,u_{xx}+Q,\\
k=\frac{K_0}{c\rho},\quad Q=\frac{q}{c\rho}.
\end{gathered}\tag{2.4}
$$

**Demostración · [Teorema 2.2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-calor-1d).** *Idea:* escribir todo el balance como una sola integral sobre el tramo. Como $u_t$ es continua se puede derivar dentro de la integral en [(2.1)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-energia), y por el teorema fundamental del cálculo $\phi(a,t)-\phi(b,t)=-\int_a^b\phi_x\,dx$. Cancelando $A$, el balance queda

$$
\int_a^b\Big(c\rho\,u_t+\phi_x-q\Big)dx=0 .
$$

Con la ley de Fourier, $\phi_x=-K_0u_{xx}$, y el integrando $c\rho u_t-K_0u_{xx}-q$ es continuo. Como la integral es cero en todo tramo, el [Lema 2.1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-lema-nulo) dice que el integrando es cero en todo punto. Dividiendo por $c\rho$ queda [(2.4)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-calor).

∎

El número $k$ es la **difusividad térmica** (*thermal diffusivity*), en m²/s. Dice lo deprisa que se reparte la temperatura, no la energía: un material puede conducir mucho y además guardar mucha energía por grado. El [valor tabulado](https://en.wikipedia.org/wiki/Thermal_diffusivity) para el cobre a 25 °C es $k\approx1{,}11\cdot10^{-4}$ m²/s.

*Diagrama: **El método de las leyes de conservación.** Los seis pasos que acabamos de dar sirven para la energía, para una masa de tinta o para una población. Lo único que cambia de un caso a otro es la última ley, la que dice cómo se mueve la cantidad.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-diagrama-3))

### La barra y la carpa

**Observación 2.3** (La galería). **La barra** (entra aquí; vuelve en los caps. [3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html), [11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html) y [13](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html)): $u_t=k\,u_{xx}$ en $[0,\pi]$ con $k=1$, sin unidades; su versión real es una barra de cobre de 1 m con $k=1{,}11\cdot10^{-4}$ m²/s. **La carpa** (entra aquí; vuelve en los caps. [3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html) y [4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html)): $f(x)=\min(x,\pi-x)$, el dato inicial en forma de tienda de campaña.

Las dos versiones de la barra son la misma con otras unidades. Para una barra de largo $L$ se mide la posición en la unidad $L/\pi$ y el tiempo en la unidad $L^2/(\pi^2k)$; en las nuevas variables, $k=1$. Con 1 m de cobre, la unidad de tiempo es $912{,}8$ s, unos quince minutos. Por ejemplo, $u=e^{-t}\operatorname{sen}x$ resuelve $u_t=u_{xx}$ (deriva y compruébalo): la joroba se desinfla sin cambiar de forma. Llega a la mitad en $t=\ln2$, que en el cobre son 10,55 minutos.

### Sube donde es cóncava hacia arriba

Sin fuente, el signo de $u_t$ es el de $u_{xx}$. Un valle ($u_{xx}>0$) se llena y una cima ($u_{xx}<0$) se aplana. La razón es que $u_{xx}$ compara cada punto con sus vecinos.

**Proposición 2.4** (la segunda derivada mide la distancia al promedio de los vecinos). Si $u$ tiene derivada cuarta continua cerca de $x$, entonces

$$
\begin{aligned}
&\frac{u(x+h)+u(x-h)}{2}-u(x)\\
&\quad=\frac{h^2}{2}u''(x)+O(h^4).
\end{aligned}
$$

**Demostración · [Proposición 2.4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-promedio).** Por Taylor, $u(x\pm h)=u\pm hu'+\tfrac{h^2}{2}u''\pm\tfrac{h^3}{6}u'''+O(h^4)$. Al sumar, los términos impares se cancelan: $u(x+h)+u(x-h)=2u+h^2u''+O(h^4)$. Dividiendo por 2 y restando $u$ sale la fórmula.

∎

*Diagrama: **Concavidad y cambio.** La ecuación del calor mueve cada punto hacia el promedio de sus vecinos: las cimas bajan y los valles suben, tanto más deprisa cuanto más curvado está el perfil.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-diagrama-4))

Fíjate en que una recta inclinada no cambia: en ella cada punto ya es el promedio de sus vecinos, aunque haya calor pasando.

> **Laboratorio interactivo: El balance de energía de un tramo de barra: mueve el tramo y mira el flujo que entra y el que sale**
>
> La barra es $[0,\pi]$ con extremos a 0 y $k=K_0=c\rho=1$. Arranca con la carpa en $t=0{,}1$, donde $u(\pi/2)=1{,}213972$. Lleva el tramo para que contenga el centro y luego para que no lo contenga, y compara $\phi(a)-\phi(b)$ con la variación de energía, que la página mide aparte, derivando la energía en el tiempo. Cambia a «joroba y valle» y elige un tramo por el que pase mucho calor sin que su energía cambie.
>
> Arrastra sobre la primera gráfica para mover el tramo entero. Una flecha que apunta hacia dentro del tramo trae calor; hacia fuera, se lo lleva.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-lab-1

## Barra finita: las condiciones de contorno y su significado físico

La ecuación [(2.4)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-calor) dice cómo cambia cada punto interior, pero no basta. Para una barra hace falta saber cómo empieza, $u(x,0)=f(x)$, y qué pasa en **los dos** extremos. Las **condiciones de contorno** (*boundary conditions*, o de borde) son esa segunda parte.

- **Dirichlet, temperatura fija**: $u(0,t)=T$. El extremo está en contacto con un depósito grande, por ejemplo agua con hielo, que le impone su temperatura y absorbe o entrega el calor que haga falta.
- **Neumann, flujo dado**: se prescribe $\phi$. El caso importante es el extremo **aislado** (*insulated*), sin paso de calor: por la ley de Fourier, $u_x=0$. No es lo mismo que $u=0$: aislar no dice nada sobre la temperatura del extremo.
- **Robin, intercambio con un entorno**: el extremo pierde calor en proporción a la diferencia con el aire o el líquido que lo rodea, que está a temperatura $T$. Es la **ley de enfriamiento de Newton** (*Newton's law of cooling*): el flujo que sale vale $H(u-T)$, con $H>0$ el coeficiente de intercambio.

El signo de la condición de Robin depende del extremo. La **normal exterior** (*outward normal*) $\mathbf n$ apunta fuera de la barra: hacia la izquierda en $x=0$ y hacia la derecha en $x=L$. La derivada en esa dirección, $\partial u/\partial n$, es $-u_x$ a la izquierda y $u_x$ a la derecha, y el flujo que sale es $-K_0\,\partial u/\partial n$ con el signo ya puesto en la definición. Igualando con $H(u-T)$ queda, en los dos extremos, una sola fórmula:

$$
\begin{gathered}
\frac{\partial u}{\partial n}+h\,(u-T)=0,\\
h=\frac{H}{K_0}>0 ,
\end{gathered}\tag{2.5}
$$

es decir, $u_x=h(u-T)$ en $x=0$ y $u_x=-h(u-T)$ en $x=L$. Compruébalo con un extremo derecho más caliente que el entorno: $u_x<0$, la temperatura baja al acercarse a él y el calor sale.

*Diagrama: **Las tres condiciones.** La condición se escribe con la derivada respecto de la normal exterior, y por eso en $x=0$ cambia de signo al escribirla con $u_x$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-diagrama-5))

Hay una cuarta posibilidad, la **periódica**, para una barra cerrada en anillo: no hay extremos y se pide que $u$ y $u_x$ coincidan al cerrar la vuelta. Se estudia en el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html).

Antes de seguir, haz una apuesta: con unos extremos dados, ¿qué perfil tendrá la barra cuando haya pasado mucho tiempo?

> **Laboratorio interactivo: Predice el equilibrio: elige el borde de cada extremo, dibuja tu apuesta de perfil final y mira la barra llegar al suyo**
>
> La barra es $[0,\pi]$ con $k=1$ y sin fuentes. Elige qué pasa en cada extremo (temperatura fija, aislado o perdiendo calor) y su dato, dibuja el perfil que esperas y pulsa «Ver la barra llegar». Empieza con los dos extremos aislados y la carpa. Después prueba dos fijos con temperaturas distintas, uno fijo y otro aislado, y uno que pierde calor. ¿Importa la forma inicial?
>
> Primero apuesta: dibuja con el dedo o el ratón el perfil que crees que quedará al final (o usa los dos deslizadores de la apuesta, que trazan una recta). Después pulsa el botón.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-lab-2

Si te equivocaste en algún caso, mejor: es donde la intuición necesita un teorema. El primero explica qué pasa con los extremos aislados.

**Teorema 2.5** (con los dos extremos aislados se conserva el calor total). Si $u_t=k\,u_{xx}$ en $0<x<L$, $t>0$, con $u_x(0,t)=u_x(L,t)=0$, y $u$, $u_t$, $u_x$, $u_{xx}$ son continuas hasta los extremos, entonces $\int_0^Lu(x,t)\,dx$ no depende de $t$. Con una fuente $Q$, su derivada es $\int_0^LQ\,dx$.

**Demostración · [Teorema 2.5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-conserva).** Derivando dentro de la integral y usando la ecuación y el teorema fundamental del cálculo,

$$
\begin{aligned}
&\frac{d}{dt}\int_0^Lu\,dx\\
&\quad=\int_0^L(k\,u_{xx}+Q)\,dx\\
&\quad=k\big[u_x(L,t)-u_x(0,t)\big]\\
&\qquad+\int_0^LQ\,dx\\
&\quad=\int_0^LQ\,dx .
\end{aligned}
$$

Sin fuente es cero, así que la integral es constante.

∎

Dividida por $L$, esa integral es la **temperatura media**. Si la barra aislada llega a una temperatura uniforme, esa temperatura tiene que ser la media del principio. (Que de verdad llegue a ser uniforme se ve en el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html); el ejercicio 8 da un primer argumento.)

La hipótesis de continuidad «hasta los extremos» no es un adorno: se cumple para $t>0$ con datos razonables, y en $t=0$ basta que $u(x,t)$ tienda a $f(x)$ de modo que la integral también lo haga.

> **Laboratorio interactivo: Una barra que se enfría: dibuja la temperatura inicial, elige los extremos y mira cómo evoluciona**
>
> La carpa con los dos extremos fijos a 0 en $t=1$ vale $u(\pi/2,1)=0{,}468416$. Elige otros datos, o dibuja el tuyo, y mueve el tiempo. Compara los extremos aislados con los fijos, y los mixtos. La segunda gráfica sigue la temperatura del punto medio y la media de la barra.
>
> Arrastra sobre la primera gráfica para dibujar tu propia temperatura inicial.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-lab-3

*Diagrama: **La carpa con dos parejas de extremos.** Con los extremos fijos a 0 el calor sale y todo tiende a 0. Aislados, el calor no sale y el perfil se aplana a la altura $\pi/4\approx0{,}785398$, el promedio de la carpa.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-diagrama-6))

Las soluciones exactas salen de la separación de variables del [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html). Mientras tanto, se pueden obtener con **diferencias finitas** (*finite differences*): se reemplaza la barra por puntos separados $\Delta x$ y el tiempo por saltos $\Delta t$, y las derivadas por cocientes. Con $r=k\,\Delta t/\Delta x^2$, el paso más simple es

$$
u_i^{n+1}=u_i^n+r\,\big(u_{i+1}^n-2u_i^n+u_{i-1}^n\big),
$$

que es la [Proposición 2.4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-promedio) escrita con puntos: cada uno se mueve hacia el promedio de sus vecinos. El valor de $r$ no se puede elegir a placer.

### Práctica (en la terminal): Diferencias finitas en la barra: r = 0,4 y r = 0,6

Usa la carpeta `edp` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html), con el entorno virtual activado. El programa resuelve $u_t=u_{xx}$ en $[0,\pi]$ con extremos a 0, la carpa y 20 tramos, con dos valores de $r$.

```
# Windows
cd $HOME\edp
.venv\Scripts\activate

# macOS y Linux
cd ~/edp
source .venv/bin/activate
```

1. Guarda este programa como `barra.py` en la carpeta.

```
"""La ecuación del calor en una barra con diferencias finitas explícitas, con r = k*dt/dx**2."""
import numpy as np
import matplotlib.pyplot as plt

L, k, tramos = np.pi, 1.0, 20
x = np.linspace(0, L, tramos + 1)
dx = x[1] - x[0]
carpa = np.minimum(x, L - x)

fig, ejes = plt.subplots(1, 2, figsize=(11, 4))
for r, eje in zip((0.4, 0.6), ejes):
    dt = r * dx**2 / k
    u = carpa.copy()
    for paso in range(1, 101):
        u[1:-1] += r * (u[2:] - 2 * u[1:-1] + u[:-2])
        if paso in (20, 50, 100):
            print(f"r = {r}: {paso:3d} pasos (t = {paso * dt:.3f}), máximo |u| = {np.abs(u).max():.6g}")
            eje.plot(x, u, label=f"{paso} pasos")
    eje.plot(x, carpa, "k--", label="inicio")
    eje.set_title(f"r = {r}")
    eje.set_xlabel("x")
    eje.legend()
fig.tight_layout()
plt.savefig("barra.png", dpi=120)
plt.show()
```

2. Ejecútalo.

```
python barra.py
```

En esta máquina imprimió esto y guardó `barra.png`:

```
r = 0.4:  20 pasos (t = 0.197), máximo |u| = 1.07022
r = 0.4:  50 pasos (t = 0.493), máximo |u| = 0.779305
r = 0.4: 100 pasos (t = 0.987), máximo |u| = 0.474183
r = 0.6:  20 pasos (t = 0.296), máximo |u| = 7.30522
r = 0.6:  50 pasos (t = 0.740), máximo |u| = 95394.6
r = 0.6: 100 pasos (t = 1.480), máximo |u| = 1.12178e+12
```

3. Prueba con `r` igual a $0{,}5$ y a $0{,}51$, y con 40 tramos manteniendo $r$.

**Qué observar:** con $r=0{,}4$ el máximo baja, como debe. Con $r=0{,}6$ aparecen oscilaciones de signo alternado que crecen sin fin, y no es un error de programación ni un fenómeno físico: el paso de tiempo es demasiado grande para el esquema. La condición para que sea estable es $r\le\tfrac12$, y la estudia [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

## El calor en 2 y 3 dimensiones con el teorema de la divergencia

El **teorema de la divergencia** (*divergence theorem*) está en [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html) (en el plano, el [teorema de Green](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html) en su forma de flujo). Ahora $\Omega$ es una región de $\mathbb R^2$ o $\mathbb R^3$, con borde $\partial\Omega$ y normal exterior $\mathbf n$. La temperatura es $u(\mathbf x,t)$ y el flujo es un vector $\boldsymbol\phi$: la energía que atraviesa una superficie con normal $\mathbf n$, por unidad de área y de tiempo, es $\boldsymbol\phi\cdot\mathbf n$. La ley de Fourier en varias dimensiones es

$$
\boldsymbol\phi=-K_0\,\nabla u,\tag{2.6}
$$

el calor va por donde la temperatura baja más deprisa, perpendicular a las isotermas. Para una región $D$ cualquiera dentro de $\Omega$, el balance es

$$
\begin{aligned}
&\frac{d}{dt}\int_Dc\rho\,u\,dV\\
&\quad=-\oint_{\partial D}\boldsymbol\phi\cdot\mathbf n\,dS\\
&\qquad+\int_Dq\,dV .
\end{aligned}\tag{2.7}
$$

El signo menos está porque $\mathbf n$ apunta hacia fuera: $\boldsymbol\phi\cdot\mathbf n>0$ es calor que se va.

*Diagrama: **El balance en una región.** Las flechas son el flujo $-K_0\nabla u$ en el borde de $D$: van de la mancha caliente a la fría, y solo lo que cruza $\partial D$ cambia la energía de dentro.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-diagrama-7))

**Teorema 2.6** (la ecuación del calor en el plano y en el espacio). Sean $c,\rho,K_0$ constantes positivas, $q$ continua y $u$ con $u_t$ y sus segundas derivadas continuas en $\Omega$. Si [(2.7)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-balance3) vale en toda bola $D$ contenida en $\Omega$ y se cumple [(2.6)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-fourier3), entonces

$$
u_t=k\,\Delta u+Q,\tag{2.8}
$$

donde $\Delta u=u_{x_1x_1}+\dots+u_{x_dx_d}$ es el **laplaciano** (*Laplacian*, también escrito $\nabla^2u$) en dimensión $d=2$ o $3$.

**Demostración · [Teorema 2.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-calor-3d).** *Idea:* convertir la integral de borde en una de volumen y usar que la región es cualquiera. Por el teorema de la divergencia, $\oint_{\partial D}\boldsymbol\phi\cdot\mathbf n\,dS=\int_D\nabla\cdot\boldsymbol\phi\,dV=-K_0\int_D\Delta u\,dV$. Derivando dentro de la integral de la izquierda, [(2.7)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-balance3) queda $\int_D\big(c\rho\,u_t-K_0\Delta u-q\big)dV=0$. El integrando $F$ es continuo. Si $F(\mathbf x_0)>0$, hay una bola $D$ alrededor de $\mathbf x_0$ donde $F\ge F(\mathbf x_0)/2$, y su integral sería positiva; igual si $F(\mathbf x_0)<0$. Luego $F\equiv0$.

∎

La [Proposición 2.4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-promedio) tiene su versión aquí: $\Delta u$ compara el valor en un punto con el promedio en un círculo o una esfera pequeños a su alrededor (el [cap. 8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html) lo hace preciso). Las condiciones de borde son las mismas con $\partial u/\partial n$: $u=T$, $\partial u/\partial n=0$ o $\partial u/\partial n+h(u-T)=0$ sobre $\partial\Omega$.

> **Laboratorio interactivo: El calor en una placa: pinta una región caliente, pon un contorno y compara el flujo neto con la variación de energía**
>
> La placa es $[0,\pi]^2$ con el borde aislado, dividida en $40\times40$ celdas. Arrastra el contorno o pinta calor y frío, y luego pulsa «Dejar correr». Las flechas muestran hacia dónde pasa el calor a través de cada lado. Comprueba que el flujo neto hacia dentro coincide siempre con la variación de energía, y que la energía de toda la placa no cambia. Con un contorno alrededor de la mancha caliente, ¿qué signo tiene el neto?
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-lab-4

En este laboratorio la igualdad es exacta, no aproximada: cada celda intercambia calor con sus vecinas, y lo que una pierde lo gana otra, así que al sumar las de dentro solo sobrevive lo que cruza el contorno. Es el mismo mecanismo que hay detrás del teorema de la divergencia, y el que usan los métodos de **volúmenes finitos** (*finite volume methods*).

## El laplaciano en coordenadas cilíndricas y esféricas

Un tubo, un tambor o un planeta no se describen bien con $x$, $y$, $z$. Hay que escribir $\Delta$ en las coordenadas que siguen la forma del dominio. En el plano son las **polares** $(r,\theta)$, con $x=r\cos\theta$, $y=r\operatorname{sen}\theta$. En el espacio, las **cilíndricas** $(r,\theta,z)$ añaden la altura; las **esféricas** $(r,\theta,\varphi)$ usan la distancia al origen $r$, el ángulo $\theta$ medido desde el eje $z$ y la longitud $\varphi$, con $x=r\operatorname{sen}\theta\cos\varphi$, $y=r\operatorname{sen}\theta\operatorname{sen}\varphi$, $z=r\cos\theta$. La letra $\theta$ cambia de oficio entre cilíndricas y esféricas; la convención de las esféricas es la del [cap. 9](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html).

*Diagrama: **Tres sistemas.** Polares y cilíndricas comparten el ángulo del plano; en las esféricas, $\theta$ se mide desde el eje y $\varphi$ da la vuelta.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-diagrama-8))

**Teorema 2.7** (el laplaciano en polares, cilíndricas y esféricas). Sea $u$ con segundas derivadas continuas. Fuera del origen (polares), del eje $z$ (cilíndricas y esféricas):

$$
\begin{gathered}
\Delta u=u_{rr}+\frac1r u_r+\frac1{r^2}u_{\theta\theta}\\
\text{(polares)},
\end{gathered}\tag{2.9}
$$

$$
\begin{aligned}
\Delta u={}&u_{rr}+\frac1r u_r\\
&+\frac1{r^2}u_{\theta\theta}+u_{zz}\\
&\text{(cilíndricas)},
\end{aligned}\tag{2.10}
$$

$$
\begin{aligned}
\Delta u={}&u_{rr}+\frac2r u_r\\
&+\frac1{r^2}u_{\theta\theta}\\
&+\frac{\cot\theta}{r^2}u_\theta\\
&+\frac{u_{\varphi\varphi}}{r^2\operatorname{sen}^2\theta}\\
&\text{(esféricas)}.
\end{aligned}\tag{2.11}
$$

**Demostración · [Teorema 2.7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-polares).** **Polares.** De $r^2=x^2+y^2$ y $\tan\theta=y/x$ salen $r_x=\cos\theta$, $r_y=\operatorname{sen}\theta$, $\theta_x=-\operatorname{sen}\theta/r$, $\theta_y=\cos\theta/r$. Por la regla de la cadena,

$$
\begin{gathered}
u_x=\cos\theta\,u_r-\frac{\operatorname{sen}\theta}{r}u_\theta,\\
u_y=\operatorname{sen}\theta\,u_r+\frac{\cos\theta}{r}u_\theta .
\end{gathered}
$$

Se aplica otra vez la misma regla: $u_{xx}=\cos\theta\,\partial_r(u_x)-\frac{\operatorname{sen}\theta}{r}\partial_\theta(u_x)$. Las dos derivadas son $\partial_r(u_x)=\cos\theta\,u_{rr}+\frac{\operatorname{sen}\theta}{r^2}u_\theta-\frac{\operatorname{sen}\theta}{r}u_{r\theta}$ y $\partial_\theta(u_x)=-\operatorname{sen}\theta\,u_r+\cos\theta\,u_{r\theta}-\frac{\cos\theta}{r}u_\theta-\frac{\operatorname{sen}\theta}{r}u_{\theta\theta}$. Al juntarlas,

$$
\begin{aligned}
u_{xx}={}&\cos^2\theta\,u_{rr}\\
&-\frac{2\operatorname{sen}\theta\cos\theta}{r}u_{r\theta}\\
&+\frac{\operatorname{sen}^2\theta}{r^2}u_{\theta\theta}+\frac{\operatorname{sen}^2\theta}{r}u_r\\
&+\frac{2\operatorname{sen}\theta\cos\theta}{r^2}u_\theta .
\end{aligned}
$$

El mismo cálculo para $u_{yy}$ da

$$
\begin{aligned}
u_{yy}={}&\operatorname{sen}^2\theta\,u_{rr}\\
&+\frac{2\operatorname{sen}\theta\cos\theta}{r}u_{r\theta}\\
&+\frac{\cos^2\theta}{r^2}u_{\theta\theta}+\frac{\cos^2\theta}{r}u_r\\
&-\frac{2\operatorname{sen}\theta\cos\theta}{r^2}u_\theta .
\end{aligned}
$$

Al sumar, los términos cruzados se cancelan y $\cos^2+\operatorname{sen}^2=1$: queda [(2.9)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-polares).

**Cilíndricas.** $z$ no interviene en el cambio de $(x,y)$, así que solo se añade $u_{zz}$: [(2.10)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-cilindricas).

**Esféricas.** Llamemos $s=r\operatorname{sen}\theta$ a la distancia al eje, de modo que $(s,\varphi,z)$ son cilíndricas y

$$
\begin{aligned}
\Delta u={}&\big(u_{zz}+u_{ss}\big)+\frac1s u_s\\
&+\frac1{s^2}u_{\varphi\varphi}.
\end{aligned}
$$

Ahora, en el semiplano $(z,s)$, los números $r,\theta$ son **polares**: $z=r\cos\theta$, $s=r\operatorname{sen}\theta$. Aplicando [(2.9)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-polares) a ese plano, $u_{zz}+u_{ss}=u_{rr}+\frac1ru_r+\frac1{r^2}u_{\theta\theta}$. Y de la regla de la cadena anterior (con $s$ en el papel de $y$), $u_s=\operatorname{sen}\theta\,u_r+\frac{\cos\theta}{r}u_\theta$, luego $\frac1su_s=\frac1ru_r+\frac{\cot\theta}{r^2}u_\theta$. Sumando todo sale [(2.11)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-esfericas).

∎

Los términos con $1/r$ no son un capricho: un círculo más lejano es más largo, y el flujo que sale de un anillo crece con $r$ aunque $u_r$ no cambie.

**Ejemplo 2.8** (dos soluciones radiales). Si $u$ solo depende de $r$, en el plano $\Delta u=u_{rr}+u_r/r=\frac1r(r\,u_r)_r$. Por tanto $\Delta u=0$ fuera del origen da $r\,u_r=B$, es decir $u=A+B\ln r$. En el espacio, $\Delta u=\frac1{r^2}(r^2u_r)_r$, y sale $u=A+B/r$. La misma ecuación tiene soluciones distintas según la dimensión.

> **Laboratorio interactivo: El laplaciano en otras coordenadas: elige una función y mira la suma de sus términos en polares, cilíndricas o esféricas**
>
> La calculadora deriva numéricamente en las coordenadas elegidas y muestra cada término, su suma y el laplaciano calculado en cartesianas, que deben coincidir. Empieza con $e^x\cos y$: los tres términos polares no son cero y aun así suman cero. Compara $\ln$ y $1/r$ en cilíndricas y esféricas, y mira qué término carga con el peso cerca del eje.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-lab-5

## Temperatura de equilibrio y la ecuación de Laplace

Si las fuentes y las condiciones de borde no dependen del tiempo, suele ocurrir que, pasado mucho tiempo, la temperatura deje de cambiar. Una **temperatura de equilibrio** (*steady state*, o estado estacionario) es una solución con $u_t=0$:

$$
-\Delta u=\frac{Q}{k}\quad\text{en }\Omega .\tag{2.12}
$$

Es la **ecuación de Poisson** (*Poisson equation*). Sin fuentes queda la **ecuación de Laplace** (*Laplace equation*), $\Delta u=0$, y sus soluciones se llaman **armónicas** (*harmonic functions*). En el equilibrio, $\Delta u=0$ dice que cada punto ya es el promedio de sus vecinos: nada lo empuja.

En una barra sin fuente la ecuación es $u''=0$, así que $u=\alpha+\beta x$: **todo equilibrio sin fuentes en una dimensión es una recta**. Los extremos fijan $\alpha$ y $\beta$.

| Extremo izquierdo | Extremo derecho | Equilibrio en $[0,L]$ |
|---|---|---|
| $u=T_1$ | $u=T_2$ | $T_1+(T_2-T_1)\,x/L$ |
| $u=T_1$ | aislado | $T_1$ |
| aislado | $u=T_2$ | $T_2$ |
| aislado | aislado | la media de $f$ |
| Robin $(h_1,T_1)$ | Robin $(h_2,T_2)$ | $T_1+\beta/h_1+\beta x$, con $\beta=\dfrac{T_2-T_1}{L+1/h_1+1/h_2}$ |

Los casos con un solo Robin salen de la última fila: si el otro extremo es fijo, se quita su término $1/h$; si es aislado, $u$ es constante e igual a la temperatura del extremo que no lo es.

**Ejemplo 2.9** (tres equilibrios). (a) En $[0,\pi]$ con $u(0)=20$ y $u(\pi)=80$, $u=20+60x/\pi$, y en $x=\pi/4$ vale $35$. (b) En $[0,1]$ con $u(0)=0$ y $u'(1)+h(u(1)-3)=0$: $u=\beta x$ con $\beta=3h/(1+h)$. Con $h=1$, $u(1)=1{,}5$: el extremo no llega a la temperatura del entorno, $3$, porque el calor que recibe por Robin tiene que salir por la izquierda. (c) La carpa con los dos extremos aislados tiende a su media, $\pi/4\approx0{,}785398$.

*Diagrama: **Rectas de equilibrio.** El dato inicial solo importa en el caso aislado, donde fija la altura de la horizontal. En los demás, el equilibrio lo dictan los extremos.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-diagrama-9))

Observa el caso (b) y compara con el laboratorio 2: con un solo extremo que deja pasar calor, la media inicial se olvida. Solo cuando el calor no puede salir ni entrar queda memoria del principio.

### No todo problema tiene equilibrio

Con extremos aislados y una fuente, el [Teorema 2.5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-conserva) dice que la media sube o baja a razón de $\frac1L\int Q$. Si $\int Q\ne0$, no hay equilibrio: el calor se acumula. En general vale lo siguiente.

**Proposición 2.10** (compatibilidad del problema de Neumann). Si $-\Delta u=Q/k$ en $\Omega$ con $\partial u/\partial n=g$ en $\partial\Omega$, con $u$ de clase $C^2$ hasta el borde de un dominio acotado y de borde suave, entonces

$$
\int_\Omega Q\,dV+k\oint_{\partial\Omega}g\,dS=0 .
$$

**Demostración · [Proposición 2.10](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-compatibilidad).** Por el teorema de la divergencia, $\int_\Omega\Delta u\,dV=\oint_{\partial\Omega}\nabla u\cdot\mathbf n\,dS=\oint_{\partial\Omega}g\,dS$. Por la ecuación, el lado izquierdo es $-\frac1k\int_\Omega Q\,dV$. Multiplicando por $k$ e igualando queda la fórmula.

∎

Con $Q=0$ pide $\oint g\,dS=0$: lo que entra por el borde tiene que salir. Y aunque exista, la solución de Neumann no es única: si $u$ es solución, $u+\text{constante}$ también. En el problema de evolución la constante la fija la media inicial. Que no haya más soluciones que esas, y que el problema de Dirichlet tenga una sola, se demuestra en el [cap. 8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html). Cómo calcularlas en un rectángulo y en un disco, en el [cap. 5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html).

## La difusión fuera de la física: tintas, poblaciones y precios

La deducción solo usó dos cosas: algo que se conserva y un flujo que va de donde hay más a donde hay menos. Por eso la misma ecuación aparece en sitios sin temperatura.

**Tinta.** La concentración $c$ de una sustancia que se difunde cumple el balance con $J=-D\nabla c$, la **ley de Fick** (*Fick's law*, 1855), con $D$ el **coeficiente de difusión** (*diffusion coefficient*). El resultado es $c_t=D\,\Delta c$, la ecuación del calor con otra letra. El mismo fenómeno visto desde las partículas es el **movimiento browniano** (*Brownian motion*), que Einstein relacionó con la difusión en 1905 y que está en [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/11-movimiento-browniano.html).

**Poblaciones.** Si $n$ es la densidad de animales que se mueven al azar y además se reproducen, la ley de conservación lleva una fuente: $n_t=D\,\Delta n+r\,n$ (Skellam, 1951). Con una reproducción que se frena, $r\,n(1-n)$, aparece la ecuación de **Fisher-KPP** (1937), que tiene frentes que avanzan. Es la primera ecuación de **reacción-difusión** (*reaction-diffusion*).

**Precios.** La ecuación de **Black-Scholes** (1973), que da el precio teórico de una opción financiera bajo sus supuestos, se convierte en la ecuación del calor con un cambio de variables. El tema está en [Finanzas cuantitativas](https://aaramirez.github.io/finanzas-cuantitativas/temario.html); aquí no hay consejo de inversión.

*Diagrama: **Una ecuación, tres lecturas.** Cambia qué es la incógnita y qué es la constante; las campanas que se ensanchan son las mismas.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-diagrama-10))

Las diferencias importan. El calor en este modelo se propaga a velocidad infinita: una mancha en un extremo se nota, aunque de modo inapreciable, en toda la barra enseguida. Es una propiedad del modelo, no de la materia, y contrasta con las ondas del [cap. 6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html), que viajan a velocidad finita. El núcleo del calor del [cap. 13](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html) la hace explícita.

> **En la práctica.** **Dónde se usa hoy.** La simulación térmica de circuitos integrados y de edificios resuelve $u_t=k\,\Delta u+Q$ en geometrías reales, donde no hay fórmula. Lo habitual son **elementos finitos** (*finite elements*), con bibliotecas abiertas como [FEniCS](https://fenicsproject.org/), [deal.II](https://www.dealii.org/) o [FreeFEM](https://freefem.org/), y volúmenes finitos, como en [OpenFOAM](https://www.openfoam.com/). En imágenes, aplicar un **desenfoque gaussiano** (*Gaussian blur*) equivale a resolver la ecuación del calor sobre los tonos, la idea de fondo del [espacio de escalas](https://en.wikipedia.org/wiki/Scale_space).

## Ejercicios

**Ejercicio 2.1** ★☆☆. En la barra de cobre de 1 m, $u=e^{-t}\operatorname{sen}x$ (en unidades sin dimensión). ¿En cuántos minutos la amplitud baja a la cuarta parte?

**Pista.** La unidad de tiempo es $912{,}8$ s.

**Solución.** $e^{-t}=1/4$ da $t=\ln4=1{,}386294$. En segundos, $1{,}386294\cdot912{,}8\approx1265$, unos $21{,}1$ minutos: el doble de lo que tarda en llegar a la mitad (10,55).

**Ejercicio 2.2** ★☆☆. Comprueba que $u=e^{-t}\operatorname{sen}x+\tfrac13e^{-9t}\operatorname{sen}3x$ resuelve $u_t=u_{xx}$ con extremos a 0, y describe qué término queda al cabo de $t=1$.

**Pista.** Cada sumando resuelve la ecuación y la ecuación es lineal y homogénea.

**Solución.** $(e^{-n^2t}\operatorname{sen}nx)_t=-n^2e^{-n^2t}\operatorname{sen}nx=(e^{-n^2t}\operatorname{sen}nx)_{xx}$, y ambos se anulan en $0$ y $\pi$. En $t=1$ el primero tiene amplitud $e^{-1}=0{,}367879$ y el segundo $\tfrac13e^{-9}\approx4{,}1\cdot10^{-5}$: solo queda el primero.

**Ejercicio 2.3** ★☆☆. En el equilibrio con $u(0)=20$, $u(\pi)=80$, halla el flujo en cada punto y su sentido.

**Pista.** $\phi=-K_0u_x$.

**Solución.** $u=20+60x/\pi$, luego $\phi=-K_0\cdot60/\pi$, constante y negativo: el calor va hacia la izquierda, de 80 a 20. Que sea constante es lo que dice el equilibrio: en cada tramo entra lo mismo que sale.

**Ejercicio 2.4** ★★☆. Deduce el equilibrio de la última fila de la tabla: $u''=0$ en $(0,L)$ con Robin $(h_1,T_1)$ a la izquierda y $(h_2,T_2)$ a la derecha.

**Pista.** Con $u=\alpha+\beta x$, usa $u'(0)=h_1(u(0)-T_1)$ y $u'(L)=-h_2(u(L)-T_2)$.

**Solución.** La primera da $\beta=h_1(\alpha-T_1)$, o $\alpha=T_1+\beta/h_1$. La segunda, $\beta=-h_2(\alpha+\beta L-T_2)$, es decir $\beta/h_2=T_2-T_1-\beta/h_1-\beta L$. Despejando, $\beta=(T_2-T_1)/(L+1/h_1+1/h_2)$.

**Ejercicio 2.5** ★★☆. Estudia $u_t=u_{xx}+Q(x)$ en $(0,\pi)$ con extremos aislados para $Q=1$ y para $Q=\cos x$.

**Pista.** Calcula la media de $u$ con el [Teorema 2.5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-conserva).

**Solución.** Con $Q=1$, la media crece como $\bar u(0)+t$: no hay equilibrio, y la compatibilidad falla porque $\int_0^\pi1\,dx=\pi\ne0$. Con $Q=\cos x$, $\int_0^\pi\cos x\,dx=0$: la media se conserva y los equilibrios son $-v''=\cos x$, o sea $v=\cos x+C$, que cumple $v'(0)=v'(\pi)=0$. La constante $C$ es la media inicial, porque $\int_0^\pi\cos x=0$.

**Ejercicio 2.6** ★★☆. Halla el equilibrio radial sin fuentes (a) entre dos circunferencias de radios 1 y 2, a temperaturas 1 y 0; (b) entre dos esferas con los mismos radios y temperaturas. ¿Cuánto vale en $r=1{,}5$ en cada caso?

**Pista.** Usa el [Ejemplo 2.8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-ej-armonicas).

**Solución.** (a) $u=A+B\ln r$ con $u(1)=1$, $u(2)=0$: $u=1-\ln r/\ln2$, y en $1{,}5$ vale $0{,}415037$. (b) $u=A+B/r$: $u=2/r-1$, y en $1{,}5$ vale $1/3$. En el espacio la temperatura cae más deprisa cerca de la superficie interior.

**Ejercicio 2.7** ★★☆. Una barra de sección variable $A(x)>0$ tiene flujo total $A(x)\phi(x)$. Deduce su ecuación y halla el equilibrio sin fuentes si $A=(1+x)^2$, $u(0)=0$, $u(1)=1$.

**Pista.** El balance es $\frac{d}{dt}\int_a^bc\rho Au=A(a)\phi(a)-A(b)\phi(b)$.

**Solución.** Como en el [Teorema 2.2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-calor-1d), $c\rho A\,u_t+(A\phi)_x=0$, así que $u_t=\dfrac kA(A\,u_x)_x$. En equilibrio $(1+x)^2u'=B$, de donde $u=C-B/(1+x)$. Las condiciones dan $u=2-\dfrac{2}{1+x}=\dfrac{2x}{1+x}$. No es una recta: el flujo total es constante y en la parte ancha basta menos pendiente.

**Ejercicio 2.8** ★★★. Con extremos aislados y sin fuente, sea $m$ la media y $V(t)=\int_0^L(u-m)^2dx$. Demuestra que $V'=-2k\int_0^Lu_x^2\,dx\le0$ y concluye que $V$ solo deja de bajar cuando $u$ es constante.

**Pista.** Deriva dentro de la integral, usa la ecuación e integra por partes.

**Solución.** $m$ es constante por el [Teorema 2.5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-conserva). Entonces $V'=\int_0^L2(u-m)u_t\,dx=2k\int_0^L(u-m)u_{xx}\,dx=2k\big[(u-m)u_x\big]_0^L-2k\int_0^Lu_x^2\,dx$. El corchete es cero porque $u_x=0$ en los extremos. Así $V'\le0$, y $V'=0$ en un instante solo si $u_x\equiv0$, es decir si $u$ es constante (entonces igual a $m$). Para saber que $V$ tiende a 0 hace falta un argumento más, que da el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html).

## Con la IA

### Prompt para la IA: Revisa mi balance

```
Voy a deducir la ecuación de una cantidad que se conserva (energía, tinta, coches en una carretera). Pídeme, de a uno, qué se conserva, sus unidades, el flujo y su signo, la fuente y la ley del flujo. Señala el primer paso que no esté justificado sin darme la solución.
```

### Prompt para la IA: Signos en los extremos

```
Descríbeme una barra con extremos distintos (aislado, fijo, que pierde o gana calor por convección) y pídeme que escriba las condiciones con la normal exterior en cada extremo. Corrige mis signos con un caso numérico concreto.
```

## La idea clave

La energía no aparece ni desaparece y el calor va de lo caliente a lo frío: con eso basta para escribir $u_t=k\,\Delta u+Q$. El laplaciano compara cada punto con sus vecinos, así que la temperatura se mueve hacia el promedio y, cuando ya no puede acercarse más, queda una solución de Laplace o de Poisson que dictan las condiciones de borde. **La ecuación del calor dice que la temperatura sube donde el perfil es cóncavo hacia arriba: el calor va de lo caliente a lo frío.**

## Pruébate

### Pruébate

- **¿Por qué lleva un signo menos la ley de Fourier?**
  Respuesta: Porque el calor va de lo caliente a lo frío: el flujo apunta en contra de la pendiente de la temperatura.
- **¿Qué condición escribe un extremo aislado? ¿Y en qué se distingue de la temperatura cero?**
  Respuesta: $u_x=0$ (no hay flujo); $u=0$ fija la temperatura y deja pasar el calor que haga falta.
- **En $x=0$, ¿qué signo tiene la condición de Robin con $u_x$?**
  Respuesta: $u_x=h(u-T)$, porque la normal exterior apunta a la izquierda.
- **¿Qué se conserva con los dos extremos aislados y sin fuente?**
  Respuesta: La integral de $u$, o sea la temperatura media.
- **¿Cómo son los equilibrios sin fuentes en una barra?**
  Respuesta: Rectas $\alpha+\beta x$.
- **¿Por qué el problema de Neumann tiene soluciones solo si se cumple una condición?**
  Respuesta: En equilibrio, lo que entra por el borde más lo que se crea tiene que salir: $\int Q+k\oint g=0$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué pasa con la ecuación del calor si la conductividad depende de la temperatura?
   Pista: busca «nonlinear heat equation».
2. ¿Por qué la ley de Fourier predice que una perturbación se nota al instante en toda la barra, y qué modelos la corrigen?
   Pista: busca «Cattaneo equation».
3. ¿Qué unidades tiene el coeficiente de intercambio $H$ y de qué depende en la convección de aire?
   Pista: busca «heat transfer coefficient».
4. ¿Cómo se deduce la ecuación de la continuidad de un fluido y en qué se parece a la de la energía?
   Pista: busca «continuity equation».
5. ¿Qué es la ecuación de Fokker-Planck?
   Pista: busca «Fokker–Planck equation».

## Para saber más

### Para saber más

- [Heat equation](https://en.wikipedia.org/wiki/Heat_equation) · la ecuación, su deducción y sus propiedades, en inglés
- [Thermal conduction](https://en.wikipedia.org/wiki/Thermal_conduction) · la ley de Fourier y la conducción, en inglés
- [Thermal diffusivity](https://en.wikipedia.org/wiki/Thermal_diffusivity) · la tabla de difusividades de materiales, en inglés
- [Del in cylindrical and spherical coordinates](https://en.wikipedia.org/wiki/Del_in_cylindrical_and_spherical_coordinates) · el laplaciano y otros operadores en varias coordenadas, en inglés
- [Robin boundary condition](https://en.wikipedia.org/wiki/Robin_boundary_condition) · la condición mixta y sus usos, en inglés
- [Fick's laws of diffusion](https://en.wikipedia.org/wiki/Fick%27s_laws_of_diffusion) · la difusión de materia, en inglés
- [Fisher's equation](https://en.wikipedia.org/wiki/Fisher%27s_equation) · reacción-difusión en una población, en inglés
- [Joseph Fourier en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Fourier/) · su vida y la memoria de 1807 sobre el calor, en inglés
