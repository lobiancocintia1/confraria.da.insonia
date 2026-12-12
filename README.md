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
      overflow-wrap: break-word;
    }

    body {
      display: flex;
      flex-direction: column;
    }

    a { color: inherit; text-decoration: none; }

    img, svg { max-width: 100%; }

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
      flex-wrap: nowrap;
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
      transition: background 0.2s ease, border-color 0.2s ease, color 0.2s ease;
    }

    .box-btn:hover {
      border-color: var(--gold);
      color: var(--gold);
      background: #18365c;
    }

    .box-btn.active {
      background: var(--gold);
      color: #091526;
      border-color: var(--gold);
    }

    main {
      flex: 1;
      display: block;
      padding: 20px 0 36px;
      min-height: 0;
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
      min-height: calc(100vh - 165px);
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
      margin-top: 20px;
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
    }

    .hero-art {
      height: 450px;
      min-height: 340px;
      position: relative;
      overflow: hidden;
      border-radius: 14px;
      border: 1px solid #ffffff14;
      background: radial-gradient(circle at 86% 15%, #1d406b 0%, #0f2340 46%, #071426 86%);
      transform: translateZ(0);
    }

    .moon {
      width: 96px;
      height: 96px;
      border-radius: 50%;
      position: absolute;
      right: 4.5%;
      top: 4.5%;
      background: radial-gradient(circle at 35% 30%, #fff6d9, #d7b56d 58%, #ad8642);
      box-shadow: 0 0 44px #d7b56d88, 0 0 110px #d7b56d33;
      z-index: 1;
      pointer-events: none;
    }

    .moon:after {
      content: '';
      position: absolute;
      width: 88px;
      height: 88px;
      border-radius: 50%;
      left: 20px;
      top: -8px;
      background: #122a4b;
    }

    .orbit {
      position: absolute;
      width: 184px;
      height: 62px;
      right: 0.5%;
      top: 8%;
      border: 1px solid #d7b56d55;
      border-radius: 50%;
      transform: rotate(-22deg);
      pointer-events: none;
    }

    .coruja-container {
      position: absolute;
      left: 2%;
      bottom: 14px;
      width: min(345px, 68%);
      max-height: 78%;
      z-index: 2;
      transform-origin: bottom center;
      pointer-events: none;
      will-change: transform;
      animation: corujaHeroSutil 3.8s ease-in-out infinite;
    }

    .coruja-svg {
      width: 100%;
      height: auto;
      max-height: 345px;
      display: block;
      overflow: visible;
    }

    .asa-esq {
      transform-box: fill-box;
      transform-origin: 96% 78%;
      will-change: transform;
      animation: asaEsquerdaSuave 2.4s ease-in-out infinite;
    }

    .asa-dir {
      transform-box: fill-box;
      transform-origin: 4% 78%;
      will-change: transform;
      animation: asaDireitaSuave 2.4s ease-in-out infinite;
    }

    .hero-art .asa-dir {
      animation-name: asaDireitaHeroContida;
    }

    @keyframes corujaHeroSutil {
      0%, 100% { transform: translateY(0px) rotate(-1.5deg); }
      50% { transform: translateY(-4px) rotate(-0.5deg); }
    }

    @keyframes corujaSoltaEsq {
      0%, 100% { transform: translateY(0px) rotate(-2.5deg); }
      50% { transform: translateY(-6px) rotate(2.5deg); }
    }

    @keyframes corujaSoltaDir {
      0%, 100% { transform: translateY(-5px) rotate(2.5deg); }
      50% { transform: translateY(1px) rotate(-2.5deg); }
    }

    @keyframes asaEsquerdaSuave {
      0%, 100% { transform: rotate(0deg); }
      50% { transform: rotate(-6deg); }
    }

    @keyframes asaDireitaSuave {
      0%, 100% { transform: rotate(0deg); }
      50% { transform: rotate(6deg); }
    }

    @keyframes asaDireitaHeroContida {
      0%, 100% { transform: rotate(0deg); }
      50% { transform: rotate(4.5deg); }
    }

    @media (prefers-reduced-motion: reduce) {
      .coruja-container,
      .contato-coruja-solta,
      .asa-esq,
      .asa-dir { animation: none; }
    }

    .star { position: absolute; color: var(--gold); font-size: 18px; z-index: 1; pointer-events: none; }
    .s1 { left: 8%; top: 9%; }
    .s2 { left: 42%; top: 10%; font-size: 13px; }
    .s3 { right: 5%; top: 46%; font-size: 14px; }
    .s4 { left: 22%; top: 16%; font-size: 11px; }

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
      grid-template-columns: 0.9fr 1.1fr;
      gap: 40px;
      align-items: center;
      background: #ffffff05;
      border: 1px solid #ffffff1a;
      padding: 36px;
      border-radius: 10px;
    }

    .history-left {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 14px;
    }

    .history-owl-box {
      width: 100%;
      max-width: 440px;
      padding: 20px 18px 16px;
      border-radius: 12px;
      border: 1px solid #d7b56d3d;
      background: radial-gradient(circle at 50% 25%, #19375c 0%, #0d2039 68%, #081629 100%);
      transform: translateZ(0);
    }

    .history-owl-svg {
      width: 100%;
      height: auto;
      display: block;
    }

    .section-title {
      font: 400 clamp(30px, 4.5vw, 50px)/1.12 var(--serif);
      letter-spacing: -0.02em;
      margin: 12px 0 18px;
    }

    .intro-copy .history-signature { color: var(--gold); font-style: italic; margin-top: -6px; }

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
      grid-template-columns: 1fr;
      gap: 18px;
      margin-top: 24px;
      max-width: 980px;
    }

    .profile-card {
      border: 1px solid #ffffff24;
      background: #ffffff07;
      padding: 16px;
      border-radius: 8px;
      display: flex;
      flex-direction: row;
      align-items: center;
      gap: 26px;
    }

    .profile-card .details { flex: 1; min-width: 0; padding: 6px 8px 6px 0; }
    .profile-card .caption { font-size: 15px; line-height: 1.75; }

    .portrait {
      flex: 0 0 240px;
      width: 240px;
      height: 300px;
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
      object-position: center 20%;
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

    .activities-title { color: #fff; }
    .activities-title span { color: var(--gold); }
    .activities-intro { color: #c5ccd6; font: 16px/1.7 var(--serif); max-width: 720px; margin: -6px 0 24px; }

    .activities-grid {
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    .activity-card {
      display: grid;
      grid-template-columns: minmax(0, 320px) 1fr;
      gap: 24px;
      align-items: start;
      border: 1px solid #ffffff1f;
      background: #ffffff06;
      border-radius: 8px;
      padding: 16px;
    }

    .activity-img {
      display: block;
      width: 100%;
      height: auto;
      border-radius: 6px;
    }

    .activity-text { padding-top: 4px; }
    .activity-name { font: 600 22px var(--serif); margin: 0 0 10px; color: var(--cream); }
    .activity-caption { font: 16px/1.7 var(--serif); color: #c5ccd6; margin: 0; }

    @media (max-width: 900px) {
      .activity-card { grid-template-columns: minmax(0, 45%) 1fr; gap: 16px; }
    }

    @media (max-width: 520px) {
      .activity-card { grid-template-columns: 1fr; gap: 14px; padding: 12px 12px 18px; }
      .activity-img { max-width: 420px; margin: 0 auto; }
      .activity-name { font-size: 19px; text-align: center; }
      .activity-caption { text-align: center; }
    }

    .contato-stage {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 20px;
      width: 100%;
    }

    .contato-coruja-solta {
      width: clamp(120px, 15vw, 195px);
      flex-shrink: 0;
      pointer-events: none;
      will-change: transform;
    }

    .contato-coruja-esq { animation: corujaSoltaEsq 3.6s ease-in-out infinite; }
    .contato-coruja-dir { animation: corujaSoltaDir 3.6s ease-in-out infinite; }

    .contato-coruja-svg {
      width: 100%;
      height: auto;
      display: block;
      overflow: visible;
    }

    .join-box {
      flex: 1 1 auto;
      min-width: 0;
      text-align: center;
      background: var(--gold);
      color: #111a28;
      padding: 48px 24px;
      border-radius: 12px;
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
    }


    /* Aba Sugestões */
    .sugestoes-intro { color: #c5ccd6; font: 16px/1.7 var(--serif); max-width: 640px; margin: -6px 0 24px; }
    .sugestoes-form {
      max-width: 640px;
      background: #0c1d35;
      border: 1px solid #d7b56d40;
      border-radius: 12px;
      padding: 24px;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }
    .campo { display: flex; flex-direction: column; gap: 6px; }
    .campo label { color: var(--cream); font: 700 12px var(--sans); letter-spacing: 0.04em; }
    .campo input, .campo select, .campo textarea {
      width: 100%;
      box-sizing: border-box;
      background: #071426;
      border: 1px solid #ffffff2e;
      border-radius: 8px;
      color: var(--cream);
      font: 16px/1.5 var(--serif);
      padding: 11px 12px;
    }
    .campo textarea { min-height: 150px; resize: vertical; }
    .campo input:focus, .campo select:focus, .campo textarea:focus { outline: none; border-color: var(--gold); box-shadow: 0 0 0 2px #d7b56d33; }
    .tipo-opcoes { display: flex; gap: 10px; flex-wrap: wrap; }
    .tipo-opcoes label { display: flex; align-items: center; gap: 6px; color: #c5ccd6; font: 15px var(--serif); cursor: pointer; letter-spacing: 0; }
    .tipo-opcoes input { accent-color: var(--gold); width: auto; }
    .sugestoes-form .button { align-self: flex-start; font-size: 13px; padding: 13px 20px; }
    .sugestoes-aviso { color: var(--muted); font: 13px/1.6 var(--sans); margin: 0; }
    .sugestoes-aviso a { color: var(--gold); }
    .sugestoes-erro { color: #f0a3a3; font: 13px var(--sans); margin: 0; }
    .sugestoes-erro:empty { display: none; }
    @media (max-width: 760px) {
      .sugestoes-form { padding: 18px 16px; }
      .sugestoes-form .button { align-self: stretch; text-align: center; }
    }

    .btn-atualizar {
      background: none;
      border: 1px solid #ffffff26;
      border-radius: 999px;
      color: #929ba7;
      font: inherit;
      padding: 4px 12px;
      cursor: pointer;
    }
    .btn-atualizar:hover,
    .btn-atualizar:focus-visible { color: var(--cream); border-color: #ffffff55; }

    .foot {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 12px;
    }

    @media (max-width: 1180px) {
      .nav-wrapper { flex-direction: column; width: 100%; }
      .nav-extra-row { width: 100%; justify-content: center; }
      .nav-extra-row .box-btn { margin: 0 auto; }
    }

    @media (max-width: 1024px) {
      .hero { min-height: auto; }
      .hero-art { height: 395px; }
      .coruja-container { width: min(300px, 66%); max-height: 75%; left: 2%; bottom: 16px; }
      .coruja-svg { max-height: 295px; }
      .contato-coruja-solta { width: clamp(96px, 14vw, 150px); }
    }

    @media (max-width: 760px) {
      main { padding: 20px 0 32px; }
      .topbar { min-height: auto; padding: 14px 0; }
      .nav-wrapper { width: 100%; flex-direction: column; }
      .nav-boxes { display: grid; grid-template-columns: repeat(2, 1fr); width: 100%; gap: 8px; }
      .nav-extra-row { width: 100%; justify-content: center; }
      .nav-extra-row .box-btn { width: min(260px, 100%); margin: 0 auto; }
      .box-btn { width: 100%; padding: 11px 10px; text-align: center; white-space: normal; }
      .hero { grid-template-columns: 1fr; gap: 24px; min-height: auto; }
      .actions .button, .actions .button-outline { flex: 1 1 auto; text-align: center; }
      .hero-art { height: 365px; }
      .coruja-container { width: min(275px, 68%); max-height: 74%; left: 2.5%; bottom: 24px; }
      .coruja-svg { max-height: 265px; }
      .moon { width: 80px; height: 80px; right: 4%; top: 4.5%; }
      .moon:after { width: 74px; height: 74px; left: 16px; top: -7px; }
      .orbit { width: 156px; height: 52px; right: 0; top: 7.5%; }
      .art-note { right: 12px; bottom: 8px; font-size: 11px; }
      .intro-box { grid-template-columns: 1fr; padding: 22px; gap: 18px; }
      .history-owl-box { max-width: min(340px, 100%); }
      .contato-stage { flex-direction: column; align-items: center; gap: 16px; }
      .join-box { order: -1; width: 100%; padding: 32px 18px; }
      .contato-coruja-solta { width: 135px; }
      .contato-coruja-solta.coruja-mobile-ocultar { display: none; }
      .cards { grid-template-columns: 1fr; }
      .profile-card { flex-direction: column; align-items: stretch; gap: 0; padding: 12px; }
      .profile-card .details { padding: 14px 6px 6px; }
      .portrait { flex: none; width: 100%; height: 380px; }
      .whatsapp-box { padding: 32px 20px; }
      .foot { flex-direction: column; align-items: flex-start; }
      .contato-coruja-dir { display: none; }
    }

    @media (max-width: 480px) {
      .wrap { width: 92%; }
      main { padding: 16px 0 28px; }
      .brand { font-size: 17px; gap: 9px; }
      .sigil { width: 32px; height: 32px; font-size: 18px; }
      .box-btn { font-size: 12px; padding: 10px 8px; }
      .hero h1 { font-size: clamp(32px, 10vw, 40px); }
      .hero-copy > p:not(.eyebrow) { font-size: 15px; }
      .actions { flex-direction: column; align-items: stretch; }
      .actions .button, .actions .button-outline { width: 100%; padding: 13px 16px; font-size: 13px; }
      .hero-art { height: 300px; min-height: 0; }
      .coruja-container { width: min(220px, 64%); bottom: 20px; }
      .coruja-svg { max-height: 220px; }
      .moon { width: 64px; height: 64px; }
      .moon:after { width: 60px; height: 60px; left: 13px; top: -6px; }
      .orbit { width: 124px; height: 42px; }
      .section-title { font-size: clamp(26px, 8vw, 34px); }
      .intro-box { padding: 18px; }
      .intro-copy p { font-size: 15px; line-height: 1.7; }
      .card { padding: 20px; }
      .portrait { height: 340px; }
      .join-box { padding: 28px 16px; }
      .join-box h2 { font-size: clamp(28px, 9vw, 36px); }
      .join-box p { font-size: 15px; line-height: 1.6; }
      .join-box .button { display: block; width: 100%; padding: 14px 16px; font-size: 13px; text-align: center; }
      .contato-coruja-solta { width: 110px; }
      .whatsapp-box { padding: 28px 16px; }
      .whatsapp-box p { font-size: 15px; line-height: 1.7; }
      .whatsapp-box .button { display: block; width: 100%; padding: 14px 16px; font-size: 13px; text-align: center; }
      .foot { align-items: center; text-align: center; }
    }
  </style>
</head>
<body>
  <svg width="0" height="0" style="position:absolute;visibility:hidden" aria-hidden="true">
    <defs>
      <linearGradient id="owlGrad" x1="0%" y1="0%" x2="0%" y2="100%">
        <stop offset="0%" stop-color="#ffffff"/>
        <stop offset="55%" stop-color="#e9e1cf"/>
        <stop offset="100%" stop-color="#c9b07a"/>
      </linearGradient>

      <g id="corujaBrasaoAnimada">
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

        <text x="340" y="397" text-anchor="middle" fill="#09111e" font-family="Georgia, 'Times New Roman', serif" font-weight="900" font-size="31" textLength="410" lengthAdjust="spacingAndGlyphs">
          Confraria da Insônia
        </text>
      </g>
    </defs>
  </svg>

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
        <button type="button" class="box-btn" data-target="atividades">Atividades Semanais</button>
        <button type="button" class="box-btn" data-target="contato">Fale com a gente</button>
        <button type="button" class="box-btn" data-target="sugestoes">Sugestões</button>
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
          <p class="eyebrow">Amizade que não tem hora</p>
          <h1>A noite é<br>nossa, <em>juntos.</em></h1>
          <p>Uma turma que começou numa conversa de WhatsApp e descobriu que algumas amizades deixam qualquer madrugada mais leve.</p>
          <div class="actions">
            <button type="button" class="button" data-target="historia">Conheça a Confraria →</button>
            <button type="button" class="button-outline" data-target="atividades">Ver Atividades Semanais</button>
          </div>
        </div>

        <div class="hero-art" aria-label="Coruja coroada de asas abertas com espada e faixa Confraria da Insônia apreciando a lua dourada">
          <div class="orbit"></div>
          <div class="moon"></div>

          <div class="coruja-container" id="corujaSlot">
            <svg class="coruja-svg" viewBox="0 0 680 560" role="img" aria-label="Brasão da Confraria da Insônia">
              <use href="#corujaBrasaoAnimada"/>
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

    <section class="page-view" id="page-historia">
      <div class="intro-box">
        <div class="history-left">
          <p class="eyebrow">01 / Nossa história</p>
          <div class="history-owl-box" aria-label="Coruja da Confraria da Insônia">
            <svg class="history-owl-svg" viewBox="0 0 680 560" role="img" aria-label="Brasão da Confraria da Insônia">
              <use href="#corujaBrasaoAnimada"/>
            </svg>
          </div>
        </div>
        <div class="intro-copy">
          <h2 class="section-title" style="color:#fff">UMA IDEIA QUE SE TORNOU <span>UMA CONFRARIA.</span></h2>
          <p>A Confraria da Insônia nasceu de uma iniciativa que Paulo Henrique, mais conhecido como PH, compartilhou no Threads: criar um espaço para reunir pessoas que vivem a madrugada de um jeito diferente.</p>
          <p>O que começou com uma publicação e uma ideia ganhou vida no WhatsApp. Pessoas que talvez nunca se conhecessem passaram a compartilhar histórias, risadas, conversas e momentos especiais.</p>
          <p>“Hoje, somos mais do que um grupo. Somos uma comunidade construída com participação, amizade e pertencimento. Porque grandes histórias também começam com uma simples ideia. A madrugada é nossa!” 🦉</p>
          <p class="history-signature">— Paulo Henrique Nunes</p>
          <div class="actions">
            <button type="button" class="button" data-target="essencia">Próxima: Nossa Essência →</button>
          </div>
        </div>
      </div>
    </section>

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

    <section class="page-view" id="page-administradores">
      <p class="eyebrow">Quem cuida da Confraria</p>
      <h2 class="section-title">Os 5 Administradores das <em>madrugadas.</em></h2>
      <div class="admins-grid">
        <article class="profile-card">
          <div class="portrait">
            <img src="phconfraria.jpeg" alt="Foto de Paulo Henrique Nunes">
          </div>
          <div class="details">
            <span class="role">Administrador(a) 01</span>
            <h3 class="name">Paulo Henrique Nunes “PH”</h3>
            <p class="caption">Comandante Supremo e Fundador da Confraria da Insônia, tem 30 anos e é de Uberlândia/MG. Foi ele quem idealizou e fundou a Confraria da Insônia, uma comunidade criada para conectar pessoas, construir amizades e transformar madrugadas em momentos inesquecíveis. PH acredita na união, no respeito, na lealdade e na força das conexões humanas.</p>
          </div>
        </article>

        <article class="profile-card">
          <div class="portrait">
            <img src="carolconfraria.jpeg" alt="Foto de Maria Carolina Frost">
          </div>
          <div class="details">
            <span class="role">Administrador(a) 02</span>
            <h3 class="name">Maria Carolina Frost “Carol”</h3>
            <p class="caption">Possui um espírito nômade e tem 44 anos. Atualmente está morando em Jacareí/SP. Entre madrugadas longas, café, boas conversas e um olhar atento para os detalhes e para quem chega, Carol ajuda a recepcionar, qualificar e dar as boas-vindas a quem entra na Confraria da Insônia. Observadora, direta e com aquela energia de quem sabe ouvir quando o resto do mundo já dormiu.</p>
          </div>
        </article>

        <article class="profile-card">
          <div class="portrait">
            <img src="theoconfraria.jpeg" alt="Foto de Matheo Giovanni">
          </div>
          <div class="details">
            <span class="role">Administrador(a) 03</span>
            <h3 class="name">Matheo Giovanni “Theo”</h3>
            <p class="caption">Tem 27 anos e é de São Bernardo do Campo/SP. Acolhedor e sempre pronto a dar um bom conselho, é o responsável pelas dinâmicas do grupo. Gosta de colecionar coisas e é um apaixonado por futebol!</p>
          </div>
        </article>

        <article class="profile-card">
          <div class="portrait">
            <img src="jessconfraria.jpeg" alt="Foto de Jessica Keyla">
          </div>
          <div class="details">
            <span class="role">Administrador(a) 04</span>
            <h3 class="name">Jessica Keyla “Jess”</h3>
            <p class="caption">Tem 27 anos e é do Rio de Janeiro. Entretenimento, interação e aconselhamentos são seus pontos fortes! Gosta de praticar leitura, música e filosofia.</p>
          </div>
        </article>

        <!-- ===== ADMINISTRADOR 5 ===== -->
        <article class="profile-card">
          <div class="portrait">
            <img src="data:image/jpeg;base64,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" alt="Foto de Cíntia Lo Bianco">
          </div>
          <div class="details">
            <span class="role">Administrador(a) 05</span>
            <h3 class="name">Cíntia Lo Bianco “Cindy”</h3>
            <p class="caption">É a desenvolvedora web - ainda em formação - do grupo. Carioca, tem 47 anos, mas parece que tem 30, rsrs. Tem a alma e o coração jovens, curte rock, cursa Gestão da Tecnologia da Informação - ela gosta de criar algumas coisas rs, apesar de sempre se considerar da área de Humanas e se aproximar da área social. Gosta muito de escrever, já participou de concurso literário e possui duas crônicas publicadas em uma antologia chamada Cronicidades. Sensível e sempre pronta a ajudar, é incorrigivelmente romântica, mas aprendeu a ser prática — afinal, o tempo passa rápido. Valoriza conexões profundas e acredita que tudo começa com uma amizade verdadeira.</p>
          </div>
        </article>
      </div>
    </section>

    <section class="page-view" id="page-atividades">
      <p class="eyebrow">Nossa Semana</p>
      <h2 class="section-title activities-title">Atividades Semanais da <span>Confraria</span></h2>
      <p class="activities-intro">Dinâmicas e boas conversas - confira o que movimenta a Confraria.</p>
      <!-- Para editar: troque "Descrição da atividade." pelo texto de cada atividade. Para adicionar uma atividade, envie a imagem ao GitHub, copie um bloco <article class="activity-card"> ... </article> e troque a imagem (src), o texto alternativo (alt), o nome e a descrição. -->
      <div class="activities-grid">
        <article class="activity-card">
          <img class="activity-img" src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAA4KCw0LCQ4NDA0QDw4RFiQXFhQUFiwgIRokNC43NjMuMjI6QVNGOj1OPjIySGJJTlZYXV5dOEVmbWVabFNbXVn/2wBDAQ8QEBYTFioXFypZOzI7WVlZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWVn/wgARCAHjAZADASIAAhEBAxEB/8QAGgAAAgMBAQAAAAAAAAAAAAAAAwQAAgUBBv/EABgBAAMBAQAAAAAAAAAAAAAAAAABAgME/9oADAMBAAIQAxAAAAHzU7Gc7a7Qow2zMmpEZcdG0tw1E6QlEcnbMp3sCs7EcneJy3GABV9EOS0arOwfJeqOXY04rC4U9SnO9ZWSwVk6HJbgdji6AydZyd6wlel0nj7e1k0nBE5tbW6KGZFk9T5jP9tk9Wfmasi1kPe8TuO0ZTtpLrIdAGgnl3Q0UwpYdqXIYIaSU1sdROCPjWWxrJTObNPzm6kk2jsjKAU0Qj7U6iAQnGpzhKV9fP8ATDIsSvF0cONoQb26llaWLXQ9HVRmZyUd7zuyR6yxvlXM2ckYo4tSYeQY59rD6rN9MuSlokzJnby4a1Fms4ot1nzNIPSh8+SBkA6byci/SnhLSbvwdaTMHoErUUuruqytpjt7Oc9nXGhdws8EjU61sw1SHzPr/K22NPFjC1qeaO0M2YrlbCes1TaptBTIbnPqET2bKPnbvmLWsh6jzItwLQc3dPQyqTwyZ4V0lHk8tvP3WZzmY+jPaxfVUYTtsUCuZ3pmYbhcqXRX0GDpO8/g+mEie3MNmPK+qy7jzR6j3jULlFHavGkLHoNGkzg0k3s8N1RVWFe3n5rZe9wdI8bU5mDV0w0WUGdlBcrU66A+yyiIKlpVBbNrSquy075hs660mOjWzq6sNYq4G3c9t1JbHeT1i/pPLudWHqRCd4OiwzZLWGlpZ25fUzCJaWZxobJcnbqMzmxjKq0PZrrPBaTdVc+OgOwYB6XjQvUYHrHPkxdaGnL8VD9AprZSux5PQBC2zdvC5rlZh89HliUa9ELGvJk09jSfId20La/C1obAa/dzD1cmZV6HNNm8XUMiurpOTx9VNO/OXluIqTfPct59vn113cgQDBoVbBDA6ca1KvxdXPU5Zry08naxmtXuU0Gdj94n63A9F4/lv0xgLZVqZZPPaT6nL0F5p5Ju+VZ7gFdZ0cZslO2EUW0EEYOq0UjqdODD4XkCQcS5OkWtkOVOjjb9VWSpohRmxpm81dIyIZroV7m7CjtLrWfosWXOPl6dsnnOaY+rzcKB6nHzmkL80mM74SwsKcwNLjFB6dLhaphjDsZTqtCt5pAQuSkmS/G4s2rcW5w9S7oDXm1RHAncPTNMaGUJP03fN6worv8AnxImRO0VHZSm0rPVqeMxrt5ssLHMtA2MHDXpF+yNh4MXR2jdO8qO3RRI9142xUHEE6KNFsCwX52tK9wkZyDJU1083Uiq59aS+ct25recpW7HZYOi4nsanmnYpP0KTDNFXJsgqvQ9OJVhhZGlB5W8zxbPTtm5mCT1qCzeU7VW5oUJT62Qa5wkTEJ1ZodtGokAaxWY19fJTtYBZvPl77YD0KXVZ9bWaHYsuRaB2cdDLDyov0PmN3G2yq8jWltUzyRV7hOm6gro74pO51MtNBGvJrSTaVz0OzVvJZ6mqyJHMbT1Wuq1nk6mbril51dKwZgtfLorNk9z5/m2UMpTRzCjGXvGoh9mmOhndIy3SsBD5e5nSaLudNygzXGqiQrePb0+M4RuLtS8l3o+6WW1pAGJeNBpvLIb5ZrLXLuUZJTJ3RANDpOZpeovYHEFuDo7hJGX5XjU5yoSWg7d4IA6We0KvRt3NVBb0MuNpI56jJTlIpuMzTKLl6lRjOlLM5aa41KIyBMUDS2sur9CFhnhuBKlhvPX+U3sFiqOpbyQwt6jDprGDC7shDOtWs6FsPs1blaNXrXjVujs0cgGZpK/Q9fK/mFFlbGvmN46qQV6RRlPNZzGogJmmSwxvL0M3bHjKzUlWLaGdYXHA7wuUXALQ1AfTpMdvRs+Z7y36Dy7AdZtO82i/KwUJSD5anVRJXidq0jXeSCreVYe61E+cd7eaPLUuXCKFx1pLcYwbNLL028miulGc7XG/Kdc9LSrNhlDR5N7ZTuZcq3pfqwL1Yw3bcU59iluzCST1smkXodaqz66HHKQ9YII3HWbOQFpssBQD8X5UsRawnLKnTNRGumY+zt58rekUU6fU3lw2HYi8qSBkFJIHbjta53tUMdXuFZ2lHWAHBxTvOfZo+daZezSrMvpZks0aocE/RWw+ynFRug4mego0SvLNVvXgHMnB0tK7YWt0I53o4dqyIkkZatqNTvOyTneBJIO8qTRDtzkhB3pRYgiA7Cpc+1423MolrnAfquto0rOwSlzcTVo8AS/dBBlxaIxKVaKNG7YgEVFiNUqF5tz6eZpoaA+SQqQnUxkgmpySXJIFuWrSkkRzsgEH2+iHevZdSjiNFRpfHdxhRaJYRltFZ5KDsynGmLK9BvikEyvXg26LcEzZbrGBi4grCdp0p0d9sIymW0RVteaHLVgk7A5JAknQ73nbVZJJJIyXp1knahatygxwiuG0pq9Sze6CbKQOmxOWYaXNyJ9AWgD5LiHZwTB8vZMVTNNIkgJu6zCW2NraIctaDF3fGte8knLMyKQ4R87OB3vI1JOB2TQDPjd2JckCHBZPRTbBjuzZW6mE4k1zcxpa1b48FsBzrDfCtwCjpBut43HOixi9DVFnwGhivNkXKDbL0ySfOLqUranVy8dR1hbNs042vKeiXDGv6uoedJuDBTz/qsML6GF6QCoPZoY9ZGSa3M6z3AmbHWriasNclaBs6JDVEO4epvAF1OvWgVNIQA78JcQeFZBK1IqKhoZ9QeutXPTJp6DPcZ8MPSPY5xsQN7tlkdYx6Ap6rxpGen80GA+9kemzfmQ6Q6SDLJ5pZ9ZSboYJbRg1iUuu21Xq9g1WcA1Tt5aQx7NsSBu0xuhsY3bo0rZomaBsyBzpwTbOa8i07Tq+s2HySpp5mhJt0yl0CDs1l5BvQ8h45qbgYejY0NXvayyDveK5jv4u06Gbq5W0nMu26VfUFLKHlnM0EOA8bMiGWc2A21lVDSolAYMhGNhD0TlVeAyKnSjpFFUd4UVIu7dfjtbZzHofYO2bhvJ+j1St6koOHPOjSy6mZcLVprOV2qWsUe2LWcqNr6wVmy0aXqLbkyYtag3dJVyvx0ACjZhoWdsJPjlh5kI6GfUmqLG7omDKu5kK3stxaptTkqPSkTy+Dbdi+Mx+iehrOQ5qDALmcoj0tvJQXpksWUtASndUeo5U25JSlqsDKOwcdvRv4D/ABai8+4l15aAdEuuWWsxoghHhBm91YGVXazwFTV4zK7oEDMI0MAMXRTvS4ixVaC4o2QOdamMVVDyo9C5z+bSNJOa0DJm9kAG260HndRxcM8jQAOpbLF3tbtvrQuW1FzVavehVMWdA5pRxcd6sDRSWqw9B8RJWMeCvVD9szoOo3IXUDaNz6LD0s7LQVbc3wrJEd9H5zSB83nBhvgx4GnnzRkWCegLTYvLxHS6SfnWGHAXGVRCsr3aYYETPwPQJBxhODsF5QgdM09lWBXXQYvWd2iWrxF6cgdnLBXlqiPZs2O2PxgGuVS6GwHnNfvQUPRQB6GGzD2x4h8m2swcaYNeg8WagrWXHg3K8MKlwlm040o1nfV69FTgltJe7or5tOuzjscI2tkwr7I08dgxdJUA8cMxuHTzxNIaoVX0al+oyxstWDvIsFcVePkhoPdWl6jPm6S/RKZHKT6wppN5atqvLwOSvUcluAwA1Yu5kn5VaW6n1FilL0q+UTmveyk2E9bzpg6Tp2yzpv8An9OtGgbKVze1XMZHzIfz+jNgDStknOuec7AsVeI7OdZyd4Ek6KdnGSSAYfOtGqcM3ywOaRJJm48jFTLSFJo8XlS5ZGJu9RgtG+XEavMuD1T4cT2AZ/Gn6pRpuq0baKh1BB9rczsiOckFJIE7IHJIE7IHeSM5aRHJIOdkRekjOSQOdkFySBJIHZI3JIKSQJyREkgTsjJJAkkCSRkkiP/EAC4QAAICAgIBAwMEAgMAAwAAAAECAAMEERITIRAUIiAjMQUwMkEkMzRAQhUlUP/aAAgBAQABBQL/AK+iZo/shSf29eNfsagWdW57Z57ZxDURCkImp41+1UDLjyb6dellLVriWJwfXOyh664Rr66I2+P0V6DxV3KqC5XFRICiwvAxh0Y+NW8uxmSFdGePUrr60/0hSnp/X5PpUVZDWyq1bPj4CKEsxyMrMQoiUPzyrRY3p/X4n59AC6HxV6a8TXhVlFG5+ByG1czwITF2ZrzMjF8MNTXj6NbOvTpfXW+60ZTftrut9QDc4eJU3Gx+BPJlvyEs6nLLUg543cOn6OiyAVoGs3KPi7+TwacW9CpEUTHq5FdRmJI/iPx+J+YbiMjnPyF8HLo0QSo1FGzYtfVr1x6+TdthXnYJ+R/KKTEbjO3UN7Q2sY5eI3JUFhnSYaSJxsEyHPDXjSwMk7PJJMKzSrC/21Q8eRB8SwfHcrEVOKtoHUG4u4fJ4+MzlKcmWOKq67OaZNipWGPO1T2LRuzLTSncqqDxhopZqvi5ApuMbYOyYNCchOyd7Q3PGsYhLuCG+0zusnNxBfaJZYbJzYwOwna057mxOXpSqvY1dfDc3BXuHwcQbsJ+RnCeINTx6ZiAq2uSXHrx79UXWm169mcNSxuikt2VVpyawBIU+FzabETmldr+4yR92yuigZXAWJT/AIWN/vfrru6uvLZ190a+nOyMjotpQFnyDbjs5TDN5dsyn7auevGfuF13bRbV/g4dXY916rbeo9zlU8KMSkWErUzOvW7fnBHyf8lgUDAA7Crm1sEy6zEyFIu+5RaoDKNjzBuJ5ijdl3mtuK1FgAAGmg9z8RP00fYpq45F1vdm5dJuby7oVKYw1mXVdmV2rZ+oGoHL7u79QyVqe39PvFbZ1Cx+s4TBRm12B3yxwo/TiBSo5Wq6vP07SzI/5FQNlzkXUfpo+Ck+6/UE0H3vBb7lkE8TyVywvZFPmm0gPq0A8GLLOxIt1YiW0lrfuS7iA8HxCPwsb8YpIpV2tqoGsnJtZLMdCLqmXaLrOzGYWYezcCfcLWVzspX77KOKEFcK1T7JKWEZzXmZw0mGp6sdd31Wdj1pq/Jqb3NNPW9LqZRyWwqRk5hPW0ofixClW4qqfgTKrchxqL6LyeM5iOrnpIbj8uPGAfLucQMGLeEgXYxlHt8FoVC5tposY2VzGdanbIr7si1bpj3CmHJ+8col/fPEy2ViuRkyx8mmHLcmyw2Gy42KuSUVcnjK7etnyCxS4tX7ldY9i1M+QOwNUz5N3bY/4UzEt+LIGAXwsurVltr+UVSYiBYay8ZHrOPcHj4/hhwjfx4zhCjEDG4yxUQWZFistzq9l7WCaM1P06gdORw79TjNemJiaGTmdZ5H2c19LIyRbiqRUZvUCNuCIxU1Xiwfx9LrATadM38kJm4t9iQZbMpXzjXc1uplilIPiVB5NyqS20zRsexAraQTx6rWzWZLjHxa0axraLaRuGYNPbZm39Nf922X2V4mMllGPiLPbr77PWtVw6R0VIr5lyh1psW1UxuWU7CsZVPJXp6lln8mQdaIzRX1KskrGvDJYxBY6WupWR14M3kQfnGsC1u3yx8yZCSvH5IRXQLbDdYwKGldAKbH4ifGf3j46Y1eNke5b9RY2XqqYeNXu2e1WlZijrovtFmXXbTzybeupFCUVZa9uPxaX7yMy5uvHwauIz7Zjr1U452js1uXk2mtCSx0TDvaWag1yZAsTbEngja0fk9eg2Supb+degYgM2zK72Se+ecGeGzGKkCwOZthOJhE/Tq+Vv6hYXsx6xRTiKbcn9Ts81D2uESWM38QCxxqOlbj2ZebZxqmIf8AH8YyW8WRH5IKkazKyPGJaOCVpTLrO14NRztuOhy+cx6y0tYRm3YPi9f3BfXyTemanlGGvWms2O+LWRFyGVCZShY9nlPCHzGn6aR0sqY7UOLcf3a13t7drMvJ7jDMfJXibqapUxNYd+23uvPtrolOSkbGvYvTYq2nhR7a2e2tnVasO4J4nFeEJDqN7CsYv2w/m4HZaVNqVMNXY6tOi2snkJoGV4zvCooStt2Xrxt9KLus7L28NLtdHUV2rZ3ew+ZqAExce0wYbmDCE9tQssGOK+5Ti15dddf/AMgIf1CHOae9ed5ssy21X7qye6snunnuWMLhoBG2Fjan5lHAHwqfhQToqOIU7Fg33Kiqa4aa7Jaj4892dPZs0EAZK6uImp+JV8ISzA/g8oFJmtT4QWVCe7IhyrTO60zbGcZxnEzWoF3OucJwmpskaE8TxPE2JyjHc16cGDHoonuK5yrM0s8luwszsizRUrYRK7tEEWDLo62/Mp3uxWyIQayvXFSLxJfjx5cwlbMT9uczN+hUieRORnIzkZs/tAbnjWt+n4h/PL46ldVlpvpdnNTiaI9NzcB8/wBFlIXlqm/SHVtfUxNFArB46KrcOpaY54lreQttLQEg0WTipteqpR9uBNzoeclnwnxn259ufbn24pqnZTC1c+3PtzScECOfgZ9uApPt76g/qsyLigNjGcj6bE8TUWtmIw7o6tWQfBIJrtKMrKMj3Ea/kRd9zZexm5N/JFUtGQqRH4Kxedxrqsd1YVhW6ROLJNzEH2uPaXxtQU/C+tK1pqrZBTWDTWrZaJSYiIEKrxfigsT55BX3AM3uOCHK/JfzkaWcT68ZxmPjFoG1C7lyPcVfiAxLfAFRut4LCQqpyMceCGAr/hh65Zf+1F2CH5vH/wCKotOSnU8RipLk4soBOO1vFUa1it7qjl7VF7rBfYqozIexxOxyN2GfNmxq+eT/AOoFl3i3kxmMn3HZK4SXYLPjNSmjSu+5z0GJD4r6jH5ePRH0T5g/Owgaws2Tpq+QBnmKdEtzdgZT5pZyXTEXqsqU0P4xJQ1jm6zsutCtFSp7OfDDAWu6vrWy/l2g7xRXvIQNotvJIetoJ8hGbk3LzbYKlVSx2qwVvZOta5Txta67kOyF/A+RrROFuLYnrqK2ozDgYomu5T4ausObECPObWxgJyZZXaUgtrgtWXEGLrk+RUw/9PcTe150bWNRyLItrqp2S99rr33QPZx5WzyBAYXGtRqAKQC7MQBRTyluQFlSG+3daJeEUFJoxEZpc2jVeQeFNkyMbq9QZrXpTZprCwNVnWbbOx14ypVj11qCKpxUgdc+1PtTgk4JOCTrWdazrWdSzpWdInROidM6jOkzqnTGrKjcN7ms/bWirnL7pXWXJIoS1ibV8GCvUXURhYl2P1SrTqNMh/Pr+IriFe2s+hQh+AqLP5X5WeAuWoW8TcsretnHB+U3N+uzNzc5Gbm5v0GoT8dQStTbZdZxEoTqrNiIzObIYDubHJW0oXxyCG0GixLOJmvTieB+QiOVLkWj++RNrAgkyqh7jxvWX0WLBFHKxSuVFA5KlazglqXleLnk/wBB+kQKuuW2be/9FcpALWnimwsViQdEGo78rFs2Ut3OXM3HljlifQpxTh9qpn9uNxvSp+LWrxdDprAeTTH0tTNufmfhkYoysysttioLLBOb8TbazTXrub9NemoIV+O/Sx+bSvwlnxXXlRuCK0KrxsxjNkEHlLW1R6V/IVVclwq/sIrJAF6hPxG+VfA8FfjN7gttA7b52XzT74vNNNPNPNWTVk1ZNWTjbCls42TTz5zkwnJzPlPnCSZRT2TIq6yPSvxLG5T/ANb1AeRUcYnxPMSxdsDqM3KCGVHThhLHV63G5k6HofxWZ2fbqUoz2vB2vGou5dNnHZgYzba+RHKLzc8jORnKczOwzsnYZzaczDY05vNvG8riaIygoc+gbU3oj8FTPKwWQW6hck/xT6P7VVgqqZGo4G8kvB+BH/nZtmbcx2IpFjAq5Jf/AGbnWXx9IMR8UcEVKhZjpVU3DfqfqECkxWKwncPofRW1OeptWDLBNiO/L9hbnWWPz9F/M/KM3NmEp/0eRapPCz/dPdgWDK4z3Wg+TtLLuwueb+vj6RBPkAZ/5/v6Nzc5T8/sH6m/I/1JZos6kpbwHcJ7gictnc5CchOQm55nKcpyM2Zszc5TlOU5GczOZMbzN+NaPjrm/pH7AMI9T6rKOqFhOZgaxjXsvkjqAtedrztadzwXvDkvO552PObidjRe5x2NO55znc2mNiHm85kh/wCU/r+vyv0/1+wIfQen9V/zdnLMxllpxo7Nqi53U2Fljk0PfTVzOOWIx6tmpBT7VWlYrZ7qxvJQVtXq+vprStqkGO9CAtQgqyWXuEG5ZsWMJbQ3V/KLCPo/H7f59T+JWdOzBy0KjKhdQC1dSCanuY1hZDkkxchlgyXWJkvzbIIb3FhZyzsciwzvs4d9kbJtaHJtaG12Ai7EsO3+OrLOVbeYZubE+M5fuCH0EPp2cy2t4pQWXFC3p4nieJsTazazazazkJsTYm5sTazYnKc52H0A2IR83G1/6tVIeFKxDwg4TlXNpPhPjPjNichBcBDduc5ynOc5zM5mF52Gc2nY05OZao3+PRW4lW+0Ron/AKdKhroWgFdCdiWq3QrX1dZ3BWExhWbGrq+xZjFbRSyQ4tgV6GRKk7LP+Rk2X9N1VHdBR9qnG7JXRsZCB7bKuqwGW8uE1CJtUTXxP/TqANp8A/nKUvETtoyT2X3/ABpmP9h+Vbob63gsr32qajenv7HVaR8Mel+q2725YZNSlL0rp91VyTJqE70ZHsFsXcc/H+q8dnFy6mvG/HqtFjR62T9kYdxrooe9sjGaj6BPhthEueuPk2tPdPo8mOpxmpqcZxnGanj08TxPE8TxPE2JyELcpuUvwTI/Jn9THx2vZUx8ZszIeiUscvH15K6ldL2RMSyyrExTebMJGWYKq2VmZNqZFdbV4WQBY7a5eq8jOh+PWs4pONc1VONU41zjXONc1VAKYPbabpn259ufbn259uarn258J8JpI6J1wPC5P0Y2X00/pyc77anysrJyEpqwMcWF1TJXDoamgXKcfIPtMMr7f9NtQVUryi/5WHdzux7eOLV6LihVeitq8dQz7nlmKU1TnjTrquE3L6TTXdXwPFhGDIUR7IlVjyqnnj9Fu+izkQVbpcWe3s0tDMtNf2+BFYaHYWaM00O9+tHXj4rfqRgC5mMx6P03GJpwHc0/p9JHdkKvPvqsx7bDbZj3pWr2W5Va2ug9KGC25NnZYB7fGqXm58DF8PXV3Tq+xYnRZleMjHUcrB3Yjglm8PknVOOPsDRRj2023g1I49qx2196R7kWzINVstvRlYIIIOQEoAZ98He1TXyEMHk5x4YtFLXPe64uMttN+NmZAsmRld1Uax2HpXW1rU1dWMcblZZi2JK8cPj3UJXj4lcvt7XqPFteKX67Lq+E63ldPCO3NxzKNzrldgllhss9NTid8DOJ5CtzGpcOUYTpckVOZ1BWPhv6lNvFncGb9VxnNbUNfLMqqhbLGsb0rqa1rsV6Vx8TsSzG68hsWrvzAK2/UDqs/wCJi2brwV+ziPfzpe0e1lL9b75Q/lrq1HfbCS3orBRWURe5Jc6sndWsuuDoblrIvQA3LtbfvDIAhv8AhbZ2P7nbe4+Qs8iEfGVkBm/PrU2QlWsnISik3WU4e3oxeWQ/XbTjaqwxY+Qbk5lW7s6xuWUw7c6xe3MuHZfcvYM5vgPLZSVokQ8X5cg2p49fE8TxPE8TazazYm1m1mxNibE2s2JsTc5wuSPWus2OcaitcuhKZUmsWi3ssoX763otta6x7WHBbxRZ1LXlZPc9lAWpce0HJsyFS27JG7so2IbnZGdn+ipA5K0ifam65yrm0m0m1nITlOU5Tk0FjGDIYQ3Wa7WnY07TOydpna5JsdW5vPLeg/Ew0FVOPu/Jyvu5mbZwoxR049TcMU+Sw7sXS4iBKA9+QXs9xc4TFyIMBoMFJ7fHWf4onbjCG+iG6oxmqM1tuArjMIPk2XV9gGbigJlGgQYwmu7JaheAxk7VGqhTwX29ZnWCgRLMta1Zbq9XAV8xUBT8C+lWiLHXi3/lRyfK300gVipON1ta2WZd/KPkBsaU98GJY5XCrEAx6ocqpY2fXGz4cpjO952tOZn59V8MeRZdK1XVG1q+xKx+YMn4+5s4e6t2ljVtZksbBbfw7HINtpnO3fJwTUwr4WluuzYptJFNjRsawH29u0qWD8WH5wHTe7Tit7rZiMXlzcrkqd4mHP8AHqjZqiNmWGNa7fuUeLvyWEw/igs+WWPuzpVU6E7Mg/cITsbWriox8XQr5IK2vUW0WbyBbXFyVB70av3Sc1vrE7khyU47+0olnhteIPM9u3DG+OMp0TkvGsZv2OJhpsC5NLFPbHqbGABxU55HSqwfk8eTTtYV+YWe2dJ4oLCGVhOp9tWywUNroeVpYV9u09uBPbnaUlxZTwgoUKcbUWmudChNKomvBO4B4Gtretce93iXMqemXUtbPWwqGPZ2LhOZXjLBjpWddl387kbtPIXK162C69C7X1reMoJZ6KpYjhryZqalZAIuIPuPFtnZDkHXM9oyDt7mM7Ctfc+za5nZZAWCszvC9hm3nynynnQEbwkylTRmvpZAXG3pdxU4yUD99PBMhAdnlZkWPGtdm9Wq1Xo7OPYAcdtJxrgOjyM3FcAcxOQnITlOc5znOZi8nagBnXkZzM5GbM2Zzac2nIzZmz6m3aP+Yfoa6yzHbmv0cGAqramt8crXXXyrGMm7qq1TGX4t/JflmC1WnMCWup9CP2qzp0p67K0FSvSqQr1p9Yh9ORjvuE79VrdolDulK6jYvK0Y1PK3rez+Vui42stsTqqtVKrMncN7FVsZV7H39K7gxLGgw9Q0VCGumcaJqif485Y85UzlVBcgnuqZ31mNYmxZXBbRDZjwtRF9vOvGIZEnTuEaMZApOIOJQQjUwQBOZlo41W2JWTkUxsgcPwWvsJHY0GLc0GA8GAJ7SlZ1UCE1QmF5zSfCGVrzO0oKZToLPx/iz/FMuqNTQYtC1ZWKldePhoaq03ktVira9VFFz14yV01UWHHx1YMMWypqa1wvb46VXYqqz4uOpXHWy9x1WqVuhnZdHtadhjNygsYV9j736KjNEw3aLh1rNY9UbMURs1ocmww2OZyacj67MJJ9cf8A2N+ccA367spKqt8a/bt5wlG2vRHRmW5hy7ql/wDsNVtbbYci/wDUG+FX2/0/I8YQUzL/AIZArcdy235HQzYZ4Vk7NP8AOc/ldZyO/VUZyMcCcseuHLMORaYXY/VqAQQjX01MFa1SrKeLWKtqjGbXQol1gaUkC3KtFjUXJVVTksrrkoLasjhZzX3GRb3NZfyorydI2SCWyFa7IsFr4tiVljjsdIMaJ8FPkiH1B1Da5H7S+i1lofEC+W19CN2zosidtaFST1iddU448/x5yx52Y876J7iqe4rnfXBk1Rr6p20znRPsTVM4JOrcWnhHcuf+nXZ1yw+fqNjH/wDHH0r+P+7/AP/EACYRAAICAwABBAMAAwEAAAAAAAABAhEQEiExICIwQQNRYRNAcYH/2gAIAQMBAT8BLzZfxpfEomuGhxL+FLZDK+iXM6+iCtlDZZ/3CiUyXnEBsh/S0NkZdHJCkhvpwtHBebNiSPxjHj6yyULJF0NjY/R0vN0LwJ0SPxssZ4LLNmWWN9Pxu+sfaH5NrRfusch02bF0KS2sjLUdS4KVHGTd9E6EyrZITSHJPLFBeWL+HfBQxFH9LEsUJCia0SVLCYuI+xrGrTE/2WOqsjPpwb9E1R2iXGVxGvuPHWVaRJ7MkhIgujxZxlHgaGucEkmMooSNWW6JfRw9pGqbR7D2iJYitWNlp+miVIbsUmRkvsckf5DZFos2NizY2N2OyI/Rt+/R+QhGxxIwS8jSNUKMThaNkWi0WKhxjhZjH9j4h4TGSXSLpl2z6KNHmivREv0RVjstlWONYsZGrH5It42Z07+jp06V/Cv4d/Q5OiNV3CVj/WEiUa6N2s+TxjwiJ9jZubiZZZZY/GGR4hWVZTRteKs1KzuqF+SKJzUjhw4bI3Ny0WhzVGvLEJ4UixvCHdE/GVxZcqNjYTxZZY/A5cypDlZfpbztaxwdMpFItI3Rsi0WhzVZXwrCpLNmxubmxsbG2W/kbtH1hpFIpFI4cKRw3Qxr5FFJdKKHSLRsjZMtFmyNhUyS6ac+R9Rzzho1NTUooooVIk7Zsh/FoyMbGlikcOFo4cPaWhaskjQcfWlZQovyXXuZHCQ80UUViJM29FFFFFFEnXCXnpBnjNFZ5lUiTvCR+xEelMtFv6PcU/tjj/cJL7KOFotFo2NjY2NiMrJ4bSZaSPczWvLLibGzLZeFiMb6S8/Cifgao9v2SlxFv4bsaeKKKKKKKKEiZ+Tx8FCQlmzY2ZszZnSmWbMsvFMr0IspmrKykKs1h2NvxlYo/wDS8UcNkbMssvP0Io+y1ZxjPtjSG0eUMfj4aGisJ0Wl4LRZZsbGxsbF/wALX6PP+1//xAAqEQACAgEEAQQBBQADAAAAAAAAAQIREgMQITFBEyAiUTAEIzJhcRRAUv/aAAgBAgEBPwGjExODExKKKK9lbuVKy/fQkT1a4Q5t7KTXRDVvh+ytmLdvFlt/E9R8Mg3J29rMr9mrPGPsx42U7Q5JKzTdx2mIZTEmSXAtOR6MvsiqRyUcjdcFCZrv5bJWYsjwND4Ryac6TREn/Ej3aNMi+xCEvjwNxdEuGmiSWNkviVlMk6aHbbIO1Zrrm9ob0YowrojGhRtH6j4qiLxcokH8aoxaboxfp0KEkRzSowZi32YSwxJQcrKlB5Eotp2W4u2jSVLklHJUSi49iEPkSa3Q9R1SGr5kUuy/ZNtvGJ6S4oerFWZq0haid/0esnG6JatcIjNSI8saJwXkrnZPb1ItcjX0UK26JaVR92g8nJspPU48Gjp5Rbl5IupstrTorJLTiL4SlZpwxiRZOX0azqItqFa2qxSoUubY5OUWhbtpD1oLyfBy4sinG3QnqVxE/d+kSUm4pn7gnL62iiycslSEimvdHkisVQ9OL5JQd8HptnoV4PTop7YsxKMTA9NEaJf0Io5OPJh9ezSNSdCmS1G+jOR6rMmcnJTKe/JbErJCMUSkukLliP8ARx8iIy4NRZRoqlQhvwerFOiIm7oWp5Z6gpW93tytrJS8EaKG6FIsoTXRO64PHJKKRSMEUkRio9MxiYxOC9uCkST8bSdEfvZsjK+BKmUI5iXZ4OzXV9Mj/ESKK2orfydbS5e10XYo0UXRKaFK+D+xoxol+nk3dmlpuBycnJRRRRQoszTeJL6K2ooqhMkjhM0ez+jwP5McmuiLb7Eiih7UUVsoPK96KK3T8MaojFD4YvJjTMXZGLRztZTMSimUKPJ0WNbv2Lng6JfYnydmRzkUUYlFFFFbLkcdqOvd/JC+tkqZXNFbWXtyc70RIyH+BDH9jbbMjK9qKKKKKK2i+BTV0J/hZ4EVLpCT8llll7X7I8IUGmL8XqIkyzItnJyUzk5OduRMy8EZX75zxM0Oa6Kv4oZ5GLhe2yy9ojj53yR6kR6vBKbXA9R3QpdWJ9WaMbWTNOq4JoqytqKMTEooxRQltPUbbrpEnKShHyS84/4amnjR8aFpz4kyoK8n2KWl/oppdRFN/wDkTG7HKmk9qKKKMSiihoiMWlKUcSOm3Psa04JIeo5fxiY6r80f8f7Yv08DBFbPrbUTujSVR/FDvb5XwQhTYopfiR/hbOS2Wznbn7Kf3tE0r8+5ui0eouiU6ZKTQrfe1FGJiNDmvApJmJiiitsol+ySbMK7ZlppVYpw8F/0Xs2NsXAuRasW6FNOxOLFOPY9RXR6qPUj9il4LMSts/o+b6PSk+5C0YIUUYlFbeSXZa+xcIWk1G/J6c42Qg4sweMYkMo8UR0pcGGMyK5bF+GxSdmXjZqym+yjF/ZiYGBgYGBRizr/ALLP/8QAOxAAAQMCAwYFAgUCBgMBAQAAAQACESExAxJBECIyUWGRIDNxgaETQiMwUpKxBEBicoKiweFDUNHwY//aAAgBAQAGPwL/ANDb8ufy5hWPZcLu3h6/lnlqn5LfkAnVOaRJhHLZB5sfyQXcMrp4RmttoFvmVDWqyquatlXTmuaPgHXxuHVODr7abSzKCSsxpWE2vVF51ovpt9kysjVMiDNfRDmPGxrbqDefHmdRv8qKNaqLpsopnZVZmdtlvDG2Q0lRlM+ilzXJ03U5Hdts7AVkf7FNAaS2ExuC2k6LPlnFiF+PIgzVPc0Q0UHhq3KOq/W74XCOyaYr/GzhKsfBWwUnTbvIctmQ+2ymzM2xThoRXZVHLOYeDMRLWqDI9IVz3TnOJ3dJTjy2Wj0C4iuNc/bY05ZI1K8yP8oXmYp91TFxe68yf8wQblArpZVa30U/TXA1TAn0V9tL6oGcpXGv+1IEc9obsrsk7DCmlDROzrOg5GdVn/8A0L1Q5bIVXZdmQC5ugQP+FRkrkVWNlvlWb2VCOy41dQBVcR9lEq5CufdCRBCElUe5cRVgrbd4wEXjE3QLTt4oUJqPjB9ldOwjZyOfib8qTpoiKRKAj3Wb7irzcTsIZNNVmkeiIbRotCJ6p2GLLCDxMoZ2TK3BAhF0CYlNEAgmKpmGcNu90TQBuv0QwSxsHomtZwv0TW5WkFY2NGYg0TpjMCEMS7oCwSKGxWfVq/py43NU4xEFWghyB5CVJsFkLRAuiBwppAsiX2GiLA0UUHYfTYNhc2qjhd1UHdciDxtuEcsFVPZSGk9SVl3QFXL2QjJ2WhcOqy4jSOqhlgt0R1V6LJMNVAfcoz+pOxTQQmRwgwEwCwug32CxMP8ATupg6rDd9rdUyLNBX1i4Q0WTHDhCLi7eDKNRY6zl9TD9wmteYbAqmhvDRY2G7QrDbyJR9Vl6rGw9LfCeCsT1TQVit6mE+V/rTHD0VfAIWkqgynUbAZqoJkckCxw9FXNKsVw/Ks5Zp3jzCZ9JwpTmgdeYVe69pQcrIKOdCmjkUwqToMydkMk1OyJNlTknt1oVlTQ28KW1yugonEvC9gsJzplzk5M9VTmieSIaIWIOaj9SPMCURh+qxGhEdUJ57AUIXVTN9mjx8jZVXW7WFMqorCpWbJv+LSyhy5LK/fHVbhjoiOuwl0pqe081nJAbdAufbRYpz1f0Rc5fUAdKmCCicslDEA3lnyjMtETzMoHLDeqlwEcwgTEhSbprdGoNaEYaKouDaoGIcNVnyy4J0gy68Ikyg/D9wvqyJ6oRYIbMh9tlKrqt7uEcpzeu2Yp/K3WKcqyOKEyaXWoNhFlDhAmo5KXewCEkA9E2bouxOGEBm6nqoBHZF1yVDo8Be9oObmn/AE+GfCH4groFkw6u1KnFvlr495pCowTbNs3Wk7bKDptg0crbJJt+koyTmOgOy5WUuIoqPKyvEhS0o4WIIPVSBMkQviqEb09kQ0WpIW6YquLmgFDqei1VtrWQRmW7/lCysElAvFFfZmPC1QON2zfByjoszxdZsSs2CyN4RUpsNAceSlwBzc1DeCVDuG5Rhu6KJ7fsaVlZxRQJrmt3tYTcxGY6baCqoJ2cwrAf5lDQPRUmqrfYCdploIVKLJi90PVTzUuK3aAWVVmcjWFxErh+VAC+piRm1PJOOTdbYpmE3T+UTyv1Ty6DhuAhF39Q70aLnY0e5WZ1Wg/CDMJtTyC5k0QabAVTy+g0T8RupuVlFhROjQQEcQ62Qwx7oA+pRf8ArMqh1gLduVJKoVW6qgGnKuKqgKm+7U8kGzm1K0CAJHopQjltjTaJq0aFQN35X1H53t9FGUtKw7dV0W6bo0OwvP2puAxBvdOxzaaJmH7qXXupJk7PZQKlSeIrDZo1R+rY2FWr3lbx3LoOsF9Wc0rIw+pWTUJzyVOmm0qVOzk3mquDWfpGqqB/8XRANp6rSUJ0WZtR4MqP03bwExsLBY7KSi1/dPINdCFqdjhrKfjvOZxsqm4qmtZ5TaIYznig5rK3gHztDXmCNUS2Ceizu1qvqNmUPwzTovLK3RHupdf1QzWnmjHKFp3XD8rhKrOyyJFxszAw4KVvX5Ku882CqAY+0K3UqVxgKjacyqcXILdI7rfwyrO7KjcvUrdqdVmuQU4ddtqKWipK3xRW2SwwVLyTtoJXD3VSAt55VflycG5JRg1yxCa2HUXAe68v5XAFwtTM8AAoeq07LTsrBVAXlj2WitfZTZRxLiOyqYHyU4wRmV4GqkLl1UZjTkoi6y5WzyXCPUKWkkK+x4GrhCM6+DMq2W5CquIBXlbxPsvLJ9St1gC4o9FxlVJ8FfBcbIJorq+3VWPgAcqiXKzvXMqFwhcSkqwlbtSmuoCoJjrzW8K6BQVmbZGimJhCkEKHtU1nYJlUbZUVFFFZvZWC0WnbwX/s8x0TnZXLhPjEk5lI0oSqU57HMHNBaKHI+iAtlC5dVDZyqlCnNMbyiUKuVA4+6phYi8s+7lwnuuE91UHuuE/uXCf3Lh/3Lg+V5fyvK+V5fyuAd1w/KzfTpa6huHX1Vo9FbuVw/K4PlcvfwDDbSArq/hholWUPEIpuW5UOonHmiKTdbipNDCrYI02aquyADmGsqywctJGiDXjEl3+NfaXD/wDojP8AT+4MreaRsxnbvTMnl72j6Yu0XWJlcSWwRTmnsY41eGKhOaYrr1WGX5pe+KFMBBd9R5ArYL6Zq2SsL8Liza6Jhc0EDDLis2Ro/Bm2qxR9Nm4Gi2qxDhNH1MwFrJ+ThnZoiDdEctlfMIr0VfDmfRia3CblB1Tg01H6k5rhvC22CqEjdRi8pzIh3NOFfqBUj6jhXqrJ1YRrFE6sonkiXxJ0nZhHkSsL6vqsV2Ia6Kd6PVYm8XCQBOws+iXAmZzQn4Yw8kkJ+OMjA4RUprRG67NKL8gDReAmRG5ZQHKWmChvHdEBRnNoUS4qN4krLizEVRiy/wC1/wBpyugYsqb+JzKk1K/5WpX/AGs756BEUjJRUNcqkKvPMSjtHROJ9V/hN04clKw36m63B38BIBg67G7ubK+ynKRlaSt47x15L6bdLJg5unY3Ee7Lh4aL4osLBDRUftWJhDDADRxapgyt3lh4IYDPESFisbDXzukp2aJ6L8F2UsbvsIuv6dumGySg6T+M+d3ksUOY7I/czN0X9QRL6Zc+2YMeizIr6eH7nZDaqdOa34b/ACqYYyj7nLL10QH6duV336hSN5vMeCDZNDba7cjTVtuqsjJiicAZGwDdAAjZDSQE7MM2bmuFzfQqmK8eqY1pmEM05UAcMkDRTFJshiNFk7IzLmuUGZRTVcIzWzKIBixIWY3UF170uh+IaWWXO6PVHfdW9Vf52XRrpszdFCyMt/KzOoz+VDAtUGN9hzX4fF0VJ2UqsOlhs3mVPSFmBlh12xptAaI6pzSIRMTROdF1VTNOq/6X/SkB0ei17LUqy4vhcXwuL4XH8LzPheZ8LzPheaOxXmDsvMauNq42qkFVc0LjYuNndTQjodmXRZfuN1J4RdZWboHJUTWA3uirkK66okH3UPGZqz4Zlq5pzJo7xbw9whXMQrbMuq46+iM1TRzKgIxrtaHCM1kWmJC08VvFdXRqLck0RVQbqBcrIy2wv1hMmpAnwSoDVRZTYqnCbJzungzaKddkhZwN7UbAZrKdnJKst3uolh6ovJzddjW8yiHXwnyPRYO6HOxnSZ5JgDGnNimJ5LKGhodiwEcNjM29SG2ROUN6Dwa+KwRkBDKpX+M7KzHRQBWLDQIfqjVaUWsqkyqqvdGVP/4pp5HaHSDKz5tbLFA4VTwHkgUcx7DY302VRCDm3CJBglZQ6ibDuCyAzGAZCDi8yLfmOIJV/AeeiA+4qi3UJQJdBUmIK3NnJZeZ2lpT2m6xM33GFixoIRJnNptB5UWbRGkqygFyu5Xd2XAey4D2Xl/C8s9l5Z7Lyz2XlnsuA9lwHsvLP7V5Z7LgPZcJ7LhPZWVvhWPZWOx3QSm9RO31KjVdFTYNPWyz3byQjVGPEJdEIfTxGgh03XR10xosNkot5rJpKzFh9wvuRjNAuiGy4DWUIJz1kSqkq5X3Qp3oCuVDcxPqrlarVXK4iuIriKu7uq1VyrnurnujIml0+Z4UzL+naFKnbFtnonHn4uELgaSvw3EdChI02EbJ51ROV1eY2Uy1dFVkDsIVTXZsOXGKCqd67P6fBB4pcU4YebfflqjlzZs2UTqsfLJcxuWeqdnnMBebnkhkm2v5N9lHRRUMSqmfHXbX8mjkDEeBp5FFwnZp5gurYXF/wmcHHpdP9djSGHKG5IlYeXDgMPNANwwIfmuntbhhocZU/TaHG5RdAbOg/LJEU6f3Xuhm4RorIiA4HmvKw+yoxg9lJvtsrLhK4CrKysrKysrLhVtsKVGydf7Yhb4k9Vws7KgH7VDWz/pWTFa+dICbkcariXEVxFcRXEVxrjK4iruXEVLM5C4iuIrTsroZpEibriK33A+oR2ZTdR/bCea+4D02DDw+KN5ye0OIeG5p5p7S6uWQU1p+3ZhYWHQ0LuqxHlxa3PEAISXFuG0UXE4g4mURqsoBLnPgFMykiSZrNAszA9oYJNUXvLiGsBidU3L9zQY5JmGCcPGw7dUDi3c2bpmLlMupHVY0N4QAP8yfTebAvqsQEExDW9NnF8J03VEHLqo8Nf7Bp5FE7AQ4DE1BWV2I3ORlLkW4ZzOdrtDvp/igRmlMaRwmfVPlgIfombrdwymQG7pomcLQ3onjDDfpnTKnE5TmuCFmdUo0aHG7gKoNpSlk6vFWyMuv0VXazZEE0cZOzTujsy8iq322Wqp/ZGXZVdAEb2hW43Lsurq6v4NVqtVr4LHbbbZX1RBQI/tpc7svu7qx7rhn3Xl/7l5fyvL+V5YXltXA1eWzsvLZ2Xl4fZcDP2rhb2Vm9lZvZfb+1Wb+1cI7KwHsq/wtOy07IZR6ojZKI/tWg2R3APbYHYgzPOil+E0M5hfTfhAdUC2rTbY3F+n9TNfonHDEMmklYuZoz5g0TosjSDAqZssTM1jobN1dvQc0XZmuymHRog3TX0UCmYwFkwwMjaGnEpzAF1ghiPflBtRN34LuiaXujOYaBqsTFe6GA5RGqe04g3RI67BNvAQDJKzf2jZsqBWQxG1bCa0Ug1W4Jiiw2Hi2T9Vn0darC3gxrHEuCYSQJxcxCxxnZLjMkUWLOJLnuHZDEuwUTsNjs5e6SUf1YlPZNfyTnhznZvthAjONyIiyc0Fzsw4TzWaH8GWOSwSWOnDELK9rqPzCNU5zm75N+QVlURsp46McfZbwI9fyc+WihvuUJIIOo8JDJIVlSy5BQAApN/Hcd1cd1orq6urq6v4KWGyipbwQLalBsZsQ903Llqn/AFWj12nI0mEcQCgXJo1TnYD5y6bG5kQKNAog3D8x6wv6bDsy5Ri3gytlS94b7rzfgrzT+1eY79q4n9ld/ZXf2X3r7196s/uuF3dUa7uuF3dcDu64Hd1wnuuE919y4PlcPyuD5Xl/KkGDyJ2RZEX8DmQZNiEcQ1yo6YbaSvoYN7eiL3cIThl3Y3XJ00e74WIMNwGXdahht4jREfcQmNPG7ePQLM37dUTjCosUz6Bib1Rw2mcV/EeW3NjGEXYJsjImioAFAuV+MS5/Jq8p3dfgktd+k7cNxPFpyWGGyS5sqrT2UOBb6rcaSjlaTCxDkl8wE4ZKtuiIAilSspobIsMSBN1pMZss1hAktbNp1UFrZeKTdNeYh2w7htsrT1Vj4c4tGYrcwx7oucwNcNQhFyP5T8Qm9lfeI/lMm0puLiHcwxbqg/ENq5eqL3aotxGZ2kyiMJuVgUNcRtaXWUNMtVbqJhXCc79LZT3F8RVDEzC9kzK/NqnLO/gZUpuUl34lyOa/qSzjaA0eiLRXEZhbqwcM8banosuKB9PiD54Sv6YhwDGVd6rdc1oe/M6tgsZzTxkNHosODh5mmTnRMzOqYRUuAzrFxQ8OLxDQmv8AqfbGWKoFuJl3YgCqbkJNK7Cemysu9lXNlW7M+q4h7tWmxuGPRQ33KyNuaBNZiPyxdBmHwNTG5Yi+wAuJA2wwVRaSATqsuC7PzPJExICL6zop+4ar6rrCy6aLX2Wqk21UtMtdZcDuyz4tANOaLuahs5ZsoJI91DsMvcTeUXm+2y4SuEqIquE3hEBpKEi64UKXVZ4gERNkd7TZVU8GG/DEk19E045G7o1ZMMAnkLLM4yduVglZnQR0Wd7srExkyHIaMAkrD+luuNKJjAqcZ/lVNSgToJQYRUaprGmuuzNtGUZi20riKqZ2NExuGD1VXA81QgRanRBrLKhr6dFAm4/hZKmIHohxUR4qtj0RxCD6Ibp5LKApROXWQs2WsQaqSKiuw3EbNR4S7DnIpqWrLMJ2c0bSicDVjD3WLDRDLFZwJMSm4RN3SmYQph3csw4cMJmGNN5y6YabyYJKbPAwSUyeEVKa1BNyiDsB5KXPV/BdXV1dX8Gq18FirKysrKPAGtQa/icm5ZkprbSKpwaIw2iAsd3WE5hcBl/lUNXVlD+mwK8yhhXYKe6a9tJmi+mzhKLR9vEU5zjxIZbTLkPpepWUCOayk0QzGY8FTTorPPuuA/uXlf7l5X+5eWO64G/K4GLgYuBvZcLOy4WdlwD9qo0U/wAK07LNAg9Fcdlf4WnZWGyMyILqhcahzmu9dltmd1zX2RxXWbZNZyUC7qLM71RebmXbAGnQLniFfVzCNEC2gbZQxleYCtlnmVvPCq5yr8uX2Kw/auEftXCOy4eyhvyiGl5PSit8oDmmx9m1mAGgj7qXXEYyZ02pzZgFiEmG1cfREjNOUGOpRaZjNlFe6bBNGuesRjW71GZuabQxJ9wE0Oblysz5UGAFrSVP0wHZXHL/AAsPDArAQ/DZxnsEd0Vb/JUQyBi/wE47tWSrrjj2REzsA5rI37jC+mLi6e88bvgIFx4dFkZbVZBfZ+HmUvcFUkr7AuJUDiqM+VwtX2/tX2/tVm9lYbQUSWETzW+AQqMb6jZwidKKU7O3eIjMLrLS0WU0vNlLTBTnMJaDCL89JlRmNoVXuQOZ6u6U19czjZcL5Q3XSbKAx14Q3eidSQ3VAZbpwxJBFzoPADyU68kX87p+I65onnqqNW+7svtnut1pKpDVVx/Maq7CeqiaqeY2EZBYbx1JUFgAOJT0ATd2ICe1oaTGYJzsIs+oIBKhuUhw+U0tcKS5/NTnHlgR/Ko5uUSR2Qfiu9ygM87lzzQJf90mnSiylxqyJ96ppqBmk9qLDzS7K6bWWGKlocXO6rdzTDvlBtbydkKdpc6kKfUqSqUVXH8gUNbIuLDAoUIjLhMqs5ImJy9Flz/jU3UxlZzR681lw+IOqdgRaKAbMgopTWm6kOBpK+jFyPZSZjmoyoSL2Rm+i07olhvT1Vwqn29lBcLwpmNFEzJhQb8/hVd0VJdVRWZRbpDq/wAbKRtqaLcYr06Is0O1mTVspn9OwS87z1kIgxKZJAzfCc7Eduh2URqVi0GK5tmqGiMxR/pmt/DBAQzihfu+gUyA04vwscl0VAjos+bM2hDAP5X1WS5xM10WZjTXVx2w0SUKEuXCe20+hCZE5WiyjLa1UKRCO78r6kD0VRRGBA06JrW0jVadka36I711lBot5xMKriuIq6uVGi1UhxHTZSyp4sLFdwMw5KDiY+q6Xu6clj4lM0ZWhYIzbrW1PVNEO/DMgfqX1C0nFv0WbW6qY1pRZnOJPgwoG+6qjVSRrCYyWxqViPYZAbRSNvDK1VlZWVtuiytuiHAmhsjGlfyLq+0Dxtw8tJieayOmmngnKYT8Rw+2AsxIpcJ7jpZYkzDQO6xMra09k544rNWI6pNGiFLiLyU1znfeg0YsFtZT8siTb8ytlnnM1tUcbDaXZ4gck9g4nVC0JdT8iu0dFyPgo0nVFwsPlf07OQ+oUyX8cud0Wf8A8eQmpTBhCBAC+iB+E26bmsXSR/whncJzy5EZszs0+qiJOaVDW/dmTh+oyi0GhU5jXxRE9Fut7rfe0e681i84dl5p/auJ/Zf+RWxO64Xd1wHupLj/AKVw4p/1qheFwh0WVcP5VcE/uXlO/cuF/dVLwvMPZbuK3sqPZ3UbN8F06ypynuqT22YuI6zWqGjeGEmAUZkjP/8AFjODhnyhrY5KN6Dh5Z5LEa0QCA0dBsBmPRUzFcMeqq5oVXlVn3Ks1UY1UwWquA3svK+VZw2QLrVz+y3KIO/qHwT9rV/5Coh7esq8g2Oxr8QkT1X1MM0TTiDeKDDbNCGGW7xW/wAJFAg9zKJ7gwZNEcXEozQJ5aIyrOW78JrsSnumFnC4wqvLfdPYHnK3VENNtVD6O0I2QYPsuHLtcwWddE5jJpt3QSqwFvulfYt2FQx7LjcuJ3dcRVztuq+Fk80fqOiqxM2JayzZvxOSbOjqIBBrn5QE3CZVoqUT9kUT+lUcS720QmmkJjUTzCAHRdDRYWGNSmjEdAumMZwtqt87wCxHqVz2AquZV27oJX4mI1vRUBeVutA9VVxV/wA6oB2AjRHFbQ6hVc1vqVvYrY6INZRjbJpdYJuU2RvnKl7nEJz4dVPcQYcvqZTEzCBiIX0w0hZXtlNGWGAymOrDVItCcXFFxqVObePXZnN9FPhtKiYHIfm7uyvhGG72K4VlAA6qrgqvCri/C43L71wO7ryT3XkfK8hq8hi8hi8lq8gd15HyvKd3VnhcTlR6o8LM8iAq/wBpINVTx8R/9Yf77//EACkQAQACAgEDAwMFAQEAAAAAAAEAESExQVFhcRCBkaGx0SDB4fDxMED/2gAIAQEAAT8h/RUplMplMr/sEULDcuFrB/x0SYlf8raMRQDWH9YXcA9o0Naks0/iEmZGM2eZRB62+jy5fT1r/grprkyzjrrp6V+lWYO+DiFzMOOks6xiCL6abHpWLv1SoFyhQKcuWpYHqr9CFFRMFeVTnGvRU6/vxChudJXUvBF4TNQAMGNodGZAt7fiZWr6GoR3Y5hZgDZWSGDe4wlVWNLw+o1LjXpkbaPtHauHp1X7RrHDEq5pmeskXcqAUwXmNWwWOsMquV5iTkbXaFV9PcwiYYX5StAylhv1ra89IjSyZyW30yju/vD3o9TbZvXpSmcvEdYQF+7AVDojllthZ1YoyX1SyGvBGu/hUsA8j0LzQIVjxz+EWxxHeLuyvW6gjFWzu1KzBKw7Es9jWigSqwiXmVOylyRGyjrb0RUS5c12jPJWZgXKQXWNNRyCtn7JiyWqJVzVtFPnzX9AK0ZZWW3UEw/3sD2gKhfBmXISvbCBZBYJpPaJbL29Ki8SxJkO6/EWYFaxi6viYOtsx4iJie4g5sYF0037x168kxXAaJgDrdmCQENK9o0u2n7whNIvAL7JFetknIc17SmajhgjDi2OUbbS91vK+sY2q+8F4PeH4h+BZd2TosrSxdoCW67U1GKIqtouY1Hb+WYrePRSfdBaILp2zJnm3NQYLLzQsgTZeG6hW8viVpiNIMTtiK7bO0OFnzFCXWt5jRZy8R2RepC2W3zAeCUimpayr98+YAXNnlBTESKSuISxhRBGUxbhupWZVwksIUxqDsB5gFS9RhMGLyfZNpS5Y7xsDQccwC7dDHT9pRnxxNF7VcsDoxHyLGkWjRzoht0OiRUWz2MRUgdAqMN/WdYPmKGh+U6Z8GJ2pQkHWsXKEqFbYLoOmE6wxdlXvOfu2UJ8URrFwVMOHwzqL5nUf2i38p4fWLWyCheamfPsC4LmFsXCxfggu6INrjMoQ4liluAa7wBZ6QqOGuJQOm8oAq50zjgYXNSkauPsiMscjHcltrjY9uzpMMKwDwTfX8LcoyrgZuR7opfuzyJmFiDCW1xJHzasaqHU9d65iS/YYBBoErm4NllkrMdvsIC42jDumJQ8pbReoBKHcFhmyGKJW2QrBCaAh4QrEqWchKl1UDzGxFr9IjAHv1qYZigIT4jXXMXEpCkNfH9WLXP7KhqMwqulQRYsXiBQvA5g2GmCo9cps7k6N+8uSeW6gEE6U8NzFRVYPMRZdPW5cW6nmp2FA57kB3lLiqgbztLTIqwYaUc4v+YhYDXbHSyz4pHoOwIlaE8Ix8kqepWZiILqPMwewLYkdyrsTwL1IFsPdauvMA+p7k7qE6RAluYA2qx/EuLiUHxnYSLvOd4w4iN6gNoKPEyAxg3vMwk6nowV4v7XLI8wCasePxNdaV4ZTbr+0yTlylP1SQjg18R1lEIrbviOXaHtOflHs1Cs6iCb7vmd4jGJg44gBOok23vJNjpqUG62rzHVw6vTLRXmTma3uUpzG+kaibdkZwJKuV5hrm7yo9zedWAFC+U4t9xj5UCnB9pfgXAYYzBoQpivXean3JslXwalwW1Few6XzDc5V+subJaCsbgXFMZL3BJ1JmXuESs6qfEOUhyLhS7Xmb9IcabT4mZi64l/arb2IrHDT9IkULoCKUFQHoRGvmmIpbtR7eUP3KwrhuV6xrysWARLciZi4a7TKC7tcPVy5zUlIc8ZTGM1mIZsbjKMBZ0hEJlnEqLsK6Rxrjxv9pjAqd4gavUs04Go+0aq5cojipZw7RuaAdLzzEZBUcIzAVi3rOAvdOEBxl9YAUXVDUOHTp1mhKMwW2FBArzVw64lp33AYHbsMCpwCtCPorVAEpqqVxUWCD15iuQ4u+JjODDncE4YocwPj4Srwlwl2AchiML8DLIWitprUEkdwbjkOhBpARGh3txBArcdIS+EDLn4mkvzBupAo+SvBiWqb6O5gyrk4SgPpvWHL5lbAdjn8JcrqpR1j9ICiyLuGzyEoV6eKTsx7tEu05gFLg6zIQqCCr2LuUGrF2EIPLzMqmvgC+ohlmQs2ZXaHVrpKrW8Y5ZTxBbvAlS3MfCokADGI75RcoxTxKWXRpB8QIOIAQo0Jl6qQLkeU4lxQGzREHnVvdAv0VKlEqLnvZU4Umj0HUE3RcyMyxOA+8aQKjBghcckuGcC6YdnO6hjJqObJwR/iLY3HEOk3VBcfiVaGFsF5jRUqUCdrDLKYbunEpQrrum8OSVrEQKvP+ExFugPwgAAItXv7yvsXRHl8gQ2Mu7YtA8lx5j9v5ldb3jXAEsXBmKpiosqOdEIlUvwShGuRuHdiOqwVP8AdZkXgOx1mXugc5e435jTOTTdURpV1Lp1mBmqJ47R2QuzE3bN4cQkWDfYh/CX4oH1NQdPtDzG9+JUIyp9ps31QbjKsHtIVMw9QmTTKDK9MtTAgQL2Ga1vdfiVgeXo7s3blVDM6o9TGG4nYNessKsNypauDghNauIJsGKZjFRBrn6TB+9PbiCOwOkx/feBkitW1KsrDPMo/gTDk+Y2MtwG47wJafZAwVc25nKeHdHxVi1yo9Ze8azMMhm9C5TZl+pEAYSuyUxPYKl20YAZgC/kotqyjtImC+8M9yl0OYOp/ARtpNeEXu8/hNKX4JTG1/CWlhzOgQham+ky9vVhoPviVIvTGYtwWOIkrsN3CHB6CEp2ywCB4ewioMjjwRcPYZqAmm3xLZRqAR782qZHpHQctkW7U3KJEFjD7MIeUhix6HdTI6qyLsGDogVGOyaiKco5iF4fiGfs18zPhpQ5eJ0A5XVh/wCK8mMg1v8AtLjFW53dEvy6iyphj4fEEgpwQtju7dp59H7xae3XtKgdtd+ZblGUYL+5Z4ZiSzIdCJeuHQgLuXq+0zBpMd4rk3l4I/CGBA7w4LiWLqxK0tq6iOYOkS8zKLdvk9iUgM6PIlglXReswG7XNRHwYJiH2eYCn6XuShYbMM0l+Y+goYvb0IBO5pzNRaMWbl0sCD1JhuBqkz0vR0E7/uSnRlBd2XPm1/aC3KhV1KRY9ee8u96DSIdh1OXWB3PQrUgLTKot+fvAO3J2Ilgk3qWBxqwoLG9sv2TAxXLI4i1AylF4UfaYtQQ6vZHifiE6jzKHEt8ZcogX6dYml7mq2Zm0HOLshwNtEFJUL6L3lgV3Z1jV6ejKWeJqIrYKo7h9gvFZvdj9kz8x5l3GSF8ginHaZDmLVKDJjEofQ/WkG1yzrOuiES+anDRcCpYOMy6XS9qXsveUNXn0KUngTQs+E/PNKeT4KnKwWAVw3cThhguJIlOm8wroQv8AKxX+SB2hXEbvf0e7UlKJxz8ItX8GNQk6xlRJsV2nc6IKNyOkOQ3Y2xsCyreoTmnJ2xOV78yptq4irSmpymRgeHMsZS6BfLA8EngIFyG9oCKpxMdxe5wiSFOusYhuChaZZYZ0ThXnBoR1xA9icYO7KnZfEKHw407IVKnftQqP5DHbfllpedpmKOFDw+Y06fM/oY95KTFaF1KDSVW5ehg1zdwGK8e4y8YCds2xCWwfaYg4lqOpbcREYri6j3zWBI0MocEtKua6BMYCimzcb0XnxOqDblNU6ldN8SwA8vaYD8JyFD7SqtcB3i2l88zPMf3mUnw0itJrdwaAOIjn318y6hoHglH0NvSPMjetZmLKQ2gZaoe00n0I/wBid2d/0T1Jb6ZiPf8AVYiHbMHpHpUOr0gFDEagjuZ5JQupv5OLom2kopE9LQxyQMvvGlYFXcsarfQhsdPIVAoFAMsexL4auANzhD/byyyj4PPtK72mI4DbhcrKqBiYI+xOJjHmZggg0nVLDSGWXKiluiol8t2/hH2/v/EH4/DMuf6fEujs/vpAzewCH+l+J2/2eJXV/rxD+jgKv6saagnR+UX+VnhPfN7ty65lEouZvmSsHPvDpXylaA+XGgh7LR3CukeQYv8AgW95snMq2z3l9Wdme+VdMHIT0iwqt8LLTVHAHD3lPE3dLlE7XicIaIEdhVGg7D/Iu9kK7P8AsQ5vxHZLoJyCYlhaftMLi65i1FvEQBROsspUFogq6LmNKREWGepa3EPNHD6EwHzgSLFwsa2UfqyJpOD0oRKGLLQuDaYoUJyjLNdXVLt+Ib6bIafZDfTCUYnG4RKGr8wzgye4S/Uq7K05l8kO5ziX1oWBhZxAETabuIcIPorLLWTgrUX+kMFVb5WcrLMWELwi1LJ8P3mOxR3mJV8S0t0Zkaou+subdMaZBtd57QMjKLonERXokU7zdyp2lioKrqgOzW4wqLVNMagYGb3UNA6CkIxu9GLC0V8sQsGXcY4mmfaICXi17zzQjT2l92R2bYo6amH3gejuuUEK3bS5mGekuYambn3YhUauF6qCxQva6StFgcrl2nWqi5mIZ69ZjkLUwWXuuk0PlXDGloOCNoU0Xx0hisaqL1Acd8mVZeUQkqjMcG2M8QPMGmpAIEp5bihbZ3GSWMu0TWrbLB4IsRTmX+OrUUYFfgmfG4PQvklSke3hX2Dm/wC8xQlWyrlCFwYuItMyS58qyA4RwlbuyyiX7pk+jOr+41piqLW0ErK4qTIilnEYJ5xS5rEN62QjxFS2UYinJUitlbeU7vZTiUIlXQYW2HXaECs2497AYjVr3VJjzA5YuwWXhRQF12jpEHfCX9T31BGomo0pi3Q0luWLbFBspKFEttqED3+InDm4ZVtjRDmXC/eZUj3ekS1X5WVVV1tj4gW2HQyvmYXenIxWDkoReub6pdQxULSQobRydIKnO1BJ2TSLWyAAbCKJ1cyl8wLYDh9UOA05mplaVBjmVcHYFWcUQ2rfiN5S6M0pim3o9/ZvuH0U5agCFWyE0Yq0I062anSU6a0DGAD51rNMZRTMQXTXRmFOWWCSyW23cRHrgB7p4bqMEzbrqgCgvkwEGjs5Su58wOTXmErVtNwszOrdGVttl4O5hUDRy/QdYjjJj+/ggwdm1lVlvRy6wKbXNNzms8xl9ootpXQj5m+2d9vxHywsk3ap6L6yu1tM3DB6sQws+UvCltnPBSapEOOYz1sURC+prCc/X+ZkA6j+c6r/AE8wz17EquEezFHgecOT6sf9Cf0qf0Odn85dx+foF/tpT+Jj3Xsxp/JM9LuDKNt0WbfuP4jGyx11kKOJcKYVK++nTtLLeb37Eta9CKPQ8yxwrLUfg1g8SwKlhe+uguWEu9ldEAQaDQxEpeompXUL9J1hVi1ogcXJd6YKR6jeHfEtUXX2xgUhqphrokJmvqhTwS2SumCRdHT7bgKJb1hEXADCiVBwTVUA0S0wP5h1tivES5sLTKdIq8Er2lnaX0nYnil+k8Etz9p/WJ5fSCf5isfthpnYT5hAZwiDAtOdQzXDn9/eBbDr+l1YwEtV9ekYtMrZ0m19qwQ8F451ChlnviYbD1YzuC9SpyYU+8Rj5Ywhg+u5d+q/C0auDA036A0RJR7Qsue81AfaVNS2M6az3gdXzOIQ2uInEPrsfiMCF2OPR26iKMD5Vl8vZzdW1GkkjF4xEtzwzRuZAlQUFeL5Wc7XxQvpMy3vFhdme7Pf0A7TaFuBh5iuVCo8pyzHbc9u0W9y0eJs9pb5QEBNyWbwmWI0LgPnLDLJDrwlZjvbiABqbpjk20ywL5mrMIR16dJoTkidS8JvFoWMzWFrMBdkSy5VvEAhnh4lHbG8zABbhj/kq53e/o2hWQ4YnYGpS1xWXKdxRroy2cGup4ZlIUTHUDCFI6McH3r1KbVW2eUwcsU7ynSI6engynpDsmGMyq4w7SxHHMZXjiOMR3wzK8o0dqi66ztkVl92T6x0gZW61niW6M5i7XhQlpWtzAOKlDFM5hhyyETF+hPMx6TU++PMCg1yYc1Vy7xVIt4MeadMS0eLyrQ1e1XG1E8vEVMIEHaf4fpLcVXuh/JJ33yn+wn+4n+lj/OZ/s4Tt0XK+X6zRhBzK+SfwMb3Bt+xMMr4ibZAEXhjqnMYBri9p8C+I9HLCQv4PaUdpgsYaV5eSl6D4WSK2N+VbhItd3mAMpmXIoKZQ98Tkqru4IhSrBYFZLniUcUI7mY9jC7f3wq3drQ7SbI2XJH2itNbF6l3Wq0RzrSOFUz7B3gD95jme5moKBbYmiX/AJJwCrxB/MQfn5MGc/KH8rD+Ti/5WHD8rHikU/ezLevwwTp+ULyjvpOx1yUsCKw4NSoFCFmBUIi7GBHlVXDaF3fERWDzMkxZUuXxOuamGUcOPaKWtun6DJUMQD92NPEDUL6uhMUSfKOpn7yKm4dGqQqRwAFVqJ9F/wBsqwyl8auY4dRBh50cI0pXtcEu6qrcq8QLOoYmb9pvbw3CuhBRANaugP3iyLKX3cwYP9qX4+Ipfib6SmZvOJWcQO8AXYcQZwhTFySmIrYQbrXphdmATfxO+JTLG9QpLGIi6HT9A1Esv0JsxOjmEysCknEVGOFJ8MQ76HsynNPxOKlwaalJwYeI2OoMDqhryZVm5sdMuEPCpIcr/eYltXJ+YhJHFzcvnUNzf4nhzDBKgVzMReqY/pMdfpE7s+YvMAyljByphwQpvn4gXDvGpsa/Q+qCiqy3H9Q1Bz6kSvTk6zLwihXQqjU4RmR9XU9KARaR0nJtVllejOwzup3EA6SYRsc5fqncTvPSXgjj/KLZp49FB9nWdJUudBjgvEruDHGpR3N6JXrt/wAKJR6D6nRHhOSFDhC8seJx/YMzUt7CNrboGGqC0EgNRZG6Z/QI/wARDbKqAZJxaK/li2l95zC8s/34WB1RM9Np3gElraJ6ojhDDtiACSh2QvwXvDARerIAM1ePTKsR13iyDyfqcU6/8VZTBT6Kyo79DCtZTEQ30d0qXavMoCFDRlY4uFnlHuIXIJV5Vql0RJbBBtsDZ0PYfmVJJ0obc1PGUaLN/k3RHCCJI7iXBAR+OeI9q4V1Wi5loFibylOctOIGnkN3HgCESs3fKATO7coU8TbLffaYuSgcUl+pOIBmCExtlNQDayEWW6vmP9eZlhv7zmNepKpY9otv6DX6tIkILtOJ2dGBTNtlkDuvpMV6rlTVYINEV2amtUQRuajm4aTR5rrN7QTezFb/AA2XCRKuQJWFZzxyq67JlY06wp2TQwAsKiQ6QYBrUVtbLzTaoVFl3DRpddLioEUhdxqukxwyHA2S+oyKU2SzXo22eycS3msR6U31lnRWOIu4VTp1wI53Fu9895dunidVRj0RVc/pI/pVehiqCoRvKuAMx6MZeBbt1PdYzuAdSCR45fT+Jf8AlO79J3PpO4/Eep8JV/D1E7TK9J1xn+xHjH5lOn1hRuAtB7xzlmcFjmDbtbpDLLBN5sU/8iP6hmpucV09D7gcgyR6qfs/EI0MIbUP6FO3+cMPyz+1Zf8Ao/Mr/G/mBegnl+BiH8CP+XP6zP7DDofBD+ITRczxeMYm0Ae5IW4+hAbeHj+ImkFNLD6ytyEyLPZl1DT9JiuIaf8AuR9BuZE25ihQz47ZCx51tE3KVckdsBx5gMOW9C3ynZo+0BljKr28xsM7jo0GXN7l9Jdwc54Okl+yIIObdJoEA5JdzW76DcyA0qOhMB70Ue64iA1UC689JsgUpbXWAb1KgWCurBTMULe7xFMH1LVBClGHnGenuxX6ZVY+h2YlO2DEo+kLWaiuEf8AwEBHSc5qVYweVioOhGDKcOI9+XG4lgIACpn+xl7R1LZ1W9t+3WFfcV3vFHMAJOtg4mU45UvtEVXFUqxO2rIcVNPIPRXSMYJd7D+WYXu91ElqyYqe7FhorOC/eBCqa8HVcrosxYV4xR50ivMDVRrhtwx5qsgcdCC22O01Fs3kmDrmC3rFxavxOa4UrH0C4JZHaFKV7K/4GZQeq65+JjfRs0RvhP8AoKqW0XMggZy4mfQmLd9DBax0AlfmapZ3q5g+kv0nj6fZ8ynU+SU/gSkVDn5THRPBPBPBK6crpy+qHWmPmEAFdRgwqEdy2iX4nliV73N0ox6aunbxA3bUc/wjenxTMNKg0CZ4RoDfI6hWu45YjV5X7JTZXFZyd/QkqhaDyz6qULNwseo9L59iIFf8lAAd2w9v0KhLcBCsUdCl+k6xlXv5E7p/Xef5X8ws1ez8z/Gfmd36J/VU7XyJbz8L8Qbb4H9v9pX9/wDaV/R/aV/R/aV/X/af1/xmW6fbE7FN/wC+f2tBOUnvucj6YyxkZnIDtEG+GPn0Lmw4TGvtG3qyt72P61LsGFk/rMAPPQdWAEouXXMojC0GIL7XNDdr7su7GR5YBH8YEIu42pxHToL7PMtekwpipRQTDw6egK0bntUr1FSPRNRNoRrTTariKKxTUFrl2o9NjlBz1fEyNOEmMtAJz1Okwy4zzFQDXAO0vDOgqX2B6TYsU+ZmIJ46eYKVcK4X9jEgF9Lj06Ww8Rpsv+FTLdX3glEWqXTSPsebcjt0itLCBecT4PEwfPRa9DRSvEc5R1CGxR9z9Auquxyy7gHdL/pB1JQsAnvCKjJP0ITVJS3rBH1G5WtYe6EyW9rZeibpF8QDoHgwT2Gl5Y0HvAxVbW300dJUUDVQF5fux6NFWvaATJ8ylPag8xgQhtzEmbNJFBLFjiAoc0xr8ebeCAqqpgMBT5nOTLIKsyyrtJZuwfK4luRbJRhmgJ11aBmQ3E6ELeOUZpH5MLWR61zGfTV25ibOsuA4lTxg48ysaAacDKibP8XfSEXVtcqmWrH3gwZB3T6WL3Vo3/ZGKn1rhMVNT7EpnfxBSHLUPFLT2EoBj2CcNTud2EgVaLV1NNvrQ70+thx6aC8C69c8lL3Fvdr4FwxCKvggdhyyMJy1TmdmrbbAB8o+8WzR0mdeCQsVn2ynC3jwlo9AiLhz624d/lC5mqUdsBBByBhGmcgFV7MxcrpxPrE7JL1dq61NLJ4gtIttGNyyl9tZiAUGytMGJHNbOszvOMKQW695nFRV3i5atE63B1AqAtSMvQL7+1RXb3iU0R9L+Fs3FJynllCQ8DyxnaPXNQ+0LWHF8JZdNPWJlUKe0NUNE3vOCcxPw4m11vzUYJAdJnffeI2zA7suZs5TtVD6UPYn0mBc+8F9BBWsUtCKMkrZd5WJVJe40JzMuEeGytHvKcXht7J9Y4nBcZupsM7HhQlzl1DpSGrCOxQ/MvATWnrRt+YpCpi/sg700OnR9oqzECLxQ3ibBoTbsM595jImbpYpA1QL0k09XuX4h52xGbt4l1tuZoUF1w+l/vumYjhH176Diybz011ftFGqW2Sm5rLkwW+AX7JSRFQnPaXVpT7y3lmMQDRk7GiFuag94Ogfwo5PEX5iC4kO+qoCHTfilYeW2EAtC7lYVvHJ6Ybu1wdgy6uJ9fvK6vQrqS+hKXCeCf2qX/lO4/E8nxDuz+g9J5522dtn+xO6+Z3HzK/7mGqe80FXoYYtwsrX6RZFwDebhV3Iv7x96yOl7lfwUDA81QjQNvPKMmO63vzOWl8kEuDZN9TKyaD3VHmgRnj3Y14/IZSWypYTZZA5Z50ErcwE3qhTFzMGii/Tz6Cbi1YWxxDuEEaf1faJcqeqnSHygn50q/N+UP8Aa/Mf4p/PqT4/gwqEcdUZc36W0ME/huOKBqGs/wAx+J2nwlPV5MvwPtK+Q9iAQVuNzKEKabg5xmkFVYa96juEGtvRXiGz0jxWH2li8lD92W2DA8QXxXn44nVkHvEou2UvC/QmcXXHoSxH4P7zFFYB7+QYm0XI0XOMfBcHvfScmQf67nA9mOF6DvqHfdUoVmcQL1sUEcCkCl5VK6un0gTslIymdtLZtmQ070EI81xrbl+JSoBQdEPRaRPJgnfwimjKAMFYjW2iWfWznZ3FtA4K2D8xKkNsq1o7yggStOoMeBk41FExTe6yiFSZjgzA61FHG/2CVWFUMGsnzNjFuO1/aC1wiydbEYlUdkY75gmAOQPiXfsBXdg5DakLJJvIm6zt1gUkxH0wUaPxKYy+7PxlzhH75YN+yF+w1EeLzH70lx6R9kW/gl2/gxeg8Er0aMXTdQqy9gju9HXHQSdAl4vUvtq0pmKtpvpFQDpX7p2DS+1GotkuazuIbwI44h0xGd4lCM6gteZvAae3SbU6d9JZYG1G2VrUCjLdR0ZEK58yypNXDcsPEXhsjJBLMaYYhUtLlGXiI1iHMNqycbmsrUE0483M7KQrJVNQcRiNq4889qGpF1MTTkB2nfmNvV1dTl9qD+4p9SDE+3Qm3/v/ANFYuq59ot67vvMkzPnCCqh5ErHGXEWpSsD/ABRNKUD4HvAKCyvAX7Qroo8VfB92M2ANV0ynvBVIbbO5x1iNlpOVGDxKxPqnOWLNjbG84B28QLaoxwNYgxyxmbZz3lwhtVTVBGgpBVWnIS/AFauCkABUgcUcnfMb6L6CsoCgoIUDPKBqt8TjtEcHJBqBgguxGBVBbA8BF1zFEHaPsRxXvXbNlPf/AIY1i6G4AitiaYMkCs8u2UsKrFnKps17DPEGLPdbryDggq2bk4lyqTq8ykkRVwW4gVpckKNFGK0kOGLbyAzaDUydBCo/0QDYOFzB8m3M0D+tMLaFB3b/AAxMutL7sXDPAVF5HJERWkFW9VMJ0XdulnMMYNHeMaMkd2riIyKGJdobN17mHvADsuhXMBdkGWmMEbCLIoZeMdrZzUEab4gINWSs8y/aTmYrtA9bsIdp7u2HI06IpcJc8etHECpd5nxHxdIvYfN4ilf3/rmB8RNLWw8vHVJTANIdJpO4PStvllKHR9Jl25meH5YWIJOSenmHQbKA11SnWstU6RK+2uw/5N+lnHQI6E1dJeIZay18WR6MpJSHdABt/ErPzF2xwvEQRSwztjqy4pERtqMxilYL4T94qSToyKr9oGGwbpncVThxjTrBwirX5blirXtHyxcRIUNL4mx3vN3I255lgoVeZa380L54Xp8I1OEWDPpknXYQl9HWNP06gZ3nghos7CtiGm1DoTibok0cyF3S37g9Jk/7a8ll9XPSKiNHTk9ZxYm7/QQnb1XTibsS1VPEz3zOuJS4YWZqElZYppSRRu2/Mt1ZSUrrzFePlO++Z/ayvT8zwS3QluhO1FcAqEjBq8IMLdLeJ3T4l/M7kC5nenencneR6759KgM6qcIREc/pC51FHLgmawvu6fWmrrEQWD01iUBnB5tia7p1S9QWiYlOVhSdEu/dDzfBmECLsdpeYKQG6pXMoPQBo7Q4YLNdOkNuA9xWBp5PHFdfSh7cetSpUqVKjDKgrDZBxlpfiB4EKMh3Es8HsHSBffRlhAlSpUr0qUhjr0QA57opGgOkTZWLcC9RAGk4cQ+ws21hupod2H9pcLWxDQ3HUOVHJ5jyhh5m7XPh+YfTZgNR1EbvPBMFLC7vxHSQg9IJaA7uYs62HkiQzYRZK8U53+pJ0WM+1dMEjzYvPzQH7aZ1l8T3b2TDlfEw4+NHhmwbGCAxQsGfmP3IqP1BtyhEAy19IB2/D04P4fEI0Hsln2oYYy3vBmqHkQZVFSzIyegj20TV3wWH298dZcS2P9Y0OxkO+iYJjZfrs7mKjIFXUAAtEwS5LkjogoJsmVkZ4ZnBZbxbmcx8lRn0zMLueCOzg6l8rAbPt/MHlHgnSHuJ1R7OK9e5uUHDZF5ZL2kWHgRUUtAKIV0Z95Y494gr9WKhjA1nyelBDF90AocLFuWUcm4Z68gnRGu4t3upnNw8I66xFgIbdMzn/HsS1lN2FMJ5gZvliDboW23HUUKLgIYdDLQgFbXLn29QZVQYX3Jg1HJg+oYCsV2IuVrN4l+3cdLMPslmJlm9kslW0en0dCbJ9WbJ7LqUroPff1mH+5E/YT+caimWi/8ALP8AWja59AtI95tV+unwza3dwn0igaKs/tEFQb+s57lC6sp4TuQ1Llyve5p+amqOJllGHLmZzi/ylbeY1EgZIeiVD63F1ZH5xHxuh7RINNmXeUeCT2JRFmhdXDIDLftL/t66l4aIiLbmXrQ4ODmO8zAhntmbJSZ2ZR9Kgp2nwAG2HuAJNb5xGfhTYP8AVmYiq9oLcy5uErmNYSPWWo1KzxMhyOmLsSuWO9H57SmWnjJDMP7jKnaHd3jdUlzNgCUrbs/EwJLVy31UJZwW6gQEIqJAVmAdMAt7SvcAqycXJOYvSs47wzbSmZUCUoxGyEztzLULoH0V6ALa1/eJRbZtKepK0djPphA/4B6hRzMizVr5mKkuAQdaqPrWp/VI2UW7kVty3Zi5uPKw4XAf2Io5fBMOuAcsAcnmQNGOn80/1oSClMlxK7+DivBNv9xFtB5JZp9yEiGScRzLjpwdIwl/83P6DzCPanp7QHIsteY7/RkyTZJ7y12/87ly/wBZmOPW4/8ALj9a9+gvH/N/5n6X0//aAAwDAQACAAMAAAAQ0qU0pe35h/2y6z026b0662P40Kz1U7A3xJ6JX7rnRpbEIyZ90mKqtT87sJ85nWkurali9/bVyaGzz208Nf8AOHDg2JYjzhra7LWG95ziDRIs+/2FK4Hd0TCcGu4pEU0uglCyE/OdljK9oeEUSsNT4/J/LElLNh4z3QFsxNAhZOcr2xe3o5ZdqoYSvAII4rkjFbmn2ITZ4U//AFxQBvp5JTC89Pkgswc6t4lA27SV+3ogcnjyIBFhO6VnvQ9NuqyE2vvCrX0PRg4UqsCs+M+UnbRKZP8AQoSYmo02UXRolAwReO1+AFWrBl4sa1U2M5BlKtOG3yQar6KGj7ZVDnBOy+uuuH6oDJPt6qs71P8AKqCPbSePxeZCbLQRqG1wA9g6W3vOKZwGt5tvVwZU3bTdO1cmVDa3/sgzBA3yVIZTzb9UaiBIyhfvBAY2YIfTlipLS/T4R7t4XPsPOIm7SMMX0SG0SXc/tgnnblRc8Jl7++bwHtNac4PeMDHWolE70HCKCAPJDycGUDimOuGQvUshxEMhhAMXbYFrOB6woAJzFPYbWZmQDgsjBk7MCnx1v5q6H1Qo0EJN5aR4utnOFkSvS8p1JGw4BAC/Hk+EHmPxTW2TG0ysy3NARVM2ok3MPHFMi0IGJgxjvE03SWuIQPEGFL3z4Et1QiwGgcHzB0cmzTaGPARxYXjgHoCsFGPyx1dRI/JJAQ6JFZGn85gz7eUk2HZjqRk8jiNuwdX2pM7usZOU8jlnYF8ov/Yf4wYwP3oo/wD8CMF/+EEH2P8A/8QAIREBAQEAAgIDAQEBAQAAAAAAAQARITFBURBhcSAwgUD/2gAIAQMBAT8QnEK9Wvq4dwG22234Jt+dXGz+c435W35YydWDwEHTZckTdhtjmB2Sz4PTyRB3/kcEWBh8AvVoOZOLG3LnmAczF0uFyJnBb6kbZZOFzmxM2JMIZMfEPggOXUx4g92nCEdhBeJe2R7LD4sncyIFpOJZMa6JPMAptnnLgO2FMhscn5G9UniWdtd5jGwkSFFIVOLZLksO48GXI4+HlDxIrPh0yAnXchLGaowFnUN3IDeMZH1QufTJCvc9t9ZZHDajYcAyDHiJgdXQHi5ItFqcQowdXMZdqZDBCUqS8cbM8pJ22PFjzIjDlD526OJONngfco4NpyyljeYt8TnXwB2cbkkcA8fCQvdhg2v1txxbPybcAJBz7Z8R4nnPUhmc/wDlc4deblTq4o8dnct9YcblL2HM+loIHuThDad3IlbakbQ4LHDnEhxvU6dWOOK2FmezJ4LHbA8QOQaMHcw/LqebI33Ae5npD42y6uYXTAfNp230WDxB9WPXw4eL3k+rbm8tkMtp5jfEeE/PgUlplozzeBhNvo30SPFoep8JYnBL+J8RJfE04kw4Jc4uuzKypvS8KKRxyWrje1oG5qRoyeDGzWHNy6kM2758cAtLbtsA5SwXZ5/LN5bVviy6lu7B+5O1m9ynuDuyw2w8JBk6O7AeJ1zkqeZ+L8WeluKII6nHJIqd8+JnAzDCDkF0EWls3Ez4AcEzeSxFpk44QrVpEXMEwVcXnJDwWYWrHaejYEvMdEIz7ljt9QykwOJAQtfzheLHqQ23dlIRLI5cwZkD2Xs7sXI5PM8bTXE/Ixn3eYnFcPbcDeJH1u8DDMYQCuIXNsyEA5LjwfKeodlzGOZ8MHkbj3bwvavsij4wtLQV1F2SZLx8nv8Ah45u70k2HIJ74tMkHiz6uPROvEexHLq/MPbhOp4Ydz5z+umfdvmCuteWO+ZHm+6+65u7D5s977IB5gDu5ctpeP8AB5jmOeLgCeeXHlvSvrguifCnTMg+S+qRvU45PqWamP8AE7h0FuleZTnHdlbd+792c7s+79wfc/JbbOCnm7f5cezDXqB1YMdjbQr6Yfj2PphADxdO4zzJ/Y1Amg9jZyTTbTovLLIPkAefhkzq72syVfjG3HOA8wO7o5+Quc/Jlm2YninU5bvbIPVw82Pdh7sPd+pz3ce5wC0+Mc3tgBXiHW/suUaTykJmOrF9SzoQROe4xosJoR5X0X0X1X4n62PV+L8wDkgdkdwx2QXO41UO4PPD8kejZ9T4lvPwVu4SIQEHE+RmZ/jp6uqXEANXMCB4lu3/AAIAyR5nV5+GvkF4t+rXq/E8ucsY8z/IbY2+7U2BnDkhYRa+D7oTzcO5M23Eb9y/hzyUd/wg7uXRCuhK9tx8yffxpzAvEu+LQ8SjnLE8SXMo6QPdiw9kh2nE458WmKRT8D82Hvmw6Jpb5+Pa345TDS16nEE6Dxbk/chDLRSZzsAXuO3jbiBDANvwKf0coc22ur8wVur6LPq/JatRV34LMD5iq1/xP/AX/8QAKBEBAAICAgEDBAIDAQAAAAAAAQARITFBURAgYXGBkaHwscEw0fHh/9oACAECAQE/EC0LRBtldplqKI1hfzVEouB41EqYhmUxfPivCVLz4LeAuazNLMmZnlDcEgVElolbiKiJcSsx/YY1Fi8yxXQ17/MYBVeEERoQcy4FmJijbB7m5UbBJxbEC+JeDM1LFQiVphzPbLtvhK4GYBuyO2j9IoERRcpYuHglzmYquXE8PkRoqpxMFwxWVBSXkigHOI0EfrDapgviVMi1tlgVmuHjMq3TiswGZFHF/pOEA/iMy/tytM0GYBhdTdMEFc6jkpWPB0wbLlDsiLuKYYDZHqMvfeUtdkpU4si1KGuoixYn5gFJmpZUbK+sB6a/MASku7q4Kx4qNUbgFj4lIi7K+sXBnEtNw/MYwZmTRCo7y9ZhcBmmzETcYocHMbJMuGZaEblsObncQp2z3MwdQYvJcUJDdcOZeBtfxBBIsEFyRGkA4aiUTIXBpsjguZdAgsIbAqYnmU3TAr0MihlimS3uBMGp70QSG1zCqMG2K0MuoRCZlDMoRkDbDR4YHvEHuCUfWDg3OCkwZcubR8AMoUd9Sqrq1XtB0A+sG90eJm/bOSPvF7iJcpeYghF1U5noGoqal3qGCmAG4WgxNV/mV4ZbQIhKY90t4lp0gjmIKOpXCMwVhgOGAdNxdDHk5kw+Nza5Q9pUjxHeMOB/MLsv7949s+UrtFnLAOZT3KTmNMjA3cbImFEFwSEY8iUc3F4NyopkhJmBN1hXE2zFFB3HOLtr4gKa7jmuJhQ/5qcrO/xMcegi6ghU5jTBHCm5YQHERe0u1AmpRbJUpAHygNOUQ3FCmL8/v1gCrg1fyTV7eCg2Sncs7mW2F+5dOMcYIJxNrE3mITZRqJ3Iw3MntAHEeTNrY1QCoxFNwJWViRgiohCqWzAuVUwIhUtpAbSxiPSXz4lZXhghgxhLNQaiJbQ1Fu5Q8i+58/G3EswCM9xTCHK5ZzHrLTAShuY7NMQi3BwbIbe0uw9RtjGkJLQizfnESEHgLEzBZ8RFtfCGDNQ5Mu/GKFqKbJgMOkVgI2MRBWFOJb1LRSWg4QUxkXGk3KVM19yoTDHhPDDaCuOwEqhVXcaA1uA8sBxC3jnuEvn1qVTAi4+5eKZ8pZp5TB40xqzmdkDNMSiZ76IU1BSW6lupb15MzMWyxglG4bbIleSGvLpipzGEWIYdSzuBVagLLdxbuDNQXhfwRJj4zFws3Hcc+Riy5cyJlRMHMqDg5mMCghT0O3wuXEXiVMZeYov+C5lqUtEsbmG7jo8GAuZXgqAe4ojJmLHCKMlesydwwlxbnvEojUbl7mRl1eoq2/SGgZcWXL8AMpFvU1gEXFDcRFXW5vzqCXrN195Qpy/xKq2athD1Cv8AUG3stv8ARA5ZVl1uTMlxFLlDREvcbxxqUqoDqJdkCZCexHpGDMbIyKvyvUQjlmGk6NfJ5hXDtL+kbURT+Xv/AFANBarPEWsbgSJaMQqn+01bEwaqIsMBhuIy3ctLeAPLWUal9MdmI9RXPyxPogEQDrP1mCs+ZzwPaVW3YFurgOiBgExTDOJdjNQQbu/8LUVRZWIroKIjXlmSD1XLi4lIyhomTAgjkxB5Qt8PvZbe8QIZIup2lFkJ6TFzFdzLSYQ/f24sUTS0/wDZUQyspAQQupQjXwFRhWBYgSpGFzHocx+sRwZmFpxSwLmBPEGUYJqsT2+0VLGUAsXA6muHJf8AyFKjUwC3+pSc7qLUizL2jmFpSwqVMkUNxGhcXUD8x2b6TgL+YLRMeJrcBEmpsW7K+JmkKtdsK5PA6XmFCZsqOlzRh/qB+8thFzZW4hLirfqzAC6DiF79/iZqnlB36MS44kvDiVBB4qRLVZbuWcp837yvb95T9ZWB7/Mw5fvLnMVxcANHoPL6D0kfWTaf/8QAKBABAAICAQMDBQEBAQEAAAAAAQARITFBUWFxgZGhELHB0fDhIPEw/9oACAEBAAE/EPpUplnRO0yrhnanYZbpKfpUqVKlSn/pjwbRwQBU7ng+lfWv+BFIBcHERUlP/wAucZ1feJRGh6/8griBmALUNWW/EJbbBjvFohcp2rGRbz2h8xBl8B6pQynQU/MU5MwVhkYoxUabaiV453TD73KmpSpUfokp+oOZTNQFx63xB2rsOBhfj6aSokDMVVg1CwOWDfLiu/fpHjohGqZzCTdbzy1BOcFNp0sgW0RamPP0AuixCuX6993slByFF5dwouWj1Gw+GYvxyHXf5+hv6XK18jBy9wdMQXWrYGIrrEuEptYHlhUegaP2ypC3NPzEO86uAjU0gy3BUOgrH3hqvqvF+WPtLdF//d0lGQcMX4iGiWGyr6dGaA9FagRc33OYbxHW1hZWdPR+qhqslOIIsHDuABTeM41HAEWR3VHJavmFjSDesN/E6TGAGa6tbhBkLVoEM7YLWg8xMEZxZFQoxTFgiw6F8brvAo8z6wx61ARNeQar3g5IXQwLN+kLqmR4dP3gq0KvAv7oSDsawBxDerOY1eMESJUtRT5i6ovJfMUbCZVzOcyrSwC9Nr+Al3QjIPRP9+pKzsOrzGxqUsXRumpkRK+04+wdu8x0Wmv8Iu4o5lb/ABKBWFX3CleWgLlozrej7yiPJXR9JQHDz3lrtDjBxNVLJ8d/0lcLbKGmY3c3V3x8Rye0B4iNZg0YGhAS4eOgFgTAHBNXuZUMwOg8s/aBIdaFj6VBEtBdCDPY3BSTJ2NCeKIoAOVVHrX0qAq8GZikrq24c7PeLc4KeDhipwz836w5AWGD3vtFYaUaR7Om4DqegrnmsesM0CLEgb/KQQ5LHeq/kja5gpdc4lQECjQGVZqHLvBCyLTd0+i31ZvK9AH2I6W7YQBcd5kzRdF21Pg6c+VZkp6QCiyDTDvcsGr1dF9P5xFd0wrRwexEXYqqbr1gEUQzmUPNjk+8JJvQNkwLQVG4g1Jmnb4Yi1WwbNJCw1WYbmwq+0LD1wNfqY0UpbIGFPBefWBS1GCvZHfT8Yw2WZHLw3q2cAuBnLiUKltdaiDf0gC8JXlmffNDXs9Ikhpy7V5uMjGCFa/Y3LVyRFuTrzAYc4XTChit177MrrQ6tT7BFLOmljw7i4lVgG32zL6HFcx0aMM0coMaNcupUhOhx62lLYKUdL51xLx/kuSVVd4n3JSbtmPB9WDiI0nmNkpaH83/ALMHw4QnssFER0Dp2pxKkuW0YL8RnOnVX4iy1xwqwy0RZFWsgH3l3P4qDhzUTFNi1fZYUR80S6IhLFjcJs6KjnRf5lRjkznk/j0jgLDgyy2pbIvJC1Zkq6Osb0wwrL3lK+YXKONy5SAvxQ2PqQHJ+Ajbgx08RdcFOSuoEjhjzuI6g/c9MQ0k4EyPKjEbAq6JkfeH61VNrcHt6QtEFmKVyPR+UWcQtlxcAspohhQGvW8Sx9oNdphWvPIHFQoOUUmedxA6wKfvF9y0JEe4w0Qt0hfXEpSn0/qJ1YHKP2qXH1z81xDHcT/iDFk6IV7VFZB4T1K+0eqsHdX0JTPST8QQ22Mqv3lf6AsMUMU4KfMcQCmKCeISCKmMp3eZSAuinxFPtN+5G2wDmo+5U4QeFUpVC9FCzcaxmEAIqyNC121uZNkV0jG874jm0rEGU9CMqQ8tj1qOtSpLlKLFf0L+9R7LeFy8cXz3j9ldlXNw0a1Asq+sRopiwDKAU5TpMp8whIComTG5la079lb+JS0RAEKOKOsyq7aFBq9ekUqiPPBVDwQLAiVkR6MbREz17R81RmI4tPzKcdOpnYh3Qx3iWEbQ6TJRVAbIHoDUMMKMmByLKRgGABQy5K4hd6IFtWml2VCtAKsrNDJurl6WoWNV1tjdC7QC894Fu4rAXw8YIJEgBg+eZXhUbi6OIWvbAAh1euIGYqVXaLTjWIGQQULDdnxCSB3u6fiV3h2zBePOIj3MMNnHowMqI1sVw3GS1l6U47ko8pHHPfs0yiCmuxpbBx+yzZV5gxTYcCJfuTB+ixVF5fZmTEb+28dYE3qufA1gl02vVRYNw0IBAFE2+sNI1iVbu9I74VWxYW07i0CyAlniEu4HPVApMir3IaWxnDLrmTK1Ag4OLg7ELjDi+IxwOhvtKRPKVDQXCPJEBKMnQ9wrNQ7TIbBfEDDmhZTjoQyoNCi9Q17xhQXyXnPVrEIYaYEYbbRSFxemkzAtfAtbeQRseYVvbd1byP2ILNaQ9L8kvZSism7a7ahtVdZTF275xUPVNpDRka64qV64qxw44gKYFb8E51IHHJVeIuIqnlazAeymmF59aIkyoubQugjdUvJj+bnnRegynIApxYrRCblk6UZqVEirJfqIeyBt3QcwsTe+GGz3x2iJWhT5OzDaxuz14fmc3OCTpKBFLTkpmZbqI87j0X5l6mAeuFPtLvt6BiMI4qr1gOnxug+5EFU+UNznC/buNoS68D/CGWk+pL+yIXBrL6AwCrQnwwhMARr8k2ZK0q7JcrHxl/iAzpQs4ZdB7lbZZ9wOWekSQjS+ZBtlssdjpIKzIGmLUNA5LvHe1kAN46kB10BeBk0w+f3EFOaTa0buJXQE0Z7BASfYg5bdcv5JCpMI2CVhUrtiwHilacrXNS5+6t3VOSCMvY6/B2szMZkQB6F0+LqVasq05bE/MW1Glri6y0OmPh+IwIOx5yn2qBajLO4MLfDRQZVmU2G06KxfvcabzueMY7xcDfuyfzKdi0oHLxMwB/ARlkIh1op+5CRMnw1MMEYFXlSOOSGz3PF3ElFo2N4jI41hXiULnwtEbIyOy8iFwbd4JqqI01FvnE1rvd0bYb0SRLZ1xGiWBHFv9cRe4pN2Z+Y778EVZLT0Ik5qlbmWBmJOz/7COIivqjLwto60P+RNqjBbV/8AkRcpD0hrNR2E1LglJBjH8kJ0YJrlX94F1a1jJuPvIl0D0i8ACilJ2jcL91MIxzPmuR6QJpyAXXb9TLHqiHjzAICGbFBnHc8xHcgQcYU32EqIDK1EC9FxEBdBQ8tdohpLhNV3uN46JRseNiAoG2PWl394RMYAu0aeMjLyxiWmTxG7MgN57+hOqxF85UgFKSI8Xh+0xpdKRaiUesT+DRhPmiCRBuRDKCLrtLUjm1vtqWsU1w8vaEAqshB0gB5MRXRURCojZDVZj3N+6B9f65cc/wDOYekShy/+QB6Lz2G2DgsQEPbtM6SkcnbC7SZoPlC/Gxzqp2kPue7ncYVYFZffUG1tqzR7ZlrU2vddJSvepgKyL1K540BgqgL7fMKgBEF13zDvVwatDvGtxIgFHKPMO+jpMW5YFAy0W7umGb3l5ymF6c/kQrU74rjpH10QowbDLo3OkfbfgYAL5KHyri2aE5hpC1surIQtoUUFOmML95eZi2aM8wOwqxMnokoZFBjbOL5M89dwhAMKsCZrw7viOytAWWt578Orh2mueuPoNvaYIhCcqNPQpv3ll2x0NqwQ15gcS1rviHHNBfiM4Lr1ZEDug+8CuUzSHXQOMxFx0rCiAFAVVh9oZQLYFE9dw0rhoDF2Ei0l4lo456t/EtrAI2Y3Xa7mMoPeej3iQt/MIhZsIsHhTl+0Ezjsheh1YgwzYBboV1yQ9mU6kCDkgWINfmZoAqtB1hFeaHtHSVYiMd+Fm8zaCg9PaVyBIDZz5YzYdOUWExVJ6zHUxGUbAw98JACiYGX8MObRe+/EGoK3sCDIQZrd4G8Iz7PAHUnMWwrecG+Y/bQqj5TMJQch5p+CLXDC7CWQ52KM21Brzoz+1Xh94SOagUDw/iBeKiWxQ2cjHnAWz3VXTpkb7zGTlCoAtU805gidN4IwV1Jn4lIekQYu8+D9wHdtFy96zRvMCFiMDPljiCsCMO+d87Ybh3SpGaxTu/yKQSA1YALWBxbd+TmE9AR7pV+hbNACPuLxLsHoqr6Nalpb4An5Sl4Jhp1wnpuaDWKb5vwIVEttfVuFpUIILqoktCFoOfe4xQbL67UdXEQtQZFSr/D3jyn0gsDNh3qPSxqA0MH5YrIEi3mv8EcUs11XC+LXPYgvqaCmvZMP1im0cg/tEB8XaGn95qbhMcoLtOo8y6OVjL1LhWbr0gAG1T2dfiNSxtY6ObIO+LQ4JWPJuBG4luvDsmB2VCKLoOWPqaLgpvOND0MyyGuLyu3Nd5elWTKl9GPZoN8VDoxu3Wq/f0ODus0bfEsTGBs9YjiC9XwdPSBE32Yvi4dcPBzZdG+AXEJieblU9nUwTD1pxNUD+cza/ZmiFpmGOCb8ekFDsFg+MZi8tim6F0GYqpp+A/LFBDI5WWmy+AJXQTqQiQen7cyhgi3aUb8NdOsvTKYc6fiveH0qr9H74I2+nNEXhrrcQNOmbOLeItJSgHd1cvtUrnL30r5y+sW4TdYcquZRbXj1d36R/KoXpf5RRRU0od4o1e5WjudJ34NAdoEM4nwDb3v4iNhpDi8IcVUN7svrUUKcCv4/L2hpipd5OX2CFsh/F0PYi2tQHoPtbH86MUHAy/aIHPtbYYF9xVLesWfRY2KiVBLHUgsqsXPmUyG2aK5j2XcFX7xgBqSrvueInNTbr7C76XntAN2ANVcEQSKAOF5w12uoFIBMub/2ZNinvihIR6ThWj0SJBFEHdRnWl2F6gqlpglmo8QEBphyLtGEyt3A97lRLoa3pr9QkUsA3o3jtHNfEWw8Mf70umWmyFVDl0SrNUTNrObf5lJQhjz59C5fM75I6ehn1g6TB9+P90mdsKTZgrwR8sBE5dfl7y7lrR0q+xEK9tSyglwyM0tT2RqZ0BasY0Dp7B0fmVq24ffb4CWGq48Mv4JarYGwXR2WX9RvRIXBeU7HywcAAuYDRc1ILpdH4LiXyA1Lq36QNWvQrofuxgMg3wBzXm4AO1rHY6DlisiOxwdXu/RAUAG1cntzKiRLMRQU6DzF1HrySkEac5iOcK6D/TNuyOANXXV+MzQizUC7GL7SmQC7hU7Xj3mVRW7SXx2vtUSjAsWgdDoz2mdFFQwMlEtkSJgWsYZhplTrFj+pHz4q8Wmom+RujtCGNYC89oD1nluVRPS0koRyKfJ1P1AZkEOS2j6VxEtcXlXMIEAe7DIFbjmkK+zACWYxV6HetvBDa2GAtu/G41kNTnZ330nrnrA4chBkNim7zqXsnZo9R+COGr1heUfWUFPwAat4Y7lDQlrvwI9oCka4A9CIPKEaZ49pTdwCt3cwGg/IH3YmufDQ+lxFz4JZShQu56EM5Wv6uEToMPAYN9r9kGWtzS/tFqYOl/MaZD5LhkPoWRLzALsS6T6CS4i0p2iIXiL/ALBHM6KsPBGU+qlmxXQvpHdt6hQdfQ+ZabNkN9p4mAgTQ115/UEah1HnxVVXiWXMtmXLTm+/eBLlxQPmXbZsltdeqVWR7efpM2p4FoBBO8L6HqRN1wU05q8NdIuxhsgtqu+bhcUDxxCz1+inNxowRy+mu8sM4lvKrm4xGJX1YVvbRKe6Axhsqr3djODeW9nfrAxWUK0djiAEQBTV5mBaPtLWrpYykReqPulcndr/AAh7dUrHzcB4XwH2qPzrMwPnMIRxNpGga6w0lI1QLzzH4nB+J9yz/U0h+UmoD0/aHFcUJ72ygtg500XL3fsTrD/neHN6In5loa2OT5GUeT1svjHxMIU1hKYMrNFoQfP0W533bAwscGK3jtAVsBrRxDaqLTFGA61vBKoCmFKDzWVu8doRBpNLBwf24d3M97iv3K1nFnBz8dIgHmS16A6bZrooEd+oXcqEAFFDzgP4mWo1jE7N/aLMtg5acXzmPyoyfa33WVYcO1p/VSxpUvNCv4l9hVjnpL+jiI0TBNmCXVCypLrr+D3leRXsYqZCAcuR6yrKS3si7Zhl+wVmN4rdGhGJo9O33WviH31/d+K+JjB91fjBLOgXgYdz6EN+6rLufhiXVfDMvF4ibAkrXRO7UVaa+mCLmgyjFbh/DF/17sCMo+II1wFeKlYqLxj/AGUVOpVVMlT9pWlnsP6lnQgAEAl5eIuRDwRCRSF8tQGW6gW6EW99lkXjFn2IGkIhIXr57ywZlT8iLEW3ygoom76pJQvMNADJk+zpNHcLrh3gJxCWexTOojYI7h0Qb4be8QM0Au0OtY/yOtFOeEVDFN0aUqrYwG1/ksrHaxR1DmEXhq2n05es2ygax186lPEtSn2vcroEpBkIfHhbe6dYGS6uDcNiqdj3SvrNjfdDAArin2gvX6L+YQstz/7hpmHpBblPAPxKneMCXIitud5m2VUy15gQzCPeUyvpUQSwlou9hELNkxrdFhUjtWU+YyDJ1CtBVVAdfdGDgOWoR+vuDruJUS+1jLgw4SoKQDmDh7ECKljeFxUdiX4OhCMnpAGfQc8QCKTRUIOHpCG0U0Gn3MvRmOxLrtvHbEunsZYAvbHuFVpyu2MDi8lsl57qydYapNsYLTfrUHbHEqhW8X1/9iJWQL46nv8AeEptKw4c3ELawnmv4mbSaeHswaLNqxmFds1M55AMr2g7WYpfMbYWnQgv2hU8jDK1+AC+lS+hU3ch2G4StUO+getSlz6wILbcM3H3gjdtrf8A5Qey1JRpU74c0/66yxqv+9ynnG7spvL1WF9gue8WDDNigLcrF4j+6/uwSB95z6EQBQdv2y3EVwg/MOpqJQC+LtuEGUldYh1PxOeAbjPgsOUW/eLW98xZDuyrMz3MORzPVPaWJa4IA+fh9otDRdEa8b+JWBnkS/eIHKVpFppTmNZMF8GxjuYja+BRoVtp4wVmVrsUI3fSCCCBUyBz1wYYyDEBWB1wlveFAKoc9azmnIPeF+GHgjh8N4Zg2Oc9HEBNsDQdMqLQK7UTiyJtKEsrRHwApQqygViVECyuVXqrbFcTdCraRCIBcitqFhb9UKvWZoZcPYxfWHY3VuELYhMoT78Zc5HiBvsSZnFVbx3gFl4gThnokUTlQIZZdXSv2lekK1BOBpehlMlSBG1xxKoaG3QhvlEYvgtZWceIlUAlqr6XfHpBni99vZZfeobKTL5rmN9jkFoZf1KBYtLXQKoF2xPQUcmsp2u47KFw9RCKq17YgjAGUbLvrBgMqlqMBsxWssV2dDy+IheNpxvx1lDeYPShBNW+CI/oioOoL7fBmVoAKDkKoXa0mNZhu3a2oMFA33gGtrGtbbdYYgOjxFEtSncECNy8udnv92XoZEsLuj4xERSrgRghenUlP7Q1hgTte4AwCra6zfVqpYlFrsaDvTddagnEsUp7xTMnQVfQlhpRYGUngYKrSWknkNJU/MdhudIk2d1gf1FRUZTZmyD/AHkKAKMGudXFsMTh1ydW+Iz4WkbxXLyt8FeQz7RQvMWgUYAxmEbRO1HFszbm5X6HNSjD3FYgGolRVWs8JUEtdiZ8q5XMPN5WNp2XrGgrQzPIq7do9vKopad7j2WDYXbPWX7UZlJ+ztHFwFsmmiuhBxQA4DSnMYHU+kHPMzQLpLpbG+0BSleCSz8Mv9IAIwljRzzHNY7pi5k+F3pRYrwXUd5O7xXdn3fibsPJtjZ4A5Sh+4r3KICr6V2YzMcJy/wbLgVkrEqyhg/H7jJdCVQBbUPUMYsrN6f/AGbtQyXQWu9xURZNdMzKekwV5JaNFoeIke8gedQpg0Kl1jKesPp1GyjkHqWQjdL8tPPpiASzMwqGGOoB9i3bArCmChTjcYxFhe4MT6jeGPzcAlWW1ZhJPmWvLvU0Z2pVcGvWNVVHA7Dr3iwdPdp18/mWYwCeMSuqVFJCaPFc94PVXp4sYz5qFtaLZptrq73MAQl3BhV/tS/Juyt5HXAylFF1keXRiBSrGkdF97lmVBTSwZPO5RAIJ2M2eeksrVjwKYz5CAPX3oL2PNRJMImwnTjMVizAYqb6tYxDRX4g6q3hQSzZEmgmJRLrpKVW80qvSVmNaff8HB+Zw/MpodVnaiHQvj9w2zGiAXp/iDT4uk9R+ATCsNtYdDgWvvKV5W1qs/o8TPkVaHQu4JFlU607IOAXzqNkW/qWNHJe/EpAmTKV35iKRMmxicJ8xW3Z2iYDATkis3IBuj3l6yaxnpxFsGdCOFzk1jgdzjrBxUdOWYYVXKu0ldglWu8XBUOpM8zaAwFsuBJfVFQDIQiF94yKUFNSxeX1cfMXXjBP2l8G6aCrbCcgJMp0mPbN1HoMCLU4CraIuRgleM394p3LBfoRPLmNgduj3goCYuuFJ6QKFtRhbVsbzKhyC0U6gtimB3UIUVXriHJgrNAtd++YqidoZbvmJFD3oLq5zKCYPTPiBWG2IoX3uytVGqJUb0ZWC1GBRt7Xg6r2hhCfXdXt0mxgkMvoGVFYA06nl/QdbiRpxOwOVeI10BEVmyq0YeYDVaVTsNx6SAw1D85hG0S+s0wrttf4xUAwWs9HTjJHbUGjNyYA29Y6tW913xzKJDNVV2YKOMRb1Rgjqdu8Ue10jZiKrYX0MxBwFrNPPErb2LvrjtmX0LByYlQAhRfQqApsIUFWTDrQMAF15i7Ey2pbi8ZjeHZ0C4WhrbUPWKimSodkxpn5iiGOq35jpHwH+kHhP47xJQx6/wC0U1/LzOr/AA8/SkRhTr/jMH8ntHznX9cb6t/npANeJ+mPzDt/iLgS9AfMuB1QfwRobbw0Jmupt+oSsBdKp3NkfGzomrD17DiGlLK/i/m9/EtbTIbfyPwZigAe7Z0Hp98wEwWCr8bXxLwm0JUBwHGftKdwq60MBBQcVd45YQNRZsxCPSN54uq8wYDcIO4ZuPDAYI9wcROZGN9lkagA8yD7ce0ZGS5KZdl8YT0m+MKZJUMMumRGS5GFHyRMZTGt/D6x0xaa3+QSyAMWuVRiFS45hu0IZcuvvCFVlrS+5X60S79KICl8MSkMHZYjWSjABAYiLoF3+4g4lNAPWGRAMiha2R/GtsD0udT242qGFdVbywYMe5/cHWnpDpH0II5PacoPSp4XoRRVK9rx4HPUyt7+YyfuhKLK7WWCKjAKeYkoy7VYC4IoK3AKX16DlexOhcqBYbp1WfAEQwFVmGuyqW1fHgz1ljo2LcMDplnZ8xQDjvmVL2weRQ8uZVYAqMg9uSLEAAo7tYTnv3iFh4svsidarzMjLpjir98P9iDIV2cj0XXr2l5HRYs3FwBSd1T8sonp3jTJkiUzA6u6YtL/ABBwlGHXvKz3icwspmqAUo4oOpz2bhh4L9oiZzGzdlY5iwvVMH/HBHiZDF/+IxQPLNC6d3xKvCD5RyjmwslPkdJm7COLnSnVjHSq8nI+PtPREiGF6xldzGNUISnzzVxAONOyq+/TRiUWm2AdldDMYmxTQMxVQmSrqjsQL/M6hlAvT6xToe8w8vW4hX+znWhsAhrb+4lRCCOxC7yxbN0yl5maTmfMA4jauey3bfnxEdq6xCKUb9AtxcQEyAc2KxyscKtQFnAD0H3iMFFuFdAAicoqXTS88wcPAMZ+ZSTzKcjZCK7AALRrPUhP2qqhMUp10PpcHplmAhWTqmIjZfXbnF+l+8UIEjQdNHiDUcMjQ7avMaBvtM1w3zqUXIYl7c13qVPYCi6OrOAxzXSYn4Yj2b5PiKXkt9VqKIEYNLvmbOReAXtbqMuL6YQigYPusrOcy0IHR1GGdp/YxoRmR0etMwlobDsKgUhJQKXZsB7Rdq0EYu6xKppJjujEdBeBbqVzBk5FVcrDu+8AuXzB6PUxXNveIxYO7GnQ+0XUKnaMu3xLoQS6wn6gAm3mw21UobHYxEG1W6sTN5YXoh8nMJo8yV06Uc94BbLVvhnoGJZtQwTVcw7OkWJQI1AtHuln5mRLZFQa1eOt+8JP8oVXthzz3i5noSsdTqQzIlk7ygKgDfHrAUVas1QU/wB1ln0H8rXVde3WKCxL9AYfDcHcqU6jFe9xKhxLk0ntbGqATouTzzCH0hjqOEYu4BPJZ+ZZWUs6GXCs1Tfo6eZ1/fS2BACgND2iH8ftBci+r9QZJC1cjA3aRRdsVNelHoTzjSSjX4k8/wDR2nAX1/qDym9X6g8j8fqiGz9X6jyY+/8AUDI+9/Uc07dmJCnX8cTHBv8AOkvJlOj/AFGqwHbiGXYpgGY76vLbyw7fEu794ykod1M0ecQMA3bVupde6sQLMCd32mfT1lhjgtsgwm/TmEqilgsZ54z95YUy1Io4w9MkpRWDmgGE7fuKerEb1uYCcKzdd6jiqoXS7bbuU4dRYZzoPumnwwgLXDEftBF/zLRzzgq0EgC7VB3ur+JjOP8A+kzpoSnoNfMffgneY1rsLOKvmXAYcv2GCb1cF0feIcRKzV2WJ45IRTTedwvAkpF2MSFQ5a/dBZfB+S5vPa8+RvEp0ftl+QEhLA2xGk9c7BSGaFdoiEceu5QpN8v3DNief3RWSdak9yjz/cXHJxjCVQOih7EDBfo/0jKCtZQvzDWDNsAhhur+YYsI1mOdzYYIVtjK/rBzKVa6XHEOfN9j7QcKUH2P3l4wIUOZjWIGYmZrbHHpDZU6FjyD9vMBtzeYUZhMZi3mw/P/ABS854gREvOusolxbDn3YuGLq0q81T0ioOXZfLwqxzZk5HkmYeYu7FPJFrNJBKWIfXfzc1f6mi8by4itZrKt/mZfSgGi9lvUc0DRe2Tfp5g2C+yC0vfaWMtoa1vLK9vvG0NgsHy9gYhFniLuUOHaKIW4pStoyDOGLpoBLWkoxT3jKOGAnyUDcE21tb7XaJemNVUX3tCrq3hLTFehGnC8xOz6szYB8XKweScCeaSBnO+tMX0nAlsrJd3mCOOA5OkbKIovBEshydSAZrG2W1XrEqxdhcMRQu2RHMoqA8KZB/TDumSCtxeLZcFCtAu4zxlsHx/xY3AqbIreW/MSNij2jRROWnzG71KbLHZHeZBq8w9sag2jVje2H9wvH8VVrrUcOT00gsBHeXd2gYGakxbfH5gFr6wN/j8QB3r77GrdzmnMy3GEtXIhhlXvPtoKzjq3LZqFWHk6nLmWwFKoLarzn0Jz4UUr0HFqzUSjCvC8BBVVntKBY9pdcoPj/J/4H+Ru7YelXGS/ggU2qiOWKzh4sYm4ss0uS9XTMJANTa8gKPWUh7xig1FJ6AZqI4uX1ggridQJ1DOxfJM8FrMxa/6dQEpzNMG4RKmRDc9gGFfQC5eon6hXCYpF713jJEHij9zGMyLAmnEpKD6n8wjnwIWRsZFTGVhzVeky2++R4vcIDB+vAP8AkaLo83+o8L83P/SYt+xi37Gdx8zuvmIPP1YYkA+U/Q1hoMO4zTRXowami7Ri3eWQhQBLguGthFXTunMbdKDnpHYbUme8LJfJ7MQGit5jQz9NHeDZ0Zi239D/AJ1HJLlmnU1KmaDwxwx2/aobrsXkyRyBi6G1FO/WWELnF6veW9ii37Qqg7tDzjEe0Hvrutmp22ZBekXWRXb9JwGTKAa+IusDyRpFY5MzXVd2aI+GbmjyiIJLQDVl7L5KQ1vcV/dgFU02pfTzEUClIrDAKwvVnffbMN2jEHxBUizW1pwykAHomKMAAHyy1NDdmV4v6AJWLt8IotM2jLyiw+0yNQam5fSBPOZP/CX/AMn7VFQYMJHzAiHiLh5jWhogtS9VzG3NqKvQUTIFbAWMzJYAVF14lCSJB5r7Vgi+pDwbLhFbQbbbbjox7hiMnpeQOJWjAptCteqElKETrXQF2rEWTR9Si264XfaWg78NmrCtZycpuUfHKArccDxUpebYZ1nNufiZXw6g001ze4Hla3CGS5eiM2GMr2YC9xkM1e3lXEfSy1UNxfohg5gqA3dum+c71CUbxWFKPKuhqXClaiAG+vMsTAeFiZbaJkntW4YDvkntMtYA+MahntAPovrGtWgb/vMsFMnX2TbJVfQW95xg8JzERef+BcP/AANMxbyRCKmAR2YfouxoQa1TM0toNNGA8UqVTI43HkqIiBqkPjustcC9HQCX7GMlKGn7vSKKOylqASErLV+0P3o1BKERGqNR73OB1EOnFQnJNjWm8ms+YBQlCkbwziO/4eADY11vOYPOt55xOpFnrFUxjRXTtBQqCYHeeL7RubCW+cqViRNKPgGNSnUkQGSxMb7xayEQBwNVMR0Oh3cToEd7iz5GqItDGRlXrzCrtw5oIjCCDeBnBpsG3v8AuVM402MUUZFWjDsXVTC6DxkmNqLsH3l6Vv8AzrB/zagvPDBWpepyMsVxsjplMgAajXnEey5atWWa5QxFaqWNAKXta9wGWVsEeacQaXV6Mf8AVRLg+FCvK90LtiWn7X+5Rx/HzAW2+H7jwnsI9P4R/wBgjdhV3YN9mk/8R+p+Qh+pVpwVQX5gtcNNgrWNRWdi3HdIwQ4JdUQtt94OqbLJrU0uK/yOrPX/AOSkYfRPpYUxbQy6MS2t5ENwvT6hoHLbzxQxZbHUoXz5yl/EYfiv4gHX5gNof56y1UFeuCWD77/mGL77hVgvKRpn8v8AcoD4ULyEHMD4gBv0ZUdf19pjil/viLMf09od3f30lrYo3iufSV+2f6hljKLpD7QobK4f0wAyuGiA9OVKE5D8MR4SvA4gtsrwzADhXYjJJpfKw/Yi2kV06S3PpWP+SEY/8qmGy/pSBMkOdowNWRXhEmp5XPmOrlTBjUPKNMnZqFwZWFX7e5K2wMqUdP8AMo8m0ynZgqxXtLCOxSE1rl3dTHnHQt1Z3FJCoYKuc8YgOclAqFulejbGTihFHReWAmu/LKAfeU5hMqtw2Z6WSzPN5oXsSzASAo1nsEJxnSimyTnMXniUAtbGOyEK1upvqDi0olDClINsmHGoR+05DSsld0xMrIQCi2qMqzKKUZcQHDFLHTgi7aEDua1EXKxcKoslgX7SiuQrBTT5gFp2esu2wWxZ/wChl4j9D/gcVHcVIxomUFlVq+I6hPFOJ0zCEAg67wuShpd87Oj1jOJMkFlVv1jVhhLuoE0tkN0zj5r0lpTS3QosdG+USkpis7dwMYjBz2sPFvQIpBmYA3wzXtAWKLqlaFYN0dCCvNJRjBYeWItoEwGheV5Y5hiByy3xgPBNHd7qNPwzl/Ej/AOaIUwQsV97yXmWb7y3jOb1oJifuMWqrC+esxomRp7OrOXMyAXJreya1rkQrDmOKL2WuOhtRxGqxLAhZ4DUV0EKOyb68qpULKop0uYd1u3XBBDBFU7jAVJZnNC295VSvrcfoFURImmQgzqbRQIG9F/faI9gXsKbPMuOfoA8QF6EHZIjqZmBazhZiZZddnpPIoVnswPXVVHrxEg5xRGF2rxGy7+al7gy0e8P4EKv5veUGf5O8z59hLDRwr/fK/0xygX2HpLt+0/qIOz0f1AePswb0diNChPXUcyRoscxCaqPl4SzGWKxy2WxExxl8Euih1cy7I+pq8D9ntK1FAgy89BClK7KTXO6qXCsErNXZ0SOBlmCZIPNA48X/wCTMCVFFO6O0fu+iMr0d/tESk2BmTTj5+gjBaQBYf3SXLoAbrc79tdJjso9XumBWybcDyXsWvmM4FjbbYZcYQdgm1wm6YC9LRG8jtDQ9B+yJNviU+8W8kCAJOW6HPSHhjoL6Scp75/l/wATcaYdEjmn6mz7UQ2Y9jB/k/qy6Q9CQWEdaD3i30eLf6jbQ/X9EO4+JEDaPI4Mz7QFjo57nEY+/MzRncJG0yKxjrCkrbpMVABi30QRK0loVkfEWELLLXF9rlGVcLDXuN3LDgS1gd55UJM2BrdnsSojG6W4Q8IY7wyBF1eRVF+MsLo2JGKB1NqpBW0KjaufxessF8l9eh9oaO7JuivWyvpN+YJKveM9YqgDXS0unrh4YK0hyHAl9niKqxPYLpf+/QmCpoDmY8RlIDsXr2Jkam0qNZTORhDUtmhe+TEoOGYD+UGGmA2rD1QCgOysocP5/wBykKsuzzQvBYpEyMUOfSP1UatFP3QHLcy0dACJUewCugcwYsliUnrMPRUoAt4t57RcdEArozt7RELB6rrM1g6zGc2JZeuc3FlAEFayUreiBYsw2uty61V+AF7giXKH7J+Nx1LU6RamMGNseUTRqZY1KzzbuUJMKw5KcSriw5q0wJCpNA1nWPoWlZGGlvmukGptaQjGgY9SP0NxyLidtGD7BFUE6vX2ImLimgWI9OpB2HE9R+WZcBJ1jB5c+ksGCC1zLfqyqkTTwWRLQAfM4/ET1jWULqnJmIxvVwOA8EAOR1YFc7MwlPlODV10rGibNNLBipSNqtr9D7yuaumsMY5KBzFd+vEsWUtnUqD0IKyZ2Qt+0OCw3m78w1Z8NVy5F5vdt9PMvld1GesQKTQ2vzKigFQ6pmEcgCZZKq5t+CNp2VoVnAuLSaGYGKWC9c5i5/OHqQaqbWMjbZhd+0N6hAwMZzvGu8LnoFELNm1eIQLA2Ldi74uvEFYUYMstbz+YsGeFt6PJWtxs5UFKvcqGsrLDfWuXwTIXj9hAXoqtQgMJRQNdAvmEkQZOQ9H1SrNOBc4dpnXTqYSuhZXWkT1pb+ghbDNT7bIzab8b8OIITQZzvZ3LKotUS91xZbzcKlQsgPXE1YKOzb81D1QOUw9/1LHU0eS7ff7TZeeDRhdiR3o1RQwoo6BqEtFeyihXz9NrJvT6nZCssAHXMIejvtMDdcQV5u6EvSkBwgr7OoOccwlgIaUsAV3WVcWgTsNJ437SuQttoVv0SvLw+idXuwaR2Q2bKlpRNKIDr5ligEuqhHtxY5rowbHyImQaiZuCukBmmwOhxCgG0D8Byw//AOYrOymtkSkCgw65rIt1/BiEwB4Jp0pytTDaS+Sp4/bKzrMS0JCr3bohZJcDy6ELa7VxHxLgKW3SNV7xxaqGuRDwwwFaVfnX7PeNLITtAAgm92hLSm4JQzmrusOdYgWw2oEC1s7V7xd2W1bpqE611AU0Nj6RlS0VofkMatAt6fgmqqayxF2Rbccy+ulGFGgp8XcTS0tHflXWuJq7U2nyPzF/cjgOgcEt+hZNNroHVeJbIFksXRiUBC0Fg250QQ25VSppuVhMWkTQOc/25S7OHfgZrvLUKveWij5ZSzpvqjL6ECkMErbdp7Q+scLnMfKe0DMiOh3muuYsgUKNPK+79BQFDE3lESrUuqspKwuxq0wd5iGf3qV1ipqtuhnfbiuNMCMQhtwgl4aKuNRIUu5tXGrZcS7guBXRYwcp9iGYRQtQUbXq243E1bICwGl91WXKgwbDI8rfxEMwgFqmTOW1+kMHvCLahk4U1C5EIVVQMO9Oe8CQAoIjQMmxwhRzoCQPJUu+kdAlC3KFHkrjkXEQIK3ig/cYUeCyw565VghYdxYVWOrnmVbAXcLRa+lX3gXaVterCaaUqoWnjv8AQUkU4LGIxVT0qUXH1xoS2oDy06ii+MRPjhcCYbojVYqpf7dK14r4L94hzghbj9oGr4AYl6cDR3gwUIbRo8H7j0hnX44AvEx3yDAfeai4LMGnT7r7RQ8nkQx9MPrGhd8vcHu/Ee5bg63derUfW3VpVuviEkyy7wU9bmsF5djB95UGAegvcP8AABa2jb8ZgXCRwtL3DJFlt2ndiCCHF3iS0PWDd1UXIvWP/oSgX4syjh9hmLr7pXyijaQ1b/jzAu/Z/sxfgJRx7CPS95P/AGSZPyk/8J+o/wCe/U6bR017oAVa62jxZCtZrcSOhSyWJ1OT4HK9om7s9ZcgaPMxPBBkNb7G+Ja30EZL2YAUQhtvfsQWyg8gW/MpSPGwzb94BmFRrP6obKCCza7c+cviACEc8aOpbVdogYCBrZZ84gK2pBXd+iLOUPYFfQIBxkIoMlHsVK77r92FBfNEQ3VelzR4nV2rK+x2jH2mistat5qcogFo+lrsvn6EC4Ut/B07spzbQET0Gad3mQQvEOT8SooflZboB3/fEIZ3q0W7PEjgJQb1ugI1n7/7g/8AJL8Odw0olCmUMQ53Jr5y41DcFf54jdQYupsMRbFEyuFf46SsjU7s/iB0BHBrMoLXT9UtEEBQLWZmoxKzo8zBFZzbGlaoKCt3S0FI6Sw5cCupzKarEcGj8+0z65jQ8PQzAB0VOl5PaWTs4OOXxj1hHWKbwDD+6x9DO6U1+Iodoq9VjOAArRexCnoaHrIdPuynU024ENpt5eYuRbbteVlvisPsjgiNRUJod3yxteFb9IDfgQH5jvFP63Fr07MO+f46QWHeTNF8eZcf81JKWEYLCivaARbWlTottRyCYU7L31G3EBm9w1ZAqvQ/uA3UbFZLMxA0k2wrkDiukOtacAwfJYjI1DwCFFbKdYt6Ja0TjvogQ0mKlFMF4zDMtBLTkChunwd4SyvhXu+5CeGcBbEhoAlEadWd3cuFhGkQgNZ4FoAFD4gEGJ8Fmh1bo4uDjA0WhETd3eeah2ijDrl77+I/n6a/el10inpzVZKRc5K6TFslRWxT1EeIOmuab163Z8eJnAro3M82GxtRLYscTCJppNz/ANgRqO90gP5wQ6ANuf8Aw9qjQiCXdDXziFvG5ALc5h66LHSNB2IfzhqxRzfofQBE7qPyxHW8ir+r5maZ80+P3OMjqPktlMChwPxB6c7AfMuwR3fxUVXd1PvYrXifpjapZ3/4x2R6H4lb3FEISKxZgbaYjWM5WetfMwumlBrvQ5jRI6P/ANIrQINSyNkUe5xgjGApaFB4IjkI10hVJvCYapiwNb4GyXZ6lQfToaWtLrbc1zCRFbKcRMVUoqoDfW711iR4aKmYQbrJfGYuJ0q3Fs8LlcClFvwfSZrHI63aMUi/BILg7Mr1uZjoHu2wysd9lqun0l64NKsOTtKGNgWi6e9SquaILbrl1eLhHfhzRbzEGtjDcLDnCHEJqXdOV92WKuEAlq6Rdesa6wQg5wZjWHM1pgeRmPlXD0fPSa8DjD/5LvFBGAZo9yNYYUPBg+0rVq7XuYQcXKf5ZsjRz/6zEdJWD8wGgXkfdmq3ouvaX/zTjEAmIYlyrIWb0phhtTFDMyuSrzKVRggylxDwft+JT/NLklDaD6mH8RxAFjexSZG9BSVEjzTYQdLVjmYeWKx2tpwdK3RmVeKPQwDvGBo610l1LjEoxjhHBrpF32WWVgS8sW0BggcBucuSPd0iq+ByLf4tXibuu2noKttO9y0EWnYKL9hqHmdjXPumFmLIv7I8EwLpf+wk9rsResK9pseILNK3q4tiWlFFstl4KshUlZJJFYvoQFkcgMcHGMRAJcir4CnN7hiwNBYU+Y7pxoyal9Q7rnYQS5NAWso/RtyvTiYbvJ6f+TP4MlCr64JdFpy/wHoSzAXhwlNXx/1TV8RFQLSUHi8zBgeDsfaD/GZSujrVkTjRWslCuhVwcwVuCgMno7sMrqLKxNVWXtAcDzLs61E2dF9LweO87IFFEBHS8xOgNQXjlXcvLKcXuBrW17m2/SV4C3Y5hqKDS56vTFxQNooLATHXXWJ883gLD5LK1JpervlSKWCl+vftuDtuIpenHqRdiGmEaGXij2IitmBA14OrWZUE7gACBAVTgmypMHD6SlSoyWQEwxlMTfjtI5OvRpz2lQNQpdSXgo33IHgyZS0C33a9JYUwR4wNsllvtEdy0mSXXsnv2lwolfFlxyOCUr1iMNU6PgEAkG3zC4HyGusuiS0LRLIbjuC2vgqGPNWEbjG1x5ci9giENavvuL+CWZ7CVH+w2LBW1t1GG4AvfWx0laKXFZOiugIoKHBq82XPXPK5gCcq9eekWbXWheZ0d47XS3kPKDadJSBMHxWg9IphRmNlo9TEqp0VsCKtdnHe+0rIcNAGUPOSXR+DlLQcq+8IHmE7Blt1mj7RPbdqHMOrxfEHYW4qYB4HTmKpVtcszDTAKbKMscxFb5FvBXiEbW+AI1XWelNxOERnrhsMfr1lDxBcLF2+7cvXgpbbWwy2n1iNKle9QGKMYO7D2gma9EsDOGvSJKgLmgUHxCFa3VqANuqUudkXyAQeQTO+BbGyD0we0KNyIoKN4dLtucVeQOH4EuWpBUcFFdMYxFUHaE3+IhwFS27e0ZvJ3nvv75hQSnFPPU94JFpVB0ruWLQ9Vx5MpFAu616QmHzk1NVKBmU1XaXGlyljgWKpktUojDNHb/kN77OH3GWFmuaKB5cVKGJei00q7pddDvHc7iptmU20r7wWNahSdJfLKQ2S4yaBeaDFQZVNoabu4moGw0eVbe8BghR5B0JbVXjpMwFQMsIJwLLlQr0YnzpRSPSLiAAgK6Y7XKMAI1US23mjBWNwhZ7s11942RVibGJFcytsxXfuTItObHEZ0r+p3Pz/AJjwfJKv2I9B+/7mCq/SB69uWP4pkhijBovbCoIBLEWW+ku5l7AwOcwPXsY7XtCLNquP2We8CKBXiLFa+Irygeg8MUZX1QFq1qKNkNXLInIgdUTeXqQI5K/4K+yGoDwXLhyt4HJjVxVbdzM5plV1ib70rF6w9DWCOjk2YnLyAeiPF1muJVEIOWoIioi2Cpp16B3gNF5s2S0PQV8wlytJfM9JAI4obdLR0txcCaJnsgWh5qgjhdn80Kx6G7jxrA7XZDqB73Cxg0AQPla47wpS42IbbPJ9KekF0l/+AdcAajdrnGhwpfJ1g1g7NWIYR3slrWy7bF+x6S7x8JVTZ/OkdUGooHmu/eL0iuCW6R7JbpKglolNtmuIgLQ6dIsxYKAD4gPc4cWKW73Y7tiKgrvBFbhAPI2naGspGdRYHNE2t1GLx+3vFJiYwZaHnpfWGuXWCmjD3rriGv1RlblerncRPBSq1svdXxLS1ZjQTV11iVGrchoHsmPZlHMkhYph8L+IOch5UUX4yxGZiXbXhrvC4z6uzCHpiafT3MTwIlynSWy/qQiWiqCq9u8p2XtDyD8w7KnCLJWB+/7fTtkXSet7sRc+MUss+EGIVU96ftPyCInjxFo9+sOD8cUCgVuPKsfyFzD8Hr/NyvdAKg50esywz4cCA9C/1EceEfqbju7fiNQSXgEDpuj9UfBcD8ib6sRo111KQSU/QRtJQs1yQlYkuqyHLi9w9yCqPJVRyUKU64Ud0s9ZrHIenE+xavglEz2XEVk6m3p0mnGgEBvrz2xEAslupkB3bdviXoaXZqj3XLHDpLHozLl6JNFW1tgWrJYvI8zPVHkv9Qu+2hX4nwz597ggovs37EQtKOr/ADEkWOhfvAhuWn9TADCdfwmOkHgs3YeB+xAkbrJUKqcFtHqwIFS3L3XK98QInewv/X1gAnAlTr0eJvPoibYWLj2IA9Bo/d9DHi7UBF1qMpqMkHSMT6G+ZQ6x4meDELkFv7SgCQm2Z1m8aitevJRgdcY+ZgSawlssxcumuIKq3LrKeLbCijtd1AVq2Ha25Fg/cNdsw1fSIBDhkRce9hbJekfEHv1gWnqRcVQ1Y16VNRKqUqbiTTx81wG4bcGmrIREIp+4SnBplYH01Dt6FGlMambmXrAcBhWV0zFhwNMaKp7UERW2gXB9GcJ1wHrqUyc97fH7jQom6PiZgSbjFh/JN0a1t9gIjVTtn3WMuA7H7CXbyiY7ieXLf3YrCVeXM1Pg+RBgWvXLKzGpy8GR6FXcV0ly2cwixZUeazLebqkNaF4Jk/0Cjnnv4IXloy/F9PGbjcmA9mY5+z9zAvEUoICqzM+78GAebairZARlla1/alJzIX2feVJctlmGANX3ngJgl687gKMLp2Cj7ymMXPuqRee/X85hqqIph6INDVx0K/MKHij6HtEUzBmFCgdsxZOqBfBQ6cwilUfAtRnbVT3YhciFVuHTmFtSm8nSBEywr+yKjaaGqPaGAFtNVmIXBX07EyF1BbY/0dYI2HgUPf8AUKAo05PbRLUo6MHsSwujxdEv6hKpgwTeJwhyuCt6DGJiqPiKm4oLFDABF9blE6uka9SLy5O8dicqurP3Egoge5EzElthfV3iASXjDyROkN2fQgyA6Ha5XdgS7y0uvEbrNFRMrA2pLeo1hd+sQ2HNmfWCllVgqt/iXgoIqxvHwwOUbBd/+zTnErzd3BnVkFJBVPoA2dEYO2IgFk0BohTmkC29fExjUAU3m5U17McXbr0lxgkUWqVBsziLe3hzOYOT4mHZtFXvKVv71EtX4lNX9O12o161uZEdF+Iir/1U2XLmeIWBF0XKCcvMLp2FgNVC5K6pqUhJVJ3iqMBqziAHDZBKbL6QaKiCFs5CseYNoByFRGpDCt/iP2brMvYfs3CLfw7OT4aTteqE2Xn1mv8ANZ9/bjqpd3LNF6pwh9WAfQFirlPImnCLZeCo6/pDPuWn4j+IiG6T5ZbZ4WXfpLdYaNCITBUwY2KqpdCf81i/+DcVijUv6GNxVaUjbsz1Zfk+fIrcRIjljuL1lrZvvKrdzEE5IKCUmbOJ8nyjuD5Zf1CJmV9blstLdZaX9efpbLYXjpBfrFzDcs8//MuH1AucwwwXrLxBALwzdoujZFWLxcVQtuofTj/q2LMv6Xj/AL4m05l/QUYm/p//2Q==" alt="Arte da atividade Reapresentação do Grupo" width="400" height="483">
          <div class="activity-text">
            <h3 class="activity-name">Reapresentação do Grupo</h3>
            <p class="activity-caption">Atividade voltada para os que já são do grupo com a finalidade de se apresentar para os novatos. Os membros precisam enviar 2 fotos no mínimo com nome, idade, orientação sexual, se é solteiro ou casado, contar algo sobre sua personalidade e responder à pergunta: Qual qualidade ou mania que você quer demonstrar? (pode ser algo positivo ou divertido).</p>
          </div>
        </article>
        <article class="activity-card">
          <img class="activity-img" src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAA4KCw0LCQ4NDA0QDw4RFiQXFhQUFiwgIRokNC43NjMuMjI6QVNGOj1OPjIySGJJTlZYXV5dOEVmbWVabFNbXVn/2wBDAQ8QEBYTFioXFypZOzI7WVlZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWVlZWVn/wgARCANiAZADASIAAhEBAxEB/8QAGgAAAwEBAQEAAAAAAAAAAAAAAAECAwQFBv/EABkBAQEBAQEBAAAAAAAAAAAAAAABAgMEBf/aAAwDAQACEAMQAAAB+aAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABghoBggAAAGIYIaAAAAAAAAYgAGCGCAAAAYACGgBgBAVpWJrnCAANDMqVAYgok9bzTMAaaAADTsTzzTMAAApADacomhAWAANMAJRMQADWdF9K/H9E6efOSOL28Dh9fxPRTm5b7Tzzq6V83v4+pM9u7zl466e48c9mjxV7nGY3Wx5Dr2E8afY85Zj1Q8d6ZoMStDEBYgABgOpqVpU1ibIyKm4fr+f7J5XH38Ceh6XjeqvB04dp5Xq+H7BevgfQHg9WHqE460eb6vmdxy9vnbjrNBpFFzXKdHJz9aR6vH2L5GHTziNbm+c3S4u5uJBXI0xgTTci0pEGhN+7h6jLk1g27IxI7/P7Dzu/DU4fW83rF0R2nmaOzj2Wpyaqyc6ZK3gvDTdfL78dEx7udnNh2caANUwBNAgsYEo0DQAXtNxoa59EX62LHm9OfJrlrzHQ1ntPMG/MXkb4gdnJSrom8enHMW/O0xCWJdrTPfFrPXIGmdHkWdWOZANrIAJiIYMTVDQaO50Km8ejDpz59+fXTl2mngzXM3y6c9eVdXPcj10nTk01Rg+rmRXteevEPp1xy2gz3mdJuLAz1UzOuBdC8+9UvJPVnritVWe3NPVlrhkDvNDBAwEBpmL0GO2e+hLx6M8u2Lz5K1x3599Ofpx6s+ffDXDpsnHqy34u68nwd/DZ16J8/Xx9nn79PH08vSY9PEuvl6eLejTn6+GWdvn76Rty93Nrzrfme3NtYb5aY9EY78+uMga4Uk1BCDVCBqltmtVkS9WnF2Y9l4dM49HL0Yab804XGuHZntz8/Xz93F178749+e57kTz9fMLbr4Z351Onbza4Z7aXDOUddPFtrnrx+jxxefb529KsenDbn3vKsNsGk0a4IaQBiY1erWe7inN851Z3lh251Om+EYzeu+OqxEGuHfjXJj1Lfn235XClOuYyz3vTA1y3RlNvMNcOk5t89zBGuHdfHvy92fOHbwdFYa49GdkXneWskSnrigEACtYJ0qVKb1zVN9NYmfQRC35WXa4vfTPTkfS2uRegTfCvQiXlfZM1w6dc3OE9hOnC+3O4wntJvgn0J1y4TtGeJdca54Gud5zpmXICZ2xGqGkBggZUgoACoFc6zb1Hz9jrlo6Ybz3xSXTydeWmHP1dGO2AOc9+bZvKbfRydc3nmTrle/J1Z7QQrjRZxc63k40gqdMc9cOniSb1ykYgDaBAmDNVm5vR4i7xCV3Npspvn68tWWVD0z2yVu40yxR2Tzk10Pmo3WQutZKa1WMXnvfKG5iXNgBNsc3E6YZ7Z9fBVYBusQ1lJEmrzYNUNDHU1InQBAIpMqEympbJoemme+T0eeslVN5GuVzd8+kumW8zphnub8/KujHXnhWtc5VDKYDmhZWkIqTpoUqTV5tptOQS1NNKwmkMWGUyrmpsU6KtTTHoLW+PRlVXnpjGhXPl1Z782RoXNY0S7ZuGrnPZnnXRhrhCp65StIsCRKTCZ2hETdiGiQGW3TUUKatobFplEtaXEFC6aYb49PRfPry9uXP18HX5/o9nhdC+k+Hnz09PPzlc+lz4bNaLPlvPS8emwz3jHpIWrPOrnfniaWuLqzPWFRZmObynXO6SBJapmiXOlTVtSZaMqddJrOtZz3xu0N0Z7G0Vnrvwejx64efrlXb52uPRkJ0zMuhYa5nR0Y9nH6XHslOjkaxj0464ZG1a45FwVmovOm4sJc3m6hiuNFmlU1UECo9e8/KXpeYt1us9km8elUnN9GuHTj0V4vreR08Ep318b6fT85eOqyTTU618l+p5Rfq+T6XP1vDq5+XuxYb4aZWl5Xquvg56Xp3n5Z63lJqstZ2SZGaqdcaqBrbORU03N1KW6za9+fPvj01y9PJNbaacWuXTtzdmO78r0PP1ypk78/0s/O0VM6s6/SfJi9fC2q7eDtx37ud48vdZGVmtcvTc8vo+fn08LrM1zqGkTkN5zU3pm3ZLTZRaVIaKkAOlrp5tsenPEWuPTlAz168PVn01w78+uL6eery2MN0560wXTqzxNM5SnVy7zp6Pm9eGPRzdON78uXVx759Fc3VyXnIzXBzSBywEINCgBWmQ10YrrmuN65pNIst5uakZcgyV6zrntGHTy656aczvLaU0lIL0jRR86K2w689r5OnmnWANeYcutYcTSqXcJiAqjNXKIBAKUuspuaRee15E6aVz00T0ua571gxudDXF5JMt64pFEu7MnDRuQ2mdGlvGOeuunP0t5Y9Es4D0uMl0UvMuqTKxJfO3cyCZAB6SmhMZaNTPT6fwl4leaFptTprlns1WVzArvHTG5UnXNKa0VZ6JFtjos6YgirawpaMvTKZ0ZthLN7c9yLTO4dV6x4d6ZF5aTNQBcXIKxCWKj2cPNCWaHp8Pb5s3tleOe5iG/NWuaC89EmRDFSXtObUzrml50ha46rCbTRzDTvO5vVGMv0vzrWuVez8/oilwO4laWsKkmyMQNCavClWmdFy3N6Y7Zzrmh686VSlXIsNWMJWpeiY74gyWaZ3mtISdGFwprkTW+O2DVTJeVOBKEKq0TUy5ZaALU03LkFpFICHrlbe3NcSphcNJpc3kpUljKJZvNmubBKwzYkaaN8mKhNdM2puSncQ+hzXP2rCaMNI1yByo0rmnNS1DtrMuWQJKJpXLSiBkqWOXNjAKAlmpEdIUJC4dEAWOkpd756nXSOhTZGM3npI7hq8UnRIvN01kwYYqaJ3xXXo49ZrNd2bXKdInKtcrzAEaaHLVjcsBqGmgaAYKqkQBVQiW4fQ1k5tMdFLN64bKsuvvPGqaIHIgoWwp0rALhawmenHeWsnYXEE3VXM0sSNcxBcMAAIAKTCATpoITFTAlfVz9Ge3Lcerrlyc/2Xyxhrimfs/L8bNU4smQR6QOjgbI1SJHqHm9tcq2aQRnrZjhdLnLbMqkACAAAUAQAABSY5UXJXRzdee/LUmuPRgmmizSau8F0yJQGK4aG5pC40XP1/KZ9v8rz4renNom+ftqa8DWG3gwvLechpz3E3xK9bjBdkzXK+lnKuqEwe+64TEXNyCVvhrOuLFeVVkI6gSpVk3BV50pWKliqhKIpNphroOSdObUtOZoZLebTuErhm98NGuvleU6XMu8zXKg25tJrfmcszJpcqbmaOnn3nXPK1rlAy4TailpkXedNRShGKhMYNCuNQz0zTJrkLqs6a1y1xm1c7I+fTNFtjWufRFRLG2OlmmdC47Z6yLC8xaQ16ebeM9pc1cwybm5aZReaOptdMqlYYmSkKORLSampK5PfBE3RGkprbHWZ0NDJJFV5JGxPVmjC9OdNpijSnkuNdfGXDA6ea51U7Ykpl5JoTSFSuQSpcrcVIAWNNQaRay4o0zEtEso13nXkt5F4svMvPVnPt4tT7fwq65fn+XbKzPpxadnveT600/lezhJpzZNJrreN57Vheqcq6Mtc4AYGgaAGgAAaY0JSpoTWzU6zjN1Cq8h3qvOnCU0JU6yqGzM2xs6MOjIh0RMvVZypI5AHQoKV6FBOsLpyZyGrzALAEMTGIgBjaGmNtSDYlwWUrcTGoZDB64M3rBjy6sKJOgLzxltzKICkVcZuoHUUtZ7ZNUK5rNVFwAXIBCYABQ1UrSS1L6k5D0OZMROqOjCB5sS2xGNCbQySnUg0IKCEtOk4tcaq83pGaqaGgu8am6BLBUsJp2AAA1VIgBHV3ed6Z5/seWjifpJO3wfb4V579nkDyvYzPLXsB5a7fOQvb0zxT0NTy36XUvhr34PO3XSeFfp9J5O/TkedHsZnmnq8icYFDTUBQhqwaY3JLpWI1vlInfrzZJ3+f2ydHnbwa78/ULl2xEFms5ai87s4k19HmF6uS2aLOTZwhS6KwrI2256HpMlc3TBx6mC9EZE1pCdyky5BMBkqLSzRKdfJYr6eRl47wS4Lmhk1FsV6Z656YTvncRc1c52mOejnm1TzvO9B57QtUuMutcEqFe+WRZrlOmZavOXUDTSDRY9cd89WS51fPrlePVmtZ2Hk5dDMMdsN9cbeGue06ZWXKldVOaaaZtpymzrmiark3w3w6HJnpVZtbl4pvEs0lNqlIlGaQy6OffEYMJpiqQdQFJBcoLUhTgCpLNZgmtRRNskvNuaUeim3k4ssgZqQubUktOAokKJDRZtbUiVWYrQINUSNA0DchTgLeYujyDUyF2eDmtzCprUyDZRLTvDa86ETaRlcdDxc3ZmJos1Zqs0zqsyzR5BoZiWpEpIBosGnKIAAsTAQAAA0xAAAAA00AA6hm5gTpUNXm0AAAAAAAAAA0AANMTEMCUEWNANAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAH//EACwQAAEDAwMEAgIDAQEBAQAAAAEAAhEDEBIgITEEEyIyMEEzQBQjQkM0kFD/2gAIAQEAAQUC/wDhg1pcXMgtZkTzdrC5ATpAk9kBjmlrtTGF5dQTgAf2GMLy1mCwemS1Oxen0bMZkmthVXidDXMps7lSalVjmqCABJILS1pcSINGrCq1drEFpVNubnDE/pNEl1RNBc5oFI1qrwqdUE+xq0pChxpFpBFGGiiS80wWPbi6nQUSn0IVKmnMya2n2w+lmwN7YrMbjTowOoa0sa0vNOjgqlMPHafnTaGKowVE5hZ+oOcS49TtUXTuJQZi0RTrf6FTF7fbusycyU/8lfyp9PnhX9KG9V5LKfTkl9Z8Uem9eq2p9Nuup2Z0p8OoeWVX1v66L8akPbUPpVJz+OFiViVisFCi1Jhc7LI9W0iqqD8KmTiKvl1DQuXA7n2DpIb3K0Mo0qFVz11Dh/H6aO7WP9NBVT/T0xhvUukdM7EdS/KnS8aHU/kJlUmNirULEDDeo/KtlIXitl4rb4Z0Ne7MGD1JmsqPsDKa6a+SZ7oe3/TpRNbqPw9Mq34un963pRCrelD0rKl6VfWl+OuCgC4sEMre+XjW/J+nR/KNxV3qgEkDEPfCpDzHLGf2DkACpJmg9jarxs17CXFraVIgqs4NVFwLarw1tI+D3wqcGlUcAmPOMFOqYhjhgYUyHR+kG2pscahDgBTYmjxNWEBKyLDUegSC+pIRf4KrVdi0J/koLUTkQYKBgphIdCfzm7GznFya7FCoE7H5w2VsLMaXFoZTa6tTReE55KaJsdkTOkGFEoQpxRMm0XZZ/t8BEfI0WAUye72xnZ1wdid0BKcIsAiN3JvLm3DFEo01CgNtAUNXsoUbgQCIs1so7iPiEBTNy2VFgYFg2bOAQE2+g2LALkiLclrYTyQg9OdCa4NUzYuUytoXBRWKG93N+JpsLfXb0NdJT/WbfRfv9H1TPU8AxYiUW4nmzOPs8pvATzu0yCZPLGrlFHn4gUDOg7pzNkz2VS7vVN9XeqbsDwmOUoJzZsz1X2mCzvabNELYKZCdz8kqUDd7FT5VQr7VThDh3ohw70RU4prptU5b6zenwn+ybwjy3hO9viiBeU0yE7hnKfyOVU4s7hBP9U1EIcynncetogU/VO9kPVFN9UefgiUFyi3RT2bKe7Zi5T2polyeNvs8oQSnFDfQXaCQFyWiAnBspvqi1cBO541jTssQgAFKLrNcuE52SBhZeLnZWbuiZs07TkSZQMJpTnTcGE47WY6E50LmwdY7JtiY+DhblToIsToJlQsTeCoKDSsSoKwKwKwKxKwKwKxKg/C10Xnx1tXJJvKyATqiJm0LBBiwCLoTXhyi5FiEBCmTfKXWhYhYhYBYBdtYqPlPGoNKjS/1pkQ0S9F9i455OTXeAJyaTJJBRO7PYuIsXQQ6XFwCdBDjAFoWKI/RlA3+3ezYgmBhKYSCeGbhH8ref+bYhqPoFP8AaCj6p35P+g9D6P4OyapTiptHwypWSzWaysGqE7hElNECrwx4gCXrEAqBMKNgIUBQLQFiFgIWPlj5YJzU8FPBQUJzbBy7izWan5cllaVkFmFKhqzAReVkVmVkV5LFyxWCwWJXkpKyKzKzK7i7izCzCyFiUXIx+nKk/BCxtK3UWyQM2KxUfBJ/dAm0IBQoRMKQpQdblEQpBRb8o/UNmtUXF36J2lTtIXCif1gNJ0cqEGyoQItChFAJwvFoUI2aiNJvE/pHmVK5QQXCCqNlCoQqdWVCxQanABABFpAhNZKc4MReSGjaFwpRGmFC4tx8A1u5WKi0JpAWSlOkBwQMJtVzU6q4o1CVmUHFZlCq5yfVKKagpRFvpG44uVHxhyeIU2GiFiENkCuQ+m6VyIEKFChDgGzWlRZqIs7VEousEfjDlIQDScUYGjm0Jqr+yaYMgr72W6KiU51qXJCIsCijxsgJWMrYLJFyG94+EmwCItJKDTccBDhq4a4zdhLVUALUNgBJe4NUWam7sIRsLwQsjYXBlHULQib9F256pjKbl2nBjOFyoUJqCqmGHkpoknoppYEJwLVKaFR6Z1V3V0RSK+6PqUUbgSansWG3TUO8urZTYbc3OiUTo3RMpiqdQ+o2nY+Lu4hUCNVUZJrEAIppXTdWGt6qvTe3NAwqVT+z+ZTDK9XuPR5o8qFF2+zuWdVjScmuLUSSjaVIsfjFmeswuT/Gd2oRpua2ifGtEoWlbo8P9IRkWC+6JE1pCFVOqhdxM3d91PZfQ2U/pNErgPNhVcGgwalV1RUOaxAsFALWtBJBRKc6WiSjThoAKdalBdUMMawuUIUXGmDBlPR+WJ+Acl3jpYYVSA5RdrzFTEoLINBJdbeEwZGrONOq6kXHI915YmnZx+YLJeJREaPrgf50hGJ5WwTXrAvJFhbtuTXwDuOUAZqOnSE7k7W4+ZpaQ5kaTpAQLQn46AUTJsPFNcYPNqbwE4Ao6SdtWOsIgXyKyhGHLtyCItiVgbALxAiUdX0immEzdEKIUAtZyGZIs+CCmslOLR8HqubcKZRsDvnKBa0ueJ3Is4ouJtFwNydrCwClB2wMH/Wyp7pzbAwgWlGmg1oWQReSiZsBq4FuLQVyNG64sZm0AWi0oCTiigFjsDueByRb7DsXbORFuECibnawME7/AAs5/isfRrUTSLrBFf4XANguEOZsNgxOdKGyB3lQgYR3EQEBKPMwnQ6ztmBETZqo9GagqNhyBRuTpaqPVupjqOpNUSuTS6RzxVZg4egU2AQ5O6AR0MErgRadrByPKEEbYi1T2pRnUoUS1w3Y6HP64ljjJNudYUXKGw/mPwcZQ9TxYIlBbBHRwiZU7QpuN0U3kggzugnrhZlN9go20ZbKdWSI2U+Jt/k6RoavuZv7J3LVEobFyC2IPITE+02CJ08fCCjaZXK+rcahYoKLTCOs2CnY68VO2udQT/HQbBHVMpvGsRjb741hmILifi+tAMI6vq4uPiOqE2mYxbDA0InIzY6QoRQ1HUdJ1DUFDYwlFhADSUxrQi7fJcl03BhROsELHb9v6RQdC7rinPWVxyAiZMGw1GzHQXMBbCj4fr9HnWxsp5UKYRE68UbAlpzKFREhyDMk5uP7ATR4SZ9kRF/qlSNQ1+k7VPghHSNk503aV9kbqd80WyhTJXbhYhE/qO2poAqCQQU0JvkaPZps63qA9ckaQi6bxZu7XWIiwRci8qZ/UCfwujcG1H0KLxW2eRA4WZUzb6tCCOibN2MSp3dsnbIKCP1gnbtKBXdMFOH9YiE5sIQjo21dL0/eVbp3U0w4ogL0TtliMSSU7a0So+eFjf8A5/cIBOU7DnZi5XC5vOgX6Sr23ONKq3qWtbUBlF5lsoglcF340FntsiIPxQsYWaJmwTuCgg6FMgoKb/UHVK2iECu4UTNoK6WnTc3rKjMft3ropw4OpbQhSKNKFi1BgnBpXb2wKYyTtTRM6Ah6rj4d7m3C5QK2KhRioRR9MoRcgqnOlrnBOWUkOIRMoFSUSmkpz4R8rxdrfHUBZolFoC++bAKNPCBlPbFp2PEJvs7m0WaYsCnTN9rfUhcWa2bhOMJy+r/Z4sUbzohY2lB2yEIukT4sRsETAs0rGA4WB2+p3tICPKBhO3CCcihoNgFAKdpKhcIbqUNc72GycZuCtinCxcgUSplDlxtxZpTrHYaPqwWW51SgEUNkTI0t3ThFgnOsFKhMdCMOvl5TswCHVNlELlfe6iRij8RX1r4AWxuOFwv8wpxE2+k0Ep1ItTSqlvoCV6iC49ohpQRsN0W/pi0SuLfSi+KJBCCNqHu5jKrKvSObYtxs0EBtM1DQ6TFdcQKbkE62SElOCLWgfocBA6Wvc1Z5L1R0fSBhdP1eAf1wiq/J2SDkXSul6jso9c2K9Y1HFBO5sDCJaQEN0WhR8x30BDFS1O0ERcFG0qZu8DC0qbcDSHQpTCsUf0cVsLwmuhOgg83kFQoXC2R5qfjbaJEIBOM6NlCN+FIKgfPNjeUTaBoCzTXAE+YIIsTsmtTnBTuXTq2ueEEQp+blTFibxtiig3UNllkiLBoDXOm2ylRYIBGLgrJGwd+tOwCO/wAU/BKI+Dj5gJPZgjpxD6ZbelSdUT4m2Bw+UNLlUpdpl8SNQK5+UJrt47dNtV01GxSUQqP/AJ05paKAmr1clYmSIIEkggnazWFxDSSBJ4UbQcYJXST3+s8nqCFT8KvU1cnNaXFBpcYn9GiJq9U04sb2zVq5JrG0hXZLXODaFINFPaoyjUCfVcKgwoKsBUbiKDKtcEKlT7ji/sKrU7jwWUFXa2HCn2WljqVIsNOjHf7rO8ce9VcwPmma9Yd2sMKRqUg5xc2ka1TI/HsvFeK8UYVJ/iKxmpTzZTbk+oWFpeXuq7Mj+PTzOFA4sHl1Nfc13QxlaVVpghNcWllRrl2wH1d31jI6h3jlFOhtSonZu/UM/wDRXdK6fhsfyH79TWdAa8EVGQEMV4LxW3yM2p1PZtUuGEPIyDQ3PYtqDuJ0IR22FramAJjuF9MONWoDamyFiMxUE4iWHOrV3FSIH42wGwGJpk1eaf4wW5ADMeaa0dzao6q0Nd8whF/gqbsXZh6dLQnOyORxkwHEWyMEyjIp4m0pzy62RIxIRmSZWRxaJT5JAc1zhCDiLFxIlF5IZDBu8uEfGRCjaNkASi2EGygJQzWJN8dsdsdsCoh1RPJQYSAJTmkICVGJ8oMklpAVPn/oJ7jgS5FsLEwWwsYHKYCE/wBi2EBKx1j1/wAu9Xeq/wAmZ+2ncHcGbU1Pi3dpdu4wjyfyHd5fDhJBPgfFuWTwmppkKmm+wPnPl9k+JPjlJCb7NMpqaZQ4dOv/AD9EJ1oIsZKbsm8N4TeIKHio8v8AU7/6/wBEST6n1dum7JqHA2am8NQQU7QUeGIIJuwHA2EEJx8dQNi5EoLKxcp2nbLZAwg7cncGSSgYU7yiZUqdh6gwskDCJm07AqUTKBhEypQMLJByyUqVl+uNhoAlQJgSZH7kKFCxWKxWKwWCwWC7a7awXbWCxRYi0obN2C2KPkMCsFisFgsFgsFgsFisFgsVisVCj9WVKyKyKyKzKLpty36XDVksysisipKn/wDIBhCJMAkz/wDHD//EACwRAAICAQQBAwMDBQEAAAAAAAABAhEDEBIhMSAiQVEEEzAUMkAjQlJhcHH/2gAIAQMBAT8B/wCYUbGxwa0X8BQv3Nn+yvCy/wCTGDYopDxp9DhtIY93LJxUdaIQjXI69itIQ4sn+78UF8iJKUSE37knuZijInBp0LFwRx/JPHtRHB6eSENzpEdkXtJKG44rglKPsRgQxEsfPBCConjrrxTojksuyeBexKLj2YXaMv7zqNmBuUnZ9T2hKsZgy7XTMkI5OjJjcOyMfQMxR9NiyOMmQbbIccGW/BaNUKTRhybuDJjUo8mF1Em7mZeIH0/Bnlchv0EVu4IzcGZ5pxIt7SjEvQiXZFcGN+oyvjxjGjapDxNGKOx2zLnb4Ria2jnHfZmyx2mN+xKXJLL6eBTolONWNt8kcia5JS3GPNHYTlufBCSaOFLgn/vwjwOQsp9yO0c7FBsjgm0LFDqz9K/kl9L/ALP0yoX08V+5n6aI/p4RfI/pkP6Vj+mkPBNDi0J11o3elaPSiCTfJGCR97jou4EW/Sp9GWTtRRlbSRvkubLarkwO2xz9VswybbHkkpd+5LK2je1JnElyZNqfBXjZ9yQ5yZFK+S01SFFL3PRKGxMS49b6JZoN9DzwfsLJfUTc/wDE3Nf2jyR94izQXsfcxn9KqGoSvkdVyTSvgWSSPuSG/CvBISKI47Pt/BtZJJEMnPJKN9DxolBrsorShrwWnZVaURFbIY32yO321lC2bR2ycxPdwTjRQ1Ru0cRc6pHWkuORJvop+5jfsxST6M9qVoh9R8j+oSP1J+oi+yef2iYuXbJR/wAT93Y1ooIaOSOiLKsUvZijfuVtFE2oScTOlXPl9OlQltY67Mq5Ng2kSnfCHwMTIiRKXstYLc+T/wBEmXwfUP20rw+nfNEuhdk+eB8dap2UMuhyvVGL9xnaFlmvcxyc5cmd8+WF+o+6k6Y82NEJb1ZLvw3j50rVIxtJE5bnemJ8mV2/LF2ZtMM/Yy9+d0KpG16XpRFfJk78sdN8mTnREta1Q6S0U2KafZtTKQkSl5qSRF2hq1aKNl9G35PSN7nr14oUaJaPwQivbRSGuRrax6LgfPOj8USdIbs6809E6Ik+/BMaXkif4XrGVMn8l67fnziTlb/KyjYUo8l34cFaIf40KS6Y9o5/BeidHeskRkumbYmz4Gq/Ilu8K1QuOSUr8N19noRJ/H4o/tfmuB+VX+PH0/NvzXWm4+3xaNrPts2M2MUPk3V1pHqvyLT+3RojKiU7NzFIUiU2xKyiHHZL8Naol1RFE3fmiXPJ7aPRD8mtFwS56G6/DBklX4Vo9EkzhDd6LzQmtpW7olFr8CIqy9o3Zx+S2bvklD+QxV7j8r/hRf8APUqHK/4SlQ537F34U9NrqymbHptZskRh6W2ShzUTa6s2vsnFLoaa7FBbRwW3gpm1ji12OFQv3KZVD0gXwZHyd9m57hSZj/dyRk75E5UxyJTfaE6Q23KvY3dGR2kRdUKT4JSpcG5uVC9hPqzcZO9ei2WWzcy3pudDlwWzno2v5JSZuem5lsstm5ls3PReHBaLXwXH4N0Pg34/g3Y/gc8ddEe+NJNXyKeOujfj+DdD4Lj8Fx+C18Fo4/OuDfwd/wDIv//EACMRAAICAQUBAAMBAQAAAAAAAAABAhEQEiAhMDFAQVBwcWD/2gAIAQIBAT8B/mNl/FZf32Waj0bFsb2Ni6nhDWGJljYnZqG6HforrFMscixsT3VhSLskR8xIgfkkrE6E7H7h+lDGR6JKhPkl6Lwj6SIrg/OGrIrnMvRYfhHbeNRLkjEkVwRix4URorFCQ4uxDWFuoplFmpGpms1ms1mtmpms1mtGpF9TLNJ+T/CKIlYkVwSRSFEo8Fe+is2cp2f4KLNLKzRpZTOTnCKK7LLy0JlifwtjymXhI8E+94iOBoNBpFEkJnmb67LxDdNnuEXhLcll7IbpiwuitjIlIlwiG6XhRpY1Qtlb2ViRHcyOJIj0eF7WLcxdlFbF0PNl9d9dfUxdi7GLrYu+z35uSuq/r5639L+Ciyyyyy/koSzRWX8C/Qv9tf8AyNfJXTeLLLLyni+S8Xi+drws0PwazWxdC6q7K7OSmUynsplMpnJz8dfyP//EADMQAAEDAwMEAQMCBQQDAAAAAAEAESECEDEgMFESQEFhIlBxgQOREzJyobFSYGKQcMHR/9oACAEBAAY/Av8AowYSUwnlNjSW8amC6fJ8pjrYIdCYT3LBNQPyvK6qi33U0D7iF8HtlhyukQAumhhT686XE1FfxF/K5sDyoTHKYZTLpYdPldNOObsbdPKIPZzhNT8QmBX+qrlUsYZNUG+yhdXlMul24HKbyi/83+ERxkphCZdVcBdJEcL4ldVWOEYfhe/JUZ5QFOOeUapd11Vz6XWfHCYJxNS/5crpaUWk+SuDypHaBP7TerdKnKIIl0H5RLOXTLopYB/kT5sfuv0yJCaofHwigjUPCqnwnpVapVSHBRfCpNJwEP8AWUHMHKPTlCJKYntAfCLJz5v8iyp6bg/i5A5R8squo4VX9SnhVBVfZflHlwqUVT91nK/FuqqfSYZVD8I6vO8JsbPxZ/an2gp5ufsvyq1HKP2RVSH3RPtBflBBApggvwh/Sj2lKdVKF0ogZOV9lKy7SbCYX2RaHGUxlfw6Qw/yvl+yMtUVMuMLo8rpyf8ACNK9/wCFGRn2myUKT+Ey6aI5KDZCeoQECuo/t2gZNhSSV4ppXx/e0YXx8qFH5sB58mw/TeBb2nTlPZ7OMqc26XjTI/ZfHsmCz91yvjSApL3nYYKfoTfp581KdPJU6ZsyjRN2u6xZtTbc7cJzo96Iv71s1os9pTnsp0t3M9vGs2Gg6HUfQX2xvHsp2DuvpGo9lOttr1d/GiLRb3oftMam0PqnRP8AsL3sOp1RrgbracdkNjxrfQyITmxT2YI3ZNbKjugpwos6bTVepC9SFgiigggF63sLCwsLGoLGh9D7bp1mEGQQOrCwsLHeZWVnbz9Kwo/8Ewvf1L3aRomFkaG8/R+QoUWekqZWVFpZMMd5O5C8avNzYbsdhB3fdsLlYWFjai2beu/fGhqbsh3RH6nlfCoEW6mjlEbYqpPhdJWbOQuEwN87GLZgICjsXQpqOEdEhQnK96OmrCgTzbCeoOoT7fQaQU6jtxXkGwJEG3vXRqAThSos/chNZnLW+RezXynJYKLU+rT5Ur1abFg7WNTfEXHfcm8rKZ4XxtiVnRwUHT0okrpctf7b8rjscDWQVFn7gCpetv3pzpjRK+O7O21/jKm8xo6sDdnFsrI2pTU9hIWHTi8qf23XITaGvysMvjKkrA7D3pa/u86I3JG4+0DTllKi4a76H2H0veZa3uwtF+qqBut4U34HKIEoqU+22y3nSHXXRUyhApgG7Ckrpex1x2L6Z35uBdu29942799l9A2WH1B6vp74WU6zsx9Ayou9UqI3pUfQGXxjS5xZ9t6fojnCYYu+29P7L/6sMo7omz6gX2JC40Yi0J1K+Nvl2wFo0AeFBCanGvhZ0wpWH0QU5HbU2+WF1YRYxtZ1yuqmVACwzqTZ+6Z7U75CkJjhN4WXU0qbDved6SF8S4tKe4u1W9Npu3Gic9o6f9SqeF0UAWGliFF5KhSV8VBthc1aj2cwo0U7bjHpeVm0KVlQE3Gv0n1TfO3Nxri7iEbTphcnWB42p1wp1sm2G0YdSW0Y0O25CbZZY2n04a0qApwopTLHYxswnQ1i7M2ospt6WVJUapLHtpR2MaWUhe9P8tupo+hzqClOMaHTCU9a6deU7rHcQAp2GMhfEJ7YvA1+rQVP9l/N2sb4bcxbHaY0Y1Y1fp/bTOzKgqQoPYzqzpwnKdTYXhOoGzHZwp1MNj5XnZjWx7h/pMKSvlU34XI5v6TC/UceN6BKDzUdAfz2vTQwflGXqUyqvtcGrg2BPlUw4VAA/ZM0pjZiJu1IdMmE2doTtChBUUji0hDrpTAMEwD2YB+ypTCSSnrz4XSMcrqqkp/NOUaeKWRrbqqHhDrpb0UaKaWAlfw6WQJknJTtKcU9R8r4iTZsBAU0/E+V0UwD5VMZyV1kJqopWGpbCagQOfKrIEBM3y5VBNM1Kg1Z8LDkDKFMCF/D58oclAU0xymGOxqpZCk+U/kIBA1GHxY+yiR/Nyg5ckOqzzFqUw8KYK6h8TYEeE39lTWMcKkJuakR7Q/pQ9lVnlEqh/CpVZVZ4CpVBHtf+inH7dj9zaIK63alMUAP3Q6i0oywMuoPxbKDTKynJZl/xHkrLIgT7t1Fn8BdTsE3hAmGVPgCV7dGVSgBU5d0anyjV6wsr8ozJXWSzLq8DHtdTs3K9BRvyh/azpiunxZyunwm8It5s3hADCbQLAcJ1Nunxb2ozYt5sPVmeF1VZ8DedPtunuN2dD9pCYr0i2mbMEEEELG0WyidBRsSpsLE2JtHbNYaW2iie/dPsN/tnKzsfdP9Mzrb/qj/AP/EACsQAQACAgICAgICAgEFAQAAAAEAESExEEFRYSBxgZEwoUCx8FDB0eHxkP/aAAgBAQABPyH/APDAGKk3wzYMXHFP6QFq18LloLXxFtXWfipBawUpC6Ok+f7CPiM0yratS5GG3/JqJKlq+7ZY+kSgpGg7RYmfkSrNx4dxK3L+Qe1LWEX4ryxyIL/7Ph3C7fUlF2lr19Q9b8t1XCwFGkSgWschQhc7UuuxLIrH5TMPPa74C3EcBScUvbA+4u1GP534HmUNsSqqejv7hCgvlqJC3+h9R015KhSw8xuti4bBa77uWodPEbu6n/tSyj6SpZqLplfUhwMXb3HfeIn4VxcqKPX0mY2VseoLVHh5TPrPHFQ6xF//AAhoAzMuiYwnbtHdLQ9wMZ9mvuWkyKIrjbMejufH1P6xUGWpv1K4wdGyZZgezV5/xP70sEbgo+B4vi+xhE2bTOjgF6JWko5PmUMU2fEwGXmpRjm0DQNMaV9Qlk0U/ctWE2dwN64GpiHwzbAe5YK7f3GRqzUd2W6mJ9w4fqDD2Txa3iUmmTGEA/URSWQZVo9ToHxeGXSGvhX8Fp6OL7ynmJ/4xp2caQBu2U+gngAxwlh2VFpwD9yg8nFyxB6tnh7ZQ5tG0Vt8sOpapisTK3LLX2dsH8VWPcQFU0n0Fpn3miMG/wDxcdJfTEH/AJRmVC72y90XZmfZUxVbWtIxNFFIitbZS7jRFDjRa+JaPCspj1Cu4feeWX4R9WfSHwv+C/uflL4MOrjMjdS+qwvM+mY4OfUS1Tk7lHrcDpfCk/sw7fwQWPbCjruAt0JhRm8JgJxqEWqRl8OJzeiXelEPdArsR4/cwT/xif32DN9zykqoZFVnuBHd6rCZZQKT/U/w6g2eZZKNXmKx7laFsCo4NvljnCgZtWBbDgaJUwwHSaJkO7gFVDuGR2rqFN7BdmcNEyMpB8vlEG9/vP6UWK8QKiP/AOiUQU278xJUaL+wN/cp0UiMftWGLVBsrxLx0Xaijh9jAYS2iKG3ZLTM9kOmDBoqmIcv+BuDtuYqjHubwVEdHpmdwvWIORT2+YWMkcP2YeYIfufHqEFUwgBS/wB+L6P+xCdQvPuIuJZquXcEjaTJHXYxiGyKrbtiENk3DWlqYt5cDN2OBRsjpejRHCbueNPnt+Jm2/nb6StOWb3BJZiEpjZlJC570+8zAJTV9S36mKo1KC8vEZ5+KKzcLLf3GoIHl4iXMri1X1y22VNn8BuP9P5Oyoq46lArLV3U2Zt/wJd8oZMRFY4t8x8YM8FipYxK4yRh9IHRmLV3b3KrfHdjECup4GVuuXthqO+G+xmUFv8AaArGCISn7iylZg0OV/qIqeNhwSnWqLD+B42P0grTMzV9wRZuKN8Evub4b6QAI0CIvUDomtLqULdoHnic7ohB4SqiswgqQ3eGVKNsD8vmANhFlLBG+AhbpCYlWLcqVqCkPDxjuUZP4HincsdRZnoiXguPhETDwB3qJ4UJ/ultStQaTERWiGbTBfXAwm2B94ZzBNMSzZG1bxm4mE2cb5h1NDxLV6R7oau5hBpbHG8T4nwogaQr8y88UwSUW4a4buXxAzPT8NN3ApI/0cUYlauZZbgDyiU0wBwduKi/MTDN0tVcJtidjOvPNzb/AB1wdWYVm4XBMVJSbmQIaR3P9vCo/UeXH9aPKEGcQeED7cDaPCHLZO+VXpmbY7c8PmOZu4r+ALhlbdRb5EMzXGy5TFxr+pmZU0/fBN/HQ9TaTqGso+9kdGKXEup45lN1Hc344qmf3cGOybM/2wczf/CKAE0qBDHwGzuJCHg3MRYEAt3UzAYJuA5tVD9ODrOp6AS6hB6g3YE3puGJRd1Uqag3mCb0jOkuMwqc3OpmH6jvmyYhoiwfvK7b+JwL3NGuSJ2tFfJMruaXKpttgOWCXW2Io63AwRcOlPUuUalTS0I7Gp+BEgU6Sz64qIoJjtlrxap1DPt1FVbwxjqbjB7mdk/3Ohub+QWwA2y9GDzGmm5ozhhTphKos8OZvgMx6HRBOieiN6gM9DKMVE9R8MswQ8PBfG+oeOeiPhiXUyueGG4quYc5McwajUfwBRbUHJpFfqDTLbh5wqbZZCQELwt5/UHO6gcA7pgO5TxK4uR4sxA0IXSsHwLNKrmk9HGfDGaI17jTs/irlYvkFzwIM6gPqEUDMK6lr1DIcMsRrirRjthkuAFII4rIsGHe4w2HLH1DRH8qXz7jw1iGSVtJpFRStxB0hmKMQjTEvRH1P3PD/EfGnxKmENmJ1HDC5irBcNRKxmOmL6lrzZKrab1xomzP+6OitxYZuI9lxWSgrlNyUu7uGuD/AKpnP+3CRdgxcKLFJ9MY3LeJX8AIr4yvjKeHE+pFuXO4AnjjbialnwZ+egaygHE9N4Lnj7qALxuUKViBoQC67mKqmos2mZsxuaVQKI2hsvBWhklwNCIw6lijUVmqiHqeCaYpsP1wfVKeMq9Yvr+MogCFpcoSjuZqJRMzPeI6UQ4gHDf3MvME2y/FtHvjSe+e2e2PVBdkp44vfLekG5TLdks+Bw/wBGVK4uainfJhlr3xUrgU3MGjjlL+YAOWYE8CJEdxnCjcSVK4rk80W+vh1K+J8dEHMzL+FSpVQJUrjVWv3H9p5YZahnlhGLOpg4hXVVLxEI8FmgyvJmJzXFSuaxwnyHDqHCw+pcrjTNyoajnEpNtEs24lyqcQGauDEcEJtKlTuNvKCGZRZsqX0bjVZuJNcVz1CMwTM1wckYvxK+QSoCrnpL0xdpcpa9oBczbhjH0TFqWSpVxoVK4ChB3n1xl3Li+4kqBME9JdSyCiqc8PwZ3zXAy51EhjfwIGFRUFsMKgo9yoo4Tu57p6mRiIuURjIgDix1mIAIy14Vha/qVAZ+cxqTLmRfc7iPDwWgWZ9pa9fEzfNOHgOAigLh5SkpNSxmCXcAu5lqdT/wBqEPh7j7JibfqYg147nTHLMqgs4RaryndzcAHcZeFTJt7hyy30eJSWlkLGGaRM/B4IeJWYz24JUGyOJWODg4dQtQiHrpluFRqDcdyrh0jdKYJMeoDkVLlr8Jpmat1DJvcRGCeoZVWUQbEYGcCq2LbOwCNI7mvEYIO4ypVQPEYIXAMftHXKNRb5JcDENQMeo4Y3eTxOhJrR9xQ1BhXPqJiG4YbhlEyTJKltdR6oUeIynaiO8nhHFpgb3BsWAgev7TxabqZKAdQw3UWPiZ5muEyZjguapbcEWrIP1PcTzvqU8R0ox4QWiRGW5virOCB+pbrXCOSdkFJUqMd4iyphSPMpAzFGfU3Hc0e5VxyunzKZyP7lJ1h7is8eJ62vMIt3uWcweuDdeJggompk8JYnAa9s3B3Gan5HKrjzpO4R1HHUVSKHcpiLo6gW0QdTO8ViSCDG4x6SxiUqpf5pZom0rJkkW1S/S/mecks/cHavU1ikM3MTTHAYxrsdQwk2gZi8Blt6lMWomHzKzTLeAbGZyqMsdQhWkfgC4NYlOi5dyeIUcRtmUPoy6oRQF6m5fAy1aOMUazub3DZtR3cEo/EA6GmV23+qXMIJ7iZ0zCDW+GaDTWoiPuVbOqZZYevcfE3jWVRGhzBhD/ePTHqzUyuN4qM5nhwU1Ds/qLbBXFzXwGVxdmZpDOi5gnzEBeBpJS66lrqMPNHuWU8R0l+SxZkams8UqX3DUL9dy87GSLLGUm4Qhz1CBLxZ0UXWDMtc4ZNl0xXCUiyyvOPjf8N3wRIShMFIRISWy5UJu4mX0mzMY7PbGuo0bIZYDMcD/c6jDEXMoHhKwE7WOkayr3Ai5vyneIqGNyw86gSQbeooamPILtjSdEmTTETeedHBKuffI8g03ETrgJ3ExColMWgxG/6i8kGPpUKi+C2yXelRzBAhIRdILahQloUtloxuXi6hhphCXDB7G43WlxH2KILY6Iy6jMlVVJt4CV2w4cS/lhC6FE8ykQhVn4XpMeyLgfElmiVld7Y5LMR2wTEixMRTA3N61MGFrQ5ncwTUoCsz+0MNg7Jd3iLHl5iuaqjgaTe4ajB+Z4jDUELPki5mejKTlyxXXxRm9t9JRkzfN1qPu0tN1KmbjFfdRNFRM1DczeJ+K0zYL9Qc1xYCHuEc81eJiXiSzR8hCG88DqBZLTBuls9kWopnaW8RdVSoIXUq8HuNXiOs3lWOdVCuKblyuckK+0vqK69cCiRmewqLzFwUw5lbDD2SglRZk8xm5SfH1MROgQkyeWLbH4ks6Zi2n1MqGh3NQh+YpadIM/s5HVGjxLtP/wA4FxSzogmOnTU2Cyph3fHUv9IBXue5dTBlWxNmyWgNa0xMcxRjcoKfJEZWq7Il7vjCdPEXz+CZMgQO7vUbMBU2zKAF1GXmN+I/AIwW+RmVZnVDZjmrMSkw9Jr2+Ixk/wDhHcBcSr5R3zGFQmaNPogxZqWNdkrlcoVyr94DbTO4zDcL0mQolrRroZRDJURUQ1FWG5Vsvj3A8z7iEFPgYzFlQjuERcSrX90wdUpd/lwVzKqIqr1kaePzHUxw74sa3EwW4rs5mr7lRFncWbeJa/ZPy0bleIq1dRF9SkRUM+o7hHdVFVMmE8GogKx/tKgp+cwMpYT1CvHCujxNUypqHPNmOPqXmJZFTO8vBlKpRDy1AMGCFaLO0KpUdx2Nym9Cd+3UW5ZKngRWgV7lTBLxwXOxGpspfUFhGDieTrmVgUJaokXTBtzMx6J6heZSz3pnVS+aa6lHGHXFaHA06lSpVSufCMg1bqNXKk0DzKfWqW7ZT7GO/Qjw6ngmTH7E25J1xx6feKmBUcuOKDMFYgsHmGPMOyOSNr7mKZg2xDReIj0UxSzaAVcW2K8FMJvhmVLvcqXeoK+5LLDFn4iZ09wayzZH2zqEcM3PUYFmMeCO+AXmOJeqAjLzDIdBMoVMdhFDyIqHzFtyKROxFeHfUy6gymY41KbZb9cYJuBeonlyITLmVC474Q1MoIZY4MVG6Y1NeSND9Rywj28C6NxaK49pdMVsQfcwLir1BQrZZUHFR3LxCYsjJuVLdRtQZgp+VS4V2/1EH7LK+N41Lzc21P8AUqubnVv8z+yLjg3F1NTFuLf3wNEcuIQwy0bIysRJcMsYTV7uJiGYYi8vcTv4Bmbg9YdeWWL27Z3OuSJOuDUapUZXBMg6mRbwfBwY75VECo7ijjUDCsI5YnDO4OfubNampXDNQTqKsQRKyv1MnGuljotrY0xAtg5Jc9szPOUFRVwsMTTOosBH4q34HLqM6juKNVK5dDFiCWwfDL+TGpYUiNBMGK8QtFPFxd7al7IlvXiJRrqdzWmCyJyQlo3FYwjsyrh5Ncd8HDOvi5+LwR18BMGYjeZ0RAf9MtnP5mPDK81KQRax5j8wqpP9xVuIJZfwIK4+iY4yniX8S0rh+Bw/I8rw8XiPw098eu5q764zXqf3ADiEPTUEFmGVMI5g118RJnEFMG6Icp1FLT7ii+4rsPoQdtPhjKk+T/ER+e0ynqVWhgp5l5zNf3g2jKy5LLsiQe4O3fxJlZCWP0m+EaLCUnkf1wAz5QXsgLsX5IOWXqFrWI4bUxFyt9EswFf4PUIS/lsx3PaTAO4Lc7XqIUaErL757ngJHgtR4CYFtQ2yePqXSDU1nrp/7SiXiwLuqvJPwIlPf5jO2qltKY6lqjGxb/xNp3txMwOgVhuZoPYZUl3lFJ6YWsQI3GW8TJxW4Wgoz+EY+pvgAJeJEHTEw2WN3M8c3j3Bu4X3LCxb6m7jc6iotscf4RxuR1LfCvhCUbhW95uNZbhS4m5BQbqO2VwHuLbGuHWoFx8QLZYsqi4wn5Imx0alUve19wyHF4gBovOGUG1NXFcwUp2cHRuKNn84phGEq6B+eTJNo6fGZlH0KtRXgzFJmoo+ouq4q56ipjkuG4Z3rTMgh9xNVLoYd5lWjIQq6AfU6vHmeCZeXPG0LYH6gNocR6n+MSyh84UMGfMXJZ4FsWIcQKirEyUlYAqOiNncth5mC3csNyq+A8C1K/MaRNwr3GWZSZ1NLvMqxp9JRUh2Spw5Xhti7C678wa4Il1X3Kd4Itt+8TFD+4ppOI7gf6iXv6zGS9Opd37eiWHzxfCpxNiXf3Bhb4YS4dVHcxW4WJ9zEByYQeAL4yiMJS4zRBTX3L6ss9wf3E4dcVjcSDBTTUUuMrOQ2M67ueAwdrXzFIKIZ8o3AHsxFVVrZ8y6xuOMcGGeCWNYaBXepV/EAuPNRXUbpyl1hBNt8eSNMY+A3hmdX6hhN3ubBwpKVj3mXoRrlng9zPy4tZyS6Sy0dY1GAdmLii4FbGvUb9p9yqh3wIdhBUVrhAvREDXAtJaKFbNRUNMDPBEMFKSO6VdwFWcXLcFXkxLNCY7RWKuWz9GUUjuMFu4+FiWjQF8TB4Fsq627qLxUWaHzHIH9SzuUD5h4Zr8ws7DomCpx7JvqDhwEoFbdsdqVLw9wGr+uP7xFgdQdweYtE1Mz0nqWTy8w+nDwIOYrhF9YO7HUddwUNqOSffNw2XNnuMI64XPIjKZQwSMl61Knz7hR5QExECltebkAO4LpqVpaY7iqhmIxsjWA0d1Cjn+oT8lnRLl/1Nyq4EUw6oKJV55CYmlSzc2hq9JWrzvjZxUqdMrI4r4WeChnlG0tEfqUaKvMCmMCUY8sQh/sSxQweiXSx9RCn0m5gtg1rxDECHEB+8O4ojuXjjqEvEqOCXNbizCttvN8EvqBMWym4SxniqzMsoYxDK5v7QHbK1Ct7Y3NVw8lbYGUNV9oTZnu+P8AglyguXdp9zJzPlFu5gw0y6MS/tXU7xxEz81huLfBr4VzgMW31MkX9ou5cApjMV4ZVykxA1cGDQTvE2hx/wBobjBHzBVBs3L0r9Im43THTC1i7S8YlV4FgD6gs1NZkxU8CKrqVboSAAIDwTLV9RTqHg+HX8PY8URc834mZbT3KVLfuNN2/wBS6+pqbmoZhKl6zXBp5t9z3NmezMqcx9AiYUIzYNxArcUOZ7rhLB1iWquPCY84PzBdcI3qMadj/L1FwCLbB5YLZWYMaruK3cNzL7gVtrhXEiT7TU/SWWJS58RrEKtrfPcS6mampc9JlYXoxO5ioNTc/E8RG2sQKpDEtpZB/C8EXgnuBbChbF6lxeGk7IlI4iOF3BpmBDn3L2E0qp7d8H99/uUrMstm0Goekpi1AisIgIXzcFdQ3LrB/MtewlL+4jbBE5PifALmPuW6xBfzA9pWNRS9Qq6lnUC/iMNSwYh9kmR4dTG8LR8EJc53K/RMQdMCaNE18PuGG5WfJKO7g7PxxfqU5/qe2ZvXyPgS4EzgYlMdoZbXwR5al0KlaAzKN0fcSnkZV6it3C24qeGis9TDo1DL/wCZQ3mNta5DMW550TxBSZcw6WVBT6gXrc/8jHvv+Sqm2LWvk3XqY0J2LUtkl8ByPmXLxBzPaXFt4C5piwajbI5mEpmot83xhMzOEc7lV/Ceo8PVtND/ANkyS28Qy1yspVHuUdUx9wzL6gTNNPZ4uLc/Eqa5upuVCncumM0z6Q3PRrxwS2OC1S41H4eSLSX0zX8AS8VwLc4JcC0L7QscI70MrxVXTC1eClkqJvrRLm2DZRrK8hHNyosmXCds9I77CIAFrLXAbJkrizBepQhmOIWfERSOEltjpc7lTFwuIWsswAoZWWBW9CIjTuLSwsslMypyM02PO2WZL1PUuiXqCVBnkY5hE8fx+gDcDSbLBMXV0PXuV7F7LuHc4h9TA/B7EN+aF9zJ09tRb5D0ajCiym7ZhKxti2jJ4JXHXSd3EbOKUB+wXZw428jCzss9rlPSimmWK0s/ZidzZrFwnRhogOiuzqPK7UsKDwaRKjMVIdwTziAhdqw17g098Ti5R1mSxCFlczQGEy9RUl/yuEtPk+f5Mu2B5MrziT4JbUBXUcjpVy16+A7mgN9schRNO4TNC6mBOiYIHHKZJm2s8gUlZXNN/qYv1cBdiC5ov/Qx6AGy8PCkZgDDLt9yvYZXaYu/8ZRepPwMRpvEL7iypWkEXoLivpG4itsJQfugIoLhPqdsLUwDbuRBUDBXc88Tyj4XNe4/xixkU16xCGi/iItiz+/Eyh9PUuGNZX39R9gP3ARqr0S00YRQi7leWXdvPREL3x1ANmktSr9SyFp+p3jb4GS0sq/3KMgHNxWVKIfbMxwM6icnuUC0FpCMeqA9z64DbK8EsJaegKBhHIJQ7MrTC6qpg0bXI8TA7/phPdVwDtXWWKzEVsGNdZq7ZU3hzXj+I+Pdp4lJVTTQ6irtlOizslx0M2jzOEiLi2HU7vyqEhe3Cxbhoi9Q0TLXC6iBdQabiltcwgOjrhRXGk6SXW3YgBdanZbXEWJU23BHSO5lgIVUp4AFxpFNW6gd2EzVpMEu2Wa75YR+HUCLtL+iX9HCMX6RIVUR5F2eHMyGuVFpaV6+UQr3BkRNglUEolgiqg4V3QRWUgm+/U2G5aOa21FxKDqupWaiAXiEpfcFbWYqs5Y7bqZOILjrEUcbOSXMU9wVuxYxcCnJUsGiXXgJ6BHV4lZY5YDKxovOK64iNBFQO+O9ExnUsjqXLXufcir7QQUYJjd2m7R0uO2Y2xzsSDWdQCx1PsWU3gqxqezbBaI6b8zdDuIG+E9Hg+KaTRIjRNJVzoS81Do1BRmCeFjqVnM/IYb+oip4mX1JnOC2fUSNsUWkucdQ5+ZYu+2YVna4wkJbMVQopD9kdjOuYjCl32zEfvgYV4NAT+AKS27iMsiqWr3LbuIlQZSDKQRThFGyRWTWx7SWoPKWu4sXqothbbEVS1vuKoizwMpFBgzuP9IsIri0jqXtYg+YLMGM3uD7zLvfBwf4S+9i38FVEDpdsVRkYcD/AIhH5BPwn2J9z9z7H7n2P3L+SX8kt5JbyS/kn1cH2lfM+0r5gZZqC4T2JWSPT1BoeUTK+ZTzx+8+8+0+xL+SfYn2J9z9z7n7n2P3PufufYlfXw6/muWy3mW8z2T2p7mAcC4FXqKWN1MUaXEv9y2COD3z3xlaWy2X/wBFdRPDDLS8suf9Quotv/4f/wD/2gAMAwEAAgADAAAAEPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPMNMPPOMNPPPPOPMMPPODdOAzTwxwmigvljiwwwfB0/PKNmwytqXB49nxjk8rixiq9yzfOWv+ovC9RLBVkPGFCLE1Zq/qRedyjLrSpv7hMWeriHEAgLyo83Tpmu6fgbNDo2nnBkq7NgY9/k8y5ko57+WrFNOGitamT2uBHQUu2j+sHp+hGqS1abay/wB6c8zt34pts9BITRE6aFX3hiDDBYSir0aIKJES+UqUtWIPaBFb35agyVErpI/euCYRPlFL+91poSpQag/nc9K17n4e1VSpocJP1QTBLb9rtywOpNQ0+WRU3m13IPa1d9QFw03N9pM2uz/mX3rvkc02fh5dlbhY/Z8SmCIdzq4NBm1IgsNIH7PcyXZFIHuJYA4dnsbLJnXcJWdheQlN5FJY6MG9HLIbdMWmiYsn+U1f12nc0Ef8T/MipzFB8aHDTmwotzCNeiJcGd7BA+XH8OsO+II4fgL56YhPYNg2Kda74FweSfbK48J7hk717AYZSZ/86OKT9kb7bVuNOteOCZm5veL4v9+KE3blwXUaanOPzqTQDs2+puZXhL2OLhSgq6qINU60f41tpur9+rMA0+mn8cHarM45dYdce6IPY7PKLJV/9qwc6Qf391P9MfGI48rdMMv7rYtO4U9S8d3j76VVMfdpsHcUA4h6ZmPrjDARc5b0mPeOJuS7laeqX4tOM1sdlXNVxmNnf0uT7LlifF5MwLaEQYdQNoM+EcMGb/MH/No+7dv7XSpMTcDB0qZLxwYSLoe+lKYZta48NBxswzCibsJd6kUfMMJ5r4aPYgD3phK2i+O9Z+SPNbNsbc7fsZSglaIPuOoYaaSOs6Na4A/tdpqDjBbHPbtLrbbdqj8eecdvIpj2uEYPJbVRNKtuedi4IUy09dWROGtfe8PnWbMgNfKQZ5m+eHs448GM8LcMzAXt+ncVkUGLkECcZmBfpzZKdfM662ShaMmC/wAtOxBGyWF1/YjOw5V583N0Jja9I/8A2tKOcUgFx3XHYxuo6DzWrigevH0LjSqulRYK23Aq80vXzgIynw0o84wZas8pcIgUww4yg4r49poo4gfams8Ly71c9FmIIswoQhqYfPKPPPFPGTFXPPPPPNPKJMjHHPPPPPPPPPPPPPPPPPPPPPLPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPP//EACkRAQEBAAICAgEDAwUBAAAAAAEAESExEEFRYSAwcaGBkfFAYHDB8LH/2gAIAQMBAT8Q/wB/Z/pCfxfI2kkP4YxZN6jxng4u7PBC+I9K7aTO/I8EMXqOr1er147iO4ISek49+OouEp8HkiI6s4vV6vV6k+YjuYIJfGQy3KvBGYSkbtN8Cc75sshPBCaoJzrasjYWqzyCmkfiO6uYjzOa+7dnWfS2aOWrOrGvWURmVjyxvJL6ibH3DycHuM/DcvBsGc87AKspmAydMvOFkHvwr0iRsAc+7DvGVwTc/wA29BZsPi3RHiPi7j4g9IzB7fMh9vdsN+IcsiFIU53ne5h08/FkbdMu28ZCzW97uEi5+5iel/c7f/e2ktLf2Ozf7eEPj1YEgD9rTs0d/wC9gbR2wj7kyDYHch5z2Dm6xvmKMaL24JOBxcUcrYv2gdBwR8ezG8T+sADmQ1KX0nX1A11kCIyEh6jidmIkefKAL3KvDYPJc7XmZ4XTFwjglO+f8XNzMDTlIZHWxexl/cI089SzhvSYR2eM7kkWx4dnzvkWl2JVjFaaRhRDq5pARcOm1zi2ZOakdkeH/wC21uu3+JeV8NsW6X+IyX4lnpwlm8ibaR6Mt3nIZJp6sYJbqGdQHVwi3JUXTLYGurFcIPPhAt1lgDqCHQAjpwzHMmZV5Pe3NB7uOd/+pEi25JxGDb+5E1mDSeI9ox5nPVrncjJ1HLmwaxlwQ/cnm82mFe4m8dM7wmtBOpTY8Rw4yzLiXW14EKYRpSActyULoHEccoQl1t1lnJJxkAWB6JXbW+ZYnXnL3b4EItzYFQocwDOah+0h3piuUlcFkZ28Z33ITgiyDlzxvPYjjnaYk24Gy9bxIOC4qM8uXaOXFxWpWnCGXLxCPMOYm3EHRM1F5l3wLdslp3NyWhnu7UN5ILFtRIVtodyw7js28eMDbrqzNWG4oH9J9k6zOc8gsx4s3BuoPCzRWijnuzLPk67hjkeiUZ46lzHhliA78Y2jiq87b78DbrdyembnNlTOEcc9zCjxLcJekW+7N8aTr58CHmI1Kv4iZmSQy1J7kNbZ6ficRDHF0epBxjS9rIUR2yGY2XfJDjH0E1bJ7mjsteL1HEN5JM68DbgPd1AN26Deg8WahzYOsbw9Tzzd2eTk5vuxiwfUcAHu0NWyTtcOTmTgnjwYJdeY7sPXjVj323EjlnvEh6s2bEs7jRDhs+HqI4dTYDJ3myStLIx4SvPnY7y1uWJ8zzQRzyz3E4GT9TzMPE92zm3uRxzDbY8WDht3vyMPNy5IcA3cxmQbKBd8xe5eyXnZdJiZ84mbH1cOY3dyeM8PHWasw8PEOWRNlsxzE9LUPNgOuWUp8Fi46lHdl25lrLE/jvN34WNpwgzRg6Et7l2RaTg08HMpzZMJD3fZMsbPDHh+bb1Dn4Lvg8HkOOkIB+Uj18LpCkDhMD7hen6JHEg5nGG08gGyV3wGxxx4DbgU6k3qRPGTZ5DZE7tIfU97c5+Onfghy0LYy7bOdlvDzLe0Q3RI9xlIcZL3wJ0nfLPlHN4t/By3bM8b47QMsDZCR9xgS2MkLN1gcZFhOOLIWYXDqyzwZnVqeD6iQ9eBlssAtO7Vx1+JLJHSAMR3nB25Mw5lvnbvqHOLCCetiLZhwb3HNn4Jl93p72QJk6+fcz54QyjIbvmUeeWft3Esbrqci59T1l6knTLWvMj4JDmfxJYe5Vs9HDItum7zLzx+ZNvj1WEAcQHI2c+G7tgj6s97xKPNtln5b5DwOWeEgjJw4fJ4JjrZ+nkPkchHGcP2kz8D6mOo6smzm7s8BZZZerLOLLM8GvE9c+C2+EXxcvU/M+Pd68Mfi9R529bfGTD4z4knMkTsteDiOPDu19XN9d9EHsDi6Iw6BxGHDiFMOs7gyaX2uWol3chtQ6uPcsHEBI5Nm5nMpcwi5K/VpWd5ImHIcID6Fwt+7POL306uQfNt17YA9q2kHxADxOXI62cD3ID8RD9yzBnuQt8SV0fMj9Gw8NN4gHF29RC8hguBlbst23Jux80KOktjZAm82XGwvh7uGaA6y9myq632XFm28zbm3b27fdAdM8lyL1Fp8W/C+iP86P8AMj2fzjwazBEKzzadcZ/3YGeYGPArx/zr/wBG/wDJvol+Fp8Qxbs/pJWl6s5lVr+nv/C//8QAIREBAQEAAgMBAQEBAQEAAAAAAQARITEQIEEwUWFwQHH/2gAIAQIBAT8Q/wCN5ZDPttvpv4YID4fDMyePvj7fb75fDj5H+IfXPD6Mz5+32++G+figlWoZh1PfOybxG/bfGDl09N9k/JkJD8gyZAk87+NonnxYtbQxLknd5j6SvAcdZNte/XNnFidS/YA4uD4O3IgcXSXZm0m7xxeD6WUCAFz59w7Jt2iY4Q2DJyFzLKBFzmATEQXwuV0JeYzt6uoU6gSxhY8sHYXC0Q+wcXJaQtjjiefFh4gYcyDcpL+ejzBN5oBIJJnsy/8AmLpZT14BjghQYgaA9Wb4DPG+myTqU3buzI86wMVgK2HjLB3iOBHQQAQxAPFhALlYX9PbLEAlflyPMp+XYFvPDuAdwX239bD+2D9h/GU++PvsIziN219ktmD8Fm2cz/cpGtw8WHcPuBht8bDPPs+WcIeiT9u75cHgYeBO1pbDtlxDPnfJKFsXskftlMbd0hvis6vu3Awvg3biGJUNxMeG3JPpLny3ZmpRk7nsgy4uep+HLzYcscxJMt9GXwsOPCkx43xvnuOmy5l4uEInPjuTOYYs9DdYy0Dghx4zxlkYNNIW0Zcj0IeN9CrGCyGkMPY6Rw8fS6e+TMeiy3q6+rbziOeGDzvocvhivlraywfdFhjDjjbcO7/FzBnnvzvhnUeD1bfDBh0jPHceDznkNYMu/dPCbdLpFnjIX2f1DS/j03+e/SGH6lvhrAz13wx+bI/I/qP6sDw83Xkdk+kLf6h39Fz030eYM85ZnVyg/JcksTZ57jwtu+Nuvz7H5JZ45nvx/i74yLNmxMz++Hv9vvgZ1YdwWTAEuW3LqP0Y7lhx7pscOX3weT23w8xxZrvnfTfAjn9VS5YM8NxHk8o7ddw7+K2bHHFz+mHdn8j8R+5P+R7ZcW/+BPwZti2LfTbb7b438QZ5PP38D0TYx9sz03xp1aWPGLE8gI4a2nVp1I9wj1KnfG0sQjGsfLTu3eo8s5jxddSGSL+UGYSGkEDpk1jA37Z3HFk3ZCDXmADbrZO8suvphZZYWF3Y7g5sLi03qAsPGFhYWHViwsPfGx/tj/bP6n+t/rGnc/7cxucTp3f6x/Sz+rP6sf7Y2P7vN2uv+Rf/xAArEAEAAgICAgICAgMAAwEBAQABABEhMUFRYXEQgZGhILHB0eFA8PEwgFD/2gAIAQEAAT8Q/wD7ur/y6+af4VH+Ff8A4kqMf51UqV/LXHACMFIZJHQeYwCzm1YdwFlbNP8AAYGcvQidK0V4Pg+GNQVQEehStfD46J+jAk7Pm5fxxD5+U0O2VnKKui7v1Kp1gOl8eP8A8D4dR/kRYR/iLR2taIlGI5idevEslnOR16Ic17tF/qIKcy/4DDM7E7TA/wC4ioInDGdbM2g8e4ghalfsTmbpYhv2/wBfwARbR3GjWBGj9dEA2Wlsyrp1AdwXb6p2Ta0R69q7zW4OYqgNxxzKR4is2UBFQSymol2jKq9l8dQ1UaRk+OjHwgAVWgI5fGR4+Kus0H4QaM9q7+Sa+ElfzIPipU0Fl+DxFkWkufJcsPByKX5gdAwuw7U/zESNdtdru5dxXGhfJG1PWl1lTqFoGoTTz7heqhs8oFHlftXarjwQQ0VeWYYSiAml0+ZladDp4O4dQWG5c3EelHCN2cQhg0pLf6y4QrTgPEYBGzgU98zOkM25PfqOWm0wPRXiVzBQ5b6dH9y3D07uSDeDnb7f9Q56g6E5YcuLoNhcYf1AikGIDeh6CCXt1x7h6CqnDlH+ZeihIIcnTBI/OsHllK1Z30HREhXXjdnklVBbFMPr5WDN/D/IjqV8PybDsf3FF8meT3FRRRo9QUbGmB16Zma7hJ5JzY3L5XumG5DuJysbHSatIZato/3KV2lEYLdSttsDsuali+mMmrjKqUpOKYs0b1td35ifdHDt16mXQJ/MHAEM+oeC4HEtq4yXm17aSz5RmZp2xjMBJbgW4aegvrV1FKC3/tNcgGg5COAimAZLUyzEEMZdTO9SgYLzXbDIqFnD7hmGrIuy/wCo2rA74JHCChXH4h8Ny3UBlTX8AgmhYLJyn7hfdJQZTBcn3Df7HxrjyxGOoALlqPMJIY0DoMSoeEbniE4q6xAtmgjmz/kdaUxvgLgJG2H8wFK2FxjU8vL+5VMzw/qDELLVAXmBS3RO3j6IyEo8K8pmTAHvmXCo8ziL0h9C4irhdT3SayEH8ow4VUPJUK/gUrXEo9hkTPA4LFQ3AwzsyRBbAC3ECk2sYwWOGpywat4AOAjIkyW81LH3U/omfb6jpr8iA8PvMUcW+6nb9SR6fkn/AGP4DRBa3Bb2y3tgDn8p7flFr/uMQC0DddzCIIoOAvRE50fKZCUkd8ofGcFrc9uCUtoNp6IxK5+HRCEW1+VkSKbr/cFXrLf9Sq9H9yosQ4wmP+ClyGl3QZqUUIo/uNUSjVYrPMKwW0PbQSh4N1O1zCduBfTcoKzq/iCO0yD1R/2ER6WL7zBgetMWrd2f1LKzvfW5adtyHCTWFYCDs5lPNyuwqN3eIC5RacXWJ4WtPR/E+H+V/wArdMtoCZU+pQyAKeFZnG7tcJ3j8HuFANT/AF3iASYi5Dr3K/s5KwFRbAGh3S8ytwWTID+4r3IiGzzK8k2TDCEjdfhcpyGNLN1XUQQXjMJw3xKIuKPKOpSouobsO/FR+oXpBVoSvkVNqvJOZZDd78dBKknFHS/3mCKBzGQ4qET6ayxVv3GpkXuE8n1DVMg4Pv8A5DFEdHS7PTGpN1ehXmeywC+B6iRAEvzzDnGXeF+PMOgyDd1XE1P2DA9K9R2tBbx8Ex8LH+J8XH4BVSpaCNq3sLY/DcqOiojE3lr7JStEcAXCJBsnLy7ZeCX2Mnk6lxfasrrdLNHzEd0qPkcPUVoDYkRke130PEYpiNLMjggVo26iCNAI2qLHwMDqqm76mWCjSvqWuAdlka61tYrdLY9MRoqWrHJpLHqKpVtcsDB/Qjay2XOvcTQvRM1Slt79evg0iJyRyqBQaIorAwXp7jXJXSQnspddIctlB6P4b/jUT4GPxl6rksBSAm1a5CZfV6iJP3SypXqKH8zLeyW/tK1DhwehF6BtgAFQlcZ0MtP0OpXxWJUB4BkY1rQ5VOGa75l0y4Q4S4QkSvHylTiUAwVGa0HGJUDEp6+Afllb1zEL5af5kqJ84bfZ1KXg0QMwTNRGoPFtBEYGsm3x0IeTNrcRdkQxE0n5+MQWolMSzXiJrWmIRKEEA2JvuWMVmGZLfBNgXeqisDBhG7HDxGVo4voqO6MzNobrlltGOgnN9TBjlPojiWOFsrOdEYkK8yzZRFDAP6lF6OOSw88nErhSyxWDz8LlU/uEQOiXJNNPj5rEPgYbm0qEa7eIYsBRYBxLGtxUE4RKNPiMoEfPwSXb+kVRbqJiM24G1leOO+WBHMOuY7THJgBqP3MPhRi+4lFf6JtdoFZCtwF4WZuCDdz3A3Y45VxCbq/LiM4ZcrA6PomdvJ0RDhfYipgHmJdBVy+Aw1cRBG1KOjsDCzRAKLWB6hvDteCtsM8PURk6riVmqmDjfFeIrwU6OfgzK+SGV+Cq5g4cdMG2axpjLFqWDZmAwHSNSu+iYkqEuXiP3MYFyqgzUsA7jCWoOIYLmhWA44Nxmw0ENa5lvFw+Aa5gvQxwQtOXqIAG7LlBPuY2qyS52MSBFeojQajV3v4dh4lL3ayOElf3YvFn5lwYrR1CNbCDYaZgaq/cVzqEVLjUW5tHXwbiVFU38rjs6gHbp3MK/gwuB1BvTClNO+YuyOajfMtAXgwTBg1bLDKB6Agr6ozQ3ifrwLZlLiAXahLlez9McFmuIC2xF6K/tGYKTcBI5dxA1P3Ph0WhAzQoTuNQNBKVmTwPE9t1AWhM1Ksh+/K+LxHUMMXHxXiPqBNsZmSPRlO+SKQQXrcQUNwIB2VBE4HIzNstqVoqM8KrnU5hsfuJ+/wqMV90Iqs3FC/UIuZpwkYWNsD66QxiECmUuJY9xedRyr5jC3Li6JujqWybuYlLQUNsLIXN7hCdDUR0kKn3KfbCZRKZcv4IPxcq6gruYEuao6+MnMuF5lKN6fcqy+ZTGECZLSmpkyxfUIKPmNBrctIGY6QeCO/YQ4lq4qR+VcLy4II5XUGu5m4yzuUr0lEG6VA0djKoCJNDd6mYdLUBt7hTcah+FIrluHRqftR4IRoPLG5e4Fy0iXGG4/FzxhysFoL6uIfuuoYWsRGoyrlu4KuoAhkWW/ECkYcHwBDACm5UIkmDMdArtlKg7bibeZhTuMxHFO5zAIdjpJkGznzCWHWO40bAeIkYZdheUTQEI3VG2KDRxBYJhmVpwM5TldsIwPIiioRqi8eYxSFEChbq4puqjN3h34gALYNrMRURdENNbOOosMxM/A7j4hq9IeAcHUXNtwJm5ajDB5GJoH9sQMvcxKKX7cEqDzwf5l5D3KQQDFRJNg/ce3ocEPZATPcVslhcHU4g8tlfiOhVbBMS4d9Ddx7cBx4jUDAwEVvZF3Fp7jUGBogRgDWuoKfS6im1uMY/ZisHBcXAtZUZE30jYszFQ569R523JMVVRT0/xlqtbf4jMRqENnmFhp2Japl26l0p9EJbGBwPMMiCrxMwOa44PcK6Vu+D1Mq1uJUu6BtiKOCgm8FjzuVhRDqdJl2vxRTkFmUXK0GDXmGwqYuI5lH5hBS/U5DgO0Q3P8TIL/EbFG4Y3FcoWdEvSuDEYkSjdn4iUq2xHZiAgbRUtXMMRf4gmt+4LvhxMToaCZirillzExQYYsnS6gVB7WbB+oqxaZ/TD2YMyYZ6n7Y8LJtDUAuV1gPD8QzuVUHnCGAIhyodsCoCo4LOSajAjg0bfCXuPRMt1inCUbSERmkPcs4WperD2TjNHG/isR+CMJXyCYJrn3CVCJKirAsV/vNkEoC/wJW6OJYmB5jRkJGOXHDLOeZSui/Fkbi1BADTmGgomu5XTYvqAedGjzBU7CJXEfgQdHcvBW0niWUeSUNYy1eJkdW6jEA2q5ioeyW86eYKXo1c3grpTiXxUvHMzl3+pSSNEAXQy/qBhdEKaP5uPzcqBmai/LNeJXxT1cu5fiKNiQQ5/MxCBBsajsiFG2X7SL5jpfwk66IrynXcs9W4g1ruq6jRDqAKpkwVRWorPolHwmOTT5xaO6U9yhDwijHkYA1kqCR1jCzMWeJdetZTVXUzDxBz8i/qZpzlgCQwUWsLEG9Qju7YWIO5josRloK9QHgrPK/EUcMCVmBRFuOD4IAyH7gf/WVTB0XqUi4wX1Eea+pRX+EpqNdxN/6RWVqFXzxUw07yYxC6HMtXYKiNWi4vmNJTqLBp4lziYx8doV0Wg9EXuYEL2JxmtwAUagMiIBenaPuF3AINEAGtnEDmMlVCIDcRz9JDartmMouwRjWjzLa/wlDk54YLxR3IIQ8PzKPN7in+mPAYKanqMW5UfECJRA5gWxKIEWx/BNKPthuFuGvMoUoVKmQywgrHSK8ynpecQjK/BMk0eohdq+Z1V+J2kONUM0+2D7X5nZy9wow5S2X+5czcQ5ynnAd2+pQ2HzBan1Cva4O6SC8j2TiQHAR9S5gr3AWCvDFkLGNTiVzBA+Lr5RnEu6ImKiXM6CcD4OOICqh6IplMteZTG2DTFWUzOrhJGWsylbrxBXCvmaBSvUasoeIPmFWaAKi4BwiMFlxKmbuIFofEcwr4GMIkYCCmlIDm+5yhKvUBi5lkUoqVW46iZSPwYmIblXKLINl3xO1RVazN7lbiUahBeKjkZsv4isYji6oNsoKMIncYLjhfaWQaIy1NZtDHTGWZOoky/cH0MtWURDR+YocCUYmDZccuou4gahDRlFSom1bgW5h1ZFYeJcW8E0xm05iqArKjVUxgtEcSowLWIXhCaU5MQAHMHkPMTOj0i+w8hxEVeL8Rqpc+oDOdRHeeZZ5tYm8ZLAnEOjaoTRY5xn3ByWO4vTEJgrkShlbRyuZyzHxuC23LIWPhybirhplMDZmC5VMSPMQMsxBrUtZyMqyGWYvHwMhKwVDDcE7lOagSml9SiUo5jetTiJvCwjnkENReNHHcJ2XHtdmKFQAlGgLSX4LNQL5haXcwh4mlFZrKvcyNkFMWeoKAobInOpm9EHmIEo52hqYXZgVmIadqKOTUI3DcqsEcZmlzULbcMsG5gZmSUiXaWmMzJXKIcGyOGCGOZc5olVwlNW2UpGYSdoFQDfsjQ51w6g3Go7yK8wdlkcxSUITfPmCS07dwSMDQZlAHvuKubmEYDbG42QuovQzsNQQq2Fy4KywcFqHhkNrUzpGzSxLtlSvP9pHTpEtYHmKqnUsTfEGmHcQy/oQhmDKyUQgQLhBaRUA4WYKhNDiOqOZTcAbl21hiIbdTBK+CXyB1zzykOQV3w/aWW3htHcwuEg6gLFUIqN6YEcGo0vEVoXRVxqixtNwBDaFlD02EiLBrF0VcTdvtzAUSyX0odbmKNanPFTwUOfp1KaMIEqVmANCxYtuPLEr6gVwmWokUJP3QR7Q3DeZor4OcQ15RhRzhIMC2+yK8srMC6/uO9UQawIqaXzEoCniPHBeQwwlcBlqt+rGXwhu3R+Jnfkl3lU3YWwJRsVXJKRjOpkS/asQ2WhVXDPRkiVTzggrahWXETJmPw5wbYxpVe4MhwylxYi2UyxiU3DOlwCxgWSTnUDdnEeAwFrMED5TK12ylQZiLExImCEsf38EbXDUKtSuTMinFwQGPyzA2nXZuVixwaMtsPd4/MbbVMAv9weFO5gFjEXEOUJmzR4mewvDCGwUxZFqQN2txW0ZmKSnmokOVnYhUVOcXEQpLSuJQihYXQd5lzRnZYYYVrFDyhadPJiQULuLbXgga2hP6SMBM3HuaQ2g5nmKiApHKcRUQPpj2CjN4EG1fIqqFqArm4+d6DH2h7lRQQzhmK7ifF2iG4ZESmO6IAW4i4mPwwxZErqRAR1HJFDMtDQbbjrgxFMVi28x8XqrgVLtJnNFeYwqKTMpFT+J+ZLBTRFNDS0uAwCBXHZIMBP2JW1U4bVFp6cLiMLZu5YOt7blq0se5a3mth5js0XDfMIR3DuHMF2dwbGBicetOuYopEouMA9W4qlWLl4CFu0o4hldwi2AJa8RtCpVZYKUjDcylLjNlqXhYB+5xAKTS1Y8GMcgeSUtLmHoxCt8EsBnFlxi6LlWdgydRMRyPylkphiFyCurhiBoYzAICvc6OO5mU2jQRn6i3aZrpLcBaCHDFLQPpuEMhGgYz3LVXtSgJovS8ZlQbkBSIewYsfEcKOoMA1HyI9AbIgnKxDigGnQES0sKKBLmpFc2EMZcwibtgrDuKncQYVBRRDBDm+/hF1CdkrlILgsN6YmH9y8VDEzhitELZSUFVYzECXFXAgc735gFomLD4YV7R5xucRvsZQSmyreIEXYUKMA83g8S2azMarGxmCm1CtUMGyNzsULDAZzHpLZ1PD1DmC51M4ZMNQj4W5Qol5vUwOGI/vvg0wlu0bMrEJ6hcDmb5S6O5kum4grwi/uUqYdrKArcIQpvt0xY2V7mFW9xzGeUxF3A0gB7iAuMcsSnJPzM3cLq/7jKMJOwhFpxE0DJqIwWs3EtsqQqbnCnqKUpOIqi7WDt2K5/eWMFy9E10rCDl7YPEBxCxx4j5LwsNotTqZSMSxwkRlXlXiZdMsctClaVzX3DAghu4iws5IyhdsA2AeepbYxMFV9JZAI0ow6DQbOYpLH3LxDLHiZcWm4WB8wIVZdEDcYa5jkuW4gty9RuFV6I5dnccNDcC7zBTUvM23iIJZ8AseifuUBcqaJqEAiUpLXQZmGFGMSU1moNNBuLONzEXIFTFRULDMMhoviewTBFhr7S47YYi5eKl5RupjgF2m1Ssdxe8StbRGeYPtuIX5oYCV4L2eIVKF00g4XWqal03j+5UiysTFMdK2ynlgKwthdO4xpLtrpiHwdy5nqInJzBgB1vzGvC/UWbgl1DcWyA5jZYVERjCSpRDEu5uNdGKooSNrKKYnCKB7hwuZA1uNxi2svSxGqdRFywplpFGXcsWrFC8TSiZe1iAgmWAUP7jSGVpJXAbWxxMKDuqyTA2KoZVrAu5u+bvioceOcrqIKZ8IqSzG53XEY1gP6Y5KrheY6Qn5DKgMtixPMUgu21yzedJcEWYIICal4eyLjaW55idxXP6mjg6ILY7ge0U7YFxfg+Mlo1GVg0jJL4W2XzEANZuO7JurlYa3L+yZJedU9Ri67z5JVupWZoqEC6gDozHarXRz1FWFQbbNlOInSsHNtkYBV5eYCIJsqql04cjqWTDiK8lYqLu4eYRPJWDJ9xDIJku5YKT3IjDGvgiAZVsY11FctYv3EC+Yyq2LVwpS6auA1bki91/qFu1GCxdTIuVbcRLuoKRfi5uJcNS15gulx2QBPB15jSCmg2SpaMqn5tYdHwEq5VuJiCFIl4rT8yhdbO9pBS6wPM2wW6XVBXTMAyHDuWoyQVSHm2lirzxAqLuO5ZTlXiOtqlDNuYG+fYhN4GFYYoo8SrmvgYqVJxmDK8iW+oqATiiOIKgLuUJrHjcaqKImfk+FXEApfkBr4w7WaqXiVFt5IsLxZB+pTPaAUQyO45EWREYzBPEoJVqABNmmAGKzhlQ45eoF/OgDH3HX0BV/UppU9RTi8TAubgpZ3MBVxYHnCw0zy9zFBpUtr1K5Gc+YdVB4dxAsGLOJWxha1LCxxbzKeG5XMQrW4GIKgWqLKRJTEdQMSm8EG/1TWjKriE3asu4uRX3LQa3H4ILSCMnGxeI6LztlW0LhwIZPsQVcHm5c02NVBSu/DAEB3VrqIxB7N1K0oY0CX6ed4ECBGl1aRmS7cjQYrbCqrghZ6IiyAVuWsxSsLDa8xhwypjdi5hkeYm2rg8HMHdnhiYEUdzKYtI8RXfxTyQWGg2kbi13fd/UVV8RZ+5c7DhKWOGuYhYAbtmAjMfpL3yrDkgRz6GH7lukaVcq733ECU/tiygqSzVY4EGcyvlFwXAjSD0bi1uoltGoqaNsXO7g2gkAbABVnMVjoTdYiC3SiYqZKozCsh8x2LDqAFW28sKrjr/2lWFRmBapvzGA9xSKJzubMVctTWamYRCnllLUS6mSWgYpAYlY4kd47lp5FRLwCLx3CAx5Ixkp3AtLhJEKavUQrLmsYg2jhfAfDL+xP3FktXNEgTZ3lIyy5hvRYIKHepUA5ZxxMlpIlhgdcy8G+K1H5x2z4luahbmoW+8zdWoNwF1xkcLm4pucsRDjaLkzqIKt8xISdwdSlg5lc7YUCLxhhcjsxeCYlbX6lBNq8MSshBqXF8ELRgtoCoWaHBWSVElpnxEGoSlVK7hNg5NXMizwiA1m9xWgXcE1wSkpT3/mVrFiw4SACAXnWRiVSkxGDSZmIcvLxLFlpMghW7i16SwbacEQK03aZYZbYqJVLZbCqdyhUJ7+UVEqKjCvJ8wpmZmQrPMUs6zLjotcELEXsAlVgtfqBRKauOr5z1Rtgq847g4c7WAX2T58RzVvQ9REq7jPBORoj02oauUmcuPECuhmICIhdxga5IKTK5l1Kj+YYQEauKBtMnyJLb8VFKXzKsm3hwzGxzkgpkU4gcJnPbxKGot5rmbHfD0yi5H7lxXgcShTZFOyLQVZFnqoiwLy+4owGIjDGTtovSLat2x4ioINxaEw1cWrRFHEWsks5rEs+4q1cd2kDuVA3ipltLwMBg7gFLyzRgqLgXpKEM1E3isQrWgD6meMajtiVWVNs3LivtDQVGFWU0vUxr18bxA4O5ig0zcYB0sQx8LlqkpgiRSTKBiIjC0uUYqNdZgM6wmX89VEE9rSBQPMuimH7hvIVC/ETIxEjdhzDNV0PyMDTFw3RDZhrcyNepUpqDLu4Likjn59xFUlwRrB4lt7iRQCFC9kLMsncVTA4hleW8dERc+orlWU+2Aq7GSMwPqXpVsHaDBiCw6jljUuikAUEdoxEeGRy9xWmZZWq5lXvV3GYW6iPF1sjfxu6iSUolMYuK8QFG4ZSo4j/wBkA4MMuxA1FXL8vMZRyO4sI0MMKYbSlqtXL+4BhLmomGUyVjDZ4OO4z3XQlnB9wqu7YtrqprRWqqvXEqpTOwYoaEEssaJhRMy64xBXAIhWahGx4JawU5JfO2GI2A9vcwD7e4lHliKKX4gb902sYG5iXI4KYQ24bgHAKMzPEFsGMN529Qba4MxgBxMpGi4Gb5xuHOtQbRls1LBL1lOGPzEjTcNl2ILLAUkTzS+5cuieWW1ZqDcyiWi2+EbEq7IuhUzxPc3tjM1WagTG3mGlEKXCJfEKWZuXUFmDnFuRsjUZFFidRGl2u4bmQuYKOIYXMd8zJ5W+DsYlGC7ONxHaTRMQVkzK1jhg8txDioIZzNbhRubRK4uyMWeGIwYsx3KAEKltSrlQF1OZ1AVRrqNKqbF/6VLRv/0CKm2YJtuXwy4LcykuXoSuYjBMywNgqo1Leqn7QM+oM6uLQyv1ErmvB4lYuC5xfUvMBWOjysdqvjiXlGYll1yTBShruOzwhuDOI6M+pn+JUwaZkQxFR4MIL2Ax0SNMk2F8ROuIYYg6hfREZzy7fRBw67vWUmZpoMcMMg8zMRVaCJiLXgiFDQ9fFYiojbEoOFGYGwG+yKizZLSzKvmBXnmIB3L0agbcXLATACaJsqcwwHuYjgI/AZIDNsTkuzuGYU+ZNL4libecR5MpGBXCooLlzn4yt8jhlU09ldxxe5TiWgFbEpIZUrAHSBqMW7Q8AfUsQ72auFGmFyDK1VDQ0SrWqbO7m+0cYCOyOi3yXmUNO4vwITOaYVRqWI5cnEsVwVLxDFeJnkm/hUJeb4CGYXLMC4EWvENnv4GXmCC+Y7YmmXnHMawGtx1cSs1FaHEq0jh+MPmMoIOmHtjIHTi4qMFMiYSDIqG9BYqcjvkwtmCxtArUFndYqEYQ0VuOzat2oWhYdTdjgSxhZKz/AAJYGNyt5LinDYw8wiVXYcSoMM9jsiJtX9QThmEqLglp8eJlHLMPt8E2zTBzKJibIb+AMz1hh+Qbhhb6jomKd9mBmU3RFfqImnws+LrBKcEaQS1zeJQDtF5fUc1AqiKlo14ilnOoigB4nBWZz/gMqBeDcrQAcrLAu4FijzEdbVnmDWoOQznqKwBfgBT4l6FHYXBHN8tX6ZhialQJWZogTp18mGJfwNlRKnHw8zJlWxxLx8cDDJHUDT3w9wqjvMDaSVdRWCIOmoY0p7lHI2cyk7MmBww2Vwol2Kg4YYvEwi7XRGPyRl56+AgW1A7Q+8wtQAY6RWKbiG6VfiCZZ5DfowL5UvFxHRTOGCoMXqMCLbTHshSzbLyIQHTD7hkWGaMymIRgNwlQBHfxUNy6cTcyRbPgMTUMs59R3/EGcS+uTDukY3LDa8So4gbOiXIwAuCyQWwomDLf6RoS+Xtl6cYgKS2/EYUFV2sDjHwjouC6y4HLA0Q4XB+IGcuItCRbNaLllEEeJkL5LZvygpFDVVMXQYNhHrYttD/mY4R4EsKi0rmKsOZmzsKxfHmM7kxwtN/Nyvkfgi/F1Lx/A6huYhq5dPFG2UfaYfhAspiClq6QH1AhiUNFinW9JXsWW1R7K29syqXc2BDjEOzLF2IiwLM8AeW5YUA4CFqomKNwQuFim/UdpOdEvK7ViDMBlpzR45hSEuTXp4hKyrKcL/wykRml5SpQxKwlY5Li8v1GRbtcwGA3H+aS5c3/AAfnb4fV9wLcBmQNV3FZSiRu2U8XFS1yp0wFN3f/AGZ4rvKqoWYviXxINZGKZZ4ly3i6gAtaIq6MSrKw8RlE075lZ3iCsKeY+W+4Eba6lAdQOEw1HLHXBi1gVpggy6K+HF7gaolmDk7ffiEM3A2378SwEWjlmRrDmuIbCUTnMdxxmPSceXK+KnHw/BHX8aiEA3FZKB33KcXDeOYOkIOV3FpAr3cVVhYxHHcuUSoib4VIWjLNTyCtTHo0Or1N729XG0xiBLWIjcMwAdEcZYKC6sLMtR9whBz5jr3ituw+Id5PmiQsMNiH6mQsFoZa4j3hhBqvXUTVEENKIS2wb7QABXZmESFjL1cYkwUeKl8C6dpt4d7IxOklSvipUCVKlSrgABV0TP6N331/uA23F+h4QIwBtleVmQ5eYivVxw0s3EQLU2zKWVzLKXYwWMitibiXItd9SrWPUCnaKEUwW+BwRSpl8xYKt3C1m+4UUTDPyVFSxsgkyE5Ihg2DoLtsNSkdw2yxwtN6V75gAxrQ2yn4Wy9hbCO5zcQuIYzLaVFWcTNydRw4HplGRZVm3rCUAzkBb+o5TB2z9IPFDqkQ9gauNik3en5hN4dXX+qLLIbw28ENYblfpl+S07uOGZBjUv8AEW7aGjUtRdhzC27issJfFxXMDn6iEAlLw3zHdwoiC+T1MEKhErlcFUJiWMY9sC2tS1CUzBeBOp3CuGXQoTsIicxzhxUyJ41zc5TkMnuMRmjUfYLl+qhlIXuo5yq8zB5dQB4gD4A2pfTKC4h6h9sOagwqmmvEQgwLsbjoE2WcHxn4MsFUh7RK736tlCtM4pBjwIF4uJANwpAq8s27EyItdaCcqr+NxAM5m0bBhl8yiheA8SzXiMPEFiur8xBgxg7lhwYoZRmnF9TKwFKqZXGDYBFNagGfxgBtaNBSwU1MpdZ7Jhr99RXx9omuPwYmZYgxW3uKPNNwUCUKIzDKKO5gJbkQjm2Gnx8Uvao9iETiXABDTEV4/CMwpeRNXEKFPRqcEHggZFOkjZDG2Nm48i4sCojMDRqVdsUt6NqsU/gJd7mBhke5VDXuypW5RDuWAsGjlmJoAKlhhlZar4gsDc0HibFuLjbJbxAnMCRQNxHULMy6eppzGMVGJ5csb4jqcxt3bKAWB1WYAQsyjFsQ90Ze4Cu0au5VaaYAU6EHIU1L7Mi2QZMIz5IbTphuLgLhG9Ql2IY2TGNWaWSlLvSljAznPEa+6eWoV0BQXTELkQDBcXmL1iuJgrrlJSTSLvcQFSsyBBlXLBVfEQBsNAwWUObWXGJMngQAnZfMb7QsqwQhojbvuWreOYi60l5yxDzbo/cvAHRbeicBEUOoTHqBbMSWeIroKIq31BK6L5NS8uiWXk6NsG5St+ZTYeItYhq5dYZitZIk4ZEFFJbUsuYI66Hej/cZ3nbddTgEaLTEUtIOkjo0FWvpEBHyGoHU6YphR5GuWZwm/LLhJsXtIECmyhuBobVtGEilCXpgVRHsyi4w8zTC5DXsj4ol4dGOm4C1zhPEGydQyY3L40I6kbNZXEcMCUynZYtTCRSqxzEoaWFSMVLbhCq2ORW40o53AFpqUK2qEQXDoJTY6iJsqYVdkrEtjzLVfEpl2QFZTuuGOWCxaOiOlDf1/wBiqzfmCi5dQAmi9RyNNQ3nLZVyta5V3XUO00TXyHO2UoKiBYXMAAHoilQmK6eJa+itjiUu+WWFMPUyeja45ML1fMRlLnpDOaru41DqaPHwukVZgc3rEUpiYJzOFTVplMMRtdlSvmTc0sqo4V8IHMW0MEzwvrkojq02uHmB1UNDsiJjiLBTEohh1LJ2GXAOTMGzNmT4jc1njLFwYIFVSnPcbW9xNAsfMS0jIS7eJiOhJEC8HaJfaAzFWy1HMFUDQfSMdyOvEugNGhjNLT1Gtm1WmGVqLF6jbOpzFrnUKls8w1i0yhCspoXMaxUTiVEl4l3RBt9RlhxGMc6jxGXHiJmLfxlEph3KKXeooC4agkTREBkay1ttjevMLgt4h0UvqXwsF7gOxRqEvbzRASHMcrGin5RXTuUDOKigO5oZCx0EwDZHTy5gSjdVQcjM0pedFygAt4CGlcQvzDzM8t3K4AYL/cCwK3RwQAms3uGsdeINAZJdB3cUQB0QgzkOQl0DZG2XTY0Dca0x7YK4lfC6+HEM18x3BzFu/gItEDlilFECzZWD4TP9RgW3zE5JuCE0eyMavkWI0yckELQsuKYVgaXTqWebK2m2pth+pYy6jEmW44+K7IViXPWIuAl4KIUY0aXiIyFL6qPgGCkl4diszMzanLiWxjijiYjmoSM0+IlWA8QjxMBlBZR/C4+EUarccNgODiWACcglZ+0GUrAeGMeJVRgzmcw+TModxQFcRVfBEhOGf1EBGgPM3EO9SynfNmkaPcdbJETDl1L9XfJEVuTioEaLgbWAsLqFUwYKtfUx4YKyyeZYVraJA7dsCw3K6eRLlOS/UKqnNXDET+Yb0+1mRY3GhS053FHpFvKz4jf6y3DuJgLY3AsK+y4WTVyGo13LtphoaNlXFOROyBH55j8Bcwl8QXuWYNfG0SijK4g1Kt4NXDQQrnmpZpx1NuZ1G5ZBo8pklUpxxiWgZDA3HDCirJRuyDAAzl5mdVirKjdcrlOZtxI7gWEaVX1KxSq7ch1FjEVguJUF4quyLX6KMhknJBN2BLEhYuMTRdTSGiU5ahPapDBWDCWldjCoDEyan5Ru7DVMqUaTZHbR04Y5SJ87R+Lqbgi3rUO2bjrBGtC26NQ0kJ1FrSrlzk6g6Jj2z1KBa29st4EXTUuOGLyRtXn1A8RxhIxWi/MsQASr5hELcmazA2GeFqNGBw19S8xN7cfuPNdzIY4UPMBQUrPcpiglRBjs1EF3MpeKj8FLkkwLdXkg9LgbBhwcTsp2MkFMRnCG+GNgE7gVVg6Yhl+D8GyMfkucRePihlzFJXHUvyoBLQAER0DyY/7xBSgauLcC4qlBXLuCJXbVXKqIHNxkXB3aqjL7ntldMe8uCIWX0x+InUC3BqlmbNQG8Sg9qO2WihT/ANYSyy+VYlFxV8OI2FjpBO5iqgu0v7Cq5gSfsJUlriOGpS0YZQZj8alnXpAyddJaUPjpAYADsmR6i3Ofh+dHwSrwQ5N/1M4G/MtIpcv4HogNuahobsQYfnlgl9ozUKD8xw83LWYJXipphXhYwKO3qLaXipVZJZKS22xI5NcRLmj1KqARqK4pZEVmzJEOAsPmGUT75mVE2hupqDSnUKccnMKId6Yj6U6YABi9xs/iYm/jEsnA7ivBqW1ApWo0QVWPLxXECGGh/sY5lFwDjz1MwQPMG8mWL9dwNCnQu6csKq4l0s4NRCjyV+L1DDNdzSCVRyhfUysSxm4ZO+GBbO2KIsAqCYMjAblwIBKwBqu3y8fCc1zLMXqZo4ATNdwB8Sl4l38CjZA0scTAuzmZgmIiM5GO8fAwj82MaURKIAi7GIJKtu9mWO0gpscEZXoKL54jmUL75Zth4ZIIJxBIAlcGaJsV23FYkuxsuFW6AcQiQYUQ4P6iQdjXKFtT0nUaMigDKxu4qTcFjwzmYqDdDiXWdjr3F6KoMrglqqrqJu5bTi+oIgjCrgXi5VyGwNHmNLSBHCBE0BsBa2xUFBpHiDKFQmxjOElbqvMyx5ooP8HiYZjdCNmUxpBaEeKRanXyhEeEeOzqBvT5v5A26l3gwQOXUc/F7TBX1mZY4yzG4ZHEvQfb/UsLctGV66loBAVRbn6nL/McmGVE2YNlo0qCGsPPmUfJwHyPEVMoNh1ClggvSlP+wwjz4g2h7hyoS2puKsiABu9hzXUoKCwBHoYquWObkL+cdsbJ2Flfl/xCqwKSx7rghRVUDSuj3HjAhT29/iIArPmRw488XLlHYLxsvy+Y4oEjlzf+JVYkrRaH+4RVXW1IWB0Q87dhS10KQRNpAV/w4jqbTYUeOYKZViZec/UtUgeS7wPib/eHVALWu5UtZZcvL/UFMBwgL81H5C4FKMtGNcfwDvUDZ+Ccj8EEw/nAGG/UyZL4SNgHNikeMxKNYBqm8fUTPljIryfUe8BRcGJXwYLLrV9EbCFFNdRCvS91cKFSiF0vRAdkgIu6P1Oj0Hq8v9TNT+Up/wAjU6F0N7ZgKozmj/kcg3aFIZGPYgf7gE68wMxiCvNEeWAnMWRSGE/MQIVRnypXeKcOjEQvWVXwXAzIrz3KyNWHoCMg0Dzaytu0+iHYZr/CwqWQ49xqGLHlf+RTWjH3dB/mZZkM/rMd4Wae8VFhnkyBlmb1laPjxO0/iBcvvEN/pK9vxirB/CUcnHcqz5DmLcMZl/wd0rALyB/tmZ0AeDiXBocHCBwaze77BARQDY6d/UG7Hc0I4E4yTkaf8jyJScgP7jFap40MZqAmcoDJQBfvMshJ2WETX/ZUYosLRd7j3SvBa6HmHAGrshLmaOAx0fFR4Ii/Y/xAx2ShYPuN6Fc6eR6MRS/2WuRDUbBFJl7oO8R2SFtunmGgFpetamdDbuEVbgq2AFUBRByEgstpdQvyGN2YWWLYQusAUB0cAauBOglLgN3VwJUBwWLVAeYZEAlMvcVx2aj1cz27aOXromegP9D+A0yy8Rwxz8XBcZU18VLajg1f3CQC8APH+YqWNdsDiD7CGQnAYXpPMbG1NlVZ/wC8QURNjGyWujgjua6ntFilRp5SlgCodxPa99EJEg15OX3HeMkKlTKug1wxmh7REaOj/L38NhdSAAI5HqNzLkzFkIaHRKkFbB5qDU2mfUYjMfj1MoA0w6itysYAKDs+HTIUOpkwgo8R/WSH+4XXmuxvl8ReNjawy3pa/A9wfAc/wCvKItG4eI3NsRx3wpRbjfUSb05l3RgldMwwKDwv3AI0CJTTuBeiDWYXURsMRxjEZCQktrslDLbuNxp0RITBAqLmVSx5mSqDCxNRswtyI1uSghm+Ooyy84CZ7EanBtDRKUYEVkMwOMMExYuY80xMKl6HjzGqlN3KBUiW57dQ6jf6lGNsfb0cy6+BPgRwogCcU3HVGuYtVmaIxW8tEKsuMBob8yvn+0cEAGfEN51hrQBxGSwDgI7XtjkF1qWrbQ5gm31HKzARxcrLMjfLHegEAxkFpHLBBQeZciXbv/U7tkC03LOKSW9ynB0EvUDHXUolCi14jFnTUdt5ipV0RbHSy5s1gmPdJU4dCCV8IikstEFrDL7lhaw/UAwNNESVgwlE4tqjtnTKXtS8yiDR/fwqY5yQ+OYlB1LeVSqhIaGFfG4JAEAirXZMQqs46jJChXednML2CwN62rAijHoK3E98ur5hsMxXEpTJuVss6RV5nFKHjID0ZHrw5uKjxS4k1Uwou0cWS1agFbQS1MtxraWu47gSTllhGVhUDbMDgxsjk1FKteXmNVliiZg3ElBe9htAoOFbjXplWJQcWwTGXZNBC2MCya+AonMBrfucw33AQ1W/MXebZvjxAleeDOYz3AehzXMWFiwuIhPLuO5eDJ1LHQcS4FUcRQtBBkaIzPDs7gk272R3VMMrRzXMDq/MGaf5mRZRyxCmfDA02/pLxsdjzL0vR18Ofx8QU3ca2S9RWtdIx2dMtB1qEh+/MsRk5IGimyqeIjXbYwLbNy5bvYxTdxo6mRurDFtVbHDFUYLYsrFwj/8Apc3DTngiO1t/hUyFmuatQYvlTIbRr/xQnMclw18LiYNkF3+U/wDYy0Qprzf/AE5/9uCf75/9uH/Sg2Aukw2fiU/+Y/8AyS3nMuWQ+4LeK9xBrdqmuoBuC8Ew82tuoCPLR6hV4r3K9fwx+ivkSncV1lusX1lpf/alv+8t/wB5ea0yia8z/wDZMefylVyTZ8iczmP/AOFy3uW7Z5mA6X5gfKB6c/8AsQGQlb9xFqvUU7VlXul59RIaGQQTcAMkri5eIFpSeZ9xTmvU8n4Kts7p1L+ZZtZbuWy5fzf8SVTDUfgxHf8A4mBOHZAjZOHUTCS4NRbnRo6/8bZCXAj/AOLcLB5IiLt/8cY/F/8A+hf/APev/9k=" alt="Arte da atividade Dinâmica Sinistra: relatos sombrios ou sem explicação, às 8 e meia da noite" width="400" height="866">
          <div class="activity-text">
            <h3 class="activity-name">Dinâmica Sinistra</h3>
            <p class="activity-caption">Na Dinâmica Sinistra, os membros devem contar algo estranho ou horripilante que já presenciaram. Cada um irá comentar, formando assim uma resenha sombria! Relatos sem explicação ou aqueles que dão arrepio são liberados!</p>
          </div>
        </article>
        <article class="activity-card">
          <img class="activity-img" src="data:image/jpeg;base64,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" alt="Arte da atividade Paquera Insônia: dia de paquera na Confraria" width="400" height="533">
          <div class="activity-text">
            <h3 class="activity-name">Paquera Insônia!</h3>
            <p class="activity-caption">A Confraria tem o seu dia de paquera! É na Paquera Insônia que os membros enviam mensagens anônimas aos seus crushes da madrugada, sem precisar revelar a identidade! Vale elogio, cantada ou declaração secreta, desde que marque o nome de quem vai receber!</p>
          </div>
        </article>
      </div>
    </section>

    <section class="page-view" id="page-contato">
      <div class="contato-stage">
        <div class="contato-coruja-solta contato-coruja-esq" aria-hidden="true">
          <svg class="contato-coruja-svg" viewBox="0 0 680 560" role="img" aria-label="Coruja da Confraria da Insônia à esquerda">
            <use href="#corujaBrasaoAnimada"/>
          </svg>
        </div>

        <div class="join-box">
          <p class="eyebrow" style="color:#4d3c16">Seja bem-vindo(a)!</p>
          <h2>Gostou da nossa vibe?</h2>
          <p>Este site é a nossa janela para o mundo. Quer falar com o grupo?<br>
            Clique no botão abaixo.</p>
          <a class="button" href="https://mail.google.com/mail/?view=cm&amp;fs=1&amp;to=confrariadainsonia@gmail.com&amp;su=Oi%2C%20Confraria%20da%20Ins%C3%B4nia" target="_blank" rel="noopener noreferrer">Escreva para a Confraria ↗</a>
        </div>

        <div class="contato-coruja-solta contato-coruja-dir coruja-mobile-ocultar" aria-hidden="true">
          <svg class="contato-coruja-svg" viewBox="0 0 680 560" role="img" aria-label="Coruja da Confraria da Insônia à direita">
            <use href="#corujaBrasaoAnimada"/>
          </svg>
        </div>
      </div>
    </section>

    <section class="page-view" id="page-sugestoes">
      <p class="eyebrow">Sua voz na Confraria</p>
      <h2 class="section-title activities-title">Comentários e <span>Sugestões</span></h2>
      <p class="sugestoes-intro">Conte o que você acha do grupo ou dê uma ideia para deixar a Confraria ainda melhor. Sua mensagem vai direto para os administradores.</p>
      <form class="sugestoes-form" id="form-sugestoes" novalidate>
        <div class="campo">
          <label for="sug-nome">Seu nome</label>
          <input type="text" id="sug-nome" name="nome" autocomplete="name" maxlength="80" required>
        </div>
        <div class="campo">
          <span class="campo-titulo" style="color:var(--cream);font:700 12px var(--sans);letter-spacing:0.04em">Tipo de mensagem</span>
          <div class="tipo-opcoes">
            <label><input type="radio" name="tipo" value="Comentário" checked> Comentário</label>
            <label><input type="radio" name="tipo" value="Sugestão"> Sugestão</label>
          </div>
        </div>
        <div class="campo">
          <label for="sug-msg">Sua mensagem</label>
          <textarea id="sug-msg" name="mensagem" maxlength="1500" required></textarea>
        </div>
        <p class="sugestoes-erro" id="sug-erro" role="alert"></p>
        <button type="submit" class="button">Enviar pelo Gmail ↗</button>
        <p class="sugestoes-aviso">O Gmail vai abrir com a sua mensagem pronta para confrariadainsonia@gmail.com. É só tocar em enviar. Não abriu? <a href="#" id="sug-mailto">Use o seu app de e-mail</a>.</p>
      </form>
    </section>

    <section class="page-view" id="page-whatsapp">
      <div class="whatsapp-box">
        <p class="eyebrow">Comunidade no WhatsApp</p>
        <h2>Grupo <em>Confraria da Insônia</em></h2>
        <p>O grupo Confraria da Insônia no WhatsApp é o nosso ponto de encontro para boas conversas, risadas na madrugada e amizades que não têm hora. Convidamos pessoas de todo o Brasil — e até de fora do Brasil — que curtem essa vibe a virem fazer parte da nossa turma!</p>
        <a class="button" href="https://chat.whatsapp.com/BuctCVbQfQw43AZLnlgg28?s=cl&amp;p=a&amp;iam=2" target="_blank" rel="noopener noreferrer">Entrar no Grupo Confraria da Insônia ↗</a>
      </div>
    </section>
  </main>

  <footer>
    <div class="wrap foot">
      <span>☾ CONFRARIA DA INSÔNIA</span>
      <span>Projeto criado por Cíntia Lo Bianco</span>
      <span>© 2026 Confraria da Insônia</span>
      <button type="button" class="btn-atualizar" id="btn-atualizar" title="Carregar a versão mais recente do site">↻ Atualizar site</button>
    </div>
  </footer>

  <script>
    (function () {
      function abrirPagina(nomePagina) {
        if (!nomePagina) return;

        document.querySelectorAll('.page-view').forEach(function (sec) {
          sec.classList.remove('active');
        });

        document.querySelectorAll('.box-btn').forEach(function (btn) {
          btn.classList.remove('active');
          if (btn.getAttribute('data-target') === nomePagina) {
            btn.classList.add('active');
          }
        });

        const alvo = document.getElementById('page-' + nomePagina);
        if (alvo) {
          alvo.classList.add('active');
        }
        window.scrollTo({ top: 0, behavior: 'auto' });
      }

      document.querySelectorAll('[data-target]').forEach(function (el) {
        el.addEventListener('click', function () {
          abrirPagina(el.getAttribute('data-target'));
        });
      });

      // Aba Sugestões: monta a mensagem e abre o Gmail já preenchido para confrariadainsonia@gmail.com.
      var formSug = document.getElementById('form-sugestoes');
      if (formSug) {
        var emailConfraria = 'confrariadainsonia@gmail.com';
        function dadosSugestao() {
          var nome = document.getElementById('sug-nome').value.trim();
          var msg = document.getElementById('sug-msg').value.trim();
          var tipoEl = formSug.querySelector('input[name="tipo"]:checked');
          var tipo = tipoEl ? tipoEl.value : 'Comentário';
          return {
            nome: nome,
            msg: msg,
            assunto: tipo + ' para a Confraria — ' + nome,
            corpo: 'Nome: ' + nome + '\nTipo: ' + tipo + '\n\n' + msg
          };
        }
        function validarSugestao(d) {
          var erro = document.getElementById('sug-erro');
          if (!d.nome) { erro.textContent = 'Escreva o seu nome.'; document.getElementById('sug-nome').focus(); return false; }
          if (!d.msg) { erro.textContent = 'Escreva a sua mensagem.'; document.getElementById('sug-msg').focus(); return false; }
          erro.textContent = '';
          return true;
        }
        formSug.addEventListener('submit', function (e) {
          e.preventDefault();
          var d = dadosSugestao();
          if (!validarSugestao(d)) return;
          var url = 'https://mail.google.com/mail/?view=cm&fs=1&to=' + encodeURIComponent(emailConfraria) +
            '&su=' + encodeURIComponent(d.assunto) + '&body=' + encodeURIComponent(d.corpo);
          window.open(url, '_blank', 'noopener');
        });
        document.getElementById('sug-mailto').addEventListener('click', function (e) {
          e.preventDefault();
          var d = dadosSugestao();
          if (!validarSugestao(d)) return;
          window.location.href = 'mailto:' + emailConfraria + '?subject=' + encodeURIComponent(d.assunto) + '&body=' + encodeURIComponent(d.corpo);
        });
      }

      // Botão "Atualizar site": recarrega a página com um parâmetro novo na URL (?v=...), para o celular não usar a versão guardada em cache.
      var btnAtualizar = document.getElementById('btn-atualizar');
      if (btnAtualizar) {
        btnAtualizar.addEventListener('click', function () {
          var url = new URL(window.location.href);
          url.searchParams.set('v', Date.now());
          window.location.replace(url.toString());
        });
      }

    })();
  </script>
</body>
</html>
