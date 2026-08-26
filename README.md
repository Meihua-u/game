# game
一个半吊子游戏
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>小蝙蝠冒险 - 横板移动</title>
    <style>
        * {
            margin: 0;
            padding: 0;
        }
        body {
            background: #1a1a2e;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            font-family: Arial, sans-serif;
        }
        #gameContainer {
            background: #16213e;
            padding: 20px;
            border-radius: 16px;
            box-shadow: 0 0 40px rgba(0, 0, 0, 0.8);
        }
        canvas {
            display: block;
            margin: 0 auto;
            background: linear-gradient(180deg, #0f0c29, #302b63, #24243e);
            border-radius: 8px;
            cursor: none;
        }
        #controls {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 16px;
            color: #a8a8b8;
            font-size: 14px;
        }
        .key-hint {
            background: #2a2a4a;
            padding: 6px 14px;
            border-radius: 6px;
            color: #e0e0ff;
            font-weight: bold;
            letter-spacing: 1px;
        }
        button {
            background: #4a4a7a;
            border: none;
            color: white;
            padding: 8px 20px;
            border-radius: 6px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.2s;
        }
        button:hover {
            background: #6a6aaa;
            transform: scale(1.05);
        }
    </style>
</head>
<body>
    <div id="gameContainer">
        <canvas id="gameCanvas" width="800" height="400"></canvas>
        <div id="controls">
            <span class="key-hint">← → 移动</span>
            <span id="status">🦇 飞行中...</span>
            <button onclick="resetGame()">🔄 重置位置</button>
        </div>
    </div>

    <script>
        // ============================================================
        //  1. 获取画布和上下文
        // ============================================================
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const statusEl = document.getElementById('status');

        // ============================================================
        //  2. 小蝙蝠对象
        // ============================================================
        const bat = {
            x: 200, // 初始X位置
            y: 200, // 初始Y位置
            width: 48,
            height: 40,
            speed: 4,
            direction: 1, // 1=向右, -1=向左
            frame: 0, // 动画帧
            frameTimer: 0,
            frameInterval: 8, // 帧切换速度（越小越快）
            isMoving: false
        };

        // ============================================================
        //  3. 键盘控制
        // ============================================================
        const keys = {
            left: false,
            right: false
        };

        document.addEventListener('keydown', (e) => {
            if (e.key === 'ArrowLeft' || e.key === 'a') {
                keys.left = true;
                e.preventDefault();
            }
            if (e.key === 'ArrowRight' || e.key === 'd') {
                keys.right = true;
                e.preventDefault();
            }
        });

        document.addEventListener('keyup', (e) => {
            if (e.key === 'ArrowLeft' || e.key === 'a') {
                keys.left = false;
                e.preventDefault();
            }
            if (e.key === 'ArrowRight' || e.key === 'd') {
                keys.right = false;
                e.preventDefault();
            }
        });

        // 防止页面滚动（针对方向键）
        window.addEventListener('keydown', (e) => {
            if (['ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight'].includes(e.key)) {
                e.preventDefault();
            }
        }, { passive: false });

        // ============================================================
        //  4. 绘制函数（核心：画蝙蝠）
        // ============================================================
        function drawBat() {
            const { x, y, width, height, direction, frame } = bat;

            ctx.save();
            ctx.translate(x, y);

            // 根据方向翻转
            if (direction === -1) {
                ctx.scale(-1, 1);
            }

            // ----- 身体（椭圆） -----
            ctx.beginPath();
            ctx.ellipse(0, 0, width * 0.35, height * 0.4, 0, 0, Math.PI * 2);
            ctx.fillStyle = '#2d1b3d';
            ctx.shadowColor = 'rgba(180, 80, 255, 0.4)';
            ctx.shadowBlur = 20;
            ctx.fill();
            ctx.shadowBlur = 0;
            ctx.strokeStyle = '#6a3a7a';
            ctx.lineWidth = 1.5;
            ctx.stroke();

            // ----- 头部（小圆） -----
            ctx.beginPath();
            ctx.arc(width * 0.35, -4, 10, 0, Math.PI * 2);
            ctx.fillStyle = '#3d1b4d';
            ctx.fill();
            ctx.strokeStyle = '#8a4a9a';
            ctx.lineWidth = 1.5;
            ctx.stroke();

            // ----- 眼睛（发光） -----
            ctx.shadowBlur = 12;
            ctx.shadowColor = '#ff66aa';
            ctx.beginPath();
            ctx.arc(width * 0.40, -7, 4, 0, Math.PI * 2);
            ctx.fillStyle = '#ff4488';
            ctx.fill();

            ctx.shadowBlur = 0;
            ctx.beginPath();
            ctx.arc(width * 0.40, -7, 2, 0, Math.PI * 2);
            ctx.fillStyle = '#ffffff';
            ctx.fill();

            ctx.beginPath();
            ctx.arc(width * 0.40 + 6, -7, 4, 0, Math.PI * 2);
            ctx.fillStyle = '#ff4488';
            ctx.shadowBlur = 12;
            ctx.shadowColor = '#ff66aa';
            ctx.fill();
            ctx.shadowBlur = 0;
            ctx.beginPath();
            ctx.arc(width * 0.40 + 6, -7, 2, 0, Math.PI * 2);
            ctx.fillStyle = '#ffffff';
            ctx.fill();

            // ----- 耳朵（尖角） -----
            ctx.shadowBlur = 0;
            ctx.fillStyle = '#2d1b3d';
            ctx.strokeStyle = '#6a3a7a';
            ctx.lineWidth = 1.5;

            // 左耳
            ctx.beginPath();
            ctx.moveTo(-6, -16);
            ctx.lineTo(-14, -28);
            ctx.lineTo(-2, -22);
            ctx.closePath();
            ctx.fill();
            ctx.stroke();

            // 右耳
            ctx.beginPath();
            ctx.moveTo(6, -16);
            ctx.lineTo(14, -28);
            ctx.lineTo(2, -22);
            ctx.closePath();
            ctx.fill();
            ctx.stroke();

            // ----- 翅膀（根据帧动画变化） -----
            ctx.shadowBlur = 15;
            ctx.shadowColor = 'rgba(180, 80, 255, 0.3)';

            // 翅膀展开角度：frame 0→展开，1→收拢
            const wingAngle = frame === 0 ? 0.35 : 0.15;
            const wingLength = frame === 0 ? 28 : 22;

            // 左翅膀（上）
            ctx.beginPath();
            ctx.moveTo(-6, -6);
            ctx.quadraticCurveTo(
                -25, -18 - wingAngle * 20,
                -wingLength - 6, -6 - wingAngle * 8
            );
            ctx.quadraticCurveTo(
                -22, -2,
                -8, 0
            );
            ctx.closePath();
            ctx.fillStyle = '#3d1b4d';
            ctx.fill();
            ctx.strokeStyle = '#7a4a8a';
            ctx.lineWidth = 1.2;
            ctx.stroke();

            // 右翅膀（上）
            ctx.beginPath();
            ctx.moveTo(6, -6);
            ctx.quadraticCurveTo(
                25, -18 - wingAngle * 20,
                wingLength + 6, -6 - wingAngle * 8
            );
            ctx.quadraticCurveTo(
                22, -2,
                8, 0
            );
            ctx.closePath();
            ctx.fillStyle = '#3d1b4d';
            ctx.fill();
            ctx.strokeStyle = '#7a4a8a';
            ctx.lineWidth = 1.2;
            ctx.stroke();

            // 左翅膀（下）
            ctx.beginPath();
            ctx.moveTo(-6, 4);
            ctx.quadraticCurveTo(
                -22, 10 + wingAngle * 16,
                -wingLength - 2, 4 + wingAngle * 6
            );
            ctx.quadraticCurveTo(
                -22, -2,
                -8, 0
            );
            ctx.closePath();
            ctx.fillStyle = '#2d1b3d';
            ctx.fill();
            ctx.strokeStyle = '#6a3a7a';
            ctx.lineWidth = 1.2;
            ctx.stroke();

            // 右翅膀（下）
            ctx.beginPath();
            ctx.moveTo(6, 4);
            ctx.quadraticCurveTo(
                22, 10 + wingAngle * 16,
                wingLength + 2, 4 + wingAngle * 6
            );
            ctx.quadraticCurveTo(
                22, -2,
                8, 0
            );
            ctx.closePath();
            ctx.fillStyle = '#2d1b3d';
            ctx.fill();
            ctx.strokeStyle = '#6a3a7a';
            ctx.lineWidth = 1.2;
            ctx.stroke();

            ctx.shadowBlur = 0;

            ctx.restore();
        }

        // ============================================================
        //  5. 绘制背景（星空 + 地面）
        // ============================================================
        let stars = [];
        for (let i = 0; i < 60; i++) {
            stars.push({
                x: Math.random() * 800,
                y: Math.random() * 350,
                size: Math.random() * 2 + 0.5,
                brightness: Math.random() * 0.5 + 0.3
            });
        }

        function drawBackground() {
            // 地面
            ctx.fillStyle = 'rgba(30, 20, 50, 0.6)';
            ctx.fillRect(0, 350, 800, 50);
            ctx.fillStyle = 'rgba(60, 40, 80, 0.4)';
            ctx.fillRect(0, 352, 800, 4);

            // 地面线
            ctx.strokeStyle = 'rgba(120, 80, 160, 0.3)';
            ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.moveTo(0, 350);
            ctx.lineTo(800, 350);
            ctx.stroke();

            // 星星（闪烁效果）
            stars.forEach(star => {
                const twinkle = Math.sin(Date.now() / 1000 + star.x) * 0.2 + 0.8;
                ctx.globalAlpha = star.brightness * twinkle;
                ctx.fillStyle = '#ffffff';
                ctx.beginPath();
                ctx.arc(star.x, star.y, star.size, 0, Math.PI * 2);
                ctx.fill();
            });
            ctx.globalAlpha = 1;
        }

        // ============================================================
        //  6. 更新逻辑
        // ============================================================
        function update() {
            let moving = false;

            // 左右移动
            if (keys.left && bat.x > 20) {
                bat.x -= bat.speed;
                bat.direction = -1;
                moving = true;
            }
            if (keys.right && bat.x < canvas.width - 20) {
                bat.x += bat.speed;
                bat.direction = 1;
                moving = true;
            }

            // 更新移动状态
            bat.isMoving = moving;

            // 更新动画帧（只有移动时才扇翅膀）
            if (moving) {
                bat.frameTimer++;
                if (bat.frameTimer >= bat.frameInterval) {
                    bat.frameTimer = 0;
                    bat.frame = (bat.frame + 1) % 2; // 0 和 1 交替
                }
            } else {
                // 静止时翅膀收拢（frame = 1）
                bat.frame = 1;
                bat.frameTimer = 0;
            }

            // 更新状态文字
            statusEl.textContent = moving ? '🦇 飞行中...' : '🦇 悬停';
        }

        // ============================================================
        //  7. 游戏循环
        // ============================================================
        function gameLoop() {
            update();

            // 清屏
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            // 画背景
            drawBackground();

            // 画蝙蝠（带轻微浮动）
            const floatY = Math.sin(Date.now() / 600) * 2;
            bat.y = 200 + floatY;
            drawBat();

            // 画边界提示
            ctx.fillStyle = 'rgba(255,255,255,0.1)';
            ctx.font = '12px monospace';
            ctx.fillText('← 按方向键移动 →', 300, 380);

            requestAnimationFrame(gameLoop);
        }

        // ============================================================
        //  8. 重置功能
        // ============================================================
        function resetGame() {
            bat.x = 200;
            bat.y = 200;
            bat.direction = 1;
            bat.frame = 0;
            bat.frameTimer = 0;
            keys.left = false;
            keys.right = false;
            statusEl.textContent = '🦇 重置位置';
            setTimeout(() => {
                statusEl.textContent = '🦇 悬停';
            }, 600);
        }

        // 暴露到全局，给HTML按钮调用
        window.resetGame = resetGame;

        // ============================================================
        //  9. 启动游戏
        // ============================================================
        gameLoop();

        // 提示控制台
        console.log('🦇 小蝙蝠已加载！按 ← → 移动');
    </script>
</body>
</html>
