## Backlog

### HU4:

1. Elegir un Simulador de Redes apropiado para realizar la simulación - Florencia Ramírez, Diego Acevedo - 2
2. Investigar sobre como "conectar" Python al Simulador de Redes seleccionado - Florencia Ramírez, Diego Acevedo - 8
3. Integrar el simulador seleccionado con el Software que traduce las intenciones del usuario -  Martin Moraga, Rodrigo Ramírez - 10
4. Generar tablas en la base de datos que almacenen la arquitectura de la Red - Sebastian Salgado, Francisca Romero - 3
5. Establecer y desarrollar testeos para comprobar las traducciones y comprobar si la conexión fue exitosa - Sebastian Salgado, Francisca Romero - 6

_El formato seguido fue: tarea a realizar - quienes la realizaran - grado de dificultad._

### Extra:

Se realizo la historia de usuario 5, debido a que la historia de usuario 2 necesitaba un historial para crear la vista, se creo una base de datos que almacena las configuraciones, para crear dicha vista.

## Resultados

### Tarea 1: Elegir un Simulador de Redes apropiado para realizar la simulación

Después de una cuidadosa evaluación y consideración de las necesidades del proyecto, hemos seleccionado GNS3 como el simulador de redes más adecuado para llevar a cabo las simulaciones requeridas, este simulador se destaca por su versatilidad, capacidad para emular una amplia variedad de dispositivos de red y su interfaz amigable, sumado a su robustez, funcionalidades avanzadas y su capacidad para integrarse de manera efectiva a un software, lo que lo convierte en la elección ideal para nuestro proyecto de configuración de redes basado en intenciones, este nos proporcionará la plataforma necesaria para simular y probar diferentes escenarios de conexión entre dispositivos, permitiéndonos evaluar el impacto en la comunicación y el enrutamiento según las instrucciones del software.

### Tarea 2: Investigar sobre como "conectar" Python al Simulador de Redes seleccionado

Tras una exhaustiva investigación sobre la integración de Python con GNS3, hemos identificado las herramientas y métodos necesarios para establecer una conexión efectiva entre nuestro software basado en intenciones y el simulador de redes GNS3, la solución seleccionada implica el uso de la API de GNS3, que proporciona una interfaz programática para interactuar con el simulador. Esta API nos permitirá controlar y manipular la topología de red creada en GNS3 directamente desde nuestro entorno de desarrollo en Python. Además, hemos identificado ejemplos y recursos prácticos que servirán como guía para la implementación exitosa de la conexión.

### Tarea 3: Integrar el simulador seleccionado con el Software que traduce las intenciones del usuario

La integración exitosa entre el simulador GNS3 y nuestro software de traducción de intenciones marca un hito significativo en el desarrollo de nuestro proyecto de configuración de redes basado en intenciones, hemos implementado un flujo de comunicación bidireccional entre nuestro software y GNS3, permitiendo que las configuraciones de red generadas a partir de las intenciones del usuario se apliquen directamente en el simulador. Para lograr esto, hemos utilizado la API de GNS3, aprovechando sus capacidades para gestionar y modificar la topología de red de manera dinámica, esta integración nos brinda la capacidad de simular y evaluar en tiempo real las configuraciones de red propuestas por el sistema, lo que facilita la validación y ajuste continuo de nuestras estrategias de traducción de intenciones a acciones específicas en la infraestructura de red simulada.

### Tarea 4: Generar tablas en la base de datos que almacenen la arquitectura de la Red

Tablas generadas en el código actualizado, que se puede visualizar en la [branch activa](https://github.com/INF225-2023-2-P201/02-digicore/tree/django_react_mysql) del proyecto.

### Tarea 5: Establecer y desarrollar testeos para comprobar las traducciones y comprobar si la conexión fue exitosa

***Intención del usuario: Agregar un nuevo enrutador a la red.***

Salida Cisco:

```

enable
configure terminal
router ospf [Número de Proceso OSPF]
network [Dirección de Red] [Máscara de Subred] area [Número de Área]
exit

```

***Intención del usuario: Incluir una impresora en la topología.***

Salida Cisco:

```

enable
configure terminal
interface [Tipo y Número de Interfaz]
description Impresora
ip address [Dirección IP] [Máscara de Subred]
exit

```

***Intención del usuario: Añadir un servidor de almacenamiento a la red.***

Salida Cisco:

```

enable
configure terminal
interface [Tipo y Número de Interfaz]
description Servidor de Almacenamiento
ip address [Dirección IP] [Máscara de Subred]
exit

```

***Intención del usuario: Cambiar la dirección IP del servidor.***

Salida Cisco:

```
enable
configure terminal
interface [Tipo y Número de Interfaz]
ip address [Nueva Dirección IP] [Máscara de Subred]
exit
```

***Intención del usuario: Modificar la máscara de subred en el enrutador.***

Salida Cisco:

```
enable
configure terminal
interface [Tipo y Número de Interfaz]
ip address [Dirección IP] [Nueva Máscara de Subred]
exit
```

***Intención del usuario: Actualizar la configuración del firewall.***

Salida Cisco:

```
enable
configure terminal
access-list [Número de Lista de Acceso] permit/deny [Condición]
exit
```

***Intención del usuario: Redirigir el tráfico de esta subred a través de otro enrutador.***

Salida Cisco:

```
enable
configure terminal
interface [Tipo y Número de Interfaz]
ip route [Subred Destino] [Máscara de Subred] [Nueva Puerta de Enlace]
exit
```
