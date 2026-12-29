<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>BIS | Pidilite Industries Ltd. — Gate Entry System</title>

  <!-- Google Fonts: Inter & Noto Sans Devanagari for crisp EN/HI rendering -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+Devanagari:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            bisNavy: '#0F2A4A',
            bisNavyDark: '#091A30',
            pidiliteBlue: '#0077C8',
            pidiliteDark: '#005A99',
            safetyAmber: '#F59E0B',
            safetyAmberDark: '#D97706',
          },
          fontFamily: {
            sans: ['Inter', 'Noto Sans Devanagari', 'system-ui', 'sans-serif'],
          }
        }
      }
    };
  </script>

  <!-- FontAwesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <!-- jsPDF & jsPDF-AutoTable for PDF Reports -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.8.2/jspdf.plugin.autotable.min.js"></script>

  <!-- QRCode.js for Digital Visitor Gate Pass -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>

  <style>
    body {
      font-family: 'Inter', 'Noto Sans Devanagari', system-ui, sans-serif;
      background-color: #F1F5F9;
      -webkit-tap-highlight-color: transparent;
    }
    /* Hide scrollbars on horizontal pill bars */
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

    /* Custom subtle animations */
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-in { animation: fadeIn 0.2s ease-out forwards; }

    /* Print styling for Visitor Gate Pass */
    @media print {
      body * { visibility: hidden; }
      #printablePassArea, #printablePassArea * { visibility: visible; }
      #printablePassArea {
        position: fixed;
        left: 50%;
        top: 20px;
        transform: translateX(-50%);
        width: 360px !important;
        box-shadow: none !important;
        border: 2px solid #0F2A4A !important;
      }
      .no-print { display: none !important; }
    }

    /* Bottom nav safe area padding on mobile */
    .pb-mobile-nav { padding-bottom: 5.5rem; }
    @media (min-width: 768px) {
      .pb-mobile-nav { padding-bottom: 2rem; }
    }
  </style>
