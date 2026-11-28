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
  const AURA_AVATAR = photo_2026-10-25_23-51-59.jpg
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
