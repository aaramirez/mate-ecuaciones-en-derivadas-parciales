---
titulo: "Membranas, cilindros y coordenadas separables"
curso: "Ecuaciones en derivadas parciales"
posicion: "Capítulo 09 de 13"
url: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Membranas, cilindros y coordenadas separables

*Golpea un tambor y oirás algo menos definido que una cuerda: sus frecuencias no son múltiplos de la primera. Para calcularlas hay que separar variables en dos y tres dimensiones espaciales, y cada forma trae sus funciones: senos en el rectángulo, Bessel en el círculo y en el cilindro, Legendre en la esfera. El capítulo termina explicando en qué coordenadas funciona el método.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html.

El material de Matemática está en proceso de curado: puede tener errores.

Estira una piel sobre un aro y golpéala. La piel sube y baja, hay partes que se mueven mucho y líneas que no se mueven nada, y el sonido tiene una altura mucho menos clara que la de una cuerda. Golpea en el centro o cerca del borde y cambia el timbre. Todo eso está en una sola ecuación, la de la membrana, que se dedujo en el [cap. 6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html):

$$
\begin{gathered}u_{tt}=c^2\,\Delta u \ \text{ en }\Omega,\\u=0\ \text{ en }\partial\Omega .\end{gathered}\tag{9.1}
$$

Aquí $u(x,y,t)$ es la altura de la membrana (en metros), $c$ la velocidad de las ondas en ella (en m/s), $\Omega$ su forma, $\partial\Omega$ su borde y $\Delta u$ el **laplaciano** (*Laplacian*; también se escribe $\nabla^2u$). Buscamos **modos normales** (*normal modes*): soluciones $u=\varphi\,T$ en que toda la membrana vibra al mismo ritmo. Sustituyendo y dividiendo por $c^2\varphi T$,

$$
\frac{T''}{c^2\,T}=\frac{\Delta\varphi}{\varphi}=-\lambda,
$$

y quedan $T''+c^2\lambda T=0$ y un problema de **autovalores** (*eigenvalues*) en el espacio:

$$
\begin{gathered}-\Delta\varphi=\lambda\,\varphi\ \text{ en }\Omega,\\\varphi=0\ \text{ en }\partial\Omega .\end{gathered}\tag{9.2}
$$

Con $\lambda>0$, $T$ oscila con **frecuencia angular** (*angular frequency*) $\omega=c\sqrt\lambda$, en radianes por segundo. Así que las notas de un tambor son los autovalores de su forma. En el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html) la forma era un intervalo y la **autofunción** (*eigenfunction*) dependía de una variable. Ahora hay que volver a separar, y la manera de hacerlo depende de la geometría. La leyenda de colores es la del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html): frío azul, neutro, caliente cálido, y en las membranas el color es la altura, con las líneas nodales gruesas.

*Diagrama: **Elegir coordenadas y función especial.** La forma del dominio decide las coordenadas; las coordenadas, las ecuaciones ordinarias; y cada ecuación, su familia de funciones.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#09-diagrama-1))

## La membrana rectangular y sus modos

> **Imagínalo así.** Una cuadrícula de cuerdas cruzadas. A lo ancho vibra como una cuerda con $m$ medias ondas y a lo alto como otra con $n$. Cada pareja $(m,n)$ es un dibujo distinto de cimas y valles, como las casillas de un tablero de ajedrez que suben y bajan alternadas.

