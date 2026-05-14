# Infraestructura Crítica TechNova Corp - Fase de Alta Disponibilidad

![Cisco](https://img.shields.io/badge/Cisco-Packet_Tracer-blue)
![OSPF](https://img.shields.io/badge/Routing-OSPF-green)
![HSRP](https://img.shields.io/badge/Redundancy-HSRP-orange)
![LACP](https://img.shields.io/badge/EtherChannel-LACP-red)
![Security](https://img.shields.io/badge/Security-ACLs-lightgrey)

## Descripción del Proyecto
Este laboratorio simula la implementación de una red empresarial de alto rendimiento para **TechNova Corp**. El diseño se basa en un modelo jerárquico de tres capas (**Core**, **Distribución** y **Acceso**), enfocado en la disponibilidad constante y la seguridad perimetral. La red está diseñada para que, ante el fallo físico de un router o un enlace, los servicios sigan operativos sin intervención humana, garantizando la continuidad del negocio.

---

## Tecnologías y Protocolos Implementados
* **Redundancia de Gateway:** HSRP (Hot Standby Router Protocol).
* **Agregación de Enlaces:** EtherChannel (LACP).
* **Enrutamiento:** OSPF Área 0 e Inter-VLAN Routing.
* **Segmentación y Servicios:** VLANs, NAT/PAT, DHCP y ACLs.
* **Seguridad de Capa 2:** Rapid PVST+, DHCP Snooping, PortFast y BPDU Guard.

---

## Topología de Red
![Topología](./Topology/Diagrama_Red.png)

La infraestructura se divide en tres niveles lógicos:
1.  **Core/Border:** 2 Routers conectados al ISP funcionando en redundancia.
2.  **Distribución:** 2 Switches Multicapa interconectados mediante fibra virtual (Port-Channel).
3.  **Acceso:** Switches que entregan conectividad final a los departamentos.

---

## Tabla de Direccionamiento

| VLAN | Departamento | Red | Gateway Virtual (HSRP) |
| :--- | :--- | :--- | :--- |
| **10** | Sistemas | 192.168.10.0/24 | 192.168.10.1 |
| **20** | Ventas | 192.168.20.0/24 | 192.168.20.1 |
| **30** | RRHH | 192.168.30.0/24 | 192.168.30.1 |

---

## Habilidades Demostradas
* **Arquitectura:** Diseño de redes empresariales y configuración de redundancia en Capa 2 y Capa 3.
* **Cisco Routing & Switching:** Implementación de protocolos dinámicos y segmentación mediante VLANs.
* **Ciberseguridad:** Seguridad de red con ACLs e implementación de servicios empresariales.
* **Operaciones:** Troubleshooting y validación de infraestructura crítica.

---

## Pruebas de Verificación y Validación

### 1. Redundancia de Gateway (HSRP)
Se validó el estado `Active/Standby` de los gateways virtuales para asegurar que siempre haya una ruta de salida activa.

| Nodo Principal (Active) | Nodo de Respaldo (Standby) |
| :--- | :--- |
| ![HSRP R1](./Topology/HSRP_R1_Active.png) | ![HSRP R2](./Topology/HSRP_R2_Standby.png) |
| ![HSRP DS1](./Topology/HSRP_DS1_Active.png) | ![HSRP DS2](./Topology/HSRP_DS2_Standby.png) |

---

### 2. Pruebas de Failover (Continuidad de Negocio)

#### **Escenario R1 (Fallo de Router de Borde)**
Se simuló la caída del router principal para verificar la conmutación automática hacia el ISP.
* **Estado Normal:** Tráfico fluye por R1.
* **Estado de Falla:** R2 asume la carga sin pérdida de paquetes críticos.

![R1 ON](./Topology/GatewayFailover_R1_ON.png)
![R1 OFF](./Topology/GatewayFailover_R1_OFF.png)

#### **Escenario DS1 (Fallo de Switch de Distribución)**
Validación de conectividad mediante ráfagas de ICMP (Ping) durante la caída física del equipo DS1.

![Ping ON](./Topology/PingFailover_DS1_ON.png)
![Ping OFF](./Topology/PingFailover_DS1_OFF.png)

---

### 3. Seguridad de Acceso (ACLs)
Se aplicaron políticas de seguridad para el control de tráfico:

![ACL Test](./Topology/ACL_Test.png)

* **Aislamiento:** Las PCs de Ventas tienen el tráfico ICMP bloqueado hacia la red de Sistemas.
* **Gestión:** El acceso administrativo vía **SSH** está restringido exclusivamente al segmento de Sistemas.

---

### 4. Agregación de Enlaces (LACP)
Verificación del EtherChannel para garantizar mayor ancho de banda y redundancia entre switches de distribución.

![EtherChannel DS1](./Topology/EtherChannel_DS1.png)
![EtherChannel DS2](./Topology/EtherChannel_DS2.png)

---

## Estructura de Archivos

### `/Config` (Configuraciones base)
* `R1-Core.txt` y `R2-Core.txt`
* `DS1-Dist.txt` y `DS2-Dist.txt`
* `AS1-Access.txt` y `AS2-Access.txt`

### `/Topology` (Recursos visuales y laboratorio)
* `TechNova_Final.pkt` (Archivo de Cisco Packet Tracer)
* `Diagrama_Red.png`
* **Evidencias HSRP:** `HSRP_DS1_Active.png`, `HSRP_DS2_Standby.png`, `HSRP_R1_Active.png`, `HSRP_R2_Standby.png`.
* **Evidencias Failover:** `GatewayFailover_R1_ON.png`, `GatewayFailover_R1_OFF.png`, `PingFailover_DS1_ON.png`, `PingFailover_DS1_OFF.png`.
* **Otras evidencias:** `EtherChannel_DS1.png`, `EtherChannel_DS2.png`, `ACL_Test.png`.