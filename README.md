<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Local Business Boost Services | Marketing Consulting</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>
    <style>
        :root {
            --primary: #1a73e8;
            --primary-dark: #1557b0;
            --accent: #00c853;
            --accent-glow: rgba(0, 200, 83, 0.3);
            --gold: #ffc107;
            --bg-dark: #0a0e1a;
            --bg-card: rgba(255, 255, 255, 0.03);
            --text-primary: #ffffff;
            --text-secondary: #a0aec0;
            --glass: rgba(255, 255, 255, 0.05);
            --glass-border: rgba(255, 255, 255, 0.1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: var(--bg-dark);
            color: var(--text-primary);
            overflow-x: hidden;
            min-height: 100vh;
        }

        /* Navigation */
        .navbar {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            z-index: 1000;
            padding: 1.2rem 3rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(10, 14, 26, 0.8);
            backdrop-filter: blur(20px);
            border-bottom: 1px solid var(--glass-border);
            transition: all 0.3s ease;
        }

        .navbar.scrolled {
            padding: 0.8rem 3rem;
            background: rgba(10, 14, 26, 0.95);
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 0.8rem;
            font-weight: 800;
            font-size: 1.3rem;
            color: var(--text-primary);
            text-decoration: none;
        }

        .logo-icon {
            width: 40px;
            height: 40px;
            background: linear-gradient(135deg, var(--primary), var(--accent));
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
            box-shadow: 0 4px 20px rgba(26, 115, 232, 0.4);
        }

        .nav-links {
            display: flex;
            gap: 2.5rem;
            list-style: none;
        }

        .nav-links a {
            color: var(--text-secondary);
            text-decoration: none;
            font-weight: 500;
            font-size: 0.95rem;
            transition: color 0.3s ease;
            position: relative;
        }

        .nav-links a:hover {
            color: var(--text-primary);
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -4px;
            left: 0;
            width: 0;
            height: 2px;
            background: linear-gradient(90deg, var(--primary), var(--accent));
            transition: width 0.3s ease;
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .nav-cta {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: white;
            padding: 0.7rem 1.8rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            font-size: 0.9rem;
            transition: all 0.3s ease;
            box-shadow: 0 4px 20px rgba(26, 115, 232, 0.3);
        }

        .nav-cta:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 30px rgba(26, 115, 232, 0.5);
        }

        /* Hero Section */
        .hero {
            position: relative;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            padding-top: 80px;
        }

        #canvas-container {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 1;
        }

        .hero-content {
            position: relative;
            z-index: 10;
            text-align: center;
            max-width: 900px;
            padding: 0 2rem;
        }

        .rating-badge {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: var(--glass);
            border: 1px solid var(--glass-border);
            padding: 0.5rem 1.2rem;
            border-radius: 50px;
            margin-bottom: 2rem;
            backdrop-filter: blur(10px);
            animation: fadeInUp 0.8s ease 0.2s both;
        }

        .stars {
            color: var(--gold);
            font-size: 1rem;
        }

        .rating-text {
            color: var(--text-secondary);
            font-size: 0.9rem;
            font-weight: 500;
        }

        .hero-title {
            font-size: clamp(2.5rem, 6vw, 5rem);
            font-weight: 900;
            line-height: 1.1;
            margin-bottom: 1.5rem;
            background: linear-gradient(135deg, #ffffff 0%, #a0aec0 50%, #ffffff 100%);
            background-size: 200% auto;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            animation: fadeInUp 0.8s ease 0.4s both, shimmer 3s linear infinite;
        }

        .hero-subtitle {
            font-size: clamp(1rem, 2vw, 1.3rem);
            color: var(--text-secondary);
            line-height: 1.7;
            margin-bottom: 2.5rem;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            animation: fadeInUp 0.8s ease 0.6s both;
        }

        .hero-cta-group {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
            animation: fadeInUp 0.8s ease 0.8s both;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: white;
            padding: 1rem 2.5rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 700;
            font-size: 1rem;
            transition: all 0.3s ease;
            box-shadow: 0 8px 30px rgba(26, 115, 232, 0.4);
            border: none;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(26, 115, 232, 0.6);
        }

        .btn-secondary {
            background: var(--glass);
            color: var(--text-primary);
            padding: 1rem 2.5rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            font-size: 1rem;
            transition: all 0.3s ease;
            border: 1px solid var(--glass-border);
            backdrop-filter: blur(10px);
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
        }

        .btn-secondary:hover {
            background: rgba(255, 255, 255, 0.1);
            border-color: rgba(255, 255, 255, 0.2);
            transform: translateY(-3px);
        }

        /* Floating Cards */
        .floating-cards {
            position: absolute;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 5;
        }

        .float-card {
            position: absolute;
            background: var(--glass);
            border: 1px solid var(--glass-border);
            backdrop-filter: blur(20px);
            border-radius: 20px;
            padding: 1.2rem;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
            animation: float 6s ease-in-out infinite;
        }

        .float-card:nth-child(1) {
            top: 20%;
            left: 8%;
            animation-delay: 0s;
        }

        .float-card:nth-child(2) {
            top: 60%;
            right: 8%;
            animation-delay: -2s;
        }

        .float-card:nth-child(3) {
            bottom: 20%;
            left: 12%;
            animation-delay: -4s;
        }

        .float-card-icon {
            width: 48px;
            height: 48px;
            border-radius: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            margin-bottom: 0.8rem;
        }

        .float-card-title {
            font-weight: 700;
            font-size: 0.95rem;
            margin-bottom: 0.3rem;
        }

        .float-card-desc {
            font-size: 0.8rem;
            color: var(--text-secondary);
        }

        /* Services Section */
        .services {
            position: relative;
            z-index: 10;
            padding: 6rem 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-header {
            text-align: center;
            margin-bottom: 4rem;
        }

        .section-label {
            display: inline-block;
            background: linear-gradient(135deg, rgba(26, 115, 232, 0.2), rgba(0, 200, 83, 0.2));
            color: var(--primary);
            padding: 0.4rem 1.2rem;
            border-radius: 50px;
            font-size: 0.85rem;
            font-weight: 600;
            margin-bottom: 1rem;
            border: 1px solid rgba(26, 115, 232, 0.3);
        }

        .section-title {
            font-size: clamp(2rem, 4vw, 3rem);
            font-weight: 800;
            margin-bottom: 1rem;
        }

        .section-desc {
            color: var(--text-secondary);
            font-size: 1.1rem;
            max-width: 600px;
            margin: 0 auto;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 1.5rem;
        }

        .service-card {
            background: var(--bg-card);
            border: 1px solid var(--glass-border);
            border-radius: 24px;
            padding: 2rem;
            transition: all 0.4s ease;
            position: relative;
            overflow: hidden;
        }

        .service-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, var(--primary), var(--accent));
            transform: scaleX(0);
            transition: transform 0.4s ease;
        }

        .service-card:hover::before {
            transform: scaleX(1);
        }

        .service-card:hover {
            transform: translateY(-8px);
            border-color: rgba(26, 115, 232, 0.3);
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.4);
        }

        .service-icon {
            width: 60px;
            height: 60px;
            border-radius: 18px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            margin-bottom: 1.5rem;
            background: linear-gradient(135deg, rgba(26, 115, 232, 0.2), rgba(0, 200, 83, 0.2));
        }

        .service-title {
            font-size: 1.2rem;
            font-weight: 700;
            margin-bottom: 0.8rem;
        }

        .service-desc {
            color: var(--text-secondary);
            font-size: 0.95rem;
            line-height: 1.6;
        }

        /* Stats Section */
        .stats {
            position: relative;
            z-index: 10;
            padding: 4rem 2rem;
            background: linear-gradient(180deg, transparent, rgba(26, 115, 232, 0.05), transparent);
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 2rem;
            max-width: 1000px;
            margin: 0 auto;
        }

        .stat-item {
            text-align: center;
            padding: 2rem;
        }

        .stat-number {
            font-size: 3rem;
            font-weight: 900;
            background: linear-gradient(135deg, var(--primary), var(--accent));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            line-height: 1;
        }

        .stat-label {
            color: var(--text-secondary);
            margin-top: 0.5rem;
            font-weight: 500;
        }

        /* Contact Bar */
        .contact-bar {
            position: fixed;
            bottom: 2rem;
            left: 50%;
            transform: translateX(-50%);
            z-index: 1000;
            background: var(--glass);
            border: 1px solid var(--glass-border);
            backdrop-filter: blur(20px);
            border-radius: 50px;
            padding: 0.8rem 1.5rem;
            display: flex;
            gap: 1.5rem;
            align-items: center;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.4);
            animation: slideUp 0.8s ease 1.2s both;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            color: var(--text-secondary);
            text-decoration: none;
            font-size: 0.85rem;
            font-weight: 500;
            transition: color 0.3s ease;
        }

        .contact-item:hover {
            color: var(--text-primary);
        }

        .contact-item svg {
            width: 18px;
            height: 18px;
        }

        .contact-divider {
            width: 1px;
            height: 20px;
            background: var(--glass-border);
        }

        .status-dot {
            width: 8px;
            height: 8px;
            background: var(--accent);
            border-radius: 50%;
            animation: pulse 2s ease-in-out infinite;
        }

        /* Footer */
        .footer {
            position: relative;
            z-index: 10;
            padding: 3rem 2rem;
            text-align: center;
            border-top: 1px solid var(--glass-border);
            color: var(--text-secondary);
            font-size: 0.9rem;
        }

        .footer a {
            color: var(--primary);
            text-decoration: none;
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

        @keyframes float {
            0%, 100% {
                transform: translateY(0) rotate(0deg);
            }
            33% {
                transform: translateY(-20px) rotate(2deg);
            }
            66% {
                transform: translateY(10px) rotate(-1deg);
            }
        }

        @keyframes shimmer {
            0% {
                background-position: 0% center;
            }
            100% {
                background-position: 200% center;
            }
        }

        @keyframes pulse {
            0%, 100% {
                opacity: 1;
                transform: scale(1);
            }
            50% {
                opacity: 0.5;
                transform: scale(1.2);
            }
        }

        @keyframes slideUp {
            from {
                opacity: 0;
                transform: translateX(-50%) translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateX(-50%) translateY(0);
            }
        }

        /* Scroll indicator */
        .scroll-indicator {
            position: absolute;
            bottom: 3rem;
            left: 50%;
            transform: translateX(-50%);
            z-index: 10;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 0.5rem;
            animation: fadeInUp 0.8s ease 1s both;
        }

        .scroll-text {
            font-size: 0.75rem;
            color: var(--text-secondary);
            letter-spacing: 2px;
            text-transform: uppercase;
        }

        .scroll-line {
            width: 1px;
            height: 40px;
            background: linear-gradient(to bottom, var(--primary), transparent);
            animation: scrollPulse 2s ease-in-out infinite;
        }

        @keyframes scrollPulse {
            0%, 100% {
                opacity: 0.3;
                transform: scaleY(0.5);
            }
            50% {
                opacity: 1;
                transform: scaleY(1);
            }
        }

        /* Responsive */
        @media (max-width: 768px) {
            .navbar {
                padding: 1rem 1.5rem;
            }
            .nav-links {
                display: none;
            }
            .hero-content {
                padding: 0 1.5rem;
            }
            .float-card {
                display: none;
            }
            .contact-bar {
                flex-wrap: wrap;
                gap: 0.8rem;
                padding: 0.6rem 1rem;
                bottom: 1rem;
            }
            .contact-divider {
                display: none;
            }
        }
    </style>
<base target="_blank">
</head>
<body>

    <!-- Navigation -->
    <nav class="navbar" id="navbar">
        <a href="#" class="logo">
            <div class="logo-icon">📈</div>
            <span>Local Business Boost</span>
        </a>
        <ul class="nav-links">
            <li><a href="#services">Services</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#reviews">Reviews</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
        <a href="tel:+2348125577835" class="nav-cta">Call Now</a>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="hero">
        <div id="canvas-container"></div>

        <div class="floating-cards">
            <div class="float-card">
                <div class="float-card-icon" style="background: linear-gradient(135deg, #4285f4, #34a853);">🗺️</div>
                <div class="float-card-title">Google Maps</div>
                <div class="float-card-desc">Top 3 Ranking</div>
            </div>
            <div class="float-card">
                <div class="float-card-icon" style="background: linear-gradient(135deg, #ea4335, #fbbc05);">⭐</div>
                <div class="float-card-title">5.0 Rating</div>
                <div class="float-card-desc">Verified Reviews</div>
            </div>
            <div class="float-card">
                <div class="float-card-icon" style="background: linear-gradient(135deg, #34a853, #00c853);">📊</div>
                <div class="float-card-title">+300%</div>
                <div class="float-card-desc">Visibility Boost</div>
            </div>
        </div>

        <div class="hero-content">
            <div class="rating-badge">
                <span class="stars">★★★★★</span>
                <span class="rating-text">5.0 (1 Review) · Marketing Consultant</span>
            </div>

            <h1 class="hero-title">
                Dominate Local Search.<br>
                Grow Your Business.
            </h1>

            <p class="hero-subtitle">
                We help local businesses in Akure & across Nigeria rank higher on Google Maps, 
                attract more customers, and build a powerful online presence.
            </p>

            <div class="hero-cta-group">
                <a href="https://wa.me/2348125577835" class="btn-primary" target="_blank">
                    <span>💬</span> Chat on WhatsApp
                </a>
                <a href="#services" class="btn-secondary">
                    <span>🔍</span> Our Services
                </a>
            </div>
        </div>

        <div class="scroll-indicator">
            <span class="scroll-text">Scroll</span>
            <div class="scroll-line"></div>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="services">
        <div class="section-header">
            <div class="section-label">What We Do</div>
            <h2 class="section-title">Services That Drive Results</h2>
            <p class="section-desc">Comprehensive local marketing solutions tailored to put your business on the map — literally.</p>
        </div>

        <div class="services-grid">
            <div class="service-card">
                <div class="service-icon">🏢</div>
                <h3 class="service-title">Google Business Profile Setup</h3>
                <p class="service-desc">Complete setup and verification of your Google Business Profile with optimized categories, descriptions, and contact details.</p>
            </div>

            <div class="service-card">
                <div class="service-icon">⚡</div>
                <h3 class="service-title">Profile Optimization</h3>
                <p class="service-desc">Strategic keyword optimization, high-quality images, Q&A management, and regular posts to maximize your profile's performance.</p>
            </div>

            <div class="service-card">
                <div class="service-icon">🗺️</div>
                <h3 class="service-title">Maps Visibility Improvement</h3>
                <p class="service-desc">Advanced local SEO techniques to push your business into the top 3 Google Maps results for your target keywords.</p>
            </div>

            <div class="service-card">
                <div class="service-icon">📣</div>
                <h3 class="service-title">Local Business Marketing</h3>
                <p class="service-desc">Targeted local advertising, citation building, and directory submissions to strengthen your online authority.</p>
            </div>

            <div class="service-card">
                <div class="service-icon">⭐</div>
                <h3 class="service-title">Review Setup & Guidance</h3>
                <p class="service-desc">Automated review collection systems, response templates, and reputation management strategies to build trust.</p>
            </div>

            <div class="service-card">
                <div class="service-icon">📍</div>
                <h3 class="service-title">Local SEO Strategy</h3>
                <p class="service-desc">Comprehensive local search strategy including on-page SEO, backlink building, and competitor analysis.</p>
            </div>
        </div>
    </section>

    <!-- Stats Section -->
    <section class="stats">
        <div class="stats-grid">
            <div class="stat-item">
                <div class="stat-number" data-target="5">0</div>
                <div class="stat-label">Star Rating</div>
            </div>
            <div class="stat-item">
                <div class="stat-number" data-target="24">0</div>
                <div class="stat-label">Hours Open</div>
            </div>
            <div class="stat-item">
                <div class="stat-number" data-target="100">0</div>
                <div class="stat-label">% Satisfaction</div>
            </div>
            <div class="stat-item">
                <div class="stat-number" data-target="6">0</div>
                <div class="stat-label">Core Services</div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
        <p>📍 Oke-Aro St, Akure 340001, Ondo, Nigeria</p>
        <p style="margin-top: 0.5rem;">Open 24 Hours · <a href="tel:+2348125577835">0812 557 7835</a></p>
    </footer>

    <!-- Contact Bar -->
    <div class="contact-bar">
        <div class="status-dot"></div>
        <a href="tel:+2348125577835" class="contact-item">
            <svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path></svg>
            0812 557 7835
        </a>
        <div class="contact-divider"></div>
        <a href="https://wa.me/2348125577835" class="contact-item" target="_blank">
            <svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"></path></svg>
            WhatsApp
        </a>
        <div class="contact-divider"></div>
        <span class="contact-item">
            <svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
            Open 24/7
        </span>
    </div>

    <script>
        // ============================================
        // THREE.JS 3D HERO ANIMATION
        // ============================================
        const container = document.getElementById('canvas-container');
        const scene = new THREE.Scene();
        const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });

        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
        renderer.setClearColor(0x000000, 0);
        container.appendChild(renderer.domElement);

        camera.position.z = 5;

        // Mouse tracking
        let mouseX = 0;
        let mouseY = 0;
        let targetX = 0;
        let targetY = 0;

        document.addEventListener('mousemove', (e) => {
            mouseX = (e.clientX / window.innerWidth) * 2 - 1;
            mouseY = -(e.clientY / window.innerHeight) * 2 + 1;
        });

        // ============================================
        // PARTICLE SYSTEM - Floating Data Points
        // ============================================
        const particleCount = 800;
        const particleGeometry = new THREE.BufferGeometry();
        const positions = new Float32Array(particleCount * 3);
        const colors = new Float32Array(particleCount * 3);
        const sizes = new Float32Array(particleCount);
        const velocities = [];

        const colorPalette = [
            new THREE.Color(0x1a73e8), // Primary blue
            new THREE.Color(0x00c853), // Accent green
            new THREE.Color(0x4285f4), // Google blue
            new THREE.Color(0x34a853), // Google green
            new THREE.Color(0xffffff), // White
        ];

        for (let i = 0; i < particleCount; i++) {
            const i3 = i * 3;
            positions[i3] = (Math.random() - 0.5) * 20;
            positions[i3 + 1] = (Math.random() - 0.5) * 20;
            positions[i3 + 2] = (Math.random() - 0.5) * 10;

            const color = colorPalette[Math.floor(Math.random() * colorPalette.length)];
            colors[i3] = color.r;
            colors[i3 + 1] = color.g;
            colors[i3 + 2] = color.b;

            sizes[i] = Math.random() * 3 + 1;

            velocities.push({
                x: (Math.random() - 0.5) * 0.01,
                y: (Math.random() - 0.5) * 0.01,
                z: (Math.random() - 0.5) * 0.005
            });
        }

        particleGeometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
        particleGeometry.setAttribute('color', new THREE.BufferAttribute(colors, 3));
        particleGeometry.setAttribute('size', new THREE.BufferAttribute(sizes, 1));

        const particleMaterial = new THREE.PointsMaterial({
            size: 0.05,
            vertexColors: true,
            transparent: true,
            opacity: 0.8,
            blending: THREE.AdditiveBlending,
            sizeAttenuation: true
        });

        const particles = new THREE.Points(particleGeometry, particleMaterial);
        scene.add(particles);

        // ============================================
        // GOOGLE MAPS PIN 3D OBJECT
        // ============================================
        const pinGroup = new THREE.Group();

        // Pin body (cone)
        const pinGeometry = new THREE.ConeGeometry(0.3, 0.8, 32);
        const pinMaterial = new THREE.MeshPhongMaterial({
            color: 0xea4335,
            emissive: 0xea4335,
            emissiveIntensity: 0.2,
            shininess: 100
        });
        const pinBody = new THREE.Mesh(pinGeometry, pinMaterial);
        pinBody.position.y = 0.4;
        pinGroup.add(pinBody);

        // Pin head (sphere)
        const headGeometry = new THREE.SphereGeometry(0.35, 32, 32);
        const headMaterial = new THREE.MeshPhongMaterial({
            color: 0xea4335,
            emissive: 0xea4335,
            emissiveIntensity: 0.3,
            shininess: 100
        });
        const pinHead = new THREE.Mesh(headGeometry, headMaterial);
        pinHead.position.y = 0.9;
        pinGroup.add(pinHead);

        // Inner white dot
        const dotGeometry = new THREE.SphereGeometry(0.12, 16, 16);
        const dotMaterial = new THREE.MeshBasicMaterial({ color: 0xffffff });
        const pinDot = new THREE.Mesh(dotGeometry, dotMaterial);
        pinDot.position.y = 0.95;
        pinGroup.add(pinDot);

        // Shadow
        const shadowGeometry = new THREE.CircleGeometry(0.4, 32);
        const shadowMaterial = new THREE.MeshBasicMaterial({
            color: 0x000000,
            transparent: true,
            opacity: 0.3
        });
        const shadow = new THREE.Mesh(shadowGeometry, shadowMaterial);
        shadow.rotation.x = -Math.PI / 2;
        shadow.position.y = -0.1;
        pinGroup.add(shadow);

        pinGroup.position.set(0, 0, 0);
        scene.add(pinGroup);

        // ============================================
        // ORBITING RINGS
        // ============================================
        const rings = [];
        const ringConfigs = [
            { radius: 2, color: 0x1a73e8, speed: 0.3, tilt: 0.2 },
            { radius: 3, color: 0x00c853, speed: 0.2, tilt: -0.3 },
            { radius: 4, color: 0x4285f4, speed: 0.15, tilt: 0.4 }
        ];

        ringConfigs.forEach((config, i) => {
            const ringGeometry = new THREE.TorusGeometry(config.radius, 0.02, 16, 100);
            const ringMaterial = new THREE.MeshBasicMaterial({
                color: config.color,
                transparent: true,
                opacity: 0.4,
                side: THREE.DoubleSide
            });
            const ring = new THREE.Mesh(ringGeometry, ringMaterial);
            ring.rotation.x = Math.PI / 2 + config.tilt;
            ring.rotation.y = config.tilt;
            scene.add(ring);
            rings.push({ mesh: ring, speed: config.speed, initialTilt: config.tilt });
        });

        // ============================================
        // FLOATING CUBES (Data Blocks)
        // ============================================
        const cubes = [];
        const cubeConfigs = [
            { pos: [-3, 2, -2], color: 0x1a73e8, size: 0.3 },
            { pos: [3, -1, -1], color: 0x00c853, size: 0.25 },
            { pos: [-2, -2, 1], color: 0x4285f4, size: 0.2 },
            { pos: [2.5, 1.5, -3], color: 0x34a853, size: 0.35 },
            { pos: [-3.5, 0, -2], color: 0x1a73e8, size: 0.15 },
            { pos: [3.5, -2, 0], color: 0x00c853, size: 0.2 }
        ];

        cubeConfigs.forEach((config, i) => {
            const geometry = new THREE.BoxGeometry(config.size, config.size, config.size);
            const material = new THREE.MeshPhongMaterial({
                color: config.color,
                emissive: config.color,
                emissiveIntensity: 0.3,
                transparent: true,
                opacity: 0.8
            });
            const cube = new THREE.Mesh(geometry, material);
            cube.position.set(...config.pos);
            scene.add(cube);
            cubes.push({
                mesh: cube,
                initialPos: [...config.pos],
                speed: 0.5 + Math.random() * 0.5,
                offset: Math.random() * Math.PI * 2
            });
        });

        // ============================================
        // LIGHTING
        // ============================================
        const ambientLight = new THREE.AmbientLight(0xffffff, 0.4);
        scene.add(ambientLight);

        const pointLight1 = new THREE.PointLight(0x1a73e8, 1, 20);
        pointLight1.position.set(5, 5, 5);
        scene.add(pointLight1);

        const pointLight2 = new THREE.PointLight(0x00c853, 0.8, 20);
        pointLight2.position.set(-5, -5, 5);
        scene.add(pointLight2);

        const pointLight3 = new THREE.PointLight(0xea4335, 0.6, 15);
        pointLight3.position.set(0, 3, 2);
        scene.add(pointLight3);

        // ============================================
        // CONNECTION LINES (Network Effect)
        // ============================================
        const lineMaterial = new THREE.LineBasicMaterial({
            color: 0x1a73e8,
            transparent: true,
            opacity: 0.15
        });

        const lineGeometry = new THREE.BufferGeometry();
        const linePositions = new Float32Array(300); // 100 lines * 3 coords
        lineGeometry.setAttribute('position', new THREE.BufferAttribute(linePositions, 3));
        const lines = new THREE.LineSegments(lineGeometry, lineMaterial);
        scene.add(lines);

        // ============================================
        // ANIMATION LOOP
        // ============================================
        const clock = new THREE.Clock();

        function animate() {
            requestAnimationFrame(animate);
            const elapsedTime = clock.getElapsedTime();

            // Smooth mouse follow
            targetX += (mouseX - targetX) * 0.05;
            targetY += (mouseY - targetY) * 0.05;

            // Rotate camera slightly based on mouse
            camera.position.x = targetX * 0.5;
            camera.position.y = targetY * 0.3;
            camera.lookAt(0, 0, 0);

            // Animate particles
            const positions = particleGeometry.attributes.position.array;
            for (let i = 0; i < particleCount; i++) {
                const i3 = i * 3;
                positions[i3] += velocities[i].x + Math.sin(elapsedTime * 0.5 + i) * 0.001;
                positions[i3 + 1] += velocities[i].y + Math.cos(elapsedTime * 0.3 + i) * 0.001;
                positions[i3 + 2] += velocities[i].z;

                // Wrap around
                if (Math.abs(positions[i3]) > 10) positions[i3] *= -0.9;
                if (Math.abs(positions[i3 + 1]) > 10) positions[i3 + 1] *= -0.9;
                if (Math.abs(positions[i3 + 2]) > 5) positions[i3 + 2] *= -0.9;
            }
            particleGeometry.attributes.position.needsUpdate = true;

            // Animate pin
            pinGroup.rotation.y = elapsedTime * 0.3;
            pinGroup.position.y = Math.sin(elapsedTime * 1.5) * 0.15;
            pinGroup.scale.setScalar(1 + Math.sin(elapsedTime * 2) * 0.05);

            // Animate rings
            rings.forEach((ring, i) => {
                ring.mesh.rotation.z = elapsedTime * ring.speed;
                ring.mesh.rotation.x = Math.PI / 2 + ring.initialTilt + Math.sin(elapsedTime * 0.2 + i) * 0.1;
            });

            // Animate cubes
            cubes.forEach((cube, i) => {
                cube.mesh.position.y = cube.initialPos[1] + Math.sin(elapsedTime * cube.speed + cube.offset) * 0.5;
                cube.mesh.rotation.x = elapsedTime * cube.speed;
                cube.mesh.rotation.y = elapsedTime * cube.speed * 0.7;
            });

            // Update connection lines
            const linePos = lines.geometry.attributes.position.array;
            let lineIdx = 0;
            for (let i = 0; i < cubes.length && lineIdx < linePos.length - 6; i++) {
                for (let j = i + 1; j < cubes.length && lineIdx < linePos.length - 6; j++) {
                    const dist = cubes[i].mesh.position.distanceTo(cubes[j].mesh.position);
                    if (dist < 5) {
                        linePos[lineIdx++] = cubes[i].mesh.position.x;
                        linePos[lineIdx++] = cubes[i].mesh.position.y;
                        linePos[lineIdx++] = cubes[i].mesh.position.z;
                        linePos[lineIdx++] = cubes[j].mesh.position.x;
                        linePos[lineIdx++] = cubes[j].mesh.position.y;
                        linePos[lineIdx++] = cubes[j].mesh.position.z;
                    }
                }
            }
            // Fill remaining with zeros
            while (lineIdx < linePos.length) {
                linePos[lineIdx++] = 0;
            }
            lines.geometry.attributes.position.needsUpdate = true;

            // Pulse lights
            pointLight1.intensity = 1 + Math.sin(elapsedTime * 2) * 0.3;
            pointLight2.intensity = 0.8 + Math.cos(elapsedTime * 1.5) * 0.2;

            renderer.render(scene, camera);
        }

        animate();

        // ============================================
        // RESIZE HANDLER
        // ============================================
        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });

        // ============================================
        // GSAP SCROLL ANIMATIONS
        // ============================================
        gsap.registerPlugin(ScrollTrigger);

        // Navbar scroll effect
        window.addEventListener('scroll', () => {
            const navbar = document.getElementById('navbar');
            if (window.scrollY > 50) {
                navbar.classList.add('scrolled');
            } else {
                navbar.classList.remove('scrolled');
            }
        });

        // Service cards animation
        gsap.utils.toArray('.service-card').forEach((card, i) => {
            gsap.from(card, {
                scrollTrigger: {
                    trigger: card,
                    start: 'top 85%',
                    toggleActions: 'play none none reverse'
                },
                y: 60,
                opacity: 9,
                duration: 0.6,
                delay: i * 0.1,
                ease: 'power3.out'
            });
        });

        // Stats counter animation
        gsap.utils.toArray('.stat-number').forEach(stat => {
            const target = parseInt(stat.dataset.target);
            gsap.to(stat, {
                scrollTrigger: {
                    trigger: stat,
                    start: 'top 85%',
                    toggleActions: 'play none none reverse'
                },
                innerHTML: target,
                duration: 2,
                snap: { innerHTML: 1 },
                ease: 'power2.out',
                onUpdate: function() {
                    stat.innerHTML = Math.round(this.targets()[0].innerHTML);
                }
            });
        });

        // Smooth scroll for nav links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth', block: 'start' });
                }
            });
        });
    </script>
</body>
</html># law-firm
