/* RESETEO BÁSICO Y FUENTES */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
}

body {
    color: #333;
    line-height: 1.6;
    background-color: #ffffff;
    overflow-x: hidden;
}

.container {
    max-width: 1100px;
    margin: 0 auto;
    padding: 0 20px;
}

.section {
    padding: 30px 0;
    background-color: #ffffff;
}

.bg-light {
    background-color: rgba(164, 164, 164, 0.33);
}

.bg-contacto {
    background-color: rgba(255, 255, 255, 0.33); /* Tu color para Contacto */
}

.text-center {
    text-align: center;
}

/* ENCABEZADOS DE SECCIÓN */
.section-title {
    text-align: center;
    margin-bottom: 40px;
}

.section-title h2 {
    font-size: 2rem;
    color: #1a365d;
    text-transform: uppercase;
    letter-spacing: 3px;
}

/* 1. Definición de la animación de la barra */
@keyframes barWidth {
    0% {
        width: 1px;
    }
    20% {
        width: 300px; /* Crece despacio hasta el 20% */
    }
    80% {
        width: 300px; /* Se queda fija y visible durante el 60% del tiempo */
    }
    100% {
        width: 1px; /* Se reduce al final */
    }
}

.section-title hr {
    height: 5px;
    background: linear-gradient(90deg, #c59b27, #f3d06c); /* Detalle dorado/elegante */
    border: none;
    margin: 5px auto 0;
    animation: barWidth 11s ease-in-out infinite;
}

/* MENÚ DE NAVEGACIÓN */
.header {
    background-color: #1a365d; /* Azul institucional */
    opacity: 0.93;
    position: sticky;
    top: 0;
    z-index: 1000;
    box-shadow: 0 20px 10px rgba(0, 0, 0, 0.2);
}

.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px 20px;
}

.logo a {
    color: #ffffff;
    font-size: 1.4rem;
    font-weight: bold;
    text-decoration: none;
}

.logo a span {
    color: #c59b27;
}

.nav-menu {
    display: flex;
    list-style: none;
    align-items: center; /* Centra verticalmente los enlaces y el botón */
    gap: 5px; /* Espacio prudente entre los ítems del menú */
}

.nav-menu li a {
    color: #ffffff;
    text-decoration: none;
    padding: 10px 15px;
    transition: background 0.3s;
    font-size: 0.95rem;
}

.nav-menu li a:hover {
    background-color: #2b4c7e;
    border-radius: 4px;
}

/* HERO / BANNER PRINCIPAL */
.hero {
    background:
        linear-gradient(rgba(40, 34, 37, 0.9), rgba(40, 34, 37, 0.9)),
        url("imagenes/fachadanotaria1.jpeg") center center / 100% no-repeat;
    height: 115vh;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    color: #ffffff;
    padding: 0 20px;
}

.hero-content h1 {
    font-size: 2.6rem;
    margin-bottom: 15px;
}

.hero-content p {
    font-size: 1.2rem;
    margin-bottom: 25px;
    max-width: 700px;
    margin-left: auto;
    margin-right: auto;
}

/* BOTONES */
.btn {
    display: inline-block;
    align-items: center;
    justify-content: center;
    padding: 12px 25px;
    text-decoration: none;
    font-weight: bold;
    transition: 0.3s;
    border: none;
    cursor: pointer;
}

/* --- BOTÓN INSTITUCIONAL DE ALTA GAMA (ESTILO METÁLICO DORADO) --- */
/* --- BOTÓN DE CITA CON MÁXIMA LEGIBILIDAD Y CONTRASTE --- */
.btn-cita {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
    padding: 13px 26px;
    background: linear-gradient(135deg, #b8860b 0%, #d4af37 50%, #f3e5ab 100%);
    color: #ffffff;
    border: 1px solid rgba(255, 255, 255, 0.4);
    border-radius: 8px;
    font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
    font-weight: 700;
    font-size: 0.95rem;
    letter-spacing: 0.5px;
    text-decoration: none;
    cursor: pointer;
    margin-left: 10px;
    position: relative;
    overflow: hidden;
    box-shadow:
        0 4px 15px rgba(184, 134, 11, 0.25),
        inset 0 1px 1px rgba(255, 255, 255, 0.6);
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    text-shadow:
        0 1px 2px rgba(0, 0, 0, 0.75),
        0 0 1px rgba(0, 0, 0, 0.8),
        0 -1px 1px rgba(0, 0, 0, 0.5);
}

/* Efecto de brillo que cruza al pasar el cursor */
.btn-cita::before {
    content: "";
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.25), transparent);
    transition: 0.5s;
}

