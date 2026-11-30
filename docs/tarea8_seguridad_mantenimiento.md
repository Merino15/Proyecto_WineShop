# Tarea 8. Seguridad y Mantenimiento

## 8.1. Auditoría de Seguridad Realizada
Se ha revisado y auditado la configuración completa del despliegue del proyecto **WineShop** en el servidor web local y en el flujo de integración continua, verificando los siguientes puntos de seguridad:

* **Gestión de credenciales y secretos:**
  * **Sin credenciales hardcoded:** El código fuente del proyecto (`index.html`, scripts JS, hojas de estilo) carece de tokens, contraseñas o datos sensibles.
  * **Protección de claves privadas:** La clave SSH (`id_ed25519`) del usuario `deploy` se almacena exclusivamente en su directorio `/home/deploy/.ssh/` con permisos estrictos (`700` para el directorio y `600` para los archivos de claves).
  * **Secretos en GitHub:** Las credenciales y variables de despliegue anteriores se gestionaron mediante *Repository Secrets* cifrados en el repositorio.

* **Control de accesos y permisos en el servidor:**
  * **Principio de mínimo privilegio:** El usuario del sistema `deploy` posee únicamente permisos de lectura y escritura sobre la raíz del proyecto `/var/www/wineshop` y permisos de ejecución de comandos limitados sin necesidad de formar parte del grupo `sudo`.
  * **Aislamiento de puertos e interfaces:** El servidor Apache escucha internamente en el puerto `80` local y no expone directamente puertos de administración a Internet. La exposición pública se gestiona de forma cifrada mediante el cliente `cloudflared` (Cloudflare Tunnel).
  * **Tráfico cifrado (HTTPS):** Las conexiones públicas se canalizan mediante Cloudflare Tunnel, garantizando el cifrado SSL/TLS de extremo a extremo hacia los clientes externos sin exponer certificados autofirmados locales.

* **Módulos de Apache y registros (Logs):**
  * **Configuración de módulos:** Se han habilitado únicamente los módulos necesarios en Apache (`rewrite`, `headers`) y se ha deshabilitado el listado directo de directorios (`Options -Indexes`).
  * **Monitorización de errores:** Los registros de auditoría y fallos del servidor HTTP se pueden consultar en tiempo real mediante el archivo `/var/log/apache2/error.log` del sistema.

* **Copias de seguridad (Backups):**
  * **Respaldo de código:** El código y la documentación están completamente respaldados mediante el control de versiones en GitHub.
  * **Respaldo de configuración:** Se dispone de copia de respaldo de los archivos de VirtualHost de Apache (`/etc/apache2/sites-available/wineshop.conf`).

---

## 8.2. Medidas de Seguridad Aplicadas
1. **Despliegue mediante Runner Local (Self-Hosted):** Se eliminó la necesidad de abrir el puerto 22 (SSH) a la red pública o realizar redirección de puertos (*port forwarding*) en el router. La propia máquina virtual inicia las conexiones salientes cifradas por HTTPS hacia GitHub para obtener actualizaciones.
2. **Exposición mediante Túnel Cifrado:** El servidor no requiere una dirección IP pública. El tráfico de los usuarios se valida a través del proxy inverso de Cloudflare utilizando la cabecera `Host` (`--http-host-header wineshop.local`).
3. **Hardening básico en Apache:** Desactivación del parámetro `ServerSignature` y restricción del listado de archivos dentro de los directorios públicos del servidor.

---

## 8.3. Propuestas de Mejora para un Entorno de Producción Real
Si el sistema fuera a desplegarse en un entorno de producción corporativo de alta disponibilidad, se aplicarían las siguientes mejoras:

1. **Firewall Dedicado (UFW / iptables):** Configurar reglas estrictas en el cortafuegos de Linux para denegar todo el tráfico entrante salvo las interfaces locales autorizadas y las conexiones del runner.
2. **Certificados TLS Propios con Let's Encrypt / Certbot:** Configurar HTTPS directamente a nivel de Apache con certificados oficiales emitidos mediante ACME en lugar de delegar el cifrado exclusivamente en el túnel.
3. **Módulos de Seguridad Avanzados:** 
   * **ModSecurity (WAF):** Instalar el cortafuegos de aplicaciones web para mitigar ataques comunes (SQLi, XSS, bots).
   * **Fail2ban:** Configurar escaneo automático de los logs para bloquear direcciones IP sospechosas que generen errores de autenticación o escaneos abusivos.
4. **Rotación y Centralización de Logs:** Implementar `logrotate` avanzado para archivar registros de acceso y errores sin saturar el espacio en disco, o enviar los logs a un servidor SIEM / ELK Stack.
5. **Estrategia de Backups Automatizados:** Configurar una tarea programada (`cron`) que realice volcados periódicos cifrados del código y configuraciones hacia un almacenamiento remoto (por ejemplo, un bucket S3 o un volumen NAS de respaldo) con políticas de retención.
