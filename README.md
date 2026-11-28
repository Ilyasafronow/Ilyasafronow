[Uploading github-pulse (5).html…]()
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>GitHub Pulse // console</title>
<style>:root {
  --bg: #05070c;
  --panel: rgba(10, 18, 26, .82);
  --line: #1b6b63;
  --line-soft: rgba(45, 226, 179, .16);
  --text: #d8fff4;
  --muted: #6f9a95;
  --neon: #2de2b3;
  --neon-2: #39b6ff;
  --hot: #ff3d81;
  --warn: #ffc857;
  --mono: "JetBrains Mono", "Cascadia Mono", "SF Mono", Consolas, ui-monospace, monospace;
}

* { box-sizing: border-box; }

html, body { min-height: 100%; }

body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
  font: 14px/1.55 var(--mono);
  letter-spacing: .01em;
  -webkit-font-smoothing: antialiased;
  overflow-x: hidden;
}

#bg {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  opacity: .55;
}

.scan {
  position: fixed;
  inset: 0;
  z-index: 1;
  pointer-events: none;
  background: repeating-linear-gradient(
    180deg,
    rgba(255, 255, 255, .022) 0 1px,
    transparent 1px 3px
  );
  mix-blend-mode: overlay;
}

.scan::after {
  content: "";
  position: absolute;
  left: 0;
  right: 0;
  height: 160px;
  background: linear-gradient(180deg, transparent, rgba(45, 226, 179, .06), transparent);
  animation: sweep 7s linear infinite;
}
@keyframes sweep { from { top: -160px; } to { top: 100%; } }
@media (prefers-reduced-motion: reduce) { .scan::after { animation: none; opacity: .3; } }

a { color: var(--neon-2); text-decoration: none; }
a:hover { text-decoration: underline; text-shadow: 0 0 12px rgba(57, 182, 255, .6); }

.top, main, .status { position: relative; z-index: 2; }

/* ---------- шапка ---------- */

.top {
  display: flex;
  flex-wrap: wrap;
  gap: 18px;
  align-items: center;
  justify-content: space-between;
  padding: 20px clamp(14px, 4vw, 42px);
  border-bottom: 1px solid var(--line-soft);
  background: linear-gradient(180deg, rgba(5, 9, 14, .92), rgba(5, 9, 14, .55));
  backdrop-filter: blur(10px);
  position: sticky;
  top: 0;
  z-index: 20;
}

.brand { display: flex; gap: 14px; align-items: center; }
.mark {
  width: 32px; height: 32px;
  fill: none;
  stroke: var(--neon);
  stroke-width: 1.6;
  filter: drop-shadow(0 0 10px rgba(45, 226, 179, .6));
}

h1 {
  margin: 0;
  font-size: clamp(17px, 2.4vw, 22px);
  font-weight: 700;
  letter-spacing: .16em;
  display: flex;
  align-items: center;
  gap: 6px;
  color: #eafff9;
  text-shadow: 0 0 18px rgba(45, 226, 179, .35);
}
h1 span { color: var(--neon); }
.cursor {
  width: 9px; height: 17px;
  background: var(--neon);
  display: inline-block;
  animation: blink 1.1s steps(1) infinite;
  box-shadow: 0 0 12px var(--neon);
}
@keyframes blink { 50% { opacity: 0; } }
@media (prefers-reduced-motion: reduce) { .cursor { animation: none; } }

.sub { margin: 3px 0 0; color: var(--muted); font-size: 11.5px; letter-spacing: .08em; }

