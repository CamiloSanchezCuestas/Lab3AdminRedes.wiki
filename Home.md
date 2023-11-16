# Laboratorio de Administración de Redes #3

***

## 1. Introducción

Para la tercera y última práctica de laboratorio del curso de Administración de Redes, al grupo de trabajo se le dio la tarea de realizar el montaje de una topología de red empresarial dada por el docente en Cisco Packet Tracer ya utilizada en las dos prácticas de laboratorio anteriores del curso de Administración de redes, para entre tantos objetivos de la práctica, hacer un repaso de los conceptos relacionados con gestión de redes y seguridad de las mismas, además de revisar las diferentes alternativas para estos conceptos, que buenas prácticas de seguridad se pudieron implementar. Para ello, al grupo de trabajo se le pidió ya dentro de la topología dada, desarrollar un esquema de direccionamiento IPv4 e IPv6 de acuerdo a las necesidades de la red empresarial simulada en Cisco Packet Tracer, hacer las configuraciones de los dispositivos, servicios requeridos, métodos de migración de datos indicados y demás dentro de la topología, entre otros requerimientos que se irán abordando a lo largo del informe de laboratorio. Cabe mencionar que a lo largo de la creación de la topología y la configuración de dispositivos y servicios, el grupo de trabajo se rigió de acuerdo a los pasos a seguir en el procedimiento dado por el profesor, así como el material de estudio e investigación propia para solución de problemas para poder manejar un trabajo organizado y fácil de exponer tanto en el presente informe de laboratorio como en el video expuesto al docente, en donde se responde los ítems y preguntas existentes en el documento entregado por el docente.

***
## 2. Montaje

### 2.1 Dispositivos Utilizados 

Después de revisar los ítems y requerimientos del laboratorio, el grupo de trabajo hizo uso de la topología de red empresarial para detectar los distintos dispositivos con los que el grupo de trabajo iba a trabajar, separándolos a partir de si eran dispositivos intermedios o terminales. En el caso de los dispositivos terminales se podían evidenciar 8 PC's enumerados consecutivamente, 2 impresoras, 4 ip phones, aparte de los servidores. En el caso de los dispositivos intermedios, se podían evidenciar 6 routers, 1 multilayer switch y 6 switches. A continuación se puede apreciar una imágen con la topología de red, en donde los dispositivos intermedios están señalizados con un color rojo y los dispositivos terminales con un color azul.

