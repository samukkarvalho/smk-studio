<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>SMK Studio — Video Editing</title>

<link rel="preconnect" href="https://fonts.googleapis.com">

<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700;900\&family=Rajdhani:wght@400;500;600;700\&family=JetBrains+Mono:wght@400;500;600\&display=swap" rel="stylesheet">

<style>

&#x20; :root{

&#x20;   --bg: #06060a;

&#x20;   --bg-soft: #0c0c16;

&#x20;   --panel: #0f1020;

&#x20;   --blue: #3ecbff;

&#x20;   --blue-dim: #1b6f9c;

&#x20;   --purple: #b565ff;

&#x20;   --purple-dim: #6a3aa8;

&#x20;   --pink: #ff5ec4;

&#x20;   --text: #eef0ff;

&#x20;   --text-dim: #9aa0c8;

&#x20;   --line: rgba(160,170,255,0.14);

&#x20;   --glow-blue: 0 0 14px rgba(62,203,255,0.55), 0 0 40px rgba(62,203,255,0.18);

&#x20;   --glow-purple: 0 0 14px rgba(181,101,255,0.55), 0 0 40px rgba(181,101,255,0.18);

&#x20; }

&#x20; \*{box-sizing:border-box;}

&#x20; html{scroll-behavior:smooth;}

&#x20; body{

&#x20;   margin:0; background:var(--bg); color:var(--text);

&#x20;   font-family:'Rajdhani', sans-serif; font-size:17px; line-height:1.5;

&#x20;   overflow-x:hidden;

&#x20; }

&#x20; h1,h2,h3, .display{ font-family:'Orbitron', sans-serif; letter-spacing:0.02em; margin:0; }

&#x20; .mono{ font-family:'JetBrains Mono', monospace; letter-spacing:0.02em; }

&#x20; a{color:inherit; text-decoration:none;}

&#x20; .wrap{ max-width:1180px; margin:0 auto; padding:0 28px; }

&#x20; .bg-fx{

&#x20;   position:fixed; inset:0; z-index:0; pointer-events:none;

&#x20;   background:

&#x20;     radial-gradient(600px 400px at 15% -5%, rgba(181,101,255,0.16), transparent 60%),

&#x20;     radial-gradient(700px 500px at 85% 10%, rgba(62,203,255,0.14), transparent 60%),

&#x20;     linear-gradient(var(--bg), var(--bg));

&#x20; }

&#x20; .bg-fx::after{

&#x20;   content:""; position:absolute; inset:0;

&#x20;   background-image:

&#x20;     linear-gradient(rgba(160,170,255,0.05) 1px, transparent 1px),

&#x20;     linear-gradient(90deg, rgba(160,170,255,0.05) 1px, transparent 1px);

&#x20;   background-size:44px 44px;

&#x20;   mask-image: radial-gradient(1200px 700px at 50% 0%, black, transparent 75%);

&#x20; }

&#x20; .orb{

&#x20;   position:fixed; z-index:0; pointer-events:none;

&#x20;   border-radius:50%; filter:blur(70px); opacity:0.55;

&#x20;   will-change:transform;

&#x20; }

&#x20; .orb1{

&#x20;   width:520px; height:520px; top:-120px; left:-160px;

&#x20;   background:radial-gradient(circle, rgba(181,101,255,0.55), transparent 70%);

&#x20;   animation:drift1 22s ease-in-out infinite;

&#x20; }

&#x20; .orb2{

&#x20;   width:460px; height:460px; top:30%; right:-180px;

&#x20;   background:radial-gradient(circle, rgba(62,203,255,0.5), transparent 70%);

&#x20;   animation:drift2 26s ease-in-out infinite;

&#x20; }

&#x20; .orb3{

&#x20;   width:400px; height:400px; bottom:-140px; left:35%;

&#x20;   background:radial-gradient(circle, rgba(255,94,196,0.4), transparent 70%);

&#x20;   animation:drift3 30s ease-in-out infinite;

&#x20; }

&#x20; @keyframes drift1{

&#x20;   0%,100%{ transform:translate(0,0) scale(1); }

&#x20;   50%{ transform:translate(60px,80px) scale(1.15); }

&#x20; }

&#x20; @keyframes drift2{

&#x20;   0%,100%{ transform:translate(0,0) scale(1); }

&#x20;   50%{ transform:translate(-70px,60px) scale(1.1); }

&#x20; }

&#x20; @keyframes drift3{

&#x20;   0%,100%{ transform:translate(0,0) scale(1); }

&#x20;   50%{ transform:translate(50px,-50px) scale(1.2); }

&#x20; }

&#x20; @media (prefers-reduced-motion: reduce){ .orb{animation:none !important;} }

&#x20; header{

&#x20;   position:sticky; top:0; z-index:50;

&#x20;   background:rgba(6,6,10,0.75); backdrop-filter:blur(10px); border-bottom:1px solid var(--line);

&#x20; }

&#x20; .nav{ display:flex; align-items:center; justify-content:space-between; padding:16px 28px; max-width:1180px; margin:0 auto; gap:16px; }

&#x20; .logo{ font-size:20px; font-weight:900; color:var(--text); white-space:nowrap;}

&#x20; .logo span{color:var(--blue); text-shadow:var(--glow-blue);}

&#x20; .nav-links{ display:flex; gap:30px; font-weight:600; font-size:15px; letter-spacing:0.05em; text-transform:uppercase; color:var(--text-dim); }

&#x20; .nav-links a{transition:color .2s;}

&#x20; .nav-links a:hover{color:var(--blue);}

&#x20; .nav-right{display:flex; align-items:center; gap:14px;}

&#x20; .lang-toggle{ display:flex; border:1px solid var(--line); border-radius:20px; overflow:hidden; font-family:'JetBrains Mono',monospace; font-size:12px; }

&#x20; .lang-toggle button{ background:transparent; border:none; color:var(--text-dim); padding:7px 13px; cursor:pointer; font-family:'JetBrains Mono',monospace; font-size:12px; transition:.2s; }

&#x20; .lang-toggle button.active{ background:linear-gradient(90deg,var(--blue),var(--purple)); color:#04060f; font-weight:700; }

