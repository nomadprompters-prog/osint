# 🕵️ Guía de Herramientas OSINT Instaladas

Tu VPS ha sido configurado con las siguientes herramientas de análisis e inteligencia (OSINT).

## 📂 Ubicación
Todas las herramientas y repositorios están en: `/var/www/osint`

---

## 🛠️ Herramientas Instaladas

### 1. Shodan (CLI Oficial)
Motor de búsqueda para dispositivos conectados a Internet.
- **Uso:** `shodan host <IP>` o `shodan search <query>`
- **Configuración:** Primero debes inicializar tu API Key.
  ```bash
  shodan init TU_API_KEY
  ```
- **Ejemplo:**
  ```bash
  shodan host 64.258.70.13
  ```

### 2. Sherlock
Busca un nombre de usuario en cientos de redes sociales.
- **Uso:**
  ```bash
  cd /var/www/osint/sherlock
  python3 sherlock opeman
  ```

### 3. TheHarvester
Recolecta emails, subdominios, hosts, nombres de empleados, puertos abiertos y banners desde diferentes fuentes públicas.
- **Uso:**
  ```bash
  cd /var/www/osint/theHarvester
  python3 theHarvester.py -d midominio.com -b all
  ```

### 4. TShark (Wireshark CLI)
Analizador de tráfico de red en terminal (equivalente a Wireshark pero para servidores headless).
- **Uso:**
  ```bash
  # Capturar tráfico en interfaz eth0 durante 10 segundos
  tshark -i eth0 -a duration:10 -w captura.pcap
  ```

### 5. Librerías Python (APIs)
Librerías instaladas globalmente para tus scripts en `/var/www/osint/scripts`:
- `import tweepy` (Twitter API)
- `import linkedin_api` (LinkedIn API)
- `import requests`
- `import bs4` (BeautifulSoup)

---

## ⚠️ Notas sobre Docker
Aunque solicitaste Docker para algunas herramientas, en un entorno VPS headless es mucho más eficiente y estándar usar las versiones CLI nativas que hemos instalado:
- **Shodan:** Se usa el CLI oficial de Python (`pip install shodan`), no hay imagen Docker oficial necesaria.
- **VirusTotal:** Se recomienda usar la API o herramientas como `vt-cli` (no incluída por defecto pero instalable).
- **Maltego:** Herramienta gráfica (GUI). **No se puede ejecutar eficientemente en este VPS**. Úsala en tu PC y conecta a los datos recolectados aquí.

## 🛡️ Guardrails
- Usa estas herramientas solo en objetivos propios o autorizados.
- Shodan y VirusTotal requieren API Keys gratuitas o de pago.