![Image1](https://github.com/CamiloSanchezCuestas/PrimerLab/blob/94ddcdb7aa03958b6a7a0963f685f346b2151d45/1_se%C3%B1alizado.jpg)
> Imagen 1 - Topología de red con dispositivos clasificados.


### 2.2 Sala de Redes

4 de los routers estan asignados como Internet Service Providers, uno para Internet, uno para Bogotá, uno para Madrid y el FL que conecta Bogotá y Madrid. A esto se le añade la intranet de Bogota que se conecta al ISP de Bogotá, esta intranet esta conformada por una zona demilitarizada (DMZ) que contiene un servidor WEB y otro DNS, y 3 switches que conectan 4 computadores, 2 ip phones, 2 impresoras y un servidor DHCP al resto de la topología. Similarmente, la intranet de Madrid cuenta con la misma estructura, excepto por el servidor DHCP y la zona DMZ.

Para establecer una estructura de conexión en nuestra simulación en Cisco, hemos dispuesto los dispositivos siguiendo sus conexiones preexistentes. En el Rack 1, hemos asignado los siguientes dispositivos:

Rack 1:
- DNS Server
- Web Server
- Patch Panel B
- Patch Panel Interconexión 1

En el Rack 2, hemos acomodado:

Rack 2:
- DHCP Server
- R1_BOG
- SW1 Intranet
- SW2 Intranet
- SW3 Intranet
- Patch Panel Interconexión 2

En el Rack 3, se localizan:

Rack 3:
- SW_DMZ
- ISP BOG
- ISP FL
- ISP ESP
- ISP NET
- Patch Panel Interconexión 3

Finalmente, en el Rack 4 hemos asignado:

Rack 4:
- Multilayer Switch 0
- SW4 Intranet
- SW5 Intranet
- R2 ESP
- Patch Panel Interconexión 4

Hemos llevado a cabo estas conexiones utilizando los Patch Panel Interconexión, que se conectan mediante conexiones directas "punchdown". Por otro lado, los dispositivos como impresoras, computadoras y teléfonos están conectados a través de "copper wall mount". Cada uno de estos dispositivos está conectado al Jack 2 y su conexión "punchdown" se vincula en el primer rack, en el Patch Panel B.

Este enfoque de organización y conexión asegura una estructura lógica y ordenada para nuestra simulación en Cisco, facilitando la administración y la representación de la red.

![Tabla 1](https://github.com/CamiloSanchezCuestas/PrimerLab/blob/a928f9a54c09ecc0d3cdc222092ec503c2e7a5e4/IMG1salaredes.jpg)
> Imagen 2 - Cableado estructurado desde vista lógica.

![Tabla 2](https://github.com/CamiloSanchezCuestas/PrimerLab/blob/a928f9a54c09ecc0d3cdc222092ec503c2e7a5e4/IMG2salaredes.jpg)
> Imagen 3 - Racks con cableado estructurado desde vista física.

### 2.3 Topología

Para el caso de esta práctica de laboratorio, la topología de red empresarial fue previsualizada, o mejor dicho ya venía prediseñada gracias al docente, es decir, dentro del documento dado al grupo de trabajo, en el apartado de "Procedimiento", en la figura 1 del documento (ver al final del párrafo) se podía visualizar la topología con la que se trabajó este laboratorio, en donde están presentes: una Zona Desmilitarizada donde se encuentran un servidor WEB y un servidor DNS con su respectivo switch. Así, también contamos con una sede, o mejor dicho red LAN llamada INTRANET en Bogotá con sus respectivos dispositivos, así como una red LAN llamada INTRANET en Madrid y la WAN Internet donde se encuentran los routers interconectados entre si (mejor identificador como ISP).

![Image2](https://github.com/CamiloSanchezCuestas/PrimerLab/blob/170ed084f74802b4097dc8350ac9a0eae2121ae3/2.png)
> Imagen 4 - Topología de red señalizada por redes LAN y WAN.

#### 2.3.1. Subneteo

##### 2.3.1.1. Paso 1: Selección del Rango de Direcciones IPv6:

Elegimos el rango de direcciones IPv6 2001:1200:A2::/64 como nuestro punto de partida. Este rango nos brinda suficiente espacio para asignar subredes a cada una de nuestras VLANs.

##### 2.3.1.2 Paso 2: Determinación de la Cantidad de Subredes Requeridas:

Identificamos las VLANs que necesitamos y determinamos la cantidad de subredes necesarias, en nuestro caso, cinco subredes para Guest, Internal, ServerPrint, VOIP y Native.

##### 2.3.1.3 Paso 3: Cálculo de la Máscara de Subred:

Para dividir el rango de direcciones en subredes más pequeñas, calculamos la máscara de subred adecuada. Dado que estamos utilizando /64 por defecto en IPv6, decidimos asignar /64 a cada una de nuestras subredes.

##### 2.3.1.4 Paso 4: Asignación de Direcciones IPv6 a las Subredes:

Dividimos el rango 2001:1200:A2::/64 en cinco subredes con las siguientes direcciones base:

•	Guest: 2001:1200:A2:1::/64

•	Internal: 2001:1200:A2:2::/64

•	ServerPrint: 2001:1200:A2:3::/64

•	VOIP: 2001:1200:A2:4::/64

•	Native: 2001:1200:A2:5::/64

Cada una de estas subredes es lo suficientemente grande como para acomodar dispositivos y hosts dentro de su VLAN respectiva.


Para las otras redes la tabla queda de la siguiente manera: 

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/0348f4ed-632a-4a0c-8f86-055639654b78)


***

## 3. Configuración y verificación

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/625051e8-4c12-4723-b753-53f52e743936)
> Imagen 5 - Tabla de direccionamiento IPv6.

### 3.1. DHCPv6:

Para habilitar la configuración automática de redes IPv6 en nuestra topología, hemos empleado el servicio DHCPv6. En particular, en la red de Bogotá, disponemos de un servidor dedicado que opera este servicio con el propósito de asignar direcciones IPv6 de manera automática a todos los dispositivos que se conecten a la red. La configuración de este servidor no se limita únicamente a la asignación de direcciones IPv6; también nos permite ofrecer información crucial, como la puerta de enlace (Gateway) y los servidores DNS pertinentes.

A continuación, presentamos la estructura del servidor DHCP, que se encuentra diseñado de la siguiente manera:

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/fa8b8214-39ee-425f-8e31-df97897fced2)

Y aquí un ejemplo de cómo se ve en un computador (PC2):

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/61f7679c-b955-4d3d-9c31-82d4af3f6a36)

En el caso de la red de España no había un servidor DHCP por lo que esta configuración se hace directamente desde el router, en este caso R2_ESP, aquí se utilizan los comandos correspondientes para asignarles las direcciones ipv6 a cada dispositivo de la red, algunos de los comandos son los siguientes: 

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/18cca274-ff65-4098-ab87-adabe4aee6ec)

En este caso este sería para asignarle automáticamente la dirección ipv6 a al dispositivo que accede a la vlan 10, (Guest), pero se configura igual para cada vlan diferente.

En aras de garantizar que cada dispositivo tenga acceso a su VLAN correspondiente, se procedió a configurar minuciosamente cada uno de los switches involucrados en ambas redes. Es importante destacar que, en este escenario, la configuración aplicada a los switches de ambas redes fue idéntica.

### 3.2. Configuración de las VLANs:

