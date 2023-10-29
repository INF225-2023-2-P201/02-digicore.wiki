## Backlog

### HU4:

1. Elegir un Simulador de Redes apropiado para realizar la simulación -  -
3. Investigar sobre como "conectar" Python al Simulador de Redes seleccionado - -
2. Integrar el simulador seleccionado con el Software que traduce las intenciones del usuario - -
4. Establecer y desarrollar testeos para comprobar las traducciones y comprobar si la conexión fue exitosa - -

_El formato seguido fue: tarea a realizar - quienes la realizaran - grado de dificultad._

## Resultados
### Tarea 1: Identificar las palabras claves significativas y almacenarlas
En un cominenzo decidimos realizarlo con la libreria nltk de python, sin embargo debido a tokenizaciones incorrectas, averiguando encontramos que la tokeinizacion no siempre se hacia de manera correcta con el lenguaje español, por esta razon decidimos utilizar expresiones regulares y definir la gramatica ascociada a la expresion regular con la libreria regex de python.
### Tarea 2: Realizar un analisis gramatical y contextual de las palabras claves y en general de la intencion
Para realizar esto, fuimos consientes que deberiamos limitar las opciones dedbido a que existen muchas formas de expresar una accion, por lo cual es complejo. la expresion regular ascociada esta en el codigo y se muestra en el video del avance, cabe recalcar que es basica pero funciona, sin embargo esta puede complejizarse agregando sinonimos y/o agregar mas expresiones regulares.
### Tarea 3: Planificar la integracion de estrategias de coincidencia
Esto no fue necesario debido a la tarea anterior.
### Extra:
Se realizo la historia de usuario 5, debido a que la historia de usuario 2 necesitaba un historial para crear la vista, se creo una base de datos que almacena las configuraciones, para crear dicha vista.