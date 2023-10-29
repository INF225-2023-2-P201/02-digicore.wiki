## Descripción del proyecto
El proyecto ha completado tres historias de usuario funcionales: HU1, HU3 y HU5. Estas historias se enfocaron en la capacidad de expresar intenciones en lenguaje natural y procesarlas sin traducción (HU1), desarrollar una interfaz de usuario para visualizar las instrucciones (HU3) y almacenar las configuraciones de red derivadas de la traducción de dichas instrucciones (HU5). Respecto a la traducción de las intenciones procesadas (HU2) y las pruebas de escenario de conexión (HU1), se llevarán a cabo en los próximos sprints del proyecto.

## HU completadas

La evidencia de estos avances se puede ver con el siguiente [video](https://www.youtube.com/watch?v=ydB1_iMT_O4)

### HU1: Recepción de intenciones del usuario en lenguaje natural

Con la interfaz implementada a partir de la HU3 se pueden ingresar las intenciones escritas en lenguaje natural, y son recibidas para luego ser interpretadas y procesarlas.

- Descripción: Como Administrador de Sistemas, quiero poder expresar mis intenciones/deseos en lenguaje natural para que el sistema las comprenda y procese.
- Condición de aceptación: Dado un Administrador de Sistemas, cuando este ingrese sus intenciones en lenguaje natural, entonces el sistema las interpretará para procesarlas.

### HU3: Interfaz de usuario

Se utilizó Django y React para la implementación de esta interfaz, dado que trabajan bien en conjunto y el conocimiento previo que se tiene por parte del equipo, además de las bibliotecas y herramientas ya existentes. Se hizo con anterioridad un prototipo de cómo iba a ser esta interfaz para tener una guía, y que fue finalmente implementado en la Branch [django_react_mysql](https://github.com/INF225-2023-2-P201/02-digicore/tree/django_react_mysql).

- Descripción: Como Gerente de TI, quiero una interfaz que posea instrucciones, para así realizar un uso correcto del programa.
- Condición de aceptación: Dado un Administrador de Sistemas, cuando utilice el software, entonces podrá visualizar un manual de instrucciones en caso de necesitarlo.

### HU5: Almacenamiento de configuraciones de red

Para guardar estas configuraciones de red se usó una base de datos, que luego también será usada para guardar las configuraciones de red.

- Descripción: Como Administrador de Sistemas, quiero poder guardar una configuración de red, para así utilizarla nuevamente a futuro.
- Condición de aceptación: Dado un Administrador de Sistemas, cuando guarde la configuración de red y quiera utilizarla nuevamente, entonces se prodrá buscar esta configuración deseada.

## Dificultades generales
- Inicialmente para la gramática se intentó usar NLTK, pero este tenía problemas al traducir español. Por lo que se prefirió usar una expresión regular.
- Notamos que no podemos seguir avanzando en la H2 hasta que se realice la configuración de la red, ya que es necesario saber cuáles puertos fastethernet están libres para crear la VLAN.
- Será necesario implementar en la base de datos para guardar la configuración de la red, para así saber que puertos están ocupados y desocupados.