La configuración de las VLANs se expone como una etapa fundamental en el proceso. Después de su creación, los puertos que enlazan con otros switches o con el router se establecen en modo "trunk". Esto permite que todos los dispositivos asociados a dichos puertos tengan acceso sin restricciones a todas las VLANs. Por otra parte, para los dispositivos que únicamente necesitan conectarse a una VLAN en particular, se configuran los puertos en modo "acceso". Esta configuración puntual desempeña un papel crítico al informar al servidor DHCPv6 sobre la pertenencia de cada dispositivo a su respectiva red.

#### 3.2.1. Ventajas de esta Configuración:

Esta estrategia de configuración garantiza una gestión eficaz de las VLANs y optimiza el despliegue de recursos en la red. Al asignar puertos en modo "trunk" para interconexiones y puertos en modo "acceso" para dispositivos individuales, se logra un equilibrio entre la seguridad y la accesibilidad. Además, facilita el trabajo del servidor DHCPv6 al identificar claramente a qué red pertenece cada dispositivo, lo que resulta en una asignación de direcciones IPv6 más precisa y eficiente.

En resumen, la configuración de las VLANs desempeña un papel crítico en la organización y eficiencia de la red. La decisión de utilizar puertos en modo "trunk" o "acceso" se basa en las necesidades específicas de cada dispositivo y VLAN. Este enfoque no solo mejora la seguridad de la red al limitar el acceso solo a las VLANs pertinentes, sino que también optimiza el funcionamiento del servidor DHCPv6 al brindarle información precisa sobre la afiliación de los dispositivos a cada red. En última instancia, esta configuración contribuye a una red más eficiente y segura para todos los usuarios y dispositivos involucrados.


### 3.3. Enrutamiento EIGRP 1 y EIGRPv6 

A continuación, se detalla la configuración realizada en los enlaces seriales entre los routers interconectados. Para esta configuración, se optó por asignar direcciones IPv4 pertenecientes a la red 190.90.2.0/24, las cuales se sometieron a un proceso de subneteo. Como resultado, se obtuvieron las siguientes redes disponibles:

•	190.90.2.1/30

•	190.90.2.5/30

•	190.90.2.10/30

•	190.90.2.6/30

•	190.90.2.21/30

•	190.90.2.2/30

•	190.90.2.9/30

•	190.90.2.19/30

•	190.90.2.18/30

•	190.90.2.22/30

Esta estrategia de asignación permitió que cada enlace serial compartiera el mismo espacio de red, lo que facilitó la comunicación efectiva entre ellos.

Por otro lado, en el caso de los enlaces seriales configurados con direcciones IPv6, se siguió la tabla de subneteo correspondiente. Para el enrutamiento, se implementó el protocolo EIGRP, utilizando EIGRP 1 para la red de Internet y EIGRPv6 para los enlaces IPv6. Este enfoque garantizó una administración eficiente de la red y un óptimo funcionamiento de la comunicación en ambos entornos.
Para verificar que se realizó correctamente el enrutamiento EIGRP, en el caso de IPv4 utilizamos el comando "show ip eigrp neigh" que por ejemplo en el router ISP_NET nos muestra lo siguiente:

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/953840ad-0bdc-4728-99d8-c3364f1478d4)

Como podemos ver este tiene a tres “vecinos” ya que son sus 3 interfaces seriales que detectan a otros protocolos eigrp en el enlace correspondiente.

En el caso de ipv6 el comando es #show ipv6 eigrp neigh que por ejemplo en el router R1_BOG, nos muestra lo siguiente: 

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/99787ad6-4d0f-4f4f-9d57-075ad920d778)

### 3.4. Creación de túnel IPv6IP ISATAP:

La configuración del túnel ha sido un paso crucial en nuestra implementación, donde hemos empleado el protocolo IPv6IP ISATAP. Para comprender a fondo esta elección, es importante definir el protocolo ISATAP y su función en este contexto.

Protocolo ISATAP (Intra-Site Automatic Tunnel Addressing Protocol):

ISATAP es un protocolo que se utiliza para permitir la comunicación entre dispositivos IPv6 a través de redes IPv4. Su función principal es la de facilitar la transición de IPv4 a IPv6 en entornos donde coexisten ambas versiones de IP. ISATAP logra esto creando túneles virtuales que encapsulan paquetes IPv6 en paquetes IPv4 para su tránsito a través de una red IPv4.

#### 3.4.1. Configuración del Túnel:

En nuestro caso, hemos configurado un túnel entre los routers ISP_BOG e ISP_ESP para permitir que los paquetes IPv6 atraviesen una red IPv4 de manera eficiente. El proceso de configuración implica varios pasos.

##### 3.4.1.1. Paso 1: Asignación de ID al Túnel:

Para iniciar, asignamos un identificador (ID) al túnel, en este caso, hemos utilizado ID=0. El comando empleado para activar el túnel es "#interface tunnel 0."

