<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Carta para Minha Princesa</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: #ffe6f2;
            font-family: Arial, sans-serif;
            margin: 0;
        }
        .envelope {
            position: relative;
            width: 90vw;
            max-width: 340px;
            height: 56vw;
            max-height: 210px;
            background: #ffb3c6;
            border-radius: 12px;
            box-shadow: 0 4px 16px rgba(0,0,0,0.15);
            overflow: visible;
        }
        .envelope-flap {
            position: absolute;
            top: calc(-0.5 * min(56vw, 210px));
            left: 0;
            width: 100%;
            height: calc(0.5 * min(56vw, 210px));
            background: transparent;
            z-index: 3;
        }
        .envelope.open .envelope-flap {
            z-index: 1;
        }
        .envelope-flap-shape {
            width: 0;
            height: 0;
            border-left: 50% solid transparent;
            border-right: 50% solid transparent;
            border-bottom: calc(0.5 * min(56vw, 210px)) solid #ff7fa3;
            position: absolute;
            top: 0;
            left: 0;
            transition: transform 0.6s;
            transform-origin: bottom;
        }
        /* Ajuste para responsividade do flap */
        @media (max-width: 340px) {
            .envelope-flap-shape {
                border-left: 45vw solid transparent;
                border-right: 45vw solid transparent;
                border-bottom: 28vw solid #ff7fa3;
            }
        }
        .envelope.open .envelope-flap-shape {
            transform: rotateX(180deg);
        }
        .heart {
            position: absolute;
            top: 30%;
            left: 50%;
            transform: translate(-50%, 0);
            width: 18vw;
            max-width: 60px;
            height: 18vw;
            max-height: 60px;
            background: #ff1a66;
            z-index: 4;
            cursor: pointer;
            transition: opacity 0.3s;
        }
        .heart:before,
        .heart:after {
            content: '';
            position: absolute;
            width: 18vw;
            max-width: 60px;
            height: 18vw;
            max-height: 60px;
            background: #ff1a66;
            border-radius: 50%;
        }
        .heart:before {
            top: -9vw;
            max-top: -30px;
            left: 0;
        }
        .heart:after {
            left: 9vw;
            max-left: 30px;
            top: 0;
        }
        .heart:active {
            transform: scale(1.1) translate(-50%, 0);
        }
        .envelope.open .heart {
            opacity: 0;
            pointer-events: none;
        }
        .letter {
            position: absolute;
            top: 10%;
            left: 6%;
            right: 6%;
            bottom: 10%;
            background: #fff;
            border-radius: 8px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.08);
            opacity: 0;
            transform: translateY(40px);
            transition: opacity 0.5s, transform 0.5s;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.1rem;
            color: #ff1a66;
            text-align: center;
            font-weight: bold;
            z-index: 2;
            pointer-events: none;
            padding: 10px;
        }
        .envelope.open .letter {
            opacity: 1;
            transform: translateY(0);
            pointer-events: auto;
        }
        /* Confetes */
        .confetti {
            position: absolute;
            left: 50%;
            top: 45%;
            width: 0;
            height: 0;
            pointer-events: none;
            z-index: 10;
        }
        .confetti-piece {
            position: absolute;
            width: 3vw;
            max-width: 10px;
            height: 5vw;
            max-height: 16px;
            border-radius: 3px;
            opacity: 0.8;
            animation: confetti-fall 1.2s forwards;
        }
        @keyframes confetti-fall {
            0% {
                opacity: 1;
                transform: translateY(0) scale(1) rotate(0deg);
            }
            80% {
                opacity: 1;
            }
            100% {
                opacity: 0;
                transform: translateY(30vw) scale(0.7) rotate(360deg);
            }
        }
    </style>
</head>
<body>
    <div class="envelope" id="envelope">
        <div class="envelope-flap">
            <div class="envelope-flap-shape"></div>
        </div>
        <div class="heart" id="heart"></div>
        <div class="letter">
            Eu te amo minha PRINCESA &lt;3
        </div>
        <div class="confetti" id="confetti"></div>
    </div>
    <script>
        const envelope = document.getElementById('envelope');
        const heart = document.getElementById('heart');
        const confetti = document.getElementById('confetti');

        function randomColor() {
            const colors = ['#ff1a66', '#ffb3c6', '#ff7fa3', '#fff', '#ffd6e0', '#ffecf2', '#ff8fab'];
            return colors[Math.floor(Math.random() * colors.length)];
        }

        function createConfetti() {
            for (let i = 0; i < 32; i++) {
                const piece = document.createElement('div');
                piece.className = 'confetti-piece';
                piece.style.background = randomColor();
                piece.style.left = (Math.random() * 40 - 20) + 'vw';
                piece.style.transform = `rotate(${Math.random()*360}deg)`;
                piece.style.animationDelay = (Math.random() * 0.3) + 's';
                confetti.appendChild(piece);
                setTimeout(() => piece.remove(), 1400);
            }
        }

        heart.addEventListener('click', function(event) {
            envelope.classList.add('open');
            createConfetti();
            event.stopPropagation();
        });
    </script>
</body>
</html>