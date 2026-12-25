# Ecuaciones en derivadas parciales

> Las ecuaciones del calor, de ondas y de Laplace: su deducción, la separación de variables, las series de Fourier con su teorema de convergencia, el método de características, las funciones armónicas, Sturm-Liouville, las funciones de Green y las transformadas integrales.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/

---

# Tabla de contenido

*Los 13 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Las ecuaciones y su origen

De dónde salen las ecuaciones clásicas, cómo se clasifican y qué hace falta para que un problema esté bien planteado.

### 01. Qué es una ecuación en derivadas parciales

Orden, linealidad, superposición, tipos de condiciones de frontera y la clasificación en elípticas, parabólicas e hiperbólicas.

- Funciones de varias variables que cambian: notación y ejemplos
- Orden, linealidad y el principio de superposición
- Condiciones iniciales y de frontera: Dirichlet, Neumann, Robin y periódicas
- Problemas bien planteados en el sentido de Hadamard
- La clasificación de las ecuaciones de segundo orden: elípticas, parabólicas e hiperbólicas
- El problema de Cauchy y las curvas características
- La ecuación de transporte y el método de características de primer orden

**Laboratorios**

- Clasificador: mueve los coeficientes A, B y C de la parte principal y mira el tipo de la ecuación y sus características
- La ecuación de transporte: dibuja un perfil inicial y mira cómo viaja a lo largo de las rectas características
- Hadamard: perturba un poco el dato de Cauchy de la ecuación de Laplace con sen(nx)/n y mira la solución explotar, junto al mismo dato en la ecuación del calor, que apenas cambia
- Superposición: combina dos soluciones de la ecuación de ondas con coeficientes que mueves y mira que la suma sigue siendo solución; cambia a una ecuación no lineal y mira aparecer el residuo
- Condiciones de frontera: elige Dirichlet, Neumann, Robin o periódica en cada extremo de un intervalo y mira qué exige cada una en la gráfica: el valor, la pendiente o una mezcla de los dos

**Prácticas**

- Con SymPy (`pdsolve`), resuelve u_t + c u_x = 0 y u_x + x u_y = 0. Qué observar: que la solución es una función arbitraria de una combinación de variables constante a lo largo de cada característica

**La idea clave:** El tipo de una ecuación de segundo orden (elíptica, parabólica o hiperbólica) decide qué datos pide y cómo se comportan sus soluciones.

### 02. Las ecuaciones del calor y de Laplace

La deducción de la ecuación del calor a partir de la conservación de la energía y el equilibrio que da la ecuación de Laplace.

- La ecuación del calor en una barra: conservación de la energía y la ley de Fourier
- Barra finita: las condiciones de contorno y su significado físico
- El calor en 2 y 3 dimensiones con el teorema de la divergencia (está en Cálculo en varias variables)
- El laplaciano en coordenadas cilíndricas y esféricas
- Temperatura de equilibrio y la ecuación de Laplace
- La difusión fuera de la física: tintas, poblaciones y precios

**Laboratorios**

- Una barra que se enfría: dibuja la temperatura inicial, elige los extremos (fijos, aislados o mixtos) y mira cómo evoluciona hasta el equilibrio
- El balance de energía de un tramo de barra: mueve el tramo y mira el flujo que entra y el que sale
- El laplaciano en otras coordenadas: escribe una función y mira a la calculadora pasar su laplaciano de cartesianas a polares, cilíndricas o esféricas, término por término
- El calor en una placa: dibuja una región caliente y un contorno, y mira el flujo neto a través del contorno igualarse a la variación de energía dentro

**Prácticas**

- Con NumPy, resuelve la ecuación del calor en una barra con diferencias finitas explícitas y prueba con r = kΔt/Δx² igual a 0.4 y 0.6. Qué observar: que con 0.6 la solución explota en oscilaciones, la condición de estabilidad que estudia Análisis numérico

**La idea clave:** La ecuación del calor dice que la temperatura sube donde el perfil es cóncavo hacia arriba: el calor va de lo caliente a lo frío.

## Parte 2 · Fourier y la separación de variables

Buscar soluciones de la forma X(x)T(t), sumarlas y demostrar que la serie converge a lo que se quería.

### 03. El método de separación de variables

Resolver la ecuación del calor en una barra con distintos bordes, y ver por qué aparecen senos, cosenos o ambos.

- La idea: soluciones producto y el problema de autovalores
- Temperatura cero en los bordes: la serie de senos
- Barra aislada: la serie de cosenos
- El anillo y el borde periódico: senos y cosenos
- Superposición infinita y la condición inicial
- La ecuación de Schrödinger unidimensional: la partícula en una caja

**Laboratorios**

- Modos de la barra: mira cada modo decaer a su propia velocidad y cómo los de alta frecuencia desaparecen primero
- Cambia el borde de cero a aislado a periódico y mira qué autofunciones aparecen y cómo cambia el equilibrio final
- La partícula en una caja: elige el nivel n y mira la función de onda, la densidad de probabilidad y la energía que crece como n²; combina dos niveles y mira la densidad oscilar
- Predice el modo que sobrevive: dada una temperatura inicial, apuesta qué modo quedará al final y en cuánto tiempo, y la página calcula los coeficientes y lo revela

**Prácticas**

- Con NumPy, suma la serie de senos de la solución del calor para una temperatura inicial triangular y compárala con la solución de diferencias finitas. Qué observar: que a partir de t moderado bastan dos o tres términos, porque los demás ya se apagaron

**La idea clave:** Separar variables convierte una EDP en un problema de autovalores y una familia de ecuaciones ordinarias.

### 04. Series de Fourier y su convergencia

Coeficientes, extensiones par e impar, el teorema de convergencia demostrado y cuándo se puede derivar término a término.

- Historia: Fourier, el calor y la polémica sobre las funciones arbitrarias
- Coeficientes de Fourier y ortogonalidad del sistema trigonométrico
- Series de senos y de cosenos: las extensiones impar y par
- El lema de Riemann-Lebesgue
- El núcleo de Dirichlet y la demostración del teorema de convergencia para funciones suaves a trozos
- El fenómeno de Gibbs
- Continuidad, derivación e integración término a término, y su uso en la separación de variables
- Lo que sigue: la convergencia en media y Parseval como geometría de un espacio de Hilbert están en Análisis funcional

**Laboratorios**

- Sintetizador de Fourier: dibuja una función periódica y sube el número de términos; mira el error y el sobresalto de Gibbs junto a cada salto
- Extensión par o impar: elige cómo extender una función de [0, L] y mira qué serie resulta y dónde converge más rápido
- Ortogonalidad: elige dos funciones del sistema trigonométrico y mira el producto y su integral sobre un período, que se anula salvo que sean la misma
- Riemann-Lebesgue: multiplica una función por sen(nx), sube n y mira las áreas positivas y negativas cancelarse cada vez mejor
- Derivar término a término: deriva la serie de una función continua con esquinas y la de una con saltos, y mira cuándo la serie derivada converge y cuándo explota

**Prácticas**

- Con NumPy, calcula las sumas parciales de la serie de Fourier de una onda cuadrada y mide la altura del primer pico para N = 10, 100 y 1000. Qué observar: que el pico no baja de cerca de 9 % del salto (Gibbs), aunque se estrecha

**La idea clave:** Una función suave a trozos es la suma de su serie de Fourier en cada punto de continuidad, y el promedio de los límites laterales en cada salto.

### 05. La ecuación de Laplace en el rectángulo y en el disco

Separación de variables en coordenadas cartesianas y polares, y la fórmula de Poisson.

- Laplace en un rectángulo: un lado a la vez y superposición
- Laplace en un disco: coordenadas polares y la condición de periodicidad
- La fórmula integral de Poisson
- Coordenadas separables en dos dimensiones
- Las constantes de separación y su significado

**Laboratorios**

- Una placa en equilibrio: fija la temperatura en cada lado del rectángulo y mira el mapa de calor y las isotermas
- El disco: dibuja la temperatura en el borde y mira cómo la fórmula de Poisson la promedia hacia el centro
- Un lado a la vez: mira las cuatro soluciones parciales del rectángulo, cada una con un solo lado caliente, y súmalas para obtener la placa completa
- Las constantes de separación: elige el signo de la constante y mira qué familia de funciones sale en cada variable y cuál cumple las condiciones del borde

**Prácticas**

- Con NumPy, resuelve Laplace en un cuadrado por relajación de Jacobi y compárala con la serie de separación de variables. Qué observar: que coinciden y que la relajación es, literalmente, reemplazar cada punto por el promedio de sus vecinos

**La idea clave:** La solución de Laplace en el disco es un promedio ponderado de los valores en el borde.

## Parte 3 · Ondas

La ecuación de ondas: modos de una cuerda finita, ondas viajeras en la infinita y la energía que garantiza la unicidad.

### 06. La ecuación de ondas y la cuerda vibrante

Deducir la ecuación de la cuerda, resolverla por separación de variables y escuchar sus modos normales.

- La deducción: tensión, masa y ángulos pequeños
- Cuerda finita con extremos fijos y otras condiciones de contorno
- Modos normales, frecuencias y armónicos
- Cuerda pulsada y cuerda golpeada
- La energía total y la unicidad de la solución
- La ecuación de ondas en dos dimensiones, en una sección

**Laboratorios**

- Una cuerda de guitarra: elige dónde pulsarla, mira la vibración y escucha el sonido con la mezcla de armónicos que resulta
- La energía: mira cómo pasa de cinética a potencial y vuelta mientras el total se mantiene
- Pulsada o golpeada: compara lado a lado la cuerda que se suelta desde una forma y la que se golpea con una velocidad inicial, con el espectro de armónicos de cada una
- Los ángulos pequeños: aumenta la amplitud y mira cuándo la aproximación sen θ ≈ tan θ deja de valer y la cuerda real se separa del modelo lineal

**Prácticas**

- Con NumPy, sintetiza el sonido de una cuerda pulsada en tres puntos distintos sumando sus modos, y guárdalo como WAV con `scipy.io.wavfile`. Qué observar: que pulsar en el centro elimina los armónicos pares y cambia el timbre

**La idea clave:** Una cuerda finita vibra como suma de modos normales, cada uno con su frecuencia.

### 07. La solución de D'Alembert y el método de características

Ondas que viajan hacia los dos lados, el dominio de dependencia y las reflexiones en un extremo.

- Cuerda infinita: la solución general de D'Alembert
- El problema de Cauchy y la fórmula de D'Alembert
- Dominio de dependencia y región de influencia: la velocidad finita
- Cuerda semiinfinita: reflexiones con extremo fijo y libre
- El método de características aplicado a la cuerda finita
- Unicidad por estimaciones de energía para la cuerda finita

**Laboratorios**

- Dos pulsos que viajan: dibuja el desplazamiento inicial y mira cómo se parte en dos mitades que se alejan
- Reflexión: manda un pulso hacia un extremo fijo y luego hacia uno libre, y compara el pulso que regresa
- Dominio de dependencia: elige un punto (x, t) y mira el intervalo de datos iniciales que lo determina; cambia los datos fuera de él y mira que la solución en ese punto no se mueve
- La cuerda finita por imágenes: mira cómo la solución con los dos extremos fijos sale de extender el dato de forma impar y periódica, y sigue el pulso rebotando entre los extremos

**Prácticas**

- Con NumPy, implementa la fórmula de D'Alembert con velocidad inicial no nula y anímala con Matplotlib. Qué observar: que un punto empieza a moverse solo cuando lo alcanza la onda, a la velocidad c

**La idea clave:** En una dimensión, toda onda es la suma de una que viaja a la derecha y otra a la izquierda.

## Parte 4 · Más dimensiones y autofunciones

Las funciones armónicas, las membranas y los cilindros, y la teoría de Sturm-Liouville que explica por qué funcionan las series.

### 08. Propiedades de las funciones armónicas

Las fórmulas de Green, el valor medio y el principio del máximo, con unicidad y estabilidad del problema de Dirichlet.

- Las fórmulas de Green (a partir del teorema de la divergencia)
- La representación integral de la solución
- La condición de compatibilidad para el problema de Neumann
- El teorema del valor medio
- El principio del máximo
- Unicidad y estabilidad del problema interior de Dirichlet

**Laboratorios**

- El valor medio: mueve un círculo dentro de una región y compara el valor en el centro con el promedio sobre el círculo
- Principio del máximo: deforma el borde de una membrana y mira que el punto más alto siempre queda en el borde
- La condición de Neumann: dibuja el flujo en el borde de un disco y mira su integral; si no es cero, la página muestra que no hay equilibrio y el calor se acumula
- Estabilidad del problema de Dirichlet: cambia un poco los datos del borde y mira la diferencia entre las dos soluciones quedar acotada por la mayor diferencia en el borde
- Caminantes al azar: lanza caminantes con semilla desde un punto hasta que tocan el borde, promedia la temperatura donde salen y mira el promedio acercarse a la solución armónica

**Prácticas**

- Con NumPy, toma una función armónica (por ejemplo eˣ cos y) y calcula numéricamente su promedio sobre círculos de varios radios. Qué observar: que siempre da el valor en el centro, y que con x² + y² no

**La idea clave:** Una función armónica vale en cada punto el promedio de sus valores alrededor, y por eso no tiene máximos interiores.

### 09. Membranas, cilindros y coordenadas separables

Separar variables en dos y tres dimensiones espaciales: membranas rectangulares y circulares y el cilindro.

- La membrana rectangular y sus modos
- La membrana circular: funciones de Bessel (están en Ecuaciones diferenciales ordinarias) y los ceros que dan las frecuencias
- Laplace en un cilindro circular y las funciones modificadas de Bessel
- Laplace en la esfera: los polinomios de Legendre
- Separación en tres dimensiones: superficies de frontera y sistemas de coordenadas
- El determinante de Stäckel, las cuádricas confocales y sus formas degeneradas

**Laboratorios**

- El tambor: elige un modo (m, n) de la membrana circular y mira sus líneas nodales y su frecuencia
- Modos degenerados: en la membrana cuadrada combina dos modos con la misma frecuencia y mira las figuras de Chladni que resultan
- Laplace en la esfera: elige la temperatura del borde como combinación de polinomios de Legendre en cos θ y mira la solución dentro de la esfera, término a término
- Sistemas separables: elige cilíndricas, esféricas o elipsoidales y mira sus superficies coordenadas, las cuádricas confocales y cómo degeneran

**Prácticas**

- Con `scipy.special.jn_zeros`, calcula las frecuencias de los primeros diez modos del tambor circular divididas por la fundamental. Qué observar: que no son múltiplos enteros, y por eso un tambor no suena con una nota tan definida como una cuerda

**La idea clave:** Cada geometría tiene sus coordenadas y sus funciones especiales: Fourier en el rectángulo, Bessel en el círculo, Legendre en la esfera.

### 10. Condiciones de frontera, autofunciones y el problema de Sturm-Liouville

La teoría que explica por qué los senos, los Bessel y los Legendre son ortogonales y sirven como base.

- El problema de Sturm-Liouville regular
- Los autovalores son reales y forman una sucesión que tiende a infinito
- Las autofunciones son ortogonales con un peso
- Desarrollo en serie de autofunciones (la completitud, enunciada; su marco general es el teorema espectral de Análisis funcional)
- El cociente de Rayleigh
- Problemas singulares y la degeneración de autovalores

**Laboratorios**

- Autofunciones con peso: cambia p(x), q(x) y el peso, y mira las primeras autofunciones y sus ceros entrelazados
- El cociente de Rayleigh: dibuja una función de prueba y mira qué tan cerca queda del primer autovalor
- Autovalores con diferencias finitas: aproxima el problema por una matriz, sube su tamaño y mira los primeros autovalores estabilizarse, todos reales y creciendo como n²
- Desarrollo con peso: compara lado a lado el desarrollo de una función en senos y en las autofunciones de un problema con peso, con el error de cada uno al sumar términos

**Prácticas**

- Con NumPy, discretiza −(p u')' = λ w u con diferencias finitas y calcula sus autovalores con `scipy.linalg.eigh`. Qué observar: que la k-ésima autofunción tiene k − 1 ceros, como dice la teoría de Sturm

**La idea clave:** Todo problema de Sturm-Liouville da una base ortogonal de autofunciones: Fourier es solo el caso más simple.

## Parte 5 · Fuentes, Green y transformadas

Problemas con fuentes externas y bordes que cambian, la función de Green y las transformadas para dominios infinitos.

### 11. Problemas no homogéneos

Fuentes de calor y bordes que cambian con el tiempo, y el desarrollo en autofunciones.

- Bordes independientes del tiempo: restar el equilibrio
- Fuentes de calor externas con bordes fijos
- Fuentes y bordes que dependen del tiempo
- El método de desarrollo en autofunciones
- La ecuación de Poisson por autofunciones
- El principio de Duhamel

**Laboratorios**

- Una barra con una resistencia: enciende una fuente de calor en un tramo y mira cómo se forma el nuevo equilibrio
- Borde que oscila: haz variar la temperatura de un extremo con el tiempo y mira cuánto penetra la oscilación en la barra
- Restar el equilibrio: fija temperaturas distintas en los extremos y mira la solución partida en dos, la recta de equilibrio y el transitorio con bordes en cero que se apaga
- Duhamel: aplica una fuente que cambia con el tiempo y mira la solución formarse como suma de las respuestas a fuentes instantáneas que se van añadiendo una a una
- Poisson por autofunciones: pon una carga en un rectángulo y mira los coeficientes del desarrollo calcularse uno a uno, con la solución que se completa

**Prácticas**

- Con SciPy (`solve_ivp` sobre los coeficientes), resuelve el calor con una fuente que se enciende y se apaga, desarrollando en autofunciones. Qué observar: que cada coeficiente cumple una EDO lineal de primer orden independiente de las demás

**La idea clave:** Con fuentes o bordes que cambian, cada coeficiente en la base de autofunciones obedece su propia ecuación ordinaria.

### 12. La función de Green

La respuesta a una fuente puntual, y cómo con ella se resuelven todas las demás.

- El teorema de Green y la idea de la fuente puntual
- La función de Green para la ecuación de Poisson
- La función de Green de un problema de contorno en una dimensión
- La ecuación de Helmholtz y las ondas estacionarias
- El efecto de las condiciones de frontera y las propiedades generales
- El método de las imágenes: el semiplano y el disco

**Laboratorios**

- La fuente puntual: mueve una carga dentro de un disco y mira la función de Green y su imagen reflejada fuera
- Superposición: dibuja una distribución de fuentes y mira cómo la solución es la suma de las respuestas puntuales
- Green en una barra: mueve la fuente puntual en una barra con extremos fijos y mira la función de Green, una tienda con el pico en la fuente, y su simetría al intercambiar x y ξ
- Helmholtz: cambia el número de onda k y mira la respuesta de una cuerda a una fuente fija, que se dispara cada vez que k² toca un autovalor

**Prácticas**

- Con NumPy, construye la función de Green de −u'' = f en [0, 1] con extremos fijos y úsala para resolver con varias f. Qué observar: que la solución por la integral con G coincide con la de `solve_bvp`

**La idea clave:** Si se sabe la respuesta a una fuente puntual, se sabe la respuesta a cualquier fuente: es la función de Green.

### 13. Transformadas integrales y dominios infinitos

La transformada de Fourier para la barra infinita, el núcleo del calor y la transformada de Laplace en el tiempo.

- De la serie a la integral de Fourier
- La transformada de Fourier y sus propiedades
- El calor en la recta: el núcleo del calor y la difusión gaussiana
- La transformada de Laplace en el tiempo (está en Ecuaciones diferenciales ordinarias) aplicada a la barra semiinfinita
- Transformadas de senos y cosenos
- Hacia la teoría moderna: soluciones débiles y espacios de Sobolev, que se apoyan en Análisis funcional

**Laboratorios**

- El núcleo del calor: suelta calor en un punto y mira la gaussiana que se ensancha, y compárala con un paseo al azar de muchas partículas
- Espectro: dibuja una señal y mira su transformada de Fourier, con el ancho de una contra el de la otra
- De la serie a la integral: alarga el período de una función y mira los coeficientes de Fourier apretarse hasta formar una curva continua
- La barra semiinfinita: sube de golpe la temperatura del extremo y mira el perfil con la función error avanzar como √t
- Senos o cosenos: en la semirrecta elige si el borde está fijo o aislado, y mira qué transformada resuelve el problema y cómo cambia la solución

**Prácticas**

- Con `numpy.fft`, resuelve el calor en un intervalo periódico grande multiplicando cada modo por e^(−k²t) y compáralo con la convolución por la gaussiana. Qué observar: que coinciden, y que en el espacio de Fourier la ecuación del calor es solo un decaimiento exponencial por frecuencia

**La idea clave:** La transformada de Fourier convierte derivar en multiplicar, y la ecuación del calor en una ecuación ordinaria para cada frecuencia.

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

---

# Las ecuaciones del calor y de Laplace

*Una barra de cobre con el centro caliente se enfría de una manera que no se elige: cada punto cambia según lo que hacen sus vecinos. Este capítulo deduce esa regla a partir de dos ideas (la energía no se crea de la nada y el calor va de lo caliente a lo frío), la lleva a la placa y al sólido, escribe el laplaciano en otras coordenadas y pregunta qué queda cuando ya no cambia nada.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html.

El material de Matemática está en proceso de curado: puede tener errores.

Calienta una barra de cobre en el medio con un soplete y apártalo. El centro está muy caliente, los extremos no tanto. Un instante después el pico se ha aplanado un poco, y un poco más tarde otro tanto. Nadie decide cómo: en cada punto, la velocidad a la que cambia la temperatura está fijada por lo que pasa justo al lado. La pregunta de este capítulo es cuál es esa regla, y se contesta con una ecuación en derivadas parciales que sirve igual para una placa, para un sólido, para una gota de tinta y para ciertos precios.

*Diagrama: **El fenómeno.** La barra con el centro caliente y tres perfiles de temperatura, en $t=0$ (guiones), $0{,}05$ y $0{,}2$. El color de la barra usa la convención del curso: rojo caliente, azul frío, y el color del fondo para el neutro (la leyenda completa está en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html)). El tiempo va en unidades que se explican en la primera sección.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-diagrama-1))

