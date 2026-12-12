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
