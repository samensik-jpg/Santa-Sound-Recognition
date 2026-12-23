# Santa-Sound-Recognition
Sound recognition

Gemini
New chat
Library
Images
Scheduled
Customize

More
New notebook
Grade 5.1
Grade 4 AL
Family Identification and Literacy Assessment Checklist
All notebooks
Fix Gift Sounds
December 2026 Salary Advancement
Santa's Volcanic Rush
POYA Antibacterial Sprays
Pinoy Sanata Backronyms
Jiali Post Office Hours
Correcting Grammar Question
Death of a Unicorn Summary
"No Peeking" Translation
Duty After School Plot Summary
Branch • Elf Spy Game
Sunny Cafe Game
Lowkey Christmas Wishes
Banana Price Calculation
School 2015 Twin Switch
Rescheduling Makeup Class
Elf Spy Game
Flight Booking Message
Marvel Taiwan Release Dates
Kaohsiung Coach Men's Sale
Treating Scalp Dandruff
Taiwan's Medication Pouches
Identifying Clinic Medication
Jiali Clinic Options
Rest and Recovery
Sick Leave Draft
Managing Nighttime Cough
High-Resolution Worksheet Generation
Long K-Drama Recommendations
Medical Doctor Togas
Lazy Twins
Conversation with Gemini
can you fix the code for the part where gift are shaken and then theres no sound, can you fix that part and add the sound of the hidden letters

I have updated Santas Phonics Sound Recognition.html to fix the silent shaking bug and add the hidden letter sounds:

More reliable speech & sound playback: Replaced the immediate speechSynthesis.cancel() + fire-and-forget utterance pattern with a GC-safe utterance reference, a brief post-cancel delay, a keep-alive timer for stalled browser speech queues, and a Web Audio musical cue (playLetterSoundCue) if speech synthesis is unavailable or blocked.

Hidden letter sound when shaking gifts (Step 1): Added a 🔔 Shake preview button on unopened gifts and triggered the gift's shake animation + jingle + hidden letter phonics sound when tapping or shaking a gift before it opens.

Bag shake sound feedback (Step 3): Updated shakeAndSpeakSingleBag to play both the jingle and the letter cue alongside phonicText, and show a 🔊 Shaking... status label while the bag shakes.

HTML icon
Santas Phonics Sound Recognition
 HTML 






Gemini is AI and can make mistakes.

Analyzing
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Santa's Phonics Gift Hunt - Grade 2 Letter & Sound Game</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Nunito:wght@700;800;900&display=swap" rel="stylesheet" />

  <style>
    /* ============================================================
       BASE & WINTER WORKSHOP THEME STYLES
       ============================================================ */
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      margin: 0;
      padding: 0;
      width: 100vw;
      height: 100vh;
      overflow: hidden;
      font-family: 'Nunito', sans-serif;
      background: radial-gradient(circle at 50% 20%, #1e3a8a 0%, #0f172a 68%, #090d16 100%);
      color: #ffffff;
    }

    .font-display {
      font-family: 'Fredoka', sans-serif;
    }

    /* Soft Falling Snow Canvas */
    #snow-canvas, #confetti-canvas {
      position: fixed;
      inset: 0;
      pointer-events: none;
    }

    #snow-canvas {
      z-index: 1;
    }

    #confetti-canvas {
      z-index: 60;
    }

    /* Twinkling Festive String Lights along top */
    .light-bulb {
      width: 14px;
      height: 20px;
      border-radius: 50% 50% 50% 50% / 35% 35% 65% 65%;
      animation: twinkleBulb 1.8s infinite alternate;
    }

    @keyframes twinkleBulb {
      0% { opacity: 0.45; transform: scale(0.92); filter: brightness(0.8); }
      100% { opacity: 1; transform: scale(1.08); filter: brightness(1.3); }
    }

    /* Tactile 3D Whiteboard Buttons */
    .btn-3d {
      transition: transform 0.12s cubic-bezier(0.34, 1.56, 0.64, 1), filter 0.12s ease;
      cursor: pointer;
    }

    .btn-3d:hover {
      transform: translateY(-2px);
      filter: brightness(1.05);
    }

    .btn-3d:active {
      transform: translateY(3px) scale(0.97);
    }

    /* ============================================================
       GIFT BOX TILES (STEP 1)
       ============================================================ */
    .gift-tile {
      background: linear-gradient(180deg, rgba(255, 255, 255, 0.96) 0%, rgba(239, 246, 255, 0.94) 100%);
      border: 4px solid #60a5fa;
      border-radius: 26px;
      box-shadow: 0 8px 0 #1d4ed8, 0 14px 24px rgba(0, 0, 0, 0.35);
      transition: transform 0.18s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.18s ease, border-color 0.18s ease;
      cursor: pointer;
      position: relative;
      overflow: hidden;
    }

    .gift-tile:hover:not(.gift-opened) {
      transform: translateY(-6px) scale(1.04) rotate(-1deg);
      border-color: #facc15;
      box-shadow: 0 12px 0 #ca8a04, 0 18px 28px rgba(0, 0, 0, 0.45);
    }

    .gift-tile:active:not(.gift-opened) {
      transform: translateY(4px) scale(0.96);
    }

    .gift-tile.gift-opened {
      background: linear-gradient(180deg, rgba(209, 250, 229, 0.9) 0%, rgba(167, 243, 208, 0.85) 100%);
      border-color: #10b981;
      box-shadow: 0 5px 0 #047857;
      opacity: 0.86;
    }

    .gift-tile.gift-shaking img {
      animation: giftShakeSound 0.14s ease-in-out infinite alternate;
    }

    @keyframes giftShakeSound {
      0% { transform: rotate(-10deg) scale(1.05) translateY(-2px); }
      50% { transform: rotate(0deg) scale(1.1) translateY(-6px); }
      100% { transform: rotate(10deg) scale(1.05) translateY(-2px); }
    }

    /* Gift Burst Pop-Up Overlay (Step 2) */
    @keyframes letterPopBurst {
      0% {
        transform: scale(0.15) rotate(-18deg);
        opacity: 0;
      }
      65% {
        transform: scale(1.15) rotate(4deg);
        opacity: 1;
      }
      100% {
        transform: scale(1) rotate(0deg);
        opacity: 1;
      }
    }

    .animate-letter-pop {
      animation: letterPopBurst 0.55s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
    }

    /* ============================================================
       SANTA'S BAGS STAGE & SHAKE ANIMATIONS (STEP 3 & 4)
       ============================================================ */
    .santa-bag-card {
      background: linear-gradient(180deg, rgba(255, 255, 255, 0.14) 0%, rgba(255, 255, 255, 0.06) 100%);
      border: 4px solid rgba(255, 255, 255, 0.28);
      border-radius: 30px;
      backdrop-filter: blur(6px);
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.35);
      transition: transform 0.25s cubic-bezier(0.34, 1.56, 0.64, 1),
                  border-color 0.25s ease,
                  box-shadow 0.25s ease,
                  background 0.25s ease;
      cursor: pointer;
      position: relative;
    }

    .santa-bag-card:hover {
      transform: translateY(-6px) scale(1.03);
      border-color: #fde047;
      box-shadow: 0 16px 34px rgba(250, 204, 21, 0.35);
    }

    /* Active Shaking Bag producing a Phonics Sound */
    .santa-bag-card.bag-speaking {
      border-color: #facc15 !important;
      background: radial-gradient(circle, rgba(250, 204, 21, 0.38) 0%, rgba(239, 68, 68, 0.25) 100%) !important;
      box-shadow: 0 0 0 6px rgba(250, 204, 21, 0.45), 0 18px 40px rgba(250, 204, 21, 0.55) !important;
      transform: scale(1.09) !important;
      z-index: 20;
    }

    .santa-bag-card.bag-speaking .santa-bag-img {
      animation: bagShakeSound 0.16s ease-in-out infinite alternate;
    }

    @keyframes bagShakeSound {
      0% { transform: rotate(-9deg) scale(1.04) translateY(-3px); }
      50% { transform: rotate(0deg) scale(1.08) translateY(-8px); }
      100% { transform: rotate(9deg) scale(1.04) translateY(-3px); }
    }

    /* Gentle Wrong Guess Wobble */
    .santa-bag-card.bag-wrong {
      border-color: #fb7185 !important;
      animation: wrongWobble 0.45s ease-in-out;
    }

    @keyframes wrongWobble {
      0%, 100% { transform: translateX(0); }
      20% { transform: translateX(-12px) rotate(-3deg); }
      40% { transform: translateX(12px) rotate(3deg); }
      60% { transform: translateX(-8px); }
      80% { transform: translateX(8px); }
    }

    /* Winning Correct Bag Reveal */
    .santa-bag-card.bag-correct {
      border-color: #34d399 !important;
      background: radial-gradient(circle, rgba(52, 211, 153, 0.42) 0%, rgba(16, 185, 129, 0.2) 100%) !important;
      box-shadow: 0 0 0 8px rgba(52, 211, 153, 0.45), 0 20px 45px rgba(16, 185, 129, 0.6) !important;
      transform: scale(1.08);
    }

    /* Trophy Pop Animation */
    @keyframes trophyFlyPop {
      0% { transform: scale(0.2) rotate(-25deg); opacity: 0; }
      60% { transform: scale(1.25) rotate(8deg); opacity: 1; }
      100% { transform: scale(1) rotate(0deg); opacity: 1; }
    }

    .trophy-pop {
      animation: trophyFlyPop 0.65s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
    }
  </style>
