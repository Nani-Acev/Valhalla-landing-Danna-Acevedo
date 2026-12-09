## Landing Page — Valhalla 

    Nombre completo: [Danna Melisa Acevedo]
    Clan: [Ritchie]
    Cohorte: [Cohorte 8+]

Enlaces del proyecto

    Repositorio en GitHub: https://github.com/Nani-Acev/Valhalla-landing-Danna-Acevedo.git
    Sitio en GitHub Pages: https://<tu-usuario>.github.io/valhalla-landing-<nombre>-<apellido>/


Validación W3C

    Reemplaza esta línea con tu captura del validador W3C sin errores: ![Validación W3C](assets/img/w3c-validador.png)

## Decisiones técnicas

    Etiquetas HTML semánticas en lugar de puro <div>: Usé <header>, <nav>, <main>, <section>, <article>, <figure>, <figcaption>, <blockquote>, <details> y <footer> para darle significado a cada parte del contenido y mejorar la accesibilidad y la lectura del código.
    Menú móvil y carrusel sin JavaScript: Para el menú en pantallas pequeñas usé un <input type="checkbox" id="menu-toggle" class="menu-checkbox"> oculto con su <label for="menu-toggle" class="menu-button"> y la regla .menu-checkbox:checked ~ .nav-list. Para los testimonios en móvil usé desplazamiento horizontal con overflow-x: auto, scroll-snap-type: x mandatory y enlaces ancla (#testimonial-1, #testimonial-2, #testimonial-3), pasando a 3 columnas en escritorio (min-width: 1024px).
    Grid y Flexbox según el acomodo: Usé CSS Grid para las distribuciones en columnas (como .about-grid, .services-grid, .faq-grid y .testimonials-row en escritorio) y Flexbox para alinear elementos en fila o centrar íconos, botones y el pie de página.

Plus realizados

    Plus A (Bootstrap, solo CSS en #pricing): Elegí Bootstrap  cargando únicamente su hoja de estilos CSS desde CDN (sin su JavaScript), con data-bs-theme="dark".



Retos encontrados y cómo los resolviste


    Mantener el estilo del sistema de diseño dentro de la sección con Bootstrap: Lo resolví limitando data-bs-theme="dark" y las variables de Bootstrap exclusivamente al selector #pricing.
    Hacer que el carrusel y el menú funcionen sin JavaScript: Lo resolví combinando #menu-toggle (.menu-checkbox + .menu-button) para el menú y scroll-snap con #testimonial-1, #testimonial-2 y #testimonial-3 para los testimonios.
