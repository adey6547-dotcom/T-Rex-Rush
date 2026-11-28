<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Rex Blaze: 3D Prehistoric Action</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Black+Ops+One&family=Rajdhani:wght@600;700&display=swap" rel="stylesheet">
    <style>
        * {
            user-select: none;
            -webkit-user-select: none;
            box-sizing: border-box;
        }
        body, html {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            background-color: #1a0b05;
            font-family: 'Rajdhani', sans-serif;
            touch-action: none;
        }
        #game-container {
            position: relative;
            width: 100vw;
            height: 100vh;
        }
        canvas {
            display: block;
            width: 100%;
            height: 100%;
        }
        .font-title {
            font-family: 'Black Ops One', cursive;
            letter-spacing: 0.05em;
        }
        /* Custom Arcade Button Styling */
        .arcade-btn {
            background: linear-gradient(180deg, #ff6b00 0%, #c83200 100%);
            border: 2px solid #ffb700;
            box-shadow: 0 6px 0 #7a1c00, 0 10px 20px rgba(0, 0, 0, 0.5);
            transition: transform 0.1s, box-shadow 0.1s, filter 0.15s;
        }
        .arcade-btn:hover {
            filter: brightness(1.12);
            transform: translateY(-2px);
            box-shadow: 0 8px 0 #7a1c00, 0 14px 24px rgba(255, 107, 0, 0.4);
        }
        .arcade-btn:active {
            transform: translateY(4px);
            box-shadow: 0 2px 0 #7a1c00, 0 4px 10px rgba(0, 0, 0, 0.5);
        }
        .arcade-btn-secondary {
            background: linear-gradient(180deg, #3b4252 0%, #242933 100%);
            border: 2px solid #6b7280;
            box-shadow: 0 4px 0 #111318, 0 8px 15px rgba(0, 0, 0, 0.4);
            transition: transform 0.1s, box-shadow 0.1s;
        }
        .arcade-btn-secondary:active {
            transform: translateY(3px);
            box-shadow: 0 1px 0 #111318;
        }
        .glass-panel {
            background: rgba(20, 12, 10, 0.78);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 140, 0, 0.3);
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.75);
        }
        @keyframes pulseGlow {
            0%, 100% { text-shadow: 0 0 15px rgba(255, 100, 0, 0.8), 0 0 30px rgba(255, 50, 0, 0.5); }
            50% { text-shadow: 0 0 25px rgba(255, 180, 0, 1), 0 0 45px rgba(255, 80, 0, 0.8); }
        }
        .title-glow {
            animation: pulseGlow 2.5s infinite ease-in-out;
        }
        .damage-flash {
            animation: flashRed 0.35s ease-out;
        }
        @keyframes flashRed {
            0% { background-color: rgba(255, 20, 20, 0.45); }
            100% { background-color: rgba(255, 20, 20, 0); }
        }
    </style>
</head>
<body>

