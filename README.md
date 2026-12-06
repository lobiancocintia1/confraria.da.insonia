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
      overflow-x: hidden;
      min-height: 100vh;
      background: var(--night);
      color: var(--cream);
      font-family: var(--sans);
      -webkit-font-smoothing: antialiased;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      display: flex;
      flex-direction: column;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    button, a {
      cursor: pointer;
      pointer-events: auto;
      touch-action: manipulation;
    }

    button:focus-visible,
    a:focus-visible,
    input:focus-visible {
      outline: 2px solid var(--gold);
      outline-offset: 2px;
    }

    .wrap {
      width: min(1240px, 93%);
      margin: 0 auto;
    }

    .topbar {
      min-height: 84px;
      padding: 12px 0;
      border-bottom: 1px solid #ffffff22;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      flex-wrap: wrap;
      position: relative;
      z-index: 100;
      background: var(--night);
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 11px;
      font: 700 clamp(17px, 2vw, 26px) var(--serif);
      letter-spacing: 0.05em;
      color: var(--cream);
      text-align: left;
      flex-shrink: 0;
      background: none;
      border: none;
      padding: 0;
    }

    .sigil {
      width: 36px;
      height: 36px;
      display: grid;
      place-items: center;
      border: 1.5px solid var(--gold);
      border-radius: 50%;
      color: var(--gold);
      font: 21px var(--serif);
      flex-shrink: 0;
    }

    .nav-wrapper {
      display: flex;
      flex-direction: row;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
      position: relative;
      z-index: 101;
    }

    .nav-boxes {
      display: flex;
      flex-wrap: wrap;
      gap: 7px;
      align-items: center;
      justify-content: center;
    }

    .nav-extra-row {
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .box-btn {
      background: #102544;
      border: 1.5px solid #d7b56d99;
      color: var(--cream);
      padding: 8px 11px;
      border-radius: 8px;
      font: 700 11.5px var(--sans);
      letter-spacing: 0.02em;
      white-space: nowrap;
      position: relative;
      z-index: 102;
      transition: background 0.2s ease, border-color 0.2s ease, color 0.2s ease, transform 0.15s ease;
    }

    .box-btn:hover {
      border-color: var(--gold);
      color: var(--gold);
      background: #18365c;
      transform: translateY(-1px);
    }

    .box-btn.active {
      background: var(--gold);
      color: #091526;
      border-color: var(--gold);
    }

    main {
      flex: 1;
      display: flex;
      align-items: center;
      padding: 20px 0 28px;
      min-height: 0;
      position: relative;
      z-index: 10;
    }

    .page-view {
      display: none;
      width: 100%;
      position: relative;
      z-index: 10;
    }

    .page-view.active {
      display: block;
    }

    .hero {
      display: grid;
      grid-template-columns: 0.92fr 1.08fr;
      align-items: center;
      gap: 32px;
    }

    .hero-copy {
      position: relative;
      z-index: 20;
    }

    .eyebrow {
      color: var(--gold);
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.2em;
      margin: 0;
    }

    .hero h1 {
      font: 400 clamp(38px, 5.2vw, 72px)/0.98 var(--serif);
      letter-spacing: -0.03em;
      margin: 14px 0;
    }

    .hero h1 em {
      font-weight: 400;
      font-style: italic;
      color: var(--gold);
    }

    .hero-copy > p:not(.eyebrow) {
      max-width: 460px;
      color: #c0c5cd;
      font: 15px/1.65 var(--serif);
      margin: 0;
    }

    .actions {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      align-items: center;
      margin-top: 22px;
      position: relative;
      z-index: 25;
    }

    .button {
      display: inline-block;
      padding: 12px 18px;
      border-radius: 6px;
      background: var(--gold);
      color: #111a28;
      font-size: 12px;
      font-weight: bold;
      letter-spacing: 0.04em;
      border: none;
      transition: filter 0.2s ease, transform 0.15s ease;
    }

    .button:hover {
      filter: brightness(1.06);
      transform: translateY(-1px);
    }

    .button-outline {
      display: inline-block;
      padding: 11px 16px;
      border-radius: 6px;
      border: 1px solid #d7b56d88;
      color: var(--gold);
      font-size: 12px;
      background: transparent;
      transition: background 0.2s ease, color 0.2s ease;
    }

    .button-outline:hover {
      background: #d7b56d18;
    }

    .hero-art {
      height: 410px;
      min-height: 295px;
      position: relative;
      overflow: hidden;
      border-radius: 14px;
      border: 1px solid #ffffff14;
      background: radial-gradient(circle at 76% 22%, #1d406b 0%, #0f2340 44%, #071426 84%);
      pointer-events: none;
      z-index: 1;
    }

    .moon {
      width: 124px;
      height: 124px;
      border-radius: 50%;
      position: absolute;
      right: 10%;
      top: 8%;
      background: radial-gradient(circle at 35% 30%, #fff6d9, #d7b56d 58%, #ad8642);
      box-shadow: 0 0 55px #d7b56d88, 0 0 140px #d7b56d33;
      z-index: 1;
      pointer-events: none;
    }

    .moon:after {
      content: '';
      position: absolute;
      width: 116px;
      height: 116px;
      border-radius: 50%;
      left: 25px;
      top: -11px;
      background: #122a4b;
    }

    .orbit {
      position: absolute;
      width: 240px;
      height: 82px;
      right: 1%;
      top: 13%;
      border: 1px solid #d7b56d55;
      border-radius: 50%;
      transform: rotate(-22deg);
      pointer-events: none;
    }

    .coruja-container {
      position: absolute;
      left: 2%;
      bottom: 12px;
      width: min(370px, 78%);
      max-height: 92%;
      z-index: 2;
      transform-origin: bottom center;
      will-change: transform;
      pointer-events: none;
      animation: corujaHeroAnim 3.8s ease-in-out infinite;
    }

    .coruja-svg {
      width: 100%;
      height: auto;
      max-height: 390px;
      display: block;
      overflow: visible;
      pointer-events: none;
    }

    .star {
      position: absolute;
      color: var(--gold);
      font-size: 18px;
      z-index: 1;
      pointer-events: none;
    }

    .s1 { left: 14%; top: 12%; }
    .s2 { left: 46%; top: 9%; font-size: 13px; }
    .s3 { right: 8%; top: 46%; font-size: 14px; }
    .s4 { left: 28%; top: 22%; font-size: 11px; }

    .art-note {
      position: absolute;
      right: 16px;
      bottom: 10px;
      font: italic 12px var(--serif);
      color: #e1d2ae;
      z-index: 3;
      pointer-events: none;
    }

    .intro-box {
      display: grid;
      grid-template-columns: 312px minmax(0, 1fr);
      gap: 36px;
      align-items: center;
      background: #ffffff05;
      border: 1px solid #ffffff1a;
      padding: 36px;
      border-radius: 10px;
    }

    .history-left {
      width: 100%;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 14px;
    }

    .history-owl-box {
      width: 100%;
      max-width: 312px;
      min-height: 248px;
      padding: 16px;
      border-radius: 12px;
      border: 1px solid #d7b56d55;
      background: radial-gradient(circle at 50% 25%, #1d406b 0%, #0f2340 68%, #071426 100%);
      display: flex;
      align-items: center;
      justify-content: center;
      pointer-events: none;
    }

    .history-owl-svg {
      width: 276px;
      height: 220px;
      max-width: 100%;
      display: block;
      overflow: visible;
    }

    .section-title {
      font: 400 clamp(30px, 4.5vw, 50px)/1.12 var(--serif);
      letter-spacing: -0.02em;
      margin: 12px 0 18px;
    }

    .section-title span, .section-title em {
      color: var(--gold);
      font-style: italic;
    }

    .intro-copy p {
      color: #c5ccd6;
      font: 16px/1.8 var(--serif);
      max-width: 720px;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 18px;
      margin-top: 24px;
    }

    .card {
      border: 1px solid #ffffff22;
      padding: 24px;
      background: #ffffff06;
      border-radius: 8px;
    }

    .card-num { color: var(--gold); font: italic 16px var(--serif); }
    .card h3 { font: 400 22px var(--serif); margin: 14px 0 10px; }
    .card p { font-size: 14px; line-height: 1.7; color: var(--muted); margin: 0; }

    .admins-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 16px;
      margin-top: 24px;
    }

    .profile-card {
      border: 1px solid #ffffff24;
      background: #ffffff07;
      padding: 12px;
      border-radius: 8px;
      display: flex;
      flex-direction: column;
    }

    .portrait {
      height: 210px;
      display: grid;
      place-items: center;
      background: radial-gradient(circle at 50% 36%, #24466d, #102544 62%, #0b1b30);
      position: relative;
      overflow: hidden;
      border-radius: 6px;
    }

    .portrait img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .portrait-placeholder {
      text-align: center;
      color: #e3d6b7;
    }

    .portrait-placeholder .moon-icon {
      font: 50px var(--serif);
      color: #d7b56d99;
      display: block;
      margin-bottom: 6px;
    }

    .portrait-placeholder span {
      font-size: 10px;
      letter-spacing: 0.14em;
      text-transform: uppercase;
    }

    .details { padding: 14px 6px 6px; }
    .role { color: var(--gold); font-size: 10px; letter-spacing: 0.15em; text-transform: uppercase; }
    .name { font: 400 20px var(--serif); margin: 6px 0 8px; }
    .caption { font: 13px/1.6 var(--serif); color: var(--muted); margin: 0; }

    .members-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      flex-wrap: wrap;
      gap: 16px;
      margin-bottom: 20px;
    }

    .search-box {
      padding: 12px 15px;
      border-radius: 6px;
      border: 1px solid #d7b56d66;
      background: #0d1f38;
      color: var(--cream);
      font-size: 14px;
      width: min(320px, 100%);
      outline: none;
    }

    .search-box:focus {
      border-color: var(--gold);
    }

    .members-grid {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 14px;
      max-height: 62vh;
      overflow-y: auto;
      padding-right: 4px;
      -webkit-overflow-scrolling: touch;
    }

    .member-card {
      border: 1px solid #ffffff1f;
      background: #ffffff06;
      border-radius: 8px;
      padding: 10px;
    }

    .member-photo {
      height: 135px;
      border-radius: 5px;
      background: radial-gradient(circle at 50% 35%, #1d3c61, #0c1c33);
      display: grid;
      place-items: center;
      text-align: center;
      color: #d7b56dcc;
      font-size: 11px;
      overflow: hidden;
    }

    .member-photo img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .member-info { padding-top: 10px; }
    .member-num { color: var(--gold); font-size: 10px; letter-spacing: 0.12em; text-transform: uppercase; }
    .member-name { font: 600 15px var(--serif); margin: 4px 0; color: var(--cream); }
    .member-caption { font: 12px/1.5 var(--serif); color: var(--muted); margin: 0; }

    /* Tela Fale com a gente: corujas soltas, sem caixa, uma à esquerda e outra à direita */
    .join-box {
      display: grid;
      grid-template-columns: 185px minmax(0, 1fr) 185px;
      align-items: center;
      gap: 24px;
      text-align: center;
      background: var(--gold);
      color: #111a28;
      padding: 40px 24px;
      border-radius: 12px;
      overflow: visible;
    }

    .join-center {
      min-width: 0;
      position: relative;
      z-index: 15;
    }

    .join-owl {
      width: 185px;
      height: 155px;
      padding: 0;
      margin: 0 auto;
      background: transparent;
      border: none;
      border-radius: 0;
      box-shadow: none;
      display: flex;
      align-items: center;
      justify-content: center;
      pointer-events: none;
      will-change: transform;
      position: relative;
      z-index: 5;
    }

    .join-owl-esq {
      animation: corujaEsqAnim 3.4s ease-in-out infinite;
    }

    .join-owl-dir {
      animation: corujaDirAnim 3.4s ease-in-out infinite;
    }

    .join-owl-svg {
      width: 172px;
      height: 142px;
      display: block;
      flex-shrink: 0;
      overflow: visible;
      pointer-events: none;
    }

    .asa-esq {
      transform-box: fill-box;
      transform-origin: 96% 78%;
      will-change: transform;
      animation: asaEsqAnim 2.2s ease-in-out infinite;
    }

    .asa-dir {
      transform-box: fill-box;
      transform-origin: 4% 78%;
      will-change: transform;
      animation: asaDirAnim 2.2s ease-in-out infinite;
    }

    @keyframes corujaHeroAnim {
      0%, 100% {
        transform: translateY(0px) rotate(-5deg);
      }
      50% {
        transform: translateY(-6px) rotate(-3.2deg);
      }
    }

    @keyframes corujaEsqAnim {
      0%, 100% {
        transform: translateY(0px) rotate(-3deg);
      }
      50% {
        transform: translateY(-7px) rotate(3.5deg);
      }
    }

    @keyframes corujaDirAnim {
      0%, 100% {
        transform: translateY(-6px) rotate(3deg);
      }
      50% {
        transform: translateY(1px) rotate(-3.5deg);
      }
    }

    @keyframes asaEsqAnim {
      0%, 100% {
        transform: rotate(0deg);
      }
      50% {
        transform: rotate(-10deg);
      }
    }

    @keyframes asaDirAnim {
      0%, 100% {
        transform: rotate(0deg);
      }
      50% {
        transform: rotate(10deg);
      }
    }

    @media (prefers-reduced-motion: reduce) {
      .coruja-container,
      .join-owl-esq,
      .join-owl-dir,
      .asa-esq,
      .asa-dir {
        animation: none;
      }
    }

    .join-box h2 {
      font: 400 clamp(32px, 5vw, 56px)/1.08 var(--serif);
      margin: 14px 0;
    }

    .join-box p {
      font: 15px/1.75 var(--serif);
      max-width: 560px;
      margin: 0 auto 24px;
    }

    .join-box .button {
      background: var(--night);
      color: var(--cream);
    }

    .whatsapp-box {
      text-align: center;
      background: #ffffff06;
      border: 1px solid #d7b56d55;
      padding: 44px 28px;
      border-radius: 12px;
      max-width: 760px;
      margin: 0 auto;
    }

    .whatsapp-box h2 {
      font: 400 clamp(30px, 4.8vw, 50px)/1.12 var(--serif);
      margin: 14px 0 16px;
    }

    .whatsapp-box p {
      font: 16px/1.8 var(--serif);
      color: #c8cfd8;
      max-width: 600px;
      margin: 0 auto 26px;
    }

    footer {
      border-top: 1px solid #ffffff1c;
      padding: 14px 0;
      color: #929ba7;
      font-size: 12px;
      position: relative;
      z-index: 10;
    }

    .foot {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 12px;
    }

    @media (max-width: 1180px) {
      .nav-wrapper {
        flex-direction: column;
        width: 100%;
      }
      .nav-extra-row {
        width: 100%;
        justify-content: center;
      }
      .nav-extra-row .box-btn {
        margin: 0 auto;
      }
    }

    @media (max-width: 1024px) {
      .hero-art {
        height: 380px;
      }
      .intro-box {
        grid-template-columns: 270px minmax(0, 1fr);
        gap: 24px;
      }
      .join-box {
        grid-template-columns: 150px minmax(0, 1fr) 150px;
        gap: 16px;
        padding: 36px 18px;
      }
      .join-owl {
        width: 150px;
        height: 125px;
      }
      .join-owl-svg {
        width: 138px;
        height: 114px;
      }
      .admins-grid { grid-template-columns: repeat(2, 1fr); }
      .members-grid { grid-template-columns: repeat(3, 1fr); }
    }

    @media (max-width: 760px) {
      main {
        align-items: flex-start;
        padding: 20px 0 32px;
      }

      .topbar {
        min-height: auto;
        padding: 14px 0;
      }

      .nav-wrapper {
        width: 100%;
        flex-direction: column;
      }

      .nav-boxes {
        display: grid;
        grid-template-columns: repeat(2, 1fr);
        width: 100%;
        gap: 8px;
      }

      .nav-extra-row {
        width: 100%;
        justify-content: center;
      }

      .nav-extra-row .box-btn {
        width: min(260px, 100%);
        margin: 0 auto;
      }

      .box-btn {
        width: 100%;
        padding: 11px 10px;
        text-align: center;
        white-space: normal;
      }

      .hero {
        grid-template-columns: 1fr;
        gap: 24px;
      }

      .actions .button,
      .actions .button-outline {
        flex: 1 1 auto;
        text-align: center;
      }

      .hero-art {
        height: 350px;
      }

      .coruja-container {
        width: min(300px, 82%);
        max-height: 85%;
        left: 3%;
        bottom: 22px;
      }

      .coruja-svg {
        max-height: 290px;
      }

      .moon {
        width: 100px;
        height: 100px;
        right: 7%;
        top: 7%;
      }

      .moon:after {
        width: 94px;
        height: 94px;
        left: 20px;
        top: -10px;
      }

      .orbit {
        width: 196px;
        height: 68px;
        right: 0;
        top: 11%;
      }

      .art-note {
        right: 12px;
        bottom: 8px;
        font-size: 11px;
      }

      .intro-box {
        grid-template-columns: 1fr;
        padding: 22px;
        gap: 18px;
      }

      .history-owl-box {
        max-width: 260px;
      }

      .join-box {
        grid-template-columns: repeat(2, 1fr);
        padding: 28px 16px;
        gap: 16px;
      }

      .join-center {
        grid-column: 1 / -1;
      }

      .join-owl {
        width: 136px;
        height: 114px;
      }

      .join-owl-svg {
        width: 122px;
        height: 100px;
      }

      .cards { grid-template-columns: 1fr; }
      .admins-grid { grid-template-columns: 1fr; }
      .members-grid {
        grid-template-columns: repeat(2, 1fr);
        max-height: none;
        overflow-y: visible;
      }

      .whatsapp-box {
        padding: 32px 20px;
      }

      .foot {
        flex-direction: column;
        align-items: flex-start;
      }
    }
  </style>
</head>
<body>
  <header class="wrap topbar">
    <button type="button" class="brand" data-target="inicio">
      <span class="sigil">☾</span>
      <span>CONFRARIA DA INSÔNIA</span>
    </button>

    <nav class="nav-wrapper" aria-label="Navegação por caixas">
      <div class="nav-boxes">
        <button type="button" class="box-btn active" data-target="inicio">Início</button>
        <button type="button" class="box-btn" data-target="historia">Nossa História</button>
        <button type="button" class="box-btn" data-target="essencia">Nossa Essência</button>
        <button type="button" class="box-btn" data-target="administradores">Administradores</button>
        <button type="button" class="box-btn" data-target="membros">Membros (50)</button>
        <button type="button" class="box-btn" data-target="contato">Fale com a gente</button>
      </div>
      <div class="nav-extra-row">
        <button type="button" class="box-btn" data-target="whatsapp">Grupo WhatsApp</button>
      </div>
    </nav>
  </header>

  <main class="wrap">
    <!-- INÍCIO -->
    <section class="page-view active" id="page-inicio">
      <div class="hero">
        <div class="hero-copy">
          <p class="eyebrow">Amizade que não tem hora</p>
          <h1>A noite é<br>nossa, <em>juntos.</em></h1>
          <p>Uma turma que começou numa conversa de WhatsApp e descobriu que algumas amizades deixam qualquer madrugada mais leve.</p>
          <div class="actions">
            <button type="button" class="button" data-target="historia">Conheça a Confraria →</button>
            <button type="button" class="button-outline" data-target="membros">Ver os 50 Membros</button>
          </div>
        </div>

        <div class="hero-art" aria-label="Coruja coroada de asas abertas com espada e faixa Confraria da Insônia apreciando a lua dourada">
          <div class="orbit"></div>
          <div class="moon"></div>

          <div class="coruja-container" id="corujaSlot">
            <svg class="coruja-svg" viewBox="0 0 680 560" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Brasão da Confraria da Insônia">
              <defs>
                <linearGradient id="owlGrad" x1="0%" y1="0%" x2="0%" y2="100%">
                  <stop offset="0%" stop-color="#ffffff"/>
                  <stop offset="55%" stop-color="#e9e1cf"/>
                  <stop offset="100%" stop-color="#c9b07a"/>
                </linearGradient>
              </defs>

              <g>
                <g class="asa-esq">
                  <path d="M285,215 C215,165 130,95 56,28 C85,92 122,135 175,168 C120,145 75,120 38,92 C78,145 125,175 182,196 C125,185 82,172 46,156 C92,196 145,216 202,226 C145,228 104,225 68,218 C116,248 172,256 228,255 C180,268 142,272 106,272 C156,292 212,292 266,282 Z" fill="url(#owlGrad)" stroke="#09111e" stroke-width="4" stroke-linejoin="round"/>
                  <path d="M275,222 L95,68 M268,236 L78,125 M262,250 L88,180 M260,264 L112,235 M262,276 L148,274" stroke="#09111e" stroke-width="5" stroke-linecap="round"/>
                </g>

                <g class="asa-dir">
                  <path d="M395,215 C465,165 550,95 624,28 C595,92 558,135 505,168 C560,145 605,120 642,92 C602,145 555,175 498,196 C555,185 598,172 634,156 C588,196 535,216 478,226 C535,228 576,225 612,218 C564,248 508,256 452,255 C500,268 538,272 574,272 C524,292 468,292 414,282 Z" fill="url(#owlGrad)" stroke="#09111e" stroke-width="4" stroke-linejoin="round"/>
                  <path d="M405,222 L585,68 M412,236 L602,125 M418,250 L592,180 M420,264 L568,235 M418,276 L532,274" stroke="#09111e" stroke-width="5" stroke-linecap="round"/>
                </g>

                <path d="M282,145 L272,92 L304,116 L340,74 L376,116 L408,92 L398,145 Z" fill="url(#owlGrad)" stroke="#09111e" stroke-width="4.5" stroke-linejoin="round"/>
                <rect x="280" y="136" width="120" height="14" rx="4" fill="#d7b56d" stroke="#09111e" stroke-width="3.5"/>
                <circle cx="340" cy="68" r="7" fill="#d7b56d" stroke="#09111e" stroke-width="3"/>
                <circle cx="270" cy="86" r="5.5" fill="#d7b56d" stroke="#09111e" stroke-width="2.5"/>
                <circle cx="410" cy="86" r="5.5" fill="#d7b56d" stroke="#09111e" stroke-width="2.5"/>
                <polygon points="340,104 348,118 340,132 332,118" fill="#09111e"/>

                <rect x="331" y="268" width="18" height="44" rx="3" fill="#d7b56d" stroke="#09111e" stroke-width="3.5"/>
                <line x1="331" y1="278" x2="349" y2="278" stroke="#09111e" stroke-width="3"/>
                <line x1="331" y1="288" x2="349" y2="288" stroke="#09111e" stroke-width="3"/>
                <line x1="331" y1="298" x2="349" y2="298" stroke="#09111e" stroke-width="3"/>
                <path d="M296,312 L384,312 L374,326 L306,326 Z" fill="#d7b56d" stroke="#09111e" stroke-width="4"/>
                <polygon points="319,398 361,398 357,502 340,546 323,502" fill="url(#owlGrad)" stroke="#09111e" stroke-width="4.5" stroke-linejoin="round"/>
                <line x1="340" y1="398" x2="340" y2="536" stroke="#09111e" stroke-width="4"/>

                <path d="M288,150 C286,178 284,205 296,222 C312,238 368,238 384,222 C396,205 394,178 392,150 C374,162 356,164 340,164 C324,164 306,162 288,150 Z" fill="url(#owlGrad)" stroke="#09111e" stroke-width="4.5"/>
                <path d="M294,172 L334,190 L340,184 L346,190 L386,172 L378,162 L340,178 L302,162 Z" fill="#09111e"/>
                <ellipse cx="317" cy="192" rx="13" ry="9" fill="#09111e"/>
                <circle cx="319" cy="191" r="4.5" fill="#ffffff"/>
                <ellipse cx="363" cy="192" rx="13" ry="9" fill="#09111e"/>
                <circle cx="361" cy="191" r="4.5" fill="#ffffff"/>
                <polygon points="331,196 349,196 340,224" fill="#d7b56d" stroke="#09111e" stroke-width="3.5" stroke-linejoin="round"/>

                <path d="M286,222 C270,255 276,300 302,322 L378,322 C404,300 410,255 394,222 C370,236 310,236 286,222 Z" fill="url(#owlGrad)" stroke="#09111e" stroke-width="4.5"/>
                <path d="M302,248 Q320,262 340,248 Q360,262 378,248 M296,270 Q318,286 340,270 Q362,286 384,270 M304,292 Q322,306 340,292 Q358,306 376,292" fill="none" stroke="#09111e" stroke-width="4" stroke-linecap="round"/>

                <path d="M306,308 C300,316 300,328 308,332 C314,328 314,316 312,308 M318,308 C314,318 314,330 322,334 C328,330 328,318 325,308 M362,308 C358,318 358,330 364,334 C372,330 372,318 368,308 M374,308 C370,316 370,328 376,332 C384,328 384,316 378,308" fill="#d7b56d" stroke="#09111e" stroke-width="3.5"/>

                <path d="M104,348 C62,340 34,354 12,376 C44,374 66,382 82,394 C50,396 30,408 16,424 C54,418 82,422 104,432 Z" fill="#dcd3be" stroke="#09111e" stroke-width="4" stroke-linejoin="round"/>
                <path d="M576,348 C618,340 646,354 668,376 C636,374 614,382 598,394 C630,396 650,408 664,424 C626,418 598,422 576,432 Z" fill="#dcd3be" stroke="#09111e" stroke-width="4" stroke-linejoin="round"/>

                <path d="M90,332 Q340,360 590,332 L580,424 Q340,450 100,424 Z" fill="#fbf7ee" stroke="#09111e" stroke-width="5" stroke-linejoin="round"/>
                <path d="M102,343 Q340,369 578,343 L569,413 Q340,437 111,413 Z" fill="none" stroke="#b58d3d" stroke-width="2.5"/>

                <text x="340" y="397" text-anchor="middle" fill="#09111e" font-family="Georgia, 'Times New Roman', serif" font-weight="900" font-size="31">
                  Confraria da Insônia
                </text>
              </g>
            </svg>
          </div>

          <span class="star s1">✦</span>
          <span class="star s2">✧</span>
          <span class="star s3">✧</span>
          <span class="star s4">✦</span>
          <span class="art-note">sob a lua, a Confraria vigia a noite</span>
        </div>
      </div>
    </section>

    <!-- NOSSA HISTÓRIA -->
    <section class="page-view" id="page-historia">
      <div class="intro-box">
        <div class="history-left">
          <p class="eyebrow">01 / Nossa história</p>
          <div class="history-owl-box">
            <svg class="history-owl-svg" width="276" height="220" viewBox="0 0 680 560" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Brasão da Confraria da Insônia">
              <defs>
                <linearGradient id="owlGradHistoria" x1="0%" y1="0%" x2="0%" y2="100%">
                  <stop offset="0%" stop-color="#ffffff"/>
                  <stop offset="55%" stop-color="#e9e1cf"/>
                  <stop offset="100%" stop-color="#c9b07a"/>
                </linearGradient>
              </defs>

              <g>
                <g class="asa-esq">
                  <path d="M285,215 C215,165 130,95 56,28 C85,92 122,135 175,168 C120,145 75,120 38,92 C78,145 125,175 182,196 C125,185 82,172 46,156 C92,196 145,216 202,226 C145,228 104,225 68,218 C116,248 172,256 228,255 C180,268 142,272 106,272 C156,292 212,292 266,282 Z" fill="url(#owlGradHistoria)" stroke="#09111e" stroke-width="4" stroke-linejoin="round"/>
                  <path d="M275,222 L95,68 M268,236 L78,125 M262,250 L88,180 M260,264 L112,235 M262,276 L148,274" stroke="#09111e" stroke-width="5" stroke-linecap="round"/>
                </g>

                <g class="asa-dir">
                  <path d="M395,215 C465,165 550,95 624,28 C595,92 558,135 505,168 C560,145 605,120 642,92 C602,145 555,175 498,196 C555,185 598,172 634,156 C588,196 535,216 478,226 C535,228 576,225 612,218 C564,248 508,256 452,255 C500,268 538,272 574,272 C524,292 468,292 414,282 Z" fill="url(#owlGradHistoria)" stroke="#09111e" stroke-width="4" stroke-linejoin="round"/>
                  <path d="M405,222 L585,68 M412,236 L602,125 M418,250 L592,180 M420,264 L568,235 M418,276 L532,274" stroke="#09111e" stroke-width="5" stroke-linecap="round"/>
                </g>

                <path d="M282,145 L272,92 L304,116 L340,74 L376,116 L408,92 L398,145 Z" fill="url(#owlGradHistoria)" stroke="#09111e" stroke-width="4.5" stroke-linejoin="round"/>
                <rect x="280" y="136" width="120" height="14" rx="4" fill="#d7b56d" stroke="#09111e" stroke-width="3.5"/>
                <circle cx="340" cy="68" r="7" fill="#d7b56d" stroke="#09111e" stroke-width="3"/>
                <circle cx="270" cy="86" r="5.5" fill="#d7b56d" stroke="#09111e" stroke-width="2.5"/>
                <circle cx="410" cy="86" r="5.5" fill="#d7b56d" stroke="#09111e" stroke-width="2.5"/>
                <polygon points="340,104 348,118 340,132 332,118" fill="#09111e"/>

                <rect x="331" y="268" width="18" height="44" rx="3" fill="#d7b56d" stroke="#09111e" stroke-width="3.5"/>
                <line x1="331" y1="278" x2="349" y2="278" stroke="#09111e" stroke-width="3"/>
                <line x1="331" y1="288" x2="349" y2="288" stroke="#09111e" stroke-width="3"/>
                <line x1="331" y1="298" x2="349" y2="298" stroke="#09111e" stroke-width="3"/>
                <path d="M296,312 L384,312 L374,326 L306,326 Z" fill="#d7b56d" stroke="#09111e" stroke-width="4"/>
                <polygon points="319,398 361,398 357,502 340,546 323,502" fill="url(#owlGradHistoria)" stroke="#09111e" stroke-width="4.5" stroke-linejoin="round"/>
                <line x1="340" y1="398" x2="340" y2="536" stroke="#09111e" stroke-width="4"/>

                <path d="M288,150 C286,178 284,205 296,222 C312,238 368,238 384,222 C396,205 394,178 392,150 C374,162 356,164 340,164 C324,164 306,162 288,150 Z" fill="url(#owlGradHistoria)" stroke="#09111e" stroke-width="4.5"/>
                <path d="M294,172 L334,190 L340,184 L346,190 L386,172 L378,162 L340,178 L302,162 Z" fill="#09111e"/>
                <ellipse cx="317" cy="192" rx="13" ry="9" fill="#09111e"/>
                <circle cx="319" cy="191" r="4.5" fill="#ffffff"/>
                <ellipse cx="363" cy="192" rx="13" ry="9" fill="#09111e"/>
                <circle cx="361" cy="191" r="4.5" fill="#ffffff"/>
                <polygon points="331,196 349,196 340,224" fill="#d7b56d" stroke="#09111e" stroke-width="3.5" stroke-linejoin="round"/>

                <path d="M286,222 C270,255 276,300 302,322 L378,322 C404,300 410,255 394,222 C370,236 310,236 286,222 Z" fill="url(#owlGradHistoria)" stroke="#09111e" stroke-width="4.5"/>
                <path d="M302,248 Q320,262 340,248 Q360,262 378,248 M296,270 Q318,286 340,270 Q362,286 384,270 M304,292 Q322,306 340,292 Q358,306 376,292" fill="none" stroke="#09111e" stroke-width="4" stroke-linecap="round"/>

                <path d="M306,308 C300,316 300,328 308,332 C314,328 314,316 312,308 M318,308 C314,318 314,330 322,334 C328,330 328,318 325,308 M362,308 C358,318 358,330 364,334 C372,330 372,318 368,308 M374,308 C370,316 370,328 376,332 C384,328 384,316 378,308" fill="#d7b56d" stroke="#09111e" stroke-width="3.5"/>

                <path d="M104,348 C62,340 34,354 12,376 C44,374 66,382 82,394 C50,396 30,408 16,424 C54,418 82,422 104,432 Z" fill="#dcd3be" stroke="#09111e" stroke-width="4" stroke-linejoin="round"/>
                <path d="M576,348 C618,340 646,354 668,376 C636,374 614,382 598,394 C630,396 650,408 664,424 C626,418 598,422 576,432 Z" fill="#dcd3be" stroke="#09111e" stroke-width="4" stroke-linejoin="round"/>

                <path d="M90,332 Q340,360 590,332 L580,424 Q340,450 100,424 Z" fill="#fbf7ee" stroke="#09111e" stroke-width="5" stroke-linejoin="round"/>
                <path d="M102,343 Q340,369 578,343 L569,413 Q340,437 111,413 Z" fill="none" stroke="#b58d3d" stroke-width="2.5"/>

                <text x="340" y="397" text-anchor="middle" fill="#09111e" font-family="Georgia, 'Times New Roman', serif" font-weight="900" font-size="31">
                  Confraria da Insônia
                </text>
              </g>
            </svg>
          </div>
        </div>

        <div class="intro-copy">
          <h2 class="section-title">Uma mensagem virou grupo.<br><span>O grupo virou amizade.</span></h2>
          <p>A Confraria da Insônia nasceu entre amigos no WhatsApp: papo que atravessa a noite, piadas que só a gente entende e aquela presença que faz diferença mesmo à distância.</p>
          <p>Criamos este espaço para dar mais visibilidade à nossa turma e compartilhar um pouco do que nos conecta. Porque amizade boa merece ser celebrada — de dia, de noite e em qualquer lugar.</p>
          <div class="actions">
            <button type="button" class="button" data-target="essencia">Próxima: Nossa Essência →</button>
          </div>
        </div>
      </div>
    </section>

    <!-- NOSSA ESSÊNCIA -->
    <section class="page-view" id="page-essencia">
      <p class="eyebrow">02 / Nossa essência</p>
      <h2 class="section-title">Mais que noites em claro. <span>Uma turma de verdade.</span></h2>
      <div class="cards">
        <article class="card">
          <span class="card-num">01</span>
          <h3>Amizade sem relógio</h3>
          <p>Tem conversa que não olha a hora. E amizade que está ali quando importa.</p>
        </article>
        <article class="card">
          <span class="card-num">02</span>
          <h3>Humor de madrugada</h3>
          <p>Memes, histórias e referências que fazem sentido até quando ninguém mais entende.</p>
        </article>
        <article class="card">
          <span class="card-num">03</span>
          <h3>Presença, mesmo longe</h3>
          <p>Cada pessoa traz seu jeito. Juntas, fazemos da Confraria um lugar nosso.</p>
        </article>
      </div>
      <div class="actions">
        <button type="button" class="button" data-target="administradores">Conhecer os Administradores →</button>
      </div>
    </section>

    <!-- ADMINISTRADORES -->
    <section class="page-view" id="page-administradores">
      <p class="eyebrow">Quem cuida da Confraria</p>
      <h2 class="section-title">Os 4 Administradores das <em>madrugadas.</em></h2>
      <div class="admins-grid">
        <article class="profile-card">
          <div class="portrait">
            <div class="portrait-placeholder">
              <span class="moon-icon">☾</span>
              <span>Foto Admin 1</span>
            </div>
          </div>
          <div class="details">
            <span class="role">Administrador(a) 01</span>
            <h3 class="name">Nome do Admin 1</h3>
            <p class="caption">Legenda curta sobre este administrador e sua participação na Confraria.</p>
          </div>
        </article>

        <article class="profile-card">
          <div class="portrait">
            <div class="portrait-placeholder">
              <span class="moon-icon">☾</span>
              <span>Foto Admin 2</span>
            </div>
          </div>
          <div class="details">
            <span class="role">Administrador(a) 02</span>
            <h3 class="name">Nome do Admin 2</h3>
            <p class="caption">Legenda curta sobre este administrador e sua participação na Confraria.</p>
          </div>
        </article>

        <article class="profile-card">
          <div class="portrait">
            <div class="portrait-placeholder">
              <span class="moon-icon">☾</span>
              <span>Foto Admin 3</span>
            </div>
          </div>
          <div class="details">
            <span class="role">Administrador(a) 03</span>
            <h3 class="name">Nome do Admin 3</h3>
            <p class="caption">Legenda curta sobre este administrador e sua participação na Confraria.</p>
          </div>
        </article>

        <article class="profile-card">
          <div class="portrait">
            <div class="portrait-placeholder">
              <span class="moon-icon">☾</span>
              <span>Foto Admin 4</span>
            </div>
          </div>
          <div class="details">
            <span class="role">Administrador(a) 04</span>
            <h3 class="name">Nome do Admin 4</h3>
            <p class="caption">Legenda curta sobre este administrador e sua participação na Confraria.</p>
          </div>
        </article>
      </div>
    </section>

    <!-- MEMBROS (50) -->
    <section class="page-view" id="page-membros">
      <div class="members-header">
        <div>
          <p class="eyebrow">Nossa Turma</p>
          <h2 class="section-title" style="margin-bottom:0">Membros da <em>Confraria</em> (50)</h2>
        </div>
        <input class="search-box" type="text" id="buscaMembro" placeholder="Buscar membro por número ou nome...">
      </div>
      <div class="members-grid" id="listaMembros"></div>
    </section>

    <!-- FALE COM A GENTE -->
    <section class="page-view" id="page-contato">
      <div class="join-box">
        <div class="join-owl join-owl-esq" aria-hidden="true">
          <svg class="join-owl-svg" width="172" height="142" viewBox="0 0 680 560" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Coruja da Confraria da Insônia à esquerda">
            <defs>
              <linearGradient id="owlGradContatoEsq" x1="0%" y1="0%" x2="0%" y2="100%">
                <stop offset="0%" stop-color="#ffffff"/>
                <stop offset="55%" stop-color="#e9e1cf"/>
                <stop offset="100%" stop-color="#c9b07a"/>
              </linearGradient>
            </defs>

            <g>
              <g class="asa-esq">
                <path d="M285,215 C215,165 130,95 56,28 C85,92 122,135 175,168 C120,145 75,120 38,92 C78,145 125,175 182,196 C125,185 82,172 46,156 C92,196 145,216 202,226 C145,228 104,225 68,218 C116,248 172,256 228,255 C180,268 142,272 106,272 C156,292 212,292 266,282 Z" fill="url(#owlGradContatoEsq)" stroke="#09111e" stroke-width="4.5" stroke-linejoin="round"/>
                <path d="M275,222 L95,68 M268,236 L78,125 M262,250 L88,180 M260,264 L112,235 M262,276 L148,274" stroke="#09111e" stroke-width="5" stroke-linecap="round"/>
              </g>

              <g class="asa-dir">
                <path d="M395,215 C465,165 550,95 624,28 C595,92 558,135 505,168 C560,145 605,120 642,92 C602,145 555,175 498,196 C555,185 598,172 634,156 C588,196 535,216 478,226 C535,228 576,225 612,218 C564,248 508,256 452,255 C500,268 538,272 574,272 C524,292 468,292 414,282 Z" fill="url(#owlGradContatoEsq)" stroke="#09111e" stroke-width="4.5" stroke-linejoin="round"/>
                <path d="M405,222 L585,68 M412,236 L602,125 M418,250 L592,180 M420,264 L568,235 M418,276 L532,274" stroke="#09111e" stroke-width="5" stroke-linecap="round"/>
              </g>

              <path d="M282,145 L272,92 L304,116 L340,74 L376,116 L408,92 L398,145 Z" fill="url(#owlGradContatoEsq)" stroke="#09111e" stroke-width="4.5" stroke-linejoin="round"/>
              <rect x="280" y="136" width="120" height="14" rx="4" fill="#d7b56d" stroke="#09111e" stroke-width="3.5"/>
              <circle cx="340" cy="68" r="7" fill="#d7b56d" stroke="#09111e" stroke-width="3"/>
              <circle cx="270" cy="86" r="5.5" fill="#d7b56d" stroke="#09111e" stroke-width="2.5"/>
              <circle cx="410" cy="86" r="5.5" fill="#d7b56d" stroke="#09111e" stroke-width="2.5"/>
              <polygon points="340,104 348,118 340,132 332,118" fill="#09111e"/>

              <rect x="331" y="268" width="18" height="44" rx="3" fill="#d7b56d" stroke="#09111e" stroke-width="3.5"/>
              <line x1="331" y1="278" x2="349" y2="278" stroke="#09111e" stroke-width="3"/>
              <line x1="331" y1="288" x2="349" y2="288" stroke="#09111e" stroke-width="3"/>
              <line x1="331" y1="298" x2="349" y2="298" stroke="#09111e" stroke-width="3"/>
              <path d="M296,312 L384,312 L374,326 L306,326 Z" fill="#d7b56d" stroke="#09111e" stroke-width="4"/>
              <polygon points="319,398 361,398 357,502 340,546 323,502" fill="url(#owlGradContatoEsq)" stroke="#09111e" stroke-width="4.5" stroke-linejoin="round"/>
              <line x1="340" y1="398" x2="340" y2="536" stroke="#09111e" stroke-width="4"/>

              <path d="M288,150 C286,178 284,205 296,222 C312,238 368,238 384,222 C396,205 394,178 392,150 C374,162 356,164 340,164 C324,164 306,162 288,150 Z" fill="url(#owlGradContatoEsq)" stroke="#09111e" stroke-width="4.5"/>
              <path d="M294,172 L334,190 L340,184 L346,190 L386,172 L378,162 L340,178 L302,162 Z" fill="#09111e"/>
              <ellipse cx="317" cy="192" rx="13" ry="9" fill="#09111e"/>
              <circle cx="319" cy="191" r="4.5" fill="#ffffff"/>
              <ellipse cx="363" cy="192" rx="13" ry="9" fill="#09111e"/>
              <circle cx="361" cy="191" r="4.5" fill="#ffffff"/>
              <polygon points="331,196 349,196 340,224" fill="#d7b56d" stroke="#09111e" stroke-width="3.5" stroke-linejoin="round"/>

              <path d="M286,222 C270,255 276,300 302,322 L378,322 C404,300 410,255 394,222 C370,236 310,236 286,222 Z" fill="url(#owlGradContatoEsq)" stroke="#09111e" stroke-width="4.5"/>
              <path d="M302,248 Q320,262 340,248 Q360,262 378,248 M296,270 Q318,286 340,270 Q362,286 384,270 M304,292 Q322,306 340,292 Q358,306 376,292" fill="none" stroke="#09111e" stroke-width="4" stroke-linecap="round"/>

              <path d="M306,308 C300,316 300,328 308,332 C314,328 314,316 312,308 M318,308 C314,318 314,330 322,334 C328,330 328,318 325,308 M362,308 C358,318 358,330 364,334 C372,330 372,318 368,308 M374,308 C370,316 370,328 376,332 C384,328 384,316 378,308" fill="#d7b56d" stroke="#09111e" stroke-width="3.5"/>

              <path d="M104,348 C62,340 34,354 12,376 C44,374 66,382 82,394 C50,396 30,408 16,424 C54,418 82,422 104,432 Z" fill="#dcd3be" stroke="#09111e" stroke-width="4" stroke-linejoin="round"/>
              <path d="M576,348 C618,340 646,354 668,376 C636,374 614,382 598,394 C630,396 650,408 664,424 C626,418 598,422 576,432 Z" fill="#dcd3be" stroke="#09111e" stroke-width="4" stroke-linejoin="round"/>

              <path d="M90,332 Q340,360 590,332 L580,424 Q340,450 100,424 Z" fill="#fbf7ee" stroke="#09111e" stroke-width="5" stroke-linejoin="round"/>
              <path d="M102,343 Q340,369 578,343 L569,413 Q340,437 111,413 Z" fill="none" stroke="#b58d3d" stroke-width="2.5"/>

              <text x="340" y="397" text-anchor="middle" fill="#09111e" font-family="Georgia, 'Times New Roman', serif" font-weight="900" font-size="31">
                Confraria da Insônia
              </text>
            </g>
          </svg>
        </div>

        <div class="join-center">
          <p class="eyebrow" style="color:#111a28">Fale com a gente</p>
          <h2>Participe dessa história.</h2>
          <p>Quer fazer parte da Confraria da Insônia, mandar um recado ou conhecer melhor nossa turma? Fale com a gente pelo nosso espaço do grupo.</p>
          <button type="button" class="button" data-target="whatsapp">Ir para o Grupo WhatsApp →</button>
        </div>

        <div class="join-owl join-owl-dir" aria-hidden="true">
          <svg class="join-owl-svg" width="172" height="142" viewBox="0 0 680 560" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Coruja da Confraria da Insônia à direita">
            <defs>
              <linearGradient id="owlGradContatoDir" x1="0%" y1="0%" x2="0%" y2="100%">
                <stop offset="0%" stop-color="#ffffff"/>
                <stop offset="55%" stop-color="#e9e1cf"/>
                <stop offset="100%" stop-color="#c9b07a"/>
              </linearGradient>
            </defs>

            <g>
              <g class="asa-esq">
                <path d="M285,215 C215,165 130,95 56,28 C85,92 122,135 175,168 C120,145 75,120 38,92 C78,145 125,175 182,196 C125,185 82,172 46,156 C92,196 145,216 202,226 C145,228 104,225 68,218 C116,248 172,256 228,255 C180,268 142,272 106,272 C156,292 212,292 266,282 Z" fill="url(#owlGradContatoDir)" stroke="#09111e" stroke-width="4.5" stroke-linejoin="round"/>
                <path d="M275,222 L95,68 M268,236 L78,125 M262,250 L88,180 M260,264 L112,235 M262,276 L148,274" stroke="#09111e" stroke-width="5" stroke-linecap="round"/>
              </g>

              <g class="asa-dir">
                <path d="M395,215 C465,165 550,95 624,28 C595,92 558,135 505,168 C560,145 605,120 642,92 C602,145 555,175 498,196 C555,185 598,172 634,156 C588,196 535,216 478,226 C535,228 576,225 612,218 C564,248 508,256 452,255 C500,268 538,272 574,272 C524,292 468,292 414,282 Z" fill="url(#owlGradContatoDir)" stroke="#09111e" stroke-width="4.5" stroke-linejoin="round"/>
                <path d="M405,222 L585,68 M412,236 L602,125 M418,250 L592,180 M420,264 L568,235 M418,276 L532,274" stroke="#09111e" stroke-width="5" stroke-linecap="round"/>
              </g>

              <path d="M282,145 L272,92 L304,116 L340,74 L376,116 L408,92 L398,145 Z" fill="url(#owlGradContatoDir)" stroke="#09111e" stroke-width="4.5" stroke-linejoin="round"/>
              <rect x="280" y="136" width="120" height="14" rx="4" fill="#d7b56d" stroke="#09111e" stroke-width="3.5"/>
              <circle cx="340" cy="68" r="7" fill="#d7b56d" stroke="#09111e" stroke-width="3"/>
              <circle cx="270" cy="86" r="5.5" fill="#d7b56d" stroke="#09111e" stroke-width="2.5"/>
              <circle cx="410" cy="86" r="5.5" fill="#d7b56d" stroke="#09111e" stroke-width="2.5"/>
              <polygon points="340,104 348,118 340,132 332,118" fill="#09111e"/>

              <rect x="331" y="268" width="18" height="44" rx="3" fill="#d7b56d" stroke="#09111e" stroke-width="3.5"/>
              <line x1="331" y1="278" x2="349" y2="278" stroke="#09111e" stroke-width="3"/>
              <line x1="331" y1="288" x2="349" y2="288" stroke="#09111e" stroke-width="3"/>
              <line x1="331" y1="298" x2="349" y2="298" stroke="#09111e" stroke-width="3"/>
              <path d="M296,312 L384,312 L374,326 L306,326 Z" fill="#d7b56d" stroke="#09111e" stroke-width="4"/>
              <polygon points="319,398 361,398 357,502 340,546 323,502" fill="url(#owlGradContatoDir)" stroke="#09111e" stroke-width="4.5" stroke-linejoin="round"/>
              <line x1="340" y1="398" x2="340" y2="536" stroke="#09111e" stroke-width="4"/>

              <path d="M288,150 C286,178 284,205 296,222 C312,238 368,238 384,222 C396,205 394,178 392,150 C374,162 356,164 340,164 C324,164 306,162 288,150 Z" fill="url(#owlGradContatoDir)" stroke="#09111e" stroke-width="4.5"/>
              <path d="M294,172 L334,190 L340,184 L346,190 L386,172 L378,162 L340,178 L302,162 Z" fill="#09111e"/>
              <ellipse cx="317" cy="192" rx="13" ry="9" fill="#09111e"/>
              <circle cx="319" cy="191" r="4.5" fill="#ffffff"/>
              <ellipse cx="363" cy="192" rx="13" ry="9" fill="#09111e"/>
              <circle cx="361" cy="191" r="4.5" fill="#ffffff"/>
              <polygon points="331,196 349,196 340,224" fill="#d7b56d" stroke="#09111e" stroke-width="3.5" stroke-linejoin="round"/>

              <path d="M286,222 C270,255 276,300 302,322 L378,322 C404,300 410,255 394,222 C370,236 310,236 286,222 Z" fill="url(#owlGradContatoDir)" stroke="#09111e" stroke-width="4.5"/>
              <path d="M302,248 Q320,262 340,248 Q360,262 378,248 M296,270 Q318,286 340,270 Q362,286 384,270 M304,292 Q322,306 340,292 Q358,306 376,292" fill="none" stroke="#09111e" stroke-width="4" stroke-linecap="round"/>

              <path d="M306,308 C300,316 300,328 308,332 C314,328 314,316 312,308 M318,308 C314,318 314,330 322,334 C328,330 328,318 325,308 M362,308 C358,318 358,330 364,334 C372,330 372,318 368,308 M374,308 C370,316 370,328 376,332 C384,328 384,316 378,308" fill="#d7b56d" stroke="#09111e" stroke-width="3.5"/>

              <path d="M104,348 C62,340 34,354 12,376 C44,374 66,382 82,394 C50,396 30,408 16,424 C54,418 82,422 104,432 Z" fill="#dcd3be" stroke="#09111e" stroke-width="4" stroke-linejoin="round"/>
              <path d="M576,348 C618,340 646,354 668,376 C636,374 614,382 598,394 C630,396 650,408 664,424 C626,418 598,422 576,432 Z" fill="#dcd3be" stroke="#09111e" stroke-width="4" stroke-linejoin="round"/>

              <path d="M90,332 Q340,360 590,332 L580,424 Q340,450 100,424 Z" fill="#fbf7ee" stroke="#09111e" stroke-width="5" stroke-linejoin="round"/>
              <path d="M102,343 Q340,369 578,343 L569,413 Q340,437 111,413 Z" fill="none" stroke="#b58d3d" stroke-width="2.5"/>

              <text x="340" y="397" text-anchor="middle" fill="#09111e" font-family="Georgia, 'Times New Roman', serif" font-weight="900" font-size="31">
                Confraria da Insônia
              </text>
            </g>
          </svg>
        </div>
      </div>
    </section>

    <!-- GRUPO WHATSAPP -->
    <section class="page-view" id="page-whatsapp">
      <div class="whatsapp-box">
        <p class="eyebrow">Comunidade oficial</p>
        <h2>Grupo <em>WhatsApp</em> da Confraria</h2>
        <p>É aqui que as conversas ganham vida de dia e de noite. Para entrar ou falar com a administração, solicite o convite atualizado diretamente com quem cuida da turma.</p>
        <div class="actions" style="justify-content:center; margin-top:0;">
          <button type="button" class="button" data-target="contato">Voltar para Fale com a gente</button>
          <button type="button" class="button-outline" data-target="membros">Ver os 50 Membros</button>
        </div>
      </div>
    </section>
  </main>

  <footer class="wrap foot">
    <span>Confraria da Insônia • Amizade que atravessa a noite</span>
    <span>Feito com carinho por Cíntia Lo Bianco</span>
  </footer>

  <script>
    (function () {
      function getPageViews() {
        return Array.from(document.querySelectorAll('.page-view'));
      }

      function getNavButtons() {
        return Array.from(document.querySelectorAll('.nav-wrapper .box-btn[data-target]'));
      }

      function showPage(targetId) {
        if (!targetId) return;
        const cleanId = String(targetId).replace(/^page-/, '').trim();
        const pageId = 'page-' + cleanId;
        const targetEl = document.getElementById(pageId);
        if (!targetEl) return;

        getPageViews().forEach((view) => {
          view.classList.toggle('active', view.id === pageId);
        });

        getNavButtons().forEach((btn) => {
          btn.classList.toggle('active', btn.getAttribute('data-target') === cleanId);
        });

        if (window.scrollY > 0) {
          window.scrollTo(0, 0);
        }
      }

      document.addEventListener('click', (event) => {
        const trigger = event.target.closest('[data-target]');
        if (!trigger) return;
        const target = trigger.getAttribute('data-target');
        if (!target) return;
        event.preventDefault();
        showPage(target);
      });

      const listaMembros = document.getElementById('listaMembros');
      const buscaMembro = document.getElementById('buscaMembro');

      const membros = Array.from({ length: 50 }, (_, idx) => {
        const num = String(idx + 1).padStart(2, '0');
        return {
          num,
          name: `Membro ${num}`,
          caption: 'Parte da nossa turma nas madrugadas e nos dias.'
        };
      });

      function renderMembros(filtro = '') {
        if (!listaMembros) return;
        const termo = filtro.trim().toLowerCase();

        const filtrados = membros.filter((m) => {
          if (!termo) return true;
          return (
            m.num.toLowerCase().includes(termo) ||
            `membro ${m.num}`.includes(termo) ||
            m.name.toLowerCase().includes(termo) ||
            m.caption.toLowerCase().includes(termo)
          );
        });

        if (filtrados.length === 0) {
          listaMembros.innerHTML =
            '<p style="grid-column:1/-1; color:#a8b0bc; font-family:Georgia,serif; text-align:center; padding:24px 0;">Nenhum membro encontrado para essa busca.</p>';
          return;
        }

        listaMembros.innerHTML = filtrados
          .map(
            (m) => `
            <article class="member-card">
              <div class="member-photo">
                <span>☾<br>Membro ${m.num}</span>
              </div>
              <div class="member-info">
                <span class="member-num">Membro ${m.num}</span>
                <h3 class="member-name">${m.name}</h3>
                <p class="member-caption">${m.caption}</p>
              </div>
            </article>
          `
          )
          .join('');
      }

      if (buscaMembro) {
        buscaMembro.addEventListener('input', (e) => {
          renderMembros(e.target.value);
        });
      }

      renderMembros();
    })();
  </script>
</body>
</html>
