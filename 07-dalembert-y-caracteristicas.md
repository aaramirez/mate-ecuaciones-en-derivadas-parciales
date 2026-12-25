---
titulo: "La solución de D'Alembert y el método de características"
curso: "Ecuaciones en derivadas parciales"
posicion: "Capítulo 07 de 13"
url: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La solución de D'Alembert y el método de características

*Da un tirón en mitad de una cuerda muy larga: la joroba se parte en dos que se alejan sin deformarse. Este capítulo demuestra que en una dimensión toda onda es la suma de una que va a la derecha y otra que va a la izquierda, escribe la solución con una sola fórmula, mide qué datos deciden lo que pasa en un punto y sigue el rebote de las ondas en los extremos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html.

El material de Matemática está en proceso de curado: puede tener errores.

Sujeta una cuerda muy larga, apártala en el centro y suéltala. La joroba no se apaga como el calor ni se queda quieta: se parte en **dos jorobas de la mitad de altura** que corren en sentidos opuestos, cada una con la forma original. Si una llega a un poste donde la cuerda está atada, regresa del revés. Todo eso cabe en una fórmula que no usa series, escrita por d'Alembert en 1747 para la cuerda.

La ecuación es la de **ondas** (*wave equation*), deducida en el [cap. 6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html):

$$
u_{tt}=c^2\,u_{xx},\tag{7.1}
$$

donde $u(x,t)$ es el desplazamiento vertical (en metros) del punto $x$ en el instante $t$ y $c>0$ es la velocidad de la onda, en metros por segundo: en una cuerda con tensión $T$ y masa por unidad de longitud $\mu$, $c=\sqrt{T/\mu}$. Los colores de las figuras son los de la [leyenda del cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html): azul grueso la solución, guiones grises el dato, azul lo que va a la derecha, naranja lo que va a la izquierda.

## Cuerda infinita: la solución general de D'Alembert

> **Imagínalo así.** Dos personas caminan por un andén en sentidos contrarios, cada una con un cartel. Lo que ves en cada punto es la suma de los dos carteles que pasan por allí. Ninguna de las dos cambia su cartel mientras camina: solo cambia dónde está. La cuerda hace lo mismo con dos «formas viajeras».

El [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html) resolvió el **transporte** (*transport*) $u_t+c\,u_x=0$: la solución es $u=F(x-ct)$, constante a lo largo de las rectas $x-ct=\text{cte}$, las **características** (*characteristics*). La ecuación de ondas tiene dos familias de características, $x-ct=\text{cte}$ y $x+ct=\text{cte}$, y su solución general usa las dos.

**Observación 7.1** (La galería). **El transporte** (entró en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html)) es $u_t+c\,u_x=0$ con $c=2$ y $u(x,0)=e^{-x^2}$. Aquí vuelve como las dos mitades de una onda: cada una resuelve un transporte, una con velocidad $+2$ y la otra con $-2$.

*Diagrama: **Una joroba que se parte en dos.** Cuerda con $c=2$ y dato gaussiano, soltada desde el reposo. Cada mitad tiene altura $\tfrac12$ y viaja con su velocidad sin deformarse.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-diagrama-1))

**Teorema 7.2** (solución general de la ecuación de ondas). Las funciones $u\in C^2(\mathbb R^2)$ que cumplen [(7.1)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-onda) son exactamente

$$
\begin{gathered}
u(x,t)\\{}=F(x-ct)+G(x+ct),\\
F,G\in C^2(\mathbb R).
\end{gathered}
$$

**Demostración · [Teorema 7.2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-general).** *Idea:* en coordenadas que siguen a las dos familias de características la ecuación se vuelve «la derivada mixta es cero».

Si $u$ tiene esa forma, $u_{tt}=c^2(F''+G'')=c^2u_{xx}$. Para el recíproco, cambia de variables con $\xi=x-ct$ y $\eta=x+ct$, y define $v(\xi,\eta)=u(x,t)$, o sea $v(\xi,\eta)=u\big(\tfrac{\xi+\eta}2,\tfrac{\eta-\xi}{2c}\big)$, que es $C^2$ en todo el plano. Por la [regla de la cadena](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html),

$$
\begin{gathered}
u_x=v_\xi+v_\eta,\\
u_t=c\,(v_\eta-v_\xi),\\
u_{xx}=v_{\xi\xi}+2v_{\xi\eta}+v_{\eta\eta},\\
u_{tt}=c^2\,(v_{\xi\xi}-2v_{\xi\eta}+v_{\eta\eta}).
\end{gathered}
$$

Restando, $u_{tt}-c^2u_{xx}=-4c^2\,v_{\xi\eta}$. Luego $v_{\xi\eta}=0$ en todo el plano. Entonces $\partial_\eta(v_\xi)=0$: en cada recta $\xi=\text{cte}$, $v_\xi$ no depende de $\eta$, así que $v_\xi(\xi,\eta)=h(\xi)$ con $h\in C^1$. Sea $F(\xi)=\int_0^\xi h(s)\,ds$, de clase $C^2$. La función $v-F(\xi)$ tiene derivada en $\xi$ nula en todo el plano, así que solo depende de $\eta$: $v-F(\xi)=G(\eta)$, con $G\in C^2$. Volviendo a $x,t$ queda $u=F(x-ct)+G(x+ct)$.

∎

Las dos funciones no son únicas, pero casi: se puede sumar una constante a $F$ y restarla a $G$. La misma cuenta se puede leer como el **método de características** de primer orden. La ecuación se factoriza, $(\partial_t-c\,\partial_x)(\partial_t+c\,\partial_x)u=0$: si $w=u_t+c\,u_x$, entonces $w_t-c\,w_x=0$, así que $w$ es constante en cada recta $x+ct=\text{cte}$. Del mismo modo $u_t-c\,u_x$ es constante en cada recta $x-ct=\text{cte}$. Estas dos combinaciones se llaman **invariantes de Riemann** (*Riemann invariants*): cada una viaja por su familia de características.

**Proposición 7.3** (regla del paralelogramo). Sean $P,Q,R,S$ los vértices de un paralelogramo del plano $(x,t)$ cuyos lados son características: $PQ$ y $RS$ de la familia $x-ct$, y $PR$ y $QS$ de la familia $x+ct$. Para toda solución como la del [Teorema 7.2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-general),

