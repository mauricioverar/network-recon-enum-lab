# 🔎 Reconocimiento, Escaneo y Enumeración

## 📘 Conceptos Clave
- **Reconocimiento (Recon):** recopilación de información pública sobre el objetivo (dominios, IPs, servicios en línea, contactos).  
- **Escaneo (Scan):** envío de paquetes para identificar puertos abiertos/cerrados y servicios activos.  
- **Enumeración:** extracción de información detallada del sistema (usuarios, versiones de software, configuraciones).  

## 🎯 Importancia en Pentesting
Esta fase es crítica porque define la **superficie de ataque** y permite planificar las siguientes etapas de la prueba de penetración. Conocer servicios, puertos y vulnerabilidades existentes facilita ataques más efectivos y controlados en entornos autorizados.

## 🛠️ Herramientas Utilizadas
- **Nmap** → escaneo de puertos, servicios y versiones.  
- **OpenVAS/Nessus** → análisis de vulnerabilidades.  
- **enum4linux** → enumeración de SMB.  
- **snmpwalk** → enumeración de dispositivos vía SNMP.  
- **Wireshark** → análisis de tráfico de red.  

---

## ⚙️ Prácticas Realizadas

### 1. Escaneo básico con Nmap
nmap -sS <IP_OBJETIVO>

Escaneo SYN para detectar puertos abiertos.

---

## 2. Identificación de servicios y versiones
nmap -sS -sV <IP_OBJETIVO>

Descubre qué servicios están activos y sus versiones.

---

## 3. Fingerprinting de sistema operativo
nmap -sS -sV -O <IP_OBJETIVO>

Identifica el sistema operativo del host.

---

## 4. Instalación y configuración de OpenVAS
Se instaló OpenVAS/GVM.

Se configuró una tarea de escaneo rápido de red local para identificar vulnerabilidades comunes.

---

## 5. Enumeración con enum4linux
enum4linux -a <IP_OBJETIVO>

Extracción de usuarios, grupos y recursos compartidos vía SMB.

---

## 6. Enumeración con snmpwalk
snmpwalk -v2c -c public <IP_OBJETIVO>

Resultado: Timeout: No Response from xx.xx.xx.xx (el host no respondió a consultas SNMP).

---

## 7. Mapa de red básico con Nmap
nmap -sP <RANGO_DE_RED>

Descubrimiento de hosts activos en la red local.

---

## 8. Análisis de tráfico con Wireshark
Captura de paquetes TCP y UDP.

Identificación de protocolos activos y validación de comunicación entre hosts.

---

## 📸 Evidencias  

| Acción realizada | Evidencia | Resultado esperado | Resultado obtenido |
| --- | --- | --- | --- |
| Escaneo básico con Nmap | ![Nmap Scan](docs/img/nmap-scan.png) | Puertos abiertos identificados | ✅ Correcto |
| Identificación de servicios y versiones | ![Nmap Services](docs/img/nmap-services.png) | Servicios y versiones detectados | ✅ Correcto |
| Fingerprinting de SO | ![Nmap OS](docs/img/nmap-os.png) | Sistema operativo identificado | ✅ Correcto |
| Escaneo rápido con OpenVAS | ![OpenVAS Scan](docs/img/openvas-scan.png) | Vulnerabilidades reportadas | ✅ Correcto |
| Enumeración con enum4linux | ![Enum4linux](docs/img/enum4linux.png) | Usuarios y recursos listados | ✅ Correcto |
| Enumeración con snmpwalk | ![SNMP Walk](docs/img/snmpwalk.png) | Respuesta SNMP obtenida | ⚠️ Timeout |
| Mapa de red con Nmap | *(Sin captura, evidencia textual)* | Hosts activos descubiertos | ✅ Correcto |
| Análisis de tráfico con Wireshark | ![Wireshark Capture](docs/img/wireshark.png) | Paquetes TCP/UDP capturados | ✅ Correcto |

---

## ✅ Resultados  
- Se documentó la diferencia entre Reconocimiento, Escaneo y Enumeración.  
- Se aplicaron herramientas estándar de la industria en un entorno controlado.
- Se generaron evidencias textuales y visuales.  
- La práctica refuerza la metodología de hacking ético y la importancia de autorización y documentación.

---

## ⚠️ Nota Ética
Este laboratorio se realizó en un entorno controlado y autorizado, con fines exclusivamente educativos y académicos. No debe aplicarse en sistemas de terceros sin consentimiento explícito.

---

## 🧠 Autor  
**Mauricio Vera**  
🧪 QA Automation Specialist | 💻 Full-Stack Developer | 🎮 Indie Game Publisher  
🧪 Especialista en Automatización QA | 💻 Desarrollador Full-Stack | 🎮 Editor Independiente de Videojuegos

---