/* Ícono de WhatsApp con sombra profunda y nítida */
.btn-cita i {
    font-size: 1.15rem;
    filter: drop-shadow(0 1px 2px rgba(0, 0, 0, 0.75));
}

/* EFECTO HOVER ESTABLE Y BRILLANTE */
.btn-cita:hover {
    background: linear-gradient(135deg, #d4af37 0%, #f3e5ab 50%, #b8860b 100%);
    box-shadow:
        0 6px 22px rgba(212, 175, 55, 0.45),
        inset 0 1px 2px rgba(255, 255, 255, 0.8);
    transform: none; /* Cero vibración */
}

.btn-cita:hover::before {
    left: 100%;
}

.btn-primary {
    background-color: #c59b27;
    color: #ffffff;
}

.btn-primary:hover {
    background-color: #a37f1e;
}

.btn-secondary {
    background-color: transparent;
    color: #ffffff;
    border: 2px solid #ffffff;
    margin-left: 10px;
}

.btn-secondary:hover {
    background-color: #ffffff;
    color: #1a365d;
}

/* NOSOTROS */
.about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
    align-items: center;
}

.about-text h3 {
    color: #1a365d;
    margin-bottom: 4px;
}

.about-text ul {
    list-style: none;
    margin-top: 15px;
}

.about-text ul li {
    margin-bottom: 8px;
}

.about-text ul li i {
    color: #c59b27;
    margin-right: 8px;
}

/* 1. MARCO CONTENEDOR (Fijo) */
.about-image {
    width: 100%;
    height: 550px;
    overflow: hidden; /* Recorta y oculta las fotos que están fuera de vista */
    border-radius: 18px; /* Redondea las esquinas de la ventana fija */
    position: relative;
}

/* 2. RIELE INTERNO (Contiene las 4 fotos alineadas) */
.slider-track {
    display: flex; /* Coloca las 4 fotos una al lado de la otra horizontalmente */
    width: 400%; /* 100% por cada una de las 4 imágenes (4 x 100% = 400%) */
    height: 100%;
    animation: carruselDesplazamiento 16s ease-in-out infinite;
}

/* 3. ESTILO DE CADA IMAGEN */
.slider-track img {
    flex: 0 0 25%;
    width: 25%;
    height: 100%;
    object-fit: cover;
    display: block;
}

.about-grid > div {
    min-width: 0;
}

/* 4. ANIMACIÓN DE DESPLAZAMIENTO PAUSADO */
@keyframes carruselDesplazamiento {
    /* Muestra la Foto 1 */
    0%,
    20% {
        transform: translateX(0%);
    }
    /* Transición y pausa en la Foto 2 */
    28%,
    48% {
        transform: translateX(-25%);
    }
    /* Transición y pausa en la Foto 3 */
    56%,
    76% {
        transform: translateX(-50%);
    }
    /* Transición y pausa en la Foto 4 (copia de la Foto 1) */
    84%,
    96% {
        transform: translateX(-75%);
    }
    /* Reinicio instantáneo e imperceptible a la Foto 1 real */
    100% {
        transform: translateX(0%);
    }
}

.about-image:hover img {
    transform: scale(1.15); /* Se amplía un 15% */
}

/* SERVICIOS */
.services-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 25px;
}

.card {
    background: #ffffff;
    padding: 20px;
    border-radius: 16px;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
    text-align: center;
    transition: transform 0.3s;
}

