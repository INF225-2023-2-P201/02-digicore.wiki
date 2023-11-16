## Backlog

### HU2 - HU4

1. Implementar en el código el algoritmo diseñado en los sprints anteriores - Martin Moraga, Rodrigo Ramírez - 8
2. Desarrollar un plan detallado que incluya casos de prueba específicos para las funcionalidades clave derivadas de las Historias de Usuario HU-02 (Procesamiento de Intenciones del Usuario) y HU-04 (Prueba de Escenario de Conexión) - Florencia Ramírez, Diego Acevedo - 6
3. Realizar pruebas funcionales para verificar que las intenciones del usuario se traduzcan de manera precisa y eficiente en configuraciones de red operativas. Evaluar el cumplimiento de las condiciones de aceptación - Sebastian Salgado, Francisca Romero - 6
4. Verificar la integración efectiva entre el software y el simulador de redes (GNS3), asegurando que las configuraciones se apliquen correctamente en el entorno simulado. - Sebastian Salgado, Francisca Romero - 3
5. Identificar y probar escenarios de uso extremo y casos límite para evaluar la estabilidad y la resistencia del sistema ante condiciones inusuales. Esto incluye situaciones de configuración complejas y configuraciones inesperadas. - Florencia Ramírez, Diego Acevedo - 5
6. Registrar cualquier error o anomalía detectada durante las pruebas, proporcionando detalles claros y pasos para reproducir el problema. Luego, realizar correcciones y ajustes necesarios. - Equipo SCRUM - 3

_El formato seguido fue: tarea a realizar - quienes la realizarán - grado de dificultad._

## Resultados

### Tarea 1: Implementar en el código el algoritmo diseñado en los sprints anteriores

El código se puede observar en: la Branch [django_react_mysql](https://github.com/INF225-2023-2-P201/02-digicore/tree/django_react_mysql), específicamente en la sección [DigiCore_API/api/views.py](https://github.com/INF225-2023-2-P201/02-digicore/blob/django_react_mysql/DigiCore_API/api/views.py)

### Tarea 2: Desarrollar un plan detallado que incluya casos de prueba específicos para las funcionalidades clave derivadas de las Historias de Usuario HU-02 (Procesamiento de Intenciones del Usuario) y HU-04 (Prueba de Escenario de Conexión)

***Caso 1: Denegar internet a todos los nodos***

Se puede observar en este [video de prueba](https://usmcl-my.sharepoint.com/:v:/g/personal/florencia_ramirez_usm_cl/ESkKKUnExRxJqzC9ZrKKCOUBx2cH_UsPV4gUmL10hDlVTg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=3PoEgz), obteniendo como resultado **fallo**.

***Caso 2: Crear una VLAN en todas las interfaces***

Se puede observar en este [video de prueba](https://usmcl-my.sharepoint.com/:v:/g/personal/florencia_ramirez_usm_cl/Ea9etE-9S6dGhPSHtTq2nAUBFIAyhih8TzzTMcrPVKx22A?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=aelczl), obteniendo un resultado **exitoso**.

### Tarea 3: Realizar pruebas funcionales para verificar que las intenciones del usuario se traduzcan de manera precisa y eficiente en configuraciones de red operativas. Evaluar el cumplimiento de las condiciones de aceptación

Como se puede apreciar en los videos anteriores, la traducción y ejecución de los comandos se realizó de manera automática y efectiva de tal modo que el usuario ingresa su intención, esta es procesada y traducida para luego, mediante una conexión remota utilizando la librería `telnetlib` en Python, ejecuta los comandos de manera automática en la red establecida. Se asume que el usuario conoce la red interna de la empresa o a su vez esta información es proporcionada en las instrucciones debido a posibles desconocimientos.

### Tarea 4: Verificar la integración efectiva entre el software y el simulador de redes (GNS3), asegurando que las configuraciones se apliquen correctamente en el entorno simulado

No hubo problemas en la conexión y ejecución de los comandos cisco, lo cual puede ser evidenciado en los casos de prueba de la [tarea 2](https://github.com/INF225-2023-2-P201/02-digicore/wiki/Sprint-5/_edit#tarea-2-desarrollar-un-plan-detallado-que-incluya-casos-de-prueba-espec%C3%ADficos-para-las-funcionalidades-clave-derivadas-de-las-historias-de-usuario-hu-02-procesamiento-de-intenciones-del-usuario-y-hu-04-prueba-de-escenario-de-conexi%C3%B3n).

### Tarea 5: Identificar y probar escenarios de uso extremo y casos límite para evaluar la estabilidad y la resistencia del sistema ante condiciones inusuales. Esto incluye situaciones de configuración complejas y configuraciones inesperadas

***Caso Borde 1: Denegar internet a un nodo o host que ya ha sido denegado anteriormente***

Se puede observar en este [video de caso borde](https://usmcl-my.sharepoint.com/:v:/g/personal/florencia_ramirez_usm_cl/EZbY69IEWkBHrrHSBwiodI0BpniMX6ET4MBRnVFirG6uuw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=i5QiPx), obteniendo un resultado **exitoso**.

***Caso Borde 2: Crear una VLAN con el mismo nombre de una ya existente***

No es necesario un video mostrando la falla debido a que es imposible tener dos VLAN con el mismo nombre. En ese caso, la configuración fallará y no se ejecutará ya que no puede sobreescribirse. Se debe manejar este caso borde recordándole al cliente que ya existe una VLAN con su nombre y que por favor utilice otro. Por lo tanto, obteniendo como resultado ***fallo***.

### Tarea 6: Registrar cualquier error o anomalía detectada durante las pruebas, proporcionando detalles claros y pasos para reproducir el problema

***Problema con caso de prueba 1***

Como pudimos observar, existe un problema al intentar denegar el acceso a un segundo nodo y, por ende, a los consiguientes. Se resolvió el problema y se actualizó el código, el correcto funcionamiento se puede observar en este [video](https://usmcl-my.sharepoint.com/:v:/g/personal/florencia_ramirez_usm_cl/EXBdZCCzGQNMuOm5u_N8AOYBgWm6IgyvELuQI-d-99L1BQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=Yw5wGY).

***Problema con el caso borde 2***

Debido a que no se manejaba este caso en el código, procedemos a realizar los cambios correspondientes para manejar este evento realizando una validación, lo cual se puede observar en este [video](https://usmcl-my.sharepoint.com/:v:/g/personal/florencia_ramirez_usm_cl/EZZpW71YxX1JvHwhHr7oS7sBNYkLxlPG0jBaSu90P-L4XQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=1lldv2).

Como se puede observar el programa funciona correctamente y no permite el paso de la intención, escribiendo el motivo, así nos evitamos comportamientos indeterminados y errores en la red creada.

### Extra

Cambió el diseño del logo.

![image](https://github.com/INF225-2023-2-P201/02-digicore/assets/74277163/a94ee415-3835-42b0-892f-06d6cfa979f5)

### Video final

Se puede observa el video final mediante el siguiente [enlace](https://usmcl-my.sharepoint.com/:v:/g/personal/florencia_ramirez_usm_cl/EfGyJ66M6U1BpyqKB1IYPFUBVsGLOijqyvrbxhDxxvREOQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=OxJNnC).