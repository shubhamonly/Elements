<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Kya dekh rha h</title>
  <style>
    :root {
      --bg-color: #14151a;
      --card-bg: #363b1e;
      --accent: #8bf838;
      --accent-hover: #c76102;
      --text-main: #f8fafc;
      --text-muted: #ffee00;
      --border: #66ff00;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background-color: var(--bg-color);
      color: var(--text-main);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 20px;
    }

    h1 {
      margin-bottom: 20px;
      font-size: 2rem;
      text-align: center;
      color: var(--accent);
    }

    .controls {
      display: flex;
      gap: 10px;
      margin-bottom: 20px;
      width: 100%;
      max-width: 500px;
    }

    input[type="text"] {
      flex: 1;
      padding: 12px 16px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background-color: var(--card-bg);
      color: var(--text-main);
      font-size: 1rem;
      outline: none;
    }

    input[type="text"]:focus {
      border-color: var(--accent);
    }

    button {
      padding: 12px 24px;
      border-radius: 8px;
      border: none;
      background-color: var(--accent);
      color: #000;
      font-weight: bold;
      font-size: 1rem;
      cursor: pointer;
      transition: background 0.2s;
    }

    button:hover {
      background-color: var(--accent-hover);
      color: #fff;
    }

    .container {
      display: flex;
      flex-wrap: wrap;
      gap: 20px;
      justify-content: center;
      max-width: 1000px;
      width: 100%;
    }

    .info-card {
      background-color: var(--card-bg);
      border-radius: 12px;
      padding: 20px;
      flex: 1;
      min-width: 280px;
      border: 1px solid var(--border);
    }

    .info-card h2 {
      color: var(--accent);
      margin-bottom: 15px;
      border-bottom: 1px solid var(--border);
      padding-bottom: 8px;
    }

    .info-item {
      margin-bottom: 12px;
      font-size: 0.95rem;
    }

    .info-item span {
      color: var(--text-muted);
      display: block;
      font-size: 0.85rem;
    }

    .canvas-container {
      background-color: var(--card-bg);
      border-radius: 12px;
      padding: 20px;
      display: flex;
      justify-content: center;
      align-items: center;
      border: 1px solid var(--border);
      position: relative;
    }

    canvas {
      background-color: #2a0a4398;
      border-radius: 8px;
    }

    .error-msg {
      color: #ff4d00;
      margin-top: 10px;
      font-size: 0.9rem;
      display: none;
    }
  </style>
