<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <meta name="theme-color" content="#0d0716">
  <meta name="description" content="A private place for your family's photos, chats, games and memories.">
  <title>Family Together</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,600;0,800;1,600&display=swap" rel="stylesheet">
  <style>
/* ============ Family Together : 3D website ============ */
:root {
  --bg: #0d0716; --bg2: #1a0f2e;
  --ink: #f6eefc; --muted: #b9a8cc;
  --pink: #ff5fa2; --violet: #7b61ff; --gold: #ffd27a; --teal: #3fe0d0;
  --glass: rgba(255, 255, 255, .06); --line: rgba(255, 255, 255, .13);
  --serif: "Playfair Display", Georgia, serif;
  --sans: Inter, system-ui, -apple-system, "Segoe UI", sans-serif;
}
* { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
html { scroll-behavior: smooth; }
body {
  background: var(--bg); color: var(--ink); font-family: var(--sans);
  line-height: 1.55; overflow-x: clip; -webkit-font-smoothing: antialiased;
}
a { color: inherit; text-decoration: none; }
button { font: inherit; color: inherit; cursor: pointer; border: 0; background: none; }
[hidden] { display: none !important; }
em { font-family: var(--serif); font-style: italic; font-weight: 600;
  background: linear-gradient(120deg, var(--pink), var(--gold)); -webkit-background-clip: text; background-clip: text; color: transparent; }

/* ---------- background ---------- */
.bg { position: fixed; inset: 0; z-index: -2; overflow: hidden;
  background:
    radial-gradient(1100px 800px at 85% -10%, #2d1556 0%, transparent 60%),
    radial-gradient(900px 700px at -5% 105%, #3b1042 0%, transparent 60%),
    linear-gradient(180deg, var(--bg), var(--bg2)); }
.orb { position: absolute; border-radius: 50%; filter: blur(80px); opacity: .5; animation: drift 20s ease-in-out infinite alternate; }
.o1 { width: 46vw; height: 46vw; left: -10vw; top: 6vh; background: #7b61ff; }
.o2 { width: 38vw; height: 38vw; right: -8vw; top: 38vh; background: #ff5fa2; animation-duration: 26s; }
.o3 { width: 34vw; height: 34vw; left: 30vw; bottom: -12vh; background: #3fe0d0; opacity: .28; animation-duration: 31s; }
@keyframes drift { to { transform: translate3d(6vw, -5vh, 0) scale(1.15); } }
.grain { position: absolute; inset: 0; opacity: .06; mix-blend-mode: overlay;
  background-image: repeating-radial-gradient(circle at 17% 32%, #fff 0, #fff 1px, transparent 1px, transparent 3px); }
.cursor-glow { position: fixed; left: 0; top: 0; width: 420px; height: 420px; margin: -210px 0 0 -210px; z-index: -1; pointer-events: none;
  background: radial-gradient(circle, rgba(255, 95, 162, .20), transparent 65%); transition: opacity .3s; opacity: 0; will-change: transform; }
.progress { position: fixed; left: 0; top: 0; right: 0; height: 3px; z-index: 60; }
.progress i { display: block; height: 100%; width: 100%; transform-origin: 0 50%; transform: scaleX(0);
  background: linear-gradient(90deg, var(--violet), var(--pink), var(--gold)); }

/* ---------- nav ---------- */
.nav { position: fixed; z-index: 50; left: 50%; top: 14px; transform: translateX(-50%); width: min(94vw, 1100px);
  display: flex; align-items: center; justify-content: space-between; gap: 12px; padding: 8px 12px 8px 10px;
  background: rgba(20, 12, 36, .55); border: 1px solid var(--line); border-radius: 999px;
  backdrop-filter: blur(16px); -webkit-backdrop-filter: blur(16px); transition: background .3s, box-shadow .3s; }
.nav.scrolled { background: rgba(20, 12, 36, .8); box-shadow: 0 10px 40px rgba(0, 0, 0, .4); }
.brand { display: flex; align-items: center; gap: 10px; font-weight: 700; letter-spacing: .01em; }
.brand img { width: 34px; height: 34px; border-radius: 50%; object-fit: cover; border: 2px solid rgba(255, 255, 255, .5); }
.links { display: flex; gap: 22px; color: var(--muted); font-size: 14px; }
.links a:hover { color: var(--ink); }

/* ---------- buttons ---------- */
.btn { display: inline-flex; align-items: center; justify-content: center; gap: 8px; padding: 13px 22px; border-radius: 999px;
  font-weight: 600; font-size: 15px; transition: transform .2s, box-shadow .3s, background .3s; }
.btn.small { padding: 8px 16px; font-size: 13px; }
.btn.primary { background: linear-gradient(135deg, var(--violet), var(--pink)); color: #fff; box-shadow: 0 10px 30px rgba(255, 95, 162, .35); }
.btn.primary:hover { transform: translateY(-2px) scale(1.03); box-shadow: 0 16px 40px rgba(255, 95, 162, .5); }
.btn.ghost { background: var(--glass); border: 1px solid var(--line); }
.btn.ghost:hover { background: rgba(255, 255, 255, .14); transform: translateY(-2px); }
.btn.danger { background: rgba(255, 80, 80, .18); border: 1px solid rgba(255, 80, 80, .5); color: #ff9a9a; }

/* ---------- hero ---------- */
.eyebrow { font-size: 12px; letter-spacing: .22em; text-transform: uppercase; color: var(--gold); margin-bottom: 14px; font-weight: 600; }
.hero { min-height: 100vh; min-height: 100svh; display: grid; grid-template-columns: 1.05fr 1fr; align-items: center; gap: 2rem; padding: 110px 6vw 60px; max-width: 1300px; margin: 0 auto; }
.hero h1 { font-family: var(--serif); font-weight: 800; font-size: clamp(46px, 8vw, 104px); line-height: 1; letter-spacing: -.02em; }
.hero h1 em { display: block; }
.lead { color: var(--muted); font-size: clamp(16px, 2vw, 19px); max-width: 30em; margin: 22px 0 30px; }
.cta { display: flex; flex-wrap: wrap; gap: 12px; }
.scroll-hint { margin-top: 46px; display: flex; align-items: center; gap: 12px; color: var(--muted); font-size: 12px; letter-spacing: .2em; text-transform: uppercase; }
.scroll-hint span { width: 22px; height: 36px; border: 2px solid var(--muted); border-radius: 14px; position: relative; }
.scroll-hint span::after { content: ""; position: absolute; left: 50%; top: 6px; width: 4px; height: 8px; margin-left: -2px; border-radius: 2px; background: var(--pink); animation: wheel 1.6s ease-in-out infinite; }
@keyframes wheel { 0% { opacity: 1; transform: translateY(0); } 100% { opacity: 0; transform: translateY(14px); } }

.hero-stage { perspective: 1400px; height: min(72vh, 640px); display: grid; place-items: center; }
.hero-cards { position: relative; width: min(82vw, 440px); height: 100%; transform-style: preserve-3d;
  transform: rotateX(var(--hy, 6deg)) rotateY(var(--hx, -16deg)); transition: transform .25s ease-out; }
.hcard { position: absolute; border-radius: 24px; overflow: hidden; background: #241636; border: 1px solid rgba(255, 255, 255, .2);
  box-shadow: 0 40px 90px rgba(0, 0, 0, .6), 0 0 0 6px rgba(255, 255, 255, .04); animation: float 8s ease-in-out infinite; }
.hcard img { width: 100%; height: 100%; object-fit: cover; display: block; }
.hc1 { --tz: 130px; --rz: 0deg; width: 64%; height: 58%; left: 18%; top: 20%; }
.hc2 { --tz: -30px; --rz: -9deg; width: 46%; height: 40%; left: -4%; top: 4%; animation-duration: 9.5s; animation-delay: -2s; }
.hc3 { --tz: 50px; --rz: 8deg; width: 46%; height: 40%; right: -6%; bottom: 2%; animation-duration: 10.5s; animation-delay: -4s; }
@keyframes float {
  0%, 100% { transform: translateZ(var(--tz)) rotateZ(var(--rz)) translateY(0); }
  50% { transform: translateZ(var(--tz)) rotateZ(var(--rz)) translateY(-16px); }
}
.chip3d { position: absolute; width: 58px; height: 58px; border-radius: 18px; display: grid; place-items: center; font-size: 28px;
  background: rgba(255, 255, 255, .1); border: 1px solid var(--line); backdrop-filter: blur(10px); -webkit-backdrop-filter: blur(10px);
  box-shadow: 0 20px 40px rgba(0, 0, 0, .4); animation: float 6s ease-in-out infinite; }
.cp1 { --tz: 220px; --rz: -6deg; left: 6%; bottom: 14%; }
.cp2 { --tz: 200px; --rz: 8deg; right: 4%; top: 10%; animation-delay: -2s; }
.cp3 { --tz: 250px; --rz: 0deg; left: 46%; top: -2%; animation-delay: -3.5s; }

/* ---------- section heads ---------- */
.sec-head { text-align: center; padding: 90px 6vw 36px; }
.sec-head h2, .ring-title h2 { font-family: var(--serif); font-weight: 800; font-size: clamp(34px, 5.5vw, 64px); line-height: 1.08; letter-spacing: -.01em; }
.sub { color: var(--muted); margin-top: 12px; }

/* ---------- collage ---------- */
.collage { display: grid; grid-template-columns: repeat(6, 1fr); grid-auto-rows: clamp(90px, 12vw, 172px); grid-auto-flow: dense; gap: 14px;
  perspective: 1300px; perspective-origin: 50% 25%; max-width: 1200px; margin: 0 auto; padding: 0 5vw 40px; }
.slot { transform-style: preserve-3d; min-width: 0; min-height: 0; }
.s-a { grid-column: span 3; grid-row: span 2; }
.s-b { grid-column: span 2; grid-row: span 1; }
.s-c { grid-column: span 1; grid-row: span 1; }
.s-d { grid-column: span 2; grid-row: span 2; }
.tile { width: 100%; height: 100%; transform-style: preserve-3d; will-change: transform, opacity; }
.face { position: relative; width: 100%; height: 100%; border-radius: 22px; overflow: hidden; cursor: pointer;
  background: var(--glass); border: 1px solid var(--line); box-shadow: 0 14px 40px rgba(0, 0, 0, .4);
  transform: perspective(900px) rotateX(var(--rx, 0deg)) rotateY(var(--ry, 0deg)) translateZ(var(--lift, 0px));
  transition: transform .18s ease-out, box-shadow .35s; }
.face:hover { --lift: 34px; box-shadow: 0 34px 80px rgba(255, 95, 162, .28), 0 14px 34px rgba(0, 0, 0, .55); }
.face::after { content: ""; position: absolute; inset: 0; pointer-events: none; opacity: 0; transition: opacity .3s;
  background: radial-gradient(circle at var(--mx, 50%) var(--my, 50%), rgba(255, 255, 255, .34), transparent 46%); }
.face:hover::after { opacity: 1; }
.face img { width: 100%; height: 100%; object-fit: cover; display: block; transition: transform .7s cubic-bezier(.2, .7, .2, 1); }
.face:hover img { transform: scale(1.09); }
.by { position: absolute; left: 12px; bottom: 12px; padding: 5px 11px; border-radius: 999px; font-size: 12px; font-weight: 600;
  background: rgba(13, 7, 22, .62); backdrop-filter: blur(8px); -webkit-backdrop-filter: blur(8px); border: 1px solid var(--line); }
.face.quote { display: grid; place-items: center; text-align: center; padding: 18px; cursor: default;
  background: linear-gradient(135deg, rgba(123, 97, 255, .55), rgba(255, 95, 162, .5)); }
.face.quote p { font-family: var(--serif); font-style: italic; font-weight: 600; font-size: clamp(15px, 2vw, 24px); line-height: 1.3; }
.face.emoji { display: grid; place-items: center; text-align: center; cursor: default;
  background: linear-gradient(135deg, rgba(255, 210, 122, .6), rgba(255, 95, 162, .45)); }
.face.emoji b { display: block; font-size: clamp(40px, 7vw, 84px); line-height: 1.1; }
.face.emoji span { font-family: var(--serif); font-weight: 600; font-size: clamp(13px, 1.6vw, 20px); }
.face.add { display: grid; place-items: center; text-align: center; border: 2px dashed rgba(255, 255, 255, .35); background: rgba(255, 255, 255, .04); }
.face.add b { display: block; font-size: clamp(30px, 4vw, 48px); line-height: 1; color: var(--pink); }
.face.add span { font-size: 13px; color: var(--muted); font-weight: 600; }

/* ---------- 3D memory ring (pinned scroll) ---------- */
.ring-sec { height: 340vh; position: relative; }
.ring-sticky { position: sticky; top: 0; height: 100vh; height: 100svh; display: grid; place-items: center; overflow: hidden; }
.ring-title { position: absolute; top: 12vh; left: 0; right: 0; text-align: center; z-index: 2; pointer-events: none; transition: opacity .2s; }
.ring-scene { perspective: 1500px; width: 100%; height: 100%; display: grid; place-items: center; }
.ring { position: relative; width: 0; height: 0; transform-style: preserve-3d; transform: translateY(6vh) rotateX(-7deg) rotateY(var(--a, 0deg)); }
.rcard { position: absolute; left: 0; top: 0; width: clamp(150px, 21vw, 270px); aspect-ratio: 3 / 4; border-radius: 20px; overflow: hidden;
  border: 1px solid rgba(255, 255, 255, .22); background: #241636; backface-visibility: hidden; -webkit-backface-visibility: hidden;
  box-shadow: 0 30px 70px rgba(0, 0, 0, .55); }
.rcard img { width: 100%; height: 100%; object-fit: cover; display: block; }
.rcard::after { content: ""; position: absolute; inset: 0; background: linear-gradient(180deg, transparent 55%, rgba(13, 7, 22, .55)); }
.ring-hint { position: absolute; bottom: 7vh; left: 0; right: 0; text-align: center; color: var(--muted); font-size: 12px; letter-spacing: .2em; text-transform: uppercase; }

/* ---------- features ---------- */
.features { padding-bottom: 110px; }
.fgrid { max-width: 1150px; margin: 0 auto; padding: 0 5vw; display: grid; grid-template-columns: repeat(auto-fit, minmax(235px, 1fr)); gap: 18px; perspective: 1200px; }
.fcard { text-align: left; position: relative; padding: 28px 24px; border-radius: 26px; background: var(--glass); border: 1px solid var(--line);
  backdrop-filter: blur(14px); -webkit-backdrop-filter: blur(14px); transform-style: preserve-3d; overflow: hidden;
  transform: perspective(900px) rotateX(var(--rx, 0deg)) rotateY(var(--ry, 0deg)) translateZ(var(--lift, 0px));
  transition: transform .18s ease-out, box-shadow .35s, border-color .3s; }
.fcard:hover { --lift: 24px; border-color: rgba(255, 95, 162, .55); box-shadow: 0 30px 70px rgba(123, 97, 255, .3); }
.fcard::after { content: ""; position: absolute; inset: 0; pointer-events: none; opacity: 0; transition: opacity .3s;
  background: radial-gradient(circle at var(--mx, 50%) var(--my, 50%), rgba(255, 255, 255, .16), transparent 55%); }
.fcard:hover::after { opacity: 1; }
.fcard .ico { display: grid; place-items: center; width: 64px; height: 64px; border-radius: 20px; font-size: 32px; margin-bottom: 18px;
  background: linear-gradient(135deg, rgba(123, 97, 255, .5), rgba(255, 95, 162, .5)); transform: translateZ(50px); box-shadow: 0 14px 30px rgba(0, 0, 0, .35); }
.fcard h3 { font-family: var(--serif); font-size: 24px; margin-bottom: 8px; transform: translateZ(34px); }
.fcard p { color: var(--muted); font-size: 14.5px; transform: translateZ(18px); }
.fcard .go { display: inline-block; margin-top: 16px; font-weight: 600; color: var(--pink); transform: translateZ(26px); }

/* ---------- footer ---------- */
.foot { display: flex; align-items: center; justify-content: center; gap: 16px; padding: 40px 6vw 60px; border-top: 1px solid var(--line); color: var(--muted); text-align: left; }
.foot img { width: 52px; height: 52px; border-radius: 50%; object-fit: cover; border: 2px solid rgba(255, 255, 255, .4); }
.foot b { color: var(--ink); }

/* ---------- lightbox ---------- */
.lightbox { position: fixed; inset: 0; z-index: 80; display: grid; place-items: center; background: rgba(8, 4, 16, .86);
  backdrop-filter: blur(14px); -webkit-backdrop-filter: blur(14px); perspective: 1400px; animation: fadeIn .25s; }
.lb-card { position: relative; max-width: 92vw; max-height: 84vh; display: flex; flex-direction: column; align-items: center; gap: 12px; animation: lbIn .5s cubic-bezier(.2, .8, .2, 1); }
.lb-card img { max-width: 92vw; max-height: 74vh; border-radius: 20px; object-fit: contain; box-shadow: 0 40px 100px rgba(0, 0, 0, .7); }
.lb-card figcaption { color: var(--muted); font-size: 14px; }
@keyframes lbIn { from { opacity: 0; transform: rotateY(-35deg) scale(.78); } to { opacity: 1; transform: none; } }
@keyframes fadeIn { from { opacity: 0; } }
.lb-x, .lb-nav { position: absolute; width: 48px; height: 48px; border-radius: 50%; font-size: 22px; background: var(--glass); border: 1px solid var(--line); z-index: 2; }
.lb-x { right: 18px; top: 18px; }
.lb-nav { top: 50%; margin-top: -24px; font-size: 30px; line-height: 1; }
.lb-nav.prev { left: 14px; } .lb-nav.next { right: 14px; }
.lb-x:hover, .lb-nav:hover { background: rgba(255, 255, 255, .16); }

/* ---------- join + toast ---------- */
.modal { position: fixed; inset: 0; z-index: 90; display: grid; place-items: center; background: rgba(8, 4, 16, .8); backdrop-filter: blur(12px); -webkit-backdrop-filter: blur(12px); padding: 20px; }
.sheet { width: min(420px, 100%); padding: 28px; border-radius: 28px; background: rgba(30, 20, 50, .9); border: 1px solid var(--line); display: grid; gap: 12px; animation: lbIn .5s cubic-bezier(.2, .8, .2, 1); }
.sheet h3 { font-family: var(--serif); font-size: 28px; }
.sheet p { color: var(--muted); font-size: 14px; }
.sheet input { font: inherit; color: var(--ink); background: rgba(255, 255, 255, .07); border: 1px solid var(--line); border-radius: 14px; padding: 13px 14px; outline: none; }
.sheet input:focus { border-color: var(--pink); }
.toast { position: fixed; left: 50%; bottom: 26px; transform: translateX(-50%); z-index: 100; padding: 11px 18px; border-radius: 999px; font-size: 14px;
  background: rgba(30, 20, 50, .95); border: 1px solid var(--line); box-shadow: 0 14px 40px rgba(0, 0, 0, .5); animation: fadeIn .2s; max-width: 90vw; text-align: center; }

/* ---------- responsive ---------- */
@media (max-width: 860px) {
  .hero { grid-template-columns: 1fr; padding-top: 100px; gap: 0; text-align: center; }
  .hero .lead { margin-left: auto; margin-right: auto; }
  .cta, .scroll-hint { justify-content: center; }
  .hero-stage { height: 52vh; margin-top: 10px; }
  .links { display: none; }
}
@media (max-width: 760px) {
  .collage { grid-template-columns: repeat(2, 1fr); grid-auto-rows: clamp(120px, 38vw, 190px); gap: 10px; }
  .s-a { grid-column: span 2; grid-row: span 2; }
  .s-b { grid-column: span 2; grid-row: span 1; }
  .s-c { grid-column: span 1; grid-row: span 1; }
  .s-d { grid-column: span 1; grid-row: span 2; }
}
@media (hover: none) { .cursor-glow { display: none; } }
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation: none !important; transition: none !important; }
  html { scroll-behavior: auto; }
}
  </style>
</head>
<body>
  <div class="bg" aria-hidden="true">
    <span class="orb o1"></span><span class="orb o2"></span><span class="orb o3"></span>
    <div class="grain"></div>
  </div>
  <div class="cursor-glow" id="glow" aria-hidden="true"></div>
  <div class="progress" aria-hidden="true"><i id="bar"></i></div>

  <header class="nav" id="nav">
    <a class="brand" href="#top"><img src="assets/logo.jpg" alt="Family Together logo"><span>Family Together</span></a>
    <nav class="links">
      <a href="#gallery">Gallery</a>
      <a href="#memories">Memories</a>
      <a href="#features">Features</a>
    </nav>
    <button class="btn ghost small" data-add>＋ Add photos</button>
  </header>

  <main id="top">
    <section class="hero" id="hero">
      <div class="hero-copy">
        <p class="eyebrow" id="eyebrow">Welcome home</p>
        <h1>Family <em>Together</em></h1>
        <p class="lead" id="lead">One private place for your family's photos, chats, games and memories.</p>
        <div class="cta">
          <a class="btn primary" href="#gallery">Explore our gallery</a>
          <button class="btn ghost" data-add>Add photos</button>
        </div>
        <div class="scroll-hint"><span></span>Scroll</div>
      </div>
      <div class="hero-stage" id="stage"><div class="hero-cards" id="heroCards"></div></div>
    </section>

    <section class="gallery" id="gallery">
      <div class="sec-head">
        <p class="eyebrow">Our gallery</p>
        <h2>Moments we <em>treasure</em></h2>
        <p class="sub" id="gallerySub">Scroll and watch every memory land.</p>
      </div>
      <div class="collage" id="collage"></div>
    </section>

    <section class="ring-sec" id="memories">
      <div class="ring-sticky">
        <div class="ring-title" id="ringTitle">
          <p class="eyebrow">Memory ring</p>
          <h2>Spin through <em>the years</em></h2>
        </div>
        <div class="ring-scene"><div class="ring" id="ring"></div></div>
        <p class="ring-hint">Keep scrolling to rotate</p>
      </div>
    </section>

    <section class="features" id="features">
      <div class="sec-head">
        <p class="eyebrow">Everything in one place</p>
        <h2>Made for <em>your family</em></h2>
      </div>
      <div class="fgrid">
        <button class="fcard" data-open="chat">
          <span class="ico">💬</span><h3>Family Chat</h3>
          <p>Messages, photos, GIFs, voice notes, videos, reactions and shared locations.</p>
          <span class="go">Open chat →</span>
        </button>
        <button class="fcard" data-open="games">
          <span class="ico">🎮</span><h3>Family Games</h3>
          <p>Geometry Dash, Block Blast and the online Tank Arena. Beat your family's scores.</p>
          <span class="go">Play now →</span>
        </button>
        <button class="fcard" data-open="ai">
          <span class="ico">🤖</span><h3>FAM.AI</h3>
          <p>Your family's friendly AI helper for recipes, homework, translations and ideas.</p>
          <span class="go">Ask FAM.AI →</span>
        </button>
        <button class="fcard" data-add>
          <span class="ico">📸</span><h3>Add Photos</h3>
          <p>Upload your pictures and watch them join the collage for the whole family.</p>
          <span class="go">Upload →</span>
        </button>
      </div>
    </section>
  </main>

  <footer class="foot">
    <img src="assets/logo.jpg" alt="Family Together logo">
    <p><b>Family Together</b><br><span>Made with ❤️ for the people we love.</span></p>
  </footer>

  <div class="lightbox" id="lb" hidden>
    <button class="lb-x" id="lbClose" aria-label="Close">✕</button>
    <button class="lb-nav prev" id="lbPrev" aria-label="Previous">‹</button>
    <figure class="lb-card" id="lbCard">
      <img id="lbImg" alt="Family photo">
      <figcaption id="lbCap"></figcaption>
      <button class="btn danger small" id="lbDel" hidden>Delete</button>
    </figure>
    <button class="lb-nav next" id="lbNext" aria-label="Next">›</button>
  </div>

  <div class="modal" id="join" hidden>
    <form class="sheet" id="joinForm">
      <h3>Join your family</h3>
      <p>Use the same name and family code as in the app.</p>
      <input id="jName" type="text" placeholder="Your name" autocomplete="off" required>
      <input id="jCode" type="text" placeholder="Family code" autocomplete="off" required>
      <button class="btn primary" type="submit">Enter</button>
    </form>
  </div>

  <div class="toast" id="toast" hidden></div>
  <input type="file" id="file" accept="image/*" multiple hidden>

  <!-- Add your Firebase web-app configuration below to enable shared family photos. -->
  <script>
    window.FIREBASE_CONFIG = {
      apiKey: "",
      authDomain: "",
      projectId: "",
      storageBucket: "",
      messagingSenderId: "",
      appId: ""
    };
  </script>
  <script>
/* Family Together : 3D family hub
   - hero with 3D parallax cards
   - collage whose tiles fly in with 3D motion as you scroll
   - pinned 3D "memory ring"
   - hover tilt + glare, lightbox, photo upload (shared through Firestore)
   Open from the Android app and the feature cards jump to the native screens. */
(() => {
  'use strict';

  /* ---------- helpers ---------- */
  const $ = (s, r = document) => r.querySelector(s);
  const $$ = (s, r = document) => Array.from(r.querySelectorAll(s));
  const clamp = (v, a, b) => Math.min(b, Math.max(a, v));
  const ease = t => 1 - Math.pow(1 - t, 3);
  const reduce = !!(window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches);
  const prng = seed => {
    let s = (seed * 9301 + 49297) % 233280;
    return () => { s = (s * 9301 + 49297) % 233280; return s / 233280; };
  };
  const store = {
    get(k) { try { return localStorage.getItem(k) || ''; } catch (e) { return ''; } },
    set(k, v) { try { localStorage.setItem(k, v); } catch (e) { /* ignore */ } }
  };

  const qs = new URLSearchParams(location.search);
  const inApp = qs.get('app') === '1' && !!(window.Android && typeof window.Android.open === 'function');
  const user = {
    name: (qs.get('name') || store.get('ft_name') || '').trim(),
    code: (qs.get('code') || store.get('ft_code') || '').trim().toLowerCase()
  };

  const SAMPLES = [
    { id: 'sample-1', src: 'assets/family-group.jpg', by: 'Family', sample: true },
    { id: 'sample-2', src: 'assets/662926532_4567052133516911_3093851966819696992_n.jpg', by: 'Family', sample: true },
    { id: 'sample-3', src: 'assets/957887033_2266843470844700_2766525105261476934_n.jpg', by: 'Family', sample: true },
    { id: 'sample-4', src: 'assets/958280969_2351312999060393_4230529171911166451_n.jpg', by: 'Family', sample: true },
    { id: 'sample-5', src: 'assets/957927128_1656324937554056_5052004897273654619_n.jpg', by: 'Family', sample: true },
    { id: 'sample-6', src: 'assets/952324676_2700445090404630_7561102859193702768_n.jpg', by: 'Family', sample: true },
    { id: 'sample-7', src: 'assets/958277176_1660067355337965_3532909361639466400_n.jpg', by: 'Family', sample: true }
  ];
  let photos = [];          // real photos from the family: {id, src, by, mine}
  let backend = null;       // set when Firebase is connected
  let slots = [];           // collage tiles
  let viewList = [];        // photos shown in the lightbox
  let lbIndex = 0;

  const isSample = () => photos.length === 0;
  const shown = () => (photos.length ? photos : SAMPLES);
  const pick = n => { const base = shown(); return Array.from({ length: n }, (_, i) => base[i % base.length]); };

  /* ---------- toast ---------- */
  let toastTimer = 0;
  function toast(msg, ms = 2600) {
    const t = $('#toast');
    t.textContent = msg; t.hidden = false;
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => { t.hidden = true; }, ms);
  }

  /* ---------- hover tilt with glare ---------- */
  function bindTilt(el, max, hitEl) {
    if (reduce) return;
    const hit = hitEl || el;
    el.addEventListener('pointermove', e => {
      if (e.pointerType === 'touch') return;
      const r = hit.getBoundingClientRect();
      const nx = (e.clientX - r.left) / r.width - 0.5;
      const ny = (e.clientY - r.top) / r.height - 0.5;
      el.style.setProperty('--ry', (nx * max * 2).toFixed(2) + 'deg');
      el.style.setProperty('--rx', (-ny * max * 2).toFixed(2) + 'deg');
      el.style.setProperty('--mx', ((nx + 0.5) * 100).toFixed(1) + '%');
      el.style.setProperty('--my', ((ny + 0.5) * 100).toFixed(1) + '%');
    });
    el.addEventListener('pointerleave', () => {
      el.style.setProperty('--rx', '0deg');
      el.style.setProperty('--ry', '0deg');
    });
  }

  /* ---------- hero ---------- */
  function renderHero() {
    const [a, b, c] = pick(3);
    $('#heroCards').innerHTML =
      `<div class="hcard hc2"><img src="${b.src}" alt=""></div>` +
      `<div class="hcard hc3"><img src="${c.src}" alt=""></div>` +
      `<div class="hcard hc1"><img src="${a.src}" alt=""></div>` +
      `<div class="chip3d cp1">💬</div><div class="chip3d cp2">🎮</div><div class="chip3d cp3">📸</div>`;
    const who = user.name ? `Welcome, ${user.name}` : 'Welcome home';
    $('#eyebrow').textContent = who;
    $('#lead').textContent = user.code
      ? `Family code: ${user.code}. Your private place for photos, chats, games and memories.`
      : 'One private place for your family\'s photos, chats, games and memories.';
  }

  /* ---------- collage ---------- */
  const SIZES = ['a', 'b', 'c', 'd', 'b', 'c', 'b', 'd', 'c', 'a', 'b', 'c', 'd', 'b', 'c', 'b'];
  const QUOTES = [
    'Home is wherever we are together.',
    'Every picture holds a thousand "I love yous".',
    'Family: where life begins and love never ends.',
    'The best memories are made with you.'
  ];

  function buildItems() {
    const list = isSample() ? pick(7) : photos;
    const items = [{ type: 'add' }];
    let q = 0;
    list.forEach((p, i) => {
      items.push({ type: 'photo', p });
      if (i === 1) items.push({ type: 'quote', text: QUOTES[q++ % QUOTES.length] });
      if (i === 4) items.push({ type: 'emoji' });
      if (i === 7 || i === 12 || i === 17) items.push({ type: 'quote', text: QUOTES[q++ % QUOTES.length] });
    });
    if (list.length < 4) {
      items.push({ type: 'emoji' });
      items.push({ type: 'quote', text: QUOTES[q++ % QUOTES.length] });
    }
    return items;
  }

  function renderCollage() {
    const root = $('#collage');
    root.innerHTML = '';
    slots = [];
    viewList = [];
    const items = buildItems();
    items.forEach((it, i) => {
      const slot = document.createElement('div');
      slot.className = 'slot s-' + SIZES[i % SIZES.length];
      const tile = document.createElement('div');
      tile.className = 'tile';
      const face = document.createElement('div');
      face.className = 'face ' + it.type;

      if (it.type === 'photo') {
        const idx = viewList.length;
        viewList.push(it.p);
        const img = new Image();
        img.alt = 'Family photo';
        img.decoding = 'async';
        img.loading = 'lazy';
        img.src = it.p.src;
        face.appendChild(img);
        const by = document.createElement('span');
        by.className = 'by';
        by.textContent = it.p.sample ? '✨ Sample photo' : '📸 ' + (it.p.by || 'Family');
        face.appendChild(by);
        face.addEventListener('click', () => openLb(idx));
      } else if (it.type === 'quote') {
        face.innerHTML = `<p>“${it.text}”</p>`;
      } else if (it.type === 'emoji') {
        face.innerHTML = '<div><b>👨‍👩‍👧‍👦</b><span>Our little world</span></div>';
      } else {
        face.innerHTML = '<div><b>＋</b><span>Add your photos</span></div>';
        face.addEventListener('click', openPicker);
      }

      tile.appendChild(face);
      slot.appendChild(tile);
      root.appendChild(slot);
      bindTilt(face, 11, slot);

      // each tile arrives from its own random 3D position
      const r = prng(i + 7);
      tile._fx = {
        rx: (r() - 0.5) * 100, ry: (r() - 0.5) * 120, rz: (r() - 0.5) * 26,
        tx: (r() - 0.5) * 520, ty: 150 + r() * 240, tz: -(260 + r() * 480)
      };
      slots.push(slot);
    });
    $('#gallerySub').textContent = isSample()
      ? 'These are sample photos. Tap “Add your photos” to make it yours.'
      : `${photos.length} ${photos.length === 1 ? 'photo' : 'photos'} shared by the family. Scroll and watch every memory land.`;
  }

  /* ---------- 3D memory ring ---------- */
  function layoutRing() {
    const ring = $('#ring');
    const cards = $$('.rcard', ring);
    if (!cards.length) return;
    const n = cards.length;
    const w = cards[0].offsetWidth || 220;
    const radius = Math.round(w / 2 / Math.tan(Math.PI / n)) + 26;
    cards.forEach((c, i) => {
      c.style.transform = `translate(-50%, -50%) rotateY(${(360 / n) * i}deg) translateZ(${radius}px)`;
    });
  }

  function renderRing() {
    const ring = $('#ring');
    const n = clamp(photos.length, 8, 14);
    ring.innerHTML = pick(n).map(p => `<div class="rcard"><img src="${p.src}" alt="" loading="lazy" decoding="async"></div>`).join('');
    layoutRing();
  }

  /* ---------- scroll-driven animation ---------- */
  let ticking = false;
  function onScroll() {
    if (!ticking) { ticking = true; requestAnimationFrame(update); }
  }

  function update() {
    ticking = false;
    const vh = innerHeight;
    const doc = document.documentElement;
    const max = Math.max(1, doc.scrollHeight - vh);
    $('#bar').style.transform = `scaleX(${clamp(scrollY / max, 0, 1).toFixed(4)})`;
    $('#nav').classList.toggle('scrolled', scrollY > 30);

    // collage tiles: fly in from 3D space, scroll-linked
    for (const slot of slots) {
      const tile = slot.firstElementChild;
      const r = slot.getBoundingClientRect();
      if (r.bottom < -260 || r.top > vh + 260) continue;
      if (reduce) { tile.style.opacity = '1'; continue; }
      const p = clamp((vh * 0.97 - r.top) / (vh * 0.52), 0, 1);
      const e = ease(p), q = 1 - e, f = tile._fx;
      tile.style.transform =
        `translate3d(${(f.tx * q).toFixed(1)}px, ${(f.ty * q).toFixed(1)}px, ${(f.tz * q).toFixed(1)}px) ` +
        `rotateX(${(f.rx * q).toFixed(1)}deg) rotateY(${(f.ry * q).toFixed(1)}deg) rotateZ(${(f.rz * q).toFixed(1)}deg) ` +
        `scale(${(0.8 + 0.2 * e).toFixed(3)})`;
      tile.style.opacity = clamp(e * 1.6, 0, 1).toFixed(3);
    }

    // memory ring rotates while its section is pinned
    const sec = $('#memories');
    const sr = sec.getBoundingClientRect();
    const total = Math.max(1, sr.height - vh);
    const prog = clamp(-sr.top / total, 0, 1);
    if (sr.bottom > -50 && sr.top < vh + 50) {
      $('#ring').style.setProperty('--a', (-prog * 330).toFixed(1) + 'deg');
      $('#ringTitle').style.opacity = String(clamp(1 - prog * 3.2, 0.06, 1));
    }

    // hero fades slightly as you leave it
    const hero = $('#hero');
    const hp = clamp(scrollY / (vh * 0.9), 0, 1);
    if (!reduce) hero.style.opacity = String(1 - hp * 0.55);
  }

  /* ---------- lightbox ---------- */
  function openLb(i) {
    if (!viewList.length) return;
    lbIndex = (i + viewList.length) % viewList.length;
    const p = viewList[lbIndex];
    $('#lbImg').src = p.src;
    $('#lbCap').textContent = p.sample ? 'Sample photo' : `Shared by ${p.by || 'family'}  •  ${lbIndex + 1} of ${viewList.length}`;
    $('#lbDel').hidden = !(p.mine && backend);
    const card = $('#lbCard');
    card.style.animation = 'none';
    void card.offsetWidth;
    card.style.animation = '';
    $('#lb').hidden = false;
  }
  function closeLb() { $('#lb').hidden = true; }

  /* ---------- upload ---------- */
  function openPicker() {
    if (!user.code) { showJoin(); return; }
    $('#file').click();
  }

  async function shrink(file, max = 1000, quality = 0.82) {
    let bmp;
    try { bmp = await createImageBitmap(file, { imageOrientation: 'from-image' }); }
    catch (e) {
      bmp = await new Promise((res, rej) => {
        const im = new Image();
        im.onload = () => res(im); im.onerror = rej;
        im.src = URL.createObjectURL(file);
      });
    }
    const w0 = bmp.width, h0 = bmp.height;
    const s = Math.min(1, max / Math.max(w0, h0));
    const c = document.createElement('canvas');
    c.width = Math.round(w0 * s); c.height = Math.round(h0 * s);
    c.getContext('2d').drawImage(bmp, 0, 0, c.width, c.height);
    let q = quality, url = c.toDataURL('image/jpeg', q);
    while (url.length > 600000 && q > 0.4) { q -= 0.1; url = c.toDataURL('image/jpeg', q); }
    return url;
  }

  async function handleFiles(files) {
    const list = Array.from(files).filter(f => f.type.startsWith('image/'));
    let done = 0;
    for (const f of list) {
      try {
        toast(`Uploading ${done + 1} of ${list.length}…`, 8000);
        const url = await shrink(f);
        if (backend) await backend.add(url);
        else photos.unshift({ id: 'local-' + Date.now() + done, src: url, by: user.name || 'You', mine: true });
        done++;
      } catch (e) {
        toast('Could not add that photo');
      }
    }
    if (!backend) renderAll();
    if (done) toast(done === 1 ? 'Photo added ✨' : `${done} photos added ✨`);
  }

  /* ---------- join sheet ---------- */
  function showJoin() {
    $('#jName').value = user.name; $('#jCode').value = user.code;
    $('#join').hidden = false;
  }

  /* ---------- Firebase (family photos shared by everyone) ---------- */
  async function connect() {
    const cfg = window.FIREBASE_CONFIG || {};
    if (!cfg.apiKey || !cfg.appId || !user.code) return;
    try {
      const base = 'https://www.gstatic.com/firebasejs/11.1.0/';
      const [appMod, authMod, fs] = await Promise.all([
        import(base + 'firebase-app.js'),
        import(base + 'firebase-auth.js'),
        import(base + 'firebase-firestore.js')
      ]);
      const app = appMod.initializeApp(cfg);
      const auth = authMod.getAuth(app);
      await authMod.signInAnonymously(auth);
      const uid = auth.currentUser.uid;
      const db = fs.getFirestore(app);
      const col = fs.collection(db, 'families', user.code, 'gallery');
      fs.onSnapshot(fs.query(col, fs.orderBy('ts', 'desc'), fs.limit(36)), snap => {
        photos = snap.docs.map(d => {
          const x = d.data();
          return { id: d.id, src: 'data:image/jpeg;base64,' + x.img, by: x.by || 'Family', mine: x.uid === uid };
        });
        renderAll();
      }, err => toast('Gallery: ' + (err.message || 'could not load')));
      backend = {
        async add(dataUrl) {
          await fs.addDoc(col, { img: dataUrl.split(',')[1], by: user.name || 'Family', uid, ts: fs.serverTimestamp() });
        },
        async remove(id) { await fs.deleteDoc(fs.doc(db, 'families', user.code, 'gallery', id)); }
      };
    } catch (e) {
      toast('Demo mode: ' + (e.message || 'could not connect'));
    }
  }

  /* ---------- wiring ---------- */
  function renderAll() {
    renderHero();
    renderCollage();
    renderRing();
    update();
  }

  function init() {
    renderAll();

    // 3D hero cards follow the pointer (bound once)
    if (!reduce) {
      $('#hero').addEventListener('pointermove', e => {
        if (e.pointerType === 'touch') return;
        const nx = e.clientX / innerWidth - 0.5, ny = e.clientY / innerHeight - 0.5;
        const cards = $('#heroCards');
        cards.style.setProperty('--hx', (-16 + nx * 26).toFixed(1) + 'deg');
        cards.style.setProperty('--hy', (6 - ny * 18).toFixed(1) + 'deg');
      });
    }

    $$('[data-add]').forEach(b => b.addEventListener('click', openPicker));
    $('#file').addEventListener('change', e => { handleFiles(e.target.files); e.target.value = ''; });

    $$('.fcard').forEach(c => {
      bindTilt(c, 9);
      const target = c.getAttribute('data-open');
      if (target) {
        c.addEventListener('click', () => {
          if (inApp) window.Android.open(target);
          else toast('Open Family Together on your phone to use this.');
        });
      }
    });

    $('#lbClose').addEventListener('click', closeLb);
    $('#lbPrev').addEventListener('click', () => openLb(lbIndex - 1));
    $('#lbNext').addEventListener('click', () => openLb(lbIndex + 1));
    $('#lb').addEventListener('click', e => { if (e.target.id === 'lb') closeLb(); });
    $('#lbDel').addEventListener('click', async () => {
      const p = viewList[lbIndex];
      if (p && backend && confirm('Delete this photo for everyone?')) {
        try { await backend.remove(p.id); closeLb(); toast('Photo deleted'); }
        catch (e) { toast('Could not delete'); }
      }
    });
    let sx = 0;
    $('#lbCard').addEventListener('pointerdown', e => { sx = e.clientX; });
    $('#lbCard').addEventListener('pointerup', e => {
      const dx = e.clientX - sx;
      if (Math.abs(dx) > 60) openLb(lbIndex + (dx < 0 ? 1 : -1));
    });
    addEventListener('keydown', e => {
      if ($('#lb').hidden) return;
      if (e.key === 'Escape') closeLb();
      if (e.key === 'ArrowRight') openLb(lbIndex + 1);
      if (e.key === 'ArrowLeft') openLb(lbIndex - 1);
    });

    $('#joinForm').addEventListener('submit', e => {
      e.preventDefault();
      user.name = $('#jName').value.trim();
      user.code = $('#jCode').value.trim().toLowerCase();
      store.set('ft_name', user.name); store.set('ft_code', user.code);
      $('#join').hidden = true;
      renderHero();
      connect();
    });

    // soft glow that follows the mouse
    const glow = $('#glow');
    addEventListener('pointermove', e => {
      if (e.pointerType === 'touch') return;
      glow.style.opacity = '1';
      glow.style.transform = `translate3d(${e.clientX}px, ${e.clientY}px, 0)`;
    });

    addEventListener('scroll', onScroll, { passive: true });
    addEventListener('resize', () => { layoutRing(); onScroll(); });

    if (!user.code) showJoin(); else connect();
  }

  if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', init);
  else init();
})();
  </script>
</body>
</html>
