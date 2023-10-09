## Backlog

### HU2:
1. Integrar las estrategias de coincidencia de palabras clave y el uso de gramáticas de contexto en el archivo de Ejemplo_Tokenizacion.py - Martin Moraga, Sebastián Salgado - 10.

### HU3:
1. Definir lenguaje donde se programará la interfaz - Sebastián Salgado, Florencia Ramírez - 3.
2. Diseño UI para definir una estructura - Francisca Romero, Diego Acevedo - 6.
3. Iniciar un frontend básico - Rodrigo Ramírez, Florencia Ramírez - 8.

_El formato seguido fue: tarea a realizar - quienes la realizaran - grado de dificultad._


## Resultados

### HU2:

**Tarea 1: Integrar las estrategias de coincidencia de palabras clave y el uso de gramáticas de contexto en el archivo de Ejemplo_Tokenizacion.py**

Debido a la complejidad de esta tarea, se decidió enfocar los esfuerzos en levantar la app y por tanto esta tarea solo trabajarla en forma teórica y llevarla al siguiente sprint. De acuerdo a lo que pudimos investigar sobre la teoría que respalda la integración de estrategias de coincidencia de palabras clave y el uso de gramáticas de contexto, pudimos notar que esta se basa en la idea fundamental de la "Comprensión Semántica y Contextual del Lenguaje Natural". Esta teoría postula que para interpretar las intenciones del usuario expresadas en lenguaje natural, el sistema debe realizar tres tareas clave:

***Identificación de Palabras Clave***

- **Palabras Clave Significativas:** Las palabras clave específicas relacionadas con las configuraciones de red actúan como señales semánticas, además, se debe identificar estas palabras clave dentro del texto del usuario es esencial para entender las áreas específicas de interés.
- **Relevancia Contextual:** La relevancia de estas palabras clave depende del contexto en el que aparecen, por ejemplo, la palabra "configuración" puede tener diferentes significados dependiendo de las palabras que la rodean.

***Análisis Gramatical y Contextual***

- **Estructuras Gramaticales:** Las reglas gramaticales y las estructuras de las oraciones proporcionan pistas sobre cómo las palabras clave están relacionadas entre sí y cómo se deben interpretar en el contexto de la solicitud del usuario.
- **Construcción del Significado:** La comprensión del significado real se construye al analizar cómo las palabras clave y las estructuras gramaticales interactúan en la oración. Esto implica entender las relaciones semánticas y lógicas entre las palabras clave.

***Integración de Estrategias de coincidencia***

- **Coincidencia de Palabras Clave:** Identificar y capturar las palabras clave específicas relacionadas con las configuraciones de red proporciona un punto de partida para la interpretación.
- **Análisis Gramatical:** Utilizar las etiquetas gramaticales para entender la estructura de las oraciones, esto incluye identificar los verbos, sustantivos, adjetivos, etc., y además, entender cómo se relacionan entre sí.
- **Contexto Semántico:** La integración de las palabras clave y las estructuras gramaticales se realiza dentro del contexto semántico de la solicitud. Esto implica comprender el significado global de la oración en relación con las configuraciones de red.

En conclusión, la integración efectiva de estas estrategias permitirá al sistema interpretar las intenciones del usuario expresadas en lenguaje natural. Esto incluye entender qué configuraciones específicas de red se solicitan y cómo deben ser implementadas en función del contexto semántico y gramatical de la solicitud.

### HU3:

**Tarea 1: Definir lenguaje donde se programará la interfaz**

Se utilizará Django para el backend y React para el frontend, esto debido a la experiencia que se tiene con Python y React por parte del equipo, además, Django y React están diseñados para trabajar bien en conjunto. Django puede proporcionar una API RESTful que React puede consumir fácilmente.

También, hay bibliotecas y herramientas específicas para integrar React con Django.

**Tarea 2: Diseño UI para definir una estructura**

Se utilizó miro para hacer un [prototipo](https://miro.com/welcomeonboard/MUlSN1V4T3dRdWVFUTg5N1k1bDNFYVZIWVdLWlg4MHRZZ2RiTlhOWk9xckxjVE15QVZDRlQ2S2VsWlVLVW8xRXwzNDU4NzY0NTI0ODI1ODc4ODcxfDI=?share_link_id=638892439992) de como será el frontend.

**Tarea 3: Iniciar un frontend básico**

Se incluyó una Branch en el repositorio del proyecto, llamada [django_react_mysql](https://github.com/INF225-2023-2-P201/02-digicore/tree/django_react_mysql), la cual contiene el levantamiento de la app, con sus instrucciones necesarias en el archivo ***README.md***, además de un [video](https://usmcl-my.sharepoint.com/:v:/g/personal/florencia_ramirez_usm_cl/EdVzyHVwdwxLuD4xIQCdL1YBHrMH7uEFlWiA3Lx5laVbEw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=AM4bYw) que muestra los avances hechos hasta el momento.


#### Avances adicionales

Con la aplicación implementada para la HU3 ya se pueden recepcionar las intenciones del usuario que luego serán analizadas con el algoritmo que implementemos, por lo tanto, se ha completado de manera no intencional la [HU1](https://github.com/INF225-2023-2-P201/02-digicore/issues/1).