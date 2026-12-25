---
titulo: "Series de Fourier y su convergencia"
curso: "Ecuaciones en derivadas parciales"
posicion: "Capítulo 04 de 13"
url: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Series de Fourier y su convergencia

*Suma ondas suaves, una detrás de otra, y aparece un salto. ¿Cuándo es verdad que una función es la suma de sus senos y cosenos, y en qué sentido? Este capítulo calcula los coeficientes, demuestra el teorema de convergencia para funciones suaves a trozos, mide el sobresalto de Gibbs junto a cada salto y dice cuándo se puede derivar o integrar una serie término a término.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html.

El material de Matemática está en proceso de curado: puede tener errores.

Un sintetizador de sonido puede fabricar una **onda cuadrada** (*square wave*), que salta de golpe entre dos valores, mezclando solo ondas suaves: un seno, otro de frecuencia triple y un tercio de alto, otro quíntuple y un quinto, y así sucesivamente. Con uno, la mezcla se parece poco; con cinco, ya se reconoce la forma; con cien, casi es exacta, salvo por unas orejas tercas pegadas a los saltos que no quieren bajar.

*Diagrama: **Ondas suaves que fabrican un salto.** A guiones grises, la onda cuadrada; a guiones rojos, su suma parcial con $1$, $2$ y $5$ términos.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#04-diagrama-2))

La [separación de variables](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html) produjo series como esta y dejó una deuda: comprobar que, en $t=0$, la serie vuelve a dar el dato. Aquí se paga. La leyenda de colores y trazos es la del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html): guiones grises para el dato, azul para la función o solución, rojo a guiones para la aproximación y verde para lo exacto.

## Historia: Fourier, el calor y la polémica sobre las funciones arbitrarias

La idea de sumar modos sinusoidales nació con la cuerda vibrante. D'Alembert (1747) resolvió su ecuación con dos ondas que viajan, Euler (1748) discutió qué funciones podían ser datos y Daniel Bernoulli (1753) propuso que todo movimiento era una suma de modos sinusoidales. Sus contemporáneos no le creyeron: ¿cómo va a salir una forma con un pico de sumar curvas perfectamente lisas?

Joseph Fourier volvió sobre la idea estudiando el calor. Presentó su memoria al Instituto de Francia en diciembre de 1807, y la comisión, con Lagrange, Laplace, Monge y Lacroix, no quedó convencida: a Lagrange en particular le costaba aceptar que funciones «arbitrarias» fueran series trigonométricas. Fourier ganó el premio del Instituto sobre el calor (convocatoria de 1811), con reservas del jurado, y publicó su *Teoría analítica del calor* en 1822.

La respuesta rigurosa llegó con Dirichlet (1829), que demostró la convergencia bajo hipótesis concretas sobre la función. De preguntas como «¿qué es una función?» y «¿qué significa integrar?» salieron luego la integral de Riemann (1854) y buena parte del análisis moderno.

*Diagrama: **De la polémica a los teoremas.** En rojo, Fourier; en verde, las primeras respuestas rigurosas.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#04-diagrama-1))

## Coeficientes de Fourier y ortogonalidad del sistema trigonométrico

Trabajamos con funciones de período $2\pi$, como la temperatura en el anillo del [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html). El **sistema trigonométrico** (*trigonometric system*) es la familia $1,\cos x,\operatorname{sen}x,\cos2x,\operatorname{sen}2x,\dots$

> **Imagínalo así.** En el espacio, tres direcciones perpendiculares permiten descomponer cualquier vector: basta proyectarlo sobre cada una. Con funciones, el producto escalar es la integral del producto, y «perpendiculares» quiere decir que esa integral es cero. Cada coeficiente es una proyección.

**Teorema 4.1** (ortogonalidad del sistema trigonométrico). Para $m,n\ge1$: $\int_{-\pi}^{\pi}\cos mx\cos nx\,dx$ y $\int_{-\pi}^{\pi}\operatorname{sen}mx\operatorname{sen}nx\,dx$ valen $\pi$ si $m=n$ y $0$ si $m\ne n$; $\int_{-\pi}^{\pi}\operatorname{sen}mx\cos nx\,dx=0$ siempre. Además $\int_{-\pi}^{\pi}\cos nx\,dx=\int_{-\pi}^{\pi}\operatorname{sen}nx\,dx=0$ e $\int_{-\pi}^{\pi}1\,dx=2\pi$.

**Demostración · [Teorema 4.1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-ortogonal).** Primero, para un entero $k\ne0$, $\int_{-\pi}^{\pi}\cos kx\,dx=\big[\operatorname{sen}kx/k\big]_{-\pi}^{\pi}=0$, y $\operatorname{sen}kx$ es impar, así que su integral también es $0$. Ahora las fórmulas de producto a suma:

$$
\begin{gathered}
\cos mx\cos nx\\
=\tfrac12\big[\cos(m-n)x\\
+\cos(m+n)x\big],\\
\operatorname{sen}mx\operatorname{sen}nx\\
=\tfrac12\big[\cos(m-n)x\\
-\cos(m+n)x\big],\\
\operatorname{sen}mx\cos nx\\
=\tfrac12\big[\operatorname{sen}(m+n)x\\
+\operatorname{sen}(m-n)x\big].
\end{gathered}
$$

Al integrar, solo sobrevive un coseno de frecuencia cero, que es la constante $1$: eso pasa en las dos primeras cuando $m=n$, y da $\tfrac12\cdot2\pi=\pi$. La tercera es una suma de senos y da $0$.

∎

> **Laboratorio interactivo: Ortogonalidad: elige dos funciones del sistema trigonométrico y mira la integral de su producto**
>
> Elige $\varphi$ y $\psi$ con su frecuencia. Arriba, las dos funciones; abajo, el producto, con el área positiva en rojo y la negativa en azul, y la lectura da la integral. Cambia el intervalo a $[0,\pi]$, medio período, y mira qué parejas dejan de anularse.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#04-lab-1

Si $f$ es una suma de estas funciones, la ortogonalidad aísla cada coeficiente. Esa es la idea de las fórmulas siguientes.

**Definición 4.2** (coeficientes y serie de Fourier). Sea $f$ de período $2\pi$ e integrable en un período. Sus **coeficientes de Fourier** (*Fourier coefficients*) son

$$
\begin{gathered}a_0=\frac1{2\pi}\int_{-\pi}^{\pi}f\,dx,\\a_n=\frac1\pi\int_{-\pi}^{\pi}f\cos nx\,dx,\\b_n=\frac1\pi\int_{-\pi}^{\pi}f\operatorname{sen}nx\,dx,\\n\ge1,\end{gathered}
$$

