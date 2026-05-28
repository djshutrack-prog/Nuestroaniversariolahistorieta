[historieta-amor.html](https://github.com/user-attachments/files/28328337/historieta-amor.html)
# Nuestroaniversariolahistorieta
Cumplimos 9 años de novios 
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nuestra Historia de Amor · Historieta</title>
<link href="https://fonts.googleapis.com/css2?family=Bangers&family=Caveat:wght@400;600;700&family=Cinzel:wght@400;700&family=Crimson+Text:ital,wght@0,400;1,400&display=swap" rel="stylesheet">
<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --ink: #1a0a12;
  --crimson: #c0273d;
  --gold: #d4a843;
  --gold-light: #f0cc7a;
  --cream: #fef9f0;
  --rose-pale: #f7e8ec;
  --midnight: #0d0520;
  --violet: #2d1b4e;
  --sky: #1a3a6e;
  --leaf: #1a4a2e;
  --panel-border: 3px solid #1a0a12;
}

body {
  background: var(--cream);
  font-family: 'Crimson Text', serif;
  min-height: 100vh;
  overflow-x: hidden;
  cursor: default;
}

/* ── HALFTONE TEXTURE ── */
body::before {
  content: '';
  position: fixed;
  inset: 0;
  background-image: radial-gradient(circle, rgba(0,0,0,0.04) 1px, transparent 1px);
  background-size: 6px 6px;
  pointer-events: none;
  z-index: 0;
}

/* ── COVER PAGE ── */
.cover {
  position: relative;
  z-index: 1;
  background: var(--midnight);
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
  overflow: hidden;
}

.cover::before {
  content: '';
  position: absolute;
  inset: 0;
  background:
    radial-gradient(ellipse at 30% 40%, rgba(192,39,61,0.3) 0%, transparent 55%),
    radial-gradient(ellipse at 70% 60%, rgba(212,168,67,0.2) 0%, transparent 55%);
}

.stars-cover {
  position: absolute;
  inset: 0;
  background-image:
    radial-gradient(1px 1px at 8% 12%, rgba(255,240,200,0.9) 0%, transparent 100%),
    radial-gradient(1.5px 1.5px at 22% 35%, rgba(255,240,200,0.8) 0%, transparent 100%),
    radial-gradient(1px 1px at 38% 8%, rgba(255,240,200,0.7) 0%, transparent 100%),
    radial-gradient(1px 1px at 55% 22%, rgba(255,240,200,0.9) 0%, transparent 100%),
    radial-gradient(1.5px 1.5px at 72% 15%, rgba(255,240,200,0.6) 0%, transparent 100%),
    radial-gradient(1px 1px at 88% 30%, rgba(255,240,200,0.8) 0%, transparent 100%),
    radial-gradient(1px 1px at 15% 70%, rgba(255,240,200,0.7) 0%, transparent 100%),
    radial-gradient(1px 1px at 45% 80%, rgba(255,240,200,0.5) 0%, transparent 100%),
    radial-gradient(1.5px 1.5px at 78% 75%, rgba(255,240,200,0.8) 0%, transparent 100%),
    radial-gradient(1px 1px at 92% 88%, rgba(255,240,200,0.6) 0%, transparent 100%),
    radial-gradient(1px 1px at 5% 50%, rgba(255,240,200,0.7) 0%, transparent 100%),
    radial-gradient(1px 1px at 60% 55%, rgba(255,240,200,0.5) 0%, transparent 100%);
}

.cover-badge {
  position: relative;
  z-index: 2;
  font-family: 'Bangers', cursive;
  font-size: 0.85rem;
  letter-spacing: 0.3em;
  color: var(--gold);
  border: 2px solid var(--gold);
  padding: 4px 18px;
  text-transform: uppercase;
  margin-bottom: 20px;
  background: rgba(212,168,67,0.08);
}

.cover-title {
  position: relative;
  z-index: 2;
  font-family: 'Bangers', cursive;
  font-size: clamp(3rem, 12vw, 6rem);
  color: var(--cream);
  text-align: center;
  line-height: 0.95;
  letter-spacing: 0.04em;
  text-shadow:
    4px 4px 0 var(--crimson),
    8px 8px 0 rgba(192,39,61,0.4);
  margin-bottom: 10px;
}

.cover-title span {
  color: var(--gold);
  display: block;
}

.cover-sub {
  position: relative;
  z-index: 2;
  font-family: 'Caveat', cursive;
  font-size: 1.3rem;
  color: rgba(254,249,240,0.75);
  text-align: center;
  margin-bottom: 40px;
}

/* Cover illustration */
.cover-art {
  position: relative;
  z-index: 2;
  width: 260px;
  height: 200px;
  margin-bottom: 36px;
}

.cover-art svg {
  width: 100%;
  height: 100%;
  filter: drop-shadow(0 10px 30px rgba(192,39,61,0.4));
}

.cover-anni {
  position: relative;
  z-index: 2;
  font-family: 'Cinzel', serif;
  font-size: 1rem;
  color: var(--gold-light);
  letter-spacing: 0.25em;
  text-align: center;
  padding: 12px 30px;
  border-top: 1px solid rgba(212,168,67,0.3);
  border-bottom: 1px solid rgba(212,168,67,0.3);
}

.scroll-hint {
  position: relative;
  z-index: 2;
  margin-top: 40px;
  font-family: 'Caveat', cursive;
  color: rgba(254,249,240,0.5);
  font-size: 1rem;
  animation: bounce 2s ease-in-out infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(8px); }
}

/* ── COMIC PAGES ── */
.comic-book {
  position: relative;
  z-index: 1;
  max-width: 900px;
  margin: 0 auto;
  padding: 40px 20px 80px;
}

.page-title {
  font-family: 'Bangers', cursive;
  font-size: 2.5rem;
  color: var(--ink);
  text-align: center;
  letter-spacing: 0.08em;
  margin: 50px 0 30px;
  position: relative;
}

.page-title::before, .page-title::after {
  content: '★';
  color: var(--crimson);
  margin: 0 16px;
  font-size: 1.2rem;
}

/* Grid layouts */
.grid {
  display: grid;
  gap: 0;
  margin-bottom: 0;
}

.grid-2 { grid-template-columns: 1fr 1fr; }
.grid-3 { grid-template-columns: 1fr 1fr 1fr; }
.grid-big-left { grid-template-columns: 2fr 1fr; }
.grid-big-right { grid-template-columns: 1fr 2fr; }
.grid-top-bottom { grid-template-rows: auto auto; }

/* ── PANEL ── */
.panel {
  border: var(--panel-border);
  position: relative;
  overflow: hidden;
  min-height: 200px;
  cursor: pointer;
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}

.panel:hover {
  transform: scale(1.01);
  z-index: 10;
  box-shadow: 6px 6px 0 rgba(0,0,0,0.3);
}

.panel-full { grid-column: 1 / -1; min-height: 260px; }
.panel-tall { min-height: 320px; }
.panel-short { min-height: 160px; }

