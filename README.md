<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>GitHub Pulse // console</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<canvas id="bg" aria-hidden="true"></canvas>
<div class="scan" aria-hidden="true"></div>

<header class="top">
 <div class="brand">
 <svg class="mark" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2C6.5 2 2 6.6 2 12.2c0 4.5 2.9 8.3 6.8 9.7.5.1.7-.2.7-.5v-1.7c-2.8.6-3.4-1.4-3.4-1.4-.5-1.2-1.1-1.5-1.1-1.5-.9-.6.1-.6.1-.6 1 .1 1.5 1 1.5 1 .9 1.6 2.4 1.1 3 .9.1-.7.4-1.1.6-1.4-2.2-.3-4.6-1.1-4.6-5 0-1.1.4-2 1-2.7-.1-.3-.4-1.3.1-2.7 0 0 .8-.3 2.7 1a9.3 9.3 0 0 1 5 0c1.9-1.3 2.7-1 2.7-1 .5 1.4.2 2.4.1 2.7.6.7 1 1.6 1 2.7 0 3.9-2.4 4.7-4.6 5 .4.3.7 1 .7 2v3c0 .3.2.6.7.5A10.2 10.2 0 0 0 22 12.2C22 6.6 17.5 2 12 2Z" /></svg>
 <div class="brand-text">
 <h1>GITHUB<span>PULSE</span><i class="cursor"></i></h1>
 // терминал активности · языки · динамика
 </div>
 </div>
 <form class="search" id="search" autocomplete="off">
 <span class="prompt">></span>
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

 // данные: <a href="https://docs.github.com/en/rest" target="_blank" rel="noopener">GitHub REST API</a> · без ключа до 60 запросов в час
</main>

<div class="status" id="status" role="status" aria-live="polite"></div>

<script src="app.js"></script>

(function () {
  "use strict";

  const API = "https://api.github.com";
  const AURA_AVATAR = "img/avatar.jpg";
  const COLORS = {
    JavaScript: "#f1e05a", TypeScript: "#3178c6", Python: "#3572A5", HTML: "#e34c26",
    CSS: "#563d7c", C: "#555555", "C++": "#f34b7d", "C#": "#178600", Shell: "#89e051",
    Rust: "#dea584", Go: "#00ADD8", Java: "#b07219", Ruby: "#701516", PHP: "#4F5D95",
    Kotlin: "#A97BFF", Swift: "#F05138", Dart: "#00B4AB", Lua: "#000080", Makefile: "#427819",
    Assembly: "#6E4C13", PowerShell: "#012456", Dockerfile: "#384d54", Vue: "#41b883",
    SCSS: "#c6538c", Svelte: "#ff3e00", Jupyter: "#DA5B0B", CMake: "#DA3434", Perl: "#0298c3",
    Scala: "#c22d40", Haskell: "#5e5086", Elixir: "#6e4a7e", Erlang: "#B83998",
    Clojure: "#db5855", Zig: "#ec915c", Nim: "#ffc200", "Objective-C": "#438eff",
    OCaml: "#3be133", R: "#198CE7", Roff: "#ecdebe", Julia: "#a270ba",
    Godot: "#6aa9ff", GLSL: "#5686a5", CoffeeScript: "#244776", Groovy: "#4298b8",
    Fortran: "#4d41b1", MATLAB: "#e16737", SQL: "#e38c00", Solidity: "#AA6746",
    Nix: "#7e7eff", TeX: "#3D6117", Vim: "#199f4b", Emacs: "#c065db", Prolog: "#74283c",
    VHDL: "#adb2cb", Verilog: "#b2b7f8", D: "#ba595e", Crystal: "#000100",
    Lean: "#5a7bd8", Idris: "#b30000", Apex: "#1797c0",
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