Se supone lo de [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/09-campos-vectoriales.html) (derivadas parciales, gradiente, divergencia) y que ya sabes qué es una ecuación en derivadas parciales y una condición de borde, como en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html). No se supone física: cada magnitud se presenta con sus unidades.

## La ecuación del calor en una barra: conservación de la energía y la ley de Fourier

> **Imagínalo así.** Una fila de vasos de agua unidos por tubitos finos. El agua pasa del vaso más lleno al menos lleno, tanto más deprisa cuanto mayor es la diferencia. Si un vaso está más lleno que sus dos vecinos, baja; si está más vacío, sube; y lo que un vaso pierde lo gana otro, así que el agua total no cambia salvo por los grifos de los extremos. La temperatura en una barra se comporta así, con energía térmica en lugar de agua.

La barra es delgada y está envuelta en un aislante por los lados, de modo que el calor solo se mueve a lo largo de ella. Su largo es $L$ y su sección tiene área $A$. La incógnita es $u(x,t)$, la temperatura (en °C) en el punto $x$ en el instante $t$.

Necesitamos tres magnitudes. La **densidad** $\rho$ es la masa por volumen (kg/m³). El **calor específico** (*specific heat*) $c$ es la energía que hay que dar a un kilogramo para subirlo un grado (J/(kg·K); un grado kelvin mide lo mismo que un grado Celsius). Con ellas, la energía térmica por unidad de volumen es $c\rho u$ (J/m³), y la del tramo $[a,b]$ es

$$
\begin{gathered}
E(t)=A\int_a^b c\rho\,u(x,t)\,dx\\
\text{(en J)}.
\end{gathered}\tag{2.1}
$$

La tercera es el **flujo de calor** (*heat flux*) $\phi(x,t)$: la energía que atraviesa una sección por unidad de área y de tiempo (W/m²), contada **positiva cuando va hacia la derecha**. También puede haber una **fuente** (*source*) $q(x,t)$, energía que se genera dentro por unidad de volumen y de tiempo (W/m³): una resistencia eléctrica, una reacción química.

La **conservación de la energía** (*conservation of energy*) dice que la energía del tramo cambia solo por lo que entra, lo que sale y lo que se crea dentro. Por la cara izquierda entra $A\,\phi(a,t)$, por la derecha sale $A\,\phi(b,t)$:

$$
\begin{aligned}
\frac{dE}{dt}={}&A\,\phi(a,t)-A\,\phi(b,t)\\
&+A\int_a^b q(x,t)\,dx .
\end{aligned}\tag{2.2}
$$

*Diagrama: **El balance de un tramo.** El flujo $\phi$ positivo va hacia la derecha: en $a$ mete energía y en $b$ la saca. La fuente la crea dentro.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-diagrama-2))

Falta decir cómo se mueve el calor. La **ley de Fourier** (*Fourier's law*) es un hecho experimental: el flujo es proporcional a la pendiente de la temperatura y va en contra de ella,

$$
\phi=-K_0\,\frac{\partial u}{\partial x},\tag{2.3}
$$

con $K_0>0$ la **conductividad térmica** (*thermal conductivity*, W/(m·K)). El signo menos es lo que dice que el calor va de lo caliente a lo frío: si $u$ crece hacia la derecha ($u_x>0$), el flujo apunta a la izquierda.

**Lema 2.1** (una función continua con integral cero en todo tramo es cero). Si $F$ es continua en $(0,L)$ y $\int_a^bF(x)\,dx=0$ para todo $[a,b]\subset(0,L)$, entonces $F\equiv0$.

**Demostración · [Lema 2.1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-lema-nulo).** Supongamos $F(x_0)>0$. Por continuidad hay un tramo $[a,b]$ alrededor de $x_0$ donde $F\ge F(x_0)/2$. Entonces $\int_a^bF\ge (b-a)F(x_0)/2>0$, contra la hipótesis. El caso $F(x_0)<0$ es igual con $-F$.

∎

**Teorema 2.2** (la ecuación del calor en una barra). Sean $c$, $\rho$ y $K_0$ constantes positivas, $q$ continua y $u$ con $u_t$ y $u_{xx}$ continuas. Si [(2.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-balance) vale en todo tramo y se cumple la ley de Fourier [(2.3)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-fourier), entonces

$$
\begin{gathered}
u_t=k\,u_{xx}+Q,\\
k=\frac{K_0}{c\rho},\quad Q=\frac{q}{c\rho}.
\end{gathered}\tag{2.4}
$$

**Demostración · [Teorema 2.2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-calor-1d).** *Idea:* escribir todo el balance como una sola integral sobre el tramo. Como $u_t$ es continua se puede derivar dentro de la integral en [(2.1)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-energia), y por el teorema fundamental del cálculo $\phi(a,t)-\phi(b,t)=-\int_a^b\phi_x\,dx$. Cancelando $A$, el balance queda

$$
\int_a^b\Big(c\rho\,u_t+\phi_x-q\Big)dx=0 .
$$

Con la ley de Fourier, $\phi_x=-K_0u_{xx}$, y el integrando $c\rho u_t-K_0u_{xx}-q$ es continuo. Como la integral es cero en todo tramo, el [Lema 2.1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-lema-nulo) dice que el integrando es cero en todo punto. Dividiendo por $c\rho$ queda [(2.4)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-calor).

∎

El número $k$ es la **difusividad térmica** (*thermal diffusivity*), en m²/s. Dice lo deprisa que se reparte la temperatura, no la energía: un material puede conducir mucho y además guardar mucha energía por grado. El [valor tabulado](https://en.wikipedia.org/wiki/Thermal_diffusivity) para el cobre a 25 °C es $k\approx1{,}11\cdot10^{-4}$ m²/s.

*Diagrama: **El método de las leyes de conservación.** Los seis pasos que acabamos de dar sirven para la energía, para una masa de tinta o para una población. Lo único que cambia de un caso a otro es la última ley, la que dice cómo se mueve la cantidad.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-diagrama-3))

### La barra y la carpa

**Observación 2.3** (La galería). **La barra** (entra aquí; vuelve en los caps. [3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html), [11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html) y [13](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html)): $u_t=k\,u_{xx}$ en $[0,\pi]$ con $k=1$, sin unidades; su versión real es una barra de cobre de 1 m con $k=1{,}11\cdot10^{-4}$ m²/s. **La carpa** (entra aquí; vuelve en los caps. [3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html) y [4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html)): $f(x)=\min(x,\pi-x)$, el dato inicial en forma de tienda de campaña.

Las dos versiones de la barra son la misma con otras unidades. Para una barra de largo $L$ se mide la posición en la unidad $L/\pi$ y el tiempo en la unidad $L^2/(\pi^2k)$; en las nuevas variables, $k=1$. Con 1 m de cobre, la unidad de tiempo es $912{,}8$ s, unos quince minutos. Por ejemplo, $u=e^{-t}\operatorname{sen}x$ resuelve $u_t=u_{xx}$ (deriva y compruébalo): la joroba se desinfla sin cambiar de forma. Llega a la mitad en $t=\ln2$, que en el cobre son 10,55 minutos.

### Sube donde es cóncava hacia arriba

Sin fuente, el signo de $u_t$ es el de $u_{xx}$. Un valle ($u_{xx}>0$) se llena y una cima ($u_{xx}<0$) se aplana. La razón es que $u_{xx}$ compara cada punto con sus vecinos.

**Proposición 2.4** (la segunda derivada mide la distancia al promedio de los vecinos). Si $u$ tiene derivada cuarta continua cerca de $x$, entonces

$$
\begin{aligned}
&\frac{u(x+h)+u(x-h)}{2}-u(x)\\
&\quad=\frac{h^2}{2}u''(x)+O(h^4).
\end{aligned}
$$

**Demostración · [Proposición 2.4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-promedio).** Por Taylor, $u(x\pm h)=u\pm hu'+\tfrac{h^2}{2}u''\pm\tfrac{h^3}{6}u'''+O(h^4)$. Al sumar, los términos impares se cancelan: $u(x+h)+u(x-h)=2u+h^2u''+O(h^4)$. Dividiendo por 2 y restando $u$ sale la fórmula.

∎

*Diagrama: **Concavidad y cambio.** La ecuación del calor mueve cada punto hacia el promedio de sus vecinos: las cimas bajan y los valles suben, tanto más deprisa cuanto más curvado está el perfil.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-diagrama-4))

Fíjate en que una recta inclinada no cambia: en ella cada punto ya es el promedio de sus vecinos, aunque haya calor pasando.

> **Laboratorio interactivo: El balance de energía de un tramo de barra: mueve el tramo y mira el flujo que entra y el que sale**
>
> La barra es $[0,\pi]$ con extremos a 0 y $k=K_0=c\rho=1$. Arranca con la carpa en $t=0{,}1$, donde $u(\pi/2)=1{,}213972$. Lleva el tramo para que contenga el centro y luego para que no lo contenga, y compara $\phi(a)-\phi(b)$ con la variación de energía, que la página mide aparte, derivando la energía en el tiempo. Cambia a «joroba y valle» y elige un tramo por el que pase mucho calor sin que su energía cambie.
>
> Arrastra sobre la primera gráfica para mover el tramo entero. Una flecha que apunta hacia dentro del tramo trae calor; hacia fuera, se lo lleva.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-lab-1

## Barra finita: las condiciones de contorno y su significado físico

La ecuación [(2.4)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-calor) dice cómo cambia cada punto interior, pero no basta. Para una barra hace falta saber cómo empieza, $u(x,0)=f(x)$, y qué pasa en **los dos** extremos. Las **condiciones de contorno** (*boundary conditions*, o de borde) son esa segunda parte.

- **Dirichlet, temperatura fija**: $u(0,t)=T$. El extremo está en contacto con un depósito grande, por ejemplo agua con hielo, que le impone su temperatura y absorbe o entrega el calor que haga falta.
- **Neumann, flujo dado**: se prescribe $\phi$. El caso importante es el extremo **aislado** (*insulated*), sin paso de calor: por la ley de Fourier, $u_x=0$. No es lo mismo que $u=0$: aislar no dice nada sobre la temperatura del extremo.
- **Robin, intercambio con un entorno**: el extremo pierde calor en proporción a la diferencia con el aire o el líquido que lo rodea, que está a temperatura $T$. Es la **ley de enfriamiento de Newton** (*Newton's law of cooling*): el flujo que sale vale $H(u-T)$, con $H>0$ el coeficiente de intercambio.

El signo de la condición de Robin depende del extremo. La **normal exterior** (*outward normal*) $\mathbf n$ apunta fuera de la barra: hacia la izquierda en $x=0$ y hacia la derecha en $x=L$. La derivada en esa dirección, $\partial u/\partial n$, es $-u_x$ a la izquierda y $u_x$ a la derecha, y el flujo que sale es $-K_0\,\partial u/\partial n$ con el signo ya puesto en la definición. Igualando con $H(u-T)$ queda, en los dos extremos, una sola fórmula:

$$
\begin{gathered}
\frac{\partial u}{\partial n}+h\,(u-T)=0,\\
h=\frac{H}{K_0}>0 ,
\end{gathered}\tag{2.5}
$$

es decir, $u_x=h(u-T)$ en $x=0$ y $u_x=-h(u-T)$ en $x=L$. Compruébalo con un extremo derecho más caliente que el entorno: $u_x<0$, la temperatura baja al acercarse a él y el calor sale.

*Diagrama: **Las tres condiciones.** La condición se escribe con la derivada respecto de la normal exterior, y por eso en $x=0$ cambia de signo al escribirla con $u_x$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-diagrama-5))

Hay una cuarta posibilidad, la **periódica**, para una barra cerrada en anillo: no hay extremos y se pide que $u$ y $u_x$ coincidan al cerrar la vuelta. Se estudia en el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html).

Antes de seguir, haz una apuesta: con unos extremos dados, ¿qué perfil tendrá la barra cuando haya pasado mucho tiempo?

> **Laboratorio interactivo: Predice el equilibrio: elige el borde de cada extremo, dibuja tu apuesta de perfil final y mira la barra llegar al suyo**
>
> La barra es $[0,\pi]$ con $k=1$ y sin fuentes. Elige qué pasa en cada extremo (temperatura fija, aislado o perdiendo calor) y su dato, dibuja el perfil que esperas y pulsa «Ver la barra llegar». Empieza con los dos extremos aislados y la carpa. Después prueba dos fijos con temperaturas distintas, uno fijo y otro aislado, y uno que pierde calor. ¿Importa la forma inicial?
>
> Primero apuesta: dibuja con el dedo o el ratón el perfil que crees que quedará al final (o usa los dos deslizadores de la apuesta, que trazan una recta). Después pulsa el botón.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-lab-2

Si te equivocaste en algún caso, mejor: es donde la intuición necesita un teorema. El primero explica qué pasa con los extremos aislados.

**Teorema 2.5** (con los dos extremos aislados se conserva el calor total). Si $u_t=k\,u_{xx}$ en $0<x<L$, $t>0$, con $u_x(0,t)=u_x(L,t)=0$, y $u$, $u_t$, $u_x$, $u_{xx}$ son continuas hasta los extremos, entonces $\int_0^Lu(x,t)\,dx$ no depende de $t$. Con una fuente $Q$, su derivada es $\int_0^LQ\,dx$.

**Demostración · [Teorema 2.5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-conserva).** Derivando dentro de la integral y usando la ecuación y el teorema fundamental del cálculo,

$$
\begin{aligned}
&\frac{d}{dt}\int_0^Lu\,dx\\
&\quad=\int_0^L(k\,u_{xx}+Q)\,dx\\
&\quad=k\big[u_x(L,t)-u_x(0,t)\big]\\
&\qquad+\int_0^LQ\,dx\\
&\quad=\int_0^LQ\,dx .
\end{aligned}
$$

Sin fuente es cero, así que la integral es constante.

∎

Dividida por $L$, esa integral es la **temperatura media**. Si la barra aislada llega a una temperatura uniforme, esa temperatura tiene que ser la media del principio. (Que de verdad llegue a ser uniforme se ve en el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html); el ejercicio 8 da un primer argumento.)

La hipótesis de continuidad «hasta los extremos» no es un adorno: se cumple para $t>0$ con datos razonables, y en $t=0$ basta que $u(x,t)$ tienda a $f(x)$ de modo que la integral también lo haga.

> **Laboratorio interactivo: Una barra que se enfría: dibuja la temperatura inicial, elige los extremos y mira cómo evoluciona**
>
> La carpa con los dos extremos fijos a 0 en $t=1$ vale $u(\pi/2,1)=0{,}468416$. Elige otros datos, o dibuja el tuyo, y mueve el tiempo. Compara los extremos aislados con los fijos, y los mixtos. La segunda gráfica sigue la temperatura del punto medio y la media de la barra.
>
> Arrastra sobre la primera gráfica para dibujar tu propia temperatura inicial.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-lab-3

*Diagrama: **La carpa con dos parejas de extremos.** Con los extremos fijos a 0 el calor sale y todo tiende a 0. Aislados, el calor no sale y el perfil se aplana a la altura $\pi/4\approx0{,}785398$, el promedio de la carpa.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-diagrama-6))

Las soluciones exactas salen de la separación de variables del [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html). Mientras tanto, se pueden obtener con **diferencias finitas** (*finite differences*): se reemplaza la barra por puntos separados $\Delta x$ y el tiempo por saltos $\Delta t$, y las derivadas por cocientes. Con $r=k\,\Delta t/\Delta x^2$, el paso más simple es

$$
u_i^{n+1}=u_i^n+r\,\big(u_{i+1}^n-2u_i^n+u_{i-1}^n\big),
$$

que es la [Proposición 2.4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-promedio) escrita con puntos: cada uno se mueve hacia el promedio de sus vecinos. El valor de $r$ no se puede elegir a placer.

### Práctica (en la terminal): Diferencias finitas en la barra: r = 0,4 y r = 0,6

Usa la carpeta `edp` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html), con el entorno virtual activado. El programa resuelve $u_t=u_{xx}$ en $[0,\pi]$ con extremos a 0, la carpa y 20 tramos, con dos valores de $r$.

```
# Windows
cd $HOME\edp
.venv\Scripts\activate

# macOS y Linux
cd ~/edp
source .venv/bin/activate
```

1. Guarda este programa como `barra.py` en la carpeta.

```
"""La ecuación del calor en una barra con diferencias finitas explícitas, con r = k*dt/dx**2."""
import numpy as np
import matplotlib.pyplot as plt

L, k, tramos = np.pi, 1.0, 20
x = np.linspace(0, L, tramos + 1)
dx = x[1] - x[0]
carpa = np.minimum(x, L - x)

fig, ejes = plt.subplots(1, 2, figsize=(11, 4))
for r, eje in zip((0.4, 0.6), ejes):
    dt = r * dx**2 / k
    u = carpa.copy()
    for paso in range(1, 101):
        u[1:-1] += r * (u[2:] - 2 * u[1:-1] + u[:-2])
        if paso in (20, 50, 100):
            print(f"r = {r}: {paso:3d} pasos (t = {paso * dt:.3f}), máximo |u| = {np.abs(u).max():.6g}")
            eje.plot(x, u, label=f"{paso} pasos")
    eje.plot(x, carpa, "k--", label="inicio")
    eje.set_title(f"r = {r}")
    eje.set_xlabel("x")
    eje.legend()
fig.tight_layout()
plt.savefig("barra.png", dpi=120)
plt.show()
```

2. Ejecútalo.

```
python barra.py
```

En esta máquina imprimió esto y guardó `barra.png`:

```
r = 0.4:  20 pasos (t = 0.197), máximo |u| = 1.07022
r = 0.4:  50 pasos (t = 0.493), máximo |u| = 0.779305
r = 0.4: 100 pasos (t = 0.987), máximo |u| = 0.474183
r = 0.6:  20 pasos (t = 0.296), máximo |u| = 7.30522
r = 0.6:  50 pasos (t = 0.740), máximo |u| = 95394.6
r = 0.6: 100 pasos (t = 1.480), máximo |u| = 1.12178e+12
```

3. Prueba con `r` igual a $0{,}5$ y a $0{,}51$, y con 40 tramos manteniendo $r$.

**Qué observar:** con $r=0{,}4$ el máximo baja, como debe. Con $r=0{,}6$ aparecen oscilaciones de signo alternado que crecen sin fin, y no es un error de programación ni un fenómeno físico: el paso de tiempo es demasiado grande para el esquema. La condición para que sea estable es $r\le\tfrac12$, y la estudia [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

## El calor en 2 y 3 dimensiones con el teorema de la divergencia

El **teorema de la divergencia** (*divergence theorem*) está en [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/12-superficies-stokes-y-gauss.html) (en el plano, el [teorema de Green](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html) en su forma de flujo). Ahora $\Omega$ es una región de $\mathbb R^2$ o $\mathbb R^3$, con borde $\partial\Omega$ y normal exterior $\mathbf n$. La temperatura es $u(\mathbf x,t)$ y el flujo es un vector $\boldsymbol\phi$: la energía que atraviesa una superficie con normal $\mathbf n$, por unidad de área y de tiempo, es $\boldsymbol\phi\cdot\mathbf n$. La ley de Fourier en varias dimensiones es

$$
\boldsymbol\phi=-K_0\,\nabla u,\tag{2.6}
$$

el calor va por donde la temperatura baja más deprisa, perpendicular a las isotermas. Para una región $D$ cualquiera dentro de $\Omega$, el balance es

$$
\begin{aligned}
&\frac{d}{dt}\int_Dc\rho\,u\,dV\\
&\quad=-\oint_{\partial D}\boldsymbol\phi\cdot\mathbf n\,dS\\
&\qquad+\int_Dq\,dV .
\end{aligned}\tag{2.7}
$$

El signo menos está porque $\mathbf n$ apunta hacia fuera: $\boldsymbol\phi\cdot\mathbf n>0$ es calor que se va.

*Diagrama: **El balance en una región.** Las flechas son el flujo $-K_0\nabla u$ en el borde de $D$: van de la mancha caliente a la fría, y solo lo que cruza $\partial D$ cambia la energía de dentro.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-diagrama-7))

