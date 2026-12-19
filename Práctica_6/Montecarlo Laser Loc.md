# Montecarlo Laser Loc  
## Objetivo de la práctica  
En esta práctica tenemos que programar un robot equipado con un sensor láser y con odometría para que se autolocalice de forma fiable en una casa de la que ya conocemos el mapa. Al comenzar, el robot desconoce tanto su posición como su orientación, y tiene que estimarlas utilizando únicamente el láser y la odometría. El enunciado pedía implementar un algoritmo de localización probabilística muestreada, concretamente Montecarlo adaptativo (AMCL), del mismo tipo que el que se utiliza en Nav2.  

La idea del algoritmo es llenar el mapa de partículas, donde cada una representa una pose posible del robot y almacena su posición, su orientación y un peso. Cuando el robot se desplaza, las partículas se mueven con él. A continuación se compara el láser real con el que obtendría cada partícula, de modo que las más compatibles reciben mayor peso. Mediante el algoritmo de la ruleta se genera una nueva población y, progresivamente, las partículas se concentran en torno a la posición real del robot.  

Además de lo anterior, el enunciado nos pedía que el número de partículas fuese adaptativo, menor cuando el robot está bien localizado y mayor cuando está perdido, que la población se reiniciase en posiciones aleatorias si degeneraba, y que la pose estimada se entregase y se visualizase claramente en cada iteración.  


