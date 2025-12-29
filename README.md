[simple_tank_game.html](https://github.com/user-attachments/files/24375249/simple_tank_game.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Tank Game</title>
  <style>
    body {
      margin: 0;
      background: #111;
      color: #fff;
      font-family: Arial, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    canvas {
      background: #2b7a2b;
      border: 3px solid #333;
    }
    .hint {
      position: fixed;
      bottom: 10px;
      font-size: 14px;
      opacity: 0.8;
    }
  </style>
</head>
<body>
  <canvas id="game" width="800" height="500"></canvas>
  <div class="hint">WASD / Arrow keys = Move | Space = Shoot</div>

  <script>
    const canvas = document.getElementById("game");
    const ctx = canvas.getContext("2d");

    const keys = {};
    document.addEventListener("keydown", e => keys[e.key] = true);
    document.addEventListener("keyup", e => keys[e.key] = false);

    const tank = {
      x: 400,
      y: 250,
      angle: 0,
      speed: 2,
      size: 20
    };

    const bullets = [];

    function shoot() {
      bullets.push({
        x: tank.x,
        y: tank.y,
        angle: tank.angle,
        speed: 5
      });
    }

    let canShoot = true;

    function update() {
      // Rotation
      if (keys["a"] || keys["ArrowLeft"]) tank.angle -= 0.05;
      if (keys["d"] || keys["ArrowRight"]) tank.angle += 0.05;

      // Movement
      if (keys["w"] || keys["ArrowUp"]) {
        tank.x += Math.cos(tank.angle) * tank.speed;
        tank.y += Math.sin(tank.angle) * tank.speed;
      }
      if (keys["s"] || keys["ArrowDown"]) {
        tank.x -= Math.cos(tank.angle) * tank.speed;
        tank.y -= Math.sin(tank.angle) * tank.speed;
      }

      // Shooting
      if (keys[" "] && canShoot) {
        shoot();
        canShoot = false;
        setTimeout(() => canShoot = true, 300);
      }

      // Bullets update
      bullets.forEach(b => {
        b.x += Math.cos(b.angle) * b.speed;
        b.y += Math.sin(b.angle) * b.speed;
      });

      // Remove offscreen bullets
      for (let i = bullets.length - 1; i >= 0; i--) {
        if (
          bullets[i].x < 0 || bullets[i].x > canvas.width ||
          bullets[i].y < 0 || bullets[i].y > canvas.height
        ) {
          bullets.splice(i, 1);
        }
      }
    }

    function drawTank() {
      ctx.save();
      ctx.translate(tank.x, tank.y);
      ctx.rotate(tank.angle);

      // Body
      ctx.fillStyle = "#444";
      ctx.fillRect(-tank.size, -tank.size / 2, tank.size * 2, tank.size);

      // Turret
      ctx.fillStyle = "#222";
      ctx.fillRect(0, -4, tank.size + 10, 8);

      ctx.restore();
    }

    function draw() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      drawTank();

      // Bullets
      ctx.fillStyle = "yellow";
      bullets.forEach(b => {
        ctx.beginPath();
        ctx.arc(b.x, b.y, 3, 0, Math.PI * 2);
        ctx.fill();
      });
    }

    function gameLoop() {
      update();
      draw();
      requestAnimationFrame(gameLoop);
    }

    gameLoop();
  </script>
</body>
</html>