y su **serie de Fourier** (*Fourier series*) se escribe

$$
\begin{aligned}f(x)&\sim a_0\\&+\sum_{n=1}^{\infty}a_n\cos nx\\&+\sum_{n=1}^{\infty}b_n\operatorname{sen}nx.\end{aligned}\tag{4.1}
$$

La **suma parcial** (*partial sum*) $S_N$ es esa expresión con $n\le N$.

Fíjate en $a_0$: en este curso es el **promedio** de $f$, sin el $\tfrac12$ que escriben otros libros (ellos ponen $a_0/2$ y definen $a_0$ con $1/\pi$). El signo $\sim$ recuerda que todavía no sabemos si la serie suma $f$.

**Proposición 4.3** (por qué esas fórmulas). Si una serie trigonométrica converge **uniformemente** a $f$, sus coeficientes son los de la [Definición 4.2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-serie).

**Demostración · [Proposición 4.3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-unicos).** Multiplicar por $\cos mx$, que está acotada, conserva la [convergencia uniforme](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html), y una serie así se puede integrar término a término. Por el [Teorema 4.1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-ortogonal) todas las integrales se anulan salvo una: $\int f\cos mx=\pi a_m$. Lo mismo con $\operatorname{sen}mx$ y con la constante, que da $2\pi a_0$.

∎

**Observación 4.4** (La galería). **La onda cuadrada** (entra aquí) es $\operatorname{sgn}x$ en $(-\pi,\pi)$, repetida con período $2\pi$: vale $1$ donde $x>0$, $-1$ donde $x<0$. Salta $2$ en cada múltiplo de $\pi$.

**Ejemplo 4.5** (la onda cuadrada). Es impar, así que $a_0=0$ y $a_n=0$. Además $b_n=\frac2\pi\int_0^\pi\operatorname{sen}nx\,dx=\frac{2(1-\cos n\pi)}{\pi n}$, que es $4/(\pi n)$ si $n$ es impar y $0$ si es par:

$$
\begin{aligned}\operatorname{sgn}x&\sim\frac4\pi\Big(\operatorname{sen}x\\&+\frac{\operatorname{sen}3x}{3}\\&+\frac{\operatorname{sen}5x}{5}+\cdots\Big).\end{aligned}\tag{4.2}
$$

Para un período $2L$ basta cambiar $x$ por $\pi x/L$: $\cos(n\pi x/L)$, $\operatorname{sen}(n\pi x/L)$, $a_0=\frac1{2L}\int_{-L}^{L}f$ y $a_n$, $b_n$ con $\frac1L\int_{-L}^{L}$.

## Series de senos y de cosenos: las extensiones impar y par

En una barra, el dato solo existe en $[0,L]$. Para hablar de su serie de Fourier hay que inventar qué pasa fuera, y hay dos maneras naturales.

**Definición 4.6** (extensiones impar y par). Sea $f$ definida en $[0,L]$. Su **extensión impar** (*odd extension*) cumple $F(-x)=-F(x)$, y su **extensión par** (*even extension*) cumple $F(-x)=F(x)$; en ambas $F=f$ en $(0,L)$ y $F$ tiene período $2L$.

**Proposición 4.7** (qué series salen). La serie de la extensión impar solo lleva senos, con $b_n=\frac2L\int_0^Lf\operatorname{sen}\frac{n\pi x}{L}\,dx$. La de la extensión par solo lleva cosenos, con $a_0=\frac1L\int_0^Lf\,dx$ y $a_n=\frac2L\int_0^Lf\cos\frac{n\pi x}{L}\,dx$.

**Demostración · [Proposición 4.7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-medio).** Si $F$ es impar, $F\cos$ es impar y su integral en $[-L,L]$ es cero: $a_0=a_n=0$. Y $F\operatorname{sen}$ es par, así que $b_n=\frac1L\int_{-L}^{L}=\frac2L\int_0^L$. Si $F$ es par, los papeles se cambian.

∎

Son las series de senos y de cosenos del [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html), que allí salieron de los bordes: temperatura cero pide la extensión impar y borde aislado, la par.

*Diagrama: **Dos extensiones del mismo dato $f(x)=x$.** La impar tiene saltos; la par es continua.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#04-diagrama-3))

**Observación 4.8** (La galería). Vuelven **la carpa** $f(x)=\min(x,\pi-x)$ (entró en el [cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html)), **el escalón** $f=1$ en $[0,\pi]$ con extremos a $0$ y **el anillo** de largo $2\pi$ (entraron en el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html)). La extensión impar del escalón es la onda cuadrada.

**Ejemplo 4.9** (la rampa, de dos maneras). Con $f(x)=x$ en $[0,\pi]$, integrando por partes, las dos series son

$$
\begin{aligned}x&\sim2\sum\tfrac{(-1)^{n+1}}{n}\operatorname{sen}nx,\\x&\sim\frac\pi2-\frac4\pi\sum_{n\ \text{impar}}\frac{\cos nx}{n^2}.\end{aligned}\tag{4.3}
$$

La primera tiene coeficientes como $1/n$; la segunda, como $1/n^2$: converge mucho más deprisa, porque la extensión par no salta.

> **Laboratorio interactivo: Extensión par o impar: elige cómo extender una función de [0, π] y mira qué serie resulta y dónde converge más rápido**
>
> Elige el dato, la extensión y el número de armónicos $N$. Arriba, la extensión en $[-\pi,2\pi]$ y su suma parcial; abajo, el tamaño de los coeficientes. La lectura compara el error en $[0,\pi]$ de las dos extensiones. Arranca en el escalón con extensión impar: la onda cuadrada.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#04-lab-2

La regla que se ve en el laboratorio es general: **los saltos hacen que los coeficientes caigan como $1/n$; las esquinas, como $1/n^2$**. Cuanto más suave es la función periódica, más rápido caen.

*Diagrama: **La suavidad se ve en el espectro.** Saltos, esquinas y función suave: cada caso pierde sus armónicos a un ritmo distinto.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#04-diagrama-4))

## El lema de Riemann-Lebesgue

Antes de sumar infinitos términos, conviene saber que los coeficientes se apagan. La herramienta es una desigualdad. Una función es **continua a trozos** (*piecewise continuous*) en un intervalo si es continua salvo en un número finito de puntos, y en cada uno tiene límites laterales finitos.

**Lema 4.10** (desigualdad de Bessel). Si $f$ es continua a trozos en $[-\pi,\pi]$, entonces, para todo $N$,

