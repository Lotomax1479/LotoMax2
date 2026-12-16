<!doctype html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#facc15">
  <title>LotoMax | Lotería virtual</title>
  <meta name="claude:search" content="LotoMax Aurora: lotería virtual con créditos de práctica. Los jugadores compran tickets de sorteos Aurora y ven los resultados; el administrador y los subagentes gestionan clientes, billeteras y reportes. Estilo azul marino y dorado.">
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
<script>
    tailwind.config = {
      theme: { extend: {
        colors: { navy: "#10234b", gold: "#facc15", skydeep: "#1768ac" },
        boxShadow: { soft: "0 18px 50px rgba(16,35,75,.10)" }
      }}
    }
  </script>
  <style>
    body { background: #f4f7fb; }
    .glass { background: rgba(255,255,255,.92); backdrop-filter: blur(12px); }
    .ticket-ball { background: linear-gradient(145deg,#fff7bf,#facc15); box-shadow: inset 0 2px 3px #fff, 0 5px 12px #d5a90055; }
    .tab-active { background:#10234b; color:white; }
    .hidden-view { display:none !important; }
    button:disabled { opacity:.45; cursor:not-allowed; }
    /* Experiencia de juego dinámica: estilo Aurora, distinto al video de referencia */
    .aurora-card{position:relative;overflow:hidden;border:1px solid rgba(96,165,250,.35);border-radius:24px;background:radial-gradient(circle at 85% 5%,rgba(45,212,191,.22),transparent 34%),linear-gradient(145deg,#101a35 0%,#111d3d 52%,#172b4e 100%);color:#f8fafc;box-shadow:0 18px 40px rgba(8,18,42,.18)}
    .aurora-card:before{content:"";position:absolute;inset:0;background:linear-gradient(110deg,transparent 20%,rgba(255,255,255,.045) 45%,transparent 70%);pointer-events:none}
    .aurora-reels{display:flex;align-items:center;justify-content:center;gap:9px;padding:14px;border-radius:18px;background:linear-gradient(135deg,#0a1023,#1d3159);border:1px solid rgba(125,211,252,.28);box-shadow:inset 0 0 24px #02061788}
    .aurora-reel{display:grid;place-items:center;width:58px;height:58px;border-radius:15px;background:linear-gradient(145deg,#f8fafc,#cbd5e1);color:#10234b;font-size:29px;box-shadow:inset 0 2px 5px white,0 5px 12px #02061788}
    .aurora-card.spinning .aurora-reel{animation:reelPulse .16s linear infinite}
    @keyframes reelPulse{50%{transform:translateY(-3px);filter:brightness(1.25)}}
    .aurora-progress{height:9px;border-radius:99px;background:#ffffff20;overflow:hidden}.aurora-progress>span{display:block;height:100%;border-radius:99px;background:linear-gradient(90deg,#2dd4bf,#facc15);box-shadow:0 0 14px #2dd4bf88;transition:width .45s ease}
    .aurora-btn{background:linear-gradient(90deg,#facc15,#f59e0b);color:#14213d;box-shadow:0 7px 18px #f59e0b33}.aurora-btn:active{transform:scale(.98)}
    .qty-control{display:flex;align-items:center;gap:12px;background:#ffffff12;border:1px solid #ffffff20;border-radius:12px;padding:5px}.qty-control button{width:30px;height:30px;border-radius:9px;background:#ffffff18;font-weight:900}
    .game-detail{border-top:1px solid #ffffff20;margin-top:14px;padding-top:12px}
    .game-chip{border:1px solid #ffffff20;background:#ffffff0d;border-radius:999px;padding:4px 9px;font-size:10px;color:#cbd5e1}
  .report-option{display:block;width:100%;text-align:left;padding:10px 4px;border-radius:10px;color:#e2e8f0;font-size:15px}.report-option:hover,.report-option.active{background:#263449}.report-option.hidden{display:none}

    /* Presentación cinematográfica de resultados */
    .draw-overlay{position:fixed;inset:0;z-index:1000;display:none;align-items:center;justify-content:center;padding:14px;background:rgba(3,8,24,.88);backdrop-filter:blur(10px)}
    .draw-overlay.open{display:flex;animation:drawFade .35s ease both}
    .draw-panel{width:min(760px,100%);max-height:92vh;overflow:auto;border:1px solid #facc1566;border-radius:26px;background:radial-gradient(circle at 50% 0%,#284779 0%,#101a35 48%,#080f22 100%);color:#fff;box-shadow:0 25px 90px #0009;position:relative}
    .draw-count{font-size:clamp(54px,13vw,100px);font-weight:1000;line-height:1;color:#facc15;text-shadow:0 0 30px #facc1588;animation:countPop .65s ease both}
    .draw-winner{opacity:0;transform:translateY(22px) scale(.94);animation:winnerReveal .65s cubic-bezier(.2,.8,.2,1) forwards}
    .podium-card{position:relative;overflow:hidden;border-radius:22px;padding:18px 12px;text-align:center;border:1px solid #ffffff30;background:linear-gradient(150deg,#263b63,#111c38);min-height:178px;display:flex;flex-direction:column;align-items:center;justify-content:center;box-shadow:0 12px 30px #0004}
    .podium-card.first{min-height:218px;border:2px solid #facc15;background:radial-gradient(circle at 50% 0%,#80651b,#25385c 65%,#111c38);box-shadow:0 0 32px #facc1540;transform:translateY(-12px)}
    .podium-card.second{border-color:#cbd5e1aa}.podium-card.third{border-color:#d97706aa}
    .podium-medal{font-size:38px;filter:drop-shadow(0 5px 8px #0005)}
    .draw-rank{font-size:10px;letter-spacing:.18em;font-weight:900;color:#cbd5e1;text-transform:uppercase}
    .draw-prize{font-weight:1000;color:#facc15;font-size:clamp(20px,4vw,29px)}
    .draw-minor{background:#ffffff0b;border:1px solid #ffffff18;border-radius:14px;padding:11px;opacity:0;animation:winnerReveal .5s ease forwards}
    @keyframes drawFade{from{opacity:0}to{opacity:1}} @keyframes countPop{0%{transform:scale(.45);opacity:0}65%{transform:scale(1.15)}100%{transform:scale(1);opacity:1}} @keyframes winnerReveal{to{opacity:1;transform:translateY(0) scale(1)}}
    .draw-spark{position:absolute;inset:0;pointer-events:none;background-image:radial-gradient(circle,#facc15 1.5px,transparent 2px),radial-gradient(circle,#5eead4 1px,transparent 2px);background-size:75px 75px,103px 103px;background-position:0 0,30px 40px;opacity:.28;animation:sparkMove 9s linear infinite}
    @keyframes sparkMove{to{background-position:75px 150px,133px 143px}}
    /* Historial de resultados compacto: ocupa menos espacio en móvil. */
    .results-compact #results-list{gap:8px!important}
    .results-compact #results-list>div{padding:8px!important;border-radius:10px!important}
    .results-compact #results-list>div>div:first-child{margin-bottom:6px!important}
    .results-compact #results-list .grid{gap:5px!important}
    .results-compact #results-list .grid>div{padding:6px!important;border-radius:8px!important}
    .results-compact #results-list .grid>div>div:first-child{font-size:9px!important;line-height:1.15}
    .results-compact #results-list .grid>div>div:nth-child(2){font-size:10px!important;line-height:1.2}
    .results-compact #results-list .grid>div>div:nth-child(3){font-size:10px!important;line-height:1.2}
    @media(prefers-reduced-motion:reduce){.draw-overlay,.draw-count,.draw-winner,.draw-minor,.draw-spark{animation:none!important;transition:none!important}.draw-winner,.draw-minor{opacity:1;transform:none}}
  </style>
</head>
<body class="min-h-screen text-slate-800">
  <header class="bg-navy text-white">
    <div class="max-w-7xl mx-auto px-4 py-4 flex items-center justify-between gap-4">
      <a href="#" class="flex items-center gap-3" aria-label="LotoMax inicio">
        <div class="w-11 h-11 rounded-2xl bg-gold text-navy grid place-items-center text-2xl font-black">L</div>
        <div><div class="font-black text-xl tracking-tight">LOTO<span class="text-gold">MAX</span></div><div class="text-xs text-blue-200">Tu suerte, tu momento</div></div>
      </a>
      <div id="header-account" class="hidden-view items-center gap-3">
        <div class="text-right hidden sm:block"><div id="header-name" class="font-bold text-sm"></div><div class="text-xs text-blue-200">Créditos disponibles</div></div>
        <div class="bg-white/10 border border-white/15 rounded-xl px-4 py-2 font-black text-gold" id="header-balance">Bs 0.00</div>
        <button id="notifications-open" type="button" class="relative text-sm bg-white/10 hover:bg-white/20 rounded-xl px-3 py-2" aria-label="Abrir notificaciones">🔔 <span id="notification-count" class="absolute -top-2 -right-2 min-w-5 h-5 px-1 rounded-full bg-rose-500 text-white text-[10px] font-black grid place-items-center">0</span></button><button id="logout-btn" class="text-sm bg-white/10 hover:bg-white/20 rounded-xl px-3 py-2">Salir</button>
      </div>
    </div>
  </header>

  <main class="max-w-7xl mx-auto px-4 py-8">
    <section id="auth-view" class="max-w-md mx-auto">
      <div class="text-center mb-7">
        <div class="inline-flex items-center gap-2 bg-yellow-100 text-yellow-800 rounded-full px-4 py-1.5 text-xs font-bold mb-4">★ PLATAFORMA DE LOTERÍA VIRTUAL</div>
        <h1 class="text-3xl sm:text-4xl font-black text-navy">¡La suerte te espera!</h1>
        <p class="text-slate-500 mt-2">Crea tu cuenta o ingresa para comenzar a jugar.</p>
      </div>
      <div class="glass rounded-3xl shadow-soft p-6 sm:p-8 border border-white">
        <div class="grid grid-cols-2 bg-slate-100 rounded-xl p-1 mb-6">
          <button id="tab-login" class="tab-active rounded-lg py-2.5 font-bold text-sm">Iniciar sesión</button>
          <button id="tab-register" class="rounded-lg py-2.5 font-bold text-sm">Crear cuenta</button>
        </div>
        <form id="login-form" class="space-y-4">
          <div><label class="text-sm font-bold">Nombre de usuario</label><input id="login-email" type="text" required autocomplete="username" class="mt-1 w-full rounded-xl border border-slate-200 px-4 py-3 outline-none focus:ring-2 focus:ring-yellow-400" placeholder="Tu usuario"></div>
          <div><label class="text-sm font-bold">Contraseña</label><input id="login-password" type="password" required autocomplete="current-password" class="mt-1 w-full rounded-xl border border-slate-200 px-4 py-3 outline-none focus:ring-2 focus:ring-yellow-400" placeholder="Tu contraseña"><button type="button" data-show-password="login-password" class="text-xs text-skydeep font-bold mt-1">Mostrar contraseña</button></div>
          <button class="w-full rounded-xl bg-navy text-white font-black py-3.5 hover:bg-skydeep">Ingresar a mi cuenta</button>
        </form>
        <form id="register-form" class="space-y-4 hidden-view">
          <div><label class="text-sm font-bold">Nombre de usuario</label><input id="reg-name" required minlength="3" maxlength="24" pattern="[A-Za-z0-9_]+" autocomplete="username" class="mt-1 w-full rounded-xl border border-slate-200 px-4 py-3 outline-none focus:ring-2 focus:ring-yellow-400" placeholder="Ej. jugador123"></div>
          <div><label class="text-sm font-bold">Código de invitación (opcional)</label><input id="reg-referral" maxlength="16" class="mt-1 w-full rounded-xl border border-slate-200 px-4 py-3 outline-none focus:ring-2 focus:ring-yellow-400" placeholder="Código de quien te invitó"></div>
          <div><label class="text-sm font-bold">Contraseña</label><input id="reg-password" type="password" required minlength="8" autocomplete="new-password" class="mt-1 w-full rounded-xl border border-slate-200 px-4 py-3 outline-none focus:ring-2 focus:ring-yellow-400" placeholder="Mínimo 8 caracteres, letras y números"><button type="button" data-show-password="reg-password" class="text-xs text-skydeep font-bold mt-1">Mostrar contraseña</button></div>
          <p class="text-xs text-slate-500">Tu cuenta se crea con Bs 0.00. Para cargar créditos, comunícate con el administrador.</p>
          <button class="w-full rounded-xl bg-yellow-400 text-navy font-black py-3.5 hover:bg-yellow-300">Crear cuenta gratis</button>
        </form>
        <p id="auth-message" role="status" class="text-sm mt-4 text-center"></p>
      </div>
      <div id="admin-setup-box" class="hidden-view mt-5 rounded-xl border border-yellow-300 bg-yellow-50 p-4 text-sm text-yellow-900">
        <strong>Primer uso: crea la clave del administrador</strong>
        <p class="text-xs mt-1">Esta clave no está guardada en el código. Anótala en un lugar seguro: si la olvidas no se puede recuperar. Usuario de acceso: <b>admin</b>.</p>
        <form id="admin-setup-form" class="space-y-3 mt-3">
          <div><label class="block text-xs font-bold mb-1">Nueva clave (mínimo 10 caracteres, con mayúscula, minúscula y número)</label><input id="admin-setup-password" type="password" required minlength="10" autocomplete="new-password" class="w-full rounded-xl border border-yellow-200 bg-white px-3 py-2"></div>
          <div><label class="block text-xs font-bold mb-1">Repetir la clave</label><input id="admin-setup-confirm" type="password" required minlength="10" autocomplete="new-password" class="w-full rounded-xl border border-yellow-200 bg-white px-3 py-2"></div>
          <button class="w-full rounded-xl bg-navy text-white font-black py-2.5">Crear clave y entrar como administrador</button>
        </form>
        <p id="admin-setup-message" class="text-sm mt-2" role="status"></p>
      </div><p class="text-center text-xs text-slate-400 mt-3">Demo local: los datos se guardan únicamente en este navegador.</p>
    </section>

    <section id="app-view" class="hidden-view">
      <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-4 mb-7">
        <div><p class="text-skydeep font-bold text-sm">PANEL PRINCIPAL</p><h1 class="text-3xl sm:text-4xl font-black text-navy">¡Hola, <span id="welcome-name">jugador</span>!</h1><p class="text-slate-500 mt-1">Explora los sorteos Aurora, elige tus tickets y sigue los cupos en vivo.</p></div>
        <div class="bg-white rounded-2xl shadow-soft border border-slate-100 px-5 py-4 flex items-center gap-4">
          <div class="w-12 h-12 rounded-2xl bg-yellow-100 text-yellow-700 grid place-items-center text-2xl">Bs</div>
          <div><p class="text-xs text-slate-500 font-bold">TU SALDO VIRTUAL</p><p id="main-balance" class="text-2xl font-black text-navy">Bs 0.00</p></div>
        </div>
      </div>

      <div class="grid grid-cols-1 xl:grid-cols-3 gap-6">
        <div class="xl:col-span-2 space-y-6">
          <section>
            <div class="flex items-center justify-between mb-3"><h2 class="text-xl font-black text-navy">Sorteos Aurora · Elige tu experiencia</h2><span class="text-xs text-slate-500">Animación y cupos en tiempo real</span></div>
            <div id="lottery-list" class="grid sm:grid-cols-2 gap-4"></div>
          </section>
          <section class="bg-white rounded-2xl shadow-soft p-5 border border-slate-100">
            <div class="flex items-center justify-between gap-3 mb-4"><div><h2 class="text-xl font-black text-navy">Mis tickets</h2><p class="text-xs text-slate-500">Tus participaciones activas</p></div><span id="my-ticket-count" class="rounded-full bg-yellow-100 text-yellow-800 px-3 py-1 text-xs font-black">0 tickets</span></div>
            <div id="my-tickets" class="flex flex-wrap gap-2"><p class="text-sm text-slate-400">Todavía no tienes tickets.</p></div>
          </section>
          <section class="bg-white rounded-2xl shadow-soft p-5 border border-slate-100">
            <div class="flex items-center justify-between gap-3 mb-3"><div><h2 class="text-xl font-black text-navy">Mi historial de sorteos</h2><p class="text-xs text-slate-500">Tus tickets comprados y premios obtenidos</p></div><span class="text-xs rounded-full bg-blue-50 text-blue-700 px-3 py-1 font-bold">Personal</span></div>
            <div id="my-history" class="space-y-2"><p class="text-sm text-slate-400">Todavía no tienes participaciones.</p></div>
          </section>
          <section class="results-compact bg-white rounded-2xl shadow-soft p-3 border border-slate-100">
            <h2 class="text-base font-black text-navy mb-2">Últimos resultados</h2>
            <div id="results-list" class="space-y-3"><p class="text-sm text-slate-400">Aún no hay sorteos realizados.</p></div>
          </section>
        </div>

        <aside class="space-y-6">
          <section class="bg-navy text-white rounded-2xl p-4 shadow-soft">
            <div class="flex items-center justify-between gap-2 mb-3">
              <div><h2 class="text-lg font-black">Mi cuenta</h2><p class="text-blue-200 text-xs mt-1">Movimientos simulados de créditos</p></div>
              <button id="toggle-password-panel" type="button" class="shrink-0 rounded-lg border border-white/25 bg-white/10 px-3 py-2 text-xs font-bold hover:bg-white/20">🔐 Cambiar contraseña</button>
            </div>
            <div class="bg-white/10 rounded-xl p-4 mb-3"><p class="text-xs text-blue-200">Saldo disponible</p><p id="side-balance" class="text-3xl font-black text-yellow-300">Bs 0.00</p></div>
            <p class="text-sm text-blue-100 leading-relaxed">Tu cuenta inicia con Bs 0.00. Para cargar créditos y poder comprar tickets, comunícate con el administrador.</p>
          </section>
          <section class="bg-white rounded-2xl shadow-soft p-5 border border-slate-100">
            <h3 class="font-black text-navy mb-1">🎁 Invita y gana</h3><p class="text-xs text-slate-500 mb-3">Comparte tu código. La recompensa se acredita cuando tu invitado realiza su primera recarga que cumpla el mínimo definido.</p>
            <div class="flex gap-2"><input id="my-referral-code" readonly class="min-w-0 flex-1 rounded-xl bg-slate-50 border border-slate-200 px-3 py-2 font-black tracking-wider text-navy"><button id="copy-referral-code" type="button" class="rounded-xl bg-navy text-white px-3 py-2 text-xs font-bold">Copiar</button></div>
            <p id="referral-status" class="text-xs text-slate-500 mt-2"></p>
          </section>
          <section id="password-panel" class="hidden bg-white rounded-2xl shadow-soft p-4 border border-slate-100">
            <div class="flex items-center justify-between gap-2 mb-2"><div class="flex items-center gap-2"><span class="text-xl">🔐</span><h3 class="font-black text-navy">Seguridad de mi cuenta</h3></div><button id="close-password-panel" type="button" class="text-slate-500 text-xs font-bold">Cerrar ✕</button></div>
            <p class="text-sm text-slate-500 mb-4">Puedes cambiar tu contraseña cuando quieras. Si la olvidaste, solicita al administrador que la restablezca.</p>
            <form id="change-password-form" class="space-y-3">
              <div><label class="block text-sm font-bold mb-1">Contraseña actual</label><input id="current-password" type="password" autocomplete="current-password" required class="w-full rounded-xl border border-slate-200 px-4 py-3" placeholder="Tu contraseña actual"></div>
              <div><label class="block text-sm font-bold mb-1">Nueva contraseña</label><input id="new-password" type="password" autocomplete="new-password" required minlength="6" class="w-full rounded-xl border border-slate-200 px-4 py-3" placeholder="Mínimo 6 caracteres"></div>
              <div><label class="block text-sm font-bold mb-1">Repetir nueva contraseña</label><input id="confirm-password" type="password" autocomplete="new-password" required minlength="6" class="w-full rounded-xl border border-slate-200 px-4 py-3" placeholder="Repite la nueva contraseña"></div>
              <button type="submit" class="w-full rounded-xl bg-navy text-white font-black py-3">Guardar nueva contraseña</button>
            </form>
            <p id="password-message" class="text-sm mt-3" role="status"></p>
          </section>
          <section class="bg-white rounded-2xl shadow-soft p-5 border border-slate-100">
            <h3 class="font-black text-navy mb-3">Cómo funciona</h3>
            <ol class="space-y-3 text-sm text-slate-600">
              <li class="flex gap-3"><span class="w-6 h-6 rounded-full bg-yellow-100 text-yellow-800 grid place-items-center font-black text-xs shrink-0">1</span>Selecciona el valor del ticket.</li>
              <li class="flex gap-3"><span class="w-6 h-6 rounded-full bg-yellow-100 text-yellow-800 grid place-items-center font-black text-xs shrink-0">2</span>Compra uno o varios tickets.</li>
              <li class="flex gap-3"><span class="w-6 h-6 rounded-full bg-yellow-100 text-yellow-800 grid place-items-center font-black text-xs shrink-0">3</span>Al llenarse los cupos, se realiza el sorteo automáticamente.</li>
            </ol>
          </section>
          <section class="rounded-2xl border border-yellow-200 bg-yellow-50 p-4 text-xs text-yellow-900"><strong>Importante:</strong> esta es una demostración. Los saldos, recargas, retiros y premios son virtuales y no tienen valor monetario.</section>
        </aside>
      </div>
    </section>
  </main>

    <section id="admin-view" class="hidden-view">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-7">
        <div><p class="text-skydeep font-bold text-sm">CENTRO DE CONTROL</p><h1 class="text-3xl sm:text-4xl font-black text-navy">Panel de administrador</h1><p class="text-slate-500 mt-1">Supervisa cuentas, créditos, tickets y sorteos.</p></div>
        <span class="inline-flex items-center gap-2 rounded-full bg-yellow-100 text-yellow-900 px-4 py-2 text-xs font-black"><span class="w-2 h-2 rounded-full bg-yellow-500"></span> ACCESO ADMINISTRADOR</span>
      </div>


      <section class="mb-6 rounded-2xl bg-white border border-slate-200 p-4 shadow-soft">
        <button id="ownpw-toggle" type="button" class="rounded-lg bg-slate-100 px-3 py-2 text-xs font-black">🔐 Cambiar mi contraseña</button>
        <form id="ownpw-form" class="hidden mt-3 grid sm:grid-cols-4 gap-3 items-end">
          <div><label class="block text-xs font-bold mb-1">Contraseña actual</label><input id="ownpw-current" type="password" required autocomplete="current-password" class="w-full rounded-xl border border-slate-200 px-3 py-2"></div>
          <div><label class="block text-xs font-bold mb-1">Nueva contraseña</label><input id="ownpw-new" type="password" required minlength="8" autocomplete="new-password" class="w-full rounded-xl border border-slate-200 px-3 py-2"></div>
          <div><label class="block text-xs font-bold mb-1">Repetir nueva contraseña</label><input id="ownpw-confirm" type="password" required minlength="8" autocomplete="new-password" class="w-full rounded-xl border border-slate-200 px-3 py-2"></div>
          <button class="rounded-xl bg-navy text-white font-black px-4 py-2.5">Guardar</button>
        </form>
        <p id="ownpw-message" class="text-sm mt-3" role="status"></p>
        <p id="ownpw-hint" class="text-xs text-slate-500 mt-1">Administrador: mínimo 10 caracteres. Subagente: mínimo 8. Siempre con mayúscula, minúscula y número.</p>
      </section>
      <nav class="mb-6 rounded-3xl bg-[#101a30] p-2 shadow-lg grid grid-cols-2 sm:grid-cols-5 gap-2" aria-label="Navegación del panel">
        <a href="#agent-dashboard-summary" class="rounded-2xl bg-slate-950 text-white px-3 py-3 text-center font-bold">◉<span class="block text-sm">Panel</span></a>
        <a href="#agent-credit-market" class="rounded-2xl text-slate-200 hover:bg-white/10 px-3 py-3 text-center font-bold">⇄<span class="block text-sm">Compra y venta</span></a>
        <a href="#subagent-management" class="rounded-2xl text-slate-200 hover:bg-white/10 px-3 py-3 text-center font-bold" data-admin-subagent-only>♙<span class="block text-sm">Agentes</span></a>
        <a href="#admin-users-table" class="rounded-2xl text-slate-200 hover:bg-white/10 px-3 py-3 text-center font-bold">♧<span class="block text-sm">Clientes</span></a>
        <a href="#admin-reports-view" class="rounded-2xl text-slate-200 hover:bg-white/10 px-3 py-3 text-center font-bold" data-admin-owner-only>▤<span class="block text-sm">Informes</span></a>
      </nav>
      <section id="agent-dashboard-summary" class="mb-7">
        <div class="flex items-center justify-between gap-3 mb-3"><div><p class="text-xs font-black tracking-widest text-skydeep">RESUMEN DE ACTIVIDAD</p><h2 class="text-xl font-black text-navy">Mi panel</h2></div><span id="agent-summary-role" class="rounded-full bg-blue-50 text-blue-800 px-3 py-1 text-xs font-bold">Cuenta</span></div>
        <div class="grid grid-cols-2 lg:grid-cols-3 gap-3">
          <article class="rounded-2xl bg-gradient-to-br from-[#14233f] to-[#233d65] text-white p-4 shadow"><p class="text-xs text-blue-100 font-bold">BILLETERA LOTO</p><p id="agent-wallet-total" class="text-2xl font-black mt-2">Bs 0,00</p></article>
          <article class="rounded-2xl bg-white border border-slate-200 p-4 shadow-soft"><p class="text-xs text-slate-500 font-bold">CANTIDAD DE CLIENTES</p><p id="agent-client-total" class="text-2xl font-black text-navy mt-2">0</p></article>
          <article class="rounded-2xl bg-white border border-slate-200 p-4 shadow-soft"><p class="text-xs text-slate-500 font-bold">CLIENTES CREADOS</p><p id="agent-created-total" class="text-2xl font-black text-navy mt-2">0</p></article>
          <article class="rounded-2xl bg-white border border-slate-200 p-4 shadow-soft"><p class="text-xs text-slate-500 font-bold">TOTAL DE RECARGAS</p><p id="agent-topups-total" class="text-2xl font-black text-emerald-700 mt-2">Bs 0,00</p></article>
          <article class="rounded-2xl bg-white border border-slate-200 p-4 shadow-soft col-span-2 lg:col-span-1"><p class="text-xs text-slate-500 font-bold">TICKETS VENDIDOS</p><p id="agent-tickets-total" class="text-2xl font-black text-navy mt-2">0</p></article>
        </div>
      </section>

      <section id="agent-credit-market" class="mb-7 rounded-3xl border border-sky-200 bg-white p-5 sm:p-6 shadow-soft">
        <div class="mb-4"><p class="text-xs font-black tracking-widest text-skydeep">MERCADO DE CRÉDITOS</p><h2 class="text-2xl font-black text-navy">Venta y compra de crédito</h2><p class="text-sm text-slate-500">Compra créditos a otros agentes o publica los tuyos. Escanea el QR del vendedor, paga por fuera y adjunta tu comprobante.</p></div>
        <div class="rounded-2xl bg-sky-50 border border-sky-100 p-4 mb-5"><p class="font-bold text-navy mb-1">Publicar créditos para vender</p><form id="market-listing-form" class="grid sm:grid-cols-3 gap-3 items-end"><div><label class="block text-xs font-bold mb-1">Créditos a vender (Bs)</label><input id="market-amount" type="number" min="1" step="0.01" required class="w-full rounded-xl border border-slate-200 px-3 py-2" placeholder="100"></div><div><label class="block text-xs font-bold mb-1">Descuento sobre el valor (%) — 0% = a la par</label><input id="market-discount" type="number" min="0" max="99" step="0.5" required class="w-full rounded-xl border border-slate-200 px-3 py-2" value="0"></div><div><label class="block text-xs font-bold mb-1">Subir QR para recibir el pago</label><input id="market-seller-qr" name="sellerQr" type="file" accept="image/*" required class="w-full rounded-xl border border-slate-200 px-3 py-2 text-xs"></div><button class="rounded-xl bg-navy text-white font-black px-4 py-2.5">Publicar oferta</button></form><p id="market-price-preview" class="text-xs text-sky-900 mt-2">Puedes vender a la par (100%) o aplicar un descuento.</p><p id="market-listing-message" class="text-xs mt-2" role="status"></p></div>
        <div class="grid md:grid-cols-2 gap-5"><div><h3 class="font-black text-navy mb-2">Ofertas disponibles</h3><div id="market-offers" class="space-y-3"><p class="text-sm text-slate-400">No hay ofertas publicadas.</p></div></div><div><h3 class="font-black text-navy mb-2">Mis operaciones</h3><div id="market-orders" class="space-y-3"><p class="text-sm text-slate-400">Todavía no tienes operaciones.</p></div></div></div>
        <p class="mt-4 rounded-xl bg-amber-50 border border-amber-200 p-3 text-[11px] text-amber-900">El comprador escanea el QR publicado por el vendedor o realiza una transferencia fuera de LotoMax y sube el comprobante. El vendedor verifica que recibió el dinero y confirma para transferir los créditos. Esta demo guarda los datos en el navegador.</p>
      </section>

      <section id="subagent-management" data-admin-subagent-only class="mb-7 rounded-3xl border border-indigo-200 bg-white p-5 sm:p-6 shadow-soft">
        <div class="mb-4"><p class="text-xs font-black tracking-widest text-indigo-700">ACCESOS DEL EQUIPO</p><h2 class="text-2xl font-black text-navy">Administrar subagentes</h2><p class="text-sm text-slate-500">Crea accesos independientes para tu personal. Los subagentes podrán gestionar clientes y movimientos, pero no administrar otros subagentes ni cambiar la configuración principal.</p></div>
        <form id="subagent-create-form" class="grid sm:grid-cols-3 gap-3 items-end"><div><label class="block text-xs font-bold mb-1">Usuario del subagente</label><input id="subagent-new-username" required minlength="3" maxlength="24" pattern="[A-Za-z0-9_]+" class="w-full rounded-xl border border-slate-200 px-3 py-2" placeholder="agente01"></div><div><label class="block text-xs font-bold mb-1">Contraseña inicial</label><input id="subagent-new-password" type="password" required minlength="8" class="w-full rounded-xl border border-slate-200 px-3 py-2" placeholder="Mín. 8, mayúscula y número"></div><button class="rounded-xl bg-indigo-700 text-white font-black px-4 py-2.5">Crear subagente</button></form><p id="subagent-admin-message" class="text-xs mt-2" role="status"></p>
        <div class="overflow-x-auto mt-4"><table class="w-full min-w-[520px] text-left text-xs"><thead><tr class="border-b text-slate-500"><th class="py-2 pr-3">USUARIO</th><th class="py-2 pr-3">BILLETERA</th><th class="py-2 pr-3">CREACIÓN</th><th class="py-2">ESTADO / ACCIONES</th></tr></thead><tbody id="subagent-table"></tbody></table></div>
      </section>

      <section id="subagent-payroll" data-admin-owner-only class="mb-7 rounded-3xl border border-emerald-200 bg-white p-5 sm:p-6 shadow-soft">
        <div class="mb-4"><p class="text-xs font-black tracking-widest text-emerald-700">REMUNERACIÓN DEL EQUIPO</p><h2 class="text-2xl font-black text-navy">Sueldos y comisiones de subagentes</h2><p class="text-sm text-slate-500">Comisión fija del 7% inicialmente, calculada sobre las ventas mensuales de tickets de los clientes creados por cada subagente.</p></div>
        <form id="payroll-settings-form" class="grid grid-cols-1 sm:grid-cols-3 gap-3 rounded-2xl bg-emerald-50 p-4">
          <div><label class="block text-xs font-bold mb-1">Comisión fija por ventas (%)</label><input id="payroll-fixed-rate" type="number" min="0" max="100" step="0.1" class="w-full rounded-xl border border-slate-200 px-3 py-2" value="7"></div>
          <div class="sm:col-span-2 flex items-center text-sm text-emerald-900">El subagente recibe el mismo porcentaje por todas las ventas de tickets del mes, sin importar el monto vendido.</div>
          <div class="sm:col-span-3 flex flex-wrap items-center gap-3"><button class="rounded-xl bg-emerald-700 text-white font-black px-4 py-2">Guardar comisión</button><p id="payroll-settings-message" class="text-xs" role="status"></p></div>
        </form>
        <div class="flex flex-wrap items-center justify-between gap-3 mt-5 mb-3"><h3 class="font-black text-navy">Liquidación mensual</h3><input id="payroll-month" type="month" class="rounded-xl border border-slate-200 px-3 py-2 text-sm font-bold"></div>
        <div class="overflow-x-auto"><table class="w-full min-w-[760px] text-left text-xs"><thead><tr class="border-b text-slate-500"><th class="py-2 pr-3">SUBAGENTE</th><th class="py-2 pr-3">VENTAS DEL MES</th><th class="py-2 pr-3">COMISIÓN</th><th class="py-2 pr-3">ESTADO</th><th class="py-2">ACCIÓN</th></tr></thead><tbody id="payroll-table"></tbody></table></div>
        <p class="mt-3 rounded-xl bg-yellow-50 border border-yellow-200 p-3 text-[11px] text-yellow-900">La comisión fija del 7% inicial (editable por el administrador) se calcula aplicando el porcentaje configurado al total mensual de tickets vendidos por los clientes creados por cada subagente. Es una simulación local; los pagos deben verificarse y registrarse.</p>
      </section>

      <!-- Acciones rápidas del administrador -->
      <section class="mb-7">
        <div class="mb-3"><p class="text-xs font-black tracking-widest text-slate-500">ACCIONES RÁPIDAS</p><h2 class="text-xl font-black text-navy">Administrar cuentas y créditos</h2></div>
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
          <button type="button" data-admin-action="create" class="min-h-40 rounded-3xl bg-gradient-to-br from-[#17233d] to-[#202d49] text-white p-6 text-left shadow-lg hover:-translate-y-1 transition">
            <span class="grid place-items-center w-14 h-14 rounded-2xl bg-blue-400/10 text-blue-300 text-4xl mb-5">♙</span>
            <span class="block text-xl font-bold">Crear cliente</span><span class="block text-sm text-slate-300 mt-1">Registrar una nueva cuenta</span>
          </button>
          <button type="button" data-admin-action="credit" class="min-h-40 rounded-3xl bg-gradient-to-br from-[#102d2b] to-[#123b35] text-white p-6 text-left shadow-lg hover:-translate-y-1 transition">
            <span class="grid place-items-center w-14 h-14 rounded-2xl bg-emerald-400/10 text-emerald-300 text-4xl mb-5">↓</span>
            <span class="block text-xl font-bold">Cargar crédito</span><span class="block text-sm text-emerald-100/80 mt-1">Agregar saldo a un cliente</span>
          </button>
          <button type="button" data-admin-action="withdraw" class="min-h-40 rounded-3xl bg-gradient-to-br from-[#35232b] to-[#442833] text-white p-6 text-left shadow-lg hover:-translate-y-1 transition">
            <span class="grid place-items-center w-14 h-14 rounded-2xl bg-rose-400/10 text-rose-300 text-4xl mb-5">↑</span>
            <span class="block text-xl font-bold">Retirar crédito</span><span class="block text-sm text-rose-100/80 mt-1">Descontar saldo de un cliente</span>
          </button>
        </div>
      </section>
      <section id="admin-action-panel" class="hidden bg-white rounded-3xl border border-slate-200 shadow-soft p-5 sm:p-7 mb-7">
        <div class="flex items-center justify-between gap-3 mb-5"><div><p class="text-xs font-black tracking-widest text-slate-400">GESTIÓN DE CLIENTES</p><h2 id="admin-action-title" class="text-xl font-black text-navy">Nueva acción</h2></div><button type="button" id="admin-action-close" class="rounded-xl bg-slate-100 px-4 py-2 text-sm font-bold text-slate-600">Cerrar ✕</button></div>
        <form id="admin-create-form" class="hidden grid sm:grid-cols-2 gap-4">
          <div><label class="block text-sm font-bold mb-1">Nombre de usuario</label><input id="admin-new-name" required minlength="3" maxlength="24" pattern="[A-Za-z0-9_]+" class="w-full rounded-xl border border-slate-200 px-4 py-3" placeholder="Ej. cliente01"></div>
          <div><label class="block text-sm font-bold mb-1">Contraseña inicial</label><input id="admin-new-password" type="text" required minlength="6" class="w-full rounded-xl border border-slate-200 px-4 py-3" placeholder="8+ caracteres, mayúscula, minúscula y número"></div>
          <div><label class="block text-sm font-bold mb-1">Crédito inicial (Bs)</label><input id="admin-new-balance" type="number" min="0" step="0.01" value="0" required class="w-full rounded-xl border border-slate-200 px-4 py-3"></div>
          <div class="sm:col-span-2"><button class="rounded-xl bg-navy text-white font-black px-6 py-3">Crear cliente</button></div>
        </form>
        <form id="admin-credit-form" class="hidden grid sm:grid-cols-2 gap-4">
          <div><label class="block text-sm font-bold mb-1">Usuario del cliente</label><input id="admin-credit-email" type="text" required class="w-full rounded-xl border border-slate-200 px-4 py-3" placeholder="Nombre de usuario"></div>
          <div><label class="block text-sm font-bold mb-1">Monto a cargar (Bs)</label><input id="admin-credit-amount" type="number" min="0.01" step="0.01" required class="w-full rounded-xl border border-slate-200 px-4 py-3" placeholder="Ej. 100"></div>
          <div class="sm:col-span-2"><label class="block text-sm font-bold mb-1">Detalle (opcional)</label><input id="admin-credit-reason" class="w-full rounded-xl border border-slate-200 px-4 py-3" placeholder="Motivo de la carga"></div>
          <div class="sm:col-span-2"><button class="rounded-xl bg-emerald-700 text-white font-black px-6 py-3">Confirmar carga</button></div>
        </form>
        <form id="admin-withdraw-form" class="hidden grid sm:grid-cols-2 gap-4">
          <div><label class="block text-sm font-bold mb-1">Usuario del cliente</label><input id="admin-withdraw-email" type="text" required class="w-full rounded-xl border border-slate-200 px-4 py-3" placeholder="Nombre de usuario"></div>
          <div><label class="block text-sm font-bold mb-1">Monto a retirar (Bs)</label><input id="admin-withdraw-amount" type="number" min="0.01" step="0.01" required class="w-full rounded-xl border border-slate-200 px-4 py-3" placeholder="Ej. 50"></div>
          <div class="sm:col-span-2"><label class="block text-sm font-bold mb-1">Detalle (opcional)</label><input id="admin-withdraw-reason" class="w-full rounded-xl border border-slate-200 px-4 py-3" placeholder="Motivo del retiro"></div>
          <div class="sm:col-span-2"><button class="rounded-xl bg-rose-700 text-white font-black px-6 py-3">Confirmar retiro</button></div>
        </form>
        <p id="admin-action-message" class="text-sm mt-4" role="status"></p>
      </section>

      <section data-admin-owner-only class="mb-7 rounded-3xl bg-[#0b1326] text-white p-4 sm:p-5 shadow-xl border border-slate-700">
        <div class="flex flex-wrap gap-2 mb-4" role="tablist"><button id="admin-tab-panel" class="rounded-xl bg-slate-950 px-5 py-3 font-bold">◉ Panel</button><button id="admin-tab-reports" class="rounded-xl bg-slate-800 px-5 py-3 font-bold">▤ Informes</button></div>
        <div id="admin-reports-view" class="hidden">
          <div class="relative mb-4"><input id="report-search" class="w-full rounded-xl bg-slate-950 border border-slate-700 px-4 py-3 text-white placeholder-slate-400" placeholder="⌕  Buscar informe ..."></div>
          <div class="rounded-xl border border-slate-700 divide-y divide-slate-700 overflow-hidden">
            <div class="p-4 report-group"><p class="text-slate-400 text-sm mb-3">Mis finanzas</p><button data-report="period-current" class="report-option">▣　Del período en curso</button><button data-report="period-last" class="report-option">▣　Del último período</button></div>
            <div class="p-4 report-group"><p class="text-slate-400 text-sm mb-3">Agente / administración</p><button data-report="summary" class="report-option">▥　Reporte sumario</button><button data-report="agent-transactions" class="report-option">⇄　Historial transacciones de agente</button><button data-report="subs" class="report-option">♙　Mis Subs / clientes registrados</button><button data-report="withdrawals" class="report-option">⇧　Mis retiros</button><button data-report="devices" class="report-option">▢　Mis dispositivos</button></div>
            <div class="p-4 report-group"><p class="text-slate-400 text-sm mb-3">Cliente</p><button data-report="client-transactions" class="report-option">⇄　Historial transacciones de cliente</button><button data-report="bets" class="report-option">♧　Historial de apuestas / tickets</button><button data-report="poker" class="report-option">♧　Detalle de clientes póker</button></div>
          </div>
          <div id="report-output" class="mt-4 rounded-xl bg-slate-900 border border-slate-700 p-4 text-sm text-slate-100">Selecciona un informe para consultar los datos disponibles.</div>
        </div>
      </section>
      <section id="admin-referral-panel" data-admin-owner-only class="mb-7 rounded-3xl border border-slate-200 bg-white p-5 sm:p-6 shadow-soft">
        <div class="mb-4"><p class="text-xs font-black tracking-widest text-purple-700">CRECIMIENTO DE COMUNIDAD</p><h2 class="text-2xl font-black text-navy">Sistema de invitaciones y recompensas</h2><p class="text-sm text-slate-500">Configura el bono y revisa quién invitó a cada cliente.</p></div>
        <form id="referral-settings-form" class="grid sm:grid-cols-3 gap-3 items-end">
          <div><label class="block text-xs font-bold mb-1">Recompensa por invitación (Bs)</label><input id="referral-reward" type="number" min="0" step="0.01" required class="w-full rounded-xl border border-slate-200 px-3 py-2"></div>
          <div><label class="block text-xs font-bold mb-1">Recarga mínima del invitado (Bs)</label><input id="referral-min-topup" type="number" min="0.01" step="0.01" required class="w-full rounded-xl border border-slate-200 px-3 py-2"></div>
          <button class="rounded-xl bg-purple-700 text-white font-black px-4 py-2.5">Guardar reglas</button>
        </form><p id="referral-admin-message" class="text-xs mt-2" role="status"></p>
        <div class="overflow-x-auto mt-4"><table class="w-full min-w-[560px] text-left text-xs"><thead><tr class="border-b text-slate-500"><th class="py-2 pr-3">INVITADOR</th><th class="py-2 pr-3">NUEVO CLIENTE</th><th class="py-2 pr-3">CÓDIGO</th><th class="py-2 pr-3">ESTADO</th><th class="py-2">RECOMPENSA</th></tr></thead><tbody id="referral-admin-table"></tbody></table></div>
      </section>
      <section class="mb-7 rounded-3xl border border-slate-200 bg-white p-5 sm:p-6 shadow-soft" id="admin-financial-panel" data-admin-owner-only>
        <div class="flex flex-wrap items-center justify-between gap-3 mb-5">
          <div><p class="text-xs font-black tracking-widest text-emerald-700">CONTROL ECONÓMICO</p><h2 class="text-2xl font-black text-navy">Panel financiero</h2><p class="text-sm text-slate-500">Resumen de movimientos y resultados registrados en esta demostración.</p></div>
          <div class="flex items-center gap-2"><label for="finance-period" class="text-xs font-bold text-slate-500">Período</label><select id="finance-period" class="rounded-xl border border-slate-200 px-3 py-2 text-sm font-bold"><option value="today">Hoy</option><option value="month" selected>Este mes</option><option value="all">Todo el historial</option></select></div>
        </div>
        <div class="grid grid-cols-2 xl:grid-cols-5 gap-3" id="finance-cards">
          <div class="rounded-2xl bg-slate-50 p-4"><p class="text-[11px] font-bold text-slate-500">VENTA DE TICKETS</p><p id="finance-sales" class="mt-2 text-xl font-black text-navy">Bs 0,00</p></div>
          <div class="rounded-2xl bg-emerald-50 p-4"><p class="text-[11px] font-bold text-emerald-700">RECARGAS</p><p id="finance-topups" class="mt-2 text-xl font-black text-emerald-800">Bs 0,00</p></div>
          <div class="rounded-2xl bg-rose-50 p-4"><p class="text-[11px] font-bold text-rose-700">RETIROS</p><p id="finance-withdrawals" class="mt-2 text-xl font-black text-rose-800">Bs 0,00</p></div>
          <div class="rounded-2xl bg-amber-50 p-4"><p class="text-[11px] font-bold text-amber-700">PREMIOS ACREDITADOS</p><p id="finance-prizes" class="mt-2 text-xl font-black text-amber-800">Bs 0,00</p></div>
          <div class="rounded-2xl bg-blue-50 p-4 col-span-2 xl:col-span-1"><p class="text-[11px] font-bold text-blue-700">VENTAS − PREMIOS</p><p id="finance-net" class="mt-2 text-xl font-black text-blue-900">Bs 0,00</p><p class="text-[10px] text-blue-700 mt-1">Resultado estimado del juego</p></div>
        </div>
        <div class="grid sm:grid-cols-2 gap-3 mt-3">
          <div class="rounded-xl border border-slate-200 p-4"><p class="text-xs font-bold text-slate-500">MOVIMIENTOS REGISTRADOS</p><p id="finance-count" class="text-2xl font-black text-navy mt-1">0</p></div>
          <div class="rounded-xl border border-slate-200 p-4"><p class="text-xs font-bold text-slate-500">SALDO TOTAL DE CLIENTES</p><p id="finance-balance" class="text-2xl font-black text-navy mt-1">Bs 0,00</p></div>
        </div>
        <div class="mt-5"><div class="flex items-center justify-between gap-2 mb-2"><h3 class="font-black text-navy">Últimos movimientos financieros</h3><span class="text-[10px] text-slate-400">Máximo 5 registros</span></div><div class="overflow-x-auto"><table class="w-full min-w-[560px] text-left text-xs"><thead><tr class="border-b text-slate-500"><th class="py-2 pr-3">FECHA</th><th class="py-2 pr-3">CLIENTE</th><th class="py-2 pr-3">TIPO</th><th class="py-2 text-right">MONTO</th></tr></thead><tbody id="finance-movements"><tr><td colspan="4" class="py-4 text-center text-slate-400">Todavía no hay movimientos.</td></tr></tbody></table></div></div>
        <p class="mt-4 rounded-xl bg-yellow-50 border border-yellow-200 p-3 text-[11px] text-yellow-900">Nota: las recargas y retiros son movimientos de saldo virtual, no ingresos o egresos bancarios verificados. El resultado ventas − premios es una estimación basada en tickets comprados y premios acreditados; no representa utilidad contable ni dinero real.</p>
      </section>

      <div class="grid sm:grid-cols-2 xl:grid-cols-4 gap-4 mb-6">
        <div class="bg-white border border-slate-100 rounded-2xl p-5 shadow-soft"><p class="text-xs text-slate-500 font-bold">USUARIOS REGISTRADOS</p><p id="admin-total-users" class="text-3xl font-black text-navy mt-2">0</p></div>
        <div class="bg-white border border-slate-100 rounded-2xl p-5 shadow-soft"><p class="text-xs text-slate-500 font-bold">CRÉDITOS EN CUENTAS</p><p id="admin-total-balance" class="text-3xl font-black text-navy mt-2">Bs 0</p></div>
        <div class="bg-white border border-slate-100 rounded-2xl p-5 shadow-soft"><p class="text-xs text-slate-500 font-bold">TICKETS ACTIVOS</p><p id="admin-total-tickets" class="text-3xl font-black text-navy mt-2">0</p></div>
        <div class="bg-white border border-slate-100 rounded-2xl p-5 shadow-soft"><p class="text-xs text-slate-500 font-bold">SORTEOS REALIZADOS</p><p id="admin-total-draws" class="text-3xl font-black text-navy mt-2">0</p></div>
      </div>

      <div class="grid xl:grid-cols-3 gap-6">
        <section class="xl:col-span-2 bg-white rounded-2xl border border-slate-100 shadow-soft p-5">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4"><div><h2 class="text-xl font-black text-navy">Gestión de usuarios</h2><p class="text-xs text-slate-500">Consulta cuentas y ajusta créditos virtuales.</p></div><input id="admin-user-search" placeholder="Buscar nombre de usuario..." class="rounded-xl border border-slate-200 px-3 py-2 text-sm outline-none focus:ring-2 focus:ring-yellow-400"></div>
          <div class="overflow-x-auto"><table class="w-full text-left text-sm min-w-[620px]"><thead><tr class="text-xs text-slate-500 border-b"><th class="py-3 pr-3">USUARIO</th><th class="py-3 pr-3">SALDO</th><th class="py-3 pr-3">REGISTRO</th><th class="py-3">ACCIONES</th></tr></thead><tbody id="admin-users-table"></tbody></table></div>
          <p id="admin-user-message" class="text-sm mt-3" role="status"></p>
        </section>
        <section class="bg-navy text-white rounded-2xl p-5 shadow-soft">
          <h2 class="text-xl font-black">Sorteos y cupos</h2><p class="text-xs text-blue-200 mt-1 mb-4">Estado de cada categoría.</p>
          <div id="admin-pools" class="space-y-3"></div>
        </section>
      </div>

      <section class="bg-white rounded-2xl border border-slate-100 shadow-soft p-5 mt-6">
        <div class="flex items-center justify-between gap-3 mb-4"><div><h2 class="text-xl font-black text-navy">Tickets activos</h2><p class="text-xs text-slate-500">Participantes de los sorteos en curso.</p></div><button id="admin-refresh" class="rounded-xl bg-slate-100 hover:bg-slate-200 px-4 py-2 text-sm font-bold text-navy">Actualizar</button></div>
        <div class="overflow-x-auto"><table class="w-full text-left text-sm min-w-[600px]"><thead><tr class="text-xs text-slate-500 border-b"><th class="py-3 pr-3">SORTEO</th><th class="py-3 pr-3">TICKET</th><th class="py-3 pr-3">PARTICIPANTE</th><th class="py-3">FECHA</th></tr></thead><tbody id="admin-tickets-table"></tbody></table></div>
      </section>

      <section class="bg-white rounded-2xl border border-slate-100 shadow-soft p-5 mt-6">
        <div class="flex items-center justify-between gap-2 mb-4"><h2 class="text-xl font-black text-navy">Historial de movimientos</h2><span class="text-[10px] text-slate-400">Máximo 5 registros</span></div>
        <div class="overflow-x-auto"><table class="w-full text-left text-sm min-w-[600px]"><thead><tr class="text-xs text-slate-500 border-b"><th class="py-3 pr-3">FECHA</th><th class="py-3 pr-3">USUARIO</th><th class="py-3 pr-3">MOVIMIENTO</th><th class="py-3">MONTO</th></tr></thead><tbody id="admin-ledger-table"></tbody></table></div>
      </section>
      <p class="mt-6 rounded-xl border border-yellow-200 bg-yellow-50 p-4 text-xs text-yellow-900"><strong>Seguridad:</strong> se añadieron validación de contraseñas, bloqueo temporal tras cinco intentos fallidos, códigos de invitación únicos y control de bonos. Aun así, esta es una demostración local: los datos y contraseñas permanecen en el navegador y estas medidas no sustituyen seguridad de servidor. No la publiques ni la uses para administrar dinero real. Para producción se requiere backend, base de datos, contraseñas cifradas con hash seguro y controles de acceso en servidor.</p>
    </section>


  <div id="notifications-modal" class="fixed inset-0 z-[110] hidden items-center justify-center bg-slate-950/70 p-4" role="dialog" aria-modal="true" aria-labelledby="notifications-title">
    <div class="w-full max-w-xl max-h-[85vh] overflow-hidden rounded-2xl bg-white shadow-2xl">
      <div class="flex items-center justify-between gap-3 border-b p-5"><div><h2 id="notifications-title" class="text-xl font-black text-navy">🔔 Centro de notificaciones</h2><p class="text-xs text-slate-500">Avisos de sorteos y movimientos de tu cuenta</p></div><button id="notifications-close" class="rounded-lg bg-slate-100 px-3 py-2 text-sm font-bold">Cerrar ✕</button></div>
      <div class="flex items-center justify-between px-5 py-3"><span id="notifications-unread" class="text-xs font-bold text-slate-500">Sin avisos nuevos</span><button id="notifications-read-all" class="text-xs font-black text-skydeep">Marcar todo como leído</button></div>
      <div id="notifications-list" class="max-h-[55vh] overflow-y-auto px-5 pb-5 space-y-2"><p class="text-sm text-slate-400">Todavía no tienes notificaciones.</p></div>
    </div>
  </div>

  <div id="receipt-modal" class="fixed inset-0 z-[100] hidden items-center justify-center bg-slate-950/70 p-4" role="dialog" aria-modal="true">
    <div class="w-full max-w-xl rounded-2xl bg-white p-5 shadow-2xl">
      <div class="flex items-center justify-between gap-3 mb-3"><h2 class="text-xl font-black text-navy">Comprobante listo para enviar</h2><button id="receipt-close" class="rounded-lg bg-slate-100 px-3 py-2 text-sm font-bold">Cerrar ✕</button></div>
      <p class="text-sm text-slate-500 mb-3">Puedes copiar este mensaje y enviarlo al usuario por WhatsApp.</p>
      <textarea id="receipt-text" readonly rows="14" class="w-full rounded-xl border border-slate-200 p-3 text-sm leading-relaxed"></textarea>
      <button id="receipt-copy" class="mt-3 w-full rounded-xl bg-emerald-600 px-4 py-3 font-black text-white">📋 Copiar comprobante</button><p id="receipt-status" class="text-xs text-center text-emerald-700 mt-2"></p>
    </div>
  </div>

  <div id="draw-overlay" class="draw-overlay" role="dialog" aria-modal="true" aria-labelledby="draw-title">
    <div class="draw-panel p-5 sm:p-7">
      <div class="draw-spark"></div>
      <div class="relative z-10">
        <div class="flex justify-between items-center gap-2"><span class="text-xs font-black tracking-[.22em] text-teal-200">LO TOMAX · RESULTADO OFICIAL</span><div class="flex items-center gap-2"><button id="draw-sound-toggle" class="rounded-full bg-white/10 hover:bg-white/20 px-3 py-2 text-xs font-bold" type="button" aria-pressed="true">🔊 Sonido activado</button><button id="draw-close" class="rounded-full bg-white/10 hover:bg-white/20 px-3 py-2 text-sm font-bold" type="button">✕ Cerrar</button></div></div>
        <div class="text-center py-5"><div class="text-4xl mb-2">🏆</div><h2 id="draw-title" class="text-2xl sm:text-3xl font-black">¡Tenemos ganadores!</h2><p id="draw-subtitle" class="text-sm text-blue-100 mt-2">Sorteo Aurora</p><div id="draw-countdown" class="draw-count mt-4">3</div><p id="draw-status" class="text-xs text-teal-200 mt-2">Preparando los resultados...</p></div>
        <div id="draw-winners" class="hidden">
          <div id="draw-podium" class="grid grid-cols-3 gap-2 sm:gap-4 items-end"></div>
          <div class="mt-6"><p class="text-[10px] font-black tracking-[.2em] text-blue-200 mb-3">TAMBIÉN PREMIADOS</p><div id="draw-rest" class="grid grid-cols-2 sm:grid-cols-4 gap-2"></div></div>
          <p class="text-center text-[11px] text-blue-200 mt-5">Los premios fueron acreditados como créditos virtuales.</p>
        </div>
      </div>
    </div>
  </div>

  <footer class="max-w-7xl mx-auto px-4 py-8 text-center text-xs text-slate-400">LO TOMAX · Plataforma demostrativa de lotería virtual · © 2026</footer>
  <script>
/* cuenta.js - Cuentas, sesiones, créditos virtuales y panel de administración DEMO. */
(() => {
  "use strict";
  const USERS_KEY = "lotomax_users_v1";
  const SESSION_KEY = "lotomax_session_v1";
  const REFERRAL_CONFIG_KEY = "lotomax_referral_config_v1";
  const LOGIN_GUARD_KEY = "lotomax_login_guard_v1";
  const $ = id => document.getElementById(id);
  const money = n => `Bs ${Number(n).toFixed(2)}`;
  const readUsers = () => {
    try { return JSON.parse(localStorage.getItem(USERS_KEY) || "[]"); }
    catch { return []; }
  };
  const saveUsers = users => {
    try { localStorage.setItem(USERS_KEY, JSON.stringify(users)); }
    catch (err) { throw new Error("El navegador bloqueó el guardado. Abre LotoMax desde un sitio web HTTPS o permite el almacenamiento del navegador."); }
  };
  const defaultReferralConfig = { reward: 10, minTopup: 50 };
  function referralConfig() { try { return { ...defaultReferralConfig, ...(JSON.parse(localStorage.getItem(REFERRAL_CONFIG_KEY)||"{}")) }; } catch { return {...defaultReferralConfig}; } }
  function makeReferralCode(username) { const base=String(username||"JUGADOR").toUpperCase().replace(/[^A-Z0-9]/g,"").slice(0,6)||"JUGADOR"; return `${base}${Math.random().toString(36).slice(2,6).toUpperCase()}`; }
  function ensureReferralCodes() { const users=readUsers(); let changed=false; users.forEach(u=>{ if(u.role!=="admin"&&!u.referralCode){u.referralCode=makeReferralCode(u.username);changed=true;} if(!Array.isArray(u.referrals))u.referrals=[]; }); if(changed)saveUsers(users); }
  function renderReferralAdmin() {
    const cfg=referralConfig(); if($("referral-reward"))$("referral-reward").value=cfg.reward; if($("referral-min-topup"))$("referral-min-topup").value=cfg.minTopup;
    const users=readUsers().filter(u=>u.role!=="admin"); const rows=users.filter(u=>u.referredBy).map(u=>{const ref=users.find(x=>x.id===u.referredBy);return {inviter:ref?.username||"Invitador no disponible",invitee:u.username,code:ref?.referralCode||"—",status:u.referralRewarded?"Recompensa entregada":"Pendiente de primera recarga",reward:u.referralRewarded?money(u.referralRewardAmount||cfg.reward):"—"};});
    if($("referral-admin-table"))$("referral-admin-table").innerHTML=rows.length?rows.map(r=>`<tr class="border-b border-slate-100"><td class="py-2 pr-3 font-bold">${escapeHtml(r.inviter)}</td><td class="py-2 pr-3">${escapeHtml(r.invitee)}</td><td class="py-2 pr-3">${escapeHtml(r.code)}</td><td class="py-2 pr-3">${escapeHtml(r.status)}</td><td class="py-2">${r.reward}</td></tr>`).join(""):'<tr><td colspan="5" class="py-4 text-center text-slate-400">Todavía no hay invitaciones registradas.</td></tr>';
  }
  function renderMyReferral() { const user=getCurrentUser(); if(!user||user.role!=="user")return; if($("my-referral-code"))$("my-referral-code").value=user.referralCode||"—"; const count=readUsers().filter(u=>u.referredBy===user.id).length; if($("referral-status"))$("referral-status").textContent=`Invitaciones registradas: ${count}. Comparte tu código con nuevos usuarios.`; }
  function processReferralReward(newUser, amount) {
    if(!newUser.referredBy || newUser.referralRewarded || amount < referralConfig().minTopup) return;
    const users=readUsers(), idx=users.findIndex(u=>u.id===newUser.referredBy && u.role!=="admin"); if(idx<0)return;
    const reward=Math.max(0,Number(referralConfig().reward)||0); if(!reward)return;
    users[idx].balance=Math.round((Number(users[idx].balance||0)+reward)*100)/100; users[idx].ledger=users[idx].ledger||[]; const now=new Date().toISOString(); users[idx].ledger.unshift({type:"bono por invitación",amount:reward,reason:`Primera recarga válida de ${newUser.username}`,date:now});
    const referredIndex=users.findIndex(u=>u.id===newUser.id); if(referredIndex>=0){users[referredIndex].referralRewarded=true;users[referredIndex].referralRewardAmount=reward;users[referredIndex].referralRewardedAt=now;}
    saveUsers(users); addNotification(users[idx].id,"credit","¡Ganaste por invitar!",`Se acreditó ${money(reward)} por la primera recarga de ${newUser.username}.`,`referral-${newUser.id}`);
  }
  ensureReferralCodes();
  let current = null;
  const NOTIFICATIONS_KEY = "lotomax_notifications_v1";
  function readNotifications() { try { return JSON.parse(localStorage.getItem(NOTIFICATIONS_KEY) || "{}"); } catch { return {}; } }
  function saveNotifications(all) { localStorage.setItem(NOTIFICATIONS_KEY, JSON.stringify(all)); }
  function addNotification(userId, type, title, message, uniqueKey) {
    if (!userId) return;
    const all = readNotifications(), list = Array.isArray(all[userId]) ? all[userId] : [];
    if (uniqueKey && list.some(n => n.uniqueKey === uniqueKey)) return;
    list.unshift({ id: (crypto.randomUUID ? crypto.randomUUID() : String(Date.now()+Math.random())), type, title, message, date: new Date().toISOString(), read: false, uniqueKey: uniqueKey || null });
    all[userId] = list.slice(0, 100); saveNotifications(all);
    if (getCurrentUser()?.id === userId) renderNotifications();
  }
  function renderNotifications() {
    const user = getCurrentUser(); if (!user) return;
    const all = readNotifications(), list = Array.isArray(all[user.id]) ? all[user.id] : [], unread = list.filter(n => !n.read).length;
    if ($("notification-count")) { $("notification-count").textContent = unread > 9 ? "9+" : String(unread); $("notification-count").classList.toggle("hidden", unread === 0); }
    if ($("notifications-unread")) $("notifications-unread").textContent = unread ? `${unread} notificación(es) sin leer` : "Todas tus notificaciones están leídas";
    if ($("notifications-list")) $("notifications-list").innerHTML = list.length ? list.map(n => `<article class="rounded-xl border ${n.read ? 'border-slate-100 bg-slate-50' : 'border-yellow-200 bg-yellow-50'} p-3"><div class="flex items-start gap-3"><div class="text-xl">${n.type==='winner'?'🏆':n.type==='credit'?'💰':n.type==='withdraw'?'↘️':'🎟️'}</div><div class="min-w-0 flex-1"><div class="flex justify-between gap-2"><strong class="text-sm text-navy">${escapeHtml(n.title)}</strong>${n.read?'':'<span class="h-2 w-2 rounded-full bg-rose-500 shrink-0 mt-1"></span>'}</div><p class="text-sm text-slate-600 mt-1">${escapeHtml(n.message)}</p><p class="text-[10px] text-slate-400 mt-2">${new Date(n.date).toLocaleString('es-BO')}</p></div></div></article>`).join("") : '<p class="text-sm text-slate-400 py-5 text-center">Todavía no tienes notificaciones.</p>';
  }
  function markNotificationsRead() { const user=getCurrentUser(); if(!user)return; const all=readNotifications(); all[user.id]=(all[user.id]||[]).map(n=>({...n,read:true})); saveNotifications(all); renderNotifications(); }
  $("notifications-open").addEventListener("click",()=>{renderNotifications();$("notifications-modal").classList.remove("hidden");$("notifications-modal").classList.add("flex");});
  $("notifications-close").addEventListener("click",()=>{$("notifications-modal").classList.add("hidden");$("notifications-modal").classList.remove("flex");});
  $("notifications-read-all").addEventListener("click",markNotificationsRead);

  // Migra cuentas anteriores y reserva un identificador único para el administrador.
  function askForm(title, fields = [], okText = "Aceptar") {
    return new Promise(resolve => {
      const ov = document.createElement("div");
      ov.className = "fixed inset-0 z-[100] bg-slate-950/60 flex items-center justify-center p-4";
      const box = document.createElement("form");
      box.className = "w-full max-w-sm rounded-2xl bg-white p-5 shadow-2xl space-y-3";
      const t = document.createElement("p"); t.className = "font-black text-navy whitespace-pre-line"; t.textContent = String(title); box.appendChild(t);
      const inputs = fields.map(f => {
        const wrap = document.createElement("label"); wrap.className = "block text-xs font-bold text-slate-600";
        wrap.appendChild(document.createTextNode(f.label));
        let el;
        if (f.type === "select") { el = document.createElement("select"); (f.options || []).forEach(([v, txt]) => { const o = document.createElement("option"); o.value = v; o.textContent = txt; el.appendChild(o); }); }
        else { el = document.createElement("input"); el.type = f.type || "text"; if (f.type === "number") { el.step = "0.01"; el.min = "0"; } el.value = f.value ?? ""; }
        el.required = true; el.className = "mt-1 w-full rounded-xl border border-slate-200 px-3 py-2 text-sm text-slate-900";
        wrap.appendChild(el); box.appendChild(wrap); return el;
      });
      const row = document.createElement("div"); row.className = "flex justify-end gap-2 pt-1";
      const no = document.createElement("button"); no.type = "button"; no.className = "rounded-xl bg-slate-100 px-4 py-2 text-sm font-bold"; no.textContent = fields.length ? "Cancelar" : "Cerrar";
      const yes = document.createElement("button"); yes.className = "rounded-xl bg-navy text-white px-4 py-2 text-sm font-black"; yes.textContent = okText;
      row.append(no, yes); box.appendChild(row); ov.appendChild(box); document.body.appendChild(ov);
      const done = v => { ov.remove(); resolve(v); };
      no.addEventListener("click", () => done(null));
      box.addEventListener("submit", e => { e.preventDefault(); done(inputs.map(i => i.value)); });
      (inputs[0] || yes).focus();
    });
  }
  window.alert = msg => { askForm(String(msg), [], "Entendido"); };
  const ADMIN_ID = "lotomax-demo-admin";
  const ADMIN_POLICY = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).{10,}$/;
  const USER_POLICY = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).{8,}$/;
  // SHA-256 propio (síncrono) para guardar la clave del administrador solo como huella, nunca en texto.
  const SHA_PRIMES = (() => { const p = []; for (let n = 2; p.length < 64; n++) if (p.every(q => n % q)) p.push(n); return p; })();
  const SHA_K = SHA_PRIMES.map(n => Math.floor((Math.cbrt(n) % 1) * 4294967296));
  const SHA_H0 = SHA_PRIMES.slice(0, 8).map(n => Math.floor((Math.sqrt(n) % 1) * 4294967296));
  function sha256Hex(text) {
    const b = new TextEncoder().encode(text), l = b.length, n = ((l + 9 + 63) >> 6) << 6;
    const m = new Uint8Array(n); m.set(b); m[l] = 0x80;
    const dv = new DataView(m.buffer); dv.setUint32(n - 8, Math.floor(l * 8 / 4294967296)); dv.setUint32(n - 4, (l * 8) >>> 0);
    let hs = SHA_H0.slice(); const w = new Uint32Array(64);
    for (let o = 0; o < n; o += 64) {
      for (let i = 0; i < 16; i++) w[i] = dv.getUint32(o + i * 4);
      for (let i = 16; i < 64; i++) {
        const a = w[i - 15], c = w[i - 2];
        const s0 = ((a >>> 7) | (a << 25)) ^ ((a >>> 18) | (a << 14)) ^ (a >>> 3);
        const s1 = ((c >>> 17) | (c << 15)) ^ ((c >>> 19) | (c << 13)) ^ (c >>> 10);
        w[i] = (w[i - 16] + s0 + w[i - 7] + s1) >>> 0;
      }
      let [a, b2, c, d, e, f, g, k] = hs;
      for (let i = 0; i < 64; i++) {
        const S1 = ((e >>> 6) | (e << 26)) ^ ((e >>> 11) | (e << 21)) ^ ((e >>> 25) | (e << 7));
        const t1 = (k + S1 + ((e & f) ^ (~e & g)) + SHA_K[i] + w[i]) >>> 0;
        const S0 = ((a >>> 2) | (a << 30)) ^ ((a >>> 13) | (a << 19)) ^ ((a >>> 22) | (a << 10));
        const t2 = (S0 + ((a & b2) ^ (a & c) ^ (b2 & c))) >>> 0;
        k = g; g = f; f = e; e = (d + t1) >>> 0; d = c; c = b2; b2 = a; a = (t1 + t2) >>> 0;
      }
      hs = [a, b2, c, d, e, f, g, k].map((v, i) => (hs[i] + v) >>> 0);
    }
    return hs.map(v => v.toString(16).padStart(8, "0")).join("");
  }
  function hashPassword(password, salt) {
    let digest = sha256Hex(salt + ":" + password);
    for (let i = 0; i < 5000; i++) digest = sha256Hex(digest + salt + password);
    return digest;
  }
  function newSalt() { return Array.from(crypto.getRandomValues(new Uint8Array(16))).map(x => x.toString(16).padStart(2, "0")).join(""); }
  function sameText(a, b) { a = String(a); b = String(b); let diff = a.length ^ b.length; for (let i = 0; i < Math.max(a.length, b.length); i++) diff |= (a.charCodeAt(i) || 0) ^ (b.charCodeAt(i) || 0); return diff === 0; }
  function verifyAdminPassword(admin, password) { return !!(admin && admin.passwordHash && admin.passwordSalt && sameText(hashPassword(String(password), admin.passwordSalt), admin.passwordHash)); }
  function setUserPassword(u, password) { u.passwordSalt = newSalt(); u.passwordHash = hashPassword(String(password), u.passwordSalt); delete u.password; u.passwordUpdatedAt = new Date().toISOString(); }
  function adminHasPassword() { const a = readUsers().find(u => u.id === ADMIN_ID); return !!(a && a.passwordHash && a.passwordSalt); }
  function refreshAdminSetup() { const box = $("admin-setup-box"); if (box) box.classList.toggle("hidden-view", adminHasPassword()); }
  function setAdminPassword(newPassword, confirmation) {
    if (adminHasPassword()) throw new Error("La clave del administrador ya fue creada. Para cambiarla, entra y usa «Cambiar mi contraseña».");
    if (!ADMIN_POLICY.test(String(newPassword))) throw new Error("La clave debe tener 10 caracteres como mínimo, con mayúscula, minúscula y número.");
    if (newPassword !== confirmation) throw new Error("Las claves no coinciden.");
    ensureAdmin();
    const users = readUsers(), admin = users.find(u => u.id === ADMIN_ID);
    if (!admin) throw new Error("No se pudo preparar la cuenta administradora.");
    admin.passwordSalt = newSalt(); admin.passwordHash = hashPassword(String(newPassword), admin.passwordSalt); admin.passwordUpdatedAt = new Date().toISOString();
    delete admin.password;
    saveUsers(users);
    return admin;
  }

  function ensureAdmin() {
    const users = readUsers();
    users.forEach(u => {
      if (!u.username) u.username = String(u.email || u.name || "usuario").split("@")[0].toLowerCase().replace(/[^a-z0-9_]/g, "");
      u.ledger = Array.isArray(u.ledger) ? u.ledger : [];
      if (u.role !== "admin" && u.password !== undefined && !u.passwordHash) setUserPassword(u, u.password); // migra claves viejas en texto
    });
    let admin = users.find(u => u.id === ADMIN_ID);
    if (!admin) {
      admin = users.find(u => String(u.email || "").trim().toLowerCase() === "admin@lotomax.demo");
      if (!admin) admin = users.find(u => u.role === "admin" && String(u.username || "").toLowerCase() === "admin");
      if (!admin) {
        admin = { id: ADMIN_ID, name: "Administrador LotoMax", username: "admin", role: "admin", balance: 0, createdAt: new Date().toISOString(), ledger: [] };
        users.push(admin);
      } else admin.id = ADMIN_ID;
    }
    // Evita que una cuenta antigua o de jugador compita con el usuario reservado "admin".
    users.forEach(u => {
      if (u !== admin && String(u.username || "").trim().toLowerCase() === "admin") {
        u.username = "admin_anterior_" + String(u.id || Date.now()).replace(/[^a-z0-9]/gi, "").slice(-8);
        if (u.role === "admin") u.role = "user";
      }
    });
    admin.username = "admin";
    admin.name = "Administrador LotoMax";
    admin.email = "admin@lotomax.demo";
    delete admin.password; // la clave en texto ya no existe: solo se guarda su huella
    admin.role = "admin";
    admin.balance = Number.isFinite(Number(admin.balance)) ? Number(admin.balance) : 0;
    admin.ledger = Array.isArray(admin.ledger) ? admin.ledger : [];
    saveUsers(users);
  }
  ensureAdmin();

  function getCurrentUser() {
    if (!current) return null;
    const u = readUsers().find(u => u.id === current.id) || null;
    return u && u.disabled ? null : u;
  }
  function showMessage(id, message, good = false) {
    const el = $(id);
    if (!el) return;
    el.textContent = message;
    el.className = `text-sm mt-3 ${good ? "text-emerald-600" : "text-red-600"}`;
  }
  function updateBalance() {
    const user = getCurrentUser();
    if (!user) return;
    ["header-balance", "main-balance", "side-balance"].forEach(id => {
      if ($(id)) $(id).textContent = money(user.balance);
    });
    if ($("header-name")) $("header-name").textContent = user.name;
    if ($("welcome-name")) $("welcome-name").textContent = user.name.split(" ")[0];
    if (window.LotoGame) window.LotoGame.refresh();
    if (user.role === "admin") renderAdmin();
  }
  function showApp(user) {
    current = { id: user.id };
    renderNotifications();
    $("auth-view").classList.add("hidden-view");
    $("header-account").classList.remove("hidden-view");
    $("header-account").classList.add("flex");
    if (["admin","subagent"].includes(user.role)) {
      $("app-view").classList.add("hidden-view");
      $("admin-view").classList.remove("hidden-view");
      document.querySelectorAll("[data-admin-owner-only]").forEach(el=>el.classList.toggle("hidden",user.role!=="admin"));
      document.querySelectorAll("[data-admin-subagent-only]").forEach(el=>el.classList.toggle("hidden",user.role!=="admin"));
      const badge=document.querySelector("#admin-view .rounded-full.bg-yellow-100"); if(badge)badge.innerHTML=user.role==="admin"?'<span class="w-2 h-2 rounded-full bg-yellow-500"></span> ACCESO ADMINISTRADOR':'<span class="w-2 h-2 rounded-full bg-sky-500"></span> ACCESO SUBAGENTE';
      renderAdmin(); marketRender();
    } else {
      $("admin-view").classList.add("hidden-view");
      $("app-view").classList.remove("hidden-view");
      updateBalance(); renderMyReferral();
      window.dispatchEvent(new CustomEvent("lotomax:login"));
    }
    if ($("header-name")) $("header-name").textContent = user.name;
    if ($("header-balance")) $("header-balance").textContent = user.role === "admin" ? "ADMIN" : user.role === "subagent" ? "SUBAGENTE" : money(user.balance);
  }
  function login(username, password) {
    const key = String(username || "").trim().toLowerCase();
    const readGuard = () => { try { return JSON.parse(localStorage.getItem(LOGIN_GUARD_KEY) || "{}"); } catch { return {}; } };
    const lock = readGuard()[key];
    if (lock && lock.until > Date.now()) throw new Error(`Demasiados intentos. Espera ${Math.ceil((lock.until - Date.now()) / 1000)} segundos.`);
    let user = null;
    if (key === "admin") {
      ensureAdmin();
      const admin = readUsers().find(u => u.id === ADMIN_ID);
      if (!admin) throw new Error("No se pudo preparar la cuenta administradora. Comprueba el almacenamiento del navegador.");
      if (!admin.passwordHash) { refreshAdminSetup(); throw new Error("Primero crea la clave del administrador en el recuadro amarillo."); }
      if (verifyAdminPassword(admin, password)) user = admin;
    } else {
      const cand = readUsers().find(u => String(u.username || "").trim().toLowerCase() === key && ["user","subagent"].includes(u.role));
      user = cand && verifyAdminPassword(cand, password) ? cand : null;
      if (user && user.disabled) throw new Error("Este acceso de subagente está desactivado. Comunícate con el administrador.");
    }
    if (!user) { const g = readGuard(); const v = g[key] || {count:0,until:0}; v.count++; if (v.count >= 5) { v.count = 0; v.until = Date.now() + 60000; } g[key] = v; localStorage.setItem(LOGIN_GUARD_KEY, JSON.stringify(g)); throw new Error(v.until > Date.now() ? "Cinco intentos fallidos. Cuenta bloqueada durante 60 segundos." : `Datos incorrectos. Intento ${v.count} de 5.`); }
    const g = readGuard(); delete g[key]; localStorage.setItem(LOGIN_GUARD_KEY, JSON.stringify(g));
    localStorage.setItem(SESSION_KEY, user.id); showApp(user);
  }
  function register(username, password, referralCode = "") {
    const users = readUsers(); username = String(username || "").trim();
    if (!/^[A-Za-z0-9_]{3,24}$/.test(username)) throw new Error("El usuario debe tener entre 3 y 24 caracteres: letras, números o guion bajo.");
    if (users.some(u => String(u.username || "").toLowerCase() === username.toLowerCase() || (u.role === "admin" && username.toLowerCase() === "admin"))) throw new Error("Ese nombre de usuario ya está ocupado.");
    if (!/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).{8,}$/.test(String(password))) throw new Error("Usa al menos 8 caracteres, con mayúscula, minúscula y número.");
    const code=String(referralCode||"").trim().toUpperCase();
    const inviter=code?users.find(u=>u.role!=="admin"&&String(u.referralCode||"").toUpperCase()===code):null;
    if(code&&!inviter)throw new Error("El código de invitación no es válido.");
    const now = new Date().toISOString();
    const user = { id:(crypto.randomUUID ? crypto.randomUUID() : String(Date.now())), name:username, username, role:"user", balance:0, createdAt:now, ledger:[], referralCode:makeReferralCode(username), referredBy:inviter?.id||null, referralRewarded:false };
    setUserPassword(user, password); users.push(user); saveUsers(users); localStorage.setItem(SESSION_KEY,user.id); showApp(user);
  }
  function createClientByAdmin(username, password, initialBalance) {
    const admin = getCurrentUser(); if (!admin || !["admin","subagent"].includes(admin.role)) throw new Error("Acceso no autorizado.");
    username=String(username||"").trim();
    if (!/^[A-Za-z0-9_]{3,24}$/.test(username)) throw new Error("El usuario debe tener entre 3 y 24 caracteres: letras, números o guion bajo.");
    if (!/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).{8,}$/.test(String(password))) throw new Error("La contraseña debe tener 8 caracteres como mínimo, con mayúscula, minúscula y número.");
    if (!Number.isFinite(initialBalance) || initialBalance < 0) throw new Error("El crédito inicial no puede ser negativo.");
    const users=readUsers(); if(users.some(u=>String(u.username||"").toLowerCase()===username.toLowerCase())) throw new Error("Ese nombre de usuario ya existe.");
    const now=new Date().toISOString(); const created={id:(crypto.randomUUID?crypto.randomUUID():`user-${Date.now()}`),name:username,username,role:"user",balance:Math.round(initialBalance*100)/100,createdAt:now,createdBy:admin.id,referralCode:makeReferralCode(username),referrals:[],ledger:initialBalance>0?[{type:"crédito inicial asignado por administrador",amount:initialBalance,reason:"Creación de cliente",date:now}]:[]}; setUserPassword(created, password);
    if (admin.role === "subagent" && created.balance > 0) {
      const wallet = users.find(u => u.id === admin.id);
      if (!wallet || Number(wallet.balance || 0) < created.balance) throw new Error(`Tu billetera no tiene créditos suficientes. Saldo: ${money(wallet ? wallet.balance || 0 : 0)}.`);
      wallet.balance = Math.round((Number(wallet.balance) - created.balance) * 100) / 100;
      wallet.ledger = wallet.ledger || [];
      wallet.ledger.unshift({ type: "crédito entregado a cliente", amount: created.balance, reason: `${username}: crédito inicial`, date: now });
    }
    users.push(created); saveUsers(users); renderAdmin(); return created;
  }

  function createSubagent(username,password) {
    const actor=getCurrentUser(); if(!actor || actor.role!=="admin") throw new Error("Solo el administrador principal puede crear subagentes.");
    username=String(username||"").trim();
    if(!/^[A-Za-z0-9_]{3,24}$/.test(username)) throw new Error("El usuario debe tener entre 3 y 24 caracteres.");
    if(!/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).{8,}$/.test(String(password))) throw new Error("Usa 8 caracteres como mínimo, con mayúscula, minúscula y número.");
    const users=readUsers(); if(users.some(u=>String(u.username||"").toLowerCase()===username.toLowerCase())) throw new Error("Ese usuario ya está ocupado.");
    const now=new Date().toISOString(); const sub={id:(crypto.randomUUID?crypto.randomUUID():`sub-${Date.now()}`),name:username,username,role:"subagent",balance:0,createdAt:now,createdBy:actor.id,ledger:[]}; setUserPassword(sub,password); users.push(sub); saveUsers(users); renderAdmin(); return sub;
  }
  function adjustSubagentWallet(id, amount, isLoad, reason = "") {
    const actor = getCurrentUser(); if (!actor || actor.role !== "admin") throw new Error("Solo el administrador principal puede ajustar la billetera de un subagente.");
    if (!Number.isFinite(amount) || amount <= 0) throw new Error("Ingresa un monto válido mayor que cero.");
    amount = Math.round(amount * 100) / 100;
    const users = readUsers(), sub = users.find(x => x.id === id && x.role === "subagent"); if (!sub) throw new Error("No se encontró el subagente.");
    if (!isLoad && Number(sub.balance || 0) < amount) throw new Error(`La billetera de ${sub.username} solo tiene ${money(sub.balance || 0)}.`);
    sub.balance = Math.round((Number(sub.balance || 0) + (isLoad ? amount : -amount)) * 100) / 100;
    sub.ledger = sub.ledger || [];
    const date = new Date().toISOString();
    sub.ledger.unshift({ type: isLoad ? "crédito cargado por administrador" : "crédito retirado por administrador", amount, reason, date });
    saveUsers(users);
    addNotification(sub.id, isLoad ? "credit" : "withdraw", isLoad ? "Billetera recargada" : "Retiro de billetera", `${isLoad ? "Se cargaron" : "Se retiraron"} ${money(amount)}. Tu billetera ahora tiene ${money(sub.balance)}.`, `wallet-${date}`);
    renderAdmin();
    return sub;
  }
  function toggleSubagent(id) {
    const actor=getCurrentUser(); if(!actor || actor.role!=="admin") throw new Error("Solo el administrador principal puede gestionar subagentes.");
    const users=readUsers(), u=users.find(x=>x.id===id&&x.role==="subagent"); if(!u) throw new Error("No se encontró el subagente.");
    u.disabled=!u.disabled; saveUsers(users); renderAdmin();
  }

  function changeOwnPassword(currentPassword, newPassword, confirmation) {
    const user = getCurrentUser();
    if (!user) throw new Error("Inicia sesión para cambiar tu contraseña.");
    const isAdmin = user.role === "admin";
    const okCurrent = verifyAdminPassword(user, currentPassword);
    if (!okCurrent) throw new Error("La contraseña actual no es correcta.");
    if (isAdmin ? !ADMIN_POLICY.test(String(newPassword)) : !USER_POLICY.test(String(newPassword))) throw new Error(isAdmin ? "La nueva clave debe tener 10 caracteres como mínimo, con mayúscula, minúscula y número." : "La nueva contraseña debe tener 8 caracteres como mínimo, con mayúscula, minúscula y número.");
    if (newPassword !== confirmation) throw new Error("Las nuevas contraseñas no coinciden.");
    if (newPassword === currentPassword) throw new Error("La nueva contraseña debe ser diferente a la actual.");
    const users = readUsers();
    const index = users.findIndex(u => u.id === user.id);
    if (index < 0) throw new Error("No se encontró tu cuenta.");
    setUserPassword(users[index], newPassword);
    users[index].passwordUpdatedAt = new Date().toISOString();
    saveUsers(users);
  }

  function resetClientPasswordByAdmin(userId, newPassword) {
    const admin = getCurrentUser();
    if (!admin || !["admin","subagent"].includes(admin.role)) throw new Error("Acceso no autorizado.");
    if (!/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).{8,}$/.test(String(newPassword))) throw new Error("La contraseña debe tener 8 caracteres como mínimo, con mayúscula, minúscula y número.");
    const users = readUsers();
    const index = users.findIndex(u => u.id === userId && u.role === "user");
    if (index < 0) throw new Error("No se encontró el cliente.");
    if (admin.role === "subagent" && users[index].createdBy !== admin.id) throw new Error("Solo puedes gestionar los clientes que tú creaste.");
    setUserPassword(users[index], newPassword);
    users[index].passwordUpdatedAt = new Date().toISOString();
    saveUsers(users);
    renderAdmin();
  }

  function updateUserBalance(userId, amount, type, reason = "") {
    if (!getCurrentUser() || !["admin","subagent"].includes(getCurrentUser().role)) throw new Error("Acceso no autorizado.");
    if (!Number.isFinite(amount) || amount <= 0) throw new Error("Ingresa un monto válido mayor que cero.");
    const users = readUsers();
    const index = users.findIndex(u => u.id === userId && u.role === "user");
    if (index < 0) throw new Error("No se encontró el usuario.");
    const actorNow = getCurrentUser();
    if (actorNow.role === "subagent" && users[index].createdBy !== actorNow.id) throw new Error("Solo puedes gestionar los clientes que tú creaste.");
    if (type === "ajuste negativo" && users[index].balance < amount) throw new Error("El usuario no tiene saldo suficiente.");
    const credit = type === "ajuste positivo";
    // Un subagente no crea créditos: lo que entrega sale de su billetera y lo que retira vuelve a ella.
    let walletIndex = -1;
    if (actorNow.role === "subagent") {
      walletIndex = users.findIndex(u => u.id === actorNow.id);
      if (walletIndex < 0) throw new Error("No se encontró tu billetera.");
      if (credit && Number(users[walletIndex].balance || 0) < amount) throw new Error(`Tu billetera no tiene créditos suficientes. Saldo: ${money(users[walletIndex].balance || 0)}.`);
    }
    users[index].balance = Math.round((users[index].balance + (credit ? amount : -amount)) * 100) / 100;
    users[index].ledger = users[index].ledger || [];
    users[index].ledger.unshift({ type: credit ? "crédito agregado por administrador" : "crédito descontado por administrador", amount, reason, date: new Date().toISOString() });
    if (walletIndex >= 0) {
      const wallet = users[walletIndex];
      wallet.balance = Math.round((Number(wallet.balance || 0) + (credit ? -amount : amount)) * 100) / 100;
      wallet.ledger = wallet.ledger || [];
      wallet.ledger.unshift({ type: credit ? "crédito entregado a cliente" : "crédito recuperado de cliente", amount, reason: `${users[index].username || users[index].name}${reason ? ": " + reason : ""}`, date: new Date().toISOString() });
    }
    saveUsers(users);
    const updatedUser = readUsers().find(u => u.id === userId);
    if(credit && updatedUser && !updatedUser.referralRewarded) processReferralReward(updatedUser, amount);
    addNotification(userId, credit ? "credit" : "withdraw", credit ? "Recarga de saldo realizada" : "Retiro de saldo realizado", `${credit ? "Se agregaron" : "Se descontaron"} ${money(amount)}. Tu saldo actual es ${money(updatedUser.balance)}.`, `movement-${updatedUser.ledger[0].date}-${updatedUser.ledger[0].type}`);
    renderAdmin();
    return updatedUser;
  }
  function changeBalance(amount, type) {
    const user = getCurrentUser();
    if (!user || user.role !== "user") throw new Error("Inicia sesión con una cuenta de jugador.");
    if (!Number.isFinite(amount) || amount <= 0) throw new Error("Ingresa un monto válido.");
    if ((type === "retiro virtual" || type === "compra de tickets") && amount > user.balance) throw new Error("No tienes saldo suficiente.");
    const users = readUsers();
    const index = users.findIndex(u => u.id === user.id);
    if (index < 0) throw new Error("No se encontró la cuenta.");
    const isCredit = type === "recarga virtual" || type === "premio virtual";
    users[index].balance = Math.round((users[index].balance + (isCredit ? amount : -amount)) * 100) / 100;
    users[index].ledger = users[index].ledger || [];
    users[index].ledger.unshift({ type, amount, date: new Date().toISOString() });
    saveUsers(users);
    updateBalance();
  }
  function logout() {
    localStorage.removeItem(SESSION_KEY);
    current = null;
    $("app-view").classList.add("hidden-view");
    $("admin-view").classList.add("hidden-view");
    $("auth-view").classList.remove("hidden-view");
    $("header-account").classList.add("hidden-view");
  }

  function renderFinancialPanel() {
    const users = readUsers().filter(u => u.role !== "admin");
    const all = users.flatMap(u => (u.ledger || []).map(m => ({...m, user:u.username || u.name}))).sort((a,b)=>new Date(b.date)-new Date(a.date));
    const period = $("finance-period")?.value || "month";
    const now = new Date();
    const rows = all.filter(m => {
      const d = new Date(m.date);
      if (!Number.isFinite(d.getTime())) return false;
      if (period === "today") return d.toDateString() === now.toDateString();
      if (period === "month") return d.getFullYear() === now.getFullYear() && d.getMonth() === now.getMonth();
      return true;
    });
    const total = (pattern) => rows.filter(m => pattern.test(String(m.type || ""))).reduce((sum,m)=>sum+Math.abs(Number(m.amount)||0),0);
    const sales = total(/compra de tickets/i);
    const topups = total(/crédito agregado por administrador|crédito inicial asignado|recarga virtual/i);
    const withdrawals = total(/crédito descontado por administrador|retiro virtual/i);
    const prizes = total(/premio virtual/i);
    const balance = users.reduce((sum,u)=>sum+(Number(u.balance)||0),0);
    $("finance-sales").textContent = money(sales);
    $("finance-topups").textContent = money(topups);
    $("finance-withdrawals").textContent = money(withdrawals);
    $("finance-prizes").textContent = money(prizes);
    $("finance-net").textContent = money(sales-prizes);
    $("finance-count").textContent = rows.length;
    $("finance-balance").textContent = money(balance);
    $("finance-movements").innerHTML = rows.length ? rows.slice(0,5).map(m=>`<tr class="border-b border-slate-100"><td class="py-2 pr-3 text-slate-500">${new Date(m.date).toLocaleString("es-BO")}</td><td class="py-2 pr-3 font-bold">${escapeHtml(m.user||"")}</td><td class="py-2 pr-3">${escapeHtml(m.type||"Movimiento")}</td><td class="py-2 text-right font-black">${money(m.amount||0)}</td></tr>`).join("") : '<tr><td colspan="4" class="py-4 text-center text-slate-400">No hay movimientos en este período.</td></tr>';
  }

  function renderAdmin() {
    if (!getCurrentUser() || !["admin","subagent"].includes(getCurrentUser().role)) return;
    const users = readUsers();
    const players = users.filter(u => u.role === "user");
    const data = window.LotoGame?.getAdminData?.() || { pools: [], results: [], ticketCount: 0, tickets: [] };
    const actor=getCurrentUser();
    const managed=actor.role==="admin"?players:players.filter(u=>u.createdBy===actor.id);
    const created=players.filter(u=>u.createdBy===actor.id);
    const rechargeTypes=/recarga virtual|crédito inicial asignado|crédito agregado por administrador/i;
    const rechargeTotal=managed.reduce((sum,u)=>sum+(u.ledger||[]).filter(m=>rechargeTypes.test(String(m.type||""))).reduce((v,m)=>v+Math.max(0,Number(m.amount)||0),0),0);
    const soldTickets=actor.role==="admin"?Number(data.ticketCount||0):(data.tickets||[]).filter(t=>t.sellerId===actor.id).length;
    if($("agent-wallet-total")) $("agent-wallet-total").textContent=money(actor.balance||0);
    if($("agent-client-total")) $("agent-client-total").textContent=managed.length;
    if($("agent-created-total")) $("agent-created-total").textContent=created.length;
    if($("agent-topups-total")) $("agent-topups-total").textContent=money(rechargeTotal);
    if($("agent-tickets-total")) $("agent-tickets-total").textContent=soldTickets;
    if($("agent-summary-role")) $("agent-summary-role").textContent=actor.role==="admin"?"Administrador":"Subagente";
    $("admin-total-users").textContent = managed.length;
    $("admin-total-balance").textContent = money(managed.reduce((sum, u) => sum + Number(u.balance || 0), 0));
    $("admin-total-tickets").textContent = soldTickets;
    $("admin-total-draws").textContent = data.results.length;
    renderFinancialPanel(); renderReferralAdmin(); renderPayroll();
    const subagents=users.filter(u=>u.role==="subagent");
    if($("subagent-table")) $("subagent-table").innerHTML=subagents.length?subagents.map(u=>`<tr class="border-b border-slate-100"><td class="py-2 pr-3 font-bold">${escapeHtml(u.username)}</td><td class="py-2 pr-3 font-black">${money(u.balance)}</td><td class="py-2 pr-3">${new Date(u.createdAt).toLocaleDateString("es-BO")}</td><td class="py-2"><span class="mr-2 ${u.disabled?'text-rose-600':'text-emerald-700'}">${u.disabled?'Desactivado':'Activo'}</span><button data-subagent-toggle="${u.id}" class="rounded-lg bg-slate-100 px-3 py-1.5 font-bold">${u.disabled?'Activar':'Desactivar'}</button> <button data-subagent-wallet="${u.id}" class="rounded-lg bg-yellow-100 text-yellow-900 px-3 py-1.5 font-bold">Ajustar billetera</button></td></tr>`).join(""):'<tr><td colspan="4" class="py-4 text-center text-slate-400">Todavía no hay subagentes.</td></tr>';
    $("subagent-table")?.querySelectorAll("[data-subagent-wallet]").forEach(b => b.addEventListener("click", async () => {
      const target = readUsers().find(u => u.id === b.dataset.subagentWallet); if (!target) return;
      const v = await askForm(`Billetera de ${target.username}\nSaldo actual: ${money(target.balance || 0)}`, [{label:"Acción", type:"select", options:[["cargar","Cargar créditos"],["retirar","Retirar créditos"]]}, {label:"Monto de créditos", type:"number", value:"100"}, {label:"Motivo", value:"Carga de billetera"}]);
      if (!v) return;
      try { adjustSubagentWallet(target.id, Number(v[1]), v[0] === "cargar", v[2] || "Carga de billetera"); showMessage("subagent-admin-message", "Billetera actualizada correctamente.", true); } catch (err) { showMessage("subagent-admin-message", err.message); }
    }));
    $("subagent-table")?.querySelectorAll("[data-subagent-toggle]").forEach(b=>b.addEventListener("click",()=>{try{toggleSubagent(b.dataset.subagentToggle);}catch(e){showMessage("subagent-admin-message",e.message);}}));

    const search = ($("admin-user-search")?.value || "").trim().toLowerCase();
    const filtered = managed.filter(u => `${u.name} ${u.username || ""}`.toLowerCase().includes(search));
    $("admin-users-table").innerHTML = filtered.length ? filtered.map(u => `
      <tr class="border-b border-slate-100">
        <td class="py-3 pr-3"><strong class="block text-navy">${escapeHtml(u.name)}</strong><span class="text-xs text-slate-400">${escapeHtml(u.username || "")}</span></td>
        <td class="py-3 pr-3 font-black">${money(u.balance)}</td>
        <td class="py-3 pr-3 text-xs text-slate-500">${new Date(u.createdAt).toLocaleDateString("es-BO")}</td>
        <td class="py-3"><div class="flex flex-wrap gap-1"><button data-adjust="${u.id}" class="rounded-lg bg-yellow-100 text-yellow-900 px-3 py-2 text-xs font-black hover:bg-yellow-200">Ajustar saldo</button><button data-reset-password="${u.id}" class="rounded-lg bg-blue-100 text-blue-900 px-3 py-2 text-xs font-black hover:bg-blue-200">Restablecer contraseña</button></div></td>
      </tr>`).join("") : '<tr><td colspan="4" class="py-5 text-center text-slate-400">No se encontraron usuarios.</td></tr>';

    $("admin-pools").innerHTML = data.pools.map(p => `
      <div class="bg-white/10 rounded-xl p-3"><div class="flex justify-between text-sm"><strong>${money(p.price)}</strong><strong>${p.count}/${p.max}</strong></div><div class="h-2 bg-white/15 rounded-full mt-2 overflow-hidden"><div class="h-full bg-yellow-400" style="width:${p.max ? p.count/p.max*100 : 0}%"></div></div><p class="text-[10px] text-blue-200 mt-1">${p.count === p.max ? "Completo" : "En venta"}</p></div>`).join("");

    const tickets = actor.role==="admin" ? data.tickets : data.tickets.filter(t=>t.sellerId===actor.id);
    $("admin-tickets-table").innerHTML = tickets.length ? tickets.map(t => `
      <tr class="border-b border-slate-100"><td class="py-3 pr-3 font-bold">${money(t.price)}</td><td class="py-3 pr-3">#${t.number}</td><td class="py-3 pr-3">${escapeHtml(t.owner)}</td><td class="py-3 text-xs text-slate-500">${new Date(t.purchasedAt).toLocaleString("es-BO")}</td></tr>`).join("") : '<tr><td colspan="4" class="py-5 text-center text-slate-400">No hay tickets activos.</td></tr>';

    const ledger = managed.flatMap(u => (u.ledger || []).map(m => ({...m, user: u.name})))
      .sort((a,b) => new Date(b.date) - new Date(a.date)).slice(0,5);
    $("admin-ledger-table").innerHTML = ledger.length ? ledger.map(m => `
      <tr class="border-b border-slate-100"><td class="py-3 pr-3 text-xs text-slate-500">${new Date(m.date).toLocaleString("es-BO")}</td><td class="py-3 pr-3">${escapeHtml(m.user)}</td><td class="py-3 pr-3">${escapeHtml(m.type)}</td><td class="py-3 font-bold">${money(m.amount)}</td></tr>`).join("") : '<tr><td colspan="4" class="py-5 text-center text-slate-400">Todavía no hay movimientos.</td></tr>';

    $("admin-users-table").querySelectorAll("[data-adjust]").forEach(btn => btn.addEventListener("click", () => {
      const id = btn.dataset.adjust;
      const target = readUsers().find(u => u.id === id);
      if (!target) return;
      askForm(`Ajustar créditos de ${target.name}`, [{label:"Acción", type:"select", options:[["sumar","Sumar créditos"],["descontar","Descontar créditos"]]}, {label:"Monto de créditos virtuales", type:"number", value:"50"}, {label:"Motivo del ajuste", value:"Ajuste administrativo"}]).then(v => {
        if (!v) return;
        try {
          updateUserBalance(id, Number(v[1]), v[0] === "sumar" ? "ajuste positivo" : "ajuste negativo", v[2] || "Ajuste administrativo");
          showMessage("admin-user-message", "Saldo actualizado correctamente.", true);
        } catch (err) { showMessage("admin-user-message", err.message); }
      });
    }));
    $("admin-users-table").querySelectorAll("[data-reset-password]").forEach(btn => btn.addEventListener("click", () => {
      const id = btn.dataset.resetPassword;
      const target = readUsers().find(u => u.id === id && u.role !== "admin");
      if (!target) return;
      askForm(`Restablecer contraseña de ${target.username || target.name}`, [{label:"Nueva contraseña (mínimo 8 caracteres, con mayúscula, minúscula y número)", value:""}]).then(v => {
        if (!v) return;
        try {
          resetClientPasswordByAdmin(id, v[0]);
          showMessage("admin-user-message", `Contraseña restablecida para ${target.username || target.name}. Comunícale la nueva contraseña de forma privada.`, true);
        } catch (err) { showMessage("admin-user-message", err.message); }
      });
    }));
  }
  function escapeHtml(value) {
    return String(value).replace(/[&<>"']/g, c => ({ "&":"&amp;", "<":"&lt;", ">":"&gt;", '"':"&quot;", "'":"&#39;" }[c]));
  }

  $("tab-login").addEventListener("click", () => {
    $("login-form").classList.remove("hidden-view"); $("register-form").classList.add("hidden-view");
    $("tab-login").className = "tab-active rounded-lg py-2.5 font-bold text-sm";
    $("tab-register").className = "rounded-lg py-2.5 font-bold text-sm";
    $("auth-message").textContent = "";
  });
  $("tab-register").addEventListener("click", () => {
    $("register-form").classList.remove("hidden-view"); $("login-form").classList.add("hidden-view");
    $("tab-register").className = "tab-active rounded-lg py-2.5 font-bold text-sm";
    $("tab-login").className = "rounded-lg py-2.5 font-bold text-sm";
    $("auth-message").textContent = "";
  });
  document.querySelectorAll("[data-show-password]").forEach(button => button.addEventListener("click", () => {
    const field = $(button.dataset.showPassword);
    field.type = field.type === "password" ? "text" : "password";
    button.textContent = field.type === "password" ? "Mostrar contraseña" : "Ocultar contraseña";
  }));
  $("login-form").addEventListener("submit", e => {
    e.preventDefault();
    try { login($("login-email").value, $("login-password").value); showMessage("auth-message", "Acceso correcto.", true); }
    catch (err) { showMessage("auth-message", err.message); }
  });
  $("register-form").addEventListener("submit", e => {
    e.preventDefault();
    try { register($("reg-name").value, $("reg-password").value, $("reg-referral")?.value||""); }
    catch (err) { showMessage("auth-message", err.message); }
  });
  $("toggle-password-panel").addEventListener("click", () => $("password-panel").classList.toggle("hidden"));
  $("close-password-panel").addEventListener("click", () => $("password-panel").classList.add("hidden"));
  $("change-password-form").addEventListener("submit", e => {
    e.preventDefault();
    try {
      changeOwnPassword($("current-password").value, $("new-password").value, $("confirm-password").value);
      e.target.reset();
      showMessage("password-message", "Tu contraseña se actualizó correctamente. Usa la nueva contraseña la próxima vez que ingreses.", true);
    } catch (err) { showMessage("password-message", err.message); }
  });
  $("logout-btn").addEventListener("click", logout);
  function openReceipt(title, content) {
    const modal=$("receipt-modal"); $("receipt-text").value=`LO TOMAX AURORA\n${title}\n\n${content}`;
    $("receipt-status").textContent=""; modal.classList.remove("hidden"); modal.classList.add("flex");
  }
  $("receipt-close").addEventListener("click",()=>{const m=$("receipt-modal");m.classList.add("hidden");m.classList.remove("flex");});
  $("receipt-copy").addEventListener("click",async()=>{
    const value=$("receipt-text").value;
    try { if(navigator.clipboard && window.isSecureContext) await navigator.clipboard.writeText(value); else { const area=$("receipt-text"); area.select(); document.execCommand("copy"); }
      $("receipt-status").textContent="¡Comprobante copiado! Ya puedes pegarlo en WhatsApp.";
    } catch { $("receipt-text").select(); $("receipt-status").textContent="Selecciona el texto y cópialo manualmente."; }
  });

  // Acciones rápidas del administrador: crear cliente, cargar y retirar crédito.
  const adminActionPanel = $("admin-action-panel");
  const adminActionForms = {
    create: $("admin-create-form"),
    credit: $("admin-credit-form"),
    withdraw: $("admin-withdraw-form")
  };
  document.querySelectorAll("[data-admin-action]").forEach(button => {
    button.addEventListener("click", () => {
      const action = button.dataset.adminAction;
      Object.entries(adminActionForms).forEach(([key, form]) => {
        form.classList.add("hidden");
        form.classList.remove("grid");
        if (key === action) { form.classList.remove("hidden"); form.classList.add("grid"); }
      });
      $("admin-action-title").textContent = action === "create" ? "Crear nuevo cliente" : action === "credit" ? "Cargar crédito a cliente" : "Retirar crédito de cliente";
      $("admin-action-message").textContent = "";
      adminActionPanel.classList.remove("hidden");
      adminActionPanel.scrollIntoView({ behavior: "smooth", block: "start" });
    });
  });
  $("admin-action-close").addEventListener("click", () => adminActionPanel.classList.add("hidden"));
  $("subagent-create-form")?.addEventListener("submit",e=>{e.preventDefault();try{const sub=createSubagent($("subagent-new-username").value,$("subagent-new-password").value);e.target.reset();showMessage("subagent-admin-message",`Subagente ${sub.username} creado. Ya puede ingresar con su propio usuario y contraseña.`,true);}catch(err){showMessage("subagent-admin-message",err.message);}});
  $("admin-create-form").addEventListener("submit", e => {
    e.preventDefault();
    try {
      const username=$("admin-new-name").value.trim(), password=$("admin-new-password").value, initial=Number($("admin-new-balance").value);
      const created=createClientByAdmin(username,password,initial);
      e.target.reset(); $("admin-new-balance").value = "0";
      showMessage("admin-action-message", "Cliente creado correctamente.", true);
      openReceipt("NUEVO USUARIO", `✅ NUEVO USUARIO CREADO\nUsuario: ${created.username}\nContraseña: ${password}\nSaldo inicial: ${money(created.balance)}\n\nIngreso al juego:\n${location.href}`);
    } catch (err) { showMessage("admin-action-message", err.message); }
  });
  function adminBalanceAction(kind) {
    const isCredit = kind === "credit";
    const username = $("admin-" + kind + "-email").value.trim().toLowerCase();
    const amount = Number($("admin-" + kind + "-amount").value);
    const reason = $("admin-" + kind + "-reason").value.trim() || (isCredit ? "Carga de crédito por administrador" : "Retiro de crédito por administrador");
    try {
      const target = readUsers().find(u => String(u.username || "").toLowerCase() === username && u.role !== "admin");
      if (!target) throw new Error("No se encontró un cliente con ese nombre de usuario.");
      const updated=updateUserBalance(target.id, amount, isCredit ? "ajuste positivo" : "ajuste negativo", reason);
      const successMessage = isCredit ? "Crédito cargado correctamente." : "Crédito retirado correctamente.";
      showMessage("admin-action-message", successMessage, true);
      openReceipt(isCredit ? "RECARGA EXITOSA" : "RETIRO EXITOSO", `${isCredit ? "✅ RECARGA EXITOSA" : "✅ RETIRO EXITOSO"} A ${updated.username}\n\nMonto: ${money(amount)}\nNuevo balance: ${money(updated.balance)}\nUsuario: ${updated.username}\n\nIngreso al juego:\n${location.href}`);
      $("admin-" + kind + "-amount").value = "";
      $("admin-" + kind + "-reason").value = "";
    } catch (err) { showMessage("admin-action-message", err.message); }
  }
  $("admin-credit-form").addEventListener("submit", e => { e.preventDefault(); adminBalanceAction("credit"); });
  $("admin-withdraw-form").addEventListener("submit", e => { e.preventDefault(); adminBalanceAction("withdraw"); });

  const PAYROLL_SETTINGS_KEY="lotomax_payroll_settings_v1", PAYROLL_PAYMENTS_KEY="lotomax_payroll_payments_v1";
  const payrollDefaults={fixedRate:7};
  function payrollSettings(){try{const raw=localStorage.getItem(PAYROLL_SETTINGS_KEY);if(!raw)return {...payrollDefaults};const saved=JSON.parse(raw);const fixedRate=Number.isFinite(Number(saved.fixedRate))?Number(saved.fixedRate):7;return {fixedRate};}catch{return {...payrollDefaults};}}
  function payrollPayments(){try{return JSON.parse(localStorage.getItem(PAYROLL_PAYMENTS_KEY)||"[]");}catch{return [];}}
  function payrollCommission(sales,c){return sales*Number(c.fixedRate||0)/100;}
  function renderPayroll(){
    if(getCurrentUser()?.role!=="admin")return;
    const c=payrollSettings(); const rateEl=$("payroll-fixed-rate");if(rateEl&&document.activeElement!==rateEl)rateEl.value=c.fixedRate;
    const monthEl=$("payroll-month");if(!monthEl.value)monthEl.value=new Date().toISOString().slice(0,7);
    const month=monthEl.value, start=new Date(Number(month.slice(0,4)),Number(month.slice(5,7))-1,1).toISOString(), end=new Date(Number(month.slice(0,4)),Number(month.slice(5,7)),1).toISOString();
    const users=readUsers(), subs=users.filter(u=>u.role==="subagent"), tickets=window.LotoGame?.getAdminData?.().history||[];
    const payments=payrollPayments();
    $("payroll-table").innerHTML=subs.length?subs.map(sub=>{
      const sales=tickets.filter(t=>t.sellerId===sub.id&&t.purchasedAt>=start&&t.purchasedAt<end).reduce((a,t)=>a+Number(t.price||0),0);
      const amount=Math.round(payrollCommission(sales,c)*100)/100, paid=payments.find(p=>p.subagentId===sub.id&&p.month===month);
      return `<tr class="border-b border-slate-100"><td class="py-3 pr-3 font-bold">${escapeHtml(sub.username)}</td><td class="py-3 pr-3">${money(sales)}</td><td class="py-3 pr-3 font-black text-emerald-700">${money(amount)}</td><td class="py-3 pr-3"><span class="${paid?'text-emerald-700':'text-amber-700'} font-bold">${paid?'Pagada':'Pendiente'}</span>${paid?`<div class="text-[10px] text-slate-400">${new Date(paid.paidAt).toLocaleDateString("es-BO")}</div>`:""}</td><td class="py-3">${paid?"—":`<button data-payroll-pay="${sub.id}" data-payroll-amount="${amount}" class="rounded-lg bg-emerald-700 text-white px-3 py-1.5 font-bold">Registrar pago</button>`}</td></tr>`;
    }).join(""):'<tr><td colspan="5" class="py-4 text-center text-slate-400">Todavía no hay subagentes.</td></tr>';
    $("payroll-table").querySelectorAll("[data-payroll-pay]").forEach(btn=>btn.addEventListener("click",async()=>{
      const amount=Number(btn.dataset.payrollAmount);if(!(await askForm(`¿Confirmas el pago de ${money(amount)} a este subagente por ${month}?`,[],"Confirmar")))return;
      const list=payrollPayments();list.push({subagentId:btn.dataset.payrollPay,month,amount,paidAt:new Date().toISOString(),paidBy:getCurrentUser().id});localStorage.setItem(PAYROLL_PAYMENTS_KEY,JSON.stringify(list));renderPayroll();
    }));
  }
  $("payroll-settings-form")?.addEventListener("submit",e=>{e.preventDefault();const fixedRate=Number($("payroll-fixed-rate").value);if(!Number.isFinite(fixedRate)||fixedRate<0||fixedRate>100){showMessage("payroll-settings-message","Ingresa una comisión válida entre 0% y 100%.");return;}localStorage.setItem(PAYROLL_SETTINGS_KEY,JSON.stringify({fixedRate}));showMessage("payroll-settings-message","Comisión fija guardada correctamente.",true);renderPayroll();});
  $("payroll-month")?.addEventListener("change",renderPayroll);

  $("finance-period").addEventListener("change", renderFinancialPanel);
  $("referral-settings-form")?.addEventListener("submit",e=>{e.preventDefault();const reward=Number($("referral-reward").value),minTopup=Number($("referral-min-topup").value);if(!Number.isFinite(reward)||reward<0||!Number.isFinite(minTopup)||minTopup<=0){showMessage("referral-admin-message","Ingresa valores válidos.");return;}localStorage.setItem(REFERRAL_CONFIG_KEY,JSON.stringify({reward,minTopup}));showMessage("referral-admin-message","Reglas de invitación guardadas correctamente.",true);renderReferralAdmin();});
  $("copy-referral-code")?.addEventListener("click",async()=>{const code=$("my-referral-code").value;try{await navigator.clipboard.writeText(code);$("referral-status").textContent="Código copiado. Compártelo con tus amigos.";}catch{$("my-referral-code").select();$("referral-status").textContent="Selecciona y copia tu código.";}});
  $("admin-user-search").addEventListener("input", renderAdmin);
  $("admin-refresh").addEventListener("click", renderAdmin);

  // Navegación y consultas del panel de informes.
  const reportButtons = [...document.querySelectorAll("[data-report]")];
  const reportOutput = $("report-output");
  function showReport(type) {
    const users = readUsers().filter(u => u.role !== "admin");
    const movements = users.flatMap(u => (u.ledger || []).map(m => ({...m, user:u.username || u.name}))).sort((a,b)=>new Date(b.date)-new Date(a.date));
    const now = new Date(); const monthStart = new Date(now.getFullYear(),now.getMonth(),1); const lastStart = new Date(now.getFullYear(),now.getMonth()-1,1); const lastEnd = new Date(now.getFullYear(),now.getMonth(),1);
    const current = movements.filter(m=>new Date(m.date)>=monthStart); const last = movements.filter(m=>new Date(m.date)>=lastStart && new Date(m.date)<lastEnd);
    const game = window.LotoGame?.getAdminData?.() || {tickets:[],results:[],ticketCount:0};
    const table = rows => rows.length ? `<div class="overflow-x-auto"><table class="w-full text-left text-xs"><thead><tr class="text-slate-400"><th class="p-2">Fecha</th><th class="p-2">Usuario</th><th class="p-2">Movimiento</th><th class="p-2">Monto</th></tr></thead><tbody>${rows.slice(0,100).map(m=>`<tr class="border-t border-slate-700"><td class="p-2">${new Date(m.date).toLocaleString("es-BO")}</td><td class="p-2">${escapeHtml(m.user||"")}</td><td class="p-2">${escapeHtml(m.type||"")}</td><td class="p-2">${money(m.amount||0)}</td></tr>`).join("")}</tbody></table></div>` : '<p class="text-slate-400">No hay registros para este informe.</p>';
    const title = reportButtons.find(b=>b.dataset.report===type)?.textContent.trim() || "Informe";
    let body="";
    if(type==="period-current" || type==="period-last" || type==="summary") { const rows=type==="period-current"?current:type==="period-last"?last:movements; const credits=rows.filter(m=>/bono|crédito agregado|crédito inicial|premio|recarga/i.test(m.type)).reduce((a,m)=>a+Number(m.amount||0),0); const debits=rows.filter(m=>/descontado|retiro|compra/i.test(m.type)).reduce((a,m)=>a+Number(m.amount||0),0); body=`<div class="grid grid-cols-2 gap-3 mb-4"><div class="rounded-lg bg-slate-800 p-3">Movimientos<strong class="block text-xl">${rows.length}</strong></div><div class="rounded-lg bg-slate-800 p-3">Clientes<strong class="block text-xl">${users.length}</strong></div><div class="rounded-lg bg-slate-800 p-3">Créditos registrados<strong class="block text-lg">${money(credits)}</strong></div><div class="rounded-lg bg-slate-800 p-3">Débitos registrados<strong class="block text-lg">${money(debits)}</strong></div></div>${table(rows)}`; }
    else if(type==="agent-transactions" || type==="client-transactions" || type==="withdrawals") { const rows=type==="withdrawals"?movements.filter(m=>/retiro|descontado/i.test(m.type)):movements; body=table(rows); }
    else if(type==="subs") body=`<p class="mb-3">Total de clientes registrados: <strong>${users.length}</strong></p>${users.length?users.map(u=>`<div class="border-t border-slate-700 py-2">${escapeHtml(u.username||u.name)} · ${money(u.balance)} · ${new Date(u.createdAt).toLocaleDateString("es-BO")}</div>`).join(""):'<p class="text-slate-400">Todavía no hay clientes.</p>'}`;
    else if(type==="bets") body=game.tickets?.length?`<p class="mb-3">Tickets activos: ${game.ticketCount}</p><div>${game.tickets.map(t=>`<div class="border-t border-slate-700 py-2">${escapeHtml(t.owner)} · Ticket #${t.number} · ${money(t.price)} · ${new Date(t.purchasedAt).toLocaleString("es-BO")}</div>`).join("")}</div>`:'<p class="text-slate-400">No hay tickets activos. Los resultados de sorteos quedan reflejados en el historial general.</p>';
    else if(type==="devices") body='<p class="text-slate-400">Esta versión local no recopila ni almacena información de dispositivos.</p>';
    else if(type==="poker") body='<p class="text-slate-400">El módulo de póker no forma parte de LotoMax; este informe no tiene datos disponibles.</p>';
    reportOutput.innerHTML=`<h3 class="font-bold text-base mb-3">${escapeHtml(title)}</h3>${body}`;
  }
  $("admin-tab-panel").addEventListener("click",()=>{ $("admin-reports-view").classList.add("hidden"); $("admin-tab-panel").className="rounded-xl bg-slate-950 px-5 py-3 font-bold"; $("admin-tab-reports").className="rounded-xl bg-slate-800 px-5 py-3 font-bold"; });
  $("admin-tab-reports").addEventListener("click",()=>{ $("admin-reports-view").classList.remove("hidden"); $("admin-tab-reports").className="rounded-xl bg-slate-950 px-5 py-3 font-bold"; $("admin-tab-panel").className="rounded-xl bg-slate-800 px-5 py-3 font-bold"; });
  reportButtons.forEach(b=>b.addEventListener("click",()=>{reportButtons.forEach(x=>x.classList.remove("active"));b.classList.add("active");showReport(b.dataset.report);}));
  $("report-search").addEventListener("input",e=>{const q=e.target.value.toLowerCase();document.querySelectorAll(".report-group").forEach(g=>{let visible=0;g.querySelectorAll("[data-report]").forEach(b=>{const ok=b.textContent.toLowerCase().includes(q);b.classList.toggle("hidden",!ok);if(ok)visible++;});g.classList.toggle("hidden",visible===0);});});

  // Mercado local de créditos entre subagentes: inventario reservado al publicar.
  const MARKET_KEY = "lotomax_agent_credit_market_v1";
  const marketRead = () => { try { return JSON.parse(localStorage.getItem(MARKET_KEY)||'{"offers":[],"orders":[]}'); } catch { return {offers:[],orders:[]}; } };
  const marketSave = m => { try { localStorage.setItem(MARKET_KEY, JSON.stringify(m)); return true; } catch { alert("No se pudo guardar: el almacenamiento del navegador está lleno. Usa una imagen más pequeña."); return false; } };
  const marketEsc = v => String(v??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
  const marketMoney = n => `Bs ${Number(n).toFixed(2)}`;
  function marketRender(){
    const me=getCurrentUser(); if(!me || !["subagent","admin"].includes(me.role)) return;
    const m=marketRead(), offers=(m.offers||[]).filter(o=>o.remaining>0 && o.status==="open" && o.sellerId!==me.id);
    const offerBox=$("market-offers"), orderBox=$("market-orders");
    if(offerBox) offerBox.innerHTML=offers.length?offers.map(o=>`<article class="rounded-xl border border-slate-200 p-3"><div class="flex justify-between gap-2"><b class="text-navy">${marketEsc(o.sellerName)}</b><span class="text-xs rounded-full bg-emerald-50 text-emerald-700 px-2 py-1">${Number(o.discount)===0?"A la par":"-"+Number(o.discount).toFixed(1)+"%"}</span></div><p class="text-sm mt-1">Disponible: <b>${marketMoney(o.remaining)}</b> · Pagas: <b class="text-emerald-700">${marketMoney(o.remaining*(1-o.discount/100))}</b></p><p class="text-[11px] text-slate-500 mb-2">Precio por cada Bs 100: ${marketMoney(100*(1-o.discount/100))}</p><form data-market-buy="${o.id}" class="flex gap-2"><input name="amount" type="number" min="1" max="${o.remaining}" step="0.01" required placeholder="Cantidad" class="min-w-0 flex-1 rounded-lg border px-2 py-2 text-sm"><button class="rounded-lg bg-skydeep text-white px-3 py-2 text-xs font-bold">Comprar</button></form></article>`).join(""):'<p class="text-sm text-slate-400">No hay ofertas disponibles de otros agentes.</p>';
    const mineOrders=(m.orders||[]).filter(o=>o.buyerId===me.id||o.sellerId===me.id).sort((a,b)=>b.createdAt-a.createdAt);
    if(orderBox) orderBox.innerHTML=mineOrders.length?mineOrders.map(o=>{const buyer=o.buyerId===me.id;const status={awaiting_payment:"Esperando comprobante",awaiting_seller:"Comprobante enviado · Verificar pago",completed:"Completada",rejected:"Rechazada · Créditos devueltos"}[o.status]||o.status;let actions="";if(buyer&&o.status==="awaiting_payment")actions=`${o.qr?`<div class="mt-2 rounded-xl bg-slate-50 p-3"><p class="text-xs font-bold mb-2">QR para pagar al vendedor</p><img src="${o.qr}" alt="QR de pago del vendedor" class="max-h-56 max-w-full mx-auto rounded-lg border bg-white"></div>`:""}<form data-market-receipt="${o.id}" class="mt-2 space-y-2"><label class="block text-xs font-bold">Subir comprobante (imagen o PDF)</label><input name="receipt" type="file" accept="image/*,application/pdf" required class="w-full text-xs"><button class="rounded-lg bg-navy text-white px-3 py-2 text-xs font-bold">Enviar comprobante</button></form>`;if(!buyer&&o.status==="awaiting_seller")actions=`<div class="mt-2 flex flex-wrap gap-2"><button data-market-confirm="${o.id}" class="rounded-lg bg-emerald-700 text-white px-3 py-2 text-xs font-bold">Confirmar pago y entregar</button><button data-market-reject="${o.id}" class="rounded-lg bg-rose-600 text-white px-3 py-2 text-xs font-bold">Rechazar y devolver créditos</button>${o.receipt?`<a class="text-xs underline self-center" href="#" data-market-view="${o.id}">Ver comprobante</a>`:""}</div>`;return `<article class="rounded-xl border border-slate-200 p-3"><div class="flex justify-between gap-2"><b class="text-navy">${buyer?`Compra a ${marketEsc(o.sellerName)}`:`Venta a ${marketEsc(o.buyerName)}`}</b><span class="text-[10px] font-bold">${marketEsc(status)}</span></div><p class="text-xs mt-1">Créditos: ${marketMoney(o.amount)} · Pago: <b>${marketMoney(o.payable)}</b></p><p class="text-[10px] text-slate-400">${new Date(o.createdAt).toLocaleString("es-BO")}</p>${actions}</article>`}).join(""):'<p class="text-sm text-slate-400">Todavía no tienes operaciones.</p>';
  }
  function marketMsg(msg,good=false){const el=$("market-listing-message");if(el){el.textContent=msg;el.className=`text-xs mt-2 ${good?"text-emerald-700":"text-rose-600"}`;}}
  const marketForm=$("market-listing-form");
  if(marketForm){const preview=()=>{const d=Number($("market-discount").value||0);$("market-price-preview").textContent=`El comprador pagará ${Math.max(0,100-d).toFixed(1)}% del valor${d===0?" (venta a la par)":""}. Por Bs 100 de crédito recibirá el vendedor ${marketMoney(100*(1-d/100))}.`;};$("market-discount").addEventListener("input",preview);preview();marketForm.addEventListener("submit",e=>{e.preventDefault();try{const me=getCurrentUser(),amount=Math.round(Number($("market-amount").value)*100)/100,discount=Number($("market-discount").value),qrFile=$("market-seller-qr").files[0];if(!me||!["subagent","admin"].includes(me.role))throw Error("Tu cuenta no tiene permiso para publicar ofertas en el mercado.");if(!(amount>0)||!Number.isFinite(amount)||!Number.isFinite(discount)||discount<0||discount>99||Math.round(discount*2)!==discount*2)throw Error("Ingresa una cantidad válida y un descuento en pasos de 0.5%.");if(!qrFile||!qrFile.type.startsWith("image/"))throw Error("Sube la imagen QR que usarán los compradores para pagarte.");if(qrFile.size>1500000)throw Error("El QR debe pesar máximo 1.5 MB.");const users=readUsers(),seller=users.find(u=>u.id===me.id);if(!seller||Number(seller.balance)<amount)throw Error("No tienes suficientes créditos disponibles.");const reader=new FileReader();reader.onload=()=>{const users=readUsers(),seller=users.find(u=>u.id===me.id);if(!seller||Number(seller.balance)<amount){marketMsg("No tienes suficientes créditos disponibles.");return;}seller.balance=Math.round((Number(seller.balance)-amount)*100)/100;seller.ledger=seller.ledger||[];seller.ledger.unshift({type:"créditos reservados para mercado",amount:-amount,date:new Date().toISOString()});saveUsers(users);const m=marketRead();m.offers.unshift({id:`of-${Date.now()}-${Math.random().toString(36).slice(2,7)}`,sellerId:me.id,sellerName:me.username,amount,remaining:amount,discount,qr:reader.result,status:"open",createdAt:Date.now()});marketSave(m);marketForm.reset();$("market-discount").value="0";preview();marketMsg("Oferta publicada. Los créditos quedaron reservados y tu QR está disponible para los compradores.",true);updateBalance();marketRender();};reader.onerror=()=>marketMsg("No se pudo leer el QR. Intenta nuevamente.");reader.readAsDataURL(qrFile);}catch(err){marketMsg(err.message);}});}
  document.addEventListener("submit",e=>{const buy=e.target.closest("form[data-market-buy]");if(buy){e.preventDefault();try{const me=getCurrentUser(),m=marketRead(),o=m.offers.find(x=>x.id===buy.dataset.marketBuy),amount=Math.round(Number(new FormData(buy).get("amount"))*100)/100;if(!me||!["subagent","admin"].includes(me.role))throw Error("Tu cuenta no tiene permiso para comprar en el mercado.");if(o&&o.sellerId===me.id)throw Error("No puedes comprar tu propia oferta.");if(!o||o.status!=="open"||amount<=0||amount>o.remaining)throw Error("La oferta ya no está disponible para esa cantidad.");const payable=Math.round(amount*(1-o.discount/100)*100)/100;o.remaining=Math.round((o.remaining-amount)*100)/100;if(o.remaining===0)o.status="sold";m.orders.unshift({id:`op-${Date.now()}-${Math.random().toString(36).slice(2,7)}`,offerId:o.id,buyerId:me.id,buyerName:me.username,sellerId:o.sellerId,sellerName:o.sellerName,amount,payable,discount:o.discount,qr:o.qr||null,status:"awaiting_payment",createdAt:Date.now(),receipt:null});marketSave(m);marketRender();}catch(err){alert(err.message);}}const receipt=e.target.closest("form[data-market-receipt]");if(receipt){e.preventDefault();const file=new FormData(receipt).get("receipt"),m=marketRead(),o=m.orders.find(x=>x.id===receipt.dataset.marketReceipt);if(!file||!o||o.status!=="awaiting_payment")return; if(file.size>1500000){alert("El comprobante debe pesar máximo 1.5 MB.");return;}const reader=new FileReader();reader.onload=()=>{o.receipt=reader.result;o.receiptName=file.name;o.status="awaiting_seller";marketSave(m);marketRender();};reader.readAsDataURL(file);}});
  document.addEventListener("click",e=>{const confirm=e.target.closest("[data-market-confirm]"),reject=e.target.closest("[data-market-reject]");if(!confirm&&!reject)return;const id=(confirm||reject).dataset.marketConfirm||(reject&&reject.dataset.marketReject),m=marketRead(),o=m.orders.find(x=>x.id===id),me=getCurrentUser();if(!o||!me||me.id!==o.sellerId||o.status!=="awaiting_seller")return;if(confirm){const users=readUsers(),buyer=users.find(u=>u.id===o.buyerId);if(!buyer){alert("No se encontró la cuenta compradora.");return;}buyer.balance=Math.round((Number(buyer.balance||0)+o.amount)*100)/100;buyer.ledger=buyer.ledger||[];buyer.ledger.unshift({type:"compra de créditos a agente",amount:o.amount,date:new Date().toISOString()});saveUsers(users);o.status="completed";o.completedAt=Date.now();}else{o.status="rejected";const users=readUsers(),seller=users.find(u=>u.id===o.sellerId);if(seller){seller.balance=Math.round((Number(seller.balance||0)+o.amount)*100)/100;seller.ledger=seller.ledger||[];seller.ledger.unshift({type:"devolución de créditos mercado",amount:o.amount,date:new Date().toISOString()});saveUsers(users);}const offer=m.offers.find(x=>x.id===o.offerId);if(offer){offer.remaining=Math.round((offer.remaining+o.amount)*100)/100;offer.status="open";}}marketSave(m);marketRender();updateBalance();});

  document.addEventListener("click",e=>{const a=e.target.closest("[data-market-view]");if(!a)return;e.preventDefault();const me=getCurrentUser(),o=marketRead().orders.find(x=>x.id===a.dataset.marketView);if(!me||!o||!o.receipt||(o.sellerId!==me.id&&o.buyerId!==me.id))return;const w=window.open("","_blank");fetch(o.receipt).then(r=>r.blob()).then(b=>{const url=URL.createObjectURL(b);if(w)w.location.href=url;else window.open(url,"_blank");}).catch(()=>{if(w)w.close();alert("No se pudo abrir el comprobante.");});});

  window.Account = {
    getUser: getCurrentUser,
    updateBalance,
    debit: amount => changeBalance(amount, "compra de tickets"),
    credit: amount => changeBalance(amount, "premio virtual"),
    getBalance: () => getCurrentUser()?.balance ?? 0,
    notifyUser: addNotification,
    refreshNotifications: renderNotifications
  };
  window.LotoAdmin = { refresh: renderAdmin, adjustBalance: updateUserBalance, createClient: createClientByAdmin, adjustSubagentWallet };

  $("admin-setup-form").addEventListener("submit", e => {
    e.preventDefault();
    try {
      setAdminPassword($("admin-setup-password").value, $("admin-setup-confirm").value);
      e.target.reset(); refreshAdminSetup();
      const admin = readUsers().find(u => u.id === ADMIN_ID);
      localStorage.setItem(SESSION_KEY, admin.id); showApp(admin);
    } catch (err) { showMessage("admin-setup-message", err.message); }
  });
  $("ownpw-toggle").addEventListener("click", () => $("ownpw-form").classList.toggle("hidden"));
  $("ownpw-form").addEventListener("submit", e => {
    e.preventDefault();
    try {
      changeOwnPassword($("ownpw-current").value, $("ownpw-new").value, $("ownpw-confirm").value);
      e.target.reset(); e.target.classList.add("hidden");
      showMessage("ownpw-message", "Tu contraseña se actualizó correctamente. Úsala la próxima vez que ingreses.", true);
    } catch (err) { showMessage("ownpw-message", err.message); }
  });
  refreshAdminSetup();

  const savedId = localStorage.getItem(SESSION_KEY);
  if (savedId) {
    const savedUser = readUsers().find(u => u.id === savedId);
    if (savedUser && savedUser.role === "admin" && !savedUser.passwordHash) localStorage.removeItem(SESSION_KEY);
    else if (savedUser && !savedUser.disabled) showApp(savedUser);
    else localStorage.removeItem(SESSION_KEY);
  }
})();
  </script>
  <script>
/* juego.js - Juego, tickets y sorteos de créditos virtuales. */
(() => {
  "use strict";
  const STATE_KEY = "lotomax_game_v1";
  const $ = id => document.getElementById(id);
  const CONFIG = {
    2: { max: 36, prizes: [30,12,6,1,1,1,1,1,1,1] },
    5: { max: 50, prizes: [106,42,21,6,6,6,6,6,6,4] },
    10: { max: 35, prizes: [148,59,29,8,8,8,8,8,8,5] },
    100: { max: 35, prizes: [1489,596,297,89,89,89,89,89,89,59] }
  };
  const money = n => `Bs ${Number(n).toFixed(2)}`;
  const freshState = () => ({
    pools: Object.fromEntries(Object.keys(CONFIG).map(price => [price, { tickets: [], nextNumber: 1 }])),
    myTickets: [], ticketHistory: [], results: []
  });
  function load() {
    try {
      const saved = JSON.parse(localStorage.getItem(STATE_KEY));
      if (!saved || !saved.pools || !saved.results) return freshState();
      Object.keys(CONFIG).forEach(price => {
        if (!saved.pools[price]) saved.pools[price] = { tickets: [], nextNumber: 1 };
        if (!Array.isArray(saved.pools[price].tickets)) saved.pools[price].tickets = [];
      });
      if (!Array.isArray(saved.myTickets)) saved.myTickets = [];
      if (!Array.isArray(saved.ticketHistory)) saved.ticketHistory = [...saved.myTickets];
      return saved;
    } catch { return freshState(); }
  }
  let state = load();
  const save = () => localStorage.setItem(STATE_KEY, JSON.stringify(state));
  const currentUserId = () => window.Account?.getUser()?.id || null;

  const selectedQty = { 2: 1, 5: 1, 10: 1, 100: 1 };
  let buying = false;
  const expanded = {};
  const SYMBOLS = ["🍀", "💎", "⭐", "🍒", "🔔", "🪙"];

  // Percusión sintetizada con Web Audio: no requiere descargar archivos de sonido.
  let drumAudio = null;
  let drumSoundEnabled = true;
  let drumRollTimer = null;
  function prepareDrumAudio() {
    try {
      const AudioCtx = window.AudioContext || window.webkitAudioContext;
      if (!AudioCtx) return;
      if (!drumAudio) drumAudio = new AudioCtx();
      if (drumAudio.state === "suspended") drumAudio.resume();
    } catch (e) { /* El juego continúa aunque el navegador no admita audio. */ }
  }
  function drumHit(kind = "tom", strength = 1) {
    if (!drumSoundEnabled || !drumAudio || drumAudio.state !== "running") return;
    try {
      const ctx = drumAudio, now = ctx.currentTime;
      const osc = ctx.createOscillator(), gain = ctx.createGain();
      const base = kind === "bass" ? 105 : kind === "snare" ? 190 : 145;
      osc.type = kind === "snare" ? "triangle" : "sine";
      osc.frequency.setValueAtTime(base, now);
      osc.frequency.exponentialRampToValueAtTime(kind === "bass" ? 48 : 72, now + (kind === "snare" ? .11 : .22));
      gain.gain.setValueAtTime(.0001, now);
      gain.gain.exponentialRampToValueAtTime(.42 * strength, now + .012);
      gain.gain.exponentialRampToValueAtTime(.0001, now + (kind === "snare" ? .13 : .27));
      osc.connect(gain); gain.connect(ctx.destination);
      osc.start(now); osc.stop(now + .3);
      if (kind === "snare") {
        const length = Math.floor(ctx.sampleRate * .12);
        const buffer = ctx.createBuffer(1, length, ctx.sampleRate), data = buffer.getChannelData(0);
        for (let i=0;i<length;i++) data[i] = (Math.random()*2-1) * (1-i/length);
        const noise = ctx.createBufferSource(), filter = ctx.createBiquadFilter(), ng = ctx.createGain();
        noise.buffer = buffer; filter.type = "highpass"; filter.frequency.value = 900;
        ng.gain.setValueAtTime(.18 * strength, now); ng.gain.exponentialRampToValueAtTime(.0001, now+.12);
        noise.connect(filter); filter.connect(ng); ng.connect(ctx.destination); noise.start(now);
      }
    } catch (e) { /* Audio opcional. */ }
  }
  function startDrumRoll() {
    stopDrumRoll();
    if (!drumSoundEnabled) return;
    let beat = 0;
    drumRollTimer = setInterval(() => { drumHit(beat++ % 4 === 3 ? "snare" : "tom", .48 + (beat%4)*.08); }, 115);
  }
  function stopDrumRoll() {
    if (drumRollTimer) clearInterval(drumRollTimer);
    drumRollTimer = null;
  }
  // Nueva fanfarria brillante para anunciar a los ganadores (sin audio anterior).
  function playWinnerFanfare() {
    if (!drumSoundEnabled) return;
    prepareDrumAudio();
    if (!drumAudio || drumAudio.state !== "running") return;
    try {
      const ctx = drumAudio, start = ctx.currentTime + .03;
      const notes = [523.25,659.25,783.99,1046.5,783.99,1046.5,1318.51];
      notes.forEach((freq,i) => {
        const t = start + i*.16, osc = ctx.createOscillator(), gain = ctx.createGain();
        osc.type = "sawtooth"; osc.frequency.setValueAtTime(freq,t);
        gain.gain.setValueAtTime(.0001,t); gain.gain.exponentialRampToValueAtTime(i===6?.22:.12,t+.018);
        gain.gain.exponentialRampToValueAtTime(.0001,t+.42);
        osc.connect(gain); gain.connect(ctx.destination); osc.start(t); osc.stop(t+.44);
        const sub=ctx.createOscillator(), sg=ctx.createGain(); sub.type="triangle"; sub.frequency.setValueAtTime(freq/2,t);
        sg.gain.setValueAtTime(.0001,t); sg.gain.exponentialRampToValueAtTime(.075,t+.02); sg.gain.exponentialRampToValueAtTime(.0001,t+.34);
        sub.connect(sg); sg.connect(ctx.destination); sub.start(t); sub.stop(t+.36);
      });
      // Destello tipo platillo al inicio y al cerrar la fanfarria.
      [0,.92].forEach((offset)=>{
        const length=Math.floor(ctx.sampleRate*.55), buffer=ctx.createBuffer(1,length,ctx.sampleRate), data=buffer.getChannelData(0);
        for(let i=0;i<length;i++) data[i]=(Math.random()*2-1)*(1-i/length);
        const noise=ctx.createBufferSource(), filter=ctx.createBiquadFilter(), g=ctx.createGain(), t=start+offset;
        noise.buffer=buffer; filter.type="highpass"; filter.frequency.value=5200;
        g.gain.setValueAtTime(.0001,t); g.gain.exponentialRampToValueAtTime(.12,t+.025); g.gain.exponentialRampToValueAtTime(.0001,t+.52);
        noise.connect(filter); filter.connect(g); g.connect(ctx.destination); noise.start(t);
      });
    } catch(e) { /* El sorteo sigue funcionando aunque el audio no esté disponible. */ }
  }
  function render() {
    if (!$ ("lottery-list")) return;
    $("lottery-list").innerHTML = Object.entries(CONFIG).map(([price, cfg]) => {
      const pool = state.pools[price], count = pool.tickets.length;
      const percent = Math.min(100, count / cfg.max * 100);
      const prizeSum = cfg.prizes.reduce((a,b) => a+b, 0);
      const qty = selectedQty[price] || 1;
      const participants = [...new Set(pool.tickets.map(t => t.owner))];
      return `<article class="aurora-card p-4 sm:p-5" data-card="${price}">
        <div class="relative z-10 flex justify-between items-start gap-3"><div><span class="game-chip">LOTO MAX · SORTEO EN VIVO</span><h3 class="text-2xl sm:text-3xl font-black mt-2">Aurora <span class="text-teal-300">${price} Bs</span></h3><p class="text-xs text-slate-300">Cada ticket · 10 premios</p></div><div class="rounded-2xl bg-teal-300/10 border border-teal-200/20 px-3 py-2 text-center"><div class="text-2xl">✦</div><div class="text-[9px] tracking-widest text-teal-200">PREMIUM</div></div></div>
        <div class="aurora-reels my-4" aria-label="Máquina de símbolos"><span class="aurora-reel" data-reel="0">💎</span><span class="aurora-reel" data-reel="1">⭐</span><span class="aurora-reel" data-reel="2">🍀</span></div>
        <div class="flex justify-between items-end gap-2"><div><p class="text-[10px] uppercase tracking-widest text-slate-400">Pozo de premios</p><p class="text-3xl font-black text-amber-300">${money(prizeSum)}</p></div><span class="game-chip">${count >= cfg.max ? "SORTEO COMPLETO" : "CUPOS DISPONIBLES"}</span></div>
        <div class="mt-4 flex justify-between text-xs"><span class="font-bold text-slate-200">Participaciones vendidas</span><strong>${count} / ${cfg.max}</strong></div>
        <div class="aurora-progress mt-2"><span style="width:${percent}%"></span></div>
        <div class="flex justify-between text-[10px] text-slate-400 mt-1"><span>${Math.round(percent)}% ocupado</span><span>${cfg.max-count} cupos libres</span></div>
        <div class="mt-4 flex items-center justify-between gap-3"><div><p class="text-xs font-bold text-slate-200">¿Cuántos tickets?</p><p class="text-[10px] text-slate-400">Total: ${money(Number(price)*qty)}</p></div><div class="qty-control"><button type="button" data-qty-minus="${price}" aria-label="Restar">−</button><strong data-qty-value="${price}" class="min-w-4 text-center">${qty}</strong><button type="button" data-qty-plus="${price}" aria-label="Sumar">+</button></div></div>
        <button data-buy="${price}" class="aurora-btn mt-4 w-full rounded-xl py-3.5 font-black">✦ JUGAR AHORA · ${money(Number(price)*qty)}</button>
        <button type="button" data-details="${price}" class="mt-3 w-full text-xs font-bold text-teal-200 py-1">${expanded[price] ? "Ocultar detalles ▲" : "Ver premios y participantes ⌄"}</button>
        ${expanded[price] ? `<div class="game-detail"><p class="text-xs font-black tracking-widest text-teal-200 mb-2">TABLA DE PREMIOS</p><div class="grid grid-cols-2 gap-2">${cfg.prizes.map((v,i)=>`<div class="flex justify-between rounded-lg bg-white/5 px-2 py-1.5 text-xs"><span>${i+1}° lugar</span><strong class="text-amber-300">${money(v)}</strong></div>`).join("")}</div><p class="text-xs font-black tracking-widest text-teal-200 mt-4 mb-2">PARTICIPANTES (${participants.length})</p>${participants.length ? `<div class="flex flex-wrap gap-2">${participants.map(n=>`<span class="game-chip">${escapeHtml(n)}</span>`).join("")}</div>` : `<p class="text-xs text-slate-400">Todavía no hay participantes en este sorteo.</p>`}</div>` : ""}
      </article>`;
    }).join("");
    $("lottery-list").querySelectorAll("[data-buy]").forEach(btn => btn.addEventListener("click", () => buy(Number(btn.dataset.buy))));
    $("lottery-list").querySelectorAll("[data-qty-minus]").forEach(btn => btn.addEventListener("click", () => { const p=btn.dataset.qtyMinus; selectedQty[p]=Math.max(1,(selectedQty[p]||1)-1); render(); }));
    $("lottery-list").querySelectorAll("[data-qty-plus]").forEach(btn => btn.addEventListener("click", () => { const p=btn.dataset.qtyPlus; selectedQty[p]=Math.min(10,(selectedQty[p]||1)+1); render(); }));
    $("lottery-list").querySelectorAll("[data-details]").forEach(btn => btn.addEventListener("click", () => { const p=btn.dataset.details; expanded[p]=!expanded[p]; render(); }));
    renderMyTickets(); renderResults(); renderMyHistory();
  }
  function renderMyHistory() {
    const userId=currentUserId(); const mine=(state.ticketHistory||[]).filter(t=>t.userId===userId).sort((a,b)=>new Date(b.purchasedAt)-new Date(a.purchasedAt));
    const wins=state.results.flatMap((r,ri)=>{const older=state.results.slice(ri+1).find(x=>Number(x.price)===Number(r.price));return (r.winners||[]).map(w=>({...w,price:r.price,date:r.date,since:older?older.date:null}));}).filter(w=>w.userId===userId);
    const box=$("my-history"); if(!box) return;
    if(!mine.length && !wins.length){box.innerHTML='<p class="text-sm text-slate-400">Todavía no tienes participaciones.</p>';return;}
    const rows=mine.map(t=>{const win=wins.find(w=>w.ticketId?w.ticketId===t.id:(w.ticketNumber===t.number && Number(w.price)===Number(t.price) && new Date(t.purchasedAt)<=new Date(w.date) && (!w.since || new Date(t.purchasedAt)>new Date(w.since))));return `<div class="flex flex-wrap items-center justify-between gap-2 rounded-xl border border-slate-100 p-3"><div><strong class="text-sm text-navy">Ticket #${t.number} · ${money(t.price)}</strong><p class="text-[11px] text-slate-500">${new Date(t.purchasedAt).toLocaleString("es-BO")}</p></div><span class="rounded-full px-3 py-1 text-xs font-bold ${win?'bg-emerald-100 text-emerald-700':'bg-slate-100 text-slate-600'}">${win?`Ganaste ${money(win.prize)}`:'Participación registrada'}</span></div>`;}).join("");
    box.innerHTML=rows;
  }
  function buy(price) {
    if (buying) return;
    prepareDrumAudio();
    const user = window.Account?.getUser();
    if (!user || user.role !== "user") return alert("Inicia sesión con una cuenta de jugador.");
    const cfg = CONFIG[price], pool = state.pools[price], qty = selectedQty[price] || 1;
    if (pool.tickets.length + qty > cfg.max) return alert(`Solo quedan ${cfg.max-pool.tickets.length} cupos en este sorteo.`);
    const total = price * qty;
    if (total > Number(user.balance || 0)) return alert("No tienes saldo suficiente para esa cantidad de tickets.");
    buying = true;
    const card = document.querySelector(`[data-card="${price}"]`);
    const btn = card?.querySelector(`[data-buy="${price}"]`);
    if (btn) { btn.disabled = true; btn.textContent = "✦ PREPARANDO TU JUGADA..."; card.classList.add("spinning"); }
    const reels = card ? [...card.querySelectorAll("[data-reel]")] : [];
    let ticks = 0;
    const spin = setInterval(() => {
      reels.forEach(reel => reel.textContent = SYMBOLS[Math.floor(Math.random()*SYMBOLS.length)]);
      ticks++;
      if (ticks >= 9) {
        clearInterval(spin); buying = false;
        try {
          const pool = state.pools[price];
          if (pool.tickets.length + qty > cfg.max) throw new Error(`Solo quedan ${cfg.max-pool.tickets.length} cupos en este sorteo.`);
          window.Account.debit(total);
          for (let i=0; i<qty; i++) {
            const ticket = { id:`${price}-${Date.now()}-${Math.random().toString(36).slice(2,7)}`, number:pool.nextNumber++, price, userId:user.id, sellerId:user.createdBy||null, owner:user.username || user.name, purchasedAt:new Date().toISOString() };
            pool.tickets.push(ticket); state.myTickets.push(ticket); state.ticketHistory.push(ticket);
          }
          save(); selectedQty[price]=1; render(); window.Account.updateBalance();
          if (pool.tickets.length === cfg.max) draw(price);
          else alert(`¡Listo! Compraste ${qty} ticket${qty>1?"s":""} del sorteo Aurora de ${money(price)}.`);
        } catch(err) {
          if (card) card.classList.remove("spinning");
          if (btn) { btn.disabled=false; btn.textContent=`✦ JUGAR AHORA · ${money(total)}`; }
          alert(err.message);
        }
      }
    }, 85);
  }
  function draw(price) {
    const cfg = CONFIG[price], pool = state.pools[price];
    if (pool.tickets.length !== cfg.max) return;
    const shuffled = [...pool.tickets];
    for (let i = shuffled.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
    }
    const winners = shuffled.slice(0, 10).map((ticket, i) => ({
      place: i + 1, ticketId: ticket.id, ticketNumber: ticket.number, price: Number(price), name: ticket.owner,
      userId: ticket.userId, prize: cfg.prizes[i]
    }));
    const users = JSON.parse(localStorage.getItem("lotomax_users_v1") || "[]");
    winners.forEach(w => {
      const user = users.find(u => u.id === w.userId);
      if (user) {
        user.balance = Math.round((Number(user.balance) + w.prize) * 100) / 100;
        user.ledger = user.ledger || [];
        user.ledger.unshift({ type: "premio virtual", amount: w.prize, date: new Date().toISOString() });
      }
    });
    localStorage.setItem("lotomax_users_v1", JSON.stringify(users));
    winners.forEach(w => { if (w.userId) window.Account?.notifyUser?.(w.userId, "winner", "¡Felicidades, ganaste!", `Obtuviste el ${w.place}° lugar en el sorteo de ${money(price)} y recibiste ${money(w.prize)}.`, `winner-${Date.now()}-${price}-${w.userId}`); });
    state.results.unshift({ price, date: new Date().toISOString(), winners });
    state.pools[price] = { tickets: [], nextNumber: 1 };
    state.myTickets = state.myTickets.filter(t => t.price !== price);
    save(); render();
    if (window.Account?.getUser()?.role === "user") window.Account.updateBalance();
    if (window.LotoAdmin) window.LotoAdmin.refresh();
    showDrawAnimation(price, winners);
  }
  function showDrawAnimation(price, winners) {
    const overlay = $("draw-overlay"), countdown = $("draw-countdown"), status = $("draw-status");
    const podium = $("draw-podium"), rest = $("draw-rest"), results = $("draw-winners");
    if (!overlay || !countdown || !podium || !rest || !results) return;
    $("draw-subtitle").textContent = `Sorteo Aurora de ${money(price)} · ${new Date().toLocaleString("es-BO")}`;
    results.classList.add("hidden"); podium.innerHTML = ""; rest.innerHTML = "";
    countdown.classList.remove("hidden"); countdown.textContent = "3"; status.textContent = "Preparando los resultados...";
    overlay.classList.add("open"); document.body.style.overflow = "hidden";
    const soundToggle = $("draw-sound-toggle");
    if (soundToggle) {
      soundToggle.textContent = drumSoundEnabled ? "🔊 Sonido activado" : "🔇 Sonido apagado";
      soundToggle.setAttribute("aria-pressed", String(drumSoundEnabled));
      soundToggle.onclick = () => {
        drumSoundEnabled = !drumSoundEnabled;
        soundToggle.textContent = drumSoundEnabled ? "🔊 Sonido activado" : "🔇 Sonido apagado";
        soundToggle.setAttribute("aria-pressed", String(drumSoundEnabled));
        if (!drumSoundEnabled) { stopDrumRoll(); }
        else { prepareDrumAudio(); drumHit("bass", .8); }
      };
    }
    const close = () => { stopDrumRoll(); overlay.classList.remove("open"); document.body.style.overflow = ""; };
    $("draw-close").onclick = close;
    overlay.onclick = e => { if (e.target === overlay) close(); };
    let n = 3;
    if (drumSoundEnabled) { prepareDrumAudio(); startDrumRoll(); }
    drumHit("bass", .9);
    const timer = setInterval(() => {
      n--;
      if (n > 0) { drumHit("tom", .8); countdown.textContent = String(n); countdown.style.animation = "none"; void countdown.offsetWidth; countdown.style.animation = ""; }
      else {
        clearInterval(timer); stopDrumRoll(); drumHit("snare", 1.15); countdown.classList.add("hidden"); status.textContent = "¡Estos son los ganadores!";
        results.classList.remove("hidden");
        playWinnerFanfare();
        const top = [winners[1], winners[0], winners[2]];
        const styles = ["second", "first", "third"], medals = ["🥈", "🏆", "🥉"];
        top.forEach((w, i) => {
          if (!w) return;
          const card = document.createElement("div"); card.className = `podium-card ${styles[i]} draw-winner`; card.style.animationDelay = `${i*180}ms`;
          card.innerHTML = `<div class="podium-medal">${medals[i]}</div><div class="draw-rank">${w.place}° LUGAR</div><div class="font-black text-sm sm:text-base mt-2 break-words">${escapeHtml(w.name)}</div><div class="text-[10px] text-blue-200 mt-1">Ticket #${w.ticketNumber}</div><div class="draw-prize mt-2">${money(w.prize)}</div>`;
          podium.appendChild(card);
        });
        winners.slice(3).forEach((w, i) => {
          const card = document.createElement("div"); card.className = "draw-minor"; card.style.animationDelay = `${650+i*120}ms`;
          card.innerHTML = `<div class="text-[10px] text-blue-200 font-bold">${w.place}° LUGAR · #${w.ticketNumber}</div><div class="text-xs font-bold mt-1 break-words">${escapeHtml(w.name)}</div><div class="text-sm font-black text-teal-300 mt-1">${money(w.prize)}</div>`;
          rest.appendChild(card);
        });
      }
    }, 850);
  }

  function renderMyTickets() {
    const mine = state.myTickets.filter(t => t.userId === currentUserId());
    $("my-ticket-count").textContent = `${mine.length} tickets`;
    $("my-tickets").innerHTML = mine.length ? mine.map(t =>
      `<div class="rounded-xl border border-yellow-200 bg-yellow-50 px-3 py-2 flex items-center gap-2"><span class="ticket-ball w-8 h-8 rounded-full grid place-items-center text-xs font-black">${String(t.number).padStart(2,"0")}</span><span><strong class="block text-xs text-navy">${money(t.price)}</strong><span class="text-[10px] text-slate-500">Ticket #${t.number}</span></span></div>`
    ).join("") : '<p class="text-sm text-slate-400">Todavía no tienes tickets.</p>';
  }
  function renderResults() {
    $("results-list").innerHTML = state.results.length ? state.results.slice(0,4).map(r =>
      `<div class="border border-slate-100 rounded-xl p-3"><div class="flex justify-between items-center mb-2"><strong class="text-navy">Sorteo ${money(r.price)}</strong><span class="text-[10px] text-slate-400">${new Date(r.date).toLocaleString("es-BO")}</span></div><div class="grid grid-cols-2 sm:grid-cols-5 gap-2">${r.winners.map(w=>`<div class="${w.place===1?'bg-amber-100 border-2 border-amber-300':w.place===2?'bg-slate-100 border border-slate-300':w.place===3?'bg-orange-50 border border-orange-200':'bg-slate-50'} rounded-xl p-2 ${w.place<=3?'shadow-sm':''}"><div class="text-[10px] ${w.place===1?'text-amber-800':'text-slate-500'}">${w.place===1?'🏆 ':w.place===2?'🥈 ':w.place===3?'🥉 ':''}${w.place}° lugar · #${w.ticketNumber}</div><div class="text-xs font-bold truncate">${escapeHtml(w.name)}</div><div class="text-xs font-black ${w.place<=3?'text-amber-700':'text-emerald-700'}">${money(w.prize)}</div></div>`).join("")}</div></div>`
    ).join("") : '<p class="text-sm text-slate-400">Aún no hay sorteos realizados.</p>';
  }
  function getAdminData() {
    const pools = Object.entries(CONFIG).map(([price,cfg]) => ({ price:Number(price), count:state.pools[price].tickets.length, max:cfg.max }));
    const tickets = Object.values(state.pools).flatMap(p => p.tickets);
    return { pools, tickets, ticketCount:tickets.length, results:state.results, history:state.ticketHistory||[] };
  }
  function escapeHtml(value) {
    return String(value).replace(/[&<>"']/g, c => ({ "&":"&amp;", "<":"&lt;", ">":"&gt;", '"':"&quot;", "'":"&#39;" }[c]));
  }
  function notifyUpcomingDraws() {
    const user = window.Account?.getUser?.(); if (!user || user.role !== "user") return;
    const today = new Date().toISOString().slice(0,10);
    Object.entries(state.pools).forEach(([price,pool]) => {
      if (pool.tickets.length > 0) window.Account?.notifyUser?.(user.id, "upcoming", "Sorteo Aurora en curso", `El sorteo de ${money(price)} está en preparación: ${pool.tickets.length} ticket(s) vendidos de ${CONFIG[price].max}. Mantente atento al resultado.`, `upcoming-${today}-${price}`);
    });
  }
  window.LotoGame = { refresh:render, getAdminData };
  window.addEventListener("lotomax:login", () => { render(); notifyUpcomingDraws(); });
  if (!$("app-view").classList.contains("hidden-view")) render();
  if (!$("admin-view").classList.contains("hidden-view")) window.LotoAdmin?.refresh();
})();
  </script>
</body>
</html>
