# Laser Mapping, mapa de ocupación probabilístico  
  
## Objetivo de la práctica  
El objetivo de esta práctica es que un robot equipado con un sensor láser y con autolocalización (`HAL.getOdom`) construya, mientras recorre de forma autónoma la nave industrial, un mapa de ocupación probabilístico en forma de rejilla.  
A la par de crear el mapa, se nos propone repetir esa construcción con `HAL.getOdom2`y `HAL.getOdom3`, los cuales tienen más ruido y así, observar cómo se deteriora el mapa.    
## Visión general  
El programa es un bucle a 10 Hz que repite cuatro pasos:  
1. Leer la pose (`HAL.getOdom`) y el barrido láser.
2. Actualizar el mapa si el barrido aporta una observación independiente.
3. Decidir el movimiento. Ir hacia la siguiente zona sin ver, con una capa de seguridad que usa el láser.
4. Enviar el mapa a la interfaz cada segundo.

## Construcción del mapa  
El mapa tiene 970 x 1500 píxeles y la conversión de metros a píxeles la hace `WebGUI.poseToMap`.






  
## Vídeos del funcionamiento del código  
Vídeo sin ruido; la velocidad está aumentada un x3  por la duración del vídeo.  

https://github.com/user-attachments/assets/9303c1c1-46e4-4e7a-8f03-09dad68a8005
  

Foto final del mapa con ruido.  
TENGO QUE HACERLO, NO LO HE PROBADO




