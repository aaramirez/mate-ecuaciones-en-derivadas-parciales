---
titulo: "Qué es una ecuación en derivadas parciales"
curso: "Ecuaciones en derivadas parciales"
posicion: "Capítulo 01 de 13"
url: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué es una ecuación en derivadas parciales

*Una mancha de tinta que baja por un canal, una barra que se enfría, una placa en equilibrio: en todas, lo que cambia depende de varias variables a la vez, y la ley que lo gobierna relaciona sus derivadas parciales. Este capítulo da el vocabulario (orden, linealidad, condiciones, buen planteamiento), clasifica las ecuaciones de segundo orden y resuelve por completo la primera ecuación del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html.

El material de Matemática está en proceso de curado: puede tener errores.

Echa una gota de tinta en un canal donde el agua corre tranquila. La mancha avanza. Para decir cuánta tinta hay no basta un número ni una función del tiempo: en cada **lugar** $x$ y en cada **instante** $t$ hay una concentración $u(x,t)$. Si la mancha solo se deja llevar por el agua, a una velocidad $c$, lo que hoy ves aquí estará mañana más abajo con la misma forma.

*Diagrama: **Una función de dos variables.** Arriba, la mancha en tres instantes: la misma joroba, corrida $2$ unidades por cada unidad de tiempo (el dato inicial a guiones). Abajo, el plano $(x,t)$: la cresta recorre la recta $x=2t$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#01-diagrama-1))

¿Qué ecuación dice «la mancha se traslada sin deformarse»? Sale de contar tinta. En el tramo de canal $[a,b]$ la cantidad de tinta es $\int_a^b u\,dx$. Cambia solo por lo que entra por $a$ y lo que sale por $b$: con agua a velocidad $c$, por un punto pasan $c\,u$ unidades de tinta por segundo (si $u$ está en gramos por metro y $c$ en metros por segundo, $c\,u$ son gramos por segundo). Entonces

$$
\begin{aligned}
\frac{d}{dt}\int_a^b u\,dx &= c\,u(a,t)-c\,u(b,t)\\
&=-\int_a^b c\,u_x\,dx .
\end{aligned}
$$

Como vale para **todo** tramo, y $u$ es suave, los integrandos coinciden:

$$
u_t+c\,u_x=0.\tag{1.1}
$$

