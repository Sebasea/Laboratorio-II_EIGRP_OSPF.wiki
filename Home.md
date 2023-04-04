Welcome to the Laboratorio-II_EIGRP_OSPF wiki!

### By Juan Esteban Villalobos, Juan Sebastián Viracachá

## ARCHIVO 

[SOLUCIÓN PACKET TRACER](https://unisabanaedu-my.sharepoint.com/:u:/g/personal/marianachca_unisabana_edu_co/EZcsyzE6ZP9FrEIZkn6a8fEBDoDgRqC9ZJJc13DjO4wmlw?e=SXD2KM)

## VIDEO 
[VIDEO SOLUCIÓN](https://unisabanaedu-my.sharepoint.com/:v:/g/personal/marianachca_unisabana_edu_co/EbNFrWuAW69Fot4diC2Zk_EB9JfPnNvpPpJVV9FY_hFqYA?e=B4DAq0)

# Procedimiento

Para la elaboración de este laboratorio se utilizó la topología de red empleada en el workshop #4 de este curso. Una vez montada la estructura se continuo el proceso realizando el cableado estructurado en la sala de redes y en la topología física. El segundo paso fue plantear la propuesta de división de la red por lo que se realizo el debido procedimiento teniendo en cuenta que cada VLAN requería 254 clientes.

![image](https://user-images.githubusercontent.com/78554835/195761343-62e21e60-ff24-49c6-9583-edd6352c77e1.png)

Seguido de esto se le asignó una IP a cada dispositivo correspondiente a su VLAN.

![image](https://user-images.githubusercontent.com/78554835/195761969-b15ac1a1-bc06-481b-b31e-be2c49161e95.png)

Se realizó la configuración básica de los switches y router CISCo siguiendo la lista de comandos proporcionada en clase y se le asignaron las IP establecidas en la tabla anterior a cada interfaz de red. A partir de este punto se hicieron las respectivas verificaciones de los pasos mencionados anteriormente y por último la simulación para el análisis del trafico.

# Análisis y Resultados

## Verificación direcciones IP 

**Comando IP CONFIG**

![image](https://user-images.githubusercontent.com/78554835/195930158-62c0bbef-d430-455f-a7c3-7dbe076eaed9.png)

## Verificación de VLANS

**Comando SHOW VLAN**

![image](https://user-images.githubusercontent.com/78554835/195930883-6bf1150f-69ea-42a3-86e6-e3cbd4efa9b7.png)

## Configuración interVLANS

1. ¿En qué interface del router se debe configurar? 
Se debe configurar en la interface Fa 0/1

2. ¿Cuántas subinterfaces se deben crear y configurar? 
Se deben crear 4 subinterfaces.

3. ¿Qué protocolo de encapsulamiento se debe configurar?

Se debe utilizar el protocolo de encapsulamiento IEEE 802.1Q o (dot1Q) utilizado para que multiples redes puedan compartir datos por el mismo medio físico sin presentar interferencia. 

## Conectividad entre PCs

**Conectividad de PCs conectados a la msima VLAN - Comando PING + IP del PC de la misma VLAN**

![image](https://user-images.githubusercontent.com/78554835/195945032-a10bbabd-bffa-4e57-b63c-e661bdf2e186.png)


**Conectividad de los PCs con su puerta de enlace**

![image](https://user-images.githubusercontent.com/78554835/195949959-94533c3b-6cc1-4c5e-b44c-f581975ee7f5.png)


**Conectividad de PCs conectados a la msima VLAN - Comando PING + IP del PC de VLAN distinta**

![image](https://user-images.githubusercontent.com/78554835/195949456-0d25b5f0-98ea-45f5-9d73-205917a59f56.png)


##  Verificación Telnet

![image](https://user-images.githubusercontent.com/78554835/195950216-e1e9493e-baae-427c-b889-4255ad9eeeeb.png)

## Tráfico generado
![image](https://user-images.githubusercontent.com/94433515/195956785-5accbecf-723d-49a7-b3a1-686efea37a20.png)
![image](https://user-images.githubusercontent.com/94433515/195956795-e3664325-fc5a-43b3-bb7c-e16bbfd555df.png)
En las imagenes anteriormente mostradas se demuestra que hay un tráfico de paquetes dentro de la red.

# Conclusiones

La practica de laboratorio nos permitió aplicar los conocimientos vistos en clase de subneteo y direccionamiento IPv4 en una red LAN, así mismo reforzar habilidades de cableado estructurado, configuración basica de dispositivos de red y uso de comandos de red.

Por otro lado el switch #2 fue configurado de la misma manera que los demás sin emabargo, presenta una falla de conectividad a la que despues de examinarlo no fue posible encontrarle solución.

# Desafíos
A la hora de realizar las pruebas observamos que había dificultades a la hora de realizar conexión entre computadores de la misma Vlan y diferente Vlan, por ende tampoco funcionaba el TELNET, para solucionarlo, miramos las conexiones y no encontrábamos ningún error, entonces decidimos realizar el cableado haciendo el seguimiento y verificando que los cables si estuvieran correctamente conectados por medio de la descripción que nos brinda Packet tracer.
Por otro lado, tuvimos un problema con la conexión de entre los switches y computadores debido a que consideramos innecesario hacer uso de los "Copper wall mount" debido a que íbamos a hacer una conexión directa, sin embargo, al hacerlo de esta forma no funcionaba. Después de hacer la misma conexión pero esta vez sí haciendo uso de este, nos funcionó correctamente.
# Referencias
[1] Subnetting Examples There are three types of subnetting examples I will show in this document: 1) Subnetting when given a. (s. f.). Recuperado 13 de Octubre de 2022, de https://docplayer.net/6714465-Subnetting-examples-there-are-three-types-of-subnetting-examples-i-will-show-in-this-document.html?classId=f93af03a-a8e8-434d-8f2f-44d977213e9b

[2] Juan M. Aranda. Cisco Switch - Basic configuration. Slides

[3] Telnet: ¿qué es y cómo se activa? (n.d.). IONOS Digital Guide. Recuperado Septiembre 26, 2022, de https://www.ionos.es/digitalguide/servidores/herramientas/telnet-el-protocolo-para-cualquier-plataforma/

‌
