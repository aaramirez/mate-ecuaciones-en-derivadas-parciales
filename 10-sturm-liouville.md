---
titulo: "Condiciones de frontera, autofunciones y el problema de Sturm-Liouville"
curso: "Ecuaciones en derivadas parciales"
posicion: "Capítulo 10 de 13"
url: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Condiciones de frontera, autofunciones y el problema de Sturm-Liouville

*Senos, cosenos, funciones de Bessel y polinomios de Legendre salen de problemas distintos y, sin embargo, todos son ortogonales y sirven para desarrollar funciones. No es casualidad: son autofunciones de un mismo tipo de problema. Este capítulo lo define, demuestra que sus autovalores son reales y sus autofunciones ortogonales con un peso, enseña a desarrollar en ellas, acota el primer autovalor con el cociente de Rayleigh y mira qué pasa cuando el problema es singular o los autovalores se repiten.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html.

El material de Matemática está en proceso de curado: puede tener errores.

Toma una barra de metal. Deja el extremo izquierdo en hielo y el derecho al aire, que le quita calor en proporción a su temperatura. Separa variables como en el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html) y aparece $-u''=\lambda u$ con $u(0)=0$ y $u'(1)+u(1)=0$. Los senos siguen sirviendo, pero sus frecuencias ya no son los múltiplos de $\pi$: la condición del extremo derecho las cambia. Con una barra de material variable ni siquiera salen senos. ¿Siguen siendo ortogonales las nuevas funciones? ¿Bastan para escribir cualquier temperatura inicial?

La respuesta a las dos preguntas es sí, y es la misma para todos esos casos a la vez. Este capítulo estudia el problema que los reúne. La leyenda de colores y trazos es la del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html): guiones grises para el dato, azul para la solución, rojo a guiones para la aproximación y verde para lo exacto.

## El problema de Sturm-Liouville regular

> **Imagínalo así.** Una cuerda de guitarra suena en notas puras porque es igual en todos sus puntos. Engorda la mitad de la cuerda y sus notas cambian: ya no son múltiplos de la primera, y la forma de cada vibración se deforma. Pero sigue habiendo una lista de vibraciones puras, cada una con su frecuencia, y cualquier movimiento es suma de ellas. Sturm-Liouville es la teoría de esa lista.

Partamos de la física. Sea una barra cuyo material cambia de punto a punto: capacidad calorífica por volumen $\rho c(x)$ (en J/(m³·K); $\rho$ es la densidad y $c$ el calor específico), conductividad $K_0(x)$ (W/(m·K)) y una pérdida de calor por el costado $\beta(x)\,u$ (con $\beta$ en W/(m³·K) y $u$ la temperatura sobre la del aire). La energía de un tramo cambia por lo que entra por sus extremos (flujo $\phi=-K_0u_x$) menos lo que se escapa:

$$
\rho c\,u_t=(K_0\,u_x)_x-\beta\,u .\tag{10.1}
$$

Se deduce igual que en el [cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html), con $\rho c$ y $K_0$ que dependen de $x$. Pon $u=\varphi(x)T(t)$, divide por $\rho c\,\varphi T$ y separa: $T'/T$ es una constante $-\lambda$, así que $T=e^{-\lambda t}$ y

$$
-(K_0\varphi')'+\beta\varphi=\lambda\,\rho c\,\varphi .\tag{10.2}
$$

*Diagrama: **De la barra al problema.** El material variable entra en la ecuación como los coeficientes $p$, $q$ y $w$ del problema de Sturm-Liouville.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#10-diagrama-1))

**Definición 10.1** (problema de Sturm-Liouville regular). Sean $p$, $q$, $w$ funciones reales en un intervalo cerrado $[a,b]$, con $p$ de clase $C^1$, $q$ y $w$ continuas, $p>0$ y $w>0$. El **problema de Sturm-Liouville regular** (*regular Sturm-Liouville problem*) consiste en hallar $\lambda$ y $u\not\equiv0$ con

$$
-(p\,u')'+q\,u=\lambda\,w\,u,\tag{10.3}
$$

más una condición en cada extremo, **separadas** (*separated*):

$$
\begin{gathered}\alpha_1u(a)+\alpha_2u'(a)=0,\\\beta_1u(b)+\beta_2u'(b)=0,\end{gathered}
$$

con $(\alpha_1,\alpha_2)\ne(0,0)$ y $(\beta_1,\beta_2)\ne(0,0)$. $\lambda$ es un **autovalor** (*eigenvalue*), $u$ una **autofunción** (*eigenfunction*) y $w$ el **peso** (*weight function*). Escribimos $Lu=-(pu')'+qu$, así que el problema es $Lu=\lambda wu$.

Con borde **periódico** (*periodic*), es decir $p(a)=p(b)$, $u(a)=u(b)$ y $u'(a)=u'(b)$, el problema también es regular; lo vimos en el anillo del [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html). Cuando algún coeficiente es discontinuo, como en la cuerda con dos grosores, se pide que $u$ y $pu'$ sean continuas.

Las condiciones más frecuentes son **Dirichlet** ($u=0$), **Neumann** ($u'=0$) y **Robin** ($u'=\pm h\,u$), del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html). Con la normal **exterior** y $h\ge0$, el calor que sale da $u'(a)=h_a\,u(a)$ a la izquierda y $u'(b)=-h_b\,u(b)$ a la derecha.

### Llevar una ecuación a esta forma

No todas las ecuaciones llegan escritas así, pero casi todas se pueden escribir así.

**Proposición 10.2** (forma autoadjunta). Sea $a(x)>0$ y $d(x)>0$ con $a,b,c,d$ continuas en $[x_0,x_1]$. La ecuación $a\,u''+b\,u'+c\,u+\lambda d\,u=0$ equivale a $-(pu')'+qu=\lambda wu$ con

$$
\begin{gathered}p=\exp\int\frac{b}{a}\,dx,\\q=-\frac{c\,p}{a},\qquad w=\frac{d\,p}{a}.\end{gathered}
$$

**Demostración · [Proposición 10.2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#edp10-forma).** $p$ es positiva y $p'=p\,b/a$. Al multiplicar la ecuación por $p/a$ queda $p\,u''+p\frac ba u'+\frac{cp}{a}u+\lambda\frac{dp}{a}u=0$. Los dos primeros términos son $(pu')'=pu''+p'u'$. Pasando el resto al otro lado sale $-(pu')'-\frac{cp}{a}u=\lambda\frac{dp}{a}u$. Como el factor $p/a$ no se anula, los pasos se deshacen.

∎

*Diagrama: **Llevar a la forma de Sturm-Liouville.** El último paso decide si el problema es regular o singular.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#10-diagrama-2))

**Ejemplo 10.3** (tres conversiones). La ecuación de Bessel $r^2R''+rR'+(\lambda r^2-m^2)R=0$, dividida por $r$, es $-(rR')'+\frac{m^2}{r}R=\lambda\,rR$: aquí $p=r$, $w=r$. La de Hermite $u''-2xu'+\lambda u=0$ tiene $p=w=e^{-x^2}$. Y $x^2u''+2xu'+\lambda u=0$ es $-(x^2u')'=\lambda u$, con $p=x^2$ y $w=1$.

