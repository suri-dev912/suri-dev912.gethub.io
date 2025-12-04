<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>A Question for Pranjal</title>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;500;700&family=Cinzel+Decorative:wght@700&display=swap" rel="stylesheet">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/particles.js/2.0.0/particles.min.js"></script>
    
    <style>
        /* --- CSS Styles (DARK / PROFESSIONAL) --- */
        :root {
            --primary-color: #ff0080; /* Neon Pink */
            --secondary-color: #7928ca; /* Purple */
            --bg-color: #050505;
            --glass-bg: rgba(255, 255, 255, 0.05);
            --glass-border: rgba(255, 255, 255, 0.1);
            --success-color: #00ffaa; /* Green for final acceptance */
        }

        body, html {
            margin: 0;
            padding: 0;
            height: 100%;
            font-family: 'Montserrat', sans-serif;
            background-color: var(--bg-color);
            color: white;
            overflow: hidden;
        }

        /* The 3D Particle Background Container */
        #particles-js {
            position: absolute;
            width: 100%;
            height: 100%;
            background-color: var(--bg-color);
            background-size: cover;
            background-position: 50% 50%;
            z-index: 1;
        }

        /* --- Intro Overlay Screen (For Music Trigger) --- */
        #intro-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100vh;
            background: #000;
            z-index: 1000;
            display: flex;
            justify-content: center;
            align-items: center;
            flex-direction: column;
            transition: opacity 0.8s ease-out;
        }

        .enter-btn {
            padding: 15px 40px;
            border: 2px solid var(--primary-color);
            color: var(--primary-color);
            background: transparent;
            font-size: 1.2rem;
            letter-spacing: 2px;
            cursor: pointer;
            transition: 0.3s;
            font-family: 'Montserrat', sans-serif;
            text-transform: uppercase;
            margin-top: 20px;
        }

        .enter-btn:hover {
            background: var(--primary-color);
            color: white;
            box-shadow: 0 0 20px var(--primary-color);
        }

        /* --- Main Content Area --- */
        #main-content {
            position: relative;
            z-index: 10;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            opacity: 0; /* Hidden initially */
            transition: opacity 1s ease-in;
            pointer-events: none; /* Disabled until intro is cleared */
        }

        /* Professional Glassmorphism Card */
        .proposal-card {
            background: var(--glass-bg);
            backdrop-filter: blur(15px);
            -webkit-backdrop-filter: blur(15px);
            border: 1px solid var(--glass-border);
            padding: 50px 30px;
            border-radius: 30px;
            text-align: center;
            max-width: 450px;
            width: 85%;
            box-shadow: 0 20px 50px rgba(0,0,0,0.5);
            transform: translateY(30px);
            transition: transform 0.8s ease-out;
        }

        #main-content.active {
            opacity: 1;
            pointer-events: all;
        }
        #main-content.active .proposal-card {
            transform: translateY(0);
        }

        /* Typography */
        h1.name-title {
            font-family: 'Cinzel Decorative', cursive;
            font-size: 3.5rem;
            margin: 0;
            background: linear-gradient(to right, var(--primary-color), var(--secondary-color), var(--primary-color));
            background-size: 200% auto;
            color: #fff;
            background-clip: text;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: shine 3s linear infinite;
            text-shadow: 0 0 20px rgba(255, 0, 128, 0.4);
        }

        @keyframes shine {
            to { background-position: 200% center; }
        }

        .subtitle {
            font-size: 1.1rem;
            letter-spacing: 1px;
            margin-top: 10px;
            color: rgba(255,255,255,0.7);
            text-transform: uppercase;
        }

        .message-text {
            font-size: 1rem;
            line-height: 1.8;
            color: #e0e0e0;
            margin: 40px 0;
            font-weight: 300;
        }

        /* Buttons */
        .btn-group {
            position: relative;
            display: flex;
            justify-content: center;
            gap: 20px;
            height: 60px;
        }

        .btn {
            padding: 12px 35px;
            border: none;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            font-family: 'Montserrat', sans-serif;
            transition: 0.3s;
        }

        .btn-yes {
            background: linear-gradient(45deg, var(--primary-color), var(--secondary-color));
            color: white;
            box-shadow: 0 5px 20px rgba(255, 0, 128, 0.4);
        }

        .btn-yes:hover {
            transform: scale(1.05);
            box-shadow: 0 10px 30px rgba(255, 0, 128, 0.7);
        }

        .btn-no {
            background: rgba(255,255,255,0.1);
            color: #aaa;
            border: 1px solid rgba(255,255,255,0.2);
        }
        
        /* NO Animation Message */
        #no-response-msg {
            color: #ffcccc;
            opacity: 0;
            transition: opacity 1s;
        }

        /* Final Button Style */
        .btn-final-yes {
            background: var(--success-color);
            color: black;
            box-shadow: 0 0 30px var(--success-color);
        }
    </style>
