# game-pencarian-kata
Game ini lebih seru dimainkan dalam mode landskap.Putar HP Kamu secara horisontal
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Mencari Kata Tersembunyi</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Fredoka untuk tampilan ramah anak -->
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;600;700&display=swap" rel="stylesheet">
    <!-- Phosphor Icons -->
    <script src="https://unpkg.com/@phosphor-icons/web"></script>

    <style>
        body {
            font-family: 'Fredoka', sans-serif;
            background-color: #E0F2FE; /* Sky Blue */
            background-image: radial-gradient(#bae6fd 2px, transparent 2px);
            background-size: 30px 30px;
            overflow: hidden; /* Prevent pull-to-refresh on mobile */
            touch-action: none;
        }

        /* Mencegah seleksi teks browser saat drag */
        .no-select {
            user-select: none;
            -webkit-user-select: none;
            -moz-user-select: none;
            -ms-user-select: none;
        }

        /* Animasi Tombol */
        .btn-bouncy {
            transition: transform 0.1s, box-shadow 0.1s;
        }
        .btn-bouncy:active {
            transform: scale(0.95);
            box-shadow: inset 0 2px 4px rgba(0,0,0,0.2);
        }

        /* Grid Cell Styling */
        .grid-cell {
            aspect-ratio: 1;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            border-radius: 8px;
            cursor: pointer;
            transition: background-color 0.2s, transform 0.1s;
            box-shadow: 0 2px 0 rgba(0,0,0,0.1);
        }
        
        .grid-cell.selected {
            background-color: #FACC15; /* Yellow-400 */
            color: #fff;
            transform: scale(1.1);
        }

        .grid-cell.found {
            background-color: #22C55E; /* Green-500 */
            color: white;
            animation: popIn 0.3s ease-out;
        }

        /* Animations */
        @keyframes popIn {
            0% { transform: scale(0.5); opacity: 0; }
            80% { transform: scale(1.2); }
            100% { transform: scale(1); opacity: 1; }
        }

        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        .character-float {
            animation: float 3s ease-in-out infinite;
        }

        /* Responsive Grid Logic handled in JS, but base container here */
        #game-grid {
            touch-action: none; /* Critical for custom touch handling */
        }
    </style>
