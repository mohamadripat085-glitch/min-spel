<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Neon Dodger - mohameds spal 🎮</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      background: #0d0f1a;
      color: #fff;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      height: 100vh;
      overflow: hidden;
      transition: filter 0.3s ease;
    }
    body.inverted { filter: invert(1); }
    #ui {
      display: flex;
      gap: 30px;
      font-size: 1.2rem;
      margin-bottom: 12px;
      font-weight: bold;
      letter-spacing: 1px;
    }
    .score-val { color: #00f2fe; }
    .high-val { color: #f9d423; }
    canvas {
      background: #141829;
      border: 2px solid #00f2fe;
      border-radius: 8px;
      box-shadow: 0 0 20px rgba(0, 242, 254, 0.25);
    }
    #overlay {
      position: absolute;
      text-align: center;
      background: rgba(13, 15, 26, 0.85);
      padding: 25px 40px;
      border-radius: 10px;
      border: 1px solid #00f2fe;
    }
    button {
      margin-top: 15px;
      padding: 10px 24px;
      font-size: 1rem;
      font-weight: bold;
      color: #0d0f1a;
      background: #00f2fe;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    button:hover { background: #4facfe; }
  </style>
</head>
<body>

  <div id="ui">
    <div>SCORE: <span id="score" class="score-val">0</span></div>
    <div>BEST: <span id="highscore" class="high-val">0</span></div>
  </div>

  <canvas id="game" width="480" height="540"></canvas>

  <div id="overlay">
    <h1 id="title">NEON DODGER</h1>
    <p id="subtitle" style="margin-top:8px; color:#aaa;">Use Left / Right arrows or A / D to dodge</p>
    <button id="startBtn">Play Game</button>
  </div>

  <script>
    const canvas = document.getElementById('game');
    const ctx = canvas.getContext('2d');
    const scoreEl = document.getElementById('score');
    const highEl = document.getElementById('highscore');
    const overlay = document.getElementById('overlay');
    const titleEl = document.getElementById('title');
    const subtitleEl = document.getElementById('subtitle');
    const startBtn = document.getElementById('startBtn');

    // Ichmet Cloud Save Key
    const SAVE_KEY = 'ichmet_save_neondodger_highscore';
    let highScore = parseInt(localStorage.getItem(SAVE_KEY)) || 0;
    highEl.textContent = highScore;

    let player, obstacles, particles, score, gameRunning, shakeTime = 0;
    const keys = {};

    window.addEventListener('keydown', e => keys[e.key] = true);
    window.addEventListener('keyup', e => keys[e.key] = false);

    // Listener for Ichmet Owner Dashboard Effects
    window.addEventListener('message', (event) => {
      const data = event.data;
      const effect = typeof data === 'string' ? data : (data?.effect || data?.type || '');
      if (effect.toLowerCase().includes('shake')) {
        shakeTime = 30;
      } else if (effect.toLowerCase().includes('invert')) {
        document.body.classList.toggle('inverted');
      } else if (effect.toLowerCase().includes('confetti')) {
        spawnConfetti();
      }
    });

    function spawnConfetti() {
      const colors = ['#00f2fe', '#f9d423', '#ff4b2b', '#00ff87', '#ff00cc'];
      for (let i = 0; i < 60; i++) {
        particles.push({
          x: Math.random() * canvas.width,
          y: -10,
          vx: (Math.random() - 0.5) * 4,
          vy: Math.random() * 4 + 2,
          color: colors[Math.floor(Math.random() * colors.length)],
          size: Math.random() * 6 + 4
        });
      }
    }

    function resetGame() {
      player = { x: 220, y: 480, w: 40, h: 40, speed: 6 };
      obstacles = [];
      particles = [];
      score = 0;
      scoreEl.textContent = score;
      gameRunning = true;
      overlay.style.display = 'none';
      loop();
    }

    function gameOver() {
      gameRunning = false;
      if (score > highScore) {
        highScore = score;
        highEl.textContent = highScore;
        localStorage.setItem(SAVE_KEY, highScore);
      }
      titleEl.textContent = 'GAME OVER';
      subtitleEl.textContent = `Final Score: ${score}`;
      startBtn.textContent = 'Play Again';
      overlay.style.display = 'block';
    }

    function loop() {
      if (!gameRunning) return;

      ctx.save();
      if (shakeTime > 0) {
        ctx.translate((Math.random() - 0.5) * 12, (Math.random() - 0.5) * 12);
        shakeTime--;
      }

      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // Move Player
      if ((keys['ArrowLeft'] || keys['a'] || keys['A']) && player.x > 0) player.x -= player.speed;
      if ((keys['ArrowRight'] || keys['d'] || keys['D']) && player.x + player.w < canvas.width) player.x += player.speed;

      // Draw Player
      ctx.fillStyle = '#00f2fe';
      ctx.shadowBlur = 12;
      ctx.shadowColor = '#00f2fe';
      ctx.fillRect(player.x, player.y, player.w, player.h);
      ctx.shadowBlur = 0;

      // Spawn Obstacles
      if (Math.random() < 0.04 + (score * 0.0005)) {
        const size = Math.random() * 30 + 25;
        obstacles.push({
          x: Math.random() * (canvas.width - size),
          y: -size,
          w: size,
          h: size,
          speed: 3.5 + (score * 0.08)
        });
      }

      // Update & Draw Obstacles
      ctx.fillStyle = '#ff4b2b';
      for (let i = obstacles.length - 1; i >= 0; i--) {
        const o = obstacles[i];
        o.y += o.speed;
        ctx.fillRect(o.x, o.y, o.w, o.h);

        // Collision Detection
        if (
          player.x < o.x + o.w &&
          player.x + player.w > o.x &&
          player.y < o.y + o.h &&
          player.y + player.h > o.y
        ) {
          ctx.restore();
          return gameOver();
        }

        // Scored
        if (o.y > canvas.height) {
          obstacles.splice(i, 1);
          score++;
          scoreEl.textContent = score;
        }
      }

      // Update & Draw Confetti Particles
      for (let i = particles.length - 1; i >= 0; i--) {
        const p = particles[i];
        p.x += p.vx;
        p.y += p.vy;
        ctx.fillStyle = p.color;
        ctx.fillRect(p.x, p.y, p.size, p.size);
        if (p.y > canvas.height) particles.splice(i, 1);
      }

      ctx.restore();
      requestAnimationFrame(loop);
    }

    startBtn.addEventListener('click', resetGame);
  </script>
</body>
</html>
