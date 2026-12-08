# Laser Mapping, mapa de ocupación probabilístico  
  
## Objetivo de la práctica  
El objetivo de esta práctica es que un robot equipado con un sensor láser y con autolocalización (`HAL.getOdom`) construya, mientras recorre de forma autónoma la nave industrial, un mapa de ocupación probabilístico en forma de rejilla.  
A la par de crear el mapa, se nos propone repetir esa construcción con `HAL.getOdom2`y `HAL.getOdom3`, los cuales tienen más ruido y así, observar cómo se deteriora el mapa.    
## Visión general  
El programa es un bucle a 10 Hz que repite cuatro pasos:  
1. Leer la pose (`HAL.getOdom`) y el barrido láser.
2. Actualizar el mapa si el barrido aporta una observación independiente.
3. Decidir el movimiento. Ir hacia la siguiente zona sin ver, con una capa de seguridad que usa el láser.
4. Enviar el mapa a la interfaz cada segundo.  
Antes de empezar a mapear, el robot hace una breve calibración del láser (unos 4 segundos) durante la que no se integra el mapa.
  
## Construcción del mapa  
El mapa tiene 970 x 1500 píxeles y la conversión de metros a píxeles la hace `WebGUI.poseToMap`. Llamarla una vez por rayo era demasiado lento, por lo que hice que se llamara solo tres veces al arrancar (en (0,0), (20,0) y (0,20)) y de ahí se deduce una transformación lineal `[columna, fila] = origen + A * [x,y]`. Se mide a 20 metros para que el redondeo a píxeles enteros apenas afecte a la escala. Con esta transformación se proyectan los 360 rayos a la vez con **numpy**. En este mundo equivale a unos 23'5 píxeles por metro, es decir, un píxel mide unos 4 centímetros.  

En cuanto a la orientación y la calibración del láser, el láser de 360 rayos tiene un rango de 0'20 a 3'50 metros, y ángulos que van entre 1'57 y 7'85 radianes. Estos ángulos no se pueden usar tal cual como ángulos respecto al frente del robot (fue mi primera suposición, la cual explico en el apartado de problemas), así que el robot calibra el láser al arrancar:  
1. Toma un primer barrido en el sitio.
2. Avanza 0'4 metros en recta y toma un segundo barrido.
3. Gira unos 0'5 radianes y toma el tercero.
En mi prueba, el primer rayo apunta al frente del robot y el abanico gira en sentido antihorario. Durante la calibración el robot se mueve despacio (0'15 m/s y 0'4 rad/s) y no se integra el mapa.

