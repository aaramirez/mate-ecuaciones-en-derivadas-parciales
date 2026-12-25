---
titulo: "Problemas no homogéneos"
curso: "Ecuaciones en derivadas parciales"
posicion: "Capítulo 11 de 13"
url: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Problemas no homogéneos

*Una resistencia calienta un tramo de una barra, la temperatura de un extremo sube y baja, una placa recibe calor desde dentro: en ninguno de esos casos la suma de modos que se apagan basta. Este capítulo enseña a quitar primero los bordes que estorban y a escribir después todo en la base de autofunciones, donde cada coeficiente obedece su propia ecuación ordinaria. Con esa idea salen el equilibrio con fuentes, el invierno que llega tarde bajo tierra, la ecuación de Poisson y el principio de Duhamel.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html.

El material de Matemática está en proceso de curado: puede tener errores.

Enrolla una resistencia en el centro de una barra cuyas puntas están en hielo y conéctala. El tramo se calienta, el calor corre hacia los extremos y, al cabo de un rato, el perfil deja de cambiar: lo que la resistencia entrega es justo lo que se escapa por las puntas. Ahora piensa en el suelo de tu calle. En superficie hace frío en invierno y calor en verano; unos metros abajo, el frío máximo llega meses tarde y casi sin fuerza.

En los dos casos algo de fuera empuja sin parar: una **fuente** (*source*) o un borde que no está a cero. La separación de variables del [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html) pide una ecuación y unos bordes **homogéneos** (*homogeneous*: con ceros en el lado derecho), y aquí no lo son. La leyenda de colores y trazos es la del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html): guiones grises para el dato, azul grueso para la solución, verde para el equilibrio, naranja para la aproximación o la fuente.

*Diagrama: **Dos problemas con algo que empuja desde fuera.** Arriba, una barra con una resistencia en un tramo y los extremos en hielo. Abajo, el suelo: la superficie oscila con las estaciones y la oscilación se debilita al bajar.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#11-diagrama-1))

Todo lo que sigue se apoya en una sola estrategia, que conviene tener a la vista desde el principio: reducir la ecuación en derivadas parciales a muchas **ecuaciones diferenciales ordinarias** (EDO, *ordinary differential equations*), que se resuelven con lo que ya sabes.

*Diagrama: **Resolver un problema no homogéneo.** Quitar lo que el borde tiene distinto de cero, desarrollar en las **autofunciones** (*eigenfunctions*) del problema homogéneo, obtener y resolver una ecuación ordinaria por cada modo y volver a sumar.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#11-diagrama-2))

## Bordes independientes del tiempo: restar el equilibrio

> **Imagínalo así.** Si una sala se calienta a la derecha y se enfría a la izquierda, no hace falta seguir la temperatura completa. Primero dibuja cómo quedará cuando todo se calme; después basta mirar cuánto le falta a cada punto para llegar. Esa falta empieza siendo grande y se apaga como cualquier perfil con los extremos en hielo.

Sea la barra $0\le x\le\pi$ con $u_t=k\,u_{xx}$, extremos a temperaturas fijas $u(0,t)=T_1$ y $u(\pi,t)=T_2$, y dato $u(x,0)=f(x)$. El **equilibrio** (*steady state*) es la solución que no depende de $t$: $u_E''=0$ con los mismos bordes, es decir, la recta del [cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html):

$$
u_E(x)=T_1+\frac{T_2-T_1}{\pi}\,x .\tag{11.1}
$$

La resta $v=u-u_E$ se llama **transitorio** (*transient*): lo que sobra mientras el sistema no llega. Como $u_E$ no depende del tiempo y $u_E''=0$, $v$ cumple $v_t=k\,v_{xx}$, vale $0$ en los dos extremos y empieza en $f-u_E$. Es exactamente el problema del [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html).

El mismo truco sirve con cualquier función que cumpla el borde, aunque no sea un equilibrio. Escribe $\mathcal Bu$ para lo que la condición de borde pide en los dos extremos (el valor, la derivada o una combinación de ambos).

**Teorema 11.1** (quitar la condición de borde). Sea $\mathcal B$ una condición de borde **lineal** y $w(x,t)$ cualquier función con $w_t$ y $w_{xx}$ continuas tal que $\mathcal Bw$ sea el dato de borde. Entonces $u$ resuelve $u_t=k\,u_{xx}+Q$ con $\mathcal Bu$ igual a ese dato y $u(x,0)=f$ si y solo si $v=u-w$ resuelve, con borde homogéneo $\mathcal Bv=0$,

$$
\begin{gathered}
v_t=k\,v_{xx}+Q_w,\\
Q_w=Q-w_t+k\,w_{xx},\\
v(x,0)=f-w(x,0).
\end{gathered}\tag{11.2}
$$

