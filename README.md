<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="theme-color" content="#0f172a" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="İtfaiye Portal" />
  <meta name="mobile-web-app-capable" content="yes" />
  <title>Murat ORTAÇ İtfaiye Portal (A/B/C/D)</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" />
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <script src="https://cdn.sheetjs.com/xlsx-0.20.1/package/dist/xlsx.full.min.js"></script>
  <style>
    :root {
      --sidebar-bg: #0f172a;
      --sidebar-accent: #1e293b;
      --fire-red: #dc2626;
      --fire-red-dark: #991b1b;
      --fire-amber: #f59e0b;
      --bg-main: #f1f5f9;
      --topbar-bg: #ffffff;
      --text-dark: #0f172a;
      --text-muted: #64748b;
      --border-light: #e2e8f0;
      --sidebar-width: 264px;
      --sidebar-collapsed-width: 76px;
      --safe-top: env(safe-area-inset-top, 0px);
      --safe-bottom: env(safe-area-inset-bottom, 0px);
      --safe-left: env(safe-area-inset-left, 0px);
      --safe-right: env(safe-area-inset-right, 0px);
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      -webkit-tap-highlight-color: transparent;
    }

    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: rgba(100, 116, 139, 0.35); border-radius: 999px; }
    ::-webkit-scrollbar-thumb:hover { background: rgba(100, 116, 139, 0.6); }

    html, body {
      background-color: var(--bg-main);
      color: var(--text-dark);
      height: 100%;
      width: 100%;
      max-width: 100vw;
      overflow: hidden;
      overscroll-behavior: none;
    }

    .app-shell {
      position: fixed;
      inset: 0;
      display: flex;
      flex-direction: row;
      width: 100vw;
      max-width: 100vw;
      height: 100vh;
      height: 100dvh;
      overflow: hidden;
      z-index: 1;
    }

    button:active, .module-card:active, .ops-card:active, .call-btn:active {
      transform: scale(0.985);
    }

    /* GİRİŞ HOŞGELDİNİZ BİLDİRİMİ (TOAST) */
    #login-welcome-toast {
      position: fixed;
      top: calc(18px + var(--safe-top));
      left: 50%;
      transform: translateX(-50%) translateY(-120%);
      background: linear-gradient(135deg, #0f172a 0%, #15803d 100%);
      color: #ffffff;
      border: 2px solid #86efac;
      border-radius: 14px;
      padding: 12px 20px;
      font-size: 13.5px;
      font-weight: 800;
      z-index: 10050;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.35);
      display: flex;
      align-items: center;
      gap: 10px;
      transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.3s ease;
      opacity: 0;
      pointer-events: none;
      max-width: 92vw;
      text-align: center;
    }
    #login-welcome-toast.show {
      transform: translateX(-50%) translateY(0);
      opacity: 1;
    }

    /* PORTAL GİRİŞ KİLİDİ EKRANI */
    #portal-lock-screen {
      position: fixed;
      inset: 0;
      background: radial-gradient(circle at top right, #7f1d1d 0%, #0f172a 68%);
      z-index: 9999;
      display: none;
      align-items: center;
      justify-content: center;
      padding: calc(18px + var(--safe-top)) calc(18px + var(--safe-right)) calc(18px + var(--safe-bottom)) calc(18px + var(--safe-left));
    }

    #portal-lock-screen.guest-fullscreen-active {
      padding: 0;
      background: #0f172a;
    }

    .lock-box {
      background: #ffffff;
      border-top: 6px solid var(--fire-red);
      border-radius: 24px;
      padding: 28px 22px;
      width: 100%;
      max-width: 410px;
      text-align: center;
      box-shadow: 0 25px 60px rgba(0, 0, 0, 0.5);
    }

    .lock-guest-shell {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      height: 100dvh;
      max-width: 100vw;
      max-height: 100dvh;
      background: #ffffff;
      border-radius: 0;
      overflow: hidden;
      display: none;
      flex-direction: column;
      box-shadow: none;
      border-top: none;
      z-index: 10000;
    }

    .lock-guest-bar {
      background: #0f172a;
      color: #ffffff;
      padding: calc(10px + var(--safe-top)) calc(14px + var(--safe-right)) 10px calc(14px + var(--safe-left));
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      flex-wrap: nowrap;
      border-bottom: 2px solid var(--fire-amber);
      flex-shrink: 0;
    }

    .lock-guest-iframe {
      flex: 1;
      width: 100%;
      height: 100%;
      min-height: 0;
      border: none;
      background: #ffffff;
      padding-bottom: var(--safe-bottom);
      -webkit-overflow-scrolling: touch;
      touch-action: pan-y;
    }

    .lock-icon {
      width: 64px;
      height: 64px;
      background: #fef2f2;
      color: var(--fire-red);
      border-radius: 20px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 28px;
      margin: 0 auto 14px;
      border: 2px solid #fecaca;
    }

    /* SOL MENÜ */
    .sidebar {
      width: var(--sidebar-width);
      min-width: var(--sidebar-width);
      background-color: var(--sidebar-bg);
      color: #fff;
      display: flex;
      flex-direction: column;
      height: 100%;
      transition: width 0.25s ease, min-width 0.25s ease, transform 0.28s cubic-bezier(0.22, 1, 0.36, 1);
      z-index: 1000;
      box-shadow: 4px 0 24px rgba(0, 0, 0, 0.2);
      padding-top: var(--safe-top);
      padding-left: var(--safe-left);
    }

    .sidebar.collapsed { width: var(--sidebar-collapsed-width); min-width: var(--sidebar-collapsed-width); }
    .sidebar.collapsed .brand-title,
    .sidebar.collapsed .nav-item span,
    .sidebar.collapsed .btn-text { display: none; }
    .sidebar.collapsed .brand-header { justify-content: center; padding: 16px 10px; }
    .sidebar.collapsed .nav-item { justify-content: center; padding: 13px 0; }
    .sidebar.collapsed .call-btn,
    .sidebar.collapsed .admin-btn { padding: 11px 0; }

    .brand-header {
      padding: 16px;
      background: linear-gradient(135deg, #dc2626 0%, #7f1d1d 100%);
      display: flex;
      align-items: center;
      gap: 12px;
      border-bottom: 2px solid rgba(251, 191, 36, 0.45);
    }

    .brand-logo {
      width: 44px;
      height: 44px;
      background: #ffffff;
      color: var(--fire-red);
      border-radius: 13px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 21px;
      flex-shrink: 0;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.22);
    }

    .brand-title h1 { font-size: 15px; font-weight: 900; color: #ffffff; line-height: 1.2; white-space: nowrap; }
    .brand-title span { font-size: 11px; color: #fde047; font-weight: 700; letter-spacing: 0.8px; text-transform: uppercase; display: block; margin-top: 2px; }

    .nav-menu {
      flex: 1;
      overflow-y: auto;
      -webkit-overflow-scrolling: touch;
      padding: 12px 10px;
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    .nav-section-label {
      font-size: 10px;
      font-weight: 800;
      color: #94a3b8;
      letter-spacing: 0.7px;
      text-transform: uppercase;
      padding: 8px 12px 4px;
    }

    .sidebar.collapsed .nav-section-label { display: none; }

    .nav-item {
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 12px 14px;
      border-radius: 13px;
      color: #cbd5e1;
      font-weight: 600;
      font-size: 13px;
      cursor: pointer;
      transition: all 0.18s ease;
      border: none;
      background: transparent;
      width: 100%;
      text-align: left;
      white-space: nowrap;
      min-height: 44px;
    }

    .nav-item i { width: 22px; text-align: center; font-size: 15px; color: var(--fire-amber); flex-shrink: 0; }
    .nav-item:hover { background-color: var(--sidebar-accent); color: #ffffff; }
    .nav-item.active {
      background: linear-gradient(90deg, var(--fire-red) 0%, #b91c1c 100%);
      color: #ffffff;
      box-shadow: 0 4px 14px rgba(220, 38, 38, 0.45);
    }
    .nav-item.active i { color: #ffffff; }

    .sidebar-footer {
      padding: 12px 10px calc(12px + var(--safe-bottom)) 10px;
      border-top: 1px solid #1e293b;
      display: flex;
      flex-direction: column;
      gap: 8px;
      background: #090d16;
    }

    .call-btn {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      background: linear-gradient(135deg, #16a34a 0%, #15803d 100%);
      color: white;
      text-decoration: none;
      padding: 11px;
      border-radius: 12px;
      font-weight: 700;
      font-size: 13px;
      min-height: 44px;
      box-shadow: 0 4px 12px rgba(22, 163, 74, 0.3);
    }

    .admin-btn {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      background-color: #1e293b;
      color: #fbbf24;
      border: 1px solid #334155;
      padding: 11px;
      border-radius: 12px;
      font-weight: 700;
      font-size: 13px;
      cursor: pointer;
      min-height: 44px;
    }
    .admin-btn:hover, .admin-btn.active { background-color: #fbbf24; color: #0f172a; }

    /* ANA İÇERİK ALANI */
    .main-content {
      flex: 1;
      display: flex;
      flex-direction: column;
      height: 100%;
      width: 100%;
      min-width: 0;
      max-width: 100%;
      background-color: var(--bg-main);
      position: relative;
      overflow: hidden;
    }

    .top-bar {
      min-height: calc(54px + var(--safe-top));
      padding: calc(8px + var(--safe-top)) calc(12px + var(--safe-right)) 8px calc(12px + var(--safe-left));
      background-color: var(--topbar-bg);
      border-bottom: 1px solid var(--border-light);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      box-shadow: 0 2px 10px rgba(15, 23, 42, 0.04);
      z-index: 30;
    }

    .top-left { display: flex; align-items: center; gap: 7px; min-width: 0; flex: 1; }

    .toggle-btn {
      background: #f1f5f9;
      color: var(--text-dark);
      border: 1px solid #cbd5e1;
      width: 38px;
      height: 38px;
      border-radius: 11px;
      font-size: 15px;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .back-btn {
      background: #0f172a;
      color: #ffffff;
      border: 1px solid #0f172a;
      height: 38px;
      padding: 0 11px;
      border-radius: 11px;
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 5px;
      flex-shrink: 0;
      white-space: nowrap;
    }
    .back-btn:hover { background: var(--fire-red); border-color: var(--fire-red); }

    .active-tab-badge {
      display: flex;
      align-items: center;
      gap: 7px;
      background: #fef2f2;
      border: 1px solid #fecaca;
      padding: 6px 12px;
      border-radius: 999px;
      min-width: 0;
      max-width: 100%;
    }

    .session-user-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: #f0fdf4;
      border: 1px solid #86efac;
      color: #166534;
      padding: 5px 10px;
      border-radius: 999px;
      font-size: 11.5px;
      font-weight: 800;
      white-space: nowrap;
      max-width: 220px;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .pulse-dot {
      width: 8px;
      height: 8px;
      background-color: var(--fire-red);
      border-radius: 50%;
      flex-shrink: 0;
      animation: pulseGlow 1.8s infinite;
    }

    @keyframes pulseGlow {
      0% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0.6); }
      70% { box-shadow: 0 0 0 7px rgba(220, 38, 38, 0); }
      100% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0); }
    }

    #current-page-title {
      font-size: 12.5px;
      font-weight: 800;
      color: var(--fire-red-dark);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .top-actions { display: flex; gap: 6px; flex-shrink: 0; align-items: center; }

    .action-btn {
      background: #ffffff;
      color: var(--text-dark);
      border: 1px solid #cbd5e1;
      padding: 7px 11px;
      border-radius: 10px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      text-decoration: none;
      white-space: nowrap;
      min-height: 36px;
    }
    .action-btn.primary-action { background: var(--fire-red); color: #ffffff; border-color: var(--fire-red); }
    .action-btn.logout-action { background: #0f172a; color: #fbbf24; border-color: #0f172a; }
    .action-btn.logout-action:hover { background: #991b1b; color: #ffffff; border-color: #991b1b; }

    /* ÜST BİLDİRİM ŞERİDİ (15 SANİYE GÖRÜNÜR) */
    #top-announcement-banner {
      display: none;
      position: relative;
      background: linear-gradient(90deg, #991b1b 0%, #dc2626 55%, #b45309 100%);
      color: #ffffff;
      padding: 10px 14px;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      z-index: 28;
      box-shadow: 0 6px 18px rgba(153, 27, 27, 0.28);
      border-bottom: 2px solid #fbbf24;
    }

    .banner-left { display: flex; align-items: center; gap: 10px; min-width: 0; flex: 1; cursor: pointer; }
    .banner-icon { width: 30px; height: 30px; border-radius: 9px; background: rgba(255, 255, 255, 0.18); color: #fde047; display: flex; align-items: center; justify-content: center; font-size: 14px; flex-shrink: 0; }
    .banner-content { min-width: 0; flex: 1; }
    .banner-tag { font-size: 10px; font-weight: 800; text-transform: uppercase; letter-spacing: 0.5px; color: #fde047; }
    .banner-text { font-size: 12.5px; font-weight: 700; color: #ffffff; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; margin-top: 1px; }
    .banner-right { display: flex; align-items: center; gap: 6px; flex-shrink: 0; }
    .banner-timer-pill { background: rgba(15, 23, 42, 0.45); border: 1px solid rgba(255, 255, 255, 0.25); color: #fde047; font-size: 11px; font-weight: 800; padding: 4px 8px; border-radius: 999px; white-space: nowrap; }
    .banner-open-btn { background: #ffffff; color: #991b1b; border: none; padding: 5px 10px; border-radius: 8px; font-size: 11px; font-weight: 800; cursor: pointer; white-space: nowrap; }
    .banner-close-btn { background: rgba(15, 23, 42, 0.35); color: #ffffff; border: none; width: 28px; height: 28px; border-radius: 8px; cursor: pointer; display: flex; align-items: center; justify-content: center; font-size: 13px; }
    .banner-progress-bar { position: absolute; left: 0; bottom: 0; height: 3px; background: #fde047; width: 100%; transition: width 1s linear; }

    /* İÇERİK GÖRÜNTÜLEYİCİ */
    .content-viewer {
      flex: 1;
      position: relative;
      width: 100%;
      max-width: 100%;
      height: 100%;
      background: var(--bg-main);
      overflow: hidden;
    }

    .view-panel {
      display: none;
      position: absolute;
      inset: 0;
      width: 100%;
      max-width: 100%;
      overflow-y: auto;
      overflow-x: hidden;
      -webkit-overflow-scrolling: touch;
      padding: 18px 16px calc(32px + var(--safe-bottom)) 16px;
      background:
        radial-gradient(circle at 95% 5%, rgba(220, 38, 38, 0.08) 0%, transparent 45%),
        radial-gradient(circle at 5% 95%, rgba(245, 158, 11, 0.08) 0%, transparent 45%),
        #f1f5f9;
      z-index: 10;
    }

    .view-panel.iframe-panel { padding: 0; overflow: hidden; background: #ffffff; }
    #home-dashboard { display: block; }

    .panel-wrapper {
      width: 100%;
      max-width: 1280px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 18px;
      min-width: 0;
    }

    /* SİTE İÇİ ÖZEL SEKME IFRAME */
    .custom-tab-shell { display: flex; flex-direction: column; width: 100%; height: 100%; }
    .custom-tab-bar { background: #ffffff; border-bottom: 1px solid var(--border-light); padding: 8px 14px; display: flex; align-items: center; justify-content: space-between; gap: 10px; flex-wrap: wrap; z-index: 12; }
    .custom-tab-url-pill { font-size: 11.5px; color: #475569; background: #f8fafc; border: 1px solid #e2e8f0; padding: 5px 10px; border-radius: 8px; max-width: 520px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; font-weight: 600; }
    .custom-tab-iframe { flex: 1; width: 100%; height: 100%; border: none; background: #ffffff; }

    /* HERO KARTI */
    .fire-hero {
      position: relative;
      background: linear-gradient(135deg, #0f172a 0%, #1e293b 48%, #7f1d1d 100%);
      border-radius: 22px;
      padding: 22px 24px;
      color: #ffffff;
      overflow: hidden;
      box-shadow: 0 18px 40px rgba(15, 23, 42, 0.22);
      border-bottom: 5px solid var(--fire-amber);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 18px;
      flex-wrap: wrap;
      width: 100%;
    }
    .hero-stripe { position: absolute; top: 0; left: 0; right: 0; height: 6px; background: repeating-linear-gradient(-45deg, #dc2626, #dc2626 14px, #f59e0b 14px, #f59e0b 28px); }
    .hero-left { display: flex; align-items: center; gap: 16px; z-index: 1; min-width: 0; flex: 1 1 320px; }
    .fire-emblem { width: 64px; height: 64px; border-radius: 19px; background: linear-gradient(145deg, #ef4444 0%, #991b1b 100%); border: 3px solid #fbbf24; display: flex; align-items: center; justify-content: center; font-size: 30px; color: #ffffff; flex-shrink: 0; box-shadow: 0 12px 26px rgba(220, 38, 38, 0.45); }
    .hero-badge { display: inline-flex; align-items: center; gap: 7px; background: rgba(22, 163, 74, 0.24); border: 1px solid rgba(74, 222, 128, 0.55); color: #86efac; padding: 4px 12px; border-radius: 999px; font-size: 11px; font-weight: 800; letter-spacing: 0.6px; text-transform: uppercase; margin-bottom: 8px; }
    .hero-badge .dot { width: 8px; height: 8px; background: #22c55e; border-radius: 50%; box-shadow: 0 0 8px #22c55e; }
    .hero-title { font-size: 21px; font-weight: 900; letter-spacing: -0.3px; line-height: 1.22; margin-bottom: 5px; word-break: break-word; }
    .hero-sub { font-size: 13px; color: #cbd5e1; font-weight: 500; word-break: break-word; }
    .hero-right { display: flex; align-items: center; gap: 12px; z-index: 1; flex-wrap: wrap; }
    .clock-card { background: rgba(15, 23, 42, 0.75); border: 1px solid rgba(255, 255, 255, 0.16); backdrop-filter: blur(8px); padding: 12px 18px; border-radius: 18px; text-align: right; min-width: 180px; }
    .clock-time { font-size: 23px; font-weight: 900; color: #fbbf24; letter-spacing: 1px; line-height: 1.1; }
    .clock-date { font-size: 12px; color: #e2e8f0; margin-top: 4px; font-weight: 600; }

    .section-heading { display: flex; align-items: center; justify-content: space-between; gap: 10px; flex-wrap: wrap; width: 100%; }
    .section-heading h3 { font-size: 14px; font-weight: 800; color: #0f172a; display: flex; align-items: center; gap: 8px; text-transform: uppercase; letter-spacing: 0.4px; }
    .section-heading h3 i { color: var(--fire-red); }

    /* KART IZGARASI */
    .modules-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 14px; width: 100%; }
    .module-card { background: #ffffff; border: 1px solid var(--border-light); border-radius: 19px; padding: 17px; display: flex; flex-direction: column; justify-content: space-between; gap: 12px; cursor: pointer; transition: all 0.2s ease; position: relative; overflow: hidden; text-align: left; min-width: 0; width: 100%; box-shadow: 0 4px 14px rgba(15, 23, 42, 0.04); }
    .module-card::after { content: ""; position: absolute; top: 0; left: 0; width: 5px; height: 100%; background: var(--card-accent, var(--fire-red)); }
    .module-card:hover { transform: translateY(-2px); box-shadow: 0 12px 24px rgba(15, 23, 42, 0.1); border-color: #cbd5e1; }
    .module-top { display: flex; align-items: center; justify-content: space-between; }
    .module-icon { width: 46px; height: 46px; border-radius: 14px; background: var(--card-soft, #fef2f2); color: var(--card-accent, var(--fire-red)); display: flex; align-items: center; justify-content: center; font-size: 20px; flex-shrink: 0; }
    .module-arrow { width: 30px; height: 30px; border-radius: 999px; background: #f8fafc; color: #64748b; display: flex; align-items: center; justify-content: center; font-size: 12px; flex-shrink: 0; }
    .module-card:hover .module-arrow { background: var(--card-accent, var(--fire-red)); color: #ffffff; }
    .module-info h4 { font-size: 15px; font-weight: 800; color: #0f172a; margin-bottom: 4px; word-break: break-word; }
    .module-info p { font-size: 12px; color: #64748b; line-height: 1.4; word-break: break-word; }

    .bottom-ops-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 14px; width: 100%; }
    .ops-card { background: #ffffff; border: 1px solid var(--border-light); border-radius: 18px; padding: 15px 17px; display: flex; align-items: center; gap: 14px; text-decoration: none; color: var(--text-dark); transition: all 0.2s ease; box-shadow: 0 4px 12px rgba(15, 23, 42, 0.03); min-height: 74px; min-width: 0; width: 100%; cursor: pointer; }
    .ops-card.emergency { background: linear-gradient(135deg, #16a34a 0%, #15803d 100%); color: #ffffff; border: none; }
    .ops-card.emergency small { color: #dcfce7; }
    .ops-icon { width: 44px; height: 44px; border-radius: 13px; display: flex; align-items: center; justify-content: center; font-size: 19px; flex-shrink: 0; }
    .ops-text { min-width: 0; flex: 1; }
    .ops-text strong { display: block; font-size: 13.5px; font-weight: 800; word-break: break-word; }
    .ops-text small { display: block; font-size: 11.5px; color: #64748b; margin-top: 2px; word-break: break-word; }

    /* JAVA FORM TARZINDA MODÜL KARTLARI & LİSTELERİ */
    .java-card { background: #ffffff; border: 1px solid #cbd5e1; border-top: 4px solid #0f172a; border-radius: 16px; padding: 16px; box-shadow: 0 4px 14px rgba(15, 23, 42, 0.05); width: 100%; max-width: 100%; min-width: 0; }
    .java-card-header { display: flex; align-items: center; justify-content: space-between; gap: 10px; flex-wrap: wrap; padding-bottom: 10px; margin-bottom: 14px; border-bottom: 1.5px solid #e2e8f0; }
    .java-card-title { font-size: 14px; font-weight: 900; color: #0f172a; display: flex; align-items: center; gap: 8px; text-transform: uppercase; letter-spacing: 0.3px; }
    .java-card-title i { color: var(--fire-red); }
    .java-form-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; width: 100%; }
    .java-field { display: flex; flex-direction: column; min-width: 0; width: 100%; }
    .java-field.span-2 { grid-column: 1 / -1; }
    .java-label { font-size: 11px; font-weight: 800; color: #334155; margin-bottom: 5px; text-transform: uppercase; letter-spacing: 0.3px; }
    .java-input-group { display: flex; align-items: stretch; gap: 6px; width: 100%; min-width: 0; }
    .java-input-group .java-input { flex: 1; min-width: 0; }
    .java-input, .java-select, .java-textarea { width: 100%; min-width: 0; max-width: 100%; padding: 10px 12px; border: 1.5px solid #94a3b8; border-radius: 9px; background: #f8fafc; color: #0f172a; font-size: 13.5px; font-weight: 600; min-height: 42px; }
    .java-input:focus, .java-select:focus, .java-textarea:focus { outline: none; background: #ffffff; border-color: var(--fire-red); box-shadow: 0 0 0 3px rgba(220, 38, 38, 0.12); }
    .java-input[readonly], .java-select:disabled { background: #e2e8f0; color: #1e293b; font-weight: 800; cursor: not-allowed; }
    .java-textarea { min-height: 68px; resize: vertical; }

    .checkbox-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(165px, 1fr)); gap: 6px; background: #f8fafc; border: 1.5px solid #cbd5e1; border-radius: 10px; padding: 8px; max-height: 150px; overflow-y: auto; width: 100%; }
    .chk-item { display: flex; align-items: center; gap: 6px; background: #ffffff; border: 1px solid #e2e8f0; border-radius: 7px; padding: 6px 8px; font-size: 12px; font-weight: 700; color: #1e293b; cursor: pointer; min-width: 0; }
    .chk-item input[type="checkbox"] { width: 15px; height: 15px; accent-color: var(--fire-red); flex-shrink: 0; }
    .chk-item span { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }

    .btn-row-java { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; margin-top: 14px; }
    .j-btn { border: none; border-radius: 10px; padding: 10px 15px; font-size: 12.5px; font-weight: 800; cursor: pointer; display: inline-flex; align-items: center; justify-content: center; gap: 6px; min-height: 40px; white-space: nowrap; text-decoration: none; }
    .j-btn-red { background: #dc2626; color: #fff; }
    .j-btn-green { background: #16a34a; color: #fff; }
    .j-btn-blue { background: #2563eb; color: #fff; }
    .j-btn-dark { background: #0f172a; color: #fff; }
    .j-btn-amber { background: #d97706; color: #fff; }
    .j-btn-light { background: #f1f5f9; color: #1e293b; border: 1px solid #cbd5e1; }
    .j-btn-sm { padding: 6px 10px; min-height: 32px; font-size: 11.5px; border-radius: 8px; }
    .j-btn:disabled { opacity: 0.48; cursor: not-allowed; }

    /* HİDRANT HARİTA & DURUM RENKLENDİRME */
    #hydrant-map-container { width: 100%; height: 390px; border-radius: 14px; border: 1.5px solid #cbd5e1; overflow: hidden; z-index: 1; background: #e2e8f0; }
    .hydrant-legend { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 12px; align-items: center; }
    .hydrant-filter-pill { display: inline-flex; align-items: center; gap: 6px; padding: 6px 11px; border-radius: 999px; font-size: 11.5px; font-weight: 800; border: 1.5px solid #cbd5e1; background: #f8fafc; color: #1e293b; cursor: pointer; transition: all 0.15s ease; }
    .hydrant-filter-pill.active { border-color: #0f172a; background: #0f172a; color: #ffffff; box-shadow: 0 3px 10px rgba(15, 23, 42, 0.18); }
    .hydrant-dot { width: 10px; height: 10px; border-radius: 50%; display: inline-block; flex-shrink: 0; }
    .hydrant-pin-marker { background: transparent; border: none; }
    .hydrant-pin-bubble { width: 28px; height: 28px; border-radius: 50% 50% 50% 0; transform: rotate(-45deg); display: flex; align-items: center; justify-content: center; border: 2.5px solid #ffffff; box-shadow: 0 4px 10px rgba(15, 23, 42, 0.35); }
    .hydrant-pin-bubble i { transform: rotate(45deg); color: #ffffff; font-size: 12px; }
    .hydrant-status-badge { display: inline-flex; align-items: center; gap: 5px; padding: 3px 9px; border-radius: 999px; font-size: 11px; font-weight: 800; white-space: nowrap; }
    .hydrant-popup-box { font-size: 12px; line-height: 1.45; min-width: 190px; }
    .hydrant-popup-box strong { font-size: 13px; color: #0f172a; display: block; margin-bottom: 4px; }
    .hydrant-popup-btn { display: inline-flex; align-items: center; gap: 5px; margin-top: 7px; padding: 5px 9px; border-radius: 7px; border: none; cursor: pointer; background: #16a34a; color: #ffffff; font-weight: 700; font-size: 11px; }

    /* FİLTRE ÇUBUĞU */
    .filter-bar-java { display: grid; grid-template-columns: repeat(auto-fit, minmax(175px, 1fr)); gap: 8px; margin-bottom: 12px; width: 100%; }

    /* ALT KISIMDA LİSTELENEN VERİ TABLOSU */
    .data-table-wrap { width: 100%; max-width: 100%; overflow-x: auto; -webkit-overflow-scrolling: touch; border: 1px solid #cbd5e1; border-radius: 12px; background: #ffffff; }
    table.records-table { width: 100%; border-collapse: collapse; font-size: 12px; text-align: left; }
    table.records-table th { background: #0f172a; color: #ffffff; font-weight: 800; padding: 10px 10px; border-bottom: 2px solid var(--fire-amber); white-space: nowrap; font-size: 11px; text-transform: uppercase; }
    table.records-table td { padding: 9px 10px; border-bottom: 1px solid #e2e8f0; color: #1e293b; vertical-align: top; max-width: 240px; word-wrap: break-word; }
    table.records-table tr:nth-child(even) td { background: #f8fafc; }
    table.records-table tr:hover td { background: #fef2f2; }

    /* DUYURULAR & ACİL TELEFONLAR */
    .announcements-header-card { background: linear-gradient(135deg, #0f172a 0%, #1e293b 55%, #7f1d1d 100%); border-bottom: 4px solid var(--fire-amber); border-radius: 18px; padding: 18px 20px; color: #ffffff; display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap; }
    .announcement-card { background: #ffffff; border: 1px solid var(--border-light); border-left: 5px solid var(--fire-red); border-radius: 16px; padding: 16px 18px; box-shadow: 0 4px 14px rgba(15, 23, 42, 0.05); display: flex; flex-direction: column; gap: 10px; }
    .announcement-meta { display: flex; align-items: center; justify-content: space-between; gap: 10px; flex-wrap: wrap; border-bottom: 1px solid #f1f5f9; padding-bottom: 8px; }
    .announcement-author { display: flex; align-items: center; gap: 10px; }
    .author-avatar { width: 34px; height: 34px; border-radius: 10px; background: #fef2f2; color: var(--fire-red); display: flex; align-items: center; justify-content: center; font-size: 14px; border: 1px solid #fecaca; }
    .announcement-badge { background: #fef2f2; color: #b91c1c; border: 1px solid #fecaca; padding: 4px 10px; border-radius: 999px; font-size: 10.5px; font-weight: 800; }
    .announcement-title { font-size: 15.5px; font-weight: 800; color: #0f172a; }
    .announcement-body { font-size: 13.5px; color: #334155; line-height: 1.55; white-space: pre-line; }
    .announcement-image-wrap { border-radius: 12px; overflow: hidden; border: 1px solid var(--border-light); background: #0f172a; max-height: 400px; display: flex; align-items: center; justify-content: center; cursor: zoom-in; }
    .announcement-image-wrap img { width: 100%; max-height: 400px; object-fit: contain; }

    .sabit-hatlar { display: flex; flex-direction: column; gap: 9px; max-width: 560px; width: 100%; }
    .hat-kart { display: flex; align-items: center; justify-content: space-between; gap: 10px; padding: 12px 15px; border-radius: 10px; color: #ffffff; box-shadow: 0 2px 6px rgba(0,0,0,0.12); }
    .hat-bilgi { display: flex; align-items: center; gap: 10px; font-weight: 700; font-size: 13px; min-width: 0; }
    .hat-metin { word-break: break-word; }
    .btn-ara { background-color: #ffffff; color: #1e293b; padding: 6px 14px; border-radius: 7px; text-decoration: none; font-weight: 800; font-size: 12px; white-space: nowrap; flex-shrink: 0; }

    .btn-ihbar { background-color: #dc2626; }
    .btn-itfaiye { background-color: #d97706; }
    .btn-elektrik { background-color: #0284c7; }
    .btn-dogalgaz { background-color: #16a34a; }
    .btn-aksa { background-color: #ea580c; }
    .btn-afad { background-color: #c2410c; }
    .btn-altyapi { background-color: #0891b2; }
    .btn-kepce { background-color: #475569; }
    .btn-fatih { background-color: #7c3aed; }
    .btn-Mrtortc { background-color: #334155; }
    .btn-jandarma { background-color: #1e3a8a; }
    .btn-otoyol { background-color: #1d4ed8; }
    .btn-osgb { background-color: #0f766e; }

    /* ADMIN PANELİ */
    .admin-card { background: #ffffff; border: 1px solid var(--border-light); border-top: 4px solid var(--fire-red); border-radius: 18px; padding: 18px; width: 100%; }
    .admin-card h2 { font-size: 16px; font-weight: 800; color: var(--text-dark); margin-bottom: 14px; display: flex; align-items: center; gap: 8px; border-bottom: 1px solid var(--border-light); padding-bottom: 10px; }
    .info-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 10px; }
    .info-box { background: #f8fafc; padding: 12px 14px; border-radius: 12px; border: 1px solid var(--border-light); border-left: 4px solid var(--fire-red); }
    .info-box small { color: var(--text-muted); font-size: 11px; display: block; margin-bottom: 2px; }
    .status-btn-group { display: flex; gap: 10px; margin-bottom: 12px; flex-wrap: wrap; }
    .status-btn { flex: 1; min-width: 160px; min-height: 44px; padding: 10px 14px; border-radius: 12px; border: 2px solid #cbd5e1; background: #f8fafc; color: #334155; font-weight: 800; font-size: 13px; cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 8px; }
    .status-btn.active-mode.selected { background: #16a34a; border-color: #15803d; color: #ffffff; }
    .status-btn.passive-mode.selected { background: #dc2626; border-color: #991b1b; color: #ffffff; }
    .badge-aktif { background: #dcfce7; color: #166534; padding: 3px 9px; border-radius: 999px; font-size: 11px; font-weight: 800; white-space: nowrap; }
    .badge-pasif { background: #fee2e2; color: #991b1b; padding: 3px 9px; border-radius: 999px; font-size: 11px; font-weight: 800; white-space: nowrap; }
    .badge-gizli { background: #e2e8f0; color: #0f172a; padding: 3px 9px; border-radius: 999px; font-size: 11px; font-weight: 800; white-space: nowrap; margin-left: 4px; }

    /* PIN / DÜZENLEME MODALLARI */
    .modal-backdrop { position: fixed; inset: 0; background: rgba(15, 23, 42, 0.65); display: none; align-items: center; justify-content: center; padding: 16px; z-index: 9800; }
    .modal-box { background: #ffffff; width: 100%; max-width: 440px; border-radius: 16px; padding: 20px; text-align: center; box-shadow: 0 20px 45px rgba(0, 0, 0, 0.35); border-top: 5px solid var(--fire-red); max-height: 90vh; overflow-y: auto; }
    #image-lightbox { display: none; position: fixed; inset: 0; background: rgba(15, 23, 42, 0.92); z-index: 9950; align-items: center; justify-content: center; padding: 18px; cursor: zoom-out; }
    #image-lightbox img { max-width: 96vw; max-height: 90vh; border-radius: 14px; }

    body.fullscreen-mode .sidebar,
    body.fullscreen-mode .top-bar,
    body.fullscreen-mode #top-announcement-banner { display: none !important; }
    body.fullscreen-mode .content-viewer { position: fixed; inset: 0; height: 100dvh; width: 100vw; z-index: 1500; }
    #exit-fullscreen-btn { display: none; position: fixed; bottom: calc(16px + var(--safe-bottom)); right: calc(16px + var(--safe-right)); z-index: 2000; background: var(--sidebar-bg); color: #fff; border: 2px solid var(--fire-amber); padding: 10px 15px; border-radius: 999px; font-size: 12.5px; font-weight: 700; cursor: pointer; align-items: center; gap: 7px; box-shadow: 0 10px 25px rgba(0, 0, 0, 0.4); }
    body.fullscreen-mode #exit-fullscreen-btn { display: flex; }
    .overlay { display: none; position: fixed; inset: 0; background: rgba(15, 23, 42, 0.62); backdrop-filter: blur(2px); z-index: 999; }

    /* MOBİL APP UYUMU */
    @media (max-width: 768px) {
      .sidebar { position: fixed; left: 0; top: 0; bottom: 0; width: min(82vw, 286px); min-width: min(82vw, 286px); transform: translateX(-100%); border-top-right-radius: 22px; border-bottom-right-radius: 22px; }
      .sidebar.open { transform: translateX(0); }
      .sidebar.collapsed .brand-title,
      .sidebar.collapsed .nav-item span,
      .sidebar.collapsed .btn-text { display: inline-block; }
      .overlay.open { display: block; }
      .back-btn span { display: none; }
      .back-btn { width: 38px; padding: 0; }
      .action-btn span { display: none; }
      .action-btn { width: 36px; height: 36px; padding: 0; justify-content: center; }
      .session-user-pill { display: none; }
      .view-panel { padding: 12px 10px calc(28px + var(--safe-bottom)) 10px; }
      .view-panel.iframe-panel { padding: 0; }
      .fire-hero { padding: 16px; border-radius: 18px; }
      .hero-title { font-size: 17.5px; }
      .fire-emblem { width: 52px; height: 52px; font-size: 24px; border-radius: 15px; }
      .clock-card { width: 100%; text-align: left; display: flex; align-items: center; justify-content: space-between; padding: 11px 14px; }
      .clock-time { font-size: 19px; }
      .modules-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 10px; }
      .module-card { padding: 13px; border-radius: 16px; gap: 8px; }
      .module-icon { width: 38px; height: 38px; font-size: 16px; border-radius: 11px; }
      .module-info h4 { font-size: 13px; }
      .module-info p { font-size: 11px; }
      .java-form-grid { grid-template-columns: minmax(0, 1fr); gap: 10px; }
      .java-field.span-2 { grid-column: 1 / -1; }
      .checkbox-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .banner-open-btn { display: none; }
      #hydrant-map-container { height: 310px; }
      .lock-guest-bar { padding: calc(8px + var(--safe-top)) calc(10px + var(--safe-right)) 8px calc(10px + var(--safe-left)); font-size: 12px; }
    }
    @media (max-width: 360px) { .modules-grid { grid-template-columns: minmax(0, 1fr); } }

    /* A4 PDF ÇIKTISI */
    @media print {
      @page { size: A4 landscape; margin: 10mm; }
      body, html { overflow: visible !important; height: auto !important; background: #ffffff !important; }
      body * { visibility: hidden !important; }
      #printableModuleSection, #printableModuleSection * { visibility: visible !important; }
      #printableModuleSection { position: static !important; display: block !important; width: 100% !important; max-width: 100% !important; height: auto !important; overflow: visible !important; box-shadow: none !important; border: none !important; padding: 0 !important; margin: 0 !important; background: #ffffff !important; }
      .no-print, #printableModuleSection .no-print { display: none !important; }
      .data-table-wrap { overflow: visible !important; border: none !important; }
      table.records-table { width: 100% !important; font-size: 9pt !important; border-collapse: collapse !important; }
      table.records-table th, table.records-table td { border: 1px solid #334155 !important; padding: 4px 5px !important; color: #000000 !important; background: #ffffff !important; }
      table.records-table th { background: #e2e8f0 !important; }
    }
  </style>
</head>
<body>

  <!-- GİRİŞ HOŞGELDİNİZ BİLDİRİMİ -->
  <div id="login-welcome-toast">
    <i class="fa-solid fa-circle-check" style="color:#86efac;font-size:18px;"></i>
    <span id="login-welcome-text">Giriş başarılı</span>
  </div>

  <!-- PORTAL GİRİŞ EKRANI -->
  <div id="portal-lock-screen">
    <div class="lock-box" id="portal-login-card">
      <div class="lock-icon"><i class="fa-solid fa-fire-extinguisher"></i></div>
      <h2 style="font-size: 20px; font-weight: 800; color: #0f172a; margin-bottom: 6px;">Murat ORTAÇ İtfaiye Portal</h2>
      <p style="font-size: 13px; color: #64748b; margin-bottom: 16px;">Kendi vardiyanızı seçerek T.C. Kimlik No ve portal şifrenizle giriş yapınız. Admin tüm vardiyalarda tam yetkilidir.</p>
      <div class="java-field" style="margin-bottom: 12px; text-align: left;">
        <label class="java-label">Vardiya Seçimi</label>
        <select id="portal-shift-input" class="java-select">
          <option value="A">A VARDİYASI</option>
          <option value="B">B VARDİYASI</option>
          <option value="C">C VARDİYASI</option>
          <option value="D">D VARDİYASI</option>
        </select>
      </div>
      <div class="java-field" style="margin-bottom: 12px; text-align: left;">
        <label class="java-label">T.C. Kimlik Numarası</label>
        <input type="text" id="portal-tc-input" class="java-input" maxlength="11" inputmode="numeric" placeholder="11 haneli T.C. Kimlik No" onkeypress="if(event.key==='Enter') checkPortalPassword()" />
      </div>
      <div class="java-field" style="margin-bottom: 14px; text-align: left;">
        <label class="java-label">Portal Giriş Şifresi</label>
        <input type="password" id="portal-pass-input" class="java-input" placeholder="Giriş şifresi..." onkeypress="if(event.key==='Enter') checkPortalPassword()" />
      </div>
      <button type="button" class="j-btn j-btn-red" style="width: 100%;" id="portal-login-btn" onclick="checkPortalPassword()">
        <i class="fa-solid fa-unlock-keyhole"></i> SİSTEME GİRİŞ YAP
      </button>
      <button type="button" class="j-btn j-btn-light" style="width: 100%; margin-top: 8px;" onclick="openGuestPortalInLockScreen()">
        <i class="fa-solid fa-user-group"></i> MİSAFİR GİRİŞİ
      </button>
      <p id="portal-lock-error" style="color: #dc2626; font-size: 12.5px; font-weight: 700; margin-top: 10px; display: none;"></p>
    </div>

    <div class="lock-guest-shell" id="portal-guest-shell">
      <div class="lock-guest-bar">
        <div style="display:flex;align-items:center;gap:8px;font-size:13px;font-weight:800;min-width:0;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;">
          <i class="fa-solid fa-user-group" style="color:#fbbf24;flex-shrink:0;"></i> MİSAFİR GİRİŞİ
        </div>
        <button type="button" class="j-btn j-btn-amber j-btn-sm" onclick="closeGuestPortalInLockScreen()">
          <i class="fa-solid fa-arrow-left"></i> Giriş Ekranına Dön
        </button>
      </div>
      <iframe id="portal-guest-iframe" class="lock-guest-iframe" src="about:blank" playsinline allowfullscreen referrerpolicy="no-referrer-when-downgrade"></iframe>
    </div>
  </div>

  <!-- GÖRSEL ÖNİZLEME MODALI -->
  <div id="image-lightbox" onclick="closeImageLightbox()">
    <img id="lightbox-img" src="" alt="Duyuru Görseli" />
  </div>

  <!-- SİLME / DÜZENLEME / PDF / EXCEL / MAİL ŞİFRE MODALI -->
  <div id="pinModal" class="modal-backdrop">
    <div class="modal-box">
      <h3 id="pinModalTitle" style="font-size: 16px; font-weight: 800; color: #0f172a; margin-bottom: 6px;">Yetkili Şifresi</h3>
      <p style="font-size: 12.5px; color: #64748b; margin-bottom: 12px;">Düzenleme, silme, eğitim kaydı, mail gönderimi veya PDF/Excel çıktı işlemi için şifreyi giriniz.</p>
      <input type="password" id="pinInput" class="java-input" inputmode="numeric" style="text-align: center; letter-spacing: 3px; font-weight: 800; margin-bottom: 12px;" placeholder="••••••" onkeydown="if(event.key==='Enter') confirmPinModal()" />
      <div style="display: flex; gap: 8px; justify-content: center;">
        <button type="button" class="j-btn j-btn-red" onclick="confirmPinModal()">Onayla</button>
        <button type="button" class="j-btn j-btn-light" onclick="closePinModal()">İptal</button>
      </div>
    </div>
  </div>

  <!-- PERSONEL SEKME İZİNLERİ DÜZENLEME MODALI -->
  <div id="permModal" class="modal-backdrop">
    <div class="modal-box" style="text-align: left;">
      <h3 style="font-size: 15px; font-weight: 800; color: #0f172a; margin-bottom: 4px;">Personel Sekme Yetkileri</h3>
      <p id="permModalPersonName" style="font-size: 12.5px; color: #dc2626; font-weight: 700; margin-bottom: 10px;"></p>
      <input type="hidden" id="permModalRowIndex" value="" />
      <div id="permModalTabsContainer" class="checkbox-grid" style="max-height: 220px; margin-bottom: 14px;"></div>
      <div style="display: flex; gap: 8px; justify-content: flex-end;">
        <button type="button" class="j-btn j-btn-green" onclick="savePersonnelPermissions()"><i class="fa-solid fa-check"></i> Yetkileri Kaydet</button>
        <button type="button" class="j-btn j-btn-light" onclick="closePermModal()">Kapat</button>
      </div>
    </div>
  </div>

  <!-- PERSONEL ÖZLÜK DÜZENLEME MODALI (ADMIN) -->
  <div id="editPersonModal" class="modal-backdrop">
    <div class="modal-box" style="max-width: 680px; text-align: left;">
      <h3 style="font-size: 15.5px; font-weight: 900; color: #0f172a; margin-bottom: 10px;"><i class="fa-solid fa-user-pen"></i> Personel Özlük Bilgilerini Düzenle</h3>
      <input type="hidden" id="editPersRowIndex" value="" />
      <div id="editPersFieldsGrid" class="java-form-grid"></div>
      <div class="btn-row-java" style="justify-content: flex-end;">
        <button type="button" class="j-btn j-btn-green" onclick="saveEditedPersonnel()"><i class="fa-solid fa-floppy-disk"></i> Kaydet</button>
        <button type="button" class="j-btn j-btn-light" onclick="closeEditPersonModal()">İptal</button>
      </div>
    </div>
  </div>

  <button id="exit-fullscreen-btn" onclick="toggleFullscreenMode()">
    <i class="fa-solid fa-compress"></i> Menüyü Göster
  </button>

  <div class="overlay" id="sidebar-overlay" onclick="handleMenuToggle()"></div>

  <div class="app-shell">
    <aside class="sidebar" id="sidebar">
      <div class="brand-header">
        <div class="brand-logo"><i class="fa-solid fa-fire-flame-curved"></i></div>
        <div class="brand-title">
          <h1>Murat ORTAÇ</h1>
          <span id="sidebar-shift-label">A Vardiyası • İtfaiye</span>
        </div>
      </div>

      <nav class="nav-menu" id="nav-menu"></nav>

      <div class="sidebar-footer">
        <a href="tel:05323943946" class="call-btn" title="Murat Amiri Ara">
          <i class="fa-solid fa-phone-volume"></i> <span class="btn-text">Murat Amiri Ara</span>
        </a>
        <button class="admin-btn" id="admin-nav-btn" onclick="openAdminSection()" title="Admin Paneli">
          <i class="fa-solid fa-shield-halved"></i> <span class="btn-text">ADMIN PANELİ</span>
        </button>
      </div>
    </aside>

    <main class="main-content">
      <header class="top-bar">
        <div class="top-left">
          <button type="button" class="toggle-btn" onclick="handleMenuToggle()" title="Sol Menüyü Daralt / Aç">
            <i class="fa-solid fa-bars-staggered"></i>
          </button>
          <button type="button" class="back-btn" id="btn-back" onclick="goToPreviousPage()" title="Bir Önceki Sayfaya Geri Dön">
            <i class="fa-solid fa-arrow-left"></i> <span>Geri Dön</span>
          </button>
          <div class="active-tab-badge">
            <span class="pulse-dot"></span>
            <span id="current-page-title">ANA EKRAN</span>
          </div>
          <span class="session-user-pill" id="topbar-user-pill" style="display:none;">
            <i class="fa-solid fa-user-check"></i> <span id="topbar-user-name"></span>
          </span>
        </div>
        <div class="top-actions" id="top-right-actions">
          <select id="topbar-shift-select" class="java-select" style="min-height:36px;padding:4px 8px;font-size:12px;width:auto;" onchange="changeActiveShift(this.value)" title="Aktif Vardiya Seçimi (Sadece Admin Değiştirebilir)">
            <option value="A">A VARDİYA</option>
            <option value="B">B VARDİYA</option>
            <option value="C">C VARDİYA</option>
            <option value="D">D VARDİYA</option>
          </select>
          <button type="button" class="action-btn" onclick="syncAllFromSheet(true)" title="Google Sheet ile Senkronize Et">
            <i class="fa-solid fa-rotate"></i> <span>Senkronize</span>
          </button>
          <button type="button" class="action-btn primary-action" onclick="toggleFullscreenMode()" title="Tüm Ekrana Yay">
            <i class="fa-solid fa-expand"></i> <span>Geniş Ekran</span>
          </button>
          <button type="button" class="action-btn logout-action" onclick="logoutPortal()" title="Çıkış Yap ve Giriş Ekranını Aç">
            <i class="fa-solid fa-right-from-bracket"></i> <span>Çıkış</span>
          </button>
        </div>
      </header>

      <!-- ÜST BİLDİRİM ŞERİDİ (15 SANİYE) -->
      <div id="top-announcement-banner">
        <div class="banner-left" onclick="openTabByKey('DUYURULAR')">
          <div class="banner-icon"><i class="fa-solid fa-bullhorn"></i></div>
          <div class="banner-content">
            <div class="banner-tag"><i class="fa-solid fa-bell"></i> YENİ DUYURU • VARDİYA AMİRİ MURAT ORTAÇ</div>
            <div class="banner-text" id="banner-announcement-text">Duyuru yükleniyor...</div>
          </div>
        </div>
        <div class="banner-right">
          <span class="banner-timer-pill" id="banner-countdown">15 sn</span>
          <button type="button" class="banner-open-btn" onclick="openTabByKey('DUYURULAR')">Görüntüle</button>
          <button type="button" class="banner-close-btn" onclick="hideTopAnnouncementBanner()" title="Bildirimi Kapat">
            <i class="fa-solid fa-xmark"></i>
          </button>
        </div>
        <div class="banner-progress-bar" id="banner-progress-bar"></div>
      </div>

      <div class="content-viewer">
        <!-- 1. ANA EKRAN KARTLARI -->
        <div id="home-dashboard" class="view-panel">
          <div class="panel-wrapper">
            <section class="fire-hero">
              <div class="hero-stripe"></div>
              <div class="hero-left">
                <div class="fire-emblem"><i class="fa-solid fa-fire-flame-curved"></i></div>
                <div>
                  <div class="hero-badge"><span class="dot"></span> <span id="hero-shift-badge">A VARDİYASI</span> • GÖREVE HAZIR</div>
                  <h2 class="hero-title" id="hero-shift-title">A Vardiyası İtfaiye Komuta & Operasyon Portalı</h2>
                  <p class="hero-sub">Vardiya Amiri <strong>Murat ORTAÇ</strong> • Aktif Giriş: <strong id="hero-user-name">Misafir</strong> • <span id="sync-status-label">Google Sheet Senkronizasyonu Hazır</span></p>
                </div>
              </div>
              <div class="hero-right">
                <div class="clock-card">
                  <div class="clock-time" id="live-clock">16:10:00</div>
                  <div class="clock-date" id="live-date">01.01.1988</div>
                </div>
              </div>
            </section>

            <div class="section-heading">
              <h3><i class="fa-solid fa-grid-2"></i> Operasyon Modülleri & Kartlar</h3>
            </div>
            <div class="modules-grid" id="home-modules-grid"></div>

            <div class="section-heading">
              <h3><i class="fa-solid fa-truck-fast"></i> Acil İletişim & Meteoroloji</h3>
            </div>
            <div class="bottom-ops-grid">
              <a href="tel:05323943946" class="ops-card emergency">
                <div class="ops-icon" style="background: rgba(255,255,255,0.2); color: #fff;">
                  <i class="fa-solid fa-phone-volume"></i>
                </div>
                <div class="ops-text">
                  <strong>Murat Amiri Ara (Direkt Hat)</strong>
                  <small>0532 394 39 46 • Vardiya Amiri</small>
                </div>
              </a>

              <a href="https://www.mgm.gov.tr/Meteouyari/turkiye.aspx?Gun=1" target="_blank" rel="noopener noreferrer" class="ops-card">
                <div class="ops-icon" style="background: #e0f2fe; color: #0284c7;">
                  <i class="fa-solid fa-cloud-sun-rain"></i>
                </div>
                <div class="ops-text">
                  <strong>MGM Meteorolojik Uyarılar</strong>
                  <small>Türkiye Meteorolojik Uyarı Sayfası</small>
                </div>
              </a>
            </div>
          </div>
        </div>

        <!-- 2. DUYURULAR EKRANI -->
        <div id="announcements-view" class="view-panel">
          <div class="panel-wrapper" style="max-width: 900px;">
            <div class="announcements-header-card">
              <div>
                <h2 style="font-size: 17px; font-weight: 900;"><i class="fa-solid fa-bullhorn" style="color: #fbbf24;"></i> VARDİYA & KURUM DUYURULARI</h2>
                <p style="font-size: 12px; color: #cbd5e1; margin-top: 2px;">Vardiyanıza özel ve genel resmi duyurular</p>
              </div>
              <button type="button" class="j-btn j-btn-light j-btn-sm" onclick="syncAllFromSheet(true)">
                <i class="fa-solid fa-rotate"></i> Yenile
              </button>
            </div>
            <div id="announcements-feed"></div>
          </div>
        </div>

        <!-- 3. ACİL DURUM TELEFONLARI EKRANI -->
        <div id="emergency-phones-view" class="view-panel">
          <div class="panel-wrapper" style="max-width: 600px;">
            <div class="java-card">
              <div class="java-card-header" style="margin-bottom: 0; padding-bottom: 0; border-bottom: none;">
                <div class="java-card-title"><i class="fa-solid fa-phone-volume"></i> ACİL DURUM TELEFONLARI</div>
              </div>
            </div>
            <div class="sabit-hatlar">
              <div class="hat-kart btn-ihbar"><div class="hat-bilgi"><span>🚨</span><span class="hat-metin">AOSB İHBAR HATTI: 0322 394 39 46</span></div><a href="tel:03223943946" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-itfaiye"><div class="hat-bilgi"><span>👨‍🚒</span><span class="hat-metin">İTFAİYE VARDİYA TEL: 0552 981 63 99</span></div><a href="tel:05529816399" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-elektrik"><div class="hat-bilgi"><span>⚡</span><span class="hat-metin">ELEKTRİK VARDİYA TEL: 0533 418 14 02</span></div><a href="tel:05334181402" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-dogalgaz"><div class="hat-bilgi"><span>🔥</span><span class="hat-metin">DOĞALGAZ VARDİYA TEL: 0501 745 11 69</span></div><a href="tel:05017451169" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-aksa"><div class="hat-bilgi"><span>🔥</span><span class="hat-metin">AKSA DOĞALGAZ: 0322 394 48 28</span></div><a href="tel:03223944828" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-afad"><div class="hat-bilgi"><span>🟧</span><span class="hat-metin">AFAD: 0322 394 36 74</span></div><a href="tel:03223943674" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-jandarma"><div class="hat-bilgi"><span>🚓</span><span class="hat-metin">Suluca Jandarma Karakolu: 0322 355 31 60</span></div><a href="tel:03223553160" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-otoyol"><div class="hat-bilgi"><span>🚔</span><span class="hat-metin">AOSB Otoyol Jandarma: 0322 323 29 22</span></div><a href="tel:03223232922" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-osgb"><div class="hat-bilgi"><span>🦺</span><span class="hat-metin">Çukurova OSGB: 0322 550 05 55</span></div><a href="tel:03225500555" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-altyapi"><div class="hat-bilgi"><span>🛠️</span><span class="hat-metin">AOSB ALT YAPI BİRİMİ ABDULLAH S.: 0530 475 90 41</span></div><a href="tel:05304759041" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-kepce"><div class="hat-bilgi"><span>🚜</span><span class="hat-metin">AOSB KEPÇE RAMAZAN K.: 0530 487 14 33</span></div><a href="tel:05304871433" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-fatih"><div class="hat-bilgi"><span>👤</span><span class="hat-metin">AOSB FATİH B.: 0552 776 58 84</span></div><a href="tel:05527765884" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-Mrtortc"><div class="hat-bilgi"><span>👨‍🚒</span><span class="hat-metin">Murat Amir: 0532 394 39 46</span></div><a href="tel:05323943946" class="btn-ara">Ara</a></div>
            </div>
          </div>
        </div>

        <!-- 4. DİNAMİK JAVA FORM & TABLO MODÜL EKRANI -->
        <div id="module-workspace-view" class="view-panel">
          <div class="panel-wrapper" id="module-workspace-content"></div>
        </div>

        <!-- 5. SİTE İÇİ ÖZEL SEKME EKRANI (IFRAME) -->
        <div id="custom-tab-view" class="view-panel iframe-panel">
          <div class="custom-tab-shell">
            <div class="custom-tab-bar">
              <div style="display:flex;align-items:center;gap:8px;min-width:0;">
                <span class="pulse-dot"></span>
                <strong id="custom-tab-heading" style="font-size:13px;color:#0f172a;">ÖZEL SEKME</strong>
                <span class="custom-tab-url-pill" id="custom-tab-url-label"></span>
              </div>
              <div style="display:flex;gap:6px;">
                <button type="button" class="j-btn j-btn-light j-btn-sm" onclick="reloadCustomTabIframe()"><i class="fa-solid fa-rotate"></i> Yenile</button>
                <a id="custom-tab-external-link" href="#" target="_blank" rel="noopener noreferrer" class="j-btn j-btn-dark j-btn-sm"><i class="fa-solid fa-up-right-from-square"></i> Yeni Sekmede Aç</a>
              </div>
            </div>
            <iframe id="custom-tab-iframe" class="custom-tab-iframe" src="about:blank" referrerpolicy="no-referrer-when-downgrade"></iframe>
          </div>
        </div>

        <!-- 6. ADMIN PANELİ -->
        <div id="admin-view" class="view-panel">
          <div class="panel-wrapper" style="max-width: 1220px;">
            <div id="admin-login-box" class="admin-card" style="max-width: 420px; margin: 20px auto;">
              <h2><i class="fa-solid fa-user-shield"></i> Yönetici Girişi</h2>
              <div class="java-field" style="margin-bottom: 12px;">
                <label class="java-label">Admin Kullanıcı Adı (TC)</label>
                <input type="text" id="admin-user" class="java-input" inputmode="numeric" placeholder="12544424006" />
              </div>
              <div class="java-field" style="margin-bottom: 14px;">
                <label class="java-label">Admin Şifresi</label>
                <input type="password" id="admin-pass" class="java-input" placeholder="Şifreniz..." onkeypress="if(event.key==='Enter') loginAdmin()" />
              </div>
              <button type="button" class="j-btn j-btn-red" style="width: 100%;" onclick="loginAdmin()">
                <i class="fa-solid fa-right-to-bracket"></i> PANELİ AÇ
              </button>
              <p id="admin-login-error" style="color: #dc2626; font-size: 12.5px; font-weight: 700; margin-top: 10px; display: none;">Kullanıcı adı veya şifre hatalı!</p>
            </div>

            <div id="admin-dashboard" style="display: none; flex-direction: column; gap: 16px;">
              <div class="admin-card">
                <div style="display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid var(--border-light); padding-bottom: 10px; margin-bottom: 14px; flex-wrap: wrap; gap: 8px;">
                  <h2 style="border: none; margin: 0; padding: 0;"><i class="fa-solid fa-id-card-clip"></i> Yönetici Bilgileri</h2>
                  <button type="button" class="j-btn j-btn-dark j-btn-sm" onclick="logoutAdmin()"><i class="fa-solid fa-power-off"></i> Çıkış Yap</button>
                </div>
                <div class="info-grid">
                  <div class="info-box"><small>Yönetici Adı / Ünvan</small><strong>Murat ORTAÇ - Vardiya Amiri</strong></div>
                  <div class="info-box"><small>Admin Kullanıcı TC</small><strong>12544424006</strong></div>
                  <div class="info-box"><small>Admin Şifresi</small><strong>394397</strong></div>
                  <div class="info-box"><small>E-Posta Adresi</small><strong>personelegitmeni@gmail.com</strong></div>
                </div>
              </div>

              <div class="admin-card">
                <h2><i class="fa-solid fa-folder-plus"></i> Sol Menü Sekme & Link Yönetimi (Site İçi Görünüm)</h2>
                <form id="customTabForm" onsubmit="saveCustomTab(event)">
                  <input type="hidden" id="edit-custom-tab-id" value="" />
                  <div class="java-form-grid">
                    <div class="java-field"><label class="java-label">Sekme Adı</label><input type="text" id="custom-tab-title" class="java-input" placeholder="Örn: Vardiya Çizelgesi / BYKHY Rehberi" required /></div>
                    <div class="java-field"><label class="java-label">Sekme Linki (URL)</label><input type="url" id="custom-tab-url" class="java-input" placeholder="https://..." required /></div>
                    <div class="java-field">
                      <label class="java-label">İkon Seçimi</label>
                      <select id="custom-tab-icon" class="java-select">
                        <option value="fa-link">Bağlantı İkonu</option>
                        <option value="fa-file-lines">Belge / Rapor</option>
                        <option value="fa-calendar-days">Takvim / Vardiya</option>
                        <option value="fa-map-location-dot">Harita / Bölge</option>
                        <option value="fa-shield-halved">Güvenlik / Mevzuat</option>
                        <option value="fa-table">Tablo / Sheet</option>
                      </select>
                    </div>
                    <div class="java-field">
                      <label class="java-label">Sekme Durumu</label>
                      <select id="custom-tab-status" class="java-select">
                        <option value="AKTIF">AKTIF</option>
                        <option value="PASIF">PASIF</option>
                      </select>
                    </div>
                  </div>
                  <div class="btn-row-java">
                    <button type="submit" class="j-btn j-btn-red" id="customTabSubmitBtn"><i class="fa-solid fa-plus"></i> Sekme Ekle</button>
                    <button type="button" class="j-btn j-btn-light" id="customTabCancelBtn" style="display:none;" onclick="cancelCustomTabEdit()">Vazgeç</button>
                  </div>
                </form>
                <div class="data-table-wrap" style="margin-top: 14px;">
                  <table class="records-table">
                    <thead><tr><th>#</th><th>Sekme Adı</th><th>Atanan Link</th><th>Durum</th><th>Eklenme</th><th>İşlemler</th></tr></thead>
                    <tbody id="admin-custom-tabs-tbody"></tbody>
                  </table>
                </div>
              </div>

              <div class="admin-card">
                <h2><i class="fa-solid fa-key"></i> Giriş Durumu, Ortak Şifre ve Silme / Düzenleme / Çıktı Şifresi</h2>
                <div class="status-btn-group">
                  <button type="button" id="btn-set-active" class="status-btn active-mode" onclick="setPortalLockState(true)"><i class="fa-solid fa-shield-check"></i> AKTİF (Şifre & T.C. Zorunlu)</button>
                  <button type="button" id="btn-set-passive" class="status-btn passive-mode" onclick="setPortalLockState(false)"><i class="fa-solid fa-door-open"></i> PASİF (Herkese Açık)</button>
                </div>
                <p id="lock-status-text" style="font-size: 12.5px; font-weight: 800; margin-bottom: 14px;">Mevcut Durum: Yükleniyor...</p>
                <div class="java-form-grid">
                  <div class="java-field">
                    <label class="java-label">Ortak Kullanıcı Giriş Şifresi</label>
                    <div style="display: flex; gap: 8px;">
                      <input type="text" id="site-password-setting" class="java-input" placeholder="12345" />
                      <button type="button" class="j-btn j-btn-green" onclick="saveSitePassword()"><i class="fa-solid fa-floppy-disk"></i> Kaydet</button>
                    </div>
                  </div>
                  <div class="java-field">
                    <label class="java-label">Silme / Düzenleme / PDF / Excel Çıktı Şifresi</label>
                    <div style="display: flex; gap: 8px;">
                      <input type="text" id="action-pin-setting" class="java-input" placeholder="394393" />
                      <button type="button" class="j-btn j-btn-amber" onclick="saveActionPin()"><i class="fa-solid fa-lock"></i> Şifreyi Güncelle</button>
                    </div>
                  </div>
                </div>
                <p id="settings-saved-msg" style="color: #16a34a; font-size: 12.5px; font-weight: 800; display: none; margin-top: 10px;"><i class="fa-solid fa-circle-check"></i> Ayarlar Google Sheet ile senkronize edildi!</p>
              </div>

              <div class="admin-card">
                <h2><i class="fa-solid fa-users-gear"></i> Personel Özlük Bilgileri & Sekme Görme Yetkileri (A / B / C / D)</h2>
                <div class="java-form-grid" style="margin-bottom: 12px;">
                  <div class="java-field"><label class="java-label">TC KİMLİK NO (11 Hane)</label><input type="text" id="new-pers-tc" class="java-input" maxlength="11" inputmode="numeric" placeholder="11 haneli T.C. Kimlik No" /></div>
                  <div class="java-field"><label class="java-label">ADI SOYADI</label><input type="text" id="new-pers-name" class="java-input" placeholder="Örn: Ahmet YILMAZ" /></div>
                  <div class="java-field">
                    <label class="java-label">VARDİYA</label>
                    <select id="new-pers-shift" class="java-select">
                      <option value="A">A VARDİYASI</option>
                      <option value="B">B VARDİYASI</option>
                      <option value="C">C VARDİYASI</option>
                      <option value="D">D VARDİYASI</option>
                    </select>
                  </div>
                  <div class="java-field"><label class="java-label">TELEFONU</label><input type="text" id="new-pers-tel" class="java-input" placeholder="05XX XXX XX XX" /></div>
                  <div class="java-field"><label class="java-label">KAN GRUBU</label><input type="text" id="new-pers-kan" class="java-input" placeholder="Örn: A Rh+, 0 Rh-" /></div>
                  <div class="java-field span-2"><label class="java-label">ADRESİ</label><input type="text" id="new-pers-adres" class="java-input" placeholder="Açık ikamet adresi..." /></div>
                  <div class="java-field"><label class="java-label">YAKINI AD SOYAD</label><input type="text" id="new-pers-yakini-ad" class="java-input" placeholder="Yakını adı soyadı" /></div>
                  <div class="java-field"><label class="java-label">YAKINI TELEFON</label><input type="text" id="new-pers-yakini-tel" class="java-input" placeholder="Yakını telefonu" /></div>
                  <div class="java-field"><label class="java-label">NOMEX BEDEN ÖLÇÜSÜ</label><input type="text" id="new-pers-nomex" class="java-input" placeholder="Örn: 50 / L" /></div>
                  <div class="java-field"><label class="java-label">NOMEX BOT NUMARASI</label><input type="text" id="new-pers-bot" class="java-input" placeholder="Örn: 43" /></div>
                  <div class="java-field"><label class="java-label">AYAKKABI NUMARASI</label><input type="text" id="new-pers-ayakkabi" class="java-input" placeholder="Örn: 42" /></div>
                  <div class="java-field"><label class="java-label">EHLİYET</label><input type="text" id="new-pers-ehliyet" class="java-input" placeholder="Örn: B, C, CE" /></div>
                  <div class="java-field"><label class="java-label">PANTOLON BEDENİ</label><input type="text" id="new-pers-pantolon" class="java-input" placeholder="Pantolon bedeni" /></div>
                  <div class="java-field"><label class="java-label">MONT BEDENİ</label><input type="text" id="new-pers-mont" class="java-input" placeholder="Mont bedeni" /></div>
                  <div class="java-field"><label class="java-label">TİŞÖRT BEDENİ</label><input type="text" id="new-pers-tisort" class="java-input" placeholder="Tişört bedeni" /></div>
                  <div class="java-field"><label class="java-label">İLK YARDIMCI KART GEÇERLLİLİK TARİHİ</label><input type="text" id="new-pers-ilkyardim" class="java-input" placeholder="GG.AA.YYYY" /></div>
                  <div class="java-field"><label class="java-label">GÖREVİ</label><input type="text" id="new-pers-role" class="java-input" placeholder="İtfaiye Eri / Şoför / Vardiya Amiri" /></div>
                  <div class="java-field"><label class="java-label">EN SON MEZUN OLDUĞU OKUL</label><input type="text" id="new-pers-okul" class="java-input" placeholder="Mezun olduğu okul" /></div>
                  <div class="java-field"><label class="java-label">DURUMU</label><select id="new-pers-status" class="java-select"><option value="AKTIF">AKTIF</option><option value="PASIF">PASIF</option></select></div>
                  <div class="java-field"><label class="java-label">SİTEDE GÖRÜNÜRLÜK</label><select id="new-pers-hidden" class="java-select"><option value="0">Normal (Kendi Vardiyasında Görünsün)</option><option value="1">Gizli (Sadece Admin'de Kalsın)</option></select></div>
                  <div class="java-field span-2"><label class="java-label">AÇIKLAMA</label><textarea id="new-pers-aciklama" class="java-textarea" placeholder="Ek özlük notları..."></textarea></div>
                  <div class="java-field span-2"><label class="java-label">Görebileceği Sekmeler (Seçim Yapınız)</label><div id="new-pers-tabs" class="checkbox-grid"></div></div>
                </div>
                <button type="button" class="j-btn j-btn-red" onclick="addNewPersonnel()"><i class="fa-solid fa-user-plus"></i> Personel Ekle</button>
                <div class="data-table-wrap" style="margin-top: 14px;">
                  <table class="records-table">
                    <thead><tr><th>#</th><th>VARDİYA</th><th>TC KİMLİK NO</th><th>ADI SOYADI</th><th>GÖREVİ</th><th>TELEFONU</th><th>KAN GRUBU</th><th>AYAKKABI / EHLİYET</th><th>NOMEX / BOT</th><th>İLK YARDIM KART</th><th>DURUM</th><th>İŞLEMLER</th></tr></thead>
                    <tbody id="admin-personnel-tbody"></tbody>
                  </table>
                </div>
              </div>

              <div class="admin-card">
                <h2><i class="fa-solid fa-truck"></i> Araç Plakaları Yönetimi (Tüm Sitede Görünür)</h2>
                <div class="java-form-grid" style="margin-bottom: 12px;">
                  <div class="java-field"><label class="java-label">Yeni Araç Plakası</label><input type="text" id="new-vehicle-plate" class="java-input" placeholder="Örn: 01ABC123" oninput="this.value=this.value.toUpperCase()" /></div>
                  <div class="java-field"><label class="java-label">Araç Türü / Birim</label><input type="text" id="new-vehicle-model" class="java-input" placeholder="Örn: Arazöz / Merdivenli / Destek" /></div>
                </div>
                <button type="button" class="j-btn j-btn-blue" onclick="addNewVehicle()"><i class="fa-solid fa-plus-circle"></i> Araç Plakası Ekle</button>
                <div class="data-table-wrap" style="margin-top: 14px;">
                  <table class="records-table">
                    <thead><tr><th>#</th><th>Araç Plakası</th><th>Açıklama / Birim</th><th>Durum</th><th>Eklenme</th><th>İşlemler</th></tr></thead>
                    <tbody id="admin-vehicles-tbody"></tbody>
                  </table>
                </div>
              </div>

              <div class="admin-card">
                <h2><i class="fa-solid fa-bullhorn"></i> Duyuru & Görsel Yayınla (15 Sn Üst Bildirim)</h2>
                <input type="hidden" id="edit-ann-id" value="" />
                <div class="java-form-grid">
                  <div class="java-field"><label class="java-label">Hedef Vardiya</label><select id="ann-shift-input" class="java-select"><option value="TÜMÜ">TÜM VARDİYALAR (A/B/C/D)</option><option value="A">A VARDİYASI</option><option value="B">B VARDİYASI</option><option value="C">C VARDİYASI</option><option value="D">D VARDİYASI</option></select></div>
                  <div class="java-field"><label class="java-label">Duyuru Başlığı</label><input type="text" id="ann-title-input" class="java-input" placeholder="Duyuru başlığı..." /></div>
                  <div class="java-field span-2"><label class="java-label">Duyuru Metni</label><textarea id="ann-content-input" class="java-textarea" placeholder="Duyuru detayı..."></textarea></div>
                  <div class="java-field span-2">
                    <label class="java-label">Görsel Ekle (İsteğe Bağlı)</label>
                    <input type="file" id="ann-image-input" accept="image/*" style="display: none;" onchange="handleAnnouncementImageSelect(event)" />
                    <button type="button" class="j-btn j-btn-light" onclick="document.getElementById('ann-image-input').click()"><i class="fa-solid fa-image"></i> Resim Seç</button>
                    <div id="ann-image-preview-box" style="display: none; margin-top: 8px;">
                      <img id="ann-image-preview" src="" alt="Önizleme" style="max-width: 240px; border-radius: 10px; border: 1px solid #cbd5e1;" />
                      <button type="button" class="j-btn j-btn-red j-btn-sm" onclick="clearAnnouncementImage()">Kaldır</button>
                    </div>
                  </div>
                </div>
                <div class="btn-row-java">
                  <button type="button" class="j-btn j-btn-red" id="publish-ann-btn" onclick="publishAnnouncement()"><i class="fa-solid fa-paper-plane"></i> Duyuruyu Yayınla</button>
                  <button type="button" class="j-btn j-btn-light" id="cancel-ann-edit-btn" style="display: none;" onclick="cancelAnnouncementEdit()">Vazgeç</button>
                </div>
                <div class="data-table-wrap" style="margin-top: 14px;">
                  <table class="records-table">
                    <thead><tr><th>#</th><th>Vardiya</th><th>Başlık</th><th>İçerik</th><th>Görsel</th><th>Tarih / Saat</th><th>İşlem</th></tr></thead>
                    <tbody id="admin-announcements-tbody"></tbody>
                  </table>
                </div>
              </div>

              <div class="admin-card">
                <div style="display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; border-bottom: 1px solid var(--border-light); padding-bottom: 10px; margin-bottom: 12px;">
                  <h2 style="border: none; margin: 0; padding: 0;"><i class="fa-solid fa-clock-rotate-left"></i> Giriş Kayıtları (Giris_Loglari)</h2>
                  <button type="button" class="j-btn j-btn-red j-btn-sm" onclick="clearLoginLogs()"><i class="fa-solid fa-trash"></i> Kayıtları Temizle</button>
                </div>
                <div class="data-table-wrap">
                  <table class="records-table">
                    <thead><tr><th>#</th><th>Vardiya</th><th>T.C.</th><th>Ad Soyad</th><th>Tarih</th><th>Saat</th><th>Sonuç</th><th>Cihaz</th></tr></thead>
                    <tbody id="login-logs-tbody"></tbody>
                  </table>
                </div>
              </div>
            </div>
          </div>
        </div>

      </div>
    </main>
  </div>

  <script>
    const APPS_SCRIPT_URL = "https://script.google.com/macros/s/AKfycbylznkxMx0d_viupgH57DzOk79GcEGvxKOz7RaDxOq1qNIkeuogyXQj5YvrkmEX-sBwuw/exec";
    const GUEST_PORTAL_URL = "https://personelegitmeni-coder.github.io/misafir/";
    const SESSION_TTL_MS = 8 * 60 * 60 * 1000;
    const SHIFTS = ["A", "B", "C", "D"];

    const ADMIN_TC = "12544424006";
    const ADMIN_PASS = "394397";
    const ADMIN_EMAIL = "personelegitmeni@gmail.com";

    const PERSONNEL_PROFILE_COLUMNS = [
      "TC KİMLİK NO", "ADI SOYADI", "VARDİYA", "TELEFONU", "KAN GRUBU", "ADRESİ",
      "YAKINI AD SOYAD", "YAKINI TELEFON", "NOMEX BEDEN ÖLÇÜSÜ", "NOMEX BOT NUMARASI",
      "AYAKKABI NUMARASI", "EHLİYET",
      "PANTOLON BEDENİ", "MONT BEDENİ", "TİŞÖRT BEDENİ", "İLK YARDIMCI KART GEÇERLLİLİK TARİHİ",
      "GÖREVİ", "EN SON MEZUN OLDUĞU OKUL", "AÇIKLAMA"
    ];

    const BUILTIN_TABS = [
      "ANA EKRAN", "FİRMALAR", "GÜNLÜK LOG", "HİDRANT", "YSC", "EKİPMANLAR",
      "EĞİTİMLER", "SUNUMLAR", "ARAÇ ARIZALARI", "DUYURULAR", "ACİL DURUM TELEFONLARI"
    ];

    const baseMenuItems = [
      { key: "ANA EKRAN", title: "ANA EKRAN", isHome: true, icon: "fa-fire-flame-curved" },
      { key: "FİRMALAR", title: "FİRMALAR", moduleKey: "Firmalar", icon: "fa-building", desc: "Firma kayıtları, harita konum ve iletişim bilgileri", accent: "#dc2626", soft: "#fef2f2" },
      { key: "GÜNLÜK LOG", title: "GÜNLÜK LOG", moduleKey: "Gunluk_Log", icon: "fa-clipboard-list", desc: "Vardiya vukuat, çıkış/dönüş saatleri ve görev kayıtları", accent: "#ea580c", soft: "#fff7ed" },
      { key: "HİDRANT", title: "HİDRANT", moduleKey: "Hidrant", icon: "fa-faucet-drip", desc: "Hidrant basınç, marka, durum ve renkli harita pinleri", accent: "#0284c7", soft: "#f0f9ff" },
      { key: "YSC", title: "YSC", moduleKey: "YSC", icon: "fa-fire-extinguisher", desc: "Yangın söndürme tüpleri birim ve periyodik kontrolleri", accent: "#b91c1c", soft: "#fef2f2" },
      { key: "EKİPMANLAR", title: "EKİPMANLAR", moduleKey: "Ekipmanlar", icon: "fa-toolbox", desc: "Araç dolap malzemeleri ve araçlar arası değişim takibi", accent: "#0f172a", soft: "#f1f5f9" },
      { key: "EĞİTİMLER", title: "EĞİTİMLER", moduleKey: "Egitimler", icon: "fa-graduation-cap", desc: "Eğitmen, katılan ve katılmayan personel eğitim kayıtları", accent: "#16a34a", soft: "#f0fdf4" },
      { key: "SUNUMLAR", title: "SUNUMLAR", moduleKey: "Sunumlar", icon: "fa-person-chalkboard", desc: "Eğitim sunumları ve bağlantı arşivi", accent: "#7c3aed", soft: "#f5f3ff" },
      { key: "ARAÇ ARIZALARI", title: "ARAÇ ARIZALARI", moduleKey: "Arac_Arizalari", icon: "fa-truck-medical", desc: "Araç arıza, bakım/onarım süreci ve firma kayıtları", accent: "#d97706", soft: "#fffbeb" },
      { key: "DUYURULAR", title: "DUYURULAR", isAnnouncements: true, icon: "fa-bullhorn", desc: "Vardiya Amiri resmi duyuruları ve saha görselleri", accent: "#b91c1c", soft: "#fef2f2" },
      { key: "ACİL DURUM TELEFONLARI", title: "ACİL DURUM TELEFONLARI", isEmergencyPhones: true, icon: "fa-phone-volume", desc: "AOSB ihbar, vardiya, jandarma, OSGB ve birim hatları", accent: "#dc2626", soft: "#fef2f2" }
    ];

    let activeShift = "A";

    let state = {
      settings: {
        lockEnabled: false,
        lockStatus: "PASIF",
        sharedPassword: "12345",
        actionPin: "394393",
        adminTc: ADMIN_TC,
        adminPass: ADMIN_PASS,
        adminEmail: ADMIN_EMAIL
      },
      personnel: [
        { _rowIndex: 2, tc: ADMIN_TC, adSoyad: "Murat ORTAÇ", vardiya: "A", telefonu: "05323943946", kanGrubu: "", adresi: "", yakiniAdSoyad: "", yakiniTelefon: "", nomexBeden: "", nomexBot: "", ayakkabiNumarasi: "", ehliyet: "", pantolonBedeni: "", montBedeni: "", tisortBedeni: "", ilkYardimTarihi: "", gorevi: "Vardiya Amiri", mezunOkul: "", aciklama: "", durum: "AKTIF", gizli: false, allowedTabs: ["ALL"], eklenmeTarihi: "01.01.1988" },
        { _rowIndex: 3, tc: "", adSoyad: "Oğuzhan KARAPINAR", vardiya: "A", telefonu: "", kanGrubu: "", adresi: "", yakiniAdSoyad: "", yakiniTelefon: "", nomexBeden: "", nomexBot: "", ayakkabiNumarasi: "", ehliyet: "", pantolonBedeni: "", montBedeni: "", tisortBedeni: "", ilkYardimTarihi: "", gorevi: "Şoför", mezunOkul: "", aciklama: "", durum: "AKTIF", gizli: false, allowedTabs: ["ALL"], eklenmeTarihi: "01.01.1988" },
        { _rowIndex: 4, tc: "", adSoyad: "Mehmet AŞICI", vardiya: "A", telefonu: "", kanGrubu: "", adresi: "", yakiniAdSoyad: "", yakiniTelefon: "", nomexBeden: "", nomexBot: "", ayakkabiNumarasi: "", ehliyet: "", pantolonBedeni: "", montBedeni: "", tisortBedeni: "", ilkYardimTarihi: "", gorevi: "İtfaiye Eri", mezunOkul: "", aciklama: "", durum: "AKTIF", gizli: false, allowedTabs: ["ALL"], eklenmeTarihi: "01.01.1988" },
        { _rowIndex: 5, tc: "", adSoyad: "Muhammet GÜL", vardiya: "A", telefonu: "", kanGrubu: "", adresi: "", yakiniAdSoyad: "", yakiniTelefon: "", nomexBeden: "", nomexBot: "", ayakkabiNumarasi: "", ehliyet: "", pantolonBedeni: "", montBedeni: "", tisortBedeni: "", ilkYardimTarihi: "", gorevi: "Şoför", mezunOkul: "", aciklama: "", durum: "AKTIF", gizli: false, allowedTabs: ["ALL"], eklenmeTarihi: "01.01.1988" },
        { _rowIndex: 6, tc: "", adSoyad: "Can BUZDAĞ", vardiya: "A", telefonu: "", kanGrubu: "", adresi: "", yakiniAdSoyad: "", yakiniTelefon: "", nomexBeden: "", nomexBot: "", ayakkabiNumarasi: "", ehliyet: "", pantolonBedeni: "", montBedeni: "", tisortBedeni: "", ilkYardimTarihi: "", gorevi: "Şoför", mezunOkul: "", aciklama: "", durum: "AKTIF", gizli: false, allowedTabs: ["ALL"], eklenmeTarihi: "01.01.1988" },
        { _rowIndex: 7, tc: "", adSoyad: "Veysi GÜLSÜN", vardiya: "A", telefonu: "", kanGrubu: "", adresi: "", yakiniAdSoyad: "", yakiniTelefon: "", nomexBeden: "", nomexBot: "", ayakkabiNumarasi: "", ehliyet: "", pantolonBedeni: "", montBedeni: "", tisortBedeni: "", ilkYardimTarihi: "", gorevi: "İtfaiye Eri", mezunOkul: "", aciklama: "", durum: "AKTIF", gizli: false, allowedTabs: ["ALL"], eklenmeTarihi: "01.01.1988" },
        { _rowIndex: 8, tc: "", adSoyad: "Berkay KESKİN", vardiya: "A", telefonu: "", kanGrubu: "", adresi: "", yakiniAdSoyad: "", yakiniTelefon: "", nomexBeden: "", nomexBot: "", ayakkabiNumarasi: "", ehliyet: "", pantolonBedeni: "", montBedeni: "", tisortBedeni: "", ilkYardimTarihi: "", gorevi: "İtfaiye Eri", mezunOkul: "", aciklama: "", durum: "AKTIF", gizli: false, allowedTabs: ["ALL"], eklenmeTarihi: "01.01.1988" },
        { _rowIndex: 9, tc: "", adSoyad: "Ferhat DOĞAN", vardiya: "A", telefonu: "", kanGrubu: "", adresi: "", yakiniAdSoyad: "", yakiniTelefon: "", nomexBeden: "", nomexBot: "", ayakkabiNumarasi: "", ehliyet: "", pantolonBedeni: "", montBedeni: "", tisortBedeni: "", ilkYardimTarihi: "", gorevi: "İtfaiye Eri", mezunOkul: "", aciklama: "", durum: "AKTIF", gizli: false, allowedTabs: ["ALL"], eklenmeTarihi: "01.01.1988" },
        { _rowIndex: 10, tc: "", adSoyad: "Ramazan BAYTEKİN", vardiya: "A", telefonu: "", kanGrubu: "", adresi: "", yakiniAdSoyad: "", yakiniTelefon: "", nomexBeden: "", nomexBot: "", ayakkabiNumarasi: "", ehliyet: "", pantolonBedeni: "", montBedeni: "", tisortBedeni: "", ilkYardimTarihi: "", gorevi: "İtfaiye Eri", mezunOkul: "", aciklama: "", durum: "AKTIF", gizli: false, allowedTabs: ["ALL"], eklenmeTarihi: "01.01.1988" }
      ],
      customTabs: [],
      vehicles: [
        { _rowIndex: 2, plaka: "01BIC466", modelBirim: "İtfaiye Aracı", durum: "AKTIF", eklenmeTarihi: "01.01.1988" },
        { _rowIndex: 3, plaka: "01YS955", modelBirim: "İtfaiye Aracı", durum: "AKTIF", eklenmeTarihi: "01.01.1988" },
        { _rowIndex: 4, plaka: "01YS956", modelBirim: "İtfaiye Aracı", durum: "AKTIF", eklenmeTarihi: "01.01.1988" },
        { _rowIndex: 5, plaka: "01AHB740", modelBirim: "İtfaiye Aracı", durum: "AKTIF", eklenmeTarihi: "01.01.1988" },
        { _rowIndex: 6, plaka: "01DAA59", modelBirim: "İtfaiye Aracı", durum: "AKTIF", eklenmeTarihi: "01.01.1988" },
        { _rowIndex: 7, plaka: "01AHU548", modelBirim: "İtfaiye Aracı", durum: "AKTIF", eklenmeTarihi: "01.01.1988" },
        { _rowIndex: 8, plaka: "01AHY816", modelBirim: "İtfaiye Aracı", durum: "AKTIF", eklenmeTarihi: "01.01.1988" },
        { _rowIndex: 9, plaka: "01AIS669", modelBirim: "İtfaiye Aracı", durum: "AKTIF", eklenmeTarihi: "01.01.1988" },
        { _rowIndex: 10, plaka: "01DAA51", modelBirim: "İtfaiye Aracı", durum: "AKTIF", eklenmeTarihi: "01.01.1988" }
      ],
      logs: [],
      announcements: [],
      modules: { Firmalar: [], Gunluk_Log: [], Hidrant: [], YSC: [], Egitimler: [], Ekipmanlar: [], Sunumlar: [], Arac_Arizalari: [] }
    };

    let currentSessionUser = { tc: "", name: "Misafir", shift: "A", role: "USER", allowedTabs: ["ALL"] };
    let isAdminAuthenticated = false;
    let activeModuleKey = null;
    let activeCustomTabObj = null;
    let editingRecordRowIndex = null;
    let pendingPinCallback = null;
    let selectedAnnouncementImageBase64 = "";
    let bannerCountdownInterval = null;
    let navigationHistory = [{ type: "tab", key: "ANA EKRAN" }];
    let isGoingBack = false;
    let isBootstrapping = false;
    let lastAutoFilledCompanyAddress = "";
    let lastMatchedCompanyName = "";

    /* HİDRANT HARİTA DURUMU */
    let hydrantMapInstance = null;
    let hydrantMarkersLayer = null;
    let hydrantUserLayer = null;
    let hydrantMarkersByRow = {};
    let activeHydrantStatusFilter = "ALL";
    let userCurrentCoords = null;

    function isAdminUser() {
      return isAdminAuthenticated || currentSessionUser.role === "ADMIN" || currentSessionUser.tc === ADMIN_TC;
    }

    function normalizeShift(val) {
      const s = String(val || "A").toUpperCase().replace("VARDİYASI", "").replace("VARDİYA", "").trim();
      return SHIFTS.includes(s) ? s : "A";
    }

    function showWelcomeToast(name, shift, isAdmin) {
      const toast = document.getElementById("login-welcome-toast");
      const text = document.getElementById("login-welcome-text");
      if (!toast || !text) return;
      const roleTag = isAdmin ? "ADMIN • TÜM VARDİYALAR" : `${shift} Vardiyası`;
      text.innerText = `Hoş geldiniz, ${name} (${roleTag})`;
      toast.classList.add("show");
      setTimeout(() => toast.classList.remove("show"), 4500);
    }

    function applyShiftUI() {
      const adminMode = isAdminUser();
      const topSel = document.getElementById("topbar-shift-select");
      if (topSel) {
        topSel.value = activeShift;
        topSel.disabled = !adminMode;
        topSel.title = adminMode ? "Admin: Tüm vardiyalar arası geçiş yapabilirsiniz" : `Sadece ${activeShift} Vardiyası verileri görüntüleniyor`;
      }
      const loginSel = document.getElementById("portal-shift-input");
      if (loginSel) loginSel.value = activeShift;
      const sidebarLbl = document.getElementById("sidebar-shift-label");
      if (sidebarLbl) sidebarLbl.innerText = adminMode ? `ADMIN • ${activeShift} Vardiyası` : `${activeShift} Vardiyası • İtfaiye`;
      const heroBadge = document.getElementById("hero-shift-badge");
      if (heroBadge) heroBadge.innerText = adminMode ? `ADMIN • ${activeShift} VARDİYASI` : `${activeShift} VARDİYASI`;
      const heroTitle = document.getElementById("hero-shift-title");
      if (heroTitle) heroTitle.innerText = `${activeShift} Vardiyası İtfaiye Komuta & Operasyon Portalı`;

      const displayName = currentSessionUser.name || "Misafir";
      const heroUser = document.getElementById("hero-user-name");
      if (heroUser) heroUser.innerText = `${displayName} (${adminMode ? "ADMIN" : activeShift + " Vardiya"})`;

      const pill = document.getElementById("topbar-user-pill");
      const pillName = document.getElementById("topbar-user-name");
      if (pill && pillName) {
        if (currentSessionUser.tc || (displayName && displayName !== "Misafir")) {
          pillName.innerText = `${displayName} (${activeShift})`;
          pill.style.display = "inline-flex";
        } else {
          pill.style.display = "none";
        }
      }
    }

    function changeActiveShift(newShift) {
      if (!isAdminUser()) {
        const topSel = document.getElementById("topbar-shift-select");
        if (topSel) topSel.value = activeShift;
        return;
      }
      activeShift = normalizeShift(newShift);
      currentSessionUser.shift = activeShift;
      sessionStorage.setItem("portal_session_shift", activeShift);
      const saved8h = getValidSavedSession();
      if (saved8h) {
        saved8h.shift = activeShift;
        localStorage.setItem("portal_8h_session", JSON.stringify(saved8h));
      }
      applyShiftUI();
      if (activeModuleKey && editingRecordRowIndex === null) {
        renderModuleWorkspace(activeModuleKey);
      }
      renderAnnouncementsFeed();
    }

    function formatDateTR(d) {
      const date = d instanceof Date ? d : new Date(d || Date.now());
      if (isNaN(date.getTime())) return "01.01.2026";
      return `${String(date.getDate()).padStart(2, "0")}.${String(date.getMonth() + 1).padStart(2, "0")}.${date.getFullYear()}`;
    }

    function formatTimeTR(d) {
      const date = d instanceof Date ? d : new Date(d || Date.now());
      if (isNaN(date.getTime())) return "10:10";
      return `${String(date.getHours()).padStart(2, "0")}:${String(date.getMinutes()).padStart(2, "0")}`;
    }

    function getDayKeyTR(d) {
      const date = d instanceof Date ? d : new Date(d || Date.now());
      return `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, "0")}-${String(date.getDate()).padStart(2, "0")}`;
    }

    function normalizeDateInput(val) {
      if (val === undefined || val === null) return formatDateTR(new Date());
      if (val instanceof Date) return formatDateTR(val);
      const s = String(val).trim();
      if (!s) return formatDateTR(new Date());
      const mIso = s.match(/^(\d{4})-(\d{1,2})-(\d{1,2})(?:[T\s].*)?$/);
      if (mIso) return `${String(mIso[3]).padStart(2, "0")}.${String(mIso[2]).padStart(2, "0")}.${mIso[1]}`;
      const mSlash = s.match(/^(\d{1,2})\/(\d{1,2})\/(\d{4})(?:\s.*)?$/);
      if (mSlash) return `${String(mSlash[1]).padStart(2, "0")}.${String(mSlash[2]).padStart(2, "0")}.${mSlash[3]}`;
      const mDmy = s.match(/^(\d{1,2})\.(\d{1,2})\.(\d{4})(?:\s.*)?$/);
      if (mDmy) return `${String(mDmy[1]).padStart(2, "0")}.${String(mDmy[2]).padStart(2, "0")}.${mDmy[3]}`;
      const parsed = new Date(s.replace(/\s*\([^)]*\)\s*$/, "").trim());
      if (!isNaN(parsed.getTime())) return formatDateTR(parsed);
      return s;
    }

    function toIsoDateInput(dmyStr) {
      const m = normalizeDateInput(dmyStr).match(/^(\d{1,2})\.(\d{1,2})\.(\d{4})$/);
      return m ? `${m[3]}-${String(m[2]).padStart(2, "0")}-${String(m[1]).padStart(2, "0")}` : "";
    }

    function normalizeTimeInput(val) {
      if (!val) return formatTimeTR(new Date());
      const m = String(val).trim().match(/(\d{1,2}):(\d{2})/);
      return m ? `${String(m[1]).padStart(2, "0")}:${m[2]}` : String(val).trim();
    }

    function isDateColumnName(colName) { return String(colName || "").toUpperCase().includes("TARİH"); }
    function isTimeColumnName(colName) {
      const u = String(colName || "").toUpperCase();
      return u === "SAAT" || u.endsWith(" SAATİ") || u.includes("SAATİ");
    }

    function escapeHtml(str) {
      return String(str ?? "").replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;").replace(/"/g, "&quot;").replace(/'/g, "&#039;");
    }

    function normalizeTrCompare(str) {
      return String(str || "")
        .replace(/İ/g, "i")
        .replace(/I/g, "ı")
        .replace(/Ş/g, "ş")
        .replace(/Ğ/g, "ğ")
        .replace(/Ü/g, "ü")
        .replace(/Ö/g, "ö")
        .replace(/Ç/g, "ç")
        .toLowerCase()
        .trim()
        .replace(/\s+/g, " ");
    }

    function isPersonHidden(p) {
      if (!p) return false;
      if (p.gizli === true || p.gizli === 1 || String(p.gizli || "").toUpperCase() === "GİZLİ" || String(p.gizli || "").toUpperCase() === "EVET") return true;
      return String(p.durum || "").toUpperCase() === "GİZLİ";
    }

    function findRegisteredCompanyByName(queryName) {
      const q = normalizeTrCompare(queryName);
      if (!q) return null;
      const firms = (state.modules.Firmalar || []).filter(r => isAdminUser() || normalizeShift(r["VARDİYA"] || r.vardiya || "A") === activeShift);
      const exact = firms.find(f => normalizeTrCompare(f["FİRMA ADI"]) === q);
      if (exact) return exact;
      return firms.find(f => {
        const name = normalizeTrCompare(f["FİRMA ADI"]);
        return name && (name.includes(q) || (q.length >= 2 && name.startsWith(q)) || (q.length >= 4 && q.includes(name)));
      }) || null;
    }

    function handleGunlukLogPlaceInput() {
      const placeInput = document.getElementById("jf_OLAY_YER_");
      const addrInput = document.getElementById("jf_OLAY_YER__ADRES_");
      if (!placeInput || !addrInput) return;

      const matched = findRegisteredCompanyByName(placeInput.value);
      if (!matched) {
        lastMatchedCompanyName = "";
        return;
      }

      const companyName = String(matched["FİRMA ADI"] || "").trim();
      const companyAddr = String(matched["ADRES"] || "").trim();
      const currentAddr = addrInput.value.trim();
      const canOverwriteAddr = !currentAddr || normalizeTrCompare(currentAddr) === normalizeTrCompare(lastAutoFilledCompanyAddress);

      if (companyAddr && canOverwriteAddr) {
        addrInput.value = companyAddr;
        lastAutoFilledCompanyAddress = companyAddr;
      }
      if (companyName && normalizeTrCompare(placeInput.value) !== normalizeTrCompare(companyName) && lastMatchedCompanyName !== companyName) {
        lastMatchedCompanyName = companyName;
      }
    }

    function parseLatLng(konumStr) {
      if (!konumStr) return null;
      const matches = String(konumStr).trim().match(/-?\d+(?:[.,]\d+)?/g);
      if (!matches || matches.length < 2) return null;
      const lat = parseFloat(matches[0].replace(",", "."));
      const lng = parseFloat(matches[1].replace(",", "."));
      if (isNaN(lat) || isNaN(lng) || lat < -90 || lat > 90 || lng < -180 || lng > 180) return null;
      return { lat, lng };
    }

    function calculateDistanceKm(lat1, lon1, lat2, lon2) {
      const R = 6371;
      const toRad = deg => deg * Math.PI / 180;
      const dLat = toRad(lat2 - lat1);
      const dLon = toRad(lon2 - lon1);
      const a = Math.sin(dLat / 2) ** 2 + Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) * Math.sin(dLon / 2) ** 2;
      return R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
    }

    function getCurrentDeviceCoords() {
      return new Promise((resolve, reject) => {
        if (!navigator.geolocation) { reject(new Error("Tarayıcınız konum servisini desteklemiyor.")); return; }
        navigator.geolocation.getCurrentPosition(
          (pos) => resolve({ lat: pos.coords.latitude, lng: pos.coords.longitude }),
          (err) => reject(err),
          { enableHighAccuracy: true, timeout: 12000, maximumAge: 0 }
        );
      });
    }

    async function fetchHydrantLocationToInput(inputId, btnEl, silentMode = false) {
      const inp = document.getElementById(inputId);
      if (!inp) return;
      if (silentMode && inp.value && inp.value.trim() !== "") return;
      const prevHtml = btnEl ? btnEl.innerHTML : "";
      if (btnEl) { btnEl.disabled = true; btnEl.innerHTML = `<i class="fa-solid fa-spinner fa-spin"></i> Alınıyor...`; }
      try {
        const coords = await getCurrentDeviceCoords();
        userCurrentCoords = coords;
        const curInp = document.getElementById(inputId);
        if (curInp && (!silentMode || !curInp.value.trim())) {
          curInp.value = `${coords.lat.toFixed(6)}, ${coords.lng.toFixed(6)}`;
          curInp.dispatchEvent(new Event("input"));
        }
        if (activeModuleKey === "Hidrant") initOrUpdateHydrantMap();
      } catch (e) {
        if (!silentMode) alert("Mevcut konum alınamadı. Lütfen konum iznini kontrol ediniz.");
      } finally {
        if (btnEl) { btnEl.disabled = false; btnEl.innerHTML = prevHtml || `<i class="fa-solid fa-location-crosshairs"></i> Konum Çek`; }
      }
    }

    async function navigateFromCurrentLocationToCoords(destLat, destLng) {
      const dest = `${destLat},${destLng}`;
      try {
        const cur = userCurrentCoords || await getCurrentDeviceCoords();
        window.open(`https://www.google.com/maps/dir/?api=1&origin=${encodeURIComponent(`${cur.lat},${cur.lng}`)}&destination=${encodeURIComponent(dest)}&travelmode=driving`, "_blank", "noopener,noreferrer");
      } catch (e) {
        window.open(`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(dest)}&travelmode=driving`, "_blank", "noopener,noreferrer");
      }
    }

    function normalizeExternalUrl(urlStr) {
      const raw = String(urlStr || "").trim();
      if (!raw) return "";
      if (/^https?:\/\//i.test(raw)) return raw;
      if (/^(www\.|[a-z0-9-]+\.[a-z]{2,})/i.test(raw)) return `https://${raw}`;
      return "";
    }

    function getHydrantStatusStyle(durum) {
      const norm = String(durum || "").toLowerCase().trim();
      if (norm === "faal") return { color: "#16a34a", bg: "#dcfce7", textColor: "#166534", icon: "fa-check", label: "Faal" };
      if (norm === "gayrifaal" || norm === "kırık" || norm === "kirik") return { color: "#dc2626", bg: "#fee2e2", textColor: "#991b1b", icon: "fa-xmark", label: durum || "Gayrifaal" };
      if (norm === "bakım gerekli" || norm === "bakim gerekli") return { color: "#d97706", bg: "#fef3c7", textColor: "#92400e", icon: "fa-wrench", label: durum || "Bakım gerekli" };
      if (norm === "peyzaj") return { color: "#0d9488", bg: "#ccfbf1", textColor: "#115e59", icon: "fa-seedling", label: durum || "Peyzaj" };
      if (norm === "kontrol edilemedi") return { color: "#475569", bg: "#e2e8f0", textColor: "#1e293b", icon: "fa-question", label: durum || "Kontrol edilemedi" };
      return { color: "#0284c7", bg: "#e0f2fe", textColor: "#075985", icon: "fa-faucet-drip", label: durum || "Belirtilmemiş" };
    }

    function getAllMenuItems() {
      const customItems = (state.customTabs || [])
        .filter(ct => String(ct.status || "AKTIF").toUpperCase() === "AKTIF" && ct.title && ct.url)
        .map(ct => ({ key: "CUSTOM_" + ct.id, title: ct.title, isCustomTab: true, customTabObj: ct, icon: ct.icon || "fa-link", desc: ct.url, accent: "#2563eb", soft: "#eff6ff" }));
      return baseMenuItems.concat(customItems);
    }

    function getPermissionTabChoices() {
      return BUILTIN_TABS.concat((state.customTabs || []).map(ct => ct.title).filter(Boolean));
    }

    function getActivePersonnelNames() {
      const adminMode = isAdminUser();
      return (state.personnel || [])
        .filter(p => (p.durum || "AKTIF").toUpperCase() === "AKTIF" && !isPersonHidden(p) && (adminMode || normalizeShift(p.vardiya || p["VARDİYA"] || "A") === activeShift))
        .map(p => p.adSoyad)
        .filter(Boolean);
    }

    function getActiveVehiclePlates() {
      return (state.vehicles || []).filter(v => (v.durum || "AKTIF").toUpperCase() === "AKTIF").map(v => v.plaka).filter(Boolean);
    }

    function canUserAccessTab(tabKey, title) {
      if (isAdminUser()) return true;
      const allowed = currentSessionUser.allowedTabs || ["ALL"];
      if (!allowed || allowed.length === 0 || allowed.includes("ALL")) return true;
      return allowed.includes(tabKey) || (title && allowed.includes(title));
    }

    function hasBackend() { return typeof APPS_SCRIPT_URL === "string" && APPS_SCRIPT_URL.trim().startsWith("https://"); }

    async function apiGet(params) {
      const q = new URLSearchParams(Object.assign({}, params, { vardiya: activeShift, t: Date.now() })).toString();
      const res = await fetch(`${APPS_SCRIPT_URL}?${q}`, { method: "GET" });
      return await res.json();
    }

    async function apiPost(payload) {
      const enriched = Object.assign({}, payload, {
        vardiya: normalizeShift(payload.vardiya || activeShift),
        sessionShift: activeShift,
        sessionTc: currentSessionUser.tc || "",
        sessionRole: isAdminUser() ? "ADMIN" : (currentSessionUser.role || "USER")
      });
      const res = await fetch(APPS_SCRIPT_URL, {
        method: "POST",
        headers: { "Content-Type": "text/plain;charset=utf-8" },
        body: JSON.stringify(enriched)
      });
      return await res.json();
    }

    function applyServerData(data) {
      if (!data || !data.ok) return;
      if (data.settings) state.settings = Object.assign({}, state.settings, data.settings);
      if (Array.isArray(data.personnel)) {
        state.personnel = data.personnel.map(p => Object.assign({}, p, {
          vardiya: normalizeShift(p.vardiya || p["VARDİYA"] || "A"),
          gizli: isPersonHidden(p),
          ayakkabiNumarasi: p.ayakkabiNumarasi || p["AYAKKABI NUMARASI"] || "",
          ehliyet: p.ehliyet || p["EHLİYET"] || ""
        }));
      }
      if (Array.isArray(data.customTabs)) state.customTabs = data.customTabs;
      if (Array.isArray(data.vehicles)) state.vehicles = data.vehicles;
      if (Array.isArray(data.logs)) state.logs = data.logs;
      if (Array.isArray(data.announcements)) state.announcements = data.announcements;
      if (data.modules && typeof data.modules === "object") state.modules = Object.assign({}, state.modules, data.modules);
      renderMenu();
      renderHomeCards();
      renderAnnouncementsFeed();
      if (isAdminAuthenticated) renderAdminPanel();
      if (activeModuleKey && editingRecordRowIndex === null) renderModuleWorkspace(activeModuleKey);
    }

    async function syncAllFromSheet(showBannerIfNew) {
      const lbl = document.getElementById("sync-status-label");
      if (!hasBackend()) {
        if (lbl) lbl.innerText = "Yerel Mod • Google Sheet URL Bağlı";
        renderMenu(); renderHomeCards(); renderAnnouncementsFeed();
        return;
      }
      if (isBootstrapping) return;
      isBootstrapping = true;
      try {
        if (lbl) lbl.innerText = "Google Sheet Senkronize Ediliyor...";
        const data = await apiGet({ action: "bootstrap", vardiya: activeShift, tc: currentSessionUser.tc || "", role: isAdminUser() ? "ADMIN" : (currentSessionUser.role || "USER") });
        if (data && data.ok) {
          const activeKey = document.getElementById("current-page-title")?.getAttribute("data-active-key");
          applyServerData(data);
          if (activeKey && activeKey !== "ANA EKRAN" && activeKey !== "ADMIN") {
            openTabByKey(activeKey, true);
          }
          if (lbl) lbl.innerText = `Google Sheet Senkronize (${activeShift} Vardiya • ${formatTimeTR(new Date())})`;
          const visibleAnns = getVisibleAnnouncements();
          if (visibleAnns.length > 0) {
            const latest = visibleAnns[0];
            const lastId = sessionStorage.getItem("portal_last_banner_id");
            if (showBannerIfNew || String(latest.id) !== String(lastId)) {
              sessionStorage.setItem("portal_last_banner_id", String(latest.id));
              showTopAnnouncementBanner(latest);
            }
          }
        }
      } catch (e) {
        if (lbl) lbl.innerText = "Bağlantı Bekleniyor";
      } finally {
        isBootstrapping = false;
      }
    }

    /* 8 SAATLİK OTURUM YÖNETİMİ */
    function getValidSavedSession() {
      try {
        const raw = localStorage.getItem("portal_8h_session");
        if (!raw) return null;
        const parsed = JSON.parse(raw);
        if (!parsed || !parsed.tc || !parsed.loginAt || !parsed.dayKey) return null;
        const now = Date.now();
        if (parsed.dayKey !== getDayKeyTR(new Date(now))) { localStorage.removeItem("portal_8h_session"); return null; }
        if ((now - Number(parsed.loginAt)) > SESSION_TTL_MS) { localStorage.removeItem("portal_8h_session"); return null; }
        return parsed;
      } catch (e) {
        return null;
      }
    }

    function persistSessionUser(userObj) {
      const sh = normalizeShift(userObj.shift || activeShift);
      activeShift = sh;
      currentSessionUser = Object.assign({}, userObj, { shift: sh });
      const now = Date.now();
      sessionStorage.setItem("portal_unlocked", "true");
      sessionStorage.setItem("portal_session_shift", sh);
      sessionStorage.setItem("portal_session_tc", userObj.tc || "");
      sessionStorage.setItem("portal_session_name", userObj.name || "");
      sessionStorage.setItem("portal_session_role", userObj.role || "USER");
      sessionStorage.setItem("portal_session_tabs", JSON.stringify(userObj.allowedTabs || ["ALL"]));
      if (userObj.tc && String(userObj.tc).trim().length === 11) {
        localStorage.setItem("portal_8h_session", JSON.stringify({
          tc: String(userObj.tc).trim(),
          name: userObj.name || "",
          shift: sh,
          role: userObj.role || "USER",
          allowedTabs: userObj.allowedTabs || ["ALL"],
          loginAt: now,
          dayKey: getDayKeyTR(new Date(now))
        }));
      }
      applyShiftUI();
    }

    window.onload = async function() {
      startLiveClock();
      const valid8h = getValidSavedSession();
      if (valid8h) {
        activeShift = normalizeShift(valid8h.shift || "A");
        currentSessionUser = { tc: valid8h.tc, name: valid8h.name || valid8h.tc, shift: activeShift, role: valid8h.role || "USER", allowedTabs: valid8h.allowedTabs || ["ALL"] };
        if (valid8h.role === "ADMIN" && valid8h.tc === ADMIN_TC) isAdminAuthenticated = true;
        sessionStorage.setItem("portal_unlocked", "true");
      } else {
        activeShift = normalizeShift(sessionStorage.getItem("portal_session_shift") || "A");
        const savedTc = sessionStorage.getItem("portal_session_tc") || "";
        const savedName = sessionStorage.getItem("portal_session_name") || "Misafir";
        const savedRole = sessionStorage.getItem("portal_session_role") || "USER";
        const savedTabsRaw = sessionStorage.getItem("portal_session_tabs");
        if (savedTc) {
          currentSessionUser = { tc: savedTc, name: savedName, shift: activeShift, role: savedRole, allowedTabs: savedTabsRaw ? JSON.parse(savedTabsRaw) : ["ALL"] };
          if (savedRole === "ADMIN" && savedTc === ADMIN_TC) isAdminAuthenticated = true;
        }
      }

      applyShiftUI();
      renderMenu();
      renderHomeCards();
      renderAdminNewPersonnelTabs();
      openTabByKey("ANA EKRAN", true);
      await syncAllFromSheet(false);
      await checkInitialLockScreen();
    };

    function startLiveClock() {
      function tick() {
        const now = new Date();
        const clockEl = document.getElementById("live-clock");
        const dateEl = document.getElementById("live-date");
        if (clockEl) clockEl.innerText = `${String(now.getHours()).padStart(2, "0")}:${String(now.getMinutes()).padStart(2, "0")}:${String(now.getSeconds()).padStart(2, "0")}`;
        if (dateEl) dateEl.innerText = formatDateTR(now);
      }
      tick();
      setInterval(tick, 1000);
    }

    function renderMenu() {
      const nav = document.getElementById("nav-menu");
      if (!nav) return;
      nav.innerHTML = "";
      let customLabelAdded = false;
      getAllMenuItems().forEach(item => {
        if (!canUserAccessTab(item.key, item.title)) return;
        if (item.isCustomTab && !customLabelAdded) {
          const lbl = document.createElement("div");
          lbl.className = "nav-section-label";
          lbl.innerText = "Özel Bağlantı Sekmeleri";
          nav.appendChild(lbl);
          customLabelAdded = true;
        }
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = "nav-item";
        btn.setAttribute("data-tab-key", item.key);
        btn.title = item.title;
        btn.innerHTML = `<i class="fa-solid ${item.icon}"></i> <span>${escapeHtml(item.title)}</span>`;
        btn.onclick = () => {
          openTabByKey(item.key);
          if (window.innerWidth <= 768) {
            document.getElementById("sidebar").classList.remove("open");
            document.getElementById("sidebar-overlay").classList.remove("open");
          }
        };
        nav.appendChild(btn);
      });
      highlightActiveNav();
    }

    function highlightActiveNav(isAdmin = false) {
      const curKey = document.getElementById("current-page-title").getAttribute("data-active-key") || "ANA EKRAN";
      document.querySelectorAll(".nav-item").forEach(btn => btn.classList.toggle("active", !isAdmin && btn.getAttribute("data-tab-key") === curKey));
      document.getElementById("admin-nav-btn").classList.toggle("active", !!isAdmin);
    }

    function renderHomeCards() {
      const grid = document.getElementById("home-modules-grid");
      if (!grid) return;
      grid.innerHTML = "";
      getAllMenuItems().forEach(item => {
        if (item.isHome || !canUserAccessTab(item.key, item.title)) return;
        const card = document.createElement("button");
        card.type = "button";
        card.className = "module-card";
        card.style.setProperty("--card-accent", item.accent || "#dc2626");
        card.style.setProperty("--card-soft", item.soft || "#fef2f2");
        card.innerHTML = `
          <div class="module-top"><div class="module-icon"><i class="fa-solid ${item.icon}"></i></div><div class="module-arrow"><i class="fa-solid fa-arrow-right"></i></div></div>
          <div class="module-info"><h4>${escapeHtml(item.title)}</h4><p>${escapeHtml(item.desc || "")}</p></div>
        `;
        card.onclick = () => openTabByKey(item.key);
        grid.appendChild(card);
      });
    }

    function openTabByKey(key, skipHistory = false) {
      const allItems = getAllMenuItems();
      const item = allItems.find(m => m.key === key) || allItems[0];
      if (!canUserAccessTab(item.key, item.title)) { alert("Bu sekmeye erişim yetkiniz bulunmamaktadır."); return; }

      if (!skipHistory && !isGoingBack) {
        const last = navigationHistory[navigationHistory.length - 1];
        if (!last || last.type !== "tab" || last.key !== item.key) navigationHistory.push({ type: "tab", key: item.key });
      }

      document.querySelectorAll(".view-panel").forEach(v => v.style.display = "none");
      const titleEl = document.getElementById("current-page-title");
      titleEl.innerText = item.title;
      titleEl.setAttribute("data-active-key", item.key);
      highlightActiveNav(false);

      if (item.isHome) {
        activeModuleKey = null; activeCustomTabObj = null;
        document.getElementById("home-dashboard").style.display = "block";
      } else if (item.isAnnouncements) {
        activeModuleKey = null; activeCustomTabObj = null;
        document.getElementById("announcements-view").style.display = "block";
        renderAnnouncementsFeed();
      } else if (item.isEmergencyPhones) {
        activeModuleKey = null; activeCustomTabObj = null;
        document.getElementById("emergency-phones-view").style.display = "block";
      } else if (item.isCustomTab && item.customTabObj) {
        activeModuleKey = null; activeCustomTabObj = item.customTabObj;
        document.getElementById("custom-tab-view").style.display = "block";
        document.getElementById("custom-tab-heading").innerText = item.customTabObj.title;
        document.getElementById("custom-tab-url-label").innerText = item.customTabObj.url;
        document.getElementById("custom-tab-external-link").href = item.customTabObj.url;
        document.getElementById("custom-tab-iframe").src = item.customTabObj.url;
      } else if (item.moduleKey) {
        activeModuleKey = item.moduleKey;
        activeCustomTabObj = null;
        editingRecordRowIndex = null;
        activeHydrantStatusFilter = "ALL";
        document.getElementById("module-workspace-view").style.display = "block";
        renderModuleWorkspace(item.moduleKey);
      }
    }

    function reloadCustomTabIframe() {
      if (!activeCustomTabObj || !activeCustomTabObj.url) return;
      document.getElementById("custom-tab-iframe").src = "about:blank";
      setTimeout(() => { document.getElementById("custom-tab-iframe").src = activeCustomTabObj.url; }, 60);
    }

    function openAdminSection() {
      if (!isGoingBack) {
        const last = navigationHistory[navigationHistory.length - 1];
        if (!last || last.type !== "admin") navigationHistory.push({ type: "admin" });
      }
      activeModuleKey = null; activeCustomTabObj = null;
      document.querySelectorAll(".view-panel").forEach(v => v.style.display = "none");
      const titleEl = document.getElementById("current-page-title");
      titleEl.innerText = "ADMIN PANELİ";
      titleEl.setAttribute("data-active-key", "ADMIN");
      highlightActiveNav(true);
      document.getElementById("admin-view").style.display = "block";
      if (isAdminAuthenticated) renderAdminPanel();
      if (window.innerWidth <= 768) {
        document.getElementById("sidebar").classList.remove("open");
        document.getElementById("sidebar-overlay").classList.remove("open");
      }
    }

    function goToPreviousPage() {
      if (navigationHistory.length > 1) {
        navigationHistory.pop();
        const prev = navigationHistory[navigationHistory.length - 1];
        isGoingBack = true;
        try {
          if (prev.type === "admin") openAdminSection();
          else openTabByKey(prev.key);
        } finally { isGoingBack = false; }
        return;
      }
      openTabByKey("ANA EKRAN");
    }

    function handleMenuToggle() {
      const sidebar = document.getElementById("sidebar");
      const overlay = document.getElementById("sidebar-overlay");
      if (window.innerWidth <= 768) { sidebar.classList.toggle("open"); overlay.classList.toggle("open"); }
      else { sidebar.classList.toggle("collapsed"); }
    }

    function toggleFullscreenMode() {
      document.body.classList.toggle("fullscreen-mode");
      if (activeModuleKey === "Hidrant" && hydrantMapInstance) setTimeout(() => hydrantMapInstance.invalidateSize(), 180);
    }

    function openGuestPortalInLockScreen() {
      document.getElementById("portal-login-card").style.display = "none";
      const lockScreen = document.getElementById("portal-lock-screen");
      if (lockScreen) lockScreen.classList.add("guest-fullscreen-active");
      const shell = document.getElementById("portal-guest-shell");
      shell.style.display = "flex";
      document.getElementById("portal-guest-iframe").src = GUEST_PORTAL_URL;
    }

    function closeGuestPortalInLockScreen() {
      document.getElementById("portal-guest-iframe").src = "about:blank";
      document.getElementById("portal-guest-shell").style.display = "none";
      const lockScreen = document.getElementById("portal-lock-screen");
      if (lockScreen) lockScreen.classList.remove("guest-fullscreen-active");
      document.getElementById("portal-login-card").style.display = "block";
    }

    function logoutPortal() {
      isAdminAuthenticated = false;
      currentSessionUser = { tc: "", name: "Misafir", shift: activeShift, role: "USER", allowedTabs: ["ALL"] };
      sessionStorage.removeItem("portal_unlocked");
      sessionStorage.removeItem("portal_session_tc");
      sessionStorage.removeItem("portal_session_name");
      sessionStorage.removeItem("portal_session_role");
      sessionStorage.removeItem("portal_session_tabs");
      localStorage.removeItem("portal_8h_session");
      const tcEl = document.getElementById("portal-tc-input");
      const passEl = document.getElementById("portal-pass-input");
      const errEl = document.getElementById("portal-lock-error");
      if (tcEl) tcEl.value = "";
      if (passEl) passEl.value = "";
      if (errEl) errEl.style.display = "none";
      applyShiftUI();
      closeGuestPortalInLockScreen();
      document.getElementById("portal-lock-screen").style.display = "flex";
    }

    async function checkInitialLockScreen() {
      if (!state.settings.lockEnabled) {
        closeGuestPortalInLockScreen();
        document.getElementById("portal-lock-screen").style.display = "none";
        return;
      }
      const valid8h = getValidSavedSession();
      if (valid8h) {
        closeGuestPortalInLockScreen();
        document.getElementById("portal-lock-screen").style.display = "none";
        return;
      }
      const isUnlockedSession = sessionStorage.getItem("portal_unlocked") === "true";
      document.getElementById("portal-lock-screen").style.display = isUnlockedSession ? "none" : "flex";
    }

    async function checkPortalPassword() {
      const selectedShift = normalizeShift(document.getElementById("portal-shift-input")?.value || "A");
      const tc = document.getElementById("portal-tc-input").value.replace(/\D/g, "").trim();
      const pass = document.getElementById("portal-pass-input").value.trim();
      const errEl = document.getElementById("portal-lock-error");
      const loginBtn = document.getElementById("portal-login-btn");
      if (tc.length !== 11) { errEl.innerText = "Lütfen 11 haneli T.C. Kimlik Numaranızı giriniz!"; errEl.style.display = "block"; return; }
      if (!pass) { errEl.innerText = "Lütfen portal giriş şifresini giriniz!"; errEl.style.display = "block"; return; }

      if (loginBtn) loginBtn.disabled = true;
      try {
        if (tc === (state.settings.adminTc || ADMIN_TC) && pass === (state.settings.adminPass || ADMIN_PASS)) {
          isAdminAuthenticated = true;
          persistSessionUser({ tc: ADMIN_TC, name: "Murat ORTAÇ", shift: selectedShift, role: "ADMIN", allowedTabs: ["ALL"] });
          closeGuestPortalInLockScreen();
          document.getElementById("portal-lock-screen").style.display = "none";
          errEl.style.display = "none";
          showWelcomeToast("Murat ORTAÇ", selectedShift, true);
          await syncAllFromSheet(false);
          openTabByKey("ANA EKRAN", true);
          return;
        }

        if (hasBackend()) {
          try {
            const res = await apiPost({ action: "login", tc: tc, password: pass, vardiya: selectedShift, device: navigator.platform || "Mobil/Web" });
            if (res && res.ok && res.allowed) {
              const userShift = normalizeShift(res.user?.shift || res.user?.vardiya || selectedShift);
              if (userShift !== selectedShift) {
                errEl.innerText = `Hatalı vardiya seçimi! Bu T.C. Kimlik No ${userShift} Vardiyasına kayıtlıdır.`;
                errEl.style.display = "block";
                return;
              }
              const fullName = res.user?.name || res.user?.adSoyad || tc;
              const u = Object.assign({ tc: tc, name: fullName, shift: userShift, role: "PERSONEL", allowedTabs: ["ALL"] }, res.user || {}, { name: fullName, shift: userShift });
              persistSessionUser(u);
              closeGuestPortalInLockScreen();
              document.getElementById("portal-lock-screen").style.display = "none";
              errEl.style.display = "none";
              showWelcomeToast(fullName, userShift, false);
              await syncAllFromSheet(false);
              openTabByKey("ANA EKRAN", true);
            } else {
              errEl.innerText = (res && res.message) ? res.message : "Giriş reddedildi!";
              errEl.style.display = "block";
            }
            return;
          } catch (e) {}
        }

        if (pass !== (state.settings.sharedPassword || "12345")) { errEl.innerText = "Portal giriş şifresi hatalı!"; errEl.style.display = "block"; return; }
        const person = state.personnel.find(p => p.tc && p.tc === tc);
        if (!person) { errEl.innerText = "Bu T.C. Kimlik Numarası tanımlı değil!"; errEl.style.display = "block"; return; }
        if (person.durum !== "AKTIF") { errEl.innerText = "Kullanıcı durumu PASİF!"; errEl.style.display = "block"; return; }

        const personShift = normalizeShift(person.vardiya || person["VARDİYA"] || "A");
        if (personShift !== selectedShift) {
          errEl.innerText = `Hatalı vardiya seçimi! ${person.adSoyad} personeli ${personShift} Vardiyasına kayıtlıdır.`;
          errEl.style.display = "block";
          return;
        }

        persistSessionUser({ tc: person.tc, name: person.adSoyad, shift: personShift, role: "PERSONEL", allowedTabs: person.allowedTabs || ["ALL"] });
        closeGuestPortalInLockScreen();
        document.getElementById("portal-lock-screen").style.display = "none";
        errEl.style.display = "none";
        showWelcomeToast(person.adSoyad, personShift, false);
        renderMenu(); renderHomeCards();
        openTabByKey("ANA EKRAN", true);
      } finally {
        if (loginBtn) loginBtn.disabled = false;
      }
    }

    function requestProtectedAction(title, callback) {
      pendingPinCallback = callback;
      document.getElementById("pinModalTitle").innerText = title || "Yetkili Şifresi";
      const inp = document.getElementById("pinInput");
      inp.value = "";
      document.getElementById("pinModal").style.display = "flex";
      setTimeout(() => inp.focus(), 80);
    }
    function closePinModal() { document.getElementById("pinModal").style.display = "none"; pendingPinCallback = null; }
    function confirmPinModal() {
      const entered = document.getElementById("pinInput").value.trim();
      if (entered !== String(state.settings.actionPin || "394393").trim() && entered !== (state.settings.adminPass || ADMIN_PASS)) {
        alert("Hatalı şifre! İşlem onaylanmadı.");
        document.getElementById("pinInput").value = "";
        return;
      }
      const cb = pendingPinCallback;
      closePinModal();
      if (typeof cb === "function") cb();
    }

    /* DUYURULAR (VARDİYA İZOLASYONLU) */
    function getVisibleAnnouncements() {
      const adminMode = isAdminUser();
      return (state.announcements || []).filter(a => {
        if (adminMode) return true;
        const target = String(a.vardiya || "TÜMÜ").toUpperCase().trim();
        return target === "TÜMÜ" || normalizeShift(target) === activeShift;
      });
    }

    function handleAnnouncementImageSelect(ev) {
      const file = ev.target.files && ev.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function(e) {
        const img = new Image();
        img.onload = function() {
          const maxDim = 900;
          let w = img.width, h = img.height;
          if (w > maxDim || h > maxDim) {
            if (w > h) { h = Math.round((h * maxDim) / w); w = maxDim; }
            else { w = Math.round((w * maxDim) / h); h = maxDim; }
          }
          const canvas = document.createElement("canvas");
          canvas.width = w; canvas.height = h;
          canvas.getContext("2d").drawImage(img, 0, 0, w, h);
          selectedAnnouncementImageBase64 = canvas.toDataURL("image/jpeg", 0.75);
          document.getElementById("ann-image-preview").src = selectedAnnouncementImageBase64;
          document.getElementById("ann-image-preview-box").style.display = "block";
        };
        img.src = e.target.result;
      };
      reader.readAsDataURL(file);
    }
    function clearAnnouncementImage() {
      selectedAnnouncementImageBase64 = "";
      document.getElementById("ann-image-input").value = "";
      document.getElementById("ann-image-preview").src = "";
      document.getElementById("ann-image-preview-box").style.display = "none";
    }
    function startEditAnnouncement(id) {
      const item = (state.announcements || []).find(a => String(a.id) === String(id));
      if (!item) return;
      document.getElementById("edit-ann-id").value = item.id;
      document.getElementById("ann-shift-input").value = item.vardiya || "TÜMÜ";
      document.getElementById("ann-title-input").value = item.title || "";
      document.getElementById("ann-content-input").value = item.content || "";
      selectedAnnouncementImageBase64 = item.image || "";
      if (selectedAnnouncementImageBase64) {
        document.getElementById("ann-image-preview").src = selectedAnnouncementImageBase64;
        document.getElementById("ann-image-preview-box").style.display = "block";
      } else {
        document.getElementById("ann-image-preview").src = "";
        document.getElementById("ann-image-preview-box").style.display = "none";
      }
      document.getElementById("publish-ann-btn").innerHTML = `<i class="fa-solid fa-check"></i> Duyuruyu Güncelle`;
      document.getElementById("cancel-ann-edit-btn").style.display = "inline-flex";
      document.getElementById("ann-title-input").scrollIntoView({ behavior: "smooth", block: "center" });
    }
    function cancelAnnouncementEdit() {
      document.getElementById("edit-ann-id").value = "";
      document.getElementById("ann-shift-input").value = "TÜMÜ";
      document.getElementById("ann-title-input").value = "";
      document.getElementById("ann-content-input").value = "";
      clearAnnouncementImage();
      document.getElementById("publish-ann-btn").innerHTML = `<i class="fa-solid fa-paper-plane"></i> Duyuruyu Yayınla`;
      document.getElementById("cancel-ann-edit-btn").style.display = "none";
    }
    async function publishAnnouncement() {
      if (!isAdminAuthenticated) { alert("Yalnızca Admin duyuru yayınlayabilir."); return; }
      const editId = document.getElementById("edit-ann-id").value.trim();
      const vardiya = document.getElementById("ann-shift-input").value || "TÜMÜ";
      const title = document.getElementById("ann-title-input").value.trim();
      const content = document.getElementById("ann-content-input").value.trim();
      if (!title && !content && !selectedAnnouncementImageBase64) { alert("Lütfen duyuru başlığı, metni veya görsel ekleyiniz."); return; }
      const now = new Date();

      if (editId) {
        const existing = (state.announcements || []).find(a => String(a.id) === String(editId));
        const updatedItem = Object.assign({}, existing || {}, {
          id: editId,
          vardiya,
          title: title || "Vardiya Amiri Bilgilendirmesi",
          content,
          image: selectedAnnouncementImageBase64 || "",
          date: formatDateTR(now),
          time: formatTimeTR(now),
          timestamp: now.getTime()
        });
        requestProtectedAction("Duyuru Düzenleme Şifresi", async () => {
          if (hasBackend()) {
            const res = await apiPost({ action: "updateAnnouncement", announcement: updatedItem });
            if (res && res.ok) applyServerData(res);
          } else {
            const idx = state.announcements.findIndex(a => String(a.id) === String(editId));
            if (idx > -1) state.announcements[idx] = updatedItem;
            renderAnnouncementsFeed(); renderAdminAnnouncementsTable();
          }
          cancelAnnouncementEdit();
          showAdminSavedMsg();
        });
        return;
      }

      const item = { id: "ann_" + Date.now(), vardiya, title: title || "Vardiya Amiri Bilgilendirmesi", content, image: selectedAnnouncementImageBase64 || "", author: "Murat ORTAÇ • Vardiya Amiri", date: formatDateTR(now), time: formatTimeTR(now), timestamp: now.getTime() };
      if (hasBackend()) { const res = await apiPost({ action: "addAnnouncement", announcement: item }); if (res && res.ok) applyServerData(res); }
      else { state.announcements.unshift(item); }
      cancelAnnouncementEdit(); renderAnnouncementsFeed(); renderAdminAnnouncementsTable(); showTopAnnouncementBanner(item);
    }
    async function deleteAnnouncement(id) {
      requestProtectedAction("Duyuru Silme Şifresi", async () => {
        if (hasBackend()) { const res = await apiPost({ action: "deleteAnnouncement", id }); if (res && res.ok) applyServerData(res); }
        else { state.announcements = state.announcements.filter(a => String(a.id) !== String(id)); renderAnnouncementsFeed(); renderAdminAnnouncementsTable(); }
      });
    }
    function showTopAnnouncementBanner(ann) {
      const banner = document.getElementById("top-announcement-banner");
      const textEl = document.getElementById("banner-announcement-text");
      const countEl = document.getElementById("banner-countdown");
      const barEl = document.getElementById("banner-progress-bar");
      if (!banner || !ann) return;
      if (bannerCountdownInterval) clearInterval(bannerCountdownInterval);
      const vTag = ann.vardiya && ann.vardiya !== "TÜMÜ" ? `[${ann.vardiya} VARDİYA] ` : "";
      textEl.innerText = vTag + (ann.content ? `${ann.title}: ${ann.content}` : ann.title);
      let rem = 15; countEl.innerText = `${rem} sn`;
      barEl.style.transition = "none"; barEl.style.width = "100%"; banner.style.display = "flex";
      requestAnimationFrame(() => requestAnimationFrame(() => { barEl.style.transition = "width 15s linear"; barEl.style.width = "0%"; }));
      bannerCountdownInterval = setInterval(() => { rem -= 1; if (rem <= 0) hideTopAnnouncementBanner(); else countEl.innerText = `${rem} sn`; }, 1000);
    }
    function hideTopAnnouncementBanner() { if (bannerCountdownInterval) { clearInterval(bannerCountdownInterval); bannerCountdownInterval = null; } document.getElementById("top-announcement-banner").style.display = "none"; }
    function renderAnnouncementsFeed() {
      const feed = document.getElementById("announcements-feed");
      if (!feed) return;
      const list = getVisibleAnnouncements();
      if (!list.length) { feed.innerHTML = `<div class="announcement-card" style="text-align:center;color:#64748b;">Vardiyanıza ait yayınlanmış duyuru bulunmuyor.</div>`; return; }
      feed.innerHTML = list.map((item, idx) => {
        const vLbl = item.vardiya && item.vardiya !== "TÜMÜ" ? `${escapeHtml(item.vardiya)} VARDİYA` : "TÜM VARDİYALAR";
        return `
        <article class="announcement-card">
          <div class="announcement-meta">
            <div class="announcement-author"><div class="author-avatar"><i class="fa-solid fa-user-shield"></i></div><div><strong style="font-size:13px;">${escapeHtml(item.author || "Murat ORTAÇ • Vardiya Amiri")}</strong><small style="display:block;font-size:11.5px;color:#64748b;">${escapeHtml(normalizeDateInput(item.date || ""))} • ${escapeHtml(normalizeTimeInput(item.time || ""))}</small></div></div>
            <span class="announcement-badge">${vLbl} • ${idx === 0 ? "GÜNCEL" : "DUYURU"}</span>
          </div>
          <h3 class="announcement-title">${escapeHtml(item.title)}</h3>
          ${item.content ? `<div class="announcement-body">${escapeHtml(item.content)}</div>` : ""}
          ${item.image ? `<div class="announcement-image-wrap" onclick="openImageLightbox('${escapeHtml(item.image)}')"><img src="${escapeHtml(item.image)}" alt="Duyuru Görseli" /></div>` : ""}
        </article>
      `;
      }).join("");
    }
    function openImageLightbox(src) { document.getElementById("lightbox-img").src = src; document.getElementById("image-lightbox").style.display = "flex"; }
    function closeImageLightbox() { document.getElementById("image-lightbox").style.display = "none"; }

    /* ADMIN PANELİ */
    function loginAdmin() {
      const u = document.getElementById("admin-user").value.trim();
      const p = document.getElementById("admin-pass").value.trim();
      const err = document.getElementById("admin-login-error");
      if (u === (state.settings.adminTc || ADMIN_TC) && p === (state.settings.adminPass || ADMIN_PASS)) {
        isAdminAuthenticated = true;
        persistSessionUser({ tc: ADMIN_TC, name: "Murat ORTAÇ", shift: activeShift, role: "ADMIN", allowedTabs: ["ALL"] });
        err.style.display = "none";
        document.getElementById("admin-login-box").style.display = "none";
        document.getElementById("admin-dashboard").style.display = "flex";
        syncAllFromSheet(false); renderAdminPanel();
      } else { err.style.display = "block"; }
    }
    function logoutAdmin() {
      isAdminAuthenticated = false;
      document.getElementById("admin-user").value = ""; document.getElementById("admin-pass").value = "";
      document.getElementById("admin-dashboard").style.display = "none"; document.getElementById("admin-login-box").style.display = "block";
    }
    function renderAdminNewPersonnelTabs() {
      const box = document.getElementById("new-pers-tabs");
      if (!box) return;
      box.innerHTML = getPermissionTabChoices().map(t => `<label class="chk-item"><input type="checkbox" class="new-pers-tab-chk" value="${escapeHtml(t)}" checked /><span>${escapeHtml(t)}</span></label>`).join("");
    }
    function renderAdminPanel() {
      const locked = !!state.settings.lockEnabled;
      document.getElementById("btn-set-active").classList.toggle("selected", locked);
      document.getElementById("btn-set-passive").classList.toggle("selected", !locked);
      const stText = document.getElementById("lock-status-text");
      stText.innerText = locked ? "Mevcut Durum: AKTİF (Yalnızca Yetkili T.C. + Ortak Şifre)" : "Mevcut Durum: PASİF (Herkese Açık)";
      stText.style.color = locked ? "#15803d" : "#b91c1c";
      document.getElementById("site-password-setting").value = state.settings.sharedPassword || "12345";
      document.getElementById("action-pin-setting").value = state.settings.actionPin || "394393";
      renderAdminNewPersonnelTabs(); renderAdminCustomTabsTable(); renderAdminPersonnelTable(); renderAdminVehiclesTable(); renderAdminAnnouncementsTable(); renderLoginLogsTable();
    }
    function showAdminSavedMsg() { const m = document.getElementById("settings-saved-msg"); m.style.display = "block"; setTimeout(() => { m.style.display = "none"; }, 2800); }

    async function saveCustomTab(ev) {
      ev.preventDefault(); if (!isAdminAuthenticated) return;
      const editId = document.getElementById("edit-custom-tab-id").value.trim();
      const title = document.getElementById("custom-tab-title").value.trim();
      const url = document.getElementById("custom-tab-url").value.trim();
      const icon = document.getElementById("custom-tab-icon").value;
      const status = document.getElementById("custom-tab-status").value;
      if (!title || !url) return;
      if (editId) {
        requestProtectedAction("Sekme Düzenleme Şifresi", async () => {
          if (hasBackend()) { const res = await apiPost({ action: "updateCustomTab", id: editId, title, url, icon, status }); if (res && res.ok) applyServerData(res); }
          else { const ct = state.customTabs.find(c => String(c.id) === editId); if (ct) Object.assign(ct, { title, url, icon, status }); renderMenu(); renderHomeCards(); renderAdminCustomTabsTable(); }
          cancelCustomTabEdit(); showAdminSavedMsg();
        });
        return;
      }
      const newObj = { id: "tab_" + Date.now(), title, url, icon, status, createdAt: formatDateTR(new Date()) };
      if (hasBackend()) { const res = await apiPost({ action: "addCustomTab", ...newObj }); if (res && res.ok) applyServerData(res); }
      else { state.customTabs.push(newObj); renderMenu(); renderHomeCards(); renderAdminCustomTabsTable(); }
      cancelCustomTabEdit(); showAdminSavedMsg();
    }
    function startEditCustomTab(id) {
      const ct = (state.customTabs || []).find(c => String(c.id) === String(id)); if (!ct) return;
      document.getElementById("edit-custom-tab-id").value = ct.id;
      document.getElementById("custom-tab-title").value = ct.title;
      document.getElementById("custom-tab-url").value = ct.url;
      document.getElementById("custom-tab-icon").value = ct.icon || "fa-link";
      document.getElementById("custom-tab-status").value = ct.status || "AKTIF";
      document.getElementById("customTabSubmitBtn").innerHTML = `<i class="fa-solid fa-check"></i> Sekmeyi Güncelle`;
      document.getElementById("customTabCancelBtn").style.display = "inline-flex";
    }
    function cancelCustomTabEdit() {
      document.getElementById("edit-custom-tab-id").value = ""; document.getElementById("custom-tab-title").value = ""; document.getElementById("custom-tab-url").value = "";
      document.getElementById("custom-tab-icon").value = "fa-link"; document.getElementById("custom-tab-status").value = "AKTIF";
      document.getElementById("customTabSubmitBtn").innerHTML = `<i class="fa-solid fa-plus"></i> Sekme Ekle`;
      document.getElementById("customTabCancelBtn").style.display = "none";
    }
    function deleteCustomTab(id) {
      requestProtectedAction("Özel Sekme Silme Şifresi", async () => {
        if (hasBackend()) { const res = await apiPost({ action: "deleteCustomTab", id }); if (res && res.ok) applyServerData(res); }
        else { state.customTabs = state.customTabs.filter(c => String(c.id) !== String(id)); renderMenu(); renderHomeCards(); renderAdminCustomTabsTable(); }
        if (activeCustomTabObj && String(activeCustomTabObj.id) === String(id)) openTabByKey("ANA EKRAN");
      });
    }
    function renderAdminCustomTabsTable() {
      const tbody = document.getElementById("admin-custom-tabs-tbody"); if (!tbody) return;
      if (!state.customTabs || !state.customTabs.length) { tbody.innerHTML = `<tr><td colspan="6" style="text-align:center;color:#64748b;">Henüz özel sekme eklenmemiş.</td></tr>`; return; }
      tbody.innerHTML = state.customTabs.map((ct, idx) => {
        const isAktif = String(ct.status || "AKTIF").toUpperCase() === "AKTIF";
        return `<tr><td>${idx + 1}</td><td><strong>${escapeHtml(ct.title)}</strong></td><td style="max-width:260px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;">${escapeHtml(ct.url)}</td><td><span class="${isAktif ? "badge-aktif" : "badge-pasif"}">${escapeHtml(ct.status || "AKTIF")}</span></td><td>${escapeHtml(normalizeDateInput(ct.createdAt || "-"))}</td><td style="white-space:nowrap;"><button type="button" class="j-btn j-btn-blue j-btn-sm" onclick="startEditCustomTab('${escapeHtml(ct.id)}')">Düzenle</button> <button type="button" class="j-btn j-btn-red j-btn-sm" onclick="deleteCustomTab('${escapeHtml(ct.id)}')">Sil</button></td></tr>`;
      }).join("");
    }
    async function setPortalLockState(locked) {
      state.settings.lockEnabled = !!locked; state.settings.lockStatus = locked ? "AKTIF" : "PASIF";
      if (locked) sessionStorage.removeItem("portal_unlocked");
      renderMenu(); renderHomeCards(); renderAdminPanel();
      if (hasBackend()) { const res = await apiPost({ action: "setLock", lockEnabled: !!locked }); if (res && res.ok) applyServerData(res); }
      showAdminSavedMsg();
    }
    async function saveSitePassword() {
      const pass = document.getElementById("site-password-setting").value.trim(); if (!pass) { alert("Ortak şifre boş olamaz."); return; }
      state.settings.sharedPassword = pass;
      if (hasBackend()) { const res = await apiPost({ action: "setSharedPassword", password: pass }); if (res && res.ok) applyServerData(res); }
      showAdminSavedMsg();
    }
    async function saveActionPin() {
      const pin = document.getElementById("action-pin-setting").value.trim(); if (!pin) { alert("Silme / düzenleme / çıktı şifresi boş olamaz."); return; }
      state.settings.actionPin = pin;
      if (hasBackend()) { const res = await apiPost({ action: "setActionPin", actionPin: pin }); if (res && res.ok) applyServerData(res); }
      showAdminSavedMsg();
    }
    async function addNewPersonnel() {
      const tc = document.getElementById("new-pers-tc").value.replace(/\D/g, "").trim();
      const adSoyad = document.getElementById("new-pers-name").value.trim();
      const vardiya = normalizeShift(document.getElementById("new-pers-shift")?.value || activeShift);
      if (!adSoyad) { alert("Lütfen personel ADI SOYADI bilgisini giriniz."); return; }
      if (tc && tc.length !== 11) { alert("T.C. Kimlik No giriliyorsa 11 haneli olmalıdır."); return; }
      const allowedTabs = Array.from(document.querySelectorAll(".new-pers-tab-chk:checked")).map(c => c.value);
      const isHidden = document.getElementById("new-pers-hidden")?.value === "1";
      const ayakkabiNumarasi = document.getElementById("new-pers-ayakkabi")?.value.trim() || "";
      const ehliyet = document.getElementById("new-pers-ehliyet")?.value.trim() || "";
      const payload = {
        "TC KİMLİK NO": tc, "ADI SOYADI": adSoyad, "VARDİYA": vardiya, "TELEFONU": document.getElementById("new-pers-tel").value.trim(),
        "KAN GRUBU": document.getElementById("new-pers-kan").value.trim(), "ADRESİ": document.getElementById("new-pers-adres").value.trim(),
        "YAKINI AD SOYAD": document.getElementById("new-pers-yakini-ad").value.trim(), "YAKINI TELEFON": document.getElementById("new-pers-yakini-tel").value.trim(),
        "NOMEX BEDEN ÖLÇÜSÜ": document.getElementById("new-pers-nomex").value.trim(), "NOMEX BOT NUMARASI": document.getElementById("new-pers-bot").value.trim(),
        "AYAKKABI NUMARASI": ayakkabiNumarasi, "EHLİYET": ehliyet,
        "PANTOLON BEDENİ": document.getElementById("new-pers-pantolon").value.trim(), "MONT BEDENİ": document.getElementById("new-pers-mont").value.trim(),
        "TİŞÖRT BEDENİ": document.getElementById("new-pers-tisort").value.trim(), "İLK YARDIMCI KART GEÇERLLİLİK TARİHİ": document.getElementById("new-pers-ilkyardim").value.trim(),
        "GÖREVİ": document.getElementById("new-pers-role").value.trim() || "İtfaiye Personeli", "EN SON MEZUN OLDUĞU OKUL": document.getElementById("new-pers-okul").value.trim(),
        "AÇIKLAMA": document.getElementById("new-pers-aciklama").value.trim(), durum: document.getElementById("new-pers-status").value, gizli: isHidden, allowedTabs
      };
      if (hasBackend()) { const res = await apiPost(Object.assign({ action: "addPersonnel" }, payload)); if (res && res.ok) applyServerData(res); }
      else { state.personnel.push({ _rowIndex: state.personnel.length + 2, tc, adSoyad, vardiya, telefonu: payload["TELEFONU"], kanGrubu: payload["KAN GRUBU"], adresi: payload["ADRESİ"], yakiniAdSoyad: payload["YAKINI AD SOYAD"], yakiniTelefon: payload["YAKINI TELEFON"], nomexBeden: payload["NOMEX BEDEN ÖLÇÜSÜ"], nomexBot: payload["NOMEX BOT NUMARASI"], ayakkabiNumarasi, ehliyet, pantolonBedeni: payload["PANTOLON BEDENİ"], montBedeni: payload["MONT BEDENİ"], tisortBedeni: payload["TİŞÖRT BEDENİ"], ilkYardimTarihi: payload["İLK YARDIMCI KART GEÇERLLİLİK TARİHİ"], gorevi: payload["GÖREVİ"], mezunOkul: payload["EN SON MEZUN OLDUĞU OKUL"], aciklama: payload["AÇIKLAMA"], durum: payload.durum, gizli: isHidden, allowedTabs: allowedTabs.length ? allowedTabs : ["ALL"], eklenmeTarihi: formatDateTR(new Date()) }); renderAdminPersonnelTable(); }
      ["new-pers-tc", "new-pers-name", "new-pers-tel", "new-pers-kan", "new-pers-adres", "new-pers-yakini-ad", "new-pers-yakini-tel", "new-pers-nomex", "new-pers-bot", "new-pers-ayakkabi", "new-pers-ehliyet", "new-pers-pantolon", "new-pers-mont", "new-pers-tisort", "new-pers-ilkyardim", "new-pers-role", "new-pers-okul", "new-pers-aciklama"].forEach(id => { const el = document.getElementById(id); if (el) el.value = ""; });
      const hEl = document.getElementById("new-pers-hidden"); if (hEl) hEl.value = "0";
      if (activeModuleKey) renderModuleWorkspace(activeModuleKey); showAdminSavedMsg();
    }
    function openEditPersonModal(rowIndex) {
      const p = (state.personnel || []).find(item => Number(item._rowIndex) === Number(rowIndex)); if (!p) return;
      document.getElementById("editPersRowIndex").value = rowIndex;
      const mapVals = {
        "TC KİMLİK NO": p.tc || "", "ADI SOYADI": p.adSoyad || "", "VARDİYA": normalizeShift(p.vardiya || p["VARDİYA"] || "A"), "TELEFONU": p.telefonu || "", "KAN GRUBU": p.kanGrubu || "", "ADRESİ": p.adresi || "",
        "YAKINI AD SOYAD": p.yakiniAdSoyad || "", "YAKINI TELEFON": p.yakiniTelefon || "", "NOMEX BEDEN ÖLÇÜSÜ": p.nomexBeden || "", "NOMEX BOT NUMARASI": p.nomexBot || "",
        "AYAKKABI NUMARASI": p.ayakkabiNumarasi || p["AYAKKABI NUMARASI"] || "", "EHLİYET": p.ehliyet || p["EHLİYET"] || "",
        "PANTOLON BEDENİ": p.pantolonBedeni || "", "MONT BEDENİ": p.montBedeni || "", "TİŞÖRT BEDENİ": p.tisortBedeni || "",
        "İLK YARDIMCI KART GEÇERLLİLİK TARİHİ": p.ilkYardimTarihi || "", "GÖREVİ": p.gorevi || "", "EN SON MEZUN OLDUĞU OKUL": p.mezunOkul || "", "AÇIKLAMA": p.aciklama || ""
      };
      document.getElementById("editPersFieldsGrid").innerHTML = PERSONNEL_PROFILE_COLUMNS.map(col => `<div class="${(col === "ADRESİ" || col === "AÇIKLAMA") ? "java-field span-2" : "java-field"}"><label class="java-label" for="ep_${col.replace(/[^a-zA-Z0-9]/g, "_")}">${escapeHtml(col)}</label><input type="text" id="ep_${col.replace(/[^a-zA-Z0-9]/g, "_")}" class="java-input" value="${escapeHtml(mapVals[col])}" /></div>`).join("");
      document.getElementById("editPersonModal").style.display = "flex";
    }
    function closeEditPersonModal() { document.getElementById("editPersonModal").style.display = "none"; }
    async function saveEditedPersonnel() {
      const rowIndex = Number(document.getElementById("editPersRowIndex").value);
      const p = (state.personnel || []).find(item => Number(item._rowIndex) === rowIndex); if (!p) return;
      const updatedPayload = {};
      PERSONNEL_PROFILE_COLUMNS.forEach(col => { updatedPayload[col] = document.getElementById("ep_" + col.replace(/[^a-zA-Z0-9]/g, "_")).value.trim(); });
      updatedPayload["VARDİYA"] = normalizeShift(updatedPayload["VARDİYA"]);
      requestProtectedAction("Personel Özlük Düzenleme Şifresi", async () => {
        if (hasBackend()) { const res = await apiPost(Object.assign({ action: "updatePersonnel", rowIndex, durum: p.durum || "AKTIF", gizli: !!p.gizli, allowedTabs: p.allowedTabs || ["ALL"] }, updatedPayload)); if (res && res.ok) applyServerData(res); }
        else { Object.assign(p, { tc: updatedPayload["TC KİMLİK NO"], adSoyad: updatedPayload["ADI SOYADI"], vardiya: updatedPayload["VARDİYA"], telefonu: updatedPayload["TELEFONU"], kanGrubu: updatedPayload["KAN GRUBU"], adresi: updatedPayload["ADRESİ"], yakiniAdSoyad: updatedPayload["YAKINI AD SOYAD"], yakiniTelefon: updatedPayload["YAKINI TELEFON"], nomexBeden: updatedPayload["NOMEX BEDEN ÖLÇÜSÜ"], nomexBot: updatedPayload["NOMEX BOT NUMARASI"], ayakkabiNumarasi: updatedPayload["AYAKKABI NUMARASI"], ehliyet: updatedPayload["EHLİYET"], pantolonBedeni: updatedPayload["PANTOLON BEDENİ"], montBedeni: updatedPayload["MONT BEDENİ"], tisortBedeni: updatedPayload["TİŞÖRT BEDENİ"], ilkYardimTarihi: updatedPayload["İLK YARDIMCI KART GEÇERLLİLİK TARİHİ"], gorevi: updatedPayload["GÖREVİ"], mezunOkul: updatedPayload["EN SON MEZUN OLDUĞU OKUL"], aciklama: updatedPayload["AÇIKLAMA"] }); renderAdminPersonnelTable(); }
        closeEditPersonModal(); showAdminSavedMsg();
      });
    }
    function openPermModal(rowIndex) {
      const person = state.personnel.find(p => Number(p._rowIndex) === Number(rowIndex)); if (!person) return;
      document.getElementById("permModalRowIndex").value = rowIndex;
      document.getElementById("permModalPersonName").innerText = `${person.adSoyad} (${normalizeShift(person.vardiya)} Vardiya • ${person.gorevi || "Personel"})`;
      const rawAllowed = Array.isArray(person.allowedTabs) ? person.allowedTabs : ["ALL"];
      const hasAll = rawAllowed.includes("ALL") || rawAllowed.length === 0;
      document.getElementById("permModalTabsContainer").innerHTML = getPermissionTabChoices().map(t => `<label class="chk-item"><input type="checkbox" class="edit-pers-tab-chk" value="${escapeHtml(t)}" ${(hasAll || rawAllowed.includes(t)) ? "checked" : ""} /><span>${escapeHtml(t)}</span></label>`).join("");
      document.getElementById("permModal").style.display = "flex";
    }
    function closePermModal() { document.getElementById("permModal").style.display = "none"; }
    async function savePersonnelPermissions() {
      const rowIndex = Number(document.getElementById("permModalRowIndex").value);
      const allowedTabs = Array.from(document.querySelectorAll(".edit-pers-tab-chk:checked")).map(c => c.value);
      const person = state.personnel.find(p => Number(p._rowIndex) === Number(rowIndex)); if (!person) return;
      person.allowedTabs = allowedTabs;
      if (hasBackend()) { const res = await apiPost({ action: "updatePersonnel", rowIndex, adSoyad: person.adSoyad, tc: person.tc, vardiya: normalizeShift(person.vardiya), gorevi: person.gorevi, durum: person.durum, gizli: !!person.gizli, allowedTabs }); if (res && res.ok) applyServerData(res); }
      else { renderAdminPersonnelTable(); }
      if (currentSessionUser.tc && currentSessionUser.tc === person.tc) { currentSessionUser.allowedTabs = allowedTabs; renderMenu(); renderHomeCards(); }
      closePermModal(); showAdminSavedMsg();
    }
    async function setPersonnelHiddenState(rowIndex, targetHidden) {
      const p = state.personnel.find(item => Number(item._rowIndex) === Number(rowIndex)); if (!p) return;
      const nextHidden = !!targetHidden;
      p.gizli = nextHidden;
      if (String(p.durum || "").toUpperCase() === "GİZLİ" && !nextHidden) p.durum = "AKTIF";
      if (hasBackend()) {
        try {
          const res = await apiPost({
            action: "updatePersonnel",
            rowIndex: Number(rowIndex),
            "TC KİMLİK NO": p.tc || "",
            "ADI SOYADI": p.adSoyad || "",
            "VARDİYA": normalizeShift(p.vardiya),
            "TELEFONU": p.telefonu || "",
            "KAN GRUBU": p.kanGrubu || "",
            "ADRESİ": p.adresi || "",
            "YAKINI AD SOYAD": p.yakiniAdSoyad || "",
            "YAKINI TELEFON": p.yakiniTelefon || "",
            "NOMEX BEDEN ÖLÇÜSÜ": p.nomexBeden || "",
            "NOMEX BOT NUMARASI": p.nomexBot || "",
            "AYAKKABI NUMARASI": p.ayakkabiNumarasi || "",
            "EHLİYET": p.ehliyet || "",
            "PANTOLON BEDENİ": p.pantolonBedeni || "",
            "MONT BEDENİ": p.montBedeni || "",
            "TİŞÖRT BEDENİ": p.tisortBedeni || "",
            "İLK YARDIMCI KART GEÇERLLİLİK TARİHİ": p.ilkYardimTarihi || "",
            "GÖREVİ": p.gorevi || "",
            "EN SON MEZUN OLDUĞU OKUL": p.mezunOkul || "",
            "AÇIKLAMA": p.aciklama || "",
            durum: p.durum || "AKTIF",
            gizli: nextHidden,
            allowedTabs: p.allowedTabs || ["ALL"]
          });
          if (res && res.ok) applyServerData(res);
        } catch (e) {}
      }
      renderAdminPersonnelTable();
      if (activeModuleKey) renderModuleWorkspace(activeModuleKey);
      showAdminSavedMsg();
    }
    async function togglePersonnelStatus(rowIndex) {
      if (hasBackend()) { const res = await apiPost({ action: "togglePersonnelStatus", rowIndex: Number(rowIndex) }); if (res && res.ok) applyServerData(res); }
      else { const p = state.personnel.find(item => Number(item._rowIndex) === Number(rowIndex)); if (p) p.durum = p.durum === "AKTIF" ? "PASIF" : "AKTIF"; renderAdminPersonnelTable(); }
      if (activeModuleKey) renderModuleWorkspace(activeModuleKey);
    }
    async function deletePersonnelRow(rowIndex) {
      requestProtectedAction("Personel Silme Şifresi", async () => {
        if (hasBackend()) { const res = await apiPost({ action: "deletePersonnel", rowIndex: Number(rowIndex) }); if (res && res.ok) applyServerData(res); }
        else { state.personnel = state.personnel.filter(item => Number(item._rowIndex) !== Number(rowIndex)); renderAdminPersonnelTable(); }
        if (activeModuleKey) renderModuleWorkspace(activeModuleKey);
      });
    }
    function renderAdminPersonnelTable() {
      const tbody = document.getElementById("admin-personnel-tbody"); if (!tbody) return;
      if (!state.personnel || !state.personnel.length) { tbody.innerHTML = `<tr><td colspan="12" style="text-align:center;color:#64748b;">Kayıtlı personel yok.</td></tr>`; return; }
      tbody.innerHTML = state.personnel.map((p, idx) => {
        const isAktif = (p.durum || "AKTIF") === "AKTIF";
        const hidden = isPersonHidden(p);
        const shoeLicense = `${p.ayakkabiNumarasi || p["AYAKKABI NUMARASI"] || "-"} / ${p.ehliyet || p["EHLİYET"] || "-"}`;
        return `<tr><td>${idx + 1}</td><td><strong>${escapeHtml(normalizeShift(p.vardiya || "A"))}</strong></td><td>${escapeHtml(p.tc || "-")}</td><td><strong>${escapeHtml(p.adSoyad)}</strong></td><td>${escapeHtml(p.gorevi || "-")}</td><td>${escapeHtml(p.telefonu || "-")}</td><td>${escapeHtml(p.kanGrubu || "-")}</td><td>${escapeHtml(shoeLicense)}</td><td>${escapeHtml((p.nomexBeden || "-") + " / " + (p.nomexBot || "-"))}</td><td>${escapeHtml(normalizeDateInput(p.ilkYardimTarihi || "-"))}</td><td><span class="${isAktif ? "badge-aktif" : "badge-pasif"}">${escapeHtml(p.durum || "AKTIF")}</span>${hidden ? `<span class="badge-gizli">GİZLİ</span>` : ""}</td><td style="white-space:nowrap;"><button type="button" class="j-btn j-btn-amber j-btn-sm" onclick="openEditPersonModal(${p._rowIndex})">Özlük</button> <button type="button" class="j-btn j-btn-blue j-btn-sm" onclick="openPermModal(${p._rowIndex})">Sekmeler</button> <button type="button" class="j-btn j-btn-dark j-btn-sm" onclick="setPersonnelHiddenState(${p._rowIndex}, true)" ${hidden ? "disabled" : ""}>Gizle</button> <button type="button" class="j-btn j-btn-green j-btn-sm" onclick="setPersonnelHiddenState(${p._rowIndex}, false)" ${!hidden ? "disabled" : ""}>Göster</button> <button type="button" class="j-btn j-btn-light j-btn-sm" onclick="togglePersonnelStatus(${p._rowIndex})">${isAktif ? "Pasif" : "Aktif"}</button> <button type="button" class="j-btn j-btn-red j-btn-sm" onclick="deletePersonnelRow(${p._rowIndex})">Sil</button></td></tr>`;
      }).join("");
    }
    async function addNewVehicle() {
      const plaka = document.getElementById("new-vehicle-plate").value.trim().toUpperCase();
      const modelBirim = document.getElementById("new-vehicle-model").value.trim() || "İtfaiye Aracı";
      if (!plaka) { alert("Lütfen araç plakası giriniz."); return; }
      if (state.vehicles.some(v => v.plaka.toUpperCase() === plaka)) { alert("Bu araç plakası zaten listede mevcut!"); return; }
      if (hasBackend()) { const res = await apiPost({ action: "addVehicle", plaka, modelBirim, durum: "AKTIF" }); if (res && res.ok) applyServerData(res); }
      else { state.vehicles.push({ _rowIndex: state.vehicles.length + 2, plaka, modelBirim, durum: "AKTIF", eklenmeTarihi: formatDateTR(new Date()) }); renderAdminVehiclesTable(); }
      document.getElementById("new-vehicle-plate").value = ""; document.getElementById("new-vehicle-model").value = "";
      if (activeModuleKey) renderModuleWorkspace(activeModuleKey); showAdminSavedMsg();
    }
    async function toggleVehicleStatus(rowIndex) {
      if (hasBackend()) { const res = await apiPost({ action: "toggleVehicleStatus", rowIndex: Number(rowIndex) }); if (res && res.ok) applyServerData(res); }
      else { const v = state.vehicles.find(item => Number(item._rowIndex) === Number(rowIndex)); if (v) v.durum = v.durum === "AKTIF" ? "PASIF" : "AKTIF"; renderAdminVehiclesTable(); }
      if (activeModuleKey) renderModuleWorkspace(activeModuleKey);
    }
    async function deleteVehicleRow(rowIndex) {
      requestProtectedAction("Araç Silme Şifresi", async () => {
        if (hasBackend()) { const res = await apiPost({ action: "deleteVehicle", rowIndex: Number(rowIndex) }); if (res && res.ok) applyServerData(res); }
        else { state.vehicles = state.vehicles.filter(item => Number(item._rowIndex) !== Number(rowIndex)); renderAdminVehiclesTable(); }
        if (activeModuleKey) renderModuleWorkspace(activeModuleKey);
      });
    }
    function renderAdminVehiclesTable() {
      const tbody = document.getElementById("admin-vehicles-tbody"); if (!tbody) return;
      if (!state.vehicles || !state.vehicles.length) { tbody.innerHTML = `<tr><td colspan="6" style="text-align:center;color:#64748b;">Kayıtlı araç bulunmuyor.</td></tr>`; return; }
      tbody.innerHTML = state.vehicles.map((v, idx) => {
        const isAktif = (v.durum || "AKTIF") === "AKTIF";
        return `<tr><td>${idx + 1}</td><td><strong>${escapeHtml(v.plaka)}</strong></td><td>${escapeHtml(v.modelBirim || "-")}</td><td><span class="${isAktif ? "badge-aktif" : "badge-pasif"}">${escapeHtml(v.durum || "AKTIF")}</span></td><td>${escapeHtml(normalizeDateInput(v.eklenmeTarihi || "-"))}</td><td style="white-space:nowrap;"><button type="button" class="j-btn j-btn-light j-btn-sm" onclick="toggleVehicleStatus(${v._rowIndex})">${isAktif ? "Pasif" : "Aktif"}</button> <button type="button" class="j-btn j-btn-red j-btn-sm" onclick="deleteVehicleRow(${v._rowIndex})">Sil</button></td></tr>`;
      }).join("");
    }
    function renderAdminAnnouncementsTable() {
      const tbody = document.getElementById("admin-announcements-tbody"); if (!tbody) return;
      if (!state.announcements || !state.announcements.length) { tbody.innerHTML = `<tr><td colspan="7" style="text-align:center;color:#64748b;">Henüz duyuru bulunmuyor.</td></tr>`; return; }
      tbody.innerHTML = state.announcements.map((a, idx) => `<tr><td>${idx + 1}</td><td><strong>${escapeHtml(a.vardiya || "TÜMÜ")}</strong></td><td><strong>${escapeHtml(a.title)}</strong></td><td>${escapeHtml((a.content || "").slice(0, 45))}</td><td>${a.image ? `<span class="badge-aktif">Var</span>` : "Yok"}</td><td>${escapeHtml(normalizeDateInput(a.date || ""))} ${escapeHtml(normalizeTimeInput(a.time || ""))}</td><td style="white-space:nowrap;"><button type="button" class="j-btn j-btn-blue j-btn-sm" onclick="startEditAnnouncement('${escapeHtml(a.id)}')">Düzenle</button> <button type="button" class="j-btn j-btn-red j-btn-sm" onclick="deleteAnnouncement('${escapeHtml(a.id)}')">Sil</button></td></tr>`).join("");
    }
    function renderLoginLogsTable() {
      const tbody = document.getElementById("login-logs-tbody"); if (!tbody) return;
      if (!state.logs || !state.logs.length) { tbody.innerHTML = `<tr><td colspan="8" style="text-align:center;color:#64748b;">Giriş kaydı bulunmuyor.</td></tr>`; return; }
      tbody.innerHTML = state.logs.map((l, idx) => `<tr><td>${idx + 1}</td><td><strong>${escapeHtml(normalizeShift(l.vardiya || l.shift || "A"))}</strong></td><td><strong>${escapeHtml(l.tc)}</strong></td><td>${escapeHtml(l.name || "-")}</td><td>${escapeHtml(normalizeDateInput(l.date || ""))}</td><td><strong>${escapeHtml(normalizeTimeInput(l.time || ""))}</strong></td><td>${escapeHtml(l.result || "")}</td><td>${escapeHtml(l.device || "")}</td></tr>`).join("");
    }
    async function clearLoginLogs() {
      requestProtectedAction("Giriş Kayıtlarını Temizleme Şifresi", async () => {
        if (hasBackend()) { const res = await apiPost({ action: "clearLogs" }); if (res && res.ok) applyServerData(res); }
        else { state.logs = []; renderLoginLogsTable(); }
      });
    }

    /* MODÜL YAPILANDIRMALARI (A / B / C / D VARDİYA İZOLASYONLU) */
    const MODULE_CONFIGS = {
      Firmalar: {
        title: "FİRMA KAYIT FORMU & LİSTESİ", prefix: "FRM", filterCol: "KAYIT EDEN PERSONEL", filterLabel: "Tüm Personeller",
        columns: ["SIRA NO", "VARDİYA", "KAYIT TARİHİ", "SAAT", "FİRMA ADI", "KONUM", "ADRES", "TELEFON", "MAİL", "KAYIT EDEN PERSONEL"],
        fields: [
          { id: "SIRA NO", label: "SIRA NO (OTOMATİK)", type: "readonly" },
          { id: "VARDİYA", label: "VARDİYA", type: "select", options: ["A", "B", "C", "D"], defaultShift: true, required: true },
          { id: "KAYIT TARİHİ", label: "KAYIT TARİHİ (GG.AA.YYYY)", type: "date" },
          { id: "SAAT", label: "SAAT (SS:DD)", type: "time" },
          { id: "FİRMA ADI", label: "FİRMA ADI", type: "text", required: true },
          { id: "KONUM", label: "KONUM (ENLEM, BOYLAM)", type: "location", placeholder: "Örn: 37.0715, 35.4210" },
          { id: "ADRES", label: "ADRES", type: "text", required: true, span2: true },
          { id: "TELEFON", label: "TELEFON", type: "text" },
          { id: "MAİL", label: "MAİL", type: "text" },
          { id: "KAYIT EDEN PERSONEL", label: "KAYIT EDEN PERSONEL", type: "select", source: "personnel", required: true, span2: true }
        ]
      },
      Gunluk_Log: {
        title: "GÜNLÜK LOG KAYIT FORMU & LİSTESİ", prefix: "LOG", filterCol: "OLAY TÜRÜ", filterLabel: "Tüm Olay Türleri",
        columns: ["SIRA NO", "VARDİYA", "TARİH", "SAAT", "OLAY TÜRÜ", "OLAY YERİ", "OLAY YERİ ADRESİ", "ÇIKIŞ SAATİ", "DÖNÜŞ SAATİ", "GÖREVLİ PERSONELLER", "KAYIT EDEN PERSONEL", "AÇIKLAMA", "RAPOR"],
        fields: [
          { id: "SIRA NO", label: "SIRA NO (OTOMATİK)", type: "readonly" },
          { id: "VARDİYA", label: "VARDİYA", type: "select", options: ["A", "B", "C", "D"], defaultShift: true, required: true },
          { id: "TARİH", label: "TARİH (GG.AA.YYYY)", type: "date" },
          { id: "SAAT", label: "KAYIT SAATİ (SS:DD)", type: "time" },
          { id: "OLAY TÜRÜ", label: "OLAY TÜRÜ", type: "select", options: ["YANGIN", "TATBİKAT", "TRAFİK KAZASI", "HAYVAN KURTARMA", "ŞAHIS KURTARMA", "ASILSIZ İHBAR", "BİRİM DIŞI DESTEK", "DİĞER"], required: true },
          { id: "OLAY YERİ", label: "OLAY YERİ (KAYITLI FİRMA OTOMATİK)", type: "text", required: true, datalist: "companies", onInputFn: "handleGunlukLogPlaceInput()", placeholder: "Firma adı yazın veya seçin..." },
          { id: "OLAY YERİ ADRESİ", label: "OLAY YERİ ADRESİ", type: "text", required: true, span2: true },
          { id: "ÇIKIŞ SAATİ", label: "ÇIKIŞ SAATİ (SS:DD)", type: "time", required: true },
          { id: "DÖNÜŞ SAATİ", label: "DÖNÜŞ SAATİ (SS:DD)", type: "time" },
          { id: "GÖREVLİ PERSONELLER", label: "GÖREVLİ PERSONELLER", type: "checkboxes", source: "personnel", span2: true },
          { id: "KAYIT EDEN PERSONEL", label: "KAYIT EDEN PERSONEL", type: "select", source: "personnel", required: true, span2: true },
          { id: "AÇIKLAMA", label: "AÇIKLAMA", type: "textarea", span2: true },
          { id: "RAPOR", label: "RAPOR", type: "textarea", span2: true }
        ]
      },
      Hidrant: {
        title: "HİDRANT KONTROL FORMU & LİSTESİ", prefix: "HDR", filterCol: "BÖLGE", filterLabel: "Tüm Bölgeler",
        columns: ["SIRA NO", "VARDİYA", "TARİH", "SAAT", "BÖLGE", "TÜR", "DURUM", "BASINC", "MARKA", "KONUM", "ADRES", "PERSONEL", "AÇIKLAMA"],
        fields: [
          { id: "SIRA NO", label: "SIRA NO (OTOMATİK)", type: "readonly" },
          { id: "VARDİYA", label: "VARDİYA", type: "select", options: ["A", "B", "C", "D"], defaultShift: true, required: true },
          { id: "BÖLGE", label: "BÖLGE", type: "select", options: ["1.BÖLGE", "2.BÖLGE", "3.BÖLGE", "4.BÖLGE", "5.BÖLGE"], required: true },
          { id: "TÜR", label: "TÜR", type: "select", options: ["Hidrant", "Acil Dolum İstasyonu"], required: true },
          { id: "DURUM", label: "DURUM", type: "select", options: ["Faal", "Gayrifaal", "Peyzaj", "Bakım gerekli", "Kontrol edilemedi", "Kırık"], required: true },
          { id: "BASINC", label: "BASINÇ", type: "select", options: ["7 bar", "6 bar", "5 bar", "4 bar", "Basınç yeterli", "Basınç düşük", "Su yok", "Ölçüm yapılamadı"], required: true },
          { id: "MARKA", label: "MARKA", type: "select", options: ["ULAŞ", "EPAŞ"], required: true },
          { id: "KONUM", label: "KONUM (ENLEM, BOYLAM)", type: "location", placeholder: "Örn: 37.0715, 35.4210" },
          { id: "ADRES", label: "ADRES", type: "text", required: true, span2: true },
          { id: "PERSONEL", label: "KONTROL EDEN PERSONEL", type: "checkboxes", source: "personnel", span2: true },
          { id: "TARİH", label: "TARİH (GG.AA.YYYY)", type: "date" },
          { id: "SAAT", label: "SAAT (SS:DD)", type: "time" },
          { id: "AÇIKLAMA", label: "AÇIKLAMA", type: "textarea", span2: true }
        ]
      },
      YSC: {
        title: "YSC TÜP KONTROL FORMU & LİSTESİ", prefix: "YSC", filterCol: "BİRİM", filterLabel: "Tüm Birimler",
        columns: ["SIRA NO", "VARDİYA", "BİRİM", "BİRİM İÇİ KONUMU", "TÜR", "KG", "DURUM", "SON KONTROL TARİHİ", "TARİH", "SAAT", "PERSONEL", "AÇIKLAMA"],
        fields: [
          { id: "SIRA NO", label: "SIRA NO (OTOMATİK)", type: "readonly" },
          { id: "VARDİYA", label: "VARDİYA", type: "select", options: ["A", "B", "C", "D"], defaultShift: true, required: true },
          { id: "BİRİM", label: "BİRİM", type: "select", options: ["GENEL DEPO", "İDARİ BİNA", "İTFAİYE ARAÇLARI", "TİCARET MERKEZİ", "CAMİLER", "KAMU KAMPÜSÜ", "BETON SANTRALİ", "TEMİZ SU", "DOĞALGAZ", "ATIK SU", "ADM", "DM", "YADM"], required: true },
          { id: "BİRİM İÇİ KONUMU", label: "BİRİM İÇİ KONUMU", type: "text", required: true },
          { id: "TÜR", label: "TÜR", type: "select", options: ["KKT", "CO2", "KÖPÜK"], required: true },
          { id: "KG", label: "KG", type: "select", options: ["1", "2", "4", "5", "6", "9", "10", "12", "25", "30", "50"], required: true },
          { id: "DURUM", label: "DURUM", type: "select", options: ["SAĞLAM", "ARIZALI", "BAKIM GEREKLİ"], required: true },
          { id: "SON KONTROL TARİHİ", label: "SON KONTROL TARİHİ", type: "date", required: true },
          { id: "PERSONEL", label: "KONTROL EDEN PERSONEL", type: "checkboxes", source: "personnel", span2: true },
          { id: "TARİH", label: "KAYIT TARİHİ", type: "date" },
          { id: "SAAT", label: "KAYIT SAATİ", type: "time" },
          { id: "AÇIKLAMA", label: "AÇIKLAMA", type: "textarea", span2: true }
        ]
      },
      Egitimler: {
        title: "PERSONEL EĞİTİM FORMU & LİSTESİ", prefix: "EGT", filterCol: "EĞİTMEN", filterLabel: "Tüm Eğitmenler",
        columns: ["SIRA NO", "VARDİYA", "EĞİTİM TARİHİ", "EĞİTİM SAATİ", "EĞİTİM ADI", "SÜRESİ", "DURUM", "EĞİTMEN", "EĞİTİM ALAN PERSONELLER", "EĞİTİM ALMAYAN PERSONELLER", "AÇIKLAMA"],
        fields: [
          { id: "SIRA NO", label: "SIRA NO (OTOMATİK)", type: "readonly" },
          { id: "VARDİYA", label: "VARDİYA", type: "select", options: ["A", "B", "C", "D"], defaultShift: true, required: true },
          { id: "DURUM", label: "DURUM", type: "select", options: ["TAMAMLANDI", "BEKLEMEDE", "ERTELENDİ", "İTFAİYE KONU"], required: true },
          { id: "EĞİTİM TARİHİ", label: "EĞİTİM TARİHİ", type: "date", required: true },
          { id: "EĞİTİM SAATİ", label: "EĞİTİM SAATİ (SS:DD)", type: "time", required: true },
          { id: "EĞİTİM ADI", label: "EĞİTİM ADI", type: "text", required: true },
          { id: "SÜRESİ", label: "SÜRESİ", type: "text", required: true },
          { id: "EĞİTMEN", label: "EĞİTMEN", type: "select", source: "personnel", required: true, span2: true },
          { id: "EĞİTİM ALAN PERSONELLER", label: "EĞİTİM ALAN PERSONELLER", type: "checkboxes", source: "personnel", span2: true },
          { id: "EĞİTİM ALMAYAN PERSONELLER", label: "EĞİTİM ALMAYAN PERSONELLER", type: "checkboxes", source: "personnel", span2: true },
          { id: "AÇIKLAMA", label: "AÇIKLAMA", type: "textarea", span2: true }
        ]
      },
      Sunumlar: {
        title: "SUNUMLAR FORMU & LİSTESİ", prefix: "SNM", filterCol: "EKLEYEN PERSONEL", filterLabel: "Tüm Personeller",
        columns: ["SIRA NO", "VARDİYA", "YAYINLANMA TARİHİ", "SAAT", "BAŞLIK", "SUNUM LİNKİ", "EKLEYEN PERSONEL"],
        fields: [
          { id: "SIRA NO", label: "SIRA NO (OTOMATİK)", type: "readonly" },
          { id: "VARDİYA", label: "VARDİYA", type: "select", options: ["A", "B", "C", "D"], defaultShift: true, required: true },
          { id: "YAYINLANMA TARİHİ", label: "YAYINLANMA TARİHİ", type: "date", required: true },
          { id: "SAAT", label: "SAAT (SS:DD)", type: "time" },
          { id: "BAŞLIK", label: "SUNUM BAŞLIĞI", type: "text", required: true },
          { id: "SUNUM LİNKİ", label: "SUNUM LİNKİ (HTTPS://...)", type: "text", required: true },
          { id: "EKLEYEN PERSONEL", label: "EKLEYEN PERSONEL", type: "select", source: "personnel", required: true, span2: true }
        ]
      },
      Ekipmanlar: {
        title: "ARAÇ EKİPMAN & DEĞİŞİM FORMU", prefix: "EKP", filterCol: "ARAÇ PLAKASI", filterLabel: "Tüm Araç Plakaları",
        columns: ["VARDİYA", "TARİH", "SAAT", "ARAÇ PLAKASI", "DOLAP", "MALZEME ADI", "ADET", "DURUM", "EKLEYEN PERSONEL", "DEĞİŞİM PLAKASI", "DEĞİŞİM TARİHİ", "DEĞİŞEN PERSONEL", "AÇIKLAMA"],
        fields: [
          { id: "VARDİYA", label: "VARDİYA", type: "select", options: ["A", "B", "C", "D"], defaultShift: true, required: true },
          { id: "TARİH", label: "TARİH", type: "date", required: true },
          { id: "SAAT", label: "SAAT (SS:DD)", type: "time" },
          { id: "ARAÇ PLAKASI", label: "ARAÇ PLAKASI", type: "select", source: "vehicles", required: true },
          { id: "DOLAP", label: "DOLAP", type: "select", options: ["KUPA İÇİ", "SOL ÖN", "SOL ORTA", "SOL ALT", "SOL ARKA", "POMPA", "SAĞ ARKA", "SAĞ ALT", "SAĞ ORTA", "SAĞ ÖN", "ARAÇ ÜSTÜ"], required: true },
          { id: "MALZEME ADI", label: "MALZEME ADI", type: "text", required: true },
          { id: "ADET", label: "ADET", type: "number", required: true },
          { id: "DURUM", label: "DURUM", type: "select", options: ["VAR", "YOK", "YENİ EKİPMAN", "DEĞİŞİM", "DEFORME"], required: true },
          { id: "EKLEYEN PERSONEL", label: "EKLEYEN PERSONEL", type: "select", source: "personnel", required: true },
          { id: "DEĞİŞİM PLAKASI", label: "DEĞİŞİM PLAKASI", type: "select", source: "vehicles", allowEmpty: true },
          { id: "DEĞİŞİM TARİHİ", label: "DEĞİŞİM TARİHİ", type: "date", allowEmpty: true },
          { id: "DEĞİŞEN PERSONEL", label: "DEĞİŞEN PERSONEL", type: "select", source: "personnel", allowEmpty: true },
          { id: "AÇIKLAMA", label: "AÇIKLAMA", type: "textarea", span2: true }
        ]
      },
      Arac_Arizalari: {
        title: "ARAÇ ARIZALARI FORMU & LİSTESİ", prefix: "ARZ", filterCol: "ARAÇ PLAKASI", filterLabel: "Tüm Araç Plakaları",
        columns: ["SIRA NO", "VARDİYA", "ARAÇ PLAKASI", "DURUM", "ARIZA TARİHİ", "ONARIM TARİHİ", "KAYIT EDEN PERSONEL", "ONARAN YETKİLİ/FİRMA", "ARIZA AÇIKLAMASI"],
        fields: [
          { id: "SIRA NO", label: "SIRA NO (OTOMATİK)", type: "readonly" },
          { id: "VARDİYA", label: "VARDİYA", type: "select", options: ["A", "B", "C", "D"], defaultShift: true, required: true },
          { id: "ARAÇ PLAKASI", label: "ARAÇ PLAKASI", type: "select", source: "vehicles", required: true },
          { id: "DURUM", label: "DURUM", type: "select", options: ["ARIZA DEVAM EDİYOR", "ONARILDI", "ONARIM SÜRECİNDE", "PARÇA BEKLENİYOR", "BİRİM DIŞI ONARIM SÜRECİNDE", "GAYRİFAAL", "ELEKTRİK ARIZALARI"], required: true },
          { id: "ARIZA TARİHİ", label: "ARIZA TARİHİ", type: "date", required: true },
          { id: "ONARIM TARİHİ", label: "ONARIM TARİHİ", type: "date", allowEmpty: true },
          { id: "KAYIT EDEN PERSONEL", label: "KAYIT EDEN PERSONEL", type: "select", source: "personnel", required: true },
          { id: "ONARAN YETKİLİ/FİRMA", label: "ONARAN YETKİLİ / FİRMA", type: "text", span2: true },
          { id: "ARIZA AÇIKLAMASI", label: "ARIZA AÇIKLAMASI", type: "textarea", required: true, span2: true }
        ]
      }
    };

    function getShiftScopedRecords(moduleKey) {
      const list = state.modules[moduleKey] || [];
      if (isAdminUser()) return list;
      return list.filter(r => normalizeShift(r["VARDİYA"] || r.vardiya || "A") === activeShift);
    }

    function getNextSequenceNo(moduleKey, prefix) {
      let maxN = 0;
      (state.modules[moduleKey] || []).forEach(r => {
        const m = String(r["SIRA NO"] || "").toUpperCase().match(new RegExp(`^${prefix}-(\\d+)$`));
        if (m) { const n = parseInt(m[1], 10); if (!isNaN(n) && n > maxN) maxN = n; }
      });
      return `${prefix}-${maxN + 1}`;
    }

    function getFieldOptions(field) {
      if (field.source === "personnel") return getActivePersonnelNames();
      if (field.source === "vehicles") return getActiveVehiclePlates();
      return field.options || [];
    }

    function getModuleFilterOptions(moduleKey, records) {
      const cfg = MODULE_CONFIGS[moduleKey]; if (!cfg || !cfg.filterCol) return [];
      const set = new Set();
      if (cfg.filterCol === "ARAÇ PLAKASI") getActiveVehiclePlates().forEach(p => set.add(p));
      (records || []).forEach(r => { const v = String(r[cfg.filterCol] || "").trim(); if (v) set.add(v); });
      return Array.from(set);
    }

    function renderModuleWorkspace(moduleKey) {
      const cfg = MODULE_CONFIGS[moduleKey];
      const container = document.getElementById("module-workspace-content");
      if (!cfg || !container) return;

      lastAutoFilledCompanyAddress = "";
      lastMatchedCompanyName = "";

      const adminMode = isAdminUser();
      const records = getShiftScopedRecords(moduleKey);
      const nextNo = getNextSequenceNo(moduleKey, cfg.prefix);
      const todayIso = toIsoDateInput(formatDateTR(new Date()));
      const nowTime = formatTimeTR(new Date());

      const companyNames = Array.from(new Set(getShiftScopedRecords("Firmalar").map(f => String(f["FİRMA ADI"] || "").trim()).filter(Boolean)));
      const companyDatalistHtml = moduleKey === "Gunluk_Log"
        ? `<datalist id="gunlukLogCompaniesList">${companyNames.map(n => `<option value="${escapeHtml(n)}"></option>`).join("")}</datalist>`
        : "";

      const formFieldsHtml = cfg.fields.map(f => {
        const safeId = `jf_${f.id.replace(/[^a-zA-Z0-9]/g, "_")}`;
        const spanClass = f.span2 ? "java-field span-2" : "java-field";
        const reqAttr = f.required ? "required" : "";
        const phAttr = f.placeholder ? `placeholder="${escapeHtml(f.placeholder)}"` : "";
        const listAttr = (moduleKey === "Gunluk_Log" && f.datalist === "companies") ? `list="gunlukLogCompaniesList"` : "";
        const inputEvents = f.onInputFn ? `oninput="${f.onInputFn}" onchange="${f.onInputFn}"` : "";

        if (f.type === "location") return `<div class="${spanClass}"><label class="java-label" for="${safeId}">${escapeHtml(f.label)}</label><div class="java-input-group"><input type="text" id="${safeId}" class="java-input" ${phAttr} ${reqAttr} /><button type="button" class="j-btn j-btn-blue" onclick="fetchHydrantLocationToInput('${safeId}', this, false)"><i class="fa-solid fa-location-crosshairs"></i> Konum Çek</button></div></div>`;
        if (f.type === "readonly") return `<div class="${spanClass}"><label class="java-label" for="${safeId}">${escapeHtml(f.label)}</label><input type="text" id="${safeId}" class="java-input" value="${escapeHtml(nextNo)}" readonly /></div>`;
        if (f.type === "date") return `<div class="${spanClass}"><label class="java-label" for="${safeId}">${escapeHtml(f.label)}</label><input type="date" id="${safeId}" class="java-input" value="${f.allowEmpty ? "" : todayIso}" ${reqAttr} /></div>`;
        if (f.type === "time") return `<div class="${spanClass}"><label class="java-label" for="${safeId}">${escapeHtml(f.label)}</label><input type="time" id="${safeId}" class="java-input" value="${nowTime}" ${reqAttr} /></div>`;
        if (f.type === "number") return `<div class="${spanClass}"><label class="java-label" for="${safeId}">${escapeHtml(f.label)}</label><input type="number" id="${safeId}" class="java-input" value="1" min="0" ${reqAttr} /></div>`;
        if (f.type === "textarea") return `<div class="${spanClass}"><label class="java-label" for="${safeId}">${escapeHtml(f.label)}</label><textarea id="${safeId}" class="java-textarea" ${phAttr} ${reqAttr}></textarea></div>`;
        if (f.type === "select") {
          const opts = getFieldOptions(f);
          const lockShiftSelect = f.defaultShift && !adminMode ? "disabled" : "";
          return `<div class="${spanClass}"><label class="java-label" for="${safeId}">${escapeHtml(f.label)}</label><select id="${safeId}" class="java-select" ${reqAttr} ${lockShiftSelect}><option value="">SEÇİNİZ...</option>${opts.map(o => `<option value="${escapeHtml(o)}" ${f.defaultShift && o === activeShift ? "selected" : ""}>${escapeHtml(f.defaultShift ? o + " VARDİYASI" : o)}</option>`).join("")}</select></div>`;
        }
        if (f.type === "checkboxes") return `<div class="${spanClass}"><label class="java-label">${escapeHtml(f.label)} (Çoklu Seçim)</label><div class="checkbox-grid" id="${safeId}_box">${getFieldOptions(f).map(o => `<label class="chk-item"><input type="checkbox" class="${safeId}_chk" value="${escapeHtml(o)}" /><span>${escapeHtml(o)}</span></label>`).join("")}</div></div>`;
        return `<div class="${spanClass}"><label class="java-label" for="${safeId}">${escapeHtml(f.label)}</label><input type="text" id="${safeId}" class="java-input" ${listAttr} ${inputEvents} ${phAttr} ${reqAttr} /></div>`;
      }).join("");

      const hydrantMapCardHtml = moduleKey === "Hidrant" ? `
        <div class="java-card no-print" id="hydrantMapCard">
          <div class="java-card-header">
            <div class="java-card-title"><i class="fa-solid fa-map-location-dot"></i> HİDRANT HARİTASI (MEVCUT KONUM & RENKLİ PİNLER)</div>
            <div style="display:flex;gap:6px;align-items:center;flex-wrap:wrap;">
              <button type="button" class="j-btn j-btn-blue j-btn-sm" onclick="locateUserOnHydrantMap(true)"><i class="fa-solid fa-crosshairs"></i> Konumumu Bul</button>
              <span class="badge-aktif" id="hydrantPinCountBadge">0 Pin</span>
            </div>
          </div>
          <div class="hydrant-legend" id="hydrantStatusFilterBar">
            <button type="button" class="hydrant-filter-pill active" data-hfilter="ALL" onclick="setHydrantStatusFilter('ALL')"><span class="hydrant-dot" style="background:#0f172a;"></span> Tümü</button>
            <button type="button" class="hydrant-filter-pill" data-hfilter="Faal" onclick="setHydrantStatusFilter('Faal')"><span class="hydrant-dot" style="background:#16a34a;"></span> Faal (Yeşil)</button>
            <button type="button" class="hydrant-filter-pill" data-hfilter="Gayrifaal" onclick="setHydrantStatusFilter('Gayrifaal')"><span class="hydrant-dot" style="background:#dc2626;"></span> Gayrifaal (Kırmızı)</button>
            <button type="button" class="hydrant-filter-pill" data-hfilter="Bakım gerekli" onclick="setHydrantStatusFilter('Bakım gerekli')"><span class="hydrant-dot" style="background:#d97706;"></span> Bakım Gerekli (Turuncu)</button>
            <button type="button" class="hydrant-filter-pill" data-hfilter="Peyzaj" onclick="setHydrantStatusFilter('Peyzaj')"><span class="hydrant-dot" style="background:#0d9488;"></span> Peyzaj (Turkuaz)</button>
            <button type="button" class="hydrant-filter-pill" data-hfilter="Kırık" onclick="setHydrantStatusFilter('Kırık')"><span class="hydrant-dot" style="background:#dc2626;"></span> Kırık (Kırmızı)</button>
            <button type="button" class="hydrant-filter-pill" data-hfilter="Kontrol edilemedi" onclick="setHydrantStatusFilter('Kontrol edilemedi')"><span class="hydrant-dot" style="background:#475569;"></span> Kontrol Edilemedi (Gri)</button>
          </div>
          <div id="hydrant-map-container"></div>
          <div style="margin-top:14px;">
            <div style="font-size:12.5px;font-weight:800;color:#0f172a;margin-bottom:8px;display:flex;align-items:center;gap:6px;">
              <i class="fa-solid fa-location-dot" style="color:#16a34a;"></i> 3 KM ÇAPINDAKİ FAAL HİDRANTLAR (MEVCUT KONUMA GÖRE)
            </div>
            <div class="data-table-wrap">
              <table class="records-table">
                <thead><tr><th>SIRA NO</th><th>BÖLGE</th><th>ADRES</th><th>BASINÇ</th><th>MESAFE</th><th>İŞLEM</th></tr></thead>
                <tbody id="nearbyHydrantsTbody"><tr><td colspan="6" style="text-align:center;color:#64748b;">Konum bilgisi alınıyor...</td></tr></tbody>
              </table>
            </div>
          </div>
        </div>
      ` : "";

      const filterOpts = getModuleFilterOptions(moduleKey, records);
      const filterSelectHtml = cfg.filterCol ? `<select id="modColumnFilterSelect" class="java-select" onchange="renderModuleTable('${moduleKey}')"><option value="">${escapeHtml(cfg.filterLabel || "Tümü")} (${escapeHtml(cfg.filterCol)})</option>${filterOpts.map(opt => `<option value="${escapeHtml(opt)}">${escapeHtml(opt)}</option>`).join("")}</select>` : "";

      const shiftFilterSelectHtml = adminMode ? `
        <select id="modShiftFilterSelect" class="java-select" onchange="renderModuleTable('${moduleKey}')">
          <option value="">Tüm Vardiyalar (A/B/C/D)</option>
          <option value="A">A VARDİYASI</option>
          <option value="B">B VARDİYASI</option>
          <option value="C">C VARDİYASI</option>
          <option value="D">D VARDİYASI</option>
        </select>
      ` : `
        <select id="modShiftFilterSelect" class="java-select" disabled>
          <option value="${activeShift}" selected>${activeShift} VARDİYASI (KİLİTLİ)</option>
        </select>
      `;

      const hydrantStatusTableFilterHtml = moduleKey === "Hidrant" ? `
        <select id="modHydrantStatusFilterSelect" class="java-select" onchange="renderModuleTable('${moduleKey}')">
          <option value="">Tüm Durumlar (Faal / Gayrifaal...)</option>
          <option value="Faal">Faal</option>
          <option value="Gayrifaal">Gayrifaal</option>
          <option value="Bakım gerekli">Bakım gerekli</option>
          <option value="Peyzaj">Peyzaj</option>
          <option value="Kırık">Kırık</option>
          <option value="Kontrol edilemedi">Kontrol edilemedi</option>
        </select>
      ` : "";

      const equipmentTotalsBtnHtml = moduleKey === "Ekipmanlar" ? `<button type="button" class="j-btn j-btn-amber j-btn-sm" onclick="toggleEquipmentTotalsPanel()"><i class="fa-solid fa-layer-group"></i> Aynı Ekipman Toplamları</button>` : "";
      const equipmentTotalsCardHtml = moduleKey === "Ekipmanlar" ? `
        <div id="equipmentTotalsPanel" style="display:none;margin-bottom:14px;">
          <div style="font-size:12.5px;font-weight:800;color:#0f172a;margin-bottom:6px;"><i class="fa-solid fa-calculator" style="color:#d97706;"></i> AYNI EKİPMAN TOPLAM ADETLERİ</div>
          <div class="data-table-wrap">
            <table class="records-table">
              <thead><tr><th>MALZEME ADI</th><th>KAYIT SAYISI</th><th>TOPLAM ADET</th></tr></thead>
              <tbody id="equipmentTotalsTbody"></tbody>
            </table>
          </div>
        </div>
      ` : "";

      const faultMailBtnHtml = moduleKey === "Arac_Arizalari" ? `
        <button type="button" class="j-btn j-btn-blue j-btn-sm" onclick="exportModuleEmail('${moduleKey}')"><i class="fa-solid fa-envelope"></i> Mail Gönder</button>
      ` : "";

      container.innerHTML = `
        <div class="java-card no-print">
          <div class="java-card-header">
            <div class="java-card-title" id="javaFormTitle"><i class="fa-solid fa-file-pen"></i> ${escapeHtml(cfg.title)}</div>
            <span class="badge-aktif">${adminMode ? "ADMIN (TÜM VARDİYALAR)" : activeShift + " VARDİYA"} • Kayıt: ${records.length}</span>
          </div>
          <form id="javaModuleForm" onsubmit="handleModuleSubmit(event, '${moduleKey}')">
            ${companyDatalistHtml}
            <div class="java-form-grid">${formFieldsHtml}</div>
            <div class="btn-row-java">
              <button type="submit" class="j-btn j-btn-red" id="javaSubmitBtn"><i class="fa-solid fa-floppy-disk"></i> Kaydet</button>
              <button type="button" class="j-btn j-btn-light" id="javaCancelBtn" style="display:none;" onclick="cancelModuleEdit('${moduleKey}')">Vazgeç</button>
            </div>
          </form>
        </div>

        ${hydrantMapCardHtml}

        <div class="java-card" id="printableModuleSection">
          <div class="java-card-header">
            <div class="java-card-title"><i class="fa-solid fa-table-list"></i> EKLENEN KAYITLAR TABLOSU (<span id="modFilteredCount">${records.length}</span>)</div>
            <div style="display:flex;gap:8px;flex-wrap:wrap;" class="no-print">
              ${equipmentTotalsBtnHtml}
              <button type="button" class="j-btn j-btn-dark j-btn-sm" onclick="exportModulePDF('${moduleKey}')"><i class="fa-solid fa-file-pdf"></i> A4 PDF Çıktı</button>
              <button type="button" class="j-btn j-btn-green j-btn-sm" onclick="exportModuleExcel('${moduleKey}')"><i class="fa-solid fa-file-excel"></i> Excel İndir</button>
              ${faultMailBtnHtml}
            </div>
          </div>

          ${equipmentTotalsCardHtml}

          <div class="filter-bar-java no-print">
            ${shiftFilterSelectHtml}
            ${filterSelectHtml}
            ${hydrantStatusTableFilterHtml}
            <input type="text" id="modSearchInput" class="java-input" placeholder="Tabloda ara..." oninput="renderModuleTable('${moduleKey}')" />
            <button type="button" class="j-btn j-btn-light j-btn-sm" onclick="resetModuleFilters('${moduleKey}')">Filtreleri Temizle</button>
          </div>

          <div class="data-table-wrap">
            <table class="records-table" id="eklenenKayitlarTable">
              <thead><tr><th class="no-print" data-export-ignore="true">İŞLEM</th>${cfg.columns.map(col => `<th>${escapeHtml(col)}</th>`).join("")}</tr></thead>
              <tbody id="moduleRecordsTbody"></tbody>
            </table>
          </div>
        </div>
      `;

      renderModuleTable(moduleKey);
      if (moduleKey === "Hidrant") {
        if (hydrantMapInstance) {
          try { hydrantMapInstance.remove(); } catch (e) {}
          hydrantMapInstance = null; hydrantMarkersLayer = null; hydrantUserLayer = null;
        }
        setTimeout(() => { initOrUpdateHydrantMap(); locateUserOnHydrantMap(false); }, 120);
      }
    }

    function resetModuleFilters(moduleKey) {
      const sSel = document.getElementById("modShiftFilterSelect");
      const sel = document.getElementById("modColumnFilterSelect");
      const hSel = document.getElementById("modHydrantStatusFilterSelect");
      const inp = document.getElementById("modSearchInput");
      if (sSel && isAdminUser()) sSel.value = "";
      if (sel) sel.value = "";
      if (hSel) hSel.value = "";
      if (inp) inp.value = "";
      renderModuleTable(moduleKey);
    }

    function toggleEquipmentTotalsPanel() {
      const panel = document.getElementById("equipmentTotalsPanel");
      const tbody = document.getElementById("equipmentTotalsTbody");
      if (!panel || !tbody) return;
      if (panel.style.display === "block") { panel.style.display = "none"; return; }
      const shiftFilterVal = isAdminUser() ? (document.getElementById("modShiftFilterSelect")?.value || "").trim() : activeShift;
      const totals = new Map();
      (state.modules["Ekipmanlar"] || []).forEach(r => {
        if (shiftFilterVal && normalizeShift(r["VARDİYA"] || r.vardiya || "A") !== shiftFilterVal) return;
        const rawName = String(r["MALZEME ADI"] || "").trim();
        if (!rawName) return;
        const key = normalizeTrCompare(rawName);
        const qty = parseFloat(String(r["ADET"] || "0").replace(",", ".")) || 0;
        if (!totals.has(key)) totals.set(key, { name: rawName, count: 0, totalQty: 0 });
        const entry = totals.get(key); entry.count += 1; entry.totalQty += qty;
      });
      const list = Array.from(totals.values()).sort((a, b) => a.name.localeCompare(b.name, "tr"));
      tbody.innerHTML = !list.length ? `<tr><td colspan="3" style="text-align:center;color:#64748b;">Toplamlanacak ekipman kaydı bulunamadı.</td></tr>` : list.map(it => `<tr><td><strong>${escapeHtml(it.name)}</strong></td><td>${it.count}</td><td><span class="badge-aktif">${it.totalQty}</span></td></tr>`).join("");
      panel.style.display = "block";
    }

    function createColoredHydrantPinIcon(statusInfo) {
      return L.divIcon({ className: "hydrant-pin-marker", html: `<div class="hydrant-pin-bubble" style="background:${statusInfo.color};"><i class="fa-solid ${statusInfo.icon}"></i></div>`, iconSize: [28, 28], iconAnchor: [14, 28], popupAnchor: [0, -26] });
    }
    function setHydrantStatusFilter(filterVal) {
      activeHydrantStatusFilter = filterVal;
      document.querySelectorAll("#hydrantStatusFilterBar .hydrant-filter-pill").forEach(btn => btn.classList.toggle("active", btn.getAttribute("data-hfilter") === filterVal));
      initOrUpdateHydrantMap();
    }
    async function locateUserOnHydrantMap(centerMap = false) {
      try { const coords = await getCurrentDeviceCoords(); userCurrentCoords = coords; initOrUpdateHydrantMap(); if (centerMap && hydrantMapInstance) hydrantMapInstance.setView([coords.lat, coords.lng], 14); }
      catch (e) { renderNearbyActiveHydrants(); }
    }
    function renderNearbyActiveHydrants() {
      const tbody = document.getElementById("nearbyHydrantsTbody"); if (!tbody) return;
      if (!userCurrentCoords) { tbody.innerHTML = `<tr><td colspan="6" style="text-align:center;color:#64748b;">Mevcut konum alınamadı. Yukarıdaki "Konumumu Bul" butonuna basıp konum izni veriniz.</td></tr>`; return; }
      const nearby = getShiftScopedRecords("Hidrant").map(rec => {
        if (String(rec["DURUM"] || "").trim().toLowerCase() !== "faal") return null;
        const coords = parseLatLng(rec["KONUM"]); if (!coords) return null;
        const distKm = calculateDistanceKm(userCurrentCoords.lat, userCurrentCoords.lng, coords.lat, coords.lng);
        if (distKm > 3) return null;
        return { rec, coords, distKm };
      }).filter(Boolean).sort((a, b) => a.distKm - b.distKm);
      if (!nearby.length) { tbody.innerHTML = `<tr><td colspan="6" style="text-align:center;color:#64748b;">3 km çapında faal hidrant bulunamadı.</td></tr>`; return; }
      tbody.innerHTML = nearby.map(item => `<tr><td><strong>${escapeHtml(item.rec["SIRA NO"] || "-")}</strong></td><td>${escapeHtml(item.rec["BÖLGE"] || "-")}</td><td>${escapeHtml(item.rec["ADRES"] || "-")}</td><td>${escapeHtml(item.rec["BASINC"] || "-")}</td><td><span class="badge-aktif">${item.distKm < 1 ? Math.round(item.distKm * 1000) + " m" : item.distKm.toFixed(2) + " km"}</span></td><td style="white-space:nowrap;"><button type="button" class="j-btn j-btn-amber j-btn-sm" onclick="focusHydrantPinOnMap(${item.rec._rowIndex})"><i class="fa-solid fa-location-dot"></i></button> <button type="button" class="j-btn j-btn-green j-btn-sm" onclick="navigateFromCurrentLocationToCoords(${item.coords.lat}, ${item.coords.lng})"><i class="fa-solid fa-diamond-turn-right"></i> Git</button></td></tr>`).join("");
    }
    function initOrUpdateHydrantMap() {
      const mapEl = document.getElementById("hydrant-map-container"); if (!mapEl || typeof L === "undefined") return;
      if (!hydrantMapInstance) {
        hydrantMapInstance = L.map("hydrant-map-container", { center: [37.0715, 35.4210], zoom: 14 });
        L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", { attribution: "&copy; OpenStreetMap", maxZoom: 19 }).addTo(hydrantMapInstance);
        hydrantMarkersLayer = L.layerGroup().addTo(hydrantMapInstance);
        hydrantUserLayer = L.layerGroup().addTo(hydrantMapInstance);
      }
      hydrantMarkersLayer.clearLayers(); if (hydrantUserLayer) hydrantUserLayer.clearLayers(); hydrantMarkersByRow = {};
      const bounds = []; let pinCount = 0;
      if (userCurrentCoords && hydrantUserLayer) {
        L.circle([userCurrentCoords.lat, userCurrentCoords.lng], { radius: 3000, color: "#2563eb", fillColor: "#3b82f6", fillOpacity: 0.08, weight: 1.5 }).addTo(hydrantUserLayer);
        L.circleMarker([userCurrentCoords.lat, userCurrentCoords.lng], { radius: 8, color: "#ffffff", weight: 2.5, fillColor: "#2563eb", fillOpacity: 1 }).bindPopup("<strong>Mevcut Konumunuz</strong><br>3 km yarıçap gösteriliyor.").addTo(hydrantUserLayer);
        bounds.push([userCurrentCoords.lat, userCurrentCoords.lng]);
      }
      getShiftScopedRecords("Hidrant").forEach((rec, idx) => {
        const durumVal = String(rec["DURUM"] || "").trim();
        if (activeHydrantStatusFilter !== "ALL" && durumVal.toLowerCase() !== activeHydrantStatusFilter.toLowerCase()) return;
        const coords = parseLatLng(rec["KONUM"]); if (!coords) return;
        const st = getHydrantStatusStyle(durumVal);
        const marker = L.marker([coords.lat, coords.lng], { icon: createColoredHydrantPinIcon(st) });
        const sira = rec["SIRA NO"] || `HDR-${idx + 1}`;
        marker.bindPopup(`<div class="hydrant-popup-box"><strong>${escapeHtml(sira)} • ${escapeHtml(rec["TÜR"] || "Hidrant")}</strong><div><span class="hydrant-status-badge" style="background:${st.bg};color:${st.textColor};">${escapeHtml(st.label)}</span></div><div style="margin-top:5px;"><b>Vardiya:</b> ${escapeHtml(normalizeShift(rec["VARDİYA"] || rec.vardiya || "A"))}</div><div><b>Bölge:</b> ${escapeHtml(rec["BÖLGE"] || "-")}</div><div><b>Basınç:</b> ${escapeHtml(rec["BASINC"] || "-")} | <b>Marka:</b> ${escapeHtml(rec["MARKA"] || "-")}</div><div><b>Adres:</b> ${escapeHtml(rec["ADRES"] || "-")}</div>${rec["AÇIKLAMA"] ? `<div><b>Not:</b> ${escapeHtml(rec["AÇIKLAMA"])}</div>` : ""}<button type="button" class="hydrant-popup-btn" onclick="navigateFromCurrentLocationToCoords(${coords.lat}, ${coords.lng})"><i class="fa-solid fa-diamond-turn-right"></i> Git (Yol Tarifi)</button></div>`);
        marker.addTo(hydrantMarkersLayer);
        if (rec._rowIndex !== undefined) hydrantMarkersByRow[String(rec._rowIndex)] = marker;
        bounds.push([coords.lat, coords.lng]); pinCount += 1;
      });
      const badge = document.getElementById("hydrantPinCountBadge"); if (badge) badge.innerText = `${pinCount} Pin`;
      if (bounds.length === 1) hydrantMapInstance.setView(bounds[0], 15);
      else if (bounds.length > 1) hydrantMapInstance.fitBounds(bounds, { padding: [30, 30] });
      setTimeout(() => { if (hydrantMapInstance) hydrantMapInstance.invalidateSize(); }, 180);
      renderNearbyActiveHydrants();
    }
    function focusHydrantPinOnMap(rowIndex) {
      const mapCard = document.getElementById("hydrantMapCard"); if (mapCard) mapCard.scrollIntoView({ behavior: "smooth", block: "nearest" });
      if (activeHydrantStatusFilter !== "ALL") setHydrantStatusFilter("ALL");
      setTimeout(() => { const marker = hydrantMarkersByRow[String(rowIndex)]; if (marker && hydrantMapInstance) { hydrantMapInstance.setView(marker.getLatLng(), 17); marker.openPopup(); } }, 220);
    }

    function collectModuleFormData(moduleKey) {
      const cfg = MODULE_CONFIGS[moduleKey]; const payload = {};
      cfg.fields.forEach(f => {
        const safeId = `jf_${f.id.replace(/[^a-zA-Z0-9]/g, "_")}`;
        if (f.type === "checkboxes") payload[f.id] = Array.from(document.querySelectorAll(`.${safeId}_chk:checked`)).map(c => c.value).join(", ");
        else if (f.type === "date") { const v = document.getElementById(safeId).value; payload[f.id] = v ? normalizeDateInput(v) : ""; }
        else if (f.type === "time") { const v = document.getElementById(safeId).value; payload[f.id] = v ? normalizeTimeInput(v) : formatTimeTR(new Date()); }
        else payload[f.id] = document.getElementById(safeId).value.trim();
      });
      payload["VARDİYA"] = isAdminUser() ? normalizeShift(payload["VARDİYA"] || activeShift) : activeShift;
      if (!payload["TARİH"]) payload["TARİH"] = formatDateTR(new Date());
      if (!payload["SAAT"]) payload["SAAT"] = formatTimeTR(new Date());
      return payload;
    }

    async function handleModuleSubmit(ev, moduleKey) {
      ev.preventDefault(); const payload = collectModuleFormData(moduleKey);
      if (editingRecordRowIndex !== null) {
        const targetRow = editingRecordRowIndex;
        requestProtectedAction("Kaydı Düzenleme Şifresi", async () => { await commitModuleRecord("updateRecord", moduleKey, payload, targetRow); editingRecordRowIndex = null; renderModuleWorkspace(moduleKey); });
        return;
      }
      if (moduleKey === "Egitimler") {
        requestProtectedAction("Eğitim Kaydı Şifresi", async () => { await commitModuleRecord("addRecord", moduleKey, payload, null); renderModuleWorkspace(moduleKey); });
        return;
      }
      await commitModuleRecord("addRecord", moduleKey, payload, null); renderModuleWorkspace(moduleKey);
    }

    async function commitModuleRecord(action, moduleKey, payload, rowIndex) {
      const shiftVal = isAdminUser() ? normalizeShift(payload["VARDİYA"] || activeShift) : activeShift;
      if (hasBackend()) { const res = await apiPost({ action, sheet: moduleKey, vardiya: shiftVal, rowIndex, data: payload }); if (res && res.ok) { applyServerData(res); return; } }
      const list = state.modules[moduleKey] || [];
      if (action === "addRecord") list.push(Object.assign({ _rowIndex: list.length + 2, vardiya: shiftVal }, payload));
      else if (action === "updateRecord") { const idx = list.findIndex(r => Number(r._rowIndex) === Number(rowIndex)); if (idx > -1) list[idx] = Object.assign({ _rowIndex: rowIndex, vardiya: shiftVal }, payload); }
      else if (action === "deleteRecord") state.modules[moduleKey] = list.filter(r => Number(r._rowIndex) !== Number(rowIndex));
    }

    function startModuleRecordEdit(moduleKey, rowIndex) {
      const cfg = MODULE_CONFIGS[moduleKey];
      const rec = getShiftScopedRecords(moduleKey).find(r => Number(r._rowIndex) === Number(rowIndex));
      if (!cfg || !rec) return;
      editingRecordRowIndex = Number(rowIndex);
      lastAutoFilledCompanyAddress = "";
      lastMatchedCompanyName = "";
      document.getElementById("javaFormTitle").innerHTML = `<i class="fa-solid fa-pen-to-square"></i> KAYIT DÜZENLENİYOR (${escapeHtml(rec["SIRA NO"] || "#" + rowIndex)})`;
      document.getElementById("javaSubmitBtn").innerHTML = `<i class="fa-solid fa-check"></i> Değişiklikleri Kaydet`;
      document.getElementById("javaCancelBtn").style.display = "inline-flex";
      cfg.fields.forEach(f => {
        const safeId = `jf_${f.id.replace(/[^a-zA-Z0-9]/g, "_")}`;
        const val = f.id === "VARDİYA" ? normalizeShift(rec["VARDİYA"] || rec.vardiya || activeShift) : (rec[f.id] || "");
        if (f.type === "checkboxes") { const arr = String(val).split(",").map(s => s.trim()); document.querySelectorAll(`.${safeId}_chk`).forEach(cb => { cb.checked = arr.includes(cb.value); }); }
        else if (f.type === "date") document.getElementById(safeId).value = val ? toIsoDateInput(val) : "";
        else if (f.type === "time") document.getElementById(safeId).value = val ? normalizeTimeInput(val) : "";
        else document.getElementById(safeId).value = val;
      });
      document.getElementById("javaModuleForm").scrollIntoView({ behavior: "smooth", block: "start" });
    }
    function cancelModuleEdit(moduleKey) { editingRecordRowIndex = null; renderModuleWorkspace(moduleKey); }
    function deleteModuleRecord(moduleKey, rowIndex) { requestProtectedAction("Kaydı Silme Şifresi", async () => { await commitModuleRecord("deleteRecord", moduleKey, {}, rowIndex); renderModuleWorkspace(moduleKey); }); }

    function getFilteredModuleRecords(moduleKey) {
      const cfg = MODULE_CONFIGS[moduleKey]; if (!cfg) return [];
      const adminMode = isAdminUser();
      const shiftVal = adminMode ? (document.getElementById("modShiftFilterSelect")?.value || "").trim() : activeShift;
      const filterVal = (document.getElementById("modColumnFilterSelect")?.value || "").trim();
      const hStatusVal = (document.getElementById("modHydrantStatusFilterSelect")?.value || "").trim();
      const q = (document.getElementById("modSearchInput")?.value || "").toLowerCase().trim();
      return getShiftScopedRecords(moduleKey).filter(r => {
        if (shiftVal && normalizeShift(r["VARDİYA"] || r.vardiya || "A") !== shiftVal) return false;
        if (filterVal && cfg.filterCol && String(r[cfg.filterCol] || "").trim() !== filterVal) return false;
        if (hStatusVal && moduleKey === "Hidrant" && String(r["DURUM"] || "").trim().toLowerCase() !== hStatusVal.toLowerCase()) return false;
        if (q) { const joined = cfg.columns.map(c => String(r[c] || "")).join(" ").toLowerCase(); if (!joined.includes(q)) return false; }
        return true;
      });
    }

    function renderModuleTable(moduleKey) {
      const cfg = MODULE_CONFIGS[moduleKey]; const tbody = document.getElementById("moduleRecordsTbody"); if (!cfg || !tbody) return;
      const filtered = getFilteredModuleRecords(moduleKey);
      const countEl = document.getElementById("modFilteredCount"); if (countEl) countEl.innerText = filtered.length;
      if (!filtered.length) { tbody.innerHTML = `<tr><td colspan="${cfg.columns.length + 1}" style="text-align:center;color:#64748b;padding:18px;">Kayıt bulunamadı.</td></tr>`; return; }

      tbody.innerHTML = filtered.map(r => {
        const tds = cfg.columns.map(col => {
          const raw = col === "VARDİYA" ? normalizeShift(r["VARDİYA"] || r.vardiya || "A") : (r[col] ?? "");
          if (col === "VARDİYA") return `<td><strong>${escapeHtml(raw)}</strong></td>`;
          if (col === "SUNUM LİNKİ") { const href = normalizeExternalUrl(raw); return href ? `<td><a href="${escapeHtml(href)}" target="_blank" rel="noopener noreferrer" class="j-btn j-btn-blue j-btn-sm">Aç</a></td>` : `<td>${escapeHtml(raw || "-")}</td>`; }
          if (moduleKey === "Hidrant" && col === "DURUM") { const st = getHydrantStatusStyle(raw); return `<td><span class="hydrant-status-badge" style="background:${st.bg};color:${st.textColor};"><span class="hydrant-dot" style="background:${st.color};"></span>${escapeHtml(st.label)}</span></td>`; }
          if ((moduleKey === "Hidrant" || moduleKey === "Firmalar") && col === "KONUM") {
            const coords = parseLatLng(raw);
            if (coords) {
              const mapBtn = moduleKey === "Hidrant" ? `<button type="button" class="j-btn j-btn-amber j-btn-sm" onclick="focusHydrantPinOnMap(${r._rowIndex})" title="Haritada Göster"><i class="fa-solid fa-location-dot"></i></button>` : "";
              return `<td style="white-space:nowrap;">${mapBtn} <button type="button" class="j-btn j-btn-green j-btn-sm" onclick="navigateFromCurrentLocationToCoords(${coords.lat}, ${coords.lng})"><i class="fa-solid fa-diamond-turn-right"></i> Git</button></td>`;
            }
          }
          if (isDateColumnName(col)) return `<td>${escapeHtml(raw ? normalizeDateInput(raw) : "-")}</td>`;
          if (isTimeColumnName(col)) return `<td>${escapeHtml(raw ? normalizeTimeInput(raw) : "-")}</td>`;
          return `<td>${escapeHtml(String(raw))}</td>`;
        }).join("");
        return `<tr><td class="no-print" style="white-space:nowrap;"><button type="button" class="j-btn j-btn-blue j-btn-sm" onclick="startModuleRecordEdit('${moduleKey}', ${r._rowIndex})">Düzenle</button> <button type="button" class="j-btn j-btn-red j-btn-sm" onclick="deleteModuleRecord('${moduleKey}', ${r._rowIndex})">Sil</button></td>${tds}</tr>`;
      }).join("");
      if (moduleKey === "Ekipmanlar" && document.getElementById("equipmentTotalsPanel")?.style.display === "block") { document.getElementById("equipmentTotalsPanel").style.display = "none"; toggleEquipmentTotalsPanel(); }
    }

    function exportModulePDF(moduleKey) { requestProtectedAction("A4 PDF Çıktı Şifresi", () => { renderModuleTable(moduleKey); setTimeout(() => window.print(), 120); }); }
    function exportModuleExcel(moduleKey) {
      requestProtectedAction("Excel Çıktı Şifresi", () => {
        const cfg = MODULE_CONFIGS[moduleKey]; const rows = getFilteredModuleRecords(moduleKey); if (!cfg || typeof XLSX === "undefined") return;
        const aoa = [cfg.columns].concat(rows.map(r => cfg.columns.map(c => c === "VARDİYA" ? normalizeShift(r["VARDİYA"] || r.vardiya || "A") : (isDateColumnName(c) && r[c] ? normalizeDateInput(r[c]) : (r[c] ?? "")))));
        const ws = XLSX.utils.aoa_to_sheet(aoa); const wb = XLSX.utils.book_new();
        XLSX.utils.book_append_sheet(wb, ws, moduleKey.slice(0, 31)); XLSX.writeFile(wb, `${moduleKey}_${activeShift}_Vardiya_${formatDateTR(new Date()).replace(/\./g, "-")}.xlsx`);
      });
    }
    function exportModuleEmail(moduleKey) {
      requestProtectedAction("Mail Gönderme Şifresi", () => {
        const rows = getFilteredModuleRecords(moduleKey);
        const bodyLines = rows.slice(0, 30).map((r, i) => `${i + 1}. [${normalizeShift(r["VARDİYA"] || "A")}] ${r["ARAÇ PLAKASI"] || "-"} | ${r["DURUM"] || "-"} | ${r["ARIZA TARİHİ"] || "-"} | ${r["ARIZA AÇIKLAMASI"] || ""}`);
        window.location.href = `mailto:${encodeURIComponent(state.settings.adminEmail || ADMIN_EMAIL)}?subject=${encodeURIComponent(`${activeShift} Vardiyası - Araç Arızaları Raporu`)}&body=${encodeURIComponent(bodyLines.join("\n"))}`;
      });
    }
  </script>
</body>
</html>
