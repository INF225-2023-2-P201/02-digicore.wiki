## DigiCore_API

### Endpoints

#### Obtener Configuraciones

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

#### Crear Configuración
- URL: /api/
- Método: POST
- Descripción: Crea una nueva configuración de dispositivo.
- Cuerpo de la Solicitud:

```
{
  "input": "Comando de configuración"
}
```

- Respuesta Exitosa: Código: 200
- Contenido: 

```
{
  "message": "Success"
}
```

## Software utilizado para la red GNS3 V2.2.22: https://github.com/GNS3/gns3-gui/releases?page=4

## Libreria Telnetlib (nativa de python).

#### Configuracion basica para conectar la red a python:

```
import telnetlib
import time
```

#### Dirección IP y puerto telnet del dispositivo en GNS3

```
HOST = "Direccion_IPValida"  # dirección IP de tu dispositivo en GNS3
user123 = "nombre_usuario"
password123 = "password"
```

#### TELNET AL HOST x.x.x.x

```
tn123 = telnetlib.Telnet(HOST, timeout=10)
```

#### TELNET CREDENCIALES

```
tn123.read_until(b"Username:", timeout=1)
tn123.write(user123.encode("ascii") + b"\n")
tn123.read_until(b"Password:", timeout=5)
tn123.write(password123.encode("ascii") + b"\n")
```

#### COMANDOS

```
commands = ["Lista de comandos a usar"]
```

#### Ejecutar comandos de configuración

```
for command in commands:
    tn123.write(command)
    time.sleep(1)  # Espera breve entre comandos
tn123.write(b"exit\n")
```

#### Ver salida

```
print(tn123.read_all().decode("ascii"))
```

#### Forzar cierre de sesión

```
tn123.close()
```

#### Configuracion del router y los hosts en gns3:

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

_**Nota:** Si por alguna razón funciona pero no tira el output en python volver a repetir la parte `line vty 0 4`, pero con `all` en ves de `telnet`._

- Hosts:

```
ip dhcp
```

_**Nota:** En orden debe ser primero el PC1 luego el PC2 y así con todos los siguientes._