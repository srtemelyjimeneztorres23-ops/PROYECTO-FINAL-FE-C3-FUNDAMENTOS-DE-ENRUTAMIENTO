DIRECCIONAMIENTO DEL PROYECTO

El documento del profesor trae dos tablas de direccionamiento con las redes escritas con X.X en lugar de los dos primeros numeros de la IP. La primera es la del switch multicapa (SWM1), con las VLANs 2 a 7 y sus puertos, y la segunda es la del router R3-DHCP, con las VLANs 300, 500 y 999 y los tres enlaces punto a punto. Las X.X se sustituyen por los ultimos digitos de la matricula, y en mi caso 2026-0840 da 08.40, es decir 8.40. Ese es el motivo de que las tablas originales esten incompletas: cada estudiante las completa con su propia matricula.

Las tablas nuevas son esas mismas dos con mi direccionamiento ya aplicado (8.40.x.x). En la del switch multicapa agregue el gateway de cada VLAN, que es la primera IP util de la red y esta configurada en SMC1. En la de R3-DHCP agregue la IP virtual de HSRP, las IPs de R1 y R2 (segunda y tercera IP util, como pide la tarea 4) y las IPs de cada enlace punto a punto. Como el documento no da red para la VLAN 999 ni numero de VLAN para el WIFI, use 8.40.75.128/27 y la VLAN 6.


TABLAS ORIGINALES (con X.X)

Tabla 1 - Switch multicapa SWM1

| VLAN | Nombre | Hosts | Direccion red/prefijo | Puertos |
|------|--------|-------|-----------------------|---------|
| 2 | Servidores | 64 | X.X.74.128/25 | Fa0/1-3 |
| 3 | Empleados | 100 | X.X.74.0/25 | Fa0/4-8 |
| 4 | Finanzas | 25 | X.X.75.0/27 | Fa0/9-11 |
| 5 | TI | 16 | X.X.75.64/27 | Fa0/12-13 |
| (sin numero) | WIFI | 350 | X.X.72.0/23 | Fa0/14-18 |
| 7 | Nativa | N/A | | No utilizado |

Tabla 2 - Router R3-DHCP

| VLAN | Nombre | Hosts | Direccion red/prefijo | Puertos |
|------|--------|-------|-----------------------|---------|
| 500 | Academicos | 20 | X.X.75.32/27 | Fa0/9, Fa0/17 |
| 300 | Docentes/Estudiantes | 1500 | X.X.64.0/21 | Fa0/6, Fa0/20 |
| P2P | R3-DHCP => SMC1 | 2 | X.X.75.96/30 | N/A |
| P2P | R3-DHCP => R1 | 2 | X.X.75.100/30 | N/A |
| P2P | R3-DHCP => R2 | 2 | X.X.75.104/30 | N/A |
| 999 | Admin/Nativa | N/A | | No utilizado |


TABLAS CON MI DIRECCIONAMIENTO (X.X = 8.40)

Tabla 3 - Switch multicapa SMC1

| VLAN | Nombre | Hosts | Direccion red/prefijo | Gateway | Puertos |
|------|--------|-------|-----------------------|---------|---------|
| 2 | Servidores | 64 | 8.40.74.128/25 | 8.40.74.129 | Fa0/1-3 |
| 3 | Empleados | 100 | 8.40.74.0/25 | 8.40.74.1 | Fa0/4-8 |
| 4 | Finanzas | 25 | 8.40.75.0/27 | 8.40.75.1 | Fa0/9-11 |
| 5 | TI | 16 | 8.40.75.64/27 | 8.40.75.65 | Fa0/12-13 |
| 6 | WIFI | 350 | 8.40.72.0/23 | 8.40.72.1 | Fa0/14-18 |
| 7 | Nativa | N/A | sin uso | N/A | No utilizado |

Tabla 4 - Router R3-DHCP, R1 y R2

| VLAN | Nombre | Hosts | Direccion red/prefijo | IP virtual HSRP | R1 | R2 | Puertos |
|------|--------|-------|-----------------------|-----------------|----|----|---------|
| 500 | Academicos | 20 | 8.40.75.32/27 | 8.40.75.33 | 8.40.75.34 | 8.40.75.35 | Fa0/9, Fa0/17 |
| 300 | Docentes/Estudiantes | 1500 | 8.40.64.0/21 | 8.40.64.1 | 8.40.64.2 | 8.40.64.3 | Fa0/6, Fa0/20 |
| 999 | Admin/Nativa | N/A | 8.40.75.128/27 | 8.40.75.129 | 8.40.75.130 | 8.40.75.131 | No utilizado |

| Enlace P2P | Direccion red/prefijo | R3-DHCP | Otro extremo |
|------------|-----------------------|---------|--------------|
| R3-DHCP => SMC1 | 8.40.75.96/30 | 8.40.75.97 | SMC1: 8.40.75.98 |
| R3-DHCP => R1 | 8.40.75.100/30 | 8.40.75.101 | R1: 8.40.75.102 |
| R3-DHCP => R2 | 8.40.75.104/30 | 8.40.75.105 | R2: 8.40.75.106 |
