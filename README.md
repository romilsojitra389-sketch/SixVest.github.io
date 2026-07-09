<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SixVest — Every Six Starts a Lifetime of Investing</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Anton&family=Space+Mono:wght@400;700&family=Lora:ital,wght@0,400;0,500;0,600;1,400&display=swap" rel="stylesheet">
<style>
  :root{
    --pitch-dark:#0E2018;
    --pitch-mid:#173626;
    --pitch-line:#2C5A3E;
    --turf:#3C8552;
    --ball:#D6472E;
    --ball-dim:#B93B25;
    --gold:#E7B84B;
    --chalk:#F1EEE4;
    --chalk-dim:#C7D3C9;
    --ink:#0E1912;
    --ink-soft:#3C4A41;
    --paper:#FFFFFF;
    --paper-tint:#F5F7F4;
    --line:#DEE5DF;
    --radius:14px;
  }
  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    margin:0;
    background:var(--paper);
    color:var(--ink);
    font-family:'Lora', Georgia, serif;
    font-size:17px;
    line-height:1.6;
    -webkit-font-smoothing:antialiased;
  }
  h1,h2,h3,.display{
    font-family:'Anton', 'Arial Narrow', sans-serif;
    font-weight:400;
    text-transform:uppercase;
    letter-spacing:0.01em;
    line-height:1.02;
    margin:0;
  }
  .mono{ font-family:'Space Mono', monospace; }
  a{ color:inherit; }
  img,svg{ display:block; max-width:100%; }
  .wrap{ max-width:1180px; margin:0 auto; padding:0 28px; }
  section{ position:relative; }

  @media (prefers-reduced-motion: reduce){
    *{ animation-duration:0.001ms !important; animation-iteration-count:1 !important; transition-duration:0.001ms !important; }
  }

  /* ---------- NAV ---------- */
  header.nav{
    position:sticky; top:0; z-index:50;
    background:rgba(14,32,24,0.92);
    backdrop-filter:blur(8px);
    border-bottom:1px solid rgba(231,184,75,0.18);
  }
  .nav-inner{
    display:flex; align-items:center; justify-content:space-between;
    padding:16px 28px; max-width:1180px; margin:0 auto;
  }
  .logo{
    display:flex; align-items:center; gap:10px;
    color:var(--chalk); font-family:'Anton',sans-serif; font-size:22px; letter-spacing:0.03em;
  }
  .logo .dot{
    width:12px; height:12px; border-radius:50%; background:var(--ball);
    box-shadow:0 0 0 3px rgba(214,71,46,0.25);
  }
  .nav-cta{
    background:var(--gold); color:var(--ink); border:none;
    font-family:'Space Mono',monospace; font-weight:700; font-size:13px;
    letter-spacing:0.06em; text-transform:uppercase;
    padding:11px 20px; border-radius:100px; cursor:pointer;
  }
  .nav-cta:hover{ background:#f0c766; }

  /* ---------- HERO ---------- */
  .hero{
    background:
      radial-gradient(ellipse 80% 60% at 50% -10%, rgba(60,133,82,0.35), transparent 60%),
      linear-gradient(180deg, var(--pitch-dark) 0%, #0B1A13 100%);
    color:var(--chalk);
    padding:76px 0 90px;
    overflow:hidden;
  }
  .hero-inner{
    max-width:1180px; margin:0 auto; padding:0 28px;
    display:grid; grid-template-columns:1fr; gap:48px;
  }
  .eyebrow{
    font-family:'Space Mono',monospace; font-size:12.5px; letter-spacing:0.16em;
    color:var(--gold); text-transform:uppercase; margin-bottom:18px; display:flex; align-items:center; gap:10px;
  }
  .eyebrow::before{ content:''; width:22px; height:1px; background:var(--gold); display:inline-block; }
  .hero h1{
    font-size:clamp(40px,6.2vw,78px);
    color:var(--chalk);
    max-width:820px;
  }
  .hero h1 em{ font-style:normal; color:var(--gold); }
  .hero p.lede{
    font-family:'Lora',serif; font-size:19px; color:var(--chalk-dim);
    max-width:560px; margin-top:22px;
  }

  /* Split-flap scoreboard */
  .board-wrap{ margin-top:44px; }
  .board-label{
    font-family:'Space Mono',monospace; font-size:11.5px; color:var(--chalk-dim);
    letter-spacing:0.14em; text-transform:uppercase; margin-bottom:10px;
  }
  .board{
    display:inline-flex; gap:6px; padding:14px; background:#0A1A12;
    border:1px solid var(--pitch-line); border-radius:10px;
    box-shadow: inset 0 2px 10px rgba(0,0,0,0.5);
  }
  .flip-unit{
    width:34px; height:48px; background:#122A1D; border-radius:4px;
    position:relative; overflow:hidden;
    border:1px solid #234331;
  }
  .flip-unit::after{
    content:''; position:absolute; left:0; right:0; top:50%; height:1px;
    background:rgba(0,0,0,0.55); transform:translateY(-0.5px); z-index:3;
  }
  .flip-char{
    position:absolute; inset:0; display:flex; align-items:center; justify-content:center;
    font-family:'Space Mono',monospace; font-weight:700; font-size:24px; color:var(--gold);
    backface-visibility:hidden;
  }
  .flip-unit.flipping .flip-char{ animation:flipChar 0.5s ease; }
  @keyframes flipChar{
    0%{ transform:rotateX(0deg); }
    49%{ transform:rotateX(-90deg); }
    50%{ transform:rotateX(90deg); }
    100%{ transform:rotateX(0deg); }
  }
  .board-caption{
    margin-top:14px; font-family:'Space Mono',monospace; font-size:13px; color:var(--chalk-dim);
  }
  .board-caption strong{ color:var(--gold); }

  .hero-cta-row{ display:flex; flex-wrap:wrap; gap:14px; margin-top:38px; align-items:center; }
  .btn-primary{
    background:var(--ball); color:var(--chalk); border:none;
    font-family:'Space Mono',monospace; font-weight:700; font-size:14px;
    letter-spacing:0.05em; text-transform:uppercase;
    padding:16px 30px; border-radius:100px; cursor:pointer;
  }
  .btn-primary:hover{ background:#e35339; }
  .hero-note{ font-family:'Space Mono',monospace; font-size:12.5px; color:var(--chalk-dim); }

  /* ---------- STATS / PROBLEM ---------- */
  .stats{ padding:96px 0 88px; background:var(--paper); }
  .section-head{ max-width:640px; margin-bottom:56px; }
  .section-tag{
    font-family:'Space Mono',monospace; font-size:12px; letter-spacing:0.14em;
    text-transform:uppercase; color:var(--ball); margin-bottom:14px; display:block;
  }
  .section-head h2{ font-size:clamp(28px,3.4vw,42px); color:var(--ink); }
  .section-head p{ margin-top:16px; color:var(--ink-soft); font-size:16.5px; max-width:560px; }

  .stat-row{
    display:grid; grid-template-columns:repeat(3,1fr); gap:1px;
    background:var(--line); border:1px solid var(--line); border-radius:var(--radius); overflow:hidden;
  }
  .stat-cell{ background:var(--paper); padding:34px 30px; }
  .stat-num{ font-family:'Anton',sans-serif; font-size:52px; color:var(--pitch-dark); line-height:1; }
  .stat-num span{ color:var(--ball); }
  .stat-desc{ margin-top:12px; color:var(--ink-soft); font-size:14.5px; }
  .stat-src{ margin-top:10px; font-family:'Space Mono',monospace; font-size:11px; color:#9AA69C; }

  @media (max-width:820px){ .stat-row{ grid-template-columns:1fr; } }

  /* ---------- HOW IT WORKS ---------- */
  .how{ background:var(--paper-tint); padding:100px 0; border-top:1px solid var(--line); border-bottom:1px solid var(--line); }
  .innings{ display:grid; grid-template-columns:repeat(4,1fr); gap:22px; }
  @media (max-width:980px){ .innings{ grid-template-columns:repeat(2,1fr); } }
  @media (max-width:560px){ .innings{ grid-template-columns:1fr; } }
  .inning-card{
    background:var(--paper); border:1px solid var(--line); border-radius:var(--radius);
    padding:28px 24px; position:relative;
  }
  .inning-over{
    font-family:'Space Mono',monospace; font-size:12px; color:var(--gold-dark,#9C7A21);
    background:#FBF2DC; display:inline-block; padding:4px 10px; border-radius:100px;
    letter-spacing:0.06em; margin-bottom:18px;
  }
  .inning-card h3{ font-size:19px; color:var(--ink); text-transform:none; font-family:'Lora',serif; font-weight:600; }
  .inning-card p{ margin-top:10px; font-size:14.5px; color:var(--ink-soft); }

  .rule-strip{
    margin-top:40px; background:var(--pitch-dark); color:var(--chalk);
    border-radius:var(--radius); padding:26px 30px;
    display:flex; gap:18px; align-items:flex-start;
  }
  .rule-strip .mark{ font-family:'Anton',sans-serif; color:var(--gold); font-size:26px; flex-shrink:0; }
  .rule-strip p{ margin:0; font-size:15px; color:var(--chalk-dim); }
  .rule-strip strong{ color:var(--chalk); }

  /* ---------- NOT GAMBLING ---------- */
  .compare{ padding:100px 0; }
  .compare-grid{ display:grid; grid-template-columns:1fr 1fr; gap:20px; }
  @media (max-width:820px){ .compare-grid{ grid-template-columns:1fr; } }
  .compare-card{ border-radius:var(--radius); padding:32px 28px; }
  .compare-card.bad{ background:#FBEDE9; border:1px solid #F0CFC4; }
  .compare-card.good{ background:#EAF3EC; border:1px solid #C9E0CD; }
  .compare-title{ font-family:'Space Mono',monospace; font-size:13px; letter-spacing:0.06em; text-transform:uppercase; margin-bottom:20px; font-weight:700; }
  .compare-card.bad .compare-title{ color:#B23A1E; }
  .compare-card.good .compare-title{ color:#2C7A4B; }
  .compare-list{ list-style:none; margin:0; padding:0; }
  .compare-list li{
    display:flex; gap:12px; padding:12px 0; font-size:14.5px;
    border-bottom:1px solid rgba(0,0,0,0.06);
  }
  .compare-list li:last-child{ border-bottom:none; }
  .compare-card.bad .compare-list li::before{ content:'✕'; color:#B23A1E; font-weight:700; }
  .compare-card.good .compare-list li::before{ content:'✓'; color:#2C7A4B; font-weight:700; }

  /* ---------- MISSION ---------- */
  .mission{
    background:linear-gradient(180deg,#0E2018,#0A1710);
    color:var(--chalk); padding:110px 0; text-align:center;
  }
  .mission h2{
    font-size:clamp(30px,4.6vw,54px); max-width:820px; margin:0 auto; color:var(--chalk);
  }
  .mission h2 em{ color:var(--gold); font-style:normal; }
  .mission p{ max-width:560px; margin:24px auto 0; color:var(--chalk-dim); font-size:16.5px; }

  /* ---------- WAITLIST ---------- */
  .waitlist{ padding:100px 0 120px; background:var(--paper); text-align:center; }
  .waitlist-card{
    max-width:640px; margin:0 auto; background:var(--paper-tint);
    border:1px solid var(--line); border-radius:20px; padding:52px 40px;
  }
  .waitlist h2{ font-size:clamp(26px,3.4vw,38px); color:var(--ink); }
  .waitlist p{ color:var(--ink-soft); margin-top:14px; font-size:15.5px; }
  .form-row{
    display:flex; gap:10px; margin-top:30px; flex-wrap:wrap; justify-content:center;
  }
  .form-row input[type=email]{
    flex:1; min-width:220px; padding:15px 18px; border-radius:100px;
    border:1px solid #C7D0C9; font-family:'Lora',serif; font-size:15px; background:var(--paper);
  }
  .form-row input[type=email]:focus{ outline:3px solid rgba(214,71,46,0.35); border-color:var(--ball); }
  .form-note{ margin-top:16px; font-family:'Space Mono',monospace; font-size:12px; color:#8B978D; }
  .success-msg{ display:none; margin-top:24px; font-family:'Space Mono',monospace; color:#2C7A4B; font-size:14px; }

  /* ---------- FOOTER ---------- */
  footer{ background:var(--pitch-dark); color:var(--chalk-dim); padding:44px 0; }
  .footer-inner{ display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:16px; }
  .footer-inner .logo{ font-size:17px; }
  .footer-links{ display:flex; gap:24px; font-family:'Space Mono',monospace; font-size:12.5px; }
  .footer-links a{ text-decoration:none; color:var(--chalk-dim); }
  .footer-links a:hover{ color:var(--gold); }
  .disclosure{
    max-width:1180px; margin:20px auto 0; padding:0 28px;
    font-family:'Space Mono',monospace; font-size:11px; color:#5E7264; line-height:1.7;
  }

  :focus-visible{ outline:3px solid var(--gold); outline-offset:2px; }
</style>
</head>
<body>

<header class="nav">
  <div class="nav-inner">
    <div class="logo"><span class="dot"></span>SIXVEST</div>
    <button class="nav-cta" onclick="document.getElementById('join').scrollIntoView({behavior:'smooth'})">Join waitlist</button>
  </div>
</header>

<section class="hero">
  <div class="hero-inner">
    <div>
      <span class="eyebrow">Investing, reimagined for cricket-mad India</span>
      <h1>Every <em>six</em> starts a lifetime of investing.</h1>
      <p class="lede">SixVest turns match-day excitement into a real, lasting investment habit — small automatic top-ups on every six, four and win, with a steady SIP running quietly underneath all season long.</p>

      <div class="board-wrap">
        <div class="board-label">Live on the boundary board</div>
        <div class="board" id="board" aria-label="Animated scoreboard showing cricket events triggering investments"></div>
        <div class="board-caption">Team hits a six → <strong>₹6 invested</strong>, same rule every over, every match.</div>
      </div>

      <div class="hero-cta-row">
        <button class="btn-primary" onclick="document.getElementById('join').scrollIntoView({behavior:'smooth'})">Get early access</button>
        <span class="hero-note">Free to join · No app yet · Founding pilot this season</span>
      </div>
    </div>
  </div>
</section>

<section class="stats">
  <div class="wrap">
    <div class="section-head">
      <span class="section-tag">The problem</span>
      <h2>Most people don't need convincing. They need a reason to start today.</h2>
      <p>India already knows investing matters — the gap is between knowing and doing, and between starting and staying.</p>
    </div>
    <div class="stat-row">
      <div class="stat-cell">
        <div class="stat-num">63<span>%</span></div>
        <div class="stat-desc">of Indian households are already aware of at least one securities market product.</div>
        <div class="stat-src">SEBI Investor Survey, 2025</div>
      </div>
      <div class="stat-cell">
        <div class="stat-num">~80<span>%</span></div>
        <div class="stat-desc">of non-investors still say they'd rather hold risk-free returns — confidence is the real block.</div>
        <div class="stat-src">Industry non-investor research, 2025</div>
      </div>
      <div class="stat-cell">
        <div class="stat-num">2.9<span>%</span></div>
        <div class="stat-desc">of retail participants stay actively investing beyond 100 days.</div>
        <div class="stat-src">NSE participation data, FY26</div>
      </div>
    </div>
  </div>
</section>

<section class="how">
  <div class="wrap">
    <div class="section-head">
      <span class="section-tag">How it works</span>
      <h2>Cricket gets you in. Discipline keeps you invested.</h2>
      <p>Four simple stages, from a boundary hit to a real, growing portfolio in your own name.</p>
    </div>
    <div class="innings">
      <div class="inning-card">
        <span class="inning-over">Stage 1</span>
        <h3>A boundary falls</h3>
        <p>A six, four, century or match win is detected through a licensed live sports feed — nothing decided in real time, nothing reactive to odds.</p>
      </div>
      <div class="inning-card">
        <span class="inning-over">Stage 2</span>
        <h3>A fixed top-up queues</h3>
        <p>A small, pre-set amount you chose in advance — ₹6 on a six, for example — is queued for investment. Always the same rule, match after match.</p>
      </div>
      <div class="inning-card">
        <span class="inning-over">Stage 3</span>
        <h3>Your SIP keeps running</h3>
        <p>Even when there's no match on, your regular monthly SIP continues underneath — cricket adds fun spikes, it never replaces the habit.</p>
      </div>
      <div class="inning-card">
        <span class="inning-over">Stage 4</span>
        <h3>Real units, your account</h3>
        <p>Money is invested through a licensed broker or fund partner. You see real NAV and real units — never a wallet balance we control.</p>
      </div>
    </div>

    <div class="rule-strip">
      <span class="mark">§</span>
      <p><strong>The one rule we never break:</strong> a match event can only ever change how much or when we invest — never whether money comes back, or from whom. Every rupee always lands in an asset you own, whatever the scoreline.</p>
    </div>
  </div>
</section>

<section class="compare">
  <div class="wrap">
    <div class="section-head">
      <span class="section-tag">Clearing this up early</span>
      <h2>This is not a betting app wearing an investing costume.</h2>
    </div>
    <div class="compare-grid">
      <div class="compare-card bad">
        <div class="compare-title">Real-money gaming</div>
        <ul class="compare-list">
          <li>You pay in, hoping to win more based on an outcome</li>
          <li>Payout depends entirely on the match result</li>
          <li>Money can move between players in a shared pool</li>
          <li>No underlying asset — value is purely the bet itself</li>
        </ul>
      </div>
      <div class="compare-card good">
        <div class="compare-title">SixVest</div>
        <ul class="compare-list">
          <li>You contribute a fixed, pre-set amount every event</li>
          <li>The payout is always the same: your own fund units</li>
          <li>Money only ever flows into your own portfolio</li>
          <li>Backed by real mutual fund and gold assets</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<section class="mission">
  <div class="wrap">
    <h2>Our motto is simple: make investing <em>fun</em>, never stressful.</h2>
    <p>No jargon, no scary charts, no pressure to time the market. Just small, joyful nudges that turn into a habit you barely notice — until you check your portfolio a year from now.</p>
  </div>
</section>

<section class="waitlist" id="join">
  <div class="wrap">
    <div class="waitlist-card">
      <span class="section-tag">Founding pilot</span>
      <h2>Be first on the boundary board.</h2>
      <p>We're running a small pilot this cricket season before building the full app. Join the list and we'll bring you in early.</p>
      <form class="form-row" id="waitlist-form">
        <input type="email" id="email-input" placeholder="you@email.com" required aria-label="Email address">
        <button type="submit" class="btn-primary">Notify me</button>
      </form>
      <div class="success-msg" id="success-msg">You're on the list — we'll be in touch before the next season starts.</div>
      <div class="form-note">No spam. One email when the pilot opens.</div>
    </div>
  </div>
</section>

<footer>
  <div class="wrap footer-inner">
    <div class="logo"><span class="dot"></span>SIXVEST</div>
    <div class="footer-links">
      <a href="#join">Waitlist</a>
      <a href="#">How it works</a>
      <a href="#">Contact</a>
    </div>
  </div>
  <div class="disclosure">
    SixVest is a concept currently in pilot testing and is not yet a registered investment platform. Nothing on this page is investment advice. Any future product will operate through licensed brokers / AMFI-registered distribution partners, and mutual fund investments are subject to market risk.
  </div>
</footer>

<script>
  // Split-flap boundary board
  const messages = ["SIX  ", "FOUR ", "WIN  ", "SIP  "];
  const boardEl = document.getElementById('board');
  const width = 5;
  let units = [];

  for(let i=0;i<width;i++){
    const u = document.createElement('div');
    u.className = 'flip-unit';
    const c = document.createElement('div');
    c.className = 'flip-char';
    c.textContent = messages[0][i];
    u.appendChild(c);
    boardEl.appendChild(u);
    units.push({el:u, charEl:c});
  }

  let msgIndex = 0;
  const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

  function setMessage(next){
    const target = messages[next];
    units.forEach((u, i) => {
      const newChar = target[i];
      if(newChar === u.charEl.textContent) return;
      if(prefersReduced){
        u.charEl.textContent = newChar;
        return;
      }
      u.el.classList.add('flipping');
      setTimeout(() => { u.charEl.textContent = newChar; }, 250);
      setTimeout(() => { u.el.classList.remove('flipping'); }, 520);
    });
  }

  if(!prefersReduced){
    setInterval(() => {
      msgIndex = (msgIndex + 1) % messages.length;
      setMessage(msgIndex);
    }, 2200);
  }

  // Waitlist form (front-end only demo)
  document.getElementById('waitlist-form').addEventListener('submit', function(e){
    e.preventDefault();
    const form = e.target;
    const success = document.getElementById('success-msg');
    form.style.display = 'none';
    success.style.display = 'block';
  });
</script>

</body>
</html>