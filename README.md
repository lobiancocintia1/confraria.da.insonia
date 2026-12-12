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
            <img src="cintia.jpeg" alt="Foto de Cíntia Lo Bianco">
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
          <img class="activity-img" src="arte1confraria.jpeg" alt="Arte da atividade Reapresentação do Grupo" width="720" height="870" loading="lazy">
          <div class="activity-text">
            <h3 class="activity-name">Reapresentação do Grupo</h3>
            <p class="activity-caption">Atividade voltada para os que já são do grupo com a finalidade de se apresentar para os novatos. Os membros precisam enviar 2 fotos no mínimo com nome, idade, orientação sexual, se é solteiro ou casado, contar algo sobre sua personalidade e responder à pergunta: Qual qualidade ou mania que você quer demonstrar? (pode ser algo positivo ou divertido).</p>
          </div>
        </article>
        <article class="activity-card">
          <img class="activity-img" src="arte2confraria.jpeg" alt="Arte da atividade Dinâmica Sinistra: relatos sombrios ou sem explicação, às 8 e meia da noite" width="591" height="1280" loading="lazy">
          <div class="activity-text">
            <h3 class="activity-name">Dinâmica Sinistra</h3>
            <p class="activity-caption">Na Dinâmica Sinistra, os membros devem contar algo estranho ou horripilante que já presenciaram. Cada um irá comentar, formando assim uma resenha sombria! Relatos sem explicação ou aqueles que dão arrepio são liberados!</p>
          </div>
        </article>
        <article class="activity-card">
          <img class="activity-img" src="arte3confraria.jpeg" alt="Arte da atividade Paquera Insônia: dia de paquera na Confraria" width="720" height="960" loading="lazy">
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

    })();
  </script>
</body>
</html>
