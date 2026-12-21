<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Aurelia Grand — Luxury Hotel Booking System</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Playfair Display & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,500&display=swap" rel="stylesheet">
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            serif: ['Playfair Display', 'serif'],
          },
          colors: {
            navy: {
              950: '#050814',
              900: '#0a0f1f',
              800: '#111936',
              700: '#1a254d',
            },
            obsidian: {
              950: '#07090d',
              900: '#0d1117',
              800: '#161b22',
              700: '#21262d',
            },
            gold: {
              300: '#f5dc8f',
              400: '#e8c45a',
              500: '#d4af37',
              600: '#b59226',
            }
          }
        }
      }
    }
  </script>

  <style>
    /* Base theme & smooth scroll */
    html { scroll-behavior: smooth; }
    body {
      background-color: #050814;
      color: #f1f5f9;
      font-family: 'Inter', sans-serif;
      overflow-x: hidden;
    }

    /* Gold shimmer text & buttons */
    .text-gold-gradient {
      background: linear-gradient(135deg, #f5dc8f 0%, #d4af37 50%, #aa851c 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .bg-gold-gradient {
      background: linear-gradient(135deg, #e8c45a 0%, #d4af37 55%, #b59226 100%);
    }

    /* Guest Glassmorphism panels */
    .glass-panel {
      background: rgba(17, 25, 54, 0.72);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(212, 175, 55, 0.22);
    }

    /* Admin Operations Glassmorphism panels */
    .ops-panel {
      background: rgba(13, 17, 23, 0.88);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(16, 185, 129, 0.25);
    }

    /* ============================================================
       3D ANIMATION 1: Guest Hero Rotating Luxury Crest Cube
       ============================================================ */
    .hero-scene {
      perspective: 1100px;
      width: 240px;
      height: 240px;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .crest-cube {
      width: 176px;
      height: 176px;
      position: relative;
      transform-style: preserve-3d;
      animation: rotateCrestCube 18s infinite linear;
      cursor: pointer;
    }
    .hero-scene:hover .crest-cube { animation-play-state: paused; }
    @keyframes rotateCrestCube {
      0%   { transform: rotateX(-14deg) rotateY(0deg) rotateZ(2deg); }
      50%  { transform: rotateX(18deg) rotateY(180deg) rotateZ(-2deg); }
      100% { transform: rotateX(-14deg) rotateY(360deg) rotateZ(2deg); }
    }
    .cube-face {
      position: absolute;
      width: 176px;
      height: 176px;
      border-radius: 16px;
      background: linear-gradient(145deg, rgba(17, 25, 54, 0.92), rgba(5, 8, 20, 0.96));
      border: 1.5px solid rgba(212, 175, 55, 0.65);
      box-shadow: 0 0 30px rgba(212, 175, 55, 0.16), inset 0 0 24px rgba(212, 175, 55, 0.08);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 16px;
      backface-visibility: visible;
    }
    .face-front  { transform: rotateY(0deg) translateZ(88px); }
    .face-back   { transform: rotateY(180deg) translateZ(88px); }
    .face-right  { transform: rotateY(90deg) translateZ(88px); }
    .face-left   { transform: rotateY(-90deg) translateZ(88px); }
    .face-top    { transform: rotateX(90deg) translateZ(88px); }
    .face-bottom { transform: rotateX(-90deg) translateZ(88px); }

    .orbit-ring {
      position: absolute;
      width: 290px;
      height: 290px;
      border-radius: 50%;
      border: 1px dashed rgba(212, 175, 55, 0.35);
      transform-style: preserve-3d;
      animation: spinOrbit 14s infinite linear;
      pointer-events: none;
    }
    .orbit-ring-2 {
      width: 330px;
      height: 330px;
      border: 1px solid rgba(232, 196, 90, 0.18);
      animation: spinOrbitReverse 20s infinite linear;
    }
    @keyframes spinOrbit {
      0% { transform: rotateX(72deg) rotateZ(0deg); }
      100% { transform: rotateX(72deg) rotateZ(360deg); }
    }
    @keyframes spinOrbitReverse {
      0% { transform: rotateX(60deg) rotateY(22deg) rotateZ(360deg); }
      100% { transform: rotateX(60deg) rotateY(22deg) rotateZ(0deg); }
    }

    /* ============================================================
       3D ANIMATION 2: Admin High-Security Rotating Cube
       ============================================================ */
    .security-scene {
      perspective: 1000px;
      width: 220px;
      height: 220px;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .security-cube {
      width: 150px;
      height: 150px;
      position: relative;
      transform-style: preserve-3d;
      animation: rotateSecurityCube 14s infinite linear;
      cursor: pointer;
    }
    .security-scene:hover .security-cube { animation-play-state: paused; }
    @keyframes rotateSecurityCube {
      0%   { transform: rotateX(16deg) rotateY(0deg); }
      50%  { transform: rotateX(-16deg) rotateY(180deg); }
      100% { transform: rotateX(16deg) rotateY(360deg); }
    }
    .sec-face {
      position: absolute;
      width: 150px;
      height: 150px;
      border-radius: 14px;
      background: linear-gradient(145deg, rgba(13, 17, 23, 0.96), rgba(7, 9, 13, 0.99));
      border: 1.5px solid rgba(16, 185, 129, 0.65);
      box-shadow: 0 0 28px rgba(16, 185, 129, 0.16), inset 0 0 20px rgba(16, 185, 129, 0.08);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 12px;
    }
    .sec-front  { transform: rotateY(0deg) translateZ(75px); }
    .sec-back   { transform: rotateY(180deg) translateZ(75px); }
    .sec-right  { transform: rotateY(90deg) translateZ(75px); }
    .sec-left   { transform: rotateY(-90deg) translateZ(75px); }
    .sec-top    { transform: rotateX(90deg) translateZ(75px); }
    .sec-bottom { transform: rotateX(-90deg) translateZ(75px); }

    .sec-orbit {
      position: absolute;
      width: 245px;
      height: 245px;
      border-radius: 50%;
      border: 1px dashed rgba(16, 185, 129, 0.4);
      animation: spinOrbit 11s infinite linear;
      pointer-events: none;
    }

    /* ============================================================
       3D ANIMATION 3: Floating Ambient Geometric Prisms / Rings
       ============================================================ */
    .ambient-stage {
      position: absolute;
      inset: 0;
      overflow: hidden;
      pointer-events: none;
      perspective: 900px;
      z-index: 0;
    }
    .floating-prism {
      position: absolute;
      transform-style: preserve-3d;
      border: 1px solid rgba(212, 175, 55, 0.28);
      background: linear-gradient(135deg, rgba(212, 175, 55, 0.08), rgba(26, 37, 77, 0.04));
      border-radius: 14px;
      animation: driftSpin 16s ease-in-out infinite;
    }
    .floating-ring {
      position: absolute;
      border-radius: 9999px;
      border: 2px solid rgba(212, 175, 55, 0.2);
      box-shadow: 0 0 22px rgba(212, 175, 55, 0.08);
      animation: floatRing 12s ease-in-out infinite;
    }
    @keyframes driftSpin {
      0%   { transform: translate3d(0, 0, 0) rotateX(0deg) rotateY(0deg) rotateZ(0deg); }
      50%  { transform: translate3d(18px, -24px, 40px) rotateX(160deg) rotateY(140deg) rotateZ(45deg); }
      100% { transform: translate3d(0, 0, 0) rotateX(360deg) rotateY(360deg) rotateZ(0deg); }
    }
    @keyframes floatRing {
      0%, 100% { transform: rotateX(65deg) rotateY(15deg) translateY(0px) rotateZ(0deg); }
      50%      { transform: rotateX(50deg) rotateY(-20deg) translateY(-20px) rotateZ(180deg); }
    }

    /* ============================================================
       3D ANIMATION 4: Floating 3D Flip Room Cards
       ============================================================ */
    .room-card-scene {
      perspective: 1200px;
      height: 415px;
      animation: bobZ 6s ease-in-out infinite;
    }
    .room-card-scene:nth-child(2n) { animation-delay: -2s; }
    .room-card-scene:nth-child(3n) { animation-delay: -4s; }
    @keyframes bobZ {
      0%, 100% { transform: translateY(0px) rotateX(0.5deg); }
      50%      { transform: translateY(-7px) rotateX(-0.5deg); }
    }
    .room-card-inner {
      position: relative;
      width: 100%;
      height: 100%;
      transform-style: preserve-3d;
      transition: transform 0.8s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .room-card-scene:hover .room-card-inner,
    .room-card-scene.is-flipped .room-card-inner {
      transform: rotateY(180deg);
    }
    .room-card-face {
      position: absolute;
      inset: 0;
      backface-visibility: hidden;
      -webkit-backface-visibility: hidden;
      border-radius: 18px;
      overflow: hidden;
    }
    .room-card-back { transform: rotateY(180deg); }

    /* ============================================================
       3D ANIMATION 5: Admin Rotating Perspective KPI Stats Cubes
       ============================================================ */
    .stat-cube-scene {
      perspective: 800px;
      height: 112px;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .stat-cube {
      width: 100%;
      height: 98px;
      position: relative;
      transform-style: preserve-3d;
      animation: statCubeSpin 14s infinite ease-in-out;
    }
    .stat-cube-scene:hover .stat-cube { animation-play-state: paused; }
    .stat-cube-delay-1 { animation-delay: -3s; }
    .stat-cube-delay-2 { animation-delay: -6s; }
    .stat-cube-delay-3 { animation-delay: -9s; }
    @keyframes statCubeSpin {
      0%, 20%   { transform: rotateX(0deg); }
      25%, 45%  { transform: rotateX(-90deg); }
      50%, 70%  { transform: rotateX(-180deg); }
      75%, 95%  { transform: rotateX(-270deg); }
      100%      { transform: rotateX(-360deg); }
    }
    .stat-face {
      position: absolute;
      inset: 0;
      border-radius: 14px;
      background: linear-gradient(135deg, rgba(13, 17, 23, 0.98), rgba(22, 27, 34, 0.96));
      border: 1px solid rgba(16, 185, 129, 0.35);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 10px;
      text-align: center;
      box-shadow: inset 0 0 18px rgba(16, 185, 129, 0.08);
    }
    .stat-face-1 { transform: rotateX(0deg) translateZ(49px); }
    .stat-face-2 { transform: rotateX(90deg) translateZ(49px); }
    .stat-face-3 { transform: rotateX(180deg) translateZ(49px); }
    .stat-face-4 { transform: rotateX(-90deg) translateZ(49px); }

    /* Custom subtle scrollbar */
    ::-webkit-scrollbar { width: 8px; height: 8px; }
    ::-webkit-scrollbar-track { background: #050814; }
    ::-webkit-scrollbar-thumb { background: #293666; border-radius: 999px; }
    ::-webkit-scrollbar-thumb:hover { background: #d4af37; }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Toast Notification Container -->
  <div id="toast-container" class="fixed top-20 right-4 z-[100] flex flex-col gap-3 max-w-sm w-full pointer-events-none px-2"></div>

  <!-- ============================================================
       GUEST STOREFRONT HEADER (Hidden inside Admin Operations Console)
       ============================================================ -->
  <header id="guest-header" class="sticky top-0 z-50 glass-panel border-b border-gold-500/20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16 sm:h-20">
        <!-- Brand Logo -->
        <button onclick="switchView('rooms')" class="flex items-center gap-3 text-left group">
          <div class="w-10 h-10 rounded-xl bg-gold-gradient flex items-center justify-center text-navy-950 shadow-lg shadow-gold-500/20 group-hover:scale-105 transition">
            <i class="fa-solid fa-crown text-lg"></i>
          </div>
          <div>
            <h1 id="header-hotel-name" class="font-serif text-lg sm:text-xl font-bold text-gold-gradient leading-tight">Aurelia Grand</h1>
            <p id="header-hotel-tagline" class="text-[11px] text-slate-400 tracking-widest uppercase hidden sm:block">Luxury Sanctuary</p>
          </div>
        </button>

        <!-- Guest Navigation Links -->
        <nav class="hidden lg:flex items-center gap-1 bg-navy-950/60 p-1.5 rounded-xl border border-gold-500/15">
          <button data-nav="rooms" onclick="switchView('rooms')" class="nav-btn px-3.5 py-2 rounded-lg text-sm font-medium transition">
            <i class="fa-solid fa-bed mr-1.5"></i>Rooms
          </button>
          <button data-nav="bookings" onclick="switchView('bookings')" class="nav-btn px-3.5 py-2 rounded-lg text-sm font-medium transition">
            <i class="fa-solid fa-calendar-check mr-1.5"></i>My Bookings
          </button>
          <button data-nav="profile" onclick="switchView('profile')" class="nav-btn px-3.5 py-2 rounded-lg text-sm font-medium transition">
            <i class="fa-solid fa-user-pen mr-1.5"></i>Profile
          </button>
        </nav>

        <!-- Right Controls: Distinct Guest vs Admin & Staff Portal Entry -->
        <div class="flex items-center gap-2 sm:gap-2.5">
          <!-- Guest Account Badge -->
          <div id="guest-user-badge" class="hidden sm:flex items-center gap-2 px-3 py-1.5 rounded-full bg-navy-900 border border-gold-500/30 text-xs">
            <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
            <span id="guest-badge-text" class="text-slate-200 font-medium">Guest</span>
          </div>

          <!-- Guest Login / Register Buttons -->
          <button id="guest-login-btn" onclick="openGuestAuth('login')" class="px-3.5 py-2 rounded-xl bg-gold-gradient text-navy-950 font-semibold text-xs sm:text-sm hover:brightness-110 transition shadow-md shadow-gold-500/20">
            <i class="fa-solid fa-right-to-bracket sm:mr-1.5"></i><span class="hidden sm:inline">Guest Login</span>
          </button>
          <button id="guest-register-btn" onclick="openGuestAuth('register')" class="hidden sm:inline-flex px-3.5 py-2 rounded-xl border border-gold-500/35 text-gold-300 hover:bg-gold-500/10 font-medium text-xs sm:text-sm transition">
            Register
          </button>
          <button id="guest-logout-btn" onclick="handleLogout()" class="hidden px-3 py-2 rounded-xl border border-rose-500/40 text-rose-300 hover:bg-rose-500/10 text-xs sm:text-sm font-medium transition">
            <i class="fa-solid fa-right-from-bracket sm:mr-1"></i><span class="hidden sm:inline">Sign Out</span>
          </button>

          <!-- Separated Admin & Staff Portal Button -->
          <div class="h-6 w-px bg-slate-700/80 hidden sm:block mx-1"></div>
          <button onclick="openAdminPortalEntry()" class="px-3 py-2 rounded-xl bg-obsidian-900 border border-emerald-500/40 text-emerald-300 hover:bg-emerald-500/15 text-xs font-semibold transition flex items-center gap-1.5 shadow-sm">
            <i class="fa-solid fa-shield-halved"></i>
            <span class="hidden md:inline">Admin & Staff Portal</span>
            <span class="md:hidden">Staff</span>
          </button>

          <!-- Mobile menu button -->
          <button onclick="toggleMobileMenu()" class="lg:hidden p-2 rounded-lg border border-gold-500/25 text-gold-400 hover:bg-navy-800">
            <i class="fa-solid fa-bars text-lg"></i>
          </button>
        </div>
      </div>

      <!-- Mobile Dropdown Menu -->
      <div id="mobile-menu" class="hidden lg:hidden pb-4 pt-2 border-t border-gold-500/15">
        <div class="grid grid-cols-2 gap-2">
          <button onclick="switchView('rooms'); toggleMobileMenu()" class="px-3 py-2 rounded-lg bg-navy-900 text-slate-200 text-sm text-left"><i class="fa-solid fa-bed text-gold-400 mr-2"></i>Rooms</button>
          <button onclick="switchView('bookings'); toggleMobileMenu()" class="px-3 py-2 rounded-lg bg-navy-900 text-slate-200 text-sm text-left"><i class="fa-solid fa-calendar-check text-gold-400 mr-2"></i>My Bookings</button>
          <button onclick="switchView('profile'); toggleMobileMenu()" class="px-3 py-2 rounded-lg bg-navy-900 text-slate-200 text-sm text-left"><i class="fa-solid fa-user-pen text-gold-400 mr-2"></i>Profile</button>
          <button onclick="openGuestAuth('register'); toggleMobileMenu()" class="px-3 py-2 rounded-lg bg-navy-900 text-gold-300 text-sm text-left"><i class="fa-solid fa-user-plus mr-2"></i>Register</button>
          <button onclick="openAdminPortalEntry(); toggleMobileMenu()" class="col-span-2 px-3 py-2 rounded-lg bg-obsidian-900 border border-emerald-500/40 text-emerald-300 text-sm text-left font-semibold"><i class="fa-solid fa-shield-halved mr-2"></i>Admin & Staff Portal</button>
        </div>
      </div>
    </div>
  </header>

  <!-- ============================================================
       MAIN CONTENT
       ============================================================ -->
  <main class="flex-1">

    <!-- ------------------------------------------------------------
         VIEW 1: GUEST STOREFRONT — ROOMS & HERO
         ------------------------------------------------------------ -->
    <section id="view-rooms" class="view-section">
      <div class="relative overflow-hidden border-b border-gold-500/20 bg-gradient-to-br from-navy-950 via-navy-900 to-navy-800">
        <!-- Ambient Floating 3D Geometric Shapes -->
        <div class="ambient-stage">
          <div class="floating-prism w-20 h-20 top-12 left-[8%]" style="animation-duration: 18s;"></div>
          <div class="floating-prism w-14 h-14 bottom-16 left-[35%]" style="animation-duration: 14s; animation-delay: -5s;"></div>
          <div class="floating-prism w-24 h-24 top-20 right-[10%]" style="animation-duration: 21s; animation-delay: -8s;"></div>
          <div class="floating-ring w-52 h-52 -bottom-16 left-[18%]"></div>
          <div class="floating-ring w-40 h-40 top-6 right-[26%]" style="animation-delay: -4s;"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14 sm:py-20">
          <div class="grid lg:grid-cols-12 gap-10 items-center">
            <div class="lg:col-span-7 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-gold-500/10 border border-gold-500/30 text-gold-300 text-xs font-medium tracking-wider uppercase mb-5">
                <i class="fa-solid fa-sparkles"></i> Five-Star Guest Experience
              </div>
              <h2 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold leading-tight mb-5">
                Timeless Elegance at <span id="hero-hotel-name" class="text-gold-gradient">Aurelia Grand</span>
              </h2>
              <p class="text-slate-300 text-base sm:text-lg max-w-2xl mx-auto lg:mx-0 mb-8 leading-relaxed">
                Explore our handcrafted suites in interactive 3D. Hover any room card to flip in 3D space, inspect curated amenities, and reserve your stay with instant digital confirmation.
              </p>

              <!-- Room Search Bar -->
              <div class="glass-panel rounded-2xl p-4 sm:p-5 shadow-2xl shadow-black/40">
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 items-end">
                  <div>
                    <label class="block text-[11px] uppercase tracking-wider text-gold-300 mb-1.5 text-left font-semibold">Check-In</label>
                    <input id="search-checkin" type="date" class="w-full rounded-xl bg-navy-950/90 border border-gold-500/25 px-3 py-2.5 text-sm text-slate-100 focus:outline-none focus:border-gold-400" />
                  </div>
                  <div>
                    <label class="block text-[11px] uppercase tracking-wider text-gold-300 mb-1.5 text-left font-semibold">Check-Out</label>
                    <input id="search-checkout" type="date" class="w-full rounded-xl bg-navy-950/90 border border-gold-500/25 px-3 py-2.5 text-sm text-slate-100 focus:outline-none focus:border-gold-400" />
                  </div>
                  <div>
                    <label class="block text-[11px] uppercase tracking-wider text-gold-300 mb-1.5 text-left font-semibold">Room Type</label>
                    <select id="search-type" class="w-full rounded-xl bg-navy-950/90 border border-gold-500/25 px-3 py-2.5 text-sm text-slate-100 focus:outline-none focus:border-gold-400">
                      <option value="ALL">All Types</option>
                      <option value="Deluxe">Deluxe</option>
                      <option value="Executive Suite">Executive Suite</option>
                      <option value="Royal Penthouse">Royal Penthouse</option>
                      <option value="Standard">Standard</option>
                    </select>
                  </div>
                  <button onclick="renderRooms()" class="w-full py-2.5 px-4 rounded-xl bg-gold-gradient text-navy-950 font-bold text-sm hover:brightness-110 transition shadow-lg shadow-gold-500/20 flex items-center justify-center gap-2">
                    <i class="fa-solid fa-magnifying-glass"></i> Search Rooms
                  </button>
                </div>
              </div>
            </div>

            <!-- Right 3D Rotating Luxury Crest Cube -->
            <div class="lg:col-span-5 flex flex-col items-center justify-center">
              <div class="hero-scene relative">
                <div class="orbit-ring"></div>
                <div class="orbit-ring orbit-ring-2"></div>
                <div class="crest-cube" title="Hover to pause & inspect">
                  <div class="cube-face face-front">
                    <i class="fa-solid fa-crown text-4xl text-gold-400 mb-2"></i>
                    <span class="font-serif text-lg font-bold text-gold-gradient">AURELIA</span>
                    <span class="text-[10px] tracking-[0.25em] text-slate-300 uppercase mt-1">VIP Keycard</span>
                  </div>
                  <div class="cube-face face-back">
                    <i class="fa-solid fa-key text-3xl text-gold-400 mb-2"></i>
                    <span class="text-xs font-semibold text-gold-300 uppercase tracking-widest">Instant Access</span>
                    <span class="text-[11px] text-slate-400 mt-1">Digital Check-In</span>
                  </div>
                  <div class="cube-face face-right">
                    <i class="fa-solid fa-star text-3xl text-gold-400 mb-2"></i>
                    <span class="font-serif text-xl font-bold text-white">5.0</span>
                    <span class="text-[10px] text-gold-300 uppercase tracking-widest mt-1">Luxury Rating</span>
                  </div>
                  <div class="cube-face face-left">
                    <i class="fa-solid fa-spa text-3xl text-gold-400 mb-2"></i>
                    <span class="text-xs font-semibold text-slate-200 uppercase tracking-wider">Spa & Dining</span>
                    <span class="text-[10px] text-slate-400 mt-1">24/7 Concierge</span>
                  </div>
                  <div class="cube-face face-top">
                    <i class="fa-solid fa-gem text-3xl text-gold-400"></i>
                    <span class="text-[10px] text-gold-300 uppercase tracking-widest mt-2">Royal Collection</span>
                  </div>
                  <div class="cube-face face-bottom">
                    <i class="fa-solid fa-champagne-glasses text-3xl text-gold-400"></i>
                    <span class="text-[10px] text-slate-300 uppercase tracking-widest mt-2">Est. 2026</span>
                  </div>
                </div>
              </div>
              <p class="text-xs text-slate-400 mt-5 tracking-wide"><i class="fa-solid fa-hand-pointer text-gold-400 mr-1.5"></i>Hover the 3D Crest Cube to pause rotation</p>
            </div>
          </div>
        </div>
      </div>

      <!-- Room Listing Grid -->
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
        <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-8">
          <div>
            <h3 class="font-serif text-2xl sm:text-3xl font-bold text-white">Signature Rooms & Suites</h3>
            <p class="text-sm text-slate-400 mt-1">Hover or tap any card to flip in 3D for full facilities and instant booking.</p>
          </div>
          <div id="room-count-badge" class="text-xs font-semibold px-3.5 py-1.5 rounded-full bg-navy-800 border border-gold-500/25 text-gold-300 self-start sm:self-auto">
            6 Rooms Shown
          </div>
        </div>
        <div id="rooms-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-7"></div>
      </div>
    </section>

    <!-- ------------------------------------------------------------
         VIEW 2: DEDICATED GUEST LOGIN & REGISTRATION PORTAL
         ------------------------------------------------------------ -->
    <section id="view-guest-auth" class="view-section hidden relative overflow-hidden">
      <div class="ambient-stage">
        <div class="floating-prism w-20 h-20 top-16 left-[10%]" style="animation-duration: 19s;"></div>
        <div class="floating-ring w-48 h-48 bottom-10 right-[12%]"></div>
      </div>

      <div class="relative z-10 max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 py-12 sm:py-16">
        <div class="text-center mb-8">
          <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-gold-500/10 border border-gold-500/30 text-gold-300 text-xs font-semibold uppercase tracking-widest mb-3">
            <i class="fa-solid fa-crown"></i> Guest Hospitality Portal
          </div>
          <h2 class="font-serif text-3xl sm:text-4xl font-bold text-gold-gradient">Welcome to Aurelia Grand</h2>
          <p class="text-slate-400 text-sm mt-2">Sign in to manage your stays or create a new guest account.</p>
        </div>

        <div class="grid md:grid-cols-12 gap-6 items-start">
          <!-- Left Info & Demo Card -->
          <div class="md:col-span-5 glass-panel rounded-2xl p-6 space-y-5">
            <div class="flex rounded-xl bg-navy-950 p-1 border border-gold-500/20">
              <button id="guest-tab-login" onclick="switchGuestAuthTab('login')" class="flex-1 py-2.5 rounded-lg text-sm font-semibold bg-gold-gradient text-navy-950 transition">Guest Login</button>
              <button id="guest-tab-register" onclick="switchGuestAuthTab('register')" class="flex-1 py-2.5 rounded-lg text-sm font-semibold text-slate-300 hover:text-white transition">Register</button>
            </div>

            <div class="space-y-3">
              <p class="text-xs uppercase tracking-widest text-gold-300 font-semibold">Demo Guest Account</p>
              <button onclick="quickFillGuest()" class="w-full p-3.5 rounded-xl border border-gold-500/25 bg-navy-900/80 hover:border-gold-400 text-left transition flex items-center gap-3">
                <div class="w-10 h-10 rounded-lg bg-gold-500/15 text-gold-300 flex items-center justify-center"><i class="fa-solid fa-user"></i></div>
                <div>
                  <div class="text-sm font-semibold text-white">Quick-Fill Guest Demo</div>
                  <div class="text-[11px] text-slate-400">guest@aurelia.com / guest123</div>
                </div>
              </button>
            </div>

            <div class="pt-4 border-t border-gold-500/15">
              <p class="text-xs text-slate-400 mb-2">Are you a hotel administrator or front desk staff?</p>
              <button onclick="switchView('admin-login')" class="w-full py-2.5 px-3 rounded-xl bg-obsidian-900 border border-emerald-500/35 text-emerald-300 hover:bg-emerald-500/10 text-xs font-semibold transition flex items-center justify-center gap-2">
                <i class="fa-solid fa-shield-halved"></i> Go to Admin & Staff Portal
              </button>
            </div>
          </div>

          <!-- Right Guest Login / Register Forms -->
          <div class="md:col-span-7 glass-panel rounded-2xl p-6 sm:p-8">
            <!-- Guest Login Form -->
            <form id="guest-login-form" onsubmit="handleGuestLogin(event)" class="space-y-4">
              <h3 class="font-serif text-2xl font-bold text-white mb-1">Guest Sign In</h3>
              <p class="text-xs text-slate-400 mb-4">Access your bookings, digital receipts, and profile preferences.</p>
              <div>
                <label class="block text-xs text-slate-300 mb-1.5">Email Address</label>
                <input id="guest-email" type="email" required placeholder="guest@aurelia.com" class="w-full rounded-xl bg-navy-950 border border-gold-500/25 px-4 py-2.5 text-sm text-white focus:outline-none focus:border-gold-400" />
              </div>
              <div>
                <label class="block text-xs text-slate-300 mb-1.5">Password</label>
                <input id="guest-password" type="password" required placeholder="••••••••" class="w-full rounded-xl bg-navy-950 border border-gold-500/25 px-4 py-2.5 text-sm text-white focus:outline-none focus:border-gold-400" />
              </div>
              <div class="flex items-center justify-between text-xs">
                <label class="flex items-center gap-2 text-slate-300 cursor-pointer">
                  <input type="checkbox" class="rounded border-gold-500/40 bg-navy-950 text-gold-500 focus:ring-0" />
                  Remember me
                </label>
                <button type="button" onclick="switchGuestAuthTab('register')" class="text-gold-300 hover:underline">Need an account? Register</button>
              </div>
              <button type="submit" class="w-full py-3 rounded-xl bg-gold-gradient text-navy-950 font-bold text-sm hover:brightness-110 transition shadow-lg shadow-gold-500/20">
                Sign In to Guest Portal
              </button>
            </form>

            <!-- Guest Registration Form -->
            <form id="guest-register-form" onsubmit="handleRegister(event)" class="space-y-4 hidden">
              <h3 class="font-serif text-2xl font-bold text-white mb-2">Create Guest Account</h3>
              <div class="grid sm:grid-cols-3 gap-3">
                <div>
                  <label class="block text-xs text-slate-300 mb-1">First Name *</label>
                  <input id="reg-first" type="text" required class="w-full rounded-xl bg-navy-950 border border-gold-500/25 px-3 py-2 text-sm text-white focus:outline-none focus:border-gold-400" />
                </div>
                <div>
                  <label class="block text-xs text-slate-300 mb-1">Middle Name</label>
                  <input id="reg-middle" type="text" class="w-full rounded-xl bg-navy-950 border border-gold-500/25 px-3 py-2 text-sm text-white focus:outline-none focus:border-gold-400" />
                </div>
                <div>
                  <label class="block text-xs text-slate-300 mb-1">Last Name *</label>
                  <input id="reg-last" type="text" required class="w-full rounded-xl bg-navy-950 border border-gold-500/25 px-3 py-2 text-sm text-white focus:outline-none focus:border-gold-400" />
                </div>
              </div>
              <div class="grid sm:grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs text-slate-300 mb-1">Phone Number *</label>
                  <input id="reg-phone" type="tel" required placeholder="+234 801 234 5678" class="w-full rounded-xl bg-navy-950 border border-gold-500/25 px-3 py-2 text-sm text-white focus:outline-none focus:border-gold-400" />
                </div>
                <div>
                  <label class="block text-xs text-slate-300 mb-1">Date of Birth *</label>
                  <input id="reg-dob" type="date" required class="w-full rounded-xl bg-navy-950 border border-gold-500/25 px-3 py-2 text-sm text-white focus:outline-none focus:border-gold-400" />
                </div>
              </div>
              <div class="grid sm:grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs text-slate-300 mb-1">Gender *</label>
                  <select id="reg-gender" required class="w-full rounded-xl bg-navy-950 border border-gold-500/25 px-3 py-2 text-sm text-white focus:outline-none focus:border-gold-400">
                    <option value="Female">Female</option>
                    <option value="Male">Male</option>
                    <option value="Other">Other</option>
                  </select>
                </div>
                <div>
                  <label class="block text-xs text-slate-300 mb-1">Email Address *</label>
                  <input id="reg-email" type="email" required class="w-full rounded-xl bg-navy-950 border border-gold-500/25 px-3 py-2 text-sm text-white focus:outline-none focus:border-gold-400" />
                </div>
              </div>
              <div>
                <label class="block text-xs text-slate-300 mb-1">Residential Address *</label>
                <input id="reg-address" type="text" required placeholder="Street, City, Country" class="w-full rounded-xl bg-navy-950 border border-gold-500/25 px-3 py-2 text-sm text-white focus:outline-none focus:border-gold-400" />
              </div>
              <div>
                <label class="block text-xs text-slate-300 mb-1">Password *</label>
                <input id="reg-password" type="password" required minlength="6" placeholder="Minimum 6 characters" class="w-full rounded-xl bg-navy-950 border border-gold-500/25 px-3 py-2 text-sm text-white focus:outline-none focus:border-gold-400" />
              </div>
              <button type="submit" class="w-full py-3 rounded-xl bg-gold-gradient text-navy-950 font-bold text-sm hover:brightness-110 transition shadow-lg shadow-gold-500/20">
                Complete Guest Registration
              </button>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- ------------------------------------------------------------
         VIEW 3: GUEST PROFILE UPDATE PAGE
         ------------------------------------------------------------ -->
    <section id="view-profile" class="view-section hidden">
      <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
        <div class="glass-panel rounded-2xl p-6 sm:p-8">
          <div class="flex items-center gap-4 mb-6 pb-6 border-b border-gold-500/20">
            <div class="w-14 h-14 rounded-2xl bg-gold-gradient text-navy-950 flex items-center justify-center text-2xl font-bold shadow-lg">
              <i class="fa-solid fa-user-tie"></i>
            </div>
            <div>
              <h2 class="font-serif text-2xl sm:text-3xl font-bold text-white">Profile Settings</h2>
              <p class="text-sm text-slate-400">Update your personal contact details with instant synchronization.</p>
            </div>
          </div>

          <div id="profile-guest-prompt" class="hidden text-center py-8">
            <i class="fa-solid fa-lock text-4xl text-gold-400 mb-3"></i>
            <p class="text-slate-300 mb-4">Please log in with your guest account to view and update your profile.</p>
            <button onclick="openGuestAuth('login')" class="px-5 py-2.5 rounded-xl bg-gold-gradient text-navy-950 font-semibold text-sm">Go to Guest Login</button>
          </div>

          <form id="profile-form" onsubmit="handleUpdateProfile(event)" class="space-y-4">
            <div class="grid sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-xs text-gold-300 uppercase tracking-wider mb-1.5 font-semibold">Full Name</label>
                <input id="prof-name" type="text" required class="w-full rounded-xl bg-navy-950 border border-gold-500/25 px-4 py-2.5 text-sm text-white focus:outline-none focus:border-gold-400" />
              </div>
              <div>
                <label class="block text-xs text-gold-300 uppercase tracking-wider mb-1.5 font-semibold">Email Address</label>
                <input id="prof-email" type="email" required class="w-full rounded-xl bg-navy-950 border border-gold-500/25 px-4 py-2.5 text-sm text-white focus:outline-none focus:border-gold-400" />
              </div>
            </div>
            <div class="grid sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-xs text-gold-300 uppercase tracking-wider mb-1.5 font-semibold">Phone Number</label>
                <input id="prof-phone" type="tel" required class="w-full rounded-xl bg-navy-950 border border-gold-500/25 px-4 py-2.5 text-sm text-white focus:outline-none focus:border-gold-400" />
              </div>
              <div>
                <label class="block text-xs text-gold-300 uppercase tracking-wider mb-1.5 font-semibold">Account Role</label>
                <input id="prof-role" type="text" disabled class="w-full rounded-xl bg-navy-900/60 border border-slate-700 px-4 py-2.5 text-sm text-slate-400 cursor-not-allowed" />
              </div>
            </div>
            <div>
              <label class="block text-xs text-gold-300 uppercase tracking-wider mb-1.5 font-semibold">Address</label>
              <input id="prof-address" type="text" class="w-full rounded-xl bg-navy-950 border border-gold-500/25 px-4 py-2.5 text-sm text-white focus:outline-none focus:border-gold-400" />
            </div>
            <div class="pt-2 flex justify-end">
              <button type="submit" class="px-6 py-2.5 rounded-xl bg-gold-gradient text-navy-950 font-bold text-sm hover:brightness-110 transition shadow-lg shadow-gold-500/20">
                <i class="fa-solid fa-floppy-disk mr-1.5"></i>Save Changes
              </button>
            </div>
          </form>
        </div>
      </div>
    </section>

    <!-- ------------------------------------------------------------
         VIEW 4: GUEST BOOKING HISTORY & CURRENT RESERVATIONS
         ------------------------------------------------------------ -->
    <section id="view-bookings" class="view-section hidden">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
        <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-8">
          <div>
            <h2 class="font-serif text-3xl font-bold text-white">My Bookings & Reservations</h2>
            <p class="text-sm text-slate-400 mt-1">Track active stays or cancel confirmed reservations to immediately release the room.</p>
          </div>
          <button onclick="switchView('rooms')" class="px-4 py-2 rounded-xl bg-gold-gradient text-navy-950 font-semibold text-sm self-start">
            <i class="fa-solid fa-plus mr-1.5"></i>New Reservation
          </button>
        </div>
        <div id="bookings-list" class="space-y-4"></div>
      </div>
    </section>

    <!-- ------------------------------------------------------------
         VIEW 5: DEDICATED ADMIN & STAFF LOGIN PAGE (High-Security Theme)
         ------------------------------------------------------------ -->
    <section id="view-admin-login" class="view-section hidden min-h-[calc(100vh-5rem)] bg-gradient-to-br from-obsidian-950 via-obsidian-900 to-[#0c141c] relative overflow-hidden">
      <div class="ambient-stage">
        <div class="floating-prism w-20 h-20 top-14 right-[10%]" style="border-color: rgba(16,185,129,0.28); animation-duration: 16s;"></div>
        <div class="floating-ring w-52 h-52 -bottom-16 left-[8%]" style="border-color: rgba(16,185,129,0.2);"></div>
      </div>

      <div class="relative z-10 max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 py-12 sm:py-16">
        <div class="grid lg:grid-cols-12 gap-10 items-center">
          <!-- Left Security Cube & Restricted Notice -->
          <div class="lg:col-span-5 flex flex-col items-center text-center">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-emerald-500/10 border border-emerald-500/40 text-emerald-300 text-[11px] font-bold uppercase tracking-widest mb-6">
              <i class="fa-solid fa-lock"></i> Restricted Access
            </div>
            <div class="security-scene relative mb-6">
              <div class="sec-orbit"></div>
              <div class="security-cube" title="Hover to pause">
                <div class="sec-face sec-front">
                  <i class="fa-solid fa-shield-halved text-4xl text-emerald-400 mb-2"></i>
                  <span class="text-xs font-bold text-white tracking-widest uppercase">OPS CONSOLE</span>
                  <span class="text-[10px] text-emerald-300 mt-1">Level 3 Auth</span>
                </div>
                <div class="sec-face sec-back">
                  <i class="fa-solid fa-fingerprint text-4xl text-emerald-400 mb-2"></i>
                  <span class="text-[11px] text-slate-200 uppercase tracking-widest">Authorized</span>
                </div>
                <div class="sec-face sec-right">
                  <i class="fa-solid fa-server text-3xl text-emerald-400 mb-2"></i>
                  <span class="text-[11px] text-slate-200 uppercase tracking-widest">Live Sync</span>
                </div>
                <div class="sec-face sec-left">
                  <i class="fa-solid fa-key text-3xl text-emerald-400 mb-2"></i>
                  <span class="text-[11px] text-slate-200 uppercase tracking-widest">Personnel Only</span>
                </div>
                <div class="sec-face sec-top">
                  <i class="fa-solid fa-eye text-3xl text-emerald-400"></i>
                </div>
                <div class="sec-face sec-bottom">
                  <i class="fa-solid fa-database text-3xl text-emerald-400"></i>
                </div>
              </div>
            </div>
            <h2 class="font-serif text-2xl font-bold text-white">Aurelia Operations Console</h2>
            <p class="text-xs text-slate-400 mt-2 max-w-xs leading-relaxed">
              Authorized Hotel Personnel Only. All check-ins, room pricing changes, and reservations are logged and synchronized.
            </p>
          </div>

          <!-- Right Admin Login Form -->
          <div class="lg:col-span-7 ops-panel rounded-2xl p-6 sm:p-8 shadow-2xl shadow-black/60">
            <div class="flex items-center justify-between mb-6 pb-4 border-b border-emerald-500/20">
              <div>
                <h3 class="font-serif text-2xl font-bold text-white">Staff & Admin Sign In</h3>
                <p class="text-xs text-emerald-300/80 mt-0.5">Secure gateway to hotel management & front desk</p>
              </div>
              <i class="fa-solid fa-user-shield text-2xl text-emerald-400"></i>
            </div>

            <form onsubmit="handleAdminLogin(event)" class="space-y-4">
              <div>
                <label class="block text-xs uppercase tracking-wider text-slate-300 mb-1.5 font-semibold">Access Role</label>
                <select id="admin-role-select" class="w-full rounded-xl bg-obsidian-950 border border-emerald-500/30 px-4 py-2.5 text-sm text-white focus:outline-none focus:border-emerald-400">
                  <option value="Administrator">Administrator (Full Access)</option>
                  <option value="Front Desk Staff">Front Desk Staff (Check-In / Check-Out)</option>
                </select>
              </div>
              <div>
                <label class="block text-xs uppercase tracking-wider text-slate-300 mb-1.5 font-semibold">Staff ID / Email</label>
                <input id="admin-email" type="email" required placeholder="admin@aurelia.com" class="w-full rounded-xl bg-obsidian-950 border border-emerald-500/30 px-4 py-2.5 text-sm text-white focus:outline-none focus:border-emerald-400" />
              </div>
              <div>
                <label class="block text-xs uppercase tracking-wider text-slate-300 mb-1.5 font-semibold">Security Password</label>
                <input id="admin-password" type="password" required placeholder="••••••••" class="w-full rounded-xl bg-obsidian-950 border border-emerald-500/30 px-4 py-2.5 text-sm text-white focus:outline-none focus:border-emerald-400" />
              </div>
              <button type="submit" class="w-full py-3 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-obsidian-950 font-bold text-sm transition shadow-lg shadow-emerald-500/20">
                <i class="fa-solid fa-right-to-bracket mr-1.5"></i>Enter Operations Console
              </button>
            </form>

            <div class="mt-6 pt-5 border-t border-slate-800 space-y-3">
              <button onclick="quickFillAdmin()" class="w-full p-3 rounded-xl border border-emerald-500/30 bg-obsidian-950/90 hover:border-emerald-400 text-left transition flex items-center gap-3">
                <div class="w-9 h-9 rounded-lg bg-emerald-500/15 text-emerald-300 flex items-center justify-center"><i class="fa-solid fa-bolt"></i></div>
                <div>
                  <div class="text-xs font-semibold text-white">Quick-Fill Demo Admin Credentials</div>
                  <div class="text-[11px] text-slate-400">admin@aurelia.com / admin123</div>
                </div>
              </button>
              <button onclick="switchView('guest-auth')" class="w-full py-2 text-xs text-slate-400 hover:text-gold-300 transition">
                <i class="fa-solid fa-arrow-left mr-1.5"></i>Looking to book a stay? Return to Guest Portal
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ------------------------------------------------------------
         VIEW 6: COMPLETELY SEPARATE ADMIN OPERATIONS CONSOLE
         ------------------------------------------------------------ -->
    <section id="view-admin-console" class="view-section hidden min-h-screen bg-obsidian-950">
      <!-- Dedicated Admin Top Bar -->
      <div class="sticky top-0 z-50 bg-obsidian-900/95 backdrop-blur-md border-b border-emerald-500/25">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-4">
          <div class="flex items-center gap-3">
            <div class="w-9 h-9 rounded-lg bg-emerald-500/20 border border-emerald-400/50 text-emerald-300 flex items-center justify-center">
              <i class="fa-solid fa-shield-halved"></i>
            </div>
            <div>
              <div class="text-sm font-bold text-white tracking-wide">Aurelia Operations Console</div>
              <div id="admin-console-role-label" class="text-[10px] text-emerald-400 uppercase tracking-widest">Administrator</div>
            </div>
          </div>

          <div class="hidden md:flex items-center gap-1 bg-obsidian-950 p-1 rounded-xl border border-slate-800">
            <button data-admin-tab="dashboard" onclick="switchAdminTab('dashboard')" class="admin-tab-btn px-3 py-1.5 rounded-lg text-xs font-semibold transition">Dashboard</button>
            <button data-admin-tab="desk" onclick="switchAdminTab('desk')" class="admin-tab-btn px-3 py-1.5 rounded-lg text-xs font-semibold transition">Check-In / Out</button>
            <button data-admin-tab="rooms" onclick="switchAdminTab('rooms')" class="admin-tab-btn px-3 py-1.5 rounded-lg text-xs font-semibold transition">Rooms</button>
            <button data-admin-tab="customers" onclick="switchAdminTab('customers')" class="admin-tab-btn px-3 py-1.5 rounded-lg text-xs font-semibold transition">Customers</button>
            <button data-admin-tab="reservations" onclick="switchAdminTab('reservations')" class="admin-tab-btn px-3 py-1.5 rounded-lg text-xs font-semibold transition">Reservations</button>
            <button data-admin-tab="settings" onclick="switchAdminTab('settings')" class="admin-tab-btn px-3 py-1.5 rounded-lg text-xs font-semibold transition">Hotel Info</button>
          </div>

          <div class="flex items-center gap-2">
            <button onclick="switchView('rooms')" class="px-3 py-1.5 rounded-lg border border-gold-500/35 text-gold-300 hover:bg-gold-500/10 text-xs font-medium transition">
              <i class="fa-solid fa-globe sm:mr-1"></i><span class="hidden sm:inline">View Guest Site</span>
            </button>
            <button onclick="handleLogout()" class="px-3 py-1.5 rounded-lg border border-rose-500/40 text-rose-300 hover:bg-rose-500/15 text-xs font-medium transition">
              <i class="fa-solid fa-right-from-bracket sm:mr-1"></i><span class="hidden sm:inline">Sign Out</span>
            </button>
          </div>
        </div>

        <!-- Mobile Admin Sub-nav -->
        <div class="md:hidden px-4 pb-2.5 flex gap-1.5 overflow-x-auto">
          <button onclick="switchAdminTab('dashboard')" class="px-3 py-1 rounded-lg bg-obsidian-800 text-xs text-slate-200 whitespace-nowrap">Dashboard</button>
          <button onclick="switchAdminTab('desk')" class="px-3 py-1 rounded-lg bg-obsidian-800 text-xs text-slate-200 whitespace-nowrap">Check-In/Out</button>
          <button onclick="switchAdminTab('rooms')" class="px-3 py-1 rounded-lg bg-obsidian-800 text-xs text-slate-200 whitespace-nowrap">Rooms</button>
          <button onclick="switchAdminTab('customers')" class="px-3 py-1 rounded-lg bg-obsidian-800 text-xs text-slate-200 whitespace-nowrap">Customers</button>
          <button onclick="switchAdminTab('reservations')" class="px-3 py-1 rounded-lg bg-obsidian-800 text-xs text-slate-200 whitespace-nowrap">Reservations</button>
          <button onclick="switchAdminTab('settings')" class="px-3 py-1 rounded-lg bg-obsidian-800 text-xs text-slate-200 whitespace-nowrap">Hotel Info</button>
        </div>
      </div>

      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 space-y-8">
        <!-- TAB 1: DASHBOARD (3D Rotating KPI Cubes) -->
        <div id="admin-tab-dashboard" class="admin-panel space-y-6">
          <div class="flex items-end justify-between">
            <div>
              <h2 class="font-serif text-3xl font-bold text-white">Executive Overview</h2>
              <p class="text-xs text-slate-400 mt-1">Hover any 3D metric cube to pause its rotation.</p>
            </div>
            <span class="text-xs text-emerald-400 flex items-center gap-1.5"><span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span> Live Sync Active</span>
          </div>
          <div id="admin-stats-cubes" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5"></div>
        </div>

        <!-- TAB 2: CHECK-IN & CHECK-OUT DESK -->
        <div id="admin-tab-desk" class="admin-panel hidden space-y-4">
          <h2 class="font-serif text-2xl font-bold text-white">Check-In & Check-Out Management</h2>
          <div class="ops-panel rounded-2xl overflow-hidden">
            <div class="overflow-x-auto">
              <table class="w-full text-left text-sm">
                <thead class="bg-obsidian-950 text-emerald-300 text-xs uppercase tracking-wider border-b border-emerald-500/20">
                  <tr>
                    <th class="px-5 py-4">Ref Code</th>
                    <th class="px-5 py-4">Guest</th>
                    <th class="px-5 py-4">Room</th>
                    <th class="px-5 py-4">Dates</th>
                    <th class="px-5 py-4">Status</th>
                    <th class="px-5 py-4">Timestamps</th>
                    <th class="px-5 py-4 text-right">Desk Action</th>
                  </tr>
                </thead>
                <tbody id="staff-table-body" class="divide-y divide-slate-800/80"></tbody>
              </table>
            </div>
          </div>
        </div>

        <!-- TAB 3: ROOM MANAGEMENT -->
        <div id="admin-tab-rooms" class="admin-panel hidden space-y-6">
          <div class="ops-panel rounded-2xl p-6">
            <h3 class="font-serif text-xl font-bold text-white mb-4 flex items-center gap-2"><i class="fa-solid fa-plus-circle text-emerald-400"></i>Add New Room</h3>
            <form onsubmit="handleAddRoom(event)" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-3">
              <input id="new-room-name" type="text" required placeholder="Room Title (e.g., Horizon Suite)" class="rounded-xl bg-obsidian-950 border border-slate-700 px-3.5 py-2 text-sm text-white focus:outline-none focus:border-emerald-400" />
              <select id="new-room-type" class="rounded-xl bg-obsidian-950 border border-slate-700 px-3.5 py-2 text-sm text-white focus:outline-none focus:border-emerald-400">
                <option value="Standard">Standard</option>
                <option value="Deluxe">Deluxe</option>
                <option value="Executive Suite">Executive Suite</option>
                <option value="Royal Penthouse">Royal Penthouse</option>
              </select>
              <input id="new-room-price" type="number" min="50" required placeholder="Price / Night ($)" class="rounded-xl bg-obsidian-950 border border-slate-700 px-3.5 py-2 text-sm text-white focus:outline-none focus:border-emerald-400" />
              <input id="new-room-facilities" type="text" required placeholder="Facilities (comma separated)" class="rounded-xl bg-obsidian-950 border border-slate-700 px-3.5 py-2 text-sm text-white focus:outline-none focus:border-emerald-400" />
              <input id="new-room-image" type="url" placeholder="Image URL (optional)" class="rounded-xl bg-obsidian-950 border border-slate-700 px-3.5 py-2 text-sm text-white focus:outline-none focus:border-emerald-400" />
              <input id="new-room-desc" type="text" required placeholder="Short room description" class="rounded-xl bg-obsidian-950 border border-slate-700 px-3.5 py-2 text-sm text-white focus:outline-none focus:border-emerald-400" />
              <button type="submit" class="sm:col-span-2 lg:col-span-3 py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-obsidian-950 font-bold text-sm transition">
                Add Room to Inventory
              </button>
            </form>
          </div>

          <div class="ops-panel rounded-2xl overflow-hidden">
            <div class="overflow-x-auto">
              <table class="w-full text-left text-sm">
                <thead class="bg-obsidian-950 text-emerald-300 text-xs uppercase tracking-wider">
                  <tr>
                    <th class="px-5 py-3.5">Room</th>
                    <th class="px-5 py-3.5">Type</th>
                    <th class="px-5 py-3.5">Price / Night</th>
                    <th class="px-5 py-3.5">Status</th>
                    <th class="px-5 py-3.5 text-right">Actions</th>
                  </tr>
                </thead>
                <tbody id="admin-rooms-body" class="divide-y divide-slate-800/80"></tbody>
              </table>
            </div>
          </div>
        </div>

        <!-- TAB 4: CUSTOMER MANAGEMENT -->
        <div id="admin-tab-customers" class="admin-panel hidden space-y-4">
          <h2 class="font-serif text-2xl font-bold text-white">Registered Guests & Personnel</h2>
          <div class="ops-panel rounded-2xl overflow-hidden">
            <div class="overflow-x-auto">
              <table class="w-full text-left text-sm">
                <thead class="bg-obsidian-950 text-emerald-300 text-xs uppercase tracking-wider">
                  <tr>
                    <th class="px-5 py-3.5">Name</th>
                    <th class="px-5 py-3.5">Email</th>
                    <th class="px-5 py-3.5">Phone</th>
                    <th class="px-5 py-3.5">Role</th>
                  </tr>
                </thead>
                <tbody id="admin-users-body" class="divide-y divide-slate-800/80"></tbody>
              </table>
            </div>
          </div>
        </div>

        <!-- TAB 5: RESERVATION MANAGEMENT -->
        <div id="admin-tab-reservations" class="admin-panel hidden space-y-4">
          <h2 class="font-serif text-2xl font-bold text-white">All Reservations</h2>
          <div class="ops-panel rounded-2xl overflow-hidden">
            <div class="overflow-x-auto">
              <table class="w-full text-left text-sm">
                <thead class="bg-obsidian-950 text-emerald-300 text-xs uppercase tracking-wider">
                  <tr>
                    <th class="px-5 py-3.5">Ref</th>
                    <th class="px-5 py-3.5">Guest</th>
                    <th class="px-5 py-3.5">Room</th>
                    <th class="px-5 py-3.5">Total</th>
                    <th class="px-5 py-3.5">Status</th>
                    <th class="px-5 py-3.5 text-right">Actions</th>
                  </tr>
                </thead>
                <tbody id="admin-bookings-body" class="divide-y divide-slate-800/80"></tbody>
              </table>
            </div>
          </div>
        </div>

        <!-- TAB 6: HOTEL INFORMATION SETTINGS -->
        <div id="admin-tab-settings" class="admin-panel hidden max-w-2xl">
          <div class="ops-panel rounded-2xl p-6">
            <h3 class="font-serif text-xl font-bold text-white mb-4 flex items-center gap-2"><i class="fa-solid fa-hotel text-emerald-400"></i>Hotel Information</h3>
            <form onsubmit="handleSaveHotelInfo(event)" class="space-y-4">
              <div>
                <label class="block text-xs text-slate-300 mb-1">Hotel Name</label>
                <input id="admin-hotel-name" type="text" required class="w-full rounded-xl bg-obsidian-950 border border-slate-700 px-3.5 py-2 text-sm text-white focus:outline-none focus:border-emerald-400" />
              </div>
              <div>
                <label class="block text-xs text-slate-300 mb-1">Tagline</label>
                <input id="admin-hotel-tagline" type="text" required class="w-full rounded-xl bg-obsidian-950 border border-slate-700 px-3.5 py-2 text-sm text-white focus:outline-none focus:border-emerald-400" />
              </div>
              <div class="grid sm:grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs text-slate-300 mb-1">Contact Email</label>
                  <input id="admin-hotel-email" type="email" required class="w-full rounded-xl bg-obsidian-950 border border-slate-700 px-3.5 py-2 text-sm text-white focus:outline-none focus:border-emerald-400" />
                </div>
                <div>
                  <label class="block text-xs text-slate-300 mb-1">Location</label>
                  <input id="admin-hotel-location" type="text" required class="w-full rounded-xl bg-obsidian-950 border border-slate-700 px-3.5 py-2 text-sm text-white focus:outline-none focus:border-emerald-400" />
                </div>
              </div>
              <button type="submit" class="w-full py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-obsidian-950 font-bold text-sm transition">
                Save Hotel Branding
              </button>
            </form>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- Booking Confirmation Receipt Modal -->
  <div id="confirmation-modal" class="fixed inset-0 z-[90] hidden items-center justify-center bg-black/75 backdrop-blur-sm p-4">
    <div class="glass-panel rounded-2xl max-w-md w-full p-6 sm:p-8 border border-gold-400/50 shadow-2xl shadow-gold-500/15 relative">
      <button onclick="closeModal()" class="absolute top-4 right-4 text-slate-400 hover:text-white"><i class="fa-solid fa-xmark text-xl"></i></button>
      <div class="text-center mb-6">
        <div class="w-16 h-16 rounded-full bg-gold-gradient text-navy-950 flex items-center justify-center text-3xl mx-auto mb-3 shadow-lg shadow-gold-500/30">
          <i class="fa-solid fa-check"></i>
        </div>
        <h3 class="font-serif text-2xl font-bold text-white">Reservation Confirmed</h3>
        <p class="text-xs text-gold-300 uppercase tracking-widest mt-1">Official Digital Receipt</p>
      </div>
      <div id="modal-receipt-content" class="bg-navy-950/80 rounded-xl p-4 border border-gold-500/20 space-y-2.5 text-sm mb-6"></div>
      <div class="flex gap-3">
        <button onclick="closeModal(); switchView('bookings');" class="flex-1 py-2.5 rounded-xl bg-gold-gradient text-navy-950 font-bold text-sm hover:brightness-110 transition">
          View My Bookings
        </button>
        <button onclick="closeModal()" class="px-4 py-2.5 rounded-xl border border-gold-500/30 text-slate-200 text-sm hover:bg-navy-800 transition">
          Close
        </button>
      </div>
    </div>
  </div>

  <!-- Footer -->
  <footer id="guest-footer" class="border-t border-gold-500/20 bg-navy-950/90 py-8 mt-auto">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-400">
      <div>
        <span id="footer-hotel-name" class="font-serif text-sm text-gold-gradient font-semibold">Aurelia Grand</span>
        <span class="mx-2">•</span>
        <span id="footer-hotel-location">Victoria Island, Lagos</span>
      </div>
      <div id="footer-hotel-email" class="text-slate-300">concierge@aureliagrand.com</div>
      <div>© 2026 All Rights Reserved</div>
    </div>
  </footer>

  <!-- ============================================================
       APPLICATION STATE & INTERACTIVE LOGIC
       ============================================================ -->
  <script>
    const STORAGE_KEY = 'aurelia_grand_hotel_v2';

    const defaultState = {
      hotel: {
        name: 'Aurelia Grand',
        tagline: 'Luxury Sanctuary',
        email: 'concierge@aureliagrand.com',
        location: 'Victoria Island, Lagos'
      },
      currentUser: null,
      users: [
        {
          id: 'u1',
          name: 'Amara Okafor',
          email: 'guest@aurelia.com',
          phone: '+234 803 555 0142',
          address: '14 Admiralty Way, Lekki',
          dob: '1994-06-18',
          gender: 'Female',
          password: 'guest123',
          role: 'Guest'
        },
        {
          id: 'u2',
          name: 'Daniel Adeyemi',
          email: 'admin@aurelia.com',
          phone: '+234 809 555 0199',
          address: 'Aurelia Grand HQ, Victoria Island',
          dob: '1988-02-11',
          gender: 'Male',
          password: 'admin123',
          role: 'Administrator'
        }
      ],
      rooms: [
        {
          id: 'r1',
          name: 'Oceanfront Deluxe King',
          type: 'Deluxe',
          price: 260,
          available: true,
          facilities: ['Ocean View', 'King Bed', 'High-Speed WiFi', 'Smart TV', 'Rainfall Shower'],
          description: 'Wake up to golden coastal light in our plush deluxe sanctuary featuring acoustic comfort and marble finishes.',
          image: 'https://placehold.co/600x400/111936/e8c45a?text=Oceanfront+Deluxe'
        },
        {
          id: 'r2',
          name: 'Sovereign Executive Suite',
          type: 'Executive Suite',
          price: 420,
          available: true,
          facilities: ['Private Lounge', 'Mini Bar', 'Balcony', 'King Bed', 'Breakfast Included'],
          description: 'Designed for discerning travelers with an expansive living parlor, executive workspace, and curated bar.',
          image: 'https://placehold.co/600x400/1a254d/f5dc8f?text=Executive+Suite'
        },
        {
          id: 'r3',
          name: 'Aurelia Royal Penthouse',
          type: 'Royal Penthouse',
          price: 890,
          available: true,
          facilities: ['Private Pool', 'Butler Service', 'Panoramic View', 'Jacuzzi', 'VIP Transfer'],
          description: 'The pinnacle of hospitality spanning the entire top floor with private plunge pool and dedicated butler.',
          image: 'https://placehold.co/600x400/0a0f1f/d4af37?text=Royal+Penthouse'
        },
        {
          id: 'r4',
          name: 'Velvet Garden Standard',
          type: 'Standard',
          price: 175,
          available: false,
          facilities: ['Queen Bed', 'Garden View', 'WiFi', 'Espresso Machine'],
          description: 'Tranquil courtyard retreat with warm brass accents, blackout drapery, and artisanal bath amenities.',
          image: 'https://placehold.co/600x400/162040/e8c45a?text=Garden+Standard'
        },
        {
          id: 'r5',
          name: 'Celestial Terrace Suite',
          type: 'Executive Suite',
          price: 480,
          available: true,
          facilities: ['Sky Terrace', 'Soaking Tub', 'WiFi', 'Dining Area', 'Spa Access'],
          description: 'Elevated living featuring a wrap-around twilight terrace, freestanding soaking tub, and complimentary spa entry.',
          image: 'https://placehold.co/600x400/0f172a/f5dc8f?text=Celestial+Terrace'
        },
        {
          id: 'r6',
          name: 'Gilded Horizon Deluxe',
          type: 'Deluxe',
          price: 295,
          available: true,
          facilities: ['City Skyline', 'King Bed', 'Sound System', 'Work Desk', 'WiFi'],
          description: 'Refined metropolitan comfort paired with floor-to-ceiling skyline views and bespoke acoustic warmth.',
          image: 'https://placehold.co/600x400/1e293b/d4af37?text=Gilded+Horizon'
        }
      ],
      bookings: [
        {
          ref: 'HTL-2026-4821',
          userId: 'u1',
          guestName: 'Amara Okafor',
          roomId: 'r4',
          roomName: 'Velvet Garden Standard',
          checkIn: '2026-12-20',
          checkOut: '2026-12-23',
          nights: 3,
          total: 525,
          status: 'Checked In',
          checkedInAt: '2026-12-20 14:15',
          checkedOutAt: null
        }
      ]
    };

    function loadState() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        if (saved) return JSON.parse(saved);
      } catch (e) {}
      return JSON.parse(JSON.stringify(defaultState));
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {}
    }

    const state = loadState();

    function initDates() {
      const today = new Date();
      const tomorrow = new Date(today);
      tomorrow.setDate(tomorrow.getDate() + 2);
      document.getElementById('search-checkin').value = today.toISOString().split('T')[0];
      document.getElementById('search-checkout').value = tomorrow.toISOString().split('T')[0];
    }

    function showToast(message, type = 'success') {
      const container = document.getElementById('toast-container');
      const colors = {
        success: 'border-emerald-400/50 bg-emerald-950/90 text-emerald-100',
        info: 'border-gold-400/50 bg-navy-900/95 text-gold-200',
        error: 'border-rose-400/50 bg-rose-950/90 text-rose-100'
      };
      const icons = {
        success: 'fa-circle-check text-emerald-400',
        info: 'fa-sparkles text-gold-400',
        error: 'fa-circle-exclamation text-rose-400'
      };
      const el = document.createElement('div');
      el.className = `pointer-events-auto flex items-center gap-3 px-4 py-3 rounded-xl border shadow-xl backdrop-blur-md text-sm transition-all duration-300 ${colors[type]}`;
      el.innerHTML = `<i class="fa-solid ${icons[type]}"></i><span>${message}</span>`;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transform = 'translateX(20px)';
        setTimeout(() => el.remove(), 300);
      }, 3200);
    }

    // View Routing (completely separates Guest Storefront vs Admin Operations Console)
    function switchView(viewName) {
      const isAdminConsole = viewName === 'admin-console';
      document.getElementById('guest-header').classList.toggle('hidden', isAdminConsole);
      document.getElementById('guest-footer').classList.toggle('hidden', isAdminConsole);

      document.querySelectorAll('.view-section').forEach(sec => sec.classList.add('hidden'));
      const target = document.getElementById(`view-${viewName}`);
      if (target) target.classList.remove('hidden');

      document.querySelectorAll('.nav-btn').forEach(btn => {
        if (btn.dataset.nav === viewName) {
          btn.className = 'nav-btn px-3.5 py-2 rounded-lg text-sm font-semibold bg-gold-gradient text-navy-950 shadow-md transition';
        } else {
          btn.className = 'nav-btn px-3.5 py-2 rounded-lg text-sm font-medium text-slate-300 hover:text-gold-300 hover:bg-navy-800/70 transition';
        }
      });

      if (viewName === 'rooms') renderRooms();
      if (viewName === 'bookings') renderBookings();
      if (viewName === 'profile') renderProfile();
      if (viewName === 'admin-console') {
        renderAdminConsole();
        switchAdminTab('dashboard');
      }
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function openGuestAuth(tab = 'login') {
      switchView('guest-auth');
      switchGuestAuthTab(tab);
    }

    function openAdminPortalEntry() {
      if (state.currentUser && state.currentUser.role !== 'Guest') {
        switchView('admin-console');
      } else {
        switchView('admin-login');
      }
    }

    function toggleMobileMenu() {
      document.getElementById('mobile-menu').classList.toggle('hidden');
    }

    function syncHotelBranding() {
      document.getElementById('header-hotel-name').textContent = state.hotel.name;
      document.getElementById('header-hotel-tagline').textContent = state.hotel.tagline;
      document.getElementById('hero-hotel-name').textContent = state.hotel.name;
      document.getElementById('footer-hotel-name').textContent = state.hotel.name;
      document.getElementById('footer-hotel-location').textContent = state.hotel.location;
      document.getElementById('footer-hotel-email').textContent = state.hotel.email;

      document.getElementById('admin-hotel-name').value = state.hotel.name;
      document.getElementById('admin-hotel-tagline').value = state.hotel.tagline;
      document.getElementById('admin-hotel-email').value = state.hotel.email;
      document.getElementById('admin-hotel-location').value = state.hotel.location;
    }

    function updateHeaderAuth() {
      const badge = document.getElementById('guest-user-badge');
      const badgeText = document.getElementById('guest-badge-text');
      const loginBtn = document.getElementById('guest-login-btn');
      const regBtn = document.getElementById('guest-register-btn');
      const logoutBtn = document.getElementById('guest-logout-btn');

      if (state.currentUser) {
        badge.classList.remove('hidden');
        badgeText.textContent = `${state.currentUser.name.split(' ')[0]} (${state.currentUser.role})`;
        loginBtn.classList.add('hidden');
        regBtn.classList.add('hidden');
        logoutBtn.classList.remove('hidden');
      } else {
        badge.classList.add('hidden');
        loginBtn.classList.remove('hidden');
        regBtn.classList.remove('hidden');
        logoutBtn.classList.add('hidden');
      }
    }

    // Guest Auth Tabs & Quick Fill
    function switchGuestAuthTab(tab) {
      const isLogin = tab === 'login';
      document.getElementById('guest-login-form').classList.toggle('hidden', !isLogin);
      document.getElementById('guest-register-form').classList.toggle('hidden', isLogin);
      document.getElementById('guest-tab-login').className = isLogin
        ? 'flex-1 py-2.5 rounded-lg text-sm font-semibold bg-gold-gradient text-navy-950 transition'
        : 'flex-1 py-2.5 rounded-lg text-sm font-semibold text-slate-300 hover:text-white transition';
      document.getElementById('guest-tab-register').className = !isLogin
        ? 'flex-1 py-2.5 rounded-lg text-sm font-semibold bg-gold-gradient text-navy-950 transition'
        : 'flex-1 py-2.5 rounded-lg text-sm font-semibold text-slate-300 hover:text-white transition';
    }

    function quickFillGuest() {
      switchGuestAuthTab('login');
      document.getElementById('guest-email').value = 'guest@aurelia.com';
      document.getElementById('guest-password').value = 'guest123';
      showToast('Filled Guest Demo credentials.', 'info');
    }

    function quickFillAdmin() {
      document.getElementById('admin-email').value = 'admin@aurelia.com';
      document.getElementById('admin-password').value = 'admin123';
      showToast('Filled Demo Admin credentials.', 'info');
    }

    function handleGuestLogin(e) {
      e.preventDefault();
      const email = document.getElementById('guest-email').value.trim().toLowerCase();
      const password = document.getElementById('guest-password').value;
      const user = state.users.find(u => u.email.toLowerCase() === email && u.password === password);
      if (!user) {
        showToast('Invalid guest email or password.', 'error');
        return;
      }
      state.currentUser = user;
      saveState();
      updateHeaderAuth();
      showToast(`Welcome back, ${user.name}!`);
      switchView('rooms');
    }

    function handleAdminLogin(e) {
      e.preventDefault();
      const email = document.getElementById('admin-email').value.trim().toLowerCase();
      const password = document.getElementById('admin-password').value;
      const selectedRole = document.getElementById('admin-role-select').value;
      const user = state.users.find(u => u.email.toLowerCase() === email && u.password === password);
      if (!user || user.role === 'Guest') {
        showToast('Unauthorized credentials for Admin & Staff Portal.', 'error');
        return;
      }
      state.currentUser = { ...user, activeRole: selectedRole };
      saveState();
      updateHeaderAuth();
      showToast(`Authenticated as ${selectedRole}`);
      switchView('admin-console');
    }

    function handleRegister(e) {
      e.preventDefault();
      const first = document.getElementById('reg-first').value.trim();
      const middle = document.getElementById('reg-middle').value.trim();
      const last = document.getElementById('reg-last').value.trim();
      const email = document.getElementById('reg-email').value.trim().toLowerCase();
      if (state.users.some(u => u.email.toLowerCase() === email)) {
        showToast('An account with that email already exists.', 'error');
        return;
      }
      const newUser = {
        id: 'u' + Date.now(),
        name: [first, middle, last].filter(Boolean).join(' '),
        email,
        phone: document.getElementById('reg-phone').value.trim(),
        dob: document.getElementById('reg-dob').value,
        gender: document.getElementById('reg-gender').value,
        address: document.getElementById('reg-address').value.trim(),
        password: document.getElementById('reg-password').value,
        role: 'Guest'
      };
      state.users.push(newUser);
      state.currentUser = newUser;
      saveState();
      updateHeaderAuth();
      e.target.reset();
      showToast(`Welcome to Aurelia Grand, ${newUser.name}!`);
      switchView('rooms');
    }

    function handleLogout() {
      state.currentUser = null;
      saveState();
      updateHeaderAuth();
      showToast('Signed out successfully.', 'info');
      switchView('rooms');
    }

    // Profile Update
    function renderProfile() {
      const prompt = document.getElementById('profile-guest-prompt');
      const form = document.getElementById('profile-form');
      if (!state.currentUser) {
        prompt.classList.remove('hidden');
        form.classList.add('hidden');
        return;
      }
      prompt.classList.add('hidden');
      form.classList.remove('hidden');
      document.getElementById('prof-name').value = state.currentUser.name;
      document.getElementById('prof-email').value = state.currentUser.email;
      document.getElementById('prof-phone').value = state.currentUser.phone || '';
      document.getElementById('prof-role').value = state.currentUser.role;
      document.getElementById('prof-address').value = state.currentUser.address || '';
    }

    function handleUpdateProfile(e) {
      e.preventDefault();
      if (!state.currentUser) return;
      state.currentUser.name = document.getElementById('prof-name').value.trim();
      state.currentUser.email = document.getElementById('prof-email').value.trim();
      state.currentUser.phone = document.getElementById('prof-phone').value.trim();
      state.currentUser.address = document.getElementById('prof-address').value.trim();
      const idx = state.users.findIndex(u => u.id === state.currentUser.id);
      if (idx > -1) state.users[idx] = { ...state.users[idx], ...state.currentUser };
      saveState();
      updateHeaderAuth();
      showToast('Profile updated successfully!');
    }

    // Rooms Grid (3D Flip Cards)
    function renderRooms() {
      const filterType = document.getElementById('search-type').value;
      const grid = document.getElementById('rooms-grid');
      const filtered = state.rooms.filter(r => filterType === 'ALL' || r.type === filterType);
      document.getElementById('room-count-badge').textContent = `${filtered.length} Room${filtered.length === 1 ? '' : 's'} Shown`;

      grid.innerHTML = filtered.map(room => {
        const badgeClass = room.available
          ? 'bg-emerald-500/20 text-emerald-300 border-emerald-400/40'
          : 'bg-rose-500/20 text-rose-300 border-rose-400/40';
        const badgeText = room.available ? 'Available' : 'Booked';
        const facilitiesHtml = room.facilities.map(f =>
          `<span class="px-2.5 py-1 rounded-lg bg-navy-900 border border-gold-500/20 text-[11px] text-slate-200"><i class="fa-solid fa-check text-gold-400 mr-1"></i>${f}</span>`
        ).join('');

        return `
          <div class="room-card-scene" onclick="this.classList.toggle('is-flipped')">
            <div class="room-card-inner">
              <div class="room-card-face glass-panel flex flex-col justify-between shadow-xl shadow-black/40">
                <div>
                  <div class="relative h-52 overflow-hidden">
                    <img src="${room.image}" alt="${room.name}" class="w-full h-full object-cover" onerror="this.src='https://placehold.co/600x400/111936/e8c45a?text=Luxury+Room'" />
                    <div class="absolute inset-0 bg-gradient-to-t from-navy-950 via-transparent to-transparent"></div>
                    <span class="absolute top-3.5 left-3.5 px-3 py-1 rounded-full text-[11px] font-semibold uppercase tracking-wider bg-navy-950/80 border border-gold-500/30 text-gold-300">${room.type}</span>
                    <span class="absolute top-3.5 right-3.5 px-3 py-1 rounded-full text-[11px] font-semibold border ${badgeClass}">${badgeText}</span>
                  </div>
                  <div class="p-5">
                    <h4 class="font-serif text-xl font-bold text-white leading-snug">${room.name}</h4>
                    <p class="text-xs text-slate-400 mt-1.5 line-clamp-2">${room.description}</p>
                  </div>
                </div>
                <div class="px-5 pb-5 pt-2 flex items-center justify-between border-t border-gold-500/15">
                  <div>
                    <span class="text-2xl font-bold text-gold-gradient">$${room.price}</span>
                    <span class="text-xs text-slate-400">/ night</span>
                  </div>
                  <span class="text-[11px] text-gold-300 font-medium"><i class="fa-solid fa-rotate mr-1"></i>Flip for details</span>
                </div>
              </div>

              <div class="room-card-face room-card-back glass-panel p-6 flex flex-col justify-between border border-gold-400/45 shadow-2xl shadow-gold-500/10">
                <div>
                  <div class="flex items-start justify-between gap-2 mb-3">
                    <div>
                      <span class="text-[10px] uppercase tracking-widest text-gold-300 font-semibold">${room.type}</span>
                      <h4 class="font-serif text-xl font-bold text-white">${room.name}</h4>
                    </div>
                    <span class="px-2.5 py-1 rounded-full text-[10px] font-semibold border ${badgeClass}">${badgeText}</span>
                  </div>
                  <p class="text-xs text-slate-300 leading-relaxed mb-4">${room.description}</p>
                  <div class="mb-3">
                    <div class="text-[11px] uppercase tracking-wider text-gold-300 font-semibold mb-2">Included Facilities</div>
                    <div class="flex flex-wrap gap-1.5">${facilitiesHtml}</div>
                  </div>
                </div>
                <div class="pt-4 border-t border-gold-500/20">
                  <div class="flex items-center justify-between mb-3">
                    <span class="text-xs text-slate-400">Rate per night</span>
                    <span class="text-xl font-bold text-gold-gradient">$${room.price}</span>
                  </div>
                  ${room.available
                    ? `<button onclick="event.stopPropagation(); bookRoom('${room.id}')" class="w-full py-2.5 rounded-xl bg-gold-gradient text-navy-950 font-bold text-sm hover:brightness-110 transition shadow-lg shadow-gold-500/20"><i class="fa-solid fa-calendar-check mr-1.5"></i>Reserve Now</button>`
                    : `<button disabled class="w-full py-2.5 rounded-xl bg-slate-800 text-slate-400 font-semibold text-sm cursor-not-allowed">Currently Unavailable</button>`
                  }
                </div>
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    function bookRoom(roomId) {
      if (!state.currentUser) {
        showToast('Please sign in through the Guest Portal to reserve a room.', 'info');
        openGuestAuth('login');
        return;
      }
      const room = state.rooms.find(r => r.id === roomId);
      if (!room || !room.available) return;

      const checkIn = document.getElementById('search-checkin').value;
      const checkOut = document.getElementById('search-checkout').value;
      const nights = Math.max(1, Math.round((new Date(checkOut) - new Date(checkIn)) / (1000 * 60 * 60 * 24)) || 1);
      const total = nights * room.price;
      const ref = `HTL-2026-${Math.floor(1000 + Math.random() * 9000)}`;

      room.available = false;
      const booking = {
        ref,
        userId: state.currentUser.id,
        guestName: state.currentUser.name,
        roomId: room.id,
        roomName: room.name,
        checkIn,
        checkOut,
        nights,
        total,
        status: 'Confirmed',
        checkedInAt: null,
        checkedOutAt: null
      };
      state.bookings.unshift(booking);
      saveState();

      document.getElementById('modal-receipt-content').innerHTML = `
        <div class="flex justify-between"><span class="text-slate-400">Reference Code</span><span class="font-mono font-bold text-gold-300">${booking.ref}</span></div>
        <div class="flex justify-between"><span class="text-slate-400">Guest Name</span><span class="text-white font-medium">${booking.guestName}</span></div>
        <div class="flex justify-between"><span class="text-slate-400">Room</span><span class="text-white font-medium">${booking.roomName}</span></div>
        <div class="flex justify-between"><span class="text-slate-400">Check-In</span><span class="text-slate-200">${booking.checkIn}</span></div>
        <div class="flex justify-between"><span class="text-slate-400">Check-Out</span><span class="text-slate-200">${booking.checkOut} (${booking.nights} night${booking.nights > 1 ? 's' : ''})</span></div>
        <div class="border-t border-gold-500/20 pt-2.5 flex justify-between text-base"><span class="text-slate-300 font-semibold">Total Amount</span><span class="font-bold text-gold-gradient">$${booking.total.toLocaleString()}</span></div>
      `;
      const modal = document.getElementById('confirmation-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');

      renderRooms();
      showToast(`Confirmed! Reference ${ref}`);
    }

    function closeModal() {
      const modal = document.getElementById('confirmation-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function statusBadge(status) {
      const map = {
        'Confirmed': 'bg-sky-500/20 text-sky-300 border-sky-400/40',
        'Checked In': 'bg-emerald-500/20 text-emerald-300 border-emerald-400/40',
        'Checked Out': 'bg-slate-500/20 text-slate-300 border-slate-400/40',
        'Cancelled': 'bg-rose-500/20 text-rose-300 border-rose-400/40'
      };
      return `<span class="px-2.5 py-1 rounded-full text-[11px] font-semibold border ${map[status] || map['Confirmed']}">${status}</span>`;
    }

    function renderBookings() {
      const list = document.getElementById('bookings-list');
      const items = state.currentUser && state.currentUser.role === 'Guest'
        ? state.bookings.filter(b => b.userId === state.currentUser.id)
        : state.bookings;

      if (!items.length) {
        list.innerHTML = `<div class="glass-panel rounded-2xl p-10 text-center text-slate-400"><i class="fa-solid fa-calendar-xmark text-3xl text-gold-400 mb-3"></i><p>No reservations found yet.</p></div>`;
        return;
      }

      list.innerHTML = items.map(b => `
        <div class="glass-panel rounded-2xl p-5 flex flex-col md:flex-row md:items-center justify-between gap-4">
          <div class="space-y-1">
            <div class="flex flex-wrap items-center gap-2.5">
              <span class="font-mono text-xs font-bold text-gold-300 bg-navy-950 px-2.5 py-1 rounded-lg border border-gold-500/25">${b.ref}</span>
              ${statusBadge(b.status)}
            </div>
            <h4 class="font-serif text-xl font-bold text-white">${b.roomName}</h4>
            <p class="text-xs text-slate-400"><i class="fa-solid fa-user mr-1"></i>${b.guestName} • <i class="fa-regular fa-calendar mx-1"></i>${b.checkIn} → ${b.checkOut} (${b.nights} nights)</p>
          </div>
          <div class="flex items-center gap-4">
            <div class="text-right">
              <div class="text-xs text-slate-400">Total</div>
              <div class="text-xl font-bold text-gold-gradient">$${b.total.toLocaleString()}</div>
            </div>
            ${b.status === 'Confirmed'
              ? `<button onclick="cancelBooking('${b.ref}')" class="px-4 py-2 rounded-xl border border-rose-500/40 text-rose-300 hover:bg-rose-500/15 text-xs font-semibold transition"><i class="fa-solid fa-ban mr-1"></i>Cancel</button>`
              : ''
            }
          </div>
        </div>
      `).join('');
    }

    function cancelBooking(ref) {
      const booking = state.bookings.find(b => b.ref === ref);
      if (!booking) return;
      booking.status = 'Cancelled';
      const room = state.rooms.find(r => r.id === booking.roomId);
      if (room) room.available = true;
      saveState();
      showToast(`Booking ${ref} cancelled. Room is now Available again.`, 'info');
      renderBookings();
      renderRooms();
      renderAdminConsole();
    }

    // Admin Operations Console Tabs
    function switchAdminTab(tab) {
      document.querySelectorAll('.admin-panel').forEach(p => p.classList.add('hidden'));
      const target = document.getElementById(`admin-tab-${tab}`);
      if (target) target.classList.remove('hidden');

      document.querySelectorAll('.admin-tab-btn').forEach(btn => {
        if (btn.dataset.adminTab === tab) {
          btn.className = 'admin-tab-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-emerald-500 text-obsidian-950 transition';
        } else {
          btn.className = 'admin-tab-btn px-3 py-1.5 rounded-lg text-xs font-medium text-slate-300 hover:text-emerald-300 transition';
        }
      });
    }

    function renderAdminConsole() {
      syncHotelBranding();
      const roleLabel = (state.currentUser && (state.currentUser.activeRole || state.currentUser.role)) || 'Administrator';
      document.getElementById('admin-console-role-label').textContent = roleLabel;

      const totalRooms = state.rooms.length;
      const activeBookings = state.bookings.filter(b => b.status === 'Confirmed' || b.status === 'Checked In').length;
      const checkedInCount = state.bookings.filter(b => b.status === 'Checked In').length;
      const revenue = state.bookings.filter(b => b.status !== 'Cancelled').reduce((sum, b) => sum + b.total, 0);

      const cubesData = [
        { label: 'Total Rooms', value: totalRooms, icon: 'fa-bed', sub: 'Luxury Inventory', delay: '' },
        { label: 'Active Bookings', value: activeBookings, icon: 'fa-calendar-check', sub: 'Live Reservations', delay: 'stat-cube-delay-1' },
        { label: 'Checked-In Guests', value: checkedInCount, icon: 'fa-key', sub: 'Currently In-House', delay: 'stat-cube-delay-2' },
        { label: 'Total Revenue', value: `$${revenue.toLocaleString()}`, icon: 'fa-coins', sub: 'Confirmed Volume', delay: 'stat-cube-delay-3' }
      ];

      document.getElementById('admin-stats-cubes').innerHTML = cubesData.map(c => `
        <div class="stat-cube-scene">
          <div class="stat-cube ${c.delay}">
            <div class="stat-face stat-face-1">
              <div class="text-[10px] uppercase tracking-widest text-emerald-300 font-semibold">${c.label}</div>
              <div class="text-2xl font-bold text-white mt-0.5">${c.value}</div>
            </div>
            <div class="stat-face stat-face-2">
              <i class="fa-solid ${c.icon} text-2xl text-emerald-400 mb-1"></i>
              <div class="text-xs text-slate-300">${c.sub}</div>
            </div>
            <div class="stat-face stat-face-3">
              <div class="text-[10px] uppercase tracking-widest text-emerald-300 font-semibold">Live Metric</div>
              <div class="text-2xl font-bold text-emerald-300 mt-0.5">${c.value}</div>
            </div>
            <div class="stat-face stat-face-4">
              <div class="text-xs font-semibold text-white">${c.label}</div>
              <div class="text-[11px] text-emerald-400 mt-1"><i class="fa-solid fa-signal mr-1"></i>Synced</div>
            </div>
          </div>
        </div>
      `).join('');

      document.getElementById('staff-table-body').innerHTML = state.bookings.map(b => `
        <tr class="hover:bg-obsidian-800/50 transition">
          <td class="px-5 py-4 font-mono text-xs text-emerald-300 font-semibold">${b.ref}</td>
          <td class="px-5 py-4 text-white font-medium">${b.guestName}</td>
          <td class="px-5 py-4 text-slate-300">${b.roomName}</td>
          <td class="px-5 py-4 text-xs text-slate-400">${b.checkIn}<br/>to ${b.checkOut}</td>
          <td class="px-5 py-4">${statusBadge(b.status)}</td>
          <td class="px-5 py-4 text-[11px] text-slate-400"><div>In: ${b.checkedInAt || '—'}</div><div>Out: ${b.checkedOutAt || '—'}</div></td>
          <td class="px-5 py-4 text-right space-x-2 whitespace-nowrap">
            ${b.status === 'Confirmed' ? `<button onclick="staffAction('${b.ref}', 'checkin')" class="px-3 py-1.5 rounded-lg bg-emerald-500/20 border border-emerald-400/40 text-emerald-300 text-xs font-semibold hover:bg-emerald-500/30 transition">Check In</button>` : ''}
            ${b.status === 'Checked In' ? `<button onclick="staffAction('${b.ref}', 'checkout')" class="px-3 py-1.5 rounded-lg bg-sky-500/20 border border-sky-400/40 text-sky-300 text-xs font-semibold hover:bg-sky-500/30 transition">Check Out</button>` : ''}
            ${b.status === 'Checked Out' || b.status === 'Cancelled' ? `<span class="text-xs text-slate-500">Completed</span>` : ''}
          </td>
        </tr>
      `).join('');

      document.getElementById('admin-rooms-body').innerHTML = state.rooms.map(r => `
        <tr class="hover:bg-obsidian-800/50 transition">
          <td class="px-5 py-3.5 text-white font-medium">${r.name}</td>
          <td class="px-5 py-3.5 text-slate-300 text-xs">${r.type}</td>
          <td class="px-5 py-3.5">
            <input type="number" min="50" value="${r.price}" onchange="updateRoomPrice('${r.id}', this.value)" class="w-24 rounded-lg bg-obsidian-950 border border-slate-700 px-2.5 py-1 text-xs text-emerald-300 font-semibold focus:outline-none focus:border-emerald-400" />
          </td>
          <td class="px-5 py-3.5">
            <button onclick="toggleRoomAvailability('${r.id}')" class="px-2.5 py-1 rounded-full text-[11px] font-semibold border ${r.available ? 'bg-emerald-500/20 text-emerald-300 border-emerald-400/40' : 'bg-rose-500/20 text-rose-300 border-rose-400/40'}">${r.available ? 'Available' : 'Booked'}</button>
          </td>
          <td class="px-5 py-3.5 text-right">
            <button onclick="deleteRoom('${r.id}')" class="text-rose-400 hover:text-rose-300 text-xs font-medium"><i class="fa-solid fa-trash mr-1"></i>Delete</button>
          </td>
        </tr>
      `).join('');

      document.getElementById('admin-users-body').innerHTML = state.users.map(u => `
        <tr>
          <td class="px-5 py-3 text-white font-medium">${u.name}</td>
          <td class="px-5 py-3 text-slate-400 text-xs">${u.email}</td>
          <td class="px-5 py-3 text-slate-400 text-xs">${u.phone || '—'}</td>
          <td class="px-5 py-3"><span class="text-[11px] px-2 py-0.5 rounded bg-obsidian-950 border border-emerald-500/30 text-emerald-300">${u.role}</span></td>
        </tr>
      `).join('');

      document.getElementById('admin-bookings-body').innerHTML = state.bookings.map(b => `
        <tr>
          <td class="px-5 py-3 font-mono text-xs text-emerald-300">${b.ref}</td>
          <td class="px-5 py-3 text-white text-xs">${b.guestName}</td>
          <td class="px-5 py-3 text-slate-300 text-xs">${b.roomName}</td>
          <td class="px-5 py-3 text-emerald-300 font-semibold text-xs">$${b.total}</td>
          <td class="px-5 py-3">${statusBadge(b.status)}</td>
          <td class="px-5 py-3 text-right">
            ${b.status === 'Confirmed' ? `<button onclick="cancelBooking('${b.ref}')" class="text-xs text-rose-400 hover:text-rose-300">Cancel</button>` : '<span class="text-xs text-slate-500">—</span>'}
          </td>
        </tr>
      `).join('');
    }

    function staffAction(ref, action) {
      const b = state.bookings.find(x => x.ref === ref);
      if (!b) return;
      const stamp = new Date().toLocaleString([], { dateStyle: 'short', timeStyle: 'short' });
      if (action === 'checkin') {
        b.status = 'Checked In';
        b.checkedInAt = stamp;
        showToast(`${b.guestName} checked in successfully!`);
      } else {
        b.status = 'Checked Out';
        b.checkedOutAt = stamp;
        const room = state.rooms.find(r => r.id === b.roomId);
        if (room) room.available = true;
        showToast(`${b.guestName} checked out. Room released.`, 'info');
      }
      saveState();
      renderAdminConsole();
    }

    function handleSaveHotelInfo(e) {
      e.preventDefault();
      state.hotel.name = document.getElementById('admin-hotel-name').value.trim();
      state.hotel.tagline = document.getElementById('admin-hotel-tagline').value.trim();
      state.hotel.email = document.getElementById('admin-hotel-email').value.trim();
      state.hotel.location = document.getElementById('admin-hotel-location').value.trim();
      saveState();
      syncHotelBranding();
      showToast('Hotel information updated globally!');
    }

    function handleAddRoom(e) {
      e.preventDefault();
      const name = document.getElementById('new-room-name').value.trim();
      const type = document.getElementById('new-room-type').value;
      const price = Number(document.getElementById('new-room-price').value);
      const facilities = document.getElementById('new-room-facilities').value.split(',').map(s => s.trim()).filter(Boolean);
      const imgUrl = document.getElementById('new-room-image').value.trim();
      const description = document.getElementById('new-room-desc').value.trim();
      state.rooms.unshift({
        id: 'r' + Date.now(),
        name,
        type,
        price,
        available: true,
        facilities,
        description,
        image: imgUrl || `https://placehold.co/600x400/111936/e8c45a?text=${encodeURIComponent(name)}`
      });
      saveState();
      e.target.reset();
      renderAdminConsole();
      showToast(`Added "${name}" to room inventory!`);
    }

    function updateRoomPrice(id, val) {
      const r = state.rooms.find(x => x.id === id);
      if (!r) return;
      r.price = Math.max(50, Number(val) || r.price);
      saveState();
      showToast(`Updated ${r.name} rate to $${r.price}/night.`);
    }

    function toggleRoomAvailability(id) {
      const r = state.rooms.find(x => x.id === id);
      if (!r) return;
      r.available = !r.available;
      saveState();
      renderAdminConsole();
      showToast(`${r.name} marked as ${r.available ? 'Available' : 'Booked'}.`, 'info');
    }

    function deleteRoom(id) {
      state.rooms = state.rooms.filter(x => x.id !== id);
      saveState();
      renderAdminConsole();
      showToast('Room removed from inventory.', 'info');
    }

    window.addEventListener('DOMContentLoaded', () => {
      initDates();
      syncHotelBranding();
      updateHeaderAuth();
      switchView('rooms');
    });
  </script>
</body>
</html>
