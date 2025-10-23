# Micahs-Birthday-card-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy 17th Birthday Micah!</title>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700&family=Playfair+Display:wght@700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-gold: #FFD700;
            --secondary-gold: #DAA520;
            --dark-background: #1a1a1a;
            --card-background: #2c2c2c;
            --text-color-light: #f0f0f0;
            --text-color-dark: #b0b0b0;
            --button-bg: var(--primary-gold);
            --button-text: var(--dark-background);
        }

        body {
            font-family: 'Montserrat', sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            background: var(--dark-background);
            overflow-x: hidden;
            position: relative;
            color: var(--text-color-light);
            -webkit-font-smoothing: antialiased;
            -moz-osx-font-smoothing: grayscale;
            padding: 20px;
        }

        .card-container {
            background-color: var(--card-background);
            border-radius: 15px;
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.4);
            padding: 40px;
            text-align: center;
            width: 400px;
            max-width: 90%;
            transform: rotate(-2deg);
            transition: transform 0.5s ease-in-out, box-shadow 0.3s ease;
            position: relative;
            border: 2px solid var(--primary-gold);
        }

        .card-container:hover {
            transform: rotate(0deg) scale(1.02);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.6);
        }

        h1 {
            font-family: 'Playfair Display', serif;
            color: var(--primary-gold);
            font-size: 3.2em;
            margin-bottom: 20px;
            text-shadow: 3px 3px rgba(0, 0, 0, 0.5);
            line-height: 1.1;
        }

        p {
            color: var(--text-color-light);
            font-size: 1.1em;
            line-height: 1.8;
            margin-bottom: 15px;
        }

        .initial-view {
            transition: opacity 0.5s ease-out, transform 0.5s ease-out;
            opacity: 1;
            transform: translateY(0);
        }

        .initial-view.hide {
            opacity: 0;
            transform: translateY(-20px);
            position: absolute;
            pointer-events: none;
        }

        .opened-view {
            opacity: 0;
            transform: translateY(20px);
            transition: opacity 0.7s ease-out, transform 0.7s ease-out;
            display: none;
        }

        .opened-view.show {
            opacity: 1;
            transform: translateY(0);
            display: block;
        }

        button {
            background-color: var(--button-bg);
            color: var(--button-text);
            border: none;
            padding: 14px 30px;
            border-radius: 30px;
            font-size: 1.2em;
            font-weight: bold;
            cursor: pointer;
            margin-top: 30px;
            box-shadow: 0 6px 12px rgba(0, 0, 0, 0.3);
            transition: background-color 0.3s ease, transform 0.2s ease, box-shadow 0.3s ease;
        }

        #closeButton {
            background-color: #555;
            color: var(--text-color-light);
            border: 1px solid var(--secondary-gold);
            margin-top: 30px;
        }

        #closeButton:hover {
            background-color: #777;
            transform: translateY(-3px);
            box-shadow: 0 8px 16px rgba(0, 0, 0, 0.4);
        }

        button:hover {
            background-color: var(--secondary-gold);
            transform: translateY(-3px);
            box-shadow: 0 8px 16px rgba(0, 0, 0, 0.4);
        }

        .cake-container {
            position: relative;
            width: 100%;
            height: auto;
            margin: 30px auto 20px auto;
            cursor: pointer;
        }

        .cake-image {
            width: 80%;
            max-width: 250px;
            height: auto;
            display: block;
            margin: 0 auto;
            transition: transform 0.2s ease;
        }

        .cake-image:hover {
            transform: scale(1.03);
        }

        .smoke-effect {
            position: absolute;
            width: 50px;
            height: 50px;
            background: radial-gradient(circle, rgba(255,255,255,0.7) 0%, rgba(255,255,255,0) 70%);
            border-radius: 50%;
            opacity: 0;
            transform: translate(-50%, -50%) scale(0);
            animation: blowOutSmoke 0.5s forwards;
            pointer-events: none;
        }

        @keyframes blowOutSmoke {
            0% { opacity: 0.8; transform: translate(-50%, -50%) scale(0.5); }
            100% { opacity: 0; transform: translate(-50%, -100%) scale(1.5); }
        }

        .personal-photo-container {
            margin: 30px auto;
            width: 80%;
            max-width: 300px;
            height: auto;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .personal-photo {
            width: 100%;
            height: auto;
            display: block;
        }

        .photo-placeholder {
            color: var(--primary-gold);
            font-size: 1.2em;
            text-align: center;
            padding: 20px;
        }

        .personal-message {
            background-color: rgba(255, 215, 0, 0.1);
            border-left: 4px solid var(--primary-gold);
            padding: 20px;
            margin: 25px 0;
            border-radius: 8px;
            font-style: italic;
        }

        .personal-message p {
            margin: 8px 0;
            color: var(--text-color-light);
        }

        .signature {
            font-weight: bold;
            color: var(--primary-gold);
            margin-top: 15px;
        }

        .confetti {
            position: absolute;
            width: 8px;
            height: 8px;
            background-color: var(--primary-gold);
            border-radius: 50%;
            animation: fall linear forwards;
            opacity: 0;
            box-shadow: 0 0 5px rgba(255, 215, 0, 0.5);
            z-index: 1000;
        }

        .confetti.alt-color {
            background-color: #e0e0e0;
            box-shadow: 0 0 5px rgba(224, 224, 224, 0.5);
        }

        @keyframes fall {
            0% { transform: translateY(-10px) rotateZ(0deg); opacity: 0; }
            10% { opacity: 1; }
            100% { transform: translateY(100vh) rotateZ(720deg); opacity: 0; }
        }

        @media (max-width: 600px) {
            .card-container {
                padding: 25px;
                width: 95%;
            }
            h1 {
                font-size: 2.5em;
            }
            p {
                font-size: 1em;
            }
            button {
                padding: 12px 25px;
                font-size: 1.1em;
            }
            .personal-photo-container {
                width: 150px;
                height: 150px;
                margin: 20px auto;
            }
        }
    </style>
</head>
<body>

    <div class="card-container">
        <h1>Happy 17th Birthday, Micah!</h1>
        
        <div id="initialView" class="initial-view">
            <p>Wishing you a day filled with joy, laughter, and everything wonderful as you celebrate turning seventeen!</p>
            <p>Tap the button below for a special surprise...</p>
            <button id="revealButton">Open Card</button>
        </div>

        <div id="openedView" class="opened-view">
            <p>Micah, you're an amazing person, and I hope this new year brings you all your heart desires. Let's light up the celebration!</p>

            <div class="personal-photo-container">
                <img src="https://image2url.com/images/1761216813652-2de25f53-7ac3-4821-8cfa-3a203656bf86.jpg" alt="Micah" class="personal-photo">
            </div>

            <div class="personal-message">
                <p>Happy Birthday!</p>
                <p>Have a wonderful day and year ahead......</p>
                <p>God bless you.</p>
                <p class="signature">From Dinesh and Family</p>
            </div>

            <div class="cake-container" id="cakeContainer">
                <svg class="cake-image" id="birthdayCake" viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">
                    <!-- Candle flames -->
                    <ellipse cx="70" cy="45" rx="4" ry="6" fill="#FFA500" class="flame"/>
                    <ellipse cx="100" cy="40" rx="4" ry="6" fill="#FFA500" class="flame"/>
                    <ellipse cx="130" cy="45" rx="4" ry="6" fill="#FFA500" class="flame"/>
                    <!-- Candles -->
                    <rect x="67" y="50" width="6" height="20" fill="#FFD700" stroke="#DAA520" stroke-width="1"/>
                    <rect x="97" y="45" width="6" height="25" fill="#FFD700" stroke="#DAA520" stroke-width="1"/>
                    <rect x="127" y="50" width="6" height="20" fill="#FFD700" stroke="#DAA520" stroke-width="1"/>
                    <!-- Top cake layer - Black with gold accents -->
                    <ellipse cx="100" cy="70" rx="60" ry="10" fill="#2a2a2a"/>
                    <rect x="40" y="70" width="120" height="30" fill="#1a1a1a"/>
                    <ellipse cx="100" cy="100" rx="60" ry="10" fill="#0a0a0a"/>
                    <!-- Gold stripe on top layer -->
                    <rect x="40" y="82" width="120" height="3" fill="#FFD700"/>
                    <!-- Bottom cake layer - Black with gold accents -->
                    <ellipse cx="100" cy="100" rx="70" ry="12" fill="#2a2a2a"/>
                    <rect x="30" y="100" width="140" height="40" fill="#1a1a1a"/>
                    <ellipse cx="100" cy="140" rx="70" ry="12" fill="#0a0a0a"/>
                    <!-- Gold stripe on bottom layer -->
                    <rect x="30" y="117" width="140" height="3" fill="#FFD700"/>
                    <!-- Gold decorations -->
                    <circle cx="60" cy="85" r="4" fill="#FFD700"/>
                    <circle cx="80" cy="85" r="4" fill="#FFD700"/>
                    <circle cx="100" cy="85" r="4" fill="#FFD700"/>
                    <circle cx="120" cy="85" r="4" fill="#FFD700"/>
                    <circle cx="140" cy="85" r="4" fill="#FFD700"/>
                    <circle cx="50" cy="120" r="4" fill="#FFD700"/>
                    <circle cx="75" cy="120" r="4" fill="#FFD700"/>
                    <circle cx="100" cy="120" r="4" fill="#FFD700"/>
                    <circle cx="125" cy="120" r="4" fill="#FFD700"/>
                    <circle cx="150" cy="120" r="4" fill="#FFD700"/>
                    <!-- Gold edge highlights -->
                    <ellipse cx="100" cy="70" rx="60" ry="10" fill="none" stroke="#DAA520" stroke-width="1" opacity="0.5"/>
                    <ellipse cx="100" cy="100" rx="70" ry="12" fill="none" stroke="#DAA520" stroke-width="1" opacity="0.5"/>
                </svg>

                <svg class="cake-image" id="extinguishedCake" viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg" style="display: none;">
                    <!-- Candles (no flames) -->
                    <rect x="67" y="50" width="6" height="20" fill="#FFD700" stroke="#DAA520" stroke-width="1"/>
                    <rect x="97" y="45" width="6" height="25" fill="#FFD700" stroke="#DAA520" stroke-width="1"/>
                    <rect x="127" y="50" width="6" height="20" fill="#FFD700" stroke="#DAA520" stroke-width="1"/>
                    <!-- Top cake layer - Black with gold accents -->
                    <ellipse cx="100" cy="70" rx="60" ry="10" fill="#2a2a2a"/>
                    <rect x="40" y="70" width="120" height="30" fill="#1a1a1a"/>
                    <ellipse cx="100" cy="100" rx="60" ry="10" fill="#0a0a0a"/>
                    <!-- Gold stripe on top layer -->
                    <rect x="40" y="82" width="120" height="3" fill="#FFD700"/>
                    <!-- Bottom cake layer - Black with gold accents -->
                    <ellipse cx="100" cy="100" rx="70" ry="12" fill="#2a2a2a"/>
                    <rect x="30" y="100" width="140" height="40" fill="#1a1a1a"/>
                    <ellipse cx="100" cy="140" rx="70" ry="12" fill="#0a0a0a"/>
                    <!-- Gold stripe on bottom layer -->
                    <rect x="30" y="117" width="140" height="3" fill="#FFD700"/>
                    <!-- Gold decorations -->
                    <circle cx="60" cy="85" r="4" fill="#FFD700"/>
                    <circle cx="80" cy="85" r="4" fill="#FFD700"/>
                    <circle cx="100" cy="85" r="4" fill="#FFD700"/>
                    <circle cx="120" cy="85" r="4" fill="#FFD700"/>
                    <circle cx="140" cy="85" r="4" fill="#FFD700"/>
                    <circle cx="50" cy="120" r="4" fill="#FFD700"/>
                    <circle cx="75" cy="120" r="4" fill="#FFD700"/>
                    <circle cx="100" cy="120" r="4" fill="#FFD700"/>
                    <circle cx="125" cy="120" r="4" fill="#FFD700"/>
                    <circle cx="150" cy="120" r="4" fill="#FFD700"/>
                    <!-- Gold edge highlights -->
                    <ellipse cx="100" cy="70" rx="60" ry="10" fill="none" stroke="#DAA520" stroke-width="1" opacity="0.5"/>
                    <ellipse cx="100" cy="100" rx="70" ry="12" fill="none" stroke="#DAA520" stroke-width="1" opacity="0.5"/>
                </svg>
            </div>
            <p id="cakeInstruction">Click the cake to blow out the candles!</p>

            <div id="finalMessage" style="margin-top: 20px; opacity: 0; transition: opacity 0.5s ease-in;">
                <p><strong>You did it, Micah! Make a wish for an amazing year ahead!</strong></p>
            </div>

            <button id="closeButton">Close Card</button>
        </div>
    </div>

    <script>
        const revealButton = document.getElementById('revealButton');
        const initialView = document.getElementById('initialView');
        const openedView = document.getElementById('openedView');
        const cakeContainer = document.getElementById('cakeContainer');
        const birthdayCake = document.getElementById('birthdayCake');
        const extinguishedCake = document.getElementById('extinguishedCake');
        const cakeInstruction = document.getElementById('cakeInstruction');
        const finalMessage = document.getElementById('finalMessage');
        const closeButton = document.getElementById('closeButton');

        let candlesBlownOut = false;

        revealButton.addEventListener('click', function() {
            initialView.classList.add('hide');
            openedView.classList.add('show');
            createConfetti();
        });

        closeButton.addEventListener('click', function() {
            initialView.classList.remove('hide');
            openedView.classList.remove('show');
            candlesBlownOut = false;
            
            birthdayCake.style.display = 'block';
            extinguishedCake.style.display = 'none';
            
            cakeInstruction.textContent = "Click the cake to blow out the candles!";
            finalMessage.style.opacity = 0;
            document.querySelectorAll('.confetti').forEach(c => c.remove());
        });

        cakeContainer.addEventListener('click', function(event) {
            if (!candlesBlownOut && openedView.classList.contains('show')) {
                birthdayCake.style.display = 'none';
                extinguishedCake.style.display = 'block';

                for (let i = 0; i < 5; i++) {
                    const smoke = document.createElement('div');
                    smoke.classList.add('smoke-effect');
                    const rect = cakeContainer.getBoundingClientRect();
                    const x = event.clientX - rect.left;
                    const y = event.clientY - rect.top;
                    smoke.style.left = ((x / rect.width) * 100) + '%';
                    smoke.style.top = ((y / rect.height) * 100 * 0.8) + '%';
                    cakeContainer.appendChild(smoke);
                    smoke.addEventListener('animationend', () => smoke.remove());
                }

                cakeInstruction.textContent = "Happy Birthday, Micah! Make a wish!";
                finalMessage.style.opacity = 1;
                candlesBlownOut = true;
            }
        });

        function createConfetti() {
            const colors = ['var(--primary-gold)', 'var(--secondary-gold)', '#e0e0e0', '#f0f0f0'];
            for (let i = 0; i < 60; i++) {
                const confetti = document.createElement('div');
                confetti.classList.add('confetti');
                confetti.style.left = Math.random() * 100 + 'vw';
                confetti.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                if (Math.random() > 0.5) {
                    confetti.classList.add('alt-color');
                }
                confetti.style.animationDelay = Math.random() * 2 + 's';
                confetti.style.animationDuration = Math.random() * 5 + 3 + 's';
                document.body.appendChild(confetti);

                confetti.addEventListener('animationend', () => {
                    confetti.remove();
                });
            }
        }
    </script>

</body>
</html>
