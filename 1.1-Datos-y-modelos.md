### 1.1 Datos y modelos
En esta sección establecemos la base conceptual para el análisis estadístico, diferenciando claramente entre el fenómeno aleatorio observado y la medida de probabilidad que lo describe.  

#### 1.1.1 Fenómeno aleatorio y variable observada

> “Se observa una realización de un fenómeno aleatorio, digamos X. Este puede ser un elemento aleatorio de varios tipos: número (variable aleatoria), un vector de dimensión finita (vector aleatorio), una función, etc.  
> La premisa principal es que el carácter aleatorio de X se concibe como una realización de un fenómeno aleatorio que tiene una distribución de probabilidad P, donde la distribución P es desconocida ya sea en su totalidad o en algún detalle específico (por ejemplo, su soporte, su media, etc.). Es de interés conocer P. Si la medida de probabilidad P fuese conocida, entonces no hay problema estadístico propiamente, pues el problema estadístico tiene que ver con _inferir_ la propiedad desconocida de P con base en X.” [Ver referencia 1]

- **Definición de X**  
  - **X** puede ser un valor real $X \in \mathbb{R}$, un vector en $\mathbb{R}^n$, o incluso una función $\;X: [0,1]\to\mathbb{R}$.  
- **Medida de probabilidad P**  
  - Desconocida: soporte, media, varianza, etc.  
  - Objetivo estadístico: _inferir_ características de \(P\) a partir de la muestra (la realización de X).

#### 1.1.2 Incertidumbre inductiva vs. estocástica

> “La observación **X** está dada, por lo que no hay incertidumbre tal como la hay en la teoría de probabilidad desarrollada anteriormente en el curso. Antes, fue concebida una estructura $(\Omega, \mathcal{F}, P)$ para enfrentar el que haya incertidumbre acerca del valor de **X**. En el problema estadístico, el valor de **X** ha sido observado, y la incertidumbre radica en otro punto: radica en que existe duda acerca de cuál **P** es la que produjo el valor **X**. En algunas ocasiones se utilizan los términos _incertidumbre estocástica_ e _incertidumbre inductiva_ para distinguir estos dos tipos. Es común que estos se confundan entre sí, porque en estadística matemática la teoría de probabilidad constituye también una de las maneras naturales de afrontar la cuantificación de incertidumbre inductiva. En cualquier caso, el concebir a **P** como medida de probabilidad es la base para formular soluciones a la incertidumbre inductiva. Con este lenguaje, probabilidad y estadística son problemas diferentes y de cierta manera inversos. Teoría de probabilidad tiene que ver con cuantificar incertidumbre acerca de **X** y teoría estadística con cuantificar incertidumbre acerca de **P** a la luz de haber ya observado **X**.”[Ver referencia 1]

- **Incertidumbre estocástica**: duda previa sobre el valor de X, modelada por $(\Omega,\mathcal{F},P)$.  
- **Incertidumbre inductiva**: tras observar X, la incertidumbre se desplaza a la ley generadora P.

---

#### 1.1.3 Ejemplos en Matemática Aplicada e Ingeniería de Sistemas

1. **Modelado de tiempos de respuesta en redes**  
   - $X$: tiempo de llegada de paquetes (variable continua).  
   - $P$: distribución de retardo desconocida; objetivo: estimar parámetros de una ley de colas M/M/1.  

2. **Estimación de parámetros en ecuaciones diferenciales estocásticas**  
   - $X(t)$: trayectoria observada de un proceso de Itô.  
   - $P$: ley del proceso (por ejemplo, coeficientes de difusión y deriva), inferidos a partir de trayectorias discretas.  

3. **Calibración de sensores en sistemas de control**  
   - $X$: lecturas del sensor (vector aleatorio).  
   - $P$: distribución conjunta desconocida de ruido; se estima para diseñar filtros de Kalman óptimos.  

---

Con esta distinción clara entre dato observado y modelo probabilístico, estamos listos para construir estimadores y desarrollar la inferencia estadística en las secciones siguientes. 