$$
u(P)+u(S)=u(Q)+u(R).
$$

**Demostración · [Proposición 7.3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-paralelogramo).** Escribe cada punto con sus coordenadas $(\xi,\eta)=(x-ct,x+ct)$. Como $PQ$ tiene $\xi$ constante, $P=(\xi_1,\eta_1)$ y $Q=(\xi_1,\eta_2)$; de igual modo $R=(\xi_2,\eta_1)$ y $S=(\xi_2,\eta_2)$. Como $u=F(\xi)+G(\eta)$, los dos miembros valen $F(\xi_1)+F(\xi_2)+G(\eta_1)+G(\eta_2)$.

∎

*Diagrama: **Las dos familias de características.** $F$ no cambia sobre las rectas azules y $G$ sobre las naranjas. En cualquier paralelogramo de lados característicos, las esquinas opuestas suman lo mismo.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-diagrama-2))

La regla dice que basta conocer $u$ en tres vértices para saber el cuarto. No aparece ninguna derivada, así que sirve también cuando $F$ y $G$ tienen esquinas.

## El problema de Cauchy y la fórmula de D'Alembert

Para fijar una sola solución hay que dar dos datos en $t=0$ (la ecuación es de segundo orden en el tiempo): la forma inicial $f$ y la **velocidad inicial** (*initial velocity*) $g$:

$$
\begin{gathered}
u(x,0)=f(x),\quad u_t(x,0)=g(x),\\
x\in\mathbb R .
\end{gathered}
$$

Es el **problema de Cauchy** (*Cauchy problem*) de la recta.