<div id="game-container">
    <!-- Damage / Powerup Screen Overlay -->
    <div id="screen-fx" class="pointer-events-none fixed inset-0 z-10 transition-colors duration-300"></div>

    <!-- HUD (Heads-Up Display) -->
    <div id="hud" class="hidden fixed inset-0 pointer-events-none z-20 flex flex-col justify-between p-4 sm:p-6">
        <!-- Top Bar -->
        <div class="flex flex-wrap items-start justify-between gap-3">
            <!-- Health & Energy Bars -->
            <div class="glass-panel rounded-xl p-3 sm:p-4 w-56 sm:w-72 pointer-events-auto">
                <div class="flex justify-between items-center mb-1">
                    <span class="text-xs sm:text-sm font-bold uppercase tracking-wider text-amber-300">Rex Integrity</span>
                    <span id="hp-text" class="text-xs sm:text-sm font-bold text-white">100%</span>
                </div>
                <div class="w-full h-3 bg-gray-900 rounded-full overflow-hidden border border-gray-700 mb-2.5">
                    <div id="hp-bar" class="h-full bg-gradient-to-r from-red-600 via-orange-500 to-emerald-400 transition-all duration-200" style="width: 100%;"></div>
                </div>

                <!-- Fire Breath / Roar Charge -->
                <div class="flex justify-between items-center mb-1">
                    <span class="text-xs sm:text-sm font-bold uppercase tracking-wider text-orange-400">Fire Charge [F / Click]</span>
                    <span id="ammo-text" class="text-xs sm:text-sm font-bold text-orange-200">READY</span>
                </div>
                <div class="w-full h-2.5 bg-gray-900 rounded-full overflow-hidden border border-gray-700">
                    <div id="charge-bar" class="h-full bg-gradient-to-r from-amber-500 to-yellow-300 transition-all duration-100" style="width: 100%;"></div>
                </div>

                <!-- Active Powerups Badges -->
                <div id="active-buffs" class="flex flex-wrap gap-1.5 mt-2.5 empty:hidden"></div>
            </div>

            <!-- Score & Controls -->
            <div class="flex items-start gap-2 sm:gap-3">
                <div class="glass-panel rounded-xl px-4 py-2.5 sm:px-5 sm:py-3 text-right">
                    <div class="text-xs uppercase tracking-widest text-amber-400/80 font-bold">High Score: <span id="hud-highscore" class="text-white">0</span></div>
                    <div id="hud-score" class="font-title text-2xl sm:text-4xl text-white tracking-wider">00000</div>
                    <div class="flex items-center justify-end gap-2 mt-0.5">
                        <span id="combo-badge" class="hidden text-xs font-bold px-2 py-0.5 rounded bg-orange-600 text-white">x2 COMBO</span>
                        <span id="speed-badge" class="text-xs font-bold text-amber-300">1.0x SPD</span>
                    </div>
                </div>

                <div class="flex flex-col gap-2 pointer-events-auto">
                    <button id="btn-pause" aria-label="Pause Game" class="arcade-btn-secondary p-2.5 sm:p-3 rounded-xl text-white hover:text-amber-300">
                        <svg class="w-5 h-5 sm:w-6 sm:h-6" fill="currentColor" viewBox="0 0 24 24"><path d="M6 19h4V5H6v14zm8-14v14h4V5h-4z"/></svg>
                    </button>
                    <button id="btn-mute" aria-label="Toggle Sound" class="arcade-btn-secondary p-2.5 sm:p-3 rounded-xl text-white hover:text-amber-300">
                        <svg id="icon-sound-on" class="w-5 h-5 sm:w-6 sm:h-6" fill="currentColor" viewBox="0 0 24 24"><path d="M3 9v6h4l5 5V4L7 9H3zm13.5 3c0-1.77-1.02-3.29-2.5-4.03v8.05c1.48-.73 2.5-2.25 2.5-4.02zM14 3.23v2.06c2.89.86 5 3.54 5 6.71s-2.11 5.85-5 6.71v2.06c4.01-.91 7-4.49 7-8.77s-2.99-7.86-7-8.77z"/></svg>
                        <svg id="icon-sound-off" class="hidden w-5 h-5 sm:w-6 sm:h-6 text-red-400" fill="currentColor" viewBox="0 0 24 24"><path d="M16.5 12c0-1.77-1.02-3.29-2.5-4.03v2.21l2.45 2.45c.03-.2.05-.41.05-.63zm2.5 0c0 .94-.2 1.82-.54 2.64l1.51 1.51C20.63 14.91 21 13.5 21 12c0-4.28-2.99-7.86-7-8.77v2.06c2.89.86 5 3.54 5 6.71zM4.27 3L3 4.27 7.73 9H3v6h4l5 5v-6.73l4.25 4.25c-.67.52-1.42.93-2.25 1.18v2.06c1.38-.31 2.63-.95 3.69-1.81L19.73 21 21 19.73l-9-9L4.27 3zM12 4L9.91 6.09 12 8.18V4z"/></svg>
                    </button>
                </div>
            </div>
        </div>

        <!-- Bottom Touch Action Controls (Visible on touch/mobile or quick-click) -->
        <div class="flex justify-between items-end pb-2 sm:pb-4 pointer-events-none">
            <!-- Left Side: D-Pad / Lane & Jump/Duck -->
            <div class="flex gap-2 pointer-events-auto md:opacity-70 hover:opacity-100 transition-opacity">
                <button id="touch-left" class="arcade-btn-secondary w-12 h-12 sm:w-14 sm:h-14 rounded-2xl flex items-center justify-center text-white active:scale-95" title="Move Left (A / Left)">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="3" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>
                </button>
                <div class="flex flex-col gap-2">
                    <button id="touch-jump" class="arcade-btn-secondary w-12 h-12 sm:w-14 sm:h-14 rounded-2xl flex items-center justify-center text-amber-300 active:scale-95" title="Jump (W / Up / Space)">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="3" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 15l7-7 7 7"/></svg>
                    </button>
                    <button id="touch-duck" class="arcade-btn-secondary w-12 h-12 sm:w-14 sm:h-14 rounded-2xl flex items-center justify-center text-cyan-300 active:scale-95" title="Duck / Slide (S / Down)">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="3" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                    </button>
                </div>
                <button id="touch-right" class="arcade-btn-secondary w-12 h-12 sm:w-14 sm:h-14 rounded-2xl flex items-center justify-center text-white active:scale-95" title="Move Right (D / Right)">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="3" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
                </button>
            </div>

            <!-- Right Side: Fireball & Roar Shockwave -->
            <div class="flex gap-3 pointer-events-auto">
                <button id="touch-roar" class="arcade-btn-secondary px-4 py-3 sm:px-5 sm:py-4 rounded-2xl flex flex-col items-center justify-center text-amber-300 border-amber-500/60" title="Sonic Roar Shockwave (E / Shift)">
                    <span class="font-title text-sm sm:text-base">ROAR</span>
                    <span class="text-[10px] text-gray-300 uppercase">[E]</span>
                </button>
                <button id="touch-fire" class="arcade-btn px-5 py-3 sm:px-6 sm:py-4 rounded-2xl flex flex-col items-center justify-center text-white" title="Shoot Fireball (F / Enter)">
                    <span class="font-title text-base sm:text-lg">FIREBALL</span>
                    <span class="text-[10px] text-amber-200 uppercase">[F / TAP]</span>
                </button>
            </div>
        </div>
    </div>

    <!-- START SCREEN OVERLAY -->
    <div id="start-screen" class="fixed inset-0 z-30 flex items-center justify-center p-4 bg-black/55 backdrop-blur-sm">
        <div class="glass-panel rounded-3xl max-w-lg w-full p-6 sm:p-8 text-center border-2 border-orange-500/50">
            <div class="inline-block px-3 py-1 rounded-full bg-orange-600/30 border border-orange-400/50 text-orange-300 text-xs font-bold uppercase tracking-widest mb-3">
                Volcanic Badlands Edition
            </div>
            <h1 class="font-title text-4xl sm:text-6xl text-transparent bg-clip-text bg-gradient-to-b from-yellow-300 via-orange-500 to-red-600 title-glow mb-2">
                REX BLAZE
            </h1>
            <p class="text-gray-300 text-sm sm:text-base mb-6">
                Sprint across molten canyons, dodge deadly pterodactyls, and incinerate boulders with volcanic fire breath!
            </p>

            <!-- Controls Quick Guide -->
            <div class="grid grid-cols-2 gap-2.5 text-left bg-black/40 rounded-2xl p-4 mb-6 border border-white/10 text-xs sm:text-sm">
                <div class="flex items-center gap-2">
                    <span class="px-2 py-1 rounded bg-gray-800 border border-gray-600 text-amber-300 font-bold">A / D</span>
                    <span class="text-gray-300">Switch Lanes (or Swipe)</span>
                </div>
                <div class="flex items-center gap-2">
                    <span class="px-2 py-1 rounded bg-gray-800 border border-gray-600 text-amber-300 font-bold">W / SPACE</span>
                    <span class="text-gray-300">Jump Lava & Cacti</span>
                </div>
                <div class="flex items-center gap-2">
                    <span class="px-2 py-1 rounded bg-gray-800 border border-gray-600 text-cyan-300 font-bold">S / DOWN</span>
                    <span class="text-gray-300">Duck Pterodactyls</span>
                </div>
                <div class="flex items-center gap-2">
                    <span class="px-2 py-1 rounded bg-gray-800 border border-gray-600 text-orange-400 font-bold">F / E</span>
                    <span class="text-gray-300">Fireball & Roar Blast</span>
                </div>
            </div>

            <!-- Power-ups Legend -->
            <div class="flex justify-center gap-4 mb-7 text-xs font-bold">
                <span class="flex items-center gap-1.5 text-cyan-300"><span class="w-3 h-3 rounded-full bg-cyan-400 inline-block shadow-[0_0_8px_#22d3ee]"></span> Magma Shield</span>
                <span class="flex items-center gap-1.5 text-yellow-300"><span class="w-3 h-3 rounded-full bg-yellow-400 inline-block shadow-[0_0_8px_#facc15]"></span> Hyper Dash</span>
                <span class="flex items-center gap-1.5 text-orange-400"><span class="w-3 h-3 rounded-full bg-orange-500 inline-block shadow-[0_0_8px_#f97316]"></span> Inferno Breath</span>
            </div>

            <button id="btn-start" class="arcade-btn w-full py-4 rounded-2xl font-title text-xl sm:text-2xl text-white tracking-wider uppercase cursor-pointer">
                UNLEASH THE REX
            </button>
            <p class="text-xs text-gray-400 mt-3">Drag mouse on screen anytime to orbit camera angle</p>
        </div>
    </div>

    <!-- PAUSE SCREEN OVERLAY -->
    <div id="pause-screen" class="hidden fixed inset-0 z-30 flex items-center justify-center p-4 bg-black/65 backdrop-blur-sm">
        <div class="glass-panel rounded-3xl max-w-sm w-full p-7 text-center">
            <h2 class="font-title text-3xl sm:text-4xl text-amber-400 mb-2">GAME PAUSED</h2>
            <p class="text-gray-300 text-sm mb-6">Catch your breath before the eruption intensifies.</p>
            <div class="flex flex-col gap-3">
                <button id="btn-resume" class="arcade-btn w-full py-3.5 rounded-xl font-title text-lg text-white">RESUME RUN</button>
                <button id="btn-restart-pause" class="arcade-btn-secondary w-full py-3 rounded-xl font-bold text-gray-200">RESTART</button>
            </div>
        </div>
    </div>

    <!-- GAME OVER SCREEN OVERLAY -->
    <div id="gameover-screen" class="hidden fixed inset-0 z-30 flex items-center justify-center p-4 bg-black/75 backdrop-blur-md">
        <div class="glass-panel rounded-3xl max-w-md w-full p-6 sm:p-8 text-center border-2 border-red-500/50">
            <div id="new-record-badge" class="hidden inline-block px-3 py-1 rounded-full bg-yellow-500/20 border border-yellow-400 text-yellow-300 text-xs font-bold uppercase tracking-widest mb-2 animate-bounce">
                New Prehistoric Record!
            </div>
            <h2 class="font-title text-4xl sm:text-5xl text-red-500 mb-1">EXTINCT!</h2>
            <p id="death-reason" class="text-gray-300 text-sm mb-6">Crushed by a volcanic boulder</p>

            <div class="grid grid-cols-3 gap-2 bg-black/50 rounded-2xl p-4 mb-6 border border-white/10">
                <div>
                    <div class="text-[11px] uppercase text-gray-400 font-bold">Score</div>
                    <div id="final-score" class="font-title text-xl sm:text-2xl text-white">0</div>
                </div>
                <div>
                    <div class="text-[11px] uppercase text-gray-400 font-bold">Best</div>
                    <div id="final-highscore" class="font-title text-xl sm:text-2xl text-amber-400">0</div>
                </div>
                <div>
                    <div class="text-[11px] uppercase text-gray-400 font-bold">Smashed</div>
                    <div id="final-kills" class="font-title text-xl sm:text-2xl text-orange-400">0</div>
                </div>
            </div>

            <button id="btn-restart" class="arcade-btn w-full py-4 rounded-2xl font-title text-xl text-white tracking-wider uppercase cursor-pointer">
                RUN AGAIN
            </button>
        </div>
    </div>
</div>

<script>
/**
 * REX BLAZE: 3D Prehistoric Action Game
 * Built with Three.js & Web Audio API
 */

// ==========================================
// 1. WEB AUDIO SYNTHESIZER (No external assets)
// ==========================================
class SoundEngine {
    constructor() {
        this.ctx = null;
        this.muted = false;
    }

    init() {
        if (!this.ctx) {
            const AudioCtx = window.AudioContext || window.webkitAudioContext;
            this.ctx = new AudioCtx();
        }
        if (this.ctx.state === 'suspended') {
            this.ctx.resume();
        }
    }

    toggleMute() {
        this.muted = !this.muted;
        return this.muted;
    }