</head>
<body>

    <audio id="bg-music" loop>
        <source src="https://cdn.pixabay.com/download/audio/2022/10/05/audio_6867d25563.mp3?filename=romantic-piano-123456.mp3" type="audio/mpeg">
        Your browser does not support the audio element.
    </audio>

    <div id="intro-overlay">
        <p style="letter-spacing: 3px; text-transform: uppercase;">Are you ready?</p>
        <button class="enter-btn" onclick="enterSite()">Tap to Enter</button>
    </div>

    <div id="particles-js"></div>

    <div id="main-content">
        <div class="proposal-card">
            
            <p class="subtitle">An important question for</p>
            <h1 class="name-title">Pranjal</h1>
            
            <div id="message-box">
                <div class="message-text" id="initial-message">
                    This message comes from Suryansh Dixit.
                    <br><br>
                    You are the most vital part of my life, the one I never want to lose. You give every single day a new, beautiful meaning and now I only want to be 'Us' forever.
                    <br><br>
                    Will you make my life complete?
                    <br>
                    <strong style="color: var(--primary-color); font-size: 1.1rem;">Will you be mine?</strong>
                </div>

                <div class="message-text" id="no-response-message" style="display: none;">
                    Are you **sure** about that answer?
                    <p id="no-response-msg">You're making a **mistake**...</p>
                </div>
            </div>

            <div class="btn-group" id="button-group">
                <button class="btn btn-yes" id="yesBtn" onclick="handleYes()">YES! ABSOLUTELY! ❤️</button>
                <button class="btn btn-no" id="noBtn" onclick="handleNo()">NO 🥺</button>
            </div>
            
            <div class="btn-group" id="final-yes-group" style="display: none;">
                <button class="btn btn-final-yes" onclick="handleYes()">The Universe said **YES**</button>
            </div>

        </div>
    </div>


    <script>
        const INSTAGRAM_URL = "https://www.instagram.com/xyric___?igsh=azZhbWNjdnB0aDYw";

        /* --- 1. Intro and Music Handling --- */
        function enterSite() {
            const overlay = document.getElementById('intro-overlay');
            const mainContent = document.getElementById('main-content');
            const audio = document.getElementById('bg-music');
            
            // Start Audio
            audio.volume = 0.5;
            audio.play().catch(error => {
                console.log("Audio play failed, but site entered.");
            });

            // Fade out overlay, fade in content
            overlay.style.opacity = '0';
            setTimeout(() => {
                overlay.style.display = 'none';
                mainContent.classList.add('active');
            }, 800);
        }

        /* --- 2. Button Handlers --- */
        function handleNo() {
            // 1. Hide initial buttons
            document.getElementById('button-group').style.display = 'none';
            
            // 2. Change message to the "No" response
            document.getElementById('initial-message').style.display = 'none';
            document.getElementById('no-response-message').style.display = 'block';
            
            // 3. Show animation/message
            setTimeout(() => {
                document.getElementById('no-response-msg').style.opacity = 1;
            }, 100);

            // 4. Reveal the final YES button
            setTimeout(() => {
                document.getElementById('final-yes-group').style.display = 'flex';
                // Trigger success particle effect early to convince
                pJSDom[0].pJS.particles.color.value = "#ff0080";
                pJSDom[0].pJS.fn.particlesRefresh();
            }, 2000);
        }

        function handleYes() {
            // Attempt to type message (This is a playful, non-guaranteed feature)
            // It tries to open the Instagram chat link with a pre-filled message
            const finalURL = `${INSTAGRAM_URL}&text=I%20love%20you%2C%20Suryansh!%20Yes!`;
            
            // Redirect to Instagram
            window.location.href = finalURL;
        }


        /* --- 3. 3D Particles Configuration --- */
        particlesJS("particles-js", {
          "particles": {
            "number": {
              "value": 100,
              "density": { "enable": true, "value_area": 800 }
            },
            "color": { "value": ["#ffffff", "#ff0080", "#7928ca"] },
            "shape": { "type": "circle" },
            "opacity": {
              "value": 0.6,
              "random": true,
              "anim": { "enable": true, "speed": 1, "opacity_min": 0.1, "sync": false }
            },
            "size": {
              "value": 3,
              "random": true,
              "anim": { "enable": false, "speed": 40, "size_min": 0.1, "sync": false }
            },
            "line_linked": {
              "enable": true,
              "distance": 150,
              "color": "#ffffff",
              "opacity": 0.2,
              "width": 1
            },
            "move": {
              "enable": true,
              "speed": 1.5,
              "direction": "none",
              "random": false,
              "straight": false,
              "out_mode": "out",
              "bounce": false,
              "attract": { "enable": false, "rotateX": 600, "rotateY": 1200 }
            }
          },
          "interactivity": {
            "detect_on": "canvas",
            "events": {
              "onhover": { "enable": true, "mode": "grab" },
              "onclick": { "enable": true, "mode": "push" },
              "resize": true
            },
            "modes": {
              "grab": { "distance": 140, "line_linked": { "opacity": 0.6 } },
              "push": { "particles_nb": 4 }
            }
          },
          "retina_detect": true
        });
    </script>
</body>
</html>
