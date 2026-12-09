## Switch 2 (SW2) – Switch de acceso conectado a R2

| Comando | Descripción |
| :--- | :--- |
| enable | Ingresa al modo EXEC privilegiado del switch. |
| configure terminal | Accede al modo de configuración global. |
| hostname SW2 | Asigna el nombre de host SW2 al switch. |
| no ip domain-lookup | Desactiva la búsqueda DNS automática ante errores de escritura. |
| spanning-tree mode rapid-pvst | Configura Rapid PVST+ como protocolo de Spanning Tree. |
| vlan 300 | Crea o selecciona la VLAN 300. |
| name Docentes | Nombra la VLAN 300 como Docentes. |
| vlan 500 | Crea o selecciona la VLAN 500. |
| name Academicos | Nombra la VLAN 500 como Academicos. |
| vlan 999 | Crea o selecciona la VLAN 999. |
| name Nativa_Admin | Nombra la VLAN 999 como Nativa_Admin. |
| interface GigabitEthernet0/1 | Selecciona el enlace troncal hacia R2. |
| switchport mode trunk | Establece el puerto en modo troncal. |
| switchport trunk native vlan 999 | Configura la VLAN 999 como nativa en el troncal. |
| switchport trunk allowed vlan 300,500,999 | Permite únicamente las VLANs 300, 500 y 999 en el enlace troncal. |
| interface range FastEthernet0/1 - 10 | Selecciona los puertos de acceso para estaciones finales. |
| switchport mode access | Configura los puertos en modo acceso. |
| switchport access vlan 500 | Asigna los puertos a la VLAN 500 (Académicos). |
| switchport port-security | Habilita seguridad de puerto en las interfaces de acceso. |
| switchport port-security maximum 2 | Limita a un máximo de 2 direcciones MAC por puerto. |
| switchport port-security violation restrict | Aplica la acción restrict ante violaciones de seguridad de puerto. |
| ip dhcp snooping | Activa DHCP Snooping de forma global en SW2. |
| ip dhcp snooping vlan 300,500 | Aplica DHCP Snooping sobre las VLANs 300 y 500. |
| interface GigabitEthernet0/1 | Selecciona el puerto hacia el router. |
| ip dhcp snooping trust | Define el puerto conectado al router como confiable para DHCP. |
| end | Regresa al modo EXEC privilegiado. |
| write memory | Guarda la configuración en NVRAM. |
