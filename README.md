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
renderer.setPixelRatio(Math.min(devicePixelRatio,2));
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
scene.add(new THREE.Points(starGeo,new THREE.PointsMaterial({size:.5,color:0xffffff})));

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
'Rocket Launch':{cam:[9,3,13],
 desc:'Newton’s third law: hot gas is thrown down, the rocket goes up. Dropping the empty first stage saves mass.',
 build(g){
  const white=mat(0xe8eefc), red=mat(0xff5a4d), dark=mat(0x2a3146);
  mesh(cyl(2,2.2,.3),dark,g,0,-3.2);
  const s1=new THREE.Group(), s2=new THREE.Group(); g.add(s1,s2);
  mesh(cyl(.55,.55,3),white,s1,0,-1.4);
  for(let i=0;i<4;i++){const h=new THREE.Group();h.rotation.y=i*Math.PI/2;s1.add(h);fin([[.5,-2],[1.3,-3],[.5,-2.9]],red,h,-.03)}
  mesh(cyl(.45,.55,.3),dark,s1,0,.25);
  mesh(cyl(.45,.45,1.5),white,s2,0,1.15);
  mesh(new THREE.ConeGeometry(.45,1.1,32),red,s2,0,2.45);
  const fm=new THREE.MeshBasicMaterial({color:0xffa32a,transparent:true,opacity:.85});
  const flame=p=>{const f=mesh(new THREE.ConeGeometry(.4,1.8,24),fm,p);f.rotation.x=Math.PI;f.visible=false;return f};
  const f1=flame(s1), f2=flame(s2); f1.position.y=-3.8; f2.position.y=-.5;
  $('ctrl').className='two';
  let time=-1,thrust=100,tilt=0;
  slider('Engine thrust (%)',40,100,100,5,v=>thrust=v);
  slider('Steering tilt (°)',-20,20,0,1,v=>tilt=v*Math.PI/180);
  button('Separate stage',()=>{if(time>=0&&time<6)time=6});
  button('🚀 Launch / reset',()=>{time=time<0?0:-1});
  const out=readout();
  return {tags:[['Payload fairing',s2,V(.7,2.6,0)],['Second stage',s2,V(.9,1.2,0)],['First stage',s1,V(1,-1.2,0)]],
   update(dt){
    if(time>=0)time=Math.min(time+dt*thrust/100,12);
    const t=Math.max(time,0), y=.12*Math.min(t,6)**2+Math.max(t-6,0)*1.44, sep=Math.max(t-6,0);
    const lean=time>0?tilt:0, x=y*Math.sin(lean)*.4;
    s2.position.set(x,y,0); s2.rotation.z=-lean; s1.position.set(x+sep*.35,y-sep*sep*.3,0); s1.rotation.z=-lean-sep*.12; s1.visible=s1.position.y>-12;
    f1.visible=time>=0&&t<6; f2.visible=t>6.4&&t<12;
    f1.scale.y=f2.scale.y=(1+Math.random()*.3)*thrust/100;
    camera.position.y+=y*.85-controls.target.y; controls.target.y=y*.85;
    out.textContent=time<0?'On the pad. Press Launch.':'T+'+t.toFixed(1)+' s · '+(t<6?'Stage 1 burning':t<12?'Stage separation, stage 2':'Coasting to orbit')+' (animation, not to scale)';
   }};
 }},
