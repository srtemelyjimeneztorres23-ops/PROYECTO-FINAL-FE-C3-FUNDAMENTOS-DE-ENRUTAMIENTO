## Switch 1 (SW1) – Switch de acceso conectado a R1

| Comando | Descripción |
| :--- | :--- |
| enable | Ingresa al modo EXEC privilegiado del switch. |
| configure terminal | Accede al modo de configuración global. |
| hostname SW1 | Asigna el nombre de host SW1 al switch. |
| no ip domain-lookup | Desactiva la búsqueda DNS automática en la consola. |
| spanning-tree mode rapid-pvst | Habilita Rapid PVST+ para una convergencia rápida de Spanning Tree. |
| vlan 300 | Crea o ingresa a la VLAN 300. |
| name Docentes | Asigna el nombre Docentes a la VLAN 300. |
| vlan 500 | Crea o ingresa a la VLAN 500. |
| name Academicos | Asigna el nombre Academicos a la VLAN 500. |
| vlan 999 | Crea o ingresa a la VLAN 999. |
| name Nativa_Admin | Asigna el nombre Nativa_Admin a la VLAN 999. |
| interface GigabitEthernet0/1 | Selecciona el puerto de enlace troncal hacia R1. |
| switchport mode trunk | Configura el puerto en modo troncal permanente. |
| switchport trunk native vlan 999 | Define la VLAN 999 como VLAN nativa en el enlace troncal. |
| switchport trunk allowed vlan 300,500,999 | Restringe las VLANs permitidas en el enlace troncal a 300, 500 y 999. |
| interface range FastEthernet0/1 - 10 | Selecciona un rango de puertos de acceso para usuarios. |
| switchport mode access | Configura los puertos en modo acceso. |
| switchport access vlan 300 | Asigna los puertos de acceso a la VLAN 300 (Docentes). |
| switchport port-security | Activa la seguridad de puerto para limitar direcciones MAC. |
| switchport port-security maximum 2 | Permite hasta 2 direcciones MAC aprendidas por puerto. |
| switchport port-security violation restrict | Descarta paquetes de MACs no autorizadas y genera registro/contador sin apagar el puerto. |
| ip dhcp snooping | Habilita DHCP Snooping en el switch para prevenir servidores DHCP falsos. |
| ip dhcp snooping vlan 300,500 | Activa DHCP Snooping en las VLANs 300 y 500. |
| interface GigabitEthernet0/1 | Vuelve al puerto troncal conectado hacia el router. |
| ip dhcp snooping trust | Marca el puerto hacia el router/DHCP como confiable para mensajes DHCP. |
| end | Regresa al modo EXEC privilegiado. |
| write memory | Guarda la configuración en NVRAM. |