</head>
<body class="h-screen w-screen text-slate-800 flex flex-col items-center justify-center relative no-select">

    <!-- AUDIO SYSTEM (Hidden) -->
    <div id="audio-context"></div>

    <!-- SCREENS -->
    
    <!-- 1. HOME SCREEN -->
    <div id="screen-home" class="absolute inset-0 flex flex-col items-center justify-center z-20 bg-[#E0F2FE]">
        <div class="character-float mb-6">
            <!-- Simple SVG Explorer Character -->
            <svg width="150" height="150" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
                <!-- Hat -->
                <path d="M20 40C20 25 35 15 50 15C65 15 80 25 80 40H20Z" fill="#2563EB"/>
                <rect x="15" y="40" width="70" height="10" rx="5" fill="#1E40AF"/>
                <circle cx="50" cy="28" r="8" fill="white" opacity="0.5"/> <!-- Science Goggle Reflection -->
                <!-- Face -->
                <circle cx="50" cy="55" r="25" fill="#FDE68A"/>
                <!-- Eyes with Goggles -->
                <path d="M30 45H70V55H30V45Z" fill="#3B82F6" opacity="0.3"/>
                <circle cx="42" cy="50" r="3" fill="#1E293B"/>
                <circle cx="58" cy="50" r="3" fill="#1E293B"/>
                <!-- Smile -->
                <path d="M40 60C40 60 45 65 50 65C55 65 60 60 60 60" stroke="#1E293B" stroke-width="3" stroke-linecap="round"/>
                <!-- Body -->
                <path d="M25 100L30 80H70L75 100H25Z" fill="#F59E0B"/>
            </svg>
        </div>
        
        <h1 class="text-4xl md:text-6xl font-extrabold text-blue-700 mb-2 drop-shadow-sm text-center px-4">Mencari Kata Tersembunyi</h1>
        <p class="text-lg text-slate-600 mb-8 font-semibold text-center px-4">Belajar Sains & Sosial sambil bermain!</p>
        
        <button onclick="app.showScreen('level')" class="btn-bouncy bg-blue-500 hover:bg-blue-600 text-white text-2xl font-bold py-4 px-12 rounded-full shadow-[0_4px_0_rgb(30,58,138)] border-2 border-blue-700 flex items-center gap-3">
            <i class="ph-fill ph-rocket-launch text-3xl"></i> MULAI PETUALANGAN
        </button>
    </div>

    <!-- 2. LEVEL SELECT SCREEN -->
    <div id="screen-level" class="hidden absolute inset-0 flex flex-col items-center justify-center z-20 bg-[#E0F2FE] p-4">
        <h2 class="text-3xl font-bold text-blue-700 mb-2">Pilih Misi Belajar</h2>
        <p class="text-slate-500 mb-6 font-medium">Sesuaikan dengan tingkat kelasmu</p>
        
        <div class="grid grid-cols-1 gap-4 w-full max-w-sm">
            
            <!-- LEVEL 1: MUDAH (Kelas 3-4) -->
            <button onclick="app.startGame('mudah')" class="btn-bouncy bg-white p-4 rounded-xl shadow-md border-b-4 border-green-200 flex items-center gap-4 hover:bg-green-50 transition-colors">
                <div class="bg-green-100 p-3 rounded-xl text-green-600">
                    <i class="ph-fill ph-plant text-3xl"></i>
                </div>
                <div class="text-left flex-1">
                    <div class="flex justify-between items-center">
                        <div class="font-bold text-lg text-slate-700">Wujud Benda</div>
                        <span class="bg-green-500 text-white text-[10px] px-2 py-0.5 rounded-full font-bold">MUDAH</span>
                    </div>
                    <div class="text-xs text-slate-500 mt-1">Kelas 3-4 (10 Kata)</div>
                </div>
            </button>

            <!-- LEVEL 2: SEDANG (Kelas 4-5) -->
            <button onclick="app.startGame('sedang')" class="btn-bouncy bg-white p-4 rounded-xl shadow-md border-b-4 border-blue-200 flex items-center gap-4 hover:bg-blue-50 transition-colors">
                <div class="bg-blue-100 p-3 rounded-xl text-blue-600">
                    <i class="ph-fill ph-paw-print text-3xl"></i>
                </div>
                <div class="text-left flex-1">
                    <div class="flex justify-between items-center">
                        <div class="font-bold text-lg text-slate-700">Ekosistem</div>
                        <span class="bg-blue-500 text-white text-[10px] px-2 py-0.5 rounded-full font-bold">SEDANG</span>
                    </div>
                    <div class="text-xs text-slate-500 mt-1">Kelas 4-5 (10 Kata)</div>
                </div>
            </button>

            <!-- LEVEL 3: SULIT (Kelas 5-6) -->
            <button onclick="app.startGame('sulit')" class="btn-bouncy bg-white p-4 rounded-xl shadow-md border-b-4 border-purple-200 flex items-center gap-4 hover:bg-purple-50 transition-colors">
                <div class="bg-purple-100 p-3 rounded-xl text-purple-600">
                    <i class="ph-fill ph-planet text-3xl"></i>
                </div>
                <div class="text-left flex-1">
                    <div class="flex justify-between items-center">
                        <div class="font-bold text-lg text-slate-700">Tata Surya</div>
                        <span class="bg-purple-600 text-white text-[10px] px-2 py-0.5 rounded-full font-bold">SULIT</span>
                    </div>
                    <div class="text-xs text-slate-500 mt-1">Kelas 5-6 (10 Kata)</div>
                </div>
            </button>
        </div>

        <button onclick="app.showScreen('home')" class="mt-8 text-slate-500 font-bold hover:text-slate-700 flex items-center gap-2">
            <i class="ph-bold ph-arrow-left"></i> Kembali ke Menu
        </button>
    </div>

    <!-- 3. GAME SCREEN -->
    <div id="screen-game" class="hidden flex-col w-full h-full max-w-4xl mx-auto p-2 md:p-4">
        
        <!-- Header Controls -->
        <div class="flex justify-between items-center bg-white rounded-2xl p-2 px-4 shadow-sm mb-2">
            <button onclick="app.toggleTimer()" class="flex items-center gap-2 bg-slate-100 px-3 py-1 rounded-lg">
                <i id="timer-icon" class="ph-fill ph-clock text-blue-500"></i>
                <span id="timer-display" class="font-mono font-bold text-slate-700">00:00</span>
            </button>
            
            <!-- Score Indicator -->
            <div class="flex items-center gap-2 bg-green-100 px-3 py-1 rounded-lg text-green-700 font-bold text-sm md:text-base">
                <i class="ph-fill ph-check-circle"></i>
                <span id="found-count">0</span>/<span id="total-count">0</span>
            </div>

            <div class="flex gap-2">
                <button onclick="app.useHint()" class="btn-bouncy w-10 h-10 bg-yellow-100 text-yellow-600 rounded-lg flex items-center justify-center shadow-sm" title="Petunjuk">
                    <i class="ph-bold ph-lightbulb"></i>
                </button>
                <button onclick="app.confirmExit()" class="btn-bouncy w-10 h-10 bg-red-100 text-red-600 rounded-lg flex items-center justify-center shadow-sm" title="Keluar">
                    <i class="ph-bold ph-x"></i>
                </button>
            </div>
        </div>

        <!-- Misi Belajar Panel dengan Navigasi -->
        <div class="bg-blue-600 text-white rounded-xl p-3 mb-3 shadow-md">
            <!-- Navigation Row -->
            <div class="flex items-center justify-between mb-2 pb-2 border-b border-blue-500/30">
                <button id="btn-prev-level" onclick="app.prevLevel()" class="p-1 px-2 rounded hover:bg-blue-500 text-blue-200 hover:text-white transition-colors disabled:opacity-30 disabled:cursor-not-allowed">
                    <i class="ph-bold ph-caret-left"></i> Kembali
                </button>
                <h3 class="font-bold text-blue-50 text-xs uppercase tracking-wider text-center flex-1" id="level-title-display">LEVEL MUDAH</h3>
                <button id="btn-next-level-game" onclick="app.nextLevel()" class="p-1 px-2 rounded hover:bg-blue-500 text-blue-200 hover:text-white transition-colors disabled:opacity-30 disabled:cursor-not-allowed">
                    Lanjut <i class="ph-bold ph-caret-right"></i>
                </button>
            </div>
            
            <!-- Mission Text -->
            <div class="flex items-start gap-3">
                <div class="mt-0.5 bg-white/20 p-1.5 rounded-lg shrink-0">
                    <i class="ph-fill ph-scroll text-xl"></i>
                </div>
                <p class="font-bold text-sm md:text-base leading-tight" id="level-mission">Misi: Temukan kata yang berhubungan dengan wujud benda!</p>
            </div>
        </div>

        <!-- Game Area -->
        <div class="flex-1 flex flex-col items-center justify-center overflow-hidden">
            <!-- Grid Container -->
            <div class="flex-1 w-full flex items-center justify-center bg-white rounded-2xl shadow-lg p-2 md:p-4 relative">
                <!-- The Grid -->
                <div id="game-grid" class="grid gap-1 select-none touch-none w-full max-w-[500px] aspect-square">
                    <!-- Cells injected by JS -->
                </div>
                
                <!-- Feedback Overlay -->
                <div id="feedback-overlay" class="absolute pointer-events-none opacity-0 transition-opacity duration-300 transform scale-0 text-4xl font-black text-yellow-400 drop-shadow-[0_2px_0_rgba(0,0,0,0.2)]" style="text-shadow: 2px 2px 0 #b45309; z-index: 50;">
                    BENAR!
                </div>
            </div>
        </div>
    </div>

    <!-- 4. WIN MODAL -->
    <div id="modal-win" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-black/50 backdrop-blur-sm">
        <div class="bg-white rounded-3xl p-8 max-w-sm w-[90%] text-center transform transition-all scale-100 shadow-2xl border-4 border-yellow-300 relative overflow-hidden">
            <!-- Confetti Effect -->
            <div class="absolute top-0 left-0 w-full h-2 bg-gradient-to-r from-red-400 via-yellow-400 to-blue-400"></div>

            <div class="mb-4 inline-block p-4 bg-yellow-100 rounded-full animate-bounce">
                <i class="ph-fill ph-star text-6xl text-yellow-500"></i>
            </div>
            
            <h2 class="text-3xl font-extrabold text-slate-800 mb-2">Misi Selesai!</h2>
            <p class="text-slate-500 mb-6 text-sm">Hebat! Kamu berhasil menemukan semua kata.</p>
            
            <div class="flex justify-center gap-4 text-sm font-bold text-slate-400 mb-6">
                <div class="bg-slate-100 px-4 py-2 rounded-lg">
                    <i class="ph-fill ph-clock"></i> <span id="final-time">00:00</span>
                </div>
            </div>

            <div class="flex flex-col gap-2">
                <button id="btn-next-level-win" onclick="app.nextLevel()" class="btn-bouncy py-3 px-4 rounded-xl bg-blue-500 text-white font-bold shadow-[0_4px_0_rgb(37,99,235)] text-sm flex items-center justify-center gap-2">
                    Level Berikutnya <i class="ph-bold ph-arrow-right"></i>
                </button>
                
                <div class="grid grid-cols-2 gap-2 mt-2">
                    <button onclick="app.showScreen('level')" class="btn-bouncy py-3 px-4 rounded-xl bg-slate-200 text-slate-700 font-bold text-sm">
                        Kembali
                    </button>
                    <button onclick="app.restartLevel()" class="btn-bouncy py-3 px-4 rounded-xl bg-green-500 text-white font-bold shadow-[0_4px_0_rgb(21,128,61)] text-sm">
                        Main Lagi
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- JAVASCRIPT LOGIC -->
    <script>
        // DATA GAME IPAS
        const GameData = {
            order: ['mudah', 'sedang', 'sulit'], // Urutan Level
            levels: {
                mudah: {
                    title: "WUJUD BENDA (KELAS 3-4)",
                    mission: "Temukan 10 kata tentang wujud benda (Padat, Cair, Gas)!",
                    size: 9, // Diperbesar ke 9x9 agar 10 kata muat dengan nyaman
                    words: ["PADAT", "CAIR", "GAS", "ES", "UAP", "AIR", "BATU", "KAYU", "EMBUN", "ASAP"]
                },
                sedang: {
                    title: "EKOSISTEM (KELAS 4-5)",
                    mission: "Cari 10 kata rantai makanan dan lingkungan!",
                    size: 11, // Diperbesar ke 11x11
                    words: ["PRODUSEN", "KONSUMEN", "PREDATOR", "HUTAN", "LAUT", "PENGURAI", "ENERGI", "HEWAN", "TANAH", "TUMBUHAN"]
                },
                sulit: {
                    title: "TATA SURYA (KELAS 5-6)",
                    mission: "Jelajahi angkasa! Temukan 10 planet dan benda langit.",
                    size: 13, // Diperbesar ke 13x13
                    words: ["MATAHARI", "PLANET", "ORBIT", "SATELIT", "GRAVITASI", "METEOR", "JUPITER", "BUMI", "ROKET", "KOMET"]
                }
            }
        };

        const app = {
            state: {
                currentLevelId: null,
                grid: [], 
                gridSize: 0,
                words: [],
                foundWords: [],
                selection: { start: null, current: null, selecting: false },
                timer: 0,
                timerInterval: null,
                timerActive: true,
                scaleFactor: 1
            },
            
            init: function() {
                document.body.addEventListener('click', () => this.audio.init(), { once: true });
                document.body.addEventListener('touchstart', () => this.audio.init(), { once: true });
            },

            showScreen: function(screenName) {
                ['home', 'level', 'game'].forEach(s => {
                    document.getElementById(`screen-${s}`).classList.add('hidden');
                    document.getElementById(`screen-${s}`).classList.remove('flex');
                });
                document.getElementById(`modal-win`).classList.add('hidden');

                const target = document.getElementById(`screen-${screenName}`);
                target.classList.remove('hidden');
                target.classList.add('flex');
            },

            confirmExit: function() {
                if(confirm("Keluar dari level ini?")) {
                    this.stopTimer();
                    this.showScreen('level');
                }
            },

            // Navigation Logic
            getLevelIndex: function(id) {
                return GameData.order.indexOf(id);
            },

            nextLevel: function() {
                const currentIndex = this.getLevelIndex(this.state.currentLevelId);
                if (currentIndex < GameData.order.length - 1) {
                    this.startGame(GameData.order[currentIndex + 1]);
                }
            },

            prevLevel: function() {
                const currentIndex = this.getLevelIndex(this.state.currentLevelId);
                if (currentIndex > 0) {
                    this.startGame(GameData.order[currentIndex - 1]);
                }
            },

            updateNavButtons: function() {
                const idx = this.getLevelIndex(this.state.currentLevelId);
                const prevBtn = document.getElementById('btn-prev-level');
                const nextBtn = document.getElementById('btn-next-level-game');
                
                // Update In-Game Buttons
                prevBtn.disabled = idx === 0;
                nextBtn.disabled = idx === GameData.order.length - 1;

                // Update Win Modal Button
                const winNextBtn = document.getElementById('btn-next-level-win');
                if (idx === GameData.order.length - 1) {
                    winNextBtn.classList.add('hidden');
                } else {
                    winNextBtn.classList.remove('hidden');
                }
            },

            startGame: function(levelId) {
                const levelData = GameData.levels[levelId];
                this.state.currentLevelId = levelId;
                this.state.gridSize = levelData.size;
                this.state.words = levelData.words.map(w => w.toUpperCase());
                this.state.foundWords = [];
                this.state.timer = 0;
                this.state.selection = { start: null, current: null, selecting: false };
                
                // Update text UI khusus untuk Misi/Petunjuk
                document.getElementById('level-title-display').innerText = levelData.title;
                document.getElementById('level-mission').innerText = levelData.mission;
                
                document.getElementById('total-count').innerText = this.state.words.length;
                document.getElementById('found-count').innerText = '0';
                
                this.updateNavButtons(); // Update button states
                this.generateGrid(levelData.size, this.state.words);
                this.renderGrid();
                this.showScreen('game');
                this.startTimer();
                this.audio.play('start');
            },

            restartLevel: function() {
                this.startGame(this.state.currentLevelId);
            },

            generateGrid: function(size, words) {
                let grid = Array(size).fill(null).map(() => Array(size).fill(''));
                const sortedWords = [...words].sort((a, b) => b.length - a.length);

                const directions = [
                    [0, 1],   // Horizontal
                    [1, 0],   // Vertical
                    [1, 1],   // Diagonal Down-Right
                    [-1, 1]   // Diagonal Up-Right
                ];

                for (let word of sortedWords) {
                    let placed = false;
                    let attempts = 0;
                    while (!placed && attempts < 100) {
                        const dir = directions[Math.floor(Math.random() * directions.length)];
                        const startRow = Math.floor(Math.random() * size);
                        const startCol = Math.floor(Math.random() * size);

                        if (this.canPlaceWord(grid, word, startRow, startCol, dir, size)) {
                            for (let i = 0; i < word.length; i++) {
                                grid[startRow + dir[0] * i][startCol + dir[1] * i] = word[i];
                            }
                            placed = true;
                        }
                        attempts++;
                    }
                }

                const alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
                for (let r = 0; r < size; r++) {
                    for (let c = 0; c < size; c++) {
                        if (grid[r][c] === '') {
                            grid[r][c] = alphabet[Math.floor(Math.random() * alphabet.length)];
                        }
                    }
                }
                this.state.grid = grid;
            },

            canPlaceWord: function(grid, word, row, col, dir, size) {
                const endRow = row + dir[0] * (word.length - 1);
                const endCol = col + dir[1] * (word.length - 1);
                
                if (endRow < 0 || endRow >= size || endCol < 0 || endCol >= size) return false;

                for (let i = 0; i < word.length; i++) {
                    const r = row + dir[0] * i;
                    const c = col + dir[1] * i;
                    const cell = grid[r][c];
                    if (cell !== '' && cell !== word[i]) return false;
                }
                return true;
            },

            renderGrid: function() {
                const container = document.getElementById('game-grid');
                container.innerHTML = '';
                container.style.gridTemplateColumns = `repeat(${this.state.gridSize}, 1fr)`;

                for (let r = 0; r < this.state.gridSize; r++) {
                    for (let c = 0; c < this.state.gridSize; c++) {
                        const cell = document.createElement('div');
                        cell.className = 'grid-cell bg-slate-100 text-slate-700 text-lg md:text-2xl border-2 border-slate-200';
                        cell.dataset.row = r;
                        cell.dataset.col = c;
                        cell.innerText = this.state.grid[r][c];
                        
                        cell.addEventListener('mousedown', (e) => this.inputStart(r, c, e));
                        cell.addEventListener('mouseenter', () => this.inputMove(r, c));
                        container.appendChild(cell);
                    }
                }

                document.addEventListener('mouseup', () => this.inputEnd());
                container.addEventListener('touchstart', (e) => this.handleTouch(e, 'start'), {passive: false});
                container.addEventListener('touchmove', (e) => this.handleTouch(e, 'move'), {passive: false});
                container.addEventListener('touchend', (e) => this.inputEnd(), {passive: false});
            },

            inputStart: function(r, c, e) {
                if(e) e.preventDefault();
                this.state.selection.selecting = true;
                this.state.selection.start = { r, c };
                this.state.selection.current = { r, c };
                this.updateSelectionVisuals();
                this.audio.play('click');
            },

            inputMove: function(r, c) {
                if (!this.state.selection.selecting) return;
                if (this.state.selection.current.r !== r || this.state.selection.current.c !== c) {
                    this.state.selection.current = { r, c };
                    this.updateSelectionVisuals();
                }
            },

            inputEnd: function() {
                if (!this.state.selection.selecting) return;
                this.state.selection.selecting = false;
                
                const word = this.getSelectedString();
                if (word) {
                    this.checkWord(word);
                }
                
                const cells = document.querySelectorAll('.grid-cell');
                cells.forEach(c => c.classList.remove('selected'));
            },

            handleTouch: function(e, type) {
                e.preventDefault();
                const touch = e.touches[0];
                const element = document.elementFromPoint(touch.clientX, touch.clientY);
                if (element && element.classList.contains('grid-cell')) {
                    const r = parseInt(element.dataset.row);
                    const c = parseInt(element.dataset.col);
                    if (type === 'start') this.inputStart(r, c);
                    if (type === 'move') this.inputMove(r, c);
                }
            },

            getLine: function() {
                if (!this.state.selection.start || !this.state.selection.current) return [];
                const start = this.state.selection.start;
                const end = this.state.selection.current;
                const dr = end.r - start.r;
                const dc = end.c - start.c;
                
                if (dr === 0 && dc === 0) return [{r: start.r, c:start.c}];
                const step = Math.max(Math.abs(dr), Math.abs(dc));
                
                if (dr !== 0 && dc !== 0 && Math.abs(dr) !== Math.abs(dc)) return [];

                const rInc = dr === 0 ? 0 : dr / Math.abs(dr);
                const cInc = dc === 0 ? 0 : dc / Math.abs(dc);

                const line = [];
                for (let i = 0; i <= step; i++) {
                    line.push({ r: start.r + (rInc * i), c: start.c + (cInc * i) });
                }
                return line;
            },

            updateSelectionVisuals: function() {
                document.querySelectorAll('.grid-cell.selected').forEach(el => el.classList.remove('selected'));
                const line = this.getLine();
                line.forEach(pos => {
                    const cell = document.querySelector(`.grid-cell[data-row="${pos.r}"][data-col="${pos.c}"]`);
                    if(cell) cell.classList.add('selected');
                });
            },

            getSelectedString: function() {
                const line = this.getLine();
                return line.map(pos => this.state.grid[pos.r][pos.c]).join('');
            },

            checkWord: function(word) {
                const reversed = word.split('').reverse().join('');
                const validWord = this.state.words.includes(word) ? word : (this.state.words.includes(reversed) ? reversed : null);

                if (validWord && !this.state.foundWords.includes(validWord)) {
                    this.state.foundWords.push(validWord);
                    this.audio.play('success');
                    
                    const line = this.getLine();
                    line.forEach(pos => {
                        const cell = document.querySelector(`.grid-cell[data-row="${pos.r}"][data-col="${pos.c}"]`);
                        cell.classList.add('found');
                        cell.classList.remove('bg-slate-100');
                    });

                    document.getElementById('found-count').innerText = this.state.foundWords.length;
                    this.showFeedback(validWord);

                    if (this.state.foundWords.length === this.state.words.length) {
                        setTimeout(() => this.winGame(), 1000);
                    }
                }
            },

            showFeedback: function(text) {
                const el = document.getElementById('feedback-overlay');
                el.innerText = text; 
                el.style.opacity = '1';
                el.style.transform = 'scale(1)';
                setTimeout(() => {
                    el.style.opacity = '0';
                    el.style.transform = 'scale(0)';
                }, 1000);
            },

            winGame: function() {
                this.stopTimer();
                this.audio.play('win');
                document.getElementById('final-time').innerText = document.getElementById('timer-display').innerText;
                document.getElementById('modal-win').classList.remove('hidden');
                this.updateNavButtons(); // Ensure win modal button is correct
            },

            useHint: function() {
                const unfound = this.state.words.find(w => !this.state.foundWords.includes(w));
                if (!unfound) return;

                let startPos = null;
                const size = this.state.gridSize;
                const directions = [[0,1], [1,0], [1,1], [-1,1]];
                
                for(let r=0; r<size; r++) {
                    for(let c=0; c<size; c++) {
                        if(this.state.grid[r][c] === unfound[0]) {
                            for(let dir of directions) {
                                if(this.canFormWord(r, c, dir, unfound)) {
                                    startPos = {r, c};
                                    break;
                                }
                            }
                        }
                        if(startPos) break;
                    }
                    if(startPos) break;
                }

                if(startPos) {
                    const cell = document.querySelector(`.grid-cell[data-row="${startPos.r}"][data-col="${startPos.c}"]`);
                    cell.style.backgroundColor = '#60A5FA';
                    cell.style.color = 'white';
                    cell.classList.add('animate-pulse');
                    setTimeout(() => {
                        cell.style.backgroundColor = '';
                        cell.style.color = '';
                        cell.classList.remove('animate-pulse');
                    }, 1000);
                    this.audio.play('hint');
                }
            },

            canFormWord: function(r, c, dir, word) {
                for(let i=0; i<word.length; i++) {
                    const nr = r + dir[0]*i;
                    const nc = c + dir[1]*i;
                    if(nr<0 || nr>=this.state.gridSize || nc<0 || nc>=this.state.gridSize) return false;
                    if(this.state.grid[nr][nc] !== word[i]) return false;
                }
                return true;
            },

            startTimer: function() {
                this.stopTimer();
                if(!this.state.timerActive) {
                    document.getElementById('timer-display').innerText = "--:--";
                    return;
                }
                const start = Date.now();
                this.state.timerInterval = setInterval(() => {
                    const delta = Math.floor((Date.now() - start) / 1000);
                    const m = Math.floor(delta / 60).toString().padStart(2, '0');
                    const s = (delta % 60).toString().padStart(2, '0');
                    document.getElementById('timer-display').innerText = `${m}:${s}`;
                }, 1000);
            },

            stopTimer: function() {
                if(this.state.timerInterval) clearInterval(this.state.timerInterval);
            },

            toggleTimer: function() {
                this.state.timerActive = !this.state.timerActive;
                const icon = document.getElementById('timer-icon');
                if(this.state.timerActive) {
                    icon.classList.remove('ph-clock-slash');
                    icon.classList.add('ph-clock');
                    this.startTimer();
                } else {
                    icon.classList.remove('ph-clock');
                    icon.classList.add('ph-clock-slash');
                    this.stopTimer();
                    document.getElementById('timer-display').innerText = "OFF";
                }
            },

            audio: {
                ctx: null,
                init: function() {
                    if (!this.ctx) {
                        this.ctx = new (window.AudioContext || window.webkitAudioContext)();
                    }
                    if (this.ctx.state === 'suspended') {
                        this.ctx.resume();
                    }
                },
                play: function(type) {
                    if (!this.ctx) return;
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.connect(gain);
                    gain.connect(this.ctx.destination);
                    const now = this.ctx.currentTime;

                    if (type === 'click') {
                        osc.type = 'sine';
                        osc.frequency.setValueAtTime(400, now);
                        osc.frequency.exponentialRampToValueAtTime(600, now + 0.1);
                        gain.gain.setValueAtTime(0.1, now);
                        gain.gain.linearRampToValueAtTime(0, now + 0.1);
                        osc.start(now);
                        osc.stop(now + 0.1);
                    } else if (type === 'success') {
                        osc.type = 'triangle';
                        osc.frequency.setValueAtTime(500, now);
                        osc.frequency.setValueAtTime(800, now + 0.1);
                        gain.gain.setValueAtTime(0.1, now);
                        gain.gain.linearRampToValueAtTime(0, now + 0.3);
                        osc.start(now);
                        osc.stop(now + 0.3);
                    } else if (type === 'start') {
                        osc.type = 'sine';
                        osc.frequency.setValueAtTime(300, now);
                        osc.frequency.linearRampToValueAtTime(600, now + 0.2);
                        gain.gain.setValueAtTime(0.1, now);
                        gain.gain.linearRampToValueAtTime(0, now + 0.4);
                        osc.start(now);
                        osc.stop(now + 0.4);
                    } else if (type === 'win') {
                        [523.25, 659.25, 783.99, 1046.50].forEach((freq, i) => {
                            const o = this.ctx.createOscillator();
                            const g = this.ctx.createGain();
                            o.connect(g);
                            g.connect(this.ctx.destination);
                            o.type = 'square';
                            o.frequency.value = freq;
                            g.gain.setValueAtTime(0.05, now + i*0.1);
                            g.gain.exponentialRampToValueAtTime(0.001, now + i*0.1 + 0.3);
                            o.start(now + i*0.1);
                            o.stop(now + i*0.1 + 0.3);
                        });
                    } else if (type === 'hint') {
                        osc.type = 'sine';
                        osc.frequency.setValueAtTime(800, now);
                        gain.gain.setValueAtTime(0.1, now);
                        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.3);
                        osc.start(now);
                        osc.stop(now + 0.3);
                    }
                }
            }
        };

        window.onload = () => app.init();
    </script>
</body>
</html>
