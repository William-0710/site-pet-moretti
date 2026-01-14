# Site Pet Moretti 🐾

Site institucional desenvolvido para a Pet Moretti, com foco em apresentação dos serviços, informações de contato e presença digital da marca.

## 🌐 Site no ar
https://www.petmoretti.com

## 🛠️ Tecnologias utilizadas
- HTML5
- CSS3
- JavaScript

## 📌 Funcionalidades
- Página institucional
- Apresentação de serviços
- Informações de contato
- Layout responsivo

## 📷 Observação
Projeto front-end estático, sem backend, desenvolvido para publicação direta em hospedagem web.

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    
    <!-- 
    INSTRUÇÕES DE USO E CUSTOMIZAÇÃO:
    -----------------------------------

    Bem-vindo ao template da Pet Moretti! Este é um site completo em um único arquivo HTML.
    Para personalizar, siga os passos abaixo:

    1.  **CORES DO SITE:**
        - As cores principais estão definidas na seção <style> abaixo, dentro de `:root`.
        - Para alterar a paleta, simplesmente mude os valores hexadecimais das variáveis:
          `--cor-principal`, `--cor-destaque`, `--cor-texto`, etc.

    2.  **IMAGENS:**
        - As imagens foram linkadas para a pasta 'assets/'. Certifique-se de que a pasta 'assets' está no mesmo diretório que este arquivo HTML.

    3.  **TEXTOS:**
        - Todos os textos (títulos, parágrafos, depoimentos) podem ser editados diretamente no HTML.
        - Procure pelas seções (ex: id="sobre-nos") e altere o conteúdo.

    4.  **INFORMAÇÕES DE CONTATO (RODAPÉ):**
        - No `<footer>`, atualize o endereço, telefone, link do WhatsApp, e-mail e horários.

    5.  **MAPA DO GOOGLE:**
        - Procure pelo comentário "INSERIR IFRAME DO GOOGLE MAPS AQUI".
        - Vá ao Google Maps, pesquise seu endereço, clique em "Compartilhar", depois "Incorporar um mapa".
        - Copie o código HTML (começa com `<iframe>`) e cole no local indicado.

    6.  **CHATBOT (INTEGRAÇÃO COM BACKEND):**
        - O chatbot atual é uma SIMULAÇÃO. No código JavaScript, procure pela função `enviarAgendamentoParaAPI`
          para ver um exemplo de como enviar os dados para um backend real.

    7.  **DEPLOY (PUBLICAR O SITE):**
        - Por ser um único arquivo HTML, você pode simplesmente arrastá-lo para um serviço de hospedagem
          de sites estáticos como Netlify, Vercel, ou GitHub Pages.
    -->
    
    <!-- SEO e Metadados -->
    <title>Pet Moretti — Centro Estético Animal</title>
    <meta name="description" content="Cuidado, carinho e estética para seu pet. Oferecemos tosa, consultas veterinárias, vacinas, exames e microchipagem em um ambiente pensado para o bem-estar do seu melhor amigo.">
    <meta name="keywords" content="pet shop, centro estético animal, tosa, veterinário, vacina, microchip, cuidado pet">
    <meta property="og:title" content="Pet Moretti — Centro Estético Animal">
    <meta property="og:description" content="O melhor para o seu pet está aqui. Agende um horário!">
    <meta property="og:image" content="assets/logo_pet_moretti.png">
    <meta property="og:type" content="website">

    <!-- Favicon -->
    <link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>🐾</text></svg>">
    
    <!-- Fontes do Google -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">

    <style>
        /* ------------------- */
        /* VARIÁVEIS DE ESTILO */
        /* ------------------- */
        :root {
            --cor-principal: #6A0DAD; /* Roxo elegante */
            --cor-principal-hover: #520a86;
            --cor-destaque: #00BF63; /* Verde para ações */
            --cor-destaque-hover: #009950;
            --cor-fundo: #F8F7FA;
            --cor-branco: #FFFFFF;
            --cor-texto: #4A4A4A;
            --cor-texto-claro: #888;
            --sombra-padrao: 0 4px 15px rgba(0, 0, 0, 0.1);
            --borda-radius: 12px;
            --transicao-rapida: all 0.3s ease;
        }

        /* ------------------- */
        /* RESET E GLOBAIS     */
        /* ------------------- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
            font-size: 16px;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background-color: var(--cor-fundo);
            color: var(--cor-texto);
            line-height: 1.6;
            overflow-x: hidden;
        }
        
        body.modal-open {
            overflow: hidden;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        h1, h2, h3 {
            color: var(--cor-principal);
            font-weight: 700;
        }

        h1 { font-size: 3rem; margin-bottom: 1rem; }
        h2 { font-size: 2.2rem; margin-bottom: 2.5rem; text-align: center; }
        h3 { font-size: 1.5rem; }

        section {
            padding: 80px 0;
        }

        .btn {
            display: inline-block;
            padding: 12px 28px;
            border-radius: var(--borda-radius);
            font-weight: 600;
            text-decoration: none;
            transition: var(--transicao-rapida);
            cursor: pointer;
            border: none;
            font-size: 1rem;
        }

        .btn-principal {
            background-color: var(--cor-principal);
            color: var(--cor-branco);
        }

        .btn-principal:hover {
            background-color: var(--cor-principal-hover);
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(106, 13, 173, 0.3);
        }
        
        .btn-destaque {
            background-color: var(--cor-destaque);
            color: var(--cor-branco);
        }

        .btn-destaque:hover {
            background-color: var(--cor-destaque-hover);
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(0, 191, 99, 0.3);
        }
        
        /* ------------------- */
        /* HEADER              */
        /* ------------------- */
        header {
            background-color: var(--cor-branco);
            box-shadow: var(--sombra-padrao);
            padding: 15px 0;
            position: sticky;
            top: 0;
            width: 100%;
            z-index: 1000;
        }

        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--cor-principal);
            text-decoration: none;
            display: flex;
            align-items: center;
        }
        
        .logo img {
            height: 50px; /* Ajusta a altura da logo */
            margin-right: 10px;
        }

        nav ul {
            display: flex;
            list-style: none;
            align-items: center;
        }

        nav ul li {
            margin: 0 15px;
        }

        nav ul li a {
            text-decoration: none;
            color: var(--cor-texto);
            font-weight: 600;
            position: relative;
            padding-bottom: 5px;
        }

        nav ul li a::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 0;
            height: 2px;
            background-color: var(--cor-principal);
            transition: var(--transicao-rapida);
        }

        nav ul li a:hover::after {
            width: 100%;
        }

        .menu-toggle {
            display: none;
            flex-direction: column;
            cursor: pointer;
        }
        
        .menu-toggle .bar {
            width: 25px;
            height: 3px;
            background-color: var(--cor-principal);
            margin: 4px 0;
            transition: var(--transicao-rapida);
        }


        /* ------------------- */
        /* HERO SECTION        */
        /* ------------------- */
        #home {
            background: linear-gradient(rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.2)), url('https://images.unsplash.com/photo-1552053831-71594a27632d?q=80&w=1924&auto=format&fit=crop') no-repeat center center/cover;
            min-height: 90vh;
            display: flex;
            align-items: center;
            padding-top: 0;
        }

        .hero-content {
            max-width: 600px;
            text-align: left;
        }
        
        .hero-content h1 {
             line-height: 1.2;
             color: var(--cor-branco);
             text-shadow: 2px 2px 8px rgba(0,0,0,0.7);
        }

        .hero-content p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            color: var(--cor-branco);
            text-shadow: 1px 1px 6px rgba(0,0,0,0.7);
        }
        
        /* ------------------- */
        /* SEÇÃO SERVIÇOS      */
        /* ------------------- */
        .servicos-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
            margin: 0 auto;
        }

        .servico-card {
            background-color: var(--cor-branco);
            padding: 30px;
            border-radius: var(--borda-radius);
            box-shadow: var(--sombra-padrao);
            text-align: center;
            transition: var(--transicao-rapida);
        }
        
        .servico-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 8px 25px rgba(0,0,0,0.15);
        }
        
        .servico-card .icon {
            font-size: 3.5rem;
            color: var(--cor-principal);
            margin-bottom: 1rem;
        }

        .servico-card h3 {
            margin-bottom: 1rem;
        }
        
        .servico-card p {
            color: var(--cor-texto-claro);
            margin-bottom: 1.5rem;
            min-height: 90px;
        }


        /* ------------------- */
        /* GALERIA             */
        /* ------------------- */
        #galeria {
            background-color: var(--cor-branco);
        }
        
        .galeria-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 15px;
        }
        
        .galeria-item {
            overflow: hidden;
            border-radius: var(--borda-radius);
            cursor: pointer;
            position: relative;
            aspect-ratio: 1 / 1;
        }
        
        .galeria-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
            transition: transform 0.4s ease;
        }
        
        .galeria-item:hover img {
            transform: scale(1.1);
        }
        
        .galeria-item::after {
            content: '🔍';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%) scale(0);
            color: white;
            font-size: 2rem;
            background: rgba(106, 13, 173, 0.7);
            width: 100%;
            height: 100%;
            display: flex;
            justify-content: center;
            align-items: center;
            transition: var(--transicao-rapida);
            opacity: 0;
        }
        
        .galeria-item:hover::after {
            opacity: 1;
            transform: translate(-50%, -50%) scale(1);
        }
        
        /* Lightbox */
        .lightbox {
            display: none;
            position: fixed;
            z-index: 2000;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.85);
            justify-content: center;
            align-items: center;
        }
        
        .lightbox-content {
            max-width: 90%;
            max-height: 85%;
            border-radius: var(--borda-radius);
            animation: zoomIn 0.3s ease;
        }
        
        .lightbox-close {
            position: absolute;
            top: 25px;
            right: 35px;
            color: var(--cor-branco);
            font-size: 40px;
            font-weight: bold;
            cursor: pointer;
        }
        
        @keyframes zoomIn {
            from { transform: scale(0.8); opacity: 0; }
            to { transform: scale(1); opacity: 1; }
        }

        /* ------------------- */
        /* SOBRE NÓS           */
        /* ------------------- */
        .sobre-container {
            display: flex;
            align-items: center;
            gap: 50px;
        }

        .sobre-texto {
            flex: 1;
        }
        
        .sobre-texto h2 {
            text-align: left;
            margin-bottom: 1.5rem;
        }
        
        .sobre-texto p {
            margin-bottom: 1rem;
        }

        .sobre-imagem {
            flex: 1;
            max-width: 500px;
        }
        
        .sobre-imagem img {
            width: 100%;
            border-radius: var(--borda-radius);
            box-shadow: var(--sombra-padrao);
        }

        /* ------------------- */
        /* DEPOIMENTOS         */
        /* ------------------- */
        #depoimentos {
            background: linear-gradient(rgba(255, 255, 255, 0.8), rgba(255, 255, 255, 0.8)), url('https://www.toptal.com/designers/subtlepatterns/uploads/paws.png');
        }
        
        .depoimentos-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .depoimento-card {
            background-color: var(--cor-branco);
            padding: 30px;
            border-radius: var(--borda-radius);
            box-shadow: var(--sombra-padrao);
            border-top: 5px solid var(--cor-principal);
        }
        
        .depoimento-card .estrelas {
            color: #FFD700; /* Dourado */
            margin-bottom: 1rem;
        }
        
        .depoimento-card p.texto {
            font-style: italic;
            margin-bottom: 1rem;
        }
        
        .depoimento-card p.autor {
            font-weight: 600;
            color: var(--cor-principal);
        }
        
        /* ------------------- */
        /* DICAS               */
        /* ------------------- */
        #dicas {
            background-color: var(--cor-branco);
        }
        
        .dicas-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }
        
        .dica-card {
            border: 1px solid #eee;
            border-radius: var(--borda-radius);
            overflow: hidden;
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
            transition: var(--transicao-rapida);
            display: flex;
            flex-direction: column;
        }
        
        .dica-card:hover {
            box-shadow: var(--sombra-padrao);
            transform: translateY(-5px);
        }
        
        .dica-card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }
        
        .dica-card-content {
            padding: 20px;
            flex-grow: 1;
            display: flex;
            flex-direction: column;
        }
        
        .dica-card-content h3 {
            margin-bottom: 10px;
            font-size: 1.2rem;
        }
        
        .dica-card-content p {
            flex-grow: 1;
        }
        
        .dica-card-content .ler-mais-btn {
            color: var(--cor-destaque);
            text-decoration: none;
            font-weight: 600;
            background: none;
            border: none;
            padding: 0;
            cursor: pointer;
            text-align: left;
            margin-top: 10px;
        }
        
        /* ------------------- */
        /* MODAL DICAS         */
        /* ------------------- */
        .modal {
            display: none;
            position: fixed;
            z-index: 2001;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.6);
            justify-content: center;
            align-items: center;
            animation: fadeInModal 0.3s ease;
        }
        
        .modal-content {
            background-color: var(--cor-branco);
            padding: 40px;
            border-radius: var(--borda-radius);
            box-shadow: 0 5px 20px rgba(0,0,0,0.2);
            width: 90%;
            max-width: 600px;
            position: relative;
            animation: slideInModal 0.4s ease;
        }
        
        .modal-close {
            position: absolute;
            top: 15px;
            right: 20px;
            font-size: 2rem;
            color: var(--cor-texto-claro);
            cursor: pointer;
            transition: var(--transicao-rapida);
        }
        
        .modal-close:hover {
            color: var(--cor-principal);
        }
        
        .modal-content h3 {
            margin-bottom: 1rem;
        }
        
        @keyframes fadeInModal { from { opacity: 0; } to { opacity: 1; } }
        @keyframes slideInModal { from { transform: translateY(-30px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }
        
        
        /* ------------------- */
        /* FOOTER              */
        /* ------------------- */
        footer {
            background-color: #333;
            color: var(--cor-branco);
            padding: 60px 0 20px 0;
        }
        
        .footer-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-bottom: 40px;
        }
        
        .footer-col h4 {
            color: var(--cor-branco);
            margin-bottom: 20px;
            font-size: 1.2rem;
            position: relative;
            padding-bottom: 10px;
        }
        
        .footer-col h4::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: 0;
            width: 50px;
            height: 2px;
            background-color: var(--cor-destaque);
        }
        
        .footer-col ul {
            list-style: none;
        }
        
        .footer-col ul li {
            margin-bottom: 10px;
        }
        
        .footer-col a, .footer-col p {
            color: #ccc;
            text-decoration: none;
            transition: var(--transicao-rapida);
        }
        
        .footer-col a:hover {
            color: var(--cor-destaque);
            padding-left: 5px;
        }
        
        .social-links a {
            display: inline-block;
            height: 40px;
            width: 40px;
            background-color: rgba(255,255,255,0.2);
            margin-right: 10px;
            text-align: center;
            line-height: 40px;
            border-radius: 50%;
            color: #ffffff;
            transition: var(--transicao-rapida);
        }
        
        .social-links a:hover {
            background-color: var(--cor-destaque);
        }

        .footer-bottom {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid #555;
        }
        
        .footer-bottom a {
            color: var(--cor-destaque);
            text-decoration: none;
        }

        /* ------------------- */
        /* CHATBOT             */
        /* ------------------- */
        .chatbot-toggler {
            position: fixed;
            bottom: 30px;
            right: 35px;
            width: 60px;
            height: 60px;
            background-color: var(--cor-principal);
            color: var(--cor-branco);
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 2rem;
            cursor: pointer;
            box-shadow: var(--sombra-padrao);
            transition: all 0.4s ease;
            z-index: 1001;
        }
        
        .chatbot-toggler.open {
            transform: rotate(180deg);
        }
        
        .chatbot-container {
            position: fixed;
            bottom: 100px;
            right: 35px;
            width: 380px;
            background-color: var(--cor-branco);
            border-radius: var(--borda-radius);
            box-shadow: var(--sombra-padrao);
            transform: scale(0.5);
            opacity: 0;
            pointer-events: none;
            transform-origin: bottom right;
            transition: all 0.3s ease-in-out;
            z-index: 1000;
        }

        .chatbot-container.open {
            transform: scale(1);
            opacity: 1;
            pointer-events: auto;
        }

        .chat-header {
            background: var(--cor-principal);
            color: var(--cor-branco);
            padding: 15px;
            border-radius: var(--borda-radius) var(--borda-radius) 0 0;
            text-align: center;
        }
        
        .chat-header h3 {
            color: var(--cor-branco);
            font-size: 1.2rem;
            margin: 0;
        }
        
        .chatbox {
            height: 400px;
            overflow-y: auto;
            padding: 20px;
            display: flex;
            flex-direction: column;
        }
        
        .chat-message {
            display: flex;
            margin-bottom: 15px;
            max-width: 85%;
            animation: fadeIn 0.3s ease;
        }
        
        .chat-message p {
            padding: 12px 15px;
            border-radius: var(--borda-radius);
            font-size: 0.95rem;
            line-height: 1.4;
        }
        
        .bot-message {
            align-self: flex-start;
        }
        
        .bot-message p {
            background-color: #f1f0f0;
        }
        
        .user-message {
            align-self: flex-end;
        }
        
        .user-message p {
            background-color: var(--cor-principal);
            color: var(--cor-branco);
        }
        
        .chat-options {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-top: 10px;
            align-self: flex-start;
        }
        
        .chat-options button {
            background: var(--cor-branco);
            color: var(--cor-principal);
            border: 2px solid var(--cor-principal);
            padding: 8px 15px;
            border-radius: 20px;
            cursor: pointer;
            transition: var(--transicao-rapida);
        }

        .chat-options button:hover {
            background: var(--cor-principal);
            color: var(--cor-branco);
        }
        
        .chat-input {
            display: flex;
            padding: 10px 20px;
            border-top: 1px solid #eee;
        }
        
        .chat-input input {
            flex: 1;
            border: 1px solid #ddd;
            padding: 10px;
            border-radius: var(--borda-radius);
            font-size: 0.95rem;
            margin-right: 10px;
        }
        
        .chat-input button {
            background: var(--cor-destaque);
            color: var(--cor-branco);
            border: none;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            cursor: pointer;
            font-size: 1.2rem;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* ------------------- */
        /* RESPONSIVIDADE      */
        /* ------------------- */
        @media (max-width: 992px) {
            h1 { font-size: 2.5rem; }
            h2 { font-size: 2rem; }
            
            nav ul {
                display: none;
                flex-direction: column;
                width: 100%;
                background-color: white;
                position: absolute;
                top: 80px; /* altura do header */
                left: 0;
                padding: 20px 0;
                box-shadow: var(--sombra-padrao);
            }
            
            nav ul.active {
                display: flex;
            }
            
            nav ul li {
                margin: 10px 0;
                text-align: center;
            }
            
            .menu-toggle {
                display: flex;
            }

            .galeria-grid {
                grid-template-columns: repeat(2, 1fr);
            }
            
            .sobre-container {
                flex-direction: column;
            }
        }

        @media (max-width: 768px) {
            #home {
                text-align: center;
            }
            .hero-content {
                max-width: 100%;
                text-align: center;
            }

            .galeria-grid {
                grid-template-columns: 1fr;
            }
            
            .footer-grid {
                grid-template-columns: 1fr;
                text-align: center;
            }
            
            .footer-col h4::after {
                left: 50%;
                transform: translateX(-50%);
            }
            
            .social-links {
                text-align: center;
            }
            
            .chatbot-container {
                width: calc(100% - 40px);
                right: 20px;
                bottom: 80px;
            }
            .chatbot-toggler {
                right: 20px;
                bottom: 20px;
            }
        }
    </style>