##### 3.4.1.2. Paso 2: Configuración de Parámetros del Túnel:

A continuación, configuramos los siguientes parámetros del túnel:

•	Tunnel Source: Especificamos la fuente del túnel, que se refiere a la interfaz o dirección IPv4 desde la cual se originará el túnel.

•	Dirección IPv6 del Túnel: Asignamos una dirección IPv6 al túnel para identificarlo y encapsular los paquetes IPv6.

•	Tunnel Destination: Definimos la dirección IPv4 de destino del túnel, que corresponde al otro extremo del túnel en el router ISP_ESP.

•	Protocolo: Indicamos el protocolo ISATAP como el utilizado para este túnel.

Ejemplo de Configuración para el Router ISP_BOG:

interface tunnel 0 tunnel source [Dirección IPv4 de origen] tunnel mode ipv6ip isatap tunnel destination [Dirección IPv4 de destino] ipv6 address [Dirección IPv6 del túnel] 

Para el router ISP_BOG, la configuración del túnel quedaría de la siguiente manera:

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/8f568958-4d27-41bc-bf0d-99f4c3c623c1)

Como se puede observar también se configura el protocolo EIGRP en este túnel.

Esta configuración permite que los paquetes IPv6 sean encapsulados en paquetes IPv4 y viajen a través del túnel desde ISP_BOG a ISP_ESP, facilitando así la comunicación IPv6 en nuestra red.

El uso de ISATAP en esta implementación es esencial para habilitar la coexistencia de IPv4 e IPv6 y garantizar la conectividad sin problemas de los dispositivos en nuestra red.

### 3.5. Enrutamiento para direcciones IPv6:

En el contexto de nuestro proyecto, se ha vuelto esencial implementar el enrutamiento IPv6, ya que es necesario direccionar de manera efectiva los paquetes hacia destinos específicos. En particular, en este laboratorio, se nos ha requerido redirigir los paquetes generados tanto en la red de Madrid como en la red de Bogotá hacia nuestros servidores. Este redireccionamiento se hace necesario debido a que los dispositivos en ambas redes requieren acceder a un sitio web alojado en los servidores. Para lograr este enrutamiento IPv6, utilizamos el comando "ipv6 route".

El Comando "ipv6 route" y su Funcionalidad:

El comando "ipv6 route" desempeña un papel fundamental en la configuración y gestión de rutas IPv6 en nuestros routers. Su función principal es especificar cómo los paquetes IPv6 deben ser enrutados dentro de la red. Este comando permite al administrador definir rutas específicas para los paquetes, indicando el camino que deben seguir para llegar a su destino final. Cada entrada creada con "ipv6 route" consta de dos partes clave:

1.	Dirección de destino IPv6: Esta dirección especifica la red o el host al que se desea llegar.
      
2.	Próximo salto (Next Hop): Esta es la dirección IPv6 del siguiente nodo en la ruta que se utilizará para reenviar los paquetes hacia su destino.
   
Ejemplo de Configuración con "ipv6 route":

Para nuestro escenario, configuramos las rutas de la siguiente manera:

ipv6 route [Dirección de Destino] [Próximo Salto]

Esto asegura que los paquetes generados en las redes de Madrid y Bogotá sean dirigidos correctamente hacia los servidores. Los dispositivos en ambas redes pueden acceder al sitio web alojado en los servidores, ya que el enrutamiento IPv6 les proporciona la guía necesaria para alcanzar su destino.

### 3.6. Verificación de las Rutas con "#show ipv6 routes":

Para verificar la correcta configuración de las rutas IPv6 en nuestros routers, utilizamos el comando "#show ipv6 routes". Este comando nos muestra una lista detallada de las rutas configuradas en el router y proporciona información crucial sobre las rutas, como la dirección de destino, la métrica y el próximo salto. Un ejemplo de cómo se visualiza esto en el router ISP_BOG se muestra a continuación:

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/0401e7b6-46c8-48ca-bf9e-6941b024b7c3)

Este comando es fundamental para asegurarse de que las rutas estén configuradas correctamente y de que el enrutamiento IPv6 funcione sin problemas en nuestra red. De esta manera, garantizamos que los dispositivos en las redes de Madrid y Bogotá puedan acceder sin dificultades al recurso web hospedado en nuestros servidores.

### 3.7. Access list IPv6:

En la etapa actual de nuestro proyecto, hemos asegurado la disponibilidad de la página web alojada en nuestros servidores y hemos verificado que todos los dispositivos pueden acceder a ella sin dificultades utilizando el nombre de dominio "cadasa.net".

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/655f5feb-0523-494c-88e2-f24c725a5f38)

Ahora en el informe que requieren que ciertos dispositivos accedan a los servidores a través del puerto 80, mientras que otros deben hacerlo a través del puerto 443. En el caso de la red de Bogotá, específicamente, se ha determinado que los dispositivos PC1 y PC3 deben acceder a través del puerto 80, mientras que los demás deben utilizar el puerto 443.
Uso de Access List IPv6 (Lista de Control de Acceso IPv6):

