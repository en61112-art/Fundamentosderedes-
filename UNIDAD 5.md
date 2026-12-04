
### red y host 
Toda direccion tiene dos partes: la parte de la red, igual para todos los equipos del grupo y la parte de host que identifica a cada equipo

### Direcciones publicas 
Las direcciones publicas son unicas en todo internet y la asigna el provedor de servicios 

### Direcciones privadas 
Se usan solo dentro de una red y no se enrutan en internet: 10.0.0.0/8 172.16.0.0/12 y 192.168.0.0/16 para salir a Internet esan NAT
tarea: ejemplos de NAT

### Direcciones especiales 
127.0.0.1 es el loopback y 169.254.0.0/16 es la asignacion automatica cuando falla el DHCP.
0.0.0.0/0 es la ruta predeterminada 

### Direcciones IPv4 
tiene 32 bits escritos en 4 octetos decimales separados por puntos como 192.168.1.10 una parte identifca la red y la otra el host 

### DCHP
El cliente obtiene su configuracion en cuatri pasos, DORA: Discover, Offer, Request, y Acknowledge, El primer mensaje en brodcast.
El servidor entrga IP, mascar, puerta de enlace yDNS.

### Parca se sirve DHCP
Es un sefvicio que asigna direcciones IP automaticamente a los equipos de red 
evita configurar cada equipo a mano y los conflictos por direcciones duplicadas

### Tiempo de concesion 
Las direccion se entrega en prestamo por un tiempo de conexion, no de forma permanente 
El cliente renueva a la mitad del tiempo; en windows, ipconfig/release libera la direccion e ipconfig/renew pide otra

El pool de direcciones 
El servidor reparte direcciones de un pool y entrega con ellas las mascara, la puerta de enlace y el dns
Las direcciones fijas de servidores, impresoras y routes se excluyan del pool, o se reservan por dirrecion MAC.

### Puertos y relevo de DHCP
DHCP usa UDP, el servidor escucha en el puerto 67 y el cliente en 68
El broadcast no cruza routters, un router con ip helper adrres reenvia las solicitudes a un servidor en otra red.


### Actividad 3.1
Capa 2 
Que es?
Capa fisica
Para que sirve?


Capa 3
Que es?


Capa 4 
Que es?
Capa fisica
Para que sirve?

### Proceso de transporte
La capa de transporte lleva los datos entre las aplicaciones de los equipos finales; segementa la informacion en el origen 

### Funciones del transporte 
Multiplexa: las conversiones usando puertos de modo que varias aplicaciones compartan la misma conexion de red
Segun el protocolo, tambien controla los erroes, el orden y el flujo de los datos 

### Puertos 
Un puerto de 16 bits identifica la aplicacion: el 80 es HTTP, el 443 HTTPS y el 53 DNS.

### Seguridad de puertos
Conviene cerrar los puertos innecesarios y usar un firewall que filtre por puerto y protocolo; herramientas como nmap muestran que puertos 

### TCP 
esta orientada a conexion y es confiable: usa confirmaciones, rentransmite lo perdido, ordena los segmentos y controla el flujo; se usa en web, correo y transferencia de archivos 

### Conexion TCP
Antes de enviar datos se establece la conexion en tres pasos SYN, SYN-ACK y ACK, conocidos como acuerdo de tres vías.

### UDP
Udp es sin conexion y no confirma la entrega pero su encabezado de 8 bytes lo hace rapido, se usa en DNS VoIP, video en vivo y DHCP

### TCP frente a UDP
TCP con conexion, confiable, mas lento y con encabezado de 20 bytes con minimo
UDP sin conexion, sin garantia, de entrega mas rapido y con encabezadi de 8 bytes 

### Las cpas superiores de modelo OSI
Ya vimos las cpas 3 y 4; faltan las tres mas cercanas al usuario: sesion, presentacion y aplicacion, que trabajan con datos, no con paquetes ni rutas

### UDP y TCP con mis propias palabras Actividad 3.2
UDP: Sin conexion previa, manda datos sin pedir permiso, Si un paquete se pierde no se vuelve a madar.
TCP: garantia de entrega si un paquete se pierde lo vuelve a mandar

### Capa 5: Sesion 
La capa de sesion abre, mantiene y cierra el dialogo entre dos aplicaciones, Una sesion es una conversacion que dura mas que un solo mensaje. INICIAR SESION ES UN SITIO, UNA VIDEOLLAMADA o una conexion a una base de datos 

### Funciones de la capa de sesion 
Controla el dialogo, inserta puntos de control para reaunudar sin empezar de cero si falla la conexion y hace el cierre ordenado sin perder datos, la unteticacion la suele hacer la aplicacion la suele hacer la aplicacion


### Actividad 3.3
DNS:(_Domain Name System_ o **Sistema de Nombres de Dominio**) ==es como la guía telefónica de internet==: traduce nombres de dominio fáciles de recordar

VENTAJAS
Facilita la navegacion ya que no tenemos que memorizar direcciones IP, permite cambiar de servidor sin afectar el nombre del sito y mejorar tanto la velocidad y la seguridad de las colexiones de internet 

DESVENTAJAS 
Expone las consultas a interceptaciones, ataques de suplantacion y puntos unicos de fallo que pueden dejar servicios inaccesibles 

HTTP vs HTTPS
**HTTP** (_Hypertext Transfer Protocol_) es el protocolo que permite que un navegador y un servidor intercambien información, como páginas web, imágenes y formularios.

**HTTPS** (_Hypertext Transfer Protocol Secure_) hace lo mismo, pero protege la comunicación mediante **TLS** (antes conocido como SSL).

### Ventajas y desventajas

- **HTTP:** es sencillo de configurar, pero no conviene para enviar contraseñas, datos personales ni pagos porque no protege la conexión.
- **HTTPS:** protege mejor la privacidad y la integridad de los datos; hoy es el estándar para los sitios web. Requiere configurar un certificado, aunque normalmente su coste y efecto en la velocidad son mínimos.

Capa 6:presentacion 
La capa de presentacion prepara los datos para que el otro extremo los entienda. Sus tres tareas principales son traducir formatos, comprimir y cifrar 

### Traduccion, comprension y cifrado
traducir: converit a un formato comun 
Comprimir: enviar menos bits 
Cifrar: proteger el contenido, hoy lo hace TLS, el. cndado de HTTPS


### Capa 7: Aplicaciones 
Es la capa con la que interactua el usuario, pero no es el prograna, el el protocolo que el programa usa en la red, el navegador es el programa 

### Clienete servidos y punto a punto 

En el modelo cliente servidor el cliente pide y el servidor responde
En modelo punto a punto, cada equipo puede puede ser clientes y servidor a la vez
