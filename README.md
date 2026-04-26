# Examen-Final-Fundamentos-de-Enrutamiento

Cisco CLI (Configuración Base)
enable - Entra al modo privilegiado.
configure terminal - Entra a configuración global.
hostname - Asigna nombre al dispositivo.
ip domain-name itla.edu.do - Define el dominio.
crypto key generate rsa modulus 1024 - Genera claves RSA.
username 20252170 password Fe2024 - Crea usuario plano.
username opelegrino secret Fe2024 - Crea usuario cifrado.
line vty 0 4 - Configura líneas virtuales.
transport input ssh - Obliga uso de SSH.
login local - Pide autenticación local.
exit - Sube un nivel.

Capa 2: Switches
SW1 (Root Bridge y Enlaces):
vlan 300 - Crea VLAN 300.
name Estudiantes - Nombra VLAN.
vlan 500 - Crea VLAN 500.
name Academicos - Nombra VLAN.
vlan 999 - Crea VLAN 999.
name Administrativa - Nombra VLAN.
exit - Sube un nivel.
spanning-tree vlan 300,500,999 root primary - Define switch como puente raíz.
interface range fa0/22, fa0/24 - Selecciona rango de puertos.
channel-protocol lacp - Usa LACP.
channel-group 1 mode active - Activa Port-Channel 1.
exit - Sube un nivel.
interface port-channel 1 - Entra al canal lógico.
switchport mode trunk - Hace el enlace troncal.
switchport trunk native vlan 999 - Asigna VLAN nativa.
exit - Sube un nivel.
interface gig0/1 - Entra al puerto Gigabit.
switchport mode trunk - Hace el enlace troncal.
switchport trunk native vlan 999 - Asigna VLAN nativa.
exit - Sube un nivel.
interface fa0/9 - Entra al puerto FastEthernet.
switchport mode access - Configura puerto de acceso.
switchport access vlan 500 - Asigna a VLAN 500.
no shutdown - Enciende interfaz.
exit - Sube un nivel.
interface vlan 999 - Entra a interfaz virtual.
ip address 192.168.99.10 255.255.255.0 - Asigna IP.
no shutdown - Enciende interfaz virtual.
exit - Sube un nivel.
ip default-gateway 192.168.99.1 - Define puerta de enlace.
do write memory - Guarda configuración.

SW2:
vlan 300 - Crea VLAN 300.
name Estudiantes - Nombra VLAN.
vlan 500 - Crea VLAN 500.
name Academicos - Nombra VLAN.
vlan 999 - Crea VLAN 999.
name Administrativa - Nombra VLAN.
exit - Sube un nivel.
interface range fa0/22, fa0/24 - Selecciona rango de puertos.
channel-protocol lacp - Usa LACP.
channel-group 1 mode active - Activa Port-Channel 1.
exit - Sube un nivel.
interface port-channel 1 - Entra al canal lógico.
switchport mode trunk - Hace el enlace troncal.
switchport trunk native vlan 999 - Asigna VLAN nativa.
exit - Sube un nivel.
interface gig0/1 - Entra al puerto Gigabit.
switchport mode trunk - Hace el enlace troncal.
switchport trunk native vlan 999 - Asigna VLAN nativa.
exit - Sube un nivel.
interface fa0/5 - Entra al puerto FastEthernet.
switchport mode access - Configura puerto de acceso.
switchport access vlan 300 - Asigna a VLAN 300.
no shutdown - Enciende interfaz.
exit - Sube un nivel.
interface vlan 999 - Entra a interfaz virtual.
ip address 192.168.99.11 255.255.255.0 - Asigna IP.
no shutdown - Enciende interfaz virtual.
exit - Sube un nivel.
ip default-gateway 192.168.99.1 - Define puerta de enlace.
do write memory - Guarda configuración.

