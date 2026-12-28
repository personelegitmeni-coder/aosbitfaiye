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
    #login-welcome-toast.show { transform: translateX(-50%) translateY(0); opacity: 1; }

    #portal-lock-screen {
      position: fixed;
      inset: 0;
      background: radial-gradient(circle at top right, #7f1d1d 0%, #0f172a 68%);
      z-index: 9999;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: calc(18px + var(--safe-top)) calc(18px + var(--safe-right)) calc(18px + var(--safe-bottom)) calc(18px + var(--safe-left));
    }
    #portal-lock-screen.guest-fullscreen-active { padding: 0; background: #0f172a; }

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

    .custom-tab-shell { display: flex; flex-direction: column; width: 100%; height: 100%; }
    .custom-tab-bar { background: #ffffff; border-bottom: 1px solid var(--border-light); padding: 8px 14px; display: flex; align-items: center; justify-content: space-between; gap: 10px; flex-wrap: wrap; z-index: 12; }
    .custom-tab-url-pill { font-size: 11.5px; color: #475569; background: #f8fafc; border: 1px solid #e2e8f0; padding: 5px 10px; border-radius: 8px; max-width: 520px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; font-weight: 600; }
    .custom-tab-iframe { flex: 1; width: 100%; height: 100%; border: none; background: #ffffff; }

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

    .java-card { background: #ffffff; border: 1px solid #cbd5e1; border-top: 4px solid #0f172a; border-radius: 16px; padding: 16px; box-shadow: 0 4px 14px rgba(15, 23, 42, 0.05); width: 100%; max-width: 100%; min-width: 0; }
    .java-card-header { display: flex; align-items: center; justify-content: space-between; gap: 10px; flex-wrap: wrap; padding-bottom: 10px; margin-bottom: 14px; border-bottom: 1.5px solid #e2e8f0; }
    .java-card-title { font-size: 14px; font-weight: 900; color: #0f172a; display: flex; align-items: center; gap: 8px; text-transform: uppercase; letter-spacing: 0.3px; }
    .java-card-title i { color: var(--fire-red); }
    .java-form-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; width: 100%; }
    .java-field { display: flex; flex-direction: column; min-width: 0; width: 100%; }
    .java-field.span-2 { grid-column: 1 / -1; }
    .java-label { font-size: 11px; font-weight: 800; color: #334155; margin-bottom: 5px; text-transform: uppercase; letter-spacing: 0.3px; }
    .java-input-group { display: flex; align-items: stretch; gap: 6px; width: 100%; min-width: 0; flex-wrap: wrap; }
    .java-input-group .java-input { flex: 1 1 180px; min-width: 0; }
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

    #hydrant-map-container { width: 100%; height: 390px; min-height: 310px; border-radius: 14px; border: 1.5px solid #cbd5e1; overflow: hidden; z-index: 1; background: #e2e8f0; position: relative; }
    #location-picker-map { width: 100%; height: 360px; border-radius: 12px; border: 1.5px solid #cbd5e1; overflow: hidden; background: #e2e8f0; margin-top: 8px; }
    .hydrant-legend { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 12px; align-items: center; }
    .hydrant-filter-pill { display: inline-flex; align-items: center; gap: 6px; padding: 6px 11px; border-radius: 999px; font-size: 11.5px; font-weight: 800; border: 1.5px solid #cbd5e1; background: #f8fafc; color: #1e293b; cursor: pointer; transition: all 0.15s ease; }
    .hydrant-filter-pill.active { border-color: #0f172a; background: #0f172a; color: #ffffff; box-shadow: 0 3px 10px rgba(15, 23, 42, 0.18); }
    .hydrant-dot { width: 10px; height: 10px; border-radius: 50%; display: inline-block; flex-shrink: 0; }
    .hydrant-pin-marker { background: transparent; border: none; }
    .hydrant-pin-bubble { width: 28px; height: 28px; border-radius: 50% 50% 50% 0; transform: rotate(-45deg); display: flex; align-items: center; justify-content: center; border: 2.5px solid #ffffff; box-shadow: 0 4px 10px rgba(15, 23, 42, 0.35); }
    .hydrant-pin-bubble i { transform: rotate(45deg); color: #ffffff; font-size: 12px; }
    .hydrant-popup-box { font-size: 12px; line-height: 1.45; min-width: 190px; }
    .hydrant-popup-box strong { font-size: 13px; color: #0f172a; display: block; margin-bottom: 4px; }
    .hydrant-popup-btn { display: inline-flex; align-items: center; gap: 5px; margin-top: 7px; padding: 5px 9px; border-radius: 7px; border: none; cursor: pointer; background: #16a34a; color: #ffffff; font-weight: 700; font-size: 11px; }

    .filter-bar-java { display: grid; grid-template-columns: repeat(auto-fit, minmax(175px, 1fr)); gap: 8px; margin-bottom: 12px; width: 100%; }

    .data-table-wrap { width: 100%; max-width: 100%; overflow-x: auto; -webkit-overflow-scrolling: touch; border: 1px solid #cbd5e1; border-radius: 12px; background: #ffffff; }
    table.records-table { width: 100%; border-collapse: collapse; font-size: 12px; text-align: left; }
    table.records-table th { background: #0f172a; color: #ffffff; font-weight: 800; padding: 10px 10px; border-bottom: 2px solid var(--fire-amber); white-space: nowrap; font-size: 11px; text-transform: uppercase; }
    table.records-table td { padding: 9px 10px; border-bottom: 1px solid #e2e8f0; color: #1e293b; vertical-align: top; max-width: 240px; word-wrap: break-word; }
    table.records-table tr:nth-child(even) td { background: #f8fafc; }
    table.records-table tr:hover td { background: #fef2f2; }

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

    .admin-card { background: #ffffff; border: 1px solid var(--border-light); border-top: 4px solid var(--fire-red); border-radius: 18px; padding: 18px; width: 100%; }
    .admin-card h2 { font-size: 16px; font-weight: 800; color: var(--text-dark); margin-bottom: 14px; display: flex; align-items: center; gap: 8px; border-bottom: 1px solid var(--border-light); padding-bottom: 10px; }
    .admin-top-bar { background: linear-gradient(135deg, #0f172a 0%, #1e293b 55%, #7f1d1d 100%); border-bottom: 4px solid var(--fire-amber); border-radius: 18px; padding: 16px 20px; color: #ffffff; display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap; }
    .admin-kpi-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(175px, 1fr)); gap: 10px; }
    .admin-kpi-box { background: #ffffff; border: 1px solid var(--border-light); border-left: 4px solid var(--fire-red); border-radius: 14px; padding: 12px 14px; display: flex; flex-direction: column; gap: 2px; }
    .admin-kpi-box small { font-size: 11px; color: var(--text-muted); font-weight: 700; text-transform: uppercase; }
    .admin-kpi-box strong { font-size: 18px; color: var(--text-dark); font-weight: 900; }
    .admin-tab-bar { display: flex; gap: 8px; flex-wrap: wrap; background: #ffffff; border: 1px solid var(--border-light); border-radius: 16px; padding: 8px; }
    .admin-tab-btn { flex: 1 1 170px; min-height: 42px; padding: 9px 14px; border-radius: 11px; border: 1px solid transparent; background: #f8fafc; color: #334155; font-size: 12.5px; font-weight: 800; cursor: pointer; display: inline-flex; align-items: center; justify-content: center; gap: 7px; transition: all 0.16s ease; }
    .admin-tab-btn:hover { background: #e2e8f0; color: #0f172a; }
    .admin-tab-btn.active { background: #0f172a; color: #fbbf24; border-color: #fbbf24; box-shadow: 0 4px 12px rgba(15, 23, 42, 0.16); }
    .admin-tab-panel { display: none; flex-direction: column; gap: 16px; }
    .admin-tab-panel.active { display: flex; }
    .admin-subgrid-2 { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 16px; }
    .admin-inline-filter { display: grid; grid-template-columns: 1.5fr 1fr auto; gap: 8px; margin-bottom: 12px; }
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
    .admin-timeout-pill { background: rgba(15, 23, 42, 0.65); border: 1px solid #fbbf24; color: #fde047; padding: 5px 10px; border-radius: 999px; font-size: 11.5px; font-weight: 800; display: inline-flex; align-items: center; gap: 6px; }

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
      .admin-subgrid-2 { grid-template-columns: minmax(0, 1fr); }
      .admin-inline-filter { grid-template-columns: minmax(0, 1fr); }
      .java-field.span-2 { grid-column: 1 / -1; }
      .checkbox-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .banner-open-btn { display: none; }
      #hydrant-map-container { height: 310px; }
      .lock-guest-bar { padding: calc(8px + var(--safe-top)) calc(10px + var(--safe-right)) 8px calc(10px + var(--safe-left)); font-size: 12px; }
    }
    @media (max-width: 360px) { .modules-grid { grid-template-columns: minmax(0, 1fr); } }

    @media print {
      @page { size: A4 landscape; margin: 10mm; }
      html, body {
        width: auto !important;
        height: auto !important;
        overflow: visible !important;
        position: static !important;
        background: #ffffff !important;
      }
      .app-shell,
      .sidebar,
      .top-bar,
      #top-announcement-banner,
      #portal-lock-screen,
      #exit-fullscreen-btn,
      .modal-backdrop,
      #image-lightbox,
      .no-print {
        display: none !important;
      }
      #print-export-stage {
        display: block !important;
        position: static !important;
        width: 100% !important;
        background: #ffffff !important;
        color: #000000 !important;
      }
      .print-sheet-header {
        display: flex;
        justify-content: space-between;
        align-items: flex-end;
        border-bottom: 2px solid #0f172a;
        padding-bottom: 6px;
        margin-bottom: 10px;
      }
      .print-sheet-header h1 { font-size: 14pt; font-weight: 900; color: #0f172a; }
      .print-sheet-meta { font-size: 9pt; color: #334155; text-align: right; }
      .print-sheet-table {
        width: 100% !important;
        border-collapse: collapse !important;
        font-size: 8.5pt !important;
        table-layout: auto;
      }
      .print-sheet-table th,
      .print-sheet-table td {
        border: 1px solid #334155 !important;
        padding: 4px 6px !important;
        color: #000000 !important;
        background: #ffffff !important;
        word-break: break-word;
        vertical-align: top;
      }
      .print-sheet-table th {
        background: #e2e8f0 !important;
        font-weight: 800 !important;
      }
      .print-sheet-table tr { break-inside: avoid; page-break-inside: avoid; }
    }
  </style>
</head>
<body>
  <div id="login-welcome-toast">
    <i class="fa-solid fa-circle-check" style="color:#86efac;font-size:18px;"></i>
    <span id="login-welcome-text">Giriş başarılı</span>
  </div>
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
  <div id="image-lightbox" onclick="closeImageLightbox()">
    <img id="lightbox-img" src="" alt="Duyuru Görseli" />
  </div>
  <div id="locationPickerModal" class="modal-backdrop">
    <div class="modal-box" style="max-width: 680px; text-align: left;">
      <div style="display:flex;align-items:center;justify-content:space-between;gap:8px;margin-bottom:8px;">
        <h3 style="font-size: 15.5px; font-weight: 900; color: #0f172a;"><i class="fa-solid fa-map-pin" style="color:var(--fire-red);"></i> Haritada Konum Seç (Sürükle veya Tıkla)</h3>
        <button type="button" class="j-btn j-btn-light j-btn-sm" onclick="closeLocationPickerModal()"><i class="fa-solid fa-xmark"></i></button>
      </div>
      <p style="font-size: 12px; color: #64748b; margin-bottom: 8px;">Mevcut konum imlecini sürükleyebilir veya haritanın herhangi bir noktasına tıklayarak koordinatı manuel seçebilirsiniz.</p>
      <div class="java-input-group" style="margin-bottom: 8px;">
        <input type="text" id="picker-coords-input" class="java-input" placeholder="Enlem, Boylam" oninput="applyManualPickerCoordsInput()" />
        <button type="button" class="j-btn j-btn-blue j-btn-sm" onclick="centerPickerOnCurrentGps()"><i class="fa-solid fa-location-crosshairs"></i> GPS'ime Git</button>
      </div>
      <div id="location-picker-map"></div>
      <div class="btn-row-java" style="justify-content: flex-end;">
        <button type="button" class="j-btn j-btn-green" onclick="confirmPickedLocation()"><i class="fa-solid fa-check"></i> Konumu Uygula</button>
        <button type="button" class="j-btn j-btn-light" onclick="closeLocationPickerModal()">İptal</button>
      </div>
    </div>
  </div>
  <div id="pinModal" class="modal-backdrop">
    <div class="modal-box">
      <h3 id="pinModalTitle" style="font-size: 16px; font-weight: 800; color: #0f172a; margin-bottom: 6px;">Yetkili Şifresi</h3>
      <p id="pinModalDesc" style="font-size: 12.5px; color: #64748b; margin-bottom: 12px;">Düzenleme, silme, eğitim kaydı, mail gönderimi veya PDF/Excel çıktı işlemi için vardiya şifresini giriniz.</p>
      <input type="password" id="pinInput" class="java-input" inputmode="numeric" style="text-align: center; letter-spacing: 3px; font-weight: 800; margin-bottom: 12px;" placeholder="••••••" onkeydown="if(event.key==='Enter') confirmPinModal()" />
      <div style="display: flex; gap: 8px; justify-content: center;">
        <button type="button" class="j-btn j-btn-red" onclick="confirmPinModal()">Onayla</button>
        <button type="button" class="j-btn j-btn-light" onclick="closePinModal()">İptal</button>
      </div>
    </div>
  </div>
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
        <a href="tel:05323943946" id="sidebar-amir-call-link" class="call-btn" title="Murat Amiri Ara">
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
        <div id="home-dashboard" class="view-panel">
          <div class="panel-wrapper">
            <section class="fire-hero">
              <div class="hero-stripe"></div>
              <div class="hero-left">
                <div class="fire-emblem"><i class="fa-solid fa-fire-flame-curved"></i></div>
                <div>
                  <div class="hero-badge"><span class="dot"></span> <span id="hero-shift-badge">A VARDİYASI</span> • GÖREVE HAZIR</div>
                  <h2 class="hero-title" id="hero-shift-title">A Vardiyası İtfaiye Komuta & Operasyon Portalı</h2>
                  <p class="hero-sub">Vardiya Amiri <strong id="hero-commander-name">Murat ORTAÇ</strong> • Aktif Giriş: <strong id="hero-user-name">Misafir</strong> • <span id="sync-status-label">Google Sheet Senkronizasyonu Hazır</span></p>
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
              <a href="tel:05323943946" id="home-amir-call-link" class="ops-card emergency">
                <div class="ops-icon" style="background: rgba(255,255,255,0.2); color: #fff;">
                  <i class="fa-solid fa-phone-volume"></i>
                </div>
                <div class="ops-text">
                  <strong>Murat Amiri Ara (Direkt Hat)</strong>
                  <small id="home-amir-call-sub">0532 394 39 46 • Vardiya Amiri</small>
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

        <div id="emergency-phones-view" class="view-panel">
          <div class="panel-wrapper" style="max-width: 600px;">
            <div class="java-card">
              <div class="java-card-header" style="margin-bottom: 0; padding-bottom: 0; border-bottom: none;">
                <div class="java-card-title"><i class="fa-solid fa-phone-volume"></i> ACİL DURUM TELEFONLARI</div>
                <button type="button" class="j-btn j-btn-light j-btn-sm" onclick="syncAllFromSheet(true)"><i class="fa-solid fa-rotate"></i> Sheet Senkron</button>
              </div>
            </div>
            <div class="sabit-hatlar" id="emergency-phones-list"></div>
          </div>
        </div>

        <div id="module-workspace-view" class="view-panel">
          <div class="panel-wrapper" id="module-workspace-content"></div>
        </div>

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

        <div id="admin-view" class="view-panel">
          <div class="panel-wrapper" style="max-width: 1220px;">
            <div id="admin-login-box" class="admin-card" style="max-width: 420px; margin: 20px auto;">
              <h2><i class="fa-solid fa-user-shield"></i> Yönetici Girişi</h2>
              <div class="java-field" style="margin-bottom: 12px;">
                <label class="java-label">Admin Kullanıcı Adı (TC)</label>
                <input type="text" id="admin-user" class="java-input" inputmode="numeric" placeholder="11 haneli T.C. Kimlik No" />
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

            <div id="admin-dashboard" style="display: none; flex-direction: column; gap: 14px;">
              <div class="admin-top-bar">
                <div>
                  <h2 style="font-size: 17px; font-weight: 900; display: flex; align-items: center; gap: 8px;"><i class="fa-solid fa-shield-halved" style="color:#fbbf24;"></i> YÖNETİCİ KONTROL MERKEZİ</h2>
                  <p style="font-size: 12px; color:#cbd5e1; margin-top: 2px;">Profil, PIN, tanımlar, personel/araç ve duyuru yönetimini sekmeler üzerinden düzenleyin.</p>
                </div>
                <div style="display:flex; gap:8px; flex-wrap:wrap; align-items:center;">
                  <span class="admin-timeout-pill" id="admin-auto-logout-timer" title="2 dakika işlem yapılmazsa otomatik çıkış yapılır"><i class="fa-solid fa-hourglass-half"></i> 02:00</span>
                  <button type="button" class="j-btn j-btn-light j-btn-sm" onclick="syncAllFromSheet(true)"><i class="fa-solid fa-rotate"></i> Sheet Senkron</button>
                  <button type="button" class="j-btn j-btn-dark j-btn-sm" onclick="logoutAdmin()"><i class="fa-solid fa-power-off"></i> Çıkış Yap</button>
                </div>
              </div>

              <div class="admin-kpi-grid">
                <div class="admin-kpi-box"><small>Aktif Personel</small><strong id="admin-kpi-personnel">0</strong></div>
                <div class="admin-kpi-box" style="border-left-color:#2563eb;"><small>Kayıtlı Araç</small><strong id="admin-kpi-vehicles">0</strong></div>
                <div class="admin-kpi-box" style="border-left-color:#d97706;"><small>Özel Sekme</small><strong id="admin-kpi-tabs">0</strong></div>
                <div class="admin-kpi-box" style="border-left-color:#16a34a;"><small>Duyuru / Log</small><strong id="admin-kpi-ann-logs">0 / 0</strong></div>
              </div>

              <div class="admin-tab-bar" role="tablist">
                <button type="button" class="admin-tab-btn active" data-admin-tab="security" onclick="switchAdminTab('security', this)"><i class="fa-solid fa-shield-keyhole"></i> Genel & Güvenlik</button>
                <button type="button" class="admin-tab-btn" data-admin-tab="definitions" onclick="switchAdminTab('definitions', this)"><i class="fa-solid fa-sliders"></i> Tanımlar & Menüler</button>
                <button type="button" class="admin-tab-btn" data-admin-tab="roster" onclick="switchAdminTab('roster', this)"><i class="fa-solid fa-users-gear"></i> Personel & Araçlar</button>
                <button type="button" class="admin-tab-btn" data-admin-tab="comms" onclick="switchAdminTab('comms', this)"><i class="fa-solid fa-bullhorn"></i> Duyuru & Loglar</button>
              </div>

              <div class="admin-tab-panel active" id="admin-tab-security">
                <div class="admin-card">
                  <h2><i class="fa-solid fa-id-card-clip"></i> Yönetici Bilgileri & Profil Güncelleme</h2>
                  <div class="info-grid" style="margin-bottom: 14px;">
                    <div class="info-box"><small>Yönetici Adı / Ünvan</small><strong id="admin-info-name">Murat ORTAÇ - Vardiya Amiri</strong></div>
                    <div class="info-box"><small>Admin Kullanıcı TC</small><strong id="admin-info-tc">•••••••••••</strong></div>
                    <div class="info-box"><small>Admin Şifresi</small><strong>•••••• (F12 Korumalı)</strong></div>
                    <div class="info-box"><small>Telefon / E-Posta</small><strong id="admin-info-contact">05323943946</strong></div>
                  </div>
                  <div class="java-form-grid">
                    <div class="java-field">
                      <label class="java-label">Yeni Admin Şifresi</label>
                      <input type="password" id="admin-new-pass-input" class="java-input" placeholder="Yeni şifre (boş bırakılırsa değişmez)" />
                    </div>
                    <div class="java-field">
                      <label class="java-label">Yönetici Telefon Numarası</label>
                      <input type="text" id="admin-new-phone-input" class="java-input" placeholder="0532 394 39 46" />
                    </div>
                  </div>
                  <div class="btn-row-java">
                    <button type="button" class="j-btn j-btn-green" onclick="updateAdminProfile()"><i class="fa-solid fa-floppy-disk"></i> Şifre ve Telefonu Güncelle</button>
                  </div>
                </div>

                <div class="admin-subgrid-2">
                  <div class="admin-card">
                    <h2><i class="fa-solid fa-key"></i> Giriş Durumu & Ortak Şifre</h2>
                    <div class="status-btn-group">
                      <button type="button" id="btn-set-active" class="status-btn active-mode" onclick="setPortalLockState(true)"><i class="fa-solid fa-shield-check"></i> AKTİF (Şifre & T.C. Zorunlu)</button>
                      <button type="button" id="btn-set-passive" class="status-btn passive-mode" onclick="setPortalLockState(false)"><i class="fa-solid fa-door-open"></i> PASİF (Herkese Açık)</button>
                    </div>
                    <p id="lock-status-text" style="font-size: 12.5px; font-weight: 800; margin-bottom: 14px;">Mevcut Durum: Yükleniyor...</p>
                    <div class="java-field">
                      <label class="java-label">Ortak Kullanıcı Giriş Şifresi</label>
                      <div style="display: flex; gap: 8px;">
                        <input type="password" id="site-password-setting" class="java-input" placeholder="Yeni ortak şifre" />
                        <button type="button" class="j-btn j-btn-green" onclick="saveSitePassword()"><i class="fa-solid fa-floppy-disk"></i> Kaydet</button>
                      </div>
                    </div>
                    <p id="settings-saved-msg" style="color: #16a34a; font-size: 12.5px; font-weight: 800; display: none; margin-top: 10px;"><i class="fa-solid fa-circle-check"></i> Ayarlar Google Sheet ile senkronize edildi!</p>
                  </div>

                  <div class="admin-card">
                    <h2><i class="fa-solid fa-lock-open"></i> Vardiya Bazlı İşlem & Çıktı Şifreleri</h2>
                    <div class="java-form-grid">
                      <div class="java-field"><label class="java-label">A Vardiyası Şifresi</label><input type="password" id="shift-pin-A" class="java-input" placeholder="Örn: 394393" /></div>
                      <div class="java-field"><label class="java-label">B Vardiyası Şifresi</label><input type="password" id="shift-pin-B" class="java-input" placeholder="Örn: 394394" /></div>
                      <div class="java-field"><label class="java-label">C Vardiyası Şifresi</label><input type="password" id="shift-pin-C" class="java-input" placeholder="Örn: 394395" /></div>
                      <div class="java-field"><label class="java-label">D Vardiyası Şifresi</label><input type="password" id="shift-pin-D" class="java-input" placeholder="Örn: 394396" /></div>
                    </div>
                    <div class="btn-row-java">
                      <button type="button" class="j-btn j-btn-amber" onclick="saveShiftPins()"><i class="fa-solid fa-key"></i> Vardiya Şifrelerini Kaydet</button>
                    </div>
                  </div>
                </div>
              </div>

              <div class="admin-tab-panel" id="admin-tab-definitions">
                <div class="admin-card">
                  <h2><i class="fa-solid fa-table-columns"></i> Tüm Sekmelerin Tanım, Sütun & Değer Yönetimi</h2>
                  <p style="font-size:12px;color:#64748b;margin-bottom:12px;">Seçtiğiniz sekmenin sütunlarını/alanlarını ekleyebilir, değiştirebilir, silebilir ve doğrudan Sheet'e kaydedebilirsiniz.</p>
                  <div class="java-form-grid" style="margin-bottom:12px;">
                    <div class="java-field">
                      <label class="java-label">Sekme / Modül Seçimi</label>
                      <select id="admin-schema-module-select" class="java-select" onchange="renderAdminSchemaManager()"></select>
                    </div>
                    <div class="java-field">
                      <label class="java-label">Yeni Sütun / Alan Adı</label>
                      <div class="java-input-group">
                        <input type="text" id="admin-schema-new-col" class="java-input" placeholder="Örn: ÖNCELİK, KOORDİNAT, NOT" />
                        <button type="button" class="j-btn j-btn-blue j-btn-sm" onclick="addSchemaColumnToModule()"><i class="fa-solid fa-plus"></i> Ekle</button>
                      </div>
                    </div>
                  </div>
                  <div class="data-table-wrap">
                    <table class="records-table">
                      <thead><tr><th>#</th><th>Sütun / Alan Adı</th><th>Tip</th><th>Değer / Seçenekler</th><th>İşlemler</th></tr></thead>
                      <tbody id="admin-schema-tbody"></tbody>
                    </table>
                  </div>
                  <div class="btn-row-java">
                    <button type="button" class="j-btn j-btn-green" onclick="saveModuleSchemaToSheet()"><i class="fa-solid fa-floppy-disk"></i> Sekme Yapısını Kaydet</button>
                    <button type="button" class="j-btn j-btn-light" onclick="resetModuleSchemaToDefault()"><i class="fa-solid fa-rotate-left"></i> Varsayılana Dön</button>
                  </div>
                </div>

                <div class="admin-card">
                  <h2><i class="fa-solid fa-phone-volume"></i> Acil Durum Telefonları Yönetimi</h2>
                  <input type="hidden" id="edit-emergency-index" value="" />
                  <div class="java-form-grid" style="margin-bottom: 12px;">
                    <div class="java-field"><label class="java-label">Birim / Hat Adı</label><input type="text" id="em-label-input" class="java-input" placeholder="Örn: AOSB İHBAR HATTI" /></div>
                    <div class="java-field"><label class="java-label">Telefon Numarası</label><input type="text" id="em-phone-input" class="java-input" placeholder="0322 394 39 46" /></div>
                    <div class="java-field"><label class="java-label">İkon (Emoji)</label><input type="text" id="em-icon-input" class="java-input" placeholder="🚨" /></div>
                    <div class="java-field">
                      <label class="java-label">Renk Sınıfı</label>
                      <select id="em-color-input" class="java-select">
                        <option value="btn-ihbar">Kırmızı (İhbar)</option>
                        <option value="btn-itfaiye">Amber (İtfaiye)</option>
                        <option value="btn-elektrik">Mavi (Elektrik)</option>
                        <option value="btn-dogalgaz">Yeşil (Doğalgaz)</option>
                        <option value="btn-aksa">Turuncu (AKSA)</option>
                        <option value="btn-afad">Koyu Turuncu (AFAD)</option>
                        <option value="btn-jandarma">Lacivert (Jandarma)</option>
                        <option value="btn-otoyol">Çivit (Otoyol)</option>
                        <option value="btn-osgb">Teal (OSGB)</option>
                        <option value="btn-altyapi">Camgöbeği (Altyapı)</option>
                        <option value="btn-kepce">Gri (Kepçe)</option>
                        <option value="btn-fatih">Mor (Birim)</option>
                        <option value="btn-Mrtortc">Koyu Gri (Amir)</option>
                      </select>
                    </div>
                  </div>
                  <div class="btn-row-java">
                    <button type="button" class="j-btn j-btn-green" onclick="saveEmergencyPhone()"><i class="fa-solid fa-plus"></i> Numara Kaydet</button>
                    <button type="button" class="j-btn j-btn-light" onclick="resetEmergencyForm()">Temizle</button>
                  </div>
                  <div class="data-table-wrap" style="margin-top: 12px;">
                    <table class="records-table">
                      <thead><tr><th>#</th><th>Hat</th><th>Numara</th><th>Renk</th><th>İşlemler</th></tr></thead>
                      <tbody id="admin-emergency-tbody"></tbody>
                    </table>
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
                  <h2><i class="fa-solid fa-book-open"></i> Site Tanımları Rehberi & Google Sheet (<code>tanimlar</code>) Senkronu</h2>
                  <details style="margin-bottom: 12px; background:#f8fafc; border:1px solid #cbd5e1; border-radius:12px; padding:10px 14px;">
                    <summary style="font-size:12.5px; font-weight:800; color:#0f172a; cursor:pointer;">Sekme Bazlı <code>tanimlar</code> Anahtar Rehberini Göster</summary>
                    <div class="data-table-wrap" style="margin-top: 10px;">
                      <table class="records-table">
                        <thead><tr><th>Sekme</th><th><code>tanimlar</code> Anahtarı / Alanı</th><th>Açıklama</th></tr></thead>
                        <tbody>
                          <tr><td><strong>EKİPMANLAR</strong></td><td><code>dolaplar</code></td><td>KUPA İÇİ, SOL ÖN ... ARAÇ ÜSTÜ dolap listesi</td></tr>
                          <tr><td><strong>ACİL DURUM TELEFONLARI</strong></td><td><code>acil_telefonlar</code></td><td>Birim adı, numara, emoji ve renk sınıfı</td></tr>
                          <tr><td><strong>HİDRANT</strong></td><td><code>hidrant_bolgeler</code>, <code>hidrant_durumlar</code>, <code>hidrant_basinc</code>, <code>hidrant_markalar</code></td><td>Bölge, durum, basınç ve marka seçenekleri</td></tr>
                          <tr><td><strong>YSC</strong></td><td><code>ysc_birimler</code>, <code>ysc_turler</code>, <code>ysc_kg</code></td><td>Birim, tüp türü ve kg seçenekleri</td></tr>
                          <tr><td><strong>GÜNLÜK LOG</strong></td><td><code>olay_turleri</code></td><td>Vukuat / olay türü listesi</td></tr>
                          <tr><td><strong>EĞİTİMLER</strong></td><td><code>egitim_durumlari</code>, <code>egitim_max_dk</code></td><td>Eğitim durumları ve süre sınırı (varsayılan 45)</td></tr>
                          <tr><td><strong>GENEL / VARDİYA</strong></td><td><code>vardiya_sifreleri</code>, <code>amir_telefon</code>, <code>site_baslik</code></td><td>A/B/C/D işlem PIN'leri, direkt arama hattı ve başlık</td></tr>
                        </tbody>
                      </table>
                    </div>
                  </details>
                  <div class="java-form-grid">
                    <div class="java-field"><label class="java-label">Tanım Anahtarı (Sheet: tanimlar)</label><input type="text" id="def-key-input" class="java-input" placeholder="Örn: olay_turleri" /></div>
                    <div class="java-field"><label class="java-label">Değer (Virgülle veya JSON)</label><input type="text" id="def-val-input" class="java-input" placeholder="Örn: YANGIN, TATBİKAT, DİĞER" /></div>
                  </div>
                  <div class="btn-row-java">
                    <button type="button" class="j-btn j-btn-dark" onclick="saveDefinitionEntry()"><i class="fa-solid fa-cloud-arrow-up"></i> Tanımı Sheet'e Kaydet</button>
                  </div>
                  <div class="data-table-wrap" style="margin-top: 12px;">
                    <table class="records-table">
                      <thead><tr><th>Anahtar</th><th>Değer</th><th>İşlem</th></tr></thead>
                      <tbody id="admin-definitions-tbody"></tbody>
                    </table>
                  </div>
                </div>
              </div>

              <div class="admin-tab-panel" id="admin-tab-roster">
                <div class="admin-card">
                  <h2><i class="fa-solid fa-users-gear"></i> Personel Özlük Bilgileri & Sekme Görme Yetkileri (A / B / C / D)</h2>
                  <details style="margin-bottom: 14px; background:#f8fafc; border:1px solid #cbd5e1; border-radius:12px; padding:12px 14px;">
                    <summary style="font-size:13px; font-weight:800; color:#0f172a; cursor:pointer;"><i class="fa-solid fa-user-plus" style="color:var(--fire-red);"></i> Yeni Personel Ekleme Formunu Aç / Kapat</summary>
                    <div class="java-form-grid" style="margin-top: 12px; margin-bottom: 12px;">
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
                  </details>

                  <div class="admin-inline-filter">
                    <input type="text" id="admin-pers-search" class="java-input" placeholder="Ad soyad, T.C. veya görev ile ara..." oninput="renderAdminPersonnelTable()" />
                    <select id="admin-pers-shift-filter" class="java-select" onchange="renderAdminPersonnelTable()">
                      <option value="">Tüm Vardiyalar</option>
                      <option value="A">A Vardiyası</option>
                      <option value="B">B Vardiyası</option>
                      <option value="C">C Vardiyası</option>
                      <option value="D">D Vardiyası</option>
                    </select>
                    <button type="button" class="j-btn j-btn-light" onclick="document.getElementById('admin-pers-search').value='';document.getElementById('admin-pers-shift-filter').value='';renderAdminPersonnelTable();">Sıfırla</button>
                  </div>

                  <div class="data-table-wrap">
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
              </div>

              <div class="admin-tab-panel" id="admin-tab-comms">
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
      </div>
    </main>
  </div>
  <div id="print-export-stage" style="display:none;"></div>
  <script>
    const APPS_SCRIPT_URL = "https://script.google.com/macros/s/AKfycbxNd9D1CpzPdLT6kSJY0WBap2R4ezeb62CXGB6jYmE-rxhoo34tVb3MhWIC4NmLY2HxoQ/exec";
    const GUEST_PORTAL_URL = "https://personelegitmeni-coder.github.io/misafir/";
    const SESSION_TTL_MS = 8 * 60 * 60 * 1000;
    const ADMIN_IDLE_TIMEOUT_MS = 2 * 60 * 1000;
    const SHIFTS = ["A", "B", "C", "D"];
    const DEFAULT_CABINETS = [
      "KUPA İÇİ", "SOL ÖN", "SOL ORTA", "SOL ALT", "SOL ARKA",
      "POMPA KISMI", "SAĞ ARKA", "SAĞ ALT", "SAĞ ORTA", "SAĞ ÖN", "ARAÇ ÜSTÜ"
    ];

    const DEFAULT_EMERGENCY_PHONES = [
      { label: "AOSB İHBAR HATTI: 0322 394 39 46", phone: "03223943946", icon: "🚨", color: "btn-ihbar" },
      { label: "İTFAİYE VARDİYA TEL: 0552 981 63 99", phone: "05529816399", icon: "👨‍🚒", color: "btn-itfaiye" },
      { label: "ELEKTRİK VARDİYA TEL: 0533 418 14 02", phone: "05334181402", icon: "⚡", color: "btn-elektrik" },
      { label: "DOĞALGAZ VARDİYA TEL: 0501 745 11 69", phone: "05017451169", icon: "🔥", color: "btn-dogalgaz" },
      { label: "AKSA DOĞALGAZ: 0322 394 48 28", phone: "03223944828", icon: "🔥", color: "btn-aksa" },
      { label: "AFAD: 0322 394 36 74", phone: "03223943674", icon: "🟧", color: "btn-afad" },
      { label: "Suluca Jandarma Karakolu: 0322 355 31 60", phone: "03223553160", icon: "🚓", color: "btn-jandarma" },
      { label: "AOSB Otoyol Jandarma: 0322 323 29 22", phone: "03223232922", icon: "🚔", color: "btn-otoyol" },
      { label: "Çukurova OSGB: 0322 550 05 55", phone: "03225500555", icon: "🦺", color: "btn-osgb" },
      { label: "AOSB ALT YAPI BİRİMİ ABDULLAH S.: 0530 475 90 41", phone: "05304759041", icon: "🛠️", color: "btn-altyapi" },
      { label: "AOSB KEPÇE RAMAZAN K.: 0530 487 14 33", phone: "05304871433", icon: "🚜", color: "btn-kepce" },
      { label: "AOSB FATİH B.: 0552 776 58 84", phone: "05527765884", icon: "👤", color: "btn-fatih" },
      { label: "Murat Amir: 0532 394 39 46", phone: "05323943946", icon: "👨‍🚒", color: "btn-Mrtortc" }
    ];

    const PERSONNEL_PROFILE_COLUMNS = [
      "TC KİMLİK NO", "ADI SOYADI", "VARDİYA", "TELEFONU", "KAN GRUBU", "ADRESİ",
      "YAKINI AD SOYAD", "YAKINI TELEFON", "NOMEX BEDEN ÖLÇÜSÜ", "NOMEX BOT NUMARASI",
      "AYAKKABI NUMARASI", "EHLİYET", "PANTOLON BEDENİ", "MONT BEDENİ", "TİŞÖRT BEDENİ",
      "İLK YARDIMCI KART GEÇERLLİLİK TARİHİ", "GÖREVİ", "EN SON MEZUN OLDUĞU OKUL", "AÇIKLAMA"
    ];

    const BUILTIN_TABS = [
      "ANA EKRAN", "FİRMALAR", "GÜNLÜK LOG", "HİDRANT", "YSC", "EKİPMANLAR",
      "EĞİTİMLER", "SUNUMLAR", "ARAÇ ARIZALARI", "DUYURULAR", "ACİL DURUM TELEFONLARI"
    ];

    const baseMenuItems = [
      { key: "ANA EKRAN", title: "ANA EKRAN", isHome: true, icon: "fa-fire-flame-curved" },
      { key: "FİRMALAR", title: "FİRMALAR", moduleKey: "Firmalar", icon: "fa-building", desc: "Tüm vardiyalarda ortak firma kayıtları ve harita konumları", accent: "#dc2626", soft: "#fef2f2" },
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
        sharedPassword: "",
        adminTc: "",
        adminPass: "",
        adminName: "Murat ORTAÇ - Vardiya Amiri",
        adminPhone: "05323943946",
        adminEmail: "personelegitmeni@gmail.com",
        shiftPins: { A: "394393", B: "394394", C: "394395", D: "394396" },
        cabinets: DEFAULT_CABINETS.slice(),
        emergencyPhones: DEFAULT_EMERGENCY_PHONES.slice(),
        maxTrainingMinutes: 45
      },
      definitions: {},
      personnel: [],
      customTabs: [],
      vehicles: [],
      logs: [],
      announcements: [],
      modules: { Firmalar: [], Gunluk_Log: [], Hidrant: [], YSC: [], Egitimler: [], Ekipmanlar: [], Sunumlar: [], Arac_Arizalari: [] }
    };

    let currentSessionUser = { tc: "", name: "Misafir", shift: "A", role: "USER", allowedTabs: ["ALL"] };
    let isAdminAuthenticated = false;
    let activeAdminTab = "security";
    let activeModuleKey = null;
    let activeCustomTabObj = null;
    let editingRecordRowIndex = null;
    let pendingPinCallback = null;
    let pendingPinTargetShift = null;
    let selectedAnnouncementImageBase64 = "";
    let bannerCountdownInterval = null;
    let navigationHistory = [{ type: "tab", key: "ANA EKRAN" }];
    let isGoingBack = false;
    let isBootstrapping = false;
    let lastAutoFilledCompanyAddress = "";
    let lastMatchedCompanyName = "";
    let hydrantMapInstance = null;
    let hydrantMarkersLayer = null;
    let hydrantUserLayer = null;
    let hydrantMarkersByRow = {};
    let hydrantResizeObserver = null;
    let activeHydrantStatusFilter = "ALL";
    let userCurrentCoords = null;

    let adminIdleDeadline = 0;
    let adminIdleInterval = null;

    let pickerMapInstance = null;
    let pickerMarkerInstance = null;
    let pickerTargetInputId = null;
    let pickerCurrentCoords = { lat: 37.0715, lng: 35.4210 };

    function isAdminUser() {
      return isAdminAuthenticated || currentSessionUser.role === "ADMIN" || (state.settings.adminTc && currentSessionUser.tc === state.settings.adminTc);
    }
    function normalizeShift(val) { const s = String(val || "A").toUpperCase().replace("VARDİYASI", "").replace("VARDİYA", "").trim(); return SHIFTS.includes(s) ? s : "A"; }
    function normalizeShiftOrAll(val) {
      const s = String(val || "TÜMÜ").toUpperCase().replace("VARDİYASI", "").replace("VARDİYA", "").trim();
      if (s === "TÜMÜ" || s === "ALL" || s === "HEPSİ") return "TÜMÜ";
      return SHIFTS.includes(s) ? s : "TÜMÜ";
    }

    function showWelcomeToast(name, shift, isAdmin) {
      const toast = document.getElementById("login-welcome-toast");
      const text = document.getElementById("login-welcome-text");
      if (!toast || !text) return;
      text.innerText = `Hoş geldiniz, ${name} (${isAdmin ? "ADMIN • TÜM VARDİYALAR" : shift + " Vardiyası"})`;
      toast.classList.add("show");
      setTimeout(() => toast.classList.remove("show"), 4500);
    }

    function applyPhoneAndCommanderUI() {
      const phoneRaw = String(state.settings.adminPhone || "05323943946").replace(/\D/g, "") || "05323943946";
      const formatted = phoneRaw.replace(/(\d{4})(\d{3})(\d{2})(\d{2})/, "$1 $2 $3 $4");
      const sidebarCall = document.getElementById("sidebar-amir-call-link");
      const homeCall = document.getElementById("home-amir-call-link");
      const homeSub = document.getElementById("home-amir-call-sub");
      const cmdName = document.getElementById("hero-commander-name");
      if (sidebarCall) sidebarCall.href = `tel:${phoneRaw}`;
      if (homeCall) homeCall.href = `tel:${phoneRaw}`;
      if (homeSub) homeSub.innerText = `${formatted} • Vardiya Amiri`;
      if (cmdName) cmdName.innerText = (state.settings.adminName || "Murat ORTAÇ").split("-")[0].trim();
    }

    function applyShiftUI() {
      const adminMode = isAdminUser();
      const topSel = document.getElementById("topbar-shift-select");
      if (topSel) { topSel.value = activeShift; topSel.disabled = !adminMode; }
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
        if (currentSessionUser.tc || (displayName && displayName !== "Misafir")) { pillName.innerText = `${displayName} (${activeShift})`; pill.style.display = "inline-flex"; }
        else { pill.style.display = "none"; }
      }
      applyPhoneAndCommanderUI();
    }

    function changeActiveShift(newShift) {
      if (!isAdminUser()) return;
      activeShift = normalizeShift(newShift);
      currentSessionUser.shift = activeShift;
      sessionStorage.setItem("portal_session_shift", activeShift);
      const saved8h = getValidSavedSession();
      if (saved8h) { saved8h.shift = activeShift; localStorage.setItem("portal_8h_session", JSON.stringify(saved8h)); }
      applyShiftUI();
      if (activeModuleKey && editingRecordRowIndex === null) renderModuleWorkspace(activeModuleKey);
      renderAnnouncementsFeed();
    }

    function formatDateTR(d) { const date = d instanceof Date ? d : new Date(d || Date.now()); return isNaN(date.getTime()) ? "01.01.2026" : `${String(date.getDate()).padStart(2, "0")}.${String(date.getMonth() + 1).padStart(2, "0")}.${date.getFullYear()}`; }
    function formatTimeTR(d) { const date = d instanceof Date ? d : new Date(d || Date.now()); return isNaN(date.getTime()) ? "10:10" : `${String(date.getHours()).padStart(2, "0")}:${String(date.getMinutes()).padStart(2, "0")}`; }
    function getDayKeyTR(d) { const date = d instanceof Date ? d : new Date(d || Date.now()); return `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, "0")}-${String(date.getDate()).padStart(2, "0")}`; }
    function normalizeDateInput(val) {
      if (!val) return formatDateTR(new Date());
      if (val instanceof Date) return formatDateTR(val);
      const s = String(val).trim();
      if (/T\d{2}:\d{2}/.test(s) && (s.endsWith("Z") || /[+-]\d{2}:\d{2}$/.test(s))) {
        const dt = new Date(s);
        if (!isNaN(dt.getTime())) return formatDateTR(dt);
      }
      const mIso = s.match(/^(\d{4})-(\d{1,2})-(\d{1,2})/);
      if (mIso) return `${String(mIso[3]).padStart(2, "0")}.${String(mIso[2]).padStart(2, "0")}.${mIso[1]}`;
      const mDmy = s.match(/^(\d{1,2})\.(\d{1,2})\.(\d{4})/);
      if (mDmy) return `${String(mDmy[1]).padStart(2, "0")}.${String(mDmy[2]).padStart(2, "0")}.${mDmy[3]}`;
      return s;
    }
    function toIsoDateInput(dmyStr) { const m = normalizeDateInput(dmyStr).match(/^(\d{1,2})\.(\d{1,2})\.(\d{4})$/); return m ? `${m[3]}-${String(m[2]).padStart(2, "0")}-${String(m[1]).padStart(2, "0")}` : ""; }
    function normalizeTimeInput(val) { if (!val) return formatTimeTR(new Date()); const m = String(val).trim().match(/(\d{1,2}):(\d{2})/); return m ? `${String(m[1]).padStart(2, "0")}:${m[2]}` : String(val).trim(); }
    function isDateColumnName(colName) { return String(colName || "").toUpperCase().includes("TARİH"); }
    function isTimeColumnName(colName) { const u = String(colName || "").toUpperCase(); return u === "SAAT" || u.endsWith(" SAATİ") || u.includes("SAATİ"); }
    function escapeHtml(str) { return String(str ?? "").replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;").replace(/"/g, "&quot;").replace(/'/g, "&#039;"); }
    function normalizeTrCompare(str) { return String(str || "").replace(/İ/g, "i").replace(/I/g, "ı").replace(/Ş/g, "ş").replace(/Ğ/g, "ğ").replace(/Ü/g, "ü").replace(/Ö/g, "ö").replace(/Ç/g, "ç").toLowerCase().trim().replace(/\s+/g, " "); }
    function isPersonHidden(p) { if (!p) return false; if (p.gizli === true || p.gizli === 1 || String(p.gizli || "").toUpperCase() === "GİZLİ" || String(p.gizli || "").toUpperCase() === "EVET") return true; return String(p.durum || "").toUpperCase() === "GİZLİ"; }

    function getLoggedInPersonnelName() {
      const sessionTc = String(currentSessionUser.tc || "").replace(/\D/g, "").trim();
      if (sessionTc) {
        const matched = (state.personnel || []).find(
          p => String(p.tc || "").replace(/\D/g, "").trim() === sessionTc
        );
        if (matched && matched.adSoyad) return String(matched.adSoyad).trim();
      }
      const nm = String(currentSessionUser.name || "").trim();
      if (nm && nm !== "Misafir") return nm;
      return "";
    }

    function parseDefinitionList(key, fallbackArr) {
      const raw = state.definitions && state.definitions[key];
      if (!raw) return fallbackArr;
      if (Array.isArray(raw)) return raw.filter(Boolean);
      const s = String(raw).trim();
      if (s.startsWith("[")) {
        try { const arr = JSON.parse(s); if (Array.isArray(arr)) return arr.filter(Boolean); } catch (e) {}
      }
      return s.split(",").map(x => x.trim()).filter(Boolean);
    }

    function applyDefinitionsToState() {
      const defs = state.definitions || {};
      const cabs = parseDefinitionList("dolaplar", null);
      if (cabs && cabs.length) state.settings.cabinets = cabs;
      if (defs.amir_telefon) state.settings.adminPhone = String(defs.amir_telefon).trim();
      if (defs.egitim_max_dk) {
        const n = parseInt(defs.egitim_max_dk, 10);
        if (!isNaN(n) && n > 0) state.settings.maxTrainingMinutes = n;
      }
      if (defs.vardiya_sifreleri) {
        try {
          const parsed = typeof defs.vardiya_sifreleri === "string" ? JSON.parse(defs.vardiya_sifreleri) : defs.vardiya_sifreleri;
          if (parsed && typeof parsed === "object") state.settings.shiftPins = Object.assign({}, state.settings.shiftPins, parsed);
        } catch (e) {}
      }
      if (defs.acil_telefonlar) {
        try {
          const parsed = typeof defs.acil_telefonlar === "string" ? JSON.parse(defs.acil_telefonlar) : defs.acil_telefonlar;
          if (Array.isArray(parsed) && parsed.length) state.settings.emergencyPhones = parsed;
        } catch (e) {}
      }
      const bolgeler = parseDefinitionList("hidrant_bolgeler", null);
      const durumlar = parseDefinitionList("hidrant_durumlar", null);
      const basinc = parseDefinitionList("hidrant_basinc", null);
      const markalar = parseDefinitionList("hidrant_markalar", null);
      MODULE_CONFIGS.Hidrant.fields.forEach(f => {
        if (f.id === "BÖLGE" && bolgeler) f.options = bolgeler;
        if (f.id === "DURUM" && durumlar) f.options = durumlar;
        if (f.id === "BASINC" && basinc) f.options = basinc;
        if (f.id === "MARKA" && markalar) f.options = markalar;
      });
      const yscBir = parseDefinitionList("ysc_birimler", null);
      const yscTur = parseDefinitionList("ysc_turler", null);
      const yscKg = parseDefinitionList("ysc_kg", null);
      MODULE_CONFIGS.YSC.fields.forEach(f => {
        if (f.id === "BİRİM" && yscBir) f.options = yscBir;
        if (f.id === "TÜR" && yscTur) f.options = yscTur;
        if (f.id === "KG" && yscKg) f.options = yscKg;
      });
      const olaylar = parseDefinitionList("olay_turleri", null);
      if (olaylar) {
        const f = MODULE_CONFIGS.Gunluk_Log.fields.find(x => x.id === "OLAY TÜRÜ");
        if (f) f.options = olaylar;
      }
      const egtDurum = parseDefinitionList("egitim_durumlari", null);
      if (egtDurum) {
        const f = MODULE_CONFIGS.Egitimler.fields.find(x => x.id === "DURUM");
        if (f) f.options = egtDurum;
      }
      const ekpDolap = MODULE_CONFIGS.Ekipmanlar.fields.find(x => x.id === "DOLAP");
      if (ekpDolap) ekpDolap.options = (state.settings.cabinets && state.settings.cabinets.length) ? state.settings.cabinets.slice() : DEFAULT_CABINETS.slice();

      if (defs.module_schemas) {
        try {
          const parsedSchemas = typeof defs.module_schemas === "string" ? JSON.parse(defs.module_schemas) : defs.module_schemas;
          if (parsedSchemas && typeof parsedSchemas === "object") {
            Object.keys(parsedSchemas).forEach(modKey => {
              const cfg = MODULE_CONFIGS[modKey];
              const sc = parsedSchemas[modKey];
              if (!cfg || !sc) return;
              if (Array.isArray(sc.columns) && sc.columns.length) cfg.columns = sc.columns.slice();
              if (Array.isArray(sc.fields) && sc.fields.length) {
                const existingMap = {};
                cfg.fields.forEach(f => { existingMap[f.id] = f; });
                cfg.fields = sc.fields.map(sf => {
                  const base = existingMap[sf.id] || { id: sf.id, label: sf.label || sf.id, type: sf.type || "text" };
                  return Object.assign({}, base, {
                    label: sf.label || base.label || sf.id,
                    type: sf.type || base.type || "text",
                    options: Array.isArray(sf.options) ? sf.options.slice() : base.options,
                    required: sf.required !== undefined ? !!sf.required : !!base.required,
                    span2: sf.span2 !== undefined ? !!sf.span2 : !!base.span2
                  });
                });
              }
            });
          }
        } catch (e) {}
      }
    }

    function findRegisteredCompanyByName(queryName) {
      const q = normalizeTrCompare(queryName);
      if (!q) return null;
      const firms = state.modules.Firmalar || [];
      const exact = firms.find(f => normalizeTrCompare(f["FİRMA ADI"]) === q);
      if (exact) return exact;
      return firms.find(f => { const name = normalizeTrCompare(f["FİRMA ADI"]); return name && (name.includes(q) || (q.length >= 2 && name.startsWith(q)) || (q.length >= 4 && q.includes(name))); }) || null;
    }

    function handleGunlukLogPlaceInput() {
      const placeInput = document.getElementById("jf_OLAY_YER_");
      const addrInput = document.getElementById("jf_OLAY_YER__ADRES_");
      if (!placeInput || !addrInput) return;
      const matched = findRegisteredCompanyByName(placeInput.value);
      if (!matched) { lastMatchedCompanyName = ""; return; }
      const companyName = String(matched["FİRMA ADI"] || "").trim();
      const companyAddr = String(matched["ADRES"] || "").trim();
      const currentAddr = addrInput.value.trim();
      if (companyAddr && (!currentAddr || normalizeTrCompare(currentAddr) === normalizeTrCompare(lastAutoFilledCompanyAddress))) {
        addrInput.value = companyAddr;
        lastAutoFilledCompanyAddress = companyAddr;
      }
      if (companyName && normalizeTrCompare(placeInput.value) !== normalizeTrCompare(companyName)) lastMatchedCompanyName = companyName;
    }

    function handleTrainingDurationInput(el) {
      if (!el) return;
      const maxMin = Number(state.settings.maxTrainingMinutes || 45);
      let digits = String(el.value || "").replace(/\D/g, "");
      if (!digits) { el.value = ""; return; }
      let num = parseInt(digits, 10);
      if (num > maxMin) {
        num = maxMin;
        alert(`Eğitim süresi en fazla ${maxMin} dakika olabilir.`);
      }
      el.value = String(num);
    }

    function handleTrainingDurationBlur(el) {
      if (!el) return;
      const maxMin = Number(state.settings.maxTrainingMinutes || 45);
      const raw = String(el.value || "").trim();
      if (!raw) return;
      let num = parseInt(raw.replace(/\D/g, ""), 10);
      if (isNaN(num) || num < 1) num = 1;
      if (num > maxMin) num = maxMin;
      el.value = `${num} dk`;
    }

    function parseLatLng(konumStr) {
      if (!konumStr) return null;
      const matches = String(konumStr).trim().match(/-?\d+(?:[.,]\d+)?/g);
      if (!matches || matches.length < 2) return null;
      const lat = parseFloat(matches[0].replace(",", ".")), lng = parseFloat(matches[1].replace(",", "."));
      if (isNaN(lat) || isNaN(lng) || lat < -90 || lat > 90 || lng < -180 || lng > 180) return null;
      return { lat, lng };
    }
    function calculateDistanceKm(lat1, lon1, lat2, lon2) { const R = 6371, toRad = d => d * Math.PI / 180, dLat = toRad(lat2 - lat1), dLon = toRad(lon2 - lon1), a = Math.sin(dLat / 2) ** 2 + Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) * Math.sin(dLon / 2) ** 2; return R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a)); }
    function getCurrentDeviceCoords() { return new Promise((resolve, reject) => { if (!navigator.geolocation) { reject(new Error("Konum desteklenmiyor.")); return; } navigator.geolocation.getCurrentPosition(pos => resolve({ lat: pos.coords.latitude, lng: pos.coords.longitude }), err => reject(err), { enableHighAccuracy: true, timeout: 12000, maximumAge: 0 }); }); }
    async function fetchHydrantLocationToInput(inputId, btnEl, silentMode = false) {
      const inp = document.getElementById(inputId);
      const prevHtml = btnEl ? btnEl.innerHTML : "";
      if (btnEl) { btnEl.disabled = true; btnEl.innerHTML = `<i class="fa-solid fa-spinner fa-spin"></i> Alınıyor...`; }
      try {
        const coords = await getCurrentDeviceCoords();
        userCurrentCoords = coords;
        if (inp && (!silentMode || !inp.value.trim())) inp.value = `${coords.lat.toFixed(6)}, ${coords.lng.toFixed(6)}`;
        if (activeModuleKey === "Hidrant") initOrUpdateHydrantMap();
      } catch (e) { if (!silentMode) alert("Mevcut konum alınamadı."); }
      finally { if (btnEl) { btnEl.disabled = false; btnEl.innerHTML = prevHtml || `<i class="fa-solid fa-location-crosshairs"></i> Konum Çek`; } }
    }
    async function navigateFromCurrentLocationToCoords(destLat, destLng) {
      const dest = `${destLat},${destLng}`;
      try { const cur = userCurrentCoords || await getCurrentDeviceCoords(); window.open(`https://www.google.com/maps/dir/?api=1&origin=${encodeURIComponent(`${cur.lat},${cur.lng}`)}&destination=${encodeURIComponent(dest)}&travelmode=driving`, "_blank", "noopener,noreferrer"); }
      catch (e) { window.open(`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(dest)}&travelmode=driving`, "_blank", "noopener,noreferrer"); }
    }

    function openLocationPickerModal(inputId) {
      pickerTargetInputId = inputId;
      const inp = document.getElementById(inputId);
      const parsed = parseLatLng(inp ? inp.value : "");
      pickerCurrentCoords = parsed || userCurrentCoords || { lat: 37.0715, lng: 35.4210 };
      const coordsInp = document.getElementById("picker-coords-input");
      if (coordsInp) coordsInp.value = `${pickerCurrentCoords.lat.toFixed(6)}, ${pickerCurrentCoords.lng.toFixed(6)}`;
      document.getElementById("locationPickerModal").style.display = "flex";

      requestAnimationFrame(() => {
        if (typeof L === "undefined") return;
        const mapEl = document.getElementById("location-picker-map");
        if (!mapEl) return;
        if (!pickerMapInstance) {
          pickerMapInstance = L.map("location-picker-map").setView([pickerCurrentCoords.lat, pickerCurrentCoords.lng], 15);
          L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", { attribution: "&copy; OpenStreetMap" }).addTo(pickerMapInstance);
          pickerMarkerInstance = L.marker([pickerCurrentCoords.lat, pickerCurrentCoords.lng], { draggable: true }).addTo(pickerMapInstance);
          pickerMarkerInstance.on("dragend", () => {
            const p = pickerMarkerInstance.getLatLng();
            setPickerCoords(p.lat, p.lng, false);
          });
          pickerMapInstance.on("click", e => {
            setPickerCoords(e.latlng.lat, e.latlng.lng, true);
          });
        } else {
          setPickerCoords(pickerCurrentCoords.lat, pickerCurrentCoords.lng, true);
        }
        setTimeout(() => { if (pickerMapInstance) pickerMapInstance.invalidateSize(); }, 140);
      });
    }

    function setPickerCoords(lat, lng, moveMarker) {
      pickerCurrentCoords = { lat: Number(lat), lng: Number(lng) };
      const coordsInp = document.getElementById("picker-coords-input");
      if (coordsInp) coordsInp.value = `${pickerCurrentCoords.lat.toFixed(6)}, ${pickerCurrentCoords.lng.toFixed(6)}`;
      if (moveMarker && pickerMarkerInstance) pickerMarkerInstance.setLatLng([pickerCurrentCoords.lat, pickerCurrentCoords.lng]);
      if (pickerMapInstance) pickerMapInstance.panTo([pickerCurrentCoords.lat, pickerCurrentCoords.lng]);
    }

    function applyManualPickerCoordsInput() {
      const val = document.getElementById("picker-coords-input")?.value || "";
      const parsed = parseLatLng(val);
      if (!parsed) return;
      pickerCurrentCoords = parsed;
      if (pickerMarkerInstance) pickerMarkerInstance.setLatLng([parsed.lat, parsed.lng]);
      if (pickerMapInstance) pickerMapInstance.panTo([parsed.lat, parsed.lng]);
    }

    async function centerPickerOnCurrentGps() {
      try {
        const cur = await getCurrentDeviceCoords();
        userCurrentCoords = cur;
        setPickerCoords(cur.lat, cur.lng, true);
      } catch (e) {
        alert("GPS konumu alınamadı, imleci harita üzerinden manuel seçebilirsiniz.");
      }
    }

    function confirmPickedLocation() {
      if (pickerTargetInputId) {
        const inp = document.getElementById(pickerTargetInputId);
        if (inp) inp.value = `${pickerCurrentCoords.lat.toFixed(6)}, ${pickerCurrentCoords.lng.toFixed(6)}`;
      }
      closeLocationPickerModal();
      if (activeModuleKey === "Hidrant") initOrUpdateHydrantMap();
    }

    function closeLocationPickerModal() {
      document.getElementById("locationPickerModal").style.display = "none";
      pickerTargetInputId = null;
    }

    function normalizeExternalUrl(urlStr) { const raw = String(urlStr || "").trim(); if (!raw) return ""; if (/^https?:\/\//i.test(raw)) return raw; if (/^(www\.|[a-z0-9-]+\.[a-z]{2,})/i.test(raw)) return `https://${raw}`; return ""; }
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
      const customItems = (state.customTabs || []).filter(ct => String(ct.status || "AKTIF").toUpperCase() === "AKTIF" && ct.title && ct.url).map(ct => ({ key: "CUSTOM_" + ct.id, title: ct.title, isCustomTab: true, customTabObj: ct, icon: ct.icon || "fa-link", desc: ct.url, accent: "#2563eb", soft: "#eff6ff" }));
      return baseMenuItems.concat(customItems);
    }
    function getPermissionTabChoices() { return BUILTIN_TABS.concat((state.customTabs || []).map(ct => ct.title).filter(Boolean)); }
    function getActivePersonnelNames() {
      const adminMode = isAdminUser();
      return (state.personnel || []).filter(p => (p.durum || "AKTIF").toUpperCase() === "AKTIF" && !isPersonHidden(p) && (adminMode || normalizeShift(p.vardiya || "A") === activeShift)).map(p => p.adSoyad).filter(Boolean);
    }
    function getActiveVehiclePlates() { return (state.vehicles || []).filter(v => (v.durum || "AKTIF").toUpperCase() === "AKTIF").map(v => v.plaka).filter(Boolean); }
    function canUserAccessTab(tabKey, title) { if (isAdminUser()) return true; const allowed = currentSessionUser.allowedTabs || ["ALL"]; if (!allowed.length || allowed.includes("ALL")) return true; return allowed.includes(tabKey) || (title && allowed.includes(title)); }
    function hasBackend() { return typeof APPS_SCRIPT_URL === "string" && APPS_SCRIPT_URL.trim().startsWith("https://"); }

    async function apiGet(params) {
      const q = new URLSearchParams(Object.assign({}, params, { vardiya: activeShift, t: Date.now() })).toString();
      const res = await fetch(`${APPS_SCRIPT_URL}?${q}`, { method: "GET" });
      return await res.json();
    }
    async function apiPost(payload) {
      const enriched = Object.assign({}, payload, { vardiya: payload.vardiya || activeShift, sessionShift: activeShift, sessionTc: currentSessionUser.tc || "", sessionRole: isAdminUser() ? "ADMIN" : (currentSessionUser.role || "USER") });
      const res = await fetch(APPS_SCRIPT_URL, { method: "POST", headers: { "Content-Type": "text/plain;charset=utf-8" }, body: JSON.stringify(enriched) });
      return await res.json();
    }

    function applyServerData(data) {
      if (!data || !data.ok) return;
      if (data.settings) {
        const mergedPins = Object.assign({}, state.settings.shiftPins || {}, data.settings.shiftPins || {});
        state.settings = Object.assign({}, state.settings, data.settings, { shiftPins: mergedPins });
      }
      if (data.definitions && typeof data.definitions === "object") {
        state.definitions = Object.assign({}, state.definitions, data.definitions);
      }
      applyDefinitionsToState();
      if (Array.isArray(data.personnel)) state.personnel = data.personnel.map(p => Object.assign({}, p, { vardiya: normalizeShift(p.vardiya || "A"), gizli: isPersonHidden(p) }));
      if (Array.isArray(data.customTabs)) state.customTabs = data.customTabs;
      if (Array.isArray(data.vehicles)) state.vehicles = data.vehicles;
      if (Array.isArray(data.logs)) state.logs = data.logs;
      if (Array.isArray(data.announcements)) state.announcements = data.announcements;
      if (data.modules && typeof data.modules === "object") state.modules = Object.assign({}, state.modules, data.modules);
      applyShiftUI();
      renderMenu(); renderHomeCards(); renderEmergencyPhonesList(); renderAnnouncementsFeed();
      if (isAdminAuthenticated) renderAdminPanel();
      if (activeModuleKey && editingRecordRowIndex === null) renderModuleWorkspace(activeModuleKey);
    }

    async function syncAllFromSheet(showBannerIfNew) {
      const lbl = document.getElementById("sync-status-label");
      if (!hasBackend() || isBootstrapping) return;
      isBootstrapping = true;
      try {
        if (lbl) lbl.innerText = "Google Sheet Senkronize Ediliyor...";
        const data = await apiGet({ action: "bootstrap", vardiya: activeShift, tc: currentSessionUser.tc || "", role: isAdminUser() ? "ADMIN" : (currentSessionUser.role || "USER") });
        if (data && data.ok) {
          const activeKey = document.getElementById("current-page-title")?.getAttribute("data-active-key");
          applyServerData(data);
          if (activeKey && activeKey !== "ANA EKRAN" && activeKey !== "ADMIN") openTabByKey(activeKey, true);
          if (lbl) lbl.innerText = `Google Sheet Senkronize (${activeShift} Vardiya • ${formatTimeTR(new Date())})`;
          const visibleAnns = getVisibleAnnouncements();
          if (visibleAnns.length > 0) {
            const latest = visibleAnns[0], lastId = sessionStorage.getItem("portal_last_banner_id");
            if (showBannerIfNew || String(latest.id) !== String(lastId)) { sessionStorage.setItem("portal_last_banner_id", String(latest.id)); showTopAnnouncementBanner(latest); }
          }
        }
      } catch (e) { if (lbl) lbl.innerText = "Bağlantı Bekleniyor"; }
      finally { isBootstrapping = false; }
    }

    function getValidSavedSession() {
      try {
        const raw = localStorage.getItem("portal_8h_session"); if (!raw) return null;
        const parsed = JSON.parse(raw); if (!parsed || !parsed.tc || !parsed.loginAt || !parsed.dayKey) return null;
        const now = Date.now();
        if (parsed.dayKey !== getDayKeyTR(new Date(now)) || (now - Number(parsed.loginAt)) > SESSION_TTL_MS) { localStorage.removeItem("portal_8h_session"); return null; }
        return parsed;
      } catch (e) { return null; }
    }

    function persistSessionUser(userObj) {
      const sh = normalizeShift(userObj.shift || activeShift);
      activeShift = sh; currentSessionUser = Object.assign({}, userObj, { shift: sh });
      const now = Date.now();
      sessionStorage.setItem("portal_unlocked", "true"); sessionStorage.setItem("portal_session_shift", sh);
      sessionStorage.setItem("portal_session_tc", userObj.tc || ""); sessionStorage.setItem("portal_session_name", userObj.name || "");
      sessionStorage.setItem("portal_session_role", userObj.role || "USER"); sessionStorage.setItem("portal_session_tabs", JSON.stringify(userObj.allowedTabs || ["ALL"]));
      if (userObj.tc && String(userObj.tc).trim().length === 11) localStorage.setItem("portal_8h_session", JSON.stringify({ tc: String(userObj.tc).trim(), name: userObj.name || "", shift: sh, role: userObj.role || "USER", allowedTabs: userObj.allowedTabs || ["ALL"], loginAt: now, dayKey: getDayKeyTR(new Date(now)) }));
      applyShiftUI();
    }

    window.onload = async function() {
      startLiveClock();
      setupAdminIdleListeners();
      applyDefinitionsToState();
      const valid8h = getValidSavedSession();
      if (valid8h) {
        activeShift = normalizeShift(valid8h.shift || "A");
        currentSessionUser = { tc: valid8h.tc, name: valid8h.name || valid8h.tc, shift: activeShift, role: valid8h.role || "USER", allowedTabs: valid8h.allowedTabs || ["ALL"] };
        if (valid8h.role === "ADMIN") isAdminAuthenticated = true;
        sessionStorage.setItem("portal_unlocked", "true");
        document.getElementById("portal-lock-screen").style.display = "none";
      }
      applyShiftUI(); renderMenu(); renderHomeCards(); renderEmergencyPhonesList(); renderAdminNewPersonnelTabs(); openTabByKey("ANA EKRAN", true);
      await syncAllFromSheet(false);
      await checkInitialLockScreen();
    };

    function startLiveClock() {
      function tick() { const now = new Date(); document.getElementById("live-clock").innerText = `${String(now.getHours()).padStart(2, "0")}:${String(now.getMinutes()).padStart(2, "0")}:${String(now.getSeconds()).padStart(2, "0")}`; document.getElementById("live-date").innerText = formatDateTR(now); }
      tick(); setInterval(tick, 1000);
    }

    function setupAdminIdleListeners() {
      const resetFn = () => {
        if (isAdminAuthenticated) resetAdminIdleTimer();
      };
      ["pointerdown", "keydown", "wheel", "touchstart"].forEach(ev => {
        document.addEventListener(ev, resetFn, { passive: true });
      });
    }

    function resetAdminIdleTimer() {
      if (!isAdminAuthenticated) return;
      adminIdleDeadline = Date.now() + ADMIN_IDLE_TIMEOUT_MS;
      updateAdminIdleTimerBadge();
      if (!adminIdleInterval) {
        adminIdleInterval = setInterval(() => {
          if (!isAdminAuthenticated) {
            stopAdminIdleTimer();
            return;
          }
          const remMs = adminIdleDeadline - Date.now();
          if (remMs <= 0) {
            stopAdminIdleTimer();
            logoutAdmin(true);
            return;
          }
          updateAdminIdleTimerBadge(remMs);
        }, 1000);
      }
    }

    function updateAdminIdleTimerBadge(remMs = ADMIN_IDLE_TIMEOUT_MS) {
      const el = document.getElementById("admin-auto-logout-timer");
      if (!el) return;
      const sec = Math.max(0, Math.ceil(remMs / 1000));
      const mm = String(Math.floor(sec / 60)).padStart(2, "0");
      const ss = String(sec % 60).padStart(2, "0");
      el.innerHTML = `<i class="fa-solid fa-hourglass-half"></i> ${mm}:${ss}`;
    }

    function stopAdminIdleTimer() {
      if (adminIdleInterval) {
        clearInterval(adminIdleInterval);
        adminIdleInterval = null;
      }
      adminIdleDeadline = 0;
    }

    function renderMenu() {
      const nav = document.getElementById("nav-menu"); if (!nav) return;
      nav.innerHTML = ""; let customLabelAdded = false;
      getAllMenuItems().forEach(item => {
        if (!canUserAccessTab(item.key, item.title)) return;
        if (item.isCustomTab && !customLabelAdded) { const lbl = document.createElement("div"); lbl.className = "nav-section-label"; lbl.innerText = "Özel Bağlantı Sekmeleri"; nav.appendChild(lbl); customLabelAdded = true; }
        const btn = document.createElement("button"); btn.type = "button"; btn.className = "nav-item"; btn.setAttribute("data-tab-key", item.key); btn.innerHTML = `<i class="fa-solid ${item.icon}"></i> <span>${escapeHtml(item.title)}</span>`;
        btn.onclick = () => { openTabByKey(item.key); if (window.innerWidth <= 768) { document.getElementById("sidebar").classList.remove("open"); document.getElementById("sidebar-overlay").classList.remove("open"); } };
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
      const grid = document.getElementById("home-modules-grid"); if (!grid) return;
      grid.innerHTML = "";
      getAllMenuItems().forEach(item => {
        if (item.isHome || !canUserAccessTab(item.key, item.title)) return;
        const card = document.createElement("button"); card.type = "button"; card.className = "module-card";
        card.style.setProperty("--card-accent", item.accent || "#dc2626"); card.style.setProperty("--card-soft", item.soft || "#fef2f2");
        card.innerHTML = `<div class="module-top"><div class="module-icon"><i class="fa-solid ${item.icon}"></i></div><div class="module-arrow"><i class="fa-solid fa-arrow-right"></i></div></div><div class="module-info"><h4>${escapeHtml(item.title)}</h4><p>${escapeHtml(item.desc || "")}</p></div>`;
        card.onclick = () => openTabByKey(item.key);
        grid.appendChild(card);
      });
    }

    function renderEmergencyPhonesList() {
      const box = document.getElementById("emergency-phones-list"); if (!box) return;
      const list = (state.settings.emergencyPhones && state.settings.emergencyPhones.length) ? state.settings.emergencyPhones : DEFAULT_EMERGENCY_PHONES;
      box.innerHTML = list.map(h => {
        const tel = String(h.phone || "").replace(/\D/g, "");
        return `<div class="hat-kart ${escapeHtml(h.color || "btn-ihbar")}"><div class="hat-bilgi"><span>${escapeHtml(h.icon || "📞")}</span><span class="hat-metin">${escapeHtml(h.label)}</span></div><a href="tel:${escapeHtml(tel)}" class="btn-ara">Ara</a></div>`;
      }).join("");
    }

    function openTabByKey(key, skipHistory = false) {
      const allItems = getAllMenuItems(), item = allItems.find(m => m.key === key) || allItems[0];
      if (!canUserAccessTab(item.key, item.title)) { alert("Bu sekmeye erişim yetkiniz bulunmamaktadır."); return; }
      if (!skipHistory && !isGoingBack) { const last = navigationHistory[navigationHistory.length - 1]; if (!last || last.type !== "tab" || last.key !== item.key) navigationHistory.push({ type: "tab", key: item.key }); }
      document.querySelectorAll(".view-panel").forEach(v => v.style.display = "none");
      const titleEl = document.getElementById("current-page-title"); titleEl.innerText = item.title; titleEl.setAttribute("data-active-key", item.key);
      highlightActiveNav(false);
      if (item.isHome) { activeModuleKey = null; activeCustomTabObj = null; document.getElementById("home-dashboard").style.display = "block"; }
      else if (item.isAnnouncements) { activeModuleKey = null; activeCustomTabObj = null; document.getElementById("announcements-view").style.display = "block"; renderAnnouncementsFeed(); }
      else if (item.isEmergencyPhones) { activeModuleKey = null; activeCustomTabObj = null; document.getElementById("emergency-phones-view").style.display = "block"; renderEmergencyPhonesList(); }
      else if (item.isCustomTab && item.customTabObj) { activeModuleKey = null; activeCustomTabObj = item.customTabObj; document.getElementById("custom-tab-view").style.display = "block"; document.getElementById("custom-tab-heading").innerText = item.customTabObj.title; document.getElementById("custom-tab-url-label").innerText = item.customTabObj.url; document.getElementById("custom-tab-external-link").href = item.customTabObj.url; document.getElementById("custom-tab-iframe").src = item.customTabObj.url; }
      else if (item.moduleKey) { activeModuleKey = item.moduleKey; activeCustomTabObj = null; editingRecordRowIndex = null; activeHydrantStatusFilter = "ALL"; document.getElementById("module-workspace-view").style.display = "block"; renderModuleWorkspace(item.moduleKey); }
    }

    function reloadCustomTabIframe() { if (!activeCustomTabObj || !activeCustomTabObj.url) return; document.getElementById("custom-tab-iframe").src = "about:blank"; setTimeout(() => { document.getElementById("custom-tab-iframe").src = activeCustomTabObj.url; }, 60); }
    function openAdminSection() {
      if (!isGoingBack) { const last = navigationHistory[navigationHistory.length - 1]; if (!last || last.type !== "admin") navigationHistory.push({ type: "admin" }); }
      activeModuleKey = null; activeCustomTabObj = null; document.querySelectorAll(".view-panel").forEach(v => v.style.display = "none");
      const titleEl = document.getElementById("current-page-title"); titleEl.innerText = "ADMIN PANELİ"; titleEl.setAttribute("data-active-key", "ADMIN");
      highlightActiveNav(true); document.getElementById("admin-view").style.display = "block";
      if (isAdminAuthenticated) { resetAdminIdleTimer(); renderAdminPanel(); }
      if (window.innerWidth <= 768) { document.getElementById("sidebar").classList.remove("open"); document.getElementById("sidebar-overlay").classList.remove("open"); }
    }
    function goToPreviousPage() { if (navigationHistory.length > 1) { navigationHistory.pop(); const prev = navigationHistory[navigationHistory.length - 1]; isGoingBack = true; try { if (prev.type === "admin") openAdminSection(); else openTabByKey(prev.key); } finally { isGoingBack = false; } return; } openTabByKey("ANA EKRAN"); }
    function handleMenuToggle() { const sidebar = document.getElementById("sidebar"), overlay = document.getElementById("sidebar-overlay"); if (window.innerWidth <= 768) { sidebar.classList.toggle("open"); overlay.classList.toggle("open"); } else { sidebar.classList.toggle("collapsed"); } }
    function toggleFullscreenMode() { document.body.classList.toggle("fullscreen-mode"); if (activeModuleKey === "Hidrant" && hydrantMapInstance) setTimeout(() => hydrantMapInstance.invalidateSize(), 180); }
    function openGuestPortalInLockScreen() { document.getElementById("portal-login-card").style.display = "none"; document.getElementById("portal-lock-screen").classList.add("guest-fullscreen-active"); document.getElementById("portal-guest-shell").style.display = "flex"; document.getElementById("portal-guest-iframe").src = GUEST_PORTAL_URL; }
    function closeGuestPortalInLockScreen() { document.getElementById("portal-guest-iframe").src = "about:blank"; document.getElementById("portal-guest-shell").style.display = "none"; document.getElementById("portal-lock-screen").classList.remove("guest-fullscreen-active"); document.getElementById("portal-login-card").style.display = "block"; }
    function logoutPortal() {
      stopAdminIdleTimer();
      isAdminAuthenticated = false; currentSessionUser = { tc: "", name: "Misafir", shift: activeShift, role: "USER", allowedTabs: ["ALL"] };
      sessionStorage.removeItem("portal_unlocked"); localStorage.removeItem("portal_8h_session");
      document.getElementById("portal-tc-input").value = ""; document.getElementById("portal-pass-input").value = ""; document.getElementById("portal-lock-error").style.display = "none";
      applyShiftUI(); closeGuestPortalInLockScreen(); document.getElementById("portal-lock-screen").style.display = "flex";
    }
    async function checkInitialLockScreen() {
      if (!state.settings.lockEnabled || getValidSavedSession()) { closeGuestPortalInLockScreen(); document.getElementById("portal-lock-screen").style.display = "none"; return; }
      document.getElementById("portal-lock-screen").style.display = sessionStorage.getItem("portal_unlocked") === "true" ? "none" : "flex";
    }

    async function checkPortalPassword() {
      const selectedShift = normalizeShift(document.getElementById("portal-shift-input")?.value || "A");
      const tc = document.getElementById("portal-tc-input").value.replace(/\D/g, "").trim();
      const pass = document.getElementById("portal-pass-input").value.trim();
      const errEl = document.getElementById("portal-lock-error"), loginBtn = document.getElementById("portal-login-btn");
      if (tc.length !== 11) { errEl.innerText = "Lütfen 11 haneli T.C. Kimlik Numaranızı giriniz!"; errEl.style.display = "block"; return; }
      if (!pass) { errEl.innerText = "Lütfen portal giriş şifresini giriniz!"; errEl.style.display = "block"; return; }

      const adminTcClean = String(state.settings.adminTc || "").replace(/\D/g, "").trim();
      const matchedPerson = (state.personnel || []).find(p => String(p.tc || "").replace(/\D/g, "").trim() === tc);
      const isKnownAdminTc = !!(adminTcClean && tc === adminTcClean);

      if (!isKnownAdminTc) {
        if (!matchedPerson) {
          errEl.innerText = "Bu T.C. Kimlik No personele kayıtlı değil! Giriş engellendi.";
          errEl.style.display = "block";
          return;
        }
        if (String(matchedPerson.durum || "AKTIF").toUpperCase() !== "AKTIF") {
          errEl.innerText = "Bu personelin kaydı pasif durumda. Giriş engellendi.";
          errEl.style.display = "block";
          return;
        }
        const rosterShift = normalizeShift(matchedPerson.vardiya || "A");
        if (rosterShift !== selectedShift) {
          errEl.innerText = `Hatalı vardiya seçimi! Bu T.C. Kimlik No ${rosterShift} Vardiyasına kayıtlıdır.`;
          errEl.style.display = "block";
          return;
        }
      }

      if (loginBtn) loginBtn.disabled = true;
      try {
        if (hasBackend()) {
          const res = await apiPost({ action: "login", tc, password: pass, vardiya: selectedShift, device: navigator.platform || "Mobil/Web" });
          if (res && res.ok && res.allowed) {
            const role = res.user?.role || "PERSONEL";
            if (role === "ADMIN") {
              if (adminTcClean && tc !== adminTcClean) {
                errEl.innerText = "Admin yetkisi doğrulanamadı!";
                errEl.style.display = "block";
                return;
              }
              isAdminAuthenticated = true;
              state.settings.adminTc = tc;
              persistSessionUser({ tc, name: res.user?.name || "Murat ORTAÇ", shift: selectedShift, role: "ADMIN", allowedTabs: ["ALL"] });
              closeGuestPortalInLockScreen(); document.getElementById("portal-lock-screen").style.display = "none"; errEl.style.display = "none";
              showWelcomeToast(res.user?.name || "Murat ORTAÇ", selectedShift, true); await syncAllFromSheet(false); openTabByKey("ANA EKRAN", true); return;
            }
            const verifiedPerson = (state.personnel || []).find(p => String(p.tc || "").replace(/\D/g, "").trim() === tc);
            if (!verifiedPerson || String(verifiedPerson.durum || "AKTIF").toUpperCase() !== "AKTIF") {
              errEl.innerText = "Yalnızca admin tarafından personele eklenmiş aktif T.C. numaraları giriş yapabilir.";
              errEl.style.display = "block";
              return;
            }
            const userShift = normalizeShift(verifiedPerson.vardiya || res.user?.shift || selectedShift);
            if (userShift !== selectedShift) { errEl.innerText = `Hatalı vardiya seçimi! Bu T.C. Kimlik No ${userShift} Vardiyasına kayıtlıdır.`; errEl.style.display = "block"; return; }
            const fullName = verifiedPerson.adSoyad || res.user?.name || tc;
            persistSessionUser(Object.assign({ tc, name: fullName, shift: userShift, role: "PERSONEL", allowedTabs: ["ALL"] }, res.user || {}, { name: fullName, shift: userShift }));
            closeGuestPortalInLockScreen(); document.getElementById("portal-lock-screen").style.display = "none"; errEl.style.display = "none";
            showWelcomeToast(fullName, userShift, false); await syncAllFromSheet(false); openTabByKey("ANA EKRAN", true);
          } else { errEl.innerText = (res && res.message) ? res.message : "Giriş reddedildi!"; errEl.style.display = "block"; }
        } else {
          errEl.innerText = "Backend bağlantısı bulunamadı."; errEl.style.display = "block";
        }
      } finally { if (loginBtn) loginBtn.disabled = false; }
    }

    function getShiftPin(shiftCode) {
      const sh = normalizeShift(shiftCode || activeShift);
      const pins = state.settings.shiftPins || {};
      const defaults = { A: "394393", B: "394394", C: "394395", D: "394396" };
      return String(pins[sh] || defaults[sh] || "").trim();
    }

    function requestProtectedAction(title, callback, targetShift = null) {
      if (isAdminUser()) { if (typeof callback === "function") callback(); return; }
      pendingPinCallback = callback;
      pendingPinTargetShift = normalizeShift(targetShift || activeShift);
      document.getElementById("pinModalTitle").innerText = `${pendingPinTargetShift} Vardiyası • ${title || "Yetkili Şifresi"}`;
      document.getElementById("pinModalDesc").innerText = `${pendingPinTargetShift} vardiyası işlem/çıktı şifresini giriniz.`;
      const inp = document.getElementById("pinInput"); inp.value = ""; document.getElementById("pinModal").style.display = "flex"; setTimeout(() => inp.focus(), 80);
    }
    function closePinModal() { document.getElementById("pinModal").style.display = "none"; pendingPinCallback = null; pendingPinTargetShift = null; }
    function confirmPinModal() {
      const entered = document.getElementById("pinInput").value.trim();
      const expectedShiftPin = getShiftPin(pendingPinTargetShift || activeShift);
      const adminPass = String(state.settings.adminPass || "").trim();
      if (!entered || (entered !== expectedShiftPin && (!adminPass || entered !== adminPass))) {
        alert("Hatalı vardiya şifresi! İşlem onaylanmadı.");
        document.getElementById("pinInput").value = "";
        return;
      }
      const cb = pendingPinCallback; closePinModal(); if (typeof cb === "function") cb();
    }

    function getVisibleAnnouncements() {
      if (isAdminUser()) return state.announcements || [];
      return (state.announcements || []).filter(a => { const target = String(a.vardiya || "TÜMÜ").toUpperCase().trim(); return target === "TÜMÜ" || normalizeShift(target) === activeShift; });
    }
    function handleAnnouncementImageSelect(ev) {
      const file = ev.target.files && ev.target.files[0]; if (!file) return;
      const reader = new FileReader();
      reader.onload = e => {
        const img = new Image();
        img.onload = () => {
          const maxDim = 900; let w = img.width, h = img.height;
          if (w > maxDim || h > maxDim) { if (w > h) { h = Math.round((h * maxDim) / w); w = maxDim; } else { w = Math.round((w * maxDim) / h); h = maxDim; } }
          const canvas = document.createElement("canvas"); canvas.width = w; canvas.height = h; canvas.getContext("2d").drawImage(img, 0, 0, w, h);
          selectedAnnouncementImageBase64 = canvas.toDataURL("image/jpeg", 0.75);
          document.getElementById("ann-image-preview").src = selectedAnnouncementImageBase64; document.getElementById("ann-image-preview-box").style.display = "block";
        };
        img.src = e.target.result;
      };
      reader.readAsDataURL(file);
    }
    function clearAnnouncementImage() { selectedAnnouncementImageBase64 = ""; document.getElementById("ann-image-input").value = ""; document.getElementById("ann-image-preview").src = ""; document.getElementById("ann-image-preview-box").style.display = "none"; }
    function startEditAnnouncement(id) {
      const item = (state.announcements || []).find(a => String(a.id) === String(id)); if (!item) return;
      document.getElementById("edit-ann-id").value = item.id; document.getElementById("ann-shift-input").value = item.vardiya || "TÜMÜ"; document.getElementById("ann-title-input").value = item.title || ""; document.getElementById("ann-content-input").value = item.content || "";
      selectedAnnouncementImageBase64 = item.image || "";
      if (selectedAnnouncementImageBase64) { document.getElementById("ann-image-preview").src = selectedAnnouncementImageBase64; document.getElementById("ann-image-preview-box").style.display = "block"; }
      document.getElementById("publish-ann-btn").innerHTML = `<i class="fa-solid fa-check"></i> Duyuruyu Güncelle`; document.getElementById("cancel-ann-edit-btn").style.display = "inline-flex";
    }
    function cancelAnnouncementEdit() { document.getElementById("edit-ann-id").value = ""; document.getElementById("ann-shift-input").value = "TÜMÜ"; document.getElementById("ann-title-input").value = ""; document.getElementById("ann-content-input").value = ""; clearAnnouncementImage(); document.getElementById("publish-ann-btn").innerHTML = `<i class="fa-solid fa-paper-plane"></i> Duyuruyu Yayınla`; document.getElementById("cancel-ann-edit-btn").style.display = "none"; }
    async function publishAnnouncement() {
      if (!isAdminAuthenticated) return;
      const editId = document.getElementById("edit-ann-id").value.trim(), vardiya = document.getElementById("ann-shift-input").value || "TÜMÜ", title = document.getElementById("ann-title-input").value.trim(), content = document.getElementById("ann-content-input").value.trim();
      if (!title && !content && !selectedAnnouncementImageBase64) return;
      const now = new Date();
      const item = { id: editId || ("ann_" + Date.now()), vardiya, title: title || "Vardiya Amiri Bilgilendirmesi", content, image: selectedAnnouncementImageBase64 || "", author: `${(state.settings.adminName || "Murat ORTAÇ").split("-")[0].trim()} • Vardiya Amiri`, date: formatDateTR(now), time: formatTimeTR(now), timestamp: now.getTime() };
      const res = await apiPost({ action: editId ? "updateAnnouncement" : "addAnnouncement", announcement: item });
      if (res && res.ok) applyServerData(res);
      cancelAnnouncementEdit(); showTopAnnouncementBanner(item);
    }
    async function deleteAnnouncement(id) { requestProtectedAction("Duyuru Silme Şifresi", async () => { const res = await apiPost({ action: "deleteAnnouncement", id }); if (res && res.ok) applyServerData(res); }); }
    function showTopAnnouncementBanner(ann) {
      const banner = document.getElementById("top-announcement-banner"), textEl = document.getElementById("banner-announcement-text"), countEl = document.getElementById("banner-countdown"), barEl = document.getElementById("banner-progress-bar");
      if (!banner || !ann) return; if (bannerCountdownInterval) clearInterval(bannerCountdownInterval);
      const vTag = ann.vardiya && ann.vardiya !== "TÜMÜ" ? `[${ann.vardiya} VARDİYA] ` : "";
      textEl.innerText = vTag + (ann.content ? `${ann.title}: ${ann.content}` : ann.title);
      let rem = 15; countEl.innerText = `${rem} sn`; barEl.style.transition = "none"; barEl.style.width = "100%"; banner.style.display = "flex";
      requestAnimationFrame(() => requestAnimationFrame(() => { barEl.style.transition = "width 15s linear"; barEl.style.width = "0%"; }));
      bannerCountdownInterval = setInterval(() => { rem -= 1; if (rem <= 0) hideTopAnnouncementBanner(); else countEl.innerText = `${rem} sn`; }, 1000);
    }
    function hideTopAnnouncementBanner() { if (bannerCountdownInterval) clearInterval(bannerCountdownInterval); document.getElementById("top-announcement-banner").style.display = "none"; }
    function renderAnnouncementsFeed() {
      const feed = document.getElementById("announcements-feed"); if (!feed) return;
      const list = getVisibleAnnouncements();
      if (!list.length) { feed.innerHTML = `<div class="announcement-card" style="text-align:center;color:#64748b;">Vardiyanıza ait yayınlanmış duyuru bulunmuyor.</div>`; return; }
      feed.innerHTML = list.map((item, idx) => `<article class="announcement-card"><div class="announcement-meta"><div class="announcement-author"><div class="author-avatar"><i class="fa-solid fa-user-shield"></i></div><div><strong style="font-size:13px;">${escapeHtml(item.author || "Murat ORTAÇ • Vardiya Amiri")}</strong><small style="display:block;font-size:11.5px;color:#64748b;">${escapeHtml(normalizeDateInput(item.date || ""))} • ${escapeHtml(normalizeTimeInput(item.time || ""))}</small></div></div><span class="announcement-badge">${escapeHtml(item.vardiya && item.vardiya !== "TÜMÜ" ? item.vardiya + " VARDİYA" : "TÜM VARDİYALAR")} • ${idx === 0 ? "GÜNCEL" : "DUYURU"}</span></div><h3 class="announcement-title">${escapeHtml(item.title)}</h3>${item.content ? `<div class="announcement-body">${escapeHtml(item.content)}</div>` : ""}${item.image ? `<div class="announcement-image-wrap" onclick="openImageLightbox('${escapeHtml(item.image)}')"><img src="${escapeHtml(item.image)}" alt="Duyuru Görseli" /></div>` : ""}</article>`).join("");
    }
    function openImageLightbox(src) { document.getElementById("lightbox-img").src = src; document.getElementById("image-lightbox").style.display = "flex"; }
    function closeImageLightbox() { document.getElementById("image-lightbox").style.display = "none"; }

    async function loginAdmin() {
      const u = document.getElementById("admin-user").value.replace(/\D/g, "").trim();
      const p = document.getElementById("admin-pass").value.trim();
      const err = document.getElementById("admin-login-error");
      if (!u || !p) { err.innerText = "T.C. ve şifre zorunludur!"; err.style.display = "block"; return; }
      try {
        const res = await apiPost({ action: "adminLogin", tc: u, password: p, vardiya: activeShift });
        if (res && res.ok && res.allowed) {
          isAdminAuthenticated = true;
          state.settings.adminTc = u;
          persistSessionUser({ tc: u, name: res.user?.name || "Murat ORTAÇ", shift: activeShift, role: "ADMIN", allowedTabs: ["ALL"] });
          err.style.display = "none"; document.getElementById("admin-login-box").style.display = "none"; document.getElementById("admin-dashboard").style.display = "flex";
          resetAdminIdleTimer();
          await syncAllFromSheet(false); renderAdminPanel();
        } else {
          err.innerText = res?.message || "Kullanıcı adı veya şifre hatalı!";
          err.style.display = "block";
        }
      } catch (e) {
        err.innerText = "Bağlantı hatası oluştu.";
        err.style.display = "block";
      }
    }
    function logoutAdmin(isAutoTimeout = false) {
      stopAdminIdleTimer();
      isAdminAuthenticated = false;
      document.getElementById("admin-dashboard").style.display = "none";
      document.getElementById("admin-login-box").style.display = "block";
      if (isAutoTimeout) {
        const err = document.getElementById("admin-login-error");
        if (err) {
          err.innerText = "2 dakika işlem yapılmadığı için güvenlik amaçlı otomatik çıkış yapıldı.";
          err.style.display = "block";
        }
      }
    }
    function switchAdminTab(tabName, btnEl) {
      activeAdminTab = tabName;
      document.querySelectorAll(".admin-tab-btn").forEach(b => b.classList.toggle("active", b.getAttribute("data-admin-tab") === tabName || b === btnEl));
      document.querySelectorAll(".admin-tab-panel").forEach(p => p.classList.toggle("active", p.id === "admin-tab-" + tabName));
      if (tabName === "definitions") renderAdminSchemaManager();
    }
    function renderAdminNewPersonnelTabs() { const box = document.getElementById("new-pers-tabs"); if (box) box.innerHTML = getPermissionTabChoices().map(t => `<label class="chk-item"><input type="checkbox" class="new-pers-tab-chk" value="${escapeHtml(t)}" checked /><span>${escapeHtml(t)}</span></label>`).join(""); }

    function renderAdminPanel() {
      const activePersCount = (state.personnel || []).filter(p => (p.durum || "AKTIF").toUpperCase() === "AKTIF" && !isPersonHidden(p)).length;
      const activeVehCount = (state.vehicles || []).filter(v => (v.durum || "AKTIF").toUpperCase() === "AKTIF").length;
      const activeTabCount = (state.customTabs || []).filter(ct => (ct.status || "AKTIF").toUpperCase() === "AKTIF").length;
      const kpiP = document.getElementById("admin-kpi-personnel"); if (kpiP) kpiP.innerText = activePersCount;
      const kpiV = document.getElementById("admin-kpi-vehicles"); if (kpiV) kpiV.innerText = activeVehCount;
      const kpiT = document.getElementById("admin-kpi-tabs"); if (kpiT) kpiT.innerText = activeTabCount;
      const kpiAL = document.getElementById("admin-kpi-ann-logs"); if (kpiAL) kpiAL.innerText = `${(state.announcements || []).length} / ${(state.logs || []).length}`;
      switchAdminTab(activeAdminTab);

      const locked = !!state.settings.lockEnabled;
      document.getElementById("btn-set-active").classList.toggle("selected", locked); document.getElementById("btn-set-passive").classList.toggle("selected", !locked);
      const stText = document.getElementById("lock-status-text"); stText.innerText = locked ? "Mevcut Durum: AKTİF (Yalnızca Yetkili T.C. + Ortak Şifre)" : "Mevcut Durum: PASİF (Herkese Açık)"; stText.style.color = locked ? "#15803d" : "#b91c1c";
      document.getElementById("admin-info-name").innerText = state.settings.adminName || "Murat ORTAÇ - Vardiya Amiri";
      document.getElementById("admin-info-tc").innerText = state.settings.adminTc ? state.settings.adminTc.replace(/\d(?=\d{3})/g, "•") : "•••••••••••";
      document.getElementById("admin-info-contact").innerText = `${state.settings.adminPhone || "-"} / ${state.settings.adminEmail || "-"}`;
      document.getElementById("admin-new-phone-input").value = state.settings.adminPhone || "";
      document.getElementById("admin-new-pass-input").value = "";
      document.getElementById("site-password-setting").value = "";
      const pins = state.settings.shiftPins || {};
      SHIFTS.forEach(s => { const el = document.getElementById("shift-pin-" + s); if (el) el.value = pins[s] || ""; });
      renderAdminNewPersonnelTabs(); renderAdminSchemaManager(); renderAdminEmergencyTable(); renderAdminDefinitionsTable();
      renderAdminCustomTabsTable(); renderAdminPersonnelTable(); renderAdminVehiclesTable(); renderAdminAnnouncementsTable(); renderLoginLogsTable();
    }
    function showAdminSavedMsg() { const m = document.getElementById("settings-saved-msg"); m.style.display = "block"; setTimeout(() => { m.style.display = "none"; }, 2800); }

    const DEFAULT_MODULE_SCHEMAS = JSON.parse(JSON.stringify({
      Firmalar: { columns: ["SIRA NO", "VARDİYA", "KAYIT TARİHİ", "SAAT", "FİRMA ADI", "KONUM", "ADRES", "TELEFON", "MAİL", "KAYIT EDEN PERSONEL"] },
      Gunluk_Log: { columns: ["SIRA NO", "VARDİYA", "TARİH", "SAAT", "OLAY TÜRÜ", "OLAY YERİ", "OLAY YERİ ADRESİ", "ÇIKIŞ SAATİ", "DÖNÜŞ SAATİ", "GÖREVLİ PERSONELLER", "KAYIT EDEN PERSONEL", "AÇIKLAMA", "RAPOR"] },
      Hidrant: { columns: ["SIRA NO", "VARDİYA", "TARİH", "SAAT", "BÖLGE", "TÜR", "DURUM", "BASINC", "MARKA", "KONUM", "ADRES", "PERSONEL", "AÇIKLAMA"] },
      YSC: { columns: ["SIRA NO", "VARDİYA", "BİRİM", "BİRİM İÇİ KONUMU", "TÜR", "KG", "DURUM", "SON KONTROL TARİHİ", "TARİH", "SAAT", "PERSONEL", "AÇIKLAMA"] },
      Egitimler: { columns: ["SIRA NO", "VARDİYA", "EĞİTİM TARİHİ", "EĞİTİM SAATİ", "EĞİTİM ADI", "SÜRESİ", "DURUM", "EĞİTMEN", "EĞİTİM ALAN PERSONELLER", "EĞİTİM ALMAYAN PERSONELLER", "AÇIKLAMA"] },
      Sunumlar: { columns: ["SIRA NO", "VARDİYA", "YAYINLANMA TARİHİ", "SAAT", "BAŞLIK", "SUNUM LİNKİ", "EKLEYEN PERSONEL"] },
      Ekipmanlar: { columns: ["VARDİYA", "TARİH", "SAAT", "ARAÇ PLAKASI", "DOLAP", "MALZEME ADI", "ADET", "DURUM", "EKLEYEN PERSONEL", "DEĞİŞİM PLAKASI", "DEĞİŞİM TARİHİ", "DEĞİŞEN PERSONEL", "AÇIKLAMA"] },
      Arac_Arizalari: { columns: ["SIRA NO", "VARDİYA", "ARAÇ PLAKASI", "DURUM", "ARIZA TARİHİ", "ONARIM TARİHİ", "KAYIT EDEN PERSONEL", "ONARAN YETKİLİ/FİRMA", "ARIZA AÇIKLAMASI"] }
    }));

    function renderAdminSchemaManager() {
      const sel = document.getElementById("admin-schema-module-select");
      const tbody = document.getElementById("admin-schema-tbody");
      if (!sel || !tbody) return;
      const keys = Object.keys(MODULE_CONFIGS);
      if (!sel.options.length) {
        sel.innerHTML = keys.map(k => `<option value="${escapeHtml(k)}">${escapeHtml(MODULE_CONFIGS[k].title)}</option>`).join("");
      }
      const modKey = sel.value || keys[0];
      const cfg = MODULE_CONFIGS[modKey];
      if (!cfg) return;
      const cols = cfg.columns || [];
      tbody.innerHTML = cols.map((col, idx) => {
        const field = (cfg.fields || []).find(f => f.id === col);
        const typeVal = field ? (field.type || "text") : "text";
        const optsVal = field && Array.isArray(field.options) ? field.options.join(", ") : "";
        return `<tr>
          <td>${idx + 1}</td>
          <td><input type="text" class="java-input" id="sc_name_${idx}" value="${escapeHtml(col)}" /></td>
          <td>
            <select class="java-select" id="sc_type_${idx}">
              ${["text","number","date","time","textarea","select","location","readonly"].map(t => `<option value="${t}" ${typeVal===t?"selected":""}>${t}</option>`).join("")}
            </select>
          </td>
          <td><input type="text" class="java-input" id="sc_opts_${idx}" value="${escapeHtml(optsVal)}" placeholder="Seçenekler (virgülle)" /></td>
          <td style="white-space:nowrap;">
            <button type="button" class="j-btn j-btn-blue j-btn-sm" onclick="updateSchemaRow('${modKey}', ${idx})">Değiştir</button>
            <button type="button" class="j-btn j-btn-red j-btn-sm" onclick="deleteSchemaRow('${modKey}', ${idx})">Sil</button>
          </td>
        </tr>`;
      }).join("");
    }

    function addSchemaColumnToModule() {
      const modKey = document.getElementById("admin-schema-module-select")?.value;
      const colName = (document.getElementById("admin-schema-new-col")?.value || "").trim().toUpperCase();
      if (!modKey || !colName || !MODULE_CONFIGS[modKey]) return;
      const cfg = MODULE_CONFIGS[modKey];
      if (!cfg.columns.includes(colName)) cfg.columns.push(colName);
      if (!cfg.fields.some(f => f.id === colName)) cfg.fields.push({ id: colName, label: colName, type: "text" });
      document.getElementById("admin-schema-new-col").value = "";
      renderAdminSchemaManager();
    }

    function updateSchemaRow(modKey, idx) {
      const cfg = MODULE_CONFIGS[modKey]; if (!cfg) return;
      const oldCol = cfg.columns[idx];
      const newCol = (document.getElementById(`sc_name_${idx}`)?.value || "").trim().toUpperCase();
      const newType = document.getElementById(`sc_type_${idx}`)?.value || "text";
      const optsRaw = (document.getElementById(`sc_opts_${idx}`)?.value || "").trim();
      if (!newCol) return;
      cfg.columns[idx] = newCol;
      const existingIdx = cfg.fields.findIndex(f => f.id === oldCol);
      const optsArr = optsRaw ? optsRaw.split(",").map(s => s.trim()).filter(Boolean) : undefined;
      const updatedField = Object.assign({}, existingIdx >= 0 ? cfg.fields[existingIdx] : {}, { id: newCol, label: newCol, type: newType });
      if (optsArr) updatedField.options = optsArr;
      if (existingIdx >= 0) cfg.fields[existingIdx] = updatedField;
      else cfg.fields.push(updatedField);
      renderAdminSchemaManager();
      showAdminSavedMsg();
    }

    function deleteSchemaRow(modKey, idx) {
      const cfg = MODULE_CONFIGS[modKey]; if (!cfg) return;
      const removed = cfg.columns[idx];
      cfg.columns.splice(idx, 1);
      cfg.fields = (cfg.fields || []).filter(f => f.id !== removed);
      renderAdminSchemaManager();
    }

    async function saveModuleSchemaToSheet() {
      if (!isAdminAuthenticated) return;
      const payload = {};
      Object.keys(MODULE_CONFIGS).forEach(modKey => {
        const cfg = MODULE_CONFIGS[modKey];
        payload[modKey] = {
          columns: (cfg.columns || []).slice(),
          fields: (cfg.fields || []).map(f => ({
            id: f.id,
            label: f.label || f.id,
            type: f.type || "text",
            options: Array.isArray(f.options) ? f.options.slice() : undefined,
            required: !!f.required,
            span2: !!f.span2
          }))
        };
      });
      state.definitions.module_schemas = JSON.stringify(payload);
      const res = await apiPost({ action: "saveDefinition", key: "module_schemas", value: state.definitions.module_schemas });
      if (res && res.ok) applyServerData(res);
      showAdminSavedMsg();
    }

    async function resetModuleSchemaToDefault() {
      if (!isAdminAuthenticated) return;
      const modKey = document.getElementById("admin-schema-module-select")?.value;
      if (!modKey || !DEFAULT_MODULE_SCHEMAS[modKey]) return;
      MODULE_CONFIGS[modKey].columns = DEFAULT_MODULE_SCHEMAS[modKey].columns.slice();
      renderAdminSchemaManager();
      await saveModuleSchemaToSheet();
    }

    async function updateAdminProfile() {
      if (!isAdminAuthenticated) return;
      const newPass = document.getElementById("admin-new-pass-input").value.trim();
      const newPhone = document.getElementById("admin-new-phone-input").value.trim();
      const res = await apiPost({ action: "updateAdminProfile", tc: currentSessionUser.tc, newPassword: newPass, phone: newPhone });
      if (res && res.ok) applyServerData(res);
      else { if (newPhone) state.settings.adminPhone = newPhone; applyPhoneAndCommanderUI(); renderAdminPanel(); }
      showAdminSavedMsg();
    }

    async function saveShiftPins() {
      if (!isAdminAuthenticated) return;
      const shiftPins = {};
      SHIFTS.forEach(s => {
        const val = (document.getElementById("shift-pin-" + s)?.value || "").trim();
        if (val) shiftPins[s] = val;
      });
      state.settings.shiftPins = Object.assign({}, state.settings.shiftPins, shiftPins);
      const res = await apiPost({ action: "setShiftPins", shiftPins: state.settings.shiftPins });
      if (res && res.ok) applyServerData(res);
      showAdminSavedMsg();
    }

    function resetEmergencyForm() {
      document.getElementById("edit-emergency-index").value = "";
      document.getElementById("em-label-input").value = "";
      document.getElementById("em-phone-input").value = "";
      document.getElementById("em-icon-input").value = "📞";
      document.getElementById("em-color-input").value = "btn-ihbar";
    }
    async function saveEmergencyPhone() {
      if (!isAdminAuthenticated) return;
      const idxStr = document.getElementById("edit-emergency-index").value;
      const label = document.getElementById("em-label-input").value.trim();
      const phone = document.getElementById("em-phone-input").value.trim();
      const icon = document.getElementById("em-icon-input").value.trim() || "📞";
      const color = document.getElementById("em-color-input").value || "btn-ihbar";
      if (!label || !phone) return;
      const list = (state.settings.emergencyPhones || DEFAULT_EMERGENCY_PHONES).slice();
      const entry = { label, phone, icon, color };
      if (idxStr !== "" && list[Number(idxStr)]) list[Number(idxStr)] = entry;
      else list.push(entry);
      state.settings.emergencyPhones = list;
      renderEmergencyPhonesList(); renderAdminEmergencyTable();
      const res = await apiPost({ action: "saveDefinition", key: "acil_telefonlar", value: JSON.stringify(list) });
      if (res && res.ok) applyServerData(res);
      resetEmergencyForm(); showAdminSavedMsg();
    }
    function startEditEmergency(idx) {
      const list = state.settings.emergencyPhones || DEFAULT_EMERGENCY_PHONES;
      const item = list[idx]; if (!item) return;
      document.getElementById("edit-emergency-index").value = idx;
      document.getElementById("em-label-input").value = item.label || "";
      document.getElementById("em-phone-input").value = item.phone || "";
      document.getElementById("em-icon-input").value = item.icon || "📞";
      document.getElementById("em-color-input").value = item.color || "btn-ihbar";
    }
    async function deleteEmergency(idx) {
      if (!isAdminAuthenticated) return;
      const list = (state.settings.emergencyPhones || DEFAULT_EMERGENCY_PHONES).slice();
      list.splice(idx, 1);
      state.settings.emergencyPhones = list;
      renderEmergencyPhonesList(); renderAdminEmergencyTable();
      const res = await apiPost({ action: "saveDefinition", key: "acil_telefonlar", value: JSON.stringify(list) });
      if (res && res.ok) applyServerData(res);
      showAdminSavedMsg();
    }
    function renderAdminEmergencyTable() {
      const tbody = document.getElementById("admin-emergency-tbody"); if (!tbody) return;
      const list = state.settings.emergencyPhones || DEFAULT_EMERGENCY_PHONES;
      tbody.innerHTML = list.map((h, idx) => `<tr><td>${idx + 1}</td><td>${escapeHtml(h.icon || "")} <strong>${escapeHtml(h.label)}</strong></td><td>${escapeHtml(h.phone)}</td><td>${escapeHtml(h.color)}</td><td style="white-space:nowrap;"><button type="button" class="j-btn j-btn-blue j-btn-sm" onclick="startEditEmergency(${idx})">Düzenle</button> <button type="button" class="j-btn j-btn-red j-btn-sm" onclick="deleteEmergency(${idx})">Sil</button></td></tr>`).join("");
    }

    async function saveDefinitionEntry() {
      if (!isAdminAuthenticated) return;
      const key = document.getElementById("def-key-input").value.trim();
      const value = document.getElementById("def-val-input").value.trim();
      if (!key) return;
      state.definitions[key] = value;
      applyDefinitionsToState();
      const res = await apiPost({ action: "saveDefinition", key, value });
      if (res && res.ok) applyServerData(res);
      document.getElementById("def-key-input").value = ""; document.getElementById("def-val-input").value = "";
      renderAdminDefinitionsTable(); showAdminSavedMsg();
    }
    async function deleteDefinitionEntry(key) {
      if (!isAdminAuthenticated) return;
      delete state.definitions[key];
      const res = await apiPost({ action: "deleteDefinition", key });
      if (res && res.ok) applyServerData(res);
      renderAdminDefinitionsTable();
    }
    function renderAdminDefinitionsTable() {
      const tbody = document.getElementById("admin-definitions-tbody"); if (!tbody) return;
      const keys = Object.keys(state.definitions || {});
      tbody.innerHTML = keys.length ? keys.map(k => `<tr><td><strong>${escapeHtml(k)}</strong></td><td>${escapeHtml(String(state.definitions[k] || "").slice(0, 120))}</td><td><button type="button" class="j-btn j-btn-red j-btn-sm" onclick="deleteDefinitionEntry('${escapeHtml(k)}')">Sil</button></td></tr>`).join("") : `<tr><td colspan="3" style="text-align:center;color:#64748b;">Sheet tanimlar kaydı bekleniyor.</td></tr>`;
    }

    async function saveCustomTab(ev) { ev.preventDefault(); if (!isAdminAuthenticated) return; const editId = document.getElementById("edit-custom-tab-id").value.trim(), title = document.getElementById("custom-tab-title").value.trim(), url = document.getElementById("custom-tab-url").value.trim(), icon = document.getElementById("custom-tab-icon").value, status = document.getElementById("custom-tab-status").value; const res = await apiPost({ action: editId ? "updateCustomTab" : "addCustomTab", id: editId || ("tab_" + Date.now()), title, url, icon, status, createdAt: formatDateTR(new Date()) }); if (res && res.ok) applyServerData(res); cancelCustomTabEdit(); showAdminSavedMsg(); }
    function startEditCustomTab(id) { const ct = (state.customTabs || []).find(c => String(c.id) === String(id)); if (!ct) return; document.getElementById("edit-custom-tab-id").value = ct.id; document.getElementById("custom-tab-title").value = ct.title; document.getElementById("custom-tab-url").value = ct.url; document.getElementById("custom-tab-icon").value = ct.icon || "fa-link"; document.getElementById("custom-tab-status").value = ct.status || "AKTIF"; document.getElementById("customTabSubmitBtn").innerHTML = `<i class="fa-solid fa-check"></i> Sekmeyi Güncelle`; document.getElementById("customTabCancelBtn").style.display = "inline-flex"; }
    function cancelCustomTabEdit() { document.getElementById("edit-custom-tab-id").value = ""; document.getElementById("custom-tab-title").value = ""; document.getElementById("custom-tab-url").value = ""; document.getElementById("customTabSubmitBtn").innerHTML = `<i class="fa-solid fa-plus"></i> Sekme Ekle`; document.getElementById("customTabCancelBtn").style.display = "none"; }
    function deleteCustomTab(id) { requestProtectedAction("Özel Sekme Silme Şifresi", async () => { const res = await apiPost({ action: "deleteCustomTab", id }); if (res && res.ok) applyServerData(res); }); }
    function renderAdminCustomTabsTable() { const tbody = document.getElementById("admin-custom-tabs-tbody"); if (!tbody) return; tbody.innerHTML = (state.customTabs || []).map((ct, idx) => `<tr><td>${idx + 1}</td><td><strong>${escapeHtml(ct.title)}</strong></td><td>${escapeHtml(ct.url)}</td><td><span class="${String(ct.status || "AKTIF").toUpperCase() === "AKTIF" ? "badge-aktif" : "badge-pasif"}">${escapeHtml(ct.status || "AKTIF")}</span></td><td>${escapeHtml(normalizeDateInput(ct.createdAt || "-"))}</td><td style="white-space:nowrap;"><button type="button" class="j-btn j-btn-blue j-btn-sm" onclick="startEditCustomTab('${escapeHtml(ct.id)}')">Düzenle</button> <button type="button" class="j-btn j-btn-red j-btn-sm" onclick="deleteCustomTab('${escapeHtml(ct.id)}')">Sil</button></td></tr>`).join(""); }
    async function setPortalLockState(locked) { state.settings.lockEnabled = !!locked; if (locked) sessionStorage.removeItem("portal_unlocked"); const res = await apiPost({ action: "setLock", lockEnabled: !!locked }); if (res && res.ok) applyServerData(res); showAdminSavedMsg(); }
    async function saveSitePassword() { const pass = document.getElementById("site-password-setting").value.trim(); if (!pass) return; const res = await apiPost({ action: "setSharedPassword", password: pass }); if (res && res.ok) applyServerData(res); document.getElementById("site-password-setting").value = ""; showAdminSavedMsg(); }

    async function addNewPersonnel() {
      const tc = document.getElementById("new-pers-tc").value.replace(/\D/g, "").trim(), adSoyad = document.getElementById("new-pers-name").value.trim(), vardiya = normalizeShift(document.getElementById("new-pers-shift")?.value || activeShift);
      if (!adSoyad) return;
      const allowedTabs = Array.from(document.querySelectorAll(".new-pers-tab-chk:checked")).map(c => c.value);
      const res = await apiPost({ action: "addPersonnel", "TC KİMLİK NO": tc, "ADI SOYADI": adSoyad, "VARDİYA": vardiya, "TELEFONU": document.getElementById("new-pers-tel").value.trim(), "KAN GRUBU": document.getElementById("new-pers-kan").value.trim(), "ADRESİ": document.getElementById("new-pers-adres").value.trim(), "YAKINI AD SOYAD": document.getElementById("new-pers-yakini-ad").value.trim(), "YAKINI TELEFON": document.getElementById("new-pers-yakini-tel").value.trim(), "NOMEX BEDEN ÖLÇÜSÜ": document.getElementById("new-pers-nomex").value.trim(), "NOMEX BOT NUMARASI": document.getElementById("new-pers-bot").value.trim(), "AYAKKABI NUMARASI": document.getElementById("new-pers-ayakkabi").value.trim(), "EHLİYET": document.getElementById("new-pers-ehliyet").value.trim(), "PANTOLON BEDENİ": document.getElementById("new-pers-pantolon").value.trim(), "MONT BEDENİ": document.getElementById("new-pers-mont").value.trim(), "TİŞÖRT BEDENİ": document.getElementById("new-pers-tisort").value.trim(), "İLK YARDIMCI KART GEÇERLLİLİK TARİHİ": document.getElementById("new-pers-ilkyardim").value.trim(), "GÖREVİ": document.getElementById("new-pers-role").value.trim() || "İtfaiye Personeli", "EN SON MEZUN OLDUĞU OKUL": document.getElementById("new-pers-okul").value.trim(), "AÇIKLAMA": document.getElementById("new-pers-aciklama").value.trim(), durum: document.getElementById("new-pers-status").value, gizli: document.getElementById("new-pers-hidden")?.value === "1", allowedTabs });
      if (res && res.ok) applyServerData(res); showAdminSavedMsg();
    }
    function openEditPersonModal(rowIndex) {
      const p = (state.personnel || []).find(item => Number(item._rowIndex) === Number(rowIndex)); if (!p) return;
      document.getElementById("editPersRowIndex").value = rowIndex;
      const mapVals = { "TC KİMLİK NO": p.tc || "", "ADI SOYADI": p.adSoyad || "", "VARDİYA": normalizeShift(p.vardiya || "A"), "TELEFONU": p.telefonu || "", "KAN GRUBU": p.kanGrubu || "", "ADRESİ": p.adresi || "", "YAKINI AD SOYAD": p.yakiniAdSoyad || "", "YAKINI TELEFON": p.yakiniTelefon || "", "NOMEX BEDEN ÖLÇÜSÜ": p.nomexBeden || "", "NOMEX BOT NUMARASI": p.nomexBot || "", "AYAKKABI NUMARASI": p.ayakkabiNumarasi || "", "EHLİYET": p.ehliyet || "", "PANTOLON BEDENİ": p.pantolonBedeni || "", "MONT BEDENİ": p.montBedeni || "", "TİŞÖRT BEDENİ": p.tisortBedeni || "", "İLK YARDIMCI KART GEÇERLLİLİK TARİHİ": p.ilkYardimTarihi || "", "GÖREVİ": p.gorevi || "", "EN SON MEZUN OLDUĞU OKUL": p.mezunOkul || "", "AÇIKLAMA": p.aciklama || "" };
      document.getElementById("editPersFieldsGrid").innerHTML = PERSONNEL_PROFILE_COLUMNS.map(col => `<div class="${(col === "ADRESİ" || col === "AÇIKLAMA") ? "java-field span-2" : "java-field"}"><label class="java-label">${escapeHtml(col)}</label><input type="text" id="ep_${col.replace(/[^a-zA-Z0-9]/g, "_")}" class="java-input" value="${escapeHtml(mapVals[col])}" /></div>`).join("");
      document.getElementById("editPersonModal").style.display = "flex";
    }
    function closeEditPersonModal() { document.getElementById("editPersonModal").style.display = "none"; }
    async function saveEditedPersonnel() {
      const rowIndex = Number(document.getElementById("editPersRowIndex").value), p = (state.personnel || []).find(item => Number(item._rowIndex) === rowIndex); if (!p) return;
      const updated = {}; PERSONNEL_PROFILE_COLUMNS.forEach(col => { updated[col] = document.getElementById("ep_" + col.replace(/[^a-zA-Z0-9]/g, "_")).value.trim(); });
      requestProtectedAction("Personel Özlük Düzenleme Şifresi", async () => { const res = await apiPost(Object.assign({ action: "updatePersonnel", rowIndex, durum: p.durum || "AKTIF", gizli: !!p.gizli, allowedTabs: p.allowedTabs || ["ALL"] }, updated)); if (res && res.ok) applyServerData(res); closeEditPersonModal(); showAdminSavedMsg(); }, normalizeShift(p.vardiya || activeShift));
    }
    function openPermModal(rowIndex) {
      const person = state.personnel.find(p => Number(p._rowIndex) === Number(rowIndex)); if (!person) return;
      document.getElementById("permModalRowIndex").value = rowIndex; document.getElementById("permModalPersonName").innerText = `${person.adSoyad} (${normalizeShift(person.vardiya)} Vardiya)`;
      const rawAllowed = Array.isArray(person.allowedTabs) ? person.allowedTabs : ["ALL"], hasAll = rawAllowed.includes("ALL") || !rawAllowed.length;
      document.getElementById("permModalTabsContainer").innerHTML = getPermissionTabChoices().map(t => `<label class="chk-item"><input type="checkbox" class="edit-pers-tab-chk" value="${escapeHtml(t)}" ${(hasAll || rawAllowed.includes(t)) ? "checked" : ""} /><span>${escapeHtml(t)}</span></label>`).join("");
      document.getElementById("permModal").style.display = "flex";
    }
    function closePermModal() { document.getElementById("permModal").style.display = "none"; }
    async function savePersonnelPermissions() {
      const rowIndex = Number(document.getElementById("permModalRowIndex").value), person = state.personnel.find(p => Number(p._rowIndex) === rowIndex); if (!person) return;
      const allowedTabs = Array.from(document.querySelectorAll(".edit-pers-tab-chk:checked")).map(c => c.value);
      const res = await apiPost({ action: "updatePersonnel", rowIndex, adSoyad: person.adSoyad, tc: person.tc, vardiya: normalizeShift(person.vardiya), gorevi: person.gorevi, durum: person.durum, gizli: !!person.gizli, allowedTabs });
      if (res && res.ok) applyServerData(res); closePermModal(); showAdminSavedMsg();
    }
    async function deletePersonnelRow(rowIndex) { const p = state.personnel.find(item => Number(item._rowIndex) === Number(rowIndex)); requestProtectedAction("Personel Silme Şifresi", async () => { const res = await apiPost({ action: "deletePersonnel", rowIndex: Number(rowIndex) }); if (res && res.ok) applyServerData(res); }, normalizeShift(p?.vardiya || activeShift)); }
    function renderAdminPersonnelTable() {
      const tbody = document.getElementById("admin-personnel-tbody"); if (!tbody) return;
      const q = (document.getElementById("admin-pers-search")?.value || "").toLowerCase().trim();
      const shFilter = document.getElementById("admin-pers-shift-filter")?.value || "";
      const list = (state.personnel || []).filter(p => {
        const pShift = normalizeShift(p.vardiya || "A");
        if (shFilter && pShift !== shFilter) return false;
        if (q && ![p.tc, p.adSoyad, p.gorevi, p.telefonu, pShift].map(x => String(x || "").toLowerCase()).join(" ").includes(q)) return false;
        return true;
      });
      if (!list.length) { tbody.innerHTML = `<tr><td colspan="12" style="text-align:center;color:#64748b;padding:14px;">Filtreye uygun personel bulunamadı.</td></tr>`; return; }
      tbody.innerHTML = list.map((p, idx) => `<tr><td>${idx + 1}</td><td><strong>${escapeHtml(normalizeShift(p.vardiya || "A"))}</strong></td><td>${escapeHtml(p.tc || "-")}</td><td><strong>${escapeHtml(p.adSoyad)}</strong></td><td>${escapeHtml(p.gorevi || "-")}</td><td>${escapeHtml(p.telefonu || "-")}</td><td>${escapeHtml(p.kanGrubu || "-")}</td><td>${escapeHtml((p.ayakkabiNumarasi || "-") + " / " + (p.ehliyet || "-"))}</td><td>${escapeHtml((p.nomexBeden || "-") + " / " + (p.nomexBot || "-"))}</td><td>${escapeHtml(normalizeDateInput(p.ilkYardimTarihi || "-"))}</td><td><span class="${(p.durum || "AKTIF") === "AKTIF" ? "badge-aktif" : "badge-pasif"}">${escapeHtml(p.durum || "AKTIF")}</span>${isPersonHidden(p) ? `<span class="badge-gizli">GİZLİ</span>` : ""}</td><td style="white-space:nowrap;"><button type="button" class="j-btn j-btn-amber j-btn-sm" onclick="openEditPersonModal(${p._rowIndex})">Özlük</button> <button type="button" class="j-btn j-btn-blue j-btn-sm" onclick="openPermModal(${p._rowIndex})">Sekmeler</button> <button type="button" class="j-btn j-btn-red j-btn-sm" onclick="deletePersonnelRow(${p._rowIndex})">Sil</button></td></tr>`).join("");
    }
    async function addNewVehicle() { const plaka = document.getElementById("new-vehicle-plate").value.trim().toUpperCase(), modelBirim = document.getElementById("new-vehicle-model").value.trim() || "İtfaiye Aracı"; if (!plaka) return; const res = await apiPost({ action: "addVehicle", plaka, modelBirim, durum: "AKTIF" }); if (res && res.ok) applyServerData(res); showAdminSavedMsg(); }
    async function toggleVehicleStatus(rowIndex) { requestProtectedAction("Araç Durum Değiştirme Şifresi", async () => { const res = await apiPost({ action: "toggleVehicleStatus", rowIndex: Number(rowIndex) }); if (res && res.ok) applyServerData(res); }); }
    async function deleteVehicleRow(rowIndex) { requestProtectedAction("Araç Silme Şifresi", async () => { const res = await apiPost({ action: "deleteVehicle", rowIndex: Number(rowIndex) }); if (res && res.ok) applyServerData(res); }); }
    function renderAdminVehiclesTable() { const tbody = document.getElementById("admin-vehicles-tbody"); if (!tbody) return; tbody.innerHTML = (state.vehicles || []).map((v, idx) => `<tr><td>${idx + 1}</td><td><strong>${escapeHtml(v.plaka)}</strong></td><td>${escapeHtml(v.modelBirim || "-")}</td><td><span class="${(v.durum || "AKTIF") === "AKTIF" ? "badge-aktif" : "badge-pasif"}">${escapeHtml(v.durum || "AKTIF")}</span></td><td>${escapeHtml(normalizeDateInput(v.eklenmeTarihi || "-"))}</td><td style="white-space:nowrap;"><button type="button" class="j-btn j-btn-light j-btn-sm" onclick="toggleVehicleStatus(${v._rowIndex})">Değiştir</button> <button type="button" class="j-btn j-btn-red j-btn-sm" onclick="deleteVehicleRow(${v._rowIndex})">Sil</button></td></tr>`).join(""); }
    function renderAdminAnnouncementsTable() { const tbody = document.getElementById("admin-announcements-tbody"); if (!tbody) return; tbody.innerHTML = (state.announcements || []).map((a, idx) => `<tr><td>${idx + 1}</td><td><strong>${escapeHtml(a.vardiya || "TÜMÜ")}</strong></td><td><strong>${escapeHtml(a.title)}</strong></td><td>${escapeHtml((a.content || "").slice(0, 45))}</td><td>${a.image ? `<span class="badge-aktif">Var</span>` : "Yok"}</td><td>${escapeHtml(normalizeDateInput(a.date || ""))} ${escapeHtml(normalizeTimeInput(a.time || ""))}</td><td style="white-space:nowrap;"><button type="button" class="j-btn j-btn-blue j-btn-sm" onclick="startEditAnnouncement('${escapeHtml(a.id)}')">Düzenle</button> <button type="button" class="j-btn j-btn-red j-btn-sm" onclick="deleteAnnouncement('${escapeHtml(a.id)}')">Sil</button></td></tr>`).join(""); }
    function renderLoginLogsTable() { const tbody = document.getElementById("login-logs-tbody"); if (!tbody) return; tbody.innerHTML = (state.logs || []).map((l, idx) => `<tr><td>${idx + 1}</td><td><strong>${escapeHtml(normalizeShift(l.vardiya || "A"))}</strong></td><td><strong>${escapeHtml(l.tc)}</strong></td><td>${escapeHtml(l.name || "-")}</td><td>${escapeHtml(normalizeDateInput(l.date || ""))}</td><td><strong>${escapeHtml(normalizeTimeInput(l.time || ""))}</strong></td><td>${escapeHtml(l.result || "")}</td><td>${escapeHtml(l.device || "")}</td></tr>`).join(""); }
    async function clearLoginLogs() { requestProtectedAction("Giriş Kayıtlarını Temizleme Şifresi", async () => { const res = await apiPost({ action: "clearLogs" }); if (res && res.ok) applyServerData(res); }); }

    const MODULE_CONFIGS = {
      Firmalar: {
        title: "FİRMA KAYIT FORMU & LİSTESİ (TÜM VARDİYALAR)", prefix: "FRM", filterCol: "KAYIT EDEN PERSONEL", filterLabel: "Tüm Personeller",
        columns: ["SIRA NO", "VARDİYA", "KAYIT TARİHİ", "SAAT", "FİRMA ADI", "KONUM", "ADRES", "TELEFON", "MAİL", "KAYIT EDEN PERSONEL"],
        fields: [
          { id: "SIRA NO", label: "SIRA NO (OTOMATİK)", type: "readonly" },
          { id: "VARDİYA", label: "VARDİYA (TÜM VARDİYALARDA GÖRÜNÜR)", type: "select", options: ["TÜMÜ", "A", "B", "C", "D"], defaultValue: "TÜMÜ", globalModule: true, required: true },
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
          { id: "SÜRESİ", label: "SÜRESİ (MAX 45 DK)", type: "trainingDuration", required: true, placeholder: "Örn: 30 (otomatik dk eklenir)" },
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
        title: "EKİPMAN & DOLAP MALZEME TAKİP FORMU", prefix: "EKP", filterCol: "ARAÇ PLAKASI", filterLabel: "Tüm Araç Plakaları",
        columns: ["VARDİYA", "TARİH", "SAAT", "ARAÇ PLAKASI", "DOLAP", "MALZEME ADI", "ADET", "DURUM", "EKLEYEN PERSONEL", "DEĞİŞİM PLAKASI", "DEĞİŞİM TARİHİ", "DEĞİŞEN PERSONEL", "AÇIKLAMA"],
        fields: [
          { id: "VARDİYA", label: "VARDİYA", type: "select", options: ["A", "B", "C", "D"], defaultShift: true, required: true },
          { id: "ARAÇ PLAKASI", label: "ARAÇ PLAKASI", type: "select", source: "vehicles", required: true },
          { id: "DOLAP", label: "DOLAP", type: "select", options: DEFAULT_CABINETS.slice(), required: true },
          { id: "MALZEME ADI", label: "MALZEME ADI", type: "text", required: true },
          { id: "ADET", label: "ADET", type: "number", required: true },
          { id: "DURUM", label: "DURUM", type: "select", options: ["SAĞLAM", "EKSİK", "ARIZALI", "DEĞİŞTİRİLDİ"], required: true },
          { id: "EKLEYEN PERSONEL", label: "EKLEYEN PERSONEL", type: "select", source: "personnel", required: true },
          { id: "TARİH", label: "TARİH", type: "date" },
          { id: "SAAT", label: "SAAT", type: "time" },
          { id: "DEĞİŞİM PLAKASI", label: "DEĞİŞİM PLAKASI", type: "select", source: "vehicles", allowEmpty: true },
          { id: "DEĞİŞİM TARİHİ", label: "DEĞİŞİM TARİHİ", type: "date", allowEmpty: true },
          { id: "DEĞİŞEN PERSONEL", label: "DEĞİŞEN PERSONEL", type: "select", source: "personnel", allowEmpty: true },
          { id: "AÇIKLAMA", label: "AÇIKLAMA", type: "textarea", span2: true }
        ]
      },
      Arac_Arizalari: {
        title: "ARAÇ ARIZA KAYIT FORMU & LİSTESİ", prefix: "ARZ", filterCol: "DURUM", filterLabel: "Tüm Durumlar",
        columns: ["SIRA NO", "VARDİYA", "ARAÇ PLAKASI", "DURUM", "ARIZA TARİHİ", "ONARIM TARİHİ", "KAYIT EDEN PERSONEL", "ONARAN YETKİLİ/FİRMA", "ARIZA AÇIKLAMASI"],
        fields: [
          { id: "SIRA NO", label: "SIRA NO (OTOMATİK)", type: "readonly" },
          { id: "VARDİYA", label: "VARDİYA", type: "select", options: ["A", "B", "C", "D"], defaultShift: true, required: true },
          { id: "ARAÇ PLAKASI", label: "ARAÇ PLAKASI", type: "select", source: "vehicles", required: true },
          { id: "DURUM", label: "DURUM", type: "select", options: ["ARIZALI", "SERVİSTE", "ONARILDI"], required: true },
          { id: "ARIZA TARİHİ", label: "ARIZA TARİHİ", type: "date", required: true },
          { id: "ONARIM TARİHİ", label: "ONARIM TARİHİ", type: "date", allowEmpty: true },
          { id: "KAYIT EDEN PERSONEL", label: "KAYIT EDEN PERSONEL", type: "select", source: "personnel", required: true },
          { id: "ONARAN YETKİLİ/FİRMA", label: "ONARAN YETKİLİ/FİRMA", type: "text" },
          { id: "ARIZA AÇIKLAMASI", label: "ARIZA AÇIKLAMASI", type: "textarea", required: true, span2: true }
        ]
      }
    };

    function getShiftScopedRecords(moduleKey) {
      const list = state.modules[moduleKey] || [];
      if (moduleKey === "Firmalar" || isAdminUser()) return list;
      return list.filter(r => { const rawV = String(r["VARDİYA"] || r.vardiya || "A").toUpperCase().trim(); return rawV === "TÜMÜ" || normalizeShift(rawV) === activeShift; });
    }
    function getSeqStorageKey(moduleKey) {
      return `portal_max_seq_${moduleKey}`;
    }
    function getNextSequentialNo(moduleKey, prefix) {
      const rows = state.modules[moduleKey] || [];
      let maxNum = 0;
      rows.forEach(r => {
        const m = String(r["SIRA NO"] || "").match(/(\d+)$/);
        if (m) {
          const n = parseInt(m[1], 10);
          if (n > maxNum) maxNum = n;
        }
      });
      const savedMax = parseInt(localStorage.getItem(getSeqStorageKey(moduleKey)) || "0", 10);
      if (!isNaN(savedMax) && savedMax > maxNum) maxNum = savedMax;
      localStorage.setItem(getSeqStorageKey(moduleKey), String(maxNum));
      return `${prefix}-${String(maxNum + 1).padStart(4, "0")}`;
    }

    function initOrUpdateHydrantMap(retryCount = 0) {
      const mapEl = document.getElementById("hydrant-map-container");
      if (!mapEl || typeof L === "undefined") return;
      const rect = mapEl.getBoundingClientRect();
      if ((rect.width === 0 || rect.height === 0) && retryCount < 8) {
        requestAnimationFrame(() => initOrUpdateHydrantMap(retryCount + 1));
        return;
      }
      try {
        if (hydrantMapInstance && hydrantMapInstance.getContainer() !== mapEl) {
          if (hydrantResizeObserver) {
            hydrantResizeObserver.disconnect();
            hydrantResizeObserver = null;
          }
          hydrantMapInstance.remove();
          hydrantMapInstance = null;
          hydrantMarkersLayer = null;
          hydrantUserLayer = null;
        }
        if (!hydrantMapInstance) {
          hydrantMapInstance = L.map(mapEl, { preferCanvas: true }).setView([37.0715, 35.4210], 13);
          const tileLayer = L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", { attribution: "&copy; OpenStreetMap", maxZoom: 19 });
          tileLayer.on("tileerror", () => {
            try { hydrantMapInstance.invalidateSize(); } catch (e) {}
          });
          tileLayer.addTo(hydrantMapInstance);
          hydrantMarkersLayer = L.layerGroup().addTo(hydrantMapInstance);
          hydrantUserLayer = L.layerGroup().addTo(hydrantMapInstance);
          if (typeof ResizeObserver !== "undefined") {
            hydrantResizeObserver = new ResizeObserver(() => {
              if (hydrantMapInstance && activeModuleKey === "Hidrant") {
                try { hydrantMapInstance.invalidateSize({ animate: false }); } catch (e) {}
              }
            });
            hydrantResizeObserver.observe(mapEl);
          }
        }
        hydrantMarkersLayer.clearLayers();
        hydrantMarkersByRow = {};
        const rows = getFilteredModuleRecords("Hidrant").filter(r => {
          if (activeHydrantStatusFilter === "ALL") return true;
          return String(r["DURUM"] || "").toLowerCase().trim() === activeHydrantStatusFilter.toLowerCase().trim();
        });
        const bounds = [];
        rows.forEach(r => {
          const coords = parseLatLng(r["KONUM"]);
          if (!coords) return;
          const st = getHydrantStatusStyle(r["DURUM"]);
          const icon = L.divIcon({
            className: "hydrant-pin-marker",
            html: `<div class="hydrant-pin-bubble" style="background:${st.color};"><i class="fa-solid ${st.icon}"></i></div>`,
            iconSize: [28, 28],
            iconAnchor: [14, 28]
          });
          const distTxt = userCurrentCoords ? `<br/>Mesafe: <b>${calculateDistanceKm(userCurrentCoords.lat, userCurrentCoords.lng, coords.lat, coords.lng).toFixed(2)} km</b>` : "";
          const popupHtml = `<div class="hydrant-popup-box"><strong>${escapeHtml(r["SIRA NO"] || "HİDRANT")} (${escapeHtml(normalizeShift(r["VARDİYA"]))} V)</strong>Durum: <b>${escapeHtml(r["DURUM"] || "-")}</b> • Basınç: <b>${escapeHtml(r["BASINC"] || "-")}</b><br/>${escapeHtml(r["ADRES"] || "")}${distTxt}<br/><button type="button" class="hydrant-popup-btn" onclick="navigateFromCurrentLocationToCoords(${coords.lat},${coords.lng})"><i class="fa-solid fa-route"></i> Yol Tarifi</button></div>`;
          const marker = L.marker([coords.lat, coords.lng], { icon }).bindPopup(popupHtml).addTo(hydrantMarkersLayer);
          hydrantMarkersByRow[r._rowIndex] = marker;
          bounds.push([coords.lat, coords.lng]);
        });
        hydrantUserLayer.clearLayers();
        if (userCurrentCoords) {
          L.circleMarker([userCurrentCoords.lat, userCurrentCoords.lng], { radius: 8, color: "#ffffff", weight: 2, fillColor: "#2563eb", fillOpacity: 1 }).bindPopup("<b>Mevcut Konumunuz</b>").addTo(hydrantUserLayer);
          bounds.push([userCurrentCoords.lat, userCurrentCoords.lng]);
        }
        if (bounds.length) {
          try { hydrantMapInstance.fitBounds(bounds, { padding: [30, 30], maxZoom: 16 }); } catch (e) {}
        }
        setTimeout(() => { if (hydrantMapInstance) hydrantMapInstance.invalidateSize({ animate: false }); }, 160);
      } catch (e) {
        if (retryCount < 3) setTimeout(() => initOrUpdateHydrantMap(retryCount + 1), 250);
      }
    }

    function setHydrantStatusFilter(statusKey, btnEl) {
      activeHydrantStatusFilter = statusKey;
      document.querySelectorAll(".hydrant-filter-pill").forEach(p => p.classList.remove("active"));
      if (btnEl) btnEl.classList.add("active");
      initOrUpdateHydrantMap();
    }

    function renderModuleWorkspace(moduleKey, prefillValues = null) {
      const cfg = MODULE_CONFIGS[moduleKey]; if (!cfg) return;
      const container = document.getElementById("module-workspace-content"), now = new Date();
      const personnelNames = getActivePersonnelNames(), vehiclePlates = getActiveVehiclePlates();
      const isEditing = editingRecordRowIndex !== null;
      const existingRow = isEditing ? (state.modules[moduleKey] || []).find(r => Number(r._rowIndex) === Number(editingRecordRowIndex)) : null;
      const nextSerial = isEditing && existingRow ? (existingRow["SIRA NO"] || getNextSequentialNo(moduleKey, cfg.prefix)) : getNextSequentialNo(moduleKey, cfg.prefix);
      lastAutoFilledCompanyAddress = ""; lastMatchedCompanyName = "";
      const isGlobalModule = (moduleKey === "Firmalar");
      const loggedInPersonName = getLoggedInPersonnelName();
      const autoReporterFields = new Set([
        "KAYIT EDEN PERSONEL",
        "EKLEYEN PERSONEL",
        "PERSONEL",
        "EĞİTMEN"
      ]);

      const fieldsHtml = cfg.fields.map(f => {
        const fid = "jf_" + f.id.replace(/[^a-zA-Z0-9]/g, "_"), spanClass = f.span2 ? "java-field span-2" : "java-field";
        let val = prefillValues ? (prefillValues[f.id] ?? "") : (existingRow ? (existingRow[f.id] ?? "") : "");
        if (f.id === "SIRA NO" && !val) val = nextSerial;
        if (f.id === "VARDİYA" && !val) val = f.globalModule ? "TÜMÜ" : activeShift;
        if (f.type === "date" && !val && !f.allowEmpty && !isEditing) val = formatDateTR(now);
        if (f.type === "time" && !val && !isEditing) val = formatTimeTR(now);
        if (f.type === "readonly") return `<div class="${spanClass}"><label class="java-label">${escapeHtml(f.label)}</label><input type="text" id="${fid}" class="java-input" value="${escapeHtml(val)}" readonly /></div>`;
        if (f.type === "textarea") return `<div class="${spanClass}"><label class="java-label">${escapeHtml(f.label)}</label><textarea id="${fid}" class="java-textarea" ${f.required ? "required" : ""}>${escapeHtml(val)}</textarea></div>`;
        if (f.type === "date") return `<div class="${spanClass}"><label class="java-label">${escapeHtml(f.label)}</label><input type="date" id="${fid}" class="java-input" value="${escapeHtml(val ? toIsoDateInput(val) : "")}" ${f.required ? "required" : ""} /></div>`;
        if (f.type === "time") return `<div class="${spanClass}"><label class="java-label">${escapeHtml(f.label)}</label><input type="time" id="${fid}" class="java-input" value="${escapeHtml(val ? normalizeTimeInput(val) : "")}" ${f.required ? "required" : ""} /></div>`;
        if (f.type === "location") return `<div class="${spanClass}"><label class="java-label">${escapeHtml(f.label)}</label><div class="java-input-group"><input type="text" id="${fid}" class="java-input" value="${escapeHtml(val)}" placeholder="${escapeHtml(f.placeholder || "")}" /><button type="button" class="j-btn j-btn-blue j-btn-sm" onclick="fetchHydrantLocationToInput('${fid}', this)"><i class="fa-solid fa-location-crosshairs"></i> Konum Çek</button><button type="button" class="j-btn j-btn-dark j-btn-sm" onclick="openLocationPickerModal('${fid}')"><i class="fa-solid fa-map-pin"></i> Haritada Seç</button></div></div>`;
        if (f.type === "trainingDuration") return `<div class="${spanClass}"><label class="java-label">${escapeHtml(f.label)}</label><input type="text" id="${fid}" class="java-input" inputmode="numeric" value="${escapeHtml(val)}" placeholder="${escapeHtml(f.placeholder || "Örn: 30")}" oninput="handleTrainingDurationInput(this)" onblur="handleTrainingDurationBlur(this)" ${f.required ? "required" : ""} /></div>`;
        if (f.type === "select") {
          if (f.id === "VARDİYA") {
            const opts = isGlobalModule ? ["TÜMÜ", "A", "B", "C", "D"] : SHIFTS;
            const selVal = isGlobalModule ? normalizeShiftOrAll(val || "TÜMÜ") : normalizeShift(val || activeShift);
            const disAttr = (!isAdminUser() && !isGlobalModule) ? "disabled" : "";
            return `<div class="${spanClass}"><label class="java-label">${escapeHtml(f.label)}</label><select id="${fid}" class="java-select" ${disAttr} required>${opts.map(o => `<option value="${o}" ${selVal === o ? "selected" : ""}>${o === "TÜMÜ" ? "TÜM VARDİYALAR" : o + " VARDİYASI"}</option>`).join("")}</select></div>`;
          }
          let opts = f.source === "personnel" ? personnelNames.slice() : (f.source === "vehicles" ? vehiclePlates.slice() : (f.options || []).slice());
          if (!isEditing && !val && f.source === "personnel" && loggedInPersonName && autoReporterFields.has(f.id)) {
            val = loggedInPersonName;
          }
          if (val && !opts.includes(val)) opts.unshift(val);
          return `<div class="${spanClass}"><label class="java-label">${escapeHtml(f.label)}</label><select id="${fid}" class="java-select" ${f.required ? "required" : ""}><option value="">Seçiniz...</option>${opts.map(o => `<option value="${escapeHtml(o)}" ${val === o ? "selected" : ""}>${escapeHtml(o)}</option>`).join("")}</select></div>`;
        }
        if (f.type === "checkboxes") {
          const selectedSet = new Set(String(val || "").split(",").map(x => x.trim()).filter(Boolean));
          if (!isEditing && !selectedSet.size && f.source === "personnel" && loggedInPersonName && autoReporterFields.has(f.id)) {
            selectedSet.add(loggedInPersonName);
          }
          return `<div class="${spanClass}"><label class="java-label">${escapeHtml(f.label)}</label><div class="checkbox-grid" id="${fid}_group">${personnelNames.map(p => `<label class="chk-item"><input type="checkbox" name="${fid}" value="${escapeHtml(p)}" ${selectedSet.has(p) ? "checked" : ""} /><span>${escapeHtml(p)}</span></label>`).join("")}</div></div>`;
        }
        return `<div class="${spanClass}"><label class="java-label">${escapeHtml(f.label)}</label><input type="${f.type || "text"}" id="${fid}" class="java-input" value="${escapeHtml(val)}" placeholder="${escapeHtml(f.placeholder || "")}" ${f.datalist === "companies" ? `list="registered_companies_datalist"` : ""} ${f.onInputFn ? `oninput="${f.onInputFn}"` : ""} ${f.required ? "required" : ""} /></div>`;
      }).join("");

      const datalistHtml = (moduleKey === "Gunluk_Log") ? `<datalist id="registered_companies_datalist">${(state.modules.Firmalar || []).map(f => f["FİRMA ADI"] ? `<option value="${escapeHtml(f["FİRMA ADI"])}">${escapeHtml(f["ADRES"] || "")}</option>` : "").join("")}</datalist>` : "";
      const filterSet = Array.from(new Set(getShiftScopedRecords(moduleKey).map(r => String(r[cfg.filterCol] || "").trim()).filter(Boolean)));
      const mapHtml = (moduleKey === "Hidrant") ? `
        <div class="java-card">
          <div class="java-card-header">
            <div class="java-card-title"><i class="fa-solid fa-map-location-dot"></i> HİDRANT HARİTASI</div>
            <button type="button" class="j-btn j-btn-blue j-btn-sm" onclick="locateUserAndFindNearestHydrant(this)"><i class="fa-solid fa-location-crosshairs"></i> Konumumu Bul</button>
          </div>
          <div class="hydrant-legend">
            <button type="button" class="hydrant-filter-pill ${activeHydrantStatusFilter === "ALL" ? "active" : ""}" onclick="setHydrantStatusFilter('ALL', this)">Tümü</button>
            <button type="button" class="hydrant-filter-pill ${activeHydrantStatusFilter === "Faal" ? "active" : ""}" onclick="setHydrantStatusFilter('Faal', this)"><span class="hydrant-dot" style="background:#16a34a;"></span> Faal</button>
            <button type="button" class="hydrant-filter-pill ${activeHydrantStatusFilter === "Gayrifaal" ? "active" : ""}" onclick="setHydrantStatusFilter('Gayrifaal', this)"><span class="hydrant-dot" style="background:#dc2626;"></span> Gayrifaal</button>
            <button type="button" class="hydrant-filter-pill ${activeHydrantStatusFilter === "Bakım gerekli" ? "active" : ""}" onclick="setHydrantStatusFilter('Bakım gerekli', this)"><span class="hydrant-dot" style="background:#d97706;"></span> Bakım</button>
            <button type="button" class="hydrant-filter-pill ${activeHydrantStatusFilter === "Peyzaj" ? "active" : ""}" onclick="setHydrantStatusFilter('Peyzaj', this)"><span class="hydrant-dot" style="background:#0d9488;"></span> Peyzaj</button>
          </div>
          <div id="hydrant-map-container"></div>
        </div>` : "";

      const exportButtonsHtml = `
        <button type="button" class="j-btn j-btn-red j-btn-sm" onclick="exportModulePdf('${moduleKey}')"><i class="fa-solid fa-file-pdf"></i> PDF İndir</button>
        <button type="button" class="j-btn j-btn-green j-btn-sm" onclick="exportModuleExcel('${moduleKey}')"><i class="fa-solid fa-file-excel"></i> Excel İndir</button>
        <button type="button" class="j-btn j-btn-blue j-btn-sm" onclick="emailModuleReport('${moduleKey}')"><i class="fa-solid fa-envelope"></i> Mail Gönder</button>
      `;

      container.innerHTML = `
        <div class="java-card">
          <div class="java-card-header">
            <div class="java-card-title"><i class="fa-solid fa-pen-to-square"></i> ${escapeHtml(cfg.title)} (${isGlobalModule ? "ORTAK" : activeShift + " VARDİYA"})</div>
            ${isEditing ? `<button type="button" class="j-btn j-btn-amber j-btn-sm" onclick="cancelModuleEdit('${moduleKey}')">Düzenlemeden Vazgeç</button>` : ""}
          </div>
          <form id="moduleEntryForm" onsubmit="submitModuleForm(event, '${moduleKey}')">
            <div class="java-form-grid">${fieldsHtml}</div>
            ${datalistHtml}
            <div class="btn-row-java">
              <button type="submit" class="j-btn ${isEditing ? "j-btn-amber" : "j-btn-green"}"><i class="fa-solid ${isEditing ? "fa-check" : "fa-floppy-disk"}"></i> ${isEditing ? "Güncelle" : "Kaydet"}</button>
              <button type="button" class="j-btn j-btn-light" onclick="renderModuleWorkspace('${moduleKey}')">Temizle</button>
            </div>
          </form>
        </div>
        ${mapHtml}
        <div class="java-card">
          <div class="java-card-header">
            <div class="java-card-title"><i class="fa-solid fa-table-list"></i> KAYIT LİSTESİ (<span id="mod-rec-count">0</span>)</div>
            <div style="display:flex;gap:6px;flex-wrap:wrap;align-items:center;">
              ${exportButtonsHtml}
              <button type="button" class="j-btn j-btn-light j-btn-sm" onclick="syncAllFromSheet(true)"><i class="fa-solid fa-rotate"></i> Yenile</button>
            </div>
          </div>
          <div class="filter-bar-java">
            <input type="text" id="mf_search" class="java-input" placeholder="Genel arama..." oninput="renderModuleRecordsTable('${moduleKey}')" />
            <input type="date" id="mf_start_date" class="java-input" onchange="renderModuleRecordsTable('${moduleKey}')" />
            <input type="date" id="mf_end_date" class="java-input" onchange="renderModuleRecordsTable('${moduleKey}')" />
            <select id="mf_filter_col" class="java-select" onchange="renderModuleRecordsTable('${moduleKey}')"><option value="">${escapeHtml(cfg.filterLabel)}</option>${filterSet.map(v => `<option value="${escapeHtml(v)}">${escapeHtml(v)}</option>`).join("")}</select>
            ${isAdminUser() ? `<select id="mf_shift_filter" class="java-select" onchange="renderModuleRecordsTable('${moduleKey}')"><option value="">Tüm Vardiyalar</option><option value="A">A Vardiyası</option><option value="B">B Vardiyası</option><option value="C">C Vardiyası</option><option value="D">D Vardiyası</option></select>` : ""}
            <button type="button" class="j-btn j-btn-dark" onclick="clearModuleFilters('${moduleKey}')">Filtreyi Sıfırla</button>
          </div>
          <div class="data-table-wrap"><table class="records-table"><thead><tr><th>#</th>${cfg.columns.map(c => `<th>${escapeHtml(c)}</th>`).join("")}<th>İşlemler</th></tr></thead><tbody id="module-records-tbody"></tbody></table></div>
        </div>
      `;
      renderModuleRecordsTable(moduleKey);
      if (moduleKey === "Hidrant") {
        requestAnimationFrame(() => initOrUpdateHydrantMap());
        if (!isEditing) { const kInp = document.getElementById("jf_KONUM"); if (kInp && !kInp.value.trim()) fetchHydrantLocationToInput("jf_KONUM", null, true); }
      }
    }

    function clearModuleFilters(moduleKey) { ["mf_search", "mf_start_date", "mf_end_date", "mf_filter_col", "mf_shift_filter"].forEach(id => { const el = document.getElementById(id); if (el) el.value = ""; }); renderModuleRecordsTable(moduleKey); }
    function getFilteredModuleRecords(moduleKey) {
      const cfg = MODULE_CONFIGS[moduleKey]; if (!cfg) return [];
      const rows = getShiftScopedRecords(moduleKey).slice().reverse();
      const q = (document.getElementById("mf_search")?.value || "").toLowerCase().trim(), startIso = document.getElementById("mf_start_date")?.value || "", endIso = document.getElementById("mf_end_date")?.value || "", fVal = document.getElementById("mf_filter_col")?.value || "", shFilter = document.getElementById("mf_shift_filter")?.value || "";
      return rows.filter(r => {
        if (shFilter && normalizeShift(r["VARDİYA"] || "A") !== shFilter) return false;
        if (fVal && String(r[cfg.filterCol] || "").trim() !== fVal) return false;
        if (startIso || endIso) {
          const recIso = toIsoDateInput(r["TARİH"] || r["KAYIT TARİHİ"] || r["EĞİTİM TARİHİ"] || r["YAYINLANMA TARİHİ"] || r["ARIZA TARİHİ"] || "");
          if (recIso && startIso && recIso < startIso) return false;
          if (recIso && endIso && recIso > endIso) return false;
        }
        if (q && !cfg.columns.map(c => String(r[c] ?? "")).join(" ").toLowerCase().includes(q)) return false;
        return true;
      });
    }

    function renderModuleRecordsTable(moduleKey) {
      const cfg = MODULE_CONFIGS[moduleKey], tbody = document.getElementById("module-records-tbody"), countEl = document.getElementById("mod-rec-count");
      if (!cfg || !tbody) return;
      const filtered = getFilteredModuleRecords(moduleKey);
      if (countEl) countEl.innerText = filtered.length;
      if (!filtered.length) { tbody.innerHTML = `<tr><td colspan="${cfg.columns.length + 2}" style="text-align:center;color:#64748b;padding:18px;">Kayıt bulunamadı.</td></tr>`; return; }
      tbody.innerHTML = filtered.map((r, idx) => `<tr><td>${idx + 1}</td>${cfg.columns.map(col => {
        const raw = r[col] ?? "";
        if (col === "SUNUM LİNKİ" && raw) { const url = normalizeExternalUrl(raw); return url ? `<td><a href="${escapeHtml(url)}" target="_blank" rel="noopener noreferrer" class="j-btn j-btn-blue j-btn-sm">Aç</a></td>` : `<td>${escapeHtml(raw)}</td>`; }
        if (col === "KONUM" && raw) {
          const coords = parseLatLng(raw);
          if (coords) {
            return `<td style="white-space:nowrap;"><button type="button" class="j-btn j-btn-blue j-btn-sm" onclick="focusRecordLocationOnMap('${moduleKey}', ${r._rowIndex}, ${coords.lat}, ${coords.lng})" title="${escapeHtml(raw)}"><i class="fa-solid fa-location-dot"></i> Haritada Göster</button></td>`;
          }
          return `<td>${escapeHtml(raw)}</td>`;
        }
        if (isDateColumnName(col) && raw) return `<td>${escapeHtml(normalizeDateInput(raw))}</td>`;
        if (isTimeColumnName(col) && raw) return `<td>${escapeHtml(normalizeTimeInput(raw))}</td>`;
        return `<td>${escapeHtml(raw)}</td>`;
      }).join("")}<td style="white-space:nowrap;"><button type="button" class="j-btn j-btn-blue j-btn-sm" onclick="editModuleRecord('${moduleKey}', ${r._rowIndex})">Düzenle</button> <button type="button" class="j-btn j-btn-red j-btn-sm" onclick="deleteModuleRecord('${moduleKey}', ${r._rowIndex})">Sil</button></td></tr>`).join("");
      if (moduleKey === "Hidrant") initOrUpdateHydrantMap();
    }

    function collectModuleFormValues(moduleKey) {
      const cfg = MODULE_CONFIGS[moduleKey], record = {};
      cfg.fields.forEach(f => {
        const fid = "jf_" + f.id.replace(/[^a-zA-Z0-9]/g, "_");
        if (f.type === "checkboxes") record[f.id] = Array.from(document.querySelectorAll(`input[name="${fid}"]:checked`)).map(c => c.value).join(", ");
        else if (f.type === "date") { const raw = document.getElementById(fid)?.value || ""; record[f.id] = raw ? normalizeDateInput(raw) : ""; }
        else if (f.type === "time") { const raw = document.getElementById(fid)?.value || ""; record[f.id] = raw ? normalizeTimeInput(raw) : ""; }
        else record[f.id] = (document.getElementById(fid)?.value ?? "").trim();
      });
      if (moduleKey === "Egitimler" && record["SÜRESİ"]) {
        const maxMin = Number(state.settings.maxTrainingMinutes || 45);
        const num = parseInt(String(record["SÜRESİ"]).replace(/\D/g, ""), 10);
        if (!isNaN(num)) record["SÜRESİ"] = `${Math.min(Math.max(num, 1), maxMin)} dk`;
      }
      if (moduleKey === "Firmalar") record["VARDİYA"] = record["VARDİYA"] ? normalizeShiftOrAll(record["VARDİYA"]) : "TÜMÜ";
      else record["VARDİYA"] = isAdminUser() ? normalizeShift(record["VARDİYA"] || activeShift) : activeShift;
      return record;
    }

    async function submitModuleForm(ev, moduleKey) {
      ev.preventDefault();
      if (moduleKey === "Gunluk_Log") handleGunlukLogPlaceInput();
      const record = collectModuleFormValues(moduleKey);
      if (moduleKey === "Egitimler") {
        const maxMin = Number(state.settings.maxTrainingMinutes || 45);
        const num = parseInt(String(record["SÜRESİ"] || "").replace(/\D/g, ""), 10);
        if (isNaN(num) || num < 1 || num > maxMin) {
          alert(`Eğitim süresi 1 ile ${maxMin} dakika arasında olmalıdır.`);
          return;
        }
        record["SÜRESİ"] = `${num} dk`;
      }
      const doSave = async () => {
        const res = await apiPost({ action: editingRecordRowIndex !== null ? "updateRecord" : "addRecord", module: moduleKey, rowIndex: editingRecordRowIndex, record });
        if (res && res.ok) {
          if (editingRecordRowIndex === null && record["SIRA NO"]) {
            const m = String(record["SIRA NO"]).match(/(\d+)$/);
            if (m) {
              const curNum = parseInt(m[1], 10);
              const prevNum = parseInt(localStorage.getItem(getSeqStorageKey(moduleKey)) || "0", 10);
              if (curNum > prevNum) localStorage.setItem(getSeqStorageKey(moduleKey), String(curNum));
            }
          }
          editingRecordRowIndex = null;
          applyServerData(res);
          renderModuleWorkspace(moduleKey);
        }
      };
      if (editingRecordRowIndex !== null || moduleKey === "Egitimler") requestProtectedAction("İşlem Yetkili Şifresi", doSave, record["VARDİYA"]);
      else await doSave();
    }
    function editModuleRecord(moduleKey, rowIndex) { const row = (state.modules[moduleKey] || []).find(r => Number(r._rowIndex) === Number(rowIndex)); requestProtectedAction("Kayıt Düzenleme Şifresi", () => { editingRecordRowIndex = Number(rowIndex); renderModuleWorkspace(moduleKey); }, normalizeShift(row?.["VARDİYA"] || activeShift)); }
    function cancelModuleEdit(moduleKey) { editingRecordRowIndex = null; renderModuleWorkspace(moduleKey); }
    function deleteModuleRecord(moduleKey, rowIndex) { const row = (state.modules[moduleKey] || []).find(r => Number(r._rowIndex) === Number(rowIndex)); requestProtectedAction("Kayıt Silme Şifresi", async () => { const res = await apiPost({ action: "deleteRecord", module: moduleKey, rowIndex: Number(rowIndex) }); if (res && res.ok) applyServerData(res); }, normalizeShift(row?.["VARDİYA"] || activeShift)); }

    async function locateUserAndFindNearestHydrant(btnEl) {
      const prevHtml = btnEl ? btnEl.innerHTML : "";
      if (btnEl) { btnEl.disabled = true; btnEl.innerHTML = `<i class="fa-solid fa-spinner fa-spin"></i> Aranıyor...`; }
      try {
        const coords = await getCurrentDeviceCoords();
        userCurrentCoords = coords;
        initOrUpdateHydrantMap();
        const rows = getFilteredModuleRecords("Hidrant");
        let nearest = null, minDist = Infinity;
        rows.forEach(r => {
          const c = parseLatLng(r["KONUM"]);
          if (!c) return;
          const d = calculateDistanceKm(coords.lat, coords.lng, c.lat, c.lng);
          if (d < minDist) { minDist = d; nearest = r; }
        });
        if (nearest && hydrantMarkersByRow[nearest._rowIndex]) {
          const m = hydrantMarkersByRow[nearest._rowIndex];
          hydrantMapInstance.setView(m.getLatLng(), 17);
          m.openPopup();
        }
      } catch (e) {
        alert("Konum alınamadı. Lütfen cihaz konum iznini kontrol edin.");
      } finally {
        if (btnEl) { btnEl.disabled = false; btnEl.innerHTML = prevHtml; }
      }
    }

    function focusHydrantPinOnMap(rowIndex) {
      if (!hydrantMapInstance) initOrUpdateHydrantMap();
      const mapEl = document.getElementById("hydrant-map-container");
      if (mapEl) mapEl.scrollIntoView({ behavior: "smooth", block: "center" });
      const marker = hydrantMarkersByRow[rowIndex];
      if (marker) {
        hydrantMapInstance.setView(marker.getLatLng(), 17);
        marker.openPopup();
      }
    }

    function focusRecordLocationOnMap(moduleKey, rowIndex, lat, lng) {
      if (moduleKey === "Hidrant") {
        focusHydrantPinOnMap(rowIndex);
        return;
      }
      window.open(`https://www.google.com/maps?q=${encodeURIComponent(`${lat},${lng}`)}`, "_blank", "noopener,noreferrer");
    }

    function getModuleExportMatrix(moduleKey) {
      const cfg = MODULE_CONFIGS[moduleKey];
      const rows = getFilteredModuleRecords(moduleKey);
      const headers = ["#"].concat(cfg.columns);
      const body = rows.map((r, i) => [i + 1].concat(cfg.columns.map(col => {
        const raw = r[col] ?? "";
        if (!raw) return "";
        if (isDateColumnName(col)) return normalizeDateInput(raw);
        if (isTimeColumnName(col)) return normalizeTimeInput(raw);
        return String(raw);
      })));
      return { cfg, rows, headers, body };
    }

    function exportModulePdf(moduleKey) {
      requestProtectedAction("PDF Çıktı Şifresi", () => {
        const { cfg, rows, headers, body } = getModuleExportMatrix(moduleKey);
        if (!rows.length) { alert("Dışa aktarılacak kayıt bulunamadı."); return; }
        const stage = document.getElementById("print-export-stage");
        if (!stage) return;
        const nowStr = `${formatDateTR(new Date())} ${formatTimeTR(new Date())}`;
        stage.innerHTML = `
          <div class="print-sheet-header">
            <h1>${escapeHtml(cfg.title)} (${escapeHtml(activeShift)} VARDİYASI)</h1>
            <div class="print-sheet-meta">
              Murat ORTAÇ İtfaiye Portal<br/>
              Tarih: ${escapeHtml(nowStr)} • Kayıt: ${rows.length}
            </div>
          </div>
          <table class="print-sheet-table">
            <thead><tr>${headers.map(h => `<th>${escapeHtml(h)}</th>`).join("")}</tr></thead>
            <tbody>${body.map(tr => `<tr>${tr.map(td => `<td>${escapeHtml(td)}</td>`).join("")}</tr>`).join("")}</tbody>
          </table>
        `;
        setTimeout(() => { window.print(); }, 120);
      });
    }

    function exportModuleExcel(moduleKey) {
      requestProtectedAction("Excel Çıktı Şifresi", () => {
        const { cfg, rows, headers, body } = getModuleExportMatrix(moduleKey);
        if (!rows.length) { alert("Dışa aktarılacak kayıt bulunamadı."); return; }
        const fileName = `${moduleKey}_${activeShift}_Vardiya_${formatDateTR(new Date()).replace(/\./g, "-")}.xlsx`;
        if (typeof XLSX !== "undefined") {
          const aoa = [headers].concat(body);
          const ws = XLSX.utils.aoa_to_sheet(aoa);
          const wb = XLSX.utils.book_new();
          XLSX.utils.book_append_sheet(wb, ws, cfg.prefix || "Rapor");
          XLSX.writeFile(wb, fileName);
        } else {
          const csv = [headers].concat(body).map(row => row.map(cell => `"${String(cell).replace(/"/g, '""')}"`).join(";")).join("\n");
          const blob = new Blob(["\uFEFF" + csv], { type: "text/csv;charset=utf-8;" });
          const url = URL.createObjectURL(blob);
          const a = document.createElement("a");
          a.href = url;
          a.download = fileName.replace(".xlsx", ".csv");
          document.body.appendChild(a);
          a.click();
          document.body.removeChild(a);
          URL.revokeObjectURL(url);
        }
      });
    }

    function emailModuleReport(moduleKey) {
      requestProtectedAction("Mail Gönderim Şifresi", () => {
        const { cfg, rows, headers, body } = getModuleExportMatrix(moduleKey);
        const toMail = state.settings.adminEmail || "personelegitmeni@gmail.com";
        const subject = encodeURIComponent(`${cfg.title} - ${activeShift} Vardiyası (${formatDateTR(new Date())})`);
        const lines = body.slice(0, 25).map(row => headers.map((h, i) => `${h}: ${row[i]}`).join(" | "));
        const extra = rows.length > 25 ? `\n... toplam ${rows.length} kayıt.` : "";
        const mailBody = encodeURIComponent(`Merhaba,\n\n${cfg.title} (${activeShift} Vardiyası) kayıt özeti:\n\n${lines.join("\n")}${extra}\n\nMurat ORTAÇ İtfaiye Portal`);
        window.location.href = `mailto:${toMail}?subject=${subject}&body=${mailBody}`;
      });
    }
  </script>
</body>
</html>
