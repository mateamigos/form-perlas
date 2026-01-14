<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>MATEAMIGOS: El Palacio de las Perlas</title>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka+One&family=Pacifico&display=swap" rel="stylesheet">
    <style>
        :root {
            --primario: #f48fb1;
            --secundario: #ce93d8;
            --dorado: #ffd700;
            --texto: #4a148c;
            --fondo-panel: rgba(255, 245, 248, 0.95); 
        }

        * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }

        body { 
            font-family: 'Fredoka One', cursive; 
            text-align: center; 
            background: #fce4ec url('https://drive.google.com/thumbnail?id=1qAZvnbD-vCpMtO0eWN7Qe7IR-5fydboa&sz=w1200') no-repeat center center fixed; 
            background-size: cover;
            margin: 0; padding: 0;
            height: 100dvh; width: 100vw;
            display: flex; align-items: center; justify-content: center;
            overflow: hidden; 
        }

        .container { 
            width: 98%; max-width: 1000px;
            height: 96dvh; 
            background: var(--fondo-panel); 
            backdrop-filter: blur(8px);
            padding: 10px; border-radius: 30px; 
            border: 6px double var(--primario);
            display: flex; flex-direction: column;
            position: relative;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        /* Pantallas Superpuestas */
        #intro-screen, #final-screen {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            background: radial-gradient(circle, #fff5f8, #f8bbd0);
            border-radius: 24px;
            display: flex; flex-direction: column; align-items: center; 
            justify-content: center; z-index: 100; padding: 20px;
            overflow-y: auto;
        }

        h1 { font-family: 'Pacifico', cursive; color: #d81b60; font-size: clamp(2rem, 8vh, 3.5rem); margin: 5px 0; }

        .rules-box {
            background: white; padding: 15px; border-radius: 20px;
            border: 3px solid var(--secundario); width: 90%; max-width: 500px;
            margin-bottom: 15px; font-size: clamp(0.9rem, 2vh, 1.1rem);
        }

        .rules-grid { display: flex; justify-content: center; gap: 15px; margin: 10px 0; }
        .rules-item img { height: clamp(40px, 8vh, 60px); }

        .btn-start {
            padding: clamp(10px, 2vh, 20px) clamp(20px, 5vw, 50px); 
            font-size: clamp(1.2rem, 4vh, 2rem);
            font-family: 'Pacifico', cursive;
            color: white; background: linear-gradient(to bottom, #f06292, #d81b60);
            border: none; border-radius: 50px;
            cursor: pointer; box-shadow: 0 5px #ad1457;
            transition: 0.2s;
        }

        /* Elementos de Juego */
        .stats-bar { display: flex; justify-content: space-around; font-size: clamp(1rem, 3vh, 1.4rem); color: #ad1457; padding: 5px; }

        .legend { display: flex; justify-content: center; gap: 10px; margin: 5px 0; flex-wrap: wrap; }
        .legend-item { 
            display: flex; align-items: center; gap: 5px; background: white; 
            padding: 5px 12px; border-radius: 20px; border: 1.5px solid var(--primario);
            font-size: clamp(0.8rem, 2vh, 1rem);
        }

        .game-board { 
            flex: 1; display: flex; flex-wrap: wrap; 
            justify-content: center; align-items: center; align-content: center;
            background: rgba(255, 255, 255, 0.5); 
            border-radius: 20px; border: 2px dashed var(--secundario);
            padding: 10px; margin: 5px; overflow-y: auto;
        }

        .icon-img { 
            height: clamp(35px, 8vh, 75px); margin: 3px; 
            filter: drop-shadow(2px 2px 2px rgba(0,0,0,0.1));
        }

        .options { 
            display: grid; grid-template-columns: repeat(2, 1fr); 
            gap: 10px; padding: 10px; width: 100%;
        }

        @media (min-width: 600px) { .options { grid-template-columns: repeat(4, 1fr); } }

        button.opt-btn { 
            padding: clamp(10px, 3vh, 20px); font-size: clamp(1.5rem, 4vh, 2.2rem);
            font-family: 'Fredoka One', cursive; background: white; color: #d81b60; 
            border: 3px solid var(--primario); border-radius: 15px;
            cursor: pointer; box-shadow: 0 4px 0 var(--primario);
        }

        .timer-container { width: 100%; height: 12px; background: #fce4ec; border-radius: 10px; border: 1.5px solid white; margin-bottom: 5px; }
        #timer-bar { width: 100%; height: 100%; background: linear-gradient(to right, #f48fb1, #ad1457); transition: width 1s linear; }

        #feedback { height: 25px; font-size: 1.2rem; margin-top: 5px; }
    </style>
</head>
<body>

<div class="container">
    <div id="intro-screen">
        <h1>MateAmigos</h1>
        <div class="rules-box">
            <h2 style="color: #ad1457; margin: 0; font-family: 'Pacifico', cursive;">El Desafío Real</h2>
            <p>¡Calcula las perlas antes de que se agote el tiempo!</p>
            <div class="rules-grid">
                <div class="rules-item"><img src="https://drive.google.com/thumbnail?id=11MRlFqWwDCF6fYIt_K1i_5mv3tWO6pDL&sz=w200"><b>100</b></div>
                <div class="rules-item"><img src="https://drive.google.com/thumbnail?id=1UD-iKLTX_H6Sk24dXIvXus3HC0fmnXF3&sz=w200"><b>10</b></div>
                <div class="rules-item"><img src="https://drive.google.com/thumbnail?id=1NaRnlwVqbMYk-twFcYgh_28sQjW7XQrS&sz=w200"><b>1</b></div>
            </div>
            <div style="color: #43a047;">✨ Acierto: +10 | Fallo: -5</div>
        </div>
        <button class="btn-start" onclick="startGame()">Comenzar</button>
    </div>

    <div id="final-screen" style="display:none">
        <h1 style="color: var(--dorado);">¡Victoria!</h1>
        <p style="font-size: 1.5rem;">Tu tesoro real:</p>
        <p id="final-points" style="font-size: 4rem; color: #d81b60; margin: 10px 0; font-family: 'Pacifico', cursive;">0</p>
        <button class="btn-start" onclick="location.reload()">Jugar de Nuevo</button>
    </div>

    <div class="timer-container"><div id="timer-bar"></div></div>
    
    <div class="stats-bar">
        <span>👑 Nivel: <span id="current-round">1</span>/30</span>
        <span>💎 Puntos: <span id="points">0</span></span>
    </div>

    <div class="legend">
        <div class="legend-item"><img src="https://drive.google.com/thumbnail?id=11MRlFqWwDCF6fYIt_K1i_5mv3tWO6pDL&sz=w200" width="25"> 100</div>
        <div class="legend-item"><img src="https://drive.google.com/thumbnail?id=1UD-iKLTX_H6Sk24dXIvXus3HC0fmnXF3&sz=w200" width="25"> 10</div>
        <div class="legend-item"><img src="https://drive.google.com/thumbnail?id=1NaRnlwVqbMYk-twFcYgh_28sQjW7XQrS&sz=w200" width="15"> 1</div>
    </div>
     
    <div class="game-board" id="board"></div>
    <div class="options" id="options-container"></div>
    <div id="feedback"></div>
</div>

<script>
    const items = [
        { val: 100, img: 'https://drive.google.com/thumbnail?id=11MRlFqWwDCF6fYIt_K1i_5mv3tWO6pDL&sz=w400' },
        { val: 10, img: 'https://drive.google.com/thumbnail?id=1UD-iKLTX_H6Sk24dXIvXus3HC0fmnXF3&sz=w400' },
        { val: 1, img: 'https://drive.google.com/thumbnail?id=1NaRnlwVqbMYk-twFcYgh_28sQjW7XQrS&sz=w400' }
    ];

    let currentResult = 0, score = 0, round = 1, timeLeft = 20, timerInterval;

    function startGame() {
        document.getElementById('intro-screen').style.display = 'none';
        initGame();
    }

    function startTimer() {
        clearInterval(timerInterval);
        timeLeft = 20;
        document.getElementById('timer-bar').style.width = "100%";
        timerInterval = setInterval(() => {
            timeLeft--;
            document.getElementById('timer-bar').style.width = (timeLeft / 20 * 100) + "%";
            if (timeLeft <= 0) { clearInterval(timerInterval); checkAnswer(null); }
        }, 1000);
    }

    function initGame() {
        if (round > 30) {
            document.getElementById('final-screen').style.display = 'flex';
            document.getElementById('final-points').innerText = score;
            return;
        }

        document.getElementById('current-round').innerText = round;
        const board = document.getElementById('board');
        const optionsContainer = document.getElementById('options-container');
        board.innerHTML = ''; optionsContainer.innerHTML = '';
        document.getElementById('feedback').innerText = '';
        currentResult = 0;

        let images = [];
        items.forEach(item => {
            let maxCount = (item.val === 100) ? 6 : 10;
            const count = Math.floor(Math.random() * maxCount);
            currentResult += count * item.val;
            for(let i = 0; i < count; i++) {
                const img = document.createElement('img');
                img.src = item.img;
                img.className = 'icon-img';
                img.style.transform = `rotate(${Math.random() * 30 - 15}deg)`;
                images.push(img);
            }
        });

        if (currentResult === 0 || currentResult > 500) return initGame();
        images.sort(() => Math.random() - 0.5).forEach(img => board.appendChild(img));

        let opts = [currentResult];
        while(opts.length < 4) {
            let offset = [1, 10, -1, -10, 100, -100][Math.floor(Math.random() * 6)];
            let n = Math.abs(currentResult + offset);
            if (n !== 0 && !opts.includes(n)) opts.push(n);
        }
        
        opts.sort((a, b) => a - b).forEach(opt => {
            const btn = document.createElement('button');
            btn.className = 'opt-btn';
            btn.innerText = opt;
            btn.onclick = () => checkAnswer(opt);
            optionsContainer.appendChild(btn);
        });

        startTimer();
    }

    function checkAnswer(sel) {
        clearInterval(timerInterval);
        const f = document.getElementById('feedback');
        if(sel === currentResult) {
            f.innerText = "¡MÁGICO! ✨"; f.style.color = "#43a047"; score += 10;
        } else {
            f.innerText = sel === null ? "¡TIEMPO! ⌛" : "¡PRUEBA OTRA VEZ! ⭐"; f.style.color = "#e53935";
            score = Math.max(0, score - 5);
        }
        document.getElementById('points').innerText = score;
        round++;
        setTimeout(initGame, 1000);
    }
</script>

</body>
</html>
