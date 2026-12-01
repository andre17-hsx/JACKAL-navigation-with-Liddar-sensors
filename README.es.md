# Navegación del Jackal con LiDAR y cámara Oak-D en Pan & Tilt

**Mapeo 3D y navegación autónoma en ROS: un Clearpath Jackal con LiDAR 2D, más una cámara de profundidad Oak-D montada sobre una torreta pan & tilt WidowX XM430 que mantiene su campo de visión sobre un objetivo.**

![ROS Noetic](https://img.shields.io/badge/ROS-Noetic-22314E?logo=ros)
![Gazebo](https://img.shields.io/badge/Simulador-Gazebo-FF6F00)
![C++ / Python](https://img.shields.io/badge/Código-C%2B%2B%20%2F%20Python-00599C)
![Estado](https://img.shields.io/badge/Estado-Proyecto%20académico%20(archivado)-lightgrey)

> Proyecto final de *Robots Móviles y Articulados* (ESPOL, Grupo 10, periodo 2023-2024 PAO 1).
> El informe completo está en [`Report.pdf`](Report.pdf) (en inglés). English version: [`README.md`](README.md).

---

## Resumen

Un LiDAR 2D da al robot un mapa confiable del plano de escaneo, pero no ve nada por encima ni por debajo de él. Una cámara de profundidad fija ve en 3D, pero solo hacia una dirección. Este proyecto combina ambos:

| Sensor | Función | Salida |
|---|---|---|
| LiDAR 2D (Jackal `front_laser`) | Localización y mapeo 2D con `gmapping` | Mapa de ocupación 2D para navegar |
| Cámara de profundidad Oak-D | Percepción 3D de obstáculos, incluida su altura | Nube de puntos para `octomap_server` |
| Pan & tilt WidowX XM430 | Reorienta la cámara hacia un punto de interés | Comandos de 2 articulaciones desde un nodo de seguimiento |

La torreta elimina la limitación de la cámara fija: un nodo de seguimiento calcula las correcciones de pan y tilt que mantienen un frame de TF (o una coordenada del mundo) centrado en la imagen mientras el robot se mueve.

La aplicación objetivo es la **inspección de infraestructura más segura** (puentes, túneles, oleoductos, líneas eléctricas): detectar anomalías, generar un modelo 3D de la estructura y dar al robot suficiente percepción para esquivar obstáculos. El desarrollo se hizo **en simulación** (Gazebo), lo que permite iterar rápido y sin riesgo antes de usar hardware.

## Qué demuestra el proyecto

- **Mapeo 2D con LiDAR**: `gmapping` construye un mapa de ocupación mientras el Jackal avanza (informe, Fig. 15).
- **Mapeo 3D de ocupación**: los datos de profundidad de la Oak-D (plugin de Gazebo, tópico `/camera1/depth/points`) y la odometría/SLAM se integran con OctoMap a 5 cm de resolución y 5 m de alcance (informe, Fig. 16).
- **Detección de obstáculos y re-ruteo**: los obstáculos vistos por la cámara aparecen en RViz en tiempo real y el robot planifica una ruta alterna hacia su meta (informe, Fig. 17).
- **Seguimiento con la torreta**: control en lazo cerrado que mantiene un frame de TF o una coordenada del mundo centrado en la cámara, con manejo del salto en ±π de la articulación.
- **Una API de servicios ROS** para mover la torreta en simulación y en el WidowX XM430 real.

## Arquitectura

```mermaid
flowchart LR
    subgraph Jackal["Jackal (Gazebo)"]
        L[LiDAR 2D<br/>front_laser]
        O[Odometría]
    end
    subgraph Turret["Torreta WidowX XM430"]
        C[Cámara Oak-D<br/>profundidad / nube de puntos]
        J[Articulaciones pan + tilt]
    end

    L --> G[gmapping] --> M[/Mapa 2D/]
    O --> G
    C -->|/camera1/depth/points| OM[octomap_server] --> M3[/Mapa 3D de ocupación/]
    O --> OM
    M --> NAV[Navegación y<br/>evasión de obstáculos]
    M3 --> NAV

    TF[(Árbol TF)] --> T[coord_tracker<br/>track_frame / track_coord]
    T -->|move_robot / move_pos_group| PT[nodo pan_tilt]
    PT --> J
```

## Estructura del repositorio

```
.
├── Report.pdf                 # Informe completo (teoría, método, resultados)
└── src/
    └── pckg/                  # Paquete ROS escrito para este proyecto
        ├── src/
        │   ├── pan_tilt.cpp         # Servicios de movimiento de la torreta (simulación y robot real)
        │   ├── coord_tracker.cpp    # Seguimiento en lazo cerrado de un frame o coordenada
        │   └── simple_interface.py  # Sliders Tkinter para mover pan/tilt a mano
        ├── srv/                     # Definiciones de servicios
        ├── launch/                  # pantilt.launch (demo completa), launches de la torreta
        ├── urdf/ meshes/            # Modelo de torreta + Oak-D (xacro/URDF, STL)
        └── images/                  # Figuras del README del paquete
```

> `build/`, `devel/` y `logs/` son artefactos de compilación de catkin de la máquina del autor. No se necesitan para usar el proyecto y se incluyen en `.gitignore` de ahora en adelante.

Los paquetes del Jackal, de Interbotix, `gmapping` y `octomap_server` son **dependencias externas** y no están incluidos aquí.

## Requisitos

- Ubuntu 20.04 con **ROS Noetic** y Gazebo
- `catkin_tools` (`catkin build`)
- [Interbotix X-Series turrets](https://github.com/Interbotix/interbotix_ros_turrets) (`interbotix_xs_msgs`, `interbotix_xsturret_*`) y DynamixelSDK
- Simulación del Jackal de Clearpath: `jackal_gazebo`, `jackal_navigation`
- `gmapping`, `octomap_server`, `rviz`
- Python 3 con `tkinter` (solo para `simple_interface.py`)

## Inicio rápido (simulación)

1. Crea un workspace de catkin y coloca `src/pckg` junto a las dependencias anteriores (el esquema original está en [`src/pckg/images/diagram_project.png`](src/pckg/images/diagram_project.png)).
2. Compila y carga el entorno:

   ```bash
   cd ~/catkin_ws
   catkin build
   source devel/setup.bash
   ```

3. Lanza la demo completa (Jackal + torreta + seguimiento + gmapping + OctoMap + RViz):

   ```bash
   roslaunch pckg pantilt.launch
   ```

   `pantilt.launch` genera el Jackal con la configuración `front_laser`, inicia la torreta en Gazebo, ejecuta los nodos `pan_tilt` y `coord_tracker`, la GUI de sliders, `gmapping_demo.launch` y un `octomap_server` suscrito a `/camera1/depth/points`.

Para controlar solo la torreta (simulación o hardware real) sigue las instrucciones de [`src/pckg/README.md`](src/pckg/README.md). En el robot real, pon el parámetro ROS `/is_real` en `true` para que el seguimiento use los servicios del robot real.

## API de servicios del pan & tilt

El paquete funciona con servicios. Usa `rosservice list` para confirmar los nombres en tu namespace.

| Servicio | Tipo | Función |
|---|---|---|
| `move_robot` | `move_pos_simu` (`pos[]`) | Mueve pan/tilt a una posición absoluta en simulación |
| `move_rand_robot` | `move_pos_simu_rand` | Mueve a una posición aleatoria en simulación |
| `move_pos_group` | `move_pos_group` (`pos[]`) | Mueve ambas articulaciones a la vez en la torreta real |
| `move_pos_single` | `move_pos_single` (`name_motor`, `pos`) | Mueve una articulación por nombre en la torreta real |
| `move_pos_traj` | `move_pos_traj` (`pos[]`, `vel`) | Movimiento por trayectoria en la torreta real |
| `track_frame` | `track_frame` (`frame`) | Mantiene un frame de TF centrado en la cámara |
| `track_coord` | `track_coord` (`pos[3]`) | Mantiene una coordenada `(x, y, z)` del mundo centrada |
| `stop` | `std_srvs/Empty` | Detiene el lazo de seguimiento activo |

Ejemplo:

```bash
rosservice call /track_coord "pos: [2.0, 1.0, 0.5]"
rosservice call /stop
```

## Cómo funciona el seguimiento

Para un objetivo expresado en el frame de la cámara `{C}` como `(x, y, z)`, el seguidor obtiene la transformada del árbol TF y calcula las correcciones incrementales de las articulaciones:

```
Δpan  =  atan2(y, d)
Δtilt = -atan2(z, d)
```

donde `d` es una distancia al objetivo. La corrección se aplica solo si el objetivo está fuera de una banda de tolerancia (`0.015` en el código) y el lazo termina cuando el objetivo está centrado y quieto. Los objetivos de pan más allá del límite de la articulación (±3.1388 rad) se envuelven hacia el lado opuesto. La derivación (transformadas homogéneas entre `{O}`, `{R}` y `{C}`) está en la sección 5.2.9 del informe.

## Resultados y conclusiones

### Lo que funcionó

- **La división de sensores es efectiva.** El LiDAR da un mapa 2D consistente, suficiente para localizarse y planificar rutas, y la Oak-D añade la dimensión vertical que el LiDAR no puede ver. Usar ambos permitió ver y esquivar obstáculos fuera del plano de escaneo.
- **Una torreta de 2 GDL es una forma económica de ampliar la cobertura de una cámara.** Apuntar la cámara en lugar de girar todo el robot permite al Jackal mantener su rumbo mientras el mapa 3D crece hacia la zona de interés.
- **Los mapas probabilísticos de vóxeles encajan bien en escenas dinámicas.** Las probabilidades de ocupación de OctoMap permiten actualizar el mapa cuando aparecen o se mueven obstáculos, lo que se ajusta al re-ruteo mostrado en la demo.
- **Una API basada en servicios desacopla control y percepción.** El mismo seguidor funciona en simulación y en la torreta real cambiando un parámetro, y cualquier otro nodo puede apuntar la cámara con una sola llamada a servicio.

### Limitaciones (leer antes de reutilizar el código)

- **Validación principalmente en simulación.** El informe presenta el sistema como una plataforma simulada y sus resultados de mapeo y navegación provienen de Gazebo/RViz. El código incluye una ruta para hardware real de la torreta, pero no se reportan resultados de un sistema Jackal + torreta físico.
- **Sin evaluación cuantitativa.** Los resultados son cualitativos (capturas de mapas y vistas de RViz). No hay error de mapa, tasa de detección de obstáculos, error de seguimiento ni latencia medidos.
- **El controlador de seguimiento es simple y ajustado a mano.** Tolerancias, límites de articulación y constantes del centro de la imagen están fijos en el código, no hay filtrado de la estimación del objetivo y el lazo es una corrección de tipo proporcional sin análisis de estabilidad.
- **El modelo cinemático asume que no hay deslizamiento.** Las ecuaciones de tracción diferencial del Jackal en el informe solo valen sin deslizamiento longitudinal; en superficies de poca tracción habría que identificar experimentalmente `r` y `c`.
- **El manejo de frames en el seguidor merece una revisión.** La distancia `d` usada en el cálculo de ángulos combina la pose de la cámara en `world` con la posición del objetivo expresada en el frame de la cámara; calcularla solo en el frame de la cámara es más limpio.

### Siguientes pasos

1. Repetir los experimentos con el Jackal y la Oak-D físicos y reportar métricas cuantitativas: error del mapa frente a una referencia, tasa de éxito de detección y evasión, error de seguimiento y tiempo de establecimiento.
2. Fusionar LiDAR y profundidad en un solo estimador (la revisión de literatura del informe apunta a fusión con filtros de Kalman) en vez de mantener mapeo 2D y 3D por separado.
3. Reemplazar el lazo de seguimiento ad hoc por un controlador con ganancias explícitas, límites de velocidad y estimación suavizada del objetivo.
4. Planificar en 3D usando directamente el OctoMap, no solo para visualización y percepción de obstáculos.
5. Cerrar el ciclo de inspección: añadir visión para marcar anomalías (grietas, corrosión) y guardarlas como anotaciones en el mapa 3D.

### Recomendaciones del informe

- Entender las restricciones cinemáticas del robot (distancia entre ejes, radio de rueda, posición de ruedas) antes de diseñar el control de movimiento.
- Prever el deslizamiento en superficies de poca tracción y compensarlo con realimentación de sensores.
- Generar trayectorias suaves para evitar cambios bruscos de velocidad o rumbo.

## Autores

Grupo 10 — Martín Sebastián Aguilar Zambrano, André Alberto Aguirre Apolo, Sebastián Alejandro Hidalgo Sánchez y Milton Josué Sánchez Veliz.

## Referencias y créditos

Repositorio relacionado citado en los anexos del informe: [Martinelli219/proyectoROS](https://github.com/Martinelli219/proyectoROS). Fuentes seleccionadas (lista completa en [`Report.pdf`](Report.pdf)):

- F. Endres et al., "3D Mapping with an RGB-D Camera," IEEE Transactions on Robotics, 2014.
- D. Hutabarat et al., "Lidar-based Obstacle Avoidance for the Autonomous Mobile Robot," ICTS, 2019.
- [Clearpath Jackal](http://wiki.ros.org/Robots/Jackal) · [WidowX X-Series Robot Turret](https://www.trossenrobotics.com/widowx-x-series-robot-turret.aspx) · [Luxonis OAK-D](https://docs.luxonis.com/projects/hardware/en/latest/pages/BW1098OAK/) · [OctoMap](https://octomap.github.io/)

## Licencia

Publicado bajo la [Licencia MIT](LICENSE). Los archivos `xsturret_*.launch` de `src/pckg/launch/` están adaptados de los paquetes de torretas de Interbotix y conservan su licencia original; las dependencias externas mantienen sus propias licencias.