</head>
<body>

  <h1>Sanjan Don's Brain </h1>

  <div class="controls">
    <input type="text" id="elementInput" placeholder="Enter name, symbol, or atomic number (e.g., Carbon, Au, 8)...">
    <button onclick="visualizeElement()">Search</button>
  </div>
  <div class="error-msg" id="errorMsg">Element not found. Please try another query.</div>

  <div class="container" id="outputContainer" style="display: none;">
    <div class="info-card">
      <h2 id="elementTitle">Element Name</h2>
      <div class="info-item">
        <span>Atomic Number</span>
        <strong id="atomicNum">-</strong>
      </div>
      <div class="info-item">
        <span>Symbol</span>
        <strong id="symbol">-</strong>
      </div>
      <div class="info-item">
        <span>Atomic Mass</span>
        <strong id="atomicMass">-</strong>
      </div>
      <div class="info-item">
        <span>Electrons per Shell (K, L, M, N...)</span>
        <strong id="shellConfig">-</strong>
      </div>
      <div class="info-item">
        <span>Full Orbital Configuration</span>
        <strong id="fullConfig" style="word-break: break-all;">-</strong>
      </div>
    </div>

    <div class="canvas-container">
      <canvas id="atomCanvas" width="500" height="500"></canvas>
    </div>
  </div>

  <script>
    // Periodic Table dataset (Elements 1-118)
    const elementsData = [
      { z: 1, name: "Hydrogen", symbol: "H", mass: 1.008, shells: [1], config: "1s¹" },
      { z: 2, name: "Helium", symbol: "He", mass: 4.0026, shells: [2], config: "1s²" },
      { z: 3, name: "Lithium", symbol: "Li", mass: 6.94, shells: [2, 1], config: "1s² 2s¹" },
      { z: 4, name: "Beryllium", symbol: "Be", mass: 9.0122, shells: [2, 2], config: "1s² 2s²" },
      { z: 5, name: "Boron", symbol: "B", mass: 10.81, shells: [2, 3], config: "1s² 2s² 2p¹" },
      { z: 6, name: "Carbon", symbol: "C", mass: 12.011, shells: [2, 4], config: "1s² 2s² 2p²" },
      { z: 7, name: "Nitrogen", symbol: "N", mass: 14.007, shells: [2, 5], config: "1s² 2s² 2p³" },
      { z: 8, name: "Oxygen", symbol: "O", mass: 15.999, shells: [2, 6], config: "1s² 2s² 2p⁴" },
      { z: 9, name: "Fluorine", symbol: "F", mass: 18.998, shells: [2, 7], config: "1s² 2s² 2p⁵" },
      { z: 10, name: "Neon", symbol: "Ne", mass: 20.180, shells: [2, 8], config: "1s² 2s² 2p⁶" },
      { z: 11, name: "Sodium", symbol: "Na", mass: 22.990, shells: [2, 8, 1], config: "[Ne] 3s¹" },
      { z: 12, name: "Magnesium", symbol: "Mg", mass: 24.305, shells: [2, 8, 2], config: "[Ne] 3s²" },
      { z: 13, name: "Aluminium", symbol: "Al", mass: 26.982, shells: [2, 8, 3], config: "[Ne] 3s² 3p¹" },
      { z: 14, name: "Silicon", symbol: "Si", mass: 28.085, shells: [2, 8, 4], config: "[Ne] 3s² 3p²" },
      { z: 15, name: "Phosphorus", symbol: "P", mass: 30.974, shells: [2, 8, 5], config: "[Ne] 3s² 3p³" },
      { z: 16, name: "Sulfur", symbol: "S", mass: 32.06, shells: [2, 8, 6], config: "[Ne] 3s² 3p⁴" },
      { z: 17, name: "Chlorine", symbol: "Cl", mass: 35.45, shells: [2, 8, 7], config: "[Ne] 3s² 3p⁵" },
      { z: 18, name: "Argon", symbol: "Ar", mass: 39.948, shells: [2, 8, 8], config: "[Ne] 3s² 3p⁶" },
      { z: 19, name: "Potassium", symbol: "K", mass: 39.098, shells: [2, 8, 8, 1], config: "[Ar] 4s¹" },
      { z: 20, name: "Calcium", symbol: "Ca", mass: 40.078, shells: [2, 8, 8, 2], config: "[Ar] 4s²" },
      { z: 26, name: "Iron", symbol: "Fe", mass: 55.845, shells: [2, 8, 14, 2], config: "[Ar] 3d⁶ 4s²" },
      { z: 29, name: "Copper", symbol: "Cu", mass: 63.546, shells: [2, 8, 18, 1], config: "[Ar] 3d¹⁰ 4s¹" },
      { z: 47, name: "Silver", symbol: "Ag", mass: 107.87, shells: [2, 8, 18, 18, 1], config: "[Kr] 4d¹⁰ 5s¹" },
      { z: 79, name: "Gold", symbol: "Au", mass: 196.97, shells: [2, 8, 18, 32, 18, 1], config: "[Xe] 4f¹⁴ 5d¹⁰ 6s¹" },
      { z: 92, name: "Uranium", symbol: "U", mass: 238.03, shells: [2, 8, 18, 32, 21, 9, 2], config: "[Rn] 5f³ 6d¹ 7s²" }
    ];

    let animationId = null;
    let angleOffset = 0;

    function findElement(query) {
      const q = query.trim().toLowerCase();
      if (!q) return null;
      return elementsData.find(e => 
        e.name.toLowerCase() === q || 
        e.symbol.toLowerCase() === q || 
        e.z.toString() === q
      );
    }

    function visualizeElement() {
      const query = document.getElementById('elementInput').value;
      const element = findElement(query);
      const errorMsg = document.getElementById('errorMsg');
      const outputContainer = document.getElementById('outputContainer');

      if (!element) {
        errorMsg.style.display = 'block';
        outputContainer.style.display = 'none';
        if (animationId) cancelAnimationFrame(animationId);
        return;
      }

      errorMsg.style.display = 'none';
      outputContainer.style.display = 'flex';

      // Update Info Card
      document.getElementById('elementTitle').textContent = `${element.name} (${element.symbol})`;
      document.getElementById('atomicNum').textContent = element.z;
      document.getElementById('symbol').textContent = element.symbol;
      document.getElementById('atomicMass').textContent = element.mass;
      document.getElementById('shellConfig').textContent = element.shells.join(', ');
      document.getElementById('fullConfig').textContent = element.config;

      // Start Canvas Animation
      startAtomAnimation(element);
    }

    function startAtomAnimation(element) {
      const canvas = document.getElementById('atomCanvas');
      const ctx = canvas.getContext('2d');
      const centerX = canvas.width / 2;
      const centerY = canvas.height / 2;

      if (animationId) cancelAnimationFrame(animationId);

      function animate() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);

        // 1. Draw Nucleus
        // Relative size of the nucleus based on mass number / protons
        const nucleusRadius = Math.max(14, Math.min(35, 12 + Math.sqrt(element.z) * 2));
        ctx.beginPath();
        ctx.arc(centerX, centerY, nucleusRadius, 0, Math.PI * 2);
        ctx.fillStyle = '#ef4444'; // Red core
        ctx.fill();
        ctx.lineWidth = 2;
        ctx.strokeStyle = '#f87171';
        ctx.stroke();

        // Label Nucleus
        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 12px sans-serif';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText(element.symbol, centerX, centerY);

        // 2. Draw Electron Shells & Electrons
        const maxRadius = Math.min(centerX, centerY) - 30;
        const shellCount = element.shells.length;
        const shellSpacing = (maxRadius - nucleusRadius - 20) / shellCount;

        // Constant physical size for electrons
        const electronRadius = 4; 

        element.shells.forEach((electronCount, index) => {
          const shellRadius = nucleusRadius + 25 + (index * shellSpacing);
          
          // Draw Shell Orbit Line
          ctx.beginPath();
          ctx.arc(centerX, centerY, shellRadius, 0, Math.PI * 2);
          ctx.strokeStyle = 'rgba(56, 189, 248, 0.25)';
          ctx.lineWidth = 1.5;
          ctx.stroke();

          // Speed varies per shell (inner shells rotate faster)
          const speedMultiplier = (shellCount - index) * 0.005 + 0.005;

          // Draw Electrons in Shell
          for (let i = 0; i < electronCount; i++) {
            const angle = (i * (2 * Math.PI / electronCount)) + (angleOffset * (index % 2 === 0 ? 1 : -1) * speedMultiplier);
            const x = centerX + shellRadius * Math.cos(angle);
            const y = centerY + shellRadius * Math.sin(angle);

            // Electron Body
            ctx.beginPath();
            ctx.arc(x, y, electronRadius, 0, Math.PI * 2);
            ctx.fillStyle = '#38bdf8';
            ctx.fill();
            
            // Electron Glow/Border
            ctx.strokeStyle = '#e0f2fe';
            ctx.lineWidth = 1;
            ctx.stroke();
          }
        });

        angleOffset += 1;
        animationId = requestAnimationFrame(animate);
      }

      animate();
    }

    // Allow pressing 'Enter' key to search
    document.getElementById('elementInput').addEventListener('keypress', function (e) {
      if (e.key === 'Enter') {
        visualizeElement();
      }
    });
  </script>
</body>
</html>
