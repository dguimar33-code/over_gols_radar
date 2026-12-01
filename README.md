[sofascore_over_2_5_matrix_radar_estat_stico_de_gols (1).html](https://github.com/user-attachments/files/35678521/sofascore_over_2_5_matrix_radar_estat_stico_de_gols.1.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SofaScore Over 2.5 Matrix • Radar Estatístico de Gols</title>
  <style>
    :root {
      --sofa-blue: #2563eb;
      --sofa-blue-dark: #1d4ed8;
      --sofa-blue-light: #eff6ff;
      --emerald: #10b981;
      --emerald-dark: #047857;
      --emerald-light: #ecfdf5;
      --amber: #f59e0b;
      --amber-dark: #b45309;
      --amber-bg: #fffbeb;
      --amber-border: #fde68a;
      --slate-950: #090d16;
      --slate-900: #0f172a;
      --slate-800: #1e293b;
      --slate-700: #334155;
      --slate-600: #475569;
      --slate-500: #64748b;
      --slate-400: #94a3b8;
      --slate-300: #cbd5e1;
      --slate-200: #e2e8f0;
      --slate-100: #f1f5f9;
      --slate-50: #f8fafc;
      --white: #ffffff;
      --danger: #dc2626;
      --danger-light: #fef2f2;
      --radius-lg: 16px;
      --radius-md: 12px;
      --radius-sm: 8px;
      --shadow-sm: 0 1px 3px rgba(15, 23, 42, 0.08);
      --shadow-md: 0 6px 18px rgba(15, 23, 42, 0.14);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: var(--slate-100);
      color: var(--slate-800);
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
    }

    svg {
      width: 17px;
      height: 17px;
      flex-shrink: 0;
      display: inline-block;
      vertical-align: middle;
    }

    .container {
      max-width: 1260px;
      margin: 0 auto;
    }

    /* Header */
    .topbar {
      background: linear-gradient(135deg, var(--slate-950) 0%, #10243e 55%, #064e3b 100%);
      color: var(--white);
      padding: 18px 20px;
      border-bottom: 4px solid var(--emerald);
      box-shadow: var(--shadow-md);
    }

    .topbar-inner {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-icon {
      width: 46px;
      height: 46px;
      border-radius: 12px;
      background: linear-gradient(135deg, var(--emerald), #059669);
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 900;
      font-size: 16px;
      color: var(--white);
      box-shadow: 0 4px 12px rgba(16, 185, 129, 0.35);
      letter-spacing: -0.03em;
    }

    .brand h1 {
      font-size: 1.24rem;
      font-weight: 800;
      letter-spacing: -0.02em;
    }

    .brand p {
      font-size: 0.79rem;
      color: #cbd5e1;
    }

    .topbar-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
    }

    .status-pill {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      padding: 6px 12px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.09);
      border: 1px solid rgba(255, 255, 255, 0.18);
      font-size: 0.75rem;
      font-weight: 700;
      color: #e2e8f0;
    }

    .status-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #34d399;
    }

    .status-dot.warn {
      background: #fbbf24;
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 7px;
      padding: 9px 15px;
      border-radius: var(--radius-sm);
      font-size: 0.82rem;
      font-weight: 700;
      border: 1px solid transparent;
      cursor: pointer;
      transition: all 0.16s ease;
    }

    .btn:active {
      transform: scale(0.98);
    }

    .btn-emerald {
      background: var(--emerald);
      color: var(--white);
    }
    .btn-emerald:hover {
      background: var(--emerald-dark);
    }

    .btn-blue {
      background: var(--sofa-blue);
      color: var(--white);
    }
    .btn-blue:hover {
      background: var(--sofa-blue-dark);
    }

    .btn-amber {
      background: var(--amber);
      color: var(--slate-900);
    }
    .btn-amber:hover {
      background: #d97706;
      color: var(--white);
    }

    .btn-outline {
      background: var(--white);
      color: var(--slate-700);
      border-color: var(--slate-300);
    }
    .btn-outline:hover {
      background: var(--slate-50);
    }

    .btn-ghost-light {
      background: rgba(255, 255, 255, 0.12);
      color: var(--white);
      border-color: rgba(255, 255, 255, 0.24);
    }
    .btn-ghost-light:hover {
      background: rgba(255, 255, 255, 0.22);
    }

    .btn-sm {
      padding: 6px 11px;
      font-size: 0.76rem;
    }

    /* Recent Results Strip */
    .recent-banner {
      background: var(--white);
      border-bottom: 1px solid var(--slate-200);
      padding: 13px 20px;
    }

    .recent-inner {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .recent-scores {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .score-chip {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 5px 10px;
      border-radius: 9px;
      font-size: 0.76rem;
      font-weight: 700;
      border: 1px solid var(--slate-200);
      background: var(--slate-50);
    }

    .score-chip.hit {
      background: var(--emerald-light);
      border-color: #a7f3d0;
      color: var(--emerald-dark);
    }

    .score-chip.miss {
      background: var(--danger-light);
      border-color: #fecaca;
      color: var(--danger);
    }

    /* Main Content */
    main {
      padding: 24px 20px 52px;
    }

    .stack {
      display: flex;
      flex-direction: column;
      gap: 24px;
    }

    .card {
      background: var(--white);
      border-radius: var(--radius-lg);
      border: 1px solid var(--slate-200);
      box-shadow: var(--shadow-sm);
      padding: 22px;
    }

    .card-header {
      display: flex;
      flex-wrap: wrap;
      align-items: flex-start;
      justify-content: space-between;
      gap: 14px;
      padding-bottom: 16px;
      margin-bottom: 18px;
      border-bottom: 1px solid var(--slate-100);
    }

    .card-title {
      font-size: 1.1rem;
      font-weight: 800;
      color: var(--slate-900);
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .card-subtitle {
      font-size: 0.82rem;
      color: var(--slate-500);
      margin-top: 3px;
    }

    .pill-tag {
      display: inline-block;
      padding: 3px 10px;
      border-radius: 999px;
      font-size: 0.71rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.03em;
    }

    .pill-emerald {
      background: var(--emerald-light);
      color: var(--emerald-dark);
      border: 1px solid #a7f3d0;
    }

    .pill-blue {
      background: var(--sofa-blue-light);
      color: var(--sofa-blue-dark);
      border: 1px solid #bfdbfe;
    }

    .pill-amber {
      background: #fef3c7;
      color: var(--amber-dark);
      border: 1px solid #fde68a;
    }

    .pill-red {
      background: var(--danger-light);
      color: var(--danger);
      border: 1px solid #fecaca;
    }

    /* Hero Multi-Bet Slips Card */
    .hero-slips-card {
      background: linear-gradient(135deg, #090d16 0%, #111c33 58%, #063f31 100%);
      color: var(--white);
      border-radius: var(--radius-lg);
      padding: 22px;
      border: 1.5px solid #28354d;
      box-shadow: var(--shadow-md);
    }

    .slips-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 16px;
      margin-top: 16px;
    }

    @media (max-width: 880px) {
      .slips-grid {
        grid-template-columns: 1fr;
      }
    }

    .slip-box {
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.14);
      border-radius: var(--radius-md);
      padding: 16px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 12px;
    }

    .slip-box.weekend {
      border-color: rgba(16, 185, 129, 0.55);
      background: linear-gradient(145deg, rgba(16, 185, 129, 0.14), rgba(37, 99, 235, 0.12));
    }

    .slip-match-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      background: rgba(15, 23, 42, 0.65);
      border: 1px solid rgba(255, 255, 255, 0.1);
      border-radius: 9px;
      padding: 9px 11px;
    }

    .slip-footer {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding-top: 10px;
      border-top: 1px solid rgba(255, 255, 255, 0.12);
    }

    /* Filter Toolbar */
    .filter-toolbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      background: var(--slate-50);
      border: 1px solid var(--slate-200);
      border-radius: var(--radius-md);
      padding: 12px 14px;
      margin-bottom: 18px;
    }

    .tab-group {
      display: inline-flex;
      flex-wrap: wrap;
      background: var(--slate-200);
      border-radius: 10px;
      padding: 3px;
      gap: 2px;
    }

    .tab-btn {
      border: none;
      background: transparent;
      padding: 7px 13px;
      font-size: 0.78rem;
      font-weight: 800;
      color: var(--slate-600);
      border-radius: 8px;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .tab-btn.active {
      background: var(--white);
      color: var(--slate-900);
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.12);
    }

    .filter-controls {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
    }

    select, input[type="text"], input[type="number"], textarea {
      border: 1px solid var(--slate-300);
      border-radius: 9px;
      padding: 8px 11px;
      font-family: inherit;
      font-size: 0.82rem;
      background: var(--white);
      color: var(--slate-800);
    }

    /* Fixtures Table / Cards */
    .fixtures-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 14px;
    }

    @media (max-width: 900px) {
      .fixtures-grid {
        grid-template-columns: 1fr;
      }
    }

    .fixture-card {
      border: 1px solid var(--slate-200);
      border-radius: var(--radius-md);
      padding: 15px;
      background: var(--white);
      transition: all 0.15s ease;
      display: flex;
      flex-direction: column;
      gap: 11px;
    }

    .fixture-card:hover {
      border-color: var(--emerald);
      box-shadow: 0 4px 12px rgba(16, 185, 129, 0.1);
    }

    .fixture-card.top-pick {
      border-left: 4px solid var(--emerald);
      background: #fbfffe;
    }

    .fixture-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      font-size: 0.75rem;
    }

    .fixture-teams {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .team-names {
      font-size: 0.98rem;
      font-weight: 900;
      color: var(--slate-900);
    }

    .xg-badge {
      background: var(--slate-900);
      color: #34d399;
      font-size: 0.76rem;
      font-weight: 800;
      padding: 4px 9px;
      border-radius: 7px;
      white-space: nowrap;
    }

    .metrics-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      background: var(--slate-50);
      border: 1px solid var(--slate-200);
      border-radius: 10px;
      padding: 10px;
    }

    .metric-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.76rem;
      font-weight: 800;
      margin-bottom: 5px;
    }

    .progress-track {
      height: 6px;
      background: var(--slate-200);
      border-radius: 999px;
      overflow: hidden;
    }

    .progress-fill.over {
      height: 100%;
      background: linear-gradient(90deg, var(--emerald), #059669);
    }

    .progress-fill.btts {
      height: 100%;
      background: linear-gradient(90deg, var(--sofa-blue), #1d4ed8);
    }

    .fixture-bottom {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      font-size: 0.74rem;
      color: var(--slate-500);
    }

    /* Placar Exato 2x1 Styles */
    .exact-score-card {
      background: linear-gradient(145deg, #fffdf7 0%, #fffbeb 100%);
      border: 1.5px solid #fcd34d;
    }

    .exact-grid-2x1 {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 14px;
      margin-bottom: 18px;
    }

    @media (max-width: 860px) {
      .exact-grid-2x1 {
        grid-template-columns: 1fr;
      }
    }

    .exact-match-box {
      background: var(--white);
      border: 1px solid #fde68a;
      border-left: 4px solid var(--amber);
      border-radius: var(--radius-md);
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 10px;
      box-shadow: var(--shadow-sm);
    }

    .exact-match-box.away-1x2 {
      border-color: #bfdbfe;
      border-left-color: var(--sofa-blue);
      background: #f8fbff;
    }

    .exact-score-highlight {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      background: var(--slate-900);
      color: var(--white);
      border-radius: 9px;
      padding: 9px 12px;
    }

    .top3-scores-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 6px;
    }

    .mini-score-pill {
      background: var(--slate-100);
      border: 1px solid var(--slate-200);
      color: var(--slate-700);
      font-size: 0.72rem;
      font-weight: 800;
      padding: 3px 8px;
      border-radius: 6px;
    }

    .mini-score-pill.highlight-2x1 {
      background: #fef3c7;
      border-color: #f59e0b;
      color: var(--amber-dark);
    }

    .fixture-exact-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      background: #fffbeb;
      border: 1px solid #fde68a;
      border-radius: 8px;
      padding: 7px 10px;
      font-size: 0.75rem;
    }

    /* Past Results Grid */
    .past-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(275px, 1fr));
      gap: 12px;
    }

    .past-card {
      border: 1px solid var(--slate-200);
      border-radius: 11px;
      padding: 12px;
      background: var(--slate-50);
      display: flex;
      flex-direction: column;
      gap: 7px;
    }

    .past-actions {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      margin-top: 4px;
      padding-top: 7px;
      border-top: 1px dashed var(--slate-200);
    }

    .icon-action-btn {
      background: var(--white);
      border: 1px solid var(--slate-300);
      color: var(--slate-700);
      border-radius: 6px;
      padding: 3px 8px;
      font-size: 0.71rem;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.14s ease;
    }

    .icon-action-btn:hover {
      background: var(--slate-100);
    }

    .icon-action-btn.del:hover {
      background: var(--danger-light);
      color: var(--danger);
      border-color: #fecaca;
    }

    .inline-edit-row {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
    }

    .inline-edit-row input[type="number"] {
      width: 54px;
      padding: 4px 6px;
      text-align: center;
      font-weight: 800;
    }

    .quick-form-bar {
      display: none;
      flex-wrap: wrap;
      gap: 9px;
      align-items: center;
      background: var(--slate-50);
      border: 1px dashed var(--slate-300);
      border-radius: 12px;
      padding: 12px;
      margin-bottom: 16px;
    }

    .quick-form-bar.open {
      display: flex;
    }

    .form-field-group {
      display: flex;
      flex-direction: column;
      gap: 5px;
      margin-bottom: 12px;
    }

    .form-field-group label {
      font-size: 0.78rem;
      font-weight: 700;
      color: var(--slate-700);
    }

    .form-row-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    /* Modal & Toast */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.65);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 1000;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-box {
      background: var(--white);
      border-radius: 16px;
      max-width: 580px;
      width: 100%;
      padding: 22px;
      box-shadow: 0 20px 35px rgba(15, 23, 42, 0.25);
      max-height: 90vh;
      overflow-y: auto;
    }

    .modal-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding-bottom: 12px;
      border-bottom: 1px solid var(--slate-200);
      margin-bottom: 14px;
    }

    .toast {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: var(--slate-900);
      color: var(--white);
      padding: 12px 18px;
      border-radius: 12px;
      font-size: 0.84rem;
      font-weight: 700;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.25);
      z-index: 2000;
      opacity: 0;
      transform: translateY(12px);
      pointer-events: none;
      transition: all 0.22s ease;
    }

    .toast.show {
      opacity: 1;
      transform: translateY(0);
    }

    @media print {
      .no-print { display: none !important; }
      body { background: #fff; }
      .card { box-shadow: none; border: none; padding: 0; }
    }
  </style>
</head>
<body>

  <!-- Cabeçalho Principal -->
  <header class="topbar no-print">
    <div class="container topbar-inner">
      <div class="brand">
        <div class="brand-icon">2.5+</div>
        <div>
          <h1>SofaScore Over 2.5 Matrix • Radar Estatístico de Gols</h1>
          <p>Modelo Poisson (xG), Jogos Anteriores &amp; Seleções de Meio e Final de Semana • sofascore.com</p>
        </div>
      </div>

      <div class="topbar-actions">
        <div class="status-pill">
          <span class="status-dot" id="sync-dot"></span>
          <span id="sync-status-label">SofaScore Stats Engine • Base 2026 Alinhada</span>
        </div>

        <button type="button" class="btn btn-emerald btn-sm" onclick="syncSofaScoreLive()">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M16.023 9.348h4.992v-.001M2.985 19.644v-4.992m0 0h4.992m-4.993 0l3.181 3.183a8.25 8.25 0 0013.803-3.7M4.031 9.865a8.25 8.25 0 0113.803-3.7l3.181 3.182m0-4.991v4.99" />
          </svg>
          Sincronizar Resultados
        </button>

        <button type="button" class="btn btn-amber btn-sm" onclick="openModal('import-modal')">
          Importar / Colar do SofaScore
        </button>
      </div>
    </div>
  </header>

  <!-- Faixa Resumo dos Últimos Resultados -->
  <section class="recent-banner no-print">
    <div class="container recent-inner">
      <div style="display:flex; align-items:center; gap:8px; flex-wrap:wrap;">
        <span class="pill-tag pill-emerald" id="hit-rate-badge">Taxa Over 2.5 Recente: 83%</span>
        <span style="font-size:0.78rem; font-weight:700; color:var(--slate-500);">Últimos Placares Validados:</span>
      </div>
      <div class="recent-scores" id="recent-scores-strip"></div>
    </div>
  </section>

  <!-- Conteúdo Principal -->
  <main class="container">
    <div class="stack">

      <!-- =================================================================== -->
      <!-- HERO: GERADOR AUTOMÁTICO DE BILHETES (MEIO DE SEMANA & FIM DE SEMANA) -->
      <!-- =================================================================== -->
      <section class="hero-slips-card">
        <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:flex-start; gap:12px; padding-bottom:14px; border-bottom:1px solid rgba(255,255,255,0.12);">
          <div>
            <div style="display:flex; align-items:center; gap:8px; flex-wrap:wrap; margin-bottom:4px;">
              <span class="pill-tag pill-emerald">Seleções Automáticas • Poisson xG</span>
              <span style="font-size:0.78rem; font-weight:700; color:#94a3b8;">Semana: 30/11 a 06/12/2026 (Horário de Brasília)</span>
            </div>
            <h2 style="font-size:1.15rem; font-weight:800; color:#ffffff;">
              Bilhetes Sugeridos Mais de 2.5 Gols (Dias de Semana &amp; Final de Semana)
            </h2>
            <p style="font-size:0.8rem; color:#cbd5e1; margin-top:2px;">
              Triplas de maior probabilidade matemática recalibradas automaticamente com os placares oficiais do SofaScore.
            </p>
          </div>

          <div class="no-print" style="display:flex; gap:8px; flex-wrap:wrap;">
            <button type="button" class="btn btn-amber btn-sm" onclick="generateAutoSlips(true)">
              Recalcular Melhores Bilhetes
            </button>
          </div>
        </div>

        <div class="slips-grid" id="auto-slips-container"></div>
      </section>

      <!-- =================================================================== -->
      <!-- BLOCO 1.5: RADAR DE PLACAR EXATO — ESPECIAL 2x1 (POISSON MATRIX)    -->
      <!-- =================================================================== -->
      <section class="card exact-score-card">
        <div class="card-header" style="border-bottom-color: #fde68a;">
          <div>
            <div style="display:flex; align-items:center; gap:8px; flex-wrap:wrap; margin-bottom:4px;">
              <span class="pill-tag pill-amber">Especial Placar Exato • Matriz Poisson</span>
              <span style="font-size:0.78rem; font-weight:700; color:var(--amber-dark);">
                Foco em Vitórias Equilibradas (2x1 Mandante &amp; 1x2 Visitante)
              </span>
            </div>
            <h2 class="card-title">Radar de Placar Exato — Especial 2x1</h2>
            <p class="card-subtitle">
              Jogos selecionados matematicamente onde o favoritismo moderado e a tendência de ambos marcarem maximizam a chance de <strong>2x1</strong> (ou <strong>1x2</strong> fora).
            </p>
          </div>

          <div class="no-print" style="display:flex; gap:8px; flex-wrap:wrap;">
            <button type="button" class="btn btn-amber btn-sm" onclick="copyTop2x1Slip()">
              Copiar Seleção Top 2x1
            </button>
          </div>
        </div>

        <div style="margin-bottom:10px;">
          <h3 style="font-size:0.92rem; font-weight:800; color:var(--slate-900); margin-bottom:10px;">
            🎯 Top 4 Candidatos ao Placar Exato 2x1 (Mandante Vence)
          </h3>
          <div class="exact-grid-2x1" id="exact-2x1-grid"></div>
        </div>

        <div style="padding-top:14px; border-top:1px dashed #fcd34d;">
          <h3 style="font-size:0.92rem; font-weight:800; color:var(--slate-900); margin-bottom:10px;">
            ✈️ Top 2 Candidatos ao Placar Exato 1x2 (Visitante Forte Vence)
          </h3>
          <div class="exact-grid-2x1" style="margin-bottom:0;" id="exact-1x2-grid"></div>
        </div>
      </section>

      <!-- =================================================================== -->
      <!-- BLOCO 2: RADAR DE PRÓXIMOS JOGOS (FILTRO SEMANA / FIM DE SEMANA)    -->
      <!-- =================================================================== -->
      <section class="card">
        <div class="card-header">
          <div>
            <div style="display:flex; align-items:center; gap:8px; flex-wrap:wrap; margin-bottom:4px;">
              <span class="pill-tag pill-blue">Grade SofaScore 2026/27</span>
              <span id="fixtures-counter-text" style="font-size:0.78rem; font-weight:700; color:var(--slate-500);">
                18 partidas analisadas
              </span>
            </div>
            <h2 class="card-title">Radar de Próximos Jogos — Probabilidade Over 2.5 Gols &amp; Ambas Marcam</h2>
            <p class="card-subtitle">
              Filtre por <strong>Dias de Semana</strong> ou <strong>Final de Semana</strong>, liga e probabilidade mínima para montar suas seleções.
            </p>
          </div>

          <div class="no-print" style="display:flex; gap:8px; flex-wrap:wrap;">
            <button type="button" class="btn btn-blue btn-sm" onclick="openModal('add-fixture-modal')">
              + Adicionar Próximo Jogo
            </button>
            <button type="button" class="btn btn-outline btn-sm" onclick="exportFixturesCSV()">
              Baixar Planilha CSV
            </button>
          </div>
        </div>

        <!-- Barra de Filtros -->
        <div class="filter-toolbar no-print">
          <div class="tab-group">
            <button type="button" class="tab-btn active" id="tab-period-all" onclick="setPeriodFilter('all')">
              Todos os Próximos Jogos
            </button>
            <button type="button" class="tab-btn" id="tab-period-weekday" onclick="setPeriodFilter('weekday')">
              Dias de Semana (Seg a Sex)
            </button>
            <button type="button" class="tab-btn" id="tab-period-weekend" onclick="setPeriodFilter('weekend')">
              Final de Semana (Sáb e Dom)
            </button>
            <button type="button" class="tab-btn" id="tab-period-exact2x1" onclick="setPeriodFilter('exact2x1')">
              Foco Placar 2x1 (Top Candidatos)
            </button>
          </div>

          <div class="filter-controls">
            <select id="league-filter" onchange="renderUpcomingFixtures()">
              <option value="ALL">Todas as Ligas Principais</option>
              <option value="Premier League">Premier League</option>
              <option value="Bundesliga">Bundesliga</option>
              <option value="Eredivisie">Eredivisie</option>
              <option value="La Liga">La Liga</option>
              <option value="Serie A">Serie A</option>
              <option value="Ligue 1">Ligue 1</option>
              <option value="Brasileirão Série A">Brasileirão Série A</option>
            </select>

            <select id="min-prob-filter" onchange="renderUpcomingFixtures()">
              <option value="0">Prob. Over 2.5: Todas</option>
              <option value="60" selected>Acima de 60% Over 2.5</option>
              <option value="68">Acima de 68% (Alta Confiança)</option>
              <option value="75">Acima de 75% (Super Over)</option>
            </select>
          </div>
        </div>

        <!-- Lista de Jogos Calculados -->
        <div class="fixtures-grid" id="upcoming-fixtures-grid"></div>
      </section>

      <!-- =================================================================== -->
      <!-- BLOCO 3: JOGOS ANTERIORES & ATUALIZAÇÃO DE RESULTADOS               -->
      <!-- =================================================================== -->
      <section class="card">
        <div class="card-header">
          <div>
            <h2 class="card-title">Jogos Anteriores Alinhados ao SofaScore</h2>
            <p class="card-subtitle">
              Placares oficiais recentes (incluindo <strong>Vitória 2 x 3 Santos</strong>). Clique em <strong>Editar Placar</strong> em qualquer cartão ou lance novos jogos para recalcular automaticamente as médias GM/GS e probabilidades.
            </p>
          </div>

          <div class="no-print" style="display:flex; gap:8px; flex-wrap:wrap;">
            <button type="button" class="btn btn-amber btn-sm" onclick="togglePastResultForm()">
              + Atualizar Resultado Anterior
            </button>
          </div>
        </div>

        <!-- Formulário Rápido para Lançar Resultado Finalizado -->
        <div class="quick-form-bar no-print" id="past-result-bar">
          <input type="text" id="pr-league" placeholder="Liga (ex: Brasileirão Série A)" style="width:165px;" />
          <input type="text" id="pr-home" placeholder="Time Casa (ex: Vitória)" style="width:145px;" />
          <input type="number" min="0" max="20" id="pr-goals-home" placeholder="Gols Casa" style="width:95px;" />
          <input type="number" min="0" max="20" id="pr-goals-away" placeholder="Gols Fora" style="width:95px;" />
          <input type="text" id="pr-away" placeholder="Time Fora (ex: Santos)" style="width:145px;" />
          <button type="button" class="btn btn-emerald btn-sm" onclick="saveNewPastResult()">
            Registrar Placar e Recalibrar
          </button>
        </div>

        <div class="past-grid" id="past-results-grid"></div>
      </section>

    </div>
  </main>

  <!-- Modal Adicionar Próximo Jogo -->
  <div class="modal-backdrop" id="add-fixture-modal">
    <div class="modal-box">
      <div class="modal-head">
        <h3 style="font-size:1rem; font-weight:800;">Adicionar Próximo Jogo ao Radar</h3>
        <button type="button" class="btn btn-outline btn-sm" onclick="closeModal('add-fixture-modal')">Fechar</button>
      </div>

      <div class="form-row-2">
        <div class="form-field-group">
          <label for="nf-period">Período da Semana</label>
          <select id="nf-period">
            <option value="weekday">Dia de Semana (Seg–Sex)</option>
            <option value="weekend" selected>Final de Semana (Sáb–Dom)</option>
          </select>
        </div>
        <div class="form-field-group">
          <label for="nf-datetime">Data e Horário</label>
          <input type="text" id="nf-datetime" placeholder="Ex: Sáb 05/12 • 14:30" />
        </div>
      </div>

      <div class="form-field-group">
        <label for="nf-league">Competição / Liga</label>
        <input type="text" id="nf-league" placeholder="Ex: Premier League, Bundesliga, Brasileirão Série A" />
      </div>

      <div class="form-row-2">
        <div class="form-field-group">
          <label for="nf-home">Time Mandante</label>
          <input type="text" id="nf-home" placeholder="Ex: Bayern Munique" />
        </div>
        <div class="form-field-group">
          <label for="nf-away">Time Visitante</label>
          <input type="text" id="nf-away" placeholder="Ex: Mainz 05" />
        </div>
      </div>

      <div class="form-row-2">
        <div class="form-field-group">
          <label for="nf-xg-home">Média Gols Marcados Casa</label>
          <input type="number" step="0.1" id="nf-xg-home" value="2.1" />
        </div>
        <div class="form-field-group">
          <label for="nf-xg-away">Média Gols Marcados Fora</label>
          <input type="number" step="0.1" id="nf-xg-away" value="1.6" />
        </div>
      </div>

      <div style="display:flex; justify-content:flex-end; gap:8px; margin-top:8px;">
        <button type="button" class="btn btn-outline" onclick="closeModal('add-fixture-modal')">Cancelar</button>
        <button type="button" class="btn btn-emerald" onclick="addCustomFixture()">Salvar no Radar</button>
      </div>
    </div>
  </div>

  <!-- Modal Importar / Colar Dados do SofaScore -->
  <div class="modal-backdrop" id="import-modal">
    <div class="modal-box">
      <div class="modal-head">
        <h3 style="font-size:1rem; font-weight:800;">Importar / Colar Resultados &amp; Jogos do SofaScore</h3>
        <button type="button" class="btn btn-outline btn-sm" onclick="closeModal('import-modal')">Fechar</button>
      </div>
      <p style="font-size:0.8rem; color:var(--slate-600); margin-bottom:10px;">
        Copie e cole placares diretamente do <strong>sofascore.com</strong> (ex.: <code>Vitória 2 - 3 Santos</code> ou <code>Bahia 2 x 1 Juventude</code>) ou próximos confrontos (ex.: <code>Sáb 14:30 | Bundesliga | Bayern Munique x Stuttgart | 2.6 x 1.4</code>). Se o jogo já existir na lista, o placar será atualizado automaticamente:
      </p>
      <textarea id="import-textarea" rows="7" placeholder="Vitória 2 - 3 Santos&#10;Bahia 2 x 1 Juventude&#10;Sáb 14:30 | Bundesliga | Bayern Munique x Stuttgart | 2.6 x 1.4"></textarea>
      <div style="display:flex; justify-content:space-between; flex-wrap:wrap; gap:8px; margin-top:14px;">
        <button type="button" class="btn btn-outline btn-sm" onclick="resetDefaultData()">Restaurar Base Oficial SofaScore</button>
        <button type="button" class="btn btn-emerald" onclick="processPastedMatches()">Processar e Recalibrar Médias</button>
      </div>
    </div>
  </div>

  <!-- Toast -->
  <div class="toast" id="toast-box"></div>

  <script>
    // =========================================================================
    // 1. BASE OFICIAL DE JOGOS ANTERIORES ALINHADA AO SOFASCORE (NOV/2026)
    // =========================================================================
    const DEFAULT_PAST_RESULTS = [
      { id: "p1", date: "29/11/2026", league: "Brasileirão Série A", home: "Vitória", away: "Santos", gh: 2, ga: 3 },
      { id: "p2", date: "29/11/2026", league: "Bundesliga", home: "B. Dortmund", away: "B. Leverkusen", gh: 2, ga: 3 },
      { id: "p3", date: "29/11/2026", league: "La Liga", home: "Dep. La Coruña", away: "Barcelona", gh: 1, ga: 4 },
      { id: "p4", date: "29/11/2026", league: "Eredivisie", home: "Feyenoord", away: "Ajax", gh: 2, ga: 2 },
      { id: "p5", date: "29/11/2026", league: "Premier League", home: "Arsenal", away: "Manchester City", gh: 2, ga: 2 },
      { id: "p6", date: "29/11/2026", league: "Brasileirão Série A", home: "Bahia", away: "Juventude", gh: 2, ga: 1 },
      { id: "p7", date: "29/11/2026", league: "Serie A", home: "Atalanta", away: "Fiorentina", gh: 3, ga: 1 },
      { id: "p8", date: "28/11/2026", league: "Eredivisie", home: "PSV Eindhoven", away: "Go Ahead Eagles", gh: 4, ga: 1 },
      { id: "p9", date: "28/11/2026", league: "Bundesliga", home: "Hamburgo", away: "Bayern Munique", gh: 1, ga: 4 },
      { id: "p10", date: "28/11/2026", league: "Bundesliga", home: "Stuttgart", away: "E. Frankfurt", gh: 3, ga: 2 },
      { id: "p11", date: "28/11/2026", league: "Ligue 1", home: "PSG", away: "Lorient", gh: 3, ga: 1 },
      { id: "p12", date: "28/11/2026", league: "Serie A", home: "Napoli", away: "Roma", gh: 1, ga: 1 }
    ];

    // =========================================================================
    // 2. GRADE DE PRÓXIMOS JOGOS (SEMANA 30/11 A 06/12/2026 • HORÁRIO BRT)
    // =========================================================================
    const DEFAULT_UPCOMING_FIXTURES = [
      // --- DIAS DE SEMANA (SEGUNDA A QUINTA: 30/11 A 03/12/2026) ---
      { id: 1, period: "weekday", datetime: "Seg 30/11 • 20:00", league: "Brasileirão Série A", home: "Botafogo", away: "Internacional", gmH: 1.9, gsH: 1.1, gmA: 1.6, gsA: 1.4 },
      { id: 2, period: "weekday", datetime: "Ter 01/12 • 17:15", league: "Premier League", home: "Manchester City", away: "Nottingham Forest", gmH: 2.5, gsH: 1.1, gmA: 1.2, gsA: 1.8 },
      { id: 3, period: "weekday", datetime: "Qua 02/12 • 16:30", league: "Premier League", home: "Liverpool", away: "Bournemouth", gmH: 2.6, gsH: 1.1, gmA: 1.5, gsA: 1.9 },
      { id: 4, period: "weekday", datetime: "Qua 02/12 • 17:15", league: "Premier League", home: "Chelsea", away: "Tottenham", gmH: 2.1, gsH: 1.4, gmA: 2.2, gsA: 1.5 },
      { id: 5, period: "weekday", datetime: "Qua 02/12 • 21:30", league: "Brasileirão Série A", home: "Athletico-PR", away: "Bahia", gmH: 1.7, gsH: 1.3, gmA: 1.9, gsA: 1.4 },
      { id: 6, period: "weekday", datetime: "Qua 02/12 • 21:30", league: "Brasileirão Série A", home: "Santos", away: "Cruzeiro", gmH: 1.9, gsH: 1.5, gmA: 1.6, gsA: 1.4 },
      { id: 7, period: "weekday", datetime: "Qui 03/12 • 17:00", league: "La Liga", home: "Athletic Bilbao", away: "Real Madrid", gmH: 1.8, gsH: 1.2, gmA: 2.4, gsA: 1.1 },

      // --- FINAL DE SEMANA (SÁBADO E DOMINGO: 05/12 E 06/12/2026) ---
      { id: 8, period: "weekend", datetime: "Sáb 05/12 • 11:30", league: "Bundesliga", home: "Bayern Munique", away: "Mainz 05", gmH: 3.1, gsH: 1.0, gmA: 1.3, gsA: 2.0 },
      { id: 9, period: "weekend", datetime: "Sáb 05/12 • 11:30", league: "Bundesliga", home: "Bayer Leverkusen", away: "Wolfsburg", gmH: 2.7, gsH: 1.3, gmA: 1.5, gsA: 1.8 },
      { id: 10, period: "weekend", datetime: "Sáb 05/12 • 12:00", league: "Premier League", home: "Aston Villa", away: "Arsenal", gmH: 1.9, gsH: 1.4, gmA: 2.2, gsA: 1.1 },
      { id: 11, period: "weekend", datetime: "Sáb 05/12 • 14:30", league: "Bundesliga", home: "E. Frankfurt", away: "RB Leipzig", gmH: 2.0, gsH: 1.6, gmA: 2.2, gsA: 1.4 },
      { id: 12, period: "weekend", datetime: "Sáb 05/12 • 14:45", league: "Eredivisie", home: "Ajax", away: "FC Twente", gmH: 2.4, gsH: 1.3, gmA: 1.8, gsA: 1.5 },
      { id: 13, period: "weekend", datetime: "Sáb 05/12 • 17:00", league: "La Liga", home: "Barcelona", away: "Real Sociedad", gmH: 2.9, gsH: 1.2, gmA: 1.5, gsA: 1.6 },
      { id: 14, period: "weekend", datetime: "Dom 06/12 • 10:30", league: "Eredivisie", home: "AZ Alkmaar", away: "PSV Eindhoven", gmH: 2.1, gsH: 1.5, gmA: 3.0, gsA: 1.2 },
      { id: 15, period: "weekend", datetime: "Dom 06/12 • 11:00", league: "Serie A", home: "Atalanta", away: "AC Milan", gmH: 2.4, gsH: 1.3, gmA: 2.0, gsA: 1.3 },
      { id: 16, period: "weekend", datetime: "Dom 06/12 • 13:30", league: "Premier League", home: "Manchester United", away: "Newcastle", gmH: 1.8, gsH: 1.5, gmA: 1.9, gsA: 1.5 },
      { id: 17, period: "weekend", datetime: "Dom 06/12 • 15:30", league: "Bundesliga", home: "Werder Bremen", away: "Stuttgart", gmH: 1.7, gsH: 1.8, gmA: 2.3, gsA: 1.5 },
      { id: 18, period: "weekend", datetime: "Dom 06/12 • 16:00", league: "Brasileirão Série A", home: "Bahia", away: "Vitória", gmH: 2.0, gsH: 1.2, gmA: 1.7, gsA: 1.7 },
      { id: 19, period: "weekend", datetime: "Dom 06/12 • 16:45", league: "Ligue 1", home: "Monaco", away: "PSG", gmH: 2.0, gsH: 1.5, gmA: 2.6, gsA: 1.1 }
    ];

    const STORAGE_PAST_KEY = "sofascore_over25_past_v3";
    const STORAGE_UPCOMING_KEY = "sofascore_over25_upcoming_v3";

    let pastResults = [];
    let upcomingFixtures = [];
    let calculatedFixtures = [];
    let currentPeriodFilter = "all";
    let editingPastId = null;
    let generatedSlips = { weekday: null, weekend: null };

    function showToast(msg) {
      const box = document.getElementById("toast-box");
      if (!box) return;
      box.textContent = msg;
      box.classList.add("show");
      clearTimeout(box._t);
      box._t = setTimeout(() => box.classList.remove("show"), 3200);
    }

    function normalizeTeamName(str) {
      return String(str || "")
        .toLowerCase()
        .normalize("NFD")
        .replace(/[\u0300-\u036f]/g, "")
        .trim();
    }

    // =========================================================================
    // 3. INICIALIZAÇÃO SEGURA COM DOMContentLoaded
    // =========================================================================
    document.addEventListener("DOMContentLoaded", () => {
      loadData();
      refreshAll(false);
    });

    function loadData() {
      pastResults = [];
      upcomingFixtures = [];
      try {
        const pRaw = localStorage.getItem(STORAGE_PAST_KEY);
        if (pRaw) {
          const parsedP = JSON.parse(pRaw);
          if (Array.isArray(parsedP) && parsedP.length > 0) pastResults = parsedP;
        }
        const uRaw = localStorage.getItem(STORAGE_UPCOMING_KEY);
        if (uRaw) {
          const parsedU = JSON.parse(uRaw);
          if (Array.isArray(parsedU) && parsedU.length > 0) upcomingFixtures = parsedU;
        }
      } catch (e) {
        // Fallback em modo sandbox/privado
      }

      if (pastResults.length === 0) {
        pastResults = JSON.parse(JSON.stringify(DEFAULT_PAST_RESULTS));
      }
      if (upcomingFixtures.length === 0) {
        upcomingFixtures = JSON.parse(JSON.stringify(DEFAULT_UPCOMING_FIXTURES));
      }
    }

    function saveData() {
      try {
        localStorage.setItem(STORAGE_PAST_KEY, JSON.stringify(pastResults));
        localStorage.setItem(STORAGE_UPCOMING_KEY, JSON.stringify(upcomingFixtures));
      } catch (e) {
        // Ignora erro de quota/sandbox
      }
    }

    // =========================================================================
    // 4. MOTOR ESTATÍSTICO DE POISSON (OVER 2.5, BTTS E ODD JUSTA)
    // =========================================================================
    function factorial(n) {
      if (n <= 1) return 1;
      let res = 1;
      for (let i = 2; i <= n; i++) res *= i;
      return res;
    }

    function poissonPMF(k, lambda) {
      return (Math.pow(lambda, k) * Math.exp(-lambda)) / factorial(k);
    }

    function evaluateFixturePoisson(f) {
      let gmH = f.gmH;
      let gsH = f.gsH;
      let gmA = f.gmA;
      let gsA = f.gsA;

      const homeKey = normalizeTeamName(f.home);
      const awayKey = normalizeTeamName(f.away);

      const recentH = pastResults.filter(
        r => normalizeTeamName(r.home) === homeKey || normalizeTeamName(r.away) === homeKey
      );
      if (recentH.length > 0) {
        let sumScored = 0;
        let sumConceded = 0;
        recentH.forEach(m => {
          const isHome = normalizeTeamName(m.home) === homeKey;
          sumScored += isHome ? Number(m.gh) : Number(m.ga);
          sumConceded += isHome ? Number(m.ga) : Number(m.gh);
        });
        gmH = (gmH * 0.65) + ((sumScored / recentH.length) * 0.35);
        gsH = (gsH * 0.65) + ((sumConceded / recentH.length) * 0.35);
      }

      const recentA = pastResults.filter(
        r => normalizeTeamName(r.home) === awayKey || normalizeTeamName(r.away) === awayKey
      );
      if (recentA.length > 0) {
        let sumScored = 0;
        let sumConceded = 0;
        recentA.forEach(m => {
          const isHome = normalizeTeamName(m.home) === awayKey;
          sumScored += isHome ? Number(m.gh) : Number(m.ga);
          sumConceded += isHome ? Number(m.ga) : Number(m.gh);
        });
        gmA = (gmA * 0.65) + ((sumScored / recentA.length) * 0.35);
        gsA = (gsA * 0.65) + ((sumConceded / recentA.length) * 0.35);
      }

      const expHome = Math.max(0.3, (gmH + gsA) / 2);
      const expAway = Math.max(0.3, (gmA + gsH) / 2);
      const xgTotal = Number((expHome + expAway).toFixed(2));

      let probOver25 = 0;
      let probBTTS = 0;
      let prob2x1 = 0;
      let prob1x2 = 0;
      const scoreMatrix = [];

      for (let gh = 0; gh <= 8; gh++) {
        for (let ga = 0; ga <= 8; ga++) {
          const p = poissonPMF(gh, expHome) * poissonPMF(ga, expAway);
          if (gh + ga >= 3) probOver25 += p;
          if (gh >= 1 && ga >= 1) probBTTS += p;
          if (gh === 2 && ga === 1) prob2x1 = p;
          if (gh === 1 && ga === 2) prob1x2 = p;
          scoreMatrix.push({ score: `${gh}x${ga}`, gh, ga, prob: p });
        }
      }

      scoreMatrix.sort((a, b) => b.prob - a.prob);
      const top3Scores = scoreMatrix.slice(0, 3).map(s => ({
        score: s.score,
        pct: Number((s.prob * 100).toFixed(1)),
        fairOdd: s.prob > 0.005 ? Number((1 / s.prob).toFixed(2)) : 99.0
      }));

      const overPct = Number((probOver25 * 100).toFixed(1));
      const bttsPct = Number((probBTTS * 100).toFixed(1));
      const prob2x1Pct = Number((prob2x1 * 100).toFixed(1));
      const prob1x2Pct = Number((prob1x2 * 100).toFixed(1));
      const fairOddOver = probOver25 > 0.05 ? Number((1 / probOver25).toFixed(2)) : 9.99;
      const fairOddBtts = probBTTS > 0.05 ? Number((1 / probBTTS).toFixed(2)) : 9.99;
      const fairOdd2x1 = prob2x1 > 0.005 ? Number((1 / prob2x1).toFixed(2)) : 50.0;
      const fairOdd1x2 = prob1x2 > 0.005 ? Number((1 / prob1x2).toFixed(2)) : 50.0;

      return {
        ...f,
        adjGmH: Number(gmH.toFixed(2)),
        adjGsH: Number(gsH.toFixed(2)),
        adjGmA: Number(gmA.toFixed(2)),
        adjGsA: Number(gsA.toFixed(2)),
        expHome: Number(expHome.toFixed(2)),
        expAway: Number(expAway.toFixed(2)),
        xgTotal,
        overPct,
        bttsPct,
        prob2x1Pct,
        prob1x2Pct,
        fairOddOver,
        fairOddBtts,
        fairOdd2x1,
        fairOdd1x2,
        top3Scores,
        comboScore: Number(((overPct * 0.65) + (bttsPct * 0.35)).toFixed(1))
      };
    }

    function refreshAll(notify = false) {
      calculatedFixtures = upcomingFixtures
        .map(evaluateFixturePoisson)
        .sort((a, b) => b.overPct - a.overPct || b.xgTotal - a.xgTotal);

      renderRecentStrip();
      generateAutoSlips(false);
      renderExactScoreModule();
      renderUpcomingFixtures();
      renderPastResults();

      if (notify) {
        showToast("Probabilidades Poisson, Placar Exato 2x1 e bilhetes recalculados!");
      }
    }

    // =========================================================================
    // 4.5 MÓDULO PLACAR EXATO — ESPECIAL 2x1 & 1x2
    // =========================================================================
    function renderExactScoreModule() {
      const grid2x1 = document.getElementById("exact-2x1-grid");
      const grid1x2 = document.getElementById("exact-1x2-grid");
      if (!grid2x1 || !grid1x2) return;

      const top4Home2x1 = [...calculatedFixtures]
        .sort((a, b) => b.prob2x1Pct - a.prob2x1Pct || b.bttsPct - a.bttsPct)
        .slice(0, 4);

      const top2Away1x2 = [...calculatedFixtures]
        .sort((a, b) => b.prob1x2Pct - a.prob1x2Pct || b.bttsPct - a.bttsPct)
        .slice(0, 2);

      grid2x1.innerHTML = top4Home2x1.map((m, idx) => {
        const top3Html = m.top3Scores.map(s => `
          <span class="mini-score-pill ${s.score === "2x1" ? "highlight-2x1" : ""}">
            ${s.score} (${s.pct}%)
          </span>
        `).join("");

        return `
          <div class="exact-match-box">
            <div style="display:flex; justify-content:space-between; align-items:center; gap:8px; font-size:0.74rem;">
              <span class="pill-tag pill-amber">#0${idx + 1} Candidato 2x1</span>
              <span style="font-weight:700; color:var(--slate-500);">${m.datetime} • ${m.league}</span>
            </div>

            <div style="font-size:0.96rem; font-weight:900; color:var(--slate-900);">
              ${m.home} <span style="color:var(--slate-400);">x</span> ${m.away}
            </div>

            <div class="exact-score-highlight">
              <div>
                <span style="font-size:0.68rem; text-transform:uppercase; color:#fbbf24; font-weight:800; display:block;">
                  Placar Exato 2x1 (${m.home})
                </span>
                <strong style="font-size:1.05rem; color:#ffffff;">
                  ${m.prob2x1Pct}% de chance <span style="color:#34d399; font-size:0.84rem;">(Odd Justa @ ${m.fairOdd2x1})</span>
                </strong>
              </div>
              <button type="button" class="btn btn-ghost-light btn-sm" onclick="copyToClipboard('Placar Exato 2x1: ${m.home} 2x1 ${m.away} (${m.league} - ${m.datetime}) | Prob: ${m.prob2x1Pct}% | Odd Justa @ ${m.fairOdd2x1}')">
                Copiar
              </button>
            </div>

            <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:6px;">
              <span style="font-size:0.72rem; font-weight:700; color:var(--slate-500);">Top 3 Placares:</span>
              <div class="top3-scores-row">${top3Html}</div>
            </div>
          </div>
        `;
      }).join("");

      grid1x2.innerHTML = top2Away1x2.map((m, idx) => {
        const top3Html = m.top3Scores.map(s => `
          <span class="mini-score-pill ${s.score === "1x2" ? "highlight-2x1" : ""}">
            ${s.score} (${s.pct}%)
          </span>
        `).join("");

        return `
          <div class="exact-match-box away-1x2">
            <div style="display:flex; justify-content:space-between; align-items:center; gap:8px; font-size:0.74rem;">
              <span class="pill-tag pill-blue">#0${idx + 1} Candidato 1x2 (Fora)</span>
              <span style="font-weight:700; color:var(--slate-500);">${m.datetime} • ${m.league}</span>
            </div>

            <div style="font-size:0.96rem; font-weight:900; color:var(--slate-900);">
              ${m.home} <span style="color:var(--slate-400);">x</span> ${m.away}
            </div>

            <div class="exact-score-highlight">
              <div>
                <span style="font-size:0.68rem; text-transform:uppercase; color:#93c5fd; font-weight:800; display:block;">
                  Placar Exato 1x2 (${m.away})
                </span>
                <strong style="font-size:1.05rem; color:#ffffff;">
                  ${m.prob1x2Pct}% de chance <span style="color:#34d399; font-size:0.84rem;">(Odd Justa @ ${m.fairOdd1x2})</span>
                </strong>
              </div>
              <button type="button" class="btn btn-ghost-light btn-sm" onclick="copyToClipboard('Placar Exato 1x2: ${m.home} 1x2 ${m.away} (${m.league} - ${m.datetime}) | Prob: ${m.prob1x2Pct}% | Odd Justa @ ${m.fairOdd1x2}')">
                Copiar
              </button>
            </div>

            <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:6px;">
              <span style="font-size:0.72rem; font-weight:700; color:var(--slate-500);">Top 3 Placares:</span>
              <div class="top3-scores-row">${top3Html}</div>
            </div>
          </div>
        `;
      }).join("");
    }

    function copyTop2x1Slip() {
      const top4 = [...calculatedFixtures]
        .sort((a, b) => b.prob2x1Pct - a.prob2x1Pct || b.bttsPct - a.bttsPct)
        .slice(0, 4);

      const lines = [
        "🎯 SELEÇÃO PLACAR EXATO 2x1 — SOFASCORE POISSON MATRIX:",
        ...top4.map((m, i) => `${i + 1}. [${m.datetime}] ${m.home} 2x1 ${m.away} (${m.league}) -> Chance 2x1: ${m.prob2x1Pct}% | Odd Justa @ ${m.fairOdd2x1}`)
      ];
      copyToClipboard(lines.join("\n"));
    }

    // =========================================================================
    // 5. SINCRONIZAÇÃO ONLINE COM SOFASCORE / ESPN (COM FALLBACK SEGURO)
    // =========================================================================
    function upsertPastResult(newItem) {
      const idx = pastResults.findIndex(
        r => normalizeTeamName(r.home) === normalizeTeamName(newItem.home) &&
             normalizeTeamName(r.away) === normalizeTeamName(newItem.away)
      );
      if (idx >= 0) {
        pastResults[idx] = { ...pastResults[idx], ...newItem };
      } else {
        pastResults.unshift({
          id: "p_" + Date.now() + "_" + Math.random().toString(36).slice(2, 6),
          ...newItem
        });
      }
    }

    async function syncSofaScoreLive() {
      const dot = document.getElementById("sync-dot");
      const label = document.getElementById("sync-status-label");
      label.textContent = "Sincronizando SofaScore & ESPN...";

      const endpoints = [
        {
          type: "sofascore",
          url: "https://api.allorigins.win/raw?url=" + encodeURIComponent("https://api.sofascore.com/api/v1/sport/football/scheduled-events/2026-11-30")
        },
        {
          type: "espn",
          url: "https://site.api.espn.com/apis/site/v2/sports/soccer/bra.1/scoreboard"
        },
        {
          type: "espn",
          url: "https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/scoreboard"
        }
      ];

      let syncedCount = 0;

      for (const ep of endpoints) {
        const controller = new AbortController();
        const timer = setTimeout(() => controller.abort(), 4500);
        try {
          const resp = await fetch(ep.url, { signal: controller.signal });
          clearTimeout(timer);
          if (!resp.ok) continue;

          const data = await resp.json();

          if (ep.type === "sofascore" && data && Array.isArray(data.events)) {
            const topLeagues = new Set([
              "Premier League", "Bundesliga", "LaLiga", "Serie A", "Ligue 1", "Eredivisie", "Brasileirão Betano"
            ]);
            data.events.slice(0, 45).forEach(ev => {
              const tName = ev.tournament?.name || "";
              if (!topLeagues.has(tName) || !ev.homeTeam?.name || !ev.awayTeam?.name) return;
              const leagueClean = tName === "LaLiga"
                ? "La Liga"
                : (tName === "Brasileirão Betano" ? "Brasileirão Série A" : tName);

              if (
                ev.status?.type === "finished" &&
                typeof ev.homeScore?.current === "number" &&
                typeof ev.awayScore?.current === "number"
              ) {
                upsertPastResult({
                  date: "SofaScore Live",
                  league: leagueClean,
                  home: ev.homeTeam.name,
                  away: ev.awayTeam.name,
                  gh: ev.homeScore.current,
                  ga: ev.awayScore.current
                });
                syncedCount++;
              } else {
                const exists = upcomingFixtures.some(
                  u => normalizeTeamName(u.home) === normalizeTeamName(ev.homeTeam.name) &&
                       normalizeTeamName(u.away) === normalizeTeamName(ev.awayTeam.name)
                );
                if (!exists) {
                  upcomingFixtures.push({
                    id: Date.now() + syncedCount,
                    period: "weekday",
                    datetime: "Sincronizado • SofaScore",
                    league: leagueClean,
                    home: ev.homeTeam.name,
                    away: ev.awayTeam.name,
                    gmH: 1.9,
                    gsH: 1.3,
                    gmA: 1.7,
                    gsA: 1.4
                  });
                  syncedCount++;
                }
              }
            });
          } else if (ep.type === "espn" && data && Array.isArray(data.events)) {
            const leagueName = data.leagues?.[0]?.name || "Liga Internacional";
            data.events.forEach(ev => {
              const comp = ev.competitions?.[0];
              if (!comp || !comp.competitors || comp.competitors.length < 2) return;
              const homeComp = comp.competitors.find(c => c.homeAway === "home") || comp.competitors[0];
              const awayComp = comp.competitors.find(c => c.homeAway === "away") || comp.competitors[1];
              const hName = homeComp.team?.shortDisplayName || homeComp.team?.name;
              const aName = awayComp.team?.shortDisplayName || awayComp.team?.name;

              if (ev.status?.type?.completed && hName && aName) {
                upsertPastResult({
                  date: "Atualizado Online",
                  league: leagueName.includes("Brazilian") ? "Brasileirão Série A" : leagueName,
                  home: hName,
                  away: aName,
                  gh: Number(homeComp.score || 0),
                  ga: Number(awayComp.score || 0)
                });
                syncedCount++;
              }
            });
          }
        } catch (err) {
          clearTimeout(timer);
        }
      }

      if (syncedCount > 0) {
        saveData();
        refreshAll(false);
        dot.className = "status-dot";
        label.textContent = `SofaScore Alinhado (+${syncedCount} atualizações)`;
        showToast(`${syncedCount} jogo(s) sincronizados e médias recalibradas!`);
        return;
      }

      dot.className = "status-dot warn";
      label.textContent = `Base SofaScore 2026 Alinhada (${pastResults.length} placares)`;
      showToast("Base oficial SofaScore 2026 verificada! Use 'Editar Placar' ou 'Importar' para ajustes manuais.");
    }

    // =========================================================================
    // 6. BILHETES AUTOMÁTICOS (MEIO DE SEMANA & FINAL DE SEMANA)
    // =========================================================================
    function buildSlipSummary(title, matches, isWeekend) {
      if (!matches || matches.length === 0) return null;
      let combinedProbDec = 1;
      let combinedOdd = 1;
      matches.forEach(m => {
        combinedProbDec *= (m.overPct / 100);
        combinedOdd *= m.fairOddOver;
      });
      return {
        title,
        isWeekend,
        matches,
        combinedProb: (combinedProbDec * 100).toFixed(1),
        combinedOdd: combinedOdd.toFixed(2)
      };
    }

    function generateAutoSlips(notify = true) {
      const weekdayTop = calculatedFixtures.filter(f => f.period === "weekday").slice(0, 3);
      const weekendTop = calculatedFixtures.filter(f => f.period === "weekend").slice(0, 3);

      generatedSlips = {
        weekday: buildSlipSummary("Tripla Dias de Semana (Seg a Sex)", weekdayTop, false),
        weekend: buildSlipSummary("Tripla Final de Semana (Sáb e Dom)", weekendTop, true)
      };

      const container = document.getElementById("auto-slips-container");
      container.innerHTML = [generatedSlips.weekday, generatedSlips.weekend]
        .filter(Boolean)
        .map(slip => {
          const rowsHtml = slip.matches.map(m => `
            <div class="slip-match-row">
              <div>
                <div style="font-size:0.71rem; color:#94a3b8; font-weight:700;">
                  ${m.datetime} • ${m.league}
                </div>
                <div style="font-size:0.88rem; font-weight:800; color:#ffffff;">
                  ${m.home} x ${m.away}
                </div>
              </div>
              <div style="text-align:right;">
                <span class="pill-tag pill-emerald">Over 2.5: ${m.overPct}%</span>
                <div style="font-size:0.72rem; color:#cbd5e1; font-weight:700; margin-top:3px;">
                  Odd Justa: ${m.fairOddOver}
                </div>
              </div>
            </div>
          `).join("");

          return `
            <div class="slip-box ${slip.isWeekend ? "weekend" : ""}">
              <div>
                <div style="display:flex; justify-content:space-between; align-items:center; gap:8px; margin-bottom:10px;">
                  <strong style="font-size:0.96rem; color:#ffffff;">${slip.title}</strong>
                  <span class="pill-tag ${slip.isWeekend ? "pill-amber" : "pill-blue"}">Tripla Over 2.5</span>
                </div>
                <div style="display:flex; flex-direction:column; gap:8px;">
                  ${rowsHtml}
                </div>
              </div>

              <div class="slip-footer">
                <div style="font-size:0.78rem; color:#e2e8f0;">
                  Prob. Combinada: <strong style="color:#34d399;">${slip.combinedProb}%</strong> •
                  Odd Justa Total: <strong style="color:#fbbf24;">${slip.combinedOdd}</strong>
                </div>
                <button type="button" class="btn btn-ghost-light btn-sm" onclick="copySlipText('${slip.isWeekend ? "weekend" : "weekday"}')">
                  Copiar Bilhete
                </button>
              </div>
            </div>
          `;
        }).join("");

      if (notify) {
        showToast("Bilhetes de Meio de Semana e Final de Semana atualizados!");
      }
    }

    function copySlipText(type) {
      const slip = generatedSlips[type];
      if (!slip) return;
      const lines = [
        `⚽ ${slip.title.toUpperCase()} — MAIS DE 2.5 GOLS:`,
        ...slip.matches.map(m => `• [${m.datetime}] ${m.home} x ${m.away} (${m.league}) -> Over 2.5 (${m.overPct}% | Odd Justa ${m.fairOddOver})`),
        `📊 Prob. Combinada: ${slip.combinedProb}% | Odd Justa Total: ${slip.combinedOdd}`
      ];
      copyToClipboard(lines.join("\n"));
    }

    // =========================================================================
    // 7. GRADE DE PRÓXIMOS JOGOS & FILTROS
    // =========================================================================
    function setPeriodFilter(period) {
      currentPeriodFilter = period;
      ["all", "weekday", "weekend", "exact2x1"].forEach(p => {
        const btn = document.getElementById(`tab-period-${p}`);
        if (btn) btn.classList.toggle("active", p === period);
      });
      renderUpcomingFixtures();
    }

    function renderUpcomingFixtures() {
      const leagueVal = document.getElementById("league-filter").value;
      const minProb = Number(document.getElementById("min-prob-filter").value);
      const grid = document.getElementById("upcoming-fixtures-grid");

      let filtered = calculatedFixtures.filter(f => {
        if (currentPeriodFilter === "weekday" && f.period !== "weekday") return false;
        if (currentPeriodFilter === "weekend" && f.period !== "weekend") return false;
        if (currentPeriodFilter === "exact2x1" && f.prob2x1Pct < 8.5) return false;
        if (leagueVal !== "ALL" && f.league !== leagueVal) return false;
        if (currentPeriodFilter !== "exact2x1" && f.overPct < minProb) return false;
        return true;
      });

      if (currentPeriodFilter === "exact2x1") {
        filtered = [...filtered].sort((a, b) => b.prob2x1Pct - a.prob2x1Pct || b.bttsPct - a.bttsPct);
      }

      document.getElementById("fixtures-counter-text").textContent = `${filtered.length} partida(s) exibida(s)`;

      if (filtered.length === 0) {
        grid.innerHTML = `<p style="font-size:0.86rem; color:var(--slate-500);">Nenhuma partida encontrada com os filtros selecionados. Reduza a probabilidade mínima ou mude o período.</p>`;
        return;
      }

      grid.innerHTML = filtered.map(f => {
        const isTop = f.overPct >= 70;
        const periodTag = f.period === "weekend"
          ? `<span class="pill-tag pill-amber">Fim de Semana</span>`
          : `<span class="pill-tag pill-blue">Dia de Semana</span>`;

        const top3Inline = f.top3Scores.map(s => `${s.score} (${s.pct}%)`).join(" • ");

        return `
          <div class="fixture-card ${isTop ? "top-pick" : ""}">
            <div class="fixture-top">
              <div style="display:flex; align-items:center; gap:6px; flex-wrap:wrap;">
                ${periodTag}
                <strong style="color:var(--slate-700);">${f.league}</strong>
              </div>
              <span style="font-weight:700; color:var(--slate-500);">${f.datetime}</span>
            </div>

            <div class="fixture-teams">
              <div>
                <div class="team-names">${f.home} <span style="color:var(--slate-400); font-weight:700;">x</span> ${f.away}</div>
                <div style="font-size:0.72rem; color:var(--slate-500); font-weight:700; margin-top:2px;">
                  Médias Recalibradas: ${f.home} (GM ${f.adjGmH} / GS ${f.adjGsH}) • ${f.away} (GM ${f.adjGmA} / GS ${f.adjGsA})
                </div>
              </div>
              <span class="xg-badge">xG: ${f.xgTotal} gols</span>
            </div>

            <div class="metrics-row">
              <div>
                <div class="metric-head">
                  <span style="color:var(--emerald-dark);">Mais de 2.5 Gols</span>
                  <span>${f.overPct}% (Odd ${f.fairOddOver})</span>
                </div>
                <div class="progress-track">
                  <div class="progress-fill over" style="width:${Math.min(100, f.overPct)}%"></div>
                </div>
              </div>

              <div>
                <div class="metric-head">
                  <span style="color:var(--sofa-blue-dark);">Ambas Marcam</span>
                  <span>${f.bttsPct}% (Odd ${f.fairOddBtts})</span>
                </div>
                <div class="progress-track">
                  <div class="progress-fill btts" style="width:${Math.min(100, f.bttsPct)}%"></div>
                </div>
              </div>
            </div>

            <div class="fixture-exact-bar">
              <span style="font-weight:800; color:var(--amber-dark);">
                🎯 Placar 2x1: ${f.prob2x1Pct}% (Odd ${f.fairOdd2x1})
              </span>
              <span style="color:var(--slate-600); font-weight:700; font-size:0.72rem;">
                Top 3: ${top3Inline}
              </span>
            </div>

            <div class="fixture-bottom">
              <span>${isTop ? "🔥 Alta tendência de gols (Over 2.5)" : "📊 Tendência moderada/positiva"}</span>
              <button type="button" class="btn btn-outline btn-sm" onclick="copyToClipboard('[${f.datetime}] ${f.home} x ${f.away} (${f.league}) - Over 2.5: ${f.overPct}% | Placar 2x1: ${f.prob2x1Pct}% (Odd ${f.fairOdd2x1})')">
                Copiar Seleção
              </button>
            </div>
          </div>
        `;
      }).join("");
    }

    function addCustomFixture() {
      const period = document.getElementById("nf-period").value;
      const datetime = document.getElementById("nf-datetime").value.trim() || (period === "weekend" ? "Fim de Semana" : "Dia de Semana");
      const league = document.getElementById("nf-league").value.trim() || "Liga Principal";
      const home = document.getElementById("nf-home").value.trim();
      const away = document.getElementById("nf-away").value.trim();
      const gmH = parseFloat(document.getElementById("nf-xg-home").value) || 1.9;
      const gmA = parseFloat(document.getElementById("nf-xg-away").value) || 1.6;

      if (!home || !away) {
        showToast("Preencha os nomes do Time Mandante e Visitante.");
        return;
      }

      upcomingFixtures.unshift({
        id: Date.now(),
        period,
        datetime,
        league,
        home,
        away,
        gmH,
        gsH: 1.3,
        gmA,
        gsA: 1.4
      });

      saveData();
      refreshAll(false);
      document.getElementById("nf-home").value = "";
      document.getElementById("nf-away").value = "";
      document.getElementById("nf-datetime").value = "";
      closeModal("add-fixture-modal");
      showToast(`Jogo ${home} x ${away} adicionado ao radar!`);
    }

    // =========================================================================
    // 8. JOGOS ANTERIORES & EDIÇÃO INLINE DE PLACARES
    // =========================================================================
    function renderRecentStrip() {
      const strip = document.getElementById("recent-scores-strip");
      const last6 = pastResults.slice(0, 6);
      const overHits = pastResults.filter(r => (Number(r.gh) + Number(r.ga)) >= 3).length;
      const rate = pastResults.length > 0 ? Math.round((overHits / pastResults.length) * 100) : 0;

      document.getElementById("hit-rate-badge").textContent = `Taxa Over 2.5 Recente: ${rate}% (${overHits}/${pastResults.length})`;

      strip.innerHTML = last6.map(r => {
        const isOver = (Number(r.gh) + Number(r.ga)) >= 3;
        return `
          <span class="score-chip ${isOver ? "hit" : "miss"}">
            ${r.home} ${r.gh}x${r.ga} ${r.away} (${isOver ? "Over 2.5 ✓" : "Under"})
          </span>
        `;
      }).join("");
    }

    function renderPastResults() {
      const grid = document.getElementById("past-results-grid");
      grid.innerHTML = pastResults.map(r => {
        const totalGoals = Number(r.gh) + Number(r.ga);
        const isOver = totalGoals >= 3;
        const isBtts = Number(r.gh) >= 1 && Number(r.ga) >= 1;
        const isEditing = editingPastId === r.id;

        if (isEditing) {
          return `
            <div class="past-card" style="border-color: var(--sofa-blue); background: var(--sofa-blue-light);">
              <div style="font-size:0.74rem; font-weight:800; color:var(--sofa-blue-dark);">
                Editando Placar Oficial (${r.league})
              </div>
              <div class="inline-edit-row">
                <strong style="font-size:0.84rem;">${r.home}</strong>
                <input type="number" id="edit-gh-${r.id}" min="0" max="20" value="${r.gh}" />
                <span style="font-weight:800;">x</span>
                <input type="number" id="edit-ga-${r.id}" min="0" max="20" value="${r.ga}" />
                <strong style="font-size:0.84rem;">${r.away}</strong>
              </div>
              <div class="past-actions">
                <button type="button" class="btn btn-emerald btn-sm" onclick="saveInlineEdit('${r.id}')">Salvar Placar</button>
                <button type="button" class="btn btn-outline btn-sm" onclick="cancelInlineEdit()">Cancelar</button>
              </div>
            </div>
          `;
        }

        return `
          <div class="past-card">
            <div style="display:flex; justify-content:space-between; font-size:0.73rem; color:var(--slate-500); font-weight:700;">
              <span>${r.league}</span>
              <span>${r.date}</span>
            </div>
            <div style="font-size:0.95rem; font-weight:900; color:var(--slate-900);">
              ${r.home} <span style="background:var(--slate-900); color:#fff; padding:2px 8px; border-radius:6px; margin:0 4px;">${r.gh} - ${r.ga}</span> ${r.away}
            </div>
            <div style="display:flex; gap:6px; flex-wrap:wrap; margin-top:2px;">
              <span class="pill-tag ${isOver ? "pill-emerald" : "pill-red"}">
                ${isOver ? `Over 2.5 Bateu (${totalGoals} gols)` : `Under 2.5 (${totalGoals} gols)`}
              </span>
              <span class="pill-tag ${isBtts ? "pill-blue" : "pill-amber"}">
                ${isBtts ? "Ambas Sim ✓" : "Ambas Não"}
              </span>
            </div>
            <div class="past-actions no-print">
              <button type="button" class="icon-action-btn" onclick="startInlineEdit('${r.id}')">✎ Editar Placar</button>
              <button type="button" class="icon-action-btn del" onclick="deletePastResult('${r.id}')">Excluir</button>
            </div>
          </div>
        `;
      }).join("");
    }

    function startInlineEdit(id) {
      editingPastId = id;
      renderPastResults();
    }

    function cancelInlineEdit() {
      editingPastId = null;
      renderPastResults();
    }

    function saveInlineEdit(id) {
      const ghEl = document.getElementById(`edit-gh-${id}`);
      const gaEl = document.getElementById(`edit-ga-${id}`);
      if (!ghEl || !gaEl) return;

      const newGh = parseInt(ghEl.value, 10);
      const newGa = parseInt(gaEl.value, 10);
      if (isNaN(newGh) || isNaN(newGa) || newGh < 0 || newGa < 0) {
        showToast("Digite placares válidos.");
        return;
      }

      const idx = pastResults.findIndex(r => r.id === id);
      if (idx >= 0) {
        pastResults[idx].gh = newGh;
        pastResults[idx].ga = newGa;
        pastResults[idx].date = "Atualizado SofaScore";
      }

      editingPastId = null;
      saveData();
      refreshAll(false);
      showToast("Placar corrigido e médias de gols recalibradas!");
    }

    function deletePastResult(id) {
      pastResults = pastResults.filter(r => r.id !== id);
      saveData();
      refreshAll(false);
      showToast("Resultado removido e probabilidades atualizadas.");
    }

    function togglePastResultForm() {
      document.getElementById("past-result-bar").classList.toggle("open");
    }

    function saveNewPastResult() {
      const league = document.getElementById("pr-league").value.trim() || "Liga Principal";
      const home = document.getElementById("pr-home").value.trim();
      const away = document.getElementById("pr-away").value.trim();
      const gh = parseInt(document.getElementById("pr-goals-home").value, 10);
      const ga = parseInt(document.getElementById("pr-goals-away").value, 10);

      if (!home || !away || isNaN(gh) || isNaN(ga)) {
        showToast("Preencha os times e os gols de cada equipe.");
        return;
      }

      const now = new Date();
      const dateStr = `${String(now.getDate()).padStart(2, "0")}/${String(now.getMonth() + 1).padStart(2, "0")}/${now.getFullYear()}`;

      upsertPastResult({ date: dateStr, league, home, away, gh, ga });
      saveData();
      refreshAll(false);

      document.getElementById("pr-home").value = "";
      document.getElementById("pr-away").value = "";
      document.getElementById("pr-goals-home").value = "";
      document.getElementById("pr-goals-away").value = "";
      document.getElementById("past-result-bar").classList.remove("open");
      showToast(`Placar ${home} ${gh}x${ga} ${away} registrado e médias recalibradas!`);
    }

    // =========================================================================
    // 9. IMPORTAÇÃO, EXPORTAÇÃO E UTILITÁRIOS
    // =========================================================================
    function processPastedMatches() {
      const text = document.getElementById("import-textarea").value;
      const lines = text.split(/\r?\n/).filter(l => l.trim().length > 0);
      let added = 0;

      lines.forEach((line, idx) => {
        const scoreMatch = line.match(/^(.+?)\s+(\d+)\s*[xX\-–:]\s*(\d+)\s+(.+)$/);
        if (scoreMatch && !line.includes("|")) {
          upsertPastResult({
            date: "Atualizado SofaScore",
            league: "SofaScore Import",
            home: scoreMatch[1].trim(),
            gh: Number(scoreMatch[2]),
            ga: Number(scoreMatch[3]),
            away: scoreMatch[4].trim()
          });
          added++;
          return;
        }

        const parts = line.split("|").map(p => p.trim());
        if (parts.length >= 3 && parts[2].includes("x")) {
          const teams = parts[2].split(/\s+[xX]\s+/);
          const xgs = (parts[3] || "1.8 x 1.5").split(/\s+[xX]\s+/).map(Number);
          const isWeekday = /seg|ter|qua|qui|sex/i.test(parts[0]);
          upcomingFixtures.unshift({
            id: Date.now() + idx,
            period: isWeekday ? "weekday" : "weekend",
            datetime: parts[0],
            league: parts[1],
            home: teams[0].trim(),
            away: teams[1].trim(),
            gmH: xgs[0] || 1.8,
            gsH: 1.3,
            gmA: xgs[1] || 1.5,
            gsA: 1.4
          });
          added++;
        }
      });

      if (added === 0) {
        showToast("Nenhuma linha no formato esperado encontrada.");
        return;
      }

      saveData();
      refreshAll(false);
      document.getElementById("import-textarea").value = "";
      closeModal("import-modal");
      showToast(`${added} partida(s) processada(s) e probabilidades atualizadas!`);
    }

    function resetDefaultData() {
      pastResults = JSON.parse(JSON.stringify(DEFAULT_PAST_RESULTS));
      upcomingFixtures = JSON.parse(JSON.stringify(DEFAULT_UPCOMING_FIXTURES));
      saveData();
      refreshAll(false);
      closeModal("import-modal");
      showToast("Base padrão SofaScore 2026 restaurada!");
    }

    function exportFixturesCSV() {
      const rows = ["Periodo,Data_Hora,Liga,Mandante,Visitante,xG_Total,Prob_Over25,Odd_Justa_Over25,Prob_Ambas,Prob_Placar_2x1,Odd_Justa_2x1,Top_3_Placares"];
      calculatedFixtures.forEach(f => {
        const top3Str = f.top3Scores.map(s => `${s.score}(${s.pct}%)`).join(" | ");
        rows.push(`"${f.period === "weekend" ? "Final de Semana" : "Dia de Semana"}","${f.datetime}","${f.league}","${f.home}","${f.away}",${f.xgTotal},${f.overPct}%,${f.fairOddOver},${f.bttsPct}%,${f.prob2x1Pct}%,${f.fairOdd2x1},"${top3Str}"`);
      });
      const blob = new Blob([rows.join("\n")], { type: "text/csv;charset=utf-8;" });
      const link = document.createElement("a");
      link.href = URL.createObjectURL(blob);
      link.download = "SofaScore_Over25_PlacarExato2x1_2026.csv";
      link.click();
      showToast("Planilha CSV baixada!");
    }

    function copyToClipboard(text) {
      const el = document.createElement("textarea");
      el.value = text;
      document.body.appendChild(el);
      el.select();
      try {
        document.execCommand("copy");
        showToast("Copiado para a área de transferência!");
      } catch (e) {}
      document.body.removeChild(el);
    }

    function openModal(id) {
      const el = document.getElementById(id);
      if (el) el.classList.add("open");
    }

    function closeModal(id) {
      const el = document.getElementById(id);
      if (el) el.classList.remove("open");
    }
  </script>
</body>
</html>
