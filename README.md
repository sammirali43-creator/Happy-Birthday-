<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Happy Birthday Liza ❤️</title>
  <style>
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      overflow: hidden;
    }
    .card {
      background: white;
      padding: 40px;
      border-radius: 20px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.2);
      max-width: 500px;
      animation: fadeIn 2s ease-in-out;
    }
    h1 {
      font-size: 2.5rem;
      color: #ff4e7a;
      margin-bottom: 10px;
    }
    p {
      font-size: 1.2rem;
      color: #444;
      line-height: 1.5;
    }
    .heart {
      font-size: 2rem;
      color: red;
      animation: pulse 1.5s infinite;
    }
    @keyframes fadeIn {
      from {opacity: 0; transform: translateY(20px);}
      to {opacity: 1; transform: translateY(0);}
    }
    @keyframes pulse {
      0% {transform: scale(1);}
      50% {transform: scale(1.2);}
      100% {transform: scale(1);}
    }
    .confetti {
      position: absolute;
      width: 10px;
      height: 10px;
      background: gold;
      top: -10px;
      animation: fall 4s linear infinite;
    }
    @keyframes fall {
      to { transform: translateY(110vh) rotate(360deg); }
    }
  </style>
</head>
<body>
  <div class="card">
    <h1>🎉 Happy Birthday Liza 🎂</h1>
    <p>My love, today is as special as you are. 💖<br>
       You make my world brighter, my heart happier, and my life complete. <br>
       Wishing you endless joy, love, and dreams come true on your special day. 🥰✨</p>
    <div class="heart">❤️</div>
  </div>  <script>
    // Confetti effect
    for(let i=0; i<40; i++){
      let confetti = document.createElement("div");
      confetti.classList.add("confetti");
      confetti.style.left = Math.random()*100 + "vw";
      confetti.style.background = `hsl(${Math.random()*360}, 100%, 50%)`;
      confetti.style.animationDuration = (Math.random()*3+2) + "s";
      document.body.appendChild(confetti);
    }
  </script></body>
</html>
