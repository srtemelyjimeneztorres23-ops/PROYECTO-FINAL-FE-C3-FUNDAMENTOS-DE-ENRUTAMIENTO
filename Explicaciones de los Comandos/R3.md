## Router 3 (R3-DHCP) – Router central / Servidor DHCP y enrutamiento

| Comando | Descripción |
| :--- | :--- |
| enable | Ingresa al modo EXEC privilegiado del router. |
| configure terminal | Accede al modo de configuración global. |
| hostname R3-DHCP | Asigna el nombre de host R3-DHCP al equipo. |
| no ip domain-lookup | Desactiva la resolución DNS automática ante comandos mal escritos. |
| ip dhcp excluded-address 8.40.64.1 8.40.64.10 | Excluye las primeras direcciones IP (gateways HSRP y routers) del rango asignable por DHCP en la VLAN 300. |
| ip dhcp pool VLAN300_DOCENTES | Crea el pool DHCP para la red de Docentes (VLAN 300). |
| network 8.40.64.0 255.255.248.0 | Define la subred y máscara que entregará este pool DHCP. |
| default-router 8.40.64.1 | Configura la IP virtual HSRP como puerta de enlace predeterminada para los clientes. |
| ip dhcp excluded-address 8.40.75.33 8.40.75.36 | Excluye las direcciones reservadas de gateway y routers en la subred de la VLAN 500. |
| ip dhcp pool VLAN500_ACADEMICOS | Crea el pool DHCP para la red de Académicos (VLAN 500). |
| network 8.40.75.32 255.255.255.224 | Define la subred y máscara del pool de Académicos. |
| default-router 8.40.75.33 | Establece la puerta de enlace virtual para los equipos de la VLAN 500. |
| interface GigabitEthernet0/0/0 | Selecciona la interfaz punto a punto hacia R1. |
| ip address 8.40.75.101 255.255.255.252 | Asigna la dirección IP del extremo de R3-DHCP en el enlace con R1. |
| no shutdown | Activa la interfaz física. |
| interface GigabitEthernet0/1/0 | Selecciona la interfaz punto a punto hacia R2. |
| ip address 8.40.75.105 255.255.255.252 | Asigna la dirección IP del extremo de R3-DHCP en el enlace con R2. |
| no shutdown | Activa la interfaz física. |
| interface GigabitEthernet0/2/0 | Selecciona la interfaz hacia el switch multicapa SMC1. |
| ip address 8.40.75.109 255.255.255.252 | Configura la dirección IP del enlace punto a punto hacia SMC1. |
| no shutdown | Activa la interfaz física. |
| ip route 8.40.64.0 255.255.248.0 8.40.75.102 | Configura ruta estática hacia la red VLAN 300 a través de R1. |
| ip route 8.40.75.32 255.255.255.224 8.40.75.102 | Configura ruta estática hacia la red VLAN 500 a través de R1. |
| ip route 8.40.74.128 255.255.255.128 8.40.75.110 | Envía el tráfico de la VLAN 2 (Servidores) hacia SMC1. |
| ip route 8.40.74.0 255.255.255.128 8.40.75.110 | Envía el tráfico de la VLAN 3 (Empleados) hacia SMC1. |
| ip route 8.40.75.0 255.255.255.224 8.40.75.110 | Envía el tráfico de la VLAN 4 (Finanzas) hacia SMC1. |
| ip route 8.40.75.64 255.255.255.224 8.40.75.110 | Envía el tráfico de la VLAN 5 (TI) hacia SMC1. |
| ip route 8.40.75.128 255.255.255.224 8.40.75.110 | Envía el tráfico de la VLAN 6 (WIFI) hacia SMC1. |
| end | Regresa al modo EXEC privilegiado. |
| write memory | Guarda la configuración en NVRAM. |
