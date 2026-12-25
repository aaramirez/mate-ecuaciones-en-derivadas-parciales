---
titulo: "La ecuación de Laplace en el rectángulo y en el disco"
curso: "Ecuaciones en derivadas parciales"
posicion: "Capítulo 05 de 13"
url: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La ecuación de Laplace en el rectángulo y en el disco

*Una placa cuadrada tiene un lado metido en agua hirviendo y los otros tres en hielo. Cuando ya nada cambia, cada punto del interior tiene su temperatura, y todas las decide el borde. Este capítulo las calcula separando variables en cartesianas y en polares, y en el disco llega a una fórmula que escribe la solución con una sola integral.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html.

El material de Matemática está en proceso de curado: puede tener errores.

Toma una placa cuadrada de metal, delgada y aislada por las dos caras. Mete un lado entero en agua hirviendo y los otros tres en agua con hielo, y espera. Al principio las temperaturas cambian; al cabo de un rato dejan de hacerlo, y queda un dibujo fijo de calor y frío. Ese dibujo es la solución de la **ecuación de Laplace** (*Laplace equation*), $\Delta u=u_{xx}+u_{yy}=0$, con los valores del borde dados: un **problema de Dirichlet** (*Dirichlet problem*). Lo dedujimos como temperatura de equilibrio en el [cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html). Ahora toca resolverlo.

La escala del capítulo es $0$ para el hielo y $1$ para el agua hirviendo. Como la ecuación es lineal y las constantes la cumplen, basta multiplicar por $100$ para volver a grados.

## Laplace en un rectángulo: un lado a la vez y superposición

**Observación 5.1** (La galería). **La placa** (entra aquí; vuelve en el [cap. 8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html)): el cuadrado $[0,\pi]^2$ con el lado de arriba a $1$ y los otros tres a $0$. **El disco** (entra aquí; vuelve en el cap. 8 con caminantes al azar): el disco de radio $1$ con la mitad de arriba de su circunferencia a $1$ y la de abajo a $0$. Los colores son los del curso, explicados en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html): frío azul, caliente rojo.

*Diagrama: **Los dos problemas.** Se conoce la temperatura en todo el borde y se busca la de dentro. Antes de resolver nada, piensa qué marcaría un termómetro puesto en cada centro.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#05-diagrama-1))

Haz tu apuesta ahora, antes de leer las cuentas.

> **Laboratorio interactivo: Adivina el centro: elige los datos del borde en la placa o en el disco y apuesta la temperatura del centro**
>
> Elige la figura y el dato de borde. El dibujo solo muestra el borde. Escribe tu apuesta con el deslizador y pulsa «Apostar y ver»: aparecen la temperatura del centro, el mapa completo y la comparación con el promedio del borde. Prueba varios datos en las dos figuras y busca una regla. ¿Vale igual en las dos?
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#05-lab-1

### Cuatro problemas fáciles en lugar de uno difícil

En el rectángulo $0<x<a$, $0<y<b$, el dato general son cuatro funciones: $f_1(x)$ abajo, $f_2(x)$ arriba, $g_1(y)$ a la izquierda y $g_2(y)$ a la derecha. Separar variables pide condiciones **homogéneas** (iguales a cero) en una dirección, y aquí no hay ninguna. Se arregla partiendo el problema.

**Proposición 5.2** (un lado a la vez). Si $u_1,\dots,u_4$ son **armónicas** (*harmonic functions*: cumplen $\Delta u=0$) en el rectángulo y cada $u_i$ toma el dato en un lado y $0$ en los otros tres, entonces $u=u_1+u_2+u_3+u_4$ es armónica y toma los cuatro datos.