/* Panel backgrounds by scene */
.scene-night {
  background: linear-gradient(160deg, #0a0318 0%, #1a0830 40%, #0d1a3a 100%);
}
.scene-chat {
  background: linear-gradient(135deg, #0d0520 0%, #1a1040 60%, #0a2040 100%);
}
.scene-meeting {
  background: linear-gradient(160deg, #1a2a0a 0%, #2a3a1a 40%, #3a4a2a 100%);
}
.scene-separation {
  background: linear-gradient(160deg, #1a0808 0%, #2a1010 40%, #1a1828 100%);
}
.scene-return {
  background: linear-gradient(160deg, #1a1000 0%, #3a2800 40%, #2a1800 100%);
}
.scene-pandemic {
  background: linear-gradient(160deg, #080818 0%, #101030 40%, #080820 100%);
}
.scene-anni {
  background: linear-gradient(160deg, #0a0a20 0%, #1a1040 40%, #200a18 100%);
}
.scene-today {
  background: radial-gradient(ellipse at 50% 40%, #2a0818 0%, #0a0218 50%, #080510 100%);
}

/* SVG illustrations inside panels */
.panel-art {
  width: 100%;
  height: 100%;
  position: absolute;
  inset: 0;
}

/* Speech bubbles */
.bubble {
  position: absolute;
  background: white;
  border: 2.5px solid var(--ink);
  border-radius: 18px;
  padding: 8px 14px;
  font-family: 'Caveat', cursive;
  font-size: clamp(0.75rem, 2vw, 1rem);
  color: var(--ink);
  font-weight: 600;
  line-height: 1.3;
  z-index: 20;
  max-width: 55%;
}

.bubble::after {
  content: '';
  position: absolute;
  border: 10px solid transparent;
}

.bubble.bottom-left::after {
  border-top-color: var(--ink);
  bottom: -22px;
  left: 20px;
}
.bubble.bottom-left::before {
  content: '';
  position: absolute;
  border: 10px solid transparent;
  border-top-color: white;
  bottom: -18px;
  left: 20px;
  z-index: 1;
}

.bubble.bottom-right::after {
  border-top-color: var(--ink);
  bottom: -22px;
  right: 20px;
}
.bubble.bottom-right::before {
  content: '';
  position: absolute;
  border: 10px solid transparent;
  border-top-color: white;
  bottom: -18px;
  right: 20px;
  z-index: 1;
}

.bubble.top-left::after {
  border-bottom-color: var(--ink);
  top: -22px;
  left: 20px;
}
.bubble.top-left::before {
  content: '';
  position: absolute;
  border: 10px solid transparent;
  border-bottom-color: white;
  top: -18px;
  left: 20px;
  z-index: 1;
}

.bubble.thought {
  border-radius: 50%;
  padding: 10px 16px;
}
.bubble.thought::after {
  width: 8px; height: 8px;
  background: white;
  border: 2px solid var(--ink);
  border-radius: 50%;
  bottom: -28px; left: 18px;
  border-top: none; border-left: none;
}

.bubble.crimson {
  background: var(--crimson);
  color: white;
  border-color: var(--ink);
}
.bubble.gold {
  background: var(--gold);
  color: var(--ink);
  border-color: var(--ink);
}

/* Caption boxes */
.caption {
  position: absolute;
  background: var(--gold);
  border: 2.5px solid var(--ink);
  padding: 5px 12px;
  font-family: 'Caveat', cursive;
  font-size: clamp(0.7rem, 1.8vw, 0.95rem);
  color: var(--ink);
  font-weight: 700;
  z-index: 20;
  letter-spacing: 0.03em;
}

.caption.top { top: 10px; left: 10px; right: 10px; }
.caption.bottom { bottom: 10px; left: 10px; right: 10px; }
.caption.crimson { background: var(--crimson); color: white; }
.caption.dark { background: var(--ink); color: var(--gold); }
.caption.white { background: white; }

/* Sound effects */
.sfx {
  position: absolute;
  font-family: 'Bangers', cursive;
  font-size: clamp(1.5rem, 6vw, 4rem);
  letter-spacing: 0.05em;
  z-index: 15;
  line-height: 1;
  -webkit-text-stroke: 2px var(--ink);
  filter: drop-shadow(3px 3px 0 rgba(0,0,0,0.4));
}

/* ── CHAPTER DIVIDER ── */
.chapter-divider {
  background: var(--crimson);
  border: var(--panel-border);
  padding: 16px 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
}

.chapter-divider h2 {
  font-family: 'Bangers', cursive;
  font-size: clamp(1.2rem, 4vw, 2rem);
  color: white;
  letter-spacing: 0.1em;
  text-shadow: 2px 2px 0 rgba(0,0,0,0.3);
}

.chapter-divider .year {
  font-family: 'Bangers', cursive;
  font-size: clamp(1.5rem, 5vw, 2.5rem);
  color: var(--gold);
  text-shadow: 2px 2px 0 rgba(0,0,0,0.4);
}

/* Anniversary panels row */
.anni-strip {
  display: grid;
  grid-template-columns: repeat(6, 1fr);
  border-left: var(--panel-border);
}

.anni-panel {
  border-right: var(--panel-border);
  border-top: var(--panel-border);
  border-bottom: var(--panel-border);
  padding: 16px 10px;
  text-align: center;
  position: relative;
  min-height: 130px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 6px;
  transition: transform 0.15s ease;
}

.anni-panel:hover { transform: scaleY(1.03); z-index: 5; }

.anni-panel .emoji { font-size: 1.8rem; }
.anni-panel .year-num {
  font-family: 'Bangers', cursive;
  font-size: 1rem;
  letter-spacing: 0.05em;
  color: var(--gold-light);
}
.anni-panel .ordinal {
  font-family: 'Caveat', cursive;
  font-size: 0.75rem;
  color: rgba(255,255,255,0.7);
  font-weight: 600;
}

/* Final page */
.final-page {
  border: var(--panel-border);
  background: var(--midnight);
  padding: 60px 30px;
  text-align: center;
  position: relative;
  overflow: hidden;
}

.final-page::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse at 50% 50%, rgba(192,39,61,0.2) 0%, transparent 65%);
}

.final-page h2 {
  position: relative;
  z-index: 2;
  font-family: 'Bangers', cursive;
  font-size: clamp(2rem, 8vw, 4.5rem);
  color: var(--gold);
  letter-spacing: 0.06em;
  text-shadow: 4px 4px 0 var(--crimson);
  line-height: 1;
  margin-bottom: 20px;
}

.final-page p {
  position: relative;
  z-index: 2;
  font-family: 'Caveat', cursive;
  font-size: clamp(1rem, 3vw, 1.4rem);
  color: rgba(254,249,240,0.9);
  max-width: 500px;
  margin: 0 auto 16px;
  line-height: 1.6;
  font-weight: 600;
}

.final-hearts {
  position: relative;
  z-index: 2;
  font-size: 2rem;
  letter-spacing: 0.5em;
  animation: heartbeat 1.5s ease-in-out infinite;
  margin: 20px 0;
  display: block;
}

@keyframes heartbeat {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.15); }
}

.to-be-continued {
  position: relative;
  z-index: 2;
  font-family: 'Bangers', cursive;
  font-size: 1.2rem;
  color: var(--gold);
  letter-spacing: 0.3em;
  border: 2px solid var(--gold);
  display: inline-block;
  padding: 6px 24px;
  margin-top: 30px;
  background: rgba(212,168,67,0.08);
}

/* Responsive */
@media (max-width: 600px) {
  .grid-2 { grid-template-columns: 1fr; }
  .grid-big-left { grid-template-columns: 1fr; }
  .grid-big-right { grid-template-columns: 1fr; }
  .anni-strip { grid-template-columns: repeat(3, 1fr); }
  .panel { min-height: 180px; }
  .panel-tall { min-height: 240px; }
}
</style>
</head>
<body>

<!-- ══════════════════════════════════════════ COVER ══════════════════════════════════════════ -->
<div class="cover">
  <div class="stars-cover"></div>

  <div class="cover-badge">📖 Historieta Romántica · Edición Especial</div>

  <h1 class="cover-title">
    Amor
    <span>Sin Fin</span>
  </h1>

  <p class="cover-sub">La historia real de dos almas que el destino unió</p>

  <!-- Cover SVG art -->
  <div class="cover-art">
    <svg viewBox="0 0 260 200" fill="none" xmlns="http://www.w3.org/2000/svg">
      <!-- Moon -->
      <circle cx="200" cy="40" r="28" fill="#f0cc7a" opacity="0.9"/>
      <circle cx="212" cy="35" r="22" fill="#0d0520"/>
      <!-- Stars -->
      <circle cx="30" cy="20" r="1.5" fill="white" opacity="0.8"/>
      <circle cx="80" cy="10" r="1" fill="white" opacity="0.6"/>
      <circle cx="140" cy="25" r="1.5" fill="white" opacity="0.9"/>
      <circle cx="50" cy="50" r="1" fill="white" opacity="0.7"/>
      <circle cx="20" cy="80" r="1.5" fill="white" opacity="0.5"/>
      <!-- Ground hill -->
      <ellipse cx="130" cy="195" rx="180" ry="60" fill="#1a0830" opacity="0.8"/>
      <!-- Boy figure -->
      <circle cx="105" cy="115" r="14" fill="#d4a843" stroke="#1a0a12" stroke-width="2"/>
      <rect x="97" y="129" width="16" height="32" rx="4" fill="#c0273d" stroke="#1a0a12" stroke-width="2"/>
      <line x1="97" y1="138" x2="82" y2="150" stroke="#d4a843" stroke-width="2.5" stroke-linecap="round"/>
      <line x1="113" y1="135" x2="122" y2="148" stroke="#d4a843" stroke-width="2.5" stroke-linecap="round"/>
      <line x1="100" y1="161" x2="97" y2="180" stroke="#1a0a12" stroke-width="2.5" stroke-linecap="round"/>
      <line x1="110" y1="161" x2="113" y2="180" stroke="#1a0a12" stroke-width="2.5" stroke-linecap="round"/>
      <!-- Rose in hand -->
      <line x1="122" y1="148" x2="134" y2="138" stroke="#1a4a2e" stroke-width="2"/>
      <circle cx="136" cy="135" r="6" fill="#c0273d" stroke="#1a0a12" stroke-width="1.5"/>
      <!-- Girl figure -->
      <circle cx="160" cy="112" r="14" fill="#f0cc7a" stroke="#1a0a12" stroke-width="2"/>
      <!-- Hair -->
      <path d="M146 108 Q147 95 160 96 Q173 95 174 108" fill="#1a0a12"/>
      <path d="M146 108 Q142 115 144 125" fill="#1a0a12"/>
      <rect x="152" y="126" width="18" height="30" rx="4" fill="#8b1a4a" stroke="#1a0a12" stroke-width="2"/>
      <!-- Dress flare -->
      <path d="M152 150 Q143 165 148 172 Q155 168 160 170 Q165 168 172 172 Q177 165 168 150Z" fill="#8b1a4a" stroke="#1a0a12" stroke-width="1.5"/>
      <line x1="152" y1="135" x2="140" y2="148" stroke="#f0cc7a" stroke-width="2.5" stroke-linecap="round"/>
      <line x1="170" y1="133" x2="180" y2="148" stroke="#f0cc7a" stroke-width="2.5" stroke-linecap="round"/>
      <!-- Heart between them -->
      <path d="M130 100 C130 96 126 92 122 95 C119 97 119 101 122 104 L130 112 L138 104 C141 101 141 97 138 95 C134 92 130 96 130 100Z" fill="#c0273d" stroke="#1a0a12" stroke-width="1.5"/>
      <!-- Phone glow effect -->
      <rect x="85" y="155" width="22" height="16" rx="3" fill="#3a2060" stroke="#d4a843" stroke-width="1.5" opacity="0.8"/>
      <rect x="87" y="157" width="18" height="12" rx="1" fill="#5a40a0" opacity="0.6"/>
    </svg>
  </div>

  <div class="cover-anni">✦ IX ANIVERSARIO · 27 MAYO 2026 ✦</div>
  <p class="scroll-hint">▼ Lee nuestra historia ▼</p>
</div>

<!-- ══════════════════════════════════════════ COMIC PAGES ══════════════════════════════════════════ -->
<div class="comic-book">

  <!-- ─────────── CAPÍTULO 1: 2017 ─────────── -->
  <div class="chapter-divider">
    <span class="year">2017</span>
    <h2>✦ El Primer «Hola» ✦</h2>
    <span class="year">💬</span>
  </div>

  <!-- Row 1: Panel grande + panel pequeño -->
  <div class="grid grid-big-left">

    <!-- Panel 1: El chat -->
    <div class="panel panel-tall scene-chat">
      <svg class="panel-art" viewBox="0 0 400 320" fill="none">
        <!-- Room interior -->
        <rect width="400" height="320" fill="#0d0520"/>
        <!-- Window with moon -->
        <rect x="280" y="30" width="90" height="110" rx="4" fill="#1a2060" stroke="#2a3080" stroke-width="2"/>
        <circle cx="340" cy="75" r="25" fill="#f0cc7a" opacity="0.85"/>
        <circle cx="352" cy="70" r="19" fill="#1a2060"/>
        <!-- Stars through window -->
        <circle cx="290" cy="40" r="1" fill="white" opacity="0.8"/>
        <circle cx="310" cy="55" r="1.5" fill="white"/>
        <circle cx="375" cy="42" r="1" fill="white" opacity="0.7"/>
        <!-- Bed/surface -->
        <rect x="0" y="240" width="400" height="80" fill="#1a0830"/>
        <rect x="20" y="200" width="200" height="50" rx="6" fill="#2a1848"/>
        <!-- Phone glow -->
        <rect x="140" y="160" width="80" height="130" rx="10" fill="#0a0520" stroke="#5a40c0" stroke-width="3"/>
        <rect x="148" y="175" width="64" height="100" rx="4" fill="#1a1060"/>
        <!-- Chat bubbles on phone -->
        <rect x="155" y="183" width="45" height="14" rx="7" fill="#5a40c0" opacity="0.9"/>
        <rect x="163" y="203" width="40" height="14" rx="7" fill="#3a3060" opacity="0.8"/>
        <rect x="155" y="223" width="50" height="14" rx="7" fill="#5a40c0" opacity="0.9"/>
        <rect x="163" y="243" width="35" height="14" rx="7" fill="#3a3060" opacity="0.8"/>
        <!-- Phone glow aura -->
        <ellipse cx="180" cy="230" rx="60" ry="80" fill="#5a40c0" opacity="0.08"/>
        <!-- Person silhouette lying -->
        <ellipse cx="90" cy="230" rx="70" ry="18" fill="#2a1848"/>
        <circle cx="90" cy="210" r="22" fill="#d4a843" stroke="#1a0a12" stroke-width="2"/>
        <!-- Face with smile -->
        <circle cx="84" cy="207" r="2.5" fill="#1a0a12"/>
        <circle cx="96" cy="207" r="2.5" fill="#1a0a12"/>
        <path d="M83 215 Q90 221 97 215" stroke="#1a0a12" stroke-width="2" stroke-linecap="round" fill="none"/>
        <!-- Floating hearts -->
        <text x="220" y="170" font-size="18" fill="#c0273d" opacity="0.8">💕</text>
        <text x="50" y="140" font-size="14" fill="#c0273d" opacity="0.5">❤️</text>
        <text x="280" y="140" font-size="12" fill="#c0273d" opacity="0.6">💫</text>
      </svg>
      <div class="caption top dark">27 de Mayo, 2017... Una noche cualquiera...</div>
      <div class="bubble bottom-right" style="bottom:60px;right:10px;max-width:48%">
        Hola... ¿Cómo estás? 😊
      </div>
    </div>

    <!-- Panel 2: Respuesta -->
    <div class="panel panel-tall scene-night">
      <svg class="panel-art" viewBox="0 0 200 320" fill="none">
        <rect width="200" height="320" fill="#0a0318"/>
        <!-- Window -->
        <rect x="20" y="20" width="80" height="100" rx="3" fill="#101840"/>
        <circle cx="75" cy="60" r="20" fill="#f0cc7a" opacity="0.7"/>
        <circle cx="83" cy="56" r="15" fill="#101840"/>
        <!-- Stars -->
        <circle cx="30" cy="30" r="1" fill="white" opacity="0.8"/>
        <circle cx="50" cy="15" r="1.5" fill="white"/>
        <circle cx="140" cy="25" r="1" fill="white" opacity="0.7"/>
        <circle cx="170" cy="50" r="1.2" fill="white" opacity="0.6"/>
        <!-- Desk -->
        <rect x="0" y="230" width="200" height="90" fill="#180830"/>
        <!-- Girl figure at desk -->
        <circle cx="110" cy="195" r="20" fill="#f0cc7a" stroke="#1a0a12" stroke-width="2"/>
        <!-- Long hair -->
        <path d="M90 190 Q88 220 92 240" fill="#1a0a12"/>
        <path d="M130 190 Q132 220 128 240" fill="#1a0a12"/>
        <path d="M90 185 Q110 178 130 185" fill="#1a0a12"/>
        <!-- Smile -->
        <circle cx="104" cy="192" r="2" fill="#1a0a12"/>
        <circle cx="116" cy="192" r="2" fill="#1a0a12"/>
        <path d="M103 200 Q110 206 117 200" stroke="#1a0a12" stroke-width="1.8" fill="none" stroke-linecap="round"/>
        <!-- Blush -->
        <circle cx="101" cy="197" r="4" fill="#e87090" opacity="0.3"/>
        <circle cx="119" cy="197" r="4" fill="#e87090" opacity="0.3"/>
        <!-- Phone -->
        <rect x="85" y="218" width="50" height="80" rx="6" fill="#1a1060" stroke="#5a40c0" stroke-width="2"/>
        <rect x="91" y="228" width="38" height="60" rx="2" fill="#2a2080"/>
        <!-- floating hearts -->
        <text x="145" y="170" font-size="16" fill="#c0273d" opacity="0.9">💕</text>
        <text x="30" y="160" font-size="12" fill="#c0273d" opacity="0.6">✨</text>
      </svg>
      <div class="bubble top-left" style="top:14px;left:10px;max-width:80%">
        ¡Hola! Bien, ¿y tú? 🥰
      </div>
      <div class="caption bottom">Al otro lado de la pantalla...</div>
    </div>
  </div>

  <!-- Panel: La propuesta -->
  <div class="panel panel-full scene-night" style="min-height:220px">
    <svg class="panel-art" viewBox="0 0 900 220" fill="none">
      <rect width="900" height="220" fill="#080315"/>
      <!-- Stars scattered -->
      <circle cx="50" cy="30" r="1.5" fill="white" opacity="0.8"/>
      <circle cx="150" cy="15" r="1" fill="white" opacity="0.6"/>
      <circle cx="300" cy="40" r="1.5" fill="white" opacity="0.7"/>
      <circle cx="450" cy="10" r="2" fill="white" opacity="0.9"/>
      <circle cx="600" cy="35" r="1" fill="white" opacity="0.5"/>
      <circle cx="750" cy="20" r="1.5" fill="white" opacity="0.8"/>
      <circle cx="850" cy="45" r="1" fill="white" opacity="0.6"/>
      <!-- Clock showing 7pm -->
      <circle cx="80" cy="110" r="40" fill="#1a1040" stroke="#d4a843" stroke-width="3"/>
      <circle cx="80" cy="110" r="4" fill="#d4a843"/>
      <line x1="80" y1="110" x2="80" y2="80" stroke="#d4a843" stroke-width="3" stroke-linecap="round"/>
      <line x1="80" y1="110" x2="104" y2="118" stroke="#d4a843" stroke-width="3" stroke-linecap="round"/>
      <text x="62" y="158" font-family="Arial" font-size="11" fill="#d4a843">7:00 PM</text>
      <!-- Big heart in center -->
      <path d="M450 60 C450 46 434 34 420 44 C409 52 409 66 420 76 L450 106 L480 76 C491 66 491 52 480 44 C466 34 450 46 450 60Z" fill="#c0273d" stroke="#1a0a12" stroke-width="3"/>
      <!-- Sparkles around heart -->
      <text x="395" y="55" font-size="20" fill="#d4a843" opacity="0.9">✨</text>
      <text x="490" y="55" font-size="20" fill="#d4a843" opacity="0.9">✨</text>
      <text x="420" y="130" font-size="16" fill="#c0273d" opacity="0.7">💕</text>
      <!-- Phone screens on sides -->
      <rect x="200" y="60" width="70" height="110" rx="8" fill="#1a1060" stroke="#5a40c0" stroke-width="2"/>
      <rect x="630" y="60" width="70" height="110" rx="8" fill="#1a1060" stroke="#5a40c0" stroke-width="2"/>
    </svg>
    <div class="sfx" style="color:#f0cc7a;top:15px;left:50%;transform:translateX(-50%)">¡7 PM! ⏰</div>
    <div class="bubble bottom-left" style="bottom:30px;left:60px;background:#c0273d;color:white;border-color:#1a0a12;max-width:38%">
      ¿Quieres ser mi novia? 💍
    </div>
    <div class="bubble bottom-right" style="bottom:30px;right:60px;background:white;max-width:35%">
      ¡Sí! 💖✨
    </div>
    <div class="caption top dark" style="text-align:center">Y a las 7 de la tarde del 27 de mayo de 2017... todo cambió.</div>
  </div>

  <!-- ─────────── Conocerse en persona: Sep/Oct 2017 ─────────── -->
  <div class="chapter-divider" style="background:#1a4a2e">
    <span class="year">Sep/Oct 2017</span>
    <h2>✦ El Primer Encuentro ✦</h2>
    <span class="year">🌹</span>
  </div>

  <div class="grid grid-2">

    <!-- Panel: Viaje -->
    <div class="panel scene-meeting">
      <svg class="panel-art" viewBox="0 0 400 260" fill="none">
        <rect width="400" height="260" fill="#0d1808"/>
        <!-- Road -->
        <rect x="0" y="180" width="400" height="80" fill="#1a2010"/>
        <rect x="180" y="185" width="40" height="8" rx="4" fill="#d4a843" opacity="0.6"/>
        <rect x="180" y="210" width="40" height="8" rx="4" fill="#d4a843" opacity="0.6"/>
        <!-- Trees -->
        <rect x="20" y="130" width="14" height="60" fill="#1a3010"/>
        <circle cx="27" cy="120" r="22" fill="#2a4820"/>
        <rect x="350" y="130" width="14" height="60" fill="#1a3010"/>
        <circle cx="357" cy="120" r="22" fill="#2a4820"/>
        <!-- Car -->
        <rect x="150" y="155" width="100" height="40" rx="8" fill="#c0273d" stroke="#1a0a12" stroke-width="2"/>
        <rect x="160" y="145" width="80" height="25" rx="6" fill="#d03050" stroke="#1a0a12" stroke-width="2"/>
        <circle cx="172" cy="198" r="10" fill="#1a0a12"/>
        <circle cx="228" cy="198" r="10" fill="#1a0a12"/>
        <circle cx="172" cy="198" r="5" fill="#888"/>
        <circle cx="228" cy="198" r="5" fill="#888"/>
        <!-- Windows -->
        <rect x="167" y="150" width="28" height="16" rx="3" fill="#90c0e0" opacity="0.7"/>
        <rect x="205" y="150" width="28" height="16" rx="3" fill="#90c0e0" opacity="0.7"/>
        <!-- Heart on car -->
        <text x="188" y="178" font-size="14" fill="white">❤️</text>
        <!-- Sun/sky -->
        <circle cx="50" cy="50" r="30" fill="#f0a020" opacity="0.7"/>
        <line x1="50" y1="10" x2="50" y2="0" stroke="#f0a020" stroke-width="2" opacity="0.5"/>
        <line x1="80" y1="20" x2="88" y2="12" stroke="#f0a020" stroke-width="2" opacity="0.5"/>
        <!-- Speed lines -->
        <line x1="10" y1="170" x2="130" y2="168" stroke="white" stroke-width="1" opacity="0.2"/>
        <line x1="10" y1="180" x2="120" y2="178" stroke="white" stroke-width="1" opacity="0.15"/>
      </svg>
      <div class="caption top dark">Un viernes valiente... él cruzó la distancia.</div>
      <div class="sfx" style="color:white;bottom:40px;right:10px;font-size:2rem;-webkit-text-stroke:1px #1a0a12">¡VROOM!</div>
    </div>

    <!-- Panel: El encuentro -->
    <div class="panel scene-meeting" style="background:linear-gradient(160deg,#0d2010 0%,#1a3020 50%,#2a4030 100%)">
      <svg class="panel-art" viewBox="0 0 400 260" fill="none">
        <rect width="400" height="260" fill="#0d2010"/>
        <!-- Ground -->
        <ellipse cx="200" cy="260" rx="300" ry="40" fill="#1a3020"/>
        <!-- Flowers/grass -->
        <circle cx="60" cy="230" r="8" fill="#c0273d" opacity="0.7"/>
        <circle cx="340" cy="225" r="8" fill="#c0273d" opacity="0.7"/>
        <circle cx="80" cy="240" r="6" fill="#d4a843" opacity="0.6"/>
        <!-- Boy -->
        <circle cx="150" cy="150" r="22" fill="#d4a843" stroke="#1a0a12" stroke-width="2"/>
        <circle cx="143" cy="145" r="3" fill="#1a0a12"/>
        <circle cx="157" cy="145" r="3" fill="#1a0a12"/>
        <path d="M141 158 Q150 165 159 158" stroke="#1a0a12" stroke-width="2" fill="none" stroke-linecap="round"/>
        <rect x="133" y="172" width="34" height="50" rx="5" fill="#c0273d" stroke="#1a0a12" stroke-width="2"/>
        <!-- Rose in his hand -->
        <line x1="167" y1="190" x2="200" y2="175" stroke="#1a4a2e" stroke-width="2.5"/>
        <circle cx="203" cy="172" r="9" fill="#c0273d" stroke="#1a0a12" stroke-width="1.5"/>
        <!-- Girl -->
        <circle cx="260" cy="148" r="22" fill="#f0cc7a" stroke="#1a0a12" stroke-width="2"/>
        <!-- Hair -->
        <path d="M238 143 Q237 168 241 185" fill="#1a0a12"/>
        <path d="M282 143 Q283 168 279 185" fill="#1a0a12"/>
        <path d="M238 140 Q260 132 282 140" fill="#1a0a12"/>
        <circle cx="254" cy="143" r="2.5" fill="#1a0a12"/>
        <circle cx="266" cy="143" r="2.5" fill="#1a0a12"/>
        <path d="M252 156 Q260 163 268 156" stroke="#1a0a12" stroke-width="2" fill="none" stroke-linecap="round"/>
        <!-- Blush -->
        <circle cx="250" cy="152" r="5" fill="#e87090" opacity="0.35"/>
        <circle cx="270" cy="152" r="5" fill="#e87090" opacity="0.35"/>
        <rect x="243" y="170" width="34" height="50" rx="5" fill="#8b1a4a" stroke="#1a0a12" stroke-width="2"/>
        <!-- Heart between them -->
        <path d="M205 135 C205 129 199 123 193 127 C188 130 188 137 193 142 L205 152 L217 142 C222 137 222 130 217 127 C211 123 205 129 205 135Z" fill="#c0273d" stroke="#1a0a12" stroke-width="2"/>
        <!-- Sparkles -->
        <text x="95" y="120" font-size="16" fill="#d4a843" opacity="0.8">✨</text>
        <text x="295" y="115" font-size="16" fill="#d4a843" opacity="0.8">✨</text>
        <text x="185" y="100" font-size="20" fill="#c0273d" opacity="0.9">💕</text>
      </svg>
      <div class="caption top dark">Por primera vez... cara a cara.</div>
      <div class="bubble bottom-left" style="bottom:20px;left:10px;font-size:0.85rem">
        ¡Eres exactamente como imaginé! 🥹
      </div>
    </div>
  </div>

  <!-- ─────────── CAPÍTULO 2: 2018 ─────────── -->
  <div class="chapter-divider" style="background:#3a1010">
    <span class="year">2018</span>
    <h2>✦ La Tormenta ✦</h2>
    <span class="year">💔</span>
  </div>

  <div class="grid grid-2">
    <!-- Panel: Separación -->
    <div class="panel panel-tall scene-separation">
      <svg class="panel-art" viewBox="0 0 400 320" fill="none">
        <rect width="400" height="320" fill="#100808"/>
        <!-- Rain -->
        <line x1="60" y1="0" x2="50" y2="60" stroke="#3060a0" stroke-width="1" opacity="0.5"/>
        <line x1="120" y1="0" x2="110" y2="70" stroke="#3060a0" stroke-width="1" opacity="0.4"/>
        <line x1="200" y1="0" x2="190" y2="80" stroke="#3060a0" stroke-width="1" opacity="0.5"/>
        <line x1="280" y1="0" x2="270" y2="65" stroke="#3060a0" stroke-width="1" opacity="0.4"/>
        <line x1="340" y1="0" x2="330" y2="75" stroke="#3060a0" stroke-width="1" opacity="0.5"/>
        <line x1="80" y1="20" x2="70" y2="90" stroke="#3060a0" stroke-width="1" opacity="0.3"/>
        <line x1="160" y1="10" x2="150" y2="80" stroke="#3060a0" stroke-width="1" opacity="0.4"/>
        <line x1="300" y1="15" x2="290" y2="85" stroke="#3060a0" stroke-width="1" opacity="0.3"/>
        <!-- Ground puddle -->
        <ellipse cx="200" cy="300" rx="180" ry="25" fill="#1a1828" opacity="0.8"/>
        <!-- Boy walking left -->
        <circle cx="110" cy="200" r="20" fill="#d4a843" stroke="#1a0a12" stroke-width="2"/>
        <circle cx="104" cy="196" r="2.5" fill="#1a0a12"/>
        <circle cx="116" cy="196" r="2.5" fill="#1a0a12"/>
        <path d="M103 207 Q110 210 117 207" stroke="#1a0a12" stroke-width="1.5" fill="none" stroke-linecap="round"/>
        <rect x="92" y="220" width="36" height="50" rx="5" fill="#403060" stroke="#1a0a12" stroke-width="2"/>
        <line x1="95" y1="232" x2="78" y2="248" stroke="#d4a843" stroke-width="2.5" stroke-linecap="round"/>
        <!-- Girl walking right -->
        <circle cx="290" cy="200" r="20" fill="#f0cc7a" stroke="#1a0a12" stroke-width="2"/>
        <path d="M270 195 Q268 215 271 230" fill="#1a0a12"/>
        <path d="M310 195 Q312 215 309 230" fill="#1a0a12"/>
        <path d="M270 192 Q290 185 310 192" fill="#1a0a12"/>
        <circle cx="284" cy="196" r="2.5" fill="#1a0a12"/>
        <circle cx="296" cy="196" r="2.5" fill="#1a0a12"/>
        <path d="M283 207 Q290 210 297 207" stroke="#1a0a12" stroke-width="1.5" fill="none" stroke-linecap="round"/>
        <rect x="272" y="220" width="36" height="50" rx="5" fill="#602040" stroke="#1a0a12" stroke-width="2"/>
        <line x1="308" y1="232" x2="325" y2="248" stroke="#f0cc7a" stroke-width="2.5" stroke-linecap="round"/>
        <!-- Broken heart between -->
        <path d="M200 175 C200 167 194 161 188 165 C183 168 183 175 188 180 L200 190 L212 180 C217 175 217 168 212 165 C206 161 200 167 200 175Z" fill="#c0273d" stroke="#1a0a12" stroke-width="2"/>
        <line x1="200" y1="162" x2="200" y2="190" stroke="#1a0a12" stroke-width="2.5"/>
        <!-- Arrows pointing away -->
        <text x="50" y="195" font-size="24" fill="white" opacity="0.6">←</text>
        <text x="330" y="195" font-size="24" fill="white" opacity="0.6">→</text>
      </svg>
      <div class="caption top crimson" style="text-align:center">La vida los separó... 💔</div>
      <div class="caption bottom" style="font-style:italic;text-align:center">No porque el amor muriera...</div>
    </div>

    <!-- Panel: Soledad -->
    <div class="panel panel-tall scene-separation" style="background:linear-gradient(160deg,#0a0818 0%,#1a1028 100%)">
      <svg class="panel-art" viewBox="0 0 400 320" fill="none">
        <rect width="400" height="320" fill="#0a0818"/>
        <!-- Moon outside window -->
        <rect x="260" y="30" width="110" height="130" rx="4" fill="#101828"/>
        <circle cx="330" cy="85" r="30" fill="#f0cc7a" opacity="0.6"/>
        <circle cx="345" cy="78" r="23" fill="#101828"/>
        <!-- Stars -->
        <circle cx="270" cy="40" r="1" fill="white" opacity="0.7"/>
        <circle cx="290" cy="55" r="1.5" fill="white"/>
        <circle cx="360" cy="38" r="1" fill="white" opacity="0.6"/>
        <!-- Bed -->
        <rect x="40" y="240" width="200" height="70" rx="8" fill="#1a1030"/>
        <rect x="40" y="230" width="60" height="90" rx="6" fill="#2a1848"/>
        <!-- Boy lying sad -->
        <circle cx="170" cy="230" r="22" fill="#d4a843" stroke="#1a0a12" stroke-width="2"/>
        <circle cx="163" cy="226" r="2.5" fill="#1a0a12"/>
        <circle cx="177" cy="226" r="2.5" fill="#1a0a12"/>
        <!-- Sad mouth -->
        <path d="M161 238 Q170 234 179 238" stroke="#1a0a12" stroke-width="2" fill="none" stroke-linecap="round"/>
        <!-- Tear -->
        <ellipse cx="161" cy="232" rx="2" ry="3" fill="#6090e0" opacity="0.7"/>
        <!-- Phone dark -->
        <rect x="110" y="258" width="50" height="80" rx="6" fill="#0a0818" stroke="#3a3060" stroke-width="2" opacity="0.7"/>
        <!-- No signal icon -->
        <text x="300" y="280" font-size="30" fill="#c0273d" opacity="0.5">📵</text>
        <!-- Floating memory -->
        <circle cx="300" cy="170" r="35" fill="#1a1040" stroke="#5a40c0" stroke-width="1.5" opacity="0.5" stroke-dasharray="4 4"/>
        <text x="283" y="178" font-size="24" fill="white" opacity="0.4">🌹</text>
      </svg>
      <div class="caption top" style="text-align:center">...sino porque necesitaba pausa.</div>
      <div class="bubble bottom-right" style="bottom:20px;right:10px;font-size:0.8rem;max-width:60%;background:rgba(90,64,192,0.15);border-color:#5a40c0;color:white">
        Te recuerdo... 🌙
      </div>
    </div>
  </div>

  <!-- ─────────── CAPÍTULO 3: 2019 ─────────── -->
  <div class="chapter-divider" style="background:#2a4820">
    <span class="year">2019</span>
    <h2>✦ El Gran Regreso ✦</h2>
    <span class="year">🌅</span>
  </div>

  <div class="panel panel-full scene-return" style="min-height:280px">
    <svg class="panel-art" viewBox="0 0 900 280" fill="none">
      <rect width="900" height="280" fill="#100800"/>
      <!-- Sunrise gradient -->
      <defs>
        <radialGradient id="sunrise" cx="50%" cy="100%" r="60%">
          <stop offset="0%" stop-color="#f0a020" stop-opacity="0.5"/>
          <stop offset="40%" stop-color="#c05020" stop-opacity="0.3"/>
          <stop offset="100%" stop-color="#100800" stop-opacity="0"/>
        </radialGradient>
      </defs>
      <rect width="900" height="280" fill="url(#sunrise)"/>
      <!-- Sun rising -->
      <circle cx="450" cy="280" r="120" fill="#f0a020" opacity="0.3"/>
      <circle cx="450" cy="280" r="80" fill="#f0c040" opacity="0.4"/>
      <circle cx="450" cy="280" r="50" fill="#f0e060" opacity="0.5"/>
      <!-- Sun rays -->
      <line x1="450" y1="160" x2="450" y2="130" stroke="#f0c040" stroke-width="3" opacity="0.4"/>
      <line x1="380" y1="200" x2="360" y2="180" stroke="#f0c040" stroke-width="2" opacity="0.3"/>
      <line x1="520" y1="200" x2="540" y2="180" stroke="#f0c040" stroke-width="2" opacity="0.3"/>
      <!-- Birds -->
      <path d="M200 80 Q210 72 220 80 Q230 72 240 80" stroke="white" stroke-width="2" fill="none" opacity="0.6"/>
      <path d="M650 70 Q660 62 670 70 Q680 62 690 70" stroke="white" stroke-width="2" fill="none" opacity="0.6"/>
      <!-- Phoenix feathers suggestion -->
      <path d="M380 150 Q420 100 460 150 Q500 100 540 150" stroke="#f0a020" stroke-width="2" fill="none" opacity="0.4"/>
      <!-- Running figures -->
      <!-- Boy running right -->
      <circle cx="280" cy="160" r="24" fill="#d4a843" stroke="#1a0a12" stroke-width="2.5"/>
      <circle cx="273" cy="155" r="3" fill="#1a0a12"/>
      <circle cx="287" cy="155" r="3" fill="#1a0a12"/>
      <path d="M271 168 Q280 175 289 168" stroke="#1a0a12" stroke-width="2" fill="none" stroke-linecap="round"/>
      <rect x="260" y="184" width="40" height="52" rx="5" fill="#c0273d" stroke="#1a0a12" stroke-width="2"/>
      <!-- Running arms/legs -->
      <line x1="262" y1="195" x2="240" y2="210" stroke="#d4a843" stroke-width="3" stroke-linecap="round"/>
      <line x1="298" y1="192" x2="315" y2="205" stroke="#d4a843" stroke-width="3" stroke-linecap="round"/>
      <line x1="265" y1="236" x2="250" y2="258" stroke="#1a0a12" stroke-width="3" stroke-linecap="round"/>
      <line x1="295" y1="234" x2="318" y2="252" stroke="#1a0a12" stroke-width="3" stroke-linecap="round"/>
      <!-- Speed lines -->
      <line x1="160" y1="165" x2="240" y2="162" stroke="white" stroke-width="1.5" opacity="0.3"/>
      <line x1="150" y1="180" x2="235" y2="177" stroke="white" stroke-width="1" opacity="0.2"/>
      <!-- Girl running left -->
      <circle cx="620" cy="158" r="24" fill="#f0cc7a" stroke="#1a0a12" stroke-width="2.5"/>
      <path d="M596 153 Q594 178 598 195" fill="#1a0a12"/>
      <path d="M644 153 Q646 178 642 195" fill="#1a0a12"/>
      <path d="M596 150 Q620 142 644 150" fill="#1a0a12"/>
      <circle cx="613" cy="153" r="3" fill="#1a0a12"/>
      <circle cx="627" cy="153" r="3" fill="#1a0a12"/>
      <path d="M611 166 Q620 174 629 166" stroke="#1a0a12" stroke-width="2" fill="none" stroke-linecap="round"/>
      <!-- Blush running -->
      <circle cx="609" cy="161" r="6" fill="#e87090" opacity="0.4"/>
      <circle cx="631" cy="161" r="6" fill="#e87090" opacity="0.4"/>
      <rect x="600" y="182" width="40" height="52" rx="5" fill="#8b1a4a" stroke="#1a0a12" stroke-width="2"/>
      <line x1="602" y1="192" x2="578" y2="207" stroke="#f0cc7a" stroke-width="3" stroke-linecap="round"/>
      <line x1="638" y1="194" x2="660" y2="207" stroke="#f0cc7a" stroke-width="3" stroke-linecap="round"/>
      <!-- Speed lines girl -->
      <line x1="660" y1="163" x2="740" y2="160" stroke="white" stroke-width="1.5" opacity="0.3"/>
      <line x1="665" y1="178" x2="748" y2="175" stroke="white" stroke-width="1" opacity="0.2"/>
      <!-- Big heart they're running toward -->
      <path d="M450 110 C450 94 430 78 414 90 C402 100 402 118 414 130 L450 164 L486 130 C498 118 498 100 486 90 C470 78 450 94 450 110Z" fill="#c0273d" stroke="#1a0a12" stroke-width="3"/>
      <!-- Stars/sparkles around heart -->
      <text x="355" y="100" font-size="20" fill="#d4a843">✨</text>
      <text x="510" y="100" font-size="20" fill="#d4a843">✨</text>
    </svg>
    <div class="sfx" style="color:#f0cc7a;top:15px;left:50%;transform:translateX(-50%);font-size:clamp(1.8rem,5vw,3.5rem)">¡VOLVIERON! 💫</div>
    <div class="caption bottom dark" style="text-align:center">Como el ave fénix... más fuertes, más enamorados que nunca. 🔥</div>
  </div>

  <!-- ─────────── CAPÍTULO 4: PANDEMIA 2020 ─────────── -->
  <div class="chapter-divider" style="background:#101038">
    <span class="year">2020</span>
    <h2>✦ Amor en la Tormenta ✦</h2>
    <span class="year">🕯️</span>
  </div>

  <div class="grid grid-2">
    <div class="panel scene-pandemic">
      <svg class="panel-art" viewBox="0 0 400 260" fill="none">
        <rect width="400" height="260" fill="#080818"/>
        <!-- Window closed -->
        <rect x="30" y="30" width="120" height="150" rx="4" fill="#101828" stroke="#2a3060" stroke-width="2"/>
        <!-- Virus shapes outside -->
        <circle cx="90" cy="105" r="15" fill="none" stroke="#c0273d" stroke-width="1.5" opacity="0.4"/>
        <line x1="90" y1="85" x2="90" y2="78" stroke="#c0273d" stroke-width="1.5" opacity="0.4"/>
        <line x1="105" y1="90" x2="110" y2="84" stroke="#c0273d" stroke-width="1.5" opacity="0.4"/>
        <line x1="90" y1="125" x2="90" y2="132" stroke="#c0273d" stroke-width="1.5" opacity="0.4"/>
        <line x1="75" y1="90" x2="70" y2="84" stroke="#c0273d" stroke-width="1.5" opacity="0.4"/>
        <!-- Candle -->
        <rect x="280" y="160" width="16" height="60" rx="2" fill="#f0e0c0"/>
        <ellipse cx="288" cy="155" rx="8" ry="10" fill="#f0c040"/>
        <ellipse cx="288" cy="152" rx="4" ry="6" fill="#f0e080"/>
        <ellipse cx="288" cy="150" rx="2" ry="3" fill="white"/>
        <!-- Candle glow -->
        <ellipse cx="288" cy="160" rx="50" ry="40" fill="#f0c040" opacity="0.06"/>
        <!-- Two figures together on couch -->
        <rect x="160" y="195" width="200" height="60" rx="10" fill="#1a1840"/>
        <circle cx="220" cy="180" r="20" fill="#d4a843" stroke="#1a0a12" stroke-width="2"/>
        <circle cx="213" cy="176" r="2.5" fill="#1a0a12"/>
        <circle cx="227" cy="176" r="2.5" fill="#1a0a12"/>
        <path d="M212 187 Q220 193 228 187" stroke="#1a0a12" stroke-width="1.8" fill="none" stroke-linecap="round"/>
        <circle cx="285" cy="178" r="20" fill="#f0cc7a" stroke="#1a0a12" stroke-width="2"/>
        <path d="M265 173 Q263 193 267 205" fill="#1a0a12"/>
        <path d="M305 173 Q307 193 303 205" fill="#1a0a12"/>
        <path d="M265 170 Q285 163 305 170" fill="#1a0a12"/>
        <circle cx="279" cy="174" r="2.5" fill="#1a0a12"/>
        <circle cx="291" cy="174" r="2.5" fill="#1a0a12"/>
        <path d="M277 186 Q285 192 293 186" stroke="#1a0a12" stroke-width="1.8" fill="none" stroke-linecap="round"/>
        <!-- Hearts -->
        <text x="240" y="160" font-size="20" fill="#c0273d" opacity="0.8">💕</text>
        <text x="150" y="150" font-size="14" fill="#c0273d" opacity="0.5">❤️</text>
      </svg>
      <div class="caption top dark">🌍 El mundo se detuvo...</div>
      <div class="caption bottom" style="text-align:center">...pero su amor no. 🕯️</div>
    </div>

    <div class="panel scene-pandemic" style="background:linear-gradient(160deg,#0a0820 0%,#101838 100%)">
      <svg class="panel-art" viewBox="0 0 400 260" fill="none">
        <rect width="400" height="260" fill="#0a0820"/>
        <!-- Phone video call -->
        <rect x="100" y="60" width="200" height="150" rx="12" fill="#1a1840" stroke="#5a40c0" stroke-width="3"/>
        <rect x="112" y="75" width="176" height="120" rx="6" fill="#2a2060"/>
        <!-- Two faces on screen -->
        <circle cx="170" cy="130" r="28" fill="#d4a843" opacity="0.9"/>
        <circle cx="163" cy="125" r="3" fill="#1a0a12"/>
        <circle cx="177" cy="125" r="3" fill="#1a0a12"/>
        <path d="M161 137 Q170 143 179 137" stroke="#1a0a12" stroke-width="2" fill="none" stroke-linecap="round"/>
        <circle cx="240" cy="130" r="28" fill="#f0cc7a" opacity="0.9"/>
        <circle cx="233" cy="125" r="3" fill="#1a0a12"/>
        <circle cx="247" cy="125" r="3" fill="#1a0a12"/>
        <path d="M231 137 Q240 143 249 137" stroke="#1a0a12" stroke-width="2" fill="none" stroke-linecap="round"/>
        <!-- Hearts on screen -->
        <text x="195" y="115" font-size="18" fill="#c0273d" opacity="0.9">💕</text>
        <!-- Screen glow -->
        <ellipse cx="200" cy="135" rx="100" ry="80" fill="#5a40c0" opacity="0.05"/>
        <!-- Anniversary ribbon -->
        <rect x="130" y="25" width="140" height="28" rx="4" fill="#d4a843" stroke="#1a0a12" stroke-width="2"/>
        <text x="145" y="45" font-family="Arial" font-size="13" font-weight="bold" fill="#1a0a12">🎂 3er Aniversario</text>
      </svg>
      <div class="caption bottom dark" style="text-align:center">Tercer aniversario... juntos aunque lejos. 💻❤️</div>
    </div>
  </div>

  <!-- ─────────── ANIVERSARIOS STRIP ─────────── -->
  <div class="chapter-divider" style="background:#1a0a30">
    <span class="year">2021</span>
    <h2>✦ Los Años del Amor ✦</h2>
    <span class="year">2025</span>
  </div>

  <div class="anni-strip">
    <div class="anni-panel" style="background:linear-gradient(160deg,#1a1040,#0a0820)">
      <span class="emoji">🌸</span>
      <span class="year-num">2021</span>
      <span class="ordinal">4to Aniversario</span>
      <span style="font-size:0.7rem;color:rgba(255,255,255,0.6);font-family:'Caveat',cursive">Como flores que brotan tras el invierno</span>
    </div>
    <div class="anni-panel" style="background:linear-gradient(160deg,#0a2010,#0a1808)">
      <span class="emoji">⭐</span>
      <span class="year-num">2022</span>
      <span class="ordinal">5to Aniversario</span>
      <span style="font-size:0.7rem;color:rgba(255,255,255,0.6);font-family:'Caveat',cursive">Cinco capítulos de amor</span>
    </div>
    <div class="anni-panel" style="background:linear-gradient(160deg,#100820,#080818)">
      <span class="emoji">🌙</span>
      <span class="year-num">2023</span>
      <span class="ordinal">6to Aniversario</span>
      <span style="font-size:0.7rem;color:rgba(255,255,255,0.6);font-family:'Caveat',cursive">Seis lunas llenas de amor</span>
    </div>
    <div class="anni-panel" style="background:linear-gradient(160deg,#200808,#180508)">
      <span class="emoji">🔥</span>
      <span class="year-num">2024</span>
      <span class="ordinal">7mo Aniversario</span>
      <span style="font-size:0.7rem;color:rgba(255,255,255,0.6);font-family:'Caveat',cursive">Siete años de fuego eterno</span>
    </div>
    <div class="anni-panel" style="background:linear-gradient(160deg,#1a0818,#100510)">
      <span class="emoji">🌹</span>
      <span class="year-num">2025</span>
      <span class="ordinal">8vo Aniversario</span>
      <span style="font-size:0.7rem;color:rgba(255,255,255,0.6);font-family:'Caveat',cursive">Ocho años de historia</span>
    </div>
    <div class="anni-panel" style="background:linear-gradient(160deg,#2a1000,#1a0a00);border: 3px solid #d4a843">
      <span class="emoji">👑</span>
      <span class="year-num" style="font-size:1.3rem;color:#d4a843">2026</span>
      <span class="ordinal" style="color:#f0cc7a">¡IX Aniversario!</span>
      <span style="font-size:0.75rem;color:#f0cc7a;font-family:'Caveat',cursive;font-weight:700">HOY 💕</span>
    </div>
  </div>

  <!-- ─────────── PÁGINA FINAL ─────────── -->
  <div class="chapter-divider" style="background:linear-gradient(90deg,#1a0830,#8b1a2f,#1a0830)">
    <span class="year">27 Mayo</span>
    <h2>✦ IX Aniversario · 2026 ✦</h2>
    <span class="year">🌹</span>
  </div>

  <div class="final-page">
    <svg style="position:absolute;inset:0;width:100%;height:100%;opacity:0.15" viewBox="0 0 900 400" fill="none">
      <!-- Stars -->
      <circle cx="50" cy="50" r="2" fill="white"/>
      <circle cx="200" cy="30" r="1.5" fill="white"/>
      <circle cx="400" cy="60" r="2" fill="white"/>
      <circle cx="600" cy="25" r="1.5" fill="white"/>
      <circle cx="800" cy="55" r="2" fill="white"/>
      <circle cx="100" cy="200" r="1.5" fill="white"/>
      <circle cx="750" cy="180" r="2" fill="white"/>
      <circle cx="450" cy="350" r="1.5" fill="white"/>
      <!-- Big decorative heart -->
      <path d="M450 160 C450 136 422 112 398 128 C378 142 378 168 398 188 L450 236 L502 188 C522 168 522 142 502 128 C478 112 450 136 450 160Z" fill="#c0273d" opacity="0.4"/>
    </svg>

    <h2>¡FELIZ IX<br>ANIVERSARIO! 🎉</h2>

    <span class="final-hearts">❤️ 🌹 ❤️</span>

    <p>Nueve años desde aquel «sí» a las 7 PM del 27 de mayo de 2017...</p>
    <p>Gracias por volver. Por quedarte. Por ser mi historia favorita. 💕</p>
    <p><em>«Ninguna distancia fue suficiente para apagar lo que construimos juntos.»</em></p>

    <span class="final-hearts">💫 💖 💫</span>

    <div class="to-be-continued">✦ Y LA HISTORIA CONTINÚA... ✦</div>
  </div>

</div>

</body>
</html>
