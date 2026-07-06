<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>CS Student | Interactive Portfolio</title>
    
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" />
    
    <style>
        /* ===== CSS VARIABLES (Theme) ===== */
        :root {
            --bg-primary: #0d1117;
            --bg-secondary: #161b22;
            --bg-card: #1c2333;
            --text-primary: #f0f6fc;
            --text-secondary: #8b949e;
            --accent: #58a6ff;
            --accent-hover: #79c0ff;
            --border: #30363d;
            --shadow: rgba(88, 166, 255, 0.2);
            --glow: rgba(88, 166, 255, 0.4);
            --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        /* Light Theme */
        [data-theme="light"] {
            --bg-primary: #f6f8fa;
            --bg-secondary: #ffffff;
            --bg-card: #ffffff;
            --text-primary: #1f2328;
            --text-secondary: #57606a;
            --border: #d0d7de;
            --shadow: rgba(0, 0, 0, 0.1);
            --glow: rgba(88, 166, 255, 0.3);
        }

        /* ===== RESET & BASE ===== */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: var(--bg-primary);
            color: var(--text-primary);
            line-height: 1.7;
            transition: var(--transition);
            overflow-x: hidden;
        }

        ::-webkit-scrollbar {
            width: 10px;
        }
        ::-webkit-scrollbar-track {
            background: var(--bg-primary);
        }
        ::-webkit-scrollbar-thumb {
            background: var(--accent);
            border-radius: 10px;
        }

        a {
            color: var(--accent);
            text-decoration: none;
            transition: var(--transition);
        }
        a:hover {
            color: var(--accent-hover);
        }

        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 0 24px;
        }

        /* ===== ANIMATED BACKGROUND ===== */
        #particles-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 0;
            pointer-events: none;
        }

        /* ===== HEADER ===== */
        header {
            background: var(--bg-secondary);
            padding: 16px 0;
            border-bottom: 1px solid var(--border);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            backdrop-filter: blur(10px);
            transition: var(--transition);
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 12px;
        }

        .logo {
            font-size: 1.6rem;
            font-weight: 700;
            color: var(--text-primary);
        }
        .logo span {
            color: var(--accent);
        }

        .nav-links {
            display: flex;
            gap: 28px;
            align-items: center;
            flex-wrap: wrap;
        }

        .nav-links a {
            font-size: 0.95rem;
            font-weight: 500;
            color: var(--text-secondary);
            position: relative;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -4px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--accent);
            transition: var(--transition);
        }
        .nav-links a:hover::after,
        .nav-links a.active::after {
            width: 100%;
        }
        .nav-links a:hover {
            color: var(--text-primary);
        }

        /* Theme Toggle */
        .theme-toggle {
            background: var(--bg-primary);
            border: 1px solid var(--border);
            color: var(--text-primary);
            padding: 8px 14px;
            border-radius: 50px;
            cursor: pointer;
            font-size: 1rem;
            transition: var(--transition);
        }
        .theme-toggle:hover {
            border-color: var(--accent);
            transform: rotate(20deg);
        }

        /* Mobile Menu */
        .menu-toggle {
            display: none;
            background: none;
            border: none;
            color: var(--text-primary);
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* ===== HERO ===== */
        #hero {
            padding: 140px 0 80px;
            text-align: center;
            position: relative;
            z-index: 1;
            min-height: 100vh;
            display: flex;
            align-items: center;
        }

        .profile-img-wrapper {
            margin-bottom: 24px;
            position: relative;
            display: inline-block;
        }

        .profile-img {
            width: 160px;
            height: 160px;
            border-radius: 50%;
            object-fit: cover;
            border: 4px solid var(--accent);
            box-shadow: 0 0 40px var(--glow);
            transition: var(--transition);
            animation: float 3s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }

        .profile-img:hover {
            transform: scale(1.05) rotate(-3deg);
            box-shadow: 0 0 60px var(--glow);
        }

        .status-badge {
            position: absolute;
            bottom: 8px;
            right: 8px;
            background: #238636;
            color: #fff;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 0.7rem;
            font-weight: 600;
            border: 2px solid var(--bg-primary);
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.6; }
        }

        #hero h1 {
            font-size: 3.2rem;
            font-weight: 700;
            margin-bottom: 8px;
        }
        #hero h1 span {
            color: var(--accent);
        }

        .typing-container {
            font-size: 1.4rem;
            color: var(--text-secondary);
            margin-bottom: 20px;
            min-height: 2.5rem;
        }

        .typing-cursor {
            display: inline-block;
            width: 3px;
            height: 1.4rem;
            background: var(--accent);
            margin-left: 4px;
            animation: blink 0.8s infinite;
        }

        @keyframes blink {
            0%, 100% { opacity: 1; }
            50% { opacity: 0; }
        }

        .social-links {
            display: flex;
            justify-content: center;
            gap: 16px;
            margin: 20px 0 28px;
            flex-wrap: wrap;
        }

        .social-links a {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 48px;
            height: 48px;
            border-radius: 50%;
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            color: var(--text-secondary);
            font-size: 1.2rem;
            transition: var(--transition);
        }
        .social-links a:hover {
            border-color: var(--accent);
            color: var(--text-primary);
            transform: translateY(-4px) scale(1.05);
            box-shadow: 0 8px 25px var(--shadow);
        }

        .btn-group {
            display: flex;
            gap: 14px;
            justify-content: center;
            flex-wrap: wrap;
        }

        .btn {
            display: inline-block;
            padding: 14px 36px;
            border-radius: 50px;
            font-weight: 600;
            font-size: 1rem;
            cursor: pointer;
            transition: var(--transition);
            border: none;
            background: var(--accent);
            color: #fff;
        }
        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 30px var(--glow);
            background: var(--accent-hover);
        }

        .btn-outline {
            background: transparent;
            border: 2px solid var(--border);
            color: var(--text-primary);
        }
        .btn-outline:hover {
            border-color: var(--accent);
            background: var(--accent);
            color: #fff;
        }

        /* ===== SCROLL INDICATOR ===== */
        .scroll-indicator {
            position: absolute;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%);
            animation: bounce 2s infinite;
            color: var(--text-secondary);
            font-size: 1.5rem;
            cursor: pointer;
        }
        @keyframes bounce {
            0%, 100% { transform: translateX(-50%) translateY(0); }
            50% { transform: translateX(-50%) translateY(-10px); }
        }

        /* ===== SECTION COMMON ===== */
        section {
            padding: 80px 0;
            position: relative;
            z-index: 1;
        }

        .section-title {
            font-size: 2.2rem;
            font-weight: 700;
            margin-bottom: 40px;
            display: flex;
            align-items: center;
            gap: 12px;
        }
        .section-title i {
            color: var(--accent);
            font-size: 2rem;
        }
        .section-title::after {
            content: '';
            flex: 1;
            height: 2px;
            background: linear-gradient(to right, var(--accent), transparent);
        }

        /* ===== SKILLS ===== */
        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(130px, 1fr));
            gap: 14px;
        }

        .skill-tag {
            background: var(--bg-secondary);
            padding: 12px 20px;
            border-radius: 12px;
            border: 1px solid var(--border);
            text-align: center;
            font-size: 0.9rem;
            font-weight: 500;
            transition: var(--transition);
            cursor: default;
            position: relative;
            overflow: hidden;
        }
        .skill-tag::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, var(--accent), transparent);
            transition: 0.6s;
            opacity: 0.1;
        }
        .skill-tag:hover::before {
            left: 100%;
        }
        .skill-tag:hover {
            border-color: var(--accent);
            transform: translateY(-3px);
            box-shadow: 0 8px 25px var(--shadow);
        }
        .skill-tag i {
            margin-right: 8px;
            color: var(--accent);
        }

        /* ===== PROJECTS ===== */
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 28px;
        }

        .project-card {
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            border-radius: 16px;
            padding: 28px;
            transition: var(--transition);
            position: relative;
            overflow: hidden;
        }
        .project-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 4px;
            background: linear-gradient(90deg, var(--accent), transparent);
            transform: scaleX(0);
            transform-origin: left;
            transition: var(--transition);
        }
        .project-card:hover::before {
            transform: scaleX(1);
        }
        .project-card:hover {
            transform: translateY(-6px);
            border-color: var(--accent);
            box-shadow: 0 12px 40px var(--shadow);
        }

        .project-card .project-icon {
            font-size: 2.5rem;
            color: var(--accent);
            margin-bottom: 12px;
        }
        .project-card h3 {
            font-size: 1.3rem;
            margin-bottom: 6px;
        }
        .project-card h3 a {
            color: var(--text-primary);
        }
        .project-card h3 a:hover {
            color: var(--accent);
        }

        .project-card .tech {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin: 14px 0;
        }
        .project-card .tech span {
            background: var(--bg-primary);
            padding: 4px 14px;
            border-radius: 20px;
            font-size: 0.75rem;
            border: 1px solid var(--border);
            color: var(--text-secondary);
            transition: var(--transition);
        }
        .project-card .tech span:hover {
            border-color: var(--accent);
            color: var(--text-primary);
        }

        .project-card p {
            color: var(--text-secondary);
            font-size: 0.95rem;
        }

        .project-links {
            margin-top: 16px;
            display: flex;
            gap: 20px;
        }
        .project-links a {
            font-size: 0.9rem;
            font-weight: 500;
            display: inline-flex;
            align-items: center;
            gap: 6px;
        }

        /* ===== EXPERIENCE ===== */
        .timeline {
            position: relative;
            padding-left: 30px;
            border-left: 2px solid var(--accent);
        }

        .timeline-item {
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 24px 28px;
            margin-bottom: 24px;
            transition: var(--transition);
            position: relative;
        }
        .timeline-item::before {
            content: '';
            position: absolute;
            left: -36px;
            top: 24px;
            width: 14px;
            height: 14px;
            background: var(--accent);
            border-radius: 50%;
            border: 3px solid var(--bg-primary);
        }
        .timeline-item:hover {
            border-color: var(--accent);
            transform: translateX(6px);
        }

        .timeline-item h3 {
            font-size: 1.15rem;
        }
        .timeline-item .meta {
            color: var(--text-secondary);
            font-size: 0.85rem;
            margin: 4px 0 10px;
        }
        .timeline-item .meta i {
            margin-right: 4px;
        }

        /* ===== ACHIEVEMENTS ===== */
        .achievements-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
        }

        .achievement-card {
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 24px;
            text-align: center;
            transition: var(--transition);
        }
        .achievement-card:hover {
            border-color: var(--accent);
            transform: translateY(-4px);
            box-shadow: 0 8px 30px var(--shadow);
        }
        .achievement-card i {
            font-size: 2.5rem;
            color: var(--accent);
            margin-bottom: 10px;
        }
        .achievement-card .number {
            font-size: 2rem;
            font-weight: 700;
            color: var(--text-primary);
        }
        .achievement-card .label {
            color: var(--text-secondary);
            font-size: 0.9rem;
        }

        /* ===== CONTACT ===== */
        .contact-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 24px;
        }

        .contact-card {
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 28px;
            text-align: center;
            transition: var(--transition);
        }
        .contact-card:hover {
            border-color: var(--accent);
            transform: translateY(-4px);
        }
        .contact-card i {
            font-size: 2.2rem;
            color: var(--accent);
            margin-bottom: 10px;
        }
        .contact-card h4 {
            font-size: 1rem;
            margin-bottom: 4px;
        }
        .contact-card p {
            color: var(--text-secondary);
            font-size: 0.9rem;
        }

        /* ===== FOOTER ===== */
        footer {
            background: var(--bg-secondary);
            border-top: 1px solid var(--border);
            padding: 30px 0;
            text-align: center;
            color: var(--text-secondary);
            font-size: 0.9rem;
            position: relative;
            z-index: 1;
        }
        footer .heart {
            color: #e74c3c;
            display: inline-block;
            animation: heartbeat 1.5s infinite;
        }
        @keyframes heartbeat {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.2); }
        }

        /* ===== RESPONSIVE ===== */
        @media (max-width: 768px) {
            .menu-toggle {
                display: block;
            }

            .nav-links {
                display: none;
                width: 100%;
                flex-direction: column;
                align-items: center;
                padding: 16px 0;
                gap: 16px;
            }
            .nav-links.open {
                display: flex;
            }

            #hero h1 {
                font-size: 2.4rem;
            }
            .typing-container {
                font-size: 1.1rem;
            }
            .profile-img {
                width: 130px;
                height: 130px;
            }

            .projects-grid {
                grid-template-columns: 1fr;
            }
            .skills-grid {
                grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));
            }

            section {
                padding: 60px 0;
            }
            #hero {
                padding: 120px 0 60px;
                min-height: auto;
            }
        }

        @media (max-width: 480px) {
            #hero h1 {
                font-size: 1.8rem;
            }
            .btn {
                padding: 12px 24px;
                font-size: 0.9rem;
            }
            .container {
                padding: 0 16px;
            }
        }
    </style>
