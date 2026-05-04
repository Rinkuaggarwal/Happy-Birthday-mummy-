<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday Mom!</title>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;400&display=swap" rel="stylesheet">
    <style>
        /* --- CSS STYLES --- */
        :root {
            --primary: #ff8fa3;
            --secondary: #d4a373;
            --bg: #fdf2f2;
            --envelope-color: #ffffff;
            --flap-color: #ffccd5;
        }

        body {
            background-color: var(--bg);
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            overflow: hidden;
            font-family: 'Poppins', sans-serif;
        }

        .envelope-wrapper {
            position: relative;
            cursor: pointer;
            transition: transform 0.3s ease;
            z-index: 2;
        }

        .envelope-wrapper:hover {
            transform: scale(1.05);
        }

        .envelope {
            position: relative;
            width: 320px;
            height: 220px;
            background: var(--envelope-color);
            border-radius: 0 0 10px 10px;
            box-shadow: 0 15px 35px rgba(255, 182, 193, 0.4);
        }

        /* The Top Flap */
        .flap {
            position: absolute;
            top: 0;
            width: 0;
            height: 0;
            border-left: 160px solid transparent;
            border-right: 160px solid transparent;
            border-top: 110px solid var(--flap-color);
            transform-origin: top;
            transition: transform 0.6s ease;
            z-index: 5;
        }

        /* The Front Pocket */
        .pocket {
            position: absolute;
            bottom: 0;
            width: 320px;
            height: 130px;
            background: var(--envelope-color);
            border-radius: 0 0 10px 10px;
            z-index: 4;
            box-shadow: 0 -5px 10px rgba(0,0,0,0.03);
        }

        .click-me {
            position: absolute;
            top: 70px;
            width: 100%;
            text-align: center;
            color: var(--secondary);
            font-weight: 600;
            font-size: 0.9rem;
            z-index: 4;
            letter-spacing: 1px;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { opacity: 0.5; }
            50% { opacity: 1; }
            100% { opacity: 0.5; }
        }

        /* The Birthday Card */
        .birthday-card {
            position: absolute;
            bottom: 20px;
            left: 20px;
            width: 280px;
            height: 380px;
            background: white;
            border-radius: 15px;
            padding: 30px 20px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
            z-index: 3;
            transition: transform 0.8s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            text-align: center;
            box-sizing: border-box;
            border: 5px solid #fff5f5;
        }

        /* Open State Transitions */
        .envelope-wrapper.opened .flap {
            transform: rotateX(180deg);
            z-index: 1;
        }

        .envelope-wrapper.opened .birthday-card {
            transform: translateY(-300px);
            z-index: 6;
        }

        .envelope-wrapper.opened .click-me {
            display: none;
        }

        /* Card Text Content */
        .title {
            font-family: 'Dancing Script', cursive;
            color: var(--secondary);
            font-size: 1.8rem;
            margin: 0;
        }

        .target {
            font-family: 'Dancing Script', cursive;
            color: var(--primary);
            font-size: 3.5rem;
            margin: 10px 0;
        }

        .divider {
            width: 50px;
            height: 2px;
            background: #ffccd5;
            margin: 15px auto;
        }

        .message {
            font-size: 0.95rem;
            line-height: 1.6;
            color: #777;
            font-style: italic;
        }

        .emoji-footer {
            margin-top: 25px;
            font-size: 1.5rem;
        }

        /* Confetti/Flakes */
        .confetti {
            position: absolute;
            width: 12px;
            height: 12px;
            border-radius: 2px;
            z-index: 10;
            pointer-events: none;
        }

        @keyframes confetti-fall {
            0% { transform: translateY(-100vh) rotate(0deg); opacity: 1; }
            100% { transform: translateY(100vh) rotate(720deg); opacity: 0; }
        }
    </style>
</head>
<body>

    <div class="envelope-wrapper" id="envelopeWrapper" onclick="openCard()">
        <div class="envelope">
            <div class="flap"></div>
            <div class="pocket"></div>
            <div class="click-me">TAP TO OPEN 🌸</div>
            
            <div class="birthday-card">
                <p class="title">Happy Birthday</p>
                <h1 class="target">Mom</h1>
                <div class="divider"></div>
                <p class="message">
                    To the most incredible woman I know. <br>
                    You make every day brighter. <br>
                    Wishing you a year full of <br>
                    love and happiness!
                </p>
                <div class="emoji-footer">🎂 💖 ✨</div>
            </div>
        </div>
    </div>

    <script>
        /* --- JAVASCRIPT LOGIC --- */
        function openCard() {
            const wrapper = document.getElementById('envelopeWrapper');
            
            // Only trigger if not already opened
            if (!wrapper.classList.contains('opened')) {
                wrapper.classList.add('opened');
                
                playBirthdayTune();
                startConfetti();
            }
        }

        function playBirthdayTune() {
            const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
            
            // Happy Birthday Frequencies (Simplified)
            // C4, C4, D4, C4, F4, E4
            const notes = [261.63, 261.63, 293.66, 261.63, 349.23, 329.63];
            const durations = [0.3, 0.3, 0.6, 0.6, 0.6, 1.0];
            
            notes.forEach((freq, index) => {
                const startTime = audioCtx.currentTime + (index * 0.5);
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                
                osc.type = 'triangle';
                osc.frequency.setValueAtTime(freq, startTime);
                
                gain.gain.setValueAtTime(0, startTime);
                gain.gain.linearRampToValueAtTime(0.2, startTime + 0.05);
                gain.gain.exponentialRampToValueAtTime(0.01, startTime + durations[index]);
                
                osc.connect(gain);
                gain.connect(audioCtx.destination);
                
                osc.start(startTime);
                osc.stop(startTime + durations[index]);
            });
        }

        function startConfetti() {
            const colors = ['#ff8fa3', '#ffccd5', '#d4a373', '#ffd166', '#a2d2ff'];
            for (let i = 0; i < 60; i++) {
                const confetti = document.createElement('div');
                confetti.className = 'confetti';
                confetti.style.left = Math.random() * 100 + 'vw';
                confetti.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                confetti.style.width = (Math.random() * 8 + 6) + 'px';
                confetti.style.height = confetti.style.width;
                
                // Randomize animation
                const duration = Math.random() * 3 + 2;
                confetti.style.animation = `confetti-fall ${duration}s linear forwards`;
                confetti.style.delay = Math.random() * 2 + 's';
                
                document.body.appendChild(confetti);
                
                // Clean up memory
                setTimeout(() => confetti.remove(), duration * 1000);
            }
        }
    </script>
</body>
</html>