    playJump() {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(160, now);
        osc.frequency.exponentialRampToValueAtTime(520, now + 0.18);

        gain.gain.setValueAtTime(0.25, now);
        gain.gain.exponentialRampToValueAtTime(0.01, now + 0.2);

        osc.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.21);
    }

    playDuck() {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(340, now);
        osc.frequency.exponentialRampToValueAtTime(110, now + 0.14);

        gain.gain.setValueAtTime(0.2, now);
        gain.gain.exponentialRampToValueAtTime(0.01, now + 0.15);

        osc.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.16);
    }

    playFireball() {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        // White noise burst + low punch
        const bufferSize = this.ctx.sampleRate * 0.28;
        const buffer = this.ctx.createBuffer(1, bufferSize, this.ctx.sampleRate);
        const data = buffer.getChannelData(0);
        for (let i = 0; i < bufferSize; i++) {
            data[i] = (Math.random() * 2 - 1) * Math.exp(-i / (this.ctx.sampleRate * 0.09));
        }
        const noise = this.ctx.createBufferSource();
        noise.buffer = buffer;

        const filter = this.ctx.createBiquadFilter();
        filter.type = 'bandpass';
        filter.frequency.setValueAtTime(900, now);
        filter.frequency.exponentialRampToValueAtTime(220, now + 0.28);

        const gain = this.ctx.createGain();
        gain.gain.setValueAtTime(0.45, now);
        gain.gain.exponentialRampToValueAtTime(0.01, now + 0.28);

        noise.connect(filter);
        filter.connect(gain);
        gain.connect(this.ctx.destination);
        noise.start(now);
    }

    playRoar() {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        // Deep sawtooth growl
        const osc1 = this.ctx.createOscillator();
        const osc2 = this.ctx.createOscillator();
        const gain = this.ctx.createGain();

        osc1.type = 'sawtooth';
        osc2.type = 'square';

        osc1.frequency.setValueAtTime(135, now);
        osc1.frequency.linearRampToValueAtTime(95, now + 0.2);
        osc1.frequency.exponentialRampToValueAtTime(48, now + 0.65);

        osc2.frequency.setValueAtTime(138, now);
        osc2.frequency.exponentialRampToValueAtTime(45, now + 0.65);

        const filter = this.ctx.createBiquadFilter();
        filter.type = 'lowpass';
        filter.frequency.setValueAtTime(650, now);
        filter.frequency.exponentialRampToValueAtTime(180, now + 0.65);

        gain.gain.setValueAtTime(0.35, now);
        gain.gain.exponentialRampToValueAtTime(0.01, now + 0.68);

        osc1.connect(filter);
        osc2.connect(filter);
        filter.connect(gain);
        gain.connect(this.ctx.destination);

        osc1.start(now);
        osc2.start(now);
        osc1.stop(now + 0.7);
        osc2.stop(now + 0.7);
    }

    playExplosion() {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        const bufferSize = this.ctx.sampleRate * 0.4;
        const buffer = this.ctx.createBuffer(1, bufferSize, this.ctx.sampleRate);
        const data = buffer.getChannelData(0);
        for (let i = 0; i < bufferSize; i++) {
            data[i] = (Math.random() * 2 - 1) * Math.exp(-i / (this.ctx.sampleRate * 0.12));
        }
        const noise = this.ctx.createBufferSource();
        noise.buffer = buffer;

        const filter = this.ctx.createBiquadFilter();
        filter.type = 'lowpass';
        filter.frequency.setValueAtTime(420, now);
        filter.frequency.exponentialRampToValueAtTime(60, now + 0.4);

        const gain = this.ctx.createGain();
        gain.gain.setValueAtTime(0.55, now);
        gain.gain.exponentialRampToValueAtTime(0.01, now + 0.4);

        noise.connect(filter);
        filter.connect(gain);
        gain.connect(this.ctx.destination);
        noise.start(now);
    }

    playPowerup() {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        const notes = [440, 554.37, 659.25, 880];
        notes.forEach((freq, idx) => {
            const osc = this.ctx.createOscillator();
            const gain = this.ctx.createGain();
            osc.type = 'sine';
            osc.frequency.setValueAtTime(freq, now + idx * 0.06);
            gain.gain.setValueAtTime(0.22, now + idx * 0.06);
            gain.gain.exponentialRampToValueAtTime(0.01, now + idx * 0.06 + 0.18);
            osc.connect(gain);
            gain.connect(this.ctx.destination);
            osc.start(now + idx * 0.06);
            osc.stop(now + idx * 0.06 + 0.19);
        });
    }

    playHit() {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = 'sawtooth';
        osc.frequency.setValueAtTime(140, now);
        osc.frequency.exponentialRampToValueAtTime(38, now + 0.3);

        gain.gain.setValueAtTime(0.45, now);
        gain.gain.exponentialRampToValueAtTime(0.01, now + 0.32);

        osc.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.33);
    }
}

// ==========================================
// 2. GAME CONFIGURATION & STATE
// ==========================================
const CONFIG = {
    LANE_WIDTH: 3.4,
    LANES: [-3.4, 0, 3.4],
    GRAVITY: -46,
    JUMP_FORCE: 18.2,
    BASE_SPEED: 26,
    MAX_SPEED: 62,
    FIRE_COOLDOWN: 0.45,
    ROAR_COOLDOWN: 4.5
};

const state = {
    status: 'START', // START, PLAYING, PAUSED, GAMEOVER
    score: 0,
    highScore: parseInt(localStorage.getItem('rexBlazeHighScore') || '0', 10),
    kills: 0,
    combo: 1,
    comboTimer: 0,
    speed: CONFIG.BASE_SPEED,
    distance: 0,
    hp: 100,
    maxHp: 100,
    // Player physics
    currentLane: 1, // 0: Left, 1: Center, 2: Right
    targetX: 0,
    playerY: 0,
    velocityY: 0,
    isGrounded: true,
    isDucking: false,
    duckTimer: 0,
    // Abilities & Powerups
    fireCooldown: 0,
    roarCooldown: 0,
    shieldTimer: 0,
    boostTimer: 0,
    fireBreathTimer: 0,
    // Camera orbit & shake
    camYaw: 0,
    camPitch: 0.28,
    shakeIntensity: 0
};

const sound = new SoundEngine();

// ==========================================
// 3. THREE.JS SCENE, LIGHTING & ENVIRONMENT
// ==========================================
const container = document.getElementById('game-container');
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x2a1008);
scene.fog = new THREE.FogExp2(0x2a1008, 0.0115);

const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 220);
camera.position.set(0, 6.2, 11.5);

const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.15;
container.appendChild(renderer.domElement);

// Dynamic Lighting
const hemiLight = new THREE.HemisphereLight(0xffb870, 0x3b150a, 0.85);
scene.add(hemiLight);

const dirLight = new THREE.DirectionalLight(0xffd29d, 1.5);
dirLight.position.set(18, 32, 16);
dirLight.castShadow = true;
dirLight.shadow.mapSize.width = 1024;
dirLight.shadow.mapSize.height = 1024;
dirLight.shadow.camera.near = 2;
dirLight.shadow.camera.far = 90;
const d = 24;
dirLight.shadow.camera.left = -d;
dirLight.shadow.camera.right = d;
dirLight.shadow.camera.top = d;
dirLight.shadow.camera.bottom = -d;
scene.add(dirLight);

// Molten Under-glow Point Light following Dino
const lavaGlowLight = new THREE.PointLight(0xff4500, 1.4, 22);
lavaGlowLight.position.set(0, 2, 0);
scene.add(lavaGlowLight);

// Prehistoric Sun Disc in Sky
const sunGeo = new THREE.CircleGeometry(18, 32);
const sunMat = new THREE.MeshBasicMaterial({ color: 0xff6a00, fog: false });
const sunMesh = new THREE.Mesh(sunGeo, sunMat);
sunMesh.position.set(0, 26, -135);
scene.add(sunMesh);

// Ground Track & Side Lava Rivers
const trackGroup = new THREE.Group();
scene.add(trackGroup);

const roadGeo = new THREE.PlaneGeometry(13.5, 260, 12, 40);
// Subtle vertex displacement for rugged canyon floor
const posAttr = roadGeo.attributes.position;
for (let i = 0; i < posAttr.count; i++) {
    const x = posAttr.getX(i);
    if (Math.abs(x) > 5.5) {
        posAttr.setZ(i, (Math.random() - 0.5) * 0.45);
    }
}
roadGeo.computeVertexNormals();
const roadMat = new THREE.MeshStandardMaterial({
    color: 0x5c3624,
    roughness: 0.88,
    metalness: 0.08,
    flatShading: true
});
const roadMesh = new THREE.Mesh(roadGeo, roadMat);
roadMesh.rotation.x = -Math.PI / 2;
roadMesh.position.z = -90;
roadMesh.receiveShadow = true;
trackGroup.add(roadMesh);

// Lane Dividers (Subtle Scorched Stone Strips)
const laneStripMat = new THREE.MeshStandardMaterial({ color: 0x3d2216, roughness: 0.9 });
[-1.7, 1.7].forEach(xPos => {
    const strip = new THREE.Mesh(new THREE.PlaneGeometry(0.22, 260), laneStripMat);
    strip.rotation.x = -Math.PI / 2;
    strip.position.set(xPos, 0.02, -90);
    strip.receiveShadow = true;
    trackGroup.add(strip);
});

// Glowing Magma Rivers flanking the canyon track
const lavaMat = new THREE.MeshBasicMaterial({ color: 0xff3b00 });
[-18, 18].forEach(xPos => {
    const lavaRiver = new THREE.Mesh(new THREE.PlaneGeometry(22, 260), lavaMat);
    lavaRiver.rotation.x = -Math.PI / 2;
    lavaRiver.position.set(xPos, -0.35, -90);
    trackGroup.add(lavaRiver);
});