**Teorema 7.4** (fórmula de D'Alembert). Sean $f\in C^2(\mathbb R)$ y $g\in C^1(\mathbb R)$. El problema de Cauchy de [(7.1)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-onda) tiene exactamente una solución $u\in C^2$, y es

$$
\begin{gathered}
u(x,t)=\\
\tfrac12\big[f(x-ct)+f(x+ct)\big]\\
+\frac{1}{2c}\int_{x-ct}^{x+ct}g(s)\,ds .
\end{gathered}\tag{7.2}
$$

**Demostración · [Teorema 7.4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-dalembert).** *Idea:* los dos datos son dos ecuaciones para las dos funciones $F$ y $G$.

Por [Teorema 7.2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-general), toda solución es $u=F(x-ct)+G(x+ct)$. Los datos piden

$$
\begin{gathered}
F(x)+G(x)=f(x),\\
-c\,F'(x)+c\,G'(x)=g(x).
\end{gathered}
$$

La segunda, integrada de $0$ a $x$, dice $G(x)-F(x)=\frac1c\int_0^xg+K$ con $K$ constante. Despejando junto con la primera,

$$
\begin{gathered}
F(x)=\tfrac12f(x)-\tfrac1{2c}\int_0^xg-\tfrac K2,\\
G(x)=\tfrac12f(x)+\tfrac1{2c}\int_0^xg+\tfrac K2 .
\end{gathered}
$$

Al sumar $F(x-ct)+G(x+ct)$ las constantes se cancelan y las dos integrales se unen en $\int_{x-ct}^{x+ct}g$. Así, si hay solución, es [(7.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-formula). Existe porque estas $F$ y $G$ son de clase $C^2$ (la integral de $g\in C^1$ lo es) y cumplen las dos condiciones.

∎

Cuidado con el factor $\frac{1}{2c}$: lleva la velocidad de la onda, y olvidarlo da un resultado con unidades equivocadas, porque $g$ son metros por segundo y $\int g$ es metros al cuadrado por segundo.

**Teorema 7.5** (dependencia continua de los datos). Sean $u_1,u_2$ las soluciones con datos $(f_1,g_1)$ y $(f_2,g_2)$, y supón que $|f_1-f_2|\le\alpha$ y $|g_1-g_2|\le\beta$ en toda la recta. Entonces, para todo $x$ y $t\ge0$,

$$
|u_1(x,t)-u_2(x,t)|\le\alpha+t\,\beta .
$$

**Demostración · [Teorema 7.5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-estable).** Resta las dos fórmulas [(7.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-formula). La media de las diferencias de $f$ es a lo sumo $\alpha$, y la integral, sobre un intervalo de largo $2ct$, es a lo sumo $2ct\beta$, que dividido por $2c$ da $t\beta$.

∎

Con existencia, unicidad y dependencia continua, el problema está **bien planteado** (*well-posed*) en el sentido del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html), para cada intervalo finito de tiempo: compara con el ejemplo de Hadamard, donde un dato pequeño producía una respuesta enorme. Con $g=0$, la diferencia nunca supera la de los datos.

**Observación 7.6** (La galería). **El pulso** (entra aquí) es $f(x)=\cos^2(\pi x/2)$ si $|x|<1$ y $0$ fuera, con $c=1$: una joroba de ancho $2$ y altura $1$. Con $g=0$, $u(2;\,1{,}5)=\tfrac12\big(f(0{,}5)+f(3{,}5)\big)=0{,}25$.

Este pulso tiene una letra pequeña: $f$ y $f'$ son continuas, pero $f''$ salta en $x=\pm1$. La fórmula [(7.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-formula) tiene sentido y $u$ es $C^1$, pero en las cuatro rectas $x\pm ct=\pm1$ no hay segunda derivada: **no es una solución clásica**. Lo mismo pasa con un triángulo o con un bloque: la fórmula da la respuesta razonable, una **solución débil** (*weak solution*), idea que el [cap. 13](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html) introduce.

> **Laboratorio interactivo: Dos pulsos que viajan: dibuja el desplazamiento inicial y mira cómo se parte en dos mitades que se alejan**
>
> Arriba, el dato y la solución; abajo, las dos mitades $\tfrac12f(x\mp ct)$. Elige un perfil o dibújalo con el dedo (la velocidad inicial es cero). Arranca con el pulso de la galería en $x=2$, $t=1{,}5$: la lectura da $u=0{,}25$. Con la gaussiana, $c=2$, $t=1$ y $x=3$, da la mitad del transporte, $0{,}183940$. Con el bloque, fíjate en que las esquinas viajan sin suavizarse.
>
> Dibuja tu propio dato en la gráfica de arriba.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-lab-1

### La velocidad inicial: una huella que no se va

Si $f=0$, queda solo el segundo término. Con $g=1$ en $|x|<1$ (un golpe plano) y $c=1$,

$$
u(x,t)=\tfrac12\,\big|[x-t,x+t]\cap[-1,1]\big|,
$$

la mitad de la longitud de la parte del intervalo que cae dentro del golpe. En el centro, $u(0,t)=t$ hasta $t=1$ y después vale $1$ para siempre; en $x=2$, $t=2$, vale $0{,}5$. A diferencia de los pulsos de desplazamiento, el golpe deja una **meseta** (*plateau*) detrás del frente.

> **Laboratorio interactivo: Un golpe en la cuerda infinita: velocidad inicial en un tramo y desplazamiento cero**
>
> Arriba, la cuerda; abajo, las dos ondas $F(x-ct)$ y $G(x+ct)$ que la suman. Arranca con $g_0=1$ en $|x|<1$, $c=1$, $t=2$ y $x=2$: $u=0{,}5$. Anima y mira cómo se ensancha la meseta. Cambia $a$, $g_0$ y $c$ y comprueba que su altura es $\frac1{2c}\int g=a\,g_0/c$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-lab-2

Cada onda, por sí sola, es un escalón que no vuelve a cero: lo que se ve es su suma. En el ejercicio [Ejercicio 7.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-ejr-6) se prueba que la meseta final vale siempre $\frac1{2c}\int_{-\infty}^\infty g$.

## Dominio de dependencia y región de influencia: la velocidad finita

La fórmula [(7.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-formula) solo mira el intervalo $[x-ct,\,x+ct]$.

**Definición 7.7** (dominio de dependencia y región de influencia). El **dominio de dependencia** (*domain of dependence*) del punto $(x,t)$ es el intervalo $[x-ct,\,x+ct]$ del eje inicial: los datos fuera de él no cambian $u(x,t)$. La **región de influencia** (*region of influence*) de un intervalo $[a,b]$ de datos es el conjunto de $(x,t)$, $t\ge0$, con $a-ct\le x\le b+ct$.

*Diagrama: **Las dos caras de la misma regla.** Arriba, los datos que ve un punto: un triángulo de características. Abajo, los puntos a los que llega un tramo de datos: un abanico que se abre a velocidad $c$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-diagrama-3))

> **Laboratorio interactivo: Dominio de dependencia: elige un punto y cambia los datos fuera de su intervalo**
>
> Toca el plano $(x,t)$ o usa los deslizadores. La joroba naranja es un cambio en los datos, que puedes mover y aplicar al desplazamiento o a la velocidad. Arranca con la joroba fuera del dominio de $(2;\,1{,}5)$: $u=0{,}25$, sin cambio. Acércala y mira cuándo empieza a notarse. Con el desplazamiento, ¿cambia algo si la pones en el centro del intervalo?
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-lab-3

Cuidado con un matiz que el laboratorio deja ver: el desplazamiento $f$ solo cuenta en los **dos extremos** del intervalo, mientras que la velocidad $g$ cuenta en **todo** él.

El teorema siguiente lo dice sin usar la fórmula: su prueba usa solo la energía y vale también con extremos, como veremos. La **energía** (*energy*) de un tramo, con $\mu=1$ (la densidad es $\tfrac12(u_t^2+c^2u_x^2)$, cinética más elástica; ver [cap. 6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html)), no puede crecer dentro del «cono» que se estrecha a velocidad $c$.

**Teorema 7.8** (desigualdad de energía en el cono). Sea $u\in C^2$ solución de [(7.1)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-onda) para $t\ge0$. Fija $(x_0,t_0)$ y sea, para $0\le t\le t_0$,

$$
e(t)=\frac12\int_{l(t)}^{r(t)}\big(u_t^2+c^2u_x^2\big)\,dx,
$$

con $l(t)=x_0-c(t_0-t)$ y $r(t)=x_0+c(t_0-t)$. Entonces $e(t)\le e(0)$. En particular, si $u(\cdot,0)$ y $u_t(\cdot,0)$ se anulan en $[x_0-ct_0,x_0+ct_0]$, entonces $u=0$ en todo el triángulo de vértice $(x_0,t_0)$.

**Demostración · [Teorema 7.8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-cono).** *Idea:* por cada lado inclinado la energía sale, o como mucho no cambia; nunca entra.

Los extremos se mueven con $l'=c$ y $r'=-c$. Derivando la integral con límites móviles y usando $u_{tt}=c^2u_{xx}$,

$$
\begin{aligned}
e'(t)&=c^2\int_{l}^{r}\big(u_t\,u_{xx}\\
&\qquad\qquad+u_x\,u_{tx}\big)\,dx\\
&\;-\tfrac c2\,\big(u_t^2+c^2u_x^2\big)\Big|_{x=r}\\
&\;-\tfrac c2\,\big(u_t^2+c^2u_x^2\big)\Big|_{x=l}.
\end{aligned}
$$

El integrando es la derivada en $x$ de $u_t\,u_x$, así que la integral vale $c^2\big[u_t u_x\big]_l^r$. Agrupando lo de cada extremo,

$$
\begin{aligned}
e'(t)&=-\tfrac c2\,\big(u_t-c\,u_x\big)^2\Big|_{x=r}\\
&\;-\tfrac c2\,\big(u_t+c\,u_x\big)^2\Big|_{x=l}\ \le0 .
\end{aligned}
$$

Luego $e$ no crece. Si $u$ y $u_t$ se anulan en la base, $u_x=0$ allí y $e(0)=0$; como $e\ge0$, $e(t)=0$ para todo $t\le t_0$. Entonces $u_t=u_x=0$ en el triángulo (funciones continuas con integral de cuadrados nula), y como $u=0$ en la base y cada punto se une con la base por un segmento vertical dentro del triángulo, $u=0$.

∎

*Diagrama: **El cono de energía.** En cada instante se cuenta la energía del tramo que queda dentro del triángulo. Los lados se cierran tan deprisa que ninguna onda puede colarse desde fuera.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-diagrama-4))