'Satellite Orbit':{cam:[0,6,14],
 desc:'A satellite is always falling, but moving sideways fast enough to keep missing Earth. Lower orbits are faster.',
 build(g){
  const c=document.createElement('canvas');c.width=1024;c.height=512;const x=c.getContext('2d');
  x.fillStyle='#14479c';x.fillRect(0,0,1024,512);
  x.fillStyle='#2f8f5b';for(let i=0;i<260;i++){x.beginPath();x.ellipse(Math.random()*1024,100+Math.random()*310,8+Math.random()*35,5+Math.random()*20,Math.random()*3,0,7);x.fill()}
  x.fillStyle='#fff';x.fillRect(0,0,1024,25);x.fillRect(0,487,1024,25);
  const tex=new THREE.CanvasTexture(c);tex.colorSpace=THREE.SRGBColorSpace;
  const earth=mesh(new THREE.SphereGeometry(3,64,48),mat(0xffffff,{map:tex,metalness:0,roughness:.9}),g);
  const plane=new THREE.Group();plane.rotation.x=.45;g.add(plane);
  const ring=mesh(new THREE.TorusGeometry(1,.004,6,200),new THREE.MeshBasicMaterial({color:0x66d9ff}),plane);ring.rotation.x=Math.PI/2;
  const sat=new THREE.Group();plane.add(sat);
  mesh(new THREE.BoxGeometry(.35,.35,.5),mat(0xd8a93a),sat);
  [-1,1].forEach(s=>mesh(new THREE.BoxGeometry(.9,.03,.4),mat(0x2b55c9),sat,s*.65));
  const dish=mesh(new THREE.ConeGeometry(.18,.14,24,1,true),mat(0xeeeeee,{side:THREE.DoubleSide}),sat,0,0,.35);dish.rotation.x=-Math.PI/2;
  let alt=550,a=0; const out=readout();
  button('🔍 Look inside the satellite',()=>load('Inside the Satellite'));
  slider('Altitude (km)',300,8000,550,50,v=>{alt=v;const r=6371+v,vel=Math.sqrt(398600/r),T=2*Math.PI*r/vel/60;
    out.textContent='Speed '+vel.toFixed(2)+' km/s · Period '+T.toFixed(0)+' min'});
  let pace=1;
  slider('Orbit tilt (°)',0,90,26,1,v=>plane.rotation.x=v*Math.PI/180);
  slider('Time speed (×)',0,5,1,.5,v=>pace=v);
  return {tags:[['Satellite (solar panels + dish)',sat,V(0,.6,0)]],
   update(dt){const R=3*(6371+alt)/6371;ring.scale.setScalar(R);
    a+=dt*pace*.8*Math.pow((6371+550)/(6371+alt),1.5);
    sat.position.set(Math.cos(a)*R,0,Math.sin(a)*R);sat.lookAt(0,0,0);earth.rotation.y+=dt*pace*.05}};
 }},
