
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Te amo</title>
  <link href="https://fonts.googleapis.com/css2?family=Pacifico&display=swap" rel="stylesheet">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: #000;
      color: white;
      font-family: 'Pacifico', cursive;
      overflow: hidden;
      height: 100vh;
      position: relative;
    }

    /* === FONDO ESPACIAL MEJORADO === */
    #space-bg {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: -3;
    }

    .star {
      position: absolute;
      background: white;
      border-radius: 50%;
      animation: twinkle var(--duration, 3s) infinite ease-in-out;
    }

    .firefly {
      position: absolute;
      width: 4px;
      height: 4px;
      background: #ff99ff;
      border-radius: 50%;
      box-shadow: 0 0 8px #ff66cc, 0 0 16px #ff3399;
      animation: float var(--duration, 8s) infinite ease-in-out;
    }

    .meteor {
      position: absolute;
      height: 2px;
      background: linear-gradient(90deg, transparent, #ffffff, transparent);
      transform: rotate(-45deg);
      animation: fall var(--duration, 5s) linear forwards;
    }

    .heart {
      position: absolute;
      font-size: var(--size, 16px);
      color: var(--color, #ff66aa);
      opacity: 0.7;
      animation: drift var(--duration, 15s) infinite ease-in-out;
      z-index: -2;
      text-shadow: 0 0 8px var(--color, #ff66aa);
    }

    @keyframes twinkle {
      0%, 100% { opacity: 0.3; }
      50% { opacity: 1; }
    }

    @keyframes float {
      0%, 100% { transform: translate(0, 0); }
      25% { transform: translate(20px, -30px); }
      50% { transform: translate(-15px, -10px); }
      75% { transform: translate(10px, -25px); }
    }

    @keyframes fall {
      from { transform: translate(0, 0) rotate(-45deg); opacity: 1; }
      to { transform: translate(var(--tx, 100px), var(--ty, 100px)) rotate(-45deg); opacity: 0; }
    }

    @keyframes drift {
      0% { transform: translate(0, 0) rotate(0deg); }
      25% { transform: translate(var(--dx, 30px), var(--dy, -40px)) rotate(10deg); }
      50% { transform: translate(var(--dx2, -20px), var(--dy2, -20px)) rotate(-5deg); }
      75% { transform: translate(var(--dx3, 25px), var(--dy3, -30px)) rotate(8deg); }
      100% { transform: translate(0, -100vh) rotate(0deg); }
    }

    /* === TÍTULO PRINCIPAL === */
    #love-title {
      position: fixed;
      top: 20%;
      left: 50%;
      transform: translateX(-50%);
      font-size: 3.2rem;
      color: #ff99cc;
      text-shadow: 0 0 12px #ff66ff, 0 0 24px #ff33cc;
      z-index: 5;
      animation: titleGlow 2.5s infinite alternate;
      text-align: center;
      width: 90%;
    }

    @keyframes titleGlow {
      from { text-shadow: 0 0 10px #ff66ff, 0 0 20px #ff33cc; }
      to   { text-shadow: 0 0 20px #ff99ff, 0 0 36px #ff00cc; }
    }

    /* === PANTALLA DE INICIO === */
    #start-screen {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      display: flex;
      justify-content: center;
      align-items: center;
      background: rgba(0, 0, 0, 0.6);
      z-index: 100;
      backdrop-filter: blur(2px);
    }

    #start-button, #countdown-display {
      background: rgba(15, 5, 30, 0.75);
      border: 2px solid rgba(255, 120, 200, 0.6);
      border-radius: 18px;
      padding: 16px 32px;
      font-size: 1.4rem;
      color: #ffccff;
      text-align: center;
      box-shadow:
        0 0 12px rgba(255, 100, 200, 0.6),
        inset 0 0 8px rgba(200, 50, 180, 0.3);
      animation: pulseGlow 2s infinite alternate;
    }

    @keyframes pulseGlow {
      from { box-shadow: 0 0 10px rgba(255, 100, 200, 0.5), inset 0 0 6px rgba(200, 50, 180, 0.2); }
      to   { box-shadow: 0 0 20px rgba(255, 80, 220, 0.8), inset 0 0 12px rgba(220, 60, 200, 0.4); }
    }

    /* === MENSAJE PRINCIPAL === */
    #text-container {
      background: rgba(10, 5, 25, 0.65);
      backdrop-filter: blur(4px);
      border: 1px solid rgba(255, 150, 255, 0.4);
      border-radius: 16px;
      padding: 20px;
      max-width: 90vw;
      width: 520px;
      font-size: 1rem;
      line-height: 1.6;
      color: #ffd1ff;
      text-align: center;
      box-shadow:
        0 0 12px rgba(255, 100, 255, 0.5),
        inset 0 0 8px rgba(200, 50, 200, 0.3);
      position: fixed;
      top: 55%;
      left: 50%;
      transform: translate(-50%, -50%) scale(0);
      opacity: 0;
      transition: opacity 0.8s ease, transform 0.8s ease;
      z-index: 10;
    }

    #text-container.visible {
      transform: translate(-50%, -50%) scale(1);
      opacity: 1;
    }

    /* === CRÉDITOS === */
    #credits {
      position: fixed;
      bottom: 12px;
      width: 100%;
      font-size: 0.78rem;
      color: #ffbbff;
      text-align: center;
      text-shadow: 0 0 6px rgba(255, 187, 255, 0.8);
      animation: creditsGlow 2s infinite alternate;
      z-index: 20;
    }

    @keyframes creditsGlow {
      from { text-shadow: 0 0 6px #fff, 0 0 10px #ff99ff; }
      to   { text-shadow: 0 0 12px #ff66ff, 0 0 20px #ff33cc; }
    }

    /* === MÓVIL === */
    @media (max-width: 500px) {
      #love-title {
        font-size: 2.2rem;
        top: 18%;
      }
      #start-button, #countdown-display {
        font-size: 1.2rem;
        padding: 14px 26px;
      }
      #text-container {
        font-size: 0.9rem;
        padding: 16px;
        width: 92vw;
      }
      #credits {
        font-size: 0.72rem;
        bottom: 10px;
      }
    }
  </style>