## Desarrollo de la práctica  
El programa es un filtro de partículas que sigue los ingredientes de las diapositivas de localización probabilística muestreada: una población de partículas que representa la distribución de probabilidad de la pose del robot, un modelo de movimiento que desplaza las partículas, un modelo de observación que actualiza sus pesos y el algoritmo de la ruleta para crear la población siguiente. Sobre esto se añade lo que hace al filtro adaptativo (AMCL): el tamaño de la población cambia según lo localizado que esté el robot. Todo funciona dentro del mismo bucle (a 10 Hz), junto con un movimiento sencillo del robot. El programa sigue estos pasos:  
### 1. Mapa y conversión de coordenadas  
El mapa se obtiene con `WebGUI.getMap()`y se transforma en una matriz que distingue las celdillas libres, blancas, de las celdillas de los obstáculos, negras.  
Las partículas se expresan en metros y el mapa en celdillas. LLamar a `mapToPose`para cada rayo de cada partícula resultaría demasiado costoso, por lo que solo se invoca tres veces durante la inicialización, en (0,0), (1000,0) y (0,1000), y a partir de esos puntos se calcula una transformación lineal entre ambos sistemas. De este modo, el resto de operaciones se realiza con numpy.  
### 2. Población inicial  
Se generan hasta 1500 partículas distribuidas uniformemente por las celdillas libres, con orientación aleatoria en el intervalo [-π,π] y con el mismo peso. Al generarlas únicamente en celdillas libres, se evita que algunas comiencen dentro de una pared.  
### 3. Actualización solo cuando el robot se mueve  
El filtro solo ejecuta el ciclo de predicción, corrección y remuestreo cuando la odometría indica que el robot se ha desplazado más de 0'15 m o ha girado más de 0'15 rad desde la última actualización. La teoría bayesiana exige que las observaciones sean independientes, y dos barridos tomados casi en el mismo punto están fuertemente correlacionados.  
### 4. Modelo probabilístico de movimiento  
El movimiento no se obtiene a partir de las órdenes de velocidad, sino de la odometría incremental. Entre dos lecturas, se calcula un giro inicial, la distancia recorrida y un giro final. A cada partícula se le aplica ese movimiento con su propia muestra de ruido gaussiano, una por cada componente:  
```python
r1 = rot1 - rng.normal(0, A1 * abs(rot1) + A2 * trans + 0.005, n)  
d  = trans - rng.normal(0, A3 * trans + A4 * (abs(rot1) + abs(rot2)) + 0.005, n)  
r2 = rot2 - rng.normal(0, A1 * abs(rot2) + A2 * trans + 0.005, n)  
```  
De este modo, las partículas no realizan exactamente el mismo desplazamiento. La nube se dispersa ligeramente al avanzar, y es la observación del láser la que vuelve a concentrarla.  
El láser llega con un retraso aproximado de 0'5 segundos respecto a la odometría. Para compensarlo, mantengo un historial de odometría y, al actualizar el filtro, utilizo la lectura correspondiente a ese instante, de forma que el movimiento y la observación se refieren al mismo momento.  
### 5. Modelo probabilístico de observación láser    
La probabilidad de una pose depende de lo que se parezcan el láser real y el láser teórico que se vería desde esa pose según el mapa.  
+ **Láser real:** `HAL.getLaserData()` da 180 lecturas, una por grado, con el frente en el índice 90, así que el ángulo de cada rayo respecto al frente es `i - 90` grados. Las lecturas no válidas (`nan` e `inf`) se sustituyen por el alcance máximo.
+ **Láser teórico:** desde la pose de la partícula, cada rayo avanza en pasos de tres celdillas (unos 3 cm) hasta que encuentra un obstáculo, sale del mapa o alcanza el rango máximo. Para reducir el coste computacional se utilizan 18 de los 180 rayos, y se calculan a la vez todos los rayos de todas las partículas con numpy, retirando del cálculo los que ya han chocado.
+ **Comparación:** la distancia teórica de cada rayo se compara con la real mediante una gaussiana a la que se suma una componente uniforme. Esta última evita que un obstáculo que no está en el mapa, como un mueble, deje a una partícula correcta con peso nulo.
```python
dz = medido - laser_teorico(...)   
p  = Z_HIT * np.exp(-0.5 * (dz / SIGMA) ** 2) / (SIGMA * np.sqrt(2 * np.pi)) + Z_RAND / max_range  
ll = np.log(p).sum(axis=1)  
pw = np.exp((ll - ll.max()) / TEMPER)  
pw /= pw.sum()
```
Los pesos se normalizan para que sumen 1, que es lo que necesita la ruleta.  
### 6. Remuestreo por ruleta  
La población siguiente se crea con el algoritmo de la ruleta. Cada partícula ocupa un sector proporcional a su peso normalizado y se tiran tantas bolas como partículas se necesitan. Las partículas probables se copian varias veces y las improbables desaparecen, de modo que la nueva población representa la probabilidad a posteriori.  
```python
acumulado = np.cumsum(w)  
i = np.searchsorted(acumulado, rng.random(m) * acumulado[-1])
```
Tras clonar, se añade un pequeño ruido gaussiano (0'02 m en posición y 0'01 rad en orientación) para que los clones de una misma partícula no se queden exactamente en el mismo punto y la población pueda seguir explorando alrededor.  
### 7. Número adaptativo de partículas  
En esta parte utilizo la idea de AMCL que hemos visto en las diapositivas, y se hace con KLD-sampling, que cuenta las celdas del espacio de estados (x,y,θ) ocupadas por las partículas.  
+ **Perdido:** las partículas están repartidas por varias habitaciones, ocupan muchas celdas y se utilizan hasta 1500 partículas para cubrir todas las hipótesis.
+ **Localizado:** la nube está concentrada, ocupa pocas celdas y la población baja hasta un mínimo de 150.
Mientras el robot no está localizado, la población no baja de 1500 partículas. Así no se pierden hipótesis de forma prematura cuando el filtro todavía no ha visto lo suficiente.
### 8. Recuperación ante la pérdida de localización  
El algoritmo incorpora dos mecanismos de recuperación:  
+ **Reinicio**: se calcula una calidad para la mejor partícula, que vale 1 cuando encaja casi perfectamente con el láser. Si permanece por debajo de 0'05 durante 10 actualizaciones consecutivas, la población se reinicia con 1500 partículas al azar por todo el mapa. Se esperan 10 actualizaciones y no una sola para que una lectura mala aislada no tire una población que estaba bien localizada.  
+ **Inyección de partículas**: se calculan dos medias de la probabilidad que el láser asigna a las partículas, una rápida y otra lenta. Cuando la rápida cae por debajo de la lenta, hasta un 5% de la población se sustituye por partículas aleatorias, lo que permite recuperar hipótesis que la ruleta había eliminado.
  