La consecuencia es la **velocidad finita de propagación** (*finite speed of propagation*): una perturbación en $[a,b]$ no llega a $x>b$ antes del instante $(x-b)/c$. Contrasta con el calor, cuyo modelo reparte la temperatura al instante por toda la barra ([cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html)). Otra diferencia: un pulso de desplazamiento pasa y la cuerda vuelve a reposo, pero el golpe deja huella. En tres dimensiones una perturbación breve pasa y no deja huella (principio de Huygens); en una y en dos, la velocidad inicial deja una.

### Práctica (en la terminal): Implementar D'Alembert con velocidad inicial y animarla

Se usa la carpeta `edp` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html), con su entorno virtual. Actívalo.

```
# Windows
cd $HOME\edp
.venv\Scripts\activate

# macOS y Linux
cd ~/edp
source .venv/bin/activate
```

1. Guarda este programa como `dalembert.py` en la carpeta. La cuerda tiene un pulso de desplazamiento en $|x|<1$ y un golpe en $3<x<4$, con $c=2$; se mira lo que pasa en $x=7$. La integral de $g$ se calcula una vez, en una malla fina.

```
import sys

import matplotlib.pyplot as plt
import numpy as np
from matplotlib.animation import FuncAnimation, PillowWriter
from scipy.integrate import cumulative_trapezoid

sys.stdout.reconfigure(encoding="utf-8")
c = 2.0                                     # velocidad de la onda

def f(x):                                   # desplazamiento inicial: un pulso en |x| < 1
    return np.where(np.abs(x) < 1, np.cos(np.pi * x / 2) ** 2, 0.0)

def g(x):                                   # velocidad inicial: un golpe en 3 < x < 4
    return np.where((x > 3) & (x < 4), 1.0, 0.0)

# G(x) = integral de g desde -30 hasta x, calculada una sola vez en una malla fina
malla = np.linspace(-30, 30, 600_001)
G = cumulative_trapezoid(g(malla), malla, initial=0)

def u(x, t):                                # fórmula de D'Alembert
    ondas = (f(x - c * t) + f(x + c * t)) / 2
    golpe = (np.interp(x + c * t, malla, G) - np.interp(x - c * t, malla, G)) / (2 * c)
    return ondas + golpe

print("El punto x = 7:")
for t in (1.0, 1.5, 1.75, 2.0, 3.0, 3.5, 4.5):
    print(f"  t = {t:<4}  u = {float(u(7.0, t)):.4f}")
ts = np.arange(0, 5, 0.001)
quieto = np.abs(u(7.0, ts)) < 1e-6
print(f"Primer instante en que se mueve: t = {ts[~quieto][0]:.3f}  (distancia 3 / c = {3 / c})")

# Comprobación independiente: diferencias finitas con c*dt/dx = 1
dx = 0.01
dt = dx / c
x = np.arange(-1500, 2001) * dx             # de -15 a 20
antes = f(x)
ahora = antes.copy()
ahora[1:-1] = (antes[2:] + antes[:-2]) / 2 + dt * g(x)[1:-1]
for _ in range(round(3.5 / dt) - 1):
    sig = np.zeros_like(x)
    sig[1:-1] = ahora[2:] + ahora[:-2] - antes[1:-1]
    antes, ahora = ahora, sig
i = np.argmin(np.abs(x - 7))
print(f"Diferencias finitas en x = 7, t = 3,5: {ahora[i]:.4f}")

# Animación
xs = np.linspace(-9, 15, 1200)
fig, ax = plt.subplots(figsize=(9, 3.2))
linea, = ax.plot(xs, u(xs, 0), lw=2)
ax.plot(7, 0, "ko")
punto, = ax.plot(7, 0, "ro")
ax.set_ylim(-0.2, 1.1)
ax.set_xlabel("x")

def cuadro(t):
    linea.set_ydata(u(xs, t))
    punto.set_data([7], [float(u(7.0, t))])
    ax.set_title(f"t = {t:.2f}")
    return linea, punto

anim = FuncAnimation(fig, cuadro, frames=np.arange(0, 5.01, 0.05), interval=60)
anim.save("dalembert.gif", writer=PillowWriter(fps=16))
cuadro(3.5)
plt.savefig("dalembert.png", dpi=120)
plt.show()
```

2. Ejecútalo. Tarda menos de un minuto y escribe `dalembert.gif`.

```
python dalembert.py
```

En esta máquina imprimió:

```
El punto x = 7:
  t = 1.0   u = 0.0000
  t = 1.5   u = 0.0000
  t = 1.75  u = 0.1250
  t = 2.0   u = 0.2500
  t = 3.0   u = 0.2500
  t = 3.5   u = 0.7500
  t = 4.5   u = 0.2500
Primer instante en que se mueve: t = 1.501  (distancia 3 / c = 1.5)
Diferencias finitas en x = 7, t = 3,5: 0.7500
```

**Qué observar:** el punto $x=7$ no se mueve hasta $t=1{,}5$, lo que tarda el golpe (a distancia $3$) en llegar a velocidad $c=2$; el pulso, a distancia $6$, llega en $t=3$ y se va. El golpe deja una meseta de altura $\frac1{2c}\int g=\tfrac14$. Cambia `c` y predice antes de correr.

## Cuerda semiinfinita: reflexiones con extremo fijo y libre

Ahora la cuerda ocupa $x\ge0$ y tiene un extremo en $x=0$. Puede estar **fijo** (*fixed end*, $u(0,t)=0$) o **libre** (*free end*, $u_x(0,t)=0$: un anillo que desliza sin roce). Antes de ver la teoría, manda un pulso contra cada uno.

> **Laboratorio interactivo: Reflexión: manda un pulso hacia un extremo fijo y hacia uno libre, y compara el que regresa**
>
> Las dos cuerdas reciben el mismo pulso viajando hacia la izquierda. A la izquierda de la pared, a guiones, está la extensión imaginaria que la explica. Pulsa «Lanzar el pulso», elige una forma asimétrica (el diente de sierra) y mira en qué orden regresan sus partes.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-lab-4

