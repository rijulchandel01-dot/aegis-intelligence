<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aegis Intelligence | Decision Intelligence for Critical Infrastructure</title>
    <meta name="description" content="AI-powered decision intelligence platform helping critical infrastructure operators predict risks, optimize maintenance, and improve safety.">
    
    <!-- Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800&display=swap" rel="stylesheet">

    <style>
        :root {
            --bg-main: #0f172a;
            --bg-card: rgba(30, 41, 59, 0.7);
            --accent: #0ea5e9;
            --accent-glow: #38bdf8;
            --text-primary: #f8fafc;
            --text-secondary: #94a3b8;
            --border: rgba(255, 255, 255, 0.1);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
        }

        body {
            background-color: var(--bg-main);
            color: var(--text-primary);
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* Container */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 24px;
        }

        /* Navigation */
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 30px 0;
            border-bottom: 1px solid var(--border);
        }

        .logo {
            font-size: 1.4rem;
            font-weight: 800;
            letter-spacing: -0.5px;
            color: var(--text-primary);
        }

        .logo span {
            color: var(--accent);
        }

        .nav-btn {
            background: rgba(14, 165, 233, 0.15);
            color: var(--accent-glow);
            border: 1px solid rgba(14, 165, 233, 0.3);
            padding: 10px 20px;
            border-radius: 8px;
            font-weight: 600;
            text-decoration: none;
            transition: all 0.3s ease;
        }

        .nav-btn:hover {
            background: var(--accent);
            color: #fff;
        }

        /* Hero Section */
        .hero {
            padding: 100px 0 60px;
            text-align: center;
            position: relative;
        }

        .badge {
            display: inline-block;
            padding: 6px 16px;
            background: rgba(14, 165, 233, 0.1);
            border: 1px solid rgba(14, 165, 233, 0.3);
            color: var(--accent-glow);
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
            margin-bottom: 24px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .hero h1 {
            font-size: 3.5rem;
            font-weight: 800;
            letter-spacing: -1.5px;
            line-height: 1.15;
            margin-bottom: 20px;
            background: linear-gradient(135deg, #ffffff 0%, #38bdf8 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hero p {
            font-size: 1.25rem;
            color: var(--text-secondary);
            max-width: 780px;
            margin: 0 auto 40px;
        }

        .cta-btn {
            display: inline-block;
            background: var(--accent);
            color: #fff;
            font-size: 1.1rem;
            font-weight: 700;
            padding: 16px 36px;
            border-radius: 10px;
            text-decoration: none;
            box-shadow: 0 10px 25px -5px rgba(14, 165, 233, 0.4);
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }

        .cta-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 15px 30px -5px rgba(14, 165, 233, 0.6);
        }

        /* Features Section */
        .features {
            padding: 80px 0;
        }

        .section-title {
            text-align: center;
            margin-bottom: 60px;
        }

        .section-title h2 {
            font-size: 2.2rem;
            font-weight: 800;
            margin-bottom: 10px;
        }

        .section-title p {
            color: var(--text-secondary);
        }

        .grid-3 {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 24px;
        }

        .card {
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 16px;
            padding: 32px;
            transition: border-color 0.3s ease;
        }

        .card:hover {
            border-color: var(--accent);
        }

        .card-icon {
            font-size: 2rem;
            margin-bottom: 16px;
        }

        .card h3 {
            font-size: 1.3rem;
            margin-bottom: 12px;
        }

        .card p {
            color: var(--text-secondary);
            font-size: 0.95rem;
        }

        /* Stats Section */
        .stats {
            background: rgba(30, 41, 59, 0.4);
            border-y: 1px solid var(--border);
            padding: 60px 0;
            margin: 60px 0;
        }

        .grid-4 {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 20px;
            text-align: center;
        }

        .stat-num {
            font-size: 2.8rem;
            font-weight: 800;
            color: var(--accent-glow);
        }

        .stat-desc {
            font-size: 0.9rem;
            color: var(--text-secondary);
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        /* Footer */
        footer {
            padding: 40px 0;
            border-top: 1px solid var(--border);
            text-align: center;
            color: var(--text-secondary);
            font-size: 0.9rem;
        }

        @media (max-width: 768px) {
            .hero h1 { font-size: 2.5rem; }
            .hero p { font-size: 1rem; }
        }
    </style>
</head>
<body>

    <!-- Header / Nav -->
    <div class="container">
        <nav>
            <div class="logo">AEGIS <span>INTELLIGENCE</span></div>
            <a href="mailto:contact@aegisintelligence.ai?subject=Enterprise Pilot Inquiry" class="nav-btn">Contact Us</a>
        </nav>
    </div>

    <!-- Hero Section -->
    <header class="hero">
        <div class="container">
            <span class="badge">Next-Gen Industrial AI</span>
            <h1>Decision Intelligence for<br>Critical Infrastructure</h1>
            <p>Predict operational risks, optimize maintenance schedules, and improve safety across energy, manufacturing, and transportation networks by unifying siloed enterprise data.</p>
            <a href="mailto:contact@aegisintelligence.ai?subject=Enterprise Pilot Request" class="cta-btn">Request Enterprise Pilot</a>
        </div>
    </header>

    <!-- Stats Banner -->
    <section class="stats">
        <div class="container">
            <div class="grid-4">
                <div>
                    <div class="stat-num">30%</div>
                    <div class="stat-desc">Downtime Reduction</div>
                </div>
                <div>
                    <div class="stat-num">10x</div>
                    <div class="stat-desc">Faster Risk Identification</div>
                </div>
                <div>
                    <div class="stat-num">100%</div>
                    <div class="stat-desc">Non-Invasive Deployment</div>
                </div>
                <div>
                    <div class="stat-num">GCC</div>
                    <div class="stat-desc">Target Launch Market</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Core Features -->
    <section class="features">
        <div class="container">
            <div class="section-title">
                <h2>Built for Complex Industrial Ecosystems</h2>
                <p>Aegis acts as the decision intelligence layer sitting above your existing ERP, EAM, and IoT systems.</p>
            </div>

            <div class="grid-3">
                <div class="card">
                    <div class="card-icon">⚡</div>
                    <h3>Predictive Maintenance</h3>
                    <p>Advanced machine learning models identify subtle sensor anomalies to forecast equipment failures weeks before costly downtime occurs.</p>
                </div>
                <div class="card">
                    <div class="card-icon">🧠</div>
                    <h3>Enterprise AI Knowledge</h3>
                    <p>Generative AI assistant trained on your maintenance manuals, compliance protocols, and operational logs to deliver instant field guidance.</p>
                </div>
                <div class="card">
                    <div class="card-icon">📊</div>
                    <h3>Executive Dashboards</h3>
                    <p>Real-time risk scoring across global assets, giving leadership a unified view of operational health, safety compliance, and financial risks.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <p>© 2026 Aegis Intelligence. Abu Dhabi, UAE (ADGM Setup in Progress). All rights reserved.</p>
        </div>
    </footer>

</body>
</html>
