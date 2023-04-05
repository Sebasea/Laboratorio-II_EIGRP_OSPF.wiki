Welcome to the Laboratorio-II_EIGRP_OSPF wiki!

### By Juan Esteban Villalobos, Juan Sebastián Viracachá

## ARCHIVO 

[SOLUCIÓN PACKET TRACER](https://unisabanaedu-my.sharepoint.com/:u:/g/personal/juanvirsu_unisabana_edu_co/ESLBejdZqzFGkFdC2abhFqQBxk6ea2VNTAY_nMzB_RKPqg?e=1UV8JG)

## VIDEO 
[VIDEO SOLUCIÓN](https://unisabanaedu-my.sharepoint.com/:f:/g/personal/juanvirsu_unisabana_edu_co/EthAaqBEJDBIqWPi3CBlFlYBbfZOaPPXeV9PIZ6NWCJp6w?e=sKHrIg)

# Procedimiento

Para la elaboración de este laboratorio se utilizó la topología de red empleada en el challenge 3. Una vez montada la estructura, se agregaron otros dispositivos para crear la red INTERNET -IPv4- y INTRANET MAD -IPv6-. El segundo paso fue plantear el direccionamiento tanto IPv6 y IPv4 en la red global.

![image](https://user-images.githubusercontent.com/94433515/230006529-f322bdc5-fe80-456a-8a72-ca84f2a7593b.png)


Se realizó la configuración básica de los switches y router Cisco siguiendo la lista de comandos proporcionada en clase y en el documento. De esta forma. se le asignaron las IP establecidas en la tabla anterior a cada interfaz de red. 

![image](https://user-images.githubusercontent.com/94433515/230006986-f143a37b-aee9-4fe2-a48d-7d992d912236.png)


# Análisis y Resultados

**Conexión Misma VLAN en INTRANET BOG**

![image](https://user-images.githubusercontent.com/94433515/229946277-abce087e-a145-4ec0-bf92-806687341f54.png)

**Conexión INTER-VLANS en INTRANET BOG**

![image](https://user-images.githubusercontent.com/94433515/229946426-7d1a3cd1-ada7-4163-acaf-72ef674af79b.png)

**Conexión Misma VLAN en INTRANET MAD**

![image](https://user-images.githubusercontent.com/94433515/229946696-ef7e712a-c647-43e7-8b1f-d4d67a79e2f9.png)

**Conexión INTER-VLANS en INTRANET MAD**

![image](https://user-images.githubusercontent.com/94433515/229946757-c55330bb-cc41-4261-82eb-354ad051924a.png)

**Conexión a la Pagina web**

![image](https://user-images.githubusercontent.com/94433515/230133767-95e644f3-8ade-46cd-85a8-efaeb6a35dcf.png)

**Conexión IPv4**

![image](https://user-images.githubusercontent.com/94433515/230135025-d3a602fe-4eea-43ea-8669-bb624cef0507.png)

A través de los mensajes PDU nos permite encontrar y verificar la conexión de red IPv4 en "INTERNET", confirmando de esta forma que existe funcionamiento interno de todas las partes/interfaces en nuestra red (INTRANET COL, SERVIDORES, INTERNET y INTRANET MAD).




Los servicios de red que manejamos en este proyecto fueron IPv6 e IPv4 los cuales ofrecen servicios similares, pero su gran diferencia es la cantidad de redes que pueden tener, ya que esta capacidad que tiene IPv6 supera con creces las de Ipv4 y esta fue creada para reemplazar IPv4 por lo que además de la capacidad también tiene otras ventajas basadas en los requerimientos de la red la cuales mencionaré a continuación:

1.Mayor seguridad: IPv6 tiene nuevas características para este aspecto de la seguridad, como la autenticación y la privacidad de las direcciones, lo cual permite proteger de maneras más adecuada la red de ataques y garantiza la integridad de los datos transmitidos.

2.Mayor eficiencia: Ipv6 maneja un enrutamiento más eficiente y simplificado por lo que mejora el rendimiento y reduce la carga en dispositivos de red en comparación con IPv4.

3.Soporte nativo para características multimedia: Ipv6 Esta característica en especial facilita la transmisión de contenido multimedia a través de internet sin la necesidad de configuraciones extra.

En este proyecto utilizamos dos protocolos de enrutamiento los cuales son EIGRP (Protocolo de vector distancia) y OSPF (protocolo de estado de enlace) que fueron los trabajados en clase y que basados en los requerimientos de red por parte de la topología presentada por nuestro profesor e igualmente sus propias características por parte de cada uno son de las mejores opciones en cuanto a protocolos de enrutamiento. A continuación explicaremos algunas de dichas características de ambos protocolos:

-EIGRP:Protocolo de enrutamiento que utiliza una tabla de enrutamiento para determinar la mejor ruta para cada destino en función de la distancia media en saltos del router, se utiliza en redes empresariales de tamaño mediano a grande.

 1. Convergencia: EIGRP tiene una convergencia muy rápida, lo cual acelera la propagación de la información de estado de la red e igualmente la red puede recuperarse rápidamente de cualquier interrupción o falla.

 2. Tolerancia a fallos: EIGRP tiene la capacidad de realizar equilibrio de carga y failover entre rutas, por lo que esto da paso a que tenga la red una mayor tolerancia a fallos y una mayor disponibilidad de la red.

 3. Soporte en redes grandes y complejas: Funciona muy bien en este tipo de redes empresariales y puede soportar miles de rutas.

-OSPF: Protocolo de enrutamiento que funciona mediante el intercambio de información sobre la topología de ka red ente los routers por medio de la difusión de paquetes de estado de enlace, se utiliza comúnmente en redes empresariales de gran tamaño.

 1. Flexibilidad: Al ser un protocolo de estado de enlace, lo que significa que cada router tiene una vista completa de la topología de red, lo que permite mayor flexibilidad a la configuración de políticas de enrutamiento y optimización de la ruta.

 2. Soporte para múltiples áreas: OSPF puede dividir la red en áreas, lo que permite una mayor escalabilidad y una mayor eficiencia en el intercambio de información de enrutamiento.

 3. Métricas ajustables: OSPF utiliza una métrica de costo que puede ser maleable para tener en cuenta otros factores como la congestión y la calidad del enlace.

Debido a que no teníamos a nuestra disposición el uso de un servidor DHCP el cual al configurarlo de manera básica los respectivos Pool nos asignaba fácilmente las respectivas IPS a nuestros dispositivos deseados por lo cual siguiendo nuestro caso tuvimos que buscar una forma en la cual asignar estas IPS en IPv6 y crear dichos pool sin el servidor por lo que logramos encontrar un método el cual es a través del DHCP "stateless" (SLAAC) que va de la mano con DHCPv6 que es perfecto, ya que en este laboratorio estamos trabajando en su mayoría con ipv6, este método funciona de forma conjunta con DHCPv6 esta se utiliza por medio de los routers para que se pueda autoconfigurarse una dirección IPv6 obteniendo a través de un mensaje Router Advertisement, él segmente de red y dirección IPv6 de Gateway por parte del Router.

De igual forma, se implemento Tunneling (o encapsulación), la cual es una técnica utilizada en redes de computadoras para enviar paquetes de datos de un protocolo dentro de otro protocolo. El objetivo principal del tunneling es permitir que los paquetes de datos viajen a través de una red que no es compatible con el protocolo original de los datos, en nuestro caso son datos o paquetes de una red IPv6 a una Red IPv4, configuramos un tunnel a traves de los routers ISP COL Y ISP MAD.

# Configuraciones

[SW_DMZ.txt](https://github.com/Sebasea/Laboratorio-II_EIGRP_OSPF/files/11153657/SW_DMZ.txt)

[SW1_Infranet.txt](https://github.com/Sebasea/Laboratorio-II_EIGRP_OSPF/files/11153621/SW1_Infranet.txt)

[R1_BOG.txt](https://github.com/Sebasea/Laboratorio-II_EIGRP_OSPF/files/11156022/R1_BOG.txt)

[ISP_ESP.txt](https://github.com/Sebasea/Laboratorio-II_EIGRP_OSPF/files/11155982/ISP_ESP.txt)

[ISP_NET.txt](https://github.com/Sebasea/Laboratorio-II_EIGRP_OSPF/files/11155995/ISP_NET.txt)

[ISP_FL.txt](https://github.com/Sebasea/Laboratorio-II_EIGRP_OSPF/files/11156013/ISP_FL.txt)

[ISP_BOG.txt](https://github.com/Sebasea/Laboratorio-II_EIGRP_OSPF/files/11156007/ISP_BOG.txt)

[R2_ESP.txt](https://github.com/Sebasea/Laboratorio-II_EIGRP_OSPF/files/11155978/R2_ESP.txt)

[SW5_Intranet.txt](https://github.com/Sebasea/Laboratorio-II_EIGRP_OSPF/files/11153972/SW5_Intranet.txt)

[SW6_Intranet.txt](https://github.com/Sebasea/Laboratorio-II_EIGRP_OSPF/files/11153977/SW6_Intranet.txt)

[SW_MultiLayer.txt](https://github.com/Sebasea/Laboratorio-II_EIGRP_OSPF/files/11153979/SW_MultiLayer.txt)

# Conclusiones

La práctica de laboratorio brindó una oportunidad invaluable para aplicar los conocimientos adquiridos en clase y llevarlos a la práctica, en particular en lo que respecta a los protocolos de direccionamiento OSPF y EIGRP para IPv4 y IPv6. Al trabajar con dispositivos de red, también se pudo reforzar habilidades y conocimientos en la configuración y el uso de comandos de red.

Durante la práctica, se enfrentaron varios desafíos, que se abordaron y resolvieron de manera efectiva, lo que permitió mejorar aún más la comprensión de los conceptos teóricos. Sin embargo, la conexión a la página web desde la red INTRANET MAD sigue siendo un problema que aún no ha sido resuelto, y se requerirá de un esfuerzo adicional para encontrar una solución.

Esta experiencia práctica no solo nos permitió consolidar y ampliar nuestros conocimientos en el campo de la redes de computadoras, sino que también nos brindó la oportunidad de trabajar en equipo, colaborar y resolver problemas en un entorno realista. Este tipo de práctica es esencial para prepararnos adecuadamente para el mundo laboral y para enfrentar los desafíos de una industria en constante evolución y cambio. En resumen, la práctica de laboratorio fue una experiencia valiosa e importante para nuestro desarrollo profesional.

Además de los beneficios mencionados anteriormente, esta práctica de laboratorio también brinda una valiosa oportunidad para identificar áreas de mejora y aprendizaje para futuros laboratorios y prácticas. En particular, el problema de conexión a la página web desde la red INTRANET MAD puede servir como una lección para mejorar la solución de problemas y la capacidad de resolución de problemas en entornos de red. Es importante tomar en cuenta las dificultades encontradas en esta práctica para poder estar mejor preparados en futuras situaciones. La reflexión y la autoevaluación después de cada práctica pueden ayudar a mejorar la comprensión y habilidades técnicas, y por ende maximizar los resultados y beneficios en cada laboratorio o práctica en el futuro.

# Desafíos
A la hora de realizar la configuración de las red de router en INTERNET IPv6, se tuvo que revisar y analizar como configurar correctamente y elegir que Protocolos de Direccionamiento se debía usar en los distintos routers.

Al realizar la parte de MAD en la topología de red enfrentarnos otra vez a la configuración de las VLANs y la conexión inter-VLANs la cual nos dio muchos problemas el laboratorio pasado, ya que no logramos dar esta comunicación entre distintas VLANs lo cual al volver a retomar en este laboratorio realizando un mejor análisis y realizando las configuraciones pertinentes al Router, los 2 Switch y al Multilayer Switch logramos crear esta conexión.

# Acta de Reunión

‌31 de marzo de 2023: Se reunieron Juan Esteban Y Juan Sebastian para revisar el trabajo y plantear el trabajo, se decidió que buscaríamos información referente al Laboratorio.

2 de abril de 2023: Se reunieron Juan Esteban Y Juan Sebastian para avanzar en una reunión para realizar en el archivo Cisco Packet Tracer, se avanzó en la configuración de la INTRANET MAD incluyendo R2_MAD.

4 y 5 de abril de 2023: Se reunieron Juan Esteban Y Juan Sebastian para avanzar en una reunión para finalizar en el archivo Cisco Packet Tracer, se avanzó en la configuración de la INTERNET, realizar el video y su respectiva wiki.

## Roles ##

### **Juan Esteban Villalobos:** Documento Packet Tracer
### **Juan Sebastian Viracacha:** Video y Wiki
## Cabe resaltar que se hizo el trabajo totalmente juntos y en el mismo momento.

# Referencias
[1] Cisco Systems, Inc. (2011). IPv6 Address Types. Cisco Press. https://www.ciscopress.com/articles/article.asp?p=3004580&seqNum=5

[2] Juan M. Aranda. Cisco Switch - Basic configuration. Slides