**Teorema 2.6** (la ecuación del calor en el plano y en el espacio). Sean $c,\rho,K_0$ constantes positivas, $q$ continua y $u$ con $u_t$ y sus segundas derivadas continuas en $\Omega$. Si [(2.7)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-balance3) vale en toda bola $D$ contenida en $\Omega$ y se cumple [(2.6)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-fourier3), entonces

$$
u_t=k\,\Delta u+Q,\tag{2.8}
$$

donde $\Delta u=u_{x_1x_1}+\dots+u_{x_dx_d}$ es el **laplaciano** (*Laplacian*, también escrito $\nabla^2u$) en dimensión $d=2$ o $3$.

**Demostración · [Teorema 2.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-calor-3d).** *Idea:* convertir la integral de borde en una de volumen y usar que la región es cualquiera. Por el teorema de la divergencia, $\oint_{\partial D}\boldsymbol\phi\cdot\mathbf n\,dS=\int_D\nabla\cdot\boldsymbol\phi\,dV=-K_0\int_D\Delta u\,dV$. Derivando dentro de la integral de la izquierda, [(2.7)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-balance3) queda $\int_D\big(c\rho\,u_t-K_0\Delta u-q\big)dV=0$. El integrando $F$ es continuo. Si $F(\mathbf x_0)>0$, hay una bola $D$ alrededor de $\mathbf x_0$ donde $F\ge F(\mathbf x_0)/2$, y su integral sería positiva; igual si $F(\mathbf x_0)<0$. Luego $F\equiv0$.

∎

La [Proposición 2.4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-promedio) tiene su versión aquí: $\Delta u$ compara el valor en un punto con el promedio en un círculo o una esfera pequeños a su alrededor (el [cap. 8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html) lo hace preciso). Las condiciones de borde son las mismas con $\partial u/\partial n$: $u=T$, $\partial u/\partial n=0$ o $\partial u/\partial n+h(u-T)=0$ sobre $\partial\Omega$.

> **Laboratorio interactivo: El calor en una placa: pinta una región caliente, pon un contorno y compara el flujo neto con la variación de energía**
>
> La placa es $[0,\pi]^2$ con el borde aislado, dividida en $40\times40$ celdas. Arrastra el contorno o pinta calor y frío, y luego pulsa «Dejar correr». Las flechas muestran hacia dónde pasa el calor a través de cada lado. Comprueba que el flujo neto hacia dentro coincide siempre con la variación de energía, y que la energía de toda la placa no cambia. Con un contorno alrededor de la mancha caliente, ¿qué signo tiene el neto?
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-lab-4

En este laboratorio la igualdad es exacta, no aproximada: cada celda intercambia calor con sus vecinas, y lo que una pierde lo gana otra, así que al sumar las de dentro solo sobrevive lo que cruza el contorno. Es el mismo mecanismo que hay detrás del teorema de la divergencia, y el que usan los métodos de **volúmenes finitos** (*finite volume methods*).

## El laplaciano en coordenadas cilíndricas y esféricas

Un tubo, un tambor o un planeta no se describen bien con $x$, $y$, $z$. Hay que escribir $\Delta$ en las coordenadas que siguen la forma del dominio. En el plano son las **polares** $(r,\theta)$, con $x=r\cos\theta$, $y=r\operatorname{sen}\theta$. En el espacio, las **cilíndricas** $(r,\theta,z)$ añaden la altura; las **esféricas** $(r,\theta,\varphi)$ usan la distancia al origen $r$, el ángulo $\theta$ medido desde el eje $z$ y la longitud $\varphi$, con $x=r\operatorname{sen}\theta\cos\varphi$, $y=r\operatorname{sen}\theta\operatorname{sen}\varphi$, $z=r\cos\theta$. La letra $\theta$ cambia de oficio entre cilíndricas y esféricas; la convención de las esféricas es la del [cap. 9](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/09-tres-o-mas-variables.html).

*Diagrama: **Tres sistemas.** Polares y cilíndricas comparten el ángulo del plano; en las esféricas, $\theta$ se mide desde el eje y $\varphi$ da la vuelta.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-diagrama-8))

**Teorema 2.7** (el laplaciano en polares, cilíndricas y esféricas). Sea $u$ con segundas derivadas continuas. Fuera del origen (polares), del eje $z$ (cilíndricas y esféricas):

$$
\begin{gathered}
\Delta u=u_{rr}+\frac1r u_r+\frac1{r^2}u_{\theta\theta}\\
\text{(polares)},
\end{gathered}\tag{2.9}
$$

$$
\begin{aligned}
\Delta u={}&u_{rr}+\frac1r u_r\\
&+\frac1{r^2}u_{\theta\theta}+u_{zz}\\
&\text{(cilíndricas)},
\end{aligned}\tag{2.10}
$$

$$
\begin{aligned}
\Delta u={}&u_{rr}+\frac2r u_r\\
&+\frac1{r^2}u_{\theta\theta}\\
&+\frac{\cot\theta}{r^2}u_\theta\\
&+\frac{u_{\varphi\varphi}}{r^2\operatorname{sen}^2\theta}\\
&\text{(esféricas)}.
\end{aligned}\tag{2.11}
$$

**Demostración · [Teorema 2.7](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-polares).** **Polares.** De $r^2=x^2+y^2$ y $\tan\theta=y/x$ salen $r_x=\cos\theta$, $r_y=\operatorname{sen}\theta$, $\theta_x=-\operatorname{sen}\theta/r$, $\theta_y=\cos\theta/r$. Por la regla de la cadena,

$$
\begin{gathered}
u_x=\cos\theta\,u_r-\frac{\operatorname{sen}\theta}{r}u_\theta,\\
u_y=\operatorname{sen}\theta\,u_r+\frac{\cos\theta}{r}u_\theta .
\end{gathered}
$$

Se aplica otra vez la misma regla: $u_{xx}=\cos\theta\,\partial_r(u_x)-\frac{\operatorname{sen}\theta}{r}\partial_\theta(u_x)$. Las dos derivadas son $\partial_r(u_x)=\cos\theta\,u_{rr}+\frac{\operatorname{sen}\theta}{r^2}u_\theta-\frac{\operatorname{sen}\theta}{r}u_{r\theta}$ y $\partial_\theta(u_x)=-\operatorname{sen}\theta\,u_r+\cos\theta\,u_{r\theta}-\frac{\cos\theta}{r}u_\theta-\frac{\operatorname{sen}\theta}{r}u_{\theta\theta}$. Al juntarlas,

$$
\begin{aligned}
u_{xx}={}&\cos^2\theta\,u_{rr}\\
&-\frac{2\operatorname{sen}\theta\cos\theta}{r}u_{r\theta}\\
&+\frac{\operatorname{sen}^2\theta}{r^2}u_{\theta\theta}+\frac{\operatorname{sen}^2\theta}{r}u_r\\
&+\frac{2\operatorname{sen}\theta\cos\theta}{r^2}u_\theta .
\end{aligned}
$$

El mismo cálculo para $u_{yy}$ da

$$
\begin{aligned}
u_{yy}={}&\operatorname{sen}^2\theta\,u_{rr}\\
&+\frac{2\operatorname{sen}\theta\cos\theta}{r}u_{r\theta}\\
&+\frac{\cos^2\theta}{r^2}u_{\theta\theta}+\frac{\cos^2\theta}{r}u_r\\
&-\frac{2\operatorname{sen}\theta\cos\theta}{r^2}u_\theta .
\end{aligned}
$$

Al sumar, los términos cruzados se cancelan y $\cos^2+\operatorname{sen}^2=1$: queda [(2.9)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-polares).

**Cilíndricas.** $z$ no interviene en el cambio de $(x,y)$, así que solo se añade $u_{zz}$: [(2.10)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-cilindricas).

**Esféricas.** Llamemos $s=r\operatorname{sen}\theta$ a la distancia al eje, de modo que $(s,\varphi,z)$ son cilíndricas y

$$
\begin{aligned}
\Delta u={}&\big(u_{zz}+u_{ss}\big)+\frac1s u_s\\
&+\frac1{s^2}u_{\varphi\varphi}.
\end{aligned}
$$

Ahora, en el semiplano $(z,s)$, los números $r,\theta$ son **polares**: $z=r\cos\theta$, $s=r\operatorname{sen}\theta$. Aplicando [(2.9)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-polares) a ese plano, $u_{zz}+u_{ss}=u_{rr}+\frac1ru_r+\frac1{r^2}u_{\theta\theta}$. Y de la regla de la cadena anterior (con $s$ en el papel de $y$), $u_s=\operatorname{sen}\theta\,u_r+\frac{\cos\theta}{r}u_\theta$, luego $\frac1su_s=\frac1ru_r+\frac{\cot\theta}{r^2}u_\theta$. Sumando todo sale [(2.11)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#eq:edp02-esfericas).

∎

Los términos con $1/r$ no son un capricho: un círculo más lejano es más largo, y el flujo que sale de un anillo crece con $r$ aunque $u_r$ no cambie.

**Ejemplo 2.8** (dos soluciones radiales). Si $u$ solo depende de $r$, en el plano $\Delta u=u_{rr}+u_r/r=\frac1r(r\,u_r)_r$. Por tanto $\Delta u=0$ fuera del origen da $r\,u_r=B$, es decir $u=A+B\ln r$. En el espacio, $\Delta u=\frac1{r^2}(r^2u_r)_r$, y sale $u=A+B/r$. La misma ecuación tiene soluciones distintas según la dimensión.

> **Laboratorio interactivo: El laplaciano en otras coordenadas: elige una función y mira la suma de sus términos en polares, cilíndricas o esféricas**
>
> La calculadora deriva numéricamente en las coordenadas elegidas y muestra cada término, su suma y el laplaciano calculado en cartesianas, que deben coincidir. Empieza con $e^x\cos y$: los tres términos polares no son cero y aun así suman cero. Compara $\ln$ y $1/r$ en cilíndricas y esféricas, y mira qué término carga con el peso cerca del eje.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-lab-5

## Temperatura de equilibrio y la ecuación de Laplace

Si las fuentes y las condiciones de borde no dependen del tiempo, suele ocurrir que, pasado mucho tiempo, la temperatura deje de cambiar. Una **temperatura de equilibrio** (*steady state*, o estado estacionario) es una solución con $u_t=0$:

$$
-\Delta u=\frac{Q}{k}\quad\text{en }\Omega .\tag{2.12}
$$

Es la **ecuación de Poisson** (*Poisson equation*). Sin fuentes queda la **ecuación de Laplace** (*Laplace equation*), $\Delta u=0$, y sus soluciones se llaman **armónicas** (*harmonic functions*). En el equilibrio, $\Delta u=0$ dice que cada punto ya es el promedio de sus vecinos: nada lo empuja.

En una barra sin fuente la ecuación es $u''=0$, así que $u=\alpha+\beta x$: **todo equilibrio sin fuentes en una dimensión es una recta**. Los extremos fijan $\alpha$ y $\beta$.

| Extremo izquierdo | Extremo derecho | Equilibrio en $[0,L]$ |
|---|---|---|
| $u=T_1$ | $u=T_2$ | $T_1+(T_2-T_1)\,x/L$ |
| $u=T_1$ | aislado | $T_1$ |
| aislado | $u=T_2$ | $T_2$ |
| aislado | aislado | la media de $f$ |
| Robin $(h_1,T_1)$ | Robin $(h_2,T_2)$ | $T_1+\beta/h_1+\beta x$, con $\beta=\dfrac{T_2-T_1}{L+1/h_1+1/h_2}$ |

Los casos con un solo Robin salen de la última fila: si el otro extremo es fijo, se quita su término $1/h$; si es aislado, $u$ es constante e igual a la temperatura del extremo que no lo es.

**Ejemplo 2.9** (tres equilibrios). (a) En $[0,\pi]$ con $u(0)=20$ y $u(\pi)=80$, $u=20+60x/\pi$, y en $x=\pi/4$ vale $35$. (b) En $[0,1]$ con $u(0)=0$ y $u'(1)+h(u(1)-3)=0$: $u=\beta x$ con $\beta=3h/(1+h)$. Con $h=1$, $u(1)=1{,}5$: el extremo no llega a la temperatura del entorno, $3$, porque el calor que recibe por Robin tiene que salir por la izquierda. (c) La carpa con los dos extremos aislados tiende a su media, $\pi/4\approx0{,}785398$.

*Diagrama: **Rectas de equilibrio.** El dato inicial solo importa en el caso aislado, donde fija la altura de la horizontal. En los demás, el equilibrio lo dictan los extremos.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-diagrama-9))

Observa el caso (b) y compara con el laboratorio 2: con un solo extremo que deja pasar calor, la media inicial se olvida. Solo cuando el calor no puede salir ni entrar queda memoria del principio.

### No todo problema tiene equilibrio

Con extremos aislados y una fuente, el [Teorema 2.5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-conserva) dice que la media sube o baja a razón de $\frac1L\int Q$. Si $\int Q\ne0$, no hay equilibrio: el calor se acumula. En general vale lo siguiente.

**Proposición 2.10** (compatibilidad del problema de Neumann). Si $-\Delta u=Q/k$ en $\Omega$ con $\partial u/\partial n=g$ en $\partial\Omega$, con $u$ de clase $C^2$ hasta el borde de un dominio acotado y de borde suave, entonces

$$
\int_\Omega Q\,dV+k\oint_{\partial\Omega}g\,dS=0 .
$$

**Demostración · [Proposición 2.10](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-compatibilidad).** Por el teorema de la divergencia, $\int_\Omega\Delta u\,dV=\oint_{\partial\Omega}\nabla u\cdot\mathbf n\,dS=\oint_{\partial\Omega}g\,dS$. Por la ecuación, el lado izquierdo es $-\frac1k\int_\Omega Q\,dV$. Multiplicando por $k$ e igualando queda la fórmula.

∎

Con $Q=0$ pide $\oint g\,dS=0$: lo que entra por el borde tiene que salir. Y aunque exista, la solución de Neumann no es única: si $u$ es solución, $u+\text{constante}$ también. En el problema de evolución la constante la fija la media inicial. Que no haya más soluciones que esas, y que el problema de Dirichlet tenga una sola, se demuestra en el [cap. 8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html). Cómo calcularlas en un rectángulo y en un disco, en el [cap. 5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html).

## La difusión fuera de la física: tintas, poblaciones y precios

La deducción solo usó dos cosas: algo que se conserva y un flujo que va de donde hay más a donde hay menos. Por eso la misma ecuación aparece en sitios sin temperatura.