</head>
<body>

    <!-- =================== HEADER =================== -->
    <header>
        <div class="container header-container">
            <a href="#home" class="logo">
                <img src="assets/logo_pet_moretti.png" alt="Logo Pet Moretti">
            </a>
            <nav>
                <div class="menu-toggle" id="menu-toggle">
                    <div class="bar"></div>
                    <div class="bar"></div>
                    <div class="bar"></div>
                </div>
                <ul id="nav-menu">
                    <li><a href="#home">Home</a></li>
                    <li><a href="#servicos">Serviços</a></li>
                    <li><a href="#galeria">Galeria</a></li>
                    <li><a href="#sobre-nos">Sobre</a></li>
                    <li><a href="#contato">Contato</a></li>
                    <li><a href="#" class="btn btn-destaque" id="agendar-header">Agendar</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <main>
        <!-- =================== HERO SECTION =================== -->
        <section id="home">
            <div class="container">
                <div class="hero-content">
                    <h1>Pet Moretti<br>Centro Estético Animal<br>Consultório Veterinário</h1>
                    <p>Onde o carinho encontra a beleza. Cuidado completo para o seu melhor amigo.</p>
                    <a href="#" class="btn btn-principal" id="agendar-hero">Agendar agora</a>
                </div>
            </div>
        </section>

        <!-- =================== SERVIÇOS =================== -->
        <section id="servicos">
            <div class="container">
                <h2>Nossos Serviços</h2>
                <div class="servicos-grid">
                    <div class="servico-card">
                        <div class="icon">🛁</div>
                        <h3>Banho e Tosa</h3>
                        <p>Banhos relaxantes, tosas higiênicas, tosas de raça, remoção de subpelos e hidratação para um pelo perfeito.</p>
                        <a href="#" class="btn btn-destaque agendar-servico" data-servico="Estética">Agendar Estética</a>
                    </div>
                    <div class="servico-card">
                        <div class="icon">🩺</div>
                        <h3>Consultas e Vacinas</h3>
                        <p>Atendimento clínico geral para check-ups e o calendário completo de vacinação para seu pet.</p>
                        <a href="#" class="btn btn-destaque agendar-servico" data-servico="Veterinário">Agendar Consulta</a>
                    </div>
                    <div class="servico-card">
                        <div class="icon">🔬</div>
                        <h3>Exames de Imagem e Lab</h3>
                        <p>Diagnósticos precisos com nossos serviços de ultrassonografia, raio-x e exames laboratoriais completos.</p>
                        <a href="#" class="btn btn-destaque agendar-servico" data-servico="Veterinário">Agendar Exame</a>
                    </div>
                    <div class="servico-card">
                        <div class="icon">🚗</div>
                        <h3>Taxi Dog</h3>
                        <p>Buscamos e levamos seu melhor amigo com toda a segurança e conforto que ele merece. Praticidade para você.</p>
                        <a href="#" class="btn btn-destaque agendar-servico" data-servico="Outros">Agendar Taxi Dog</a>
                    </div>
                    <div class="servico-card">
                        <div class="icon">🆔</div>
                        <h3>Microchipagem</h3>
                        <p>Garanta a segurança do seu companheiro. Aplicação de microchip de identificação, um ato de amor e cuidado.</p>
                        <a href="#" class="btn btn-destaque agendar-servico" data-servico="Outros">Agendar Microchip</a>
                    </div>
                </div>
            </div>
        </section>

        <!-- =================== GALERIA =================== -->
        <section id="galeria">
            <div class="container">
                <h2>Nossos Clientes Felizes</h2>
                <div class="galeria-grid">
                    <div class="galeria-item"><img src="assets/pet1.jpg" alt="Foto de um pet cliente"></div>
                    <div class="galeria-item"><img src="assets/pet2.jpg" alt="Foto de um pet cliente"></div>
                    <div class="galeria-item"><img src="assets/pet3.jpg" alt="Foto de um pet cliente"></div>
                    <div class="galeria-item"><img src="assets/pet4.jpg" alt="Foto de um pet cliente"></div>
                    <div class="galeria-item"><img src="assets/pet5.jpg" alt="Foto de um pet cliente"></div>
                    <div class="galeria-item"><img src="assets/pet6.jpg" alt="Foto de um pet cliente"></div>
                    <div class="galeria-item"><img src="assets/pet7.jpg" alt="Foto de um pet cliente"></div>
                    <div class="galeria-item"><img src="assets/pet8.jpg" alt="Foto de um pet cliente"></div>
                </div>
            </div>
        </section>

        <!-- =================== SOBRE NÓS =================== -->
        <section id="sobre-nos">
            <div class="container sobre-container">
                <div class="sobre-texto">
                    <h2>Mais que um Pet Shop,<br>um Centro de Bem-Estar</h2>
                    <p>Fundada pela família Moretti e Cacciatore com objetivo de inovar o mercado de estética animal e veterinária, a Pet Moretti possui um conceito inovador onde oferece serviços de banho e tosa, hidratação, exames laboratoriais, vacinação, consultas veterinárias, além de produtos de altíssima qualidade. Em um ambiente agradável e familiar, localizada no Jardim Maringá, tratamos todo animal com carinho, respeito, dedicação e paciência.</p>
                    <p>Todo serviço é prestado por profissionais certificados e especialistas, visando a segurança e bem estar de seu animal.</p>
                    <p>Traga o seu bichinho de estimação e venha conhecer o mais novo Centro Estético Animal e Consultorio Veterinário!</p>
                </div>
                <div class="sobre-imagem">
                    <img src="assets/donos.jpg" alt="Foto da equipe Pet Moretti">
                </div>
            </div>
        </section>

        <!-- =================== DEPOIMENTOS =================== -->
        <section id="depoimentos">
            <div class="container">
                <h2>O que nossos clientes dizem</h2>
                <div class="depoimentos-grid">
                    <div class="depoimento-card">
                        <div class="estrelas">★★★★★</div>
                        <p class="texto">"O Thor sempre volta pra casa cheiroso e super feliz! A equipe é maravilhosa e o cuidado que eles têm é visível. Recomendo de olhos fechados!"</p>
                        <p class="autor">- Ana, tutora do Thor</p>
                    </div>
                    <div class="depoimento-card">
                        <div class="estrelas">★★★★★</div>
                        <p class="texto">"Levei a Luna para uma consulta e fiquei impressionada com o profissionalismo e o carinho da veterinária. Explicou tudo com paciência."</p>
                        <p class="autor">- Marcos, tutor da Luna</p>
                    </div>
                    <div class="depoimento-card">
                        <div class="estrelas">★★★★★</div>
                        <p class="texto">"Melhor tosa da cidade! Deixaram meu poodle exatamente como eu pedi. O ambiente é limpo e muito acolhedor. Viramos clientes fiéis."</p>
                        <p class="autor">- Carla, tutora do Bidu</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- =================== DICAS =================== -->
        <section id="dicas">
            <div class="container">
                <h2>Dicas para seu Pet</h2>
                <div class="dicas-grid">
                    <div class="dica-card" 
                         data-title="Cuidados com a Pelagem no Inverno" 
                         data-text="No inverno, a pelagem do seu pet exige atenção redobrada. Com o ar mais seco, a pele pode ficar ressecada e os pelos quebradiços. Aumente a frequência da escovação para remover pelos mortos e estimular a produção de óleos naturais. Banhos devem ser com água morna e secagem completa é essencial para evitar problemas de pele. Considere usar um hidratante específico para pets.">
                        <img src="assets/dica-pelos.png" alt="Dica sobre cuidados com pelos">
                        <div class="dica-card-content">
                            <h3>Cuidados com a Pelagem no Inverno</h3>
                            <p>Descubra como manter os pelos do seu amigo saudáveis e brilhantes durante a estação mais fria do ano.</p>
                            <button class="ler-mais-btn">Ler mais →</button>
                        </div>
                    </div>
                    <div class="dica-card"
                         data-title="Alimentação Natural: Prós e Contras"
                         data-text="A alimentação natural (AN) pode trazer benefícios como pelagem mais brilhante e mais energia. No entanto, é crucial que seja balanceada por um veterinário nutricionista. Uma dieta caseira sem orientação pode causar deficiências nutricionais graves. Prós: ingredientes frescos e sem conservantes. Contras: custo mais elevado, tempo de preparo e risco de desbalanceamento nutricional.">
                        <img src="assets/dica-comida.png" alt="Dica sobre alimentação">
                        <div class="dica-card-content">
                            <h3>Alimentação Natural: Prós e Contras</h3>
                            <p>Será que a alimentação natural é a melhor opção para o seu pet? Analisamos os pontos principais.</p>
                            <button class="ler-mais-btn">Ler mais →</button>
                        </div>
                    </div>
                     <div class="dica-card"
                          data-title="5 Ideias de Enriquecimento Ambiental"
                          data-text="Manter seu pet estimulado é vital para o bem-estar dele. 1. Use brinquedos recheáveis com petiscos para estimular o forrageamento. 2. Crie caixas de papelão com furos para ele explorar. 3. Esconda petiscos pela casa para ele caçar. 4. Invista em brinquedos de inteligência (puzzles). 5. Varie os passeios, explorando novas rotas com cheiros diferentes. Isso combate o tédio e a ansiedade.">
                        <img src="assets/dica-brinquedos.png" alt="Dica sobre enriquecimento ambiental">
                        <div class="dica-card-content">
                            <h3>5 Ideias de Enriquecimento Ambiental</h3>
                            <p>Mantenha seu pet entretido e estimulado dentro de casa com essas dicas simples e divertidas.</p>
                            <button class="ler-mais-btn">Ler mais →</button>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- =================== FOOTER =================== -->
    <footer id="contato">
        <div class="container">
            <div class="footer-grid">
                <div class="footer-col">
                    <h4>Pet Moretti</h4>
                    <p>Cuidado, carinho e estética para seu pet. Transformando a hora do banho em um momento de alegria e bem-estar.</p>
                </div>
                <div class="footer-col">
                    <h4>Contato</h4>
                    <ul>
                        <li><p>Av Itaquera, 1971<br>Vila Talarico, São Paulo - SP</p></li>
                        <!-- INSERIR IFRAME DO GOOGLE MAPS AQUI -->
                        <!-- Exemplo: <iframe src="URL_DO_SEU_MAPA"></iframe> -->
                        <li><a href="tel:+5511983361793">(11) 98336-1793</a></li>
                        <li><a href="mailto:contato@petmoretti.com.br">contato@petmoretti.com.br</a></li>
                    </ul>
                </div>
                <div class="footer-col">
                    <h4>Funcionamento</h4>
                    <ul>
                        <li><p>Terça a Sábado: 9h - 18h</p></li>
                    </ul>
                </div>
                <div class="footer-col">
                    <h4>Siga-nos</h4>
                    <div class="social-links">
                        <a href="https://www.instagram.com/pet_moretti?utm_source=ig_web_button_share_sheet&igsh=ZDNlZDc0MzIxNw==" target="_blank" aria-label="Instagram"><svg fill="currentColor" viewBox="0 0 16 16" height="1em" width="1em"><path d="M8 0C5.829 0 5.556.01 4.703.048 3.85.088 3.269.222 2.76.42a3.917 3.917 0 0 0-1.417.923A3.927 3.927 0 0 0 .42 2.76C.222 3.268.087 3.85.048 4.703.01 5.555 0 5.827 0 8.001c0 2.172.01 2.444.048 3.297.04.852.174 1.433.372 1.942.205.526.478.972.923 1.417.444.445.89.719 1.416.923.51.198 1.09.333 1.942.372C5.555 15.99 5.827 16 8 16s2.444-.01 3.298-.048c.851-.04 1.434-.174 1.943-.372a3.916 3.916 0 0 0 1.416-.923c.445-.445.718-.891.923-1.417.197-.509.332-1.09.372-1.942C15.99 10.445 16 10.173 16 8s-.01-2.445-.048-3.299c-.04-.851-.175-1.433-.372-1.942a3.916 3.916 0 0 0-.923-1.417A3.911 3.911 0 0 0 13.24.42c-.51-.198-1.092-.333-1.943-.372C10.443.01 10.172 0 7.998 0h.003zm-.717 1.442h.718c2.136 0 2.389.007 3.232.046.78.035 1.204.166 1.486.275.373.145.64.319.92.599.28.28.453.546.598.92.11.282.24.705.275 1.486.039.843.047 1.096.047 3.231s-.008 2.389-.047 3.232c-.035.78-.166 1.203-.275 1.485a2.47 2.47 0 0 1-.599.919c-.28.28-.546.453-.92.598-.28.11-.704.24-1.485.276-.843.038-1.096.047-3.232.047s-2.39-.009-3.233-.047c-.78-.036-1.203-.166-1.485-.276a2.478 2.478 0 0 1-.92-.598 2.48 2.48 0 0 1-.6-.92c-.109-.281-.24-.705-.275-1.485-.038-.843-.046-1.096-.046-3.233s.008-2.388.046-3.231c.036-.78.166-1.204.276-1.486.145-.373.319-.64.599-.92.28-.28.546-.453.92-.598.282-.11.705-.24 1.485-.276.843-.038 1.096-.047 3.232-.047h.001zm0 2.822a3.732 3.732 0 1 0 0 7.464 3.732 3.732 0 0 0 0-7.464zm0 6.062a2.332 2.332 0 1 1 0-4.664 2.332 2.332 0 0 1 0 4.664zM11.802 3.402a1.148 1.148 0 1 0 0 2.296 1.148 1.148 0 0 0 0-2.296z"/></svg></a>
                        <a href="https://wa.me/5511983361793?text=Ol%C3%A1!%20Gostaria%20de%20agendar%20um%20hor%C3%A1rio." target="_blank" aria-label="WhatsApp"><svg fill="currentColor" viewBox="0 0 16 16" height="1em" width="1em"><path d="M13.601 2.326A7.854 7.854 0 0 0 7.994 0C3.627 0 .068 3.558.064 7.926c0 1.399.366 2.76 1.057 3.965L0 16l4.204-1.102a7.933 7.933 0 0 0 3.79.965h.004c4.368 0 7.926-3.558 7.93-7.93A7.898 7.898 0 0 0 13.6 2.326zM7.994 14.521a6.573 6.573 0 0 1-3.356-.92l-.24-.144-2.494.654.666-2.433-.156-.251a6.56 6.56 0 0 1-1.007-3.505c0-3.626 2.957-6.584 6.591-6.584a6.56 6.56 0 0 1 4.66 1.931 6.557 6.557 0 0 1 1.928 4.66c-.004 3.639-2.961 6.592-6.592 6.592zm3.615-4.934c-.197-.099-1.17-.578-1.353-.646-.182-.065-.315-.099-.445.099-.133.197-.513.646-.627.775-.114.133-.232.148-.43.05-.197-.1-.836-.308-1.592-.985-.59-.525-.985-1.175-1.103-1.372-.114-.198-.011-.304.088-.403.087-.088.197-.232.296-.346.1-.114.133-.198.198-.33.065-.134.034-.248-.015-.347-.05-.099-.445-1.076-.612-1.47-.16-.389-.323-.335-.445-.34-.114-.007-.247-.007-.38-.007a.729.729 0 0 0-.529.247c-.182.198-.691.677-.691 1.654 0 .977.71 1.916.81 2.049.098.133 1.394 2.132 3.383 2.992.47.205.84.326 1.129.418.475.152.904.129 1.246.08.38-.058 1.171-.48 1.338-.943.164-.464.164-.86.114-.943-.049-.084-.182-.133-.38-.232z"/></svg></a>
                    </div>
                </div>
            </div>
            <div class="footer-bottom">
                <p>&copy; 2025 Pet Moretti. Todos os direitos reservados. | <a href="#">Política de Privacidade</a></p>
            </div>
        </div>
    </footer>

    <!-- =================== LIGHTBOX PARA GALERIA =================== -->
    <div class="lightbox" id="lightbox">
        <span class="lightbox-close">&times;</span>
        <img class="lightbox-content" id="lightbox-img">
    </div>
    
    <!-- =================== MODAL PARA DICAS =================== -->
    <div class="modal" id="dica-modal">
        <div class="modal-content">
            <span class="modal-close" id="dica-modal-close">&times;</span>
            <h3 id="dica-modal-title"></h3>
            <p id="dica-modal-text"></p>
        </div>
    </div>

    <!-- =================== CHATBOT =================== -->
    <div class="chatbot-toggler" id="chatbot-toggler">
        <span>💬</span>
    </div>
    <div class="chatbot-container" id="chatbot-container">
        <div class="chat-header">
            <h3>Assistente Virtual 🐾</h3>
        </div>
        <div class="chatbox" id="chatbox">
            <!-- Mensagens do chat serão inseridas aqui via JS -->
        </div>
        <div class="chat-input" id="chat-input-area">
            <input type="text" id="user-input" placeholder="Digite sua mensagem...">
            <button id="send-btn" aria-label="Enviar">➤</button>
        </div>
    </div>


    <script>
        document.addEventListener('DOMContentLoaded', () => {

            // =================== MENU MOBILE ===================
            const menuToggle = document.getElementById('menu-toggle');
            const navMenu = document.getElementById('nav-menu');
            const navLinks = navMenu.querySelectorAll('a');

            menuToggle.addEventListener('click', () => {
                navMenu.classList.toggle('active');
            });

            navLinks.forEach(link => {
                link.addEventListener('click', () => {
                    if (navMenu.classList.contains('active')) {
                        navMenu.classList.remove('active');
                    }
                });
            });

            // =================== LIGHTBOX DA GALERIA ===================
            const lightbox = document.getElementById('lightbox');
            const lightboxImg = document.getElementById('lightbox-img');
            const galleryItems = document.querySelectorAll('.galeria-item');
            const lightboxClose = document.querySelector('.lightbox-close');

            galleryItems.forEach(item => {
                item.addEventListener('click', () => {
                    lightbox.style.display = 'flex';
                    lightboxImg.src = item.querySelector('img').src;
                    document.body.classList.add('modal-open');
                });
            });

            const closeLightbox = () => {
                lightbox.style.display = 'none';
                document.body.classList.remove('modal-open');
            };

            lightboxClose.addEventListener('click', closeLightbox);
            lightbox.addEventListener('click', (e) => {
                if (e.target === lightbox) {
                    closeLightbox();
                }
            });
            
            // =================== MODAL DE DICAS ===================
            const dicaModal = document.getElementById('dica-modal');
            const modalTitle = document.getElementById('dica-modal-title');
            const modalText = document.getElementById('dica-modal-text');
            const modalClose = document.getElementById('dica-modal-close');
            const openModalButtons = document.querySelectorAll('.ler-mais-btn');

            openModalButtons.forEach(button => {
                button.addEventListener('click', () => {
                    const card = button.closest('.dica-card');
                    const title = card.dataset.title;
                    const text = card.dataset.text;
                    
                    modalTitle.textContent = title;
                    modalText.textContent = text;
                    
                    dicaModal.style.display = 'flex';
                    document.body.classList.add('modal-open');
                });
            });

            const closeModal = () => {
                dicaModal.style.display = 'none';
                document.body.classList.remove('modal-open');
            };

            modalClose.addEventListener('click', closeModal);
            dicaModal.addEventListener('click', (e) => {
                if (e.target === dicaModal) {
                    closeModal();
                }
            });


            // =================== CHATBOT ===================
            const chatbotToggler = document.getElementById('chatbot-toggler');
            const chatbotContainer = document.getElementById('chatbot-container');
            const chatbox = document.getElementById('chatbox');
            const userInput = document.getElementById('user-input');
            const sendBtn = document.getElementById('send-btn');
            const chatInputArea = document.getElementById('chat-input-area');
            
            // Botões que abrem o chat
            const openChatButtons = document.querySelectorAll('#agendar-header, #agendar-hero, .agendar-servico');
            
            let conversationState = 'inicio';
            let chatIniciado = false;
            let agendamentoData = { servicos: [] };

            const toggleChat = (open = true) => {
                if(open) {
                    chatbotContainer.classList.add('open');
                    chatbotToggler.classList.add('open');
                    chatbotToggler.innerHTML = '<span>✖️</span>';
                    if (!chatIniciado) {
                        iniciarConversa();
                        chatIniciado = true;
                    }
                } else {
                    chatbotContainer.classList.remove('open');
                    chatbotToggler.classList.remove('open');
                    chatbotToggler.innerHTML = '<span>💬</span>';
                }
            };
            
            chatbotToggler.addEventListener('click', () => toggleChat(!chatbotContainer.classList.contains('open')));
            
            openChatButtons.forEach(btn => {
                btn.addEventListener('click', (e) => {
                    e.preventDefault();
                    const servicoCategoria = e.target.dataset.servico;
                    toggleChat(true);
                    if (servicoCategoria) {
                         reiniciarConversa('agendamento', servicoCategoria);
                    }
                });
            });


            const adicionarMensagem = (mensagem, tipo, opcoes = []) => {
                const chatMessage = document.createElement('div');
                chatMessage.classList.add('chat-message', `${tipo}-message`);
                chatMessage.innerHTML = `<p>${mensagem}</p>`;
                
                if (opcoes.length > 0) {
                    const optionsContainer = document.createElement('div');
                    optionsContainer.classList.add('chat-options');
                    opcoes.forEach(opt => {
                        const button = document.createElement('button');
                        button.textContent = opt.texto;
                        button.addEventListener('click', () => opt.callback(opt.texto));
                        optionsContainer.appendChild(button);
                    });
                    chatMessage.appendChild(optionsContainer);
                }
                
                chatbox.appendChild(chatMessage);
                chatbox.scrollTop = chatbox.scrollHeight;
            };
            
            const iniciarConversa = () => {
                adicionarMensagem('Olá! 🐾 Sou o assistente virtual da Pet Moretti. Como posso te ajudar hoje?', 'bot', [
                    { texto: 'Agendar Horário', callback: () => handleUserInput('Agendar Horário') },
                    { texto: 'Nossos Contatos', callback: () => handleUserInput('Nossos Contatos') },
                    { texto: 'Horários', callback: () => handleUserInput('Horários') }
                ]);
                chatInputArea.style.display = 'none';
            };
            
            const reiniciarConversa = (fluxo = 'inicio', categoriaPredefinida = null) => {
                chatbox.innerHTML = '';
                conversationState = 'inicio';
                agendamentoData = { servicos: [] };
                
                if(fluxo === 'agendamento' && categoriaPredefinida) {
                    handleUserInput('Agendar Horário', categoriaPredefinida);
                } else {
                    iniciarConversa();
                }
            };

            const handleUserInput = (textoInput, payload = null) => {
                const userInputText = textoInput || userInput.value.trim();
                if (!userInputText) return;

                if (conversationState !== 'inicio' || (textoInput && !payload) ) {
                    adicionarMensagem(userInputText, 'user');
                } else if(conversationState === 'inicio' && payload) {
                     adicionarMensagem(`Quero agendar um ${payload}`, 'user');
                }
                userInput.value = '';

                setTimeout(() => processarResposta(userInputText, payload), 500);
            };

            const processarResposta = (texto, payload) => {
                switch (conversationState) {
                    case 'inicio':
                        if (texto.includes('Agendar') || texto.includes('agendar')) {
                            conversationState = 'escolher_categoria_servico';
                            if(payload) { // Payload aqui é a categoria: 'Estética', 'Veterinário', 'Outros'
                                processarResposta(payload); 
                            } else {
                                adicionarMensagem('Que ótimo! Qual tipo de serviço você gostaria de agendar?', 'bot', [
                                    { texto: 'Estética (Banho/Tosa)', callback: (cat) => handleUserInput(cat) },
                                    { texto: 'Veterinário (Consulta/Exames)', callback: (cat) => handleUserInput(cat) },
                                    { texto: 'Outros (Taxi Dog/Chip)', callback: (cat) => handleUserInput(cat) }
                                ]);
                            }
                        } else if (texto === 'Nossos Contatos') {
                            adicionarMensagem('Claro! Nosso telefone e WhatsApp é (11) 98336-1793 e o e-mail é contato@petmoretti.com.br.', 'bot');
                            setTimeout(reiniciarConversa, 3000);
                        } else if (texto === 'Horários') {
                            adicionarMensagem('Funcionamos de Terça a Sábado, das 9h às 18h.', 'bot');
                            setTimeout(reiniciarConversa, 3000);
                        }
                        break;
                    
                    case 'escolher_categoria_servico':
                        conversationState = 'escolher_servico_especifico';
                        if (texto.includes('Estética')) {
                            adicionarMensagem('Certo! Qual serviço de estética você precisa?', 'bot', [
                                { texto: 'Banho', callback: (serv) => handleUserInput(serv) },
                                { texto: 'Tosa Higiênica (Simples/Completa)', callback: (serv) => handleUserInput(serv) },
                                { texto: 'Tosa (Geral/Verão/Bebê)', callback: (serv) => handleUserInput(serv) },
                                { texto: 'Tosa Especial (Tesoura/Raça)', callback: (serv) => handleUserInput(serv) },
                                { texto: 'Remoção de Subpelos', callback: (serv) => handleUserInput(serv) },
                                { texto: 'Hidratação', callback: (serv) => handleUserInput(serv) }
                            ]);
                        } else if (texto.includes('Veterinário')) {
                            adicionarMensagem('Ok. Para qual serviço veterinário seria o agendamento?', 'bot', [
                                { texto: 'Consulta Veterinária', callback: (serv) => handleUserInput(serv) },
                                { texto: 'Vacinas', callback: (serv) => handleUserInput(serv) },
                                { texto: 'Exames Laboratoriais', callback: (serv) => handleUserInput(serv) },
                                { texto: 'Exames de Imagem (Ultrassom/RX)', callback: (serv) => handleUserInput(serv) }
                            ]);
                        } else if (texto.includes('Outros')) {
                            adicionarMensagem('Temos estes outros serviços:', 'bot', [
                                { texto: 'Microchipagem', callback: (serv) => handleUserInput(serv) },
                                { texto: 'Taxi Dog', callback: (serv) => handleUserInput(serv) }
                            ]);
                        }
                        break;
                    
                    case 'escolher_servico_especifico':
                        agendamentoData.servicos.push(texto);
                        adicionarMensagem(`"${texto}" foi adicionado. Deseja incluir mais algum serviço?`, 'bot', [
                           { texto: 'Sim, adicionar mais', callback: () => handleUserInput('Sim, adicionar mais') },
                           { texto: 'Não, seguir com agendamento', callback: () => handleUserInput('Não, seguir com agendamento') }
                        ]);
                        conversationState = 'adicionar_mais_servicos';
                        break;

                    case 'adicionar_mais_servicos':
                        if (texto.includes('Sim')) {
                            conversationState = 'escolher_categoria_servico';
                            adicionarMensagem('Qual outro tipo de serviço você gostaria de agendar?', 'bot', [
                                { texto: 'Estética (Banho/Tosa)', callback: (cat) => handleUserInput(cat) },
                                { texto: 'Veterinário (Consulta/Exames)', callback: (cat) => handleUserInput(cat) },
                                { texto: 'Outros (Taxi Dog/Chip)', callback: (cat) => handleUserInput(cat) }
                            ]);
                        } else {
                            adicionarMensagem(`Ok, vamos prosseguir com o agendamento. Para começar, qual o seu nome?`, 'bot');
                            conversationState = 'pedir_nome';
                            chatInputArea.style.display = 'flex';
                            userInput.focus();
                        }
                        break;

                    case 'pedir_nome':
                        agendamentoData.nome = texto;
                        adicionarMensagem(`Olá, ${texto}! Qual o nome do seu pet?`, 'bot');
                        conversationState = 'pedir_nome_pet';
                        break;
                        
                    case 'pedir_nome_pet':
                        agendamentoData.pet = texto;
                        adicionarMensagem(`Que nome fofo! E qual o seu número de WhatsApp para contato?`, 'bot');
                        conversationState = 'pedir_whatsapp';
                        userInput.type = 'tel';
                        break;
                    
                    case 'pedir_whatsapp':
                        agendamentoData.whatsapp = texto;
                        adicionarMensagem(`Qual a melhor opção de horário para você? ( Ex: 25/12 as 14h - Iremos verificar a disponibilidade )`, 'bot');
                        conversationState = 'pedir_data_hora';
                        userInput.type = 'text';
                        break;
                    
                    case 'pedir_data_hora':
                        agendamentoData.dataHora = texto;
                        adicionarMensagem(`Alguma observação importante sobre o seu pet? (Alergias, comportamento, etc.) Se não, digite "nenhuma".`, 'bot');
                        conversationState = 'pedir_obs';
                        break;
                        
                    case 'pedir_obs':
                        agendamentoData.observacoes = texto;
                        adicionarMensagem(`Tudo certo! Seu pedido de agendamento foi criado. Entraremos em contato pelo WhatsApp para confirmar.<br><br><strong>Resumo:</strong><br>Serviço(s): ${agendamentoData.servicos.join(', ')}<br>Tutor(a): ${agendamentoData.nome}<br>Pet: ${agendamentoData.pet}<br>Contato: ${agendamentoData.whatsapp}<br>Data/Hora: ${agendamentoData.dataHora}<br>Obs: ${agendamentoData.observacoes}`, 'bot');
                        
                        salvarAgendamento(agendamentoData);
                        enviarAgendamentoParaAPI(agendamentoData);
                        enviarNotificacaoWhatsApp(agendamentoData);
                        
                        conversationState = 'finalizado';
                        chatInputArea.style.display = 'none';
                        setTimeout(reiniciarConversa, 8000);
                        break;
                }
            };
            
            const salvarAgendamento = (dados) => {
                // Salva no localStorage (simulação)
                const agendamentos = JSON.parse(localStorage.getItem('agendamentos_petmoretti')) || [];
                agendamentos.push(dados);
                localStorage.setItem('agendamentos_petmoretti', JSON.stringify(agendamentos));
                console.log('Agendamento salvo localmente:', agendamentos);
            };

            const enviarAgendamentoParaAPI = (dados) => {
                /*
                //  *** INSTRUÇÃO PARA DESENVOLVEDOR ***
                //  Este é o local para integrar com seu backend.
                //  Descomente o código abaixo e substitua pela URL da sua API.
                
                const urlAPI = 'https://api.seusite.com/agendamentos';

                fetch(urlAPI, {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json',
                    },
                    body: JSON.stringify(dados),
                })
                .then(response => response.json())
                .then(data => {
                    console.log('Sucesso! Resposta da API:', data);
                })
                .catch((error) => {
                    console.error('Erro ao enviar para a API:', error);
                    // Aqui você pode adicionar uma lógica para tentar enviar novamente ou notificar o usuário.
                });
                */
               console.log("Simulando envio para API com os dados:", dados);
            };
            
            const enviarNotificacaoWhatsApp = (dados) => {
                const numeroWhatsAppAdmin = '5511983361793'; // Inclui o código do país (55 para Brasil)
                
                let mensagem = `*Novo Pedido de Agendamento (Site)*\n\n`;
                mensagem += `*Serviço(s):* ${dados.servicos.join(', ')}\n`;
                mensagem += `*Tutor(a):* ${dados.nome}\n`;
                mensagem += `*Pet:* ${dados.pet}\n`;
                mensagem += `*Contato:* ${dados.whatsapp}\n`;
                mensagem += `*Data/Hora Sugerida:* ${dados.dataHora}\n`;
                mensagem += `*Observações:* ${dados.observacoes}\n\n`;
                mensagem += `Por favor, entrar em contato para confirmar.`;

                const urlWhatsApp = `https://wa.me/${numeroWhatsAppAdmin}?text=${encodeURIComponent(mensagem)}`;
                
                window.open(urlWhatsApp, '_blank');
            };

            sendBtn.addEventListener('click', () => handleUserInput());
            userInput.addEventListener('keyup', (e) => {
                if (e.key === 'Enter') {
                    handleUserInput();
                }
            });

        });
    </script>
</body>
</html>