// Scrolling Scenery Props (Volcanic Mesas, Spires, Bones)
const sceneryObjects = [];
const mesaMat = new THREE.MeshStandardMaterial({ color: 0x3b1d14, roughness: 0.9, flatShading: true });
const crystalMat = new THREE.MeshStandardMaterial({ color: 0xff5500, emissive: 0xaa2200, emissiveIntensity: 0.6, flatShading: true });

function spawnSceneryProp(zPos) {
    const side = Math.random() > 0.5 ? 1 : -1;
    const xPos = side * (9.5 + Math.random() * 16);
    const group = new THREE.Group();

    const height = 4 + Math.random() * 14;
    const radius = 2 + Math.random() * 4;
    const rockGeo = new THREE.ConeGeometry(radius, height, 6);
    const rock = new THREE.Mesh(rockGeo, mesaMat);
    rock.position.y = height * 0.45;
    rock.rotation.y = Math.random() * Math.PI;
    rock.castShadow = true;
    rock.receiveShadow = true;
    group.add(rock);

    // Occasional glowing magma crystal
    if (Math.random() > 0.55) {
        const crys = new THREE.Mesh(new THREE.OctahedronGeometry(0.9, 0), crystalMat);
        crys.position.set(-side * (radius * 0.6), 1.1, 0.5);
        group.add(crys);
    }

    group.position.set(xPos, -0.3, zPos);
    scene.add(group);
    sceneryObjects.push(group);
}

for (let z = 10; z > -180; z -= 11) {
    spawnSceneryProp(z);
    spawnSceneryProp(z - 5);
}

// ==========================================
// 4. DETAILED ARTICULATED 3D T-REX CHARACTER
// ==========================================
class DinoCharacter {
    constructor() {
        this.root = new THREE.Group();
        this.bodyGroup = new THREE.Group();
        this.root.add(this.bodyGroup);

        // Materials
        const skinMain = new THREE.MeshStandardMaterial({ color: 0x2e7d32, roughness: 0.6, flatShading: true });
        const skinBelly = new THREE.MeshStandardMaterial({ color: 0xaed581, roughness: 0.7, flatShading: true });
        const spikeMat = new THREE.MeshStandardMaterial({ color: 0xff6f00, emissive: 0x551100, roughness: 0.4, flatShading: true });
        const eyeMat = new THREE.MeshBasicMaterial({ color: 0xffeb3b });
        const pupilMat = new THREE.MeshBasicMaterial({ color: 0x111111 });
        const toothMat = new THREE.MeshBasicMaterial({ color: 0xffffff });

        // Torso
        const torsoGeo = new THREE.BoxGeometry(1.35, 1.45, 2.2);
        this.torso = new THREE.Mesh(torsoGeo, skinMain);
        this.torso.position.set(0, 1.75, 0);
        this.torso.rotation.x = -0.15;
        this.torso.castShadow = true;
        this.bodyGroup.add(this.torso);

        // Belly Plate
        const belly = new THREE.Mesh(new THREE.BoxGeometry(1.1, 1.1, 1.9), skinBelly);
        belly.position.set(0, -0.22, 0.05);
        this.torso.add(belly);

        // Dorsal Volcanic Spikes along back
        for (let i = 0; i < 4; i++) {
            const spike = new THREE.Mesh(new THREE.ConeGeometry(0.18, 0.55, 4), spikeMat);
            spike.position.set(0, 0.85, -0.7 + i * 0.48);
            spike.rotation.x = -0.3;
            this.torso.add(spike);
        }

        // Neck & Head Group
        this.headGroup = new THREE.Group();
        this.headGroup.position.set(0, 2.55, -1.05);
        this.bodyGroup.add(this.headGroup);

        // Upper Skull
        const skull = new THREE.Mesh(new THREE.BoxGeometry(1.15, 0.85, 1.55), skinMain);
        skull.position.set(0, 0.25, -0.45);
        skull.castShadow = true;
        this.headGroup.add(skull);

        // Snout Ridge & Nostrils
        const snout = new THREE.Mesh(new THREE.BoxGeometry(0.95, 0.65, 0.8), skinMain);
        snout.position.set(0, 0.2, -1.25);
        snout.castShadow = true;
        this.headGroup.add(snout);

        // Glowing Eyes
        [-0.59, 0.59].forEach(xSide => {
            const eye = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.22, 0.26), eyeMat);
            eye.position.set(xSide, 0.38, -0.55);
            this.headGroup.add(eye);

            const pupil = new THREE.Mesh(new THREE.BoxGeometry(0.12, 0.14, 0.08), pupilMat);
            pupil.position.set(xSide, 0.38, -0.58);
            this.headGroup.add(pupil);
        });

        // Upper Teeth
        for (let t = -0.35; t <= 0.35; t += 0.35) {
            const tooth = new THREE.Mesh(new THREE.ConeGeometry(0.07, 0.22, 4), toothMat);
            tooth.rotation.x = Math.PI;
            tooth.position.set(t, -0.15, -1.35);
            this.headGroup.add(tooth);
        }

        // Articulated Lower Jaw (opens when roaring/shooting)
        this.jawGroup = new THREE.Group();
        this.jawGroup.position.set(0, -0.12, -0.2);
        this.headGroup.add(this.jawGroup);

        const jaw = new THREE.Mesh(new THREE.BoxGeometry(0.85, 0.32, 1.3), skinBelly);
        jaw.position.set(0, -0.12, -0.65);
        this.jawGroup.add(jaw);

        // Articulated Tail
        this.tailGroup = new THREE.Group();
        this.tailGroup.position.set(0, 1.8, 1.05);
        this.bodyGroup.add(this.tailGroup);

        const tail1 = new THREE.Mesh(new THREE.BoxGeometry(0.95, 0.95, 1.4), skinMain);
        tail1.position.set(0, 0, 0.65);
        tail1.rotation.x = 0.12;
        tail1.castShadow = true;
        this.tailGroup.add(tail1);

        this.tailTip = new THREE.Mesh(new THREE.ConeGeometry(0.48, 1.8, 5), skinMain);
        this.tailTip.rotation.x = Math.PI / 2 + 0.15;
        this.tailTip.position.set(0, 0.15, 2.0);
        this.tailTip.castShadow = true;
        this.tailGroup.add(this.tailTip);

        // Tiny T-Rex Arms
        [-0.75, 0.75].forEach(xSide => {
            const arm = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.24, 0.65), skinBelly);
            arm.position.set(xSide, 1.55, -0.85);
            arm.rotation.x = 0.45;
            this.bodyGroup.add(arm);
        });

        // Muscular Legs
        this.leftLeg = this.createLeg(skinMain, skinBelly);
        this.leftLeg.position.set(-0.62, 1.25, 0.15);
        this.root.add(this.leftLeg);

        this.rightLeg = this.createLeg(skinMain, skinBelly);
        this.rightLeg.position.set(0.62, 1.25, 0.15);
        this.root.add(this.rightLeg);

        // Energy Shield Bubble (Hidden until Shield Powerup active)
        const shieldGeo = new THREE.SphereGeometry(2.35, 20, 16);
        const shieldMat = new THREE.MeshBasicMaterial({
            color: 0x00e5ff,
            transparent: true,
            opacity: 0.28,
            wireframe: true
        });
        this.shieldMesh = new THREE.Mesh(shieldGeo, shieldMat);
        this.shieldMesh.position.set(0, 1.8, -0.2);
        this.shieldMesh.visible = false;
        this.root.add(this.shieldMesh);

        // Sonic Roar Shockwave Ring
        const roarGeo = new THREE.RingGeometry(0.6, 1.2, 24);
        const roarMat = new THREE.MeshBasicMaterial({
            color: 0xffaa00,
            side: THREE.DoubleSide,
            transparent: true,
            opacity: 0.85
        });
        this.roarRing = new THREE.Mesh(roarGeo, roarMat);
        this.roarRing.position.set(0, 1.8, -1.8);
        this.roarRing.visible = false;
        this.root.add(this.roarRing);
        this.roarAnimProgress = 0;

        this.jawOpenTimer = 0;
        scene.add(this.root);
    }

    createLeg(skinMain, skinBelly) {
        const legGroup = new THREE.Group();
        const thigh = new THREE.Mesh(new THREE.BoxGeometry(0.48, 0.85, 0.68), skinMain);
        thigh.position.set(0, -0.3, 0);
        thigh.castShadow = true;
        legGroup.add(thigh);

        const shin = new THREE.Mesh(new THREE.BoxGeometry(0.34, 0.7, 0.4), skinBelly);
        shin.position.set(0, -0.85, 0.12);
        shin.castShadow = true;
        legGroup.add(shin);

        const foot = new THREE.Mesh(new THREE.BoxGeometry(0.48, 0.24, 0.78), skinMain);
        foot.position.set(0, -1.15, -0.08);
        foot.castShadow = true;
        legGroup.add(foot);

        return legGroup;
    }

    triggerRoarVisual() {
        this.jawOpenTimer = 0.55;
        this.roarRing.visible = true;
        this.roarAnimProgress = 0.01;
    }

    triggerFireVisual() {
        this.jawOpenTimer = 0.35;
    }

    update(dt, time, speedRatio) {
        // Horizontal lane lerp
        this.root.position.x = THREE.MathUtils.lerp(this.root.position.x, state.targetX, Math.min(1, dt * 14));
        this.root.position.y = state.playerY;

        // Slight banking tilt when switching lanes
        const tilt = (this.root.position.x - state.targetX) * 0.14;
        this.root.rotation.z = tilt;

        // Ducking / Sliding Pose
        if (state.isDucking) {
            this.bodyGroup.scale.y = THREE.MathUtils.lerp(this.bodyGroup.scale.y, 0.52, dt * 18);
            this.bodyGroup.position.y = THREE.MathUtils.lerp(this.bodyGroup.position.y, -0.55, dt * 18);
            this.headGroup.rotation.x = 0.35;
        } else {
            this.bodyGroup.scale.y = THREE.MathUtils.lerp(this.bodyGroup.scale.y, 1.0, dt * 15);
            this.bodyGroup.position.y = THREE.MathUtils.lerp(this.bodyGroup.position.y, 0, dt * 15);
            this.headGroup.rotation.x = 0;
        }

        // Running Leg & Body Bob Animation
        if (state.isGrounded && state.status === 'PLAYING') {
            const runCycle = time * (11 + speedRatio * 5);
            this.leftLeg.rotation.x = Math.sin(runCycle) * 0.75;
            this.rightLeg.rotation.x = Math.sin(runCycle + Math.PI) * 0.75;
            this.bodyGroup.position.y += Math.abs(Math.cos(runCycle)) * 0.14;
            this.tailGroup.rotation.y = Math.sin(runCycle * 0.5) * 0.25;
        } else if (!state.isGrounded) {
            // Jump pose
            this.leftLeg.rotation.x = 0.45;
            this.rightLeg.rotation.x = -0.35;
        }

        // Jaw Roar / Fire Animation
        if (this.jawOpenTimer > 0) {
            this.jawOpenTimer -= dt;
            this.jawGroup.rotation.x = 0.52;
        } else {
            this.jawGroup.rotation.x = THREE.MathUtils.lerp(this.jawGroup.rotation.x, 0.05, dt * 12);
        }

        // Roar Shockwave Expansion
        if (this.roarAnimProgress > 0) {
            this.roarAnimProgress += dt * 2.6;
            const s = 1 + this.roarAnimProgress * 12;
            this.roarRing.scale.set(s, s, 1);
            this.roarRing.position.z = -1.8 - this.roarAnimProgress * 18;
            this.roarRing.material.opacity = Math.max(0, 1 - this.roarAnimProgress);
            if (this.roarAnimProgress >= 1) {
                this.roarAnimProgress = 0;
                this.roarRing.visible = false;
            }
        }

        // Shield Bubble Pulse
        this.shieldMesh.visible = state.shieldTimer > 0;
        if (this.shieldMesh.visible) {
            this.shieldMesh.rotation.y += dt * 2;
            this.shieldMesh.material.opacity = state.shieldTimer < 2 ? (0.15 + Math.sin(time * 18) * 0.15) : 0.28;
        }
    }
}

