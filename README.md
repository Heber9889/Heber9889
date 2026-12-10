<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Heber9889 | Cybernetic Profile</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Rajdhani:wght@300;500;700&family=Share+Tech+Mono&display=swap');

  :root {
    --neon-cyan: #00f3ff;
    --neon-pink: #ff00ff;
    --neon-purple: #bc13fe;
    --neon-green: #0aff0a;
    --dark-bg: #05050a;
    --card-bg: rgba(15, 15, 25, 0.7);
    --glass: rgba(255, 255, 255, 0.05);
    --border-glow: rgba(0, 243, 255, 0.3);
  }

  * {
    box-sizing: border-box;
  }

  body {
    margin: 0;
    padding: 0;
    background: var(--dark-bg);
    color: #e0e0e0;
    font-family: 'Rajdhani', sans-serif;
    line-height: 1.6;
    overflow-x: hidden;
  }

  /* Matriz background sutil */
  .matrix {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    z-index: -1;
    opacity: 0.15;
  }

  /* Container principal */
  .container {
    max-width: 1000px;
    margin: 0 auto;
    padding: 40px 20px;
    position: relative;
    z-index: 1;
  }

  /* Header / Hero */
  .hero {
    text-align: center;
    padding: 80px 20px 60px;
    position: relative;
    background: radial-gradient(circle at center, rgba(0, 243, 255, 0.1) 0%, transparent 60%);
    border-bottom: 1px solid var(--border-glow);
    box-shadow: inset 0 0 50px rgba(0, 243, 255, 0.05);
  }

  .glitch {
    font-family: 'Orbitron', sans-serif;
    font-size: clamp(2.5rem, 8vw, 5rem);
    font-weight: 900;
    color: #fff;
    margin: 0;
    position: relative;
    text-transform: uppercase;
    letter-spacing: 8px;
    animation: glitch 3s infinite;
    line-height: 1;
  }

  .glitch::before,
  .glitch::after {
    content: attr(data-text);
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: var(--dark-bg);
  }

  .glitch::before {
    left: 2px;
    text-shadow: -1px 0 var(--neon-pink);
    clip: rect(24px, 550px, 80px, 0);
    animation: glitch-anim 2s infinite linear alternate-reverse;
  }

  .glitch::after {
    left: -2px;
    text-shadow: -1px 0 var(--neon-cyan);
    clip: rect(110px, 550px, 160px, 0);
    animation: glitch-anim 3s infinite linear alternate-reverse;
  }

  @keyframes glitch {
    0%, 100% { transform: translate(0); }
    20% { transform: translate(-2px, 2px); }
    40% { transform: translate(-2px, -2px); }
    60% { transform: translate(2px, 2px); }
    80% { transform: translate(2px, -2px); }
  }

  @keyframes glitch-anim {
    0% { clip: rect(60px, 9999px, 20px, 0); }
    20% { clip: rect(10px, 9999px, 90px, 0); }
    40% { clip: rect(120px, 9999px, 40px, 0); }
    60% { clip: rect(80px, 9999px, 110px, 0); }
    80% { clip: rect(30px, 9999px, 70px, 0); }
    100% { clip: rect(140px, 9999px, 10px, 0); }
  }

  .subtitle {
    font-family: 'Share Tech Mono', monospace;
    font-size: 1.2rem;
    color: var(--neon-cyan);
    margin-top: 15px;
    letter-spacing: 4px;
    text-transform: uppercase;
    opacity: 0.9;
    animation: pulse 2s infinite alternate;
  }

  @keyframes pulse {
    0% { opacity: 0.6; }
    100% { opacity: 1; }
  }

  .tagline {
    margin-top: 25px;
    font-size: 1.1rem;
    max-width: 700px;
    margin-left: auto;
    margin-right: auto;
    color: #b0b0b0;
    font-style: italic;
  }

  /* Section header */
  .section {
    margin: 60px 0;
  }

  .section-title {
    font-family: 'Orbitron', sans-serif;
    font-size: 1.8rem;
    color: var(--neon-pink);
    margin-bottom: 30px;
    display: flex;
    align-items: center;
    gap: 15px;
    text-transform: uppercase;
    letter-spacing: 3px;
    border-left: 4px solid var(--neon-pink);
    padding-left: 15px;
  }

  .section-title::before {
    content: '';
    display: inline-block;
    width: 20px;
    height: 20px;
    background: var(--neon-pink);
    box-shadow: 0 0 15px var(--neon-pink);
    animation: blink 1s infinite;
  }

  @keyframes blink {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.3; }
  }

  /* Tech stack - Neon badges */
  .tech-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
    gap: 20px;
    margin-top: 20px;
  }

  .tech-badge {
    background: var(--card-bg);
    border: 1px solid var(--glass);
    border-radius: 12px;
    padding: 16px 12px;
    text-align: center;
    font-family: 'Orbitron', sans-serif;
    font-size: 0.85rem;
    font-weight: 700;
    color: var(--neon-cyan);
    text-transform: uppercase;
    letter-spacing: 1px;
    transition: all 0.3s ease;
    position: relative;
    overflow: hidden;
    cursor: default;
  }

  .tech-badge::before {
    content: '';
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba(0,243,255,0.2), transparent);
    transition: 0.5s;
  }

  .tech-badge:hover {
    border-color: var(--neon-cyan);
    box-shadow: 0 0 20px rgba(0, 243, 255, 0.3);
    transform: translateY(-5px);
    color: #fff;
  }

  .tech-badge:hover::before {
    left: 100%;
  }

  .tech-badge.ai { color: var(--neon-purple); }
  .tech-badge.ai:hover { border-color: var(--neon-purple); box-shadow: 0 0 20px rgba(188, 19, 254, 0.3); }

  /* Learning section */
  .learning-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 25px;
    margin-top: 30px;
  }

  .learning-card {
    background: var(--card-bg);
    border: 1px solid var(--glass);
    border-radius: 16px;
    padding: 25px;
    position: relative;
    overflow: hidden;
    transition: all 0.4s ease;
    backdrop-filter: blur(10px);
  }

  .learning-card::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    width: 4px;
    height: 100%;
    background: linear-gradient(180deg, var(--neon-pink), var(--neon-cyan));
  }

  .learning-card:hover {
    border-color: var(--neon-cyan);
    box-shadow: 0 0 30px rgba(0, 243, 255, 0.15);
    transform: translateY(-8px);
  }

  .learning-card h3 {
    font-family: 'Orbitron', sans-serif;
    margin-top: 0;
    font-size: 1.3rem;
    color: #fff;
    margin-bottom: 10px;
  }

  .learning-card p {
    font-size: 0.95rem;
    color: #c0c0c0;
    margin: 0;
  }

  .learning-card .progress {
    margin-top: 15px;
    height: 6px;
    background: rgba(255,255,255,0.1);
    border-radius: 3px;
    overflow: hidden;
  }

  .learning-card .progress-bar {
    height: 100%;
    background: linear-gradient(90deg, var(--neon-pink), var(--neon-cyan));
    border-radius: 3px;
    width: 0;
    animation: fillProgress 2s ease forwards;
  }

  @keyframes fillProgress {
    to { width: var(--pct); }
  }

  /* Projects */
  .projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 30px;
    margin-top: 30px;
  }

  .project-card {
    background: var(--card-bg);
    border: 1px solid var(--glass);
    border-radius: 16px;
    padding: 25px;
    position: relative;
    overflow: hidden;
    transition: all 0.4s ease;
    backdrop-filter: blur(10px);
  }

  .project-card::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: linear-gradient(45deg, transparent, rgba(0,243,255,0.03), transparent);
    opacity: 0;
    transition: opacity 0.3s;
  }

  .project-card:hover::before {
    opacity: 1;
  }

  .project-card:hover {
    border-color: var(--neon-cyan);
    box-shadow: 0 0 40px rgba(0, 243, 255, 0.2);
    transform: translateY(-10px);
  }

  .project-card h3 {
    font-family: 'Orbitron', sans-serif;
    margin: 0 0 10px;
    font-size: 1.2rem;
    color: var(--neon-cyan);
  }

  .project-card p {
    font-size: 0.95rem;
    color: #c0c0c0;
    margin: 0 0 15px;
  }

  .project-links {
    display: flex;
    gap: 15px;
  }

  .project-link {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 8px 16px;
    background: rgba(0, 243, 255, 0.1);
    border: 1px solid var(--neon-cyan);
    border-radius: 8px;
    color: var(--neon-cyan);
    text-decoration: none;
    font-family: 'Orbitron', sans-serif;
    font-size: 0.8rem;
    font-weight: 700;
    text-transform: uppercase;
    transition: all 0.3s;
  }

  .project-link:hover {
    background: var(--neon-cyan);
    color: #000;
    box-shadow: 0 0 20px var(--neon-cyan);
  }

  /* Stats */
  .stats {
    display: flex;
    justify-content: center;
    gap: 40px;
    margin: 50px 0;
    flex-wrap: wrap;
  }

  .stat-item {
    text-align: center;
    min-width: 120px;
  }

  .stat-number {
    font-family: 'Orbitron', sans-serif;
    font-size: 2.5rem;
    font-weight: 900;
    color: var(--neon-pink);
    display: block;
    text-shadow: 0 0 20px var(--neon-pink);
  }

  .stat-label {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.8rem;
    color: #888;
    text-transform: uppercase;
    letter-spacing: 2px;
    margin-top: 8px;
  }

  /* Contact */
  .contact {
    text-align: center;
    margin-top: 60px;
    padding: 40px;
    background: var(--card-bg);
    border-radius: 20px;
    border: 1px solid var(--glass);
    backdrop-filter: blur(15px);
  }

  .contact h2 {
    font-family: 'Orbitron', sans-serif;
    color: var(--neon-purple);
    margin-top: 0;
  }

  .contact-links {
    display: flex;
    justify-content: center;
    gap: 25px;
    margin-top: 25px;
    flex-wrap: wrap;
  }

  .contact-link {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    padding: 12px 24px;
    background: rgba(188, 19, 254, 0.1);
    border: 1px solid var(--neon-purple);
    border-radius: 50px;
    color: var(--neon-purple);
    text-decoration: none;
    font-family: 'Orbitron', sans-serif;
    font-weight: 700;
    font-size: 0.9rem;
    transition: all 0.3s;
  }

  .contact-link:hover {
    background: var(--neon-purple);
    color: #000;
    box-shadow: 0 0 25px var(--neon-purple);
  }

  /* Footer */
  .footer {
    text-align: center;
    padding: 40px 20px;
    color: #555;
    font-size: 0.85rem;
    border-top: 1px solid var(--glass);
    font-family: 'Share Tech Mono', monospace;
  }

  .warning {
    margin-top: 30px;
    padding: 15px;
    background: rgba(255, 0, 0, 0.1);
    border: 1px dashed rgba(255, 0, 0, 0.3);
    border-radius: 8px;
    color: #ff6b6b;
    font-size: 0.85rem;
    text-align: center;
    animation: warning-pulse 2s infinite;
  }

  @keyframes warning-pulse {
    0%, 100% { opacity: 0.8; }
    50% { opacity: 1; }
  }

  /* Responsive */
  @media (max-width: 768px) {
    .container { padding: 20px 15px; }
    .hero { padding: 50px 15px 40px; }
    .glitch { letter-spacing: 4px; }
    .stats { gap: 25px; }
  }
