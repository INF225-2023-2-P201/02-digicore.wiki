## Resumen del proyecto

El objetivo del proyecto es poder tomar una intención en lenguaje natural y procesar esta intención para que se vea reflejada en instrucciones tipo cisco que permitan hacer los cambios requeridos en la red.

Lo primero que se hizo fue definir las tecnologías y programas a utilizar, haciendo una investigación y prueba de sus funcionalidades. Luego con esto definido se comenzó a construir el front-end y back-end, donde el front-end se encargaría de recibir la intención y mostrarle al usuario la información necesaria, mientras que el back-end se enfoca a procesar la intención a instrucciones cisco para hacer cambios en la red. Para visualizar y comprender los cambios en la red se simuló una red a la que se accede por las apis realizadas. Y finalmente se realizan casos de prueba para comprobar las funcionalidades implementadas

## Retrospectiva

### ¿Qué se hizo bien durante el desarrollo del proyecto?

- **Implementación Exitosa de Scrum:** La adopción del framework Scrum facilitó la gestión eficiente del proyecto, se respetaron los sprints y se crearon tareas de manera realista, cosa que contribuyó al éxito en el cumplimiento de los objetivos.

- **Buena documentación:** Se proporcionó un README completo que guía a través del proceso de configuración y ejecución del proyecto.

- **Uso de entornos virtuales:** La utilización de entornos virtuales con virtualenv es una práctica recomendada para mantener las dependencias del proyecto aisladas, y en este caso fue implementado exitosamente.

- **Base de datos bien estructurada:** Se utilizó phpMyAdmin para gestionar la base de datos, y se proporcionaron instrucciones claras para la creación y migración de la misma.

- **Colaboración Efectiva:** Se Mantuvo una comunicación abierta y una colaboración efectiva entre los miembros del equipo, que contribuyó al éxito general del proyecto, y a su realización en un 100%.

### ¿Qué se hizo mal durante el desarrollo del proyecto?

- **Falta de definición temprana de reglas semánticas:** La ausencia de reglas semánticas bien definidas desde el principio del proyecto llevo a ambigüedades y dificultades en la implementación, puesto que se utilizaron expresiones regulares para los prototipos anteriores.

- **Elección de Biblioteca NLP:** La selección de NLTK, puede no ser la mejor opción para el procesamiento de lenguaje natural en español. Se recomienda en futuros proyectos una investigación más detallada para elegir bibliotecas más adecuadas, como spaCy o BspNLP.

**Recomendación:** 

- **Configuración manual del entorno:** Aunque se proporcionan instrucciones detalladas, es una buena practica considerar el uso de herramientas de automatización (como _Docker_).

### ¿Qué se debería mantener en el equipo?

- **Implementación de Scrum como método de trabajo:** Mantener la metodología Scrum, respetando los sprints y creando tareas de manera realista, fue esencial para una gestión eficiente y el éxito continuo del proyecto.

- **Buena comunicación:** La comunicación en el equipo fue eficiente y dio frutos, por ende, se recomienda mantener esa práctica. Se hicieron reuniones regulares, se creo un canal de comunicación (_Discord_) y se mantuvo documentación constante.

- **Enfoque en la documentación:** La documentación fue útil, permitiendo a los miembros del equipo estar informados constantemente de cambios o implementaciones del proyecto.

## Testings

Se invita a ver [Resultados Sprint 5](https://github.com/INF225-2023-2-P201/02-digicore/wiki/Sprint-5#resultados), que se enfoca en su mayoría en realizar testeos.