<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#071426">
  <meta name="author" content="Cíntia Lo Bianco">
  <meta name="description" content="Confraria da Insônia: amizades que atravessam a noite e seguem juntas durante o dia.">
  <title>Confraria da Insônia — A noite é nossa</title>
  <style>
    :root {
      --night: #071426;
      --blue: #102544;
      --blue2: #18365c;
      --gold: #d7b56d;
      --cream: #f1eadb;
      --muted: #a8b0bc;
      --serif: Georgia, 'Times New Roman', serif;
      --sans: Arial, Helvetica, sans-serif;
    }

    * {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      background-color: var(--night);
      color: var(--cream);
      font-family: var(--sans);
      line-height: 1.6;
      overflow-x: hidden;
    }

    a {
      color: var(--gold);
      text-decoration: none;
    }

    a:hover {
      text-decoration: underline;
    }

    .site-header {
      border-bottom: 1px solid rgba(215, 181, 109, 0.2);
      background: rgba(7, 20, 38, 0.95);
      position: sticky;
      top: 0;
      z-index: 20;
      padding: 16px 24px;
    }

    .header-inner {
      max-width: 1100px;
      margin: 0 auto;
    }

    .brand {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      font-family: var(--serif);
      font-size: 1.15rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--cream);
      margin-bottom: 14px;
    }

    .brand-moon {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 30px;
      height: 30px;
      border-radius: 50%;
      border: 1px solid var(--gold);
      color: var(--gold);
      font-size: 0.95rem;
    }

    .nav-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .nav-btn {
      background: var(--blue);
      color: var(--cream);
      border: 1px solid rgba(215, 181, 109, 0.28);
      border-radius: 8px;
      padding: 8px 14px;
      font-size: 0.9rem;
      cursor: pointer;
      transition: background 0.2s ease, color 0.2s ease, border-color 0.2s ease;
    }

    .nav-btn:hover {
      background: var(--blue2);
      border-color: var(--gold);
    }

    .nav-btn.is-active {
      background: var(--gold);
      color: var(--night);
      border-color: var(--gold);
      font-weight: bold;
    }

    .main-container {
      max-width: 1100px;
      margin: 0 auto;
      padding: 36px 24px 56px;
    }

    .page-view {
      display: none;
    }

    .page-view.is-active {
      display: block;
    }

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
    }

    .card-box p:last-child {
      margin-bottom: 0;
    }

    .actions {
      margin-top: 24px;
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

    .button.secondary {
      background: var(--blue);
      color: var(--cream);
      border: 1px solid rgba(215, 181, 109, 0.35);
      font-weight: normal;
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
    }

    /* Membros */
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
      grid-template-columns: repeat(auto-fill, minmax(190px, 1fr));
      gap: 12px;
    }

    .member-pill {
      background: var(--blue);
      border: 1px solid rgba(215, 181, 109, 0.18);
      border-radius: 10px;
      padding: 12px 14px;
      font-size: 0.9rem;
    }

    .member-num {
      color: var(--gold);
      font-size: 0.78rem;
      display: block;
      margin-bottom: 2px;
    }

    /* Formulário Fale com a gente */
    .form-group {
      margin-bottom: 16px;
    }

    .form-group label {
      display: block;
      margin-bottom: 6px;
      color: var(--cream);
      font-size: 0.9rem;
    }

    .form-control {
      width: 100%;
      max-width: 540px;
      padding: 10px 14px;
      border-radius: 8px;
      border: 1px solid rgba(215, 181, 109, 0.3);
      background: var(--night);
      color: var(--cream);
      font-family: var(--sans);
      font-size: 0.95rem;
    }

    textarea.form-control {
      min-height: 110px;
      resize: vertical;
    }

    .form-feedback {
      margin-top: 12px;
      color: var(--gold);
      font-size: 0.92rem;
      min-height: 22px;
    }

    .site-footer {
      border-top: 1px solid rgba(215, 181, 109, 0.18);
      padding: 20px 24px;
      color: var(--muted);
      font-size: 0.88rem;
    }

    .footer-inner {
      max-width: 1100px;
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
        <span>Confraria da Insônia</span>
      </a>
      <nav class="nav-tabs" aria-label="Navegação principal">
        <button type="button" class="nav-btn is-active" data-target="inicio">Início</button>
        <button type="button" class="nav-btn" data-target="historia">Nossa História</button>
        <button type="button" class="nav-btn" data-target="essencia">Nossa Essência</button>
        <button type="button" class="nav-btn" data-target="administradores">Administradores</button>
        <button type="button" class="nav-btn" data-target="membros">Membros (50)</button>
        <button type="button" class="nav-btn" data-target="contato">Fale com a gente</button>
        <button type="button" class="nav-btn" data-target="whatsapp">Grupo WhatsApp</button>
      </nav>
    </div>
  </header>

  <main class="main-container">
    <!-- INÍCIO -->
    <section class="page-view is-active" id="page-inicio">
      <p class="eyebrow">A noite é nossa</p>
      <h1 class="section-title">Amizades que atravessam a madrugada e seguem <em>juntas.</em></h1>
      <div class="card-box">
        <h3>Bem-vindo à Confraria da Insônia</h3>
        <p>Um espaço criado para quem encontra companhia, conversa boa e acolhimento quando o resto do mundo já dormiu.</p>
      </div>
      <div class="actions">
        <button type="button" class="button" data-target="administradores">Conhecer os Administradores →</button>
        <button type="button" class="button secondary" data-target="membros">Ver Membros (50)</button>
      </div>
    </section>

    <!-- NOSSA HISTÓRIA -->
    <section class="page-view" id="page-historia">
      <p class="eyebrow">Como tudo começou</p>
      <h2 class="section-title">Nossa <em>História</em></h2>
      <div class="card-box">
        <h3>Das madrugadas solitárias para a roda</h3>
        <p>O que nasceu como conversa entre pessoas acordadas tarde virou uma comunidade unida por histórias, escuta e parceria constante.</p>
      </div>
    </section>

    <!-- NOSSA ESSÊNCIA -->
    <section class="page-view" id="page-essencia">
      <p class="eyebrow">O que nos move</p>
      <h2 class="section-title">Nossa <em>Essência</em></h2>
      <div class="card-box">
        <h3>Respeito, leveza e presença</h3>
        <p>Valorizamos o diálogo sincero, o humor na medida certa e o cuidado mútuo em qualquer hora do dia ou da madrugada.</p>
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
            <span class="role">Administrador(a) 01</span>
            <h3 class="name">Nome do Admin 1</h3>
            <p class="caption">Legenda curta sobre este administrador e sua participação na Confraria.</p>
          </div>
        </article>

        <article class="profile-card">
          <div class="details">
            <img src="carolconfraria.jpeg" alt="Foto do Admin 2" class="admin-photo">
            <span class="role">Administrador(a) 02</span>
            <h3 class="name">Nome do Admin 2</h3>
            <p class="caption">Legenda curta sobre este administrador e sua participação na Confraria.</p>
          </div>
        </article>

        <article class="profile-card">
          <div class="details">
            <img src="theoconfraria.jpeg" alt="Foto do Admin 3" class="admin-photo">
            <span class="role">Administrador(a) 03</span>
            <h3 class="name">Nome do Admin 3</h3>
            <p class="caption">Legenda curta sobre este administrador e sua participação na Confraria.</p>
          </div>
        </article>

        <article class="profile-card">
          <div class="details">
            <img src="jessconfraria.jpeg" alt="Foto do Admin 4" class="admin-photo">
            <span class="role">Administrador(a) 04</span>
            <h3 class="name">Nome do Admin 4</h3>
            <p class="caption">Legenda curta sobre este administrador e sua participação na Confraria.</p>
          </div>
        </article>
      </div>
    </section>

    <!-- MEMBROS (50) -->
    <section class="page-view" id="page-membros">
      <p class="eyebrow">Comunidade ativa</p>
      <h2 class="section-title">Membros da <em>Confraria (50)</em></h2>
      <div class="members-toolbar">
        <input type="text" id="memberSearch" class="search-input" placeholder="Buscar membro por número ou nome...">
      </div>
      <div class="members-grid" id="membersList"></div>
    </section>

    <!-- FALE COM A GENTE -->
    <section class="page-view" id="page-contato">
      <p class="eyebrow">Canal direto</p>
      <h2 class="section-title">Fale com a <em>gente</em></h2>
      <div class="card-box">
        <form id="contactForm">
          <div class="form-group">
            <label for="contactName">Seu nome ou apelido</label>
            <input type="text" id="contactName" class="form-control" required placeholder="Como você quer ser chamado?">
          </div>
          <div class="form-group">
            <label for="contactMessage">Sua mensagem</label>
            <textarea id="contactMessage" class="form-control" required placeholder="Escreva sua dúvida, sugestão ou recado para a administração..."></textarea>
          </div>
          <button type="submit" class="button">Enviar mensagem</button>
          <p class="form-feedback" id="contactFeedback" aria-live="polite"></p>
        </form>
      </div>
    </section>

    <!-- GRUPO WHATSAPP -->
    <section class="page-view" id="page-whatsapp">
      <p class="eyebrow">Comunidade no WhatsApp</p>
      <h2 class="section-title">Grupo <em>WhatsApp</em></h2>
      <div class="card-box">
        <h3>Participe das conversas ao vivo</h3>
        <p>Antes de entrar, lembre-se de manter o respeito mútuo, evitar spam e seguir os combinados da administração.</p>
        <div class="actions">
          <!-- Substitua o link abaixo pelo link real de convite do grupo no WhatsApp -->
          <a href="https://chat.whatsapp.com/" target="_blank" rel="noopener noreferrer" class="button">Acessar Grupo no WhatsApp →</a>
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
      const navButtons = document.querySelectorAll('.nav-btn');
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
        btn.addEventListener('click', function (event) {
          const targetId = btn.getAttribute('data-target');
          if (targetId) {
            event.preventDefault();
            openTab(targetId);
          }
        });
      });

      // Lista dos 50 membros
      const membersList = document.getElementById('membersList');
      const memberSearch = document.getElementById('memberSearch');
      const totalMembers = 50;

      function renderMembers(filterText) {
        if (!membersList) return;
        const query = (filterText || '').trim().toLowerCase();
        membersList.innerHTML = '';

        for (let i = 1; i <= totalMembers; i++) {
          const numStr = String(i).padStart(2, '0');
          const label = 'Membro ' + numStr;
          if (!query || label.toLowerCase().includes(query) || numStr.includes(query)) {
            const item = document.createElement('div');
            item.className = 'member-pill';
            item.innerHTML = '<span class="member-num">#' + numStr + '</span><span>' + label + '</span>';
            membersList.appendChild(item);
          }
        }
      }

      renderMembers('');

      if (memberSearch) {
        memberSearch.addEventListener('input', function () {
          renderMembers(memberSearch.value);
        });
      }

      // Formulário Fale com a gente
      const contactForm = document.getElementById('contactForm');
      const contactFeedback = document.getElementById('contactFeedback');

      if (contactForm && contactFeedback) {
        contactForm.addEventListener('submit', function (event) {
          event.preventDefault();
          const nameVal = document.getElementById('contactName').value.trim();
          contactFeedback.textContent = 'Mensagem registrada para a administração, ' + (nameVal || 'membro') + '.';
          contactForm.reset();
        });
      }
    })();
  </script>
</body>
</html>