const dino = new DinoCharacter();

// ==========================================
// 5. OBSTACLES, ENEMIES, PROJECTILES & PARTICLES
// ==========================================
const obstacles = [];
const projectiles = [];
const powerups = [];
const particles = [];

// Shared Geometries & Materials for Performance
const cactusMat = new THREE.MeshStandardMaterial({ color: 0x388e3c, roughness: 0.75, flatShading: true });
const boulderMat = new THREE.MeshStandardMaterial({ color: 0x4e342e, roughness: 0.9, flatShading: true });
const magmaBoulderMat = new THREE.MeshStandardMaterial({ color: 0x2b1109, emissive: 0xd84315, emissiveIntensity: 0.55, flatShading: true });
const lavaPitMat = new THREE.MeshBasicMaterial({ color: 0xff3d00 });
const pteroMat = new THREE.MeshStandardMaterial({ color: 0x8e24aa, roughness: 0.5, flatShading: true });
const pteroWingMat = new THREE.MeshStandardMaterial({ color: 0xba68c8, side: THREE.DoubleSide, flatShading: true });

function createObstacle(type, laneIndex, zPos) {
    const group = new THREE.Group();
    const xPos = CONFIG.LANES[laneIndex];
    let destructible = false;
    let heightType = 'GROUND'; // GROUND, LOW_PIT, HIGH_AIR
    let hp = 1;

    if (type === 'CACTUS') {
        // Cluster of spiky prehistoric cacti
        const main = new THREE.Mesh(new THREE.CylinderGeometry(0.42, 0.5, 2.3, 6), cactusMat);
        main.position.y = 1.15;
        main.castShadow = true;
        group.add(main);

        const armL = new THREE.Mesh(new THREE.CylinderGeometry(0.25, 0.28, 1.1, 5), cactusMat);
        armL.position.set(-0.55, 1.4, 0);
        armL.rotation.z = 0.5;
        group.add(armL);

        const armR = new THREE.Mesh(new THREE.CylinderGeometry(0.25, 0.28, 1.0, 5), cactusMat);
        armR.position.set(0.55, 1.1, 0);
        armR.rotation.z = -0.5;
        group.add(armR);

        destructible = true;
        heightType = 'GROUND';
    } else if (type === 'BOULDER') {
        // Destructible Cracked Magma Boulder
        const rock = new THREE.Mesh(new THREE.DodecahedronGeometry(1.35, 0), magmaBoulderMat);
        rock.position.y = 1.25;
        rock.castShadow = true;
        group.add(rock);
        destructible = true;
        heightType = 'GROUND';
    } else if (type === 'LAVAPIT') {
        // Wide Molten Fissure (Must Jump Over - Indestructible)
        const rim = new THREE.Mesh(new THREE.BoxGeometry(2.9, 0.18, 3.2), boulderMat);
        rim.position.y = 0.05;
        group.add(rim);

        const magma = new THREE.Mesh(new THREE.PlaneGeometry(2.4, 2.7), lavaPitMat);
        magma.rotation.x = -Math.PI / 2;
        magma.position.y = 0.16;
        group.add(magma);

        destructible = false;
        heightType = 'LOW_PIT';
    } else if (type === 'PTERODACTYL') {
        // Flying Swooping Pterodactyl (Duck under OR shoot down!)
        const body = new THREE.Mesh(new THREE.ConeGeometry(0.45, 1.8, 5), pteroMat);
        body.rotation.x = Math.PI / 2;
        body.castShadow = true;
        group.add(body);

        const beak = new THREE.Mesh(new THREE.ConeGeometry(0.22, 1.1, 4), new THREE.MeshStandardMaterial({ color: 0xffb300 }));
        beak.rotation.x = -Math.PI / 2;
        beak.position.set(0, 0.05, -1.25);
        group.add(beak);

        const wingGeo = new THREE.PlaneGeometry(1.7, 0.85);
        const leftWing = new THREE.Mesh(wingGeo, pteroWingMat);
        leftWing.position.set(-0.95, 0.1, 0);
        group.add(leftWing);

        const rightWing = new THREE.Mesh(wingGeo, pteroWingMat);
        rightWing.position.set(0.95, 0.1, 0);
        group.add(rightWing);

        group.userData.leftWing = leftWing;
        group.userData.rightWing = rightWing;
        group.position.y = 2.45; // High enough to duck under, low enough to hit standing T-Rex!
        destructible = true;
        heightType = 'HIGH_AIR';
    }

    group.position.set(xPos, group.position.y || 0, zPos);
    group.userData = {
        ...group.userData,
        type,
        lane: laneIndex,
        destructible,
        heightType,
        hp
    };

    scene.add(group);
    obstacles.push(group);
}

function createPowerup(laneIndex, zPos) {
    const types = ['SHIELD', 'BOOST', 'FIRE_BREATH'];
    const pType = types[Math.floor(Math.random() * types.length)];

    const colors = {
        SHIELD: 0x00e5ff,
        BOOST: 0xffea00,
        FIRE_BREATH: 0xff5722
    };

    const group = new THREE.Group();
    const core = new THREE.Mesh(
        new THREE.OctahedronGeometry(0.75, 0),
        new THREE.MeshStandardMaterial({
            color: colors[pType],
            emissive: colors[pType],
            emissiveIntensity: 0.7,
            roughness: 0.2
        })
    );
    core.castShadow = true;
    group.add(core);

    const ring = new THREE.Mesh(
        new THREE.TorusGeometry(1.05, 0.07, 8, 24),
        new THREE.MeshBasicMaterial({ color: 0xffffff })
    );
    group.add(ring);

    group.position.set(CONFIG.LANES[laneIndex], 1.5, zPos);
    group.userData = { type: pType, lane: laneIndex, ring };
    scene.add(group);
    powerups.push(group);
}

