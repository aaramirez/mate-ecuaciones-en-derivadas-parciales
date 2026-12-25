---
titulo: "Propiedades de las funciones armónicas"
curso: "Ecuaciones en derivadas parciales"
posicion: "Capítulo 08 de 13"
url: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Propiedades de las funciones armónicas

*Moja un aro de alambre torcido en agua con jabón: la película que queda nunca sube más que el alambre ni baja más que él. Lo mismo le pasa a la temperatura de una placa en equilibrio. Este capítulo demuestra por qué: con las fórmulas de Green se llega a que una función armónica es el promedio de sus valores alrededor, y de ahí salen el principio del máximo, la unicidad y la estabilidad del problema de Dirichlet.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html.

El material de Matemática está en proceso de curado: puede tener errores.

Toma un aro de alambre, tuércelo para que no quede plano y mójalo en agua con jabón. La película se acomoda sola. En ningún punto del medio hace un cerro más alto que el alambre ni un hoyo más hondo que él. No es una casualidad de este aro: pasa con todos.

*Diagrama: **La película sobre un aro torcido.** La altura del alambre sube y baja; la película la sigue en el borde y por dentro queda entre el punto más bajo y el más alto del alambre. Los colores repiten la altura (frío abajo, caliente arriba; la leyenda está en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html)).* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#08-diagrama-1))

¿Qué ecuación cumple la altura $u(x,y)$ de la película? Supón pendientes pequeñas y una **tensión** $T$ (fuerza por unidad de longitud, en N/m), igual en todas partes. Sobre un trozo $D$, el resto de la película tira a lo largo del borde $\partial D$; la parte vertical de ese tirón, en un arco de longitud $ds$, es aproximadamente $T\,\dfrac{\partial u}{\partial n}\,ds$, donde $\partial u/\partial n=\nabla u\cdot\mathbf n$ es la pendiente en la dirección de la **normal exterior** $\mathbf n$. Si además empuja hacia arriba una presión $p$ (en N/m²), el equilibrio pide que la fuerza total sea cero:

$$
\oint_{\partial D}T\,\frac{\partial u}{\partial n}\,ds+\iint_D p\,dA=0 .
$$

Por el teorema de la divergencia, el primer término es $\iint_D T\,\Delta u\,dA$. Como la integral de $T\Delta u+p$ es cero en **todo** trozo, el integrando es cero:

$$
-T\,\Delta u=p .\tag{8.1}
$$

Sin presión queda la ecuación de Laplace, $\Delta u=0$ (el **laplaciano**, *Laplacian*, $\Delta u=u_{xx}+u_{yy}$, también escrito $\nabla^2u$). Es la misma que dio la temperatura de equilibrio en el [cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html). Sus soluciones se llaman **funciones armónicas** (*harmonic functions*).

**Observación 8.1** (La galería). **La armónica de prueba** (entra aquí): $u=e^x\cos y$, armónica porque $u_{xx}=u$ y $u_{yy}=-u$, y la que no lo es, $x^2+y^2$, con $\Delta u=4$. Vuelven además **la placa** y **el disco** del [cap. 5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html): el cuadrado $[0,\pi]^2$ con el lado de arriba a 1 y los otros a 0, y el disco unidad con la mitad de arriba del borde a 1 y la de abajo a 0.

En todo el capítulo, $\Omega$ es un abierto del plano, $\partial\Omega$ su borde y $\mathbf n$ la normal exterior. Para integrar por partes se pide que $\Omega$ sea acotado con borde suave a trozos, y que las funciones tengan derivadas segundas continuas hasta el borde; eso se escribe $u\in C^2(\bar\Omega)$. Se supone el [teorema de Green](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html) y el [de la divergencia](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html).

## Las fórmulas de Green

> **Imagínalo así.** La contabilidad de un edificio puede hacerse por dentro, sumando lo que produce o consume cada habitación, o por fuera, mirando lo que cruza las puertas. Las dos cuentas tienen que coincidir. Las fórmulas de Green son esa igualdad, escrita para derivadas: convierten integrales sobre el interior en integrales sobre el borde.

El **teorema de la divergencia** (*divergence theorem*) dice que $\iint_\Omega\nabla\cdot\mathbf F\,dA=\oint_{\partial\Omega}\mathbf F\cdot\mathbf n\,ds$ para un campo $\mathbf F$ con derivadas continuas. Basta elegir bien $\mathbf F$.

