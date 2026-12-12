# Montecarlo Laser Loc  
## Objetivo de la práctica  
El objetivo de esta práctica es que un robot equipado con un láser y odometría se autolocalice de forma fiable en un entorno doméstico cuyo mapa es conocido. La posición y la orientación iniciales del robot no son conocidas, por lo que se deben estimar a partir del láser y de la odometría.  
Para ello, implementamos un algoritmo de localización probabilística muestreada, concretamente Montecarlo. El algoritmo mantiene una población de partículas, cada una de las cuales representa una pose posible del robot y almacena su posición (x,y), su orientación y un peso. Cuando el robot se desplaza, las partículas se mueven con él. A continuación se compara el láser real con el que obtendría cada partícula, de modo que las más compatibles reciben mayor peso. Mediante el algoritmo de la ruleta se genera una nueva población y, progresivamente, las partículas se concentran en torno a la posición real.  

## Visión general  
El programa es un bucle a 10 Hz que repite los siguientes pasos:  
1. Lectura del láser y de la odometría, y movimiento del robot.
2. Si el robot se ha desplazado lo suficiente, actualización de las partículas con el modelo de movimiento.
3. Cálculo del peso de cada partícula comparando su láser teórico con el real.
4. Generación de la nueva población mediante la ruleta, con tamaño adaptativo.
5. Estimación de la pose y visualización de las partículas y de la pose estimada.