&#x20; .nav-cta{

&#x20;   display:flex; align-items:center; gap:8px; padding:9px 18px; border:1px solid var(--blue); border-radius:4px;

&#x20;   font-weight:700; font-size:14px; text-transform:uppercase; letter-spacing:0.05em; color:var(--blue);

&#x20;   box-shadow:inset 0 0 10px rgba(62,203,255,0.08); transition:.2s; white-space:nowrap;

&#x20; }

&#x20; .nav-cta:hover{background:var(--blue); color:#04121a; box-shadow:var(--glow-blue);}

&#x20; @media(max-width:820px){ .nav-links{display:none;} }

&#x20; section{position:relative; z-index:1;}

&#x20; .hero{ padding:120px 28px 100px; text-align:center; }

&#x20; .eyebrow{

&#x20;   display:inline-flex; align-items:center; gap:10px; font-family:'JetBrains Mono',monospace; font-size:13px;

&#x20;   color:var(--purple); border:1px solid var(--purple-dim); padding:6px 14px; border-radius:20px; margin-bottom:28px;

&#x20;   text-shadow:0 0 8px rgba(181,101,255,0.6);

&#x20; }

&#x20; .eyebrow .dot{

&#x20;   width:7px; height:7px; border-radius:50%; background:var(--purple);

&#x20;   box-shadow:0 0 8px var(--purple), 0 0 16px var(--purple); animation:pulse 1.6s infinite ease-in-out;

&#x20; }

&#x20; @keyframes pulse{0%,100%{opacity:1;}50%{opacity:.35;}}

&#x20; .hero h1{ font-size:clamp(38px, 6.5vw, 78px); font-weight:900; line-height:1.05; text-transform:uppercase; }

&#x20; .hero h1 .glow-blue{color:var(--blue); text-shadow:var(--glow-blue);}

&#x20; .hero h1 .glow-purple{color:var(--purple); text-shadow:var(--glow-purple);}

&#x20; .hero p{ max-width:600px; margin:26px auto 0; color:var(--text-dim); font-size:19px; }

&#x20; .hero-ctas{ display:flex; gap:16px; justify-content:center; margin-top:40px; flex-wrap:wrap; }

&#x20; .btn{

&#x20;   padding:15px 30px; border-radius:6px; font-weight:700; font-size:15px; text-transform:uppercase;

&#x20;   letter-spacing:0.05em; cursor:pointer; transition:.2s; display:inline-flex; align-items:center; gap:10px;

&#x20; }

&#x20; .btn-primary{ background:linear-gradient(90deg, var(--blue), var(--purple)); color:#05060f; box-shadow:0 0 25px rgba(62,203,255,0.35), 0 0 25px rgba(181,101,255,0.2); }

&#x20; .btn-primary:hover{transform:translateY(-2px); box-shadow:0 0 35px rgba(62,203,255,0.5), 0 0 35px rgba(181,101,255,0.35);}

&#x20; .btn-ghost{ border:1px solid var(--line); color:var(--text); }

&#x20; .btn-ghost:hover{border-color:var(--purple); color:var(--purple); box-shadow:var(--glow-purple);}

&#x20; .stats{ display:flex; justify-content:center; gap:60px; margin-top:70px; flex-wrap:wrap; }

&#x20; .stat b{ display:block; font-size:30px; font-weight:700; background:linear-gradient(90deg,var(--blue),var(--purple)); -webkit-background-clip:text; background-clip:text; color:transparent; }

&#x20; .stat span{ font-size:13px; color:var(--text-dim); text-transform:uppercase; letter-spacing:0.08em; }

&#x20; .sec-head{ margin-bottom:44px; padding-top:90px; }

&#x20; .about-row{ display:flex; align-items:center; gap:28px; flex-wrap:wrap; margin-top:-20px; margin-bottom:20px; }

&#x20; .about-photo{

&#x20;   width:96px; height:96px; border-radius:50%; flex-shrink:0;

&#x20;   background:linear-gradient(135deg,var(--blue),var(--purple));

&#x20;   background-size:cover; background-position:center;

&#x20;   border:2px solid var(--purple);

&#x20;   box-shadow:var(--glow-purple);

&#x20; }

&#x20; .about-text p{ color:var(--text-dim); font-size:15.5px; max-width:640px; margin:0 0 10px; }

&#x20; .about-text p:first-child{ color:var(--text); }

&#x20; .sec-tag{ font-family:'JetBrains Mono',monospace; color:var(--blue); font-size:13px; letter-spacing:0.1em; text-transform:uppercase; }

&#x20; .sec-head h2{ font-size:clamp(28px,4vw,42px); text-transform:uppercase; margin-top:10px; }

&#x20; .sec-head p{ color:var(--text-dim); margin-top:12px; max-width:520px; }

&#x20; .grid-long{ display:grid; grid-template-columns:repeat(auto-fit, minmax(300px,1fr)); gap:26px; }

&#x20; .card{ background:var(--panel); border:1px solid var(--line); border-radius:10px; overflow:hidden; transition:.25s; }

&#x20; .card:hover{ border-color:var(--blue); box-shadow:0 0 30px rgba(62,203,255,0.15); transform:translateY(-4px); }

&#x20; .thumb{

&#x20;   position:relative; aspect-ratio:16/9; cursor:pointer;

&#x20;   background: linear-gradient(160deg, rgba(62,203,255,0.18), rgba(181,101,255,0.18)), repeating-linear-gradient(45deg, #0d0d1a 0 12px, #101024 12px 24px);

&#x20;   display:flex; align-items:center; justify-content:center;

&#x20; }

&#x20; .play-btn{ width:56px; height:56px; border-radius:50%; border:2px solid var(--blue); display:flex; align-items:center; justify-content:center; box-shadow:var(--glow-blue); background:rgba(6,6,10,0.5); }

&#x20; .play-btn::after{ content:""; border-style:solid; border-width:9px 0 9px 15px; border-color:transparent transparent transparent var(--blue); margin-left:4px; }

&#x20; .thumb .duration{ position:absolute; bottom:10px; right:10px; background:rgba(0,0,0,0.6); font-family:'JetBrains Mono',monospace; font-size:12px; padding:3px 8px; border-radius:4px; color:var(--text); }