$$
\begin{aligned}2a_0^2+\sum_{n=1}^{N}&\big(a_n^2+b_n^2\big)\\&\le\frac1\pi\int_{-\pi}^{\pi}f^2\,dx .\end{aligned}\tag{4.4}
$$

**Demostración · [Lema 4.10](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-bessel).** El integrando $(f-S_N)^2$ no es negativo, así que $0\le\int f^2-2\int fS_N+\int S_N^2$, con las integrales en $[-\pi,\pi]$. Por las fórmulas de los coeficientes, $\int f=2\pi a_0$, $\int f\cos nx=\pi a_n$ y $\int f\operatorname{sen}nx=\pi b_n$, de modo que

$$
\begin{aligned}
\int fS_N={}&2\pi a_0^2\\
&+\pi\sum_{n\le N}(a_n^2+b_n^2).
\end{aligned}
$$

Por la ortogonalidad, al elevar $S_N$ al cuadrado los productos cruzados se integran a cero y queda $\int S_N^2=2\pi a_0^2+\pi\sum_{n\le N}(a_n^2+b_n^2)$, el mismo número. Sustituyendo, $0\le\int f^2-2\pi a_0^2-\pi\sum(a_n^2+b_n^2)$.

∎

El factor $2$ delante de $a_0^2$ viene de que la constante $1$ tiene $\int1^2=2\pi$, el doble que las demás.

**Lema 4.11** (Riemann-Lebesgue). Si $g$ es continua a trozos en $[-\pi,\pi]$, entonces $\int_{-\pi}^{\pi}g(x)\cos nx\,dx\to0$ y $\int_{-\pi}^{\pi}g(x)\operatorname{sen}nx\,dx\to0$ cuando $n\to\infty$. En particular, $a_n\to0$ y $b_n\to0$.