La idea es un truco: inventar una cuerda **entera** cuya mitad derecha sea la nuestra y que cumpla el extremo por simetría. Si el dato es **impar** ($f(-x)=-f(x)$), la solución sigue siendo impar y vale $0$ en $x=0$. Si es **par** ($f(-x)=f(x)$), la solución es par y su pendiente en $x=0$ es $0$.

**Teorema 7.9** (reflexiones por extensión impar y par). Sean $f\in C^2[0,\infty)$ y $g\in C^1[0,\infty)$. **Extremo fijo:** si $f(0)=f''(0)=0$ y $g(0)=0$, el problema $u_{tt}=c^2u_{xx}$ en $x>0$, $t>0$, con $u(0,t)=0$, tiene una única solución $C^2$; es la de [(7.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-formula) con las extensiones impares $\tilde f,\tilde g$. **Extremo libre:** si $f'(0)=0$ y $g'(0)=0$, el problema con $u_x(0,t)=0$ tiene una única solución $C^2$; es la de [(7.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-formula) con las extensiones pares.

**Demostración · [Teorema 7.9](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-semi).** *Existencia.* En el caso impar, $\tilde f(x)=-f(-x)$ para $x<0$. En $0$ sus valores empalman porque $f(0)=0$; la primera derivada es par y empalma sola; la segunda es impar y solo es continua si $f''(0)=0$. Así $\tilde f\in C^2(\mathbb R)$. Análogamente $\tilde g\in C^1(\mathbb R)$ porque $g(0)=0$. En el caso par, $\tilde f(x)=f(-x)$: la primera derivada es impar y pide $f'(0)=0$; la segunda es par y empalma; para $\tilde g$ pide $g'(0)=0$.

Sea $\tilde u$ la solución de D'Alembert en toda la recta. Si el dato es impar, $-\tilde u(-x,t)$ también resuelve la ecuación con los mismos datos; por la unicidad de [Teorema 7.4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-dalembert), es igual a $\tilde u$, o sea $\tilde u$ es impar y $\tilde u(0,t)=0$. Si el dato es par, $\tilde u(-x,t)$ resuelve lo mismo, así que $\tilde u$ es par y $\tilde u_x(0,t)=0$. La restricción a $x\ge0$ es la solución.

*Unicidad.* La diferencia $w$ de dos soluciones tiene datos nulos. Fija $(x_0,t_0)$ con $x_0\ge0$ y repite [Teorema 7.8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-cono) en el tramo $[\max(0,x_0-c(t_0-t)),\,x_0+c(t_0-t)]$. Mientras el extremo izquierdo sea $0$ está quieto, y su término es $-c^2u_t\,u_x$ en $x=0$: vale cero porque $w_t(0,t)=0$ (fijo) o $w_x(0,t)=0$ (libre). Así la energía no crece tampoco, y empezando en $0$ es siempre $0$.

∎

Las condiciones de **compatibilidad** (*compatibility conditions*) no son un capricho: si $u$ es $C^2$ hasta la esquina y $u(0,t)=0$, entonces $u_t(0,0)=0$ y $u_{tt}(0,0)=0$, o sea $g(0)=0$ y $c^2f''(0)=0$. Si no se cumplen, la fórmula sigue dando la solución salvo en la característica que sale de la esquina.

Para $x\ge0$ y $t>x/c$ (el pie izquierdo $x-ct$ cae del lado imaginario) las fórmulas quedan, fijo y libre,

$$
\begin{gathered}
u=\frac{f(x+ct)-f(ct-x)}{2}\\
\qquad+\frac1{2c}\int_{ct-x}^{x+ct}g,\\[6pt]
u=\frac{f(x+ct)+f(ct-x)}{2}\\
\qquad+\frac1{2c}\Big(\int_0^{x+ct}g\\
\qquad\qquad+\int_0^{ct-x}g\Big).
\end{gathered}
$$

*Diagrama: **Impar o par.** El mismo dato, extendido de dos maneras. La copia invertida fuerza $u(0)=0$; la copia sin invertir fuerza pendiente cero.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-diagrama-5))

*Diagrama: **Rebote en tres instantes.** El extremo fijo devuelve el pulso **invertido**; el libre lo devuelve sin invertir, y al pasar por la pared alcanza el doble de altura.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-diagrama-6))

*Diagrama: **D'Alembert con extremos.** Extender el dato según el tipo de extremo, comprobar la compatibilidad, aplicar la fórmula y restringir.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-diagrama-7))

## El método de características aplicado a la cuerda finita

Una cuerda de largo $L$ con los dos extremos fijos pide el truco en ambos lados: impar respecto de $0$ e impar respecto de $L$. Las dos simetrías juntas dan una extensión impar de **período $2L$**: reflejar dos veces es trasladar $2L$.

**Observación 7.10** (La galería). **La cuerda** (entró en el [cap. 6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html)) es $u_{tt}=c^2u_{xx}$ en $[0,\pi]$ con $c=1$ y extremos fijos; el dato típico es pulsada en $p$ con altura $1$. Allí se resolvió por modos; aquí, por ondas que rebotan.

*Diagrama: **La extensión impar y periódica.** La cuerda real es el tramo sombreado; fuera de él hay copias, alternando el signo.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-diagrama-8))