&#x20; .card-body{padding:18px 20px 22px;}

&#x20; .video-tile{

&#x20;   position:relative; border-radius:12px; overflow:hidden;

&#x20;   aspect-ratio:16/9; transition:.25s;

&#x20; }

&#x20; .video-tile:hover{ box-shadow:0 0 30px rgba(62,203,255,0.18); transform:translateY(-4px); }

&#x20; .thumb-clean{

&#x20;   position:absolute; inset:0; background-size:cover; background-position:center;

&#x20;   background-color:#0d0d1a; cursor:pointer;

&#x20;   display:flex; align-items:center; justify-content:center;

&#x20; }

&#x20; .yt-badge{

&#x20;   position:absolute; top:12px; right:12px; z-index:5;

&#x20;   width:34px; height:34px; border-radius:50%;

&#x20;   background:rgba(6,6,10,0.6); backdrop-filter:blur(4px);

&#x20;   border:1px solid var(--line);

&#x20;   display:flex; align-items:center; justify-content:center;

&#x20;   color:var(--text); font-size:15px; transition:.2s;

&#x20; }

&#x20; .yt-badge:hover{ color:var(--blue); border-color:var(--blue); box-shadow:0 0 12px rgba(62,203,255,0.4); }

&#x20; .card-tag{ font-family:'JetBrains Mono',monospace; font-size:11px; color:var(--purple); text-transform:uppercase; letter-spacing:0.08em; }

&#x20; .card-body h3{font-size:19px; margin-top:8px; font-weight:700;}

&#x20; .card-body p{color:var(--text-dim); font-size:14px; margin-top:6px;}

&#x20; .shorts-row{ display:flex; gap:20px; overflow-x:auto; padding-bottom:14px; scroll-snap-type:x mandatory; }

&#x20; .shorts-row::-webkit-scrollbar{height:6px;}

&#x20; .shorts-row::-webkit-scrollbar-thumb{background:var(--line); border-radius:10px;}

&#x20; .short-card{ flex:0 0 200px; scroll-snap-align:start; background:var(--panel); border:1px solid var(--line); border-radius:10px; overflow:hidden; transition:.25s; }

&#x20; .short-card:hover{border-color:var(--pink); box-shadow:0 0 26px rgba(255,94,196,0.18); transform:translateY(-4px);}

&#x20; .short-thumb{

&#x20;   aspect-ratio:9/16;

&#x20;   background: linear-gradient(200deg, rgba(255,94,196,0.2), rgba(181,101,255,0.2)), repeating-linear-gradient(45deg, #0d0d1a 0 10px, #101024 10px 20px);

&#x20;   display:flex; align-items:center; justify-content:center; position:relative;

&#x20; }

&#x20; .short-thumb .play-btn{width:42px; height:42px; border-color:var(--pink); box-shadow:0 0 14px rgba(255,94,196,0.55);}

&#x20; .short-thumb .play-btn::after{border-color:transparent transparent transparent var(--pink); border-width:7px 0 7px 12px;}

&#x20; .short-thumb .tag-pill{ position:absolute; top:10px; left:10px; background:rgba(0,0,0,0.55); font-family:'JetBrains Mono',monospace; font-size:10px; padding:3px 8px; border-radius:20px; color:var(--pink); }

&#x20; .short-body{padding:12px 14px;}

&#x20; .short-body h4{font-size:14px; font-weight:700;}

&#x20; .short-body span{font-size:12px; color:var(--text-dim);}

&#x20; .pricing-top{

&#x20;   display:flex; align-items:center; justify-content:space-between; flex-wrap:wrap; gap:16px;

&#x20; }

&#x20; .currency-toggle{

&#x20;   display:flex; border:1px solid var(--line); border-radius:20px; overflow:hidden;

&#x20;   font-family:'JetBrains Mono',monospace; font-size:12px; flex-shrink:0;

&#x20; }

&#x20; .currency-toggle button{

&#x20;   background:transparent; border:none; color:var(--text-dim); padding:8px 16px; cursor:pointer;

&#x20;   font-family:'JetBrains Mono',monospace; font-size:12.5px; transition:.2s;

&#x20; }

&#x20; .currency-toggle button.active{

&#x20;   background:linear-gradient(90deg,var(--blue),var(--purple)); color:#04060f; font-weight:700;

&#x20; }

&#x20; .price-grid{ display:grid; grid-template-columns:repeat(auto-fit, minmax(280px,1fr)); gap:24px; }

&#x20; .price-card{

&#x20;   background:var(--panel); border:1px solid var(--line); border-radius:12px;

&#x20;   padding:32px 28px; display:flex; flex-direction:column; position:relative; transition:.25s;

&#x20; }

&#x20; .price-card:hover{ transform:translateY(-4px); }

&#x20; .price-card.featured{

&#x20;   border-color:var(--purple);

&#x20;   box-shadow:0 0 34px rgba(181,101,255,0.2);

&#x20; }

&#x20; .price-badge{

&#x20;   position:absolute; top:-13px; right:24px;

&#x20;   background:linear-gradient(90deg,var(--blue),var(--purple));

&#x20;   color:#04060f; font-size:11px; font-weight:700; text-transform:uppercase;

&#x20;   letter-spacing:0.06em; padding:5px 12px; border-radius:20px;

&#x20; }

&#x20; .price-name{ font-family:'Orbitron',sans-serif; font-size:15px; text-transform:uppercase; color:var(--text-dim); letter-spacing:0.05em; }

&#x20; .price-value{ margin-top:14px; display:flex; align-items:baseline; gap:6px; }

&#x20; .price-value .amount{ font-family:'Orbitron',sans-serif; font-size:42px; font-weight:900;

&#x20;   background:linear-gradient(90deg,var(--blue),var(--purple)); -webkit-background-clip:text; background-clip:text; color:transparent; }

&#x20; .price-value .period{ color:var(--text-dim); font-size:14px; }

&#x20; .price-desc{ color:var(--text-dim); font-size:14px; margin-top:10px; }

&#x20; .price-features{ list-style:none; padding:0; margin:24px 0 28px; flex:1; }