Toma $\Omega=(0,a)\times(0,b)$. Probamos $\varphi=X(x)Y(y)$ en [(9.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#eq:edp09-autovalores):

$$
\frac{X''}{X}+\frac{Y''}{Y}=-\lambda .
$$

El primer término solo depende de $x$ y el segundo solo de $y$, así que los dos son constantes. El borde pide $X(0)=X(a)=0$ e $Y(0)=Y(b)=0$: son dos problemas de la [barra](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html).

**Teorema 9.1** (los modos del rectángulo). Los autovalores de [(9.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#eq:edp09-autovalores) en $(0,a)\times(0,b)$ (con autofunciones de clase $C^2$ hasta el borde) son exactamente

$$
\begin{gathered}\lambda_{mn}=\pi^2\Big(\frac{m^2}{a^2}+\frac{n^2}{b^2}\Big),\\m,n=1,2,3,\dots\end{gathered}
$$

y las autofunciones de un autovalor $\lambda$ son las combinaciones de los $\varphi_{mn}=\operatorname{sen}\frac{m\pi x}{a}\operatorname{sen}\frac{n\pi y}{b}$ con $\lambda_{mn}=\lambda$.

**Demostración · [Teorema 9.1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#edp09-rectangulo).** Cada $\varphi_{mn}$ cumple el borde y $-\Delta\varphi_{mn}=\lambda_{mn}\varphi_{mn}$. Falta ver que no hay otras. Sea $\varphi\neq0$ una autofunción con autovalor $\lambda$. Como $\varphi$ y $\varphi_{mn}$ se anulan en el borde, la segunda identidad de Green ([cap. 8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html)) no deja términos de borde:

$$
\begin{gathered}\iint_\Omega(\varphi_{mn}\Delta\varphi\\-\varphi\,\Delta\varphi_{mn})\,dA=0 .\end{gathered}
$$

Sustituyendo $\Delta\varphi=-\lambda\varphi$ y $\Delta\varphi_{mn}=-\lambda_{mn}\varphi_{mn}$ queda $(\lambda_{mn}-\lambda)\iint\varphi\,\varphi_{mn}=0$. Así $\varphi$ es ortogonal a todo $\varphi_{mn}$ con $\lambda_{mn}\ne\lambda$. Solo hay un número finito de $\varphi_{mn}$ con $\lambda_{mn}=\lambda$; si a $\varphi$ se le restan sus proyecciones sobre ellos, lo que queda es ortogonal a **todos** los $\varphi_{mn}$. El sistema de senos dobles es **completo** (*complete*): solo la función nula es ortogonal a todos ([Análisis funcional, espacios de Hilbert](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html); aquí se enuncia). Luego $\varphi$ es esa combinación.

∎

Con datos iniciales $u=f$ y $u_t=g$, la solución es la serie doble

$$
\begin{gathered}
u=\sum_{m,n\ge1}T_{mn}(t)\,\varphi_{mn},\\
T_{mn}=A_{mn}\cos\omega_{mn}t\\\qquad+B_{mn}\operatorname{sen}\omega_{mn}t,\\
\omega_{mn}=c\sqrt{\lambda_{mn}},\\
A_{mn}=\frac4{ab}\iint_\Omega f\,\varphi_{mn},\\
B_{mn}=\frac4{ab\,\omega_{mn}}\iint_\Omega g\,\varphi_{mn}.
\end{gathered}\tag{9.3}
$$

Los coeficientes salen de la ortogonalidad, porque $\iint\varphi_{mn}\varphi_{pq}$ es el producto de dos integrales de senos y vale $ab/4$ si $(m,n)=(p,q)$ y $0$ si no. La convergencia se trata como en el [cap. 4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html).

**Ejemplo 9.2** (una piel inflada). En $[0,\pi]^2$ con $f=x(\pi-x)\,y(\pi-y)$ y $g=0$, cada factor es la integral de un seno del [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html), así que $A_{mn}=\dfrac{64}{\pi^2m^3n^3}$ si $m$ y $n$ son impares y $0$ si no. El primer modo lleva $A_{11}=64/\pi^2=6{,}484556$ y el siguiente, $A_{13}$, veintisiete veces menos.

### Cuadrado: frecuencias repetidas

**Observación 9.3** (La galería). **La membrana cuadrada** (entró en el [cap. 6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html)) es $[0,\pi]^2$ con borde fijo; con $c=1$ sus frecuencias son $\sqrt{m^2+n^2}$.

En el cuadrado, $(m,n)$ y $(n,m)$ tienen la misma frecuencia. A veces hay más coincidencias: como $50=1+49=25+25$, los tres modos $(1,7)$, $(7,1)$ y $(5,5)$ suenan a $\omega=\sqrt{50}=7{,}071068$. Un autovalor con varias autofunciones independientes se llama **degenerado** (*degenerate*), y su **multiplicidad** (*multiplicity*) es cuántas son. Aquí es el número de maneras de escribir $\lambda$ como suma de dos cuadrados de enteros positivos, contando el orden.

*Diagrama: **Contar modos es contar puntos.** Cada modo es un punto entero $(m,n)$ y los de igual frecuencia están en el mismo cuarto de circunferencia.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#09-diagrama-2))

Cualquier combinación de autofunciones de un mismo $\lambda$ sigue siendo autofunción, y por tanto un modo. Sus **líneas nodales** (*nodal lines*, donde $\varphi=0$ y la membrana no se mueve) cambian con la mezcla.

**Ejemplo 9.4** (la mezcla de (1,3) y (3,1)). Como $\operatorname{sen}3y=\operatorname{sen}y\,(4\cos^2y-1)$,

$$
\begin{gathered}\operatorname{sen}x\operatorname{sen}3y+s\operatorname{sen}3x\operatorname{sen}y\\=\operatorname{sen}x\operatorname{sen}y\cdot C,\\C=4\cos^2y-1\\\qquad+s\,(4\cos^2x-1).\end{gathered}
$$

Dentro del cuadrado $\operatorname{sen}x\operatorname{sen}y$ no se anula, así que la línea nodal es $C=0$. Con $s=0$ son dos rectas horizontales ($\cos^2y=\tfrac14$). Con $s=1$ queda $\cos^2x+\cos^2y=\tfrac12$, una curva **cerrada**. Con $s=-1$ queda $\cos^2x=\cos^2y$: las dos diagonales.

*Diagrama: **Una sola frecuencia, muchos dibujos.** Las cuatro mezclas vibran a $\omega=\sqrt{10}$; solo cambian los pesos.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#09-diagrama-3))

> **Laboratorio interactivo: Modos degenerados: combina modos de la membrana cuadrada que tienen la misma frecuencia y mira cómo cambian las líneas nodales**
>
> Elige una familia de frecuencia y mueve los pesos de cada modo. El mapa muestra la altura y las líneas gruesas son las nodales; la vista de «arena» echa granos donde la membrana casi no se mueve. Arranca en $\omega^2=10$ con pesos iguales: la curva cerrada del ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#09-lab-1

Las figuras de arena que Ernst Chladni publicó en 1787 se parecen a estas, pero **no son de membranas**. Chladni frotaba con un arco el borde de **placas** rígidas con la arena encima. Una placa tiene rigidez propia: su ecuación lleva el **bilaplaciano** (*biharmonic operator*) $\Delta^2=\Delta\Delta$, con bordes libres en lugar de fijos. Las líneas nodales de la membrana cuadrada se les parecen, nada más.

## La membrana circular: funciones de Bessel y los ceros que dan las frecuencias

> **Imagínalo así.** Las ondas en una taza de café. Unas suben y bajan el centro y forman anillos; otras mecen un lado contra el otro y parten la superficie en porciones de pizza. Un modo cualquiera tiene unos cuantos diámetros quietos y unos cuantos anillos quietos.

**Observación 9.5** (La galería). **El tambor** (entra aquí; vuelve en el [cap. 10](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html)) es la membrana circular de radio $1$ con $c=1$. Sus frecuencias son ceros de funciones de Bessel.

En un disco de radio $a$, el borde es $r=a$: conviene usar polares, con el laplaciano del [cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html). Con $\varphi=R(r)\,\Theta(\theta)$ y multiplicando por $r^2/(R\Theta)$,

$$
\frac{r^2R''+rR'}{R}+\lambda r^2=-\frac{\Theta''}{\Theta}=\mu .
$$

El ángulo debe cerrar: $\Theta$ tiene período $2\pi$. Como en el anillo del [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html), eso obliga a $\mu=m^2$ con $m=0,1,2,\dots$ y $\Theta=A\cos m\theta+B\operatorname{sen}m\theta$. Queda la ecuación radial

$$
\begin{gathered}r^2R''+rR'\\+(\lambda r^2-m^2)R=0,\\R(a)=0,\\R\ \text{acotada en }0 .\end{gathered}\tag{9.4}
$$

Como $\varphi$ se anula en el borde, la primera identidad de Green da $\lambda\iint|\varphi|^2=\iint|\nabla\varphi|^2$. Luego $\lambda\ge0$, y $\lambda=0$ forzaría $\varphi$ constante y por tanto nula. Así $\lambda>0$, y el cambio $s=\sqrt\lambda\,r$ convierte [(9.4)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#eq:edp09-radial) en la **ecuación de Bessel** (*Bessel's equation*) de orden $m$, $s^2R''+sR'+(s^2-m^2)R=0$, que se resuelve por series en [Ecuaciones diferenciales ordinarias](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html). Su solución regular es la **función de Bessel de primera especie** (*Bessel function of the first kind*)

$$
\begin{gathered}J_m(s)=\\\sum_{j=0}^{\infty}\frac{(-1)^j}{j!\,(j+m)!}\Big(\frac s2\Big)^{2j+m}.\end{gathered}\tag{9.5}
$$

$J_m$ oscila como un coseno que se va amortiguando y tiene infinitos ceros positivos $j_{m,1}<j_{m,2}<\cdots$ (lo recoge la **DLMF** (*Digital Library of Mathematical Functions*, la biblioteca digital de funciones del instituto de estándares de Estados Unidos) en sus [ceros de Bessel](https://dlmf.nist.gov/10.21)).

**Teorema 9.6** (los modos del tambor). Las autofunciones de la forma $R(r)\,\Theta(\theta)$ del disco de radio $a$ con borde fijo son

$$
\begin{gathered}\varphi_{mk}=\\J_m\Big(\frac{j_{m,k}\,r}{a}\Big)\,\Theta_m,\\\Theta_m=A\cos m\theta+B\operatorname{sen}m\theta,\\\lambda_{mk}=\frac{j_{m,k}^2}{a^2},\\\omega_{mk}=\frac{c\,j_{m,k}}{a},\end{gathered}
$$

con $m\ge0$ y $k\ge1$.

**Demostración · [Teorema 9.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#edp09-tambor).** Ya se vio que $\Theta$ es la combinación trigonométrica y que $\lambda>0$. Falta la parte radial. Una ecuación de segundo orden tiene dos soluciones independientes: $y_1=J_m$ y otra $y_2$. Escrita como $y''+y'/s+(\dots)y=0$, el **wronskiano** (*Wronskian*) $y_1y_2'-y_1'y_2$ vale $C/s$ con $C\ne0$ (fórmula de Abel). Por tanto

$$
\Big(\frac{y_2}{J_m}\Big)'=\frac{C}{s\,J_m(s)^2}.
$$

Cerca de $0$, la serie [(9.5)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#eq:edp09-J) da $J_m(s)\approx(s/2)^m/m!$, que no se anula para $s>0$ pequeño. El lado derecho se comporta como una constante no nula por $s^{-2m-1}$, y al integrarlo, $y_2/J_m$ crece como $\ln s$ si $m=0$ y como $s^{-2m}$ si $m\ge1$. Entonces $y_2$ se comporta como $\ln s$ o como $s^{-m}$: **no está acotada en el centro**. Una $R$ acotada no puede tener parte de $y_2$, así que $R=J_m(\sqrt\lambda\,r)$. El borde exige $J_m(\sqrt\lambda\,a)=0$, es decir, $\sqrt\lambda\,a=j_{m,k}$.

∎

La condición «acotada en el centro» no es un adorno: es la que reemplaza al segundo extremo que no tenemos. Las soluciones producto bastan, porque estos modos forman un sistema completo en el disco (se enuncia).

### Diámetros y circunferencias nodales

El factor $\cos m\theta$ se anula en $2m$ rayos, es decir, en **$m$ diámetros**. El factor radial se anula dentro del disco donde $j_{m,k}r/a=j_{m,i}$ con $i<k$: son **$k-1$ circunferencias** interiores. Además, si $m>0$ el autovalor es doble, porque $\cos m\theta$ y $\operatorname{sen}m\theta$ dan el mismo dibujo girado. Solo los modos con $m=0$ mueven el centro. Un golpe con simetría circular solo despierta los de $m=0$, porque $\int_0^{2\pi}\cos m\theta\,d\theta=0$ si $m\ge1$, y lo mismo con el seno (ejercicio 8).

*Diagrama: **Modos del tambor.** Columnas: $m=0,1,2$ diámetros. Filas: $k=1,2,3$, es decir, $0,1,2$ circunferencias interiores.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#09-diagrama-4))

Para la ortogonalidad hay que integrar con el área, $dA=r\,dr\,d\theta$. Los factores angulares de distinto $m$ son ortogonales, y para un mismo $m$ los radiales lo son **con peso** $r$:

$$
\begin{gathered}\int_0^a R_k\,R_l\,r\,dr=N_k\,\delta_{kl},\\N_k=\frac{a^2}{2}J_{m+1}(j_{m,k})^2,\\R_k(r)=J_m\Big(\frac{j_{m,k}r}{a}\Big),\end{gathered}\tag{9.6}
$$

donde $\delta_{kl}$ vale $1$ si $k=l$ y $0$ si no. La ortogonalidad es un caso de la teoría de Sturm-Liouville del [cap. 10](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html); la integral del cuadrado está en el [DLMF](https://dlmf.nist.gov/10.22). Con ella se calculan los coeficientes de cualquier golpe inicial.

### Las frecuencias no son enteras

Las diez primeras, divididas por la más grave, $j_{0,1}=2{,}404826$:

| Modo $(m,k)$ | (0,1) | (1,1) | (2,1) | (0,2) | (3,1) |
|---|---|---|---|---|---|
| $\omega/\omega_{01}$ | 1 | 1,593341 | 2,135549 | 2,295417 | 2,653066 |

| Modo $(m,k)$ | (1,2) | (4,1) | (2,2) | (0,3) | (5,1) |
|---|---|---|---|---|---|
| $\omega/\omega_{01}$ | 2,917295 | 3,155465 | 3,500147 | 3,598485 | 3,647451 |

En una cuerda serían $1,2,3,\dots$ y el oído fundiría todo en una sola nota. Aquí los **sobretonos** (*overtones*) no encajan.

*Diagrama: **Cuerda contra tambor.** Las líneas de la cuerda caen en los enteros; las del tambor circular ideal, no.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#09-diagrama-5))

> **Laboratorio interactivo: El tambor: elige un modo (m, k) de la membrana circular y mira sus líneas nodales y su frecuencia**
>
> Elige cuántos diámetros ($m$) y qué cero ($k$), y ajusta el radio y la velocidad. El disco muestra la membrana vibrando en cámara lenta; debajo, las diez primeras frecuencias comparadas con los enteros. Arranca en la fundamental, $(0,1)$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#09-lab-2

### Práctica (en la terminal): Las diez primeras frecuencias del tambor con SciPy

Se usa la carpeta `edp` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html), con su entorno virtual. Actívalo.

```
# Windows
cd $HOME\edp
.venv\Scripts\activate

# macOS y Linux
cd ~/edp
source .venv/bin/activate
```

1. Guarda este programa como `tambor.py`. Pide los ceros de $J_m$ a `scipy.special.jn_zeros`, ordena los modos y mide qué tan lejos queda cada cociente de un entero.

```
import numpy as np
import matplotlib.pyplot as plt
from scipy.special import jn_zeros, jv

modos = sorted((j, m, k) for m in range(10)
               for k, j in enumerate(jn_zeros(m, 5), 1))[:10]
j01 = modos[0][0]
for j, m, k in modos:
    q = j / j01
    print(f"(m,k)=({m},{k})  j={j:.6f}  cociente={q:.6f}"
          f"  distancia al entero={abs(q - round(q)):.3f}")

r = np.linspace(0, 1, 200)
t = np.linspace(0, 2 * np.pi, 200)
R, T = np.meshgrid(r, t)
fig, ejes = plt.subplots(2, 5, figsize=(12, 5),
                         subplot_kw={"projection": "polar"})
for ax, (j, m, k) in zip(ejes.flat, modos):
    Z = jv(m, j * R) * np.cos(m * T)
    A = np.abs(Z).max()          # escala simétrica: el cero queda neutro
    ax.pcolormesh(T, R, Z, cmap="coolwarm", vmin=-A, vmax=A)
    ax.contour(T, R, Z, [0], colors="k")
    ax.set_title(f"({m},{k})")
    ax.set_axis_off()
plt.tight_layout()
plt.savefig("tambor.png", dpi=120)
plt.show()
```

2. Ejecútalo.

```
python tambor.py
```

En esta máquina imprimió:

```
(m,k)=(0,1)  j=2.404826  cociente=1.000000  distancia al entero=0.000
(m,k)=(1,1)  j=3.831706  cociente=1.593341  distancia al entero=0.407
(m,k)=(2,1)  j=5.135622  cociente=2.135549  distancia al entero=0.136
(m,k)=(0,2)  j=5.520078  cociente=2.295417  distancia al entero=0.295
(m,k)=(3,1)  j=6.380162  cociente=2.653066  distancia al entero=0.347
(m,k)=(1,2)  j=7.015587  cociente=2.917295  distancia al entero=0.083
(m,k)=(4,1)  j=7.588342  cociente=3.155465  distancia al entero=0.155
(m,k)=(2,2)  j=8.417244  cociente=3.500147  distancia al entero=0.500
(m,k)=(0,3)  j=8.653728  cociente=3.598485  distancia al entero=0.402
(m,k)=(5,1)  j=8.771484  cociente=3.647451  distancia al entero=0.353
```

**Qué observar:** salvo la fundamental, ningún cociente es entero. Por eso un tambor no suena con una nota tan definida como una cuerda. En la imagen, cuenta diámetros y circunferencias quietas y compáralos con $(m,k)$.

## Laplace en un cilindro circular y las funciones modificadas de Bessel

Piensa en una lata con la superficie a temperaturas fijadas. En el equilibrio, $\Delta u=0$ dentro, con $0\le r<a$ y $0<z<H$. Para datos que no dependen de $\theta$ (**simetría axial**, *axial symmetry*), $u=R(r)Z(z)$ da

$$
\frac{R''+R'/r}{R}=-\frac{Z''}{Z}=\text{constante}.
$$

El signo de la constante lo decide **dónde está el dato**, igual que en el rectángulo del [cap. 5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html). En la dirección con extremos a cero hace falta oscilar.

- **Dato en una tapa, lado y otra tapa a cero.** Oscila en $r$: $R=J_0(j_{0,k}r/a)$ y $Z=\operatorname{senh}(j_{0,k}z/a)$.
- **Dato en el lado, tapas a cero.** Oscila en $z$: $Z=\operatorname{sen}(n\pi z/H)$, y entonces $R''+R'/r-(n\pi/H)^2R=0$.

La segunda es la **ecuación de Bessel modificada** (*modified Bessel equation*) de orden $0$. Su solución regular en el centro es la **función modificada de Bessel** (*modified Bessel function*)

$$
I_0(x)=\sum_{j=0}^\infty\frac{(x/2)^{2j}}{(j!)^2},\tag{9.7}
$$

que no oscila: todos sus términos son positivos, $I_0(0)=1$, crece siempre y para $x$ grande se parece a $e^x/\sqrt{2\pi x}$ ([DLMF, comportamiento asintótico](https://dlmf.nist.gov/10.40)). La otra solución, $K_0$, crece sin límite en el centro y se descarta.

*Diagrama: **El dato decide la función.** Tapa caliente: oscila en el radio, con $J_0$. Lado caliente: oscila en la altura, con $I_0$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#09-diagrama-6))

**Teorema 9.7** (el lado del cilindro). Sea $f$ continua a trozos en $[0,H]$ y $b_n=\frac2H\int_0^Hf(z)\operatorname{sen}\frac{n\pi z}{H}\,dz$. La serie

$$
\begin{gathered}u(r,z)=\\\sum_{n=1}^\infty b_n\,q_n(r)\,\operatorname{sen}\frac{n\pi z}{H},\\q_n(r)=\frac{I_0(n\pi r/H)}{I_0(n\pi a/H)},\end{gathered}
$$

es armónica en el interior del cilindro, vale $0$ en las tapas y, puesta en $r=a$, es la serie de senos de $f$. El dato del lado se toma así:

- si $f$ es continua, suave a trozos y $f(0)=f(H)=0$, la serie converge uniformemente en $0\le r\le a$, y $u$ es continua hasta el lado y vale allí $f$;
- si $f$ solo es suave a trozos, para cada $z\in(0,H)$, $u(r,z)$ tiende al promedio de $f(z^-)$ y $f(z^+)$ cuando $r\to a$ desde dentro, siguiendo el radio.

Los productos $R(r)Z(z)$ acotados en el eje y nulos en las tapas son exactamente los múltiplos de los términos de esta serie.

**Demostración · [Teorema 9.7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#edp09-cilindro).** **La separación.** Con $R(r)Z(z)$ y $Z(0)=Z(H)=0$, la constante que iguala a $-Z''/Z$ debe ser $(n\pi/H)^2$ por el [problema de la barra](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html), así que $Z=\operatorname{sen}(n\pi z/H)$. En $x=n\pi r/H$ la ecuación radial es $x^2y''+xy'-x^2y=0$. La serie [(9.7)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#eq:edp09-I0) la cumple término a término. Para la segunda solución $y_2$, como en el tambor, $(y_2/I_0)'=C/(x\,I_0^2)$ con $C\ne0$; cerca de $0$, $I_0\approx1$, así que $y_2/I_0$ crece como $\ln x$ y $y_2$ no es acotada. Queda $R=I_0(n\pi r/H)$, normalizada para valer $1$ en $r=a$.

**La serie.** Los $b_n$ están acotados. Para $r\le r_0<a$, como $I_0$ crece, el cociente es a lo sumo $I_0(n\pi r_0/H)/I_0(n\pi a/H)$, que por el comportamiento asintótico decae como $e^{-n\pi(a-r_0)/H}$. Entonces la serie y todas sus derivadas convergen uniformemente en $r\le r_0$ (criterio M de Weierstrass, como en el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html)), se deriva término a término y $u$ es armónica.

**El lado.** Como $I_0$ es creciente, $0\le q_n(r)\le1$ en $0\le r\le a$. Si $f$ es continua, suave a trozos y nula en $0$ y en $H$, su extensión impar es continua y $\sum|b_n|<\infty$ ([cap. 4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html)): el criterio M da la convergencia uniforme hasta $r=a$.

Si $f$ solo es suave a trozos, fija $z$. La serie $\sum b_n\operatorname{sen}(n\pi z/H)$ converge al promedio de $f(z^-)$ y $f(z^+)$ ([cap. 4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html)). Además $q_n(r)$ decrece al subir $n$. En efecto, $h(x)=x\,I_0'(x)/I_0(x)$ es el promedio de los exponentes $2j$ con pesos proporcionales a los términos de [(9.7)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#eq:edp09-I0), y $x\,h'(x)$ es la varianza de esos exponentes, que no es negativa; así $h$ crece y

$$
\begin{gathered}\frac{\partial}{\partial n}\ln q_n=\frac{D}{n}\le0,\\D=h(n\pi r/H)\\-\,h(n\pi a/H).\end{gathered}
$$

Una serie convergente multiplicada por factores monótonos en $n$ y entre $0$ y $1$ converge uniformemente en $r$ (criterio de Abel, se enuncia). Por eso se puede pasar al límite $r\to a$ término a término.

∎

Para datos que dependen de $\theta$ aparecen $\cos m\theta$ e $I_m(n\pi r/H)$, por las mismas razones. Que la solución sea única lo da el principio del máximo del [cap. 8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html).

**Ejemplo 9.8** (una banda de calor). Con $a=1$, $H=\pi$, tapas a $0$ y el lado a $\operatorname{sen}z$, la solución es un solo término: $u=\dfrac{I_0(r)}{I_0(1)}\operatorname{sen}z$. En el centro, $u(0,\pi/2)=1/I_0(1)=0{,}789848$.

¿Y si el lado alterna franjas calientes y frías, cada vez más finas? Prueba antes de leer la explicación.

> **Laboratorio interactivo: El cilindro: pon $\operatorname{sen}nz$ en el lado, con las tapas a 0, sube $n$ y mira cuánto penetra**
>
> Radio $1$, altura $\pi$. El mapa es un corte por el eje; la curva muestra la amplitud $I_0(nr)/I_0(n)$ desde el eje hasta el lado. La lectura da el valor en el eje y la profundidad a la que la amplitud cae a la décima parte. Arranca con $n=1$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#09-lab-3

Las franjas finas casi no entran: el promedio de franjas vecinas, calientes y frías, se cancela. Como $I_0(nr)/I_0(n)$ se parece a $e^{-n(1-r)}/\sqrt r$ cuando $n$ es grande, la temperatura de una franja de período $2\pi/n$ se apaga a una distancia del orden de $1/n$ de la pared.

*Diagrama: **Cuánto penetra.** $I_0(nr)/I_0(n)$ para cuatro valores de $n$: cuanto más fina la franja, más pegada a la pared queda.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#09-diagrama-7))

## Laplace en la esfera: los polinomios de Legendre

Ahora una bola de radio $a$ con la temperatura fijada en su superficie. Las coordenadas son las **esféricas** $(r,\theta,\varphi)$ del [cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html), con $\theta$ medido **desde el eje $z$** y $\varphi$ la longitud. Con simetría axial, $u=u(r,\theta)$ y la ecuación es

$$
\begin{gathered}\frac{1}{r^2}\big(r^2u_r\big)_r\\+\frac{1}{r^2\operatorname{sen}\theta}\big(\operatorname{sen}\theta\,u_\theta\big)_\theta=0 .\end{gathered}
$$

Con $u=R(r)\,\Theta(\theta)$ se separa en

$$
\begin{gathered}(r^2R')'=\mu R,\\\frac{(\operatorname{sen}\theta\,\Theta')'}{\operatorname{sen}\theta}=-\mu\,\Theta .\end{gathered}
$$

El cambio $x=\cos\theta$, con $y(x)=\Theta(\theta)$, convierte la segunda en la **ecuación de Legendre** (*Legendre equation*):

$$
\begin{gathered}\big((1-x^2)\,y'\big)'+\mu\,y=0,\\-1<x<1 .\end{gathered}\tag{9.8}
$$

Para $\mu=l(l+1)$ con $l=0,1,2,\dots$ tiene una solución polinómica de grado $l$, el **polinomio de Legendre** (*Legendre polynomial*) $P_l$, normalizado con $P_l(1)=1$: $P_0=1$, $P_1=x$, $P_2=\tfrac12(3x^2-1)$, $P_3=\tfrac12(5x^3-3x)$. Se construyen en [Ecuaciones diferenciales ordinarias](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html).

**Teorema 9.9** (solo valen los polinomios de Legendre). Si $y$ resuelve [(9.8)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#eq:edp09-legendre) y $y$, $y'$ son continuas hasta $x=\pm1$, con $y\not\equiv0$, entonces $\mu=l(l+1)$ y $y=C\,P_l$. Las correspondientes partes radiales acotadas en el centro son $R=r^l$.

**Demostración · [Teorema 9.9](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#edp09-esfera).** Sea $p=1-x^2$. Con $P_l$, que cumple $(pP_l')'+l(l+1)P_l=0$,

$$
\begin{gathered}W=p\,(y'P_l-yP_l'),\\W'=(py')'P_l-(pP_l')'y\\=\big(l(l+1)-\mu\big)\,yP_l .\end{gathered}
$$

Al integrar en $(-1,1)$, la integral de $W'$ vale cero porque $p$ se anula en $\pm1$ y $y,y'$ son continuas. Así $(l(l+1)-\mu)\int_{-1}^1 yP_l=0$ para todo $l$. (Con $y=P_k$ esto demuestra que los $P_l$ son **ortogonales** entre sí.)

Si $\mu$ no es de la forma $l(l+1)$, $y$ es ortogonal a todos los $P_l$. Como $P_0,\dots,P_N$ generan todos los polinomios de grado $\le N$, $y$ es ortogonal a todos los polinomios, y estos aproximan uniformemente a cualquier función continua (teorema de Weierstrass). Luego $\int y^2=0$ y $y=0$. Si $\mu=l(l+1)$, $y$ es ortogonal a todos los $P_k$ con $k\ne l$; restándole su proyección sobre $P_l$ queda ortogonal a todos, así que $y=CP_l$.

**Parte radial.** $(r^2R')'=l(l+1)R$ es de Cauchy-Euler: $R=r^s$ con $s(s+1)=l(l+1)$, o sea $s=l$ o $s=-l-1$. La segunda no está acotada en $r=0$.

∎

Por superposición, con $u(a,\theta)=f(\cos\theta)$,

$$
\begin{gathered}u(r,\theta)=\\\sum_{l=0}^\infty c_l\Big(\frac ra\Big)^lP_l(\cos\theta),\\c_l=\frac{2l+1}{2}\\\times\int_{-1}^1f(x)P_l(x)\,dx .\end{gathered}\tag{9.9}
$$

La fórmula de $c_l$ usa $\int_{-1}^1P_l^2=2/(2l+1)$ ([DLMF, polinomios ortogonales](https://dlmf.nist.gov/18.3)). Como $|P_l(x)|\le1$ en $[-1,1]$, la serie converge uniformemente en $r\le r_0<a$, y cada término es armónico (es un polinomio homogéneo en $x,y,z$; los $c_l$ crecen a lo sumo como $2l+1$, lo que no estorba a la convergencia). El límite uniforme de funciones armónicas es armónico, porque conserva la propiedad del valor medio ([cap. 8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html)), así que $u$ es armónica. Que $u$ tienda al dato cuando $r\to a$ no se demuestra aquí. El término $l=0$ es el promedio de $f$: otra vez el valor medio del [cap. 8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html). Sin simetría axial hacen falta además las funciones de $\varphi$, los **armónicos esféricos** (*spherical harmonics*).

**Observación 9.10** (La galería). **La esfera partida** (entra aquí) es la esfera unidad con el hemisferio norte a $1$ y el sur a $0$.

**Ejemplo 9.11** (la esfera partida). Aquí $f(x)=1$ si $x>0$ y $0$ si $x<0$. Con la identidad $(2l+1)P_l=P'_{l+1}-P'_{l-1}$,

$$
\begin{gathered}c_0=\tfrac12,\\c_l=\tfrac12\big[P_{l-1}(0)-P_{l+1}(0)\big],\\l\ge1.\end{gathered}
$$

Los pares ($l\ge2$) se anulan y

$$
\begin{gathered}u=\tfrac12+\tfrac34rP_1-\tfrac7{16}r^3P_3\\+\tfrac{11}{32}r^5P_5-\tfrac{75}{256}r^7P_7+\cdots\end{gathered}
$$

En el eje, con $\theta=0$ y $r=\tfrac12$, $u=0{,}829180$.

*Diagrama: **La esfera partida, corte por el eje.** El salto del ecuador se reparte por dentro; en el plano ecuatorial la temperatura es $\tfrac12$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#09-diagrama-8))

*Diagrama: **Sumar términos.** En la superficie, las sumas parciales oscilan junto al salto, como en el [cap. 4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html); por dentro el factor $r^l$ apaga los términos altos.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#09-diagrama-9))

> **Laboratorio interactivo: Laplace en la esfera: elige la temperatura del borde con polinomios de Legendre en $\cos\theta$ y mira la solución dentro, término a término**
>
> El mapa es un corte por el eje (arriba el norte). Abajo, la temperatura de la superficie frente a la suma parcial. Elige la esfera partida o mezcla tú los primeros polinomios, sube el número de términos y lee la temperatura en el punto $(r,\theta)$. Arranca en la galería, con $r=\tfrac12$ sobre el eje.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#09-lab-4

## Separación en tres dimensiones: superficies de frontera y sistemas de coordenadas

Los tres ejemplos anteriores tienen algo en común: el borde es una pieza de **superficie coordenada** (*coordinate surface*), donde una coordenada es constante: $x=0$, $r=a$, $z=H$. Por eso la condición de borde cae sobre un solo factor del producto. Para que el método funcione hacen falta dos cosas a la vez:

1. que el borde esté formado por superficies coordenadas, y
2. que la ecuación se separe en esas coordenadas.

En las ondas, el calor y Laplace, la parte del espacio es la **ecuación de Helmholtz** (*Helmholtz equation*), $\Delta u+k^2u=0$ (aquí $k$ es el número de onda; $k=0$ es Laplace). En el espacio $\mathbb R^3$ usual se separa en **11** sistemas de coordenadas ortogonales (L. P. Eisenhart, 1934):

| Sistema | Superficies coordenadas |
|---|---|
| cartesianas | planos |
| cilíndricas circulares | cilindros, semiplanos, planos |
| cilíndricas elípticas | cilindros elípticos e hiperbólicos, planos |
| cilíndricas parabólicas | cilindros parabólicos, planos |
| esféricas | esferas, conos, semiplanos |
| esferoidales alargadas | elipsoides e hiperboloides de revolución, semiplanos |
| esferoidales achatadas | los mismos, achatados |
| parabólicas | paraboloides de revolución, semiplanos |
| cónicas | esferas y conos elípticos |
| paraboloidales | paraboloides elípticos e hiperbólicos |
| elipsoidales | elipsoides e hiperboloides de una y dos hojas |

Las **coordenadas toroidales** (*toroidal coordinates*), buenas para un anillo, no están. Laplace sí admite en ellas la llamada **$R$-separación** (*R-separation*): la solución es un producto de funciones de cada coordenada multiplicado por un factor conocido que no se separa. Helmholtz, con $k\ne0$, no. Y cuando la forma del dominio no se ajusta a ningún sistema, se calcula en la computadora.

## El determinante de Stäckel, las cuádricas confocales y sus formas degeneradas

¿Cómo saber si un sistema de coordenadas separa la ecuación? En coordenadas ortogonales $(q_1,q_2,q_3)$ con **factores de escala** (*scale factors*) $h_i=|\partial\mathbf x/\partial q_i|$, el laplaciano es

$$
\begin{gathered}H=h_1h_2h_3,\\\Delta u=\frac1{H}\sum_{i=1}^3\frac{\partial}{\partial q_i}\Big(\frac{H}{h_i^2}\frac{\partial u}{\partial q_i}\Big).\end{gathered}\tag{9.10}
$$

En 1891 Paul Stäckel halló, para las ecuaciones de la mecánica, una condición con un determinante. Su forma para Helmholtz es la siguiente. Una **matriz de Stäckel** (*Stäckel matrix*) es una matriz $S=[S_{ij}]$ de $3\times3$ en la que la **fila $i$ solo depende de $q_i$**, con $\det S\ne0$. Sea $M_{i1}$ el cofactor (con signo) del elemento de la fila $i$ y la columna $1$.

**Teorema 9.12** (condición de Stäckel, suficiente). Si existen una matriz de Stäckel y funciones $f_i(q_i)>0$ tales que

$$
\begin{gathered}h_i^2=\frac{\det S}{M_{i1}},\\\frac{h_1h_2h_3}{\det S}\\=f_1(q_1)\,f_2(q_2)\,f_3(q_3),\end{gathered}
$$

entonces $\Delta u+k^2u=0$ tiene soluciones $u=X_1(q_1)X_2(q_2)X_3(q_3)$, donde, con constantes $\alpha_1=k^2$, $\alpha_2$, $\alpha_3$,

$$
\begin{gathered}\frac1{f_i}\big(f_iX_i'\big)'\\+\Big(\sum_{j=1}^3\alpha_jS_{ij}\Big)X_i=0 .\end{gathered}
$$

**Demostración · [Teorema 9.12](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#edp09-stackel).** Llama $S_*=\det S$. Con las hipótesis, $H/h_i^2=S_*f_1f_2f_3\cdot M_{i1}/S_*=M_{i1}f_1f_2f_3$. El cofactor $M_{i1}$ se forma quitando la fila $i$, así que **no depende de $q_i$**. Entonces en [(9.10)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#eq:edp09-ortogonales) sale fuera de $\partial_i$ junto con los otros dos $f_j$:

$$
\Delta u=\sum_{i=1}^3\frac{M_{i1}}{S_*}\,\frac1{f_i}\,\frac{\partial}{\partial q_i}\Big(f_i\frac{\partial u}{\partial q_i}\Big).
$$

Con $u=X_1X_2X_3$ y usando las tres ecuaciones ordinarias, cada término es $-\frac{M_{i1}}{S_*}\big(\sum_j\alpha_jS_{ij}\big)u$. Sumando en $i$ e intercambiando las sumas,

$$
\Delta u=-u\sum_j\alpha_j\,\frac{\sum_iS_{ij}M_{i1}}{S_*}.
$$

Por el desarrollo por cofactores, $\sum_iS_{ij}M_{i1}$ vale $S_*$ si $j=1$ y $0$ si no. Queda $\Delta u=-\alpha_1u=-k^2u$.

∎

Las constantes $\alpha_2,\alpha_3$ son las **constantes de separación**. El recíproco también es cierto para la separación usual (Stäckel, H. P. Robertson, Eisenhart); aquí no se demuestra.

**Ejemplo 9.13** (las esféricas, verificadas). Con $q=(r,\theta,\varphi)$ toma

$$
\begin{gathered}S=\\\begin{pmatrix}1&-\dfrac1{r^2}&0\\0&1&-\dfrac1{\operatorname{sen}^2\theta}\\0&0&1\end{pmatrix}.\end{gathered}
$$

Es triangular: $\det S=1$. Los cofactores de la primera columna son $M_{11}=1$, $M_{21}=1/r^2$ y $M_{31}=1/(r^2\operatorname{sen}^2\theta)$. Entonces $h_r=1$, $h_\theta=r$, $h_\varphi=r\operatorname{sen}\theta$, que son los de las esféricas, y $h_rh_\theta h_\varphi=r^2\operatorname{sen}\theta$ se factoriza con $f_1=r^2$, $f_2=\operatorname{sen}\theta$, $f_3=1$. Con $\alpha_2=l(l+1)$ y $\alpha_3=m^2$ salen

$$
\begin{gathered}\frac{(r^2R')'}{r^2}+\kappa_r\,R=0,\\\kappa_r=k^2-\frac{l(l+1)}{r^2},\\\frac{(\operatorname{sen}\theta\,\Theta')'}{\operatorname{sen}\theta}+\kappa_\theta\,\Theta=0,\\\kappa_\theta=l(l+1)-\frac{m^2}{\operatorname{sen}^2\theta},\\\Phi''+m^2\Phi=0 .\end{gathered}
$$

Con $k=0$ y $m=0$ son las ecuaciones de la sección anterior.

### Las cuádricas confocales

Fija tres números $a^2>b^2>c^2>0$ y mira la familia de superficies, con parámetro $\lambda$,

$$
\begin{gathered}\frac{x^2}{a^2-\lambda}+\frac{y^2}{b^2-\lambda}\\+\frac{z^2}{c^2-\lambda}=1 .\end{gathered}\tag{9.11}
$$

Son **cuádricas confocales** (*confocal quadrics*): comparten los focos de sus cortes. Aquí $\lambda$ no es un autovalor, solo el nombre del parámetro.

**Proposición 9.14** (tres superficies ortogonales por cada punto). Por cada punto con $x,y,z$ no nulos pasan exactamente tres de ellas: un elipsoide ($\lambda<c^2$), un hiperboloide de una hoja ($c^2<\lambda<b^2$) y uno de dos hojas ($b^2<\lambda<a^2$). Se cortan en ángulo recto.

**Demostración · [Proposición 9.14](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#edp09-confocales).** Sea $F(\lambda)$ el primer miembro de [(9.11)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#eq:edp09-confocal) menos $1$. Entre sus polos $c^2,b^2,a^2$ la función crece, porque cada sumando tiene derivada positiva. En $(-\infty,c^2)$ va de $-1$ a $+\infty$, y en cada uno de los intervalos $(c^2,b^2)$ y $(b^2,a^2)$ va de $-\infty$ a $+\infty$: hay exactamente una raíz en cada uno. Más allá de $a^2$, $F<0$.

La normal a la superficie $\lambda$ en el punto tiene la dirección $\mathbf n_\lambda=\big(\tfrac x{a^2-\lambda},\tfrac y{b^2-\lambda},\tfrac z{c^2-\lambda}\big)$. Para dos raíces distintas $\lambda,\nu$, usando $\frac{1}{(a^2-\lambda)(a^2-\nu)}=\frac1{\lambda-\nu}\big(\frac1{a^2-\lambda}-\frac1{a^2-\nu}\big)$,

$$
\mathbf n_\lambda\cdot\mathbf n_\nu=\frac{F(\lambda)-F(\nu)}{\lambda-\nu}=0 .
$$

∎

Las tres raíces sirven de coordenadas: son las **elipsoidales** (*ellipsoidal coordinates*). Por ejemplo, con $a^2=9$, $b^2=4$, $c^2=1$, por el punto $(2,1,1)$ pasan las superficies de $\lambda=-1{,}345748$, $2{,}867679$ y $6{,}478069$.

*Diagrama: **Corte $y=0$.** En el plano $xz$ las tres familias dejan elipses e hiperbolas con los mismos focos.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#09-diagrama-10))

Los demás sistemas de la tabla son casos o límites de este, sus **formas degeneradas** (*degenerate forms*). Si $b^2\to c^2$, dos ejes del elipsoide se igualan y es de revolución alargado; si $b^2\to a^2$, achatado: así salen las esferoidales. Si los tres se igualan, los elipsoides se vuelven esferas, y según cómo se tome el límite las otras dos familias son conos y semiplanos (esféricas) o conos elípticos (cónicas). Si un eje se va al infinito quedan cilindros, y con otros límites aparecen paraboloides.

> **Laboratorio interactivo: Sistemas separables: elige cilíndricas, esféricas o elipsoidales y mira sus superficies coordenadas y cómo degeneran**
>
> Gira el dibujo arrastrándolo. En las elipsoidales mueve el punto y el parámetro $b^2$ entre $c^2=1$ y $a^2=9$ para ver las formas degeneradas. La lectura comprueba que las tres normales son perpendiculares.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#09-lab-5

> **En la práctica.** **Dónde se usan estas funciones.** Los armónicos esféricos describen el campo de gravedad y el magnético de la Tierra, la iluminación en gráficos por computadora y los [orbitales atómicos](https://en.wikipedia.org/wiki/Spherical_harmonics). En Python, [`scipy.special`](https://docs.scipy.org/doc/scipy/reference/special.html) trae $J_m$, $I_m$, sus ceros y $P_l$, con versiones **escaladas** como `i0e` (la $I_0$ multiplicada por $e^{-x}$) que no desbordan. Cuando la pieza no es un cilindro ni una esfera (un motor, un edificio, un circuito) se usan **elementos finitos** (*finite elements*), con bibliotecas como [FEniCS](https://fenicsproject.org/) o [deal.II](https://dealii.org/), y las soluciones exactas de este capítulo sirven para comprobar que el programa calcula bien.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Halla las cuatro primeras frecuencias, con $c=1$, del rectángulo $[0,\pi]\times[0,\pi/2]$.

**Pista.** $\lambda_{mn}=m^2+(2n)^2$.

**Solución.** $\omega=\sqrt{m^2+4n^2}$: $(1,1)$, $\sqrt5=2{,}236068$; $(2,1)$, $\sqrt8=2{,}828427$; $(3,1)$, $\sqrt{13}=3{,}605551$; $(1,2)$, $\sqrt{17}=4{,}123106$. La siguiente, $\sqrt{20}=4{,}472136$, es doble, $(4,1)$ y $(2,2)$, aunque el rectángulo no es un cuadrado.

**Ejercicio 9.2** ★☆☆. Un parche circular de radio $0{,}2$ m tiene $c=100$ m/s. Halla en hercios las frecuencias de $(0,1)$ y $(1,1)$.

**Pista.** $f=\omega/2\pi=c\,j_{m,k}/(2\pi a)$.

**Solución.** $f_{01}=100\cdot2{,}404826/(2\pi\cdot0{,}2)=191{,}37$ Hz y $f_{11}=191{,}37\cdot1{,}593341=304{,}92$ Hz.

**Ejercicio 9.3** ★★☆. En $[0,\pi]^2$ con $c=1$, ¿cuántos modos independientes tienen $\omega=\sqrt{65}$?

**Pista.** Escribe $65$ como suma de dos cuadrados positivos de todas las formas.

**Solución.** $65=1+64=16+49$, y contando el orden: $(1,8)$, $(8,1)$, $(4,7)$, $(7,4)$. Cuatro.

**Ejercicio 9.4** ★★☆. Cilindro de radio $1$ y altura $1$: lado y tapa inferior a $0$, tapa superior a $1$. Escribe la solución y calcula el valor en el centro, $z=\tfrac12$.

**Pista.** Usa $J_0(j_{0,k}r)$ y $\operatorname{senh}(j_{0,k}z)$. Necesitas $\int_0^1J_0(jr)\,r\,dr=J_1(j)/j$.

**Solución.** Los coeficientes de $1$ son, por [(9.6)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html#eq:edp09-peso), $\dfrac{2}{J_1(j_k)^2}\cdot\dfrac{J_1(j_k)}{j_k}=\dfrac{2}{j_kJ_1(j_k)}$, con $j_k=j_{0,k}$. Así

$$
\begin{gathered}u=\sum_{k\ge1}\frac{2}{j_kJ_1(j_k)}\\\times\frac{\operatorname{senh}j_kz}{\operatorname{senh}j_k}\,J_0(j_kr).\end{gathered}
$$

En $r=0$, $z=\tfrac12$, $u=0{,}383913$.

**Ejercicio 9.5** ★★☆. Resuelve Laplace en la bola unidad con $u=\cos^2\theta$ en la superficie.

**Pista.** Escribe $x^2$ con $P_0$ y $P_2$.

**Solución.** $x^2=\tfrac13P_0+\tfrac23P_2$, así que $u=\tfrac13+\tfrac23r^2P_2(\cos\theta)$. En el centro vale $\tfrac13$, el promedio de $\cos^2\theta$ sobre la esfera.

**Ejercicio 9.6** ★★★. Demuestra que en la esfera partida $u(r,\theta)+u(r,\pi-\theta)=1$, y deduce la temperatura del plano ecuatorial.

**Pista.** $P_l(-x)=(-1)^lP_l(x)$.

**Solución.** Al cambiar $\theta$ por $\pi-\theta$, $x=\cos\theta$ cambia de signo y $P_l$ se multiplica por $(-1)^l$. En la suma $u(r,\theta)+u(r,\pi-\theta)$ se duplican los términos pares y se cancelan los impares. El único par no nulo es $c_0=\tfrac12$, así que la suma vale $1$. En $\theta=\pi/2$ los dos sumandos son iguales: $u=\tfrac12$.

**Ejercicio 9.7** ★★★. Las cilíndricas parabólicas son $x=(\sigma^2-\tau^2)/2$, $y=\sigma\tau$, $z$, con $h_\sigma^2=h_\tau^2=\sigma^2+\tau^2$ y $h_z=1$. Halla una matriz de Stäckel y las tres ecuaciones separadas.

**Pista.** Separa primero $z$ y luego mira qué queda en $\sigma$ y $\tau$.

**Solución.** Sirve

$$
S=\begin{pmatrix}\sigma^2&-1&-\sigma^2\\\tau^2&1&-\tau^2\\0&0&1\end{pmatrix}.
$$

$\det S=\sigma^2+\tau^2$, con $M_{11}=M_{21}=1$ y $M_{31}=\sigma^2+\tau^2$, así que $h_i^2=\det S/M_{i1}$ da los valores pedidos y $h_\sigma h_\tau h_z/\det S=1$. Con $\alpha=(k^2,\beta,\gamma)$: $X''+\big((k^2-\gamma)\sigma^2-\beta\big)X=0$, $Y''+\big((k^2-\gamma)\tau^2+\beta\big)Y=0$, $Z''+\gamma Z=0$.

**Ejercicio 9.8** ★★★. Demuestra que en el disco, con $f$ radial y $g=0$, solo se excitan los modos con $m=0$, y escribe la solución.

**Pista.** Integra primero en $\theta$.

**Solución.** El coeficiente de un modo con $m\ge1$ lleva $\int_0^{2\pi}\cos m\theta\,d\theta=0$ (o la del seno). Quedan los de $m=0$:

$$
\begin{gathered}u=\sum_kA_k\cos\Big(\frac{c\,j_{0,k}t}{a}\Big)\\\times J_0\Big(\frac{j_{0,k}r}a\Big),\\A_k=\frac{2\int_0^af\,J_0(j_{0,k}r/a)\,r\,dr}{a^2J_1(j_{0,k})^2}.\end{gathered}
$$

## Con la IA

### Prompt para la IA: Ponme una geometría y yo elijo

```
Descríbeme un problema de calor, ondas o Laplace en una región (rectángulo, disco, lata, bola o anillo) con sus condiciones de frontera. Yo diré qué coordenadas usar, qué ecuaciones ordinarias salen y qué soluciones descarto en cada una y por qué. Corrige el primer paso mal justificado sin darme el resultado completo.
```

### Prompt para la IA: Cuenta mis líneas nodales

```
Dime un modo (m, k) del tambor o una mezcla de modos de la membrana cuadrada. Antes de que me lo digas, yo describiré sus líneas nodales y su frecuencia. Después compara y explícame dónde me equivoqué.
```

## La idea clave

El método es el mismo en todas partes: separar, resolver problemas de autovalores y sumar. Lo que cambia es la geometría. **Cada geometría tiene sus coordenadas y sus funciones especiales: Fourier en el rectángulo, Bessel en el círculo, Legendre en la esfera.** En cada caso, una condición (borde, periodicidad o estar acotada en el centro o en los polos) elige las soluciones permitidas, y la ortogonalidad entrega los coeficientes. El [cap. 10](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html) explica por qué esto funciona siempre.

## Pruébate

### Pruébate

- **¿Por qué las notas de un tambor son los autovalores de su forma?**
  Respuesta: Un modo cumple $-\Delta\varphi=\lambda\varphi$ y vibra con $\omega=c\sqrt\lambda$.
- **¿Qué líneas quietas tiene el modo $(m,k)$ del disco?**
  Respuesta: $m$ diámetros y $k-1$ circunferencias interiores.
- **¿Por qué se descarta la segunda solución de Bessel en el disco?**
  Respuesta: No está acotada en el centro.
- **En el cilindro, ¿cuándo aparece $I_0$ y cuándo $J_0$?**
  Respuesta: $I_0$ si el dato está en el lado; $J_0$ si está en una tapa.
- **¿Qué polinomios aparecen en la esfera con simetría axial?**
  Respuesta: Los de Legendre en $\cos\theta$, con $r^l$.
- **¿Qué hace falta para separar variables en una región?**
  Respuesta: Que el borde sea de superficies coordenadas y que la ecuación se separe en ellas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Se puede oír la forma de un tambor, es decir, dos formas distintas pueden tener las mismas frecuencias?
   Pista: busca «Kac, Gordon, Webb, Wolpert isospectral drums».
2. ¿Por qué un timbal de orquesta suena con una altura reconocible si su membrana es circular?
   Pista: busca «timpani air loading overtones».
3. ¿Qué son los ceros de los armónicos esféricos y cómo se dibujan sus líneas nodales sobre la esfera?
   Pista: busca «zonal sectoral tesseral harmonics».
4. ¿Quién dedujo la ecuación de las placas para explicar las figuras de Chladni, y cómo llegó a ella?
   Pista: busca «Sophie Germain vibrating plates».

## Para saber más

### Para saber más

- [Vibrations of a circular membrane](https://en.wikipedia.org/wiki/Vibrations_of_a_circular_membrane) · los modos del tambor con animaciones, en inglés
- [DLMF, capítulo 10](https://dlmf.nist.gov/10) · funciones de Bessel, en inglés
- [DLMF, capítulo 14](https://dlmf.nist.gov/14) · funciones de Legendre, en inglés
- [Spherical harmonics](https://en.wikipedia.org/wiki/Spherical_harmonics) · el caso sin simetría axial, en inglés
- [Ellipsoidal coordinates](https://en.wikipedia.org/wiki/Ellipsoidal_coordinates) · las cuádricas confocales como coordenadas, en inglés
- [Helmholtz equation](https://en.wikipedia.org/wiki/Helmholtz_equation) · la ecuación y su separación, en inglés
- [Ernst Chladni](https://en.wikipedia.org/wiki/Ernst_Chladni) · quién fue y sus figuras de arena sobre placas, en inglés
- [Linear partial differential equations (MIT OpenCourseWare)](https://ocw.mit.edu/courses/18-303-linear-partial-differential-equations-fall-2006/) · curso con notas sobre separación de variables, en inglés
