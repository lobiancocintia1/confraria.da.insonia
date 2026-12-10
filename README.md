<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#071426">
  <meta name="author" content="Cíntia Lo Bianco">
  <meta name="description" content="Confraria da Insônia: amizade que não tem hora. Uma turma que começou numa conversa de WhatsApp e descobriu que algumas amizades deixam qualquer madrugada mais leve.">
  <title>Confraria da Insônia — A noite é nossa, juntos.</title>
  <style>
    :root {
      --night: #071426;
      --blue: #102544;
      --blue2: #18365c;
      --royal: #0746a6;
      --royal-dark: #04245c;
      --gold: #d7b56d;
      --cream: #f1eadb;
      --white: #ffffff;
      --muted: #a8b0bc;
      --serif: Georgia, 'Times New Roman', serif;
      --sans: Arial, Helvetica, sans-serif;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: rgba(215, 181, 109, 0.25);
    }

    html, body {
      margin: 0;
      padding: 0;
      background-color: var(--night);
      color: var(--cream);
      font-family: var(--sans);
      line-height: 1.6;
      overflow-x: hidden;
      touch-action: manipulation;
    }

    a {
      color: var(--gold);
      text-decoration: none;
    }

    a:hover {
      text-decoration: underline;
    }

    .site-header {
      border-bottom: 1px solid rgba(255, 255, 255, 0.14);
      background: var(--night);
      position: sticky;
      top: 0;
      z-index: 30;
      padding: 16px 20px;
    }

    .header-inner {
      max-width: 1160px;
      margin: 0 auto;
    }

    .brand {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      font-family: var(--serif);
      font-weight: bold;
      font-size: clamp(1.05rem, 2.2vw, 1.35rem);
      letter-spacing: 0.05em;
      text-transform: uppercase;
      color: var(--white);
      margin-bottom: 14px;
      cursor: pointer;
    }

    .brand:hover {
      text-decoration: none;
    }

    .brand-moon {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 30px;
      height: 30px;
      border-radius: 50%;
      border: 1.5px solid var(--white);
      color: var(--white);
      font-size: 0.95rem;
      flex-shrink: 0;
    }

    .nav-tabs {
      display: flex;
      flex-wrap: nowrap;
      overflow-x: auto;
      -webkit-overflow-scrolling: touch;
      scrollbar-width: thin;
      gap: 8px;
      padding-bottom: 4px;
    }

    @media (min-width: 820px) {
      .nav-tabs {
        flex-wrap: wrap;
        overflow-x: visible;
      }
    }

    .nav-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      white-space: nowrap;
      background: transparent;
      color: var(--white);
      border: 1px solid rgba(255, 255, 255, 0.42);
      border-radius: 6px;
      padding: 8px 14px;
      font-size: 0.88rem;
      font-weight: bold;
      cursor: pointer;
      flex-shrink: 0;
      transition: background 0.2s ease, color 0.2s ease, border-color 0.2s ease;
    }

    .nav-btn:hover {
      background: rgba(255, 255, 255, 0.12);
      border-color: var(--white);
      text-decoration: none;
    }

    .nav-btn.is-active {
      background: var(--white);
      color: var(--night);
      border-color: var(--white);
    }

    .main-container {
      max-width: 1160px;
      margin: 0 auto;
      padding: 36px 20px 56px;
    }

    .page-view {
      display: none;
    }

    .page-view.is-active {
      display: block;
    }

    /* Layout da tela principal idêntico ao print */
    .hero-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 28px;
      align-items: center;
    }

    @media (min-width: 860px) {
      .hero-grid {
        grid-template-columns: 1.02fr 1.18fr;
        gap: 36px;
      }
    }

    .hero-kicker {
      color: rgba(255, 255, 255, 0.85);
      text-transform: uppercase;
      letter-spacing: 0.14em;
      font-size: 0.82rem;
      font-weight: bold;
      margin: 0 0 12px;
    }

    .hero-title {
      font-family: var(--serif);
      font-size: clamp(2.3rem, 5vw, 4rem);
      font-weight: bold;
      color: var(--white);
      line-height: 1.08;
      margin: 0 0 18px;
    }

    .hero-title em {
      font-style: italic;
      font-weight: normal;
    }

    .hero-subtitle {
      color: rgba(255, 255, 255, 0.86);
      font-size: clamp(0.98rem, 1.5vw, 1.12rem);
      line-height: 1.55;
      margin: 0 0 26px;
      max-width: 520px;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
    }

    .btn-light {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      background: var(--white);
      color: var(--night);
      border: 1px solid var(--white);
      border-radius: 6px;
      padding: 11px 18px;
      font-size: 0.92rem;
      font-weight: bold;
      cursor: pointer;
    }

    .btn-outline-light {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      background: rgba(16, 37, 68, 0.75);
      color: var(--white);
      border: 1px solid rgba(255, 255, 255, 0.45);
      border-radius: 6px;
      padding: 11px 18px;
      font-size: 0.92rem;
      font-weight: bold;
      cursor: pointer;
    }

    .btn-light:hover, .btn-outline-light:hover {
      opacity: 0.92;
      text-decoration: none;
    }

    /* Painel azul da Coruja e da Lua */
    .night-scene-box {
      position: relative;
      background: radial-gradient(circle at 72% 38%, #0b63d6 0%, var(--royal) 52%, var(--royal-dark) 100%);
      border: 1px solid rgba(255, 255, 255, 0.14);
      border-radius: 16px;
      padding: 20px 22px 18px;
      overflow: hidden;
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.45);
    }

    .scene-svg {
      width: 100%;
      height: auto;
      display: block;
    }

    /* Balanço suave das asas da coruja */
    @keyframes leftWingSwing {
      0%, 100% {
        transform: rotate(0deg);
      }
      50% {
        transform: rotate(-7deg);
      }
    }

    @keyframes rightWingSwing {
      0%, 100% {
        transform: rotate(0deg);
      }
      50% {
        transform: rotate(7deg);
      }
    }

    @keyframes owlGentleBob {
      0%, 100% {
        transform: translateY(0px);
      }
      50% {
        transform: translateY(-3px);
      }
    }

    .owl-body-group {
      transform-box: fill-box;
      transform-origin: center;
      animation: owlGentleBob 3.8s ease-in-out infinite;
    }

    .owl-wing-left {
      transform-box: fill-box;
      transform-origin: 92% 28%;
      animation: leftWingSwing 2.6s ease-in-out infinite;
    }

    .owl-wing-right {
      transform-box: fill-box;
      transform-origin: 8% 28%;
      animation: rightWingSwing 2.6s ease-in-out infinite;
    }

    .scene-caption-bottom {
      text-align: right;
      color: rgba(255, 255, 255, 0.92);
      font-style: italic;
      font-size: clamp(0.8rem, 1.3vw, 0.92rem);
      margin-top: 4px;
      padding-right: 4px;
    }

    /* Demais seções */
    .eyebrow {
      color: var(--gold);
      text-transform: uppercase;
      letter-spacing: 0.14em;
      font-size: 0.78rem;
      margin: 0 0 8px;
    }

    .section-title {
      font-family: var(--serif);
      font-size: clamp(1.8rem, 3.5vw, 2.6rem);
      font-weight: normal;
      margin: 0 0 24px;
      line-height: 1.2;
    }

    .section-title em {
      color: var(--gold);
      font-style: italic;
    }

    .card-box {
      background: var(--blue);
      border: 1px solid rgba(215, 181, 109, 0.22);
      border-radius: 14px;
      padding: 24px;
      margin-bottom: 20px;
    }

    .card-box h3 {
      font-family: var(--serif);
      font-weight: normal;
      color: var(--cream);
      margin: 0 0 10px;
      font-size: 1.35rem;
    }

    .card-box p {
      color: var(--muted);
      margin: 0 0 12px;
      white-space: pre-line;
    }

    .card-box p:last-child {
      margin-bottom: 0;
    }

    .actions {
      margin-top: 20px;
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
    }

    .button {
      display: inline-block;
      background: var(--gold);
      color: var(--night);
      border: none;
      border-radius: 8px;
      padding: 11px 18px;
      font-size: 0.95rem;
      font-weight: bold;
      cursor: pointer;
    }

    .button:hover {
      opacity: 0.92;
      text-decoration: none;
    }

    /* Seção dos Administradores: coluna vertical à esquerda */
    .admins-grid {
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      gap: 20px;
    }

    .profile-card {
      width: 100%;
      max-width: 560px;
      background: var(--blue);
      border: 1px solid rgba(215, 181, 109, 0.22);
      border-radius: 14px;
      padding: 22px;
    }

    .details {
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      text-align: left;
    }

    .admin-photo {
      width: 140px;
      height: 140px;
      display: block;
      margin: 0 0 14px 0;
      object-fit: cover;
      object-position: 50% 25%;
      border-radius: 12px;
      border: 1px solid rgba(215, 181, 109, 0.35);
    }

    .role {
      color: var(--gold);
      font-size: 0.78rem;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      margin-bottom: 4px;
    }

    .name {
      font-family: var(--serif);
      font-weight: normal;
      font-size: 1.45rem;
      margin: 0 0 8px;
      color: var(--cream);
    }

    .caption {
      color: var(--muted);
      margin: 0;
      font-size: 0.95rem;
      white-space: pre-line;
    }

    /* Membros (50) com espaço para foto */
    .members-toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 20px;
      align-items: center;
    }

    .search-input {
      flex: 1 1 240px;
      padding: 10px 14px;
      border-radius: 8px;
      border: 1px solid rgba(215, 181, 109, 0.3);
      background: var(--blue);
      color: var(--cream);
      font-size: 0.95rem;
    }

    .search-input::placeholder {
      color: var(--muted);
    }

    .members-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(210px, 1fr));
      gap: 16px;
    }

    .member-card {
      background: var(--blue);
      border: 1px solid rgba(215, 181, 109, 0.22);
      border-radius: 12px;
      padding: 16px;
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      text-align: left;
      gap: 10px;
    }

    .member-photo-slot {
      width: 96px;
      height: 96px;
      border-radius: 10px;
      border: 1px dashed rgba(215, 181, 109, 0.45);
      background: var(--night);
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      color: var(--muted);
      font-size: 0.75rem;
      text-align: center;
      padding: 6px;
    }

    .member-photo {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: 50% 25%;
      display: block;
    }

    .member-num {
      color: var(--gold);
      font-size: 0.78rem;
      display: block;
    }

    .member-name {
      color: var(--cream);
      font-size: 0.98rem;
      font-weight: bold;
      display: block;
    }

    .member-caption {
      color: var(--muted);
      font-size: 0.85rem;
      margin: 0;
    }

    .site-footer {
      border-top: 1px solid rgba(255, 255, 255, 0.14);
      padding: 20px 20px;
      color: var(--muted);
      font-size: 0.88rem;
    }

    .footer-inner {
      max-width: 1160px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 12px;
    }
  </style>