.search {
  display: flex;
  align-items: center;
  gap: 0;
  border: 1px solid var(--line);
  border-radius: 4px;
  background: rgba(6, 14, 20, .9);
  box-shadow: 0 0 0 1px rgba(45, 226, 179, .08), 0 0 26px rgba(45, 226, 179, .08) inset;
  overflow: hidden;
  transition: box-shadow .2s ease, border-color .2s ease;
}
.search:focus-within {
  border-color: var(--neon);
  box-shadow: 0 0 20px rgba(45, 226, 179, .35);
}
.search .prompt { padding: 0 10px; color: var(--neon); font-weight: 700; }
.search input {
  width: min(52vw, 260px);
  padding: 12px 4px;
  border: 0;
  background: transparent;
  color: var(--text);
  font: inherit;
  letter-spacing: .04em;
}
.search input:focus { outline: none; }
.search button {
  padding: 12px 20px;
  border: 0;
  border-left: 1px solid var(--line);
  background: linear-gradient(180deg, rgba(45, 226, 179, .18), rgba(45, 226, 179, .06));
  color: var(--neon);
  font: inherit;
  font-weight: 700;
  letter-spacing: .18em;
  cursor: pointer;
}
.search button:hover { background: rgba(45, 226, 179, .3); color: #eafff9; }
.search button:focus-visible, .search input:focus-visible, .repo:focus-visible {
  outline: 1px solid var(--neon-2);
  outline-offset: 3px;
}

/* ---------- сетка ---------- */

main { padding: 26px clamp(14px, 4vw, 42px) 64px; max-width: 1280px; margin: 0 auto; }

.hero {
  display: grid;
  gap: 18px;
  grid-template-columns: minmax(0, 1.4fr) minmax(0, 1fr);
  align-items: stretch;
}
@media (max-width: 900px) { .hero { grid-template-columns: 1fr; } }

.panel {
  position: relative;
  padding: 20px 22px 22px;
  border: 1px solid var(--line-soft);
  border-radius: 3px;
  background: var(--panel);
  backdrop-filter: blur(6px);
  box-shadow: 0 0 34px rgba(0, 0, 0, .55), inset 0 0 40px rgba(45, 226, 179, .035);
}
.panel::before {
  content: "";
  position: absolute;
  left: -1px; top: -1px;
  width: 34%; height: 2px;
  background: linear-gradient(90deg, var(--neon), transparent);
}
.panel-corner::before,
.panel-corner::after {
  content: "";
  position: absolute;
  width: 14px; height: 14px;
  border: 1px solid var(--neon);
}
.panel-corner::before { right: -1px; bottom: -1px; border-left: 0; border-top: 0; }
.panel-corner::after { left: -1px; bottom: -1px; border-right: 0; border-top: 0; }

.profile { display: flex; flex-direction: column; gap: 18px; }
.profile-main { display: flex; gap: 18px; min-width: 0; }

.avatar-frame { position: relative; flex: none; width: 88px; height: 88px; }
.avatar {
  width: 88px; height: 88px;
  border-radius: 2px;
  border: 1px solid var(--line);
  object-fit: cover;
  filter: saturate(1.1) contrast(1.05);
}
.ring {
  position: absolute;
  inset: -5px;
  border: 1px solid rgba(45, 226, 179, .45);
  border-top-color: var(--neon);
  border-radius: 4px;
  animation: spin 9s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }
@media (prefers-reduced-motion: reduce) { .ring { animation: none; } }

.who { min-width: 0; }
.who h2 {
  margin: 0;
  font-size: clamp(19px, 2.6vw, 26px);
  letter-spacing: -.01em;
  color: #eafff9;
  text-shadow: 0 0 22px rgba(45, 226, 179, .3);
  overflow: hidden;
  text-overflow: ellipsis;
}
.login { font-size: 12.5px; color: var(--muted); letter-spacing: .05em; }
.bio { margin: 8px 0 0; color: #a9cfc8; max-width: 48ch; font-size: 13px; }

.meta { list-style: none; display: flex; flex-wrap: wrap; gap: 6px 16px; padding: 0; margin: 12px 0 0; }
.meta li { font-size: 11.5px; color: var(--muted); letter-spacing: .04em; text-transform: uppercase; }
.meta b { color: var(--neon); font-weight: 600; text-transform: none; letter-spacing: 0; }

.telemetry {
  display: grid;
  gap: 6px;
  padding-top: 14px;
  border-top: 1px dashed rgba(45, 226, 179, .18);
  margin-top: auto;
}
.tel-row { display: flex; justify-content: space-between; font-size: 11.5px; letter-spacing: .06em; }
.tel-row span { color: var(--muted); text-transform: uppercase; }
.tel-row b { color: var(--neon-2); font-weight: 500; }
.tel-row b.ok { color: var(--neon); }
.tel-row b.err { color: var(--hot); }

.stats { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; }
.stat {
  position: relative;
  padding: 14px 16px;
  border: 1px solid var(--line-soft);
  border-radius: 3px;
  background: linear-gradient(150deg, rgba(14, 26, 34, .9), rgba(8, 14, 20, .9));
  overflow: hidden;
}
.stat::after {
  content: "";
  position: absolute;
  inset: auto 0 0 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--neon), transparent);
  opacity: .5;
}
.stat span { display: block; color: var(--muted); font-size: 10.5px; letter-spacing: .12em; text-transform: uppercase; }
.stat strong {
  font-size: clamp(19px, 2.4vw, 24px);
  font-weight: 700;
  letter-spacing: -.01em;
  color: #eafff9;
  text-shadow: 0 0 16px rgba(45, 226, 179, .35);
}

.grid {
  margin-top: 18px;
  display: grid;
  gap: 18px;
  grid-template-columns: repeat(2, minmax(0, 1fr));
}
@media (max-width: 900px) { .grid { grid-template-columns: 1fr; } }
.wide { grid-column: 1 / -1; }

.card-head { display: flex; align-items: baseline; justify-content: space-between; gap: 12px; margin-bottom: 18px; }
.card-head h3 {
  margin: 0;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: .14em;
  text-transform: uppercase;
  color: #cfeee7;
}
.idx { color: var(--neon); margin-right: 8px; opacity: .8; }
.hint { color: var(--muted); font-size: 10.5px; letter-spacing: .08em; text-transform: uppercase; }

/* ---------- полосы языков ---------- */

