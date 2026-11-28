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