</head>
<body>
  <header class="site-header">
    <div class="header-inner">
      <a href="#inicio" class="brand" data-target="inicio">
        <span class="brand-moon">☾</span>
        <span>CONFRARIA DA INSÔNIA</span>
      </a>
      <nav class="nav-tabs" aria-label="Navegação principal">
        <button type="button" class="nav-btn is-active" data-target="inicio">Início</button>
        <button type="button" class="nav-btn" data-target="historia">Nossa História</button>
        <button type="button" class="nav-btn" data-target="essencia">Nossa Essência</button>
        <button type="button" class="nav-btn" data-target="administradores">Administradores</button>
        <button type="button" class="nav-btn" data-target="membros">Membros (50)</button>
        <a href="https://mail.google.com/mail/?view=cm&fs=1&to=confrariadainsonia@gmail.com" target="_blank" rel="noopener noreferrer" class="nav-btn">Fale com a gente</a>
        <button type="button" class="nav-btn" data-target="whatsapp">Grupo WhatsApp</button>
      </nav>
    </div>
  </header>

  <main class="main-container">
    <!-- INÍCIO -->
    <section class="page-view is-active" id="page-inicio">
      <div class="hero-grid">
        <div>
          <p class="hero-kicker">AMIZADE QUE NÃO TEM HORA</p>
          <h1 class="hero-title">A noite é<br>nossa, <em>juntos.</em></h1>
          <p class="hero-subtitle">Uma turma que começou numa conversa de WhatsApp e descobriu que algumas amizades deixam qualquer madrugada mais leve.</p>
          <div class="hero-actions">
            <button type="button" class="btn-light" data-target="administradores">Conheça a Confraria</button>
            <button type="button" class="btn-outline-light" data-target="membros">Ver os 50 Membros</button>
          </div>
        </div>

        <div class="night-scene-box">
          <svg class="scene-svg" viewBox="0 0 640 340" role="img" aria-label="Coruja coroada de asas abertas com faixa Confraria da Insônia e lua crescente">
            <!-- Estrelinhas de quatro pontas -->
            <path d="M188 54 L191 61 L198 64 L191 67 L188 74 L185 67 L178 64 L185 61 Z" fill="#ffffff"/>
            <path d="M398 48 L400 52 L404 54 L400 56 L398 60 L396 56 L392 54 L396 52 Z" fill="#ffffff"/>
            <path d="M596 226 L598 230 L602 232 L598 234 L596 238 L594 234 L590 232 L594 230 Z" fill="#ffffff"/>

            <!-- Lua crescente com anel orbital -->
            <g transform="translate(495, 132)">
              <ellipse cx="0" cy="4" rx="88" ry="26" transform="rotate(-24)" fill="none" stroke="rgba(255,255,255,0.25)" stroke-width="2"/>
              <path d="M18 -64 A66 66 0 1 0 54 54 A52 52 0 1 1 18 -64 Z" fill="#ffffff"/>
            </g>

            <!-- Coruja animada -->
            <g class="owl-body-group">
              <!-- Cauda inferior -->
              <polygon points="234,218 254,218 244,274" fill="#ffffff"/>

              <!-- Asa esquerda balançando -->
              <g class="owl-wing-left">
                <path d="M214 132 L116 86 L154 134 L108 130 L148 164 L112 172 L156 192 L132 204 L184 206 L216 184 Z" fill="#ffffff"/>
                <path d="M138 112 L192 142 M132 148 L192 158 M136 180 L194 172" stroke="#0746a6" stroke-width="2.2" stroke-linecap="round"/>
              </g>

              <!-- Asa direita balançando -->
              <g class="owl-wing-right">
                <path d="M274 132 L372 86 L334 134 L380 130 L340 164 L376 172 L332 192 L356 204 L304 206 L272 184 Z" fill="#ffffff"/>
                <path d="M350 112 L296 142 M356 148 L296 158 M352 180 L294 172" stroke="#0746a6" stroke-width="2.2" stroke-linecap="round"/>
              </g>

              <!-- Corpo branco da coruja -->
              <path d="M212 124 C212 108 276 108 276 124 L272 214 C272 222 216 222 216 214 Z" fill="#ffffff"/>
              <!-- Detalhes do peito -->
              <path d="M226 162 C233 168 241 168 244 162 C247 168 255 168 262 162" fill="none" stroke="#0746a6" stroke-width="2.4" stroke-linecap="round"/>
              <path d="M228 178 C235 183 241 183 244 178 C247 183 253 183 260 178" fill="none" stroke="#0746a6" stroke-width="2.4" stroke-linecap="round"/>
              <path d="M232 194 C237 198 242 198 244 194 C246 198 251 198 256 194" fill="none" stroke="#0746a6" stroke-width="2.4" stroke-linecap="round"/>

              <!-- Cabeça e face -->
              <path d="M214 96 C214 82 274 82 274 96 C278 112 266 128 244 128 C222 128 210 112 214 96 Z" fill="#ffffff"/>
              <!-- Olhos e sobrancelhas sérias -->
              <circle cx="231" cy="103" r="8" fill="#ffffff" stroke="#0746a6" stroke-width="2.4"/>
              <circle cx="257" cy="103" r="8" fill="#ffffff" stroke="#0746a6" stroke-width="2.4"/>
              <circle cx="232" cy="104" r="3" fill="#0746a6"/>
              <circle cx="256" cy="104" r="3" fill="#0746a6"/>
              <path d="M221 94 L239 100 M267 94 L249 100" stroke="#0746a6" stroke-width="2.8" stroke-linecap="round"/>
              <!-- Bico -->
              <polygon points="240,108 248,108 244,117" fill="#ffffff" stroke="#0746a6" stroke-width="2"/>

              <!-- Coroa no topo da cabeça -->
              <path d="M220 84 L216 58 L232 70 L244 52 L256 70 L272 58 L268 84 Z" fill="#ffffff" stroke="#0746a6" stroke-width="2" stroke-linejoin="round"/>
              <circle cx="244" cy="75" r="3" fill="#0746a6"/>

              <!-- Faixa da Confraria da Insônia -->
              <g transform="rotate(-3, 244, 212)">
                <polygon points="94,196 122,208 104,224 126,228" fill="#ffffff"/>
                <polygon points="394,196 366,208 384,224 362,228" fill="#ffffff"/>
                <path d="M122 198 Q244 188 366 198 L362 232 Q244 222 126 232 Z" fill="#ffffff" stroke="#0746a6" stroke-width="2.2"/>
                <text x="244" y="218" text-anchor="middle" fill="#0746a6" font-family="Georgia, 'Times New Roman', serif" font-size="17" font-weight="bold" letter-spacing="0.4">Confraria da Insônia</text>
              </g>
            </g>
          </svg>
          <div class="scene-caption-bottom">sob a lua, a Confraria vigia a noite</div>
        </div>
      </div>
    </section>

    <!-- NOSSA HISTÓRIA -->
    <section class="page-view" id="page-historia">
      <p class="eyebrow">[Eyebrow de Nossa História]</p>
      <h2 class="section-title">[Título de Nossa História]</h2>
      <div class="card-box">
        <h3>[Subtítulo de Nossa História]</h3>
        <p>[Cole aqui o texto de Nossa História]</p>
      </div>
    </section>

    <!-- NOSSA ESSÊNCIA -->
    <section class="page-view" id="page-essencia">
      <p class="eyebrow">[Eyebrow de Nossa Essência]</p>
      <h2 class="section-title">[Título de Nossa Essência]</h2>
      <div class="card-box">
        <h3>[Subtítulo de Nossa Essência]</h3>
        <p>[Cole aqui o texto de Nossa Essência]</p>
      </div>
    </section>

    <!-- ADMINISTRADORES -->
    <section class="page-view" id="page-administradores">
      <p class="eyebrow">Quem cuida da Confraria</p>
      <h2 class="section-title">Os 4 Administradores das <em>madrugadas.</em></h2>
      <div class="admins-grid">
        <article class="profile-card">
          <div class="details">
            <img src="phconfraria.jpeg" alt="Foto do Admin 1" class="admin-photo">
            <span class="role">[Cargo / Função Admin 1]</span>
            <h3 class="name">[Nome do Admin 1]</h3>
            <p class="caption">[Texto / legenda do Admin 1]</p>
          </div>
        </article>

        <article class="profile-card">
          <div class="details">
            <img src="carolconfraria.jpeg" alt="Foto do Admin 2" class="admin-photo">
            <span class="role">[Cargo / Função Admin 2]</span>
            <h3 class="name">[Nome do Admin 2]</h3>
            <p class="caption">[Texto / legenda do Admin 2]</p>
          </div>
        </article>

        <article class="profile-card">
          <div class="details">
            <img src="theoconfraria.jpeg" alt="Foto do Admin 3" class="admin-photo">
            <span class="role">[Cargo / Função Admin 3]</span>
            <h3 class="name">[Nome do Admin 3]</h3>
            <p class="caption">[Texto / legenda do Admin 3]</p>
          </div>
        </article>

        <article class="profile-card">
          <div class="details">
            <img src="jessconfraria.jpeg" alt="Foto do Admin 4" class="admin-photo">
            <span class="role">[Cargo / Função Admin 4]</span>
            <h3 class="name">[Nome do Admin 4]</h3>
            <p class="caption">[Texto / legenda do Admin 4]</p>
          </div>
        </article>
      </div>
    </section>

    <!-- MEMBROS (50) -->
    <section class="page-view" id="page-membros">
      <p class="eyebrow">[Eyebrow de Membros]</p>
      <h2 class="section-title">[Título de Membros (50)]</h2>
      <div class="members-toolbar">
        <input type="text" id="memberSearch" class="search-input" placeholder="[Buscar membro por número ou nome...]">
      </div>
      <div class="members-grid" id="membersList"></div>
    </section>

    <!-- GRUPO WHATSAPP -->
    <section class="page-view" id="page-whatsapp">
      <p class="eyebrow">Comunidade no WhatsApp</p>
      <h2 class="section-title">Grupo <em>WhatsApp</em></h2>
      <div class="card-box">
        <h3>Participe das conversas ao vivo</h3>
        <p>[Cole aqui o texto da seção Grupo WhatsApp]</p>
        <div class="actions">
          <a href="https://chat.whatsapp.com/BuctCVbQfQw43AZLnlgg28?s=cl&p=a&iam=2" target="_blank" rel="noopener noreferrer" class="button">Acessar Grupo no WhatsApp →</a>
        </div>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="footer-inner">
      <span>☾ CONFRARIA DA INSÔNIA</span>
      <span>Projeto criado por Cíntia Lo Bianco</span>
      <span>© 2026 Confraria da Insônia</span>
    </div>
  </footer>

  <script>
    (function () {
      const buttons = document.querySelectorAll('[data-target]');
      const navButtons = document.querySelectorAll('.nav-btn[data-target]');
      const pages = document.querySelectorAll('.page-view');

      function openTab(targetId) {
        const targetPage = document.getElementById('page-' + targetId);
        if (!targetPage) return;

        pages.forEach(function (page) {
          page.classList.remove('is-active');
        });
        targetPage.classList.add('is-active');

        navButtons.forEach(function (btn) {
          btn.classList.toggle('is-active', btn.getAttribute('data-target') === targetId);
        });

        window.scrollTo({ top: 0, behavior: 'smooth' });
      }

      buttons.forEach(function (btn) {
        function handleTrigger(event) {
          const targetId = btn.getAttribute('data-target');
          if (targetId) {
            event.preventDefault();
            openTab(targetId);
          }
        }
        btn.addEventListener('click', handleTrigger);
      });

      // Configuração dos 50 membros com espaço para foto
      const membersData = Array.from({ length: 50 }, function (_, idx) {
        const num = idx + 1;
        const numStr = String(num).padStart(2, '0');
        return {
          num: num,
          numStr: numStr,
          name: '[Nome Membro ' + numStr + ']',
          caption: '[Texto / legenda do membro ' + numStr + ']',
          photo: '' // Ex.: 'membro' + numStr + '.jpeg'
        };
      });

      const membersList = document.getElementById('membersList');
      const memberSearch = document.getElementById('memberSearch');

      function renderMembers(filterText) {
        if (!membersList) return;
        const query = (filterText || '').trim().toLowerCase();
        membersList.innerHTML = '';

        membersData.forEach(function (member) {
          const matches =
            !query ||
            member.name.toLowerCase().includes(query) ||
            member.caption.toLowerCase().includes(query) ||
            member.numStr.includes(query);

          if (!matches) return;

          const card = document.createElement('article');
          card.className = 'member-card';

          const slot = document.createElement('div');
          slot.className = 'member-photo-slot';

          if (member.photo) {
            const img = document.createElement('img');
            img.src = member.photo;
            img.alt = 'Foto ' + member.name;
            img.className = 'member-photo';
            slot.appendChild(img);
          } else {
            slot.textContent = '[Foto ' + member.numStr + ']';
          }

          const numSpan = document.createElement('span');
          numSpan.className = 'member-num';
          numSpan.textContent = '#' + member.numStr;

          const nameSpan = document.createElement('span');
          nameSpan.className = 'member-name';
          nameSpan.textContent = member.name;

          const captionP = document.createElement('p');
          captionP.className = 'member-caption';
          captionP.textContent = member.caption;

          card.appendChild(slot);
          card.appendChild(numSpan);
          card.appendChild(nameSpan);
          card.appendChild(captionP);
          membersList.appendChild(card);
        });
      }

      renderMembers('');

      if (memberSearch) {
        memberSearch.addEventListener('input', function () {
          renderMembers(memberSearch.value);
        });
      }
    })();
  </script>
</body>
</html>
