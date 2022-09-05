# Comandos de Red TCP/IP

## Parte 1: Comandos de Red TCP/IP.

### ipconfig

El objetivo de este comando es obtener información respecto a la configuración de red TCP/IP y actualizar el protocolo de configuración dinámica de host (DHCP) y del sistema de nombres de dominio (DNS).
Para mostrar la configuración de TCP/IP completa para todos los adaptadores, se escribirá ipconfig /all.

### ping

Ping es un acrónimo de Packet Internet Groper que en español se traduce a un buscador de paquetes en redes. Este comando es una herramienta de diagnóstico que permite verificar el estado de un host local o remoto, aunque su mayor uso es el de verificar conectividad a internet.

### tracert

Es una herramienta de diagnostico para determinar la ruta tomada hacia un destino mediante el uso de solicitudes eso del protocolo CMP o mensajes ICMPv6 al destino con valores de campo de tiempo de vida (TTL) que se mantienen incrementando.
La función de este comando es enviar un mensaje de solicitud de eco con un TTL de 1 que aumentara en 1 con cada mensaje subsecuente hasta recibir respuesta del objetivo o agotar el número máximo de saltos.

### netstat

Muestra las conexiones TCP activas, estos son:
**netstat -e -s:** Para mostrar tanto las estadísticas de Ethernet como las estadísticas de todos los protocolos
**netstat -s -p tcp udp:** Para mostrar las estadísticas solo para los protocolos TCP y UDP
**netstat -o 5:** Para mostrar las conexiones TCP activas y los ID de proceso cada 5 segundos
**netstat -n -o:** Para mostrar las conexiones TCP activas y los ID de proceso en forma numérica

### pathping

Este comando envía una serie de mensajes de solicitud de eco, a cada enrutador y calcula el grado de pérdida de paquetes en cualquier enrutador o enlace determinado para obtener información sobre la latencia de red, de esta manera se pueden determinar cuales tienen problemas de red.

### telnet

Una vez instalado el software de cliente telnet en un equipo se podrá establecer comunicación a este de forma remota ejecutando el comando telnet desde otro equipo.

### net

Actualiza la base de datos y modifica las directivas de seguridad de contraseñas de los usuarios.

### route

Este comando nos permite manipular todo lo relacionado a tablas de enrutamiento de red donde se encontraran atributos como Destino de red, Máscara de red, Puerta de enlace, Interfaz y Métrica.

### arp

El comando ARP (Address Resolution Protocol) es usado para mostrar y modificar las tablas de conversión de direcciones IP en direcciones físicas.

### nbtstat

Este comando está disponible solo si el Protocolo de Internet (TCP/IP) está instalado como un componente en las propiedades de un adaptador de red en Conexiones de red. Nos permite ver las estadísticas del protocolo NetBIOS sobre TCP/IP (NetBT), las tablas de nombres NetBIOS para la computadora local, las computadoras remotas y la caché.

### netsh

Este es uno de los comandos más fuertes en el área de redes, ya que permita de manera local o remota, mostrar o modificar la configuración de red de una computadora en ejecución.

### getmac

Como lo dice su nombre, obtiene las direcciones MAC (Media Access Control) que tienen asociadas los adaptadores de red.


## Parte 2: Poniendo en práctica los comandos de red TCP/IP para Windows.

- **A.** Un administrador de red digita el comando de red mostrado en la Figura 1. 

