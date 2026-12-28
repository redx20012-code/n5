<!DOCTYPE html>
<html lang="zh-HK">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <meta name="theme-color" content="#0f172a" />
  <!-- iOS 加到主畫面／離線安裝相關 metadata -->
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="五色倉頡" />
  <link rel="manifest" href='data:application/manifest+json,%7B%22name%22%3A%22%E4%BA%94%E8%89%B2%E5%80%89%E9%A0%A1%E7%B7%B4%E7%BF%92%22%2C%22short_name%22%3A%22%E4%BA%94%E8%89%B2%E5%80%89%E9%A0%A1%22%2C%22start_url%22%3A%22.%22%2C%22display%22%3A%22standalone%22%2C%22background_color%22%3A%22%230f172a%22%2C%22theme_color%22%3A%22%230f172a%22%2C%22icons%22%3A%5B%5D%7D' />
  <title>五色倉頡練習 v1.9</title>
  <!-- 載入 Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
<script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            cj1: '#334155', // 第1碼 炭灰
cj2: '#f97316', // 第2碼 亮橘
            cj3: '#2563eb', // 第3碼 寶藍
            cj4: '#22c55e', // 第4碼 鮮綠
            cj5: '#a855f7', // 第5碼 紫色
          },
          fontFamily: {
            sans: ['"Inter"', '"Noto Sans TC"', '"PingFang HK"', '"Microsoft JhengHei"', 'sans-serif'],
          }
        }
      }
    };
  </script>
  <style>
    /* 隱藏捲軸但保留橫向／縱向滑動 */
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

    /* 按鍵點擊回饋 */
    .cj-key:active {
      transform: scale(0.92);
    }

    /* 錯誤搖晃動畫 */
    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      20%, 60% { transform: translateX(-6px); }
      40%, 80% { transform: translateX(6px); }
    }
    .animate-shake {
      animation: shake 0.35s ease-in-out;
    }

    /* 題目出現動畫 */
    @keyframes popIn {
0% { transform: scale(0.92); opacity: 0.5; }
      100% { transform: scale(1); opacity: 1; }
    }
    .animate-pop {
      animation: popIn 0.2s ease-out;
}

    /* 避免手機雙擊放大 */
    button { touch-action: manipulation; -webkit-tap-highlight-color: transparent; }

    /* iOS 輸入框：字級達 16px 防止自動放大縮放 */
    input, select, textarea { font-size: 16px; }

    /* 淺色模式對比度：次要文字加深，避免對比不足 */
    .text-slate-500 { color: #475569; }
    .text-slate-400 { color: #64748b; }

    /* 初級五色部件字體微陰影 */
    .colored-char-svg text {
      filter: drop-shadow(0 2px 3px rgba(0, 0, 0, 0.08));
    }

    /* 7 日統計長條 */
    .chart-bar { transition: height 0.3s ease; }

    /* ===== iOS 適配 ===== */
    html, body { height: 100%; }
    body {
      min-height: 100vh;
      min-height: 100dvh;              /* iOS Safari 動態工具列高度 */
      overflow-x: hidden;
      overscroll-behavior-y: none;
      -webkit-text-size-adjust: 100%;
      -webkit-tap-highlight-color: transparent;
    }
    .cj-key {
      touch-action: manipulation;
-webkit-touch-callout: none;
      user-select: none;
      -webkit-user-select: none;
    }
    input, select, textarea {
      -webkit-appearance: none;
      appearance: none;
    }
    /* 避免 iOS 點擊輸入框時雙擊放大（字級已達 16px，此處再保險處理） */
    input:focus, select:focus, textarea:focus { font-size: 16px; }
    /* 安全區間：底部固定導覽不被 Home 指示條遮蓋 */
    @supports (padding-bottom: env(safe-area-inset-bottom)) {
      nav[class*="fixed"] { padding-bottom: env(safe-area-inset-bottom); }
    }
    .cj-key.flash { background: #2563eb !important; color: #fff !important; transform: scale(0.94); }
    .cj-key.flash span { color: #fff !important; }
    .cj-key.home-key { position: relative; }
    .cj-key.home-key::after { content: ''; position: absolute; bottom: 3px; left: 50%; transform: translateX(-50%); width: 14px; height: 2px; border-radius: 2px; background: currentColor; opacity: .45; }
    .phrase-char { display: inline-flex; align-items: center; justify-content: center; min-width: 1.15em; padding: 0 .06em; border-radius: .18em; }
    .phrase-char.done { color: #059669; }
    .phrase-char.current { background: rgba(37,99,235,.14); box-shadow: inset 0 -0.12em 0 #2563eb; }
    html.dark .phrase-char.done { color: #34d399; }
    html.dark .phrase-char.current { background: rgba(96,165,250,.22); box-shadow: inset 0 -0.12em 0 #60a5fa; }
    /* 防止離線／CDN 失效時整頁橫向溢出 */
    main, section, header, nav { max-width: 100%; }
    #q-char, #virtual-keyboard, #dict-results, #wrong-list, #fav-list, #custom-list { max-width: 100%; }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 dark:bg-slate-950 dark:text-slate-100 min-h-screen flex flex-col transition-colors duration-200 selection:bg-blue-200 dark:selection:bg-blue-900">

  <!-- 頂部狀態與標題列 -->
  <header class="sticky top-0 z-30 bg-white/90 dark:bg-slate-900/90 backdrop-blur-md border-b border-slate-200 dark:border-slate-800 px-4 py-3">
<div class="max-w-3xl mx-auto flex items-center justify-between gap-2">
      <div class="flex items-center gap-2.5 min-w-0">
        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-slate-700 via-orange-500 to-purple-600 flex items-center justify-center text-white font-bold text-lg shadow-sm shrink-0">
五
        </div>
        <div class="min-w-0">
          <h1 class="text-base sm:text-lg font-bold tracking-tight leading-none truncate">五色倉頡練習</h1>
          <p class="text-[11px] text-slate-500 dark:text-slate-400 mt-0.5 truncate">專注倉頡・香港常用詞語</p>
        </div>
      </div>

      <div class="flex items-center gap-2 shrink-0">
        <div class="hidden sm:flex items-center gap-3 text-xs font-medium bg-slate-100 dark:bg-slate-800 px-3 py-1.5 rounded-full">
          <span>今日 <strong id="hdr-today" class="text-blue-600 dark:text-blue-400">0</strong></span>
          <span class="text-slate-300 dark:text-slate-600">|</span>
          <span>準確率 <strong id="hdr-acc" class="text-emerald-600 dark:text-emerald-400">--%</strong></span>
<span class="text-slate-300 dark:text-slate-600">|</span>
          <span>連對 <strong id="hdr-streak" class="text-amber-500">0</strong></span>
        </div>
        <button id="theme-toggle" type="button" class="p-2 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 transition" title="切換深淺色模式" aria-label="切換深淺色模式">
<span id="theme-icon">🌙</span>
        </button>
      </div>
    </div>

    <!-- 手機版精簡數據列 -->
    <div class="sm:hidden max-w-3xl mx-auto mt-2.5 pt-2 border-t border-slate-100 dark:border-slate-800 flex items-center justify-around text-xs font-medium">
      <span>今日 <strong id="m-today" class="text-blue-600 dark:text-blue-400">0</strong></span>
      <span>準確率 <strong id="m-acc" class="text-emerald-600 dark:text-emerald-400">--%</strong></span>
      <span>速度 <strong id="m-cpm" class="text-violet-600 dark:text-violet-400">0</strong> 字/分</span>
      <span>連對 <strong id="m-streak" class="text-amber-500">0</strong></span>
    </div>
</header>

  <!-- 主內容區 -->
  <main class="flex-1 w-full max-w-3xl mx-auto px-3 sm:px-4 pt-3 pb-24">

    <!-- 分頁 1：練習 -->
    <section id="tab-practice" class="space-y-3">
      <!-- 練習類型：單字 / 詞語 -->
      <div class="flex flex-wrap items-center gap-2 bg-white dark:bg-slate-900 p-2.5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
        <div class="flex items-center gap-1" id="ptype-selector" role="group" aria-label="練習類型">
          <button type="button" data-ptype="char" class="ptype-btn px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition bg-slate-900 text-white dark:bg-white dark:text-slate-900">單字練習</button>
          <button type="button" data-ptype="phrase" class="ptype-btn px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800">詞語練習（400）</button>
        </div>
        <div class="flex items-center gap-1 ml-auto" id="imode-selector" role="group" aria-label="輸入模式">
          <button type="button" data-imode="code" class="imode-btn px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition bg-blue-600 text-white">練碼模式</button>
          <button type="button" data-imode="ime" class="imode-btn px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800">Windows 倉頡實打</button>
        </div>
        <div class="w-full flex items-center gap-2 px-1">
          <p id="input-mode-hint" class="flex-1 min-w-0 text-[11px] text-slate-500 dark:text-slate-400">練碼模式：用英文鍵盤打 A–Z 倉頡碼，Space／Enter 確認。</p>
          <button id="color-toggle-btn" type="button" class="shrink-0 px-3 py-1.5 rounded-xl text-xs font-bold whitespace-nowrap transition bg-violet-600 text-white" aria-pressed="true">🎨 五色著色：開</button>
        </div>
      </div>

      <!-- 詞語分類與隨機 -->
      <div id="phrase-controls" class="hidden flex-wrap items-center gap-2 bg-white dark:bg-slate-900 p-2.5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
        <label for="phrase-cat" class="text-xs font-semibold whitespace-nowrap">詞語分類</label>
        <select id="phrase-cat" class="flex-1 min-w-[130px] px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-sm outline-none focus:ring-2 focus:ring-blue-500"></select>
        <button id="phrase-random-btn" type="button" class="px-3 py-2 rounded-xl bg-blue-600 hover:bg-blue-700 text-white text-xs font-semibold whitespace-nowrap transition">🎲 隨機詞語</button>
        <span id="phrase-count-info" class="text-[11px] text-slate-500 dark:text-slate-400 whitespace-nowrap"></span>
      </div>

      <!-- 分級選擇列 -->
      <div id="level-row" class="flex flex-wrap items-center justify-between gap-2 bg-white dark:bg-slate-900 p-2.5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
<div class="flex items-center gap-1 overflow-x-auto no-scrollbar" id="level-selector">
          <button type="button" data-level="easy" class="lvl-btn px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800">初級 (五色部件)</button>
          <button type="button" data-level="medium" class="lvl-btn px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800">中級</button>
          <button type="button" data-level="hard" class="lvl-btn px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800">高級</button>
<button type="button" data-level="all" class="lvl-btn px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition bg-slate-900 text-white dark:bg-white dark:text-slate-900">混合</button>
<button type="button" data-level="wrong" class="lvl-btn px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition text-rose-600 dark:text-rose-400 hover:bg-rose-50 dark:hover:bg-rose-950/50">錯題 (<span id="wrong-count-pill">0</span>)</button>
        </div>
        <span id="mode-indicator" class="text-[11px] font-medium text-slate-400 dark:text-slate-500 px-2 py-1 whitespace-nowrap">無提示模式</span>
      </div>

      <!-- 模式選擇列：練習 / 限時 / 測驗 -->
      <div class="flex flex-wrap items-center gap-2 bg-white dark:bg-slate-900 p-2.5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
        <div class="flex items-center gap-1 overflow-x-auto no-scrollbar" id="mode-selector">
          <button type="button" data-mode="practice" class="mode-btn px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition bg-slate-900 text-white dark:bg-white dark:text-slate-900">一般練習</button>
<button type="button" data-mode="timed" class="mode-btn px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800">⏱ 限時 60 秒</button>
<button type="button" data-mode="quiz" class="mode-btn px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800">📝 測驗 20 題</button>
        </div>
        <span id="timer-badge" class="hidden ml-auto text-xs font-bold px-3 py-1.5 rounded-full bg-violet-100 text-violet-700 dark:bg-violet-900/40 dark:text-violet-300 whitespace-nowrap">60s</span>
      </div>

      <!-- 練習主卡片 -->
      <div id="practice-card" class="relative bg-white dark:bg-slate-900 rounded-3xl border border-slate-200 dark:border-slate-800 shadow-sm p-4 sm:p-6 flex flex-col items-center">
        <!-- 卡片頂部標籤與收藏 -->
        <div class="w-full flex items-center justify-between mb-1">
          <div class="flex items-center gap-2 min-w-0">
<span id="q-level-badge" class="text-[11px] font-semibold px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-700 dark:bg-emerald-900/40 dark:text-emerald-300 whitespace-nowrap">初級</span>
<span id="q-note-badge" class="hidden text-[11px] font-medium px-2 py-0.5 rounded-full bg-amber-100 text-amber-800 dark:bg-amber-900/40 dark:text-amber-300 truncate"></span>
          </div>
          <button id="q-fav-btn" type="button" class="p-1.5 rounded-full hover:bg-slate-100 dark:hover:bg-slate-800 transition text-lg leading-none shrink-0" title="收藏此字">☆</button>
        </div>

        <!-- 目標大字（初級模式顯示五色部件 SVG） -->
        <div id="q-char" class="text-7xl sm:text-8xl font-bold my-3 sm:my-4 leading-none select-none tracking-tight flex items-center justify-center min-h-[116px] sm:min-h-[132px] animate-pop">
          詢
        </div>

        <!-- 偷看答案 / 作答後顯示的五色拆碼區 -->
        <div id="q-hint-area" class="hidden flex-wrap items-center justify-center gap-1.5 mb-3"></div>

        <!-- 五色分段進度條 -->
<div id="code-progress-bar" class="w-full max-w-sm flex items-center gap-1.5 mb-2.5 px-1"></div>

        <!-- 輸入框與確認按鈕 -->
        <div class="w-full max-w-sm flex items-center gap-2">
<div class="relative flex-1 min-w-0">
            <input
              id="cj-input"
              type="text"
              autocomplete="off"
              autocapitalize="characters"
              spellcheck="false"
              placeholder="輸入倉頡碼 (如 AB)"
              class="w-full text-center text-lg sm:text-xl font-bold tracking-widest uppercase px-3 py-2.5 rounded-2xl bg-slate-100 dark:bg-slate-800 border-2 border-transparent focus:border-blue-500 focus:bg-white dark:focus:bg-slate-900 outline-none transition placeholder:text-sm placeholder:font-medium placeholder:tracking-normal"
            />
          </div>
          <button id="submit-btn" type="button" class="px-4 py-2.5 rounded-2xl bg-blue-600 hover:bg-blue-700 active:scale-95 text-white font-semibold text-sm transition shadow-sm shrink-0 whitespace-nowrap">
確認
          </button>
        </div>

        <!-- 已輸入字根預覽 -->
        <div id="input-preview" class="min-h-[28px] flex flex-wrap items-center justify-center gap-1.5 mt-2"></div>
<!-- 作答回饋 -->
        <div id="feedback-msg" aria-live="polite" class="min-h-[22px] text-xs font-semibold mt-1 text-center"></div>

        <!-- 偷看答案與跳過列 -->
        <div class="w-full flex items-center justify-between gap-2 mt-2 pt-2.5 border-t border-slate-100 dark:border-slate-800 text-xs">
          <button id="peek-btn" type="button" class="text-slate-500 hover:text-blue-600 dark:hover:text-blue-400 font-medium transition whitespace-nowrap">👁 偷看答案</button>
          <button id="radical-modal-btn" type="button" class="text-slate-500 hover:text-blue-600 dark:hover:text-blue-400 font-medium transition whitespace-nowrap" aria-label="開啟字根總表">📋 字根表</button>
          <span class="hidden sm:inline text-slate-400">電腦鍵盤：A–Z 入碼・Space/Enter 確認・Backspace 刪碼・Esc 清除</span>
          <button id="skip-btn" type="button" class="text-slate-500 hover:text-slate-800 dark:hover:text-slate-200 font-medium transition whitespace-nowrap">跳過 ➔</button>
</div>
      </div>

      <!-- 倉頡虛擬鍵盤 -->
      <div id="keyboard-panel" class="bg-slate-200/70 dark:bg-slate-900/90 p-2 sm:p-3 rounded-3xl border border-slate-300/60 dark:border-slate-800 select-none">
<div id="virtual-keyboard" class="space-y-1.5 sm:space-y-2"></div>
      </div>
    </section>

    <!-- 分頁 2：字典 -->
    <section id="tab-dict" class="hidden space-y-4">
      <div class="bg-white dark:bg-slate-900 p-4 rounded-3xl border border-slate-200 dark:border-slate-800 shadow-sm space-y-3">
        <h2 class="text-base font-bold">倉頡字典反查</h2>
        <div class="relative">
          <input
            id="dict-search"
            type="text"
            placeholder="輸入中文字（如：香港）或英文倉頡碼（如：AB）"
            class="w-full pl-10 pr-4 py-2.5 rounded-2xl bg-slate-100 dark:bg-slate-800 focus:bg-white dark:focus:bg-slate-900 border-2 border-transparent focus:border-blue-500 outline-none text-sm transition"
          />
          <span class="absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400">🔍</span>
</div>
        <p class="text-xs text-slate-500 dark:text-slate-400">
          收錄 <strong id="dict-total-count">0</strong> 個香港常用繁體字與詞語（含自訂新增字詞），支援中文、詞語分類與英文字母碼即時搜尋。
        </p>
</div>
      <div id="dict-results" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5"></div>
    </section>

    <!-- 分頁 3：題本（錯題本 / 收藏 / 自訂字庫） -->
    <section id="tab-notebook" class="hidden space-y-4">
      <div class="flex items-center gap-1.5 bg-white dark:bg-slate-900 p-1.5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
        <button type="button" data-sub="wrong" class="nb-tab flex-1 py-2 rounded-xl text-xs font-semibold whitespace-nowrap bg-slate-900 text-white dark:bg-white dark:text-slate-900 transition">
          錯題本 (<span id="nb-wrong-count">0</span>)
        </button>
        <button type="button" data-sub="fav" class="nb-tab flex-1 py-2 rounded-xl text-xs font-semibold whitespace-nowrap text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
收藏 (<span id="nb-fav-count">0</span>)
        </button>
        <button type="button" data-sub="custom" class="nb-tab flex-1 py-2 rounded-xl text-xs font-semibold whitespace-nowrap text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
自訂 (<span id="nb-custom-count">0</span>)
        </button>
      </div>

      <!-- 錯題本 -->
      <div id="nb-panel-wrong" class="space-y-3">
        <div class="flex items-center justify-between gap-2 px-1">
          <p class="text-xs text-slate-500 dark:text-slate-400">答錯的字會自動收錄於此，並提高練習出現機率。</p>
          <div class="flex items-center gap-3 shrink-0">
            <button id="clear-wrong-btn" type="button" class="text-xs font-semibold text-slate-400 hover:text-rose-500 whitespace-nowrap">清空錯題</button>
            <button id="practice-wrong-btn" type="button" class="text-xs font-semibold text-blue-600 dark:text-blue-400 hover:underline whitespace-nowrap">開始重練 ➔</button>
          </div>
        </div>
        <div id="wrong-list" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5"></div>
</div>

      <!-- 收藏 -->
      <div id="nb-panel-fav" class="hidden space-y-3">
        <p class="text-xs text-slate-500 dark:text-slate-400 px-1">點擊練習題目右上角的「☆」即可收藏難字。</p>
        <div id="fav-list" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5"></div>
</div>

      <!-- 自訂字庫 -->
      <div id="nb-panel-custom" class="hidden space-y-4">
        <div class="bg-white dark:bg-slate-900 p-4 rounded-3xl border border-slate-200 dark:border-slate-800 shadow-sm space-y-3">
          <h3 class="text-sm font-bold">新增自訂字詞</h3>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
            <input id="custom-char" type="text" maxlength="2" placeholder="中文字 (如：龘)" class="px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-sm outline-none focus:ring-2 focus:ring-blue-500" />
            <input id="custom-code" type="text" maxlength="5" placeholder="倉頡英文碼 (如：YPYP)" class="px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-sm uppercase outline-none focus:ring-2 focus:ring-blue-500" />
<select id="custom-level" class="px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-sm outline-none focus:ring-2 focus:ring-blue-500">
              <option value="easy">難度：初級</option>
              <option value="medium" selected>難度：中級</option>
<option value="hard">難度：高級</option>
            </select>
          </div>
          <input id="custom-note" type="text" placeholder="備註（選填）" class="w-full px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-sm outline-none focus:ring-2 focus:ring-blue-500" />
          <div class="flex items-center justify-between gap-2">
            <span id="custom-msg" class="text-xs font-medium"></span>
            <button id="add-custom-btn" type="button" class="px-4 py-2 rounded-xl bg-blue-600 hover:bg-blue-700 text-white text-xs font-semibold transition whitespace-nowrap">＋ 新增至字庫</button>
          </div>
        </div>
        <div id="custom-list" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5"></div>
      </div>
    </section>
<!-- 分頁 4：設定與統計 -->
    <section id="tab-settings" class="hidden space-y-4">
      <div class="bg-white dark:bg-slate-900 p-5 rounded-3xl border border-slate-200 dark:border-slate-800 shadow-sm space-y-4">
        <h2 class="text-base font-bold">學習統計概覽</h2>
<div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
          <div class="p-3 rounded-2xl bg-slate-50 dark:bg-slate-800/60 text-center">
            <div class="text-xs text-slate-500 dark:text-slate-400">今日練習</div>
            <div id="stat-today" class="text-2xl font-bold text-blue-600 dark:text-blue-400 mt-1">0</div>
          </div>
          <div class="p-3 rounded-2xl bg-slate-50 dark:bg-slate-800/60 text-center">
            <div class="text-xs text-slate-500 dark:text-slate-400">歷史準確率</div>
            <div id="stat-acc" class="text-2xl font-bold text-emerald-600 dark:text-emerald-400 mt-1">--%</div>
          </div>
          <div class="p-3 rounded-2xl bg-slate-50 dark:bg-slate-800/60 text-center">
            <div class="text-xs text-slate-500 dark:text-slate-400">平均速度</div>
<div class="text-2xl font-bold text-violet-600 dark:text-violet-400 mt-1"><span id="stat-cpm">0</span> <span class="text-xs font-normal">字/分</span></div>
          </div>
          <div class="p-3 rounded-2xl bg-slate-50 dark:bg-slate-800/60 text-center">
<div class="text-xs text-slate-500 dark:text-slate-400">最高連對</div>
            <div id="stat-best-streak" class="text-2xl font-bold text-amber-500 mt-1">0</div>
          </div>
          <div class="p-3 rounded-2xl bg-slate-50 dark:bg-slate-800/60 text-center">
            <div class="text-xs text-slate-500 dark:text-slate-400">偷看答案</div>
            <div id="stat-peek" class="text-2xl font-bold text-rose-500 mt-1">0</div>
          </div>
        </div>

        <!-- 7 日練習曲線 -->
        <div>
          <div class="flex items-center justify-between mb-2">
            <h3 class="text-sm font-bold">近 7 日練習量</h3>
            <span class="text-[11px] text-slate-400">每日作答字數</span>
          </div>
          <div id="chart-7d" class="flex items-end gap-2 h-24"></div>
</div>
      </div>

      <div class="bg-white dark:bg-slate-900 p-5 rounded-3xl border border-slate-200 dark:border-slate-800 shadow-sm space-y-4">
        <h2 class="text-base font-bold">偏好與資料管理</h2>
        <div class="flex items-center justify-between gap-3 py-2 border-b border-slate-100 dark:border-slate-800">
<div>
            <div class="text-sm font-medium">答對後自動跳下一題</div>
            <div class="text-xs text-slate-500 dark:text-slate-400">答對短暫停留後自動進入下一題</div>
          </div>
          <input id="opt-auto-next" type="checkbox" checked class="w-5 h-5 accent-blue-600 rounded cursor-pointer shrink-0" />
        </div>
        <div class="flex items-center justify-between gap-3 py-2 border-b border-slate-100 dark:border-slate-800">
          <div>
            <div class="text-sm font-medium">輸入滿碼自動判斷</div>
            <div class="text-xs text-slate-500 dark:text-slate-400">達到目標碼數時自動送出判斷</div>
          </div>
          <input id="opt-auto-check" type="checkbox" class="w-5 h-5 accent-blue-600 rounded cursor-pointer shrink-0" />
</div>
        <div class="flex items-center justify-between gap-3 py-2 border-b border-slate-100 dark:border-slate-800">
          <div>
            <div class="text-sm font-medium">速成模式（首尾兩碼）</div>
            <div class="text-xs text-slate-500 dark:text-slate-400">取字首、字尾兩碼作答，適合進階速成練習</div>
</div>
          <input id="opt-sucheng" type="checkbox" class="w-5 h-5 accent-blue-600 rounded cursor-pointer shrink-0" />
        </div>
        <div class="flex items-center justify-between gap-3 py-2 border-b border-slate-100 dark:border-slate-800">
          <div>
            <div class="text-sm font-medium">五色部件著色</div>
            <div class="text-xs text-slate-500 dark:text-slate-400">開關初級模式嘅部件上色效果</div>
          </div>
          <label class="flex items-center gap-2 shrink-0 cursor-pointer">
            <span id="opt-color-label" class="text-xs font-bold text-violet-600 dark:text-violet-400">開</span>
            <input id="opt-color-on" type="checkbox" checked class="w-6 h-6 accent-violet-600 rounded cursor-pointer" />
          </label>
        </div>
        <div class="flex items-center justify-between gap-3 py-2 border-b border-slate-100 dark:border-slate-800">
          <div>
<div class="text-sm font-medium">顯示虛擬鍵盤</div>
            <div class="text-xs text-slate-500 dark:text-slate-400">桌面電腦用實體鍵盤時可隱藏以騰出畫面</div>
          </div>
          <input id="opt-show-keyboard" type="checkbox" checked class="w-5 h-5 accent-blue-600 rounded cursor-pointer shrink-0" />
</div>
        <div class="flex items-center justify-between gap-3 py-2 border-b border-slate-100 dark:border-slate-800">
          <div>
            <div class="text-sm font-medium">答對／答錯音效</div>
            <div class="text-xs text-slate-500 dark:text-slate-400">以短促提示音回饋作答結果</div>
          </div>
          <input id="opt-sound" type="checkbox" checked class="w-5 h-5 accent-blue-600 rounded cursor-pointer shrink-0" />
        </div>
        <div class="flex items-center justify-between gap-3 py-2">
          <div>
            <div class="text-sm font-medium">深色護眼模式</div>
            <div class="text-xs text-slate-500 dark:text-slate-400">切換淺色與深色介面</div>
          </div>
          <button id="settings-theme-btn" type="button" class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-semibold hover:bg-slate-200 dark:hover:bg-slate-700 transition whitespace-nowrap">切換主題</button>
</div>

        <div class="pt-3 border-t border-slate-100 dark:border-slate-800 flex flex-wrap items-center gap-2">
<button id="export-backup-btn" type="button" class="px-4 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-semibold hover:bg-slate-200 dark:hover:bg-slate-700 transition whitespace-nowrap">📤 匯出備份</button>
          <button id="import-backup-btn" type="button" class="px-4 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-semibold hover:bg-slate-200 dark:hover:bg-slate-700 transition whitespace-nowrap">📥 匯入備份</button>
          <input id="backup-file" type="file" accept="application/json,.json" class="hidden" />
          <span class="text-[11px] text-slate-400 flex-1 min-w-[120px]">錯字、收藏、自訂字庫與統計會自動存入本機；轉新版本時會自動匯入舊記錄。匯出備份可作額外保險。</span>
        </div>
        <div id="record-status" class="text-[11px] text-emerald-600 dark:text-emerald-400 pt-1">本機記錄：自動儲存及跨版本匯入已開啟</div>

        <div class="pt-3 border-t border-slate-100 dark:border-slate-800 flex justify-end">
          <button id="reset-stats-btn" type="button" class="px-4 py-2 rounded-xl border border-rose-200 dark:border-rose-900 text-rose-600 dark:text-rose-400 hover:bg-rose-50 dark:hover:bg-rose-950/50 text-xs font-semibold transition">
重置學習紀錄與錯題本
          </button>
        </div>
      </div>

      <div class="bg-white dark:bg-slate-900 p-5 rounded-3xl border border-slate-200 dark:border-slate-800 shadow-sm space-y-2 text-xs text-slate-600 dark:text-slate-300">
        <h3 class="text-sm font-bold text-slate-800 dark:text-slate-100 mb-2">五色取碼視覺說明</h3>
        <div class="flex flex-wrap gap-2">
          <span class="px-2.5 py-1 rounded-lg bg-slate-700/10 text-slate-700 dark:bg-slate-300/15 dark:text-slate-300 font-semibold">第 1 碼：炭灰</span>
          <span class="px-2.5 py-1 rounded-lg bg-orange-500/10 text-orange-600 dark:text-orange-400 font-semibold">第 2 碼：亮橘</span>
          <span class="px-2.5 py-1 rounded-lg bg-blue-600/10 text-blue-600 dark:text-blue-400 font-semibold">第 3 碼：寶藍</span>
          <span class="px-2.5 py-1 rounded-lg bg-green-500/10 text-green-600 dark:text-green-400 font-semibold">第 4 碼：鮮綠</span>
          <span class="px-2.5 py-1 rounded-lg bg-purple-500/10 text-purple-600 dark:text-purple-400 font-semibold">第 5 碼：紫色</span>
</div>
        <p class="pt-2 leading-relaxed">
          所有紀錄、錯題本、收藏、自訂字庫與設定皆自動儲存於本機瀏覽器（<code>localStorage</code> + <code>IndexedDB</code> 雙重備份）。新版本開啟時會自動尋找並匯入舊版本記錄；只要用返同一個瀏覽器，轉版本唔使手動匯入。介面樣式首次載入需要網絡連接 Tailwind CDN，其後練習資料只存本機。
        </p>
      </div>
    </section>

  </main>

  <!-- 底部固定導覽列 -->
  <nav class="fixed bottom-0 inset-x-0 z-30 bg-white/95 dark:bg-slate-900/95 backdrop-blur-md border-t border-slate-200 dark:border-slate-800 pb-[env(safe-area-inset-bottom)]">
    <div class="max-w-3xl mx-auto grid grid-cols-4 h-16">
      <button type="button" data-tab="practice" class="nav-btn min-w-0 px-1 flex flex-col items-center justify-center gap-0.5 text-blue-600 dark:text-blue-400 font-semibold whitespace-nowrap">
        <span class="text-lg leading-none">⌨️</span>
        <span class="text-[11px] leading-tight truncate">練習</span>
      </button>
      <button type="button" data-tab="dict" class="nav-btn min-w-0 px-1 flex flex-col items-center justify-center gap-0.5 text-slate-500 dark:text-slate-400 hover:text-slate-800 dark:hover:text-slate-200 font-medium whitespace-nowrap">
<span class="text-lg leading-none">📖</span>
<span class="text-[11px] leading-tight truncate">字典</span>
      </button>
      <button type="button" data-tab="notebook" class="nav-btn min-w-0 px-1 flex flex-col items-center justify-center gap-0.5 text-slate-500 dark:text-slate-400 hover:text-slate-800 dark:hover:text-slate-200 font-medium whitespace-nowrap">
        <span class="text-lg leading-none">🔖</span>
        <span class="text-[11px] leading-tight truncate">題本</span>
      </button>
      <button type="button" data-tab="settings" class="nav-btn min-w-0 px-1 flex flex-col items-center justify-center gap-0.5 text-slate-500 dark:text-slate-400 hover:text-slate-800 dark:hover:text-slate-200 font-medium whitespace-nowrap">
        <span class="text-lg leading-none">⚙️</span>
        <span class="text-[11px] leading-tight truncate">設定</span>
      </button>
    </div>
  </nav>

  <!-- 重置確認彈窗 -->
  <div id="confirm-modal" class="hidden fixed inset-0 z-50 bg-slate-950/50 flex items-center justify-center p-4">
<div class="bg-white dark:bg-slate-900 rounded-3xl p-5 max-w-xs w-full shadow-xl border border-slate-200 dark:border-slate-800 space-y-4">
<h3 class="text-base font-bold">確認重置</h3>
      <p class="text-xs text-slate-600 dark:text-slate-300 leading-relaxed">將會清除統計、連對紀錄及錯題本（含錯題歷史）；<strong>收藏與自訂字庫會保留</strong>。此操作無法復原，確定繼續嗎？</p>
      <div class="flex justify-end gap-2">
        <button id="modal-cancel" type="button" class="px-4 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-semibold">取消</button>
        <button id="modal-ok" type="button" class="px-4 py-2 rounded-xl bg-rose-600 text-white text-xs font-semibold">確定清除</button>
      </div>
    </div>
  </div>

  <!-- 字根總表彈窗 -->
  <div id="radical-modal" class="hidden fixed inset-0 z-50 bg-slate-950/50 flex items-center justify-center p-4" role="dialog" aria-modal="true" aria-label="倉頡字根總表">
    <div class="bg-white dark:bg-slate-900 rounded-3xl p-5 max-w-md w-full shadow-xl border border-slate-200 dark:border-slate-800 space-y-3 max-h-[82vh] flex flex-col">
<div class="flex items-center justify-between">
        <h3 class="text-base font-bold">24 倉頡字母字根總表</h3>
<button id="radical-modal-close" type="button" class="p-1.5 rounded-xl hover:bg-slate-100 dark:hover:bg-slate-800 text-slate-500" aria-label="關閉字根表">✕</button>
      </div>
      <div id="radical-modal-body" class="grid grid-cols-1 sm:grid-cols-2 gap-2 overflow-y-auto no-scrollbar"></div>
    </div>
  </div>

  <!-- 限時／測驗報告彈窗 -->
  <div id="report-modal" class="hidden fixed inset-0 z-50 bg-slate-950/50 flex items-center justify-center p-4" role="dialog" aria-modal="true" aria-label="練習報告">
    <div class="bg-white dark:bg-slate-900 rounded-3xl p-5 max-w-sm w-full shadow-xl border border-slate-200 dark:border-slate-800 space-y-4">
      <h3 class="text-base font-bold">練習報告</h3>
      <div id="report-body"></div>
      <div class="flex justify-end gap-2">
        <button id="report-close" type="button" class="px-4 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-semibold">返回練習</button>
</div>
    </div>
  </div>

  <script>
  // 全域封裝：避免變數污染 window，減少名稱衝突
  (function () {
'use strict';

    // =========================================================================
    // 1. 倉頡字根對照表、鍵盤排列與五色配色
    // =========================================================================
    const CJ_MAP = {
      A: '日', B: '月', C: '金', D: '木', E: '水', F: '火', G: '土',
      H: '竹', I: '戈', J: '十', K: '大', L: '中', M: '一', N: '弓',
      O: '人', P: '心', Q: '手', R: '口', S: '尸', T: '廿', U: '山',
      V: '女', W: '田', X: '難', Y: '卜', Z: '重'
    };

    const KB_ROWS = [
      ['Q', 'W', 'E', 'R', 'T', 'Y', 'U', 'I', 'O', 'P', 'BACKSPACE'],
      ['A', 'S', 'D', 'F', 'G', 'H', 'J', 'K', 'L', 'ENTER'],
      ['Z', 'X', 'C', 'V', 'B', 'N', 'M'],
      ['SPACE']
    ];

    const FIVE_COLORS = [
      { bg: 'bg-slate-700/10 dark:bg-slate-300/15', text: 'text-slate-700 dark:text-slate-200', border: 'border-slate-400/50 dark:border-slate-500', hex: '#334155', darkHex: '#cbd5e1' },
      { bg: 'bg-orange-500/10 dark:bg-orange-500/20', text: 'text-orange-600 dark:text-orange-400', border: 'border-orange-300 dark:border-orange-500/50', hex: '#f97316', darkHex: '#fb923c' },
{ bg: 'bg-blue-600/10 dark:bg-blue-500/20', text: 'text-blue-600 dark:text-blue-400', border: 'border-blue-300 dark:border-blue-500/50', hex: '#2563eb', darkHex: '#60a5fa' },
      { bg: 'bg-green-500/10 dark:bg-green-500/20', text: 'text-green-600 dark:text-green-400', border: 'border-green-300 dark:border-green-500/50', hex: '#22c55e', darkHex: '#4ade80' },
      { bg: 'bg-purple-500/10 dark:bg-purple-500/20', text: 'text-purple-600 dark:text-purple-400', border: 'border-purple-300 dark:border-purple-500/50', hex: '#a855f7', darkHex: '#c084fc' }
    ];

    function getRadicalColor(ch, idx = 0) {
      // 五色 = 取碼順序：第1碼炭灰、第2碼亮橘、第3碼寶藍、第4碼鮮綠、第5碼紫色
      return FIVE_COLORS[idx % FIVE_COLORS.length];
    }

    // 初級五色部件遮罩（SVG 120x120 視窗座標 [x, y, w, h]）
    const CHAR_COMPONENT_MASKS = {
      '倉': [
        [10, 6, 100, 38],  // 人 (炭灰)
        [48, 28, 24, 18],  // 戈/點 (亮橘)
        [28, 44, 64, 34],  // 日 (寶藍)
        [30, 78, 60, 36]   // 口 (鮮綠)
      ],
      '頡': [
        [6, 6, 52, 54],    // 土 (炭灰)
[10, 60, 44, 48],  // 口 (亮橘)
        [58, 6, 56, 26],   // 一 (寶藍)
        [60, 32, 50, 50],  // 月/目 (鮮綠)
        [56, 82, 58, 34]   // 金/八 (紫色)
      ],
      '詢': [
        [6, 6, 46, 56],   // 言字旁上半（炭灰）
        [6, 62, 46, 52],  // 言字旁口部（亮橘）
        [52, 6, 62, 108], // 外框包部（寶藍）
        [58, 40, 38, 54]  // 內部日部（鮮綠）
      ],
      '明': [[10, 14, 44, 86], [54, 10, 56, 100]],
      '好': [[8, 10, 46, 100], [54, 10, 58, 46], [54, 56, 58, 54]], // 女(灰) + 弓(橘) + 木(藍)
      '你': [[8, 8, 36, 104], [44, 8, 68, 44], [44, 52, 68, 60]],
      '我': [[8, 8, 50, 104], [58, 8, 54, 104]],
      '他': [[8, 8, 38, 104], [46, 8, 66, 104]],
      '的': [[8, 10, 48, 100], [56, 10, 56, 100]],
      '是': [[16, 8, 88, 50], [16, 58, 88, 54]],
      '有': [[12, 8, 96, 42], [24, 50, 72, 62]],
      '在': [[12, 8, 96, 44], [12, 52, 96, 60]],
      '和': [[8, 10, 52, 100], [60, 10, 52, 100]],
      '說': [[8, 8, 40, 56], [8, 64, 40, 48], [48, 8, 64, 44], [48, 52, 64, 60]],
      '話': [[8, 8, 40, 56], [8, 64, 40, 48], [48, 8, 64, 48], [48, 56, 64, 56]],
'講': [[8, 8, 40, 56], [8, 64, 40, 48], [48, 8, 64, 104]],
      '港': [[8, 8, 32, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '睇': [[8, 8, 36, 104], [44, 8, 68, 104]],
      '嘅': [[8, 8, 30, 104], [38, 8, 36, 104], [74, 8, 38, 104]],
      '佢': [[8, 8, 36, 104], [44, 8, 68, 104]],
      '咁': [[8, 8, 34, 104], [42, 8, 70, 104]],
      '咗': [[8, 8, 34, 104], [42, 8, 70, 104]],
      '唔': [[8, 8, 34, 104], [42, 8, 70, 44], [42, 52, 70, 60]],
      '嚟': [[8, 8, 30, 104], [38, 8, 74, 104]],
      '判': [[8, 8, 62, 104], [72, 8, 40, 104]]
    };

    const CHAR_COMPONENT_ENCLOSED_MASKS = {
      '國': [[6, 6, 108, 108], [42, 22, 50, 44], [36, 48, 46, 28], [30, 82, 60, 12]],
      '圍': [[6, 6, 108, 108], [36, 22, 48, 24], [36, 50, 48, 10], [36, 62, 48, 26]],
      '圈': [[6, 6, 108, 108], [38, 22, 44, 26], [36, 52, 48, 20], [36, 72, 48, 18]],
      '圖': [[6, 6, 108, 108], [36, 22, 48, 24], [36, 48, 48, 18], [34, 66, 52, 24]],
      '團': [[6, 6, 108, 108], [38, 22, 44, 18], [36, 42, 48, 26], [36, 68, 48, 22]],
'固': [[6, 6, 108, 108], [38, 24, 44, 22], [36, 48, 48, 28]],
      '園': [[6, 6, 108, 108], [38, 22, 44, 22], [36, 46, 48, 24], [36, 70, 48, 20]],
      '圓': [[6, 6, 108, 108], [38, 22, 44, 22], [36, 46, 48, 24], [36, 70, 48, 20]],
      '同': [[6, 6, 108, 108], [30, 40, 60, 12], [32, 54, 56, 30]],
      '回': [[6, 6, 108, 108], [34, 30, 52, 60]],
      '因': [[6, 6, 108, 108], [28, 28, 64, 64]],
      '四': [[6, 6, 108, 108], [30, 30, 60, 58]],
      '門': [[6, 6, 34, 108], [80, 6, 34, 108]],
      '問': [[6, 6, 34, 108], [80, 6, 34, 108], [34, 40, 46, 40]],
      '開': [[6, 6, 34, 108], [80, 6, 34, 108], [34, 26, 46, 12], [34, 44, 46, 44]],
      '關': [[6, 6, 34, 108], [80, 6, 34, 108], [34, 24, 46, 18], [34, 44, 46, 18], [34, 64, 46, 22]],
      '閉': [[6, 6, 34, 108], [80, 6, 34, 108], [34, 28, 46, 22], [34, 52, 46, 34]],
      '閃': [[6, 6, 34, 108], [80, 6, 34, 108], [34, 34, 46, 46]],
      '聞': [[6, 6, 34, 108], [80, 6, 34, 108], [34, 26, 46, 22], [34, 50, 46, 34]],
      '闊': [[6, 6, 34, 108], [80, 6, 34, 108], [34, 24, 46, 16], [34, 42, 46, 16], [34, 60, 46, 24]],
'閣': [[6, 6, 34, 108], [80, 6, 34, 108], [34, 24, 46, 16], [34, 42, 46, 16], [34, 60, 46, 24]],
      '間': [[6, 6, 34, 108], [80, 6, 34, 108], [34, 34, 46, 46]],
      '悶': [[6, 6, 34, 108], [80, 6, 34, 108], [32, 38, 50, 44]],
    };

    const CHAR_COMPONENT_TUNED_LR_MASKS = {
      '隊': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '階': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '限': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '附': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '陳': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '陸': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '陽': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '陰': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '陪': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '隨': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '院': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
'際': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
'陣': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '除': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '防': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '隔': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '那': [[8, 8, 66, 104], [80, 8, 32, 104]],
      '都': [[8, 8, 66, 104], [80, 8, 32, 104]],
      '部': [[8, 8, 66, 104], [80, 8, 32, 104]],
      '鄰': [[8, 8, 66, 104], [80, 8, 32, 104]],
      '郵': [[8, 8, 66, 104], [80, 8, 32, 104]],
      '郊': [[8, 8, 66, 104], [80, 8, 32, 104]],
      '貼': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '財': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '販': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '則': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '鮮': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '雞': [[8, 8, 68, 104], [82, 8, 30, 104]],
      '鴨': [[8, 8, 68, 104], [82, 8, 30, 104]],
'鵝': [[8, 8, 68, 104], [82, 8, 30, 104]],
'好': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '姐': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '妹': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '媽': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '奶': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '妨': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '婦': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '嫁': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '嬌': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '妙': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '奴': [[8, 8, 32, 104], [42, 8, 70, 104]],
      '如': [[8, 8, 32, 104], [42, 8, 70, 104]],
      '始': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '她': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '快': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '慢': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
'情': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '怕': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '慘': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '懂': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '憤': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '恨': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '慌': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '恢': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '悔': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '慣': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '憐': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '忙': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '惱': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '懼': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '懶': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '性': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
'紅': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '綠': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '紙': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '線': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '編': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '純': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '紛': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '給': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '繪': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '級': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '繼': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '結': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '經': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '糾': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '絕': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '練': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
'紹': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '繩': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '絲': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '縮': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '統': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '網': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '維': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '細': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '續': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '組': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '約': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '織': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '總': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '你': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '他': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '作': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
'做': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '住': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '位': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '件': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '倍': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '俾': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '借': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '保': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '伯': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '但': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '候': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '停': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '仍': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '任': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '們': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '偶': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
'佛': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '偏': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '仔': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '個': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '企': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '便': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '側': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '傳': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '信': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '修': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '休': [[8, 8, 30, 104], [40, 8, 72, 104]],
      '依': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '佢': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '海': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '河': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '湖': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
'港': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '清': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '淺': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '深': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '洗': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '汗': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '江': [[8, 8, 28, 104], [38, 8, 74, 104]],
      '洪': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '浮': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '流': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '溫': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '滑': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '游': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '泳': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '沙': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '泥': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
'濕': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '油': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '汽': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '浪': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '濃': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '湯': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '酒': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '漢': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '法': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '波': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '沒': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '滿': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '治': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '滴': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '洲': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '消': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
'淨': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '濱': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '沉': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '池': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '淡': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '濁': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '泛': [[8, 8, 28, 104], [38, 8, 74, 50], [38, 58, 74, 54]],
      '打': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '拍': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '排': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '拉': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '推': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '搬': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '抬': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '掉': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '捉': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
'找': [[8, 8, 32, 104], [42, 8, 70, 104]],
      '攞': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '執': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '換': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '掃': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '擺': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '搵': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '握': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '提': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '批': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '撫': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '指': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '攀': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '摸': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '操': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '林': [[8, 8, 34, 104], [44, 8, 68, 104]],
'森': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
'杯': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '椅': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '樹': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '根': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '枝': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '桌': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '機': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '極': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '棋': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '格': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '橋': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '樓': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '梳': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '相': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '橙': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
'梨': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
'蕉': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '權': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '案': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '本': [[8, 8, 34, 104], [44, 8, 68, 104]],
      '燈': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '炒': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '炸': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '烤': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '炮': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '燒': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '煙': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '炭': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '熱': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '熟': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '煮': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
'焦': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
'然': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '照': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '地': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '壞': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '城': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '場': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '坑': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '塊': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '墊': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '坐': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '壓': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '境': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '均': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '埋': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '銅': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
'鐵': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
'銀': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '鋁': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '錫': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '針': [[8, 8, 30, 104], [40, 8, 72, 104]],
      '釘': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '鎚': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '鋸': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '錢': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '錶': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '鎖': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '錯': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '鏡': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '鐘': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '釣': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '鈍': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
'記': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
'認': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '語': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '讀': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '詞': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '請': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '說': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '話': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '講': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '識': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '謝': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '議': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '評': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '訴': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '設': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '許': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
'訊': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
'調': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '論': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '謂': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '謀': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '詩': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '試': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '誠': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '該': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '讓': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '誰': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '證': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '誤': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '詢': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '訓': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '訂': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
'訪': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
'纏': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '腹': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '肚': [[8, 8, 36, 104], [46, 8, 66, 104]],
      '腰': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '腳': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '腿': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '肝': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '肺': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '腸': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '膀': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '胸': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '臂': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '掌': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '股': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '肥': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
'脫': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
'膠': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '膽': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '服': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '朋': [[8, 8, 36, 104], [46, 8, 66, 104]],
      '胃': [[8, 8, 34, 104], [44, 8, 68, 104]],
      '肉': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '膚': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '臉': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '膝': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '輕': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '軟': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '輪': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '輛': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '輔': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '車': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
'轉': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '輝': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
'輩': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '騎': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '驅': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '馳': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '驗': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '張': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '強': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '彈': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '弱': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '吃': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '喝': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '唱': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '吹': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '叫': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
'咬': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '哭': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
'喊': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '味': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '咖': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '啡': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '嘴': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '呻': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '嗌': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '嗅': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '吞': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '嘔': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '名': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '只': [[8, 8, 30, 104], [40, 8, 72, 104]],
      '古': [[8, 8, 34, 104], [44, 8, 68, 104]],
      '句': [[8, 8, 30, 104], [40, 8, 72, 104]],
      '台': [[8, 8, 32, 104], [42, 8, 70, 104]],
'品': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '愁': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
'驚': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '急': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '惡': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '恐': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '碗': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '碟': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '破': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '硬': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '石': [[8, 8, 34, 104], [44, 8, 68, 104]],
      '碑': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '硯': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '碼': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '理': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '玩': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
'環': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '班': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
'眼': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '睇': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '睡': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '看': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '見': [[8, 8, 36, 104], [46, 8, 66, 50], [46, 58, 66, 54]],
      '覺': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '盲': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '男': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '果': [[8, 8, 34, 104], [44, 8, 68, 104]],
      '買': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '畀': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '留': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '番': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '畫': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
'界': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '路': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
'跑': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '跳': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '趕': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '跌': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '距': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '踩': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '跟': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '踐': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '魚': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '鳥': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '秋': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '種': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '稻': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '稱': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
'積': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '程': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
'粉': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '糖': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '粗': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '料': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '類': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '糕': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '粥': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '精': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '神': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '禮': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '視': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '社': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '福': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '衫': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
'褲': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '襪': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
'補': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '被': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '袋': [[8, 8, 30, 104], [40, 8, 72, 50], [40, 58, 72, 54]],
      '表': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '初': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '裝': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '帽': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '幅': [[8, 8, 32, 104], [42, 8, 70, 50], [42, 58, 70, 54]],
      '幫': [[8, 8, 34, 104], [44, 8, 68, 50], [44, 58, 68, 54]],
      '是': [[8, 8, 104, 50], [8, 56, 104, 50]],
      '有': [[8, 8, 104, 50], [8, 56, 104, 50]],
      '在': [[8, 8, 104, 50], [8, 56, 104, 50]],
      '早': [[8, 8, 104, 50], [8, 56, 104, 50]],
      '星': [[8, 8, 104, 50], [8, 56, 104, 50]],
      '今': [[8, 8, 104, 50], [8, 56, 104, 50]],
'公': [[8, 8, 104, 50], [8, 56, 104, 50]],
      '分': [[8, 8, 104, 50], [8, 56, 104, 50]],
      '六': [[8, 8, 104, 50], [8, 56, 104, 50]],
'百': [[8, 8, 104, 50], [8, 56, 104, 50]],
      '千': [[8, 8, 104, 50], [8, 56, 104, 50]],
      '生': [[8, 8, 104, 50], [8, 56, 104, 50]],
      '青': [[8, 8, 104, 50], [8, 56, 104, 50]],
      '黃': [[8, 8, 104, 50], [8, 56, 104, 50]],
      '香': [[8, 8, 104, 50], [8, 56, 104, 50]],
      '爸': [[8, 8, 104, 50], [8, 56, 104, 50]],
    };




    function getComponentMasks(char, codeLen) {
      // 只有手動定義過部件遮罩的字才上色；未收錄嘅字唔再用左右／上下矩形亂切，避免標色錯位誤導初學者
      return CHAR_COMPONENT_MASKS[char] || CHAR_COMPONENT_ENCLOSED_MASKS[char] || CHAR_COMPONENT_TUNED_LR_MASKS[char] || null;
    }

    function renderColoredCharSVG(char, code, isDark) {
      const len = Math.max(1, (code || '').length);
      const masks = getComponentMasks(char, len);

      // 暫無五色部件遮罩：以「首碼對應顏色」整字單色著色，唔再用矩形亂切
      if (!masks) {
        const base = getRadicalColor((code || 'M')[0], 0);
const fillHex = isDark ? base.darkHex : base.hex;
        return `
          <svg class="colored-char-svg w-28 h-28 sm:w-32 sm:h-32 overflow-visible" viewBox="0 0 120 120" aria-label="${char}">
<text x="60" y="96" text-anchor="middle" font-size="98" font-weight="700" fill="${fillHex}">${char}</text>
          </svg>
        `;
      }

      const uid = 'cjclip_' + Math.random().toString(36).slice(2, 8);
      let defs = '';
      let layers = '';
      const total = Math.min(masks.length, 5);

      for (let i = 0; i < total; i++) {
        const [x, y, w, h] = masks[i];
        const colorObj = FIVE_COLORS[i] || FIVE_COLORS[4];
        const fillHex = isDark ? colorObj.darkHex : colorObj.hex;
        const clipId = `${uid}_${i}`;
        defs += `<clipPath id="${clipId}"><rect x="${x}" y="${y}" width="${w}" height="${h}" /></clipPath>`;
        layers += `<text x="60" y="96" text-anchor="middle" font-size="98" font-weight="700" fill="${fillHex}" clip-path="url(#${clipId})">${char}</text>`;
}

      return `
        <svg class="colored-char-svg w-28 h-28 sm:w-32 sm:h-32 overflow-visible" viewBox="0 0 120 120" aria-label="${char}">
          <defs>${defs}</defs>
          ${layers}
</svg>
      `;
    }

    // =========================================================================
    // 2. 內建已清理的香港常用繁體單字倉頡碼字庫（無詞組、無虛構碼）
    // =========================================================================
    const RAW_HK_1000 = [
      '倉 OIAR','頡 GRMBC','詢 YRPA','日 A','月 B','金 C',
      '木 D','水 E','火 F','土 G','竹 H','戈 I',
      '十 J','大 K','中 L','一 M','弓 N','人 O',
      '心 P','手 Q','口 R','尸 S','廿 T','山 U',
      '女 V','田 W','卜 Y','明 AB','好 VND','你 ONF',
      '我 HQI','他 OPD','的 HAPI','了 NN','二 MM','三 MMM',
      '上 YM','下 MY','小 NC','天 MK','王 MG','工 MLM',
      '干 MJ','早 AJ','是 AMYO','有 KB','在 KLG','子 ND',
      '力 KS','又 NK','文 YK','不 MF','入 OH','八 HO',
      '九 KN','七 JU','五 MDM','六 YC','四 WC','百 MA',
      '千 HJ','生 HQM','用 BQ','白 HA','目 BU','石 MR',
      '古 JR','只 RC','右 KR','左 KM','加 KSR','同 BMR',
      '名 NIR','門 AN','去 GI','來 DOO','公 CI','友 KE',
      '今 OIN','年 OQ','多 NINI','少 FH','出 UU','打 QMN',
      '字 JND','內 OB','外 NIY','東 DW','西 MCW','南 JBTJ',
      '北 LMP','前 TBLN','後 HOVIE','甲 WL','由 LW','申 LWL',
      '電 MBWU','自 HBU','見 BUHU','貝 BUC','頁 MBUC','風 HNHLI',
      '雲 MBMMI','雨 MLBY','雪 MBSM','雷 MBW','地 GPD','林 DD',
      '森 DDD','炎 FF','光 FMU','星 AHQM','時 AGDI','分 CSH',
      '秒 HDFH','鐘 CYTG','點 WFYR','午 OJ','晚 ANAU','夜 YONK',
      '朝 JJB','陽 NLAMH','陰 NLOII','春 QKA','夏 MUHE','秋 HDF',
      '冬 HEY','旁 YBYHS','高 YRBR','低 OHPM','長 SMV','短 OKMRT',
      '胖 BFQ','瘦 KHXE','美 TGK','醜 MWHI','壞 GYWV','新 YDHML',
      '舊 TOGX','冷 IMOII','熱 GIF','快 PDK','慢 PAWE','重 HJWG',
      '輕 JJMVM','軟 JJNO','硬 MRMLK','清 EQMB','黑 WGF','紅 VFM',
      '藍 TSIT','黃 TMWC','綠 VFVNE','紫 YPVIF','灰 KF','銀 CAV',
      '銅 CBMR','鐵 CJIG','紙 VFHVP','筆 HLQ','書 LGA','畫 LGWM',
      '本 DM','詞 YRSMR','語 YRMMR','句 PR','讀 YRGWC','寫 JHXF',
      '記 YRSU','聽 SGJWP','說 YRCRU','講 YRTTB','睇 BUCNH','話 YRHJR',
      '問 ANR','答 HOMR','想 DUP','知 OKR','識 YRYIA','學 HBND',
      '教 JDOK','校 DYCK','師 HRMLB','哥 MRNR','弟 CNLH','姐 VBM',
      '妹 VJD','爸 CKAU','媽 VSQF','仔 OND','男 WKS','夫 QO',
      '妻 JLV','父 CK','母 WYI','家 JMSO','庭 INKG','屋 SMIG',
      '房 HSYHS','廳 ISGP','窗 JCHWK','床 ID','桌 YAD','椅 DKMR',
      '燈 FNOT','鏡 CYTU','匙 AOP','杯 DMF','碗 MRJNU','碟 MRPTD',
      '筷 HPDK','刀 SH','叉 EI','茶 TOD','咖 RKSR','啡 RLMY',
      '奶 VNHS','酒 EMCW','飯 OIHE','麵 JNMWL JEMWL','粥 NFDN','肉 OBO',
      '魚 NWF','菜 TBD','果 WD','瓜 HVIO','梨 HND','蘋 TYHC',
      '橙 DNOT','香 HDA','蕉 TOGF','牛 HQ','豬 MOJKA','雞 BKOG',
      '鴨 WLHAF','羊 TQ','狗 KHPR','貓 BHTW','鳥 HAYF','蝦 LIRYE',
      '蟹 NQLMI','花 TOP','草 TAJ','樹 DGTI','葉 TPTD','根 DAV',
      '枝 DJE','蟲 LILII','蛇 LIJP','馬 SQSF','車 JWJ','巴 AU',
      '士 JM','船 HYCR','機 DVII DVIK','飛 NOHTO','站 YTYR','路 RMHER',
      '街 HOGGN','橋 DHKB','港 ETCU','海 EOWY','河 EMNR','湖 EJRB',
      '川 LLL','衣 YHV','衫 LHHH','褲 LIJJ','鞋 TJGG','帽 LBABU',
      '襪 LTWI','袋 OPYHV','包 PRU','錶 CQMV','傘 OOOJ','巾 LB',
      '皮 DHE','毛 HQU','頭 MTMBC','面 MWYL','眼 BUAV','耳 SJ',
      '鼻 HUWML','舌 HJR','齒 YMUOO','牙 MVDH','嘴 RYPB','頸 MMMBC',
      '肩 HSB','胸 BPUK','背 LPB','腹 BOAE','肚 BG','腰 BMWV',
      '臂 SJB','掌 FBRQ','指 QPA','腳 BCRL','腿 BYAV','膝 BDOE',
      '肝 BMJ','肺 BJB','胃 WB','腸 BAMH','血 HBT','骨 BBB',
      '神 IFLWL','醫 SEMCW','病 KMOB','痛 KNIB','藥 TVID','針 CJ',
      '丸 KNI','貼 BCYR','掃 QSMB','洗 EHGU','乾 JJON','濕 EAVF',
      '臭 HUIK','甜 HRTM','酸 MWICE','苦 TJR','辣 YJDL','鹹 YWIHR',
      '淡 EFF','油 ELW','鹽 SWBT','糖 FDILR','米 FD','豆 MRT',
      '蛋 NOLMI','餅 OITT','湯 EAMH','煮 JAF','炒 FFH','蒸 TNEF',
      '炸 FHS','滾 EYCV','烤 FJKS','凍 IMDW','暖 ABME','涼 EYRF',
      '飽 OIPRU','餓 OIHQI','渴 EAPV','飲 OINO','食 OIAV','吃 RON',
      '喝 RAPV','睡 BUHJM','醒 MWAHM','起 GORU','刷 SBLN','梳 DYIU',
      '換 QNBK','穿 JCMVH','返 YHE','作 OHS','做 OJRK','拍 QHA',
      '片 LLML','戲 YTI','劇 YOLN','玩 MGMMU','笑 HHK','哭 RRIK',
      '唱 RAA','跳 RMLMO','跑 RMPRU','走 GYO','行 HOMMN','停 OYRN',
      '坐 OOG','企 OYLM','訓 YRLLL','瞓 BUYRL','買 WLBUC','賣 GWLC',
      '畀 WML','俾 OHHJ','借 OTA','還 YWLV','送 YTK','收 VLOK',
      '開 ANMT','關 ANVIT','閉 ANDH','鎖 CFBC','找 QI','攞 QWLG',
      '執 GJKNI','放 YSOK','拿 OMRQ','捉 QRYO','拉 QYT','推 QOG',
      '搬 QHYE','抬 QIR','掉 QYAJ','跌 RMHQO','爬 HOAU','游 EYSD',
      '泳 EINE','騎 SFKMR','搭 QTOR','等 HGDI','幫 GIHAB','助 BMKS',
      '求 IJE','信 OYMR','郵 HMNL','寄 JKMR','件 OHQ','盒 OMRT',
      '箱 HDBU','桶 DNIB','瓶 TTMVN','罐 OUTRG','盤 HEBT','盆 CSHT',
      '墨 WGFG','硯 MRBUU','尺 SO','剪 TBNH','膠 BSMH','線 VFHAE',
      '釘 CMN','鎚 CYHR','鋸 CSJR','霧 MBNHS','閃 ANO','亮 YRBU YRBN',
      '青 QMB','褐 LAPV','粉 FDCSH','鋼 CBTU','鋁 CRHR','錫 CAPH',
      '沙 EFH','泥 ESP','炭 UMF','煤 FTMD','氣 ONFD','冰 IME',
      '汽 EOMN','煙 FMWG','露 MBRMR','霜 MBDBU','辰 MMMV','空 JCM',
      '嘅 RAIU','佢 OSS','啲 RHAI','咁 RTM','咗 RKM','喺 ROHF',
      '冇 KB','唔 RMMR','嚟 RHHE','到 MGLN','無 OTF','邊 YHUS',
      '度 ITE','樣 DTGE','野 WGNIN','嘢 RWGN','事 JLLN','情 PQMB',
      '緊 SEVIF','過 YBBR','住 OYG','著 TJKA','着 TQBU','完 JMMU',
      '晒 AMCW','埋 GWG','落 TEHR','番 HDW','熄 FHUP','除 NLOMD',
      '戴 JIWTC','脫 BCRU','沖 EL','抹 QDJ','拖 QOPD','抌 QLBU',
      '擺 QWLP','搵 QWOT','望 YBHG','聞 ANSJ','嗅 RHUK','咬 RYCK',
      '吞 HKR MKR','嘔 RSRR','舔 HRHKP','舐 HRHVP','吹 RNO','鬧 LNYLB',
      '嗌 RTCT','喊 RIHR','叫 RVL','呻 RLWL','嬲 WSVWS','驚 TKSQF',
      '怕 PHA','愛 BBPE','疼 KHEY','攰 JEKS','爽 KKKK','穩 HDBMP',
      '平 MFJ','貴 LMBUC','真 JBMC','假 ORYE','衰 YWMV','靚 QBBUU',
      '肥 BAU','粗 FDBM','幼 VIKS','厚 MAND','薄 TEII','深 EBCD',
      '淺 EII','闊 ANEHR','窄 JCHS','遠 YGRV','近 YHML','密 JPHU',
      '疏 NMYIU','濁 EWLI','滑 EBBB','鈍 CPU','尖 FK','圓 WRBC',
      '方 YHS','扁 HSBT','直 JBMM','曲 TW','彎 VFN','斜 ODYJ',
      '正 MYLM','歪 MFMYM','滿 ETLB','實 JWJC','安 JV','案 JVD',
      '按 QJV','暗 AYTA','吧 RAU','班 MGILG MGHLG','般 HYHNE','半 FQ',
      '辦 YJKSJ','傍 OYBS','膀 BYBS','胞 BPRU','保 ORD','堡 ODG',
      '報 GJSLE','暴 ATCE','爆 FATE','悲 LYP','碑 MRHHJ','輩 LYJWJ',
      '倍 OYTR','備 OTHB','被 LDHE','奔 KJT','笨 HDM','崩 UBB',
      '逼 YMRW','比 PP','彼 HODHE','必 PH','幣 FKLB','畢 WTJ',
      '避 YSRJ','編 VFHSB','鞭 TJOMK','便 OMLK','變 VFOK','辨 YJILJ YJHLJ',
      '辯 YJYRJ','標 DMWF','表 QMV','別 RSLN','賓 JMHC','濱 EJMC',
      '兵 OMC','丙 MOB','並 TTC','波 EDHE','播 QHDW','伯 OHA',
      '搏 QIBI','補 LIJB','捕 QIJB','佈 OKLB','步 YLMH','部 YRNL',
      '猜 KHQMB','才 DH','材 DDH','財 BCDH','裁 JIYHV','採 QBD',
      '踩 RMBD','參 IIIH','殘 MNII','慘 PIIH','餐 YEOIV','藏 TIMS',
      '操 QRRD','側 OBCN','測 EBCN','策 HDB','層 SCWA','插 QHJX',
      '查 DAM','察 JBOF','差 TQM','拆 QHMY','產 YHHQM YKMHM','纏 VFIWG',
      '常 FBRLB','償 OFBC','場 GAMH','廠 IFBK','超 GOSHR','抄 QFH',
      '潮 EJJB','吵 RFH','徹 HOYBK','沉 EBHU EBHN','陳 NLDW','晨 AMMV',
      '稱 HDBGB','成 IHS','呈 RHG','誠 YRIHS','承 NNQO','城 GIHS',
      '乘 HDLP','程 HDRHG','懲 HKP','池 EPD','馳 SFPD','遲 YSYQ',
      '持 QGDI','赤 GLNC','衝 HOHGN','充 YIHU','抽 QLW','愁 HFP',
      '酬 MWILL MWHLL','初 LSH','廚 IGTI','楚 DDNYO','處 YPHEN','觸 NBWLI',
      '傳 OJII','創 ORLN','垂 HJTM','唇 MVR','純 VFPU','磁 MRTVI',
      '辭 BBYTJ','慈 TVIP','此 YMP','次 IMNO','刺 DBLN','聰 SJHWP',
      '從 HOOOO','叢 TCTE','促 ORYO','催 OUOG','脆 BNMU','存 KLND',
      '寸 DI','措 QTA','錯 CTA','達 YGTQ','呆 RD','帶 KPBLB',
      '待 HOGDI','單 RRWJ','擔 QNCR','膽 BNCR','但 OAM','當 FBRW',
      '擋 QFBW','導 YUDI','島 HAYU','倒 OMGN','道 YTHU','盜 EOBT',
      '稻 HDBHX','得 HOAMI','德 HOJWP','登 NOMRT','瞪 BUNOT','底 IHPM',
      '抵 QHPM','滴 EYCB','敵 YBOK','笛 HLW','帝 YBLB','遞 YHYU YHYN',
      '第 HNLH','典 TBC','墊 GIG','殿 SCHNE','店 IYR','釣 CPI',
      '調 YRBGR','疊 WWWM','丁 MN','頂 MNMBC','訂 YRMN','定 JMYO',
      '丟 HGI MGI','懂 PTHG','動 HGKS','洞 EBMR','都 JANL','獨 KHWLI',
      '督 YEBU','毒 QMWYI','杜 DG','渡 EITE','端 YTUMB','段 HJHNE',
      '斷 VIHML','堆 GOG','隊 NLTPO NLCMO','對 TGDI','頓 PUMBC','奪 KOGI',
      '躲 HHHND','朵 HND','鵝 HIHAF','額 JRMBC','惡 MMP','而 MBLL',
      '兒 HXHU','發 NONHE','伐 OI','罰 WLYRN','法 EGI','繁 OKVIF',
      '煩 FMBC','反 HE','範 HJJU','泛 EHIO','販 BCHE','防 NLYHS',
      '妨 VYHS','訪 YRYHS','非 LMYYY','費 LNBUC','廢 INOE','紛 VFCSH',
      '份 OCSH','奮 KOGW','憤 PJTC','豐 UJMRT','封 GGDI','瘋 KHNI',
      '逢 YHEJ','佛 OLLN','否 MFR','膚 YPWB','服 BSLE','浮 EBND',
      '符 HODI','幅 LBMRW','福 IFMRW','撫 QOTF','輔 JJIJB','府 IODI',
      '負 NBUC','婦 VSMB','附 NLODI','復 HOOAE','副 MWLN','富 JMRW',
      '覆 MWHOE','複 LOAE','該 YRYVO','改 SUOK','概 DAIU','蓋 TGIT',
      '甘 TM','趕 GOAMJ','感 IRP','敢 MJOK','剛 BULN','糕 FDTGF',
      '稿 HDYRB','告 HGR','割 JRLN','歌 MRNO','閣 ANHER','格 DHER',
      '隔 NLMRB','個 OWJR','各 HER','給 VFOMR','跟 RMAV','更 MLWK',
      '耕 QDTT','功 MKS','攻 MOK','供 OTC','宮 JRHR','恭 TCP',
      '勾 PI','夠 NNPR','估 OJR','股 BHNE','鼓 GTJE','固 WJR',
      '顧 HGMBC','故 JROK','雇 HSOG','掛 QGGY','觀 TGBUU','官 JRLR',
      '冠 BMUI','館 OIJRR','管 HJRR','慣 PWJC','廣 ITMC ITLC','規 QOBUU',
      '歸 HMSMB','鬼 HI','國 WIRM','哈 ROMR','孩 NDYVO','害 JQMR',
      '含 OINR','寒 JTCY','漢 ETLO','汗 EMJ','航 HYYHN','豪 YRBO',
      '號 RSYPU RSYPN','合 OMR','何 OMNR','和 HDR','很 HOAV','狠 KHAV',
      '恨 PAV','橫 DTMC','洪 ETC','候 OLNK','乎 HFD','呼 RHFD',
      '忽 PHP','狐 KHHVO','胡 JRB','護 YRTOE','戶 HS','互 MVNM',
      '華 TMTJ','化 OP','劃 LMLN','歡 TGNO','環 MGWLV','喚 RNBK',
      '慌 PTYU PTYV','揮 QBJJ','恢 PKF','輝 FUBJJ','回 WR','毀 HGHNE',
      '悔 POWY','會 OMWA','繪 VFOMA','活 EHJR','伙 OF','或 IRM',
      '貨 OPBUC','獲 KHTOE','積 HDQMC','激 EHSK','及 NHE','極 DMEM',
      '級 VFNHE','急 NSP NMP','疾 KOK','集 OGD','幾 VIHI','擠 QYX',
      '既 AIMVU AIMLU','季 HDND','計 YRJ','際 NLBOF','繼 VFVVI','價 OMWC',
      '架 KRD','駕 KRSQF','嫁 VJMO','間 ANA','簡 HANA','建 NKLQ',
      '健 ONKQ','劍 OOLN','漸 EJJL','踐 RMII','獎 VIIK','將 VMBDI',
      '江 EM','交 YCK','郊 YKNL','嬌 VHKB','焦 OGF','角 NBG',
      '覺 HBBUU','較 JJYCK','階 NLPPA','皆 PPHA','接 QYTV','揭 QAPV',
      '節 HAIL','結 VFGR','解 NBSHQ','界 WOLL WCLL','戒 IT','屆 SUG',
      '介 OLL','斤 HML','筋 HBKS','津 ELQ','進 YOG','盡 LMFBT',
      '禁 DDMMF','京 YRF','經 VFMVM','精 FDQMB','景 AYRF','警 TKYMR',
      '淨 EBSD','靜 QBBSD','竟 YTAHU','境 GYTU','敬 TROK','究 JCKN',
      '糾 VFVL','久 NO','救 IEOK','就 YFIKU','居 SJR','局 SSR',
      '舉 HCQ','具 BMMC','據 QYPO','距 RMSS','懼 PBUG','卷 FQSU',
      '捲 QFQU','決 EDK','絕 VFSHU','軍 BJWJ','均 GPIM','君 SKR',
      '卡 YMY','刊 MJLN','堪 GTMV','看 HQBU','康 ILE','抗 QYHN',
      '考 JKYS JKMVS','可 MNR','克 JRHU','客 JHER','課 YRWD','肯 YMB',
      '坑 GYHN','恐 MNP MKP','庫 IJWJ','塊 GHI','寬 JTBI','款 GFNO',
      '況 ERHU','狂 KHMG','擴 QITC','啦 RQYT','賴 DLSHC DLNBC','欄 DANW',
      '蘭 TANW','懶 PDLC','爛 FANW','浪 EIAV','朗 IIB','勞 FFBKS',
      '老 JKP','樂 VID','類 FKMBC','累 WVIF','離 YBOG','理 MGWG',
      '禮 IFTWT','裡 LWG','里 WG','歷 MDYLM','立 YT','利 HDLN',
      '例 OMNN','勵 MBKS','連 YJWJ','憐 PFDQ','臉 BOMO','練 VFDWF',
      '聯 SJVIT','戀 VFP','量 AMWG','兩 MLBO','輛 JJMLB','料 FDYJ',
      '鄰 FQNL','臨 SLORR','靈 MBRRM','零 MBOII','領 OIMBC','令 OINI',
      '另 RKS','留 HHW','流 EYIU','龍 YBYSP','籠 HYBP','樓 DLWV DLAV',
      '漏 ESMB','錄 CVNE','陸 NLGCG','亂 BBU','輪 JJOMB','論 YROMB',
      '羅 WLVFG','麻 IJCC IDD','碼 MRSQF','嗎 RSQF','邁 YTWB','忙 PYV',
      '盲 YVBU','貿 HHBUC','貌 BHHAU','沒 ENE EHSE','每 OWYI','悶 ANP',
      '們 OAN','夢 TWLN','迷 YFD','免 NAHU','勉 NUKS','描 QTW',
      '苗 TW','妙 VFH','廟 IJJB','滅 EIHF','民 RVP','敏 OYOK OJOK',
      '鳴 RHAF','命 OMRL','模 DTAK','摸 QTAK','默 WFIK','謀 YRTMD',
      '某 TMD','哪 RSQL','那 SQNL','難 TOOG','惱 PVVW','腦 BVVW',
      '能 IBPP','念 OINP','您 OFP','農 TWMMV','濃 ETWV','弄 MGT',
      '奴 VE','怒 VEP','努 VEKS','哦 RHQI','歐 SRNO','偶 OWLB',
      '排 QLMY','派 EHHV','攀 DDKQ','判 FQLN','炮 FPRU','泡 EPRU',
      '陪 NLYTR','培 GYTR','配 MWSU','朋 BB','碰 MRTTC','批 QPP',
      '疲 KDHE','偏 OHSB','騙 SFHSB','漂 EMWF','票 MWMMF','品 RRR',
      '貧 CSHC','評 YRMFJ','破 MRDHE','迫 YHA','婆 EEV','普 TCA',
      '期 TCB','欺 TCNO','奇 KMNR','其 TMMC','棋 DTMC','旗 YSOTC',
      '遷 YMWU','錢 CII','牆 VMGOW','強 NILI','搶 QOIR','敲 YBYE',
      '切 PSH','親 YDBUU','侵 OSME','晴 AQMB','請 YRQMB','慶 IXE',
      '球 MGIJE','區 SRRR','驅 SFSRR','取 SJE','趣 GOSJE','圈 WFQU',
      '權 DTRG','全 OMG','群 SRTQ','然 BKF','燃 FBKF','讓 YRYRV',
      '擾 QMBE','認 YRSIP YRSHP','任 OHG','仍 ONHS','榮 FFBD','融 MBLMI',
      '容 JCOR','柔 NHD','如 VR','若 TKR','弱 NMNIM NHNHH','散 TBOK',
      '色 NAU','殺 KCHNE','傷 OOAH','商 YCBR','賞 FBRBC','尚 FBR',
      '燒 FGGU','紹 VFSHR','社 IFG','射 HHDI','設 YRHNE','涉 EYLH',
      '伸 OLWL','身 HXH','審 JHDW','升 HT','聲 GESJ','勝 BFQS',
      '繩 VFRXU','失 HQO','詩 YRGDI','施 YSOPD','使 OJLK','始 VIR',
      '世 PT','市 YLB','視 IFBUU','試 YRIPM','勢 GIKS','室 JMIG',
      '適 YYCB','首 THBU','守 JDI','受 BBE','授 QBBE','售 OGR',
      '蔬 TNMU','舒 ORNIN','輸 JJOMN','熟 YIF','暑 AJKA','署 WLJKA',
      '屬 SYYI','數 LVOK','雙 OGE','誰 YROG','順 LLLC','司 SMR',
      '絲 VFVIF','私 HDI','思 WP','死 MNP','似 OVIO','宋 JD',
      '訴 YRHMY','算 HBUT','雖 RIOG','隨 NLYKB','歲 YMIHH','孫 NDHVF',
      '損 QRBC','縮 VFJOA','所 HSHML','它 JP','她 VPD','台 IR',
      '太 KI','談 YRFF','彈 NRRJ','堂 FBRG','討 YRDI','套 KSMI',
      '特 HQGDI','提 QAMO','題 AOMBC','體 BBTWT','填 GJBC','條 OLOD OLHD',
      '通 YNIB','童 YTWG','統 VFYIU','投 QHNE','透 YHDS','突 JCIK',
      '圖 WRYW WRJW','團 WJII','退 YAV','萬 TWLB','網 VFBTV','往 HOYG',
      '忘 YVP','危 NMSU','威 IHMV','微 HOUUK HOUNK','為 IKNF','圍 WDMQ',
      '唯 ROG','維 VFOG','位 OYT','未 JD','味 RJD','謂 YRWB',
      '溫 EWOT','握 QSMG','舞 OTNIQ','物 HQPHH','誤 YRRVK','吸 RNHE',
      '希 KKLB','息 HUP','細 VFW','系 HVIF','先 HGHU','鮮 NFTQ',
      '現 MGBUU','限 NLAV','憲 JQMP','相 DBU','向 HBR','像 ONAO',
      '消 EFB','銷 CFB','些 YPMM','謝 YRHHI','興 HXBC','形 MTHHH MJMJH',
      '性 PHQM','兄 RHU','修 OLOH OLHH','休 OD','需 MBMBL','許 YROJ',
      '續 VFGWC','宣 JMAM','選 YRUC','尋 SMMRI','訊 YRNJ','壓 MKG',
      '呀 RMVH','演 EJMC','驗 SFOMO','養 TOIAV TCIAV','要 MWV','也 PD',
      '依 OYHV','移 HDNIN','已 SU','以 VIO','義 TGHQI','議 YRTGI',
      '藝 TGII','易 APHH','意 YTAP','因 WK','音 YTA','引 NL',
      '印 HPSL','英 TLBK','影 AFHHH','應 IGP','於 YSOY','與 HXYC',
      '遇 YWLB','預 NNMBC','元 MMU','員 RBUC','園 WGRV','院 NLJMU',
      '原 MHAF','願 MFMBC','約 VFPI','越 GOIV','運 YBJJ','雜 YDOG',
      '再 MGB','造 YHGR','責 QMBUC','則 BCLN','怎 HSP','增 GCWA',
      '張 NSMV','照 ARF','這 YYMR','陣 NLJWJ','整 DKMYM','政 MMOK',
      '證 YRNOT','支 JE','織 VFYIA','職 SJYIA','止 YLM','至 MIG',
      '治 EIR','質 HLBUC','種 HDHJG','周 BGR','洲 EILL EHLL','主 YG',
      '注 EYG','專 JIDI','轉 JJJII','裝 VGYHV','準 EGJ','總 VFHWP',
      '組 VFBM','最 ASJE','座 IOOG','付 ODI','俬 OHDI','偈 OAPV',
      '傢 OJMO','傾 OPMC','優 OMBE','共 TC','冒 ABU','券 FQSH',
      '務 NHOKS','勤 TMKS','史 LK','吓 RMY','咭 RGR','咳 RYVO',
      '喉 RONK','喜 GRTR','嗽 RDLO','器 RRIKR','嚨 RYBP','圾 GNHE',
      '址 GYLM','垃 GYT','塞 JTCG','婚 VHPA','媒 VTMD','宵 JFB',
      '尾 SHQU','屏 STT','履 SHOE','帳 LBSMV','幕 TAKB','廁 IBCN',
      '延 NKHYM','式 IPM','惠 JIP','截 JIOG','扇 HSSMM','扣 QR',
      '折 QHML','拜 HQMQJ','掂 QIYR','探 QBCD','搜 QHXE','搞 QYRB',
      '撻 QYGQ','擦 QJBF','智 ORA','板 DHE','枱 DIR','檔 DFBW',
      '檢 DOMO','檸 DJPN','櫃 DSLC','浴 ECOR','減 EIHR','潔 EQHF',
      '瀏 EHCN','煲 ODF','燥 FRRD','爐 FYPT','疫 KHNE','症 KMYM',
      '療 KKCF','眠 BURVP','確 MROBG','科 HDYJ','稅 HDCRU','稚 HDOG',
      '簾 HITC','籤 HOIM','絡 VFHER','績 VFQMC','罩 WLYAJ','習 SMHA',
      '者 JKA','聚 SEOOO','育 YIB','腩 BJBJ','菠 TEDE','蘿 TWLG',
      '術 HOICN','覽 SWBUU','診 YROHH','資 IOBUC','購 BCTTB','載 JIJWJ',
      '辛 YTJ','遊 YYSD','鉛 CCR','鍵 CNKQ','闆 ANRRR','隧 NLYTO',
      '頻 YHMBC','颱 HNIR','餃 OIYCK','餉 OIHBR','鴛 NUHAF','鴦 LKHAF',
      '鼠 HXVYV',
    ];

    const BASE_DICT = (() => {
      const seen = new Set();
      const list = [];
      for (const entry of RAW_HK_1000) {
        const parts = entry.trim().split(/\s+/);
        if (parts.length < 2) continue;
        const c = parts[0];
        const k = parts[1].toUpperCase();
if (!c || c.length !== 1 || seen.has(c) || !/^[A-Z]{1,5}$/.test(k)) continue;
        seen.add(c);
        let l = 'medium';
        if (c === '詢' || k.length <= 2) l = 'easy';
        else if (k.length === 5) l = 'hard';
        // 備選拆碼：parts[2] 可填逗號分隔嘅合法異構碼，例如 "AB,CD"
        const altCodes = parts[2] ? parts[2].split(',').map(s => s.trim().toUpperCase()).filter(s => /^[A-Z]{1,5}$/.test(s)) : [];
        list.push({ c, k, l, altCodes });
      }
      return list;
    })();

const PHRASE_CATEGORIES = {
      "交通出行": [
            "巴士",
            "地鐵",
            "小巴",
            "的士",
            "電車",
            "渡輪",
            "機場",
            "車站",
            "月台",
            "出口",
            "入口",
            "轉車",
            "落車",
            "上車",
            "塞車",
            "交通",
            "燈位",
            "行人",
            "馬路",
            "天橋",
            "隧道",
            "巴士站",
            "地鐵站",
            "小巴站",
            "的士站",
            "停車場",
            "八達通",
            "頭班車",
            "尾班車",
            "安全帶",
            "渡輪碼頭",
            "機場快線",
            "轉乘優惠",
            "公共交通",
            "交通意外",
            "過海隧道",
            "班次延誤",
            "乘客安全",
            "車費優惠",
            "過海巴士"
      ],
      "飲食": [
            "早餐",
            "午餐",
            "晚餐",
            "宵夜",
            "奶茶",
            "咖啡",
            "檸茶",
            "鴛鴦",
            "蛋撻",
            "腸粉",
            "燒賣",
            "蝦餃",
            "飲茶",
            "點心",
            "外賣",
            "堂食",
            "埋單",
            "找續",
            "套餐",
            "凍飲",
            "熱飲",
            "少甜",
            "走冰",
            "加底",
            "酒樓",
            "街市",
            "茶餐廳",
            "菠蘿包",
            "叉燒飯",
            "雲吞麵",
            "牛腩麵",
            "魚蛋粉",
            "車仔麵",
            "煲仔飯",
            "打邊爐",
            "大排檔",
            "快餐店",
            "外賣自取",
            "凍檸茶",
            "熱奶茶"
      ],
      "購物": [
            "購物",
            "商場",
            "藥房",
            "書店",
            "鞋店",
            "折扣",
            "減價",
            "特價",
            "會員",
            "價錢",
            "標籤",
            "現金",
            "收據",
            "發票",
            "退貨",
            "換貨",
            "限量",
            "新貨",
            "平貨",
            "抵買",
            "格價",
            "排隊",
            "付款",
            "送貨",
            "自取",
            "網購",
            "百貨公司",
            "超級市場",
            "文具店",
            "服裝店",
            "眼鏡店",
            "電器店",
            "傢俬店",
            "優惠券",
            "收銀台",
            "信用卡",
            "試身室",
            "購物袋",
            "唔抵買",
            "限時優惠"
      ],
      "學校": [
            "學校",
            "老師",
            "學生",
            "校長",
            "課室",
            "功課",
            "考試",
            "測驗",
            "默書",
            "讀書",
            "溫習",
            "補習",
            "小學",
            "中學",
            "大學",
            "校服",
            "書包",
            "鉛筆",
            "擦膠",
            "間尺",
            "筆記",
            "課本",
            "中文",
            "英文",
            "數學",
            "歷史",
            "地理",
            "科學",
            "美術",
            "體育",
            "放學",
            "上學",
            "遲到",
            "請假",
            "校巴",
            "幼稚園",
            "圖書館",
            "原子筆",
            "家長會",
            "成績表"
      ],
      "工作": [
            "返工",
            "放工",
            "加班",
            "開會",
            "會議",
            "同事",
            "上司",
            "老闆",
            "客戶",
            "公司",
            "文件",
            "報告",
            "電郵",
            "影印",
            "打印",
            "傳真",
            "年假",
            "病假",
            "人工",
            "花紅",
            "合約",
            "面試",
            "履歷",
            "辭職",
            "升職",
            "培訓",
            "出差",
            "外勤",
            "跟進",
            "安排",
            "通知",
            "確認",
            "回覆",
            "處理",
            "完成",
            "辦公室",
            "工作量",
            "截止日期",
            "工作報告",
            "會議記錄"
      ],
      "政府服務": [
            "政府",
            "護照",
            "申請",
            "表格",
            "填表",
            "輪候",
            "預約",
            "公園",
            "公廁",
            "回收",
            "環保",
            "稅務",
            "差餉",
            "水費",
            "電費",
            "居屋",
            "資助",
            "津貼",
            "身份證",
            "辦事處",
            "入境處",
            "消防處",
            "警務處",
            "郵政局",
            "體育館",
            "游泳池",
            "煤氣費",
            "長者咭",
            "醫療券",
            "社區中心",
            "出生證明",
            "結婚證書",
            "地址證明",
            "民政事務",
            "康樂設施",
            "垃圾分類",
            "公共房屋",
            "公共服務",
            "公共設施",
            "社區服務"
      ],
      "醫療健康": [
            "醫院",
            "診所",
            "醫生",
            "護士",
            "病人",
            "藥物",
            "覆診",
            "掛號",
            "手術",
            "檢查",
            "驗血",
            "血壓",
            "血糖",
            "發燒",
            "感冒",
            "咳嗽",
            "頭痛",
            "肚痛",
            "牙痛",
            "眼科",
            "牙醫",
            "中醫",
            "西醫",
            "疫苗",
            "口罩",
            "洗手",
            "消毒",
            "運動",
            "瞓覺",
            "失眠",
            "治療",
            "急症室",
            "喉嚨痛",
            "健康飲食",
            "精神健康",
            "身體檢查",
            "物理治療",
            "健康中心",
            "公立醫院",
            "私家診所"
      ],
      "天氣家居": [
            "天氣",
            "晴天",
            "陰天",
            "雨天",
            "暴雨",
            "雷暴",
            "颱風",
            "潮濕",
            "乾燥",
            "炎熱",
            "寒冷",
            "氣溫",
            "濕度",
            "警告",
            "黃雨",
            "紅雨",
            "黑雨",
            "屋企",
            "客廳",
            "睡房",
            "廚房",
            "廁所",
            "浴室",
            "冷氣",
            "風扇",
            "雪櫃",
            "電視",
            "梳化",
            "餐枱",
            "衣櫃",
            "窗簾",
            "天花",
            "漏水",
            "停電",
            "停水",
            "維修",
            "清潔",
            "季候風",
            "天文台",
            "洗衣機"
      ],
      "科技通訊": [
            "手機",
            "電腦",
            "平板",
            "網絡",
            "寬頻",
            "密碼",
            "帳戶",
            "訊息",
            "短訊",
            "相片",
            "影片",
            "音樂",
            "遊戲",
            "程式",
            "軟件",
            "更新",
            "下載",
            "上傳",
            "檔案",
            "資料",
            "備份",
            "充電",
            "電池",
            "耳機",
            "鍵盤",
            "滑鼠",
            "屏幕",
            "網站",
            "搜尋",
            "直播",
            "轉數快",
            "無線網絡",
            "充電器",
            "打印機",
            "掃描器",
            "瀏覽器",
            "社交媒體",
            "電子支付",
            "人工智能",
            "流動數據"
      ],
      "日常社交": [
            "你好",
            "早晨",
            "午安",
            "晚安",
            "唔該",
            "多謝",
            "對唔住",
            "冇問題",
            "搞掂",
            "等一等",
            "出街",
            "食飯",
            "行街",
            "睇戲",
            "聽歌",
            "打波",
            "聚會",
            "加油",
            "努力",
            "講笑",
            "拜拜",
            "唔好意思",
            "得唔得",
            "可唔可以",
            "慢慢嚟",
            "唔使急",
            "返屋企",
            "做運動",
            "探朋友",
            "小心啲",
            "唔好擔心",
            "休息吓",
            "傾吓偈",
            "唔緊要",
            "冇所謂",
            "辛苦晒",
            "生日快樂",
            "新年快樂",
            "恭喜發財",
            "身體健康"
      ]
};
    const PHRASE_DICT = (() => {
      const codeMap = new Map(BASE_DICT.map(it => [it.c, it.k]));
      const list = [];
      Object.entries(PHRASE_CATEGORIES).forEach(([cat, phrases]) => {
        phrases.forEach(phrase => {
          const chars = [...phrase];
          const codes = chars.map(ch => codeMap.get(ch));
          if (codes.some(k => !k)) return;
          list.push({ c: phrase, k: codes.join(' '), l: 'phrase', type: 'phrase', cat, chars, codes, altCodes: [] });
        });
      });
      return list;
    })();

        // =========================================================================
    // 3. 狀態與 localStorage 管理
    // =========================================================================
    const STORAGE_KEY = 'wuse_cangjie_hk_v10';
    const todayStr = (offsetDays = 0) => {
      const d = new Date(Date.now() + offsetDays * 86400000);
      return new Intl.DateTimeFormat('en-CA', { timeZone: 'Asia/Hong_Kong', year: 'numeric', month: '2-digit', day: '2-digit' }).format(d);
    };

    let state = {
      dark: false,
      autoNext: true,
      autoCheck: false,
      level: 'easy',
      mode: 'practice',      // practice | timed | quiz
      sucheng: false,        // 速成模式（取首尾兩碼）
      colorOn: true,         // 五色部件著色開關
showKeyboard: true,    // 虛擬鍵盤顯示開關
      sound: true,            // 答對／答錯音效開關
      practiceType: 'char',  // char | phrase
      inputMode: 'code',     // code（練碼）| ime（Windows 倉頡實打）
      phraseCat: 'all',
      lastChar: '倉',
      recordVersion: 2,
      migratedLegacy: false,
      updatedAt: 0,
      lastLevelIdx: {},
      wrongHistory: {},
      stats: {
        date: todayStr(),
        todayCount: 0,
        totalAttempts: 0,
        totalCorrect: 0,
        streak: 0,
        bestStreak: 0,
        totalTimeMs: 0,
        peekCount: 0
      },
      daily: {},              // {'YYYY-MM-DD': {count, correct}} 供 7 日曲線
      wrongMap: {},
      favSet: [],
      customDict: []
    };

    function normalizeState() {
      if (!state.stats || typeof state.stats !== 'object') state.stats = {};
      state.stats = { date: todayStr(), todayCount: 0, totalAttempts: 0, totalCorrect: 0, streak: 0, bestStreak: 0, totalTimeMs: 0, peekCount: 0, ...state.stats };
      if (state.stats.date !== todayStr()) {
        state.stats.date = todayStr();
        state.stats.todayCount = 0;
      }
      if (!['char', 'phrase'].includes(state.practiceType)) state.practiceType = 'char';
      if (!['code', 'ime'].includes(state.inputMode)) state.inputMode = 'code';
      if (state.phraseCat !== 'all' && !PHRASE_CATEGORIES[state.phraseCat]) state.phraseCat = 'all';
      if (!['easy', 'medium', 'hard', 'all', 'wrong'].includes(state.level)) state.level = 'easy';
      if (!['practice', 'timed', 'quiz'].includes(state.mode)) state.mode = 'practice';
      if (!state.wrongMap || typeof state.wrongMap !== 'object') state.wrongMap = {};
      if (!state.wrongHistory || typeof state.wrongHistory !== 'object') state.wrongHistory = {};
      if (!state.daily || typeof state.daily !== 'object') state.daily = {};
      if (!Array.isArray(state.favSet)) state.favSet = [];
      state.favSet = [...new Set(state.favSet.filter(x => typeof x === 'string'))];
      if (!Array.isArray(state.customDict)) state.customDict = [];
      state.customDict = state.customDict
        .filter(it => it && typeof it.c === 'string' && [...it.c].length === 1 && typeof it.k === 'string' && /^[A-Z]{1,5}$/.test(it.k.toUpperCase()))
        .map(it => ({ c: it.c, k: it.k.toUpperCase(), l: ['easy', 'medium', 'hard'].includes(it.l) ? it.l : 'medium', note: typeof it.note === 'string' ? it.note.slice(0, 80) : '' }));
      state.recordVersion = 2;
    }

    // 將舊版本／備份記錄合併入現有記錄：錯字取較大次數，唔會因轉版本而遺失
    function mergeRecordIntoState(source) {
      if (!source || typeof source !== 'object') return false;
      const incoming = source.state && typeof source.state === 'object' ? source.state : source;
      let changed = false;
      if (incoming.wrongMap && typeof incoming.wrongMap === 'object') {
        Object.entries(incoming.wrongMap).forEach(([ch, n]) => {
          const count = Number(n) || 0;
          if (count > (state.wrongMap[ch] || 0)) { state.wrongMap[ch] = count; changed = true; }
        });
      }
      if (incoming.wrongHistory && typeof incoming.wrongHistory === 'object') {
        Object.entries(incoming.wrongHistory).forEach(([ch, list]) => {
          if (!Array.isArray(list)) return;
          const merged = [...new Set([...(state.wrongHistory[ch] || []), ...list.filter(x => typeof x === 'string')])].slice(0, 3);
          if (JSON.stringify(merged) !== JSON.stringify(state.wrongHistory[ch] || [])) { state.wrongHistory[ch] = merged; changed = true; }
        });
      }
      if (Array.isArray(incoming.favSet)) {
        incoming.favSet.forEach(ch => {
          if (typeof ch === 'string' && !state.favSet.includes(ch)) { state.favSet.push(ch); changed = true; }
        });
      }
      if (Array.isArray(incoming.customDict)) {
        incoming.customDict.forEach(it => {
          if (it && typeof it.c === 'string' && !state.customDict.some(x => x.c === it.c)) { state.customDict.push(it); changed = true; }
        });
      }
      if (incoming.daily && typeof incoming.daily === 'object') {
        Object.entries(incoming.daily).forEach(([date, rec]) => {
          if (!rec || typeof rec !== 'object') return;
          const cur = state.daily[date] || { count: 0, correct: 0 };
          const next = { count: Math.max(cur.count || 0, Number(rec.count) || 0), correct: Math.max(cur.correct || 0, Number(rec.correct) || 0) };
          if (next.count !== cur.count || next.correct !== cur.correct) { state.daily[date] = next; changed = true; }
        });
      }
      if (incoming.stats && typeof incoming.stats === 'object') {
        ['totalAttempts', 'totalCorrect', 'bestStreak', 'totalTimeMs', 'peekCount'].forEach(k => {
          const v = Number(incoming.stats[k]) || 0;
          if (v > (Number(state.stats[k]) || 0)) { state.stats[k] = v; changed = true; }
        });
        if (incoming.stats.date === todayStr() && (Number(incoming.stats.todayCount) || 0) > (Number(state.stats.todayCount) || 0)) {
          state.stats.todayCount = Number(incoming.stats.todayCount) || 0;
          changed = true;
        }
      }
      normalizeState();
      return changed;
    }

    function loadState() {
      let hadMainRecord = false;
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          hadMainRecord = true;
          const parsed = JSON.parse(raw);
          state = { ...state, ...parsed };
          state.stats = { ...state.stats, ...(parsed.stats || {}) };
        }
        normalizeState();
        // 首次升級：自動尋找舊版本留低嘅記錄並匯入（之後唔再重複合併，避免已刪除錯字復活）
        if (!state.migratedLegacy) {
          const legacyKeys = [];
          try {
            for (let i = 0; i < localStorage.length; i++) {
              const key = localStorage.key(i);
              if (key && key !== STORAGE_KEY && /cangjie|wuse|倉頡/i.test(key)) legacyKeys.push(key);
            }
          } catch (e) { /* localStorage 列舉唔可用時跳過 */ }
          legacyKeys.forEach(key => {
            try {
              const parsed = JSON.parse(localStorage.getItem(key));
              if (parsed) mergeRecordIntoState(parsed);
            } catch (e) { /* 忽略壞記錄 */ }
          });
          state.migratedLegacy = true;
          if (hadMainRecord || legacyKeys.length) saveState();
        }
      } catch (err) {
        console.warn('讀取本機設定失敗：', err);
        normalizeState();
      }
    }

    // IndexedDB 第二重本機備份：localStorage 被清走時仍可自動還原
    let idbPromise = null;
    function idbOpen() {
      if (typeof indexedDB === 'undefined') return Promise.resolve(null);
      if (!idbPromise) {
        idbPromise = new Promise(resolve => {
          try {
            const req = indexedDB.open('wuse_cangjie_hk_records', 1);
            req.onupgradeneeded = () => { req.result.createObjectStore('records'); };
            req.onsuccess = () => resolve(req.result);
            req.onerror = () => resolve(null);
          } catch (e) { resolve(null); }
        });
      }
      return idbPromise;
    }

    async function idbSaveRecord(snapshot) {
      try {
        const db = await idbOpen();
        if (!db) return;
        db.transaction('records', 'readwrite').objectStore('records').put(snapshot, 'main');
      } catch (e) { /* IndexedDB 唔可用時仍有 localStorage */ }
    }

    async function restoreIndexedDbRecord() {
      try {
        const db = await Promise.race([idbOpen(), new Promise(r => setTimeout(() => r(null), 800))]);
        if (!db) return;
        const record = await new Promise(resolve => {
          try {
            const req = db.transaction('records', 'readonly').objectStore('records').get('main');
            req.onsuccess = () => resolve(req.result || null);
            req.onerror = () => resolve(null);
          } catch (e) { resolve(null); }
        });
        if (!record) { saveState(); return; }
        const incoming = record.state && typeof record.state === 'object' ? record.state : record;
        // 只匯入較新嘅 IndexedDB 記錄，避免舊備份令已刪除／已學識嘅錯字復活
        if ((Number(incoming.updatedAt) || 0) > (Number(state.updatedAt) || 0)) {
          const settings = { ...incoming };
          delete settings.wrongMap; delete settings.wrongHistory; delete settings.favSet;
          delete settings.customDict; delete settings.daily; delete settings.stats;
          state = { ...state, ...settings };
          mergeRecordIntoState(incoming);
          state.migratedLegacy = true;
          normalizeState();
        }
        saveState();
      } catch (e) { /* 還原失敗唔影響練習 */ }
    }

    let storageWarnShown = false;
    function saveState() {
      state.updatedAt = Date.now();
      state.recordVersion = 2;
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        storageWarnShown = false;
      } catch (err) {
        console.warn('儲存本機設定失敗：', err);
        if (!storageWarnShown) {
          storageWarnShown = true;
          showToast('儲存空間已滿，建議匯出備份並清理舊錯題紀錄', 'err');
        }
      }
      idbSaveRecord(JSON.parse(JSON.stringify(state)));
      const status = document.getElementById('record-status');
      if (status) {
        const time = new Intl.DateTimeFormat('zh-HK', { hour: '2-digit', minute: '2-digit', hour12: false }).format(new Date(state.updatedAt));
        status.textContent = `本機記錄：錯字 ${Object.keys(state.wrongMap).length} 個・收藏 ${state.favSet.length} 個・${time} 已自動儲存，轉版本會自動匯入`;
      }
    }

    function escapeHtml(v) {
      return String(v == null ? '' : v).replace(/[&<>"']/g, ch => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[ch]));
    }

    function showToast(msg, type = 'info') {
      let toast = document.getElementById('toast');
      if (!toast) {
        toast = document.createElement('div');
        toast.id = 'toast';
        document.body.appendChild(toast);
      }
      toast.textContent = msg;
      toast.className = `fixed left-1/2 -translate-x-1/2 bottom-24 z-[60] px-4 py-2.5 rounded-2xl text-xs font-semibold shadow-lg max-w-[86%] text-center transition-all duration-200 ${
        type === 'err'
          ? 'bg-rose-600 text-white'
          : type === 'ok'
          ? 'bg-emerald-600 text-white'
: 'bg-slate-800 text-white dark:bg-slate-100 dark:text-slate-900'
}`;
      toast.style.opacity = '1';
      clearTimeout(showToast._t);
      showToast._t = setTimeout(() => { toast.style.opacity = '0'; }, 2600);
    }

    // ---- 音效（WebAudio，無需外部音檔）----
    let audioCtx = null;
    function ensureAudioCtx() {
      if (!audioCtx) {
        const Ctx = window.AudioContext || window.webkitAudioContext;
        if (Ctx) audioCtx = new Ctx();
      }
      // iOS Safari：AudioContext 預設為 suspended，必須喚醒
      if (audioCtx && audioCtx.state === 'suspended') {
        audioCtx.resume().catch(() => {});
      }
      return audioCtx;
    }
    function playTone(freq, dur = 0.12, type = 'sine', gain = 0.08) {
      if (!state.sound) return;
      try {
        const ctx = ensureAudioCtx();
        if (!ctx) return;
        const osc = ctx.createOscillator();
        const g = ctx.createGain();
        osc.type = type;
        osc.frequency.value = freq;
        g.gain.setValueAtTime(gain, ctx.currentTime);
        g.gain.exponentialRampToValueAtTime(0.0001, ctx.currentTime + dur);
osc.connect(g); g.connect(ctx.destination);
        osc.start(); osc.stop(ctx.currentTime + dur);
      } catch (e) { /* 裝置不支援音訊時靜默 */ }
    }
    const playOk = () => { playTone(660, 0.1, 'sine'); setTimeout(() => playTone(880, 0.12, 'sine'), 90); };
const playErr = () => playTone(180, 0.18, 'sawtooth', 0.06);

    // iOS：首次觸控／按鍵時喚醒 AudioContext（須在使用者手勢內觸發）
    function unlockAudioOnce() {
      ensureAudioCtx();
      window.removeEventListener('pointerdown', unlockAudioOnce);
      window.removeEventListener('touchstart', unlockAudioOnce);
      window.removeEventListener('keydown', unlockAudioOnce);
    }

    // ---- 每日紀錄（7 日曲線）----
    function recordDaily(answered, correct) {
      const d = todayStr();
      if (!state.daily) state.daily = {};
      if (!state.daily[d]) state.daily[d] = { count: 0, correct: 0 };
      state.daily[d].count += answered ? 1 : 0;
      state.daily[d].correct += correct ? 1 : 0;
      // 只保留最近 14 日，避免本機資料累積過大
      const keys = Object.keys(state.daily).sort();
while (keys.length > 14) delete state.daily[keys.shift()];
    }

    // ---- 速成碼：取首尾兩碼 ----
    function suchengCode(code) {
      if (!code) return '';
      if (code.length <= 2) return code;
      return code[0] + code[code.length - 1];
    }

    // 24 倉頡字母字根 + 輔助字形說明
    const RADICAL_AUX = {
      A: ['日', '曰、太陽'], B: ['月', '肉、月亮'], C: ['金', '鈔、金屬'], D: ['木', '樹、木部'],
      E: ['水', '氵、水部'], F: ['火', '灬、火部'], G: ['土', '土地、土部'], H: ['竹', '丿、竹部'],
      I: ['戈', '斜鉤、戈部'], J: ['十', '十字、交錯'], K: ['大', '乂、大頭'], L: ['中', '口、方塊'],
M: ['一', '橫畫、一'], N: ['弓', '乙、折鉤'], O: ['人', '入、人部'], P: ['心', '卜、心部'],
      Q: ['手', '扌、手部'], R: ['口', '囗、口部'], S: ['尸', '扁、屍部'], T: ['廿', '廾、草頭'],
      U: ['山', '臼、山部'], V: ['女', '母、女部'], W: ['田', '四、田部'], X: ['難', '隹、豕、難部'],
      Y: ['卜', '點、卜部'], Z: ['重', '車、魚、鹿、重部']
    };

    function openRadicalModal() {
      const body = document.getElementById('radical-modal-body');
      body.innerHTML = Object.keys(RADICAL_AUX).map((key, idx) => {
        const [rad, aux] = RADICAL_AUX[key];
const color = getRadicalColor(key, idx);
        const hex = state.dark ? color.darkHex : color.hex;
        return `<div class="flex items-center gap-3 p-3 rounded-2xl bg-slate-50 dark:bg-slate-800/60">
          <div class="w-11 h-11 rounded-xl flex items-center justify-center text-xl font-bold shrink-0" style="color:${hex};background-color:${hex}1a">${rad}</div>
          <div class="min-w-0">
            <div class="text-sm font-bold">${key} 鍵 <span class="text-xs font-normal text-slate-500 dark:text-slate-400">（${rad}）</span></div>
<div class="text-[11px] text-slate-500 dark:text-slate-400 truncate">輔助字形：${aux}</div>
          </div>
        </div>`;
      }).join('');
      document.getElementById('radical-modal').classList.remove('hidden');
    }

    function closeRadicalModal() {
      document.getElementById('radical-modal').classList.add('hidden');
    }

    // 匯出全部使用者資料（備份 JSON）
    function exportBackup() {
      const payload = {
        app: 'wuse_cangjie_hk',
        version: 2,
exportedAt: new Date().toISOString(),
        state
      };
      const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      const stamp = new Date().toISOString().slice(0, 10);
      a.href = url;
      a.download = `倉頡練習備份_${stamp}.json`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast('已匯出備份檔', 'ok');
}

    // 匯入備份並還原（含欄位校驗，避免壞檔覆蓋）
    function importBackup(ev) {
      const file = ev.target.files && ev.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const parsed = JSON.parse(reader.result);
          const incoming = parsed && parsed.state ? parsed.state : parsed;
          if (!incoming || typeof incoming !== 'object') throw new Error('bad format');
          const settingKeys = ['dark', 'autoNext', 'autoCheck', 'level', 'mode', 'sucheng', 'colorOn', 'showKeyboard', 'sound', 'practiceType', 'inputMode', 'phraseCat'];
          settingKeys.forEach(k => { if (k in incoming) state[k] = incoming[k]; });
          mergeRecordIntoState(incoming);
          state.migratedLegacy = true;
          normalizeState();
          if (!['char', 'phrase'].includes(state.practiceType)) state.practiceType = 'char';
          if (!['code', 'ime'].includes(state.inputMode)) state.inputMode = 'code';
          if (state.phraseCat !== 'all' && !PHRASE_CATEGORIES[state.phraseCat]) state.phraseCat = 'all';
          state.favSet = state.favSet.filter(x => typeof x === 'string');
          saveState();
          applyTheme();
          updateStatsUI();
          syncLevelButtons();
          syncPracticeUI();
          if (currentItem) renderQuestion();
          showToast('備份已匯入並與現有錯字記錄合併', 'ok');
        } catch (err) {
          console.warn(err);
          showToast('備份檔格式無效，無法還原', 'err');
        }
      };
      reader.readAsText(file);
      ev.target.value = '';
    }

    function getAllDict(includePhrases = false) {
      const map = new Map();
      BASE_DICT.forEach(item => map.set(item.c, item));
      state.customDict.forEach(item => map.set(item.c, item));
      const list = Array.from(map.values());
      return includePhrases ? list.concat(PHRASE_DICT) : list;
    }

    function renderFiveColorCode(code) {
      return String(code || '').toUpperCase().split(' ').filter(Boolean).map(word =>
        '<span class="inline-flex flex-wrap gap-1">' + word.split('').map((ch, idx) => {
          const color = getRadicalColor(ch, idx);
          const zh = CJ_MAP[ch] || '?';
          return `<span class="inline-flex items-center gap-0.5 px-2.5 py-1 rounded-xl border ${color.bg} ${color.text} ${color.border} text-sm font-bold">${zh} <span class="opacity-70 text-[11px] font-mono">${ch}</span></span>`;
        }).join('') + '</span>'
      ).join('<span class="inline-flex items-center px-1 text-slate-400 font-bold">＋</span>');
    }

    // =========================================================================
    // 4. 主題與統計顯示
    // =========================================================================
    function applyTheme() {
      const html = document.documentElement;
      if (state.dark) {
        html.classList.add('dark');
        document.getElementById('theme-icon').textContent = '☀️';
      } else {
        html.classList.remove('dark');
        document.getElementById('theme-icon').textContent = '🌙';
      }
    }
function updateStatsUI() {
      const s = state.stats;
      const acc = s.totalAttempts > 0 ? Math.round((s.totalCorrect / s.totalAttempts) * 100) : null;
      const accStr = acc !== null ? `${acc}%` : '--%';
      const cpm = s.totalTimeMs > 0 && s.totalCorrect > 0
        ? Math.min(180, Math.round(s.totalCorrect / (s.totalTimeMs / 60000)))
        : 0;

      document.getElementById('hdr-today').textContent = s.todayCount;
      document.getElementById('hdr-acc').textContent = accStr;
document.getElementById('hdr-streak').textContent = s.streak;

      document.getElementById('m-today').textContent = s.todayCount;
      document.getElementById('m-acc').textContent = accStr;
      document.getElementById('m-cpm').textContent = cpm;
      document.getElementById('m-streak').textContent = s.streak;

      document.getElementById('stat-today').textContent = s.todayCount;
      document.getElementById('stat-acc').textContent = accStr;
      document.getElementById('stat-cpm').textContent = cpm;
document.getElementById('stat-best-streak').textContent = s.bestStreak;
      document.getElementById('stat-peek').textContent = s.peekCount || 0;

      const wrongCount = Object.keys(state.wrongMap).length;
      document.getElementById('wrong-count-pill').textContent = wrongCount;
      document.getElementById('nb-wrong-count').textContent = wrongCount;
      document.getElementById('nb-fav-count').textContent = state.favSet.length;
      document.getElementById('nb-custom-count').textContent = state.customDict.length;
      const recordStatus = document.getElementById('record-status');
      if (recordStatus) recordStatus.textContent = `本機記錄：錯字 ${wrongCount} 個・收藏 ${state.favSet.length} 個・自動儲存及跨版本匯入已開啟`;
      renderChart7d();
    }

    // 近 7 日練習長條圖
    function renderChart7d() {
      const wrap = document.getElementById('chart-7d');
      if (!wrap) return;
      const days = [];
      for (let i = 6; i >= 0; i--) {
        const key = todayStr(-i);
        const rec = (state.daily && state.daily[key]) || { count: 0, correct: 0 };
        days.push({ key, label: key.slice(5).replace('-', '/'), count: rec.count, correct: rec.correct });
}
      const max = Math.max(1, ...days.map(x => x.count));
      wrap.innerHTML = days.map(x => {
        const h = Math.round((x.count / max) * 80) + 4;
        const acc = x.count > 0 ? Math.round((x.correct / x.count) * 100) : 0;
        return `<div class="flex-1 flex flex-col items-center gap-1 min-w-0">
          <span class="text-[10px] font-bold text-slate-500 dark:text-slate-400">${x.count}</span>
          <div class="chart-bar w-full max-w-[26px] rounded-t-md ${x.count > 0 ? 'bg-blue-500 dark:bg-blue-400' : 'bg-slate-200 dark:bg-slate-700'}" style="height:${h}px" title="${x.label}・準確率 ${acc}%"></div>
<span class="text-[10px] text-slate-400 truncate">${x.label}</span>
        </div>`;
      }).join('');
    }

    // =========================================================================
    // 5. 虛擬鍵盤生成
    // =========================================================================
    function flashVirtualKey(key) {
      const btn = document.querySelector(`#virtual-keyboard [data-key="${key}"]`);
      if (!btn) return;
      btn.classList.add('flash');
      clearTimeout(btn._flashT);
      btn._flashT = setTimeout(() => btn.classList.remove('flash'), 160);
    }

    function focusCodeInputIfDesktop() {
      if (state.inputMode !== 'code') return;
      if (window.matchMedia && window.matchMedia('(pointer: fine)').matches) {
        const inp = document.getElementById('cj-input');
        if (inp && document.activeElement !== inp) inp.focus({ preventScroll: true });
      }
    }

    function appendCodeLetter(key) {
      if (state.inputMode !== 'code' || solvedCurrent || questionLocked) return;
      const inp = document.getElementById('cj-input');
      if (inp.value.length < 5) {
        inp.value += key;
        onInputChanged();
      }
    }

    function pressVirtualKey(key) {
      flashVirtualKey(key);
      const inp = document.getElementById('cj-input');
      if (key === 'BACKSPACE') {
        inp.value = inp.value.slice(0, -1);
        onInputChanged();
      } else if (key === 'ENTER' || key === 'SPACE') {
        handleSubmit();
      } else {
        appendCodeLetter(key);
      }
      focusCodeInputIfDesktop();
    }

    function buildKeyboard() {
      const container = document.getElementById('virtual-keyboard');
      container.innerHTML = '';
      KB_ROWS.forEach((row, rowIdx) => {
        const rowEl = document.createElement('div');
        rowEl.className = 'flex justify-center gap-1 sm:gap-1.5';
        if (rowIdx === 1) rowEl.style.paddingLeft = '3%';
        if (rowIdx === 2) rowEl.style.paddingLeft = '9%';
        row.forEach(key => {
          const btn = document.createElement('button');
          btn.type = 'button';
          btn.dataset.key = key;
          btn.className = 'cj-key flex-1 max-w-[46px] h-12 rounded-xl bg-white dark:bg-slate-800 border-b-2 border-slate-300 dark:border-slate-700 shadow-sm flex flex-col items-center justify-center transition hover:bg-slate-50 dark:hover:bg-slate-700';
          if (key === 'F' || key === 'J') btn.classList.add('home-key');
          if (key === 'BACKSPACE') {
            btn.className += ' max-w-[60px] !bg-slate-300/80 dark:!bg-slate-700 text-sm font-bold';
            btn.textContent = '⌫';
            btn.setAttribute('aria-label', '刪除一碼 Backspace');
          } else if (key === 'ENTER') {
            btn.className += ' max-w-[72px] !bg-blue-600 !border-blue-800 text-white text-[11px] font-bold';
            btn.textContent = 'Enter 確認';
            btn.setAttribute('aria-label', '確認 Enter');
          } else if (key === 'SPACE') {
            btn.className += ' max-w-[340px] !bg-slate-100 dark:!bg-slate-700 text-[11px] font-bold tracking-widest';
            btn.textContent = 'Space 確認';
            btn.setAttribute('aria-label', '確認 Space');
          } else {
            const zh = CJ_MAP[key] || '';
            btn.innerHTML = `<span class="text-[10px] text-slate-400 font-mono leading-none">${key}</span><span class="text-base sm:text-lg font-bold leading-tight mt-0.5">${zh}</span>`;
            btn.setAttribute('aria-label', `${key} 鍵 ${zh}`);
          }
          btn.addEventListener('click', () => pressVirtualKey(key));
          rowEl.appendChild(btn);
        });
        container.appendChild(rowEl);
      });
    }

    // =========================================================================
    // 6. 練習邏輯
    // =========================================================================
    let currentItem = null;
    let questionStartTime = Date.now();
    let solvedCurrent = false;
    let phraseIndex = 0;
    let phraseHadError = false;
    let questionAttempted = false;
    let quizCounted = false;
    let questionLocked = false;
    let peekedCurrent = false;
    let imeComposing = false;
    let autoNextTimer = null;
let isFirstLoad = true;

    // 限時／測驗模式狀態
    let timedTimer = null;
    let timeLeft = 60;
    const QUIZ_TOTAL = 20;
    let quizAnswered = 0;
    let quizCorrect = 0;
    const quizWrongList = [];

    // 統一清除自動跳題計時器，避免切分頁／切難度／跳過後舊 timer 亂跳下一題
    function clearAutoNext() {
      if (autoNextTimer) {
        clearTimeout(autoNextTimer);
        autoNextTimer = null;
      }
    }

    function clearTimedTimer() {
      if (timedTimer) {
        clearInterval(timedTimer);
        timedTimer = null;
      }
    }

    function startTimedTimer() {
      clearTimedTimer();
      const badge = document.getElementById('timer-badge');
      badge.classList.remove('hidden');
      badge.textContent = `${timeLeft}s`;
      timedTimer = setInterval(() => {
        timeLeft--;
        badge.textContent = `${timeLeft}s`;
        if (timeLeft <= 0) { clearTimedTimer(); endModeReport(); }
      }, 1000);
    }

    // 切換練習模式：一般 / 限時 / 測驗
    function setMode(mode) {
      clearAutoNext();
      clearTimedTimer();
      state.mode = mode;
      quizAnswered = 0;
      quizCorrect = 0;
      quizWrongList.length = 0;
      questionAttempted = false;
      quizCounted = false;
      questionLocked = false;
      solvedCurrent = false;
      phraseIndex = 0;
      phraseHadError = false;
      peekedCurrent = false;
      const badge = document.getElementById('timer-badge');
      if (mode === 'timed') {
        timeLeft = 60;
        startTimedTimer();
      } else if (mode === 'quiz') {
        badge.classList.remove('hidden');
        badge.textContent = `0/${QUIZ_TOTAL}`;
      } else {
        badge.classList.add('hidden');
      }
      syncModeButtons();
      saveState();
      if (currentItem) renderQuestion();
    }

    function syncModeButtons() {
      document.querySelectorAll('.mode-btn').forEach(b => {
        const active = b.dataset.mode === state.mode;
        b.className = active
          ? 'mode-btn px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition bg-slate-900 text-white dark:bg-white dark:text-slate-900'
          : 'mode-btn px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800';
      });
    }

    // 測驗／限時：每題只計一次（詞語以整詞計）
    function trackQuiz(isCorrect) {
      if (state.mode === 'practice' || quizCounted) return;
      quizCounted = true;
      quizAnswered++;
      if (isCorrect) quizCorrect++;
      else if (currentItem && !quizWrongList.includes(currentItem.c)) quizWrongList.push(currentItem.c);
      const badge = document.getElementById('timer-badge');
      if (state.mode === 'quiz') badge.textContent = `${quizAnswered}/${QUIZ_TOTAL}`;
      if (state.mode === 'quiz' && quizAnswered >= QUIZ_TOTAL) endModeReport();
    }

    // 限時／測驗結束報告
    function endModeReport() {
      clearAutoNext();
      clearTimedTimer();
      questionLocked = true;
      const total = state.mode === 'quiz' ? QUIZ_TOTAL : quizAnswered;
      const acc = total > 0 ? Math.round((quizCorrect / total) * 100) : 0;
      const rep = document.getElementById('report-body');
      rep.innerHTML = `
        <div class="grid grid-cols-3 gap-3 text-center">
          <div class="p-3 rounded-2xl bg-slate-50 dark:bg-slate-800/60"><div class="text-xs text-slate-500">作答</div><div class="text-xl font-bold text-blue-600">${quizAnswered}</div></div>
          <div class="p-3 rounded-2xl bg-slate-50 dark:bg-slate-800/60"><div class="text-xs text-slate-500">答對</div><div class="text-xl font-bold text-emerald-600">${quizCorrect}</div></div>
          <div class="p-3 rounded-2xl bg-slate-50 dark:bg-slate-800/60"><div class="text-xs text-slate-500">準確率</div><div class="text-xl font-bold text-amber-500">${acc}%</div></div>
        </div>
        ${quizWrongList.length ? `<div class="mt-3"><div class="text-xs text-slate-500 mb-1.5">需重練：</div><div class="flex flex-wrap gap-1.5">${quizWrongList.map(c => `<span class="px-2.5 py-1 rounded-lg bg-rose-100 text-rose-600 dark:bg-rose-950/60 dark:text-rose-400 text-sm font-bold">${escapeHtml(c)}</span>`).join('')}</div></div>` : '<p class="text-xs text-emerald-600 mt-3">全部答對，好叻！ 🎉</p>'}
      `;
      document.getElementById('report-modal').classList.remove('hidden');
    }

    function resetQuestionFlags() {
      solvedCurrent = false;
      questionLocked = false;
      questionAttempted = false;
      quizCounted = false;
      peekedCurrent = false;
      phraseIndex = 0;
      phraseHadError = false;
      questionStartTime = Date.now();
    }

    // 洗牌袋：成個題庫洗勻先逐題出，唔會順序出，亦唔會短期重複同一題
    const shuffleBags = {};
    function shuffledCopy(arr) {
      const a = arr.slice();
      for (let i = a.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [a[i], a[j]] = [a[j], a[i]];
      }
      return a;
    }

    function pickFromBag(key, pool) {
      const poolMap = new Map();
      pool.forEach(it => { if (!poolMap.has(it.c)) poolMap.set(it.c, it); });
      let bag = (shuffleBags[key] || []).filter(c => poolMap.has(c));
      if (!bag.length) bag = shuffledCopy(pool.map(it => it.c));
      let next = bag.pop();
      if (currentItem && next === currentItem.c && bag.length) {
        const idx = bag.findIndex(c => c !== currentItem.c);
        if (idx >= 0) { bag.push(next); next = bag.splice(idx, 1)[0]; }
      }
      shuffleBags[key] = bag;
      return poolMap.get(next);
    }

    function pickNextQuestion() {
      clearAutoNext();
      resetQuestionFlags();
      isFirstLoad = false;
      if (state.practiceType === 'phrase') {
        let pool = state.phraseCat === 'all' ? PHRASE_DICT : PHRASE_DICT.filter(it => it.cat === state.phraseCat);
        if (!pool.length) pool = PHRASE_DICT;
        currentItem = pickFromBag(`phrase:${state.phraseCat}`, pool);
        state.lastChar = currentItem.c;
        saveState();
        renderQuestion();
        return;
      }
      const all = getAllDict();
      let pool = [];
      let bagKey = `char:${state.level}:${state.customDict.length}`;
      if (state.level === 'wrong') {
        const wrongKeys = Object.keys(state.wrongMap);
        pool = all.filter(it => wrongKeys.includes(it.c));
        bagKey = `char:wrong:${wrongKeys.slice().sort().join('')}`;
        if (pool.length === 0) {
          pool = all;
          bagKey = `char:all:${state.customDict.length}`;
          setTimeout(() => setFeedback('錯題本目前沒有題目，已切換為全部字庫隨機出題。', 'info'), 0);
        }
      } else if (state.level === 'all') {
        all.forEach(it => {
          pool.push(it);
          // 錯字喺洗牌袋入面多放一至兩張，出現機會高啲，但仍然隨機
          const extra = state.wrongMap[it.c] ? Math.min(2, state.wrongMap[it.c]) : 0;
          for (let i = 0; i < extra; i++) pool.push(it);
        });
      } else {
        pool = all.filter(it => it.l === state.level);
        if (pool.length === 0) pool = all;
      }
      currentItem = pickFromBag(bagKey, pool);
      state.lastChar = currentItem.c;
      saveState();
      renderQuestion();
    }

    function isPhrase() { return !!(currentItem && currentItem.type === 'phrase'); }
    function targetText() { return currentItem ? currentItem.c : ''; }
    function currentTargetChar() {
      if (!currentItem) return '';
      return isPhrase() ? currentItem.chars[Math.min(phraseIndex, currentItem.chars.length - 1)] : currentItem.c;
    }
    function currentTargetCodeRaw() {
      if (!currentItem) return '';
      return isPhrase() ? currentItem.codes[Math.min(phraseIndex, currentItem.codes.length - 1)] : currentItem.k;
    }
    function targetCode() {
      const raw = currentTargetCodeRaw();
      return state.sucheng ? suchengCode(raw) : raw;
    }
    function acceptedCodes() {
      if (!currentItem) return [];
      const raw = currentTargetCodeRaw();
      const alt = isPhrase() ? [] : (currentItem.altCodes || []);
      const list = [raw, ...alt];
      if (state.sucheng) list.push(suchengCode(raw));
      return [...new Set(list.map(x => x.toUpperCase()))];
    }

    function syncPracticeUI() {
      document.querySelectorAll('.ptype-btn').forEach(b => {
        const active = b.dataset.ptype === state.practiceType;
        b.className = 'ptype-btn px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition ' + (active ? 'bg-slate-900 text-white dark:bg-white dark:text-slate-900' : 'text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800');
      });
      document.querySelectorAll('.imode-btn').forEach(b => {
        const active = b.dataset.imode === state.inputMode;
        b.className = 'imode-btn px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition ' + (active ? 'bg-blue-600 text-white' : 'text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800');
      });
      const pc = document.getElementById('phrase-controls');
      if (pc) {
        pc.classList.toggle('hidden', state.practiceType !== 'phrase');
        pc.classList.toggle('flex', state.practiceType === 'phrase');
      }
      const levelRow = document.getElementById('level-row');
      if (levelRow) levelRow.classList.toggle('hidden', state.practiceType === 'phrase');
      const sel = document.getElementById('phrase-cat');
      if (sel && sel.value !== state.phraseCat) sel.value = state.phraseCat;
      const info = document.getElementById('phrase-count-info');
      if (info) {
        const n = state.phraseCat === 'all' ? PHRASE_DICT.length : PHRASE_DICT.filter(it => it.cat === state.phraseCat).length;
        info.textContent = `共 ${n} 個詞語`;
      }
      const colorBtn = document.getElementById('color-toggle-btn');
      if (colorBtn) {
        const on = state.colorOn !== false;
        colorBtn.textContent = on ? '🎨 五色著色：開' : '🎨 五色著色：關';
        colorBtn.setAttribute('aria-pressed', on ? 'true' : 'false');
        colorBtn.className = 'shrink-0 px-3 py-1.5 rounded-xl text-xs font-bold whitespace-nowrap transition ' + (on ? 'bg-violet-600 text-white' : 'bg-slate-200 text-slate-600 dark:bg-slate-800 dark:text-slate-300');
      }
      const colorLabel = document.getElementById('opt-color-label');
      if (colorLabel) colorLabel.textContent = state.colorOn !== false ? '開' : '關';
      const hint = document.getElementById('input-mode-hint');
      if (hint) {
        hint.textContent = state.inputMode === 'ime'
          ? 'Windows 倉頡實打：請切換到 Windows「倉頡」輸入法，直接打出中文字；選字時按 Space，唔好用英文鍵盤模式。'
          : '練碼模式：用英文鍵盤打 A–Z 倉頡碼，Space／Enter 確認，Backspace 刪碼，Esc 清除。';
      }
    }

    function phraseDisplayHtml(typedText) {
      if (!isPhrase()) return '';
      let current = phraseIndex;
      if (state.inputMode === 'ime' && typeof typedText === 'string') {
        current = 0;
        while (current < currentItem.chars.length && typedText[current] === currentItem.chars[current]) current++;
        if (current >= currentItem.chars.length) current = currentItem.chars.length - 1;
      }
      return currentItem.chars.map((ch, i) => {
        const done = state.inputMode === 'ime' ? typedText && typedText[i] === ch : i < phraseIndex;
        const cls = done ? 'phrase-char done' : (i === current && !solvedCurrent ? 'phrase-char current' : 'phrase-char');
        return `<span class="${cls}">${escapeHtml(ch)}</span>`;
      }).join('');
    }

    function renderQuestion() {
      if (!currentItem) return;
      syncPracticeUI();
      const badge = document.getElementById('q-level-badge');
      if (isPhrase()) {
        badge.textContent = `詞語・${currentItem.cat}`;
        badge.className = 'text-[11px] font-semibold px-2.5 py-0.5 rounded-full bg-blue-100 text-blue-700 dark:bg-blue-900/40 dark:text-blue-300 whitespace-nowrap';
      } else if (currentItem.l === 'easy') {
        badge.textContent = '初級 (五色部件)';
        badge.className = 'text-[11px] font-semibold px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-700 dark:bg-emerald-900/40 dark:text-emerald-300 whitespace-nowrap';
      } else if (currentItem.l === 'medium') {
        badge.textContent = '中級';
        badge.className = 'text-[11px] font-semibold px-2.5 py-0.5 rounded-full bg-blue-100 text-blue-700 dark:bg-blue-900/40 dark:text-blue-300 whitespace-nowrap';
      } else {
        badge.textContent = '高級';
        badge.className = 'text-[11px] font-semibold px-2.5 py-0.5 rounded-full bg-violet-100 text-violet-700 dark:bg-violet-900/40 dark:text-violet-300 whitespace-nowrap';
      }
      const isColoredMode = state.colorOn !== false;
      const modeTag = state.mode === 'timed' ? '限時模式' : state.mode === 'quiz' ? '測驗模式' : '一般練習';
      const typeTag = isPhrase() ? '詞語' : '單字';
      const inputTag = state.inputMode === 'ime' ? 'Windows倉頡實打' : '練碼';
      const scTag = state.sucheng && state.inputMode === 'code' ? '・速成(首尾碼)' : '';
      document.getElementById('mode-indicator').textContent = `${typeTag}・${modeTag}・${inputTag}${scTag}`;

      const charEl = document.getElementById('q-char');
      charEl.classList.remove('animate-pop');
      void charEl.offsetWidth;
      charEl.classList.add('animate-pop');
      if (isPhrase()) {
        charEl.innerHTML = phraseDisplayHtml('');
        charEl.style.fontSize = currentItem.chars.length >= 4 ? '3.2rem' : '';
      } else {
        charEl.style.fontSize = '';
        if (isColoredMode) charEl.innerHTML = renderColoredCharSVG(currentItem.c, currentItem.k, state.dark);
        else charEl.textContent = currentItem.c;
      }

      const kbPanel = document.getElementById('keyboard-panel');
      if (kbPanel) kbPanel.classList.toggle('hidden', !state.showKeyboard || state.inputMode === 'ime');

      const noteBadge = document.getElementById('q-note-badge');
      if (isPhrase()) {
        noteBadge.textContent = state.inputMode === 'code' ? `第 ${Math.min(phraseIndex + 1, currentItem.chars.length)} / ${currentItem.chars.length} 字` : `${currentItem.chars.length} 字詞語`;
        noteBadge.classList.remove('hidden');
      } else if (currentItem.note) {
        noteBadge.textContent = currentItem.note;
        noteBadge.classList.remove('hidden');
      } else {
        noteBadge.classList.add('hidden');
      }

      const favBtn = document.getElementById('q-fav-btn');
      const isFav = state.favSet.includes(currentItem.c);
      favBtn.textContent = isFav ? '★' : '☆';
      favBtn.className = `p-1.5 rounded-full hover:bg-slate-100 dark:hover:bg-slate-800 transition text-lg leading-none shrink-0 ${isFav ? 'text-amber-500' : 'text-slate-400'}`;

      renderHintArea(false);
      renderCodeProgressBar('');
      const inp = document.getElementById('cj-input');
      inp.value = '';
      inp.placeholder = state.inputMode === 'ime'
        ? (isPhrase() ? '用 Windows 倉頡打出整個詞語' : '用 Windows 倉頡打出呢個字')
        : (isPhrase() ? `輸入「${currentTargetChar()}」嘅倉頡碼` : '輸入倉頡碼 (如 AB)');
      inp.setAttribute('inputmode', state.inputMode === 'ime' ? 'text' : 'text');
      document.getElementById('input-preview').innerHTML = '';
      setFeedback('', '');
      focusCodeInputIfDesktop();
    }

    function renderCodeProgressBar(typed) {
      const bar = document.getElementById('code-progress-bar');
      if (!bar || !currentItem) return;
      if (state.inputMode === 'ime') {
        const target = targetText();
        let matched = 0;
        while (matched < target.length && typed[matched] === target[matched]) matched++;
        bar.innerHTML = [...target].map((_, i) =>
          `<div class="h-2 flex-1 rounded-full transition-all duration-150" style="background-color:#2563eb;opacity:${i < matched ? '1' : '0.25'}"></div>`
        ).join('');
        return;
      }
      const target = targetCode();
      const len = Math.max(1, target.length);
      let html = '';
      for (let i = 0; i < len; i++) {
        const c = getRadicalColor(target[i], i);
        const hex = state.dark ? c.darkHex : c.hex;
        const active = i < typed.length;
        html += `<div class="h-2 flex-1 rounded-full transition-all duration-150" style="background-color:${hex};opacity:${active ? '1' : '0.32'};transform:${active ? 'scaleY(1.25)' : 'scaleY(1)'}"></div>`;
      }
      bar.innerHTML = html;
    }

    function renderHintArea(forceShow) {
      const area = document.getElementById('q-hint-area');
      if (forceShow && currentItem) {
        if (isPhrase() && state.inputMode === 'code') {
          area.innerHTML = `<div class="w-full flex flex-col items-center gap-1.5"><div class="flex flex-wrap justify-center gap-1.5">${renderFiveColorCode(targetCode())}</div><div class="text-[11px] text-slate-500 dark:text-slate-400">全詞：${escapeHtml(currentItem.codes.join(' ＋ '))}</div></div>`;
        } else {
          area.innerHTML = renderFiveColorCode(isPhrase() ? currentItem.k : targetCode());
        }
        area.classList.remove('hidden');
        area.classList.add('flex');
      } else {
        area.innerHTML = '';
        area.classList.add('hidden');
        area.classList.remove('flex');
      }
    }

    function onInputChanged() {
      const inp = document.getElementById('cj-input');
      const preview = document.getElementById('input-preview');
      if (state.inputMode === 'ime') {
        const val = inp.value.trim();
        renderCodeProgressBar(val);
        if (isPhrase()) document.getElementById('q-char').innerHTML = phraseDisplayHtml(val);
        preview.innerHTML = [...val].map(ch =>
          `<span class="text-xs font-bold px-2 py-0.5 rounded-lg bg-blue-600/10 text-blue-600 dark:text-blue-400">${escapeHtml(ch)}</span>`
        ).join('');
        if (!imeComposing && val && val === targetText() && !solvedCurrent && !questionLocked) handleSubmit();
        return;
      }
      const clean = inp.value.toUpperCase().replace(/[^A-Z]/g, '').slice(0, 5);
      if (inp.value !== clean) inp.value = clean;
      renderCodeProgressBar(clean);
      preview.innerHTML = clean.split('').map((ch, idx) => {
        const color = getRadicalColor(ch, idx);
        return `<span class="text-xs font-bold px-2 py-0.5 rounded-lg ${color.bg} ${color.text}">${CJ_MAP[ch] || ch}</span>`;
      }).join('');
      if (state.autoCheck && !solvedCurrent && !questionLocked && currentItem && clean && (acceptedCodes().includes(clean) || clean.length >= 5)) {
        handleSubmit();
      }
    }

    function setFeedback(msg, type) {
      const el = document.getElementById('feedback-msg');
      el.textContent = msg;
      if (type === 'ok') el.className = 'min-h-[22px] text-xs font-bold mt-1 text-center text-emerald-600 dark:text-emerald-400';
      else if (type === 'err') el.className = 'min-h-[22px] text-xs font-bold mt-1 text-center text-rose-600 dark:text-rose-400';
      else el.className = 'min-h-[22px] text-xs font-medium mt-1 text-center text-slate-500';
    }

    function recordFirstAttempt(isCorrect) {
      const elapsed = Date.now() - questionStartTime;
      state.stats.totalAttempts++;
      state.stats.todayCount++;
      if (isCorrect) {
        state.stats.totalCorrect++;
        state.stats.totalTimeMs += Math.min(elapsed, 20000);
        state.stats.streak++;
        if (state.stats.streak > state.stats.bestStreak) state.stats.bestStreak = state.stats.streak;
      } else {
        state.stats.streak = 0;
      }
      recordDaily(1, isCorrect ? 1 : 0);
    }

    function addWrong(char, typed) {
      if (!char) return;
      state.wrongMap[char] = (state.wrongMap[char] || 0) + 1;
      if (!state.wrongHistory) state.wrongHistory = {};
      if (!state.wrongHistory[char]) state.wrongHistory[char] = [];
      if (typed) state.wrongHistory[char].unshift(typed);
      state.wrongHistory[char] = state.wrongHistory[char].slice(0, 3);
    }

    function reduceWrong(char) {
      if (state.wrongMap[char]) {
        state.wrongMap[char]--;
        if (state.wrongMap[char] <= 0) delete state.wrongMap[char];
      }
    }

    function scheduleNext(delay = 650) {
      if (!document.getElementById('report-modal').classList.contains('hidden')) return;
      clearAutoNext();
      autoNextTimer = setTimeout(pickNextQuestion, delay);
    }

    function shakeCard() {
      const card = document.getElementById('practice-card');
      card.classList.remove('animate-shake');
      void card.offsetWidth;
      card.classList.add('animate-shake');
    }

    function finishCorrect(message) {
      solvedCurrent = true;
      questionLocked = false;
      playOk();
      saveState();
      updateStatsUI();
      renderHintArea(true);
      if (isPhrase()) document.getElementById('q-char').innerHTML = phraseDisplayHtml(targetText());
      setFeedback(message, 'ok');
      if (state.autoNext) scheduleNext(750);
    }

    function handleSubmit() {
      if (!currentItem) return;
      if (!document.getElementById('report-modal').classList.contains('hidden')) return;
      if (solvedCurrent || questionLocked) { pickNextQuestion(); return; }
      const inp = document.getElementById('cj-input');
      const val = inp.value.trim();

      // ---- Windows 倉頡實打：比較打出嘅中文字 ----
      if (state.inputMode === 'ime') {
        if (!val || imeComposing) return;
        const target = targetText();
        if (val === target) {
          if (!questionAttempted) {
            questionAttempted = true;
            recordFirstAttempt(true);
            [...target].forEach(reduceWrong);
            trackQuiz(true);
          }
          finishCorrect(`答對了！${target} = ${isPhrase() ? currentItem.codes.join(' ＋ ') : currentItem.k}`);
        } else {
          if (!questionAttempted) {
            questionAttempted = true;
            recordFirstAttempt(false);
            [...target].forEach((ch, i) => { if (val[i] !== ch) addWrong(ch, val); });
            trackQuiz(false);
          }
          playErr();
          saveState();
          updateStatsUI();
          renderHintArea(true);
          setFeedback(`再試一次！正確係「${target}」（${isPhrase() ? currentItem.codes.join(' ＋ ') : currentItem.k}），已加入錯題本`, 'err');
          shakeCard();
          inp.value = '';
          document.getElementById('input-preview').innerHTML = '';
          renderCodeProgressBar('');
          if (isPhrase()) document.getElementById('q-char').innerHTML = phraseDisplayHtml('');
          if (state.mode !== 'practice') { questionLocked = true; scheduleNext(1100); }
        }
        return;
      }

      // ---- 練碼模式：逐字輸入倉頡碼 ----
      const code = val.toUpperCase();
      if (!code) return;
      const char = currentTargetChar();
      const rawCode = currentTargetCodeRaw();
      if (acceptedCodes().includes(code)) {
        if (!questionAttempted) {
          questionAttempted = true;
          recordFirstAttempt(true);
          reduceWrong(char);
        }
        if (isPhrase() && phraseIndex < currentItem.chars.length - 1) {
          phraseIndex++;
          questionAttempted = false;
          questionStartTime = Date.now();
          playOk();
          saveState();
          updateStatsUI();
          inp.value = '';
          document.getElementById('input-preview').innerHTML = '';
          renderQuestion();
          setFeedback(`「${char}」正確，繼續下一個字`, 'ok');
          focusCodeInputIfDesktop();
          return;
        }
        if (isPhrase()) trackQuiz(!phraseHadError);
        else trackQuiz(true);
        finishCorrect(`答對了！${targetText()} = ${isPhrase() ? currentItem.codes.join(' ＋ ') : rawCode}`);
      } else {
        if (!questionAttempted) {
          questionAttempted = true;
          recordFirstAttempt(false);
          addWrong(char, code);
        }
        if (isPhrase()) phraseHadError = true;
        playErr();
        saveState();
        updateStatsUI();
        renderHintArea(true);
        setFeedback(`再試一次！「${char}」正確碼為 ${rawCode}（已加入錯題本）`, 'err');
        shakeCard();
        inp.value = '';
        document.getElementById('input-preview').innerHTML = '';
        renderCodeProgressBar('');
        if (state.mode !== 'practice') {
          trackQuiz(false);
          questionLocked = true;
          scheduleNext(1100);
        }
      }
    }

    function handleSkip() {
      clearAutoNext();
      if (state.mode !== 'practice' && currentItem && !quizCounted && !solvedCurrent) {
        if (!questionAttempted) {
          questionAttempted = true;
          recordFirstAttempt(false);
          [...targetText()].forEach(ch => addWrong(ch, '跳過'));
        }
        trackQuiz(false);
        saveState();
        updateStatsUI();
        questionLocked = true;
        renderHintArea(true);
        setFeedback(`已跳過，正確係「${targetText()}」`, 'err');
        scheduleNext(900);
        return;
      }
      pickNextQuestion();
    }

    function handlePeek() {
      if (state.mode === 'quiz') { showToast('測驗模式不可偷看答案', 'err'); return; }
      if (!peekedCurrent) {
        peekedCurrent = true;
        state.stats.peekCount = (state.stats.peekCount || 0) + 1;
        saveState();
        updateStatsUI();
      }
      renderHintArea(true);
    }

    // =========================================================================
// 7. 字典、錯題本、收藏、自訂字庫
    // =========================================================================
    function renderWordCard(item, extraHtml = '') {
      const isPhraseItem = item.type === 'phrase';
      return `
        <div class="bg-white dark:bg-slate-900 p-3.5 rounded-2xl border border-slate-200 dark:border-slate-800 flex items-center justify-between gap-3 shadow-sm">
          <div class="flex items-center gap-3 min-w-0">
            <div class="min-w-12 h-12 px-2 rounded-xl bg-slate-100 dark:bg-slate-800 flex items-center justify-center ${isPhraseItem ? 'text-xl' : 'text-3xl'} font-bold shrink-0">${escapeHtml(item.c)}</div>
            <div class="min-w-0">
              <div class="flex flex-wrap gap-1">${renderFiveColorCode(item.k)}</div>
              ${isPhraseItem ? `<div class="text-[11px] text-blue-600 dark:text-blue-400 mt-1">詞語・${escapeHtml(item.cat)}</div>` : ''}
              ${item.note ? `<div class="text-[11px] text-amber-600 dark:text-amber-400 mt-1 truncate">${escapeHtml(item.note)}</div>` : ''}
            </div>
          </div>
          ${extraHtml}
        </div>
      `;
    }

    function renderDict() {
      const all = getAllDict(true);
      document.getElementById('dict-total-count').textContent = all.length;
      const q = document.getElementById('dict-search').value.trim().toUpperCase();
      const filteredAll = q
        ? all.filter(it => it.c.includes(q) || (it.cat && it.cat.includes(q)) || it.k.toUpperCase().replace(/\s+/g, '').includes(q.replace(/\s+/g, '')) || suchengCode(it.k.split(' ')[0]).includes(q))
        : all.slice(0, 40);
      const filtered = filteredAll.slice(0, 120);
      const container = document.getElementById('dict-results');
      if (filtered.length === 0) {
        container.innerHTML = `<div class="col-span-full text-center text-sm text-slate-400 py-8">找不到符合「${escapeHtml(q)}」的字詞，可前往「題本 → 自訂」新增單字。</div>`;
        return;
      }
      container.innerHTML = filtered.map(it => {
        const isFav = state.favSet.includes(it.c);
        return renderWordCard(
          it,
          `<button type="button" data-jump="${escapeHtml(it.c)}" class="jump-btn p-2 rounded-xl hover:bg-slate-100 dark:hover:bg-slate-800 text-xs font-semibold text-blue-600 dark:text-blue-400 shrink-0" title="跳到此字詞練習">練習 ➔</button>
           <button type="button" data-fav="${escapeHtml(it.c)}" class="dict-fav-btn p-2 rounded-xl hover:bg-slate-100 dark:hover:bg-slate-800 text-lg shrink-0 ${isFav ? 'text-amber-500' : 'text-slate-300'}" title="收藏">${isFav ? '★' : '☆'}</button>`
        );
      }).join('') + (filteredAll.length > filtered.length ? `<div class="col-span-full text-center text-xs text-slate-400 py-3">只顯示首 ${filtered.length} 個結果（共 ${filteredAll.length} 個），請輸入更準確關鍵字。</div>` : '');
      container.querySelectorAll('.dict-fav-btn').forEach(btn => {
        btn.addEventListener('click', () => { toggleFav(btn.dataset.fav); renderDict(); });
      });
      container.querySelectorAll('.jump-btn').forEach(btn => {
        btn.addEventListener('click', () => jumpToPractice(btn.dataset.jump));
      });
    }

    function jumpToPractice(char) {
      const all = getAllDict(true);
      const item = all.find(it => it.c === char);
      if (!item) return;
      clearAutoNext();
      resetQuestionFlags();
      currentItem = item;
      if (item.type === 'phrase') {
        state.practiceType = 'phrase';
        state.phraseCat = item.cat;
      } else {
        state.practiceType = 'char';
      }
      state.lastChar = char;
      saveState();
      switchTab('practice');
      renderQuestion();
    }

    function toggleFav(char) {
      const idx = state.favSet.indexOf(char);
      if (idx >= 0) state.favSet.splice(idx, 1);
      else state.favSet.push(char);
      saveState();
      updateStatsUI();
      if (currentItem && currentItem.c === char) {
renderQuestion();
      }
    }

    function renderNotebook() {
      const all = getAllDict();
      const wrongKeys = Object.keys(state.wrongMap).sort((a, b) => state.wrongMap[b] - state.wrongMap[a]);
      const wrongEl = document.getElementById('wrong-list');
      if (wrongKeys.length === 0) {
        wrongEl.innerHTML = `<div class="col-span-full text-center text-sm text-slate-400 py-8">目前沒有錯題紀錄。</div>`;
      } else {
        wrongEl.innerHTML = wrongKeys.map(ch => {
const item = all.find(it => it.c === ch);
          if (!item) return '';
          const hist = (state.wrongHistory && state.wrongHistory[ch]) ? state.wrongHistory[ch].slice(0, 3).join(', ') : '';
          return renderWordCard(
            { ...item, note: (item.note ? item.note + ' ' : '') + (hist ? '曾錯: ' + hist : '') },
            `<div class="flex items-center gap-1.5 shrink-0">
               <span class="text-xs font-bold px-2 py-1 rounded-lg bg-rose-100 text-rose-600 dark:bg-rose-950/60 dark:text-rose-400">錯 ${state.wrongMap[ch]} 次</span>
<button type="button" data-del-wrong="${ch}" class="del-wrong-btn text-xs text-slate-400 hover:text-rose-500 px-2 py-1" title="刪除此錯題紀錄">刪</button>
             </div>`
          );
        }).join('');
        wrongEl.querySelectorAll('.del-wrong-btn').forEach(btn => {
          btn.addEventListener('click', () => {
            const ch = btn.dataset.delWrong;
            delete state.wrongMap[ch];
            saveState();
            updateStatsUI();
renderNotebook();
          });
        });
      }

      const favEl = document.getElementById('fav-list');
      const allWithPhrases = getAllDict(true);
      if (state.favSet.length === 0) {
        favEl.innerHTML = `<div class="col-span-full text-center text-sm text-slate-400 py-8">尚未收藏任何字詞。</div>`;
      } else {
        favEl.innerHTML = state.favSet.map(ch => {
          const item = allWithPhrases.find(it => it.c === ch);
          if (!item) return '';
          return renderWordCard(item, `<button type="button" data-unfav="${ch}" class="unfav-btn text-xs text-slate-400 hover:text-rose-500 px-2 py-1 shrink-0">移除</button>`);
}).join('');
        favEl.querySelectorAll('.unfav-btn').forEach(btn => {
          btn.addEventListener('click', () => {
            toggleFav(btn.dataset.unfav);
            renderNotebook();
          });
        });
      }

      const customEl = document.getElementById('custom-list');
      if (state.customDict.length === 0) {
        customEl.innerHTML = `<div class="col-span-full text-center text-sm text-slate-400 py-4">尚未新增自訂字詞。</div>`;
} else {
        customEl.innerHTML = state.customDict.map((item, idx) =>
          renderWordCard(item, `<button type="button" data-del-custom="${idx}" class="del-custom-btn text-xs text-rose-500 hover:underline px-2 py-1 shrink-0">刪除</button>`)
        ).join('');
        customEl.querySelectorAll('.del-custom-btn').forEach(btn => {
          btn.addEventListener('click', () => {
            state.customDict.splice(Number(btn.dataset.delCustom), 1);
            saveState();
            updateStatsUI();
            renderNotebook();
});
        });
      }
    }

    // =========================================================================
    // 8. 分頁切換與事件初始化
    // =========================================================================
    function switchTab(tabName) {
      clearAutoNext();
      // 離開練習頁暫停限時計時；返回練習頁時按目前模式恢復
      if (tabName !== 'practice') clearTimedTimer();
      else if (state.mode === 'timed' && !timedTimer && timeLeft > 0) startTimedTimer();
      ['practice', 'dict', 'notebook', 'settings'].forEach(t => {
document.getElementById(`tab-${t}`).classList.toggle('hidden', t !== tabName);
      });
      document.querySelectorAll('.nav-btn').forEach(btn => {
        const active = btn.dataset.tab === tabName;
        btn.className = active
          ? 'nav-btn min-w-0 px-1 flex flex-col items-center justify-center gap-0.5 text-blue-600 dark:text-blue-400 font-semibold whitespace-nowrap'
          : 'nav-btn min-w-0 px-1 flex flex-col items-center justify-center gap-0.5 text-slate-500 dark:text-slate-400 hover:text-slate-800 dark:hover:text-slate-200 font-medium whitespace-nowrap';
});
      if (tabName === 'dict') renderDict();
      if (tabName === 'notebook') renderNotebook();
      if (tabName === 'settings') updateStatsUI();
    }

    function syncLevelButtons() {
      document.querySelectorAll('.lvl-btn').forEach(b => {
        if (b.dataset.level === state.level) {
          b.className = 'lvl-btn px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition bg-slate-900 text-white dark:bg-white dark:text-slate-900';
} else if (b.dataset.level === 'wrong') {
          b.className = 'lvl-btn px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition text-rose-600 dark:text-rose-400 hover:bg-rose-50 dark:hover:bg-rose-950/50';
        } else {
          b.className = 'lvl-btn px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800';
        }
      });
    }

    window.addEventListener('DOMContentLoaded', async () => {
      loadState();
      await restoreIndexedDbRecord();
      unlockAudioOnce(); // iOS 首次手勢喚醒音效
applyTheme();
      buildKeyboard();
      updateStatsUI();
      syncLevelButtons();
      syncModeButtons();
      // 詞語分類選項
      const phraseSel = document.getElementById('phrase-cat');
      phraseSel.innerHTML = `<option value="all">全部隨機（400）</option>` + Object.entries(PHRASE_CATEGORIES).map(([cat, list]) => `<option value="${escapeHtml(cat)}">${escapeHtml(cat)}（${list.length}）</option>`).join('');
      phraseSel.value = state.phraseCat;
      syncPracticeUI();
      const badge = document.getElementById('timer-badge');
      if (state.mode === 'timed') { timeLeft = 60; badge.classList.remove('hidden'); badge.textContent = `${timeLeft}s`; }
      else if (state.mode === 'quiz') { badge.classList.remove('hidden'); badge.textContent = `0/${QUIZ_TOTAL}`; }
      else badge.classList.add('hidden');

      document.getElementById('opt-auto-next').checked = state.autoNext;
      document.getElementById('opt-auto-check').checked = state.autoCheck;

      document.querySelectorAll('.nav-btn').forEach(btn => {
        btn.addEventListener('click', () => switchTab(btn.dataset.tab));
      });

      const doToggleTheme = () => {
        state.dark = !state.dark;
        saveState();
        applyTheme();
        if (currentItem) renderQuestion();
      };
      document.getElementById('theme-toggle').addEventListener('click', doToggleTheme);
document.getElementById('settings-theme-btn').addEventListener('click', doToggleTheme);

      document.querySelectorAll('.lvl-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.practiceType = 'char';
          state.level = btn.dataset.level;
          saveState();
          syncLevelButtons();
          pickNextQuestion();
        });
      });

      const inp = document.getElementById('cj-input');
      inp.addEventListener('input', onInputChanged);
      // 輸入框自身攔截 Enter/Space：避免焦點/輸入法狀態令全頁 handler 收唔到
      inp.addEventListener('keydown', (e) => {
        if (e.key === 'Enter' || e.key === ' ') {
          if (state.inputMode === 'ime' && e.isComposing) return; // 實打選字交畀輸入法
          e.preventDefault();
          e.stopPropagation();
          imeComposing = false;
          inp.value = inp.value.toUpperCase();
          handleSubmit();
        }
      });
      inp.addEventListener('blur', () => { imeComposing = false; });
      inp.addEventListener('compositionstart', () => { imeComposing = true; });
      inp.addEventListener('compositionend', () => {
        imeComposing = false;
        setTimeout(onInputChanged, 0);
      });

      document.getElementById('submit-btn').addEventListener('click', handleSubmit);
      document.getElementById('skip-btn').addEventListener('click', handleSkip);
      document.getElementById('peek-btn').addEventListener('click', handlePeek);
      document.getElementById('q-fav-btn').addEventListener('click', () => {
        if (currentItem) toggleFav(currentItem.c);
      });

      document.getElementById('radical-modal-btn').addEventListener('click', openRadicalModal);
      document.getElementById('radical-modal-close').addEventListener('click', closeRadicalModal);
      document.getElementById('radical-modal').addEventListener('click', (e) => {
if (e.target.id === 'radical-modal') closeRadicalModal();
      });

      document.getElementById('report-close').addEventListener('click', () => {
        document.getElementById('report-modal').classList.add('hidden');
        setMode('practice');
        pickNextQuestion();
      });

      // 模式按鈕：一般 / 限時 / 測驗
      document.querySelectorAll('.mode-btn').forEach(btn => {
        btn.addEventListener('click', () => setMode(btn.dataset.mode));
      });

      document.querySelectorAll('.ptype-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.practiceType = btn.dataset.ptype;
          saveState();
          syncPracticeUI();
          pickNextQuestion();
        });
      });
      document.querySelectorAll('.imode-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.inputMode = btn.dataset.imode;
          saveState();
          resetQuestionFlags();
          syncPracticeUI();
          if (currentItem) renderQuestion();
          if (state.inputMode === 'ime') document.getElementById('cj-input').focus({ preventScroll: true });
        });
      });
      document.getElementById('phrase-cat').addEventListener('change', (e) => {
        state.phraseCat = e.target.value;
        state.practiceType = 'phrase';
        saveState();
        syncPracticeUI();
        pickNextQuestion();
      });
      document.getElementById('color-toggle-btn').addEventListener('click', () => {
        state.colorOn = state.colorOn === false ? true : false;
        saveState();
        const opt = document.getElementById('opt-color-on');
        if (opt) opt.checked = state.colorOn;
        syncPracticeUI();
        if (currentItem) renderQuestion();
        showToast(state.colorOn ? '五色著色已開啟' : '五色著色已關閉，大字變返單色', 'ok');
      });
      document.getElementById('phrase-random-btn').addEventListener('click', () => {
        state.practiceType = 'phrase';
        state.phraseCat = 'all';
        saveState();
        syncPracticeUI();
        pickNextQuestion();
      });

      // 偏好開關初始化
      document.getElementById('opt-sucheng').checked = !!state.sucheng;
document.getElementById('opt-color-on').checked = state.colorOn !== false;
      document.getElementById('opt-show-keyboard').checked = state.showKeyboard !== false;
      document.getElementById('opt-sound').checked = state.sound !== false;

      document.getElementById('opt-sucheng').addEventListener('change', (e) => { state.sucheng = e.target.checked; saveState(); if (currentItem) renderQuestion(); });
      document.getElementById('opt-color-on').addEventListener('change', (e) => { state.colorOn = e.target.checked; saveState(); syncPracticeUI(); if (currentItem) renderQuestion(); });
document.getElementById('opt-show-keyboard').addEventListener('change', (e) => { state.showKeyboard = e.target.checked; saveState(); if (currentItem) renderQuestion(); });
      document.getElementById('opt-sound').addEventListener('change', (e) => { state.sound = e.target.checked; saveState(); });

      document.getElementById('clear-wrong-btn').addEventListener('click', () => {
        if (Object.keys(state.wrongMap).length === 0) { showToast('錯題本已經係空', 'info'); return; }
if (confirm('確定清空全部錯題紀錄？（統計分數、收藏、自訂字庫會保留）')) {
          state.wrongMap = {};
          state.wrongHistory = {};
          saveState();
          updateStatsUI();
          renderNotebook();
          showToast('已清空錯題紀錄', 'ok');
        }
      });

      document.getElementById('export-backup-btn').addEventListener('click', exportBackup);
      document.getElementById('import-backup-btn').addEventListener('click', () => document.getElementById('backup-file').click());
      document.getElementById('backup-file').addEventListener('change', importBackup);
document.getElementById('dict-search').addEventListener('input', renderDict);

      document.querySelectorAll('.nb-tab').forEach(btn => {
        btn.addEventListener('click', () => {
          const sub = btn.dataset.sub;
          ['wrong', 'fav', 'custom'].forEach(p => {
            document.getElementById(`nb-panel-${p}`).classList.toggle('hidden', p !== sub);
          });
          document.querySelectorAll('.nb-tab').forEach(b => {
b.className = b === btn
              ? 'nb-tab flex-1 py-2 rounded-xl text-xs font-semibold whitespace-nowrap bg-slate-900 text-white dark:bg-white dark:text-slate-900 transition'
              : 'nb-tab flex-1 py-2 rounded-xl text-xs font-semibold whitespace-nowrap text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition';
          });
        });
      });

      document.getElementById('practice-wrong-btn').addEventListener('click', () => {
        state.practiceType = 'char';
        state.level = 'wrong';
        saveState();
        syncLevelButtons();
switchTab('practice');
        pickNextQuestion();
      });

      document.getElementById('add-custom-btn').addEventListener('click', () => {
        const c = document.getElementById('custom-char').value.trim();
        const k = document.getElementById('custom-code').value.trim().toUpperCase().replace(/[^A-Z]/g, '');
        const l = document.getElementById('custom-level').value;
        const note = document.getElementById('custom-note').value.trim();
const msg = document.getElementById('custom-msg');

        if (!c || !k || [...c].length !== 1) {
          msg.textContent = '請輸入一個中文字與英文倉頡碼';
          msg.className = 'text-xs font-medium text-rose-500';
          return;
        }
        if (!/^[A-Z]{1,5}$/.test(k)) {
          msg.textContent = '倉頡碼須為 1–5 個英文字母';
          msg.className = 'text-xs font-medium text-rose-500';
          return;
        }

        // 重複檢查：內建字庫或自訂字庫已有同一字時，先確認是否覆蓋
        const existing = getAllDict().find(it => it.c === c);
        if (existing) {
          const ok = confirm(`「${c}」已存在（現有碼：${existing.k}），是否覆蓋為 ${k}？`);
if (!ok) return;
          const ci = state.customDict.findIndex(it => it.c === c);
          if (ci >= 0) state.customDict[ci] = { c, k, l, note };
          else state.customDict.unshift({ c, k, l, note });
        } else {
          state.customDict.unshift({ c, k, l, note });
        }
        saveState();
        updateStatsUI();
        renderNotebook();
        document.getElementById('custom-char').value = '';
document.getElementById('custom-code').value = '';
        document.getElementById('custom-note').value = '';
        msg.textContent = `已新增「${c}」(${k})`;
        msg.className = 'text-xs font-medium text-emerald-600 dark:text-emerald-400';
      });

      document.getElementById('opt-auto-next').addEventListener('change', (e) => {
        state.autoNext = e.target.checked;
        saveState();
      });
      document.getElementById('opt-auto-check').addEventListener('change', (e) => {
        state.autoCheck = e.target.checked;
        saveState();
      });
const modal = document.getElementById('confirm-modal');
      document.getElementById('reset-stats-btn').addEventListener('click', () => modal.classList.remove('hidden'));
      document.getElementById('modal-cancel').addEventListener('click', () => modal.classList.add('hidden'));
      document.getElementById('modal-ok').addEventListener('click', () => {
        state.stats = {
          date: todayStr(),
          todayCount: 0,
          totalAttempts: 0,
          totalCorrect: 0,
          streak: 0,
          bestStreak: 0,
          totalTimeMs: 0,
          peekCount: 0
        };
        state.wrongMap = {};
        state.wrongHistory = {};
        saveState();
        updateStatsUI();
        modal.classList.add('hidden');
      });

      // 電腦實體鍵盤：練碼模式全頁接收 A–Z；Windows 實打模式交畀系統輸入法處理
      document.addEventListener('keydown', (e) => {
        if (e.key === 'Escape') {
          const radicalModal = document.getElementById('radical-modal');
          const confirmModal = document.getElementById('confirm-modal');
          if (!radicalModal.classList.contains('hidden')) { closeRadicalModal(); return; }
          if (!confirmModal.classList.contains('hidden')) { confirmModal.classList.add('hidden'); return; }
        }
        if (e.ctrlKey || e.metaKey || e.altKey) return;
        if (document.getElementById('tab-practice').classList.contains('hidden')) return;
        if (!document.getElementById('radical-modal').classList.contains('hidden')) return;
        if (!document.getElementById('report-modal').classList.contains('hidden')) return;
        if (!document.getElementById('confirm-modal').classList.contains('hidden')) return;
        const target = e.target;
        const inOtherField = target && target.id !== 'cj-input' && (target.tagName === 'INPUT' || target.tagName === 'SELECT' || target.tagName === 'TEXTAREA');
        if (inOtherField) return;
        const inpEl = document.getElementById('cj-input');
        if (state.inputMode === 'ime') {
          if (e.key === 'Enter' && !e.isComposing && !imeComposing && document.activeElement === inpEl) {
            e.preventDefault();
            handleSubmit();
          }
          return;
        }
        if (e.isComposing || imeComposing) return;
        if (/^[a-zA-Z]$/.test(e.key)) {
          e.preventDefault();
          const key = e.key.toUpperCase();
          flashVirtualKey(key);
          appendCodeLetter(key);
        } else if (e.key === 'Backspace') {
          e.preventDefault();
          flashVirtualKey('BACKSPACE');
          inpEl.value = inpEl.value.slice(0, -1);
          onInputChanged();
        } else if (e.key === ' ' || e.key === 'Enter') {
          e.preventDefault();
          flashVirtualKey(e.key === ' ' ? 'SPACE' : 'ENTER');
          handleSubmit();
        } else if (e.key === 'Escape') {
          e.preventDefault();
          inpEl.value = '';
          onInputChanged();
        }
      });

      // 手機軟鍵盤彈起時，動態縮減 main 底部留白，避免輸入框被固定導航列覆蓋
      const mainEl = document.querySelector('main');
      if (window.visualViewport) {
        const onVpResize = () => {
          const navH = 64;
          const kbReserve = 88; // 預留虛擬鍵盤最後一列，避免被固定導航列遮蓋
          const kbHidden = window.innerHeight - window.visualViewport.height;
          mainEl.style.paddingBottom = (navH + kbReserve + Math.max(0, kbHidden)) + 'px';
        };
        window.visualViewport.addEventListener('resize', onVpResize);
        window.visualViewport.addEventListener('scroll', onVpResize);
        onVpResize();
      }

      pickNextQuestion();
      if (state.mode === 'timed' || state.mode === 'quiz') setMode(state.mode);
    });
  })();
  </script>
</body>
</html>