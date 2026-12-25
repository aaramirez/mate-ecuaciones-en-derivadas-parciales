---
titulo: "Transformadas integrales y dominios infinitos"
curso: "Ecuaciones en derivadas parciales"
posicion: "Capítulo 13 de 13"
url: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Transformadas integrales y dominios infinitos

*Deja caer una gota de tinta en un canal muy largo y quieto. No hay extremos ni modos que sumar, y la mancha se ensancha en forma de campana. Este capítulo convierte las series de Fourier en una integral, con ella resuelve el calor en la recta y en la semirrecta, y cierra el curso mostrando qué significa resolver una ecuación cuando la solución no tiene derivadas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html.

El material de Matemática está en proceso de curado: puede tener errores.

Una gota de tinta cae en un tubo de agua quieta, tan largo que sus extremos no importan. La mancha no tiene dónde rebotar: se ensancha, se aclara y toma la forma de una campana. Lo mismo hace el calor que sueltas en un punto de una barra muy larga. Las herramientas de los capítulos anteriores pedían un intervalo, porque las **autofunciones** (*eigenfunctions*) vivían entre dos extremos. Aquí el intervalo se hace infinito, las frecuencias dejan de ser $1,2,3,\dots$ y pasan a ser todos los números reales, y la suma se vuelve una integral.

El problema es el del calor del [cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html), ahora en toda la recta:

$$
\begin{gathered}
u_t=k\,u_{xx},\\
u(x,0)=f(x),
\end{gathered}\tag{13.1}
$$

donde $u(x,t)$ es la temperatura (o la concentración de tinta), $k$ la **difusividad térmica** (*thermal diffusivity*), en m²/s, y $f$ el dato inicial. La leyenda de colores es la del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html): guiones grises para el dato y azul grueso para la solución. En el texto, «integrable» quiere decir continua a trozos en cada intervalo acotado y con $\int_{-\infty}^\infty|f|\,dx$ finita.

## De la serie a la integral de Fourier

> **Imagínalo así.** Una canción de tres minutos repetida sin fin se escribe con tonos cuyas frecuencias son múltiplos de una fundamental. Si la pista dura tres horas, la fundamental es sesenta veces más grave y los tonos disponibles están sesenta veces más juntos. Si dura para siempre, ya no hay huecos entre ellos: queda un continuo de frecuencias.

La idea es tomar una función que solo vive cerca del origen, repetirla con período $2L$, escribir su serie del [cap. 4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html) y alargar el período. Conviene la forma compleja de la serie, que junta seno y coseno con la fórmula de Euler $e^{i\theta}=\cos\theta+i\operatorname{sen}\theta$:

$$
\begin{gathered}
f(x)\sim\sum_{n=-\infty}^{\infty}c_n\,e^{i\omega_n x},\\
\omega_n=\frac{n\pi}{L},\\
c_n=\frac1{2L}\int_{-L}^{L}f(x)\,e^{-i\omega_n x}\,dx .
\end{gathered}\tag{13.2}
$$

Con la notación del curso, $c_0=a_0$ (el promedio) y $c_{\pm n}=\tfrac12(a_n\mp i\,b_n)$. Los $\omega_n$ son las **frecuencias** (*frequencies*), separadas por $\Delta\omega=\pi/L$. Si $f$ se anula fuera de $(-L,L)$, la integral es la misma en toda la recta, así que $2L\,c_n$ es una sola función de $\omega$ evaluada en $\omega_n$:

$$
\begin{gathered}
\hat f(\omega)=\int_{-\infty}^{\infty}f(x)\,e^{-i\omega x}\,dx,\\
c_n=\frac{\hat f(\omega_n)}{2L}.
\end{gathered}
$$

Sustituyendo y usando $1/(2L)=\Delta\omega/(2\pi)$,

$$
f(x)=\frac1{2\pi}\sum_{n=-\infty}^{\infty}\hat f(\omega_n)\,e^{i\omega_n x}\,\Delta\omega ,
$$

que es una **suma de Riemann** (*Riemann sum*) de la integral $\frac1{2\pi}\int\hat f(\omega)e^{i\omega x}\,d\omega$. Cuando $L\to\infty$ los puntos se aprietan y la suma tiende a la integral. Esto es una pista, no una demostración: la suma es infinita y el intervalo también. El resultado exacto es el teorema de inversión de la sección siguiente.

*Diagrama: **Los coeficientes se aprietan.** Para el escalón, $2L\,c_n$ cae siempre sobre la misma curva; al alargar el período solo aparecen más puntos entre los anteriores.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#13-diagrama-1))

> **Laboratorio interactivo: De la serie a la integral: alarga el período y mira los coeficientes apretarse hasta formar una curva continua**
>
> Elige $f$ y mueve $L$, o pulsa «Alargar el período». Arriba, la función repetida; en medio, los coeficientes $c_n$; abajo, $2L\,c_n$ sobre la curva de $\hat f$. Arranca en el escalón con $L=2$: $2L\,c_0=2$. Fíjate en que los $c_n$ se encogen como $1/L$ pero $2L\,c_n$ no cambia de curva.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#13-lab-1

El laboratorio usa la suma de todas las copias desplazadas $f(x+2Lm)$. Aunque $f$ no se anule fuera de $(-L,L)$, como $e^{-|x|}$, los coeficientes de esa suma siguen siendo exactamente $\hat f(\omega_n)/(2L)$: cada copia aporta un trozo de la integral de toda la recta.

## La transformada de Fourier y sus propiedades

**Definición 13.1** (transformada de Fourier). La **transformada de Fourier** (*Fourier transform*) de una función integrable $f$ es

$$
\begin{gathered}
\hat f(\omega)=\int_{-\infty}^{\infty}f(x)\,e^{-i\omega x}\,dx,\\
\omega\in\mathbb R .
\end{gathered}
$$

La convención de este curso pone el factor $\frac1{2\pi}$ en la inversa. Otros libros lo reparten como $1/\sqrt{2\pi}$ en las dos direcciones, o miden la frecuencia en ciclos y lo meten en el exponente; al comparar fórmulas hay que mirar cuál usan. La integral converge porque $|e^{-i\omega x}|=1$, y además $|\hat f(\omega)|\le\int|f|$.

El **producto de convolución** (*convolution*) de dos funciones es $(f*g)(x)=\int f(x-y)\,g(y)\,dy$: un promedio de $f$ alrededor de $x$ con pesos $g$.

**Teorema 13.2** (propiedades de la transformada). Sean $f$ y $g$ integrables. Entonces:

- la transformada es lineal, $\hat f$ es continua y acotada, y $\hat f(\omega)\to0$ si $|\omega|\to\infty$;
- traslación: la de $f(x-a)$ es $e^{-i\omega a}\hat f(\omega)$; modulación: la de $e^{iax}f(x)$ es $\hat f(\omega-a)$; escala ($a\neq0$): la de $f(ax)$ es $\hat f(\omega/a)/|a|$;
- derivada: si $f$ es continua, con $f'$ continua a trozos e integrable, $\widehat{f'}(\omega)=i\omega\,\hat f(\omega)$;
- multiplicar por $x$: si $xf$ es integrable, $\hat f$ es derivable y $(\hat f)'=\widehat{(-ix f)}$;
- convolución: si además $g$ es acotada, $\widehat{f*g}=\hat f\,\hat g$.