SW-Srv (Limpieza de puertos aplicada):
interface range fa0/1 - 24, gig0/2 - Selecciona rango de puertos.
switchport mode access - Configura puertos de acceso.
no shutdown - Enciende interfaces.
exit - Sube un nivel.
interface gig0/1 - Entra al puerto Gigabit.
switchport mode trunk - Hace el enlace troncal.
no shutdown - Enciende interfaz.
exit - Sube un nivel.
interface vlan 1 - Entra a interfaz virtual.
ip address 192.168.32.2 255.255.255.0 - Asigna IP.
no shutdown - Enciende interfaz virtual.
exit - Sube un nivel.
ip default-gateway 192.168.32.1 - Define puerta de enlace.
do write memory - Guarda configuración.

Capa 3: Routers y Enrutamiento
R4 (Router Activo HSRP):
interface se0/1/1 - Entra a puerto Serial.
ip address 192.168.100.9 255.255.255.252 - Asigna IP.
no shutdown - Enciende interfaz.
exit - Sube un nivel.
interface gig0/0 - Entra a puerto Gigabit.
no shutdown - Enciende interfaz.
exit - Sube un nivel.
interface gig0/0.300 - Entra a subinterfaz 300.
encapsulation dot1Q 300 - Etiqueta VLAN 300.
ip address 192.168.30.3 255.255.255.0 - Asigna IP.
ip helper-address 192.168.100.10 - Redirige DHCP.
standby 1 ip 192.168.30.1 - IP virtual HSRP.
standby 1 priority 110 - Prioridad HSRP.
standby 1 preempt - Permite retomar rol.
exit - Sube un nivel.
interface gig0/0.500 - Entra a subinterfaz 500.
encapsulation dot1Q 500 - Etiqueta VLAN 500.
ip address 192.168.50.3 255.255.255.0 - Asigna IP.
ip helper-address 192.168.100.10 - Redirige DHCP.
standby 2 ip 192.168.50.1 - IP virtual HSRP.
standby 2 priority 110 - Prioridad HSRP.
standby 2 preempt - Permite retomar rol.
exit - Sube un nivel.
interface gig0/0.999 - Entra a subinterfaz 999.
encapsulation dot1Q 999 native - Etiqueta VLAN 999 nativa.
ip address 192.168.99.3 255.255.255.0 - Asigna IP.
ip helper-address 192.168.100.10 - Redirige DHCP.
standby 3 ip 192.168.99.1 - IP virtual HSRP.
standby 3 priority 110 - Prioridad HSRP.
standby 3 preempt - Permite retomar rol.
exit - Sube un nivel.
ip route 0.0.0.0 0.0.0.0 192.168.100.10 - Ruta estática por defecto.
do write memory - Guarda configuración.

R1 (Router Standby HSRP):
interface gig0/1 - Entra a puerto Gigabit.
ip address 192.168.100.1 255.255.255.252 - Asigna IP.
no shutdown - Enciende interfaz.
exit - Sube un nivel.
interface gig0/0 - Entra a puerto Gigabit.
no shutdown - Enciende interfaz.
exit - Sube un nivel.
interface gig0/0.300 - Entra a subinterfaz 300.
encapsulation dot1Q 300 - Etiqueta VLAN 300.
ip address 192.168.30.2 255.255.255.0 - Asigna IP.
ip helper-address 192.168.100.2 - Redirige DHCP.
standby 1 ip 192.168.30.1 - IP virtual HSRP.
exit - Sube un nivel.
interface gig0/0.500 - Entra a subinterfaz 500.
encapsulation dot1Q 500 - Etiqueta VLAN 500.
ip address 192.168.50.2 255.255.255.0 - Asigna IP.
ip helper-address 192.168.100.2 - Redirige DHCP.
standby 2 ip 192.168.50.1 - IP virtual HSRP.
exit - Sube un nivel.
interface gig0/0.999 - Entra a subinterfaz 999.
encapsulation dot1Q 999 native - Etiqueta VLAN 999 nativa.
ip address 192.168.99.2 255.255.255.0 - Asigna IP.
ip helper-address 192.168.100.2 - Redirige DHCP.
standby 3 ip 192.168.99.1 - IP virtual HSRP.
exit - Sube un nivel.
ip route 0.0.0.0 0.0.0.0 192.168.100.2 - Ruta estática por defecto.
do write memory - Guarda configuración.