function shootFireball() {
    if (state.status !== 'PLAYING') return;
    if (state.fireCooldown > 0 && state.fireBreathTimer <= 0) return;

    sound.init();
    sound.playFireball();
    dino.triggerFireVisual();

    state.fireCooldown = state.fireBreathTimer > 0 ? 0.14 : CONFIG.FIRE_COOLDOWN;

    const lanesToShoot = state.fireBreathTimer > 0 ? [0, 1, 2] : [state.currentLane];

    lanesToShoot.forEach((laneIdx) => {
        const fbGroup = new THREE.Group();
        const ball = new THREE.Mesh(
            new THREE.SphereGeometry(0.55, 10, 10),
            new THREE.MeshBasicMaterial({ color: 0xffdd00 })
        );
        const aura = new THREE.Mesh(
            new THREE.SphereGeometry(0.82, 10, 10),
            new THREE.MeshBasicMaterial({ color: 0xff3d00, transparent: true, opacity: 0.55 })
        );
        fbGroup.add(ball);
        fbGroup.add(aura);

        const startX = state.fireBreathTimer > 0 ? CONFIG.LANES[laneIdx] : dino.root.position.x;
        fbGroup.position.set(startX, state.playerY + (state.isDucking ? 1.1 : 2.1), -1.8);
        fbGroup.userData = { velocityZ: -68 };
        scene.add(fbGroup);
        projectiles.push(fbGroup);
    });

    spawnParticles(dino.root.position.x, state.playerY + 2.0, -2.0, 0xff7700, 8, 6);
}

function triggerSonicRoar() {
    if (state.status !== 'PLAYING' || state.roarCooldown > 0) return;

    sound.init();
    sound.playRoar();
    dino.triggerRoarVisual();
    state.roarCooldown = CONFIG.ROAR_COOLDOWN;
    state.shakeIntensity = 0.45;

    // Destroy all destructible obstacles within 28 units ahead!
    for (let i = obstacles.length - 1; i >= 0; i--) {
        const obs = obstacles[i];
        if (obs.userData.destructible && obs.position.z < 2 && obs.position.z > -32) {
            destroyObstacle(i, true);
        }
    }
}

function destroyObstacle(index, byPlayer) {
    const obs = obstacles[index];
    const color = obs.userData.type === 'CACTUS' ? 0x66bb6a : (obs.userData.type === 'PTERODACTYL' ? 0xce93d8 : 0xff5722);
    spawnParticles(obs.position.x, obs.position.y + 1.0, obs.position.z, color, 18, 12);

    if (byPlayer) {
        sound.playExplosion();
        state.kills += 1;
        state.combo = Math.min(8, state.combo + 1);
        state.comboTimer = 3.5;
        state.score += 150 * state.combo;
        state.shakeIntensity = Math.max(state.shakeIntensity, 0.25);
    }

    scene.remove(obs);
    obstacles.splice(index, 1);
}

function spawnParticles(x, y, z, colorHex, count, speedScale) {
    const geo = new THREE.BoxGeometry(0.28, 0.28, 0.28);
    const mat = new THREE.MeshBasicMaterial({ color: colorHex });
    for (let i = 0; i < count; i++) {
        const mesh = new THREE.Mesh(geo, mat);
        mesh.position.set(x, y, z);
        mesh.userData = {
            vx: (Math.random() - 0.5) * speedScale,
            vy: Math.random() * speedScale * 0.8 + 2,
            vz: (Math.random() - 0.5) * speedScale,
            life: 0.45 + Math.random() * 0.35
        };
        scene.add(mesh);
        particles.push(mesh);
    }
}

// ==========================================
// 6. SPAWN MANAGER & COLLISION DETECTION
// ==========================================
let nextSpawnZ = -45;

function resetWorld() {
    obstacles.forEach(o => scene.remove(o));
    obstacles.length = 0;
    projectiles.forEach(p => scene.remove(p));
    projectiles.length = 0;
    powerups.forEach(pw => scene.remove(pw));
    powerups.length = 0;
    particles.forEach(pt => scene.remove(pt));
    particles.length = 0;

    state.score = 0;
    state.kills = 0;
    state.combo = 1;
    state.comboTimer = 0;
    state.speed = CONFIG.BASE_SPEED;
    state.distance = 0;
    state.hp = 100;
    state.currentLane = 1;
    state.targetX = 0;
    state.playerY = 0;
    state.velocityY = 0;
    state.isGrounded = true;
    state.isDucking = false;
    state.duckTimer = 0;
    state.fireCooldown = 0;
    state.roarCooldown = 0;
    state.shieldTimer = 0;
    state.boostTimer = 0;
    state.fireBreathTimer = 0;
    state.shakeIntensity = 0;

    dino.root.position.set(0, 0, 0);
    nextSpawnZ = -42;

    // Pre-populate initial wave
    for (let i = 0; i < 5; i++) {
        spawnWave();
    }
}

function spawnWave() {
    const gap = Math.max(19, 29 - (state.speed - CONFIG.BASE_SPEED) * 0.22);
    nextSpawnZ -= gap;

    // Decide pattern across the 3 lanes
    const lanes = [0, 1, 2];
    // Shuffle lanes
    for (let i = lanes.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [lanes[i], lanes[j]] = [lanes[j], lanes[i]];
    }

    const obstacleTypes = ['CACTUS', 'BOULDER', 'LAVAPIT', 'PTERODACTYL'];
    const numObstacles = state.speed > 36 && Math.random() > 0.38 ? 2 : 1;

    for (let i = 0; i < numObstacles; i++) {
        const chosenType = obstacleTypes[Math.floor(Math.random() * obstacleTypes.length)];
        createObstacle(chosenType, lanes[i], nextSpawnZ);
    }

    // Chance to spawn Powerup in the free lane
    if (Math.random() < 0.24) {
        const freeLane = lanes[numObstacles] !== undefined ? lanes[numObstacles] : lanes[0];
        createPowerup(freeLane, nextSpawnZ - gap * 0.45);
    }
}

function triggerDamage(reasonText) {
    if (state.shieldTimer > 0 || state.boostTimer > 0) {
        // Shield absorbs the impact!
        state.shieldTimer = 0;
        sound.playExplosion();
        state.shakeIntensity = 0.4;
        flashScreen('rgba(0, 229, 255, 0.35)');
        return;
    }

    sound.playHit();
    state.hp = Math.max(0, state.hp - 35);
    state.combo = 1;
    state.shakeIntensity = 0.55;
    flashScreen('rgba(255, 25, 25, 0.45)');

    if (state.hp <= 0) {
        endGame(reasonText);
    }
}

function flashScreen(rgbaColor) {
    const fx = document.getElementById('screen-fx');
    fx.style.backgroundColor = rgbaColor;
    setTimeout(() => {
        fx.style.backgroundColor = 'transparent';
    }, 220);
}

// ==========================================
// 7. PLAYER CONTROLS (Keyboard, Touch, Swipe, Camera Orbit)
// ==========================================
function moveLeft() {
    if (state.status !== 'PLAYING') return;
    if (state.currentLane > 0) {
        state.currentLane--;
        state.targetX = CONFIG.LANES[state.currentLane];
    }
}

function moveRight() {
    if (state.status !== 'PLAYING') return;
    if (state.currentLane < 2) {
        state.currentLane++;
        state.targetX = CONFIG.LANES[state.currentLane];
    }
}

function jump() {
    if (state.status !== 'PLAYING') return;
    if (state.isGrounded) {
        sound.init();
        sound.playJump();
        state.velocityY = CONFIG.JUMP_FORCE;
        state.isGrounded = false;
        state.isDucking = false;
        spawnParticles(dino.root.position.x, 0.2, 0, 0xd7ccc8, 8, 5);
    }
}

function duck() {
    if (state.status !== 'PLAYING') return;
    sound.init();
    sound.playDuck();
    state.isDucking = true;
    state.duckTimer = 0.72;
    if (!state.isGrounded) {
        // Fast-drop slam
        state.velocityY = -32;
    }
}

