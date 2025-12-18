# platformer-game
exiting
<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Platformer O'yin</title>
<style>
  body {
    margin: 0;
    background: linear-gradient(to top, #1e3c72, #2a5298);
    overflow: hidden;
    font-family: Arial, sans-serif;
  }
  canvas {
    background: linear-gradient(to bottom, #87ceeb, #b0e0ff);
    display: block;
    margin: 60px auto 0;
    border: 3px solid #333;
    border-radius: 10px;
  }
  #score, #level, #record {
    position: fixed;
    top: 10px;
    font-size: 24px;
    color: white;
    font-weight: bold;
    user-select: none;
    z-index: 10;
    text-shadow: 1px 1px 3px black;
  }
  #score { left: 10px; }
  #level { right: 10px; }
  #record {
    left: 50%;
    transform: translateX(-50%);
  }
  #gameOver {
    position: fixed;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    font-size: 56px;
    color: red;
    font-weight: bold;
    display: none;
    user-select: none;
    text-align: center;
    z-index: 20;
    text-shadow: 2px 2px 5px black;
  }
  #restartBtn {
    display: none;
    position: fixed;
    top: 65%; left: 50%;
    transform: translateX(-50%);
    padding: 14px 28px;
    font-size: 28px;
    cursor: pointer;
    border: 3px solid #333;
    background: white;
    border-radius: 10px;
    user-select: none;
    z-index: 20;
    box-shadow: 2px 2px 5px rgba(0,0,0,0.3);
  }
  #restartBtn:hover {
    background: #eee;
  }
</style>
</head>
<body>

<div id="score">Ball: 0</div>
<div id="level">Daraja: 1</div>
<div id="record">Rekord: 0</div>
<canvas id="gameCanvas" width="800" height="450"></canvas>
<div id="gameOver">GAME OVER</div>
<button id="restartBtn">Qayta boshlash</button>

<script>
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
const WIDTH = canvas.width;
const HEIGHT = canvas.height;
const gravity = 0.7;
const friction = 0.8;
let keys = {};
document.addEventListener('keydown', e => keys[e.code] = true);
document.addEventListener('keyup', e => keys[e.code] = false);

class Platform {
  constructor(x, y, w, h) {
    this.x = x; this.y = y; this.width = w; this.height = h;
  }
  draw() {
    let grad = ctx.createLinearGradient(this.x, this.y, this.x, this.y + this.height);
    grad.addColorStop(0, '#3a7d44');
    grad.addColorStop(1, '#2e8b57');
    ctx.fillStyle = grad;
    ctx.fillRect(this.x, this.y, this.width, this.height);
    ctx.strokeStyle = '#145214';
    ctx.lineWidth = 2;
    ctx.strokeRect(this.x, this.y, this.width, this.height);
  }
}

class Coin {
  constructor(x, y) {
    this.x = x; this.y = y; this.r = 10; this.collected = false;
    this.rotation = 0;
  }
  draw() {
    if (this.collected) return;
    ctx.save();
    ctx.translate(this.x, this.y);
    this.rotation += 0.1;
    ctx.rotate(this.rotation);
    ctx.fillStyle = 'gold';
    ctx.beginPath();
    ctx.ellipse(0, 0, this.r, this.r * 1.3, 0, 0, Math.PI * 2);
    ctx.fill();
    ctx.strokeStyle = 'orange';
    ctx.lineWidth = 2;
    ctx.stroke();
    ctx.strokeStyle = 'rgba(255, 215, 0, 0.7)';
    ctx.lineWidth = 1;
    for (let i = 0; i < 8; i++) {
      ctx.beginPath();
      ctx.moveTo(0, 0);
      ctx.lineTo(0, -this.r * 1.3);
      ctx.stroke();
      ctx.rotate(Math.PI / 4);
    }
    ctx.restore();
  }
  check(player) {
    if (this.collected) return false;
    let dx = Math.abs(this.x - (player.x + player.width / 2));
    let dy = Math.abs(this.y - (player.y + player.height / 2));
    if (dx < this.r + player.width / 2 && dy < this.r + player.height / 2) {
      this.collected = true;
      coinSound.currentTime = 0;
      coinSound.play();
      return true;
    }
    return false;
  }
}