**Demostración · [Teorema 11.1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#edp11-resta).** Como $u=v+w$, la ecuación $u_t=k\,u_{xx}+Q$ se escribe $v_t+w_t=k\,v_{xx}+k\,w_{xx}+Q$, que son las dos primeras líneas de [(11.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#eq:edp11-resta). Por linealidad, $\mathcal Bu=\mathcal Bv+\mathcal Bw$, así que $\mathcal Bu$ es el dato exactamente cuando $\mathcal Bv=0$. El dato inicial es $v(x,0)=u(x,0)-w(x,0)$. Todos los pasos son equivalencias.

∎

Hay muchas funciones $w$ posibles y todas dan la misma $u$. La mejor es la que deja la fuente nueva lo más simple posible; con bordes fijos y sin fuente, el equilibrio la anula.

> **Laboratorio interactivo: Restar el equilibrio: fija temperaturas distintas en los extremos y mira la solución partida en dos**
>
> Elige las temperaturas $T_1$ y $T_2$, el dato inicial y el tiempo, o pulsa «Animar». Arriba, la temperatura $u$ (azul), la recta de equilibrio (verde) y el dato (guiones). Abajo, el transitorio $v=u-u_E$, con los dos extremos en cero, que se apaga. Arranca con $20$ y $80$, dato $20$ y $k=1$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#11-lab-1

**Ejemplo 11.2** (extremos a 20 y 80). Con $f=20$, $T_1=20$, $T_2=80$ y $k=1$, $u_E=20+60x/\pi$ y $v(x,0)=-60x/\pi$. Sus coeficientes de senos son $b_n=120(-1)^n/(\pi n)$, con $b_1=-38{,}197186$. Así

$$
\begin{aligned}u={}&20+\frac{60x}{\pi}\\&+\sum_{n\ge1}b_n\,e^{-n^2t}\operatorname{sen}nx .\end{aligned}
$$

En el centro, $u(\pi/2,0)=20$ y $u(\pi/2,1)=35{,}949612$, camino de $50$.

*Diagrama: **La solución, partida en dos.** El equilibrio no se mueve; el transitorio se apaga con bordes en cero; su suma es la temperatura de la barra.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#11-diagrama-3))

Con **extremos con derivada dada** (*Neumann boundary condition*) hay que tener cuidado. Si $u_x(0,t)=\alpha$ y $u_x(\pi,t)=\beta$ son constantes distintas, no hay equilibrio: el calor que entra por los extremos no se compensa con el que sale. Se toma $w=\alpha x+(\beta-\alpha)x^2/(2\pi)$, que cumple las dos derivadas; como $w_{xx}=(\beta-\alpha)/\pi$, para $v$ aparece una fuente constante $k(\beta-\alpha)/\pi$, y la temperatura media sube (o baja, si $\beta<\alpha$) a ese ritmo sin parar. Con **Robin** (el extremo intercambia calor con el exterior) también se resta una recta, la del [cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html).

## Fuentes de calor externas con bordes fijos

Ahora los bordes están a cero y hay una fuente que no cambia en el tiempo: $u_t=k\,u_{xx}+Q(x)$. El equilibrio cumple $-k\,u_E''=Q$.

**Teorema 11.3** (el equilibrio con fuente). Sean $Q$ continua en $[0,L]$ y $k>0$. El problema $-k\,u''=Q$, $u(0)=u(L)=0$ tiene exactamente una solución:

$$
\begin{gathered}
k\,u_E=\frac xL\,I(L)-I(x),\\
I(x)=\int_0^x(x-s)\,Q\,ds.
\end{gathered}\tag{11.3}
$$

Además, toda solución $u$ de $u_t=k\,u_{xx}+Q$ con extremos a cero, con las derivadas continuas y $\int(u-f)^2\,dx\to0$, tiende a $u_E$ cuando $t\to\infty$.

**Demostración · [Teorema 11.3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#edp11-estacionario).** *Existencia.* La función $I$ tiene derivada segunda $Q$ (derívala dos veces) y el primer término es una recta, así que $u_E''=-Q/k$. En $x=0$ los dos términos se anulan; en $x=L$ queda $I(L)-I(L)=0$.

*Unicidad.* La diferencia de dos soluciones tiene derivada segunda cero y vale cero en los dos extremos: es una recta nula en dos puntos, o sea cero.

*Límite.* $v=u-u_E$ resuelve el calor sin fuente con extremos a cero, así que por la unicidad del [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html) es la serie $\sum c_n e^{-k(n\pi/L)^2t}\operatorname{sen}(n\pi x/L)$, con $c_n$ los coeficientes de $f-u_E$. Si $|c_n|\le M$, para $t\ge1$ está acotada por $M\sum_n e^{-k(n\pi/L)^2t}$, que tiende a $0$.

∎

Con $Q=1$, $k=1$ y $L=\pi$ sale $u_E=x(\pi-x)/2$, una parábola con máximo $\pi^2/8=1{,}233701$ en el centro. Calentar toda la barra por igual no produce un perfil plano: los extremos drenan calor.

**Observación 11.4** (La galería). **La resistencia** (entra aquí) es $u_t=u_{xx}+Q$ en la barra $[0,\pi]$ (la del [cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html)) con extremos a cero y $Q=4$ en $[3\pi/8,\,5\pi/8]$, cero fuera. La potencia total es $4\cdot\pi/4=\pi$.

> **Laboratorio interactivo: Una barra con una resistencia: enciende una fuente de calor en un tramo y mira cómo se forma el nuevo equilibrio**
>
> Mueve el centro y el ancho de la resistencia, su potencia $Q$ y el tiempo, o pulsa «Animar». La curva azul es la temperatura y la verde, el equilibrio; la franja naranja marca el tramo calentado. Arranca con $Q=4$ en $[3\pi/8,5\pi/8]$. Puedes apagar la resistencia en el instante que elijas y ver cómo se enfría.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#11-lab-2

**Ejemplo 11.5** (el equilibrio de la resistencia). Con $a=3\pi/8$: fuera del tramo $u_E''=0$ y dentro $u_E''=-4$. Por simetría $u_E'(\pi/2)=0$, así que en el tramo $u_E=C-2(x-\pi/2)^2$ y a su izquierda $u_E=Sx$. Igualando pendientes en $x=a$, $S=-4(a-\pi/2)=\pi/2$; igualando valores, $C=7\pi^2/32$. El máximo es $u_E(\pi/2)=7\pi^2/32=2{,}158976$, y en los bordes del tramo vale $3\pi^2/16$.

Por cada extremo sale un flujo $|u_E'|=\pi/2$: la mitad de la potencia $\pi$. En equilibrio, lo que entra es lo que sale.

*Diagrama: **El equilibrio de la resistencia.** Fuera del tramo el perfil es una recta; dentro, una parábola hacia abajo. El calor sale por los dos extremos a partes iguales.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#11-diagrama-4))

El perfil $u_E$ es una función con $u_E'$ continua, pero su segunda derivada salta en $x=a$: allí $Q$ salta. Es una solución en un sentido más débil que el clásico (las soluciones débiles aparecen en el [cap. 13](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html)).

La evolución desde una barra fría es la suma del equilibrio y un transitorio con dato $-u_E$. Si $q_n$ son los coeficientes de senos de $Q$, los de $u_E$ son $q_n/n^2$, y por tanto

$$
\begin{gathered}u(x,t)=\sum_{n\ge1}c_n(t)\operatorname{sen}nx,\\c_n(t)=\frac{q_n}{n^2}\big(1-e^{-n^2t}\big),\end{gathered}\tag{11.4}
$$

con $q_n=\dfrac{8}{\pi n}\big(\cos\dfrac{3n\pi}{8}-\cos\dfrac{5n\pi}{8}\big)$, que es cero para $n$ par. La división por $n^2$ suaviza: el salto de la fuente casi no se nota en la temperatura. En el centro, $u=0{,}321472$ en $t=0{,}1$, $1{,}441961$ en $t=1$ y $1{,}895209$ en $t=2$; la mitad del equilibrio se alcanza en $t=0{,}591611$.

*Diagrama: **La resistencia en el plano $(x,t)$.** Desde la barra fría, el calor se acumula en el tramo calentado y se extiende hasta que las isotermas quedan casi quietas: ese es el equilibrio.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#11-diagrama-5))

*Diagrama: **La fuente es áspera, la temperatura no.** Arriba, los coeficientes $q_n$ de la resistencia: decaen como $1/n$, por el salto. Abajo, los del equilibrio, $q_n/n^2$: después del primero casi no queda nada.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#11-diagrama-6))

## Fuentes y bordes que dependen del tiempo

Si los bordes cambian con el tiempo, $u(0,t)=\alpha(t)$ y $u(\pi,t)=\beta(t)$, no hay equilibrio que restar. Se toma la recta que une los extremos en cada instante,

$$
w(x,t)=\alpha(t)+\big(\beta(t)-\alpha(t)\big)\frac{x}{\pi},
$$

y por el [Teorema 11.1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#edp11-resta), con $w_{xx}=0$, el transitorio cumple

$$
v_t=k\,v_{xx}+Q-w_t,\tag{11.5}
$$

con bordes a cero. Aparece una **fuente nueva**, $-w_t$: mover un borde equivale, para $v$, a calentar o enfriar toda la barra.

### El suelo en invierno

El suelo es el caso más bonito de borde que cambia. Toma la semirrecta $x\ge0$, donde $x$ es la profundidad, con difusividad $k$, y la superficie oscilando: $u(0,t)=A\cos\omega t$. Aquí $u$ es la diferencia con la temperatura media y $\omega=2\pi/P$, con $P$ el período (un año o un día). No interesa cómo empezó, sino el **régimen periódico** (*periodic steady state*) que queda cuando el inicio se ha olvidado.

**Observación 11.6** (La galería). **El suelo en invierno** (entra aquí; vuelve en el [cap. 13](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html)) es la semirrecta con borde $A\cos\omega t$ y $k=5\cdot10^{-7}$ m²/s, una difusividad de ejemplo para tierra.

> **Laboratorio interactivo: Borde que oscila: haz variar la temperatura de un extremo con el tiempo y mira cuánto penetra la oscilación**
>
> Elige el escenario: el suelo con la oscilación anual, con la diaria, o una barra $[0,\pi]$ con $k=1$ a la que sacudes el extremo izquierdo a la frecuencia que quieras. Mueve el instante, anima y cambia la profundidad observada. Fíjate en el tamaño de la oscilación y en cuánto se retrasa al bajar.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#11-lab-3

**Teorema 11.7** (la onda térmica en el suelo). La única solución de $u_t=k\,u_{xx}$ en $x>0$, con $u(0,t)=A\cos\omega t$, **acotada**, de período $2\pi/\omega$ en $t$ y con $u_t$, $u_x$, $u_{xx}$ continuas en $x\ge0$, es

$$
\begin{gathered}
u=A\,e^{-x/d}\cos\theta,\\\theta=\omega t-\frac{x}{d},\\
d=\sqrt{\frac{2k}{\omega}} .
\end{gathered}\tag{11.6}
$$

**Demostración · [Teorema 11.7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#edp11-suelo).** *Existencia.* Se busca $u$ como parte real de $A\,e^{i\omega t}X(x)$. La ecuación pide $X''=(i\omega/k)X$. Como $(1+i)^2=2i$, las raíces son $\pm(1+i)/d$. La que crece al bajar no está acotada; queda $X=e^{-(1+i)x/d}$, y la parte real es [(11.6)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#eq:edp11-onda-termica).

*Unicidad.* La diferencia $w$ de dos soluciones es acotada, periódica y vale $0$ en $x=0$. Sean, con $P=2\pi/\omega$ y $m$ entero,

$$
c_m(x)=\frac1P\int_0^P w(x,t)\,e^{-im\omega t}\,dt .
$$

Se puede derivar dentro de la integral en $x$, usar $w_{xx}=w_t/k$ e integrar por partes en $t$ (los extremos se cancelan por la periodicidad): $c_m''=(im\omega/k)\,c_m$, con $c_m(0)=0$ y $|c_m|\le\sup|w|$. Si $m\ne0$, sea $\mu$ la raíz de $im\omega/k$ con parte real positiva: $c_m=a\,e^{\mu x}+b\,e^{-\mu x}$; acotada obliga a $a=0$, y $c_m(0)=0$ a $b=0$. Si $m=0$, $c_0$ es una recta acotada nula en $0$, o sea cero. Todos los coeficientes de Fourier en $t$ de $w(x,\cdot)$ son cero, y por Parseval ([cap. 4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html)) $\int_0^Pw^2\,dt=0$, luego $w=0$.

∎

La fórmula dice dos cosas. La amplitud baja como $e^{-x/d}$: $d$ es la **profundidad de penetración** (*penetration depth*). Y el máximo llega con un retraso de $x/(d\,\omega)$, que crece en proporción a la profundidad.

**Ejemplo 11.8** (un año y un día). Con $k=5\cdot10^{-7}$ m²/s: para la oscilación anual, $d=2{,}2411$ m; para la diaria, $d=0{,}1173$ m, unas diecinueve veces menos, la raíz de $365{,}25$. A $1$ m de profundidad la anual conserva el $64{,}0$ % de su amplitud y llega $25{,}9$ días tarde; a $\pi d=7{,}04$ m va **en oposición** (el máximo abajo cuando arriba es el mínimo) con el $4{,}3$ % de la amplitud. La diaria, a $1$ m, ya es casi nada: el $0{,}02$ %.

El modelo supone un suelo homogéneo y solo conducción: sin agua que circule ni que se congele. Sirve para entender por qué las bodegas tienen una temperatura estable.

*Diagrama: **La oscilación anual bajo tierra.** Perfiles en cuatro momentos del año, encerrados por las envolventes $\pm e^{-x/d}$. A profundidades distintas, el máximo llega en momentos distintos.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#11-diagrama-7))

*Diagrama: **El año bajo tierra.** Cada columna es un momento del año y cada fila una profundidad. Las manchas calientes y frías se inclinan: cuanto más abajo, más tarde llegan.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#11-diagrama-8))

## El método de desarrollo en autofunciones

Con bordes a cero y una fuente $Q(x,t)$ que cambia, se escribe cada instante en la base de las autofunciones del problema homogéneo. En $[0,\pi]$ con extremos a cero son $\varphi_n=\operatorname{sen}nx$:

$$
\begin{gathered}
u(x,t)\sim\sum_{n\ge1}a_n(t)\operatorname{sen}nx,\\
a_n(t)=\frac2\pi\int_0^\pi u\,\operatorname{sen}nx\,dx .
\end{gathered}
$$

La tentación es meter la serie en la ecuación y derivar término a término. Eso solo vale bajo condiciones ([cap. 4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html)): si $u$ no vale cero en los extremos, la serie de senos ni siquiera se puede derivar. El camino seguro deriva **el coeficiente**, no la serie.

**Teorema 11.9** (la ecuación de cada coeficiente). Sea $u$ con $u$, $u_t$, $u_x$, $u_{xx}$ continuas en $[0,\pi]\times[0,\infty)$ que cumple $u_t=k\,u_{xx}+Q$, con $u(0,t)=\alpha(t)$ y $u(\pi,t)=\beta(t)$, y sea $q_n(t)=\frac2\pi\int_0^\pi Q\,\operatorname{sen}nx\,dx$. Entonces cada $a_n$ cumple

$$
\begin{gathered}
a_n'=-k\,n^2a_n+F_n,\\
F_n=q_n+\frac{2kn}{\pi}\,b,\\
b=\alpha-(-1)^n\beta.
\end{gathered}\tag{11.7}
$$

**Demostración · [Teorema 11.9](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#edp11-edo).** *Idea:* usar la **identidad de Green** (*Green's identity*, se estudia en el [cap. 8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html)) para pasar las derivadas de $u$ a la autofunción. En una variable es integrar por partes dos veces:

$$
\begin{aligned}\int_0^\pi\big(u_{xx}\,\varphi&-u\,\varphi''\big)\,dx\\&=\big[u_x\varphi-u\,\varphi'\big]_0^\pi .\end{aligned}
$$

Como $u_t$ es continua, se puede derivar dentro de la integral:

$$
\begin{aligned}a_n'&=\frac2\pi\int_0^\pi u_t\operatorname{sen}nx\,dx\\&=\frac{2k}{\pi}\int_0^\pi u_{xx}\operatorname{sen}nx\,dx+q_n .\end{aligned}
$$

Con $\varphi=\operatorname{sen}nx$, $\varphi''=-n^2\varphi$, $\varphi(0)=\varphi(\pi)=0$ y $\varphi'=n\cos nx$, la identidad da

$$
\begin{aligned}\int_0^\pi u_{xx}\,\varphi={}&-n^2\int_0^\pi u\,\varphi\\&-n\big((-1)^n\beta-\alpha\big).\end{aligned}
$$

Multiplicando por $2k/\pi$ sale [(11.7)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#eq:edp11-edo). No se ha derivado ninguna serie.

∎

Cada coeficiente tiene su propia ecuación, **lineal de primer orden**, que no mira a los demás. Los bordes entran en $F_n$ como una fuente más. Con $\alpha=\beta=0$ queda $F_n=q_n$.

**Proposición 11.10** (variación de constantes). La solución de $a'=-k\lambda a+F(t)$ con $F$ continua es

$$
\begin{gathered}a(t)=a(0)\,e^{-k\lambda t}+P(t),\\P(t)=\int_0^te^{-k\lambda(t-s)}F\,ds .\end{gathered}\tag{11.8}
$$

**Demostración · [Proposición 11.10](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#edp11-variacion).** Multiplica por $e^{k\lambda t}$: $\big(e^{k\lambda t}a\big)'=e^{k\lambda t}(a'+k\lambda a)=e^{k\lambda t}F$. Integra de $0$ a $t$ y vuelve a dividir.

∎

El primer término es lo que queda del dato inicial. El segundo suma lo que la fuente metió en cada instante $s$, atenuado por el tiempo que pasó desde entonces.

Falta ver que, para una fuente razonable, la serie construida así resuelve de verdad el problema.

**Teorema 11.11** (la serie resuelve el problema con fuente). Sea $Q$ continua, con $Q_x$ y $Q_{xx}$ continuas en $[0,\pi]\times[0,\infty)$ y $Q(0,t)=Q(\pi,t)=0$. Sea $a_n(t)=\int_0^te^{-kn^2(t-s)}q_n(s)\,ds$. Entonces $v=\sum_na_n(t)\operatorname{sen}nx$ tiene $v_t$, $v_{xx}$ continuas y resuelve $v_t=k\,v_{xx}+Q$, $v(0,t)=v(\pi,t)=0$, $v(x,0)=0$.

**Demostración · [Teorema 11.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#edp11-serie).** Fija $T>0$ y sea $M=\max\frac2\pi\int_0^\pi|Q_{xx}|\,dx$ en $[0,T]$. Integrando por partes dos veces (los bordes se anulan por $Q(0,t)=Q(\pi,t)=0$), $q_n=-n^{-2}\,\frac2\pi\int Q_{xx}\operatorname{sen}nx$, así que $|q_n|\le M/n^2$. Luego $|a_n|\le\int_0^te^{-kn^2(t-s)}ds\,M/n^2\le M/(kn^4)$. Entonces $n^2|a_n|\le M/(kn^2)$ y, por [(11.7)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#eq:edp11-edo), $|a_n'|\le kn^2|a_n|+|q_n|\le 2M/n^2$. Las series de $v$, $v_x$, $v_{xx}$ y $v_t$ están acotadas por series numéricas convergentes: por el criterio M de Weierstrass convergen uniformemente y [se puede derivar término a término](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html). Así

$$
\begin{gathered}
v_t-k\,v_{xx}\\
=\sum_n\big(a_n'+kn^2a_n\big)\operatorname{sen}nx\\
=\sum_nq_n\operatorname{sen}nx=Q .
\end{gathered}
$$

La última igualdad es el teorema de convergencia uniforme del [cap. 4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html): $Q(\cdot,t)$ es suave y vale cero en los extremos. Los bordes y el dato inicial se ven término a término.

∎

La resistencia tiene saltos, así que no cumple las hipótesis: su serie [(11.4)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#eq:edp11-resistencia) sigue siendo correcta, pero la ecuación no vale en los dos puntos del salto en el sentido clásico.

Con otros bordes cambian las autofunciones, no el método: con extremos aislados son $\cos nx$, con $n\ge0$, y con Robin u otros problemas de **autovalores** (*eigenvalues*), las del [cap. 10](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html). En cada caso, $a_n'=-k\lambda_na_n+F_n$.

### Práctica (en la terminal): Resolver el calor con una fuente que se enciende y se apaga, coeficiente a coeficiente

Usa la carpeta `edp` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html), con su entorno virtual. Actívalo.

```
# Windows
cd $HOME\edp
.venv\Scripts\activate

# macOS y Linux
cd ~/edp
source .venv/bin/activate
```

1. Guarda este programa como `fuente.py`. La resistencia está encendida hasta $t=2$ y después apagada; `solve_ivp` integra las ecuaciones de los coeficientes, y al final se integra el modo 3 solo para compararlo.

```
"""Calor con una fuente que se enciende y se apaga, por autofunciones: u_t = u_xx + Q en [0, pi], extremos a 0."""
import sys

import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

sys.stdout.reconfigure(encoding="utf-8")
n = np.arange(1, 40)                                  # modos sen(n x)
q = 8 / (np.pi * n) * (np.cos(3 * n * np.pi / 8) - np.cos(5 * n * np.pi / 8))   # Q = 4 en [3pi/8, 5pi/8]

def integrar(indices):
    """Resuelve a' = -n^2 a + q s(t) para los modos pedidos, con s = 1 hasta t = 2 y 0 después."""
    a = np.zeros(len(indices))
    nn, qq = n[indices], q[indices]
    tiempos, valores = [], []
    for t0, t1, s in ((0, 2, 1), (2, 4, 0)):          # dos tramos: no se integra a través del salto
        sol = solve_ivp(lambda t, a: -nn**2 * a + qq * s, (t0, t1), a, method="Radau",
                        t_eval=np.linspace(t0, t1, 201), rtol=1e-10, atol=1e-12)
        a = sol.y[:, -1]
        tiempos.append(sol.t)
        valores.append(sol.y)
    return np.concatenate(tiempos), np.concatenate(valores, axis=1)

t, a = integrar(np.arange(len(n)))
centro = np.sin(n * np.pi / 2) @ a

def exacta(m, t):
    """Coeficiente del modo m: sube hasta t = 2 y luego solo decae."""
    qm = q[m - 1]
    subida = qm / m**2 * (1 - np.exp(-m**2 * np.minimum(t, 2)))
    return subida * np.exp(-m**2 * np.maximum(t - 2, 0))

for momento in (1.0, 2.0, 3.0):
    i = np.argmin(np.abs(t - momento))                # primer índice con ese tiempo
    print(f"t={momento}: a1={a[0, i]:.6f} a3={a[2, i]:.6f} a5={a[4, i]:.6f} centro={centro[i]:.6f}")
print("mayor diferencia con la fórmula exacta:",
      f"{max(np.abs(a[m - 1] - exacta(m, t)).max() for m in (1, 3, 5)):.1e}")
_, solo3 = integrar([2])                              # el modo 3, sin los demás
print("modo 3 integrado solo, diferencia:", f"{np.abs(solo3[0] - a[2]).max():.1e}")

for m in (1, 3, 5):
    plt.plot(t, a[m - 1], label=f"a{m}")
plt.plot(t, centro, "k", label="temperatura en el centro")
plt.axvline(2, color="gray", ls="--")
plt.xlabel("t")
plt.legend()
plt.savefig("fuente.png", dpi=120)
plt.show()
```

2. Ejecútalo.

```
python fuente.py
```

En esta máquina imprimió:

```
t=1.0: a1=1.231997 a3=-0.174248 a5=0.037642 centro=1.442060
t=2.0: a1=1.685224 a3=-0.174270 a5=0.037642 centro=1.895308
t=3.0: a1=0.619959 a3=-0.000022 a5=0.000000 centro=0.619981
mayor diferencia con la fórmula exacta: 1.0e-10
modo 3 integrado solo, diferencia: 1.1e-11
```

**Qué observar:** que cada coeficiente cumple una EDO lineal de primer orden independiente de las demás: el modo 3, integrado solo, da lo mismo que junto a los otros. Los modos altos se llenan y se vacían enseguida; el primero tarda más. El centro difiere en la cuarta cifra del valor de la serie completa porque aquí se suman 39 modos.

## La ecuación de Poisson por autofunciones

El equilibrio de una placa con fuente cumple $k\,\Delta u+Q=0$, o sea la **ecuación de Poisson** (*Poisson equation*) $-\Delta u=f$, con $f=Q/k$. En el rectángulo $R=[0,a]\times[0,b]$ con $u=0$ en el borde, las autofunciones de $-\Delta$ son los productos

$$
\begin{gathered}
\varphi_{mn}=\operatorname{sen}\frac{m\pi x}{a}\operatorname{sen}\frac{n\pi y}{b},\\
\lambda_{mn}=\Big(\frac{m\pi}{a}\Big)^2+\Big(\frac{n\pi}{b}\Big)^2 ,
\end{gathered}
$$

porque $-\Delta\varphi_{mn}=\lambda_{mn}\varphi_{mn}$. Son las de la membrana cuadrada del [cap. 6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html).

**Teorema 11.12** (Poisson en el rectángulo). Sea $u$ con primeras derivadas continuas en $R$ (borde incluido) y con $u_{xx}$, $u_{yy}$ continuas y acotadas en el interior, tal que $-\Delta u=f$ dentro y $u=0$ en $\partial R$. Entonces sus coeficientes $u_{mn}=\frac4{ab}\iint_Ru\,\varphi_{mn}$ cumplen

$$
\begin{gathered}u_{mn}=\frac{f_{mn}}{\lambda_{mn}},\\f_{mn}=\frac4{ab}\iint_Rf\,\varphi_{mn} .\end{gathered}\tag{11.9}
$$

En particular, no hay dos soluciones distintas con esa regularidad.

**Demostración · [Teorema 11.12](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#edp11-poisson).** Fija $y$ entre $0$ y $b$. Como $u_x$ es continua en $[0,a]$ y $u_{xx}$ es acotada en el interior, se puede integrar por partes dos veces en $x$; usando que $u$ y $\varphi_{mn}$ se anulan en $x=0$ y $x=a$,

$$
\begin{aligned}
\int_0^au_{xx}\,\varphi_{mn}\,dx\\
{}=\int_0^au\,(\varphi_{mn})_{xx}\,dx ,
\end{aligned}
$$

y lo mismo en $y$, con $x$ fija. Como los integrandos son acotados, las integrales dobles existen y se pueden calcular en cualquier orden. Sumando, $\iint(-\Delta u)\varphi_{mn}=\iint u(-\Delta\varphi_{mn})=\lambda_{mn}\iint u\,\varphi_{mn}$, que es [(11.9)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#eq:edp11-coef-poisson). Para la unicidad, si $f=0$, todos los $u_{mn}$ son cero. Para cada $m$, la función $g_m(y)=\int_0^au\operatorname{sen}(m\pi x/a)\,dx$ es continua y tiene todos sus coeficientes de senos nulos, luego $g_m=0$ (por Parseval, [cap. 4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html)); entonces, para cada $y$, los coeficientes de $u(\cdot,y)$ son cero y $u=0$.

∎

La serie $u=\sum_{m,n}(f_{mn}/\lambda_{mn})\,\varphi_{mn}$ es por tanto el único candidato; que de verdad exista una solución con esa regularidad no se demuestra aquí. No se puede pedir más, por ejemplo segundas derivadas continuas hasta el borde: con $f=1$, en las esquinas el borde obliga a $u_{xx}=u_{yy}=0$, contra $-\Delta u=1$. La división por $\lambda_{mn}$ vuelve a suavizar: los detalles finos de la carga casi no se ven en $u$.

> **Laboratorio interactivo: Poisson por autofunciones: pon una carga en un rectángulo y mira los coeficientes calcularse uno a uno**
>
> Elige la carga (uniforme, un parche que puedes arrastrar o dos parches de signo contrario) y el alto del rectángulo. El deslizador o «Añadir un término» suma los coeficientes de menor a mayor $\lambda_{mn}$; el cuadro de la derecha muestra el tamaño de cada uno y el mapa, la solución que se completa. Arranca con $f=1$ en $[0,\pi]^2$ y un solo término.
>
> Toca o arrastra en el mapa para mover el parche.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#11-lab-4

**Ejemplo 11.13** (carga uniforme en el cuadrado). Con $f=1$ en $[0,\pi]^2$, $f_{mn}=16/(\pi^2mn)$ si $m$ y $n$ son impares y $0$ si no. Luego $u_{mn}=16/\big(\pi^2mn(m^2+n^2)\big)$. El centro vale $0{,}7271$; con solo $u_{11}=8/\pi^2=0{,}8106$ se pasa de largo, y las sumas siguientes van oscilando alrededor.

*Diagrama: **La solución de $-\Delta u=1$.** El mapa con isotermas, y debajo los coeficientes $u_{mn}$ distintos de cero: solo índices impares, y el primero domina.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#11-diagrama-9))

Si además el borde no es cero, se suma la solución de Laplace con ese borde ([cap. 5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html)): es la misma idea de restar una función que cumpla el borde. Una carga puntual lleva a la función de Green del [cap. 12](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html).

## El principio de Duhamel

La fórmula [(11.8)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#eq:edp11-variacion) con dato cero dice que $a_n(t)$ suma, sobre los instantes $s$, la contribución $q_n(s)\,ds$ atenuada durante $t-s$. Toda la solución se puede leer así.

> **Imagínalo así.** Echa gotas de tinta en un vaso, una cada segundo. Cada gota se difunde por su cuenta desde que cae. La mancha que ves es la suma de todas, cada una con su propia edad.

**Teorema 11.14** (principio de Duhamel). Bajo las hipótesis del [Teorema 11.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#edp11-serie), sea $w(x,t;s)$, para $t\ge s$, la solución del calor **sin fuente** y con extremos a cero que en $t=s$ vale $Q(x,s)$. Entonces

$$
v=\int_0^tw\,ds\tag{11.10}
$$

resuelve $v_t=k\,v_{xx}+Q$, con extremos a cero y $v(x,0)=0$.

**Demostración · [Teorema 11.14](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#edp11-duhamel).** Por el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html),

$$
w=\sum_{n\ge1}q_n(s)\,e^{-kn^2(t-s)}\operatorname{sen}nx .
$$

Como $|q_n(s)|\le M/n^2$, la serie converge uniformemente en $s\in[0,t]$ y se puede integrar término a término:

$$
\begin{aligned}\int_0^tw\,ds&=\sum_nI_n\operatorname{sen}nx\\&=\sum_na_n(t)\operatorname{sen}nx ,\\I_n&=\int_0^te^{-kn^2(t-s)}q_n\,ds .\end{aligned}
$$

Es la función $v$ del [Teorema 11.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#edp11-serie), que resuelve el problema.

∎

La cuenta formal que explica el porqué es derivar la integral: $v_t=w(x,t;t)+\int_0^tw_t\,ds=Q+k\int_0^tw_{xx}\,ds=Q+k\,v_{xx}$. El dato inicial de la fuente instantánea aparece en la derivada del límite superior. Con dato inicial no nulo se suma la solución sin fuente.

Jean-Marie Duhamel (1797–1872) lo usó al estudiar el calor. El principio vale para cualquier ecuación lineal de evolución: en las ondas, la fuente instantánea entra como **velocidad** inicial (ejercicio 8).

**Ejemplo 11.15** (una fuente que se enciende y se apaga). Con $k=1$ y $Q=s(t)\operatorname{sen}x$, donde $s=1$ para $t\le1$ y $0$ después, solo hay un modo: $a_1(t)=\int_0^te^{-(t-\tau)}s(\tau)\,d\tau$. Entonces $a_1(1)=1-e^{-1}=0{,}632121$ y $a_1(2)=(1-e^{-1})e^{-1}=0{,}232544$: lo que se metió, atenuado. (El salto de $s$ no estorba: la integral de [(11.8)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#eq:edp11-variacion) existe igual.)

> **Laboratorio interactivo: Duhamel: aplica una fuente que cambia con el tiempo y mira la solución formarse como suma de respuestas**
>
> La fuente $Q(x)\,s(t)$ se parte en $N$ impulsos. «Siguiente impulso» (o el deslizador) los añade uno a uno: cada curva fina es la respuesta, ya atenuada, a uno de ellos vista en $t=2$, y la azul es la suma. La verde es la solución exacta. Arranca con $\operatorname{sen}x$ encendida de $0$ a $1$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#11-lab-5

*Diagrama: **Duhamel en el modo 1.** Cada impulso de la fuente arranca una exponencial que decae desde su instante; en $t=2$ se suman las alturas que quedan.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#11-diagrama-10))

> **En la práctica.** **Poisson y el calor con fuentes se resuelven a diario con estas ideas.** En una malla rectangular, la suma de senos es la **transformada discreta del seno** (*discrete sine transform*, DST), y `scipy.fft` trae [`dstn`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.fft.dstn.html) para resolver así $-\Delta u=f$ en un rectángulo: transformar, dividir por los autovalores y volver. Los programas de simulación térmica de circuitos o edificios, con geometrías sin fórmulas, usan volúmenes o elementos finitos, pero la estructura es la misma: cada modo (numérico) obedece su ecuación. La misma física explica que muchas [bombas de calor geotérmicas](https://en.wikipedia.org/wiki/Geothermal_heat_pump) entierren sus tubos donde la temperatura casi no cambia con las estaciones.

## Ejercicios

**Ejercicio 11.1** ★☆☆. Resuelve $u_t=u_{xx}$ en $[0,\pi]$ con $u(0,t)=10$, $u(\pi,t)=40$ y $u(x,0)=10$. ¿Cuánto vale el equilibrio en el centro?

**Pista.** Resta la recta y calcula los coeficientes de senos de lo que queda.

**Solución.** $u_E=10+30x/\pi$ y $v(x,0)=-30x/\pi$, con $b_n=60(-1)^n/(\pi n)$. Así $u=10+30x/\pi+\sum_nb_ne^{-n^2t}\operatorname{sen}nx$. En el centro, el equilibrio es $25$.

**Ejercicio 11.2** ★☆☆. Resuelve $-\Delta u=\operatorname{sen}x\,\operatorname{sen}2y$ en $[0,\pi]^2$ con $u=0$ en el borde.

**Pista.** La carga ya es una autofunción.

**Solución.** Es $\varphi_{12}$, con $\lambda_{12}=1+4=5$. Luego $u=\tfrac15\operatorname{sen}x\,\operatorname{sen}2y$.

**Ejercicio 11.3** ★★☆. En $[0,\pi]$, $u_t=u_{xx}$ con $u_x(0,t)=0$, $u_x(\pi,t)=1$ y $u(x,0)=0$. Encuentra $w$, la fuente para $v$ y a qué ritmo sube la temperatura media.

**Pista.** Usa $w=\alpha x+(\beta-\alpha)x^2/(2\pi)$.

**Solución.** $w=x^2/(2\pi)$, y $v=u-w$ tiene extremos aislados, fuente $w_{xx}=1/\pi$ y dato $-x^2/(2\pi)$. La media de $u$ cumple $\frac d{dt}\bar u=\frac1\pi\big[u_x\big]_0^\pi=1/\pi$.

**Ejercicio 11.4** ★★☆. Con $k=1$, extremos a cero, dato cero y $Q=\cos(\omega t)\operatorname{sen}x$, calcula $a_1(t)$ y describe qué pasa para $t$ grande.

**Pista.** Usa [(11.8)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#eq:edp11-variacion) con $\lambda=1$; o busca una solución $C\cos\omega t+S\operatorname{sen}\omega t$.

**Solución.** $a_1=\dfrac{\cos\omega t+\omega\operatorname{sen}\omega t-e^{-t}}{1+\omega^2}$. Para $t$ grande queda una oscilación de amplitud $1/\sqrt{1+\omega^2}$: una fuente rápida casi no calienta, porque no da tiempo.

**Ejercicio 11.5** ★★☆. En el suelo de la galería, ¿a qué profundidad la oscilación anual se reduce al $10$ % y con qué retraso llega?

**Pista.** Resuelve $e^{-x/d}=0{,}1$; el retraso es $x/(d\,\omega)$.

**Solución.** $x=d\ln10=5{,}16$ m. El retraso es $\ln10/\omega=\dfrac{\ln10}{2\pi}\cdot365{,}25$ días $\approx134$ días.

**Ejercicio 11.6** ★★☆. Deduce [(11.7)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#eq:edp11-edo) a partir del [Teorema 11.1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#edp11-resta): con $a_n=v_n+w_n$, donde $v_n$ y $w_n$ son los coeficientes de $v$ y de la recta $w$, y la ecuación de $v_n$, recupera la de $a_n$.

**Pista.** $w_n=\dfrac{2}{\pi n}\big(\alpha-(-1)^n\beta\big)$.

**Solución.** $v$ cumple [(11.5)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#eq:edp11-fuente-nueva), así que $v_n'=-kn^2v_n+q_n-w_n'$. Sumando $w_n'$, $a_n'=-kn^2(a_n-w_n)+q_n$, y $kn^2w_n=\dfrac{2kn}{\pi}(\alpha-(-1)^n\beta)$. Coincide con [(11.7)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#eq:edp11-edo).

**Ejercicio 11.7** ★★★. En la barra $[0,\pi]$ con $u(0,t)=A\cos\omega t$ y $u(\pi,t)=0$, halla el régimen periódico y compruébalo cuando la barra es muy larga.

**Pista.** Prueba $u=\operatorname{Re}\big(A\,e^{i\omega t}X(x)\big)$ con $X''=(i\omega/k)X$, $X(0)=1$ y $X(\pi)=0$.

**Solución.** Con $\mu=(1+i)\sqrt{\omega/(2k)}$, $X(x)=\operatorname{senh}\mu(\pi-x)/\operatorname{senh}\mu\pi$. Para un largo $L$ en lugar de $\pi$, $\operatorname{senh}\mu(L-x)/\operatorname{senh}\mu L\to e^{-\mu x}$ cuando $L\to\infty$, porque $\operatorname{Re}\mu>0$: es [(11.6)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html#eq:edp11-onda-termica).

**Ejercicio 11.8** ★★★. Para la cuerda forzada $u_{tt}=c^2u_{xx}+F$ en $[0,\pi]$ con extremos fijos y dato cero, demuestra que $a_n=\dfrac1{cn}\int_0^t\operatorname{sen}\big(cn(t-s)\big)F_n(s)\,ds$ resuelve la ecuación de cada modo y da la versión de Duhamel.

**Pista.** Deriva dos veces, con cuidado con el límite superior.

**Solución.** La ecuación del modo es $a_n''+c^2n^2a_n=F_n$. Derivando, $a_n'=\int_0^t\cos(cn(t-s))F_n\,ds$ (el término del límite es cero porque $\operatorname{sen}0=0$) y $a_n''=F_n(t)-cn\int_0^t\operatorname{sen}(cn(t-s))F_n\,ds=F_n-c^2n^2a_n$. Además $a_n(0)=a_n'(0)=0$. Cada integrando es la solución sin fuente con desplazamiento cero y **velocidad** $F_n(s)$ en $t=s$.

## Con la IA

### Prompt para la IA: Quitemos el borde juntos

```
Dame un problema de calor en un intervalo con bordes no nulos (fijos, con derivada dada o que cambien con el tiempo) y una fuente. Yo propondré una función w que cumpla el borde y escribiré el problema de v = u − w. Revisa el borde, la fuente nueva y el dato inicial, y señala el primer error sin resolverlo por mí.
```

### Prompt para la IA: Entrevístame sobre Duhamel

```
Pídeme que explique con mis palabras qué es la respuesta a una fuente instantánea, por qué se integra en s y dónde aparece Q al derivar. Ponme después una fuente sencilla en un solo modo y revisa mi integral.
```

## La idea clave

Cuando algo empuja desde fuera, primero se quitan del borde los valores distintos de cero restando una función que los cumpla, y después se escribe todo en las autofunciones del problema homogéneo. Cada una recibe su parte de la fuente y la trata por su cuenta. **Con fuentes o bordes que cambian, cada coeficiente en la base de autofunciones obedece su propia ecuación ordinaria.**

## Pruébate

### Pruébate

- **¿Qué se resta con extremos a temperaturas fijas?**
  Respuesta: La recta que une $T_1$ y $T_2$, que es el equilibrio.
- **Si el borde depende del tiempo, ¿qué fuente nueva aparece para $v$?**
  Respuesta: $-w_t$ (y $k\,w_{xx}$ si $w$ no es recta).
- **¿Por qué no se deriva la serie término a término para hallar la EDO?**
  Respuesta: Porque con bordes no nulos no se puede; se deriva el coeficiente y se usa la identidad de Green.
- **¿Qué profundidad de penetración es mayor, la anual o la diaria?**
  Respuesta: La anual: $d=\sqrt{2k/\omega}$ crece cuando $\omega$ baja.
- **¿Qué le pasa a un detalle fino de la carga en Poisson?**
  Respuesta: Se divide por un $\lambda_{mn}$ grande: casi desaparece.
- **¿Qué es $w(x,t;s)$ en Duhamel?**
  Respuesta: La solución sin fuente que arranca en el instante $s$ con el dato $Q(x,s)$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se mide la difusividad térmica de un material calentando un extremo con una señal periódica?
   Pista: busca «Ångström method thermal diffusivity».
2. ¿Qué cambia bajo tierra cuando el agua del suelo se congela?
   Pista: busca «latent heat frost penetration Stefan problem».
3. ¿Qué es el efecto pelicular de la corriente alterna y en qué se parece su fórmula a la del suelo?
   Pista: busca «skin effect».
4. ¿Cómo se pega un trozo de una foto dentro de otra sin que se note la costura, resolviendo una ecuación de Poisson?
   Pista: busca «Poisson image editing».
5. En una cuerda o un puente forzados en resonancia, ¿cómo limita el amortiguamiento la amplitud y qué es el factor de calidad?
   Pista: busca «damped driven oscillator Q factor».

## Para saber más

### Para saber más

- [Duhamel's principle](https://en.wikipedia.org/wiki/Duhamel%27s_principle) · el principio para calor, ondas y ecuaciones generales, en inglés
- [Jean-Marie Duhamel](https://en.wikipedia.org/wiki/Jean-Marie_Duhamel) · quién fue, en inglés
- [Heat equation: nonzero boundary conditions](https://tutorial.math.lamar.edu/Classes/DE/HeatEqnNonZero.aspx) · el equilibrio restado paso a paso, en los apuntes de Paul Dawkins, en inglés
- [Poisson's equation](https://en.wikipedia.org/wiki/Poisson%27s_equation) · dónde aparece y cómo se resuelve, en inglés
- [Linear partial differential equations (MIT OpenCourseWare)](https://ocw.mit.edu/courses/18-303-linear-partial-differential-equations-fall-2006/) · curso con notas sobre problemas no homogéneos, en inglés
- [solve_ivp](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html) · la función de SciPy de la práctica
- [Thermal diffusivity](https://en.wikipedia.org/wiki/Thermal_diffusivity) · valores de materiales, en inglés
- [Frost line](https://en.wikipedia.org/wiki/Frost_line) · hasta dónde se congela el suelo, en inglés
