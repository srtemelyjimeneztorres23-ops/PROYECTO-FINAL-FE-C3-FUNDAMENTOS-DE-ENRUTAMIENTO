## Switch 3 (SW3) – Switch de acceso conectado a SMC1

| Comando | Descripción |
| :--- | :--- |
| enable | Ingresa al modo EXEC privilegiado del switch. |
| configure terminal | Accede al modo de configuración global. |
| hostname SW3 | Asigna el nombre de host SW3 al switch. |
| no ip domain-lookup | Desactiva la búsqueda DNS automática en la consola. |
| spanning-tree mode rapid-pvst | Habilita Rapid PVST+ para una rápida convergencia de red. |
| vlan 2 | Crea la VLAN 2. |
| name Servidores | Asigna el nombre Servidores a la VLAN 2. |
| vlan 3 | Crea la VLAN 3. |
| name Empleados | Asigna el nombre Empleados a la VLAN 3. |
| vlan 7 | Crea la VLAN 7. |
| name Nativa | Asigna el nombre Nativa a la VLAN 7. |
| interface GigabitEthernet0/1 | Selecciona el enlace troncal hacia el switch multicapa SMC1. |
| switchport mode trunk | Configura el puerto en modo troncal. |
| switchport trunk native vlan 7 | Establece la VLAN 7 como nativa en el enlace troncal. |
| switchport trunk allowed vlan 2,3,7 | Permite el paso de las VLANs 2, 3 y 7 por el enlace troncal. |
| interface range FastEthernet0/1 - 3 | Selecciona los puertos asignados a servidores. |
| switchport mode access | Configura los puertos como puertos de acceso. |
| switchport access vlan 2 | Asigna los puertos a la VLAN 2 (Servidores). |
| interface range FastEthernet0/4 - 8 | Selecciona los puertos asignados a empleados. |
| switchport mode access | Configura los puertos como puertos de acceso. |
| switchport access vlan 3 | Asigna los puertos a la VLAN 3 (Empleados). |
| switchport port-security | Activa port-security en los puertos de acceso. |
| switchport port-security maximum 2 | Limita a 2 direcciones MAC por puerto. |
| switchport port-security violation protect | Descarta paquetes de MACs no permitidas sin generar mensajes de violación. |
| end | Regresa al modo EXEC privilegiado. |
| write memory | Guarda la configuración en NVRAM. |
