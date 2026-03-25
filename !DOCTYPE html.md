<!DOCTYPE html>  
<html>  
<head>  
<meta charset="UTF-8">  
<title>Snake Mobile</title>  
<style>  
body {  
  margin: 0;  
  background: #111;  
  display: flex;  
  justify-content: center;  
  align-items: center;  
  height: 100vh;  
}  
canvas {  
  background: #222;  
}  
</style>  
</head>  
<body>  
  
<canvas id="game" width="400" height="400"></canvas>  
  
<script>  
const canvas = document.getElementById("game");  
const ctx = canvas.getContext("2d");  
  
let snake = [{x: 200, y: 200}];  
let food = {x: 100, y: 100};  
let dx = 20;  
let dy = 0;  
  
let touchStartX = 0;  
let touchStartY = 0;  
  
canvas.addEventListener("touchstart", e => {  
  touchStartX = e.touches[0].clientX;  
  touchStartY = e.touches[0].clientY;  
});  
  
canvas.addEventListener("touchend", e => {  
  let dxTouch = e.changedTouches[0].clientX - touchStartX;  
  let dyTouch = e.changedTouches[0].clientY - touchStartY;  
  
  if (Math.abs(dxTouch) > Math.abs(dyTouch)) {  
    if (dxTouch > 0 && dx === 0) { dx = 20; dy = 0; }  
    else if (dxTouch < 0 && dx === 0) { dx = -20; dy = 0; }  
  } else {  
    if (dyTouch > 0 && dy === 0) { dx = 0; dy = 20; }  
    else if (dyTouch < 0 && dy === 0) { dx = 0; dy = -20; }  
  }  
});  
  
function drawGame() {  
  ctx.fillStyle = "#111";  
  ctx.fillRect(0, 0, 400, 400);  
  
  ctx.fillStyle = "lime";  
  snake.forEach(p => ctx.fillRect(p.x, p.y, 20, 20));  
  
  ctx.fillStyle = "red";  
  ctx.fillRect(food.x, food.y, 20, 20);  
  
  const head = {x: snake[0].x + dx, y: snake[0].y + dy};  
  
  if (  
    head.x < 0 || head.x >= 400 ||  
    head.y < 0 || head.y >= 400 ||  
    snake.some(p => p.x === head.x && p.y === head.y)  
  ) {  
    alert("Game Over");  
    snake = [{x: 200, y: 200}];  
    dx = 20; dy = 0;  
  }  
  
  snake.unshift(head);  
  
  if (head.x === food.x && head.y === food.y) {  
    food = {  
      x: Math.floor(Math.random() * 20) * 20,  
      y: Math.floor(Math.random() * 20) * 20  
    };  
  } else {  
    snake.pop();  
  }  
}  
  
setInterval(drawGame, 100);  
</script>  
  
</body>  
</html>  
