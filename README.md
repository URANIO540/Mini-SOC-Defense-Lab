<h1 align="center">🛡️ Mini SOC — Laboratorio de Ciberdefensa Segmentado</h1>

<p align="center">
  <b>Red corporativa segmentada con pfSense, honeypot e IDS/IPS — con tres etapas de ataque simuladas de principio a fin, detectadas y contenidas.</b><br>
  Un laboratorio <b>Blue Team + Red Team</b>: construir una red defendible, atacarla como un adversario real y demostrar la detección y la contención con evidencia antes/después.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/pfSense-212121?style=flat&logo=pfsense&logoColor=white"/>
  <img src="https://img.shields.io/badge/Suricata-IDS%2FIPS-E4002B?style=flat"/>
  <img src="https://img.shields.io/badge/Cowrie-Honeypot-3fb950?style=flat"/>
  <img src="https://img.shields.io/badge/Kali%20Linux-557C94?style=flat&logo=kalilinux&logoColor=white"/>
  <img src="https://img.shields.io/badge/MITRE%20ATT%26CK-mapped-blueviolet?style=flat"/>
</p>

---

## 🎯 Resumen

Diseño y despliegue de un **Mini SOC** sobre VMware: una red segmentada en tres zonas (**WAN / DMZ / LAN**) gobernada por un firewall **pfSense**, con controles defensivos (honeypot **Cowrie**, IDS/IPS **Suricata**) y objetivos vulnerables. Desde Kali se ejecutan **tres cadenas de ataque completas** y se demuestra, con evidencia, cómo cada control las detecta o las contiene.

## 🗺️ Arquitectura

| Zona | Red | Hosts |
|------|-----|-------|
| **WAN** | `192.168.10.0/24` | Kali Linux — atacante (`.10`) |
| **DMZ** | `192.168.20.0/24` | Metasploitable2 (`.10`) · DVWA (`.11`) · Cowrie honeypot (`.12`) · Suricata IDS/IPS |
| **LAN** | `192.168.30.0/24` | Windows 11 — víctima (`.10`) |

**Firewall pfSense 2.9.0** con 3 interfaces. Reglas clave:

- 🚫 **Bloquear DMZ → LAN** — contención: ningún host comprometido de la DMZ alcanza la red interna real.
- ✅ **Permitir WAN → DMZ** — superficie de ataque controlada.
- Redes **host-only** de VMware, completamente aisladas de internet.

## 🧱 Controles defensivos (Blue Team)

- **pfSense** — firewall y segmentación de red (base de la defensa en profundidad).
- **Suricata 7.0.9** — IDS/IPS en la DMZ, reglas *Emerging Threats Open*, modo *Block Offenders* (IPS real, no solo alerta).
- **Cowrie** — honeypot SSH que emula un servidor real y registra IP de origen, credenciales y cada comando ejecutado.

## ⚔️ Etapas de ataque y su defensa

### Etapa 1 — Honeypot
Recon (Nmap → SSH en Metasploitable2) → acceso con credenciales por defecto → recon lateral → hallazgo de un `.env` cifrado (OpenSSL `Salted__`, permisos excesivos) → exfiltración (`scp`) y descifrado offline → el atacante **reutiliza la credencial robada contra el honeypot** creyendo que es un servidor interno real.
**Resultado:** Cowrie intercepta la sesión y lo registra todo. El atacante **nunca tocó la LAN real** — la segmentación aisló el tráfico malicioso.

### Etapa 2 — Explotación Web
Recon (Nmap → HTTP en DVWA) → **SQL Injection** (`1' OR '1'='1` para bypass de autenticación, `UNION SELECT` para volcar usuarios y hashes).
**Resultado:** Suricata dispara dos firmas (`1:2016672` error de sintaxis SQL, `1:2010963` patrón UNION SELECT) y, en modo IPS, **bloquea al atacante** — *connection timed out* y bloqueo persistente del host.

### Etapa 3 — Ransomware / C2 simulado
**Infection Monkey** desplegado en Docker sobre Kali como servidor C2 → el agente se ejecuta en Windows 11 y **llama a casa** (el *Infection Map* confirma la comunicación activa) → actividad mapeada a **MITRE ATT&CK T1082** (System Information Discovery).
**Resultado:** una regla de contención en pfSense bloquea el destino exacto del C2 (`192.168.10.10:5000`) → el host queda **aislado**, el agente no logra reconectar ni descargar su payload. El log del firewall confirma el bloqueo consistente.

## 🧠 Habilidades demostradas

- **Arquitectura de red segura:** segmentación, DMZ, defensa en profundidad.
- **Firewalling (pfSense):** reglas de contención, control de movimiento lateral, análisis de logs.
- **IDS/IPS (Suricata):** instalación, rulesets, modo bloqueo, análisis de alertas.
- **Honeypots (Cowrie):** despliegue y análisis forense de sesiones.
- **Red Team:** recon (Nmap), explotación (SQLi), post-explotación, exfiltración, descifrado, simulación de C2.
- **Frameworks:** mapeo a **MITRE ATT&CK**.
- **Metodología:** validación con evidencia **antes/después** de cada control.

## 🛠️ Stack

`pfSense` · `Suricata` · `Cowrie` · `Kali Linux` · `Metasploitable2` · `DVWA` · `Infection Monkey` · `VMware` · `Nmap` · `OpenSSL` · `Docker`

## 📄 Documentación

La presentación completa del laboratorio — arquitectura, configuración paso a paso y las tres etapas de ataque con evidencia — está disponible en [**este PDF**](./UPC-PRE-202620-1ACB0025-7629-PRESENTACION-TB1-Grupo3%20.pdf).

## ⚠️ Aviso

Todo el trabajo se realizó en un **laboratorio aislado y autorizado** (redes host-only de VMware), con fines **educativos**. Las técnicas documentadas solo deben usarse en entornos propios o con permiso explícito; su uso contra sistemas de terceros es **ilegal**.

---

<p align="center">Hecho por <a href="https://github.com/URANIO540">uranio540</a> · eJPT ☢️</p>
