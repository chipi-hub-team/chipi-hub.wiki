# Chipi-hub
* grupo 2
* Curso escolar: 2024/2025
* Asignatura: Evolución y gestión de la configuración

# Apartados del documento 

### Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item|
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Benito Hidalgo, Daniel](https://github.com/d4niel980) | [35](https://ibb.co/WzGRhtX) | [21](https://ibb.co/HzsDG4F) | 610 | 6 | 6 | Implementación por parejas de los WI: adición de Satgging Area y visualización de perfil de otros usuarios  
[Hernández Sánchez, Miguel](https://github.com/Yato03) | [43](https://ibb.co/d5P1sHC) | 49 | 14076 | 6 | 11 | Fakenodo e implementación por parejas de los WI: Download all datasets, UVL editor y rating datasets
[Navas Remmers, Gonzalo](https://github.com/gonnavrem) | 38 | 13 | 1254 | 14 | 8 | Implementación por parejas de Download all datasets, UVL editor y Rate datasets. 
[Pons López, Sergio](https://github.com/sergiopons-1) | 30 | 10 | 278 | 7 | 4 | Implementación por parejas del WI de adición de Satgging Area y view user profile. 
[Ramírez Nuñez, Javier](https://github.com/javramnun) | 36 | 5 | 335 | 6 | 2 | Implementación por parejas del WI Sign Up Validation. 
[Salas Muñoz, Jesús](https://github.com/JSalasM5) | 32 | 4 | 596 | 6 | 3 | Implementación por parejas del WI Sign Up Validation.  
**TOTAL** | 214  | 102 | 17149 | 45 | 34 | Estas estadísticas muestran todo el trabajo realizado en la implementación de los WI elegidos para el proyecto

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Work Item: principal WI del que se ha hecho cargo el miembro del proyecto
  * Se puede comprobar la información de la tabla viendo la sección de "insights" del proyecto.

### Integración con otros equipos
No se ha realizado la integración con otros equipos, este proyecto es de tipo Single.

## Resumen ejecutivo (800 palabras aproximadamente)
Como equipo, se nos ha encargado la tarea de implementar una serie de características adicionales a UVLHub.io, un repositorio de modelos de características en formato UVL, este proyecto representa un desafío técnico y organizativo debido a que no solo se basa en el desarrollo de ampliaciones a un portal, sino que es igual de importante la realización de una gestión correcta de los diferentes aspectos dentro del desarrollo, como la gestión del código o la integración continua

El primer paso en la realización del proyecto consistió, precisamente en debatir y seleccionar las políticas y procesos relacionados a la gestión de cambios e incidencias, algunos aspectos incluidos en dicho proceso son:
* La política y formato de commits
* Política de versionado de la aplicación 
* Política de ramas del proyecto

Este paso se repitió, ahora centrándose en la integración continua del proyecto, apra el cual se decidió seguir y adaptar los principios que Martin Fowler propuso para la el desarrollo de proyectos.
Toda esta informacion fue almacenada en el documento de Acta fundacional, que también nos sirvió para establecer una primera selección de las diferentes características o "WorkItems" a introducir en la plataforma, que tuvo que ser actualizada debido a la falta de un WI de clase difícil.
La elección final y actualizada puede verse aquí abajo:

  * **WI dificiles**:
    * Introduccón de fakenodo: Característica obligatoria para todos los proyectos, permite simular la API de Zenodo con el fin de evitar que dicha API se vea colapsada a peticiones

    * Implementar Stagging area: Esta funcionalidad tiene por objetivo establecer un paso previo a la publicación de los datatsets en zenodo, que permita al usuario comprobar o editar el dataset antes de publicarlo permanentemente. Esta funcionalidad va dirigida exclusivamente a la introducción de este nuevo flujo de trabajo, no a la posibilidad de editar datasets.

    * Introducir un editor de UVL: Se basa en la introducción de una herramienta dentro de la plataforma que permita editar los modelos de características de los datasets propios del usuario

   * **WI medios**:
     * Introducir rating a los datasets: Introducir una mecanica que permita a los usuarios realizar una valoración del dataset, en nuestro caso se optó por la introducción de la valoración mediante estrellas.

     * Función de descargar datasets: Esta funcionalidad pretende dar al usuario la oportunidad de descargar todos los datasets que hay subidos a la plataforma.

   * **WI fáciles**:
     * Función para ver perfiles de otros usuarios: Esta funcionalidad, como indica su nombre, consiste en implementar una actualización del sistema en la que se permita acceder a los perfiles de otros usuarios.

     * Iniciar sesión con validación de e-mail: Consiste en la introducción de un mecanismo que permita al usuario validar su e-mail al iniciar sesión mediante el envió de un código a su correo electrónico

Una vez con la elección realizada, se comenzó con la creación de una presentación que mostraría un prototipo de como dichas características funcionarían una vez implementadas en el sistema, dicha presentación se expuso a la profesora, quien dio el visto bueno a los planteamientos, lo que permitió el comienzo del desarrollo de las características.

Una de las características del desarrollo de este proyecto fue la introducción de la metodología de trabajo mediante "peer programming" en la que un miembro del equipo participaba activamente en el desarrollo mientras el otro analiza el código realizado y proporciona feedback o propuestas de mejora a este. Esta forma de trabajo no solo nos ayudó a mejorar la calidad del código, sino que también permitió hacer una mejor planificación de pruebas, ya que mientras una persona implementaba la funcionalidad, el compañero ya sopesaba los posibles casos de prueba.

Siguiendo con el desarrollo de los tests, se procuró realizar un testeo de calidad, intentado usar diferentes tipos de pruebas según las características del WI a implementar.
Principalmente se ha trabajado con 3 tipos de pruebas:

* Pruebas de interfaz con Selenium: Estas pruebas fueron realizadas con el objetivo de verificar que las funcionalidades de la interfaz, como el sistema de rating o la publicación de datasets con los botone implementados funcionaran correctamente y fueran lo suficientemente intuitivas.

* Pruebas unitarias: Se utilizaron para validar el comportamiento de funciones individuales en el backend, asegurando que cada componente del sistema cumpliera con sus requisitos específicos.

* Pruebas de carga con Locust: Estas pruebas analizaron el desempeño del sistema bajo diferentes niveles de tráfico, de este tipo existen menos pruebas implementadas, pero podemos dar algún ejemplo, como es la prueba de carga realizada para comprobar que la publicación de datasets funciona correctamente en todas las circunstancias

Como equipo, decidimos priorizar la realización de u testeo lógico y de calidad a la cantidad, lo que facilitó el proceso de integración de los cambios en nuestra rama master.
Con todo desarrollado y las pruebas realizadas y ejecutándose de forma correcta, lo unico que nos quedó es realizar y aceptar las pull request conforme se iban acabando los diferentes WI, no sin antes realizar una revisión de los resultados ofrecidos por los diferentes scripts de análisis del codigo y validación de pruebas, y revisar manualmente los diferentes archivos modificados.

### Descripción del sistema (1.500 palabras aproximadamente)
El sistema usado, UVLHub.io (junto con las modificaciones realizadas por nuestro equipo), es una plataforma cuya funcionalidad se basa en la gestión de modelos de características en formato UVL. Su propósito principal es proporcionar un espacio centralizado donde los usuarios puedan realizar numerosas operaciones y tareas con dichos modelos: almacenarlos, editarlos, descargarlos y valorarlos. Este sistema ha sido diseñado siguiendo una arquitectura modular y escalable, con integraciones clave para garantizar su usabilidad y accesibilidad.

Desde el punto de vista funcional, el sistema se centra en proporcionar una experiencia intuitiva y eficiente a los usuarios que quieran trabajar con modelos de características. Esto se consigue mediante funcionalidades clave:
* **Gestión de usuarios**: registro e inicio de sesión con validación por correo electrónico, acceso a perfiles de otros usuarios para fomentar la interacción y colaboración.
* **Gestión de modelos de características**: subida, edición y descarga de modelos en formato UVL, visualización de modelos subidos por otros usuarios, introducción de un sistema de valoraciones mediante estrellas para evaluar modelos.
* **Publicación en Zenodo**: integración con Zenodo para garantizar la persistencia de los modelos en un entorno abierto y accesible.
* **Editor de UVL**: edición directa de los modelos de características para proporcionar flexibilidad en la personalización y modificación de los mismos.
* **Staging Area**: paro previo a la publicación en Zenodo que permite verificar y ajustar los modelos antes de su publicación final.
* **Pruebas y simulación**: uso de Fakenodo para simular interacciones con la API de Zenodo, evitando saturación y mejorandotelas la capacidad de pruebas.

Respecto a la visión técnica, UVLHUB.io sigue una arquitectura basada en microservicios, organizada en varios módulos que interactúan entre sí:
* **Backend**: implementado con Python y Flask, el backend gestiona las solicitudes del usuario, realiza las operaciones principales y se comunica con las integraciones externas como Zenodo y Fakenodo.
* **Frontend**: desarrollado en HTML, CSS y JavaScript, ofrece una interfaz limpia e intuitiva para las funcionalidades anteriormente descritas. Las interacciones con el backend se realizan mediante API REST.
* **Integración continua**: se ha implementado un flujo de integracionistas continua basado en Docker y GitHub Actions para garantizar la calidad del código y la fiabilidad del sistema.
* **Persistencia**: los datos del sistema como usuarios, modelos y valoraciones se almacenan en una base de datos relacional, y los datasets publicados se alojan en Zenodo.

En cuanto a los cambios implementados, tenemos los siguientes:
* **Integración de Fakenodo**: simulación de la API de Zenodo para pruebas.
* **Editor de UVL**: interfaz interactiva para modificar modelos.
* **Staging Area**: validation previa de modelos antes de la publicación en Zenodo.
* **Sistema de valoración**: mecanismo para valorar los datasets mediante estrellas.
* **Descarga de datasets**: opción para descargar todos los modelos desde la plataforma.
* **Validación de email**: seguridad adicional en el inicio de sesión mediante un código enviado tras el registro.

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)

En primer lugar debemos asignar los WI a los miembros del equipo que le corresponda. Creamos una issue por cada una de las tareas y le asignamos la prioridad que tiene en nuestro trabajo, reflejará como de importante creemos que es realizar esa tarea para el desarrollo del trabajo, y le asignamos también la urgencia, con esto indicaremos el tiempo del que disponemos para hacer esta tarea. A mayor urgencia, mayor será la presión para asegurar que la tarea se complete lo antes posible.

Por cada WI, tendremos que tener creada una rama. Ésta la creará la persona que tenga asignado dicho WI. En cada rama, se avanzará realizando commits que deben respetar nuestra política de commits.

Cuando el WI esté finalizado, tendremos que hacer una pull requets. Es necesario asignar a dos personas que no hayan trabajado en ese WI para realizar la revisión. Una vez que la pull requets haya completado satisfactoriamente las comprobaciones de formato, test y Codacy, y las dos personas asignadas consideren que el trabajo está bien realizado, entonces se realiza el merge a la rama master.

En caso de que ocurra algún error una vez se haya aceptado la pull requets, debemos volver a hacer todos los pasos expuestos anteriormente, con la diferencia de que al mergear a master, la rama del WI tenemos que borrarla, por tanto se creará una nueva rama para dicho WI pero esta vez deberá empezar por "fix/" y el nombre del WI. Tambien debemos asignarle la issue de "fix:" para este WI.

Una vez el error se solocione se vuelve a crear una pull request, que al igual que antes deberá ser asignada a dos personas ajenas a este WI y deberá pasar también las comprobaciones de formato, test y Codacy.

En el caso de las issues podremos encontrar diferenciados dos tipos. Las issues que pertenecen al trabajo del WI se divide en tres partes:

  * **Description**: en la que se realiza una explicación sobre lo que trata el trabajo que estamos realizando.
  * **Acceptance Criteria**: donde se especifica las acciones que podremos realizar en caso de que este WI funcione correctamente.
  * **Priority**: indicamos la prioridad sobre el trabajo que tiene este WI y una justificación de por qué creemos que merece ese nivel.

Por otro lado, encontramos las issues de bug que se divide en las siguientes partes:
  * **Description**: en la que se realiza una explicación sobre cual es el error que estamos tratando.
  * **Steps to Reproduce**: donde indicamos los pasos que hemos seguido para detectar este fallo.
  * **Expected Behavior**: indicamos que es lo que tiene que pasar en caso de que este fallo no existiese. Ej: mostrar un botón.
  * **Observed Behavior**: indicamos que es lo que obtenemos o vemos en lugar de lo esperado. Ej: no se muestra el botón que debería aparecer.
  * **Priority**: reflejará como de importante creemos que es realizar esa tarea para el desarrollo del trabajo.
  * **Urgency**: indicaremos el tiempo del que disponemos para hacer esta tarea. A mayor urgencia, mayor será la presión para asegurar que la   tarea se complete lo antes posible.
  * **Additional information**: en caso de que queramos indicar algo que consideremos relevante para informar sobre el error tenemos este apartado para, por ejemplo, mostrar una captura del error que estamos teniendo.

### Entorno de desarrollo (800 palabras aproximadamente)

#### **Entorno de desarrollo utilizado**

El entorno de desarrollo del proyecto ha sido **Visual Studio Code**, una herramienta conocida y usada por todos los miembros del equipo en asignaturas de años anteriores. Su elección se debe a que la asignatura de Evolución y Gestión de la Configuración demandaba su uso. Por suerte, todo el equipo había trabajado con anterioridad con este entorno, lo que permitió un inicio rápido.
Visual Studio Code destaca por ser un editor de código ligero, altamente personalizable y compatible con una gran cantidad de lenguajes y herramientas. Las extensiones que se han utilizado han sido una de Docker, Python, Debugpy, Python indent, Flake8, ESLint, PyPi Assistant y Flask Snippets. Algunas de estas se explicarán más abajo.

Las tecnologías utilizadas para el desarrollo del proyecto con sus correspondientes versiones son las siguientes: **Python 3.12.3**, **Flask 3.0.3** y **Docker 27.3.1**. 

1. **Python**: Este lenguaje de programación fue la base de uvlhub, ideal para aplicaciones complejas. Python es conocido por sus grandes bibliotecas y frameworks. Todo el trabajo se ha realizado a través de un entorno virtual.

2. **Flask**: Como framework de microservicios, Flask fue utilizado para crear la API del proyecto y gestionar la lógica del backend. Es simple y rápido de usar por lo que creemos que es adecuado para el proyecto. El propio proyecto se arranca utilizando el comando "flask run".

3. **Docker**: Docker es una herramienta de despliegue continuo que permite empaquetar la aplicación y sus dependencias en contenedores, asegurando que el proyecto pueda ejecutarse de la misma manera en cualquier entorno, ya sea en desarrollo o producción. 

#### **Características de Visual Studio Code**

Visual Studio Code tiene implementadas gran cantidad de extensiones que complementaron las tecnologías ya mencionadas. Entre las extensiones más importantes utilizadas en el proyecto destacan:

- **Python Extension for VS Code**: Proporciona características avanzadas como el autocompletado.
- **Docker Extensión**: Facilita la creación y gestión de contenedores directamente desde el editor.
- **Flake8**: Proporciona correcciones de formato al código para aumentar su legibilidad, como por ejemplo el número de líneas en blanco entre funciones o poner un espacio justo después de poner un "#" de un comentario.

Estas extensiones ayudan al correcto despliegue, que fueron combinadas con las funciones predeterminadas de VS Code, como el soporte para terminales integrados y la depuración avanzada, crearon un entorno ideal para el desarrollo del proyecto.

#### **Pasos a seguir para la instalación**

La instalación del sistema viene dada por la web pública de uvlhub. Todos los pasos necesarios para la instalación se encuentran descritos con total lujo de detalle en el [Manual de Instalación de uvlhub](https://docs.uvlhub.io/installation/manual_installation). Este manual abarca cada etapa del proceso, desde los requisitos previos hasta la configuración final del sistema, proporcionando instrucciones claras y concisas.

#### **Breve Conclusión del entorno de desarrollo**

El entorno de desarrollo utilizado en este proyecto, combina Python, Flask, Docker y Visual Studio Code. La disponibilidad de documentación detallada garantiza que el sistema sea accesible para una amplia audiencia.


### Ejercicio de propuesta de cambio

Partiendo de un nuevo cambio pedido: "Actualizar botón de creación de datasets de la sección mis datasets", lo primero a realizar es la correspondiente issue, donde almacenaríamos una descripción del cambio a realizar, una serie de criterios de aceptación, así como una prioridad y urgencia del cambio. Tras realizar la asignación de dicha issue, el encargado elaborará una rama de tipo "Feat/nombre-work-item" en la que se elaborará el cambio.
Una vez que se comience el trabajo en dicha rama, el encargado de la issue la moverá a la sección "In progress" del proyecto de GitHub, en este caso especifico, el cambio solo requiere de modificar una de las templates del proyecto, alojada en `app/modules/dataset/templates/dataset/list_datasets.html`
La modificación a introducir sería la siguiente:

```
 # Actualización aplicada
 <div class="card-body">
                    <p class="card-text">
                        You don't have unpublished datasets
                    </p>
                    <a href="{{ url_for('dataset.create_dataset') }}" class="btn btn-primary">
                        Create a dataset</a>
                </div>
``` 
Actualizandose el texto del botón para reflejar mejor la acción a realizar, previamente el botón se mostraba así:
```
 # Estado actual del botón
<div class="card-body">
                    <p class="card-text">
                        You don't have unpublished datasets
                    </p>
                    <a href="{{ url_for('dataset.create_dataset') }}" class="btn btn-primary">
                        Upload dataset</a>
                </div>
```
Tras la realización del cambio seria necesario introducir el testing a este, debido a que es una modificación meramente visual, sería posible introducir testeo de interfaz mediante selenium para comprobar que el botón aparece de forma correcta. 
Con el desarrollo de los tests y los cambios realizados y subidos a la rama siguiendo las políticas de commit, es hora de realizar la pull request y pasar el cambio a master, no sin antes mover a "In review" la issue asociada, una vez que los diferentes scripts de integración continua se realicen y den la aprobación, y que los revisores asignados comprueben los cambios y den el visto bueno, puede procederse al fusionar la rama feat con la principal, master, entrando la issue a la sección "Done". Tras la fusión, la rama creada para el cambio será borrada.

### Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega
