# HU 1

## Tarea 1 Investigar sobre Librerías NLP: 

   A partir del lenguaje seleccionado en la tarea 4, se enfocó la investigación de la librería llamada NLTK (Natural Languague Toolkit), dicha biblioteca 
   será útil para el procesamiento de lenguaje natural en Python. 

## Tarea 2 Diseño del Flujo de Procesamiento de Intenciones del Usuario: 

   Recepción de Intenciones: 

      El usuario ingresa sus intenciones en lenguaje natural a través de la interfaz de usuario. 

   Análisis y Tokenización: 

      Las intenciones se analizan utilizando una biblioteca de procesamiento de lenguaje natural (NLP) como NLTK en Python. 

      Se tokenizan las palabras clave y se etiquetan las partes del discurso. 

   Extracción de Intenciones Clave: 

      El sistema identifica las palabras clave y frases que son esenciales para comprender la intención del usuario. 

      Se utilizan algoritmos de procesamiento de lenguaje natural para determinar la intención principal. 

   Traducción a Acciones de Red: 

      El sistema utiliza las intenciones clave identificadas para generar instrucciones de configuración de red. 

      Esto implica mapear las intenciones a comandos específicos que un dispositivo de red puede entender. 

   Validación y Verificación: 

      Se verifica que las acciones generadas sean válidas y seguras para su implementación en la red. 

      Se pueden aplicar reglas y políticas de seguridad para garantizar que las acciones no comprometan la integridad de la red. 

   Generación de Comandos Finales: 
 
      Se crean los comandos de configuración de red finales, que se pueden ejecutar en dispositivos de red como routers, switches o firewalls. 

   Implementación en la Red: 

      Los comandos finales se envían a los dispositivos de red a través de protocolos de administración de red como SSH o SNMP. 

      Se realiza un seguimiento de la implementación y se verifica que se hayan aplicado correctamente. 

   Respuesta al Usuario: 

      Se proporciona una respuesta al usuario que indica que sus intenciones se han traducido con éxito en acciones de configuración de red. 

      Se muestra el estado de la implementación y cualquier resultado relevante. 

## Tarea 3 Definir la estructura de reglas de interpretación de las Intenciones del Usuario: 

   Con Python y su librería NLTK, realizamos pruebas con ciertas frases que encontramos apropiadas para las intenciones que ingresará el usuario del 
   software, de forma que, ya visualizada la forma en que se tokenizan las frases, llegamos a la conclusión de que se realizará una combinación de las 
   estrategias de coincidencia de palabras clave y del uso de gramáticas de contexto para poder interpretar las intenciones del usuario, junto con estas 
   estrategias crearemos un EBNF para indicar un prototipo de las intenciones que podría ingresar el usuario del software.  

## Tarea 4 Definir lenguaje a utilizar para realizar testing del proyecto:

   Hemos decidido utilizar Python como el lenguaje principal para realizar el testing en el proyecto. 