.bars { display: grid; gap: 13px; }
.bar-row { display: grid; grid-template-columns: 108px 1fr 54px; gap: 14px; align-items: center; }
.bar-row .lang {
  font-size: 12px; color: #bfe7de;
  overflow: hidden; text-overflow: ellipsis; white-space: nowrap;
  letter-spacing: .03em;
}
.bar-track {
  position: relative;
  height: 8px;
  border-radius: 1px;
  background: rgba(45, 226, 179, .07);
  box-shadow: inset 0 0 0 1px rgba(45, 226, 179, .12);
  overflow: hidden;
}
.bar-fill {
  height: 100%;
  border-radius: 1px;
  transform-origin: left;
  animation: grow .8s cubic-bezier(.2, .9, .2, 1) both;
  box-shadow: 0 0 12px currentColor;
}
.bar-row .pct {
  font-size: 11px; color: var(--muted); text-align: right;
  font-variant-numeric: tabular-nums; letter-spacing: .04em;
}
@keyframes grow { from { transform: scaleX(0); } to { transform: scaleX(1); } }
@media (prefers-reduced-motion: reduce) { .bar-fill { animation: none; } }

/* ---------- тепловая карта ---------- */

.heat {
  display: grid;
  grid-auto-flow: column;
  grid-template-rows: repeat(7, 1fr);
  gap: 3px;
  overflow-x: auto;
  padding-bottom: 6px;
  scrollbar-width: thin;
  scrollbar-color: var(--line) transparent;
}
.heat i {
  width: 12px; height: 12px;
  border-radius: 1px;
  background: rgba(45, 226, 179, .06);
  box-shadow: inset 0 0 0 1px rgba(45, 226, 179, .08);
  display: block;
  transition: transform .12s ease;
}
.heat i:hover { transform: scale(1.25); }
.heat i[data-l="1"] { background: rgba(45, 226, 179, .22); box-shadow: 0 0 6px rgba(45, 226, 179, .25); }
.heat i[data-l="2"] { background: rgba(45, 226, 179, .48); box-shadow: 0 0 8px rgba(45, 226, 179, .35); }
.heat i[data-l="3"] { background: rgba(45, 226, 179, .74); box-shadow: 0 0 10px rgba(45, 226, 179, .5); }
.heat i[data-l="4"] { background: var(--neon); box-shadow: 0 0 14px rgba(45, 226, 179, .8); }

.heat-legend {
  display: flex; align-items: center; gap: 5px; margin-top: 10px;
  color: var(--muted); font-size: 10px; letter-spacing: .08em; text-transform: uppercase;
}
.heat-legend i {
  width: 10px; height: 10px; border-radius: 1px;
  display: block;
  background: rgba(45, 226, 179, .06);
  box-shadow: inset 0 0 0 1px rgba(45, 226, 179, .1);
}
.heat-legend i[data-l="1"] { background: rgba(45, 226, 179, .22); }
.heat-legend i[data-l="2"] { background: rgba(45, 226, 179, .48); }
.heat-legend i[data-l="3"] { background: rgba(45, 226, 179, .74); }
.heat-legend i[data-l="4"] { background: var(--neon); }

/* ---------- репозитории ---------- */

.repos { display: grid; gap: 7px; }
.repo {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  gap: 10px;
  align-items: center;
  padding: 10px 12px;
  border: 1px solid rgba(45, 226, 179, .12);
  border-left: 2px solid rgba(45, 226, 179, .4);
  border-radius: 2px;
  background: rgba(8, 16, 22, .7);
  color: inherit;
  text-decoration: none;
  transition: border-color .16s ease, background .16s ease, transform .16s ease;
}
.repo:hover {
  border-left-color: var(--neon);
  background: rgba(18, 40, 44, .75);
  transform: translateX(3px);
  text-decoration: none;
}
.repo .rname {
  font-size: 12.5px; color: #d8fff4;
  overflow: hidden; text-overflow: ellipsis; white-space: nowrap;
  letter-spacing: .03em;
}
.repo .rmeta {
  font-size: 10.5px; color: var(--muted);
  display: flex; gap: 10px; flex-wrap: wrap; letter-spacing: .04em;
}
.repo .rmeta span:first-child { color: var(--warn); }

/* ---------- точечный график ---------- */

.scatter { width: 100%; height: auto; display: block; }
.scatter circle {
  fill: var(--neon-2);
  fill-opacity: .42;
  stroke: rgba(57, 182, 255, .8);
  stroke-width: .8;
  transition: fill-opacity .15s ease;
}
.scatter circle:hover { fill: var(--neon); fill-opacity: .95; stroke: var(--neon); }
.axis { display: flex; justify-content: space-between; margin-top: 8px; color: var(--muted); font-size: 10.5px; letter-spacing: .1em; }

.source { margin-top: 20px; color: var(--muted); font-size: 11px; letter-spacing: .06em; }

/* ---------- уведомление ---------- */

