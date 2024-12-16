# Chipi-hub
* grupo 2
* Curso escolar: 2024/2025
* Asignatura: Evolución y gestión de la configuración

# Apartados del documento 

### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item|
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Benito Hidalgo, Daniel](https://github.com/d4niel980) | 32 | 21 | 610 | 6 | 6 | Implementación por parejas del WI de adición de Satgging Area.  
[Hernández Sánchez, Miguel](https://github.com/Yato03) | 39 | 48 | 14076 | 6 | 11 | Fakenodo e implementación por parejas de los WI: Download all datasets y UVL editor
[Navas Remmers, Gonzalo](https://github.com/gonnavrem) | HH | XX | YY | ZZ | II | Descripción breve 
[Pons Lopez, Sergio](https://github.com/sergiopons-1) | HH | XX | YY | ZZ | II | Descripción breve 
[Ramírez Nuñez, Javier](https://github.com/javramnun) | HH | XX | YY | ZZ | II | Descripción breve 
[Salas Muñoz, Jesús](https://github.com/JSalasM5) | HH | XX | YY | ZZ | II | Descripción breve 
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Work Item: principal WI del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración: 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 

## Resumen ejecutivo (800 palabras aproximadamente)
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración: 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 

## Resumen ejecutivo (800 palabras aproximadamente)
Como equipo, se nos ha encargado la tarea de implementar una serie de características adicionales a UVLHub.io, un repositorio de modelos de características en formato UVL. El primer paso en la realización del proyecto consistió en debatir y elegir las políticas y procesos relacionados a la gestión de cambios e incidencias, repitiéndose dicho paso para la integración continua del proyecto.
Una vez que se aclararon las cuestiones relacionadas a la gestión del proyecto, se realizó la elección de las diferentes características a implementar o "WorkItems", en nuestro caso se optó por realizar el siguiente conjunto de WI:

  * **WI dificiles**:
        * Introduccón de fakenodo
        * Implementar Stagging area
        * Introducir un editor de UVL

      * **WI medios**:
        * Introducir rating a los datasets
        * Función de descargar datasets

      * **WI fáciles**:
        * Función para ver perfiles de otros usuarios
        * Iniciar sesión con validación de e-mail

Con la elección de los WI comenzó el desarrollo de dichas características, que fue realizado siguiendo la metodología de trabajo de "peer programming" en la que un miembro del equipo participaba activamente en el desarrollo mientras el otro analiza el código realizado y proporciona feedback o propuestas de mejora a este. Dicha metodología también ayudó en la realización de las pruebas, ya que mientras una persona realizaba la funcinalidad, la otra ya se encontraba pensando los posibles test que podían ser implementados.
Siguiendo con el desarrollo de los tests, se procuró realizar un testeo de calidad intentado usar diferentes tipos de pruebas (Pruebas de interfaz con Selenium, pruebas unitarias, tests de carga con Locust...) según las características del WI a implementar.


### Descripción del sistema (1.500 palabras aproximadamente)
Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

### Entorno de desarrollo (800 palabras aproximadamente)
Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

### Ejercicio de propuesta de cambio
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega