# 🖥️ Proyecto Homelab — Infraestructura, Redes y Seguridad

Documentación técnica completa del diseño, despliegue, aseguramiento y operación de un servidor **Homelab** sobre hardware reutilizado. El proyecto aplica principios de administración de sistemas Linux, segmentación de redes, defensa en profundidad, observabilidad centralizada y recuperación ante desastres (*Disaster Recovery*).

📄 **[Ver Documentación Técnica Completa (HomeLab.pdf)](./HomeLab.pdf)** *(31 páginas con diagramas, reglas de firewall, capturas y procedimientos de restauración)*.

---

## 🛠️ Stack Tecnológico

* **Sistema Operativo e Infraestructura:** Ubuntu Server 26.04 LTS sobre hardware dedicado (Multi-homing: red local + red privada aislada).
* **Contenedores y Orquestación:** Docker y Docker Compose.
* **Redes, DNS y Acceso Remoto:** Pi-hole (*Split-horizon DNS* para dominios internos `*.homelab.net` y públicos), Nginx Proxy Manager (Reverse Proxy + SSL), VPN Tailscale.
* **Seguridad y Segmentación:** Firewall en capas con **UFW** (host) e **iptables** (cadenas personalizadas en `DOCKER-USER`, *allowlists*, *blocklists* y ACLs por nivel de privilegio).
* **Administración y Monitoreo:** Cockpit, Portainer, Homepage y Uptime Kuma (monitoreo dual local vs. externo).
* **Observabilidad (Logs):** Grafana Alloy, Loki y Grafana en red Docker aislada con IPs estáticas.
* **Respaldos y Resiliencia:** Backups automatizados vía `systemd` con **Restic** + **Rclone** (cifrado AES-256 en nube, consistencia atómica en bases SQLite y retención GFS).

---

## 🏗️ Arquitectura General

El servidor opera bajo un esquema de **defensa en capas** y **mínimo privilegio**:

1. **Resolución DNS (Split-Horizon):** Los clientes internos resuelven servicios directamente hacia las interfaces locales del servidor (`192.168.1.100` / `192.168.50.2`) sin salir a Internet, mientras que el tráfico externo pasa por DNS públicos y el router hacia el Reverse Proxy.
2. **Firewall en Capas:**
   * `INPUT` (UFW): Restringe SSH, SMB y administración web (Cockpit) exclusivamente a equipos administrativos autorizados.
   * `FORWARD` (iptables / `DOCKER-USER`): Política por defecto `DROP` con cadenas dedicadas (`HOMELAB-BLOCKLIST`, `HOMELAB-NPM`, `HOMELOGS`) que limitan la comunicación entre contenedores únicamente a los puertos indispensables.
3. **Recuperación ante Desastres (DRP):** Procedimientos documentados y validados en equipo externo para restauración granular de servicios o reconstrucción completa *bare-metal* en menos de un minuto.

---

## 📂 Contenido del Repositorio

* [`HomeLab.pdf`](./HomeLab.pdf): Documento técnico detallado (puedes revisar el historial de *commits* para ver la evolución iterativa de la arquitectura).
