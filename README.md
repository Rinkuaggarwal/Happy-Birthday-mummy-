<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday Mom!</title>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;400&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #ff8fa3;
            --secondary: #d4a373;
            --bg: #fdf2f2;
            --envelope: #ffffff;
            --flap: #ffccd5;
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

        /* The Box/Envelope Wrapper */
        .envelope-wrapper {
            position: relative;
            cursor: pointer;
            z-index: 2;
            transition: transform 0.3s ease;
        }

        .envelope-wrapper:hover {
            transform: scale(1.02);
        }

        .envelope {
            position: relative;
            width: 320px;
            height: 220px;
            background: var(--envelope);
            border-radius: 0 0 15px 15px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
        }

        /* Top Flap of the envelope */
        .flap {
            position: absolute;
            top: 0;
            width: 0;
            height: 0;
            border-left: 160px solid transparent;
            border-right: 160px solid transparent;
            border-top: 115px solid var(--flap);
            transform-origin: top;
            transition: transform 0.7s ease;
            z-index: 5;
        }

        /* Front Pocket */
        .pocket {
            position: absolute;
            bottom: 0;
            width: 320px;
            height: 135px;
            background: var(--envelope);
            border-radius: 0 0 15px 15px;
            z-index: 4;
            border-top: 1px solid #f0f0f0;
        }

        .instruction {
            position: absolute;
            top: 75px;
            width: 100%;
            text-align: center;
            color: var(--secondary);
            font-size: 0.85rem;
            font-weight: 600;
            z-index: 4;
            letter-spacing: 2px;
            animation: bounce 2s infinite;
        }

        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-5px); }
        }

        /* The Secret Card */
        .card {
            position: absolute;
            bottom: 10px;
            left: 20px;
            width: 280px;
            height: 380px;
            background: #fff;
            border-radius: 15px;
            padding: 30px 20px;
            box-shadow: 0 5px 25px rgba(0,0,0,0.05);
            z-index: 3;
            transition: transform 1s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            text-align: center;
            box-sizing: border-box;
            border: 6px solid #fff9f9;
            visibility: hidden;
        }

        /* Trigger styles when opened */
        .envelope-wrapper.opened .flap {
            transform: rotateX(180deg);
            z-index: 1;
        }

        .envelope-wrapper.opened .card {
            visibility: visible;
            transform: translateY(-320px);
            z-index: 6;
        }

        .envelope-wrapper.opened .instruction {
            display: none;
        }

        /* Card Content Styles */
        .card h2 {
            font-family: 'Dancing Script', cursive;
            color: var(--secondary);
            font-size: 1.8rem;
            margin: 0;
        }

        .card h1 {
            font-family: 'Dancing Script', cursive;
            color: var(--primary);
            font-size: 3.8rem;
            margin: 5px 0;
        }

        .line {
            width: 40px;
            height: 2px;
            background: var(--flap);
            margin: 15px auto;
        }

        .text {
            font-size: 0.9rem;
            line-height: 1.7;
            color: #666;
            font-style: italic;
        }

        /* Confetti */
        .confetti {
            position: absolute;
            z-index: 10;
            pointer-events: none;
            border-radius: 50%;
        }

        @keyframes fall {
            0% { transform: translateY(-50px) rotate(0deg); opacity: 1; }
            100% { transform: translateY(100vh) rotate(360deg); opacity: 0; }
        }
    </style>
</head>
<body>

    <div class="envelope-wrapper" id="envelopeWrapper" onclick="startSurprise()">
        <div class="envelope">
            <div class="flap"></div>
            <div class="pocket"></div>
            <div class="instruction">TAP TO UNWRAP ❤️</div>
            
            <div class="card">
                <h2>Happy Birthday</h2>
                <h1>Mom</h1>
                <div class="line"></div>
                <p class="text">
                    You are the heart of our home <br>
                    and the light in my life. <br>
                    Wishing you the most <br>
                    magical day ever!
                </p>
                <div style="margin-top: 20px; font-size: 1.5rem;">🌸 🎂 🌸</div>
            </div>
        </div>
    </div>

    <script>
        let audioStarted = false;

        function startSurprise() {
            const wrapper = document.getElementById('envelopeWrapper');
            
            if (!wrapper.classList.contains('opened')) {
                wrapper.classList.add('opened');
                
                // Initialize and Play Audio
                playMelody();
                
                // Create Party Flakes
                for(let i=0; i<70; i++) {
                    createFlake();
                }
            }
        }

        function playMelody() {
            const AudioContext = window.AudioContext || window.webkitAudioContext;
            const ctx = new AudioContext();
            
            // Birthday Tune Frequencies
            const notes = [
                261.63, 261.63, 293.66, 261.63, 349.23, 329.63, // Happy birthday to you
                261.63, 261.63, 293.66, 261.63, 392.00, 349.23  // Happy birthday to you
            ];
            
            const timing = [0, 0.4, 0.8, 1.2, 1.6, 2.0, 2.8, 3.2, 3.6, 4.0, 4.4, 4.8];

            notes.forEach((freq, i) => {
                const osc = ctx.createOscillator();
                const gain = ctx.createGain();
                
                osc.type = 'sine';
                osc.frequency.setValueAtTime(freq, ctx.currentTime + timing[i]);
                
                gain.gain.setValueAtTime(0, ctx.currentTime + timing[i]);
                gain.gain.linearRampToValueAtTime(0.1, ctx.currentTime + timing[i] + 0.05);
                gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + timing[i] + 0.4);
                
                osc.connect(gain);
                gain.connect(ctx.destination);
                
                osc.start(ctx.currentTime + timing[i]);
                osc.stop(ctx.currentTime + timing[i] + 0.5);
            });
        }

        function createFlake() {
            const flake = document.createElement('div');
            flake.className = 'confetti';
            
            const colors = ['#ff8fa3', '#ffccd5', '#d4a373', '#ffd166', '#ffffff'];
            const size = Math.random() * 10 + 5 + 'px';
            
            flake.style.width = size;
            flake.style.height = size;
            flake.style.background = colors[Math.floor(Math.random() * colors.length)];
            flake.style.left = Math.random() * 100 + 'vw';
            flake.style.top = '-20px';
            
            const duration = Math.random() * 3 + 2 + 's';
            flake.style.animation = `fall ${duration} linear forwards`;
            flake.style.delay = Math.random() * 2 + 's';

            document.body.appendChild(flake);
            
            setTimeout(() => flake.remove(), 5000);
        }
    </script>
</body>
</html>
