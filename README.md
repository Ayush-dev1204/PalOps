<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PalOps – Managed Cloud Services</title>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;600;700;900&family=Exo+2:wght@200;300;400;500;600&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<style>
:root{
  --bg:#01050f;--surf:#060d1f;--surf2:#0a1428;
  --border:rgba(56,189,248,.10);--border2:rgba(56,189,248,.28);
  --sky:#38bdf8;--sky2:#0ea5e9;--violet:#818cf8;--mint:#34d399;--gold:#fbbf24;--rose:#f472b6;
  --text:#dff0ff;--muted:#5a7a9a;--glow:rgba(56,189,248,.22);
}
*{margin:0;padding:0;box-sizing:border-box;}
html{scroll-behavior:smooth;}
body{font-family:'Exo 2',sans-serif;background:var(--bg);color:var(--text);overflow-x:hidden;cursor:none;}

/* CURSOR */
#cur,#cur2{position:fixed;border-radius:50%;pointer-events:none;z-index:9999;transform:translate(-50%,-50%);}
#cur{width:10px;height:10px;background:var(--sky);mix-blend-mode:screen;transition:width .15s,height .15s,background .15s;}
#cur2{width:32px;height:32px;border:1.5px solid rgba(56,189,248,.5);z-index:9998;transition:transform .12s ease;}

