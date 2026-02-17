# Small Business Landing Page Template

Una plantilla moderna y responsiva para negocios pequeños.

## 🚀 Cómo empezar

1.  Abre el archivo `index.html` en tu navegador para ver la página.
2.  Para editar, abre `index.html` con cualquier editor de texto (como Notepad o VS Code).

## 🎨 Personalización

### 1. Cambiar Colores
Abre el archivo `style.css` y busca la sección `:root` al principio. Cambia los colores allí:
```css
:root {
    --primary: #2563eb;       /* Color principal */
    --secondary: #10b981;     /* Color de acento (WhatsApp) */
}
```

### 2. Cambiar Logo e Imágenes
Reemplaza las imágenes en la carpeta `assets/img/` y `assets/products/`:

*   **Logo**: Reemplaza `assets/img/logo.png`.
*   **Portada**: Reemplaza `assets/img/hero.jpg`.
*   **Productos**: Reemplaza las imágenes `1.jpg` hasta `6.jpg` en `assets/products/`.
    *   *Nota: Intenta que todas las fotos de productos tengan el mismo tamaño (ej. 800x800px) para que se vea ordenado.*

### 3. Editar Textos e Información
En `index.html`, busca y reemplaza los textos con llaves `{ }`:

*   `{NOMBRE_NEGOCIO}`: Nombre de tu empresa.
*   `{SLOGAN_CORTO}`: Una frase corta.
*   `{WHATSAPP_NUMERO}`: Tu número (ej. 51999999999).
*   `{MAPS_EMBED_URL}`: El link de "Insertar mapa" de Google Maps.
*   `{TIKTOK_URL}`, `{INSTAGRAM_URL}`, `{FACEBOOK_URL}`: Tus redes sociales.

### 4. Cambiar el Mapa
Ve a Google Maps, busca tu dirección, dale a "Compartir" -> "Insertar un mapa", copia el enlace `src="..."` del iframe y pégalo en el `index.html`.

---
© 2026 Template generado por IA.
