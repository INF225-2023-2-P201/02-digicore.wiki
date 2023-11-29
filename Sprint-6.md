## Documentación API
### DigiCore_API
#### Endpoints
##### Obtener Configuraciones
- URL: /api/
- Método: GET
- Descripción: Obtiene la lista de configuraciones de dispositivos.
- Respuesta Exitosa: Código: 200
- Contenido:
```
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
```
##### Crear Configuración
- URL: /api/
- Método: POST
- Descripción: Crea una nueva configuración de dispositivo.
- Cuerpo de la Solicitud:
```
{
  "input": "Comando de configuración"
}
- Respuesta Exitosa: Código: 200
- Contenido: 
{
  "message": "Success"
}
```
### Software utilizado para la red GNS3 V2.2.22: https://github.com/GNS3/gns3-gui/releases?page=4

### Libreria Telnetlib (nativa de python).

##### Configuracion basica para conectar la red a python:
```
import telnetlib
import time
```
##### Dirección IP y puerto telnet del dispositivo en GNS3
```
HOST = "Direccion_IPValida"  # dirección IP de tu dispositivo en GNS3
user123 = "nombre_usuario"
password123 = "password"
```
##### TELNET AL HOST x.x.x.x
```
tn123 = telnetlib.Telnet(HOST, timeout=10)
```
##### TELNET CREDENCIALES
```
tn123.read_until(b"Username:", timeout=1)
tn123.write(user123.encode("ascii") + b"\n")
tn123.read_until(b"Password:", timeout=5)
tn123.write(password123.encode("ascii") + b"\n")
```
##### COMANDOS
```
commands = ["Lista de comandos a usar"]
```
##### Ejecutar comandos de configuración
```
for command in commands:
    tn123.write(command)
    time.sleep(1)  # Espera breve entre comandos
tn123.write(b"exit\n")
```
##### Ver salida
```
print(tn123.read_all().decode("ascii"))
```
##### Forzar cierre de sesión
```
tn123.close()
```
##### Configuracion del router y los hosts en gns3:
- Router:
```
ena
conf t
hostname DigiRouter
int fa0/0
  ip address 192.168.1.1 255.255.255.0
  no sh
  exit
int fa0/1
  ip address 192.168.2.1 255.255.255.0
  no sh
  exit
ip dhcp pool LAN1
  network 192.168.1.0 255.255.255.0
  default-router 192.168.1.1
  dns-server 8.8.8.8
  exit
ip dhcp pool LAN2
  network 192.168.2.0 255.255.255.0
  default-router 192.168.2.1
  dns-server 8.8.8.8
  exit
line vty 0 4
  no pass
  transport input telnet(opcional all)
  exit
username baki privilege 15 password 12345
int fa1/0
  ip address dhcp
  no sh
  exit
exit
wr memory
```
Pdt: Si por alguna razon funciona pero no tira el output en python volver a repetir la parte de line vty 0 4 etc etc pero con all en ves de telnet.
- Hosts:
```
ip dhcp
```
Pdt: En orden debe ser primero el pc1 luego el pc2 ....


## Documentación API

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

