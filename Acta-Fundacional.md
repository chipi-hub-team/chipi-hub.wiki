# Índice

1. [Miembros del grupo](#miembros-del-grupo)
2. [Política de ramas](#política-de-ramas)
3. [Política de commits](#política-de-commits)
4. [Política de versionado](#política-de-versionado)
5. [Integración continua](#integración-continua)
6. [Gestión de conflictos](#gestión-de-conflictos)
7. [Gestión de incidencias](#gestión-de-incidencias)


# Miembros del grupo:

* [Benito Hidalgo, Daniel](https://github.com/d4niel980)
* [Hernández Sánchez, Miguel](https://github.com/Yato03)
* [Navas Remmers, Gonzalo](https://github.com/gonnavrem)
* [Pons Lopez, Sergio](https://github.com/sergiopons-1)
* [Ramírez Nuñez, Javier](https://github.com/javramnun)
* [Salas Muñoz, Jesús](https://github.com/JSalasM5)

# Política de ramas

Para realizar una correcta gestión de las ramas durante el desarrollo del proyecto se establecerá la siguiente estructura en las ramas:

* **Rama master**: Esta será la rama que contendrá la última versión completamente operativa de nuestros cambios en forma de release. Esta rama debe permanecer siempre estable y sin fallos.

* **Rama develop**: En esta rama se realizarán las fusiones de las distintas actividades con el fin de evitar la introducción de errores fatales en la rama main. 

* **Ramas feature**: Estas ramas se crearán a partir de la rama develop para el desarrollo de las diferentes funcionalidades a introducir.

* **Rama deploy**: El único fin de esta rama es realizar el despliegue de la aplicación.

Para desarrollar la fusión de una rama de feature hacia la rama develop será **necesaria** la **aprobación** de la **pull request** por parte de al menos **un integrante** del equipo.

# Política de commits


Para la política de commits se seguirá la siguiente estructura:\
`type`(`scope`): `subject` `body` `footer`

La **primera** línea no puede ser más larga de **70** caracteres, la **segunda** línea es siempre en blanco y el resto de líneas deben tener **80** caracteres.

Los posibles `type` que se han establecido son:

* `feat`: Nuevas funcionalidades o partes de ellas.
* `fix`: Arreglo de bugs.
* `docs`: Adición o cambios de documentación.
* `style`: formateo del código, sin cambiarlo como tal.
* `refactor`: Refactorización de código.
* `test`: Nuevos tests, cambios o su refactorización.
* `chore`: Tareas que no incumben al código de la aplicación: dependencias, configuración, etc.

El `scope` es opcional. En caso de **no** tener `scope` se **eliminarán** los **paréntesis** que lo contienen. La sección de `body`  se escribirá en **imperativo**. Incluye la **motivación** al cambio. Por último, el `footer`  se usa para hacer **referencia** a los **issues** como por ejemplo al cerrarlos (`Closes #123`). 

# Política de versionado

Se usará un sistema de control de versiones semántico, que sigue la siguiente estructura MAJOR.MINOR.PATCH:

-   **MAJOR**: Se incrementa cuando se realizan cambios incompatibles en la API. Indica que hay cambios que pueden romper la compatibilidad con versiones anteriores.

-   **MINOR**: Se incrementa cuando se añaden funcionalidades de manera compatible con la versión anterior. Indica que se introducen nuevas características sin romper nada que ya existía.

-   **PATCH**: Se incrementa cuando se realizan correcciones de errores compatibles. Indica que se han corregido errores, pero no se han añadido nuevas funcionalidades ni se han realizado cambios que rompan la compatibilidad.

# Integración continua

Usando la información dada en las sesiones de teoría relacionadas a este punto, se seguirán y adaptarán los principios introducidos por Martin Fowler para el desarrollo del proyecto:

* Mantener un **único** **repositorio** de código.
* **Automatizar** los **build**.
* Hacer que los **build** sean **auto-testeables**.
* Todo el mundo hace **merge** a la rama develop **continuamente** para **integrarlo** con el resto del **código**.
* Todos los **commits** deben **lanzar** un **trabajo** de **integración** en una máquina de integración.
* Hacer los **build** **rápidos** y **cortos**.
* Hacer las **pruebas** en un **clone** del **entorno** de **producción**.
* Todo el mundo puede ver lo que está pasando.
* **Automatizar** los **despliegues**.

Con estas medidas esperamos que se puedan conseguir avances visibles en cada día de desarrollo invertido, permitiendo realizar también revisiones o sesiones de análisis de código en busca de bugs de manera más frecuente.

# Gestión de conflictos

Se distinguen los siguientes tipos de conflictos:

* **Participación irregular**: algún miembro del equipo no trabaja lo suficiente en comparación al resto, no muestra el suficiente interés o no atiende a las comunicaciones del equipo. Si se vuelve un problema recurrente y no está justificado por causa mayor, se comunicará debidamente al profesor para gestionar la situación de la mejor manera posible.

* **Choques de opinión**: algunos miembros tienen puntos de vista muy distintos acerca de algún tema del trabajo y entran en conflicto. Se tratará de llegar a un acuerdo entre las partes o en su defecto, se acudirá al profesor para que actúe de mediador.

* **Trabajo pobre debido a diferencias en habilidad**: si alguna tarea ha sido asignada a un miembro del equipo que no tiene completamente adquiridos los conocimientos necesarios para su resolución, se le intentará en la medida de lo posible que los miembros con mejor dominio que él en dicha tarea aporten asistencia y apoyo. No califica como este conflicto si el miembro que tenga que realizar la tarea no muestra el suficiente interés por solucionarla y no ha hecho al menos trabajo de investigación previo por su cuenta.

# Gestión de incidencias

Con respecto a las **incidencias**, en el momento donde un miembro del grupo se **encuentre** con un bug durante el desarrollo, este deberá crear una **issue** en **GitHub**, indicando en esta el **error** producido y la **sucesión** de **pasos** que ha llevado a esa situación, por último, se establecerá un nivel de **prioridad** y de **urgencia** de la **incidencia** en cuestión, seguida de una **breve** **justificación** de ambos.