# WineShop - Plataforma Web de Enoturismo y Comercio de Vinos

WineShop es una aplicación web e-commerce y portal de enoturismo enfocado en el sector vitivinícola. La plataforma ofrece un catálogo dinámico de vinos, venta en línea, reserva de experiencias en bodegas, gestión de usuarios, lista de favoritos, un juego tipo arcade para verificación de edad, e integración de estándares de accesibilidad (WCAG AAA) y optimización para motores de búsqueda (SEO/GEO).

---

## 1. Nombre y Descripción de la Aplicación

* **Nombre:** WineShop (Proyecto WineShop)
* **Descripción:** Aplicación web estática multipágina diseñada para la comercialización de vinos de La Rioja y la promoción de experiencias enoturísticas. Ofrece una interfaz moderna, responsive, accesible y optimizada, permitiendo a los usuarios navegar por el catálogo, filtrar productos, gestionar un carrito de compras y su cuenta personal, así como interactuar con un mini-juego interactivo de verificación de edad.

---

## 2. Funcionalidad Principal

1. **Catálogo Dinámico de Vinos:** Filtrado y búsqueda interactiva de productos alimentados por un archivo de datos local JSON.
2. **Carrito y Proceso de Checkout:** Gestión de productos seleccionados, cálculo de totales e integración de flujo de compra.
3. **Gestión de Usuarios y Autenticación Local:** Creación de cuenta, inicio de sesión y persistencia del perfil utilizando `localStorage`.
4. **Experiencias Enoturísticas:** Portal de información y reserva para visitas a bodegas y catas.
5. **Juego Arcade Integrado:** Mini-juego en HTML5 Canvas (`arcade.js`) utilizado como mecanismo interactivo para el control de edad (`juego_menores.html`).
6. **Geolocalización y Validación:** Uso del módulo `geo.js` para detección de ubicación y `validators.js` para formularios.
7. **Accesibilidad y PWA:** Cumplimiento de pautas WCAG AAA, soporte PWA mediante Service Worker (`sw.js`) y manifiesto web (`manifest.json`).

---

## 3. Tecnologías Utilizadas

* **Lenguaje de Marcado:** HTML5 semántico
* **Estilos:** CSS3 nativo (variables CSS, Flexbox, CSS Grid, diseño responsive)
* **Lenguaje de Programación:** JavaScript Vanilla (ES6+) sin frameworks externos
* **Base de Datos / Persistencia:** `db.json` (fichero JSON plano local) y API Web `localStorage` / `sessionStorage`
* **Servidor Web:** Apache 2.4 con módulos `ssl`, `rewrite` y `headers` habilitados
* **Formatos de Soporte:** PWA (Service Worker, Web App Manifest), XML (Sitemap), TXT (Robots.txt)

---

## 4. Requisitos Necesarios para Ejecutarla

* **Servidor Web:** Apache 2.4 (o cualquier servidor HTTP estático como Nginx o Live Server).
* **Navegador Web:** Cualquier navegador moderno compatible con HTML5, CSS3, ES6 JavaScript y Service Workers (Chrome, Firefox, Edge, Safari).
* **Protocolo:** Recomendado acceso mediante HTTPS (necesario para el registro completo del Service Worker PWA).

---

## 5. Dependencias que Deben Instalarse

La aplicación está desarrollada con **tecnologías estáticas puras (Vanilla JS)**, por lo que **no requiere dependencias externas**, gestores de paquetes como Node.js (`npm`), ni compiladores o empaquetadores (`Webpack`, `Vite`).

---

## 6. Procedimiento para Instalar y Ejecutar la Aplicación

### En Entorno Local (Servidor Apache en Linux)
1. Clonar el repositorio dentro del directorio raíz de Apache:
   ```bash
   sudo git clone [https://github.com/Merino15/Proyecto_WineShop.git](https://github.com/Merino15/Proyecto_WineShop.git) /var/www/wineshop
