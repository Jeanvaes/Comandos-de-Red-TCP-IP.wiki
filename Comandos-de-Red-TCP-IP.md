# Comandos de Red TCP/IP

## Parte 1: Comandos de Red TCP/IP.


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