**Demostración · [Proposición 5.2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#edp05-lados).** El laplaciano es lineal, así que $\Delta u=\sum\Delta u_i=0$. En cada lado, tres de los sumandos valen $0$ y el cuarto vale el dato de ese lado.

∎

*Diagrama: **La suma.** Cada sumando tiene un solo lado encendido. El borde de la suma es la suma de los bordes.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#05-diagrama-2))

> **Laboratorio interactivo: Un lado a la vez: mira las cuatro soluciones parciales y súmalas**
>
> Elige la forma del dato de cada lado y su amplitud (negativa es fría). Arriba aparecen las cuatro soluciones parciales y abajo su suma, con la misma escala de color. Mueve el punto de la placa completa: la lectura muestra las cuatro contribuciones en ese punto. Deja un lado solo y fíjate en cuánto llega al lado opuesto.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#05-lab-2

### Resolver un lado

Tomemos el lado de arriba: $u(0,y)=u(a,y)=0$, $u(x,0)=0$ y $u(x,b)=f(x)$. Buscamos soluciones producto $u=X(x)Y(y)$. Sustituyendo, $X''Y+XY''=0$, y donde $XY\ne0$,

$$
\frac{X''}{X}=-\frac{Y''}{Y}=-\lambda .
$$

El primer miembro solo depende de $x$ y el segundo solo de $y$: los dos son una constante, $-\lambda$. Quedan dos ecuaciones ordinarias, $X''+\lambda X=0$ con $X(0)=X(a)=0$, y $Y''-\lambda Y=0$ con $Y(0)=0$.

El problema en $x$ es el problema de autovalores (*eigenvalues*) del [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html): solo tiene soluciones no nulas si

$$
\begin{gathered}\lambda_n=\Big(\frac{n\pi}{a}\Big)^2,\quad n=1,2,\dots\\X_n=\operatorname{sen}\frac{n\pi x}{a}\end{gathered}
$$

Con ese $\lambda_n$, la ecuación en $y$ tiene soluciones exponenciales, y la que se anula en $y=0$ es el seno hiperbólico, $Y_n=\operatorname{senh}(n\pi y/a)$. Recuerda que $\operatorname{senh}s=(e^s-e^{-s})/2$: se anula solo en $s=0$ y luego crece. Superponiendo y ajustando el lado de arriba,

$$
\begin{gathered}u(x,y)=\sum_{n=1}^\infty b_n\,Y_n(y)\\{}\times\operatorname{sen}\frac{n\pi x}{a},\\Y_n(y)=\frac{\operatorname{senh}(n\pi y/a)}{\operatorname{senh}(n\pi b/a)},\\b_n=\frac2a\int_0^af(x)\operatorname{sen}\frac{n\pi x}{a}\,dx .\end{gathered}\tag{5.1}
$$

Los $b_n$ son los coeficientes de la serie de senos de $f$ (cómo se calculan y cuándo la serie devuelve $f$, en el [cap. 4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html)).

*Diagrama: **El procedimiento.** Partir por lados, separar, resolver primero la dirección que tiene los ceros, superponer y ajustar el lado que queda. Para los otros lados se gira el rectángulo.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#05-diagrama-3))

**Teorema 5.3** (la solución con un lado encendido). Sea $f$ acotada e integrable en $[0,a]$. La serie [(5.1)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#eq:edp05-rect) define una función con derivadas de todos los órdenes, armónica en el rectángulo abierto, que vale $0$ en los lados $x=0$, $x=a$ e $y=0$. Si además $f$ es continua, suave a trozos y $f(0)=f(a)=0$, entonces $u$ es continua en el rectángulo cerrado y $u(x,b)=f(x)$.

**Demostración · [Teorema 5.3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#edp05-rect-teo).** *Idea:* lejos del lado encendido, los términos decaen exponencialmente. Con $k=n\pi/a$,

$$
\begin{gathered}\frac{\operatorname{senh}ky}{\operatorname{senh}kb}\\=e^{-k(b-y)}\,\frac{1-e^{-2ky}}{1-e^{-2kb}}\\\le C\,e^{-k(b-y)},\\C=\frac{1}{1-e^{-2\pi b/a}} .\end{gathered}\tag{5.2}
$$

Además $|b_n|\le 2M$ si $|f|\le M$. Sea $0<\delta<b$. En $0\le y\le b-\delta$, el término $n$ está acotado por $2MC\,e^{-n\pi\delta/a}$, y cada derivada de orden $m$ añade a lo sumo un factor proporcional a $n^m$ (para las derivadas en $y$ aparece un coseno hiperbólico, que cumple una cota igual). Como $\sum n^me^{-n\pi\delta/a}$ converge, el [criterio de Weierstrass](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html) da convergencia uniforme de la serie y de sus derivadas, y se puede [derivar término a término](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html). Cada término es armónico, luego la suma también. Los tres lados a cero salen de que cada término se anula allí y la convergencia es uniforme.

Si $f$ es continua, suave a trozos y se anula en los extremos, su extensión impar es continua y el [cap. 4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html) da $\sum|b_n|<\infty$. El cociente [(5.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#eq:edp05-cociente) no pasa de $1$ para $0\le y\le b$, así que la serie converge uniformemente en el rectángulo cerrado: $u$ es continua hasta el borde, y en $y=b$ es la serie de senos de $f$, que vale $f$.

∎

La cota [(5.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#eq:edp05-cociente) es también la forma de **calcular** sin problemas: $\operatorname{senh}(n\pi)$ se sale del rango de la máquina cuando $n$ pasa de unos $226$, pero el cociente escrito con exponenciales negativas nunca desborda. Los laboratorios lo hacen así.

*Diagrama: **Hasta dónde llega cada frecuencia.** El factor $\operatorname{senh}(ny)/\operatorname{senh}(n\pi)$ vale $1$ en el lado encendido y se apaga al alejarse, tanto más deprisa cuanto mayor es $n$. Los detalles finos del borde no penetran.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#05-diagrama-4))

### La placa de la galería

Con $a=b=\pi$ y $f=1$ los coeficientes son $b_n=4/(\pi n)$ para $n$ impar y $0$ para $n$ par:

$$
\begin{gathered}u(x,y)={}\\\frac4\pi\sum_{n\ \text{impar}}\frac{\operatorname{senh}ny}{n\,\operatorname{senh}n\pi}\,\operatorname{sen}nx .\end{gathered}\tag{5.3}
$$

El dato salta en las dos esquinas de arriba, así que aquí no se aplica la segunda parte del teorema: la solución no es continua en esas esquinas. Cerca de ellas la temperatura pasa por todos los valores entre $0$ y $1$, según el ángulo por el que te acerques.

> **Laboratorio interactivo: Una placa en equilibrio: fija la temperatura de cada lado del rectángulo y mira el mapa y las isotermas**
>
> Arranca en la placa de la galería con la serie hasta $n=29$. Baja a un solo término, $n=1$: el centro pasa de $0{,}250000$ a $0{,}253716$. Cambia el alto del rectángulo y los datos de los otros lados, y arrastra el termómetro. Con pocos términos, mira el lado encendido: allí la suma parcial oscila.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#05-lab-3

*Diagrama: **La placa resuelta.** Las isotermas salen de las dos esquinas donde el dato salta y se abren hacia abajo. La mitad de arriba concentra casi todo el calor.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#05-diagrama-5))

En el centro, la serie con un término da $0{,}253716$ y con muchos, $0{,}250000$. No es casualidad.

**Proposición 5.4** (el centro de la placa). La solución [(5.3)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#eq:edp05-placa) cumple $u(\pi/2,\pi/2)=\tfrac14$.

**Demostración · [Proposición 5.4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#edp05-centro).** *Idea:* girar la placa cuatro veces y sumar. Para evitar las esquinas, sea $f_\delta$ continua: $1$ en $[\delta,\pi-\delta]$ y lineal hasta $0$ en los extremos. Su solución $u_\delta$ es continua en el cuadrado cerrado ([Teorema 5.3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#edp05-rect-teo)). La suma $s$ de $u_\delta$ y sus tres giros es armónica, y en el borde vale entre $0$ y $1$, con $s=1$ salvo a distancia menor que $\delta$ de una esquina. Por simetría, $s(c)=4u_\delta(c)$ en el centro $c$.

Sea $w=1-s$. Tomemos $R=\pi\sqrt2$, la diagonal, y la función $\beta(p)=\sum_{i=1}^4\ln(R/|p-c_i|)\,/\ln(R/\delta)$, con $c_i$ las esquinas. Es armónica dentro, no negativa, y vale al menos $1$ a distancia menor que $\delta$ de una esquina. Por tanto $0\le w\le\beta$ en el borde, salvo en las propias esquinas, donde $\beta$ tiende a infinito. El principio del máximo ([cap. 8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html)), aplicado al cuadrado menos cuatro discos diminutos en las esquinas, da $0\le w\le\beta$ dentro. En el centro, cada distancia es $R/2$ y $\beta(c)=4\ln2/\ln(R/\delta)$, que tiende a $0$ con $\delta$. Así $4u_\delta(c)\to1$. Por otro lado, los coeficientes de $f_\delta$ tienden a los de $1$, y en el centro los términos decaen como $e^{-n\pi/2}$, de modo que $u_\delta(c)\to u(c)$. Luego $4u(c)=1$.

∎

El mismo argumento dice que, con una temperatura **constante** en cada lado del cuadrado, el centro está a la media de las cuatro. Con lados no constantes ya no: si arriba hay $\operatorname{sen}x$ y el resto está a $0$, el centro marca $\operatorname{senh}(\pi/2)/\operatorname{senh}\pi\approx0{,}199268$, y el promedio del borde es $1/(2\pi)\approx0{,}159155$.

> **Imagínalo así.** Una tela elástica clavada en un marco cuyo borde sube y baja. Sin peso encima, la tela se acomoda sola, sin bultos ni hoyos propios: toda su forma viene del marco. Si el marco tiene un solo tramo levantado, lejos de él la tela apenas se entera, y los dientes pequeños del borde se borran a un dedo de distancia.

### Comprobar con relajación

Hay otra manera de resolver, sin series. En una malla de paso $h$, la ecuación $u_{xx}+u_{yy}=0$ se aproxima por

$$
\begin{aligned}u_{i,j}=\tfrac14\big(&u_{i-1,j}+u_{i+1,j}\\&+u_{i,j-1}+u_{i,j+1}\big).\end{aligned}
$$

La **relajación de Jacobi** (*Jacobi relaxation*) parte de cualquier cosa dentro y repite: reemplaza cada punto interior por el promedio de sus cuatro vecinos, todos a la vez, hasta que nada cambia.

### Práctica (en la terminal): Laplace en la placa: relajación de Jacobi contra la serie

En la carpeta `edp` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html), con el entorno activado:

```
# Windows
cd $HOME\edp
.venv\Scripts\activate

# macOS y Linux
cd ~/edp
source .venv/bin/activate
```

1. Guarda este programa como `jacobi.py`.

```
"""Laplace en el cuadrado [0,pi]^2 con el lado de arriba a 1: relajación de Jacobi contra la serie."""
import sys

import matplotlib.pyplot as plt
import numpy as np

sys.stdout.reconfigure(encoding="utf-8")
N = 40
x = np.linspace(0, np.pi, N + 1)
X, Y = np.meshgrid(x, x)

serie = np.zeros_like(X)
for n in range(1, 400, 2):
    # senh(ny)/senh(nπ) escrito con exponenciales: no desborda
    cociente = np.exp(n * (Y - np.pi)) * (1 - np.exp(-2 * n * Y)) / (1 - np.exp(-2 * n * np.pi))
    serie += 4 / (np.pi * n) * cociente * np.sin(n * X)

u = np.zeros_like(X)
u[-1, 1:-1] = 1
for vuelta in range(1, 20001):
    nuevo = u.copy()
    nuevo[1:-1, 1:-1] = (u[1:-1, :-2] + u[1:-1, 2:] + u[:-2, 1:-1] + u[2:, 1:-1]) / 4
    cambio = np.abs(nuevo - u).max()
    u = nuevo
    if vuelta in (10, 100, 1000) or cambio < 1e-7:
        error = np.abs(u - serie)[1:-1, 1:-1].max()
        print(f"vuelta {vuelta:5d}: centro = {u[20, 20]:.6f}, u(π/2, 3π/4) = {u[30, 20]:.6f}, "
              f"máxima diferencia con la serie = {error:.4f}")
    if cambio < 1e-7:
        break
print(f"serie:        centro = {serie[20, 20]:.6f}, u(π/2, 3π/4) = {serie[30, 20]:.6f}")

fig, ejes = plt.subplots(1, 2, figsize=(10, 4))
for eje, z, nombre in zip(ejes, (u, serie), ("Jacobi", "serie")):
    mapa = eje.contourf(X, Y, np.clip(z, 0, 1), levels=np.linspace(0, 1, 11), cmap="coolwarm")
    eje.set_title(nombre)
    eje.set_aspect("equal")
fig.colorbar(mapa, ax=ejes)
plt.savefig("jacobi.png", dpi=120)
plt.show()
```

2. Ejecútalo.

```
python jacobi.py
```

En esta máquina imprimió esto y guardó `jacobi.png`:

```
vuelta    10: centro = 0.000000, u(π/2, 3π/4) = 0.000001, máxima diferencia con la serie = 0.7277
vuelta   100: centro = 0.004642, u(π/2, 3π/4) = 0.157840, máxima diferencia con la serie = 0.3830
vuelta  1000: centro = 0.231530, u(π/2, 3π/4) = 0.527130, máxima diferencia con la serie = 0.0185
vuelta  3056: centro = 0.249968, u(π/2, 3π/4) = 0.540309, máxima diferencia con la serie = 0.0072
serie:        centro = 0.250000, u(π/2, 3π/4) = 0.540529
```

3. Cambia `N` a $80$ (y los índices `20` y `30` por `40` y `60`) y compara las vueltas necesarias.

**Qué observar:** la relajación y la serie dan el mismo dibujo, y lo único que hace la relajación es reemplazar cada punto por el promedio de sus vecinos. La diferencia que queda al final es de la malla, no de las vueltas, y es mayor junto a las esquinas donde el dato salta. Jacobi es lento: su velocidad y sus mejoras se estudian en [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

## Laplace en un disco: coordenadas polares y la condición de periodicidad

En el disco $r<a$ el borde es una sola curva, $r=a$, y las coordenadas que la siguen son las polares. El laplaciano (deducido en el [cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html)) da

$$
\begin{gathered}u_{rr}+\frac1ru_r+\frac1{r^2}u_{\theta\theta}=0,\\u(a,\theta)=f(\theta).\end{gathered}\tag{5.4}
$$

Aquí $f$ tiene período $2\pi$. No hay ningún lado con ceros. Lo que hay son dos condiciones que no vienen escritas en el enunciado, sino en la geometría: al dar una vuelta completa se llega al mismo punto, así que $u$ y $u_\theta$ son **periódicas** en $\theta$; y en el centro, que es un punto como cualquier otro, $u$ es **acotada**.

Con $u=R(r)\,\Theta(\theta)$ y multiplicando por $r^2/(R\Theta)$,

$$
\frac{r^2R''+rR'}{R}=-\frac{\Theta''}{\Theta}=\lambda .
$$

**Proposición 5.5** (los autovalores del círculo). El problema $\Theta''+\lambda\Theta=0$ con período $2\pi$ tiene soluciones no nulas exactamente si $\lambda=n^2$ con $n=0,1,2,\dots$: la constante para $n=0$, y $\cos n\theta$, $\operatorname{sen}n\theta$ para $n\ge1$.

**Demostración · [Proposición 5.5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#edp05-periodo).** Imponemos $\Theta(-\pi)=\Theta(\pi)$ y $\Theta'(-\pi)=\Theta'(\pi)$. Si $\lambda=-k^2<0$, $\Theta=Ae^{k\theta}+Be^{-k\theta}$. La primera condición da $(A-B)\operatorname{senh}k\pi=0$ y la segunda $(A+B)\operatorname{senh}k\pi=0$: $A=B=0$. Si $\lambda=0$, $\Theta=A+B\theta$ y la periodicidad obliga a $B=0$. Si $\lambda=k^2>0$, $\Theta=A\cos k\theta+B\operatorname{sen}k\theta$; las condiciones dan $B\operatorname{sen}k\pi=0$ y $A\operatorname{sen}k\pi=0$. Solo hay solución no nula si $\operatorname{sen}k\pi=0$, o sea $k$ entero.

∎

La ecuación radial, $r^2R''+rR'-n^2R=0$, es de **Cauchy-Euler** ([Ecuaciones diferenciales ordinarias](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html)). Probando $R=r^m$ sale $m^2=n^2$:

$$
\begin{aligned}
n=0:&\quad R=C+D\ln r,\\
n\ge1:&\quad R=C\,r^n+D\,r^{-n}.
\end{aligned}
$$

Aquí trabaja la acotación. Cuando $r\to0$, $\ln r$ y $r^{-n}$ crecen sin límite, así que una solución acotada obliga a $D=0$. No se descartan «porque sí»: en un anillo $0<\rho<r<a$, que no contiene el centro, las dos se quedan (ejercicio 7).

*Diagrama: **Las soluciones radiales.** Junto al centro, $r^n$ se queda pequeña y $\ln r$ y $r^{-n}$ se disparan.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#05-diagrama-6))

Superponiendo lo que sobrevive y ajustando el borde,

$$
\begin{gathered}u(r,\theta)=a_0+\sum_{n=1}^\infty\Big(\frac ra\Big)^n\\{}\times\big(a_n\cos n\theta+b_n\operatorname{sen}n\theta\big),\end{gathered}\tag{5.5}
$$

donde, como en todo el curso, $a_0$ es el **promedio** de $f$, y $a_n$, $b_n$ son $\tfrac1\pi\int_{-\pi}^\pi f\cos n\theta\,d\theta$ y $\tfrac1\pi\int_{-\pi}^\pi f\operatorname{sen}n\theta\,d\theta$.

**Teorema 5.6** (la serie del disco). Si $f$ es integrable y $|f|\le M$, la serie [(5.5)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#eq:edp05-disco) converge, junto con todas sus derivadas, uniformemente en cada disco $r\le\rho<a$, y su suma es armónica en $r<a$.

**Demostración · [Teorema 5.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#edp05-disco-teo).** Se tiene $|a_n|,|b_n|\le2M$. Cada término es la parte real o imaginaria de un múltiplo de $(x+iy)^n/a^n$, así que es un polinomio armónico en $x,y$, sin problemas en el centro. Sus derivadas de orden $m$ en $r\le\rho$ están acotadas por una constante por $n^m(\rho/a)^{n-m}$, y la serie $\sum n^m(\rho/a)^n$ converge. Con el criterio de Weierstrass se deriva término a término, y la suma hereda $\Delta u=0$.

∎

Separar variables encontró **una** solución. ¿Podría haber otra que no sea suma de productos? En el disco se responde sin más herramientas.

**Proposición 5.7** (en el disco no hay otra). Sea $f$ continua. Si $u$ es armónica en $r<a$ y continua hasta el borde, con $u=f$ en $r=a$, entonces $u$ es la suma de la serie [(5.5)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#eq:edp05-disco).

**Demostración · [Proposición 5.7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#edp05-unica).** Para cada $r<a$, $u(r,\cdot)$ es suave y periódica, así que es la suma de su serie de Fourier en $\theta$ ([cap. 4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html)). Miremos un coeficiente, $A_n(r)=\frac1\pi\int_{-\pi}^\pi u(r,\theta)\cos n\theta\,d\theta$. Derivando dentro de la integral y usando [(5.4)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#eq:edp05-polar), $r^2A_n''+rA_n'=-\frac1\pi\int u_{\theta\theta}\cos n\theta\,d\theta$. Integrando dos veces por partes (los términos de borde se cancelan por periodicidad), el segundo miembro es $n^2A_n$. Luego $A_n=C\,r^n+D\,r^{-n}$, o $C+D\ln r$ si $n=0$, y como $u$ es acotada, $D=0$. Por continuidad en $r=a$, $Ca^n$ es el coeficiente de $f$. Lo mismo vale con el seno y, para $n=0$, con el promedio. Todos los coeficientes coinciden con los de la serie.

∎

### El disco de la galería

Con $f=1$ arriba ($0<\theta<\pi$) y $0$ abajo, $a_0=\tfrac12$, $a_n=0$ y $b_n=2/(\pi n)$ para $n$ impar. La serie se puede sumar.

**Proposición 5.8** (el disco partido, en forma cerrada). En $r<1$,

$$
\begin{gathered}u=\frac12\\{}+\frac2\pi\sum_{n\ \text{impar}}\frac{r^n\operatorname{sen}n\theta}{n}\\{}=\frac12+\frac1\pi\arctan\frac{2y}{1-r^2}.\end{gathered}\tag{5.6}
$$

**Demostración · [Proposición 5.8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#edp05-arctan).** Sea $z=re^{i\theta}$. De la serie del logaritmo, $\sum_{n\ \text{impar}}z^n/n=\tfrac12\ln\frac{1+z}{1-z}$. La parte imaginaria de un logaritmo es el argumento, así que la suma de $r^n\operatorname{sen}n\theta/n$ es la mitad del argumento de $\frac{1+z}{1-z}$. Multiplicando por el conjugado del denominador,

$$
\frac{1+z}{1-z}=\frac{1-r^2+2ir\operatorname{sen}\theta}{|1-z|^2}.
$$

La parte real es positiva, luego el argumento es $\arctan\big(2y/(1-r^2)\big)$, con $y=r\operatorname{sen}\theta$.

∎

Por ejemplo, $u(0,\tfrac12)=\tfrac12+\tfrac1\pi\arctan\tfrac43=0{,}795167$. Y la fórmula dibuja las isotermas: $u$ constante equivale a $2y/(1-r^2)$ constante, que son arcos de circunferencia de un extremo del diámetro al otro.

*Diagrama: **El disco resuelto.** El diámetro horizontal está a $\tfrac12$ y las demás isotermas son arcos que salen de los dos puntos donde el dato salta.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#05-diagrama-7))

## La fórmula integral de Poisson

La serie [(5.5)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#eq:edp05-disco) esconde algo mejor. Escribamos los coeficientes como integrales del dato, con $\varphi$ de variable de integración, y usemos $\cos n\theta\cos n\varphi+\operatorname{sen}n\theta\operatorname{sen}n\varphi=\cos n(\theta-\varphi)$:

$$
\begin{gathered}u(r,\theta)=\frac1{2\pi}\int_{-\pi}^{\pi}f(\varphi)\\\Big[1+2\sum_{n=1}^\infty\Big(\frac ra\Big)^n\cos n(\theta-\varphi)\Big]d\varphi .\end{gathered}
$$

El intercambio de suma e integral es legítimo porque, con $r<a$ fijo, la serie converge uniformemente en $\varphi$. Y el corchete es una serie geométrica.

**Teorema 5.9** (fórmula de Poisson). Para $r<a$, la solución [(5.5)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#eq:edp05-disco) es

$$
\begin{gathered}
u(r,\theta)\\{}=\int_{-\pi}^{\pi}\!P(r,\theta{-}\varphi)f(\varphi)d\varphi,\\
P(r,\psi)\\{}=\frac{(a^2-r^2)/2\pi}{a^2-2ar\cos\psi+r^2}.
\end{gathered}\tag{5.7}
$$

La función $P$ es el **núcleo de Poisson** (*Poisson kernel*).

**Demostración · [Teorema 5.9](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#edp05-poisson).** Sea $z=(r/a)e^{i\psi}$, con $|z|<1$. Entonces

$$
\begin{gathered}1+2\sum_{n\ge1}\Big(\frac ra\Big)^n\cos n\psi\\{}=\operatorname{Re}\Big(1+\frac{2z}{1-z}\Big)\\{}=\operatorname{Re}\frac{1+z}{1-z}=\frac{1-|z|^2}{|1-z|^2}.\end{gathered}
$$

Como $|1-z|^2=1-2(r/a)\cos\psi+(r/a)^2$, al multiplicar arriba y abajo por $a^2$ sale el núcleo.

∎

La fórmula dice que $u$ en un punto es una suma de los valores del borde, cada uno con un **peso** $P$. Los pesos tienen tres propiedades.

**Lema 5.10** (los pesos de Poisson). Para $r<a$: (1) $P(r,\psi)>0$; (2) $\int_{-\pi}^{\pi}P(r,\psi)\,d\psi=1$; (3) para cada $\delta>0$, $P(r,\psi)\to0$ cuando $r\to a$, uniformemente en $\delta\le|\psi|\le\pi$.

**Demostración · [Lema 5.10](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#edp05-nucleo).** (1) El numerador es positivo y el denominador es $a^2$ veces $|1-z|^2$. (2) Es la solución [(5.5)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#eq:edp05-disco) con $f=1$, que es la constante $1$. O bien: al integrar la serie término a término, todos los cosenos dan cero. (3) Para $\delta\le|\psi|\le\pi$ el denominador es al menos $a^2-2ar\cos\delta+r^2$ si $\cos\delta\ge0$, y al menos $a^2$ si no. En ambos casos queda lejos de cero cuando $r\to a$, mientras el numerador tiende a $0$.

∎

Pesos positivos que suman $1$: $u$ es un **promedio ponderado** del borde. Por eso $u$ no puede pasar del máximo de $f$ ni bajar de su mínimo. Y en $r=0$ todos los pesos valen lo mismo, $1/(2\pi)$.

**Corolario 5.11** (el centro del disco). $u(0)=\dfrac1{2\pi}\displaystyle\int_{-\pi}^{\pi}f(\varphi)\,d\varphi$: en el centro, la temperatura es el promedio del borde.

Es el **teorema del valor medio** (*mean value property*) de las funciones armónicas, que el [cap. 8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html) demuestra para cualquier dominio. En el disco de la galería da $\tfrac12$.

*Diagrama: **El peso se concentra.** Los núcleos de un disco de radio $1$. En el centro todo el borde cuenta igual; cerca del borde, casi solo cuenta el arco más próximo.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#05-diagrama-8))

> **Laboratorio interactivo: El disco: dibuja la temperatura del borde y mira cómo la fórmula de Poisson la promedia**
>
> Elige un dato o dibújalo con el dedo en la gráfica de $f(\varphi)$. Arrastra el punto dentro del disco: la segunda gráfica muestra su peso $P$ y la lectura, la integral. Arranca en el disco de la galería, en $(0;0{,}5)$, donde $u=0{,}795167$. Lleva el punto al centro y luego pégalo al borde.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#05-lab-4

Cerca del borde los pesos se apilan frente al punto. Eso es lo que hace que la solución tome el dato.

**Teorema 5.12** (la integral de Poisson toma el dato). Sea $f$ acotada, integrable, de período $2\pi$ y continua en $\varphi_0$. Entonces $u(r,\theta)\to f(\varphi_0)$ cuando $(r,\theta)\to(a,\varphi_0)$ desde dentro.

**Demostración · [Teorema 5.12](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#edp05-borde).** *Idea:* separar el borde en un arco cercano, donde $f$ casi no cambia, y el resto, que casi no pesa. Por las propiedades (1) y (2), y cambiando de variable a $\psi=\theta-\varphi$,

$$
\begin{gathered}|u(r,\theta)-f(\varphi_0)|\\{}\le\int_{-\pi}^{\pi}P(r,\psi)\\{}\times|f(\theta-\psi)-f(\varphi_0)|\,d\psi .\end{gathered}
$$

Dado $\varepsilon>0$, hay $\delta>0$ con $|f(\varphi)-f(\varphi_0)|<\varepsilon$ si $|\varphi-\varphi_0|<2\delta$. Si además $|\theta-\varphi_0|<\delta$ y $|\psi|<\delta$, el integrando usa un $\theta-\psi$ a menos de $2\delta$ de $\varphi_0$: esa parte vale a lo sumo $\varepsilon\int P=\varepsilon$. En $|\psi|\ge\delta$, con $|f|\le M$, la integral no pasa de $4\pi M\max_{|\psi|\ge\delta}P(r,\psi)$, que tiende a $0$ por (3). Así, para $r$ cerca de $a$, el total es menor que $2\varepsilon$.

∎

Si $f$ es continua en toda la circunferencia, [Teorema 5.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#edp05-disco-teo) y [Teorema 5.12](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#edp05-borde) juntos dicen que el problema de Dirichlet en el disco **tiene solución**, y [Proposición 5.7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#edp05-unica) que es una sola. Además, mover el dato en menos de $\varepsilon$ mueve la solución en menos de $\varepsilon$: el problema está bien planteado en el sentido del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html).

Nota lo que le pasa a un borde áspero. Aunque $f$ tenga saltos o esquinas, dentro del disco $u$ tiene derivadas de todos los órdenes. Laplace **suaviza** todo lo que entra por el borde.

## Coordenadas separables en dos dimensiones

El rectángulo se resolvió en cartesianas y el disco en polares porque en cada caso el borde es una curva coordenada. ¿Qué otras coordenadas sirven? En el plano, Laplace tiene una ventaja enorme.

**Proposición 5.13** (las coordenadas conformes conservan Laplace). Sea $x+iy=F(\xi+i\eta)$ con $F$ derivable en sentido complejo y $F'\ne0$ (una aplicación **conforme**, *conformal*), y $U(\xi,\eta)=u(x,y)$. Entonces

$$
U_{\xi\xi}+U_{\eta\eta}=|F'|^2\,(u_{xx}+u_{yy}).
$$

**Demostración · [Proposición 5.13](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#edp05-conforme).** Las ecuaciones de Cauchy-Riemann dicen $x_\xi=y_\eta$ y $x_\eta=-y_\xi$, y de ellas $x$, $y$ son armónicas. Por la regla de la cadena, $U_\xi=u_xx_\xi+u_yy_\xi$, y derivando otra vez,

$$
\begin{gathered}U_{\xi\xi}=u_{xx}x_\xi^2+2u_{xy}x_\xi y_\xi\\{}+u_{yy}y_\xi^2+u_xx_{\xi\xi}+u_yy_{\xi\xi},\end{gathered}
$$

y lo mismo con $\eta$. Al sumar: $x_{\xi\xi}+x_{\eta\eta}=0$ y lo mismo con $y$; el coeficiente de $u_{xy}$ es $2(x_\xi y_\xi+x_\eta y_\eta)=0$; y los de $u_{xx}$ y $u_{yy}$ son $x_\xi^2+x_\eta^2$ e $y_\xi^2+y_\eta^2$, ambos iguales a $|F'|^2$.

∎

Así, $\Delta u=0$ en $(x,y)$ equivale a $U_{\xi\xi}+U_{\eta\eta}=0$ en las nuevas variables: la misma ecuación del rectángulo. Estas aplicaciones son las [transformaciones conformes](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html) de la variable compleja.

**Ejemplo 5.14** (el disco es un rectángulo infinito). Con $F(\xi+i\eta)=e^{\xi+i\eta}$ se tiene $r=e^\xi$ y $\theta=\eta$. El disco $r<1$ es la semibanda $\xi<0$, de ancho $2\pi$ y lados pegados. Las soluciones $r^n\cos n\theta$ son $e^{n\xi}\cos n\eta$: las exponenciales por senos del rectángulo. Acotada en el centro significa acotada cuando $\xi\to-\infty$.

**Ejemplo 5.15** (entre dos elipses con los mismos focos). Las **coordenadas elípticas** (*elliptic coordinates*) salen de $F=c\cosh$: $x=c\cosh\mu\cos\nu$, $y=c\operatorname{senh}\mu\operatorname{sen}\nu$. Las curvas $\mu$ constante son elipses de focos $(\pm c,0)$ y las $\nu$ constante, ramas de hipérbolas. Entre las elipses $\mu=\mu_1$ a temperatura $0$ y $\mu=\mu_2$ a temperatura $1$, la solución solo depende de $\mu$: $U''=0$, luego $u=(\mu-\mu_1)/(\mu_2-\mu_1)$. Sin series.

*Diagrama: **Cuatro redes de curvas.** Cartesianas, polares, parabólicas y elípticas. En todas, las dos familias se cortan en ángulo recto.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#05-diagrama-9))

Las **coordenadas parabólicas** (*parabolic coordinates*), de $F(w)=w^2/2$, forman parábolas con el mismo foco. Para Laplace sirven, además, muchísimas otras redes: cada aplicación conforme da una. Para la ecuación de Helmholtz, $\Delta u+k^2u=0$, que aparece en las ondas, el factor $|F'|^2$ no desaparece y la separación solo funciona, en el plano, en cuatro sistemas: justamente esos cuatro. En tres dimensiones la historia es otra y está en el [cap. 9](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html).

## Las constantes de separación y su significado

La constante $\lambda$ parecía un truco de álgebra. Tiene un significado.

En el rectángulo, $X''/X=-\lambda$ e $Y''/Y=+\lambda$: **las dos constantes suman cero**, porque las dos curvaturas relativas tienen que cancelarse. Si una dirección oscila, la otra tiene que ser exponencial. Laplace no admite que las dos oscilen.

¿Cuál oscila? La que tiene las dos condiciones homogéneas. Una exponencial o una recta no pueden anularse en los dos extremos sin ser cero, y un seno sí.

*Diagrama: **El signo decide la familia.** Cada fila es un signo de $\lambda$; a la derecha se indica si sirve para anular $X$ en los dos extremos.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#05-diagrama-10))

El tamaño de $\lambda$ también se lee. Con $\lambda=n^2$, el número $n$ es la **frecuencia espacial** (*spatial frequency*) del dato a lo largo del borde, y el mismo $n$ es la rapidez con que ese detalle se apaga al alejarse: como $e^{-nd}$ a una distancia $d$ del lado encendido, o como $(r/a)^n$ hacia el centro del disco. Un detalle diez veces más fino penetra diez veces menos.

Al revés es peligroso. Si en lugar de datos en todo el borde se dan $u$ y $u_y$ en un solo lado, los detalles finos **crecen** como $e^{ny}$: es el ejemplo de Hadamard del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html).

En el disco, $\lambda=n^2$ cuenta las oscilaciones por vuelta, y la condición de periodicidad es la que la obliga a ser el cuadrado de un entero.

> **Laboratorio interactivo: Las constantes de separación: elige el signo y mira qué familia sale en cada variable y cuál cumple las condiciones**
>
> Elige rectángulo o disco, el signo de $\lambda$ y el tamaño de $\sqrt{|\lambda|}$. Se dibujan los dos factores y su producto, y la lectura dice qué condiciones se cumplen. En el rectángulo, busca los valores que anulan $X$ en $x=\pi$. En el disco, los que cierran la vuelta sin escalón.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#05-lab-5

> **En la práctica.** **Dónde se usa hoy.** El potencial eléctrico en una región sin cargas cumple la misma ecuación, con los voltajes de los electrodos como dato de borde; lo mismo el potencial de un fluido ideal. En geometrías reales no hay series, y se usan **elementos finitos** (*finite elements*), con bibliotecas como [FEniCS](https://fenicsproject.org/) o [deal.II](https://www.dealii.org/), y métodos **multimalla** (*multigrid*), que aceleran la relajación de Jacobi repartiendo el trabajo entre mallas finas y gruesas. En edición de imágenes, rellenar un hueco a partir de su contorno o pegar un recorte sin que se note la costura se hace resolviendo ecuaciones de Laplace o de Poisson sobre los tonos ([edición de Poisson](https://en.wikipedia.org/wiki/Gradient-domain_image_processing)).

## Ejercicios

**Ejercicio 5.1** ★☆☆. En el cuadrado $[0,\pi]^2$, los lados de arriba, abajo, izquierda y derecha están a $100$, $0$, $40$ y $20$ grados. ¿Qué temperatura hay en el centro?

**Pista.** Parte por lados y usa la [Proposición 5.4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#edp05-centro).

**Solución.** Cada lado aporta la cuarta parte de su temperatura: $(100+0+40+20)/4=40$ grados. No hace falta sumar ninguna serie.

**Ejercicio 5.2** ★☆☆. Resuelve el disco de radio $1$ con $f(\theta)=\cos^2\theta$. ¿Cuánto vale en el centro y en $(\tfrac12,0)$?

**Pista.** $\cos^2\theta=\tfrac12+\tfrac12\cos2\theta$.

**Solución.** El dato ya es su serie de Fourier: $u=\tfrac12+\tfrac12r^2\cos2\theta=\tfrac12+\tfrac12(x^2-y^2)$. En el centro vale $\tfrac12$, el promedio del borde, y en $(\tfrac12,0)$ vale $0{,}625$.

**Ejercicio 5.3** ★★☆. En la placa de la galería, calcula $u(\pi/2,\pi/4)$ con un solo término y compáralo con el valor de la serie, $0{,}095414$.

**Pista.** El primer término es $\frac4\pi\,\frac{\operatorname{senh}y}{\operatorname{senh}\pi}\operatorname{sen}x$.

**Solución.** $\frac4\pi\cdot\frac{\operatorname{senh}(\pi/4)}{\operatorname{senh}\pi}=0{,}095770$. El segundo término ($n=3$) es negativo y ya muy pequeño: el error es de unas $3{,}6$ diezmilésimas.

**Ejercicio 5.4** ★★☆. Rectángulo $[0,\pi]^2$ con los lados $x=0$ y $x=\pi$ **aislados**, $u(x,0)=0$ y $u(x,\pi)=1+\cos x$. Resuélvelo.

**Pista.** Aislado significa $X'(0)=X'(\pi)=0$: cosenos, y ahora $\lambda=0$ cuenta.

**Solución.** $X_n=\cos nx$ con $n\ge0$. Para $n=0$, $Y''=0$ y $Y(0)=0$ dan $Y=y$; para $n\ge1$, $Y=\operatorname{senh}ny$. Ajustando arriba, $u=\dfrac y\pi+\dfrac{\operatorname{senh}y}{\operatorname{senh}\pi}\cos x$.

**Ejercicio 5.5** ★★☆. Fuera del disco ($r>1$), halla la solución acotada con $u(1,\theta)=\cos\theta$.

**Pista.** Ahora el punto problemático no es el centro, sino el infinito.

**Solución.** Para que sea acotada cuando $r\to\infty$ se descartan $r^n$ y $\ln r$ y quedan $1$ y $r^{-n}$. Ajustando, $u=\cos\theta/r=x/(x^2+y^2)$.

**Ejercicio 5.6** ★★★. Con la fórmula de Poisson, demuestra que si $f\ge0$ entonces

$$
\begin{aligned}\frac{a-r}{a+r}\,u(0)&\le u(r,\theta)\\&\le\frac{a+r}{a-r}\,u(0).\end{aligned}
$$

Es la **desigualdad de Harnack** (*Harnack's inequality*).

**Pista.** El denominador del núcleo está entre $(a-r)^2$ y $(a+r)^2$.

**Solución.** Como $-1\le\cos\psi\le1$, $(a-r)^2\le a^2-2ar\cos\psi+r^2\le(a+r)^2$. Dividiendo $a^2-r^2=(a-r)(a+r)$ entre esas cotas, $\frac1{2\pi}\frac{a-r}{a+r}\le P\le\frac1{2\pi}\frac{a+r}{a-r}$. Se multiplica por $f\ge0$, se integra y se usa $u(0)=\frac1{2\pi}\int f$.

**Ejercicio 5.7** ★★☆. En el anillo $1<r<2$, resuelve Laplace con $u(1,\theta)=0$ y $u(2,\theta)=\cos\theta$.

**Pista.** El centro no está en el dominio: no descartes $r^{-1}$.

**Solución.** $u=(Ar+B/r)\cos\theta$ con $A+B=0$ y $2A+B/2=1$. Sale $A=2/3$ y $u=\tfrac23\big(r-\tfrac1r\big)\cos\theta$.

**Ejercicio 5.8** ★★★. En el disco de la galería, demuestra que la isoterma $u=\tfrac34$ es un arco de la circunferencia de centro $(0,-1)$ y radio $\sqrt2$.

**Pista.** Usa la [Proposición 5.8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html#edp05-arctan).

**Solución.** $u=\tfrac34$ equivale a $\arctan\big(2y/(1-r^2)\big)=\pi/4$, es decir $2y=1-x^2-y^2$, o sea $x^2+(y+1)^2=2$. Pasa por $(\pm1,0)$, donde el dato salta.

## Con la IA

### Prompt para la IA: Revisa mi separación

```
Voy a resolver Laplace en un dominio con sus condiciones de borde. Pídeme, de a un paso, cómo parto el problema, qué dirección tiene condiciones homogéneas, el signo de la constante con la cuenta que descarta los demás y qué soluciones elimino y por qué. Señala el primer paso sin justificar, sin darme la solución.
```

### Prompt para la IA: Acertar el centro

```
Descríbeme una placa o un disco con un dato de borde concreto y pídeme que estime la temperatura en tres puntos sin calcular series. Después ayúdame a comprobar mis estimaciones y explícame cuál falló y por qué.
```

## La idea clave

En el rectángulo, el borde se descompone en senos y cada uno penetra hacia dentro como una exponencial; en el disco, como una potencia de $r$. Sumada la serie del disco, queda la fórmula de Poisson: cada punto recoge los valores del borde con pesos positivos que suman uno, iguales para todos en el centro y concentrados en el arco más próximo cerca del borde. **La solución de Laplace en el disco es un promedio ponderado de los valores en el borde.**

## Pruébate

### Pruébate

- **¿Por qué se parte el rectángulo en cuatro problemas?**
  Respuesta: Para que cada uno tenga condiciones homogéneas en una dirección, que es lo que da un problema de autovalores.
- **¿Cuál de las dos variables lleva los senos?**
  Respuesta: La que tiene las condiciones homogéneas en los dos extremos.
- **¿Por qué se descartan $\ln r$ y $r^{-n}$ en el disco?**
  Respuesta: Porque no son acotadas en el centro, que pertenece al dominio.
- **¿De dónde sale que $\lambda=n^2$ en el disco?**
  Respuesta: De que la solución y su derivada se repiten al dar una vuelta.
- **¿Qué vale la solución en el centro del disco?**
  Respuesta: El promedio del dato en el borde.
- **¿Qué les pasa a los detalles finos del borde?**
  Respuesta: Se apagan muy deprisa hacia dentro, como $e^{-nd}$ o $(r/a)^n$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la función conjugada de una armónica y qué dibujan sus curvas de nivel?
   Pista: busca «harmonic conjugate».
2. ¿Cómo es la fórmula de Poisson en el semiplano?
   Pista: busca «Poisson kernel upper half plane».
3. ¿Por qué el método de Gauss-Seidel y la sobrerrelajación van más deprisa que Jacobi?
   Pista: busca «successive over-relaxation».
4. ¿Cómo se comporta la solución cerca de una esquina entrante, como la de una placa en forma de L?
   Pista: busca «corner singularity Laplace».
5. ¿Qué es la medida armónica y qué tiene que ver con un caminante al azar?
   Pista: busca «harmonic measure».

## Para saber más

### Para saber más

- [Laplace's equation](https://en.wikipedia.org/wiki/Laplace%27s_equation) · la ecuación, sus condiciones de borde y sus apariciones, en inglés
- [Poisson kernel](https://en.wikipedia.org/wiki/Poisson_kernel) · el núcleo en el disco y en el semiplano, en inglés
- [Jacobi method](https://en.wikipedia.org/wiki/Jacobi_method) · la iteración y cuándo converge, en inglés
- [Elliptic coordinate system](https://en.wikipedia.org/wiki/Elliptic_coordinate_system) · las elipses e hipérbolas confocales, en inglés
- [Parabolic coordinates](https://en.wikipedia.org/wiki/Parabolic_coordinates) · las parábolas de mismo foco, en inglés
- [Funciones hiperbólicas](https://dlmf.nist.gov/4.28) · en la biblioteca digital de funciones matemáticas del instituto de estándares de Estados Unidos, en inglés
- [Siméon Denis Poisson en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Poisson/) · su vida y su obra, en inglés