Una relación entre derivadas parciales de una función desconocida: eso es una **ecuación en derivadas parciales**, EDP (*partial differential equation*, PDE). Este curso supone lo de [Ecuaciones diferenciales ordinarias](https://aaramirez.github.io/mate-ecuaciones-diferenciales/) y de [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/temario.html), y no supone física: cada modelo se deduce.

**Observación 1.1** (La galería). **El transporte** (entra aquí; vuelve en el [cap. 7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html)): $u_t+c\,u_x=0$ con $c=2$ y dato $u(x,0)=e^{-x^2}$. Es una de las piezas que reaparecen en el curso con los mismos valores.

## Funciones de varias variables que cambian: notación y ejemplos

> **Imagínalo así.** Un parte del tiempo no dice «hace 18 grados»: dice dónde y cuándo. La temperatura es una tabla con dos entradas, lugar y hora. Una derivada parcial mira una sola entrada: cuánto cambia al moverte un paso sin que pase el tiempo ($u_x$), o cuánto cambia al esperar sin moverte ($u_t$).

**Definición 1.2** (ecuación en derivadas parciales y solución). Una **EDP** para una función desconocida $u$ de dos o más variables es una ecuación que relaciona las variables, $u$ y algunas derivadas parciales de $u$. Una **solución** (*solution*) en un abierto $\Omega$ es una función con todas las derivadas que aparecen, continuas, que cumple la ecuación en cada punto de $\Omega$. Si las cumple así se llama **solución clásica** (*classical solution*).

Se escribe $u_x=\partial u/\partial x$, $u_{xx}=\partial^2u/\partial x^2$, $u_{xy}=\partial^2u/\partial x\,\partial y$. El **laplaciano** (*Laplacian*) es $\Delta u=u_{xx}+u_{yy}$ (más $u_{zz}$ en el espacio), que también se escribe $\nabla^2u$. Los campos, la divergencia y el laplaciano se repasan en [Campos vectoriales](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html).

**Ejemplo 1.3** (las tres ecuaciones del curso). La del **calor** (*heat equation*) $u_t=k\,u_{xx}$, la de **ondas** (*wave equation*) $u_{tt}=c^2u_{xx}$ y la de **Laplace** (*Laplace equation*) $\Delta u=0$. Aquí $k$ es la **difusividad térmica** (*thermal diffusivity*), que mide lo rápido que se reparte el calor, y $c$ la velocidad de la onda. Sus deducciones están en los caps. [2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html) y [6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html).

- $u(x,t)=e^{-t}\operatorname{sen}x$ resuelve $u_t=u_{xx}$: $u_t=-e^{-t}\operatorname{sen}x=u_{xx}$.
- $u(x,t)=\operatorname{sen}x\cos t$ resuelve $u_{tt}=u_{xx}$.
- $u(x,y)=e^x\cos y$ resuelve $\Delta u=0$: $u_{xx}=e^x\cos y$ y $u_{yy}=-e^x\cos y$.

Una ecuación ordinaria de orden $2$ tiene una solución general con **dos constantes**. Una EDP suele tener una solución general con **funciones arbitrarias**. Las soluciones de $u_x=0$ en el plano son $u=f(y)$ con $f$ cualquiera: una función entera sin fijar. Por eso los datos que hay que añadir no son números, sino funciones sobre curvas.

*Diagrama: **Tres temperamentos.** El calor alisa el perfil inicial; la onda parte la joroba en dos mitades que viajan sin deformarse; el equilibrio de Laplace toma en cada punto el promedio de su alrededor. La tercera parte de este capítulo les pone nombre: parabólica, hiperbólica y elíptica.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#01-diagrama-2))

*Diagrama: **La leyenda del curso.** Todas las figuras y laboratorios usan estas marcas. Las que aún no conoces se explican en su capítulo; los demás capítulos remiten a esta figura.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#01-diagrama-3))

## Orden, linealidad y el principio de superposición

**Definición 1.4** (orden y linealidad). El **orden** (*order*) de una EDP es el de la derivada más alta que aparece. Una ecuación es **lineal** (*linear*) si se escribe $Lu=f$, con $f$ una función conocida de las variables y $L$ un **operador lineal** (*linear operator*): $L(a\,u+b\,v)=a\,Lu+b\,Lv$ para constantes $a,b$. Si $f=0$ es **homogénea** (*homogeneous*); si no, $f$ es la **fuente** (*source*).

| Ecuación | Orden | ¿Lineal? |
|---|---|---|
| $u_t+2u_x=0$ | 1 | sí, homogénea |
| $u_t=u_{xx}+\operatorname{sen}x$ | 2 | sí, con fuente |
| $u_t+u\,u_x=0$ (Burgers) | 1 | no: $u$ multiplica a su derivada |
| $u_x^2+u_y^2=1$ (eikonal) | 1 | no |
| $u_{tt}=u_{xx}+u^3$ | 2 | no |

Las no lineales pueden ser **semilineales** (*semilinear*: lo no lineal no toca las derivadas de mayor orden, como la última) o **cuasilineales** (*quasilinear*: los coeficientes de las derivadas de mayor orden dependen de $u$, como Burgers).

Que sumar soluciones dé otra solución es el **principio de superposición** (*superposition principle*), y es lo que distingue a las ecuaciones lineales.

**Teorema 1.5** (principio de superposición). Sea $L$ lineal y sean $u_1,\dots,u_n$ soluciones de $Lu=0$ que cumplen todas las mismas **condiciones homogéneas** (por ejemplo $u=0$ en el borde). Entonces cualquier combinación $\sum_j a_ju_j$ es solución de $Lu=0$ y cumple las condiciones.

**Demostración · [Teorema 1.5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#edp01-superposicion).** La linealidad para dos sumandos se extiende por inducción a $n$: $L\big(\sum a_ju_j\big)=\sum a_j\,Lu_j=0$. Una condición homogénea lineal es de la forma $Bu=0$ con $B$ lineal (evaluar en un punto del borde, derivar y evaluar, o combinar ambas), así que $B\big(\sum a_ju_j\big)=\sum a_j\,Bu_j=0$.

∎

**Corolario 1.6** (la diferencia resuelve la homogénea). Si $Lv=f$ y $Lw=f$ con las mismas condiciones $Bv=g=Bw$, entonces $u=v-w$ cumple $Lu=0$ y $Bu=0$.

**Demostración · [Corolario 1.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#edp01-diferencia).** Por linealidad, $Lu=Lv-Lw=f-f=0$ y $Bu=Bv-Bw=g-g=0$.

∎

Ese corolario es la palanca de casi todas las pruebas de unicidad del curso: si se demuestra que el único $u$ con $Lu=0$ y $Bu=0$ es $u=0$, entonces $v=w$. La superposición, con sumas **infinitas**, es el corazón del [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html); ahí hay que justificar la convergencia.

> **Laboratorio interactivo: Superposición: combina dos soluciones de la ecuación de ondas y cambia a una ecuación no lineal**
>
> Mueve $a$ y $b$ y el instante $t$. Arriba se ven las dos soluciones y su combinación; abajo, el **residuo** (*residual*): lo que sobra al meter la combinación en la ecuación, calculado con diferencias numéricas. En la lineal es siempre $0$. Cambia a la no lineal, $u_{tt}-u_{xx}+u_t^2-u_x^2=0$, cuyas soluciones $u_1=\ln(2+\operatorname{sen}x\cos t)$ y $u_2=\ln(2+\operatorname{sen}2x\cos 2t)$ son exactas. Pon $a=1$, $b=0$ y luego $a=0$, $b=1$: cada una por separado da residuo $0$. ¿Y la suma? ¿Y $2u_1$?
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#01-lab-1

## Condiciones iniciales y de frontera: Dirichlet, Neumann, Robin y periódicas

Para fijar **una** solución hay que dar datos: cómo está el sistema al empezar, la **condición inicial** (*initial condition*), y qué pasa en los bordes, la **condición de frontera** o de borde (*boundary condition*). La ecuación dice cómo cambia; los datos dicen de dónde parte y con qué convive.

**Definición 1.7** (condiciones de frontera). Sea $\Omega$ un dominio con borde $\partial\Omega$, normal exterior $\mathbf n$ y $\dfrac{\partial u}{\partial n}=\nabla u\cdot\mathbf n$ la derivada hacia afuera. En $\partial\Omega$:

- **Dirichlet**: se fija el valor, $u=g$.
- **Neumann**: se fija la derivada normal, $\dfrac{\partial u}{\partial n}=g$.
- **Robin**: se fija una mezcla, $\dfrac{\partial u}{\partial n}+h\,(u-v)=0$ con $h>0$.
- **Periódica** (en un intervalo $[0,L]$): $u(0)=u(L)$ y $u_x(0)=u_x(L)$; liga los dos extremos entre sí.

En una barra caliente, Dirichlet es sumergir el extremo en hielo y agua ($u=0$); Neumann con $g=0$, **aislarlo** (no pasa calor: $u_x=0$, no $u=0$); Robin, dejarlo al aire a temperatura $v$, que roba más calor cuanto más caliente está; periódica, cerrar la barra en un anillo. En el extremo izquierdo la normal exterior apunta hacia $-x$, así que allí $\partial u/\partial n=-u_x$: **el signo cambia**. El significado físico se desarrolla en el [cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html).

*Diagrama: **Qué exige cada borde en la gráfica.** Dirichlet fija la altura y deja libre la pendiente; Neumann fija la pendiente y deja libre la altura; Robin obliga a la tangente a pasar por un punto exterior; periódica iguala valor y pendiente en los dos extremos.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#01-diagrama-4))

Robin tiene una lectura geométrica limpia, en el extremo izquierdo de $[0,L]$: la condición es $-u_x(0)+h(u(0)-v)=0$, o sea $u_x(0)=h\,(u(0)-v)$. La tangente en $x=0$ es $y=u(0)+u_x(0)\,x$, y en $x=-1/h$ vale $u(0)-u_x(0)/h=v$. Así, todos los perfiles que cumplen Robin tienen una tangente que pasa por el **mismo punto** $(-1/h,\,v)$. Cuando $h\to\infty$ el punto llega al borde (Dirichlet) y cuando $h\to0$ se va al infinito y la tangente queda horizontal (aislado).

> **Laboratorio interactivo: Condiciones de frontera: elige el borde de cada extremo y mira qué exige en la gráfica**
>
> Elige el tipo de cada extremo de $[0,\pi]$; el deslizador de la altura en el centro muestra que las condiciones dejan libertad (hay muchos perfiles que las cumplen). Arranca con los dos extremos de Dirichlet a $0$. Prueba Neumann con pendiente $0$ en ambos (aislados), Robin moviendo $h$ (al crecer, el punto hueco se acerca al borde; al bajar, se aleja, sale de la gráfica y la tangente queda casi horizontal) y la periódica.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#01-lab-2

¿Cuántos datos hacen falta? Depende de la ecuación. Para el transporte con $c>0$ en la semirrecta $x>0$ solo se puede dar el dato en el extremo $x=0$ por donde **entra** la mancha; en el otro extremo de un canal la tinta sale con el valor que ya trae, y fijarlo ahí contradiría la ecuación. El calor pide una condición en cada extremo y un dato inicial; la onda, además, la velocidad inicial (es de segundo orden en $t$); Laplace, solo el borde.

## Problemas bien planteados en el sentido de Hadamard

**Definición 1.8** (problema bien planteado). Un problema (ecuación más datos) está **bien planteado** (*well-posed*) si (1) **existe** una solución, (2) es **única** y (3) **depende continuamente de los datos**: datos cercanos dan soluciones cercanas. Si falla una de las tres, está **mal planteado** (*ill-posed*).

La tercera es la que casi nadie comprueba y la que más importa: los datos vienen de medidas con error. «Cercano» exige elegir cómo medir; aquí, el máximo del valor absoluto de la diferencia.

Jacques Hadamard dio en 1902 la noción y, en sus lecciones de 1923, el ejemplo que la justifica: el **problema de Cauchy** para Laplace, es decir, dar $u$ y $u_y$ en la recta $y=0$.

**Teorema 1.9** (ejemplo de Hadamard). Para $n\ge1$ considera $\Delta u=0$ en $y>0$ con $u(x,0)=0$ y $u_y(x,0)=\dfrac{\operatorname{sen}nx}{n}$, con $x\in[0,\pi]$. La función

$$
u_n(x,y)=\frac{\operatorname{sen}nx\,\operatorname{senh}ny}{n^2}
$$

es solución. Los datos tienden a $0$ uniformemente cuando $n\to\infty$, pero para cada $y>0$, $\displaystyle\max_x|u_n(x,y)|\to\infty$. El problema de Cauchy para Laplace **no depende continuamente** de los datos.

**Demostración · [Teorema 1.9](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#edp01-hadamard).** *Idea:* una oscilación rápida del dato se multiplica por un crecimiento exponencial en la otra variable.

$(u_n)_{xx}=-\operatorname{sen}nx\,\operatorname{senh}ny$ y $(u_n)_{yy}=+\operatorname{sen}nx\,\operatorname{senh}ny$, así que la suma es $0$. En $y=0$, $\operatorname{senh}0=0$ da $u_n=0$; y $(u_n)_y=\operatorname{sen}(nx)\cosh(ny)/n$ vale $\operatorname{sen}(nx)/n$. El dato tiene máximo $1/n\to0$. El máximo de $|\operatorname{sen}nx|$ en $[0,\pi]$ es $1$, así que $\max_x|u_n(x,y)|=\operatorname{senh}(ny)/n^2$. Como $\operatorname{senh}z=(e^z-e^{-z})/2\ge(e^z-1)/2$ y $e^z\ge z^3/6$ para $z\ge0$,

$$
\frac{\operatorname{senh}ny}{n^2}\ge\frac{n^3y^3/6-1}{2n^2}\longrightarrow\infty .
$$

La solución con dato nulo es $u=0$; datos a distancia $1/n$ de ese dato nulo dan soluciones a distancia arbitrariamente grande de $u=0$.

∎

Con $y=1$, el máximo es $1{,}1752$ para $n=1$; $2{,}96813$ para $n=5$; $110{,}132$ para $n=10$ y $606\,456$ para $n=20$, mientras el dato baja de $1$ a $0{,}05$.

*Diagrama: **Dato pequeño, respuesta enorme.** En escala logarítmica, el máximo del dato baja poco a poco y el de la solución sube sin límite.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#01-diagrama-5))

El mismo dato en la ecuación del calor, $u(x,0)=\operatorname{sen}(nx)/n$ (ahí es el valor inicial), da $u=e^{-n^2t}\operatorname{sen}(nx)/n$: la solución siempre queda por debajo del dato y la oscilación rápida desaparece antes que ninguna.

> **Laboratorio interactivo: Hadamard: perturba el dato de Cauchy de Laplace con sen(nx)/n y compara con el calor**
>
> Sube $n$ y mira: el dato se hace pequeño, la solución de Laplace a la altura $y$ crece (su gráfica tiene escala propia: mira los números del eje) y la del calor, en el instante $t=y$, se apaga. El último gráfico usa escala logarítmica. Arranca en $n=5$, $y=1$: el máximo de Laplace es $2{,}96813$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#01-lab-3

El calor, en cambio, está mal planteado **hacia atrás**. Si conoces la temperatura en $t=T$ y quieres la inicial, la función $w_n=\operatorname{sen}(nx)\,e^{-n^2(t-T)}/n$ resuelve $u_t=u_{xx}$, vale $\operatorname{sen}(nx)/n$ (pequeño) en $t=T$ y $e^{n^2T}\operatorname{sen}(nx)/n$ (enorme) en $t=0$. Reconstruir el pasado de una difusión amplifica cualquier error, y por eso los **problemas inversos** (*inverse problems*: deducir la causa a partir del efecto) necesitan regularización.

## La clasificación de las ecuaciones de segundo orden: elípticas, parabólicas e hiperbólicas

Las ecuaciones lineales de segundo orden en dos variables tienen la forma

$$
\begin{aligned}
&A\,u_{xx}+B\,u_{xy}+C\,u_{yy}\\
&\quad+D\,u_x+E\,u_y+F\,u=G,
\end{aligned}\tag{1.2}
$$

donde los coeficientes pueden depender de $(x,y)$ (una de las variables puede ser el tiempo). Lo que manda es la **parte principal** (*principal part*), $A\,u_{xx}+B\,u_{xy}+C\,u_{yy}$.

**Definición 1.10** (tipos de ecuaciones de segundo orden). En un punto, con $(A,B,C)\ne(0,0,0)$, la ecuación [(1.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#eq:edp01-segundo) es **elíptica** (*elliptic*) si $B^2-4AC<0$, **parabólica** (*parabolic*) si $B^2-4AC=0$ e **hiperbólica** (*hyperbolic*) si $B^2-4AC>0$.

El nombre viene de la cónica $A\xi^2+B\xi\eta+C\eta^2=1$, que es elipse, par de rectas paralelas o hipérbola según el signo (la parabólica recuerda a una parábola, cuyo término cuadrático es un cuadrado perfecto). Ojo: con el convenio $A u_{xx}+2B u_{xy}+C u_{yy}$ el discriminante es $B^2-AC$. Aquí usamos $B$ **sin el 2**.

| $(A,B,C)$ | $B^2-4AC$ | Tipo |
|---|---|---|
| Laplace $(1,0,1)$ | $-4$ | elíptica |
| Calor $(k,0,0)$ | $0$ | parabólica |
| Ondas $(c^2,0,-1)$ | $4c^2$ | hiperbólica |

*Diagrama: **Clasificar en cuatro pasos.** Leer $A$, $B$, $C$; calcular el discriminante en cada punto; mirar el signo; y hallar las direcciones características.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#01-diagrama-6))

En el calor y las ondas de la tabla la segunda variable es $y=t$. El tipo puede cambiar de un punto a otro. La ecuación de **Tricomi** (*Tricomi equation*) $y\,u_{xx}+u_{yy}=0$ tiene $B^2-4AC=-4y$: elíptica donde $y>0$, hiperbólica donde $y<0$ y parabólica en la recta $y=0$. Aparece en el flujo de gas que pasa de subsónico a supersónico.

*Diagrama: **Tricomi cambia de tipo.** Las curvas verdes son las características de la zona hiperbólica, $x=\pm\tfrac23(-y)^{3/2}+\text{cte}$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#01-diagrama-7))

¿Depende el tipo de las coordenadas que elegimos? No.

**Teorema 1.11** (la clasificación no cambia al cambiar de coordenadas). Sea $(x,y)\mapsto(\xi,\eta)$ un cambio de coordenadas de clase $C^2$ con **jacobiano** (*Jacobian*) $J=\xi_x\eta_y-\xi_y\eta_x\ne0$. Si la parte principal en $(\xi,\eta)$ es $A'u_{\xi\xi}+B'u_{\xi\eta}+C'u_{\eta\eta}$, entonces $B'^2-4A'C'=J^2\,(B^2-4AC)$. El tipo se conserva.

**Demostración · [Teorema 1.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#edp01-invariancia).** Por la regla de la cadena ([cambio de variables](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html)), $u_x=u_\xi\xi_x+u_\eta\eta_x$ y $u_y=u_\xi\xi_y+u_\eta\eta_y$. Al derivar otra vez, los términos de segundo orden son

$$
\begin{aligned}
u_{xx}&=\xi_x^2u_{\xi\xi}+2\xi_x\eta_x u_{\xi\eta}\\
&\quad+\eta_x^2u_{\eta\eta}+\dots\\
u_{xy}&=\xi_x\xi_y u_{\xi\xi}\\
&\quad+(\xi_x\eta_y+\xi_y\eta_x)u_{\xi\eta}\\
&\quad+\eta_x\eta_y u_{\eta\eta}+\dots\\
u_{yy}&=\xi_y^2u_{\xi\xi}+2\xi_y\eta_y u_{\xi\eta}\\
&\quad+\eta_y^2u_{\eta\eta}+\dots
\end{aligned}
$$

donde los puntos son términos con $u_\xi$, $u_\eta$, que no están en la parte principal. Agrupando, con la matriz simétrica $M=\begin{pmatrix}A&B/2\\B/2&C\end{pmatrix}$ y $Q=\begin{pmatrix}\xi_x&\xi_y\\\eta_x&\eta_y\end{pmatrix}$, se lee que $M'=QMQ^{\mathsf T}$. Entonces $\det M'=(\det Q)^2\det M=J^2\det M$. Como $B^2-4AC=-4\det M$, se obtiene la fórmula, y $J^2>0$.

∎

**Proposición 1.12** (formas canónicas con coeficientes constantes). Si $A,B,C$ son constantes, un cambio lineal de coordenadas (y, si hace falta, un factor constante en la ecuación) reduce la parte principal a su **forma canónica** (*canonical form*): $u_{\xi\xi}+u_{\eta\eta}$ (elíptica), $u_{\xi\xi}-u_{\eta\eta}$ (hiperbólica) o $u_{\xi\xi}$ (parabólica).

**Demostración · [Proposición 1.12](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#edp01-canonica).** $M$ es simétrica, así que hay una matriz ortogonal $R$ con $RMR^{\mathsf T}=\operatorname{diag}(\lambda_1,\lambda_2)$ ([teorema espectral](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html)). Tomando $Q=R$ y luego reescalando cada coordenada por $1/\sqrt{|\lambda_i|}$ (si $\lambda_i\ne0$), los coeficientes diagonales quedan en $\pm1$ o $0$. El determinante $\lambda_1\lambda_2$ es positivo (mismo signo: elíptica, y cambiando el signo de toda la ecuación si hace falta queda $+,+$), negativo (signos opuestos: hiperbólica) o cero (parabólica; uno de los dos no es nulo porque $M\ne0$).

∎

> **Laboratorio interactivo: Clasificador: mueve A, B y C y mira el tipo y sus características**
>
> Elige un ejemplo o mueve los coeficientes. A la izquierda, las características en el plano; a la derecha, la cónica. El deslizador de giro cambia de coordenadas: los coeficientes cambian, el discriminante y el tipo no (un giro tiene $J=1$). Prueba $u_{xx}+3u_{xy}+u_{yy}$ y halla el valor de $B$ en el que pasa de elíptica a hiperbólica cuando $A=C=1$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#01-lab-4

## El problema de Cauchy y las curvas características

El **problema de Cauchy** (*Cauchy problem*) da, en una curva $\Gamma$, los valores de $u$ y de su derivada normal, y pide la solución cerca de $\Gamma$. ¿Cuándo bastan esos datos para saber todas las derivadas segundas sobre $\Gamma$?

**Teorema 1.13** (curvas características). Sea $\Gamma$ una curva $(x(s),y(s))$ con $(x',y')\ne(0,0)$, y supón conocidos sobre ella $u_x$ y $u_y$ (que salen de $u$ y $\partial u/\partial n$). La ecuación [(1.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#eq:edp01-segundo) determina $u_{xx},u_{xy},u_{yy}$ sobre $\Gamma$ si y solo si

$$
A\,y'^2-B\,x'y'+C\,x'^2\ne0 .
$$

Las curvas donde esa expresión es $0$ se llaman **características** (*characteristic curves*).

**Demostración · [Teorema 1.13](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#edp01-cauchy).** Derivando a lo largo de $\Gamma$ las funciones conocidas $u_x$ y $u_y$:

$$
\begin{gathered}
\frac{d}{ds}u_x=x'\,u_{xx}+y'\,u_{xy},\\
\frac{d}{ds}u_y=x'\,u_{xy}+y'\,u_{yy}.
\end{gathered}
$$

Junto con la ecuación, $A u_{xx}+B u_{xy}+C u_{yy}=G-Du_x-Eu_y-Fu$, son tres ecuaciones lineales para las tres derivadas segundas, con matriz de coeficientes

$$
\begin{pmatrix}x'&y'&0\\0&x'&y'\\A&B&C\end{pmatrix}.
$$

Desarrollando por la primera columna, su determinante es $x'(x'C-y'B)+A\,y'^2=Ay'^2-Bx'y'+Cx'^2$. El sistema tiene solución única exactamente cuando no es cero.

∎

En términos de la pendiente $m=dy/dx$, las direcciones características resuelven $Am^2-Bm+C=0$, cuyo discriminante es el mismo $B^2-4AC$. Si $A=0$, esa ecuación pierde una dirección, la vertical: $dx=0$ (las rectas $x=\text{cte}$) también es característica. De ahí, contando la vertical: dos familias si es hiperbólica, una si es parabólica y ninguna real si es elíptica. Para las ondas $u_{tt}=c^2u_{xx}$ son las rectas $x\pm ct=\text{cte}$; para el calor, las rectas $t=\text{cte}$.

Sobre una característica los datos no alcanzan y además **no son libres**: la ecuación les impone una relación. Si no la cumplen no hay solución; si la cumplen hay muchas. Para datos analíticos sobre una curva no característica, el teorema de [Cauchy-Kovalevskaya](https://en.wikipedia.org/wiki/Cauchy%E2%80%93Kovalevskaya_theorem) da una solución local única. Pero existir localmente no es estar bien planteado: en el ejemplo de Hadamard la recta $y=0$ no es característica y los datos son analíticos, y aun así la solución salta.

*Diagrama: **Transversal o característica.** A la izquierda, cada recta característica toca $\Gamma$ una vez y el dato viaja por ella. A la derecha, $\Gamma$ es ella misma una característica y el resto del plano queda sin información.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#01-diagrama-8))

## La ecuación de transporte y el método de características de primer orden

Volvamos a la mancha. La idea es mirar la solución desde una barca que va con el agua.

**Teorema 1.14** (todas las soluciones del transporte). Sea $c$ una constante. Las soluciones $C^1$ de $u_t+c\,u_x=0$ en $\mathbb R^2$ son exactamente las funciones $u(x,t)=F(x-ct)$ con $F\in C^1(\mathbb R)$. En particular, con $u(x,0)=f(x)$ de clase $C^1$, hay una sola solución, $u=f(x-ct)$.

**Demostración · [Teorema 1.14](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#edp01-todas).** *Idea:* en coordenadas que acompañan a la corriente la ecuación dice «nada cambia».

Si $u=F(x-ct)$, entonces $u_t=-cF'$ y $u_x=F'$, así que $u_t+cu_x=0$. Recíprocamente, sea $u$ solución y define $v(\xi,s)=u(\xi+cs,s)$. Por la regla de la cadena, $v_s=c\,u_x+u_t=0$ en todo el plano. Para cada $\xi$ fijo, $v(\xi,\cdot)$ es una función de una variable en todo $\mathbb R$ con derivada nula, así que es constante: $v(\xi,s)=v(\xi,0)=:F(\xi)$, con $F\in C^1$. Con $\xi=x-ct$ y $s=t$, $u(x,t)=F(x-ct)$. El dato inicial fija $F=f$.

∎

Las rectas $x-ct=\text{cte}$ son las características: a lo largo de cada una $u$ es constante. Para $c=2$ y el dato gaussiano, $u(3,1)=e^{-(3-2)^2}=e^{-1}=0{,}367879$: es el valor que tenía el punto $x=1$ al empezar. Si el dato tiene una esquina, $u=f(x-ct)$ sigue teniendo sentido pero no es solución clásica: es una **solución débil** (*weak solution*), tema del [cap. 13](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html).

> **Laboratorio interactivo: La ecuación de transporte: dibuja un perfil y míralo viajar por las características**
>
> Elige un perfil o dibújalo con el dedo o el ratón en el panel de arriba (empieza en $t=0$). Mueve $c$ y $t$, y toca el plano $(x,t)$ para elegir un punto: la recta gruesa lo une con su pie en $t=0$. Arranca en la galería, con $c=2$, $t=1$ y $x=3$: $u(3,1)=0{,}367879$. Prueba con $c$ negativo y con $c=0$.
>
> Dibuja arriba tu propio perfil inicial. Toca el plano de abajo para elegir el punto (x, t).
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#01-lab-5

El método se extiende a cualquier ecuación de primer orden **cuasilineal**

$$
\begin{gathered}
a(x,y,u)\,u_x+b(x,y,u)\,u_y\\
=c(x,y,u).
\end{gathered}
$$

Las **curvas características** de primer orden son las soluciones del sistema ordinario $x'=a$, $y'=b$, y sobre ellas $\dfrac{d}{ds}u=u_x x'+u_y y'=c$. La EDP se convierte en ecuaciones ordinarias.

*Diagrama: **Resolver por características.** El paso decisivo es el cuarto: la curva de datos $\Gamma$ no puede ser tangente a las características.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#01-diagrama-9))

**Ejemplo 1.15** (coeficientes variables). Para $u_x+x\,u_y=0$, las características cumplen $dx/ds=1$, $dy/ds=x$, o sea $dy/dx=x$, que da $y-\tfrac{x^2}{2}=k$. Como $c=0$, $u$ es constante en cada una: $u=F\big(y-\tfrac{x^2}{2}\big)$.

Que no falten soluciones: sea $v(x,k)=u(x,k+x^2/2)$. Entonces $v_x=u_x+x\,u_y=0$, así que $v$ solo depende de $k$, como antes. Con $u(0,y)=f(y)$ (la recta $x=0$ es transversal) queda $u=f(y-x^2/2)$.

**Ejemplo 1.16** (con término de orden cero). En $u_t+2u_x=-u$ las características son $x-2t=\text{cte}$ y sobre ellas $du/dt=-u$: la mancha se traslada y se degrada. Con $u(x,0)=e^{-x^2}$, $u(x,t)=e^{-t}e^{-(x-2t)^2}$, y $u(3,1)=e^{-2}=0{,}135335$.

**Proposición 1.17** (dato sobre una característica). Para $u_t+c\,u_x=0$ con el dato $u=g$ sobre la recta $x=ct$: si $g$ no es constante no hay solución; si $g\equiv g_0$, hay infinitas.

**Demostración · [Proposición 1.17](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#edp01-mal-dato).** Toda solución es $F(x-ct)$, que en la recta $x=ct$ vale $F(0)$, una constante. Si $g$ no lo es, no hay solución. Si $g=g_0$, cualquier $F\in C^1$ con $F(0)=g_0$ sirve, y hay infinitas.

∎

### Práctica (en la terminal): Resolver dos EDP de primer orden con SymPy y dibujar el transporte

Vas a crear la carpeta de prácticas del curso, `edp`, con su **entorno virtual** (*virtual environment*); todos los capítulos la usan. Necesitas Python 3.10 o más reciente.

```
# Windows
mkdir $HOME\edp
cd $HOME\edp
python -m venv .venv
.venv\Scripts\activate
pip install numpy scipy matplotlib sympy

# macOS y Linux
mkdir -p ~/edp
cd ~/edp
python3 -m venv .venv
source .venv/bin/activate
pip install numpy scipy matplotlib sympy
```

1. Guarda este programa como `transporte.py` dentro de la carpeta.

```
"""Práctica del capítulo 1: resolver dos ecuaciones de primer orden con SymPy y dibujar el transporte."""
import sys

import matplotlib.pyplot as plt
import numpy as np
from sympy import Eq, Function, exp, lambdify, symbols
from sympy.solvers.pde import checkpdesol, pdsolve

sys.stdout.reconfigure(encoding="utf-8")
x, t, y, c = symbols("x t y c", real=True)
u = Function("u")

ecuacion1 = Eq(u(x, t).diff(t) + c * u(x, t).diff(x), 0)
solucion1 = pdsolve(ecuacion1)
print("u_t + c u_x = 0  ->", solucion1)
print("comprobación:", checkpdesol(ecuacion1, solucion1))

v = Function("u")(x, y)
ecuacion2 = Eq(v.diff(x) + x * v.diff(y), 0)
solucion2 = pdsolve(ecuacion2)
print("u_x + x u_y = 0  ->", solucion2)
print("comprobación:", checkpdesol(ecuacion2, solucion2))

# Elegir la función arbitraria con el dato inicial u(x, 0) = exp(-x^2) y c = 2
u_exacta = lambdify((x, t), exp(-(x - 2 * t) ** 2))
print("u(3, 1) =", round(float(u_exacta(3, 1)), 6))
print("la misma característica: u(1, 0) =", round(float(u_exacta(1, 0)), 6))

fig, (a, b) = plt.subplots(1, 2, figsize=(11, 4))
xs = np.linspace(-3, 8, 600)
for instante in (0, 1, 2):
    a.plot(xs, u_exacta(xs, instante), label=f"t = {instante}")
a.set_xlabel("x")
a.set_title("Perfiles de u")
a.legend()

X, T = np.meshgrid(xs, np.linspace(0, 2.5, 300))
b.pcolormesh(X, T, u_exacta(X, T), cmap="magma", shading="auto")
for pie in range(-2, 8):
    b.plot(pie + 2 * T[:, 0], T[:, 0], "w--", lw=0.8)
b.set_xlim(-3, 8)
b.set_xlabel("x")
b.set_ylabel("t")
b.set_title("Plano (x, t) y características x - 2t = cte")
fig.tight_layout()
plt.savefig("transporte.png", dpi=120)
plt.show()
```

2. Ejecútalo con el entorno activado.

```
python transporte.py
```

En esta máquina imprimió esto y guardó `transporte.png`:

```
u_t + c u_x = 0  -> Eq(u(x, t), F(-c*t + x))
comprobación: (True, 0)
u_x + x u_y = 0  -> Eq(u(x, y), F(-x**2/2 + y))
comprobación: (True, 0)
u(3, 1) = 0.367879
la misma característica: u(1, 0) = 0.367879
```

**Qué observar:** la solución es una función arbitraria `F` de una combinación de variables que es constante a lo largo de cada característica, $x-ct$ en la primera y $y-x^2/2$ en la segunda. En la imagen, cada franja de color sigue una recta blanca.

> **En la práctica.** **El tipo decide el método.** Las bibliotecas de **elementos finitos** (*finite elements*) como [FEniCS](https://fenicsproject.org/) y de **volúmenes finitos** (*finite volumes*) como [OpenFOAM](https://www.openfoam.com/) resuelven problemas muy distintos, y una elíptica se resuelve como un sistema grande de una vez, una parabólica avanzando en el tiempo y una hiperbólica siguiendo la información a su velocidad (el volumen finito nace de conservaciones como la [(1.1)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#eq:edp01-transporte)). El [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html) estudia la estabilidad de esos esquemas. En el otro sentido, medir una temperatura y deducir lo que la causó, o enfocar una foto borrosa, son problemas inversos: mal planteados, como el calor hacia atrás.

Con este vocabulario se puede leer el mapa de lo que viene.

*Diagrama: **Trece capítulos en cinco partes.** De las ecuaciones a Fourier, las ondas, más dimensiones y las fuentes con funciones de Green y transformadas.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html#01-diagrama-10))

## Ejercicios

**Ejercicio 1.1** ★☆☆. Di el orden y si son lineales, homogéneas o no: (a) $u_t=u_{xxx}$; (b) $u_t+u^2u_x=0$; (c) $\Delta u=x^2$; (d) $u_{xy}+e^xu=0$.

**Pista.** Mira si $u$ o sus derivadas aparecen multiplicadas entre sí, o dentro de una función no lineal.

**Solución.** (a) orden 3, lineal homogénea. (b) orden 1, no lineal. (c) orden 2, lineal con fuente. (d) orden 2, lineal homogénea (el coeficiente $e^x$ puede depender de las variables).

**Ejercicio 1.2** ★☆☆. Clasifica en cada región del plano $x^2u_{xx}-y^2u_{yy}=0$ y $u_{xx}+4u_{xy}+4u_{yy}=0$.

**Pista.** Calcula $B^2-4AC$ y mira dónde se anula.

**Solución.** La primera: $A=x^2$, $B=0$, $C=-y^2$, discriminante $4x^2y^2$: hiperbólica fuera de los ejes; en los ejes es parabólica, salvo en el origen, donde no queda parte principal. La segunda: $16-16=0$, parabólica en todo el plano.

**Ejercicio 1.3** ★☆☆. En el transporte de la galería, ¿cuándo llega la cresta a $x=10$? ¿Cuánto vale $u(10,4)$?

**Pista.** La cresta viaja con $x=2t$.

**Solución.** En $t=5$. Con $t=4$, $u(10,4)=e^{-(10-8)^2}=e^{-4}=0{,}018316$.

**Ejercicio 1.4** ★★☆. Resuelve $u_x+x\,u_y=0$ con $u(0,y)=\operatorname{sen}y$. ¿Qué pasa si das el dato sobre la curva $y=x^2/2$?

**Pista.** Toda solución es $F(y-x^2/2)$.

**Solución.** $u=\operatorname{sen}(y-x^2/2)$. Sobre $y=x^2/2$, que es una característica, $u=F(0)$ es constante: con un dato no constante no hay solución; con un dato constante hay infinitas.

**Ejercicio 1.5** ★★☆. Reduce $u_{xx}+2u_{xy}+u_{yy}=0$ a forma canónica y halla su solución general $C^2$.

**Pista.** Toma $\xi=x-y$, $\eta=y$.

**Solución.** $u_x=u_\xi$, $u_y=-u_\xi+u_\eta$, luego $u_{xx}=u_{\xi\xi}$, $u_{xy}=-u_{\xi\xi}+u_{\xi\eta}$ y $u_{yy}=u_{\xi\xi}-2u_{\xi\eta}+u_{\eta\eta}$. La suma es $u_{\eta\eta}=0$, que integra $u=F(\xi)+\eta\,G(\xi)=F(x-y)+y\,G(x-y)$, con $F,G\in C^2$.

**Ejercicio 1.6** ★★☆. Muestra que $u=x/(1+t)$ resuelve $u_t+u\,u_x=0$ (con $t>-1$) pero $2u$ no. ¿Contradice el principio de superposición?

**Pista.** Calcula el residuo de $2u$.

**Solución.** $u_t=-x/(1+t)^2$ y $u\,u_x=x/(1+t)^2$: suman $0$. Para $w=2u$: $w_t+w\,w_x=-2x/(1+t)^2+4x/(1+t)^2=2x/(1+t)^2\ne0$. No contradice nada: el principio pide linealidad y Burgers no lo es.

**Ejercicio 1.7** ★★★. Muestra que el problema $u_t=u_{xx}$ con dato en $t=1$ y solución pedida en $t=0$ no depende continuamente del dato. ¿Cuánto se amplifica el dato con $n=5$?

**Pista.** Usa $w_n=\operatorname{sen}(nx)\,e^{-n^2(t-1)}/n$.

**Solución.** $w_n$ cumple $(w_n)_t=-n^2w_n=(w_n)_{xx}$. En $t=1$ tiene máximo $1/n\to0$; en $t=0$, $e^{n^2}/n\to\infty$, porque $e^{n^2}\ge n^4/2$. Con $n=5$ el factor es $e^{25}\approx7{,}2\cdot10^{10}$.

**Ejercicio 1.8** ★★★. Sea $u\in C^1$ solución de $u_t+c(x)\,u_x=0$ con $c$ continua y $c(x)>0$ con derivada continua. Demuestra que $u$ es constante sobre las curvas $\dfrac{dx}{dt}=c(x)$ y halla la solución para $c(x)=x$ en $x>0$ con $u(x,0)=f(x)$.

**Pista.** Deriva $u(x(t),t)$ con la regla de la cadena.

**Solución.** $\frac d{dt}u(x(t),t)=u_x\,x'+u_t=c(x)u_x+u_t=0$. Con $c=x$, $x(t)=x_0e^t$, así que $x_0=xe^{-t}$ y $u(x,t)=f(xe^{-t})$, que está definida para todo $t$ porque las curvas no se cruzan.

## Con la IA

### Prompt para la IA: Ponme a prueba: tipo y datos

```
Dame una ecuación en derivadas parciales de segundo orden con coeficientes constantes o variables. Yo diré su orden, si es lineal, su tipo (con B² − 4AC, sin el 2) y qué condiciones le pondrías. Corrígeme y, si me equivoco, pídeme que justifique antes de darme la respuesta.
```

### Prompt para la IA: Revisa mi solución por características

```
Voy a resolver una ecuación de primer orden a u_x + b u_y = c con un dato en una curva. Señala el primer paso que no esté justificado (en especial si no comprobé que la curva no sea tangente a las características) sin darme la solución completa.
```

## La idea clave

Una EDP relaciona las derivadas de una función de varias variables y, sola, tiene infinitas soluciones; los datos la fijan, y solo algunas parejas de ecuación y datos están bien planteadas. **El tipo de una ecuación de segundo orden (elíptica, parabólica o hiperbólica) decide qué datos pide y cómo se comportan sus soluciones.**

## Pruébate

### Pruébate

- **¿Qué condición le falta a la solución general $F(x-ct)$ para ser una sola?**
  Respuesta: Un dato sobre una curva transversal a las características, por ejemplo $u(x,0)$.
- **¿Cuáles son las tres exigencias de Hadamard?**
  Respuesta: Existencia, unicidad y dependencia continua de los datos.
- **¿Qué significa aislar un extremo de una barra?**
  Respuesta: $u_x=0$ (no pasa calor), no $u=0$.
- **¿Cuál es el tipo de $u_t=k\,u_{xx}$?**
  Respuesta: Parabólica.
- **¿Cuándo vale la superposición?**
  Respuesta: Con ecuaciones lineales homogéneas y condiciones homogéneas.
- **¿Por qué las ecuaciones elípticas no tienen características reales?**
  Respuesta: Porque $Am^2-Bm+C=0$ tiene discriminante negativo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una onda de choque y por qué aparece en la ecuación de Burgers aunque el dato inicial sea suave?
   Pista: busca «Burgers equation shock formation».
2. ¿Qué es la regularización de Tikhonov y cómo arregla un problema mal planteado?
   Pista: busca «Tikhonov regularization».
3. ¿Qué es una función analítica de varias variables, la hipótesis de Cauchy-Kovalevskaya?
   Pista: busca «analytic function several variables».
4. ¿Qué pasa con la clasificación en tres o más variables, donde aparecen ecuaciones «ultrahiperbólicas»?
   Pista: busca «ultrahyperbolic equation».

## Para saber más

### Para saber más

- [Partial differential equation](https://en.wikipedia.org/wiki/Partial_differential_equation) · panorama, clasificación y ejemplos, en inglés
- [Well-posed problem](https://en.wikipedia.org/wiki/Well-posed_problem) · las condiciones de Hadamard, en inglés
- [Method of characteristics](https://en.wikipedia.org/wiki/Method_of_characteristics) · el método para primer orden, con ecuaciones cuasilineales, en inglés
- [Tricomi equation](https://en.wikipedia.org/wiki/Tricomi_equation) · la ecuación que cambia de tipo, en inglés
- [Jacques Hadamard en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Hadamard/) · su vida y su obra, en inglés
- [PDE en SymPy](https://docs.sympy.org/latest/modules/solvers/pde.html) · la función pdsolve de la práctica, en inglés
- [MIT OpenCourseWare 18.303, Linear Partial Differential Equations](https://ocw.mit.edu/courses/18-303-linear-partial-differential-equations-fall-2006/) · apuntes de un curso completo, en inglés
