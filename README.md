<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#071426">
  <meta name="author" content="C&#237;ntia Lo Bianco">
  <meta name="description" content="Confraria da Ins&#244;nia: amizades que atravessam a noite e seguem juntas durante o dia.">
  <title>Confraria da Ins&#244;nia &#8212; A noite &#233; nossa</title>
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

    * { box-sizing: border-box; }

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

    a { color: inherit; text-decoration: none; }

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
      z-index: 20;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 11px;
      margin-top: 6px;
      font: 700 clamp(17px, 2vw, 26px) var(--serif);
      letter-spacing: 0.05em;
      color: var(--cream);
      cursor: pointer;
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
      cursor: pointer;
      white-space: nowrap;
      transition: transform 0.15s ease, background 0.2s ease, border-color 0.2s ease, color 0.2s ease;
    }

    .box-btn:hover {
      border-color: var(--gold);
      color: var(--gold);
      background: #18365c;
      transform: translateY(-1px);
    }

    .box-btn:active {
      transform: translateY(0);
    }

    .box-btn.active {
      background: var(--gold);
      color: #091526;
      border-color: var(--gold);
    }

    main {
      flex: 1 0 auto;
      display: flex;
      align-items: center;
      padding: 20px 0 28px;
      min-height: 0;
      position: relative;
      z-index: 1;
    }

    .page-view {
      display: none;
      width: 100%;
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
      cursor: pointer;
      transition: transform 0.15s ease, filter 0.2s ease;
    }

    .button:hover {
      transform: translateY(-1px);
      filter: brightness(1.05);
    }

    .button-outline {
      display: inline-block;
      padding: 11px 16px;
      border-radius: 6px;
      border: 1px solid #d7b56d88;
      color: var(--gold);
      font-size: 12px;
      background: transparent;
      cursor: pointer;
      transition: transform 0.15s ease, background 0.2s ease;
    }

    .button-outline:hover {
      background: #d7b56d14;
      transform: translateY(-1px);
    }

    .hero-art {
      height: 410px;
      min-height: 295px;
      position: relative;
      overflow: hidden;
      border-radius: 14px;
      border: 1px solid #ffffff14;
      background: radial-gradient(circle at 76% 22%, #1d406b 0%, #0f2340 44%, #071426 84%);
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
      pointer-events: none;
      will-change: transform;
      animation: corujaHeroAnim 3.8s ease-in-out infinite;
    }

    .coruja-svg {
      width: 100%;
      height: auto;
      max-height: 390px;
      display: block;
      overflow: visible;
    }

    .star { position: absolute; color: var(--gold); font-size: 18px; z-index: 1; pointer-events: none; }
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
    }

    .history-owl-svg {
      width: 276px;
      height: 220px;
      max-width: 100%;
      display: block;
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
      cursor: pointer;
      transition: transform 0.2s ease, border-color 0.2s ease, background 0.2s ease;
      text-align: left;
    }

    .card:hover, .card.selected {
      border-color: var(--gold);
      background: #ffffff0d;
      transform: translateY(-2px);
    }

    .card-num { color: var(--gold); font: italic 16px var(--serif); }
    .card h3 { font: 400 22px var(--serif); margin: 14px 0 10px; }
    .card p { font-size: 14px; line-height: 1.7; color: var(--muted); margin: 0; }
    .card-extra {
      margin-top: 12px;
      padding-top: 10px;
      border-top: 1px solid #d7b56d33;
      font: italic 13px/1.6 var(--serif);
      color: var(--cream);
      display: none;
    }
    .card.selected .card-extra {
      display: block;
    }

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
      cursor: pointer;
      transition: transform 0.2s ease, border-color 0.2s ease, background 0.2s ease;
    }

    .profile-card:hover, .profile-card.selected {
      border-color: var(--gold);
      background: #ffffff10;
      transform: translateY(-2px);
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
    .profile-badge {
      margin-top: 10px;
      font-size: 11px;
      color: var(--gold);
      font-weight: bold;
    }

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
      cursor: pointer;
      transition: transform 0.18s ease, border-color 0.2s ease, background 0.2s ease;
    }

    .member-card:hover, .member-card.selected {
      border-color: var(--gold);
      background: #ffffff0e;
      transform: translateY(-2px);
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
    .member-status {
      margin-top: 8px;
      font-size: 10.5px;
      color: var(--gold);
    }

    /* Fale com a gente: duas corujinhas soltas fora das caixinhas */
    .join-box {
      display: grid;
      grid-template-columns: 195px minmax(0, 1fr) 195px;
      align-items: center;
      gap: 24px;
      text-align: center;
      background: var(--gold);
      color: #111a28;
      padding: 40px 28px;
      border-radius: 12px;
    }

    .join-center {
      min-width: 0;
    }

    .join-owl {
      width: 195px;
      height: 160px;
      background: transparent;
      border: none;
      padding: 0;
      border-radius: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 0 auto;
      will-change: transform;
      filter: drop-shadow(0 8px 14px rgba(7, 20, 38, 0.24));
    }

    .join-owl-esq {
      animation: corujaEsqAnim 3.3s ease-in-out infinite;
    }

    .join-owl-dir {
      animation: corujaDirAnim 3.3s ease-in-out infinite;
    }

    .join-owl-svg {
      width: 188px;
      height: 152px;
      display: block;
      flex-shrink: 0;
      overflow: visible;
    }

    .asa-esq {
      transform-box: fill-box;
      transform-origin: 96% 74%;
      animation: asaEsqAnim 2.5s ease-in-out infinite;
    }

    .asa-dir {
      transform-box: fill-box;
      transform-origin: 4% 74%;
      animation: asaDirAnim 2.5s ease-in-out infinite;
    }

    @keyframes corujaHeroAnim {
      0%, 100% { transform: translateY(0px) rotate(-5deg); }
      50% { transform: translateY(-8px) rotate(-2.5deg); }
    }

    @keyframes corujaEsqAnim {
      0%, 100% { transform: translateY(0px) rotate(-3deg); }
      50% { transform: translateY(-7px) rotate(3deg); }
    }

    @keyframes corujaDirAnim {
      0%, 100% { transform: translateY(-5px) rotate(3deg); }
      50% { transform: translateY(2px) rotate(-3deg); }
    }

    @keyframes asaEsqAnim {
      0%, 100% { transform: rotate(0deg); }
      50% { transform: rotate(-6.5deg); }
    }

    @keyframes asaDirAnim {
      0%, 100% { transform: rotate(0deg); }
      50% { transform: rotate(6.5deg); }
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
      flex-shrink: 0;
      border-top: 1px solid #ffffff1c;
      padding: 14px 0;
      color: #929ba7;
      font-size: 12px;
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
      .hero-art { height: 380px; }
      .intro-box { grid-template-columns: 270px minmax(0, 1fr); gap: 24px; }
      .join-box { grid-template-columns: 155px minmax(0, 1fr) 155px; gap: 16px; padding: 36px 20px; }
      .join-owl { width: 155px; height: 128px; }
      .join-owl-svg { width: 148px; height: 120px; }
      .admins-grid { grid-template-columns: repeat(2, 1fr); }
      .members-grid { grid-template-columns: repeat(3, 1fr); }
    }

    @media (max-width: 760px) {
      main { align-items: flex-start; padding: 20px 0 32px; }
      .topbar { min-height: auto; padding: 14px 0; }
      .nav-wrapper { width: 100%; flex-direction: column; }
      .nav-boxes { display: grid; grid-template-columns: repeat(2, 1fr); width: 100%; gap: 8px; }
      .nav-extra-row { width: 100%; justify-content: center; }
      .nav-extra-row .box-btn { width: min(260px, 100%); margin: 0 auto; }
      .box-btn { width: 100%; padding: 11px 10px; text-align: center; white-space: normal; }
      .hero { grid-template-columns: 1fr; gap: 24px; }
      .actions .button, .actions .button-outline { flex: 1 1 auto; text-align: center; }
      .hero-art { height: 350px; }
      .coruja-container { width: min(300px, 82%); max-height: 85%; left: 3%; bottom: 22px; }
      .coruja-svg { max-height: 290px; }
      .moon { width: 100px; height: 100px; right: 7%; top: 7%; }
      .moon:after { width: 94px; height: 94px; left: 20px; top: -10px; }
      .orbit { width: 196px; height: 68px; right: 0; top: 11%; }
      .art-note { right: 12px; bottom: 8px; font-size: 11px; }
      .intro-box { grid-template-columns: 1fr; padding: 22px; gap: 18px; }
      .history-owl-box { max-width: 260px; }
      .join-box { grid-template-columns: repeat(2, 1fr); padding: 28px 18px; gap: 18px; }
      .join-center { grid-column: 1 / -1; }
      .join-owl { width: 142px; height: 116px; }
      .join-owl-svg { width: 136px; height: 110px; }
      .cards { grid-template-columns: 1fr; }
      .admins-grid { grid-template-columns: 1fr; }
      .members-grid { grid-template-columns: repeat(2, 1fr); max-height: none; overflow-y: visible; }
      .whatsapp-box { padding: 32px 20px; }
      .foot { flex-direction: column; align-items: flex-start; }
    }
  </style>
</head>
<body>
  <header class="wrap topbar">
    <button type="button" class="brand" data-target="inicio">
      <span class="sigil">&#9789;</span>
      <span>CONFRARIA DA INS&#212;NIA</span>
    </button>

    <nav class="nav-wrapper" aria-label="Navega&#231;&#227;o por caixas">
      <div class="nav-boxes">
        <button type="button" class="box-btn active" data-target="inicio">In&#237;cio</button>
        <button type="button" class="box-btn" data-target="historia">Nossa Hist&#243;ria</button>
        <button type="button" class="box-btn" data-target="essencia">Nossa Ess&#234;ncia</button>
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
    <section class="page-view active" id="page-inicio">
      <div class="hero">
        <div class="hero-copy">
          <p class="eyebrow">Amizade que n&#227;o tem hora</p>
          <h1>A noite &#233;<br>nossa, <em>juntos.</em></h1>
          <p>Uma turma que come&#231;ou numa conversa de WhatsApp e descobriu que algumas amizades deixam qualquer madrugada mais leve.</p>
          <div class="actions">
            <button type="button" class="button" data-target="historia">Conhe&#231;a a Confraria &#8594;</button>
            <button type="button" class