**Observación 10.4** (La galería). Entran dos piezas. **El extremo que pierde calor**: $-u''=\lambda u$, $u(0)=0$, $u'(1)+u(1)=0$. **Sturm-Liouville con $p$ variable**: $-(x^2u')'=\lambda u$ en $[1,e]$ con $u(1)=u(e)=0$, el caso de arriba, donde el coeficiente $p=x^2$ varía (y el peso $w$ vale $1$).

¿Para qué valores de $\lambda$ hay solución? Antes de calcularlos, búscalos. La idea de **disparar** (*shooting method*) es resolver la ecuación desde el extremo izquierdo con $u(a)=0$ y $u'(a)=1$, para un $\lambda$ cualquiera, y ver si al llegar a $b$ cumple la otra condición. Los $\lambda$ que aciertan son los autovalores.

> **Laboratorio interactivo: Disparo: mueve λ, integra desde u(a) = 0 y mira cuándo la solución acierta el borde derecho y cuántos ceros tiene**
>
> Elige un problema y mueve $\lambda$. Arriba, la solución (dividida por su máximo); abajo, cuánto falla la condición de la derecha en los $\lambda$ que has probado. Los ceros interiores se marcan. «Afinar» busca por bisección el autovalor más cercano. Anota los ceros de cada autofunción que encuentres.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#10-lab-1

## Los autovalores son reales y forman una sucesión que tiende a infinito

Todo lo que sigue sale de una identidad de cálculo: el operador $L$ «pasa» de una función a otra, como una matriz simétrica en un producto escalar.

**Lema 10.5** (identidad de Lagrange y fórmula de Green). Para $u,v$ de clase $C^2$ (reales o complejas),

$$
\begin{gathered}v\,Lu-u\,Lv\\=\big[p\,(u\,v'-u'\,v)\big]'.\end{gathered}\tag{10.4}
$$

Integrando en $[a,b]$,

$$
\begin{aligned}\int_a^b&(v\,Lu-u\,Lv)\,dx\\&=\big[p\,(uv'-u'v)\big]_a^b .\end{aligned}\tag{10.5}
$$

Si $u$ y $v$ cumplen las mismas condiciones separadas, o ambas periódicas, el corchete es cero.

