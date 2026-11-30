# Tarea 6. Publicación mediante Cloudflare Tunnel

## 6.1. Descripción de la herramienta
Cloudflare Tunnel (`cloudflared`) permite exponer servicios web locales hospedados en un servidor o máquina virtual hacia Internet de forma segura y cifrada, sin necesidad de abrir puertos en el router ni configurar IP pública o DNS dinámicos.

## 6.2. Procedimiento de instalación y despliegue
1. **Instalación del cliente en Linux:**
   Se descargó e instaló el paquete ejecutable oficial para Ubuntu:
   ```bash
   wget -q [https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb](https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb)
   sudo dpkg -i cloudflared-linux-amd64.deb