</style>
</head>
<body>

<div class="matrix" aria-hidden="true"></div>

<div class="container">
  <!-- Hero -->
  <header class="hero">
    <h1 class="glitch" data-text="HEBER9889">HEBER9889</h1>
    <p class="subtitle">CYBERNETIC SECURITY RESEARCHER</p>
    <p class="tagline">Explorando redes neurais e inteligência artificial aplicada a pentest. Automação, invasão ética e código que aprende sozinho.</p>
  </header>

  <!-- Tech Stack -->
  <section class="section">
    <h2 class="section-title">⚡ Tech Stack</h2>
    <div class="tech-grid">
      <div class="tech-badge">Python</div>
      <div class="tech-badge">Bash</div>
      <div class="tech-badge">Git</div>
      <div class="tech-badge">Scapy</div>
      <div class="tech-badge ai">Redes Neurais</div>
      <div class="tech-badge ai">Machine Learning</div>
      <div class="tech-badge ai">IA + Pentest</div>
      <div class="tech-badge">Linux</div>
      <div class="tech-badge">VS Code</div>
    </div>
  </section>

  <!-- Learning -->
  <section class="section">
    <h2 class="section-title">🧠 Atualmente Aprendendo</h2>
    <div class="learning-grid">
      <div class="learning-card">
        <h3>Redes Neurais & Deep Learning</h3>
        <p>Estudo de arquiteturas neurais, backpropagation e redes neurais artificiais para reconhecimento de padrões e automação.</p>
        <div class="progress"><div class="progress-bar" style="--pct: 45%"></div></div>
      </div>
      <div class="learning-card">
        <h3>IA para Pentest</h3>
        <p>Aplicação de machine learning em testes de invasão: detecção de vulnerabilidades, automação de reconhecimento e exploração inteligente.</p>
        <div class="progress"><div class="progress-bar" style="--pct: 30%"></div></div>
      </div>
      <div class="learning-card">
        <h3>Scapy & Redes</h3>
        <p>Manipulação de pacotes, varredura de rede, sniffing e construção de ferramentas customizadas de segurança em Python.</p>
        <div class="progress"><div class="progress-bar" style="--pct: 60%"></div></div>
      </div>
    </div>
  </section>

  <!-- Projects -->
  <section class="section">
    <h2 class="section-title">🚀 Projetos</h2>
    <div class="projects-grid">
      <div class="project-card">
        <h3>📡 Wi-Fi Scanner</h3>
        <p>Scanner de redes Wi-Fi escrito em Python, com testes automatizados e utilitários para análise de sinais e dispositivos próximos.</p>
        <div class="project-links">
          <a href="https://github.com/Heber9889/wifi-scanner" class="project-link">Ver repositório →</a>
        </div>
      </div>
      <div class="project-card">
        <h3>🔬 IA Pentest Lab</h3>
        <p>Experimentos de inteligência artificial aplicada a segurança ofensiva. Redes neurais para detecção de anomalias e automação de varredura.</p>
        <div class="project-links">
          <a href="#" class="project-link">Em breve →</a>
        </div>
      </div>
    </div>
  </section>

  <!-- Stats -->
  <section class="section">
    <div class="stats">
      <div class="stat-item">
        <span class="stat-number">0+</span>
        <span class="stat-label">Repositórios</span>
      </div>
      <div class="stat-item">
        <span class="stat-number">1</span>
        <span class="stat-label">Foco: IA + Pentest</span>
      </div>
      <div class="stat-item">
        <span class="stat-number">∞</span>
        <span class="stat-label">Curiosidade</span>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section class="section">
    <div class="contact">
      <h2>📡 Conecte-se</h2>
      <div class="contact-links">
        <a href="https://github.com/Heber9889" class="contact-link">GitHub</a>
        <a href="mailto:heber9889@gmail.com" class="contact-link">E-mail</a>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <div class="footer">
    <p>HEBER9889 · CYBERNETIC PROFILE · 2026</p>
    <p>Sistema operativo · Status: Online · Criptografia ativa</p>
  </div>

  <div class="warning">
    ⚠️ AVISO: Todos os estudos de segurança são realizados em ambientes próprios e com autorização, seguindo práticas éticas de pentest.
  </div>
</div>

</body>
</html>