.status {
  position: fixed;
  left: 50%;
  bottom: 22px;
  transform: translateX(-50%) translateY(12px);
  padding: 11px 18px;
  border: 1px solid var(--line);
  border-radius: 2px;
  background: rgba(6, 14, 20, .95);
  color: var(--neon);
  font-size: 12px;
  letter-spacing: .05em;
  opacity: 0;
  pointer-events: none;
  transition: opacity .2s ease, transform .2s ease;
  max-width: min(92vw, 560px);
  text-align: center;
  box-shadow: 0 0 24px rgba(45, 226, 179, .22);
}
.status.show { opacity: 1; transform: translateX(-50%) translateY(0); }
.status.err { border-color: #7a2743; color: #ffc2d6; box-shadow: 0 0 24px rgba(255, 61, 129, .25); }

.skeleton { color: var(--muted); font-size: 12px; }

.heat > *:first-child:not(i) { display: none; }
</style>
</head>
<body>
<canvas id="bg" aria-hidden="true"></canvas>
<div class="scan" aria-hidden="true"></div>

<header class="top">
  <div class="brand">
    <svg class="mark" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2C6.5 2 2 6.6 2 12.2c0 4.5 2.9 8.3 6.8 9.7.5.1.7-.2.7-.5v-1.7c-2.8.6-3.4-1.4-3.4-1.4-.5-1.2-1.1-1.5-1.1-1.5-.9-.6.1-.6.1-.6 1 .1 1.5 1 1.5 1 .9 1.6 2.4 1.1 3 .9.1-.7.4-1.1.6-1.4-2.2-.3-4.6-1.1-4.6-5 0-1.1.4-2 1-2.7-.1-.3-.4-1.3.1-2.7 0 0 .8-.3 2.7 1a9.3 9.3 0 0 1 5 0c1.9-1.3 2.7-1 2.7-1 .5 1.4.2 2.4.1 2.7.6.7 1 1.6 1 2.7 0 3.9-2.4 4.7-4.6 5 .4.3.7 1 .7 2v3c0 .3.2.6.7.5A10.2 10.2 0 0 0 22 12.2C22 6.6 17.5 2 12 2Z" /></svg>
    <div class="brand-text">
      <h1>GITHUB<span>PULSE</span><i class="cursor"></i></h1>
      <p class="sub">// терминал активности · языки · динамика</p>
    </div>
  </div>
  <form class="search" id="search" autocomplete="off">
    <span class="prompt">&gt;</span>
    <input id="user" type="text" placeholder="имя пользователя" aria-label="Имя пользователя GitHub" value="torvalds" spellcheck="false">
    <button type="submit">RUN</button>
  </form>
</header>

<main>
  <section class="hero">
    <div class="profile panel">
      <div class="panel-corner" aria-hidden="true"></div>
      <div class="profile-main">
        <div class="avatar-frame">
          <img id="avatar" class="avatar" alt="" width="88" height="88">
          <span class="ring" aria-hidden="true"></span>
        </div>
        <div class="who">
          <h2 id="name">—</h2>
          <a id="login" class="login" href="#" target="_blank" rel="noopener">—</a>
          <p id="bio" class="bio"></p>
          <ul class="meta" id="meta"></ul>
        </div>
      </div>
      <div class="telemetry">
        <div class="tel-row"><span>status</span><b id="t-status">connecting</b></div>
        <div class="tel-row"><span>source</span><b>api.github.com</b></div>
        <div class="tel-row"><span>local</span><b id="t-clock">--:--:--</b></div>
      </div>
    </div>
    <div class="stats" id="stats"></div>
  </section>

  <section class="grid">
    <article class="panel wide">
      <div class="panel-corner" aria-hidden="true"></div>
      <div class="card-head">
        <h3><span class="idx">01</span> Языки по объёму кода</h3>
        <span class="hint">в байтах исходников</span>
      </div>
      <div class="bars" id="langs"></div>
    </article>

    <article class="panel">
      <div class="panel-corner" aria-hidden="true"></div>
      <div class="card-head">
        <h3><span class="idx">02</span> Ритм вкладов</h3>
        <span class="hint">26 недель</span>
      </div>
      <div class="heat" id="heat" role="img" aria-label="Календарь вкладов"></div>
      <div class="heat-legend"><span>реже</span><i data-l="0"></i><i data-l="1"></i><i data-l="2"></i><i data-l="3"></i><i data-l="4"></i><span>чаще</span></div>
    </article>

    <article class="panel">
      <div class="panel-corner" aria-hidden="true"></div>
      <div class="card-head">
        <h3><span class="idx">03</span> Репозитории</h3>
        <span class="hint" id="repoHint"></span>
      </div>
      <div class="repos" id="repos"></div>
    </article>

    <article class="panel wide">
      <div class="panel-corner" aria-hidden="true"></div>
      <div class="card-head">
        <h3><span class="idx">04</span> Возраст и свежесть</h3>
        <span class="hint">точка — репозиторий, справа новее</span>
      </div>
      <svg class="scatter" id="scatter" viewBox="0 0 640 260" role="img" aria-label="Обновления репозиториев по годам" />
      <div class="axis" id="axis"></div>
    </article>
  </section>

  <p class="source">// данные: <a href="https://docs.github.com/en/rest" target="_blank" rel="noopener">GitHub REST API</a> · без ключа до 60 запросов в час</p>
</main>

<div class="status" id="status" role="status" aria-live="polite"></div>

<script>(function () {
  "use strict";

  const API = "https://api.github.com";
  /* фото профиля встроено в страницу: работает и без папки img */
  const AURA_AVATAR = "data:image/jpeg;base64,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";
  const COLORS = {
    JavaScript: "#f1e05a", TypeScript: "#3178c6", Python: "#3572A5", HTML: "#e34c26",
    CSS: "#563d7c", C: "#555555", "C++": "#f34b7d", "C#": "#178600", Shell: "#89e051",
    Rust: "#dea584", Go: "#00ADD8", Java: "#b07219", Ruby: "#701516", PHP: "#4F5D95",
    Kotlin: "#A97BFF", Swift: "#F05138", Dart: "#00B4AB", Lua: "#000080", Makefile: "#427819",
    Assembly: "#6E4C13", PowerShell: "#012456", Dockerfile: "#384d54", Vue: "#41b883",
    SCSS: "#c6538c", Svelte: "#ff3e00", Jupyter: "#DA5B0B", CMake: "#DA3434", Perl: "#0298c3",
    Scala: "#c22d40", Haskell: "#5e5086", Elixir: "#6e4a7e", Erlang: "#B83998",
    Clojure: "#db5855", Zig: "#ec915c", Nim: "#ffc200", "Objective-C": "#438eff",
    OCaml: "#3be133", R: "#198CE7", "Roff": "#ecdebe", Julia: "#a270ba",
    Godot: "#6aa9ff", GLSL: "#5686a5", CoffeeScript: "#244776", Groovy: "#4298b8",
    Fortran: "#4d41b1", MATLAB: "#e16737", SQL: "#e38c00", Solidity: "#AA6746",
    Nix: "#7e7eff", TeX: "#3D6117", Vim:"#199f4b", Emacs:"#c065db", Prolog:"#74283c",
    VHDL: "#adb2cb", Verilog: "#b2b7f8", D: "#ba595e", Crystal: "#000100",
    CrystalScript: "#2b2b2b", Lean: "#5a7bd8", Idris: "#b30000", Apex: "#1797c0",
    Twig: "#c1d026", Smarty: "#f0c040", Pug: "#a86454", Stylus: "#ff6347",
    Less: "#1d365d", Handlebars: "#f7931e", Nunjucks: "#1E4AEC", Liquid: "#67b8de",
  };

  const $ = (sel) => document.querySelector(sel);
  const statusEl = $("#status");
  let statusTimer = 0;

  function say(text, isError) {
    statusEl.textContent = text;
    statusEl.classList.toggle("err", Boolean(isError));
    statusEl.classList.add("show");
    clearTimeout(statusTimer);
    statusTimer = setTimeout(() => statusEl.classList.remove("show"), isError ? 9000 : 4000);
  }

  function num(value) {
    if (value === null || value === undefined) return "—";
    if (value >= 1e6) return (value / 1e6).toFixed(1).replace(".0", "") + " млн";
    if (value >= 1e3) return (value / 1e3).toFixed(1).replace(".0", "") + " тыс.";
    return String(value);
  }

  function ago(dateStr) {
    const day = 86400000;
    const diff = Math.floor((Date.now() - new Date(dateStr).getTime()) / day);
    if (diff <= 0) return "сегодня";
    if (diff === 1) return "вчера";
    if (diff < 30) return diff + " дн назад";
    if (diff < 365) return Math.floor(diff / 30) + " мес назад";
    return Math.floor(diff / 365) + " г назад";
  }

  function esc(text) {
    return String(text === null || text === undefined ? "" : text)
      .replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;")
      .replace(/"/g, "&quot;");
  }

  /* Запрос через jsonp: у GitHub REST API нет заголовков CORS,
     а тег script их не требует. Это позволяет странице работать
     прямо с диска, без локального сервера. */
  function jsonp(path) {
    return new Promise((resolve, reject) => {
      const cb = "ghcb" + Math.random().toString(36).slice(2);
      const script = document.createElement("script");
      const url = API + path + (path.indexOf("?") >= 0 ? "&" : "?") + "callback=" + cb;
      let done = false;
      const cleanup = () => {
        delete window[cb];
        if (script.parentNode) script.parentNode.removeChild(script);
      };
      window[cb] = (data) => {
        done = true;
        cleanup();
        if (data && data.meta && data.meta.status && data.meta.status !== 200) {
          const code = data.meta.status;
          if (code === 404) reject(new Error("Профиль не найден — проверьте имя пользователя"));
          else if (code === 403 || code === 429) reject(new Error("GitHub ограничил частоту запросов — попробуйте через час"));
          else reject(new Error("GitHub ответил ошибкой " + code));
          return;
        }
        resolve(data && data.data !== undefined ? data.data : data);
      };
      script.onerror = () => {
        if (done) return;
        cleanup();
        reject(new Error("Нет связи с GitHub — проверьте интернет"));
      };
      script.src = url;
      document.head.appendChild(script);
      setTimeout(() => {
        if (done) return;
        cleanup();
        reject(new Error("GitHub не ответил вовремя — попробуйте ещё раз"));
      }, 15000);
    });
  }


  /* Демонстрационные данные: показываются, когда GitHub недоступен
     (нет сети или исчерпан лимит запросов без ключа). */
  function demoData() {
    const now = Date.now();
    const day = 86400000;
    const user = {
      login: "octocat", name: "Демонстрационный профиль", html_url: "https://github.com/octocat",
      avatar_url: AURA_AVATAR,
      bio: "Данные для примера — настоящий профиль подтянется, когда GitHub ответит.",
      location: "Интернет", company: "GitHub", blog: "github.com",
      created_at: new Date(now - 3000 * day).toISOString(),
      public_repos: 42, followers: 18400, following: 9,
    };
    const langs = ["Rust", "TypeScript", "Python", "Zig", "Go", "C", "Elixir", "Haskell",
      "Lua", "Solidity", "Julia", "Nix", "Kotlin", "Swift", "Dart", "Nim"];
    const names = ["pulse", "orbit", "atlas", "vector", "signal", "canvas", "quartz", "ledger",
      "rune", "helix", "prism", "cipher", "syntax", "kernel", "lumen", "delta"];
    const repos = names.map((n, i) => {
      const created = now - (200 + i * 320) * day;
      return {
        name: n, html_url: "https://github.com/octocat", fork: false,
        language: langs[i % langs.length],
        size: [2400, 1800, 1200, 900, 640, 420, 260, 120, 96, 88, 74, 62, 51, 44, 36, 28][i] * 10,
        stargazers_count: [42000, 12800, 6400, 2100, 980, 320, 140, 60, 44, 32, 24, 18, 12, 9, 6, 4][i],
        forks_count: [8200, 2400, 1100, 380, 140, 60, 22, 8, 6, 5, 4, 3, 2, 2, 1, 1][i],
        created_at: new Date(created).toISOString(),
        pushed_at: new Date(now - (3 + i * 26) * day).toISOString(),
      };
    });
    const events = [];
    for (let i = 0; i < 260; i += 1) {
      const back = Math.floor(Math.pow(Math.random(), 1.6) * 170);
      events.push({ created_at: new Date(now - back * day).toISOString() });
    }
    return { user, repos, events };
  }


  /* ---------- фон: сетка и плавающие частицы ---------- */
  function startBackground() {
    const canvas = document.getElementById("bg");
    if (!canvas) return;
    const ctx = canvas.getContext("2d");
    let w = 0, h = 0, dots = [];
    const reduce = window.matchMedia && window.matchMedia("(prefers-reduced-motion: reduce)").matches;

    function resize() {
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      w = canvas.clientWidth;
      h = canvas.clientHeight;
      canvas.width = Math.floor(w * dpr);
      canvas.height = Math.floor(h * dpr);
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      const count = Math.round(Math.min(70, (w * h) / 26000));
      dots = Array.from({ length: count }, () => ({
        x: Math.random() * w,
        y: Math.random() * h,
        vx: (Math.random() - 0.5) * 0.22,
        vy: (Math.random() - 0.5) * 0.22,
        r: 0.6 + Math.random() * 1.4,
      }));
    }

    function frame() {
      ctx.clearRect(0, 0, w, h);

      /* перспективная сетка */
      const step = 46;
      ctx.strokeStyle = "rgba(45, 226, 179, 0.07)";
      ctx.lineWidth = 1;
      for (let x = (w % step) / 2; x < w; x += step) {
        ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, h); ctx.stroke();
      }
      for (let y = (h % step) / 2; y < h; y += step) {
        ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(w, y); ctx.stroke();
      }

      /* частицы и связи */
      for (const d of dots) {
        if (!reduce) {
          d.x += d.vx; d.y += d.vy;
          if (d.x < 0 || d.x > w) d.vx *= -1;
          if (d.y < 0 || d.y > h) d.vy *= -1;
        }
        ctx.beginPath();
        ctx.arc(d.x, d.y, d.r, 0, Math.PI * 2);
        ctx.fillStyle = "rgba(57, 182, 255, 0.55)";
        ctx.fill();
      }
      for (let i = 0; i < dots.length; i += 1) {
        for (let j = i + 1; j < dots.length; j += 1) {
          const dx = dots[i].x - dots[j].x;
          const dy = dots[i].y - dots[j].y;
          const dist = Math.hypot(dx, dy);
          if (dist < 120) {
            ctx.beginPath();
            ctx.moveTo(dots[i].x, dots[i].y);
            ctx.lineTo(dots[j].x, dots[j].y);
            ctx.strokeStyle = "rgba(45, 226, 179, " + (0.14 * (1 - dist / 120)).toFixed(3) + ")";
            ctx.stroke();
          }
        }
      }
      requestAnimationFrame(frame);
    }

    resize();
    window.addEventListener("resize", resize);
    requestAnimationFrame(frame);
  }

  function startClock() {
    const el = document.getElementById("t-clock");
    if (!el) return;
    const tick = () => {
      const now = new Date();
      el.textContent = [now.getHours(), now.getMinutes(), now.getSeconds()]
        .map((v) => String(v).padStart(2, "0")).join(":");
    };
    tick();
    setInterval(tick, 1000);
  }

  function setTelemetry(state, text) {
    const el = document.getElementById("t-status");
    if (!el) return;
    el.textContent = text;
    el.className = state;
  }

  function renderProfile(user) {
    const photo = $("#avatar");
    photo.onerror = () => { photo.onerror = null; photo.src = AURA_AVATAR; };
    photo.src = user.avatar_url || AURA_AVATAR;
    $("#avatar").alt = "Аватар " + user.login;
    $("#name").textContent = user.name || user.login;
    const login = $("#login");
    login.textContent = "@" + user.login;
    login.href = user.html_url;
    $("#bio").textContent = user.bio || "";

    const meta = [];
    if (user.location) meta.push(["Город", user.location]);
    if (user.company) meta.push(["Компания", user.company]);
    if (user.blog) meta.push(["Сайт", String(user.blog).replace(/^https?:\/\//, "")]);
    meta.push(["На GitHub с", new Date(user.created_at).getFullYear()]);
    $("#meta").innerHTML = meta.map(([k, v]) => `<li>${esc(k)}: <b>${esc(v)}</b></li>`).join("");
  }

  function renderStats(user, repos) {
    const stars = repos.reduce((sum, r) => sum + r.stargazers_count, 0);
    const forks = repos.reduce((sum, r) => sum + r.forks_count, 0);
    const items = [
      ["Репозиториев", num(user.public_repos)],
      ["Звёзд получено", num(stars)],
      ["Подписчиков", num(user.followers)],
      ["Форков", num(forks)],
    ];
    $("#stats").innerHTML = items
      .map(([k, v]) => `<div class="stat"><span>${k}</span><strong>${v}</strong></div>`)
      .join("");
  }


  /* Настоящие языки: у каждого репозитория запрашиваем разбивку по байтам.
     Ограничиваем число запросов, чтобы не упереться в лимит GitHub. */
  async function collectLanguages(repos) {
    const totals = new Map();
    const list = repos
      .filter((r) => !r.fork)
      .sort((a, b) => b.size - a.size)
      .slice(0, 12);
    const results = await Promise.all(
      list.map((r) => jsonp("/repos/" + r.full_name + "/languages").catch(() => null))
    );
    results.forEach((map, i) => {
      if (!map) {
        const lang = list[i].language;
        if (lang) totals.set(lang, (totals.get(lang) || 0) + list[i].size);
        return;
      }
      for (const [lang, bytes] of Object.entries(map)) {
        totals.set(lang, (totals.get(lang) || 0) + bytes);
      }
    });
    return totals;
  }

  function renderLangs(totals) {
    const list = [...totals.entries()].sort((a, b) => b[1] - a[1]).slice(0, 12);
    if (!list.length) {
      $("#langs").innerHTML = '<p class="skeleton">В репозиториях этого профиля не указан язык.</p>';
      return;
    }
    const max = Math.max(...list.map((x) => x[1]));
    const sum = list.reduce((acc, x) => acc + x[1], 0);
    $("#langs").innerHTML = list
      .map(([name, size]) => {
        const pct = Math.max(1, Math.round((size / sum) * 100));
        const w = Math.max(4, (size / max) * 100);
        const color = COLORS[name] || "#4f6b86";
        return `<div class="bar-row">
          <span class="lang" title="${esc(name)} — ${num(size)} байт">${esc(name)}</span>
          <span class="bar-track"><span class="bar-fill" style="width:${w}%;background:linear-gradient(90deg,${color},${color}cc)"></span></span>
          <span class="pct">${pct}%</span>
        </div>`;
      })
      .join("");
  }

  function fallbackLanguages(repos) {
    const totals = new Map();
    for (const repo of repos) {
      if (!repo.language) continue;
      totals.set(repo.language, (totals.get(repo.language) || 0) + repo.size);
    }
    return totals;
  }

  function renderRepos(repos) {
    const top = repos
      .filter((r) => !r.fork)
      .sort((a, b) => b.stargazers_count - a.stargazers_count)
      .slice(0, 8);
    $("#repoHint").textContent = top.length ? "топ по звёздам" : "";
    if (!top.length) {
      $("#repos").innerHTML = '<p class="skeleton">Публичных репозиториев нет.</p>';
      return;
    }
    $("#repos").innerHTML = top
      .map((r) => `<a class="repo" href="${esc(r.html_url)}" target="_blank" rel="noopener">
        <span>
          <span class="rname">${esc(r.name)}</span>
          <span class="rmeta">
            <span>★ ${num(r.stargazers_count)}</span>
            <span>⑂ ${num(r.forks_count)}</span>
            <span>${esc(r.language || "без языка")}</span>
          </span>
        </span>
        <span class="rmeta">${esc(ago(r.pushed_at))}</span>
      </a>`)
      .join("");
  }

  function renderScatter(repos) {
    const svg = $("#scatter");
    const W = 640, H = 260, pad = 18;
    const points = repos
      .map((r) => ({
        x: new Date(r.created_at).getTime(),
        y: new Date(r.pushed_at).getTime(),
        name: r.name,
        stars: r.stargazers_count,
      }))
      .filter((p) => !isNaN(p.x) && !isNaN(p.y));
    if (points.length < 2) {
      svg.innerHTML = '<text x="20" y="40" fill="#8b9bad" font-size="13">Недостаточно данных для графика.</text>';
      $("#axis").innerHTML = "";
      return;
    }
    const minX = Math.min(...points.map((p) => p.x));
    const maxX = Math.max(...points.map((p) => p.x));
    const minY = Math.min(...points.map((p) => p.y));
    const maxY = Date.now();
    const sx = (v) => pad + ((v - minX) / Math.max(1, maxX - minX)) * (W - pad * 2);
    const sy = (v) => H - pad - ((v - minY) / Math.max(1, maxY - minY)) * (H - pad * 2);

    const grid = [];
    for (let i = 0; i <= 3; i += 1) {
      const y = pad + (i / 3) * (H - pad * 2);
      grid.push(`<line x1="${pad}" y1="${y}" x2="${W - pad}" y2="${y}" stroke="#1e2836" stroke-width="1"/>`);
    }
    const dots = points
      .map((p) => {
        const r = 3 + Math.min(9, Math.sqrt(p.stars));
        return `<circle cx="${sx(p.x).toFixed(1)}" cy="${sy(p.y).toFixed(1)}" r="${r.toFixed(1)}">
          <title>${esc(p.name)} — создан ${new Date(p.x).getFullYear()}, обновлён ${ago(new Date(p.y).toISOString())}, ★ ${p.stars}</title>
        </circle>`;
      })
      .join("");
    svg.innerHTML = grid.join("") + dots;

    const years = [
      new Date(minX).getFullYear(),
      new Date((minX + maxX) / 2).getFullYear(),
      new Date(maxX).getFullYear(),
    ];
    $("#axis").innerHTML = years.map((y) => `<span>${y}</span>`).join("");
  }

  function renderHeat(events) {
    const cell = $("#heat");
    const weeks = 26;
    const days = weeks * 7;
    const counts = new Map();
    const today = new Date();
    today.setHours(0, 0, 0, 0);
    const start = new Date(today.getTime() - (days - 1) * 86400000);

    for (const e of events) {
      const d = new Date(e.created_at);
      d.setHours(0, 0, 0, 0);
      if (d < start) continue;
      const key = d.toISOString().slice(0, 10);
      counts.set(key, (counts.get(key) || 0) + 1);
    }

    const max = Math.max(1, ...counts.values());
    const cells = [];
    for (let i = 0; i < days; i += 1) {
      const d = new Date(start.getTime() + i * 86400000);
      const key = d.toISOString().slice(0, 10);
      const n = counts.get(key) || 0;
      const level = n === 0 ? 0 : Math.min(4, Math.ceil((n / max) * 4));
      cells.push(`<i data-l="${level}" title="${key}: ${n} событий"></i>`);
    }
    cell.innerHTML = cells.join("");
  }

  async function load(username) {
    const name = String(username || "").trim().replace(/^@/, "");
    if (!name) {
      say("Введите имя пользователя GitHub", true);
      return;
    }
    try {
      say("> запрос профиля " + name);
      setTelemetry("", "loading");
      const [user, repos, events] = await Promise.all([
        jsonp("/users/" + encodeURIComponent(name)),
        jsonp("/users/" + encodeURIComponent(name) + "/repos?per_page=100&sort=pushed"),
        jsonp("/users/" + encodeURIComponent(name) + "/events/public?per_page=100").catch(() => []),
      ]);
      const repoList = Array.isArray(repos) ? repos : [];
      renderProfile(user);
      renderStats(user, repoList);
      renderLangs(await collectLanguages(repoList).catch(() => fallbackLanguages(repoList)));
      renderRepos(Array.isArray(repos) ? repos : []);
      renderScatter(Array.isArray(repos) ? repos : []);
      renderHeat(Array.isArray(events) ? events : []);
      say("> профиль получен: " + (user.name || user.login));
      setTelemetry("ok", "online");
      document.title = (user.name || user.login) + " — GitHub Pulse";
      const url = new URL(location.href);
      url.searchParams.set("user", name);
      history.replaceState(null, "", url);
    } catch (error) {
      const { user, repos, events } = demoData();
      renderProfile(user);
      renderStats(user, repos);
      renderLangs(repos);
      renderRepos(repos);
      renderScatter(repos);
      renderHeat(events);
      setTelemetry("err", "offline");
      say(error.message + " · показан пример", true);
    }
  }

  $("#search").addEventListener("submit", (event) => {
    event.preventDefault();
    load($("#user").value);
  });

  startBackground();
  startClock();

  const initial = new URL(location.href).searchParams.get("user") || $("#user").value;
  $("#user").value = initial;
  load(initial);
})();
</script>
</body>
</html>