</head>
<body class="flex flex-col justify-between">

  <!-- Background Snow & Foreground Confetti Canvases -->
  <canvas id="snow-canvas"></canvas>
  <canvas id="confetti-canvas"></canvas>

  <!-- ============================================================
       TOP TEACHER & CLASSROOM CONTROL BAR
       ============================================================ -->
  <header class="relative z-30 bg-slate-900/85 backdrop-blur-md border-b-2 border-amber-300/40 px-3 py-2 sm:px-5 sm:py-2.5 shadow-xl">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">

      <!-- Title & Trophy Counter -->
      <div class="flex items-center gap-2 sm:gap-3">
        <button id="btn-back-to-gifts" class="btn-3d bg-gradient-to-r from-red-500 to-rose-600 text-white font-display font-bold px-3.5 py-1.5 rounded-2xl border-2 border-amber-200 shadow flex items-center gap-2 text-base sm:text-lg" title="Return to Gift Boxes">
          <span>🎅</span>
          <span>Santa's Phonics</span>
        </button>

        <!-- Trophy Counter Badge -->
        <div class="bg-amber-400 text-amber-950 font-display font-bold px-3.5 py-1.5 rounded-2xl border-2 border-white shadow flex items-center gap-2 text-base sm:text-xl">
          <span class="text-xl sm:text-2xl">🏆</span>
          <span id="trophy-count">0</span>
          <button id="btn-reset-trophies" class="ml-1 text-xs bg-amber-200 hover:bg-amber-100 text-amber-900 px-2 py-0.5 rounded-lg font-extrabold">
            Reset
          </button>
        </div>
      </div>

      <!-- Teacher Controls: Bag Count (+/-), Letter Case Mode, Letter Pool -->
      <div class="flex flex-wrap items-center gap-1.5 sm:gap-2.5">

        <!-- Add / Remove Santa's Bags Control -->
        <div class="bg-slate-800/95 border-2 border-red-400/70 rounded-2xl px-2.5 py-1 flex items-center gap-2 shadow">
          <span class="text-xs sm:text-sm font-extrabold text-amber-200 flex items-center gap-1">
            <span>🎒</span>
            <span class="hidden sm:inline">Santa Bags:</span>
          </span>
          <button id="btn-bags-minus" class="btn-3d w-7 h-7 sm:w-8 sm:h-8 rounded-xl bg-rose-500 hover:bg-rose-400 text-white font-black text-lg flex items-center justify-center border border-white/60" title="Fewer Bags">
            −
          </button>
          <span id="bag-count-display" class="font-display font-bold text-lg sm:text-xl text-white min-w-[22px] text-center">
            3
          </span>
          <button id="btn-bags-plus" class="btn-3d w-7 h-7 sm:w-8 sm:h-8 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-white font-black text-lg flex items-center justify-center border border-white/60" title="Add More Santa Bags">
            +
          </button>
        </div>

        <!-- Letter Case Toggle (Aa / A / a) -->
        <button id="btn-case-mode" class="btn-3d bg-sky-500 hover:bg-sky-400 text-white font-bold text-xs sm:text-sm px-3 py-1.5 rounded-xl border-2 border-white/80 shadow">
          🔤 Case: Aa
        </button>

        <!-- Letter Group Filter -->
        <select id="select-letter-group" class="bg-indigo-600 text-white font-bold text-xs sm:text-sm px-2.5 py-1.5 rounded-xl border-2 border-white/80 shadow cursor-pointer focus:outline-none">
          <option value="ALL">📚 All Letters (A–Z)</option>
          <option value="A-G">🅰️ Group 1 (A–G)</option>
          <option value="H-N">🅷 Group 2 (H–N)</option>
          <option value="O-U">🅾️ Group 3 (O–U)</option>
          <option value="V-Z">🆅 Group 4 (V–Z)</option>
          <option value="VOWELS">⭐ Vowels (A E I O U)</option>
        </select>

        <!-- New Set of Gifts Button -->
        <button id="btn-new-gifts" class="btn-3d bg-emerald-500 hover:bg-emerald-400 text-white font-bold text-xs sm:text-sm px-3 py-1.5 rounded-xl border-2 border-white/80 shadow">
          🎁 New Gifts
        </button>

        <!-- Sound Toggle -->
        <button id="btn-sound-toggle" class="btn-3d bg-amber-500 hover:bg-amber-400 text-white font-bold text-xs sm:text-sm px-3 py-1.5 rounded-xl border-2 border-white/80 shadow">
          🔊
        </button>
      </div>
    </div>

    <!-- Decorative Twinkling String Lights -->
    <div class="hidden md:flex justify-around items-center max-w-6xl mx-auto pt-1.5 pointer-events-none">
      <span class="light-bulb bg-red-400 shadow-[0_0_10px_#f87171]" style="animation-delay:0s"></span>
      <span class="light-bulb bg-amber-300 shadow-[0_0_10px_#fcd34d]" style="animation-delay:0.3s"></span>
      <span class="light-bulb bg-emerald-400 shadow-[0_0_10px_#34d399]" style="animation-delay:0.6s"></span>
      <span class="light-bulb bg-sky-400 shadow-[0_0_10px_#38bdf8]" style="animation-delay:0.9s"></span>
      <span class="light-bulb bg-pink-400 shadow-[0_0_10px_#f472b6]" style="animation-delay:1.2s"></span>
      <span class="light-bulb bg-amber-300 shadow-[0_0_10px_#fcd34d]" style="animation-delay:0.2s"></span>
      <span class="light-bulb bg-red-400 shadow-[0_0_10px_#f87171]" style="animation-delay:0.5s"></span>
      <span class="light-bulb bg-emerald-400 shadow-[0_0_10px_#34d399]" style="animation-delay:0.8s"></span>
      <span class="light-bulb bg-sky-400 shadow-[0_0_10px_#38bdf8]" style="animation-delay:1.1s"></span>
      <span class="light-bulb bg-pink-400 shadow-[0_0_10px_#f472b6]" style="animation-delay:1.4s"></span>
    </div>
  </header>

  <!-- ============================================================
       MAIN INTERACTIVE STAGE
       ============================================================ -->
  <main class="relative z-10 flex-1 w-full max-w-7xl mx-auto px-3 py-3 sm:px-6 sm:py-4 flex flex-col justify-center overflow-hidden">

    <!-- 1. GIFT SELECTION SCREEN (STEP 1) -->
    <section id="screen-gift-grid" class="w-full h-full flex flex-col items-center justify-center">
      <div class="text-center mb-3 sm:mb-4">
        <div class="inline-flex items-center gap-2 bg-amber-400 text-amber-950 font-extrabold text-xs sm:text-sm px-3.5 py-1 rounded-full shadow mb-1">
          <span>STEP 1 • PICK A MYSTERY GIFT</span>
        </div>
        <h1 class="font-display font-bold text-2xl sm:text-4xl lg:text-5xl text-white drop-shadow-[0_4px_10px_rgba(0,0,0,0.5)]">
          🎁 Tap a Gift Box to Open Your Letter!
        </h1>
        <p class="text-sky-200 font-bold text-sm sm:text-lg mt-0.5">
          選一個禮物盒，打開看看裡面是什麼字母！
        </p>
      </div>

      <!-- 10 Gift Tiles Grid (2 rows x 5 cols on desktop/board) -->
      <div id="gift-grid-container" class="w-full grid grid-cols-2 sm:grid-cols-5 gap-3 sm:gap-4 max-h-[68vh] overflow-y-auto p-2">
        <!-- Gift tiles dynamically generated via JS -->
      </div>
    </section>

    <!-- 2. CENTER POP-UP BURST MODAL WHEN GIFT OPENS (STEP 2) -->
    <div id="gift-burst-overlay" class="hidden fixed inset-0 z-40 bg-slate-950/75 backdrop-blur-sm flex flex-col items-center justify-center p-4">
      <div class="animate-letter-pop bg-gradient-to-b from-amber-50 to-white border-8 border-amber-400 rounded-[40px] px-10 py-8 sm:px-16 sm:py-12 shadow-[0_0_60px_rgba(251,191,36,0.75)] text-center max-w-md w-full">
        <div class="text-sm sm:text-base font-black uppercase tracking-widest text-rose-500 mb-2">
          ✨ You Found Letter ✨
        </div>
        <div id="burst-letter-display" class="font-display font-bold text-8xl sm:text-9xl text-slate-900 leading-none my-2 drop-shadow">
          Aa
        </div>
        <div class="mt-3 text-base sm:text-xl font-extrabold text-sky-700">
          Listen carefully to Santa's bags!
        </div>
      </div>
    </div>

    <!-- 3. SANTA'S BAGS LISTENING & MATCHING STAGE (STEP 3 & 4) -->
    <section id="screen-bags-stage" class="hidden w-full h-full flex flex-col lg:flex-row items-center justify-between gap-4 sm:gap-6">

      <!-- LEFT SIDE PANEL: Docked Target Letter Card -->
      <aside class="w-full lg:w-72 xl:w-80 shrink-0 bg-gradient-to-b from-white to-sky-50 text-slate-900 rounded-[32px] border-4 border-amber-400 shadow-2xl p-4 sm:p-5 flex flex-row lg:flex-col items-center justify-between lg:justify-center text-center gap-3">
        <div class="flex flex-col items-center">
          <span class="bg-rose-500 text-white font-extrabold text-xs sm:text-sm px-3 py-0.5 rounded-full shadow">
            🎯 TARGET LETTER
          </span>
          <div id="side-target-letter" class="font-display font-bold text-6xl sm:text-7xl lg:text-8xl text-slate-900 leading-tight my-1 sm:my-2">
            Aa
          </div>
          <div id="side-target-hint" class="text-xs sm:text-sm font-extrabold text-slate-500">
            Find the matching sound!
          </div>
        </div>

        <div class="flex flex-col gap-2 w-auto lg:w-full">
          <!-- Hear Letter Name Button -->
          <button id="btn-hear-letter-name" class="btn-3d bg-sky-500 hover:bg-sky-400 text-white font-display font-bold text-sm sm:text-base px-4 py-2.5 rounded-2xl border-2 border-sky-200 shadow flex items-center justify-center gap-2">
            <span>🔤</span>
            <span>Letter Name</span>
          </button>

          <!-- Replay All Bags Button -->
          <button id="btn-replay-all-bags" class="btn-3d bg-amber-400 hover:bg-amber-300 text-amber-950 font-display font-bold text-sm sm:text-base px-4 py-2.5 rounded-2xl border-2 border-white shadow flex items-center justify-center gap-2">
            <span>🔊</span>
            <span>Shake Bags Again</span>
          </button>
        </div>
      </aside>

      <!-- RIGHT MAIN STAGE: Santa's Bags Row + Feedback & Next Action -->
      <div class="flex-1 w-full h-full flex flex-col items-center justify-between py-1">

        <!-- Instruction / Status Banner -->
        <div id="stage-status-banner" class="bg-slate-900/85 border-2 border-amber-300/70 text-amber-100 font-display font-bold text-lg sm:text-2xl px-6 py-2 rounded-full shadow-lg text-center">
          🎅 Watch and listen to Santa's bags one by one!
        </div>

        <!-- Dynamic Grid/Flex Container of Santa's Bags -->
        <div id="santa-bags-container" class="w-full flex-1 flex flex-wrap items-center justify-center gap-3 sm:gap-5 my-2 px-2">
          <!-- Santa bags injected dynamically based on bagCount (2 to 6) -->
        </div>

        <!-- Bottom Action & Trophy Celebration Bar -->
        <div class="w-full min-h-[76px] flex flex-wrap items-center justify-center gap-3">
          <button id="btn-choose-another-gift" class="btn-3d bg-slate-700/90 hover:bg-slate-600 text-white font-display font-bold text-base sm:text-lg px-5 py-3 rounded-2xl border-2 border-white/50 shadow flex items-center gap-2">
            <span>⬅️</span>
            <span>Back to Gifts</span>
          </button>

          <button id="btn-next-gift" class="hidden btn-3d bg-gradient-to-r from-emerald-400 to-green-600 text-white font-display font-bold text-xl sm:text-2xl px-8 py-3.5 rounded-3xl border-4 border-white shadow-[0_6px_0_#065f46,0_12px_24px_rgba(0,0,0,0.4)] flex items-center gap-2.5">
            <span>🎁</span>
            <span>Pick Next Gift!</span>
          </button>
        </div>
      </div>

    </section>

  </main>

  <!-- ============================================================
       TROPHY SHELF FOOTER
       ============================================================ -->
  <footer class="relative z-20 bg-slate-950/85 border-t-2 border-amber-400/30 px-4 py-1.5 flex items-center justify-between gap-3">
    <div class="text-xs sm:text-sm font-extrabold text-amber-300 flex items-center gap-1.5 shrink-0">
      <span>🏆</span>
      <span>Class Trophy Shelf:</span>
    </div>
    <div id="trophy-shelf-icons" class="flex-1 flex items-center gap-1.5 overflow-x-auto py-0.5 text-xl sm:text-2xl">
      <span class="text-xs text-slate-400 italic">Open a gift and find the matching Santa bag to win a trophy!</span>
    </div>
  </footer>

  <!-- ============================================================
       JAVASCRIPT PHONICS ENGINE, ANIMATIONS & GAME LOGIC
       ============================================================ -->
  <script>
    (() => {
      /* ------------------------------------------------------------
         1. COMPLETE A-Z PHONICS DATA (Authentic Short Sounds + Words)
         ------------------------------------------------------------ */
      const PHONICS_ALPHABET = [
        { upper: 'A', lower: 'a', phonicText: 'ah, ah, ah', ipa: '/æ/', word: 'Apple', emoji: '🍎', zh: '蘋果' },
        { upper: 'B', lower: 'b', phonicText: 'buh, buh, buh', ipa: '/b/', word: 'Bear', emoji: '🐻', zh: '熊' },
        { upper: 'C', lower: 'c', phonicText: 'kuh, kuh, kuh', ipa: '/k/', word: 'Cat', emoji: '🐱', zh: '貓' },
        { upper: 'D', lower: 'd', phonicText: 'duh, duh, duh', ipa: '/d/', word: 'Dog', emoji: '🐶', zh: '狗' },
        { upper: 'E', lower: 'e', phonicText: 'eh, eh, eh', ipa: '/ɛ/', word: 'Elephant', emoji: '🐘', zh: '大象' },
        { upper: 'F', lower: 'f', phonicText: 'fff, fff, fff', ipa: '/f/', word: 'Fish', emoji: '🐟', zh: '魚' },
        { upper: 'G', lower: 'g', phonicText: 'guh, guh, guh', ipa: '/g/', word: 'Gorilla', emoji: '🦍', zh: '大猩猩' },
        { upper: 'H', lower: 'h', phonicText: 'huh, huh, huh', ipa: '/h/', word: 'Hat', emoji: '🎩', zh: '帽子' },
        { upper: 'I', lower: 'i', phonicText: 'ih, ih, ih', ipa: '/ɪ/', word: 'Igloo', emoji: '🧊', zh: '冰屋' },
        { upper: 'J', lower: 'j', phonicText: 'juh, juh, juh', ipa: '/dʒ/', word: 'Juice', emoji: '🧃', zh: '果汁' },
        { upper: 'K', lower: 'k', phonicText: 'kuh, kuh, kuh', ipa: '/k/', word: 'Kite', emoji: '🪁', zh: '風箏' },
        { upper: 'L', lower: 'l', phonicText: 'lll, lll, lll', ipa: '/l/', word: 'Lion', emoji: '🦁', zh: '獅子' },
        { upper: 'M', lower: 'm', phonicText: 'mmm, mmm, mmm', ipa: '/m/', word: 'Monkey', emoji: '🐵', zh: '猴子' },
        { upper: 'N', lower: 'n', phonicText: 'nnn, nnn, nnn', ipa: '/n/', word: 'Nose', emoji: '👃', zh: '鼻子' },
        { upper: 'O', lower: 'o', phonicText: 'aw, aw, aw', ipa: '/ɑ/', word: 'Octopus', emoji: '🐙', zh: '章魚' },
        { upper: 'P', lower: 'p', phonicText: 'puh, puh, puh', ipa: '/p/', word: 'Pig', emoji: '🐷', zh: '豬' },
        { upper: 'Q', lower: 'q', phonicText: 'kwuh, kwuh, kwuh', ipa: '/kw/', word: 'Queen', emoji: '👑', zh: '皇后' },
        { upper: 'R', lower: 'r', phonicText: 'rrr, rrr, rrr', ipa: '/r/', word: 'Rabbit', emoji: '🐰', zh: '兔子' },
        { upper: 'S', lower: 's', phonicText: 'sss, sss, sss', ipa: '/s/', word: 'Sun', emoji: '☀️', zh: '太陽' },
        { upper: 'T', lower: 't', phonicText: 'tuh, tuh, tuh', ipa: '/t/', word: 'Tiger', emoji: '🐯', zh: '老虎' },
        { upper: 'U', lower: 'u', phonicText: 'uh, uh, uh', ipa: '/ʌ/', word: 'Umbrella', emoji: '☂️', zh: '雨傘' },
        { upper: 'V', lower: 'v', phonicText: 'vvv, vvv, vvv', ipa: '/v/', word: 'Violin', emoji: '🎻', zh: '小提琴' },
        { upper: 'W', lower: 'w', phonicText: 'wuh, wuh, wuh', ipa: '/w/', word: 'Whale', emoji: '🐳', zh: '鯨魚' },
        { upper: 'X', lower: 'x', phonicText: 'ks, ks, ks', ipa: '/ks/', word: 'Box', emoji: '📦', zh: '盒子' },
        { upper: 'Y', lower: 'y', phonicText: 'yuh, yuh, yuh', ipa: '/j/', word: 'Yo-yo', emoji: '🪀', zh: '溜溜球' },
        { upper: 'Z', lower: 'z', phonicText: 'zzz, zzz, zzz', ipa: '/z/', word: 'Zebra', emoji: '🦓', zh: '斑馬' }
      ];

      // Asset URLs with reliable fallbacks
      const GIFT_GIF_PRIMARY = 'https://cdn.pixabay.com/animation/2023/11/28/21/58/21-58-15-925_512.gif';
      const GIFT_GIF_SECONDARY = 'https://pixabay.com/gifs/gift-box-present-blue-ribbon-9234/';
      const SANTA_BAG_IMG = 'https://png.pngtree.com/png-vector/20231028/ourmid/pngtree-santa-claus-red-bag-with-gift-box-isolated-png-image_10350288.png';

      // SVG fallbacks if external URLs are offline
      const FALLBACK_GIFT_SVG = `data:image/svg+xml;utf8,${encodeURIComponent(`
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120">
          <rect x="20" y="45" width="80" height="65" rx="10" fill="#ef4444"/>
          <rect x="14" y="32" width="92" height="18" rx="6" fill="#dc2626"/>
          <rect x="52" y="32" width="16" height="78" fill="#3b82f6"/>
          <rect x="20" y="68" width="80" height="14" fill="#3b82f6"/>
          <path d="M60 32 C42 10, 22 24, 48 32 Z" fill="#60a5fa"/>
          <path d="M60 32 C78 10, 98 24, 72 32 Z" fill="#60a5fa"/>
        </svg>
      `)}`;

      const FALLBACK_SANTA_BAG_SVG = `data:image/svg+xml;utf8,${encodeURIComponent(`
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 160 180">
          <path d="M55 45 Q80 20 105 45 L135 145 Q138 168 80 168 Q22 168 25 145 Z" fill="#dc2626" stroke="#991b1b" stroke-width="4"/>
          <path d="M48 45 Q80 58 112 45" fill="none" stroke="#facc15" stroke-width="8" stroke-linecap="round"/>
          <path d="M52 42 L40 18 L68 32 L80 14 L92 32 L120 18 L108 42 Z" fill="#ef4444"/>
          <rect x="88" y="25" width="32" height="28" rx="4" fill="#22c55e" transform="rotate(15 104 39)"/>
          <rect x="101" y="25" width="6" height="28" fill="#facc15" transform="rotate(15 104 39)"/>
        </svg>
      `)}`;

      /* ------------------------------------------------------------
         2. GAME STATE
         ------------------------------------------------------------ */
      const state = {
        bagCount: 3,           // Default 3 Santa's bags (adjustable 2 to 6)
        caseMode: 'MIXED',     // 'MIXED' (Aa) | 'UPPER' (A) | 'LOWER' (a)
        letterGroup: 'ALL',    // 'ALL' | 'A-G' | 'H-N' | 'O-U' | 'V-Z' | 'VOWELS'
        soundEnabled: true,
        trophies: 0,
        giftTiles: [],         // Array of 10 gift objects { id, letterObj, opened }
        activeGiftIndex: null,
        targetLetter: null,
        bagOptions: [],        // Array of letter objects assigned to each Santa bag
        isPlayingSequence: false,
        roundSolved: false,
        timers: []
      };

      /* ------------------------------------------------------------
         3. DOM REFERENCES
         ------------------------------------------------------------ */
      const dom = {
        btnBackToGifts: document.getElementById('btn-back-to-gifts'),
        trophyCount: document.getElementById('trophy-count'),
        btnResetTrophies: document.getElementById('btn-reset-trophies'),
        btnBagsMinus: document.getElementById('btn-bags-minus'),
        bagCountDisplay: document.getElementById('bag-count-display'),
        btnBagsPlus: document.getElementById('btn-bags-plus'),
        btnCaseMode: document.getElementById('btn-case-mode'),
        selectLetterGroup: document.getElementById('select-letter-group'),
        btnNewGifts: document.getElementById('btn-new-gifts'),
        btnSoundToggle: document.getElementById('btn-sound-toggle'),
        screenGiftGrid: document.getElementById('screen-gift-grid'),
        giftGridContainer: document.getElementById('gift-grid-container'),
        giftBurstOverlay: document.getElementById('gift-burst-overlay'),
        burstLetterDisplay: document.getElementById('burst-letter-display'),
        screenBagsStage: document.getElementById('screen-bags-stage'),
        sideTargetLetter: document.getElementById('side-target-letter'),
        sideTargetHint: document.getElementById('side-target-hint'),
        btnHearLetterName: document.getElementById('btn-hear-letter-name'),
        btnReplayAllBags: document.getElementById('btn-replay-all-bags'),
        stageStatusBanner: document.getElementById('stage-status-banner'),
        santaBagsContainer: document.getElementById('santa-bags-container'),
        btnChooseAnotherGift: document.getElementById('btn-choose-another-gift'),
        btnNextGift: document.getElementById('btn-next-gift'),
        trophyShelfIcons: document.getElementById('trophy-shelf-icons'),
        snowCanvas: document.getElementById('snow-canvas'),
        confettiCanvas: document.getElementById('confetti-canvas')
      };

      /* ------------------------------------------------------------
         4. TIMER & AUDIO HELPERS
         ------------------------------------------------------------ */
      function schedule(fn, ms) {
        const id = setTimeout(fn, ms);
        state.timers.push(id);
        return id;
      }

      function clearTimers() {
        state.timers.forEach(id => clearTimeout(id));
        state.timers = [];
      }

      let audioCtx = null;

      function ensureAudio() {
        if (!audioCtx) {
          const Ctx = window.AudioContext || window.webkitAudioContext;
          if (Ctx) audioCtx = new Ctx();
        }
        if (audioCtx && audioCtx.state === 'suspended') {
          audioCtx.resume();
        }
      }

      function playTone(freq, type = 'sine', duration = 0.2, volume = 0.16, delay = 0) {
        if (!state.soundEnabled) return;
        try {
          ensureAudio();
          if (!audioCtx) return;
          const now = audioCtx.currentTime + delay;
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.type = type;
          osc.frequency.setValueAtTime(freq, now);
          gain.gain.setValueAtTime(0.001, now);
          gain.gain.exponentialRampToValueAtTime(volume, now + 0.02);
          gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.start(now);
          osc.stop(now + duration + 0.03);
        } catch (e) {}
      }

      const sfx = {
        giftUnwrap() {
          playTone(587.33, 'triangle', 0.16, 0.18, 0);
          playTone(783.99, 'triangle', 0.18, 0.18, 0.08);
          playTone(1046.5, 'sine', 0.35, 0.2, 0.16);
        },
        bagJingle() {
          playTone(1318.5, 'sine', 0.12, 0.11, 0);
          playTone(1567.98, 'sine', 0.16, 0.11, 0.06);
        },
        wrongBuzzer() {
          playTone(260, 'sawtooth', 0.18, 0.12, 0);
          playTone(210, 'sawtooth', 0.24, 0.12, 0.14);
        },
        trophyWin() {
          const notes = [523.25, 659.25, 783.99, 1046.5, 783.99, 1046.5];
          const times = [0, 0.1, 0.2, 0.32, 0.48, 0.62];
          notes.forEach((n, idx) => {
            playTone(n, 'triangle', idx === 5 ? 0.55 : 0.18, 0.22, times[idx]);
          });
        }
      };

      // Reliable TTS + Web Audio fallback for shaken gifts & hidden letter sounds
      let activeUtterance = null;
      let speechKeepAliveTimer = null;

      function getBestEnglishVoice() {
        if (!('speechSynthesis' in window)) return null;
        const voices = window.speechSynthesis.getVoices() || [];
        return (
          voices.find(v => v.lang && v.lang.toLowerCase().startsWith('en-us') && /google|natural|samantha|zira|aria|jenny/i.test(v.name)) ||
          voices.find(v => v.lang && v.lang.toLowerCase().startsWith('en')) ||
          voices[0] ||
          null
        );
      }

      function playLetterSoundCue(letterObj) {
        if (!state.soundEnabled || !letterObj) return;
        // Subtle musical chime per letter so even if TTS is muted/unavailable by OS, students hear a distinct sound
        const code = (letterObj.upper || 'A').charCodeAt(0) - 65;
        const scale = [523.25, 587.33, 659.25, 698.46, 783.99, 880.0, 987.77];
        const baseFreq = scale[Math.abs(code) % scale.length];
        playTone(baseFreq, 'sine', 0.14, 0.09, 0.04);
        playTone(baseFreq * 1.25, 'triangle', 0.16, 0.07, 0.15);
      }

      function speakText(text, rate = 0.88, pitch = 1.08, onDone = null, fallbackLetterObj = null) {
        if (!state.soundEnabled) {
          if (onDone) schedule(onDone, 700);
          return;
        }

        const hasTTS = ('speechSynthesis' in window) && typeof SpeechSynthesisUtterance !== 'undefined';
        if (!hasTTS) {
          if (fallbackLetterObj) playLetterSoundCue(fallbackLetterObj);
          if (onDone) schedule(onDone, 950);
          return;
        }

        let completed = false;
        let safetyTimer = null;
        const finish = () => {
          if (completed) return;
          completed = true;
          if (safetyTimer) clearTimeout(safetyTimer);
          if (onDone) onDone();
        };

        try {
          // Avoid calling cancel() right before speak() inside rapid sequences on some browsers
          if (window.speechSynthesis.speaking || window.speechSynthesis.pending) {
            window.speechSynthesis.cancel();
          }
          if (window.speechSynthesis.paused) {
            window.speechSynthesis.resume();
          }

          const utter = new SpeechSynthesisUtterance(text);
          activeUtterance = utter; // Prevent GC bug in Chromium/Safari
          utter.lang = 'en-US';
          utter.rate = rate;
          utter.pitch = pitch;
          utter.volume = 1.0;

          const voice = getBestEnglishVoice();
          if (voice) utter.voice = voice;

          let started = false;
          utter.onstart = () => {
            started = true;
          };
          utter.onend = () => {
            activeUtterance = null;
            finish();
          };
          utter.onerror = (ev) => {
            activeUtterance = null;
            if (ev && ev.error !== 'interrupted' && ev.error !== 'canceled' && fallbackLetterObj) {
              playLetterSoundCue(fallbackLetterObj);
            }
            finish();
          };

          // Small delay after cancel() fixes silent drops in Chrome/Edge
          schedule(() => {
            if (completed) return;
            try {
              window.speechSynthesis.speak(utter);
              // Kick paused/stalled queue
              if (speechKeepAliveTimer) clearInterval(speechKeepAliveTimer);
              speechKeepAliveTimer = setInterval(() => {
                if (!window.speechSynthesis.speaking) {
                  clearInterval(speechKeepAliveTimer);
                  speechKeepAliveTimer = null;
                  return;
                }
                window.speechSynthesis.pause();
                window.speechSynthesis.resume();
              }, 4000);
            } catch (err) {
              if (fallbackLetterObj) playLetterSoundCue(fallbackLetterObj);
              finish();
            }
          }, 60);

          // Fallback chime if TTS never starts (e.g., missing OS voice pack)
          schedule(() => {
            if (!completed && !started && fallbackLetterObj) {
              playLetterSoundCue(fallbackLetterObj);
            }
          }, 550);

          safetyTimer = schedule(finish, Math.max(1500, text.length * 110));
        } catch (e) {
          if (fallbackLetterObj) playLetterSoundCue(fallbackLetterObj);
          if (onDone) schedule(onDone, 950);
        }
      }

      if ('speechSynthesis' in window) {
        window.speechSynthesis.onvoiceschanged = () => window.speechSynthesis.getVoices();
      }

      /* ------------------------------------------------------------
         5. LETTER POOL & CASE FORMATTING HELPERS
         ------------------------------------------------------------ */
      function getFilteredAlphabet() {
        switch (state.letterGroup) {
          case 'A-G':
            return PHONICS_ALPHABET.slice(0, 7);
          case 'H-N':
            return PHONICS_ALPHABET.slice(7, 14);
          case 'O-U':
            return PHONICS_ALPHABET.slice(14, 21);
          case 'V-Z':
            return PHONICS_ALPHABET.slice(21, 26);
          case 'VOWELS':
            return PHONICS_ALPHABET.filter(l => ['A', 'E', 'I', 'O', 'U'].includes(l.upper));
          default:
            return PHONICS_ALPHABET;
        }
      }

      function formatLetterDisplay(letterObj) {
        if (state.caseMode === 'UPPER') return letterObj.upper;
        if (state.caseMode === 'LOWER') return letterObj.lower;
        return `${letterObj.upper}${letterObj.lower}`;
      }

      function shuffleArray(arr) {
        const copy = [...arr];
        for (let i = copy.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [copy[i], copy[j]] = [copy[j], copy[i]];
        }
        return copy;
      }

      /* ------------------------------------------------------------
         6. STEP 1: GENERATE & RENDER 10 DISGUISED GIFT TILES
         ------------------------------------------------------------ */
      function generateNewGiftBatch() {
        const pool = getFilteredAlphabet();
        const batch = [];
        let shuffledPool = shuffleArray(pool);

        for (let i = 0; i < 10; i++) {
          if (shuffledPool.length === 0) {
            shuffledPool = shuffleArray(pool);
          }
          batch.push({
            number: i + 1,
            letterObj: shuffledPool.pop(),
            opened: false
          });
        }

        state.giftTiles = batch;
        renderGiftGrid();
      }

      function renderGiftGrid() {
        dom.giftGridContainer.innerHTML = '';

        state.giftTiles.forEach((gift, index) => {
          const tile = document.createElement('button');
          tile.className = `gift-tile p-3 sm:p-4 flex flex-col items-center justify-between ${gift.opened ? 'gift-opened' : ''}`;

          const formatted = formatLetterDisplay(gift.letterObj);

          tile.innerHTML = `
            <div class="w-full flex items-center justify-between">
              <span class="bg-blue-600 text-white font-display font-bold text-sm sm:text-base w-8 h-8 rounded-full flex items-center justify-center shadow">
                ${gift.number}
              </span>
              <span class="text-xs font-extrabold px-2.5 py-0.5 rounded-full ${gift.opened ? 'bg-emerald-600 text-white' : 'bg-amber-200 text-amber-900'}">
                ${gift.opened ? '✅ Done' : '🎁 Tap'}
              </span>
            </div>

            <div class="my-1.5 w-24 h-24 sm:w-28 sm:h-28 flex items-center justify-center">
              ${
                gift.opened
                  ? `<div class="font-display font-bold text-5xl sm:text-6xl text-emerald-900">${formatted}</div>`
                  : `<img
                      src="${GIFT_GIF_PRIMARY}"
                      alt="Gift Box ${gift.number}"
                      class="w-full h-full object-contain drop-shadow-md"
                      onerror="if(this.src !== '${GIFT_GIF_SECONDARY}' && !this.dataset.triedSecondary){ this.dataset.triedSecondary='1'; this.src='${GIFT_GIF_SECONDARY}'; } else { this.src='${FALLBACK_GIFT_SVG}'; }"
                    />`
              }
            </div>

            <div class="font-display font-bold text-sm sm:text-base ${gift.opened ? 'text-emerald-800' : 'text-slate-700'}">
              ${gift.opened ? `${gift.letterObj.emoji} ${gift.letterObj.word}` : `Gift #${gift.number}`}
            </div>
          `;

          // Add subtle shake-preview button on unopened gifts to hear the hidden letter sound
          if (!gift.opened) {
            const badgeWrap = tile.querySelector('div.w-full');
            if (badgeWrap) {
              const shakeBtn = document.createElement('button');
              shakeBtn.type = 'button';
              shakeBtn.className = 'btn-shake-gift text-xs bg-amber-400 hover:bg-amber-300 text-amber-950 font-extrabold px-2 py-0.5 rounded-full border border-amber-600/30 shadow';
              shakeBtn.title = 'Shake gift to hear the hidden letter sound';
              shakeBtn.textContent = '🔔 Shake';
              shakeBtn.addEventListener('click', (e) => {
                e.stopPropagation();
                ensureAudio();
                tile.classList.add('gift-shaking');
                sfx.bagJingle();
                speakText(gift.letterObj.phonicText, 0.86, 1.08, () => {
                  tile.classList.remove('gift-shaking');
                }, gift.letterObj);
              });
              badgeWrap.appendChild(shakeBtn);
            }
          }

          tile.addEventListener('click', () => {
            ensureAudio();
            tile.classList.add('gift-shaking');
            sfx.bagJingle();
            speakText(gift.letterObj.phonicText, 0.86, 1.08, () => {
              tile.classList.remove('gift-shaking');
            }, gift.letterObj);
            schedule(() => {
              tile.classList.remove('gift-shaking');
              openGiftTile(index);
            }, 650);
          });

          dom.giftGridContainer.appendChild(tile);
        });
      }

      /* ------------------------------------------------------------
         7. STEP 2: OPEN GIFT -> POP UP LETTER -> DOCK TO SIDE
         ------------------------------------------------------------ */
      function openGiftTile(index) {
        clearTimers();
        if ('speechSynthesis' in window) window.speechSynthesis.cancel();

        const gift = state.giftTiles[index];
        state.activeGiftIndex = index;
        state.targetLetter = gift.letterObj;
        state.roundSolved = false;

        const displayStr = formatLetterDisplay(gift.letterObj);

        // Play unwrapping sound & show center burst pop-up
        sfx.giftUnwrap();
        dom.burstLetterDisplay.textContent = displayStr;
        dom.giftBurstOverlay.classList.remove('hidden');

        speakText(`Letter ${gift.letterObj.upper}! ${gift.letterObj.phonicText}`, 0.9, 1.1, null, gift.letterObj);

        // After 1.35s, dock letter to side panel & reveal Santa's bags
        schedule(() => {
          dom.giftBurstOverlay.classList.add('hidden');
          transitionToSantaBagsStage();
        }, 1450);
      }

      function transitionToSantaBagsStage() {
        dom.screenGiftGrid.classList.add('hidden');
        dom.screenBagsStage.classList.remove('hidden');
        dom.btnNextGift.classList.add('hidden');

        // Dock target letter into left side card
        dom.sideTargetLetter.textContent = formatLetterDisplay(state.targetLetter);
        dom.sideTargetHint.textContent = 'Listen for its sound!';

        // Prepare Santa's bags (1 target + (bagCount - 1) distinct distractors)
        buildSantaBagsForRound();

        // Automatically shake each bag one by one to produce its letter sound
        schedule(() => {
          playAllBagsSequence();
        }, 550);
      }

      /* ------------------------------------------------------------
         8. STEP 3: BUILD SANTA BAGS & SHAKE ONE-BY-ONE WITH PHONICS
         ------------------------------------------------------------ */
      function buildSantaBagsForRound() {
        // Always include distinct letters from full A-Z so phonics sounds contrast clearly
        const distractorsPool = shuffleArray(
          PHONICS_ALPHABET.filter(item => item.upper !== state.targetLetter.upper)
        );

        const chosenDistractors = distractorsPool.slice(0, state.bagCount - 1);
        state.bagOptions = shuffleArray([state.targetLetter, ...chosenDistractors]);

        renderSantaBags();
      }

      function renderSantaBags() {
        dom.santaBagsContainer.innerHTML = '';

        // Adapt bag card sizing smoothly when teacher adds 4, 5, or 6 bags
        const widthClass =
          state.bagCount <= 3
            ? 'w-44 sm:w-56 md:w-64 p-4 sm:p-5'
            : state.bagCount === 4
            ? 'w-40 sm:w-48 md:w-52 p-3 sm:p-4'
            : 'w-36 sm:w-44 md:w-48 p-3';

        const imgHeightClass =
          state.bagCount <= 3
            ? 'h-36 sm:h-48 md:h-52'
            : state.bagCount === 4
            ? 'h-32 sm:h-40'
            : 'h-28 sm:h-36';

        state.bagOptions.forEach((letterObj, bagIdx) => {
          const card = document.createElement('div');
          card.id = `santa-bag-${bagIdx}`;
          card.className = `santa-bag-card ${widthClass} flex flex-col items-center justify-between text-center`;

          card.innerHTML = `
            <div class="w-full flex items-center justify-between">
              <span class="bg-red-600 text-white font-display font-bold text-sm sm:text-base px-3 py-0.5 rounded-full border border-amber-200 shadow">
                Bag ${bagIdx + 1}
              </span>
              <button
                type="button"
                class="btn-listen-single-bag btn-3d w-9 h-9 rounded-full bg-amber-400 hover:bg-amber-300 text-amber-950 text-base flex items-center justify-center border-2 border-white shadow"
                title="Listen to Bag ${bagIdx + 1} again"
              >
                🔊
              </button>
            </div>

            <div class="relative my-2 flex items-center justify-center w-full">
              <img
                src="${SANTA_BAG_IMG}"
                alt="Santa's Bag ${bagIdx + 1}"
                class="santa-bag-img ${imgHeightClass} w-auto object-contain drop-shadow-[0_12px_16px_rgba(0,0,0,0.45)]"
                onerror="this.src='${FALLBACK_SANTA_BAG_SVG}'"
              />

              <!-- Hidden Letter Reveal Card (Pops out when student picks the right bag) -->
              <div id="bag-reveal-${bagIdx}" class="hidden absolute inset-0 bg-white/95 rounded-2xl border-4 border-emerald-400 flex flex-col items-center justify-center p-2 shadow-xl animate-letter-pop">
                <div class="font-display font-bold text-5xl sm:text-6xl text-slate-900 leading-none">
                  ${formatLetterDisplay(letterObj)}
                </div>
                <div class="text-2xl sm:text-3xl mt-1">${letterObj.emoji}</div>
                <div class="font-extrabold text-xs sm:text-sm text-emerald-700">${letterObj.word}</div>
              </div>
            </div>

            <div id="bag-label-${bagIdx}" class="font-display font-bold text-base sm:text-lg text-amber-100">
              Tap to Choose!
            </div>
          `;

          // Clicking the small speaker icon previews just that bag's sound without guessing
          const singleSpeakerBtn = card.querySelector('.btn-listen-single-bag');
          singleSpeakerBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            ensureAudio();
            if (state.isPlayingSequence) return;
            shakeAndSpeakSingleBag(bagIdx);
          });

          // Clicking the Santa bag submits the student's answer
          card.addEventListener('click', () => {
            ensureAudio();
            handleBagGuess(bagIdx);
          });

          dom.santaBagsContainer.appendChild(card);
        });
      }

      function shakeAndSpeakSingleBag(bagIdx, onFinished = null) {
        const card = document.getElementById(`santa-bag-${bagIdx}`);
        const letterObj = state.bagOptions[bagIdx];
        if (!card || !letterObj) {
          if (onFinished) onFinished();
          return;
        }

        // Remove speaking state from all bags
        document.querySelectorAll('.santa-bag-card').forEach(el => el.classList.remove('bag-speaking'));

        card.classList.add('bag-speaking');
        const labelEl = document.getElementById(`bag-label-${bagIdx}`);
        const prevLabel = labelEl ? labelEl.textContent : '';
        if (labelEl && !state.roundSolved) labelEl.textContent = '🔊 Shaking...';

        sfx.bagJingle();
        playLetterSoundCue(letterObj);

        speakText(`${letterObj.phonicText}`, 0.86, 1.08, () => {
          card.classList.remove('bag-speaking');
          if (labelEl && !state.roundSolved) labelEl.textContent = prevLabel || 'Tap to Choose!';
          if (onFinished) onFinished();
        }, letterObj);
      }

      function playAllBagsSequence() {
        if (state.isPlayingSequence) return;
        state.isPlayingSequence = true;
        dom.stageStatusBanner.textContent = '👂 Listen carefully! Each bag makes a letter sound...';

        let currentIdx = 0;

        const stepNextBag = () => {
          if (currentIdx >= state.bagOptions.length) {
            state.isPlayingSequence = false;
            if (!state.roundSolved) {
              dom.stageStatusBanner.innerHTML = `👆 Which bag says the sound for <span class="text-amber-300 underline">${formatLetterDisplay(state.targetLetter)}</span>?`;
            }
            return;
          }

          const idxToPlay = currentIdx;
          currentIdx++;

          shakeAndSpeakSingleBag(idxToPlay, () => {
            schedule(stepNextBag, 320);
          });
        };

        stepNextBag();
      }

      /* ------------------------------------------------------------
         9. STEP 4: HANDLE STUDENT BAG CLICK & TROPHY REWARD
         ------------------------------------------------------------ */
      function handleBagGuess(bagIdx) {
        if (state.isPlayingSequence || state.roundSolved) return;

        const chosenLetter = state.bagOptions[bagIdx];
        const card = document.getElementById(`santa-bag-${bagIdx}`);

        if (chosenLetter.upper === state.targetLetter.upper) {
          // CORRECT!
          state.roundSolved = true;

          // Mark gift as completed in Step 1 grid
          if (state.activeGiftIndex !== null && state.giftTiles[state.activeGiftIndex]) {
            state.giftTiles[state.activeGiftIndex].opened = true;
          }

          // Reveal matching letter card inside the Santa bag
          card.classList.add('bag-correct');
          const revealBox = document.getElementById(`bag-reveal-${bagIdx}`);
          const bagLabel = document.getElementById(`bag-label-${bagIdx}`);
          if (revealBox) revealBox.classList.remove('hidden');
          if (bagLabel) bagLabel.textContent = '🎉 Matched!';

          // Update side card with word & emoji reinforcement
          dom.sideTargetHint.textContent = `${chosenLetter.emoji} ${chosenLetter.word} (${chosenLetter.zh})`;

          // Award Trophy
          state.trophies += 1;
          dom.trophyCount.textContent = state.trophies;
          addTrophyToShelf();

          // Celebration Audio, Speech & Confetti
          sfx.trophyWin();
          launchConfetti();

          dom.stageStatusBanner.innerHTML = `🏆 Awesome! <span class="text-emerald-300">${formatLetterDisplay(chosenLetter)}</span> says <span class="text-amber-300">"${chosenLetter.phonicText}"</span> — ${chosenLetter.emoji} ${chosenLetter.word}!`;

          speakText(`Great job! ${chosenLetter.upper}! ${chosenLetter.phonicText}! ${chosenLetter.word}!`, 0.92, 1.12, null, chosenLetter);

          // Show "Pick Next Gift!" button
          dom.btnNextGift.classList.remove('hidden');
        } else {
          // INCORRECT — Gentle encouragement & replay that bag's sound so student learns
          card.classList.remove('bag-wrong');
          void card.offsetWidth; // trigger reflow for repeated wobble
          card.classList.add('bag-wrong');
          sfx.wrongBuzzer();

          dom.stageStatusBanner.textContent = `🤔 Not quite! Listen to Bag ${bagIdx + 1} again and try another bag!`;

          schedule(() => {
            shakeAndSpeakSingleBag(bagIdx);
          }, 320);
        }
      }

      function addTrophyToShelf() {
        if (state.trophies === 1) {
          dom.trophyShelfIcons.innerHTML = '';
        }
        const trophySpan = document.createElement('span');
        trophySpan.className = 'trophy-pop inline-block';
        trophySpan.textContent = '🏆';
        dom.trophyShelfIcons.appendChild(trophySpan);
        dom.trophyShelfIcons.scrollLeft = dom.trophyShelfIcons.scrollWidth;
      }

      function returnToGiftGrid() {
        clearTimers();
        if ('speechSynthesis' in window) window.speechSynthesis.cancel();
        state.isPlayingSequence = false;

        dom.giftBurstOverlay.classList.add('hidden');
        dom.screenBagsStage.classList.add('hidden');
        dom.screenGiftGrid.classList.remove('hidden');

        // If all 10 gifts have been opened, automatically refresh a fresh set
        if (state.giftTiles.every(g => g.opened)) {
          generateNewGiftBatch();
        } else {
          renderGiftGrid();
        }
      }

      /* ------------------------------------------------------------
         10. SNOWFALL & CONFETTI CANVAS ANIMATIONS
         ------------------------------------------------------------ */
      function initSnowfall() {
        const canvas = dom.snowCanvas;
        const ctx = canvas.getContext('2d');

        function resize() {
          canvas.width = window.innerWidth;
          canvas.height = window.innerHeight;
        }
        resize();
        window.addEventListener('resize', resize);

        const flakes = Array.from({ length: 55 }, () => ({
          x: Math.random() * canvas.width,
          y: Math.random() * canvas.height,
          r: Math.random() * 3.2 + 1.2,
          speedY: Math.random() * 0.9 + 0.35,
          speedX: (Math.random() - 0.5) * 0.5
        }));

        function drawSnow() {
          ctx.clearRect(0, 0, canvas.width, canvas.height);
          ctx.fillStyle = 'rgba(255, 255, 255, 0.55)';
          ctx.beginPath();
          flakes.forEach(f => {
            ctx.moveTo(f.x, f.y);
            ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
            f.y += f.speedY;
            f.x += f.speedX;
            if (f.y > canvas.height) {
              f.y = -5;
              f.x = Math.random() * canvas.width;
            }
          });
          ctx.fill();
          requestAnimationFrame(drawSnow);
        }
        drawSnow();
      }

      function launchConfetti() {
        const canvas = dom.confettiCanvas;
        const ctx = canvas.getContext('2d');
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;

        const colors = ['#facc15', '#ef4444', '#34d399', '#38bdf8', '#f472b6', '#ffffff'];
        const pieces = Array.from({ length: 90 }, () => ({
          x: canvas.width * (0.3 + Math.random() * 0.4),
          y: canvas.height * 0.5,
          vx: (Math.random() - 0.5) * 15,
          vy: -Math.random() * 14 - 4,
          size: Math.random() * 10 + 6,
          color: colors[Math.floor(Math.random() * colors.length)],
          rot: Math.random() * 360,
          vRot: (Math.random() - 0.5) * 14
        }));

        let frame = 0;
        function animate() {
          ctx.clearRect(0, 0, canvas.width, canvas.height);
          pieces.forEach(p => {
            p.x += p.vx;
            p.y += p.vy;
            p.vy += 0.4;
            p.rot += p.vRot;

            ctx.save();
            ctx.translate(p.x, p.y);
            ctx.rotate((p.rot * Math.PI) / 180);
            ctx.fillStyle = p.color;
            ctx.fillRect(-p.size / 2, -p.size / 2, p.size, p.size * 0.6);
            ctx.restore();
          });

          frame++;
          if (frame < 115) {
            requestAnimationFrame(animate);
          } else {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
          }
        }
        animate();
      }

      /* ------------------------------------------------------------
         11. TEACHER CONTROL & BUTTON EVENT LISTENERS
         ------------------------------------------------------------ */
      function updateBagCount(delta) {
        const nextCount = Math.min(6, Math.max(2, state.bagCount + delta));
        if (nextCount === state.bagCount) return;
        state.bagCount = nextCount;
        dom.bagCountDisplay.textContent = state.bagCount;

        // If currently on the Santa's Bags screen and not yet solved, rebuild bags immediately
        if (!dom.screenBagsStage.classList.contains('hidden') && !state.roundSolved && state.targetLetter) {
          clearTimers();
          if ('speechSynthesis' in window) window.speechSynthesis.cancel();
          state.isPlayingSequence = false;
          buildSantaBagsForRound();
          schedule(() => playAllBagsSequence(), 400);
        }
      }

      dom.btnBagsMinus.addEventListener('click', () => {
        ensureAudio();
        updateBagCount(-1);
      });

      dom.btnBagsPlus.addEventListener('click', () => {
        ensureAudio();
        updateBagCount(1);
      });

      dom.btnCaseMode.addEventListener('click', () => {
        const modes = ['MIXED', 'UPPER', 'LOWER'];
        const labels = { MIXED: '🔤 Case: Aa', UPPER: '🔤 Case: A', LOWER: '🔤 Case: a' };
        const next = modes[(modes.indexOf(state.caseMode) + 1) % modes.length];
        state.caseMode = next;
        dom.btnCaseMode.textContent = labels[next];

        renderGiftGrid();
        if (state.targetLetter) {
          dom.sideTargetLetter.textContent = formatLetterDisplay(state.targetLetter);
          dom.burstLetterDisplay.textContent = formatLetterDisplay(state.targetLetter);
        }
        if (!dom.screenBagsStage.classList.contains('hidden')) {
          renderSantaBags();
        }
      });

      dom.selectLetterGroup.addEventListener('change', (e) => {
        state.letterGroup = e.target.value;
        generateNewGiftBatch();
        returnToGiftGrid();
      });

      dom.btnNewGifts.addEventListener('click', () => {
        ensureAudio();
        sfx.giftUnwrap();
        generateNewGiftBatch();
        returnToGiftGrid();
      });

      dom.btnBackToGifts.addEventListener('click', () => {
        returnToGiftGrid();
      });

      dom.btnChooseAnotherGift.addEventListener('click', () => {
        returnToGiftGrid();
      });

      dom.btnNextGift.addEventListener('click', () => {
        returnToGiftGrid();
      });

      dom.btnHearLetterName.addEventListener('click', () => {
        if (!state.targetLetter) return;
        ensureAudio();
        speakText(`Letter ${state.targetLetter.upper}, ${state.targetLetter.phonicText}`, 0.9, 1.12, null, state.targetLetter);
      });

      dom.btnReplayAllBags.addEventListener('click', () => {
        if (state.isPlayingSequence) return;
        ensureAudio();
        playAllBagsSequence();
      });

      dom.btnResetTrophies.addEventListener('click', () => {
        state.trophies = 0;
        dom.trophyCount.textContent = '0';
        dom.trophyShelfIcons.innerHTML =
          '<span class="text-xs text-slate-400 italic">Open a gift and find the matching Santa bag to win a trophy!</span>';
      });

      dom.btnSoundToggle.addEventListener('click', () => {
        state.soundEnabled = !state.soundEnabled;
        dom.btnSoundToggle.textContent = state.soundEnabled ? '🔊' : '🔇';
        if (!state.soundEnabled && 'speechSynthesis' in window) {
          window.speechSynthesis.cancel();
        }
      });

      /* ------------------------------------------------------------
         12. INITIALIZE ON WINDOW LOAD
         ------------------------------------------------------------ */
      window.addEventListener('load', () => {
        initSnowfall();
        generateNewGiftBatch();
      });
    })();
  </script>
</body>
</html>