**Demostración · [Lema 4.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-riemann-lebesgue).** La serie $\sum(a_n^2+b_n^2)$ de los coeficientes de $g$ tiene sumas parciales acotadas por la [(4.4)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#eq:edp04-bessel), y sus términos no son negativos: converge. El término general de una serie convergente tiende a cero, así que $a_n^2+b_n^2\to0$. Las dos integrales son $\pi a_n$ y $\pi b_n$.

∎

La intuición es una cancelación: $g(x)\operatorname{sen}nx$ cambia de signo cada $\pi/n$, y en un tramo tan corto $g$ casi no varía, así que cada lóbulo positivo borra al negativo vecino. El resultado vale para toda función integrable (aproximando por funciones escalonadas), pero aquí basta esta versión. Si además $g$ es $C^1$ en $[a,b]$, integrando por partes sale una velocidad: $\big|\int_a^bg\operatorname{sen}nx\,dx\big|\le C/n$, con $C=|g(a)|+|g(b)|+\int_a^b|g'|$.

*Diagrama: **Áreas que se cancelan.** $x\operatorname{sen}nx$ con $n=3$ y $n=16$: lóbulos más finos, mejor cancelación.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#04-diagrama-5))

> **Laboratorio interactivo: Riemann-Lebesgue: multiplica una función por sen(nx), sube n y mira las áreas cancelarse**
>
> Elige $f$ en $[0,\pi]$ y mueve $n$. Arriba, $f(x)\operatorname{sen}nx$ con las áreas positivas y negativas; abajo, el valor de la integral para cada $n$. Arranca en la carpa con $n=3$: la lectura da $-2/9=-0{,}222222$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#04-lab-3

## El núcleo de Dirichlet y la demostración del teorema de convergencia para funciones suaves a trozos

¿Qué significa sumar la serie? Significa mirar $S_N(x)$ para $N$ grande. El paso clave es escribir $S_N$ como una sola integral.

**Definición 4.12** (función suave a trozos y núcleo de Dirichlet). Una función de período $2\pi$ es **suave a trozos** (*piecewise smooth*) si un período se parte en un número finito de tramos abiertos donde $f$ es $C^1$, y en los extremos de cada tramo $f$ y $f'$ tienen límites laterales finitos. Se escriben $f(x+)$ y $f(x-)$. El **núcleo de Dirichlet** (*Dirichlet kernel*) es

$$
D_N(u)=\tfrac12+\sum_{n=1}^{N}\cos nu .
$$

**Lema 4.13** (fórmula e integral del núcleo). Si $u$ no es múltiplo de $2\pi$,

$$
\begin{gathered}
D_N(u)\\
=\frac{\operatorname{sen}\big((N+\tfrac12)u\big)}{2\operatorname{sen}(u/2)} ,
\end{gathered}\tag{4.5}
$$

y $D_N(0)=N+\tfrac12$. Además $\int_0^{\pi}D_N=\int_{-\pi}^0D_N=\pi/2$.

**Demostración · [Lema 4.13](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-nucleo).** Por la fórmula de producto a suma, $2\operatorname{sen}\tfrac u2\cos nu=\operatorname{sen}(n+\tfrac12)u-\operatorname{sen}(n-\tfrac12)u$. Sumando desde $n=1$ hasta $N$ los términos intermedios se cancelan (suma **telescópica**, *telescoping sum*): queda $\operatorname{sen}(N+\tfrac12)u-\operatorname{sen}\tfrac u2$. Con el término $\tfrac12$, que aporta $2\operatorname{sen}\tfrac u2\cdot\tfrac12=\operatorname{sen}\tfrac u2$, sale $2\operatorname{sen}\tfrac u2\,D_N(u)=\operatorname{sen}(N+\tfrac12)u$. En $u=0$ se suma directo. La integral: $\int_0^\pi\cos nu\,du=0$ para $n\ge1$, así que solo queda $\int_0^\pi\tfrac12=\pi/2$; el otro lado es igual porque $D_N$ es par.

∎

*Diagrama: **El núcleo de Dirichlet.** Un pico cada vez más alto y estrecho, con oscilaciones laterales que no se apagan. El área total es siempre $\pi$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#04-diagrama-6))

**Lema 4.14** (la suma parcial como integral)

$$
\begin{gathered}
S_N(x)=\\
\frac1\pi\int_{-\pi}^{\pi}f(x+u)\\
\cdot D_N(u)\,du .
\end{gathered}\tag{4.6}
$$

**Demostración · [Lema 4.14](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-parcial).** Sustituye los coeficientes en $S_N$, con $t$ como variable de integración:

$$
\begin{gathered}
S_N(x)=\frac1\pi\int_{-\pi}^{\pi}f(t)\\
\cdot\Big[\tfrac12+\sum_{n=1}^{N}\big(\cos nt\cos nx\\
+\operatorname{sen}nt\operatorname{sen}nx\big)\Big]dt\\
=\frac1\pi\int_{-\pi}^{\pi}f(t)\,D_N(t-x)\,dt .
\end{gathered}
$$

Pon $u=t-x$. El integrando tiene período $2\pi$, así que se puede integrar sobre cualquier intervalo de ese largo, en particular $[-\pi,\pi]$.

∎

Leída así, $S_N(x)$ es un **promedio ponderado** de $f$ alrededor de $x$, con pesos $D_N/\pi$ que suman $1$. Los pesos se concentran cerca de $u=0$ pero también cambian de signo, y de ahí saldrá Gibbs.

**Teorema 4.15** (convergencia puntual (Dirichlet)). Si $f$ tiene período $2\pi$ y es suave a trozos, entonces para **cada** $x$

$$
\begin{gathered}\lim_{N\to\infty}S_N(x)\\=\frac{f(x+)+f(x-)}{2}.\end{gathered}\tag{4.7}
$$

En particular, $S_N(x)\to f(x)$ donde $f$ es continua.

**Demostración · [Teorema 4.15](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-convergencia).** La idea: restar el valor al que se quiere llegar, y lo que queda es una integral de Riemann-Lebesgue.

**Restar.** Como $\int_0^\pi D_N=\int_{-\pi}^0D_N=\pi/2$, se tiene $\tfrac12f(x+)=\frac1\pi\int_0^\pi f(x+)D_N$ y $\tfrac12f(x-)=\frac1\pi\int_{-\pi}^0f(x-)D_N$. Restando de la [(4.6)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#eq:edp04-parcial), con $p(u)=f(x+)$ si $u>0$ y $p(u)=f(x-)$ si $u<0$,

$$
\begin{aligned}S_N(x)&-\frac{f(x+)+f(x-)}2\\&=\frac1\pi\int_{-\pi}^{\pi}(f_x-p)\,D_N ,\end{aligned}
$$

con $f_x(u)=f(x+u)$. Con la [(4.5)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#eq:edp04-kernel), esto es

$$
\begin{gathered}\frac1\pi\int_{-\pi}^{\pi}g(u)\operatorname{sen}\big((N+\tfrac12)u\big)\,du,\\g(u)=\frac{f(x+u)-p(u)}{2\operatorname{sen}(u/2)} .\end{gathered}
$$

**$g$ es continua a trozos.** Lejos de $u=0$ el denominador no se anula en $[-\pi,\pi]$ (solo lo haría en $u=0$), así que $g$ hereda los tramos de $f$. En $u\to0^+$, el teorema del valor medio en $(x,x+u)$, con $f$ completada por $f(x+)$ en $x$, da $\big(f(x+u)-f(x+)\big)/u=f'(c)$ con $c\in(x,x+u)$, que tiende al límite lateral $f'(x+)$. Como $u/\big(2\operatorname{sen}(u/2)\big)\to1$, resulta $g(0+)=f'(x+)$, finito. Igual por la izquierda. Aquí, y solo aquí, se usa que $f$ es suave a trozos.

**Concluir.** Como $\operatorname{sen}(N+\tfrac12)u=\operatorname{sen}Nu\cos\tfrac u2+\cos Nu\operatorname{sen}\tfrac u2$, la integral es la suma de dos, $\int\big[g\cos\tfrac u2\big]\operatorname{sen}Nu$ y $\int\big[g\operatorname{sen}\tfrac u2\big]\cos Nu$. Las dos funciones entre corchetes son continuas a trozos, y por el [Lema 4.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-riemann-lebesgue) las dos integrales tienden a $0$.

∎

*Diagrama: **La demostración en seis pasos.** Bessel, Riemann-Lebesgue, el núcleo y el límite.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#04-diagrama-7))

**Observación 4.16** (la convergencia es local). Fuera de un entorno de $u=0$, el factor $1/\operatorname{sen}(u/2)$ está acotado y el lema mata la integral. Así que la convergencia en $x$ depende solo de $f$ **cerca** de $x$, aunque cada coeficiente mezcle toda la función.

**Ejemplo 4.17** (sumas famosas). La [(4.3)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#eq:edp04-rampa) con senos en $x=\pi/2$ da $\pi/2=2\big(1-\tfrac13+\tfrac15-\cdots\big)$, es decir $1-\tfrac13+\tfrac15-\cdots=\pi/4$. La segunda, en $x=0$, donde la extensión par es continua y vale $0$, da $\sum_{j\ge0}1/(2j+1)^2=\pi^2/8=1{,}233701$. En $x=\pi$, la serie de senos da $0$, que es el promedio de $\pi$ y $-\pi$.

Sin la hipótesis de suavidad a trozos el teorema falla: hay funciones solo continuas cuya serie diverge en algún punto (du Bois-Reymond, 1873). Ver el [cap. 5 de Análisis funcional](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html).

## El fenómeno de Gibbs

En la onda cuadrada, $S_N(x)\to\operatorname{sgn}x$ en cada punto $x\ne0,\pm\pi$. Pero la curva entera $S_N$ no se acerca a la onda: junto al salto se pasa siempre de largo. Wilbraham lo observó en 1848; Gibbs lo volvió a señalar en 1898 y 1899, y lleva su nombre: **fenómeno de Gibbs** (*Gibbs phenomenon*).

> **Laboratorio interactivo: Sintetizador de Fourier: dibuja una función periódica, sube el número de términos y mira el error y el sobresalto junto a cada salto**
>
> Elige una forma o dibuja la tuya en el panel superior y mueve $N$. Abajo, la ampliación junto a un salto (o donde el error es mayor). La lectura da los errores y, en la onda cuadrada, la altura del primer pico. Arranca con la onda cuadrada y $N=19$ (diez términos impares): $1{,}179814$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#04-lab-4

Para calcular el pico, mira la suma con $M$ términos impares, $S(x)=\frac4\pi\sum_{j<M}\operatorname{sen}(2j+1)x/(2j+1)$.

**Teorema 4.18** (el valor límite del primer pico). La suma $S$ tiene su primer máximo a la derecha del salto en $x_M=\pi/(2M)$, y

$$
\begin{gathered}\lim_{M\to\infty}S(x_M)\\=\frac2\pi\int_0^\pi\frac{\operatorname{sen}s}{s}\,ds\\=\tfrac2\pi\operatorname{Si}(\pi)=1{,}178980 .\end{gathered}\tag{4.8}
$$

**Demostración · [Teorema 4.18](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-gibbs).** Derivando la suma finita, $S'(x)=\frac4\pi\sum_{j<M}\cos(2j+1)x$. Con $2\operatorname{sen}x\cos(2j+1)x=\operatorname{sen}(2j+2)x-\operatorname{sen}2jx$, la suma es telescópica y $S'(x)=\dfrac{2\operatorname{sen}2Mx}{\pi\operatorname{sen}x}$. En $(0,\pi)$ es positiva hasta $x_M=\pi/(2M)$ y cambia de signo ahí: es el primer máximo. Como $S(0)=0$,

$$
\begin{gathered}
S(x_M)\\
=\frac2\pi\int_0^{x_M}\frac{\operatorname{sen}2Mt}{\operatorname{sen}t}\,dt\\
=\frac2\pi\int_0^\pi\frac{\operatorname{sen}s\,ds}{2M\operatorname{sen}(s/2M)},
\end{gathered}
$$

con $s=2Mt$. Cuando $M\to\infty$, $2M\operatorname{sen}(s/2M)\to s$ uniformemente en $[0,\pi]$; más precisamente, $\frac{s/2M}{\operatorname{sen}(s/2M)}\to1$ uniformemente, así que el integrando converge uniformemente a $\operatorname{sen}s/s$ y se puede pasar el límite dentro de la integral. $\operatorname{Si}$ es el **seno integral** (*sine integral*).

∎

El pico excede a $1$ en $0{,}178980$. El salto mide $2$, así que el **exceso es el $8{,}949\,\%$ del salto** (no del valor de la función). Con $M=10$, $100$ y $1000$ términos impares, el pico vale $1{,}179814$, $1{,}178988$ y $1{,}178980$: no baja, pero se acerca al salto, porque $x_M=\pi/(2M)$.

*Diagrama: **El pico se estrecha y no baja.** Con $10$ y $100$ términos, la misma altura.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#04-diagrama-8))

No contradice el teorema: cada $x$ fijo queda, tarde o temprano, a la derecha del pico. Lo que no hay es **convergencia uniforme** (*uniform convergence*): el error máximo no tiende a $0$. Lo mismo ocurre en cualquier salto de una función suave a trozos, con un exceso de aproximadamente $8{,}949\,\%$ de su altura (se enuncia; la idea es restar una onda que salte igual y deje una parte continua).

### Práctica (en la terminal): Medir el pico de Gibbs con 10, 100 y 1000 términos

Se usa la carpeta `edp` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html), con su entorno virtual. Actívalo.

```
# Windows
cd $HOME\edp
.venv\Scripts\activate

# macOS y Linux
cd ~/edp
source .venv/bin/activate
```

1. Guarda este programa como `gibbs.py`. Suma la serie de la onda cuadrada con $N$ términos impares y busca el primer máximo junto al salto.

```
import sys
import numpy as np
import matplotlib.pyplot as plt

sys.stdout.reconfigure(encoding="utf-8")

def suma(x, N):
    """Suma parcial de la onda cuadrada con N términos impares: sen x, sen 3x, ..."""
    n = 2 * np.arange(N) + 1
    return (4 / np.pi) * np.sum(np.sin(np.outer(x, n)) / n, axis=1)

fig, ejes = plt.subplots(3, 1, figsize=(7, 8), sharex=True)
for eje, N in zip(ejes, (10, 100, 1000)):
    x = np.linspace(0, 40 * np.pi / (2 * N), 4001)[1:]   # ventana pegada al salto
    s = suma(x, N)
    sube = np.flatnonzero((s[1:-1] > s[:-2]) & (s[1:-1] >= s[2:]))
    i = sube[0] + 1                                       # primer máximo local
    exceso = 100 * (s[i] - 1) / 2                         # el salto mide 2
    print(f"N={N:<5} pico en x={x[i]:.6f}  altura={s[i]:.6f}  exceso={exceso:.3f} % del salto")
    t = np.linspace(0, 0.4, 4000)
    eje.plot(t, suma(t, N))
    eje.axhline(1, color="gray", linestyle="--")
    eje.axhline(1.178980, color="green", linestyle=":")
    eje.set_title(f"N = {N} términos")

s_10 = suma(np.array([np.pi / 2]), 1000)[0]
print(f"lejos del salto, x=pi/2 con 1000 términos: {s_10:.6f}")
ejes[-1].set_xlabel("x")
plt.tight_layout()
plt.savefig("gibbs.png", dpi=120)
plt.show()
```

2. Ejecútalo.

```
python gibbs.py
```

En esta máquina imprimió:

```
N=10    pico en x=0.157080  altura=1.179814  exceso=8.991 % del salto
N=100   pico en x=0.015708  altura=1.178988  exceso=8.949 % del salto
N=1000  pico en x=0.001571  altura=1.178980  exceso=8.949 % del salto
lejos del salto, x=pi/2 con 1000 términos: 0.999682
```

**Qué observar:** el pico no baja de cerca del $9\,\%$ del salto, aunque se estrecha (su posición se divide por diez cada vez); lejos del salto, en cambio, la suma sí se acerca a $1$.

## Continuidad, derivación e integración término a término, y su uso en la separación de variables

¿Cuándo es legítimo derivar o integrar una serie como si fuera una suma finita? Primero, cuándo converge bien.

**Teorema 4.19** (convergencia uniforme). Si $f$ tiene período $2\pi$, es **continua** y suave a trozos, su serie de Fourier converge a $f$ uniformemente y además $\sum(|a_n|+|b_n|)<\infty$.

**Demostración · [Teorema 4.19](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-uniforme).** Sean $a'_n,b'_n$ los coeficientes de $f'$, que es continua a trozos. Integrando por partes en cada tramo, los términos de borde se cancelan porque $f$ es continua y periódica: $a'_n=n\,b_n$ y $b'_n=-n\,a_n$. Entonces, por la desigualdad de Cauchy-Schwarz para sumas,

$$
\begin{aligned}&\sum_{n\le N}\big(|a_n|+|b_n|\big)\\&=\sum_{n\le N}\frac{|a'_n|+|b'_n|}{n}\\&\le\sqrt{\sum 2(a_n'^2+b_n'^2)}\,\sqrt{\sum\frac1{n^2}} .\end{aligned}
$$

El primer factor está acotado por Bessel aplicado a $f'$, y el segundo por $\sum1/n^2<\infty$. Así las sumas quedan acotadas. Como $|a_n\cos nx+b_n\operatorname{sen}nx|\le|a_n|+|b_n|$, el **criterio M de Weierstrass** (*Weierstrass M-test*) da convergencia uniforme, y el límite es $f$ por el [Teorema 4.15](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-convergencia).

∎

**Teorema 4.20** (derivación término a término). Si $f$ tiene período $2\pi$, es continua, suave a trozos, y $f'$ también es suave a trozos, entonces

$$
\begin{gathered}\frac{f'(x+)+f'(x-)}2=\\\sum_{n=1}^{\infty}n\,b_n\cos nx\\-\sum_{n=1}^{\infty}n\,a_n\operatorname{sen}nx\end{gathered}\tag{4.9}
$$

para cada $x$: la serie derivada término a término es la serie de $f'$ y converge así.

**Demostración · [Teorema 4.20](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-derivar).** El coeficiente constante de $f'$ es $\frac1{2\pi}\int_{-\pi}^{\pi}f'=\frac{f(\pi)-f(-\pi)}{2\pi}=0$, porque $f$ es continua y periódica. Los demás son $a'_n=nb_n$ y $b'_n=-na_n$, de la demostración anterior. Así la serie derivada es exactamente la serie de Fourier de $f'$, y a $f'$ se le aplica el [Teorema 4.15](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-convergencia).

∎

La continuidad es imprescindible. Para series de senos en $[0,L]$ se traduce así.

**Corolario 4.21** (cuándo derivar una serie de senos o de cosenos). Sea $f$ continua y suave a trozos en $[0,L]$, con $f'$ suave a trozos. Su serie de **cosenos** se puede derivar siempre; la de **senos**, solo si $f(0)=f(L)=0$.

**Demostración · [Corolario 4.21](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-senos).** La extensión par de $f$ es continua sin más condiciones; la impar lo es exactamente cuando $f(0)=f(L)=0$. Con eso se aplica el [Teorema 4.20](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-derivar). Si no se cumple, integrando por partes,

$$
\begin{aligned}
b_n={}&\frac{2}{n\pi}\big(f(0)-(-1)^nf(L)\big)\\
&+\frac{2}{n\pi}\int_0^Lf'\cos\frac{n\pi x}{L}\,dx .
\end{aligned}
$$

La última integral tiende a $0$ (Riemann-Lebesgue). Entonces $nb_n$ no tiende a $0$ para los $n$ de alguna paridad, y los coeficientes de la serie derivada no pueden ser los de una función continua a trozos.

∎

**Ejemplo 4.22** (derivar la onda cuadrada). Derivando la [(4.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#eq:edp04-cuadrada) con $M$ términos sale $\frac4\pi\sum_{j<M}\cos(2j+1)x=\frac{2\operatorname{sen}2Mx}{\pi\operatorname{sen}x}$. La derivada verdadera es $0$ fuera de los saltos, pero en $x=\pi/4$ esta suma vale $0{,}900$, $0$, $-0{,}900$ o $0$ según $M$: no converge. En el salto, $x=0$, vale $4M/\pi$: se dispara.

*Diagrama: **Derivar una serie continua y una con saltos.** Arriba, la derivada de una función continua converge; abajo, la de una con saltos no.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#04-diagrama-10))

> **Laboratorio interactivo: Derivar término a término: deriva la serie de una función continua con esquinas y la de una con saltos, y mira cuándo converge**
>
> Elige la función y $N$. Arriba, $f$ y su suma parcial; en medio, la derivada verdadera y la serie derivada; abajo, el valor de la serie derivada en el punto $x_0$ (muévelo) a medida que crece $N$. Arranca en la carpa (extensión impar).
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#04-lab-5

*Diagrama: **¿Puedo derivar término a término?** La pregunta por hacerse antes de derivar.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#04-diagrama-9))

**Integrar**, en cambio, siempre se puede, aunque la serie no converja.

**Teorema 4.23** (integración término a término). Si $f$ tiene período $2\pi$ y es continua a trozos, entonces, uniformemente en $x$,

$$
\begin{gathered}\int_0^xf=a_0x\\+\sum_{n=1}^{\infty}\frac{a_n}{n}\operatorname{sen}nx\\+\sum_{n=1}^{\infty}\frac{b_n}{n}(1-\cos nx).\end{gathered}\tag{4.10}
$$

**Demostración · [Teorema 4.23](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-integrar).** $F(x)=\int_0^x(f-a_0)$ es continua, suave a trozos y de período $2\pi$ (porque $f-a_0$ tiene promedio $0$). Por el [Teorema 4.19](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-uniforme), su serie converge uniformemente a $F$. Integrando por partes, sus coeficientes son $A_n=-b_n/n$ y $B_n=a_n/n$. Como $F(0)=0=A_0+\sum A_n$, es $A_0=\sum b_n/n$. Sumando, $F(x)=\sum\big[a_n\operatorname{sen}nx+b_n(1-\cos nx)\big]/n$, y $\int_0^xf=a_0x+F(x)$.

∎

**Uso en la separación de variables.** En el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html), $u=\sum b_ne^{-kn^2t}\operatorname{sen}nx$ resuelve la ecuación para $t>0$, donde todo converge deprisa. Si el dato $f$ es continuo, suave a trozos y vale $0$ en los extremos, el [Teorema 4.19](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-uniforme) aplicado a su extensión impar dice que $\sum|b_n|<\infty$. Entonces $|u(x,t)-f(x)|\le\sum|b_n|\big(1-e^{-kn^2t}\big)$, y la serie de la derecha tiende a $0$ cuando $t\to0^+$: los primeros términos tienden a $0$ y la cola ya es pequeña. Es decir, **$u$ toma el dato de forma continua y uniforme**.

## Lo que sigue: la convergencia en media y Parseval como geometría de un espacio de Hilbert están en Análisis funcional

Con saltos no hay convergencia uniforme, pero sí en otro sentido: la **convergencia en media** (*mean-square convergence*), $\int(f-S_N)^2\to0$. El área del error, al cuadrado, se va a cero aunque el pico de Gibbs siga ahí.

**Teorema 4.24** (convergencia en media y Parseval). Si $f$ es continua a trozos y de período $2\pi$, entonces $\int_{-\pi}^{\pi}(f-S_N)^2\to0$, y la desigualdad de Bessel es una igualdad:

$$
\begin{aligned}
&2a_0^2\\
&+\sum_{n=1}^{\infty}(a_n^2+b_n^2)\\
&=\frac1\pi\int_{-\pi}^{\pi}f^2\,dx .
\end{aligned}\tag{4.11}
$$

**Demostración · [Teorema 4.24](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-parseval).** Primero, $S_N$ es la mejor aproximación en media: $f-S_N$ es ortogonal a $1,\cos nx,\operatorname{sen}nx$ con $n\le N$, así que para cualquier combinación $T$ de ellas $\int(f-T)^2=\int(f-S_N)^2+\int(S_N-T)^2$.

Segundo, dado $\varepsilon>0$, hay una $g$ continua, suave a trozos y periódica con $\int(f-g)^2<\varepsilon^2$: en cada tramo, una poligonal que pasa por puntos de $f$ muy juntos, y en trocitos diminutos alrededor de los saltos, un segmento que une un lado con el otro. Tercero, por la mejor aproximación y la desigualdad triangular para $\|h\|=(\int h^2)^{1/2}$,

$$
\begin{aligned}
&\|f-S_N\|\\
&\quad\le\|f-S_Ng\|\\
&\quad\le\|f-g\|+\|g-S_Ng\| ,
\end{aligned}
$$

donde $S_Ng$ es la suma parcial de $g$. El último término tiende a $0$ porque la serie de $g$ converge uniformemente ([Teorema 4.19](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#edp04-uniforme)). Así $\limsup\|f-S_N\|\le\varepsilon$, y como $\varepsilon$ era arbitrario el límite es $0$. Por la demostración de Bessel, $\int(f-S_N)^2$ es $\int f^2$ menos $\pi\big(2a_0^2+\sum_{n\le N}(a_n^2+b_n^2)\big)$: que tienda a $0$ es la igualdad.

∎

Para la onda cuadrada, la [(4.11)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#eq:edp04-parseval) dice $\frac{16}{\pi^2}\sum1/(2j+1)^2=2$, de nuevo $\pi^2/8$.

Con esto se cumple la promesa del cap. 3 sobre el dato con saltos, como el escalón: si $f$ es continua a trozos en $[0,\pi]$, $\int_0^\pi(u(x,t)-f)^2\to0$ cuando $t\to0^+$. Aplicando el teorema a la extensión impar, $\int_0^\pi(u-f)^2=\frac\pi2\sum b_n^2\big(1-e^{-kn^2t}\big)^2$ (se calcula con sumas parciales, que convergen en media), y esta suma tiende a $0$ por el mismo argumento de cabeza y cola, porque $\sum b_n^2<\infty$.

La [(4.11)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#eq:edp04-parseval) es el teorema de Pitágoras con infinitas coordenadas. La geometría completa, en el espacio $L^2$ de funciones de cuadrado integrable, con un sistema ortogonal **completo** (*complete*), se desarrolla en [Espacios de Hilbert](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html). Por otra vía, Carleson demostró en 1966 que para toda $f$ de $L^2$ la serie converge en casi todo punto.

> **En la práctica.** **Lo que hace tu teléfono.** La [transformada rápida de Fourier](https://numpy.org/doc/stable/reference/routines.fft.html) (*fast Fourier transform*, FFT) calcula en muy poco tiempo los coeficientes de una señal muestreada; `numpy.fft` la trae, igual que la biblioteca [FFTW](https://www.fftw.org/) (*Fastest Fourier Transform in the West*, así bautizada por sus autores). Los formatos [JPEG](https://en.wikipedia.org/wiki/JPEG) (*Joint Photographic Experts Group*, de fotos) y [MP3](https://en.wikipedia.org/wiki/MP3) (*MPEG-1 Audio Layer III*, de sonido) usan series de cosenos sobre bloques de imagen o de sonido y descartan lo que casi no pesa; si se descartan demasiadas frecuencias, junto a los bordes bruscos aparecen ondulaciones parientes de Gibbs. Contra ellas, los filtros suavizan los últimos coeficientes en vez de cortarlos de golpe (ver [σ-aproximación](https://en.wikipedia.org/wiki/Sigma_approximation)).

## Ejercicios

**Ejercicio 4.1** ★☆☆. Escribe las series de senos y de cosenos del escalón $f=1$ en $[0,\pi]$. ¿Por qué una tiene un solo término?

**Pista.** Piensa qué función periódica es cada extensión.

**Solución.** La extensión par es la constante $1$: la serie de cosenos es $a_0=1$ y nada más. La impar es la onda cuadrada: $1\sim\frac4\pi\sum\operatorname{sen}(2j+1)x/(2j+1)$ en $(0,\pi)$.

**Ejercicio 4.2** ★☆☆. En el anillo, el dato vale $1$ si $x\in(0,\pi)$ y $0$ si $x\in(-\pi,0)$. Halla su serie y di a qué converge en $x=0$.

**Pista.** $f=\tfrac12+\tfrac12\operatorname{sgn}x$.

**Solución.** $f\sim\frac12+\frac2\pi\sum\operatorname{sen}(2j+1)x/(2j+1)$: $a_0=\tfrac12$ es el promedio y $b_n=2/(\pi n)$ con $n$ impar. En $x=0$ todos los senos valen $0$, así que la suma es $\tfrac12$, el promedio de los límites laterales.

**Ejercicio 4.3** ★★☆. Desarrolla $f(x)=x^2$ en $(-\pi,\pi)$ y obtén $\sum1/n^2$ y $\sum(-1)^{n+1}/n^2$.

**Pista.** $f$ es par. Integra por partes dos veces y evalúa en $x=\pi$ y en $x=0$.

**Solución.** $a_0=\pi^2/3$ y $a_n=4(-1)^n/n^2$. La extensión periódica es continua, así que la serie converge a $f$ en todo punto. En $x=\pi$: $\pi^2=\frac{\pi^2}3+4\sum\frac1{n^2}$, luego $\sum1/n^2=\pi^2/6$. En $x=0$: $\sum(-1)^{n+1}/n^2=\pi^2/12$.

**Ejercicio 4.4** ★★☆. Halla la serie de cosenos de $\operatorname{sen}x$ en $[0,\pi]$. ¿Converge uniformemente? ¿Se puede derivar término a término?

**Pista.** La extensión par es $|\operatorname{sen}x|$, continua.

**Solución.** $a_0=2/\pi$; $a_n=-\dfrac{4}{\pi(n^2-1)}$ si $n$ es par y $0$ si es impar. La extensión $|\operatorname{sen}x|$ es continua y suave a trozos: converge uniformemente. Como $f'$ también es suave a trozos, se puede derivar; la serie derivada converge a $\cos x$ en $(0,\pi)$ y a $0$, el promedio de $\pm1$, en $0$ y $\pi$.

**Ejercicio 4.5** ★★☆. Demuestra que si $f$ es de período $2\pi$ y $C^2$, entonces $|a_n|,|b_n|\le C/n^2$, y concluye que la serie converge uniformemente.

**Pista.** Integra por partes dos veces.

**Solución.** Los términos de borde se cancelan por periodicidad y $a_n=-\frac1{n^2\pi}\int f''\cos nx$, así que $|a_n|\le C/n^2$ con $C=\frac1\pi\int|f''|$; igual $b_n$. Como $\sum1/n^2<\infty$, Weierstrass da convergencia uniforme.

**Ejercicio 4.6** ★★☆. Integra término a término la [(4.3)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#eq:edp04-rampa) de senos para obtener la serie de $x^2$ en $(-\pi,\pi)$.

**Pista.** Aplica [(4.10)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html#eq:edp04-integral) a $f=x$ y usa $\sum(-1)^{n+1}/n^2=\pi^2/12$.

**Solución.** $a_0=0$, $a_n=0$, $b_n=2(-1)^{n+1}/n$. Entonces $x^2/2=\sum b_n(1-\cos nx)/n=2\sum\frac{(-1)^{n+1}}{n^2}-2\sum\frac{(-1)^{n+1}}{n^2}\cos nx$. El primer sumando es $\pi^2/6$, y $x^2=\frac{\pi^2}3+4\sum\frac{(-1)^n}{n^2}\cos nx$.

**Ejercicio 4.7** ★★★. Demuestra la desigualdad de Wirtinger usada en el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html): si $w$ es continua, con $w'$ continua a trozos y $w(0)=w(\pi)=0$, entonces $\int_0^\pi w^2\le\int_0^\pi w'^2$. ¿Cuándo hay igualdad?

**Pista.** Extiende $w$ de forma impar y usa Parseval con $w$ y con $w'$.

**Solución.** La extensión impar es continua y periódica; su derivada es continua a trozos y, integrando por partes, sus coeficientes de coseno son $n\,b_n$ (promedio $0$). Por Parseval en la extensión, $\int_0^\pi w^2=\frac\pi2\sum b_n^2$ y $\int_0^\pi w'^2=\frac\pi2\sum n^2b_n^2$. Como $n^2\ge1$ sale la desigualdad; hay igualdad si solo $b_1\ne0$, es decir $w=c\operatorname{sen}x$.

**Ejercicio 4.8** ★★★. Para la sierra $f=x$ en $(-\pi,\pi)$, calcula el límite de la altura del primer pico junto a $x=\pi$ y comprueba que el exceso es el $8{,}949\,\%$ del salto.

**Pista.** Pon $x=\pi-t$ y usa el núcleo de Dirichlet: $\sum_{n\le N}\cos ns=D_N(s)-\tfrac12$.

**Solución.** $S_N(\pi-t)=2\sum_{n\le N}\frac{\operatorname{sen}nt}{n}=\int_0^t\Big(\frac{\operatorname{sen}(N+\frac12)s}{\operatorname{sen}(s/2)}-1\Big)ds$. Su primer máximo está cerca de $t=\pi/(N+\tfrac12)$; con $v=(N+\tfrac12)s$ y el mismo paso al límite de Gibbs, tiende a $2\operatorname{Si}(\pi)=3{,}703874$. Excede a $\pi$ en $0{,}562281$, y el salto mide $2\pi$: $0{,}562281/(2\pi)=0{,}08949$.

## Con la IA

### Prompt para la IA: Ponme a prueba con el teorema de convergencia

```
Dame una función de período 2π definida a trozos y pídeme que diga a qué valor converge su serie en tres puntos, uno de ellos un salto, y si la convergencia es uniforme. No respondas antes de que yo justifique cada respuesta; luego señala la hipótesis que haya usado mal.
```

### Prompt para la IA: Desarma la demostración

```
Quiero reconstruir la demostración del teorema de convergencia para funciones suaves a trozos. Pídeme un paso a la vez (núcleo de Dirichlet, resta, continuidad de g, Riemann-Lebesgue) y pregúntame en cada uno dónde usé una hipótesis. No escribas el paso por mí.
```

## La idea clave

La serie de Fourier es una proyección sobre funciones ortogonales, y Dirichlet la sumó convirtiendo la suma parcial en un promedio con un núcleo que se concentra cerca del punto. La suavidad decide la velocidad de los coeficientes y lo que se puede hacer con la serie. **Una función suave a trozos es la suma de su serie de Fourier en cada punto de continuidad, y el promedio de los límites laterales en cada salto.**

## Pruébate

### Pruébate

- **¿Qué es $a_0$ en este curso?**
  Respuesta: El promedio de $f$ en un período.
- **¿Qué serie resulta de la extensión impar de un dato en $[0,L]$?**
  Respuesta: Una serie de senos.
- **¿Qué dice Riemann-Lebesgue?**
  Respuesta: Que los coeficientes de una función continua a trozos tienden a cero.
- **¿A qué converge la serie en un salto?**
  Respuesta: Al promedio de los dos límites laterales.
- **¿Desaparece el pico de Gibbs al subir $N$?**
  Respuesta: No: se acerca al salto y mantiene un exceso de $8{,}949\,\%$ del salto.
- **¿Cuándo se puede derivar una serie de senos término a término?**
  Respuesta: Cuando $f$ es continua y suave a trozos, $f'$ también, y $f(0)=f(L)=0$.
- **¿Se puede integrar una serie que no converge?**
  Respuesta: Sí: integrada término a término converge uniformemente si $f$ es continua a trozos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo calcula la FFT los coeficientes en tiempo proporcional a $N\log N$?
   Pista: busca «Cooley-Tukey algorithm».
2. ¿Qué son las medias de Fejér y por qué no muestran Gibbs?
   Pista: busca «Fejér kernel Cesàro summation».
3. ¿Cómo se construye una función continua cuya serie de Fourier diverge en un punto?
   Pista: busca «du Bois-Reymond continuous function divergent Fourier series».
4. ¿Qué calculaba el analizador armónico de Michelson y cómo lo hacía con palancas y resortes?
   Pista: busca «Michelson harmonic analyzer».

## Para saber más

### Para saber más

- [Fourier series](https://en.wikipedia.org/wiki/Fourier_series) · definiciones, convergencia y ejemplos, en inglés
- [Convergence of Fourier series](https://en.wikipedia.org/wiki/Convergence_of_Fourier_series) · qué se sabe según la regularidad de la función, en inglés
- [Gibbs phenomenon](https://en.wikipedia.org/wiki/Gibbs_phenomenon) · historia y cálculo del sobresalto, en inglés
- [DLMF, sección 1.8](https://dlmf.nist.gov/1.8) · Digital Library of Mathematical Functions: fórmulas y teoremas de series de Fourier del instituto de estándares de Estados Unidos, en inglés
- [Fourier Analysis (MIT OpenCourseWare)](https://ocw.mit.edu/courses/18-103-fourier-analysis-fall-2013/) · curso con notas, en inglés
- [Joseph Fourier en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Fourier/) · la memoria de 1807 y su recepción, en inglés
- [Dirichlet en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Dirichlet/) · el primer resultado de convergencia, en inglés