**Tinta.** La concentración $c$ de una sustancia que se difunde cumple el balance con $J=-D\nabla c$, la **ley de Fick** (*Fick's law*, 1855), con $D$ el **coeficiente de difusión** (*diffusion coefficient*). El resultado es $c_t=D\,\Delta c$, la ecuación del calor con otra letra. El mismo fenómeno visto desde las partículas es el **movimiento browniano** (*Brownian motion*), que Einstein relacionó con la difusión en 1905 y que está en [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/11-movimiento-browniano.html).

**Poblaciones.** Si $n$ es la densidad de animales que se mueven al azar y además se reproducen, la ley de conservación lleva una fuente: $n_t=D\,\Delta n+r\,n$ (Skellam, 1951). Con una reproducción que se frena, $r\,n(1-n)$, aparece la ecuación de **Fisher-KPP** (1937), que tiene frentes que avanzan. Es la primera ecuación de **reacción-difusión** (*reaction-diffusion*).

**Precios.** La ecuación de **Black-Scholes** (1973), que da el precio teórico de una opción financiera bajo sus supuestos, se convierte en la ecuación del calor con un cambio de variables. El tema está en [Finanzas cuantitativas](https://aaramirez.github.io/finanzas-cuantitativas/temario.html); aquí no hay consejo de inversión.

*Diagrama: **Una ecuación, tres lecturas.** Cambia qué es la incógnita y qué es la constante; las campanas que se ensanchan son las mismas.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#02-diagrama-10))

Las diferencias importan. El calor en este modelo se propaga a velocidad infinita: una mancha en un extremo se nota, aunque de modo inapreciable, en toda la barra enseguida. Es una propiedad del modelo, no de la materia, y contrasta con las ondas del [cap. 6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html), que viajan a velocidad finita. El núcleo del calor del [cap. 13](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html) la hace explícita.

> **En la práctica.** **Dónde se usa hoy.** La simulación térmica de circuitos integrados y de edificios resuelve $u_t=k\,\Delta u+Q$ en geometrías reales, donde no hay fórmula. Lo habitual son **elementos finitos** (*finite elements*), con bibliotecas abiertas como [FEniCS](https://fenicsproject.org/), [deal.II](https://www.dealii.org/) o [FreeFEM](https://freefem.org/), y volúmenes finitos, como en [OpenFOAM](https://www.openfoam.com/). En imágenes, aplicar un **desenfoque gaussiano** (*Gaussian blur*) equivale a resolver la ecuación del calor sobre los tonos, la idea de fondo del [espacio de escalas](https://en.wikipedia.org/wiki/Scale_space).

## Ejercicios

**Ejercicio 2.1** ★☆☆. En la barra de cobre de 1 m, $u=e^{-t}\operatorname{sen}x$ (en unidades sin dimensión). ¿En cuántos minutos la amplitud baja a la cuarta parte?

**Pista.** La unidad de tiempo es $912{,}8$ s.

**Solución.** $e^{-t}=1/4$ da $t=\ln4=1{,}386294$. En segundos, $1{,}386294\cdot912{,}8\approx1265$, unos $21{,}1$ minutos: el doble de lo que tarda en llegar a la mitad (10,55).

**Ejercicio 2.2** ★☆☆. Comprueba que $u=e^{-t}\operatorname{sen}x+\tfrac13e^{-9t}\operatorname{sen}3x$ resuelve $u_t=u_{xx}$ con extremos a 0, y describe qué término queda al cabo de $t=1$.

**Pista.** Cada sumando resuelve la ecuación y la ecuación es lineal y homogénea.

**Solución.** $(e^{-n^2t}\operatorname{sen}nx)_t=-n^2e^{-n^2t}\operatorname{sen}nx=(e^{-n^2t}\operatorname{sen}nx)_{xx}$, y ambos se anulan en $0$ y $\pi$. En $t=1$ el primero tiene amplitud $e^{-1}=0{,}367879$ y el segundo $\tfrac13e^{-9}\approx4{,}1\cdot10^{-5}$: solo queda el primero.

**Ejercicio 2.3** ★☆☆. En el equilibrio con $u(0)=20$, $u(\pi)=80$, halla el flujo en cada punto y su sentido.

**Pista.** $\phi=-K_0u_x$.

**Solución.** $u=20+60x/\pi$, luego $\phi=-K_0\cdot60/\pi$, constante y negativo: el calor va hacia la izquierda, de 80 a 20. Que sea constante es lo que dice el equilibrio: en cada tramo entra lo mismo que sale.

**Ejercicio 2.4** ★★☆. Deduce el equilibrio de la última fila de la tabla: $u''=0$ en $(0,L)$ con Robin $(h_1,T_1)$ a la izquierda y $(h_2,T_2)$ a la derecha.

**Pista.** Con $u=\alpha+\beta x$, usa $u'(0)=h_1(u(0)-T_1)$ y $u'(L)=-h_2(u(L)-T_2)$.

**Solución.** La primera da $\beta=h_1(\alpha-T_1)$, o $\alpha=T_1+\beta/h_1$. La segunda, $\beta=-h_2(\alpha+\beta L-T_2)$, es decir $\beta/h_2=T_2-T_1-\beta/h_1-\beta L$. Despejando, $\beta=(T_2-T_1)/(L+1/h_1+1/h_2)$.

**Ejercicio 2.5** ★★☆. Estudia $u_t=u_{xx}+Q(x)$ en $(0,\pi)$ con extremos aislados para $Q=1$ y para $Q=\cos x$.

**Pista.** Calcula la media de $u$ con el [Teorema 2.5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-conserva).

**Solución.** Con $Q=1$, la media crece como $\bar u(0)+t$: no hay equilibrio, y la compatibilidad falla porque $\int_0^\pi1\,dx=\pi\ne0$. Con $Q=\cos x$, $\int_0^\pi\cos x\,dx=0$: la media se conserva y los equilibrios son $-v''=\cos x$, o sea $v=\cos x+C$, que cumple $v'(0)=v'(\pi)=0$. La constante $C$ es la media inicial, porque $\int_0^\pi\cos x=0$.

**Ejercicio 2.6** ★★☆. Halla el equilibrio radial sin fuentes (a) entre dos circunferencias de radios 1 y 2, a temperaturas 1 y 0; (b) entre dos esferas con los mismos radios y temperaturas. ¿Cuánto vale en $r=1{,}5$ en cada caso?

**Pista.** Usa el [Ejemplo 2.8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-ej-armonicas).

**Solución.** (a) $u=A+B\ln r$ con $u(1)=1$, $u(2)=0$: $u=1-\ln r/\ln2$, y en $1{,}5$ vale $0{,}415037$. (b) $u=A+B/r$: $u=2/r-1$, y en $1{,}5$ vale $1/3$. En el espacio la temperatura cae más deprisa cerca de la superficie interior.

**Ejercicio 2.7** ★★☆. Una barra de sección variable $A(x)>0$ tiene flujo total $A(x)\phi(x)$. Deduce su ecuación y halla el equilibrio sin fuentes si $A=(1+x)^2$, $u(0)=0$, $u(1)=1$.

**Pista.** El balance es $\frac{d}{dt}\int_a^bc\rho Au=A(a)\phi(a)-A(b)\phi(b)$.

**Solución.** Como en el [Teorema 2.2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-calor-1d), $c\rho A\,u_t+(A\phi)_x=0$, así que $u_t=\dfrac kA(A\,u_x)_x$. En equilibrio $(1+x)^2u'=B$, de donde $u=C-B/(1+x)$. Las condiciones dan $u=2-\dfrac{2}{1+x}=\dfrac{2x}{1+x}$. No es una recta: el flujo total es constante y en la parte ancha basta menos pendiente.

**Ejercicio 2.8** ★★★. Con extremos aislados y sin fuente, sea $m$ la media y $V(t)=\int_0^L(u-m)^2dx$. Demuestra que $V'=-2k\int_0^Lu_x^2\,dx\le0$ y concluye que $V$ solo deja de bajar cuando $u$ es constante.

**Pista.** Deriva dentro de la integral, usa la ecuación e integra por partes.

**Solución.** $m$ es constante por el [Teorema 2.5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html#edp02-conserva). Entonces $V'=\int_0^L2(u-m)u_t\,dx=2k\int_0^L(u-m)u_{xx}\,dx=2k\big[(u-m)u_x\big]_0^L-2k\int_0^Lu_x^2\,dx$. El corchete es cero porque $u_x=0$ en los extremos. Así $V'\le0$, y $V'=0$ en un instante solo si $u_x\equiv0$, es decir si $u$ es constante (entonces igual a $m$). Para saber que $V$ tiende a 0 hace falta un argumento más, que da el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html).

## Con la IA

### Prompt para la IA: Revisa mi balance

```
Voy a deducir la ecuación de una cantidad que se conserva (energía, tinta, coches en una carretera). Pídeme, de a uno, qué se conserva, sus unidades, el flujo y su signo, la fuente y la ley del flujo. Señala el primer paso que no esté justificado sin darme la solución.
```

### Prompt para la IA: Signos en los extremos

```
Descríbeme una barra con extremos distintos (aislado, fijo, que pierde o gana calor por convección) y pídeme que escriba las condiciones con la normal exterior en cada extremo. Corrige mis signos con un caso numérico concreto.
```

## La idea clave

La energía no aparece ni desaparece y el calor va de lo caliente a lo frío: con eso basta para escribir $u_t=k\,\Delta u+Q$. El laplaciano compara cada punto con sus vecinos, así que la temperatura se mueve hacia el promedio y, cuando ya no puede acercarse más, queda una solución de Laplace o de Poisson que dictan las condiciones de borde. **La ecuación del calor dice que la temperatura sube donde el perfil es cóncavo hacia arriba: el calor va de lo caliente a lo frío.**

## Pruébate

### Pruébate

- **¿Por qué lleva un signo menos la ley de Fourier?**
  Respuesta: Porque el calor va de lo caliente a lo frío: el flujo apunta en contra de la pendiente de la temperatura.
- **¿Qué condición escribe un extremo aislado? ¿Y en qué se distingue de la temperatura cero?**
  Respuesta: $u_x=0$ (no hay flujo); $u=0$ fija la temperatura y deja pasar el calor que haga falta.
- **En $x=0$, ¿qué signo tiene la condición de Robin con $u_x$?**
  Respuesta: $u_x=h(u-T)$, porque la normal exterior apunta a la izquierda.
- **¿Qué se conserva con los dos extremos aislados y sin fuente?**
  Respuesta: La integral de $u$, o sea la temperatura media.
- **¿Cómo son los equilibrios sin fuentes en una barra?**
  Respuesta: Rectas $\alpha+\beta x$.
- **¿Por qué el problema de Neumann tiene soluciones solo si se cumple una condición?**
  Respuesta: En equilibrio, lo que entra por el borde más lo que se crea tiene que salir: $\int Q+k\oint g=0$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué pasa con la ecuación del calor si la conductividad depende de la temperatura?
   Pista: busca «nonlinear heat equation».
2. ¿Por qué la ley de Fourier predice que una perturbación se nota al instante en toda la barra, y qué modelos la corrigen?
   Pista: busca «Cattaneo equation».
3. ¿Qué unidades tiene el coeficiente de intercambio $H$ y de qué depende en la convección de aire?
   Pista: busca «heat transfer coefficient».
4. ¿Cómo se deduce la ecuación de la continuidad de un fluido y en qué se parece a la de la energía?
   Pista: busca «continuity equation».
5. ¿Qué es la ecuación de Fokker-Planck?
   Pista: busca «Fokker–Planck equation».

## Para saber más

### Para saber más

- [Heat equation](https://en.wikipedia.org/wiki/Heat_equation) · la ecuación, su deducción y sus propiedades, en inglés
- [Thermal conduction](https://en.wikipedia.org/wiki/Thermal_conduction) · la ley de Fourier y la conducción, en inglés
- [Thermal diffusivity](https://en.wikipedia.org/wiki/Thermal_diffusivity) · la tabla de difusividades de materiales, en inglés
- [Del in cylindrical and spherical coordinates](https://en.wikipedia.org/wiki/Del_in_cylindrical_and_spherical_coordinates) · el laplaciano y otros operadores en varias coordenadas, en inglés
- [Robin boundary condition](https://en.wikipedia.org/wiki/Robin_boundary_condition) · la condición mixta y sus usos, en inglés
- [Fick's laws of diffusion](https://en.wikipedia.org/wiki/Fick%27s_laws_of_diffusion) · la difusión de materia, en inglés
- [Fisher's equation](https://en.wikipedia.org/wiki/Fisher%27s_equation) · reacción-difusión en una población, en inglés
- [Joseph Fourier en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Fourier/) · su vida y la memoria de 1807 sobre el calor, en inglés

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

---

# La solución de D'Alembert y el método de características

*Da un tirón en mitad de una cuerda muy larga: la joroba se parte en dos que se alejan sin deformarse. Este capítulo demuestra que en una dimensión toda onda es la suma de una que va a la derecha y otra que va a la izquierda, escribe la solución con una sola fórmula, mide qué datos deciden lo que pasa en un punto y sigue el rebote de las ondas en los extremos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html.

El material de Matemática está en proceso de curado: puede tener errores.

Sujeta una cuerda muy larga, apártala en el centro y suéltala. La joroba no se apaga como el calor ni se queda quieta: se parte en **dos jorobas de la mitad de altura** que corren en sentidos opuestos, cada una con la forma original. Si una llega a un poste donde la cuerda está atada, regresa del revés. Todo eso cabe en una fórmula que no usa series, escrita por d'Alembert en 1747 para la cuerda.

La ecuación es la de **ondas** (*wave equation*), deducida en el [cap. 6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html):

$$
u_{tt}=c^2\,u_{xx},\tag{7.1}
$$

donde $u(x,t)$ es el desplazamiento vertical (en metros) del punto $x$ en el instante $t$ y $c>0$ es la velocidad de la onda, en metros por segundo: en una cuerda con tensión $T$ y masa por unidad de longitud $\mu$, $c=\sqrt{T/\mu}$. Los colores de las figuras son los de la [leyenda del cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html): azul grueso la solución, guiones grises el dato, azul lo que va a la derecha, naranja lo que va a la izquierda.

## Cuerda infinita: la solución general de D'Alembert

> **Imagínalo así.** Dos personas caminan por un andén en sentidos contrarios, cada una con un cartel. Lo que ves en cada punto es la suma de los dos carteles que pasan por allí. Ninguna de las dos cambia su cartel mientras camina: solo cambia dónde está. La cuerda hace lo mismo con dos «formas viajeras».

El [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html) resolvió el **transporte** (*transport*) $u_t+c\,u_x=0$: la solución es $u=F(x-ct)$, constante a lo largo de las rectas $x-ct=\text{cte}$, las **características** (*characteristics*). La ecuación de ondas tiene dos familias de características, $x-ct=\text{cte}$ y $x+ct=\text{cte}$, y su solución general usa las dos.

**Observación 7.1** (La galería). **El transporte** (entró en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html)) es $u_t+c\,u_x=0$ con $c=2$ y $u(x,0)=e^{-x^2}$. Aquí vuelve como las dos mitades de una onda: cada una resuelve un transporte, una con velocidad $+2$ y la otra con $-2$.

*Diagrama: **Una joroba que se parte en dos.** Cuerda con $c=2$ y dato gaussiano, soltada desde el reposo. Cada mitad tiene altura $\tfrac12$ y viaja con su velocidad sin deformarse.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-diagrama-1))

**Teorema 7.2** (solución general de la ecuación de ondas). Las funciones $u\in C^2(\mathbb R^2)$ que cumplen [(7.1)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-onda) son exactamente

$$
\begin{gathered}
u(x,t)\\{}=F(x-ct)+G(x+ct),\\
F,G\in C^2(\mathbb R).
\end{gathered}
$$

**Demostración · [Teorema 7.2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-general).** *Idea:* en coordenadas que siguen a las dos familias de características la ecuación se vuelve «la derivada mixta es cero».

Si $u$ tiene esa forma, $u_{tt}=c^2(F''+G'')=c^2u_{xx}$. Para el recíproco, cambia de variables con $\xi=x-ct$ y $\eta=x+ct$, y define $v(\xi,\eta)=u(x,t)$, o sea $v(\xi,\eta)=u\big(\tfrac{\xi+\eta}2,\tfrac{\eta-\xi}{2c}\big)$, que es $C^2$ en todo el plano. Por la [regla de la cadena](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html),

$$
\begin{gathered}
u_x=v_\xi+v_\eta,\\
u_t=c\,(v_\eta-v_\xi),\\
u_{xx}=v_{\xi\xi}+2v_{\xi\eta}+v_{\eta\eta},\\
u_{tt}=c^2\,(v_{\xi\xi}-2v_{\xi\eta}+v_{\eta\eta}).
\end{gathered}
$$

Restando, $u_{tt}-c^2u_{xx}=-4c^2\,v_{\xi\eta}$. Luego $v_{\xi\eta}=0$ en todo el plano. Entonces $\partial_\eta(v_\xi)=0$: en cada recta $\xi=\text{cte}$, $v_\xi$ no depende de $\eta$, así que $v_\xi(\xi,\eta)=h(\xi)$ con $h\in C^1$. Sea $F(\xi)=\int_0^\xi h(s)\,ds$, de clase $C^2$. La función $v-F(\xi)$ tiene derivada en $\xi$ nula en todo el plano, así que solo depende de $\eta$: $v-F(\xi)=G(\eta)$, con $G\in C^2$. Volviendo a $x,t$ queda $u=F(x-ct)+G(x+ct)$.

∎

Las dos funciones no son únicas, pero casi: se puede sumar una constante a $F$ y restarla a $G$. La misma cuenta se puede leer como el **método de características** de primer orden. La ecuación se factoriza, $(\partial_t-c\,\partial_x)(\partial_t+c\,\partial_x)u=0$: si $w=u_t+c\,u_x$, entonces $w_t-c\,w_x=0$, así que $w$ es constante en cada recta $x+ct=\text{cte}$. Del mismo modo $u_t-c\,u_x$ es constante en cada recta $x-ct=\text{cte}$. Estas dos combinaciones se llaman **invariantes de Riemann** (*Riemann invariants*): cada una viaja por su familia de características.

**Proposición 7.3** (regla del paralelogramo). Sean $P,Q,R,S$ los vértices de un paralelogramo del plano $(x,t)$ cuyos lados son características: $PQ$ y $RS$ de la familia $x-ct$, y $PR$ y $QS$ de la familia $x+ct$. Para toda solución como la del [Teorema 7.2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-general),

$$
u(P)+u(S)=u(Q)+u(R).
$$

**Demostración · [Proposición 7.3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-paralelogramo).** Escribe cada punto con sus coordenadas $(\xi,\eta)=(x-ct,x+ct)$. Como $PQ$ tiene $\xi$ constante, $P=(\xi_1,\eta_1)$ y $Q=(\xi_1,\eta_2)$; de igual modo $R=(\xi_2,\eta_1)$ y $S=(\xi_2,\eta_2)$. Como $u=F(\xi)+G(\eta)$, los dos miembros valen $F(\xi_1)+F(\xi_2)+G(\eta_1)+G(\eta_2)$.

∎

*Diagrama: **Las dos familias de características.** $F$ no cambia sobre las rectas azules y $G$ sobre las naranjas. En cualquier paralelogramo de lados característicos, las esquinas opuestas suman lo mismo.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-diagrama-2))

La regla dice que basta conocer $u$ en tres vértices para saber el cuarto. No aparece ninguna derivada, así que sirve también cuando $F$ y $G$ tienen esquinas.

## El problema de Cauchy y la fórmula de D'Alembert

Para fijar una sola solución hay que dar dos datos en $t=0$ (la ecuación es de segundo orden en el tiempo): la forma inicial $f$ y la **velocidad inicial** (*initial velocity*) $g$:

$$
\begin{gathered}
u(x,0)=f(x),\quad u_t(x,0)=g(x),\\
x\in\mathbb R .
\end{gathered}
$$

Es el **problema de Cauchy** (*Cauchy problem*) de la recta.

**Teorema 7.4** (fórmula de D'Alembert). Sean $f\in C^2(\mathbb R)$ y $g\in C^1(\mathbb R)$. El problema de Cauchy de [(7.1)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-onda) tiene exactamente una solución $u\in C^2$, y es

$$
\begin{gathered}
u(x,t)=\\
\tfrac12\big[f(x-ct)+f(x+ct)\big]\\
+\frac{1}{2c}\int_{x-ct}^{x+ct}g(s)\,ds .
\end{gathered}\tag{7.2}
$$

**Demostración · [Teorema 7.4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-dalembert).** *Idea:* los dos datos son dos ecuaciones para las dos funciones $F$ y $G$.

Por [Teorema 7.2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-general), toda solución es $u=F(x-ct)+G(x+ct)$. Los datos piden

$$
\begin{gathered}
F(x)+G(x)=f(x),\\
-c\,F'(x)+c\,G'(x)=g(x).
\end{gathered}
$$

La segunda, integrada de $0$ a $x$, dice $G(x)-F(x)=\frac1c\int_0^xg+K$ con $K$ constante. Despejando junto con la primera,

$$
\begin{gathered}
F(x)=\tfrac12f(x)-\tfrac1{2c}\int_0^xg-\tfrac K2,\\
G(x)=\tfrac12f(x)+\tfrac1{2c}\int_0^xg+\tfrac K2 .
\end{gathered}
$$

Al sumar $F(x-ct)+G(x+ct)$ las constantes se cancelan y las dos integrales se unen en $\int_{x-ct}^{x+ct}g$. Así, si hay solución, es [(7.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-formula). Existe porque estas $F$ y $G$ son de clase $C^2$ (la integral de $g\in C^1$ lo es) y cumplen las dos condiciones.

∎

Cuidado con el factor $\frac{1}{2c}$: lleva la velocidad de la onda, y olvidarlo da un resultado con unidades equivocadas, porque $g$ son metros por segundo y $\int g$ es metros al cuadrado por segundo.

**Teorema 7.5** (dependencia continua de los datos). Sean $u_1,u_2$ las soluciones con datos $(f_1,g_1)$ y $(f_2,g_2)$, y supón que $|f_1-f_2|\le\alpha$ y $|g_1-g_2|\le\beta$ en toda la recta. Entonces, para todo $x$ y $t\ge0$,

$$
|u_1(x,t)-u_2(x,t)|\le\alpha+t\,\beta .
$$

**Demostración · [Teorema 7.5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-estable).** Resta las dos fórmulas [(7.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-formula). La media de las diferencias de $f$ es a lo sumo $\alpha$, y la integral, sobre un intervalo de largo $2ct$, es a lo sumo $2ct\beta$, que dividido por $2c$ da $t\beta$.

∎

Con existencia, unicidad y dependencia continua, el problema está **bien planteado** (*well-posed*) en el sentido del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html), para cada intervalo finito de tiempo: compara con el ejemplo de Hadamard, donde un dato pequeño producía una respuesta enorme. Con $g=0$, la diferencia nunca supera la de los datos.

**Observación 7.6** (La galería). **El pulso** (entra aquí) es $f(x)=\cos^2(\pi x/2)$ si $|x|<1$ y $0$ fuera, con $c=1$: una joroba de ancho $2$ y altura $1$. Con $g=0$, $u(2;\,1{,}5)=\tfrac12\big(f(0{,}5)+f(3{,}5)\big)=0{,}25$.

Este pulso tiene una letra pequeña: $f$ y $f'$ son continuas, pero $f''$ salta en $x=\pm1$. La fórmula [(7.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-formula) tiene sentido y $u$ es $C^1$, pero en las cuatro rectas $x\pm ct=\pm1$ no hay segunda derivada: **no es una solución clásica**. Lo mismo pasa con un triángulo o con un bloque: la fórmula da la respuesta razonable, una **solución débil** (*weak solution*), idea que el [cap. 13](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/13-transformadas-integrales.html) introduce.

> **Laboratorio interactivo: Dos pulsos que viajan: dibuja el desplazamiento inicial y mira cómo se parte en dos mitades que se alejan**
>
> Arriba, el dato y la solución; abajo, las dos mitades $\tfrac12f(x\mp ct)$. Elige un perfil o dibújalo con el dedo (la velocidad inicial es cero). Arranca con el pulso de la galería en $x=2$, $t=1{,}5$: la lectura da $u=0{,}25$. Con la gaussiana, $c=2$, $t=1$ y $x=3$, da la mitad del transporte, $0{,}183940$. Con el bloque, fíjate en que las esquinas viajan sin suavizarse.
>
> Dibuja tu propio dato en la gráfica de arriba.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-lab-1

### La velocidad inicial: una huella que no se va

Si $f=0$, queda solo el segundo término. Con $g=1$ en $|x|<1$ (un golpe plano) y $c=1$,

$$
u(x,t)=\tfrac12\,\big|[x-t,x+t]\cap[-1,1]\big|,
$$

la mitad de la longitud de la parte del intervalo que cae dentro del golpe. En el centro, $u(0,t)=t$ hasta $t=1$ y después vale $1$ para siempre; en $x=2$, $t=2$, vale $0{,}5$. A diferencia de los pulsos de desplazamiento, el golpe deja una **meseta** (*plateau*) detrás del frente.

> **Laboratorio interactivo: Un golpe en la cuerda infinita: velocidad inicial en un tramo y desplazamiento cero**
>
> Arriba, la cuerda; abajo, las dos ondas $F(x-ct)$ y $G(x+ct)$ que la suman. Arranca con $g_0=1$ en $|x|<1$, $c=1$, $t=2$ y $x=2$: $u=0{,}5$. Anima y mira cómo se ensancha la meseta. Cambia $a$, $g_0$ y $c$ y comprueba que su altura es $\frac1{2c}\int g=a\,g_0/c$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-lab-2

Cada onda, por sí sola, es un escalón que no vuelve a cero: lo que se ve es su suma. En el ejercicio [Ejercicio 7.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-ejr-6) se prueba que la meseta final vale siempre $\frac1{2c}\int_{-\infty}^\infty g$.

## Dominio de dependencia y región de influencia: la velocidad finita

La fórmula [(7.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-formula) solo mira el intervalo $[x-ct,\,x+ct]$.

**Definición 7.7** (dominio de dependencia y región de influencia). El **dominio de dependencia** (*domain of dependence*) del punto $(x,t)$ es el intervalo $[x-ct,\,x+ct]$ del eje inicial: los datos fuera de él no cambian $u(x,t)$. La **región de influencia** (*region of influence*) de un intervalo $[a,b]$ de datos es el conjunto de $(x,t)$, $t\ge0$, con $a-ct\le x\le b+ct$.

*Diagrama: **Las dos caras de la misma regla.** Arriba, los datos que ve un punto: un triángulo de características. Abajo, los puntos a los que llega un tramo de datos: un abanico que se abre a velocidad $c$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-diagrama-3))

> **Laboratorio interactivo: Dominio de dependencia: elige un punto y cambia los datos fuera de su intervalo**
>
> Toca el plano $(x,t)$ o usa los deslizadores. La joroba naranja es un cambio en los datos, que puedes mover y aplicar al desplazamiento o a la velocidad. Arranca con la joroba fuera del dominio de $(2;\,1{,}5)$: $u=0{,}25$, sin cambio. Acércala y mira cuándo empieza a notarse. Con el desplazamiento, ¿cambia algo si la pones en el centro del intervalo?
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-lab-3

Cuidado con un matiz que el laboratorio deja ver: el desplazamiento $f$ solo cuenta en los **dos extremos** del intervalo, mientras que la velocidad $g$ cuenta en **todo** él.

El teorema siguiente lo dice sin usar la fórmula: su prueba usa solo la energía y vale también con extremos, como veremos. La **energía** (*energy*) de un tramo, con $\mu=1$ (la densidad es $\tfrac12(u_t^2+c^2u_x^2)$, cinética más elástica; ver [cap. 6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html)), no puede crecer dentro del «cono» que se estrecha a velocidad $c$.

**Teorema 7.8** (desigualdad de energía en el cono). Sea $u\in C^2$ solución de [(7.1)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-onda) para $t\ge0$. Fija $(x_0,t_0)$ y sea, para $0\le t\le t_0$,

$$
e(t)=\frac12\int_{l(t)}^{r(t)}\big(u_t^2+c^2u_x^2\big)\,dx,
$$

con $l(t)=x_0-c(t_0-t)$ y $r(t)=x_0+c(t_0-t)$. Entonces $e(t)\le e(0)$. En particular, si $u(\cdot,0)$ y $u_t(\cdot,0)$ se anulan en $[x_0-ct_0,x_0+ct_0]$, entonces $u=0$ en todo el triángulo de vértice $(x_0,t_0)$.

**Demostración · [Teorema 7.8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-cono).** *Idea:* por cada lado inclinado la energía sale, o como mucho no cambia; nunca entra.

Los extremos se mueven con $l'=c$ y $r'=-c$. Derivando la integral con límites móviles y usando $u_{tt}=c^2u_{xx}$,

$$
\begin{aligned}
e'(t)&=c^2\int_{l}^{r}\big(u_t\,u_{xx}\\
&\qquad\qquad+u_x\,u_{tx}\big)\,dx\\
&\;-\tfrac c2\,\big(u_t^2+c^2u_x^2\big)\Big|_{x=r}\\
&\;-\tfrac c2\,\big(u_t^2+c^2u_x^2\big)\Big|_{x=l}.
\end{aligned}
$$

El integrando es la derivada en $x$ de $u_t\,u_x$, así que la integral vale $c^2\big[u_t u_x\big]_l^r$. Agrupando lo de cada extremo,

$$
\begin{aligned}
e'(t)&=-\tfrac c2\,\big(u_t-c\,u_x\big)^2\Big|_{x=r}\\
&\;-\tfrac c2\,\big(u_t+c\,u_x\big)^2\Big|_{x=l}\ \le0 .
\end{aligned}
$$

Luego $e$ no crece. Si $u$ y $u_t$ se anulan en la base, $u_x=0$ allí y $e(0)=0$; como $e\ge0$, $e(t)=0$ para todo $t\le t_0$. Entonces $u_t=u_x=0$ en el triángulo (funciones continuas con integral de cuadrados nula), y como $u=0$ en la base y cada punto se une con la base por un segmento vertical dentro del triángulo, $u=0$.

∎

*Diagrama: **El cono de energía.** En cada instante se cuenta la energía del tramo que queda dentro del triángulo. Los lados se cierran tan deprisa que ninguna onda puede colarse desde fuera.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-diagrama-4))

La consecuencia es la **velocidad finita de propagación** (*finite speed of propagation*): una perturbación en $[a,b]$ no llega a $x>b$ antes del instante $(x-b)/c$. Contrasta con el calor, cuyo modelo reparte la temperatura al instante por toda la barra ([cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html)). Otra diferencia: un pulso de desplazamiento pasa y la cuerda vuelve a reposo, pero el golpe deja huella. En tres dimensiones una perturbación breve pasa y no deja huella (principio de Huygens); en una y en dos, la velocidad inicial deja una.

### Práctica (en la terminal): Implementar D'Alembert con velocidad inicial y animarla

Se usa la carpeta `edp` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html), con su entorno virtual. Actívalo.

```
# Windows
cd $HOME\edp
.venv\Scripts\activate

# macOS y Linux
cd ~/edp
source .venv/bin/activate
```

1. Guarda este programa como `dalembert.py` en la carpeta. La cuerda tiene un pulso de desplazamiento en $|x|<1$ y un golpe en $3<x<4$, con $c=2$; se mira lo que pasa en $x=7$. La integral de $g$ se calcula una vez, en una malla fina.

```
import sys

import matplotlib.pyplot as plt
import numpy as np
from matplotlib.animation import FuncAnimation, PillowWriter
from scipy.integrate import cumulative_trapezoid

sys.stdout.reconfigure(encoding="utf-8")
c = 2.0                                     # velocidad de la onda

def f(x):                                   # desplazamiento inicial: un pulso en |x| < 1
    return np.where(np.abs(x) < 1, np.cos(np.pi * x / 2) ** 2, 0.0)

def g(x):                                   # velocidad inicial: un golpe en 3 < x < 4
    return np.where((x > 3) & (x < 4), 1.0, 0.0)

# G(x) = integral de g desde -30 hasta x, calculada una sola vez en una malla fina
malla = np.linspace(-30, 30, 600_001)
G = cumulative_trapezoid(g(malla), malla, initial=0)

def u(x, t):                                # fórmula de D'Alembert
    ondas = (f(x - c * t) + f(x + c * t)) / 2
    golpe = (np.interp(x + c * t, malla, G) - np.interp(x - c * t, malla, G)) / (2 * c)
    return ondas + golpe

print("El punto x = 7:")
for t in (1.0, 1.5, 1.75, 2.0, 3.0, 3.5, 4.5):
    print(f"  t = {t:<4}  u = {float(u(7.0, t)):.4f}")
ts = np.arange(0, 5, 0.001)
quieto = np.abs(u(7.0, ts)) < 1e-6
print(f"Primer instante en que se mueve: t = {ts[~quieto][0]:.3f}  (distancia 3 / c = {3 / c})")

# Comprobación independiente: diferencias finitas con c*dt/dx = 1
dx = 0.01
dt = dx / c
x = np.arange(-1500, 2001) * dx             # de -15 a 20
antes = f(x)
ahora = antes.copy()
ahora[1:-1] = (antes[2:] + antes[:-2]) / 2 + dt * g(x)[1:-1]
for _ in range(round(3.5 / dt) - 1):
    sig = np.zeros_like(x)
    sig[1:-1] = ahora[2:] + ahora[:-2] - antes[1:-1]
    antes, ahora = ahora, sig
i = np.argmin(np.abs(x - 7))
print(f"Diferencias finitas en x = 7, t = 3,5: {ahora[i]:.4f}")

# Animación
xs = np.linspace(-9, 15, 1200)
fig, ax = plt.subplots(figsize=(9, 3.2))
linea, = ax.plot(xs, u(xs, 0), lw=2)
ax.plot(7, 0, "ko")
punto, = ax.plot(7, 0, "ro")
ax.set_ylim(-0.2, 1.1)
ax.set_xlabel("x")

def cuadro(t):
    linea.set_ydata(u(xs, t))
    punto.set_data([7], [float(u(7.0, t))])
    ax.set_title(f"t = {t:.2f}")
    return linea, punto

anim = FuncAnimation(fig, cuadro, frames=np.arange(0, 5.01, 0.05), interval=60)
anim.save("dalembert.gif", writer=PillowWriter(fps=16))
cuadro(3.5)
plt.savefig("dalembert.png", dpi=120)
plt.show()
```

2. Ejecútalo. Tarda menos de un minuto y escribe `dalembert.gif`.

```
python dalembert.py
```

En esta máquina imprimió:

```
El punto x = 7:
  t = 1.0   u = 0.0000
  t = 1.5   u = 0.0000
  t = 1.75  u = 0.1250
  t = 2.0   u = 0.2500
  t = 3.0   u = 0.2500
  t = 3.5   u = 0.7500
  t = 4.5   u = 0.2500
Primer instante en que se mueve: t = 1.501  (distancia 3 / c = 1.5)
Diferencias finitas en x = 7, t = 3,5: 0.7500
```

**Qué observar:** el punto $x=7$ no se mueve hasta $t=1{,}5$, lo que tarda el golpe (a distancia $3$) en llegar a velocidad $c=2$; el pulso, a distancia $6$, llega en $t=3$ y se va. El golpe deja una meseta de altura $\frac1{2c}\int g=\tfrac14$. Cambia `c` y predice antes de correr.

## Cuerda semiinfinita: reflexiones con extremo fijo y libre

Ahora la cuerda ocupa $x\ge0$ y tiene un extremo en $x=0$. Puede estar **fijo** (*fixed end*, $u(0,t)=0$) o **libre** (*free end*, $u_x(0,t)=0$: un anillo que desliza sin roce). Antes de ver la teoría, manda un pulso contra cada uno.

> **Laboratorio interactivo: Reflexión: manda un pulso hacia un extremo fijo y hacia uno libre, y compara el que regresa**
>
> Las dos cuerdas reciben el mismo pulso viajando hacia la izquierda. A la izquierda de la pared, a guiones, está la extensión imaginaria que la explica. Pulsa «Lanzar el pulso», elige una forma asimétrica (el diente de sierra) y mira en qué orden regresan sus partes.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-lab-4

La idea es un truco: inventar una cuerda **entera** cuya mitad derecha sea la nuestra y que cumpla el extremo por simetría. Si el dato es **impar** ($f(-x)=-f(x)$), la solución sigue siendo impar y vale $0$ en $x=0$. Si es **par** ($f(-x)=f(x)$), la solución es par y su pendiente en $x=0$ es $0$.

**Teorema 7.9** (reflexiones por extensión impar y par). Sean $f\in C^2[0,\infty)$ y $g\in C^1[0,\infty)$. **Extremo fijo:** si $f(0)=f''(0)=0$ y $g(0)=0$, el problema $u_{tt}=c^2u_{xx}$ en $x>0$, $t>0$, con $u(0,t)=0$, tiene una única solución $C^2$; es la de [(7.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-formula) con las extensiones impares $\tilde f,\tilde g$. **Extremo libre:** si $f'(0)=0$ y $g'(0)=0$, el problema con $u_x(0,t)=0$ tiene una única solución $C^2$; es la de [(7.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-formula) con las extensiones pares.

**Demostración · [Teorema 7.9](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-semi).** *Existencia.* En el caso impar, $\tilde f(x)=-f(-x)$ para $x<0$. En $0$ sus valores empalman porque $f(0)=0$; la primera derivada es par y empalma sola; la segunda es impar y solo es continua si $f''(0)=0$. Así $\tilde f\in C^2(\mathbb R)$. Análogamente $\tilde g\in C^1(\mathbb R)$ porque $g(0)=0$. En el caso par, $\tilde f(x)=f(-x)$: la primera derivada es impar y pide $f'(0)=0$; la segunda es par y empalma; para $\tilde g$ pide $g'(0)=0$.

Sea $\tilde u$ la solución de D'Alembert en toda la recta. Si el dato es impar, $-\tilde u(-x,t)$ también resuelve la ecuación con los mismos datos; por la unicidad de [Teorema 7.4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-dalembert), es igual a $\tilde u$, o sea $\tilde u$ es impar y $\tilde u(0,t)=0$. Si el dato es par, $\tilde u(-x,t)$ resuelve lo mismo, así que $\tilde u$ es par y $\tilde u_x(0,t)=0$. La restricción a $x\ge0$ es la solución.

*Unicidad.* La diferencia $w$ de dos soluciones tiene datos nulos. Fija $(x_0,t_0)$ con $x_0\ge0$ y repite [Teorema 7.8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-cono) en el tramo $[\max(0,x_0-c(t_0-t)),\,x_0+c(t_0-t)]$. Mientras el extremo izquierdo sea $0$ está quieto, y su término es $-c^2u_t\,u_x$ en $x=0$: vale cero porque $w_t(0,t)=0$ (fijo) o $w_x(0,t)=0$ (libre). Así la energía no crece tampoco, y empezando en $0$ es siempre $0$.

∎

Las condiciones de **compatibilidad** (*compatibility conditions*) no son un capricho: si $u$ es $C^2$ hasta la esquina y $u(0,t)=0$, entonces $u_t(0,0)=0$ y $u_{tt}(0,0)=0$, o sea $g(0)=0$ y $c^2f''(0)=0$. Si no se cumplen, la fórmula sigue dando la solución salvo en la característica que sale de la esquina.

Para $x\ge0$ y $t>x/c$ (el pie izquierdo $x-ct$ cae del lado imaginario) las fórmulas quedan, fijo y libre,

$$
\begin{gathered}
u=\frac{f(x+ct)-f(ct-x)}{2}\\
\qquad+\frac1{2c}\int_{ct-x}^{x+ct}g,\\[6pt]
u=\frac{f(x+ct)+f(ct-x)}{2}\\
\qquad+\frac1{2c}\Big(\int_0^{x+ct}g\\
\qquad\qquad+\int_0^{ct-x}g\Big).
\end{gathered}
$$

*Diagrama: **Impar o par.** El mismo dato, extendido de dos maneras. La copia invertida fuerza $u(0)=0$; la copia sin invertir fuerza pendiente cero.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-diagrama-5))

*Diagrama: **Rebote en tres instantes.** El extremo fijo devuelve el pulso **invertido**; el libre lo devuelve sin invertir, y al pasar por la pared alcanza el doble de altura.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-diagrama-6))

*Diagrama: **D'Alembert con extremos.** Extender el dato según el tipo de extremo, comprobar la compatibilidad, aplicar la fórmula y restringir.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-diagrama-7))

## El método de características aplicado a la cuerda finita

Una cuerda de largo $L$ con los dos extremos fijos pide el truco en ambos lados: impar respecto de $0$ e impar respecto de $L$. Las dos simetrías juntas dan una extensión impar de **período $2L$**: reflejar dos veces es trasladar $2L$.

**Observación 7.10** (La galería). **La cuerda** (entró en el [cap. 6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html)) es $u_{tt}=c^2u_{xx}$ en $[0,\pi]$ con $c=1$ y extremos fijos; el dato típico es pulsada en $p$ con altura $1$. Allí se resolvió por modos; aquí, por ondas que rebotan.

*Diagrama: **La extensión impar y periódica.** La cuerda real es el tramo sombreado; fuera de él hay copias, alternando el signo.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-diagrama-8))