window.addEventListener('keydown', (e) => {
    if (e.repeat) return;
    const key = e.key.toLowerCase();

    if (key === 'p' || key === 'escape') {
        if (state.status === 'PLAYING') setPaused(true);
        else if (state.status === 'PAUSED') setPaused(false);
        return;
    }

    if (state.status !== 'PLAYING') {
        if (key === ' ' || key === 'enter') {
            if (state.status === 'START' || state.status === 'GAMEOVER') startGame();
        }
        return;
    }

    if (key === 'a' || key === 'arrowleft') moveLeft();
    else if (key === 'd' || key === 'arrowright') moveRight();
    else if (key === 'w' || key === 'arrowup' || key === ' ') {
        e.preventDefault();
        jump();
    } else if (key === 's' || key === 'arrowdown') {
        e.preventDefault();
        duck();
    } else if (key === 'f' || key === 'enter') {
        shootFireball();
    } else if (key === 'e' || key === 'shift') {
        triggerSonicRoar();
    }
});

// Touch Swipe Gestures on Canvas
let touchStartX = 0;
let touchStartY = 0;
let isDraggingCamera = false;
let prevMouseX = 0;
let prevMouseY = 0;

renderer.domElement.addEventListener('touchstart', (e) => {
    if (e.touches.length === 1) {
        touchStartX = e.touches[0].clientX;
        touchStartY = e.touches[0].clientY;
    }
}, { passive: true });

renderer.domElement.addEventListener('touchend', (e) => {
    if (state.status !== 'PLAYING' || e.changedTouches.length === 0) return;
    const dx = e.changedTouches[0].clientX - touchStartX;
    const dy = e.changedTouches[0].clientY - touchStartY;
    const absX = Math.abs(dx);
    const absY = Math.abs(dy);

    if (Math.max(absX, absY) < 22) {
        // Quick tap on canvas fires a fireball!
        shootFireball();
        return;
    }

    if (absX > absY) {
        if (dx > 0) moveRight();
        else moveLeft();
    } else {
        if (dy < 0) jump();
        else duck();
    }
}, { passive: true });

// Mouse Camera Orbit Controls (per guidelines)
renderer.domElement.addEventListener('mousedown', (e) => {
    isDraggingCamera = true;
    prevMouseX = e.clientX;
    prevMouseY = e.clientY;
});

window.addEventListener('mouseup', () => {
    isDraggingCamera = false;
});

window.addEventListener('mousemove', (e) => {
    if (!isDraggingCamera) return;
    const deltaX = e.clientX - prevMouseX;
    const deltaY = e.clientY - prevMouseY;
    prevMouseX = e.clientX;
    prevMouseY = e.clientY;

    state.camYaw = THREE.MathUtils.clamp(state.camYaw - deltaX * 0.005, -0.65, 0.65);
    state.camPitch = THREE.MathUtils.clamp(state.camPitch + deltaY * 0.004, 0.12, 0.65);
});

// On-screen HUD Buttons
document.getElementById('touch-left').addEventListener('click', moveLeft);
document.getElementById('touch-right').addEventListener('click', moveRight);
document.getElementById('touch-jump').addEventListener('click', jump);
document.getElementById('touch-duck').addEventListener('click', duck);
document.getElementById('touch-fire').addEventListener('click', shootFireball);
document.getElementById('touch-roar').addEventListener('click', triggerSonicRoar);

// ==========================================
// 8. UI STATE & HUD UPDATES
// ==========================================
const ui = {
    hud: document.getElementById('hud'),
    startScreen: document.getElementById('start-screen'),
    pauseScreen: document.getElementById('pause-screen'),
    gameoverScreen: document.getElementById('gameover-screen'),
    hpBar: document.getElementById('hp-bar'),
    hpText: document.getElementById('hp-text'),
    chargeBar: document.getElementById('charge-bar'),
    ammoText: document.getElementById('ammo-text'),
    activeBuffs: document.getElementById('active-buffs'),
    hudScore: document.getElementById('hud-score'),
    hudHighscore: document.getElementById('hud-highscore'),
    comboBadge: document.getElementById('combo-badge'),
    speedBadge: document.getElementById('speed-badge')
};

function startGame() {
    sound.init();
    sound.playRoar();
    resetWorld();
    state.status = 'PLAYING';
    ui.startScreen.classList.add('hidden');
    ui.pauseScreen.classList.add('hidden');
    ui.gameoverScreen.classList.add('hidden');
    ui.hud.classList.remove('hidden');
    ui.hudHighscore.textContent = state.highScore;
}

function setPaused(paused) {
    if (paused && state.status === 'PLAYING') {
        state.status = 'PAUSED';
        ui.pauseScreen.classList.remove('hidden');
    } else if (!paused && state.status === 'PAUSED') {
        state.status = 'PLAYING';
        ui.pauseScreen.classList.add('hidden');
        lastTime = performance.now();
    }
}

function endGame(reasonText) {
    state.status = 'GAMEOVER';
    ui.hud.classList.add('hidden');
    ui.gameoverScreen.classList.remove('hidden');

    const finalScore = Math.floor(state.score);
    const isNewRecord = finalScore > state.highScore;
    if (isNewRecord) {
        state.highScore = finalScore;
        localStorage.setItem('rexBlazeHighScore', String(state.highScore));
    }

    document.getElementById('new-record-badge').classList.toggle('hidden', !isNewRecord);
    document.getElementById('death-reason').textContent = reasonText;
    document.getElementById('final-score').textContent = finalScore.toLocaleString();
    document.getElementById('final-highscore').textContent = state.highScore.toLocaleString();
    document.getElementById('final-kills').textContent = state.kills;
}

function updateHUD() {
    ui.hpBar.style.width = `${state.hp}%`;
    ui.hpText.textContent = `${Math.ceil(state.hp)}%`;

    const fireReadyPct = state.fireBreathTimer > 0
        ? 100
        : Math.max(0, Math.min(100, (1 - state.fireCooldown / CONFIG.FIRE_COOLDOWN) * 100));
    ui.chargeBar.style.width = `${fireReadyPct}%`;
    ui.ammoText.textContent = state.fireBreathTimer > 0 ? 'INFERNO!' : (fireReadyPct >= 100 ? 'READY' : 'CHARGING');

    ui.hudScore.textContent = String(Math.floor(state.score)).padStart(5, '0');
    ui.hudHighscore.textContent = Math.max(state.highScore, Math.floor(state.score)).toLocaleString();

    if (state.combo > 1) {
        ui.comboBadge.classList.remove('hidden');
        ui.comboBadge.textContent = `x${state.combo} COMBO`;
    } else {
        ui.comboBadge.classList.add('hidden');
    }

    const mult = (state.speed / CONFIG.BASE_SPEED).toFixed(1);
    ui.speedBadge.textContent = `${mult}x SPD`;

    // Active Power-up Badges
    let badgesHTML = '';
    if (state.shieldTimer > 0) {
        badgesHTML += `<span class="px-2 py-0.5 rounded bg-cyan-900/80 border border-cyan-400 text-cyan-200 text-[11px] font-bold">SHIELD ${state.shieldTimer.toFixed(1)}s</span>`;
    }
    if (state.boostTimer > 0) {
        badgesHTML += `<span class="px-2 py-0.5 rounded bg-yellow-900/80 border border-yellow-400 text-yellow-200 text-[11px] font-bold">DASH ${state.boostTimer.toFixed(1)}s</span>`;
    }
    if (state.fireBreathTimer > 0) {
        badgesHTML += `<span class="px-2 py-0.5 rounded bg-orange-900/80 border border-orange-400 text-orange-200 text-[11px] font-bold">TRIPLE FIRE ${state.fireBreathTimer.toFixed(1)}s</span>`;
    }
    ui.activeBuffs.innerHTML = badgesHTML;
}

document.getElementById('btn-start').addEventListener('click', startGame);
document.getElementById('btn-restart').addEventListener('click', startGame);
document.getElementById('btn-restart-pause').addEventListener('click', startGame);
document.getElementById('btn-pause').addEventListener('click', () => setPaused(true));
document.getElementById('btn-resume').addEventListener('click', () => setPaused(false));

document.getElementById('btn-mute').addEventListener('click', () => {
    sound.init();
    const muted = sound.toggleMute();
    document.getElementById('icon-sound-on').classList.toggle('hidden', muted);
    document.getElementById('icon-sound-off').classList.toggle('hidden', !muted);
});

// ==========================================
// 9. MAIN ANIMATION & GAME LOOP
// ==========================================
let lastTime = performance.now();
let dustTimer = 0;