**Teorema 7.11** (cuerda finita por imágenes). Sean $f\in C^2[0,L]$ y $g\in C^1[0,L]$ con $f(0)=f(L)=f''(0)=f''(L)=0$ y $g(0)=g(L)=0$, y $\tilde f,\tilde g$ sus extensiones impares de período $2L$. Entonces [(7.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-formula) con $\tilde f,\tilde g$ da la única solución $C^2$ del problema con $u(0,t)=u(L,t)=0$, y tiene período $2L/c$ en el tiempo.

**Demostración · [Teorema 7.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-finita).** Las condiciones hacen que $\tilde f\in C^2(\mathbb R)$ y $\tilde g\in C^1(\mathbb R)$, como en [Teorema 7.9](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-semi). Como los datos son impares respecto de $0$ y respecto de $L$ (por la periodicidad, $\tilde f(L+s)=\tilde f(s-L)=-\tilde f(L-s)$), la solución hereda las dos simetrías, así que $u(0,t)=u(L,t)=0$. La unicidad es la de la sección siguiente. Para el período: $\tilde f(x\pm ct)$ no cambia al sumar $2L/c$ a $t$. Para la integral, al cambiar $t$ por $t+2L/c$ el intervalo crece $2L$ por cada lado, y la integral de $\tilde g$ (impar, período $2L$) sobre cualquier intervalo de largo $2L$ es cero.

∎

**Proposición 7.12** (medio período después, la imagen al revés). En las condiciones de [Teorema 7.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-finita), $u(x,t+L/c)=-u(L-x,t)$.

**Demostración · [Proposición 7.12](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-medio).** Por periodicidad, $\tilde f(y-L)=\tilde f(y+L)$, y por imparidad respecto de $L$, $\tilde f(L+s)=-\tilde f(L-s)$. Con $y=x-ct$ se obtiene $\tilde f(x-ct-L)=-\tilde f\big((L-x)+ct\big)$, y $\tilde f(x+ct+L)=-\tilde f\big((L-x)-ct\big)$: la media de las dos es la de $(L-x,t)$ cambiada de signo. Para la integral, desplaza el límite inferior $2L$ (no cambia nada, porque la integral de un período es cero), de modo que el intervalo es $[x-ct+L,\;x+ct+L]$, y sustituye $s=L+y$: $\int_{x-ct}^{x+ct}\tilde g(L+y)\,dy=-\int_{x-ct}^{x+ct}\tilde g(L-y)\,dy$, que es $-\int_{L-x-ct}^{L-x+ct}\tilde g$.

∎

En el plano $(x,t)$ las características rebotan en las paredes como bolas de billar, cambiando de signo en cada rebote fijo.

*Diagrama: **Billar de características.** Cada rebote fijo invierte el signo; dos rebotes (tiempo $2L/c$) devuelven todo a su sitio.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-diagrama-9))

Eso coincide con los modos del [cap. 6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html): por la fórmula $\operatorname{sen}nx\cos nct=\tfrac12\big(\operatorname{sen}n(x-ct)+\operatorname{sen}n(x+ct)\big)$, cada modo es una pareja de ondas viajeras, y la suma de todos es $\tfrac12(\tilde f(x-ct)+\tilde f(x+ct))$. Para la cuerda pulsada, $f$ tiene una esquina: la fórmula vale (es la serie de senos, que converge uniformemente), pero la solución **no es clásica**, porque la esquina viaja.

> **Laboratorio interactivo: La cuerda finita por imágenes: extiende el dato de forma impar y periódica y sigue el pulso**
>
> Arriba, la recta extendida con las dos ondas viajeras; abajo, la cuerda real, que es lo que queda entre las paredes. Arranca pulsada en $p=\pi/2$, con energía $2/\pi=0{,}636620$. Mueve $t$ hasta $\pi$ y compara con $t=0$. Prueba $p=0{,}25\pi$ y el pulso estrecho, y sigue sus rebotes. La lectura comprueba que medio período después aparece la imagen invertida.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-lab-5

**Ejemplo 7.13** (la cuerda pulsada en el centro). Con $c=1$ y $p=\pi/2$, por [Proposición 7.12](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-medio) $u(x,\pi)=-f(\pi-x)=-f(x)$: la forma invertida. En $t=\pi/2$, las ondas son $\tilde f(x\mp\pi/2)$; las dos se cancelan punto a punto, $u\equiv0$: la cuerda pasa plana, con toda la energía en movimiento. En $t=2\pi$ todo vuelve a empezar.

## Unicidad por estimaciones de energía para la cuerda finita

El [cap. 6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html) probó que la energía total de la cuerda se conserva con extremos fijos o libres y dedujo la unicidad. Aquí se hace lo mismo como **estimación** (*estimate*): una desigualdad que además acota la solución cuando hay una fuerza externa o el extremo es elástico. Sea $F(x,t)$ una fuerza por unidad de masa:

$$
\begin{gathered}
u_{tt}=c^2u_{xx}+F,\\
E(t)=\tfrac12\int_0^L\big(u_t^2+c^2u_x^2\big)\,dx .
\end{gathered}
$$

**Teorema 7.14** (estimación de la energía). Sea $u\in C^2([0,L]\times[0,\infty))$ solución de la ecuación con fuente continua $F$ y, en cada extremo, $u=0$ o $u_x=0$. Entonces

$$
\begin{gathered}
\sqrt{E(t)}\le\sqrt{E(0)}\\
\qquad+\frac1{\sqrt2}\int_0^t\|F(\cdot,s)\|\,ds,\\
\|F(\cdot,s)\|^2=\int_0^LF(x,s)^2\,dx .
\end{gathered}
$$

**Demostración · [Teorema 7.14](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-energia).** Derivando dentro de la integral, usando la ecuación e integrando por partes,

$$
\begin{aligned}
E'(t)&=\int_0^L\big(u_t\,u_{tt}\\
&\qquad\quad+c^2u_x\,u_{xt}\big)\,dx\\
&=c^2\big[u_t\,u_x\big]_0^L\\
&\qquad+\int_0^Lu_t\,F\,dx .
\end{aligned}
$$

El corchete es cero en los extremos fijos ($u_t=0$) y libres ($u_x=0$). Por [Cauchy-Schwarz](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html) y $\int u_t^2\le2E$, $E'\le\sqrt{2E}\,\|F\|$. Como $E$ puede anularse, para cada $\varepsilon>0$ se deriva $\sqrt{E+\varepsilon}$:

$$
\big(\sqrt{E+\varepsilon}\big)'=\frac{E'}{2\sqrt{E+\varepsilon}}\le\frac{\|F\|}{\sqrt2}.
$$

Se integra entre $0$ y $t$ y se toma $\varepsilon\to0$.

∎

**Corolario 7.15** (unicidad y dependencia continua). Con extremos fijos o libres, dos soluciones $C^2$ con la misma fuente y los mismos datos coinciden. Con extremos fijos, si $w=u_1-u_2$ tiene la misma $F$, entonces $|w(x,t)|\le\sqrt{2L\,E_w(0)}/c$.

