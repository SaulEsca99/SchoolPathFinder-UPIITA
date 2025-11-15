# 📍 SchoolPathFinder – UPIITA
## Desarrollo Web

**Autores:**  
* Escamilla Lazcano Saúl
* Valencia Hernandez Kevin Guadalupe  

[![HTML](https://img.shields.io/badge/Frontend-HTML5-orange.svg)](https://developer.mozilla.org/es/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/Estilos-CSS3-blue.svg)](https://developer.mozilla.org/es/docs/Web/CSS)
[![JS](https://img.shields.io/badge/Lógica-JavaScript-yellow.svg)](https://developer.mozilla.org/es/docs/Web/JavaScript)

---

## 🚀 Descripción General del Proyecto

**SchoolPathFinder** es una aplicación web estática cuyo objetivo es ayudar a estudiantes y visitantes a:

- Ubicar los edificios y servicios principales de **UPIITA** (IPN).
- Navegar entre secciones informativas (oferta educativa, comunidad, red de género, redes sociales).
- Consultar un **mapa interactivo** simplificado del campus, con edificios marcados y diferenciados por color.

El enfoque principal del proyecto es el **diseño de interfaz**, la **navegación clara** y una **maquetación responsiva** usando únicamente **HTML, CSS y JavaScript puro**.

---

## 🧱 1. Estructura del Proyecto

### Archivos principales

- **`ProyectoED1/Index.html`**  
  Página principal del sitio (inicio), con encabezado, navegación global, imagen de portada y accesos a secciones importantes.

- **`ProyectoED1/pages/*.html`**  
  Páginas de contenido:
  - `conocenos.html`: Historia y contexto de UPIITA.  
  - `oferta-educativa.html`: Descripción de las ingenierías (Mecatrónica, Biónica, Telemática).  
  - `comunidad.html`: Información de servicios escolares y actividades estudiantiles.  
  - `red-genero.html`: Programa de igualdad de género, recursos y eventos.  
  - `redes-sociales.html`: Tarjetas con enlaces a redes oficiales (Facebook, Twitter/X, Instagram, YouTube, LinkedIn, TikTok).  
  - `mapa-interactivo.html`: Mapa simplificado del campus con edificios clicables.

- **`ProyectoED1/css/styles.css`**  
  Hoja de estilos global con:
  - Diseño responsivo.  
  - Componentes reutilizables (cards, navegación, grid social, mapa, leyenda, etc.).  

- **`ProyectoED1/js/script.js`**  
  Lógica básica en JavaScript para:
  - Simular búsqueda de lugares.  
  - Manejar botones de categorías del mapa.  
  - Controles de zoom/centrado (simulados mediante mensajes en consola).

---

## 🗺️ 2. Mapa Interactivo del Campus

La página **`mapa-interactivo.html`** presenta un **mapa esquemático** de UPIITA:

- Cada edificio se renderiza como un bloque (`.building`) posicionado absolutamente dentro de `.map-container`.
- Colores por tipo de edificio (controlados vía CSS):
  - `aulas` – Aulas (A1, A2, A3, A4).
  - `laboratorios` – Laboratorio central.
  - `gobierno` – Edificio de gobierno.
  - `pesados` – Laboratorios pesados.
  - `servicios` – Servicios (CAE, cafetería, estacionamientos, bicis).
  - `entrada` – Entrada principal.
- Cada bloque muestra un **tooltip** (`.building-tooltip`) al pasar el mouse.
- Algunos edificios (p. ej. A1–A4) son enlaces (`<a class="building-link">`) que llevan a páginas internas con más información (como `aulas/A1.html`).

---

## 🎨 3. Diseño y Componentes de UI

El diseño se basa en:

- **Encabezado principal** (`.main-header`)  
  Con nombre de la unidad y lema.

- **Navegación primaria** (`.primary-nav`)  
  Barra de botones (`.nav-button`) que:
  - Cambian de estilo al estar activos.
  - Se adaptan a dispositivos móviles con flex-wrap.

- **Contenido central** (`.content`)  
  Tarjetas reutilizables:
  - `.department-card` – Información de departamentos y comunidad.  
  - `.career-card` – Carreras de la oferta educativa.  
  - `.program-card` – Programas específicos (p.ej. Red de Género).  

- **Social cards** (`.social-card`)  
  Usadas en `redes-sociales.html` para mostrar:
  - Icono de la red (Font Awesome).  
  - Usuario/handle.  
  - Botón de acción (Seguir / Suscribirse).  
  - Métricas simples (seguidores, publicaciones, etc.).

- **Pie de página** (`.footer` / `.main-footer`)  
  Con información de contacto y redes.

- **Diseño responsivo**  
  Mediante media queries:
  - Navegación apilada en pantallas pequeñas.
  - Ajuste de alturas del mapa.
  - Grid social colapsado a 1 columna en móvil.

---

## ⚙️ 4. Lógica en JavaScript

En `ProyectoED1/js/script.js` se implementan comportamientos básicos del sitio:

1. **Activación de categorías del mapa**
   - Selección visual de botones de categoría (`.category-btn`).
   - Preparado para filtrar edificios por tipo (actualmente muestra mensajes en consola).

2. **Simulación de búsqueda**
   - Campo de texto + botón en `.search-container`.
   - Al hacer clic o presionar Enter:
     - Se llama a `performSearch(query)` (placeholder para futura lógica de búsqueda).

3. **Controles del mapa**
   - Botones `.map-control-btn` para zoom in, zoom out y centrar.
   - Actualmente simulan la acción con mensajes en consola, dejando listo el gancho para implementar zoom real más adelante.

---

## ▶️ 5. Cómo Ejecutar el Proyecto

1. Clona o descarga el repositorio.
2. Abre en tu navegador el archivo:

   ```text
   SchoolPathFinder-main/ProyectoED1/Index.html
   ```

3. Navega usando la barra principal:
   - Inicio
   - Conócenos
   - Oferta Educativa
   - Comunidad
   - Red de Género
   - Redes Sociales
   - Mapa Interactivo

No se requiere servidor backend; todo es **HTML + CSS + JS estático**.

---

## 🔮 6. Posibles Mejoras Futuras

Algunas ideas para evolucionar SchoolPathFinder:

1. **Mapa verdaderamente interactivo**  
   - Zoom y desplazamiento reales (p.ej. con transformaciones CSS + JS).
   - Filtrado dinámico de edificios por tipo (aulas, servicios, etc.).

2. **Búsqueda de aulas/salas**  
   - Índice de aulas (A1-xxx, A2-xxx, etc.) que devuelva ubicación en el mapa.
   - Resaltado visual del edificio encontrado.

3. **Integración con datos reales**  
   - Horarios de clases.
   - Información de laboratorios (ubicación, horarios de uso).

4. **Accesibilidad**  
   - Mejorar contraste de colores.
   - Añadir atributos ARIA y navegación optimizada vía teclado.

5. **Versión móvil mejorada**  
   - Menú tipo “hamburguesa”.
   - Optimización de tamaño de elementos táctiles.

---

## 📚 Objetivo Académico

Este proyecto demuestra competencias en:

- Estructuración semántica de sitios web con **HTML5**.  
- Maquetación y estilos avanzados con **CSS3** (layouts, cards, responsive design).  
- Uso de **JavaScript** para añadir interactividad básica y preparar la arquitectura para funciones más complejas.  
- Organización de un proyecto web realista, enfocado al contexto de **UPIITA–IPN**.
