[Uploading index (1).html…]()

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>KULDEEP STUDY HUB | Focus · Learn · Grow</title>
<meta name="description" content="Kuldeep Study Hub: a free student learning space with a study timer, Indian clock, stopwatch, NCERT and open-book links, topic videos, chess, yoga, music search and GK quiz.">
<meta name="theme-color" content="#e07b00">
<meta property="og:type" content="website">
<meta property="og:title" content="KULDEEP STUDY HUB">
<meta property="og:description" content="Focus · Learn · Grow — tools and resources for smarter studying.">
<meta name="robots" content="index,follow">
<meta name="claude:search" content="KULDEEP STUDY HUB is a 3D-styled study website. It has a 100-hour study timer, an AI answer search, NCERT book links, a free book library, topic YouTube videos, chess (two players or against a robot) and a music corner with YouTube and Spotify. Indo-western look with saffron, gold and peacock-teal colours, Indian patterns and glass cards.">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Playfair+Display:wght@600;700;800&family=Tiro+Devanagari+Hindi&display=swap">
<script src="https://cdnjs.cloudflare.com/ajax/libs/chess.js/0.10.3/chess.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<style>
:root{--bg:#eef0ff;--card:rgba(255,255,255,.75);--tx:#14163a;--mut:#5a5f8a;--ac:#6c4cff;--ac2:#00b7ff;--bd:rgba(108,76,255,.25);--sq1:#f0d9b5;--sq2:#b58863;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0b0d24;--card:rgba(28,32,78,.6);--tx:#eef0ff;--mut:#9aa0d6;--bd:rgba(140,120,255,.3)}}
:root[data-theme="dark"]{--bg:#0b0d24;--card:rgba(28,32,78,.6);--tx:#eef0ff;--mut:#9aa0d6;--bd:rgba(140,120,255,.3)}
*{box-sizing:border-box}html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--tx);font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;min-height:100vh;overflow-x:hidden}
.bg{position:fixed;inset:0;z-index:-1;perspective:600px;overflow:hidden}
.bg:before{content:"";position:absolute;left:-50%;right:-50%;bottom:-10%;height:70%;background:linear-gradient(var(--bd) 1px,transparent 1px),linear-gradient(90deg,var(--bd) 1px,transparent 1px);background-size:60px 60px;transform:rotateX(70deg);animation:g 4s linear infinite}
.bg:after{content:"";position:absolute;width:60vmax;height:60vmax;top:-25vmax;right:-20vmax;background:radial-gradient(circle,var(--ac),transparent 65%);opacity:.35}
@keyframes g{to{background-position:0 60px}}
header{display:flex;align-items:center;gap:14px;padding:14px 18px;flex-wrap:wrap}
.cube{width:34px;height:34px;position:relative;transform-style:preserve-3d;animation:r 8s linear infinite;margin:6px}
.cube i{position:absolute;inset:0;border:2px solid var(--ac2);background:rgba(108,76,255,.35)}
.cube i:nth-child(1){transform:translateZ(17px)}.cube i:nth-child(2){transform:rotateY(90deg) translateZ(17px)}.cube i:nth-child(3){transform:rotateY(180deg) translateZ(17px)}.cube i:nth-child(4){transform:rotateY(-90deg) translateZ(17px)}.cube i:nth-child(5){transform:rotateX(90deg) translateZ(17px)}.cube i:nth-child(6){transform:rotateX(-90deg) translateZ(17px)}
@keyframes r{to{transform:rotateX(360deg) rotateY(360deg)}}
h1{margin:0;font-size:1.5rem;letter-spacing:.12em;background:linear-gradient(90deg,var(--ac),var(--ac2));-webkit-background-clip:text;background-clip:text;color:transparent}
nav{display:flex;gap:8px;overflow-x:auto;padding:4px 18px 12px;scrollbar-width:thin}
nav button{flex:none;border:1px solid var(--bd);background:var(--card);color:var(--tx);padding:10px 16px;border-radius:12px;cursor:pointer;font-weight:600;backdrop-filter:blur(8px);transition:.2s}
nav button.on{background:linear-gradient(135deg,var(--ac),var(--ac2));color:#fff;transform:translateY(-3px);box-shadow:0 8px 20px rgba(108,76,255,.45)}
main{max-width:1000px;margin:0 auto;padding:0 18px 40px;perspective:1200px}
section{display:block;margin-bottom:6px}
section{scroll-margin-top:72px}
nav{background:var(--card);border:1px solid var(--bd);border-radius:0 0 18px 18px}
.rvj section,.rvj .quote{opacity:0;transform:translateY(60px) rotateX(12deg) scale(.96);transition:opacity .8s ease,transform .8s cubic-bezier(.2,.8,.2,1)}
.rvj .rv{opacity:1!important;transform:none!important}
@keyframes in{from{opacity:0;transform:rotateX(8deg) translateY(16px)}}
.card{background:var(--card);border:1px solid var(--bd);border-radius:20px;padding:20px;backdrop-filter:blur(12px);box-shadow:0 20px 40px rgba(0,0,0,.18);transition:transform .15s;transform-style:preserve-3d;margin-bottom:16px}
h2{margin:0 0 12px}.mut{color:var(--mut)}
input,textarea,select{width:100%;padding:12px;border-radius:12px;border:1px solid var(--bd);background:var(--card);color:var(--tx);font:inherit}
.btn{display:inline-block;border:0;background:linear-gradient(135deg,var(--ac),var(--ac2));color:#fff;padding:11px 18px;border-radius:12px;font-weight:700;cursor:pointer;text-decoration:none;margin:4px 6px 4px 0;box-shadow:0 6px 16px rgba(108,76,255,.4)}
.btn.g{background:var(--card);color:var(--tx);border:1px solid var(--bd);box-shadow:none}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:14px}
.grid a.card{color:var(--tx);text-decoration:none;margin:0}.grid b{display:block;margin-bottom:6px}
.big{font-size:clamp(2.2rem,9vw,4.5rem);font-weight:800;text-align:center;font-variant-numeric:tabular-nums;letter-spacing:.04em}
.bar{height:14px;border-radius:9px;background:var(--bd);overflow:hidden}.bar div{height:100%;width:0;background:linear-gradient(90deg,var(--ac),var(--ac2))}
#ans{white-space:pre-wrap;margin-top:12px;line-height:1.6}
#board{display:grid;grid-template-columns:repeat(8,minmax(0,1fr));grid-template-rows:repeat(8,minmax(0,1fr));width:min(92vw,480px);height:min(92vw,480px);margin:12px auto;border-radius:10px;overflow:hidden;box-shadow:0 24px 40px rgba(0,0,0,.4)}
.sq{display:flex;align-items:center;justify-content:center;min-width:0;min-height:0;overflow:hidden;line-height:1;font-size:clamp(1.6rem,8vw,2.8rem);cursor:pointer;user-select:none}
.sq.l{background:var(--sq1)}.sq.d{background:var(--sq2)}.sq.s{outline:4px solid #ffd400;outline-offset:-4px}.sq.m:after{content:"";width:28%;height:28%;border-radius:50%;background:rgba(0,0,0,.35)}
.pw{color:#fff;text-shadow:0 0 3px #000,0 0 3px #000,0 2px 2px #000}.pb{color:#111}
iframe{width:100%;border:0;border-radius:14px;margin-top:10px}
body{font-family:Inter,system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
h1,h2,h3,.big,.stat b{font-family:"Space Grotesk",Inter,system-ui,sans-serif}
header{max-width:1000px;margin:0 auto;padding:18px 18px 6px}
h1{font-size:1.35rem;letter-spacing:.14em;line-height:1.1}
.tag{font-size:.68rem;letter-spacing:.32em;text-transform:uppercase;color:var(--mut);margin-top:4px}
.badge{margin-left:auto;padding:8px 14px;border-radius:999px;border:1px solid var(--bd);background:var(--card);font-weight:600;font-size:.82rem;font-variant-numeric:tabular-nums;backdrop-filter:blur(10px)}
.hero{width:min(1000px,100% - 36px);margin:10px auto 14px;padding:34px 26px;border-radius:26px;border:1px solid var(--bd);background:linear-gradient(135deg,rgba(108,76,255,.3),rgba(0,183,255,.16)),var(--card);backdrop-filter:blur(14px);box-shadow:0 24px 50px rgba(20,22,58,.25)}
.hero h2{font-size:clamp(1.7rem,5.5vw,2.8rem);line-height:1.1;margin:0 0 10px}
.hero p{margin:0 0 18px;color:var(--mut);max-width:560px;line-height:1.55}
.stats{display:flex;gap:12px;flex-wrap:wrap;margin-top:22px}
.stat{padding:12px 18px;border-radius:14px;background:var(--card);border:1px solid var(--bd);min-width:120px}
.stat b{display:block;font-size:1.35rem}.stat span{font-size:.7rem;color:var(--mut);text-transform:uppercase;letter-spacing:.12em}
nav{position:sticky;top:env(safe-area-inset-top,0px);z-index:5;max-width:1000px;margin:0 auto;padding:10px 18px;backdrop-filter:blur(14px)}
nav button{border-radius:999px;padding:9px 16px;font-size:.9rem}
.card{box-shadow:0 10px 30px rgba(20,22,58,.18)}
input:focus,textarea:focus,select:focus{outline:2px solid var(--ac);outline-offset:1px}
.btn{transition:transform .2s}.btn:hover{transform:translateY(-2px)}
footer{text-align:center;color:var(--mut);font-size:.8rem;padding:14px 0 30px}
.quote{text-align:center;padding:30px 22px;margin-top:26px;background:linear-gradient(135deg,rgba(108,76,255,.22),rgba(0,183,255,.12)),var(--card)}
.qm{font-family:"Space Grotesk",Georgia,serif;font-size:4rem;line-height:.6;color:var(--ac)}
.quote p{font-size:clamp(1.05rem,3.4vw,1.45rem);font-style:italic;line-height:1.5;margin:8px auto 12px;max-width:680px;transition:opacity .3s}
.quote b{display:block;color:var(--ac2);letter-spacing:.06em;margin-bottom:8px}
.hero{position:relative;overflow:hidden}
.hart{position:absolute;right:26px;top:50%;transform:translateY(-50%);width:260px;animation:fl 5s ease-in-out infinite}
@keyframes fl{50%{transform:translateY(-56%)}}
@media (max-width:899px){.hart{display:none}}
/* indo-western theme */
:root{--bg:#fff4e0;--card:rgba(255,252,246,.86);--tx:#3a1020;--mut:#7a5a50;--ac:#e07b00;--ac2:#0f8b8d;--bd:rgba(200,130,30,.4);--sq1:#f6e3c0;--sq2:#a8553a}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#2a0a1a;--card:rgba(75,22,44,.66);--tx:#fff1dc;--mut:#e3bd9a;--bd:rgba(255,170,60,.38);--ac:#ff9933;--ac2:#19b5a5}}
:root[data-theme="dark"]{--bg:#2a0a1a;--card:rgba(75,22,44,.66);--tx:#fff1dc;--mut:#e3bd9a;--bd:rgba(255,170,60,.38);--ac:#ff9933;--ac2:#19b5a5}
.bg{background:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='80' height='80'%3E%3Cg fill='none' stroke='%23d4a017' stroke-opacity='.4' stroke-width='1.2'%3E%3Ccircle cx='40' cy='40' r='28'/%3E%3Ccircle cx='40' cy='12' r='28'/%3E%3Ccircle cx='40' cy='68' r='28'/%3E%3Ccircle cx='12' cy='40' r='28'/%3E%3Ccircle cx='68' cy='40' r='28'/%3E%3C/g%3E%3C/svg%3E")}
.bg:before{display:none}
h1,h2,h3,.big,.stat b{font-family:"Playfair Display",Georgia,serif}
.big,.stat b{font-variant-numeric:lining-nums tabular-nums}
h1{background:linear-gradient(90deg,var(--ac),#d4a017,var(--ac2));-webkit-background-clip:text;background-clip:text;color:transparent;letter-spacing:.12em}
h2:after{content:"❖";font-size:.65em;color:var(--ac);margin-left:10px}.hero h2:after{content:none}
.kick{font-family:"Tiro Devanagari Hindi",Georgia,serif;color:var(--ac);font-size:1.1rem;margin-bottom:8px}
.cube i{border-color:var(--ac);background:color-mix(in srgb,var(--ac) 30%,transparent)}
.card{border-top:3px solid var(--ac);box-shadow:0 10px 30px rgba(90,30,20,.2)}
.btn{box-shadow:0 6px 16px color-mix(in srgb,var(--ac) 45%,transparent)}.btn.g{box-shadow:none}
.hero{background:linear-gradient(135deg,color-mix(in srgb,var(--ac) 30%,transparent),color-mix(in srgb,var(--ac2) 16%,transparent)),var(--card);border-color:var(--bd)}
.hero:after{content:"";position:absolute;right:-70px;bottom:-70px;width:260px;height:260px;border-radius:50%;background:repeating-conic-gradient(var(--ac) 0 5deg,transparent 5deg 10deg);-webkit-mask:radial-gradient(circle,transparent 38%,#000 39%);mask:radial-gradient(circle,transparent 38%,#000 39%);opacity:.18;pointer-events:none;animation:spin 50s linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}
.quote{background:linear-gradient(135deg,color-mix(in srgb,var(--ac) 24%,transparent),color-mix(in srgb,var(--ac2) 12%,transparent)),var(--card)}
.toran{width:min(1000px,100% - 36px);height:30px;margin:6px auto 0;background:radial-gradient(circle at 50% 0,var(--ac) 0 7px,transparent 8px) 0 0/22px 30px repeat-x,radial-gradient(circle at 50% 0,#d4a017 0 5px,transparent 6px) 11px 12px/22px 30px repeat-x,radial-gradient(circle at 50% 0,#14a39a 0 4px,transparent 5px) 0 22px/22px 30px repeat-x}
[hidden]{display:none!important}
.hello{font-weight:700;font-size:1.1rem;margin-bottom:4px}
.setp{position:fixed;inset:0;z-index:50;display:flex;align-items:center;justify-content:center;background:rgba(0,0,0,.55);padding:16px}
.setp .card{width:min(440px,100%);max-height:90vh;overflow:auto;margin:0}
.sw{width:34px;height:34px;min-height:34px;border-radius:50%;border:2px solid #fff;cursor:pointer;margin:4px 6px 4px 0;padding:0}
html[data-style="doctor"] .bg{background:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='60' height='60'%3E%3Cpath d='M27 22h6v5h5v6h-5v5h-6v-5h-5v-6h5z' fill='%230e9aa7' fill-opacity='.22'/%3E%3C/svg%3E")}
html[data-style="engineer"] .bg{background:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='40' height='40'%3E%3Cpath d='M40 0H0V40' fill='none' stroke='%232563eb' stroke-opacity='.28'/%3E%3C/svg%3E")}
html[data-style="lawyer"] .bg{background:repeating-linear-gradient(45deg,rgba(201,162,39,.16) 0 2px,transparent 2px 16px)}
html[data-style="teacher"] .bg{background:repeating-linear-gradient(0deg,rgba(47,158,68,.22) 0 1px,transparent 1px 34px)}
html[data-style="artist"] .bg{background:radial-gradient(circle,rgba(224,69,123,.3) 2px,transparent 3px) 0 0/28px 28px}
html[data-style="scientist"] .bg{background:radial-gradient(circle,rgba(124,58,237,.35) 1.6px,transparent 2.2px) 0 0/30px 30px}
html[data-style="engineer"] h1,html[data-style="engineer"] h2,html[data-style="engineer"] h3,html[data-style="engineer"] .big{font-family:ui-monospace,"SF Mono",Consolas,monospace}
html[data-style="western"]{--bg:#f4f6fb;--card:rgba(255,255,255,.92);--tx:#0f172a;--mut:#64748b;--bd:rgba(100,116,139,.3);--sq1:#eeeed2;--sq2:#769656}
@media (prefers-color-scheme:dark){html[data-style="western"]:not([data-theme="light"]){--bg:#0b1020;--card:rgba(20,28,52,.8);--tx:#e8ecf8;--mut:#93a0c0;--bd:rgba(120,140,200,.3)}}
html[data-style="western"][data-theme="dark"]{--bg:#0b1020;--card:rgba(20,28,52,.8);--tx:#e8ecf8;--mut:#93a0c0;--bd:rgba(120,140,200,.3)}
html[data-style="western"] .bg{background:radial-gradient(circle at 15% 0,color-mix(in srgb,var(--ac) 14%,transparent),transparent 55%),radial-gradient(circle at 90% 100%,color-mix(in srgb,var(--ac2) 12%,transparent),transparent 50%)}
html[data-style="western"] .toran,html[data-style="western"] .hero:after{display:none}
html[data-style="western"] h2:after{content:none}
html[data-style="western"] h1,html[data-style="western"] h2,html[data-style="western"] h3,html[data-style="western"] .big,html[data-style="western"] .stat b{font-family:Inter,system-ui,-apple-system,"Segoe UI",sans-serif;letter-spacing:-.01em}
html[data-style="western"] h1{letter-spacing:.06em}
html[data-style="western"] .kick{font-family:Inter,system-ui,sans-serif;font-weight:600;letter-spacing:.04em}
/* all devices */
html{-webkit-text-size-adjust:100%}
body{min-height:100dvh}
button,.btn,nav button{touch-action:manipulation;-webkit-tap-highlight-color:transparent;min-height:44px}
input,textarea,select{font-size:16px}
img,iframe{max-width:100%}
#board{width:min(100%,480px);height:auto;aspect-ratio:1}
@media (max-width:640px){
header{padding:12px 14px 4px;gap:10px}h1{font-size:1.05rem;letter-spacing:.08em}.tag{letter-spacing:.2em}
.badge{font-size:.72rem;padding:6px 10px}
.hero{width:calc(100% - 24px);padding:22px 16px}.hero .btn{padding:10px 14px}
.stat{flex:1 1 90px;min-width:0;padding:10px 12px}.stat b{font-size:1.05rem}
nav{padding:8px 12px}main{padding:0 12px 30px}
.card{padding:16px;border-radius:16px}.grid{grid-template-columns:1fr 1fr}.btn{padding:10px 14px}
}
@media (max-width:380px){.grid{grid-template-columns:1fr}.big{font-size:2rem}}
@media (min-width:1200px){header,nav,main{max-width:1180px}.hero{width:min(1180px,100% - 36px)}}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<div class="bg"></div>
<header><div class="cube"><i></i><i></i><i></i><i></i><i></i><i></i></div><div><h1>KULDEEP STUDY HUB</h1><div class="tag">Focus · Learn · Grow</div></div><div class="badge" id="hb"></div><button class="badge" id="setb" style="margin-left:0;cursor:pointer;color:var(--tx)">⚙ Settings</button></header>
<div class="toran"></div>
<div class="hero"><svg class="hart" viewBox="0 0 260 220" aria-hidden="true"><ellipse cx="130" cy="202" rx="105" ry="11" style="fill:var(--bd)"/><rect x="50" y="152" width="150" height="28" rx="5" style="fill:var(--ac)"/><rect x="64" y="126" width="124" height="26" rx="5" style="fill:var(--ac2)"/><rect x="44" y="100" width="140" height="26" rx="5" fill="#ff7a59"/><rect x="60" y="110" width="60" height="4" rx="2" fill="#fff" opacity=".7"/><rect x="76" y="136" width="50" height="4" rx="2" fill="#fff" opacity=".7"/><path d="M72 78v22c0 10 84 10 84 0V78l-42 14z" fill="#2a2f7a"/><polygon points="114,42 192,66 114,90 36,66" fill="#1b1f4f"/><line x1="186" y1="68" x2="186" y2="98" stroke="#ffd400" stroke-width="3"/><circle cx="186" cy="102" r="5" fill="#ffd400"/><circle cx="222" cy="38" r="16" fill="#ffd400"/><rect x="215" y="54" width="14" height="8" rx="2" fill="#ffd400" opacity=".8"/><circle cx="40" cy="30" r="4" fill="#fff"/><circle cx="70" cy="14" r="3" fill="#fff" opacity=".8"/><circle cx="246" cy="96" r="3" fill="#fff" opacity=".8"/></svg><div class="hello" id="hello"></div><div class="kick">॥ विद्या ददाति विनयम् ॥</div><h2>Study smarter.<br>Stay focused. Achieve more.</h2><p>Your all-in-one place for timers, NCERT books, AI doubt solving, videos, chess and study music.</p><button class="btn" onclick="show('timer')">▶ Start studying</button><button class="btn g" onclick="show('ai')">Ask AI</button><button class="btn g" onclick="show('chess')">Games & Yoga</button><div class="stats"><div class="stat"><b id="hs">00:00:00</b><span>Studied</span></div><div class="stat"><b id="hg">100 h</b><span>Goal</span></div><div class="stat"><b id="hp">0%</b><span>Progress</span></div></div></div>
<nav id="nav" aria-label="Main navigation"></nav>
<main>

<section id="timer"><div class="card tilt"><h2>⏱ Study Timer</h2>
<p class="mut">Set your goal (1 to 100 hours). Your time is saved on this device.</p>
<div style="text-align:center;margin-bottom:8px">Goal hours: <input id="gh" type="number" min="1" max="100" value="100" style="width:90px;display:inline-block"></div>
<div class="big" id="clock">00:00:00</div>
<div class="bar"><div id="prog"></div></div><p class="mut" id="pct" style="text-align:center"></p>
<div style="text-align:center"><button class="btn" id="go">Start</button><button class="btn g" id="rst">Reset</button></div></div></section>

<section id="clk"><div class="card tilt" style="text-align:center"><h2>🕐 Indian Time (IST)</h2><div class="big" id="ist"></div><p class="mut" id="istd"></p></div>
<div class="card tilt" style="text-align:center"><h2>⏲ Stopwatch</h2><div class="big" id="swc">00:00:00.00</div><button class="btn" id="swg">Start</button><button class="btn g" id="swl">Lap</button><button class="btn g" id="swr">Reset</button><div id="laps" class="mut"></div></div></section>

<section id="ai"><div class="card tilt"><h2>🤖 AI Answer Search</h2>
<textarea id="q" rows="3" placeholder="Ask any study doubt… e.g. Explain Newton’s second law with an example"></textarea>
<button class="btn" id="ask">Get answer</button>
<a class="btn g" id="gg" target="_blank" rel="noopener" href="https://www.google.com/">Search with Google ↗</a><a class="btn g" id="gpt" target="_blank" rel="noopener" href="https://chatgpt.com/">Ask with ChatGPT ↗</a>
<div id="ans" class="mut">Type a question and press “Get answer”.</div></div></section>

<section id="books"><div class="card tilt"><h2>📘 NCERT Books</h2>
<p class="mut">Official free textbooks (PDF and read online) from NCERT.</p>
<div class="grid">
<a class="card tilt" target="_blank" rel="noopener" href="https://ncert.nic.in/textbook.php"><b>NCERT Textbooks</b><span class="mut">Choose class, subject and chapter</span></a>
<a class="card tilt" target="_blank" rel="noopener" href="https://ncert.nic.in/ebooks.php"><b>NCERT eBooks</b><span class="mut">Read online</span></a>
<a class="card tilt" target="_blank" rel="noopener" href="https://ncert.nic.in/exemplar-problems.php"><b>Exemplar Problems</b><span class="mut">Extra practice</span></a>
<a class="card tilt" target="_blank" rel="noopener" href="https://diksha.gov.in/"><b>DIKSHA</b><span class="mut">Govt learning platform</span></a>
</div></div>
<div class="card tilt"><h2>📚 Free Book Library</h2>
<div class="grid">
<a class="card tilt" target="_blank" rel="noopener" href="https://openlibrary.org/"><b>Open Library</b><span class="mut">Borrow millions of books</span></a>
<a class="card tilt" target="_blank" rel="noopener" href="https://www.gutenberg.org/"><b>Project Gutenberg</b><span class="mut">70,000+ free classics</span></a>
<a class="card tilt" target="_blank" rel="noopener" href="https://archive.org/details/texts"><b>Internet Archive</b><span class="mut">Textbooks and more</span></a>
<a class="card tilt" target="_blank" rel="noopener" href="https://en.wikibooks.org/"><b>Wikibooks</b><span class="mut">Open textbooks</span></a>
<a class="card tilt" target="_blank" rel="noopener" href="https://nptel.ac.in/"><b>NPTEL</b><span class="mut">IIT/IISc courses and notes</span></a>
<a class="card tilt" target="_blank" rel="noopener" href="https://openstax.org/"><b>OpenStax</b><span class="mut">Free college-level books</span></a>
</div></div></section>

<section id="vid"><div class="card tilt"><h2>▶ Topic Videos (YouTube)</h2>
<input id="vt" placeholder="Type a topic, e.g. Photosynthesis class 10">
<button class="btn" id="vgo" style="margin-top:10px">Find videos</button>
<p class="mut">Quick topics:</p><div id="chips"></div></div></section>

<section id="chess"><div style="text-align:center;margin-bottom:12px"><button class="btn" id="gc">♟ Chess</button><button class="btn g" id="gy">🧘 Yoga & Exercise (3D)</button></div><div id="gcw"><div class="card tilt" style="text-align:center"><h2>♟ 3D Chess</h2>
<button class="btn" id="m2">2 Players</button><button class="btn" id="mr">Play vs Robot</button>
<button class="btn g" id="undo">Undo</button>
<p id="st" class="mut"></p><canvas id="cc" style="width:100%;max-width:540px;aspect-ratio:1;border-radius:16px;touch-action:pan-y;cursor:grab;background:radial-gradient(circle at 50% 25%,color-mix(in srgb,var(--ac) 25%,var(--bg)),var(--bg))"></canvas>
<div><button class="btn g" id="cf">🔄 Flip view</button></div><p class="mut" style="font-size:.85rem">Drag to rotate the board. Tap a piece, then tap a square to move.</p><div id="board"></div></div></div>
<div id="gyw" hidden><div class="card tilt" style="text-align:center"><h2>🧘 Yoga & Exercise</h2><div id="yb"></div>
<canvas id="yc" style="width:100%;height:340px;border-radius:16px;background:linear-gradient(#4a1230,#1b0612);cursor:grab;touch-action:pan-y;margin-top:10px"></canvas>
<h3 id="yn"></h3><p id="yd" class="mut"></p><div id="yi" style="display:flex;gap:12px;flex-wrap:wrap;justify-content:center;margin:10px 0"></div><button class="btn g" id="yr">⟳ Auto-rotate</button><p class="mut">Drag left or right on the model to turn it. Do not push through pain, and ask your doctor or teacher if unsure.</p></div></div></section>

<section id="music"><div class="card tilt"><h2>🎵 Search Your Favourite Music</h2>
<p class="mut">Type a song or artist name, then choose YouTube or Spotify.</p>
<input id="ms" placeholder="Search your favourite song or artist…">
<button class="btn" id="msy" style="margin-top:10px">▶ Search on YouTube</button><button class="btn g" id="mss" style="margin-top:10px">Search on Spotify</button></div></section>

<section id="gk"><div class="card tilt"><h2>🧠 GK Quiz</h2><p class="mut" id="kf"></p>
<div style="display:flex;justify-content:space-between;flex-wrap:wrap;gap:6px"><b id="kp"></b><b id="ks"></b></div>
<h3 id="kq" style="margin:14px 0"></h3><div id="ko" class="grid"></div>
<p id="km" class="mut"></p><button class="btn" id="kn" hidden>Next ›</button><button class="btn g" id="kr">Restart</button></div></section>

<div class="card quote"><div class="qm">“</div><p id="qt"></p><b id="qa"></b><div><button class="btn g" id="qn">Next quote ›</button></div></div>
<footer>© KULDEEP STUDY HUB · Study hard, stay focused · Made in India 🇮🇳</footer></main>
<div class="setp" id="setp" hidden><div class="card"><h2>⚙ Settings</h2>
<b>Your name</b><input id="sname" placeholder="Type your name" maxlength="30" style="margin:6px 0 14px">
<b>Theme</b><div style="margin:6px 0 14px"><button class="btn" data-th="auto">Auto</button><button class="btn g" data-th="light">☀ Light</button><button class="btn g" data-th="dark">🌙 Dark</button></div>
<b>Theme style (profession)</b><select id="sst" style="margin:6px 0 14px"></select>
<b>Accent colour</b><div style="margin:8px 0 14px"><button class="btn g" data-ac="style" style="margin:4px 6px 4px 0;min-height:34px;padding:6px 12px">Match style</button><button class="sw" data-ac="saffron" style="background:#ff9933" aria-label="Saffron"></button><button class="sw" data-ac="peacock" style="background:#0f8b8d" aria-label="Peacock"></button><button class="sw" data-ac="blue" style="background:#3b5bdb" aria-label="Royal blue"></button><button class="sw" data-ac="rose" style="background:#d6336c" aria-label="Rose"></button><button class="sw" data-ac="green" style="background:#2f9e44" aria-label="Green"></button></div>
<button class="btn" id="setx">Done</button><button class="btn g" id="setr">Reset</button></div></div>
<script>
const $=s=>document.querySelector(s);
const tabs=[["timer","⏱ Timer"],["clk","🕐 Clock & Stopwatch"],["ai","🤖 AI Search"],["books","📚 NCERT & Library"],["vid","▶ Videos"],["chess","🎮 Games & Exercise"],["music","🎵 Music"],["gk","🧠 GK"]];
const nav=$("#nav");
tabs.forEach(([id,t],i)=>{const b=document.createElement("button");b.textContent=t;b.onclick=()=>show(id);b.dataset.id=id;nav.appendChild(b)});
function show(id){const e=document.getElementById(id);if(e)e.scrollIntoView({behavior:"smooth",block:"start"})}

document.addEventListener("mousemove",e=>{const c=e.target.closest&&e.target.closest(".tilt");document.querySelectorAll(".tilt").forEach(x=>{if(x!==c)x.style.transform=""});if(c&&c.tagName==="A"){const r=c.getBoundingClientRect();c.style.transform="rotateY("+((e.clientX-r.left)/r.width-.5)*14+"deg) rotateX("+(-((e.clientY-r.top)/r.height-.5))*14+"deg) translateZ(8px)"}});

/* Timer */
let GOAL=100*3600000;try{const h=+localStorage.getItem("ksh_goal");if(h>=1&&h<=100)GOAL=h*3600000}catch(e){}
let acc=0,start=null,tick=null;
try{acc=+localStorage.getItem("ksh_acc")||0}catch(e){}
const fmt=ms=>{const s=Math.floor(ms/1000);return [Math.floor(s/3600),Math.floor(s%3600/60),s%60].map(n=>String(n).padStart(2,"0")).join(":")};
function draw(){const t=acc+(start?Date.now()-start:0);$("#clock").textContent=fmt(t);const p=Math.min(100,t/GOAL*100);$("#prog").style.width=p+"%";$("#pct").textContent=p.toFixed(2)+"% of "+GOAL/3600000+" hours done";$("#hs").textContent=fmt(t);$("#hg").textContent=GOAL/3600000+" h";$("#hp").textContent=p.toFixed(1)+"%"}
function save(){try{localStorage.setItem("ksh_acc",acc)}catch(e){}}
$("#go").onclick=()=>{if(start){acc+=Date.now()-start;start=null;clearInterval(tick);$("#go").textContent="Start";save()}else{start=Date.now();tick=setInterval(draw,500);$("#go").textContent="Pause"}draw()};
$("#rst").onclick=()=>{start=null;acc=0;clearInterval(tick);$("#go").textContent="Start";save();draw()};
$("#gh").value=GOAL/3600000;
$("#gh").onchange=()=>{let h=Math.round(+$("#gh").value);if(!(h>=1))h=1;if(h>100)h=100;$("#gh").value=h;GOAL=h*3600000;try{localStorage.setItem("ksh_goal",h)}catch(e){}draw()};
draw();

/* Clock + stopwatch */
function ist(){const n=new Date();$("#ist").textContent=n.toLocaleTimeString("en-IN",{timeZone:"Asia/Kolkata",hour12:true});$("#istd").textContent=n.toLocaleDateString("en-IN",{timeZone:"Asia/Kolkata",weekday:"long",day:"numeric",month:"long",year:"numeric"})+" (IST)"}
ist();setInterval(ist,1000);
const hb=()=>{$("#hb").textContent=new Date().toLocaleTimeString("en-IN",{timeZone:"Asia/Kolkata",hour12:true})+" IST"};hb();setInterval(hb,1000);
let sw=0,ss=null,st2=null;
const swt=()=>{const t=sw+(ss?Date.now()-ss:0),c=Math.floor(t/10)%100,s=Math.floor(t/1000);return [Math.floor(s/3600),Math.floor(s%3600/60),s%60].map(n=>String(n).padStart(2,"0")).join(":")+"."+String(c).padStart(2,"0")};
const swd=()=>{$("#swc").textContent=swt()};
$("#swg").onclick=()=>{if(ss){sw+=Date.now()-ss;ss=null;clearInterval(st2);$("#swg").textContent="Start"}else{ss=Date.now();st2=setInterval(swd,50);$("#swg").textContent="Stop"}swd()};
$("#swl").onclick=()=>{if(!ss&&!sw)return;const d=document.createElement("div");d.textContent="Lap: "+swt();$("#laps").prepend(d)};
$("#swr").onclick=()=>{sw=0;ss=null;clearInterval(st2);$("#swg").textContent="Start";$("#laps").innerHTML="";swd()};
swd();

/* AI */
$("#q").addEventListener("input",()=>{const v=encodeURIComponent($("#q").value.trim());$("#gpt").href="https://chatgpt.com/?q="+v;$("#gg").href="https://www.google.com/search?q="+v});
$("#ask").onclick=async()=>{
 const q=$("#q").value.trim();if(!q)return;
 $("#gpt").href="https://chatgpt.com/?q="+encodeURIComponent(q);
 const out=$("#ans");out.textContent="Thinking…";
 let sample=null;try{sample=await claude.use("sample")}catch(e){}
 if(!sample){out.textContent="AI answers are not available here. Use the “Ask with ChatGPT” button.";return}
 try{await sample("You are a friendly school tutor for Indian students (NCERT syllabus). Answer clearly in simple steps with a short example. Question: "+q,{cache:false,onText:({text})=>{out.textContent=text}})}
 catch(e){out.textContent="Could not get an answer ("+(e&&e.code||"error")+"). Try again or use ChatGPT."}
};

/* Videos */
const go=t=>window.open("https://www.youtube.com/results?search_query="+encodeURIComponent(t+" explained"),"_blank","noopener");
$("#vgo").onclick=()=>{const t=$("#vt").value.trim();if(t)go(t)};
["Maths","Physics","Chemistry","Biology","History","Geography","Civics","English Grammar","Computer Science","Economics"].forEach(t=>{const b=document.createElement("button");b.className="btn g";b.textContent=t;b.onclick=()=>go(($("#vt").value.trim()||t)+" class 10 NCERT");$("#chips").appendChild(b)});

/* Settings */
(function(){const K="ksh_set";let s={name:"",theme:"auto",acc:"style",style:"indo"};try{Object.assign(s,JSON.parse(localStorage.getItem(K)||"{}"))}catch(e){}
const AC={saffron:null,peacock:["#0f8b8d","#e07b00"],blue:["#3b5bdb","#0ea5e9"],rose:["#d6336c","#f59f00"],green:["#2f9e44","#e8a317"]};
const ST={western:["🗽 Fully Western",["#2563eb","#0ea5e9"],"Learn. Focus. Achieve."],indo:["🇮🇳 Indo-Western (default)",null,"॥ विद्या ददाति विनयम् ॥"],doctor:["🩺 Doctor / Medical",["#0e9aa7","#2f9e44"],"🩺 Heal with knowledge"],engineer:["💻 Engineer",["#2563eb","#06b6d4"],"⚙ Build the future"],lawyer:["⚖ Lawyer / Law",["#4263eb","#c9a227"],"⚖ Justice through learning"],ias:["🏛 Civil Services (IAS/UPSC)",["#b3261e","#d4a017"],"🏛 Serve the nation"],teacher:["👩‍🏫 Teacher",["#2f9e44","#f59f00"],"📖 Learn, teach, inspire"],artist:["🎨 Artist / Designer",["#e0457b","#7c3aed"],"🎨 Create with imagination"],scientist:["🔬 Scientist",["#7c3aed","#06b6d4"],"🔬 Question everything"]};
Object.keys(ST).forEach(k=>{const o=document.createElement("option");o.value=k;o.textContent=ST[k][0];$("#sst").appendChild(o)});
function ap(){const r=document.documentElement,y=ST[s.style]||ST.indo;r.dataset.style=s.style;if(s.theme==="auto")r.removeAttribute("data-theme");else r.setAttribute("data-theme",s.theme);
 const a=s.acc==="style"?y[1]:AC[s.acc];if(a){r.style.setProperty("--ac",a[0]);r.style.setProperty("--ac2",a[1])}else{r.style.removeProperty("--ac");r.style.removeProperty("--ac2")}
 $("#hello").textContent=(s.style==="western"?"👋 Hello":"🙏 Namaste")+(s.name?", "+s.name:"")+"!";$(".kick").textContent=y[2];$("footer").textContent=s.style==="western"?"© KULDEEP STUDY HUB · Learn. Focus. Achieve.":"© KULDEEP STUDY HUB · Study hard, stay focused · Made in India 🇮🇳";$("#sst").value=s.style;
 document.querySelectorAll("[data-th]").forEach(b=>b.className="btn"+(b.dataset.th===s.theme?"":" g"));
 document.querySelectorAll("[data-ac]").forEach(b=>b.style.outline=b.dataset.ac===s.acc?"3px solid var(--tx)":"none")}
function sv(){try{localStorage.setItem(K,JSON.stringify(s))}catch(e){}ap();try{qshow()}catch(e){}}
$("#sname").value=s.name;$("#sname").oninput=()=>{s.name=$("#sname").value.trim().slice(0,30);sv()};
$("#sst").onchange=()=>{s.style=$("#sst").value;s.acc="style";sv()};
document.querySelectorAll("[data-th]").forEach(b=>b.onclick=()=>{s.theme=b.dataset.th;sv()});
document.querySelectorAll("[data-ac]").forEach(b=>b.onclick=()=>{s.acc=b.dataset.ac;sv()});
$("#setb").onclick=()=>{$("#setp").hidden=false};$("#setx").onclick=()=>{$("#setp").hidden=true};
$("#setp").addEventListener("click",e=>{if(e.target.id==="setp")$("#setp").hidden=true});
$("#setr").onclick=()=>{s={name:"",theme:"auto",acc:"style",style:"indo"};$("#sname").value="";sv()};
ap()})();

/* Music */
(function(){const q=()=>$("#ms").value.trim();
const yt=()=>{if(q())window.open("https://www.youtube.com/results?search_query="+encodeURIComponent(q()+" song"),"_blank","noopener")};
const sp=()=>{if(q())window.open("https://open.spotify.com/search/"+encodeURIComponent(q()),"_blank","noopener")};
$("#msy").onclick=yt;$("#mss").onclick=sp;$("#ms").addEventListener("keydown",e=>{if(e.key==="Enter")yt()})})();

/* Quotes */
const QS=[["Arise, awake, and stop not till the goal is reached.","Swami Vivekananda"],["Dream, dream, dream. Dreams transform into thoughts and thoughts result in action.","Dr. A. P. J. Abdul Kalam"],["Live as if you were to die tomorrow. Learn as if you were to live forever.","Mahatma Gandhi"],["Educate, agitate, organize.","Dr. B. R. Ambedkar"],["Education is the manifestation of the perfection already in man.","Swami Vivekananda"],["The highest education is that which makes our life in harmony with all existence.","Rabindranath Tagore"],["Education is the best friend. An educated person is respected everywhere.","Chanakya"],["You have to dream before your dreams can come true.","Dr. A. P. J. Abdul Kalam"]];
const QW=[["Education is the most powerful weapon which you can use to change the world.","Nelson Mandela"],["The only way to do great work is to love what you do.","Steve Jobs"],["An investment in knowledge pays the best interest.","Benjamin Franklin"],["I have no special talent. I am only passionately curious.","Albert Einstein"],["The beautiful thing about learning is that no one can take it away from you.","B. B. King"],["Success is the sum of small efforts, repeated day in and day out.","Robert Collier"]];
const QA=()=>document.documentElement.dataset.style==="western"?QW:QS;
let qi=Math.floor(Math.random()*QS.length);
function qshow(){const p=$("#qt");p.style.opacity=0;setTimeout(()=>{p.textContent="“"+QA()[qi%QA().length][0]+"”";$("#qa").textContent="— "+QA()[qi%QA().length][1];p.style.opacity=1},250)}
let qtm=setInterval(()=>{qi=(qi+1)%QA().length;qshow()},9000);
$("#qn").onclick=()=>{clearInterval(qtm);qi=(qi+1)%QA().length;qshow();qtm=setInterval(()=>{qi=(qi+1)%QA().length;qshow()},9000)};
qshow();

/* GK */
const GQ=[["What is the capital of India?","New Delhi","Mumbai","Kolkata","Chennai"],["Who is called the Father of the Nation?","Mahatma Gandhi","Jawaharlal Nehru","Sardar Patel","Subhas Chandra Bose"],["What is India’s national animal?","Tiger","Lion","Elephant","Leopard"],["What is India’s national bird?","Peacock","Parrot","Sparrow","Eagle"],["What is India’s national flower?","Lotus","Rose","Marigold","Jasmine"],["Who was the first Prime Minister of India?","Jawaharlal Nehru","Lal Bahadur Shastri","Indira Gandhi","Dr. Rajendra Prasad"],["Who was the first President of India?","Dr. Rajendra Prasad","Dr. S. Radhakrishnan","Dr. Zakir Husain","Dr. A. P. J. Abdul Kalam"],["When did the Constitution of India come into effect?","26 January 1950","15 August 1947","26 November 1949","2 October 1950"],["Who is known as the Father of the Indian Constitution?","Dr. B. R. Ambedkar","Mahatma Gandhi","Jawaharlal Nehru","Sardar Patel"],["Which is the largest Indian state by area?","Rajasthan","Madhya Pradesh","Maharashtra","Uttar Pradesh"],["Which is the smallest Indian state by area?","Goa","Sikkim","Tripura","Kerala"],["How many states does India have?","28","29","25","30"],["Who wrote the national anthem ‘Jana Gana Mana’?","Rabindranath Tagore","Bankim Chandra Chattopadhyay","Sarojini Naidu","Subramania Bharati"],["Who wrote ‘Vande Mataram’?","Bankim Chandra Chattopadhyay","Rabindranath Tagore","Premchand","Kalidasa"],["Who is known as the Missile Man of India?","Dr. A. P. J. Abdul Kalam","Vikram Sarabhai","Homi Bhabha","C. V. Raman"],["Where is the headquarters of ISRO?","Bengaluru","Hyderabad","Mumbai","Delhi"],["Which is the highest peak entirely within India?","Kangchenjunga","Mount Everest","Nanda Devi","K2"],["Which city is the Taj Mahal in?","Agra","Delhi","Jaipur","Lucknow"],["Which planet is called the Red Planet?","Mars","Venus","Jupiter","Mercury"],["Which gas do plants take in for photosynthesis?","Carbon dioxide","Oxygen","Nitrogen","Hydrogen"],["What is the hardest natural substance?","Diamond","Iron","Quartz","Gold"],["What is the SI unit of force?","Newton","Joule","Watt","Pascal"],["Which is the longest river flowing within India?","Ganga","Yamuna","Godavari","Narmada"],["Which festival is known as the festival of lights?","Diwali","Holi","Eid","Baisakhi"],["Who was the first woman Prime Minister of India?","Indira Gandhi","Sarojini Naidu","Pratibha Patil","Sushma Swaraj"],["Who was the first woman President of India?","Pratibha Patil","Indira Gandhi","Sarojini Naidu","Droupadi Murmu"],["Who won India’s first individual Olympic gold medal?","Abhinav Bindra","Neeraj Chopra","Sushil Kumar","Leander Paes"],["Who discovered the law of gravitation?","Isaac Newton","Albert Einstein","Galileo","Charles Darwin"],["Which is the largest planet in our solar system?","Jupiter","Saturn","Earth","Neptune"],["What is the chemical formula of water?","H2O","CO2","O2","NaCl"],["Which organ pumps blood in the human body?","Heart","Lungs","Liver","Kidney"],["Which is the largest ocean?","Pacific Ocean","Atlantic Ocean","Indian Ocean","Arctic Ocean"],["Who invented the telephone?","Alexander Graham Bell","Thomas Edison","Marconi","Newton"],["What is India’s national tree?","Banyan","Mango","Neem","Peepal"],["Who wrote the Ramayana?","Valmiki","Vyasa","Tulsidas","Kalidasa"],["What is the capital of Rajasthan?","Jaipur","Jodhpur","Udaipur","Ajmer"],["Which city is known as the Blue City of Rajasthan?","Jodhpur","Jaipur","Udaipur","Jaisalmer"],["Who gave the slogan ‘Jai Jawan Jai Kisan’?","Lal Bahadur Shastri","Jawaharlal Nehru","Mahatma Gandhi","Sardar Patel"],["Chandrayaan-3 landed near which part of the Moon?","South Pole region","North Pole region","Equator","Far side centre"],["Who wrote the book ‘The Discovery of India’?","Jawaharlal Nehru","Mahatma Gandhi","Dr. S. Radhakrishnan","Rabindranath Tagore"],["Which is the largest desert in India?","Thar Desert","Gobi Desert","Sahara Desert","Kalahari Desert"],["How many continents are there in the world?","7","5","6","8"]];
const GF=["India has 28 states and 8 union territories.","The Constitution of India is the longest written constitution of any country.","Chess began in India as an ancient game called Chaturanga.","India gave the world the decimal number system and the idea of zero as a number.","Yoga began in India thousands of years ago.","Indian Railways is one of the largest rail networks in the world."];
let gq=[],gi=0,gsc=0,gans=false,gtm;
const shuf=a=>a.map(x=>[x,Math.random()]).sort((x,y)=>x[1]-y[1]).map(x=>x[0]);
function gpool(){let seen=[];try{seen=JSON.parse(localStorage.getItem("ksh_gk")||"[]")}catch(e){}
 const all=GQ.map((q,i)=>i);let pick=shuf(all.filter(i=>!seen.includes(i))).slice(0,10);
 if(pick.length<10){pick=pick.concat(shuf(all.filter(i=>!pick.includes(i))).slice(0,10-pick.length));seen=pick.slice()}else seen=seen.concat(pick);
 try{localStorage.setItem("ksh_gk",JSON.stringify(seen))}catch(e){}
 return pick.map(i=>GQ[i])}
function gstart(){clearTimeout(gtm);gq=gpool();gi=0;gsc=0;$("#kf").textContent="💡 Did you know? "+GF[Math.floor(Math.random()*GF.length)];gshow()}
function gshow(){const box=$("#ko");box.innerHTML="";$("#km").textContent="";gans=false;
 if(gi>=gq.length){$("#kq").textContent="Quiz complete! 🎉";$("#km").textContent="You scored "+gsc+" out of "+gq.length+(gsc>=8?" — Excellent!":gsc>=5?" — Good, keep practising.":" — Keep learning and try again!");$("#kn").hidden=true;$("#kp").textContent="";$("#ks").textContent="Score: "+gsc;return}
 const q=gq[gi];$("#kp").textContent="Question "+(gi+1)+" of "+gq.length;$("#ks").textContent="Score: "+gsc;$("#kq").textContent=q[0];
 q.slice(1).map(t=>[t,Math.random()]).sort((a,b)=>a[1]-b[1]).forEach(([t])=>{const b=document.createElement("button");b.className="btn g";b.style.cssText="margin:0;width:100%;text-align:left";b.textContent=t;b.onclick=()=>{if(gans)return;gans=true;if(t===q[1]){gsc++;b.style.background="#16a34a";b.style.color="#fff";$("#km").textContent="✅ Correct!"}else{b.style.background="#dc2626";b.style.color="#fff";$("#km").textContent="❌ Correct answer: "+q[1];box.querySelectorAll("button").forEach(x=>{if(x.textContent===q[1]){x.style.background="#16a34a";x.style.color="#fff"}})}$("#ks").textContent="Score: "+gsc;clearTimeout(gtm);gtm=setTimeout(()=>{gi++;gshow()},1700)};box.appendChild(b)})}
$("#kn").onclick=()=>{if(!gans){$("#km").textContent="Pick an answer first.";return}gi++;gshow()};
$("#kr").onclick=gstart;gstart();
const ids=tabs.map(t=>t[0]);
addEventListener("scroll",()=>{let c=ids[0];ids.forEach(id=>{const e=document.getElementById(id);if(e&&e.getBoundingClientRect().top<170)c=id});nav.querySelectorAll("button").forEach(b=>b.classList.toggle("on",b.dataset.id===c))},{passive:true});

/* Scroll reveal */
if("IntersectionObserver" in window){document.documentElement.classList.add("rvj");const io=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){e.target.classList.add("rv");io.unobserve(e.target)}}),{threshold:.1});document.querySelectorAll("section,.quote").forEach(s=>io.observe(s))}

/* Games switch */
$("#gc").onclick=()=>{$("#gcw").hidden=false;$("#gyw").hidden=true;$("#gc").className="btn";$("#gy").className="btn g"};
$("#gy").onclick=()=>{$("#gcw").hidden=true;$("#gyw").hidden=false;$("#gy").className="btn";$("#gc").className="btn g"};

/* 3D yoga & exercise */
const ST=[1.8,0,5,0,0,5,0,0,0,0,0,0,0,0];
const PS=[
{n:"Mountain & Upward Salute",t:"Yoga",d:"Stand tall with feet together. Breathe in and raise your arms overhead, breathe out and lower them. Builds posture and calm focus.",k:[ST,[1.8,0,170,0,0,170,0,0,0,0,0,0,0,0]],p:3200},
{n:"Tree Pose",t:"Yoga",d:"Balance on one leg, place the other foot on your inner thigh, palms together overhead. Look at one fixed point. Builds balance and concentration.",k:[[1.8,0,165,0,15,165,0,15,0,0,0,65,20,120]],p:0},
{n:"Warrior II",t:"Yoga",d:"Feet wide apart, bend the front knee, arms stretched out at shoulder height. Strengthens legs and builds stamina.",k:[[1.5,0,90,0,0,90,0,0,40,0,0,40,15,45]],p:0},
{n:"Chair Pose",t:"Yoga",d:"Bend your knees as if sitting on a chair, lift your arms up. Keep your back long. Strengthens thighs and core.",k:[[1.2,25,20,150,0,20,150,0,0,70,70,0,70,70]],p:0},
{n:"Forward Fold",t:"Yoga",d:"Hinge from the hips and let your head and arms hang down. Keep a soft bend in the knees. Relaxes the back and calms the mind.",k:[[1.8,150,5,150,0,5,150,0,0,0,5,0,0,5]],p:0},
{n:"Jumping Jacks",t:"Exercise",d:"Jump your feet apart while raising arms overhead, then jump back. Do 3 sets of 20 for a quick warm-up.",k:[ST,[1.63,0,170,0,0,170,0,0,25,0,0,25,0,0]],p:650},
{n:"Squats",t:"Exercise",d:"Feet shoulder-width, push hips back and bend knees, arms forward, then stand up. Do 3 sets of 12.",k:[ST,[1.15,20,5,90,0,5,90,0,0,75,75,0,75,75]],p:1400},
{n:"High Knees",t:"Exercise",d:"Run in place lifting your knees high and swinging your arms. Do 3 rounds of 30 seconds.",k:[[1.8,0,5,-40,90,5,60,90,0,90,90,0,0,0],[1.8,0,5,60,90,5,-40,90,0,0,0,0,90,90]],p:450},
{n:"Push-ups",t:"Exercise",v:1.57,d:"1) Hands under shoulders, body in one straight line. 2) Bend elbows and lower your chest close to the floor. 3) Push back up. Keep your core tight and do not let hips sag. Do 3 sets of 10.",k:[[0.935,59,5,59,0,5,59,0,0,-59,0,0,-59,0],[0.56,72,5,2,45,5,2,45,0,-72,0,0,-72,0]],p:1300},
{n:"Pull-ups",t:"Exercise",bar:1,z:1,d:"1) Hang from a sturdy bar, hands a little wider than shoulders. 2) Pull your elbows down until your chin is above the bar. 3) Lower slowly with control. Do 3 sets of 5, or fewer if it is new for you.",k:[[2.10,0,153,0,0,153,0,0,0,0,0,0,0,0],[3.075,0,60,0,120,60,0,120,0,0,0,0,0,0]],p:1800}
];
(function(){
 let R;try{R=new THREE.WebGLRenderer({canvas:$("#yc"),antialias:true,alpha:true})}catch(e){}
 if(!R){$("#yd").textContent="3D is not supported on this device.";return}
 const cv=$("#yc"),D=Math.PI/180,S=new THREE.Scene(),cam=new THREE.PerspectiveCamera(40,1,.1,100);
 R.setPixelRatio(Math.min(devicePixelRatio||1,2));cam.position.set(0,2.6,8);cam.lookAt(0,2,0);
 S.add(new THREE.HemisphereLight(0xffffff,0x3a3f8f,.95));const dl=new THREE.DirectionalLight(0xffffff,.8);dl.position.set(3,6,5);S.add(dl);
 const M=c=>new THREE.MeshStandardMaterial({color:c,roughness:.55}),SK=0xffcf9f;
 const fl=new THREE.Mesh(new THREE.CircleGeometry(2.4,48),new THREE.MeshStandardMaterial({color:0xff9933,roughness:.9}));fl.rotation.x=-Math.PI/2;S.add(fl);
 const fig=new THREE.Group(),root=new THREE.Group(),tor=new THREE.Group();S.add(fig);fig.add(root);root.add(tor);
 const bx=(g,c,x,y,z,p)=>{const m=new THREE.Mesh(g,M(c));m.position.set(x,y,z);p.add(m);return m};
 bx(new THREE.CylinderGeometry(.3,.34,1.1,20),0xff9933,0,.55,0,tor);bx(new THREE.SphereGeometry(.27,20,20),SK,0,1.42,0,tor);bx(new THREE.SphereGeometry(.34,16,16),0xf3e5c8,0,0,0,root);
 function limb(l1,l2,r,col,arm){const a=new THREE.Group(),b=new THREE.Group();a.rotation.order="ZXY";bx(new THREE.CylinderGeometry(r,r*.85,l1,14),col,0,-l1/2,0,a);bx(new THREE.SphereGeometry(r*.9,12,12),col,0,-l1,0,a);b.position.y=-l1;a.add(b);bx(new THREE.CylinderGeometry(r*.85,r*.7,l2,14),col,0,-l2/2,0,b);if(arm)bx(new THREE.SphereGeometry(r,12,12),SK,0,-l2,0,b);else bx(new THREE.BoxGeometry(.28,.12,.5),0x111111,0,-l2,.1,b);return [a,b]}
 const A=[limb(.75,.7,.1,0xff9933,1),limb(.75,.7,.1,0xff9933,1)],L=[limb(.9,.9,.14,0xf3e5c8),limb(.9,.9,.14,0xf3e5c8)];
 A[0][0].position.set(.45,1.0,0);A[1][0].position.set(-.45,1.0,0);L[0][0].position.set(.2,0,0);L[1][0].position.set(-.2,0,0);
 A.forEach(l=>tor.add(l[0]));L.forEach(l=>root.add(l[0]));
 const bar=new THREE.Group();bar.visible=false;S.add(bar);const hb=bx(new THREE.CylinderGeometry(.05,.05,3.4,12),0xdddddd,0,4.4,0,bar);hb.rotation.z=Math.PI/2;bx(new THREE.CylinderGeometry(.05,.05,4.4,12),0xdddddd,-1.7,2.2,0,bar);bx(new THREE.CylinderGeometry(.05,.05,4.4,12),0xdddddd,1.7,2.2,0,bar);
 const cur=ST.slice();let idx=0,ti=0,tt=0,spin=true,yaw=0,drag=null,rw=0;
 function apply(){const c=cur;root.position.y=c[0];tor.rotation.x=c[1]*D;
  [[A[0],1,2,-1],[A[1],-1,5,-1],[L[0],1,8,1],[L[1],-1,11,1]].forEach(([l,s,i,k])=>{l[0].rotation.z=s*c[i]*D;l[0].rotation.x=-c[i+1]*D;const zm=k<0&&PS[idx].z;l[1].rotation.z=zm?s*c[i+2]*D:0;l[1].rotation.x=zm?0:k*c[i+2]*D})}
 function snaps(i){const P=PS[i],box=$("#yi"),sv=cur.slice(),sy=fig.rotation.y;box.innerHTML="";R.setSize(240,240,false);cam.aspect=1;cam.updateProjectionMatrix();fig.rotation.y=P.v||0;
  const lab=P.k.length>1?["Step 1","Step 2"]:["Final pose"];
  P.k.forEach((k,j)=>{for(let q=0;q<14;q++)cur[q]=k[q];apply();R.render(S,cam);const f=document.createElement("figure");f.style.margin=0;const im=new Image();im.src=cv.toDataURL("image/png");im.alt=P.n+" "+lab[j];im.style.cssText="width:150px;height:150px;border-radius:12px;background:linear-gradient(#4a1230,#1b0612)";const c=document.createElement("figcaption");c.className="mut";c.style.fontSize=".8rem";c.textContent=lab[j];f.append(im,c);box.appendChild(f)});
  for(let q=0;q<14;q++)cur[q]=sv[q];fig.rotation.y=sy;rw=0}
 function pick(i){idx=i;ti=0;tt=performance.now();const p=PS[i];yaw=p.v||0;bar.visible=!!p.bar;$("#yn").textContent=p.n+" ("+p.t+")";$("#yd").textContent=p.d;document.querySelectorAll("#yb button").forEach((b,j)=>b.className="btn"+(j===i?"":" g"));snaps(i)}
 PS.forEach((p,i)=>{const b=document.createElement("button");b.textContent=(p.t==="Yoga"?"🧘 ":"💪 ")+p.n;b.onclick=()=>pick(i);$("#yb").appendChild(b)});pick(0);
 $("#yr").onclick=()=>{spin=!spin};
 cv.addEventListener("pointerdown",e=>{drag=e.clientX;spin=false;cv.setPointerCapture(e.pointerId)});
 cv.addEventListener("pointermove",e=>{if(drag!==null){yaw+=(e.clientX-drag)*.01;drag=e.clientX}});
 cv.addEventListener("pointerup",()=>{drag=null});
 function loop(t){requestAnimationFrame(loop);if(!cv.offsetParent)return;
  const w=cv.clientWidth,h=cv.clientHeight;if(w!==rw){rw=w;R.setSize(w,h,false);cam.aspect=w/h;cam.updateProjectionMatrix()}
  const P=PS[idx],n=P.k.length;if(n>1&&t-tt>P.p){tt=t;ti=(ti+1)%n}
  const g=P.k[n>1?ti:0],e=P.t==="Exercise"?.2:.07;for(let i=0;i<14;i++)cur[i]+=(g[i]-cur[i])*e;
  apply();if(spin)yaw+=.006;fig.rotation.y=yaw;R.render(S,cam)}
 requestAnimationFrame(loop);
})();

/* Chess */
const HC=typeof Chess!=="undefined";let g=HC?new Chess():null,mode="2p",sel=null;
const G={p:"♟",n:"♞",b:"♝",r:"♜",q:"♛",k:"♚"},V={p:1,n:3,b:3,r:5,q:9,k:0};
function evalB(){let s=0;g.board().forEach(r=>r.forEach(c=>{if(c)s+=(c.color==="w"?1:-1)*V[c.type]}));return s}
function mm(d,a,b,w){if(d===0||g.game_over())return g.in_checkmate()?(w?-999:999):evalB();let best=w?-1e9:1e9;for(const m of g.moves()){g.move(m);const v=mm(d-1,a,b,!w);g.undo();if(w){best=Math.max(best,v);a=Math.max(a,v)}else{best=Math.min(best,v);b=Math.min(b,v)}if(b<=a)break}return best}
function robot(){if(g.game_over())return;const ms=g.moves();let bv=1e9,bm=[];for(const m of ms){g.move(m);const v=mm(1,-1e9,1e9,true);g.undo();if(v<bv){bv=v;bm=[m]}else if(v===bv)bm.push(m)}g.move(bm[Math.floor(Math.random()*bm.length)]);sel=null;rb()}
function status(){const t=g.turn()==="w"?"White":"Black";return g.in_checkmate()?"Checkmate! "+(t==="w"?"Black":"White")+" wins 🎉":g.in_draw()?"Draw":t+" to move"+(g.in_check()?" (check!)":"")}
function rb(){const B=$("#board");B.innerHTML="";const tg=sel?g.moves({square:sel,verbose:true}).map(m=>m.to):[];
 g.board().forEach((row,r)=>row.forEach((c,f)=>{const sq="abcdefgh"[f]+(8-r),d=document.createElement("div");d.className="sq "+((r+f)%2?"d":"l")+(sel===sq?" s":"")+(tg.includes(sq)?" m":"");
  if(c){d.textContent=G[c.type];d.classList.add(c.color==="w"?"pw":"pb")}
  d.onclick=()=>click(sq);B.appendChild(d)}));$("#st").textContent=status();if(window.C3)C3.sync()}
function click(sq){if(g.game_over())return;if(mode==="bot"&&g.turn()==="b")return;
 if(sel){const mv=g.move({from:sel,to:sq,promotion:"q"});if(mv){sel=null;rb();if(mode==="bot")setTimeout(robot,350);return}}
 const p=g.get(sq);sel=p&&p.color===g.turn()?sq:null;rb()}
$("#m2").onclick=()=>{mode="2p";g=new Chess();sel=null;rb()};
$("#mr").onclick=()=>{mode="bot";g=new Chess();sel=null;rb()};
$("#undo").onclick=()=>{g.undo();if(mode==="bot")g.undo();sel=null;rb()};
if(HC)rb();else{$("#st").textContent="Chess could not load. Please check your internet and refresh.";$("#m2").onclick=$("#mr").onclick=$("#undo").onclick=null}

/* 3D chess */
(function(){
 let R;try{R=new THREE.WebGLRenderer({canvas:$("#cc"),antialias:true,alpha:true})}catch(e){}
 if(!R||!HC){$("#cc").hidden=true;$("#cf").hidden=true;return}
 const cv=$("#cc"),S=new THREE.Scene(),cam=new THREE.PerspectiveCamera(38,1,.1,100);
 R.setPixelRatio(Math.min(devicePixelRatio||1,2));R.shadowMap.enabled=true;
 S.add(new THREE.HemisphereLight(0xffffff,0x554433,.85));
 const dl=new THREE.DirectionalLight(0xffffff,.9);dl.position.set(5,10,6);dl.castShadow=true;dl.shadow.mapSize.set(1024,1024);const sc=dl.shadow.camera;sc.left=-7;sc.right=7;sc.top=7;sc.bottom=-7;sc.near=1;sc.far=30;S.add(dl);
 const MT=(c,r,m)=>new THREE.MeshStandardMaterial({color:c,roughness:r==null?.5:r,metalness:m||0});
 const fr=new THREE.Mesh(new THREE.BoxGeometry(8.7,.4,8.7),MT(0x3b2314,.6));fr.position.y=-.26;fr.receiveShadow=true;S.add(fr);
 const P=(f,r)=>new THREE.Vector3(f-3.5,0,r-3.5),SQN=(f,r)=>"abcdefgh"[f]+(8-r),sqm=[],pos={};
 for(let f=0;f<8;f++)for(let r=0;r<8;r++){const m=new THREE.Mesh(new THREE.BoxGeometry(1,.12,1),MT((f+r)%2?0xb58863:0xf0d9b5,.7));m.position.copy(P(f,r));m.position.y=-.06;m.receiveShadow=true;const n=SQN(f,r);m.userData.sq=n;pos[n]=P(f,r);S.add(m);sqm.push(m)}
 const lathe=(pts,mat)=>{const m=new THREE.Mesh(new THREE.LatheGeometry(pts.map(p=>new THREE.Vector2(p[0],p[1])),24),mat);m.castShadow=true;return m};
 const add=(grp,geo,mat,x,y,z)=>{const m=new THREE.Mesh(geo,mat);m.position.set(x,y,z);m.castShadow=true;grp.add(m);return m};
 function mk(t,c){const gp=new THREE.Group(),mt=MT(c==="w"?0xf3ead2:0x2b2b33,.35,c==="w"?0:.25),base=[[0,0],[.34,0],[.34,.07],[.26,.13]];
  if(t==="p"){gp.add(lathe(base.concat([[.12,.3],[.2,.36],[.1,.4],[0,.4]]),mt));add(gp,new THREE.SphereGeometry(.16,16,16),mt,0,.52,0)}
  if(t==="r"){gp.add(lathe(base.concat([[.2,.2],[.2,.6],[.3,.68],[.3,.82],[0,.82]]),mt));[[.2,0],[-.2,0],[0,.2],[0,-.2]].forEach(a=>add(gp,new THREE.BoxGeometry(.14,.14,.14),mt,a[0],.88,a[1]))}
  if(t==="b"){gp.add(lathe(base.concat([[.1,.4],[.22,.5],[.12,.62],[0,.62]]),mt));const hd=add(gp,new THREE.SphereGeometry(.17,16,16),mt,0,.82,0);hd.scale.y=1.45;add(gp,new THREE.SphereGeometry(.05,10,10),mt,0,1.06,0)}
  if(t==="q"){gp.add(lathe(base.concat([[.12,.5],[.3,.72],[.2,.82],[0,.82]]),mt));add(gp,new THREE.SphereGeometry(.14,16,16),mt,0,.92,0);add(gp,new THREE.SphereGeometry(.06,10,10),mt,0,1.1,0)}
  if(t==="k"){gp.add(lathe(base.concat([[.13,.55],[.3,.78],[.2,.88],[0,.88]]),mt));add(gp,new THREE.BoxGeometry(.08,.3,.08),mt,0,1.08,0);add(gp,new THREE.BoxGeometry(.22,.08,.08),mt,0,1.1,0)}
  if(t==="n"){gp.add(lathe(base.concat([[.2,.2],[.18,.32],[0,.32]]),mt));const d=c==="w"?-1:1;add(gp,new THREE.CylinderGeometry(.12,.2,.55,12),mt,0,.58,0).rotation.x=d*.35;add(gp,new THREE.BoxGeometry(.2,.22,.42),mt,0,.9,d*.14).rotation.x=d*.2;add(gp,new THREE.ConeGeometry(.05,.14,8),mt,.07,1.06,-d*.04);add(gp,new THREE.ConeGeometry(.05,.14,8),mt,-.07,1.06,-d*.04)}
  gp.scale.setScalar(1.05);return gp}
 const pcs={},hl=new THREE.Group(),tws=[];let lastN=0;S.add(hl);
 const rm=sq=>{if(pcs[sq]){S.remove(pcs[sq]);delete pcs[sq]}};
 const mkAt=(k,sq)=>{const o=mk(k[1],k[0]);o.position.copy(pos[sq]);o.userData={sq:sq,k:k};S.add(o);pcs[sq]=o};
 const hm=(sq,col,rad,op)=>{const m=new THREE.Mesh(new THREE.CircleGeometry(rad,24),new THREE.MeshBasicMaterial({color:col,transparent:true,opacity:op}));m.rotation.x=-Math.PI/2;m.position.copy(pos[sq]);m.position.y=.02;hl.add(m)};
 function sync(){const want={};g.board().forEach((row,r)=>row.forEach((c,f)=>{if(c)want[SQN(f,r)]=c.color+c.type}));
  const hist=g.history({verbose:true}),L=hist[hist.length-1];
  if(L&&hist.length===lastN+1&&pcs[L.from]&&want[L.to]===pcs[L.from].userData.k){const o=pcs[L.from];delete pcs[L.from];rm(L.to);pcs[L.to]=o;o.userData.sq=L.to;tws.push({o:o,a:o.position.clone(),b:pos[L.to].clone(),t:performance.now()})}
  lastN=hist.length;
  Object.keys(pcs).forEach(sq=>{if(want[sq]!==pcs[sq].userData.k)rm(sq)});
  Object.keys(want).forEach(sq=>{if(!pcs[sq])mkAt(want[sq],sq)});
  while(hl.children.length)hl.remove(hl.children[0]);
  if(sel){hm(sel,0xffd400,.5,.55);g.moves({square:sel,verbose:true}).forEach(m=>hm(m.to,m.captured?0xff4040:0x22c55e,m.captured?.45:.2,.75))}
  if(g.in_check()){const t=g.turn();g.board().forEach((row,r)=>row.forEach((c,f)=>{if(c&&c.type==="k"&&c.color===t)hm(SQN(f,r),0xff0000,.5,.5)}))}}
 let th=0,ph=1,rad=12,drag=null,moved=0,rw=0;const rc=new THREE.Raycaster(),mv=new THREE.Vector2();
 function pickAt(e){const b=cv.getBoundingClientRect();mv.set(((e.clientX-b.left)/b.width)*2-1,-((e.clientY-b.top)/b.height)*2+1);rc.setFromCamera(mv,cam);let sq=null;
  const hp=rc.intersectObjects(Object.keys(pcs).map(k=>pcs[k]),true);if(hp.length){let o=hp[0].object;while(o&&!(o.userData&&o.userData.sq))o=o.parent;if(o)sq=o.userData.sq}
  if(!sq){const hs=rc.intersectObjects(sqm);if(hs.length)sq=hs[0].object.userData.sq}
  if(sq)click(sq)}
 cv.addEventListener("pointerdown",e=>{drag=[e.clientX,e.clientY];moved=0;try{cv.setPointerCapture(e.pointerId)}catch(x){}});
 cv.addEventListener("pointermove",e=>{if(!drag)return;const dx=e.clientX-drag[0],dy=e.clientY-drag[1];moved+=Math.abs(dx)+Math.abs(dy);th-=dx*.008;ph=Math.max(.35,Math.min(1.4,ph+dy*.006));drag=[e.clientX,e.clientY]});
 cv.addEventListener("pointerup",e=>{if(drag&&moved<8)pickAt(e);drag=null});
 cv.addEventListener("pointercancel",()=>{drag=null});
 $("#cf").onclick=()=>{th+=Math.PI};
 function loop(t){requestAnimationFrame(loop);if(!cv.offsetParent)return;
  const w=cv.clientWidth,h2=cv.clientHeight;if(w>0&&w!==rw){rw=w;R.setSize(w,h2,false);cam.aspect=w/h2;cam.updateProjectionMatrix()}
  cam.position.set(rad*Math.cos(ph)*Math.sin(th),rad*Math.sin(ph),rad*Math.cos(ph)*Math.cos(th));cam.lookAt(0,0,0);
  for(let i=tws.length-1;i>=0;i--){const q=tws[i],k=Math.min(1,(t-q.t)/380),e=k<.5?2*k*k:1-Math.pow(-2*k+2,2)/2;q.o.position.lerpVectors(q.a,q.b,e);q.o.position.y=Math.sin(Math.PI*k)*.6;if(k>=1){q.o.position.copy(q.b);tws.splice(i,1)}}
  R.render(S,cam)}
 window.C3={sync:sync};$("#board").hidden=true;sync();requestAnimationFrame(loop);
})();
</script>
</body>
</html>