**Demostración · [Lema 10.5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#edp10-lagrange).** Los términos con $q$ se cancelan: $v\,qu-u\,qv=0$. Queda $-v(pu')'+u(pv')'$. Por otra parte,

$$
\begin{gathered}(p\,u\,v')'=pu'v'+u\,(pv')',\\(p\,u'\,v)'=pu'v'+v\,(pu')'.\end{gathered}
$$

Restando la segunda de la primera sale $(p(uv'-u'v))'=u(pv')'-v(pu')'$, que es lo que había. Integrar da la fórmula.

**Bordes separados.** En $a$, las dos funciones cumplen $\alpha_1u+\alpha_2u'=0$ y $\alpha_1v+\alpha_2v'=0$. El vector $(\alpha_1,\alpha_2)\ne0$ es una solución no trivial de un sistema con matriz de filas $(u,u')$ y $(v,v')$, así que su determinante $uv'-u'v$ vale cero en $a$. Igual en $b$. **Borde periódico.** Los valores de $p$, $u$, $v$ y sus derivadas coinciden en $a$ y $b$, y el corchete se resta consigo mismo.

∎

**Teorema 10.6** (los autovalores son reales). Todo autovalor de un problema regular con condiciones separadas o periódicas es real, y sus autofunciones se pueden tomar reales.

**Demostración · [Teorema 10.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#edp10-real).** Sea $Lu=\lambda wu$ con $\lambda$ quizá complejo. Los coeficientes y las condiciones son reales, así que conjugando, $L\bar u=\bar\lambda w\bar u$, y $\bar u$ cumple las mismas condiciones. Con $v=\bar u$ en la [(10.5)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#eq:edp10-green),

$$
\begin{aligned}0&=\int_a^b(\bar u\,Lu-u\,L\bar u)\,dx\\&=(\lambda-\bar\lambda)\int_a^b w\,|u|^2\,dx .\end{aligned}
$$

Como $u\not\equiv0$ y $w>0$, la integral es positiva y $\lambda=\bar\lambda$. Si $u$ es compleja, sus partes real e imaginaria cumplen la misma ecuación y las mismas condiciones, y alguna no es cero.

∎

**Teorema 10.7** (autovalores no negativos). Sea $q\ge0$ y bordes de tipo Dirichlet o Robin $u'(a)=h_au(a)$, $u'(b)=-h_bu(b)$ con $h_a,h_b\ge0$ (Neumann es $h=0$), o periódicos. Entonces $\lambda\ge0$. Además $\lambda=0$ solo si $q\equiv0$, no hay ningún extremo con Dirichlet ni con $h>0$, y la autofunción es constante.

**Demostración · [Teorema 10.7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#edp10-positivo).** Multiplica $Lu=\lambda wu$ por $u$ (real) e integra por partes: $-\int(pu')'u=-[puu']_a^b+\int pu'^2$. En un extremo Dirichlet el término de borde es cero; con Robin, $-p(b)u(b)u'(b)=p(b)h_bu(b)^2$ y $p(a)u(a)u'(a)=p(a)h_au(a)^2$; con borde periódico se cancelan. Así

$$
\begin{gathered}\lambda\int_a^bwu^2\\=\int_a^b\big(pu'^2+qu^2\big)\\+\,p(a)h_au(a)^2\\+\,p(b)h_bu(b)^2\ge0 .\end{gathered}\tag{10.6}
$$

La integral de la izquierda es positiva, luego $\lambda\ge0$. Si $\lambda=0$, todos los sumandos son cero: $u'\equiv0$, $u$ es constante no nula, así que $q\equiv0$, ningún extremo es Dirichlet y $h_a=h_b=0$.

∎

El resto de la lista de propiedades pide herramientas de análisis que no usamos aquí. Se enuncia.

**Teorema 10.8** (sucesión de autovalores y oscilación (se enuncia)). En el problema regular con condiciones separadas valen cuatro cosas.

**Sucesión.** Los autovalores forman una sucesión infinita $\lambda_1<\lambda_2<\lambda_3<\cdots$ con $\lambda_n\to\infty$, y cada uno tiene una sola autofunción salvo múltiplos.

**Oscilación** (**teorema de oscilación**, *oscillation theorem*, de Sturm). La autofunción $\varphi_n$ tiene exactamente $n-1$ ceros en el intervalo abierto $(a,b)$.

**Entrelazado** (*interlacing*). Entre dos ceros consecutivos de $\varphi_n$ (contando los extremos si se anula en ellos) hay un cero de $\varphi_{n+1}$.

**Crecimiento.** Para $n$ grande, $\lambda_n\approx\Big(\dfrac{n\pi}{\int_a^b\sqrt{w/p}\,dx}\Big)^2$, en el sentido de que el cociente tiende a $1$.

**Ejemplo 10.9** (el extremo que pierde calor). Con $-u''=\lambda u$, $u(0)=0$, $u'(1)+u(1)=0$, el [Teorema 10.7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#edp10-positivo) dice $\lambda\ge0$, y $\lambda=0$ no sirve: $u=cx$ da $u'(1)+u(1)=2c=0$. Con $\lambda=s^2>0$, $u=\operatorname{sen}sx$ y el borde pide $s\cos s+\operatorname{sen}s=0$, es decir

$$
\tan s=-s .\tag{10.7}
$$

No hay fórmula para las raíces, pero la gráfica muestra una en cada tramo de la tangente. Las primeras son $s=2{,}028758$; $4{,}913180$; $7{,}978666$, con $\lambda=4{,}115858$; $24{,}139342$; $63{,}659107$. Para $n$ grande, $s_n$ se acerca a $(n-\tfrac12)\pi$ por arriba.

*Diagrama: **Una ecuación trascendente.** Los autovalores son los cortes de $\tan s$ con la recta $-s$: hay infinitos y crecen.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#10-diagrama-3))

**Ejemplo 10.10** (el problema con p igual a x al cuadrado). La ecuación $x^2u''+2xu'+\lambda u=0$ es de Cauchy-Euler ([Ecuaciones diferenciales](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html)). Con $x=e^t$ queda $u_{tt}+u_t+\lambda u=0$, y las raíces características son $-\tfrac12\pm\sqrt{\tfrac14-\lambda}$. Si $\lambda\le\tfrac14$ las soluciones con $u(1)=0$ son $te^{-t/2}$ o una diferencia de exponenciales reales, que no vuelve a cero en $t=1$: solo $u\equiv0$. Si $\lambda>\tfrac14$, $u=e^{-t/2}\operatorname{sen}(\mu t)$ con $\mu=\sqrt{\lambda-\tfrac14}$, y $u(e)=0$ pide $\mu=n\pi$:

$$
\begin{gathered}\varphi_n(x)=\frac{\operatorname{sen}(n\pi\ln x)}{\sqrt x},\\\lambda_n=\tfrac14+n^2\pi^2 .\end{gathered}\tag{10.8}
$$

Así $\lambda_1=10{,}119604$, $\lambda_2=39{,}728418$, $\lambda_3=89{,}07644$. Cuadran con el [Teorema 10.8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#edp10-sucesion): $\int_1^e\sqrt{w/p}\,dx=\int_1^edx/x=1$, y $\lambda_n/(n\pi)^2\to1$.

*Diagrama: **Ceros que se cuentan.** Las tres primeras autofunciones del problema con $p=x^2$ tienen $0$, $1$ y $2$ ceros interiores (puntos huecos).* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#10-diagrama-4))

*Diagrama: **Ceros entrelazados.** En la cuerda uniforme los ceros de $\operatorname{sen}n\pi x$ están en $k/n$: entre dos vecinos de una fila cae uno de la siguiente.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#10-diagrama-5))

¿Cómo se calculan si no hay fórmula? Además de disparar, se puede cambiar el problema por una matriz. Se ponen $N$ tramos, se reemplaza cada derivada por una diferencia en el centro de un tramo y queda $A\mathbf u=\lambda B\mathbf u$ (con $B$ diagonal del peso), donde $A$ es simétrica y **tridiagonal** (*tridiagonal*, solo tiene la diagonal y sus dos vecinas). Sus autovalores son reales, como los del problema, por el [teorema espectral](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html).

> **Laboratorio interactivo: Autovalores con diferencias finitas: aproxima el problema por una matriz, sube su tamaño y mira los primeros autovalores estabilizarse**
>
> Elige el problema y mueve $N$. Verás la forma de la matriz, sus primeros autovalores frente a los exactos y el cociente entre ambos al subir $N$. Arranca en $p=x^2$ con $10$ tramos: $\lambda_1=10{,}055254$ contra $10{,}119604$. Prueba la cuerda uniforme con $10$, $50$ y $200$ tramos: $9{,}788697$, $9{,}866358$ y $9{,}869401$, contra $\pi^2=9{,}869604$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#10-lab-2

El error crece con el número del autovalor: a la malla le cuesta dibujar una autofunción con muchas oscilaciones. La teoría de los métodos está en [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

### Práctica (en la terminal): Calcular los autovalores de un Sturm-Liouville con NumPy y contar los ceros

Se usa la carpeta `edp` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html), con su entorno virtual. Actívalo.

```
# Windows
cd $HOME\edp
.venv\Scripts\activate

# macOS y Linux
cd ~/edp
source .venv/bin/activate
```

1. Guarda este programa como `sturm.py`. Arma las matrices del problema $-(pu')'=\lambda wu$ con extremos a cero y usa `scipy.linalg.eigh`.

```
import sys
import numpy as np
import matplotlib.pyplot as plt
from scipy.linalg import eigh

sys.stdout.reconfigure(encoding="utf-8")

def problema(p, w, a, b, N):
    """-(p u')' = λ w u, u(a) = u(b) = 0, con N tramos: matrices A u = λ B u."""
    x = np.linspace(a, b, N + 1)
    h = x[1] - x[0]
    pm = p((x[:-1] + x[1:]) / 2)                      # p en el centro de cada tramo
    A = np.diag(pm[:-1] + pm[1:]) - np.diag(pm[1:-1], 1) - np.diag(pm[1:-1], -1)
    B = np.diag(w(x[1:-1]))
    return x, A / h**2, B

def ceros(v):
    s = np.sign(v[np.abs(v) > 1e-9])
    return int(np.sum(s[1:] != s[:-1]))

casos = [("p = x², w = 1 en [1, e]", lambda x: x**2, lambda x: np.ones_like(x), 1, np.e),
         ("p = 1, w = 1 + 3x en [0, 1]", lambda x: np.ones_like(x), lambda x: 1 + 3 * x, 0, 1)]

fig, ejes = plt.subplots(len(casos), 1, figsize=(7, 6))
for eje, (nombre, p, w, a, b) in zip(ejes, casos):
    x, A, B = problema(p, w, a, b, 400)
    valores, vectores = eigh(A, B, subset_by_index=[0, 4])
    print(nombre)
    for k, lam in enumerate(valores, start=1):
        print(f"  k={k}  λ={lam:10.4f}  ceros={ceros(vectores[:, k - 1])}")
    for k in range(3):
        u = np.r_[0, vectores[:, k], 0]
        eje.plot(x, u / np.abs(u).max() * np.sign(u[1]), label=f"k = {k + 1}")
    eje.set_title(nombre)
    eje.axhline(0, color="gray", linewidth=0.8)
    eje.legend()

n = np.arange(1, 6)
print("exactos del primer caso:", np.round(0.25 + (n * np.pi) ** 2, 4))
plt.tight_layout()
plt.savefig("sturm.png", dpi=120)
plt.show()
```

2. Ejecútalo.

```
python sturm.py
```

En esta máquina imprimió:

```
p = x², w = 1 en [1, e]
  k=1  λ=   10.1196  ceros=0
  k=2  λ=   39.7275  ceros=1
  k=3  λ=   89.0714  ceros=2
  k=4  λ=  158.1475  ceros=3
  k=5  λ=  246.9502  ceros=4
p = 1, w = 1 + 3x en [0, 1]
  k=1  λ=    3.8883  ceros=0
  k=2  λ=   16.0531  ceros=1
  k=3  λ=   36.4125  ceros=2
  k=4  λ=   64.9418  ceros=3
  k=5  λ=  101.6315  ceros=4
exactos del primer caso: [ 10.1196  39.7284  89.0764 158.1637 246.9901]
```

**Qué observar:** la $k$-ésima autofunción tiene $k-1$ ceros, también en el segundo caso, donde no hay fórmula. En el primero, el error crece con $k$ y baja si subes los tramos.

## Las autofunciones son ortogonales con un peso

**Teorema 10.11** (ortogonalidad con peso). Sean $\varphi,\psi$ autofunciones de un problema regular, separado o periódico, con autovalores distintos $\lambda\ne\mu$. Entonces

$$
\int_a^b\varphi\,\psi\,w\,dx=0 .
$$

**Demostración · [Teorema 10.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#edp10-ortogonal).** Con $u=\varphi$ y $v=\psi$ en la [(10.5)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#eq:edp10-green) el borde se anula, y

$$
\begin{aligned}0&=\int_a^b(\psi\,L\varphi-\varphi\,L\psi)\,dx\\&=(\lambda-\mu)\int_a^b w\,\varphi\,\psi\,dx .\end{aligned}
$$

Como $\lambda\ne\mu$, la integral es cero.

∎

Es la misma cuenta que en el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html) para los senos, donde $w=1$. Cuando $w\ne1$, «perpendiculares» se mide con el peso: se usa el producto escalar $\langle f,g\rangle_w=\int fgw$ y la **norma** (*norm*) $\|f\|_w=\sqrt{\langle f,f\rangle_w}$. Los puntos pesados cuentan más.

**Ejemplo 10.12** (cuando el peso importa). En $-(xu')'=\lambda\,u/x$ con $u(1)=u(e)=0$, el mismo cambio $x=e^t$ da $-u_{tt}=\lambda u$, así que $\varphi_n=\operatorname{sen}(n\pi\ln x)$ y $\lambda_n=n^2\pi^2$. Aquí $w=1/x$ y

$$
\begin{aligned}\int_1^e&\varphi_m\varphi_n\,\frac{dx}{x}\\&=\int_0^1\operatorname{sen}m\pi t\,\operatorname{sen}n\pi t\,dt,\end{aligned}
$$

que es $0$ si $m\ne n$ y $\tfrac12$ si $m=n$. Sin el peso, en cambio, $\int_1^e\varphi_1\varphi_2\,dx=-0{,}150343$.

*Diagrama: **El peso decide qué es ortogonal.** Sin peso, las áreas positiva y negativa no se compensan; con el peso $1/x$, sí.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#10-diagrama-6))

> **Laboratorio interactivo: Autofunciones con peso: cambia p(x), q(x) y el peso, y mira las primeras autofunciones y sus ceros entrelazados**
>
> Elige $p$, $q$, $w$ y los bordes, y la autofunción $n$. Se dibujan $\varphi_n$ y $\varphi_{n+1}$ con sus ceros, y los tres coeficientes. La lectura da las integrales con y sin peso. Arranca en $p=x^2$, $q=0$, $w=1$. Cambia el peso y observa qué integral sigue siendo cero; sube la barrera $q$ y mira a dónde se van los ceros.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#10-lab-3

## Desarrollo en serie de autofunciones

Si $\{\varphi_n\}$ es ortogonal con peso, se puede escribir $f$ en ella como en una serie de Fourier. Aquí el marco general es el **teorema espectral** (*spectral theorem*) de [Análisis funcional](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html): el operador inverso de $L$ es compacto y simétrico, y de ahí sale que las autofunciones bastan. Para que ese inverso exista, $0$ no debe ser autovalor; si lo es, se cambia $q$ por $q+kw$ con una constante $k>0$ adecuada, que deja las mismas autofunciones y suma $k$ a todos los autovalores.

**Definición 10.13** (coeficientes del desarrollo). Para $f$ con $\int f^2w<\infty$, los **coeficientes** son

$$
\begin{aligned}c_n&=\frac{\langle f,\varphi_n\rangle_w}{\|\varphi_n\|_w^2}\\&=\frac{\int_a^bf\,\varphi_n\,w\,dx}{\int_a^b\varphi_n^2\,w\,dx},\end{aligned}\tag{10.9}
$$

y $S_N=\sum_{n\le N}c_n\varphi_n$ es la suma parcial.

**Proposición 10.14** (mejor aproximación y desigualdad de Bessel). Entre todas las combinaciones $\sum_{n\le N}d_n\varphi_n$, la que minimiza $\|f-\sum d_n\varphi_n\|_w$ es $S_N$. Además $\sum_{n\le N}c_n^2\|\varphi_n\|_w^2\le\|f\|_w^2$.

**Demostración · [Proposición 10.14](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#edp10-mejor).** Sea $N_n=\|\varphi_n\|_w^2$. Por ortogonalidad,

$$
\begin{gathered}\Big\|f-\sum d_n\varphi_n\Big\|_w^2\\=\|f\|_w^2-2\sum d_nc_nN_n\\+\sum d_n^2N_n\\=\|f\|_w^2-\sum c_n^2N_n\\+\sum(d_n-c_n)^2N_n .\end{gathered}
$$

El último término es $\ge0$ y vale cero solo con $d_n=c_n$. Con esos $d_n$ la norma al cuadrado, que no es negativa, es $\|f\|_w^2-\sum c_n^2N_n$.

∎

Falta saber si el error llega a cero. Esto es la **completitud** (*completeness*).

**Teorema 10.15** (completitud (se enuncia)). En el problema regular, separado o periódico, las autofunciones son **completas**: para toda $f$ con $\int f^2w<\infty$, $\|f-S_N\|_w\to0$, y por tanto $\|f\|_w^2=\sum c_n^2\|\varphi_n\|_w^2$ (**identidad de Parseval**). Si además $f$ es de clase $C^2$ y cumple las condiciones de frontera, la serie converge uniformemente a $f$.

Sin esas hipótesis, la convergencia es en media, no necesariamente en cada punto: es lo que pasa en la serie de senos de $f=1$ del [cap. 4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html). La convergencia punto a punto de las series de Fourier pide su propio teorema.

**Ejemplo 10.16** (la constante 1 en el problema con p igual a x al cuadrado). Aquí $w=1$ y $\|\varphi_n\|^2=\int_1^ex^{-1}\operatorname{sen}^2(n\pi\ln x)\,dx=\tfrac12$. Con $x=e^t$,

$$
c_n=\frac{2n\pi\,\big(1-(-1)^n\sqrt e\big)}{n^2\pi^2+\frac14},
$$

es decir $c_1=1{,}644571$, $c_2=-0{,}205195$, $c_3=0{,}560499$. Decaen como $1/n$, igual que los de la onda cuadrada, porque $f$ no se anula en los extremos como las $\varphi_n$.

*Diagrama: **Dos bases para la misma función.** En las autofunciones de arriba y en los senos de abajo, las dos sumas rebotan junto a los extremos.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#10-diagrama-7))

**Observación 10.17** (La galería). **La partícula en una caja** (del [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html)) es $-\tfrac12\psi''+V\psi=E\psi$, es decir $p=\tfrac12$, $q=V$ y $w=1$. Con $V=0$ en $[0,\pi]$, $E_n=n^2/2$. La completitud dice que todo estado es suma de niveles, y con $V\ne0$ los niveles cambian, pero siguen siendo reales y ortogonales.

> **Laboratorio interactivo: Desarrollo con peso: compara lado a lado el desarrollo de una función en autofunciones y en senos, con el error de cada uno**
>
> Elige el problema, la función y el número de términos. Arriba, la suma en autofunciones; al medio, la de senos; abajo, los dos errores medidos con el peso. Arranca en $p=x^2$ con la constante $1$. Las autofunciones dan la mejor suma de su espacio para el error **con peso**. Los coeficientes de los senos se calculan sin peso, así que su suma solo es la mejor de las suyas cuando $w=1$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#10-lab-4

## El cociente de Rayleigh

La fórmula [(10.6)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#eq:edp10-energia) dice que, cuando $u$ es autofunción, $\lambda$ es una energía dividida por una norma. Sin serlo, el cociente sigue teniendo sentido.

**Definición 10.18** (cociente de Rayleigh). Con condiciones separadas, $q\ge0$ y $h_a,h_b\ge0$, sea $u$ **admisible** (*admissible*): continua, de clase $C^1$ a trozos, cero en cada extremo Dirichlet (las condiciones de Robin no se exigen) y no nula. Su **cociente de Rayleigh** (*Rayleigh quotient*) es

$$
R[u]=\frac{Q(u)}{\int_a^bwu^2},\tag{10.10}
$$

con la **energía** $Q(u)=\int_a^b(pu'^2+qu^2)+p(a)h_au(a)^2+p(b)h_bu(b)^2$ (los términos de Dirichlet se omiten).

**Teorema 10.19** (el mínimo de Rayleigh es el primer autovalor). Con condiciones separadas y suponiendo la completitud del [Teorema 10.15](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#edp10-completo), $R[u]\ge\lambda_1$ para toda $u$ admisible, con igualdad solo si $u$ es múltiplo de $\varphi_1$. Así $\lambda_1=\min R[u]$.

**Demostración · [Teorema 10.19](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#edp10-minimo).** **Un cálculo de partes.** Sea $\varphi=\varphi_n$ y $Q(u,\varphi)$ la versión bilineal de $Q$. Como $u$ es admisible,

$$
\begin{aligned}\int_a^bpu'\varphi'&=\big[u\,p\varphi'\big]_a^b\\&\quad-\int_a^bu\,(p\varphi')' .\end{aligned}
$$

En un extremo Robin, $\varphi'$ es $\mp h\varphi$ y el corchete cancela los términos de borde de $Q(u,\varphi)$; en uno Dirichlet es cero porque $u=0$. Queda $Q(u,\varphi_n)=\int u\,L\varphi_n=\lambda_n\int u\varphi_nw=\lambda_nc_nN_n$, con $N_n=\|\varphi_n\|_w^2$. Con $u=\varphi_m$ da $Q(\varphi_m,\varphi_n)=0$ si $m\ne n$ y $\lambda_nN_n$ si $m=n$.

**El resto es positivo.** Sea $v=u-S_N$, también admisible. Al desarrollar $Q(v)$ con lo anterior,

$$
\begin{aligned}0&\le Q(v)\\&=Q(u)+Q(S_N)\\&\quad-2\sum_{n\le N}c_nQ(u,\varphi_n)\\&=Q(u)-\sum_{n\le N}\lambda_nc_n^2N_n ,\end{aligned}
$$

donde $Q(v)\ge0$ porque $q,h\ge0$. Entonces $Q(u)\ge\sum_{n\le N}\lambda_nc_n^2N_n\ge\lambda_1\sum_{n\le N}c_n^2N_n$. Con $N\to\infty$ y Parseval, $Q(u)\ge\lambda_1\int wu^2$.

**Igualdad.** Si $Q(u)=\lambda_1\int wu^2$, por las desigualdades anteriores $\sum(\lambda_n-\lambda_1)c_n^2N_n\le0$; como $\lambda_n>\lambda_1$ si $n\ge2$, todos esos $c_n$ son cero y, por completitud, $u=c_1\varphi_1$.

∎

Toda función de prueba admisible da entonces una **cota superior** (*upper bound*) de $\lambda_1$, sin resolver la ecuación. La cota es buena aunque la función sea burda, porque el error del cociente es del orden del **cuadrado** del error de la función, medido en la energía; no lo demostramos aquí.

**Ejemplo 10.20** (la cuerda uniforme). Con $p=w=1$ en $[0,1]$ y extremos a cero, $\lambda_1=\pi^2=9{,}869604$. La parábola $x(1-x)$ da $R=\dfrac{1/3}{1/30}=10$: excede en $1{,}32\,\%$. La carpa $\min(x,1-x)$ da $12$; y $\operatorname{sen}^2\pi x$ da $4\pi^2/3=13{,}159473$, peor aunque sea suave, porque sus pendientes en los extremos son cero y las de $\varphi_1$ no.

*Diagrama: **Las cotas llegan por arriba.** Cada función de prueba cae en $\lambda_1$ o a su derecha; nada puede quedar a la izquierda.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#10-diagrama-8))

> **Laboratorio interactivo: El cociente de Rayleigh: dibuja una función de prueba y mira qué tan cerca queda del primer autovalor**
>
> Elige el problema. Parte de la parábola ($R=10$) o dibuja con el dedo, o usa los deslizadores. Intenta bajar el cociente. Activa «mostrar la primera autofunción» para compararla con la tuya.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#10-lab-5

Tres consecuencias. Si se sube $q$, sube $Q(u)$ para cada $u$ y $\lambda_1$ no baja. Si se sube $w$ (la cuerda pesa más), baja $R$ y con él $\lambda_1$, que mide la frecuencia al cuadrado. Si se combinan varias funciones de prueba y se minimiza sobre sus coeficientes, se obtiene el **método de Rayleigh-Ritz** (*Rayleigh-Ritz method*), que está detrás de los **elementos finitos** (*finite elements*). Ritz publica el método en 1908-1909, con funciones de prueba definidas en todo el dominio; las funciones de prueba que son carpas pequeñas en una malla llegan con Courant (1943). Rayleigh había usado el cociente en su *Teoría del sonido* (1877).

## Problemas singulares y la degeneración de autovalores

Un problema es **singular** (*singular*) si $p$ se anula en algún extremo, si algún coeficiente no está acotado o si el intervalo es infinito. Los teoremas anteriores no se aplican tal cual, pero la identidad de Lagrange sigue ahí. Donde $p$ se anula no se impone un valor: se pide que la solución sea **acotada** y que el término de borde $p\,(uv'-u'v)$ tienda a $0$. La acotación sola no basta: con $p=\sqrt x$ cerca de $0$, las funciones $u=1$ y $v=\sqrt x$ están acotadas y $p\,(uv'-u'v)=\tfrac12$. En Bessel y Legendre sí alcanza, porque las soluciones acotadas tienen derivada acotada y $p\to0$.

*Diagrama: **Cuatro problemas singulares.** Las familias especiales son autofunciones de un problema de Sturm-Liouville singular.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#10-diagrama-9))

**Proposición 10.21** (ortogonalidad de Bessel con peso r). Sean $s\ne t$ dos ceros positivos de $J_m$ (la función de Bessel de orden entero $m\ge0$). Entonces $\int_0^1J_m(sr)\,J_m(tr)\,r\,dr=0$.

**Demostración · [Proposición 10.21](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#edp10-bessel).** $R(r)=J_m(sr)$ y $S(r)=J_m(tr)$ cumplen $-(rR')'+\frac{m^2}{r}R=s^2rR$ y lo mismo con $t^2$, se anulan en $r=1$ y son suaves en $r=0$, donde $J_m$ está acotada con su derivada. La [(10.5)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#eq:edp10-green) en $[\varepsilon,1]$ da

$$
\begin{aligned}(s^2&-t^2)\int_\varepsilon^1rRS\,dr\\&=\big[r\,(RS'-R'S)\big]_\varepsilon^1\\&=-\varepsilon\,(RS'-R'S)(\varepsilon),\end{aligned}
$$

porque en $r=1$ se anulan $R$ y $S$. El paréntesis está acotado, así que el lado derecho tiende a $0$ con $\varepsilon$. Como $s^2\ne t^2$, la integral es cero.

∎

**Observación 10.22** (La galería). **El tambor** (del [cap. 9](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html)): la membrana de radio $1$ vibra con frecuencias $j_{m,k}$, los ceros de $J_m$. Son $\sqrt\lambda$ en el problema anterior, y la ortogonalidad con peso $r$ permite desarrollar la forma inicial en sus modos. Los tres primeros ceros de $J_0$ son $2{,}404826$; $5{,}520078$; $8{,}653728$.

Los **polinomios de Legendre** salen de $-((1-x^2)y')'=\lambda y$ en $(-1,1)$ con $y$ acotada: $\lambda=n(n+1)$ y $y=P_n$. La misma cuenta, con $p=1-x^2$, que se anula en los dos extremos, da $\int_{-1}^1P_mP_n\,dx=0$ si $m\ne n$. Y en un intervalo infinito los autovalores pueden no ser discretos: con $p=w=1$ en toda la recta, el **espectro** (*spectrum*) es continuo y las series pasan a ser la transformada de Fourier del [cap. 13](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html).

### Degeneración

Un autovalor es **degenerado** (*degenerate*) o **múltiple** si tiene más de una autofunción independiente.

**Teorema 10.23** (simplicidad y multiplicidad). En un problema regular en una dimensión cada autovalor tiene a lo sumo dos autofunciones independientes. Con condiciones separadas tiene exactamente una: es **simple** (*simple*).

**Demostración · [Teorema 10.23](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#edp10-simple).** Fijado $\lambda$, la ecuación $Lu=\lambda wu$ equivale al sistema $u'=v/p$, $v'=(q-\lambda w)u$ con coeficientes continuos, y por existencia y unicidad ([Ecuaciones diferenciales](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html)) cada solución queda determinada por $u(a)$ y $u'(a)$: el espacio de soluciones tiene dimensión $2$. Con condiciones separadas, $u$ y $v$ de un mismo $\lambda$ cumplen la condición en $a$, así que $uv'-u'v=0$ en $a$: los vectores $(u(a),u'(a))$ y $(v(a),v'(a))$ son proporcionales y no nulos (si $v(a)=v'(a)=0$, sería $v\equiv0$). Hay $c$ con $z=u-cv$ de datos $z(a)=z'(a)=0$; por unicidad $z\equiv0$.

∎

Con borde periódico sí puede haber dos. En $-u''=\lambda u$ en $[-\pi,\pi]$, cada $n^2$ con $n\ge1$ tiene a $\cos nx$ y $\operatorname{sen}nx$ ([cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html)). Como esas parejas son todas las soluciones, pueden elegirse ortogonales: al haber dos, la ortogonalidad no sale de la identidad de Green, sino de que se escogen así.

La degeneración viene casi siempre de una **simetría**, y al romperla se separa. Con $-u''+2\varepsilon\cos2x\,u=\lambda u$ periódico, la pareja de $\lambda=1$ se abre en dos autovalores simples, $1+\varepsilon$ (rama del coseno) y $1-\varepsilon$ (rama del seno) a primer orden en $\varepsilon$; a $\varepsilon=1$ valen $1{,}859$ y $-0{,}110$ (calculados con una matriz de $256$ puntos). Es el origen de las bandas de energía de un cristal.

*Diagrama: **Romper la simetría separa.** El autovalor doble de $\varepsilon=0$ se abre en dos al crecer $\varepsilon$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#10-diagrama-10))

En varias dimensiones la degeneración abunda: en la membrana cuadrada los modos $(1,2)$ y $(2,1)$ suenan igual ([cap. 6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html)), y en el tambor todos los modos con $m>0$ son dobles ([cap. 9](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html)).

> **En la práctica.** **Autovalores en el trabajo real.** En ingeniería, el **análisis modal** (*modal analysis*) de puentes y piezas calcula autovalores (las frecuencias) y autofunciones (las formas), con matrices de elementos finitos y $A\mathbf u=\lambda B\mathbf u$. En física cuántica los niveles de energía son autovalores del operador de Schrödinger. En Python, [`scipy.linalg.eigh_tridiagonal`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.linalg.eigh_tridiagonal.html) aprovecha la forma de las matrices en una dimensión, y [`scipy.integrate.solve_bvp`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_bvp.html) resuelve problemas de borde con un parámetro desconocido, como $\lambda$. [Chebfun](https://www.chebfun.org/), para MATLAB, calcula autovalores de operadores con precisión muy alta.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Escribe $u''-2xu'+\lambda u=0$ en forma de Sturm-Liouville e identifica $p$, $q$ y $w$.

**Pista.** Usa la [Proposición 10.2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#edp10-forma) con $a=1$, $b=-2x$, $d=1$.

**Solución.** $p=\exp\int(-2x)\,dx=e^{-x^2}$, $q=0$, $w=p$. Queda $-(e^{-x^2}u')'=\lambda e^{-x^2}u$.

**Ejercicio 10.2** ★☆☆. Halla autovalores y autofunciones de $-u''=\lambda u$ con $u'(0)=0$ y $u(1)=0$. ¿Cuántos ceros interiores tiene la tercera?

**Pista.** $\lambda\ge0$; descarta $\lambda=0$ y pon $u=\cos sx$.

**Solución.** $\lambda=0$ da $u$ constante, y $u(1)=0$ la anula. Con $\lambda=s^2$, $u'(0)=0$ deja $\cos sx$ y $u(1)=0$ pide $\cos s=0$: $s=(n-\tfrac12)\pi$, $\lambda_n=(n-\tfrac12)^2\pi^2$, $\varphi_n=\cos\big((n-\tfrac12)\pi x\big)$. La tercera, $\cos(5\pi x/2)$, se anula en $x=\tfrac15$ y $\tfrac35$: dos ceros (en $x=1$ está el borde).

**Ejercicio 10.3** ★★☆. Comprueba la fórmula de $c_n$ para $f=1$ en el problema de $p=x^2$.

**Pista.** Cambia $x=e^t$ y usa $\int_0^1e^{t/2}\operatorname{sen}(n\pi t)\,dt$.

**Solución.** $\int_1^ex^{-1/2}\operatorname{sen}(n\pi\ln x)\,dx=\int_0^1e^{t/2}\operatorname{sen}n\pi t\,dt$. Con $\int e^{t/2}\operatorname{sen}bt=e^{t/2}\frac{\frac12\operatorname{sen}bt-b\cos bt}{b^2+1/4}$ y $b=n\pi$ sale $\frac{n\pi(1-(-1)^n\sqrt e)}{n^2\pi^2+1/4}$. Se divide por $\|\varphi_n\|^2=\tfrac12$.

**Ejercicio 10.4** ★★☆. Para $-(xu')'=\lambda u/x$ con $u(1)=u(e)=0$, demuestra que las autofunciones son $\operatorname{sen}(n\pi\ln x)$ y calcula su norma con peso.

**Pista.** Escribe la ecuación en $t=\ln x$: $xu'=u_t$.

**Solución.** Con $t=\ln x$, $xu'=u_t$ y $(xu')'=u_{tt}/x$, así que la ecuación es $-u_{tt}=\lambda u$ en $[0,1]$ con extremos a cero: $\lambda=n^2\pi^2$, $u=\operatorname{sen}n\pi t$. La norma con peso es $\int_1^e\operatorname{sen}^2(n\pi\ln x)\,dx/x=\int_0^1\operatorname{sen}^2n\pi t\,dt=\tfrac12$.

**Ejercicio 10.5** ★★☆. Con $u=x-\tfrac23x^2$ acota $\lambda_1$ del extremo que pierde calor. Explica por qué esa prueba es buena.

**Pista.** El cociente lleva $u(1)^2$ en el numerador.

**Solución.** $\int_0^1u'^2=\tfrac7{27}$, $u(1)^2=\tfrac19$ y $\int u^2=\tfrac4{45}$, así $R=\dfrac{10/27}{4/45}=\dfrac{25}{6}=4{,}166667$, un $1{,}2\,\%$ por encima de $4{,}115858$. Es buena porque cumple $u(0)=0$ y $u'(1)+u(1)=0$.

**Ejercicio 10.6** ★★☆. En el tambor con simetría circular ($p=w=r$ en $(0,1)$, $u(1)=0$), usa $u=1-r^2$ para acotar $\lambda_1=j_{0,1}^2$.

**Pista.** $R=\int_0^1ru'^2\big/\int_0^1ru^2$. La acotación vale también en este problema singular.

**Solución.** $\int_0^1r\,4r^2\,dr=1$ y $\int_0^1r(1-r^2)^2\,dr=\tfrac16$, así $R=6$. El valor exacto es $2{,}404826^2=5{,}783186$: la cota excede un $3{,}7\,\%$. El [Teorema 10.19](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html#edp10-minimo) se probó en el caso regular; aquí se usa su extensión a problemas singulares, que se enuncia.

**Ejercicio 10.7** ★★★. Aplica Rayleigh-Ritz a la cuerda uniforme con $u=c_1x(1-x)+c_2x^2(1-x)^2$. ¿Cuánto da la mejor cota?

**Pista.** Con $K_{ij}=\int u_i'u_j'$ y $M_{ij}=\int u_iu_j$, se resuelve $\det(K-\lambda M)=0$.

**Solución.** $K=\begin{pmatrix}1/3&1/15\\1/15&2/105\end{pmatrix}$, $M=\begin{pmatrix}1/30&1/140\\1/140&1/630\end{pmatrix}$. Minimizar $R$ en $(c_1,c_2)$ lleva a $K\mathbf c=\lambda M\mathbf c$, y la raíz menor de $\det(K-\lambda M)=0$ es $\lambda=9{,}869750$: difiere de $\pi^2$ en $0{,}000146$, contra $0{,}13$ con una sola función.

**Ejercicio 10.8** ★★★. La cuerda con la mitad derecha cuatro veces más densa tiene $w=1$ en $(0,\tfrac12)$ y $w=4$ en $(\tfrac12,1)$, extremos a cero. Demuestra que $\pi^2/4\le\lambda_1\le\pi^2$.

**Pista.** Compara $\int wu^2$ con $\int u^2$ usando $1\le w\le4$.

**Solución.** Para toda $u$ admisible, $\int u^2\le\int wu^2\le4\int u^2$, así que $\frac14\dfrac{\int u'^2}{\int u^2}\le R[u]\le\dfrac{\int u'^2}{\int u^2}$. Tomando el mínimo en $u$, con $\lambda_1=\pi^2$ para $w=1$, sale $\pi^2/4\le\lambda_1\le\pi^2$, es decir entre $2{,}47$ y $9{,}87$.

**Ejercicio 10.9** ★★★. Para la cuerda del ejercicio anterior halla la ecuación de los autovalores y comprueba que $\lambda_1\approx3{,}6505$.

**Pista.** Pon $\lambda=s^2$: $\operatorname{sen}sx$ a la izquierda, $C\operatorname{sen}2s(1-x)$ a la derecha; pide continuidad de $u$ y $u'$ en $\tfrac12$.

**Solución.** Continuidad: $\operatorname{sen}(s/2)=C\operatorname{sen}s$ y $s\cos(s/2)=-2sC\cos s$. Dividiendo, $\tan(s/2)=-\tfrac12\tan s$. La primera raíz es $s=1{,}910633$, con $\lambda_1=3{,}650519$; después $\lambda_2=19{,}119212$ y $\lambda_3=4\pi^2=39{,}478418$. Las frecuencias $s$ están en razón $1:2{,}29:3{,}29$, no en números enteros: esa cuerda no es armónica.

## Con la IA

### Prompt para la IA: Ponme a identificar p, q y w

```
Dame una ecuación diferencial de segundo orden con un parámetro λ, en un intervalo con condiciones de borde. Yo la escribiré en forma de Sturm-Liouville y diré si es regular o singular y por qué. Revisa mi p, q y w y señala el primer paso mal justificado, sin darme la solución antes.
```

### Prompt para la IA: Apuesta una cota de Rayleigh

```
Elige un problema de Sturm-Liouville sencillo. Yo propondré una función de prueba y explicaré por qué cumple lo que debe. Calcula conmigo el cociente, pregúntame si da una cota superior o inferior y pídeme una función mejor.
```

## La idea clave

Todo lo que separar variables produce en una dimensión tiene la misma forma: $-(pu')'+qu=\lambda wu$ más condiciones de borde. De ahí salen autovalores reales, autofunciones ortogonales con el peso $w$, con un cero más cada vez, suficientes para desarrollar funciones, y una fórmula variacional para el primero. **Todo problema de Sturm-Liouville da una base ortogonal de autofunciones: Fourier es solo el caso más simple.**

## Pruébate

### Pruébate

- **¿Qué pide un problema de Sturm-Liouville regular sobre $p$ y $w$?**
  Respuesta: Que sean positivas en todo el intervalo cerrado y que las condiciones de borde sean separadas o periódicas.
- **¿Con qué producto son ortogonales las autofunciones?**
  Respuesta: $\int\varphi\psi\,w\,dx$.
- **¿Cuántos ceros interiores tiene la quinta autofunción?**
  Respuesta: Cuatro.
- **Una función de prueba admisible da $R=11$. ¿Qué sabes de $\lambda_1$?**
  Respuesta: Que $\lambda_1\le11$.
- **¿Qué condición de borde permite un autovalor doble?**
  Respuesta: La periódica.
- **¿Qué se pide donde $p$ se anula?**
  Respuesta: Que la solución sea acotada y que $p\,(uv'-u'v)\to0$; en Bessel y Legendre basta la acotación.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la forma normal de Liouville y cómo convierte cualquier problema regular en uno de Schrödinger?
   Pista: busca «Liouville transformation Sturm-Liouville».
2. ¿Cómo crece el número de autovalores de una membrana que quedan por debajo de un número grande, y qué tiene que ver con su área?
   Pista: busca «Weyl law eigenvalues of the Laplacian».
3. ¿Qué ecuación gobierna los niveles de energía de un oscilador armónico cuántico y por qué aparecen los polinomios de Hermite?
   Pista: busca «quantum harmonic oscillator Hermite».
4. ¿Qué son las bandas de energía de un cristal y qué relación tienen con la ecuación de Hill?
   Pista: busca «Floquet theory Bloch theorem band structure».

## Para saber más

### Para saber más

- [Teoría de Sturm-Liouville](https://en.wikipedia.org/wiki/Sturm%E2%80%93Liouville_theory) · definición, propiedades y ejemplos, en inglés
- [Cociente de Rayleigh](https://en.wikipedia.org/wiki/Rayleigh_quotient) · en matrices y operadores, en inglés
- [Método de Rayleigh-Ritz](https://en.wikipedia.org/wiki/Rayleigh%E2%80%93Ritz_method) · cómo mejorar las cotas, en inglés
- [Charles-François Sturm en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Sturm/) · su vida y su trabajo sobre ceros y oscilaciones, en inglés
- [Joseph Liouville en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Liouville/) · la otra mitad del nombre del problema, en inglés
- [DLMF, sección 1.13](https://dlmf.nist.gov/1.13) · ecuaciones diferenciales y problemas de Sturm-Liouville en la Digital Library of Mathematical Functions, en inglés
- [DLMF, sección 10.22](https://dlmf.nist.gov/10.22) · integrales de funciones de Bessel, con su ortogonalidad, en inglés
- [Problemas de autovalores en apuntes de Paul Dawkins](https://tutorial.math.lamar.edu/Classes/DE/BVPEvals.aspx) · casos resueltos paso a paso, en inglés
