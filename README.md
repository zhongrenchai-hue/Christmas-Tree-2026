# Christmas-Tree-2026
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<meta name="theme-color" content="#050914">
<meta name="description" content="一棵会闪耀、飘雪、绽放烟花的圣诞树。把这份圣诞祝福分享给你喜欢的人。">
<title>星河圣诞夜 · A Christmas Wish</title>
<style>
:root{--gold:#ffe7a0;--cream:#fff8df;--muted:#b9c6d8}
*{box-sizing:border-box}
html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#050914;color:#fff;font-family:ui-serif,"Noto Serif SC","Songti SC",serif}
body{background:radial-gradient(ellipse at 50% 38%,#152342 0%,#091326 40%,#030711 100%)}
canvas{position:fixed;inset:0;width:100%;height:100%;display:block}
#scene{z-index:0}
.vignette{position:fixed;inset:0;z-index:1;pointer-events:none;background:radial-gradient(ellipse at center,transparent 35%,rgba(0,0,0,.38) 100%)}
.ui{position:fixed;z-index:3;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:flex-start;padding:clamp(22px,5vh,48px) 16px 18px;pointer-events:none;text-align:center}
.eyebrow{font:600 10px/1.4 system-ui,sans-serif;letter-spacing:.42em;text-transform:uppercase;color:#e7d5a1;opacity:.88;text-shadow:0 0 18px #e6c66b}
h1{font-weight:500;font-size:clamp(25px,5vw,43px);letter-spacing:.15em;margin:10px 0 5px;color:#fff7df;text-shadow:0 0 28px rgba(255,215,126,.35)}
.subtitle{font-size:clamp(11px,2.5vw,14px);letter-spacing:.18em;color:#c6d0e1;opacity:.88}
.bottom{position:fixed;z-index:4;left:0;right:0;bottom:max(16px,env(safe-area-inset-bottom));display:flex;flex-direction:column;align-items:center;gap:10px;padding:0 12px;pointer-events:none}
.message{font-size:clamp(13px,2.9vw,17px);letter-spacing:.12em;color:#fff2cf;text-shadow:0 2px 18px #e7b95a;min-height:24px}
.actions{display:flex;gap:8px;flex-wrap:wrap;justify-content:center;pointer-events:auto}
button{appearance:none;border:1px solid rgba(255,225,157,.42);background:linear-gradient(135deg,rgba(255,238,190,.15),rgba(255,255,255,.045));color:#fff3d3;border-radius:999px;padding:10px 15px;font:500 12px system-ui,sans-serif;letter-spacing:.08em;backdrop-filter:blur(12px);box-shadow:0 5px 24px rgba(0,0,0,.22);cursor:pointer;transition:.2s}
button:active{transform:scale(.96);background:rgba(255,224,155,.24)}
.hint{font:10px system-ui,sans-serif;letter-spacing:.1em;color:#aab6c8;opacity:.72}
#toast{position:fixed;z-index:5;top:18px;left:50%;transform:translate(-50%,-12px);opacity:0;transition:.3s;background:rgba(7,14,29,.78);border:1px solid rgba(255,225,157,.3);border-radius:20px;padding:9px 14px;font:12px system-ui,sans-serif;color:#ffe9b4;pointer-events:none;white-space:nowrap}
#toast.show{opacity:1;transform:translate(-50%,0)}
@media(max-height:650px){.ui{padding-top:12px}h1{margin:4px 0}.subtitle{font-size:10px}.bottom{gap:5px}button{padding:8px 12px}}
</style>
</head>
<body>
<canvas id="scene"></canvas><div class="vignette"></div>
<div class="ui">
  <div class="eyebrow">✦ SEASON OF WONDER ✦</div>
  <h1>星 河 圣 诞 夜</h1>
  <div class="subtitle">愿每一束光，都照亮你珍惜的人</div>
</div>
<div class="bottom">
  <div class="message" id="message">Merry Christmas · 平安喜乐 · 心想事成</div>
  <div class="actions">
    <button id="fire">✧ 点亮烟花</button>
    <button id="snow">❄ 飘雪：开</button>
    <button id="wish">♡ 写下祝福</button>
    <button id="share">↗ 分享给朋友</button>
  </div>
  <div class="hint">轻触夜空，绽放一场专属烟花</div>
</div>
<div id="toast"></div>
<script>
(()=>{
const canvas=document.getElementById('scene'),ctx=canvas.getContext('2d',{alpha:false});
let W=0,H=0,D=1, snowOn=true, last=0, time=0, particles=[], snow=[], fireworks=[], twinkles=[];
const rand=(a,b)=>a+Math.random()*(b-a), clamp=(v,a,b)=>Math.max(a,Math.min(b,v));
function resize(){D=Math.min(devicePixelRatio||1,2);W=innerWidth;H=innerHeight;canvas.width=W*D;canvas.height=H*D;ctx.setTransform(D,0,0,D,0,0);makeSnow();makeTreeLights();}
addEventListener('resize',resize);
function treeBox(){let scale=Math.min(W/430,H/760);let h=Math.min(H*.62,520*scale);let w=h*.69;return{x:W/2-w/2,y:H*.245,w,h};}
function makeTreeLights(){twinkles=[];const b=treeBox();for(let i=0;i<450;i++){let u=Math.random(), y=u*b.h, half=(y/b.h)*b.w*.49+2, x=b.x+b.w/2+rand(-half,half);let edge=Math.abs(x-(b.x+b.w/2))/half;if(Math.random()<.72)twinkles.push({x,y:b.y+y,phase:rand(0,7),r:rand(.6,1.9),gold:Math.random()>.55,edge});}}
function makeSnow(){snow=Array.from({length:Math.round(W*H/6500)},()=>({x:rand(0,W),y:rand(0,H),r:rand(.5,2.1),v:rand(14,55),drift:rand(-12,12),a:rand(.25,.85)}));}
function glow(x,y,r,color,alpha=1){ctx.save();ctx.globalAlpha=alpha;ctx.shadowBlur=r*4;ctx.shadowColor=color;ctx.fillStyle=color;ctx.beginPath();ctx.arc(x,y,r,0,Math.PI*2);ctx.fill();ctx.restore();}
function star(x,y,r,rot=0){ctx.save();ctx.translate(x,y);ctx.rotate(rot);ctx.shadowColor='#ffe9a6';ctx.shadowBlur=28;ctx.fillStyle='#fff4c7';ctx.beginPath();for(let i=0;i<10;i++){let a=-Math.PI/2+i*Math.PI/5,rr=i%2?r*.42:r;ctx.lineTo(Math.cos(a)*rr,Math.sin(a)*rr);}ctx.closePath();ctx.fill();ctx.restore();glow(x,y,r*.3,'#fff8d9',.9);}
function drawSky(dt){
 ctx.fillStyle='#050914';ctx.fillRect(0,0,W,H);
 let g=ctx.createRadialGradient(W*.5,H*.46,4,W*.5,H*.46,Math.max(W,H)*.72);g.addColorStop(0,'#172744');g.addColorStop(.5,'#0b172c');g.addColorStop(1,'#030711');ctx.fillStyle=g;ctx.fillRect(0,0,W,H);
 // stars
 for(let i=0;i<115;i++){let x=(i*137.51)%W,y=(i*71.73)%(H*.78),a=.22+.55*(.5+.5*Math.sin(time*.7+i));ctx.globalAlpha=a;ctx.fillStyle='#dce9ff';ctx.fillRect(x,y,1,1);}ctx.globalAlpha=1;
 if(snowOn){ctx.fillStyle='#e8f3ff';for(const s of snow){s.y+=s.v*dt;s.x+=Math.sin(time+s.y*.01)*s.drift*dt;if(s.y>H+4){s.y=-4;s.x=rand(0,W)}if(s.x<0)s.x=W;if(s.x>W)s.x=0;ctx.globalAlpha=s.a;ctx.beginPath();ctx.arc(s.x,s.y,s.r,0,Math.PI*2);ctx.fill();}ctx.globalAlpha=1;}
}
function drawCity(){
 const base=H*.81, horizon=H*.75;
 ctx.save();ctx.globalAlpha=.8;
 // distant city silhouettes
 for(let i=0;i<42;i++){let x=i*W/38-10,w=rand(5,17),h=rand(12,58);ctx.fillStyle=i%3===0?'#14263b':'#0b192b';ctx.fillRect(x,base-h,w,h);for(let yy=base-h+5;yy<base-4;yy+=8)if(Math.sin(i*8+yy)>.15){ctx.fillStyle='rgba(255,211,128,.55)';ctx.fillRect(x+3,yy,1.5,2);}}
 // bridge cable arc
 ctx.strokeStyle='rgba(150,190,218,.35)';ctx.lineWidth=1;ctx.beginPath();ctx.moveTo(0,base-5);ctx.quadraticCurveTo(W*.5,horizon-30,W,base-5);ctx.stroke();
 for(let i=0;i<=24;i++){let x=i*W/24,y=base-5-30*Math.sin(Math.PI*i/24);ctx.strokeStyle='rgba(164,197,225,.26)';ctx.beginPath();ctx.moveTo(x,base);ctx.lineTo(x,y);ctx.stroke();glow(x,y,1,'#e7d9b1',.65);}
 // waterline
 let gr=ctx.createLinearGradient(0,base,0,H);gr.addColorStop(0,'rgba(49,83,116,.24)');gr.addColorStop(1,'rgba(3,8,18,.8)');ctx.fillStyle=gr;ctx.fillRect(0,base,W,H-base);
 ctx.restore();
}
function drawTree(){
 const b=treeBox(),cx=b.x+b.w/2,top=b.y+5,base=b.y+b.h;
 // soft aura
 let aura=ctx.createRadialGradient(cx,top+b.h*.55,4,cx,top+b.h*.55,b.w*.68);aura.addColorStop(0,'rgba(25,150,111,.16)');aura.addColorStop(1,'rgba(7,20,30,0)');ctx.fillStyle=aura;ctx.fillRect(b.x-b.w*.5,top,b.w*2,b.h*1.2);
 // trunk
 let trunk=ctx.createLinearGradient(cx-7,0,cx+7,0);trunk.addColorStop(0,'#382315');trunk.addColorStop(.5,'#b47a37');trunk.addColorStop(1,'#24170f');ctx.fillStyle=trunk;ctx.fillRect(cx-5,base-7,10,30);
 // layered branches, graceful curved tiers
 for(let k=0;k<9;k++){
   let y=top+b.h*(.16+k*.091), width=b.w*(.11+k*.046), depth=b.h*.145;
   ctx.save();ctx.shadowColor='rgba(21,207,137,.25)';ctx.shadowBlur=13;
   let grad=ctx.createLinearGradient(cx-width,y,cx+width,y+depth);grad.addColorStop(0,'#063d32');grad.addColorStop(.48,'#08734c');grad.addColorStop(1,'#032b28');
   ctx.fillStyle=grad;ctx.beginPath();ctx.moveTo(cx,y-depth*.28);ctx.bezierCurveTo(cx-width*.25,y+depth*.15,cx-width*.8,y+depth*.35,cx-width,y+depth*.72);ctx.quadraticCurveTo(cx,y+depth*.48,cx+width,y+depth*.72);ctx.bezierCurveTo(cx+width*.8,y+depth*.35,cx+width*.25,y+depth*.15,cx,y-depth*.28);ctx.fill();ctx.restore();
   // fine luminous needles
   for(let j=0;j<7;j++){let yy=y+depth*(.1+j*.085),f=(yy-y+depth*.1)/depth,ww=width*(.24+f*.76);ctx.strokeStyle=`rgba(${j%2?34:68},${j%2?196:230},${j%2?137:165},${.14+j*.025})`;ctx.lineWidth=1;ctx.beginPath();ctx.moveTo(cx-ww,yy);ctx.quadraticCurveTo(cx,yy+rand(2,7),cx+ww,yy);ctx.stroke();}
 }
 // spiral garland
 ctx.save();ctx.lineCap='round';ctx.lineWidth=2.2;ctx.shadowColor='#ffe6a0';ctx.shadowBlur=12;ctx.strokeStyle='rgba(255,218,130,.88)';ctx.beginPath();
 for(let i=0;i<=520;i++){let t=i/520,y=top+b.h*(.1+t*.81),width=b.w*(.06+t*.48),angle=t*Math.PI*2*5.6;let x=cx+Math.sin(angle)*width; if(i===0)ctx.moveTo(x,y);else ctx.lineTo(x,y);}ctx.stroke();ctx.restore();
 // colored baubles along spiral
 for(let i=0;i<88;i++){let t=i/88,y=top+b.h*(.1+t*.81),width=b.w*(.06+t*.48),angle=t*Math.PI*2*5.6,x=cx+Math.sin(angle)*width;let col=['#f9d77a','#e94c5b','#70e4bd','#fff0cf'][i%4];glow(x,y,2.1,col,.9);ctx.fillStyle=col;ctx.beginPath();ctx.arc(x,y,1.15,0,Math.PI*2);ctx.fill();}
 // sparkling lights
 for(const p of twinkles){let a=.25+.75*(.5+.5*Math.sin(time*2.3+p.phase));glow(p.x,p.y,p.r,p.gold?'#ffe8a1':'#a8ffe0',a*.72);}
 // topper rays
 let sy=top-7;ctx.save();ctx.strokeStyle='rgba(255,235,174,.55)';ctx.lineWidth=1;for(let i=0;i<8;i++){let a=i*Math.PI/4+time*.18;ctx.beginPath();ctx.moveTo(cx+Math.cos(a)*10,sy+Math.sin(a)*10);ctx.lineTo(cx+Math.cos(a)*27,sy+Math.sin(a)*27);ctx.stroke();}ctx.restore();star(cx,sy,13,time*.12);
 // reflection of tree lights in water
 ctx.save();ctx.globalAlpha=.2;for(let i=0;i<75;i++){let y=base+8+(i%19)*3,x=cx+Math.sin(i*2.2+time*.3)*((i%11)*5+4);ctx.strokeStyle=i%3?'#65dcb2':'#f5d58b';ctx.lineWidth=1;ctx.beginPath();ctx.moveTo(x,y);ctx.lineTo(x+rand(-5,5),y+rand(1,5));ctx.stroke();}ctx.restore();
}
function launch(x=rand(W*.22,W*.78),y=rand(H*.12,H*.42)){fireworks.push({x,y,age:0,life:1.6,parts:Array.from({length:100},(_,i)=>{let a=Math.PI*2*i/100+rand(-.05,.05),v=rand(45,190);return{vx:Math.cos(a)*v,vy:Math.sin(a)*v,r:rand(.7,2),h:rand(35,58),drag:rand(.88,.97)}})});}
function drawFireworks(dt){
 for(let n=fireworks.length-1;n>=0;n--){let f=fireworks[n];f.age+=dt;let t=f.age;if(t>f.life){fireworks.splice(n,1);continue;}let fade=1-t/f.life;
 for(const p of f.parts){let x=f.x+p.vx*t*0.62,y=f.y+p.vy*t*0.62+65*t*t;ctx.globalAlpha=fade;glow(x,y,p.r,`hsl(${p.h},100%,${65+20*Math.sin(t*15)}%)`,.85);if(Math.random()<.09){ctx.globalAlpha=fade*.5;ctx.fillStyle='#fff8d9';ctx.fillRect(x-2,y-2,4,4);}}
 ctx.globalAlpha=1;
 // subtle water reflection
 if(f.y<H*.78){ctx.globalAlpha=.13*fade;ctx.fillStyle='#f5d58b';ctx.beginPath();ctx.ellipse(f.x,H*.82,28+f.age*20,2+f.age*3,0,0,Math.PI*2);ctx.fill();ctx.globalAlpha=1;}
 }
}
function frame(now){let dt=Math.min((now-last)/1000||0,.033);last=now;time+=dt;drawSky(dt);drawCity();drawFireworks(dt);drawTree();requestAnimationFrame(frame);}
resize();for(let i=0;i<3;i++)setTimeout(()=>launch(rand(W*.2,W*.8),rand(H*.16,H*.39)),500+i*850);requestAnimationFrame(frame);
function toast(s){const el=document.getElementById('toast');el.textContent=s;el.classList.add('show');setTimeout(()=>el.classList.remove('show'),2100);}
document.getElementById('fire').onclick=()=>{launch(rand(W*.18,W*.82),rand(H*.12,H*.48));launch(rand(W*.18,W*.82),rand(H*.15,H*.45));};
document.getElementById('snow').onclick=e=>{snowOn=!snowOn;e.currentTarget.textContent='❄ 飘雪：'+(snowOn?'开':'关');};
document.getElementById('wish').onclick=()=>{let s=prompt('写下一句想送给朋友的圣诞祝福：','愿你被爱包围，所愿皆成真。');if(s&&s.trim()){document.getElementById('message').textContent=s.trim();toast('你的祝福已经点亮夜空 ✨');}};
document.getElementById('share').onclick=async()=>{let data={title:'星河圣诞夜',text:'送你一棵会绽放烟花的圣诞树，愿你平安喜乐！',url:location.href};try{if(navigator.share)await navigator.share(data);else{await navigator.clipboard.writeText(location.href);toast('网页链接已复制，快分享给朋友吧！');}}catch(e){if(e.name!=='AbortError')toast('复制网址分享给朋友吧');}};
canvas.addEventListener('pointerdown',e=>{launch(e.clientX,e.clientY);});
})();
</script>
</body></html>