### Modelo sensorial axial  
El haz del láser apenas se abre, de modo que cada rayo se trata como una línea recta, usando geometría axial:  
+ Los rayos con distancia menor que el rango mínimo (0'20 metros) se descartan.  
+ **Rayo con impacto** (distancia menor que el rango máximo menos 10 cm). Las celdas del rayo hasta 2 píxeles antes del impacto son libres, y son ocupadas el píxel del impacto y el siguiente, para que la pared tenga un poco de grosor. Los 2 píxeles intermedios no se actualizan, así un rayo rasante a una pared fina no la borra.
+ **Rayo sin impacto** (el láser no devuelve nada o la distancia está entre 3'40 y 3'50 metros). Todo el rayo es libre y no se marca ninguna pared.
+ Cada celda se actualiza una sola vez por barrido, y una celda de impacto no se marca también como libre en el mismo barrido.
Las probabilidades del modelo son 0'7 para ocupado y 0'4 para libre.

### Regla de Bayes  
La actualización de cada celda es  
`p_mapa(t) = p_obs / p_apriori * p_mapa(t-1)`  
Como p_apriori = 1, basta multiplicarlo por p_obs. Trabjando con logaritmos el producto se convierte en una suma, ocupando suma log(0'7/0'3) ≈ + 0'85 y libre suma log(0'4/0'6) ≈ - 0'41. En código se ve así:  
```python
lo[libres] += L_FREE
lo[ocupadas] += L_OCC
np.clip(log_odds, L_MIN, L_MAX, out=log_odds)
```   

### Saturación  
El ratio se limita a ρ ∈ [0'03; 30], es decir, el log_odds queda entre -3'5 y +3'4. Esto acota la inercia, una celda saturada como ocupada se corrige tras unas nueve lecturas libres, y una saturada como libre tras unas cinco ocupadas. Los obstáculos nuevos se incorporan antes que los huecos, que es lo prudente. Sin saturación, una celda vista 100 veces como pared necesitaría unas 200 lecturas libres para borrarse.  


### Cuándo se integra un barrido  
Para que las observaciones sean independientes y el mapa no se emborrone, un barrido solo se va a intregar si se cumple lo siguiente:  
+ El robot se ha movido más de 0'10 metros o ha girado más de 0'10 radianes desde el último barrido integrado. El primer barrido tras la calibración siempre se integra, no se aplica esta condición.
+ No está girando deprisa, la velocidad angular medida y ordenada de 0'30 rad/s o menos. Durante un giro rápido, la odometría y el láser no están bien sincronizados y las paredes salen dobles.
  
## Exploración  
La idea es que, con un alcance de 3'5 metros, basta recorrer el perímetro de la nave para ver también buena parte del interior sin meterse en las estanterías.  
### Mapa grueso  
Para planificar, el mapa fino se resume en bloques de 4x4 píxeles. Un bloque es ocupado si algún píxel tiene log_odds mayor que 1'0, libre si más de la mitad de sus píxeles están por debajo de -0'3 y no es ocupado y, desconocido en el resto. Se descartan las bolsas de zona sin ver demasiado finas (menos de unos 0'5 metros), porque no merece la pena ir a mirarlas.  
Alrededor de los obstáculos se deja un margen de seguridad de 6 bloques, unos 1 metro, si con ese margen no hay camino, se reintenta con 4 bloques, unos 0'7 metros. El margen es adaptativo, el robot nunca puede acercarse a un obstáculo más de lo que ya está, de modo que si arranca dentro del margen puede alejarse o ir en paralelo, pero no meterse hacia el obstáculo.  

### Paredes y zonas por explorar  
+ Se consideran **paredes** los conjuntos conectados de obstáculos con 6 metros o más de extensión. Las estanterías, más pequeñas, siguen siendo obstáculos pero no cuentan como pared.
+ Un **objetivo** es una celda transitable desde la que se puede mirar una zona sin explorar, está a menos de unos 1'7 metros de una celda libre pegada a zona desconocida, que a su vez está a 0'5 metros o más de cualquier obstáculo.
+ Primero se exploran los objetivos dentro de una banda de unos 2'4 metros pegada a las paredes. Cuando no queda nada ahí, se pasa a las zonas abiertas que quedan, donde, solo cuentan las zonas sin ver de más de 1 metro de anchura.

### Elección de destino y camino  
Desde el robot se lanza una búsqueda en anchura de 4 vecinos sobre las celdas transitables, que da la distancia a todas ellas. El destino es la celda objetivo de menor coste, `coste = distancia + PESO_GIRO * giro_necesario`  
El término del giro hace que prefiera seguir hacia delante antes que dar la vuelta. Se mantiene la meta anterior mientras siga siendo válida, para evitar cambios constantes. Cada dos segundos se replanifica. Para que una meta se descarte se debe alcanzar a menos de 0'6 metros o tras 25 segundos sin conseguirlo, y la zona alrededor de las metas descartadas pasa a una lista negra.  

### Modos  
+ **BUSCAR**: todavía no se ve ninguna pared grande, avanza recto por el tramo libre más largo.
+ **PARED**: explora los objetivos de la banda pegada a las paredes.
+ **EXPLORAR**: ya no queda nada junto a las paredes conocidas, pero sí zonas abiertas por descubrir.
+ **FIN**: no quedan zonas alcanzables. Antes de darlo por bueno, se reintenta hasta tres veces vaciando la lista negra, cada intento prueba primero con el margen normal y luego con el reducido.
  
## Problemas y soluciones  
**Las estanterías salían casi blancas y las paredes finas se borraban**. Marcaba como libre todo el rayo hasta 1 píxel del impacto, y los rayos rasantes de los lados de una estantería pasaban por las celdas de su cara y las borraban. La solución que encontré fue que el rayo dejara de marcar libre 2 píxeles antes del impacto y el impacto ocupara dos píxeles.  
**El robot se pillaba con las estanterías**. Había tres causas para ello:  
1. Cuando el robot estaba a menos de 1 metro de un obstáculo, el planificador consideraba transitable todo lo que había a su alrededor, incluso pegado al obstáculo, y le mandaba recto hacia él. Lo resolví con el margen adaptativo.
2. La distancia frontal se medía en un cono de ±57° y una estantería al costado contaba como obstáculo delante, lo que encadenaba escapes sin sentido. Ahora se mide en un corredor del ancho del robot.
3. El escape no permitía retroceder, con poco hueco detrás, y el robot intentaba girar con la nariz contra la estantería. Ahora retrocede lo que puede y después gira.
**Daba el mapa por terminado aun habiendo zonas sin explorar**. La exploración solo iba a zonas junto a paredes ya detectadas, así que cualquier zona sin paredes conocidas quedaba fuera. El modo EXPLORAR resuelve este problema, ya que cuando no queda nada junto a las paredes, va a las zonas abiertas por descubrir.

## Prueba con odometría ruidosa  
`HAL.getOdom`devuelve una odometría ruidosa cuyo nivel depende del mundo seleccionado. Hay dos almacenes (pequeño y grande), cada uno con tres niveles de ruido, bajo, medio y alto.  
Mapa final con HAL.getOdom, mundo **small laser mapping warehouse low noise**:    
<img width="458" height="285" alt="image" src="https://github.com/user-attachments/assets/431e79cb-a09b-4985-83d1-9a2cbe6879e6" />

  
Mapa final con HAL.getOdom2, mundo **small laser mapping warehouse medium noise**:   
<img width="363" height="232" alt="Captura de pantalla 2026-12-08 a las 10 45 43" src="https://github.com/user-attachments/assets/657ad523-d3f2-4d7e-bf54-1e8619ded7dc" />
  
  
Mapa final con HAL.getOdom3, mundo **small laser mapping warehouse high noise**:  
<img width="361" height="227" alt="Captura de pantalla 2026-12-08 a las 10 37 27" src="https://github.com/user-attachments/assets/e97623fc-f5f6-4987-80b8-88b438c80135" />
  
  
La rejilla necesita una localización buena, con un error menor que el tamaño de la celdilla. Con más ruido, las paredes se proyectan en sitios ligeramente distintos desde cada pose y, como el mapa supone que la pose es exacta, los mismos obstáculos se dibujan desplazados o duplicados. Además, el error de odometría se acumula con el recorrido, así que el deterioro crece con el tiempo. 
## Conclusiones  
La práctica muestra que un mapa de rejilla probabilístico es sencillo en la idea (sumar logaritmos), pero depende de muchos detalles prácticos, como por ejemplo saber hacia dónde apunta cada rayo, integrar solo observaciones independientes y tener una localización fiable. La prueba con odometrías ruidosas deja claro el mensaje de la teoría, la calidad del mapa no puede ser mejor que la localización con la que se construye.  
    

## Vídeos del funcionamiento del código  
Vídeo con HAL.getOdom; la velocidad está aumentada un x3  por la duración del vídeo.  

https://github.com/user-attachments/assets/9303c1c1-46e4-4e7a-8f03-09dad68a8005
  
Mapa final en **warehouse low noise**:  
<img width="490" height="305" alt="lowNoise" src="https://github.com/user-attachments/assets/7dfe2325-69f5-40c8-86a7-b24510d19018" />
  
Mapa final en **warehouse medium noise**:  
<img width="489" height="299" alt="MediumNoise" src="https://github.com/user-attachments/assets/595b0b68-38fc-4223-a959-1eb1aac0f469" />
  






