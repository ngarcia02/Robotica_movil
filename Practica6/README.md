

<h1 align="center">PRÁCTICA 5: MonteCarlo laser-based robot localization</h1> 

<p align="center">  
<img width="300" height="240" alt="giphy" src="https://github.com/user-attachments/assets/5a99c6ad-c7c2-4b19-a8d7-fe7d448839a9" />
</p>

## 🔨 Objetivo de la práctica
Programar un robot equipado con **láser** y **odometría** para que se **autolocalice** en un entorno doméstico cuyo mapa se conoce, sin saber su posición inicial (localización global).
 
Para ello se implementa un **filtro de partículas adaptativo (AMCL, *Adaptive Monte Carlo Localization*)**: la creencia sobre la posición del robot se representa con una población de partículas, cada una con posición `(x, y)`, orientación `yaw` y peso. En cada iteración:
 
1. Se mueven las partículas según la odometría (**modelo de movimiento**).
2. Se pesan comparando el láser real con el láser que mediría cada partícula (**modelo de observación**).
3. Se genera una nueva población con el algoritmo de la **ruleta** (**remuestreo**).
4. Se entrega y visualiza la **pose estimada**.
 
Además, la población es **dinámica**: crece cuando el robot está perdido, se reduce cuando está bien localizado y se **reinicia en posiciones aleatorias** si degenera.

## ⭐ Arquitectura de la práctica
Para la realización de esta práctica seguimos los pasos de guía mencionados en el enunciado, separando de tal forma el código en:
 
<p align="center">  
<img width="1444" height="637" alt="Screenshot from 2026-12-17 11-27-32" src="https://github.com/user-attachments/assets/86ba60ef-65af-4d1b-8d73-13be2a3e6a4e" />
</p>

### CREACIÓN DE PARTÍCULAS
 
Función `crear_particulas(n)`.
 
- El mapa llega como una imagen RGBA de 1012×1012 con valores 0 (pared) y 1 (libre). Nos quedamos con un solo canal y calculamos **una sola vez** las celdas libres con `np.argwhere(matriz == LIBRE)`.
- Se sortean `n` celdas libres al azar y se convierten de píxeles a coordenadas del mundo con `WebGUI.mapToPose(fila, columna, yaw)`.
- El `yaw` se sortea de forma uniforme en `[-π, π]`.
- Al arrancar se crean `N_MAX` partículas con peso `1/N_MAX`, porque no se conoce la posición inicial. La misma función se reutiliza cuando la población degenera.
 
### MOTION MODEL
 
Función `motion_model(particles, rot1, trans, rot2)`.
 
Se usa el **movimiento incremental** de la odometría entre dos instantes (no su valor absoluto, ya que su sistema de referencia no coincide con el del mundo). Se descompone en tres movimientos independientes del sistema de coordenadas:
 
```
rot1  = atan2(dy, dx) - yaw_anterior     (giro hacia donde se desplazó)
trans = sqrt(dx² + dy²)                  (distancia recorrida)
rot2  = delta_yaw - rot1                 (giro final)
```
 
A cada partícula se le aplica ese movimiento con **ruido gaussiano propio**, cuya desviación es proporcional al movimiento (`ALPHA = 0.05`):
 
```
σ_rot1  = α · (|rot1| + trans)
σ_trans = α · (trans + |rot1| + |rot2|)
σ_rot2  = α · (|rot2| + trans)
```
 
Así, si el robot está parado no se añade ruido y la nube no "tiembla". Los ángulos se normalizan a `[-π, π]`. Si el desplazamiento es menor de 1 cm, `rot1` se toma como 0, porque el `atan2` de un desplazamiento diminuto es muy ruidoso.
 
### SENSOR MODEL
 
Funciones `cast_ray(...)` y `sensor_model(...)`.
 
- **Láser real:** se usan 15 rayos equiespaciados de los 180 disponibles. Los valores `inf` o `nan` se sustituyen por 10 m (alcance máximo).
- **Láser esperado (ray casting):** para cada partícula y cada rayo se calculan los puntos del rayo cada 3 cm hasta 10 m, se convierten a píxeles y se busca el primero que cae en una pared o fuera del mapa. Esa distancia es lo que mediría el láser si el robot estuviera ahí. El cálculo está vectorizado por rayo con NumPy.
- **Peso:** el error por rayo se limita a 2 m (para que un objeto que no está en el mapa no hunda a una partícula buena) y se pasa a una gaussiana:
 
  ```
  log_peso = - Σ error² / (2 σ²)  +  log(peso_anterior)
  ```
 
  Se trabaja en **logaritmos** para evitar que todos los pesos salgan 0. Después se resta el máximo, se aplica `exp` y se normaliza para que sumen 1. Al multiplicar por el peso anterior (`prior`), la evidencia se acumula entre actualizaciones.
