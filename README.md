# crisartsbolocenografico
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cris Art's - Bolos Cenográficos</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Montserrat:wght@300;400;500;600&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --gold: #C9A962;
            --gold-light: #E8D5A3;
            --dark: #1A1A1A;
            --white: #FFFFFF;
            --cream: #F9F7F2;
        }

        body {
            font-family: 'Montserrat', sans-serif;
            background-color: var(--cream);
            color: var(--dark);
            line-height: 1.6;
        }

        /* Header */
        header {
            background: linear-gradient(135deg, var(--dark) 0%, #2D2D2D 100%);
            padding: 15px 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 4px 20px rgba(0,0,0,0.15);
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            height: 100px;
            filter: drop-shadow(0 2px 4px rgba(0,0,0,0.3));
            transition: transform 0.3s ease;
        }

        .logo:hover {
            transform: scale(1.05);
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 40px;
        }

        nav a {
            color: var(--gold-light);
            text-decoration: none;
            font-weight: 500;
            font-size: 14px;
            letter-spacing: 1px;
            text-transform: uppercase;
            transition: all 0.3s ease;
            position: relative;
        }

        nav a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--gold);
            transition: width 0.3s ease;
        }

        nav a:hover::after {
            width: 100%;
        }

        /* Hero Section */
        .hero {
            margin-top: 130px;
            background: linear-gradient(rgba(26,26,26,0.7), rgba(26,26,26,0.7)), url('/mnt/kimi/upload/24799.jpg');
            background-size: cover;
            background-position: center;
            height: 90vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: var(--white);
            position: relative;
        }

        .hero-content {
            max-width: 800px;
            padding: 40px;
            animation: fadeInUp 1s ease;
        }

        .hero h1 {
            font-family: 'Playfair Display', serif;
            font-size: 4rem;
            font-weight: 700;
            margin-bottom: 20px;
            color: var(--gold-light);
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .hero p {
            font-size: 1.3rem;
            margin-bottom: 40px;
            font-weight: 300;
            letter-spacing: 2px;
        }

        .btn-whatsapp {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            background: linear-gradient(135deg, #25D366 0%, #128C7E 100%);
            color: var(--white);
            padding: 14px 32px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            font-size: 0.95rem;
            box-shadow: 0 6px 20px rgba(37, 211, 102, 0.3);
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .btn-whatsapp:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(37, 211, 102, 0.4);
        }

        .btn-whatsapp svg {
            width: 20px;
            height: 20px;
        }

        .btn-whatsapp-large {
            display: inline-flex;
            align-items: center;
            gap: 12px;
            background: linear-gradient(135deg, #25D366 0%, #128C7E 100%);
            color: var(--white);
            padding: 18px 40px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            font-size: 1.1rem;
            box-shadow: 0 8px 25px rgba(37, 211, 102, 0.3);
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .btn-whatsapp-large:hover {
            transform: translateY(-3px);
            box-shadow: 0 12px 35px rgba(37, 211, 102, 0.4);
        }

        .btn-whatsapp-large svg {
            width: 24px;
            height: 24px;
        }

        /* Section Styles */
        section {
            padding: 100px 20px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            font-family: 'Playfair Display', serif;
            font-size: 3rem;
            text-align: center;
            margin-bottom: 20px;
            color: var(--dark);
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 80px;
            height: 3px;
            background: var(--gold);
            margin: 20px auto;
        }

        .section-subtitle {
            text-align: center;
            color: #666;
            font-size: 1.1rem;
            margin-bottom: 60px;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }

        /* Story Section - NOVA SEÇÃO */
        .story {
            background: linear-gradient(135deg, var(--white) 0%, var(--cream) 100%);
            position: relative;
            overflow: hidden;
        }

        .story::before {
            content: '';
            position: absolute;
            top: -150px;
            left: -150px;
            width: 400px;
            height: 400px;
            background: var(--gold-light);
            opacity: 0.08;
            border-radius: 50%;
        }

        .story::after {
            content: '';
            position: absolute;
            bottom: -100px;
            right: -100px;
            width: 300px;
            height: 300px;
            background: var(--gold);
            opacity: 0.05;
            border-radius: 50%;
        }

        .story-container {
            display: grid;
            grid-template-columns: 1fr 1.2fr;
            gap: 60px;
            align-items: center;
            position: relative;
            z-index: 1;
        }

        .story-image {
            position: relative;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 30px 80px rgba(0,0,0,0.2);
            transform: rotate(-2deg);
            transition: transform 0.5s ease;
        }

        .story-image:hover {
            transform: rotate(0deg) scale(1.02);
        }

        .story-image img {
            width: 100%;
            height: auto;
            display: block;
        }

        .story-image::before {
            content: '';
            position: absolute;
            top: 20px;
            left: 20px;
            right: -20px;
            bottom: -20px;
            border: 3px solid var(--gold);
            border-radius: 20px;
            z-index: -1;
            opacity: 0.5;
        }

        .story-content h2 {
            font-family: 'Playfair Display', serif;
            font-size: 2.5rem;
            color: var(--gold);
            margin-bottom: 10px;
        }

        .story-content .subtitle {
            color: #888;
            font-size: 1rem;
            letter-spacing: 3px;
            text-transform: uppercase;
            margin-bottom: 30px;
            display: block;
        }

        .story-text {
            background: var(--white);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.08);
            position: relative;
        }

        .story-text::before {
            content: '"';
            position: absolute;
            top: 20px;
            left: 20px;
            font-family: 'Playfair Display', serif;
            font-size: 6rem;
            color: var(--gold);
            opacity: 0.2;
            line-height: 1;
        }

        .story-text p {
            color: #555;
            font-size: 1.05rem;
            line-height: 2;
            margin-bottom: 20px;
            position: relative;
            z-index: 1;
        }

        .story-text p:last-child {
            margin-bottom: 0;
        }

        .story-highlight {
            color: var(--gold);
            font-weight: 600;
        }

        .story-signature {
            margin-top: 30px;
            text-align: right;
        }

        .story-signature .name {
            font-family: 'Playfair Display', serif;
            font-size: 1.8rem;
            color: var(--dark);
            font-style: italic;
        }

        .story-signature .role {
            color: var(--gold);
            font-size: 0.9rem;
            letter-spacing: 2px;
            text-transform: uppercase;
        }

        /* About Section */
        .about {
            background: var(--white);
            position: relative;
            overflow: hidden;
        }

        .about::before {
            content: '';
            position: absolute;
            top: -100px;
            right: -100px;
            width: 300px;
            height: 300px;
            background: var(--gold-light);
            opacity: 0.1;
            border-radius: 50%;
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
        }

        .about-text h3 {
            font-family: 'Playfair Display', serif;
            font-size: 2rem;
            margin-bottom: 20px;
            color: var(--gold);
        }

        .about-text p {
            margin-bottom: 20px;
            font-size: 1.05rem;
            line-height: 1.8;
            color: #555;
        }

        .about-image {
            position: relative;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 20px 60px rgba(0,0,0,0.15);
        }

        .about-image img {
            width: 100%;
            height: auto;
            display: block;
            transition: transform 0.5s ease;
        }

        .about-image:hover img {
            transform: scale(1.05);
        }

        /* Portfolio Grid */
        .portfolio {
            background: var(--cream);
        }

        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .gallery-item {
            position: relative;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 40px rgba(0,0,0,0.1);
            cursor: pointer;
            transition: all 0.4s ease;
            background: var(--white);
        }

        .gallery-item:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 60px rgba(0,0,0,0.2);
        }

        .gallery-item img {
            width: 100%;
            height: 400px;
            object-fit: cover;
            display: block;
            transition: transform 0.5s ease;
        }

        .gallery-item:hover img {
            transform: scale(1.1);
        }

        .gallery-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(to top, rgba(0,0,0,0.8), transparent);
            padding: 30px 20px 20px;
            color: var(--white);
            transform: translateY(100%);
            transition: transform 0.4s ease;
        }

        .gallery-item:hover .gallery-overlay {
            transform: translateY(0);
        }

        .gallery-overlay h4 {
            font-family: 'Playfair Display', serif;
            font-size: 1.3rem;
            margin-bottom: 5px;
        }

        .gallery-overlay p {
            font-size: 0.9rem;
            opacity: 0.9;
        }

        /* Contact Section */
        .contact {
            background: var(--dark);
            color: var(--white);
            position: relative;
        }

        .contact::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: url('/mnt/kimi/upload/16688.jpg') center/cover;
            opacity: 0.05;
        }

        .contact .section-title {
            color: var(--white);
        }

        .contact-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
            position: relative;
            z-index: 1;
        }

        .contact-card {
            background: rgba(255,255,255,0.05);
            padding: 35px 25px;
            border-radius: 20px;
            text-align: center;
            border: 1px solid rgba(201,169,98,0.3);
            transition: all 0.3s ease;
        }

        .contact-card:hover {
            background: rgba(255,255,255,0.1);
            transform: translateY(-5px);
            border-color: var(--gold);
        }

        .contact-icon {
            width: 70px;
            height: 70px;
            background: var(--gold);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 25px;
            font-size: 2rem;
        }

        .contact-card h4 {
            font-family: 'Playfair Display', serif;
            font-size: 1.4rem;
            margin-bottom: 15px;
            color: var(--gold-light);
        }

        .contact-card p {
            color: #ccc;
            line-height: 1.8;
            font-size: 0.95rem;
        }

        .contact-card a {
            color: var(--gold-light);
            text-decoration: none;
            transition: color 0.3s ease;
            display: block;
            margin: 5px 0;
        }

        .contact-card a:hover {
            color: var(--white);
        }

        .phone-numbers {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .phone-numbers a {
            background: rgba(37, 211, 102, 0.2);
            padding: 8px 15px;
            border-radius: 25px;
            border: 1px solid rgba(37, 211, 102, 0.3);
            transition: all 0.3s ease;
        }

        .phone-numbers a:hover {
            background: rgba(37, 211, 102, 0.3);
            transform: scale(1.05);
        }

        .address-label {
            display: inline-block;
            background: var(--gold);
            color: var(--dark);
            padding: 4px 12px;
            border-radius: 15px;
            font-size: 0.75rem;
            font-weight: 600;
            text-transform: uppercase;
            margin-bottom: 10px;
            letter-spacing: 1px;
        }

        /* CTA Section */
        .cta {
            background: linear-gradient(135deg, var(--gold) 0%, var(--gold-light) 100%);
            text-align: center;
            padding: 80px 20px;
        }

        .cta h2 {
            font-family: 'Playfair Display', serif;
            font-size: 2.5rem;
            margin-bottom: 20px;
            color: var(--dark);
        }

        .cta p {
            font-size: 1.2rem;
            margin-bottom: 30px;
            color: var(--dark);
            opacity: 0.9;
        }

        .btn-dark {
            display: inline-flex;
            align-items: center;
            gap: 12px;
            background: var(--dark);
            color: var(--white);
            padding: 18px 40px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            font-size: 1.1rem;
            box-shadow: 0 8px 25px rgba(0,0,0,0.2);
            transition: all 0.3s ease;
        }

        .btn-dark:hover {
            transform: translateY(-3px);
            box-shadow: 0 12px 35px rgba(0,0,0,0.3);
            background: #2D2D2D;
        }

        /* Footer */
        footer {
            background: var(--dark);
            color: #666;
            text-align: center;
            padding: 40px 20px;
            border-top: 1px solid rgba(201,169,98,0.2);
        }

        footer p {
            font-size: 0.9rem;
        }

        footer .heart {
            color: var(--gold);
        }

        /* Animations */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Mobile Menu */
        .menu-toggle {
            display: none;
            background: none;
            border: none;
            color: var(--gold);
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* Responsive */
        @media (max-width: 968px) {
            .story-container {
                grid-template-columns: 1fr;
                gap: 40px;
            }

            .story-image {
                max-width: 500px;
                margin: 0 auto;
                transform: rotate(0deg);
            }

            .story-image::before {
                display: none;
            }

            .story-content h2 {
                font-size: 2rem;
                text-align: center;
            }

            .story-content .subtitle {
                text-align: center;
            }

            .story-signature {
                text-align: center;
            }
        }

        @media (max-width: 768px) {
            .menu-toggle {
                display: block;
            }

            nav ul {
                display: none;
                position: absolute;
                top: 100%;
                left: 0;
                right: 0;
                background: var(--dark);
                flex-direction: column;
                padding: 20px;
                gap: 20px;
            }

            nav ul.active {
                display: flex;
            }

            .logo {
                height: 80px;
            }

            .hero {
                margin-top: 110px;
                height: 70vh;
            }

            .hero h1 {
                font-size: 2.5rem;
            }

            .hero p {
                font-size: 1rem;
            }

            .about-content {
                grid-template-columns: 1fr;
            }

            .section-title {
                font-size: 2rem;
            }

            .gallery {
                grid-template-columns: 1fr;
            }

            .contact-grid {
                grid-template-columns: 1fr;
            }

            .story-text {
                padding: 30px 25px;
            }

            .story-text::before {
                font-size: 4rem;
            }
        }

        /* Lightbox */
        .lightbox {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.95);
            z-index: 2000;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .lightbox.active {
            display: flex;
        }

        .lightbox img {
            max-width: 90%;
            max-height: 90%;
            border-radius: 10px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.5);
        }

        .lightbox-close {
            position: absolute;
            top: 30px;
            right: 40px;
            color: var(--white);
            font-size: 3rem;
            cursor: pointer;
            transition: color 0.3s ease;
        }

        .lightbox-close:hover {
            color: var(--gold);
        }

        .lightbox-nav {
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            color: var(--white);
            font-size: 3rem;
            cursor: pointer;
            padding: 20px;
            transition: color 0.3s ease;
            user-select: none;
        }

        .lightbox-nav:hover {
            color: var(--gold);
        }

        .lightbox-prev {
            left: 20px;
        }

        .lightbox-next {
            right: 20px;
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="nav-container">
            <img src="/mnt/kimi/upload/16688.jpg" alt="Cris Art's Logo" class="logo">
            <button class="menu-toggle" onclick="toggleMenu()">☰</button>
            <nav>
                <ul id="menu">
                    <li><a href="#inicio">Início</a></li>
                    <li><a href="#historia">Minha História</a></li>
                    <li><a href="#sobre">Sobre</a></li>
                    <li><a href="#portfolio">Portfólio</a></li>
                    <li><a href="#contato">Contato</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="inicio">
        <div class="hero-content">
            <h1>Cris Art's</h1>
            <p>Bolos Cenográficos Artesanais para Momentos Inesquecíveis</p>
            <a href="https://wa.me/5515997866400?text=Olá!%20Gostaria%20de%20saber%20mais%20sobre%20os%20bolos%20cenográficos!" class="btn-whatsapp" target="_blank">
                <svg viewBox="0 0 24 24" fill="currentColor">
                    <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
                </svg>
                Fale no WhatsApp
            </a>
        </div>
    </section>

    <!-- Story Section - MINHA HISTÓRIA -->
    <section class="story" id="historia">
        <div class="story-container">
            <div class="story-image">
                <img src="/mnt/kimi/upload/28810.jpg" alt="Cris - Fundadora da Cris Art's">
            </div>
            <div class="story-content">
                <span class="subtitle">Conheça Nossa História</span>
                <h2>Minha Trajetória</h2>
                <div class="story-text">
                    <p>
                        Olá! Meu nome é <span class="story-highlight">Cris</span>, sou a fundadora da <span class="story-highlight">Cris Art's Bolo Cenográfico</span>. Iniciei minha carreira em <span class="story-highlight">2019</span>, logo após me aposentar da área pública.
                    </p>
                    <p>
                        Senti a necessidade de fazer algo que estivesse envolvido com <span class="story-highlight">artesanato</span>. Então, por incentivo de meu esposo, que hoje é meu sócio e grande ajudador, conheci o universo dos bolos de casamento, debutantes e festas.
                    </p>
                    <p>
                        Busquei me especializar em cursos com as <span class="story-highlight">melhores artesãs</span> desse segmento e, disso, nasceu a <span class="story-highlight">Cris Art's Bolo Cenográfico</span>.
                    </p>
                    <div class="story-signature">
                        <div class="name">Cris</div>
                        <div class="role">Fundadora & Artesã</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="sobre">
        <h2 class="section-title">Sobre Nós</h2>
        <p class="section-subtitle">Transformando sonhos em realidade através da arte dos bolos cenográficos</p>
        
        <div class="about-content">
            <div class="about-text">
                <h3>Arte e Dedicação em Cada Detalhe</h3>
                <p>Na Cris Art's, criamos bolos cenográficos exclusivos que transformam qualquer celebração em um momento mágico e inesquecível. Cada peça é desenvolvida com amor, atenção aos detalhes e um compromisso inabalável com a excelência.</p>
                <p>Trabalhamos com os melhores materiais e técnicas artesanais para garantir que seu bolo seja único, elegante e perfeitamente adequado ao seu evento. Seja para casamentos, aniversários, batizados ou qualquer ocasião especial, estamos aqui para tornar seus sonhos realidade.</p>
                <p>Nosso diferencial está na personalização: cada bolo é pensado exclusivamente para você, refletindo sua personalidade e o tema do seu evento. Visite nossa <strong>Loja e Atelier</strong> e conheça nosso trabalho de perto!</p>
            </div>
            <div class="about-image">
                <img src="/mnt/kimi/upload/24805.jpg" alt="Bolo Cenográfico Elegante">
            </div>
        </div>
    </section>

    <!-- Portfolio Section -->
    <section class="portfolio" id="portfolio">
        <h2 class="section-title">Nosso Portfólio</h2>
        <p class="section-subtitle">Conheça algumas das nossas criações mais especiais</p>
        
        <div class="gallery">
            <div class="gallery-item" onclick="openLightbox(0)">
                <img src="/mnt/kimi/upload/24739.jpg" alt="Bolo Azul Royal com Dourado">
                <div class="gallery-overlay">
                    <h4>Elegância Real</h4>
                    <p>Bolo azul royal com detalhes em ouro</p>
                </div>
            </div>
            
            <div class="gallery-item" onclick="openLightbox(1)">
                <img src="/mnt/kimi/upload/24751.jpg" alt="Bolo Branco com Rosas Marsala">
                <div class="gallery-overlay">
                    <h4>Romance Clássico</h4>
                    <p>Branco com rosas marsala e renda</p>
                </div>
            </div>
            
            <div class="gallery-item" onclick="openLightbox(2)">
                <img src="/mnt/kimi/upload/24763.jpg" alt="Bolo Branco com Folha de Ouro">
                <div class="gallery-overlay">
                    <h4>Minimalista Chic</h4>
                    <p>Branco com folha de ouro e rosas</p>
                </div>
            </div>
            
            <div class="gallery-item" onclick="openLightbox(3)">
                <img src="/mnt/kimi/upload/24799.jpg" alt="Bolo Branco com Flores Brancas">
                <div class="gallery-overlay">
                    <h4>Pureza e Sofisticação</h4>
                    <p>Total white com arranjo floral</p>
                </div>
            </div>
            
            <div class="gallery-item" onclick="openLightbox(4)">
                <img src="/mnt/kimi/upload/24796.jpg" alt="Bolo Texturizado Branco">
                <div class="gallery-overlay">
                    <h4>Textura Natural</h4>
                    <p>Acabamento rústico texturizado</p>
                </div>
            </div>
            
            <div class="gallery-item" onclick="openLightbox(5)">
                <img src="/mnt/kimi/upload/24793.jpg" alt="Bolo com Papel Crepom">
                <div class="gallery-overlay">
                    <h4>Arte em Papel</h4>
                    <p>Técnica inovadora com papel crepom</p>
                </div>
            </div>
            
            <div class="gallery-item" onclick="openLightbox(6)">
                <img src="/mnt/kimi/upload/24733.jpg" alt="Bolo Paris">
                <div class="gallery-overlay">
                    <h4>Tema Paris</h4>
                    <p>Romantismo francês em rosa e branco</p>
                </div>
            </div>
            
            <div class="gallery-item" onclick="openLightbox(7)">
                <img src="/mnt/kimi/upload/24745.jpg" alt="Bolo Azul Marinho e Dourado">
                <div class="gallery-overlay">
                    <h4>Luxo Moderno</h4>
                    <p>Azul marinho com dourado e laços</p>
                </div>
            </div>
            
            <div class="gallery-item" onclick="openLightbox(8)">
                <img src="/mnt/kimi/upload/24757.jpg" alt="Bolo Textura Horizontal">
                <div class="gallery-overlay">
                    <h4>Linhas Suaves</h4>
                    <p>Textura horizontal minimalista</p>
                </div>
            </div>
            
            <div class="gallery-item" onclick="openLightbox(9)">
                <img src="/mnt/kimi/upload/24760.jpg" alt="Bolo com Borboletas">
                <div class="gallery-overlay">
                    <h4>Jardim Encantado</h4>
                    <p>Borboletas em tons de lilás</p>
                </div>
            </div>
            
            <div class="gallery-item" onclick="openLightbox(10)">
                <img src="/mnt/kimi/upload/24766.jpg" alt="Bolo Minimalista com Flores">
                <div class="gallery-overlay">
                    <h4>Minimalismo Floral</h4>
                    <p>Linhas limpas com toque natural</p>
                </div>
            </div>
            
            <div class="gallery-item" onclick="openLightbox(11)">
                <img src="/mnt/kimi/upload/24742.jpg" alt="Bolo Azul Tiffany">
                <div class="gallery-overlay">
                    <h4>Azul Tiffany</h4>
                    <p>Elegância atemporal com dourado</p>
                </div>
            </div>
            
            <div class="gallery-item" onclick="openLightbox(12)">
                <img src="/mnt/kimi/upload/24736.jpg" alt="Bolo Azul Claro Texturizado">
                <div class="gallery-overlay">
                    <h4>Céu Azul</h4>
                    <p>Textura orgânica em tons suaves</p>
                </div>
            </div>
            
            <div class="gallery-item" onclick="openLightbox(13)">
                <img src="/mnt/kimi/upload/24802.jpg" alt="Bolo 15 Anos">
                <div class="gallery-overlay">
                    <h4>Debutante Estrelada</h4>
                    <p>Celebração dos 15 anos com glamour</p>
                </div>
            </div>
            
            <div class="gallery-item" onclick="openLightbox(14)">
                <img src="/mnt/kimi/upload/24754.jpg" alt="Bolo Rústico">
                <div class="gallery-overlay">
                    <h4>Charme Rústico</h4>
                    <p>Flores secas e textura natural</p>
                </div>
            </div>
            
            <div class="gallery-item" onclick="openLightbox(15)">
                <img src="/mnt/kimi/upload/24769.jpg" alt="Bolo Ondulado">
                <div class="gallery-overlay">
                    <h4>Ondas do Mar</h4>
                    <p>Design fluido e contemporâneo</p>
                </div>
            </div>
            
            <div class="gallery-item" onclick="openLightbox(16)">
                <img src="/mnt/kimi/upload/24772.jpg" alt="Bolo com Folhas">
                <div class="gallery-overlay">
                    <h4>Folhas Douradas</h4>
                    <p>Elegância orgânica com bordas douradas</p>
                </div>
            </div>
            
            <div class="gallery-item" onclick="openLightbox(17)">
                <img src="/mnt/kimi/upload/24784.jpg" alt="Bolo Rendado">
                <div class="gallery-overlay">
                    <h4>Renda Delicada</h4>
                    <p>Tradicional com renda e pérolas</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contato">
        <h2 class="section-title">Entre em Contato</h2>
        <p class="section-subtitle" style="color: #ccc;">Estamos prontos para criar o bolo dos seus sonhos</p>
        
        <div class="contact-grid">
            <div class="contact-card">
                <div class="contact-icon">📱</div>
                <h4>WhatsApp</h4>
                <p style="margin-bottom: 15px;">Clique para conversar:</p>
                <div class="phone-numbers">
                    <a href="https://wa.me/5515997866400?text=Olá!%20Gostaria%20de%20saber%20mais%20sobre%20os%20bolos%20cenográficos!" target="_blank">
                        (15) 99786-6400
                    </a>
                    <a href="https://wa.me/5515991755183?text=Olá!%20Gostaria%20de%20saber%20mais%20sobre%20os%20bolos%20cenográficos!" target="_blank">
                        (15) 99175-5183
                    </a>
                </div>
            </div>
            
            <div class="contact-card">
                <div class="contact-icon">📍</div>
                <h4>Endereço</h4>
                <span class="address-label">Loja e Atelier</span>
                <p>
                    Rua José Paes da Mota, 448<br>
                    Jardim Tropical<br>
                    Sorocaba - SP
                </p>
            </div>
            
            <div class="contact-card">
                <div class="contact-icon">📧</div>
                <h4>E-mail</h4>
                <p>
                    <a href="mailto:crisartsbolocenografico@gmail.com">
                        crisartsbolocenografico<br>@gmail.com
                    </a>
                </p>
            </div>
            
            <div class="contact-card">
                <div class="contact-icon">⏰</div>
                <h4>Horário</h4>
                <p>
                    Segunda a Sexta<br>
                    9h às 18h<br>
                    Sábado: 9h às 13h
                </p>
            </div>
        </div>
    </section>

    <!-- CTA Section -->
    <section class="cta">
        <h2>Pronta para realizar seu sonho?</h2>
        <p>Entre em contato agora mesmo e solicite seu orçamento personalizado</p>
        <a href="https://wa.me/5515997866400?text=Olá!%20Gostaria%20de%20solicitar%20um%20orçamento%20para%20bolo%20cenográfico!" class="btn-whatsapp-large" target="_blank">
            <svg viewBox="0 0 24 24" fill="currentColor">
                <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
            </svg>
            Falar no WhatsApp Agora
        </a>
    </section>

    <!-- Footer -->
    <footer>
        <p>© 2024 Cris Art's - Bolos Cenográficos. Todos os direitos reservados.</p>
        <p style="margin-top: 10px;">Feito com <span class="heart">♥</span> muito amor e carinho</p>
    </footer>

    <!-- Lightbox -->
    <div class="lightbox" id="lightbox" onclick="closeLightbox(event)">
        <span class="lightbox-close" onclick="closeLightbox()">&times;</span>
        <span class="lightbox-nav lightbox-prev" onclick="changeImage(-1, event)">&#10094;</span>
        <img id="lightbox-img" src="" alt="">
        <span class="lightbox-nav lightbox-next" onclick="changeImage(1, event)">&#10095;</span>
    </div>

    <script>
        // Menu Toggle
        function toggleMenu() {
            document.getElementById('menu').classList.toggle('active');
        }

        // Smooth Scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                    document.getElementById('menu').classList.remove('active');
                }
            });
        });

        // Lightbox
        const images = [
            '/mnt/kimi/upload/24739.jpg',
            '/mnt/kimi/upload/24751.jpg',
            '/mnt/kimi/upload/24763.jpg',
            '/mnt/kimi/upload/24799.jpg',
            '/mnt/kimi/upload/24796.jpg',
            '/mnt/kimi/upload/24793.jpg',
            '/mnt/kimi/upload/24733.jpg',
            '/mnt/kimi/upload/24745.jpg',
            '/mnt/kimi/upload/24757.jpg',
            '/mnt/kimi/upload/24760.jpg',
            '/mnt/kimi/upload/24766.jpg',
            '/mnt/kimi/upload/24742.jpg',
            '/mnt/kimi/upload/24736.jpg',
            '/mnt/kimi/upload/24802.jpg',
            '/mnt/kimi/upload/24754.jpg',
            '/mnt/kimi/upload/24769.jpg',
            '/mnt/kimi/upload/24772.jpg',
            '/mnt/kimi/upload/24784.jpg'
        ];

        let currentImageIndex = 0;

        function openLightbox(index) {
            currentImageIndex = index;
            document.getElementById('lightbox-img').src = images[index];
            document.getElementById('lightbox').classList.add('active');
            document.body.style.overflow = 'hidden';
        }

        function closeLightbox(event) {
            if (!event || event.target.id === 'lightbox' || event.target.className === 'lightbox-close') {
                document.getElementById('lightbox').classList.remove('active');
                document.body.style.overflow = 'auto';
            }
        }

        function changeImage(direction, event) {
            event.stopPropagation();
            currentImageIndex += direction;
            if (currentImageIndex < 0) currentImageIndex = images.length - 1;
            if (currentImageIndex >= images.length) currentImageIndex = 0;
            document.getElementById('lightbox-img').src = images[currentImageIndex];
        }

        // Keyboard navigation
        document.addEventListener('keydown', function(e) {
            if (document.getElementById('lightbox').classList.contains('active')) {
                if (e.key === 'Escape') closeLightbox();
                if (e.key === 'ArrowLeft') changeImage(-1, {stopPropagation: () => {}});
                if (e.key === 'ArrowRight') changeImage(1, {stopPropagation: () => {}});
            }
        });

        // Header scroll effect
        window.addEventListener('scroll', function() {
            const header = document.querySelector('header');
            if (window.scrollY > 100) {
                header.style.background = 'rgba(26,26,26,0.95)';
                header.style.backdropFilter = 'blur(10px)';
            } else {
                header.style.background = 'linear-gradient(135deg, var(--dark) 0%, #2D2D2D 100%)';
                header.style.backdropFilter = 'none';
            }
        });
    </script>
</body>
</html>
