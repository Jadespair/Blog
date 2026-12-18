# Montecarlo Laser Loc  
## Objetivo de la práctica  
En esta práctica tenemos que programar un robot equipado con un sensor láser y con odometría para que se autolocalice de forma fiable en una casa de la que ya conocemos el mapa. Al comenzar, el robot desconoce tanto su posición como su orientación, y tiene que estimarlas utilizando únicamente el láser y la odometría. El enunciado pedía implementar un algoritmo de localización probabilística muestreada, concretamente Montecarlo adaptativo (AMCL), del mismo tipo que el que se utiliza en Nav2.  

La idea del algoritmo es llenar el mapa de partículas, donde cada una representa una pose posible del robot y almacena su posición, su orientación y un peso. Cuando el robot se desplaza, las partículas se mueven con él. A continuación se compara el láser real con el que obtendría cada partícula, de modo que las más compatibles reciben mayor peso. Mediante el algoritmo de la ruleta se genera una nueva población y, progresivamente, las partículas se concentran en torno a la posición real del robot.  

Además de lo anterior, el enunciado nos pedía que el número de partículas fuese adaptativo, menor cuando el robot está bien localizado y mayor cuando está perdido, que la población se reiniciase en posiciones aleatorias si degeneraba, y que la pose estimada se entregase y se visualizase claramente en cada iteración.  

## Visión general  
El programa es un bucle a 10 Hz que repite los siguientes pasos:  
1. Lectura del láser y de la odometría, y movimiento del robot.
2. Si el robot se ha desplazado lo suficiente, actualización de las partículas con el modelo de movimiento.
3. Cálculo del peso de cada partícula comparando su láser teórico con el real.
4. Generación de la nueva población mediante la ruleta, con tamaño adaptativo.
5. Estimación de la pose y visualización de las partículas y de la pose estimada.

## Desarrollo de la práctica  
### 1. Mapa y conversión de coordenadas  
El mapa se obtiene con `WebGUI.getMap()`y se transforma en una matriz que distingue las celdillas libres, blancas, de las celdillas de los obstáculos, negras.  
Las partículas se expresan en metros y el mapa en celdillas. LLamar a `mapToPose`para cada rayo de cada partícula resultaría demasiado costoso, por lo que solo se invoca tres veces durante la inicialización, en (0,0), (1000,0) y (0,1000), y a partir de esos puntos se calcula una transformación lineal entre ambos sistemas. De este modo, el resto de operaciones se realiza con numpy.  
### 2. Población inicial  
Se generan hasta 1500 partículas distribuidas uniformemente por las celdillas libres, con orientación aleatoria en el intervalo [-π,π] y con el mismo peso. Al generarlas únicamente en celdillas libres, se evita que algunas comiencen dentro de una pared.  
### 3. Modelo de movimiento  
El movimiento no se obtiene a partir de las órdenes de velocidad, sino de la odometría incremental. Entre dos lecturas, se calcula un giro inicial, la distancia recorrida y un giro final. A cada partícula se le aplica ese movimiento con su propia muestra de ruido gaussiano, una por cada componente:  
```python
r1 = rot1 - rng.normal(0, A1 * abs(rot1) + A2 * trans + 0.005, n)  
d  = trans - rng.normal(0, A3 * trans + A4 * (abs(rot1) + abs(rot2)) + 0.005, n)  
r2 = rot2 - rng.normal(0, A1 * abs(rot2) + A2 * trans + 0.005, n)  
```  
De este modo, las partículas no realizan exactamente el mismo desplazamiento. La nube se dispersa ligeramente al avanzar, y es la observación del láser la que vuelve a concentrarla.  
### 4. Modelo de observación. Láser teórico  
Desde la pose de cada partícula se simula un láser sobre el mapa. Cada rayo avanza en pasos de tres celdillas hasta que encuentra un obstáculo, sale del mapa o alcanza el rango máximo del sensor.  
Utilizo 18 de los 180 rayos, los cuales se calculan simultáneamente para todas las partículas mediante numpy. Los rayos que ya han colisionado se van retirando del cálculo, de forma que no se emplea tiempo en rayos que han terminado.  
### 5. Pesos y fusión probabilística  
La distancia teórica de cada rayo se compara con la real mediante una gaussiana a la que se suma una componente uniforme. Esta última evita que un obstáculo no presente en el mapa, como un mueble, deje a una partícula correcta con peso nulo. Se trabaja con algoritmos, de forma que el producto de probabilidades de todos los rayos se convierte en una suma:  
```python   
dz = medido - laser_teorico(...)  
p  = Z_HIT * np.exp(-0.5 * (dz / SIGMA) ** 2) / (SIGMA * np.sqrt(2 * np.pi)) + Z_RAND / max_range  
ll = np.log(p).sum(axis=1)  
pw = np.exp((ll - ll.max()) / TEMPER)  
pw /= pw.sum()
```
El factor `TEMPER = 3`suaviza los pesos, ya que los rayos que inciden sobre una misma pared no son independientes entre sí. Finalmente, los pesos se normalizan para que sumen 1.  
### 6. Ruleta y tamaño adaptativo  
La nueva población se genera con el algoritmo de la ruleta. Cada partícula ocupa una porción proporcional a su peso, de modo que las de mayor peso se seleccionan con más frecuencia.  
```python
acumulado = np.cumsum(w)  
i = np.searchsorted(acumulado, rng.random(m) * acumulado[-1])
```
El tamaño de la población se determina con KLD-sampling, que cuenta las celdas del espacio de estados (x,y,θ) ocupadas por las partículas. Una nube dispersa ocupa muchas celdas y requiere una población grande, de hasta 1500 partículas, mientras que una nube compacta ocupa pocas y se reduce hasta un mínimo de 150. Mientras el robot no está localizado, la población no baja de 1500 partículas, para no perder hipótesis de forma precipitada.   
### 7. Recuperación ante pérdida de localización  
El algoritmo incorpora dos mecanismos de recuperación:  
+ **Reinicio**: si la calidad de la mejor partícula se mantiene por debajo de 0'05 durante 10 actualizaciones consecutivas, se reinicia toda la población en posiciones aleatorias.
+ **Inyección de partículas**: se calculan dos medias de la probabilidad que el láser asigna a las partículas, una rápida y otra lenta. Cuando la rápida cae por debajo de la lenta, hasta un 5% de la población se sustituye por partículas aleatorias, lo que permite recuperar hipótesis que la ruleta había eliminado.
  