'Wind Tunnel':{cam:[0,0,11],
 desc:'Air over an airfoil (ideal 2D potential flow). Raise the angle of attack to add lift, until the flow separates and the wing stalls.',
 build(g){
  // Joukowski airfoil: a circle (centre mu, radius R) mapped by z = zeta + 1/zeta
  const mx=-.1,my=.08,R=Math.hypot(1-mx,my),beta=Math.asin(my/R);
  const pts=[...Array(120)].map((_,i)=>{const th=i/120*2*Math.PI,a=mx+R*Math.cos(th),b=my+R*Math.sin(th),d=a*a+b*b;return new THREE.Vector2(a+a/d,b-b/d)});
  const geo=new THREE.ExtrudeGeometry(new THREE.Shape(pts),{depth:1.6,bevelEnabled:false});geo.translate(0,0,-.8);
  const foil=new THREE.Group();g.add(foil);mesh(geo,mat(0xc9d4f0),foil);
  const N=700,pos=new Float32Array(N*3),col=new Float32Array(N*3),P=[];
  function spawn(p,anywhere){
    const x=anywhere?-6+Math.random()*12:-6, y=(Math.random()-.5)*6;
    // inverse map: pick the square-root branch that lies outside the circle
    const re=x*x-y*y-4, im=2*x*y, m=Math.hypot(re,im);
    const sr=Math.sqrt((m+re)/2), si=Math.sign(im||1)*Math.sqrt((m-re)/2);
    const a=[(x+sr)/2,(y+si)/2], b=[(x-sr)/2,(y-si)/2];
    const d=q=>Math.hypot(q[0]-mx,q[1]-my);
    [p.a,p.b]=d(a)>d(b)?a:b; p.z=(Math.random()-.5)*1.4; return p;
  }
  for(let i=0;i<N;i++)P.push(spawn({},true));
  const pg=new THREE.BufferGeometry();pg.setAttribute('position',new THREE.BufferAttribute(pos,3));pg.setAttribute('color',new THREE.BufferAttribute(col,3));
  g.add(new THREE.Points(pg,new THREE.PointsMaterial({size:.09,vertexColors:true})));
  let aoa=5,speed=70,al=0; const out=document.createElement('div');out.className='stat';
  const show=()=>{const stall=aoa>15;let cl=2*Math.PI*Math.sin(al+beta);if(stall)cl*=Math.max(.45,1-(aoa-15)*.08);
    const lift=.5*1.225*speed*speed*122*cl/1000;
    out.textContent='Cl ≈ '+cl.toFixed(2)+' · Lift ≈ '+lift.toFixed(0)+' kN on a 122 m² wing at sea level'+(stall?' · ⚠ STALL':'')};
  slider('Angle of attack (°)',-5,22,5,1,v=>{aoa=v;al=v*Math.PI/180;show()});
  slider('Airspeed (m/s)',30,120,70,5,v=>{speed=v;show()});
  $('ctrl').append(out);
  return {tags:[['Leading edge',foil,V(-2.3,.1,.8)],['Trailing edge',foil,V(2.1,0,.8)]],
   update(dt){
    foil.rotation.z=-al;
    const c=Math.cos(al),s=Math.sin(al),G=2*R*Math.sin(al+beta); // circulation / 2π
    const step=dt*speed/40/3;
    P.forEach((p,i)=>{
      let x,y,v=1;
      // work in the airfoil frame: flow arrives at angle al
      for(let k=0;k<3;k++){
        const u=p.a-mx,w=p.b-my,r2=u*u+w*w;
        const i2r=(u*u-w*w)/(r2*r2), i2i=-2*u*w/(r2*r2); // 1/(zeta-mu)^2
        const er=R*R*(c*i2r-s*i2i), ei=R*R*(c*i2i+s*i2r);
        const wr=c-er+G*w/r2, wi=-s-ei+G*u/r2;            // dW/dzeta
        const q=p.a*p.a+p.b*p.b, jr=1-(p.a*p.a-p.b*p.b)/(q*q), ji=2*p.a*p.b/(q*q); // dz/dzeta
        const j=Math.max(jr*jr+ji*ji,.04);
        v=Math.hypot(wr,wi)/Math.sqrt(j);
        p.a+=wr/j*step; p.b-=wi/j*step;
        const d=Math.hypot(p.a-mx,p.b-my); if(d<R*1.002){p.a=mx+(p.a-mx)*R*1.002/d;p.b=my+(p.b-my)*R*1.002/d}
      }
      const q=p.a*p.a+p.b*p.b; x=p.a+p.a/q; y=p.b-p.b/q;
      // rotate into the tunnel frame so the incoming air is horizontal
      let X=x*c+y*s, Y=-x*s+y*c;
      if(aoa>15&&X>-1&&X<5&&Y>-.3&&Y<1.6){const k=(aoa-15)*.04;X+=(Math.random()-.5)*k;Y+=(Math.random()-.5)*k*2}
      pos.set([X,Y,p.z],i*3);
      const h=Math.min(Math.max((v-.75)/.6,0),1); col.set([h,.45+.15*h,1-h*.9],i*3); // blue slow, orange fast
      if(X>6||Math.abs(Y)>4||!isFinite(X+Y))spawn(p,false);
    });
    pg.attributes.position.needsUpdate=pg.attributes.color.needsUpdate=true;
   }};
 }},
