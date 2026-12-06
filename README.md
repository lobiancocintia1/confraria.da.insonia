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
      width
