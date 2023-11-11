## Backlog

### HU4:

1. Elegir un Simulador de Redes apropiado para realizar la simulación - Florencia Ramírez, Diego Acevedo - 2
2. Investigar sobre como "conectar" Python al Simulador de Redes seleccionado - Florencia Ramírez, Diego Acevedo - 8
3. Integrar el simulador seleccionado con el Software que traduce las intenciones del usuario -  Martin Moraga, Rodrigo Ramírez - 10
4. Generar tablas en la base de datos que almacenen la arquitectura de la Red - Sebastian Salgado, Francisca Romero - 3
5. Establecer y desarrollar testeos para comprobar las traducciones y comprobar si la conexión fue exitosa - Sebastian Salgado, Francisca Romero - 6

_El formato seguido fue: tarea a realizar - quienes la realizaran - grado de dificultad._


## Resultados

### Tarea 1: Elegir un Simulador de Redes apropiado para realizar la simulación
Después de una cuidadosa evaluación y consideración de las necesidades del proyecto, hemos seleccionado GNS3 como el simulador de redes más adecuado para llevar a cabo las simulaciones requeridas, este simulador se destaca por su versatilidad, capacidad para emular una amplia variedad de dispositivos de red y su interfaz amigable, sumado a su robustez, funcionalidades avanzadas y su capacidad para integrarse de manera efectiva a un software, lo que lo convierte en la elección ideal para nuestro proyecto de configuración de redes basado en intenciones, este nos proporcionará la plataforma necesaria para simular y probar diferentes escenarios de conexión entre dispositivos, permitiéndonos evaluar el impacto en la comunicación y el enrutamiento según las instrucciones del software.

### Tarea 2: Investigar sobre como "conectar" Python al Simulador de Redes seleccionado
Tras una exhaustiva investigación sobre la integración de Python con GNS3, hemos identificado las herramientas y métodos necesarios para establecer una conexión efectiva entre nuestro software basado en intenciones y el simulador de redes GNS3, la solución seleccionada implica el uso de la API de GNS3, que proporciona una interfaz programática para interactuar con el simulador. Esta API nos permitirá controlar y manipular la topología de red creada en GNS3 directamente desde nuestro entorno de desarrollo en Python. Además, hemos identificado ejemplos y recursos prácticos que servirán como guía para la implementación exitosa de la conexión.

### Tarea 3: Integrar el simulador seleccionado con el Software que traduce las intenciones del usuario
La integración exitosa entre el simulador GNS3 y nuestro software de traducción de intenciones marca un hito significativo en el desarrollo de nuestro proyecto de configuración de redes basado en intenciones, hemos implementado un flujo de comunicación bidireccional entre nuestro software y GNS3, permitiendo que las configuraciones de red generadas a partir de las intenciones del usuario se apliquen directamente en el simulador. Para lograr esto, hemos utilizado la API de GNS3, aprovechando sus capacidades para gestionar y modificar la topología de red de manera dinámica, esta integración nos brinda la capacidad de simular y evaluar en tiempo real las configuraciones de red propuestas por el sistema, lo que facilita la validación y ajuste continuo de nuestras estrategias de traducción de intenciones a acciones específicas en la infraestructura de red simulada.

### Tarea 4: Generar tablas en la base de datos que almacenen la arquitectura de la Red

### Tarea 5: Establecer y desarrollar testeos para comprobar las traducciones y comprobar si la conexión fue exitosa

#### Testeo 1: Expresión en Lenguaje Natural

Expresión: "Quiero restringir el acceso a Internet para el dispositivo Juan los días jueves y viernes."
Salida Esperada en Lenguaje Cisco

_cisco_

Copy code
access-list 101 deny tcp host Juan any eq www
access-list 101 deny tcp host Juan any eq 443
access-list 101 permit ip any any
interface [Interfaz Juan] 
  ip access-group 101 in

#### Testeo 2: Expresión en Lenguaje Natural

Expresión: "Establecer una conexión segura para el dispositivo Alex con acceso a servidores internos."
Salida Esperada en Lenguaje Cisco

_cisco_

Copy code
crypto isakmp policy 10
 encr aes
 authentication pre-share
 group 2
crypto isakmp key [Clave] address [IP Servidor]
crypto ipsec transform-set ESP-AES-SHA esp-aes esp-sha-hmac
crypto map SDM_CMAP_1 10 ipsec-isakmp 
 set peer [IP Servidor]
 set transform-set ESP-AES-SHA 
 match address 101
access-list 101 permit ip host Alex [Subred Servidores Internos]
Testeo 3: Expresión en Lenguaje Natural

Expresión: "Adam debe tener acceso a Internet solo los días lunes y miércoles."
Salida Esperada en Lenguaje Cisco

_cisco_

Copy code
time-range AccesoInternet
 periodic Monday 00:00 to 23:59
 periodic Wednesday 00:00 to 23:59
access-list 101 permit tcp host Adam any eq www time-range AccesoInternet
access-list 101 permit tcp host Adam any eq 443 time-range AccesoInternet
access-list 101 deny tcp host Adam any eq www
access-list 101 deny tcp host Adam any eq 443
access-list 101 permit ip any any
interface [Interfaz Adam] 
  ip access-group 101 in

### Extra:
Se realizo la historia de usuario 5, debido a que la historia de usuario 2 necesitaba un historial para crear la vista, se creo una base de datos que almacena las configuraciones, para crear dicha vista.