'Avionics & Mechanisms':{cam:[9,6.5,10],
 desc:'Cyan: sensor signals. Orange: commands.',
 build(g){
  $('ctrl').className='two';
  const wind=streaks(g,110,12);
  const ground=new THREE.GridHelper(80,40,0x2f8f5b,0x1c4a3a);ground.position.y=-4;g.add(ground);
  const craft=new THREE.Group();g.add(craft);
  const skin=mat(0x9fb4e0,{transparent:true,opacity:.25,depthWrite:false}), solid=mat(0xc9d4f0), dark=mat(0x222a3d);
  tube(.45,.45,5,skin,craft,0);
  const nose=mesh(new THREE.SphereGeometry(.45,32,16),skin,craft,2.5);nose.scale.x=1.8;
  tube(.45,.1,1.6,skin,craft,-3.3);
  wing(mirror([[1,0],[-1.3,4.2],[-1.9,4.2],[-.8,0]]),.07,skin,craft,-.1);
  wing(mirror([[-2.9,0],[-3.9,1.6],[-4.3,1.6],[-3.8,0]]),.05,skin,craft,.1);
  fin([[-2.6,.3],[-3.9,1.9],[-4.4,1.9],[-3.9,.2]],skin,craft,-.03);

  // hinged surface: hinge line a→b, extending "chord" units backwards
  function surface(a,b,chord){
    const A=V(...a),B=V(...b),d=B.clone().sub(A),back=V(-chord,0,0);
    const h=new THREE.Group();h.position.copy(A);craft.add(h);
    const p=[V(),d,d.clone().add(back),back];
    const geo=new THREE.BufferGeometry().setFromPoints([p[0],p[1],p[2],p[0],p[2],p[3]]);geo.computeVertexNormals();
    mesh(geo,mat(0xffa32a,{side:THREE.DoubleSide}),h);
    const axis=d.clone().normalize(); if(axis.z<0)axis.negate(); // same sign convention left and right
    return {set:r=>h.quaternion.setFromAxisAngle(axis,r),mid:A.clone().add(B).multiplyScalar(.5)};
  }
  const te=z=>-.8-1.1*Math.abs(z)/4.2; // wing trailing-edge x position
  const [ailR,ailL,flapR,flapL]=[[2.5,4],[-2.5,-4],[.6,2.3],[-.6,-2.3]].map(([z1,z2])=>surface([te(z1),-.14,z1],[te(z2),-.14,z2],.35));
  const elev=[1,-1].map(s=>surface([-3.82,.08,s*.2],[-4.29,.08,s*1.55],.3));
  const rud=surface([-3.9,.25,0],[-4.39,1.88,0],.35);

  // landing gear: [x, z]
  const gear=[[1.9,0],[-.6,.8],[-.6,-.8]].map(([x,z])=>{
    const h=new THREE.Group();h.position.set(x,-.35,z);craft.add(h);
    mesh(cyl(.05,.05,.7),solid,h,0,-.35);
    [-.12,.12].forEach(o=>{const w=mesh(cyl(.17,.17,.1),dark,h,0,-.72,o);w.rotation.x=Math.PI/2});
    return h;
  });

  // electronics boxes
  const box=(c,x,y,z=0,s=.2)=>mesh(new THREE.BoxGeometry(s,s*.7,s),mat(c,{emissive:c,emissiveIntensity:.4}),craft,x,y,z);
  const fc=box(0x3dff9a,.4,0,0,.3), imu=box(0x66d9ff,-.4,0), gps=box(0x66d9ff,.4,.48), stick=box(0x66d9ff,2.3,0), radio=box(0xc58aff,-1.6,0);
  const radar=mesh(new THREE.ConeGeometry(.25,.15,24,1,true),mat(0xeeeeee,{side:THREE.DoubleSide}),craft,3,0);radar.rotation.z=Math.PI/2;
  const sat=mesh(new THREE.BoxGeometry(.3,.3,.3),mat(0xd8a93a),craft,1,3.2);
  [-.45,.45].forEach(o=>mesh(new THREE.BoxGeometry(.5,.03,.25),mat(0x2b55c9),sat,o));
  const waves=[0,1,2].map(()=>{const w=mesh(new THREE.TorusGeometry(1,.012,6,40,1.4),new THREE.MeshBasicMaterial({color:0x3dff9a,transparent:true}),craft,3.1,0);w.rotation.x=Math.PI/2;return w});

  // signal wires with moving dots
  const links=[];
  function link(from,to,color){
    craft.add(new THREE.Line(new THREE.BufferGeometry().setFromPoints([from,to]),new THREE.LineBasicMaterial({color,transparent:true,opacity:.45})));
    links.push({from,to,dot:mesh(new THREE.SphereGeometry(.06,8,8),new THREE.MeshBasicMaterial({color}),craft),o:Math.random()});
  }
  [stick,imu,gps,radar].forEach(s=>link(s.position,fc.position,0x66d9ff));
  link(sat.position,gps.position,0x66d9ff);
  link(fc.position,radio.position,0xc58aff);
  [ailR,ailL,flapR,flapL,...elev,rud,...gear.map(x=>({mid:x.position}))].forEach(s=>link(fc.position,s.mid,0xffa32a));

  let roll=0,pitch=0,yaw=0,flap=0,down=false,auto=false,bank=0,rate=0,aR=0,eR=0,rR=0,fR=0,gR=1;
  const out=readout();
  slider('Stick: roll (°)',-25,25,0,1,v=>roll=v);
  slider('Stick: pitch (°)',-25,25,0,1,v=>pitch=v);
  slider('Pedals: yaw (°)',-25,25,0,1,v=>yaw=v);
  slider('Flaps (°)',0,40,0,5,v=>flap=v);
  const gb=button('Gear: up',()=>{down=!down;gb.textContent='Gear: '+(down?'down':'up')});
  const ab=button('Autopilot: off',()=>{auto=!auto;ab.textContent='Autopilot: '+(auto?'on':'off');ab.classList.toggle('on',auto)});
  button('💨 Gust',()=>rate+=1.2);
  const rad=Math.PI/180, ease=(a,b,dt)=>a+(b-a)*Math.min(dt*4,1); // actuator lag
  return {tags:[['Flight computer',fc,V(0,.8,0)],['IMU: gyro + accelerometer',imu,V(-.3,-.7,0)],['GPS antenna',gps,V(0,.5,0)],['Weather radar',radar,V(.3,.6,0)],['Radio: telemetry',radio,V(0,.6,0)],['GPS satellite',sat,V(0,.5,0)],['Aileron: roll',craft,V(-2.2,0,3.4)],['Elevator: pitch',craft,V(-4.5,0,1.2)],['Rudder: yaw',craft,V(-4.6,1.5,0)]],
   update(dt,t){
    wind(dt,14);ground.position.x=-(t*9%2);craft.position.y=Math.sin(t*1.3)*.12;
    // autopilot: PD controller holds wings level using the IMU
    const cmd=auto?Math.max(-25,Math.min(25,-60*bank-30*rate)):roll;
    aR=ease(aR,cmd,dt);eR=ease(eR,pitch,dt);rR=ease(rR,yaw,dt);fR=ease(fR,flap,dt);gR=ease(gR,down?0:1,dt);
    rate+=(aR*.12-rate*1.5)*dt;bank+=rate*dt;
    bank=Math.max(-.8,Math.min(.8,bank));
    craft.rotation.set(bank,-rR*rad*.4,eR*rad*.4); // roll, yaw, pitch
    // hinge angles: on wings and tailplane, positive = trailing edge DOWN
    ailR.set(-aR*rad);ailL.set(aR*rad);
    flapR.set(fR*rad);flapL.set(fR*rad);
    elev.forEach(e=>e.set(-eR*rad));
    rud.set(rR*rad);
    gear[0].rotation.z=gR*1.6; gear[1].rotation.x=gR*1.55; gear[2].rotation.x=-gR*1.55;
    links.forEach(l=>l.dot.position.lerpVectors(l.from,l.to,(t*.7+l.o)%1));
    waves.forEach((w,i)=>{const k=(t*.6+i/3)%1;w.scale.setScalar(.3+k*2.2);w.rotation.z=-.7;w.material.opacity=1-k});
    radar.rotation.y=Math.sin(t*3)*.6;
    out.textContent='IMU bank '+(bank/rad).toFixed(1)+'° · Aileron command '+cmd.toFixed(0)+'° · As RC servo signal: '+Math.round(1500+cmd*20)+' µs PWM';
   }};
 }},
