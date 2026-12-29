# aerospace---visualize-AI
An interactive Aerospace visualizer that showcases aircraft, spacecraft, and aerospace systems through engaging 3D - visualizations and Animations . Designed to explore flight concept aerodynamics and space technology in an educational and visually interactive way BY AI.
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Aerospace 3D Visualizer</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{background:#070b16;color:#e6ecff;font:14px/1.5 system-ui,sans-serif;overflow:hidden;height:100vh;height:100dvh}
canvas{display:block}
header{position:fixed;top:0;left:0;right:0;padding:12px 16px;pointer-events:none}
h1{font-size:18px;letter-spacing:.04em}
nav{display:flex;gap:6px;flex-wrap:wrap;margin-top:8px;pointer-events:auto}
button{background:#141d36;color:#e6ecff;border:1px solid #2b3a63;border-radius:8px;padding:6px 12px;cursor:pointer;font:inherit}
button.on{background:#3d7bff;border-color:#3d7bff}
#panel{position:fixed;left:12px;bottom:12px;width:min(360px,calc(100vw - 24px));max-height:62vh;overflow:auto;background:#0e1529e8;border:1px solid #2b3a63;border-radius:12px;padding:14px}
#panel h2{font-size:15px;margin-bottom:4px}
#panel p{color:#aab6d8;margin-bottom:8px}
label{display:block;margin-top:6px}
input[type=range]{width:100%}
.row{display:flex;gap:6px;flex-wrap:wrap;margin-top:8px}
.stat{font-variant-numeric:tabular-nums;margin-top:8px}
.row button,#ctrl button{padding:4px 9px}
#panel{font-size:13px;width:min(300px,calc(100vw - 24px));max-height:46vh;padding:10px}
#hide{float:right;padding:2px 8px}
#panel.min>:not(#hide,#title){display:none}
#panel.min{width:auto}#panel.min h2{margin-right:70px}
#ctrl.two{display:grid;grid-template-columns:1fr 1fr 1fr;gap:4px 6px;font-size:12px}
#ctrl.two label{grid-column:span 3;display:grid;grid-template-columns:105px 1fr;margin:0}
#ctrl.two .stat{grid-column:span 3;margin:0}
@media (max-aspect-ratio:1/1){nav{flex-wrap:nowrap;overflow-x:auto}nav button{flex:none}}
.tag{position:fixed;transform:translate(-50%,-50%);background:#000a;border:1px solid #3d7bff;border-radius:6px;padding:1px 7px;font-size:12px;pointer-events:none;white-space:nowrap}
</style>
</head>
<body>
<header>
  <h1>Aerospace 3D Visualizer</h1>
  <nav id="nav"></nav>
</header>
<div id="panel"><button id="hide">Hide</button><h2 id="title">Loading 3D engine…</h2><p id="desc"></p><div id="ctrl"></div>
  <div class="row"><button id="spin" class="on">360°</button><button id="pause">Pause</button><button id="labels">Labels</button><button id="wire">Wireframe</button></div>
</div>

<script type="importmap">
{"imports":{"three":"https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js",
"three/addons/":"https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/"}}
</script>
<script type="module">
import * as THREE from 'three';
import {OrbitControls} from 'three/addons/controls/OrbitControls.js';
const V=(x=0,y=0,z=0)=>new THREE.Vector3(x,y,z), $=id=>document.getElementById(id);

// ---------- Basic setup ----------
const renderer=new THREE.WebGLRenderer({antialias:true});
renderer.setPixelRatio(Math.min(Math.max(devicePixelRatio,1.5),2.5)); // extra-sharp edges
renderer.shadowMap.enabled=true; renderer.shadowMap.type=THREE.PCFSoftShadowMap;
renderer.setSize(innerWidth,innerHeight);
document.body.prepend(renderer.domElement);
const scene=new THREE.Scene();
const camera=new THREE.PerspectiveCamera(45,innerWidth/innerHeight,.1,500);
const controls=new OrbitControls(camera,renderer.domElement);
controls.enableDamping=true;
scene.add(new THREE.HemisphereLight(0xbfd4ff,0x202030,1.4));
const sun=new THREE.DirectionalLight(0xffffff,2); sun.position.set(5,8,6); scene.add(sun);
const resize=()=>{camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight)};
addEventListener('resize',resize);

// stars
const starPos=new Float32Array(4500);
for(let i=0;i<1500;i++){const p=V().randomDirection().multiplyScalar(150+Math.random()*100);starPos.set([p.x,p.y,p.z],i*3)}
const starGeo=new THREE.BufferGeometry(); starGeo.setAttribute('position',new THREE.BufferAttribute(starPos,3));
const starField=new THREE.Points(starGeo,new THREE.PointsMaterial({size:.5,color:0xffffff}));scene.add(starField);

// ---------- Helpers ----------
const mat=(c,o={})=>new THREE.MeshStandardMaterial({color:c,metalness:.35,roughness:.45,...o});
function mesh(geo,m,parent,x=0,y=0,z=0){const o=new THREE.Mesh(geo,m);o.position.set(x,y,z);parent.add(o);return o}
const cyl=(r1,r2,h)=>new THREE.CylinderGeometry(r1,r2,h,32);
// flat wing from top-view points [x (nose is +x), z (span)]
function wing(pts,th,m,parent,y=0){
  const s=new THREE.Shape(pts.map(p=>new THREE.Vector2(p[0],p[1])));
  const g=new THREE.ExtrudeGeometry(s,{depth:th,bevelEnabled:false}); g.rotateX(Math.PI/2);
  return mesh(g,m,parent,0,y,0);
}
const mirror=pts=>[...pts,...pts.slice().reverse().map(p=>[p[0],-p[1]])];
// cylinder or cone lying along the x axis
const tube=(front,back,len,m,p,x,y=0,z=0)=>{const o=mesh(cyl(front,back,len),m,p,x,y,z);o.rotation.z=-Math.PI/2;return o};
function fin(pts,m,parent,z=0){
  const g=new THREE.ExtrudeGeometry(new THREE.Shape(pts.map(p=>new THREE.Vector2(...p))),{depth:.06,bevelEnabled:false});
  return mesh(g,m,parent,0,0,z);
}
function streaks(group,n,spread){
  const m=new THREE.MeshBasicMaterial({color:0x8fb4ff,transparent:true,opacity:.35});
  const list=[...Array(n)].map(()=>mesh(new THREE.BoxGeometry(.8,.012,.012),m,group,(Math.random()-.5)*30,(Math.random()-.5)*spread,(Math.random()-.5)*spread));
  return (dt,v)=>list.forEach(s=>{s.position.x-=v*dt;if(s.position.x<-15)s.position.x=15});
}
function slider(label,min,max,val,step,onInput){
  const l=document.createElement('label'), span=document.createElement('span'), i=document.createElement('input');
  Object.assign(i,{type:'range',min,max,step,value:val});
  const upd=()=>{span.textContent=label+': '+i.value;onInput(+i.value)};
  i.oninput=upd; l.append(span,i); $('ctrl').append(l); upd();
}
function button(text,fn){const b=document.createElement('button');b.textContent=text;b.onclick=fn;$('ctrl').append(b);return b}
function readout(){const d=document.createElement('div');d.className='stat';$('ctrl').append(d);return d}

// roll, pitch and yaw sliders; returns a function that steers an aircraft smoothly
function steering(){
  $('ctrl').className='two';
  let roll=0,pitch=0,yaw=0,a=0,b=0,c=0;
  slider('Roll (°)',-45,45,0,1,v=>roll=v); slider('Pitch (°)',-25,25,0,1,v=>pitch=v); slider('Yaw (°)',-30,30,0,1,v=>yaw=v);
  const inputs=[...$('ctrl').querySelectorAll('input')].slice(-3);
  button('Level flight',()=>inputs.forEach(i=>{i.value=0;i.oninput()}));
  return (obj,dt,t)=>{
    const k=Math.min(dt*3,1),d=Math.PI/180; a+=(roll-a)*k; b+=(pitch-b)*k; c+=(yaw-c)*k;
    obj.rotation.set(a*d+Math.sin(t*.6)*.02,-c*d,b*d,'YZX');
  };
}

// ---------- Scenes ----------
// Each returns {update(dt,t), tags:[[name, object, offset]]}
const SCENES={
'Airliner':{cam:[7,4,8],
 desc:'Swept wings delay compressibility drag near the speed of sound. Turbofans push a large mass of air to make thrust.',
 build(g){
  const craft=new THREE.Group(); g.add(craft);
  const white=mat(0xe8eefc), blue=mat(0x3d7bff), dark=mat(0x222a3d);
  tube(.45,.45,5,white,craft,0);
  const nose=mesh(new THREE.SphereGeometry(.45,32,16),white,craft,2.5); nose.scale.x=1.8;
  tube(.45,.1,1.6,white,craft,-3.3);
  wing(mirror([[1,0],[-1.3,4.2],[-1.9,4.2],[-.8,0]]),.09,white,craft,-.1);
  wing(mirror([[-2.9,0],[-3.9,1.6],[-4.3,1.6],[-3.8,0]]),.06,white,craft,.1);
  fin([[-2.6,.3],[-3.9,1.9],[-4.4,1.9],[-3.9,.2]],blue,craft,-.03);
  const fans=[-1.5,1.5].map(z=>{
    tube(.3,.24,1.1,blue,craft,.45,-.5,z);
    const fan=new THREE.Group(); fan.position.set(1.02,-.5,z); craft.add(fan);
    for(let i=0;i<6;i++){const b=mesh(new THREE.BoxGeometry(.03,.5,.07),dark,fan);b.rotation.x=i*Math.PI/6}
    return fan;
  });
  const wind=streaks(g,80,10);
  let thrust=60; slider('Thrust (%)',0,100,60,5,v=>thrust=v);
  const steer=steering();
  return {tags:[['Cockpit',craft,V(2.9,.6,0)],['Wing: lift',craft,V(-1,.2,3.5)],['Turbofan: thrust',craft,V(.5,-1,1.5)],['Vertical stabilizer: yaw',craft,V(-4,2.1,0)]],
   update(dt,t){fans.forEach(f=>f.rotation.x+=dt*thrust*.25);steer(craft,dt,t);craft.position.y=Math.sin(t)*.08;wind(dt,thrust*.2)}};
 }},
'Fighter Jet':{cam:[6,4,7],
 desc:'A delta wing and twin tails favour speed and agility. The afterburner sprays extra fuel into the exhaust for a burst of thrust.',
 build(g){
  const craft=new THREE.Group(); g.add(craft);
  const grey=mat(0x8a96ad), dark=mat(0x30384c);
  tube(.35,.42,3.6,grey,craft,0);
  tube(.02,.35,1.8,grey,craft,2.7);
  const can=mesh(new THREE.SphereGeometry(.28,32,16),mat(0x66d9ff,{transparent:true,opacity:.65}),craft,1.2,.3);can.scale.set(2.4,1,1);
  wing(mirror([[1.3,0],[-1.4,2.6],[-1.9,2.6],[-1.6,0]]),.07,grey,craft);
  wing(mirror([[-1.3,0],[-2.2,1.3],[-2.5,1.3],[-2.2,0]]),.05,dark,craft,.02);
  [-1,1].forEach(s=>{const h=new THREE.Group();h.position.z=s*.3;h.rotation.x=s*.35;craft.add(h);fin([[-.8,.2],[-1.9,1.3],[-2.3,1.3],[-2,.2]],dark,h)});
  tube(.3,.26,.4,dark,craft,-2);
  const flame=tube(.24,0,1.6,new THREE.MeshBasicMaterial({color:0xff8a2a,transparent:true,opacity:.8}),craft,-3);
  const wind=streaks(g,120,10);
  let power=.6; slider('Throttle',0,1,.6,.05,v=>power=v);
  const steer=steering();
  return {tags:[['Canopy',craft,V(1.4,.8,0)],['Delta wing',craft,V(-1,.2,2.2)],['Afterburner',craft,V(-3.2,.6,0)]],
   update(dt,t){const l=power*(1+Math.random()*.15);flame.scale.set(1,l+.01,1);flame.position.x=-2.2-.8*l;
    steer(craft,dt,t);wind(dt,6+power*24)}};
 }},
'Rocket Launch':{cam:[13,3,20],
 desc:'Launch pad to Moon landing. Turn on X-ray to see the systems inside.',
 build(g){
  $('ctrl').className='two';
  renderer.toneMapping=THREE.ACESFilmicToneMapping;
  const rand=(a,b)=>a+Math.random()*(b-a), clamp=(v,a=0,b=1)=>Math.max(a,Math.min(b,v));
  const ramp=(T,a,b)=>{const k=clamp((T-a)/(b-a));return k*k*(3-2*k)};
  const lerp=THREE.MathUtils.lerp, group=(p)=>{const o=new THREE.Group();p.add(o);return o};
  function texture(w,h,draw){const c=document.createElement('canvas');c.width=w;c.height=h;draw(c.getContext('2d'),w,h);
    const x=new THREE.CanvasTexture(c);x.colorSpace=THREE.SRGBColorSpace;x.anisotropy=renderer.capabilities.getMaxAnisotropy();return x}
  const cylO=(r1,r2,h,open=false)=>new THREE.CylinderGeometry(r1,r2,h,64,1,open);
  const boxG=(x,y,z)=>new THREE.BoxGeometry(x,y,z);
  const basic=(color,o={})=>new THREE.MeshBasicMaterial({color,...o});

  // ----- textures -----
  const skinTex=texture(2048,1024,(x,w,h)=>{
    x.fillStyle='#eef0f3';x.fillRect(0,0,w,h);
    for(let i=0;i<9000;i++){x.fillStyle='rgba(90,100,115,'+Math.random()*.06+')';x.fillRect(Math.random()*w,Math.random()*h,rand(1,4),rand(3,30))}
    x.strokeStyle='rgba(60,70,85,.45)';x.lineWidth=2;
    for(let y=64;y<h;y+=128){x.beginPath();x.moveTo(0,y);x.lineTo(w,y);x.stroke();x.fillStyle='rgba(60,70,85,.5)';for(let i=8;i<w;i+=24)x.fillRect(i,y+6,3,3)}
    x.fillStyle='#15181d';x.fillRect(0,0,w,46);x.fillRect(0,h-90,w,90);
    x.save();x.fillStyle='#b3231c';x.font='bold 120px sans-serif';for(const u of [.2,.7]){x.save();x.translate(w*u,h*.5);x.rotate(-Math.PI/2);x.textAlign='center';x.fillText('AERO-1',0,40);x.restore()}x.restore();
  });
  function craters(x,w,h,n){
    for(let i=0;i<n;i++){const r=Math.pow(Math.random(),3)*w*.035+2,px=Math.random()*w,py=Math.random()*h;
      const gr=x.createRadialGradient(px-r*.25,py-r*.25,r*.1,px,py,r);
      gr.addColorStop(0,'rgba(60,60,62,.5)');gr.addColorStop(.75,'rgba(110,110,112,.25)');gr.addColorStop(.88,'rgba(225,225,222,.5)');gr.addColorStop(1,'rgba(150,150,150,0)');
      x.fillStyle=gr;x.beginPath();x.arc(px,py,r,0,7);x.fill()}
  }
  const moonTex=texture(2048,1024,(x,w,h)=>{x.fillStyle='#8d8c89';x.fillRect(0,0,w,h);
    for(let i=0;i<40;i++){x.fillStyle='rgba(55,57,62,.16)';x.beginPath();x.ellipse(Math.random()*w,Math.random()*h,rand(30,190),rand(20,110),rand(0,3),0,7);x.fill()}
    craters(x,w,h,1400);
    for(let i=0;i<30000;i++){x.fillStyle=Math.random()<.5?'rgba(255,255,255,.07)':'rgba(0,0,0,.09)';x.fillRect(Math.random()*w,Math.random()*h,2,2)}});
  const earthTex=texture(2048,1024,(x,w,h)=>{const sea=x.createLinearGradient(0,0,0,h);sea.addColorStop(0,'#1b4a86');sea.addColorStop(.5,'#0e3f8f');sea.addColorStop(1,'#1b4a86');x.fillStyle=sea;x.fillRect(0,0,w,h);
    const blob=(px,py,r,color,n)=>{x.fillStyle=color;for(let i=0;i<n;i++){x.beginPath();x.arc(px+rand(-r,r),py+rand(-r,r)*.6,rand(r*.05,r*.3),0,7);x.fill()}};
    for(let i=0;i<14;i++){const px=rand(0,w),py=rand(h*.18,h*.82),r=rand(60,170);blob(px,py,r,'#3f6b34',130);blob(px,py,r*.6,'#8a7a48',40)}
    for(let i=0;i<160;i++)blob(rand(0,w),rand(0,h),rand(20,90),'rgba(255,255,255,.09)',30);
    x.fillStyle='#eef4fa';x.fillRect(0,0,w,45);x.fillRect(0,h-45,w,45)});
  const puff=texture(128,128,(x)=>{const gr=x.createRadialGradient(64,64,4,64,64,62);gr.addColorStop(0,'rgba(255,255,255,.95)');gr.addColorStop(.5,'rgba(235,235,235,.45)');gr.addColorStop(1,'rgba(220,220,220,0)');x.fillStyle=gr;x.fillRect(0,0,128,128)});
  const concrete=texture(1024,1024,(x,w,h)=>{x.fillStyle='#77756f';x.fillRect(0,0,w,h);for(let i=0;i<40000;i++){x.fillStyle=Math.random()<.5?'rgba(255,255,255,.08)':'rgba(0,0,0,.12)';x.fillRect(Math.random()*w,Math.random()*h,3,3)}
    x.strokeStyle='rgba(30,30,30,.35)';x.lineWidth=3;for(let i=0;i<=w;i+=128){x.beginPath();x.moveTo(i,0);x.lineTo(i,h);x.moveTo(0,i);x.lineTo(w,i);x.stroke()}});

  // ----- lights -----
  const key=new THREE.DirectionalLight(0xfff2dd,1.6);key.position.set(14,16,12);key.castShadow=true;
  key.shadow.mapSize.set(2048,2048);Object.assign(key.shadow.camera,{left:-18,right:18,top:18,bottom:-18});key.shadow.bias=-.0005;g.add(key);
  const fire=new THREE.PointLight(0xff9a3c,0,40,1.5);g.add(fire);
  const shade=o=>o.traverse(m=>{if(m.isMesh&&!m.material.transparent){m.castShadow=m.receiveShadow=true}});

  // ----- launch pad -----
  const pad=group(g), steel=mat(0xb8422f,{metalness:.6}), grey=mat(0x777c85,{metalness:.7});
  mesh(cylO(45,45,.4),mat(0xffffff,{map:concrete,metalness:0,roughness:1}),pad,0,-7);
  mesh(cylO(3.6,4.6,.9),mat(0x9a978f),pad,0,-6.4);
  mesh(cylO(1.5,1.5,.04),mat(0x1b1b1b),pad,0,-5.93);
  const tower=group(pad);tower.position.x=-3.2;
  for(const x of [-.6,.6])for(const z of [-.6,.6])mesh(boxG(.14,13.5,.14),steel,tower,x,.3,z);
  for(let y=-5.5;y<7;y+=1.1){for(const z of [-.6,.6]){mesh(boxG(1.2,.08,.08),steel,tower,0,y,z);const d=mesh(boxG(1.62,.06,.06),steel,tower,0,y+.55,z);d.rotation.z=.74}
    for(const x of [-.6,.6])mesh(boxG(.08,.08,1.2),steel,tower,x,y,0)}
  mesh(cylO(.03,.06,2.5),grey,tower,0,8.3);
  const beacon=mesh(new THREE.SphereGeometry(.13,16,12),basic(0xff2222),tower,0,9.6);
  const arms=[-2.6,.8,3.8].map(y=>{const a=group(tower);a.position.set(.6,y,.6);mesh(boxG(2,.14,.14),grey,a,1,0,0);mesh(boxG(.25,.3,.5),grey,a,1.95,0,-.25);return a});
  const clamps=[0,1,2,3].map(i=>{const h=group(pad);h.rotation.y=i*Math.PI/2+Math.PI/4;const c=group(h);c.position.set(1.15,-5.9,0);mesh(boxG(.25,.9,.35),grey,c,0,.45,0);mesh(boxG(.45,.18,.3),grey,c,-.2,.9,0);return c});
  for(const [x,z] of [[8,-6],[-9,-7],[9,8]]){mesh(cylO(.08,.14,10),grey,pad,x,-2,z);mesh(boxG(.9,.35,.2),basic(0xfff6c8),pad,x,3,z)}
  for(const z of [-9,-11.5]){mesh(new THREE.SphereGeometry(1.1,32,24),mat(0xe8e8e8),pad,-6,-5.4,z)}
  shade(pad);

  // ----- rocket -----
  const rk=group(g), s1=group(rk), s2=group(rk), fair=[group(rk),group(rk)];
  const skins=[];
  const skin=()=>{const m=mat(0xffffff,{map:skinTex,metalness:.3,roughness:.35});skins.push(m);return m};
  mesh(cylO(.7,.7,5.5,true),skin(),s1,0,-2.25);
  mesh(cylO(.7,.7,.55,true),mat(0x1a1d23),s1,0,.77);
  for(let i=0;i<4;i++){const h=group(s1);h.rotation.y=i*Math.PI/2;fin([[.66,-3.6],[1.55,-5],[.66,-4.9]],mat(0x2b2f38),h,-.03)}
  mesh(cylO(.7,.7,2.6,true),skin(),s2,0,2.35);
  fair.forEach((f,i)=>{const start=i*Math.PI;
    const m=skin();m.side=THREE.DoubleSide;
    mesh(new THREE.CylinderGeometry(.75,.75,1.5,48,1,true,start,Math.PI),m,f,0,4.4);
    const m2=mat(0xf1f3f6,{side:THREE.DoubleSide,metalness:.3,roughness:.35});skins.push(m2);
    mesh(new THREE.LatheGeometry([[.75,0],[.71,.35],[.58,.7],[.36,1],[.12,1.18],[0,1.22]].map(p=>new THREE.Vector2(...p)),48,start,Math.PI),m2,f,0,5.15)});
  const bell=(p,y,r)=>{const b=group(p);b.position.y=y;
    mesh(new THREE.LatheGeometry([[r*.45,0],[r*.55,-r*.5],[r*.8,-r*1.2],[r,-r*1.9]].map(q=>new THREE.Vector2(...q)),48),mat(0x50545c,{metalness:.9,roughness:.3,side:THREE.DoubleSide}),b);return b};
  const e1=[[0,0],[.38,0],[-.38,0],[0,.38],[