&#x20; .price-features li{

&#x20;   display:flex; align-items:flex-start; gap:10px; font-size:14.5px; color:var(--text);

&#x20;   margin-bottom:12px; line-height:1.35;

&#x20; }

&#x20; .price-features li::before{

&#x20;   content:"✓"; color:var(--blue); font-weight:700; text-shadow:0 0 6px rgba(62,203,255,0.6);

&#x20; }

&#x20; .price-cta{

&#x20;   text-align:center; padding:13px; border-radius:6px; font-weight:700; font-size:14px;

&#x20;   text-transform:uppercase; letter-spacing:0.05em; border:1px solid var(--blue); color:var(--blue); transition:.2s;

&#x20; }

&#x20; .price-cta:hover{ background:var(--blue); color:#04121a; box-shadow:var(--glow-blue); }

&#x20; .price-card.featured .price-cta{

&#x20;   background:linear-gradient(90deg,var(--blue),var(--purple)); color:#05060f; border:none;

&#x20; }

&#x20; .price-note{ text-align:center; color:var(--text-dim); font-size:13px; margin-top:32px; }

&#x20; .testi-grid{ display:grid; grid-template-columns:repeat(auto-fit, minmax(280px,1fr)); gap:24px; }

&#x20; .testi-card{ background:var(--panel); border:1px solid var(--line); border-radius:10px; padding:28px; position:relative; }

&#x20; .testi-card::before{ content:"\\201C"; position:absolute; top:14px; left:20px; font-size:50px; color:var(--purple); opacity:0.35; }

&#x20; .stars{color:var(--blue); letter-spacing:3px; margin-bottom:14px; text-shadow:0 0 8px rgba(62,203,255,0.5);}

&#x20; .testi-card p.quote{color:var(--text); font-size:15.5px; margin-bottom:20px; position:relative; z-index:1;}

&#x20; .testi-who{display:flex; align-items:center; gap:12px;}

&#x20; .avatar{ width:38px; height:38px; border-radius:50%; background:linear-gradient(135deg,var(--blue),var(--purple)); display:flex; align-items:center; justify-content:center; font-weight:700; font-size:14px; color:#04060f; }

&#x20; .testi-who b{display:block; font-size:14.5px;}

&#x20; .testi-who span{font-size:12.5px; color:var(--text-dim);}

&#x20; .contact{ text-align:center; padding:100px 28px 120px; }

&#x20; .contact-panel{

&#x20;   max-width:760px; margin:0 auto;

&#x20;   background:radial-gradient(500px 260px at 50% 0%, rgba(181,101,255,0.14), transparent 70%), var(--panel);

&#x20;   border:1px solid var(--line); border-radius:16px; padding:60px 40px;

&#x20; }

&#x20; .contact h2{font-size:clamp(28px,4vw,44px); text-transform:uppercase;}

&#x20; .contact p{color:var(--text-dim); margin-top:16px; max-width:460px; margin-left:auto; margin-right:auto;}

&#x20; .contact-ctas{ display:flex; gap:16px; justify-content:center; margin-top:36px; flex-wrap:wrap; }

&#x20; .btn-whats{ background:#1fce7a; color:#04140a; box-shadow:0 0 22px rgba(31,206,122,0.35); }

&#x20; .btn-whats:hover{box-shadow:0 0 32px rgba(31,206,122,0.55); transform:translateY(-2px);}

&#x20; .btn-mail{ border:1px solid var(--blue); color:var(--blue); }

&#x20; .btn-mail:hover{background:var(--blue); color:#04121a; box-shadow:var(--glow-blue);}

&#x20; footer{ text-align:center; padding:36px 20px 90px; color:var(--text-dim); font-size:13px; border-top:1px solid var(--line); }

&#x20; footer .logo{margin-bottom:8px;}

&#x20; @media (prefers-reduced-motion: reduce){ \*{animation:none !important; transition:none !important;} }

</style>

</head>

<body>

<div class="bg-fx"></div>

<div class="orb orb1"></div>

<div class="orb orb2"></div>

<div class="orb orb3"></div>

<header>

&#x20; <div class="nav">

&#x20;   <div class="logo">SMK<span>.</span>STUDIO</div>

&#x20;   <nav class="nav-links">

&#x20;     <a href="#about" data-i18n="nav\_about">About</a>

&#x20;     <a href="#long" data-i18n="nav\_long">Long-Form</a>

&#x20;     <a href="#short" data-i18n="nav\_short">Short-Form</a>

&#x20;     <a href="#pricing" data-i18n="nav\_pricing">Pricing</a>

&#x20;     <a href="#reviews" data-i18n="nav\_reviews">Reviews</a>

&#x20;     <a href="#contact" data-i18n="nav\_contact">Contact</a>

&#x20;   </nav>

&#x20;   <div class="nav-right">

&#x20;     <div class="lang-toggle">

&#x20;       <button id="btn-en" class="active" onclick="setLang('en')">EN</button>

&#x20;       <button id="btn-pt" onclick="setLang('pt')">PT</button>

&#x20;     </div>

&#x20;     <a class="nav-cta" href="https://wa.me/351962279674" target="\_blank" rel="noopener">WhatsApp</a>

&#x20;   </div>

&#x20; </div>

</header>



<section class="hero" id="hero">

&#x20; <div class="wrap">

&#x20;   <div class="eyebrow"><span class="dot"></span> <span data-i18n="eyebrow">AVAILABLE FOR NEW PROJECTS</span></div>

&#x20;   <h1 id="hero-h1">CUTS THAT <span class="glow-blue">HOOK</span>.<br>STORIES THAT <span class="glow-purple">STAY</span>.</h1>

&#x20;   <p data-i18n="hero\_p">Video editing for YouTube, social media, and brand campaigns. From long-form to fast vertical cuts — pacing, color, and sound tuned to keep viewers until the last frame.</p>

&#x20;   <div class="hero-ctas">

&#x20;     <a class="btn btn-primary" href="#long" data-i18n="btn\_view\_work">View Work</a>

&#x20;     <a class="btn btn-ghost" href="https://wa.me/351962279674" target="\_blank" rel="noopener" data-i18n="btn\_message">Message Me</a>

