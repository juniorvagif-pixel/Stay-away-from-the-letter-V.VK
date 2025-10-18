<!DOCTYPE html>
<html lang="az">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<title>Vaqifib Dodge — Online VAQIFIB GAME</title>
<style>
html, body { margin:0; padding:0; height:100%; background:#04060a; color:white; font-family:sans-serif; }
#wrap { position:relative; width:100%; height:100vh; overflow:hidden; }
canvas { display:block; width:100%; height:100%; background:linear-gradient(#00111a,#000); }
.hud { position:absolute; top:12px; left:12px; font-weight:bold; font-size:18px; color:#e9f8df; }
.title { position:absolute; top:12px; left:50%; transform:translateX(-50%); font-size:20px; font-weight:800; color:#aefd76; }
.controls { position:absolute; bottom:0; left:0; right:0; display:flex; gap:8px; padding:10px; background:linear-gradient(transparent,rgba(0,0,0,.35)); }
.btn { flex:1; padding:14px; border-radius:8px; border:0; background:#222; color:#fff; font-size:18px; touch-action:manipulation; }
.start { background:#3adc97; color:#000; font-weight:700; }
.overlay { position:absolute; left:0; top:0; right:0; bottom:0; display:flex; flex-direction:column; align-items:center; justify-content:center; background:rgba(0,0,0,.65); gap:12px; padding:18px; }
.overlay h1 { margin:0; font-size:26px; color:white; }
.overlay p { margin:0; color:#ddd; text-align:center; }
</style>
</head>
<body>
<div id="wrap">
  <canvas id="c"></canvas>
  <div class="title">🛸 VAQIFIB GAME — DODGE</div>
  <div class="hud" id="hud">Bal: 0 &nbsp;&nbsp; Rekord: 0</div>
  <div class="controls">
    <button id="leftBtn" class="btn">←</button>
    <button id="startBtn" class="btn start">Oyuna Başla</button>
    <button id="rightBtn" class="btn">→</button>
  </div>
  <div id="overlay" class="overlay">
    <h1>VAQIFIB GAME</h1>
    <p class="small">V-lərdən qaç! Gəmi ilə toqquşma oyun bitirir. Hər V ekranın altından sağ-salamat keçsə +1 bal.</p>
    <button id="begin" class="start">Oyuna Başla</button>
  </div>
</div>

<script>
(() => {
  const canvas = document.getElementById('c');
  const ctx = canvas.getContext('2d');
  const DPR = Math.max(1, window.devicePixelRatio||1);
  function resize(){ canvas.width = window.innerWidth*DPR; canvas.height = window.innerHeight*DPR; canvas.style.width=window.innerWidth+'px'; canvas.style.height=window.innerHeight+'px'; ctx.setTransform(DPR,0,0,DPR,0,0);}
  window.addEventListener('resize',resize); resize();

  const ship = {x: window.innerWidth/2, y: window.innerHeight-140, w:110, h:48};
  let letters=[], score=0;
  let high = parseInt(localStorage.getItem('vaqifib_high')||'0',10);
  const hud = document.getElementById('hud');
  const overlay = document.getElementById('overlay');
  const begin = document.getElementById('begin');
  const startBtn = document.getElementById('startBtn');
  let running=false;
  let lastTime=0, lastSpawn=0;
  const spawnRate=900, baseSpeed=2.2;
  let moveDir=0, touchLeft=false, touchRight=false;

  function updateHud(){ hud.textContent = `Bal: ${score}   Rekord: ${high}`; }
  updateHud();

  const leftBtn = document.getElementById('leftBtn');
  const rightBtn = document.getElementById('rightBtn');
  leftBtn.addEventListener('touchstart', e=>{ e.preventDefault(); touchLeft=true; moveDir=-1; });
  leftBtn.addEventListener('touchend', e=>{ e.preventDefault(); touchLeft=false; moveDir=touchRight?1:0; });
  rightBtn.addEventListener('touchstart', e=>{ e.preventDefault(); touchRight=true; moveDir=1; });
  rightBtn.addEventListener('touchend', e=>{ e.preventDefault(); touchRight=false; moveDir=touchLeft?-1:0; });
  leftBtn.addEventListener('mousedown', ()=>{ moveDir=-1; });
  leftBtn.addEventListener('mouseup', ()=>{ moveDir=0; });
  rightBtn.addEventListener('mousedown', ()=>{ moveDir=1; });
  rightBtn.addEventListener('mouseup', ()=>{ moveDir=0; });

  function startGame(){ overlay.style.display='none'; score=0; letters=[]; running=true; lastTime=performance.now(); lastSpawn=performance.now()-300; ship.x=window.innerWidth/2; updateHud(); requestAnimationFrame(loop); }
  startBtn.addEventListener('click',startGame);
  begin.addEventListener('click',startGame);

  function spawn(){ letters.push({x:Math.random()*(window.innerWidth-40)+20, y:-40, vy:baseSpeed+Math.random()*2.4, size: Math.max(12,Math.min(26,Math.floor(window.innerWidth/20)))}); }
  function clamp(v,a,b){ return Math.max(a,Math.min(b,v)); }
  function rectsOverlap(ax1,ay1,ax2,ay2,bx1,by1,bx2,by2){ return !(ax2<bx1||bx2<ax1||ay2<by1||by2<ay1); }
  function shipRect(){ const w=ship.w,h=ship.h; return [ship.x-w/2,ship.y-h/2,ship.x+w/2,ship.y+h/2]; }

  function loop(now){
    if(!running) return;
    const dt = Math.min(40, now-lastTime||16); lastTime=now;
    if(now-lastSpawn>spawnRate){ spawn(); lastSpawn=now; }
    if(moveDir!==0){ ship.x += moveDir*(window.innerWidth*0.06)*(dt/100); }
    ship.x = clamp(ship.x,40,window.innerWidth-40);
    for(let i=letters.length-1;i>=0;i--){
      const L=letters[i]; L.y += L.vy*(dt/16);
      if(L.y-L.size>window.innerHeight){ letters.splice(i,1); score+=1; if(score>high){ high=score; localStorage.setItem('vaqifib_high',String(high)); } updateHud(); continue; }
      const [sx1,sy1,sx2,sy2]=shipRect(); const lx1=L.x-L.size, ly1=L.y-L.size, lx2=L.x+L.size, ly2=L.y+L.size;
      if(rectsOverlap(sx1,sy1,sx2,sy2,lx1,ly1,lx2,ly2)){ endGame(); return; }
    }
    render(); requestAnimationFrame(loop);
  }

  function render(){
    ctx.fillStyle='#001218'; ctx.fillRect(0,0,window.innerWidth, window.innerHeight);
    ctx.fillStyle='#aefd76'; ctx.font='20px Arial'; ctx.textAlign='center'; ctx.fillText('🛸 VAQIFIB GAME — DODGE', window.innerWidth/2, 34);
    ctx.fillStyle='#00ffff'; ctx.beginPath(); ctx.moveTo(ship.x, ship.y-ship.h/2); ctx.lineTo(ship.x-ship.w/2, ship.y+ship.h/2); ctx.lineTo(ship.x+ship.w/2, ship.y+ship.h/2); ctx.closePath(); ctx.fill();
    ctx.fillStyle='#ff4d4d'; ctx.textAlign='center'; for(const L of letters){ ctx.font=`${L.size}px Arial`; ctx.fillText('V',L.x,L.y); }
    ctx.fillStyle='#ffffffcc'; ctx.font='16px Arial'; ctx.textAlign='left'; ctx.fillText(`Bal: ${score}   Rekord: ${high}`,12,64);
  }

  function endGame(){ running=false; overlay.style.display='flex'; overlay.querySelector('h1').textContent='Oyun Bitdi!'; overlay.querySelector('p').textContent=`Bal: ${score}    Rekord: ${high}`; begin.textContent='Yenidən Oyna'; }

  window.addEventListener('keydown', e=>{ if(e.key==='ArrowLeft') moveDir=-1; if(e.key==='ArrowRight') moveDir=1; });
  window.addEventListener('keyup', e=>{ if(e.key==='ArrowLeft'&&!touchRight) moveDir=0; if(e.key==='ArrowRight'&&!touchLeft) moveDir=0; });
})();
</script>
</body>
</html>
