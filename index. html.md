<div dir="rtl"># </div>  
<!DOCTYPE html>  
<html lang="ar" dir="rtl">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>دليلك | بوابتك للدورات التدريبية والوظائف</title>  
    <!-- استيراد خط تجوال العربي العصري -->  
    <link rel="preconnect" href="https://fonts.googleapis.com">  
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>  
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;800;900&display=swap" rel="stylesheet">  
    <!-- مكتبة Tailwind CSS -->  
    <script src="https://cdn.tailwindcss.com"></script>  
    <!-- أيقونات Lucide -->  
    <script src="https://unpkg.com/lucide@latest"></script>  
    <script>  
        tailwind.config = {  
            theme: {  
                extend: {  
                    fontFamily: {  
                        sans: ['Tajawal', 'sans-serif'],  
                    },  
                    colors: {  
                        brand: {  
                            50: '#f0fdfa',  
                            100: '#ccfbf1',  
                            400: '#2dd4bf',  
                            500: '#14b8a6',  
                            600: '#0d9488',  
                            700: '#0f766e',  
                            900: '#134e4a',  
                        },  
                        accent: {  
                            50: '#eff6ff',  
                            100: '#dbeafe',  
                            500: '#3b82f6',  
                            600: '#2563eb',  
                            700: '#1d4ed8',  
                        }  
                    }  
                }  
            }  
        }  
    </script>  
    <style>  
        body {  
            font-family: 'Tajawal', sans-serif;  
            background-color: #ffffff;  
            color: #1e293b;  
            overflow-x: hidden;  
        }  
        @keyframes pulseSlow {  
            0%, 100% { transform: scale(1); }  
            50% { transform: scale(1.04); }  
        }  
        @keyframes progressFill {  
            0% { width: 0%; }  
            100% { width: 100%; }  
        }  
        .animate-pulse-slow {  
            animation: pulseSlow 2.5s infinite ease-in-out;  
        }  
        .animate-progress {  
            animation: progressFill 2.2s cubic-bezier(0.4, 0, 0.2, 1) forwards;  
        }  
        .no-scrollbar::-webkit-scrollbar {  
            display: none;  
        }  
        .no-scrollbar {  
            -ms-overflow-style: none;  
            scrollbar-width: none;  
        }  
    </style>  