![a](https://user-images.githubusercontent.com/93943264/187082176-c2469dc3-17a1-4598-b0e6-57723596c550.jpg)

¿Qué significa la dirección de red que se encuentra entre los corchetes?

R//= Como se puede observar en la primera línea de código el comando "google.com.co", lo cual es el nombre de dominio de la dirección IP que aparece en corchetes 216.239.37.99. En pocos palabras google.com.co es lo mismo que escribir la IP que esta entre corchetes, la cual es la dirección IP de google, esta también puede cambiar.

- **B.** Un administrador de red digita el comando de red mostrado en la Figura 2. 

![b](https://user-images.githubusercontent.com/93943264/187082188-0ed050f5-244d-4c1a-8247-2274577cdc11.jpg)

¿Qué quiere decir Tiempo de espera agotado para esta solicitud?

R//= **Tiempo de espera agotado para esta solicitud**, quiere decir que el paquete que se envió no pudo llegar a su destino o simplemente no se recibió una comprobación de que al destino le haya llegado el paquete, esto durante un tiempo predeterminado de 1 segundo, por lo tanto se puede ver que los 4 paquetes se perdieron, por ende no hay forma de comunicar con la dirección IP 198.164.1.1.

- **C.** Un administrador de red digita el comando de red mostrado en la Figura 3. 

![c](https://user-images.githubusercontent.com/93943264/187082211-a33386bf-1352-4c00-93dd-733f3e6d37df.jpg)

Explique el significado de: (1) bytes=32, (2)tiempo=7ms, y (3)TTL=64.

R//= **bytes=32**, nos da información acerca del tamaño del paquete que se envió, en Windows el tamaño predeterminado es 32 bytes, y en Linux es 64 bytes. Con respecto al **tiempo=7ms**, nos quiere decir el tiempo de ida y vuelta que el paquete se demoro, en este caso el máximo fue 7 milisegundos y el mínimo 3 milisegundos, si algún paquete hubiera excedido 1 segundo, el paquete seria expuesto como perdido. Por ultimo,  **TTL=64** lo cual es el time to live, que nos permite evitar que el paquete viaje infinitamente por el internet, entonces el 64 nos representa la cantidad de tiempo del paquete, el cual disminuye por 1 cada vez que pasa por un router. También conocidos como saltos de host en host, en este caso solo puede hacer 64 saltos antes de ser eliminado, el paquete.

www.seabrookewindows.com

- **D.** Un administrador de red digita el comando de red mostrado en la Figura 4. 

![d](https://user-images.githubusercontent.com/93943264/187082220-81c9781c-3b07-4707-97d2-c59bea64fe6d.jpg)

¿Qué direcciones IP y físicas se muestran en la figura? ¿Qué significa direccionamiento dinámico?

R//= Esta la dirección IP 192.168.1.1 con dirección física 00-0c-f1-86-5e-b9, también esta la 192.168.1.229 con dirección física 00-80-ad-04-4e-29. En cuanto al **direccionamiento dinámico**, también llamado enrutamiento dinámico. El direccionamiento es el proceso que hace un router para enviar paquetes a su destino. El direccionamiento dinámico, hace que la tabla de direccionamiento sea actualizada constantemente por daemons (programas de segundo plano que no son ejecutables por el usuario), ya que la red puede cambiar y estos siempre buscan el mejor camino para transmitir paquetes.

https://www.ibm.com/docs/es/aix/7.2?topic=routing-static-dynamic

- **E.** Un administrador de red digita el comando de red mostrado en la Figura 5. 

![e](https://user-images.githubusercontent.com/93943264/187082226-68622b4d-af3f-40b7-b378-74b85027ec06.jpg)

Explique los términos Destino de red, Máscara de red, Puerta de acceso, Interfaz, Métrica.

R//= **El Destino de Red**, es la dirección IP de la red final a la que se quiere enviar paquetes. **La Mascara de Red** es la dirección para identificar la red en la que esta el host final. **La Puerta de Acceso** es una dirección IP del dispositivo que el host de destino utiliza para conectarse al internet o a otra red remota. **La interfaz** se refiere a la dirección IP de la interfaz por donde deben salir los paquetes para llegar a su destino. Por ultimo, **la métrica** representa la cantidad de saltos necesarios para que el paquete llegue a su destino, el numero menor es la ruta preferida.

https://www.redeszone.net/tutoriales/redes-cable/tabla-enrutamiento-router-que-es/ 

- **F.** Un administrador de red digita el comando de red mostrado en la Figura 6. 

![f](https://user-images.githubusercontent.com/93943264/187091755-9aabf0b1-9805-4f99-9c32-d80fea8c3edd.jpg)

¿Para qué sirve esa información? ¿Realiza la misma función de netstat –p TCP?

R//= El comando **netstat/** nos da todas la estadísticas de las actividades de la red. Como lo son el **Protocolo**(Proto) el protocolo que utiliza. La **dirección local** que es la dirección IP de mi computadora o en la que se digito el comando, además de su puerto. La **dirección remota** representa el host al que esta conectado y también el protocolo como el https o el wsd. Por ultimo el **estado**, que si esta establecida la conexión, en espera, CLOSE_WAIT, etc.
Con respecto al comando **netstat –p TCP**, este a diferencia de **netstat/**, solo muestra las actividades que utilizan el protocolo TCP, o el protocolo que se especifique.

https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/netstat

- **G.** Un administrador de red digita el comando de red mostrado en la Figura 7. 
 
![g](https://user-images.githubusercontent.com/93943264/187082247-2188744e-8d1a-43a4-87d2-fdfd40163e62.jpg)

¿Qué significa Traza?

R//= Una traza es la forma de obtener tráfico de red que se hace desde la fuente y que pasa por varios nodos o dispositivos de forma que se pueda ver la cantidad de nodos por los que se debe pasar para que la información llegue a su destino.

¿Qué indica el número de saltos?

R//=El numero de saltos indica la cantidad de nodos o hosts por los que puede pasar el paquete antes de ser eliminado, devuelto a su origen o descartado. Esto se hace para evitar que el paquete se mueva indefinidamente por el internet.

¿Qué significa el <1 ms en cada salto?

R//= Este numero representa el tiempo que le tomo al paquete ir hasta el nodo y volver. Esto se realiza en este caso 3 veces.

¿Para qué se realiza una Traza?

R//=Se realiza una traza para saber el camino que toman los paquetes para llegar a su destino, también saber la latencia de cada salto, es decir de nodo a nodo, por los que pasan los paquetes para llegar al destino.

¿En qué momento es útil utilizar el comando Tracert?

R//= El comando tracert es útil cuando se quiere saber por cuales nodos se mueve el paquete antes de llegar a su destino, también poder saber si hay algún error en la red o a cual nodo pudo llegar.

https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/tracert

## Parte 3: Poniendo en práctica comandos de red TCP/IP para Linux.

A continuación, se describen los comandos de red más utilizados en la administración y diagnóstico de redes en ambientes Linux.

### VNStat

Es uno de los comandos de red más completos. Nos permite monitorizar el tráfico de red desde la consola. Entre sus características se encuentran las siguientes:
* Recoge los datos del kernel en lugar del propio interfaz.
* Tiene la capacidad de almacenar la información recogida.
* Es posible configurarlo para que escuche el tráfico de forma diaria o por época de facturación.
* Es posible configurar la salida de VNStat para que genere gráficos por consola.

### Ping

Usado para determinar si es accesible un host como puede ser una página web. También se puede usar con los siguientes añadidos:
* **-c**: Para determinar la cantidad de paquetes que realizará en ping.
* **-i**: Para establecer el intervalo de tiempo entre cada paquete, el cual es de 1s por defecto.
* **-s**: Para delimitar el tamaño de los paquetes

### Traceroute

Permite determinar el camino realizado por un paquete desde el origen hasta el destino, así como la latencia y pérdida de datos.

### Arp

Este comando sirve para modificar y ver la tabla ARP, la cual recoge los mapeos entre la dirección IP y la dirección MAP, sólo ve las conexiones en nuestra LAN.

### Curl y wget

Son comandos indispensables para hacer peticiones HTTP, HTTPS, o FTP a servidores remotos. Permite descargar páginas web enteras con el fin de verificar su contenido.

### Netstat

Este comando identifica todas las conexiones TCP y UDP abiertas en una máquina.

Nos permite conocer la siguiente información:
* Tablas de rutas para conocer nuestras interfaces de red y las salidas de las mismas.
* Estadísticas Ethernet que nos muestran los paquetes enviados, los recibidos y los posibles errores.
* Saber el ID del proceso que está siendo utilizado por la conexión.

### Whois

Este comando es utilizado para consultar datos sobre dominios, tales como su dueño, fecha de caducidad del dominio, datos de contacto, etc.

### SSH

Permite a cualquier usuario ejecutar terminales en máquinas remotas de forma segura como si estuviera en red local. Para permitir que un equipo remoto se conecte a nuestro servidor vía SSH se debe instalar y configurar un servidor SSH como FreeSSHd.

### TCPDump

Es un comando avanzado utilizado para inspeccionar el tráfico de las diferentes interfaces de una máquina y así poder obtener los paquetes intercambiados.

### Ngrep

Es un TCPDump con un filtro de subcadenas de texto en tiempo real. Se suele utilizar para procesar los ficheros generados por tcpdump, wireshark, etc.

### NMAP

Se utiliza para escanear redes y determinar qué hosts están activos en una red y hace diversos tipos de escaneos.

### Netcat

Es el comando de red más versátil que existe y uno de los más ligeros. Es una herramienta pensada para usarse como destino de una redirección. Sirve para enviar o recibir información de una conexión.

### Lsof

Sirve para identificar qué ficheros tienen abierto un proceso y saber qué puertos tiene abiertos un proceso concreto en ejecución.

### IPtraf

Es un comando especializado para obtener estadísticas de tráfico que pasa por una interfaz, permite ver en detalle el tráfico por pareja de conexión en tiempo real.

### IPerf

Nos ayuda a realizar un análisis y medición del rendimiento de los hosts y muestra el ancho de banda disponible.

### IP

Permite manipular temas relacionados a las direcciones IP de las interfaces de red, políticas de routing en el equipo Linux, gestionar túneles VPN y mucho más.

### Nslookup

Es un comando que nos permite obtener nombres de dominio y/o direcciones IP en base a lo que está registrado en el DNS.

### Hostname

Permite obtener o establecer un hostname o nombres de dominio DNS, utilizado para configurar hosts dinámicos u obtener información respecto a un host específico.

### Ifconfig

Permite poner direcciones IP, gestionar interfaces, configurar las interfaces y todo lo relacionado con la propia red.

### Iwconfig

Sirve para configurar específicamente a las interfaces de red inalámbricas como las tarjetas de red. Puede ser usado para configurar parámetros de red inalámbrica como el SSID y la frecuencia.

## Referencias
* https://openwebinars.net/blog/20-comandos-de-red-mas-importantes-en-windows/
* https://www.redeszone.net/tutoriales/redes-cable/comandos-basicos-redes-linux/
* https://pandorafms.com/blog/es/comandos-de-red/