<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Krafton Host | Premium Minecraft & Game Server Hosting</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@600;700;800&family=Rajdhani:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-dark: #090605;
      --bg-panel: rgba(20, 13, 10, 0.78);
      --orange-glow: #ff8c2b;
      --orange-bright: #ffb347;
      --orange-deep: #d95d10;
      --border-dim: rgba(255, 140, 43, 0.35);
      --text-main: #ffffff;
      --text-muted: #c9b8aa;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background-color: var(--bg-dark);
      color: var(--text-main);
      font-family: 'Rajdhani', sans-serif;
      min-height: 100vh;
      overflow-x: hidden;
      background-image:
        radial-gradient(circle at 18% 20%, rgba(255, 120, 20, 0.22) 0%, transparent 45%),
        radial-gradient(circle at 85% 15%, rgba(255, 160, 60, 0.16) 0%, transparent 40%),
        radial-gradient(circle at 50% 85%, rgba(217, 93, 16, 0.18) 0%, transparent 50%),
        linear-gradient(135deg, #070504 0%, #140b06 50%, #090605 100%);
      background-attachment: fixed;
    }

    #particles {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      z-index: 0;
      pointer-events: none;
    }

    .container {
      position: relative;
      z-index: 1;
      max-width: 1360px;
      margin: 0 auto;
      padding: 32px 24px 28px;
    }

    /* Main Layout */
    .hero-grid {
      display: grid;
      grid-template-columns: 300px 1fr;
      gap: 32px;
      align-items: start;
    }

    /* LEFT SIDEBAR */
    .sidebar {
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 14px;
      animation: fadeDown 0.7s ease forwards;
    }

    .logo-icon {
      width: 64px;
      height: 64px;
      border-radius: 14px;
      border: 2px solid var(--orange-glow);
      background: radial-gradient(circle, rgba(255,140,43,0.28), rgba(15,8,4,0.9));
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 0 24px rgba(255, 140, 43, 0.45);
      transition: transform 0.35s ease;
      flex-shrink: 0;
    }

    .brand:hover .logo-icon {
      transform: rotate(8deg) scale(1.06);
    }

    .brand-text h1 {
      font-family: 'Orbitron', sans-serif;
      font-size: 1.7rem;
      line-height: 1.08;
      letter-spacing: 1px;
      color: var(--orange-bright);
      text-shadow: 0 0 18px rgba(255, 140, 43, 0.5);
    }

    .brand-text span {
      display: block;
      font-size: 0.78rem;
      letter-spacing: 2.5px;
      color: var(--text-muted);
      margin-top: 4px;
      text-transform: uppercase;
    }

    .node-card {
      background: var(--bg-panel);
      border: 1px solid var(--border-dim);
      border-radius: 14px;
      padding: 14px 16px;
      display: flex;
      align-items: center;
      gap: 12px;
      backdrop-filter: blur(10px);
      box-shadow: 0 8px 25px rgba(0, 0, 0, 0.45);
      transition: all 0.3s ease;
      cursor: pointer;
    }

    .node-card:hover {
      border-color: var(--orange-bright);
      box-shadow: 0 0 20px rgba(255, 140, 43, 0.25);
      transform: translateY(-2px);
    }

    .flag-fr {
      width: 34px;
      height: 34px;
      border-radius: 50%;
      overflow: hidden;
      display: flex;
      flex-shrink: 0;
      border: 1.5px solid rgba(255,255,255,0.4);
    }
    .flag-fr div { flex: 1; }
    .flag-fr .blue { background: #0055A4; }
    .flag-fr .white { background: #fff; }
    .flag-fr .red { background: #EF4135; }

    .node-info h3 {
      font-family: 'Orbitron', sans-serif;
      font-size: 0.9rem;
      letter-spacing: 0.8px;
      color: #fff;
    }

    .node-info p {
      font-size: 0.74rem;
      color: var(--text-muted);
      text-transform: uppercase;
      letter-spacing: 0.4px;
    }

    .features-box {
      background: var(--bg-panel);
      border: 1px solid var(--border-dim);
      border-radius: 16px;
      padding: 18px;
      display: flex;
      flex-direction: column;
      gap: 18px;
      backdrop-filter: blur(10px);
    }

    .feature-item {
      display: flex;
      align-items: center;
      gap: 14px;
      transition: transform 0.25s ease;
    }

    .feature-item:hover {
      transform: translateX(6px);
    }

    .feature-icon {
      width: 44px;
      height: 44px;
      border-radius: 10px;
      background: rgba(255, 140, 43, 0.14);
      border: 1px solid rgba(255, 140, 43, 0.45);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.25rem;
      flex-shrink: 0;
    }

    .feature-item h4 {
      font-size: 1.05rem;
      font-weight: 700;
      color: #fff;
    }

    .feature-item p {
      font-size: 0.82rem;
      color: var(--text-muted);
    }

    .supported-games {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      padding-top: 10px;
      border-top: 1px solid rgba(255, 140, 43, 0.2);
      font-size: 0.78rem;
      font-weight: 700;
      letter-spacing: 0.8px;
      color: var(--text-muted);
      text-transform: uppercase;
    }

    .supported-games span {
      padding: 4px 10px;
      border-radius: 6px;
      background: rgba(255, 255, 255, 0.05);
      border: 1px solid rgba(255, 140, 43, 0.25);
    }

    /* RIGHT SECTION: PLANS */
    .plans-section {
      display: flex;
      flex-direction: column;
      gap: 22px;
      min-width: 0;
    }

    .section-header {
      animation: fadeDown 0.8s ease forwards;
    }

    .section-header .subtitle {
      font-size: 0.88rem;
      letter-spacing: 3px;
      color: var(--text-muted);
      text-transform: uppercase;
    }

    .section-header h2 {
      font-family: 'Orbitron', sans-serif;
      font-size: 1.95rem;
      letter-spacing: 1.2px;
      margin-top: 4px;
    }

    .section-header h2 span {
      color: var(--orange-bright);
      text-shadow: 0 0 18px rgba(255, 140, 43, 0.45);
    }

    /* FIXED 3x2 WIDE PRICING GRID */
    .plans-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 18px;
    }

    .plan-card {
      position: relative;
      background: linear-gradient(180deg, rgba(28, 17, 11, 0.85) 0%, rgba(13, 8, 6, 0.94) 100%);
      border: 1px solid var(--border-dim);
      border-radius: 16px;
      padding: 30px 20px 22px;
      text-align: center;
      display: flex;
      flex-direction: column;
      align-items: center;
      backdrop-filter: blur(12px);
      transition: transform 0.35s cubic-bezier(0.2, 0.8, 0.2, 1), box-shadow 0.35s ease, border-color 0.35s ease;
      overflow: hidden;
    }

    .plan-card::before {
      content: '';
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at 50% 0%, rgba(255, 140, 43, 0.18), transparent 65%);
      opacity: 0;
      transition: opacity 0.35s ease;
      pointer-events: none;
    }

    .plan-card:hover {
      transform: translateY(-6px);
      border-color: var(--orange-bright);
      box-shadow: 0 14px 32px rgba(0, 0, 0, 0.6), 0 0 26px rgba(255, 140, 43, 0.32);
    }

    .plan-card:hover::before {
      opacity: 1;
    }

    .plan-card.popular {
      border: 2px solid var(--orange-glow);
      box-shadow: 0 0 28px rgba(255, 140, 43, 0.3);
      background: linear-gradient(180deg, rgba(50, 26, 12, 0.9) 0%, rgba(18, 10, 6, 0.96) 100%);
    }

    .plan-card.popular:hover {
      box-shadow: 0 16px 38px rgba(0, 0, 0, 0.65), 0 0 36px rgba(255, 140, 43, 0.5);
    }

    .popular-badge {
      position: absolute;
      top: 0;
      left: 50%;
      transform: translateX(-50%);
      background: linear-gradient(90deg, var(--orange-deep), var(--orange-bright));
      color: #090605;
      font-family: 'Orbitron', sans-serif;
      font-size: 0.66rem;
      font-weight: 800;
      padding: 5px 14px;
      border-radius: 0 0 10px 10px;
      letter-spacing: 0.8px;
      white-space: nowrap;
      box-shadow: 0 4px 12px rgba(255, 140, 43, 0.45);
    }

    .ram-badge {
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 1.2px;
      color: var(--orange-bright);
      border: 1px solid rgba(255, 140, 43, 0.5);
      background: rgba(255, 140, 43, 0.12);
      padding: 3px 12px;
      border-radius: 6px;
      margin-top: 6px;
      margin-bottom: 10px;
    }

    .plan-ram {
      font-family: 'Orbitron', sans-serif;
      font-size: 1.55rem;
      font-weight: 800;
      color: #fff;
      margin-bottom: 16px;
      white-space: nowrap;
    }

    .spec-list {
      width: 100%;
      display: flex;
      flex-direction: column;
      gap: 10px;
      margin-bottom: 20px;
      font-size: 1rem;
      font-weight: 600;
      color: #e8ddd4;
      border-top: 1px solid rgba(255, 140, 43, 0.18);
      border-bottom: 1px solid rgba(255, 140, 43, 0.18);
      padding: 14px 0;
    }

    .spec-item {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      white-space: nowrap;
    }

    .price {
      font-family: 'Orbitron', sans-serif;
      font-size: 1.7rem;
      font-weight: 800;
      color: #fff;
      margin-bottom: 18px;
      white-space: nowrap;
    }

    .price span {
      font-family: 'Rajdhani', sans-serif;
      font-size: 0.95rem;
      font-weight: 500;
      color: var(--text-muted);
    }

    /* Animated Button with Ripple */
    .btn-order {
      position: relative;
      width: 100%;
      padding: 12px 16px;
      border-radius: 999px;
      border: 1.5px solid var(--orange-glow);
      background: rgba(255, 140, 43, 0.1);
      color: #fff;
      font-family: 'Orbitron', sans-serif;
      font-size: 0.78rem;
      font-weight: 700;
      letter-spacing: 0.8px;
      cursor: pointer;
      overflow: hidden;
      white-space: nowrap;
      transition: all 0.3s ease;
    }

    .btn-order:hover {
      background: linear-gradient(90deg, var(--orange-deep), var(--orange-bright));
      color: #090605;
      box-shadow: 0 0 20px rgba(255, 140, 43, 0.6);
    }

    .btn-order:active {
      transform: scale(0.96);
    }

    .plan-card.popular .btn-order {
      background: linear-gradient(90deg, var(--orange-deep), var(--orange-bright));
      color: #090605;
    }

    .ripple {
      position: absolute;
      border-radius: 50%;
      background: rgba(255, 255, 255, 0.55);
      transform: scale(0);
      animation: rippleAnim 0.6s linear;
      pointer-events: none;
    }

    @keyframes rippleAnim {
      to {
        transform: scale(4);
        opacity: 0;
      }
    }

    /* BOTTOM BAR */
    .bottom-bar {
      margin-top: 32px;
      background: var(--bg-panel);
      border: 1px solid var(--border-dim);
      border-radius: 16px;
      padding: 18px 24px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 20px;
      backdrop-filter: blur(12px);
    }

    .trust-items {
      display: flex;
      flex-wrap: wrap;
      gap: 24px;
    }

    .trust-item {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .trust-item .icon {
      font-size: 1.3rem;
      color: var(--orange-bright);
    }

    .trust-item h5 {
      font-size: 0.95rem;
      font-weight: 700;
    }

    .trust-item p {
      font-size: 0.78rem;
      color: var(--text-muted);
    }

    .cta-box {
      display: flex;
      align-items: center;
      gap: 18px;
      flex-wrap: wrap;
    }

    .cta-text h4 {
      font-family: 'Orbitron', sans-serif;
      font-size: 1rem;
      color: #fff;
    }

    .cta-text p {
      font-size: 0.8rem;
      color: var(--orange-bright);
      letter-spacing: 0.5px;
    }

    .btn-join {
      position: relative;
      overflow: hidden;
      padding: 13px 26px;
      border-radius: 999px;
      border: none;
      background: linear-gradient(90deg, var(--orange-deep), var(--orange-bright));
      color: #090605;
      font-family: 'Orbitron', sans-serif;
      font-size: 0.82rem;
      font-weight: 800;
      letter-spacing: 1px;
      cursor: pointer;
      white-space: nowrap;
      box-shadow: 0 0 24px rgba(255, 140, 43, 0.45);
      transition: transform 0.25s ease, box-shadow 0.25s ease;
    }

    .btn-join:hover {
      transform: scale(1.05);
      box-shadow: 0 0 32px rgba(255, 140, 43, 0.75);
    }

    /* FOOTER COPYRIGHT */
    .copyright-footer {
      text-align: center;
      margin-top: 22px;
      font-family: 'Orbitron', sans-serif;
      font-size: 0.72rem;
      letter-spacing: 1.8px;
      color: rgba(201, 184, 170, 0.72);
    }

    /* MODALS */
    .modal-overlay {
      position: fixed;
      inset: 0;
      background: rgba(5, 3, 2, 0.84);
      backdrop-filter: blur(8px);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 100;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.3s ease;
      padding: 16px;
    }

    .modal-overlay.active {
      opacity: 1;
      pointer-events: all;
    }

    .modal-box {
      width: 100%;
      max-width: 440px;
      background: linear-gradient(160deg, #1d120c, #0c0705);
      border: 1.5px solid var(--orange-glow);
      border-radius: 20px;
      padding: 28px;
      box-shadow: 0 0 45px rgba(255, 140, 43, 0.35);
      transform: scale(0.85) translateY(20px);
      transition: transform 0.35s cubic-bezier(0.2, 0.8, 0.2, 1);
      position: relative;
    }

    .modal-overlay.active .modal-box {
      transform: scale(1) translateY(0);
    }

    .modal-close {
      position: absolute;
      top: 14px;
      right: 18px;
      background: none;
      border: none;
      color: var(--text-muted);
      font-size: 1.7rem;
      cursor: pointer;
      transition: color 0.2s, transform 0.2s;
    }

    .modal-close:hover {
      color: var(--orange-bright);
      transform: rotate(90deg);
    }

    .modal-box h3 {
      font-family: 'Orbitron', sans-serif;
      color: var(--orange-bright);
      font-size: 1.3rem;
      margin-bottom: 6px;
    }

    .modal-summary {
      background: rgba(255, 140, 43, 0.1);
      border: 1px solid rgba(255, 140, 43, 0.3);
      border-radius: 10px;
      padding: 12px 14px;
      margin: 14px 0 18px;
      font-size: 1rem;
      font-weight: 600;
    }

    .modal-box label {
      display: block;
      font-size: 0.85rem;
      color: var(--text-muted);
      margin-bottom: 6px;
    }

    .modal-box input, .modal-box select {
      width: 100%;
      padding: 10px 12px;
      border-radius: 8px;
      border: 1px solid var(--border-dim);
      background: rgba(0, 0, 0, 0.55);
      color: #fff;
      font-family: 'Rajdhani', sans-serif;
      font-size: 1rem;
      margin-bottom: 14px;
      outline: none;
    }

    .modal-box input:focus, .modal-box select:focus {
      border-color: var(--orange-bright);
    }

    /* SOCIAL MENU BUTTONS (JOIN KRAFTON HOST) */
    .social-links {
      display: flex;
      flex-direction: column;
      gap: 14px;
      margin-top: 20px;
    }

    .social-btn {
      position: relative;
      overflow: hidden;
      display: flex;
      align-items: center;
      gap: 16px;
      padding: 15px 18px;
      border-radius: 14px;
      text-decoration: none;
      color: #fff;
      font-family: 'Orbitron', sans-serif;
      font-weight: 700;
      font-size: 0.92rem;
      letter-spacing: 0.8px;
      transition: transform 0.25s ease, box-shadow 0.25s ease;
    }

    .social-btn:hover {
      transform: translateY(-3px) scale(1.02);
    }

    .social-btn:active {
      transform: scale(0.97);
    }

    .social-btn.discord {
      background: linear-gradient(135deg, #5865F2, #3b46c4);
      border: 1px solid rgba(135, 148, 255, 0.6);
      box-shadow: 0 6px 20px rgba(88, 101, 242, 0.35);
    }

    .social-btn.discord:hover {
      box-shadow: 0 8px 28px rgba(88, 101, 242, 0.65);
    }

    .social-btn.youtube {
      background: linear-gradient(135deg, #FF0000, #b80000);
      border: 1px solid rgba(255, 100, 100, 0.6);
      box-shadow: 0 6px 20px rgba(255, 0, 0, 0.35);
    }

    .social-btn.youtube:hover {
      box-shadow: 0 8px 28px rgba(255, 0, 0, 0.65);
    }

    .social-btn span {
      display: block;
      font-family: 'Rajdhani', sans-serif;
      font-size: 0.82rem;
      font-weight: 500;
      opacity: 0.9;
      margin-top: 2px;
    }

    .toast {
      position: fixed;
      bottom: 24px;
      right: 24px;
      background: linear-gradient(90deg, var(--orange-deep), var(--orange-bright));
      color: #090605;
      font-weight: 700;
      padding: 12px 22px;
      border-radius: 10px;
      box-shadow: 0 10px 25px rgba(255, 140, 43, 0.45);
      transform: translateY(100px);
      opacity: 0;
      transition: all 0.35s ease;
      z-index: 200;
    }

    .toast.show {
      transform: translateY(0);
      opacity: 1;
    }

    @keyframes fadeDown {
      from { opacity: 0; transform: translateY(-16px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Responsive Breakpoints */
    @media (max-width: 1120px) {
      .hero-grid { grid-template-columns: 1fr; }
    }

    @media (max-width: 820px) {
      .plans-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    }

    @media (max-width: 520px) {
      .plans-grid { grid-template-columns: 1fr; }
      .section-header h2 { font-size: 1.45rem; }
      .bottom-bar { flex-direction: column; align-items: flex-start; }
    }
  </style>
</head>
<body>

  <canvas id="particles"></canvas>

  <div class="container">
    <div class="hero-grid">
      <!-- LEFT SIDEBAR -->
      <aside class="sidebar">
        <div class="brand">
          <div class="logo-icon">
            <svg width="34" height="34" viewBox="0 0 24 24" fill="none" stroke="#ffb347" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <polygon points="12 2 22 7 22 17 12 22 2 17 2 7 12 2"></polygon>
              <polyline points="2 7 12 12 22 7"></polyline>
              <line x1="12" y1="22" x2="12" y2="12"></line>
            </svg>
          </div>
          <div class="brand-text">
            <h1>KRAFTON<br>HOST</h1>
            <span>Gaming Hosting</span>
          </div>
        </div>

        <div class="node-card" onclick="showToast('France (EU) Node Selected — ~18ms Low Ping!')">
          <div class="flag-fr">
            <div class="blue"></div>
            <div class="white"></div>
            <div class="red"></div>
          </div>
          <div class="node-info">
            <h3>FRANCE (EU) NODE</h3>
            <p>Low Ping • High Performance • Paris</p>
          </div>
        </div>

        <div class="features-box">
          <div class="feature-item">
            <div class="feature-icon">🛡️</div>
            <div>
              <h4>Anti-DDoS Protection</h4>
              <p>Always Protected</p>
            </div>
          </div>

          <div class="feature-item">
            <div class="feature-icon">⚡</div>
            <div>
              <h4>Powerful Hardware</h4>
              <p>Latest-Gen CPU & NVMe</p>
            </div>
          </div>

          <div class="feature-item">
            <div class="feature-icon">🚀</div>
            <div>
              <h4>Instant Setup</h4>
              <p>Deploy in Seconds</p>
            </div>
          </div>

          <div class="supported-games">
            <span>Minecraft</span>
            <span>Rust</span>
            <span>ARK</span>
            <span>Valorant</span>
            <span>CS2</span>
          </div>
        </div>
      </aside>

      <!-- RIGHT PLANS SECTION -->
      <main class="plans-section">
        <div class="section-header">
          <div class="subtitle">Choose Your Plan</div>
          <h2>GAME SERVER PLANS <span>2GB - 16GB</span></h2>
        </div>

        <div class="plans-grid" id="plansGrid"></div>
      </main>
    </div>

    <!-- BOTTOM TRUST & CTA BAR -->
    <footer class="bottom-bar">
      <div class="trust-items">
        <div class="trust-item">
          <div class="icon">⏱️</div>
          <div>
            <h5>Instant Delivery</h5>
            <p>Deploy within 60s</p>
          </div>
        </div>
        <div class="trust-item">
          <div class="icon">🎧</div>
          <div>
            <h5>24/7 Support</h5>
            <p>We're Here to Help</p>
          </div>
        </div>
        <div class="trust-item">
          <div class="icon">💾</div>
          <div>
            <h5>NVMe SSD Storage</h5>
            <p>Ultra-Fast Performance</p>
          </div>
        </div>
        <div class="trust-item">
          <div class="icon">🌍</div>
          <div>
            <h5>France EU Location</h5>
            <p>Best Ping for EU Players</p>
          </div>
        </div>
      </div>

      <div class="cta-box">
        <div class="cta-text">
          <h4>READY TO PLAY?</h4>
          <p>START YOUR SERVER TODAY</p>
        </div>
        <button class="btn-join ripple-btn" onclick="openSocialModal()">
          JOIN KRAFTON HOST →
        </button>
      </div>
    </footer>

    <!-- COPYRIGHT -->
    <div class="copyright-footer">
      © 2027 KRAFTONHOST | POWERED BY RRXSTUDIOS
    </div>
  </div>

  <!-- JOIN KRAFTON HOST SOCIAL MENU MODAL -->
  <div class="modal-overlay" id="socialModal">
    <div class="modal-box" style="text-align: center;">
      <button class="modal-close" onclick="closeSocialModal()">&times;</button>
      <h3>JOIN KRAFTON HOST</h3>
      <p style="color: var(--text-muted); font-size: 0.92rem;">Connect with our community & stay updated!</p>

      <div class="social-links">
        <a href="https://discord.gg/49kzz24DUz" target="_blank" rel="noopener noreferrer" class="social-btn discord ripple-btn">
          <svg width="32" height="32" viewBox="0 0 24 24" fill="currentColor" style="flex-shrink: 0;">
            <path d="M20.317 4.37a19.791 19.791 0 0 0-4.885-1.515.074.074 0 0 0-.079.037c-.21.375-.444.864-.608 1.25a18.27 18.27 0 0 0-5.487 0 12.64 12.64 0 0 0-.617-1.25.077.077 0 0 0-.079-.037A19.736 19.736 0 0 0 3.677 4.37a.07.07 0 0 0-.032.027C.533 9.046-.32 13.58.099 18.057a.082.082 0 0 0 .031.057 19.9 19.9 0 0 0 5.993 3.03.078.078 0 0 0 .084-.028 14.09 14.09 0 0 0 1.226-1.994.076.076 0 0 0-.041-.106 13.107 13.107 0 0 1-1.872-.892.077.077 0 0 1-.008-.128 10.2 10.2 0 0 0 .372-.292.074.074 0 0 1 .077-.01c3.928 1.793 8.18 1.793 12.062 0a.074.074 0 0 1 .078.01c.12.098.246.198.373.292a.077.077 0 0 1-.006.127 12.299 12.299 0 0 1-1.873.892.077.077 0 0 0-.041.107c.36.698.772 1.362 1.225 1.993a.076.076 0 0 0 .084.028 19.839 19.839 0 0 0 6.002-3.03.077.077 0 0 0 .032-.054c.5-5.177-.838-9.674-3.549-13.66a.061.061 0 0 0-.031-.03zM8.02 15.33c-1.183 0-2.157-1.085-2.157-2.419 0-1.333.956-2.419 2.157-2.419 1.21 0 2.176 1.096 2.157 2.42 0 1.333-.956 2.418-2.157 2.418zm7.975 0c-1.183 0-2.157-1.085-2.157-2.419 0-1.333.955-2.419 2.157-2.419 1.21 0 2.176 1.096 2.157 2.42 0 1.333-.946 2.418-2.157 2.418z"/>
          </svg>
          <div style="text-align: left;">
            JOIN DISCORD
            <span>Get support, offers & server news</span>
          </div>
        </a>

        <a href="http://www.youtube.com/@KRAFTOHOST" target="_blank" rel="noopener noreferrer" class="social-btn youtube ripple-btn">
          <svg width="32" height="32" viewBox="0 0 24 24" fill="currentColor" style="flex-shrink: 0;">
            <path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/>
          </svg>
          <div style="text-align: left;">
            YOUTUBE CHANNEL
            <span>Tutorials, showcases & updates</span>
          </div>
        </a>
      </div>
    </div>
  </div>

  <!-- ORDER MODAL -->
  <div class="modal-overlay" id="orderModal">
    <div class="modal-box">
      <button class="modal-close" onclick="closeModal()">&times;</button>
      <h3>DEPLOY YOUR SERVER</h3>
      <p style="color: var(--text-muted); font-size: 0.9rem;">Configure your Minecraft / Game server below.</p>

      <div class="modal-summary" id="modalSummary"></div>

      <form onsubmit="submitOrder(event)">
        <label>Server Name</label>
        <input type="text" id="serverName" placeholder="e.g. My Survival SMP" required />

        <label>Game / Software</label>
        <select id="gameSelect">
          <option>Minecraft Java (Paper / Spigot)</option>
          <option>Minecraft Bedrock Edition</option>
          <option>Minecraft Modded (Forge / Fabric)</option>
          <option>Rust Dedicated Server</option>
          <option>ARK: Survival Evolved</option>
        </select>

        <label>Your Email or Discord Tag</label>
        <input type="text" id="contactInfo" placeholder="you@example.com or @username" required />

        <button type="submit" class="btn-join ripple-btn" style="width: 100%; margin-top: 6px;">
          CONFIRM & DEPLOY →
        </button>
      </form>
    </div>
  </div>

  <div class="toast" id="toast"></div>

  <script>
    const plans = [
      { ram: '2GB RAM', cpu: '50% CPU', disk: '10GB NVMe', price: '₹30', popular: false },
      { ram: '4GB RAM', cpu: '100% CPU', disk: '20GB NVMe', price: '₹50', popular: false },
      { ram: '6GB RAM', cpu: '120% CPU', disk: '30GB NVMe', price: '₹70', popular: false },
      { ram: '8GB RAM', cpu: '150% CPU', disk: '40GB NVMe', price: '₹90', popular: true },
      { ram: '12GB RAM', cpu: '180% CPU', disk: '50GB NVMe', price: '₹120', popular: false },
      { ram: '16GB RAM', cpu: '200% CPU', disk: '60GB NVMe', price: '₹150', popular: false },
    ];

    const grid = document.getElementById('plansGrid');
    plans.forEach(p => {
      const card = document.createElement('div');
      card.className = `plan-card ${p.popular ? 'popular' : ''}`;
      card.innerHTML = `
        ${p.popular ? '<div class="popular-badge">★ MOST POPULAR</div>' : ''}
        <div class="ram-badge">RAM</div>
        <div class="plan-ram">${p.ram}</div>
        <div class="spec-list">
          <div class="spec-item">⚙️ ${p.cpu}</div>
          <div class="spec-item">💿 ${p.disk}</div>
        </div>
        <div class="price">${p.price}<span>/Month</span></div>
        <button class="btn-order ripple-btn" onclick="openModal('${p.ram}', '${p.cpu}', '${p.disk}', '${p.price}')">
          GET STARTED →
        </button>
      `;
      grid.appendChild(card);
    });

    // Ripple Click Animation
    document.addEventListener('click', function (e) {
      const btn = e.target.closest('.ripple-btn');
      if (!btn) return;
      const circle = document.createElement('span');
      const diameter = Math.max(btn.clientWidth, btn.clientHeight);
      const radius = diameter / 2;
      const rect = btn.getBoundingClientRect();
      circle.style.width = circle.style.height = `${diameter}px`;
      circle.style.left = `${e.clientX - rect.left - radius}px`;
      circle.style.top = `${e.clientY - rect.top - radius}px`;
      circle.classList.add('ripple');
      const oldRipple = btn.querySelector('.ripple');
      if (oldRipple) oldRipple.remove();
      btn.appendChild(circle);
    });

    // Social Menu Modal
    const socialModal = document.getElementById('socialModal');
    function openSocialModal() {
      socialModal.classList.add('active');
    }
    function closeSocialModal() {
      socialModal.classList.remove('active');
    }
    socialModal.addEventListener('click', (e) => {
      if (e.target === socialModal) closeSocialModal();
    });

    // Order Modal
    const modal = document.getElementById('orderModal');
    const modalSummary = document.getElementById('modalSummary');
    function openModal(ram, cpu, disk, price) {
      modalSummary.innerHTML = `<strong>${ram}</strong> • ${cpu} • ${disk} — <span style="color:var(--orange-bright)">${price}/Month</span>`;
      modal.classList.add('active');
    }
    function closeModal() {
      modal.classList.remove('active');
    }
    modal.addEventListener('click', (e) => {
      if (e.target === modal) closeModal();
    });

    function submitOrder(e) {
      e.preventDefault();
      const name = document.getElementById('serverName').value;
      closeModal();
      showToast(`🚀 "${name}" deployment request received!`);
      e.target.reset();
    }

    function showToast(msg) {
      const toast = document.getElementById('toast');
      toast.textContent = msg;
      toast.classList.add('show');
      setTimeout(() => toast.classList.remove('show'), 3200);
    }

    // Floating Orange Embers Particle Animation
    const canvas = document.getElementById('particles');
    const ctx = canvas.getContext('2d');
    let width = canvas.width = window.innerWidth;
    let height = canvas.height = window.innerHeight;

    window.addEventListener('resize', () => {
      width = canvas.width = window.innerWidth;
      height = canvas.height = window.innerHeight;
    });

    const particles = Array.from({ length: 55 }, () => ({
      x: Math.random() * width,
      y: Math.random() * height,
      r: Math.random() * 2.2 + 0.6,
      vx: (Math.random() - 0.5) * 0.4,
      vy: -Math.random() * 0.6 - 0.15,
      alpha: Math.random() * 0.65 + 0.2
    }));

    function animate() {
      ctx.clearRect(0, 0, width, height);
      particles.forEach(p => {
        p.x += p.vx;
        p.y += p.vy;
        if (p.y < -10) {
          p.y = height + 10;
          p.x = Math.random() * width;
        }
        ctx.beginPath();
        ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(255, 160, 60, ${p.alpha})`;
        ctx.fill();
      });
      requestAnimationFrame(animate);
    }
    animate();
  </script>
</body>
</html>
