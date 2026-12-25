<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Arunkumar S · Problem Solver & Code Thinker</title>
<meta name="description" content="Arunkumar S — Problem solver and code thinker. Learn → Build → Improve." />
<style>
  :root {
    --bg: #0b0d12;
    --bg-2: #11141c;
    --card: rgba(255,255,255,0.04);
    --line: rgba(255,255,255,0.08);
    --text: #e8ecf4;
    --muted: #8b93a7;
    --a1: #7c5cff;
    --a2: #22d3ee;
    --a3: #f472b6;
    --yellow: #facc15;
    --radius: 20px;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body {
    background: var(--bg);
    color: var(--text);
    font-family: "Segoe UI", system-ui, -apple-system, Roboto, "Helvetica Neue", Arial, sans-serif;
    line-height: 1.6;
    overflow-x: hidden;
    cursor: none;
  }
  a { color: inherit; text-decoration: none; }
  button { font: inherit; cursor: none; }
  ::selection { background: var(--a3); color: #000; }

  /* Background aurora */
  .aurora {
    position: fixed; inset: -20%; z-index: -2; pointer-events: none;
    background:
      radial-gradient(40% 40% at 20% 20%, rgba(124,92,255,.35), transparent 60%),
      radial-gradient(35% 35% at 80% 30%, rgba(34,211,238,.25), transparent 60%),
      radial-gradient(40% 40% at 60% 90%, rgba(244,114,182,.22), transparent 60%);
    filter: blur(60px);
    animation: drift 18s ease-in-out infinite alternate;
  }
  @keyframes drift {
    from { transform: translate3d(-3%, -2%, 0) rotate(0deg); }
    to   { transform: translate3d(3%, 2%, 0) rotate(8deg); }
  }
  .grid-bg {
    position: fixed; inset: 0; z-index: -1; pointer-events: none; opacity: .35;
    background-image:
      linear-gradient(var(--line) 1px, transparent 1px),
      linear-gradient(90deg, var(--line) 1px, transparent 1px);
    background-size: 56px 56px;
    mask-image: radial-gradient(ellipse at center, #000 30%, transparent 75%);
  }

  /* Custom cursor */
  .cursor-dot, .cursor-ring {
    position: fixed; top: 0; left: 0; pointer-events: none; z-index: 9999;
    border-radius: 50%; transform: translate(-50%, -50%);
  }
  .cursor-dot { width: 8px; height: 8px; background: var(--a2); }
  .cursor-ring {
    width: 38px; height: 38px; border: 2px solid rgba(34,211,238,.6);
    transition: width .25s, height .25s, background .25s, border-color .25s;
  }
  .cursor-ring.hover { width: 70px; height: 70px; background: rgba(244,114,182,.15); border-color: var(--a3); }
  @media (hover: none) { .cursor-dot, .cursor-ring { display: none; } body, button { cursor: auto; } }

  /* Progress bar */
  .progress {
    position: fixed; top: 0; left: 0; height: 3px; width: 0;
    background: linear-gradient(90deg, var(--a1), var(--a2), var(--a3));
    z-index: 1000;
  }

  /* Nav */
  nav {
    position: fixed; top: 16px; left: 50%; transform: translateX(-50%);
    z-index: 100; display: flex; gap: 6px; padding: 8px;
    background: rgba(17,20,28,.6); backdrop-filter: blur(16px);
    border: 1px solid var(--line); border-radius: 999px;
    animation: slideDown .8s cubic-bezier(.2,.8,.2,1) both;
  }
  nav a {
    padding: 8px 14px; border-radius: 999px; font-size: 14px; color: var(--muted);
    transition: all .25s;
  }
  nav a:hover, nav a.active { color: #fff; background: rgba(255,255,255,.08); }
  @keyframes slideDown { from { opacity: 0; transform: translate(-50%, -30px); } to { opacity: 1; transform: translate(-50%, 0); } }
  @media (max-width: 640px) { nav a { padding: 8px 9px; font-size: 13px; } }

  section { padding: 110px 24px; max-width: 1100px; margin: 0 auto; position: relative; }
  .eyebrow {
    display: inline-block; font-size: 13px; letter-spacing: .14em; text-transform: uppercase;
    color: var(--a2); margin-bottom: 14px; font-weight: 600;
  }
  h2 { font-size: clamp(30px, 4vw, 44px); line-height: 1.15; margin-bottom: 18px; letter-spacing: -.02em; }
  .lead { color: var(--muted); max-width: 620px; font-size: 17px; }

  /* Reveal */
  .reveal { opacity: 0; transform: translateY(40px); transition: opacity .8s ease, transform .8s cubic-bezier(.2,.8,.2,1); }
  .reveal.in { opacity: 1; transform: none; }

  /* Hero */
  .hero { min-height: 100vh; display: flex; align-items: center; padding-top: 120px; }
  .hero-inner { display: grid; grid-template-columns: 1.3fr 1fr; gap: 40px; align-items: center; width: 100%; }
  @media (max-width: 860px) { .hero-inner { grid-template-columns: 1fr; text-align: center; } .hero .lead { margin: 0 auto; } .hero-cta { justify-content: center; } }
  .hello { font-size: 18px; color: var(--muted); margin-bottom: 10px; }
  .wave { display: inline-block; animation: wave 2.2s infinite; transform-origin: 70% 70%; }
  @keyframes wave { 0%,60%,100% { transform: rotate(0); } 10%,30% { transform: rotate(14deg); } 20% { transform: rotate(-8deg); } 40% { transform: rotate(10deg); } 50% { transform: rotate(-4deg); } }
  .name {
    font-size: clamp(48px, 8vw, 92px); font-weight: 800; line-height: 1; letter-spacing: -.04em; margin-bottom: 18px;
    background: linear-gradient(120deg, #fff 20%, var(--a2) 50%, var(--a3) 80%);
    -webkit-background-clip: text; background-clip: text; color: transparent;
    background-size: 200% auto; animation: shine 6s linear infinite;
  }
  @keyframes shine { to { background-position: 200% center; } }
  .typed { font-size: clamp(20px, 2.6vw, 26px); color: #fff; min-height: 2.2em; margin-bottom: 18px; font-weight: 500; }
  .typed span { color: var(--yellow); }
  .caret { display: inline-block; width: 3px; height: 1em; background: var(--a2); margin-left: 4px; vertical-align: -3px; animation: blink 1s steps(2) infinite; }
  @keyframes blink { 50% { opacity: 0; } }

  .hero-cta { display: flex; gap: 14px; flex-wrap: wrap; margin-top: 28px; }
  .btn {
    position: relative; overflow: hidden; display: inline-flex; align-items: center; gap: 8px;
    padding: 14px 24px; border-radius: 14px; font-weight: 600; border: 1px solid var(--line);
    background: var(--card); color: var(--text); transition: transform .2s, box-shadow .3s, background .3s;
  }
  .btn:hover { transform: translateY(-3px) scale(1.02); box-shadow: 0 12px 30px rgba(124,92,255,.35); }
  .btn.primary { background: linear-gradient(120deg, var(--a1), var(--a3)); border: none; color: #fff; }
  .btn .arrow { transition: transform .3s; display: inline-block; }
  .btn:hover .arrow { transform: translateX(5px) rotate(-10deg); }

  .hero-visual { position: relative; height: 420px; display: flex; align-items: center; justify-content: center; }
  .blob {
    position: absolute; width: 320px; height: 320px; border-radius: 42% 58% 70% 30% / 45% 45% 55% 55%;
    background: conic-gradient(from 0deg, var(--a1), var(--a2), var(--a3), var(--a1));
    filter: blur(2px); opacity: .85; animation: morph 9s ease-in-out infinite, spin 14s linear infinite;
  }
  @keyframes morph {
    0%,100% { border-radius: 42% 58% 70% 30% / 45% 45% 55% 55%; }
    50% { border-radius: 60% 40% 30% 70% / 60% 30% 70% 40%; }
  }
  @keyframes spin { to { filter: blur(2px) hue-rotate(360deg); } }
  .avatar {
    position: relative; z-index: 2; width: 220px; height: 220px; border-radius: 50%;
    background: #0b0d12; border: 4px solid rgba(255,255,255,.15);
    display: flex; align-items: center; justify-content: center; font-size: 92px;
    animation: bob 3.6s ease-in-out infinite; user-select: none;
    transition: transform .3s;
  }
  .avatar:hover { transform: scale(1.08) rotate(-6deg); }
  .avatar.shake { animation: shake .5s; }
  @keyframes bob { 0%,100% { transform: translateY(0); } 50% { transform: translateY(-14px); } }
  @keyframes shake { 0%,100% { transform: translateX(0); } 20% { transform: translateX(-12px) rotate(-5deg); } 40% { transform: translateX(10px) rotate(4deg); } 60% { transform: translateX(-8px); } 80% { transform: translateX(6px); } }
  .orbit { position: absolute; font-size: 28px; z-index: 3; animation: orbit 12s linear infinite; }
  .orbit:nth-child(3) { animation-duration: 16s; animation-direction: reverse; }
  .orbit:nth-child(4) { animation-duration: 9s; }
  @keyframes orbit {
    from { transform: rotate(0deg) translateX(190px) rotate(0deg); }
    to   { transform: rotate(360deg) translateX(190px) rotate(-360deg); }
  }

  .scroll-hint { position: absolute; bottom: 30px; left: 50%; transform: translateX(-50%); color: var(--muted); font-size: 13px; }
  .scroll-hint::after { content: "↓"; display: block; text-align: center; font-size: 20px; animation: bounce 1.6s infinite; }
  @keyframes bounce { 0%,100% { transform: translateY(0); } 50% { transform: translateY(8px); } }

  /* About */
  .about-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 22px; margin-top: 50px; }
  @media (max-width: 760px) { .about-grid { grid-template-columns: 1fr; } }
  .card {
    position: relative; background: var(--card); border: 1px solid var(--line); border-radius: var(--radius);
    padding: 30px; backdrop-filter: blur(10px); transition: transform .35s, border-color .35s, box-shadow .35s;
    transform-style: preserve-3d;
  }
  .card:hover { border-color: rgba(124,92,255,.5); box-shadow: 0 20px 50px rgba(0,0,0,.4); }
  .card .icon { font-size: 34px; margin-bottom: 14px; display: inline-block; transition: transform .4s cubic-bezier(.3,1.6,.6,1); }
  .card:hover .icon { transform: rotate(-12deg) scale(1.25); }
  .card h3 { font-size: 20px; margin-bottom: 8px; }
  .card p { color: var(--muted); }

  .tags { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 16px; }
  .tag { font-size: 13px; padding: 5px 12px; border-radius: 999px; background: rgba(255,255,255,.06); border: 1px solid var(--line); }

  /* Marquee */
  .marquee { overflow: hidden; margin: 80px 0 10px; padding: 18px 0; border-block: 1px solid var(--line); background: rgba(255,255,255,.02); }
  .marquee-track { display: flex; gap: 48px; width: max-content; animation: scroll 28s linear infinite; }
  .marquee:hover .marquee-track { animation-play-state: paused; }
  .marquee-track span { font-size: 22px; font-weight: 700; color: transparent; -webkit-text-stroke: 1px rgba(255,255,255,.35); white-space: nowrap; transition: color .3s, -webkit-text-stroke-color .3s; }
  .marquee-track span:hover { color: var(--a2); -webkit-text-stroke-color: var(--a2); }
  @keyframes scroll { to { transform: translateX(-50%); } }

  /* Skills */
  .skills { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 20px; margin-top: 50px; }
  .skill-bar { margin-bottom: 18px; }
  .skill-bar .row { display: flex; justify-content: space-between; font-size: 15px; margin-bottom: 8px; }
  .skill-bar .row b { color: var(--a2); }
  .track { height: 10px; border-radius: 99px; background: rgba(255,255,255,.07); overflow: hidden; }
  .fill { height: 100%; width: 0; border-radius: 99px; background: linear-gradient(90deg, var(--a1), var(--a2)); transition: width 1.4s cubic-bezier(.2,.8,.2,1); }

  /* Projects */
  .projects { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 22px; margin-top: 50px; }
  .project { overflow: hidden; }
  .project .thumb {
    height: 150px; border-radius: 14px; margin-bottom: 20px; display: flex; align-items: center; justify-content: center;
    font-size: 54px; position: relative; overflow: hidden;
    background: linear-gradient(135deg, rgba(124,92,255,.5), rgba(34,211,238,.35));
  }
  .project .thumb::after {
    content: ""; position: absolute; inset: 0; background: linear-gradient(115deg, transparent 35%, rgba(255,255,255,.35) 50%, transparent 65%);
    transform: translateX(-100%); transition: transform .8s;
  }
  .project:hover .thumb::after { transform: translateX(100%); }
  .project:hover .thumb { animation: wiggle .6s; }
  @keyframes wiggle { 0%,100% { transform: rotate(0); } 25% { transform: rotate(-3deg); } 75% { transform: rotate(3deg); } }
  .project .link { display: inline-block; margin-top: 16px; color: var(--a2); font-weight: 600; font-size: 15px; }
  .project .link:hover { text-decoration: underline; }

  /* Stats */
  .stats-wrap { display: grid; gap: 22px; margin-top: 50px; }
  .stats-row { display: grid; grid-template-columns: 1fr 1fr; gap: 22px; }
  @media (max-width: 760px) { .stats-row { grid-template-columns: 1fr; } }
  .stats-row img { width: 100%; border-radius: var(--radius); border: 1px solid var(--line); transition: transform .4s; }
  .stats-row img:hover { transform: scale(1.02) rotate(-.5deg); }
  .streak img { width: 100%; max-width: 100%; border-radius: var(--radius); border: 1px solid var(--line); }

  /* Fun zone */
  .fun { text-align: center; }
  .fun-box {
    margin-top: 50px; padding: 50px 24px; border-radius: 28px; background: var(--card); border: 1px dashed rgba(255,255,255,.2);
    position: relative; overflow: hidden; min-height: 320px;
  }
  .score { font-size: 18px; margin-bottom: 20px; color: var(--muted); }
  .score b { color: var(--yellow); font-size: 26px; }
  .play-area { position: relative; height: 220px; }
  .bug {
    position: absolute; font-size: 38px; cursor: pointer; user-select: none; transition: transform .1s;
    animation: pop .4s cubic-bezier(.3,1.6,.6,1);
  }
  .bug:hover { transform: scale(1.2); }
  @keyframes pop { from { transform: scale(0); } to { transform: scale(1); } }
  .squash { animation: squash .3s forwards; }
  @keyframes squash { to { transform: scale(1.6, .1); opacity: 0; } }
  .hint { font-size: 14px; color: var(--muted); margin-top: 14px; }
  .quote-box { margin-top: 26px; font-size: 20px; font-style: italic; min-height: 60px; color: #fff; transition: opacity .4s; }
  .quote-box small { display: block; color: var(--muted); font-size: 14px; margin-top: 6px; font-style: normal; }

  .pill-btn {
    margin-top: 16px; padding: 12px 22px; border-radius: 999px; border: 1px solid var(--line);
    background: rgba(255,255,255,.06); color: #fff; transition: transform .2s, background .2s;
  }
  .pill-btn:hover { transform: scale(1.06) rotate(-2deg); background: rgba(244,114,182,.2); }

  .confetti { position: fixed; top: -20px; width: 10px; height: 14px; z-index: 999; pointer-events: none; animation: fall linear forwards; }
  @keyframes fall { to { transform: translateY(110vh) rotate(720deg); opacity: .4; } }

  /* Contact */
  .contact { text-align: center; }
  .contact .big-mail {
    display: inline-block; margin-top: 26px; font-size: clamp(22px, 4vw, 40px); font-weight: 700;
    background: linear-gradient(120deg, var(--a2), var(--a3)); -webkit-background-clip: text; background-clip: text; color: transparent;
    position: relative; transition: transform .3s;
  }
  .contact .big-mail:hover { transform: scale(1.04); }
  .socials { display: flex; gap: 14px; justify-content: center; margin-top: 30px; flex-wrap: wrap; }
  .socials a {
    width: 56px; height: 56px; border-radius: 16px; display: grid; place-items: center; font-size: 22px;
    background: var(--card); border: 1px solid var(--line); transition: transform .3s cubic-bezier(.3,1.6,.6,1), background .3s;
  }
  .socials a:hover { transform: translateY(-6px) rotate(-8deg); background: var(--a1); }

  footer { text-align: center; padding: 40px 20px 60px; color: var(--muted); font-size: 14px; border-top: 1px solid var(--line); }
  footer .heart { display: inline-block; color: var(--a3); animation: beat 1.2s infinite; }
  @keyframes beat { 0%,100% { transform: scale(1); } 15% { transform: scale(1.3); } 30% { transform: scale(1); } 45% { transform: scale(1.2); } }

  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after { animation: none !important; transition: none !important; }
    .reveal { opacity: 1; transform: none; }
  }
</style>
</head>
<body>

<div class="aurora"></div>
<div class="grid-bg"></div>
<div class="progress" id="progress"></div>
<div class="cursor-ring" id="ring"></div>
<div class="cursor-dot" id="dot"></div>

<nav id="nav">
  <a href="#home" class="active">Home</a>
  <a href="#about">About</a>
  <a href="#stack">Stack</a>
  <a href="#skills">Skills</a>
  <a href="#projects">Projects</a>
  <a href="#stats">Stats</a>
  <a href="#fun">Play</a>
  <a href="#contact">Contact</a>
</nav>

<!-- HERO -->
<section class="hero" id="home">
  <div class="hero-inner">
    <div>
      <p class="hello">Hey there <span class="wave">👋</span></p>
      <h1 class="name">Arunkumar S</h1>
      <div class="typed"><span id="typed"></span><span class="caret"></span></div>
      <p class="lead">💻 Exploring languages, frameworks & experiments.<br>🛠️ Working with code, APIs & logic. 📈 Growing every day through real projects.</p>
      <div class="hero-cta">
        <a class="btn primary" href="#projects">See my work <span class="arrow">→</span></a>
        <a class="btn" href="#contact">Let's talk <span class="arrow">✉</span></a>
      </div>
    </div>
    <div class="hero-visual">
      <div class="blob"></div>
      <div class="avatar" id="avatar" title="Click me!">🧑‍💻</div>
      <div class="orbit">🧠</div>
      <div class="orbit">⚡</div>
      <div class="orbit">🚀</div>
      <div class="orbit">🐛</div>
    </div>
  </div>
  <div class="scroll-hint">scroll</div>
</section>

<!-- ABOUT -->
<section id="about">
  <span class="eyebrow reveal">About me</span>
  <h2 class="reveal">Problem solver.<br>Code thinker.</h2>
  <p class="lead reveal">Learn → Build → Improve. I build projects one step at a time and grow through real work, not just tutorials.</p>
  <div class="about-grid">
    <div class="card reveal">
      <div class="icon">🧠</div>
      <h3>Problem Solver</h3>
      <p>I break messy problems into small pieces and keep going until the logic clicks.</p>
    </div>
    <div class="card reveal">
      <div class="icon">🔁</div>
      <h3>Learn → Build → Improve</h3>
      <p>Every project is a loop: learn something, ship it, then make it better.</p>
    </div>
    <div class="card reveal">
      <div class="icon">🤝</div>
      <h3>Open to collaboration</h3>
      <p>Always up for working on something new with people who love learning too.</p>
    </div>
    <div class="card reveal">
      <div class="icon">📈</div>
      <h3>Growing daily</h3>
      <p>Small, consistent steps. Today's experiment is tomorrow's project.</p>
    </div>
  </div>
</section>

<!-- MARQUEE -->
<div class="marquee" aria-hidden="true">
  <div class="marquee-track" id="marquee"></div>
</div>

<!-- STACK -->
<section id="stack">
  <span class="eyebrow reveal">Tech stack</span>
  <h2 class="reveal">Tools I use to build things</h2>
  <div class="tags reveal" style="margin-top:30px">
    <span class="tag">🐍 Python</span><span class="tag">☕ Java</span><span class="tag">🌐 HTML5</span>
    <span class="tag">🟨 JavaScript</span><span class="tag">🐼 Pandas</span><span class="tag">🔢 NumPy</span>
    <span class="tag">📊 Power BI</span><span class="tag">🎨 Canva</span><span class="tag">🔀 Git</span><span class="tag">🔌 APIs</span>
  </div>
</section>

<!-- SKILLS -->
<section id="skills">
  <span class="eyebrow reveal">Skill levels</span>
  <h2 class="reveal">What I'm sharpening</h2>
  <p class="lead reveal">Rough, honest numbers. I'll update them as I grow.</p>
  <div class="skills">
    <div class="card reveal skill-bar"><div class="row"><span>Python</span><b data-w="80">80%</b></div><div class="track"><div class="fill" data-w="80"></div></div></div>
    <div class="card reveal skill-bar"><div class="row"><span>Java</span><b data-w="65">65%</b></div><div class="track"><div class="fill" data-w="65"></div></div></div>
    <div class="card reveal skill-bar"><div class="row"><span>JavaScript & HTML</span><b data-w="70">70%</b></div><div class="track"><div class="fill" data-w="70"></div></div></div>
    <div class="card reveal skill-bar"><div class="row"><span>Data (Pandas, NumPy)</span><b data-w="75">75%</b></div><div class="track"><div class="fill" data-w="75"></div></div></div>
    <div class="card reveal skill-bar"><div class="row"><span>Power BI</span><b data-w="60">60%</b></div><div class="track"><div class="fill" data-w="60"></div></div></div>
    <div class="card reveal skill-bar"><div class="row"><span>Problem solving</span><b data-w="90">90%</b></div><div class="track"><div class="fill" data-w="90"></div></div></div>
  </div>
</section>

<!-- PROJECTS -->
<section id="projects">
  <span class="eyebrow reveal">Projects</span>
  <h2 class="reveal">Things I've built</h2>
  <p class="lead reveal">Replace these placeholders with your real repos. The cards are ready to go.</p>
  <div class="projects">
    <div class="card project reveal">
      <div class="thumb">🐍</div>
      <h3>Data Analysis Project</h3>
      <p>What problem it solves, in one sentence.</p>
      <div class="tags"><span class="tag">Python</span><span class="tag">Pandas</span></div>
      <a class="link" href="https://github.com/ARUNKUMAR-S-coder" target="_blank" rel="noopener">View on GitHub →</a>
    </div>
    <div class="card project reveal">
      <div class="thumb">☕</div>
      <h3>Java Application</h3>
      <p>What problem it solves, in one sentence.</p>
      <div class="tags"><span class="tag">Java</span><span class="tag">OOP</span></div>
      <a class="link" href="https://github.com/ARUNKUMAR-S-coder" target="_blank" rel="noopener">View on GitHub →</a>
    </div>
    <div class="card project reveal">
      <div class="thumb">🌐</div>
      <h3>Web Experiment</h3>
      <p>What problem it solves, in one sentence.</p>
      <div class="tags"><span class="tag">HTML</span><span class="tag">JavaScript</span></div>
      <a class="link" href="https://github.com/ARUNKUMAR-S-coder" target="_blank" rel="noopener">View on GitHub →</a>
    </div>
  </div>
</section>

<!-- STATS -->
<section id="stats">
  <span class="eyebrow reveal">GitHub</span>
  <h2 class="reveal">Numbers that don't lie</h2>
  <div class="stats-wrap">
    <div class="stats-row reveal">
      <img alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=ARUNKUMAR-S-coder&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=false&show_icons=true" />
      <img alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ARUNKUMAR-S-coder&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=false&layout=compact&langs_count=8" />
    </div>
    <div class="streak reveal">
      <img alt="GitHub streak" src="https://nirzak-streak-stats.vercel.app/?user=ARUNKUMAR-S-coder&theme=tokyonight&hide_border=true" />
    </div>
  </div>
</section>

<!-- FUN -->
<section class="fun" id="fun">
  <span class="eyebrow reveal">Bonus round</span>
  <h2 class="reveal">Squash the bugs 🐛</h2>
  <p class="lead reveal" style="margin:0 auto">Bugs keep appearing in my code. Click them before they escape!</p>
  <div class="fun-box reveal">
    <div class="score">Bugs squashed: <b id="score">0</b></div>
    <div class="play-area" id="play"></div>
    <div class="hint" id="hint">Click a bug to start</div>
    <div class="quote-box" id="quote"></div>
    <button class="pill-btn" id="confettiBtn">🎉 Celebrate</button>
  </div>
</section>

<!-- CONTACT -->
<section class="contact" id="contact">
  <span class="eyebrow reveal">Contact</span>
  <h2 class="reveal">Let's build something</h2>
  <p class="lead reveal" style="margin:0 auto">Always open to collaboration and learning. Say hi.</p>
  <a class="big-mail reveal" href="mailto:arunkumar5082026@gmail.com">arunkumar5082026@gmail.com</a>
  <div class="socials reveal">
    <a href="https://www.linkedin.com/in/arunkumars-ceo/" target="_blank" rel="noopener" title="LinkedIn">in</a>
    <a href="mailto:arunkumar5082026@gmail.com" title="Email">✉</a>
    <a href="https://github.com/ARUNKUMAR-S-coder" target="_blank" rel="noopener" title="GitHub">⌂</a>
  </div>
</section>

<footer>
  Built with <span class="heart">♥</span> by Arunkumar S · Learn → Build → Improve
</footer>

<script>
(() => {
  // Custom cursor
  const dot = document.getElementById('dot');
  const ring = document.getElementById('ring');
  let mx = innerWidth / 2, my = innerHeight / 2, rx = mx, ry = my;
  addEventListener('mousemove', e => { mx = e.clientX; my = e.clientY; dot.style.left = mx + 'px'; dot.style.top = my + 'px'; });
  (function loop() {
    rx += (mx - rx) * 0.18; ry += (my - ry) * 0.18;
    ring.style.left = rx + 'px'; ring.style.top = ry + 'px';
    requestAnimationFrame(loop);
  })();
  document.querySelectorAll('a, button, .avatar, .bug').forEach(el => {
    el.addEventListener('mouseenter', () => ring.classList.add('hover'));
    el.addEventListener('mouseleave', () => ring.classList.remove('hover'));
  });

  // Progress bar + nav highlight
  const progress = document.getElementById('progress');
  const links = [...document.querySelectorAll('nav a')];
  addEventListener('scroll', () => {
    const h = document.documentElement;
    progress.style.width = (h.scrollTop / (h.scrollHeight - h.clientHeight)) * 100 + '%';
    let current = 'home';
    document.querySelectorAll('section[id]').forEach(s => { if (scrollY >= s.offsetTop - 200) current = s.id; });
    links.forEach(a => a.classList.toggle('active', a.getAttribute('href') === '#' + current));
  }, { passive: true });

  // Reveal on scroll + skill bars
  const io = new IntersectionObserver(entries => {
    entries.forEach(en => {
      if (en.isIntersecting) {
        en.target.classList.add('in');
        en.target.querySelectorAll('.fill').forEach(f => f.style.width = f.dataset.w + '%');
        io.unobserve(en.target);
      }
    });
  }, { threshold: 0.15 });
  document.querySelectorAll('.reveal').forEach(el => io.observe(el));
  document.querySelectorAll('.skill-bar').forEach(el => io.observe(el));

  // Typewriter
  const phrases = ['Problem Solver', 'Code Thinker', 'Data Explorer', 'Builder of projects', 'Lifelong learner'];
  const typed = document.getElementById('typed');
  let p = 0, c = 0, del = false;
  (function type() {
    const word = phrases[p];
    typed.innerHTML = '<span>' + word.slice(0, c) + '</span>';
    if (!del && c < word.length) { c++; setTimeout(type, 80); }
    else if (!del) { del = true; setTimeout(type, 1600); }
    else if (c > 0) { c--; setTimeout(type, 40); }
    else { del = false; p = (p + 1) % phrases.length; setTimeout(type, 300); }
  })();

  // Marquee
  const items = ['PYTHON', 'JAVA', 'JAVASCRIPT', 'PANDAS', 'NUMPY', 'POWER BI', 'APIs', 'GIT', 'LEARN', 'BUILD', 'IMPROVE'];
  const mq = document.getElementById('marquee');
  const row = items.map(i => `<span>${i} ✦</span>`).join('');
  mq.innerHTML = row + row;

  // Avatar click: shake + emoji swap
  const avatar = document.getElementById('avatar');
  const faces = ['🧑‍💻', '🤓', '😎', '🥳', '🤖', '🧠'];
  let fi = 0;
  avatar.addEventListener('click', () => {
    avatar.classList.remove('shake'); void avatar.offsetWidth; avatar.classList.add('shake');
    fi = (fi + 1) % faces.length; avatar.textContent = faces[fi];
    confetti(30);
  });

  // Bug squash game
  const play = document.getElementById('play');
  const scoreEl = document.getElementById('score');
  const hint = document.getElementById('hint');
  const quote = document.getElementById('quote');
  const quotes = [
    ['It works on my machine.', 'Every developer, at least once'],
    ['Simplicity is the ultimate sophistication.', 'Leonardo da Vinci'],
    ['First, solve the problem. Then, write the code.', 'John Johnson'],
    ['Code is like humor. When you have to explain it, it\'s bad.', 'Cory House'],
    ['The best way to learn is to build.', 'Learn → Build → Improve']
  ];
  let score = 0;
  function spawnBug() {
    const bug = document.createElement('div');
    bug.className = 'bug'; bug.textContent = '🐛';
    const w = play.clientWidth - 50, h = play.clientHeight - 50;
    bug.style.left = Math.random() * w + 'px';
    bug.style.top = Math.random() * h + 'px';
    bug.addEventListener('click', () => {
      score++; scoreEl.textContent = score;
      bug.classList.add('squash');
      setTimeout(() => bug.remove(), 300);
      hint.textContent = ['Nice!', 'Squashed!', 'Bug down 🎯', 'Debugging like a pro!'][score % 4];
      if (score % 5 === 0) {
        const q = quotes[(score / 5 - 1) % quotes.length];
        quote.innerHTML = `“${q[0]}”<small>— ${q[1]}</small>`;
        confetti(40);
      }
    });
    play.appendChild(bug);
    setTimeout(() => bug.remove(), 2200);
  }
  setInterval(() => { if (play.children.length < 6) spawnBug(); }, 700);

  // Confetti
  const colors = ['#7c5cff', '#22d3ee', '#f472b6', '#facc15', '#34d399'];
  function confetti(n = 80) {
    for (let i = 0; i < n; i++) {
      const piece = document.createElement('div');
      piece.className = 'confetti';
      piece.style.left = Math.random() * 100 + 'vw';
      piece.style.background = colors[i % colors.length];
      piece.style.animationDuration = (1.8 + Math.random() * 1.8) + 's';
      piece.style.transform = `rotate(${Math.random() * 360}deg)`;
      document.body.appendChild(piece);
      setTimeout(() => piece.remove(), 3800);
    }
  }
  document.getElementById('confettiBtn').addEventListener('click', () => confetti(120));
})();
</script>
</body>
</html>
