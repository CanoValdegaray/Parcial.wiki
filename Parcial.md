#  Interacción entre Clases y Estructura del Proyecto

Este documento describe cómo interactúan las distintas clases del proyecto desarrollado con Unity y C#. También se identifican los patrones de diseño aplicados, el uso de interfaces y estructuras de datos.

---

##  Herencia

### `SceneHandler`, `Menu`, `Info`

- **`SceneHandler`** actúa como clase base, con un método protegido `ChangeScene(string)` que permite cambiar entre escenas.
- **`Menu`** y **`Info`** heredan de `SceneHandler` para reutilizar esta funcionalidad.
- Esto promueve la reutilización de código y el principio DRY (Don't Repeat Yourself).

---

##  Interfaces

### `IComponent` y `MuerteEnemigo`

- La interfaz `IComponent` define un contrato con el método `Muerte()`.
- `MuerteEnemigo` implementa esta interfaz.
- Gracias a esto, otras clases como `BulletMove` pueden invocar `Muerte()` sin depender de la implementación específica, promoviendo el principio de inversión de dependencias (SOLID).

---

##  Patrones de Diseño

### 1. Singleton

#### `GameController`

- Implementa el patrón Singleton a través de una propiedad `Instance`.
- Permite acceder globalmente al controlador del juego desde otras clases como `BulletMove` o `EnemyShooter`.

#### `GlobalEventSystem`

- También implementa un Singleton usando `DontDestroyOnLoad()` y validación de instancia para asegurar que solo haya un objeto durante toda la vida del juego.
- Se encarga de la música de fondo y se mantiene entre escenas.

### 2. Object Pool 
- Patrón creacional que reutiliza los proyectiles en lugar de crearlos y destruirlos continuamente los reutilizo en BulletMove (con su Queue interna)



---

##  Lógica de Disparo y Daño

### `EnemyShooter`

- Encargado de crear y disparar balas (`BulletMove`) a un objetivo (`Transform target`).
- Calcula la distancia al jugador, y si está dentro de rango, instancia una bala y la configura como "enemiga".

### `BulletMove`

- Mueve la bala en la dirección definida.
- Detecta colisiones con enemigos o jugadores:
  - Si golpea al jugador, le hace daño (`PlayerHealth.TakeDamage()`).
  - Si golpea un enemigo, lo elimina llamando `Muerte()` en su `IComponent`.

- También lleva un **registro de balas activas** mediante una **cola (`Queue<BulletMove>`)**, lo cual podría utilizarse para optimizar rendimiento (por ejemplo, aplicando object pooling en el futuro).

---

##  Lógica General del Juego

### `GameController`

- Gestiona el estado global del juego:
  - Puntuación.
  - Condición de victoria o derrota.
  - Cantidad de enemigos restantes mediante un **diccionario (`Dictionary<string, int>`)** que guarda el tipo de enemigo y su número.
- Otras clases como `BulletMove` o `MuerteEnemigo` informan al `GameController` sobre bajas enemigas.

---

##  Interfaz de Usuario

### `Menu` y `Info`

- Definen botones para iniciar el juego, mostrar información o salir.
- Usan el método `ChangeScene` heredado para navegar entre escenas.

---

##  Audio Global

### `GlobalEventSystem`

- Se asegura de reproducir música entre escenas sin cortarse al cambiar de escena.
- Controla la música desde el `AudioSource` que acompaña al objeto.

---

##  Relaciones entre clases

| Clase           | Interacción principal                                                                 |
|------------------|----------------------------------------------------------------------------------------|
| `BulletMove`     | Interactúa con `GameController`, `MuerteEnemigo`, `PlayerHealth`                      |
| `EnemyShooter`   | Instancia objetos de tipo `BulletMove`                                                |
| `GameController` | Es accedido globalmente como Singleton                                                |
| `Menu`/`Info`    | Cambian escenas mediante herencia de `SceneHandler`                                   |
| `MuerteEnemigo`  | Implementa la interfaz `IComponent`, llamada desde `BulletMove`                       |
| `GlobalEventSystem` | Persiste entre escenas y controla el audio global                                  |

---

## Diagrama de clases completo 

![Diagrama de clases](https://github.com/user-attachments/assets/8b913bd8-114e-48dd-aac8-23879e38d63e)




