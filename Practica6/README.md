

<h1 align="center">PRÁCTICA 6: MonteCarlo laser-based robot localization</h1> 

<p align="center">  
<img width="300" height="240" alt="giphy" src="https://github.com/user-attachments/assets/5a99c6ad-c7c2-4b19-a8d7-fe7d448839a9" />
</p>

## 🔨 Objetivo de la práctica
Programar un robot equipado con **láser** y **odometría** para que se **autolocalice** en un entorno doméstico cuyo mapa se conoce, sin saber su posición inicial (localización global).
 
Para ello se implementa un **filtro de partículas adaptativo (AMCL, *Adaptive Monte Carlo Localization*)**: la creencia sobre la posición del robot se representa con una población de partículas, cada una con posición `(x, y)`, orientación `yaw` y peso. En cada iteración:
 
1. Se mueven las partículas según la odometría (**modelo de movimiento**).
2. Se genera una nueva población con el algoritmo de la **ruleta**, usando los pesos de la corrección anterior (**remuestreo**).
3. Se pesan las partículas comparando el láser real con el láser que mediría cada una (**modelo de observación**).
4. Se estima y se visualiza la **pose del robot**.
 
Además, la población es **dinámica**: crece cuando el robot está perdido, se reduce cuando está bien localizado y se **reinicia en posiciones aleatorias** si degenera.
 
## ⭐ Arquitectura de la práctica
Para la realización de esta práctica seguimos los pasos de guía mencionados en el enunciado, separando de tal forma el código en:

```mermaid
flowchart LR
    A[Creación de partículas] --> B[Motion model]
    B --> C[Resample]
    C --> D[Sensor model]
    D --> E[Estimación]
    E --> B
    D -. degeneración .-> A
```
 
### CREACIÓN DE PARTÍCULAS
 
Función `crear_particulas(n)`.
 
- El mapa llega como una imagen RGBA de 1012×1012 con valores 0 (pared) y 1 (libre). Nos quedamos con un solo canal y calculamos **una sola vez** las celdas libres con `np.argwhere(matriz == LIBRE)`.
- Se sortean `n` celdas libres al azar y se convierten de píxeles a coordenadas del mundo con `WebGUI.mapToPose(fila, columna, yaw)`.
- El `yaw` se sortea de forma uniforme en `[-π, π]`.
- Al arrancar se crean `N_MAX` partículas con peso `1/N_MAX`, porque no se conoce la posición inicial. La misma función se reutiliza cuando la población degenera.
 
### MOTION MODEL
 
Función `motion_model(particles, rot1, trans, rot2)`.
 
Usamos el **movimiento incremental** de la odometría entre dos instantes. Se descompone en tres movimientos independientes del sistema de coordenadas:
 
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
 
Funciones `cast_ray(...)`, `expected_scan(...)` y `sensor_model(...)`.
 
- **Láser real:** se usan 15 rayos equiespaciados de los 180 disponibles. Los valores `inf` o `nan` se sustituyen por 10 m (alcance máximo).
- **Láser esperado (ray casting):** para cada partícula y cada rayo se calculan los puntos del rayo cada 3 cm hasta 10 m, se convierten a píxeles y se busca el primero que cae en una pared o fuera del mapa. Esa distancia es lo que mediría el láser si el robot estuviera ahí. Los puntos de cada rayo se calculan de una vez con NumPy.
- **Peso:** el error de cada rayo se limita a 2 m (para que un objeto que no está en el mapa no hunda a una partícula buena) y se convierte en peso con una gaussiana:
 
  ```
  error_rayo = min(|esperado - real|, 2 m)
  peso = peso_previo · exp( - Σ error_rayo² / (2 σ²) )        σ = 1.5 m
  ```
 
  El `peso_previo` es el que deja el remuestreo (`1/n`). Después los pesos se normalizan para que sumen 1. 
- La función devuelve también el **error medio de la mejor partícula**, que se usa para detectar la degeneración.
- El sensor solo se ejecuta cuando el robot se ha movido lo suficiente (10 cm o 0.15 rad) desde la última corrección, para no contar varias veces la misma medida.
 
### RESAMPLE
 
Función `resample(particles, weights, n_nuevo)`.
 
