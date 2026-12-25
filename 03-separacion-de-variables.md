---
titulo: "El método de separación de variables"
curso: "Ecuaciones en derivadas parciales"
posicion: "Capítulo 03 de 13"
url: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El método de separación de variables

*Una barra caliente se enfría y su perfil, por complicado que sea, acaba pareciéndose a una curva muy simple. La razón es un método: buscar soluciones que sean el producto de una función del lugar por una función del tiempo, resolver un problema de autovalores y sumar. Este capítulo lo desarrolla con tres tipos de borde, demuestra que la serie resuelve de verdad la ecuación y que la solución es única, y lo lleva a la partícula en una caja.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html.

El material de Matemática está en proceso de curado: puede tener errores.

Calienta el centro de una barra, deja sus puntas en hielo y mira. Al principio el perfil de temperatura tiene la forma que tú le diste, con picos o quiebres. Enseguida las irregularidades desaparecen y queda una sola joroba suave que se va aplastando sin cambiar de forma. Esa joroba no es casualidad: es la parte del dato que sabe decaer sin deformarse, y las demás partes se apagan antes.

Para verlo hay que resolver una **ecuación en derivadas parciales** (*partial differential equation*, EDP), la del calor $u_t=k\,u_{xx}$, que se deduce en el [cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html): $u(x,t)$ es la temperatura en el punto $x$ en el instante $t$, y $k>0$ es la **difusividad térmica** (*thermal diffusivity*). Falta decir qué pasa en los bordes (**condiciones de frontera**, *boundary conditions*) y cómo empieza (el **dato inicial**, *initial data*, $u(x,0)=f(x)$). La leyenda de colores y trazos de las figuras es la del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html): guiones grises para el dato, azul grueso para la solución y verde para el equilibrio.

## La idea: soluciones producto y el problema de autovalores

> **Imagínalo así.** Un acorde de piano se puede descomponer en notas sueltas. Cada nota suena con su altura y se apaga a su ritmo, y el acorde es simplemente la suma. Separar variables hace lo mismo con la temperatura: busca las «notas» de la barra, cada una con una forma fija que solo cambia de tamaño, y después escribe el dato como suma de ellas.

El truco es pedir algo muy particular: una solución que sea una forma fija $X(x)$ multiplicada por un factor $T(t)$ que la agranda o la encoge.

**Definición 3.1** (solución producto y modo). Una **solución producto** (*product solution*) de una ecuación en $(x,t)$ es una solución de la forma $u(x,t)=X(x)\,T(t)$, con $X$ y $T$ de una sola variable. Cuando además cumple las condiciones de frontera se llama **modo** (*mode*) del problema.

Sustituye en $u_t=k\,u_{xx}$: queda $X\,T'=k\,X''\,T$. Donde $X$ y $T$ no se anulan, divide por $k\,XT$:

$$
\frac{T'(t)}{k\,T(t)}=\frac{X''(x)}{X(x)}=-\lambda .\tag{3.1}
$$

El lado izquierdo depende solo de $t$ y el del medio solo de $x$. Si son iguales para todo $x$ y todo $t$, ninguno puede cambiar: fijando $t$ se ve que $X''/X$ es constante, y entonces $T'/(kT)$ es la misma constante. La llamamos $-\lambda$; el signo menos es una comodidad, porque así $\lambda$ sale positivo en los casos importantes. Salen dos ecuaciones ordinarias:

$$
T'=-k\lambda\,T,\qquad -X''=\lambda X .\tag{3.2}
$$

La primera se resuelve de inmediato: $T(t)=Ce^{-k\lambda t}$. La segunda tiene que cumplir además las condiciones de frontera, y ahí está la gracia.

**Definición 3.2** (autovalor y autofunción). Un número $\lambda$ es un **autovalor** (*eigenvalue*) del problema $-X''=\lambda X$ con ciertas condiciones de frontera si existe una solución $X$ **que no es idénticamente cero**. Esa $X$ es una **autofunción** (*eigenfunction*). El conjunto de preguntas «¿para qué $\lambda$ hay autofunción?» es el **problema de autovalores** (*eigenvalue problem*).

Se parece al problema de valores propios de una matriz: el operador «menos segunda derivada» hace de matriz y la autofunción de vector propio. La diferencia es que aquí hay infinitos.

*Diagrama: **Separar variables.** De la ecuación a los coeficientes: probar un producto, separar, resolver el problema de autovalores en $x$ y la ecuación ordinaria en $t$, sumar y ajustar el dato.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#03-diagrama-1))

Dos advertencias. El método pide una ecuación **lineal y homogénea** y bordes **homogéneos** (iguales a cero en el sentido de cada condición), porque solo entonces la suma de dos modos sigue cumpliendo todo ([cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html)); las fuentes y los bordes que cambian se tratan en el [cap. 11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html). Y no toda solución es un producto: la mayoría son sumas de muchos.

*Diagrama: **Un producto conserva su forma.** Arriba, $e^{-t}\operatorname{sen}x$ baja sin deformarse. Abajo, la carpa $\min(x,\pi-x)$ cambia de forma porque es una suma de varios productos, cada uno con su velocidad de caída.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#03-diagrama-2))

## Temperatura cero en los bordes: la serie de senos

Toma la barra $0\le x\le\pi$ con los dos extremos en hielo: $u(0,t)=u(\pi,t)=0$. Para un modo $X(x)T(t)$ eso obliga a $X(0)=X(\pi)=0$. Elegir el largo $\pi$ deja las cuentas limpias.

**Observación 3.3** (La galería). **La barra** $u_t=u_{xx}$ en $[0,\pi]$ (entró en el [cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html)) es la pieza de este capítulo, con $k=1$; **la carpa** $f(x)=\min(x,\pi-x)$, el dato triangular que sube hasta $\pi/2$ en el centro, también viene de allí.

**Teorema 3.4** (autovalores con extremos a cero). El problema $-X''=\lambda X$, $X(0)=X(\pi)=0$ tiene como autovalores exactamente $\lambda_n=n^2$, $n=1,2,3,\dots$, con autofunciones $X_n(x)=\operatorname{sen}nx$ (y sus múltiplos).

**Demostración · [Teorema 3.4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#edp03-dirichlet).** Primero, un autovalor es real y no negativo, aunque admitiéramos números complejos. Multiplica $-X''=\lambda X$ por el conjugado $\overline X$ e integra por partes:

$$
\begin{aligned}
&\lambda\int_0^\pi|X|^2\,dx\\
&\quad=-\int_0^\pi X''\,\overline X\,dx\\
&\quad=-\big[X'\overline X\big]_0^\pi+\int_0^\pi|X'|^2\,dx\\
&\quad=\int_0^\pi|X'|^2\,dx .
\end{aligned}
$$

El corchete es cero porque $X$ se anula en los extremos. Como $X\not\equiv0$, $\lambda=\int|X'|^2\big/\int|X|^2\ge0$. Ahora las cuentas, caso por caso.

**$\lambda<0$**, con $\lambda=-\mu^2$ y $\mu>0$: la solución general es $X=A\cosh\mu x+B\operatorname{senh}\mu x$. De $X(0)=0$ sale $A=0$. De $X(\pi)=0$ sale $B\operatorname{senh}\mu\pi=0$, y como $\operatorname{senh}\mu\pi\ne0$, $B=0$. Solo queda $X\equiv0$.

**$\lambda=0$**: $X=Ax+B$. De $X(0)=0$, $B=0$; de $X(\pi)=0$, $A\pi=0$. Solo $X\equiv0$.

**$\lambda>0$**, con $\lambda=\mu^2$: $X=A\cos\mu x+B\operatorname{sen}\mu x$. De $X(0)=0$, $A=0$. De $X(\pi)=0$, $B\operatorname{sen}\mu\pi=0$. Para que $X$ no sea nula hace falta $B\ne0$, así que $\operatorname{sen}\mu\pi=0$: $\mu=n$ entero positivo.

∎

*Diagrama: **El signo de $\lambda$ decide la forma.** Todas salen de $X(0)=0$; solo las oscilantes pueden volver a cero en $x=\pi$, y solo cuando en el intervalo cabe un número entero de medias ondas.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#03-diagrama-3))

Cada autovalor trae un modo, $e^{-kn^2t}\operatorname{sen}nx$, y la suma de modos también cumple la ecuación y los bordes:

$$
u(x,t)=\sum_{n=1}^{\infty}b_n\,e^{-kn^2t}\operatorname{sen}nx .\tag{3.3}
$$

Los números $b_n$ son los **coeficientes** (*coefficients*) y se eligen para que en $t=0$ la suma sea $f$. Para eso sirve la propiedad central de las autofunciones.

**Teorema 3.5** (ortogonalidad). Sean $\varphi,\psi$ autofunciones de $-X''=\lambda X$ con autovalores distintos $\lambda\ne\mu$, ambas con extremos a cero, o ambas aisladas, o ambas periódicas en un mismo intervalo $[a,b]$. Entonces $\int_a^b\varphi\,\psi\,dx=0$.

**Demostración · [Teorema 3.5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#edp03-ortogonal).** Como $-\varphi''=\lambda\varphi$ y $-\psi''=\mu\psi$,

$$
\begin{aligned}
&(\lambda-\mu)\int_a^b\varphi\psi\,dx\\
&\quad=\int_a^b(\varphi\,\psi''-\varphi''\,\psi)\,dx\\
&\quad=\big[\varphi\,\psi'-\varphi'\,\psi\big]_a^b .
\end{aligned}
$$

La última igualdad sale de que $(\varphi\psi'-\varphi'\psi)'=\varphi\psi''-\varphi''\psi$. Con extremos a cero, $\varphi$ y $\psi$ se anulan en $a$ y $b$; con extremos aislados se anulan $\varphi'$ y $\psi'$; con borde periódico los valores en $a$ y $b$ son iguales y se cancelan. En los tres casos el corchete es $0$, y como $\lambda\ne\mu$ la integral es $0$.

∎

Se dice que $\operatorname{sen}nx$ y $\operatorname{sen}mx$ son **ortogonales** (*orthogonal*). Además $\int_0^\pi\operatorname{sen}^2nx\,dx=\pi/2$. Si $f(x)=\sum b_m\operatorname{sen}mx$ y se puede integrar término a término, multiplicar por $\operatorname{sen}nx$ e integrar mata todos los términos salvo el $n$-ésimo:

$$
b_n=\frac{2}{\pi}\int_0^\pi f(x)\operatorname{sen}nx\,dx .\tag{3.4}
$$

La fórmula [(3.4)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#eq:edp03-bn) define los coeficientes para cualquier $f$ integrable. Que la serie formada con ellos vuelva a dar $f$ es otra pregunta, más fina, que responde el [cap. 4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html).

**Ejemplo 3.6** (la carpa). Con $f(x)=\min(x,\pi-x)$, integrando por partes en cada mitad,

$$
b_n=\frac{4\operatorname{sen}(n\pi/2)}{\pi n^2}.
$$

Los primeros son $b_1=1{,}273240$, $b_2=0$, $b_3=-0{,}141471$, $b_4=0$, $b_5=0{,}050930$. Los pares se anulan porque la carpa es simétrica respecto de $x=\pi/2$ y $\operatorname{sen}2mx$ no lo es. En el centro, con $k=1$ y $t=1$, $u(\pi/2,1)=0{,}468416$; con un solo término sale $0{,}468399$.

*Diagrama: **La carpa en el plano $(x,t)$.** El pico caliente se redondea muy pronto y las isotermas acaban en arcos: desde entonces solo manda el primer modo.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#03-diagrama-4))

> **Laboratorio interactivo: Modos de la barra: cada modo decae a su propia velocidad y los de frecuencia alta desaparecen primero**
>
> Elige el dato y mueve el tiempo, o pulsa «Animar desde t = 0». Arriba, la solución; en medio, los primeros modos por separado, con lo que queda de cada uno; abajo, el tamaño de cada coeficiente. Arranca en la carpa con $t=1$: la lectura da $u(\pi/2,1)=0{,}468416$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#03-lab-1

El factor $e^{-kn^2t}$ explica lo que viste: el modo $n$ se apaga $n^2$ veces más rápido que el primero. El modo $3$ se reduce a la mitad nueve veces antes que el modo $1$. La irregularidad vive en los modos altos; por eso desaparece primero.

### Barras de otros largos y materiales

Las cuentas anteriores usan el largo $\pi$. Antes de ver la fórmula para otro largo, apuesta.

> **Laboratorio interactivo: El doble de larga: compara dos barras, cambia el largo y el material, y predice cuántas veces más tarda**
>
> Las dos barras tienen los extremos a temperatura cero y empiezan con media onda de seno. «Tardar» es el tiempo en que el centro baja a la mitad. Elige largo y material de cada una, escribe tu apuesta y pulsa «Apostar y ver». La simulación solo aparece después.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#03-lab-2

Para un largo $L$, el cambio de variable $s=\pi x/L$ lleva la barra a $[0,\pi]$: si $X(x)=\operatorname{sen}(n\pi x/L)$, entonces $-X''=(n\pi/L)^2X$. Los autovalores son $\lambda_n=(n\pi/L)^2$ y

$$
\begin{gathered}
u(x,t)\\
=\sum_{n=1}^\infty b_n\,T_n(t)\operatorname{sen}\frac{n\pi x}{L},\\
T_n(t)=e^{-k(n\pi/L)^2t},\\
b_n=\frac2L\int_0^Lf(x)\operatorname{sen}\frac{n\pi x}{L}\,dx .
\end{gathered}\tag{3.5}
$$

El primer modo dura un tiempo característico $\tau=L^2/(\pi^2k)$ (baja por $e$ cada $\tau$, y a la mitad en $\tau\ln2$). El **largo entra al cuadrado**: una barra del doble de largo tarda cuatro veces más, no dos. La difusividad entra a la inversa: con el mismo largo, el que tiene la mitad de $k$ tarda el doble. Para una barra real de cobre de $1$ m ($k=1{,}11\cdot10^{-4}$ m²/s), $\tau=912{,}8$ s y el centro baja a la mitad en $10{,}55$ min.

## Barra aislada: la serie de cosenos

Ahora forra los extremos con un aislante perfecto. El **flujo de calor** (*heat flux*) es $\phi=-K_0u_x$, donde $K_0$ es la conductividad del material, así que aislar significa $\phi=0$, es decir $u_x=0$ en los extremos. Ojo: aislar no es poner la temperatura a cero.

**Teorema 3.7** (autovalores con extremos aislados). El problema $-X''=\lambda X$, $X'(0)=X'(\pi)=0$ tiene como autovalores $\lambda_n=n^2$, $n=0,1,2,\dots$, con autofunciones $X_n(x)=\cos nx$. En particular, $\lambda_0=0$ es autovalor, con la autofunción constante.

**Demostración · [Teorema 3.7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#edp03-neumann).** La identidad $\lambda\int|X|^2=\int|X'|^2$ vale igual, porque ahora el corchete $\big[X'\overline X\big]_0^\pi$ se anula por $X'=0$. Así $\lambda\ge0$, pero lo comprobamos con cuentas.

**$\lambda=-\mu^2<0$**: $X'=\mu(A\operatorname{senh}\mu x+B\cosh\mu x)$. $X'(0)=\mu B=0$ da $B=0$; $X'(\pi)=\mu A\operatorname{senh}\mu\pi=0$ da $A=0$. Solo $X\equiv0$.

**$\lambda=0$**: $X=Ax+B$, $X'=A$. Las dos condiciones piden $A=0$ y dejan $B$ libre: la constante $1$ es autofunción.

**$\lambda=\mu^2>0$**: $X'=\mu(-A\operatorname{sen}\mu x+B\cos\mu x)$. $X'(0)=\mu B=0$ da $B=0$; $X'(\pi)=-\mu A\operatorname{sen}\mu\pi=0$ con $A\ne0$ da $\mu=n$.

∎

La solución es una **serie de cosenos** (*cosine series*). En este curso se escribe con $a_0$ igual al **promedio**, sin el $\tfrac12$ que usan otros libros:

$$
\begin{gathered}u=a_0+\sum_{n=1}^\infty a_n\,e^{-kn^2t}\cos nx,\\a_0=\frac1\pi\int_0^\pi f\,dx,\\a_n=\frac2\pi\int_0^\pi f(x)\cos nx\,dx .\end{gathered}\tag{3.6}
$$

Las fórmulas salen de la ortogonalidad, con $\int_0^\pi\cos^2nx\,dx=\pi/2$ para $n\ge1$ y $\int_0^\pi1\,dx=\pi$.

Cuando $t\to\infty$ todos los términos con $n\ge1$ se apagan y queda $a_0$. El calor no puede salir, así que la temperatura final es el promedio inicial. Se ve también sin series: $\frac{d}{dt}\int_0^\pi u\,dx=k\big[u_x\big]_0^\pi=0$.

**Ejemplo 3.8** (la carpa aislada). Para la carpa, $a_0=\pi/4$ y $a_n=\dfrac{4\cos(n\pi/2)-2\cos n\pi-2}{\pi n^2}$, que solo es distinto de cero para $n=2,6,10,\dots$: $a_2=-2/\pi=-0{,}636620$. El equilibrio es la constante $\pi/4=0{,}785398$, la mitad del pico inicial.

*Diagrama: **Aislada, la carpa se nivela.** Los extremos suben mientras el centro baja; las pendientes en los bordes son cero en cuanto pasa el instante inicial.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#03-diagrama-5))

## El anillo y el borde periódico: senos y cosenos

Dobla la barra hasta unir sus puntas: un **anillo** (*ring*) de largo $2\pi$, con $x\in[-\pi,\pi]$ como ángulo. No hay extremos, pero los valores y las pendientes tienen que empalmar: $X(-\pi)=X(\pi)$ y $X'(-\pi)=X'(\pi)$. Es el **borde periódico** (*periodic boundary condition*).

**Observación 3.9** (La galería). **El anillo** (entra aquí; vuelve en los caps. [4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html) y [13](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html)) es la barra cerrada de largo $2\pi$ con borde periódico.

**Teorema 3.10** (autovalores del anillo). El problema $-X''=\lambda X$ con borde periódico en $[-\pi,\pi]$ tiene autovalores $\lambda=n^2$, $n=0,1,2,\dots$. Para $n=0$ la autofunción es la constante; para $n\ge1$ el autovalor es **doble**: tiene dos autofunciones independientes, $\cos nx$ y $\operatorname{sen}nx$.

**Demostración · [Teorema 3.10](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#edp03-periodico).** Primero, $\lambda$ es real y no negativo: la identidad $\lambda\int|X|^2=\int|X'|^2$ de la demostración del [Teorema 3.4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#edp03-dirichlet) vale también aquí, ahora sobre $[-\pi,\pi]$, porque el término de borde $\big[X'\overline X\big]_{-\pi}^{\pi}$ se cancela por periodicidad. Ahora las cuentas.

**$\lambda=-\mu^2<0$**: con $X=A\cosh\mu x+B\operatorname{senh}\mu x$, $X(\pi)-X(-\pi)=2B\operatorname{senh}\mu\pi=0$ da $B=0$, y $X'(\pi)-X'(-\pi)=2\mu A\operatorname{senh}\mu\pi=0$ da $A=0$.

**$\lambda=0$**: con $X=Ax+B$, $X(\pi)-X(-\pi)=2\pi A=0$ da $A=0$; la constante cumple las dos condiciones.

**$\lambda=\mu^2>0$**: con $X=A\cos\mu x+B\operatorname{sen}\mu x$, $X(\pi)-X(-\pi)=2B\operatorname{sen}\mu\pi=0$ y $X'(\pi)-X'(-\pi)=-2\mu A\operatorname{sen}\mu\pi=0$. Si $\operatorname{sen}\mu\pi\ne0$, $A=B=0$. Si $\mu=n$, las dos condiciones se cumplen para cualquier $A$ y $B$: dos autofunciones independientes.

∎

Que cada autovalor positivo sea doble tiene una razón: girar el anillo convierte una solución en otra, y $\operatorname{sen}nx$ es $\cos nx$ girado. La serie lleva las dos:

$$
\begin{gathered}u=a_0+\sum_{n=1}^\infty e^{-kn^2t}\,v_n(x),\\v_n=a_n\cos nx+b_n\operatorname{sen}nx,\end{gathered}\tag{3.7}
$$

con $a_0=\frac1{2\pi}\int_{-\pi}^{\pi}f$, $a_n=\frac1\pi\int_{-\pi}^{\pi}f\cos nx$ y $b_n=\frac1\pi\int_{-\pi}^{\pi}f\operatorname{sen}nx$. Las dos autofunciones de un mismo $n$ son ortogonales entre sí porque su producto es impar. De nuevo el equilibrio es el promedio.

*Diagrama: **El anillo se uniformiza.** Con la mitad caliente ($1$) y la mitad fría ($0$), los dos saltos se suavizan a la vez y queda el promedio $0{,}5$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#03-diagrama-6))

*Diagrama: **Tres bordes, tres familias.** El mismo operador da senos, cosenos o ambos según lo que se pida en la frontera. Los ceros en los extremos quitan la constante; la pendiente nula la devuelve; el anillo dobla cada nivel.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#03-diagrama-7))

> **Laboratorio interactivo: Cambia el borde de cero a aislado y a periódico y mira qué autofunciones aparecen y cómo cambia el equilibrio**
>
> Elige borde y dato. La curva azul es la temperatura, la verde el equilibrio, y la franja o el anillo la pintan de color. Abajo, las tres primeras autofunciones. Arranca con extremos a cero y la carpa; en el anillo, la forma se estira al largo $2\pi$. Prueba «todo a 1» con cada borde.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#03-lab-3

## Superposición infinita y la condición inicial

Las series [(3.3)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#eq:edp03-serie-senos), [(3.6)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#eq:edp03-cosenos) y [(3.7)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#eq:edp03-anillo) suman infinitos modos. La superposición del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html) habla de sumas finitas. ¿Sigue siendo solución una suma infinita? Hay que demostrarlo, y el factor $e^{-kn^2t}$ lo hace fácil. Lo enunciamos para los senos; para cosenos y anillo la demostración es la misma.

**Teorema 3.11** (la serie resuelve el problema para t positivo). Sea $f$ integrable en $[0,\pi]$ y $b_n$ dados por [(3.4)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#eq:edp03-bn). Entonces la serie [(3.3)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#eq:edp03-serie-senos) converge para todo $t>0$, define una función con derivadas continuas de todos los órdenes en $[0,\pi]\times(0,\infty)$, cumple $u_t=k\,u_{xx}$ y $u(0,t)=u(\pi,t)=0$.

**Demostración · [Teorema 3.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#edp03-solucion).** Primero, los coeficientes están acotados: $|b_n|\le\frac2\pi\int_0^\pi|f|\,dx=:M$. Fija $t_0>0$ y mira la región $t\ge t_0$. Derivar el término $n$-ésimo $p$ veces en $t$ y $q$ veces en $x$ da un factor $(-kn^2)^p$, otro $n^q$ y un seno o coseno. Su módulo es a lo sumo

$$
M\,k^p\,n^{2p+q}\,e^{-kn^2t_0}.
$$

La serie $\sum n^{2p+q}e^{-kn^2t_0}$ converge (criterio del cociente: el cociente de términos consecutivos tiende a $0$). Por el **criterio M de Weierstrass** (*Weierstrass M-test*: si cada término está acotado por un número $M_n$ con $\sum M_n$ finita, la serie converge uniformemente), la serie de las derivadas converge uniformemente en $t\ge t_0$. Con [convergencia uniforme de las derivadas se puede derivar término a término](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html), así que $u$ tiene todas las derivadas y son las series derivadas. Cada término cumple la ecuación y los bordes, luego la suma también. Como $t_0>0$ era arbitrario, vale en todo $t>0$.

∎

Fíjate en la consecuencia: aunque $f$ tenga saltos, la solución es suave en cuanto $t>0$. El calor borra las esquinas al instante. En cambio en $t=0$ las cosas son delicadas, porque el factor exponencial ya no ayuda: que la serie tome el dato $f$, y en qué sentido, es el teorema de convergencia del [cap. 4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html). Allí se ve que si $f$ es continua, suave a trozos y vale $0$ en los extremos, la serie converge uniformemente.

**Observación 3.12** (La galería). **El escalón** (entra aquí; vuelve en el [cap. 4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html)) es $f(x)=1$ en $[0,\pi]$ con los extremos a $0$; su extensión impar es una onda cuadrada.

Para el escalón, $b_n=4/(\pi n)$ si $n$ es impar y $0$ si es par. En $t=1$, $u(\pi/2,1)=0{,}468346$; el centro baja a la mitad en $t=0{,}934523$.

*Diagrama: **Las ondulaciones se van.** La suma truncada en $t=0$ rebota y se pasa de $1$ junto a los bordes (se estudia en el [cap. 4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html)). Para $t>0$ la solución es lisa.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#03-diagrama-8))

### Unicidad por energía

La serie da **una** solución. ¿Podría haber otra con los mismos datos? La respuesta es no, y la prueba no usa series.

**Teorema 3.13** (unicidad del calor). Sean $u$ y $v$ dos soluciones de $u_t=k\,u_{xx}$ en un intervalo $[a,b]$ para $t>0$, con $u_t$, $u_x$ y $u_{xx}$ continuas en $[a,b]$, con los mismos datos de borde (temperatura, aislamiento o borde periódico) y con $\int(u-v)^2dx\to0$ cuando $t\to0^+$. Entonces $u=v$.

**Demostración · [Teorema 3.13](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#edp03-unicidad).** La diferencia $w=u-v$ cumple la misma ecuación, con bordes homogéneos. Defínele una **energía** (*energy*, aquí solo un nombre para una integral que mide el tamaño de $w$): $E(t)=\int w^2\,dx\ge0$. Para $t>0$ se puede derivar dentro de la integral e integrar por partes:

$$
\begin{aligned}
E'(t)&=2\int w\,w_t\,dx\\
&=2k\int w\,w_{xx}\,dx\\
&=2k\big[w\,w_x\big]\\
&\quad-2k\int w_x^2\,dx .
\end{aligned}
$$

El corchete se anula con los tres bordes: $w=0$, o $w_x=0$, o valores iguales en los dos extremos que se cancelan. Luego $E'(t)\le0$: $E$ no crece. Entonces para $0<\varepsilon<t$ se tiene $0\le E(t)\le E(\varepsilon)\to0$ cuando $\varepsilon\to0^+$. Así $E(t)=0$, y como $w$ es continua en $x$, $w(\cdot,t)\equiv0$.

∎

*Diagrama: **Unicidad en seis pasos.** Restar, medir el tamaño de la diferencia y ver que solo puede bajar desde cero.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#03-diagrama-9))

La última condición del teorema es la forma débil de «empezar en $f$»: admite datos con saltos, como el escalón. Que la serie la cumpla se ve con las herramientas del [cap. 4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html).

La misma cuenta da **estabilidad** (*stability*): si dos datos son parecidos, $\int(u-v)^2$ no crece, así que las soluciones siguen parecidas. Con unicidad, existencia (la serie) y estabilidad, el problema está **bien planteado** (*well-posed*), en el sentido de Hadamard del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html).

### El modo que sobrevive

**Proposición 3.14** (a la larga manda el primer modo presente). En la barra con extremos a cero, sea $m$ el menor índice con $b_m\ne0$. Entonces $e^{km^2t}u(x,t)\to b_m\operatorname{sen}mx$ uniformemente en $x$ cuando $t\to\infty$.

**Demostración · [Proposición 3.14](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#edp03-sobrevive).** Como $b_n=0$ para $n<m$,

$$
\begin{aligned}
&e^{km^2t}u-b_m\operatorname{sen}mx\\
&\quad=\sum_{n>m}b_n\,e^{-k(n^2-m^2)t}\operatorname{sen}nx .
\end{aligned}
$$

Con $|b_n|\le M$, el módulo es a lo sumo $M\sum_{n>m}e^{-k(n^2-m^2)t}$. Para $t\ge1$ cada término es menor o igual que su valor en $t=1$, cuya suma es finita, y cada uno tiende a $0$; con esa cota común se puede pasar el límite dentro de la suma (se parte en unos pocos términos, que tienden a $0$, y una cola tan pequeña como se quiera), así que la suma entera tiende a $0$.

∎

La forma final de la barra no depende del dato, salvo por **cuál** es el primer modo que contiene. Y para eso hay que calcular, o aprovechar simetrías. Con extremos aislados el papel lo hace la constante $a_0$, salvo que valga cero.

> **Laboratorio interactivo: Predice el modo que sobrevive: apuesta qué modo quedará al final y en cuánto tiempo**
>
> Hay ocho datos con los extremos a cero y $k=1$. Antes de pulsar «Apostar y revelar» solo se ve el perfil inicial. Piensa en qué simetrías tiene y cuál es el primer coeficiente que no se anula. Después podrás mover el tiempo y ver los coeficientes.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#03-lab-4

### Práctica (en la terminal): Sumar la serie de senos de la carpa y compararla con diferencias finitas

Se usa la carpeta `edp` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html), con su entorno virtual. Actívalo.

```
# Windows
cd $HOME\edp
.venv\Scripts\activate

# macOS y Linux
cd ~/edp
source .venv/bin/activate
```

1. Guarda este programa como `modos.py` en la carpeta. Resuelve el calor de dos maneras: con la serie de senos y con **diferencias finitas** (*finite differences*: se reemplazan las derivadas por restas en una malla; aquí, el método implícito de Crank-Nicolson, que promedia el paso presente y el siguiente).

```
import numpy as np
import matplotlib.pyplot as plt
from scipy.linalg import solve_banded

N = 200                                  # tramos en [0, pi]
x = np.linspace(0, np.pi, N + 1)
f = np.minimum(x, np.pi - x)             # la carpa

def serie(t, terminos):
    n = np.arange(1, terminos + 1)
    b = 4 * np.sin(n * np.pi / 2) / (np.pi * n**2)
    return (b * np.exp(-n**2 * t)) @ np.sin(np.outer(n, x))

def diferencias(t, dt=0.001):
    r = dt / (x[1] - x[0]) ** 2 / 2
    ab = np.zeros((3, N - 1))
    ab[0, 1:], ab[1], ab[2, :-1] = -r, 1 + 2 * r, -r
    u = f.copy()
    for _ in range(round(t / dt)):
        lado = (1 - 2 * r) * u[1:-1] + r * (u[2:] + u[:-2])
        u[1:-1] = solve_banded((1, 1), ab, lado)
    return u

for t in (0.05, 0.1, 0.5, 1.0):
    exacta = serie(t, 2001)
    k = next(k for k in range(1, 2001, 2) if np.abs(serie(t, k) - exacta).max() < 1e-3)
    print(f"t={t:<4} centro={exacta[N // 2]:.6f}  impares que bastan={(k + 1) // 2}  "
          f"diferencia con diferencias finitas={np.abs(diferencias(t) - exacta).max():.1e}")
    plt.plot(x, exacta, label=f"t = {t}")

plt.plot(x, f, "k--", label="dato")
plt.xlabel("x")
plt.legend()
plt.savefig("modos.png", dpi=120)
plt.show()
```

2. Ejecútalo.

```
python modos.py
```

En esta máquina imprimió:

```
t=0.05 centro=1.318483  impares que bastan=4  diferencia con diferencias finitas=7.5e-05
t=0.1  centro=1.213972  impares que bastan=3  diferencia con diferencias finitas=5.4e-05
t=0.5  centro=0.773831  impares que bastan=2  diferencia con diferencias finitas=2.5e-05
t=1.0  centro=0.468416  impares que bastan=1  diferencia con diferencias finitas=1.9e-05
```

**Qué observar:** con error menor que $0{,}001$, para $t$ moderado bastan uno o dos términos impares (con $t=1$, uno solo) porque los demás ya se apagaron; con $t$ pequeño hacen falta más. La diferencia con las diferencias finitas es pequeña y viene de la malla, no de la serie.

## La ecuación de Schrödinger unidimensional: la partícula en una caja

El mismo método funciona con otra ecuación, la de Schrödinger (1926). Una partícula encerrada entre dos paredes infinitas se describe con una función de onda $\psi(x,t)$ de valores complejos, y $|\psi(x,t)|^2$ es la **densidad de probabilidad** (*probability density*) de encontrarla en $x$. En unidades con $\hbar=m=1$ ($\hbar$ es la constante de Planck reducida y $m$ la masa):

$$
\begin{gathered}i\,\psi_t=-\tfrac12\,\psi_{xx},\\\psi(0,t)=\psi(\pi,t)=0 .\end{gathered}\tag{3.8}
$$

Con $\psi=X(x)T(t)$ y dividiendo por $XT$, $i\,T'/T=-\tfrac12X''/X=E$. La constante $E$ es la **energía** (*energy*). Quedan $-X''=2E\,X$ y $T=e^{-iEt}$. El problema en $x$ es el de la barra, así que $2E=n^2$:

$$
\begin{gathered}\psi_n(x,t)=\sqrt{\tfrac2\pi}\,\operatorname{sen}nx\;e^{-iE_nt},\\E_n=\frac{n^2}{2},\quad n=1,2,\dots\end{gathered}\tag{3.9}
$$

El factor $\sqrt{2/\pi}$ hace que $\int|\psi_n|^2dx=1$: la partícula está en algún sitio. La energía no puede valer cualquier cosa: solo $\tfrac12,2,\tfrac92,8,\dots$ Eso es la **cuantización** (*quantization*), y aquí sale de un problema de autovalores. Frente al calor hay un cambio decisivo: el factor temporal $e^{-iE_nt}$ no decae, solo gira.

**Observación 3.15** (La galería). **La partícula en una caja** (entra aquí; vuelve en el [cap. 10](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html)) es [(3.8)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#eq:edp03-schrodinger) en $[0,\pi]$, con $\psi_n=\sqrt{2/\pi}\operatorname{sen}nx$ y $E_n=n^2/2$.

*Diagrama: **Los niveles de la caja.** La energía crece como $n^2$ y la función de onda del nivel $n$ tiene $n-1$ **nodos** (*nodes*, puntos donde se anula) interiores.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#03-diagrama-10))

**Teorema 3.16** (la norma se conserva). Si $\psi$ es una solución de [(3.8)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#eq:edp03-schrodinger) con $\psi_t$ y $\psi_{xx}$ continuas en $[0,\pi]$, entonces $\int_0^\pi|\psi(x,t)|^2\,dx$ no depende de $t$.

**Demostración · [Teorema 3.16](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#edp03-norma).** Como $\psi_t=\tfrac i2\psi_{xx}$ y $\overline{\psi}_t=-\tfrac i2\overline{\psi}_{xx}$,

$$
\begin{aligned}
&\frac{d}{dt}\int_0^\pi\psi\,\overline\psi\,dx\\
&\quad=\int_0^\pi\big(\psi_t\overline\psi+\psi\overline\psi_t\big)dx\\
&\quad=\frac i2\int_0^\pi\big(\psi_{xx}\overline\psi-\psi\,\overline\psi_{xx}\big)dx .
\end{aligned}
$$

El integrando es la derivada de $\psi_x\overline\psi-\psi\,\overline\psi_x$. Así la integral vale $\frac i2\big[\psi_x\overline\psi-\psi\overline\psi_x\big]_0^\pi=0$, porque $\psi$ y $\overline\psi$ se anulan en los extremos.

∎

La superposición da estados nuevos. Con $\psi=(\psi_1+\psi_2)/\sqrt2$, la densidad tiene un término cruzado que oscila:

$$
\begin{gathered}|\psi|^2=\tfrac12\big(X_1^2+X_2^2\\\qquad+2X_1X_2\cos((E_2-E_1)t)\big),\\X_n=\sqrt{\tfrac2\pi}\operatorname{sen}nx .\end{gathered}
$$

El período es $2\pi/(E_2-E_1)=4\pi/3=4{,}188790$, y la posición media oscila entre $\pi/2-16/(9\pi)=1{,}004912$ y $\pi/2+16/(9\pi)=2{,}136681$. Es un **batido** (*beating*): dos ritmos cercanos que se refuerzan y se cancelan por turnos. Un solo nivel, en cambio, tiene densidad fija: es un **estado estacionario** (*stationary state*).

> **Laboratorio interactivo: La partícula en una caja: elige el nivel y combina dos niveles para ver oscilar la densidad**
>
> Elige $n$ y, si quieres, un segundo nivel. Arriba, las partes real e imaginaria de $\psi$; en medio, la densidad y la posición media; abajo, los niveles de energía. Arranca con $1$ y $2$, con período $4{,}188790$. Pon «ninguno» para ver un estado estacionario.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html#03-lab-5

> **En la práctica.** **Las autofunciones se usan todos los días.** La **transformada discreta del coseno** (*discrete cosine transform*, DCT) escribe un bloque de imagen como suma de cosenos, las autofunciones de la versión en malla del problema aislado, y es la base de la compresión [JPEG](https://en.wikipedia.org/wiki/JPEG) (*Joint Photographic Experts Group*, el formato habitual de las fotos). `scipy.fft` trae las transformadas de [coseno](https://docs.scipy.org/doc/scipy/reference/generated/scipy.fft.dct.html) y de [seno](https://docs.scipy.org/doc/scipy/reference/generated/scipy.fft.dst.html), y con ellas se resuelve el calor en un bloque: transformar, multiplicar cada coeficiente por su exponencial y volver. En el diseño térmico y en la química cuántica, donde la geometría no admite separar variables, se usa la misma idea con modos calculados numéricamente.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Resuelve $u_t=u_{xx}$ en $[0,\pi]$ con extremos a cero y $u(x,0)=3\operatorname{sen}2x-\operatorname{sen}5x$. ¿Qué modo manda para $t$ grande?

**Pista.** El dato ya es una suma de autofunciones: no hace falta integrar.

**Solución.** $u=3e^{-4t}\operatorname{sen}2x-e^{-25t}\operatorname{sen}5x$. Manda el modo $2$, con $u\approx3e^{-4t}\operatorname{sen}2x$.

**Ejercicio 3.2** ★☆☆. Con extremos aislados en $[0,\pi]$ y $u(x,0)=x$, halla la temperatura de equilibrio y los coeficientes $a_n$.

**Pista.** El equilibrio es el promedio; para $a_n$ integra por partes.

**Solución.** $a_0=\pi/2$. Para $n\ge1$, $a_n=\frac2\pi\int_0^\pi x\cos nx\,dx=\frac{2}{\pi n^2}(\cos n\pi-1)$, que es $-\dfrac{4}{\pi n^2}$ si $n$ es impar y $0$ si es par. El equilibrio es $\pi/2$.

**Ejercicio 3.3** ★★☆. Calcula los coeficientes de senos de $f(x)=x(\pi-x)$ y da $u(\pi/2,t)$ con $k=1$. ¿Por qué solo salen índices impares?

**Pista.** Integra por partes dos veces; los términos de borde se anulan porque $f(0)=f(\pi)=0$. Usa la simetría respecto de $\pi/2$.

**Solución.** Con $f''=-2$ y $f(0)=f(\pi)=0$, $\int_0^\pi f\operatorname{sen}nx=-\frac1{n^2}\int_0^\pi f''\operatorname{sen}nx=\frac{2}{n^2}\int_0^\pi\operatorname{sen}nx=\frac{2(1-\cos n\pi)}{n^3}$. Así $b_n=\dfrac{8}{\pi n^3}$ si $n$ es impar y $0$ si es par. $u(\pi/2,t)=\sum_{n\ \text{impar}}\frac{8}{\pi n^3}(-1)^{(n-1)/2}e^{-n^2t}$. Los pares se anulan porque $f$ es simétrica respecto del centro y $\operatorname{sen}2mx$ es antisimétrica.

**Ejercicio 3.4** ★★☆. Una barra de largo $L$ tiene el extremo izquierdo a cero y el derecho aislado: $X(0)=0$, $X'(L)=0$. Halla todos los autovalores y autofunciones.

**Pista.** Descarta $\lambda\le0$ como en las demostraciones. Con $\lambda=\mu^2$ queda $\cos\mu L=0$.

**Solución.** $\lambda<0$: $X=B\operatorname{senh}\mu x$ (por $X(0)=0$) y $X'(L)=B\mu\cosh\mu L=0$ da $B=0$. $\lambda=0$: $X=Ax$, $X'(L)=A=0$. $\lambda=\mu^2>0$: $X=B\operatorname{sen}\mu x$ y $\cos\mu L=0$, así $\mu=(n-\tfrac12)\pi/L$. Autofunciones $\operatorname{sen}\big((n-\tfrac12)\pi x/L\big)$, $n\ge1$.

**Ejercicio 3.5** ★★☆. En el anillo, con $u(x,0)=1+\cos x+\operatorname{sen}2x$, escribe la solución con $k=1$ y di cuánto tarda el término en $\cos x$ en reducirse a la mitad.

**Pista.** Cada término es ya una autofunción.

**Solución.** $u=1+e^{-t}\cos x+e^{-4t}\operatorname{sen}2x$. El coseno se reduce a la mitad en $t=\ln2=0{,}693147$; el seno de $2x$, cuatro veces antes.

**Ejercicio 3.6** ★★☆. La carpa usa $k=1$ en $[0,\pi]$. Para una barra de cobre de $2$ m ($k=1{,}11\cdot10^{-4}$ m²/s), ¿cuánto tarda el primer modo en reducirse a la mitad?

**Pista.** $\tau=L^2/(\pi^2k)$ y la mitad se alcanza en $\tau\ln2$.

**Solución.** $\tau=4/(\pi^2\cdot1{,}11\cdot10^{-4})=3651$ s, y $\tau\ln2=2531$ s $\approx42{,}2$ min: cuatro veces los $10{,}55$ min de la barra de $1$ m.

**Ejercicio 3.7** ★★★. Demuestra la unicidad con condiciones **de Robin** (*Robin boundary condition*: el extremo cede calor en proporción a su temperatura) $u_x(0,t)=h\,u(0,t)$ y $u_x(\pi,t)=-h\,u(\pi,t)$ con $h\ge0$.

**Pista.** Repite la cuenta de la energía y mira el signo del corchete.

**Solución.** La diferencia $w$ cumple las mismas condiciones homogéneas. El corchete es $w(\pi)w_x(\pi)-w(0)w_x(0)=-h\,w(\pi)^2-h\,w(0)^2\le0$. Entonces $E'=2k[ww_x]-2k\int w_x^2\le0$ y se concluye como antes. Con $h<0$ el signo falla: el borde metería calor en proporción a la temperatura.

**Ejercicio 3.8** ★★★. Demuestra que en la barra con extremos a cero $\int_0^\pi u^2dx\le e^{-2kt}\int_0^\pi f^2dx$ para una solución como la de la unicidad, con $\int(u-f)^2\to0$. Usa que toda función suave $w$ con $w(0)=w(\pi)=0$ cumple $\int w^2\le\int w_x^2$ (desigualdad de Wirtinger).

**Pista.** Calcula $E'$ y acota $\int w_x^2$ por abajo con $E$.

**Solución.** $E'=-2k\int u_x^2\le-2kE$, así que $(e^{2kt}E)'\le0$ y $e^{2kt}E(t)\le e^{2k\varepsilon}E(\varepsilon)$. Con $\varepsilon\to0^+$, $E(\varepsilon)\to\int f^2$. La constante $2k=2k\lambda_1$ es la del primer autovalor: es la misma caída que la del primer modo.

## Con la IA

### Prompt para la IA: Ponme a descartar autovalores

```
Dame un problema −X'' = λX en un intervalo con condiciones de frontera que yo no conozca (cero, aislado, mixto o periódico). Yo descartaré los casos λ < 0, λ = 0 y λ > 0 con cuentas. Corrige cada caso y señala el primer paso no justificado, sin adelantarme la respuesta.
```

### Prompt para la IA: Revisa mi apuesta del modo que sobrevive

```
Te daré una temperatura inicial y los extremos de una barra. Antes de calcular, yo diré qué modo quedará al final y por qué simetría. No me des el resultado hasta que haya razonado; después calcula los coeficientes y compara.
```

## La idea clave

Separar variables convierte una ecuación en derivadas parciales en dos problemas más simples: un **problema de autovalores** en el espacio, que depende de la geometría y de los bordes, y una **familia de ecuaciones ordinarias** en el tiempo, una por autovalor. La solución es la suma de los modos, y el dato inicial fija cuánto entra de cada uno. **Separar variables convierte una EDP en un problema de autovalores y una familia de ecuaciones ordinarias.**

## Pruébate

### Pruébate

- **¿Por qué $T'/(kT)$ y $X''/X$ tienen que ser constantes?**
  Respuesta: Uno depende solo de $t$ y el otro solo de $x$; si son iguales para todos, ninguno puede cambiar.
- **¿Cuáles son los autovalores en $[0,\pi]$ con extremos a cero? ¿Y aislados?**
  Respuesta: $n^2$ con $n\ge1$; $n^2$ con $n\ge0$, donde $\lambda=0$ da la constante.
- **¿Cuántas autofunciones tiene cada $\lambda=n^2$, $n\ge1$, en el anillo?**
  Respuesta: Dos: $\cos nx$ y $\operatorname{sen}nx$.
- **¿Cómo se apaga el modo $n$ comparado con el primero?**
  Respuesta: $n^2$ veces más rápido.
- **¿A qué tiende la temperatura de una barra aislada?**
  Respuesta: Al promedio de la temperatura inicial.
- **¿Qué prueba la energía $E=\int w^2$?**
  Respuesta: Que dos soluciones con los mismos datos coinciden, porque $E$ empieza en cero y no puede crecer.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se mide en un laboratorio la difusividad térmica de un material?
   Pista: busca «laser flash analysis».
2. ¿Qué pasa con la separación de variables si un extremo cede calor al aire y los autovalores ya no salen de una fórmula?
   Pista: busca «Robin boundary condition eigenvalues transcendental equation».
3. ¿Por qué se eligen unidades con $\hbar=m=1$ y cómo se vuelve a unidades reales en una caja de un nanómetro?
   Pista: busca «atomic units» y «quantum well».
4. ¿Por qué hay varios tipos de transformada discreta del coseno (I, II, III…) y en qué se diferencian sus condiciones en los bordes?
   Pista: busca «discrete cosine transform types».

## Para saber más

### Para saber más

- [Separation of variables](https://en.wikipedia.org/wiki/Separation_of_variables) · el método, para ecuaciones ordinarias y parciales, en inglés
- [Heat equation](https://en.wikipedia.org/wiki/Heat_equation) · la ecuación del calor y su solución por series, en inglés
- [Solving the heat equation](https://tutorial.math.lamar.edu/Classes/DE/SolvingHeatEquation.aspx) · los mismos casos resueltos paso a paso en los apuntes de Paul Dawkins, en inglés
- [Linear partial differential equations (MIT OpenCourseWare)](https://ocw.mit.edu/courses/18-303-linear-partial-differential-equations-fall-2006/) · curso con notas sobre separación de variables, en inglés
- [Particle in a box](https://en.wikipedia.org/wiki/Particle_in_a_box) · niveles, densidades y superposiciones, en inglés
- [Thermal diffusivity](https://en.wikipedia.org/wiki/Thermal_diffusivity) · definición y tabla de valores de materiales, en inglés
- [Joseph Fourier en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Fourier/) · quién introdujo estas series al estudiar el calor, en inglés
- [DLMF, sección 1.8](https://dlmf.nist.gov/1.8) · series de Fourier en la Digital Library of Mathematical Functions del instituto de estándares de Estados Unidos, en inglés
