# Car-doger
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Car Dodger — HTML5 Canvas Game</title>
<style>
  :root{
    --bg:#0b0f16;
    --road:#2b2f36;
    --lane:#40454c;
    --accent:#ff5c7c;
    --text:#e6eef6;
  }
  html,body{height:100%;margin:0;font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,"Helvetica Neue",Arial;}
  body{
    background:linear-gradient(180deg,#06101a 0%, #0b1220 100%);
    color:var(--text);
    display:flex;
    align-items:center;
    justify-content:center;
    padding:20px;
    box-sizing:border-box;
  }

  .game-wrap{
    width:100%;
    max-width:980px;
    display:grid;
    grid-template-columns: 1fr 320px;
    gap:20px;
    align-items:start;
  }

  /* Canvas card */
  .card{
    background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
    border-radius:14px;
    padding:16px;
    box-shadow: 0 6px 18px rgba(2,6,12,0.6);
  }
  canvas{
    width:100%;
    height:auto;
    display:block;
    border-radius:10px;
    background: linear-gradient(#0e1922, #091218);
    box-shadow: inset 0 2px 8px rgba(255,255,255,0.02);
  }

  /* Sidebar */
  .sidebar{
    display:flex;
    flex-direction:column;
    gap:12px;
  }
  .panel{
    padding:12px;
    border-radius:10px;
    background:rgba(255,255,255,0.02);
  }
  h1{margin:0 0 8px 0;font-size:18px}
  .meta{font-size:14px;color:#a9b3bf}
  .score{
    font-weight:700;
    font-size:28px;
    color:var(--accent);
    letter-spacing:1px;
  }
  .controls{
    display:flex;
    flex-direction:column;
    gap:8px;
  }
  button{
    background:transparent;
    border:1px solid rgba(255,255,255,0.06);
    padding:8px 10px;
    border-radius:8px;
    color:var(--text);
    cursor:pointer;
    font-weight:600;
  }
  button.primary{
    background:var(--accent);
    color:white;
    border:0;
  }

  .touch-controls{
    display:none; /* only show on mobile */
    margin-top:10px;
    display:flex;
    gap:10px;
    justify-content:center;
  }
  .touch-button{
    width:64px;height:64px;border-radius:12px;font-weight:700;
    display:flex;align-items:center;justify-content:center;
    user-select:none; touch-action:none; 
    border:1px solid rgba(255,255,255,0.06);
    background:rgba(255,255,255,0.02);
  }

  footer {font-size:12px;color:#9fb0c6;margin-top:8px;text-align:center;}

  @media (max-width:980px){
    .game-wrap{grid-template-columns: 1fr; max-width:620px;}
    .sidebar{order:2}
    .touch-controls{display:flex;}
  }
</style>
</head>
<body>
  <div class="game-wrap">
    <div class="card">
      <h1 style="display:flex;justify-content:space-between;align-items:center">
        <span>Car Dodger</span>
        <span class="meta">Avoid traffic — survive as long as you can</span>
      </h1>
      <canvas id="game" width="900" height="600"></canvas>
      <footer>Controls: ← / → or A / D on keyboard. On mobile use on-screen buttons / swipe.</footer>
    </div>

    <div class="sidebar">
      <div class="panel">
        <div style="display:flex;justify-content:space-between;align-items:center">
          <div>
            <div class="meta">SCORE</div>
            <div id="score" class="score">0</div>
            <div class="meta" style="margin-top:6px">High score: <span id="highScore">0</span></div>
          </div>
          <div style="text-align:right">
            <div class="meta">Speed</div>
            <div id="speedText" style="font-weight:700">Normal</div>
          </div>
        </div>
      </div>

      <div class="panel">
        <div class="meta">Game actions</div>
        <div class="controls">
          <button id="startBtn" class="primary">Start Game</button>
          <button id="pauseBtn">Pause</button>
          <button id="resetBtn">Reset High Score</button>
        </div>
      </div>

      <div class="panel">
        <div class="meta">Settings</div>
        <label style="display:block;margin-top:8px">
          <input id="toggleShadows" type="checkbox" checked/> Fancy shadows
        </label>
        <label style="display:block;margin-top:8px">
          <input id="toggleParticles" type="checkbox" checked/> Road particles
        </label>
      </div>

      <div class="panel">
        <div class="meta">Tips</div>
        <ul style="padding-left:18px;margin:8px 0 0 0">
          <li>Drive between lanes to dodge incoming cars</li>
          <li>Score increases over time and with each dodged car</li>
          <li>Game speeds up as score increases</li>
        </ul>
      </div>
    </div>
  </div>

  <!-- Touch controls for mobile -->
  <div style="position:fixed;left:0;right:0;bottom:18px;display:flex;justify-content:center;pointer-events:none;">
    <div class="touch-controls" id="touchControls" style="pointer-events:auto;">
      <div class="touch-button" id="leftBtn">◀</div>
      <div class="touch-button" id="rightBtn">▶</div>
    </div>
  </div>

<script>
/* ---- Car Dodger Game JS ----
   Single-file HTML5 canvas game.
   Features:
   - Player car on bottom center
   - Incoming obstacle cars (bottom->top is simulated by moving them down)
   - Keyboard + touch controls (left/right)
   - Score + high score (localStorage)
   - Difficulty scaling (speed & spawn rate)
   - Pause / Start / reset high score
*/

/* === Config === */
const config = {
  width: 900, height: 600,
  lanes: 3, // visual lanes
  lanePadding: 24,
  baseSpeed: 3, // base obstacle speed (px/frame)
  speedIncEvery: 15, // seconds after which speed increases
  spawnInterval: 1100, // ms starting interval for obstacles
  minSpawnInterval: 400, // fastest spawn interval
  spawnDecreaseRate: 6, // ms decrease per second approx
  playerWidth: 48, playerHeight: 92,
  obstacleWidth: 48, obstacleHeight: 92
};

/* === Canvas setup === */
const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d');
canvas.width = config.width;
canvas.height = config.height;

/* Resize canvas for high-DPI displays */
function fixDPI(){
  const dpr = window.devicePixelRatio || 1;
  canvas.style.width = '100%';
  canvas.style.height = (config.height * (canvas.clientWidth / config.width)) + 'px';
  // keep internal resolution
  canvas.width = Math.floor(canvas.clientWidth * dpr);
  canvas.height = Math.floor((config.height * (canvas.clientWidth / config.width)) * dpr);
  ctx.setTransform(dpr,0,0,dpr,0,0);
}
fixDPI();
window.addEventListener('resize', fixDPI);

/* === Helper funcs === */
const rand = (a,b) => Math.random()*(b-a)+a;
const clamp = (v,a,b)=>Math.max(a,Math.min(b,v));

/* === Game State === */
let lanesX = [];
function computeLanes(){
  const roadWidth = config.width * 0.6; // center road area
  const roadLeft = (config.width - roadWidth) / 2;
  const laneWidth = (roadWidth - 2*config.lanePadding) / config.lanes;
  lanesX = [];
  for(let i=0;i<config.lanes;i++){
    const cx = roadLeft + config.lanePadding + laneWidth*(i+0.5);
    lanesX.push(cx);
  }
}
computeLanes();

let state = {
  running:false,
  paused:false,
  score:0,
  highScore: Number(localStorage.getItem('cd_high') || 0),
  obstacles:[],
  lastSpawn: 0,
  spawnInterval: config.spawnInterval,
  velocity: config.baseSpeed,
  startTime:0,
  lastFrameTime:0,
  leftPressed:false,
  rightPressed:false,
  showShadows:true,
  showParticles:true
};

/* Player */
const player = {
  lane: Math.floor(config.lanes/2),
  x: 0, y:0,
  targetX:0,
  speed:12 // pixel per frame for smooth lane change
};
function resetPlayer(){
  player.lane = Math.floor(config.lanes/2);
  player.targetX = lanesX[player.lane];
  player.x = player.targetX;
  player.y = config.height - config.playerHeight - 18;
}
resetPlayer();

/* Input */
window.addEventListener('keydown', e=>{
  if(e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A'){ moveLeft(); e.preventDefault() }
  if(e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D'){ moveRight(); e.preventDefault() }
  if(e.key === ' '){ togglePause(); e.preventDefault(); }
});
function moveLeft(){
  player.lane = clamp(player.lane - 1, 0, config.lanes-1);
  player.targetX = lanesX[player.lane];
}
function moveRight(){
  player.lane = clamp(player.lane + 1, 0, config.lanes-1);
  player.targetX = lanesX[player.lane];
}

/* Touch controls */
const leftBtn = document.getElementById('leftBtn');
const rightBtn = document.getElementById('rightBtn');
leftBtn.addEventListener('touchstart', e=>{ moveLeft(); e.preventDefault(); }, {passive:false});
rightBtn.addEventListener('touchstart', e=>{ moveRight(); e.preventDefault(); }, {passive:false});
leftBtn.addEventListener('mousedown', e=>{ moveLeft(); });
rightBtn.addEventListener('mousedown', e=>{ moveRight(); });

/* Swipe */
let touchStartX = null;
canvas.addEventListener('touchstart', e=>{
  if(e.touches && e.touches[0]) touchStartX = e.touches[0].clientX;
}, {passive:true});
canvas.addEventListener('touchend', e=>{
  if(touchStartX === null) return;
  const endX = (e.changedTouches && e.changedTouches[0]) ? e.changedTouches[0].clientX : null;
  if(endX !== null){
    const diff = endX - touchStartX;
    if(Math.abs(diff) > 40){
      if(diff < 0) moveLeft(); else moveRight();
    }
  }
  touchStartX = null;
});

/* === Obstacles === */
function spawnObstacle(){
  // choose a lane not necessarily unique so obstacles can be in same lane stacked
  const lane = Math.floor(rand(0, config.lanes));
  const x = lanesX[lane];
  // start above screen
  const y = -config.obstacleHeight - rand(10,140);
  // small random horizontal offset to look less grid-like
  const wobble = rand(-8,8);
  state.obstacles.push({lane,x,y,wobble,passed:false, color: randColor()});
}

function randColor(){
  const pal = ['#ff6b6b','#ffd166','#06d6a0','#4ecdc4','#8e7dff','#ffb86b','#ff8fab'];
  return pal[Math.floor(rand(0,pal.length))];
}

/* === Particles / road lines === */
let particles = [];
function spawnParticle(){
  const roadW = config.width * 0.6;
  const left = (config.width-roadW)/2;
  const right = left + roadW;
  particles.push({
    x: rand(left+20,right-20),
    y: -6,
    vy: rand(2,6),
    size: rand(1,3),
    alpha: rand(0.06,0.2)
  });
}

/* === Collision detection === */
function checkCollisions(){
  // Rectangular collision between player and obstacles
  const pw = config.playerWidth, ph = config.playerHeight;
  const px = player.x - pw/2, py = player.y;
  for(const ob of state.obstacles){
    const ox = ob.x - config.obstacleWidth/2 + ob.wobble;
    const oy = ob.y;
    const ow = config.obstacleWidth, oh = config.obstacleHeight;
    if(px < ox + ow && px + pw > ox && py < oy + oh && py + ph > oy){
      return true;
    }
  }
  return false;
}

/* === Main loop === */
function startGame(){
  state.obstacles = [];
  state.score = 0;
  state.spawnInterval = config.spawnInterval;
  state.velocity = config.baseSpeed;
  state.startTime = performance.now();
  state.lastSpawn = 0;
  state.running = true;
  state.paused = false;
  resetPlayer();
  state.lastFrameTime = performance.now();
  requestAnimationFrame(loop);
}

function togglePause(){
  if(!state.running) return;
  state.paused = !state.paused;
  if(!state.paused) {
    // resume last frame time to avoid time jump
    state.lastFrameTime = performance.now();
    requestAnimationFrame(loop);
  }
}

/* UI buttons */
document.getElementById('startBtn').addEventListener('click', ()=>{
  startGame();
});
document.getElementById('pauseBtn').addEventListener('click', ()=>{
  togglePause();
});
document.getElementById('resetBtn').addEventListener('click', ()=>{
  localStorage.removeItem('cd_high');
  state.highScore = 0;
  document.getElementById('highScore').innerText = 0;
});

document.getElementById('toggleShadows').addEventListener('change', (e)=>{ state.showShadows = e.target.checked; });
document.getElementById('toggleParticles').addEventListener('change', (e)=>{ state.showParticles = e.target.checked; });

/* Game Loop */
function loop(now){
  if(!state.running) return;
  if(state.paused){
    draw(); // draw paused overlay
    return;
  }

  const dt = (now - state.lastFrameTime) / 1000; // seconds
  state.lastFrameTime = now;

  // update difficulty over time
  const elapsed = (now - state.startTime) / 1000;
  state.velocity = config.baseSpeed + Math.floor(elapsed / config.speedIncEvery) * 0.6;
  // gradually reduce spawnInterval (makes more obstacles)
  state.spawnInterval = Math.max(config.minSpawnInterval, config.spawnInterval - config.spawnDecreaseRate * dt);

  // spawn logic
  state.lastSpawn += (now - (state.prevSpawnTime || state.lastSpawn || 0));
  if(!state.prevSpawnTime) state.prevSpawnTime = now;
  // simpler spawn using timestamp difference
  if(now - state.prevSpawnTime > state.spawnInterval){
    spawnObstacle();
    state.prevSpawnTime = now;
  }

  // move obstacles
  for(let i=state.obstacles.length-1;i>=0;i--){
    const ob = state.obstacles[i];
    ob.y += state.velocity * 60 * dt; // scale by dt
    // tweak wobble so obstacles drift a little
    ob.wobble += Math.sin((now + i*1234)/500 + i)*0.6*dt;
    // if obstacle passed bottom, remove & increment score
    if(ob.y > config.height + 60){
      state.obstacles.splice(i,1);
      state.score += 10;
      // small chance to spawn extra particle / speed bump
      if(Math.random() < 0.08) spawnParticle();
    }
  }

  // particles
  if(state.showParticles && Math.random() < 0.45) spawnParticle();
  for(let i=particles.length-1;i>=0;i--){
    const p = particles[i];
    p.y += p.vy * 60 * dt;
    p.alpha *= 0.998;
    if(p.y > config.height + 20 || p.alpha < 0.02) particles.splice(i,1);
  }

  // move player smoothly towards targetX
  const dx = player.targetX - player.x;
  player.x += dx * clamp(0.18 + Math.abs(dx)*0.01, 0.08, 0.45);

  // collisions
  if(checkCollisions()){
    // game over
    state.running = false;
    // update high score
    if(state.score > state.highScore){
      state.highScore = state.score;
      localStorage.setItem('cd_high', state.highScore);
    }
    draw(true);
    return;
  }

  // increase score over time
  state.score += Math.floor(20 * dt); // per second points
  draw();
  // request next frame
  requestAnimationFrame(loop);
}

/* === Drawing === */
function draw(gameOver=false){
  // clear
  ctx.clearRect(0,0,config.width,config.height);

  // background gradient
  const g = ctx.createLinearGradient(0,0,0,config.height);
  g.addColorStop(0,'#041020');
  g.addColorStop(1,'#07121a');
  ctx.fillStyle = g;
  ctx.fillRect(0,0,config.width,config.height);

  // road
  const roadW = config.width * 0.6;
  const roadLeft = (config.width - roadW) / 2;
  const roadRight = roadLeft + roadW;
  // road shadow
  ctx.fillStyle = 'rgba(0,0,0,0.5)';
  ctx.fillRect(roadLeft-12,0,roadW+24,config.height);

  // road base
  ctx.fillStyle = '#262a2f';
  roundRect(ctx, roadLeft, 0, roadW, config.height, 20, true, false);

  // lane separators
  const laneWidth = (roadW - 2*config.lanePadding) / config.lanes;
  ctx.lineWidth = 6;
  ctx.setLineDash([24,20]);
  ctx.strokeStyle = 'rgba(255,255,255,0.07)';
  for(let i=1;i<config.lanes;i++){
    const x = roadLeft + config.lanePadding + laneWidth*i;
    ctx.beginPath();
    ctx.moveTo(x, 0);
    ctx.lineTo(x, config.height);
    ctx.stroke();
  }
  ctx.setLineDash([]);

  // particles (dust)
  if(state.showParticles){
    for(const p of particles){
      ctx.globalAlpha = p.alpha;
      ctx.fillStyle = '#b4c6d8';
      ctx.fillRect(p.x, p.y, p.size, p.size*1.6);
    }
    ctx.globalAlpha = 1;
  }

  // draw obstacles (other cars)
  for(const ob of state.obstacles){
    drawCar(ob.x + ob.wobble, ob.y, config.obstacleWidth, config.obstacleHeight, ob.color, false);
  }

  // draw player car
  drawCar(player.x, player.y, config.playerWidth, config.playerHeight, '#4cc3ff', true);

  // UI overlays
  // top-left small HUD
  ctx.fillStyle = 'rgba(0,0,0,0.25)';
  roundRect(ctx, 14, 14, 200, 64, 10, true, false);
  ctx.fillStyle = '#cfe8ff';
  ctx.font = '700 20px system-ui, sans-serif';
  ctx.fillText('Score: ' + Math.floor(state.score), 28, 40);
  ctx.font = '600 12px system-ui, sans-serif';
  ctx.fillStyle = '#9fb0c6';
  ctx.fillText('High: ' + state.highScore, 28, 58);

  // show speed description
  const speedText = document.getElementById('speedText');
  speedText.innerText = state.velocity > 6 ? 'Fast' : state.velocity > 4 ? 'Normal' : 'Slow';
  document.getElementById('score').innerText = Math.floor(state.score);
  document.getElementById('highScore').innerText = state.highScore;

  // paused or game over message
  if(state.paused || !state.running){
    ctx.fillStyle = 'rgba(4,9,12,0.6)';
    roundRect(ctx, config.width/2-220, config.height/2-70, 440, 140, 12, true, false);
    ctx.fillStyle = '#fff';
    ctx.font = '700 28px system-ui, sans-serif';
    const txt = !state.running ? 'Game Over' : 'Paused';
    ctx.fillText(txt, config.width/2 - ctx.measureText(txt).width/2, config.height/2 - 8);

    ctx.font = '600 14px system-ui, sans-serif';
    if(!state.running){
      ctx.fillStyle = '#ffd5d5';
      const s = 'Final Score: ' + Math.floor(state.score);
      ctx.fillText(s, config.width/2 - ctx.measureText(s).width/2, config.height/2 + 18);
      ctx.fillStyle = '#9fb0c6';
      ctx.font = '500 12px system-ui, sans-serif';
      const instr = 'Click Start to play again.';
      ctx.fillText(instr, config.width/2 - ctx.measureText(instr).width/2, config.height/2 + 42);
    } else {
      ctx.fillStyle = '#9fb0c6';
      ctx.font = '500 12px system-ui, sans-serif';
      const instr = 'Press Space to resume';
      ctx.fillText(instr, config.width/2 - ctx.measureText(instr).width/2, config.height/2 + 18);
    }
  }
}

/* drawCar: simple stylized car drawing */
function drawCar(cx, cy, w, h, color, isPlayer){
  const x = cx - w/2;
  const y = cy;
  // shadow
  if(state.showShadows){
    ctx.fillStyle = 'rgba(0,0,0,0.26)';
    roundRect(ctx, x+6, y + h - 6, w-12, 6, 3, true, false);
  }
  // body
  const grad = ctx.createLinearGradient(x, y, x, y+h);
  grad.addColorStop(0, shade(color, 0.08));
  grad.addColorStop(1, shade(color, -0.14));
  ctx.fillStyle = grad;
  roundRect(ctx, x, y, w, h, 8, true, false);

  // windshield
  ctx.fillStyle = 'rgba(255,255,255,0.18)';
  roundRect(ctx, x + w*0.14, y + h*0.12, w*0.72, h*0.26, 4, true, false);

  // headlights / taillights
  if(isPlayer){
    // taillights bottom
    ctx.fillStyle = 'rgba(255,90,90,0.95)';
    ctx.fillRect(x + 8, y + h - 14, 10, 6);
    ctx.fillRect(x + w - 18, y + h - 14, 10, 6);
  } else {
    // headlights on obstacle
    ctx.fillStyle = 'rgba(255,255,200,0.95)';
    ctx.fillRect(x + 8, y + 8, 8, 6);
    ctx.fillRect(x + w - 16, y + 8, 8, 6);
  }

  // wheels
  ctx.fillStyle = '#11161a';
  const wheelW = Math.max(6, w*0.18);
  const wheelH = 10;
  ctx.fillRect(x + 6, y + h - wheelH/1.1, wheelW, wheelH);
  ctx.fillRect(x + w - 6 - wheelW, y + h - wheelH/1.1, wheelW, wheelH);
}

/* Utility: rounded rect */
function roundRect(ctx, x, y, w, h, r, fill, stroke) {
  if (typeof r === 'undefined') r = 5;
  ctx.beginPath();
  ctx.moveTo(x + r, y);
  ctx.arcTo(x + w, y, x + w, y + h, r);
  ctx.arcTo(x + w, y + h, x, y + h, r);
  ctx.arcTo(x, y + h, x, y, r);
  ctx.arcTo(x, y, x + w, y, r);
  ctx.closePath();
  if (fill) ctx.fill();
  if (stroke) ctx.stroke();
}

/* Utility: shade color */
function shade(hex, percent) {
  // hex -> rgb, shift towards black/white by percent (- to darken, + to lighten)
  const c = hex.replace('#','');
  const num = parseInt(c,16);
  let r = (num >> 16);
  let g = (num >> 8) & 0x00FF;
  let b = num & 0x0000FF;
  r = Math.min(255, Math.max(0, r + (255 - r) * percent));
  g = Math.min(255, Math.max(0, g + (255 - g) * percent));
  b = Math.min(255, Math.max(0, b + (255 - b) * percent));
  return 'rgb(' + Math.floor(r) + ',' + Math.floor(g) + ',' + Math.floor(b) + ')';
}

/* Initialize UI values */
document.getElementById('highScore').innerText = state.highScore;

/* Start with a demo paused frame */
draw();

/* Offer a quick auto-start on first clic