**Teorema 7.11** (cuerda finita por imágenes). Sean $f\in C^2[0,L]$ y $g\in C^1[0,L]$ con $f(0)=f(L)=f''(0)=f''(L)=0$ y $g(0)=g(L)=0$, y $\tilde f,\tilde g$ sus extensiones impares de período $2L$. Entonces [(7.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-formula) con $\tilde f,\tilde g$ da la única solución $C^2$ del problema con $u(0,t)=u(L,t)=0$, y tiene período $2L/c$ en el tiempo.

**Demostración · [Teorema 7.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-finita).** Las condiciones hacen que $\tilde f\in C^2(\mathbb R)$ y $\tilde g\in C^1(\mathbb R)$, como en [Teorema 7.9](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-semi). Como los datos son impares respecto de $0$ y respecto de $L$ (por la periodicidad, $\tilde f(L+s)=\tilde f(s-L)=-\tilde f(L-s)$), la solución hereda las dos simetrías, así que $u(0,t)=u(L,t)=0$. La unicidad es la de la sección siguiente. Para el período: $\tilde f(x\pm ct)$ no cambia al sumar $2L/c$ a $t$. Para la integral, al cambiar $t$ por $t+2L/c$ el intervalo crece $2L$ por cada lado, y la integral de $\tilde g$ (impar, período $2L$) sobre cualquier intervalo de largo $2L$ es cero.

∎

**Proposición 7.12** (medio período después, la imagen al revés). En las condiciones de [Teorema 7.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-finita), $u(x,t+L/c)=-u(L-x,t)$.

**Demostración · [Proposición 7.12](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-medio).** Por periodicidad, $\tilde f(y-L)=\tilde f(y+L)$, y por imparidad respecto de $L$, $\tilde f(L+s)=-\tilde f(L-s)$. Con $y=x-ct$ se obtiene $\tilde f(x-ct-L)=-\tilde f\big((L-x)+ct\big)$, y $\tilde f(x+ct+L)=-\tilde f\big((L-x)-ct\big)$: la media de las dos es la de $(L-x,t)$ cambiada de signo. Para la integral, desplaza el límite inferior $2L$ (no cambia nada, porque la integral de un período es cero), de modo que el intervalo es $[x-ct+L,\;x+ct+L]$, y sustituye $s=L+y$: $\int_{x-ct}^{x+ct}\tilde g(L+y)\,dy=-\int_{x-ct}^{x+ct}\tilde g(L-y)\,dy$, que es $-\int_{L-x-ct}^{L-x+ct}\tilde g$.

∎

En el plano $(x,t)$ las características rebotan en las paredes como bolas de billar, cambiando de signo en cada rebote fijo.

*Diagrama: **Billar de características.** Cada rebote fijo invierte el signo; dos rebotes (tiempo $2L/c$) devuelven todo a su sitio.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-diagrama-9))

Eso coincide con los modos del [cap. 6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html): por la fórmula $\operatorname{sen}nx\cos nct=\tfrac12\big(\operatorname{sen}n(x-ct)+\operatorname{sen}n(x+ct)\big)$, cada modo es una pareja de ondas viajeras, y la suma de todos es $\tfrac12(\tilde f(x-ct)+\tilde f(x+ct))$. Para la cuerda pulsada, $f$ tiene una esquina: la fórmula vale (es la serie de senos, que converge uniformemente), pero la solución **no es clásica**, porque la esquina viaja.

> **Laboratorio interactivo: La cuerda finita por imágenes: extiende el dato de forma impar y periódica y sigue el pulso**
>
> Arriba, la recta extendida con las dos ondas viajeras; abajo, la cuerda real, que es lo que queda entre las paredes. Arranca pulsada en $p=\pi/2$, con energía $2/\pi=0{,}636620$. Mueve $t$ hasta $\pi$ y compara con $t=0$. Prueba $p=0{,}25\pi$ y el pulso estrecho, y sigue sus rebotes. La lectura comprueba que medio período después aparece la imagen invertida.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-lab-5

**Ejemplo 7.13** (la cuerda pulsada en el centro). Con $c=1$ y $p=\pi/2$, por [Proposición 7.12](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-medio) $u(x,\pi)=-f(\pi-x)=-f(x)$: la forma invertida. En $t=\pi/2$, las ondas son $\tilde f(x\mp\pi/2)$; las dos se cancelan punto a punto, $u\equiv0$: la cuerda pasa plana, con toda la energía en movimiento. En $t=2\pi$ todo vuelve a empezar.

## Unicidad por estimaciones de energía para la cuerda finita

El [cap. 6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html) probó que la energía total de la cuerda se conserva con extremos fijos o libres y dedujo la unicidad. Aquí se hace lo mismo como **estimación** (*estimate*): una desigualdad que además acota la solución cuando hay una fuerza externa o el extremo es elástico. Sea $F(x,t)$ una fuerza por unidad de masa:

$$
\begin{gathered}
u_{tt}=c^2u_{xx}+F,\\
E(t)=\tfrac12\int_0^L\big(u_t^2+c^2u_x^2\big)\,dx .
\end{gathered}
$$

**Teorema 7.14** (estimación de la energía). Sea $u\in C^2([0,L]\times[0,\infty))$ solución de la ecuación con fuente continua $F$ y, en cada extremo, $u=0$ o $u_x=0$. Entonces

$$
\begin{gathered}
\sqrt{E(t)}\le\sqrt{E(0)}\\
\qquad+\frac1{\sqrt2}\int_0^t\|F(\cdot,s)\|\,ds,\\
\|F(\cdot,s)\|^2=\int_0^LF(x,s)^2\,dx .
\end{gathered}
$$

**Demostración · [Teorema 7.14](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-energia).** Derivando dentro de la integral, usando la ecuación e integrando por partes,

$$
\begin{aligned}
E'(t)&=\int_0^L\big(u_t\,u_{tt}\\
&\qquad\quad+c^2u_x\,u_{xt}\big)\,dx\\
&=c^2\big[u_t\,u_x\big]_0^L\\
&\qquad+\int_0^Lu_t\,F\,dx .
\end{aligned}
$$

El corchete es cero en los extremos fijos ($u_t=0$) y libres ($u_x=0$). Por [Cauchy-Schwarz](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html) y $\int u_t^2\le2E$, $E'\le\sqrt{2E}\,\|F\|$. Como $E$ puede anularse, para cada $\varepsilon>0$ se deriva $\sqrt{E+\varepsilon}$:

$$
\big(\sqrt{E+\varepsilon}\big)'=\frac{E'}{2\sqrt{E+\varepsilon}}\le\frac{\|F\|}{\sqrt2}.
$$

Se integra entre $0$ y $t$ y se toma $\varepsilon\to0$.

∎

**Corolario 7.15** (unicidad y dependencia continua). Con extremos fijos o libres, dos soluciones $C^2$ con la misma fuente y los mismos datos coinciden. Con extremos fijos, si $w=u_1-u_2$ tiene la misma $F$, entonces $|w(x,t)|\le\sqrt{2L\,E_w(0)}/c$.

**Demostración · [Corolario 7.15](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-unica).** La diferencia $w$ resuelve la ecuación sin fuente con los mismos bordes. Por [Teorema 7.14](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-energia), $E_w(t)\le E_w(0)$. Si los datos coinciden, $E_w(0)=0$, así que $w_t=w_x=0$ y $w$ es constante, igual a $w(\cdot,0)=0$. Para la cota, con $w(0,t)=0$ es $w(x,t)=\int_0^xw_x$, así que $|w|\le\sqrt L\,\big(\int_0^Lw_x^2\big)^{1/2}\le\sqrt L\,\sqrt{2E_w(t)}/c$.

∎