&#x20;   </div>

&#x20;   <div class="stats">

&#x20;     <div class="stat"><b>150+</b><span data-i18n="stat\_videos">Videos Edited</span></div>

&#x20;     <div class="stat"><b>40+</b><span data-i18n="stat\_clients">Clients</span></div>

&#x20;     <div class="stat"><b>4.9★</b><span data-i18n="stat\_rating">Average Rating</span></div>

&#x20;   </div>

&#x20; </div>

</section>



<section id="about" class="wrap">

&#x20; <div class="sec-head">

&#x20;   <div class="sec-tag" data-i18n="tag\_about">// About</div>

&#x20; </div>

&#x20; <div class="about-row">

&#x20;   <div class="about-photo" id="about-photo" style="background-image:url('data:image/jpeg;base64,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');" role="img" aria-label="Samuel Carvalho"></div>

&#x20;   <div class="about-text">

&#x20;     <p data-i18n="about\_p1">Hi, I'm Samuel Carvalho — a video editor based in Portugal, working with brands and creators worldwide.</p>

&#x20;     <p data-i18n="about\_p2">I focus on fast, clean edits with a modern pace — from long-form storytelling to short-form content built to stop the scroll.</p>

&#x20;   </div>

&#x20; </div>

</section>



<section id="long" class="wrap">

&#x20; <div class="sec-head">

&#x20;   <div class="sec-tag" data-i18n="tag\_long">// 01 — Long-Form</div>

&#x20;   <h2 data-i18n="head\_long">Long-Form Videos</h2>

&#x20;   <p data-i18n="desc\_long">YouTube, documentaries, vlogs, and brand content.</p>

&#x20; </div>

&#x20; <div class="grid-long">

&#x20;   <div class="video-tile">

&#x20;     <div class="thumb-clean" id="thumb-podcast" style="background-image:url('https://img.youtube.com/vi/lYPhxE2wwvc/hqdefault.jpg');" onclick="playInline('thumb-podcast','lYPhxE2wwvc')">

&#x20;       <div class="play-btn"></div>

&#x20;     </div>

&#x20;     <a href="https://youtu.be/lYPhxE2wwvc" target="\_blank" rel="noopener" class="yt-badge" onclick="event.stopPropagation()" title="Watch on YouTube">↗</a>

&#x20;   </div>

&#x20;   <div class="video-tile">

&#x20;     <div class="thumb-clean" id="thumb-gameplay" style="background-image:url('https://img.youtube.com/vi/YBqgNsxLwjU/hqdefault.jpg');" onclick="playInline('thumb-gameplay','YBqgNsxLwjU')">

&#x20;       <div class="play-btn"></div>

&#x20;     </div>

&#x20;     <a href="https://youtu.be/YBqgNsxLwjU" target="\_blank" rel="noopener" class="yt-badge" onclick="event.stopPropagation()" title="Watch on YouTube">↗</a>

&#x20;   </div>

&#x20;   <div class="video-tile">

&#x20;     <div class="thumb-clean" id="thumb-video3" style="background-image:url('https://img.youtube.com/vi/VzRlmZqTTOw/hqdefault.jpg');" onclick="playInline('thumb-video3','VzRlmZqTTOw')">

&#x20;       <div class="play-btn"></div>

&#x20;     </div>

&#x20;     <a href="https://youtu.be/VzRlmZqTTOw" target="\_blank" rel="noopener" class="yt-badge" onclick="event.stopPropagation()" title="Watch on YouTube">↗</a>

&#x20;   </div>

&#x20; </div>

</section>



<section id="short" class="wrap">

&#x20; <div class="sec-head">

&#x20;   <div class="sec-tag" data-i18n="tag\_short">// 02 — Short-Form</div>

&#x20;   <h2 data-i18n="head\_short">Short-Form Videos</h2>

&#x20;   <p data-i18n="desc\_short">Reels, TikToks, and Shorts. Swipe to see more.</p>

&#x20; </div>

&#x20; <div class="shorts-row">

&#x20;   <div class="short-card">

&#x20;     <div class="short-thumb" id="thumb-short1" style="background-image:url('https://img.youtube.com/vi/DgzP0s1Tm2Q/hqdefault.jpg');" onclick="playInline('thumb-short1', 'DgzP0s1Tm2Q')">

&#x20;       <span class="tag-pill">SHORT</span>

&#x20;       <div class="play-btn"></div>

&#x20;     </div>

&#x20;     <div class="short-body">

&#x20;       <a href="https://youtu.be/DgzP0s1Tm2Q" target="\_blank" rel="noopener" class="yt-badge" onclick="event.stopPropagation()" title="Watch on YouTube" data-i18n="watch\_yt">Watch on YouTube ↗</a>

&#x20;     </div>

&#x20;   </div>

&#x20; </div>

</section>



<section id="pricing" class="wrap">

&#x20; <div class="sec-head pricing-top">

&#x20;   <div>

&#x20;     <div class="sec-tag" data-i18n="tag\_pricing">// 03 — Plans</div>

&#x20;     <h2 data-i18n="head\_pricing">Pricing</h2>

&#x20;     <p data-i18n="desc\_pricing">Pick a plan or ask for a custom quote. Switch currency anytime.</p>

&#x20;   </div>

&#x20;   <div class="currency-toggle">

&#x20;     <button id="cur-usd" onclick="setCurrency('usd')">$ USD</button>

&#x20;     <button id="cur-eur" onclick="setCurrency('eur')">€ EUR</button>

&#x20;   </div>

&#x20; </div>

&#x20; <div class="price-grid">

&#x20;   <div class="price-card">

&#x20;     <div class="price-name" data-i18n="plan1\_name">Short Form</div>

&#x20;     <div class="price-value"><span class="amount" id="price1">$35</span><span class="period" data-i18n="plan1\_period">/ video</span></div>

&#x20;     <p class="price-desc" data-i18n="plan1\_desc">Reels, shorts, TikTok — up to 60s.</p>

&#x20;     <ul class="price-features">

&#x20;       <li data-i18n="plan1\_f1">1 short-form video (up to 60s)</li>

