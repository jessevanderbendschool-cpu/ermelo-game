<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Evinas Grevas: Leven in Ermelo — Officiële 3D Trailer</title>
<style>
  *{box-sizing:border-box;user-select:none}
  html,body{margin:0;padding:0;width:100%;height:100%;overflow:hidden;background:#000;font-family:'Segoe UI',Tahoma,sans-serif;color:#fff}
  #gameCanvas{display:block;width:100%;height:100%}
  .bar{position:fixed;left:0;right:0;height:68px;background:rgba(0,0,0,.92);z-index:20;display:flex;align-items:center;justify-content:space-between;padding:0 22px}
  .top{top:0;border-bottom:1px solid rgba(255,209,102,.35)}
  .bot{bottom:0;border-top:1px solid rgba(255,209,102,.35);justify-content:center;text-align:center}
  .brand{font-weight:900;color:#ffd166;font-size:14px;letter-spacing:.6px;display:flex;align-items:center;gap:10px}
  .lt{display:inline-flex;flex-direction:column;width:22px;height:14px;border-radius:2px;overflow:hidden;border:1px solid rgba(255,255,255,.4)}
  .lt span{flex:1}
  #tTitle{font-size:21px;font-weight:900;color:#ffd166;letter-spacing:1px;text-transform:uppercase}
  #tSub{font-size:13.5px;color:#e2e8f0;margin-top:2px}
  .btns{display:flex;gap:8px;flex-wrap:wrap}
  .btn{background:#ffd166;color:#111827;border:none;border-radius:8px;padding:7px 13px;font-weight:800;font-size:12px;cursor:pointer}
  .btn-blue{background:#38bdf8;color:#082f49}.btn-red{background:#dc2626;color:#fff}.btn-green{background:#22c55e;color:#052e16}
  #dlg{position:fixed;top:84px;left:50%;transform:translateX(-50%);z-index:25;max-width:600px;width:90%;background:rgba(15,23,42,.92);border-left:5px solid #ffd166;border-radius:8px;padding:10px 15px;display:none}
  #dlgS{font-weight:800;color:#ffd166;font-size:13.5px;margin-bottom:2px}#dlgT{font-size:13.5px;color:#f1f5f9}
</style>
</head>
<body>
<canvas id="gameCanvas"></canvas>
<div class="bar top">
  <div class="brand"><div class="lt"><span style="background:#ffb81c"></span><span style="background:#046a38"></span><span style="background:#be3a34"></span></div>🎬 OFFICIËLE TRAILER — EVINAS IN ERMELO</div>
  <div class="btns">
    <button class="btn btn-blue" id="soundBtn">🔊 Klik voor Geluid &amp; Stemmen</button>
    <button class="btn" id="replayBtn">🔄 Opnieuw</button>
    <button class="btn btn-red" id="recBtn">🎥 Neem Video op (.webm)</button>
  </div>
</div>
<div class="bar bot"><div><div id="tTitle">EVINAS GREVAS: LEVEN IN ERMELO</div><div id="tSub">Trailer wordt gestart...</div></div></div>
<div id="dlg"><div id="dlgS"></div><div id="dlgT"></div></div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>if(typeof THREE==='undefined')document.write('<scr'+'ipt src="https://cdn.jsdelivr.net/npm/three@0.128.0/build/three.min.js"><\/scr'+'ipt>');</script>
<script>
(function(){
'use strict';
const $=id=>document.getElementById(id);
if(typeof THREE==='undefined'){$('tSub').textContent='Three.js kon niet geladen worden (controleer internet).';return;}

// AUDIO + VOICES
let audioCtx=null, soundOn=false, cachedVoices=[];
function refreshVoices(){if('speechSynthesis'in window)cachedVoices=speechSynthesis.getVoices()||[];}
if('speechSynthesis'in window){refreshVoices();speechSynthesis.onvoiceschanged=refreshVoices;}
function pickVoice(lang,male=true){
  if(!cachedVoices.length)refreshVoices();
  const b=lang.toLowerCase().split('-')[0];
  let p=cachedVoices.filter(v=>v.lang.toLowerCase()===lang.toLowerCase());
  if(!p.length)p=cachedVoices.filter(v=>v.lang.toLowerCase().startsWith(b));
  if(!p.length&&b==='en')p=cachedVoices.filter(v=>v.lang.toLowerCase().startsWith('en'));
  if(!p.length)return null;
  const h=male?['male','daniel','george','ryan','adam','krzysztof','marek','maarten','frank','david']:['female','paulina','zofia','libby','fenna'];
  return p.find(v=>h.some(x=>v.name.toLowerCase().includes(x)))||p[0];
}
function enableSound(){
  if(!audioCtx)audioCtx=new(window.AudioContext||window.webkitAudioContext)();
  if(audioCtx.state==='suspended')audioCtx.resume();
  soundOn=true; $('soundBtn').textContent='🔊 Geluid: AAN'; $('soundBtn').className='btn btn-green';
}
$('soundBtn').onclick=()=>{if(!soundOn)enableSound();else{soundOn=false;$('soundBtn').textContent='🔇 Geluid: UIT';$('soundBtn').className='btn btn-blue';}};
window.addEventListener('pointerdown',()=>{if(!soundOn)enableSound();},{once:true});

function playTone(f,dur,type='sine',vol=.07,del=0){
  if(!audioCtx||!soundOn)return;
  const n=audioCtx.currentTime+del,o=audioCtx.createOscillator(),g=audioCtx.createGain();
  o.type=type; o.frequency.setValueAtTime(f,n); g.gain.setValueAtTime(.001,n); g.gain.linearRampToValueAtTime(vol,n+.02); g.gain.exponentialRampToValueAtTime(.001,n+dur);
  o.connect(g); g.connect(audioCtx.destination); o.start(n); o.stop(n+dur+.02);
}
function speakLine(sp,txt,p=.8,lang='nl-NL',male=true){
  $('dlgS').textContent=sp; $('dlgT').textContent=txt; $('dlg').style.display='block';
  clearTimeout(window._dt); window._dt=setTimeout(()=>{$('dlg').style.display='none';},4500);
  if(soundOn&&'speechSynthesis'in window){try{speechSynthesis.cancel();const u=new SpeechSynthesisUtterance(txt);const v=pickVoice(lang,male);if(v)u.voice=v;u.lang=v?v.lang:(lang==='en-JM'?'en-GB':lang);u.rate=lang.startsWith('en')?.85:1;u.pitch=p;speechSynthesis.speak(u);}catch(e){}}
}

// THREE.JS SCENE
const canvas=$('gameCanvas'), renderer=new THREE.WebGLRenderer({canvas,antialias:true});
renderer.setSize(innerWidth,innerHeight); renderer.setPixelRatio(Math.min(devicePixelRatio,2)); renderer.shadowMap.enabled=true;
const scene=new THREE.Scene(); scene.background=new THREE.Color(0x8ecae6); scene.fog=new THREE.FogExp2(0x9bd1e8,.0065);
const camera=new THREE.PerspectiveCamera(70,innerWidth/innerHeight,.1,220);
scene.add(new THREE.HemisphereLight(0xfff5e4,0x3f4a3c,.78));
const sun=new THREE.DirectionalLight(0xfff0d4,.95); sun.position.set(28,48,24); sun.castShadow=true; sun.shadow.mapSize.set(2048,2048); sun.shadow.camera.left=-55; sun.shadow.camera.right=55; sun.shadow.camera.top=55; sun.shadow.camera.bottom=-68; sun.shadow.camera.far=160; scene.add(sun);

const M=(c,r=.85)=>new THREE.MeshStandardMaterial({color:c,roughness:r});
const B=(w,h,d,m,x=0,y=0,z=0)=>{const o=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),m);o.position.set(x,y,z);return o;};
function mkTex(w,h,fn,rx=1,ry=1){const c=document.createElement('canvas');c.width=w;c.height=h;fn(c.getContext('2d'));const t=new THREE.CanvasTexture(c);if(rx>1||ry>1){t.wrapS=t.wrapT=THREE.RepeatWrapping;t.repeat.set(rx,ry);}return t;}
const mkBrick=(R,G,B)=>mkTex(256,256,ctx=>{ctx.fillStyle='#c5bfb5';ctx.fillRect(0,0,256,256);for(let r=0;r<12;r++){const o=(r%2)*21;for(let c=-1;c<=6;c++){const v=Math.floor(Math.random()*28-14);ctx.fillStyle=`rgb(${R+v},${G+Math.floor(v*.6)},${B+Math.floor(v*.4)})`;ctx.fillRect(c*42.6+o+2,r*21.3+2,38.6,17.8);}}},2.5,1.8);
const cobbleTex=mkTex(256,256,ctx=>{ctx.fillStyle='#5a5f66';ctx.fillRect(0,0,256,256);for(let y=0;y<256;y+=16){const o=((y/16)%2)*12;for(let x=-12;x<256;x+=24){const g=105+Math.floor(Math.random()*35);ctx.fillStyle=`rgb(${g},${g-4},${g-8})`;ctx.fillRect(x+o+1.5,y+1.5,21,13);}}},22,28);
const sandTex=mkTex(256,256,ctx=>{ctx.fillStyle='#e7cf8e';ctx.fillRect(0,0,256,256);for(let i=0;i<2600;i++){const v=Math.floor(Math.random()*28-14);ctx.fillStyle=`rgb(${231+v},${207+v},${142+Math.floor(v*.7)})`;ctx.fillRect(Math.random()*256,Math.random()*256,2.2,2.2);}},16,4);
const woodTex=mkTex(256,256,ctx=>{ctx.fillStyle='#8d5b34';ctx.fillRect(0,0,256,256);ctx.strokeStyle='#704422';ctx.lineWidth=2;for(let y=0;y<256;y+=32){ctx.beginPath();ctx.moveTo(0,y);ctx.lineTo(256,y);ctx.stroke();}});
const roofTex=mkTex(128,128,ctx=>{ctx.fillStyle='#3c312e';ctx.fillRect(0,0,128,128);for(let y=0;y<128;y+=16)for(let x=0;x<128;x+=16){const s=45+Math.floor(Math.random()*22);ctx.fillStyle=`rgb(${s+18},${s},${s-4})`;ctx.fillRect(x+1,y+1,14,14);}},6,4);
const mkSign=(t,s,bg='#1e293b',fg='#ffd166')=>mkTex(512,140,ctx=>{ctx.fillStyle=bg;ctx.fillRect(0,0,512,140);ctx.strokeStyle=fg;ctx.lineWidth=8;ctx.strokeRect(6,6,500,128);ctx.fillStyle=fg;ctx.font='bold 35px sans-serif';ctx.textAlign='center';ctx.fillText(t,256,64);ctx.fillStyle='#fff';ctx.font='19px sans-serif';ctx.fillText(s,256,106);});
const dartTex=mkTex(256,256,ctx=>{ctx.fillStyle='#111827';ctx.beginPath();ctx.arc(128,128,124,0,Math.PI*2);ctx.fill();for(let i=0;i<20;i++){const a1=(i/20)*Math.PI*2-Math.PI/20,a2=((i+1)/20)*Math.PI*2-Math.PI/20;ctx.fillStyle=i%2===0?'#111827':'#f5f0dc';ctx.beginPath();ctx.moveTo(128,128);ctx.arc(128,128,104,a1,a2);ctx.closePath();ctx.fill();ctx.fillStyle=i%2===0?'#dc2626':'#16a34a';ctx.beginPath();ctx.arc(128,128,104,a1,a2);ctx.arc(128,128,94,a2,a1,true);ctx.fill();ctx.beginPath();ctx.arc(128,128,62,a1,a2);ctx.arc(128,128,52,a2,a1,true);ctx.fill();}ctx.fillStyle='#16a34a';ctx.beginPath();ctx.arc(128,128,16,0,Math.PI*2);ctx.fill();ctx.fillStyle='#dc2626';ctx.beginPath();ctx.arc(128,128,7,0,Math.PI*2);ctx.fill();});

const mRed=new THREE.MeshStandardMaterial({map:mkBrick(152,66,46)}), mBr=new THREE.MeshStandardMaterial({map:mkBrick(118,72,54)}), mDk=new THREE.MeshStandardMaterial({map:mkBrick(102,58,52)}), mCh=new THREE.MeshStandardMaterial({map:mkBrick(168,42,36)});
const mPl=M(0xebe4d8), mWd=new THREE.MeshStandardMaterial({map:woodTex}), mRf=new THREE.MeshStandardMaterial({map:roofTex}), mKz=M(0xf8fafc,.6), mGl=new THREE.MeshStandardMaterial({color:0x99d9ff,transparent:true,opacity:.36});
function addBox(x1,z1,x2,z2,y1,y2,mat){const a=Math.min(x1,x2),b=Math.max(x1,x2),c=Math.min(z1,z2),d=Math.max(z1,z2),m=B(b-a,y2-y1,d-c,mat,(a+b)/2,y1+(y2-y1)/2,(c+d)/2);m.castShadow=m.receiveShadow=true;scene.add(m);return m;}
function addWin(x1,z1,x2,z2,ws,we,h,wb,wt,m,s='z',yb=0){
  if(s==='z'){addBox(x1,z1,ws,z2,yb,h,m);addBox(we,z1,x2,z2,yb,h,m);addBox(ws,z1,we,z2,yb,wb,m);addBox(ws,z1,we,z2,wt,h,m);const zm=(z1+z2)/2;addBox(ws,zm-.14,we,zm+.14,wb,wb+.08,mKz);addBox(ws+.05,zm-.03,we-.05,zm+.03,wb+.06,wt-.06,mGl);}
  else{addBox(x1,z1,x2,ws,yb,h,m);addBox(x1,we,x2,z2,yb,h,m);addBox(x1,ws,x2,we,yb,wb,m);addBox(x1,ws,x2,we,wt,h,m);const xm=(x1+x2)/2;addBox(xm-.14,ws,xm+.14,we,wb,wb+.08,mKz);addBox(xm-.03,ws+.05,xm+.03,we-.05,wb+.06,wt-.06,mGl);}
}
const addSign=(x,y,z,ry,t,s,bg,fg,w=4.4,h=1.15)=>{const m=new THREE.Mesh(new THREE.PlaneGeometry(w,h),new THREE.MeshBasicMaterial({map:mkSign(t,s,bg,fg)}));m.position.set(x,y,z);m.rotation.y=ry;scene.add(m);};
const addRoof=(cx,cz,w,d,yb,h=2.6,m=mRf)=>{const s=new THREE.Shape();s.moveTo(-w/2,0);s.lineTo(w/2,0);s.lineTo(0,h);s.closePath();const o=new THREE.Mesh(new THREE.ExtrudeGeometry(s,{depth:d,bevelEnabled:false}),m);o.position.set(cx,yb,cz-d/2);o.castShadow=true;scene.add(o);};

// GROUND & WORLD
const ground=new THREE.Mesh(new THREE.PlaneGeometry(130,175),new THREE.MeshStandardMaterial({map:cobbleTex})); ground.rotation.x=-Math.PI/2; ground.position.z=16; ground.receiveShadow=true; scene.add(ground);
addBox(-46,-46,46,-45,0,3.5,mDk); addBox(-46,78,46,79,0,3.5,mDk); addBox(-46,-45,-45,78,0,3.5,mDk); addBox(45,-45,46,78,0,3.5,mDk);

// FOUNTAIN & SQUARE
const stM=M(0x9aa0a6); [[3.4,3.7,.75,0,.375],[.48,.68,2.2,0,1.5],[1.5,.7,.45,0,2.2],[.22,.32,.9,0,2.75]].forEach(([a,b,h,x,y])=>{const c=new THREE.Mesh(new THREE.CylinderGeometry(a,b,h,18),stM);c.position.set(x,y,0);scene.add(c);});
const fW=new THREE.Mesh(new THREE.CylinderGeometry(3.05,3.05,.12,24),new THREE.MeshStandardMaterial({color:0x38bdf8,transparent:true,opacity:.74}));fW.position.y=.68;scene.add(fW);
const fDrops=[], dG=new THREE.SphereGeometry(.075,6,6), dM=new THREE.MeshBasicMaterial({color:0xbae6fd});
for(let i=0;i<40;i++){const m=new THREE.Mesh(dG,dM),a=Math.random()*Math.PI*2,s=.8+Math.random()*1.4;m.userData={vx:Math.cos(a)*s,vz:Math.sin(a)*s,vy:2.2+Math.random()*1.8,phase:Math.random()*2};m.position.set(0,3.2,0);scene.add(m);fDrops.push(m);}
[[-7,-7,Math.PI/4],[7,-7,-Math.PI/4],[-7,7,3*Math.PI/4],[7,7,-3*Math.PI/4]].forEach(([x,z,r])=>{const g=new THREE.Group();g.add(B(2.2,.14,.65,mWd,0,.48,0),B(2.2,.55,.12,mWd,0,.8,-.26));g.position.set(x,0,z);g.rotation.y=r;scene.add(g);});
[[-15.5,-15.5],[15.5,-15.5],[-15.5,15.5],[8.2,16.5]].forEach(([x,z])=>{const t=new THREE.Mesh(new THREE.CylinderGeometry(.25,.35,2.6,8),M(0x5c3a21)),l=new THREE.Mesh(new THREE.DodecahedronGeometry(1.75,1),M(0x2d6a4f));t.position.set(x,1.3,z);l.position.set(x,3.6,z);scene.add(t,l);});
addSign(0,2.4,-22.5,0,"WELKOM IN ERMELO","Dorpsplein Ermelo","#0f172a","#38bdf8",4.2,1);

// EVINAS HUIS + 2E VERDIEPING (POOLSE BOVENBUREN)
{
  const H=4.2,H2=7.5; addBox(-12,-30,-6,-24,0,.08,mWd); addBox(-22,-37,-6,-30,0,.08,mWd);
  addBox(-12,-30,-10.3,-23.8,0,H,mRed); addBox(-7.7,-30,-5.8,-23.8,0,H,mRed); addBox(-10.3,-24.2,-7.7,-23.8,2.8,H,mRed);
  addWin(-6.2,-37.2,-5.8,-23.8,-35,-31.8,H,1,2.6,mRed,'x'); addBox(-22.2,-37.2,-5.8,-36.8,0,H2,mRed);
  addWin(-22.2,-37.2,-21.8,-29.8,-35.2,-32.2,H,1.1,2.5,mRed,'x'); addWin(-22.2,-30.2,-11.8,-29.8,-18.8,-14.8,H,1,2.6,mRed,'z'); addBox(-12.2,-30.2,-11.8,-23.8,0,H2,mRed);
  addWin(-12.2,-24.2,-5.8,-23.8,-10.8,-7.2,H2,5,6.6,mRed,'z',H+.25); addBox(-6.2,-37.2,-5.8,-23.8,H+.25,H2,mRed); addBox(-22.2,-37.2,-21.8,-29.8,H+.25,H2,mRed);
  addBox(-11.6,-24,-6.4,-22.4,H+.15,H+.3,M(0x475569)); addBox(-11.6,-22.5,-6.4,-22.4,H+.3,H+1.15,M(0x1e293b));
  addRoof(-9,-27,6.6,6.4,H2,2); addRoof(-14,-33.5,16.6,7.6,H2,2.4);
  addSign(-9,3.4,-23.7,0,"HUIS VAN EVINAS","Boven: Poolse Bovenburen","#1e293b","#ffb81c",3.8,.9);
  addSign(-9,6.9,-23.7,0,"POLSKA PIĘTRO 🇵🇱","Marek & Kasia","#991b1b","#ffffff",3.4,.7);
}
// AFHAALCHINEES, FABRIEK+TABAK, COFFEESHOP, BRUINE KROEG, DORPSHUIS, VAKGARAGE
{
  const H=4.2; addBox(-39,-37,-25,-24,0,.08,mWd); addRoof(-32,-30.5,14.8,13.8,H+.25,2.5,M(0x991b1b));
  addWin(-39.2,-24.2,-33.5,-23.8,-38,-34.5,H,.9,2.8,mCh,'z'); addWin(-30.5,-24.2,-24.8,-23.8,-29.5,-26,H,.9,2.8,mCh,'z'); addBox(-33.5,-24.2,-30.5,-23.8,2.9,H,mCh);
  addBox(-39.2,-37.2,-38.8,-23.8,0,H,mCh); addBox(-25.2,-37.2,-24.8,-23.8,0,H,mCh); addBox(-39.2,-37.2,-24.8,-36.8,0,H,mCh);
  addSign(-32,3.55,-23.65,0,"AFHAALCHINEES GOUDEN DRAAK","Ling Ling — Fu Yhang Hai, Nasi, Bami & Saté","#7f1d1d","#facc15",5.6,1.1);
  [-34.2,-29.8].forEach(lx=>{const l=new THREE.Mesh(new THREE.SphereGeometry(.28,10,10),new THREE.MeshBasicMaterial({color:0xef4444}));l.position.set(lx,2.6,-23.2);scene.add(l);});
  addBox(-36.5,-33.4,-27.5,-32.2,.08,1.05,M(0x991b1b)); addBox(-36.6,-33.5,-27.4,-32.1,1.05,1.13,M(0xfacc15));
}
const beltCigs=[];
{
  const H=4.8; addBox(4,-38,22,-24,0,.08,M(0x475569)); addRoof(13,-31,18.6,14.6,H+.25,2.8);
  addWin(3.8,-24.2,11.4,-23.8,5,10.2,H,.7,3.3,mDk,'z'); addWin(14.6,-24.2,22.2,-23.8,15.8,21,H,.7,3.3,mDk,'z'); addBox(11.4,-24.2,14.6,-23.8,3,H,mDk);
  addBox(3.8,-38.2,4.2,-23.8,0,H,mDk); addBox(21.8,-38.2,22.2,-23.8,0,H,mDk); addBox(3.8,-38.2,22.2,-37.8,0,H,mDk);
  addSign(13,3.9,-23.7,0,"FABRIEK & TABAKSWINKEL","Grevas Tobacco — Sloffen & Tabak","#111827","#f59e0b",5.6,1.1);
  addBox(11,-32.2,20.5,-31.2,.78,.96,M(0x111827));
  for(let i=0;i<14;i++){const cg=new THREE.Group(),w=new THREE.Mesh(new THREE.CylinderGeometry(.03,.03,.28,8),M(0xf8fafc)),f=new THREE.Mesh(new THREE.CylinderGeometry(.031,.031,.09,8),M(0xd97706));w.rotation.x=f.rotation.x=Math.PI/2;f.position.z=.18;cg.add(w,f);cg.position.set(11.2+i*.65,1,-31.7);scene.add(cg);beltCigs.push({mesh:cg,offset:i/14});}
  addBox(17.2,-27.4,21.4,-25.8,0,1.05,mWd); addSign(19.3,2.5,-24.6,0,"TABAKSWINKEL","Tabak, Shag & Peuken","#78350f","#fde047",3.2,.7);
}
{
  const H=4.3; addBox(24,-14,38,6,0,.08,mWd); addRoof(31,-4,14.6,20.6,H+.25,2.5);
  addWin(23.8,-14.2,24.2,-5.5,-12.2,-7.2,H,1,2.8,mRed,'x'); addWin(23.8,-2.5,24.2,6.2,-.5,4.5,H,1,2.8,mRed,'x'); addBox(23.8,-5.5,24.2,-2.5,2.8,H,mRed);
  addBox(23.8,-14.2,38.2,-13.8,0,H,mRed); addBox(23.8,5.8,38.2,6.2,0,H,mRed); addBox(37.8,-14.2,38.2,6.2,0,H,mRed);
  addSign(23.6,3.4,-4,-Math.PI/2,"COFFEESHOP","De Groene Veluwe - Plantjes & Lampen","#052e16","#4ade80",4.6,1.1);
  [[26,4.6],[28,4.6],[30,4.6],[32,4.6]].forEach(([px,pz])=>{const pg=new THREE.Group();pg.add(new THREE.Mesh(new THREE.CylinderGeometry(.28,.2,.36,8),M(0x9a3412)).translateY(.18),new THREE.Mesh(new THREE.DodecahedronGeometry(.35,0),M(0x22c55e)).translateY(.85));pg.position.set(px,0,pz);scene.add(pg);});
  scene.add(new THREE.PointLight(0xff66cc,1.4,12).translateX(30).translateY(2.8).translateZ(3.5));
}
{
  const H=4.4; addBox(-38,-14,-24,6,0,.08,M(0x3b2110)); addRoof(-31,-4,14.6,20.6,H+.25,2.5);
  addWin(-24.2,-14.2,-23.8,-5.5,-12.2,-7.2,H,.85,2.9,mBr,'x'); addWin(-24.2,-2.5,-23.8,6.2,-.5,4.5,H,.85,2.9,mBr,'x'); addBox(-24.2,-5.5,-23.8,-2.5,2.8,H,mBr);
  addBox(-38.2,-14.2,-23.8,-13.8,0,H,mBr); addBox(-38.2,5.8,-23.8,6.2,0,H,mBr); addBox(-38.2,-14.2,-37.8,6.2,0,H,mBr);
  addSign(-23.6,3.4,-4,Math.PI/2,"BRUINE KROEG 'T DORP","André Hazes Live • Jermaine Darts","#451a03","#fde047",5.2,1.15);
  scene.add(new THREE.PointLight(0xffaa44,1.6,16).translateX(-31).translateY(3.4).translateZ(-4));
  addBox(-34.2,-12.6,-33,-5.2,0,1.08,mWd); addBox(-37.4,-3.4,-33.6,1.2,0,.45,M(0x3b2110));
  const db=new THREE.Mesh(new THREE.CylinderGeometry(.48,.48,.06,24),new THREE.MeshStandardMaterial({map:dartTex}));db.rotation.x=Math.PI/2;db.position.set(-31.5,1.85,5.72);scene.add(db);
}
{
  const H=4; addBox(-22,24,-6,36,0,.08,mWd); addRoof(-14,30,16.6,12.6,H+.25,2.4);
  addWin(-22.2,23.8,-15.4,24.2,-20.5,-17,H,1,2.6,mRed,'z'); addWin(-12.6,23.8,-5.8,24.2,-11,-7.5,H,1,2.6,mRed,'z'); addBox(-15.4,23.8,-12.6,24.2,2.8,H,mRed);
  addBox(-22.2,23.8,-21.8,36.2,0,H,mRed); addBox(-6.2,23.8,-5.8,36.2,0,H,mRed); addBox(-22.2,35.8,-5.8,36.2,0,H,mRed);
  addSign(-14,3.3,23.7,Math.PI,"DORPSHUIS ERMELO","Woonhuis","#1e293b","#e2e8f0",3.6,.85);
}
function mkCar(col){const g=new THREE.Group(),p=new THREE.MeshStandardMaterial({color:col,metalness:.45,roughness:.25}),tm=M(0x111827);g.add(B(1.9,.62,4.1,p,0,.58,0),B(1.66,.58,2.05,p,0,1.15,.1),B(1.68,.45,2.08,M(0x1e293b),.0,1.14,.1));[[-.95,.34,-1.25],[.95,.34,-1.25],[-.95,.34,1.25],[.95,.34,1.25]].forEach(([x,y,z])=>{const t=new THREE.Mesh(new THREE.CylinderGeometry(.34,.34,.24,12),tm);t.rotation.z=Math.PI/2;t.position.set(x,y,z);g.add(t);});return g;}
{
  const H=4.6; addBox(4,24,24,38,0,.08,M(0x334155)); addRoof(14,31,20.6,14.6,H+.25,2.6);
  addWin(3.8,23.8,11.8,24.2,5.2,10.6,H,.45,3.1,mBr,'z'); addWin(16.8,23.8,24.2,24.2,18,22.8,H,.45,3.1,mBr,'z'); addBox(11.8,23.8,16.8,24.2,3.2,H,mBr);
  addBox(3.8,23.8,4.2,38.2,0,H,mBr); addBox(23.8,23.8,24.2,38.2,0,H,mBr); addBox(3.8,37.8,24.2,38.2,0,H,mBr);
  addSign(14,3.9,23.7,Math.PI,"VAKGARAGE VERHEUL","Sem & Willem Verheul","#0f172a","#38bdf8",5.8,1.15);
  const c1=mkCar(0xdc2626);c1.position.set(19.5,0,31.5);c1.rotation.y=Math.PI*.15;scene.add(c1);
  const c2=mkCar(0x2563eb);c2.position.set(9,0,33.8);c2.rotation.y=-Math.PI*.12;scene.add(c2);
}

// STRAND HORST + BEACHBAR COSTA RICA
let foam=null, crFlag=null; const waves=[];
{
  const sM=new THREE.Mesh(new THREE.PlaneGeometry(90,16),new THREE.MeshStandardMaterial({map:sandTex,roughness:.96}));sM.rotation.x=-Math.PI/2;sM.position.set(0,.025,48);scene.add(sM);
  addSign(0,2.5,39.5,Math.PI,"STRAND HORST ERMELO","Bob Marley, Beachbar Costa Rica & Samuel!","#0369a1","#fde047",5.6,1.1);
  const wM=new THREE.Mesh(new THREE.PlaneGeometry(90,24),new THREE.MeshStandardMaterial({color:0x0284c7,transparent:true,opacity:.82}));wM.rotation.x=-Math.PI/2;wM.position.set(0,.045,66.5);scene.add(wM);
  foam=new THREE.Mesh(new THREE.PlaneGeometry(90,.85),new THREE.MeshBasicMaterial({color:0xe0f2fe,transparent:true,opacity:.72}));foam.rotation.x=-Math.PI/2;foam.position.set(0,.06,54.8);scene.add(foam);
  for(let w=0;w<3;w++){const wm=new THREE.Mesh(new THREE.PlaneGeometry(86,.4),new THREE.MeshBasicMaterial({color:0xbae6fd,transparent:true,opacity:.35}));wm.rotation.x=-Math.PI/2;const bz=59+w*4.5;wm.position.set(0,.065,bz);scene.add(wm);waves.push({mesh:wm,baseZ:bz,phase:w*1.4});}
  addBox(-2,51,2,64.2,0,.16,mWd);
  [[-12,46,0xef4444,0x38bdf8],[-5.5,48.5,0xfacc15,0xf43f5e],[7.5,47,0x0ea5e9,0xfde047],[-18,45.5,0x22c55e,0xa855f7]].forEach(([px,pz,uC,tC])=>{const tw=B(1.3,.03,2.3,M(tC),px,.04,pz),pl=new THREE.Mesh(new THREE.CylinderGeometry(.04,.04,2.4,8),M(0xf8fafc)),cn=new THREE.Mesh(new THREE.ConeGeometry(1.55,.65,10),new THREE.MeshStandardMaterial({color:uC,side:THREE.DoubleSide}));tw.rotation.y=.12;pl.position.set(px+.75,1.2,pz-.5);cn.position.set(px+.75,2.35,pz-.5);scene.add(tw,pl,cn);});
  [[-20,43],[22,43],[-28,49],[28,49]].forEach(([px,pz])=>{const tr=new THREE.Mesh(new THREE.CylinderGeometry(.18,.3,4.2,8),M(0x855e42));tr.position.set(px,2.1,pz);tr.rotation.z=.08;scene.add(tr);const lm=new THREE.MeshStandardMaterial({color:0x16a34a,side:THREE.DoubleSide});for(let i=0;i<6;i++){const a=(i/6)*Math.PI*2,f=B(.45,.04,2.1,lm,px-.16+Math.cos(a)*.9,4.1,pz+Math.sin(a)*.9);f.rotation.y=-a+Math.PI/2;f.rotation.x=.35;scene.add(f);}});
  addBox(12,42,18,46,0,.1,mWd); addBox(12.2,43,17.8,44.2,.1,1.12,mWd);
  [[12.2,42.2],[17.8,42.2],[12.2,45.8],[17.8,45.8]].forEach(([px,pz])=>addBox(px-.12,pz-.12,px+.12,pz+.12,.1,3,mWd));
  addRoof(15,44,6.8,4.6,3,1.25,M(0xd9a05b)); addSign(15,2.75,41.65,Math.PI,"BEACHBAR COSTA RICA","Cocktails, Pils & Pura Vida! 🇨🇷","#002b7f","#fde047",4.6,.95);
  const pole=new THREE.Mesh(new THREE.CylinderGeometry(.05,.06,4.8,8),M(0xe2e8f0)); pole.position.set(18.6,2.4,43.8); scene.add(pole);
  crFlag=new THREE.Group(); crFlag.position.set(18.6,4.25,43.8);
  [[0x002b7f,.16,.44],[0xffffff,.16,.28],[0xce1126,.32,.04],[0xffffff,.16,-.20],[0x002b7f,.16,-.36]].forEach(([col,h,oy])=>crFlag.add(B(1.6,h,.04,M(col),.82,oy,0)));
  scene.add(crFlag);
}

// MMA RING
{
  const rx=14,rz=13; addBox(rx-2.8,rz-2.8,rx+2.8,rz+2.8,0,.55,M(0x1e293b)); addBox(rx-2.6,rz-2.6,rx+2.6,rz+2.6,.55,.62,M(0x2563eb));
  [[-2.6,-2.6],[2.6,-2.6],[-2.6,2.6],[2.6,2.6]].forEach(([px,pz])=>{const p=new THREE.Mesh(new THREE.CylinderGeometry(.08,.08,1.6,8),M(0xdc2626));p.position.set(rx+px,1.35,rz+pz);scene.add(p);});
  addSign(rx,2.5,rz-2.7,Math.PI,"MMA BOKSRING","Connor McGregor vs. De Oma!","#7f1d1d","#fde047",3.4,.75);
}

// PERSON BUILDER
function createPerson({ name, shirtColor=0x0284c7, pantsColor=0x1e293b, hairStyle='middenscheiding', hairColor=0x4a3728, beardStyle='geen', glasses=false, skinColor=0xf1c27d, physique='normaal', scale=1, boxingGloves=false, hat=false, rastaHat=false, apron=false, add=true }){
  const g=new THREE.Group(), isDik=physique==='dik', isSix=physique==='sixpack', isMus=physique==='muscles';
  const skM=M(skinColor), shM=isSix?skM:M(shirtColor), pM=M(pantsColor), hM=M(hairColor);
  const tw=isDik?.82:(isMus?.74:.54), td=isDik?.46:(isMus?.36:.28);
  let legL,legR;
  if(isSix){legL=new THREE.Group();legL.add(B(.22,.38,.24,pM,0,.59,0),B(.18,.42,.2,skM,0,.21,0));legL.position.set(-.15,0,0);legR=legL.clone();legR.position.x=.15;}
  else{legL=B(.2,.78,.22,pM,-.15,.39,0);legR=legL.clone();legR.position.x=.15;}
  const torso=B(tw,.74,td,shM,0,1.14,0), armL=B(.18,.65,.18,shM,-(tw/2+.1),1.12,0), armR=armL.clone(); armR.position.x=tw/2+.1;
  const head=B(.36,.38,.36,skM,0,1.72,0), eM=new THREE.MeshBasicMaterial({color:0x111827});
  g.add(legL,legR,torso,armL,armR,head,B(.05,.05,.02,eM,-.08,1.74,.185),B(.05,.05,.02,eM,.08,1.74,.185));
  if(isSix){const mS=M(0xa2662a);g.add(B(.2,.16,.04,mS,-.12,1.36,td/2+.01),B(.2,.16,.04,mS,.12,1.36,td/2+.01),B(tw+.02,.09,td+.02,pM,0,.78,0));for(let r=0;r<3;r++)for(let c=0;c<2;c++)g.add(B(.11,.095,.035,mS,c===0?-.075:.075,1.17-r*.125,td/2+.012));}
  if(apron)g.add(B(tw*.88,.78,.04,M(0xf8fafc),0,.96,td/2+.015));
  if(boxingGloves){const gm=M(0xdc2626),gl=new THREE.Mesh(new THREE.SphereGeometry(.15,8,8),gm);gl.position.set(0,-.35,.12);armL.add(gl);armR.add(gl.clone());}
  if(glasses)g.add(B(.12,.09,.03,M(0x111827),-.085,1.74,.195),B(.12,.09,.03,M(0x111827),.085,1.74,.195));
  if(hat){const b=new THREE.Mesh(new THREE.CylinderGeometry(.32,.32,.04,12),M(0x111827)),t=new THREE.Mesh(new THREE.CylinderGeometry(.2,.22,.16,12),M(0x111827));b.position.y=1.91;t.position.y=2;g.add(b,t);}
  if(rastaHat){[0x007a3d,0xfcd116,0xce1126,0x111827].forEach((c,i)=>{const r=new THREE.Mesh(new THREE.CylinderGeometry(.23-.015*i,.25-.015*i,.075,12),M(c));r.position.set(0,1.93+i*.065,-.02);g.add(r);});}
  if(hairStyle==='middenscheiding'){const tL=B(.18,.11,.39,hM,-.1,1.92,0),tR=B(.18,.11,.39,hM,.1,1.92,0);tL.rotation.z=.14;tR.rotation.z=-.14;g.add(tL,tR,B(.39,.25,.08,hM,0,1.78,-.18));}
  else if(hairStyle==='krullen'){[[0,1.94,0],[-.12,1.92,.08],[.12,1.92,.08],[-.14,1.9,-.08],[.14,1.9,-.08],[0,1.92,-.13],[0,1.95,.1]].forEach(([x,y,z])=>{const c=new THREE.Mesh(new THREE.SphereGeometry(.11,8,8),hM);c.position.set(x,y,z);g.add(c);});}
  else if(hairStyle==='fluffy'){[[0,1.96,.05,.16],[-.13,1.94,.08,.14],[.13,1.94,.08,.14],[0,2.04,.02,.14]].forEach(([x,y,z,r])=>{const c=new THREE.Mesh(new THREE.SphereGeometry(r,8,8),hM);c.position.set(x,y,z);g.add(c);});}
  else if(hairStyle==='dreadlocks'){[[-.21,-.06],[-.2,.08],[.21,-.06],[.2,.08],[-.13,-.21],[0,-.22],[.13,-.21]].forEach(([dx,dz])=>{const dr=new THREE.Mesh(new THREE.CylinderGeometry(.045,.04,.48,7),hM);dr.position.set(dx,1.66,dz);g.add(dr);});}
  else if(hairStyle==='oma_knot'){const bn=new THREE.Mesh(new THREE.SphereGeometry(.13,8,8),hM);bn.position.set(0,1.92,-.22);g.add(B(.38,.12,.38,hM,0,1.91,0),bn);}
  else{g.add(B(.38,.12,.38,hM,0,1.91,0),B(.38,.22,.08,hM,0,1.78,-.17));}
  if(beardStyle==='snor'||beardStyle==='baard')g.add(B(.18,.042,.045,hM,0,1.64,.19));
  if(beardStyle==='baard')g.add(B(.37,.17,.15,hM,0,1.56,.13));
  if(beardStyle==='goatie')g.add(B(.18,.04,.04,hM,0,1.64,.19),B(.14,.09,.05,hM,0,1.54,.185));
  if(name){const sp=new THREE.Sprite(new THREE.SpriteMaterial({map:mkTex(256,64,c=>{c.fillStyle='rgba(0,0,0,.68)';c.fillRect(6,10,244,44);c.fillStyle='#ffd166';c.font='bold 20px sans-serif';c.textAlign='center';c.fillText(name,128,40);})}));sp.position.set(0,2.42,0);sp.scale.set(1.85,.45,1);g.add(sp);}
  g.scale.setScalar(scale); g.userData={legL,legR,armL,armR}; if(add)scene.add(g); return g;
}

// SCOOTER + EVINAS
const scooterGroup=new THREE.Group();
{
  const bM=new THREE.MeshStandardMaterial({color:0xe11d48,metalness:.35}), dM=M(0x111827), cM=new THREE.MeshStandardMaterial({color:0xe2e8f0,metalness:.85});
  scooterGroup.add(B(.55,.14,1.3,dM,0,.28,0),B(.58,.45,.85,bM,0,.52,.35),B(.46,.18,.72,dM,0,.8,.28),B(.52,.85,.24,bM,0,.68,-.58));
  const wf=new THREE.Mesh(new THREE.CylinderGeometry(.24,.24,.16,14),dM);wf.rotation.z=Math.PI/2;wf.position.set(0,.24,-.62);const wr=wf.clone();wr.position.z=.55;
  const hb=new THREE.Mesh(new THREE.CylinderGeometry(.035,.035,.72,8),cM);hb.rotation.z=Math.PI/2;hb.position.set(0,1.3,-.55);
  const hl=new THREE.Mesh(new THREE.SphereGeometry(.11,10,10),new THREE.MeshBasicMaterial({color:0xfef08a}));hl.position.set(0,1.05,-.71);
  scooterGroup.add(wf,wr,hb,hl); scene.add(scooterGroup);
}
const evinas=createPerson({name:'Evinas Grevas',shirtColor:0x0284c7,hairStyle:'middenscheiding',hairColor:0x4a3728,add:false});
evinas.position.set(0,.42,.24); evinas.rotation.y=Math.PI; evinas.userData.legL.rotation.x=-.9; evinas.userData.legR.rotation.x=-.9; evinas.userData.armL.rotation.x=-1.15; evinas.userData.armR.rotation.x=-1.15;
scooterGroup.add(evinas);

// ALLE PERSONAGES IN DE WERELD
const marek=createPerson({name:'Marek (Bovenbuur)',shirtColor:0xdc2626,beardStyle:'snor'}); marek.position.set(-9.9,4.5,-23.1); marek.lookAt(-9.9,0,-15);
const kasia=createPerson({name:'Kasia (Buurvrouw)',shirtColor:0xf8fafc,hairStyle:'oma_knot',hairColor:0xd97706}); kasia.position.set(-8.1,4.5,-23.1); kasia.lookAt(-8.1,0,-15);
const ling=createPerson({name:'Ling Ling (Chinees)',shirtColor:0xdc2626,hairStyle:'oma_knot',hairColor:0x111111,skinColor:0xf4cf9b,apron:true,scale:.96}); ling.position.set(-32,0,-34.4); ling.lookAt(-32,0,-24);
const hazes=createPerson({name:'André Hazes (Live)',shirtColor:0x111827,hairColor:0x2a1e17,beardStyle:'snor',glasses:true,hat:true,physique:'dik'}); hazes.position.set(-35.4,.45,-1.1); hazes.lookAt(-24,.45,-1.1);
const jermaine=createPerson({name:'Jermaine Wattimena',shirtColor:0x991b1b,hairColor:0x111111,beardStyle:'baard',physique:'dik'}); jermaine.position.set(-31.5,0,2.3); jermaine.lookAt(-31.5,0,5.72);
const jDart=new THREE.Mesh(new THREE.CylinderGeometry(.015,.005,.24,8),M(0xfacc15)); jDart.rotation.x=Math.PI/2; scene.add(jDart);
const connor=createPerson({name:'Connor McGregor',shirtColor:0xd2996c,pantsColor:0x16a34a,beardStyle:'baard',physique:'muscles',boxingGloves:true});
const oma=createPerson({name:'Super Oma',shirtColor:0xec4899,pantsColor:0x6b21a8,hairStyle:'oma_knot',hairColor:0xd1d5db,glasses:true,scale:.85,boxingGloves:true});
const bob=createPerson({name:'Bob Marley (Jamaica)',shirtColor:0x15803d,pantsColor:0x111827,hairStyle:'dreadlocks',hairColor:0x141414,beardStyle:'baard',skinColor:0x7c4a2d,rastaHat:true}); bob.position.set(-2.8,0,46.5); bob.lookAt(0,0,55);
{const sc=new THREE.Mesh(new THREE.CylinderGeometry(.034,.016,.28,10),M(0xf6f0dc)),se=new THREE.Mesh(new THREE.SphereGeometry(.034,8,8),new THREE.MeshBasicMaterial({color:0xff4500}));sc.rotation.x=Math.PI/2;se.position.z=.15;const sp=new THREE.Group();sp.add(sc,se);sp.position.set(0,-.32,.22);bob.userData.armR.add(sp);}
const samuelSurf=new THREE.Group(), samuel=createPerson({name:'Samuel (Surfer)',pantsColor:0x0ea5e9,hairStyle:'krullen',hairColor:0x4a2c18,skinColor:0xc68642,physique:'sixpack',add:false});
{const bM=M(0xf8fafc),bn=new THREE.Mesh(new THREE.ConeGeometry(.34,.55,8),bM);bn.rotation.x=Math.PI/2;bn.scale.set(1,1,.14);bn.position.set(0,.06,1.42);samuel.position.set(0,.1,0);samuel.rotation.y=Math.PI/2;samuel.userData.armL.rotation.z=-.85;samuel.userData.armR.rotation.z=.85;samuelSurf.add(B(.68,.08,2.35,bM,0,.06,0),bn,B(.16,.085,2.3,M(0x06b6d4),0,.062,0),samuel);scene.add(samuelSurf);}
const mitchel=createPerson({name:'Mitchel (Hakken)',shirtColor:0x111827,hairStyle:'middenscheiding',hairColor:0x4a3728}); mitchel.position.set(-6.2,0,-9.8);
const jaran=createPerson({name:'Jaran (Smoker)',shirtColor:0x1f2937,hairStyle:'fluffy',hairColor:0xfde047}); jaran.position.set(6.5,0,-4.5);
const zain=createPerson({name:'Zain',shirtColor:0x7c3aed,hairStyle:'krullen',hairColor:0x141414,beardStyle:'goatie',skinColor:0xd2996c}); zain.position.set(4.5,0,-5.5);
const tijn=createPerson({name:'Tijn (Spakenburg)',shirtColor:0x9ca3af,hairColor:0x5c4033}); tijn.position.set(-5.2,0,5.2);
const willem=createPerson({name:'Willem Verheul',shirtColor:0x1e3a8a,hairColor:0xb0b8c4,glasses:true}); willem.position.set(7.6,0,27.6);
const sem=createPerson({name:'Sem (Vakgarage)',shirtColor:0x0284c7,hairStyle:'middenscheiding',hairColor:0xd95b16}); sem.position.set(17.2,0,28.5);
const mevr=createPerson({name:'Mevrouw (Verftrolley)',shirtColor:0x7e22ce,pantsColor:0x3b0764,hairStyle:'oma_knot',hairColor:0x1f2937,skinColor:0x5c3a21});
const trol=new THREE.Group(); trol.add(B(.42,.58,.32,M(0xbe123c),0,.44,0)); trol.position.set(.45,0,-.45); mevr.add(trol);

// SMOKE & PAINT DRIPS
const smokes=[], sGeo=new THREE.SphereGeometry(.14,7,7);
function spawnSmoke(o){for(let i=0;i<5;i++){const m=new THREE.Mesh(sGeo,new THREE.MeshBasicMaterial({color:0xe2e8f0,transparent:true,opacity:.6}));m.position.copy(o).add(new THREE.Vector3((Math.random()-.5)*.2,Math.random()*.1,(Math.random()-.5)*.2));m.userData={vy:.5+Math.random()*.4,life:1.5};scene.add(m);smokes.push(m);}}

// TRAILER ROUTE & CAMERA
const stops=[
  {x:-9,z:-20.5,cam:[-5,3.2,7.5],look:[-9,3.5,-26],t:"EVINAS GREVAS: LEVEN IN ERMELO",s:"Thuis bij Evinas — met Poolse bovenburen Marek & Kasia!",v:()=>speakLine("Marek (Bovenbuur)","Kurwa mać, Evinas! Cześć sąsiad!",.82,'pl-PL',true)},
  {x:-31,z:-20.5,cam:[5.5,2.8,6],look:[-32,2,-28],t:"AFHAALCHINEES DE GOUDEN DRAAK",s:"Fu Yhang Hai, Kroepoek, Nasi, Bami & Satéstokjes bij Ling Ling!"},
  {x:13,z:-20.5,cam:[-6,3.4,7],look:[13,2,-28],t:"SIGARETTENFABRIEK & TABAKSWINKEL",s:"Maak sloffen op de loopband of koop tabak aan de balie!"},
  {x:20.5,z:-4,cam:[-6.5,2.8,-5],look:[27,1.8,-3],t:"COFFEESHOP DE GROENE VELUWE",s:"Wietplantjes onder warmtelampen & zelf joints rollen!"},
  {x:6.5,z:5.5,cam:[-6,4.5,-6],look:[0,2,0],t:"DORPSPLEIN ERMELO",s:"De Fontein, Mitchel (hakken), Jaran, Zain, Tijn & Mevrouw!"},
  {x:-6.5,z:6.5,cam:[6,3,5],look:[-14,1.5,0],t:"VOLLE VAART DOOR HET DORP",s:"Evinas scheurt op de gejatte scooter dwars door Ermelo!"},
  {x:-21.5,z:-3.5,cam:[6.5,2.8,5],look:[-33,1.8,-2],t:"BRUINE KROEG 'T DORP",s:"André Hazes zingt live & darten met Jermaine Wattimena!",v:()=>speakLine("André Hazes (Live)","🎤 Zij gelooft in mij!! Proost Ermelo!!",.72,'nl-NL',true)},
  {x:9.5,z:16.5,cam:[-6,3.5,-6],look:[14,2,14],t:"MMA BOKSRING & VAKGARAGE VERHEUL",s:"Super Oma slaat Connor McGregor knock-out & dikke auto's!"},
  {x:0,z:42.5,cam:[-5.5,3.4,-7],look:[0,2,50],t:"STRAND HORST ERMELO",s:"Zon, zee, zandstrand & relaxte reggae vibes!"},
  {x:-2.5,z:49.5,cam:[-4.5,2.4,-4.5],look:[-2.8,1.8,46.5],t:"BOB MARLEY OP HET STRAND",s:"One love! Samen dikke spliffs smoken in Jamaicaanse stijl!",v:()=>speakLine("Bob Marley (Jamaica)","Wah gwaan, Eh-vee-nas! One love, bredda! Puff dis fat spliff wid mi, mon!",.72,'en-GB',true)},
  {x:13.5,z:48,cam:[5.5,3,5.5],look:[15,2.2,44],t:"BEACHBAR COSTA RICA 🇨🇷",s:"¡Pura Vida! IJskoude cocktails onder het rieten dak!"},
  {x:0,z:50.5,cam:[-4.5,3,-6],look:[0,1.5,64],t:"OP NAAR DE STEIGER...",s:"En check wie daar over de golven surft!"},
  {x:0,z:60.5,cam:[-5,3.2,-6.5],look:[0,1.5,68],t:"SURFER SAMUEL — SPEEL NU!",s:"Evinas Grevas: Leven in Ermelo (Solo & Multiplayer)"}
];

const ltMel=[329.63,392,440,440,523.25,493.88,440,392], regMel=[329.63,0,392,440,0,392,329.63,293.66], regBass=[130.81,130.81,0,196,130.81,0,164.81,196];
let idx=0, prog=0, musT=0, musS=0, exT=0, bobT=0, finished=false;
const camLook=new THREE.Vector3(-9,2,-24);

function resetTrailer(){
  idx=0; prog=0; finished=false;
  scooterGroup.position.set(stops[0].x,0,stops[0].z);
  camera.position.set(stops[0].x+stops[0].cam[0],stops[0].cam[1],stops[0].z+stops[0].cam[2]);
  camLook.set(stops[0].look[0],stops[0].look[1],stops[0].look[2]);
  $('tTitle').textContent=stops[0].t; $('tSub').textContent=stops[0].s;
  if(stops[0].v)stops[0].v();
}
$('replayBtn').onclick=resetTrailer; resetTrailer();

// VIDEO RECORDER (.webm)
let recorder=null, chunks=[];
$('recBtn').onclick=()=>{
  if(recorder&&recorder.state==='recording'){recorder.stop();return;}
  try{
    const stream=canvas.captureStream(30);
    recorder=new MediaRecorder(stream,{mimeType:MediaRecorder.isTypeSupported('video/webm;codecs=vp9')?'video/webm;codecs=vp9':'video/webm'});
    chunks=[]; recorder.ondataavailable=e=>{if(e.data.size)chunks.push(e.data);};
    recorder.onstop=()=>{const b=new Blob(chunks,{type:'video/webm'}),u=URL.createObjectURL(b),a=document.createElement('a');a.href=u;a.download='Evinas_Ermelo_Trailer.webm';document.body.appendChild(a);a.click();a.remove();$('recBtn').textContent='🎥 Neem Video op (.webm)';$('recBtn').className='btn btn-red';};
    recorder.start(); resetTrailer();
    $('recBtn').textContent='⏹ Stop & Download Video'; $('recBtn').className='btn btn-green';
  }catch(e){alert('Video opnemen wordt niet ondersteund in deze browser.');}
};

const clock=new THREE.Clock();
function animate(){
  requestAnimationFrame(animate);
  const dt=Math.min(clock.getDelta(),.05), t=clock.elapsedTime;

  for(const d of fDrops){const lt=(t*1.15+d.userData.phase)%1.25;d.position.set(d.userData.vx*lt,3.2+d.userData.vy*lt-4.2*lt*lt,d.userData.vz*lt);}
  beltCigs.forEach(c=>{c.offset=(c.offset+dt*.45)%1;c.mesh.position.set(20.2-c.offset*9.9,c.offset>.92?1-(c.offset-.92)*5:1,-31.7);});
  foam.position.z=54.8+Math.sin(t*1.8)*.45; waves.forEach(w=>w.mesh.position.z=w.baseZ+Math.sin(t*1.4+w.phase)*.65);
  crFlag.rotation.y=Math.sin(t*3.2)*.22;

  const sa=t*.45,na=sa+.04,sx=Math.sin(sa)*12,sz=67.5+Math.sin(sa*2)*2.2;
  samuelSurf.position.set(sx,.09+Math.sin(t*3.2)*.07,sz); samuelSurf.lookAt(Math.sin(na)*12,samuelSurf.position.y,67.5+Math.sin(na*2)*2.2); samuelSurf.rotation.z=Math.cos(sa*2)*.16;

  bob.rotation.z=Math.sin(t*1.8)*.03; bob.userData.armR.rotation.x=-.75-Math.max(0,Math.sin(t*1.5))*.75;
  bobT+=dt; if(bobT>=1.3){bobT=0;spawnSmoke(bob.position.clone().add(new THREE.Vector3(.22,1.62,.3)));}
  hazes.position.y=.45+Math.abs(Math.sin(t*4.5))*.04; hazes.userData.armR.rotation.x=-1.1+Math.sin(t*3.5)*.35;
  marek.userData.armR.rotation.x=-.4+Math.sin(t*4)*.3; kasia.userData.armL.rotation.x=-.4+Math.cos(t*3.5)*.3;
  const dp=(t*.65)%1; jDart.position.set(-31.5,1.85+Math.sin(dp*Math.PI*2.8)*.15,dp<.35?2.3+dp*9.7:5.68);
  mitchel.position.y=Math.abs(Math.sin(t*16))*.09; mitchel.userData.legL.rotation.x=Math.sin(t*16)*.72; mitchel.userData.legR.rotation.x=-Math.sin(t*16)*.72;
  const mA=t*.24; mevr.position.set(Math.cos(mA)*8.2,0,Math.sin(mA)*8.2); mevr.rotation.y=Math.atan2(-Math.sin(mA),Math.cos(mA));
  const fT=t%9; if(fT<5.2){connor.position.set(13+Math.sin(t*2)*.25,.62,13);connor.rotation.set(0,Math.PI/2,0);oma.position.set(14.8,.62,13);oma.rotation.set(0,-Math.PI/2,0);}else{connor.position.set(12.2,.8,13);connor.rotation.set(0,Math.PI/2,Math.PI/2);oma.position.set(14.6,.62+Math.abs(Math.sin(t*7))*.18,13);}

  for(let i=smokes.length-1;i>=0;i--){const p=smokes[i];p.userData.life-=dt;p.position.y+=p.userData.vy*dt;p.scale.addScalar(dt*.6);p.material.opacity=Math.max(0,p.userData.life*.4);if(p.userData.life<=0){scene.remove(p);smokes.splice(i,1);}}

  // MUSIC
  if(soundOn&&audioCtx&&!finished){
    musT+=dt; if(musT>=.22){musT=0;const s=musS%8;musS++; if(idx>=8){if(regBass[s])playTone(regBass[s],.2,'sine',.07);if(s%2===1)playTone(392,.07,'triangle',.025);if(regMel[s])playTone(regMel[s]*1.5,.18,'sine',.025);}else{playTone(s%2===0?110:220,.14,'sawtooth',.03);if(s%2===0)playTone(ltMel[s],.2,'triangle',.05);}}
  }

  // SCOOTER MOVEMENT + CAMERA
  if(!finished){
    const cur=stops[idx], nxt=stops[idx+1];
    if(nxt){
      const d=Math.hypot(nxt.x-cur.x,nxt.z-cur.z); prog+=dt*(11.5/Math.max(4,d));
      const px=cur.x+(nxt.x-cur.x)*Math.min(1,prog), pz=cur.z+(nxt.z-cur.z)*Math.min(1,prog);
      scooterGroup.position.set(px,0,pz);
      const tYaw=Math.atan2(-(nxt.x-cur.x),-(nxt.z-cur.z));
      let diff=((tYaw-scooterGroup.rotation.y+Math.PI)%(Math.PI*2))-Math.PI; if(diff<-Math.PI)diff+=Math.PI*2;
      scooterGroup.rotation.y+=diff*.14; scooterGroup.rotation.z=Math.sin(t*3)*.05;
      exT+=dt; if(exT>=.12){exT=0;spawnSmoke(new THREE.Vector3(px,.35,pz));}
      camera.position.lerp(new THREE.Vector3(px+cur.cam[0],cur.cam[1],pz+cur.cam[2]),.055);
      camLook.lerp(new THREE.Vector3((px+cur.look[0]*.4)/1.4,(1.3+cur.look[1]*.4)/1.4,(pz+cur.look[2]*.4)/1.4),.06);
      camera.lookAt(camLook);
      if(prog>=1){
        idx++; prog=0;
        const st=stops[idx]; $('tTitle').textContent=st.t; $('tSub').textContent=st.s;
        if(st.v)st.v();
        if(idx>=stops.length-1){finished=true; if(recorder&&recorder.state==='recording')setTimeout(()=>{if(recorder.state==='recording')recorder.stop();},3200);}
      }
    }
  }else{
    camera.position.lerp(new THREE.Vector3(-4,3.5,55),.02);
    camLook.lerp(new THREE.Vector3(0,1.4,66),.03);
    camera.lookAt(camLook);
  }
  renderer.render(scene,camera);
}
onresize=()=>{camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight);};
animate();
})();
</script>
</body>
</html>