**Demostración · [Corolario 7.15](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-unica).** La diferencia $w$ resuelve la ecuación sin fuente con los mismos bordes. Por [Teorema 7.14](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-energia), $E_w(t)\le E_w(0)$. Si los datos coinciden, $E_w(0)=0$, así que $w_t=w_x=0$ y $w$ es constante, igual a $w(\cdot,0)=0$. Para la cota, con $w(0,t)=0$ es $w(x,t)=\int_0^xw_x$, así que $|w|\le\sqrt L\,\big(\int_0^Lw_x^2\big)^{1/2}\le\sqrt L\,\sqrt{2E_w(t)}/c$.

∎

Con un extremo **elástico** (Robin), $u_x(0,t)=h\,u(0,t)$ y $u_x(L,t)=-h\,u(L,t)$ con $h\ge0$, el corchete ya no es cero, pero lo compensa la energía del resorte: la cantidad $E_h=E+\tfrac{c^2h}{2}\big(u(0,t)^2+u(L,t)^2\big)$ cumple $E_h'=\int u_tF$. La misma prueba da la estimación para $E_h$ y la unicidad. Con $h<0$ el resorte daría energía y el argumento se rompe.

*Diagrama: **Probar unicidad con energía.** Restar, derivar la energía de la diferencia y comprobar que el término de borde no la deja crecer.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-diagrama-10))

Las ondas viajeras dan otra lectura. Con $u=F_1(x-ct)+G(x+ct)$, un cálculo directo da

$$
u_t^2+c^2u_x^2=2c^2\big(F_1'^2+G'^2\big),
$$

así que la energía de la recta es $c^2\int(F_1'^2+G'^2)\,dx$: la de la onda derecha más la de la izquierda, sin términos cruzados, y constante porque cada una solo se traslada. Para el pulso de la galería, $E=\tfrac12\int f'^2=\pi^2/8=1{,}233701$: cada mitad que se aleja lleva $\pi^2/16$.