'Inside the Satellite':{cam:[9,3,7.5], hidden:true,
 desc:'Power, control and communication at work.',
 build(g){
  $('ctrl').className='two';
  const body=new THREE.Group();g.add(body);
  mesh(new THREE.BoxGeometry(2,2,2),mat(0xd8a93a,{transparent:true,opacity:.18,depthWrite:false}),body);
  body.add(new THREE.LineSegments(new THREE.EdgesGeometry(new THREE.BoxGeometry(2,2,2)),new THREE.LineBasicMaterial({color:0xd8a93a})));
  const box=(c,w,h,d,x,y,z)=>mesh(new THREE.BoxGeometry(w,h,d),mat(c,{emissive:c,emissiveIntensity:.3}),body,x,y,z);
  const obc=box(0x3dff9a,.55,.2,.55,0,.15,0), batt=box(0xff5a4d,.6,.4,.4,-.55,-.55,0), eps=box(0xffa32a,.4,.25,.4,.55,-.5,0),
        radio=box(0xc58aff,.45,.25,.45,0,-.5,.5), star=box(0x66d9ff,.25,.25,.4,.6,.65,.85);
  // reaction wheel
  const wheel=new THREE.Group();wheel.position.set(0,.7,0);body.add(wheel);
  const rim=mesh(new THREE.TorusGeometry(.32,.07,10,32),mat(0xc9d4f0),wheel);rim.rotation.x=Math.PI/2;
  mesh(new THREE.BoxGeometry(.62,.04,.06),mat(0xc9d4f0),wheel);mesh(new THREE.BoxGeometry(.06,.04,.62),mat(0xc9d4f0),wheel);
  // solar panels, turning on their shaft to follow the Sun
  const panels=[-1,1].map(s=>{const p=new THREE.Group();p.position.x=s*2.4;body.add(p);
    for(let i=0;i<3;i++)mesh(new THREE.BoxGeometry(.7,1.3,.05),mat(0x2b55c9),p,(i-1)*.75,0,0);
    mesh(new THREE.BoxGeometry(.5,.06,.06),mat(0xaaaaaa),body,s*1.2,0,0);return p});
  const dish=mesh(new THREE.ConeGeometry(.6,.35,32,1,true),mat(0xeeeeee,{side:THREE.DoubleSide}),body,0,-1.3,0);
  const nozzle=mesh(cyl(.1,.2,.3),mat(0x555f77),body,0,0,-1.15);nozzle.rotation.x=Math.PI/2;
  const flame=mesh(new THREE.ConeGeometry(.17,.9,20),new THREE.MeshBasicMaterial({color:0x8fd4ff,transparent:true,opacity:.8}),body,0,0,-1.75);flame.rotation.x=-Math.PI/2;
  // Sun and ground station
  const sun=mesh(new THREE.SphereGeometry(.45,24,16),new THREE.MeshBasicMaterial({color:0xffdd55}),g,3.5,2,4);
  const station=V(0,-3.8,0);
  mesh(cyl(1.6,1.6,.15),mat(0x2f8f5b),g,0,-4,0);
  const gs=mesh(new THREE.ConeGeometry(.5,.3,24,1,true),mat(0xffffff,{side:THREE.DoubleSide}),g,0,-3.7,0);gs.rotation.x=Math.PI;

  // signal and power paths with moving dots
  const links=[];
  function link(a,b,color,on){
    const line=new THREE.Line(new THREE.BufferGeometry().setFromPoints([a,b]),new THREE.LineBasicMaterial({color,transparent:true,opacity:.5}));
    body.add(line);
    links.push({a,b,on,dot:mesh(new THREE.SphereGeometry(.07,10,8),new THREE.MeshBasicMaterial({color}),body)});
  }
  let eclipse=false,auto=true,clock=0,charge=70,wheelSpeed=0,burn=0,cmd=-1;
  panels.forEach(p=>link(p.position,eps.position,0xffa32a,()=>!eclipse));
  link(eps.position,batt.position,0xffa32a,()=>!eclipse);
  link(batt.position,eps.position,0xff5a4d,()=>eclipse);
  link(eps.position,obc.position,0xffdd55,()=>charge>0);
  link(star.position,obc.position,0x66d9ff,()=>charge>0);
  link(obc.position,wheel.position,0x3dff9a,()=>charge>0);
  link(dish.position,radio.position,0xc58aff,()=>cmd>=0&&cmd<1.5);
  link(radio.position,obc.position,0xc58aff,()=>cmd>=1.5&&cmd<3);
  link(obc.position,radio.position,0x66d9ff,()=>cmd>=3&&cmd<4.5);
  const waves=[0,1,2].map(()=>{const w=mesh(new THREE.TorusGeometry(.5,.025,8,40),new THREE.MeshBasicMaterial({color:0xc58aff}),g);w.rotation.x=Math.PI/2;return w});

  const out=readout();
  slider('Wheel speed',-10,10,0,1,v=>wheelSpeed=v);
  button('Send command',()=>cmd=0);
  button('Fire thruster',()=>burn=2);
  button('Sun / eclipse',()=>{auto=false;eclipse=!eclipse});
  button('← Back to orbit',()=>load('Satellite Orbit'));
  return {tags:[['Solar panel: makes power',panels[1],V(.5,-1.1,0)],['Power controller',eps,V(1.2,-.2,-.8)],['Battery',batt,V(-1.4,-.1,.8)],['Onboard computer',obc,V(-1.7,.5,1)],['Reaction wheel: turns satellite',wheel,V(0,.7,0)],['Star tracker: senses direction',star,V(1,.3,.6)],['Radio + dish',dish,V(1,-.1,0)],['Thruster: changes orbit',nozzle,V(0,0,0)],['Ground station',gs,V(.9,0,0)],['Sun',sun,V(0,.8,0)]],
   update(dt,t){
    if(auto){clock+=dt;eclipse=clock%18>12}
    charge=Math.max(0,Math.min(100,charge+(eclipse?-4:6)*dt));
    sun.visible=!eclipse;
    wheel.rotation.y+=wheelSpeed*dt; body.rotation.y-=wheelSpeed*dt*.05; // equal and opposite momentum
    panels.forEach(p=>p.rotation.x=-.65+Math.sin(t*.3)*.1);
    burn=Math.max(0,burn-dt);flame.visible=burn>0;flame.scale.y=1+Math.random()*.3;
    if(cmd>=0){cmd+=dt;if(cmd>6)cmd=-1}
    links.forEach(l=>{l.dot.visible=l.on();l.dot.position.lerpVectors(l.a,l.b,(t*.9)%1)});
    const up=cmd>=0&&cmd<1.5, down=cmd>=4.5;
    waves.forEach((w,i)=>{const k=(t*.8+i/3)%1;w.visible=up||down;w.position.set(0,up?station.y+k*2.3:-1.5-k*2.3,0)});
    const step=cmd<0?(eclipse?'Eclipse: battery powers everything':'Sunlight: panels power it and charge the battery')
      :up?'1. Uplink: ground sends a command':cmd<3?'2. Radio passes it to the computer':cmd<4.5?'3. Computer replies with health data':'4. Downlink to the ground station';
    out.textContent='Battery '+charge.toFixed(0)+'% · '+step;
   }};
 }},