&#x20;       <li data-i18n="plan1\_f2">Color correction \&amp; sound mix</li>

&#x20;       <li data-i18n="plan1\_f3">2 rounds of revisions</li>

&#x20;       <li data-i18n="plan1\_f4">48h turnaround</li>

&#x20;     </ul>

&#x20;     <a class="price-cta" href="https://wa.me/351962279674" target="\_blank" rel="noopener" data-i18n="plan\_cta">Get Started</a>

&#x20;   </div>

&#x20;   <div class="price-card featured">

&#x20;     <div class="price-badge" data-i18n="plan2\_badge">Most Popular</div>

&#x20;     <div class="price-name" data-i18n="plan2\_name">Long Form</div>

&#x20;     <div class="price-value"><span class="amount" id="price2">$140</span><span class="period" data-i18n="plan2\_period">/ video</span></div>

&#x20;     <p class="price-desc" data-i18n="plan2\_desc">YouTube, campaigns — up to 10 min.</p>

&#x20;     <ul class="price-features">

&#x20;       <li data-i18n="plan2\_f1">1 long-form video + 4 short clips</li>

&#x20;       <li data-i18n="plan2\_f2">Color grade, sound design \&amp; captions</li>

&#x20;       <li data-i18n="plan2\_f3">Unlimited revisions</li>

&#x20;       <li data-i18n="plan2\_f4">Priority 24–48h turnaround</li>

&#x20;     </ul>

&#x20;     <a class="price-cta" href="https://wa.me/351962279674" target="\_blank" rel="noopener" data-i18n="plan\_cta">Get Started</a>

&#x20;   </div>

&#x20;   <div class="price-card">

&#x20;     <div class="price-name" data-i18n="plan3\_name">Monthly Retainer</div>

&#x20;     <div class="price-value"><span class="amount" id="price3">$650</span><span class="period" data-i18n="plan3\_period">/ month</span></div>

&#x20;     <p class="price-desc" data-i18n="plan3\_desc">Ongoing content for brands \&amp; teams.</p>

&#x20;     <ul class="price-features">

&#x20;       <li data-i18n="plan3\_f1">2+ long-form videos + 8 short clips</li>

&#x20;       <li data-i18n="plan3\_f2">Thumbnails \&amp; motion graphics</li>

&#x20;       <li data-i18n="plan3\_f3">Dedicated editor \&amp; strategy call</li>

&#x20;       <li data-i18n="plan3\_f4">Same-day priority support</li>

&#x20;     </ul>

&#x20;     <a class="price-cta" href="https://wa.me/351962279674" target="\_blank" rel="noopener" data-i18n="plan\_cta">Get Started</a>

&#x20;   </div>

&#x20; </div>

</section>



<section id="reviews" class="wrap">

&#x20; <div class="sec-head">

&#x20;   <div class="sec-tag" data-i18n="tag\_reviews">// 04 — Reviews</div>

&#x20;   <h2 data-i18n="head\_reviews">What Clients Say</h2>

&#x20; </div>

&#x20; <div class="testi-grid">

&#x20;   <div class="testi-card">

&#x20;     <div class="stars">★★★★★</div>

&#x20;     <p class="quote" data-i18n="quote1">"Delivered ahead of schedule and the pacing was perfect for our audience."</p>

&#x20;     <div class="testi-who">

&#x20;       <div class="avatar">LS</div>

&#x20;       <div>

&#x20;         <b data-i18n="name1">Lorena Santos</b>

&#x20;         <span data-i18n="role1">Content Creator</span>

&#x20;       </div>

&#x20;     </div>

&#x20;   </div>

&#x20;   <div class="testi-card">

&#x20;     <div class="stars">★★★★★</div>

&#x20;     <p class="quote" data-i18n="quote2">"Easy to communicate with and a professional result. He's our go-to editor now."</p>

&#x20;     <div class="testi-who">

&#x20;       <div class="avatar">EB</div>

&#x20;       <div>

&#x20;         <b data-i18n="name2">Eduardo Bastos</b>

&#x20;         <span data-i18n="role2">Brand / Company</span>

&#x20;       </div>

&#x20;     </div>

&#x20;   </div>

&#x20;   <div class="testi-card">

&#x20;     <div class="stars">★★★★★</div>

&#x20;     <p class="quote" data-i18n="quote3">"The Reels he edited tripled our reach in two weeks."</p>

&#x20;     <div class="testi-who">

&#x20;       <div class="avatar">RC</div>

&#x20;       <div>

&#x20;         <b data-i18n="name3">Robson Carvalho</b>

&#x20;         <span data-i18n="role3">Social Media</span>

&#x20;       </div>

&#x20;     </div>

&#x20;   </div>

&#x20; </div>

</section>



<section id="contact" class="contact">

&#x20; <div class="contact-panel">

&#x20;   <h2 data-i18n="contact\_head">Let's Edit Your Next Video</h2>

&#x20;   <p data-i18n="contact\_desc">Send over your project or just say hi — I reply fast on WhatsApp or email.</p>

&#x20;   <div class="contact-ctas">

&#x20;     <a class="btn btn-whats" href="https://wa.me/351962279674" target="\_blank" rel="noopener">WhatsApp · +351 962 279 674</a>

&#x20;     <a class="btn btn-mail" href="mailto:saasouzaplay@gmail.com">Email · saasouzaplay@gmail.com</a>

&#x20;   </div>

&#x20; </div>

</section>



<footer>

&#x20; <div class="logo">SMK<span style="color:var(--blue);">.</span>STUDIO</div>

&#x20; <span data-i18n="footer\_text">© 2026 SMK Studio — Video Editing</span>

</footer>



<script>

&#x20; const translations = {

&#x20;   en: {

&#x20;     nav\_long:"Long-Form", nav\_short:"Short-Form", nav\_reviews:"Reviews", nav\_contact:"Contact",

&#x20;     nav\_about:"About",

&#x20;     eyebrow:"AVAILABLE FOR NEW PROJECTS",

&#x20;     hero\_p:"Video editing for YouTube, social media, and brand campaigns. From long-form to fast vertical cuts — pacing, color, and sound tuned to keep viewers until the last frame.",