Con un extremo **elástico** (Robin), $u_x(0,t)=h\,u(0,t)$ y $u_x(L,t)=-h\,u(L,t)$ con $h\ge0$, el corchete ya no es cero, pero lo compensa la energía del resorte: la cantidad $E_h=E+\tfrac{c^2h}{2}\big(u(0,t)^2+u(L,t)^2\big)$ cumple $E_h'=\int u_tF$. La misma prueba da la estimación para $E_h$ y la unicidad. Con $h<0$ el resorte daría energía y el argumento se rompe.

*Diagrama: **Probar unicidad con energía.** Restar, derivar la energía de la diferencia y comprobar que el término de borde no la deja crecer.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#07-diagrama-10))

Las ondas viajeras dan otra lectura. Con $u=F_1(x-ct)+G(x+ct)$, un cálculo directo da

$$
u_t^2+c^2u_x^2=2c^2\big(F_1'^2+G'^2\big),
$$

así que la energía de la recta es $c^2\int(F_1'^2+G'^2)\,dx$: la de la onda derecha más la de la izquierda, sin términos cruzados, y constante porque cada una solo se traslada. Para el pulso de la galería, $E=\tfrac12\int f'^2=\pi^2/8=1{,}233701$: cada mitad que se aleja lleva $\pi^2/16$.

> **En la práctica.** **Ondas que rebotan sirven para medir.** Un [reflectómetro en el dominio del tiempo](https://en.wikipedia.org/wiki/Time-domain_reflectometer) (*time-domain reflectometer*, TDR) manda un pulso de voltaje por un cable y escucha el eco: el extremo abierto devuelve el pulso con el mismo signo y un cortocircuito lo devuelve invertido, y el retraso dice a qué distancia está el fallo. Es la reflexión par e impar de este capítulo. La [sísmica de reflexión](https://en.wikipedia.org/wiki/Reflection_seismology) y el ultrasonido usan el mismo principio (ecos con retraso) en más dimensiones. Y en música, la [síntesis por guía de ondas digital](https://en.wikipedia.org/wiki/Digital_waveguide_synthesis) (*digital waveguide synthesis*) simula una cuerda con dos líneas de retardo que llevan la onda derecha y la izquierda: D'Alembert en código. Los esquemas numéricos explícitos deben respetar el dominio de dependencia, la [condición CFL](https://en.wikipedia.org/wiki/Courant%E2%80%93Friedrichs%E2%80%93Lewy_condition) (de Courant, Friedrichs y Lewy), que estudia [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

## Ejercicios

**Ejercicio 7.1** ★☆☆. Resuelve $u_{tt}=4u_{xx}$ en la recta con $u(x,0)=\operatorname{sen}x$ y $u_t(x,0)=0$. Escribe la respuesta como producto.

**Pista.** Aplica D'Alembert y la suma de senos.

**Solución.** $u=\tfrac12\big(\operatorname{sen}(x-2t)+\operatorname{sen}(x+2t)\big)=\operatorname{sen}x\cos2t$.

**Ejercicio 7.2** ★☆☆. Con $c=1$, $f=0$ y $g(x)=e^{-x^2}$, escribe $u(x,t)$ con la función error y halla el límite de $u(0,t)$ cuando $t\to\infty$.

**Pista.** $\int_0^ze^{-s^2}ds=\tfrac{\sqrt\pi}{2}\operatorname{erf}z$.

**Solución.** $u=\tfrac{\sqrt\pi}{4}\big(\operatorname{erf}(x+t)-\operatorname{erf}(x-t)\big)$. En $x=0$, $u(0,t)=\tfrac{\sqrt\pi}2\operatorname{erf}t\to\sqrt\pi/2=0{,}886227$, que es $\frac12\int g$.

**Ejercicio 7.3** ★★☆. Con el pulso de la galería, $g=0$ y $c=1$, halla $u(0,t)$ para $t\ge0$ y di desde qué instante es nulo.

**Pista.** Usa $f(-t)=f(t)$.

**Solución.** $u(0,t)=\tfrac12\big(f(-t)+f(t)\big)=f(t)=\cos^2(\pi t/2)$ si $t<1$, y $0$ desde $t=1$. El centro queda quieto después de que las dos mitades se han ido.

**Ejercicio 7.4** ★★☆. En la semirrecta $x\ge0$ con extremo fijo, $c=1$, $g=0$ y $f(x)=$ el pulso de la galería centrado en $x=3$. Calcula $u(1,3)$. ¿Y con extremo libre?

**Pista.** Los pies son $x+ct=4$ y $ct-x=2$.

**Solución.** Los dos pies están en el borde del pulso centrado en $3$: $f(4)=\cos^2(\pi/2)=0$ y $f(2)=0$, así que $u(1,3)=0$ en los dos casos. En $u(1,2)$, en cambio, los pies son $3$ y $1$: $f(3)=1$, $f(1)=0$, y da $\tfrac12$ (fijo o libre), porque en ese instante la onda reflejada todavía no ha llegado.

**Ejercicio 7.5** ★★☆. La cuerda de la galería se pulsa en el centro. Usando las imágenes, halla $u(\pi/2,t)$ para $0\le t\le\pi$.

**Pista.** $f(x)=2x/\pi$ a la izquierda del centro y simétrica a la derecha.

**Solución.** $u(\pi/2,t)=\tfrac12\big(\tilde f(\pi/2-t)+\tilde f(\pi/2+t)\big)$. La extensión cumple $\tilde f(\pi/2-t)=\tilde f(\pi/2+t)=1-2t/\pi$ (para $t\le\pi/2$ por simetría, y por imparidad después), así que $u=1-2t/\pi$: el punto central baja en línea recta de $1$ a $-1$.

**Ejercicio 7.6** ★★☆. Sea $g$ continua y nula fuera de $[-a,a]$, y $f=0$. Demuestra que $u(x,t)=\frac1{2c}\int_{-\infty}^\infty g$ para $|x|\le ct-a$.

**Pista.** Mira dónde caen los extremos $x\pm ct$.

**Solución.** Si $|x|\le ct-a$, entonces $x-ct\le-a$ y $x+ct\ge a$: el intervalo de dependencia contiene todo el soporte de $g$ (la zona donde no es nula), y la integral de [(7.2)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#eq:edp07-formula) es la integral total.

**Ejercicio 7.7** ★★★. Sea $u$ solución de D'Alembert con $f,g$ de **soporte compacto** (*compact support*: se anulan fuera de un intervalo acotado). Demuestra que, para $t$ grande, la energía cinética $\tfrac12\int u_t^2$ y la potencial $\tfrac{c^2}{2}\int u_x^2$ son iguales (**equipartición**, *equipartition*).

**Pista.** Con $u=F(x-ct)+G(x+ct)$, para $t$ grande los soportes de $F'$ y $G'$ trasladados no se tocan.

**Solución.** $F'$ y $G'$ se anulan fuera de un intervalo acotado, porque salen de $f'$ y $g$. $u_t=c(G'-F')$ y $u_x=F'+G'$, así que $u_t^2-c^2u_x^2=-4c^2F'G'$. Para $t$ grande $F'(x-ct)$ y $G'(x+ct)$ están separados y el producto es cero en todo $x$, luego las dos integrales coinciden.

**Ejercicio 7.8** ★★★. Demuestra la estimación de [Teorema 7.8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/07-dalembert-y-caracteristicas.html#edp07-cono) con fuente: para $u_{tt}=c^2u_{xx}+F$, $e(t)\le e(0)+\int_0^t\int_{l(s)}^{r(s)}u_t\,F\,dx\,ds$.

**Pista.** Repite la cuenta: solo aparece un término más en $e'$.

**Solución.** Ahora $u_{tt}-c^2u_{xx}=F$, así que la integral de la derivada de $e$ gana $\int_{l}^{r}u_t F\,dx$, y los términos de borde siguen siendo $\le0$. Luego $e'(t)\le\int_{l(t)}^{r(t)}u_tF\,dx$, y se integra de $0$ a $t$. Si $F$, $f$ y $g$ se anulan en el triángulo, la unicidad y la velocidad finita siguen valiendo.

## Con la IA

### Prompt para la IA: Ponme a calcular con D'Alembert

```
Dame un problema de la ecuación de ondas en la recta, con un desplazamiento y una velocidad iniciales sencillos, y un punto (x, t). Yo diré primero cuál es el dominio de dependencia y luego el valor. Corrígeme el primer error, en especial el factor 1/(2c), sin adelantarme el resultado.
```

### Prompt para la IA: Revisa mi extensión

```
Voy a resolver la ecuación de ondas con extremos. Te diré el tipo de cada extremo y cómo extiendo el dato (impar o par, con qué período) y qué condiciones de compatibilidad exijo. Señala lo que falte o sobre antes de que escriba la fórmula.
```

## La idea clave

La ecuación de ondas en una dimensión se resuelve sin series: cambiando a las coordenadas $x\mp ct$ se ve que la solución es la suma de dos formas que viajan sin deformarse, y los datos fijan cuáles. Los extremos se cumplen reflejando el dato. **En una dimensión, toda onda es la suma de una que viaja a la derecha y otra a la izquierda.**

## Pruébate

### Pruébate

- **¿Cuál es el dominio de dependencia del punto $(x,t)$?**
  Respuesta: El intervalo $[x-ct,x+ct]$ del eje inicial.
- **¿Qué factor multiplica a la integral de la velocidad inicial?**
  Respuesta: $1/(2c)$.
- **¿Cómo regresa un pulso de un extremo fijo y de uno libre?**
  Respuesta: Invertido y sin invertir.
- **¿Con qué extensión se resuelve una cuerda de largo $L$ con los dos extremos fijos?**
  Respuesta: Impar y de período $2L$.
- **¿Es clásica la solución de la cuerda pulsada?**
  Respuesta: No: la esquina viaja y allí no hay segundas derivadas; es débil.
- **¿Por qué la energía en el cono no crece?**
  Respuesta: Porque los términos de los lados son $-\tfrac c2(u_t\mp cu_x)^2\le0$.
- **¿Cuánto tarda en repetirse la cuerda finita?**
  Respuesta: $2L/c$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. En el programa de la práctica, $c\,\Delta t=\Delta x$. ¿Qué pasa con las diferencias finitas si $c\,\Delta t>\Delta x$ y cómo se analiza la estabilidad modo por modo?
   Pista: busca «von Neumann stability analysis wave equation».
2. ¿Qué es la impedancia de un medio y por qué decide cuánto de una onda se refleja y cuánto pasa?
   Pista: busca «wave impedance reflection coefficient».
3. En la sísmica de reflexión, ¿cómo se pasa de los ecos registrados a un dibujo de las capas del subsuelo?
   Pista: busca «seismic migration».
4. ¿Qué es la dispersión, que hace que las componentes de distinta frecuencia viajen a distinta velocidad?
   Pista: busca «dispersion relation waves».

## Para saber más

### Para saber más

- [D'Alembert's formula](https://en.wikipedia.org/wiki/D%27Alembert%27s_formula) · la deducción con características, en inglés
- [Wave equation](https://en.wikipedia.org/wiki/Wave_equation) · la ecuación de ondas en varias dimensiones, en inglés
- [Riemann invariant](https://en.wikipedia.org/wiki/Riemann_invariant) · las combinaciones constantes en las características, para sistemas más generales, en inglés
- [Courant-Friedrichs-Lewy condition](https://en.wikipedia.org/wiki/Courant%E2%80%93Friedrichs%E2%80%93Lewy_condition) · el dominio de dependencia en los métodos numéricos, en inglés
- [Jean d'Alembert en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/DAlembert/) · su vida y su obra, en inglés
- [MIT OpenCourseWare 18.303, Linear Partial Differential Equations](https://ocw.mit.edu/courses/18-303-linear-partial-differential-equations-fall-2006/) · apuntes con D'Alembert y características, en inglés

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

---

# La función de Green

*Apoya un dedo sobre una cuerda tensa: en un solo punto, con una sola fuerza. La forma que toma responde mucho más que esa pregunta. Cualquier carga repartida es una suma de dedos, así que quien conoce la respuesta a una fuente puntual conoce la respuesta a todas. Esa respuesta es la función de Green.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html.

El material de Matemática está en proceso de curado: puede tener errores.

Toma una cuerda tensa, sujeta en sus dos extremos, y empújala hacia abajo con un dedo en un punto $\xi$. No se curva en ningún otro sitio: queda hecha de dos tramos rectos que se juntan bajo el dedo, como una tienda de campaña al revés. Muévelo hacia un extremo y la tienda se achata; llévalo al medio y es cuando más cede.

*Diagrama: **Una fuente puntual.** Toda la fuerza entra por un punto. Fuera de él la cuerda no tiene ninguna fuerza transversal, así que es recta.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-diagrama-1))

¿Qué ecuación cumple? Sea $u(x)$ cuánto baja la cuerda (en metros), $T$ su tensión (en newtons) y $q(x)$ la fuerza hacia abajo por unidad de longitud (en N/m). Sobre un tramo $[a,b]$, con pendientes pequeñas como en la [cuerda vibrante](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html), los vecinos tiran verticalmente con $T\,u'(b)-T\,u'(a)$. En equilibrio, eso más la carga suma cero:

$$
Tu'(b)-Tu'(a)+\int_a^bq\,dx=0 .
$$

El tramo es cualquiera, así que $-T\,u''=q$. Dividiendo por $T$ queda $-u''=f$, con $f=q/T$. Es la misma ecuación que la temperatura de equilibrio de una barra con un calefactor, $-k\,u''=Q$ ([cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html)). En este capítulo resolverla para un solo dedo basta para resolverla siempre.

## El teorema de Green y la idea de la fuente puntual

> **Imagínalo así.** Para saber cómo suena una sala en cualquier sitio y con cualquier orquesta, un técnico da una palmada en un punto y graba lo que llega a otro. Una orquesta es una suma de muchísimas palmadas, en distintos lugares y momentos. Si la sala responde linealmente, la respuesta a la suma es la suma de las respuestas.

La herramienta que convierte esta idea en una fórmula es la **segunda identidad de Green** (*Green's second identity*), demostrada en el [cap. 8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html) a partir del [teorema de Green](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html). En una dimensión es solo integrar por partes dos veces:

$$
\begin{aligned}
&\int_0^L\big(v\,u''-u\,v''\big)\,dx\\
&\qquad=\big[v\,u'-u\,v'\big]_0^L .
\end{aligned}\tag{12.1}
$$

Mira el miembro izquierdo con $-u''=f$. Si encontramos una $v$ cuya $-v''$ esté **concentrada por completo en un punto** $\xi$, con peso total $1$, entonces $\int u\,(-v'')\,dx$ devuelve $u(\xi)$, y lo demás son datos conocidos: la carga $f$ y los valores en los extremos.

Esa «carga de peso $1$ en un punto» es la **delta de Dirac** (*Dirac delta*), $\delta(x-\xi)$. No es una función: ninguna función vale $0$ fuera de un punto y tiene integral $1$. Es un límite. Tomemos pulsos cada vez más angostos y altos,

$$
\delta_\varepsilon(x-\xi)=\begin{cases}\dfrac1{2\varepsilon}, & |x-\xi|<\varepsilon,\\[2pt] 0, & \text{fuera.}\end{cases}
$$

**Proposición 12.1** (qué hace la delta). Si $\varphi$ es continua en $\xi$, entonces $\displaystyle\int\delta_\varepsilon(x-\xi)\,\varphi(x)\,dx\to\varphi(\xi)$ cuando $\varepsilon\to0$.

**Demostración · [Proposición 12.1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-pulsos).** La integral es el promedio de $\varphi$ en $(\xi-\varepsilon,\xi+\varepsilon)$. Como el pulso tiene área $1$, su diferencia con $\varphi(\xi)$ es $\int\delta_\varepsilon(x-\xi)\,(\varphi(x)-\varphi(\xi))\,dx$, que en valor absoluto no pasa del máximo de $|\varphi(x)-\varphi(\xi)|$ en el intervalo. Por continuidad, ese máximo tiende a $0$.

∎

Por eso, cuando escribimos $\int\delta(x-\xi)\,\varphi(x)\,dx=\varphi(\xi)$, queremos decir ese límite. La manera rigurosa de tratar a $\delta$ como objeto propio es la teoría de distribuciones; aquí nos basta el límite.

*Diagrama: **Del pulso al punto.** Todos los pulsos tienen área $1$. Las formas que producen en la cuerda se van pegando a una tienda con un quiebre en $\xi=0{,}3$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-diagrama-2))

¿Qué significa $-G''=\delta(x-\xi)$? Que $G''=0$ fuera de $\xi$, que $G$ es continua (la cuerda no se rompe) y que la pendiente **salta**. Integrando $-G_\varepsilon''=\delta_\varepsilon$ en un intervalo que contenga al pulso, $-G_\varepsilon'$ crece exactamente en $1$. En el límite:

$$
G'(\xi^+)-G'(\xi^-)=-1 .\tag{12.2}
$$

Ese quiebre es el dedo.

## La función de Green para la ecuación de Poisson

La **ecuación de Poisson** (*Poisson equation*) es $-\Delta u=f$: equilibrio con fuentes, en el plano o en el espacio. Primero, qué hace una fuente puntual sola, sin bordes. Buscamos una solución que dependa solo de la distancia $r$ al punto y que deje salir un flujo total $1$.

**Definición 12.2** (solución fundamental). La **solución fundamental** (*fundamental solution*) de $-\Delta$ es $\Phi(r)=-\dfrac{\ln r}{2\pi}$ en el plano y $\Phi(r)=\dfrac1{4\pi r}$ en el espacio, con $r=|\mathbf x-\boldsymbol\xi|$.

**Teorema 12.3** (la solución fundamental del plano). En el plano, $\Phi=-\ln r/(2\pi)$ es **armónica** (*harmonic*) para $r\ne0$ y su flujo saliente $\oint-\dfrac{\partial\Phi}{\partial n}\,ds$ vale $1$ en toda circunferencia centrada en $\boldsymbol\xi$. Además es, salvo una constante, la única radial con esas dos propiedades. Y si $\varphi\in C^2$ es cero fuera de un disco, $\displaystyle\iint\Phi\,(-\Delta\varphi)\,dA=\varphi(\boldsymbol\xi)$.

**Demostración · [Teorema 12.3](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-flujo).** *Idea:* en polares, el **laplaciano** (*Laplacian*) radial es $\frac1r(r\,\Phi')'$ ([cap. 2](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/02-calor-y-laplace.html)). Que se anule dice que $r\,\Phi'$ es constante, así que $\Phi=A+B\ln r$. El flujo saliente en el círculo de radio $r$ es $-\Phi'(r)\cdot2\pi r=-2\pi B$: vale $1$ exactamente si $B=-1/(2\pi)$, sea cual sea $r$.

Para lo último, aplicamos la [representación integral del cap. 8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html) a $u=\varphi$ en un disco tan grande que $\varphi$ y sus derivadas valgan cero en su borde. Las integrales de borde desaparecen y queda $\varphi(\boldsymbol\xi)=-\iint\Phi\,\Delta\varphi\,dA$.

∎

Esa última igualdad es el sentido preciso de $-\Delta\Phi=\delta(\mathbf x-\boldsymbol\xi)$. En el espacio, el flujo por una esfera es $\dfrac1{4\pi r^2}\cdot4\pi r^2=1$, y en una dimensión la función que hace lo mismo es $-|x-\xi|/2$, cuya pendiente salta en $-1$.

*Diagrama: **Una fuente, según la dimensión.** En la recta la respuesta es un pico con una esquina en la fuente, donde no se va a infinito; en el plano crece como un logaritmo al acercarse a la fuente y en el espacio como $1/r$. En todos los casos sale un flujo total $1$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-diagrama-4))

Con borde, $\Phi$ no basta: no vale cero en $\partial\Omega$. Se arregla sumando una función **armónica** $h$, que no altera la fuente.

**Definición 12.4** (función de Green de Dirichlet). Sea $\Omega$ un abierto acotado del plano y $\boldsymbol\xi\in\Omega$. La **función de Green** (*Green's function*) es $G(\mathbf x,\boldsymbol\xi)=\Phi(|\mathbf x-\boldsymbol\xi|)+h(\mathbf x)$, con $h$ armónica en $\Omega$, con derivadas segundas continuas hasta el borde, y $h=-\Phi$ en $\partial\Omega$. Así $-\Delta G=\delta(\mathbf x-\boldsymbol\xi)$ dentro y $G=0$ en el borde.

Que exista $h$ es resolver un problema de Dirichlet: en el disco y el semiplano la escribiremos explícitamente. En este curso el signo es siempre **$-\Delta G=\delta$**; muchos libros usan $\Delta G=\delta$, y entonces todo cambia de signo.

**Teorema 12.5** (representación con la función de Green). Sean $\Omega$ acotado con borde suave a trozos, $u\in C^2(\bar\Omega)$ con $-\Delta u=f$ en $\Omega$ y $u=g$ en $\partial\Omega$, y $G$ la de la [Definición 12.4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-green-def). Entonces

$$
\begin{gathered}
u(\boldsymbol\xi)=\iint_\Omega G\,f\,dA\\
-\oint_{\partial\Omega}g\,\frac{\partial G}{\partial n}\,ds .
\end{gathered}\tag{12.3}
$$

Aquí $G=G(\mathbf x,\boldsymbol\xi)$, y las integrales y la derivada normal son en la variable $\mathbf x$.

**Demostración · [Teorema 12.5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-representacion).** La [representación del cap. 8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html) dice que

$$
\begin{gathered}
u(\boldsymbol\xi)=\oint\big(\Phi\,u_n-u\,\Phi_n\big)ds\\
-\iint\Phi\,\Delta u\,dA .
\end{gathered}
$$

La segunda identidad de Green con $u$ y la armónica $h$ (que no tiene singularidad) dice $0=\oint\big(h\,u_n-u\,h_n\big)ds-\iint h\,\Delta u\,dA$. Sumando las dos aparece $\Phi+h=G$:

$$
\begin{gathered}
u(\boldsymbol\xi)=\oint\big(G\,u_n-u\,G_n\big)ds\\
-\iint G\,\Delta u\,dA .
\end{gathered}
$$

En el borde $G=0$, así que desaparece el término con $u_n$, justo el dato que no teníamos. Queda [(12.3)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#eq:edp12-representacion) con $u=g$ y $-\Delta u=f$.

∎

Fíjate en lo que pasó: en el cap. 8 había que conocer en el borde **tanto** $u$ **como** su derivada normal. Al corregir $\Phi$ para que valga cero en el borde, el dato que sobraba se cae. El primer término es la respuesta a las fuentes de dentro, sumadas una a una; el segundo, la respuesta al borde.

## La función de Green de un problema de contorno en una dimensión

En una dimensión se puede construir $G$ a mano para cualquier ecuación de segundo orden de la forma $-(p\,u')'+q\,u=f$ en $[a,b]$, con $p>0$, y una condición homogénea en cada extremo, por ejemplo $\alpha u(a)-\beta u'(a)=0$. Es la forma de Sturm-Liouville ([cap. 10](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/10-sturm-liouville.html)).

La receta sale de las tres exigencias anteriores. Fuera de $\xi$, $G$ resuelve la ecuación homogénea. A la izquierda tiene que cumplir la condición izquierda, así que es un múltiplo de una solución $y_1$ que la cumple; a la derecha, de otra $y_2$ que cumple la derecha. Ser continua en $\xi$ obliga a escribir $G=c\,y_1(x_<)\,y_2(x_>)$, con $x_<$ el menor de $x$ y $\xi$ y $x_>$ el mayor. La constante $c$ la fija el salto: aquí es $p\,G'$ el que baja en $1$.

*Diagrama: **Construir $G$ en una dimensión.** Si el **wronskiano** (*Wronskian*) se anula, $y_1$ cumple las dos condiciones y no hay función de Green.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-diagrama-5))

**Teorema 12.6** (construcción en una dimensión). Sean $y_1$, $y_2$ soluciones de $-(p\,y')'+q\,y=0$ que cumplen las condiciones izquierda y derecha, con wronskiano $W=y_1y_2'-y_1'y_2\ne0$. Entonces $C=-pW$ es una constante, y con

$$
\begin{gathered}G(x,\xi)={}\\\frac{y_1(x_<)\,y_2(x_>)}{C},\end{gathered}\tag{12.4}
$$

para cada $f$ continua la función $u(x)=\int_a^bG(x,\xi)\,f(\xi)\,d\xi$ es la **única** solución de $-(p\,u')'+q\,u=f$ con las dos condiciones. Además $G(x,\xi)=G(\xi,x)$.

**Demostración · [Teorema 12.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-1d).** *Constante.* $(pW)'=y_1(p\,y_2')'-y_2(p\,y_1')'=y_1\,q\,y_2-y_2\,q\,y_1=0$.

*Es solución.* Con $c=1/C$, la integral se parte en $\xi<x$ y $\xi>x$:

$$
\begin{aligned}
u(x)=c\Big[&y_2(x)\int_a^xy_1f\,d\xi\\
&+y_1(x)\int_x^by_2f\,d\xi\Big].
\end{aligned}
$$

Al derivar, los términos que salen de los límites, $y_2y_1f$ y $-y_1y_2f$, se cancelan y queda $u'=c\big[y_2'\int_a^xy_1f+y_1'\int_x^by_2f\big]$. Se multiplica por $p$ y se deriva otra vez: las integrales dan $c\big[(p\,y_2')'\int_a^xy_1f+(p\,y_1')'\int_x^by_2f\big]=q\,u$, y los límites, $c\,p\,(y_2'y_1-y_1'y_2)\,f=c\,pW\,f=-f$. Luego $(p\,u')'=q\,u-f$.

*Condiciones.* En $x=a$ solo queda la segunda integral: $u(a)$ y $u'(a)$ son los de $y_1$ por una misma constante, así que cumplen la condición izquierda. En $b$, igual con $y_2$.

*Unicidad.* La diferencia $v$ de dos soluciones cumple la homogénea con la condición izquierda, así que $v=A\,y_1$ (esas soluciones forman un espacio de dimensión $1$). Si $A\ne0$, $y_1$ cumpliría también la condición derecha y sería proporcional a $y_2$, con $W=0$. Luego $v=0$.

*Simetría.* $x_<$ y $x_>$ no cambian al intercambiar $x$ y $\xi$.

∎

**Ejemplo 12.7** (la barra con extremos a cero). Para $-G''=\delta(x-\xi)$ en $[0,1]$ con $G(0)=G(1)=0$: $y_1=x$, $y_2=1-x$, $W=x\cdot(-1)-1\cdot(1-x)=-1$ y $C=1$. Así

$$
\begin{gathered}G(x,\xi)={}\\\begin{cases}x\,(1-\xi), & x\le\xi,\\ \xi\,(1-x), & x\ge\xi.\end{cases}\end{gathered}\tag{12.5}
$$

Es la tienda de la cuerda empujada: el vértice está bajo el dedo y mide $\xi(1-\xi)$. Con $f=1$, la integral da $u=x(1-x)/2$ y $u(\tfrac12)=0{,}125$.

**Observación 12.8** (La galería). **La función de Green de la barra** (entra aquí): $-G''=\delta(x-\xi)$ en $[0,1]$ con los extremos a $0$. Con $\xi=0{,}3$ el vértice mide $0{,}21$, y $G(0{,}6;\,0{,}3)=G(0{,}3;\,0{,}6)=0{,}12$. En los dibujos, la fuente puntual va en color cálido y lleno (la leyenda está en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html)).

La simetría dice algo que no es evidente: lo que baja la cuerda **en $x$ al empujar en $\xi$** es lo que baja en $\xi$ al empujar con la misma fuerza en $x$. Se llama **reciprocidad** (*reciprocity*).

*Diagrama: **La tabla de todas las respuestas.** Cada línea horizontal del mapa es una tienda, la de una fuente en $\xi$. El mapa entero es simétrico respecto de la diagonal.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-diagrama-6))

