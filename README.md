<!DOCTYPE html>
<html>
<head>
    <title>Advanced Noble Slots</title>
    <style>
        body { 
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; 
            text-align: center; 
            background: linear-gradient(to bottom, #1a1a1a, #0a0a0a); 
            color: white; 
            margin: 0;
            padding: 20px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
        }
        h1 { 
            color: gold; 
            text-shadow: 0 0 10px rgba(255, 215, 0, 0.7); 
            margin-bottom: 20px;
        }
        .slot-machine { 
            background: #333; 
            border: 10px solid gold; 
            border-radius: 20px; 
            padding: 30px; 
            margin: 20px 0; 
            box-shadow: 0 0 20px rgba(255, 215, 0, 0.5), inset 0 0 15px rgba(0,0,0,0.5);
            max-width: 600px;
            width: 100%;
        }
        .reel-container { 
            display: flex; 
            gap: 15px; 
            margin-bottom: 30px; 
            justify-content: center;
            perspective: 1000px; /* For 3D effect if desired later */
        }
        .reel-column {
            display: flex;
            flex-direction: column;
            overflow: hidden;
            width: 100px; /* Width of each reel */
            height: 300px; /* Height to show 3 symbols + padding */
            border: 2px solid #555;
            border-radius: 8px;
            background: #222;
            position: relative;
        }
        .reel {
            display: flex;
            flex-direction: column;
            transition: transform 0.5s ease-out; /* Smooth stop */
            position: absolute;
            top: -100px; /* Start position to hide top symbol */
            left: 0;
            width: 100%;
        }
        .symbol { 
            width: 100px; 
            height: 100px; 
            font-size: 50px; 
            line-height: 100px; 
            text-align: center;
            background: #444; 
            color: white; 
            border-bottom: 1px solid #555;
            box-sizing: border-box;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0; /* Prevent symbols from shrinking */
        }
        .symbol:last-child {
            border-bottom: none;
        }

        .controls {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 20px;
            margin-top: 20px;
        }
        button { 
            padding: 12px 35px; 
            font-size: 22px; 
            cursor: pointer; 
            background: linear-gradient(to bottom, gold, #e0a800); 
            color: #333;
            border: none; 
            border-radius: 8px; 
            font-weight: bold; 
            text-transform: uppercase;
            box-shadow: 0 5px 15px rgba(255, 215, 0, 0.4);
            transition: transform 0.2s, background 0.2s, box-shadow 0.2s;
        }
        button:hover:not(:disabled) {
            transform: translateY(-2px);
            background: linear-gradient(to bottom, #ffd700, #ffc107);
            box-shadow: 0 7px 20px rgba(255, 215, 0, 0.6);
        }
        button:active:not(:disabled) {
            transform: translateY(1px);
            box-shadow: 0 3px 10px rgba(255, 215, 0, 0.3);
        }
        button:disabled { 
            background: linear-gradient(to bottom, #666, #444); 
            color: #bbb;
            cursor: not-allowed; 
            box-shadow: none;
        }
        .info-panel {
            display: flex;
            justify-content: space-around;
            width: 100%;
            margin-top: 20px;
            padding: 15px;
            background: #2a2a2a;
            border-radius: 10px;
            box-shadow: inset 0 0 10px rgba(0,0,0,0.5);
        }
        .info-item {
            font-size: 1.3em;
            font-weight: bold;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 5px;
        }
        .info-item span {
            font-size: 1.5em;
            color: lime;
        }
        #message { 
            margin-top: 25px; 
            font-size: 1.6em; 
            min-height: 1.5em; 
            font-weight: bold;
            color: #eee;
        }
        #message.win { color: lime; text-shadow: 0 0 10px lime; }
        #message.big-win { color: gold; text-shadow: 0 0 15px gold; animation: bigWinPulse 1s infinite alternate; }
        #message.lose { color: #f00; }
        .bet-selector {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .bet-selector button {
            padding: 8px 15px;
            font-size: 16px;
            background: #555;
            color: white;
            box-shadow: none;
        }
        .bet-selector button:hover:not(:disabled) {
            background: #777;
            transform: none;
        }
        .bet-selector button.active {
            background: gold;
            color: #333;
        }

        @keyframes bigWinPulse {
            from { transform: scale(1); opacity: 1; }
            to { transform: scale(1.05); opacity: 0.9; }
        }
    </style>
</head>
<body>

    <h1>ADVANCED NOBLE SLOTS</h1>

    <div class="slot-machine">
        <div class="reel-container" id="reelContainer">
            </div>

        <div class="info-panel">
            <div class="info-item">
                CREDITS: <span id="credits">100</span>
            </div>
            <div class="info-item">
                BET: $<span id="currentBetDisplay">10</span>
            </div>
            <div class="info-item">
                LAST WIN: $<span id="lastWinDisplay">0</span>
            </div>
            <div class="info-item">
                FREE SPINS: <span id="freeSpinsDisplay">0</span>
            </div>
        </div>

        <div id="message">Press Spin to start!</div>

        <div class="controls">
            <div class="bet-selector">
                <button onclick="setBet(5)" id="bet5Btn">$5</button>
                <button onclick="setBet(10)" id="bet10Btn" class="active">$10</button>
                <button onclick="setBet(25)" id="bet25Btn">$25</button>
            </div>
            <button onclick="spin()" id="spinBtn">SPIN</button>
        </div>
    </div>

    <audio id="spinSound" src="spin_sound.mp3" preload="auto"></audio>
    <audio id="winSound" src="win_sound.mp3" preload="auto"></audio>
    <audio id="loseSound" src="lose_sound.mp3" preload="auto"></audio>
    <audio id="jackpotSound" src="jackpot_sound.mp3" preload="auto"></audio> <script>
    // --- Configuration ---
    const SYMBOL_MAP = {
        '🍒': { weight: 20, payout: 5 },  // Cherry - most common, lowest payout
        '🍋': { weight: 15, payout: 10 }, // Lemon
        '🔔': { weight: 10, payout: 20 }, // Bell
        '💎': { weight: 7,  payout: 50 }, // Diamond
        '⭐': { weight: 5,  payout: 0, isScatter: true }, // Star - Scatter for Free Spins
        '7️⃣': { weight: 3,  payout: 100 } // Lucky Seven - rarest, highest payout
    };
    const SYMBOLS = Object.keys(SYMBOL_MAP);
    const WEIGHTED_SYMBOLS = [];
    for (const symbol in SYMBOL_MAP) {
        for (let i = 0; i < SYMBOL_MAP[symbol].weight; i++) {
            WEIGHTED_SYMBOLS.push(symbol);
        }
    }

    const REEL_COUNT = 3;
    const VISIBLE_SYMBOLS_PER_REEL = 3;
    const SPIN_DURATION_PER_REEL = 1000; // ms
    const SPIN_DELAY_BETWEEN_REELS = 200; // ms

    // --- Game State ---
    let credits = 500;
    let currentBet = 10;
    let lastWin = 0;
    let freeSpins = 0;
    let isSpinning = false;
    let currentReelDisplays = Array(REEL_COUNT).fill(Array(VISIBLE_SYMBOLS_PER_REEL).fill('?'));

    // --- Audio Elements ---
    const spinSound = document.getElementById('spinSound');
    const winSound = document.getElementById('winSound');
    const loseSound = document.getElementById('loseSound');
    const jackpotSound = document.getElementById('jackpotSound');

    // --- UI Elements ---
    const creditsDisplay = document.getElementById('credits');
    const currentBetDisplay = document.getElementById('currentBetDisplay');
    const lastWinDisplay = document.getElementById('lastWinDisplay');
    const freeSpinsDisplay = document.getElementById('freeSpinsDisplay');
    const messageDisplay = document.getElementById('message');
    const spinBtn = document.getElementById('spinBtn');
    const betButtons = document.querySelectorAll('.bet-selector button');
    const reelContainer = document.getElementById('reelContainer');

    // --- Initialization ---
    document.addEventListener('DOMContentLoaded', () => {
        updateUI();
        createReelElements();
    });

    function createReelElements() {
        for (let i = 0; i < REEL_COUNT; i++) {
            const reelColumn = document.createElement('div');
            reelColumn.className = 'reel-column';
            reelColumn.id = `reel-column-${i}`;
            
            const reelDiv = document.createElement('div');
            reelDiv.className = 'reel';
            reelDiv.id = `reel-${i}`;

            // Populate with placeholder symbols initially
            for (let j = 0; j < SYMBOLS.length * 2; j++) { // More symbols for visual spin
                 const symbolDiv = document.createElement('div');
                 symbolDiv.className = 'symbol';
                 symbolDiv.innerText = SYMBOLS[j % SYMBOLS.length];
                 reelDiv.appendChild(symbolDiv);
            }
            reelColumn.appendChild(reelDiv);
            reelContainer.appendChild(reelColumn);
        }
        resetReelsPosition();
    }

    function resetReelsPosition() {
        for (let i = 0; i < REEL_COUNT; i++) {
            const reelDiv = document.getElementById(`reel-${i}`);
            reelDiv.style.transition = 'none'; // Disable transition for reset
            reelDiv.style.transform = `translateY(-${(SYMBOLS.length * 100) - (VISIBLE_SYMBOLS_PER_REEL * 100)}px)`; // Reset to bottom of potential symbols
            // You might need to adjust this to ensure the "winning" symbols align correctly after the spin
            // For now, let's just make sure they reset before a new spin starts
        }
    }

    function setBet(amount) {
        if (isSpinning) return;
        currentBet = amount;
        betButtons.forEach(btn => btn.classList.remove('active'));
        document.getElementById(`bet${amount}Btn`).classList.add('active');
        updateUI();
    }

    async function spin() {
        if (isSpinning || (credits < currentBet && freeSpins === 0)) {
            if (credits < currentBet && freeSpins === 0) {
                setMessage("Not enough credits!", 'lose');
            }
            return;
        }

        isSpinning = true;
        spinBtn.disabled = true;
        betButtons.forEach(btn => btn.disabled = true);
        setMessage("Spinning...", null);
        lastWin = 0;
        updateUI();

        // Deduct bet if not a free spin
        if (freeSpins === 0) {
            credits -= currentBet;
        } else {
            freeSpins--;
        }
        updateUI();

        spinSound.currentTime = 0;
        spinSound.play();

        const resultSymbols = [];
        const reelElements = [];
        for (let i = 0; i < REEL_COUNT; i++) {
            reelElements.push(document.getElementById(`reel-${i}`));
        }

        // Generate the results for all reels immediately
        for (let i = 0; i < REEL_COUNT; i++) {
            const reelResult = [];
            for (let j = 0; j < VISIBLE_SYMBOLS_PER_REEL; j++) {
                reelResult.push(WEIGHTED_SYMBOLS[Math.floor(Math.random() * WEIGHTED_SYMBOLS.length)]);
            }
            resultSymbols.push(reelResult);
        }

        // Simulate spinning animation and then stop reels sequentially
        for (let i = 0; i < REEL_COUNT; i++) {
            const reelDiv = reelElements[i];
            const reelColumn = document.getElementById(`reel-column-${i}`);
            
            // Generate a long strip of symbols for the spin animation
            let spinningContent = '';
            for (let j = 0; j < SYMBOLS.length * 10 + VISIBLE_SYMBOLS_PER_REEL; j++) { // Many symbols for long scroll
                spinningContent += `<div class="symbol">${WEIGHTED_SYMBOLS[Math.floor(Math.random() * WEIGHTED_SYMBOLS.length)]}</div>`;
            }
            // Append the final visible symbols to the end of the spinning strip
            resultSymbols[i].forEach(sym => {
                spinningContent += `<div class="symbol">${sym}</div>`;
            });

            reelDiv.innerHTML = spinningContent;
            
            // Set initial position (off-screen top)
            reelDiv.style.transition = 'none';
            reelDiv.style.transform = `translateY(-${(spinningContent.split('