&#x20;     btn\_view\_work:"View Work", btn\_message:"Message Me",

&#x20;     stat\_videos:"Videos Edited", stat\_clients:"Clients", stat\_rating:"Average Rating",

&#x20;     tag\_about:"// About",

&#x20;     about\_p1:"Hi, I'm Samuel Carvalho — a video editor based in Portugal, working with brands and creators worldwide.",

&#x20;     about\_p2:"I focus on fast, clean edits with a modern pace — from long-form storytelling to short-form content built to stop the scroll.",

&#x20;     tag\_long:"// 01 — Long-Form", head\_long:"Long-Form Videos",

&#x20;     desc\_long:"YouTube, documentaries, vlogs, and brand content.",

&#x20;     tag\_c1:"YouTube · Podcast", title\_c1:"Podcast Episode",

&#x20;     tag\_c2:"YouTube · Gameplay", title\_c2:"Gameplay Highlights",

&#x20;     desc\_c1:"Full episode edit — pacing, sound design and color for a long-form conversation.",

&#x20;     desc\_c1b:"Gameplay edit with pacing, sound design and highlight cuts.",

&#x20;     tag\_short:"// 02 — Short-Form", head\_short:"Short-Form Videos",

&#x20;     desc\_short:"Reels, TikToks, and Shorts. Swipe to see more.",

&#x20;     short1:"Quick Cut 01", short2:"Quick Cut 02", short3:"Quick Cut 03", short4:"Quick Cut 04", short5:"Quick Cut 05",

&#x20;     nav\_pricing:"Pricing",

&#x20;     tag\_pricing:"// 03 — Plans", head\_pricing:"Pricing",

&#x20;     desc\_pricing:"Pick a plan or ask for a custom quote. Switch currency anytime.",

&#x20;     plan1\_name:"Short Form", plan1\_period:"/ video",

&#x20;     plan1\_desc:"Reels, shorts, TikTok — up to 60s.",

&#x20;     plan1\_f1:"1 short-form video (up to 60s)", plan1\_f2:"Color correction \& sound mix",

&#x20;     plan1\_f3:"2 rounds of revisions", plan1\_f4:"48h turnaround",

&#x20;     plan2\_badge:"Most Popular", plan2\_name:"Long Form", plan2\_period:"/ video",

&#x20;     plan2\_desc:"YouTube, campaigns — up to 10 min.",

&#x20;     plan2\_f1:"1 long-form video (up to 10 min)", plan2\_f2:"Color grade \& motion graphics",

&#x20;     plan2\_f3:"2 rounds of revisions", plan2\_f4:"Priority 24–48h turnaround",

&#x20;     plan3\_name:"Monthly Retainer", plan3\_period:"/ month",

&#x20;     plan3\_desc:"Ongoing content for brands \& teams.",

&#x20;     plan3\_f1:"4 long-form videos + 8 short clips", plan3\_f2:"Priority turnaround",

&#x20;     plan3\_f3:"Unlimited revisions", plan3\_f4:"Dedicated editor \& strategy call",

&#x20;     plan\_cta:"Get Started",

&#x20;     price\_note:"Sample pricing — adjust to match your real rates. Custom projects quoted individually.",

&#x20;     clip\_pricing:"PRICING",

&#x20;     tag\_reviews:"// 04 — Reviews", head\_reviews:"What Clients Say",

&#x20;     quote1:'"Delivered ahead of schedule and the pacing was perfect for our audience."',

&#x20;     quote2:"Easy to communicate with and a professional result. He's our go-to editor now.",

&#x20;     quote3:'"The Reels he edited tripled our reach in two weeks."',

&#x20;     name1:"Lorena Santos", role1:"Content Creator",

&#x20;     name2:"Eduardo Bastos", role2:"Brand / Company",

&#x20;     name3:"Robson Carvalho", role3:"Social Media",

&#x20;     contact\_head:"Let's Edit Your Next Video",

&#x20;     contact\_desc:"Send over your project or just say hi — I reply fast on WhatsApp or email.",

&#x20;     footer\_text:"© 2026 SMK Studio — Video Editing",

&#x20;     clip\_intro:"INTRO", clip\_about:"ABOUT", clip\_long:"LONG", clip\_short:"SHORT", clip\_reviews:"REVIEWS", clip\_contact:"CONTACT",

&#x20;     hero\_h1:'CUTS THAT <span class="glow-blue">HOOK</span>.<br>STORIES THAT <span class="glow-purple">STAY</span>.'

&#x20;   },

&#x20;   pt: {

&#x20;     nav\_long:"Longos", nav\_short:"Curtos", nav\_reviews:"Depoimentos", nav\_contact:"Contato",

&#x20;     nav\_about:"Sobre",

&#x20;     eyebrow:"DISPONÍVEL PARA NOVOS PROJETOS",

&#x20;     hero\_p:"Edição de vídeo para YouTube, redes sociais e campanhas de marca. Do formato longo ao corte vertical rápido — ritmo, cor e som no nível certo para prender o público até o final.",

&#x20;     btn\_view\_work:"Ver Trabalhos", btn\_message:"Falar Agora",

&#x20;     stat\_videos:"Vídeos Editados", stat\_clients:"Clientes", stat\_rating:"Avaliação Média",

&#x20;     tag\_about:"// Sobre",

&#x20;     about\_p1:"Olá, sou o Samuel Carvalho — editor de vídeo brasileiro, baseado em Portugal, trabalhando com marcas e criadores no mundo todo.",

&#x20;     about\_p2:"Trabalho com edições rápidas e limpas, num ritmo moderno — do storytelling em vídeos longos ao conteúdo curto feito para prender a atenção.",

&#x20;     tag\_long:"// 01 — Formato Longo", head\_long:"Vídeos Longos",

&#x20;     desc\_long:"YouTube, documentários, vlogs e conteúdo de marca.",

&#x20;     tag\_c1:"YouTube · Podcast", title\_c1:"Episódio de Podcast",

&#x20;     tag\_c2:"YouTube · Gameplay", title\_c2:"Melhores Momentos de Gameplay",

&#x20;     desc\_c1:"Edição do episódio completo — ritmo, som e cor para uma conversa longa.",