.card:hover {
    transform: translateY(-7px);
}

.card-icon {
    font-size: 2.5rem;
    color: #1a365d;
    margin-bottom: 15px;
}

.card h3 {
    margin-bottom: 10px;
    color: #1a365d;
}

.search-form input {
    padding: 12px;
    width: 300px;
    border: 1px solid #ccc;
    border-radius: 4px;
}

/* CONTACTO */
.contact-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 40px;
    align-items: start;
}

.contact-grid > div {
    min-width: 0;
    width: 100%;
}

.contact-info p {
    margin-bottom: 15px;
}

.contact-info i {
    color: #1a365d;
    width: 20px;
}

.contact-form form input,
.contact-form form textarea {
    width: 100%;
    padding: 10px;
    margin-bottom: 15px;
    border: 1px solid #ccc;
    border-radius: 22px;
}

/* FOOTER */
.footer {
    background-color: #0f223d;
    color: #ffffff;
    text-align: center;
    padding: 20px 0;
    font-size: 0.9rem;
}

/* ADAPTABILIDAD PARA MÓVILES */
@media (max-width: 768px) {
    .navbar {
        flex-direction: row;
        justify-content: space-between;
        align-items: center;
        padding: 10px 10px;
        gap: 6px;
        width: 100%;
    }

    .logo {
        flex-shrink: 0;
    }

    .logo a {
        font-size: 0.85rem;
        white-space: nowrap;
    }

    .navbar nav {
        flex: 1 1 auto;
        min-width: 0;
        overflow: hidden;
    }

    .nav-menu {
        display: flex;
        flex-direction: row;
        flex-wrap: nowrap;
        align-items: center;
        justify-content: flex-end;
        gap: 4px;
        overflow-x: auto;
        width: 100%;
        scrollbar-width: none;
    }

    .nav-menu::-webkit-scrollbar {
        display: none;
    }

    .nav-menu li {
        flex-shrink: 0;
    }

    .nav-menu li a {
        padding: 5px 6px;
        font-size: 0.75rem;
        white-space: nowrap;
    }

    .nav-item-btn,
    .btn-cita {
        margin-left: 0 !important;
        padding: 6px 8px;
        font-size: 0.72rem;
        gap: 4px;
        white-space: nowrap;
        flex-shrink: 0;
    }

    .btn-cita i {
        font-size: 0.8rem;
    }

    .container {
        padding: 0 16px;
    }

    .about-grid,
    .contact-grid {
        grid-template-columns: 1fr;
        gap: 25px;
    }

    .search-form {
        flex-direction: column;
    }

    .search-form input {
        width: 100%;
    }
}

/* Efecto de aparición de toda la página */
.contenido-desvanecido {
    opacity: 0;
    transform: translateY(30px);
    animation: aparecerContenido 1s ease-out forwards;
}