**Teorema 8.2** (fórmulas de Green). Sean $u,v\in C^2(\bar\Omega)$ y $u_n=\partial u/\partial n$. Entonces valen la **primera fórmula de Green** (*Green's first identity*)

$$
\begin{aligned}
&\iint_\Omega v\,\Delta u\,dA\\
&\quad=\oint_{\partial\Omega}v\,u_n\,ds\\
&\qquad-\iint_\Omega\nabla v\cdot\nabla u\,dA
\end{aligned}\tag{8.2}
$$

y la **segunda** (*Green's second identity*)

$$
\begin{aligned}
&\iint_\Omega\big(v\,\Delta u-u\,\Delta v\big)\,dA\\
&\quad=\oint_{\partial\Omega}\big(v\,u_n-u\,v_n\big)\,ds .
\end{aligned}\tag{8.3}
$$

**Demostración · [Teorema 8.2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#edp08-green).** *Idea:* aplicar la divergencia al campo $v\,\nabla u$. La regla del producto da $\nabla\cdot(v\nabla u)=\nabla v\cdot\nabla u+v\,\Delta u$, y en el borde $(v\nabla u)\cdot\mathbf n=v\,\partial u/\partial n$. El teorema de la divergencia dice entonces

$$
\begin{gathered}\iint_\Omega\big(\nabla v\cdot\nabla u+v\,\Delta u\big)dA\\{}=\oint_{\partial\Omega}v\,\frac{\partial u}{\partial n}\,ds,\end{gathered}
$$

que es [(8.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#eq:edp08-green1). Para la segunda, se escribe la primera con los papeles de $u$ y $v$ cambiados y se resta: el término $\nabla u\cdot\nabla v$ es el mismo en las dos y se cancela.

∎

*Diagrama: **De la divergencia a todo lo demás.** Cada fórmula sale de elegir bien una función. Las casillas de abajo son los resultados de este capítulo que se obtienen con esa elección.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#08-diagrama-2))

Dos casos particulares se usan una y otra vez. Con $v=1$, lo que hay dentro es lo que sale:

$$
\iint_\Omega\Delta u\,dA=\oint_{\partial\Omega}\frac{\partial u}{\partial n}\,ds .\tag{8.4}
$$

En particular, **el flujo total de una función armónica a través de cualquier curva cerrada que encierre solo puntos de su dominio es cero**. Con $v=u$ se obtiene la **identidad de energía**:

$$
\begin{aligned}
&\iint_\Omega u\,\Delta u\,dA\\
&\quad=\oint_{\partial\Omega}u\,u_n\,ds\\
&\qquad-\iint_\Omega|\nabla u|^2\,dA .
\end{aligned}\tag{8.5}
$$

**Ejemplo 8.3** (comprobar la identidad con las dos funciones de la galería). En el disco unidad, $\partial/\partial n=\partial/\partial r$. Para $u=x^2+y^2=r^2$, $\partial u/\partial r=2$ en el borde, así que el lado derecho de [(8.4)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#eq:edp08-flujo) es $2\cdot2\pi=4\pi$; el izquierdo, $\Delta u=4$ por el área $\pi$, también. Para $u=e^x\cos y$ los dos lados valen cero: lo que entra por una parte del borde sale por otra.

## La representación integral de la solución

Si conocemos el borde, ¿cuánto de lo de dentro queda determinado? La respuesta usa una función especial, la que describe **una sola fuente puntual**. Con distancia $r=|\mathbf y-\mathbf x|$ al punto $\mathbf x$, la **solución fundamental** (*fundamental solution*) del plano es

$$
\Phi=-\frac1{2\pi}\ln r .\tag{8.6}
$$

Tiene dos propiedades. Es armónica fuera de $\mathbf x$, porque es radial de la forma $A+B\ln r$ (ejemplo del [cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html)). Y el flujo $-\partial\Phi/\partial r$ que sale por cualquier circunferencia centrada en $\mathbf x$ es $\dfrac1{2\pi r}\cdot2\pi r=1$: emite una unidad. En este curso eso se escribe $-\Delta\Phi=\delta$, con $\delta$ la fuente puntual del [cap. 12](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html); aquí no hace falta, porque el punto singular se recorta.

**Teorema 8.4** (representación integral en el plano). Sean $\Omega$ acotado con borde suave a trozos, $u\in C^2(\bar\Omega)$ y $\mathbf x\in\Omega$. Entonces, integrando en la variable $\mathbf y$,

$$
\begin{aligned}
u(\mathbf x)={}&\oint_{\partial\Omega}\Phi\,\frac{\partial u}{\partial n}\,ds\\
&-\oint_{\partial\Omega}u\,\frac{\partial\Phi}{\partial n}\,ds\\
&-\iint_\Omega\Phi\,\Delta u\,dA .
\end{aligned}\tag{8.7}
$$

**Demostración · [Teorema 8.4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#edp08-representacion).** *Idea:* sacar un disquito alrededor de $\mathbf x$, donde $\Phi$ explota, aplicar la segunda fórmula de Green en lo que queda y hacer que el disquito se achique.

Sea $D_\varepsilon$ el disco de centro $\mathbf x$ y radio $\varepsilon$, contenido en $\Omega$, y $\Omega_\varepsilon=\Omega\setminus\bar D_\varepsilon$. En $\Omega_\varepsilon$ todo es suave y $\Delta\Phi=0$. Con $v=\Phi$, [(8.3)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#eq:edp08-green2) da

$$
\begin{gathered}\iint_{\Omega_\varepsilon}\Phi\,\Delta u\,dA\\{}=\oint_{\partial\Omega}\big(\Phi\,u_n-u\,\Phi_n\big)ds\\{}+\oint_{C_\varepsilon}\big(\Phi\,u_n-u\,\Phi_n\big)ds,\end{gathered}
$$

donde $u_n=\partial u/\partial n$ y $C_\varepsilon$ es la circunferencia del agujero. La normal **exterior a $\Omega_\varepsilon$** en $C_\varepsilon$ apunta hacia $\mathbf x$, así que allí $\partial/\partial n=-\partial/\partial r$.

**Primer término en $C_\varepsilon$.** $\Phi=-\ln\varepsilon/(2\pi)$ es constante y $|u_n|\le M$, con $M$ el máximo de $|\nabla u|$ en un disco fijo. Su valor absoluto es a lo sumo $\frac{|\ln\varepsilon|}{2\pi}\,M\,2\pi\varepsilon\to0$.

**Segundo término.** $\Phi_n=-\partial\Phi/\partial r=1/(2\pi\varepsilon)$, así que $-\oint_{C_\varepsilon}u\,\Phi_n\,ds=-\dfrac1{2\pi\varepsilon}\oint_{C_\varepsilon}u\,ds$, menos el promedio de $u$ en la circunferencia. Como $u$ es continua, tiende a $-u(\mathbf x)$.

**Lado izquierdo.** $\Phi$ es integrable aunque no esté acotada: $\int_0^\varepsilon|\ln r|\,r\,dr\to0$. Luego la integral sobre $\Omega_\varepsilon$ tiende a la integral sobre $\Omega$. En el límite, $\iint_\Omega\Phi\,\Delta u=\oint_{\partial\Omega}(\Phi u_n-u\Phi_n)-u(\mathbf x)$. Despejando $u(\mathbf x)$ queda [(8.7)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#eq:edp08-representacion).

∎

*Diagrama: **El agujero alrededor del punto.** La normal exterior de la región perforada apunta, en la circunferencia chica, hacia el centro. Cuando el radio tiende a cero, esa circunferencia entrega exactamente el valor de $u$ en $\mathbf x$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#08-diagrama-3))

La fórmula dice que $u$ en cualquier punto interior sale de tres datos: la fuente $-\Delta u$ dentro, y en el borde **tanto el valor de $u$ como su derivada normal**. Pero no se pueden dar los dos a gusto: un problema bien planteado pide uno solo (el ejemplo de Hadamard del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html) muestra qué pasa al dar ambos en un tramo). Cambiar $\Phi$ por otra función que elimine el dato que sobra es construir la **función de Green**, en el [cap. 12](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html).

**Ejemplo 8.5** (la fórmula recupera un cero). Sea $u=x^2+y^2$ en el disco unidad y $\mathbf x=0$. En el borde $r=1$: $\Phi=0$, $\Phi_n=-1/(2\pi)$ y $u=1$. La integral de borde es $-\oint u\,\Phi_n\,ds=1$. La de área es $-\iint\Phi\cdot4\,dA=\dfrac{4}{2\pi}\int_0^{2\pi}\!\!\int_0^1 r\ln r\,dr\,d\theta=4\cdot\big(-\tfrac14\big)=-1$. Suman $u(0)=0$.

**Corolario 8.6** (una función armónica es infinitamente derivable). Si $u\in C^2(\Omega)$ es armónica, tiene derivadas de todos los órdenes en $\Omega$.

**Demostración · [Corolario 8.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#edp08-suave).** Toma un disco cerrado de radio $R$ dentro de $\Omega$ y aplícale [(8.7)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#eq:edp08-representacion): como $\Delta u=0$, solo queda la integral sobre la circunferencia. Para $\mathbf x$ a distancia menor que $R/2$ del centro, $\mathbf y$ está a distancia al menos $R/2$ de $\mathbf x$, y el integrando tiene derivadas en $\mathbf x$ de todos los órdenes, continuas y acotadas. Se puede entonces derivar bajo la integral cuantas veces se quiera.

∎

En el espacio la fórmula es la misma con $\Phi=\dfrac1{4\pi r}$ y superficies en lugar de curvas.

## La condición de compatibilidad para el problema de Neumann

En el **problema de Neumann** (*Neumann problem*) se prescribe el flujo en el borde: $-\Delta u=f$ en $\Omega$, $\partial u/\partial n=g$ en $\partial\Omega$. No cualquier par $(f,g)$ sirve.

**Teorema 8.7** (compatibilidad y unicidad salvo constantes). Sea $u\in C^2(\bar\Omega)$ solución del problema de Neumann. Entonces

$$
\iint_\Omega f\,dA+\oint_{\partial\Omega}g\,ds=0 .\tag{8.8}
$$

Si además $\Omega$ es **conexo** (*connected*, de una sola pieza), dos soluciones del mismo problema difieren en una constante.

**Demostración · [Teorema 8.7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#edp08-compatibilidad).** La primera afirmación es [(8.4)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#eq:edp08-flujo): $\iint\Delta u=\oint g$ y $\Delta u=-f$. Para la segunda, sea $w=u_1-u_2$: es armónica y $\partial w/\partial n=0$. La identidad [(8.5)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#eq:edp08-energia) da $0=0-\iint_\Omega|\nabla w|^2\,dA$. El integrando es continuo y no negativo, luego $\nabla w=0$ en todo $\Omega$, y en un conexo eso obliga a que $w$ sea constante.

∎

La condición se lee como un balance (el [cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html) la obtuvo con fuentes y difusividad): en equilibrio, lo que se crea dentro más lo que entra por el borde suma cero. La condición también es suficiente en dominios razonables, con $f$ y $g$ suaves; la demostración de existencia queda fuera de este curso.

¿Y qué pasa si no se cumple? Con la ecuación del calor $u_t=\Delta u$ (difusividad 1) y el mismo borde, [(8.4)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#eq:edp08-flujo) da $\dfrac{d}{dt}\iint u\,dA=\oint g\,ds$. En el disco unidad, de área $\pi$, la temperatura media cambia a razón de $\dfrac1\pi\oint g\,ds$. Con $g=1$ entra calor por todo el borde y la media sube **2 por unidad de tiempo** (perímetro entre área), para siempre. No hay equilibrio.

*Diagrama: **Flujo equilibrado y flujo que acumula.** Las flechas hacia dentro son calor que entra ($g>0$). Con $g=\cos\theta$ entra por la derecha lo mismo que sale por la izquierda y queda el equilibrio $u=r\cos\theta$. Con $g=1$ solo entra y la media crece sin fin.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#08-diagrama-4))

> **Laboratorio interactivo: La condición de Neumann: dibuja el flujo en el borde de un disco y mira su integral**
>
> El disco empieza a temperatura 0 y se calienta o enfría solo por el borde, con $u_t=\Delta u$ y $\partial u/\partial n=g(\theta)$. Arranca con $g=\cos\theta$: la integral es 0 y la temperatura se asienta. Cambia a «todo entra» o dibuja un flujo propio y mira la media. Después mueve la constante que se suma a $g$ hasta que la integral vuelva a cero.
>
> Arrastra sobre la gráfica de g para dibujar tu propio flujo. La escala de color es la misma en todos los instantes.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#08-lab-1

## El teorema del valor medio

> **Imagínalo así.** En un grupo en equilibrio, cada persona tiene la altura media de quienes la rodean en círculo. Entonces nadie puede ser más alto que todos sus vecinos, porque el promedio de números menores es menor. Las funciones armónicas viven así, con todos los radios a la vez.

**Teorema 8.8** (del valor medio). Sea $u\in C^2(\Omega)$ armónica y $D$ un disco de centro $\mathbf x_0$ y radio $R$ cuyo cierre está en $\Omega$. Entonces $u(\mathbf x_0)$ es el promedio de $u$ sobre la circunferencia y también sobre el disco (con $\mathbf e_\theta=(\cos\theta,\operatorname{sen}\theta)$):

$$
\begin{gathered}
u(\mathbf x_0)\\{}=\frac1{2\pi}\int_0^{2\pi}\!u(\mathbf x_0{+}R\,\mathbf e_\theta)\,d\theta\\
{}=\frac1{\pi R^2}\iint_{D}u\,dA .
\end{gathered}\tag{8.9}
$$

**Demostración · [Teorema 8.8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#edp08-valor-medio).** *Idea:* ver cómo cambia el promedio al agrandar el radio. Sea $M(r)$ el promedio sobre la circunferencia de radio $r\le R$. Derivando bajo la integral, $M'(r)=\dfrac1{2\pi}\displaystyle\int_0^{2\pi}\frac{\partial u}{\partial r}\,d\theta$. Como $ds=r\,d\theta$, y en la circunferencia $\partial/\partial r=\partial/\partial n$, [(8.4)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#eq:edp08-flujo) da

$$
\begin{gathered}M'(r)=\frac1{2\pi r}\oint\frac{\partial u}{\partial n}\,ds\\{}=\frac1{2\pi r}\iint_{D_r}\Delta u\,dA .\end{gathered}\tag{8.10}
$$

Si $u$ es armónica, $M'=0$: el promedio no depende del radio. Cuando $r\to0$, $M(r)\to u(\mathbf x_0)$ por continuidad. Luego $M(R)=u(\mathbf x_0)$. Para el disco se integran los promedios de todas las circunferencias, cada una con su longitud:

$$
\begin{gathered}\frac1{\pi R^2}\int_0^RM(r)\,2\pi r\,dr\\{}=\frac{u(\mathbf x_0)}{\pi R^2}\int_0^R2\pi r\,dr\\{}=u(\mathbf x_0).\end{gathered}
$$

∎

La fórmula [(8.10)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#eq:edp08-derivada-media) dice más: el promedio **crece** con el radio donde $\Delta u>0$ y decrece donde $\Delta u<0$. Para $x^2+y^2$ con centro en $(1,0)$, el promedio en radio $r$ es $1+r^2$, contra un valor central de 1.

**Teorema 8.9** (recíproco del valor medio). Si $u\in C^2(\Omega)$ y $u(\mathbf x_0)$ es el promedio de $u$ sobre toda circunferencia pequeña alrededor de $\mathbf x_0$, para todo $\mathbf x_0\in\Omega$, entonces $u$ es armónica.

**Demostración · [Teorema 8.9](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#edp08-reciproco).** Supón $\Delta u(\mathbf x_0)>0$. Por continuidad, $\Delta u>0$ en un disco pequeño alrededor de $\mathbf x_0$, y [(8.10)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#eq:edp08-derivada-media) dice que allí $M'(r)>0$. Entonces $M(r)>\lim_{s\to0}M(s)=u(\mathbf x_0)$, contra la hipótesis. El caso $\Delta u(\mathbf x_0)<0$ es igual con $-u$.

∎

*Diagrama: **Dos funciones, el mismo círculo.** Arriba, los valores sobre la circunferencia al dar la vuelta. Los de $e^x\cos y$ se reparten alrededor del valor del centro, con promedio exactamente igual. Los de $x^2+y^2$ quedan todos por encima.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#08-diagrama-5))

> **Laboratorio interactivo: El valor medio: mueve un círculo dentro de una región y compara el valor en el centro con el promedio sobre el círculo**
>
> La región es el cuadrado $[-2,2]^2$. Arrastra el círculo y cambia su radio. Arranca en la armónica de prueba, $e^x\cos y$, con centro en el origen y radio 1: centro y promedio valen 1. Cambia a $x^2+y^2$ y mira cuánto se separan al crecer el radio. ¿Qué funciones de la lista pasan la prueba en todas partes?
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#08-lab-2

### Práctica (en la terminal): El promedio sobre círculos, con NumPy

Usa la carpeta `edp` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html), con el entorno virtual activado.

```
# Windows
cd $HOME\edp
.venv\Scripts\activate

# macOS y Linux
cd ~/edp
source .venv/bin/activate
```

1. Guarda este programa como `valor_medio.py` en la carpeta.

```
"""Promedio de una función sobre circunferencias de varios radios, comparado con su valor en el centro."""
import numpy as np
import matplotlib.pyplot as plt

theta = np.linspace(0, 2 * np.pi, 400, endpoint=False)
casos = [("e^x cos y", lambda x, y: np.exp(x) * np.cos(y), (0.0, 0.0)),
         ("e^x cos y", lambda x, y: np.exp(x) * np.cos(y), (0.4, -0.7)),
         ("x^2 + y^2", lambda x, y: x**2 + y**2, (1.0, 0.0))]
radios = np.linspace(0.05, 3, 60)

for nombre, u, (a, b) in casos:
    promedios = [u(a + r * np.cos(theta), b + r * np.sin(theta)).mean() for r in radios]
    plt.plot(radios, promedios, label=f"{nombre} en ({a}, {b})")
    print(f"{nombre} en ({a}, {b}): valor en el centro {u(a, b):.6f}")
    for r in (0.5, 1.0, 2.0, 3.0):
        m = u(a + r * np.cos(theta), b + r * np.sin(theta)).mean()
        print(f"   radio {r}: promedio {m:.6f}")

plt.xlabel("radio")
plt.ylabel("promedio sobre la circunferencia")
plt.legend()
plt.savefig("valor_medio.png", dpi=120)
plt.show()
```

2. Ejecútalo.

```
python valor_medio.py
```

En esta máquina imprimió esto y guardó `valor_medio.png`:

```
e^x cos y en (0.0, 0.0): valor en el centro 1.000000
   radio 0.5: promedio 1.000000
   radio 1.0: promedio 1.000000
   radio 2.0: promedio 1.000000
   radio 3.0: promedio 1.000000
e^x cos y en (0.4, -0.7): valor en el centro 1.141010
   radio 0.5: promedio 1.141010
   radio 1.0: promedio 1.141010
   radio 2.0: promedio 1.141010
   radio 3.0: promedio 1.141010
x^2 + y^2 en (1.0, 0.0): valor en el centro 1.000000
   radio 0.5: promedio 1.250000
   radio 1.0: promedio 2.000000
   radio 2.0: promedio 5.000000
   radio 3.0: promedio 10.000000
```

3. Cambia el centro o la función (prueba con `x**2 - y**2` y con `x**4 + y**4`).

**Qué observar:** con $e^x\cos y$ el promedio es el valor del centro con todos los radios; las dos curvas son horizontales. Con $x^2+y^2$ el promedio vale $1+r^2$. El promedio con puntos igualmente espaciados en la circunferencia es muy preciso para funciones suaves, y por eso coinciden todas las cifras.

### Caminantes al azar

El teorema del valor medio tiene una lectura de juego de azar. Parado en $\mathbf p_0$, traza el círculo más grande que quepa en el dominio, salta a un punto elegido al azar sobre su circunferencia y repite, hasta quedar muy cerca del borde. Allí anotas la temperatura del borde. Es la **caminata sobre esferas** (*walk on spheres*, Muller, 1956), un método de **Monte Carlo** (*Monte Carlo method*: estimar con promedios de sorteos).

**Proposición 8.10** (el promedio esperado es la solución). Sea $u$ armónica en $\Omega$ y continua en $\bar\Omega$. Si $\mathbf p_{k+1}$ se sortea uniformemente en la circunferencia de centro $\mathbf p_k$ y radio su distancia al borde, el valor esperado de $u(\mathbf p_k)$ es $u(\mathbf p_0)$ para todo $k$.

**Demostración · [Proposición 8.10](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#edp08-caminata).** La circunferencia cabe en $\bar\Omega$. Si la toca, el [Teorema 8.8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#edp08-valor-medio) se aplica a radios un poco menores y se pasa al límite, por la continuidad en $\bar\Omega$. Así, conocido $\mathbf p_k$, el promedio de $u(\mathbf p_{k+1})$ es $u(\mathbf p_k)$. Promediando ahora sobre $\mathbf p_k$, $E[u(\mathbf p_{k+1})]=E[u(\mathbf p_k)]$, y por inducción es $u(\mathbf p_0)$.

∎

Cuando el caminante está a distancia menor que un margen pequeño del borde, $u$ allí casi es el dato de borde más cercano. El promedio de $N$ caminantes se acerca al valor esperado con un error típico que baja como $1/\sqrt N$. La relación con el movimiento al azar continuo (Kakutani, 1944) está en [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/11-movimiento-browniano.html).

*Diagrama: **Un caminante sobre esferas.** Cada salto va a la circunferencia más grande que cabe: cerca del borde los círculos son chicos y el caminante termina en pocos pasos.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#08-diagrama-6))

> **Laboratorio interactivo: Caminantes al azar: lanza caminantes desde un punto, promedia la temperatura donde salen y mira el promedio acercarse a la solución**
>
> El disco de la galería (arriba 1, abajo 0) desde $(0,\tfrac12)$, donde la solución exacta es $0{,}795167$. Lanza uno, mira su recorrido y luego lanza cientos. La semilla inicial es 2026; «Otra semilla» repite el experimento con otro azar. Toca el disco para cambiar el punto de partida.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#08-lab-3

## El principio del máximo

Del valor medio se sigue que una función armónica no puede tener una cima en el interior: en la cima, el promedio de los vecinos sería menor que ella. Hay dos versiones y no dicen lo mismo. Antes, una función con $\Delta u\ge0$ se llama **subarmónica** (*subharmonic*): su promedio crece con el radio, y la primera versión vale para ella.

**Teorema 8.11** (principio del máximo débil). Sea $\Omega$ abierto **acotado** y $u$ continua en $\bar\Omega$, con derivadas segundas en $\Omega$ y $\Delta u\ge0$. Entonces

$$
\max_{\bar\Omega}u=\max_{\partial\Omega}u .
$$

Si $u$ es armónica, también $\min_{\bar\Omega}u=\min_{\partial\Omega}u$.

**Demostración · [Teorema 8.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#edp08-max-debil).** *Idea:* empujar un poco $u$ para que el laplaciano sea estrictamente positivo, lo que prohíbe los máximos interiores. Sea $v=u+\varepsilon(x^2+y^2)$ con $\varepsilon>0$. Entonces $\Delta v\ge4\varepsilon>0$. Como $\bar\Omega$ es cerrado y acotado, $v$ alcanza un máximo. Si fuera en un punto interior, allí $v_{xx}\le0$ y $v_{yy}\le0$, así que $\Delta v\le0$: imposible. Luego el máximo de $v$ está en $\partial\Omega$. Si $\Omega$ cabe en el disco de radio $R$,

$$
\begin{gathered}\max_{\bar\Omega}u\le\max_{\bar\Omega}v=\max_{\partial\Omega}v\\{}\le\max_{\partial\Omega}u+\varepsilon R^2 .\end{gathered}
$$

Como $\varepsilon$ es arbitrario, $\max_{\bar\Omega}u\le\max_{\partial\Omega}u$; la otra desigualdad es obvia porque $\partial\Omega\subset\bar\Omega$. Para el mínimo, se aplica a $-u$, que también es armónica.

∎

El débil dice que el máximo **se alcanza** en el borde, pero no impide que además se alcance dentro (una constante lo alcanza en todas partes). El fuerte cierra esa puerta.

**Teorema 8.12** (principio del máximo fuerte). Sea $\Omega$ abierto y **conexo**, y $u$ armónica en $\Omega$. Si $u$ alcanza su máximo (o su mínimo) en un punto de $\Omega$, entonces $u$ es constante.

**Demostración · [Teorema 8.12](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#edp08-max-fuerte).** Sea $M$ el máximo y $A=\{\mathbf x\in\Omega:u(\mathbf x)=M\}$, que no es vacío. $A$ es cerrado en $\Omega$ porque $u$ es continua. Es también abierto: si $\mathbf x_0\in A$ y $D$ es un disco pequeño con centro en $\mathbf x_0$, el valor medio sobre el disco da $\iint_D(M-u)\,dA=0$. El integrando es continuo y no negativo, así que $u=M$ en todo $D$. En un conjunto conexo, el único subconjunto no vacío, abierto y cerrado es el total: $A=\Omega$. Para el mínimo se usa $-u$.

∎

*Diagrama: **Para qué sirve cada hipótesis.** El débil pide dominio acotado: en el semiplano, $u=y$ vale 0 en el borde y crece sin límite. El fuerte pide dominio conexo: en dos discos separados, $u=0$ en uno y $u=1$ en el otro alcanza el máximo dentro sin ser constante.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#08-diagrama-7))

Para la ecuación del calor hay un enunciado parecido, con el máximo en el borde parabólico (el instante inicial y los extremos); con él se prueba la unicidad sin usar energía.

*Diagrama: **Las dos piezas de la galería.** En la placa y en el disco las isotermas van de un tramo del borde a otro y no forman ninguna cima cerrada: lo más caliente y lo más frío están en el borde.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#08-diagrama-10))

**Observación 8.13** (la carga rompe el principio). La membrana con presión, $-\Delta u=p/T>0$, no es armónica y ni siquiera subarmónica: es **superarmónica** (*superharmonic*, $\Delta u\le0$) y puede abombarse por encima del aro. Para ella vale el principio del mínimo.

> **Laboratorio interactivo: Principio del máximo: deforma el borde de una membrana y mira dónde queda el punto más alto**
>
> El disco unidad con la altura del aro $h(\theta)$: elige una forma o dibuja la tuya, gira la vista y busca el punto más alto. Después sube la presión y mira en qué momento el máximo abandona el borde.
>
> Arrastra sobre la gráfica de abajo para dibujar tu aro. El aro que se usa es el dibujo con sus primeros 16 armónicos, la curva continua.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#08-lab-4

## Unicidad y estabilidad del problema interior de Dirichlet

El **problema de Dirichlet interior** (*interior Dirichlet problem*) pide $\Delta u=0$ en $\Omega$ y $u=g$ en $\partial\Omega$, con $g$ continua. Que la solución exista se ve construyéndola en el rectángulo y en el disco ([cap. 5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html)); que sea **una sola** y que no dependa a saltos del dato es consecuencia del máximo.

**Teorema 8.14** (unicidad y estabilidad). Sea $\Omega$ acotado y $u_1,u_2$ continuas en $\bar\Omega$, armónicas en $\Omega$, con datos de borde $g_1,g_2$. Entonces

$$
\begin{aligned}
&\max_{\bar\Omega}|u_1-u_2|\\
&\quad=\max_{\partial\Omega}|g_1-g_2| .
\end{aligned}\tag{8.11}
$$

En particular, si $g_1=g_2$, las dos soluciones coinciden.

**Demostración · [Teorema 8.14](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#edp08-unicidad).** $w=u_1-u_2$ es armónica, continua en $\bar\Omega$, y vale $g_1-g_2$ en el borde. Sea $m=\max_{\partial\Omega}|g_1-g_2|$. Por el [Teorema 8.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#edp08-max-debil), $\max w\le m$ y $\min w\ge-m$. Luego $|w|\le m$ en todo $\bar\Omega$, con igualdad en algún punto del borde.

∎

Hay una segunda demostración de la unicidad, por energía, que sirve también para otras condiciones de borde. Si $w$ es armónica con $w=0$ en el borde y $w\in C^2(\bar\Omega)$, [(8.5)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#eq:edp08-energia) da $\iint|\nabla w|^2=\oint w\,w_n=0$. Luego $w$ es constante en cada pieza conexa y, por continuidad, igual a su valor en el borde: 0.

*Diagrama: **Cómo se prueba la unicidad.** Se restan dos soluciones y se demuestra que la diferencia es cero. El camino por energía pide más suavidad, pero funciona con Neumann y Robin; el del máximo pide menos y además da la estabilidad.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#08-diagrama-8))

Las tres condiciones de Hadamard quedan así: existencia (cap. 5 para rectángulo y disco), unicidad y, por [(8.11)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#eq:edp08-estabilidad), **dependencia continua**: un error de borde de a lo sumo $\delta$ cambia la solución a lo sumo $\delta$, en todos los puntos. Compara con el dato de Cauchy de Hadamard, donde un dato minúsculo producía una solución enorme.

Dentro, el efecto de un error oscilante es todavía menor. En el disco, si el dato cambia en $\delta\cos n\theta$, la solución cambia en $\delta\,r^n\cos n\theta$: a $r=\tfrac12$ y $n=10$ queda menos de la milésima parte de $\delta$. El borde arrugado se alisa hacia dentro.

*Diagrama: **Cuánto penetra un error del borde.** En el disco, una perturbación $\delta\cos n\theta$ se atenúa como $r^n$: cuantas más oscilaciones, menos se nota en el interior. La recta horizontal es la cota $\delta$ del principio del máximo.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#08-diagrama-9))

> **Laboratorio interactivo: Estabilidad del problema de Dirichlet: cambia un poco los datos del borde de la placa y mira la diferencia entre las dos soluciones**
>
> Se resuelve la placa de la galería (arriba a 1, centro $0{,}25$) y otra con el borde perturbado. Elige la forma de la perturbación, su tamaño $\delta$ y su frecuencia. El mapa muestra la diferencia $u_2-u_1$ con la escala $\pm\delta$, y la lectura compara su máximo dentro con el máximo en el borde.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#08-lab-5

### Con fuente, y lo que pasa si el dominio no está acotado

La cota se extiende al problema de Poisson, $-\Delta u=f$.

**Proposición 8.15** (cota con fuente). Si $\Omega$ cabe en un disco de radio $R$ centrado en el origen, $u\in C^2(\Omega)$ es continua en $\bar\Omega$, $-\Delta u=f$ en $\Omega$ y $u=g$ en $\partial\Omega$, entonces $\max|u|\le\max_{\partial\Omega}|g|+\dfrac{R^2}{4}\sup_\Omega|f|$.

**Demostración · [Proposición 8.15](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#edp08-poisson).** Sea $F=\sup|f|$ y $w=u+F\,(x^2+y^2)/4$. Entonces $\Delta w=-f+F\ge0$: $w$ es subarmónica, y por el [Teorema 8.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#edp08-max-debil) $u\le w\le\max_{\partial\Omega}w\le\max|g|+FR^2/4$. Lo mismo con $-u$, que resuelve el problema con $-f$ y $-g$.

∎

En un dominio no acotado nada de esto está garantizado: $u=0$ y $u=y$ resuelven ambas el problema del semiplano con borde cero. Se recupera la unicidad pidiendo soluciones acotadas, y en todo el plano vale más:

**Teorema 8.16** (Liouville). Una función armónica y acotada en todo el plano es constante.

**Demostración · [Teorema 8.16](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#edp08-liouville).** Sea $|u|\le M$ y $a$, $b$ dos puntos a distancia $d$. Por el valor medio en el disco de radio $R>d$, $u(a)-u(b)=\dfrac1{\pi R^2}\Big(\iint_{D_R(a)}u-\iint_{D_R(b)}u\Big)$. Lo común se cancela; lo que queda está en la corona $R-d\le|z-a|\le R+d$, de área $4\pi Rd$. Luego $|u(a)-u(b)|\le M\cdot4\pi Rd/(\pi R^2)=4Md/R$. Con $R\to\infty$, $u(a)=u(b)$.

∎

El disco de la galería tiene un dato que salta en dos puntos, así que [(8.11)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#eq:edp08-estabilidad) no se aplica tal cual. Sigue habiendo unicidad si se pide que la solución sea **acotada**.

**Proposición 8.17** (unicidad con saltos en el borde). Sea $\Omega$ abierto acotado y $\mathbf c_1,\dots,\mathbf c_k$ puntos de $\partial\Omega$. Sean $u_1,u_2$ armónicas y **acotadas** en $\Omega$, continuas en $\bar\Omega$ salvo quizá en esos puntos, e iguales en el resto de $\partial\Omega$. Entonces $u_1=u_2$ en $\Omega$.

**Demostración · [Proposición 8.17](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#edp08-saltos).** *Idea:* añadir una barrera que se haga enorme cerca de los puntos malos y luego multiplicarla por un número diminuto. Sea $w=u_1-u_2$, con $|w|\le K$, y sea $R$ el diámetro de $\Omega$. La función

$$
\beta(\mathbf p)=\sum_{i=1}^k\ln\frac{R}{|\mathbf p-\mathbf c_i|}
$$

es armónica en $\Omega$ (el logaritmo de la distancia a un punto lo es fuera del punto), no es negativa porque $|\mathbf p-\mathbf c_i|\le R$, y tiende a infinito en cada $\mathbf c_i$.

Fijamos $\mathbf p\in\Omega$ y $\varepsilon>0$, y quitamos a $\Omega$ los discos cerrados de radio $\rho$ alrededor de los $\mathbf c_i$. Con $\rho$ pequeño, $\mathbf p$ queda en lo que resta y $\varepsilon\ln(R/\rho)\ge K$. En el borde de esa región, $w-\varepsilon\beta\le0$: sobre $\partial\Omega$ porque $w=0$, y sobre los arcos de los discos porque allí $\varepsilon\beta\ge K$. La función $w-\varepsilon\beta$ es armónica, y el [Teorema 8.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#edp08-max-debil) da $w(\mathbf p)\le\varepsilon\beta(\mathbf p)$. Con $\varepsilon\to0$ queda $w(\mathbf p)\le0$. Cambiando $u_1$ por $u_2$, $w(\mathbf p)\ge0$.

∎

En el disco, la integral de Poisson del [cap. 5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html) es armónica, está acotada por los valores del dato y lo toma en los puntos donde es continuo. Por [Proposición 8.17](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#edp08-saltos) es, entonces, la **única** solución acotada; en los saltos puede tomar cualquier valor intermedio según por dónde se llegue.

> **En la práctica.** **Dónde se usa hoy.** La caminata sobre esferas no necesita malla, y por eso ha vuelto en gráficos por computador para resolver ecuaciones de Laplace y Poisson sobre geometrías muy complicadas ([Monte Carlo Geometry Processing](https://www.cs.cmu.edu/~kmcrane/Projects/MonteCarloGeometryProcessing/), 2020). El principio del máximo tiene una versión discreta en los esquemas de diferencias finitas de cinco puntos (cada nodo es el promedio de sus cuatro vecinos), la que usa el laboratorio 5. En visión por computador, la [edición de imágenes «de Poisson»](https://www.cs.princeton.edu/courses/archive/fall10/cos526/papers/perez03.pdf) (Pérez, Gangnet y Blake, 2003) pega un recorte resolviendo $-\Delta u=f$ con el borde de la imagen de destino.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Comprueba el valor medio sobre la circunferencia de centro $(a,b)$ y radio $R$ para $u=x^2-y^2$, calculando la integral.

**Pista.** El promedio de $\cos\theta$ y de $\operatorname{sen}\theta$ es 0, y el de $\cos^2\theta$ y $\operatorname{sen}^2\theta$ es $\tfrac12$.

**Solución.** $(a+R\cos\theta)^2-(b+R\operatorname{sen}\theta)^2$ tiene promedio $a^2+\tfrac{R^2}{2}-b^2-\tfrac{R^2}{2}=a^2-b^2$, el valor en el centro.

**Ejercicio 8.2** ★☆☆. En el disco unidad, ¿para qué valor de $c$ tiene solución $\Delta u=0$ con $\partial u/\partial r=\cos^2\theta-c$? Hállala.

**Pista.** $\cos^2\theta=\tfrac12+\tfrac12\cos2\theta$, y $r^n\cos n\theta$ es armónica.

**Solución.** La compatibilidad pide $\int_0^{2\pi}(\cos^2\theta-c)\,d\theta=\pi-2\pi c=0$, así que $c=\tfrac12$. Queda $g=\tfrac12\cos2\theta$. Con $u=A r^2\cos2\theta+C$, $u_r=2A\cos2\theta$ en $r=1$: $A=\tfrac14$. Solución: $u=\tfrac14r^2\cos2\theta+C$.

**Ejercicio 8.3** ★☆☆. Halla el máximo y el mínimo de $e^x\cos y$ en el disco unidad cerrado.

**Pista.** Están en el borde. Estudia $h(\theta)=e^{\cos\theta}\cos(\operatorname{sen}\theta)$.

**Solución.** Por el principio del máximo basta el borde. $h'(\theta)=-e^{\cos\theta}\big(\operatorname{sen}\theta\cos(\operatorname{sen}\theta)+\operatorname{sen}(\operatorname{sen}\theta)\cos\theta\big)=-e^{\cos\theta}\operatorname{sen}(\theta+\operatorname{sen}\theta)$. Se anula solo en $\theta=0$ y $\pi$, porque $\theta+\operatorname{sen}\theta$ es creciente de $0$ a $2\pi$. Máximo $h(0)=e\approx2{,}718282$; mínimo $h(\pi)=1/e\approx0{,}367879$.

**Ejercicio 8.4** ★★☆. Con la placa de la galería, demuestra sin series que el centro vale $\tfrac14$.

**Pista.** Gira la placa tres veces y suma las cuatro soluciones.

**Solución.** Las cuatro rotaciones de $u$ resuelven Laplace con el 1 en un lado distinto cada una. Su suma $S$ es armónica y vale 1 en todo el borde (salvo las esquinas). La función constante 1 es solución acotada con ese dato, y por [Proposición 8.17](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#edp08-saltos), con las cuatro esquinas como puntos exceptuados, $S=1$. En el centro las cuatro toman el mismo valor, luego $4u(\tfrac\pi2,\tfrac\pi2)=1$. Los datos saltan en las esquinas: por eso hace falta la unicidad entre soluciones acotadas.

**Ejercicio 8.5** ★★☆. Demuestra que $\Delta u=0$ en $\Omega$ con la condición de Robin $\partial u/\partial n+h\,u=g$, $h>0$, tiene a lo sumo una solución $C^2(\bar\Omega)$.

**Pista.** Resta dos soluciones y usa la identidad de energía.

**Solución.** La diferencia $w$ es armónica con $w_n=-h\,w$. De [(8.5)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#eq:edp08-energia), $0=\oint w\,w_n-\iint|\nabla w|^2=-h\oint w^2-\iint|\nabla w|^2$. Los dos términos son no negativos y suman 0, luego cada uno es 0: $\nabla w=0$ y $w=0$ en el borde. Entonces $w\equiv0$. Con $h=0$ solo se obtiene que es constante: es Neumann.

**Ejercicio 8.6** ★★☆. En el disco de la galería, ¿cuánto vale $u$ en el centro? Con los caminantes desde $(0,\tfrac12)$, ¿cuántos hacen falta para que el error típico sea $0{,}001$?

**Pista.** El error típico es $\sqrt{p(1-p)/N}$ con $p=0{,}795167$, porque cada caminante anota un 1 o un 0.

**Solución.** En el centro, el valor medio sobre una circunferencia de radio casi 1 promedia mitad 1 y mitad 0: $\tfrac12$. Para el segundo, $N=p(1-p)/10^{-6}=0{,}795167\cdot0{,}204833\cdot10^6\approx162\,877$. Para ganar una cifra decimal hacen falta cien veces más caminantes.

**Ejercicio 8.7** ★★★. Demuestra que si $u\in C^2(\Omega)$ y $\Delta u\ge0$, entonces $u(\mathbf x_0)\le$ el promedio sobre cualquier circunferencia cuyo disco cerrado está en $\Omega$, y deduce que una subarmónica que alcanza su máximo dentro de un conexo es constante.

**Pista.** Usa [(8.10)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html#eq:edp08-derivada-media) y repite la demostración del máximo fuerte con la desigualdad.

**Solución.** $M'(r)=\frac1{2\pi r}\iint_{D_r}\Delta u\ge0$ y $M(r)\to u(\mathbf x_0)$, así que $u(\mathbf x_0)\le M(r)$; integrando en $r$, también $u(\mathbf x_0)\le$ el promedio en el disco. Si $u(\mathbf x_0)=M$ es el máximo, $M\le$ promedio de $u\le M$, así que $\iint_D(M-u)=0$ y $u=M$ en $D$. El conjunto $\{u=M\}$ es abierto y cerrado, luego todo $\Omega$.

**Ejercicio 8.8** ★★★. Demuestra que si $u$ es armónica en todo el plano y $u\ge0$, entonces es constante.

**Pista.** $D_R(a)\subset D_{R+d}(b)$, con $d=|a-b|$.

**Solución.** Como $u\ge0$ y un disco está dentro del otro, $\iint_{D_R(a)}u\le\iint_{D_{R+d}(b)}u$. Por el valor medio, $\pi R^2u(a)\le\pi(R+d)^2u(b)$, o sea $u(a)\le(1+d/R)^2u(b)$. Con $R\to\infty$, $u(a)\le u(b)$. Cambiando $a$ por $b$ sale la otra desigualdad.

## Con la IA

### Prompt para la IA: ¿Qué hipótesis falta?

```
Propónme un enunciado sobre funciones armónicas (máximo, unicidad o compatibilidad) al que le falte una hipótesis, sin decirme cuál. Yo busco el contraejemplo y tú me das una pista por vez.
```

### Prompt para la IA: Revisa mi demostración por energía

```
Voy a probar que un problema de borde tiene una sola solución restando dos. Pídeme de a un paso: la ecuación de la diferencia, sus condiciones, la fórmula de Green elegida y el signo de cada término. Señala el primer paso flojo sin darme la solución.
```

## La idea clave

La divergencia convierte lo de dentro en lo de fuera, y de ahí salen las fórmulas de Green. Con ellas, una función armónica resulta ser el promedio de sus valores alrededor, y de esa sola propiedad salen los máximos en el borde, la unicidad y la estabilidad. **Una función armónica vale en cada punto el promedio de sus valores alrededor, y por eso no tiene máximos interiores.**

## Pruébate

### Pruébate

- **¿Qué función se usa como $v$ para obtener $\iint\Delta u=\oint u_n$?**
  Respuesta: $v=1$ en la primera fórmula de Green.
- **¿Por qué el problema de Neumann no tiene solución única?**
  Respuesta: Porque sumar una constante no cambia ni la ecuación ni la derivada normal.
- **¿Cuál es la solución fundamental del plano con $-\Delta\Phi=\delta$?**
  Respuesta: $\Phi=-\ln r/(2\pi)$.
- **¿En qué se diferencian el máximo débil y el fuerte?**
  Respuesta: El débil dice que el máximo se alcanza en el borde (dominio acotado); el fuerte, que si se alcanza dentro la función es constante (dominio conexo).
- **¿Cuánto puede cambiar la solución de Dirichlet si el dato cambia a lo sumo $\delta$?**
  Respuesta: A lo sumo $\delta$, en todo punto.
- **¿Por qué el promedio de los caminantes aproxima la solución?**
  Respuesta: Porque en cada salto el valor esperado de $u$ no cambia, por el valor medio.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el principio del módulo máximo de las funciones analíticas y cómo se relaciona con este?
   Pista: busca «maximum modulus principle».
2. Si una función solo cumple $\Delta u=0$ en sentido débil (bajo integrales), ¿por qué resulta ser infinitamente derivable?
   Pista: busca «Weyl's lemma Laplace equation».
3. ¿Por qué una película de jabón real, con pendientes grandes, no cumple exactamente Laplace?
   Pista: busca «minimal surface equation».
4. ¿Qué es el principio de Dirichlet y qué objeción le hizo Weierstrass?
   Pista: busca «Dirichlet's principle».
5. ¿Qué pasa con el problema de Dirichlet en un dominio con un punto quitado?
   Pista: busca «Zaremba» o «regular boundary point».

## Para saber más

### Para saber más

- [Green's identities](https://en.wikipedia.org/wiki/Green%27s_identities) · las fórmulas y sus usos, en inglés
- [Harmonic function](https://en.wikipedia.org/wiki/Harmonic_function) · valor medio, Liouville y regularidad, en inglés
- [Maximum principle](https://en.wikipedia.org/wiki/Maximum_principle) · el principio y sus versiones para operadores elípticos, en inglés
- [Walk-on-spheres method](https://en.wikipedia.org/wiki/Walk-on-spheres_method) · el método de Muller y sus variantes, en inglés
- [George Green en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Green/) · el molinero que publicó su ensayo en 1828, en inglés
