## Documentación API
### DigiCore_API
#### Endpoints
##### Obtener Configuraciones
- URL: /api/
- Método: GET
- Descripción: Obtiene la lista de configuraciones de dispositivos.
- Respuesta Exitosa: Código: 200
- Contenido:
{
  "message": "Success",
  "settings": [
    {
      "id": 1,
      "name": "PC1",
      "ip_address": "192.168.1.1",
      "vlan": 10,
      "firewall": 101
    },
    {
      "id": 2,
      "name": "PC2",
      "ip_address": "192.168.1.2",
      "vlan": null,
      "firewall": null
    }
  ]
}
##### Crear Configuración
- URL: /api/
- Método: POST
- Descripción: Crea una nueva configuración de dispositivo.
- Cuerpo de la Solicitud:
{
  "input": "Comando de configuración"
}
- Respuesta Exitosa: Código: 200
- Contenido: 
{
  "message": "Success"
}
### ¿Qué se hizo bien durante el desarrollo del proyecto?

- Implementación Exitosa de Scrum: La adopción del framework Scrum facilitó la gestión eficiente del proyecto, se respetaron los sprints y se crearon tareas de manera realista, cosa que contribuyó al éxito en el cumplimiento de los objetivos.

- Buena documentación: Se proporcionó un README completo que guía a través del proceso de configuración y ejecución del proyecto.

- Uso de entornos virtuales: La utilización de entornos virtuales con virtualenv es una práctica recomendada para mantener las dependencias del proyecto aisladas, y en este caso fue implementado exitosamente.

- Base de datos bien estructurada: Se utilizó phpMyAdmin para gestionar la base de datos, y se proporcionaron instrucciones claras para la creación y migración de la misma.

- Colaboración Efectiva: Se Mantuvo una comunicación abierta y una colaboración efectiva entre los miembros del equipo, que contribuyó al éxito general del proyecto, y a su realización en un 100%.

### ¿Qué se hizo mal durante el desarrollo del proyecto?

- Falta de definición temprana de reglas semánticas: La ausencia de reglas semánticas bien definidas desde el principio del proyecto llevo a ambigüedades y dificultades en la implementación, puesto que se utilizaron expresiones regulares para los prototipos anteriores.

- Elección de Biblioteca NLP: La selección de NLTK, puede no ser la mejor opción para el procesamiento de lenguaje natural en español. Se recomienda en futuros proyectos una investigación más detallada para elegir bibliotecas más adecuadas, como spaCy o BspNLP.

**Recomendación:** 

- Configuración manual del entorno: Aunque se proporcionan instrucciones detalladas, es una buena practica considerar el uso de herramientas de automatización (como Docker).

### ¿Qué se debería mantener en el equipo?

- Implementación de Scrum como método de trabajo: Mantener la metodología Scrum, respetando los sprints y creando tareas de manera realista, fue esencial para una gestión eficiente y el éxito continuo del proyecto.

- Buena comunicación: La comunicación en el equipo fue eficiente y dio frutos, por ende, se recomienda mantener esa práctica. Se hicieron reuniones regulares, se creo un canal de comunicación (Discord) y se mantuvo documentación constante.

- Enfoque en la documentación: La documentación fue útil, permitiendo a los miembros del equipo estar informados constantemente de cambios o implementaciones del proyecto.


## Testings

Se invita a ver los resultados del sprint 5, que se enfoca en su mayoría en realizar testeos: [Resultados Sprint 5](https://github.com/INF225-2023-2-P201/02-digicore/wiki/Sprint-5#resultados)