@keyframes aparecerContenido {
    from {
        opacity: 0%;
        transform: translateY(30px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* --- ESTILOS PARA REDES SOCIALES --- */
.social-links {
    text-align: center;
}

.social-links p {
    margin-bottom: 8px;
    color: #1a365d;
}

.social-icons {
    display: flex;
    justify-content: flex-start;
    gap: 8px; /* Espacio entre los íconos */
    margin-top: 12px;
}

.social-icon i {
    color: #ffffff !important; /* forzar color blanco a los íconos dentro */
}

.social-icon {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 58px;
    height: 58px;
    border-radius: 30%; /* Los vuelve circulares */
    color: #ffffff;
    font-size: 1.8em;
    text-decoration: none;
    transition:
        transform 0.3s ease,
        background-color 0.3s ease;
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.15);
}

/* Color y efecto para Facebook */
.social-icon.facebook {
    background-color: #3b5998;
}

.social-icon.facebook:hover {
    background-color: #2d4373;
    transform: translateY(-3px);
}

/* Color y efecto para WhatsApp */
.social-icon.whatsapp {
    background-color: #25d366;
}

.social-icon.whatsapp:hover {
    background-color: #1ebe5d;
    transform: translateY(-3px);
}

/* Color y efecto para Instagram */
.social-icon.instagram {
    background: linear-gradient(45deg, #f09433 0%, #e6683c 25%, #dc2743 50%, #cc2366 75%, #bc1888 100%);
}

.social-icon.instagram:hover {
    background: linear-gradient(45deg, #d47e22 0%, #c85329 25%, #be1b35 50%, #b01a53 75%, #9e1270 100%);
    transform: translateY(-3px);
}

/* Color y efecto para TikTok */
.social-icon.tiktok {
    background-color: #000000;
}

.social-icon.tiktok:hover {
    background-color: #333333;
    transform: translateY(-3px);
}

/* --- EFECTO DE REVELADO AL HACER SCROLL --- */
.reveal {
    opacity: 0;
    transform: translateY(40px);
    transition:
        opacity 0.8s ease-out,
        transform 0.8s ease-out;
    will-change: opacity, transform;
}

.reveal.active {
    opacity: 1;
    transform: translateY(0);
}

/* --- RECUPERAR EFECTO HOVER EN LAS TARJETAS --- */
.card {
    transition:
        transform 0.3s ease,
        box-shadow 0.3s ease;
}

.card:hover {
    transform: translateY(-7px);
    box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
}

/* --- EFECTO DE LÍNEA DESLIZANTE EN LAS TARJETAS --- */
.card {
    position: relative;
    overflow: hidden;
}

.card::after {
    content: "";
    position: absolute;
    bottom: 0;
    left: 0;
    width: 0%;
    height: 6px;
    background: linear-gradient(90deg, #c59b27, #f3d06c);
    transition: width 0.4s ease-in-out;
}

.card:hover::after {
    width: 100%;
}

/* --- ESTILOS PARA EL BOTÓN DE REQUISITOS EN LAS TARJETAS --- */
.card .btn-requisitos {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    margin-top: 15px;
    padding: 10px 16px;
    background-color: #f8f9fa;
    color: #c59b27;
    border: 1px solid #c59b27;
    border-radius: 6px;
    font-size: 14px;
    font-weight: 600;
    text-decoration: none;
    transition: all 0.3s ease;
    width: 100%;
}

.card .btn-requisitos:hover {
    background: linear-gradient(90deg, #c59b27, #f3d06c);
    color: #ffffff;
    box-shadow: 0 4px 10px rgba(197, 155, 39, 0.3);
    transform: translateY(-2px);
}

/* ==========================================================================
   GALERÍA HEXAGONAL DE ALTA GAMA (PANAL ENCASTRADO CON MARCO DORADO)
   ========================================================================== */

.honeycomb-grid {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 30px 10px 50px;
}

.honeycomb-row {
    display: flex;
    justify-content: center;
    gap: 14px;
}

.honeycomb-row.row-offset {
    margin-top: -52px;
}

.hex-wrapper {
    width: 240px;
    height: 276px;
    filter: drop-shadow(0 12px 18px rgba(15, 34, 61, 0.18));
    transition: filter 0.35s ease;
    cursor: pointer;
}

.hex-border {
    width: 100%;
    height: 100%;
    padding: 5px;
    background: linear-gradient(135deg, #b8860b 0%, #f3d06c 50%, #c59b27 100%);
    clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
    transition: background 0.4s ease;
}

.hex-inner {
    width: 100%;
    height: 100%;
    position: relative;
    overflow: hidden;
    background-color: #1a365d;
    clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
}

.hex-inner img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
    filter: brightness(0.92);
    transition:
        transform 0.6s cubic-bezier(0.25, 0.46, 0.45, 0.94),
        filter 0.4s ease;
}

.hex-caption {
    position: absolute;
    inset: 0;
    background: linear-gradient(
        to top,
        rgba(15, 34, 61, 0.92) 0%,
        rgba(15, 34, 61, 0.35) 45%,
        transparent 75%
    );
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
    align-items: center;
    padding-bottom: 34px;
    text-align: center;
}

.hex-tag {
    font-size: 0.7rem;
    text-transform: uppercase;
    letter-spacing: 2px;
    color: #f3d06c;
    font-weight: 700;
    margin-bottom: 3px;
    text-shadow: 0 1px 3px rgba(0, 0, 0, 0.8);
}

.hex-caption h4 {
    color: #ffffff;
    font-size: 1rem;
    font-weight: 600;
    letter-spacing: 0.5px;
    padding: 0 18px;
    text-shadow: 0 2px 4px rgba(0, 0, 0, 0.9);
    transition: color 0.3s ease;
}

.hex-wrapper:hover {
    filter: drop-shadow(0 14px 24px rgba(197, 155, 39, 0.4));
}

.hex-wrapper:hover .hex-border {
    background: linear-gradient(135deg, #f3d06c 0%, #ffffff 50%, #b8860b 100%);
}

.hex-wrapper:hover .hex-inner img {
    transform: scale(1.1);
    filter: brightness(1.05);
}

@media (max-width: 820px) {
    .honeycomb-row {
        flex-wrap: wrap;
        gap: 18px;
    }

    .honeycomb-row.row-offset {
        margin-top: 18px;
    }

    .hex-wrapper {
        width: 210px;
        height: 242px;
    }
}

/* --- LIBRO DE RECLAMACIONES VIRTUAL --- */
.reclamaciones-container {
    margin-top: 25px; /* Espacio prudente debajo de las redes sociales */
    display: flex;
    justify-content: flex-start; /* Alineado a la izquierda en escritorio */
    width: 100%;
}

.reclamaciones-link {
    display: inline-block;
    max-width: 320px; /* Tamaño del banner en pantalla */
    width: 100%;
    text-decoration: none;
    border-radius: 12px;
    overflow: hidden;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.reclamaciones-img {
    display: block;
    width: 100%;
    height: auto;
    border-radius: 12px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15); /* Sombra elegante */
}

/* Efecto visual al pasar el cursor */
.reclamaciones-link:hover {
    transform: translateY(-4px); /* Se eleva sutilmente */
    box-shadow: 0 8px 20px rgba(197, 155, 39, 0.25); /* Resplandor dorado/azul suave */
}

/* Adaptación para pantallas pequeñas (móviles) */
@media (max-width: 768px) {
    .reclamaciones-container {
        justify-content: center; /* Centrado en móviles para mejor balance */
        margin-top: 20px;
    }
    
    .reclamaciones-link {
        max-width: 280px; /* Ligeramente más compacto en celulares */
    }
}

/* ==========================================================================
   ADORNO TEMPORAL NAVIDEÑO - ARBOLITO GIRATORIO EN SU EJE (LADO IZQUIERDO)
   ========================================================================== */
.arbol-navidad-widget {
    position: fixed;
    left: 18px;
    top: 52%;
    transform: translateY(-50%);
    z-index: 900;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 6px;
    padding: 12px 10px;
    border-radius: 18px;
    background: radial-gradient(circle at center, rgba(26, 54, 93, 0.88) 0%, rgba(15, 34, 61, 0.95) 100%);
    border: 1px solid rgba(197, 155, 39, 0.55);
    box-shadow:
        0 12px 28px rgba(15, 34, 61, 0.28),
        0 0 18px rgba(197, 155, 39, 0.18);
    backdrop-filter: blur(4px);
    pointer-events: none; /* No bloquea clics en la página */
}

.arbol-escena {
    width: 150px;
    height: 195px;
    display: flex;
    align-items: center;
    justify-content: center;
}

#arbolNavidadCanvas {
    width: 100%;
    height: 100%;
    display: block;
}

.arbol-navidad-texto {
    font-size: 0.72rem;
    font-weight: 700;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: #f3d06c;
    text-shadow: 0 1px 3px rgba(0, 0, 0, 0.75);
}

/* Ocultar en pantallas pequeñas para no tapar el contenido móvil */
@media (max-width: 1100px) {
    .arbol-navidad-widget {
        display: none;
    }
}