¿Y la tienda es de verdad el límite de los pulsos? Sí: la solución con $\delta_\varepsilon$ es $u_\varepsilon(x)=\int G(x,\eta)\,\delta_\varepsilon(\eta-\xi)\,d\eta$, el promedio de $G(x,\eta)$ para $\eta$ cerca de $\xi$. Como $G(x,\eta)$ tiene pendiente en $\eta$ de valor absoluto a lo sumo $1$ (y sigue así si se extiende con ceros fuera de la barra),

$$
\begin{gathered}
|u_\varepsilon(x)-G(x,\xi)|\\
\le\frac1{2\varepsilon}\int_{-\varepsilon}^{\varepsilon}|s|\,ds=\frac\varepsilon2 .
\end{gathered}
$$

> **Laboratorio interactivo: Green en una barra: mueve la fuente puntual y mira la tienda y su simetría**
>
> Arrastra sobre la gráfica o usa los deslizadores. El botón intercambia la fuente y el punto de medida: mira que el valor no cambia. Sube el ancho del pulso $\varepsilon$: la solución con carga repartida (guiones) redondea el vértice, y la lectura compara su distancia a la tienda con $\varepsilon/2$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-lab-1

Con $G$ en la mano, cualquier fuente se resuelve con una sola integral. La razón es la [superposición](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html): $f(x)$ es un continuo de fuentes puntuales de intensidad $f(\xi)\,d\xi$.

*Diagrama: **Muchos dedos.** Con tres fuentes puntuales la suma ya se parece a la forma bajo una carga pareja; con más, converge a ella.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-diagrama-3))

> **Laboratorio interactivo: Superposición: dibuja una distribución de fuentes y mira la solución armarse con respuestas puntuales**
>
> Elige una fuente o dibújala con el dedo en la primera gráfica. Sube $N$: la fuente se parte en tiras, cada tira se reemplaza por una fuente puntual, y la suma de las $N$ tiendas (guiones) se pega a la integral $\int G\,f$ (línea continua). Con $f=1$ la lectura arranca en $u(0{,}5)=0{,}125$. Prueba dos pulsos de signo contrario.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-lab-2

### Práctica (en la terminal): La función de Green contra `solve_bvp`

En la carpeta `edp` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/01-que-es-una-edp.html), con el entorno activado:

```
# Windows
cd $HOME\edp
.venv\Scripts\activate

# macOS y Linux
cd ~/edp
source .venv/bin/activate
```

1. Guarda este programa como `green.py`.

```
"""Función de Green de -u'' = f en [0, 1] con u(0) = u(1) = 0, comparada con solve_bvp."""
import sys

import matplotlib.pyplot as plt
import numpy as np
from scipy.integrate import solve_bvp

sys.stdout.reconfigure(encoding="utf-8")

def G(x, xi):
    return np.where(x <= xi, x * (1 - xi), xi * (1 - x))

x = np.linspace(0, 1, 401)
matriz = G(x[:, None], x[None, :])          # fila: dónde se mide; columna: dónde está la fuente
pesos = np.full(x.size, x[1] - x[0])        # regla del trapecio
pesos[[0, -1]] /= 2

print("G(0,6; 0,3) =", round(float(G(0.6, 0.3)), 4), " G(0,3; 0,6) =", round(float(G(0.3, 0.6)), 4))

fuentes = {
    "1": lambda s: np.ones_like(s),
    "sen(3πx)": lambda s: np.sin(3 * np.pi * s),
    "exp(x)": np.exp,
    "100 exp(-200(x-0,3)²)": lambda s: 100 * np.exp(-200 * (s - 0.3) ** 2),
}
fig, ejes = plt.subplots(1, len(fuentes), figsize=(13, 3))
for eje, (nombre, f) in zip(ejes, fuentes.items()):
    u = matriz @ (pesos * f(x))             # u(x) = integral de G(x, ξ) f(ξ)
    sol = solve_bvp(lambda s, y: np.vstack([y[1], -f(s)]),
                    lambda a, b: np.array([a[0], b[0]]),
                    x, np.zeros((2, x.size)), tol=1e-8, max_nodes=20000)
    v = sol.sol(x)[0]
    print(f"f = {nombre:24s} u(0,5) = {u[200]:.6f}   solve_bvp = {v[200]:.6f}   "
          f"máxima diferencia = {np.abs(u - v).max():.1e}")
    eje.plot(x, u, label="con G")
    eje.plot(x, v, "--", label="solve_bvp")
    eje.set_title("f = " + nombre, fontsize=9)
    eje.legend()
plt.tight_layout()
plt.savefig("green.png", dpi=120)
plt.show()
```

2. Ejecútalo.

```
python green.py
```

En esta máquina imprimió esto y guardó `green.png`:

```
G(0,6; 0,3) = 0.12  G(0,3; 0,6) = 0.12
f = 1                        u(0,5) = 0.125000   solve_bvp = 0.125000   máxima diferencia = 7.1e-16
f = sen(3πx)                 u(0,5) = -0.011258   solve_bvp = -0.011258   máxima diferencia = 5.2e-07
f = exp(x)                   u(0,5) = 0.210420   solve_bvp = 0.210420   máxima diferencia = 1.1e-07
f = 100 exp(-200(x-0,3)²)    u(0,5) = 1.879967   solve_bvp = 1.879967   máxima diferencia = 5.2e-05
```

3. Agrega tu propia `f` al diccionario y vuelve a correrlo.

**Qué observar:** la matriz `G` es la misma para todas las fuentes: se calcula una vez y cada solución es un producto de matriz por vector. `solve_bvp` vuelve a resolver la ecuación cada vez, y las dos coinciden salvo el error de la integración numérica, mayor para el pulso angosto.

## La ecuación de Helmholtz y las ondas estacionarias

Ahora la fuente vibra. Una cuerda de longitud $1$ forzada obedece $u_{tt}=c^2u_{xx}+F(x)\cos\omega t$. Buscamos una respuesta que oscile al mismo ritmo, $u=U(x)\cos\omega t$: una **onda estacionaria** (*standing wave*) que sube y baja sin desplazarse. Sustituyendo, $-\omega^2U=c^2U''+F$, o sea

$$
\begin{gathered}-U''-k^2U=f,\\k=\frac\omega c,\qquad f=\frac F{c^2}.\end{gathered}\tag{12.6}
$$

Es la **ecuación de Helmholtz** (*Helmholtz equation*). **Aviso de notación:** en este capítulo $k$ es el **número de onda** (*wavenumber*), los radianes de fase por unidad de longitud; no es la difusividad térmica de la ecuación del calor.

**Observación 12.9** (La galería). **La cuerda** (entró en el [cap. 6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/06-cuerda-vibrante.html), en $[0,\pi]$ y con $c=1$) reaparece con el largo reescalado a $1$. Sus frecuencias $\omega=n$ de allí corresponden aquí a $k=n\pi$.

**Teorema 12.10** (Green de Helmholtz). Si $\operatorname{sen}k\ne0$, la función de Green de $-G''-k^2G=\delta(x-\xi)$ en $[0,1]$ con $G(0)=G(1)=0$ es

$$
\begin{gathered}G(x,\xi)={}\\\frac{\operatorname{sen}kx_<\,\operatorname{sen}k(1-x_>)}{k\,\operatorname{sen}k}.\end{gathered}\tag{12.7}
$$

**Demostración · [Teorema 12.10](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-helm).** Es el [Teorema 12.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-1d) con $p=1$, $q=-k^2$, $y_1=\operatorname{sen}kx$ e $y_2=\operatorname{sen}k(1-x)$. El wronskiano es $W=-k\big[\operatorname{sen}kx\cos k(1-x)+\cos kx\,\operatorname{sen}k(1-x)\big]=-k\operatorname{sen}k$, y $C=-W$.

∎

Con $\xi=0{,}3$, en el punto $x=0{,}5$: con $k=1$, $G=0{,}168372$; con $k=3$, $1{,}845627$; con $k=3{,}1$, $6{,}217582$; con $k=3{,}2$, $-4{,}383588$. Cerca de $k=\pi$ la respuesta se dispara y luego cambia de signo: la cuerda pasa de moverse **con** la fuente a moverse **contra** ella. Es la **resonancia** (*resonance*), y ocurre en $k=n\pi$, justo cuando $k^2$ es un **autovalor** (*eigenvalue*) de $-d^2/dx^2$. Cerca de $k=n\pi$ se tiene $G\approx2\,\operatorname{sen}(n\pi x)\operatorname{sen}(n\pi\xi)/(n^2\pi^2-k^2)$: domina el [modo](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/03-separacion-de-variables.html) $n$.

*Diagrama: **Los picos de resonancia.** La curva se dispara junto a $\pi$ y $3\pi$. Junto a $2\pi$ no, porque el punto de medida, $x=0{,}5$, es un nodo del modo $2$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-diagrama-7))

¿Qué pasa **exactamente** en la resonancia? El [Teorema 12.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-1d) ya no aplica ($W=0$), pero hay una respuesta completa.

**Teorema 12.11** (la alternativa en resonancia). Sea $k=n\pi$, $\varphi_n=\operatorname{sen}n\pi x$ y $f$ continua. El problema $-u''-k^2u=f$, $u(0)=u(1)=0$, tiene solución **si y solo si** $\displaystyle\int_0^1f\,\varphi_n\,dx=0$. En ese caso hay infinitas: una particular más cualquier múltiplo de $\varphi_n$.

**Demostración · [Teorema 12.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-resonancia).** *Necesaria.* Multiplica la ecuación por $\varphi_n$ e integra. Por [(12.1)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#eq:edp12-green1d), $\int(-u''-k^2u)\varphi_n=\int u\,(-\varphi_n''-k^2\varphi_n)=0$, porque los términos de borde se anulan ($u$ y $\varphi_n$ valen $0$ en los extremos). Luego $\int f\varphi_n=0$.

*Suficiente.* La variación de constantes da $u_p(x)=-\dfrac1k\displaystyle\int_0^x\operatorname{sen}k(x-s)\,f(s)\,ds$, que cumple $-u_p''-k^2u_p=f$ y $u_p(0)=0$. En el otro extremo, como $\operatorname{sen}(n\pi-n\pi s)=-(-1)^n\operatorname{sen}n\pi s$,

$$
u_p(1)=\frac{(-1)^n}{k}\int_0^1f\,\varphi_n\,ds=0 .
$$

Toda otra solución difiere de $u_p$ en una solución de la homogénea que vale $0$ en $x=0$, es decir, en un múltiplo de $\operatorname{sen}kx$, que también vale $0$ en $x=1$.

∎

Se dice que $f$ debe ser **ortogonal** (*orthogonal*) a la **autofunción** (*eigenfunction*): que no la empuje. Para una fuente puntual, $\int\delta(x-\xi)\varphi_n=\operatorname{sen}n\pi\xi$, así que solo hay solución si $\xi$ es un **nodo** del modo $n$. El caso más claro: una fuente en $\xi=\tfrac12$ no excita el modo $2$. Como $\operatorname{sen}k=2\operatorname{sen}\frac k2\cos\frac k2$, para $x\le\tfrac12$ la fórmula [(12.7)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#eq:edp12-helm) se simplifica a

$$
G\big(x,\tfrac12\big)=\frac{\operatorname{sen}kx}{2k\cos(k/2)},
$$

que en $k=2\pi$ es finita, $-\operatorname{sen}(2\pi x)/(4\pi)$: de las infinitas soluciones, el límite elige la ortogonal al modo.

> **Laboratorio interactivo: Helmholtz: cambia el número de onda y mira la respuesta de la cuerda a una fuente fija**
>
> Mueve $k$ desde $0{,}1$: la respuesta crece al acercarse a $\pi$ y al pasar se invierte. Los botones ponen $k$ exactamente en una resonancia. Prueba $k=2\pi$ con la fuente en $\xi=0{,}3$ y luego en $\xi=0{,}5$. La gráfica de abajo es el tamaño de la respuesta en el punto de medida según $k$, y «Ver oscilar» anima $U(x)\cos\omega t$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-lab-3

## El efecto de las condiciones de frontera y las propiedades generales

La función de Green pertenece a la ecuación **y** a las condiciones de borde. Cambia una y cambia todo. Con el extremo izquierdo fijo y la misma fuente, el [Teorema 12.6](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-1d) da:

| Extremo derecho | $G(x,\xi)$ |
|---|---|
| fijo, $u(1)=0$ | $x_<(1-x_>)$ |
| libre, $u'(1)=0$ | $x_<$ |
| resorte, $u'(1)+h\,u(1)=0$ | $x_<\,\dfrac{1+h(1-x_>)}{1+h}$ |

Las soluciones usadas son $y_1=x$ y, para $y_2$, $1-x$, $1$ y $1+h(1-x)$. La tercera es la condición de **Robin** (*Robin condition*): con $h\to0$ se vuelve el extremo libre y con $h\to\infty$ el fijo.

*Diagrama: **La misma fuente, tres bordes.** Cuanto menos sujeta el borde, más cede la cuerda.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-diagrama-8))

Con **los dos** extremos libres no hay función de Green: $y_1=y_2=1$ y $W=0$. Tiene una razón física. Si todo el borde está aislado, el calor de una fuente puntual no puede salir, y no hay equilibrio; en la ecuación, $\int_0^1-u''=u'(0)-u'(1)=0$, y no puede igualar a $\int\delta=1$. Se corrige quitando el promedio: una fuente puntual **más** un sumidero repartido.

**Proposición 12.12** (función de Green de Neumann en una dimensión). La función

$$
\begin{gathered}N(x,\xi)={}\\\frac{x^2+\xi^2}2-x_>+\frac13\end{gathered}\tag{12.8}
$$

cumple $-N''=\delta(x-\xi)-1$, $N'(0)=N'(1)=0$, $\int_0^1N\,dx=0$ y es simétrica. Si $\int_0^1f=0$, $u=\int_0^1N(x,\xi)f(\xi)\,d\xi$ resuelve $-u''=f$ con $u'(0)=u'(1)=0$; las demás soluciones difieren en una constante.

**Demostración · [Proposición 12.12](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-neumann).** Para $x\ne\xi$, $N''=1$. A la izquierda $N'=x$ y a la derecha $N'=x-1$: se anula en los extremos y salta $-1$ en $\xi$. La integral en $x$ es $\tfrac16+\tfrac{\xi^2}2-\tfrac{1+\xi^2}2+\tfrac13=0$. Para $u$, como $\int f=0$, los términos sin $x$ o constantes se simplifican, y derivando queda $u'(x)=-\int_0^xf$. Luego $u''=-f$, $u'(0)=0$ y $u'(1)=-\int_0^1f=0$. Dos soluciones difieren en $v$ con $v''=0$ y $v'(0)=0$: constante.

