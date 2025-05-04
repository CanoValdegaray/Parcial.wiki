# Explicación del código y diagrama de clases 


## # 1. GameController (Patrón Singleton)
Propósito: Esta clase controla la lógica del juego, como el puntaje, la eliminación de enemigos y la reinicialización del juego. Implementa el patrón Singleton, lo que significa que solo habrá una instancia de esta clase en todo el juego. Esto se asegura a través de la propiedad estática Instance.

Interacciones:

Controla y gestiona el puntaje y el estado del juego, interactuando con la clase EnemyController para eliminar enemigos y actualizar el puntaje.

Accede a las instancias de EnemyController, BulletMove y Enemigo a través de métodos de la interfaz de usuario o eventos de juego.

Proporciona una interfaz global para cambiar escenas y manejar los diferentes aspectos del juego.

## 2. SceneHandler
Propósito: Se encarga de gestionar las transiciones entre escenas en el juego.

Interacciones:

Se relaciona directamente con las clases Menu y Info, implementando la interfaz IScene, lo que le permite cambiar las escenas según las necesidades del juego.

Utiliza el método ChangeScene() para realizar cambios de una escena a otra, como cuando el jugador accede al menú o a la información dentro del juego.

## 3. Menu e Info (Implementan IScene)
Propósito: Ambas clases representan diferentes pantallas dentro del juego (el menú principal y la pantalla de información). Ambas implementan la interfaz IScene, que permite el cambio de escenas de manera uniforme y coherente.

Interacciones:

Ambas clases implementan el método ChangeScene() de la interfaz IScene, lo que les permite interactuar con la clase SceneHandler para cambiar entre diferentes pantallas en el juego.

Menu podría ser usado para el inicio del juego o las opciones, mientras que Info puede usarse para mostrar información sobre el juego o instrucciones.

## 4. EnemyController
Propósito: Se encarga de gestionar la creación, el movimiento y la eliminación de los enemigos dentro del juego. Es responsable de generar los enemigos y hacer que se desplacen por el campo de batalla.

Interacciones:

Colabora con Enemigo para instanciar los enemigos y los mueve por el escenario de acuerdo con la lógica del juego.

Llama a EliminarEnemigo() dentro de la clase GameController cuando un enemigo es destruido.

Revisa las condiciones de la llegada de los enemigos al final del campo de batalla y realiza las acciones correspondientes.

## 5. Enemigo
Propósito: Representa a los enemigos individuales en el juego. Esta clase tiene un Collider2D que se utiliza para detectar las colisiones entre los enemigos y los proyectiles, así como para gestionar su muerte.

Interacciones:

Utiliza el Collider2D para detectar cuándo un proyectil (instancia de BulletMove) entra en contacto con el enemigo.

Si un enemigo es destruido, invoca el método Muerte() de la clase MuerteEnemigo, delegando la acción de su eliminación.

Se coordina con EnemyController para saber cuándo debe ser destruido o si debe continuar en el escenario.

## 6. BulletMove (Patrón Object Pool)
Propósito: Se encarga del movimiento de los proyectiles dentro del juego. Implementa el patrón Object Pool, lo que significa que las instancias de los proyectiles no se crean y destruyen constantemente, sino que se reutilizan de una cola de objetos cuando ya no están en uso.

Interacciones:

Los proyectiles se mueven y colisionan con los enemigos. Cuando un proyectil colisiona con un enemigo, se llama a OnTriggerEnter2D() para procesar la colisión.

Si el proyectil ya ha sido disparado y se encuentra fuera de la pantalla o ha impactado con un enemigo, se devuelve al pool mediante el método VolverAlPool().

Utiliza una cola de instancias bulletPool para gestionar los proyectiles de manera eficiente y evitar la sobrecarga de crear nuevos objetos constantemente.

## 7. MuerteEnemigo
Propósito: Gestiona la muerte de los enemigos cuando estos son destruidos, tanto visual como lógicamente. Esta clase está diseñada para cumplir con la interfaz IComponent, que asegura que se sigan ciertos comportamientos estándar al eliminar componentes del juego.

Interacciones:

La clase Enemigo invoca Muerte() de MuerteEnemigo cuando un enemigo es destruido, delegando el proceso de la eliminación en este componente.

Asegura que los enemigos sean eliminados de manera coherente, asegurando que cualquier tipo de animación o efecto especial asociado con la muerte del enemigo sea ejecutado correctamente.

## 8. Interacción Global
Interacción de las clases:

GameController es la clase central que coordina la lógica del juego, la puntuación, y la creación y destrucción de enemigos. Está directamente vinculada a EnemyController para la gestión de enemigos y a BulletMove para gestionar los proyectiles.

SceneHandler y las clases Menu e Info interactúan con GameController a través de las transiciones de escenas.

EnemyController y Enemigo se encargan de la creación, movimiento y muerte de los enemigos, mientras que BulletMove se ocupa de los proyectiles, siendo un componente crucial para la interacción entre estos dos últimos.

La reutilización de objetos en BulletMove (patrón Object Pool) y la gestión del estado del juego por GameController (patrón Singleton) permiten que el juego sea eficiente y optimizado.

![Diagrama de clases](https://github.com/user-attachments/assets/ad612aee-4cdb-4ed9-8bab-13e3900d0687)


