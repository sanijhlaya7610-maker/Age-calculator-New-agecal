<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Agecal — Interactive 3D Age Calculator & Birthday Countdown</title>
<meta name="description" content="Agecal is a 3D interactive calendar for exact age calculation. Pick any birth date to see completed years, months, days, hours lived, zodiac sign, milestones, and birthday countdown.">
<meta property="og:title" content="Agecal — Interactive 3D Age Calculator">
<meta property="og:description" content="Calculate exact age, days lived, milestones, and next birthday countdown on an interactive 3D calendar.">
<meta property="og:type" content="website">
<meta name="monetag" content="39c51a755de88d5268edb77e2d5b0577">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>📅</text></svg>">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Sora:wght@400;600;700&family=Fraunces:opsz,wght@9..144,600&display=swap">
<style>
/* Theme variables and safe-area insets */
:root{
  --bg:#E9EFFB;--ink:#0E1B33;--muted:#4D5B78;--card:#fff;--card2:#DCE4F5;--card3:#C9D4EC;
  --line:#D3DCF0;--accent:#3B5BDB;--accent-ink:#fff;--gold:#F2B134;--good:#1E8E5A;--bad:#C0392B;--soft:#EEF2FD;
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px);
  padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){
    --bg:#0B1222;--ink:#EAF0FF;--muted:#9FB0D3;--card:#16213A;--card2:#111A30;--card3:#0D1528;
    --line:#2A3858;--accent:#7C9BFF;--accent-ink:#0B1222;--good:#4CD08E;--bad:#FF8A7A;--soft:#1B2848;
  }
}
:root[data-theme="dark"]{
  --bg:#0B1222;--ink:#EAF0FF;--muted:#9FB0D3;--card:#16213A;--card2:#111A30;--card3:#0D1528;
  --line:#2A3858;--accent:#7C9BFF;--accent-ink:#0B1222;--good:#4CD08E;--bad:#FF8A7A;--soft:#1B2848;
}

/* Base typography & layout */
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 Sora,"Segoe UI",system-ui,sans-serif;overflow-x:hidden}
h1,h2,h3{font-family:Fraunces,Georgia,serif;margin:0;line-height:1.12}
.wrap{max-width:1060px;margin:0 auto;padding:0 20px}
.top{display:flex;justify-content:space-between;align-items:center;padding:18px 20px}
.brand{font:600 24px Fraunces,Georgia,serif}
button{font:inherit;color:inherit;cursor:pointer}
.icon{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:6px 12px;font-size:18px;transition:transform .15s}
.icon:hover{transform:scale(1.05)}
:focus-visible{outline:3px solid var(--accent);outline-offset:2px}

/* Hero & Quick Date Inputs */
.hero{padding:26px 20px 18px}
.hero h1{font-size:clamp(32px,5vw,52px);max-width:15em;letter-spacing:-.02em}
.hero p{color:var(--muted);max-width:36em;margin:14px 0 0;font-size:18px}
.quick-bar{display:flex;flex-wrap:wrap;gap:14px;align-items:end;background:var(--card);border:1px solid var(--line);border-radius:16px;padding:14px 18px;margin-top:20px;box-shadow:0 8px 24px -16px rgba(14,27,51,.25)}
.field{display:flex;flex-direction:column;gap:4px;font-size:13px;font-weight:600;color:var(--muted)}
.field input[type="date"]{background:var(--soft);color:var(--ink);border:1px solid var(--line);border-radius:10px;padding:8px 12px;font:600 14px Sora,system-ui,sans-serif}

/* Main 2-column grid */
.app{display:grid;grid-template-columns:minmax(0,1.15fr) minmax(0,.85fr);gap:36px;align-items:start;padding-top:26px;padding-bottom:40px}