&#x20;     desc\_c1b:"Edição de gameplay com ritmo, som e cortes de destaque.",

&#x20;     tag\_short:"// 02 — Formato Curto", head\_short:"Vídeos Curtos",

&#x20;     desc\_short:"Reels, TikToks e Shorts. Arraste para o lado para ver mais.",

&#x20;     short1:"Corte Rápido 01", short2:"Corte Rápido 02", short3:"Corte Rápido 03", short4:"Corte Rápido 04", short5:"Corte Rápido 05",

&#x20;     nav\_pricing:"Preços",

&#x20;     tag\_pricing:"// 03 — Planos", head\_pricing:"Preços",

&#x20;     desc\_pricing:"Escolha um plano ou peça um orçamento personalizado. Troque a moeda quando quiser.",

&#x20;     plan1\_name:"Formato Curto", plan1\_period:"/ vídeo",

&#x20;     plan1\_desc:"Reels, shorts, TikTok — até 60s.",

&#x20;     plan1\_f1:"1 vídeo curto (até 60s)", plan1\_f2:"Correção de cor e mix de som",

&#x20;     plan1\_f3:"2 rodadas de revisão", plan1\_f4:"Entrega em 48h",

&#x20;     plan2\_badge:"Mais Popular", plan2\_name:"Formato Longo", plan2\_period:"/ vídeo",

&#x20;     plan2\_desc:"YouTube, campanhas — até 10 min.",

&#x20;     plan2\_f1:"1 vídeo longo (até 10 min)", plan2\_f2:"Grading de cor e motion graphics",

&#x20;     plan2\_f3:"2 rodadas de revisão", plan2\_f4:"Prioridade, entrega em 24–48h",

&#x20;     plan3\_name:"Mensalidade", plan3\_period:"/ mês",

&#x20;     plan3\_desc:"Conteúdo contínuo para marcas e equipes.",

&#x20;     plan3\_f1:"4 vídeos longos + 8 cortes curtos", plan3\_f2:"Prioridade na entrega",

&#x20;     plan3\_f3:"Revisões ilimitadas", plan3\_f4:"Editor dedicado e reunião de estratégia",

&#x20;     plan\_cta:"Começar Agora",

&#x20;     clip\_pricing:"PREÇOS",

&#x20;     tag\_reviews:"// 04 — Avaliações de Clientes", head\_reviews:"O Que Dizem os Clientes",

&#x20;     quote1:'"Entregou antes do prazo e o ritmo do vídeo ficou perfeito para o nosso público."',

&#x20;     quote2:'"Comunicação fácil e resultado profissional. Já é o nosso editor fixo."',

&#x20;     quote3:'"Os Reels que ele editou triplicaram o nosso alcance em duas semanas."',

&#x20;     name1:"Lorena Santos", role1:"Criador de Conteúdo",

&#x20;     name2:"Eduardo Bastos", role2:"Marca / Empresa",

&#x20;     name3:"Robson Carvalho", role3:"Social Media",

&#x20;     contact\_head:"Vamos Editar o Seu Próximo Vídeo?",

&#x20;     contact\_desc:"Envie o seu projeto ou só dê um oi — respondo rápido no WhatsApp ou email.",

&#x20;     footer\_text:"© 2026 SMK Studio — Edição de Vídeo",

&#x20;     clip\_intro:"INTRO", clip\_about:"SOBRE", clip\_long:"LONGOS", clip\_short:"CURTOS", clip\_reviews:"DEPOIM.", clip\_contact:"CONTATO",

&#x20;     hero\_h1:'CORTES QUE <span class="glow-blue">PRENDEM</span>.<br>HISTÓRIAS QUE <span class="glow-purple">FICAM</span>.'

&#x20;   }

&#x20; };



&#x20; // Sample prices per plan — edit to match your real rates.

&#x20; const prices = {

&#x20;   plan1: { usd: 35, eur: 30 },

&#x20;   plan2: { usd: 140, eur: 120 },

&#x20;   plan3: { usd: 650, eur: 600 }

&#x20; };

&#x20; let currentCurrency = 'usd';



&#x20; function updatePrices(){

&#x20;   const symbol = currentCurrency === 'usd' ? '$' : '€';

&#x20;   document.getElementById('price1').textContent = symbol + prices.plan1\[currentCurrency];

&#x20;   document.getElementById('price2').textContent = symbol + prices.plan2\[currentCurrency];

&#x20;   document.getElementById('price3').textContent = symbol + prices.plan3\[currentCurrency];

&#x20;   document.getElementById('cur-usd').classList.toggle('active', currentCurrency === 'usd');

&#x20;   document.getElementById('cur-eur').classList.toggle('active', currentCurrency === 'eur');

&#x20; }



&#x20; function setCurrency(cur){

&#x20;   currentCurrency = cur;

&#x20;   updatePrices();

&#x20; }



&#x20; function setLang(lang){

&#x20;   const dict = translations\[lang];

&#x20;   document.querySelectorAll('\[data-i18n]').forEach(el => {

&#x20;     const key = el.getAttribute('data-i18n');

&#x20;     if(dict\[key] !== undefined) el.textContent = dict\[key];

&#x20;   });

&#x20;   document.getElementById('hero-h1').innerHTML = dict.hero\_h1;

&#x20;   document.getElementById('btn-en').classList.toggle('active', lang === 'en');

&#x20;   document.getElementById('btn-pt').classList.toggle('active', lang === 'pt');

&#x20;   document.documentElement.lang = lang;

&#x20;   // Default currency follows language: EN -> USD, PT -> EUR.

&#x20;   // The visitor can still override manually with the $/€ toggle in Pricing.

&#x20;   currentCurrency = (lang === 'pt') ? 'eur' : 'usd';

&#x20;   updatePrices();

&#x20; }



&#x20; function playInline(elementId, videoId) {

&#x20;   const container = document.getElementById(elementId);

&#x20;   container.innerHTML = `<iframe width="100%" height="100%" src="https://www.youtube.com/embed/${videoId}?autoplay=1\&rel=0" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>`;

}



&#x20; window.addEventListener('load', () => { setLang('en'); });

</script>

</body>

</html>