- La función devuelve también el **error medio de la mejor partícula**, que se usa para detectar la degeneración.
- El sensor solo se ejecuta cuando el robot se ha movido lo suficiente (10 cm o 0.15 rad) desde la última corrección, para no contar varias veces la misma medida.
 
### RESAMPLE
 
Función `resample(particles, weights, n_nuevo)`.
 
- **Algoritmo de la ruleta:** cada partícula ocupa un sector proporcional a su peso y se "gira la ruleta" `n_nuevo` veces (`np.random.choice(..., p=weights)`). Las partículas con más peso aparecen varias veces y las de peso bajo desaparecen.
- Se añade un pequeño ruido (0.03) a las copias para que se separen, se normaliza el yaw y los pesos vuelven a `1/n`.
- Se remuestrea solo si el **número efectivo de partículas** `N_eff = 1 / Σ w²` cae por debajo de `n/2`, o si hay que cambiar el tamaño de la población.
 
#### Población adaptativa y reinicio
 
| Situación | Condición | Acción |
|---|---|---|
| **Perdido** | concentración < `CONC_PERDIDO` (0.6) | la población crece ×1.25 hasta `N_MAX` |
| **Bien localizado** | concentración > `CONC_BIEN` (0.9) y error de la mejor partícula < `UMBRAL_BIEN`, durante `BIEN_MAX` (10) actualizaciones seguidas | la población se reduce ×0.8 hasta `N_MIN` |
| **Degenerada** | error de la mejor partícula > `UMBRAL_PERDIDO` (0.8 m) durante `MALAS_MAX` (5) actualizaciones seguidas | se reinicia con `N_MAX` partículas aleatorias |
 
La **concentración** es la fracción del peso total que está agrupada alrededor de la zona más poblada (la calcula la estimación de pose).
 
### ESTIMACIÓN
 
Función `estimate_pose(particles, weights)`.
 
Mientras hay varios grupos de partículas, la media de todas caería **entre** ellos, en un sitio donde no hay nada. Por eso:
 
1. Para cada partícula se buscan las que están a menos de 0.75 m.
2. Se elige el grupo que reúne más peso.
3. Se calcula la **media ponderada** de ese grupo para `x` e `y`. El yaw, al ser un ángulo, se promedia con `atan2(Σ w·sin, Σ w·cos)`.
 
La pose se visualiza en cada iteración con `WebGUI.showPosition(x, y, yaw)` (estimación en azul, posición real del simulador en rojo).
 
### OTROS ELEMENTOS
 
- **Movimiento del robot:** avanza a 0.3 m/s. Como el bumper está desactivado, se usa el láser: si el mínimo de los rayos centrales (75–105) es menor de 0.7 m, gira hacia el lado más libre hasta que haya más de 1.2 m de paso.
- **Visualización:** `showParticles` espera `[x, y, yaw, peso]`. Los pesos reales (`≈ 1/n`) hacían las partículas casi invisibles, así que se dibuja un **peso visual** (el peso dividido entre el máximo, con un mínimo de 0.1).

## ⭐ Problemas detectados

Durante la práctica enfrente problemas con la visualización de las particulas sobre todo al inicio de la ejecución donde lanzamos un numero de partículas sobre el mapa en posiciones aleatorias. Para resolverlo decidí crear una función de visualización donde adaptaba el peso únicamente para que fuesen visibles sin afectar al correcto peso de las partículas guardado en la variable weights.
## ⭐ Vídeos

A continuación los vídeos de la ejecución completa y añadidos:


https://github.com/user-attachments/assets/bd79b4c1-8bc5-4599-b87e-a1737f50da38


En este video vemos el comportamiento ante una reubicación del robot en medio de la ejecución. Podemos ver como inicialemnete se bloquea un poco y vuelve a incrementar nuevamente las particulas hasta que tras unos segundos logra volver a ejecutar normalmente y localizarse.

https://github.com/user-attachments/assets/ed10d036-c49a-4ca6-b2f7-6a6833d9fffb


⭐ REFERENCIAS

Robotics Academy: https://jderobot.github.io/RoboticsAcademy/exercises/MobileRobots/montecarlo_laser_loc/