function updateGame(dt, elapsed) {
    // Difficulty Progression
    const targetBaseSpeed = Math.min(CONFIG.MAX_SPEED, CONFIG.BASE_SPEED + state.distance * 0.012);
    const activeSpeed = state.boostTimer > 0 ? targetBaseSpeed * 1.45 : targetBaseSpeed;
    state.speed = THREE.MathUtils.lerp(state.speed, activeSpeed, dt * 4);

    state.distance += state.speed * dt;
    state.score += state.speed * dt * 1.8 * state.combo;

    // Timers
    if (state.fireCooldown > 0) state.fireCooldown -= dt;
    if (state.roarCooldown > 0) state.roarCooldown -= dt;
    if (state.shieldTimer > 0) state.shieldTimer -= dt;
    if (state.boostTimer > 0) state.boostTimer -= dt;
    if (state.fireBreathTimer > 0) state.fireBreathTimer -= dt;

    if (state.comboTimer > 0) {
        state.comboTimer -= dt;
        if (state.comboTimer <= 0) state.combo = 1;
    }

    if (state.isDucking) {
        state.duckTimer -= dt;
        if (state.duckTimer <= 0) state.isDucking = false;
    }

    // Vertical Jump Physics
    if (!state.isGrounded) {
        state.playerY += state.velocityY * dt;
        state.velocityY += CONFIG.GRAVITY * dt;
        if (state.playerY <= 0) {
            state.playerY = 0;
            state.velocityY = 0;
            state.isGrounded = true;
            spawnParticles(dino.root.position.x, 0.1, 0, 0xbcaaa4, 6, 4);
        }
    }

    // Footstep Dust Trail
    dustTimer -= dt;
    if (state.isGrounded && dustTimer <= 0) {
        dustTimer = state.boostTimer > 0 ? 0.04 : 0.11;
        const dustColor = state.boostTimer > 0 ? 0xff9100 : 0x8d6e63;
        spawnParticles(dino.root.position.x + (Math.random() - 0.5) * 0.6, 0.15, 0.8, dustColor, 2, 2.5);
    }

    // Update Dino Model
    dino.update(dt, elapsed, (state.speed - CONFIG.BASE_SPEED) / 25);
    lavaGlowLight.position.x = dino.root.position.x;

    // Scroll Scenery Props
    for (let i = 0; i < sceneryObjects.length; i++) {
        const prop = sceneryObjects[i];
        prop.position.z += state.speed * dt;
        if (prop.position.z > 22) {
            prop.position.z = -175 - Math.random() * 15;
        }
    }

    // Spawn New Obstacles
    nextSpawnZ += state.speed * dt;
    if (nextSpawnZ > -140) {
        spawnWave();
    }

    // Update Projectiles & Check Hits
    for (let i = projectiles.length - 1; i >= 0; i--) {
        const proj = projectiles[i];
        proj.position.z += proj.userData.velocityZ * dt;
        proj.rotation.z += dt * 10;

        let hit = false;
        for (let j = obstacles.length - 1; j >= 0; j--) {
            const obs = obstacles[j];
            if (!obs.userData.destructible) continue;
            const dx = Math.abs(proj.position.x - obs.position.x);
            const dz = Math.abs(proj.position.z - obs.position.z);
            if (dx < 1.35 && dz < 1.8) {
                destroyObstacle(j, true);
                hit = true;
                break;
            }
        }

        if (hit || proj.position.z < -135) {
            scene.remove(proj);
            projectiles.splice(i, 1);
        }
    }

    // Update Obstacles & Check Player Collision
    const dinoX = dino.root.position.x;
    for (let i = obstacles.length - 1; i >= 0; i--) {
        const obs = obstacles[i];
        obs.position.z += state.speed * dt;

        // Pterodactyl Wing Flap Animation
        if (obs.userData.type === 'PTERODACTYL') {
            const flap = Math.sin(elapsed * 14 + i) * 0.45;
            obs.userData.leftWing.rotation.z = flap;
            obs.userData.rightWing.rotation.z = -flap;
        }

        // Collision Check around Z = 0
        const dz = Math.abs(obs.position.z);
        const dx = Math.abs(dinoX - obs.position.x);

        if (dz < 1.15 && dx < 1.05) {
            let collided = false;
            const hType = obs.userData.heightType;

            if (hType === 'GROUND') {
                // Must jump above 1.65 units to clear
                if (state.playerY < 1.65) collided = true;
            } else if (hType === 'LOW_PIT') {
                // Must jump above 0.55 units to clear lava fissure
                if (state.playerY < 0.55) collided = true;
            } else if (hType === 'HIGH_AIR') {
                // Must duck OR stay low; standing tall (height ~3.1) gets hit!
                const dinoTop = state.playerY + (state.isDucking ? 1.55 : 3.0);
                if (dinoTop > 1.95 && state.playerY < 3.2) collided = true;
            }

            if (collided) {
                const reasons = {
                    CACTUS: 'Impaled on giant desert cacti!',
                    BOULDER: 'Smashed by a volcanic boulder!',
                    LAVAPIT: 'Fell into a boiling magma fissure!',
                    PTERODACTYL: 'Ambushed by a swooping pterodactyl!'
                };
                if (state.boostTimer > 0 && obs.userData.destructible) {
                    // Hyper Dash smashes straight through destructible obstacles!
                    destroyObstacle(i, true);
                } else {
                    const reason = reasons[obs.userData.type] || 'Defeated in the badlands!';
                    destroyObstacle(i, false);
                    triggerDamage(reason);
                }
                continue;
            }
        }

        if (obs.position.z > 16) {
            scene.remove(obs);
            obstacles.splice(i, 1);
        }
    }

    // Update Power-ups
    for (let i = powerups.length - 1; i >= 0; i--) {
        const pw = powerups[i];
        pw.position.z += state.speed * dt;
        pw.rotation.y += dt * 3;
        pw.userData.ring.rotation.x += dt * 4;

        const dz = Math.abs(pw.position.z);
        const dx = Math.abs(dinoX - pw.position.x);
        if (dz < 1.4 && dx < 1.25 && state.playerY < 3.0) {
            sound.playPowerup();
            const pType = pw.userData.type;
            if (pType === 'SHIELD') {
                state.shieldTimer = 8.0;
                state.hp = Math.min(state.maxHp, state.hp + 20);
            } else if (pType === 'BOOST') {
                state.boostTimer = 5.5;
            } else if (pType === 'FIRE_BREATH') {
                state.fireBreathTimer = 7.0;
            }
            state.score += 250;
            spawnParticles(pw.position.x, pw.position.y, pw.position.z, 0xffffff, 14, 8);
            scene.remove(pw);
            powerups.splice(i, 1);
            continue;
        }

        if (pw.position.z > 16) {
            scene.remove(pw);
            powerups.splice(i, 1);
        }
    }

    // Update Particles
    for (let i = particles.length - 1; i >= 0; i--) {
        const pt = particles[i];
        pt.position.x += pt.userData.vx * dt;
        pt.position.y += pt.userData.vy * dt;
        pt.position.z += pt.userData.vz * dt;
        pt.userData.vy -= 18 * dt;
        pt.userData.life -= dt;
        pt.scale.setScalar(Math.max(0.01, pt.userData.life * 1.6));

        if (pt.userData.life <= 0) {
            scene.remove(pt);
            particles.splice(i, 1);
        }
    }

    updateHUD();
}

function updateCamera(dt, elapsed) {
    // Dynamic FOV boost when Hyper Dash is active
    const targetFov = state.boostTimer > 0 ? 72 : 60;
    if (Math.abs(camera.fov - targetFov) > 0.1) {
        camera.fov = THREE.MathUtils.lerp(camera.fov, targetFov, dt * 6);
        camera.updateProjectionMatrix();
    }

    const radius = 11.8;
    const targetCamX = dino.root.position.x * 0.45 + Math.sin(state.camYaw) * radius;
    const targetCamY = 4.2 + state.playerY * 0.35 + Math.sin(state.camPitch) * radius * 0.65;
    const targetCamZ = Math.cos(state.camYaw) * radius;

    camera.position.x = THREE.MathUtils.lerp(camera.position.x, targetCamX, dt * 8);
    camera.position.y = THREE.MathUtils.lerp(camera.position.y, targetCamY, dt * 8);
    camera.position.z = THREE.MathUtils.lerp(camera.position.z, targetCamZ, dt * 8);

    // Apply Camera Screen Shake
    if (state.shakeIntensity > 0) {
        camera.position.x += (Math.random() - 0.5) * state.shakeIntensity;
        camera.position.y += (Math.random() - 0.5) * state.shakeIntensity;
        state.shakeIntensity = Math.max(0, state.shakeIntensity - dt * 1.8);
    }

    camera.lookAt(dino.root.position.x * 0.35, 1.8 + state.playerY * 0.25, -8);
}

function animate(now) {
    requestAnimationFrame(animate);

    const dt = Math.min(0.05, (now - lastTime) / 1000);
    lastTime = now;
    const elapsed = now / 1000;

    if (state.status === 'PLAYING') {
        updateGame(dt, elapsed);
    } else if (state.status === 'START') {
        // Idle preview animation on Start Screen
        dino.update(dt, elapsed, 0);
        state.camYaw = Math.sin(elapsed * 0.45) * 0.25;
    }

    updateCamera(dt, elapsed);
    renderer.render(scene, camera);
}

// Responsive Resize Handling
window.addEventListener('resize', () => {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
});

window.onload = function () {
    lastTime = performance.now();
    animate(lastTime);
};
</script>
</body>
</html>
