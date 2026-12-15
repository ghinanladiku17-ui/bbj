<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Tactiloops Beta 1.0</title>
<meta name="claude:search" content="Tactiloops Beta 1.0 is a calming antistress fidget game with a menu screen that shows a new recommended pick every day, 10 mini games (whack-a-mole, memory, snake, stack, reflex and more) and 24 tactile tools: bubble wrap, pop-it, clicker, switches, keys, spinner, Newton’s cradle, sand, ripples, kaleidoscope, chimes, a breathing guide and more. Tap, swipe or drag to play, with realistic synthesized sounds and haptics. Pastel colors on a black background, like a digital fidget toy box or relaxation app.">
<style>
:root{--bg:#000;--fg:#ebe9ff;--mu:#9391b8;--cd:#1b1b22;--ac:#a597ff;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#000;--fg:#ebe9ff;--mu:#9391b8;--cd:#1b1b22;--ac:#a597ff}}
:root[data-theme=dark]{--bg:#000;--fg:#ebe9ff;--mu:#9391b8;--cd:#1b1b22;--ac:#a597ff}
html,body{height:100%;margin:0}
body{box-sizing:border-box;padding:10px;background:var(--bg);color:var(--fg);font:15px system-ui,-apple-system,"Segoe UI",sans-serif;display:flex;flex-direction:column;gap:10px;overflow:hidden;user-select:none;-webkit-user-select:none;-webkit-touch-callout:none}
header{display:flex;align-items:center;gap:8px}
h1{display:none}
#hint{flex:1;color:var(--mu);font-size:13px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.ib{width:38px;height:38px;border:0;border-radius:12px;background:var(--cd);color:var(--fg);font-size:17px}
#stage{position:relative;flex:1;min-height:0;border-radius:24px;overflow:hidden;background:#000;border:1px solid #ffffff1f;touch-action:none}
canvas{position:absolute;inset:0;width:100%;height:100%;touch-action:none}
#nav{display:flex;gap:8px;overflow-x:auto;scrollbar-width:none}
#nav button{flex:none;width:68px;padding:6px 0;border:2px solid transparent;border-radius:14px;background:var(--cd);color:var(--fg);font:11px system-ui,sans-serif}
#nav b{display:block;font-size:22px;font-weight:400;line-height:1.3}
#nav .on{border-color:var(--ac);box-shadow:0 0 14px var(--ac)}
.g{position:absolute;inset:0;display:grid;gap:10px;padding:16px;justify-content:center;align-content:center;touch-action:none}
.bub,.dot{border-radius:50%;transition:transform .15s,opacity .2s,box-shadow .15s,filter .15s}
.bub{background:radial-gradient(circle at 35% 30%,#fffc,#8fd3ff55 55%,#8fd3ff22);box-shadow:inset 0 -5px 9px #fff3,0 2px 6px #0005}
.bub.pop{animation:pp .22s ease-out forwards}
@keyframes pp{0%{transform:scale(1);opacity:1}30%{transform:scale(1.3)}100%{transform:scale(.35);opacity:.2}}
.dot{background:radial-gradient(circle at 35% 30%,#fff8,var(--c) 55%);box-shadow:0 5px 0 #0006}
.dot.in{transform:translateY(4px) scale(.92);box-shadow:inset 0 5px 9px #0008,0 0 16px var(--c);filter:brightness(.9)}
.sw{border-radius:22px;background:#4a4780;position:relative;transition:.15s}
.sw:after{content:"";position:absolute;left:4px;top:4px;width:36px;height:36px;border-radius:50%;background:#fff;transition:.15s}
.sw.on{background:var(--ac);box-shadow:0 0 14px var(--ac)}
.sw.on:after{left:calc(100% - 40px)}
.key{border-radius:14px;background:var(--c);box-shadow:0 7px 0 #0007,inset 0 2px 0 #fff5;display:grid;place-items:center;font-weight:700;color:#fff;transition:.08s}
.key.dn{transform:translateY(5px);filter:brightness(1.35);box-shadow:0 2px 0 #0007,0 0 18px var(--c)}
.bd{position:absolute;inset:0;display:flex;flex-direction:column;justify-content:space-evenly;padding:0 16px}
.rw{position:relative;height:34px}
.rw:before{content:"";position:absolute;left:0;right:0;top:16px;height:2px;background:#fff4}
.b1{position:absolute;top:2px;width:30px;height:30px;border-radius:50%;box-shadow:inset -3px -4px 6px #0004;transition:left .3s cubic-bezier(.3,1.3,.5,1)}
.ck{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:30px;color:#fff}
.cn{font-size:56px;font-weight:700}
.big{width:190px;height:190px;border-radius:50%;background:radial-gradient(circle at 40% 30%,#ff9aa8,#e0425f);box-shadow:0 14px 0 #8d1f38,0 26px 30px #0006;transition:.06s}
.big.dn{transform:translateY(11px);box-shadow:0 3px 0 #8d1f38,0 8px 14px #0006,0 0 46px #ff5a7acc}
.sq{position:absolute;left:50%;top:50%;width:210px;height:195px;margin:-98px 0 0 -105px;border-radius:55% 45% 50% 50%/60% 55% 45% 40%;background:radial-gradient(circle at 35% 30%,#fff9,hsl(var(--h,270),80%,66%) 55%);box-shadow:inset -12px -16px 30px #0004,0 22px 30px #0005;transition:transform .7s cubic-bezier(.3,2.4,.4,.7)}
.sq.dn{transform:scale(1.3,.68);transition:transform .12s}
.ch{position:absolute;inset:0;display:flex;justify-content:space-evenly;align-items:flex-start;padding:40px 12px 0}
.ch:before{content:"";position:absolute;left:10px;right:10px;top:30px;height:8px;border-radius:4px;background:#fff4}
.c1{width:9%;max-width:46px;border-radius:8px;transform-origin:50% -8px}
.rg{animation:wob 1.8s ease-out,gl 1.2s}
@keyframes gl{0%{filter:brightness(1.8) drop-shadow(0 0 14px #fff)}100%{filter:none}}
@keyframes wob{0%{rotate:0deg}15%{rotate:14deg}35%{rotate:-10deg}55%{rotate:6deg}75%{rotate:-3deg}100%{rotate:0deg}}
.br{position:absolute;left:50%;top:46%;width:220px;height:220px;margin:-110px;border-radius:50%;background:radial-gradient(circle,#d4f3ff,#7ba4ff 60%,#5a4fcf);box-shadow:0 0 70px #7ba4ff99;animation:bx 8s ease-in-out infinite}
@keyframes bx{0%,100%{transform:scale(.5);box-shadow:0 0 30px #7ba4ff66}50%{transform:scale(1.15);box-shadow:0 0 120px 10px #7ba4ffcc}}
.br:before{content:'';position:absolute;inset:0;border-radius:50%;border:2px solid #cfe3ff;animation:rr 8s ease-out infinite}
@keyframes rr{0%,100%{transform:scale(1);opacity:.8}50%{transform:scale(1.6);opacity:0}}
.bt{position:absolute;left:0;right:0;bottom:12%;text-align:center;font-size:20px;color:#e9e7ff}
.mn{position:absolute;inset:0;overflow:auto;touch-action:pan-y;padding:22px 16px;display:flex;flex-direction:column;gap:10px;color:#fff;text-align:center}
.lg{font-size:40px;font-weight:800;background:linear-gradient(90deg,#a99bff,#7ed8ff,#ff9ad0);-webkit-background-clip:text;background-clip:text;color:transparent}
.mn p{margin:0 0 8px;color:#c9c6f0;font-size:14px}
.mn button{border:0;border-radius:18px;background:#ffffff1c;color:#fff;padding:12px 6px;font-size:28px;line-height:1.25;display:flex;flex-direction:column;align-items:center}
.mn b{font:600 14px system-ui,sans-serif}
.mn small{font:12px system-ui,sans-serif;color:#bdb9ea}
.mn .tb{background:linear-gradient(135deg,#7c6cf0,#c46cf0)}
.mn .dy{background:linear-gradient(135deg,#c2410c,#be185d)}
#stage.mm{border-color:transparent;border-radius:0}
.mn{display:block;padding:10px 6px 30px;text-align:left;scrollbar-width:none}
.tp{display:flex;justify-content:space-between;align-items:flex-start}
.gt{margin-top:8px;font-size:13px;letter-spacing:.14em;text-transform:uppercase;color:#7fb5a5}
.ti{display:flex;flex-wrap:wrap;align-items:baseline;gap:2px 10px;margin-top:4px;font-size:38px;line-height:1.1;color:#eef3f0}
.vb{font-size:13px;letter-spacing:.06em;padding:3px 10px;border-radius:999px;color:#8ecab8;background:#8ecab81f;box-shadow:inset 0 0 0 1px #8ecab855}
.sub{margin:6px 0 20px;font-size:15px;color:#9fb0ad}
.sb{flex:none;width:44px;height:44px;border-radius:50%;display:grid;place-items:center;font-size:18px;background:#17232a;box-shadow:0 4px 12px #0008,inset 0 0 0 1px #ffffff12}
.fc{display:flex;gap:12px;align-items:center;padding:20px;border-radius:32px;background:linear-gradient(165deg,#2d4653,#1d2f39);box-shadow:inset 0 0 0 1px #ffffff14,0 10px 24px #0007}
.fx{flex:1;min-width:0}
.fl{display:flex;align-items:center;gap:8px;font-size:12px;letter-spacing:.12em;text-transform:uppercase;color:#8fb2c8}
.fl i{width:8px;height:8px;border-radius:50%;background:#7ca9c9}
.ft{display:block;margin:10px 0 6px;font-size:28px;line-height:1.1;color:#f1f6f4}
.ds{display:block}
.fx .ds{font-size:14px;line-height:1.4;color:#a9bbb9}
.pl{display:inline-flex;align-items:center;gap:8px;margin-top:14px;padding:10px 16px;border-radius:999px;background:#8ecab8;color:#0e2a24;font-weight:500}
.nx{display:block;margin-top:8px;font-size:12px;color:#8fb2c8}
.ic{flex:none;width:clamp(88px,30vw,120px);aspect-ratio:1;border-radius:28px;display:grid;place-items:center;font-size:58px;background:radial-gradient(circle at 50% 45%,hsl(var(--h),40%,24%),#091012 72%);box-shadow:inset 0 0 0 1px #ffffff10}
.sh{margin:28px 4px 12px;font-size:13px;letter-spacing:.14em;text-transform:uppercase;color:#9fb0ad}
.gd{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.cd{display:flex;flex-direction:column;padding:10px 10px 14px;border-radius:28px;background:linear-gradient(170deg,#212e34,#1a2429);box-shadow:inset 0 0 0 1px #ffffff0d;cursor:pointer}
.cd,.fc{transition:transform .15s cubic-bezier(.3,1.6,.5,1),filter .15s}
.cd:active,.fc:active{filter:brightness(1.15);transform:scale(.96)}
.pm{animation:pm .25s}
@keyframes pm{40%{transform:scale(1.18)}}
#hint{transform-origin:left center}
#stage::after{content:'';position:absolute;inset:0;pointer-events:none;border-radius:inherit;box-shadow:inset 0 0 90px 8px hsl(var(--eh,260),85%,55%);opacity:calc(var(--en,0)*.5)}
#stage.mm::after{display:none}
.tl{height:88px;border-radius:20px;display:grid;place-items:center;font-size:40px;background:radial-gradient(circle at 50% 45%,hsl(var(--h),40%,22%),#091012 72%)}
.nm{display:block;margin:10px 4px 3px;font-size:17px;color:#eef3f0}
.cd .ds{margin:0 4px;font-size:13px;line-height:1.35;color:#8fa09e}
.bs{display:block;margin:6px 4px 0;font-size:12px;color:#8ecab8}
.gr{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.cl{border-radius:16px;display:grid;place-items:center;font-size:34px;background:#ffffff1a;transition:background .15s,filter .15s}
.rf{position:absolute;inset:24px;border-radius:24px;display:grid;place-items:center;font:700 34px system-ui,sans-serif;color:#fff;background:#e0425f;transition:background .15s}
.ov{position:absolute;inset:0;z-index:5;background:#000000d9;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:10px;color:#fff}
.ov h2{margin:0;font-size:30px}
.ov p{margin:0 0 10px;font-size:18px}
.ov button{width:190px;padding:12px;border:0;border-radius:14px;background:#6c5ce7;color:#fff;font:600 16px system-ui,sans-serif}
.ov button+button{background:#ffffff26}
.tip{position:absolute;left:0;right:0;top:12px;text-align:center;color:#fff;font-size:14px;pointer-events:none;z-index:4;padding:0 16px}
</style></head><body>
<header id=hd><button class="ib" id="hm" aria-label="Menu">⌂</button><h1>Tactiloops Beta 1.0</h1><span id="hint"></span><button class="ib" id="mu" aria-label="Sound">🔊</button><button class="ib" id="rs" aria-label="Reset tool">↻</button></header>
<main id="stage"></main>
<nav id="nav"></nav>
<script>
const div=c=>{const d=document.createElement('div');d.className=c;return d},R=Math.random,PI2=Math.PI*2,
P=[523,587,659,784,880,1047,1175,1319,1568,1760],
SC=['#ffb86b','#ff7eb6','#c79bff','#7ec8ff','#7effc9','#fff17e'];
let ac,mute,mb,rv,nb,cur=0,stp,sl=0;
const vib=n=>navigator.vibrate&&navigator.vibrate(n),
ci=(g,x,y,r,c)=>{g.fillStyle=c;g.beginPath();g.arc(x,y,r,0,PI2);g.fill()},
fade=S=>{S.n=(S.n|0)+1;if(S.n%6)return;const g=S.g;g.globalCompositeOperation='destination-out';g.fillStyle='rgba(0,0,0,.06)';g.fillRect(0,0,S.w,S.h);g.globalCompositeOperation='source-over'};
function A(){if(!ac){ac=new AudioContext();const c=ac.createDynamicsCompressor(),r=ac.sampleRate,n=r*1.2|0,b=ac.createBuffer(2,n,r),w=ac.createGain();c.connect(ac.destination);mb=ac.createGain();mb.connect(c);
for(let k=0;k<2;k++){const d=b.getChannelData(k);for(let i=0;i<n;i++)d[i]=(R()*2-1)*Math.pow(1-i/n,3)}
rv=ac.createConvolver();rv.buffer=b;w.gain.value=.4;rv.connect(w);w.connect(mb);
nb=ac.createBuffer(1,r,r);const q=nb.getChannelData(0);for(let i=0;i<r;i++)q[i]=R()*2-1}
ac.state=='suspended'&&ac.resume()}
function nz(n,fr,q,v,d,ty='bandpass',sw){const s=ac.createBufferSource(),f=ac.createBiquadFilter(),g=ac.createGain();s.buffer=nb;s.loop=true;f.type=ty;f.Q.value=q;f.frequency.setValueAtTime(fr,n);sw&&f.frequency.exponentialRampToValueAtTime(sw,n+d);g.gain.setValueAtTime(v,n);g.gain.exponentialRampToValueAtTime(.001,n+d);s.connect(f);f.connect(g);g.connect(mb);s.start(n,R());s.stop(n+d)}
function tone(f,d,t,v,e,n,w){const o=ac.createOscillator(),g=ac.createGain();o.type=t;o.frequency.setValueAtTime(f,n);e&&o.frequency.exponentialRampToValueAtTime(e,n+d);g.gain.setValueAtTime(.0001,n);g.gain.linearRampToValueAtTime(v,n+.004);g.gain.exponentialRampToValueAtTime(.0005,n+d);o.connect(g);g.connect(mb);if(w){const x=ac.createGain();x.gain.value=w;g.connect(x);x.connect(rv)}o.start(n);o.stop(n+d+.02)}
function snd(f,d=.08,t='sine',v=.12,e){if(mute)return;try{A();const n=ac.currentTime;
if(t=='square'){nz(n,f*2.5,1.2,v*6,.035);tone(f/6,.05,'sine',v*3,f/12,n)}
else if(t=='sawtooth')tone(f,d,'triangle',v*2,f*.6,n);
else if(t=='triangle'&&d<.1){nz(n,f*4,.8,v*5,.04);tone(f,.06,'sine',v*2.5,f*.5,n)}
else if(d>=.3&&!e){tone(f,d,t,v,0,n,.5);tone(f*2.76,d*.4,'sine',v*.3,0,n,.5);tone(f*5.4,d*.2,'sine',v*.15,0,n,.5)}
else if(e&&e<f&&d<.2){nz(n,f*3,.7,v*5,.04);tone(f,d,'sine',v*2,e,n)}
else tone(f,d,t,v,e,n,.2)}catch(x){}}
function pluck(f){if(mute)return;try{A();const r=ac.sampleRate,N=r*1.6|0,p=Math.round(r/f),b=ac.createBuffer(1,N,r),d=b.getChannelData(0);for(let i=0;i<p;i++)d[i]=R()*2-1;for(let i=p;i<N;i++)d[i]=(d[i-p]+d[i-p+1])*.4985;
const s=ac.createBufferSource(),g=ac.createGain(),w=ac.createGain();s.buffer=b;g.gain.value=.3;w.gain.value=.3;s.connect(g);g.connect(mb);g.connect(w);w.connect(rv);s.start()}catch(x){}}
function metal(v){if(mute)return;try{A();const n=ac.currentTime;nz(n,4500,2,v*6,.02);[2300,3700,5600].forEach((f,i)=>tone(f,.13-i*.03,'sine',v*(1-i*.3),0,n,.15))}catch(x){}}
function scr(v,fr=2200){const t=performance.now();if(mute||t-sl<35)return;sl=t;try{A();nz(ac.currentTime,fr,.7,Math.min(.4,v*.012),.07)}catch(x){}}
function swp(el,cls,fn){let d,l;const h=e=>{const t=document.elementFromPoint(e.clientX,e.clientY);if(t&&t.classList.contains(cls)&&t!==l){l=t;fn(t);burst(e.clientX,e.clientY,7,cur*37);ep(.06);cbn()}};el.onpointerdown=e=>{d=1;l=0;h(e)};el.onpointermove=e=>{d&&h(e)};el.onpointerup=el.onpointercancel=()=>{d=0;l=0}}
function G(s,w,h,cls,fn,mk){const W=s.clientWidth-32,H=s.clientHeight-32,c=Math.max(1,(W+10)/(w+10)|0),r=Math.max(1,(H+10)/(h+10)|0),g=div('g');g.style.cssText=`grid-template-columns:repeat(${c},${w}px);grid-auto-rows:${h}px`;for(let i=0;i<c*r;i++){const e=div(cls);mk&&mk(e,i,c);g.append(e)}swp(g,cls,fn);s.append(g);return g}
function C(s,o){const c=document.createElement('canvas'),g=c.getContext('2d'),p={x:0,y:0,px:0,py:0,d:0},S={g,p,t:0,dt:.016,da:0,dtm:.016,w:s.clientWidth,h:s.clientHeight},k=Math.min(2,devicePixelRatio||1);
c.width=S.w*k;c.height=S.h*k;g.setTransform(k,0,0,k,0,0);s.append(c);o.init&&o.init(S);
const ang=()=>Math.atan2(p.y-S.h/2,p.x-S.w/2),pt=e=>{const r=c.getBoundingClientRect();p.px=p.x;p.py=p.y;p.x=e.clientX-r.left;p.y=e.clientY-r.top};
let la,lt,id,dd,l=performance.now();
c.onpointerdown=e=>{c.setPointerCapture(e.pointerId);pt(e);p.px=p.x;p.py=p.y;p.d=1;la=ang();lt=performance.now();o.down&&o.down(S)};
c.onpointermove=e=>{pt(e);if(p.d){const n=ang(),t=performance.now();S.da=n-la;S.da-=Math.round(S.da/PI2)*PI2;S.dtm=Math.max(.008,(t-lt)/1000);la=n;lt=t}o.move&&o.move(S)};
c.onpointerup=c.onpointercancel=()=>{p.d=0;o.up&&o.up(S)};
const f=t=>{S.dt=Math.min(.05,Math.max(.001,(t-l)/1000));l=t;S.t+=S.dt;o.draw&&o.draw(S);dd||(id=requestAnimationFrame(f))};
id=requestAnimationFrame(f);return()=>{dd=1;cancelAnimationFrame(id)}}
function mv(S,o){if(S.p.d){o.a+=S.da;o.w=Math.max(-40,Math.min(40,S.da/S.dtm))}}
function sp(S,o,f){if(S.p.d)o.w*=Math.pow(.02,S.dt);else{o.a+=o.w*S.dt;o.w*=Math.pow(.5,S.dt*f)}}
function tk(o,n,fn){const q=Math.floor(o.a/(PI2/n));if(q!=o.k){o.k=q;fn()}}

// 1-6 grid and bead tools
function bubbles(s){const g=G(s,52,52,'bub',b=>{if(b.p)return;b.p=1;b.classList.add('pop');snd((250+R()*500)*cmb(),.05,'triangle',.12);vib(8);if(!g.querySelector('.bub:not(.pop)')){burst(innerWidth/2,innerHeight*.4,40,R()*360,450);arp();setTimeout(()=>md==1&&cur==0&&go(0),1100)}})}
function popit(s){G(s,52,52,'dot',d=>{d.classList.toggle('in');snd(d.classList.contains('in')?160:300,.08,'triangle',.16);vib(6)},(d,i,c)=>d.style.setProperty('--c',`hsl(${(i/c|0)*38+8},80%,62%)`))}
function clicker(s){const w=div('ck'),n=div('cn'),b=div('big');let c=0;n.textContent=0;b.onpointerdown=()=>{b.classList.add('dn');n.textContent=++c;n.classList.remove('pm');void n.offsetWidth;n.classList.add('pm');if(c%10==0){burst(innerWidth/2,innerHeight*.4,28,R()*360,380);snd(880,.4,'sine',.14)}snd(1100,.03,'square',.05);snd(260,.07,'triangle',.12);vib(10)};b.onpointerup=b.onpointerleave=b.onpointercancel=()=>b.classList.remove('dn');w.append(n,b);s.append(w)}
function switches(s){G(s,84,44,'sw',e=>{e.classList.toggle('on');snd(e.classList.contains('on')?1300:900,.03,'square',.06);vib(5)})}
function keys(s){G(s,50,50,'key',k=>{k.classList.add('dn');setTimeout(()=>k.classList.remove('dn'),110);snd(1800,.02,'square',.05);snd(300,.05,'triangle',.08);vib(6)},(k,i)=>{k.textContent=String.fromCharCode(65+i%26);k.style.setProperty('--c',`hsl(${225+i*7%80},45%,50%)`)})}
function beads(s){const w=div('bd');for(let r=0;r<7;r++){const o=div('rw');for(let i=0;i<9;i++){const b=div('b1');b.i=i;b.style.left=i*32+'px';b.style.background=`hsl(${r*50+i*8},75%,66%)`;o.append(b)}w.append(o)}
swp(w,'b1',b=>{b.on=!b.on;b.style.left=b.on?`calc(100% - ${(9-b.i)*32}px)`:b.i*32+'px';snd(700+R()*300,.03,'triangle',.1);vib(4)});s.append(w)}

// 7-9 rotating tools
function spinner(s){const o={a:0,w:0,k:0};let hum,hg,tm=0,tp=0,lv=0;
const c=C(s,{move:S=>mv(S,o),
down(){if(!hum&&!mute)try{A();hum=ac.createOscillator();hg=ac.createGain();const f=ac.createBiquadFilter();hum.type='sawtooth';f.type='lowpass';f.frequency.value=700;hg.gain.value=0;hum.connect(f);f.connect(hg);hg.connect(mb);hum.start()}catch(x){hum=0}},
draw(S){const g=S.g,u=Math.min(S.w,S.h)/380;sp(S,o,.5);const aw=Math.abs(o.w),v=Math.min(1,aw/30),hue=260+v*110;
tk(o,3,()=>{snd(1000,.02,'square',.03);v>.3&&vib(3)});
if(hum){const t=ac.currentTime;hum.frequency.setTargetAtTime(50+aw*9,t,.05);hg.gain.setTargetAtTime(mute?0:v*.07,t,.05)}
const L=aw/10|0;if(L>lv){bx(S.w/2,S.h/2,18,hue,320);snd(520+L*160,.5,'sine',.14);vib(18)}lv=L;
if(aw>10&&(tm-=S.dt)<0){tm=.05;for(let i=1;i<4;i++){const th=o.a+i*PI2/3;bx(S.w/2+110*u*Math.sin(th),S.h/2-110*u*Math.cos(th),2,30+v*30,150,0)}}
g.clearRect(0,0,S.w,S.h);g.save();g.translate(S.w/2,S.h/2);g.scale(u,u);
if(v>.05){const q=g.createRadialGradient(0,0,30,0,0,230);q.addColorStop(0,`hsla(${hue},90%,60%,${v*.4})`);q.addColorStop(1,`hsla(${hue},90%,60%,0)`);ci(g,0,0,230,q);g.strokeStyle=`hsl(${160-v*160},85%,60%)`;g.lineWidth=6;g.lineCap='round';g.beginPath();g.arc(0,0,190,-Math.PI/2,-Math.PI/2+v*PI2);g.stroke()}
const arms=(a,al,sh)=>{g.save();g.globalAlpha=al;g.rotate(a);g.lineCap='round';g.lineWidth=84;g.shadowBlur=sh;for(let i=0;i<3;i++){g.rotate(PI2/3);g.strokeStyle=g.shadowColor=`hsl(${hue+i*35},75%,62%)`;g.beginPath();g.moveTo(0,0);g.lineTo(0,-110);g.stroke()}g.restore()},
d=Math.sign(o.w)*Math.min(.35,aw*.012);
for(let k=5;k>0;k--)arms(o.a-d*k,v*.16*(1-k/6),0);
arms(o.a,1,v*28);
g.save();g.rotate(o.a);for(let i=0;i<3;i++){g.rotate(PI2/3);ci(g,0,-110,26,'#000')}g.restore();
ci(g,0,0,40,'#e9e7ff');ci(g,0,0,16,'#000');g.restore();
const rp=Math.round(aw*60/PI2);tp=Math.max(tp,rp);g.textAlign='center';g.fillStyle='#ffffffcc';g.font='600 22px system-ui,sans-serif';g.fillText(rp.toLocaleString()+' rpm',S.w/2,S.h*.09);g.fillStyle='#ffffff88';g.font='13px system-ui,sans-serif';g.fillText('top '+tp.toLocaleString(),S.w/2,S.h*.09+20)}});
return()=>{c();try{hum&&hum.stop()}catch(x){}}}



function dial(s)# bbj
hyugugu