class Player {
  constructor() {
    this.width = 40; this.height = 60;
    this.x = 50; this.y = HEIGHT - this.height - 20;
    this.velX = 0; this.velY = 0;
    this.speed = 5;
    this.jumping = false;
    this.grounded = false;
  }
  update(platforms) {
    if (gameOver) return;
    if (keys['ArrowRight'] && this.velX < this.speed) this.velX++;
    if (keys['ArrowLeft'] && this.velX > -this.speed) this.velX--;
    if ((keys['Space'] || keys['ArrowUp']) && !this.jumping && this.grounded) {
      this.jumping = true;
      this.grounded = false;
      this.velY = -15;
      jumpSound.currentTime = 0; jumpSound.play();
    }
    this.velX *= friction;
    this.velY += gravity;
    this.x += this.velX;
    this.y += this.velY;
    if (this.x < 0) { this.x = 0; this.velX = 0; }
    if (this.x + this.width > WIDTH) { this.x = WIDTH - this.width; this.velX = 0; }
    if (this.y > HEIGHT) endGame();
    this.grounded = false;
    for (let plat of platforms) {
      let pRect = { x: this.x, y: this.y, width: this.width, height: this.height };
      let platRect = { x: plat.x, y: plat.y, width: plat.width, height: plat.height };
      if (checkCollision(pRect, platRect)) {
        if (this.velY > 0 && this.y + this.height - this.velY <= plat.y) {
          this.y = plat.y - this.height;
          this.velY = 0;
          this.jumping = false;
          this.grounded = true;
        } else if (this.x + this.width - this.velX <= plat.x) {
          this.x = plat.x - this.width;
          this.velX = 0;
        } else if (this.x - this.velX >= plat.x + plat.width) {
          this.x = plat.x + plat.width;
          this.velX = 0;
        }
      }
    }
  }
  draw() {
    ctx.fillStyle = '#0000FF';
    ctx.fillRect(this.x, this.y, this.width, this.height);
    ctx.fillStyle = 'white';
    ctx.beginPath();
    ctx.arc(this.x + this.width * 0.3, this.y + this.height * 0.3, 6, 0, Math.PI * 2);
    ctx.arc(this.x + this.width * 0.7, this.y + this.height * 0.3, 6, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = 'black';
    ctx.beginPath();
    ctx.arc(this.x + this.width * 0.3, this.y + this.height * 0.3, 3, 0, Math.PI * 2);
    ctx.arc(this.x + this.width * 0.7, this.y + this.height * 0.3, 3, 0, Math.PI * 2);
    ctx.fill();
  }
}

function checkCollision(r1, r2) {
  return r1.x < r2.x + r2.width &&
    r1.x + r1.width > r2.x &&
    r1.y < r2.y + r2.height &&
    r1.y + r1.height > r2.y;
}

let platforms = [];
let coins = [];
let player = new Player();
let scrollSpeed = 2;
let gameOver = false;
let score = 0;
let level = 1;
const groundHeight = 20;

let record = localStorage.getItem('platformerRecord') || 0;

document.getElementById('record').textContent = 'Rekord: ' + record;

platforms.push(new Platform(0, HEIGHT - groundHeight, WIDTH, groundHeight));

function createPlatform(lastX, lastY) {
  let gap = Math.random() * 150 + 100;
  let width = Math.random() * 70 + 80;
  let x = lastX + gap;
  let y = lastY + (Math.random() * 100 - 50);
  y = Math.min(Math.max(y, 150), HEIGHT - groundHeight - 50);
  return new Platform(x, y, width, 15);
}

function createCoin(platform) {
  let x = platform.x + Math.random() * (platform.width - 20) + 10;
  let y = platform.y - 15;
  return new Coin(x, y);
}

for (let i = 0; i < 5; i++) {
  if (i > 0) {
    let p = createPlatform(platforms[platforms.length - 1].x, platforms[platforms.length - 1].y);
    platforms.push(p);
    coins.push(createCoin(p));
  }
}

function endGame() {
  gameOver = true;
  if(score > record){
    record = score;
    localStorage.setItem('platformerRecord', record);
    document.getElementById('record').textContent = 'Rekord: ' + record;
  }
  document.getElementById('gameOver').style.display = 'block';
  document.getElementById('restartBtn').style.display = 'inline-block';
  gameOverSound.currentTime = 0;
  gameOverSound.play();
}

document.getElementById('restartBtn').addEventListener('click', () => {
  gameOver = false;
  document.getElementById('gameOver').style.display = 'none';
  document.getElementById('restartBtn').style.display = 'none';
  score = 0;
  level = 1;
  document.getElementById('score').textContent = 'Ball: 0';
  document.getElementById('level').textContent = 'Daraja: 1';
  platforms = [new Platform(0, HEIGHT - groundHeight, WIDTH, groundHeight)];
  coins = [];
  player = new Player();
  for (let i = 0; i < 5; i++) {
    if (i > 0) {
      let p = createPlatform(platforms[platforms.length - 1].x, platforms[platforms.length - 1].y);
      platforms.push(p);
      coins.push(createCoin(p));
    }
  }
  scrollSpeed = 2;
  gameLoop();
});

function gameLoop() {
  if (gameOver) return;
  ctx.clearRect(0, 0, WIDTH, HEIGHT);

  platforms.forEach(p => { p.x -= scrollSpeed; p.draw(); });
  coins.forEach(c => {
    c.x -= scrollSpeed;
    c.draw();
    if (c.check(player)) {
      score++;
      document.getElementById('score').textContent = 'Ball: ' + score;
    }
  });

  if (platforms[0].x + platforms[0].width < 0) platforms.shift();
  if (coins.length && coins[0].x + coins[0].r < 0) coins.shift();

  let last = platforms[platforms.length - 1];
  if (last.x + last.width < WIDTH) {
    let p = createPlatform(last.x, last.y);
    platforms.push(p);
    coins.push(createCoin(p));
  }

  if (score > 0 && score % 10 === 0) {
    level = Math.floor(score / 10) + 1;
    scrollSpeed = 2 + level * 0.5;
    document.getElementById('level').textContent = 'Daraja: ' + level;
  }

  player.update(platforms);
  player.draw();

  requestAnimationFrame(gameLoop);
}

const jumpSound = new Audio('https://actions.google.com/sounds/v1/cartoon/wood_plank_flicks.ogg');
const coinSound = new Audio('https://actions.google.com/sounds/v1/cartoon/clang_and_wobble.ogg');
const gameOverSound = new Audio('https://actions.google.com/sounds/v1/cartoon/wood_break.ogg');

gameLoop();
</script>

</body>
</html>