/* 3D Interactive Calendar */
.scene{perspective:1400px;padding:18px 10px 30px}
.cal{
  position:relative;background:var(--card);border-radius:20px;padding:40px 18px 16px;
  transform-style:preserve-3d;transform:rotateX(var(--rx,0deg)) rotateY(var(--ry,0deg));
  transition:transform .18s ease-out;
  box-shadow:0 6px 0 -1px var(--card2),0 12px 0 -2px var(--card3),0 40px 60px -30px rgba(14,27,51,.55);
}
.rings{
  position:absolute;top:-12px;left:18px;right:18px;height:30px;
  background:radial-gradient(circle at 50% 50%,var(--gold) 0 5px,var(--ink) 6px 9px,transparent 10px) 0 0/46px 30px repeat-x;
  transform:translateZ(24px);pointer-events:none;
}
.head{display:flex;align-items:center;justify-content:space-between;gap:8px;margin-bottom:12px}
.head .nav{background:var(--soft);border:1px solid var(--line);border-radius:12px;width:44px;height:44px;font-size:24px;display:flex;align-items:center;justify-content:center}
.nav:disabled{opacity:.35;cursor:not-allowed}
.sel{display:flex;align-items:center;gap:8px;flex-wrap:wrap;justify-content:center}
.sel span{font-size:30px}
select{background:var(--soft);color:var(--ink);border:1px solid var(--line);border-radius:10px;padding:8px 10px;font:600 15px Sora,system-ui,sans-serif}

/* Calendar Day Grid */
.dow,.days{display:grid;grid-template-columns:repeat(7,1fr);gap:6px;transform-style:preserve-3d}
.dow div{text-align:center;font-size:13px;font-weight:600;color:var(--muted);padding:4px 0}
.dow small{display:block;font-size:15px}
.day{
  position:relative;aspect-ratio:1/1.06;border:1px solid var(--line);background:var(--soft);border-radius:12px;
  display:flex;flex-direction:column;align-items:center;justify-content:center;gap:2px;padding:2px;
  transition:transform .15s,box-shadow .15s,background .15s;transform-style:preserve-3d;
}
.day b{font-size:13px;font-weight:600;color:var(--muted)}
.day i{font-style:normal;font-size:clamp(18px,3.4vw,28px);line-height:1}
.day:not(:disabled):hover,.day:not(:disabled):focus-visible{
  transform:translateZ(22px) scale(1.07);
  box-shadow:0 14px 20px -8px rgba(14,27,51,.45);
  background:var(--card);z-index:2;
}
.day:disabled{opacity:.45;cursor:not-allowed}
.day.today{border:2px solid var(--gold)}
.day.sel{
  background:var(--accent);border-color:var(--accent);
  transform:translateZ(26px) scale(1.08);
  box-shadow:0 16px 24px -8px rgba(59,91,219,.6);
}
.day.sel b{color:var(--accent-ink)}
.days.flip{animation:flip .5s ease-out;transform-origin:top center}
@keyframes flip{from{transform:rotateX(-75deg);opacity:0}to{transform:none;opacity:1}}

.foot{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;margin-top:14px;font-size:14px;color:var(--muted)}
.btn{background:var(--accent);color:var(--accent-ink);border:0;border-radius:10px;padding:10px 18px;font-weight:600;transition:opacity .15s,transform .1s;text-decoration:none;display:inline-flex;align-items:center;justify-content:center;gap:6px}
.btn:hover{opacity:.92}
.btn:active{transform:scale(.98)}
.btn.ghost{background:var(--soft);color:var(--ink);border:1px solid var(--line)}
.btn-group{display:flex;gap:8px;flex-wrap:wrap}

