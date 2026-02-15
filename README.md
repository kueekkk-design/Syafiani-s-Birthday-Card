# Syafiani-s-Birthday-Card
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday! ☁️</title>
    <style>
        :root {
            --cinna-blue: #b9e2f5;
            --cinna-pink: #fbcce3;
            --white: #ffffff;
        }

        body {
            background-color: var(--cinna-blue);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            overflow: hidden;
        }

        /* Floating Clouds Background */
        .clouds {
            position: absolute;
            width: 100%;
            height: 100%;
            z-index: -1;
        }

        /* The Card Container */
        .card {
            background: var(--white);
            width: 350px;
            padding: 30px;
            border-radius: 25px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
            text-align: center;
            border: 8px solid var(--cinna-pink);
            cursor: pointer;
            transition: transform 0.3s ease;
            position: relative;
        }

        .card:hover {
            transform: scale(1.02);
        }

        /* Cinnamoroll Placeholder Graphics */
        .cinna-head {
            width: 120px;
            height: 80px;
            background: white;
            border-radius: 50% 50% 45% 45%;
            margin: 0 auto 20px;
            position: relative;
            border: 2px solid #ddd;
        }

        .ear-l, .ear-r {
            width: 70px;
            height: 40px;
            background: white;
            position: absolute;
            border-radius: 50%;
            top: 20px;
            border: 2px solid #ddd;
        }
        .ear-l { left: -50px; transform: rotate(-20deg); }
        .ear-r { right: -50px; transform: rotate(20deg); }

        .eye {
            width: 8px;
            height: 12px;
            background: #5baed4;
            border-radius: 50%;
            position: absolute;
            top: 40px;
        }
        .eye.l { left: 35px; }
        .eye.r { right: 35px; }

        .blush {
            width: 15px;
            height: 8px;
            background: #ffdae9;
            border-radius: 50%;
            position: absolute;
            top: 55px;
        }
        .blush.l { left: 20px; }
        .blush.r { right: 20px; }

        h1 {
            color: #5baed4;
            font-size: 1.8rem;
            margin-bottom: 10px;
        }

        p {
            color: #777;
            line-height: 1.5;
        }

        .btn {
            background: var(--cinna-pink);
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 50px;
            font-weight: bold;
            font-size: 1rem;
            margin-top: 20px;
            cursor: pointer;
            transition: background 0.3s;
        }

        .btn:hover {
            background: #f8accf;
        }

        /* Confetti Animation */
        .confetti {
            position: absolute;
            width: 10px;
            height: 10px;
            background: var(--cinna-pink);
            top: -10px;
            border-radius: 2px;
            animation: fall linear forwards;
        }

        @keyframes fall {
            to { transform: translateY(100vh) rotate(360deg); }
        }
    </style>
</head>
<body>

    <div class="card" id="birthdayCard">
        <div class="cinna-head">
            <div class="ear-l"></div>
            <div class="ear-r"></div>
            <div class="eye l"></div>
            <div class="eye r"></div>
            <div class="blush l"></div>
            <div class="blush r"></div>
        </div>
        <h1>Happy Birthday!</h1>
        <p>Wishing you a day as sweet as a cinnamon roll and as fluffy as the clouds!</p>
        <button class="btn" onclick="celebrate()">Click for a Surprise!</button>
    </div>

    <script>
function celebrate() {
            const colors = ['#b9e2f5', '#fbcce3', '#ffffff', '#ffdae9'];
            
            for (let i = 0; i < 50; i++) {
                const confetti = document.createElement('div');
                confetti.classList.add('confetti');
                confetti.style.left = Math.random() * 100 + 'vw';
                confetti.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                confetti.style.animationDuration = (Math.random() * 3 + 2) + 's';
                confetti.style.opacity = Math.random();
                document.body.appendChild(confetti);

                // Remove confetti after animation
                setTimeout(() => confetti.remove(), 5000);
            }
            
            const title = document.querySelector('h1');
            title.innerText = "You're Amazing! ✨";
        }
    </script>
</body>
</html>