</head>
<body class="text-slate-800 min-h-screen flex flex-col">

  <!-- ==================== HEADER ==================== -->
  <header class="bg-bisNavy text-white shadow-lg sticky top-0 z-40">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 py-2.5">
      <div class="flex items-center justify-between gap-2">
        <!-- Brand Logo & Titles -->
        <div class="flex items-center gap-2.5 min-w-0">
          <!-- BIS Shield SVG Logo -->
          <div class="flex-shrink-0 w-10 h-10 sm:w-11 sm:h-11 bg-white rounded-xl p-1 flex items-center justify-center shadow-md border-2 border-safetyAmber">
            <svg viewBox="0 0 64 64" class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
              <path d="M32 4L8 14v16c0 15.5 10.2 26.8 24 30 13.8-3.2 24-14.5 24-30V14L32 4z" fill="#0F2A4A" stroke="#0077C8" stroke-width="3"/>
              <path d="M32 9L13 17v13c0 12.2 7.8 21.4 19 24.4 11.2-3 19-12.2 19-24.4V17L32 9z" fill="#0077C8" opacity="0.2"/>
              <text x="32" y="38" text-anchor="middle" fill="#F59E0B" font-family="Inter, Arial, sans-serif" font-weight="900" font-size="18" letter-spacing="0.5">BIS</text>
              <path d="M22 45h20" stroke="#FFFFFF" stroke-width="2" stroke-linecap="round"/>
            </svg>
          </div>

          <div class="min-w-0">
            <h1 class="text-sm sm:text-base font-extrabold tracking-tight leading-tight truncate">
              Bombay Integrated Security <span class="hidden sm:inline text-safetyAmber font-semibold">(India) Ltd.</span>
            </h1>
            <div class="flex items-center gap-1.5 mt-0.5 flex-wrap">
              <span class="inline-flex items-center gap-1 bg-pidiliteBlue text-white text-[10px] sm:text-xs font-semibold px-2 py-0.5 rounded-md truncate max-w-[200px] sm:max-w-none">
                <i class="fa-solid fa-industry text-[9px]"></i>
                <span id="headerSiteBadge">Pidilite Industries Ltd. — Gate Entry</span>
              </span>
              <span id="headerGateBadge" class="hidden md:inline-flex items-center bg-white/15 text-slate-100 text-[10px] font-medium px-2 py-0.5 rounded-md">
                Gate 1 (Main)
              </span>
            </div>
          </div>
        </div>

        <!-- Right Controls: Clock/Shift, Language Toggle, Guard Profile -->
        <div class="flex items-center gap-1.5 sm:gap-2.5 flex-shrink-0">
          <!-- Live Clock & Shift (Hidden on tiny screens, shown sm+) -->
          <div class="hidden sm:flex flex-col items-end bg-bisNavyDark/80 border border-white/10 rounded-lg px-2.5 py-1">
            <span id="liveClock" class="text-xs font-mono font-bold text-white tracking-wide">--:--:--</span>
            <span class="flex items-center gap-1 text-[10px] font-semibold text-safetyAmber">
              <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse"></span>
              <span id="liveShift">Shift A</span>
            </span>
          </div>

          <!-- Language Toggle -->
          <button onclick="toggleLanguage()" id="langToggleBtn" class="flex items-center gap-1 bg-white/10 hover:bg-white/20 active:scale-95 transition border border-white/20 text-white text-xs font-bold px-2.5 py-2 rounded-lg" title="Switch Language">
            <i class="fa-solid fa-language text-safetyAmber"></i>
            <span id="langLabel">हिं</span>
          </button>

          <!-- Guard / SO Settings Button -->
          <button onclick="openSettingsModal()" class="flex items-center gap-1.5 bg-safetyAmber hover:bg-safetyAmberDark active:scale-95 transition text-bisNavyDark text-xs font-bold px-2.5 py-2 rounded-lg shadow" title="Guard / SO Profile">
            <i class="fa-solid fa-user-shield"></i>
            <span id="headerGuardName" class="hidden lg:inline max-w-[100px] truncate">Set Guard</span>
          </button>
        </div>
      </div>

      <!-- Mobile Compact Clock & Guard Strip -->
      <div class="flex sm:hidden items-center justify-between text-[11px] text-slate-200 mt-2 pt-1.5 border-t border-white/10">
        <div class="flex items-center gap-1.5">
          <i class="fa-solid fa-user-shield text-safetyAmber text-[10px]"></i>
          <span id="mobileGuardInfo" class="truncate max-w-[165px]">Guard: Not Set</span>
        </div>
        <div class="flex items-center gap-2 font-mono font-semibold">
          <span id="mobileShift" class="text-safetyAmber">Shift A</span>
          <span id="mobileClock">--:--</span>
        </div>
      </div>
    </div>

    <!-- Desktop Top Navigation Bar -->
    <nav class="hidden md:block bg-bisNavyDark border-t border-white/10">
      <div class="max-w-7xl mx-auto px-6 flex items-center gap-1">
        <button onclick="switchTab('dashboard')" data-tab="dashboard" class="desktop-nav-btn flex items-center gap-2 px-4 py-2.5 text-sm font-semibold border-b-2 transition">
          <i class="fa-solid fa-chart-pie"></i>
          <span data-i18n="navDashboard">Dashboard</span>
        </button>
        <button onclick="switchTab('vehicle')" data-tab="vehicle" class="desktop-nav-btn flex items-center gap-2 px-4 py-2.5 text-sm font-semibold border-b-2 transition">
          <i class="fa-solid fa-truck-moving"></i>
          <span data-i18n="navVehicle">Vehicle Entry</span>
        </button>
        <button onclick="switchTab('visitor')" data-tab="visitor" class="desktop-nav-btn flex items-center gap-2 px-4 py-2.5 text-sm font-semibold border-b-2 transition">
          <i class="fa-solid fa-id-badge"></i>
          <span data-i18n="navVisitor">Visitor Entry</span>
        </button>
        <button onclick="switchTab('material')" data-tab="material" class="desktop-nav-btn flex items-center gap-2 px-4 py-2.5 text-sm font-semibold border-b-2 transition">
          <i class="fa-solid fa-boxes-stacked"></i>
          <span data-i18n="navMaterial">Material Pass</span>
        </button>
        <button onclick="switchTab('reports')" data-tab="reports" class="desktop-nav-btn flex items-center gap-2 px-4 py-2.5 text-sm font-semibold border-b-2 transition">
          <i class="fa-solid fa-file-pdf"></i>
          <span data-i18n="navReports">Logs & Reports</span>
        </button>
      </div>
    </nav>
  </header>

  <!-- ==================== MAIN CONTENT ==================== -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-3 sm:px-6 pt-4 pb-mobile-nav">

    <!-- 1. DASHBOARD VIEW -->
    <section id="view-dashboard" class="tab-view animate-fade-in space-y-5">
      <!-- Greeting & Guard Strip -->
      <div class="bg-gradient-to-r from-bisNavy to-pidiliteBlue rounded-2xl p-4 sm:p-5 text-white shadow-md flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div>
          <h2 class="text-lg sm:text-xl font-bold" data-i18n="dashWelcome">Gate Control Command Center</h2>
          <p class="text-xs sm:text-sm text-blue-100 mt-0.5" id="dashDateSub">Loading date...</p>
        </div>
        <button onclick="openSettingsModal()" class="self-start sm:self-auto bg-white/15 hover:bg-white/25 border border-white/25 text-white text-xs font-semibold px-3 py-2 rounded-xl flex items-center gap-2 transition">
          <i class="fa-solid fa-pen-to-square text-safetyAmber"></i>
          <span data-i18n="updateDutyOfficer">Update Guard / SO Profile</span>
        </button>
      </div>

      <!-- KPI Cards -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
        <div onclick="switchTab('reports', 'vehicles')" class="cursor-pointer bg-white rounded-2xl p-4 shadow-sm border border-slate-200 hover:border-pidiliteBlue transition">
          <div class="flex items-center justify-between">
            <div class="w-10 h-10 rounded-xl bg-blue-50 text-pidiliteBlue flex items-center justify-center text-lg">
              <i class="fa-solid fa-truck"></i>
            </div>
            <span class="text-[10px] font-bold uppercase tracking-wider px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-700" data-i18n="statusInside">Inside</span>
          </div>
          <p class="text-2xl sm:text-3xl font-extrabold text-bisNavy mt-3" id="kpiVehiclesInside">0</p>
          <p class="text-xs font-medium text-slate-500 mt-0.5" data-i18n="kpiVehiclesLabel">Vehicles Inside</p>
        </div>

        <div onclick="switchTab('reports', 'visitors')" class="cursor-pointer bg-white rounded-2xl p-4 shadow-sm border border-slate-200 hover:border-safetyAmber transition">
          <div class="flex items-center justify-between">
            <div class="w-10 h-10 rounded-xl bg-amber-50 text-safetyAmberDark flex items-center justify-center text-lg">
              <i class="fa-solid fa-users"></i>
            </div>
            <span class="text-[10px] font-bold uppercase tracking-wider px-2 py-0.5 rounded-full bg-amber-100 text-amber-800" data-i18n="statusInside">Inside</span>
          </div>
          <p class="text-2xl sm:text-3xl font-extrabold text-bisNavy mt-3" id="kpiVisitorsInside">0</p>
          <p class="text-xs font-medium text-slate-500 mt-0.5" data-i18n="kpiVisitorsLabel">Visitors Inside</p>
        </div>

        <div onclick="switchTab('reports', 'materials')" class="cursor-pointer bg-white rounded-2xl p-4 shadow-sm border border-slate-200 hover:border-indigo-500 transition">
          <div class="flex items-center justify-between">
            <div class="w-10 h-10 rounded-xl bg-indigo-50 text-indigo-600 flex items-center justify-center text-lg">
              <i class="fa-solid fa-box-open"></i>
            </div>
            <span class="text-[10px] font-bold uppercase tracking-wider px-2 py-0.5 rounded-full bg-indigo-100 text-indigo-700" data-i18n="todayBadge">Today</span>
          </div>
          <p class="text-2xl sm:text-3xl font-extrabold text-bisNavy mt-3" id="kpiMaterialToday">0</p>
          <p class="text-xs font-medium text-slate-500 mt-0.5" data-i18n="kpiMaterialLabel">Material Passes Today</p>
        </div>

        <div onclick="switchTab('reports')" class="cursor-pointer bg-white rounded-2xl p-4 shadow-sm border border-slate-200 hover:border-bisNavy transition">
          <div class="flex items-center justify-between">
            <div class="w-10 h-10 rounded-xl bg-slate-100 text-bisNavy flex items-center justify-center text-lg">
              <i class="fa-solid fa-clipboard-list"></i>
            </div>
            <span class="text-[10px] font-bold uppercase tracking-wider px-2 py-0.5 rounded-full bg-slate-200 text-slate-700" data-i18n="todayBadge">Today</span>
          </div>
          <p class="text-2xl sm:text-3xl font-extrabold text-bisNavy mt-3" id="kpiTotalToday">0</p>
          <p class="text-xs font-medium text-slate-500 mt-0.5" data-i18n="kpiTotalLabel">Total Entries Today</p>
        </div>
      </div>

      <!-- Quick Actions -->
      <div>
        <h3 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-2.5" data-i18n="quickActions">Quick Actions</h3>
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
          <button onclick="switchTab('vehicle')" class="bg-pidiliteBlue hover:bg-pidiliteDark active:scale-95 transition text-white rounded-xl p-3.5 shadow-sm flex flex-col items-center gap-2 text-center">
            <i class="fa-solid fa-truck-fast text-xl"></i>
            <span class="text-xs font-bold" data-i18n="actVehicleIn">+ Vehicle IN</span>
          </button>
          <button onclick="switchTab('visitor')" class="bg-bisNavy hover:bg-bisNavyDark active:scale-95 transition text-white rounded-xl p-3.5 shadow-sm flex flex-col items-center gap-2 text-center">
            <i class="fa-solid fa-user-plus text-xl text-safetyAmber"></i>
            <span class="text-xs font-bold" data-i18n="actVisitorPass">+ Visitor Pass</span>
          </button>
          <button onclick="switchTab('material')" class="bg-indigo-600 hover:bg-indigo-700 active:scale-95 transition text-white rounded-xl p-3.5 shadow-sm flex flex-col items-center gap-2 text-center">
            <i class="fa-solid fa-dolly text-xl"></i>
            <span class="text-xs font-bold" data-i18n="actMaterialPass">+ Material Pass</span>
          </button>
          <button onclick="generatePDFReport()" class="bg-safetyAmber hover:bg-safetyAmberDark active:scale-95 transition text-bisNavyDark rounded-xl p-3.5 shadow-sm flex flex-col items-center gap-2 text-center">
            <i class="fa-solid fa-file-arrow-down text-xl"></i>
            <span class="text-xs font-bold" data-i18n="actDownloadPDF">Download PDF Report</span>
          </button>
        </div>
      </div>

      <!-- Currently Inside Live List -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
        <!-- Active Vehicles Inside -->
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
          <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
            <h3 class="text-sm font-bold text-bisNavy flex items-center gap-2">
              <i class="fa-solid fa-truck-moving text-pidiliteBlue"></i>
              <span data-i18n="activeVehiclesTitle">Vehicles Currently Inside</span>
            </h3>
            <button onclick="switchTab('reports', 'vehicles')" class="text-xs font-semibold text-pidiliteBlue hover:underline" data-i18n="viewAll">View All</button>
          </div>
          <div id="dashActiveVehicles" class="divide-y divide-slate-100 max-h-72 overflow-y-auto">
            <!-- Populated by JS -->
          </div>
        </div>

        <!-- Active Visitors Inside -->
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
          <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
            <h3 class="text-sm font-bold text-bisNavy flex items-center gap-2">
              <i class="fa-solid fa-id-badge text-safetyAmberDark"></i>
              <span data-i18n="activeVisitorsTitle">Visitors Currently Inside</span>
            </h3>
            <button onclick="switchTab('reports', 'visitors')" class="text-xs font-semibold text-pidiliteBlue hover:underline" data-i18n="viewAll">View All</button>
          </div>
          <div id="dashActiveVisitors" class="divide-y divide-slate-100 max-h-72 overflow-y-auto">
            <!-- Populated by JS -->
          </div>
        </div>
      </div>
    </section>

    <!-- 2. VEHICLE ENTRY VIEW -->
    <section id="view-vehicle" class="tab-view hidden animate-fade-in">
      <div class="max-w-3xl mx-auto bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
        <div class="bg-bisNavy text-white px-5 py-4 flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-pidiliteBlue flex items-center justify-center text-lg">
            <i class="fa-solid fa-truck-moving"></i>
          </div>
          <div>
            <h2 class="text-base sm:text-lg font-bold" data-i18n="vehFormTitle">Vehicle Gate Entry (Inward / Outward)</h2>
            <p class="text-xs text-slate-300" data-i18n="vehFormSub">CFA / RDC Truck, Tempo, Container Entry Log</p>
          </div>
        </div>

        <form id="vehicleForm" class="p-4 sm:p-6 space-y-4">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblVehNo">Vehicle Number *</label>
              <input type="text" id="vehNumber" required placeholder="e.g. HR55AB1234" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-pidiliteBlue focus:border-pidiliteBlue outline-none text-sm font-bold uppercase tracking-wider" oninput="this.value = this.value.toUpperCase()" />
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblEntryType">Entry Type *</label>
              <select id="vehEntryType" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-pidiliteBlue outline-none text-sm bg-white">
                <option value="Inward">Inward (Material Unloading)</option>
                <option value="Outward">Outward (Dispatch Loading)</option>
                <option value="Empty">Empty Vehicle</option>
              </select>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblTransport">Transporter / Party Name *</label>
              <input type="text" id="vehTransport" required placeholder="e.g. VRL Logistics / TCI" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-pidiliteBlue outline-none text-sm" />
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblDept">Department *</label>
              <select id="vehDept" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-pidiliteBlue outline-none text-sm bg-white">
                <option value="CFA">CFA (Carrying & Forwarding)</option>
                <option value="RDC">RDC (Regional Distribution)</option>
                <option value="Production">Production / Plant</option>
                <option value="Dispatch">Dispatch Warehouse</option>
              </select>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblDriverName">Driver Name *</label>
              <input type="text" id="vehDriver" required placeholder="Full Name" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-pidiliteBlue outline-none text-sm" />
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblDriverMobile">Driver Mobile *</label>
              <input type="tel" id="vehMobile" required pattern="[0-9]{10}" maxlength="10" placeholder="10-digit Mobile" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-pidiliteBlue outline-none text-sm font-mono" />
            </div>

            <div class="sm:col-span-2">
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblSealLR">Seal No. / LR No. / Remarks</label>
              <input type="text" id="vehSeal" placeholder="Optional Seal, LR or Invoice reference" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-pidiliteBlue outline-none text-sm" />
            </div>
          </div>

          <div class="pt-2 flex flex-col sm:flex-row gap-3">
            <button type="submit" class="flex-1 bg-pidiliteBlue hover:bg-pidiliteDark active:scale-[0.98] transition text-white font-bold py-3 px-5 rounded-xl shadow flex items-center justify-center gap-2 text-sm">
              <i class="fa-solid fa-right-to-bracket"></i>
              <span data-i18n="btnSaveVehIn">Record Vehicle IN</span>
            </button>
            <button type="reset" class="bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold py-3 px-5 rounded-xl text-sm transition" data-i18n="btnReset">Reset</button>
          </div>
        </form>
      </div>
    </section>

    <!-- 3. VISITOR ENTRY VIEW -->
    <section id="view-visitor" class="tab-view hidden animate-fade-in">
      <div class="max-w-3xl mx-auto bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
        <div class="bg-bisNavy text-white px-5 py-4 flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-safetyAmber text-bisNavyDark flex items-center justify-center text-lg">
            <i class="fa-solid fa-id-badge"></i>
          </div>
          <div>
            <h2 class="text-base sm:text-lg font-bold" data-i18n="visFormTitle">Visitor Gate Pass Registration</h2>
            <p class="text-xs text-slate-300" data-i18n="visFormSub">Issues Digital Printable QR Code Gate Pass</p>
          </div>
        </div>

        <form id="visitorForm" class="p-4 sm:p-6 space-y-4">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblVisName">Visitor Full Name *</label>
              <input type="text" id="visName" required placeholder="e.g. Rajesh Kumar" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-pidiliteBlue outline-none text-sm" />
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblVisMobile">Mobile Number *</label>
              <input type="tel" id="visMobile" required pattern="[0-9]{10}" maxlength="10" placeholder="10-digit Mobile" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-pidiliteBlue outline-none text-sm font-mono" />
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblVisCompany">Company / Organization *</label>
              <input type="text" id="visCompany" required placeholder="e.g. ABC Contractors" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-pidiliteBlue outline-none text-sm" />
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblWhomToMeet">Whom to Meet (Officer/Dept) *</label>
              <input type="text" id="visHost" required placeholder="e.g. Mr. Sharma (Warehouse)" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-pidiliteBlue outline-none text-sm" />
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblPurpose">Purpose of Visit *</label>
              <select id="visPurpose" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-pidiliteBlue outline-none text-sm bg-white">
                <option value="Official Meeting">Official Meeting</option>
                <option value="Vendor / Audit">Vendor / Audit</option>
                <option value="Maintenance / Service">Maintenance / Service</option>
                <option value="Interview / HR">Interview / HR</option>
                <option value="Delivery / Courier">Delivery / Courier</option>
              </select>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblIdType">ID Proof Type *</label>
              <select id="visIdType" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-pidiliteBlue outline-none text-sm bg-white">
                <option value="Aadhaar Card">Aadhaar Card</option>
                <option value="PAN Card">PAN Card</option>
                <option value="Driving License">Driving License</option>
                <option value="Voter ID">Voter ID</option>
                <option value="Company ID">Company ID</option>
              </select>
            </div>

            <div class="sm:col-span-2">
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblIdNo">ID Proof Number (Last 4 digits or Full) *</label>
              <input type="text" id="visIdNo" required placeholder="e.g. XXXX-XXXX-4567" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-pidiliteBlue outline-none text-sm uppercase" />
            </div>
          </div>

          <div class="pt-2 flex flex-col sm:flex-row gap-3">
            <button type="submit" class="flex-1 bg-bisNavy hover:bg-bisNavyDark active:scale-[0.98] transition text-white font-bold py-3 px-5 rounded-xl shadow flex items-center justify-center gap-2 text-sm">
              <i class="fa-solid fa-qrcode text-safetyAmber"></i>
              <span data-i18n="btnGenPass">Generate QR Visitor Pass</span>
            </button>
            <button type="reset" class="bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold py-3 px-5 rounded-xl text-sm transition" data-i18n="btnReset">Reset</button>
          </div>
        </form>
      </div>
    </section>

    <!-- 4. MATERIAL GATE PASS VIEW -->
    <section id="view-material" class="tab-view hidden animate-fade-in">
      <div class="max-w-3xl mx-auto bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
        <div class="bg-bisNavy text-white px-5 py-4 flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-indigo-500 flex items-center justify-center text-lg">
            <i class="fa-solid fa-boxes-stacked"></i>
          </div>
          <div>
            <h2 class="text-base sm:text-lg font-bold" data-i18n="matFormTitle">Material Gate Pass (RGP / NRGP)</h2>
            <p class="text-xs text-slate-300" data-i18n="matFormSub">Track Inward / Outward & Returnable Material</p>
          </div>
        </div>

        <form id="materialForm" class="p-4 sm:p-6 space-y-4">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblMatDir">Movement Direction *</label>
              <select id="matDirection" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-pidiliteBlue outline-none text-sm bg-white">
                <option value="Inward">Inward (Material Received)</option>
                <option value="Outward">Outward (Material Dispatched)</option>
              </select>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblMatType">Gate Pass Type *</label>
              <select id="matType" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-pidiliteBlue outline-none text-sm bg-white">
                <option value="Non-Returnable">Non-Returnable (NRGP)</option>
                <option value="Returnable">Returnable (RGP)</option>
              </select>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblChallan">Invoice / Challan No. *</label>
              <input type="text" id="matChallan" required placeholder="e.g. INV-2026-089" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-pidiliteBlue outline-none text-sm uppercase" />
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblMatParty">Vendor / Party Name *</label>
              <input type="text" id="matParty" required placeholder="Supplier or Receiver Name" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-pidiliteBlue outline-none text-sm" />
            </div>

            <div class="sm:col-span-2">
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblMatDesc">Material Description *</label>
              <input type="text" id="matDesc" required placeholder="e.g. Fevicol SH Drums / Pallets / Spare Parts" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-pidiliteBlue outline-none text-sm" />
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblMatQty">Quantity & Unit *</label>
              <input type="text" id="matQty" required placeholder="e.g. 50 Boxes / 10 Drums" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-pidiliteBlue outline-none text-sm" />
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblMatVeh">Vehicle No. (Optional)</label>
              <input type="text" id="matVehicle" placeholder="e.g. DL1LAA9087" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-pidiliteBlue outline-none text-sm uppercase" oninput="this.value = this.value.toUpperCase()" />
            </div>
          </div>

          <div class="pt-2 flex flex-col sm:flex-row gap-3">
            <button type="submit" class="flex-1 bg-indigo-600 hover:bg-indigo-700 active:scale-[0.98] transition text-white font-bold py-3 px-5 rounded-xl shadow flex items-center justify-center gap-2 text-sm">
              <i class="fa-solid fa-check-circle"></i>
              <span data-i18n="btnSaveMat">Save Material Gate Pass</span>
            </button>
            <button type="reset" class="bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold py-3 px-5 rounded-xl text-sm transition" data-i18n="btnReset">Reset</button>
          </div>
        </form>
      </div>
    </section>

    <!-- 5. LOGS & REPORTS VIEW -->
    <section id="view-reports" class="tab-view hidden animate-fade-in space-y-4">
      <!-- Report Controls Card -->
      <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200 space-y-3">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-1 sm:pb-0">
            <button onclick="setReportSubTab('vehicles')" data-subtab="vehicles" class="report-subtab-btn px-3.5 py-2 rounded-xl text-xs font-bold whitespace-nowrap transition">
              <i class="fa-solid fa-truck mr-1"></i> <span data-i18n="tabVehicles">Vehicles</span> (<span id="countVehicles">0</span>)
            </button>
            <button onclick="setReportSubTab('visitors')" data-subtab="visitors" class="report-subtab-btn px-3.5 py-2 rounded-xl text-xs font-bold whitespace-nowrap transition">
              <i class="fa-solid fa-id-badge mr-1"></i> <span data-i18n="tabVisitors">Visitors</span> (<span id="countVisitors">0</span>)
            </button>
            <button onclick="setReportSubTab('materials')" data-subtab="materials" class="report-subtab-btn px-3.5 py-2 rounded-xl text-xs font-bold whitespace-nowrap transition">
              <i class="fa-solid fa-boxes-stacked mr-1"></i> <span data-i18n="tabMaterials">Materials</span> (<span id="countMaterials">0</span>)
            </button>
          </div>

          <div class="flex flex-wrap items-center gap-2">
            <button onclick="generatePDFReport()" class="bg-bisNavy hover:bg-bisNavyDark text-white text-xs font-bold px-3.5 py-2 rounded-xl flex items-center gap-1.5 shadow-sm transition">
              <i class="fa-solid fa-file-pdf text-safetyAmber"></i>
              <span data-i18n="btnPDF">PDF Report</span>
            </button>
            <button onclick="exportCSV()" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold px-3.5 py-2 rounded-xl flex items-center gap-1.5 shadow-sm transition">
              <i class="fa-solid fa-file-csv"></i>
              <span data-i18n="btnCSV">CSV</span>
            </button>
            <button onclick="backupJSON()" class="bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold px-3 py-2 rounded-xl flex items-center gap-1.5 transition" title="Backup JSON">
              <i class="fa-solid fa-download"></i> JSON
            </button>
            <button onclick="confirmClearData()" class="bg-red-50 hover:bg-red-100 text-red-600 text-xs font-bold px-3 py-2 rounded-xl flex items-center gap-1.5 transition" title="Clear All Data">
              <i class="fa-solid fa-trash"></i>
            </button>
          </div>
        </div>

        <!-- Search & Date Filter -->
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5 pt-2 border-t border-slate-100">
          <div class="relative sm:col-span-2">
            <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-xs"></i>
            <input type="text" id="reportSearch" oninput="renderReports()" placeholder="Search vehicle no., name, mobile, challan..." class="w-full pl-9 pr-3 py-2 rounded-xl border border-slate-300 text-xs focus:ring-2 focus:ring-pidiliteBlue outline-none" />
          </div>
          <div class="flex gap-2">
            <input type="date" id="reportDateFilter" onchange="renderReports()" class="flex-1 px-3 py-2 rounded-xl border border-slate-300 text-xs focus:ring-2 focus:ring-pidiliteBlue outline-none" />
            <button onclick="clearFilters()" class="px-3 py-2 bg-slate-100 hover:bg-slate-200 text-slate-600 rounded-xl text-xs font-semibold" title="Reset Filter">
              <i class="fa-solid fa-rotate-left"></i>
            </button>
          </div>
        </div>
      </div>

      <!-- Data Table Container -->
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse text-xs">
            <thead id="reportTableHead" class="bg-bisNavy text-white uppercase tracking-wider text-[11px]">
              <!-- Populated by JS -->
            </thead>
            <tbody id="reportTableBody" class="divide-y divide-slate-100">
              <!-- Populated by JS -->
            </tbody>
          </table>
        </div>
        <div id="reportEmptyState" class="hidden py-12 text-center text-slate-400">
          <i class="fa-solid fa-folder-open text-3xl mb-2 opacity-50"></i>
          <p class="text-sm font-medium" data-i18n="noRecords">No records found.</p>
        </div>
      </div>
    </section>
  </main>

  <!-- ==================== MOBILE BOTTOM NAVIGATION ==================== -->
  <nav class="md:hidden fixed bottom-0 left-0 right-0 bg-white border-t border-slate-200 shadow-[0_-4px_12px_rgba(0,0,0,0.06)] z-40">
    <div class="grid grid-cols-5">
      <button onclick="switchTab('dashboard')" data-tab="dashboard" class="mobile-nav-btn flex flex-col items-center justify-center py-2.5 text-[10px] font-bold transition">
        <i class="fa-solid fa-chart-pie text-base mb-1"></i>
        <span data-i18n="mHome">Home</span>
      </button>
      <button onclick="switchTab('vehicle')" data-tab="vehicle" class="mobile-nav-btn flex flex-col items-center justify-center py-2.5 text-[10px] font-bold transition">
        <i class="fa-solid fa-truck-moving text-base mb-1"></i>
        <span data-i18n="mVehicle">Vehicle</span>
      </button>
      <button onclick="switchTab('visitor')" data-tab="visitor" class="mobile-nav-btn flex flex-col items-center justify-center py-2.5 text-[10px] font-bold transition">
        <i class="fa-solid fa-id-badge text-base mb-1"></i>
        <span data-i18n="mVisitor">Visitor</span>
      </button>
      <button onclick="switchTab('material')" data-tab="material" class="mobile-nav-btn flex flex-col items-center justify-center py-2.5 text-[10px] font-bold transition">
        <i class="fa-solid fa-boxes-stacked text-base mb-1"></i>
        <span data-i18n="mMaterial">Material</span>
      </button>
      <button onclick="switchTab('reports')" data-tab="reports" class="mobile-nav-btn flex flex-col items-center justify-center py-2.5 text-[10px] font-bold transition">
        <i class="fa-solid fa-file-pdf text-base mb-1"></i>
        <span data-i18n="mReports">Reports</span>
      </button>
    </div>
  </nav>

  <!-- ==================== MODAL: GUARD / SO SETTINGS ==================== -->
  <div id="settingsModal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl shadow-2xl max-w-md w-full overflow-hidden animate-fade-in">
      <div class="bg-bisNavy text-white px-5 py-4 flex items-center justify-between">
        <h3 class="font-bold flex items-center gap-2 text-sm sm:text-base">
          <i class="fa-solid fa-user-shield text-safetyAmber"></i>
          <span data-i18n="modalGuardTitle">Duty Guard / SO Profile</span>
        </h3>
        <button onclick="closeSettingsModal()" class="text-slate-300 hover:text-white"><i class="fa-solid fa-xmark text-lg"></i></button>
      </div>
      <form id="settingsForm" class="p-5 space-y-3.5">
        <p class="text-xs text-slate-500" data-i18n="modalGuardHint">These details automatically stamp every gate entry and PDF report.</p>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblGuardName">Guard / Security Officer Name *</label>
          <input type="text" id="setGuardName" required placeholder="e.g. Suresh Yadav (SO)" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-pidiliteBlue outline-none" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblEmpId">BIS Employee ID *</label>
          <input type="text" id="setEmpId" required placeholder="e.g. BIS-40821" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm uppercase focus:ring-2 focus:ring-pidiliteBlue outline-none" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblSiteName">Site / Location Name *</label>
          <input type="text" id="setSiteName" required placeholder="e.g. Pidilite Industries Ltd. (CFA)" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-pidiliteBlue outline-none" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="lblGateNo">Gate Number *</label>
          <input type="text" id="setGateNo" required placeholder="e.g. Gate 1 (Main)" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-pidiliteBlue outline-none" />
        </div>
        <div class="pt-2 flex gap-2">
          <button type="submit" class="flex-1 bg-pidiliteBlue hover:bg-pidiliteDark text-white font-bold py-2.5 rounded-xl text-sm transition" data-i18n="btnSaveProfile">Save Profile</button>
          <button type="button" onclick="closeSettingsModal()" class="px-4 py-2.5 bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold rounded-xl text-sm transition" data-i18n="btnCancel">Cancel</button>
        </div>
      </form>
    </div>
  </div>

  <!-- ==================== MODAL: VISITOR DIGITAL GATE PASS ==================== -->
  <div id="visitorPassModal" class="fixed inset-0 bg-slate-900/70 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl shadow-2xl max-w-sm w-full overflow-hidden animate-fade-in">
      <div id="printablePassArea" class="bg-white">
        <div class="bg-bisNavy text-white p-4 text-center border-b-4 border-safetyAmber">
          <p class="text-[10px] font-bold uppercase tracking-widest text-safetyAmber">Bombay Integrated Security (India) Ltd.</p>
          <h3 class="text-sm font-extrabold mt-0.5" id="passSiteName">Pidilite Industries Ltd.</h3>
          <span class="inline-block mt-1.5 bg-pidiliteBlue text-[10px] font-bold px-3 py-0.5 rounded-full uppercase tracking-wider">Visitor Gate Pass</span>
        </div>
        <div class="p-4 space-y-3 text-xs">
          <div class="flex justify-between items-center bg-slate-50 border border-slate-200 rounded-xl px-3 py-2">
            <div>
              <p class="text-[10px] text-slate-500 uppercase font-semibold">Pass Number</p>
              <p class="text-sm font-extrabold text-bisNavy font-mono" id="passNoDisplay">VIS-0001</p>
            </div>
            <div class="text-right">
              <p class="text-[10px] text-slate-500 uppercase font-semibold">Date & In-Time</p>
              <p class="font-bold text-slate-800" id="passTimeDisplay">--</p>
            </div>
          </div>

          <div class="flex justify-center py-2">
            <div id="passQRCode" class="p-2 bg-white border-2 border-slate-200 rounded-xl"></div>
          </div>

          <div class="space-y-1.5 border-t border-dashed border-slate-300 pt-3">
            <div class="flex justify-between"><span class="text-slate-500">Visitor Name:</span><span class="font-bold text-slate-900" id="passVisName">--</span></div>
            <div class="flex justify-between"><span class="text-slate-500">Company:</span><span class="font-semibold text-slate-800" id="passVisCompany">--</span></div>
            <div class="flex justify-between"><span class="text-slate-500">Mobile:</span><span class="font-mono font-semibold" id="passVisMobile">--</span></div>
            <div class="flex justify-between"><span class="text-slate-500">Whom to Meet:</span><span class="font-bold text-pidiliteBlue" id="passVisHost">--</span></div>
            <div class="flex justify-between"><span class="text-slate-500">Purpose:</span><span class="font-semibold" id="passVisPurpose">--</span></div>
            <div class="flex justify-between"><span class="text-slate-500">ID Proof:</span><span class="font-semibold" id="passVisId">--</span></div>
          </div>

          <div class="pt-4 mt-2 border-t border-slate-200 grid grid-cols-2 gap-4 text-center text-[10px] text-slate-500">
            <div><div class="h-6 border-b border-slate-300 mb-1"></div>Host Signature</div>
            <div><div class="h-6 border-b border-slate-300 mb-1"></div>BIS Security Sign</div>
          </div>
          <p class="text-[9px] text-center text-slate-400 pt-1">Issued by: <span id="passGuardStamp">--</span> | Return this pass at exit gate.</p>
        </div>
      </div>

      <div class="no-print p-3 bg-slate-50 border-t border-slate-200 flex gap-2">
        <button onclick="window.print()" class="flex-1 bg-pidiliteBlue hover:bg-pidiliteDark text-white font-bold py-2.5 rounded-xl text-xs flex items-center justify-center gap-1.5">
          <i class="fa-solid fa-print"></i> Print Pass
        </button>
        <button onclick="closeVisitorPassModal()" class="px-4 py-2.5 bg-slate-200 hover:bg-slate-300 text-slate-800 font-bold rounded-xl text-xs">Close</button>
      </div>
    </div>
  </div>

  <!-- ==================== TOAST NOTIFICATION ==================== -->
  <div id="toast" class="fixed top-20 left-1/2 -translate-x-1/2 z-[60] hidden items-center gap-2 bg-bisNavyDark text-white px-4 py-2.5 rounded-xl shadow-xl border border-safetyAmber/40 text-xs font-semibold animate-fade-in">
    <i id="toastIcon" class="fa-solid fa-circle-check text-emerald-400"></i>
    <span id="toastMessage">Saved!</span>
  </div>

  <!-- ==================== APPLICATION SCRIPT ==================== -->
  <script>
    // --------- STORAGE KEYS ---------
    const KEYS = {
      SETTINGS: 'bis_pidilite_settings_v1',
      VEHICLES: 'bis_pidilite_vehicles_v1',
      VISITORS: 'bis_pidilite_visitors_v1',
      MATERIALS: 'bis_pidilite_materials_v1',
      LANG: 'bis_pidilite_lang_v1'
    };

    // --------- BILINGUAL DICTIONARY (EN / HI) ---------
    const I18N = {
      en: {
        navDashboard: 'Dashboard', navVehicle: 'Vehicle Entry', navVisitor: 'Visitor Entry', navMaterial: 'Material Pass', navReports: 'Logs & Reports',
        mHome: 'Home', mVehicle: 'Vehicle', mVisitor: 'Visitor', mMaterial: 'Material', mReports: 'Reports',
        dashWelcome: 'Gate Control Command Center', updateDutyOfficer: 'Update Guard / SO Profile',
        statusInside: 'Inside', todayBadge: 'Today', kpiVehiclesLabel: 'Vehicles Inside', kpiVisitorsLabel: 'Visitors Inside',
        kpiMaterialLabel: 'Material Passes Today', kpiTotalLabel: 'Total Entries Today',
        quickActions: 'Quick Actions', actVehicleIn: '+ Vehicle IN', actVisitorPass: '+ Visitor Pass', actMaterialPass: '+ Material Pass', actDownloadPDF: 'Download PDF Report',
        activeVehiclesTitle: 'Vehicles Currently Inside', activeVisitorsTitle: 'Visitors Currently Inside', viewAll: 'View All',
        vehFormTitle: 'Vehicle Gate Entry (Inward / Outward)', vehFormSub: 'CFA / RDC Truck, Tempo, Container Entry Log',
        lblVehNo: 'Vehicle Number *', lblEntryType: 'Entry Type *', lblTransport: 'Transporter / Party Name *', lblDept: 'Department *',
        lblDriverName: 'Driver Name *', lblDriverMobile: 'Driver Mobile *', lblSealLR: 'Seal No. / LR No. / Remarks',
        btnSaveVehIn: 'Record Vehicle IN', btnReset: 'Reset',
        visFormTitle: 'Visitor Gate Pass Registration', visFormSub: 'Issues Digital Printable QR Code Gate Pass',
        lblVisName: 'Visitor Full Name *', lblVisMobile: 'Mobile Number *', lblVisCompany: 'Company / Organization *',
        lblWhomToMeet: 'Whom to Meet (Officer/Dept) *', lblPurpose: 'Purpose of Visit *', lblIdType: 'ID Proof Type *', lblIdNo: 'ID Proof Number *',
        btnGenPass: 'Generate QR Visitor Pass',
        matFormTitle: 'Material Gate Pass (RGP / NRGP)', matFormSub: 'Track Inward / Outward & Returnable Material',
        lblMatDir: 'Movement Direction *', lblMatType: 'Gate Pass Type *', lblChallan: 'Invoice / Challan No. *',
        lblMatParty: 'Vendor / Party Name *', lblMatDesc: 'Material Description *', lblMatQty: 'Quantity & Unit *', lblMatVeh: 'Vehicle No. (Optional)',
        btnSaveMat: 'Save Material Gate Pass',
        tabVehicles: 'Vehicles', tabVisitors: 'Visitors', tabMaterials: 'Materials', btnPDF: 'PDF Report', btnCSV: 'CSV', noRecords: 'No records found.',
        modalGuardTitle: 'Duty Guard / SO Profile', modalGuardHint: 'These details automatically stamp every gate entry and PDF report.',
        lblGuardName: 'Guard / Security Officer Name *', lblEmpId: 'BIS Employee ID *', lblSiteName: 'Site / Location Name *', lblGateNo: 'Gate Number *',
        btnSaveProfile: 'Save Profile', btnCancel: 'Cancel'
      },
      hi: {
        navDashboard: 'डैशबोर्ड', navVehicle: 'वाहन एंट्री', navVisitor: 'विज़िटर एंट्री', navMaterial: 'मटेरियल पास', navReports: 'लॉग व रिपोर्ट',
        mHome: 'होम', mVehicle: 'वाहन', mVisitor: 'विज़िटर', mMaterial: 'मटेरियल', mReports: 'रिपोर्ट',
        dashWelcome: 'गेट कंट्रोल कमांड सेंटर', updateDutyOfficer: 'गार्ड / SO प्रोफ़ाइल अपडेट करें',
        statusInside: 'अंदर है', todayBadge: 'आज', kpiVehiclesLabel: 'अंदर मौजूद वाहन', kpiVisitorsLabel: 'अंदर मौजूद विज़िटर',
        kpiMaterialLabel: 'आज के मटेरियल पास', kpiTotalLabel: 'आज की कुल एंट्री',
        quickActions: 'त्वरित कार्य', actVehicleIn: '+ वाहन IN', actVisitorPass: '+ विज़िटर पास', actMaterialPass: '+ मटेरियल पास', actDownloadPDF: 'PDF रिपोर्ट डाउनलोड',
        activeVehiclesTitle: 'वर्तमान में अंदर मौजूद वाहन', activeVisitorsTitle: 'वर्तमान में अंदर मौजूद विज़िटर', viewAll: 'सभी देखें',
        vehFormTitle: 'वाहन गेट एंट्री (आवक / जावक)', vehFormSub: 'CFA / RDC ट्रक, टेम्पो, कंटेनर एंट्री लॉग',
        lblVehNo: 'वाहन नंबर *', lblEntryType: 'एंट्री प्रकार *', lblTransport: 'ट्रांसपोर्टर / पार्टी नाम *', lblDept: 'विभाग *',
        lblDriverName: 'ड्राइवर का नाम *', lblDriverMobile: 'ड्राइवर मोबाइल *', lblSealLR: 'सील नं. / LR नं. / टिप्पणी',
        btnSaveVehIn: 'वाहन IN दर्ज करें', btnReset: 'रीसेट',
        visFormTitle: 'विज़िटर गेट पास पंजीकरण', visFormSub: 'डिजिटल प्रिंटेबल QR कोड गेट पास जारी करें',
        lblVisName: 'विज़िटर का पूरा नाम *', lblVisMobile: 'मोबाइल नंबर *', lblVisCompany: 'कंपनी / संस्था *',
        lblWhomToMeet: 'किससे मिलना है (अधिकारी/विभाग) *', lblPurpose: 'आने का उद्देश्य *', lblIdType: 'आईडी प्रूफ प्रकार *', lblIdNo: 'आईडी प्रूफ नंबर *',
        btnGenPass: 'QR विज़िटर पास बनाएं',
        matFormTitle: 'मटेरियल गेट पास (RGP / NRGP)', matFormSub: 'आवक / जावक व वापसी योग्य सामग्री ट्रैक करें',
        lblMatDir: 'आवागमन दिशा *', lblMatType: 'गेट पास प्रकार *', lblChallan: 'बिल / चालान नं. *',
        lblMatParty: 'वेंडर / पार्टी का नाम *', lblMatDesc: 'सामग्री का विवरण *', lblMatQty: 'मात्रा व यूनिट *', lblMatVeh: 'वाहन नंबर (वैकल्पिक)',
        btnSaveMat: 'मटेरियल गेट पास सेव करें',
        tabVehicles: 'वाहन', tabVisitors: 'विज़िटर', tabMaterials: 'मटेरियल', btnPDF: 'PDF रिपोर्ट', btnCSV: 'CSV', noRecords: 'कोई रिकॉर्ड नहीं मिला।',
        modalGuardTitle: 'ड्यूटी गार्ड / SO प्रोफ़ाइल', modalGuardHint: 'ये विवरण हर गेट एंट्री और PDF रिपोर्ट में स्वतः दर्ज होंगे।',
        lblGuardName: 'गार्ड / सुरक्षा अधिकारी का नाम *', lblEmpId: 'BIS कर्मचारी आईडी *', lblSiteName: 'साइट / प्लांट का नाम *', lblGateNo: 'गेट नंबर *',
        btnSaveProfile: 'प्रोफ़ाइल सेव करें', btnCancel: 'रद्द करें'
      }
    };

    // --------- APP STATE ---------
    let currentLang = localStorage.getItem(KEYS.LANG) || 'en';
    let currentTab = 'dashboard';
    let currentReportSubTab = 'vehicles';

    let settings = JSON.parse(localStorage.getItem(KEYS.SETTINGS)) || {
      guardName: 'Duty Guard',
      empId: 'BIS-001',
      siteName: 'Pidilite Industries Ltd. (CFA)',
      gateNo: 'Gate 1 (Main)'
    };

    let vehicles = JSON.parse(localStorage.getItem(KEYS.VEHICLES)) || [];
    let visitors = JSON.parse(localStorage.getItem(KEYS.VISITORS)) || [];
    let materials = JSON.parse(localStorage.getItem(KEYS.MATERIALS)) || [];

    // --------- UTILITIES ---------
    const todayISO = () => new Date().toISOString().split('T')[0];

    function formatTime(isoStr) {
      if (!isoStr) return '--';
      const d = new Date(isoStr);
      return d.toLocaleTimeString('en-IN', { hour: '2-digit', minute: '2-digit', hour12: true });
    }

    function formatDate(isoStr) {
      if (!isoStr) return '--';
      const d = new Date(isoStr);
      return d.toLocaleDateString('en-IN', { day: '2-digit', month: 'short', year: 'numeric' });
    }

    function getShift(date = new Date()) {
      const h = date.getHours();
      if (h >= 6 && h < 14) return 'Shift A (06:00-14:00)';
      if (h >= 14 && h < 22) return 'Shift B (14:00-22:00)';
      return 'Shift C (22:00-06:00)';
    }

    function calcDuration(inIso, outIso) {
      if (!inIso || !outIso) return '--';
      const diffMs = new Date(outIso) - new Date(inIso);
      const mins = Math.max(1, Math.round(diffMs / 60000));
      const h = Math.floor(mins / 60);
      const m = mins % 60;
      return h > 0 ? `${h}h ${m}m` : `${m}m`;
    }

    function showToast(msg, isError = false) {
      const t = document.getElementById('toast');
      const icon = document.getElementById('toastIcon');
      document.getElementById('toastMessage').textContent = msg;
      icon.className = isError ? 'fa-solid fa-circle-exclamation text-red-400' : 'fa-solid fa-circle-check text-emerald-400';
      t.classList.remove('hidden');
      t.classList.add('flex');
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => {
        t.classList.add('hidden');
        t.classList.remove('flex');
      }, 2800);
    }

    function saveAll() {
      localStorage.setItem(KEYS.SETTINGS, JSON.stringify(settings));
      localStorage.setItem(KEYS.VEHICLES, JSON.stringify(vehicles));
      localStorage.setItem(KEYS.VISITORS, JSON.stringify(visitors));
      localStorage.setItem(KEYS.MATERIALS, JSON.stringify(materials));
    }

    // --------- CLOCK & SHIFT ---------
    function updateClock() {
      const now = new Date();
      const timeStr = now.toLocaleTimeString('en-IN', { hour: '2-digit', minute: '2-digit', second: '2-digit', hour12: true });
      const shortTime = now.toLocaleTimeString('en-IN', { hour: '2-digit', minute: '2-digit', hour12: true });
      const shiftFull = getShift(now);
      const shiftShort = shiftFull.split(' (')[0];

      document.getElementById('liveClock').textContent = timeStr;
      document.getElementById('liveShift').textContent = shiftShort;
      document.getElementById('mobileClock').textContent = shortTime;
      document.getElementById('mobileShift').textContent = shiftShort;

      const dateOpts = { weekday: 'long', day: '2-digit', month: 'long', year: 'numeric' };
      document.getElementById('dashDateSub').textContent = `${now.toLocaleDateString('en-IN', dateOpts)} • ${shiftFull}`;
    }

    // --------- LANGUAGE TOGGLE ---------
    function applyLanguage() {
      const dict = I18N[currentLang];
      document.querySelectorAll('[data-i18n]').forEach(el => {
        const key = el.getAttribute('data-i18n');
        if (dict[key]) el.textContent = dict[key];
      });
      document.getElementById('langLabel').textContent = currentLang === 'en' ? 'हिं' : 'EN';
    }

    function toggleLanguage() {
      currentLang = currentLang === 'en' ? 'hi' : 'en';
      localStorage.setItem(KEYS.LANG, currentLang);
      applyLanguage();
      showToast(currentLang === 'hi' ? 'भाषा हिंदी में बदली गई' : 'Language switched to English');
    }

    // --------- SETTINGS / GUARD PROFILE ---------
    function applySettingsUI() {
      document.getElementById('headerSiteBadge').textContent = `${settings.siteName} — Gate Entry`;
      document.getElementById('headerGateBadge').textContent = settings.gateNo;
      document.getElementById('headerGuardName').textContent = settings.guardName;
      document.getElementById('mobileGuardInfo').textContent = `${settings.guardName} (${settings.empId})`;
    }

    function openSettingsModal() {
      document.getElementById('setGuardName').value = settings.guardName;
      document.getElementById('setEmpId').value = settings.empId;
      document.getElementById('setSiteName').value = settings.siteName;
      document.getElementById('setGateNo').value = settings.gateNo;
      const m = document.getElementById('settingsModal');
      m.classList.remove('hidden');
      m.classList.add('flex');
    }

    function closeSettingsModal() {
      const m = document.getElementById('settingsModal');
      m.classList.add('hidden');
      m.classList.remove('flex');
    }

    document.getElementById('settingsForm').addEventListener('submit', e => {
      e.preventDefault();
      settings = {
        guardName: document.getElementById('setGuardName').value.trim(),
        empId: document.getElementById('setEmpId').value.trim().toUpperCase(),
        siteName: document.getElementById('setSiteName').value.trim(),
        gateNo: document.getElementById('setGateNo').value.trim()
      };
      saveAll();
      applySettingsUI();
      closeSettingsModal();
      showToast('Guard / SO profile updated!');
    });

    // --------- NAVIGATION ---------
    function switchTab(tab, subTab = null) {
      currentTab = tab;
      document.querySelectorAll('.tab-view').forEach(s => s.classList.add('hidden'));
      document.getElementById(`view-${tab}`).classList.remove('hidden');

      // Desktop nav styles
      document.querySelectorAll('.desktop-nav-btn').forEach(btn => {
        const active = btn.getAttribute('data-tab') === tab;
        btn.className = `desktop-nav-btn flex items-center gap-2 px-4 py-2.5 text-sm font-semibold border-b-2 transition ${
          active ? 'border-safetyAmber text-safetyAmber bg-white/5' : 'border-transparent text-slate-300 hover:text-white'
        }`;
      });

      // Mobile nav styles
      document.querySelectorAll('.mobile-nav-btn').forEach(btn => {
        const active = btn.getAttribute('data-tab') === tab;
        btn.className = `mobile-nav-btn flex flex-col items-center justify-center py-2.5 text-[10px] font-bold transition ${
          active ? 'text-pidiliteBlue' : 'text-slate-400'
        }`;
      });

      if (tab === 'dashboard') renderDashboard();
      if (tab === 'reports') {
        if (subTab) setReportSubTab(subTab);
        else renderReports();
      }
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function setReportSubTab(subTab) {
      currentReportSubTab = subTab;
      document.querySelectorAll('.report-subtab-btn').forEach(btn => {
        const active = btn.getAttribute('data-subtab') === subTab;
        btn.className = `report-subtab-btn px-3.5 py-2 rounded-xl text-xs font-bold whitespace-nowrap transition ${
          active ? 'bg-bisNavy text-white shadow' : 'bg-slate-100 text-slate-600 hover:bg-slate-200'
        }`;
      });
      renderReports();
    }

    // --------- VEHICLE FORM ---------
    document.getElementById('vehicleForm').addEventListener('submit', e => {
      e.preventDefault();
      const entry = {
        id: 'VEH-' + Date.now().toString().slice(-6),
        date: todayISO(),
        vehicleNo: document.getElementById('vehNumber').value.trim().toUpperCase(),
        entryType: document.getElementById('vehEntryType').value,
        transport: document.getElementById('vehTransport').value.trim(),
        dept: document.getElementById('vehDept').value,
        driver: document.getElementById('vehDriver').value.trim(),
        mobile: document.getElementById('vehMobile').value.trim(),
        seal: document.getElementById('vehSeal').value.trim() || '-',
        inTime: new Date().toISOString(),
        outTime: null,
        status: 'IN',
        guard: `${settings.guardName} (${settings.empId})`,
        shift: getShift().split(' (')[0]
      };
      vehicles.unshift(entry);
      saveAll();
      e.target.reset();
      showToast(`Vehicle ${entry.vehicleNo} marked IN!`);
      switchTab('dashboard');
    });

    function markVehicleOut(id) {
      const v = vehicles.find(x => x.id === id);
      if (!v) return;
      v.outTime = new Date().toISOString();
      v.status = 'OUT';
      saveAll();
      showToast(`Vehicle ${v.vehicleNo} marked OUT (${calcDuration(v.inTime, v.outTime)})`);
      renderDashboard();
      renderReports();
    }

    // --------- VISITOR FORM & QR PASS ---------
    document.getElementById('visitorForm').addEventListener('submit', e => {
      e.preventDefault();
      const passNum = `VIS-${String(visitors.length + 1).padStart(4, '0')}`;
      const entry = {
        id: passNum,
        date: todayISO(),
        name: document.getElementById('visName').value.trim(),
        mobile: document.getElementById('visMobile').value.trim(),
        company: document.getElementById('visCompany').value.trim(),
        host: document.getElementById('visHost').value.trim(),
        purpose: document.getElementById('visPurpose').value,
        idType: document.getElementById('visIdType').value,
        idNo: document.getElementById('visIdNo').value.trim().toUpperCase(),
        inTime: new Date().toISOString(),
        outTime: null,
        status: 'IN',
        guard: `${settings.guardName} (${settings.empId})`,
        shift: getShift().split(' (')[0]
      };
      visitors.unshift(entry);
      saveAll();
      e.target.reset();
      showToast(`Visitor Pass ${passNum} generated!`);
      openVisitorPassModal(entry);
      renderDashboard();
    });

    function markVisitorOut(id) {
      const v = visitors.find(x => x.id === id);
      if (!v) return;
      v.outTime = new Date().toISOString();
      v.status = 'OUT';
      saveAll();
      showToast(`Visitor ${v.name} marked OUT`);
      renderDashboard();
      renderReports();
    }

    function openVisitorPassModal(v) {
      document.getElementById('passSiteName').textContent = settings.siteName;
      document.getElementById('passNoDisplay').textContent = v.id;
      document.getElementById('passTimeDisplay').textContent = `${formatDate(v.inTime)} • ${formatTime(v.inTime)}`;
      document.getElementById('passVisName').textContent = v.name;
      document.getElementById('passVisCompany').textContent = v.company;
      document.getElementById('passVisMobile').textContent = v.mobile;
      document.getElementById('passVisHost').textContent = v.host;
      document.getElementById('passVisPurpose').textContent = v.purpose;
      document.getElementById('passVisId').textContent = `${v.idType} (${v.idNo})`;
      document.getElementById('passGuardStamp').textContent = v.guard;

      const qrContainer = document.getElementById('passQRCode');
      qrContainer.innerHTML = '';
      const qrData = `BIS-PIDILITE|${v.id}|${v.name}|${v.company}|${v.date}`;
      new QRCode(qrContainer, { text: qrData, width: 112, height: 112, colorDark: '#0F2A4A', colorLight: '#ffffff' });

      const m = document.getElementById('visitorPassModal');
      m.classList.remove('hidden');
      m.classList.add('flex');
    }

    function closeVisitorPassModal() {
      const m = document.getElementById('visitorPassModal');
      m.classList.add('hidden');
      m.classList.remove('flex');
    }

    // --------- MATERIAL FORM ---------
    document.getElementById('materialForm').addEventListener('submit', e => {
      e.preventDefault();
      const matType = document.getElementById('matType').value;
      const matDir = document.getElementById('matDirection').value;
      const entry = {
        id: 'MAT-' + Date.now().toString().slice(-6),
        date: todayISO(),
        direction: matDir,
        type: matType,
        challan: document.getElementById('matChallan').value.trim().toUpperCase(),
        party: document.getElementById('matParty').value.trim(),
        description: document.getElementById('matDesc').value.trim(),
        qty: document.getElementById('matQty').value.trim(),
        vehicleNo: document.getElementById('matVehicle').value.trim().toUpperCase() || '-',
        time: new Date().toISOString(),
        status: matType === 'Returnable' ? 'Pending Return' : (matDir === 'Inward' ? 'Received' : 'Dispatched'),
        guard: `${settings.guardName} (${settings.empId})`,
        shift: getShift().split(' (')[0]
      };
      materials.unshift(entry);
      saveAll();
      e.target.reset();
      showToast(`Material Pass ${entry.challan} saved!`);
      switchTab('reports', 'materials');
    });

    function markMaterialReturned(id) {
      const m = materials.find(x => x.id === id);
      if (!m) return;
      m.status = 'Returned';
      saveAll();
      showToast(`Material ${m.challan} marked Returned!`);
      renderReports();
    }

    // --------- DASHBOARD RENDER ---------
    function renderDashboard() {
      const today = todayISO();
      const vehIn = vehicles.filter(v => v.status === 'IN');
      const visIn = visitors.filter(v => v.status === 'IN');
      const matToday = materials.filter(m => m.date === today);
      const totalToday =
        vehicles.filter(v => v.date === today).length +
        visitors.filter(v => v.date === today).length +
        matToday.length;

      document.getElementById('kpiVehiclesInside').textContent = vehIn.length;
      document.getElementById('kpiVisitorsInside').textContent = visIn.length;
      document.getElementById('kpiMaterialToday').textContent = matToday.length;
      document.getElementById('kpiTotalToday').textContent = totalToday;

      // Active Vehicles list
      const vBox = document.getElementById('dashActiveVehicles');
      if (vehIn.length === 0) {
        vBox.innerHTML = `<p class="p-6 text-center text-xs text-slate-400">No vehicles currently inside the plant.</p>`;
      } else {
        vBox.innerHTML = vehIn.map(v => `
          <div class="px-4 py-3 flex items-center justify-between gap-2 hover:bg-slate-50">
            <div class="min-w-0">
              <div class="flex items-center gap-2">
                <span class="font-extrabold text-sm text-bisNavy font-mono">${v.vehicleNo}</span>
                <span class="text-[10px] font-bold px-1.5 py-0.5 rounded bg-blue-100 text-pidiliteBlue">${v.entryType}</span>
              </div>
              <p class="text-[11px] text-slate-500 truncate">${v.transport} • ${v.dept} • IN: ${formatTime(v.inTime)}</p>
            </div>
            <button onclick="markVehicleOut('${v.id}')" class="flex-shrink-0 bg-emerald-600 hover:bg-emerald-700 text-white text-[11px] font-bold px-3 py-1.5 rounded-lg shadow-sm active:scale-95 transition">
              Mark OUT
            </button>
          </div>
        `).join('');
      }

      // Active Visitors list
      const visBox = document.getElementById('dashActiveVisitors');
      if (visIn.length === 0) {
        visBox.innerHTML = `<p class="p-6 text-center text-xs text-slate-400">No visitors currently inside.</p>`;
      } else {
        visBox.innerHTML = visIn.map(v => `
          <div class="px-4 py-3 flex items-center justify-between gap-2 hover:bg-slate-50">
            <div class="min-w-0">
              <div class="flex items-center gap-2">
                <span class="font-bold text-sm text-bisNavy truncate">${v.name}</span>
                <span class="text-[10px] font-mono font-bold px-1.5 py-0.5 rounded bg-amber-100 text-amber-800">${v.id}</span>
              </div>
              <p class="text-[11px] text-slate-500 truncate">${v.company} • Meet: ${v.host} • IN: ${formatTime(v.inTime)}</p>
            </div>
            <div class="flex items-center gap-1.5 flex-shrink-0">
              <button onclick='openVisitorPassModal(${JSON.stringify(v).replace(/'/g, "&#39;")})' class="bg-slate-100 hover:bg-slate-200 text-bisNavy text-xs px-2.5 py-1.5 rounded-lg" title="View QR Pass">
                <i class="fa-solid fa-qrcode"></i>
              </button>
              <button onclick="markVisitorOut('${v.id}')" class="bg-emerald-600 hover:bg-emerald-700 text-white text-[11px] font-bold px-2.5 py-1.5 rounded-lg shadow-sm">
                OUT
              </button>
            </div>
          </div>
        `).join('');
      }
    }

    // --------- REPORTS RENDER ---------
    function clearFilters() {
      document.getElementById('reportSearch').value = '';
      document.getElementById('reportDateFilter').value = '';
      renderReports();
    }

    function getFilteredData(subTab) {
      const q = document.getElementById('reportSearch').value.trim().toLowerCase();
      const dateFilter = document.getElementById('reportDateFilter').value;

      let list = subTab === 'vehicles' ? vehicles : subTab === 'visitors' ? visitors : materials;
      if (dateFilter) list = list.filter(x => x.date === dateFilter);
      if (q) {
        list = list.filter(x => JSON.stringify(x).toLowerCase().includes(q));
      }
      return list;
    }

    function renderReports() {
      document.getElementById('countVehicles').textContent = vehicles.length;
      document.getElementById('countVisitors').textContent = visitors.length;
      document.getElementById('countMaterials').textContent = materials.length;

      const thead = document.getElementById('reportTableHead');
      const tbody = document.getElementById('reportTableBody');
      const empty = document.getElementById('reportEmptyState');
      const data = getFilteredData(currentReportSubTab);

      if (currentReportSubTab === 'vehicles') {
        thead.innerHTML = `<tr>
          <th class="px-3 py-3">Date / Shift</th>
          <th class="px-3 py-3">Vehicle No.</th>
          <th class="px-3 py-3">Type / Dept</th>
          <th class="px-3 py-3">Transporter / Driver</th>
          <th class="px-3 py-3">IN / OUT</th>
          <th class="px-3 py-3">Duration</th>
          <th class="px-3 py-3 text-right">Action</th>
        </tr>`;
        tbody.innerHTML = data.map(v => `
          <tr class="hover:bg-slate-50">
            <td class="px-3 py-2.5 whitespace-nowrap"><div class="font-semibold">${formatDate(v.inTime)}</div><div class="text-[10px] text-slate-400">${v.shift}</div></td>
            <td class="px-3 py-2.5 font-mono font-extrabold text-bisNavy whitespace-nowrap">${v.vehicleNo}</td>
            <td class="px-3 py-2.5 whitespace-nowrap"><span class="px-1.5 py-0.5 rounded bg-blue-50 text-pidiliteBlue font-bold text-[10px]">${v.entryType}</span> <span class="text-slate-500">${v.dept}</span></td>
            <td class="px-3 py-2.5"><div class="font-semibold">${v.transport}</div><div class="text-[10px] text-slate-500">${v.driver} (${v.mobile})</div></td>
            <td class="px-3 py-2.5 whitespace-nowrap"><div>IN: ${formatTime(v.inTime)}</div><div class="text-[10px] text-slate-500">OUT: ${formatTime(v.outTime)}</div></td>
            <td class="px-3 py-2.5 font-semibold whitespace-nowrap">${calcDuration(v.inTime, v.outTime)}</td>
            <td class="px-3 py-2.5 text-right whitespace-nowrap">
              ${v.status === 'IN'
                ? `<button onclick="markVehicleOut('${v.id}')" class="bg-emerald-600 text-white text-[10px] font-bold px-2.5 py-1 rounded-lg">Mark OUT</button>`
                : `<span class="px-2 py-0.5 rounded-full bg-slate-100 text-slate-600 font-bold text-[10px]">OUT</span>`}
            </td>
          </tr>
        `).join('');
      } else if (currentReportSubTab === 'visitors') {
        thead.innerHTML = `<tr>
          <th class="px-3 py-3">Pass No.</th>
          <th class="px-3 py-3">Visitor / Mobile</th>
          <th class="px-3 py-3">Company</th>
          <th class="px-3 py-3">Host / Purpose</th>
          <th class="px-3 py-3">IN / OUT</th>
          <th class="px-3 py-3 text-right">Action</th>
        </tr>`;
        tbody.innerHTML = data.map(v => `
          <tr class="hover:bg-slate-50">
            <td class="px-3 py-2.5 font-mono font-bold text-bisNavy whitespace-nowrap">${v.id}</td>
            <td class="px-3 py-2.5"><div class="font-bold">${v.name}</div><div class="text-[10px] text-slate-500">${v.mobile}</div></td>
            <td class="px-3 py-2.5">${v.company}</td>
            <td class="px-3 py-2.5"><div class="font-semibold text-pidiliteBlue">${v.host}</div><div class="text-[10px] text-slate-500">${v.purpose}</div></td>
            <td class="px-3 py-2.5 whitespace-nowrap"><div>IN: ${formatTime(v.inTime)}</div><div class="text-[10px] text-slate-500">OUT: ${formatTime(v.outTime)}</div></td>
            <td class="px-3 py-2.5 text-right whitespace-nowrap space-x-1">
              <button onclick='openVisitorPassModal(${JSON.stringify(v).replace(/'/g, "&#39;")})' class="bg-slate-100 hover:bg-slate-200 text-bisNavy px-2 py-1 rounded-lg" title="QR Pass"><i class="fa-solid fa-qrcode"></i></button>
              ${v.status === 'IN'
                ? `<button onclick="markVisitorOut('${v.id}')" class="bg-emerald-600 text-white text-[10px] font-bold px-2.5 py-1 rounded-lg">OUT</button>`
                : `<span class="px-2 py-0.5 rounded-full bg-slate-100 text-slate-600 font-bold text-[10px]">OUT</span>`}
            </td>
          </tr>
        `).join('');
      } else {
        thead.innerHTML = `<tr>
          <th class="px-3 py-3">Date / Challan</th>
          <th class="px-3 py-3">Direction / Type</th>
          <th class="px-3 py-3">Party</th>
          <th class="px-3 py-3">Material & Qty</th>
          <th class="px-3 py-3">Vehicle</th>
          <th class="px-3 py-3 text-right">Status / Action</th>
        </tr>`;
        tbody.innerHTML = data.map(m => `
          <tr class="hover:bg-slate-50">
            <td class="px-3 py-2.5 whitespace-nowrap"><div class="font-mono font-bold text-bisNavy">${m.challan}</div><div class="text-[10px] text-slate-400">${formatDate(m.time)}</div></td>
            <td class="px-3 py-2.5 whitespace-nowrap"><span class="px-1.5 py-0.5 rounded bg-indigo-50 text-indigo-700 font-bold text-[10px]">${m.direction}</span> <span class="text-[10px] text-slate-500">${m.type}</span></td>
            <td class="px-3 py-2.5 font-semibold">${m.party}</td>
            <td class="px-3 py-2.5"><div>${m.description}</div><div class="text-[10px] font-bold text-slate-500">Qty: ${m.qty}</div></td>
            <td class="px-3 py-2.5 font-mono">${m.vehicleNo}</td>
            <td class="px-3 py-2.5 text-right whitespace-nowrap">
              ${m.status === 'Pending Return'
                ? `<button onclick="markMaterialReturned('${m.id}')" class="bg-amber-500 hover:bg-amber-600 text-white text-[10px] font-bold px-2.5 py-1 rounded-lg">Mark Returned</button>`
                : `<span class="px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-700 font-bold text-[10px]">${m.status}</span>`}
            </td>
          </tr>
        `).join('');
      }

      empty.classList.toggle('hidden', data.length > 0);
    }

    // --------- EXPORT PDF (jsPDF + AutoTable) ---------
    function generatePDFReport() {
      try {
        const { jsPDF } = window.jspdf;
        const doc = new jsPDF('l', 'mm', 'a4'); // Landscape A4

        // Header Banner
        doc.setFillColor(15, 42, 74); // BIS Navy
        doc.rect(0, 0, 297, 26, 'F');
        doc.setFillColor(245, 158, 11); // Safety Amber strip
        doc.rect(0, 26, 297, 2, 'F');

        doc.setTextColor(255, 255, 255);
        doc.setFontSize(15);
        doc.setFont('helvetica', 'bold');
        doc.text('BOMBAY INTEGRATED SECURITY (INDIA) LTD. (BIS)', 14, 11);

        doc.setFontSize(10);
        doc.setFont('helvetica', 'normal');
        doc.text(`Site: ${settings.siteName}  |  Gate: ${settings.gateNo}`, 14, 18);
        doc.text(`Report Generated: ${new Date().toLocaleString('en-IN')}  |  Guard / SO: ${settings.guardName} (${settings.empId})`, 14, 23);

        const dateLabel = document.getElementById('reportDateFilter').value || 'All Dates';
        doc.setTextColor(15, 42, 74);
        doc.setFontSize(12);
        doc.setFont('helvetica', 'bold');
        doc.text(`Gate Entry Log Report — ${currentReportSubTab.toUpperCase()} (${dateLabel})`, 14, 36);

        const data = getFilteredData(currentReportSubTab);
        let head = [];
        let body = [];

        if (currentReportSubTab === 'vehicles') {
          head = [['Date', 'Vehicle No.', 'Type', 'Dept', 'Transporter', 'Driver / Mobile', 'IN', 'OUT', 'Duration', 'Guard']];
          body = data.map(v => [
            v.date, v.vehicleNo, v.entryType, v.dept, v.transport,
            `${v.driver} (${v.mobile})`, formatTime(v.inTime), formatTime(v.outTime),
            calcDuration(v.inTime, v.outTime), v.guard
          ]);
        } else if (currentReportSubTab === 'visitors') {
          head = [['Pass No.', 'Date', 'Visitor Name', 'Mobile', 'Company', 'Whom to Meet', 'Purpose', 'IN', 'OUT', 'Status']];
          body = data.map(v => [
            v.id, v.date, v.name, v.mobile, v.company, v.host, v.purpose,
            formatTime(v.inTime), formatTime(v.outTime), v.status
          ]);
        } else {
          head = [['Challan No.', 'Date', 'Direction', 'Type', 'Party', 'Description', 'Qty', 'Vehicle', 'Status']];
          body = data.map(m => [
            m.challan, m.date, m.direction, m.type, m.party, m.description, m.qty, m.vehicleNo, m.status
          ]);
        }

        doc.autoTable({
          startY: 41,
          head,
          body: body.length ? body : [['No records found for selected filter']],
          theme: 'grid',
          headStyles: { fillColor: [0, 119, 200], textColor: 255, fontSize: 8 },
          styles: { fontSize: 7.5, cellPadding: 2.5 },
          alternateRowStyles: { fillColor: [241, 245, 249] }
        });

        const fileName = `BIS_Pidilite_${currentReportSubTab}_${todayISO()}.pdf`;
        doc.save(fileName);
        showToast('PDF Report downloaded!');
      } catch (err) {
        console.error(err);
        showToast('Could not generate PDF. Check connection.', true);
      }
    }

    // --------- EXPORT CSV ---------
    function exportCSV() {
      const data = getFilteredData(currentReportSubTab);
      if (!data.length) return showToast('No data to export!', true);
      const keys = Object.keys(data[0]);
      const csv = [
        keys.join(','),
        ...data.map(row => keys.map(k => `"${String(row[k] ?? '').replace(/"/g, '""')}"`).join(','))
      ].join('\n');

      const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = `BIS_Pidilite_${currentReportSubTab}_${todayISO()}.csv`;
      a.click();
      showToast('CSV exported!');
    }

    // --------- BACKUP JSON & CLEAR ---------
    function backupJSON() {
      const payload = { settings, vehicles, visitors, materials, exportedAt: new Date().toISOString() };
      const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = `BIS_Pidilite_Backup_${todayISO()}.json`;
      a.click();
      showToast('JSON backup saved!');
    }

    function confirmClearData() {
      const pwd = prompt('Type "CLEAR" to permanently delete all gate entry logs:');
      if (pwd === 'CLEAR') {
        vehicles = []; visitors = []; materials = [];
        saveAll();
        renderDashboard();
        renderReports();
        showToast('All logs cleared.');
      }
    }

    // --------- INITIALIZATION ---------
    window.addEventListener('DOMContentLoaded', () => {
      updateClock();
      setInterval(updateClock, 1000);
      applySettingsUI();
      applyLanguage();
      switchTab('dashboard');
      setReportSubTab('vehicles');
    });
  </script>
</body>
</html>
