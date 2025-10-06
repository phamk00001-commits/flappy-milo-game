import React, { useRef, useEffect, useState } from "react";
export default function FlappyMiloGame() {
const canvasRef = useRef(null);
const rafRef = useRef(null);
const [running, setRunning] = useState(false);
const [gameOver, setGameOver] = useState(false);
const [score, setScore] = useState(0);
const [best, setBest] = useState(() => Number(localStorage.getItem('flappyMiloBest') || 0));
const [message, setMessage] = useState('Chạm hoặc nhấn SPACE để bay');
const levelSettings = { gravity: 0.4, flapPower: -8, gapMin: 170, gapMax: 200, speed: 1.8 };
function playTone(type = 'success') {
try {
const ctx = new (window.AudioContext || window.webkitAudioContext)();
const o = ctx.createOscillator();
const g = ctx.createGain();
o.type = type === 'success' ? 'sine' : type === 'hit' ? 'square' : 'triangle';
o.frequency.value = type === 'success' ? 880 : type === 'hit' ? 200 : 440;
g.gain.value = 0.06;
o.connect(g);
g.connect(ctx.destination);
o.start();
o.stop(ctx.currentTime + 0.12);
} catch (e) {}
}
const stateRef = useRef({
bird: { x: 80, y: 150, vy: 0, radius: 18 },
obstacles: [],
lastSpawn: 0,
width: 360,
height: 600
});
function resetGame() {
const { width, height } = stateRef.current;
stateRef.current.bird = { x: Math.max(60, width * 0.2), y: height / 2, vy: 0, radius: 18 };
stateRef.current.obstacles = [];
stateRef.current.lastSpawn = 0;
setScore(0);
setGameOver(false);
setMessage('Chạm hoặc nhấn SPACE để bay');
}
function flap() {
if (gameOver) return;
const s = levelSettings;
stateRef.current.bird.vy = s.flapPower;
setMessage('');
playTone('success');
}
function spawnObstacle(now) {
const { width, height } = stateRef.current;
const s = levelSettings;
const gap = randomInt(s.gapMin, s.gapMax);
const topH = randomInt(40, height - gap - 120);
const obstacle = { x: width + 30, width: 56, topH, bottomY: topH + gap, passed: false };
stateRef.current.obstacles.push(obstacle);
stateRef.current.lastSpawn = now;
}
function randomInt(a, b) { return Math.floor(Math.random() * (b - a + 1)) + a; }
useEffect(() => {
const canvas = canvasRef.current;
const ctx = canvas.getContext('2d');
code
Code
function resize() {
  const parent = canvas.parentElement;
  const w = Math.min(parent.clientWidth || 420, 420);
  const h = Math.round((w / 360) * 600);
  canvas.width = w;
  canvas.height = h;
  stateRef.current.width = w;
  stateRef.current.height = h;
  stateRef.current.bird.radius = Math.max(14, Math.round(h * 0.03));
  draw();
}

window.addEventListener('resize', resize);
resize();

function step(ts) {
  const s = levelSettings;
  const st = stateRef.current;
  const bird = st.bird;

  bird.vy += s.gravity;
  bird.y += bird.vy;

  if (!st.lastSpawn) st.lastSpawn = ts;
  if (ts - st.lastSpawn > 1800) spawnObstacle(ts);

  for (let ob of st.obstacles) ob.x -= s.speed;
  st.obstacles = st.obstacles.filter(ob => ob.x + ob.width > -50);

  for (let ob of st.obstacles) {
    if (circleRectCollide(bird, { x: ob.x, y: 0, w: ob.width, h: ob.topH }) ||
        circleRectCollide(bird, { x: ob.x, y: ob.bottomY, w: ob.width, h: st.height - ob.bottomY })) {
      endGame();
    }
    if (!ob.passed && ob.x + ob.width < bird.x - 6) {
      ob.passed = true;
      setScore(p => { const n = p + 1; playTone('tick'); if (n > best) { setBest(n); localStorage.setItem('flappyMiloBest', n); } return n; });
    }
  }

  if (bird.y + bird.radius > st.height - 10) { bird.y = st.height - 10 - bird.radius; endGame(); }
  if (bird.y - bird.radius < 0) { bird.y = bird.radius; bird.vy = 0; }

  draw();
  if (!gameOver && running) rafRef.current = requestAnimationFrame(step);
}

function draw() {
  const st = stateRef.current; const bird = st.bird;
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  const g = ctx.createLinearGradient(0, 0, 0, canvas.height);
  g.addColorStop(0, '#A0E9FF'); g.addColorStop(1, '#C8F7D6'); ctx.fillStyle = g; ctx.fillRect(0, 0, canvas.width, canvas.height);
  drawSun(ctx, canvas.width, canvas.height);
  for (let ob of st.obstacles) { drawMiloBox(ctx, ob.x, 0, ob.width, ob.topH, st.height); drawMiloBox(ctx, ob.x, ob.bottomY, ob.width, st.height - ob.bottomY, st.height); }
  ctx.fillStyle = '#6BB34B'; ctx.fillRect(0, canvas.height - 10, canvas.width, 10);
  drawBird(ctx, bird.x, bird.y, bird.radius);
  ctx.font = `bold ${Math.max(18, Math.round(canvas.width * 0.08))}px Arial`; ctx.fillStyle = 'rgba(255,255,255,0.95)'; ctx.textAlign = 'center'; ctx.fillText(`${score}`, canvas.width / 2, Math.round(canvas.height * 0.12));

  if (!running && !gameOver) { ctx.font = `bold ${Math.max(14, Math.round(canvas.width * 0.045))}px Arial`; ctx.fillStyle = 'rgba(0,0,0,0.6)'; ctx.fillText(message, canvas.width / 2, Math.round(canvas.height * 0.2)); }
  if (gameOver) {
    ctx.fillStyle = 'rgba(0,0,0,0.6)'; ctx.fillRect(canvas.width * 0.12, canvas.height * 0.28, canvas.width * 0.76, canvas.height * 0.38);
    ctx.fillStyle = '#fff'; ctx.font = `bold ${Math.max(18, Math.round(canvas.width * 0.06))}px Arial`; ctx.textAlign = 'center';
    ctx.fillText('Trò chơi kết thúc', canvas.width / 2, canvas.height * 0.38);
    ctx.fillText(`Điểm: ${score}`, canvas.width / 2, canvas.height * 0.48);
    ctx.fillText(`Cao nhất: ${best}`, canvas.width / 2, canvas.height * 0.56);
  }
}

function endGame() {
  if (!gameOver) { setGameOver(true); setRunning(false); playTone('hit'); setMessage('Thua rồi!'); if (rafRef.current) cancelAnimationFrame(rafRef.current); }
}

function drawBird(ctx, x, y, r) {
  ctx.save(); ctx.beginPath(); ctx.fillStyle = '#FFCC33'; ctx.strokeStyle = '#E69A00'; ctx.lineWidth = 2;
  ctx.ellipse(x, y, r + 4, r, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
  ctx.beginPath(); ctx.fillStyle = '#000'; ctx.arc(x + Math.max(6, r * 0.3), y - Math.max(2, r * 0.15), Math.max(3, Math.round(r * 0.22)), 0, Math.PI * 2); ctx.fill();
  ctx.beginPath(); ctx.fillStyle = '#FF6B00'; ctx.moveTo(x + r, y); ctx.lineTo(x + r + 12, y - 6); ctx.lineTo(x + r + 12, y + 6); ctx.closePath(); ctx.fill(); ctx.restore();
}

function drawMiloBox(ctx, x, y, w, h) {
  ctx.save(); ctx.fillStyle = '#5A9B2C'; roundRect(ctx, x, y, w, h, 6); ctx.fill(); ctx.fillStyle = '#FFF'; roundRect(ctx, x + 6, y + (h / 2 - 12), w - 12, 24, 4); ctx.fill();
  ctx.fillStyle = '#2D6A1F'; ctx.font = `bold 14px Arial`; ctx.textAlign = 'center'; ctx.fillText('MILO', x + w / 2, y + h / 2 + 5); ctx.strokeStyle = '#3f6f1d'; ctx.lineWidth = 2; roundRect(ctx, x, y, w, h, 6); ctx.stroke(); ctx.restore();
}

function roundRect(ctx, x, y, w, h, r) { ctx.beginPath(); ctx.moveTo(x + r, y); ctx.arcTo(x + w, y, x + w, y + h, r); ctx.arcTo(x + w, y + h, x, y + h, r); ctx.arcTo(x, y + h, x, y, r); ctx.arcTo(x, y, x + w, y, r); ctx.closePath(); }

function circleRectCollide(circle, rect) {
  const cx = circle.x, cy = circle.y, r = circle.radius; const rx = rect.x, ry = rect.y, rw = rect.w, rh = rect.h;
  const nx = Math.max(rx, Math.min(cx, rx + rw)); const ny = Math.max(ry, Math.min(cy, ry + rh));
  const dx = cx - nx, dy = cy - ny; return dx * dx + dy * dy < r * r;
}

function drawSun(ctx, w, h) {
  ctx.save(); const sx = Math.max(40, Math.round(w * 0.85)); const sy = Math.max(40, Math.round(h * 0.12));
  ctx.beginPath(); ctx.fillStyle = '#FFD24D'; ctx.arc(sx, sy, Math.round(w * 0.08), 0, Math.PI * 2); ctx.fill(); ctx.restore();
}

function onPointer(e) { e.preventDefault(); if (!running && !gameOver) { setRunning(true); rafRef.current = requestAnimationFrame(step); } flap(); }
function onKey(e) { if (e.code === 'Space') { if (!running && !gameOver) { setRunning(true); rafRef.current = requestAnimationFrame(step); } flap(); } }

canvas.addEventListener('pointerdown', onPointer);
window.addEventListener('keydown', onKey);

draw();

return () => {
  window.removeEventListener('resize', resize);
  canvas.removeEventListener('pointerdown', onPointer);
  window.removeEventListener('keydown', onKey);
  if (rafRef.current) cancelAnimationFrame(rafRef.current);
};
}, [running, gameOver, score]);
function handleRestart() { resetGame(); setRunning(true); setGameOver(false); }
return (
<div className="p-3 max-w-md mx-auto" style={{ fontFamily: 'Arial, Helvetica, sans-serif' }}>
<div className="text-center mb-2">
<h1 style={{ fontSize: 20, fontWeight: '700' }}>Chim Bay — Hộp MILO</h1>
<p style={{ fontSize: 14, marginTop: 6 }}>Trò chơi dễ, vui nhộn cho trẻ em. Không quảng cáo — Không đăng nhập.</p>
</div>
<div style={{ borderRadius: 12, overflow: 'hidden', boxShadow: '0 6px 18px rgba(0,0,0,0.12)', position: 'relative' }}>
<canvas ref={canvasRef} style={{ display: 'block', width: '100%', touchAction: 'none' }} />
{gameOver && (
<button onClick={handleRestart} style={{ position: 'absolute', top: '50%', left: '50%', transform: 'translate(-50%,-50%)', ...bigButtonStyle }}>CHƠI LẠI</button>
)}
</div>
<div className="mt-3" style={{ textAlign: 'center', fontSize: 16, fontWeight: 600 }}>Điểm: {score} | Cao nhất: {best}</div>
<div style={{ marginTop: 12, fontSize: 13, color: '#334' }}>Chạm màn hình hoặc nhấn phím Space để chim vỗ cánh, tránh hộp MILO. Mỗi lần vượt qua hộp được +1 điểm.</div>
</div>
);
}
const bigButtonStyle = { background: 'linear-gradient(180deg,#FFB84D,#FF914D)', border: 'none', padding: '10px 20px', borderRadius: 10, fontWeight: 800, fontSize: 16, color: '#fff', boxShadow: '0 6px 12px rgba(255,140,50,0.18)', cursor: 'pointer' };