- **Algoritmo de la ruleta:** cada partícula ocupa un sector proporcional a su peso y se "gira la ruleta" `n_nuevo` veces (`np.random.choice(..., p=weights)`). Las partículas con más peso aparecen varias veces y las de peso bajo desaparecen.
- **Cuándo se ejecuta:** al comienzo de cada corrección, con los pesos de la corrección anterior y sobre las partículas que ya se han movido con la odometría (cada partícula arrastra su peso, así que es equivalente a remuestrear antes de moverlas). La primera corrección no remuestrea, porque aún no hay pesos, y lo mismo ocurre justo después de reiniciar la población (`n_nuevo = 0`).
- Se remuestrea siempre que se corrige con el sensor.
- Se añade un pequeño ruido (0.03) a las copias para que se separen, se normaliza el yaw y los pesos vuelven a `1/n`.
- `n_nuevo` es el tamaño de la nueva población, decidido al final de la corrección anterior según la situación del robot.
 
#### Población adaptativa y reinicio
 
| Situación | Condición | Acción |
|---|---|---|
| **Perdido** | concentración < `CONC_PERDIDO` (0.6) | la población crece ×1.25 hasta `N_MAX` (600) |
| **Bien localizado** | concentración > `CONC_BIEN` (0.9) y error de la mejor partícula < `UMBRAL_BIEN` (0.5 m), durante `BIEN_MAX` (10) correcciones seguidas | la población se reduce ×0.8 hasta `N_MIN` (100) |
| **Degenerada** | error de la mejor partícula > `UMBRAL_PERDIDO` (0.8 m) durante `MALAS_MAX` (5) correcciones seguidas | se reinicia con `N_MAX` partículas aleatorias |
 
La **concentración** es la fracción del peso total que está agrupada alrededor de la zona más pesada (la calcula la estimación de pose). El nuevo tamaño se aplica en el siguiente remuestreo.
 
### ESTIMACIÓN
 
Función `estimate_pose(particles, weights)`.
 
Mientras hay varios grupos de partículas, la media de todas caería **entre** ellos, en un sitio donde no hay nada. Por eso:
 
1. Para cada partícula se suman los pesos de las que están a menos de 0.75 m.
2. Se elige el grupo que reúne más peso. Ese peso, como los pesos suman 1, es la **concentración**.
3. Se calcula la **media ponderada** de ese grupo para `x` e `y`. El yaw, al ser un ángulo, se promedia con `atan2(Σ w·sin, Σ w·cos)`.
 
La pose se visualiza en cada iteración con `WebGUI.showPosition(x, y, yaw)` (estimación en verde, posición real del simulador en rojo).
 
### OTROS ELEMENTOS
 
- **Movimiento del robot:** avanza a 0.3 m/s. Como el bumper está desactivado, se usa el láser: si el mínimo de los rayos centrales (75–105) es menor de 0.7 m, gira hacia el lado más libre hasta que haya más de 1.2 m de paso.
- **Visualización:** `showParticles` espera `[x, y, yaw, peso]`. Los pesos reales (`≈ 1/n`) hacían las partículas casi invisibles, así que se dibuja un **peso visual** (el peso dividido entre el máximo, con un mínimo de 0.1) sin modificar los pesos reales que usa el filtro.
 
## ⭐ Problemas detectados
 
Durante la práctica tuve problemas con la visualización de las partículas, sobre todo al inicio de la ejecución, cuando se lanza un número de partículas en posiciones aleatorias sobre el mapa. Para resolverlo creé una función de visualización que adapta el peso únicamente para que se vean, sin afectar al peso real de las partículas guardado en la variable `weights`.

## ⭐ Vídeos

A continuación los vídeos de la ejecución completa y añadidos:


https://github.com/user-attachments/assets/bd79b4c1-8bc5-4599-b87e-a1737f50da38


En este video vemos el comportamiento ante una reubicación del robot en medio de la ejecución. Podemos ver como inicialemnete se bloquea un poco y vuelve a incrementar nuevamente las particulas hasta que tras unos segundos logra volver a ejecutar normalmente y localizarse.

https://github.com/user-attachments/assets/ed10d036-c49a-4ca6-b2f7-6a6833d9fffb


⭐ REFERENCIAS

Robotics Academy: https://jderobot.github.io/RoboticsAcademy/exercises/MobileRobots/montecarlo_laser_loc/