> **En la práctica.** **Ondas que rebotan sirven para medir.** Un [reflectómetro en el dominio del tiempo](https://en.wikipedia.org/wiki/Time-domain_reflectometer) (*time-domain reflectometer*, TDR) manda un pulso de voltaje por un cable y escucha el eco: el extremo abierto devuelve el pulso con el mismo signo y un cortocircuito lo devuelve invertido, y el retraso dice a qué distancia está el fallo. Es la reflexión par e impar de este capítulo. La [sísmica de reflexión](https://en.wikipedia.org/wiki/Reflection_seismology) y el ultrasonido usan el mismo principio (ecos con retraso) en más dimensiones. Y en música, la [síntesis por guía de ondas digital](https://en.wikipedia.org/wiki/Digital_waveguide_synthesis) (*digital waveguide synthesis*) simula una cuerda con dos líneas de retardo que llevan la onda derecha y la izquierda: D'Alembert en código. Los esquemas numéricos explícitos deben respetar el dominio de dependencia, la [condición CFL](https://en.wikipedia.org/wiki/Courant%E2%80%93Friedrichs%E2%80%93Lewy_condition) (de Courant, Friedrichs y Lewy), que estudia [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

## Ejercicios

**Ejercicio 7.1** ★☆☆. Resuelve $u_{tt}=4u_{xx}$ en la recta con $u(x,0)=\operatorname{sen}x$ y $u_t(x,0)=0$. Escribe la respuesta como producto.

**Pista.** Aplica D'Alembert y la suma de senos.

**Solución.** $u=\tfrac12\big(\operatorname{sen}(x-2t)+\operatorname{sen}(x+2t)\big)=\operatorname{sen}x\cos2t$.

**Ejercicio 7.2** ★☆☆. Con $c=1$, $f=0$ y $g(x)=e^{-x^2}$, escribe $u(x,t)$ con la función error y halla el límite de $u(0,t)$ cuando $t\to\infty$.

**Pista.** $\int_0^ze^{-s^2}ds=\tfrac{\sqrt\pi}{2}\operatorname{erf}z$.

**Solución.** $u=\tfrac{\sqrt\pi}{4}\big(\operatorname{erf}(x+t)-\operatorname{erf}(x-t)\big)$. En $x=0$, $u(0,t)=\tfrac{\sqrt\pi}2\operatorname{erf}t\to\sqrt\pi/2=0{,}886227$, que es $\frac12\int g$.

**Ejercicio 7.3** ★★☆. Con el pulso de la galería, $g=0$ y $c=1$, halla $u(0,t)$ para $t\ge0$ y di desde qué instante es nulo.

**Pista.** Usa $f(-t)=f(t)$.

**Solución.** $u(0,t)=\tfrac12\big(f(-t)+f(t)\big)=f(t)=\cos^2(\pi t/2)$ si $t<1$, y $0$ desde $t=1$. El centro queda quieto después de que las dos mitades se han ido.

**Ejercicio 7.4** ★★☆. En la semirrecta $x\ge0$ con extremo fijo, $c=1$, $g=0$ y $f(x)=$ el pulso de la galería centrado en $x=3$. Calcula $u(1,3)$. ¿Y con extremo libre?

**Pista.** Los pies son $x+ct=4$ y $ct-x=2$.

**Solución.** Los dos pies están en el borde del pulso centrado en $3$: $f(4)=\cos^2(\pi/2)=0$ y $f(2)=0$, así que $u(1,3)=0$ en los dos casos. En $u(1,2)$, en cambio, los pies son $3$ y $1$: $f(3)=1$, $f(1)=0$, y da $\tfrac12$ (fijo o libre), porque en ese instante la onda reflejada todavía no ha llegado.

**Ejercicio 7.5** ★★☆. La cuerda de la galería se pulsa en el centro. Usando las imágenes, halla $u(\pi/2,t)$ para $0\le t\le\pi$.

**Pista.** $f(x)=2x/\pi$ a la izquierda del centro y simétrica a la derecha.

**Solución.** $u(\pi/2,t)=\tfrac12\big(\tilde f(\pi/2-t)+\tilde f(\pi/2+t)\big)$. La extensión cumple $\tilde f(\pi/2-t)=\tilde f(\pi/2+t)=1-2t/\pi$ (para $t\le\pi/2$ por simetría, y por imparidad después), así que $u=1-2t/\pi$: el punto central baja en línea recta de $1$ a $-1$.

**Ejercicio 7.6** ★★☆. Sea $g$ continua y nula fuera de $[-a,a]$, y $f=0$. Demuestra que $u(x,t)=\frac1{2c}\int_{-\infty}^\infty g$ para $|x|\le ct-a$.

**Pista.** Mira dónde caen los extremos $x\pm ct$.

**Solución.** Si $|x|\le ct-a$, entonces $x-ct\le-a$ y $x+ct\ge a$: el intervalo de dependencia contiene todo el soporte de $g$ (la zona donde no es nula), y la integral de [(7.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-formula) es la integral total.

**Ejercicio 7.7** ★★★. Sea $u$ solución de D'Alembert con $f,g$ de **soporte compacto** (*compact support*: se anulan fuera de un intervalo acotado). Demuestra que, para $t$ grande, la energía cinética $\tfrac12\int u_t^2$ y la potencial $\tfrac{c^2}{2}\int u_x^2$ son iguales (**equipartición**, *equipartition*).

**Pista.** Con $u=F(x-ct)+G(x+ct)$, para $t$ grande los soportes de $F'$ y $G'$ trasladados no se tocan.

**Solución.** $F'$ y $G'$ se anulan fuera de un intervalo acotado, porque salen de $f'$ y $g$. $u_t=c(G'-F')$ y $u_x=F'+G'$, así que $u_t^2-c^2u_x^2=-4c^2F'G'$. Para $t$ grande $F'(x-ct)$ y $G'(x+ct)$ están separados y el producto es cero en todo $x$, luego las dos integrales coinciden.

**Ejercicio 7.8** ★★★. Demuestra la estimación de [Teorema 7.8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-cono) con fuente: para $u_{tt}=c^2u_{xx}+F$, $e(t)\le e(0)+\int_0^t\int_{l(s)}^{r(s)}u_t\,F\,dx\,ds$.

**Pista.** Repite la cuenta: solo aparece un término más en $e'$.

**Solución.** Ahora $u_{tt}-c^2u_{xx}=F$, así que la integral de la derivada de $e$ gana $\int_{l}^{r}u_t F\,dx$, y los términos de borde siguen siendo $\le0$. Luego $e'(t)\le\int_{l(t)}^{r(t)}u_tF\,dx$, y se integra de $0$ a $t$. Si $F$, $f$ y $g$ se anulan en el triángulo, la unicidad y la velocidad finita siguen valiendo.

## Con la IA

### Prompt para la IA: Ponme a calcular con D'Alembert

```
Dame un problema de la ecuación de ondas en la recta, con un desplazamiento y una velocidad iniciales sencillos, y un punto (x, t). Yo diré primero cuál es el dominio de dependencia y luego el valor. Corrígeme el primer error, en especial el factor 1/(2c), sin adelantarme el resultado.
```

### Prompt para la IA: Revisa mi extensión

```
Voy a resolver la ecuación de ondas con extremos. Te diré el tipo de cada extremo y cómo extiendo el dato (impar o par, con qué período) y qué condiciones de compatibilidad exijo. Señala lo que falte o sobre antes de que escriba la fórmula.
```

## La idea clave

La ecuación de ondas en una dimensión se resuelve sin series: cambiando a las coordenadas $x\mp ct$ se ve que la solución es la suma de dos formas que viajan sin deformarse, y los datos fijan cuáles. Los extremos se cumplen reflejando el dato. **En una dimensión, toda onda es la suma de una que viaja a la derecha y otra a la izquierda.**

## Pruébate

### Pruébate

- **¿Cuál es el dominio de dependencia del punto $(x,t)$?**
  Respuesta: El intervalo $[x-ct,x+ct]$ del eje inicial.
- **¿Qué factor multiplica a la integral de la velocidad inicial?**
  Respuesta: $1/(2c)$.
- **¿Cómo regresa un pulso de un extremo fijo y de uno libre?**
  Respuesta: Invertido y sin invertir.
- **¿Con qué extensión se resuelve una cuerda de largo $L$ con los dos extremos fijos?**
  Respuesta: Impar y de período $2L$.
- **¿Es clásica la solución de la cuerda pulsada?**
  Respuesta: No: la esquina viaja y allí no hay segundas derivadas; es débil.
- **¿Por qué la energía en el cono no crece?**
  Respuesta: Porque los términos de los lados son $-\tfrac c2(u_t\mp cu_x)^2\le0$.
- **¿Cuánto tarda en repetirse la cuerda finita?**
  Respuesta: $2L/c$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. En el programa de la práctica, $c\,\Delta t=\Delta x$. ¿Qué pasa con las diferencias finitas si $c\,\Delta t>\Delta x$ y cómo se analiza la estabilidad modo por modo?
   Pista: busca «von Neumann stability analysis wave equation».
2. ¿Qué es la impedancia de un medio y por qué decide cuánto de una onda se refleja y cuánto pasa?
   Pista: busca «wave impedance reflection coefficient».
3. En la sísmica de reflexión, ¿cómo se pasa de los ecos registrados a un dibujo de las capas del subsuelo?
   Pista: busca «seismic migration».
4. ¿Qué es la dispersión, que hace que las componentes de distinta frecuencia viajen a distinta velocidad?
   Pista: busca «dispersion relation waves».

## Para saber más

### Para saber más

- [D'Alembert's formula](https://en.wikipedia.org/wiki/D%27Alembert%27s_formula) · la deducción con características, en inglés
- [Wave equation](https://en.wikipedia.org/wiki/Wave_equation) · la ecuación de ondas en varias dimensiones, en inglés
- [Riemann invariant](https://en.wikipedia.org/wiki/Riemann_invariant) · las combinaciones constantes en las características, para sistemas más generales, en inglés
- [Courant-Friedrichs-Lewy condition](https://en.wikipedia.org/wiki/Courant%E2%80%93Friedrichs%E2%80%93Lewy_condition) · el dominio de dependencia en los métodos numéricos, en inglés
- [Jean d'Alembert en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/DAlembert/) · su vida y su obra, en inglés
- [MIT OpenCourseWare 18.303, Linear Partial Differential Equations](https://ocw.mit.edu/courses/18-303-linear-partial-differential-equations-fall-2006/) · apuntes con D'Alembert y características, en inglés