/* STARS */
#stars-wrap{position:fixed;inset:0;z-index:0;pointer-events:none;overflow:hidden;}
.star{position:absolute;border-radius:50%;background:#fff;animation:tw var(--d,3s) var(--dl,0s) ease-in-out infinite;}
@keyframes tw{0%,100%{opacity:.06;transform:scale(1);}50%{opacity:.85;transform:scale(1.4);}}

/* SCANLINES */
body::before{content:'';position:fixed;inset:0;background:repeating-linear-gradient(0deg,transparent,transparent 2px,rgba(56,189,248,.011) 2px,rgba(56,189,248,.011) 4px);pointer-events:none;z-index:1;}

/* HERO CANVAS */
#hero-canvas{position:fixed;top:0;left:0;width:100%;height:100%;z-index:0;pointer-events:none;}

/* FLOATING SVG CLOUDS */
.cloud-layer{position:fixed;inset:0;pointer-events:none;z-index:1;overflow:hidden;}
.cloud-svg{position:absolute;filter:blur(.5px);}
.cloud-svg path{fill:var(--sky);}
.c1{top:6%;left:-5%;width:420px;opacity:.065;animation:cd1 28s ease-in-out infinite alternate;}
.c2{top:14%;right:-5%;width:350px;opacity:.055;animation:cd2 33s ease-in-out infinite alternate;}
.c3{top:52%;left:8%;width:280px;opacity:.04;animation:cd1 22s 4s ease-in-out infinite alternate;}
.c4{bottom:8%;right:4%;width:370px;opacity:.05;animation:cd2 26s 6s ease-in-out infinite alternate;}
.c5{top:32%;right:22%;width:210px;opacity:.035;animation:cd1 38s 10s ease-in-out infinite alternate;}
@keyframes cd1{to{transform:translate(55px,-25px);}}
@keyframes cd2{to{transform:translate(-45px,22px);}}

/* NAV */
nav{position:fixed;top:0;left:0;right:0;z-index:500;display:flex;align-items:center;justify-content:space-between;padding:20px 64px;background:rgba(1,5,15,.78);backdrop-filter:blur(28px);border-bottom:1px solid var(--border);transition:padding .3s;}
nav.scrolled{padding:13px 64px;}
.logo{font-family:'Orbitron',sans-serif;font-size:1.4rem;font-weight:900;letter-spacing:2px;display:flex;align-items:center;gap:12px;}
.logo-mark{width:36px;height:36px;}
.logo-mark svg{width:100%;height:100%;}
.logo-text{background:linear-gradient(120deg,#fff 0%,var(--sky) 55%,var(--violet) 100%);-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;}
nav ul{display:flex;gap:34px;list-style:none;}
nav ul a{text-decoration:none;color:var(--muted);font-size:.82rem;font-weight:500;letter-spacing:1px;transition:color .2s;text-transform:uppercase;position:relative;}
nav ul a::after{content:'';position:absolute;bottom:-4px;left:0;right:0;height:1px;background:linear-gradient(90deg,var(--sky),var(--violet));transform:scaleX(0);transition:transform .25s;}
nav ul a:hover{color:var(--sky);}
nav ul a:hover::after{transform:scaleX(1);}
.nav-cta{background:linear-gradient(135deg,var(--sky),var(--sky2))!important;color:#000!important;padding:9px 22px;border-radius:8px;font-weight:700!important;box-shadow:0 4px 20px var(--glow);}
.nav-cta::after{display:none!important;}
.nav-cta:hover{transform:translateY(-2px);box-shadow:0 8px 36px rgba(56,189,248,.55)!important;color:#000!important;}

/* HERO */
.hero{position:relative;min-height:100vh;display:flex;align-items:center;padding:160px 64px 100px;z-index:2;overflow:hidden;}
.hero-content{position:relative;z-index:3;max-width:660px;}
.badge{display:inline-flex;align-items:center;gap:8px;background:rgba(56,189,248,.07);border:1px solid rgba(56,189,248,.28);border-radius:999px;padding:7px 20px;font-size:.68rem;font-weight:700;letter-spacing:2px;text-transform:uppercase;color:var(--sky);margin-bottom:34px;animation:fadeUp .8s ease both;}
.bdot{width:7px;height:7px;border-radius:50%;background:var(--mint);box-shadow:0 0 8px var(--mint);animation:blink 2s infinite;}
@keyframes blink{0%,100%{opacity:1;}50%{opacity:.15;}}
h1{font-family:'Orbitron',sans-serif;font-size:clamp(2.5rem,4.2vw,4rem);font-weight:900;line-height:1.08;letter-spacing:-1px;margin-bottom:28px;animation:fadeUp .8s .1s ease both;}
.h1g{display:block;background:linear-gradient(120deg,var(--sky) 0%,var(--violet) 50%,var(--mint) 100%);-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;background-size:200%;animation:gs 4s ease-in-out infinite alternate;}
@keyframes gs{0%{background-position:0%;}100%{background-position:100%;}}
.hero-sub{font-size:1.05rem;color:var(--muted);line-height:1.85;max-width:530px;margin-bottom:44px;font-weight:300;animation:fadeUp .8s .2s ease both;}
.hero-btns{display:flex;gap:16px;flex-wrap:wrap;animation:fadeUp .8s .3s ease both;}
.btn-p{display:inline-flex;align-items:center;gap:10px;background:linear-gradient(135deg,var(--sky),var(--sky2));color:#000;padding:15px 32px;border-radius:12px;font-weight:900;font-size:.78rem;font-family:'Orbitron',sans-serif;letter-spacing:1px;text-decoration:none;transition:transform .2s,box-shadow .2s;box-shadow:0 0 40px var(--glow);}
.btn-p:hover{transform:translateY(-3px);box-shadow:0 14px 50px rgba(56,189,248,.55);}
.btn-o{display:inline-flex;align-items:center;gap:10px;border:1px solid var(--border2);color:var(--text);padding:15px 32px;border-radius:12px;font-weight:600;font-size:.78rem;font-family:'Orbitron',sans-serif;letter-spacing:1px;text-decoration:none;transition:all .2s;backdrop-filter:blur(10px);}
.btn-o:hover{border-color:var(--sky);background:rgba(56,189,248,.07);box-shadow:0 0 30px var(--glow);}
.stats{display:flex;gap:50px;margin-top:66px;flex-wrap:wrap;animation:fadeUp .8s .4s ease both;}
.sn{font-family:'Orbitron',sans-serif;font-size:2rem;font-weight:900;letter-spacing:-1px;background:linear-gradient(135deg,var(--text),var(--sky));-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;}
.sl{font-size:.68rem;color:var(--muted);margin-top:3px;letter-spacing:1.5px;text-transform:uppercase;}

/* GLOBE (desktop) */
.globe-wrap{position:absolute;right:-60px;top:50%;transform:translateY(-50%);width:480px;height:480px;z-index:3;display:none;}
@media(min-width:1100px){.globe-wrap{display:block;}}
#globe-canvas{width:100%;height:100%;}

/* PLATFORMS */
.platforms{position:relative;z-index:2;padding:40px 64px 70px;text-align:center;}
.pl-label{font-family:'Orbitron',sans-serif;font-size:.6rem;letter-spacing:3px;text-transform:uppercase;color:var(--muted);margin-bottom:28px;}
.pl-logos{display:flex;justify-content:center;align-items:center;gap:16px;flex-wrap:wrap;}
.pl-chip{display:flex;align-items:center;gap:10px;padding:12px 22px;background:var(--surf);border:1px solid var(--border);border-radius:14px;color:var(--muted);font-weight:600;font-size:.84rem;transition:all .3s;cursor:default;}
.pl-chip:hover{border-color:var(--sky);color:var(--text);box-shadow:0 0 24px var(--glow);transform:translateY(-3px);}
.pl-chip svg{width:20px;height:20px;}

/* SLA */
.sla-section{position:relative;z-index:2;padding:90px 64px;background:linear-gradient(180deg,var(--surf) 0%,transparent 100%);border-top:1px solid var(--border);border-bottom:1px solid var(--border);}
.sla-header{text-align:center;margin-bottom:64px;}
.sla-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(238px,1fr));gap:18px;}
.sla-card{background:var(--surf2);border:1px solid var(--border);border-radius:20px;padding:28px;text-align:center;position:relative;overflow:hidden;transition:all .35s;cursor:default;}
.sla-card::before{content:'';position:absolute;inset:0;background:radial-gradient(ellipse at top,var(--cg,rgba(56,189,248,.06)),transparent 70%);pointer-events:none;}
.sla-card:hover{border-color:var(--border2);transform:translateY(-6px);box-shadow:0 24px 60px rgba(0,0,0,.5);}
.sla-icon-box{width:60px;height:60px;margin:0 auto 14px;}
.sla-val{font-family:'Orbitron',sans-serif;font-size:2.1rem;font-weight:900;letter-spacing:-1px;margin:6px 0 4px;}
.sla-name{font-size:.7rem;letter-spacing:1.5px;color:var(--muted);font-weight:600;text-transform:uppercase;}
.sla-desc{font-size:.78rem;color:var(--muted);margin-top:10px;line-height:1.7;}

/* SECTION */
section.std{padding:100px 64px;position:relative;z-index:2;}
.sec-label{font-family:'Orbitron',sans-serif;font-size:.6rem;letter-spacing:3px;text-transform:uppercase;color:var(--sky);font-weight:600;margin-bottom:14px;}
.sec-title{font-family:'Orbitron',sans-serif;font-size:clamp(1.7rem,2.6vw,2.5rem);font-weight:900;letter-spacing:-1px;line-height:1.12;margin-bottom:16px;}
.sec-desc{color:var(--muted);font-size:1rem;line-height:1.85;max-width:560px;font-weight:300;}

/* SERVICES */
#services{background:var(--surf);border-top:1px solid var(--border);border-bottom:1px solid var(--border);}
.srv-header{display:flex;align-items:flex-end;justify-content:space-between;margin-bottom:58px;gap:40px;flex-wrap:wrap;}
.srv-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(310px,1fr));gap:20px;}
.srv-card{background:var(--bg);border:1px solid var(--border);border-radius:22px;padding:34px;transition:all .35s;position:relative;overflow:hidden;}
.srv-glow{position:absolute;width:180px;height:180px;border-radius:50%;filter:blur(55px);top:-50px;right:-50px;opacity:.1;transition:opacity .35s;pointer-events:none;}
.srv-card:hover{border-color:rgba(56,189,248,.38);transform:translateY(-6px);box-shadow:0 28px 72px rgba(0,0,0,.5);}
.srv-card:hover .srv-glow{opacity:.28;}
.srv-icon-box{width:58px;height:58px;margin-bottom:20px;}
.srv-card h3{font-family:'Orbitron',sans-serif;font-size:.95rem;font-weight:700;margin-bottom:11px;letter-spacing:.5px;}
.srv-card p{font-size:.85rem;color:var(--muted);line-height:1.8;}
.srv-feats{margin-top:16px;display:flex;flex-direction:column;gap:6px;}
.feat{display:flex;align-items:center;gap:8px;font-size:.79rem;color:var(--muted);}
.fdot{width:5px;height:5px;border-radius:50%;background:var(--sky);flex-shrink:0;box-shadow:0 0 5px var(--sky);}

/* ANIMATED SVG ICONS */
@keyframes shieldPulse{0%,100%{filter:drop-shadow(0 0 4px rgba(52,211,153,.4));}50%{filter:drop-shadow(0 0 14px rgba(52,211,153,.9));}}
@keyframes boltFlash{0%,100%{filter:drop-shadow(0 0 3px rgba(251,191,36,.3));}50%{filter:drop-shadow(0 0 16px rgba(251,191,36,1));}}
@keyframes drawCheck{to{stroke-dashoffset:0;}}
@keyframes tickHand{from{transform:rotate(0deg);}to{transform:rotate(360deg);}}
@keyframes drawArrow{to{stroke-dashoffset:0;}}
@keyframes arrowPulse{0%,100%{opacity:1;}50%{opacity:.3;}}
@keyframes cloudBob{0%,100%{transform:translateY(0);}50%{transform:translateY(-5px);}}
@keyframes scanLine{0%{opacity:.2;}100%{opacity:.7;}}
@keyframes radarSpin{from{transform-origin:30px 30px;transform:rotate(0deg);}to{transform-origin:30px 30px;transform:rotate(360deg);}}
@keyframes drPulse{0%,100%{opacity:.8;}50%{opacity:.3;}}

/* SUPPORT 3D */
#support-3d{position:relative;z-index:2;padding:100px 64px;overflow:hidden;background:radial-gradient(ellipse at center,rgba(56,189,248,.04),transparent 70%);}
.support-inner{display:grid;grid-template-columns:1fr 1fr;gap:72px;align-items:center;}
#sup-canvas-wrap{height:400px;border-radius:22px;border:1px solid var(--border);overflow:hidden;position:relative;background:var(--surf2);}
#sup-canvas{width:100%;height:100%;}
.sup-canvas-lbl{position:absolute;bottom:14px;left:50%;transform:translateX(-50%);font-family:'Orbitron',sans-serif;font-size:.58rem;letter-spacing:2px;color:var(--muted);text-transform:uppercase;}
.sup-cards{display:flex;flex-direction:column;gap:14px;}
.sup-card{background:var(--surf2);border:1px solid var(--border);border-radius:16px;padding:20px 24px;display:flex;align-items:center;gap:16px;transition:all .3s;}
.sup-card:hover{border-color:var(--border2);box-shadow:0 0 28px var(--glow);transform:translateX(6px);}
.sup-card-ic{width:48px;height:48px;border-radius:13px;display:flex;align-items:center;justify-content:center;flex-shrink:0;font-size:1.3rem;}
.sup-card h4{font-family:'Orbitron',sans-serif;font-size:.78rem;font-weight:700;margin-bottom:4px;letter-spacing:.5px;}
.sup-card p{font-size:.78rem;color:var(--muted);line-height:1.55;}
.sbadge{display:inline-block;padding:3px 10px;border-radius:999px;font-size:.62rem;font-weight:700;letter-spacing:1px;margin-top:6px;}
.bg{background:rgba(52,211,153,.1);border:1px solid rgba(52,211,153,.3);color:var(--mint);}
.bs{background:rgba(56,189,248,.1);border:1px solid rgba(56,189,248,.3);color:var(--sky);}
.bd{background:rgba(251,191,36,.1);border:1px solid rgba(251,191,36,.3);color:var(--gold);}

/* WHY */
#why{display:grid;grid-template-columns:1fr 1fr;gap:80px;align-items:center;}
.ring-box{text-align:center;margin-bottom:24px;}
.ring-box svg{width:160px;height:160px;transform:rotate(-90deg);}
.rtrack{fill:none;stroke:rgba(56,189,248,.08);stroke-width:14;}
.rfill{fill:none;stroke:url(#rg2);stroke-width:14;stroke-linecap:round;stroke-dasharray:452;stroke-dashoffset:4.52;animation:fillR 2.5s .5s ease both;}
@keyframes fillR{from{stroke-dashoffset:452;}to{stroke-dashoffset:4.52;}}
.rval{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;font-family:'Orbitron',sans-serif;font-size:1.9rem;font-weight:900;color:var(--sky);}
.cards2x2{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-top:22px;}
.c2x{background:var(--surf2);border:1px solid var(--border);border-radius:15px;padding:20px;transition:all .25s;}
.c2x:hover{border-color:var(--border2);transform:scale(1.03);}
.c2x-ic{font-size:1.4rem;margin-bottom:7px;}
.c2x h4{font-family:'Orbitron',sans-serif;font-size:.76rem;font-weight:700;margin-bottom:4px;}
.c2x p{font-size:.77rem;color:var(--muted);line-height:1.6;}
.why-list{list-style:none;display:flex;flex-direction:column;gap:18px;}
.wi{display:flex;gap:15px;align-items:flex-start;}
.wi-ic{width:42px;height:42px;border-radius:12px;background:rgba(56,189,248,.07);border:1px solid rgba(56,189,248,.2);display:flex;align-items:center;justify-content:center;font-size:1rem;flex-shrink:0;transition:transform .2s,box-shadow .2s;}
.wi:hover .wi-ic{transform:scale(1.1);box-shadow:0 0 18px var(--glow);}
.wi-t h4{font-family:'Orbitron',sans-serif;font-weight:700;font-size:.78rem;margin-bottom:4px;letter-spacing:.3px;}
.wi-t p{font-size:.82rem;color:var(--muted);line-height:1.65;}

/* PROCESS */
#process{background:var(--surf);border-top:1px solid var(--border);border-bottom:1px solid var(--border);}
.proc-head{text-align:center;margin-bottom:70px;}
.proc-steps{display:grid;grid-template-columns:repeat(4,1fr);position:relative;}
.proc-steps::before{content:'';position:absolute;top:44px;left:12.5%;right:12.5%;height:1px;background:linear-gradient(90deg,var(--sky),var(--violet),var(--mint),var(--sky));z-index:0;animation:lineGlow 3s ease-in-out infinite alternate;}
@keyframes lineGlow{0%{opacity:.5;}100%{opacity:1;filter:drop-shadow(0 0 8px var(--sky));}}
.proc-step{text-align:center;padding:0 18px;position:relative;z-index:1;}
.step-c{width:88px;height:88px;border-radius:50%;background:var(--bg);border:2px solid var(--sky);display:flex;align-items:center;justify-content:center;margin:0 auto 26px;font-size:1.6rem;box-shadow:0 0 40px var(--glow);transition:transform .3s,box-shadow .3s;position:relative;}
.step-c::after{content:'';position:absolute;inset:-6px;border-radius:50%;border:1px solid rgba(56,189,248,.2);animation:stepRing 3s ease-in-out infinite;}
@keyframes stepRing{0%,100%{transform:scale(1);opacity:.5;}50%{transform:scale(1.18);opacity:0;}}
.proc-step:hover .step-c{transform:scale(1.1);box-shadow:0 0 60px rgba(56,189,248,.6);}
.proc-step h3{font-family:'Orbitron',sans-serif;font-size:.84rem;font-weight:700;margin-bottom:9px;letter-spacing:.5px;}
.proc-step p{font-size:.81rem;color:var(--muted);line-height:1.7;}

/* CONTACT */
#contact-grid{display:grid;grid-template-columns:1fr 1fr;gap:80px;align-items:start;}
.con-detail{display:flex;flex-direction:column;gap:19px;margin-top:34px;}
.cd{display:flex;gap:15px;align-items:flex-start;}
.cd-ic{width:46px;height:46px;border-radius:13px;background:rgba(56,189,248,.07);border:1px solid rgba(56,189,248,.2);display:flex;align-items:center;justify-content:center;font-size:1rem;flex-shrink:0;transition:transform .2s,box-shadow .2s;}
.cd:hover .cd-ic{transform:scale(1.1);box-shadow:0 0 18px var(--glow);}
.cd h4{font-family:'Orbitron',sans-serif;font-weight:700;font-size:.76rem;margin-bottom:3px;letter-spacing:.5px;}
.cd p,.cd a{font-size:.84rem;color:var(--muted);text-decoration:none;transition:color .2s;}
.cd a:hover{color:var(--sky);}
.form-card{background:var(--surf);border:1px solid var(--border);border-radius:24px;padding:44px;box-shadow:0 40px 100px rgba(0,0,0,.4);position:relative;overflow:hidden;}
.form-card::before{content:'';position:absolute;top:-100px;right:-100px;width:280px;height:280px;background:radial-gradient(circle,rgba(56,189,248,.05),transparent 70%);pointer-events:none;}
.form-title{font-family:'Orbitron',sans-serif;font-size:1.25rem;font-weight:900;margin-bottom:6px;letter-spacing:-.5px;}
.form-sub{font-size:.84rem;color:var(--muted);margin-bottom:30px;}
.f-row{display:grid;grid-template-columns:1fr 1fr;gap:14px;}
.fg{margin-bottom:16px;}
.fg label{display:block;font-family:'Orbitron',sans-serif;font-size:.58rem;font-weight:700;letter-spacing:1.5px;color:var(--muted);margin-bottom:7px;text-transform:uppercase;}
.fg input,.fg select,.fg textarea{width:100%;background:var(--bg);border:1px solid var(--border);border-radius:11px;padding:12px 15px;color:var(--text);font-family:'Exo 2',sans-serif;font-size:.9rem;outline:none;transition:border-color .2s,box-shadow .2s;appearance:none;}
.fg select option{background:var(--bg);}
.fg input:focus,.fg select:focus,.fg textarea:focus{border-color:var(--sky);box-shadow:0 0 0 3px rgba(56,189,248,.12);}
.fg textarea{resize:vertical;min-height:105px;}
.fg input::placeholder,.fg textarea::placeholder{color:rgba(90,122,154,.38);}
.chip-group{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:18px;}
.chip input{display:none;}
.chip label{display:inline-flex;align-items:center;gap:5px;padding:7px 13px;border:1px solid var(--border);border-radius:8px;font-size:.76rem;cursor:pointer;color:var(--muted);transition:all .2s;}
.chip input:checked+label{border-color:var(--sky);background:rgba(56,189,248,.1);color:var(--text);}
.sub-btn{width:100%;padding:16px;background:linear-gradient(135deg,var(--sky),var(--sky2));color:#000;border:none;border-radius:13px;font-family:'Orbitron',sans-serif;font-size:.82rem;font-weight:900;cursor:pointer;letter-spacing:1px;transition:transform .2s,box-shadow .2s;box-shadow:0 6px 30px var(--glow);margin-top:4px;display:flex;align-items:center;justify-content:center;gap:10px;}
.sub-btn:hover{transform:translateY(-2px);box-shadow:0 12px 48px rgba(56,189,248,.55);}
.sub-btn:disabled{opacity:.6;cursor:not-allowed;transform:none;}
.spinner{width:18px;height:18px;border:2px solid rgba(0,0,0,.3);border-top-color:#000;border-radius:50%;animation:spin .7s linear infinite;display:none;}
@keyframes spin{to{transform:rotate(360deg);}}
.success-msg{display:none;text-align:center;padding:54px 20px;}
.success-msg .ck{font-size:3.8rem;margin-bottom:18px;animation:popIn .5s ease both;}
@keyframes popIn{from{transform:scale(0) rotate(-180deg);}to{transform:scale(1) rotate(0deg);}}
.success-msg h3{font-family:'Orbitron',sans-serif;font-size:1.2rem;font-weight:900;margin-bottom:10px;}
.success-msg p{color:var(--muted);font-size:.87rem;line-height:1.8;}

/* FOOTER */
footer{background:var(--surf);border-top:1px solid var(--border);padding:60px 64px;display:grid;grid-template-columns:2.2fr 1fr 1fr 1fr;gap:50px;position:relative;z-index:2;}
.fb p{font-size:.85rem;color:var(--muted);line-height:1.85;margin-top:14px;max-width:275px;}
.fc h5{font-family:'Orbitron',sans-serif;font-size:.58rem;font-weight:700;letter-spacing:2.5px;text-transform:uppercase;color:var(--muted);margin-bottom:17px;}
.fc ul{list-style:none;display:flex;flex-direction:column;gap:11px;}
.fc ul a{text-decoration:none;font-size:.85rem;color:var(--muted);transition:color .2s;}
.fc ul a:hover{color:var(--sky);}
.footer-bottom{background:var(--surf);border-top:1px solid var(--border);padding:18px 64px;display:flex;justify-content:space-between;align-items:center;font-size:.76rem;color:var(--muted);position:relative;z-index:2;flex-wrap:wrap;gap:8px;}

/* WA FLOAT */
.wa-float{position:fixed;bottom:30px;right:30px;z-index:400;display:flex;align-items:center;gap:12px;background:rgba(6,13,31,.95);border:1px solid rgba(37,211,102,.3);border-radius:60px;padding:12px 20px;box-shadow:0 12px 50px rgba(0,0,0,.5),0 0 30px rgba(37,211,102,.08);text-decoration:none;transition:transform .2s,box-shadow .2s;backdrop-filter:blur(24px);}
.wa-float:hover{transform:translateY(-3px);box-shadow:0 20px 60px rgba(0,0,0,.6),0 0 50px rgba(37,211,102,.2);}
.wa-pulse{width:36px;height:36px;border-radius:50%;background:linear-gradient(135deg,#25d366,#128c7e);display:flex;align-items:center;justify-content:center;font-size:1.1rem;position:relative;}
.wa-pulse::before{content:'';position:absolute;inset:-5px;border-radius:50%;border:2px solid #25d366;animation:waRing 2.5s infinite;}
@keyframes waRing{0%{opacity:.8;transform:scale(1);}100%{opacity:0;transform:scale(1.8);}}
.wa-text strong{display:block;font-family:'Orbitron',sans-serif;font-weight:700;font-size:.76rem;color:var(--text);letter-spacing:.5px;}
.wa-text span{color:#25d366;font-size:.7rem;}

/* SCROLL ANIM */
@keyframes fadeUp{from{opacity:0;transform:translateY(28px);}to{opacity:1;transform:translateY(0);}}
.fu{opacity:0;transform:translateY(32px);transition:opacity .75s ease,transform .75s ease;}
.fu.vis{opacity:1;transform:translateY(0);}
.fu-d1{transition-delay:.12s;}.fu-d2{transition-delay:.24s;}.fu-d3{transition-delay:.36s;}

/* RESPONSIVE */
@media(max-width:960px){
  nav{padding:16px 24px;}nav ul{display:none;}
  .hero{padding:130px 24px 70px;}
  section.std{padding:70px 24px;}
  #why{grid-template-columns:1fr;}
  #contact-grid{grid-template-columns:1fr;}
  .proc-steps{grid-template-columns:1fr 1fr;gap:40px;}
  .proc-steps::before{display:none;}
  footer{grid-template-columns:1fr 1fr;padding:40px 24px;}
  .footer-bottom{padding:16px 24px;}
  .f-row{grid-template-columns:1fr;}
  .stats{gap:26px;}
  .platforms,.sla-section{padding:60px 24px;}
  .support-inner{grid-template-columns:1fr;}
  #support-3d{padding:70px 24px;}
}
</style>
</head>
<body>

<div id="cur"></div>
<div id="cur2"></div>
<div id="stars-wrap"></div>
<canvas id="hero-canvas"></canvas>

<!-- FLOATING CLOUDS -->
<div class="cloud-layer">
  <svg class="cloud-svg c1" viewBox="0 0 200 100"><path d="M168 72 Q182 72 182 60 Q182 48 168 48 Q166 28 146 26 Q138 8 116 14 Q106 2 88 8 Q70 0 58 12 Q38 8 30 26 Q14 28 14 44 Q4 46 4 60 Q4 72 18 72 Z"/></svg>
  <svg class="cloud-svg c2" viewBox="0 0 200 100"><path d="M162 68 Q176 68 176 57 Q176 46 162 46 Q160 28 142 26 Q134 10 114 16 Q104 4 88 10 Q72 2 60 14 Q42 10 34 26 Q18 28 18 44 Q8 47 8 58 Q8 68 22 68 Z"/></svg>
  <svg class="cloud-svg c3" viewBox="0 0 160 80"><path d="M128 58 Q140 58 140 48 Q140 38 128 38 Q126 24 112 22 Q105 8 88 13 Q80 3 66 8 Q54 2 44 12 Q30 9 24 23 Q12 25 12 37 Q5 39 5 48 Q5 58 17 58 Z"/></svg>
  <svg class="cloud-svg c4" viewBox="0 0 220 110"><path d="M184 82 Q198 82 198 70 Q198 58 184 57 Q182 36 160 34 Q150 14 126 20 Q116 4 96 10 Q78 2 64 14 Q42 10 34 30 Q16 32 16 50 Q6 53 6 68 Q6 82 22 82 Z"/></svg>
  <svg class="cloud-svg c5" viewBox="0 0 180 90"><path d="M146 64 Q158 64 158 54 Q158 44 146 44 Q144 28 126 26 Q118 10 100 15 Q91 3 75 8 Q60 1 49 12 Q33 9 26 24 Q12 26 12 40 Q4 42 4 53 Q4 64 17 64 Z"/></svg>
</div>

<!-- NAV -->
<nav id="nav">
  <div class="logo">
    <div class="logo-mark">
      <svg viewBox="0 0 40 40" fill="none"><defs><linearGradient id="lg1" x1="0%" y1="0%" x2="100%" y2="100%"><stop offset="0%" stop-color="#38bdf8"/><stop offset="100%" stop-color="#818cf8"/></linearGradient></defs><path d="M32 24Q36 24 36 20Q36 16 32 16Q31.5 10 26 9Q24 4 18 6Q14 2 10 6Q5 5 4 10Q0 11 0 15Q0 18 2 20L2 28Q2 34 8 34L32 34Q38 34 38 28Q38 24 32 24Z" fill="url(#lg1)" opacity=".9"/><path d="M18 20L22 16L26 22L30 18" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
    </div>
    <span class="logo-text">PalOps</span>
  </div>
  <ul>
    <li><a href="#services">Services</a></li>
    <li><a href="#sla">SLA</a></li>
    <li><a href="#support-3d">Support</a></li>
    <li><a href="#why">Why Us</a></li>
    <li><a href="#contact" class="nav-cta">Get a Quote</a></li>
  </ul>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-content">
    <div class="badge"><span class="bdot"></span>24×7 Managed Cloud Operations</div>
    <h1>Your Cloud.<br><span class="h1g">Our Obsession.</span></h1>
    <p class="hero-sub">PalOps deploys, secures, monitors and optimises your infrastructure on AWS, Azure, GCP and beyond — so you scale fearlessly while we keep every server breathing.</p>
    <div class="hero-btns">
      <a href="#contact" class="btn-p">START FREE CONSULTATION →</a>
      <a href="#services" class="btn-o">EXPLORE SERVICES</a>
    </div>
    <div class="stats">
      <div><div class="sn">99.9<small style="font-size:1.1rem;color:var(--sky)">%</small></div><div class="sl">Uptime SLA</div></div>
      <div><div class="sn">24<small style="font-size:1.1rem;color:var(--sky)">/7</small></div><div class="sl">Expert Support</div></div>
      <div><div class="sn">500<small style="font-size:1.1rem;color:var(--sky)">+</small></div><div class="sl">Servers Managed</div></div>
      <div><div class="sn">40<small style="font-size:1.1rem;color:var(--sky)">%</small></div><div class="sl">Cost Savings</div></div>
    </div>
  </div>
  <div class="globe-wrap"><canvas id="globe-canvas"></canvas></div>
</section>

<!-- PLATFORMS -->
<div class="platforms fu">
  <div class="pl-label">Platforms We Manage</div>
  <div class="pl-logos">
    <div class="pl-chip"><svg viewBox="0 0 24 24" fill="none"><path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5" stroke="#FF9900" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/></svg>Amazon AWS</div>
    <div class="pl-chip"><svg viewBox="0 0 24 24" fill="none"><circle cx="12" cy="12" r="9" stroke="#0078D4" stroke-width="1.8"/><path d="M8 12h8M12 8v8" stroke="#0078D4" stroke-width="1.8" stroke-linecap="round"/></svg>Microsoft Azure</div>
    <div class="pl-chip"><svg viewBox="0 0 24 24" fill="none"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2z" stroke="#4285F4" stroke-width="1.8"/><path d="M2 12h20M12 2a15.3 15.3 0 014 10 15.3 15.3 0 01-4 10 15.3 15.3 0 01-4-10 15.3 15.3 0 014-10z" stroke="#4285F4" stroke-width="1.8"/></svg>Google Cloud</div>
    <div class="pl-chip"><svg viewBox="0 0 24 24" fill="none"><rect x="2" y="2" width="9" height="9" rx="1" stroke="#0080FF" stroke-width="1.8"/><rect x="13" y="2" width="9" height="9" rx="1" stroke="#0080FF" stroke-width="1.8"/><rect x="2" y="13" width="9" height="9" rx="1" stroke="#0080FF" stroke-width="1.8"/><rect x="13" y="13" width="9" height="9" rx="1" stroke="#0080FF" stroke-width="1.8"/></svg>DigitalOcean</div>
    <div class="pl-chip"><svg viewBox="0 0 24 24" fill="none"><path d="M12 3L4 20h16L12 3z" stroke="#9645FF" stroke-width="1.8" stroke-linejoin="round"/></svg>Hybrid Cloud</div>
  </div>
</div>

<!-- SLA -->
<div class="sla-section" id="sla">
  <div class="sla-header fu">
    <div class="sec-label">Service Level Agreement</div>
    <div class="sec-title">Our Commitments to You</div>
    <p class="sec-desc" style="margin:0 auto">Every PalOps plan comes with legally-binding SLA guarantees. No hidden clauses. Just reliable cloud operations you can stake your business on.</p>
  </div>
  <div class="sla-grid">

    <div class="sla-card fu" style="--cg:rgba(56,189,248,.07)">
      <div class="sla-icon-box">
        <svg viewBox="0 0 60 60" fill="none" style="width:60px;height:60px">
          <circle cx="30" cy="30" r="24" stroke="var(--sky)" fill="rgba(56,189,248,.06)" stroke-width="2"/>
          <ellipse cx="30" cy="30" rx="12" ry="24" stroke="rgba(56,189,248,.4)" fill="none" stroke-width="1.2"/>
          <line x1="6" y1="30" x2="54" y2="30" stroke="rgba(56,189,248,.35)" stroke-width="1"/>
          <line x1="10" y1="18" x2="50" y2="18" stroke="rgba(56,189,248,.2)" stroke-width="1"/>
          <line x1="10" y1="42" x2="50" y2="42" stroke="rgba(56,189,248,.2)" stroke-width="1"/>
          <circle cx="30" cy="30" r="3" fill="var(--sky)" style="animation:blink 2s infinite"/>
        </svg>
      </div>
      <div class="sla-val" style="color:var(--sky)">99.9%</div>
      <div class="sla-name">Uptime Guarantee</div>
      <div class="sla-desc">Maximum 8.7 hours unplanned downtime per year across all managed services.</div>
    </div>

    <div class="sla-card fu fu-d1" style="--cg:rgba(251,191,36,.07)">
      <div class="sla-icon-box">
        <svg viewBox="0 0 60 60" fill="none" style="width:60px;height:60px;animation:boltFlash 2.5s infinite">
          <polygon points="34,6 18,34 28,34 26,54 42,26 32,26" fill="rgba(251,191,36,.12)" stroke="var(--gold)" stroke-width="2" stroke-linejoin="round"/>
          <circle cx="46" cy="12" r="3.5" fill="rgba(251,191,36,.4)" style="animation:blink 1.5s .3s infinite"/>
          <circle cx="14" cy="48" r="3" fill="rgba(251,191,36,.3)" style="animation:blink 1.5s .8s infinite"/>
        </svg>
      </div>
      <div class="sla-val" style="color:var(--gold)">15 min</div>
      <div class="sla-name">Critical Incident Response</div>
      <div class="sla-desc">P1 critical incidents acknowledged and actively worked within 15 minutes, 24×7×365.</div>
    </div>

    <div class="sla-card fu fu-d2" style="--cg:rgba(52,211,153,.07)">
      <div class="sla-icon-box">
        <svg viewBox="0 0 60 60" fill="none" style="width:60px;height:60px;animation:shieldPulse 3s infinite">
          <path d="M30 6L50 14L50 30Q50 46 30 56Q10 46 10 30L10 14Z" fill="rgba(52,211,153,.1)" stroke="var(--mint)" stroke-width="2"/>
          <polyline points="20,30 26,38 40,22" stroke="var(--mint)" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" stroke-dasharray="28" stroke-dashoffset="28" style="animation:drawCheck 1.5s .5s ease forwards"/>
          <circle cx="30" cy="6" r="3" fill="rgba(52,211,153,.5)" style="animation:blink 2s infinite"/>
        </svg>
      </div>
      <div class="sla-val" style="color:var(--mint)">2 hr</div>
      <div class="sla-name">High Priority Resolution</div>
      <div class="sla-desc">P2 high-priority issues resolved or clear workaround provided within 2 hours.</div>
    </div>

    <div class="sla-card fu fu-d3" style="--cg:rgba(129,140,248,.07)">
      <div class="sla-icon-box">
        <svg viewBox="0 0 60 60" fill="none" style="width:60px;height:60px">
          <circle cx="30" cy="30" r="22" stroke="var(--violet)" fill="rgba(129,140,248,.06)" stroke-width="2"/>
          <circle cx="30" cy="30" r="2.5" fill="var(--violet)"/>
          <line x1="30" y1="30" x2="30" y2="12" stroke="var(--violet)" stroke-width="2.5" stroke-linecap="round" style="transform-origin:30px 30px;animation:tickHand 4s linear infinite"/>
          <line x1="30" y1="30" x2="42" y2="30" stroke="rgba(129,140,248,.6)" stroke-width="2" stroke-linecap="round" style="transform-origin:30px 30px;animation:tickHand 60s linear infinite"/>
          <circle cx="30" cy="8" r="2" fill="rgba(129,140,248,.4)"/>
          <circle cx="30" cy="52" r="2" fill="rgba(129,140,248,.4)"/>
          <circle cx="8" cy="30" r="2" fill="rgba(129,140,248,.4)"/>
          <circle cx="52" cy="30" r="2" fill="rgba(129,140,248,.4)"/>
        </svg>
      </div>
      <div class="sla-val" style="color:var(--violet)">4 hr</div>
      <div class="sla-name">Standard Issue Response</div>
      <div class="sla-desc">P3 standard requests responded to and queued within 4 business hours.</div>
    </div>

    <div class="sla-card fu" style="--cg:rgba(56,189,248,.07)">
      <div class="sla-icon-box">
        <svg viewBox="0 0 60 60" fill="none" style="width:60px;height:60px">
          <ellipse cx="30" cy="18" rx="20" ry="8" stroke="var(--violet)" fill="rgba(129,140,248,.08)" stroke-width="2"/>
          <path d="M10 18L10 32Q10 40 30 40Q50 40 50 32L50 18" stroke="var(--violet)" stroke-width="2" fill="none"/>
          <path d="M10 32L10 46Q10 54 30 54Q50 54 50 46L50 32" stroke="var(--violet)" stroke-width="2" fill="none"/>
          <path d="M36 44L42 50L36 56M42 50L22 50" stroke="var(--violet)" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" stroke-dasharray="28" stroke-dashoffset="28" style="animation:drawArrow 1.5s .3s ease forwards,arrowPulse 3s 2s infinite"/>
        </svg>
      </div>
      <div class="sla-val" style="color:var(--sky)">Daily</div>
      <div class="sla-name">Automated Backups</div>
      <div class="sla-desc">Full daily backups with 30-day retention and cross-region replication by default.</div>
    </div>

    <div class="sla-card fu fu-d1" style="--cg:rgba(251,191,36,.07)">
      <div class="sla-icon-box">
        <svg viewBox="0 0 60 60" fill="none" style="width:60px;height:60px">
          <rect x="6" y="14" width="48" height="34" rx="4" stroke="var(--gold)" fill="rgba(251,191,36,.06)" stroke-width="2"/>
          <line x1="6" y1="24" x2="54" y2="24" stroke="var(--gold)" stroke-width="1.2" opacity=".4"/>
          <path d="M16 36Q24 26 32 32Q40 38 48 28" stroke="var(--gold)" stroke-width="2.2" fill="none" stroke-linecap="round"/>
          <circle cx="48" cy="28" r="3.5" fill="var(--gold)" style="animation:blink 2s infinite"/>
          <rect x="12" y="18" width="14" height="4" rx="2" fill="rgba(251,191,36,.2)" stroke="rgba(251,191,36,.4)" stroke-width="1"/>
        </svg>
      </div>
      <div class="sla-val" style="color:var(--gold)">Monthly</div>
      <div class="sla-name">Performance Reporting</div>
      <div class="sla-desc">Detailed monthly reports covering uptime, security posture, costs and recommendations.</div>
    </div>

    <div class="sla-card fu fu-d2" style="--cg:rgba(52,211,153,.07)">
      <div class="sla-icon-box">
        <svg viewBox="0 0 60 60" fill="none" style="width:60px;height:60px">
          <ellipse cx="30" cy="30" rx="22" ry="14" stroke="var(--mint)" fill="rgba(52,211,153,.05)" stroke-width="2" style="animation:shieldPulse 3s infinite"/>
          <circle cx="30" cy="30" r="8" stroke="var(--mint)" fill="rgba(52,211,153,.08)" stroke-width="2"/>
          <circle cx="30" cy="30" r="3" fill="var(--mint)" style="animation:blink 1.5s infinite"/>
          <line x1="8" y1="30" x2="18" y2="30" stroke="rgba(52,211,153,.4)" stroke-width="1.5" stroke-dasharray="3 2"/>
          <line x1="42" y1="30" x2="52" y2="30" stroke="rgba(52,211,153,.4)" stroke-width="1.5" stroke-dasharray="3 2"/>
          <circle cx="10" cy="22" r="2.5" fill="rgba(52,211,153,.3)" style="animation:blink 2s .4s infinite"/>
          <circle cx="50" cy="38" r="2.5" fill="rgba(52,211,153,.3)" style="animation:blink 2s .9s infinite"/>
        </svg>
      </div>
      <div class="sla-val" style="color:var(--mint)">24×7</div>
      <div class="sla-name">Security Monitoring</div>
      <div class="sla-desc">Continuous threat detection, vulnerability scanning and security event monitoring.</div>
    </div>

    <div class="sla-card fu fu-d3" style="--cg:rgba(129,140,248,.07)">
      <div class="sla-icon-box">
        <svg viewBox="0 0 60 60" fill="none" style="width:60px;height:60px">
          <circle cx="30" cy="30" r="22" stroke="var(--violet)" fill="rgba(129,140,248,.06)" stroke-width="2" style="animation:boltFlash 4s infinite"/>
          <path d="M30 16L30 18M30 42L30 44" stroke="var(--violet)" stroke-width="2.5" stroke-linecap="round"/>
          <path d="M24 22Q24 18 30 18Q36 18 36 24Q36 30 30 30Q36 30 36 36Q36 42 30 42Q24 42 24 36" stroke="var(--violet)" stroke-width="2" fill="none" stroke-linecap="round"/>
          <path d="M18 18L13 13M42 18L47 13" stroke="rgba(129,140,248,.3)" stroke-width="1.5" stroke-linecap="round" style="animation:blink 3s infinite"/>
        </svg>
      </div>
      <div class="sla-val" style="color:var(--violet)">≤5%</div>
      <div class="sla-name">Budget Variance</div>
      <div class="sla-desc">Cloud spend kept within 5% of agreed budget through proactive cost governance.</div>
    </div>

  </div>
</div>

<!-- SERVICES -->
<section id="services" class="std">
  <div class="srv-header fu">
    <div>
      <div class="sec-label">What We Offer</div>
      <div class="sec-title">Full-Spectrum Cloud<br>Management</div>
    </div>
    <p class="sec-desc">Every layer of your cloud environment covered by expert engineers with proactive management and 24×7 vigilance.</p>
  </div>
  <div class="srv-grid">

    <div class="srv-card fu">
      <div class="srv-glow" style="background:var(--sky)"></div>
      <div class="srv-icon-box">
        <svg viewBox="0 0 60 48" fill="none" style="width:60px;height:48px;animation:cloudBob 4s ease-in-out infinite">
          <path d="M46 28Q56 28 56 20Q56 12 46 12Q45 4 35 3Q28-2 18 4Q11 0 7 8Q0 9 0 18Q0 22 3 26L3 34Q3 38 7 38L46 38Q56 38 56 32Q56 28 46 28Z" fill="rgba(56,189,248,.1)" stroke="var(--sky)" stroke-width="1.5"/>
          <path d="M18 24L24 18L28 22L34 14L40 20" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" fill="none" opacity=".8"/>
        </svg>
      </div>
      <h3>Cloud Deployment</h3>
      <p>Seamless infrastructure provisioning and application deployment across AWS, Azure, GCP and hybrid environments.</p>
      <div class="srv-feats">
        <div class="feat"><span class="fdot"></span>Infrastructure as Code — Terraform, CloudFormation</div>
        <div class="feat"><span class="fdot"></span>CI/CD pipeline setup and management</div>
        <div class="feat"><span class="fdot"></span>Containerisation — Docker & Kubernetes</div>
        <div class="feat"><span class="fdot"></span>Zero-downtime blue/green deployments</div>
      </div>
    </div>

    <div class="srv-card fu fu-d1">
      <div class="srv-glow" style="background:var(--mint)"></div>
      <div class="srv-icon-box">
        <svg viewBox="0 0 60 60" fill="none" style="width:60px;height:60px;animation:shieldPulse 3s infinite">
          <path d="M30 5L50 13L50 30Q50 46 30 56Q10 46 10 30L10 13Z" fill="rgba(52,211,153,.1)" stroke="var(--mint)" stroke-width="2"/>
          <polyline points="20,30 26,38 40,22" stroke="var(--mint)" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" stroke-dasharray="28" stroke-dashoffset="28" style="animation:drawCheck 1.5s .5s ease forwards"/>
          <line x1="18" y1="24" x2="42" y2="24" stroke="rgba(52,211,153,.2)" stroke-width="1" style="animation:scanLine 2s .2s ease-in-out infinite alternate"/>
          <line x1="16" y1="31" x2="44" y2="31" stroke="rgba(52,211,153,.15)" stroke-width="1" style="animation:scanLine 2s .5s ease-in-out infinite alternate"/>
          <line x1="18" y1="38" x2="42" y2="38" stroke="rgba(52,211,153,.1)" stroke-width="1" style="animation:scanLine 2s .8s ease-in-out infinite alternate"/>
        </svg>
      </div>
      <h3>Cloud Security</h3>
      <p>Enterprise-grade security posture management, compliance auditing, and real-time threat detection.</p>
      <div class="srv-feats">
        <div class="feat"><span class="fdot" style="background:var(--mint);box-shadow:0 0 5px var(--mint)"></span>IAM policies and least-privilege access</div>
        <div class="feat"><span class="fdot" style="background:var(--mint);box-shadow:0 0 5px var(--mint)"></span>Vulnerability scanning and automated patching</div>
        <div class="feat"><span class="fdot" style="background:var(--mint);box-shadow:0 0 5px var(--mint)"></span>SIEM integration and log management</div>
        <div class="feat"><span class="fdot" style="background:var(--mint);box-shadow:0 0 5px var(--mint)"></span>Compliance — ISO 27001, SOC2, GDPR</div>
      </div>
    </div>

    <div class="srv-card fu fu-d2">
      <div class="srv-glow" style="background:var(--gold)"></div>
      <div class="srv-icon-box">
        <svg viewBox="0 0 60 60" fill="none" style="width:60px;height:60px;animation:boltFlash 2.5s infinite">
          <polygon points="32,6 16,32 28,32 26,54 44,28 32,28" fill="rgba(251,191,36,.12)" stroke="var(--gold)" stroke-width="2" stroke-linejoin="round"/>
          <circle cx="46" cy="10" r="3.5" fill="rgba(251,191,36,.5)" style="animation:blink 2s .5s infinite"/>
          <circle cx="14" cy="50" r="3" fill="rgba(251,191,36,.3)" style="animation:blink 2s 1s infinite"/>
        </svg>
      </div>
      <h3>Cost Optimisation</h3>
      <p>Reduce cloud spend by up to 40% with rightsizing, reserved instance strategies and continuous cost governance.</p>
      <div class="srv-feats">
        <div class="feat"><span class="fdot" style="background:var(--gold);box-shadow:0 0 5px var(--gold)"></span>Resource rightsizing and auto-scaling</div>
        <div class="feat"><span class="fdot" style="background:var(--gold);box-shadow:0 0 5px var(--gold)"></span>Reserved and spot instance management</div>
        <div class="feat"><span class="fdot" style="background:var(--gold);box-shadow:0 0 5px var(--gold)"></span>Monthly cost dashboards and reports</div>
        <div class="feat"><span class="fdot" style="background:var(--gold);box-shadow:0 0 5px var(--gold)"></span>Idle resource identification and cleanup</div>
      </div>
    </div>

    <div class="srv-card fu">
      <div class="srv-glow" style="background:var(--violet)"></div>
      <div class="srv-icon-box">
        <svg viewBox="0 0 60 60" fill="none" style="width:60px;height:60px">
          <circle cx="30" cy="30" r="22" stroke="rgba(129,140,248,.2)" fill="rgba(129,140,248,.04)" stroke-width="1"/>
          <circle cx="30" cy="30" r="14" stroke="rgba(129,140,248,.28)" fill="none" stroke-width="1"/>
          <circle cx="30" cy="30" r="7" stroke="rgba(129,140,248,.38)" fill="none" stroke-width="1"/>
          <circle cx="30" cy="30" r="2" fill="var(--violet)"/>
          <line x1="30" y1="30" x2="30" y2="8" stroke="var(--violet)" stroke-width="2" stroke-linecap="round" style="transform-origin:30px 30px;animation:radarSpin 3s linear infinite"/>
          <circle cx="44" cy="18" r="3.5" fill="rgba(129,140,248,.7)" style="animation:blink 2s .2s infinite"/>
          <circle cx="18" cy="42" r="2.5" fill="rgba(129,140,248,.5)" style="animation:blink 2s .7s infinite"/>
        </svg>
      </div>
      <h3>24×7 Monitoring</h3>
      <p>Round-the-clock observability of CPU, memory, disk, network and application performance with instant alerting.</p>
      <div class="srv-feats">
        <div class="feat"><span class="fdot" style="background:var(--violet);box-shadow:0 0 5px var(--violet)"></span>Real-time dashboards — Grafana, CloudWatch</div>
        <div class="feat"><span class="fdot" style="background:var(--violet);box-shadow:0 0 5px var(--violet)"></span>Proactive alert escalation</div>
        <div class="feat"><span class="fdot" style="background:var(--violet);box-shadow:0 0 5px var(--violet)"></span>Weekly and monthly health reports</div>
        <div class="feat"><span class="fdot" style="background:var(--violet);box-shadow:0 0 5px var(--violet)"></span>Performance trend analysis</div>
      </div>
    </div>

    <div class="srv-card fu fu-d1">
      <div class="srv-glow" style="background:var(--sky)"></div>
      <div class="srv-icon-box">
        <svg viewBox="0 0 60 55" fill="none" style="width:60px;height:55px;animation:cloudBob 5s 1s ease-in-out infinite">
          <path d="M44 28Q54 28 54 20Q54 12 44 12Q43 4 34 3Q27-1 18 4Q12 0 8 8Q1 9 1 18Q1 22 4 26L4 34Q4 38 8 38L44 38Q54 38 54 32Q54 28 44 28Z" fill="rgba(56,189,248,.08)" stroke="var(--sky)" stroke-width="1.5"/>
          <path d="M20 28L20 48M28 22L28 48M36 28L36 48" stroke="var(--sky)" stroke-width="2" stroke-linecap="round" opacity=".7"/>
          <line x1="14" y1="48" x2="42" y2="48" stroke="var(--sky)" stroke-width="2" stroke-linecap="round"/>
        </svg>
      </div>
      <h3>Backup & Restore</h3>
      <p>Automated daily backups with secure offsite storage and verified restore testing — your data always recoverable.</p>
      <div class="srv-feats">
        <div class="feat"><span class="fdot"></span>Automated incremental backups</div>
        <div class="feat"><span class="fdot"></span>Cross-region backup replication</div>
        <div class="feat"><span class="fdot"></span>Monthly restore drills and verification</div>
        <div class="feat"><span class="fdot"></span>Long-term archival policies</div>
      </div>
    </div>

    <div class="srv-card fu fu-d2">
      <div class="srv-glow" style="background:var(--rose)"></div>
      <div class="srv-icon-box">
        <svg viewBox="0 0 60 60" fill="none" style="width:60px;height:60px">
          <circle cx="30" cy="30" r="20" stroke="rgba(244,114,182,.25)" fill="rgba(244,114,182,.05)" stroke-width="1.5" style="animation:shieldPulse 4s infinite"/>
          <path d="M18 20Q30 10 42 20" stroke="var(--rose)" stroke-width="2.5" fill="none" stroke-linecap="round"/>
          <path d="M42 40Q30 50 18 40" stroke="var(--rose)" stroke-width="2.5" fill="none" stroke-linecap="round"/>
          <polygon points="42,14 42,24 36,19" fill="var(--rose)"/>
          <polygon points="18,46 18,36 24,41" fill="var(--rose)"/>
          <circle cx="30" cy="30" r="4.5" fill="rgba(244,114,182,.15)" stroke="var(--rose)" stroke-width="1.5" style="animation:blink 2s infinite"/>
        </svg>
      </div>
      <h3>Disaster Recovery</h3>
      <p>Business continuity planning with defined RPO/RTO targets, multi-region failover and tested recovery runbooks.</p>
      <div class="srv-feats">
        <div class="feat"><span class="fdot" style="background:var(--rose);box-shadow:0 0 5px var(--rose)"></span>RTO/RPO planning and documentation</div>
        <div class="feat"><span class="fdot" style="background:var(--rose);box-shadow:0 0 5px var(--rose)"></span>Multi-region active-passive failover</div>
        <div class="feat"><span class="fdot" style="background:var(--rose);box-shadow:0 0 5px var(--rose)"></span>Automated DR runbooks</div>
        <div class="feat"><span class="fdot" style="background:var(--rose);box-shadow:0 0 5px var(--rose)"></span>Quarterly DR drills</div>
      </div>
    </div>

    <div class="srv-card fu">
      <div class="srv-glow" style="background:#a855f7"></div>
      <div class="srv-icon-box">
        <svg viewBox="0 0 60 60" fill="none" style="width:60px;height:60px">
          <circle cx="30" cy="30" r="20" stroke="rgba(168,85,247,.3)" fill="rgba(168,85,247,.06)" stroke-width="1.5"/>
          <path d="M22 22Q30 14 38 22Q46 30 38 38Q30 46 22 38Q14 30 22 22Z" stroke="#a855f7" fill="rgba(168,85,247,.06)" stroke-width="1.5"/>
          <circle cx="30" cy="30" r="5" fill="rgba(168,85,247,.2)" stroke="#a855f7" stroke-width="2"/>
          <line x1="30" y1="10" x2="30" y2="18" stroke="#a855f7" stroke-width="2" stroke-linecap="round"/>
          <line x1="30" y1="42" x2="30" y2="50" stroke="#a855f7" stroke-width="2" stroke-linecap="round"/>
          <line x1="10" y1="30" x2="18" y2="30" stroke="#a855f7" stroke-width="2" stroke-linecap="round"/>
          <line x1="42" y1="30" x2="50" y2="30" stroke="#a855f7" stroke-width="2" stroke-linecap="round"/>
        </svg>
      </div>
      <h3>Troubleshooting & Support</h3>
      <p>Dedicated engineers on call 24×7 to diagnose and resolve any server, network or application issue within SLA.</p>
      <div class="srv-feats">
        <div class="feat"><span class="fdot" style="background:#a855f7;box-shadow:0 0 5px #a855f7"></span>15-minute critical incident response</div>
        <div class="feat"><span class="fdot" style="background:#a855f7;box-shadow:0 0 5px #a855f7"></span>Root cause analysis reports</div>
        <div class="feat"><span class="fdot" style="background:#a855f7;box-shadow:0 0 5px #a855f7"></span>Dedicated Slack or WhatsApp channel</div>
        <div class="feat"><span class="fdot" style="background:#a855f7;box-shadow:0 0 5px #a855f7"></span>Escalation to senior cloud architects</div>
      </div>
    </div>

    <div class="srv-card fu fu-d1">
      <div class="srv-glow" style="background:#14b8a6"></div>
      <div class="srv-icon-box">
        <svg viewBox="0 0 60 60" fill="none" style="width:60px;height:60px">
          <rect x="10" y="8" width="40" height="13" rx="3" stroke="#14b8a6" fill="rgba(20,184,166,.08)" stroke-width="2"/>
          <rect x="10" y="25" width="40" height="13" rx="3" stroke="#14b8a6" fill="rgba(20,184,166,.08)" stroke-width="2"/>
          <rect x="10" y="42" width="40" height="13" rx="3" stroke="#14b8a6" fill="rgba(20,184,166,.08)" stroke-width="2"/>
          <circle cx="18" cy="14.5" r="2.5" fill="#14b8a6" style="animation:blink 2s 0s infinite"/>
          <circle cx="18" cy="31.5" r="2.5" fill="#14b8a6" style="animation:blink 2s .4s infinite"/>
          <circle cx="18" cy="48.5" r="2.5" fill="rgba(20,184,166,.4)" style="animation:blink 2s .8s infinite"/>
          <rect x="26" y="11.5" width="18" height="6" rx="2" fill="rgba(20,184,166,.15)" stroke="rgba(20,184,166,.4)" stroke-width="1"/>
          <rect x="26" y="28.5" width="18" height="6" rx="2" fill="rgba(20,184,166,.15)" stroke="rgba(20,184,166,.4)" stroke-width="1"/>
        </svg>
      </div>
      <h3>Server Management</h3>
      <p>Full lifecycle management — OS patching, performance tuning, capacity planning and configuration management.</p>
      <div class="srv-feats">
        <div class="feat"><span class="fdot" style="background:#14b8a6;box-shadow:0 0 5px #14b8a6"></span>OS and package update management</div>
        <div class="feat"><span class="fdot" style="background:#14b8a6;box-shadow:0 0 5px #14b8a6"></span>Performance tuning and optimisation</div>
        <div class="feat"><span class="fdot" style="background:#14b8a6;box-shadow:0 0 5px #14b8a6"></span>Capacity planning and scaling</div>
        <div class="feat"><span class="fdot" style="background:#14b8a6;box-shadow:0 0 5px #14b8a6"></span>Configuration management via Ansible</div>
      </div>
    </div>

  </div>
</section>

<!-- 3D SUPPORT -->
<section id="support-3d" class="std">
  <div class="support-inner">
    <div class="fu">
      <div id="sup-canvas-wrap">
        <canvas id="sup-canvas"></canvas>
        <div class="sup-canvas-lbl">Global Infrastructure Network — Live</div>
      </div>
    </div>
    <div class="fu fu-d2">
      <div class="sec-label">Always On Support</div>
      <div class="sec-title">We Never Sleep<br>So You Can</div>
      <p class="sec-desc" style="margin-bottom:28px">Our global team of cloud engineers monitors your infrastructure around the clock — any timezone, any platform, any incident.</p>
      <div class="sup-cards">
        <div class="sup-card">
          <div class="sup-card-ic" style="background:rgba(52,211,153,.1);border:1px solid rgba(52,211,153,.25)">🛡️</div>
          <div><h4>Critical Incident Response</h4><p>P1 incidents acknowledged within 15 min. Senior engineers on bridge within 30 min.</p><span class="sbadge bg">● Response: 15 min</span></div>
        </div>
        <div class="sup-card">
          <div class="sup-card-ic" style="background:rgba(56,189,248,.1);border:1px solid rgba(56,189,248,.25)">📡</div>
          <div><h4>WhatsApp & Slack Direct Line</h4><p>Message Ayush directly on WhatsApp or your dedicated Slack channel. No queues.</p><span class="sbadge bs">● Ayush Online Now</span></div>
        </div>
        <div class="sup-card">
          <div class="sup-card-ic" style="background:rgba(251,191,36,.1);border:1px solid rgba(251,191,36,.25)">📊</div>
          <div><h4>Proactive Monitoring</h4><p>We detect and fix issues before they affect you. You often never know it happened.</p><span class="sbadge bd">● 500+ Checks/min</span></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- WHY US -->
<section id="why" class="std" style="background:var(--surf);border-top:1px solid var(--border);border-bottom:1px solid var(--border)">
  <div class="fu">
    <div style="position:relative;display:inline-block" class="ring-box">
      <svg viewBox="0 0 160 160">
        <defs><linearGradient id="rg2" x1="0%" y1="0%" x2="100%" y2="0%"><stop offset="0%" stop-color="#38bdf8"/><stop offset="55%" stop-color="#818cf8"/><stop offset="100%" stop-color="#34d399"/></linearGradient></defs>
        <circle class="rtrack" cx="80" cy="80" r="72"/>
        <circle class="rfill" cx="80" cy="80" r="72"/>
      </svg>
      <div class="rval">99.9%</div>
    </div>
    <div style="text-align:center;font-family:'Orbitron',sans-serif;font-size:.58rem;letter-spacing:2px;color:var(--muted);text-transform:uppercase;margin-top:4px">Uptime Guarantee</div>
    <div class="cards2x2">
      <div class="c2x"><div class="c2x-ic">⚡</div><h4>15-min Response</h4><p>Critical issues escalated and worked instantly.</p></div>
      <div class="c2x"><div class="c2x-ic">🌍</div><h4>Multi-Region</h4><p>Coverage across all major cloud availability zones.</p></div>
      <div class="c2x"><div class="c2x-ic">📊</div><h4>Full Visibility</h4><p>Live dashboards and monthly executive reports.</p></div>
      <div class="c2x"><div class="c2x-ic">🔒</div><h4>Zero-Trust</h4><p>Security-first embedded in every decision we make.</p></div>
    </div>
  </div>
  <div class="fu fu-d1">
    <div class="sec-label">Why PalOps</div>
    <div class="sec-title">Your Cloud,<br>Our Responsibility</div>
    <p class="sec-desc" style="margin-bottom:34px">We become an extension of your team — proactively managing every aspect of your cloud so you never lose sleep over downtime, security, or costs.</p>
    <ul class="why-list">
      <li class="wi"><div class="wi-ic">🧠</div><div class="wi-t"><h4>Certified Cloud Architects</h4><p>Our team holds AWS, Azure and GCP certifications with years of production-grade experience.</p></div></li>
      <li class="wi"><div class="wi-ic">📋</div><div class="wi-t"><h4>Transparent SLA & Reporting</h4><p>No black boxes. Detailed weekly reports, monthly reviews and full incident post-mortems.</p></div></li>
      <li class="wi"><div class="wi-ic">💬</div><div class="wi-t"><h4>Direct Access to Ayush</h4><p>WhatsApp or Slack directly — not a ticketing queue with unknown wait times.</p></div></li>
      <li class="wi"><div class="wi-ic">📈</div><div class="wi-t"><h4>Proven Cost Reduction</h4><p>Our clients save an average of 40% on cloud spend within the first 3 months of onboarding.</p></div></li>
    </ul>
  </div>
</section>

<!-- PROCESS -->
<section id="process" class="std">
  <div class="proc-head fu">
    <div class="sec-label">How It Works</div>
    <div class="sec-title">Onboard in 4 Simple Steps</div>
    <p class="sec-desc">From enquiry to fully managed cloud in under a week — with zero disruption to your existing operations.</p>
  </div>
  <div class="proc-steps">
    <div class="proc-step fu"><div class="step-c">📝</div><h3>Discovery Call</h3><p>We understand your infrastructure, goals, pain points and budget to craft a tailored proposal.</p></div>
    <div class="proc-step fu fu-d1"><div class="step-c">🔍</div><h3>Cloud Audit</h3><p>Our architects assess your setup, identify risks, gaps and optimisation opportunities.</p></div>
    <div class="proc-step fu fu-d2"><div class="step-c">🚀</div><h3>Onboarding</h3><p>We deploy monitoring, security baselines, backup policies and handover — smoothly.</p></div>
    <div class="proc-step fu fu-d3"><div class="step-c">🛰️</div><h3>Managed & Growing</h3><p>24×7 management begins. Monthly reviews ensure your cloud evolves as you scale.</p></div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact" class="std" style="background:var(--surf);border-top:1px solid var(--border)">
  <div id="contact-grid">
    <div class="fu">
      <div class="sec-label">Get In Touch</div>
      <div class="sec-title">Let's Talk About<br>Your Cloud</div>
      <p class="sec-desc">Fill in the form and Ayush from PalOps will personally reach out within 2 hours via email and WhatsApp.</p>
      <div class="con-detail">
        <div class="cd"><div class="cd-ic">📧</div><div><h4>Email</h4><p><a href="mailto:ayush@palops.com">ayush@palops.com</a></p></div></div>
        <div class="cd"><div class="cd-ic">📞</div><div><h4>Phone / WhatsApp</h4><p><a href="https://wa.me/917999657243" target="_blank">+91 79996 57243</a></p></div></div>
        <div class="cd"><div class="cd-ic">⏰</div><div><h4>Support Hours</h4><p>24 × 7 × 365 — always available</p></div></div>
        <div class="cd"><div class="cd-ic">📍</div><div><h4>Headquarters</h4><p>Indore, Madhya Pradesh, India</p></div></div>
      </div>
    </div>
    <div class="form-card fu fu-d1">
      <div id="formContent">
        <div class="form-title">Send an Enquiry</div>
        <div class="form-sub">Tell us about your project. Ayush will personally respond within 2 hours.</div>
        <div class="f-row">
          <div class="fg"><label>First Name *</label><input type="text" id="fname" placeholder="John" required></div>
          <div class="fg"><label>Last Name *</label><input type="text" id="lname" placeholder="Doe" required></div>
        </div>
        <div class="fg"><label>Email Address *</label><input type="email" id="email" placeholder="john@company.com" required></div>
        <div class="fg"><label>Phone / WhatsApp *</label><input type="tel" id="phone" placeholder="+91 98765 43210" required></div>
        <div class="fg"><label>Company Name</label><input type="text" id="company" placeholder="Acme Technologies Pvt. Ltd."></div>
        <div class="fg">
          <label>Current Cloud Platform</label>
          <select id="platform"><option value="">Select platform...</option><option>Amazon AWS</option><option>Microsoft Azure</option><option>Google Cloud (GCP)</option><option>DigitalOcean</option><option>Not on cloud yet</option><option>Multiple / Other</option></select>
        </div>
        <div class="fg">
          <label>Services Interested In</label>
          <div class="chip-group">
            <div class="chip"><input type="checkbox" id="s1"><label for="s1">☁️ Deployment</label></div>
            <div class="chip"><input type="checkbox" id="s2"><label for="s2">🛡️ Security</label></div>
            <div class="chip"><input type="checkbox" id="s3"><label for="s3">💰 Cost Opt.</label></div>
            <div class="chip"><input type="checkbox" id="s4"><label for="s4">📡 Monitoring</label></div>
            <div class="chip"><input type="checkbox" id="s5"><label for="s5">🗄️ Backup</label></div>
            <div class="chip"><input type="checkbox" id="s6"><label for="s6">🔁 DR</label></div>
            <div class="chip"><input type="checkbox" id="s7"><label for="s7">🔧 24×7 Support</label></div>
          </div>
        </div>
        <div class="fg"><label>Your Requirements</label><textarea id="message" placeholder="Describe your infrastructure, challenges, or questions…"></textarea></div>
        <button class="sub-btn" id="submitBtn" onclick="handleSubmit()">
          <span id="btnText">SEND ENQUIRY →</span>
          <div class="spinner" id="spinner"></div>
        </button>
        <p id="errMsg" style="color:#f87171;font-size:.76rem;margin-top:10px;display:none;font-family:'Orbitron',sans-serif;letter-spacing:.5px"></p>
      </div>
      <div class="success-msg" id="successMsg">
        <div class="ck">✅</div>
        <h3>Enquiry Received!</h3>
        <p>Ayush from PalOps will reach out on <strong>ayush@palops.com</strong> and <strong>WhatsApp</strong> within 2 business hours.</p>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="fb">
    <div class="logo" style="margin-bottom:4px">
      <div class="logo-mark" style="width:30px;height:30px">
        <svg viewBox="0 0 40 40" fill="none"><defs><linearGradient id="lg2" x1="0%" y1="0%" x2="100%" y2="100%"><stop offset="0%" stop-color="#38bdf8"/><stop offset="100%" stop-color="#818cf8"/></linearGradient></defs><path d="M32 24Q36 24 36 20Q36 16 32 16Q31.5 10 26 9Q24 4 18 6Q14 2 10 6Q5 5 4 10Q0 11 0 15Q0 18 2 20L2 28Q2 34 8 34L32 34Q38 34 38 28Q38 24 32 24Z" fill="url(#lg2)" opacity=".9"/></svg>
      </div>
      <span class="logo-text">PalOps</span>
    </div>
    <p>Your trusted partner for managed cloud infrastructure. We handle the complexity so you can focus on growth.</p>
  </div>
  <div class="fc"><h5>Services</h5><ul><li><a href="#services">Cloud Deployment</a></li><li><a href="#services">Cloud Security</a></li><li><a href="#services">Cost Optimisation</a></li><li><a href="#services">24×7 Monitoring</a></li><li><a href="#services">Disaster Recovery</a></li></ul></div>
  <div class="fc"><h5>Platforms</h5><ul><li><a href="#contact">Amazon AWS</a></li><li><a href="#contact">Microsoft Azure</a></li><li><a href="#contact">Google Cloud</a></li><li><a href="#contact">DigitalOcean</a></li><li><a href="#contact">Hybrid Cloud</a></li></ul></div>
  <div class="fc"><h5>Contact</h5><ul><li><a href="mailto:ayush@palops.com">ayush@palops.com</a></li><li><a href="https://wa.me/917999657243" target="_blank">+91 79996 57243</a></li><li><a href="#sla">SLA & Guarantees</a></li><li><a href="#contact">Get a Quote</a></li><li><a href="#process">How It Works</a></li></ul></div>
</footer>
<div class="footer-bottom">
  <span>© 2025 PalOps. All rights reserved.</span>
  <span style="font-family:'Orbitron',sans-serif;font-size:.62rem;letter-spacing:1px">MANAGED CLOUD · INDORE, INDIA</span>
</div>

<a class="wa-float" href="https://wa.me/917999657243?text=Hi%20Ayush!%20I%20found%20PalOps%20and%20need%20help%20with%20my%20cloud%20infrastructure." target="_blank">
  <div class="wa-pulse">💬</div>
  <div class="wa-text"><strong>WhatsApp Ayush</strong><span>● Online Now</span></div>
</a>

<script>
/* CURSOR */
const cur=document.getElementById('cur'),cur2=document.getElementById('cur2');
let mx=0,my=0,rx=0,ry=0;
document.addEventListener('mousemove',e=>{mx=e.clientX;my=e.clientY;cur.style.left=mx+'px';cur.style.top=my+'px';});
(function loop(){rx+=(mx-rx)*.1;ry+=(my-ry)*.1;cur2.style.left=rx+'px';cur2.style.top=ry+'px';requestAnimationFrame(loop);})();
document.querySelectorAll('a,button,.srv-card,.sla-card,.sup-card,.pl-chip').forEach(el=>{
  el.addEventListener('mouseenter',()=>{cur.style.width='18px';cur.style.height='18px';cur.style.background='var(--violet)';cur2.style.transform='translate(-50%,-50%) scale(1.6)';});
  el.addEventListener('mouseleave',()=>{cur.style.width='10px';cur.style.height='10px';cur.style.background='var(--sky)';cur2.style.transform='translate(-50%,-50%) scale(1)';});
});

/* STARS */
const sw=document.getElementById('stars-wrap');
for(let i=0;i<200;i++){const s=document.createElement('div');s.className='star';const sz=Math.random()*2.2+.4;s.style.cssText=`width:${sz}px;height:${sz}px;top:${Math.random()*100}%;left:${Math.random()*100}%;--d:${2+Math.random()*6}s;--dl:${Math.random()*6}s;opacity:${Math.random()*.5}`;sw.appendChild(s);}

/* NAV */
window.addEventListener('scroll',()=>document.getElementById('nav').classList.toggle('scrolled',scrollY>60));

/* SCROLL ANIMATIONS */
const obs=new IntersectionObserver(e=>e.forEach(x=>{if(x.isIntersecting)x.target.classList.add('vis');}),{threshold:.1});
document.querySelectorAll('.fu').forEach(el=>obs.observe(el));

/* HERO PARTICLE CANVAS */
(()=>{
  const cv=document.getElementById('hero-canvas'),ctx=cv.getContext('2d');
  let W,H,pts=[];
  const resize=()=>{W=cv.width=innerWidth;H=cv.height=innerHeight;};
  resize();addEventListener('resize',()=>{resize();init();});
  function Pt(){this.x=Math.random()*W;this.y=Math.random()*H;this.vx=(Math.random()-.5)*.32;this.vy=(Math.random()-.5)*.32;this.r=Math.random()*1.4+.5;this.a=Math.random();}
  const init=()=>{pts=[];for(let i=0;i<85;i++)pts.push(new Pt());};
  init();
  const draw=()=>{
    ctx.clearRect(0,0,W,H);
    pts.forEach(p=>{p.x+=p.vx;p.y+=p.vy;if(p.x<0)p.x=W;if(p.x>W)p.x=0;if(p.y<0)p.y=H;if(p.y>H)p.y=0;ctx.beginPath();ctx.arc(p.x,p.y,p.r,0,Math.PI*2);ctx.fillStyle=`rgba(56,189,248,${p.a*.55})`;ctx.fill();});
    for(let i=0;i<pts.length;i++)for(let j=i+1;j<pts.length;j++){const dx=pts[i].x-pts[j].x,dy=pts[i].y-pts[j].y,d=Math.sqrt(dx*dx+dy*dy);if(d<130){ctx.beginPath();ctx.moveTo(pts[i].x,pts[i].y);ctx.lineTo(pts[j].x,pts[j].y);ctx.strokeStyle=`rgba(56,189,248,${(1-d/130)*.09})`;ctx.lineWidth=.6;ctx.stroke();}}
    requestAnimationFrame(draw);
  };
  draw();
})();

/* HERO 3D GLOBE */
(()=>{
  const canvas=document.getElementById('globe-canvas');
  if(!canvas||!window.THREE)return;
  const renderer=new THREE.WebGLRenderer({canvas,antialias:true,alpha:true});
  renderer.setPixelRatio(devicePixelRatio);renderer.setSize(480,480);
  const scene=new THREE.Scene(),camera=new THREE.PerspectiveCamera(45,1,.1,1000);
  camera.position.z=2.8;
  const globe=new THREE.Mesh(new THREE.SphereGeometry(1,64,64),new THREE.MeshPhongMaterial({color:0x010a1f,emissive:0x001428,transparent:true,opacity:.95}));
  scene.add(globe);
  scene.add(new THREE.Mesh(new THREE.SphereGeometry(1.005,22,22),new THREE.MeshBasicMaterial({color:0x38bdf8,wireframe:true,transparent:true,opacity:.055})));
  scene.add(new THREE.Mesh(new THREE.SphereGeometry(1.14,32,32),new THREE.MeshBasicMaterial({color:0x38bdf8,transparent:true,opacity:.035,side:THREE.BackSide})));
  const ring=new THREE.Mesh(new THREE.TorusGeometry(1.28,.004,16,200),new THREE.MeshBasicMaterial({color:0x38bdf8,transparent:true,opacity:.35}));
  ring.rotation.x=Math.PI/2.5;scene.add(ring);
  const cities=[[28.6,77.2],[19.1,72.9],[51.5,-0.1],[40.7,-74],[35.7,139.7],[-33.9,151.2],[1.3,103.8],[25.2,55.3],[48.8,2.3],[55.8,37.6]];
  cities.forEach(([lat,lng])=>{const phi=(90-lat)*Math.PI/180,theta=(lng+180)*Math.PI/180;const x=-(Math.sin(phi)*Math.cos(theta)),z=Math.sin(phi)*Math.sin(theta),y=Math.cos(phi);const p=new THREE.Mesh(new THREE.SphereGeometry(.022,8,8),new THREE.MeshBasicMaterial({color:0x38bdf8}));p.position.set(x,y,z);scene.add(p);const pr=new THREE.Mesh(new THREE.TorusGeometry(.05,.005,8,32),new THREE.MeshBasicMaterial({color:0x38bdf8,transparent:true,opacity:.5}));pr.position.set(x,y,z);pr.lookAt(0,0,0);scene.add(pr);});
  const toV=(lat,lng)=>{const phi=(90-lat)*Math.PI/180,theta=(lng+180)*Math.PI/180;return new THREE.Vector3(-(Math.sin(phi)*Math.cos(theta)),Math.cos(phi),Math.sin(phi)*Math.sin(theta));};
  [[0,4],[2,3],[5,7],[1,7],[8,9],[3,6]].forEach(([a,b])=>{const v1=toV(...cities[a]),v2=toV(...cities[b]);const pts=[];for(let i=0;i<=30;i++){const t=i/30;pts.push(v1.clone().lerp(v2,t).normalize().multiplyScalar(1.04+Math.sin(Math.PI*t)*.18));}const tube=new THREE.Mesh(new THREE.TubeGeometry(new THREE.CatmullRomCurve3(pts),30,.004,4,false),new THREE.MeshBasicMaterial({color:0x818cf8,transparent:true,opacity:.5}));scene.add(tube);});
  scene.add(new THREE.AmbientLight(0x223355,2));const dl=new THREE.DirectionalLight(0x38bdf8,2);dl.position.set(5,3,5);scene.add(dl);const dl2=new THREE.DirectionalLight(0x818cf8,1);dl2.position.set(-5,-3,-5);scene.add(dl2);
  let t=0;(function animate(){requestAnimationFrame(animate);t+=.005;globe.rotation.y=t;ring.rotation.z=t*.3;renderer.render(scene,camera);})();
})();

/* SUPPORT 3D */
(()=>{
  const canvas=document.getElementById('sup-canvas');
  if(!canvas||!window.THREE)return;
  const wrap=document.getElementById('sup-canvas-wrap');
  const W=wrap.clientWidth||600,H=wrap.clientHeight||400;
  const renderer=new THREE.WebGLRenderer({canvas,antialias:true,alpha:true});
  renderer.setPixelRatio(Math.min(devicePixelRatio,2));renderer.setSize(W,H);
  const scene=new THREE.Scene(),camera=new THREE.PerspectiveCamera(50,W/H,.1,1000);
  camera.position.set(0,0,3.4);
  scene.add(new THREE.Mesh(new THREE.SphereGeometry(1,48,48),new THREE.MeshPhongMaterial({color:0x010a1f,emissive:0x001a30,transparent:true,opacity:.9})));
  scene.add(new THREE.Mesh(new THREE.SphereGeometry(1.01,18,18),new THREE.MeshBasicMaterial({color:0x38bdf8,wireframe:true,transparent:true,opacity:.07})));
  const rings=[];
  [[1.6,.008,0x38bdf8,.4,0],[1.9,.006,0x818cf8,.3,Math.PI/3],[2.2,.005,0x34d399,.25,Math.PI/5]].forEach(([r,t,c,o,rx])=>{const ring=new THREE.Mesh(new THREE.TorusGeometry(r,t,12,200),new THREE.MeshBasicMaterial({color:c,transparent:true,opacity:o}));ring.rotation.x=rx+Math.PI/4;ring.rotation.y=rx;rings.push(ring);scene.add(ring);});
  const nodes=[];
  for(let i=0;i<12;i++){const ng=new THREE.Mesh(new THREE.SphereGeometry(.03,8,8),new THREE.MeshBasicMaterial({color:[0x38bdf8,0x818cf8,0x34d399][i%3]}));ng.userData={angle:i*Math.PI*2/12,rad:[1.6,1.9,2.2][i%3],speed:.008+Math.random()*.005,tilt:[0,Math.PI/3,Math.PI/5][i%3]+Math.PI/4};nodes.push(ng);scene.add(ng);}
  const cpGeo=new THREE.BufferGeometry();const cpPos=new Float32Array(300);
  for(let i=0;i<100;i++){const t=Math.random()*Math.PI*2,p=Math.random()*Math.PI;const r=1.3+Math.random()*.8;cpPos[i*3]=r*Math.sin(p)*Math.cos(t);cpPos[i*3+1]=r*Math.cos(p);cpPos[i*3+2]=r*Math.sin(p)*Math.sin(t);}
  cpGeo.setAttribute('position',new THREE.BufferAttribute(cpPos,3));
  scene.add(new THREE.Points(cpGeo,new THREE.PointsMaterial({color:0x38bdf8,size:.04,transparent:true,opacity:.4})));
  scene.add(new THREE.AmbientLight(0x112244,3));const dl=new THREE.DirectionalLight(0x38bdf8,3);dl.position.set(4,4,4);scene.add(dl);const dl2=new THREE.DirectionalLight(0x818cf8,1.5);dl2.position.set(-4,-4,-4);scene.add(dl2);
  let t=0;(function animate(){requestAnimationFrame(animate);t+=.008;rings[0].rotation.z=t*.3;rings[1].rotation.z=-t*.2;rings[2].rotation.x+=.003;nodes.forEach(n=>{n.userData.angle+=n.userData.speed;const a=n.userData.angle,r=n.userData.rad,tl=n.userData.tilt;n.position.x=r*Math.cos(a)*Math.cos(tl);n.position.y=r*Math.sin(tl);n.position.z=r*Math.sin(a)*Math.cos(tl);});renderer.render(scene,camera);})();
})();

/* FORM */
const FORMSPREE='https://formspree.io/f/YOUR_FORM_ID';
const WA='917999657243';
function getChecked(){return['s1','s2','s3','s4','s5','s6','s7'].filter(id=>document.getElementById(id)?.checked).map(id=>document.getElementById(id).nextElementSibling.textContent.trim()).join(', ')||'Not specified';}
async function handleSubmit(){
  const fname=document.getElementById('fname').value.trim(),lname=document.getElementById('lname').value.trim(),email=document.getElementById('email').value.trim(),phone=document.getElementById('phone').value.trim(),company=document.getElementById('company').value.trim(),platform=document.getElementById('platform').value,message=document.getElementById('message').value.trim();
  const err=document.getElementById('errMsg');err.style.display='none';
  if(!fname){err.textContent='FIRST NAME REQUIRED';err.style.display='block';return;}
  if(!email||!email.includes('@')){err.textContent='VALID EMAIL REQUIRED';err.style.display='block';return;}
  if(!phone){err.textContent='PHONE NUMBER REQUIRED';err.style.display='block';return;}
  const btn=document.getElementById('submitBtn');btn.disabled=true;document.getElementById('btnText').textContent='TRANSMITTING…';document.getElementById('spinner').style.display='block';
  const services=getChecked(),fullName=`${fname} ${lname}`;
  const waMsg=encodeURIComponent(`🚀 New Enquiry — PalOps Website\n\n*Name:* ${fullName}\n*Email:* ${email}\n*Phone:* ${phone}\n*Company:* ${company||'—'}\n*Platform:* ${platform||'—'}\n*Services:* ${services}\n*Message:* ${message||'—'}`);
  try{
    await fetch(FORMSPREE,{method:'POST',headers:{'Content-Type':'application/json','Accept':'application/json'},body:JSON.stringify({name:fullName,email,phone,company:company||'—',platform:platform||'—',services,message:message||'—',_subject:`New Cloud Enquiry from ${fullName} — PalOps`,_replyto:email})});
    setTimeout(()=>window.open(`https://wa.me/${WA}?text=${waMsg}`,'_blank'),600);
  }catch(e){window.open(`https://wa.me/${WA}?text=${waMsg}`,'_blank');}
  document.getElementById('formContent').style.display='none';
  document.getElementById('successMsg').style.display='block';
}
</script>
</body>
</html>
