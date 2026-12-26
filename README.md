# barber
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>منصة إدارة صالونات الحلاقة الذكية</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&display=swap" rel="stylesheet" />
  <script src="https://unpkg.com/lucide@latest"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <style>
    body {
      font-family: 'Cairo', sans-serif;
      background-color: #090d16;
      color: #f8fafc;
    }
    .gold-gradient {
      background: linear-gradient(135deg, #f59e0b 0%, #d97706 100%);
    }
    .card-bg {
      background: rgba(17, 24, 39, 0.85);
      border: 1px solid rgba(255, 255, 255, 0.08);
      backdrop-filter: blur(12px);
    }
    @media print {
      body * { visibility: hidden; }
      #printable-qr-card, #printable-qr-card * { visibility: visible; }
      #printable-qr-card {
        position: fixed;
        inset: 0;
        margin: auto;
        background: white !important;
        color: black !important;
        border: 3px solid #000 !important;
        box-shadow: none !important;
      }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Toast Notification -->
  <div id="toast" class="fixed top-5 left-1/2 -translate-x-1/2 z-50 hidden px-6 py-3 rounded-2xl shadow-2xl font-bold text-sm transition-all duration-300"></div>

  <!-- ========================================================= -->
  <!-- 1. CUSTOMER QR CHECK-IN PORTAL (?action=checkin&shop=ID)  -->
  <!-- ========================================================= -->
  <div id="customer-portal" class="hidden min-h-screen flex items-center justify-center p-4 bg-gradient-to-b from-slate-950 via-slate-900 to-black">
    <div class="w-full max-w-md card-bg rounded-3xl p-6 sm:p-8 shadow-2xl border border-amber-500/30 text-center">
      <div class="w-16 h-16 rounded-2xl gold-gradient mx-auto flex items-center justify-center text-slate-950 shadow-lg mb-4">
        <i data-lucide="scissors" class="w-8 h-8"></i>
      </div>
      <h1 id="portal-shop-name" class="text-2xl font-black text-amber-400 mb-1">صالون الحلاقة</h1>
      <p class="text-slate-400 text-sm mb-6">بوابة تسجيل الحلاقة الذكية ونظام المكافآت</p>

      <!-- Step 1: Enter Phone -->
      <div id="portal-step-phone" class="space-y-4">
        <div class="text-right">
          <label class="block text-xs font-bold text-slate-300 mb-2">أدخل رقم هاتفك لتسجيل حلاقتك اليوم:</label>
          <input type="tel" id="portal-phone-input" placeholder="0770XXXXXXX" dir="ltr"
            class="w-full bg-slate-950 border border-slate-700 focus:border-amber-500 rounded-xl px-4 py-3.5 text-center text-lg font-bold tracking-wider text-white outline-none" />
        </div>
        <button onclick="handlePortalPhoneSubmit()" class="w-full gold-gradient text-slate-950 font-black py-3.5 rounded-xl shadow-lg hover:opacity-95 transition flex items-center justify-center gap-2">
          <i data-lucide="check-circle-2" class="w-5 h-5"></i>
          <span>تسجيل الحلاقة الآن</span>
        </button>
      </div>

      <!-- Step 2: New Customer Registration -->
      <div id="portal-step-register" class="hidden space-y-4">
        <div class="bg-amber-500/10 border border-amber-500/30 rounded-xl p-3 text-xs text-amber-300 font-semibold">
          أهلاً بك! رقمك غير مسجل لدينا، اكتب اسمك لإنشاء بطاقة ولاء واحتساب أول حلاقة فوراً.
        </div>
        <div class="text-right">
          <label class="block text-xs font-bold text-slate-300 mb-2">الاسم الكامل:</label>
          <input type="text" id="portal-name-input" placeholder="مثال: علي حسين"
            class="w-full bg-slate-950 border border-slate-700 focus:border-amber-500 rounded-xl px-4 py-3 text-white font-bold outline-none" />
        </div>
        <div class="flex gap-2">
          <button onclick="resetPortal()" class="w-1/3 bg-slate-800 text-slate-300 font-bold py-3 rounded-xl">رجوع</button>
          <button onclick="handlePortalRegisterSubmit()" class="w-2/3 gold-gradient text-slate-950 font-black py-3 rounded-xl shadow-lg">تأكيد وتسجيل (1/5)</button>
        </div>
      </div>

      <!-- Step 3: Success Result -->
      <div id="portal-step-result" class="hidden space-y-5">
        <div class="w-16 h-16 rounded-full bg-emerald-500/20 text-emerald-400 flex items-center justify-center mx-auto">
          <i data-lucide="party-popper" class="w-9 h-9"></i>
        </div>
        <div>
          <h2 id="portal-res-title" class="text-xl font-black text-white"></h2>
          <p id="portal-res-sub" class="text-sm text-slate-300 mt-1"></p>
        </div>
        <div id="portal-stamps-box" class="flex justify-center gap-2 py-2"></div>
        <div id="portal-gift-alert" class="hidden bg-emerald-500/20 border border-emerald-500 text-emerald-300 p-3 rounded-xl text-sm font-black animate-pulse">
          مبروك! أكملت 5 حلقات واستحققت هديتك المجانية اليوم! أخبر الحلاق لصرفها.
        </div>
        <button onclick="resetPortal()" class="w-full bg-slate-800 hover:bg-slate-700 text-white font-bold py-3 rounded-xl text-sm">تم</button>
      </div>

      <div class="mt-6 pt-4 border-t border-slate-800">
        <button onclick="exitPortalToLogin()" class="text-xs text-slate-500 hover:text-amber-400 transition">دخول الإدارة / الحلاقين</button>
      </div>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- 2. LOGIN SCREEN (ADMIN & BARBERS)                         -->
  <!-- ========================================================= -->
  <div id="login-screen" class="min-h-screen flex items-center justify-center p-4 bg-[radial-gradient(ellipse_at_top,_var(--tw-gradient-stops))] from-slate-900 via-slate-950 to-black">
    <div class="w-full max-w-md card-bg rounded-3xl p-8 shadow-2xl border border-slate-800">
      <div class="text-center mb-8">
        <div class="w-16 h-16 rounded-2xl gold-gradient mx-auto flex items-center justify-center text-slate-950 shadow-xl mb-4">
          <i data-lucide="scissors" class="w-8 h-8"></i>
        </div>
        <h1 class="text-2xl font-black text-white">نظام إدارة الصالونات</h1>
        <p class="text-slate-400 text-sm mt-1">سجّل الدخول بحساب الآدمن أو حساب الصالون</p>
      </div>

      <form onsubmit="handleLogin(event)" class="space-y-4">
        <div>
          <label class="block text-xs font-bold text-slate-300 mb-1.5">اسم المستخدم (Username)</label>
          <div class="relative">
            <input type="text" id="login-username" required autocomplete="username" placeholder="أدخل اسم المستخدم"
              class="w-full bg-slate-950 border border-slate-700 focus:border-amber-500 rounded-xl px-4 py-3 text-white font-semibold outline-none" />
          </div>
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-300 mb-1.5">كلمة المرور (Password)</label>
          <input type="password" id="login-password" required autocomplete="current-password" placeholder="••••••••"
            class="w-full bg-slate-950 border border-slate-700 focus:border-amber-500 rounded-xl px-4 py-3 text-white font-semibold outline-none" />
        </div>
        <button type="submit" class="w-full gold-gradient text-slate-950 font-black py-3.5 rounded-xl shadow-lg hover:opacity-95 transition mt-2 flex items-center justify-center gap-2">
          <i data-lucide="log-in" class="w-5 h-5"></i>
          <span>تسجيل الدخول</span>
        </button>
      </form>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- 3. SUPER ADMIN DASHBOARD                                  -->
  <!-- ========================================================= -->
  <div id="admin-dashboard" class="hidden flex-1 flex flex-col">
    <header class="bg-slate-950/90 border-b border-slate-800 sticky top-0 z-30">
      <div class="max-w-6xl mx-auto px-4 py-4 flex items-center justify-between">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl gold-gradient flex items-center justify-center text-slate-950 font-black">
            <i data-lucide="shield-check" class="w-6 h-6"></i>
          </div>
          <div>
            <h1 class="font-black text-lg text-white">لوحة تحكم الآدمن الرئيسي</h1>
            <p class="text-xs text-amber-400">إدارة حسابات الحلاقين والصالونات المشتركة</p>
          </div>
        </div>
        <button onclick="logout()" class="bg-red-500/10 hover:bg-red-500/20 text-red-400 border border-red-500/30 px-4 py-2 rounded-xl text-xs font-bold flex items-center gap-2 transition">
          <i data-lucide="log-out" class="w-4 h-4"></i>
          <span>تسجيل خروج</span>
        </button>
      </div>
    </header>

    <main class="max-w-6xl mx-auto w-full p-4 sm:p-6 space-y-6">
      <!-- Admin Stats & Settings -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
        <div class="card-bg rounded-2xl p-5 flex items-center justify-between">
          <div>
            <p class="text-xs text-slate-400 font-bold">إجمالي الصالونات المسجلة</p>
            <h3 id="admin-total-shops" class="text-3xl font-black text-amber-400 mt-1">0</h3>
          </div>
          <div class="w-12 h-12 rounded-2xl bg-amber-500/10 text-amber-400 flex items-center justify-center">
            <i data-lucide="store" class="w-6 h-6"></i>
          </div>
        </div>

        <div class="card-bg rounded-2xl p-5 md:col-span-2 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
          <div>
            <p class="text-xs text-slate-400 font-bold">تغيير كلمة مرور الآدمن</p>
            <p class="text-xs text-slate-500 mt-0.5">حساب الآدمن الحالي: <span class="text-amber-400 font-bold">admin</span></p>
          </div>
          <div class="flex w-full sm:w-auto gap-2">
            <input type="text" id="new-admin-pass" placeholder="كلمة المرور الجديدة"
              class="bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-sm text-white outline-none flex-1" />
            <button onclick="updateAdminPassword()" class="bg-slate-800 hover:bg-slate-700 text-amber-400 font-bold px-4 py-2 rounded-xl text-xs whitespace-nowrap">تحديث الرمز</button>
          </div>
        </div>
      </div>

      <!-- Add New Barber / Salon Form -->
      <div class="card-bg rounded-3xl p-6 border border-amber-500/20">
        <h2 class="text-lg font-black text-white mb-4 flex items-center gap-2">
          <i data-lucide="user-plus" class="w-5 h-5 text-amber-400"></i>
          <span>إضافة حلاق / صالون جديد</span>
        </h2>
        <form onsubmit="addBarberAccount(event)" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3">
          <div>
            <label class="block text-xs text-slate-400 mb-1">اسم الحلاق</label>
            <input type="text" id="barber-owner-name" required placeholder="مثال: أحمد الكرخي"
              class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2.5 text-sm text-white outline-none focus:border-amber-500" />
          </div>
          <div>
            <label class="block text-xs text-slate-400 mb-1">اسم الصالون</label>
            <input type="text" id="barber-shop-name" required placeholder="مثال: صالون الفخامة"
              class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2.5 text-sm text-white outline-none focus:border-amber-500" />
          </div>
          <div>
            <label class="block text-xs text-slate-400 mb-1">اسم المستخدم (للدخول)</label>
            <input type="text" id="barber-username" required placeholder="ahmed_barber" dir="ltr"
              class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2.5 text-sm text-white outline-none focus:border-amber-500" />
          </div>
          <div>
            <label class="block text-xs text-slate-400 mb-1">كلمة المرور (الرمز)</label>
            <input type="text" id="barber-password" required placeholder="123456" dir="ltr"
              class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2.5 text-sm text-white outline-none focus:border-amber-500" />
          </div>
          <div class="flex items-end">
            <button type="submit" class="w-full gold-gradient text-slate-950 font-black py-2.5 px-4 rounded-xl shadow-lg hover:opacity-95 transition text-sm flex items-center justify-center gap-1.5">
              <i data-lucide="plus-circle" class="w-4 h-4"></i>
              <span>إنشاء الحساب</span>
            </button>
          </div>
        </form>
      </div>

      <!-- Barbers List -->
      <div class="card-bg rounded-3xl p-6">
        <h2 class="text-lg font-black text-white mb-4">قائمة الصالونات والحلاقين المفعّلين</h2>
        <div id="admin-shops-list" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
      </div>
    </main>
  </div>

  <!-- ========================================================= -->
  <!-- 4. BARBER SHOP DASHBOARD                                  -->
  <!-- ========================================================= -->
  <div id="barber-dashboard" class="hidden flex-1 flex flex-col">
    <!-- Top Navbar -->
    <header class="bg-slate-950/90 border-b border-slate-800 sticky top-0 z-30">
      <div class="max-w-7xl mx-auto px-4 py-3.5 flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-3">
          <div class="w-11 h-11 rounded-2xl gold-gradient flex items-center justify-center text-slate-950 shadow-lg">
            <i data-lucide="scissors" class="w-6 h-6"></i>
          </div>
          <div>
            <h1 id="header-shop-name" class="font-black text-lg sm:text-xl text-white">اسم الصالون</h1>
            <p class="text-xs text-slate-400">إدارة: <span id="header-barber-name" class="text-amber-400 font-bold"></span> • عرض كل 5 حلقات = هدية</p>
          </div>
        </div>

        <div class="flex items-center gap-2">
          <button onclick="openAddCustomerModal()" class="gold-gradient text-slate-950 font-black px-4 py-2.5 rounded-xl text-xs sm:text-sm flex items-center gap-1.5 shadow-lg">
            <i data-lucide="user-plus" class="w-4 h-4"></i>
            <span>زبون جديد</span>
          </button>
          <button onclick="logout()" class="bg-slate-800 hover:bg-red-500/20 text-slate-300 hover:text-red-400 px-3.5 py-2.5 rounded-xl text-xs font-bold flex items-center gap-1.5 transition">
            <i data-lucide="log-out" class="w-4 h-4"></i>
            <span>خروج</span>
          </button>
        </div>
      </div>

      <!-- Navigation Tabs -->
      <div class="max-w-7xl mx-auto px-4 flex gap-2 overflow-x-auto pb-3 pt-1">
        <button onclick="switchBarberTab('customers')" id="tab-btn-customers" class="barber-tab px-4 py-2 rounded-xl text-xs font-bold bg-amber-500 text-slate-950 whitespace-nowrap">الزبائن وبطاقات الولاء</button>
        <button onclick="switchBarberTab('qr')" id="tab-btn-qr" class="barber-tab px-4 py-2 rounded-xl text-xs font-bold bg-slate-800/80 text-slate-300 whitespace-nowrap flex items-center gap-1.5">
          <i data-lucide="qr-code" class="w-4 h-4"></i> باركود المحل للطباعة
        </button>
        <button onclick="switchBarberTab('late')" id="tab-btn-late" class="barber-tab px-4 py-2 rounded-xl text-xs font-bold bg-slate-800/80 text-slate-300 whitespace-nowrap flex items-center gap-1.5">
          <span>متابعة المتأخرين (+14 يوم)</span>
          <span id="late-badge" class="bg-red-500 text-white text-[10px] px-1.5 py-0.5 rounded-full">0</span>
        </button>
        <button onclick="switchBarberTab('services')" id="tab-btn-services" class="barber-tab px-4 py-2 rounded-xl text-xs font-bold bg-slate-800/80 text-slate-300 whitespace-nowrap">الخدمات والهدايا</button>
        <button onclick="switchBarberTab('logs')" id="tab-btn-logs" class="barber-tab px-4 py-2 rounded-xl text-xs font-bold bg-slate-800/80 text-slate-300 whitespace-nowrap">سجل الحلاقات</button>
      </div>
    </header>

    <main class="max-w-7xl mx-auto w-full p-4 sm:p-6 space-y-6 flex-1">
      <!-- KPI Stats -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
        <div class="card-bg rounded-2xl p-4">
          <p class="text-xs text-slate-400">إجمالي الزبائن</p>
          <h3 id="stat-customers" class="text-2xl font-black text-white mt-1">0</h3>
        </div>
        <div class="card-bg rounded-2xl p-4">
          <p class="text-xs text-slate-400">حلاقات اليوم</p>
          <h3 id="stat-today" class="text-2xl font-black text-amber-400 mt-1">0</h3>
        </div>
        <div class="card-bg rounded-2xl p-4">
          <p class="text-xs text-slate-400">مستحقون للهدايا الآن</p>
          <h3 id="stat-gifts" class="text-2xl font-black text-emerald-400 mt-1">0</h3>
        </div>
        <div class="card-bg rounded-2xl p-4">
          <p class="text-xs text-slate-400">إجمالي الإيرادات (د.ع)</p>
          <h3 id="stat-revenue" class="text-2xl font-black text-sky-400 mt-1">0</h3>
        </div>
      </div>

      <!-- TAB 1: CUSTOMERS -->
      <section id="tab-customers" class="space-y-4">
        <div class="flex flex-col sm:flex-row gap-3">
          <div class="relative flex-1">
            <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute right-3.5 top-3.5"></i>
            <input type="text" id="search-customer" oninput="renderCustomers()" placeholder="ابحث باسم الزبون أو رقم هاتفه..."
              class="w-full bg-slate-900 border border-slate-700 rounded-xl pr-10 pl-4 py-2.5 text-sm text-white outline-none focus:border-amber-500" />
          </div>
          <select id="filter-customer" onchange="renderCustomers()" class="bg-slate-900 border border-slate-700 rounded-xl px-4 py-2.5 text-sm text-white outline-none">
            <option value="all">جميع الزبائن</option>
            <option value="ready">مستحقون للهدية (5/5)</option>
            <option value="late">متأخرون (+14 يوم)</option>
          </select>
        </div>

        <div id="customers-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
      </section>

      <!-- TAB 2: QR CODE -->
      <section id="tab-qr" class="hidden">
        <div class="max-w-xl mx-auto space-y-4">
          <div id="printable-qr-card" class="card-bg rounded-3xl p-8 text-center border-2 border-amber-500/40 shadow-2xl">
            <div class="w-14 h-14 rounded-2xl gold-gradient mx-auto flex items-center justify-center text-slate-950 mb-3">
              <i data-lucide="scissors" class="w-7 h-7"></i>
            </div>
            <h2 id="qr-shop-title" class="text-2xl font-black text-amber-400">صالون الحلاقة</h2>
            <p class="text-sm text-slate-300 mt-1 mb-6">امسح الباركود بكاميرا هاتفك بعد الحلاقة لتسجيل زيارتك والحصول على هديتك المجانية</p>

            <div class="bg-white p-4 rounded-2xl inline-block shadow-inner">
              <div id="shop-qrcode"></div>
            </div>

            <div class="mt-6 bg-amber-500/10 border border-amber-500/30 rounded-xl py-2.5 px-4 inline-block">
              <span class="text-amber-400 font-black text-sm">كل 5 حلقات = حلاقة أو خدمة مجانية هدية!</span>
            </div>
          </div>

          <div class="card-bg rounded-2xl p-4 space-y-3">
            <label class="block text-xs font-bold text-slate-300">رابط الموقع المستضاف (GitHub Pages):</label>
            <div class="flex gap-2">
              <input type="url" id="base-url-input" dir="ltr" value="https://mmoml6638-png.github.io/barber/"
                class="flex-1 bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-xs text-slate-200 outline-none" />
              <button onclick="saveBaseUrl()" class="bg-amber-500 text-slate-950 font-bold px-4 py-2 rounded-xl text-xs">تحديث الباركود</button>
            </div>
            <button onclick="window.print()" class="w-full bg-slate-800 hover:bg-slate-700 text-white font-bold py-3 rounded-xl text-sm flex items-center justify-center gap-2">
              <i data-lucide="printer" class="w-4 h-4"></i>
              <span>طباعة ملصق الباركود للمحل</span>
            </button>
          </div>
        </div>
      </section>

      <!-- TAB 3: LATE CUSTOMERS (+14 DAYS) -->
      <section id="tab-late" class="hidden space-y-4">
        <div class="card-bg rounded-2xl p-5">
          <label class="block text-xs font-bold text-amber-400 mb-2">قالب رسالة التذكير عبر واتساب (يُستخدم {name} لاسم الزبون و {left} للحلقات المتبقية):</label>
          <div class="flex flex-col sm:flex-row gap-2">
            <input type="text" id="whatsapp-template-input"
              class="flex-1 bg-slate-950 border border-slate-700 rounded-xl px-4 py-2.5 text-sm text-white outline-none" />
            <button onclick="saveWhatsappTemplate()" class="gold-gradient text-slate-950 font-bold px-5 py-2.5 rounded-xl text-xs">حفظ الرسالة</button>
          </div>
        </div>
        <div id="late-customers-list" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
      </section>

      <!-- TAB 4: SERVICES & GIFTS -->
      <section id="tab-services" class="hidden grid grid-cols-1 md:grid-cols-2 gap-6">
        <div class="card-bg rounded-2xl p-5 space-y-4">
          <h3 class="font-black text-lg text-amber-400">قائمة الخدمات والأسعار</h3>
          <div class="flex gap-2">
            <input type="text" id="new-service-name" placeholder="اسم الخدمة (مثال: حلاقة شعر ولحية)" class="flex-1 bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-sm text-white" />
            <input type="number" id="new-service-price" placeholder="السعر" class="w-28 bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-sm text-white" />
            <button onclick="addService()" class="gold-gradient text-slate-950 font-bold px-4 rounded-xl text-sm">إضافة</button>
          </div>
          <div id="services-list" class="space-y-2"></div>
        </div>

        <div class="card-bg rounded-2xl p-5 space-y-4">
          <h3 class="font-black text-lg text-emerald-400">قائمة الهدايا المتاحة (عند إكمال 5 حلقات)</h3>
          <div class="flex gap-2">
            <input type="text" id="new-gift-name" placeholder="اسم الهدية (مثال: تنظيف بشرة مجاني)" class="flex-1 bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-sm text-white" />
            <button onclick="addGift()" class="bg-emerald-500 text-slate-950 font-bold px-4 rounded-xl text-sm">إضافة</button>
          </div>
          <div id="gifts-list" class="space-y-2"></div>
        </div>
      </section>

      <!-- TAB 5: LOGS -->
      <section id="tab-logs" class="hidden">
        <div class="card-bg rounded-2xl p-5 overflow-x-auto">
          <h3 class="font-black text-lg mb-4">سجل العمليات والحلاقات</h3>
          <table class="w-full text-right text-sm">
            <thead>
              <tr class="border-b border-slate-800 text-slate-400 text-xs">
                <th class="pb-3">الزبون</th>
                <th class="pb-3">الخدمة / العملية</th>
                <th class="pb-3">المبلغ</th>
                <th class="pb-3">التاريخ والوقت</th>
              </tr>
            </thead>
            <tbody id="logs-table-body" class="divide-y divide-slate-800/60"></tbody>
          </table>
        </div>
      </section>
    </main>
  </div>

  <!-- MODAL: ADD CUSTOMER -->
  <div id="add-customer-modal" class="fixed inset-0 bg-black/80 hidden items-center justify-center p-4 z-50">
    <div class="card-bg rounded-3xl p-6 w-full max-w-md border border-slate-700 space-y-4">
      <div class="flex justify-between items-center">
        <h3 class="font-black text-lg text-amber-400">إضافة زبون جديد</h3>
        <button onclick="closeAddCustomerModal()" class="text-slate-400 hover:text-white"><i data-lucide="x" class="w-5 h-5"></i></button>
      </div>
      <div class="space-y-3">
        <div>
          <label class="block text-xs text-slate-300 mb-1">اسم الزبون</label>
          <input type="text" id="cust-name" placeholder="الاسم الكامل" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2.5 text-sm text-white" />
        </div>
        <div>
          <label class="block text-xs text-slate-300 mb-1">رقم الهاتف (واتساب)</label>
          <input type="tel" id="cust-phone" placeholder="0770XXXXXXX" dir="ltr" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2.5 text-sm text-white text-right" />
        </div>
        <label class="flex items-center gap-2 text-xs text-slate-300 pt-1">
          <input type="checkbox" id="cust-first-cut" checked class="accent-amber-500 w-4 h-4" />
          <span>احتساب حلاقة أولى له الآن (1/5)</span>
        </label>
      </div>
      <button onclick="saveNewCustomer()" class="w-full gold-gradient text-slate-950 font-black py-3 rounded-xl">حفظ الزبون</button>
    </div>
  </div>

  <!-- MODAL: RECORD HAIRCUT -->
  <div id="haircut-modal" class="fixed inset-0 bg-black/80 hidden items-center justify-center p-4 z-50">
    <div class="card-bg rounded-3xl p-6 w-full max-w-md border border-slate-700 space-y-4">
      <div class="flex justify-between items-center">
        <h3 class="font-black text-lg text-white">تسجيل حلاقة لـ <span id="hc-cust-name" class="text-amber-400"></span></h3>
        <button onclick="closeHaircutModal()" class="text-slate-400 hover:text-white"><i data-lucide="x" class="w-5 h-5"></i></button>
      </div>
      <div>
        <label class="block text-xs text-slate-300 mb-1.5">اختر الخدمة:</label>
        <select id="hc-service-select" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-3 text-sm text-white outline-none"></select>
      </div>
      <button onclick="confirmHaircut()" class="w-full gold-gradient text-slate-950 font-black py-3 rounded-xl">تأكيد وختم البطاقة</button>
    </div>
  </div>

  <!-- MODAL: REDEEM GIFT -->
  <div id="gift-modal" class="fixed inset-0 bg-black/80 hidden items-center justify-center p-4 z-50">
    <div class="card-bg rounded-3xl p-6 w-full max-w-md border border-emerald-500/40 space-y-4">
      <div class="flex justify-between items-center">
        <h3 class="font-black text-lg text-emerald-400">صرف هدية مجانية</h3>
        <button onclick="closeGiftModal()" class="text-slate-400 hover:text-white"><i data-lucide="x" class="w-5 h-5"></i></button>
      </div>
      <p class="text-xs text-slate-300">أكمل الزبون <span id="gift-cust-name" class="font-bold text-white"></span> 5 حلقات. اختر الهدية لصفر العداد:</p>
      <select id="gift-select" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-3 text-sm text-white outline-none"></select>
      <button onclick="confirmRedeemGift()" class="w-full bg-emerald-500 text-slate-950 font-black py-3 rounded-xl">تأكيد تسليم الهدية</button>
    </div>
  </div>

  <script>
    // =========================================================
    // STATE & STORAGE MANAGEMENT (ZERO DEFAULT DATA)
    // =========================================================
    const STORAGE_KEY = 'barber_saas_platform_v1';

    function loadPlatformData() {
      const raw = localStorage.getItem(STORAGE_KEY);
      if (raw) {
        return JSON.parse(raw);
      }
      const initial = {
        adminPassword: 'admin123',
        baseUrl: 'https://mmoml6638-png.github.io/barber/',
        shops: [] // { id, barberName, shopName, username, password, customers: [], services: [], gifts: [], logs: [], whatsappTemplate }
      };
      localStorage.setItem(STORAGE_KEY, JSON.stringify(initial));
      return initial;
    }

    function savePlatformData(data) {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
    }

    let platform = loadPlatformData();
    let currentSession = JSON.parse(sessionStorage.getItem('barber_session') || 'null');
    let activeShopId = null;
    let selectedCustomerId = null;

    function showToast(msg, type = 'success') {
      const t = document.getElementById('toast');
      t.textContent = msg;
      t.className = `fixed top-5 left-1/2 -translate-x-1/2 z-50 px-6 py-3 rounded-2xl shadow-2xl font-bold text-sm transition-all duration-300 ${
        type === 'error' ? 'bg-red-600 text-white' : 'bg-emerald-500 text-slate-950'
      }`;
      t.classList.remove('hidden');
      setTimeout(() => t.classList.add('hidden'), 3200);
    }

    // =========================================================
    // INITIALIZATION & ROUTING
    // =========================================================
    window.addEventListener('DOMContentLoaded', () => {
      lucide.createIcons();
      const params = new URLSearchParams(window.location.search);
      if (params.get('action') === 'checkin') {
        initCustomerPortal(params.get('shop'));
        return;
      }
      restoreSession();
    });

    function restoreSession() {
      document.getElementById('customer-portal').classList.add('hidden');
      if (!currentSession) {
        document.getElementById('login-screen').classList.remove('hidden');
        document.getElementById('admin-dashboard').classList.add('hidden');
        document.getElementById('barber-dashboard').classList.add('hidden');
        return;
      }

      document.getElementById('login-screen').classList.add('hidden');
      if (currentSession.role === 'admin') {
        document.getElementById('admin-dashboard').classList.remove('hidden');
        document.getElementById('barber-dashboard').classList.add('hidden');
        renderAdminDashboard();
      } else if (currentSession.role === 'barber') {
        const shop = platform.shops.find(s => s.id === currentSession.shopId);
        if (!shop) {
          logout();
          return;
        }
        activeShopId = shop.id;
        document.getElementById('admin-dashboard').classList.add('hidden');
        document.getElementById('barber-dashboard').classList.remove('hidden');
        renderBarberDashboard();
      }
    }

    // =========================================================
    // AUTHENTICATION (ADMIN & BARBER)
    // =========================================================
    function handleLogin(e) {
      e.preventDefault();
      const username = document.getElementById('login-username').value.trim();
      const password = document.getElementById('login-password').value.trim();

      if (username === 'admin' && password === platform.adminPassword) {
        currentSession = { role: 'admin' };
        sessionStorage.setItem('barber_session', JSON.stringify(currentSession));
        showToast('أهلاً بك في لوحة تحكم الآدمن');
        restoreSession();
        return;
      }

      const shop = platform.shops.find(s => s.username.toLowerCase() === username.toLowerCase() && s.password === password);
      if (shop) {
        currentSession = { role: 'barber', shopId: shop.id };
        sessionStorage.setItem('barber_session', JSON.stringify(currentSession));
        showToast(`أهلاً بك في ${shop.shopName}`);
        restoreSession();
        return;
      }

      showToast('اسم المستخدم أو كلمة المرور غير صحيحة!', 'error');
    }

    function logout() {
      currentSession = null;
      activeShopId = null;
      sessionStorage.removeItem('barber_session');
      document.getElementById('login-username').value = '';
      document.getElementById('login-password').value = '';
      restoreSession();
    }

    // =========================================================
    // SUPER ADMIN FUNCTIONS
    // =========================================================
    function updateAdminPassword() {
      const np = document.getElementById('new-admin-pass').value.trim();
      if (np.length < 4) return showToast('أدخل كلمة مرور من 4 أحرف على الأقل', 'error');
      platform.adminPassword = np;
      savePlatformData(platform);
      document.getElementById('new-admin-pass').value = '';
      showToast('تم تحديث كلمة مرور الآدمن بنجاح');
    }

    function addBarberAccount(e) {
      e.preventDefault();
      const barberName = document.getElementById('barber-owner-name').value.trim();
      const shopName = document.getElementById('barber-shop-name').value.trim();
      const username = document.getElementById('barber-username').value.trim();
      const password = document.getElementById('barber-password').value.trim();

      if (username.toLowerCase() === 'admin' || platform.shops.some(s => s.username.toLowerCase() === username.toLowerCase())) {
        return showToast('اسم المستخدم مستخدم مسبقاً، اختر اسماً آخر', 'error');
      }

      const newShop = {
        id: 'shop_' + Date.now(),
        barberName,
        shopName,
        username,
        password,
        customers: [],
        services: [
          { id: 'srv_1', name: 'حلاقة شعر ولحية', price: 10000 },
          { id: 'srv_2', name: 'حلاقة شعر فقط', price: 7000 }
        ],
        gifts: [
          { id: 'gft_1', name: 'حلاقة مجانية كاملة' },
          { id: 'gft_2', name: 'تنظيف بشرة + ماسك' }
        ],
        logs: [],
        whatsappTemplate: `مرحباً {name}، اشتقنالك في ${shopName}! مر أكثر من أسبوعين على آخر زيارة لك، متبقي لك {left} حلقات فقط للحصول على هديتك المجانية.`
      };

      platform.shops.push(newShop);
      savePlatformData(platform);
      e.target.reset();
      renderAdminDashboard();
      showToast(`تم إنشاء حساب ${shopName} بنجاح`);
    }

    function deleteShop(shopId) {
      if (!confirm('هل أنت متأكد من حذف هذا الصالون وجميع بياناته نهائياً؟')) return;
      platform.shops = platform.shops.filter(s => s.id !== shopId);
      savePlatformData(platform);
      renderAdminDashboard();
      showToast('تم حذف حساب الصالون');
    }

    function renderAdminDashboard() {
      document.getElementById('admin-total-shops').textContent = platform.shops.length;
      const list = document.getElementById('admin-shops-list');
      if (platform.shops.length === 0) {
        list.innerHTML = `<div class="col-span-full text-center py-10 text-slate-500 text-sm">لا يوجد حلاقون مضافون حالياً. استخدم النموذج أعلاه لإضافة أول صالون.</div>`;
        return;
      }

      list.innerHTML = platform.shops.map(s => `
        <div class="bg-slate-950/90 border border-slate-800 rounded-2xl p-5 flex flex-col justify-between gap-4">
          <div>
            <div class="flex items-start justify-between gap-2">
              <h3 class="font-black text-lg text-amber-400">${s.shopName}</h3>
              <span class="text-[11px] bg-emerald-500/10 text-emerald-400 px-2.5 py-0.5 rounded-full font-bold">نشط</span>
            </div>
            <p class="text-xs text-slate-300 mt-1">الحلاق: <span class="font-bold text-white">${s.barberName}</span></p>
            <div class="mt-3 bg-slate-900 rounded-xl p-3 text-xs space-y-1 border border-slate-800">
              <div class="flex justify-between"><span class="text-slate-400">اليوزر:</span><span class="font-mono text-amber-300 font-bold">${s.username}</span></div>
              <div class="flex justify-between"><span class="text-slate-400">الرمز:</span><span class="font-mono text-white font-bold">${s.password}</span></div>
              <div class="flex justify-between"><span class="text-slate-400">الزبائن المسجلون:</span><span class="font-bold text-sky-400">${s.customers.length}</span></div>
            </div>
          </div>
          <button onclick="deleteShop('${s.id}')" class="w-full bg-red-500/10 hover:bg-red-500/20 text-red-400 py-2 rounded-xl text-xs font-bold transition">حذف الصالون</button>
        </div>
      `).join('');
      lucide.createIcons();
    }

    // =========================================================
    // BARBER SHOP DASHBOARD FUNCTIONS
    // =========================================================
    function getActiveShop() {
      return platform.shops.find(s => s.id === activeShopId);
    }

    function renderBarberDashboard() {
      const shop = getActiveShop();
      if (!shop) return;

      document.getElementById('header-shop-name').textContent = shop.shopName;
      document.getElementById('header-barber-name').textContent = shop.barberName;
      document.getElementById('qr-shop-title').textContent = shop.shopName;
      document.getElementById('base-url-input').value = platform.baseUrl;
      document.getElementById('whatsapp-template-input').value = shop.whatsappTemplate;

      updateStats();
      renderCustomers();
      renderServicesAndGifts();
      renderLogs();
      generateShopQR();
      lucide.createIcons();
    }

    function switchBarberTab(tabName) {
      ['customers', 'qr', 'late', 'services', 'logs'].forEach(t => {
        document.getElementById(`tab-${t}`).classList.add('hidden');
        const btn = document.getElementById(`tab-btn-${t}`);
        btn.classList.remove('bg-amber-500', 'text-slate-950');
        btn.classList.add('bg-slate-800/80', 'text-slate-300');
      });
      document.getElementById(`tab-${tabName}`).classList.remove('hidden');
      const activeBtn = document.getElementById(`tab-btn-${tabName}`);
      activeBtn.classList.remove('bg-slate-800/80', 'text-slate-300');
      activeBtn.classList.add('bg-amber-500', 'text-slate-950');
    }

    function daysSince(dateStr) {
      if (!dateStr) return 0;
      const diff = Date.now() - new Date(dateStr).getTime();
      return Math.floor(diff / (1000 * 60 * 60 * 24));
    }

    function updateStats() {
      const shop = getActiveShop();
      const todayStr = new Date().toISOString().slice(0, 10);
      const todayCuts = shop.logs.filter(l => l.type === 'cut' && l.date.startsWith(todayStr)).length;
      const readyGifts = shop.customers.filter(c => c.cuts >= 5).length;
      const revenue = shop.logs.reduce((sum, l) => sum + (Number(l.price) || 0), 0);
      const lateCount = shop.customers.filter(c => daysSince(c.lastVisit) >= 14).length;

      document.getElementById('stat-customers').textContent = shop.customers.length;
      document.getElementById('stat-today').textContent = todayCuts;
      document.getElementById('stat-gifts').textContent = readyGifts;
      document.getElementById('stat-revenue').textContent = revenue.toLocaleString();
      document.getElementById('late-badge').textContent = lateCount;
      renderLateCustomers();
    }

    function renderCustomers() {
      const shop = getActiveShop();
      const q = document.getElementById('search-customer').value.trim().toLowerCase();
      const filter = document.getElementById('filter-customer').value;
      const grid = document.getElementById('customers-grid');

      let filtered = shop.customers.filter(c =>
        c.name.toLowerCase().includes(q) || c.phone.includes(q)
      );

      if (filter === 'ready') filtered = filtered.filter(c => c.cuts >= 5);
      if (filter === 'late') filtered = filtered.filter(c => daysSince(c.lastVisit) >= 14);

      if (filtered.length === 0) {
        grid.innerHTML = `<div class="col-span-full text-center py-12 text-slate-500 text-sm">لا يوجد زبائن مطابقون حالياً.</div>`;
        return;
      }

      grid.innerHTML = filtered.map(c => {
        const isReady = c.cuts >= 5;
        const days = daysSince(c.lastVisit);
        const stamps = Array.from({ length: 5 }, (_, i) => {
          const filled = i < c.cuts;
          return `<div class="w-9 h-9 rounded-full flex items-center justify-center font-black text-xs border ${
            filled ? 'gold-gradient text-slate-950 border-amber-300 shadow' : 'bg-slate-950 text-slate-600 border-slate-800'
          }">${i === 4 ? '🎁' : i + 1}</div>`;
        }).join('');

        return `
          <div class="card-bg rounded-2xl p-5 flex flex-col justify-between gap-4 border ${isReady ? 'border-emerald-500/60' : 'border-slate-800'}">
            <div>
              <div class="flex justify-between items-start">
                <div>
                  <h4 class="font-black text-base text-white">${c.name}</h4>
                  <p class="text-xs text-slate-400 font-mono mt-0.5">${c.phone}</p>
                </div>
                <span class="text-[11px] px-2.5 py-1 rounded-full font-bold ${days >= 14 ? 'bg-red-500/20 text-red-400' : 'bg-slate-800 text-slate-300'}">
                  ${days === 0 ? 'زار اليوم' : `منذ ${days} يوم`}
                </span>
              </div>

              <div class="flex justify-between items-center my-4 bg-slate-950/70 p-3 rounded-xl border border-slate-800/80">
                ${stamps}
              </div>
              <p class="text-[11px] text-slate-400">إجمالي الهدايا المستلمة: <span class="text-amber-400 font-bold">${c.totalGifts || 0}</span></p>
            </div>

            <div class="flex gap-2">
              ${isReady
                ? `<button onclick="openGiftModal('${c.id}')" class="flex-1 bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-black py-2.5 rounded-xl text-xs animate-pulse">صرف الهدية الآن 🎁</button>`
                : `<button onclick="openHaircutModal('${c.id}')" class="flex-1 gold-gradient text-slate-950 font-black py-2.5 rounded-xl text-xs">+ تسجيل حلاقة</button>`
              }
              <button onclick="deleteCustomer('${c.id}')" class="bg-slate-800 hover:bg-red-500/20 text-slate-400 hover:text-red-400 px-3 rounded-xl text-xs">
                <i data-lucide="trash-2" class="w-4 h-4"></i>
              </button>
            </div>
          </div>
        `;
      }).join('');
      lucide.createIcons();
    }

    function openAddCustomerModal() {
      document.getElementById('cust-name').value = '';
      document.getElementById('cust-phone').value = '';
      document.getElementById('add-customer-modal').classList.remove('hidden');
      document.getElementById('add-customer-modal').classList.add('flex');
    }
    function closeAddCustomerModal() {
      document.getElementById('add-customer-modal').classList.add('hidden');
      document.getElementById('add-customer-modal').classList.remove('flex');
    }

    function saveNewCustomer() {
      const shop = getActiveShop();
      const name = document.getElementById('cust-name').value.trim();
      const phone = document.getElementById('cust-phone').value.trim();
      const firstCut = document.getElementById('cust-first-cut').checked;

      if (!name || !phone) return showToast('يرجى إدخال الاسم ورقم الهاتف', 'error');
      if (shop.customers.some(c => c.phone === phone)) return showToast('رقم الهاتف مسجل مسبقاً!', 'error');

      const defaultPrice = shop.services[0]?.price || 0;
      const newCust = {
        id: 'cust_' + Date.now(),
        name,
        phone,
        cuts: firstCut ? 1 : 0,
        totalGifts: 0,
        lastVisit: new Date().toISOString()
      };

      shop.customers.unshift(newCust);
      if (firstCut) {
        shop.logs.unshift({
          customerName: name,
          action: shop.services[0]?.name || 'حلاقة أولى',
          price: defaultPrice,
          type: 'cut',
          date: new Date().toISOString()
        });
      }

      savePlatformData(platform);
      closeAddCustomerModal();
      renderBarberDashboard();
      showToast('تمت إضافة الزبون بنجاح');
    }

    function openHaircutModal(custId) {
      const shop = getActiveShop();
      const cust = shop.customers.find(c => c.id === custId);
      if (!cust) return;
      selectedCustomerId = custId;
      document.getElementById('hc-cust-name').textContent = cust.name;
      document.getElementById('hc-service-select').innerHTML = shop.services.map(s =>
        `<option value="${s.id}">${s.name} (${Number(s.price).toLocaleString()} د.ع)</option>`
      ).join('');
      document.getElementById('haircut-modal').classList.remove('hidden');
      document.getElementById('haircut-modal').classList.add('flex');
    }
    function closeHaircutModal() {
      document.getElementById('haircut-modal').classList.add('hidden');
      document.getElementById('haircut-modal').classList.remove('flex');
    }

    function confirmHaircut() {
      const shop = getActiveShop();
      const cust = shop.customers.find(c => c.id === selectedCustomerId);
      const srvId = document.getElementById('hc-service-select').value;
      const srv = shop.services.find(s => s.id === srvId) || { name: 'حلاقة', price: 0 };

      cust.cuts = Math.min(5, (cust.cuts || 0) + 1);
      cust.lastVisit = new Date().toISOString();
      shop.logs.unshift({
        customerName: cust.name,
        action: srv.name,
        price: srv.price,
        type: 'cut',
        date: new Date().toISOString()
      });

      savePlatformData(platform);
      closeHaircutModal();
      renderBarberDashboard();
      showToast(cust.cuts >= 5 ? `أكمل ${cust.name} 5 حلقات واستحق هدية!` : `تم تسجيل الحلاقة (${cust.cuts}/5)`);
    }

    function openGiftModal(custId) {
      const shop = getActiveShop();
      const cust = shop.customers.find(c => c.id === custId);
      if (!cust) return;
      selectedCustomerId = custId;
      document.getElementById('gift-cust-name').textContent = cust.name;
      document.getElementById('gift-select').innerHTML = shop.gifts.map(g =>
        `<option value="${g.name}">${g.name}</option>`
      ).join('');
      document.getElementById('gift-modal').classList.remove('hidden');
      document.getElementById('gift-modal').classList.add('flex');
    }
    function closeGiftModal() {
      document.getElementById('gift-modal').classList.add('hidden');
      document.getElementById('gift-modal').classList.remove('flex');
    }

    function confirmRedeemGift() {
      const shop = getActiveShop();
      const cust = shop.customers.find(c => c.id === selectedCustomerId);
      const giftName = document.getElementById('gift-select').value || 'هدية مجانية';

      cust.cuts = 0;
      cust.totalGifts = (cust.totalGifts || 0) + 1;
      cust.lastVisit = new Date().toISOString();
      shop.logs.unshift({
        customerName: cust.name,
        action: `صرف هدية: ${giftName}`,
        price: 0,
        type: 'gift',
        date: new Date().toISOString()
      });

      savePlatformData(platform);
      closeGiftModal();
      renderBarberDashboard();
      showToast('تم صرف الهدية وتصفير العداد بنجاح');
    }

    function deleteCustomer(custId) {
      if (!confirm('حذف هذا الزبون؟')) return;
      const shop = getActiveShop();
      shop.customers = shop.customers.filter(c => c.id !== custId);
      savePlatformData(platform);
      renderBarberDashboard();
    }

    // QR Generation
    function saveBaseUrl() {
      const url = document.getElementById('base-url-input').value.trim();
      if (!url) return;
      platform.baseUrl = url;
      savePlatformData(platform);
      generateShopQR();
      showToast('تم تحديث رابط الباركود');
    }

    function generateShopQR() {
      const shop = getActiveShop();
      const container = document.getElementById('shop-qrcode');
      container.innerHTML = '';
      const cleanBase = platform.baseUrl.replace(/\/$/, '');
      const fullUrl = `${cleanBase}/?action=checkin&shop=${shop.id}`;
      new QRCode(container, {
        text: fullUrl,
        width: 210,
        height: 210,
        colorDark: '#000000',
        colorLight: '#ffffff',
        correctLevel: QRCode.CorrectLevel.H
      });
    }

    // Late Customers & WhatsApp
    function saveWhatsappTemplate() {
      const shop = getActiveShop();
      shop.whatsappTemplate = document.getElementById('whatsapp-template-input').value.trim();
      savePlatformData(platform);
      showToast('تم حفظ نص الرسالة');
    }

    function renderLateCustomers() {
      const shop = getActiveShop();
      const list = document.getElementById('late-customers-list');
      const late = shop.customers.filter(c => daysSince(c.lastVisit) >= 14);

      if (late.length === 0) {
        list.innerHTML = `<div class="col-span-full card-bg rounded-2xl p-8 text-center text-slate-400 text-sm">ممتاز! لا يوجد زبائن متأخرون أكثر من 14 يوماً حالياً.</div>`;
        return;
      }

      list.innerHTML = late.map(c => {
        const days = daysSince(c.lastVisit);
        const left = Math.max(0, 5 - c.cuts);
        const msg = shop.whatsappTemplate.replace('{name}', c.name).replace('{left}', left);
        let cleanPhone = c.phone.replace(/\D/g, '');
        if (cleanPhone.startsWith('0')) cleanPhone = '964' + cleanPhone.slice(1);
        const waUrl = `https://wa.me/${cleanPhone}?text=${encodeURIComponent(msg)}`;

        return `
          <div class="card-bg rounded-2xl p-5 flex items-center justify-between gap-4 border border-red-500/30">
            <div>
              <h4 class="font-bold text-white">${c.name}</h4>
              <p class="text-xs text-red-400 mt-0.5">غائب منذ ${days} يوم • رصيده (${c.cuts}/5)</p>
            </div>
            <a href="${waUrl}" target="_blank" class="bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-black px-4 py-2.5 rounded-xl text-xs flex items-center gap-1.5 whitespace-nowrap">
              <i data-lucide="send" class="w-4 h-4"></i>
              <span>إرسال واتساب</span>
            </a>
          </div>
        `;
      }).join('');
      lucide.createIcons();
    }

    // Services & Gifts
    function renderServicesAndGifts() {
      const shop = getActiveShop();
      document.getElementById('services-list').innerHTML = shop.services.map(s => `
        <div class="flex justify-between items-center bg-slate-950 px-4 py-2.5 rounded-xl border border-slate-800 text-sm">
          <span>${s.name} <strong class="text-amber-400 mr-2">${Number(s.price).toLocaleString()} د.ع</strong></span>
          <button onclick="removeService('${s.id}')" class="text-red-400 text-xs">حذف</button>
        </div>
      `).join('');

      document.getElementById('gifts-list').innerHTML = shop.gifts.map(g => `
        <div class="flex justify-between items-center bg-slate-950 px-4 py-2.5 rounded-xl border border-slate-800 text-sm">
          <span>🎁 ${g.name}</span>
          <button onclick="removeGift('${g.id}')" class="text-red-400 text-xs">حذف</button>
        </div>
      `).join('');
    }

    function addService() {
      const shop = getActiveShop();
      const name = document.getElementById('new-service-name').value.trim();
      const price = Number(document.getElementById('new-service-price').value);
      if (!name) return;
      shop.services.push({ id: 'srv_' + Date.now(), name, price: price || 0 });
      savePlatformData(platform);
      document.getElementById('new-service-name').value = '';
      document.getElementById('new-service-price').value = '';
      renderServicesAndGifts();
    }

    function removeService(id) {
      const shop = getActiveShop();
      shop.services = shop.services.filter(s => s.id !== id);
      savePlatformData(platform);
      renderServicesAndGifts();
    }

    function addGift() {
      const shop = getActiveShop();
      const name = document.getElementById('new-gift-name').value.trim();
      if (!name) return;
      shop.gifts.push({ id: 'gft_' + Date.now(), name });
      savePlatformData(platform);
      document.getElementById('new-gift-name').value = '';
      renderServicesAndGifts();
    }

    function removeGift(id) {
      const shop = getActiveShop();
      shop.gifts = shop.gifts.filter(g => g.id !== id);
      savePlatformData(platform);
      renderServicesAndGifts();
    }

    function renderLogs() {
      const shop = getActiveShop();
      const tbody = document.getElementById('logs-table-body');
      if (shop.logs.length === 0) {
        tbody.innerHTML = `<tr><td colspan="4" class="py-8 text-center text-slate-500">لا توجد عمليات مسجلة بعد.</td></tr>`;
        return;
      }
      tbody.innerHTML = shop.logs.map(l => `
        <tr>
          <td class="py-3 font-bold text-white">${l.customerName}</td>
          <td class="py-3 text-slate-300">${l.action}</td>
          <td class="py-3 text-amber-400 font-bold">${Number(l.price).toLocaleString()} د.ع</td>
          <td class="py-3 text-xs text-slate-400" dir="ltr">${new Date(l.date).toLocaleString('ar-IQ')}</td>
        </tr>
      `).join('');
    }

    // =========================================================
    // CUSTOMER DUAL QR CHECK-IN PORTAL
    // =========================================================
    let portalShop = null;
    let portalTempPhone = '';

    function initCustomerPortal(shopId) {
      document.getElementById('login-screen').classList.add('hidden');
      document.getElementById('customer-portal').classList.remove('hidden');

      portalShop = platform.shops.find(s => s.id === shopId) || platform.shops[0];
      if (!portalShop) {
        document.getElementById('portal-shop-name').textContent = 'لم يتم العثور على الصالون';
        document.getElementById('portal-step-phone').innerHTML = `<p class="text-sm text-red-400">يرجى إضافة صالون من لوحة الآدمن أولاً.</p>`;
        return;
      }
      document.getElementById('portal-shop-name').textContent = portalShop.shopName;
      lucide.createIcons();
    }

    function handlePortalPhoneSubmit() {
      const phone = document.getElementById('portal-phone-input').value.trim();
      if (phone.length < 8) return showToast('يرجى إدخال رقم هاتف صحيح', 'error');
      portalTempPhone = phone;

      const existing = portalShop.customers.find(c => c.phone === phone);
      if (existing) {
        // Registered customer -> Count haircut immediately
        const defaultSrv = portalShop.services[0] || { name: 'حلاقة (QR)', price: 0 };
        existing.cuts = Math.min(5, (existing.cuts || 0) + 1);
        existing.lastVisit = new Date().toISOString();
        portalShop.logs.unshift({
          customerName: existing.name,
          action: `${defaultSrv.name} (مسح باركود)`,
          price: defaultSrv.price,
          type: 'cut',
          date: new Date().toISOString()
        });
        savePlatformData(platform);
        showPortalSuccess(existing);
      } else {
        // New customer -> Move to registration step
        document.getElementById('portal-step-phone').classList.add('hidden');
        document.getElementById('portal-step-register').classList.remove('hidden');
      }
    }

    function handlePortalRegisterSubmit() {
      const name = document.getElementById('portal-name-input').value.trim();
      if (!name) return showToast('يرجى كتابة اسمك', 'error');

      const defaultSrv = portalShop.services[0] || { name: 'حلاقة (QR)', price: 0 };
      const newCust = {
        id: 'cust_' + Date.now(),
        name,
        phone: portalTempPhone,
        cuts: 1,
        totalGifts: 0,
        lastVisit: new Date().toISOString()
      };
      portalShop.customers.unshift(newCust);
      portalShop.logs.unshift({
        customerName: name,
        action: `${defaultSrv.name} (تسجيل جديد QR)`,
        price: defaultSrv.price,
        type: 'cut',
        date: new Date().toISOString()
      });
      savePlatformData(platform);
      showPortalSuccess(newCust);
    }

    function showPortalSuccess(cust) {
      document.getElementById('portal-step-phone').classList.add('hidden');
      document.getElementById('portal-step-register').classList.add('hidden');
      document.getElementById('portal-step-result').classList.remove('hidden');

      document.getElementById('portal-res-title').textContent = `نورتنا يا ${cust.name}!`;
      document.getElementById('portal-res-sub').textContent = `تم احتساب حلاقتك اليوم. رصيدك الحالي: ${cust.cuts} من 5 حلقات`;

      document.getElementById('portal-stamps-box').innerHTML = Array.from({ length: 5 }, (_, i) => {
        const filled = i < cust.cuts;
        return `<div class="w-11 h-11 rounded-full flex items-center justify-center font-black text-sm border ${
          filled ? 'gold-gradient text-slate-950 border-amber-300' : 'bg-slate-950 text-slate-600 border-slate-800'
        }">${i === 4 ? '🎁' : i + 1}</div>`;
      }).join('');

      if (cust.cuts >= 5) {
        document.getElementById('portal-gift-alert').classList.remove('hidden');
      } else {
        document.getElementById('portal-gift-alert').classList.add('hidden');
      }
      lucide.createIcons();
    }

    function resetPortal() {
      document.getElementById('portal-phone-input').value = '';
      document.getElementById('portal-name-input').value = '';
      document.getElementById('portal-step-result').classList.add('hidden');
      document.getElementById('portal-step-register').classList.add('hidden');
      document.getElementById('portal-step-phone').classList.remove('hidden');
    }

    function exitPortalToLogin() {
      window.history.replaceState({}, document.title, window.location.pathname);
      restoreSession();
    }
  </script>
</body>
</html>
