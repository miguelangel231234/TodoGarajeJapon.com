<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Todo Japón Garaje</title>
<link href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@400;500;600;700&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet"/>
<script src="https://cdn.tailwindcss.com"></script>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css"/>
<style>
*{box-sizing:border-box;}
body{background:#0A0A0A;color:#F0F0F0;font-family:'Inter',sans-serif;margin:0;}
::selection{background:#E60012;color:#fff;}
.font-display{font-family:'Rajdhani',sans-serif;}
::-webkit-scrollbar{width:5px;}
::-webkit-scrollbar-track{background:#0A0A0A;}
::-webkit-scrollbar-thumb{background:#2A2A2A;border-radius:2px;}
::-webkit-scrollbar-thumb:hover{background:#E60012;}

.btn-red{display:inline-flex;align-items:center;justify-content:center;gap:.4rem;background:#E60012;color:#fff;font-family:'Rajdhani',sans-serif;font-weight:700;letter-spacing:.08em;font-size:.95rem;padding:.65rem 1.75rem;border:none;cursor:pointer;clip-path:polygon(0 0,calc(100% - 10px) 0,100% 100%,10px 100%);transition:background .2s,transform .15s,box-shadow .2s;}
.btn-red:hover{background:#FF1A2A;transform:translateY(-1px);box-shadow:0 8px 24px rgba(230,0,18,.3);}
.btn-outline-red{display:inline-flex;align-items:center;justify-content:center;gap:.4rem;background:transparent;color:#F0F0F0;font-family:'Rajdhani',sans-serif;font-weight:700;letter-spacing:.08em;font-size:.95rem;padding:.63rem 1.75rem;border:1px solid #555;cursor:pointer;clip-path:polygon(0 0,calc(100% - 10px) 0,100% 100%,10px 100%);transition:border-color .2s,color .2s,transform .15s;}
.btn-outline-red:hover{border-color:#E60012;color:#E60012;transform:translateY(-1px);}
.btn-ghost{background:none;border:none;cursor:pointer;color:#888;font-family:'Rajdhani',sans-serif;font-weight:600;letter-spacing:.1em;font-size:.85rem;text-transform:uppercase;transition:color .2s;padding:.4rem .5rem;}
.btn-ghost:hover{color:#F0F0F0;}
.btn-google{display:flex;align-items:center;justify-content:center;gap:.65rem;width:100%;background:#fff;color:#1a1a1a;font-family:'Inter',sans-serif;font-weight:600;font-size:.95rem;padding:.75rem 1.5rem;border:none;cursor:pointer;border-radius:6px;transition:box-shadow .2s,transform .15s;box-shadow:0 2px 8px rgba(0,0,0,.4);}
.btn-google:hover{box-shadow:0 4px 16px rgba(0,0,0,.6);transform:translateY(-1px);}

.field{width:100%;background:#1A1A1A;border:1px solid #2A2A2A;color:#F0F0F0;padding:.7rem 1rem;font-family:'Inter',sans-serif;font-size:.9rem;outline:none;transition:border-color .2s;border-radius:4px;}
.field:focus{border-color:#E60012;}
.field::placeholder{color:#444;}
.field-label{display:block;font-size:.72rem;font-weight:700;letter-spacing:.12em;text-transform:uppercase;color:#666;margin-bottom:.35rem;font-family:'Rajdhani',sans-serif;}
.field-error{font-size:.75rem;color:#f87171;margin-top:.25rem;display:block;}

.red-tag{display:inline-block;background:#E60012;color:#fff;font-family:'Rajdhani',sans-serif;font-weight:700;font-size:.68rem;letter-spacing:.15em;text-transform:uppercase;padding:.15rem .55rem;clip-path:polygon(0 0,calc(100% - 5px) 0,100% 100%,5px 100%);}
.section-eyebrow{display:inline-block;background:#E60012;color:#fff;font-family:'Rajdhani',sans-serif;font-weight:700;font-size:.7rem;letter-spacing:.2em;text-transform:uppercase;padding:.15rem .65rem;clip-path:polygon(0 0,calc(100% - 6px) 0,100% 100%,6px 100%);margin-bottom:1rem;}

.nav-link{position:relative;color:#666;font-family:'Rajdhani',sans-serif;font-weight:600;font-size:.85rem;letter-spacing:.12em;text-transform:uppercase;background:none;border:none;cursor:pointer;transition:color .2s;padding:.25rem 0;}
.nav-link::after{content:'';position:absolute;bottom:-2px;left:0;right:0;height:1.5px;background:#E60012;transform:scaleX(0);transition:transform .25s ease;}
.nav-link:hover,.nav-link.nav-active{color:#F0F0F0;}
.nav-link.nav-active::after{transform:scaleX(1);}

.auth-tab-active{color:#F0F0F0!important;}
.auth-tab-active::after{content:'';position:absolute;bottom:0;left:0;right:0;height:2px;background:#E60012;}
.admin-tab-active{background:#E60012!important;color:#fff!important;border-color:#E60012!important;}

.stat-card{background:#141414;border:1px solid #2A2A2A;border-radius:4px;padding:1.25rem 1.5rem;transition:border-color .2s;}
.stat-card:hover{border-color:#E60012;}
.admin-card{background:#0E0E0E;border:1px solid #2A2A2A;border-radius:4px;padding:1.5rem;}

.view{display:none;}
.view.active{display:block;animation:fadeIn .35s ease;}
@keyframes fadeIn{from{opacity:0;transform:translateY(8px);}to{opacity:1;transform:translateY(0);}}

.hero-bg{background:linear-gradient(to bottom right,rgba(10,10,10,.97),rgba(18,8,8,.94)),url('https://images.unsplash.com/photo-1544636331-e26879cd4d9b?w=1800&q=80') center/cover no-repeat;}

#toast-box{position:fixed;top:5rem;right:1rem;z-index:9999;display:flex;flex-direction:column;gap:.5rem;}
.toast{display:flex;align-items:center;gap:.6rem;padding:.75rem 1rem;border-radius:4px;background:#141414;border-left:2px solid;font-size:.85rem;box-shadow:0 8px 24px rgba(0,0,0,.5);max-width:20rem;animation:slideIn .3s ease;}
@keyframes slideIn{from{transform:translateX(110%);opacity:0;}to{transform:translateX(0);opacity:1;}}

.cal-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:4px;}
.cal-day{aspect-ratio:1;display:flex;align-items:center;justify-content:center;border-radius:4px;font-size:.8rem;cursor:pointer;transition:background .15s;position:relative;}
.cal-day.empty{cursor:default;}
.cal-day.today{border:1px solid #E60012;color:#E60012;font-weight:700;}
.cal-day.has-appt{background:rgba(230,0,18,.18);}
.cal-day:not(.empty):not(.today):hover{background:#2A2A2A;}
.cal-day .dot{position:absolute;bottom:3px;left:50%;transform:translateX(-50%);width:5px;height:5px;border-radius:50%;background:#E60012;}

.modal-bg{position:fixed;inset:0;background:rgba(0,0,0,.88);backdrop-filter:blur(4px);z-index:1000;display:none;align-items:center;justify-content:center;padding:1rem;}
.modal-bg.open{display:flex;}
</style>
</head>
<body class="min-h-screen">

<div id="toast-box"></div>

<!-- ═══════ NAVBAR ═══════ -->
<nav class="fixed top-0 inset-x-0 z-50 border-b border-[#1A1A1A]" style="background:rgba(10,10,10,.96);backdrop-filter:blur(16px);">
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="flex items-center justify-between h-16">
      <button onclick="nav('home')" class="flex items-center gap-2">
        <div class="w-7 h-7 bg-[#E60012] flex items-center justify-center" style="clip-path:polygon(0 0,calc(100% - 7px) 0,100% 100%,7px 100%)">
          <i class="fa-solid fa-car-side text-white" style="font-size:11px;"></i>
        </div>
        <span class="font-display font-bold text-xl tracking-wide">TODO&nbsp;<span class="text-[#E60012]">JAPÓN</span></span>
        <span class="font-display text-[10px] text-[#444] tracking-[.25em] font-semibold hidden sm:block">GARAJE</span>
      </button>
      <div class="hidden md:flex items-center gap-7">
        <button class="nav-link nav-active" data-nav="home" onclick="nav('home')">Inicio</button>
        <button class="nav-link" data-nav="appointments" onclick="nav('appointments')">Citas</button>
        <button class="nav-link admin-only hidden" data-nav="admin" onclick="nav('admin')" style="color:#a5b4fc;"><i class="fa-solid fa-shield-halved mr-1"></i>Admin</button>
      </div>
      <div class="hidden md:flex items-center gap-3">
        <div id="nav-auth" class="flex items-center gap-3">
          <button onclick="nav('auth')" class="btn-ghost">Iniciar sesión</button>
          <button onclick="nav('auth')" class="btn-red text-sm px-5 py-2">Registrarse</button>
        </div>
        <div id="nav-user" class="hidden items-center gap-3">
          <span id="nav-username" class="text-sm text-[#888] font-display font-semibold tracking-wide"></span>
          <button onclick="logout()" class="btn-ghost text-xs"><i class="fa-solid fa-right-from-bracket"></i></button>
        </div>
      </div>
      <button onclick="document.getElementById('mob-nav').classList.toggle('hidden')" class="md:hidden p-2 text-[#888]"><i class="fa-solid fa-bars text-lg"></i></button>
    </div>
  </div>
  <div id="mob-nav" class="hidden md:hidden border-t border-[#1A1A1A] flex flex-col py-2">
    <button onclick="nav('home');document.getElementById('mob-nav').classList.add('hidden')" class="text-left px-5 py-3 text-sm text-[#888] font-display font-semibold tracking-widest uppercase">Inicio</button>
    <button onclick="nav('appointments');document.getElementById('mob-nav').classList.add('hidden')" class="text-left px-5 py-3 text-sm text-[#888] font-display font-semibold tracking-widest uppercase">Citas</button>
    <button onclick="nav('admin');document.getElementById('mob-nav').classList.add('hidden')" class="admin-only hidden text-left px-5 py-3 text-sm font-display font-bold tracking-widest uppercase" style="color:#a5b4fc;">Admin</button>
    <button onclick="nav('auth');document.getElementById('mob-nav').classList.add('hidden')" class="text-left px-5 py-3 text-sm text-[#E60012] font-display font-bold tracking-widest uppercase"><i class="fa-solid fa-user mr-1"></i>Mi cuenta</button>
  </div>
</nav>

<main class="pt-16">

<!-- ═══════ VIEW: HOME ═══════ -->
<div id="view-home" class="view active">
  <section class="hero-bg relative overflow-hidden" style="min-height:90vh;display:flex;align-items:center;">
    <div class="absolute top-0 left-0 w-1 h-full bg-gradient-to-b from-transparent via-[#E60012] to-transparent opacity-60"></div>
    <div class="relative z-10 max-w-5xl mx-auto px-6 py-20 text-center w-full">
      <span class="section-eyebrow">Taller Especializado JDM · Caracas</span>
      <h1 class="font-display font-bold mt-2 mb-5" style="font-size:clamp(2.6rem,7vw,5.5rem);line-height:1.05;letter-spacing:.02em;">PASIÓN JAPONESA,<br/><span class="text-[#E60012]">PRECISIÓN MECÁNICA</span></h1>
      <p class="text-[#999] max-w-xl mx-auto mb-10 leading-relaxed" style="font-size:clamp(.95rem,2vw,1.15rem);">Llevamos tu auto al siguiente nivel. Especialistas en vehículos japoneses con tuning, mecánica de alta fidelidad y restauración de carrocería.</p>
      <div class="flex flex-wrap gap-4 justify-center">
        <button onclick="nav('appointments')" class="btn-red text-base px-8 py-3"><i class="fa-solid fa-calendar-check mr-2"></i>Agendar Cita</button>
        <button onclick="nav('auth')" class="btn-outline-red text-base px-8 py-3"><i class="fa-solid fa-user mr-2"></i>Mi Cuenta</button>
      </div>
      <div class="flex flex-wrap justify-center gap-12 mt-16">
        <div><div class="font-display font-bold text-4xl text-[#E60012]">200+</div><div class="text-[#555] text-xs tracking-widest uppercase font-semibold mt-1">Vehículos atendidos</div></div>
        <div class="w-px bg-[#2A2A2A]"></div>
        <div><div class="font-display font-bold text-4xl text-[#E60012]">100%</div><div class="text-[#555] text-xs tracking-widest uppercase font-semibold mt-1">Garantía escrita</div></div>
        <div class="w-px bg-[#2A2A2A]"></div>
        <div><div class="font-display font-bold text-4xl text-[#E60012]">JDM</div><div class="text-[#555] text-xs tracking-widest uppercase font-semibold mt-1">Estándar japonés</div></div>
      </div>
    </div>
    <div class="absolute bottom-0 inset-x-0 h-32 bg-gradient-to-t from-[#0A0A0A] to-transparent"></div>
  </section>
</div>

<!-- ═══════ VIEW: AUTH (Registro / Login cliente + Admin Google) ═══════ -->
<div id="view-auth" class="view min-h-screen flex items-center justify-center px-6 py-20">
  <div class="w-full max-w-md">
    <div class="text-center mb-8">
      <div class="w-12 h-12 bg-[rgba(230,0,18,.12)] border border-[rgba(230,0,18,.3)] rounded mx-auto flex items-center justify-center mb-4"><i class="fa-solid fa-user text-[#E60012] text-lg"></i></div>
      <h2 class="font-display font-bold text-3xl">MI CUENTA</h2>
      <p class="text-[#555] text-sm mt-1">Clientes del taller</p>
    </div>

    <div class="flex border border-[#2A2A2A] rounded-sm overflow-hidden mb-6">
      <button id="tab-login" onclick="authTab('login')" class="auth-tab-active relative flex-1 py-2.5 text-sm font-display font-bold tracking-widest uppercase text-[#666] border-r border-[#2A2A2A] transition-all">Iniciar Sesión</button>
      <button id="tab-register" onclick="authTab('register')" class="relative flex-1 py-2.5 text-sm font-display font-bold tracking-widest uppercase text-[#666] transition-all">Registrarse</button>
    </div>

    <!-- LOGIN -->
    <div id="panel-login" class="bg-[#141414] border border-[#2A2A2A] rounded-sm p-7">
      <div class="space-y-4">
        <div><label class="field-label">Correo electrónico</label><input class="field" id="login-email" type="email" placeholder="tu@correo.com"/><span id="login-email-err" class="field-error hidden"></span></div>
        <div><label class="field-label">Contraseña</label><input class="field" id="login-pass" type="password" placeholder="••••••••" onkeydown="if(event.key==='Enter')doLogin()"/><span id="login-pass-err" class="field-error hidden"></span></div>
        <button onclick="doLogin()" class="btn-red w-full py-3 mt-1">Iniciar Sesión</button>
      </div>
      <div class="flex items-center gap-3 my-5"><div class="flex-1 h-px bg-[#2A2A2A]"></div><span class="text-xs text-[#444] font-display tracking-widest uppercase">acceso staff</span><div class="flex-1 h-px bg-[#2A2A2A]"></div></div>
      <button onclick="doGoogleAdmin()" class="btn-google">
        <svg class="w-5 h-5" viewBox="0 0 24 24"><path fill="#4285F4" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"/><path fill="#34A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"/><path fill="#FBBC05" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l3.66-2.84z"/><path fill="#EA4335" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"/></svg>
        <span>Acceso Administrador con Google</span>
      </button>
      <p class="text-center text-xs text-[#444] mt-3">Solo cuentas autorizadas acceden al panel admin</p>
    </div>

    <!-- REGISTER -->
    <div id="panel-register" class="hidden bg-[#141414] border border-[#2A2A2A] rounded-sm p-7">
      <div class="space-y-4">
        <div><label class="field-label">Nombre completo</label><input class="field" id="reg-name" type="text" placeholder="Juan Rodríguez"/><span id="reg-name-err" class="field-error hidden"></span></div>
        <div><label class="field-label">Correo electrónico</label><input class="field" id="reg-email" type="email" placeholder="tu@correo.com"/><span id="reg-email-err" class="field-error hidden"></span></div>
        <div><label class="field-label">Contraseña (mín. 8 caracteres)</label><input class="field" id="reg-pass" type="password" placeholder="••••••••"/><span id="reg-pass-err" class="field-error hidden"></span></div>
        <button onclick="doRegister()" class="btn-red w-full py-3 mt-1">Crear Cuenta</button>
      </div>
    </div>

    <div class="mt-5 text-center text-xs text-[#444] bg-[#111] border border-[#1A1A1A] rounded p-3 font-display tracking-wide">
      <i class="fa-solid fa-circle-info mr-1 text-[#3730a3]"></i> Para probar el panel admin usa el botón de Google y elige el correo autorizado <span class="text-[#666]">admin@todojapon.com</span>
    </div>
  </div>
</div>

<!-- ═══════ VIEW: APPOINTMENTS ═══════ -->
<div id="view-appointments" class="view min-h-screen">
  <div class="max-w-2xl mx-auto px-6 py-16">
    <div class="text-center mb-12">
      <span class="section-eyebrow">Reserva Online</span>
      <h2 class="font-display font-bold text-4xl md:text-5xl mt-2">AGENDAR CITA</h2>
      <p class="text-[#555] mt-2 text-sm">Tus citas quedan registradas en el panel del taller</p>
    </div>
    <div class="mb-7">
      <label class="field-label mb-3">Tipo de Servicio</label>
      <div class="flex gap-0">
        <button id="srv-mecanica" onclick="selectSrv('mecanica')" class="flex-1 py-3 px-4 border border-[#2A2A2A] font-display font-bold tracking-widest text-sm uppercase transition-all" style="background:#E60012;border-color:#E60012;color:#fff;border-radius:4px 0 0 4px;"><i class="fa-solid fa-wrench mr-2"></i>Mecánica</button>
        <button id="srv-latoneria" onclick="selectSrv('latoneria')" class="flex-1 py-3 px-4 border border-[#2A2A2A] font-display font-bold tracking-widest text-sm uppercase transition-all" style="background:#1A1A1A;color:#888;border-radius:0 4px 4px 0;"><i class="fa-solid fa-spray-can-sparkles mr-2"></i>Latonería</button>
      </div>
    </div>
    <div class="bg-[#141414] border border-[#2A2A2A] rounded-sm p-7">
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
        <div><label class="field-label">Nombre completo</label><input class="field" id="a-nombre" type="text" placeholder="Juan Rodríguez"/></div>
        <div><label class="field-label">Correo electrónico</label><input class="field" id="a-email" type="email" placeholder="juan@correo.com"/></div>
        <div><label class="field-label">Teléfono</label><input class="field" id="a-tel" type="tel" placeholder="+58 412-000-0000"/></div>
        <div><label class="field-label">Placa</label><input class="field" id="a-placa" type="text" placeholder="ABC-123"/></div>
        <div><label class="field-label">Modelo y Año</label><input class="field" id="a-modelo" type="text" placeholder="Honda Civic 2018"/></div>
        <div><label class="field-label">Fecha</label><input class="field" id="a-fecha" type="date"/></div>
        <div>
          <label class="field-label">Hora</label>
          <select class="field" id="a-hora"><option value="">Selecciona</option><option>08:00 AM</option><option>09:00 AM</option><option>10:00 AM</option><option>11:00 AM</option><option>01:00 PM</option><option>02:00 PM</option><option>03:00 PM</option><option>04:00 PM</option></select>
        </div>
        <div></div>
        <div class="sm:col-span-2"><label class="field-label">Motivo (opcional)</label><textarea class="field" id="a-motivo" rows="3" placeholder="Describe el problema o servicio..."></textarea></div>
      </div>
      <button onclick="doBook()" class="btn-red w-full py-3.5 text-base mt-5"><i class="fa-solid fa-calendar-check mr-2"></i>Confirmar Reserva</button>
      <div id="book-ok" class="hidden mt-5 flex items-center gap-3 bg-[#0d2518] border border-green-500 rounded p-4 text-green-400 font-display font-semibold"></div>
    </div>
  </div>
</div>

<!-- ═══════ VIEW: ADMIN ═══════ -->
<div id="view-admin" class="view min-h-screen">
  <div class="max-w-7xl mx-auto px-6 py-12">
    <div class="flex flex-wrap items-center justify-between gap-4 mb-10">
      <div>
        <span class="inline-flex items-center gap-1.5 bg-[#1e1b4b] border border-[#3730a3] text-[#a5b4fc] text-xs font-bold tracking-widest uppercase px-3 py-1 rounded font-display mb-1"><i class="fa-solid fa-shield-halved"></i> Admin</span>
        <h2 class="font-display font-bold text-3xl">PANEL DE CONTROL</h2>
        <p class="text-[#444] text-sm mt-0.5">Conectado como <span id="admin-email" class="text-[#888]"></span></p>
      </div>
      <button onclick="logout()" class="btn-outline-red text-sm px-5 py-2"><i class="fa-solid fa-right-from-bracket mr-1.5"></i>Cerrar Sesión</button>
    </div>

    <div class="grid grid-cols-2 lg:grid-cols-4 gap-4 mb-8">
      <div class="stat-card"><div class="text-[#555] text-xs font-display font-bold tracking-widest uppercase mb-1">Total Citas</div><div class="font-display font-bold text-3xl text-[#E60012]" id="st-total">0</div></div>
      <div class="stat-card"><div class="text-[#555] text-xs font-display font-bold tracking-widest uppercase mb-1">Pendientes</div><div class="font-display font-bold text-3xl text-yellow-400" id="st-pend">0</div></div>
      <div class="stat-card"><div class="text-[#555] text-xs font-display font-bold tracking-widest uppercase mb-1">Confirmadas</div><div class="font-display font-bold text-3xl text-green-400" id="st-conf">0</div></div>
      <div class="stat-card"><div class="text-[#555] text-xs font-display font-bold tracking-widest uppercase mb-1">Clientes</div><div class="font-display font-bold text-3xl text-[#F0F0F0]" id="st-users">0</div></div>
    </div>

    <div class="flex border border-[#2A2A2A] rounded-sm overflow-hidden mb-6 w-fit">
      <button id="atab-citas" onclick="adminTab('citas')" class="admin-tab-active px-6 py-2.5 text-sm font-display font-bold tracking-widest uppercase text-[#666] border-r border-[#2A2A2A] transition-all"><i class="fa-solid fa-calendar-check mr-1.5"></i>Citas</button>
      <button id="atab-cal" onclick="adminTab('cal')" class="px-6 py-2.5 text-sm font-display font-bold tracking-widest uppercase text-[#666] border-r border-[#2A2A2A] transition-all"><i class="fa-solid fa-calendar-days mr-1.5"></i>Calendario</button>
      <button id="atab-users" onclick="adminTab('users')" class="px-6 py-2.5 text-sm font-display font-bold tracking-widest uppercase text-[#666] transition-all"><i class="fa-solid fa-users mr-1.5"></i>Clientes</button>
    </div>

    <div id="apanel-citas" class="admin-card">
      <div class="flex items-center justify-between mb-4"><h3 class="font-display font-bold text-lg tracking-wide">Citas Agendadas</h3></div>
      <div id="admin-appts" class="space-y-3"></div>
      <div id="admin-appts-empty" class="text-center py-10 text-[#444] font-display tracking-widest uppercase text-sm">No hay citas registradas</div>
    </div>

    <div id="apanel-cal" class="hidden admin-card">
      <div class="max-w-md">
        <div class="flex items-center justify-between mb-3">
          <button onclick="calPrev()" class="bg-[#1A1A1A] border border-[#2A2A2A] text-[#888] px-3 py-1 rounded">‹</button>
          <span id="cal-title" class="font-display font-bold text-lg tracking-wide"></span>
          <button onclick="calNext()" class="bg-[#1A1A1A] border border-[#2A2A2A] text-[#888] px-3 py-1 rounded">›</button>
        </div>
        <div class="grid grid-cols-7 gap-1 mb-1">
          <div class="text-center text-[10px] text-[#555] font-display font-bold tracking-widest">DOM</div><div class="text-center text-[10px] text-[#555] font-display font-bold tracking-widest">LUN</div><div class="text-center text-[10px] text-[#555] font-display font-bold tracking-widest">MAR</div><div class="text-center text-[10px] text-[#555] font-display font-bold tracking-widest">MIÉ</div><div class="text-center text-[10px] text-[#555] font-display font-bold tracking-widest">JUE</div><div class="text-center text-[10px] text-[#555] font-display font-bold tracking-widest">VIE</div><div class="text-center text-[10px] text-[#555] font-display font-bold tracking-widest">SÁB</div>
        </div>
        <div class="cal-grid" id="cal-grid"></div>
        <p class="text-xs text-[#555] mt-3"><i class="fa-solid fa-circle text-[#E60012] mr-1" style="font-size:6px;"></i> Días con citas. Haz clic para filtrar.</p>
      </div>
    </div>

    <div id="apanel-users" class="hidden admin-card">
      <h3 class="font-display font-bold text-lg tracking-wide mb-4">Clientes Registrados</h3>
      <div id="admin-users" class="space-y-2"></div>
      <div id="admin-users-empty" class="text-center py-10 text-[#444] font-display tracking-widest uppercase text-sm">Aún no hay clientes registrados</div>
    </div>
  </div>
</div>

</main>

<footer class="border-t border-[#1A1A1A] mt-16" style="background:#080808;">
  <div class="max-w-7xl mx-auto px-6 py-10 flex flex-wrap justify-between items-center gap-4">
    <div class="flex items-center gap-2">
      <div class="w-6 h-6 bg-[#E60012] flex items-center justify-center" style="clip-path:polygon(0 0,calc(100% - 6px) 0,100% 100%,6px 100%)"><i class="fa-solid fa-car-side text-white" style="font-size:9px;"></i></div>
      <span class="font-display font-bold">TODO <span class="text-[#E60012]">JAPÓN</span> GARAJE</span>
    </div>
    <span class="text-xs text-[#333]">© 2025 Todo Japón Garaje · Caracas, Venezuela</span>
  </div>
</footer>

<script>
// ════════════════ ESTADO (en memoria) ════════════════
const ADMIN_EMAILS = ['admin@todojapon.com', 'dueno@todojapon.com'];

let users = [];           // clientes registrados
let appointments = [
  { id:1, nombre:'Pedro Martínez', email:'pedro@mail.com', tel:'+58 412-111-2233', placa:'ADC-987', modelo:'Toyota Corolla 2019', fecha:'2025-06-12', hora:'09:00 AM', motivo:'Cambio de aceite', servicio:'mecanica', status:'pending' },
  { id:2, nombre:'María López', email:'maria@mail.com', tel:'+58 424-555-7788', placa:'BFG-321', modelo:'Nissan Sentra 2021', fecha:'2025-06-13', hora:'10:00 AM', motivo:'Reparación de abolladura', servicio:'latoneria', status:'confirmed' },
];
let nextApptId = 3;
let currentUser = null;
let selectedSrv = 'mecanica';
let activeCalFilter = null;

const today = new Date();
let calY = today.getFullYear(), calM = today.getMonth();
const MONTHS = ['Enero','Febrero','Marzo','Abril','Mayo','Junio','Julio','Agosto','Septiembre','Octubre','Noviembre','Diciembre'];

// ════════════════ NAVEGACIÓN ════════════════
function nav(view) {
  if (view === 'admin' && (!currentUser || currentUser.role !== 'admin')) { toast('Acceso denegado. Inicia sesión como admin.', 'error'); return; }
  document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
  document.getElementById('view-' + view).classList.add('active');
  document.querySelectorAll('.nav-link').forEach(l => l.classList.toggle('nav-active', l.dataset.nav === view));
  window.scrollTo({top:0, behavior:'smooth'});
  if (view === 'admin') renderAdmin();
}

// ════════════════ TOAST ════════════════
function toast(msg, type='success') {
  const colors = {success:'border-green-500 text-green-400', error:'border-red-500 text-red-400', info:'border-blue-500 text-blue-400'};
  const icons = {success:'fa-circle-check', error:'fa-circle-xmark', info:'fa-circle-info'};
  const box = document.getElementById('toast-box');
  const el = document.createElement('div');
  el.className = `toast ${colors[type]}`;
  el.innerHTML = `<i class="fa-solid ${icons[type]}"></i><span class="text-[#ccc]">${msg}</span>`;
  box.appendChild(el);
  setTimeout(() => { el.style.transition='all .3s'; el.style.transform='translateX(110%)'; el.style.opacity='0'; setTimeout(()=>el.remove(),300); }, 4000);
}

// ════════════════ AUTH TABS ════════════════
function authTab(tab) {
  document.getElementById('tab-login').classList.toggle('auth-tab-active', tab==='login');
  document.getElementById('tab-register').classList.toggle('auth-tab-active', tab==='register');
  document.getElementById('panel-login').classList.toggle('hidden', tab!=='login');
  document.getElementById('panel-register').classList.toggle('hidden', tab!=='register');
}

function fieldErr(id, msg) {
  const el = document.getElementById(id), err = document.getElementById(id+'-err');
  if (msg) { el.style.borderColor='#ef4444'; err.textContent=msg; err.classList.remove('hidden'); }
  else { el.style.borderColor='#2A2A2A'; err.classList.add('hidden'); }
}

// ════════════════ REGISTRO CLIENTE ════════════════
function doRegister() {
  const name = document.getElementById('reg-name').value.trim();
  const email = document.getElementById('reg-email').value.trim().toLowerCase();
  const pass = document.getElementById('reg-pass').value;
  fieldErr('reg-name'); fieldErr('reg-email'); fieldErr('reg-pass');

  if (!name) return fieldErr('reg-name', 'Ingresa tu nombre.');
  if (!email || !email.includes('@')) return fieldErr('reg-email', 'Correo no válido.');
  if (pass.length < 8) return fieldErr('reg-pass', 'Mínimo 8 caracteres.');
  if (users.some(u => u.email === email)) return fieldErr('reg-email', 'Este correo ya está registrado.');

  const user = { name, email, password: pass, role:'user', created: new Date().toISOString() };
  users.push(user);
  currentUser = { name, email, role:'user' };
  toast(`¡Bienvenido, ${name}!`, 'success');
  updateNav();
  nav('home');
  document.getElementById('reg-name').value=''; document.getElementById('reg-email').value=''; document.getElementById('reg-pass').value='';
}

// ════════════════ LOGIN CLIENTE ════════════════
function doLogin() {
  const email = document.getElementById('login-email').value.trim().toLowerCase();
  const pass = document.getElementById('login-pass').value;
  fieldErr('login-email'); fieldErr('login-pass');

  if (!email) return fieldErr('login-email', 'Ingresa tu correo.');
  if (!pass) return fieldErr('login-pass', 'Ingresa tu contraseña.');

  const user = users.find(u => u.email === email);
  if (!user || user.password !== pass) return fieldErr('login-email', 'Correo o contraseña incorrectos.');

  currentUser = { name: user.name, email: user.email, role: user.role };
  toast('Sesión iniciada', 'success');
  updateNav();
  nav('home');
  document.getElementById('login-email').value=''; document.getElementById('login-pass').value='';
}

// ════════════════ LOGIN ADMIN (Google simulado) ════════════════
function doGoogleAdmin() {
  // Simula el selector de cuenta de Google
  const email = prompt('🔐 Simulación "Sign in with Google"\n\nEscribe el correo de Google con el que deseas entrar.\n\n(Correos admin autorizados: admin@todojapon.com)', 'admin@todojapon.com');
  if (!email) return;
  const normalized = email.trim().toLowerCase();

  if (!ADMIN_EMAILS.includes(normalized)) {
    toast(`Acceso denegado: ${normalized} no tiene permisos de administrador.`, 'error');
    return;
  }
  currentUser = { name: normalized.split('@')[0], email: normalized, role:'admin' };
  toast(`Bienvenido, administrador`, 'success');
  updateNav();
  nav('admin');
}

// ════════════════ LOGOUT ════════════════
function logout() {
  currentUser = null;
  toast('Sesión cerrada', 'info');
  updateNav();
  nav('home');
}

function updateNav() {
  const navAuth = document.getElementById('nav-auth'), navUser = document.getElementById('nav-user');
  const adminLinks = document.querySelectorAll('.admin-only');
  if (currentUser) {
    navAuth.classList.add('hidden'); navUser.classList.remove('hidden'); navUser.classList.add('flex');
    document.getElementById('nav-username').textContent = currentUser.name;
    adminLinks.forEach(l => l.classList.toggle('hidden', currentUser.role !== 'admin'));
  } else {
    navAuth.classList.remove('hidden'); navUser.classList.add('hidden'); navUser.classList.remove('flex');
    adminLinks.forEach(l => l.classList.add('hidden'));
  }
}

// ════════════════ CITAS ════════════════
function selectSrv(s) {
  selectedSrv = s;
  const m = document.getElementById('srv-mecanica'), l = document.getElementById('srv-latoneria');
  if (s==='mecanica') { m.style.background='#E60012'; m.style.borderColor='#E60012'; m.style.color='#fff'; l.style.background='#1A1A1A'; l.style.borderColor='#2A2A2A'; l.style.color='#888'; }
  else { l.style.background='#E60012'; l.style.borderColor='#E60012'; l.style.color='#fff'; m.style.background='#1A1A1A'; m.style.borderColor='#2A2A2A'; m.style.color='#888'; }
}

function doBook() {
  const g = id => document.getElementById(id).value.trim();
  const data = { nombre:g('a-nombre'), email:g('a-email'), tel:g('a-tel'), placa:g('a-placa'), modelo:g('a-modelo'), fecha:g('a-fecha'), hora:g('a-hora'), motivo:g('a-motivo'), servicio:selectedSrv };
  if (!data.nombre||!data.email||!data.tel||!data.placa||!data.modelo||!data.fecha||!data.hora) {
    toast('Completa todos los campos obligatorios.', 'error'); return;
  }
  appointments.push({ id: nextApptId++, ...data, motivo: data.motivo||'Sin descripción', status:'pending' });
  const ok = document.getElementById('book-ok');
  ok.classList.remove('hidden');
  ok.innerHTML = `<i class="fa-solid fa-circle-check text-xl"></i><span>¡Cita confirmada para ${data.nombre} el ${data.fecha} a las ${data.hora}! Quedó registrada en el panel del taller.</span>`;
  ['a-nombre','a-email','a-tel','a-placa','a-modelo','a-fecha','a-hora','a-motivo'].forEach(id=>document.getElementById(id).value='');
  setTimeout(()=>ok.classList.add('hidden'), 7000);
  toast('Cita agendada', 'success');
}

// ════════════════ ADMIN RENDER ════════════════
function adminTab(tab) {
  ['citas','cal','users'].forEach(t => {
    document.getElementById('atab-'+t).classList.toggle('admin-tab-active', t===tab);
    document.getElementById('apanel-'+t).classList.toggle('hidden', t!==tab);
  });
  if (tab==='cal') renderCal();
  if (tab==='users') renderUsers();
}

function renderAdmin() {
  document.getElementById('admin-email').textContent = currentUser.email;
  document.getElementById('st-total').textContent = appointments.length;
  document.getElementById('st-pend').textContent = appointments.filter(a=>a.status==='pending').length;
  document.getElementById('st-conf').textContent = appointments.filter(a=>a.status==='confirmed').length;
  document.getElementById('st-users').textContent = users.length;
  renderAppts();
}

function fmtDate(s) { if(!s) return '—'; const [y,m,d]=s.split('-'); const mo=['ene','feb','mar','abr','may','jun','jul','ago','sep','oct','nov','dic']; return `${parseInt(d)} ${mo[parseInt(m)-1]} ${y}`; }

function renderAppts() {
  const list = document.getElementById('admin-appts'), empty = document.getElementById('admin-appts-empty');
  let data = activeCalFilter ? appointments.filter(a=>a.fecha===activeCalFilter) : appointments;
  data = [...data].sort((a,b)=> (a.fecha||'').localeCompare(b.fecha||''));
  if (data.length===0) { list.innerHTML=''; empty.classList.remove('hidden'); empty.textContent = activeCalFilter ? `Sin citas para ${activeCalFilter}` : 'No hay citas registradas'; return; }
  empty.classList.add('hidden');
  const sc = {pending:'text-yellow-400 border-yellow-500', confirmed:'text-green-400 border-green-500', cancelled:'text-red-400 border-red-500'};
  list.innerHTML = data.map(a => `
    <div class="border border-[#2A2A2A] rounded-sm p-4 bg-[#0E0E0E]" style="border-left:2px solid ${a.servicio==='mecanica'?'#E60012':'#ca8a04'};">
      <div class="flex items-start justify-between gap-4 flex-wrap">
        <div class="flex-1 min-w-0">
          <div class="flex items-center gap-2 flex-wrap">
            <span class="font-display font-bold">${a.nombre}</span>
            <span class="text-[10px] px-2 py-0.5 border rounded-full ${sc[a.status]} font-display font-bold tracking-widest uppercase">${a.status}</span>
            <span class="text-[10px] text-[#555] font-display uppercase tracking-widest">${a.servicio==='mecanica'?'Mecánica':'Latonería'}</span>
          </div>
          <div class="text-sm text-[#666] mt-1.5 space-y-0.5">
            <div><i class="fa-solid fa-car mr-1.5 text-[#E60012]"></i>${a.modelo} · <span class="text-[#888]">${a.placa}</span></div>
            <div><i class="fa-solid fa-calendar mr-1.5 text-[#E60012]"></i>${fmtDate(a.fecha)} <i class="fa-solid fa-clock ml-2 mr-1 text-[#E60012]"></i>${a.hora}</div>
            <div><i class="fa-solid fa-phone mr-1.5 text-[#E60012]"></i>${a.tel} <i class="fa-solid fa-envelope ml-2 mr-1 text-[#E60012]"></i>${a.email}</div>
            ${a.motivo?`<div class="text-[#555] italic text-xs mt-1">"${a.motivo}"</div>`:''}
          </div>
        </div>
        <div class="flex flex-col gap-1.5 items-end">
          <select onchange="setStatus(${a.id}, this.value)" class="bg-[#1A1A1A] border border-[#2A2A2A] text-[#888] text-xs px-2 py-1.5 rounded font-display">
            <option value="pending" ${a.status==='pending'?'selected':''}>Pendiente</option>
            <option value="confirmed" ${a.status==='confirmed'?'selected':''}>Confirmada</option>
            <option value="cancelled" ${a.status==='cancelled'?'selected':''}>Cancelada</option>
          </select>
          <button onclick="delAppt(${a.id})" class="text-[#555] hover:text-red-500 text-xs"><i class="fa-solid fa-trash-can mr-1"></i>Eliminar</button>
        </div>
      </div>
    </div>`).join('');
}

function setStatus(id, status) { const a=appointments.find(x=>x.id===id); if(a){a.status=status; renderAdmin(); toast('Estado actualizado','success');} }
function delAppt(id) { if(!confirm('¿Eliminar esta cita?'))return; appointments=appointments.filter(a=>a.id!==id); renderAdmin(); renderCal(); toast('Cita eliminada','info'); }

function renderCal() {
  document.getElementById('cal-title').textContent = `${MONTHS[calM]} ${calY}`;
  const grid = document.getElementById('cal-grid');
  const first = new Date(calY, calM, 1).getDay();
  const days = new Date(calY, calM+1, 0).getDate();
  const apptDays = new Set(appointments.filter(a=>{const d=new Date(a.fecha+'T00:00');return d.getFullYear()===calY&&d.getMonth()===calM;}).map(a=>new Date(a.fecha+'T00:00').getDate()));
  let html='';
  for(let i=0;i<first;i++) html+=`<div class="cal-day empty"></div>`;
  for(let d=1;d<=days;d++){
    const isToday = d===today.getDate()&&calM===today.getMonth()&&calY===today.getFullYear();
    const has = apptDays.has(d);
    html+=`<div class="cal-day${isToday?' today':''}${has?' has-appt':''}" onclick="filterDay(${d})">${d}${has?'<div class="dot"></div>':''}</div>`;
  }
  grid.innerHTML=html;
}
function calPrev(){ calM--; if(calM<0){calM=11;calY--;} renderCal(); }
function calNext(){ calM++; if(calM>11){calM=0;calY++;} renderCal(); }
function filterDay(d){ const s=`${calY}-${String(calM+1).padStart(2,'0')}-${String(d).padStart(2,'0')}`; activeCalFilter=(activeCalFilter===s)?null:s; adminTab('citas'); renderAppts(); toast(activeCalFilter?`Filtrando: ${activeCalFilter}`:'Filtro quitado','info'); }

function renderUsers() {
  const list=document.getElementById('admin-users'), empty=document.getElementById('admin-users-empty');
  if(users.length===0){list.innerHTML='';empty.classList.remove('hidden');return;}
  empty.classList.add('hidden');
  list.innerHTML = users.map(u=>`
    <div class="border border-[#2A2A2A] rounded-sm p-3 bg-[#0E0E0E] flex items-center justify-between">
      <div class="flex items-center gap-3">
        <div class="w-8 h-8 rounded-full bg-[#1A1A1A] border border-[#2A2A2A] flex items-center justify-center text-[#E60012] font-display font-bold">${u.name[0].toUpperCase()}</div>
        <div><div class="font-display font-semibold">${u.name}</div><div class="text-xs text-[#555]">${u.email}</div></div>
      </div>
      <span class="text-[10px] text-[#555] font-display uppercase tracking-widest">Cliente</span>
    </div>`).join('');
}

// init
updateNav();
</script>
</body>
</html>