</head>
<body>

    <!-- ===== PARTICLES CANVAS ===== -->
    <canvas id="particles-canvas"></canvas>

    <!-- ===== HEADER ===== -->
    <header>
        <div class="container header-content">
            <div class="logo">&lt;<span>Devranjan</span>/&gt;</div>

            <button class="menu-toggle" id="menuToggle" aria-label="Toggle menu">
                <i class="fas fa-bars"></i>
            </button>

            <nav class="nav-links" id="navLinks">
                <a href="#hero" class="active">Home</a>
                <a href="#skills">Skills</a>
                <a href="#projects">Projects</a>
                <a href="#experience">Experience</a>
                <a href="#achievements">Achievements</a>
                <a href="#contact">Contact</a>
                <button class="theme-toggle" id="themeToggle" aria-label="Toggle theme">
                    <i class="fas fa-moon"></i>
                </button>
            </nav>
        </div>
    </header>

    <!-- ===== HERO ===== -->
    <section id="hero">
        <div class="container">
            <div class="profile-img-wrapper">
                <img src="https://media.licdn.com/dms/image/v2/D5603AQHERsdTmzpsOw/profile-displayphoto-crop_800_800/B56Z4X6ixEJ0AI-/0/1778517684616?e=1784764800&v=beta&t=wkoaQdqOKq_R0zXB6L2ecBj5h3E2S6oQ15IcLAmnUjo" alt="Your Name" class="profile-img" />
                <span class="status-badge">● Available</span>
            </div>

            <h1>Hi, I'm <span>Devranjan Kumar</span></h1>

            <div class="typing-container">
                <span id="typing-text"></span>
                <span class="typing-cursor"></span>
            </div>

            <div class="social-links">
                <a href="https://github.com/devranjan-singh-03" target="_blank"><i class="fab fa-github"></i></a>
                <a href="https://www.linkedin.com/in/devranjan-kumar-677ba7244?utm_source=share_via&utm_content=profile&utm_medium=member_android" target="_blank"><i class="fab fa-linkedin-in"></i></a>
                <a href="https://https://x.com/DeoSingh2005" target="_blank"><i class="fab fa-twitter"></i></a>
                <a href="https://https://www.youtube.com/@deosingh111" target="_blank"><i class="fab fa-youtube"></i></a>
                <a href="mailto:you@example.com"><i class="fas fa-envelope"></i></a>
            </div>

            <div class="btn-group">
                <a href="#projects" class="btn"><i class="fas fa-code"></i> View Projects</a>
                <a href="#contact" class="btn btn-outline"><i class="fas fa-paper-plane"></i> Contact Me</a>
            </div>

            <div class="scroll-indicator">
                <i class="fas fa-chevron-down"></i>
            </div>
        </div>
    </section>

    <!-- ===== SKILLS ===== -->
    <section id="skills">
        <div class="container">
            <h2 class="section-title"><i class="fas fa-code"></i>Tech Stack</h2>
            <div class="skills-grid">
                <span class="skill-tag"><i class="fab fa-python"></i>Python</span>
                <span class="skill-tag"><i class="fab fa-html"></i>Html</span>
                <span class="skill-tag"><i class="fas fa-css"></i>Css</span>
                <span class="skill-tag"><i class="fab fa-js"></i>JavaScript</span>
                <span class="skill-tag"><i class="fas fa-database"></i>SQL</span>
                <span class="skill-tag"><i class="fab fa-django"></i>Django</span>
                <span class="skill-tag"><i class="fab fa-node"></i>Node.js</span>
                <span class="skill-tag"><i class="fab fa-git-alt"></i>Git</span>
                <span class="skill-tag"><i class="fas fa-brain"></i>ML</span>
                <span class="skill-tag"><i class="fas fa-terminal"></i>M.Testing</span>
            </div>
        </div>
    </section>

    <!-- ===== PROJECTS ===== -->
    <section id="projects">
        <div class="container">
            <h2 class="section-title"><i class="fas fa-folder-open"></i>Featured Projects</h2>
            <div class="projects-grid">

                <div class="project-card">
                    <div class="project-icon"><i class="fas fa-shopping-cart"></i></div>
                    <h3><a href="#">Coffee Kart</a></h3>
                    <div class="tech">
                        <span>HTML</span><span>CSS</span><span>JavaScript</span><span>Bootstrap</span>
                    </div>
                    <p>A well developed coffee Kart website for feature the online growth for the devlopment of the local buisness, and also take cares of customers stisfaction and make sure it is easier to buy online. </p>
                    <div class="project-links">
                        <a href="https://github.com/devranjan-singh-03/Coffee-Kart"><i class="fab fa-github"></i> Code</a>
                        <a href="#"><i class="fas fa-external-link-alt"></i> Demo</a>
                    </div>
                </div>

                <div class="project-card">
                    <div class="project-icon"><i class="fas fa-robot"></i></div>
                    <h3><a href="#">Weather Dashboard</a></h3>
                    <div class="tech">
                        <span>Python</span><span>Html</span><span>Css</span><span>Open Weather API</span>
                    </div>
                    <p> A real-time weather dashboard that fetches data from the OpenWeather API.
                    Shows current conditions, 5-day forecast, and allows location search. </p>
                    <div class="project-links">
                        <a href="#"><i class="fab fa-github"></i> Code</a>
                        <a href="#"><i class="fas fa-external-link-alt"></i> Demo</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ===== EXPERIENCE ===== -->
    <section id="experience">
        <div class="container">
            <h2 class="section-title"><i class="fas fa-briefcase"></i>Experience</h2>
            <div class="timeline">

                <div class="timeline-item">
                    <h3>Software Engineering Intern</h3>
                    <div class="meta"><i class="fas fa-building"></i> QSpider & JSpider &bull; <i class="fas fa-calendar"></i> Jan 2026</div>
                    <p>I join QSpider & JSpider for upgrade my knowledge</p>
                </div>

                <div class="timeline-item">
                    <h3>Python Full Stack</h3>
                    <div class="meta"><i class="fab fa-github"></i> Various Projects &bull; <i class="fas fa-calendar"></i> jan-2026  -  Present</div>
                    <p>Contributed bug fixes and features to 5+ open-source repositories. Improved test coverage by 25% in a Python-based ML library.</p>
                </div>

                <div class="timeline-item">
                    <h3>B.Tech in Computer Science & Engineering</h3>
                    <div class="meta"><i class="fas fa-university"></i> Rajiv Gandhi Proudyogiki Vishwavidyalaya &bull; <i class="fas fa-calendar"></i> 2022 - 2026</div>
                    <p>CGPA: 7.58/10 &bull; 
                        First Division With honours &bull; Coursework: DSA, OS, DBMS, ML, Computer Networks, Internet of Things</p>
                </div>

                <div class="timeline-item">
                    <h3>Intermediate</h3>
                    <div class="meta"><i class="fas fa-university"></i> Rajendra College Chapra &bull; <i class="fas fa-calendar"></i> 2020 - 2022</div>
                    <p>Marks: 386/500 &bull; 
                        First Division With distinction &bull; Coursework: Physics Chemistry Mathematics</p>
                </div>

                <div class="timeline-item">
                    <h3>Matriculation</h3>
                    <div class="meta"><i class="fas fa-university"></i> TPHS Bhithi,Siwan &bull; <i class="fas fa-calendar"></i> 2020 - 2022</div>
                    <p>Marks: 418/500 &bull; 
                        First Division With disctinction &bull; Coursework: All Subjects</p>
                </div>

            </div>
        </div>
    </section>

    <!-- ===== ACHIEVEMENTS ===== -->
    <section id="achievements">
        <div class="container">
            <h2 class="section-title"><i class="fas fa-trophy"></i>Achievements</h2>
            <div class="achievements-grid">
                <div class="achievement-card">
                    <i class="fas fa-code"></i>
                    <div class="number" data-count="200">0+</div>
                    <div class="label">LeetCode Problems Solved</div>
                </div>
                <div class="achievement-card">
                    <i class="fas fa-users"></i>
                    <div class="number" data-count="2">0</div>
                    <div class="label">Hackathon Wins</div>
                </div>
                <div class="achievement-card">
                    <i class="fas fa-star"></i>
                    <div class="number" data-count="10">0+</div>
                    <div class="label">GitHub Stars</div>
                </div>
                <div class="achievement-card">
                    <i class="fas fa-certificate"></i>
                    <div class="number" data-count="6">0+</div>
                    <div class="label">Certifications</div>
                </div>
            </div>
        </div>
    </section>

    <!-- ===== CONTACT ===== -->
    <section id="contact">
        <div class="container">
            <h2 class="section-title"><i class="fas fa-paper-plane"></i>Get in Touch</h2>
            <div class="contact-grid">
                <a href="devranjansingh350@gmail.com" class="contact-card" style="text-decoration:none;color:inherit;">
                    <i class="fas fa-envelope"></i>
                    <h4>Email</h4>
                    <p>devranjansingh350@gmail.com</p>
                </a>
                <a href="https://www.linkedin.com/in/devranjan-kumar-677ba7244?utm_source=share_via&utm_content=profile&utm_medium=member_android" target="_blank" class="contact-card" style="text-decoration:none;color:inherit;">
                    <i class="fab fa-linkedin"></i>
                    <h4>LinkedIn</h4>
                    <p>Connect with me</p>
                </a>
                <a href="https://github.com/devranjan-singh-03" target="_blank" class="contact-card" style="text-decoration:none;color:inherit;">
                    <i class="fab fa-github"></i>
                    <h4>GitHub</h4>
                    <p>Check my code</p>
                </a>
                <a href="https://x.com/DeoSingh2005" target="_blank" class="contact-card" style="text-decoration:none;color:inherit;">
                    <i class="fab fa-twitter"></i>
                    <h4>Twitter</h4>
                    <p>Follow me</p>
                </a>
            </div>
        </div>
    </section>

    <!-- ===== FOOTER ===== -->
    <footer>
        <div class="container">
            &copy; 2026 Devranjan Kumar &bull; Built with <span class="heart">❤</span> using HTML, CSS &amp; JS &bull; Hosted with <i class="fab fa-github" style="color:var(--accent);"></i>
        </div>
    </footer>

    <!-- ===== JAVASCRIPT ===== -->
    <script>
        // =============================================
        // 1. PARTICLES BACKGROUND
        // =============================================
        const canvas = document.getElementById('particles-canvas');
        const ctx = canvas.getContext('2d');

        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }
        resizeCanvas();
        window.addEventListener('resize', resizeCanvas);

        const particles = [];
        const particleCount = 80;

        class Particle {
            constructor() {
                this.x = Math.random() * canvas.width;
                this.y = Math.random() * canvas.height;
                this.size = Math.random() * 2 + 0.5;
                this.speedX = (Math.random() - 0.5) * 1;
                this.speedY = (Math.random() - 0.5) * 1;
                this.opacity = Math.random() * 0.5 + 0.2;
            }
            update() {
                this.x += this.speedX;
                this.y += this.speedY;
                if (this.x > canvas.width) this.x = 0;
                if (this.x < 0) this.x = canvas.width;
                if (this.y > canvas.height) this.y = 0;
                if (this.y < 0) this.y = canvas.height;
            }
            draw() {
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
                ctx.fillStyle = `rgba(88, 166, 255, ${this.opacity})`;
                ctx.fill();
            }
        }

        for (let i = 0; i < particleCount; i++) {
            particles.push(new Particle());
        }

        function animateParticles() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            particles.forEach(p => {
                p.update();
                p.draw();
            });

            // Draw connections
            for (let i = 0; i < particles.length; i++) {
                for (let j = i + 1; j < particles.length; j++) {
                    const dx = particles[i].x - particles[j].x;
                    const dy = particles[i].y - particles[j].y;
                    const dist = Math.sqrt(dx * dx + dy * dy);
                    if (dist < 150) {
                        ctx.beginPath();
                        ctx.strokeStyle = `rgba(88, 166, 255, ${0.1 * (1 - dist/150)})`;
                        ctx.lineWidth = 0.5;
                        ctx.moveTo(particles[i].x, particles[i].y);
                        ctx.lineTo(particles[j].x, particles[j].y);
                        ctx.stroke();
                    }
                }
            }
            requestAnimationFrame(animateParticles);
        }
        animateParticles();

        // =============================================
        // 2. TYPING EFFECT
        // =============================================
        const typingText = document.getElementById('typing-text');
        const roles = [
            'Computer Science Student',
            'Full-Stack Developer',
            'AI/ML Enthusiast',
            'Open Source Contributor',
            'Problem Solver'
        ];
        let roleIndex = 0;
        let charIndex = 0;
        let isDeleting = false;
        let typingSpeed = 100;

        function typeEffect() {
            const currentRole = roles[roleIndex];
            if (!isDeleting) {
                typingText.textContent = currentRole.substring(0, charIndex + 1);
                charIndex++;
                if (charIndex === currentRole.length) {
                    isDeleting = true;
                    setTimeout(typeEffect, 2000);
                    return;
                }
                setTimeout(typeEffect, typingSpeed);
            } else {
                typingText.textContent = currentRole.substring(0, charIndex - 1);
                charIndex--;
                if (charIndex === 0) {
                    isDeleting = false;
                    roleIndex = (roleIndex + 1) % roles.length;
                    setTimeout(typeEffect, 300);
                    return;
                }
                setTimeout(typeEffect, typingSpeed / 2);
            }
        }
        typeEffect();

        // =============================================
        // 3. DARK/LIGHT THEME TOGGLE
        // =============================================
        const themeToggle = document.getElementById('themeToggle');
        let isDark = true;

        themeToggle.addEventListener('click', () => {
            isDark = !isDark;
            document.documentElement.setAttribute('data-theme', isDark ? 'dark' : 'light');
            themeToggle.innerHTML = isDark ? '<i class="fas fa-moon"></i>' : '<i class="fas fa-sun"></i>';
            // Update particle colors for theme
            updateParticleColors();
        });

        function updateParticleColors() {
            // Particles auto-update with CSS variable
        }

        // =============================================
        // 4. MOBILE MENU TOGGLE
        // =============================================
        const menuToggle = document.getElementById('menuToggle');
        const navLinks = document.getElementById('navLinks');

        menuToggle.addEventListener('click', () => {
            navLinks.classList.toggle('open');
            const icon = menuToggle.querySelector('i');
            icon.classList.toggle('fa-bars');
            icon.classList.toggle('fa-times');
        });

        // Close menu on link click
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.addEventListener('click', () => {
                navLinks.classList.remove('open');
                const icon = menuToggle.querySelector('i');
                icon.classList.add('fa-bars');
                icon.classList.remove('fa-times');
            });
        });

        // =============================================
        // 5. ACTIVE NAV LINK ON SCROLL
        // =============================================
        const sections = document.querySelectorAll('section[id]');

        window.addEventListener('scroll', () => {
            let current = '';
            sections.forEach(section => {
                const sectionTop = section.offsetTop - 150;
                if (window.scrollY >= sectionTop) {
                    current = section.getAttribute('id');
                }
            });

            document.querySelectorAll('.nav-links a[href^="#"]').forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('href') === `#${current}`) {
                    link.classList.add('active');
                }
            });
        });

        // =============================================
        // 6. SCROLL INDICATOR (Scroll to projects)
        // =============================================
        document.querySelector('.scroll-indicator')?.addEventListener('click', () => {
            document.getElementById('skills').scrollIntoView({ behavior: 'smooth' });
        });

        // =============================================
        // 7. COUNTER ANIMATION FOR ACHIEVEMENTS
        // =============================================
        const counters = document.querySelectorAll('.number');

        const animateCounter = (counter) => {
            const target = parseInt(counter.getAttribute('data-count'));
            const duration = 2000;
            const step = Math.max(1, Math.floor(target / 60));
            let current = 0;

            const updateCounter = () => {
                current += step;
                if (current >= target) {
                    counter.textContent = target + (counter.textContent.includes('+') ? '+' : '');
                    return;
                }
                counter.textContent = current + (counter.textContent.includes('+') ? '+' : '');
                requestAnimationFrame(updateCounter);
            };
            updateCounter();
        };

        // Intersection Observer for counters
        const observerOptions = { threshold: 0.5 };
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    const counter = entry.target;
                    const target = parseInt(counter.getAttribute('data-count'));
                    // Only animate if not already done
                    if (!counter.dataset.animated) {
                        counter.dataset.animated = 'true';
                        animateCounter(counter);
                    }
                }
            });
        }, observerOptions);

        counters.forEach(counter => observer.observe(counter));

        // =============================================
        // 8. CONSOLE WELCOME
        // =============================================
        console.log('%c🚀 Hello, Recruiter!', 'font-size:24px; font-weight:bold; color:#58a6ff;');
        console.log('%cThanks for checking out my portfolio!', 'font-size:16px; color:#8b949e;');
        console.log('%c📧 you@example.com', 'font-size:14px; color:#58a6ff;');
    </script>

</body>
</html>
