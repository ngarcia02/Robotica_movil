<h1 align="center">PRÁCTICA 5: Laser Mapping</h1> 

<p align="center">  
<img width="356" height="200" alt="200" src="https://github.com/user-attachments/assets/948642a7-1388-4b6e-85d3-7c5a8860cb69" />
</p>

## 🔨 Objetivo de la práctica

En esta práctica construimos el mapa de rejilla probabilístico de un almacén industrial a partir de las lecturas del láser (LIDAR) y de la odometría del robot. El ejercicio se divide en dos apartados:

- La creación del mapa mediante una representación probabilística de la ocupación de cada celda.
- El diseño de un método de navegación que permita mapear la mayor parte del almacén y que sea robusto frente al ruido de la odometría y del LIDAR.
 
## ⭐ Arquitectura de la práctica
Como ya se ha comentado la práctica se divide en dos apartados:

### 🗺️CREACIÓN DEL MAPA
El mapa es una matriz de 970 × 1500 celdas (`evidencia`) en la que se acumula la evidencia de ocupación de cada celda en forma de **log-odds**. Trabajar en log-odds tiene la ventaja de que actualizar la creencia de una celda se reduce a una simple suma, sin tener que multiplicar probabilidades.

Se definen dos constantes a partir de la probabilidad que asignamos a cada tipo de observación:

- `C_LIBRE = log(0.4 / 0.6)`: valor negativo que se suma a las celdas que el rayo atraviesa (evidencia de espacio libre).
- `C_OCUPADO = log(0.9 / 0.1)`: valor positivo que se suma a la celda donde impacta el rayo (evidencia de obstáculo).

El proceso en cada actualización es el siguiente:

1. **Lectura del láser.** Para cada uno de los 360 rayos, la función `deteccion_laser` calcula el punto del mundo al que apunta, a partir de la pose del robot (`x`, `y`, `yaw`), el ángulo del rayo y la distancia medida. Si la lectura es válida (entre `minRange` y `maxRange`), el punto se marca como impacto. Si es infinito positivo, se considera que no hay obstáculo dentro del alcance y el punto se calcula a distancia máxima, sin impacto.
2. **Transformación a píxeles.** Con `WebGUI.poseToMap` se pasan a coordenadas de la matriz tanto la posición del robot como cada punto detectado.
3. **Celdas libres.** La función `puntos_intermedios` recorre en línea recta las celdas entre el robot y el punto detectado, que se marcan como libres.
4. **Celdas ocupadas.** Si el rayo ha impactado, la celda final se marca como ocupada. Posteriormente se eliminan del conjunto de libres las celdas que también aparecen como ocupadas, para evitar contradicciones dentro de una misma observación.
5. **Actualización de la evidencia.** Se suma `C_LIBRE` a las celdas libres y `C_OCUPADO` a las ocupadas.
6. **Saturación.** La evidencia se limita al rango [-5, 5] con `np.clip`. Así, una celda nunca queda "bloqueada" por exceso de certeza y puede corregirse si aparecen observaciones contradictorias provocadas por el ruido.
7. **Conversión a imagen.** La evidencia se convierte a probabilidad con la función sigmoide, `p = 1 - 1 / (1 + e^evidencia)`, y se pinta en escala de grises (`255 · (1 - p)`): negro para celdas ocupadas, blanco para libres y gris para las desconocidas. El resultado se muestra con `WebGUI.setUserMap`.

Una decisión importante es **cuándo se actualiza el mapa**. Solo se actualiza si el robot está en modo "avanzar", va recto (error de rumbo menor que `TOL_RECTO`) y ha recorrido al menos 0.3 m desde la última actualización. De este modo evitamos incorporar lecturas tomadas durante los giros, que son las que más error de odometría introducen, y reducimos el coste computacional.

### 🧭MÉTODO DE NAVEGACIÓN
Inicialmente decidí aprovechar la estructura del método de navegación pseudoaleatorio de la primera práctica de la asignatura (Práctica1: Basic Vacuum Cleaner). Aunque en un principio dió buenos resultados con la odometria en la casa incial, al observar su comportamiento en el mapa con ruido bajo pude presenciar grandes desvios, que causaban un mapeo erroneo e impreciso.
Tras algunos ajustes y varias pruebas, llegué a la conclusión de que este error en el mapeo era consecuencia del gran número de rotaciones que realizaba el robot y de sus movimientos no rectilíneos, que acumulaban error en la odometría y, por tanto, en el mapa.