</head>
<body>
  <div id="space-bg"></div>
  <div id="love-title">Te amo</div>
  <div id="start-screen">
    <div id="start-button">Toca aquí</div>
  </div>
  <div id="text-container"></div>
  <div id="credits">By AnthZz Berrocal BerMatMods</div>

  <audio id="click-sound" preload="auto"></audio>
  <audio id="bg-music" preload="none" loop></audio>

  <script>
    // === Generar fondo espacial ENRIQUECIDO ===
    const bg = document.getElementById('space-bg');
    const hearts = ['❤️', '💖', '💗', '💓', '💕', '💞', '💘', '💝'];

    // Más estrellas
    for (let i = 0; i < 200; i++) {
      const star = document.createElement('div');
      star.className = 'star';
      star.style.left = `${Math.random() * 100}%`;
      star.style.top = `${Math.random() * 100}%`;
      star.style.width = `${Math.random() * 2 + 0.3}px`;
      star.style.height = star.style.width;
      star.style.setProperty('--duration', `${Math.random() * 4 + 2}s`);
      bg.appendChild(star);
    }

    // Más luciérnagas
    for (let i = 0; i < 35; i++) {
      const fly = document.createElement('div');
      fly.className = 'firefly';
      fly.style.left = `${Math.random() * 100}%`;
      fly.style.top = `${Math.random() * 100}%`;
      fly.style.setProperty('--duration', `${Math.random() * 6 + 5}s`);
      bg.appendChild(fly);
    }

    // Meteoros más frecuentes
    function createMeteor() {
      const meteor = document.createElement('div');
      meteor.className = 'meteor';
      meteor.style.left = `${Math.random() * 100}%`;
      meteor.style.top = `-10px`;
      meteor.style.setProperty('--tx', `${100 + Math.random() * 200}px`);
      meteor.style.setProperty('--ty', `${100 + Math.random() * 300}px`);
      meteor.style.width = `${Math.random() * 60 + 30}px`;
      meteor.style.setProperty('--duration', `${Math.random() * 2 + 1.2}s`);
      bg.appendChild(meteor);
      setTimeout(() => meteor.remove(), 3000);
    }
    setInterval(createMeteor, 1800);

    // Más corazones flotantes
    for (let i = 0; i < 70; i++) {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.textContent = hearts[Math.floor(Math.random() * hearts.length)];
      heart.style.left = `${Math.random() * 100}%`;
      heart.style.top = `${Math.random() * 100}%`;
      heart.style.setProperty('--size', `${Math.random() * 22 + 10}px`);
      heart.style.setProperty('--color', `hsl(${Math.random() * 25 + 335}, 80%, 70%)`);
      heart.style.setProperty('--duration', `${Math.random() * 22 + 10}s`);
      heart.style.setProperty('--dx', `${Math.random() * 60 - 30}px`);
      heart.style.setProperty('--dy', `${Math.random() * 60 - 30}px`);
      heart.style.setProperty('--dx2', `${Math.random() * 40 - 20}px`);
      heart.style.setProperty('--dy2', `${Math.random() * 40 - 20}px`);
      heart.style.setProperty('--dx3', `${Math.random() * 50 - 25}px`);
      heart.style.setProperty('--dy3', `${Math.random() * 50 - 25}px`);
      bg.appendChild(heart);
    }

    // === Audio ===
    const clickSound = document.getElementById('click-sound');
    const bgMusic = document.getElementById('bg-music');
    clickSound.src = 'https://files.catbox.moe/7zbkhk.mp3';
    bgMusic.src = 'https://files.catbox.moe/196vd7.mp3';

    // === Inicio ===
    document.getElementById('start-button').addEventListener('click', async () => {
      const startScreen = document.getElementById('start-screen');
      await clickSound.play().catch(() => {});
      clickSound.pause();
      clickSound.currentTime = 0;

      let count = 5;
      const interval = setInterval(async () => {
        if (count > 0) {
          startScreen.innerHTML = `<div id="countdown-display">${count}</div>`;
          try {
            clickSound.currentTime = 0;
            await clickSound.play();
          } catch (e) {}
          count--;
        } else {
          clearInterval(interval);
          startScreen.innerHTML = `<div id="countdown-display">¡Para ti!</div>`;
          setTimeout(async () => {
            startScreen.style.display = 'none';
            try {
              await bgMusic.play();
            } catch (e) {
              console.log("Música no reproducida");
            }
            typeMainText();
          }, 1000);
        }
      }, 1000);
    });

    // === Mensaje romántico ===
    const mainText = `En un universo tan grande, tan frío y tan lleno de ruido…\n\nTú eres mi silencio perfecto.\nMi refugio cuando todo se desmorona.\nMi risa cuando ya no recuerdo cómo sonreír.\n\nNo necesito mil palabras para explicarte lo que siento…\nPorque cada latido, cada mirada, cada segundo a tu lado,\nYa lo dice todo.\n\nEres mi paz. Mi caos. Mi hogar.\nY aunque el mundo entero se apague…\nYo seguiré amándote con la luz que me queda.\n\nPorque tú… eres mi “para siempre” en un mundo de “por ahora”.`;

    const signature = `\n\nCon todo mi corazón,\nTu rente de mantequilla con papa frita 🥺`;
    const fullText = mainText + signature;
    let index = 0;

    function typeMainText() {
      const container = document.getElementById('text-container');
      if (index < fullText.length) {
        container.textContent += fullText.charAt(index);
        index++;
        setTimeout(typeMainText, 50);
      }
      container.classList.add('visible');
    }
  </script>
</body>
</html>