**Demostración · [Teorema 13.2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#edp13-propiedades).** *Linealidad y cota:* son propiedades de la integral. *Continuidad:* para cualquier $R>0$, como $|e^{-ihx}-1|\le\min(2,|hx|)$,

$$
\begin{gathered}
|\hat f(\omega+h)-\hat f(\omega)|\\
\le R|h|\int|f|+2\int_{|x|>R}|f| .
\end{gathered}
$$

Se elige $R$ para que el segundo término sea pequeño y luego $h$ para el primero.

*Decaimiento:* si $f$ es un escalón $1$ en $[a,b]$, su transformada es $(e^{-i\omega a}-e^{-i\omega b})/(i\omega)$, que tiende a $0$; por linealidad también las funciones escalonadas. Una integrable se aproxima por una escalonada $s$ con $\int|f-s|<\varepsilon$ (se corta a un intervalo grande y se aproxima cada tramo continuo), así que $|\hat f(\omega)|\le\varepsilon+|\hat s(\omega)|$. Es el lema de Riemann-Lebesgue del [cap. 4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html) en toda la recta.

*Traslación, modulación y escala:* son los cambios de variable $y=x-a$, sumar exponentes y $y=ax$.

*Derivada:* $f(x)=f(0)+\int_0^xf'$ tiene límites en $\pm\infty$ porque $f'$ es integrable, y esos límites son $0$ porque $f$ también lo es. Integrando por partes en $[-R,R]$,

$$
\begin{aligned}
&\int_{-R}^{R}f'e^{-i\omega x}\,dx\\
&\quad=\big[f\,e^{-i\omega x}\big]_{-R}^{R}\\
&\qquad+i\omega\int_{-R}^{R}f\,e^{-i\omega x}\,dx,
\end{aligned}
$$

y al hacer $R\to\infty$ el corchete desaparece.

*Multiplicar por $x$:* el cociente $(e^{-ihx}-1)/h$ está acotado por $|x|$ y tiende a $-ix$. La diferencia $\frac{\hat f(\omega+h)-\hat f(\omega)}h-\widehat{(-ixf)}(\omega)$ está acotada por $R^2|h|\int|f|+2\int_{|x|>R}|xf|$ para $|h|$ pequeño, y se hace pequeña igual que arriba.

*Convolución:* como $\iint|f(x-y)g(y)|\,dy\,dx=\int|f|\int|g|$ es finita, se puede cambiar el orden de integración (teorema de Fubini):

$$
\begin{aligned}
\widehat{f*g}(\omega)&=\int g(y)\,I(y)\,dy\\
&=\int g(y)\,e^{-i\omega y}\hat f(\omega)\,dy\\
&=\hat f(\omega)\,\hat g(\omega),\\
I(y)&=\int f(x-y)\,e^{-i\omega x}\,dx .
\end{aligned}
$$

∎

La propiedad de la derivada es la que manda en todo el capítulo: **derivar en $x$ es multiplicar por $i\omega$**, y derivar dos veces es multiplicar por $-\omega^2$. La misma propiedad dice que una función suave tiene una transformada que decae deprisa.

**Teorema 13.3** (la transformada de la gaussiana). Para $\sigma>0$, la transformada de $e^{-x^2/(2\sigma^2)}$ es $\sigma\sqrt{2\pi}\,e^{-\sigma^2\omega^2/2}$.

**Demostración · [Teorema 13.3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#edp13-gaussiana).** Primero $\sigma=1$: $f=e^{-x^2/2}$ cumple $f'=-xf$. Transformando los dos lados con las propiedades de la derivada y de multiplicar por $x$ (la de $xf$ es $i(\hat f)'$),

$$
\begin{gathered}i\omega\,\hat f=-i\,(\hat f)',\\\text{o sea}\quad(\hat f)'=-\omega\,\hat f .\end{gathered}
$$

Entonces $\hat f=C\,e^{-\omega^2/2}$, con $C=\hat f(0)=\int e^{-x^2/2}dx=\sqrt{2\pi}$ (la [integral de Gauss](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html)). Para otra $\sigma$, aplica la escala con $a=1/\sigma$.

∎

Una gaussiana tiene por transformada otra gaussiana, y si una es ancha la otra es estrecha. Ese es el patrón de las tablas.

*Diagrama: **Tres pares que hay que conocer.** La gaussiana decae deprisa; el escalón salta, y por eso su transformada solo decae como $1/\omega$; la exponencial tiene un pico y decae como $1/\omega^2$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#13-diagrama-2))

Los otros dos pares salen de integrar: para el escalón $1$ en $|x|<1$ es $2\operatorname{sen}\omega/\omega$, y para $e^{-|x|}$ es $2/(1+\omega^2)$ ([Ejercicio 13.1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#edp13-ejr-1)).

**Teorema 13.4** (inversión de Fourier, enunciada). Sea $f$ integrable y continua en $x$, con $\hat f$ integrable. Entonces

$$
f(x)=\frac1{2\pi}\int_{-\infty}^{\infty}\hat f(\omega)\,e^{i\omega x}\,d\omega .
$$

Si $f$ es suave a trozos, $\lim_{R\to\infty}\frac1{2\pi}\int_{-R}^{R}\hat f e^{i\omega x}d\omega$ es el promedio de los límites laterales en $x$.

No se demuestra aquí. Una consecuencia: dos funciones continuas e integrables con la misma transformada son iguales. Y para las de cuadrado integrable vale la **identidad de Plancherel** (*Plancherel identity*), $\int|f|^2dx=\frac1{2\pi}\int|\hat f|^2d\omega$, el análogo de Parseval; su marco es el de los [espacios de Hilbert](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html).

### Ancho en x, ancho en ω

Mide el ancho de una señal por la desviación típica de $|f|^2$: $\Delta x^2=\int x^2|f|^2\big/\int|f|^2$ con el centro en $0$, y lo mismo $\Delta\omega^2$ con $|\hat f|^2$. Si la señal está desplazada, $\Delta x$ se mide desde su centro $x_0=\int x|f|^2\big/\int|f|^2$: se pone $(x-x_0)^2$ en lugar de $x^2$.

**Proposición 13.5** (principio de incertidumbre). Si $f$ es $C^1$ y $f$, $f'$ y $xf$ son de cuadrado integrable, entonces $\Delta x\,\Delta\omega\ge\tfrac12$, con igualdad solo para las gaussianas $f=C\,e^{-\alpha x^2}$, $\alpha>0$.

**Demostración · [Proposición 13.5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#edp13-incertidumbre).** Por Plancherel y la propiedad de la derivada, $\Delta\omega^2=\int|f'|^2\big/\int|f|^2$ (la regla de la derivada se probó para $f'$ integrable; vale también con $f'$ de cuadrado integrable, y no lo demostramos). La derivada de $x|f|^2$ es $|f|^2+2x\operatorname{Re}(\bar ff')$, integrable, así que $x|f|^2$ tiene límite en $\pm\infty$; si no fuera $0$, $|f|^2$ se comportaría como $1/x$ y no sería integrable. Entonces

$$
\begin{aligned}
\int|f|^2&=-\int x\,(|f|^2)'\\
&=-2\operatorname{Re}\int x\,\bar f\,f' .
\end{aligned}
$$

Por [Cauchy-Schwarz](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html), el segundo miembro es a lo sumo $2\sqrt{\int x^2|f|^2}\sqrt{\int|f'|^2}$. Dividiendo por $\int|f|^2$ queda $1\le2\,\Delta x\,\Delta\omega$. La igualdad en Cauchy-Schwarz pide $f'=-\beta\,xf$ con $\beta\ge0$ real, o sea $f=Ce^{-\beta x^2/2}$.

∎

*Diagrama: **Estrecha en un lado, ancha en el otro.** Dos gaussianas y sus transformadas, dibujadas con máximo $1$. Apretar la señal ensancha su espectro.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#13-diagrama-3))

> **Laboratorio interactivo: Espectro: dibuja una señal y mira su transformada de Fourier, con el ancho de una contra el de la otra**
>
> Elige una señal o dibújala en el panel de arriba. Abajo, el módulo de $\hat f$ y sus partes real e imaginaria. Arranca en la gaussiana con $\sigma=1$: $|\hat f(0)|=\sqrt{2\pi}=2{,}506628$ y $\Delta x\,\Delta\omega=0{,}5$. Mueve el desplazamiento $a$: el módulo no cambia, solo la fase. Prueba el escalón, que salta, y dibuja una señal con picos.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#13-lab-2

## El calor en la recta: el núcleo del calor y la difusión gaussiana

Transforma [(13.1)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#eq:edp13-calor) en la variable $x$, suponiendo que se puede derivar en $t$ bajo la integral. La derivada segunda pasa a ser $-\omega^2$, y la **ecuación en derivadas parciales** (EDP, *partial differential equation*) se convierte en una **ecuación diferencial ordinaria** (EDO, *ordinary differential equation*) **para cada frecuencia**:

$$
\hat u_t=-k\,\omega^2\,\hat u,\qquad\hat u(\omega,0)=\hat f(\omega),
$$

con solución $\hat u=\hat f(\omega)\,e^{-k\omega^2t}$. Cada frecuencia se apaga por separado, y las altas mucho antes: es el factor $e^{-kn^2t}$ del [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html), ahora con $\omega$ continua: es el espectro continuo que anunció el [cap. 10](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html). (Otros escriben $e^{-k^2t}$, con $k$ como frecuencia; aquí la frecuencia es $\omega$ y $k$ es la difusividad.)

Por la regla de la convolución, $u=G*f$ si $G$ es la función cuya transformada es $e^{-k\omega^2t}$. Con $\sigma^2=2kt$ en el [Teorema 13.3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#edp13-gaussiana) y dividiendo por $\sigma\sqrt{2\pi}$:

$$
G(x,t)=\frac{e^{-x^2/4kt}}{\sqrt{4\pi kt}} .\tag{13.3}
$$

**Observación 13.6** (La galería). **El núcleo del calor** (*heat kernel*), entra aquí, es $G(x,t)$ de [(13.3)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#eq:edp13-nucleo): la temperatura que deja en la recta una unidad de calor soltada en el origen en $t=0$. Con $k=1$, $G(0,1)=0{,}282095$ y $G(0;\,0{,}25)=0{,}564190$.

*Diagrama: **Una campana que se ensancha.** El área es siempre $1$ (el calor se conserva), el ancho crece como $\sqrt{t}$ y la altura cae como $1/\sqrt t$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#13-diagrama-4))

Esta deducción usó pasos sin justificar. La siguiente demostración no los necesita: comprueba directamente que la fórmula resuelve el problema.

**Teorema 13.7** (solución del calor en la recta). Sea $f$ continua y acotada en $\mathbb R$, $|f|\le M$, y

$$
\begin{gathered}u(x,t)\\=\int_{-\infty}^{\infty}G(x-y,t)\,f(y)\,dy,\\t>0 .\end{gathered}
$$

Entonces $u$ tiene derivadas de todos los órdenes, cumple $u_t=k\,u_{xx}$ y, para cada $x_0$, $u(x,t)\to f(x_0)$ cuando $(x,t)\to(x_0,0^+)$.

**Demostración · [Teorema 13.7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#edp13-recta).** *La ecuación:* derivando [(13.3)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#eq:edp13-nucleo),

$$
\begin{gathered}
G_t=G\Big(\frac{x^2}{4kt^2}-\frac1{2t}\Big),\\
G_x=-\frac{x}{2kt}\,G,\\
G_{xx}=G\Big(\frac{x^2}{4k^2t^2}-\frac1{2kt}\Big),
\end{gathered}
$$

de modo que $G_t=k\,G_{xx}$.

*Derivar bajo la integral:* en $|x|\le R$ y $0<t_0\le t\le t_1$, cada derivada de $G(x-y,t)$ es un polinomio en $x-y$ por $G$. Como $(x-y)^2\ge y^2/2-x^2$, está acotada por $C(R+|y|)^m e^{-y^2/8kt_1}$, con $C$ independiente de $(x,t)$, que es integrable en $y$. Se puede derivar dentro de la integral tantas veces como se quiera, y la ecuación se cumple término a término.

*El dato:* $G>0$ y $\int G(z,t)\,dz=1$, así que

$$
\begin{gathered}u(x,t)-f(x_0)\\=\int G(x-y,t)\,D(y)\,dy,\\D(y)=f(y)-f(x_0) .\end{gathered}
$$

Dado $\varepsilon>0$, elige $\delta$ con $|f(y)-f(x_0)|<\varepsilon$ si $|y-x_0|<\delta$. La parte cercana es a lo sumo $\varepsilon$. En la lejana, si $|x-x_0|<\delta/2$, entonces $|x-y|\ge\delta/2$, y la integral es a lo sumo

$$
\begin{gathered}2M\int_{|z|\ge\delta/2}G(z,t)\,dz\\=2M\operatorname{erfc}\!\Big(\frac{\delta}{4\sqrt{kt}}\Big),\end{gathered}
$$

que tiende a $0$ con $t$.

∎

Ahí apareció la **función error** (*error function*), $\operatorname{erf}z=\frac2{\sqrt\pi}\int_0^ze^{-s^2}ds$, y la complementaria $\operatorname{erfc}z=1-\operatorname{erf}z$. No tienen fórmula elemental, pero cualquier biblioteca las calcula.

Cuatro consecuencias. Como $G>0$ y tiene área $1$, $u(x,t)$ es un promedio de $f$: nunca sale del rango de $f$. Si $f\ge0$ no es nula, $u>0$ en **todos** los puntos para cualquier $t>0$: el modelo tiene velocidad infinita, al revés que las ondas del [cap. 7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html). El dato puede tener saltos y la solución es suave enseguida. Y si $f$ es integrable, $\int u\,dx=\int f\,dx$: el calor no se pierde.

Una advertencia: la unicidad en la recta necesita una condición de crecimiento. Hay soluciones no nulas con dato cero, que crecen desmesuradamente en el infinito (el [contraejemplo de Tychonoff](https://www.math.unipd.it/~monti/ED1_2011/LN3.pdf), en unos apuntes en inglés); entre las acotadas la solución es única (se enuncia).

**Ejemplo 13.8** (un tramo caliente). Con $f=1$ en $|x|<1$ y $0$ fuera, $k=1$, el cambio $s=(x-y)/(2\sqrt t)$ da

$$
\begin{gathered}u(x,t)=\tfrac12\Big[\operatorname{erf}\frac{x+1}{2\sqrt t}\\-\operatorname{erf}\frac{x-1}{2\sqrt t}\Big].\end{gathered}
$$

En el centro, $u(0,t)=\operatorname{erf}\frac1{2\sqrt t}$: en $t=1$ vale $\operatorname{erf}(\tfrac12)=0{,}520500$. Como el dato salta, en $x=\pm1$ la solución tiende al promedio $\tfrac12$.

*Diagrama: **El tramo caliente en el plano $(x,t)$.** Los bordes netos del dato se difuminan de inmediato y las isotermas se abren.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#13-diagrama-5))

> **Laboratorio interactivo: El núcleo del calor: suelta calor en un punto y compáralo con un paseo al azar de muchas partículas**
>
> Cada partícula da pasos al azar, sin memoria, con varianza total $2kt$. Arriba, la nube; abajo, su histograma contra la solución exacta. Arranca en el punto con $t=1$: $u(0,1)=G(0,1)=0{,}282095$, y la fracción de partículas en $|x|<1$ se compara con $\operatorname{erf}(\tfrac12)$. Cambia a «repartido» y mira que $u(0,1)=0{,}520500$. Con «Otra semilla» cambia la nube y no la curva.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#13-lab-3

Que la suma de muchos pasos al azar dé esta campana es el teorema central del límite; el objeto límite, el [movimiento browniano](https://aaramirez.github.io/mate-procesos-estocasticos/11-movimiento-browniano.html), lo estudia Procesos estocásticos, a partir del [paseo al azar](https://aaramirez.github.io/mate-procesos-estocasticos/02-paseo-al-azar.html). La varianza de $G$ es $2kt$ ([Ejercicio 13.3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#edp13-ejr-3)).

### El anillo, otra vez

**Observación 13.9** (La galería). **El anillo** (entró en el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html)) es la barra cerrada de largo $2\pi$. Su núcleo es la serie $\frac1{2\pi}\sum_{n\in\mathbb Z}e^{-n^2t}e^{inx}$ (con $k=1$), pero también la suma de copias $\sum_mG(x+2\pi m,t)$ de la recta: por lo visto en el laboratorio de la sección primera, las dos tienen los mismos coeficientes. En $t=1$ y $x=0$ ambas valen $0{,}282124$, apenas más que $G(0,1)=0{,}282095$: las copias vecinas casi no llegan.

La serie converge deprisa con $t$ grande; la suma de copias, con $t$ pequeño.

### Práctica (en la terminal): Resolver el calor con la transformada rápida de Fourier y compararlo con la convolución

Se usa la carpeta `edp` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html), con su entorno virtual. Actívalo.

```
# Windows
cd $HOME\edp
.venv\Scripts\activate

# macOS y Linux
cd ~/edp
source .venv/bin/activate
```

1. Guarda este programa como `nucleo_calor.py`. Usa un intervalo periódico grande, $[-16,16)$, para que las copias vecinas no se noten. Ojo con dos detalles de `numpy.fft`: las frecuencias vienen en el orden $0,1,\dots,-2,-1$, que da `fftfreq`, y hay que multiplicar por $2\pi$ para pasar de ciclos a $\omega$.

```
import sys

import matplotlib.pyplot as plt
import numpy as np
from scipy.special import erf

sys.stdout.reconfigure(encoding="utf-8")

L, N, t = 16.0, 1024, 1.0               # intervalo periódico [-L, L), puntos e instante (k = 1)
dx = 2 * L / N
x = -L + dx * np.arange(N)
w = 2 * np.pi * np.fft.fftfreq(N, d=dx)  # frecuencias en el orden que usa numpy

def por_fourier(f):
    """Transformar, apagar cada frecuencia con exp(-w² t) y volver."""
    return np.fft.ifft(np.fft.fft(f) * np.exp(-w**2 * t)).real

def por_convolucion(f):
    """u(x) = suma de G(x - y) f(y) dx, con la distancia medida en el círculo."""
    d = x[:, None] - x[None, :]
    d = (d + L) % (2 * L) - L
    G = np.exp(-d**2 / (4 * t)) / np.sqrt(4 * np.pi * t)
    return G @ f * dx

escalon = np.where(np.abs(x) < 1, 1.0, 0.0)
escalon[np.isclose(np.abs(x), 1)] = 0.5  # en el salto, el promedio
exacta = (erf((x + 1) / (2 * np.sqrt(t))) - erf((x - 1) / (2 * np.sqrt(t)))) / 2
a, b = por_fourier(escalon), por_convolucion(escalon)
centro = N // 2                          # x[centro] = 0

print(f"Espaciado dx = {dx}, x[centro] = {x[centro]}")
print(f"u(0, 1): Fourier {a[centro]:.6f}   convolución {b[centro]:.6f}   exacta {exacta[centro]:.6f}")
print(f"Máximo |Fourier - convolución| = {np.max(np.abs(a - b)):.1e}")
print(f"Máximo |Fourier - exacta|      = {np.max(np.abs(a - exacta)):.1e}")
print(f"Calor total: inicial {escalon.sum() * dx:.6f}   final {a.sum() * dx:.6f}")

# La transformada aproxima a la continua si se repone la fase del primer punto
F = dx * np.fft.fft(escalon) * np.exp(-1j * w * x[0])
for j in (0, 8, 16):
    continua = 2 * np.sin(w[j]) / w[j] if w[j] else 2.0
    print(f"w = {w[j]:6.4f}: numpy {F[j].real:8.5f}   exacta {continua:8.5f}")

fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(8, 6))
ax1.plot(x, escalon, "--", color="gray", label="dato")
ax1.plot(x, a, label="Fourier")
ax1.plot(x[::16], b[::16], "o", ms=4, label="convolución")
ax1.set_xlim(-6, 6)
ax1.set_xlabel("x")
ax1.legend()
orden = np.argsort(w)
for s in (0.0, 0.1, 1.0):
    ax2.plot(w[orden], (np.abs(F) * np.exp(-w**2 * s))[orden], label=f"t = {s}")
ax2.set_xlim(-10, 10)
ax2.set_xlabel("frecuencia w")
ax2.legend()
fig.tight_layout()
plt.savefig("nucleo_calor.png", dpi=120)
plt.show()
```

2. Ejecútalo.

```
python nucleo_calor.py
```

En esta máquina imprimió:

```
Espaciado dx = 0.03125, x[centro] = 0.0
u(0, 1): Fourier 0.520482   convolución 0.520482   exacta 0.520500
Máximo |Fourier - convolución| = 2.2e-16
Máximo |Fourier - exacta|      = 1.8e-05
Calor total: inicial 2.000000   final 2.000000
w = 0.0000: numpy  2.00000   exacta  2.00000
w = 1.5708: numpy  1.27298   exacta  1.27324
w = 3.1416: numpy  0.00000   exacta  0.00000
```

**Qué observar:** los dos métodos coinciden hasta el redondeo, porque en una malla periódica multiplicar frecuencias **es** convolucionar. Los dos difieren de la fórmula con $\operatorname{erf}$ en unas cienmilésimas, el error de muestrear un salto. Y en la gráfica de abajo, resolver el calor es multiplicar cada frecuencia por una exponencial.

## La transformada de Laplace en el tiempo aplicada a la barra semiinfinita

La transformada de Laplace se estudia en [Ecuaciones diferenciales ordinarias](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html); aquí solo se usa. Es útil cuando el dato está en el borde y el tiempo empieza en $0$.

El problema: una barra muy larga, $x>0$, a temperatura $0$, y en $t=0$ su extremo se pone a $1$ y se mantiene. Se busca la solución acotada de $u_t=ku_{xx}$ con $u(0,t)=1$ y $u(x,0)=0$.

**Teorema 13.10** (la barra semiinfinita). La función $u(x,t)=\operatorname{erfc}\big(x/(2\sqrt{kt})\big)$ resuelve $u_t=ku_{xx}$ en $x>0$, $t>0$, toma $u(0,t)=1$, tiende a $0$ cuando $t\to0^+$ para cada $x>0$, y está entre $0$ y $1$. Su transformada de Laplace en $t$ es

$$
\begin{gathered}U(x,s)=\int_0^\infty e^{-st}u\,dt\\=\frac{e^{-x\sqrt{s/k}}}{s},\qquad s>0 .\end{gathered}
$$

**Demostración · [Teorema 13.10](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#edp13-semi).** *De dónde sale (semejanza).* La ecuación y los datos no cambian si $x$ se multiplica por $\lambda$ y $t$ por $\lambda^2$. Si la solución es única, solo depende de $\eta=x/(2\sqrt{kt})$: $u=F(\eta)$. Como $u_t=-\eta F'/(2t)$ y $u_{xx}=F''/(4kt)$, queda $F''=-2\eta F'$, o sea $F'=Ce^{-\eta^2}$. Con $F(0)=1$ y $F(\infty)=0$ sale $F=\operatorname{erfc}\eta$.

*Comprobación.* Esa función cumple la EDO y por tanto la EDP; en $x=0$ es $\operatorname{erfc}0=1$; y para $x>0$ fijo, $\eta\to\infty$ cuando $t\to0^+$, así que $u\to0$.

*La transformada.* Para $x\ge x_0>0$, las derivadas $u_x=-e^{-x^2/4kt}/\sqrt{\pi kt}$ y $u_{xx}$ están acotadas en $t>0$, así que se deriva $U$ bajo la integral. Integrando por partes en $t$, con $u(x,0^+)=0$,

$$
k\,U_{xx}=\int_0^\infty e^{-st}u_t\,dt=s\,U .
$$

Como $0\le U\le1/s$, la solución es acotada y $U=A\,e^{-x\sqrt{s/k}}$. Cuando $x\to0^+$, $u\to1$ y por convergencia dominada $U\to1/s$: $A=1/s$.

∎

El método de Laplace, sin saber la respuesta, habría ido en el otro sentido: transformar, obtener $sU=kU_{xx}$ (una ecuación ordinaria en $x$), descartar la exponencial creciente porque $u$ es acotada, imponer $U(0,s)=1/s$ e invertir con la tabla.

*Diagrama: **Resolver con una transformada.** El dominio dice cuál usar; después todos los caminos son iguales.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#13-diagrama-6))

El punto donde la temperatura es la mitad cumple $\operatorname{erfc}\eta=\tfrac12$, o sea $\eta=0{,}476936$, y avanza como

$$
x_{1/2}(t)=0{,}953873\,\sqrt{kt} .\tag{13.4}
$$

Con $k=1$, $u(1,1)=\operatorname{erfc}(\tfrac12)=0{,}479500$. El flujo que entra por el extremo, $-K_0u_x(0,t)=K_0/\sqrt{\pi kt}$ con $K_0$ la conductividad, es enorme al principio y se va apagando.

*Diagrama: **Avanza como la raíz del tiempo.** Los perfiles se estiran en $x$ sin cambiar de forma; el punto a media altura sigue una parábola tumbada.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#13-diagrama-7))

> **Laboratorio interactivo: La barra semiinfinita: sube de golpe la temperatura del extremo y mira el perfil avanzar como √t**
>
> Elige el material y mueve el tiempo, o pulsa el botón. Arriba, el perfil (y la barra coloreada); abajo, la posición del punto a media temperatura. Arranca con $k=1$ y $t=1$: $u(1,1)=0{,}479500$ y $x_{1/2}=0{,}953873$. En el suelo, a los 30 días la media temperatura está a $1{,}086$ m; en el cobre, a los 60 s, a unos $7{,}8$ cm.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#13-lab-4

**Observación 13.11** (La galería). **La barra** (entró en el [cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html)) es $u_t=u_{xx}$ en $[0,\pi]$. Con el extremo izquierdo a $1$ y el derecho a $0$, se comporta al principio como la semiinfinita, porque el calor no ha «visto» el otro extremo. En $x=\pi/2$: en $t=0{,}5$ la serie da $0{,}116228$ y $\operatorname{erfc}$ da $0{,}116230$; en $t=1$ ya se separan, $0{,}265827$ contra $0{,}266689$.

**Observación 13.12** (La galería). **El suelo en invierno** (entró en el [cap. 11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html)) es la semirrecta con borde $A\cos\omega t$ y $k=5\cdot10^{-7}$ m²/s. Aquí $\omega$ es la frecuencia del borde. Con Laplace, $U=\frac{As}{s^2+\omega^2}e^{-x\sqrt{s/k}}$, y los polos $s=\pm i\omega$ dan, por [residuos](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html), el régimen periódico $Ae^{-x/d}\cos(\omega t-x/d)$ con $d=\sqrt{2k/\omega}$: $2{,}2411$ m para el ciclo anual y $0{,}1173$ m para el diario. Lo que falta es un transitorio que se apaga (se enuncia).

## Transformadas de senos y cosenos

En la semirrecta $x>0$ no hace falta la recta completa si se conoce el tipo de extremo. Para $f$ integrable en $(0,\infty)$ se definen

$$
\begin{gathered}
F_s(\omega)=\int_0^\infty f\operatorname{sen}\omega x\,dx,\\
F_c(\omega)=\int_0^\infty f\cos\omega x\,dx .
\end{gathered}
$$

**Teorema 13.13** (senos y cosenos). Si la extensión de $f$ (impar para $F_s$, par para $F_c$) cumple las hipótesis de [Teorema 13.4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#edp13-inversion), entonces en $x>0$

$$
\begin{aligned}
f(x)&=\frac2\pi\int_0^\infty F_s(\omega)\operatorname{sen}\omega x\,d\omega\\
&=\frac2\pi\int_0^\infty F_c(\omega)\cos\omega x\,d\omega .
\end{aligned}
$$

Además, si $f,f',f''$ son integrables y $f,f'\to0$ en el infinito, las transformadas de $f''$ son $-\omega^2F_s+\omega f(0)$ (senos) y $-\omega^2F_c-f'(0)$ (cosenos).

**Demostración · [Teorema 13.13](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#edp13-senos).** La extensión impar $f_o$ tiene $\hat f_o=-2iF_s$, porque la parte del coseno se cancela; la par, $\hat f_e=2F_c$. Sustituyendo en la inversión y usando que $F_s$ es impar y $F_c$ es par en $\omega$, salen las dos fórmulas. Para las derivadas, integrando dos veces por partes:

$$
\begin{aligned}
&\int_0^\infty f''\operatorname{sen}\omega x\\
&\quad=-\omega\int_0^\infty f'\cos\omega x\\
&\quad=\omega f(0)-\omega^2F_s,
\end{aligned}
$$

y

$$
\begin{aligned}
&\int_0^\infty f''\cos\omega x\\
&\quad=-f'(0)+\omega\int_0^\infty f'\operatorname{sen}\omega x\\
&\quad=-f'(0)-\omega^2F_c .
\end{aligned}
$$

∎

Las reglas de las derivadas deciden la transformada: la de senos pide saber $f(0)$, así que sirve con el extremo a temperatura dada; la de cosenos pide $f'(0)$, el flujo.

**Teorema 13.14** (el calor en la semirrecta, borde homogéneo). Sea $f$ continua y acotada en $[0,\infty)$. La función

$$
\begin{gathered}
u(x,t)=\int_0^\infty K\,f(y)\,dy,\\
K=G(x-y,t)\\
\mp G(x+y,t)
\end{gathered}
$$

resuelve $u_t=ku_{xx}$ con dato $f$: con el signo $-$ y $f(0)=0$, cumple $u(0,t)=0$; con el signo $+$, cumple $u_x(0,t)=0$.

**Demostración · [Teorema 13.14](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#edp13-semirrecta).** Extiende $f$ a toda la recta de forma impar (signo $-$) o par (signo $+$). Con $f(0)=0$ la impar es continua; la par lo es siempre. Partiendo la integral de [Teorema 13.7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#edp13-recta) en $y<0$ e $y>0$ y cambiando $y$ por $-y$ sale la fórmula, así que [Teorema 13.7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#edp13-recta) da la ecuación y el dato. Como $G$ es par en $x$, para $x=0$ la resta se anula, y en la suma las derivadas $G_x(-y,t)+G_x(y,t)$ se cancelan.

∎

Es el truco de la extensión de la cuerda del [cap. 7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html), ahora para el calor. Con borde distinto de cero la de senos sigue sirviendo, porque aparece como fuente: con $u(0,t)=1$ y dato cero, $\partial_tU_s=-k\omega^2U_s+k\omega$, cuya solución reproduce la $\operatorname{erfc}$ ([Ejercicio 13.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#edp13-ejr-6)).

*Diagrama: **Senos o cosenos.** El mismo dato con dos extensiones. A la izquierda de la pared está la extensión ficticia.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#13-diagrama-8))

> **Laboratorio interactivo: Senos o cosenos: elige si el extremo está fijo o aislado y mira qué transformada resuelve el problema**
>
> Elige el borde, el dato y el tiempo. Arriba, el dato y la solución con su extensión; abajo, la transformada antes y después de multiplicar por $e^{-\omega^2t}$. Arranca aislada con el escalón en $(0,1)$: su extensión par es el tramo $|x|<1$ de antes, así que $u(0,1)=0{,}520500$. Con el extremo fijo, mira cómo el calor total deja de conservarse.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#13-lab-5

## Hacia la teoría moderna: soluciones débiles y espacios de Sobolev

Varios capítulos dejaron una deuda: las soluciones del transporte con esquinas ([cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html)), la cuerda pulsada ([cap. 6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html)) y el pulso $\cos^2$ ([cap. 7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html)) tienen fórmulas razonables pero no dos derivadas en todas partes, y lo mismo le pasa al equilibrio con una resistencia del [cap. 11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html). La respuesta del siglo XX, con [Sobolev](https://mathshistory.st-andrews.ac.uk/Biographies/Sobolev/) en los años 1930, fue cambiar la pregunta: en vez de exigir la ecuación en cada punto, se exige en promedio. Los fundamentos están en [Análisis funcional](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html).

El truco es multiplicar la ecuación por una **función de prueba** (*test function*) $\varphi$, suave y nula fuera de un conjunto acotado, y pasar las derivadas a $\varphi$ integrando por partes. La solución deja de necesitarlas.

**Definición 13.15** (solución débil del transporte). Una función $u$ continua a trozos es **solución débil** (*weak solution*) de $u_t+cu_x=0$ con dato $f$ si, para toda $\varphi$ de clase $C^\infty$ en el plano que se anule fuera de un conjunto acotado,

$$
\begin{gathered}
\int_0^\infty\!\!\int_{-\infty}^{\infty}u\,(\varphi_t+c\,\varphi_x)\,dx\,dt\\
+\int_{-\infty}^{\infty}f(x)\,\varphi(x,0)\,dx=0 .
\end{gathered}
$$

Si $u$ es $C^1$ y resuelve la ecuación, integrar por partes da esta identidad. Lo nuevo es que la cumplen funciones que no se pueden derivar.

**Teorema 13.16** (los saltos viajan). Si $f$ es continua a trozos, $u(x,t)=f(x-ct)$ es solución débil.

**Demostración · [Teorema 13.16](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#edp13-transporte-debil).** Cambia a $\xi=x-ct$ (con jacobiano $1$) y define $\psi(\xi,t)=\varphi(\xi+ct,t)$. Entonces $\psi_t=\varphi_t+c\,\varphi_x$, y la integral doble es

$$
\begin{gathered}
\int_{-\infty}^{\infty}f(\xi)\int_0^\infty\psi_t\,dt\,d\xi\\
=-\int_{-\infty}^{\infty}f(\xi)\,\psi(\xi,0)\,d\xi,
\end{gathered}
$$

porque $\psi$ se anula para $t$ grande. Como $\psi(\xi,0)=\varphi(\xi,0)$, se cancela con el segundo término.

∎

**Observación 13.17** (La galería). **El transporte** (entró en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html)) es $u_t+cu_x=0$ con $c=2$; con él vuelven la cuerda pulsada del [cap. 6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html) y el pulso del [cap. 7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html). Con un dato $e^{-x^2}$ la solución es clásica; con un escalón es solo débil, y el salto viaja por la característica.

*Diagrama: **La ecuación en promedio.** La función de prueba suaviza la zona donde $u$ salta: nunca hace falta derivar $u$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#13-diagrama-9))

La cuerda funciona igual. Una función $u$ es solución débil de $u_{tt}=c^2u_{xx}$ si $\iint u\,(\varphi_{tt}-c^2\varphi_{xx})\,dx\,dt=0$ para toda $\varphi$ como la anterior definida en el plano (aquí sin dato inicial).

**Proposición 13.18** (las ondas viajeras son débiles). Si $F$ y $G$ son continuas, $u=F(x-ct)+G(x+ct)$ es solución débil de la ecuación de ondas.

**Demostración · [Proposición 13.18](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#edp13-onda-debil).** Con $\xi=x-ct$, $\eta=x+ct$ y $\psi(\xi,\eta)=\varphi(x,t)$, se tiene $\varphi_{tt}-c^2\varphi_{xx}=-4c^2\psi_{\xi\eta}$ y $dx\,dt=d\xi\,d\eta/(2c)$. La parte de $F$ es un múltiplo de $\int F(\xi)\int\psi_{\xi\eta}\,d\eta\,d\xi$, y la integral interior es $[\psi_\xi]$ entre extremos donde $\psi$ se anula: $0$. Con $G$, igual, integrando primero en $\xi$.

∎

Así el pulso $\cos^2$, el triángulo y la cuerda pulsada son soluciones débiles, como promete la fórmula de D'Alembert. En ecuaciones no lineales, la solución débil deja de ser única y hace falta una condición extra, llamada de entropía.

Falta la última deuda, el equilibrio con una resistencia del [cap. 11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html): $-u_E''=Q$ en $(0,\pi)$ (con $k=1$) y $u_E=0$ en los extremos, con $Q=4$ en el tramo calentado y $0$ fuera.

**Proposición 13.19** (el equilibrio con resistencia es débil). Para toda función de prueba $v$, suave en $[0,\pi]$ y con $v(0)=v(\pi)=0$,

$$
\int_0^\pi u_E'\,v'\,dx=\int_0^\pi Q\,v\,dx .
$$

**Demostración · [Proposición 13.19](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#edp13-resistencia-debil).** En cada uno de los tres tramos $u_E''=-Q$, e integrar por partes da $\int u_E'v'=\big[u_E'v\big]+\int Qv$. Al sumar los tramos, los términos de las uniones se cancelan porque $u_E'$ y $v$ son continuas, y los de $0$ y $\pi$ se anulan porque allí $v=0$.

∎

La identidad solo usa $u_E'$: no hace falta la segunda derivada, que salta. Por eso $u_E$ es **solución débil** de $-u''=Q$.

### Derivada débil y espacios de Sobolev

La misma idea define derivadas. Una función $g$ es la **derivada débil** (*weak derivative*) de $f$ si $\int f\varphi'\,dx=-\int g\varphi\,dx$ para toda función de prueba. La de $|x|$ es $\operatorname{sgn}x$; la de $\operatorname{sgn}x$ sería $2\delta$, que no es una función ([Ejercicio 13.9](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#edp13-ejr-9)).

**Definición 13.20** (el espacio H¹). El **espacio de Sobolev** (*Sobolev space*) $H^1(\mathbb R)$ está formado por las $u$ de cuadrado integrable cuya derivada débil también lo es.

Con Fourier se lee así: $u\in H^1$ si y solo si $\int(1+\omega^2)|\hat u|^2\,d\omega<\infty$ (se enuncia; sale de Plancherel). El escalón no está, porque $|\hat u|^2=4\operatorname{sen}^2\omega/\omega^2$ y al multiplicar por $\omega^2$ queda $4\operatorname{sen}^2\omega$, que no es integrable. En cambio $e^{-|x|}$ sí está: $\frac1{2\pi}\int(1+\omega^2)|\hat u|^2=2=\int u^2+\int u'^2$. $H^1$ es el espacio de la **energía finita**, el que necesitan la cuerda pulsada y los **elementos finitos** (*finite element method*), que buscan $u$ con $\int\nabla u\cdot\nabla v=\int fv$ para toda $v$ de prueba.

> **En la práctica.** **Transformar, operar y volver** es una de las operaciones más usadas en computación. La FFT (*Fast Fourier Transform*) de [`numpy.fft`](https://numpy.org/doc/stable/reference/routines.fft.html) y de la biblioteca FFTW (*Fastest Fourier Transform in the West*, [su página](https://www.fftw.org/)) calcula estas transformadas en tiempo proporcional a $N\log N$. El desenfoque gaussiano de una imagen es el calor durante un tiempo corto. El formato de imagen JPEG (*Joint Photographic Experts Group*) usa la [transformada de cosenos discreta](https://en.wikipedia.org/wiki/Discrete_cosine_transform), pariente de la de cosenos de arriba. Los [modelos de difusión](https://en.wikipedia.org/wiki/Diffusion_model) de la IA (inteligencia artificial, *artificial intelligence*) generativa añaden ruido gaussiano a los datos y aprenden a quitarlo. Y los elementos finitos de [FEniCS](https://fenicsproject.org/) o [deal.II](https://www.dealii.org/) resuelven la forma débil de las ecuaciones.

### El mapa del curso y hacia dónde seguir

El curso ha contado tres historias. El **calor suaviza**: cada frecuencia decae, más deprisa cuanto más alta. Las **ondas transportan**: la forma viaja a velocidad finita y la energía se conserva. **Laplace promedia**: cada punto vale la media de sus vecinos y no hay máximos dentro. Para resolver, se separa y se suma, se escribe una fórmula integral, se siguen las **características** (*characteristics*) o se razona sin resolver. Si hay fuentes o bordes distintos de cero, primero se resta el borde y se desarrolla en autofunciones ([cap. 11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html)) o se integra contra la función de Green ([cap. 12](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html)).

*Diagrama: **El curso en una página.** Tres ecuaciones, cuatro maneras de atacarlas y lo que viene después.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#13-diagrama-10))

| Si te interesó | Sigue con |
|---|---|
| las soluciones débiles, Sobolev, el teorema espectral | [Análisis funcional](https://aaramirez.github.io/mate-analisis-funcional/temario.html) |
| resolver ecuaciones con la computadora y su estabilidad | [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html) |
| residuos y transformaciones conformes | [Variable compleja](https://aaramirez.github.io/mate-variable-compleja/temario.html) |
| el azar detrás de la difusión | [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/temario.html) |
| Black-Scholes, que con un cambio de variables es la del calor | [Finanzas cuantitativas](https://aaramirez.github.io/finanzas-cuantitativas/temario.html) |

## Ejercicios

**Ejercicio 13.1** ★☆☆. Calcula la transformada de $e^{-a|x|}$ con $a>0$. ¿Qué pasa con su ancho cuando $a$ crece?

**Pista.** Parte la integral en $x<0$ y $x>0$.

**Solución.** $\int_0^\infty e^{-(a+i\omega)x}dx+\int_0^\infty e^{-(a-i\omega)x}dx=\frac1{a+i\omega}+\frac1{a-i\omega}=\frac{2a}{a^2+\omega^2}$. Con $a$ grande la función es estrecha y la transformada, ancha (semiancho $a$).

**Ejercicio 13.2** ★☆☆. Para el tramo caliente del [Ejemplo 13.8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#edp13-ej-escalon), calcula $u(0;\,0{,}25)$ y $u(0;\,4)$.

**Pista.** $u(0,t)=\operatorname{erf}(1/(2\sqrt t))$.

**Solución.** $u(0;\,0{,}25)=\operatorname{erf}1=0{,}842701$ y $u(0;\,4)=\operatorname{erf}(1/4)=0{,}276326$.

**Ejercicio 13.3** ★★☆. Demuestra con la transformada que $\int x^2G(x,t)\,dx=2kt$.

**Pista.** $\hat G=e^{-k\omega^2t}$ y $(\hat f)''(0)=-\int x^2f$.

**Solución.** Aplicando dos veces la propiedad de multiplicar por $x$, $(\hat G)''(0)=-\int x^2G$. Derivando $e^{-k\omega^2t}$ dos veces y evaluando en $0$ da $-2kt$.

**Ejercicio 13.4** ★★☆. Demuestra la **propiedad de semigrupo** (*semigroup property*) $G(\cdot,s)*G(\cdot,t)=G(\cdot,s+t)$. ¿Qué significa?

**Pista.** Transforma la convolución.

**Solución.** La transformada del primer miembro es $e^{-k\omega^2s}e^{-k\omega^2t}=e^{-k\omega^2(s+t)}$, la del segundo. Ambos son continuos e integrables: coinciden. Evolucionar $s$ y luego $t$ es lo mismo que evolucionar $s+t$.

**Ejercicio 13.5** ★★☆. Resuelve $u_t+2u_x=u_{xx}$ en la recta con $u(x,0)=e^{-x^2}$ (el transporte de la galería, ahora con difusión). Halla $u(2,1)$.

**Pista.** La transformada cumple $\hat u_t=(-2i\omega-\omega^2)\hat u$; el primer término es una traslación.

**Solución.** $\hat u=\hat f\,e^{-\omega^2t}e^{-2i\omega t}$: el calor de $e^{-x^2}$, trasladado $2t$. Como $e^{-x^2}=e^{-x^2/(2\sigma^2)}$ con $\sigma^2=\tfrac12$, tras un tiempo $t$ queda $\sigma^2=\tfrac12+2t$ y la altura $1/\sqrt{1+4t}$: $u=\frac{e^{-(x-2t)^2/(1+4t)}}{\sqrt{1+4t}}$. $u(2,1)=1/\sqrt5=0{,}447214$.

**Ejercicio 13.6** ★★★. Con la transformada de senos resuelve $u_t=ku_{xx}$ en $x>0$, $u(0,t)=1$, $u(x,0)=0$, y escribe $u$ como integral.

**Pista.** La regla de la segunda derivada aporta $\omega\,u(0,t)$.

**Solución.** $\partial_tU_s=-k\omega^2U_s+k\omega$ con $U_s(\omega,0)=0$, así que $U_s=(1-e^{-k\omega^2t})/\omega$. Invirtiendo, $u=\frac2\pi\int_0^\infty\frac{1-e^{-k\omega^2t}}{\omega}\operatorname{sen}\omega x\,d\omega$. Como $\frac2\pi\int_0^\infty\frac{\operatorname{sen}\omega x}{\omega}=1$, coincide con $1-\operatorname{erf}(x/(2\sqrt{kt}))$, que es [Teorema 13.10](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#edp13-semi).

**Ejercicio 13.7** ★★☆. ¿A qué profundidad el suelo ($k=5\cdot10^{-7}$ m²/s) recibe la mitad de un cambio brusco de temperatura en la superficie al cabo de un día y de treinta días?

**Pista.** Usa [(13.4)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html#eq:edp13-media) con $t$ en segundos.

**Solución.** $0{,}953873\sqrt{5\cdot10^{-7}\cdot86400}=0{,}198$ m tras un día y $1{,}086$ m tras treinta: treinta veces más tiempo, $\sqrt{30}\approx5{,}5$ veces más profundo.

**Ejercicio 13.8** ★★☆. Comprueba el principio de incertidumbre para $f=e^{-|x|}$ (la desigualdad vale también con una esquina).

**Pista.** $\int x^2e^{-2|x|}dx=\tfrac12$ y $\int e^{-2|x|}dx=1$.

**Solución.** $\Delta x^2=\tfrac12$. Como $f'^2=f^2$ salvo en $0$, $\Delta\omega^2=1$. El producto es $1/\sqrt2=0{,}707107\ge\tfrac12$.

**Ejercicio 13.9** ★★★. Demuestra que $\operatorname{sgn}x$ es la derivada débil de $|x|$, y que $\operatorname{sgn}x$ no tiene derivada débil continua a trozos.

**Pista.** Parte las integrales en $0$.

**Solución.** $\int|x|\varphi'=\int_0^\infty x\varphi'-\int_{-\infty}^0x\varphi'=-\int_0^\infty\varphi+\int_{-\infty}^0\varphi=-\int\operatorname{sgn}x\,\varphi$. Para la segunda, $\int\operatorname{sgn}x\,\varphi'=-2\varphi(0)$; si $g$ fuera su derivada débil, $\int g\varphi=2\varphi(0)$. Toma $\varphi$ con $\varphi(0)=1$ y soporte en $(-\varepsilon,\varepsilon)$, $|\varphi|\le1$: el primer miembro es a lo sumo $2\varepsilon\max|g|\to0$, y el segundo es $2$.

## Con la IA

### Prompt para la IA: Ponme a prueba con transformadas

```
Dame una función sencilla y pídeme que calcule su transformada de Fourier con la convención de la integral de f por e^(−iωx). Antes de corregir, hazme predecir si decaerá como 1/ω, como 1/ω² o más deprisa, y por qué. No me des la respuesta hasta que lo intente.
```

### Prompt para la IA: Revisa mi solución del calor

```
Te diré el dominio (recta o semirrecta), el borde y el dato. Yo elegiré la transformada y escribiré la ecuación ordinaria. Señala el primer error: el signo de ω², el factor 1/(2π) o el término de borde de la transformada de senos o cosenos.
```

## La idea clave

En un dominio sin extremos las frecuencias forman un continuo y la suma de Fourier se vuelve integral. Como derivar en $x$ es multiplicar por $i\omega$, el calor se convierte en una ecuación ordinaria para cada frecuencia, y de vuelta aparece el núcleo gaussiano. **La transformada de Fourier convierte derivar en multiplicar, y la ecuación del calor en una ecuación ordinaria para cada frecuencia.**

## Pruébate

### Pruébate

- **¿En qué se convierte $u_{xx}$ al transformar en $x$?**
  Respuesta: En $-\omega^2\hat u$.
- **¿Qué transformada tiene una gaussiana ancha?**
  Respuesta: Una gaussiana estrecha.
- **¿Cuánto vale el área bajo el núcleo del calor?**
  Respuesta: Siempre $1$.
- **¿Cómo avanza el frente de media temperatura en la barra semiinfinita?**
  Respuesta: Como $\sqrt t$.
- **Extremo fijo a cero y extremo aislado: ¿senos o cosenos?**
  Respuesta: Senos y cosenos, en ese orden.
- **¿Qué pide la solución débil?**
  Respuesta: La ecuación en promedio contra funciones de prueba, con las derivadas sobre ellas.
- **¿Por qué la cuerda pulsada es solución si no tiene dos derivadas?**
  Respuesta: Tiene esquinas, pero cumple la identidad débil.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Si una señal se mide solo cada cierto intervalo, ¿cuándo se puede recuperar entera y qué pasa cuando no?
   Pista: busca «Nyquist-Shannon sampling theorem» y «aliasing».
2. ¿Qué es una distribución y por qué la delta se puede derivar?
   Pista: busca «distribution theory Schwartz».
3. ¿Qué es una condición de entropía y qué choques selecciona en la ecuación de Burgers?
   Pista: busca «Burgers equation entropy condition».
4. ¿Qué relación hay entre el principio de incertidumbre de este capítulo y el de Heisenberg?
   Pista: busca «uncertainty principle position momentum Fourier».

## Para saber más

### Para saber más

- [Fourier transform](https://en.wikipedia.org/wiki/Fourier_transform) · propiedades, convenciones y tabla de pares, en inglés
- [Heat kernel](https://en.wikipedia.org/wiki/Heat_kernel) · el núcleo del calor en varias dimensiones, en inglés
- [Error function](https://dlmf.nist.gov/7) · la función error, según el NIST (National Institute of Standards and Technology), en inglés
- [Laplace transform](https://en.wikipedia.org/wiki/Laplace_transform) · definición, tabla e inversión, en inglés
- [Weak solution](https://en.wikipedia.org/wiki/Weak_solution) · la idea y ejemplos, en inglés
- [Sobolev en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Sobolev/) · su vida y su obra, en inglés
- [MIT OpenCourseWare 18.303, Linear Partial Differential Equations](https://ocw.mit.edu/courses/18-303-linear-partial-differential-equations-fall-2006/) · apuntes con transformadas y núcleos, en inglés