∎

En el plano es igual, con $-\Delta N=\delta-1/|\Omega|$ y $\partial N/\partial n=0$, donde $|\Omega|$ es el área. La condición $\int f=0$ es la [compatibilidad del cap. 8](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html) (*compatibility condition*).

### Dos propiedades del problema de Dirichlet

**Teorema 12.13** (simetría y positividad). Sea $\Omega$ acotado, **conexo** (*connected*: de una sola pieza), con borde suave a trozos, y supongamos que la función de Green de Dirichlet existe. Entonces $G(\mathbf a,\mathbf b)=G(\mathbf b,\mathbf a)$ y $G>0$ dentro de $\Omega$.

**Demostración · [Teorema 12.13](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-propiedades).** *Simetría.* Sean $v=G(\cdot,\mathbf a)$ y $w=G(\cdot,\mathbf b)$, con $\mathbf a\ne\mathbf b$. Quita de $\Omega$ un disco de radio $\varepsilon$ alrededor de cada punto. Allí las dos son armónicas y en $\partial\Omega$ valen $0$, así que la segunda identidad de Green deja solo las dos circunferencias chicas, $C_{\mathbf a}$ y $C_{\mathbf b}$:

$$
\oint_{C_{\mathbf a}\cup C_{\mathbf b}}\big(v\,w_n-w\,v_n\big)\,ds=0 .
$$

En $C_{\mathbf a}$ la normal apunta hacia $\mathbf a$. El término $v\,w_n$ es del orden de $\ln\varepsilon$ por una longitud $2\pi\varepsilon$: tiende a $0$. En el otro, $v_n=1/(2\pi\varepsilon)$ más algo acotado, y $-\oint w\,v_n\to-w(\mathbf a)$. En $C_{\mathbf b}$, con los papeles cambiados, sale $+v(\mathbf b)$. Luego $v(\mathbf b)=w(\mathbf a)$.

*Positividad.* Cerca de $\mathbf a$, $v\to+\infty$. En $\Omega$ menos un disco pequeño alrededor de $\mathbf a$, $v$ es armónica, positiva en la circunferencia chica y nula en $\partial\Omega$: por el [principio del máximo](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/08-funciones-armonicas.html) aplicado a $-v$, $v\ge0$. Si $v$ fuera $0$ en un punto interior, el principio fuerte la haría constante en $\Omega\setminus\{\mathbf a\}$, imposible.

∎

Positividad: una fuente de calor nunca enfría ningún punto, y con $f\ge0$ y borde cero la solución es $\ge0$.

### La función de Green como suma de modos

Sean $\varphi_n$ las autofunciones **normalizadas** ($\int\varphi_n^2=1$) con $-\Delta\varphi_n=\lambda_n\varphi_n$, $\varphi_n=0$ en el borde. Supongamos que $G(\cdot,\boldsymbol\xi)=\sum c_n\varphi_n$. Multiplica $-\Delta G=\delta$ por $\varphi_n$ e integra, pasando el laplaciano a $\varphi_n$ con Green: $\lambda_nc_n=\varphi_n(\boldsymbol\xi)$. Por tanto,

$$
G(\mathbf x,\boldsymbol\xi)=\sum_{n}\frac{\varphi_n(\mathbf x)\,\varphi_n(\boldsymbol\xi)}{\lambda_n}.\tag{12.9}
$$

Este cálculo es **formal**: intercambia sumas, integrales y la delta sin justificarlo, y en el plano la serie no converge absolutamente. En la barra sí es riguroso: $\varphi_n=\sqrt2\operatorname{sen}n\pi x$, la serie $\sum2\operatorname{sen}(n\pi x)\operatorname{sen}(n\pi\xi)/(n^2\pi^2)$ converge uniformemente, y es la [serie de senos](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html) de la tienda, que es continua y suave a trozos. Con Helmholtz el denominador es $n^2\pi^2-k^2$: ahí se ven las resonancias, y por qué un modo con $\varphi_n(\xi)=0$ no aparece. Que las autofunciones formen una base en general es el [teorema espectral](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html); el desarrollo con fuentes se usa en el [cap. 11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/11-problemas-no-homogeneos.html).

## El método de las imágenes: el semiplano y el disco

Para hallar $h$ hay un truco de geometría. El **método de las imágenes** (*method of images*) pone fuentes ficticias **fuera** del dominio. Como están fuera, dentro son armónicas y no cambian $-\Delta G=\delta$; solo sirven para arreglar el borde.

Toma el **semiplano** $y>0$, con una pared en $y=0$ y la fuente en $\boldsymbol\xi=(a,b)$. El candidato natural para la imagen es el punto reflejado $\boldsymbol\xi'=(a,-b)$, porque sobre la pared cada punto está a la misma distancia de los dos. Falta decidir qué se pone allí. Pruébalo.

> **Laboratorio interactivo: La imagen del semiplano: elige la condición de la pared y el signo de la imagen**
>
> Elige qué pide la pared (temperatura cero, o aislada, sin flujo) y luego qué pones en el punto reflejado. Aparecen el campo y, debajo, la cantidad que la pared exige que sea cero. Mueve la fuente, arrastrando o con los deslizadores. Haz tu apuesta antes de cada intento, y prueba las dos paredes.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-lab-4

Con la regla encontrada, la demostración es una línea por cada caso.

**Teorema 12.14** (imágenes en el semiplano). Con $r=|\mathbf x-\boldsymbol\xi|$ y $r'=|\mathbf x-\boldsymbol\xi'|$, la función de Green del semiplano es

$$
\begin{gathered}
\text{Dirichlet:}\\G=\frac1{2\pi}\ln\frac{r'}{r},\\
\text{Neumann:}\\N=-\frac{\ln r+\ln r'}{2\pi}.
\end{gathered}\tag{12.10}
$$

**Demostración · [Teorema 12.14](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-semiplano).** Las dos son $-\ln r/(2\pi)$ más $\pm\ln r'/(2\pi)$, y el segundo sumando es armónico en $y>0$ porque $\boldsymbol\xi'$ está abajo. En $y=0$, $r=r'$, así que $G=0$. Para $N$, la derivada de $\ln r$ en $y$ es $(y-b)/r^2$ y la de $\ln r'$ es $(y+b)/r'^2$. En $y=0$ suman $(-b+b)/r^2=0$.

∎

A temperatura cero va un **sumidero** (signo $-1$, como el reflejo de una carga eléctrica en un conductor a tierra). Para una pared aislada va **otra fuente** igual: por simetría, nada cruza la pared. En un dominio no acotado conviene pedir además cómo crece la solución en el infinito; $G+y$ también se anula en la pared.

*Diagrama: **Las dos imágenes.** A la izquierda, la pared es una isoterma. A la derecha, las isotermas la cortan en ángulo recto: no hay flujo a través de ella.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-diagrama-9))

De $G$ sale enseguida la respuesta al borde. La normal exterior de la pared es $-y$, y

$$
\begin{gathered}-\frac{\partial G}{\partial n}=\frac{\partial G}{\partial y}\Big|_{y=0}\\=\frac1\pi\,\frac{b}{(x-a)^2+b^2},\end{gathered}
$$

que es el **núcleo de Poisson** del semiplano: $u(a,b)=\int_{-\infty}^\infty\dfrac{b\,g(x)\,dx}{\pi\,((x-a)^2+b^2)}$. El [Teorema 12.5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-representacion) se demostró en dominios acotados; aquí la fórmula da la solución acotada para $g$ acotada y continua, y lo anotamos sin demostrarlo.

### El disco

En el disco unidad la imagen de $\boldsymbol\xi\ne0$ es su **punto inverso** (*inverse point*) $\boldsymbol\xi^*=\boldsymbol\xi/|\boldsymbol\xi|^2$: en el mismo radio y a distancia $1/\rho$, con $\rho=|\boldsymbol\xi|$.

**Lema 12.15** (la distancia a la imagen). Si $|\mathbf x|=1$, entonces $\rho\,|\mathbf x-\boldsymbol\xi^*|=|\mathbf x-\boldsymbol\xi|$.

**Demostración · [Lema 12.15](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-inversion).** Desarrollando, $\rho^2|\mathbf x-\boldsymbol\xi^*|^2=\rho^2-2\,\mathbf x\cdot\boldsymbol\xi+1$, que es $|\mathbf x|^2-2\,\mathbf x\cdot\boldsymbol\xi+\rho^2=|\mathbf x-\boldsymbol\xi|^2$.

∎

*Diagrama: **El círculo de Apolonio.** Los puntos cuya distancia a $\boldsymbol\xi^*$ es siempre $1/\rho$ veces la distancia a $\boldsymbol\xi$ forman exactamente la circunferencia unidad.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-diagrama-10))

**Teorema 12.16** (imágenes en el disco). La función de Green de Dirichlet del disco unidad es, para $\boldsymbol\xi\ne0$,

$$
\begin{gathered}G(\mathbf x,\boldsymbol\xi)={}\\\frac1{2\pi}\ln\frac{\rho\,|\mathbf x-\boldsymbol\xi^*|}{|\mathbf x-\boldsymbol\xi|},\end{gathered}\tag{12.11}
$$

y para $\boldsymbol\xi=0$ es $-\ln|\mathbf x|/(2\pi)$.

**Demostración · [Teorema 12.16](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-disco).** Es $-\ln r/(2\pi)$ más $h=\ln(\rho\,|\mathbf x-\boldsymbol\xi^*|)/(2\pi)$, que es armónica en el disco porque $\boldsymbol\xi^*$ está fuera. En $|\mathbf x|=1$, por el [Lema 12.15](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-inversion), el cociente es $1$ y $G=0$. Con $\boldsymbol\xi=0$, $-\ln|\mathbf x|/(2\pi)$ ya vale $0$ en el borde.

∎

Con la fuente en $\boldsymbol\xi=(0{,}5;\,0)$, la imagen está en $(2;\,0)$ y en el centro $G(0,\boldsymbol\xi)=\ln2/(2\pi)=0{,}110318$. En un disco de radio $a$, la imagen es $a^2\boldsymbol\xi/|\boldsymbol\xi|^2$ y el cociente lleva además $1/a$.

**Concordancia con el cap. 5.** Escribe $\mathbf x$ en polares $(r,\theta)$ y $\boldsymbol\xi$ como $(\rho,\varphi)$, con $\psi=\theta-\varphi$. Entonces

$$
G=\frac1{4\pi}\ln\frac{1-2r\rho\cos\psi+r^2\rho^2}{r^2-2r\rho\cos\psi+\rho^2}.
$$

Derivando en $r$ y evaluando en $r=1$,

$$
-\frac{\partial G}{\partial r}\Big|_{r=1}=\frac1{2\pi}\,\frac{1-\rho^2}{1-2\rho\cos\psi+\rho^2}.
$$

Es exactamente el núcleo de la [fórmula de Poisson](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/05-laplace-en-el-plano.html), y el [Teorema 12.5](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-representacion) con $f=0$ la devuelve. Lo que allí salió sumando una serie aquí sale de una fuente y su imagen: los pesos de Poisson son el flujo que una fuente puntual deja salir por cada arco del borde.

> **Laboratorio interactivo: La fuente puntual: mueve una carga dentro del disco y mira la función de Green y su imagen**
>
> Arrastra la fuente o usa los deslizadores. Arranca en $(0{,}5;\,0)$, donde $G(0,\boldsymbol\xi)=0{,}110318$. Cambia a «solo la fuente» y mira cómo el borde deja de estar a cero. Abajo, el flujo que sale por cada ángulo del borde: con la imagen es el núcleo de Poisson. Lleva la fuente hacia el borde y sigue el pico.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#12-lab-5

> **En la práctica.** **Dónde se usa hoy.** El **método de elementos de frontera** (*boundary element method*) escribe la solución con funciones de Green y solo malla el borde; los simuladores de antenas como NEC (*Numerical Electromagnetics Code*) usan el **método de los momentos** (*method of moments*), de la misma familia. En acústica, el método de las fuentes imagen de Allen y Berkley (1979) calcula la respuesta de una sala rectangular reflejando la fuente en las paredes; la biblioteca de Python `pyroomacoustics` lo implementa. Y la reverberación por convolución de los editores de audio es la superposición de este capítulo: la señal de entrada es una suma de impulsos, y cada uno recibe la misma respuesta.

## Ejercicios

**Ejercicio 12.1** ★☆☆. Con la $G$ de la barra, resuelve $-u''=x$ en $(0,1)$, $u(0)=u(1)=0$.

**Pista.** Parte la integral en $\xi<x$ y $\xi>x$.

**Solución.** $u(x)=(1-x)\int_0^x\xi\cdot\xi\,d\xi+x\int_x^1(1-\xi)\,\xi\,d\xi$. Las integrales valen $x^3/3$ y $\tfrac16-\tfrac{x^2}2+\tfrac{x^3}3$, y al sumar queda $u=x(1-x^2)/6$. Se comprueba: $u''=-x$.

**Ejercicio 12.2** ★★☆. Construye la función de Green de $-u''=f$ con $u(0)=0$, $u'(1)=0$ y úsala con $f=1$.

**Pista.** $y_1=x$, $y_2=1$.

**Solución.** $W=-1$, $C=1$ y $G=x_<$. Con $f=1$: $u=\int_0^x\xi\,d\xi+x\int_x^1d\xi=x-x^2/2$. En efecto $u(0)=0$, $u'(1)=0$ y $-u''=1$.

**Ejercicio 12.3** ★★☆. En la barra con extremos a cero, demuestra que si $f\ge0$ entonces $u\ge0$, y que $|u(x)|\le\tfrac18\max|f|$.

**Pista.** $G\ge0$, y calcula $\int_0^1G(x,\xi)\,d\xi$.

**Solución.** $G$ es producto de números no negativos, así que $u=\int Gf\ge0$ si $f\ge0$. Además $\int_0^1G\,d\xi$ es la solución con $f=1$, $x(1-x)/2$, cuyo máximo es $\tfrac18$. Luego $|u|\le\int G\,|f|\le\tfrac18\max|f|$: el problema depende continuamente de los datos.

**Ejercicio 12.4** ★★☆. ¿Para qué constante $c$ tiene solución $-u''-\pi^2u=x-c$, $u(0)=u(1)=0$? Hállalas todas.

**Pista.** Usa la [Teorema 12.11](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#edp12-resonancia). $\int_0^1x\operatorname{sen}\pi x\,dx=1/\pi$.

**Solución.** $\int(x-c)\operatorname{sen}\pi x=(1-2c)/\pi=0$ da $c=\tfrac12$. Una particular de $u''+\pi^2u=\tfrac12-x$ es $(\tfrac12-x)/\pi^2$; para anular los extremos se suma $-\cos(\pi x)/(2\pi^2)$. Todas: $u=\dfrac{\tfrac12-x-\tfrac12\cos\pi x}{\pi^2}+B\operatorname{sen}\pi x$.

**Ejercicio 12.5** ★★☆. En el semiplano, demuestra que $\int$ del núcleo de Poisson vale $1$, y resuelve Laplace con $g=1$ para $x>0$ y $g=0$ para $x<0$.

**Pista.** Es la derivada de una arcotangente.

**Solución.** $\int\dfrac{b\,dx}{\pi((x-a)^2+b^2)}=\dfrac1\pi\arctan\dfrac{x-a}b$, que entre $-\infty$ e $\infty$ vale $1$. Integrando solo en $x>0$: $u(a,b)=\tfrac12+\tfrac1\pi\arctan\dfrac ab$. En $a=0$ vale $\tfrac12$.

**Ejercicio 12.6** ★★☆. Halla con imágenes la función de Green de Dirichlet del cuadrante $x>0$, $y>0$.

**Pista.** Dos paredes: hacen falta tres imágenes.

**Solución.** Con la fuente en $(a,b)$, se refleja en cada eje y luego en los dos: cargas $-1$ en $(a,-b)$ y $(-a,b)$, y $+1$ en $(-a,-b)$. $G=\dfrac1{2\pi}\ln\dfrac{r_{(a,-b)}\,r_{(-a,b)}}{r_{(a,b)}\,r_{(-a,-b)}}$. En $y=0$ se emparejan distancias iguales y el cociente es $1$; lo mismo en $x=0$.

**Ejercicio 12.7** ★★★. Demuestra que en el disco unidad $\rho^2|\mathbf x-\boldsymbol\xi^*|^2-|\mathbf x-\boldsymbol\xi|^2=(1-|\mathbf x|^2)(1-\rho^2)$ y deduce que $G>0$ dentro.

**Pista.** Desarrolla los dos cuadrados.

**Solución.** $(|\mathbf x|^2\rho^2-2\mathbf x\cdot\boldsymbol\xi+1)-(|\mathbf x|^2-2\mathbf x\cdot\boldsymbol\xi+\rho^2)=(1-|\mathbf x|^2)(1-\rho^2)$. Dentro es positivo, así que el cociente del logaritmo en [(12.11)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#eq:edp12-disco) es mayor que $1$.

**Ejercicio 12.8** ★★★. Con la galería, usa [(12.9)](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/12-funcion-de-green.html#eq:edp12-modos) en $x=\xi=\tfrac12$ para sumar $\sum_{j\ge0}1/(2j+1)^2$.

**Pista.** $G(\tfrac12,\tfrac12)=\tfrac14$.

**Solución.** $\tfrac14=\sum_n2\operatorname{sen}^2(n\pi/2)/(n^2\pi^2)=\dfrac2{\pi^2}\sum_{n\ \text{impar}}\dfrac1{n^2}$. Luego la suma es $\pi^2/8$, como en el [cap. 4](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html).

## Con la IA

### Prompt para la IA: Construir Green paso a paso

```
Dame un problema de contorno en una dimensión con condiciones homogéneas. Pídeme y1, y2, el wronskiano, la constante y la comprobación del salto de la derivada, de a un paso, y corrígeme sin darme la solución. Incluye un caso en el que no exista función de Green.
```

### Prompt para la IA: Imágenes en otras geometrías

```
Propónme un dominio donde el método de las imágenes funcione (cuadrante, franja, semiespacio, esfera) y uno donde no. Pídeme que ponga las imágenes y sus signos y comprueba conmigo la condición en cada pared.
```

## La idea clave

Una fuente puntual es un pulso de área $1$ llevado al límite, y su respuesta, $G$, se construye pidiendo tres cosas: resolver la ecuación homogénea fuera del punto, cumplir el borde y saltar lo justo en la fuente. Después no queda nada que resolver: cada dato se convierte en una integral contra $G$ o contra su derivada normal. **Si se sabe la respuesta a una fuente puntual, se sabe la respuesta a cualquier fuente: es la función de Green.**

## Pruébate

### Pruébate

- **¿Qué cumple $G$ en $x=\xi$?**
  Respuesta: Es continua y $p\,G'$ baja en $1$.
- **¿Por qué no es $\delta$ una función?**
  Respuesta: Porque ninguna función nula fuera de un punto tiene integral $1$.
- **¿Para qué se corrige la solución fundamental con $h$?**
  Respuesta: Para que $G$ valga cero en el borde y desaparezca el dato que no se conoce.
- **¿Qué pasa en $k=n\pi$ con una fuente fuera de los nodos del modo $n$?**
  Respuesta: No hay solución.
- **¿Por qué no hay función de Green ordinaria con todo el borde aislado?**
  Respuesta: Porque el flujo que sale es cero y no puede igualar a la fuente.
- **¿Qué significa la simetría de $G$?**
  Respuesta: Que fuente y punto de medida se pueden intercambiar.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cuál es la respuesta a una fuerza puntual dentro de un fluido muy viscoso, y para qué sirve al estudiar cómo nadan las bacterias?
   Pista: busca «Stokeslet».
2. ¿Cómo usa la sismología funciones de Green para pasar del deslizamiento de una falla a las ondas que registra una estación?
   Pista: busca «seismic representation theorem Green's function».
3. ¿Qué condición se pide en el infinito a Helmholtz para que una antena solo emita?
   Pista: busca «Sommerfeld radiation condition».
4. ¿Cómo transforma la inversión de Kelvin las funciones armónicas?
   Pista: busca «Kelvin transform».
5. ¿Qué es el teorema de reciprocidad de Maxwell-Betti en estructuras?
   Pista: busca «Betti's theorem».

## Para saber más

### Para saber más

- [Green's function](https://en.wikipedia.org/wiki/Green%27s_function) · definición, construcción y tablas por ecuación, en inglés
- [Dirac delta function](https://en.wikipedia.org/wiki/Dirac_delta_function) · la delta como límite y como distribución, en inglés
- [Method of image charges](https://en.wikipedia.org/wiki/Method_of_image_charges) · las imágenes en electrostática, con el plano y la esfera, en inglés
- [Helmholtz equation](https://en.wikipedia.org/wiki/Helmholtz_equation) · de dónde sale y dónde aparece, en inglés
- [solve_bvp](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_bvp.html) · la función de SciPy que usa la práctica, en inglés
- [Simulación de salas con pyroomacoustics](https://pyroomacoustics.readthedocs.io/en/pypi-release/pyroomacoustics.room.html) · el método de las fuentes imagen en Python, en inglés
- [George Green en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Green/) · su ensayo de 1828, donde aparecen estas funciones, en inglés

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
