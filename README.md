# repositorio
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portfólio OS</title>
    <style>
        /* ============================================================
           CSS (Baseado em portfolio.css)
           ============================================================ */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body, .portfolio-body {
            font-family: 'MS Sans Serif', 'Microsoft Sans Serif', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            height: 100vh;
            width: 100vw;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
            overflow: hidden;
            margin: 0;
        }

        .portfolio-body {
            width: 100%;
            height: 100%;
        }

        /* Container Principal */
        .main-container {
            background: #e0e0e0;
            border-radius: 8px;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
            width: 100%;
            max-width: 1400px;
            height: 100%;
            aspect-ratio: 16 / 10;
            display: flex;
            flex-direction: column;
            border: 1px solid #999;
            position: relative;
        }

        /* Barra de Título Principal */
        .title-bar {
            background: linear-gradient(to bottom, #e8e8e8 0%, #d0d0d0 100%);
            padding: 8px 12px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 1px solid #999;
            user-select: none;
        }

        .title-bar-left {
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .window-dots {
            display: flex;
            gap: 4px;
        }

        .dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
        }

        .dot-red { background: #ff5f56; }
        .dot-yellow { background: #ffbd2e; }
        .dot-green { background: #27c93f; }

        .title-text {
            font-size: 12px;
            color: black;
            font-weight: normal;
        }

        /* Botões de atalho na barra superior para reabrir janelas */
        .taskbar-items {
            display: flex;
            gap: 8px;
            margin-left: 20px;
        }

        .taskbar-btn {
            font-size: 10px;
            padding: 2px 6px;
            background: #ddd;
            border: 1px solid #999;
            cursor: pointer;
            border-radius: 3px;
        }
        .taskbar-btn:hover { background: #ccc; }

        .title-bar-buttons {
            display: flex;
            gap: 4px;
        }

        .title-btn {
            width: 16px;
            height: 16px;
            font-size: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            border: 1px solid #999;
            cursor: pointer;
            font-family: inherit;
        }

        .minimize-btn, .maximize-btn { background: #ddd; color: black; }
        .close-btn { background: #ff5f56; color: white; }
        .title-btn:hover { opacity: 0.8; }

        /* Área das Janelas */
        .windows-container {
            position: relative;
            flex: 1;
            background: #f5f5f5;
            overflow: hidden;
        }

        /* Estilo da Janela */
        .window {
            position: absolute;
            background: white;
            border: 2px solid #999;
            border-radius: 4px;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
            display: flex;
            flex-direction: column;
            min-width: 200px;
            min-height: 150px;
            transition: width 0.2s, height 0.2s, top 0.2s, left 0.2s, transform 0.1s; /* Animação suave */
        }

        /* Classe para ocultar janela (fechar/minimizar) */
        .window.hidden {
            display: none !important;
        }

        /* Classe para maximizar */
        .window.maximized {
            top: 0 !important;
            left: 0 !important;
            width: 100% !important;
            height: 100% !important;
            border: none;
            border-radius: 0;
            z-index: 9999 !important;
        }

        .window-inner {
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
        }

        .window-title-bar {
            background: linear-gradient(to bottom, #e8e8e8 0%, #d0d0d0 100%);
            padding: 4px 8px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 1px solid #999;
            cursor: move;
            user-select: none;
        }

        .window-title-left {
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .window-title-buttons {
            display: flex;
            align-items: center;
            gap: 4px;
        }

        .window-dots .dot { width: 8px; height: 8px; }
        .window-title-text { font-size: 9px; color: black; font-weight: bold; }

        /* Botões da Janela */
        .window-btn {
            width: 16px;
            height: 16px;
            border: 1px solid #999;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            font-family: inherit;
            font-size: 10px;
            line-height: 1;
            padding: 0;
        }

        .window-pin-btn { background: #ffd700; transition: all 0.2s ease; }
        .window-pin-btn:hover { background: #ffed4e; transform: scale(1.1); }
        .window-pin-btn.pinned { background: #ff6b6b; transform: rotate(45deg); }
        
        .window.pinned .window-title-bar {
            background: linear-gradient(to bottom, #ffe0e0 0%, #ffc0c0 100%);
        }

        .window-max-btn { background: #ddd; color: black; }
        .window-max-btn:hover { background: #ccc; }

        .window-min-btn { background: #ddd; color: black; }
        .window-min-btn:hover { background: #ccc; }

        .window-close-btn { background: #ff5f56; color: white; font-size: 12px; }
        .window-close-btn:hover { opacity: 0.8; }

        .window-content {
            flex: 1;
            overflow: auto;
            padding: 8px;
        }

        /* Resize Handle */
        .resize-handle {
            position: absolute;
            right: 0;
            bottom: 0;
            width: 20px;
            height: 20px;
            cursor: nwse-resize;
            z-index: 10;
        }
        .resize-handle::after {
            content: '';
            position: absolute;
            right: 2px;
            bottom: 2px;
            width: 0;
            height: 0;
            border-style: solid;
            border-width: 0 0 10px 10px;
            border-color: transparent transparent #999 transparent;
        }

        /* Conteúdo Específico das Janelas */
        
        /* About */
        .about-content { background: #a8c8b8; }
        .about-layout { display: flex; gap: 12px; align-items: flex-start; }
        .about-photo { flex-shrink: 0; }
        .photo-placeholder {
            width: 80px; height: 80px;
            background: #8ba89b; border: 2px solid #6b8879;
            border-radius: 4px; display: flex; align-items: center;
            justify-content: center; font-size: 10px; color: #4a5f52;
            object-fit: cover;
        }
        .about-info { flex: 1; }
        .about-name { font-size: 14px; font-weight: bold; color: black; margin-bottom: 8px; }
        .about-details { display: flex; flex-direction: column; gap: 4px; }
        .about-item { display: flex; gap: 4px; font-size: 9px; }
        .about-label { color: #4a5f52; font-weight: bold; }
        .about-value { color: black; }

        /* Skills */
        .skills-content { background: #a8c8b8; }
        .software-grid {
            display: flex; flex-wrap: wrap; gap: 8px;
            margin-bottom: 12px; justify-content: center;
        }
        .software-item {
            display: flex; flex-direction: column; align-items: center;
            text-decoration: none; color: inherit; cursor: pointer;
            transition: transform 0.2s ease;
        }
        .software-item:hover { transform: scale(1.05); }
        .software-icon {
            width: 40px; height: 40px; border-radius: 4px;
            display: flex; align-items: center; justify-content: center;
            color: white; font-size: 12px; font-weight: bold;
            margin-bottom: 4px;
        }
        .photoshop-icon { background: #31a8ff; }
        .premiere-icon { background: #9999ff; }
        .illustrator-icon { background: #ff9a00; }
        .indesign-icon { background: #ff3366; }
        .software-name { font-size: 8px; color: black; }

        .language-section { background: #8ba89b; padding: 8px; border-radius: 4px; }
        .language-title { font-size: 10px; color: black; margin-bottom: 8px; }
        .language-items { display: flex; flex-direction: column; gap: 8px; }
        .language-item { display: flex; flex-direction: column; gap: 4px; }
        .language-header { display: flex; justify-content: space-between; align-items: center; }
        .language-name { font-size: 9px; color: black; }
        .language-level { font-size: 8px; color: black; }
        .progress-bar {
            height: 8px; background: white; border-radius: 9999px;
            overflow: hidden; cursor: pointer; user-select: none;
        }
        .progress-fill {
            height: 100%; background: #4ade80;
            transition: width 0.2s ease; pointer-events: none;
        }

        /* Education */
        .education-content {
            background: #a8c8b8; display: flex;
            flex-direction: column; gap: 12px;
        }
        .education-item { display: flex; gap: 8px; align-items: flex-start; }
        .education-icon { font-size: 24px; flex-shrink: 0; }
        .education-info { flex: 1; }
        .education-title { font-size: 11px; font-weight: bold; color: black; margin-bottom: 2px; }
        .education-subtitle { font-size: 9px; color: #4a5f52; margin-bottom: 2px; }
        .education-period { font-size: 8px; color: #6b8879; }

        /* Hobbies */
        .hobbies-content { background: #a8c8b8; }
        .hobbies-photos-grid {
            display: grid; grid-template-columns: repeat(3, 1fr);
            gap: 8px; height: 100%;
        }
        .hobby-photo {
            width: 100%; height: 100%; object-fit: cover;
            border-radius: 4px; border: 2px solid #6b8879;
        }

        /* Projects */
        .projects-content { background: #d4a574; }
        .projects-grid {
            display: flex; flex-wrap: wrap; gap: 8px; justify-content: center;
        }
        .project-item {
            display: flex; flex-direction: column; align-items: center;
            text-decoration: none; color: inherit; cursor: pointer;
            transition: transform 0.2s ease;
        }
        .project-item:hover { transform: scale(1.05); }
        .project-icon {
            width: 40px; height: 40px; border-radius: 4px;
            display: flex; align-items: center; justify-content: center;
            color: white; font-size: 20px; margin-bottom: 4px;
        }
        .project-name { font-size: 8px; color: black; }

        /* Scrollbar lateral (Decorativo) */
        .scrollbar {
            position: absolute; right: 0; top: 33px; bottom: 0;
            width: 16px; background: #ddd; border-left: 1px solid #999;
            display: flex; flex-direction: column;
        }
        .scrollbar-btn {
            width: 100%; height: 16px; background: #e0e0e0;
            border: none; border-bottom: 1px solid #999;
            font-size: 12px; cursor: pointer; font-family: inherit;
        }
        .scrollbar-btn:last-child {
            border-top: 1px solid #999; border-bottom: none; margin-top: auto;
        }
        .scrollbar-btn:hover { background: #d0d0d0; }
        .scrollbar-thumb {
            position: absolute; bottom: 20px; left: 0; right: 0;
            height: 48px; background: #999;
        }

        @media (max-width: 768px) {
            body, .portfolio-body { padding: 0; }
            .main-container { border-radius: 0; }
            .software-grid { grid-template-columns: repeat(2, 1fr); }
            .about-layout { flex-direction: column; }
        }
    </style>
</head>
<body>

    <div class="portfolio-body">
        <div class="main-container">
            <div class="title-bar">
                <div class="title-bar-left">
                    <div class="window-dots">
                        <div class="dot dot-red"></div>
                        <div class="dot dot-yellow"></div>
                        <div class="dot dot-green"></div>
                    </div>
                    <span class="title-text" style="margin-left: 10px;">PORTFÓLIO OS</span>
                    
                    <div class="taskbar-items">
                        <button class="taskbar-btn" onclick="openWindow('aboutWindow')">About</button>
                        <button class="taskbar-btn" onclick="openWindow('skillsWindow')">Skills</button>
                        <button class="taskbar-btn" onclick="openWindow('educationWindow')">Edu</button>
                        <button class="taskbar-btn" onclick="openWindow('hobbiesWindow')">Hobbies</button>
                        <button class="taskbar-btn" onclick="openWindow('projectsWindow')">Projects</button>
                    </div>
                </div>
                <div class="title-bar-buttons">
                    <button class="title-btn minimize-btn">−</button>
                    <button class="title-btn maximize-btn">□</button>
                    <button class="title-btn close-btn">✕</button>
                </div>
            </div>

            <div class="windows-container" id="windowsContainer">
                
                <div class="window draggable" id="aboutWindow">
                    <div class="resize-handle"></div>
                    <div class="window-inner">
                        <div class="window-title-bar" data-window="aboutWindow">
                            <div class="window-title-left">
                                <span class="window-title-text">WWW.ABOUTME.COM</span>
                            </div>
                            <div class="window-title-buttons">
                                <button class="window-btn window-pin-btn" data-window="aboutWindow" title="Fixar">📌</button>
                                <button class="window-btn window-min-btn" title="Minimizar">_</button>
                                <button class="window-btn window-max-btn" title="Maximizar">□</button>
                                <button class="window-btn window-close-btn" title="Fechar">✕</button>
                            </div>
                        </div>
                        <div class="window-content about-content" id="aboutContent">
                            <div class="about-layout">
                                <div class="about-photo">
                                    <img id="profilePhoto" src="" alt="Foto" class="photo-placeholder" />
                                </div>
                                <div class="about-info">
                                    <div class="about-name" id="profileName"></div>
                                    <div class="about-details">
                                        <div class="about-item"><span class="about-label">EMAIL:</span><span class="about-value" id="profileEmail"></span></div>
                                        <div class="about-item"><span class="about-label">TELEFONE:</span><span class="about-value" id="profilePhone"></span></div>
                                        <div class="about-item"><span class="about-label">LOCAL:</span><span class="about-value" id="profileLocation"></span></div>
                                        <div class="about-item"><span class="about-label">PROFISSÃO:</span><span class="about-value" id="profileProfession"></span></div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="window draggable" id="skillsWindow">
                    <div class="resize-handle"></div>
                    <div class="window-inner">
                        <div class="window-title-bar" data-window="skillsWindow">
                            <div class="window-title-left">
                                <span class="window-title-text">SKILLS & SOFTWARE</span>
                            </div>
                            <div class="window-title-buttons">
                                <button class="window-btn window-pin-btn" data-window="skillsWindow" title="Fixar">📌</button>
                                <button class="window-btn window-min-btn">_</button>
                                <button class="window-btn window-max-btn">□</button>
                                <button class="window-btn window-close-btn">✕</button>
                            </div>
                        </div>
                        <div class="window-content skills-content">
                            <div class="software-grid" id="softwareGrid"></div>
                            <div class="language-section">
                                <div class="language-title">IDIOMAS</div>
                                <div class="language-items">
                                    <div class="language-item">
                                        <div class="language-header">
                                            <span class="language-name">INGLÊS</span>
                                            <span class="language-level" id="englishLevel">Avançado</span>
                                        </div>
                                        <div class="progress-bar" data-language="english">
                                            <div class="progress-fill" id="englishProgress" style="width: 100%"></div>
                                        </div>
                                    </div>
                                    <div class="language-item">
                                        <div class="language-header">
                                            <span class="language-name">ESPANHOL</span>
                                            <span class="language-level" id="espanholLevel">Intermediário</span>
                                        </div>
                                        <div class="progress-bar" data-language="espanhol">
                                            <div class="progress-fill" id="espanholProgress" style="width: 66%"></div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="window draggable" id="educationWindow">
                    <div class="resize-handle"></div>
                    <div class="window-inner">
                        <div class="window-title-bar" data-window="educationWindow">
                            <div class="window-title-left">
                                <span class="window-title-text">EDUCATION.COM</span>
                            </div>
                            <div class="window-title-buttons">
                                <button class="window-btn window-pin-btn" data-window="educationWindow" title="Fixar">📌</button>
                                <button class="window-btn window-min-btn">_</button>
                                <button class="window-btn window-max-btn">□</button>
                                <button class="window-btn window-close-btn">✕</button>
                            </div>
                        </div>
                        <div class="window-content education-content" id="educationContent"></div>
                    </div>
                </div>

                <div class="window draggable" id="hobbiesWindow">
                    <div class="resize-handle"></div>
                    <div class="window-inner">
                        <div class="window-title-bar" data-window="hobbiesWindow">
                            <div class="window-title-left">
                                <span class="window-title-text">HOBBIES.JPG</span>
                            </div>
                            <div class="window-title-buttons">
                                <button class="window-btn window-pin-btn" data-window="hobbiesWindow" title="Fixar">📌</button>
                                <button class="window-btn window-min-btn">_</button>
                                <button class="window-btn window-max-btn">□</button>
                                <button class="window-btn window-close-btn">✕</button>
                            </div>
                        </div>
                        <div class="window-content hobbies-content">
                            <div class="hobbies-photos-grid" id="hobbiesPhotosGrid"></div>
                        </div>
                    </div>
                </div>

                <div class="window draggable" id="projectsWindow">
                    <div class="resize-handle"></div>
                    <div class="window-inner">
                        <div class="window-title-bar" data-window="projectsWindow">
                            <div class="window-title-left">
                                <span class="window-title-text">MY PROJECTS</span>
                            </div>
                            <div class="window-title-buttons">
                                <button class="window-btn window-pin-btn" data-window="projectsWindow" title="Fixar">📌</button>
                                <button class="window-btn window-min-btn">_</button>
                                <button class="window-btn window-max-btn">□</button>
                                <button class="window-btn window-close-btn">✕</button>
                            </div>
                        </div>
                        <div class="window-content projects-content">
                            <div class="projects-grid" id="projectsGrid"></div>
                        </div>
                    </div>
                </div>

            </div>

            <div class="scrollbar">
                <button class="scrollbar-btn">▲</button>
                <div class="scrollbar-thumb"></div>
                <button class="scrollbar-btn">▼</button>
            </div>
        </div>
    </div>

    <script>
        // ============================================================
        // DADOS DO PORTFÓLIO
        // ============================================================
        const profileData = {
            photo: "PortifolioRosto1.jpg",
            name: "Fabiano de Lima Vieira",
            email: "tonyfabianolima@outlook.com.br",
            phone: "(95) 991241624",
            location: "Boa Vista - RR",
            profession: "Técnico de Informática"
        };

        const educationData = [
            { icon: "🎓", title: "UNIVERSIDADE FEDERAL", subtitle: "Ciência da Computação", period: "2018 - 2022" },
            { icon: "📚", title: "CURSO TÉCNICO", subtitle: "Técnico de Informática", period: "2025 - 2026" }
        ];

        const socialLinks = [
            { name: "GITHUB", link: "https://github.com/Gnomeyui", iconClass: "photoshop-icon", iconText: "Gh" },
            { name: "LINKEDIN", link: "#", iconClass: "premiere-icon", iconText: "In" },
            { name: "BEHANCE", link: "#", iconClass: "illustrator-icon", iconText: "Be" }
        ];

        const projectsData = [
            { name: "Calculadora", link: "https://github.com/Gnomeyui/Calculadora.Atividade.git", icon: "🚀", color: "#31a8ff" },
            { name: "Projeto 2", link: "#", icon: "💻", color: "#9999ff" },
            { name: "Projeto 3", link: "#", icon: "🎨", color: "#ff9a00" }
        ];

        const hobbiesPhotosData = [
            "https://images.unsplash.com/photo-1614179924047-e1ab49a0a0cf?w=400",
            "https://images.unsplash.com/photo-1604781109199-ced99b89b0f6?w=400",
            "https://images.unsplash.com/photo-1528543606781-2f6e6857f318?w=400"
        ];

        // Configuração inicial das janelas
        const initialLayout = {
            about: { left: '20px', top: '20px', width: '300px', height: '250px' },
            skills: { left: '340px', top: '20px', width: '300px', height: '300px' },
            education: { left: '20px', top: '290px', width: '300px', height: '200px' },
            hobbies: { left: '660px', top: '20px', width: '300px', height: '200px' },
            projects: { left: '660px', top: '240px', width: '300px', height: '250px' }
        };

        // ============================================================
        // LÓGICA DO SISTEMA
        // ============================================================
        
        // Variáveis de Estado
        let isDragging = false;
        let isResizing = false;
        let activeWindow = null;
        let dragOffsets = { x: 0, y: 0 };
        let resizeStart = { x: 0, y: 0, width: 0, height: 0 };
        const pinnedWindows = new Set();
        let zIndexCounter = 100;

        document.addEventListener('DOMContentLoaded', () => {
            initProfile();
            renderLists();
            setupWindows();
            setupEventListeners();
        });

        // Inicializa dados do perfil
        function initProfile() {
            document.getElementById('profilePhoto').src = profileData.photo;
            document.getElementById('profileName').textContent = profileData.name;
            document.getElementById('profileEmail').textContent = profileData.email;
            document.getElementById('profilePhone').textContent = profileData.phone;
            document.getElementById('profileLocation').textContent = profileData.location;
            document.getElementById('profileProfession').textContent = profileData.profession;
        }

        // Renderiza listas (Social, Educação, Projetos, Hobbies)
        function renderLists() {
            // Social
            const socialGrid = document.getElementById('softwareGrid');
            socialLinks.forEach(item => {
                const el = document.createElement('a');
                el.className = 'software-item';
                el.href = item.link;
                el.target = '_blank';
                el.innerHTML = `<div class="software-icon ${item.iconClass}">${item.iconText}</div><span class="software-name">${item.name}</span>`;
                socialGrid.appendChild(el);
            });

            // Educação
            const eduContent = document.getElementById('educationContent');
            educationData.forEach(item => {
                const el = document.createElement('div');
                el.className = 'education-item';
                el.innerHTML = `<div class="education-icon">${item.icon}</div><div class="education-info"><div class="education-title">${item.title}</div><div class="education-subtitle">${item.subtitle}</div><div class="education-period">${item.period}</div></div>`;
                eduContent.appendChild(el);
            });

            // Projetos
            const projGrid = document.getElementById('projectsGrid');
            projectsData.forEach(item => {
                const el = document.createElement('a');
                el.className = 'project-item';
                el.href = item.link;
                el.target = '_blank';
                el.innerHTML = `<div class="project-icon" style="background-color: ${item.color}">${item.icon}</div><span class="project-name">${item.name}</span>`;
                projGrid.appendChild(el);
            });

            // Hobbies
            const hobbyGrid = document.getElementById('hobbiesPhotosGrid');
            hobbiesPhotosData.forEach(src => {
                const img = document.createElement('img');
                img.className = 'hobby-photo';
                img.src = src;
                hobbyGrid.appendChild(img);
            });
        }

        // Configura posição inicial das janelas
        function setupWindows() {
            Object.keys(initialLayout).forEach(key => {
                const win = document.getElementById(key + 'Window');
                if (win) {
                    const cfg = initialLayout[key];
                    win.style.left = cfg.left;
                    win.style.top = cfg.top;
                    win.style.width = cfg.width;
                    win.style.height = cfg.height;
                    
                    // Configurar botões internos da janela
                    const closeBtn = win.querySelector('.window-close-btn');
                    const maxBtn = win.querySelector('.window-max-btn');
                    const minBtn = win.querySelector('.window-min-btn');
                    const pinBtn = win.querySelector('.window-pin-btn');

                    if(closeBtn) closeBtn.onclick = () => closeWindow(win.id);
                    if(minBtn) minBtn.onclick = () => closeWindow(win.id); // Minimizar age como fechar (ocultar)
                    if(maxBtn) maxBtn.onclick = () => toggleMaximize(win.id);
                    if(pinBtn) pinBtn.onclick = (e) => togglePin(win.id, e.target);

                    // Trazer para frente ao clicar
                    win.addEventListener('mousedown', () => bringToFront(win));
                }
            });
        }

        // Funções de Controle de Janela
        window.openWindow = function(id) {
            const win = document.getElementById(id);
            if (win) {
                win.classList.remove('hidden');
                bringToFront(win);
            }
        };

        function closeWindow(id) {
            const win = document.getElementById(id);
            if (win) win.classList.add('hidden');
        }

        function toggleMaximize(id) {
            const win = document.getElementById(id);
            if (win) {
                win.classList.toggle('maximized');
                bringToFront(win);
            }
        }

        function togglePin(id, btn) {
            const win = document.getElementById(id);
            if (pinnedWindows.has(id)) {
                pinnedWindows.delete(id);
                win.classList.remove('pinned');
                btn.classList.remove('pinned');
            } else {
                pinnedWindows.add(id);
                win.classList.add('pinned');
                btn.classList.add('pinned');
            }
        }

        function bringToFront(win) {
            zIndexCounter++;
            win.style.zIndex = zIndexCounter;
        }

        // Configura eventos de mouse (Drag & Drop, Resize)
        function setupEventListeners() {
            // Drag
            document.querySelectorAll('.window-title-bar').forEach(bar => {
                bar.addEventListener('mousedown', (e) => {
                    // Ignora se clicou em botão
                    if (e.target.tagName === 'BUTTON') return;
                    
                    const win = bar.closest('.window');
                    if (!win || pinnedWindows.has(win.id) || win.classList.contains('maximized')) return;

                    isDragging = true;
                    activeWindow = win;
                    dragOffsets.x = e.clientX - win.offsetLeft;
                    dragOffsets.y = e.clientY - win.offsetTop;
                    bringToFront(win);
                });
            });

            // Resize
            document.querySelectorAll('.resize-handle').forEach(handle => {
                handle.addEventListener('mousedown', (e) => {
                    e.stopPropagation(); // Impede drag
                    const win = handle.closest('.window');
                    if (!win || win.classList.contains('maximized')) return;

                    isResizing = true;
                    activeWindow = win;
                    resizeStart.x = e.clientX;
                    resizeStart.y = e.clientY;
                    resizeStart.width = win.offsetWidth;
                    resizeStart.height = win.offsetHeight;
                    bringToFront(win);
                });
            });

            // Movimento Global do Mouse
            document.addEventListener('mousemove', (e) => {
                if (isDragging && activeWindow) {
                    e.preventDefault();
                    // Limites simples
                    const container = document.querySelector('.windows-container');
                    const maxX = container.offsetWidth - activeWindow.offsetWidth;
                    const maxY = container.offsetHeight - activeWindow.offsetHeight;
                    
                    let newX = e.clientX - dragOffsets.x;
                    let newY = e.clientY - dragOffsets.y;

                    // Manter dentro da área (opcional, remove se quiser livre)
                    if (newY < 0) newY = 0;
                    if (newX < 0) newX = 0;

                    activeWindow.style.left = newX + 'px';
                    activeWindow.style.top = newY + 'px';
                }

                if (isResizing && activeWindow) {
                    e.preventDefault();
                    const dx = e.clientX - resizeStart.x;
                    const dy = e.clientY - resizeStart.y;
                    
                    const newWidth = Math.max(150, resizeStart.width + dx);
                    const newHeight = Math.max(100, resizeStart.height + dy);

                    activeWindow.style.width = newWidth + 'px';
                    activeWindow.style.height = newHeight + 'px';
                }
            });

            document.addEventListener('mouseup', () => {
                isDragging = false;
                isResizing = false;
                activeWindow = null;
            });
            
            // Controle da barra de progresso (Idioma)
            document.querySelectorAll('.progress-bar').forEach(bar => {
                bar.addEventListener('click', (e) => {
                    const rect = bar.getBoundingClientRect();
                    const pct = (e.clientX - rect.left) / rect.width;
                    const fill = bar.querySelector('.progress-fill');
                    const lang = bar.dataset.language;
                    const label = document.getElementById(lang + 'Level');
                    
                    let width = '33%';
                    let text = 'Básico';
                    
                    if (pct > 0.66) { width = '100%'; text = 'Avançado'; }
                    else if (pct > 0.33) { width = '66%'; text = 'Intermediário'; }
                    
                    fill.style.width = width;
                    if (label) label.textContent = text;
                });
            });
