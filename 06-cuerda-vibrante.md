---
titulo: "La ecuación de ondas y la cuerda vibrante"
curso: "Ecuaciones en derivadas parciales"
posicion: "Capítulo 06 de 13"
url: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La ecuación de ondas y la cuerda vibrante

*Pulsas una cuerda de guitarra y suena una nota, con un color que cambia según dónde la toques. Este capítulo deduce la ecuación que la gobierna a partir de la segunda ley de Newton, la resuelve con modos normales, compara pulsar con golpear y demuestra que la energía se conserva y que la solución es única. Termina con la misma ecuación en una membrana.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html.

El material de Matemática está en proceso de curado: puede tener errores.

Pulsa una cuerda de guitarra y mírala de cerca: se vuelve una mancha borrosa con forma de huso, y de ella sale una nota. Apriétala más con la clavija y la nota sube. Cambia a una cuerda más gruesa y baja. Tócala cerca del puente y suena metálica; tócala sobre la boca y suena redonda. Todo eso cabe en una sola ecuación y en sus soluciones.

La incógnita es el **desplazamiento** $u(x,t)$: cuánto se ha apartado de su posición de reposo el punto $x$ de la cuerda en el instante $t$. A diferencia de la barra del [cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html), que se enfría y olvida, la cuerda oscila y conserva lo que se le dio. Las marcas de las figuras son las del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html): guiones grises para el dato inicial, azul grueso para la solución, naranja para una aproximación o una comparación.

## La deducción: tensión, masa y ángulos pequeños

Antes de escribir ecuaciones, apuesta. Una cuerda se afina con tres cosas: la **tensión** $T$ (la fuerza con la que está estirada, en newtons), el **largo** $L$ (en metros) y la **densidad lineal** $\mu$ (la masa por metro, en kg/m). Cuando una nota sube una **octava**, su frecuencia se duplica.

> **Laboratorio interactivo: Afinar: mueve tensión, largo y densidad, y predice qué cambio sube una octava**
>
> La cuerda de referencia suena a 110 Hz. Elige por cuánto habría que multiplicar la tensión, el largo y la densidad (cada uno por separado) para que suene una octava más arriba, y pulsa «Apostar y ver». Después aparecen los deslizadores, la frecuencia y el sonido. El sonido solo empieza cuando pulsas un botón.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#06-lab-1

> **Imagínalo así.** Piensa en una fila de cuentas unidas por elásticos estirados. Si levantas una, sus vecinas tiran de ella hacia abajo, y al bajar arrastra a las siguientes. Cada cuenta solo nota a las que tiene al lado. Una cuerda es esa fila con infinitas cuentas infinitamente juntas.

Para escribir la ley, hay que decir qué se supone. La cuerda se mueve solo en un plano y solo en vertical. Es perfectamente **flexible**: no opone resistencia a doblarse, así que la fuerza que un trozo ejerce sobre el siguiente es tangente a la cuerda y de módulo $T$. Y las pendientes son pequeñas, $|u_x|\ll1$: la cuerda casi no cambia de largo y $T$ se puede tomar constante.

*Diagrama: **Las fuerzas sobre un trozo.** En cada extremo del tramo $[a,b]$ tira una fuerza de módulo $T$ tangente a la cuerda. Solo sus partes verticales, $T\operatorname{sen}\theta$, aceleran el trozo hacia arriba o hacia abajo.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#06-diagrama-1))

**Teorema 6.1** (ecuación de la cuerda). Con las hipótesis anteriores, y con una fuerza externa vertical $F(x,t)$ por unidad de longitud, el desplazamiento de una cuerda suave cumple, despreciando términos de orden $u_x^2$,

$$
\mu\,u_{tt}=T\,u_{xx}+F .
$$

Sin fuerzas externas es la **ecuación de ondas** (*wave equation*) $u_{tt}=c^2u_{xx}$ con $c=\sqrt{T/\mu}$.

