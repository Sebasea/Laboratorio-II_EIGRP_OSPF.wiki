Welcome to the Laboratorio-II_EIGRP_OSPF wiki!

### By Juan Esteban Villalobos, Juan Sebastián Viracachá

## ARCHIVO 

[SOLUCIÓN PACKET TRACER](https://unisabanaedu-my.sharepoint.com/:u:/g/personal/marianachca_unisabana_edu_co/EZcsyzE6ZP9FrEIZkn6a8fEBDoDgRqC9ZJJc13DjO4wmlw?e=SXD2KM)

## VIDEO 
[VIDEO SOLUCIÓN](https://unisabanaedu-my.sharepoint.com/:v:/g/personal/marianachca_unisabana_edu_co/EbNFrWuAW69Fot4diC2Zk_EB9JfPnNvpPpJVV9FY_hFqYA?e=B4DAq0)

# Procedimiento

Para la elaboración de este laboratorio se utilizó la topología de red empleada en el challenge 3. Una vez montada la estructura, se agregaron otros dispositivos para crear la red INTERNET -IPv4- y INTRANET MAD -IPv6-. El segundo paso fue plantear el direccionamiento tanto IPv6 y IPv4 en la red global.

![image](https://user-images.githubusercontent.com/94433515/229927535-0728759f-561d-4f89-b650-d1dcd4189ed4.png)

![image](https://user-images.githubusercontent.com/94433515/229927634-a14c400b-79fb-478e-a3fe-3523b74e926f.png)

Se realizó la configuración básica de los switches y router Cisco siguiendo la lista de comandos proporcionada en clase y en el documento. De esta forma. se le asignaron las IP establecidas en la tabla anterior a cada interfaz de red. 

# Análisis y Resultados

## Verificación direcciones IP 

**Comando IP CONFIG**

![image](https://user-images.githubusercontent.com/78554835/195930158-62c0bbef-d430-455f-a7c3-7dbe076eaed9.png)

# Configuraciones
## SW1_Infranet
Current configuration : 1366 bytes
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname Switch
!
!
!
!
!
!
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
 switchport trunk native vlan 99
 switchport mode trunk
!
interface FastEthernet0/2
 switchport trunk native vlan 99
 switchport mode trunk
!
interface FastEthernet0/3
 switchport trunk native vlan 99
 switchport mode trunk
!
interface FastEthernet0/4
 switchport trunk native vlan 99
 switchport mode trunk
!
interface FastEthernet0/5
 switchport trunk native vlan 99
 switchport mode trunk
!
interface FastEthernet0/6
!
interface FastEthernet0/7
!
interface FastEthernet0/8
!
interface FastEthernet0/9
!
interface FastEthernet0/10
!
interface FastEthernet0/11
!
interface FastEthernet0/12
!
interface FastEthernet0/13
!
interface FastEthernet0/14
!
interface FastEthernet0/15
!
interface FastEthernet0/16
!
interface FastEthernet0/17
!
interface FastEthernet0/18
!
interface FastEthernet0/19
!
interface FastEthernet0/20
!
interface FastEthernet0/21
!
interface FastEthernet0/22
!
interface FastEthernet0/23
!
interface FastEthernet0/24
!
interface GigabitEthernet0/1
!
interface GigabitEthernet0/2
!
interface Vlan1
 no ip address
 shutdown
!
!
!
!
!
!
line con 0
!
line vty 0 4
 login
line vty 5 15
 login
!
!
!
!
end
# Conclusiones

La practica de laboratorio nos permitió aplicar los conocimientos vistos en clase de subneteo y direccionamiento IPv4 en una red LAN, así mismo reforzar habilidades de cableado estructurado, configuración basica de dispositivos de red y uso de comandos de red.

Por otro lado el switch #2 fue configurado de la misma manera que los demás sin emabargo, presenta una falla de conectividad a la que despues de examinarlo no fue posible encontrarle solución.

# Desafíos
A la hora de realizar la configuración de las red de router en INTERNET IPv6, se tuvo que revisar y analizar como configurar correctamente y elegir que Protocolos de Direccionamiento se debía usar en los distintos routers.
# Referencias
[1] Cisco Systems, Inc. (2011). IPv6 Address Types. Cisco Press. https://www.ciscopress.com/articles/article.asp?p=3004580&seqNum=5

[2] Juan M. Aranda. Cisco Switch - Basic configuration. Slides


‌