'Drone':{cam:[6,4.5,6],
 desc:'Changing four motor speeds controls everything. Red arm = front.',
 build(g){
  $('ctrl').className='two';
  const ground=new THREE.GridHelper(20,20,0x2f8f5b,0x1c4a3a);ground.position.y=-2.5;g.add(ground);
  const craft=new THREE.Group();g.add(craft);
  const dark=mat(0x30384c), grey=mat(0x9aa6c0), red=mat(0xff5a4d);
  const box=(c,w,h,d,x,y,z)=>mesh(new THREE.BoxGeometry(w,h,d),mat(c,{emissive:c,emissiveIntensity:.3}),craft,x,y,z);
  mesh(new THREE.BoxGeometry(1.1,.12,.8),dark,craft);
  const fc=box(0x3dff9a,.4,.14,.4,0,.13,0), batt=box(0xffa32a,.7,.22,.45,0,-.19,0), rx=box(0xc58aff,.22,.1,.22,-.42,.11,0);
  // X layout: front is +x, right is +z. Diagonal pairs spin the same way.
  const motors=[['Front right',1,1,1],['Front left',1,-1,-1],['Back left',-1,-1,1],['Back right',-1,1,-1]].map(([name,fx,sz,ccw])=>{
    const x=fx*1.3,z=sz*1.3;
    const arm=mesh(new THREE.BoxGeometry(1.85,.08,.14),fx>0?red:grey,craft,x/2,0,z/2);arm.rotation.y=-Math.atan2(z,x);
    mesh(cyl(.14,.14,.28),dark,craft,x,.14,z);
    const prop=new THREE.Group();prop.position.set(x,.32,z);craft.add(prop);
    mesh(new THREE.BoxGeometry(1.3,.02,.11),grey,prop);
    const disc=mesh(cyl(.66,.66,.01),new THREE.MeshBasicMaterial({color:ccw>0?0x66d9ff:0xffa32a,transparent:true,opacity:.2,depthWrite:false}),craft,x,.31,z);
    return {name,fx,sz,ccw,prop,disc,speed:50};
  });
  let thr=50,roll=0,pitch=0,yaw=0,bank=0,nose=0,head=0,h=0,vh=0;
  const out=readout();
  slider('Throttle (%)',0,80,50,1,v=>thr=v);slider('Roll',-15,15,0,1,v=>roll=v);slider('Pitch',-15,15,0,1,v=>pitch=v);slider('Yaw',-15,15,0,1,v=>yaw=v);
  button('Hover',()=>{h=vh=0;[...$('ctrl').querySelectorAll('input')].forEach((i,n)=>{i.value=n?0:50;i.oninput()})});
  return {tags:[['Flight controller + IMU',fc,V(0,.6,0)],['Battery',batt,V(0,-.5,0)],['Radio receiver',rx,V(-.5,.4,0)],['Motor + propeller',craft,V(1.3,.6,-1.3)]],
   update(dt,t){
    // motor mixing: each motor = throttle ± roll ± pitch ± yaw
    motors.forEach(m=>{
      m.speed=thr<5?0:Math.max(0,Math.min(100,thr-m.sz*roll+m.fx*pitch+m.ccw*yaw));
      m.prop.rotation.y+=m.ccw*m.speed*dt*.6; m.disc.material.opacity=m.speed/250;
    });
    const k=Math.min(dt*3,1), flying=h>-2.1;
    bank+=((flying?roll*.025:0)-bank)*k; nose+=((flying?pitch*.025:0)-nose)*k;
    if(flying)head-=yaw*dt*.12;
    vh+=((thr-50)*.08-vh*1.5)*dt; h=Math.max(-2.1,Math.min(2,h+vh*dt)); if(h<=-2.1&&vh<0)vh=0;
    craft.position.y=h; craft.rotation.set(bank,head,nose,'YZX');
    const [fr,fl,bl,br]=motors.map(m=>m.speed.toFixed(0));
    out.textContent='Motor %  FL '+fl+' · FR '+fr+' · BL '+bl+' · BR '+br;
   }};
 }}
};

