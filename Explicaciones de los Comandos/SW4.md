## Switch 4 (SW4) – Switch de acceso conectado a SMC1

| Comando | Descripción |
| :--- | :--- |
| enable | Ingresa al modo EXEC privilegiado del switch. |
| configure terminal | Accede al modo de configuración global. |
| hostname SW4 | Asigna el nombre de host SW4 al switch. |
| no ip domain-lookup | Desactiva la búsqueda DNS automática ante errores de escritura. |
| spanning-tree mode rapid-pvst | Configura Rapid PVST+ como protocolo de Spanning Tree. |
| vlan 4 | Crea la VLAN 4. |
| name Finanzas | Asigna el nombre Finanzas a la VLAN 4. |
| vlan 5 | Crea la VLAN 5. |
| name TI | Asigna el nombre TI a la VLAN 5. |
| vlan 6 | Crea la VLAN 6. |
| name WIFI | Asigna el nombre WIFI a la VLAN 6. |
| vlan 7 | Crea la VLAN 7. |
| name Nativa | Asigna el nombre Nativa a la VLAN 7. |
| interface GigabitEthernet0/1 | Selecciona el enlace troncal hacia SMC1. |
| switchport mode trunk | Configura el puerto en modo troncal. |
| switchport trunk native vlan 7 | Define la VLAN 7 como VLAN nativa en el troncal. |
| switchport trunk allowed vlan 4,5,6,7 | Permite las VLANs 4, 5, 6 y 7 en el enlace troncal. |
| interface range FastEthernet0/9 - 11 | Selecciona los puertos del área de Finanzas. |
| switchport mode access | Configura los puertos en modo acceso. |
| switchport access vlan 4 | Asigna los puertos a la VLAN 4 (Finanzas). |
| interface range FastEthernet0/12 - 13 | Selecciona los puertos del área de TI. |
| switchport mode access | Configura los puertos en modo acceso. |
| switchport access vlan 5 | Asigna los puertos a la VLAN 5 (TI). |
| interface range FastEthernet0/14 - 18 | Selecciona los puertos destinados a WIFI. |
| switchport mode access | Configura los puertos en modo acceso. |
| switchport access vlan 6 | Asigna los puertos a la VLAN 6 (WIFI). |
| end | Regresa al modo EXEC privilegiado. |
| write memory | Guarda la configuración en NVRAM. |
