# Tarea 7. Despliegue continuo mediante GitHub Actions

## 7.1. Descripción de la automatización
Se ha configurado un flujo de trabajo de Integración y Despliegue Continuo (CI/CD) utilizando **GitHub Actions**. Este mecanismo permite que cada nuevo cambio enviado a la rama `main` del repositorio se despliegue automáticamente en el servidor web de producción `/var/www/wineshop` sin intervención manual.

## 7.2. Configuración del Workflow (.github/workflows/deploy.yml)
El archivo de definición del workflow incluye los siguientes pasos clave:

```yaml
name: Despliegue Continuo WineShop

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Ejecutar despliegue via SSH
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USERNAME }}
          key: ${{ secrets.SSH_KEY }}
          script: |
            cd /var/www/wineshop
            git pull origin main