// ---------- App ----------
let current,group,tags=[],paused=false,showTags=innerWidth>innerHeight,wire=false,t=0;
function load(name){
  if(group){scene.remove(group);group.traverse(o=>{o.geometry?.dispose();o.material?.map?.dispose();o.material?.dispose()})}
  tags.forEach(x=>x.el.remove());
  const s=SCENES[name];
  $('title').textContent=name;$('desc').textContent=s.desc;$('ctrl').replaceChildren();$('ctrl').className='';
  group=new THREE.Group();scene.add(group);
  camera.position.set(...s.cam);
  if(innerWidth<innerHeight)camera.position.multiplyScalar(1.7); // phones
  controls.target.set(0,0,0);
  current=s.build(group);
  tags=current.tags.map(([text,obj,off])=>{const el=document.createElement('div');el.className='tag';el.textContent=text;document.body.append(el);return {el,obj,off}});
  setWire();
  [...$('nav').children].forEach(b=>b.classList.toggle('on',b.textContent===(SCENES[name].hidden?'Satellite Orbit':name)));
  current.update(0,t);
}
function setWire(){group.traverse(o=>{if(o.isMesh)o.material.wireframe=wire})}
Object.keys(SCENES).filter(n=>!SCENES[n].hidden).forEach(n=>{const b=document.createElement('button');b.textContent=n;b.onclick=()=>load(n);$('nav').append(b)});
$('hide').onclick=e=>{e.target.textContent=$('panel').classList.toggle('min')?'Show':'Hide'};
let spin=true;
$('spin').onclick=e=>{spin=!spin;e.target.classList.toggle('on',spin)};
$('pause').onclick=e=>{paused=!paused;e.target.textContent=paused?'Play':'Pause'};
$('labels').onclick=e=>{showTags=!showTags;e.target.classList.toggle('on',showTags)};
$('wire').onclick=e=>{wire=!wire;e.target.classList.toggle('on',wire);setWire()};
$('labels').classList.toggle('on',showTags);
load('Airliner');

const clock=new THREE.Clock(), v=V();
renderer.setAnimationLoop(()=>{
  const dt=Math.min(clock.getDelta(),.05);
  if(!paused){t+=dt;current.update(dt,t)}
  controls.autoRotate=spin&&!paused;
  controls.update(dt);
  const b=$('panel').getBoundingClientRect(), W=innerWidth, H=innerHeight; // keep the model clear of the panel
  if(W<H) camera.setViewOffset(W,H,0,Math.max(b.height/2-50,0),W,H);
  else camera.setViewOffset(W,H,-b.width/2,0,W,H);
  renderer.render(scene,camera);
  tags.forEach(({el,obj,off})=>{
    obj.localToWorld(v.copy(off)).project(camera);
    el.hidden=!showTags||v.z>1;
    el.style.left=(v.x+1)/2*innerWidth+'px';el.style.top=(1-v.y)/2*innerHeight+'px';
  });
});
</script>
</body>
</html>