</head>  
<body class="bg-white text-slate-800 antialiased selection:bg-brand-100 selection:text-brand-900">  
  
    <!-- ==========================================  
         1. شاشة البداية الترحيبية (Splash Screen)  
         ========================================== -->  
    <div id="splash-screen" class="fixed inset-0 z-50 flex flex-col items-center justify-center bg-gradient-to-br from-slate-900 via-brand-900 to-slate-900 text-white transition-opacity duration-500">  
        <div class="absolute top-1/4 left-1/4 w-72 h-72 bg-brand-500/20 rounded-full blur-3xl pointer-events-none"></div>  
        <div class="absolute bottom-1/4 right-1/4 w-80 h-80 bg-accent-500/20 rounded-full blur-3xl pointer-events-none"></div>  
  
        <div class="relative z-10 flex flex-col items-center text-center px-6 max-w-md w-full">  
            <div class="w-24 h-24 bg-white/10 backdrop-blur-md border border-white/20 rounded-3xl flex items-center justify-center shadow-2xl mb-6 animate-pulse-slow">  
                <i data-lucide="compass" class="w-12 h-12 text-brand-400"></i>  
            </div>  
  
            <h1 class="text-5xl font-black tracking-tight mb-2">دليلك</h1>  
            <p class="text-slate-300 text-sm sm:text-base mb-6">  
                بوابتك السريعة للدورات التدريبية المجانية والمدفوعة والوظائف المتاحة  
            </p>  
  
            <div class="w-full h-1.5 bg-white/15 rounded-full overflow-hidden mb-6">  
                <div id="splash-progress-bar" class="h-full bg-brand-400 rounded-full animate-progress"></div>  
            </div>  
  
            <button type="button" onclick="dismissSplash()" class="w-full bg-brand-600 hover:bg-brand-500 text-white font-extrabold py-3.5 px-6 rounded-2xl shadow-lg transition-all cursor-pointer">  
                الدخول إلى صفحة الدورات والوظائف  
            </button>  
        </div>  
    </div>  
  
    <!-- ==========================================  
         2. الصفحة البيضاء الرئيسية: الشريط العلوي  
         ========================================== -->  
    <header class="sticky top-0 z-30 bg-white/95 backdrop-blur-md border-b border-slate-200/80">  
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3">  
            <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3">  
                <!-- شعار الموقع واسمه -->  
                <div class="flex items-center justify-between">  
                    <a href="#" onclick="showSplashAgain(); return false;" class="flex items-center gap-3 group">  
                        <div class="w-11 h-11 bg-gradient-to-br from-brand-500 to-brand-700 text-white rounded-2xl flex items-center justify-center shadow-md shadow-brand-500/20 group-hover:scale-105 transition-transform">  
                            <i data-lucide="compass" class="w-6 h-6"></i>  
                        </div>  
                        <div>  
                            <span class="text-2xl font-black text-slate-900 tracking-tight block leading-none">دليلك</span>  
                            <span class="text-[11px] font-medium text-slate-400">للتدريب والتوظيف</span>  
                        </div>  
                    </a>  
  
                    <button type="button" onclick="resetFilters()" class="md:hidden text-xs font-bold text-brand-600 bg-brand-50 px-3 py-1.5 rounded-xl cursor-pointer">  
                        عرض الكل  
                    </button>  
                </div>  
  
                <!-- شريط البحث الذكي -->  
                <div class="relative flex-1 max-w-xl">  
                    <i data-lucide="search" class="w-5 h-5 text-slate-400 absolute right-4 top-1/2 -translate-y-1/2 pointer-events-none"></i>  
                    <input  
                        type="text"  
                        id="search-input"  
                        oninput="handleSearch()"  
                        placeholder="ابحث عن دورة، وظيفة، جهة معلنة، أو مدينة..."  
                        class="w-full bg-slate-50 hover:bg-slate-100/80 focus:bg-white border border-slate-200 focus:border-brand-500 focus:ring-4 focus:ring-brand-500/10 rounded-2xl pr-11 pl-10 py-2.5 text-sm text-slate-800 placeholder-slate-400 transition-all outline-none"  
                    >  
                    <button type="button" id="clear-search-btn" onclick="clearSearch()" class="hidden absolute left-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600 p-1 cursor-pointer">  
                        <i data-lucide="x" class="w-4 h-4"></i>  
                    </button>  
                </div>  
  
                <!-- تبويبات التنقل السريع + زر الحساب -->  
                <div class="flex items-center justify-between md:justify-end gap-2.5">  
                    <nav class="flex items-center gap-1 bg-slate-100/80 p-1.5 rounded-2xl overflow-x-auto no-scrollbar">  
                        <button type="button" onclick="setMainTab('all')" id="tab-all" class="tab-btn bg-white text-slate-900 shadow-sm flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all whitespace-nowrap cursor-pointer">  
                            <i data-lucide="layout-grid" class="w-4 h-4"></i>  
                            <span>الكل</span>  
                        </button>  
                        <button type="button" onclick="setMainTab('courses')" id="tab-courses" class="tab-btn flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold text-slate-600 hover:text-slate-900 transition-all whitespace-nowrap cursor-pointer">  
                            <i data-lucide="graduation-cap" class="w-4 h-4"></i>  
                            <span>الدورات</span>  
                        </button>  
                        <button type="button" onclick="setMainTab('jobs')" id="tab-jobs" class="tab-btn flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold text-slate-600 hover:text-slate-900 transition-all whitespace-nowrap cursor-pointer">  
                            <i data-lucide="briefcase" class="w-4 h-4"></i>  
                            <span>الوظائف</span>  
                        </button>  
                    </nav>  
  
                    <div id="auth-header-area" class="shrink-0"></div>  
                </div>  
            </div>  
        </div>  
    </header>  
  
    <!-- قسم الترحيب المختصر والإحصائيات على الخلفية البيضاء -->  
    <section class="border-b border-slate-100 bg-gradient-to-b from-slate-50/70 to-white py-8 sm:py-10">  
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">  
            <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-6">  
                <div>  
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-brand-50 border border-brand-100 text-brand-700 text-xs font-bold mb-3">  
                        <span class="w-2 h-2 rounded-full bg-brand-500 animate-ping"></span>  
                        <span>تحديث يومي لأحدث الفرص التدريبية والوظيفية حسب تخصصك</span>  
                    </div>  
                    <h2 id="hero-welcome-title" class="text-2xl sm:text-3xl font-extrabold text-slate-900 mb-2">  
                        اكتشف مسارك المهني مع <span class="text-brand-600">دليلك</span>  
                    </h2>  
                    <p id="hero-welcome-desc" class="text-slate-600 text-sm sm:text-base max-w-2xl">  
                        أنشئ حسابك وحدد تخصصك لتظهر لك جميع الدورات التدريبية والوظائف المتوافقة مع مجالك، وقدّم عليها بضغطة زر.  
                    </p>  
                </div>  
  
                <!-- بطاقات إحصائية سريعة (14 دورة، 14 وظيفة، 6 مدن ومناطق) -->  
                <div class="grid grid-cols-3 gap-3 sm:gap-4 shrink-0">  
                    <div class="bg-white border border-slate-200/80 rounded-2xl p-3.5 sm:p-4 shadow-sm text-center">  
                        <div class="flex items-center justify-center gap-1.5 text-brand-600 mb-1">  
                            <i data-lucide="book-open" class="w-4 h-4"></i>  
                            <span class="text-xs font-bold text-slate-500">دورات تدريبية</span>  
                        </div>  
                        <p id="stat-courses" class="text-xl sm:text-2xl font-black text-slate-900">14</p>  
                    </div>  
                    <div class="bg-white border border-slate-200/80 rounded-2xl p-3.5 sm:p-4 shadow-sm text-center">  
                        <div class="flex items-center justify-center gap-1.5 text-accent-600 mb-1">  
                            <i data-lucide="building-2" class="w-4 h-4"></i>  
                            <span class="text-xs font-bold text-slate-500">فرصة وظيفية</span>  
                        </div>  
                        <p id="stat-jobs" class="text-xl sm:text-2xl font-black text-slate-900">14</p>  
                    </div>  
                    <div class="bg-white border border-slate-200/80 rounded-2xl p-3.5 sm:p-4 shadow-sm text-center">  
                        <div class="flex items-center justify-center gap-1.5 text-emerald-600 mb-1">  
                            <i data-lucide="map-pin" class="w-4 h-4"></i>  
                            <span class="text-xs font-bold text-slate-500">مدن ومناطق</span>  
                        </div>  
                        <p id="stat-cities" class="text-xl sm:text-2xl font-black text-slate-900">6</p>  
                    </div>  
                </div>  
            </div>  
  
            <!-- شريط التصفية الذكي حسب التخصص -->  
            <div class="mt-8 pt-6 border-t border-slate-200/60">  
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-3">  
                    <div class="flex items-center gap-2">  
                        <i data-lucide="layers" class="w-4 h-4 text-brand-600"></i>  
                        <span class="text-sm font-extrabold text-slate-800">اختر التخصص لعرض الدورات والوظائف المختصة به:</span>  
                    </div>  
  
                    <button type="button" id="my-specialty-quick-btn" onclick="filterByMySpecialty()" class="hidden inline-flex items-center gap-1.5 text-xs font-extrabold bg-brand-600 text-white hover:bg-brand-700 px-3.5 py-1.5 rounded-xl shadow-sm transition-all cursor-pointer self-start sm:self-auto">  
                        <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>  
                        <span id="my-specialty-btn-text">عرض المناسب لتخصصي</span>  
                    </button>  
                </div>  
  
                <div id="specialty-pills" class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-1"></div>  
            </div>  
        </div>  
    </section>  
  
    <!-- ==========================================  
         3. المحتوى الرئيسي: الدورات التدريبية والوظائف  
         ========================================== -->  
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10 space-y-14">  
  
        <!-- قسم الدورات التدريبية -->  
        <section id="courses-section" class="space-y-6">  
            <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 border-b border-slate-100 pb-4">  
                <div class="flex items-center gap-3">  
                    <div class="w-10 h-10 rounded-xl bg-brand-50 text-brand-600 flex items-center justify-center">  
                        <i data-lucide="graduation-cap" class="w-6 h-6"></i>  
                    </div>  
                    <div>  
                        <div class="flex items-center gap-2">  
                            <h3 class="text-xl sm:text-2xl font-extrabold text-slate-900">الدورات التدريبية</h3>  
                            <span id="courses-count-badge" class="text-xs font-bold bg-slate-100 text-slate-600 px-2.5 py-0.5 rounded-full">14</span>  
                        </div>  
                        <p class="text-xs sm:text-sm text-slate-500">صورة الدورة، شرح محتواها، زر التسجيل في الزاوية، وتفاصيل المجانية أو المدفوعة</p>  
                    </div>  
                </div>  
  
                <div class="flex items-center gap-2 bg-slate-50 p-1.5 rounded-xl border border-slate-200/70 self-start sm:self-auto">  
                    <button type="button" onclick="setCourseFilter('all')" id="filter-course-all" class="course-filter-btn px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-bold bg-white text-slate-900 shadow-sm transition-all cursor-pointer">  
                        جميع الدورات  
                    </button>  
                    <button type="button" onclick="setCourseFilter('free')" id="filter-course-free" class="course-filter-btn px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-bold text-slate-600 hover:text-emerald-700 transition-all cursor-pointer">  
                        دورات مجانية  
                    </button>  
                    <button type="button" onclick="setCourseFilter('paid')" id="filter-course-paid" class="course-filter-btn px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-bold text-slate-600 hover:text-amber-700 transition-all cursor-pointer">  
                        دورات مدفوعة  
                    </button>  
                </div>  
            </div>  
  
            <div id="courses-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"></div>  
  
            <div id="no-courses-msg" class="hidden text-center py-12 bg-slate-50 rounded-3xl border border-dashed border-slate-200">  
                <i data-lucide="search-x" class="w-12 h-12 text-slate-400 mx-auto mb-3"></i>  
                <h4 class="text-lg font-bold text-slate-700">لا توجد دورات مطابقة لبحثك</h4>  
                <p class="text-sm text-slate-500 mt-1 mb-4">جرب تغيير كلمات البحث أو إعادة ضبط الفلاتر</p>  
                <button type="button" onclick="resetFilters()" class="bg-brand-600 hover:bg-brand-700 text-white text-xs font-bold px-4 py-2.5 rounded-xl cursor-pointer">  
                    عرض الكل  
                </button>  
            </div>  
        </section>  
  
        <!-- قسم الوظائف -->  
        <section id="jobs-section" class="space-y-6">  
            <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 border-b border-slate-100 pb-4">  
                <div class="flex items-center gap-3">  
                    <div class="w-10 h-10 rounded-xl bg-accent-50 text-accent-600 flex items-center justify-center">  
                        <i data-lucide="briefcase" class="w-6 h-6"></i>  
                    </div>  
                    <div>  
                        <div class="flex items-center gap-2">  
                            <h3 class="text-xl sm:text-2xl font-extrabold text-slate-900">الوظائف المتاحة</h3>  
                            <span id="jobs-count-badge" class="text-xs font-bold bg-slate-100 text-slate-600 px-2.5 py-0.5 rounded-full">14</span>  
                        </div>  
                        <p class="text-xs sm:text-sm text-slate-500">يظهر في الأعلى اسم الجهة، وفي الأسفل تفاصيل الوظيفة ومقر العمل</p>  
                    </div>  
                </div>  
  
                <div class="flex items-center gap-2 self-start sm:self-auto">  
                    <label for="city-filter" class="text-xs font-bold text-slate-500">مقر العمل:</label>  
                    <select id="city-filter" onchange="handleCityFilter()" class="bg-slate-50 border border-slate-200 text-slate-700 text-xs sm:text-sm font-bold rounded-xl px-3.5 py-2 outline-none focus:border-accent-500 cursor-pointer">  
                        <option value="all">جميع المدن والمناطق (6)</option>  
                        <option value="الرياض">الرياض</option>  
                        <option value="جدة">جدة</option>  
                        <option value="الدمام">الدمام</option>  
                        <option value="الطائف">الطائف</option>  
                        <option value="مكة المكرمة">مكة المكرمة</option>  
                        <option value="عن بُعد">عن بُعد</option>  
                    </select>  
                </div>  
            </div>  
  
            <div id="jobs-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"></div>  
  
            <div id="no-jobs-msg" class="hidden text-center py-12 bg-slate-50 rounded-3xl border border-dashed border-slate-200">  
                <i data-lucide="briefcase-off" class="w-12 h-12 text-slate-400 mx-auto mb-3"></i>  
                <h4 class="text-lg font-bold text-slate-700">لا توجد وظائف مطابقة لبحثك</h4>  
                <p class="text-sm text-slate-500 mt-1 mb-4">جرب اختيار مدينة أخرى أو مسح نص البحث</p>  
                <button type="button" onclick="resetFilters()" class="bg-brand-600 hover:bg-brand-700 text-white text-xs font-bold px-4 py-2.5 rounded-xl cursor-pointer">  
                    عرض الكل  
                </button>  
            </div>  
        </section>  
    </main>  
  
    <!-- تذييل الصفحة -->  
    <footer class="bg-slate-50 border-t border-slate-200/80 mt-16 py-8">  
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4">  
            <div class="flex items-center gap-3">  
                <div class="w-9 h-9 bg-brand-600 text-white rounded-xl flex items-center justify-center">  
                    <i data-lucide="compass" class="w-5 h-5"></i>  
                </div>  
                <span class="text-xl font-black text-slate-900">دليلك</span>  
                <span class="text-slate-400">|</span>  
                <span class="text-sm text-slate-500">منصتك الشاملة للتدريب والتوظيف</span>  
            </div>  
            <p class="text-xs text-slate-500">  
                جميع الحقوق محفوظة © 2026 منصة دليلك  
            </p>  
        </div>  
    </footer>  
  
    <!-- ==========================================  
         4. نافذة التسجيل في الدورة / التقديم على الوظيفة  
         ========================================== -->  
    <div id="action-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/60 backdrop-blur-sm">  
        <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-8 shadow-2xl border border-slate-100 relative">  
            <button type="button" onclick="closeModal()" class="absolute top-5 left-5 p-2 rounded-xl text-slate-400 hover:text-slate-700 hover:bg-slate-100 transition-colors cursor-pointer">  
                <i data-lucide="x" class="w-5 h-5"></i>  
            </button>  
  
            <div id="modal-form-container">  
                <div id="modal-badge" class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-bold mb-3"></div>  
                <h3 id="modal-title" class="text-xl sm:text-2xl font-extrabold text-slate-900 mb-1"></h3>  
                <p id="modal-subtitle" class="text-sm text-slate-500 mb-6"></p>  
  
                <form id="registration-form" onsubmit="submitForm(event)" class="space-y-4">  
                    <div>  
                        <label class="block text-xs font-bold text-slate-700 mb-1.5">الاسم الكامل <span class="text-rose-500">*</span></label>  
                        <input type="text" id="applicant-name" required placeholder="أدخل اسمك الكامل" class="w-full bg-slate-50 border border-slate-200 focus:bg-white focus:border-brand-500 focus:ring-4 focus:ring-brand-500/10 rounded-xl px-4 py-3 text-sm outline-none transition-all">  
                    </div>  
  
                    <div>  
                        <label class="block text-xs font-bold text-slate-700 mb-1.5">رقم الجوال <span class="text-rose-500">*</span></label>  
                        <input type="tel" id="applicant-phone" required placeholder="05XXXXXXXX" dir="ltr" class="w-full text-right bg-slate-50 border border-slate-200 focus:bg-white focus:border-brand-500 focus:ring-4 focus:ring-brand-500/10 rounded-xl px-4 py-3 text-sm outline-none transition-all">  
                    </div>  
  
                    <div>  
                        <label class="block text-xs font-bold text-slate-700 mb-1.5">البريد الإلكتروني <span class="text-rose-500">*</span></label>  
                        <input type="email" id="applicant-email" required placeholder="name@example.com" dir="ltr" class="w-full text-right bg-slate-50 border border-slate-200 focus:bg-white focus:border-brand-500 focus:ring-4 focus:ring-brand-500/10 rounded-xl px-4 py-3 text-sm outline-none transition-all">  
                    </div>  
  
                    <div id="extra-job-field" class="hidden">  
                        <label class="block text-xs font-bold text-slate-700 mb-1.5">المؤهل العلمي أو الخبرات (اختياري)</label>  
                        <textarea id="applicant-notes" rows="2" placeholder="اكتب نبذة مختصرة عن خبراتك أو مؤهلك..." class="w-full bg-slate-50 border border-slate-200 focus:bg-white focus:border-brand-500 focus:ring-4 focus:ring-brand-500/10 rounded-xl px-4 py-2.5 text-sm outline-none transition-all"></textarea>  
                    </div>  
  
                    <button type="submit" id="modal-submit-btn" class="w-full mt-2 bg-brand-600 hover:bg-brand-700 text-white font-bold py-3.5 rounded-xl shadow-lg shadow-brand-600/20 transition-all cursor-pointer flex items-center justify-center gap-2">  
                        <span>تأكيد التسجيل الآن</span>  
                        <i data-lucide="check-circle-2" class="w-5 h-5"></i>  
                    </button>  
                </form>  
            </div>  
  
            <div id="modal-success-container" class="hidden text-center py-6">  
                <div class="w-16 h-16 bg-emerald-100 text-emerald-600 rounded-full flex items-center justify-center mx-auto mb-4">  
                    <i data-lucide="check" class="w-9 h-9"></i>  
                </div>  
                <h4 id="success-title" class="text-2xl font-black text-slate-900 mb-2">تم التسجيل بنجاح!</h4>  
                <p id="success-message" class="text-sm text-slate-600 leading-relaxed mb-6"></p>  
                <button type="button" onclick="closeModal()" class="w-full bg-slate-900 hover:bg-slate-800 text-white font-bold py-3 rounded-xl transition-colors cursor-pointer">  
                    العودة إلى دليلك  
                </button>  
            </div>  
        </div>  
    </div>  
  
    <!-- ==========================================  
         5. نافذة إنشاء حساب / تسجيل دخول محلي مستقل  
         ========================================== -->  
    <div id="auth-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/60 backdrop-blur-sm overflow-y-auto">  
        <div class="bg-white rounded-3xl max-w-lg w-full p-6 sm:p-8 shadow-2xl border border-slate-100 relative my-8">  
            <button type="button" onclick="closeAuthModal()" class="absolute top-5 left-5 p-2 rounded-xl text-slate-400 hover:text-slate-700 hover:bg-slate-100 transition-colors cursor-pointer">  
                <i data-lucide="x" class="w-5 h-5"></i>  
            </button>  
  
            <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-accent-50 text-accent-700 text-[11px] font-extrabold mb-3">  
                <span>حساب محلي مستقل • بدون Google أو iCloud</span>  
            </div>  
  
            <div class="flex items-center gap-2 bg-slate-100 p-1 rounded-2xl mb-5 w-fit">  
                <button type="button" id="auth-tab-register" onclick="switchAuthMode('register')" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-extrabold bg-white text-slate-900 shadow-sm transition-all cursor-pointer">  
                    إنشاء حساب جديد  
                </button>  
                <button type="button" id="auth-tab-login" onclick="switchAuthMode('login')" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-extrabold text-slate-600 hover:text-slate-900 transition-all cursor-pointer">  
                    تسجيل الدخول  
                </button>  
            </div>  
  
            <div id="auth-alert" class="hidden mb-4 p-3 rounded-xl text-xs font-bold"></div>  
  
            <form id="register-account-form" onsubmit="handleRegisterAccount(event)" class="space-y-4">  
                <div class="flex items-center gap-4 bg-slate-50 p-3.5 rounded-2xl border border-slate-200/70">  
                    <div class="relative shrink-0">  
                        <img id="avatar-preview" src="" alt="الصورة الشخصية" class="w-16 h-16 rounded-2xl object-cover border-2 border-white shadow-md bg-brand-600">  
                        <label for="avatar-upload" title="اختر صورة شخصية" class="absolute -bottom-1.5 -left-1.5 w-7 h-7 bg-brand-600 hover:bg-brand-700 text-white rounded-xl flex items-center justify-center shadow cursor-pointer transition-colors">  
                            <i data-lucide="camera" class="w-3.5 h-3.5"></i>  
                        </label>  
                    </div>  
                    <div class="flex-1">  
                        <h4 class="text-sm font-extrabold text-slate-800">الصورة الشخصية <span class="text-xs font-normal text-slate-400">(اختياري)</span></h4>  
                        <p class="text-xs text-slate-500 mt-0.5 mb-2">يمكنك رفع صورة من جهازك أو استخدام الصورة الافتراضية</p>  
                        <div class="flex items-center gap-2">  
                            <label for="avatar-upload" class="text-xs font-bold text-brand-700 bg-brand-50 hover:bg-brand-100 px-3 py-1.5 rounded-lg cursor-pointer transition-colors">  
                                رفع صورة من الجهاز  
                            </label>  
                            <button type="button" id="remove-avatar-btn" onclick="resetAvatarPreview()" class="hidden text-xs font-bold text-rose-600 hover:underline cursor-pointer">  
                                إزالة  
                            </button>  
                        </div>  
                        <input type="file" id="avatar-upload" accept="image/*" onchange="previewAvatar(event)" class="hidden">  
                    </div>  
                </div>  
  
                <div>  
                    <label class="block text-xs font-bold text-slate-700 mb-1">الاسم الكامل <span class="text-rose-500">*</span></label>  
                    <input type="text" id="reg-name" oninput="syncDefaultAvatar()" required placeholder="مثال: أحمد محمد العتيبي" class="w-full bg-slate-50 border border-slate-200 focus:bg-white focus:border-brand-500 focus:ring-4 focus:ring-brand-500/10 rounded-xl px-4 py-2.5 text-sm outline-none transition-all">  
                </div>  
  
                <div>  
                    <label class="block text-xs font-bold text-slate-700 mb-1">التخصص الرئيسي <span class="text-rose-500">*</span></label>  
                    <select id="reg-specialty" required class="w-full bg-slate-50 border border-slate-200 focus:bg-white focus:border-brand-500 focus:ring-4 focus:ring-brand-500/10 rounded-xl px-4 py-2.5 text-sm font-bold text-slate-800 outline-none transition-all cursor-pointer">  
                        <option value="تقنية المعلومات والبرمجة">تقنية المعلومات والبرمجة</option>  
                        <option value="التصميم والجرافيك">التصميم والجرافيك</option>  
                        <option value="إدارة الأعمال والتسويق">إدارة الأعمال والتسويق</option>  
                        <option value="الهندسة">الهندسة</option>  
                        <option value="المحاسبة والمالية">المحاسبة والمالية</option>  
                        <option value="الموارد البشرية">الموارد البشرية</option>  
                        <option value="الصحية والطبية">الصحية والطبية</option>  
                    </select>  
                </div>  
  
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">  
                    <div>  
                        <label class="block text-xs font-bold text-slate-700 mb-1">رقم الهاتف للتواصل <span class="text-rose-500">*</span></label>  
                        <input type="tel" id="reg-phone" required placeholder="05XXXXXXXX" dir="ltr" class="w-full text-right bg-slate-50 border border-slate-200 focus:bg-white focus:border-brand-500 focus:ring-4 focus:ring-brand-500/10 rounded-xl px-4 py-2.5 text-sm outline-none transition-all">  
                    </div>  
                    <div>  
                        <label class="block text-xs font-bold text-slate-700 mb-1">البريد الإلكتروني للتواصل <span class="text-rose-500">*</span></label>  
                        <input type="email" id="reg-email" required placeholder="name@example.com" dir="ltr" class="w-full text-right bg-slate-50 border border-slate-200 focus:bg-white focus:border-brand-500 focus:ring-4 focus:ring-brand-500/10 rounded-xl px-4 py-2.5 text-sm outline-none transition-all">  
                    </div>  
                </div>  
  
                <div>  
                    <label class="block text-xs font-bold text-slate-700 mb-1">كلمة المرور <span class="text-rose-500">*</span></label>  
                    <input type="password" id="reg-password" required minlength="4" placeholder="أدخل كلمة مرور لحماية حسابك" class="w-full bg-slate-50 border border-slate-200 focus:bg-white focus:border-brand-500 focus:ring-4 focus:ring-brand-500/10 rounded-xl px-4 py-2.5 text-sm outline-none transition-all">  
                </div>  
  
                <div>  
                    <label class="block text-xs font-bold text-slate-700 mb-1">تعريف بسيط عنك <span class="text-xs font-normal text-slate-400">(نبذة مختصرة)</span></label>  
                    <textarea id="reg-bio" rows="2" placeholder="اكتب نبذة قصيرة عن مهاراتك واهتماماتك المهنية..." class="w-full bg-slate-50 border border-slate-200 focus:bg-white focus:border-brand-500 focus:ring-4 focus:ring-brand-500/10 rounded-xl px-4 py-2 text-sm outline-none transition-all"></textarea>  
                </div>  
  
                <button type="submit" class="w-full bg-brand-600 hover:bg-brand-700 text-white font-bold py-3.5 rounded-xl shadow-lg shadow-brand-600/20 transition-all cursor-pointer flex items-center justify-center gap-2">  
                    <i data-lucide="user-plus" class="w-5 h-5"></i>  
                    <span>إنشاء الحساب وعرض فرص تخصصي</span>  
                </button>  
            </form>  
  
            <form id="login-account-form" onsubmit="handleLoginAccount(event)" class="hidden space-y-4">  
                <p class="text-xs text-slate-500 mb-2">أدخل بريدك الإلكتروني وكلمة المرور المسجلة في منصة دليلك:</p>  
                <div>  
                    <label class="block text-xs font-bold text-slate-700 mb-1">البريد الإلكتروني <span class="text-rose-500">*</span></label>  
                    <input type="email" id="login-email" required placeholder="name@example.com" dir="ltr" class="w-full text-right bg-slate-50 border border-slate-200 focus:bg-white focus:border-brand-500 focus:ring-4 focus:ring-brand-500/10 rounded-xl px-4 py-3 text-sm outline-none transition-all">  
                </div>  
                <div>  
                    <label class="block text-xs font-bold text-slate-700 mb-1">كلمة المرور <span class="text-rose-500">*</span></label>  
                    <input type="password" id="login-password" required placeholder="••••••••" class="w-full bg-slate-50 border border-slate-200 focus:bg-white focus:border-brand-500 focus:ring-4 focus:ring-brand-500/10 rounded-xl px-4 py-3 text-sm outline-none transition-all">  
                </div>  
                <button type="submit" class="w-full bg-slate-900 hover:bg-brand-600 text-white font-bold py-3.5 rounded-xl shadow-lg transition-all cursor-pointer flex items-center justify-center gap-2">  
                    <i data-lucide="log-in" class="w-5 h-5"></i>  
                    <span>تسجيل الدخول</span>  
                </button>  
            </form>  
        </div>  
    </div>  
  
    <!-- ==========================================  
         6. نافذة الملف الشخصي وتعديل النبذة والبيانات  
         ========================================== -->  
    <div id="profile-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/60 backdrop-blur-sm overflow-y-auto">  
        <div class="bg-white rounded-3xl max-w-lg w-full p-6 sm:p-8 shadow-2xl border border-slate-100 relative my-8">  
            <button type="button" onclick="closeProfileModal()" class="absolute top-5 left-5 p-2 rounded-xl text-slate-400 hover:text-slate-700 hover:bg-slate-100 transition-colors cursor-pointer">  
                <i data-lucide="x" class="w-5 h-5"></i>  
            </button>  
  
            <div id="profile-view-mode">  
                <div class="text-center mb-6">  
                    <img id="profile-view-avatar" src="" alt="صورة المستخدم" class="w-20 h-20 rounded-3xl object-cover mx-auto mb-3 border-4 border-brand-50 shadow-md">  
                    <h3 id="profile-view-name" class="text-xl font-black text-slate-900"></h3>  
                    <span id="profile-view-specialty" class="inline-flex items-center gap-1.5 mt-1.5 px-3 py-1 rounded-full bg-brand-50 text-brand-700 text-xs font-extrabold"></span>  
                </div>  
  
                <div id="profile-saved-toast" class="hidden mb-4 p-3 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-700 text-xs font-bold flex items-center gap-2">  
                    <i data-lucide="check-circle-2" class="w-4 h-4 shrink-0"></i>  
                    <span>تم حفظ التعديلات وتحديث ملفك الشخصي بنجاح!</span>  
                </div>  
  
                <div class="space-y-3 bg-slate-50 p-4 rounded-2xl border border-slate-200/70 text-sm mb-5">  
                    <div class="flex items-center justify-between">  
                        <span class="text-slate-500 text-xs font-bold">رقم الهاتف:</span>  
                        <span id="profile-view-phone" dir="ltr" class="font-bold text-slate-800"></span>  
                    </div>  
                    <div class="flex items-center justify-between">  
                        <span class="text-slate-500 text-xs font-bold">البريد الإلكتروني:</span>  
                        <span id="profile-view-email" dir="ltr" class="font-bold text-slate-800"></span>  
                    </div>  
  
                    <div class="pt-3 border-t border-slate-200/70">  
                        <div class="flex items-center justify-between mb-1.5">  
                            <span class="text-slate-600 text-xs font-extrabold flex items-center gap-1.5">  
                                <i data-lucide="file-text" class="w-3.5 h-3.5 text-brand-600"></i>  
                                <span>النبذة التعريفية:</span>  
                            </span>  
                            <button type="button" onclick="toggleQuickBioEdit()" id="quick-bio-edit-btn" class="inline-flex items-center gap-1 text-[11px] font-extrabold text-brand-700 bg-brand-50 hover:bg-brand-100 px-2.5 py-1 rounded-lg transition-colors cursor-pointer">  
                                <i data-lucide="edit-3" class="w-3 h-3"></i>  
                                <span>تعديل النبذة</span>  
                            </button>  
                        </div>  
  
                        <p id="profile-view-bio" class="text-xs text-slate-700 leading-relaxed bg-white p-3 rounded-xl border border-slate-200/60"></p>  
  
                        <div id="quick-bio-edit-box" class="hidden mt-2 space-y-2">  
                            <textarea id="quick-bio-textarea" rows="3" placeholder="اكتب نبذة تعريفية عن مهاراتك وخبراتك..." class="w-full bg-white border border-brand-400 focus:ring-4 focus:ring-brand-500/10 rounded-xl p-3 text-xs text-slate-800 outline-none transition-all"></textarea>  
                            <div class="flex items-center justify-end gap-2">  
                                <button type="button" onclick="cancelQuickBioEdit()" class="text-xs font-bold text-slate-500 hover:text-slate-700 px-3 py-1.5 rounded-lg cursor-pointer">  
                                    إلغاء  
                                </button>  
                                <button type="button" onclick="saveQuickBio()" class="bg-brand-600 hover:bg-brand-700 text-white text-xs font-bold px-4 py-1.5 rounded-lg shadow-sm transition-colors cursor-pointer flex items-center gap-1">  
                                    <i data-lucide="check" class="w-3.5 h-3.5"></i>  
                                    <span>حفظ النبذة</span>  
                                </button>  
                            </div>  
                        </div>  
                    </div>  
                </div>  
  
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 mb-2.5">  
                    <button type="button" onclick="openProfileEditMode()" class="w-full bg-brand-50 hover:bg-brand-100 text-brand-800 border border-brand-200 text-xs sm:text-sm font-extrabold py-3 rounded-xl transition-colors cursor-pointer flex items-center justify-center gap-2">  
                        <i data-lucide="user-cog" class="w-4 h-4"></i>  
                        <span>تعديل البيانات والتخصص</span>  
                    </button>  
                    <button type="button" onclick="filterByMySpecialty(); closeProfileModal();" class="w-full bg-slate-900 hover:bg-brand-600 text-white text-xs sm:text-sm font-bold py-3 rounded-xl transition-colors cursor-pointer flex items-center justify-center gap-2">  
                        <i data-lucide="sparkles" class="w-4 h-4"></i>  
                        <span>عرض فرص تخصصي</span>  
                    </button>  
                </div>  
  
                <button type="button" onclick="logoutUser()" class="w-full py-2.5 bg-rose-50 hover:bg-rose-100 text-rose-600 text-xs font-bold rounded-xl transition-colors cursor-pointer flex items-center justify-center gap-1.5">  
                    <i data-lucide="log-out" class="w-4 h-4"></i>  
                    <span>تسجيل الخروج من الحساب</span>  
                </button>  
            </div>  
  
            <form id="profile-edit-mode" onsubmit="saveFullProfileEdit(event)" class="hidden space-y-4">  
                <div class="flex items-center gap-2 pb-2 border-b border-slate-100">  
                    <div class="w-8 h-8 rounded-xl bg-brand-50 text-brand-600 flex items-center justify-center">  
                        <i data-lucide="edit" class="w-4 h-4"></i>  
                    </div>  
                    <h3 class="text-lg font-black text-slate-900">تعديل الملف الشخصي والنبذة</h3>  
                </div>  
  
                <div class="flex items-center gap-3.5 bg-slate-50 p-3 rounded-2xl border border-slate-200/70">  
                    <img id="edit-avatar-preview" src="" alt="الصورة الشخصية" class="w-14 h-14 rounded-2xl object-cover border-2 border-white shadow">  
                    <div class="flex-1">  
                        <span class="text-xs font-extrabold text-slate-800 block mb-1">تغيير الصورة الشخصية</span>  
                        <div class="flex items-center gap-2">  
                            <label for="edit-avatar-upload" class="text-xs font-bold text-brand-700 bg-brand-50 hover:bg-brand-100 px-3 py-1.5 rounded-lg cursor-pointer transition-colors">  
                                اختيار صورة جديدة  
                            </label>  
                            <button type="button" onclick="resetEditAvatar()" class="text-xs font-bold text-slate-500 hover:text-rose-600 cursor-pointer">  
                                افتراضية  
                            </button>  
                        </div>  
                        <input type="file" id="edit-avatar-upload" accept="image/*" onchange="previewEditAvatar(event)" class="hidden">  
                    </div>  
                </div>  
  
                <div>  
                    <label class="block text-xs font-bold text-slate-700 mb-1">الاسم الكامل <span class="text-rose-500">*</span></label>  
                    <input type="text" id="edit-prof-name" required class="w-full bg-slate-50 border border-slate-200 focus:bg-white focus:border-brand-500 rounded-xl px-3.5 py-2.5 text-sm outline-none">  
                </div>  
  
                <div>  
                    <label class="block text-xs font-bold text-slate-700 mb-1">التخصص الرئيسي <span class="text-rose-500">*</span></label>  
                    <select id="edit-prof-specialty" required class="w-full bg-slate-50 border border-slate-200 focus:bg-white focus:border-brand-500 rounded-xl px-3.5 py-2.5 text-sm font-bold text-slate-800 outline-none cursor-pointer">  
                        <option value="تقنية المعلومات والبرمجة">تقنية المعلومات والبرمجة</option>  
                        <option value="التصميم والجرافيك">التصميم والجرافيك</option>  
                        <option value="إدارة الأعمال والتسويق">إدارة الأعمال والتسويق</option>  
                        <option value="الهندسة">الهندسة</option>  
                        <option value="المحاسبة والمالية">المحاسبة والمالية</option>  
                        <option value="الموارد البشرية">الموارد البشرية</option>  
                        <option value="الصحية والطبية">الصحية والطبية</option>  
                    </select>  
                </div>  
  
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">  
                    <div>  
                        <label class="block text-xs font-bold text-slate-700 mb-1">رقم الهاتف <span class="text-rose-500">*</span></label>  
                        <input type="tel" id="edit-prof-phone" required dir="ltr" class="w-full text-right bg-slate-50 border border-slate-200 focus:bg-white focus:border-brand-500 rounded-xl px-3.5 py-2.5 text-sm outline-none">  
                    </div>  
                    <div>  
                        <label class="block text-xs font-bold text-slate-700 mb-1">البريد الإلكتروني <span class="text-rose-500">*</span></label>  
                        <input type="email" id="edit-prof-email" required dir="ltr" class="w-full text-right bg-slate-50 border border-slate-200 focus:bg-white focus:border-brand-500 rounded-xl px-3.5 py-2.5 text-sm outline-none">  
                    </div>  
                </div>  
  
                <div>  
                    <label class="block text-xs font-bold text-slate-700 mb-1">النبذة التعريفية <span class="text-brand-600">(عما يميزك ومهاراتك)</span></label>  
                    <textarea id="edit-prof-bio" rows="3" placeholder="اكتب نبذة تعريفية مختصرة عنك..." class="w-full bg-slate-50 border border-slate-200 focus:bg-white focus:border-brand-500 rounded-xl px-3.5 py-2.5 text-sm outline-none"></textarea>  
                </div>  
  
                <div class="flex items-center gap-2.5 pt-2">  
                    <button type="submit" class="flex-1 bg-brand-600 hover:bg-brand-700 text-white text-sm font-bold py-3 rounded-xl shadow-md transition-colors cursor-pointer flex items-center justify-center gap-1.5">  
                        <i data-lucide="save" class="w-4 h-4"></i>  
                        <span>حفظ التعديلات</span>  
                    </button>  
                    <button type="button" onclick="cancelProfileEditMode()" class="px-5 py-3 bg-slate-100 hover:bg-slate-200 text-slate-700 text-sm font-bold rounded-xl transition-colors cursor-pointer">  
                        إلغاء  
                    </button>  
                </div>  
            </form>  
        </div>  
    </div>  
  
    <!-- ==========================================  
         البيانات والمنطق البرمجي الكامل (JavaScript)  
         ========================================== -->  
    <script>  
        const specialtiesList = [  
            'الكل',  
            'تقنية المعلومات والبرمجة',  
            'التصميم والجرافيك',  
            'إدارة الأعمال والتسويق',  
            'الهندسة',  
            'المحاسبة والمالية',  
            'الموارد البشرية',  
            'الصحية والطبية'  
        ];  
  
        const coursesData = [  
            {  
                id: 'c1',  
                title: 'تطوير واجهات الويب الحديثة (Front-End)',  
                description: 'دورة تطبيقية متكاملة لبناء مواقع إلكترونية تفاعلية ومتجاوبة باستخدام HTML5 و CSS3 و JavaScript مع مشاريع حقيقية من الصفر حتى النشر.',  
                type: 'paid',  
                price: '390 ر.س',  
                duration: '8 أسابيع (40 ساعة)',  
                certificate: 'شهادة مطور معتمد',  
                category: 'تقنية المعلومات والبرمجة',  
                gradient: 'from-sky-600 via-blue-700 to-indigo-900',  
                image: 'https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80'  
            },  
            {  
                id: 'c2',  
                title: 'أساسيات البرمجة بلغة Python والذكاء الاصطناعي',  
                description: 'مدخل عملي مبسط لتعلم أساسيات البرمجة، الخوارزميات، وتوظيف لغة بايثون في تحليل البيانات وبناء تطبيقات ذكية.',  
                type: 'free',  
                price: 'مجانية بالكامل',  
                duration: '4 أسابيع (16 ساعة)',  
                certificate: 'شهادة إتمام مجانية',  
                category: 'تقنية المعلومات والبرمجة',  
                gradient: 'from-blue-600 via-cyan-600 to-teal-700',  
                image: 'https://images.unsplash.com/photo-1526374965328-7f61d4dc18c5?auto=format&fit=crop&w=800&q=80'  
            },  
            {  
                id: 'c3',  
                title: 'تصميم واجهات وتجربة المستخدم (UI/UX) باستخدام Figma',  
                description: 'تعلم أصول تصميم التطبيقات والمواقع، أبحاث المستخدمين، بناء النماذج التفاعلية (Prototypes) وأنظمة التصميم الحديثة.',  
                type: 'paid',  
                price: '350 ر.س',  
                duration: '6 أسابيع (28 ساعة)',  
                certificate: 'شهادة مصمم UI/UX',  
                category: 'التصميم والجرافيك',  
                gradient: 'from-fuchsia-600 via-purple-600 to-indigo-800',  
                image: 'https://images.unsplash.com/photo-1561070791-2526d30994b5?auto=format&fit=crop&w=800&q=80'  
            },  
            {  
                id: 'c4',  
                title: 'مبادئ التصميم الجرافيكي والهوية البصرية',  
                description: 'أساسيات نظرية الألوان، اختيار الخطوط، التكوين البصري، وتصميم الشعارات والمطبوعات الإعلانية باحترافية.',  
                type: 'free',  
                price: 'مجانية بالكامل',  
                duration: '3 أسابيع (12 ساعة)',  
                certificate: 'شهادة حضور معتمدة',  
                category: 'التصميم والجرافيك',  
                gradient: 'from-pink-600 via-rose-600 to-orange-600',  
                image: 'https://images.unsplash.com/photo-1626785774573-4b799315345d?auto=format&fit=crop&w=800&q=80'  
            },  
            {  
                id: 'c5',  
                title: 'التسويق الرقمي وإدارة منصات التواصل الاجتماعي',  
                description: 'تتعلم في هذه الدورة بناء الخطط التسويقية، إدارة الحملات الإعلانية الممولة، وصناعة المحتوى الجذاب لزيادة المبيعات والانتشار.',  
                type: 'free',  
                price: 'مجانية بالكامل',  
                duration: '3 أسابيع (12 ساعة)',  
                certificate: 'شهادة إتمام مجانية',  
                category: 'إدارة الأعمال والتسويق',  
                gradient: 'from-purple-600 via-fuchsia-600 to-pink-600',  
                image: 'https://images.unsplash.com/photo-1460925895917-afdab827c52f?auto=format&fit=crop&w=800&q=80'  
            },  
            {  
                id: 'c6',  
                title: 'إدارة المشاريع الاحترافية (PMP) وتطوير الأعمال',  
                description: 'شرح شامل لمنهجيات إدارة المشاريع الحديثة، التخطيط الزمني، إدارة المخاطر والميزانيات، مع تطبيقات عملية.',  
                type: 'paid',  
                price: '450 ر.س',  
                duration: '6 أسابيع (35 ساعة)',  
                certificate: 'شهادة معتمدة + 35 PDU',  
                category: 'إدارة الأعمال والتسويق',  
                gradient: 'from-blue-600 via-indigo-600 to-slate-800',  
                image: 'https://images.unsplash.com/photo-1552664730-d307ca884978?auto=format&fit=crop&w=800&q=80'  
            },  
            {  
                id: 'c7',  
                title: 'التصميم الهندسي والنمذجة ثلاثية الأبعاد (AutoCAD & Revit)',  
                description: 'إتقان إعداد المخططات الهندسية المعمارية والإنشائية وتطبيق تقنيات نمذجة معلومات البناء (BIM) في المشاريع الهندسية.',  
                type: 'paid',  
                price: '420 ر.س',  
                duration: '6 أسابيع (30 ساعة)',  
                certificate: 'شهادة تصميم هندسي',  
                category: 'الهندسة',  
                gradient: 'from-amber-600 via-orange-600 to-slate-800',  
                image: 'https://images.unsplash.com/photo-1503387762-592deb58ef4e?auto=format&fit=crop&w=800&q=80'  
            },  
            {  
                id: 'c8',  
                title: 'السلامة والصحة المهنية في المواقع الهندسية (OSHA)',  
                description: 'دورة تأسيسية حول معايير السلامة الهندسية، تقييم المخاطر في مواقع العمل، والوقاية من الحوادث الصناعية والإنشائية.',  
                type: 'free',  
                price: 'مجانية بالكامل',  
                duration: 'أسبوعان (10 ساعات)',  
                certificate: 'شهادة سلامة معتمدة',  
                category: 'الهندسة',  
                gradient: 'from-yellow-600 via-amber-700 to-stone-800',  
                image: 'https://images.unsplash.com/photo-1581094794329-c8112a89af12?auto=format&fit=crop&w=800&q=80'  
            },  
            {  
                id: 'c9',  
                title: 'المحاسبة المالية وإعداد القوائم الختامية',  
                description: 'فهم الدورة المحاسبية الكاملة، قيود اليومية، إعداد الميزانية العمومية وقائمة الدخل والتدفقات النقدية وفق المعايير الدولية.',  
                type: 'free',  
                price: 'مجانية بالكامل',  
                duration: '4 أسابيع (18 ساعة)',  
                certificate: 'شهادة إتمام مجانية',  
                category: 'المحاسبة والمالية',  
                gradient: 'from-emerald-600 via-teal-700 to-slate-800',  
                image: 'https://images.unsplash.com/photo-1554224155-6726b3ff858f?auto=format&fit=crop&w=800&q=80'  
            },  
            {  
                id: 'c10',  
                title: 'التحليل المالي المتقدم والنمذجة باستخدام Excel',  
                description: 'اكتسب مهارات تحليل النسب المالية، تقييم الجدوى الاستثمارية، وبناء النماذج المالية التفاعلية لدعم القرارات الإدارية.',  
                type: 'paid',  
                price: '360 ر.س',  
                duration: '5 أسابيع (24 ساعة)',  
                certificate: 'شهادة محلل مالي',  
                category: 'المحاسبة والمالية',  
                gradient: 'from-teal-600 via-emerald-700 to-cyan-900',  
                image: 'https://images.unsplash.com/photo-1460925895917-afdab827c52f?auto=format&fit=crop&w=800&q=80'  
            },  
            {  
                id: 'c11',  
                title: 'إدارة الموارد البشرية الحديثة واستقطاب الكفاءات',  
                description: 'تعلم عمليات التوظيف، تقييم الأداء، التطوير الوظيفي، وبناء بيئة عمل جاذبة ومحفزة للموظفين.',  
                type: 'paid',  
                price: '340 ر.س',  
                duration: '5 أسابيع (22 ساعة)',  
                certificate: 'شهادة أخصائي موارد بشرية',  
                category: 'الموارد البشرية',  
                gradient: 'from-cyan-700 via-teal-700 to-slate-800',  
                image: 'https://images.unsplash.com/photo-1521737711867-e3b97375f902?auto=format&fit=crop&w=800&q=80'  
            },  
            {  
                id: 'c12',  
                title: 'مهارات إجراء المقابلات الوظيفية وتقييم المرشحين',  
                description: 'دليل عملي لمديري التوظيف وأخصائيي الموارد البشرية لاختيار الكفاءات المناسبة وبناء بطاقات التقييم.',  
                type: 'free',  
                price: 'مجانية بالكامل',  
                duration: 'أسبوع واحد (6 ساعات)',  
                certificate: 'شهادة إتمام مجانية',  
                category: 'الموارد البشرية',  
                gradient: 'from-slate-700 via-brand-700 to-teal-800',  
                image: 'https://images.unsplash.com/photo-1573497019940-1c28c88b4f3e?auto=format&fit=crop&w=800&q=80'  
            },  
            {  
                id: 'c13',  
                title: 'مكافحة العدوى والجودة في المنشآت الصحية',  
                description: 'دورة متخصصة للعاملين في القطاع الصحي حول بروتوكولات التعقيم، سلامة المرضى، ومعايير الاعتماد الصحي (CBAHI).',  
                type: 'free',  
                price: 'مجانية بالكامل',  
                duration: '3 أسابيع (15 ساعة)',  
                certificate: 'شهادة تطوير صحي',  
                category: 'الصحية والطبية',  
                gradient: 'from-rose-600 via-red-600 to-slate-800',  
                image: 'https://images.unsplash.com/photo-1576091160399-112ba8d25d1d?auto=format&fit=crop&w=800&q=80'  
            },  
            {  
                id: 'c14',  
                title: 'الإسعافات الأولية المتقدمة والإنعاش القلبي الرئوي (BLS)',  
                description: 'تدريب عملي على التعامل مع الحالات الطارئة، الإنعاش القلبي الرئوي، وإدارة الإصابات الحرجة وفق أحدث الإرشادات الطبية.',  
                type: 'paid',  
                price: '280 ر.س',  
                duration: 'أسبوعان (12 ساعة)',  
                certificate: 'شهادة BLS معتمدة',  
                category: 'الصحية والطبية',  
                gradient: 'from-red-600 via-rose-700 to-pink-900',  
                image: 'https://images.unsplash.com/photo-1584515933487-779824d29309?auto=format&fit=crop&w=800&q=80'  
            }  
        ];  
  
        const jobsData = [  
            {  
                id: 'j1',  
                company: 'شركة تقنية المستقبل للحلول الرقمية',  
                companyBg: 'from-slate-800 via-brand-900 to-slate-900',  
                companyIcon: 'code-2',  
                category: 'تقنية المعلومات والبرمجة',  
                title: 'مطور واجهات أمامية (Front-End Developer)',  
                details: 'العمل ضمن فريق تطوير المنتجات الرقمية لبناء واجهات مستخدم سريعة ومتجاوبة. يُشترط إتقان JavaScript و Tailwind CSS.',  
                location: 'الرياض - حي العليا',  
                city: 'الرياض',  
                jobType: 'دوام كامل',  
                salary: '9,000 - 12,000 ر.س'  
            },  
            {  
                id: 'j2',  
                company: 'منصة سحابة للبرمجيات',  
                companyBg: 'from-sky-900 via-blue-900 to-slate-900',  
                companyIcon: 'terminal',  
                category: 'تقنية المعلومات والبرمجة',  
                title: 'مهندس برمجيات وتطبيقات سحابية',  
                details: 'تطوير وصيانة الأنظمة السحابية وقواعد البيانات وبناء واجهات برمجة التطبيقات (APIs) عالية الأداء.',  
                location: 'عن بُعد (جميع المناطق)',  
                city: 'عن بُعد',  
                jobType: 'عمل عن بُعد',  
                salary: '11,000 - 14,500 ر.س'  
            },  
            {  
                id: 'j3',  
                company: 'استوديو لمسة إبداعية للتصميم',  
                companyBg: 'from-fuchsia-900 via-purple-900 to-slate-900',  
                companyIcon: 'pen-tool',  
                category: 'التصميم والجرافيك',  
                title: 'مصمم تجربة وواجهات مستخدم (UI/UX Designer)',  
                details: 'تصميم رحلة المستخدم والواجهات التفاعلية لتطبيقات الجوال والويب باستخدام Figma مع مراعاة سهولة الاستخدام.',  
                location: 'جدة - حي الروضة',  
                city: 'جدة',  
                jobType: 'دوام كامل',  
                salary: '8,000 - 10,500 ر.س'  
            },  
            {  
                id: 'j4',  
                company: 'وكالة ألوان للدعاية والإعلان',  
                companyBg: 'from-rose-900 via-pink-900 to-slate-900',  
                companyIcon: 'palette',  
                category: 'التصميم والجرافيك',  
                title: 'مصمم جرافيك وهويات بصرية',  
                details: 'ابتكار الهويات البصرية للشركات وتصميم الحملات الإعلانية لمنصات التواصل الاجتماعي والمطبوعات.',  
                location: 'الطائف - حي شهار',  
                city: 'الطائف',  
                jobType: 'دوام كامل',  
                salary: '6,500 - 8,500 ر.س'  
            },  
            {  
                id: 'j5',  
                company: 'منصة نمو للتجارة الإلكترونية',  
                companyBg: 'from-emerald-900 via-teal-900 to-slate-900',  
                companyIcon: 'megaphone',  
                category: 'إدارة الأعمال والتسويق',  
                title: 'أخصائي تسويق رقمي وإدارة حملات',  
                details: 'تخطيط وإطلاق الحملات الإعلانية عبر منصات التواصل الاجتماعي ومحركات البحث وتحليل عائد الاستثمار.',  
                location: 'عن بُعد (جميع المناطق)',  
                city: 'عن بُعد',  
                jobType: 'عمل مرن / عن بُعد',  
                salary: '6,500 - 8,500 ر.س'  
            },  
            {  
                id: 'j6',  
                company: 'مجموعة إبداع للاستشارات الإدارية',  
                companyBg: 'from-indigo-900 via-violet-900 to-slate-900',  
                companyIcon: 'briefcase',  
                category: 'إدارة الأعمال والتسويق',  
                title: 'أخصائي تطوير أعمال وعلاقات عملاء',  
                details: 'استكشاف فرص الشراكات الجديدة، إعداد العروض التجارية، وبناء علاقات طويلة الأمد مع العملاء.',  
                location: 'الرياض - حي الملقا',  
                city: 'الرياض',  
                jobType: 'دوام كامل',  
                salary: '8,500 - 11,000 ر.س'  
            },  
            {  
                id: 'j7',  
                company: 'شركة البنيان للاستشارات الهندسية',  
                companyBg: 'from-amber-900 via-orange-900 to-slate-900',  
                companyIcon: 'compass',  
                category: 'الهندسة',  
                title: 'مهندس مدني ومشرف مشاريع إنشائية',  
                details: 'الإشراف الميداني على تنفيذ المشاريع، مراجعة المخططات الهندسية، وضمان مطابقة الأعمال للمواصفات الفنية.',  
                location: 'الدمام - حي الشاطئ',  
                city: 'الدمام',  
                jobType: 'دوام كامل',  
                salary: '10,000 - 13,000 ر.س'  
            },  
            {  
                id: 'j8',  
                company: 'مؤسسة طاقة المستقبل الهندسية',  
                companyBg: 'from-stone-800 via-amber-950 to-slate-900',  
                companyIcon: 'cpu',  
                category: 'الهندسة',  
                title: 'مهندس كهرباء وأنظمة طاقة متجددة',  
                details: 'تصميم وتنفيذ أنظمة الطاقة الشمسية ولوحات التحكم الكهربائية وإجراء الاختبارات الهندسية الدورية.',  
                location: 'مكة المكرمة - العوالي',  
                city: 'مكة المكرمة',  
                jobType: 'دوام كامل',  
                salary: '9,500 - 12,500 ر.س'  
            },  
            {  
                id: 'j9',  
                company: 'مكتب الميزان للمحاسبة والمراجعة',  
                companyBg: 'from-teal-900 via-emerald-950 to-slate-900',  
                companyIcon: 'calculator',  
                category: 'المحاسبة والمالية',  
                title: 'محاسب مالي ومراجع حسابات',  
                details: 'إعداد القيود المحاسبية اليومية، مطابقة الحسابات البنكية، والمساهمة في إعداد التقارير المالية الشهرية والسنوية.',  
                location: 'الرياض - حي النخيل',  
                city: 'الرياض',  
                jobType: 'دوام كامل',  
                salary: '8,000 - 10,500 ر.س'  
            },  
            {  
                id: 'j10',  
                company: 'شركة ركيزة للاستثمار والتمويل',  
                companyBg: 'from-slate-900 via-emerald-900 to-teal-950',  
                companyIcon: 'bar-chart-3',  
                category: 'المحاسبة والمالية',  
                title: 'محلل مالي وتخطيط ميزانيات',  
                details: 'تحليل الأداء المالي للشركات، إعداد التوقعات المالية ودراسات الجدوى، وتقديم التوصيات الاستثمارية.',  
                location: 'جدة - طريق الملك عبدالعزيز',  
                city: 'جدة',  
                jobType: 'دوام كامل',  
                salary: '10,000 - 13,500 ر.س'  
            },  
            {  
                id: 'j11',  
                company: 'مجموعة الأفق للاستشارات الإدارية',  
                companyBg: 'from-blue-900 via-indigo-900 to-slate-900',  
                companyIcon: 'users',  
                category: 'الموارد البشرية',  
                title: 'أخصائي موارد بشرية واستقطاب كفاءات',  
                details: 'إدارة عمليات التوظيف، فرز السير الذاتية، إجراء المقابلات الأولية، وتنسيق برامج التدريب والتطوير للموظفين الجدد.',  
                location: 'جدة - حي الحمراء',  
                city: 'جدة',  
                jobType: 'دوام كامل',  
                salary: '7,500 - 9,500 ر.س'  
            },  
            {  
                id: 'j12',  
                company: 'أكاديمية الرواد للتدريب والتعليم',  
                companyBg: 'from-violet-900 via-purple-900 to-slate-900',  
                companyIcon: 'award',  
                category: 'الموارد البشرية',  
                title: 'منسق تدريب وتطوير إداري',  
                details: 'تحديد الاحتياجات التدريبية للموظفين، تنظيم الدورات الداخلية، ومتابعة تقييم الأداء الوظيفي.',  
                location: 'الطائف - حي الفيصلية',  
                city: 'الطائف',  
                jobType: 'دوام كامل',  
                salary: '6,500 - 8,000 ر.س'  
            },  
            {  
                id: 'j13',  
                company: 'مجمع الرعاية الطبية المتكاملة',  
                companyBg: 'from-rose-900 via-red-900 to-slate-900',  
                companyIcon: 'heart-pulse',  
                category: 'الصحية والطبية',  
                title: 'أخصائي تمريض ورعاية مرضى',  
                details: 'تقديم الرعاية التمريضية الشاملة للمرضى، متابعة العلامات الحيوية، والالتزام بمعايير الجودة ومكافحة العدوى.',  
                location: 'الطائف - حي شهار',  
                city: 'الطائف',  
                jobType: 'دوام كامل',  
                salary: '8,500 - 11,000 ر.س'  
            },  
            {  
                id: 'j14',  
                company: 'مستشفى الحياة التخصصي',  
                companyBg: 'from-red-950 via-rose-900 to-slate-900',  
                companyIcon: 'stethoscope',  
                category: 'الصحية والطبية',  
                title: 'صيدلي إكلينيكي وصرف أدوية',  
                details: 'مراجعة الوصفات الطبية، تقديم الاستشارات الدوائية للمرضى، وإدارة المخزون الدوائي وفق أنظمة وزارة الصحة.',  
                location: 'الرياض - حي الروابي',  
                city: 'الرياض',  
                jobType: 'دوام كامل',  
                salary: '9,500 - 12,000 ر.س'  
            }  
        ];  
  
        let currentMainTab = 'all';  
        let currentCourseFilter = 'all';  
        let currentCityFilter = 'all';  
        let currentSpecialtyFilter = 'الكل';  
        let currentSearchQuery = '';  
        let currentUser = null;  
        let uploadedAvatarDataUrl = '';  
        let editAvatarDataUrl = '';  
        let activeModalType = 'course';  
        let splashAutoTimer = null;  
  
        function generateDefaultAvatar(name) {  
            const label = (String(name || 'د').trim().charAt(0) || 'د');  
            const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="128" height="128" viewBox="0 0 128 128">  
                <rect width="128" height="128" rx="32" fill="#0d9488"/>  
                <text x="64" y="78" text-anchor="middle" fill="#ffffff" font-family="Tajawal, sans-serif" font-size="52" font-weight="800">${label}</text>  
            </svg>`;  
            return 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svg);  
        }  
  
        function compressImageFile(file, maxSize, callback) {  
            if (!file || !file.type || !file.type.startsWith('image/')) {  
                callback('');  
                return;  
            }  
            const reader = new FileReader();  
            reader.onload = function(ev) {  
                const img = new Image();  
                img.onload = function() {  
                    let w = img.width || 160;  
                    let h = img.height || 160;  
                    if (w > h && w > maxSize) {  
                        h = Math.max(1, Math.round((h * maxSize) / w));  
                        w = maxSize;  
                    } else if (h >= w && h > maxSize) {  
                        w = Math.max(1, Math.round((w * maxSize) / h));  
                        h = maxSize;  
                    }  
                    const canvas = document.createElement('canvas');  
                    canvas.width = w;  
                    canvas.height = h;  
                    const ctx = canvas.getContext('2d');  
                    if (!ctx) {  
                        callback('');  
                        return;  
                    }  
                    ctx.drawImage(img, 0, 0, w, h);  
                    try {  
                        callback(canvas.toDataURL('image/jpeg', 0.75));  
                    } catch (err) {  
                        callback('');  
                    }  
                };  
                img.onerror = function() { callback(''); };  
                img.src = ev.target.result;  
            };  
            reader.onerror = function() { callback(''); };  
            reader.readAsDataURL(file);  
        }  
  
        // شاشة البداية  
        function dismissSplash() {  
            if (splashAutoTimer) {  
                clearTimeout(splashAutoTimer);  
                splashAutoTimer = null;  
            }  
            const splash = document.getElementById('splash-screen');  
            splash.classList.add('opacity-0', 'pointer-events-none');  
            setTimeout(() => {  
                splash.classList.add('hidden');  
            }, 350);  
        }  
  
        function showSplashAgain() {  
            const splash = document.getElementById('splash-screen');  
            const bar = document.getElementById('splash-progress-bar');  
            splash.classList.remove('hidden', 'opacity-0', 'pointer-events-none');  
            bar.classList.remove('animate-progress');  
            void bar.offsetWidth;  
            bar.classList.add('animate-progress');  
            if (splashAutoTimer) clearTimeout(splashAutoTimer);  
            splashAutoTimer = setTimeout(dismissSplash, 2200);  
        }  
  
        // الحساب المحلي  
        function loadSavedSession() {  
            try {  
                const saved = localStorage.getItem('daleelak_current_user');  
                if (saved) {  
                    currentUser = JSON.parse(saved);  
                    if (currentUser && currentUser.specialty) {  
                        currentSpecialtyFilter = currentUser.specialty;  
                    }  
                }  
            } catch (e) {  
                currentUser = null;  
            }  
        }  
  
        function updateAuthUI() {  
            const area = document.getElementById('auth-header-area');  
            const quickBtn = document.getElementById('my-specialty-quick-btn');  
            const quickBtnText = document.getElementById('my-specialty-btn-text');  
            const welcomeTitle = document.getElementById('hero-welcome-title');  
            const welcomeDesc = document.getElementById('hero-welcome-desc');  
  
            if (!currentUser) {  
                area.innerHTML = `  
                    <button type="button" onclick="openAuthModal('register')" class="bg-brand-600 hover:bg-brand-700 text-white text-xs sm:text-sm font-extrabold px-4 py-2.5 rounded-2xl shadow-sm transition-all cursor-pointer flex items-center gap-1.5 whitespace-nowrap">  
                        <i data-lucide="user-plus" class="w-4 h-4"></i>  
                        <span>إنشاء حساب</span>  
                    </button>  
                `;  
                quickBtn.classList.add('hidden');  
                welcomeTitle.innerHTML = 'اكتشف مسارك المهني مع <span class="text-brand-600">دليلك</span>';  
                welcomeDesc.textContent = 'أنشئ حسابك وحدد تخصصك لتظهر لك جميع الدورات التدريبية والوظائف المتوافقة مع مجالك، وقدّم عليها بضغطة زر.';  
            } else {  
                const avatarSrc = currentUser.avatar || generateDefaultAvatar(currentUser.name);  
                area.innerHTML = `  
                    <button type="button" onclick="openProfileModal()" class="flex items-center gap-2 bg-slate-50 hover:bg-slate-100 border border-slate-200 pr-1.5 pl-3 py-1 rounded-2xl transition-all cursor-pointer">  
                        <img src="${avatarSrc}" alt="${currentUser.name}" class="w-8 h-8 rounded-xl object-cover">  
                        <div class="text-right hidden sm:block">  
                            <span class="text-xs font-extrabold text-slate-900 block leading-tight">${currentUser.name}</span>  
                            <span class="text-[10px] font-bold text-brand-600 block leading-tight">${currentUser.specialty}</span>  
                        </div>  
                    </button>  
                `;  
                quickBtn.classList.remove('hidden');  
                quickBtnText.textContent = `تخصصي: ${currentUser.specialty}`;  
                welcomeTitle.innerHTML = `أهلاً بك يا <span class="text-brand-600">${currentUser.name}</span>`;  
                welcomeDesc.textContent = `تخصصك الحالي هو (${currentUser.specialty}). يمكنك تصفح الدورات والوظائف الخاصة بتخصصك أو تعديل بياناتك في أي وقت.`;  
            }  
            lucide.createIcons();  
        }  
  
        function openAuthModal(mode) {  
            switchAuthMode(mode || 'register');  
            const modal = document.getElementById('auth-modal');  
            modal.classList.remove('hidden');  
            modal.classList.add('flex');  
            lucide.createIcons();  
        }  
  
        function closeAuthModal() {  
            const modal = document.getElementById('auth-modal');  
            modal.classList.add('hidden');  
            modal.classList.remove('flex');  
        }  
  
        function switchAuthMode(mode) {  
            const regTab = document.getElementById('auth-tab-register');  
            const loginTab = document.getElementById('auth-tab-login');  
            const regForm = document.getElementById('register-account-form');  
            const loginForm = document.getElementById('login-account-form');  
            const alertBox = document.getElementById('auth-alert');  
            alertBox.classList.add('hidden');  
  
            if (mode === 'register') {  
                regTab.className = 'px-4 py-2 rounded-xl text-xs sm:text-sm font-extrabold bg-white text-slate-900 shadow-sm transition-all cursor-pointer';  
                loginTab.className = 'px-4 py-2 rounded-xl text-xs sm:text-sm font-extrabold text-slate-600 hover:text-slate-900 transition-all cursor-pointer';  
                regForm.classList.remove('hidden');  
                loginForm.classList.add('hidden');  
                syncDefaultAvatar();  
            } else {  
                loginTab.className = 'px-4 py-2 rounded-xl text-xs sm:text-sm font-extrabold bg-white text-slate-900 shadow-sm transition-all cursor-pointer';  
                regTab.className = 'px-4 py-2 rounded-xl text-xs sm:text-sm font-extrabold text-slate-600 hover:text-slate-900 transition-all cursor-pointer';  
                loginForm.classList.remove('hidden');  
                regForm.classList.add('hidden');  
            }  
        }  
  
        function showAuthAlert(msg, isError) {  
            const alertBox = document.getElementById('auth-alert');  
            alertBox.textContent = msg;  
            alertBox.className = isError  
                ? 'mb-4 p-3 rounded-xl text-xs font-bold bg-rose-50 text-rose-700 border border-rose-200'  
                : 'mb-4 p-3 rounded-xl text-xs font-bold bg-emerald-50 text-emerald-700 border border-emerald-200';  
            alertBox.classList.remove('hidden');  
        }  
  
        function syncDefaultAvatar() {  
            if (uploadedAvatarDataUrl) return;  
            const nameVal = document.getElementById('reg-name').value;  
            document.getElementById('avatar-preview').src = generateDefaultAvatar(nameVal);  
        }  
  
        function previewAvatar(event) {  
            const file = event.target.files[0];  
            if (!file) return;  
            compressImageFile(file, 160, function(compressed) {  
                if (compressed) {  
                    uploadedAvatarDataUrl = compressed;  
                    document.getElementById('avatar-preview').src = compressed;  
                    document.getElementById('remove-avatar-btn').classList.remove('hidden');  
                }  
            });  
        }  
  
        function resetAvatarPreview() {  
            uploadedAvatarDataUrl = '';  
            document.getElementById('avatar-upload').value = '';  
            document.getElementById('remove-avatar-btn').classList.add('hidden');  
            syncDefaultAvatar();  
        }  
  
        function handleRegisterAccount(event) {  
            event.preventDefault();  
            const name = document.getElementById('reg-name').value.trim();  
            const specialty = document.getElementById('reg-specialty').value;  
            const phone = document.getElementById('reg-phone').value.trim();  
            const email = document.getElementById('reg-email').value.trim().toLowerCase();  
            const password = document.getElementById('reg-password').value;  
            const bio = document.getElementById('reg-bio').value.trim() || 'عضو في منصة دليلك لتطوير المهارات والبحث عن الفرص المهنية.';  
  
            if (!name || !phone || !email || !password) {  
                showAuthAlert('يرجى تعبئة جميع الحقول المطلوبة.', true);  
                return;  
            }  
  
            const newUser = {  
                name,  
                specialty,  
                phone,  
                email,  
                password,  
                bio,  
                avatar: uploadedAvatarDataUrl || generateDefaultAvatar(name)  
            };  
  
            currentUser = newUser;  
            try {  
                localStorage.setItem('daleelak_current_user', JSON.stringify(newUser));  
                const users = JSON.parse(localStorage.getItem('daleelak_users') || '[]');  
                const idx = users.findIndex(u => u.email === email);  
                if (idx > -1) users[idx] = newUser;  
                else users.push(newUser);  
                localStorage.setItem('daleelak_users', JSON.stringify(users));  
            } catch (e) {  
                newUser.avatar = generateDefaultAvatar(name);  
                currentUser = newUser;  
                localStorage.setItem('daleelak_current_user', JSON.stringify(newUser));  
            }  
  
            closeAuthModal();  
            updateAuthUI();  
            setSpecialtyFilter(specialty);  
        }  
  
        function handleLoginAccount(event) {  
            event.preventDefault();  
            const email = document.getElementById('login-email').value.trim().toLowerCase();  
            const password = document.getElementById('login-password').value;  
  
            let users = [];  
            try {  
                users = JSON.parse(localStorage.getItem('daleelak_users') || '[]');  
            } catch (e) {  
                users = [];  
            }  
  
            const found = users.find(u => u.email === email && u.password === password);  
            if (!found) {  
                showAuthAlert('البريد الإلكتروني أو كلمة المرور غير صحيحة، أو يمكنك إنشاء حساب جديد.', true);  
                return;  
            }  
  
            currentUser = found;  
            localStorage.setItem('daleelak_current_user', JSON.stringify(found));  
            closeAuthModal();  
            updateAuthUI();  
            setSpecialtyFilter(found.specialty);  
        }  
  
        // نافذة الملف الشخصي وتعديل النبذة  
        function openProfileModal() {  
            if (!currentUser) return;  
            cancelProfileEditMode();  
            cancelQuickBioEdit();  
            document.getElementById('profile-saved-toast').classList.add('hidden');  
  
            document.getElementById('profile-view-avatar').src = currentUser.avatar || generateDefaultAvatar(currentUser.name);  
            document.getElementById('profile-view-name').textContent = currentUser.name;  
            document.getElementById('profile-view-specialty').textContent = currentUser.specialty;  
            document.getElementById('profile-view-phone').textContent = currentUser.phone;  
            document.getElementById('profile-view-email').textContent = currentUser.email;  
            document.getElementById('profile-view-bio').textContent = currentUser.bio;  
  
            const modal = document.getElementById('profile-modal');  
            modal.classList.remove('hidden');  
            modal.classList.add('flex');  
            lucide.createIcons();  
        }  
  
        function closeProfileModal() {  
            const modal = document.getElementById('profile-modal');  
            modal.classList.add('hidden');  
            modal.classList.remove('flex');  
        }  
  
        function showProfileSavedToast() {  
            const toast = document.getElementById('profile-saved-toast');  
            toast.classList.remove('hidden');  
            lucide.createIcons();  
            setTimeout(() => {  
                toast.classList.add('hidden');  
            }, 3500);  
        }  
  
        function toggleQuickBioEdit() {  
            if (!currentUser) return;  
            document.getElementById('quick-bio-textarea').value = currentUser.bio || '';  
            document.getElementById('profile-view-bio').classList.add('hidden');  
            document.getElementById('quick-bio-edit-btn').classList.add('hidden');  
            document.getElementById('quick-bio-edit-box').classList.remove('hidden');  
            document.getElementById('quick-bio-textarea').focus();  
        }  
  
        function cancelQuickBioEdit() {  
            document.getElementById('profile-view-bio').classList.remove('hidden');  
            document.getElementById('quick-bio-edit-btn').classList.remove('hidden');  
            document.getElementById('quick-bio-edit-box').classList.add('hidden');  
        }  
  
        function saveQuickBio() {  
            if (!currentUser) return;  
            const newBio = document.getElementById('quick-bio-textarea').value.trim() || 'عضو في منصة دليلك لتطوير المهارات والبحث عن الفرص المهنية.';  
            currentUser.bio = newBio;  
            persistUserChanges(currentUser.email);  
            document.getElementById('profile-view-bio').textContent = newBio;  
            cancelQuickBioEdit();  
            showProfileSavedToast();  
        }  
  
        function openProfileEditMode() {  
            if (!currentUser) return;  
            cancelQuickBioEdit();  
            document.getElementById('profile-saved-toast').classList.add('hidden');  
  
            editAvatarDataUrl = currentUser.avatar || generateDefaultAvatar(currentUser.name);  
            document.getElementById('edit-avatar-preview').src = editAvatarDataUrl;  
            document.getElementById('edit-prof-name').value = currentUser.name;  
            document.getElementById('edit-prof-specialty').value = currentUser.specialty;  
            document.getElementById('edit-prof-phone').value = currentUser.phone;  
            document.getElementById('edit-prof-email').value = currentUser.email;  
            document.getElementById('edit-prof-bio').value = currentUser.bio;  
  
            document.getElementById('profile-view-mode').classList.add('hidden');  
            document.getElementById('profile-edit-mode').classList.remove('hidden');  
            lucide.createIcons();  
        }  
  
        function cancelProfileEditMode() {  
            document.getElementById('profile-edit-mode').classList.add('hidden');  
            document.getElementById('profile-view-mode').classList.remove('hidden');  
        }  
  
        function previewEditAvatar(event) {  
            const file = event.target.files[0];  
            if (!file) return;  
            compressImageFile(file, 160, function(compressed) {  
                if (compressed) {  
                    editAvatarDataUrl = compressed;  
                    document.getElementById('edit-avatar-preview').src = compressed;  
                }  
            });  
        }  
  
        function resetEditAvatar() {  
            const name = document.getElementById('edit-prof-name').value.trim() || currentUser.name;  
            editAvatarDataUrl = generateDefaultAvatar(name);  
            document.getElementById('edit-avatar-upload').value = '';  
            document.getElementById('edit-avatar-preview').src = editAvatarDataUrl;  
        }  
  
        function saveFullProfileEdit(event) {  
            event.preventDefault();  
            if (!currentUser) return;  
  
            const oldEmail = currentUser.email;  
            const oldSpecialty = currentUser.specialty;  
  
            const updatedName = document.getElementById('edit-prof-name').value.trim();  
            const updatedSpecialty = document.getElementById('edit-prof-specialty').value;  
            const updatedPhone = document.getElementById('edit-prof-phone').value.trim();  
            const updatedEmail = document.getElementById('edit-prof-email').value.trim().toLowerCase();  
            const updatedBio = document.getElementById('edit-prof-bio').value.trim() || 'عضو في منصة دليلك لتطوير المهارات والبحث عن الفرص المهنية.';  
  
            currentUser.name = updatedName;  
            currentUser.specialty = updatedSpecialty;  
            currentUser.phone = updatedPhone;  
            currentUser.email = updatedEmail;  
            currentUser.bio = updatedBio;  
            currentUser.avatar = editAvatarDataUrl || generateDefaultAvatar(updatedName);  
  
            persistUserChanges(oldEmail);  
  
            document.getElementById('profile-view-avatar').src = currentUser.avatar;  
            document.getElementById('profile-view-name').textContent = currentUser.name;  
            document.getElementById('profile-view-specialty').textContent = currentUser.specialty;  
            document.getElementById('profile-view-phone').textContent = currentUser.phone;  
            document.getElementById('profile-view-email').textContent = currentUser.email;  
            document.getElementById('profile-view-bio').textContent = currentUser.bio;  
  
            if (oldSpecialty !== updatedSpecialty) {  
                currentSpecialtyFilter = updatedSpecialty;  
            }  
  
            cancelProfileEditMode();  
            updateAuthUI();  
            renderSpecialtyPills();  
            renderCourses();  
            renderJobs();  
            showProfileSavedToast();  
        }  
  
        function persistUserChanges(lookupEmail) {  
            try {  
                localStorage.setItem('daleelak_current_user', JSON.stringify(currentUser));  
                const users = JSON.parse(localStorage.getItem('daleelak_users') || '[]');  
                const idx = users.findIndex(u => u.email === lookupEmail);  
                if (idx > -1) {  
                    users[idx] = currentUser;  
                    localStorage.setItem('daleelak_users', JSON.stringify(users));  
                }  
            } catch (e) {  
                currentUser.avatar = generateDefaultAvatar(currentUser.name);  
                localStorage.setItem('daleelak_current_user', JSON.stringify(currentUser));  
            }  
        }  
  
        function logoutUser() {  
            currentUser = null;  
            localStorage.removeItem('daleelak_current_user');  
            currentSpecialtyFilter = 'الكل';  
            closeProfileModal();  
            updateAuthUI();  
            renderSpecialtyPills();  
            renderCourses();  
            renderJobs();  
        }  
  
        // التصفية والعرض  
        function renderSpecialtyPills() {  
            const container = document.getElementById('specialty-pills');  
            container.innerHTML = specialtiesList.map(spec => {  
                const isActive = currentSpecialtyFilter === spec;  
                const activeClasses = isActive  
                    ? 'bg-slate-900 text-white border-slate-900 shadow-sm'  
                    : 'bg-white text-slate-600 border-slate-200 hover:border-brand-400 hover:text-slate-900';  
  
                return `  
                    <button  
                        type="button"  
                        onclick="setSpecialtyFilter('${spec}')"  
                        class="px-4 py-2 rounded-xl border text-xs sm:text-sm font-bold whitespace-nowrap transition-all cursor-pointer ${activeClasses}"  
                    >  
                        ${spec === 'الكل' ? 'جميع التخصصات' : spec}  
                    </button>  
                `;  
            }).join('');  
        }  
  
        function setSpecialtyFilter(spec) {  
            currentSpecialtyFilter = spec;  
            renderSpecialtyPills();  
            renderCourses();  
            renderJobs();  
        }  
  
        function filterByMySpecialty() {  
            if (currentUser && currentUser.specialty) {  
                setSpecialtyFilter(currentUser.specialty);  
            }  
        }  
  
        function renderCourses() {  
            const grid = document.getElementById('courses-grid');  
            const noMsg = document.getElementById('no-courses-msg');  
            const countBadge = document.getElementById('courses-count-badge');  
  
            const filtered = coursesData.filter(course => {  
                const matchesSpecialty = currentSpecialtyFilter === 'الكل' || course.category === currentSpecialtyFilter;  
                const matchesType = currentCourseFilter === 'all' || course.type === currentCourseFilter;  
                const query = currentSearchQuery.toLowerCase();  
                const matchesSearch = !query ||  
                    course.title.toLowerCase().includes(query) ||  
                    course.description.toLowerCase().includes(query) ||  
                    course.category.toLowerCase().includes(query);  
                return matchesSpecialty && matchesType && matchesSearch;  
            });  
  
            countBadge.textContent = filtered.length;  
            document.getElementById('stat-courses').textContent = filtered.length;  
  
            if (filtered.length === 0) {  
                grid.innerHTML = '';  
                noMsg.classList.remove('hidden');  
                lucide.createIcons();  
                return;  
            }  
  
            noMsg.classList.add('hidden');  
            grid.innerHTML = filtered.map(course => {  
                const isFree = course.type === 'free';  
                const badgeClass = isFree  
                    ? 'bg-emerald-50 text-emerald-700 border-emerald-200'  
                    : 'bg-amber-50 text-amber-800 border-amber-200';  
                const badgeIcon = isFree ? 'sparkles' : 'credit-card';  
                const typeLabel = isFree ? 'دورة مجانية' : 'دورة مدفوعة';  
  
                return `  
                <article class="group bg-white rounded-3xl border border-slate-200/90 hover:border-brand-300 shadow-sm hover:shadow-xl hover:shadow-slate-200/50 transition-all duration-300 flex flex-col overflow-hidden">  
                    <div class="relative h-48 w-full bg-gradient-to-br ${course.gradient} overflow-hidden">  
                        <img  
                            src="${course.image}"  
                            alt="${course.title}"  
                            onerror="this.style.display='none'"  
                            class="w-full h-full object-cover mix-blend-overlay opacity-85 group-hover:scale-105 transition-transform duration-500"  
                        >  
                        <div class="absolute inset-0 bg-gradient-to-t from-slate-900/60 via-transparent to-slate-900/20"></div>  
  
                        <span class="absolute top-3.5 right-3.5 bg-white/95 backdrop-blur-sm text-slate-800 text-[11px] font-extrabold px-3 py-1.5 rounded-xl shadow-sm max-w-[55%] truncate">  
                            ${course.category}  
                        </span>  
  
                        <button  
                            type="button"  
                            onclick="openModal('course', '${course.id}')"  
                            class="absolute top-3.5 left-3.5 bg-brand-600 hover:bg-brand-500 text-white text-xs font-extrabold px-3.5 py-2 rounded-xl shadow-lg shadow-slate-900/30 flex items-center gap-1.5 transition-all transform hover:scale-105 active:scale-95 cursor-pointer border border-white/20"  
                        >  
                            <span>انقر للتسجيل</span>  
                            <i data-lucide="arrow-up-left" class="w-3.5 h-3.5"></i>  
                        </button>  
  
                        <div class="absolute bottom-3 right-3.5 left-3.5 flex items-center justify-between text-white text-xs font-medium">  
                            <span class="flex items-center gap-1.5 bg-black/35 backdrop-blur-md px-2.5 py-1 rounded-lg">  
                                <i data-lucide="clock" class="w-3.5 h-3.5 text-brand-300"></i>  
                                ${course.duration}  
                            </span>  
                            <span class="flex items-center gap-1 bg-black/35 backdrop-blur-md px-2.5 py-1 rounded-lg">  
                                <i data-lucide="award" class="w-3.5 h-3.5 text-amber-300"></i>  
                                ${course.certificate}  
                            </span>  
                        </div>  
                    </div>  
  
                    <div class="p-6 flex-1 flex flex-col justify-between">  
                        <div>  
                            <h4 class="text-lg font-extrabold text-slate-900 group-hover:text-brand-700 transition-colors mb-2 leading-snug">  
                                ${course.title}  
                            </h4>  
                            <span class="text-[11px] font-extrabold text-brand-700 block mb-1">عن ماذا تتكلم الدورة</span>  
                            <p class="text-sm text-slate-600 leading-relaxed mb-5">  
                                ${course.description}  
                            </p>  
                        </div>  
  
                        <div class="pt-4 border-t border-slate-100 flex items-center justify-between gap-2">  
                            <div class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl border text-xs font-extrabold ${badgeClass}">  
                                <i data-lucide="${badgeIcon}" class="w-3.5 h-3.5"></i>  
                                <span>${typeLabel}</span>  
                            </div>  
                            <span class="text-base font-black ${isFree ? 'text-emerald-600' : 'text-slate-900'}">  
                                ${course.price}  
                            </span>  
                        </div>  
                    </div>  
                </article>  
                `;  
            }).join('');  
  
            lucide.createIcons();  
        }  
  
        function renderJobs() {  
            const grid = document.getElementById('jobs-grid');  
            const noMsg = document.getElementById('no-jobs-msg');  
            const countBadge = document.getElementById('jobs-count-badge');  
  
            const filtered = jobsData.filter(job => {  
                const matchesSpecialty = currentSpecialtyFilter === 'الكل' || job.category === currentSpecialtyFilter;  
                const matchesCity = currentCityFilter === 'all' || job.city === currentCityFilter;  
                const query = currentSearchQuery.toLowerCase();  
                const matchesSearch = !query ||  
                    job.title.toLowerCase().includes(query) ||  
                    job.company.toLowerCase().includes(query) ||  
                    job.details.toLowerCase().includes(query) ||  
                    job.category.toLowerCase().includes(query) ||  
                    job.location.toLowerCase().includes(query);  
                return matchesSpecialty && matchesCity && matchesSearch;  
            });  
  
            countBadge.textContent = filtered.length;  
            document.getElementById('stat-jobs').textContent = filtered.length;  
  
            const activeCities = new Set(filtered.map(j => j.city));  
            document.getElementById('stat-cities').textContent =  
                (currentSpecialtyFilter === 'الكل' && currentCityFilter === 'all' && !currentSearchQuery)  
                    ? 6  
                    : activeCities.size;  
  
            if (filtered.length === 0) {  
                grid.innerHTML = '';  
                noMsg.classList.remove('hidden');  
                lucide.createIcons();  
                return;  
            }  
  
            noMsg.classList.add('hidden');  
            grid.innerHTML = filtered.map(job => `  
                <article class="group bg-white rounded-3xl border border-slate-200/90 hover:border-accent-300 shadow-sm hover:shadow-xl hover:shadow-slate-200/50 transition-all duration-300 flex flex-col overflow-hidden">  
                    <div class="relative h-40 w-full bg-gradient-to-br ${job.companyBg} p-6 flex flex-col items-center justify-center text-center overflow-hidden">  
                        <div class="absolute -right-6 -top-6 w-28 h-28 rounded-full bg-white/5 pointer-events-none"></div>  
                        <div class="absolute -left-6 -bottom-6 w-24 h-24 rounded-full bg-white/5 pointer-events-none"></div>  
  
                        <span class="absolute top-3 right-3 bg-white/15 backdrop-blur-md text-white text-[10px] font-bold px-2.5 py-1 rounded-lg border border-white/10">  
                            ${job.category}  
                        </span>  
  
                        <div class="w-11 h-11 rounded-2xl bg-white/15 backdrop-blur-md border border-white/20 flex items-center justify-center text-white mb-2 mt-2 shadow-inner group-hover:scale-110 transition-transform">  
                            <i data-lucide="${job.companyIcon}" class="w-5 h-5"></i>  
                        </div>  
                        <span class="text-[11px] text-slate-300 font-medium mb-0.5">الجهة المعلنة</span>  
                        <h5 class="text-white font-extrabold text-base sm:text-lg leading-tight px-2">  
                            ${job.company}  
                        </h5>  
                    </div>  
  
                    <div class="p-6 flex-1 flex flex-col justify-between">  
                        <div>  
                            <div class="flex items-center justify-between gap-2 mb-2">  
                                <span class="text-xs font-bold text-accent-600 bg-accent-50 px-2.5 py-1 rounded-lg">  
                                    ${job.jobType}  
                                </span>  
                                <span class="text-xs font-bold text-slate-500">  
                                    ${job.salary}  
                                </span>  
                            </div>  
  
                            <h4 class="text-lg font-extrabold text-slate-900 group-hover:text-accent-600 transition-colors mb-2.5">  
                                ${job.title}  
                            </h4>  
  
                            <p class="text-sm text-slate-600 leading-relaxed mb-5">  
                                ${job.details}  
                            </p>  
                        </div>  
  
                        <div class="pt-4 border-t border-slate-100 space-y-3">  
                            <div class="flex items-center gap-2 text-slate-700 bg-slate-50 px-3 py-2 rounded-xl">  
                                <i data-lucide="map-pin" class="w-4 h-4 text-rose-500 shrink-0"></i>  
                                <span class="text-xs font-bold">المقر: ${job.location}</span>  
                            </div>  
  
                            <button  
                                type="button"  
                                onclick="openModal('job', '${job.id}')"  
                                class="w-full bg-slate-900 hover:bg-accent-600 text-white text-sm font-bold py-3 rounded-xl transition-colors flex items-center justify-center gap-2 cursor-pointer shadow-sm"  
                            >  
                                <span>تقديم على الوظيفة</span>  
                                <i data-lucide="send" class="w-4 h-4"></i>  
                            </button>  
                        </div>  
                    </div>  
                </article>  
            `).join('');  
  
            lucide.createIcons();  
        }  
  
        function setMainTab(tab) {  
            currentMainTab = tab;  
            document.querySelectorAll('.tab-btn').forEach(btn => {  
                btn.classList.remove('bg-white', 'text-slate-900', 'shadow-sm');  
                btn.classList.add('text-slate-600');  
            });  
            const activeBtn = document.getElementById(`tab-${tab}`);  
            activeBtn.classList.add('bg-white', 'text-slate-900', 'shadow-sm');  
            activeBtn.classList.remove('text-slate-600');  
  
            const coursesSec = document.getElementById('courses-section');  
            const jobsSec = document.getElementById('jobs-section');  
  
            if (tab === 'all') {  
                coursesSec.classList.remove('hidden');  
                jobsSec.classList.remove('hidden');  
            } else if (tab === 'courses') {  
                coursesSec.classList.remove('hidden');  
                jobsSec.classList.add('hidden');  
            } else if (tab === 'jobs') {  
                coursesSec.classList.add('hidden');  
                jobsSec.classList.remove('hidden');  
            }  
        }  
  
        function setCourseFilter(type) {  
            currentCourseFilter = type;  
            document.querySelectorAll('.course-filter-btn').forEach(btn => {  
                btn.classList.remove('bg-white', 'text-slate-900', 'shadow-sm');  
                btn.classList.add('text-slate-600');  
            });  
            const activeBtn = document.getElementById(`filter-course-${type}`);  
            activeBtn.classList.add('bg-white', 'text-slate-900', 'shadow-sm');  
            activeBtn.classList.remove('text-slate-600');  
            renderCourses();  
        }  
  
        function handleCityFilter() {  
            currentCityFilter = document.getElementById('city-filter').value;  
            renderJobs();  
        }  
  
        function handleSearch() {  
            const input = document.getElementById('search-input');  
            const clearBtn = document.getElementById('clear-search-btn');  
            currentSearchQuery = input.value.trim();  
            if (currentSearchQuery.length > 0) {  
                clearBtn.classList.remove('hidden');  
            } else {  
                clearBtn.classList.add('hidden');  
            }  
            renderCourses();  
            renderJobs();  
        }  
  
        function clearSearch() {  
            document.getElementById('search-input').value = '';  
            currentSearchQuery = '';  
            document.getElementById('clear-search-btn').classList.add('hidden');  
            renderCourses();  
            renderJobs();  
        }  
  
        function resetFilters() {  
            clearSearch();  
            setMainTab('all');  
            setCourseFilter('all');  
            setSpecialtyFilter('الكل');  
            document.getElementById('city-filter').value = 'all';  
            currentCityFilter = 'all';  
            renderJobs();  
        }  
  
        function openModal(type, id) {  
            activeModalType = type;  
            const modal = document.getElementById('action-modal');  
            const formContainer = document.getElementById('modal-form-container');  
            const successContainer = document.getElementById('modal-success-container');  
            const badge = document.getElementById('modal-badge');  
            const title = document.getElementById('modal-title');  
            const subtitle = document.getElementById('modal-subtitle');  
            const extraField = document.getElementById('extra-job-field');  
            const submitBtn = document.getElementById('modal-submit-btn');  
  
            document.getElementById('registration-form').reset();  
            formContainer.classList.remove('hidden');  
            successContainer.classList.add('hidden');  
  
            if (currentUser) {  
                document.getElementById('applicant-name').value = currentUser.name;  
                document.getElementById('applicant-phone').value = currentUser.phone;  
                document.getElementById('applicant-email').value = currentUser.email;  
                if (type === 'job') {  
                    document.getElementById('applicant-notes').value = `التخصص: ${currentUser.specialty} - ${currentUser.bio}`;  
                }  
            }  
  
            if (type === 'course') {  
                const course = coursesData.find(c => c.id === id);  
                if (!course) return;  
                badge.className = 'inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-bold mb-3 bg-brand-50 text-brand-700';  
                badge.innerHTML = `<i data-lucide="graduation-cap" class="w-3.5 h-3.5"></i><span>تسجيل في دورة تدريبية (${course.price})</span>`;  
                title.textContent = course.title;  
                subtitle.textContent = `المدة: ${course.duration} • ${course.certificate}`;  
                extraField.classList.add('hidden');  
                submitBtn.className = 'w-full mt-2 bg-brand-600 hover:bg-brand-700 text-white font-bold py-3.5 rounded-xl shadow-lg shadow-brand-600/20 transition-all cursor-pointer flex items-center justify-center gap-2';  
                submitBtn.innerHTML = `<span>تأكيد التسجيل في الدورة</span><i data-lucide="check-circle-2" class="w-5 h-5"></i>`;  
            } else {  
                const job = jobsData.find(j => j.id === id);  
                if (!job) return;  
                badge.className = 'inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-bold mb-3 bg-accent-50 text-accent-700';  
                badge.innerHTML = `<i data-lucide="building-2" class="w-3.5 h-3.5"></i><span>${job.company}</span>`;  
                title.textContent = job.title;  
                subtitle.textContent = `مقر العمل: ${job.location} • ${job.jobType}`;  
                extraField.classList.remove('hidden');  
                submitBtn.className = 'w-full mt-2 bg-accent-600 hover:bg-accent-700 text-white font-bold py-3.5 rounded-xl shadow-lg shadow-accent-600/20 transition-all cursor-pointer flex items-center justify-center gap-2';  
                submitBtn.innerHTML = `<span>إرسال طلب التوظيف</span><i data-lucide="send" class="w-5 h-5"></i>`;  
            }  
  
            modal.classList.remove('hidden');  
            modal.classList.add('flex');  
            lucide.createIcons();  
        }  
  
        function closeModal() {  
            const modal = document.getElementById('action-modal');  
            modal.classList.add('hidden');  
            modal.classList.remove('flex');  
        }  
  
        function submitForm(event) {  
            event.preventDefault();  
            const name = document.getElementById('applicant-name').value.trim();  
            document.getElementById('modal-form-container').classList.add('hidden');  
            document.getElementById('modal-success-container').classList.remove('hidden');  
  
            if (activeModalType === 'course') {  
                document.getElementById('success-title').textContent = `أهلاً بك يا ${name}!`;  
                document.getElementById('success-message').textContent = 'تم تأكيد تسجيلك في الدورة التدريبية بنجاح. ستصلك رسالة عبر البريد الإلكتروني والجوال تحتوي على رابط الدخول وجدول الدورة.';  
            } else {  
                document.getElementById('success-title').textContent = `تم إرسال طلبك بنجاح يا ${name}!`;  
                document.getElementById('success-message').textContent = 'تم رفع بياناتك إلى الجهة المعلنة للوظيفة بنجاح، وسيتم التواصل معك في حال ترشيحك للمقابلة الشخصية.';  
            }  
            lucide.createIcons();  
        }  
  
        ['action-modal', 'auth-modal', 'profile-modal'].forEach(modalId => {  
            document.getElementById(modalId).addEventListener('click', function(e) {  
                if (e.target === this) {  
                    this.classList.add('hidden');  
                    this.classList.remove('flex');  
                }  
            });  
        });  
  
        document.addEventListener('DOMContentLoaded', function() {  
            loadSavedSession();  
            syncDefaultAvatar();  
            updateAuthUI();  
            renderSpecialtyPills();  
            renderCourses();  
            renderJobs();  
            lucide.createIcons();  
            splashAutoTimer = setTimeout(dismissSplash, 2200);  
        });  
    </script>  
</body>  
</html>  
