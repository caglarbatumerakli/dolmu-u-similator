<!DOCTYPE html> <html lang="tr"> <head> <meta charset="utf-8"> <meta name="viewport" content="width=device-width,initial-scale=1"> <title>Dolmuşçu</title> <meta name="claude:search" content="Şoför koltuğundan klavyeyle oynanan 3 boyutlu dolmuş sürme simülasyonu. H vites kolu, fareyle iç mekâna bakış, üç şeritli trafik, duraklardan yolcu alma, virajlı yol, selektör, şoför kavgası, dış kamera ve dolmuş geliştirme vardır. A first-person Turkish shared-minibus driving simulator with manual gearbox."> <style> *{box-sizing:border-box;margin:0;padding:0;-webkit-user-select:none;user-select:none} html,body{height:100%;overflow:hidden;background:#0d1520;color:#fff;font:15px/1.4 system-ui,sans-serif} canvas{display:block} input{font:inherit;user-select:text;-webkit-user-select:text} .hidden{display:none!important} kbd{display:inline-block;min-width:24px;padding:0 6px;border-radius:5px;background:#eef2f8;color:#111;font:700 12px/20px system-ui;text-align:center;box-shadow:0 2px 0 #8793a8} @media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}} </style> </head> <body> <style> .screen{position:fixed;inset:0;z-index:10;display:flex;overflow:auto;padding:16px;background:radial-gradient(circle at 50% 30%,rgba(24,40,66,.72),rgba(5,9,16,.93))} .card{margin:auto;width:100%;max-width:540px;background:rgba(17,28,47,.96);border:1px solid #3b5178;border-top:5px solid #ffc629;border-radius:14px;padding:22px;box-shadow:0 20px 60px #000a} .card h1{font-size:36px;letter-spacing:6px;color:#ffc629} .card h2{color:#ffc629;margin-bottom:8px} .card p{margin:6px 0;color:#c3cfe3} .card label{display:block;margin:12px 0 4px;font-weight:700} .card input{width:100%;padding:9px 12px;border-radius:8px;border:1px solid #47618a;background:#0b1422;color:#fff} .colors{display:flex;gap:10px} .colors span{width:44px;height:26px;border-radius:6px;border:3px solid transparent} .colors span.sel{border-color:#fff;transform:scale(1.12)} .keys{display:grid;grid-template-columns:auto 1fr;gap:6px 12px;margin-top:14px;font-size:13px;color:#c3cfe3} .go{margin-top:16px;padding:12px;border-radius:8px;background:#ffc629;color:#1a1300;font-weight:800;font-size:17px;text-align:center} .row{display:flex;justify-content:space-between;align-items:center;gap:10px;padding:10px 0;border-bottom:1px solid #2c405f} .row em{font-style:normal;font-weight:800;color:#57e09a;white-space:nowrap} .row.no em{color:#7d8ba5} </style> <div id="start" class="screen"> <div class="card"> <h1>DOLMUŞÇU</h1> <p>Kendi dolmuşun, kendi hattın. Vitesi elinle at, yolcunu al, hasılatı topla.</p> <label for="nm">Dolmuşunun adı</label> <input id="nm" maxlength="20" value="Yadigâr" autocomplete="off"> <label>Rengi <small>(<kbd>↑</kbd> <kbd>↓</kbd>)</small></label> <div class="colors" id="colors"></div> <div class="keys"> <div><kbd>W</kbd> <kbd>S</kbd></div><div>Gaz ve fren (ok tuşları da olur)</div> <div><kbd>A</kbd> <kbd>D</kbd></div><div>Direksiyon (ok tuşları da olur)</div> <div><kbd>E</kbd> / <kbd>Q</kbd></div><div>Vites yükselt / küçült (R · N · 1-5)</div> <div><kbd>T</kbd></div><div>Kapıyı aç / kapat (durakta, tam durunca)</div> <div><kbd>H</kbd> / <kbd>Boşluk</kbd></div><div>Korna</div> <div><kbd>F</kbd> <kbd>K</kbd> <kbd>V</kbd></div><div>Selektör, kavga (durunca), kamera</div> <div><kbd>G</kbd> <kbd>M</kbd> <kbd>C</kbd></div><div>Sanayi, ses, bakışı ortala</div> <div>Fare</div><div>Etrafına ve dolmuşun içine bak</div> </div> <div class="go">Ekrana bir kez tıkla, <kbd>Enter</kbd> ile kontağı çevir</div> </div> </div> <div id="garage" class="screen hidden"> <div class="card"> <h2>Sanayi</h2> <p>Kasadaki para: <b id="gMoney"></b></p> <div id="upgrades"></div> <div class="go">Fareyle tıkla ya da <kbd>↑↓←→</kbd> + <kbd>Enter</kbd> · Yola dönmek için <kbd>G</kbd></div> </div> </div> <style> .hud{position:fixed;z-index:5;pointer-events:none} .panel{background:linear-gradient(160deg,rgba(20,32,54,.86),rgba(8,14,26,.86));border:1px solid rgba(255,255,255,.14);border-radius:10px;padding:8px 12px;text-shadow:0 1px 2px #000} #stats{left:10px;top:10px;font-weight:700;min-width:140px} #money{font-size:22px;color:#57e09a} #next{right:10px;top:10px;text-align:right;min-width:190px;max-width:48vw} #next small{color:#93a5c4;letter-spacing:1px} #next b{display:block;color:#ffc629;font-size:19px} #bar{height:5px;margin-top:5px;border-radius:3px;background:#2a3a56;overflow:hidden} #bar i{display:block;height:100%;background:#ffc629} #off{color:#ff9d7a;font-weight:700} #drive{display:none} #gear{width:52px;height:52px;border-radius:8px;background:#ffc629;color:#111;font:800 34px/52px system-ui;text-align:center;text-shadow:none} #spd{font:800 30px/1 system-ui;font-variant-numeric:tabular-nums} #rpm{width:110px;height:7px;margin-top:6px;border-radius:4px;background:#2a3a56;overflow:hidden} #rpm i{display:block;height:100%} #hint{color:#ffd97a;font-weight:700;font-size:13px;min-height:18px} #shifter{right:10px;top:50%;transform:translateY(-50%);text-align:center} #shifter svg{display:block;width:150px;height:150px} #toast{z-index:11;left:50%;top:64%;transform:translateX(-50%);width:max-content;max-width:90vw;text-align:center;font-weight:800;font-size:16px;transition:opacity .3s;opacity:0} #keysHint{left:0;right:0;bottom:6px;text-align:center;font-size:12px;color:#e8eefb;text-shadow:0 1px 3px #000} </style> <div id="ui" class="hidden"> <div class="hud panel" id="stats"><div id="money"></div><div>Yolcu <span id="pax"></span></div></div> <div class="hud panel" id="next"><small>SIRADAKİ DURAK</small><b id="stopName"></b><span id="stopInfo"></span><div id="bar"><i></i></div><div id="off"></div></div> <div class="hud panel" id="drive"><canvas id="cluster" width="512" height="256" style="width:min(340px,62vw);border-radius:8px"></canvas><div style="display:none"><span id="gear"></span><span id="spd"></span><div id="rpm"><i></i></div></div><div id="hint"></div></div> <div class="hud panel hidden" id="shifter"><svg viewBox="0 0 150 150" id="hsvg"></svg><small>Q ◀ vites ▶ E</small></div> <div class="hud panel" id="toast"></div> <div class="hud" id="keysHint"><kbd>E</kbd>/<kbd>Q</kbd> vites · <kbd>T</kbd> kapı · <kbd>H</kbd> korna · <kbd>F</kbd> selektör · <kbd>K</kbd> kavga · <kbd>V</kbd> kamera · <kbd>G</kbd> sanayi · <kbd>M</kbd> ses · fare ile bak</div> </div> <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script> <script> "use strict"; const $=id=>document.getElementById(id); const clamp=(v,a,b)=>Math.max(a,Math.min(b,v)); const pick=a=>a[Math.random()*a.length|0]; const STOPS=["Meydan","Çarşı","Hastane","Üniversite","Pazar Yeri","Stadyum","Sahil","Otogar"]; const COLORS=[0xffc629,0x1e63c9,0xc22f2f,0xf4f5f2,0x17855a,0x15171b,0x7b2cbf,0xff6a13]; const UPS={ motor:{ad:"Motor revizyonu",acik:"Daha güçlü çekiş, daha yüksek hız",fiyat:[300,800,1600]}, fren:{ad:"Fren balatası",acik:"Daha kısa sürede dur",fiyat:[200,500,1000]}, koltuk:{ad:"Ek koltuk",acik:"2 yolcu daha sığar",fiyat:[400,900,1800]} }; const KEY="dolmuscu-v1"; let save={money:0,name:"Yadigâr",color:0,motor:0,fren:0,koltuk:0,carried:0}; try{Object.assign(save,JSON.parse(localStorage.getItem(KEY))||{})}catch(e){} Object.assign(save,window.claude?.hot?.data||{}); function persist(){try{localStorage.setItem(KEY,JSON.stringify(save))}catch(e){}} window.claude?.hot?.snapshot?.(()=>save); $("nm").value=save.name; for(const c of COLORS){const e=document.createElement("span");e.style.background="#"+c.toString(16).padStart(6,"0");$("colors").appendChild(e)} const markColor=()=>[...$("colors").children].forEach((e,i)=>e.className=i===save.color?"sel":""); markColor(); /* ================= sahne ================= */ const renderer=new THREE.WebGLRenderer({antialias:true}); renderer.setPixelRatio(Math.min(devicePixelRatio,1.75)); document.body.appendChild(renderer.domElement); const scene=new THREE.Scene(); scene.background=new THREE.Color(0xbfd9ee); scene.fog=new THREE.Fog(0xbfd9ee,90,300); const camera=new THREE.PerspectiveCamera(70,1,.05,420); camera.rotation.order="YXZ"; scene.add(new THREE.HemisphereLight(0xeaf4ff,0x5f6650,.8)); const sun=new THREE.DirectionalLight(0xffe9c0,.65);sun.position.set(30,50,15);scene.add(sun); const lam={},pho={},bas={}; const mat=c=>lam[c]||(lam[c]=new THREE.MeshLambertMaterial({color:c})); const gloss=c=>pho[c]||(pho[c]=new THREE.MeshPhongMaterial({color:c,specular:0x777777,shininess:70})); const flat=c=>bas[c]||(bas[c]=new THREE.MeshBasicMaterial({color:c})); const boxGeo=new THREE.BoxGeometry(1,1,1); const ballGeo=new THREE.SphereGeometry(1,14,10); const rodGeo=new THREE.CylinderGeometry(1,1,1,10); function mesh(geo,m,x,y,z,parent){const o=new THREE.Mesh(geo,typeof m==="number"?mat(m):m);o.position.set(x,y,z);(parent||scene).add(o);return o} function box(w,h,d,m,x,y,z,parent){const o=mesh(boxGeo,m,x,y,z,parent);o.scale.set(w,h,d);return o} function ball(rx,ry,rz,m,x,y,z,parent){const o=mesh(ballGeo,m,x,y,z,parent);o.scale.set(rx,ry,rz);return o} function rod(r,h,m,x,y,z,parent){const o=mesh(rodGeo,m,x,y,z,parent);o.scale.set(r,h,r);return o} function canvasTex(w,h,draw){const c=document.createElement("canvas");c.width=w;c.height=h;draw(c.getContext("2d"),w,h);const t=new THREE.CanvasTexture(c);t.anisotropy=4;return t} function textTex(lines,bg,fg,w=256,h=128){ return canvasTex(w,h,g=>{ g.fillStyle=bg;g.fillRect(0,0,w,h);g.strokeStyle=fg;g.lineWidth=5;g.strokeRect(5,5,w-10,h-10); g.fillStyle=fg;g.textAlign="center";g.textBaseline="middle"; lines.forEach((t,i)=>{g.font="bold "+Math.round(h*(i?0.22:0.34))+"px system-ui,sans-serif";g.fillText(t,w/2,h*(i+1)/(lines.length+1),w-20)}); }); } function panelMesh(w,h,tex,x,y,z,parent){return mesh(new THREE.PlaneGeometry(w,h),new THREE.MeshBasicMaterial({map:tex,side:THREE.DoubleSide}),x,y,z,parent)} /* gökyüzü */ const sky=mesh(new THREE.SphereGeometry(360,24,16),new THREE.MeshBasicMaterial({side:THREE.BackSide,fog:false,map:canvasTex(1024,512,(g,w,h)=>{ const gr=g.createLinearGradient(0,0,0,h);gr.addColorStop(0,"#3f7fd0");gr.addColorStop(.42,"#9cc8ee");gr.addColorStop(.5,"#d8e6ee");gr.addColorStop(1,"#bfd9ee"); g.fillStyle=gr;g.fillRect(0,0,w,h); for(let i=0;i<34;i++){const x=Math.random()*w,y=110+Math.random()*110;g.fillStyle="rgba(255,255,255,.28)"; for(let j=0;j<9;j++){g.beginPath();g.ellipse(x+Math.random()*70-35,y+Math.random()*12-6,14+Math.random()*26,6+Math.random()*9,0,0,7);g.fill()}} })}),0,0,0); /* zemin ve yol: virajlar ve durak cepleri */
const GAP=280,FIRST=200,stopS=k=>FIRST+k*GAP;
const lerp=(a,b,t)=>a+(b-a)*t;
const AMP=[13,-12,15,-14,10,-15];
function curve(s){
  let a,b,A;
  if(s<FIRST-45){a=60;b=FIRST-45;A=5}
  else{const k=Math.floor((s-FIRST)/GAP);if(k<0)return 0;a=stopS(k)+40;b=stopS(k+1)-45;A=AMP[k%AMP.length]}
  const u=(s-a)/(b-a);
  return u<=0||u>=1?0:A*(1-Math.cos(2*Math.PI*u))/2;
}
const roadA=s=>Math.atan(curve(s+.5)-curve(s-.5));
function edge(s){
  if(s<56){
    if(s<-45)return 5.25;
    if(s<-30)return lerp(5.25,18,(s+45)/15);
    return s<=25?18:lerp(18,5.25,(s-25)/31);
  }
  const k=Math.round((s-FIRST)/GAP);if(k<0)return 5.25;
  const d=s-stopS(k);
  if(d<-34||d>28)return 5.25;
  if(d<-18)return lerp(5.25,9,(d+34)/16);
  return d>12?lerp(9,5.25,(d-12)/16):9;
}
const asphalt=canvasTex(256,256,(g,w,h)=>{g.fillStyle="#44484f";g.fillRect(0,0,w,h);for(let i=0;i<5000;i++){const c=45+Math.random()*55|0;g.fillStyle="rgb("+c+","+c+","+(c+5)+")";g.fillRect(Math.random()*w,Math.random()*h,2,2)}});
asphalt.wrapS=asphalt.wrapT=THREE.RepeatWrapping;
box(500,.1,800,0x6f9a51,0,-.16,0);
const SEG=220,STEP=2,BACK=60,ribbons=[];
function ribbon(left,right,y,material){
  const pos=new Float32Array((SEG+1)*6),uv=new Float32Array((SEG+1)*4),nor=new Float32Array((SEG+1)*6),idx=[];
  for(let i=0;i<=SEG;i++)nor[i*6+1]=nor[i*6+4]=1;
  for(let i=0;i<SEG;i++){const a=i*2;idx.push(a,a+1,a+2,a+1,a+3,a+2)}
  const geo=new THREE.BufferGeometry();
  geo.setAttribute("position",new THREE.BufferAttribute(pos,3));geo.setAttribute("normal",new THREE.BufferAttribute(nor,3));
  geo.setAttribute("uv",new THREE.BufferAttribute(uv,2));geo.setIndex(idx);
  const o=mesh(geo,material,0,0,0);o.frustumCulled=false;ribbons.push({geo,pos,uv,left,right,y});
}
ribbon(()=>-5.25,edge,.002,new THREE.MeshLambertMaterial({map:asphalt,side:THREE.DoubleSide}));
const lineMat=new THREE.MeshBasicMaterial({color:0xf1f1ec,side:THREE.DoubleSide}),walkMat=new THREE.MeshLambertMaterial({color:0xb7b0a3,side:THREE.DoubleSide});
ribbon(()=>-5.34,()=>-5.16,.015,lineMat);
ribbon(q=>edge(q)-.12,q=>edge(q)+.08,.016,lineMat);
ribbon(()=>-8.6,()=>-5.4,.03,walkMat);
ribbon(q=>edge(q)+.1,q=>edge(q)+3,.03,walkMat);
function drawRoad(s){
  const base=Math.floor(s/STEP)*STEP-BACK,c0=curve(s);
  for(const r of ribbons){
    for(let i=0;i<=SEG;i++){
      const q=base+i*STEP,c=curve(q)-c0,z=s-q,l=r.left(q),h=r.right(q);
      r.pos.set([c+l,r.y,z,c+h,r.y,z],i*6);
      const t=(q%800)/8;r.uv.set([l/4,t,h/4,t],i*4);
    }
    r.geo.attributes.position.needsUpdate=true;r.geo.attributes.uv.needsUpdate=true;
  }
}
const dashes=[];
for(let i=0;i<50;i++)for(const lx of[-1.75,1.75])dashes.push({o:box(.14,.02,3,0xf1f1ec,lx,.02,0),i,lx});
/* binalar, dükkânlar, ağaçlar, direkler */ function winTex(base){ return new THREE.MeshLambertMaterial({map:canvasTex(128,256,(g,w,h)=>{ g.fillStyle=base;g.fillRect(0,0,w,h); for(let y=14;y<236;y+=36)for(let x=12;x<120;x+=38){ g.fillStyle="#f4efe6";g.fillRect(x-3,y-3,30,26);g.fillStyle=Math.random()<.2?"#ffe39a":"#35506e";g.fillRect(x,y,24,20); g.fillStyle="#f4efe6";g.fillRect(x+11,y,2,20);g.fillStyle="#0004";g.fillRect(x-4,y+23,32,4)} })}); } const walls=["#d9a879","#c4735c","#e6dabc","#8fa9ba","#b8909f","#cbb37f"].map(winTex); const shops=[["BAKKAL","#b02a2a"],["BERBER","#1f4f9a"],["ECZANE","#c8102e"],["ÇAY OCAĞI","#6b3b17"],["FIRIN","#a25b12"],["MANAV","#2f7a3a"],["KIRTASİYE","#4b3b8f"]].map(([t,c])=>textTex([t],c,"#fff8e6",256,64)); const scenery=[],SPAN=420; const leafGeo=new THREE.IcosahedronGeometry(1,1); for(let i=0;i<60;i++){ const side=i%2?1:-1,g=new THREE.Group(); const w=6+Math.random()*5,h=6+Math.random()*13,d=9+Math.random()*3.5,cx=side*(16+w/2+Math.random()*3); box(w,h,d,walls[i%walls.length],cx,h/2,0,g); box(w+.4,.3,d+.4,0x8a5642,cx,h+.15,0,g); const front=cx-side*(w/2+.04); const s1=panelMesh(d*.75,1,shops[i%shops.length],front,3.1,0,g);s1.rotation.y=-side*Math.PI/2; box(.05,2.3,d*.7,0x2b3f55,front,1.2,0,g); box(1,.08,d*.8,pick([0xc0392b,0x2874a6,0x239b56]),front-side*.45,2.5,0,g); rod(.14,2.2,0x6d4c33,side*12,1.1,6,g); for(const[dx,dy,r]of[[0,3,1.25],[.6,2.6,.8],[-.5,3.6,.85]])ball(r,r,r,pick([0x3f8a44,0x4c9a4a,0x357a3d]),side*12+dx,dy,6,g).geometry=leafGeo; if(i%4<2){rod(.08,5.6,0x4b525e,side*10.1,2.8,-5,g);box(1,.09,.09,0x4b525e,side*9.6,5.55,-5,g);box(.45,.14,.28,0xfff2ba,side*9.1,5.5,-5,g)} g.userData={s:Math.floor(i/2)*14-30,side}; scene.add(g);scenery.push(g); } /* ================= araçlar ================= */ function extrude(pts,width,bevel=0){ const sh=new THREE.Shape();pts.forEach(([u,v],i)=>i?sh.lineTo(u,v):sh.moveTo(u,v)); const geo=new THREE.ExtrudeGeometry(sh,{depth:width-2*bevel,bevelEnabled:bevel>0,bevelThickness:bevel,bevelSize:bevel*.7,bevelSegments:3}); geo.rotateY(Math.PI/2);geo.translate(-width/2+bevel,0,0);return geo; } const tireGeo=new THREE.CylinderGeometry(1,1,1,20);tireGeo.rotateZ(Math.PI/2); const shadowMat=new THREE.MeshBasicMaterial({transparent:true,depthWrite:false,map:canvasTex(64,128,g=>{ g.shadowColor="rgba(0,0,0,.62)";g.shadowBlur=12;g.shadowOffsetX=100;g.fillStyle="#000";g.fillRect(-88,13,40,102); })}); const GLASS=new THREE.MeshPhongMaterial({color:0x16222f,specular:0xcfe6ff,shininess:120}); const MODELS={ sedan:{w:1.85,len:4.4,r:.37,axle:1.38, body:[[-2.14,.46],[-2.2,.72],[-2.16,.98],[-2.02,1.08],[-1.45,1.07],[1,1.03],[1.6,.96],[2.05,.85],[2.18,.68],[2.2,.52],[2.1,.42]], cab:[[-1.45,1.02],[-.85,1.5],[-.55,1.56],[.1,1.56],[.4,1.5],[1.1,1.02]], glass:[[-1.2,1.1],[-.8,1.45],[.32,1.45],[.88,1.1]]}, hatch:{w:1.8,len:3.9,r:.36,axle:1.22, body:[[-1.93,.48],[-1.93,1.05],[1,1.02],[1.8,.85],[1.95,.62],[1.9,.45]], cab:[[-1.9,1],[-1.65,1.6],[.2,1.6],[1.05,1]], glass:[[-1.66,1.1],[-1.52,1.51],[.17,1.51],[.82,1.1]]}, suv:{w:1.98,len:4.6,r:.44,axle:1.45, body:[[-2.28,.55],[-2.28,1.2],[1.1,1.18],[2.1,1.02],[2.28,.8],[2.22,.52]], cab:[[-2.24,1.15],[-2.05,1.86],[.35,1.86],[1.2,1.15]], glass:[[-2.05,1.27],[-1.9,1.76],[.32,1.76],[.95,1.27]]}, minibus:{w:2.15,len:5.4,r:.42,axle:1.75, body:[[-2.62,.5],[-2.7,.7],[-2.68,1.35],[2.25,1.35],[2.55,1.2],[2.7,.95],[2.7,.6],[2.58,.48]], cab:[[-2.66,1.3],[-2.63,2.48],[-2.45,2.7],[-1.9,2.76],[.8,2.76],[1.25,2.68],[1.55,2.48],[2.34,1.3]], glass:[[-2.48,1.44],[-2.44,2.45],[1.48,2.45],[2.12,1.44]]}, truck:{w:2.35,len:7.6,r:.55,axle:2.6}, bus:{w:2.45,len:9.4,r:.55,axle:3.2, body:[[-4.68,.6],[-4.7,3],[-4.4,3.15],[4.3,3.15],[4.65,2.8],[4.7,.9],[4.55,.55]], glass:[[-4.45,1.7],[-4.45,2.65],[4.45,2.65],[4.45,1.7]]} }; for(const m of Object.values(MODELS)){ if(m.body)m.bodyGeo=extrude(m.body,m.w,.09); if(m.cab){m.cabGeo=extrude(m.cab,m.w-.12,.09)} if(m.glass)m.glassGeo=extrude(m.glass,(m.cab?m.w-.12:m.w)+.025); } const truckCabGeo=extrude([[1.75,.7],[1.75,2.9],[3.2,2.9],[3.62,2.1],[3.75,.7]],2.3,.11); const truckGlassGeo=extrude([[2.25,1.85],[2.25,2.6],[3.15,2.6],[3.48,1.85]],2.325); /* eğimli ön/arka cam */ function slopedGlass(a,b,width,front,parent){ const du=b[0]-a[0],dv=b[1]-a[1],L=Math.hypot(du,dv); let nu=dv/L,nv=-du/L;if((front&&nu<0)||(!front&&nu>0)){nu=-nu;nv=-nv} const u=(a[0]+b[0])/2+nu*.075,v=(a[1]+b[1])/2+nv*.075; const o=box(width,L*.84,.02,GLASS,0,v,-u,parent);o.rotation.x=Math.atan2(-du,dv); } function plate(){ const L="ABCDEFGHKLMNPRSTUVYZ"; return textTex(["34 "+pick(L)+pick(L)+" "+(100+Math.random()*899|0)],"#f7f7f2","#14213d",256,64); } const PAINTS=[0xb3202a,0x1f4e9c,0xe9ecef,0x1b1d22,0x8b98a6,0x0f6b5c,0x6b2d5c,0xd9d2c5,0x34495e]; function makeCar(type,own){ const g=new THREE.Group(),kind=type==="taxi"?"sedan":type,m=MODELS[kind]; const color=own!==undefined?own:type==="taxi"?0xf7c600:type==="bus"?0x0e7c86:type==="minibus"?pick([0xf4f5f2,0xf4f5f2,0x2a6fd6,0xc9ced4]):pick(PAINTS); const paint=own!==undefined?gloss(color).clone():gloss(color),brake=new THREE.MeshBasicMaterial({color:0x7a0d0d}),blink=[flat(0x6a4300),flat(0x6a4300)]; const wheels=[],ind=[[],[]],h=m.len/2,w=m.w; const sh=mesh(new THREE.PlaneGeometry(w*1.5,m.len*1.2),shadowMat,0,.025,0,g);sh.rotation.x=-Math.PI/2; if(type==="truck"){ mesh(truckCabGeo,paint,0,0,0,g);mesh(truckGlassGeo,GLASS,0,0,0,g); slopedGlass([3.62,2.1],[3.2,2.9],2,true,g); const cargo=pick([0xe8e8e3,0x9aa9b5,0xb0573c]); box(2.38,2.45,5,gloss(cargo),0,2.2,1.05,g); for(let z=-1.2;z<3.4;z+=.75)box(2.43,2.35,.06,cargo,0,2.2,z,g); box(1.6,.3,7.2,0x202329,0,.8,0,g); }else{ mesh(m.bodyGeo,paint,0,0,0,g); if(m.cabGeo){ mesh(m.cabGeo,paint,0,0,0,g);mesh(m.glassGeo,GLASS,0,0,0,g); const c=m.cab,e=c.length-1;slopedGlass(c[e],c[e-1],w*.78,true,g);slopedGlass(c[0],c[1],w*.74,false,g); box(w-.075,(c[1][1]-c[0][1])*.82,.09,paint,0,(c[0][1]+c[1][1])/2,-(c[1][0]+c[e-1][0])/2,g); if(kind==="minibus")for(const z of[-.7,1])box(w-.075,.85,.09,paint,0,1.9,z,g); }else{ mesh(m.glassGeo,GLASS,0,0,0,g); for(let z=-3.4;z<4;z+=1.45)box(w+.04,1,.1,paint,0,2.18,z,g); box(w*.85,1.3,.04,GLASS,0,2.15,-h-.09,g);box(w*.8,.75,.04,GLASS,0,2.3,h+.09,g); box(w*.6,.28,.05,flat(0xffb000),0,2.95,h+.11,g); } if(type==="taxi"){box(.62,.2,.3,flat(0xfff6c9),0,1.73,.25,g);box(w+.02,.14,1.9,0x161616,0,.86,0,g)} } for(const sx of[-1,1]){
    const X=sx*(w/2+.012);
    for(const sz of[-1,1]){const a=mesh(new THREE.TorusGeometry(m.r*1.13,.055,6,18,Math.PI),0x14161b,X,m.r,sz*m.axle,g);a.rotation.y=Math.PI/2}
    box(.03,.07,m.axle*2-m.r*2.4,0x1c1f25,X,m.r+.12,0,g);
    if(m.cab){box(.025,.035,m.len*.86,gloss(0xd5dae1),X,.94,0,g);
      for(const z of(kind==="minibus"?[-1.5,-.35,.8]:[-.55,.5])){box(.015,.55,.025,0x111318,X,.82,z,g);box(.04,.05,.17,gloss(0xd5dae1),X,1.04,z+.22,g)}}
  }
  const nose=type==="truck"?3.87:h+.085;
  for(let i=0;i<4;i++)box(w*.4,.022,.02,gloss(0xc9ced6),0,.69+i*.055+(type==="truck"||kind==="bus"?.25:0),-nose,g);
  rod(.05,.3,0x55585e,-w*.3,m.r*.8,h,g).rotation.x=Math.PI/2;
  if(kind==="minibus"){
    box(w*.7,.05,2.6,0x333842,0,2.73,.4,g);for(const sx of[-1,1])box(.06,.12,2.6,0x333842,sx*w*.34,2.68,.4,g);
    panelMesh(1.3,.24,textTex(["MEYDAN - OTOGAR"],"#ffffff","#b3151b",512,96),0,2.44,-1.93,g).rotation.y=Math.PI;
    for(const sx of[-1,1]){box(.02,.12,4.6,0xc22f2f,sx*(w/2+.02),1.2,0,g);panelMesh(.9,.22,textTex(["DOLMUŞ"],"#ffd21f","#111",256,64),sx*(w/2+.035),1.02,-.3,g).rotation.y=sx*Math.PI/2}
  }
  if(kind==="minibus"){
    const led=flat(0xeaf6ff),black=gloss(0x111419);
    box(w*.74,.36,.06,black,0,.86,-h-.075,g);
    for(const sx of[-1,1]){
      box(.42,.05,.04,led,sx*w*.34,1.08,-h-.11,g).rotation.z=sx*.14;
      ball(.09,.07,.03,led,sx*w*.33,.62,-h-.1,g);
      box(.03,.05,2.3,black,sx*(w/2+.02),1.36,.9,g);
      box(.22,.05,.05,black,sx*(w/2+.1),1.55,-2,g);box(.12,.42,.18,black,sx*(w/2+.24),1.48,-2.02,g);
      box(.05,.14,.5,black,sx*(w/2),.55,-.7,g);
      box(.06,.5,.05,flat(0xd8202a),sx*w*.45,1.75,h+.08,g);
    }
    box(1.2,.22,1.5,gloss(0xe8eaec),0,2.9,.9,g);for(let z=.4;z<1.5;z+=.2)box(1,.02,.05,black,0,3.02,z,g);
  }
  const front=type==="truck"?3.86:h+.07,back=h+.04,ly=kind==="bus"?1.1:type==="truck"?1.05:.82; box(w*.96,.26,.16,0x1c1f25,0,m.r+.13,-front+.02,g);box(w*.96,.26,.16,0x1c1f25,0,m.r+.13,back-.02,g); box(w*.42,.2,.05,0x15171c,0,ly-.04,-front-.02,g); for(const sx of[-1,1]){ const x=sx*(w/2-.3); box(.38,.17,.07,flat(0xfff7d8),x,ly,-front-.02,g); box(.36,.18,.07,brake,x,ly+.08,back+.02,g); const i=sx<0?0:1; ind[i].push(box(.12,.15,.08,blink[i],sx*(w/2-.06),ly,-front-.01,g),box(.12,.17,.08,blink[i],sx*(w/2-.06),ly+.08,back+.02,g)); box(.26,.16,.1,paint,sx*(w/2+.16),kind==="bus"||type==="truck"?2.3:1.18,-(kind==="bus"?h-.3:type==="truck"?3.3:kind==="minibus"?2:.9),g); for(const sz of[-1,1]){ const wg=new THREE.Group();wg.position.set(sx*(w/2-.08),m.r,sz*m.axle);g.add(wg); mesh(tireGeo,0x121316,0,0,0,wg).scale.set(.3,m.r,m.r); mesh(tireGeo,gloss(0xb9c0c9),sx*.02,0,0,wg).scale.set(.31,m.r*.58,m.r*.58); for(const a of[0,Math.PI/5,-Math.PI/5,2*Math.PI/5,-2*Math.PI/5])box(.05,m.r*1.05,.07,0x4a515c,sx*.16,0,0,wg).rotation.x=a; wheels.push(wg); } } const pt=plate(); panelMesh(.56,.14,pt,0,ly+.02,back+.1,g);panelMesh(.56,.14,pt,0,m.r+.14,-front-.08,g).rotation.y=Math.PI; g.userData={paint,len:m.len,wid:w,brake,blink,wheels,r:m.r}; return g; } const LANES=[-3.5,0,3.5],cars=[]; ["sedan","hatch","suv","taxi","truck","sedan","bus","minibus","hatch","taxi","sedan","suv","truck","hatch","minibus"].forEach((type,i)=>{ const o=makeCar(type);scene.add(o); const heavy=type==="truck"||type==="bus",base=heavy?6+Math.random()*3:type==="minibus"?7+Math.random()*4:9+Math.random()*7; cars.push({mesh:o,lane:i%3,x:LANES[i%3],s:28+i*19,v:base,base,cool:0}); }); /* ================= dolmuşun içi ================= */ const bus=new THREE.Group();scene.add(bus); const EYE={x:-.62,y:2.12}; camera.position.set(EYE.x,EYE.y,0);bus.add(camera); const cab=new THREE.Group();bus.add(cab); const paint=new THREE.MeshPhongMaterial({color:COLORS[0],specular:0x555555,shininess:60}); const TRIM=0x262a33,DARK=0x191c22,CREAM=0xd9d0bb; box(2.52,.06,5.2,0x3a302c,0,.9,1,cab); /* taban */ box(2.56,.08,5.2,CREAM,0,3.02,1,cab); /* tavan */ for(let z=.5;z<3.4;z+=1.3)box(.5,.02,.3,flat(0xfff6dc),0,2.975,z,cab); box(2.5,.62,.1,DARK,0,1.15,-1.58,cab); box(.07,.88,5.2,TRIM,-1.25,1.33,1,cab);box(.1,.05,5.2,paint,-1.23,1.78,1,cab); box(.07,.88,4.15,TRIM,1.25,1.33,1.525,cab);box(.1,.05,4.15,paint,1.23,1.78,1.525,cab); for(const x of[-1.25,1.25]){box(.07,.36,5.2,CREAM,x,2.83,1,cab);for(const z of[-.52,.55,1.6,2.65,3.6])box(.09,.9,.09,CREAM,x,2.22,z,cab)} box(2.5,.9,.07,TRIM,0,1.33,3.6,cab);box(2.5,.4,.07,CREAM,0,2.82,3.6,cab);box(.08,.9,.08,CREAM,0,2.2,3.6,cab); for(const x of[-1.21,1.21])box(.09,1.5,.09,paint,x,2.2,-1.56,cab); box(2.55,.16,.14,paint,0,2.95,-1.56,cab); box(2.5,.45,.55,DARK,0,1.25,-1.28,cab);box(2.5,.05,.6,0x353a45,0,1.49,-1.28,cab); box(2.5,.14,.24,paint,0,1.4,-1.68,cab); box(2.5,.035,.02,gloss(0xc9a24a),0,1.43,-.995,cab); for(let x=-1.12;x<=1.13;x+=.112){box(.03,.08,.02,0xb4233d,x,2.84,-1.5,cab);ball(.022,.022,.022,0xffcf4a,x,2.78,-1.5,cab)} panelMesh(.6,.11,textTex(["ALLAH KORUSUN"],"#0e4d2c","#ffe7a0",512,96),-.95,2.94,-1.48,cab); for(const x of[.55,.85])box(.18,.05,.012,0x0c0d10,x,1.33,-.998,cab); for(const x of[.4,.47,.54,.61])ball(.016,.016,.012,flat(x<.45?0x49e07a:0xe0a149),x,1.42,-.998,cab); /* para tepsisi, çay, isim levhası */ box(.46,.035,.28,0x6e2630,.17,1.535,-1.18,cab); for(let i=0;i<22;i++)rod(.032,.01,gloss(i%3?0xd9b24a:0xc9ced6),.0+Math.random()*.34,1.557+Math.random()*.014,-1.27+Math.random()*.17,cab); box(.16,.008,.09,0x7db58a,.3,1.562,-1.14,cab).rotation.y=.3; rod(.035,.09,gloss(0xa8361a),.55,1.565,-1.12,cab);rod(.05,.008,0xf2f2f2,.55,1.52,-1.12,cab); const nameMat=new THREE.MeshBasicMaterial(); const nameP=mesh(new THREE.PlaneGeometry(.5,.19),nameMat,.85,1.63,-1.2,cab);nameP.rotation.y=-.35; /* nazar boncuğu */ const nazar=new THREE.Group();nazar.position.set(.34,2.86,-1.46);cab.add(nazar); box(.007,.3,.007,DARK,0,-.15,0,nazar); [[.062,0x1746c9],[.042,0xffffff],[.027,0x58b7ea],[.012,0x0a0a0a]].forEach(([r,c],i)=>mesh(new THREE.CircleGeometry(r,22),flat(c),0,-.36,i*.002,nazar)); /* dolmuş içi aksesuarları */
const chrome=gloss(0xd8dde4),steel=(r,L,x_,y,z,axis)=>{const o=rod(r,L,chrome,x_,y,z,cab);if(axis)o.rotation[axis]=Math.PI/2;return o};
for(const x_ of[-.27,.27]){steel(.018,3.9,x_,2.78,1.55,"x");for(const z of[.55,2,3.45]){steel(.012,.24,x_,2.9,z);mesh(new THREE.TorusGeometry(.05,.009,6,14),0xffc629,x_,2.62,z+.3,cab);box(.012,.11,.012,DARK,x_,2.71,z+.3,cab)}}
for(const z of[.55,3.1])steel(.022,2.1,.27,1.96,z);
box(.34,.008,3.8,0x17191e,0,.935,1.6,cab);for(let z=-.2;z<3.4;z+=.22)box(.32,.006,.025,0x8a9099,0,.942,z,cab);
for(const x_ of[-1.2,1.2])box(.03,.03,4.4,flat(x_<0?0x36c7ff:0xff3fa4),x_,2.97,1.3,cab);
for(let x_=-1.15;x_<=1.16;x_+=.046)box(.022,.022,.022,0xe8b84a,x_,1.475,-.99,cab);
box(.62,.02,.3,0x6b1f2a,-.62,1.53,-1.34,cab);
const sticker=(t,bg,w_,x_,y,z,ry=0)=>{const o=panelMesh(w_,w_*.2,textTex([t],bg,"#fff",512,100),x_,y,z,cab);o.rotation.y=ry;return o};
sticker("ÜCRETİ PEŞİN UZATIN","#b3151b",.8,.7,2.74,-1.47);
sticker("İNECEK VAR DEYİNİZ","#14519f",.9,0,2.72,3.55,Math.PI);
sticker("MAŞALLAH","#0e4d2c",.5,-1.19,2.8,.3,Math.PI/2);
sticker("SİGARA İÇİLMEZ","#b3151b",.6,1.19,2.8,1.2,-Math.PI/2);
box(.34,.11,.05,0x0c0d10,.12,1.33,-.99,cab);panelMesh(.18,.05,textTex(["FM 98.4"],"#062b16","#59ff9a",256,72),.1,1.34,-.96,cab);
for(const x_ of[-.02,.25])ball(.018,.018,.014,chrome,x_,1.32,-.96,cab);
for(let i=0;i<22;i++){const a=i/22*6.283;ball(.014,.014,.014,0xd88a1c,.2+Math.cos(a)*.055,2.33+Math.sin(a)*.13,-1.37,cab)}
box(.008,.1,.008,0xb4233d,.2,2.15,-1.37,cab);

/* aynalar */ const mirrorRT=new THREE.WebGLRenderTarget(384,128); const rearCam=new THREE.PerspectiveCamera(34,3,.4,230); rearCam.position.set(0,2.45,4.1);rearCam.rotation.y=Math.PI;bus.add(rearCam); const mirrorMat=new THREE.MeshBasicMaterial({map:mirrorRT.texture,side:THREE.DoubleSide,fog:false}); function mirrorAt(w,h,x,y,z,ry){ const g=new THREE.Group();g.position.set(x,y,z);g.rotation.y=ry;cab.add(g); box(w+.04,h+.04,.035,DARK,0,0,-.022,g); mesh(new THREE.PlaneGeometry(w,h),mirrorMat,0,0,0,g).scale.x=-1;return g; } const topMirror=mirrorAt(.52,.17,-.14,2.6,-1.3,0); for(const sx of[-1,1]){mirrorAt(.24,.3,sx*1.52,1.98,-1.3,-sx*.42);box(.3,.03,.03,DARK,sx*1.35,1.85,-1.34,cab)} /* sağ kapı */ const door=new THREE.Group();cab.add(door); box(.07,.88,.88,paint,0,1.33,0,door);box(.075,.3,.7,DARK,0,1.25,0,door); for(const z of[-.42,.42])box(.08,.95,.06,paint,0,2.24,z,door); box(.08,.07,.9,paint,0,2.68,0,door);box(.04,.04,.2,gloss(0xd8dde4),-.06,1.66,.2,door); door.position.set(1.25,0,-.975); /* koltuklar */ const SEATS=[[.75,.2]]; for(const z of[.85,1.65,2.45,3.22])for(const x of[.92,.5,-.92,-.5])SEATS.push([x,z]); function seat(x,z){ box(.4,.11,.4,0x7a1f2b,x,1.33,z,cab);box(.4,.62,.09,0x7a1f2b,x,1.66,z+.23,cab); box(.3,.06,.1,0xe7dcc0,x,1.99,z+.23,cab);box(.08,.4,.08,DARK,x,1.1,z,cab); } SEATS.forEach(([x,z])=>seat(x,z));seat(-.62,.32); const SHIRTS=[0xc0453f,0x2f6dbd,0x2b8a5f,0x7d52ab,0xd9822b,0x2f3743,0xc94f8a,0xb8a37a]; const SKINS=[0xeec39a,0xd09a6a,0xab7249],HAIR=[0x1a120c,0x4a2f1a,0x8d8d8d,0x2b1d12]; function head(y,z,skin,parent){ const hair=pick(HAIR); ball(.125,.145,.125,skin,0,y,z,parent);ball(.135,.1,.135,hair,0,y+.085,z+.012,parent); for(const x of[-.042,.042])ball(.014,.014,.008,0x141414,x,y+.015,z-.122,parent); ball(.02,.028,.022,skin,0,y-.025,z-.125,parent); } function sitter(){ const g=new THREE.Group(),shirt=pick(SHIRTS),skin=pick(SKINS); rod(.17,.5,shirt,0,1.66,.02,g).scale.z=.11;ball(.19,.09,.12,shirt,0,1.9,.02,g); for(const x of[-.09,.09]){box(.13,.12,.38,0x2b3242,x,1.43,-.15,g);box(.11,.42,.12,0x2b3242,x,1.18,-.32,g)} for(const x of[-.19,.19])box(.075,.4,.09,shirt,x,1.68,-.03,g).rotation.x=.4; head(2.08,0,skin,g);return g; } /* gösterge paneli */ const dialCanvas=document.createElement("canvas");dialCanvas.width=512;dialCanvas.height=256; const dialTex=new THREE.CanvasTexture(dialCanvas); const dial=mesh(new THREE.PlaneGeometry(.44,.22),new THREE.MeshBasicMaterial({map:dialTex}),EYE.x,1.6,-1.03,cab);dial.rotation.x=-.3;dial.scale.set(1.15,1.15,1); box(.5,.035,.14,DARK,EYE.x,1.71,-1.11,cab); /* direksiyon */ const WHEEL={x:EYE.x,y:1.33,z:-.8,tilt:-.65,r:.3}; const wheelTilt=new THREE.Group();wheelTilt.position.set(WHEEL.x,WHEEL.y,WHEEL.z);wheelTilt.rotation.x=WHEEL.tilt;cab.add(wheelTilt); const wheel=new THREE.Group();wheelTilt.add(wheel); mesh(new THREE.TorusGeometry(WHEEL.r,.032,12,44),gloss(0x141519),0,0,0,wheel); box(.58,.05,.03,DARK,0,0,0,wheel);box(.05,.3,.03,DARK,0,-.15,0,wheel); ball(.085,.075,.035,gloss(0x23262e),0,0,.01,wheel);ball(.028,.028,.01,flat(0xffc629),0,0,.046,wheel); /* vites kolu */ const LEVER={x:-.1,y:1.17,z:-.86,len:.44}; box(.24,.14,.34,0x2d313a,LEVER.x,1.11,LEVER.z,cab); const lever=new THREE.Group();lever.position.set(LEVER.x,LEVER.y,LEVER.z);cab.add(lever); ball(.07,.05,.07,0x0d0e11,0,.02,0,lever); rod(.016,LEVER.len,gloss(0xc8cfd8),0,LEVER.len/2,0,lever); ball(.052,.047,.052,gloss(0x15161a),0,LEVER.len,0,lever); const cap_=mesh(new THREE.CircleGeometry(.038,24),new THREE.MeshBasicMaterial({map:canvasTex(128,128,g=>{ g.fillStyle="#eee";g.fillRect(0,0,128,128);g.strokeStyle="#222";g.lineWidth=5;g.beginPath(); for(const x of[30,64,98]){g.moveTo(x,38);g.lineTo(x,90)}g.moveTo(30,64);g.lineTo(98,64);g.stroke(); g.fillStyle="#111";g.font="bold 23px system-ui";g.textAlign="center"; [["1",30,30],["3",64,30],["5",98,30],["2",30,114],["4",64,114],["R",98,114]].forEach(([t,x,y])=>g.fillText(t,x,y)); })}),0,LEVER.len+.048,0,lever);cap_.rotation.x=-Math.PI/2; /* şoförün kolları */ const UP=new THREE.Vector3(0,1,0),vA=new THREE.Vector3(),vB=new THREE.Vector3(),vD=new THREE.Vector3(),vE=new THREE.Vector3(); function limb(o,a,b,r){ vD.subVectors(b,a);const L=vD.length();o.position.copy(a).add(b).multiplyScalar(.5); o.scale.set(r,L,r);o.quaternion.setFromUnitVectors(UP,vD.normalize()); } function arm(sx){ const upper=mesh(rodGeo,0x3b5578,0,0,0,cab),fore=mesh(rodGeo,SKINS[1],0,0,0,cab); const elbow=ball(.052,.052,.052,0x3b5578,0,0,0,cab),hand=ball(.052,.038,.062,SKINS[1],0,0,0,cab); return{sx,upper,fore,elbow,hand,pos:new THREE.Vector3(EYE.x+sx*.25,1.45,-.8)}; } const armL=arm(-1),armR=arm(1); function poseArm(a){ vA.set(EYE.x+a.sx*.27,1.62,.08); vE.copy(vA).add(a.pos).multiplyScalar(.5);vE.y-=.16;vE.x+=a.sx*.1; limb(a.upper,vA,vE,.058);limb(a.fore,vE,a.pos,.04); a.elbow.position.copy(vE);a.hand.position.copy(a.pos); } function rimPoint(angle,out){ const x=Math.cos(angle)*WHEEL.r,y=Math.sin(angle)*WHEEL.r; return out.set(WHEEL.x+x,WHEEL.y+y*Math.cos(WHEEL.tilt),WHEEL.z+y*Math.sin(WHEEL.tilt)); } /* ================= duraklar ================= */ const stopName=k=>STOPS[k%STOPS.length]; function makePerson(){ const g=new THREE.Group(),shirt=pick(SHIRTS),skin=pick(SKINS),legs=pick([0x2c3343,0x4a4036,0x243a5e]); for(const x of[-.11,.11]){rod(.085,.8,legs,x,.42,0,g);box(.15,.08,.27,0x17181c,x,.04,-.04,g)} rod(.21,.62,shirt,0,1.13,0,g).scale.z=.14;ball(.23,.1,.15,shirt,0,1.44,0,g); for(const x of[-.27,.27]){rod(.052,.56,shirt,x,1.14,0,g);ball(.045,.055,.045,skin,x,.83,0,g)} head(1.66,0,skin,g);scene.add(g);return g; } const stations=new Map(); const roofMat=new THREE.MeshPhongMaterial({color:0x1f6fd1,specular:0x666666}); function buildStop(k){ const g=new THREE.Group(); box(3.6,.1,40,0x50555e,7.05,-.04,0,g); for(let z=-18;z<=18;z+=4)box(.14,.02,2,0xffd21f,5.45,.02,z,g); box(.16,.02,36,0xffd21f,8.65,.02,0,g); box(2.4,.18,14,0xc2bcb0,10,.03,-9,g); for(const z of[-5.7,-11.3])rod(.06,2.4,0x39414f,10.9,1.2,z,g); box(2,.1,6.2,roofMat,10.25,2.45,-8.5,g);box(.05,1.3,5.4,GLASS,11.05,1.35,-8.5,g); box(.45,.09,4,0x8a5a33,10.65,.6,-8.5,g); rod(.07,3.4,0x39414f,9.2,1.7,-12,g); const tex=textTex([stopName(k),"D U R A K"],"#14519f","#ffffff",512,256); const sign=panelMesh(2.6,1.3,tex,9.2,3.7,-12,g);sign.rotation.y=-.35; scene.add(g); const waiting=[],n=1+(Math.random()*4|0); for(let i=0;i<n;i++){ const m=makePerson(); g.add(m);m.position.set(9.3+Math.random()*.8,.12,-(1+i*1.3+Math.random()*.4));m.rotation.y=Math.PI*.8+Math.random()*.4; waiting.push({mesh:m,dest:k+1+(Math.random()*Math.random()*4|0)}); } stations.set(k,{group:g,waiting,sign}); } function removeStop(k){ const st=stations.get(k);scene.remove(st.group);st.sign.material.map.dispose();st.sign.material.dispose();st.sign.geometry.dispose();stations.delete(k); } /* ================= ses ================= */ let ac=null,master=null,au=null,muted=false; function engineBuffer(ref){ const sr=ac.sampleRate,cycle=120/ref,N=12,len=Math.floor(sr*cycle*N); const buf=ac.createBuffer(1,len,sr),d=buf.getChannelData(0),amp=[1,.78,.92,.7]; for(let c=0;c<N;c++)for(let k=0;k<4;k++){ const start=Math.floor((c+k/4+(Math.random()-.5)*.012)*cycle*sr+len),a=amp[k]*(.88+Math.random()*.24); const n=Math.floor(sr*.09);let noise=0; for(let i=0;i<n;i++){ const t=i/sr;noise+=(Math.random()*2-1-noise)*.45; d[(start+i)%len]+=a*Math.min(1,t*900)*(.75*Math.sin(6.283*58*t)*Math.exp(-t*42)+.45*Math.sin(6.283*117*t)*Math.exp(-t*60) +.25*Math.sin(6.283*310*t)*Math.exp(-t*110)+.8*noise*Math.exp(-t*190)); } } let peak=0,mean=0;for(let i=0;i<len;i++)mean+=d[i];mean/=len; for(let i=0;i<len;i++){d[i]-=mean;peak=Math.max(peak,Math.abs(d[i]))} for(let i=0;i<len;i++)d[i]*=.9/peak; return buf; } function loopSrc(buffer,out){const s_=ac.createBufferSource();s_.buffer=buffer;s_.loop=true;const g=ac.createGain();g.gain.value=0;s_.connect(g);g.connect(out);s_.start();return{src:s_,gain:g.gain}} let noiseBuf=null; function initAudio(){ if(ac){ac.resume?.();return} try{ ac=new(window.AudioContext||window.webkitAudioContext)(); const comp=ac.createDynamicsCompressor();comp.connect(ac.destination); master=ac.createGain();master.gain.value=muted?0:.9;master.connect(comp); const bus_=ac.createGain();bus_.gain.value=0;bus_.connect(master); const shaper=ac.createWaveShaper(),curve=new Float32Array(1024); for(let i=0;i<1024;i++){const x=i/511.5-1;curve[i]=Math.tanh(x*2.2)} shaper.curve=curve;shaper.connect(bus_); const lp=ac.createBiquadFilter();lp.type="lowpass";lp.frequency.value=700;lp.Q.value=.8;lp.connect(shaper); const body=ac.createBiquadFilter();body.type="peaking";body.frequency.value=105;body.gain.value=8;body.Q.value=1.1;body.connect(lp); noiseBuf=ac.createBuffer(1,ac.sampleRate*2,ac.sampleRate); const nd=noiseBuf.getChannelData(0);for(let i=0;i<nd.length;i++)nd[i]=Math.random()*2-1; const roadLp=ac.createBiquadFilter();roadLp.type="lowpass";roadLp.frequency.value=420;roadLp.connect(master); const sub=ac.createOscillator(),subG=ac.createGain();subG.gain.value=0;sub.connect(subG);subG.connect(master);sub.start(); au={bus:bus_.gain,lp,low:loopSrc(engineBuffer(900),body),high:loopSrc(engineBuffer(2700),body),road:loopSrc(noiseBuf,roadLp),sub,subG:subG.gain}; }catch(e){ac=null} } function tune(throttle){ if(!au)return; const t=ac.currentTime,set=(p,v_)=>p.setTargetAtTime(v_,t,.04),mix=clamp((rpm-1300)/1700,0,1); set(au.low.src.playbackRate,rpm/900);set(au.high.src.playbackRate,rpm/2700); set(au.low.gain,Math.cos(mix*1.5708));set(au.high.gain,Math.sin(mix*1.5708)*.85); set(au.lp.frequency,(450+rpm*.3+throttle*1700)*(1+save.mod.egzoz*.6)); set(au.bus,paused?0:(.2+throttle*.16+rpm/30000)*(1+save.mod.egzoz*.25)); set(au.sub.frequency,rpm/30);set(au.subG,paused?0:.035+throttle*.035); set(au.road.gain,paused?0:Math.min(.16,Math.abs(v)*.006)); } function beep(freq,dur,type="square",vol=.07,delay=0){ if(!ac)return; const o=ac.createOscillator(),g=ac.createGain(),t=ac.currentTime+delay; o.type=type;o.frequency.value=freq;g.gain.setValueAtTime(vol,t);g.gain.exponentialRampToValueAtTime(.001,t+dur); o.connect(g);g.connect(master);o.start(t);o.stop(t+dur); } function hiss(freq,dur,vol){ if(!ac)return; const s_=ac.createBufferSource(),f=ac.createBiquadFilter(),g=ac.createGain(),t=ac.currentTime; s_.buffer=noiseBuf;f.type="bandpass";f.frequency.value=freq;f.Q.value=.9; g.gain.setValueAtTime(vol,t);g.gain.exponentialRampToValueAtTime(.001,t+dur); s_.connect(f);f.connect(g);g.connect(master);s_.start(t);s_.stop(t+dur); } /* ================= oyun durumu ================= */ let s=0,x=0,v=0,rpm=800,steer=0,playing=false,paused=false,doorOpen=false,doorT=0,doorA=0,nextStop=0,hitCool=0,shake=0,hornCool=0,braking=false,throttle=0,now=0,beepT=0; let onboard=[]; const gearbox={col:1,row:0,clutch:false}; const GEARS=[["1","3","5"],["N","N","N"],["2","4","R"]];
/* ================= görünüm ================= */
let outer=makeCar("minibus",0xffc629);outer.position.z=.95;outer.visible=false;bus.add(outer);
let chase=false,yaw=0,pitch=0;
function setColor(){paint.color.setHex(COLORS[save.color]);outer.userData.paint.color.setHex(COLORS[save.color]);markColor()}
function setName(){nameMat.map?.dispose();nameMat.map=textTex([save.name||"Dolmuş"],"#14213d","#ffd34d",256,96);nameMat.needsUpdate=true}
setColor();setName();
const otogar=panelMesh(6,2,textTex(["OTOGAR"],"#14519f","#ffffff",512,160),0,0,0);
const lot=new THREE.Group();scene.add(lot);
const paintLine=(w,d,c,x_,q,r=0)=>{const o=box(w,.012,d,flat(c),x_,.028,-q,lot);o.rotation.y=r;return o};
for(let q=-26,n=1;q<=18;q+=4.4,n++){
  paintLine(7,.18,0xffffff,12.6,q,.45);
  if(q<16){const t=mesh(new THREE.PlaneGeometry(1.3,1.3),new THREE.MeshBasicMaterial({map:textTex(["P"+n],"#14519f","#fff",128,128)}),13.5,.035,-(q+2.2),lot);t.rotation.x=-Math.PI/2}
}
paintLine(.25,50,0xffd21f,8.4,-3);paintLine(.25,50,0xffd21f,16.8,-3);
paintLine(13,.55,0xffffff,1.7,27);
for(let x_=-4.6;x_<=8;x_+=1.3)paintLine(.65,3,0xffffff,x_,31);
for(const q of[8,20]){paintLine(.3,3,0xffffff,3.5,q);paintLine(.3,1.6,0xffffff,3.05,q+1.6,-.65);paintLine(.3,1.6,0xffffff,3.95,q+1.6,.65)}
const ground=mesh(new THREE.PlaneGeometry(6,2.4),new THREE.MeshBasicMaterial({map:textTex(["OTOGAR ÇIKIŞI"],"#44484f","#ffd21f",512,200)}),2,.034,-15,lot);ground.rotation.x=-Math.PI/2;
function resize(){renderer.setSize(innerWidth,innerHeight);camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix()}
addEventListener("resize",resize);resize();
addEventListener("mousemove",e=>{yaw=-(e.clientX/innerWidth-.5)*2.4;pitch=-(e.clientY/innerHeight-.5)*1.1});

let toastT=0;
function toast(msg,dur=2.6){$("toast").textContent=msg;$("toast").style.opacity=1;toastT=dur}
const flash=document.createElement("div");
flash.style.cssText="position:fixed;inset:0;z-index:4;pointer-events:none;opacity:0;background:radial-gradient(ellipse at 50% 58%,rgba(255,250,220,.75),transparent 55%)";
document.body.appendChild(flash);
const fightBox=document.createElement("div");
fightBox.className="hud panel hidden";fightBox.style.cssText="left:50%;top:12%;transform:translateX(-50%);width:min(320px,80vw);text-align:center;font-weight:800";
fightBox.innerHTML='<div id="fWord" style="font-size:28px;color:#ffc629;min-height:40px"></div>Sen <progress id="fMe" max="100" style="width:100%"></progress>Öteki şoför <progress id="fHim" max="100" style="width:100%"></progress><div><kbd>K</kbd> tuşuna art arda bas · <kbd>Esc</kbd> vazgeç</div>';
document.body.appendChild(fightBox);

/* ================= kontroller ================= */
const keys={};
const gearName=()=>GEARS[gearbox.row+1][gearbox.col];
function start(){
  if(playing)return;
  save.name=$("nm").value.trim()||"Yadigâr";persist();setName();$("nm").blur();
  initAudio();playing=true;$("start").classList.add("hidden");$("ui").classList.remove("hidden");
  toast("Otogardan çık: E ile 1. vites, sonra W",6);
}
$("start").querySelector(".go").addEventListener("click",start);
[...$("colors").children].forEach((e,i)=>e.addEventListener("click",()=>{save.color=i;setColor();persist()}));
const lv=(n,p)=>["Stok","Seviye 1","Seviye 2","Seviye 3"].map((a,i)=>[a,i?p[i-1]:0]).slice(0,n);
const MODS=[
 ["motor","🔧 Motor",lv(4,[300,800,1600])],
 ["turbo","🌀 Turbo",[["Yok",0],["Küçük turbo",600],["Büyük turbo",1500]]],
 ["egzoz","💨 Egzoz",[["Stok",0],["Spor",250],["Açık egzoz",500]]],
 ["fren","🛑 Fren",lv(4,[200,500,1000])],
 ["susp","🔩 Süspansiyon",[["Stok",0],["Spor yay",350],["Basık",700]]],
 ["lastik","🛞 Lastik",[["Standart",0],["Spor",300],["Yarış",800]]],
 ["koltuk","💺 Ek koltuk",lv(4,[400,900,1800])],
 ["boya","🎨 Boya",["Sarı","Mavi","Kırmızı","Beyaz","Yeşil","Siyah","Mor","Turuncu"].map((a,i)=>[a,i<5?0:250])],
 ["jant","⭕ Jant",[["Gümüş",0],["Siyah",150],["Altın",400],["Kırmızı",250]],[0xb9c0c9,0x23252a,0xd9a82e,0xc8202a]],
 ["film","🕶️ Cam filmi",[["Açık",0],["Füme",100],["Ayna mavi",200]],[0x5d7890,0x0a0d12,0x1d63b8]],
 ["neon","✨ Alt neon",[["Yok",0],["Mavi",200],["Pembe",200],["Yeşil",200]],[0,0x1e9bff,0xff2fa0,0x2dff7a]],
 ["yazi","✍️ Arka yazı",[["Yok",0],["Rabbim korusun",50],["Yolların ustası",50],["Acelen ne gülüm",50]]],
 ["doseme","🪑 Döşeme",[["Bordo",0],["Siyah deri",200],["Lacivert",150],["Krem",250]],[0x7a1f2b,0x1b1b20,0x1f3566,0xc9b48c]],
 ["kilif","☸️ Direksiyon",[["Siyah",0],["Kahve deri",80],["Kırmızı",80]],[0x141519,0x5a3418,0xa3151f]],
 ["ambiyans","💡 İç ambiyans",[["Neon karışık",0],["Buz mavisi",150],["Mor gece",250],["Kızıl",200],["Parti (renk döner)",600]],[[0x36c7ff,0xff3fa4],[0x9fe8ff,0x36a0ff],[0x9b4dff,0x5a1fd6],[0xff3020,0xff8a1f],[0xffffff,0xffffff]]],
 ["korna","📯 Korna",[["Havalı çift",0],["Dat dat",100],["Melodili",300],["Tır kornası",500]]],
 ["muzik","📻 Teyp",[["Kapalı",0],["Oyun havası",150],["Arabesk tınısı",150]]]
];
const UPKEYS=["motor","fren","koltuk"];
save.mod=Object.assign({turbo:0,egzoz:0,susp:0,lastik:0,jant:0,film:0,neon:0,yazi:0,doseme:0,kilif:0,ambiyans:0,korna:0,muzik:0},save.mod);
save.own=save.own||{};
const current=k=>UPKEYS.includes(k)?save[k]:k==="boya"?save.color:save.mod[k];
const boostF=()=>1+save.motor*.13+save.mod.turbo*.1;
const owned=(k,i,p)=>!p||(UPKEYS.includes(k)?i<=save[k]:(save.own[k]||[]).includes(i));
const cabLight=new THREE.PointLight(0x36c7ff,.5,6);cabLight.position.set(0,2.6,.8);cab.add(cabLight);
function applyMods(){
  const m=save.mod,val=k=>MODS.find(a=>a[0]===k)[3][m[k]];
  bus.remove(outer);outer=makeCar("minibus",COLORS[save.color]);outer.position.z=.95;outer.visible=chase;bus.add(outer);
  const glass=GLASS.clone();glass.color.setHex(val("film"));const rim=gloss(0xb9c0c9),jant=new THREE.MeshPhongMaterial({color:val("jant"),specular:0xaaaaaa,shininess:90});
  outer.traverse(o=>{if(o.material===GLASS)o.material=glass;else if(o.material===rim)o.material=jant});
  if(m.neon){const n=mesh(new THREE.PlaneGeometry(3.4,6.6),new THREE.MeshBasicMaterial({color:val("neon"),transparent:true,opacity:.45,depthWrite:false,blending:THREE.AdditiveBlending}),0,.05,0,outer);n.rotation.x=-Math.PI/2}
  if(m.yazi)panelMesh(1.5,.22,textTex([MODS.find(a=>a[0]==="yazi")[2][m.yazi][0]],"#111419","#ffd21f",512,80),0,2.2,2.82,outer);
  if(m.turbo)box(.5,.1,.5,0x14161b,0,1.38,-2.3,outer);
  if(m.egzoz)for(const sx of[-.75,-.5].slice(0,m.egzoz))rod(.09,.35,gloss(0xd8dde4),sx,.42,2.75,outer).rotation.x=Math.PI/2;
  mat(0x7a1f2b).color.setHex(val("doseme"));gloss(0x141519).color.setHex(val("kilif"));
  const [a,b]=val("ambiyans");flat(0x36c7ff).color.setHex(a);flat(0xff3fa4).color.setHex(b);cabLight.color.setHex(a);
  bus.position.y=-m.susp*.07;
}
let sel=0,beat=0,beatT=0;
function ambience(dt){
  if(save.mod.ambiyans===4){const hue=(now*.15)%1;flat(0x36c7ff).color.setHSL(hue,1,.6);flat(0xff3fa4).color.setHSL((hue+.5)%1,1,.6);cabLight.color.setHSL(hue,1,.6)}
  const m=save.mod.muzik;if(!m||!playing||paused)return;
  beatT-=dt;if(beatT>0)return;beatT=m===1?.22:.38;beat++;
  const tune_=m===1?[0,1,4,5,4,1,0,0,5,7,8,7,5,4,1,0]:[7,8,7,5,4,0,5,4,1,0,1,4,1,0,0,0];
  beep(294*2**(tune_[beat%16]/12),beatT*.9,"triangle",.045);
  if(beat%4===0)beep(73,.16,"sine",.14);else if(beat%2===0)hiss(2500,.05,.07);
}
function drawGarage(){
  $("gMoney").textContent=save.money+" ₺";
  $("upgrades").innerHTML=MODS.map(([k,title,opts],r)=>'<div style="padding:7px;border-radius:8px;border:2px solid '+(r===sel?"#ffc629":"transparent")+'"><b>'+title+'</b><div style="display:flex;flex-wrap:wrap;gap:5px;margin-top:4px">'+opts.map(([n,p],i)=>{
    const on=current(k)===i,has=owned(k,i,p);
    return '<span data-r="'+r+'" data-i="'+i+'" style="cursor:pointer;padding:3px 8px;border-radius:6px;font-size:13px;background:'+(on?"#ffc629;color:#111":"#22334f")+'">'+n+(has?"":" · "+p+" ₺")+'</span>'}).join("")+'</div></div>').join("");
}
function buy(r,i){
  const [k,,opts]=MODS[r],o=opts[i];if(!o)return;sel=r;const p=o[1];
  if(!owned(k,i,p)){
    if(UPKEYS.includes(k)&&i!==save[k]+1){toast("Önce bir alt seviyeyi al");return}
    if(save.money<p){beep(140,.2);toast("Para yetmiyor kaptan");return}
    save.money-=p;(save.own[k]=save.own[k]||[]).push(i);beep(660,.12,"sine",.1);beep(990,.18,"sine",.1,.12);
  }
  if(UPKEYS.includes(k))save[k]=Math.max(save[k],i);else if(k==="boya"){save.color=i;setColor()}else save.mod[k]=i;
  applyMods();persist();drawGarage();if(k==="korna"){hornCool=0;horn()}
}
function garageKey(k){
  const n=MODS.length,key=MODS[sel][0];
  if(k==="ArrowUp"||k==="ArrowDown"){sel=(sel+(k==="ArrowUp"?n-1:1))%n;drawGarage()}
  else if(k==="ArrowLeft"||k==="ArrowRight"||k==="Enter"){
    const len=MODS[sel][2].length;garagePick=garageRow===sel?garagePick:current(key);garageRow=sel;
    if(k==="Enter")buy(sel,garagePick);else{garagePick=(garagePick+(k==="ArrowLeft"?len-1:1))%len;const [name,p]=MODS[sel][2][garagePick];toast(name+(owned(key,garagePick,p)?"":" · "+p+" ₺")+" — Enter",3)}
  }
}
let garageRow=-1,garagePick=0;
$("upgrades").addEventListener("click",e=>{const b=e.target.closest("[data-i]");if(b)buy(+b.dataset.r,+b.dataset.i)});
applyMods();
function garage(){
  if(!paused&&Math.abs(v)>.5){toast("Sanayiye girmek için dur");return}
  paused=!paused;$("garage").classList.toggle("hidden",!paused);if(paused)drawGarage();
}
function selector(){
  flashT=.45;beep(1500,.03,"square",.04);beep(1500,.03,"square",.04,.18);
  const front=cars.filter(c=>c.s>s&&c.s-s<50&&Math.abs(c.x-x)<2).sort((a,b)=>a.s-b.s)[0];
  if(!front){toast("Önünde selektör yapacak kimse yok");return}
  const free=[front.lane-1,front.lane+1].filter(l=>l>=0&&l<3&&!cars.some(c=>c!==front&&c.lane===l&&Math.abs(c.s-front.s)<12));
  if(free.length){front.lane=pick(free);toast("Yol verdi 👍")}else toast("Kaçacak yeri yok")
}
function door_(){
  if(doorOpen){doorOpen=false;hiss(1800,.4,.2);return}
  if(Math.abs(v)>.4){toast("Kapı için tam dur");return}
  if(Math.abs(s-stopS(nextStop))>9||x<5.6){toast("Durak cebine gir (sağdaki sarı çizgili yer)");return}
  doorOpen=true;boardT=.5;hiss(1400,.5,.25);
}
addEventListener("keydown",e=>{
  const k=e.code;
  if(!playing){
    if(k==="Enter"){start();e.preventDefault()}
    else if(k==="ArrowUp"||k==="ArrowDown"){save.color=(save.color+(k==="ArrowUp"?COLORS.length-1:1))%COLORS.length;setColor();e.preventDefault()}
    return;
  }
  if(k.startsWith("Arrow")||k==="Space")e.preventDefault();
  if(paused){
    if(k==="KeyG"||k==="Escape")garage();else garageKey(k);
    return;
  }
    keys[k]=true;
  if(e.repeat)return;
  if(k==="KeyE")shiftGear(1);
  else if(k==="KeyQ")shiftGear(-1);
  else if(k==="KeyT")door_();
  else if(k==="KeyH"||k==="Space")horn();
  else if(k==="KeyF")selector();
  else if(k==="KeyK")fightKey();
  else if(k==="Escape"&&fight)endFight(null);
  else if(k==="KeyV"){chase=!chase;toast(chase?"Dış kamera":"Şoför koltuğu")}
  else if(k==="KeyG")garage();
  else if(k==="KeyM"){muted=!muted;if(master)master.gain.value=muted?0:.9;toast(muted?"Ses kapalı":"Ses açık")}
  else if(k==="KeyC"){yaw=pitch=0}
});
addEventListener("keyup",e=>{keys[e.code]=false});
addEventListener("blur",()=>{for(const k in keys)keys[k]=false});
function airTone(f,dur,delay=0,vol=.09){
  if(!ac)return;const t=ac.currentTime+delay,g=ac.createGain(),lp=ac.createBiquadFilter();
  lp.type="lowpass";lp.frequency.value=2600;lp.Q.value=2;
  g.gain.setValueAtTime(.001,t);g.gain.exponentialRampToValueAtTime(vol,t+.03);g.gain.setValueAtTime(vol,t+dur-.06);g.gain.exponentialRampToValueAtTime(.001,t+dur);
  for(const d of[-9,0,8]){const o=ac.createOscillator();o.type="sawtooth";o.frequency.setValueAtTime(f*.93,t);o.frequency.exponentialRampToValueAtTime(f,t+.06);o.detune.value=d;o.connect(lp);o.start(t);o.stop(t+dur)}
  lp.connect(g);g.connect(master);
}
const HORNS=[
  [[370,.5,0],[466,.5,0]],
  [[440,.14,0],[554,.14,0],[440,.32,.2],[554,.32,.2]],
  [[392,.16,0],[523,.16,.17],[659,.16,.34],[587,.16,.51],[784,.45,.68]],
  [[155,1.1,0],[196,1.1,0],[233,1.1,0]]
];
function horn(){
  if(hornCool>0)return;const n=HORNS[save.mod.korna];
  hornCool=Math.max(...n.map(a=>a[1]+a[2]))+.1;n.forEach(([f,d,w])=>airTone(f,d,w));hiss(3000,.2,.06);
  for(const c of cars)if(c.s>s&&c.s-s<30&&Math.abs(c.x-x)<2&&Math.random()<.4){c.lane=c.lane===2?1:c.lane+1}
}

/* ================= kavga ================= */
let fight=null,flashT=0,boardT=0;
function fightKey(){
  if(fight){
    fight.him-=7+Math.random()*5;shake=.15;$("fWord").textContent=pick(["PAT!","BAM!","GÜM!","ŞAK!"]);beep(90+Math.random()*60,.09,"sawtooth",.15);
    if(fight.him<=0)endFight(true);return;
  }
  if(Math.abs(v)>1){toast("Kavga için önce dur");return}
  const c=cars.filter(c=>Math.abs(c.s-s)<14&&Math.abs(c.x-x)<5).sort((a,b)=>Math.abs(a.s-s)-Math.abs(b.s-s))[0];
  if(!c){toast("Yakında kavga edecek şoför yok");return}
  v=0;doorOpen=false;c.v=0;const man=makePerson();
  fight={car:c,man,me:100,him:100,t:0,hitT:1};fightBox.classList.remove("hidden");
  $("fWord").textContent=pick(["“Önüne baksana!”","“Ne korna çalıyorsun?”","“İn aşağı!”"]);
}
function endFight(won){
  const f=fight;fight=null;fightBox.classList.add("hidden");scene.remove(f.man);
  f.car.cool=6;f.car.s=Math.max(f.car.s,s+14);f.car.v=f.car.base;
  if(won===true){save.money+=50;toast("Öteki şoför özür diledi. +50 ₺")}
  else if(won===false){save.money=Math.max(0,save.money-50);toast("Dayağı yedin, gözlük kırıldı. −50 ₺")}
  else toast("“Hadi neyse, Allah'a havale ettim.”");
  persist();
}
function tickFight(dt){
  const f=fight;if(!f)return;f.t+=dt;f.hitT-=dt;
  if(f.hitT<=0){f.hitT=.55+Math.random()*.5;f.me-=9;shake=.25;beep(70,.12,"sawtooth",.15);$("fWord").textContent=pick(["ÇAT!","TOK!","OFF!"])}
  f.man.position.set(x+Math.sin(f.t*7)*.35,.02,-4.2+Math.max(0,Math.sin(f.t*9))*.5);
  f.man.rotation.set(0,Math.PI,Math.sin(f.t*11)*.12);
  $("fMe").value=f.me;$("fHim").value=f.him;
  if(f.me<=0)endFight(false);
}

/* ================= sürüş ================= */
const TOP={"1":9,"2":16,"3":24,"4":32,"5":41},PULL={"1":6.4,"2":5,"3":3.8,"4":2.9,"5":2.2},LOW={"3":5,"4":10,"5":15};
let hintText="",hd=0,roll=0,rollV=0,latA=0,shiftT=0,showT=0,skidT=0;
function drive(dt){
  shiftT=Math.max(0,shiftT-dt);showT=Math.max(0,showT-dt);skidT-=dt;gearbox.clutch=shiftT>0;
  const gas=keys.KeyW||keys.ArrowUp,brk=keys.KeyS||keys.ArrowDown,left=keys.KeyA||keys.ArrowLeft,right=keys.KeyD||keys.ArrowRight;
  const g=gearName(),engaged=g!=="N"&&!gearbox.clutch,boost=boostF();
  throttle=gas&&!doorOpen?1:0;braking=!!brk;hintText="";
  if(engaged&&throttle){
    if(g==="R"){if(v>-5)v-=3*dt}
    else if(v<TOP[g]*boost){
      let a=PULL[g]*boost;
      if(v<(LOW[g]||0)){a*=.22;hintText="Motor bayılıyor, Q ile vites küçült"}
      v+=a*(1-.35*clamp(v/(TOP[g]*boost),0,1))*dt;
    }
  }
  if(engaged&&g!=="R"&&v>TOP[g]*boost*.9)hintText=g==="5"?"":"E ile vites yükselt";
  if(engaged&&g!=="R"&&v>TOP[g]*boost)v-=5*dt;
  const drag=(.2+Math.abs(v)*.008+(braking?10+save.fren*2:0))*dt;
  v=Math.abs(v)<=drag?0:v-Math.sign(v)*drag;
  if(gas&&doorOpen)hintText="Önce kapıyı kapat (T)";
  else if(gas&&g==="N")hintText="Boştasın: E ile vites tak";
  const want=engaged?800+clamp(Math.abs(v)/(g==="R"?5:TOP[g]*boost),0,1.05)*3600:800+throttle*2800;
  rpm+=(want-rpm)*Math.min(1,dt*(shiftT>0?12:7));
  // direksiyon: yavaş döner, bırakınca toplar; hız arttıkça teker açısı daralır
  const inp=(right?1:0)-(left?1:0);
  steer+=clamp(inp-steer,-(inp?2.2:3.2)*dt,(inp?2.2:3.2)*dt);
  const delta=steer*.55/(1+Math.abs(v)*.07);
  let yr=v*Math.tan(delta)/3.2;
  const grip=7+save.mod.susp+save.mod.lastik*1.3,want_a=Math.abs(yr*v);
  if(want_a>grip){yr*=grip/want_a;v-=Math.sign(v)*1.2*dt;hintText="Lastikler bağırıyor, yavaşla!";if(skidT<=0){hiss(1100,.25,.18);skidT=.2}}
  latA+=(yr*v-latA)*Math.min(1,dt*8);
  const bend=(curve(s+6)-2*curve(s)+curve(s-6))/36;
  hd+=(yr-bend*v*.55)*dt;
    hd=clamp(hd,-1.2,1.2);
  x+=v*Math.sin(hd)*dt;
  s=Math.max(-20,s+v*Math.cos(hd)*dt);
  const lo=-7.4,hi=edge(s)+1.7;
  if(x<lo){x=lo;v*=1-dt}
  if(x>hi){x=hi;v*=1-dt}
}
const ORDER=["R","N","1","2","3","4","5"],SLOT={R:[2,1],N:[1,0],"1":[0,-1],"2":[0,1],"3":[1,-1],"4":[1,1],"5":[2,-1]};
function shiftGear(d){
  if(shiftT>0)return;
  const i=ORDER.indexOf(gearName())+d,n=ORDER[i];if(!n)return;
  if(n==="R"&&v>1){toast("Giderken geri vites olmaz!");hiss(900,.3,.2);return}
  if(d<0&&TOP[n]&&v>TOP[n]*boostF()*1.15){toast("Yavaşla, şanzımanı dağıtacaksın!");hiss(900,.3,.2);return}
  [gearbox.col,gearbox.row]=SLOT[n];shiftT=.22;showT=.8;gearbox.clutch=true;
  beep(160,.05,"square",.05);hiss(2200,.12,.08);if(save.mod.turbo&&d>0)hiss(4200,.45,.08*save.mod.turbo);
}
function traffic(dt){
  for(const c of cars){
    c.cool=Math.max(0,c.cool-dt);
    let want=c.base;
    for(const o of cars)if(o!==c&&o.lane===c.lane&&o.s>c.s&&o.s-c.s<14)want=Math.min(want,o.v*.9);
    const gap=s-3.6-(c.s+c.mesh.userData.len/2);
    if(gap>-1&&gap<14&&Math.abs(c.x-x)<2.2)want=Math.min(want,Math.max(0,v*.9-(gap<3?3:0)));
    if(fight&&fight.car===c)want=0;
    c.v+=clamp(want-c.v,-9*dt,3*dt);c.s+=c.v*dt;
    c.x+=clamp(LANES[c.lane]-c.x,-2.4*dt,2.4*dt);
    if(c.s<s-60){c.s=s+220+Math.random()*120;c.lane=Math.random()*3|0;c.x=LANES[c.lane];c.v=c.base}
    else if(c.s>s+370){c.s=s-45;c.lane=Math.random()*2|0;c.x=LANES[c.lane]}
    const h=c.mesh.userData.len/2;
    if(c.s-h<s+1.7&&c.s+h>s-3.6&&Math.abs(c.x-x)<(c.mesh.userData.wid+2.4)/2){
      const ahead=c.s>s-1;
      c.s=ahead?s+1.75+h:s-3.65-h;
      if(c.cool<=0){
        c.cool=3;hitCool=1;shake=.5;save.money=Math.max(0,save.money-20);persist();hiss(500,.5,.6);
        toast("Çarptın! −20 ₺ · Durup K ile hesap sor",3);
      }
      if(ahead){c.v=Math.max(c.v,v+2);v*=.3}else c.v=Math.max(0,v-1);
    }
  }
}
function stops(dt){
  const ps=stations.get(nextStop);
  if(ps&&!ps.done&&s-stopS(nextStop)>5){ps.done=true;if(ps.waiting.length&&!ps.served&&onboard.length<8+save.koltuk*2&&Math.random()<.7)curseAt(ps)}
  while(s-stopS(nextStop)>14){
    
    doorOpen=false;nextStop++;
  }
  for(const k of[nextStop,nextStop+1])if(!stations.has(k))buildStop(k);
  for(const k of[...stations.keys()])if(s-stopS(k)>90)removeStop(k);
  const k=nextStop,st=stations.get(k);
  if(doorOpen){
    boardT-=dt;
    if(boardT<=0){
      boardT=.6;
      const off=onboard.findIndex(p=>p.dest<=k),cap=8+save.koltuk*2;
      if(off>=0){bus.remove(onboard[off].mesh);onboard.splice(off,1);beep(520,.08,"sine",.08)}
      else if(st.waiting.length&&onboard.length<cap){
        st.served=true;const p=st.waiting.shift();st.group.remove(p.mesh);
        const used=new Set(onboard.map(o=>o.seat));let seat_=0;while(used.has(seat_))seat_++;
        const m=sitter();m.position.set(SEATS[seat_][0],0,SEATS[seat_][1]);bus.add(m);
        onboard.push({mesh:m,dest:p.dest,seat:seat_});
        const fare=10+5*(p.dest-k);save.money+=fare;save.carried++;persist();
        toast("Yolcu bindi: +"+fare+" ₺");beep(880,.07,"sine",.1);beep(1320,.1,"sine",.08,.07);
      }else toast(onboard.length>=cap?"Dolmuş dolu · T ile kapıyı kapat":"Tamamdır kaptan · T ile kapıyı kapat",1);
    }
  }
}
/* ================= çizim ================= */
const CURSES=["Allah belanı versin!","Hay senin ehliyetine tüküreyim!","Öküz! Burası durak!","Kör müsün be adam?!","Lan dingil, dursana!","Eşek herif, bir saattir bekliyoruz!","Hay senin dolmuşuna da sana da!","Şerefsiz, boş boş geçiyor!"];
function curseAt(st){
  const line=pick(CURSES);toast("🤬 Yolcu: “"+line+"”",3.5);st.angry=true;
  if(!muted&&window.speechSynthesis){const u=new SpeechSynthesisUtterance(line);u.lang="tr-TR";u.rate=1.2;u.pitch=.8+Math.random()*.5;speechSynthesis.cancel();speechSynthesis.speak(u)}
}
function place(o,q,lx){o.position.x=curve(q)-curve(s)+lx;o.position.z=s-q}
function world(dt){
  drawRoad(s);
  for(const d of dashes){const q=Math.floor(s/8)*8+(d.i-6)*8;place(d.o,q,d.lx);d.o.rotation.y=-roadA(q)}
  for(const g of scenery){
    const u=g.userData;while(u.s<s-40)u.s+=SPAN;
    place(g,u.s,0);g.rotation.y=-roadA(u.s);g.visible=!(u.side>0&&u.s>-55&&u.s<65);
  }
  for(const[k,st]of stations){place(st.group,stopS(k),0);
    if(st.angry)st.waiting.forEach((p,i)=>{p.mesh.position.y=.12+Math.abs(Math.sin(now*9+i))*.18;p.mesh.rotation.z=Math.sin(now*14+i)*.14})}
  place(lot,0,0);lot.visible=s<80;
  place(otogar,34,0);otogar.position.x+=17;otogar.position.y=3;otogar.visible=s<60;
  for(const c of cars){
    place(c.mesh,c.s,c.x);c.mesh.rotation.y=-roadA(c.s)-(LANES[c.lane]-c.x)*.05;
    for(const w of c.mesh.userData.wheels)w.rotation.x-=c.v*dt/c.mesh.userData.r;
    c.mesh.userData.brake.color.setHex(c.v<c.base*.8?0xff2a1a:0x7a0d0d);
  }
  bus.position.x=x;bus.rotation.y=-roadA(s)-hd;
  
  for(const w of outer.userData.wheels)w.rotation.x-=v*dt/outer.userData.r;
  outer.userData.brake.color.setHex(braking?0xff2a1a:0x7a0d0d);
}
function cockpit(dt){
  wheel.rotation.z=-steer*2.8;
  doorA+=((doorOpen?1:0)-doorA)*Math.min(1,dt*6);door.position.z=-.975+doorA*.9;door.position.x=1.25+doorA*.09;
  nazar.rotation.z=Math.sin(now*2.3)*.06-steer*Math.min(v,20)*.015;
  const g=gearbox;lever.rotation.z+=((1-g.col)*.3-lever.rotation.z)*Math.min(1,dt*14);
  lever.rotation.x+=(g.row*.34-lever.rotation.x)*Math.min(1,dt*14);
  if(g.clutch){const top=new THREE.Vector3(0,LEVER.len,0).applyEuler(lever.rotation).add(lever.position);armR.pos.lerp(top,.35)}
  else armR.pos.lerp(rimPoint(.4-steer*.9,vB),.35);
  armL.pos.lerp(rimPoint(2.74-steer*.9,vB),.35);poseArm(armL);poseArm(armR);
  drawDial();
  dialTex.needsUpdate=true;
}
let odo=184250;
function drawDial(){
  const c=dialCanvas.getContext("2d"),kmh=Math.abs(v)*3.6;
  c.fillStyle="#101216";c.fillRect(0,0,512,256);c.textAlign="center";c.textBaseline="middle";
  const gauge=(cx,cy,R,val,max,step,label,red,div=1)=>{
    c.fillStyle="#050608";c.strokeStyle="#aab2bd";c.lineWidth=6;c.beginPath();c.arc(cx,cy,R,0,7);c.fill();c.stroke();
    for(let n=0;n<=max;n+=step/2){const a=2.36+n/max*4.71,big=n%step===0,co=Math.cos(a),si=Math.sin(a);
      c.strokeStyle=n>=red?"#ff4030":"#eef";c.lineWidth=big?4:2;c.beginPath();c.moveTo(cx+co*(R-7),cy+si*(R-7));c.lineTo(cx+co*(R-(big?19:13)),cy+si*(R-(big?19:13)));c.stroke();
      if(big){c.fillStyle=n>=red?"#ff4030":"#fff";c.font="bold "+Math.round(R*.14)+"px system-ui";c.fillText(n/div,cx+co*(R-32),cy+si*(R-32))}}
    c.fillStyle="#9aa3b2";c.font="14px system-ui";c.fillText(label,cx,cy+R*.33);
    const a=2.36+clamp(val/max,0,1)*4.71;c.strokeStyle="#ff6a1a";c.lineWidth=5;c.beginPath();c.moveTo(cx-Math.cos(a)*14,cy-Math.sin(a)*14);c.lineTo(cx+Math.cos(a)*(R-14),cy+Math.sin(a)*(R-14));c.stroke();
    c.fillStyle="#333a46";c.beginPath();c.arc(cx,cy,10,0,7);c.fill();
  };
  gauge(135,128,120,kmh,180,20,"km/h",140);
  gauge(387,128,100,rpm,6000,1000,"x1000 dev/dk",4500,1000);
  c.fillStyle="#1d2b1f";c.fillRect(92,186,86,22);c.fillStyle="#8dffb0";c.font="bold 17px monospace";c.fillText(String(Math.floor(odo+s/1000)).padStart(6,"0"),135,198);
  c.fillStyle="#ffc629";c.font="bold 38px system-ui";c.fillText(gearName(),261,42);
  c.font="bold 13px system-ui";c.fillStyle="#fff";c.fillText("YAKIT ▮▮▮▮▯",261,218);c.fillText("HARARET 90°",261,238);
  c.fillStyle=doorOpen?"#ff4030":"#2a303a";c.fillText("KAPI",261,80);
  const hc=$("cluster");if(hc)hc.getContext("2d").drawImage(dialCanvas,0,0);
}
function drawShifter(){
  const g=gearbox,X=[35,75,115];
  let h='<path d="M35 35V115M75 35V115M115 35V115M35 75H115" stroke="#8793a8" stroke-width="7" fill="none" stroke-linecap="round"/>';
  [["1",35,22],["3",75,22],["5",115,22],["2",35,138],["4",75,138],["R",115,138]].forEach(([t,a,b])=>h+='<text x="'+a+'" y="'+b+'" fill="#fff" text-anchor="middle" font-weight="800">'+t+'</text>');
  $("hsvg").innerHTML=h+'<circle cx="'+X[g.col]+'" cy="'+(75+g.row*40)+'" r="12" fill="#ffc629"/>';
}
function hud(){
  $("money").textContent=save.money+" ₺";$("pax").textContent=onboard.length+" / "+(8+save.koltuk*2);
  $("gear").textContent=gearName();$("spd").textContent=Math.round(Math.abs(v)*3.6);
  const r=$("rpm").firstElementChild;r.style.width=clamp(rpm/45,0,100)+"%";r.style.background=rpm>3500?"#ff5a36":"#57e09a";
  $("hint").textContent=hintText;
  const st=stations.get(nextStop),d=stopS(nextStop)-s,off=onboard.filter(p=>p.dest<=nextStop).length;
  $("stopName").textContent=stopName(nextStop);
  $("stopInfo").textContent=Math.max(0,Math.round(d))+" m · "+st.waiting.length+" binecek, "+off+" inecek";
  $("bar").firstElementChild.style.width=clamp(100-d/GAP*100,0,100)+"%";
  $("off").textContent=d<50&&x<5.6?"Sağdaki cebe yanaş →":"";
  $("shifter").classList.toggle("hidden",showT<=0);if(showT>0)drawShifter();
}
let last=performance.now();
function frame(t){
  requestAnimationFrame(frame);
  const dt=Math.min(.05,Math.max(0,(t-last)/1000));last=t;
  if(playing&&!paused){
    now+=dt;
    if(fight){v=0;tickFight(dt)}else drive(dt);
    traffic(dt);stops(dt);
    hornCool-=dt;shake=Math.max(0,shake-dt);flashT=Math.max(0,flashT-dt);
    if(toastT>0){toastT-=dt;if(toastT<=0)$("toast").style.opacity=0}
  }else if(!stations.has(0))stops(0);
  world(dt);cockpit(dt);ambience(dt);tune(throttle);
  flash.style.opacity=flashT>0&&(flashT>.3||flashT<.15)?1:0;
  cab.visible=!chase;outer.visible=chase;for(const p of onboard)p.mesh.visible=!chase;
  const j=shake*(Math.random()-.5)*.12;
  if(chase){camera.position.set(j,5.4,12);camera.rotation.set(-.24+pitch*.4,yaw,0)}
  else{camera.position.set(EYE.x+j,EYE.y+j,0);camera.rotation.set(pitch-.1,yaw,0)}
  hud();
  if(!chase){const vis=cab.visible;cab.visible=false;renderer.setRenderTarget(mirrorRT);renderer.render(scene,rearCam);cab.visible=vis}
  renderer.setRenderTarget(null);renderer.render(scene,camera);
}
x=3.5;
requestAnimationFrame(frame);
</script>
</body>
</html>
