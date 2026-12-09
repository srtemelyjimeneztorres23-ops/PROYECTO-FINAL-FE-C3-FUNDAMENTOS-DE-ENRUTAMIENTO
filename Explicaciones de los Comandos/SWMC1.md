## Switch Multicapa 1 (SMC1) – Core / Enrutamiento Inter-VLAN

| Comando | Descripción |
| :--- | :--- |
| enable | Ingresa al modo EXEC privilegiado del switch multicapa. |
| configure terminal | Accede al modo de configuración global. |
| hostname SMC1 | Asigna el nombre de host SMC1 al switch multicapa. |
| no ip domain-lookup | Desactiva la búsqueda DNS automática en la consola. |
| spanning-tree mode rapid-pvst | Habilita Rapid PVST+ para una convergencia rápida de Spanning Tree. |
| spanning-tree vlan 2,3,4,5,6,7 priority 4096 | Configura a SMC1 como puente raíz (Root Bridge) prioritario para estas VLANs. |
| ip routing | Habilita el enrutamiento IP de capa 3 en el switch multicapa para comunicación inter-VLAN. |
| vlan 2 | Crea la VLAN 2. |
| name Servidores | Nombra la VLAN 2 como Servidores. |
| vlan 3 | Crea la VLAN 3. |
| name Empleados | Nombra la VLAN 3 como Empleados. |
| vlan 4 | Crea la VLAN 4. |
| name Finanzas | Nombra la VLAN 4 como Finanzas. |
| vlan 5 | Crea la VLAN 5. |
| name TI | Nombra la VLAN 5 como TI. |
| vlan 6 | Crea la VLAN 6. |
| name WIFI | Nombra la VLAN 6 como WIFI. |
| vlan 7 | Crea la VLAN 7. |
| name Nativa | Nombra la VLAN 7 como Nativa. |
| interface vlan 2 | Crea/ingresa a la interfaz virtual (SVI) de la VLAN 2. |
| ip address 8.40.74.129 255.255.255.128 | Asigna la puerta de enlace (primera IP útil) de la subred Servidores. |
| no shutdown | Activa la interfaz virtual SVI 2. |
| interface vlan 3 | Crea/ingresa a la interfaz virtual (SVI) de la VLAN 3. |
| ip address 8.40.74.1 255.255.255.128 | Asigna la puerta de enlace (primera IP útil) de la subred Empleados. |
| no shutdown | Activa la interfaz virtual SVI 3. |
| interface vlan 4 | Crea/ingresa a la interfaz virtual (SVI) de la VLAN 4. |
| ip address 8.40.75.1 255.255.255.224 | Asigna la puerta de enlace (primera IP útil) de la subred Finanzas. |
| no shutdown | Activa la interfaz virtual SVI 4. |
| interface vlan 5 | Crea/ingresa a la interfaz virtual (SVI) de la VLAN 5. |
| ip address 8.40.75.65 255.255.255.224 | Asigna la puerta de enlace (primera IP útil) de la subred TI. |
| no shutdown | Activa la interfaz virtual SVI 5. |
| interface vlan 6 | Crea/ingresa a la interfaz virtual (SVI) de la VLAN 6. |
| ip address 8.40.75.129 255.255.255.224 | Asigna la puerta de enlace (primera IP útil) de la subred WIFI. |
| no shutdown | Activa la interfaz virtual SVI 6. |
| interface GigabitEthernet0/1 | Selecciona el enlace hacia R3-DHCP. |
| no switchport | Convierte el puerto en interfaz enrutada de capa 3. |
| ip address 8.40.75.110 255.255.255.252 | Asigna la IP del enlace punto a punto hacia R3-DHCP. |
| no shutdown | Activa la interfaz física. |
| ip route 0.0.0.0 0.0.0.0 8.40.75.109 | Configura la ruta por defecto hacia R3-DHCP para tráfico externo a las VLANs locales. |
| end | Regresa al modo EXEC privilegiado. |
| write memory | Guarda la configuración en NVRAM. |
