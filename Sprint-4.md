## Backlog

### HU4:

1. Elegir un Simulador de Redes apropiado para realizar la simulación - Florencia Ramírez, Diego Acevedo - 2
2. Investigar sobre como "conectar" Python al Simulador de Redes seleccionado - Florencia Ramírez, Diego Acevedo - 8
3. Integrar el simulador seleccionado con el Software que traduce las intenciones del usuario -  Martin Moraga, Rodrigo Ramírez - 10
4. Generar tablas en la base de datos que almacenen la arquitectura de la Red - Sebastian Salgado, Francisca Romero - 3
5. Establecer y desarrollar testeos para comprobar las traducciones y comprobar si la conexión fue exitosa - Sebastian Salgado, Francisca Romero - 6

_El formato seguido fue: tarea a realizar - quienes la realizaran - grado de dificultad._


## Resultados

### Tarea 1: Identificar las palabras claves significativas y almacenarlas
En un comienzo decidimos realizarlo con la librería nltk de Python, sin embargo debido a tokenizaciones incorrectas, averiguando encontramos que la tokeinizacion no siempre se hacia de manera correcta con el lenguaje español, por esta razón decidimos utilizar expresiones regulares y definir la gramática asociada a la expresión regular con la librería regex de Python.

### Tarea 2: Realizar un análisis gramatical y contextual de las palabras claves y en general de la intención
Para realizar esto, fuimos consientes que deberíamos limitar las opciones debido a que existen muchas formas de expresar una acción, por lo cual es complejo. la expresión regular asociada esta en el código y se muestra en el video del avance, cabe recalcar que es básica pero funciona, sin embargo esta puede complejizarse agregando sinónimos y/o agregar mas expresiones regulares.

### Tarea 3: Planificar la integración de estrategias de coincidencia
Esto no fue necesario debido a la tarea anterior.

### Extra:
Se realizo la historia de usuario 5, debido a que la historia de usuario 2 necesitaba un historial para crear la vista, se creo una base de datos que almacena las configuraciones, para crear dicha vista.