https://github.com/user-attachments/assets/61306a84-9b3d-4544-8397-068ef5b96569


Como consecuencia, decidí apostar por un movimiento con menos giros y sin trayectorias curvas, implementando tramos rectos con giros de noventa grados y menos frecuentes. Esta idea surgió principalmente de la observación del vídeo de ejemplo de la práctica.
No obstante, la forma en la que fue implementado causaba dificultad para entrar a ciertos pasillos en los mapas del almacén grande, por tanto decidí probar otro método.




https://github.com/user-attachments/assets/fdaf9f3b-fd3d-4adc-9d1b-f1be0bf3efdb


#### Método final
El método final es una máquina de estados con dos modos, **avanzar** y **girar**, que combina tramos rectilíneos con giros siempre de ±90°:

- **Modo avanzar.** El robot avanza a velocidad constante (`V_AVANCE = 0.25 m/s`) manteniendo un rumbo objetivo mediante un controlador proporcional sobre el error de yaw (`K_YAW`), de forma que la trayectoria sea lo más recta posible. El tramo termina cuando:
  - Hay un obstáculo delante a menos de `D_FRENTE = 0.7 m` (condición obligatoria), o
  - Se supera la distancia `MAX_TRAMO = 6 m` y además hay zonas sin explorar a los lados. Esta condición evita pasillos eternos que dejen sin mapear las zonas laterales, pero si no hay nada nuevo que ver, el robot sigue hasta el fondo.
- **Modo girar.** El robot se detiene y gira sobre sí mismo hasta que el error de rumbo es menor que `TOL_GIRO` (unos 3°), con la velocidad angular limitada a `W_GIRO`. Después vuelve al modo avanzar.

**Elección del giro.** La función `elegir_giro` evalúa únicamente los dos candidatos de 90° y -90°:

1. Descarta el lado donde haya una pared a menos de 1 m en un cono de ±15°.
2. Para cada lado válido, calcula la posición del punto situado a 3 m en esa dirección y cuenta cuántas celdas de su entorno (ventana de 120 × 120 celdas) siguen sin explorar, es decir, con evidencia igual a 0.
3. Elige el lado con más celdas sin explorar. En caso de empate, escoge al azar entre ambos para evitar caer en bucles.
4. Si ningún lado es válido, el robot da la vuelta (180°).

De esta forma el robot tiende a dirigirse hacia las zonas menos conocidas del almacén, manteniendo giros limpios que no degradan la odometría.

Aunque este método no fue tan preciso como esperaba, mostró resultados bastante aceptables y permitió recorrer una porción amplia del mapa.

## ⭐ Problemas detectados
A lo largo de la práctica no detecté ningún problema particular en el desarrollo. Sin embargo, en varias ocasiones tuve problemas con la propia plataforma de Unibotics, que inexplicablemente se quedaba bloqueada y no me dejaba cambiar de mapa ni ejecutar mi programa (generalmente, cerrar la página y volver a abrirla solucionaba el problema).

Como principal limitación del método, cabe destacar que depende de la odometría (`HAL.getOdom`), que acumula deriva con el tiempo. Los tramos largos y los giros exactos minimizan el error, pero en recorridos prolongados pueden aparecer pequeños desajustes entre pasadas (paredes "dobles" en el mapa).

## ⭐ Vídeos
A continuación mostraré los vídeos de la práctica con el método de navegación final:

En este primer vidoe podemos ver buenos resultados, aunque ya se empiezan a apreciar las desviaciones en el mapeo. El resultado es levemente peor que en el navegación en eses, pero este rocorre todos los pasillos en la nave industrial grande que era el fallo que tenía el segundo método.

[Screencast from 2026-12-05 11-13-37.webm](https://github.com/user-attachments/assets/e6a5cc18-4e3f-4c15-956c-7d761da65fea)

Vídeo low noise:
https://youtu.be/XT2MpVdzvDo

Vídeo medium noise:
https://youtu.be/OZdgXXDmUCw

Vídeo high noise:
https://youtu.be/0FDi9_vhB50

Como podemos ver en los últimos tres vídeos, la navegación es correcta y trata de explorar las diferentes zonas del mapa. No obstante, podemos ver que pese a que inicia con un mapeo correcto y acorde al mapa real, cualquier mínimo desvío puede generar un error, el cuál se va acumulando con el tiempo, si es que no es capaz de recuperarse de esa pequeña desviación.

⭐ REFERENCIAS

Robotics Academy: https://jderobot.github.io/RoboticsAcademy/exercises/MobileRobots/laser_mapping