/* Output Results Panel */
.panel{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:26px;position:sticky;top:16px;box-shadow:0 12px 30px -20px rgba(14,27,51,.3)}
.panel .empty{text-align:center;color:var(--muted);padding:20px 0}
.panel .empty b{display:block;font-size:56px;margin-bottom:8px}
.big{font:600 52px Fraunces,Georgia,serif;line-height:1}
.big small{font-size:22px}
.rows{margin:18px 0}
.r{display:flex;justify-content:space-between;gap:14px;padding:10px 0;border-top:1px solid var(--line);font-size:15px}
.r span{color:var(--muted)}
.r b{text-align:right}
.chips{display:flex;gap:8px;flex-wrap:wrap;margin:10px 0 18px}
.chip{border:1px solid var(--line);background:var(--soft);border-radius:99px;padding:5px 12px;font-weight:600;font-size:13px}
.chip.y{color:var(--good)}
.chip.n{color:var(--bad)}
.done{background:var(--soft);border:2px solid var(--good);border-radius:12px;padding:14px;margin-bottom:14px}
.done p{margin:6px 0 0;font-size:14px}
.wa-box{background:var(--soft);border:1px solid var(--line);border-radius:12px;padding:14px;margin-bottom:12px;display:flex;flex-direction:column;gap:10px}
.wa-box label{font-size:13px;font-weight:600;color:var(--muted)}
.wa-row{display:flex;gap:8px}
.wa-row input{flex:1;min-width:0;background:var(--card);color:var(--ink);border:1px solid var(--line);border-radius:10px;padding:9px 12px;font:600 14px Sora,system-ui,sans-serif}
.btn.wa{background:#25D366;color:#0B1222;font-weight:700}
.btn.cal-btn{background:var(--soft);color:var(--ink);border:1px solid var(--line);font-weight:600}
.btn.alarm-btn{background:var(--gold);color:#0B1222;font-weight:700}
.alarm-box{background:var(--soft);border:1px solid var(--line);border-radius:12px;padding:14px;margin-bottom:12px;display:flex;flex-direction:column;gap:10px}
.alarm-box label{font-size:13px;font-weight:600;color:var(--muted)}
.alarm-row{display:flex;gap:8px;flex-wrap:wrap}
.alarm-row input{flex:1;min-width:130px;background:var(--card);color:var(--ink);border:1px solid var(--line);border-radius:10px;padding:9px 12px;font:600 14px Sora,system-ui,sans-serif}
.alarm-status{font-size:13px;font-weight:600;color:var(--good);background:var(--card);border:1px solid var(--line);border-radius:8px;padding:8px 10px;display:flex;justify-content:space-between;align-items:center;gap:8px}
.alarm-modal{position:fixed;inset:0;background:rgba(11,18,34,.75);backdrop-filter:blur(4px);display:none;align-items:center;justify-content:center;z-index:999;padding:20px}
.alarm-modal.open{display:flex}
.alarm-card{background:var(--card);border:2px solid var(--gold);border-radius:20px;padding:28px;max-width:400px;width:100%;text-align:center;box-shadow:0 24px 48px rgba(0,0,0,.45);animation:pulseBox 1s infinite alternate}
@keyframes pulseBox{from{transform:scale(1)}to{transform:scale(1.03)}}
.alarm-card b{font-size:54px;display:block;margin-bottom:8px}
.live-ticker{display:inline-block;background:var(--soft);border:1px solid var(--line);border-radius:8px;padding:4px 10px;font-size:13px;font-weight:600;color:var(--accent);margin-top:6px}
.msg{min-height:1.5em;color:var(--good);font-weight:600;margin:8px 0 0;font-size:14px}

/* Steps & FAQ */
.steps{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;padding:10px 20px 40px}
.steps div{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:20px}
.steps b{font-size:30px;display:block}
.steps h3{font-size:20px;margin:8px 0 6px}
.steps p{margin:0;color:var(--muted);font-size:15px}

/* AdSense / Ad Network Slot Containers */
.ad-slot{margin:18px auto;padding:14px;border:1px dashed var(--line);border-radius:14px;background:var(--card);text-align:center;color:var(--muted);font-size:12px;letter-spacing:.04em;text-transform:uppercase;min-height:90px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:4px}

/* Informative Articles & Guides (AdSense Value Content) */
.guides{padding:10px 20px 36px;display:grid;grid-template-columns:1fr 1fr;gap:22px}
.article-card{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:24px}
.article-card h2{font-size:24px;margin-bottom:12px}
.article-card h3{font-size:17px;margin:16px 0 6px;color:var(--accent)}
.article-card p,.article-card li{color:var(--muted);font-size:15px;line-height:1.65}
.article-card ul{padding-left:20px;margin:8px 0}
.age-table{width:100%;border-collapse:collapse;margin-top:12px;font-size:14px}
.age-table th,.age-table td{padding:9px 10px;border-bottom:1px solid var(--line);text-align:left}
.age-table th{color:var(--ink);font-weight:700;background:var(--soft)}

/* Policy, About & Contact Modals / Footer Navigation */
.faq{padding:0 20px 30px;max-width:760px}
.faq h2{font-size:30px;margin-bottom:14px}
.faq details{border-top:1px solid var(--line);padding:14px 0}
.faq summary{cursor:pointer;font-weight:600}
.faq p{color:var(--muted);margin:8px 0 0}
.legal-links{display:flex;justify-content:center;gap:18px;flex-wrap:wrap;margin-bottom:12px}
.legal-links button{background:none;border:0;color:var(--accent);font-weight:600;font-size:14px;text-decoration:underline;padding:4px 6px}
.info-modal{position:fixed;inset:0;background:rgba(11,18,34,.75);backdrop-filter:blur(4px);display:none;align-items:center;justify-content:center;z-index:998;padding:20px}
.info-modal.open{display:flex}
.info-card{background:var(--card);border:1px solid var(--line);border-radius:20px;padding:26px;max-width:580px;width:100%;max-height:85vh;overflow-y:auto;box-shadow:0 24px 48px rgba(0,0,0,.4)}
.info-head{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-bottom:14px;padding-bottom:10px;border-bottom:1px solid var(--line)}
.info-body p,.info-body li{color:var(--muted);font-size:15px;line-height:1.6}
.contact-form{display:flex;flex-direction:column;gap:10px;margin-top:12px}
.contact-form input,.contact-form textarea{background:var(--soft);color:var(--ink);border:1px solid var(--line);border-radius:10px;padding:10px 12px;font:14px Sora,system-ui,sans-serif;width:100%}
footer{border-top:1px solid var(--line);padding:22px 20px 34px;color:var(--muted);font-size:14px;text-align:center}

/* Responsive Breakpoints */
@media (max-width:860px){
  .app{grid-template-columns:1fr}
  .panel{position:static}
  .steps,.guides{grid-template-columns:1fr}
  .cal{padding:38px 10px 12px}
  .dow,.days{gap:4px}
  .big{font-size:44px}
}
@media (prefers-reduced-motion:reduce){
  .cal,.day{transition:none}
  .days.flip{animation:none}
}
</style>
</head>
<body>
<!-- Top Navigation Bar -->
<header class="wrap top">
  <span class="brand">📅 Agecal</span>
  <button class="icon" id="theme" aria-label="Switch light or dark theme" title="Toggle Light/Dark Theme">🌓</button>
</header>

<!-- Hero & Quick Date Selection Bar -->
<section class="wrap hero">
  <h1>Pick a birth date. See exactly how old you are.</h1>
  <p>Click any date on the calendar or type it below. Get completed years, months, days, milestones, and your next birthday countdown.</p>
  <div class="quick-bar">
    <label class="field">Birth Date (Quick Jump)
      <input type="date" id="dobInput" min="1900-01-01">
    </label>
    <label class="field">Calculate Age As Of
      <input type="date" id="refInput" min="1900-01-01">
    </label>
    <button class="btn ghost" id="resetRefBtn" type="button" style="display:none">Reset to Today</button>
  </div>
</section>

<!-- Interactive 3D Calendar & Output Panel -->
<section class="wrap app">
  <div class="scene" id="scene">
    <div class="cal" id="cal">
      <div class="rings" aria-hidden="true"></div>
      <div class="head">
        <button class="nav" id="prev" aria-label="Previous month">‹</button>
        <div class="sel">
          <span id="memo" aria-hidden="true"></span>
          <select id="ms" aria-label="Month"></select>
          <select id="ys" aria-label="Year"></select>
        </div>
        <button class="nav" id="next" aria-label="Next month">›</button>
      </div>
      <div class="dow" id="dow" aria-hidden="true"></div>
      <div class="days" id="days"></div>
      <div class="foot">
        <button class="btn ghost" id="todayBtn" type="button">Select Today</button>
        <span>🔒 Dates after target date are locked</span>
      </div>
    </div>
  </div>
  <aside class="panel" id="out" aria-live="polite"></aside>
</section>

<!-- Top Ad Banner Slot (Paste Google AdSense / Adsterra Responsive Ad Code Here) -->
<div class="wrap">
  <div class="ad-slot" aria-label="Advertisement">
    <span>Advertisement Space</span>
    <small>Place your Google AdSense or Ad Network display banner code here</small>
  </div>
</div>

<!-- Feature Overview Cards -->
<section class="steps wrap">
  <div><b>👆</b><h3>Pick or type a date</h3><p>Click directly on the 3D calendar or use the quick date box to jump to any year since 1900.</p></div>
  <div><b>🧮</b><h3>See full breakdown</h3><p>Get exact years, months, days, total hours lived, zodiac sign, and 1,000-day milestones.</p></div>
  <div><b>📲</b><h3>Confirm & Share</h3><p>Lock in your date to copy a clean summary or share your age stats directly on WhatsApp.</p></div>
</section>

<!-- In-Depth Educational Articles & Guides (High-Value Content for Search & AdSense) -->
<section class="guides wrap" id="guides">
  <article class="article-card">
    <h2>How Exact Age Calculation Works</h2>
    <p>Calculating chronological age may sound simple, but calendar variations—such as months having 28, 30, or 31 days and leap years occurring every four years—require precise date arithmetic.</p>
    <h3>1. Completed Years, Months &amp; Days</h3>
    <p>Agecal uses the standard Gregorian calendar method used by government agencies, universities, and financial institutions. First, full calendar years are counted from your birth date to your most recent birthday. Next, completed full months are measured, and finally the exact remaining days are added.</p>
    <h3>2. Leap Year &amp; February 29 Rules</h3>
    <p>A leap year occurs every 4 years (divisible by 4, except century years unless divisible by 400). If you were born on <strong>29 February</strong>, your official birthday in non-leap years is recognized on <strong>1 March</strong> so your age increments accurately without missing a day.</p>
    <h3>3. Why Target Date Calculation Matters</h3>
    <p>Competitive exams (like UPSC, SSC, Banking, and State PSC) and admission portals specify an exact <em>cut-off date</em> (e.g., 1st January or 1st August). Using the <strong>"Calculate Age As Of"</strong> picker at the top lets you verify eligibility down to the exact day.</p>
  </article>

  <article class="article-card">
    <h2>Important Legal Age Limits in India</h2>
    <p>Knowing your exact chronological age is essential for official documentation, legal rights, and eligibility criteria across India. Here is a quick reference guide:</p>
    <table class="age-table">
      <thead>
        <tr><th>Milestone / Eligibility</th><th>Minimum Age</th></tr>
      </thead>
      <tbody>
        <tr><td>Gearless Two-Wheeler License (up to 50cc)</td><td><strong>16 Years</strong></td></tr>
        <tr><td>Voter ID Registration &amp; Voting Rights</td><td><strong>18 Years</strong></td></tr>
        <tr><td>Permanent Driving License (LMV / Car)</td><td><strong>18 Years</strong></td></tr>
        <tr><td>PAN Card (Major) &amp; Independent Bank Account</td><td><strong>18 Years</strong></td></tr>
        <tr><td>Minimum Legal Age for Marriage (Women)</td><td><strong>18 Years</strong></td></tr>
        <tr><td>Minimum Legal Age for Marriage (Men)</td><td><strong>21 Years</strong></td></tr>
        <tr><td>Civil Services (UPSC) &amp; Graduate Govt. Exams</td><td><strong>21 Years</strong></td></tr>
        <tr><td>Senior Citizen Benefits &amp; Tax Exemptions</td><td><strong>60 Years</strong></td></tr>
      </tbody>
    </table>
    <p style="margin-top:12px"><em>Tip: Use the age badges (13+, 16+, 18+, 21+) in the result panel above to instantly check standard eligibility thresholds.</em></p>
  </article>
</section>

<!-- Frequently Asked Questions -->
<section class="faq wrap">
  <h2>Questions</h2>
  <details><summary>Can I check my age for an upcoming exam or cutoff date?</summary><p>Yes. Use the "Calculate Age As Of" date picker at the top to see your exact age on any past or future date.</p></details>
  <details><summary>Is my date stored?</summary><p>No. Everything runs locally in your browser and no personal dates are saved or transmitted.</p></details>
  <details><summary>How are leap-day birthdays counted?</summary><p>People born on 29 February have their birthday counted on 1 March in years that are not leap years.</p></details>
</section>

<!-- Bottom Ad Banner Slot -->
<div class="wrap">
  <div class="ad-slot" aria-label="Advertisement">
    <span>Advertisement Space</span>
    <small>Place your secondary display or multiplex ad unit code here</small>
  </div>
</div>

<footer>
  <nav class="legal-links" aria-label="Site Information">
    <button type="button" data-modal="about">About Us</button>
    <button type="button" data-modal="privacy">Privacy Policy</button>
    <button type="button" data-modal="terms">Terms of Use</button>
    <button type="button" data-modal="contact">Contact Us</button>
 