**Demostración · [Teorema 6.1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#edp06-cuerda).** Toma el trozo $a\le x\le b$. Su **cantidad de movimiento** vertical (masa por velocidad) es $\int_a^b\mu\,u_t\,dx$. La segunda ley de Newton dice que su derivada es la suma de las fuerzas verticales: las de los dos extremos y la externa. Si $\theta$ es el ángulo de la cuerda con la horizontal, $\tan\theta=u_x$. El trozo de la derecha tira en $b$ con componente vertical $T\operatorname{sen}\theta(b)$, y el de la izquierda tira en $a$ hacia el otro lado, con $-T\operatorname{sen}\theta(a)$. Entonces

$$
\begin{aligned}\frac{d}{dt}\int_a^b\mu\,u_t\,dx&=T\big[\operatorname{sen}\theta\big]_a^b\\&\quad+\int_a^bF\,dx .\end{aligned}
$$

Ahora entran los **ángulos pequeños**: $\operatorname{sen}\theta=u_x/\sqrt{1+u_x^2}$, que difiere de $u_x$ en términos de orden $u_x^3$. Las componentes horizontales, $T\cos\theta$, difieren de $T$ en orden $u_x^2$, así que se cancelan entre sí y no hay movimiento horizontal que estudiar. Al sustituir,

$$
\begin{aligned}\int_a^b\mu\,u_{tt}\,dx\\=\int_a^b&(T\,u_{xx}+F)\,dx,\end{aligned}
$$

donde se usó $T[u_x]_a^b=\int_a^bT\,u_{xx}\,dx$. Vale para **todo** tramo y los integrandos son continuos, así que son iguales en cada punto.

∎

Las unidades cuadran: $T$ está en newtons (kg·m/s²) y $\mu$ en kg/m, así que $T/\mu$ está en m²/s². Es una velocidad al cuadrado; $c$ es la **velocidad de la onda** (*wave speed*), la rapidez con la que se mueve una perturbación a lo largo de la cuerda. Más tensión, más rápida; más masa por metro, más lenta.

$$
u_{tt}=c^2\,u_{xx}.\tag{6.1}
$$

La lectura de [(6.1)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#eq:edp06-onda) es la de Newton: la **aceleración** $u_{tt}$ es proporcional a la **curvatura** $u_{xx}$. Donde la cuerda hace una panza hacia abajo ($u_{xx}>0$), la tiran hacia arriba.

**Observación 6.2** (La galería). **La cuerda** (entra aquí; vuelve en los caps. [7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html) y [12](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html)) es [(6.1)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#eq:edp06-onda) en $[0,\pi]$ con $c=1$ y extremos fijos; el dato típico es pulsada en $p$ con altura $1$. Su versión real es una guitarra de $0{,}65$ m que suena a $110$ Hz.

### Cuánto de pequeños

La deducción cambió $\operatorname{sen}\theta$ por $\tan\theta=u_x$. El error depende de la **pendiente**, no de la altura por sí sola. Con pendiente $0{,}1$, $\tan\theta$ se pasa de $\operatorname{sen}\theta$ en un $0{,}499\,\%$; con $0{,}5$, en un $11{,}803\,\%$; con $1$ (una cuerda a 45°), en un $41{,}421\,\%$.

*Diagrama: **Seno contra tangente.** Las dos curvas coinciden cerca de cero y se separan cuando la pendiente crece. La tabla de la derecha da cuánto se pasa la tangente.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#06-diagrama-2))

Hay un segundo efecto que la hipótesis esconde: una cuerda real se **estira** al deformarse, su tensión sube y la nota sube con ella. En una cuerda de acero, con mucha rigidez al estiramiento frente a su tensión, este efecto puede pesar más que el anterior. El laboratorio deja ver los dos.

> **Laboratorio interactivo: Los ángulos pequeños: aumenta la amplitud y mira cuándo la cuerda real se separa de la lineal**
>
> La cuerda azul obedece la ecuación lineal. La naranja conserva $\operatorname{sen}\theta$ y, si subes el último deslizador, además aumenta su tensión al estirarse. Ese deslizador es $\kappa=ES/T$, un número sin unidades: la rigidez al estiramiento ($E$, el módulo de Young del material, *Young's modulus*, en pascales, por $S$, el área de la sección de la cuerda) comparada con la tensión $T$ en reposo. Arranca con amplitud pequeña: las dos se mueven juntas. Sube la amplitud, o el número de modo, y mira cómo se desfasan. El tope de la amplitud deja la pendiente en $1$ como máximo.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#06-lab-2

## Cuerda finita con extremos fijos y otras condiciones de contorno

La ecuación de ondas tiene dos derivadas en $t$, así que pide **dos datos iniciales**: la forma $u(x,0)=f(x)$ y la velocidad $u_t(x,0)=g(x)$, como un proyectil pide posición y velocidad. En los extremos hace falta una condición en cada uno.

*Diagrama: **Tres maneras de sujetar un extremo.** Fijo, en un anillo que desliza sin roce, o unido a un resorte. Cada dibujo lleva su condición.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#06-diagrama-3))

- **Extremo fijo** (*fixed end*, Dirichlet): $u=0$, como en el puente de una guitarra.
- **Extremo libre** (*free end*, Neumann): $u_x=0$. Un anillo sin masa desliza por una varilla vertical sin roce; como nada puede empujarlo en vertical, la componente $T\,u_x$ de la tensión debe ser cero.
- **Extremo elástico** (*elastic end*, Robin): el anillo tiene un resorte de constante $\kappa$ (newtons por metro). En $x=L$, $T\,u_x(L,t)=-\kappa\,u(L,t)$; en $x=0$, con la normal exterior hacia la izquierda, $T\,u_x(0,t)=\kappa\,u(0,t)$.
- **Extremo movido**: $u(0,t)=h(t)$, como sacudir la punta de una soga. Los bordes que cambian se tratan en el [cap. 11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html); la cuerda sin fin o con un solo extremo, en el [cap. 7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html).

El problema principal es, entonces,

$$
\begin{gathered}
u_{tt}=c^2u_{xx},\\
0<x<\pi,\ \ t>0,\\
u(0,t)=u(\pi,t)=0,\\
u(x,0)=f(x),\\
u_t(x,0)=g(x).
\end{gathered}\tag{6.2}
$$

Se resuelve separando variables, como en el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html). Con $u=X(x)\,T(t)$ queda $-X''=\lambda X$ con $X(0)=X(\pi)=0$, así que $\lambda=n^2$ y $X=\operatorname{sen}nx$. El tiempo cambia: ahora es $T''+c^2n^2T=0$, un oscilador, y no un decaimiento.

**Teorema 6.3** (modos de la cuerda). Para cada $n\ge1$ las funciones $\operatorname{sen}nx\cos nct$ y $\operatorname{sen}nx\operatorname{sen}nct$ cumplen la ecuación de ondas y los extremos fijos. Toda combinación

$$
\begin{gathered}u_n=T_n(t)\operatorname{sen}nx,\\T_n=b_n\cos nct+B_n\operatorname{sen}nct\end{gathered}
$$

es la solución con dato $f=b_n\operatorname{sen}nx$ y $g=ncB_n\operatorname{sen}nx$.

**Demostración · [Teorema 6.3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#edp06-modos).** Derivando dos veces, $(u_n)_{tt}=-n^2c^2u_n$ y $(u_n)_{xx}=-n^2u_n$, luego $(u_n)_{tt}=c^2(u_n)_{xx}$. El factor $\operatorname{sen}nx$ se anula en $0$ y en $\pi$. En $t=0$ queda $u_n=b_n\operatorname{sen}nx$ y $(u_n)_t=ncB_n\operatorname{sen}nx$. Que no hay otra solución con esos datos es [Teorema 6.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#edp06-unicidad).

∎

La superposición suma estos modos:

$$
\begin{gathered}u=\sum_{n=1}^\infty T_n(t)\operatorname{sen}nx,\\T_n=b_n\cos nct+B_n\operatorname{sen}nct .\end{gathered}\tag{6.3}
$$

Aquí $b_n=\frac2\pi\int_0^\pi f\operatorname{sen}nx\,dx$ y $B_n=\frac{2}{\pi nc}\int_0^\pi g\operatorname{sen}nx\,dx$: los coeficientes de senos de la forma y de la velocidad, este último dividido por $nc$.

**Teorema 6.4** (cuándo la serie es solución). Si $\sum n^2\big(|b_n|+|B_n|\big)<\infty$, la serie [(6.3)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#eq:edp06-serie) tiene derivadas continuas hasta el segundo orden y resuelve [(6.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#eq:edp06-problema). Si solo $\sum\big(|b_n|+|B_n|\big)<\infty$, la serie define una función continua que vale cero en los extremos.

**Demostración · [Teorema 6.4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#edp06-serie-clasica).** El término $n$-ésimo y sus derivadas de orden $1$ y $2$ están acotados en todo $(x,t)$ por $C\,n^2(|b_n|+|B_n|)$, con $C=\max(1,c,c^2)$. Por el criterio M de Weierstrass, las series de esas derivadas convergen uniformemente, así que se puede [derivar término a término](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html) y cada término ya cumple la ecuación. La segunda afirmación es el mismo criterio sin derivar.

∎

A diferencia del calor, aquí no hay un factor que apague los modos altos: la suavidad de la solución es la de los datos, y el tiempo no la mejora. Con otros extremos cambian las autofunciones (*eigenfunctions*). Con los dos libres son $\cos nx$ y aparece $n=0$, con $a_0+b_0t$: la cuerda entera puede desplazarse a velocidad constante. Con uno fijo y otro libre son $\operatorname{sen}(n-\tfrac12)x$.

## Modos normales, frecuencias y armónicos

Un **modo normal** (*normal mode*) es una solución en la que toda la cuerda oscila con la misma frecuencia: la forma $\operatorname{sen}nx$ no cambia, solo se infla y se desinfla. Por eso se llama **onda estacionaria** (*standing wave*). Los puntos que nunca se mueven son los **nodos**, y el modo $n$ tiene $n-1$ en el interior.

*Diagrama: **Los cuatro primeros modos.** La envolvente (la forma en los dos extremos de la oscilación) del modo $n$ tiene $n$ vientres y $n-1$ nodos interiores, los puntos marcados.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#06-diagrama-4))

Para una cuerda de largo $L$ se cambia $x$ por $\pi x/L$. El modo $n$ es $\operatorname{sen}(n\pi x/L)$ y oscila con

$$
\begin{gathered}\omega_n=\frac{n\pi c}{L},\\f_n=\frac{\omega_n}{2\pi}=\frac{n}{2L}\sqrt{\frac T\mu}.\end{gathered}\tag{6.4}
$$

$\omega_n$ es la **frecuencia angular** (radianes por segundo) y $f_n$ la **frecuencia** en hercios (**Hz**, vibraciones por segundo). El primero, $f_1$, es el **fundamental** (*fundamental*): la nota que se oye. Los demás son **armónicos** (*harmonics*), múltiplos enteros $f_n=nf_1$, y su mezcla es el **timbre** (*timbre*), lo que distingue una guitarra de una flauta que tocan la misma nota.

Con [(6.4)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#eq:edp06-frecuencias) se revisa la apuesta del primer laboratorio. Para que $f_1$ se duplique basta **una** de estas tres cosas: multiplicar la tensión por $4$ (está dentro de una raíz), dividir el largo por $2$ o dividir la densidad por $4$. Son las **leyes de Mersenne** (1636-1637), halladas por experimento un siglo antes de la ecuación. Pisar la cuerda en el traste 12 la deja en la mitad de su largo vibrante y suena una octava más arriba.

**Ejemplo 6.5** (la guitarra). Una cuerda de $0{,}65$ m suena a $f_1=110$ Hz. Su velocidad es $c=2Lf_1=143$ m/s. Si pesa $3{,}5$ g por metro, la tensión es $T=c^2\mu=71{,}6$ N, parecida al peso de $7$ kg. Los armónicos son $220$, $330$, $440$ Hz, y así sucesivamente.

Cada onda estacionaria es la suma de dos ondas que viajan en sentidos contrarios. La identidad del seno da

$$
\begin{gathered}\operatorname{sen}nx\cos nct\\{}=\tfrac12\operatorname{sen}n(x-ct)\\{}+\tfrac12\operatorname{sen}n(x+ct).\end{gathered}\tag{6.5}
$$

Este hecho es la puerta a D'Alembert en el [cap. 7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html).

*Diagrama: **Dos ondas viajeras hacen una estacionaria.** En tres instantes, la mitad que va a la derecha (azul), la que va a la izquierda (naranja) y su suma (verde): los nodos no se mueven.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#06-diagrama-5))

> **Laboratorio interactivo: Una cuerda de guitarra: elige dónde pulsarla, mira la vibración y escucha el sonido**
>
> Arrastra sobre la cuerda (o usa el deslizador) para elegir el punto de pulsado. La cuerda se mueve en cámara lenta. Las barras dan la mezcla de armónicos, y los botones la hacen sonar; puedes parar cuando quieras. Arranca pulsada en el centro, con $b_1=0{,}810569$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#06-lab-3

## Cuerda pulsada y cuerda golpeada

Hay dos maneras de poner en marcha una cuerda. **Pulsarla** (*plucking*) es apartarla y soltarla: $g=0$ y $f$ un triángulo. **Golpearla** (*striking*), como hace un martillo de piano, es darle velocidad sin moverla: $f=0$ y $g$ distinta de cero en un tramo. En los dos casos solo cambian los coeficientes.

**Teorema 6.6** (coeficientes de la cuerda pulsada). Para la cuerda pulsada en $p\in(0,\pi)$ con altura $1$, o sea $f(x)=x/p$ si $x\le p$ y $f(x)=(\pi-x)/(\pi-p)$ si $x\ge p$,

$$
b_n=\frac{2\operatorname{sen}np}{n^2\,p\,(\pi-p)} .
$$

**Demostración · [Teorema 6.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#edp06-pulsada).** La función $f$ es continua, vale cero en $0$ y $\pi$ y $f'$ es constante a trozos: $1/p$ a la izquierda de $p$ y $-1/(\pi-p)$ a la derecha. Integrando por partes, $\int_0^\pi f\operatorname{sen}nx\,dx=\frac1n\int_0^\pi f'\cos nx\,dx$, porque $f(0)=f(\pi)=0$. Entonces

$$
\begin{gathered}\int_0^\pi f'\cos nx\,dx\\{}=\frac{\operatorname{sen}np}{n}\Big(\frac1p+\frac1{\pi-p}\Big),\end{gathered}
$$

porque $\operatorname{sen}n\pi=0$. Los dos paréntesis suman $\pi/(p(\pi-p))$. Multiplica por $\frac1n\cdot\frac2\pi$.

∎

*Diagrama: **La forma de la cuerda pulsada a lo largo del tiempo.** Soltada en $p=\pi/4$, en los instantes marcados. Las esquinas se mueven con velocidad $c$ hacia los dos lados y rebotan en los extremos.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#06-diagrama-6))

Los coeficientes caen como $1/n^2$: la serie converge y $u$ es continua, pero $f$ tiene una esquina y $\sum n^2|b_n|$ diverge. La función [(6.3)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#eq:edp06-serie) **no es una solución clásica**: la esquina viaja y allí no hay segundas derivadas. Es una **solución débil** (*weak solution*), idea que el [cap. 13](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html) introduce.

**Teorema 6.7** (armónicos que faltan). Si la cuerda se pulsa en $p=\pi j/m$, con $j$ y $m$ enteros sin factores comunes y $0<j<m$, entonces $b_n=0$ exactamente cuando $n$ es múltiplo de $m$. En particular, pulsada en $p=L/m$ faltan los armónicos $m,2m,3m,\dots$

**Demostración · [Teorema 6.7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#edp06-faltan).** Por [Teorema 6.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#edp06-pulsada), $b_n=0$ exactamente cuando $\operatorname{sen}np=0$, es decir, cuando $np=nj\pi/m$ es un múltiplo entero de $\pi$, o sea cuando $m$ divide a $nj$. Como $j$ y $m$ no tienen factores comunes, $m$ divide a $nj$ si y solo si divide a $n$. Para $p=L/m$ (en $[0,\pi]$, $p=\pi/m$), $j=1$.

∎

El argumento general es de simetría: el modo $n=m$ tiene un nodo justo en $p$, y un tirón en un nodo no le da nada. Pulsar en el centro elimina los armónicos pares. Pulsar cerca del puente ($p$ pequeño) deja fuertes los armónicos altos: el sonido brillante.

**Ejemplo 6.8** (un golpe de martillo). Con $f=0$, $g=1$ en $\big[\tfrac\pi2-\delta,\tfrac\pi2+\delta\big]$ y $c=1$, los coeficientes de la velocidad dan

$$
B_n=\frac{4\operatorname{sen}(n\pi/2)\operatorname{sen}(n\delta)}{\pi n^2}.
$$

Con $\delta=\pi/10$: $B_1=0{,}393453$, $B_3=-0{,}114452$, $B_5=0{,}050930$; los pares son cero.

Un martillo ancho también da coeficientes que caen como $1/n^2$. Pero cuanto más **estrecho** es, más se parece $\operatorname{sen}(n\delta)$ a $n\delta$ y los armónicos altos caen solo como $1/n$: la nota sale más brillante. Por eso los martillos de fieltro blando suenan más dulces que los duros.

*Diagrama: **Los espectros.** Tamaño de cada armónico respecto del mayor: pulsada en el centro, en un tercio, en un quinto y golpeada con un martillo en el centro.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#06-diagrama-7))

> **Laboratorio interactivo: Pulsada o golpeada: compara las dos cuerdas y el espectro de armónicos de cada una**
>
> A la izquierda (arriba en el celular) la cuerda que se suelta desde un triángulo; a la derecha, la que recibe una velocidad en un tramo. Mueve dónde se pulsa, dónde se golpea y el ancho del martillo. Mira qué armónicos desaparecen y cuál cae más despacio.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#06-lab-4

### Práctica (en la terminal): Sintetizar una cuerda pulsada en tres puntos y guardar el sonido

Se usa la carpeta `edp` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html), con su entorno virtual. Actívalo.

```
# Windows
cd $HOME\edp
.venv\Scripts\activate

# macOS y Linux
cd ~/edp
source .venv/bin/activate
```

1. Guarda este programa como `cuerda.py`. Suma los primeros 40 modos con la frecuencia de la guitarra ($110$ Hz) y guarda un archivo **WAV** (formato de audio sin comprimir) para cada punto de pulsado. Lo que escuchas es la fuerza que la cuerda hace sobre el puente, proporcional a $n\,b_n$, que es lo que mueve la caja. El apagado exponencial imita al aire y a la madera y **no** está en la ecuación de ondas.

```
import sys
import numpy as np
import matplotlib.pyplot as plt
from scipy.io import wavfile

sys.stdout.reconfigure(encoding="utf-8")
fs, f1, dur = 44100, 110.0, 2.5          # muestras por segundo, Hz, segundos
t = np.arange(int(fs * dur)) / fs
n = np.arange(1, 41)                     # los primeros 40 modos

plt.figure(figsize=(8, 7))
for i, (nombre, r) in enumerate([("centro", 1 / 2), ("quinto", 1 / 5), ("octavo", 1 / 8)]):
    b = 2 * np.sin(n * np.pi * r) / (n**2 * np.pi**2 * r * (1 - r))  # pulsada en r·L
    a = n * b                            # lo que empuja el puente
    decae = np.exp(-np.outer(t, 1.2 + 0.12 * n))   # el aire y la madera: no está en la EDP
    y = (np.cos(2 * np.pi * f1 * np.outer(t, n)) * decae) @ a
    y *= np.minimum(1, t / 0.005) * np.minimum(1, (dur - t) / 0.05)
    y *= 0.4 / np.abs(y).max()
    wavfile.write(f"cuerda_{nombre}.wav", fs, (y * 32767).astype(np.int16))

    esp = np.abs(np.fft.rfft(y[:fs] * np.hanning(fs)))             # 1 s: una raya por Hz
    alt = np.array([esp[round(k * f1)] for k in n[:12]])
    alt /= alt.max()
    faltan = [int(k) for k in n[:12] if alt[k - 1] < 0.01]
    print(f"pulsada en el {nombre}: b1 = {b[0]:.6f}  armónicos ausentes entre 1 y 12: {faltan or 'ninguno'}")
    plt.subplot(3, 1, i + 1)
    plt.bar(n[:12], alt)
    plt.title(f"pulsada en el {nombre}")
    plt.xticks(n[:12])
plt.xlabel("armónico")
plt.tight_layout()
plt.savefig("cuerda.png", dpi=120)
plt.show()
```

2. Ejecútalo y abre los tres WAV.

```
python cuerda.py
```

En esta máquina imprimió:

```
pulsada en el centro: b1 = 0.810569  armónicos ausentes entre 1 y 12: [2, 4, 6, 8, 10, 12]
pulsada en el quinto: b1 = 0.744439  armónicos ausentes entre 1 y 12: [5, 10]
pulsada en el octavo: b1 = 0.709009  armónicos ausentes entre 1 y 12: [8]
```

**Qué observar:** que pulsar en el centro elimina los armónicos pares, en el quinto los múltiplos de $5$ y en el octavo los de $8$, como dice el teorema. Escucha cómo cambia el timbre sin que cambie la nota.

## La energía total y la unicidad de la solución

Una cuerda ideal no pierde nada: la energía que le diste se queda para siempre, pasando de forma a movimiento y de vuelta.

**Definición 6.9** (energía de la cuerda). La **energía cinética** (*kinetic energy*, la del movimiento) es $K=\tfrac12\int_0^L\mu\,u_t^2\,dx$ y la **potencial** (*potential energy*, la guardada por estar deformada) es $V=\tfrac12\int_0^LT\,u_x^2\,dx$. La **energía total** es $E=K+V$, en julios.

El $V$ se entiende así: estirar un trozo de largo $dx$ hasta $\sqrt{1+u_x^2}\,dx\approx(1+\tfrac12u_x^2)\,dx$ pide trabajo contra la tensión, $T\cdot\tfrac12u_x^2\,dx$. Con $\mu=1$ (y por tanto $T=c^2$) queda $E=\tfrac12\int(u_t^2+c^2u_x^2)\,dx$.

**Teorema 6.10** (conservación de la energía). Si $u$ tiene derivadas continuas hasta el segundo orden en $[0,L]\times\mathbb R$, resuelve $u_{tt}=c^2u_{xx}$ y en cada extremo está fija ($u=0$) o libre ($u_x=0$), entonces $E$ es constante.

**Demostración · [Teorema 6.10](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#edp06-conserva).** Con $\mu=1$. Se puede derivar dentro de la integral, y $u_{xt}=u_{tx}$ porque las segundas derivadas son continuas:

$$
\begin{aligned}
E'&=\int_0^L(u_tu_{tt}+c^2u_xu_{xt})\,dx\\
&=c^2\int_0^L(u_tu_{xx}+u_xu_{tx})\,dx\\
&=c^2\big[u_t\,u_x\big]_0^L .
\end{aligned}
$$

En la última línea se usó que el integrando es la derivada de $u_t\,u_x$. En un extremo fijo, $u=0$ para todo $t$, luego $u_t=0$; en uno libre, $u_x=0$. En los dos casos el corchete es cero.

∎

El término $-c^2u_t\,u_x$ es el **flujo de energía** hacia la derecha: con un extremo movido entra o sale trabajo. Con un resorte en el extremo, la energía que se conserva suma además la del resorte ([Ejercicio 6.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#edp06-ejr-6)).

**Teorema 6.11** (unicidad y dependencia de los datos). Dos soluciones de [(6.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#eq:edp06-problema) con derivadas continuas hasta el segundo orden y con los mismos datos $f$ y $g$ coinciden. Además, si $w$ es la diferencia de dos soluciones con datos distintos, $|w(x,t)|\le\sqrt{2\pi E_w(0)}/c$ para todo $x$ y $t$.

**Demostración · [Teorema 6.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#edp06-unicidad).** La diferencia $w=u-v$ resuelve la ecuación y se anula en los extremos, por linealidad. Por [Teorema 6.10](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#edp06-conserva), $E_w(t)=E_w(0)$. Si los datos coinciden, $w(x,0)=0$ y $w_t(x,0)=0$, así que $E_w(0)=0$; una integral de cuadrados que vale cero obliga a $w_t=w_x=0$ en todas partes. Entonces $w$ es constante, y como vale $0$ en el extremo, $w\equiv0$.

Para la cota: como $w(0,t)=0$, $w(x,t)=\int_0^xw_x\,ds$, y por Cauchy-Schwarz

$$
\begin{aligned}
|w(x,t)|&\le\sqrt{x}\,\Big(\int_0^\pi w_x^2\,dx\Big)^{1/2}\\
&\le\sqrt{\pi}\,\sqrt{2E_w(0)}/c,
\end{aligned}
$$

porque $\tfrac{c^2}{2}\int w_x^2\le E_w$.

∎

*Diagrama: **Unicidad por energía.** Restar, ver que la energía de la diferencia no cambia y que empieza en cero.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#06-diagrama-8))

Junto con la existencia (la serie), el problema queda **bien planteado** en el sentido de Hadamard del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html), para datos suaves. El dato con esquina cae fuera de la demostración tal como está; la conservación sigue valiendo para él, pero hay que hablar de soluciones débiles.

### La energía de cada modo

Los modos son ortogonales y sus derivadas también, así que **no se reparten la energía entre sí**. Para una suma finita de modos en $[0,\pi]$:

$$
E=\frac\pi4\sum_nn^2c^2\big(b_n^2+B_n^2\big).\tag{6.6}
$$

En efecto, $u_t=\sum nc\,(-b_n\operatorname{sen}nct+B_n\cos nct)\operatorname{sen}nx$ y $u_x=\sum n(\dots)\cos nx$; al integrar el cuadrado, los productos de modos distintos dan cero y cada $\int\operatorname{sen}^2$ o $\int\cos^2$ vale $\pi/2$. Para la serie completa vale por la identidad de Parseval, que demuestra [Análisis funcional](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html).

**Ejemplo 6.12** (la cuerda pulsada en el centro). Con $c=1$, $p=\pi/2$ y altura $1$, en $t=0$ está en reposo y $u_x=\pm2/\pi$, así que $E=\tfrac12\cdot\tfrac{4}{\pi^2}\cdot\pi=2/\pi=0{,}636620$. Más tarde las esquinas se separan y $V(t)=E\,(1-2t/\pi)$ para $0\le t\le\pi/2$: la potencial se vacía en línea recta y en $t=\pi/2$ la cuerda está plana, con toda la energía en movimiento. Para un $p$ cualquiera, $E=\pi c^2/\big(2p(\pi-p)\big)$.

*Diagrama: **Cómo cambia de forma la energía.** Pulsada en el centro: la potencial (azul) y la cinética (naranja) suben y bajan, y el total (verde) es una recta horizontal en $2/\pi$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#06-diagrama-9))

> **Laboratorio interactivo: La energía: mira cómo pasa de cinética a potencial y vuelta mientras el total se mantiene**
>
> Elige una forma de arranque y pulsa «Animar». La barra muestra las dos partes; la curva, su historia en un período; las barritas, la energía de cada modo, que no cambia. Arranca pulsada en el centro, con $E=0{,}636620$. Compara con los extremos libres.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#06-lab-5

## La ecuación de ondas en dos dimensiones, en una sección

Estira una piel, o una membrana de tambor, sobre un marco y golpéala. Ahora $u(x,y,t)$ es la altura de cada punto, la masa se mide por metro cuadrado ($\sigma$) y la tensión es una fuerza **por metro** de corte, $\tau$, que tira igual en todas las direcciones. Para un pedazo $D$ de la membrana, la fuerza vertical total es la suma, a lo largo de su borde, de $\tau\,\partial u/\partial n$ (la pendiente hacia afuera, con ángulos pequeños). Por el [teorema de la divergencia](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html),

$$
\begin{aligned}\iint_D\sigma\,u_{tt}\,dA&=\oint_{\partial D}\tau\,\frac{\partial u}{\partial n}\,ds\\&=\iint_D\tau\,\Delta u\,dA .\end{aligned}
$$

Como vale para todo $D$,

$$
u_{tt}=c^2\,\Delta u,\qquad c=\sqrt{\tau/\sigma}.\tag{6.7}
$$

El **laplaciano** (*Laplacian*) $\Delta u$ (también $\nabla^2u$) hace el papel de $u_{xx}$: cada punto es arrastrado hacia el promedio de sus vecinos. La energía es $\tfrac12\iint(\sigma u_t^2+\tau|\nabla u|^2)\,dA$ y la unicidad se prueba igual, con la integral por partes en dos dimensiones.

**Observación 6.13** (La galería). **La membrana cuadrada** (entra aquí; el [cap. 9](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html) la desarrolla) es $[0,\pi]^2$ con borde fijo y frecuencias $\omega=c\sqrt{m^2+n^2}$, con $c=1$ en las cifras.

Separando variables, los modos son $\operatorname{sen}mx\operatorname{sen}ny\cos\omega t$ con $\omega=c\sqrt{m^2+n^2}$. Con $c=1$ salen $1{,}414214$, $2{,}236068$ (doble), $2{,}828427$, $3{,}162278$ (doble). Las frecuencias **ya no son múltiplos enteros** de la primera, y por eso una membrana no suena con una altura tan clara como una cuerda. Un valor «doble» son dos modos con la misma frecuencia, $(1,2)$ y $(2,1)$: cualquier combinación suya vibra a esa frecuencia, y las **líneas nodales** (*nodal lines*, donde la membrana no se mueve) cambian con la mezcla.

*Diagrama: **Modos de la membrana cuadrada.** El color da la altura en un instante (caliente arriba, frío abajo, con la escala en la figura) y las líneas gruesas son las nodales. A la derecha abajo, la suma de dos modos de igual frecuencia deja una diagonal quieta.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#06-diagrama-10))

> **En la práctica.** **Sonido y ondas por computadora.** La síntesis por **modelado físico** simula la cuerda en vez de grabarla: el algoritmo [Karplus-Strong](https://en.wikipedia.org/wiki/Karplus%E2%80%93Strong_string_synthesis) hace circular una ráfaga en un bucle de retardo con un filtro, una versión discreta de las dos ondas viajeras. En el navegador, la interfaz de programación [Web Audio](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) genera el sonido de estos laboratorios. La misma ecuación, en tres dimensiones y con la velocidad variable, sirve para simular sismos, ultrasonido y sonar, y se resuelve con elementos finitos en herramientas como [FreeFEM](https://freefem.org/).

## Ejercicios

**Ejercicio 6.1** ★☆☆. Resuelve la cuerda con $c=1$, $f(x)=\operatorname{sen}2x$ y $g(x)=3\operatorname{sen}5x$.

**Pista.** Los datos ya son modos: lee $b_n$ y $B_n$ con [(6.3)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#eq:edp06-serie).

**Solución.** $b_2=1$ y $B_5=3/5$, porque $g=ncB_n\operatorname{sen}nx$. Así $u=\cos 2t\operatorname{sen}2x+\tfrac35\operatorname{sen}5t\operatorname{sen}5x$.

**Ejercicio 6.2** ★☆☆. La guitarra del texto ($0{,}65$ m, $3{,}5$ g/m, $110$ Hz) se sube un semitono, que multiplica la frecuencia por $2^{1/12}$. ¿Qué tensión hace falta?

**Pista.** $f_1$ es proporcional a $\sqrt T$.

**Solución.** $T$ se multiplica por $(2^{1/12})^2=2^{1/6}=1{,}122462$: $T=71{,}5715\times1{,}122462=80{,}3$ N.

**Ejercicio 6.3** ★★☆. Para la cuerda pulsada en el centro, comprueba con [(6.6)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#eq:edp06-energia-modos) que $E=2/\pi$, usando $\sum_{j\ge0}1/(2j+1)^2=\pi^2/8$. ¿Qué fracción de la energía lleva el fundamental?

**Pista.** Con $p=\pi/2$, $b_n=8\operatorname{sen}(n\pi/2)/(\pi^2n^2)$.

**Solución.** $E=\frac\pi4\sum_{n\ \text{impar}}n^2\cdot\frac{64}{\pi^4n^4}=\frac{16}{\pi^3}\cdot\frac{\pi^2}8=\frac2\pi$. El fundamental lleva $16/\pi^3$, una fracción $8/\pi^2=0{,}810569$ del total.

**Ejercicio 6.4** ★★☆. Una cuerda de largo $L$ está fija en $0$ y libre en $L$. Halla las frecuencias. ¿Qué armónicos faltan respecto de la fija en los dos extremos?

**Pista.** Separa variables: $X(0)=0$, $X'(L)=0$ (cap. 3, ejercicios).

**Solución.** $X=\operatorname{sen}\big((n-\tfrac12)\pi x/L\big)$ y $f_n=(2n-1)c/(4L)$: solo los múltiplos impares de $c/(4L)$. El fundamental es la mitad que con los dos extremos fijos y faltan los «pares». Es el patrón de un tubo cerrado en un extremo.

**Ejercicio 6.5** ★★☆. En la membrana cuadrada con $c=1$, halla la línea nodal de $\operatorname{sen}x\operatorname{sen}2y+\operatorname{sen}2x\operatorname{sen}y$.

**Pista.** Usa $\operatorname{sen}2s=2\operatorname{sen}s\cos s$ y saca factor común.

**Solución.** La suma es $2\operatorname{sen}x\operatorname{sen}y\,(\cos y+\cos x)$. Dentro del cuadrado los senos no se anulan, así que hace falta $\cos x=-\cos y$, es decir $x+y=\pi$: la diagonal.

**Ejercicio 6.6** ★★★. Una cuerda con $\mu=1$ tiene $u(0,t)=0$ y en $x=L$ un resorte: $c^2u_x(L,t)=-\kappa\,u(L,t)$ con $\kappa\ge0$. Demuestra que $E+\tfrac\kappa2u(L,t)^2$ es constante y concluye la unicidad.

**Pista.** Calcula $E'$ como en la demostración: el corchete ya no es cero.

**Solución.** $E'=c^2[u_tu_x]_0^L=c^2u_t(L)\,u_x(L)=-\kappa\,u(L)\,u_t(L)$, que es la derivada de $-\tfrac\kappa2u(L)^2$. Así $E+\tfrac\kappa2u(L)^2$ es constante. Para la diferencia de dos soluciones con los mismos datos vale $0$ en $t=0$ y ambos sumandos son no negativos, así que $w_t=w_x=0$ y, con $w(0)=0$, $w\equiv0$.

**Ejercicio 6.7** ★★★. Con roce del aire la cuerda cumple $u_{tt}+2\gamma\,u_t=c^2u_{xx}$ con $\gamma>0$ y extremos fijos. Demuestra que $E$ no crece y que la solución es única.

**Pista.** Sustituye $u_{tt}$ en la derivada de la energía.

**Solución.** $E'=\int(u_tu_{tt}+c^2u_xu_{xt})=c^2[u_tu_x]-2\gamma\int u_t^2=-2\gamma\int u_t^2\le0$. La diferencia de dos soluciones con los mismos datos tiene $E_w(0)=0$ y $E_w\ge0$ no creciente, luego $E_w\equiv0$ y $w\equiv0$.

**Ejercicio 6.8** ★★★. Demuestra que toda solución de la serie [(6.3)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html#eq:edp06-serie) con $\sum n^2(|b_n|+|B_n|)<\infty$ es periódica en el tiempo, halla su período y muestra que $u(x,t+\pi/c)=-u(\pi-x,t)$.

**Pista.** Mira qué le pasa a cada modo al sumar $\pi/c$ a $t$.

**Solución.** $\cos(nct+2\pi n)=\cos nct$, así que el período es $2\pi/c$. Con $t+\pi/c$, coseno y seno ganan el factor $(-1)^n$; y $\operatorname{sen}n(\pi-x)=-(-1)^n\operatorname{sen}nx$. Entonces cada modo cumple $u_n(x,t+\pi/c)=-u_n(\pi-x,t)$, y la suma también.

## Con la IA

### Prompt para la IA: Ayúdame a deducir otra ecuación

```
Quiero deducir desde un balance de fuerzas la ecuación de las vibraciones longitudinales de una barra elástica. Pregúntame qué hipótesis hago, qué trozo tomo y qué fuerzas actúan en sus extremos, y corrige cada paso sin darme la ecuación final.
```

### Prompt para la IA: Hazme predecir el timbre

```
Te daré el punto donde se pulsa una cuerda, o el ancho de un martillo. Yo diré qué armónicos faltan y cuáles son fuertes. Después calcula los coeficientes y compara, sin adelantar el resultado.
```

## La idea clave

Una cuerda tiene una ecuación de segundo orden en el tiempo, $u_{tt}=c^2u_{xx}$, que sale de Newton y de la tensión. Separar variables la convierte en osciladores independientes, uno por autovalor (*eigenvalue*): cada modo tiene su forma y su frecuencia, y la energía de cada uno se queda en él. **Una cuerda finita vibra como suma de modos normales, cada uno con su frecuencia.**

## Pruébate

### Pruébate

- **¿Qué supone la deducción sobre la pendiente de la cuerda?**
  Respuesta: Que es pequeña, para cambiar $\operatorname{sen}\theta$ por $u_x$ y tomar la tensión constante.
- **¿Cuántos datos iniciales pide $u_{tt}=c^2u_{xx}$?**
  Respuesta: Dos: la forma y la velocidad.
- **¿Cuántas veces hay que multiplicar la tensión para subir una octava?**
  Respuesta: Por cuatro, porque la frecuencia va con la raíz.
- **Si la cuerda se pulsa en $L/3$, ¿qué armónicos faltan?**
  Respuesta: Los múltiplos de tres.
- **¿Por qué la energía prueba la unicidad?**
  Respuesta: La diferencia de dos soluciones empieza con energía cero y la conserva.
- **¿Por qué un tambor no suena con una nota tan clara como una cuerda?**
  Respuesta: Sus frecuencias no son múltiplos enteros de la primera.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué las cuerdas de un piano son algo «inarmónicas», con armónicos un poco más agudos de lo que predice la ecuación?
   Pista: busca «inharmonicity piano string stiffness».
2. ¿Qué es la afinación temperada y por qué el semitono es la raíz doceava de dos?
   Pista: busca «equal temperament».
3. ¿Cómo convierte la caja de una guitarra la fuerza del puente en sonido?
   Pista: busca «guitar bridge admittance».
4. ¿Por qué las cuerdas graves de un piano van envueltas en cobre y no son simplemente más largas?
   Pista: busca «wound piano strings inharmonicity».

## Para saber más

### Para saber más

- [Vibrating string](https://en.wikipedia.org/wiki/String_vibration) · la deducción y las frecuencias de una cuerda, en inglés
- [Wave equation](https://en.wikipedia.org/wiki/Wave_equation) · la ecuación en una y más dimensiones y su historia, en inglés
- [Mersenne's laws](https://en.wikipedia.org/wiki/Mersenne%27s_laws) · cómo dependen las notas del largo, la tensión y el peso, en inglés
- [Strings, standing waves and harmonics](https://www.phys.unsw.edu.au/jw/strings.html) · explicación con sonidos y fotografías, del grupo de acústica musical de la Universidad de Nueva Gales del Sur, en inglés
- [Jean d'Alembert en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/DAlembert/) · quién escribió la ecuación de la cuerda en 1747, en inglés
- [Daniel Bernoulli en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Bernoulli_Daniel/) · quién propuso sumar modos, en inglés
- [Linear partial differential equations (MIT OpenCourseWare)](https://ocw.mit.edu/courses/18-303-linear-partial-differential-equations-fall-2006/) · curso con notas sobre la ecuación de ondas, en inglés
- [scipy.io.wavfile](https://docs.scipy.org/doc/scipy/reference/generated/scipy.io.wavfile.write.html) · cómo escribir archivos de sonido desde Python