### 9. Estimación de la pose  
Para calcular la pose, se selecciona la partícula de mayor peso y se calcula la media ponderada de las partículas situadas a menos de un metro de ella. La orientación se obtiene con la media circular, usando `atan2` de la suma ponderada de senos y cosenos, puesto que la media directa de los ángulos 179° y -179° daría 0°.  
También se calculan la dispersión de ese grupo y su confianza, entendida como el peso total que concentra. El robot se considera localizado (`LOCALIZADO`) cuando la dispersión es inferior a 0'3 metros, la confianza es superior a 0'8 y ha recorrido al menos 2 metros desde el inicio o desde el último reinicio.  
La pose estimada se calcula antes del remuestreo, porque después de la ruleta todas las partículas vuelven a tener el mismo peso.  
### 10. Movimiento del robot  
El movimiento es el más sencillo posible, el robot avanza a 0'4 m/s y, si el láser ve algo a menos de 0'7 metros por delante, gira en el sitio a 0'8 rad/s hacia el lado con más espacio hasta tener más de 1'2 metros libres.  
## Problemas encontrados y sus soluciones  
1. Uno de los problemas que me encontré fue que la calidad se quedaba siempre en 0'04 y la nube no se encontraba. Esto se debía al formato del mapa, ya que los valores llegaban entre 0 y 1 y se comparaban con 128. Para arreglarlo, escalé la imagen a 0-255 antes de binarizarla.  
2. Otro problema fue que las partículas no se veían. Con pesos normalizados de 1/1500 el visualizador las dibujaba casi transparentes, por lo que para solucionarlo envié el peso relativo al máximo.  
3. Con las partículas, una vez que conseguí que se vieran, también aparecían en las zonas negras del mapa. El origen era el orden de las coordenadas (fila, columna), lo cual conseguí solucionar con lo explicado anteriormente en el apartado del mapa.

## Resultado  
En el visualizador aparecen dos robots, uno es el robot real y el otro es la pose estimada, dibujada con `showPosition`. Compararlos permite comprobar visualmente la precisión del algoritmo.  
Al comenzar, las partículas están repartidas por las zonas libres de la casa.  
<img width="694" height="334" alt="Captura de pantalla 2026-12-19 a las 17 12 43" src="https://github.com/user-attachments/assets/3d440e25-2e25-4e13-9685-0f8ae4232914" />  

En cuanto el robot se desplaza, la mayor parte se concentra en torno a la posición real y sigue al robot durante su recorrido. A veces quedan algunos grupos pequeños en otras estancias, que desaparecen poco a poco.   
<img width="674" height="316" alt="Captura de pantalla 2026-12-19 a las 17 16 11" src="https://github.com/user-attachments/assets/3ba0c990-4a59-4c9e-8c8a-8af4be7f76ab" />

Cuando la nube se compacta y el robot ha recorrido unos metros, la consola pasa de `buscando`a `LOCALIZADO`y la población baja hacia las 150 partículas.  



https://github.com/user-attachments/assets/1114aa93-bcc1-4427-80ae-248c6a7d64c8  


## Conclusión  
La solución localiza al robot en la casa con un filtro de partículas, el cual contiene un modelo de movimiento basado en el incremento de la odometría con ruido gaussiano, un modelo de la observación que compara 18 rayos del láser real con el láser teórico de cada partícula, y el algoritmo de la ruleta para generar cada población. El reinicio cuando ni la mejor partícula encaja y la inyección de partículas aleatorias permiten recuperarse de convergencias equivocadas, y el número adaptativo de partículas reduce el coste una vez localizado.  
La diferencia de mi código final con las primeras versiones es que me enfoqué en comprobar los datos antes de modificar el algoritmo, porque la mayoría de los fallos estaban en el formato del mapa, el orden de los ejes y el retraso del láser, y no en el filtro.  