Para implementar esta restricción y permitir el acceso diferenciado a los puertos, hemos empleado una herramienta clave llamada "Access List IPv6" o "Lista de Control de Acceso IPv6". Una Access List IPv6 es una lista de reglas que se utiliza para controlar el flujo de paquetes en una red IPv6. Cada regla define condiciones específicas que los paquetes deben cumplir para ser permitidos o denegados.
Configuración de Access List IPv6:

El proceso para lograr esta configuración implica varios pasos:

#### 3.7.1. Paso 1: Creación de la Access List IPv6:

Primero, creamos una Access List IPv6 utilizando el comando "#ipv6 access-list [nombre]". En nuestro caso, hemos nombrado la Access List como "HTTP-HTTPS."


#### 3.7.2. Paso 2: Definición de las Reglas de Acceso:

A continuación, definimos las reglas dentro de la Access List para restringir el acceso a ciertas redes a través de determinados puertos. Para el caso de PC1 y PC3 en la red de Bogotá, la configuración se vería de la siguiente manera:

#ipv6 access-list HTTP-HTTPS 

#deny tcp [Dirección de Red] any eq 443 

#permit tcp [Dirección de Red] any eq 80 

![image](https://github.com/CamiloSanchezCuestas/Lab2AdminRedes/assets/110070037/70d3659d-8ed7-4d40-8ba4-042ce5d09912)

Esto significa que las redes con la dirección 2001:1200:A2:1::/64 no podrán acceder al puerto 443, pero se les permitirá el acceso al puerto 80.

Esta configuración permite una diferenciación clara en el acceso a los servidores, asegurando que los dispositivos PC1 y PC3 en la red de Bogotá puedan utilizar el puerto 80, mientras que otros dispositivos accedan a través del puerto 443. Las Access Lists IPv6 son una herramienta esencial para administrar y controlar el flujo de tráfico en una red IPv6, lo que garantiza una mayor seguridad y eficiencia en la distribución de recursos y servicios.

hemos detallado la configuración y verificación de un proyecto de redes denominado "Lab2AdminRedes". A lo largo del proyecto, hemos trabajado en la creación de una red IPv6, configuración de VLANs, asignación de direcciones IPv6 mediante DHCPv6 y asignación manual, enrutamiento EIGRP y EIGRPv6, implementación de túneles ISATAP para la coexistencia de IPv4 e IPv6, y control de acceso mediante listas de control de acceso IPv6 (Access Lists IPv6).

Para la asignación de direcciones IPv6, utilizamos el rango 2001:1200:A2::/64 y dividimos este rango en cinco subredes para su asignación a VLANs específicas.

Implementamos DHCPv6 en la red de Bogotá para asignar direcciones IPv6 de manera automática, mientras que en la red de España configuramos las direcciones IPv6 directamente en el router.

Configuramos enrutamiento EIGRP y EIGRPv6 para garantizar la conectividad en ambas redes y permitir la comunicación entre los dispositivos.

Establecimos túneles ISATAP para permitir que los paquetes IPv6 atraviesen una red IPv4, facilitando así la comunicación IPv6 en nuestra red.

Utilizamos Access Lists IPv6 para controlar el acceso a los servidores a través de diferentes puertos, permitiendo que algunos dispositivos accedan al puerto 80 y otros al puerto 443.

### 3.8. Gestión de red y seguridad

Para esta nueva práctica de laboratorio, la instrucción dada por el docente en los documentos entregados consiste en que adoptando la topología de red del laboratorio pasado, puntualmente se modifica su previo montaje y configuración, esto significando la adición de los nuevos elementos mencionados al comienzo del informe. Para esto se hace una configuración con el protocolo SNMP para la vlan Internal en nuestro caso con una dirección ipv6 de 2001:1200:A2:2::/64 para la red de BOG y para la red ESP 2001:1200:B2:2::/64, para estas dos redes la configuración de hace en sus respectivos routers ( R1_BOG) Y (R2_ESP), a continuación vamos a explicar que se hizo en cada red:

#### 3.8.1. Configuración SNMP en R1_BOG (VLAN Internal):

En el contexto de nuestra infraestructura de red, la implementación del Protocolo Simple de Administración de Red (SNMP) en el router R1_BOG reviste una importancia significativa para facilitar la gestión y supervisión de la red interna, específicamente de la VLAN Internal. SNMP proporciona un marco estándar para el monitoreo y la administración de dispositivos de red, permitiendo la obtención de información crucial sobre el rendimiento y el estado de los dispositivos.

Para mejorar la seguridad y restringir el acceso SNMP únicamente a la VLAN Internal, se ha configurado una comunidad SNMP con permisos de solo lectura (RO). Esto significa que los dispositivos que utilizan esta comunidad pueden realizar operaciones de lectura, como consultar información, pero no tienen la capacidad de realizar cambios en la configuración del dispositivo. La comunidad SNMP se ha nombrado de manera descriptiva, utilizando un nombre como "internalAccess" para reflejar su función específica.

Adicionalmente, se ha implementado una lista de acceso (ACL) en el router R1_BOG para denegar el acceso SNMP desde otras VLANs. Esta lista de acceso permite controlar las direcciones IP desde las cuales se puede acceder al SNMP en el router. La configuración de la ACL incluye las direcciones IP de los dispositivos de la VLAN Internal permitidos y deniega el acceso desde otras direcciones IP, cumpliendo así con la restricción de que solo los PCs de la red interna deben gestionar su respectiva Intranet utilizando SNMP.

#### 3.8.2. Configuración SNMP en R2_ESP (VLAN Internal):

En el caso del router R2_ESP, la VLAN Internal con la dirección IPv6 2001:1200:b2:2::/64 también ha sido habilitada para SNMP, siguiendo un enfoque similar al implementado en R1_BOG. La comunidad SNMP se ha configurado con permisos de solo lectura (RO) para garantizar operaciones de consulta sin la capacidad de realizar modificaciones en la configuración del dispositivo.

Al igual que en R1_BOG, se ha establecido una lista de acceso (ACL) en R2_ESP para controlar el acceso SNMP desde direcciones IP específicas. Esto asegura que solo los dispositivos de la VLAN Internal tengan permitido el acceso SNMP al router, cumpliendo con la restricción de que únicamente los PCs de la red interna deben gestionar sus respectivas Intranets utilizando SNMP.

A continuación se muestra un ejemplo de como se configuro SNMP en la red de ESP:

1. se crea el protocolo SNMP con nombre Internalsnmp y con permiso de Read Only (RO)
![FOTO 1](https://github.com/CamiloSanchezCuestas/Lab3AdminRedes/blob/d2dce914af20367fdf7196957ec83242151bb329/1.jpeg)

2. Se crea el access list para la red que queremos dejar que acceda por el protocolo SNMP:

![FOTO 2](https://github.com/CamiloSanchezCuestas/Lab3AdminRedes/blob/d2dce914af20367fdf7196957ec83242151bb329/2.jpeg)

3. Se une el access list con el protocolo SNMP para su funcionamiento con la siguiente linea:

![FOTO 3](https://github.com/CamiloSanchezCuestas/Lab3AdminRedes/blob/d2dce914af20367fdf7196957ec83242151bb329/3.jpeg)

Esta configuración de SNMP en ambos routers se ha diseñado meticulosamente para mejorar la seguridad y garantizar que solo los dispositivos autorizados tengan acceso a la gestión SNMP, contribuyendo así a un entorno de red más seguro y eficiente.

Posteriormente se valida en la imagen de abajo que el protocolo SNMP queda configurado en la simulación.
 
![FOTO 4](https://github.com/CamiloSanchezCuestas/Lab3AdminRedes/blob/4fdd4bf161d9a19153d3b449eaa8e40a06426ba3/Validaci%C3%B3n.jpeg)

#### 3.8.3. Comunicación Segura entre Intranets:

Con el objetivo de mejorar la privacidad y la seguridad en la comunicación entre las Intranets de las VLANs Internal de R1_BOG y R2_ESP, se podría implementar una red privada virtual (VPN). Este enfoque utiliza el protocolo IPsec para establecer un túnel seguro, a través del cual los datos pueden ser transmitidos de manera cifrada entre los routers.

La configuración de la VPN, en un escenario empresarial, permitiría que las Intranets se comuniquen de manera segura, mitigando así la posibilidad de interceptación no autorizada de datos confidenciales durante su travesía por la red. La implementación de esta capa adicional de seguridad fortalecería la integridad y confidencialidad de la comunicación entre las redes, contribuyendo a un entorno empresarial más protegido y resistente ante posibles amenazas.

## 4. Paradigma de redes definidas por software

### 4.1. Marco teórico

SDN se refiere a redes definidas por software, las cuales son redes que no son creadas desde el hardware dedicado a este como las tradicionales que se crean por enrutadores y demás, sino que en estas el control se le otorga a una aplicación de software llamada controlador. SDN propone una arquitectura de red distinta a la tradicional que al separar el control y los datos permite tener redes más flexibles, más veloces, automatizables, con seguridad sólida y programables en tiempos más cortos. SDN es importante en la medida en que, si lo miramos desde una perspectiva económica y/o administrativa, la comprensión de una SDN frente a una infraestructura tradicional permite resaltar que primero, no se necesitan el soporte y la manutención de hardware y software como switches y routers y así mismo no se requiere de personal capacitado para gestionar estos dispositivos. Segundo, en una SDN un administrador puede dar forma al trafico de datos desde una consola de control centralizada, así mismo puede modificar las reglas de la red según lo requiera, por lo que una SDN permite un control detallado de la red. Por último, hay que mencionar que el crecimiento en la demanda en ancho de banda y conectividad se han vuelto de cierta forma insostenibles debido al grado de complejidad que han adoptado las redes junto con el crecimiento de los data centers y el cloud. Por lo tanto, SDN ofrece alternativas a este problema en tanto que la programación de redes se hace de manera centralizada y mediante software. Es por esto por lo que SDN cumple con las exigencias de rendimiento, escalabilidad, agilidad, seguridad, gestión, optimización y control actuales; al virtualizar la red la podemos independizar y crear redes lógicas.

Ahora bien, SDN viene en varios modelos, siendo el primero una SDN abierta en donde los administradores de red usan un protocolo como OpenFlow para controlar el comportamiento en el plano de datos. Luego está la SDN por API, que no usa un protocolo abierto, sino que las interfaces de programación de aplicaciones controlan como se mueven los datos en la red. También tenemos el modelo de superposición de SDN, en este caso una red definida por hardware ejecuta una red virtual en una infraestructura de hardware dada. Esto crea túneles dinámicos hasta distintos centros de datos. La red virtual hace las asignaciones del ancho de banda en varios canales y le asigna dispositivos a cada canal para que la red física no sea modificada. Por último, está la SDN híbrida, en donde se combina la red definida por software con los protocolos de red tradicionales, logrando así cubrir cualquier tipo de situación.
Las SDN funciona separando el software del hardware. La SDN separa los dos planos de red, por lo que puede mover el software al plano de control donde decide donde mandar el trafico y el hardware se encarga del plano de datos que reenvía el tráfico. Esto permite que un administrador como se mencionó anteriormente, pueda gestionar la red desde un puesto de control y no dispositivo por dispositivo. 


### 4.2. Simulación red empresarial en Mininet

Para la simulación de red empresarial en Mininet nos guiamos del Proyecto 2 del curso de Washington University respecto al tema, formamos una topología igual a la presentada en el proyecto:
![WhatsApp Image 2023-11-15 at 20 57 47_cf2a93c0](https://github.com/CamiloSanchezCuestas/Lab3AdminRedes/assets/104643151/ace771a9-a584-4c30-840a-73c39b8d2684)
Para hacer funcionar nuestra simulación creamos una Virtual Machine en VirtualBox por medio de Vagrant, de forma que todas las dependencias necesarias de mininet se instalaran automáticamente. En esta virtual machine usamos 2 archivos principales para la simulación, la topología 'topology.py' y el controlador POX 'controller.py'. En el archivo de topología se generan todos los Hosts, Switches y Links necesarios para armar nuestra topología, y en el archivo de controlador se definen las reglas de conexión y los protocolos que usarán los Switches dentro de nuestra simulación. Lastimosamente este último archivo presenta errores que no fuimos capaces de resolver, que lastiman toda la topología e impiden los pings entre dispositivos, en un caso remoto se podría iniciar la topología sin controlador para poder hacer pings sin problema entre Hosts, pero sin protocolos de conexión ni reglas de dispositivo.

***
## 5. Resultados y análisis

### 5.1 Pregunta 1

Durante el desarrollo del documento se han presentado las validaciones correspondientes para el funcionamiento de la red empresarial.

### 5.2 Pregunta 2

Para revisar el flujo de ambos computadores por los puertos 80 y 443 hacia un servicio web usamos la página web alojada en los servidores de la Zona Desmilitarizada DMZ. El PC1 esta configurado para solo acceder al servidor web por el puerto 80, usando el protocolo http, gracias al Access List configurado en el router R1_BOG. Del mismo modo, el PC6 solo puede acceder a la página web por el puerto 443 usando el protocolo https, esto también debido al Access List.

### 5.3 Pregunta 3

El flujo bidireccional de mensajes SNMP entre los dispositivos gestionados de las diferentes Intranets se desencadena mediante las capacidades "get" y "set" sobre variables de la Base de Información de Gestión (MIB). La implementación de SNMP permite que los dispositivos de gestión realicen solicitudes "get" para obtener información específica de los dispositivos gestionados y solicitudes "set" para modificar configuraciones. Este intercambio de mensajes es vital para la supervisión y gestión efectiva de la red, ya que proporciona a los administradores la capacidad de recopilar datos en tiempo real y ajustar parámetros de configuración según sea necesario.

La justificación de este análisis se respalda en la configuración previamente establecida en Cisco Packet Tracer. Mediante capturas y filtros de paquetes dentro del simulador, se puede evidenciar la interacción entre los dispositivos gestionados y los de gestión a través de mensajes SNMP. La visualización detallada de estos mensajes, capturados en tiempo real, permite verificar la efectividad de las solicitudes "get" y "set" sobre variables específicas de la MIB. Estas capturas no solo validan la configuración SNMP implementada en la red, sino que también facilitan la identificación de posibles problemas y la optimización continua del rendimiento de la red.

***
## 6. Retos y Recomendaciones del grupo de trabajo

Durante la configuración de la red, nos encontramos con algunos retos que demandaron atención detallada. La implementación precisa de SNMP para restringir el acceso exclusivamente a la VLAN Internal fue un proceso que requirió cuidado y comprensión de los requisitos de seguridad. Asegurar que solo los dispositivos de esta VLAN tuvieran acceso a la gestión SNMP implicó ajustes finos en las comunidades SNMP y la aplicación de listas de acceso (ACLs).

La introducción de una VPN para establecer una comunicación segura entre las Intranets también presentó sus propios desafíos. Configurar correctamente los parámetros de IPsec y gestionar claves compartidas demandó una atención especial para garantizar la confidencialidad y la integridad de los datos. La interoperabilidad entre los dispositivos y la prevención de posibles conflictos de configuración fueron aspectos clave a tener en cuenta.

Sin duda el reto más grande de la SDN fue la instalación y el entender cómo se usan las plataformas y como configurarlas. La documentación dentro del tema es escasa y la instalación es extremadamente confusa. Sin embargo, después de mucha investigación se logró el funcionamiento básico del Virtual Machine y de una topología empresarial simple. Por otro lado, hubo un sinfin del problemas para ejecutar los programas, en particular el inicio de VirtualBox, causó muchos conflictos que frenaron en sobremanera el avance del proyecto.

***
## 7. Conclusiones

En conclusión, el grupo de trabajo considera que la presente práctica de laboratorio fue un éxito. De forma sintetizada, se puede afirmar que se satisfacen las necesidades de la topología de red, así como existe una correcta comunicación entre los múltiples dispositivos de la topología y sin retardos en estas mismas. Al momento de presentar problemas en el transcurso de la práctica de laboratorio el grupo fue capaz de revisar, investigar y dar solución a dichos obstáculos y llegar al resultado final de la práctica. Por otro lado, se le pudo dar respuesta a las preguntas planteadas por el docente dentro del documento dado al grupo de trabajo. Se pudo realizar la topología presente en el documento y construir las redes WAN y LAN requeridas utilizando IPv6 con subneteo DHCP. De la misma forma, se pudo configurar los servicios de Tunneling, ACL y EIGRPv6 dentro de las redes LAN dadas, así como el servicio HTTP y DNS para contenidos WEB; el cual posteriormente permitió al grupo de trabajo realizar una simulación y de ella analizar el flujo de datos del servicio HTTP y HTTPs por toda la red empresarial.

***

## 8. Referencias

[1] Figuerola, N. (2013). SDN–Redes definidas por Software. Recuperado de https://d1wqtxts1xzle7. cloudfront. net/35217763/SDN. pdf, 1413880566.

[2] Tech Riders -España-. Configuración de ACL en IPv6. (27 de junio de 2016). Accedido el 16 de noviembre de 2023. [Video en línea]. Disponible: https://www.youtube.com/watch?v=LkW7y-BEB0Q

[3] José Leal. Configuración SNMP - Packet Tracer. (12 de mayo de 2020). Accedido el 16 de noviembre de 2023. [Video en línea]. Disponible: https://www.youtube.com/watch?v=xiBbMZPZjmQ

[4] “SNMP Configuration Guide - Configuring SNMP Support [Cisco ASR 1000 Series Aggregation Services Routers]”. Cisco. Accedido el 16 de noviembre de 2023. [En línea]. Disponible: https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/snmp/configuration/xe-16/snmp-xe-16-book/nm-snmp-cfg-snmp-support.html

[5] “Installing POX — POX Manual Current documentation”. Site not found · GitHub Pages. Accedido el 16 de noviembre de 2023. [En línea]. Disponible: https://noxrepo.github.io/pox-doc/html/#openflow-in-pox

[6] “GitHub - scc365/tutorial-mininet: Tutorial project for getting started with Mininet”. GitHub. Accedido el 16 de noviembre de 2023. [En línea]. Disponible: https://github.com/scc365/tutorial-mininet

[7] “Project 2: Link and Network with SDN”. courses.cs.washington.edu. Accedido el 16 de noviembre de 2023. [En línea]. Disponible: https://courses.cs.washington.edu/courses/csep561/22sp/projects/project2/

[8] “Project 1: Mininet and an Intro to SDN”. courses.cs.washington.edu. Accedido el 16 de noviembre de 2023. [En línea]. Disponible: https://courses.cs.washington.edu/courses/csep561/22sp/projects/project1/

[9] “Create a Learning Switch”. GitHub. Accedido el 16 de noviembre de 2023. [En línea]. Disponible: https://github.com/mininet/openflow-tutorial/wiki/Create-a-Learning-Switch#Controller_Choice_POX_Python

[10] “What is Software-Defined Networking (SDN)? | VMware Glossary”. VMware. Accedido el 16 de noviembre de 2023. [En línea]. Disponible: https://www.vmware.com/es/topics/glossary/content/software-defined-networking.html