R3 (LAN Superior):
interface gig0/0 - Entra a puerto Gigabit.
ip address 192.168.32.1 255.255.255.0 - Asigna IP.
no shutdown - Enciende interfaz.
exit - Sube un nivel.
interface se0/1/0 - Entra a puerto Serial.
ip address 192.168.100.5 255.255.255.252 - Asigna IP.
no shutdown - Enciende interfaz.
exit - Sube un nivel.
ip route 0.0.0.0 0.0.0.0 192.168.100.6 - Ruta estática por defecto.
ip route 192.168.30.0 255.255.255.0 192.168.100.6 - Ruta estática.
ip route 192.168.50.0 255.255.255.0 192.168.100.6 - Ruta estática.
ip route 192.168.99.0 255.255.255.0 192.168.100.6 - Ruta estática.
do write memory - Guarda configuración.

R2-C (Core, DHCP y Ruteo):
interface gig0/1 - Entra a puerto Gigabit.
description Hacia R1 - Añade descripción.
ip address 192.168.100.2 255.255.255.252 - Asigna IP.
no shutdown - Enciende interfaz.
exit - Sube un nivel.
interface se0/1/0 - Entra a puerto Serial.
description Hacia R3 - Añade descripción.
ip address 192.168.100.6 255.255.255.252 - Asigna IP.
no shutdown - Enciende interfaz.
exit - Sube un nivel.
interface se0/1/1  - Entra a puerto Serial.
description Hacia R4 - Añade descripción.
ip address 192.168.100.10 255.255.255.252 - Asigna IP.
no shutdown - Enciende interfaz.
exit - Sube un nivel.

! DHCP Exclusiones y Pools
ip dhcp excluded-address 192.168.30.1 192.168.30.3 - Excluye IPs de DHCP.
ip dhcp pool ESTUDIANTES - Crea pool DHCP.
network 192.168.30.0 255.255.255.0 - Define red de DHCP.
default-router 192.168.30.1 - Define gateway DHCP.
exit - Sube un nivel.
ip dhcp excluded-address 192.168.50.1 192.168.50.3 - Excluye IPs de DHCP.
ip dhcp pool ACADEMICOS - Crea pool DHCP.
network 192.168.50.0 255.255.255.0 - Define red de DHCP.
default-router 192.168.50.1 - Define gateway DHCP.
exit - Sube un nivel.
ip dhcp excluded-address 192.168.99.1 192.168.99.3 - Excluye IPs de DHCP.
ip dhcp pool ADMINISTRATIVA - Crea pool DHCP.
network 192.168.99.0 255.255.255.0 - Define red de DHCP.
default-router 192.168.99.1 - Define gateway DHCP.
exit - Sube un nivel.

! Enrutamiento Estático
ip route 192.168.32.0 255.255.255.0 192.168.100.5 - Ruta estática.
ip route 192.168.30.0 255.255.255.0 192.168.100.9 - Ruta estática.
ip route 192.168.50.0 255.255.255.0 192.168.100.9 - Ruta estática.
ip route 192.168.99.0 255.255.255.0 192.168.100.9 - Ruta estática.
ip route 192.168.30.0 255.255.255.0 192.168.100.1 10 - Ruta estática flotante.
ip route 192.168.50.0 255.255.255.0 192.168.100.1 10 - Ruta estática flotante.
ip route 192.168.99.0 255.255.255.0 192.168.100.1 10 - Ruta estática flotante.
do write memory - Guarda configuración.
