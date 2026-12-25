<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Spice & Sails: Grand Bazaar of the Seven Seas</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;900&family=Crimson+Pro:ital,wght@0,400;0,600;1,400&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --teak-dark: #18100a;
            --teak-mid: #281910;
            --brass: #d4af37;
            --brass-light: #f3d474;
            --parchment-light: #f5ebd6;
            --parchment-mid: #e6d5b3;
            --parchment-dark: #cbb489;
            --sea-ink: #1e3547;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: radial-gradient(circle at 50% 30%, #2a1a10 0%, #160c07 75%, #0c0603 100%);
            color: #f4ebd8;
            min-height: 100vh;
            overflow-x: hidden;
            user-select: none;
        }

        .font-display { font-family: 'Cinzel', serif; }
        .font-lore { font-family: 'Crimson Pro', serif; }

        /* Wood & Brass Tabletop Frame */
        .teak-panel {
            background: linear-gradient(165deg, rgba(42, 26, 16, 0.96) 0%, rgba(23, 14, 8, 0.98) 100%);
            border: 1px solid rgba(212, 175, 55, 0.4);
            box-shadow: 0 10px 28px rgba(0, 0, 0, 0.65), inset 0 1px 0 rgba(255, 232, 165, 0.14);
            backdrop-filter: blur(8px);
        }

        /* Aged Parchment Card & Sea Chart */
        .parchment-surface {
            background: radial-gradient(circle at 50% 50%, #f7eedc 0%, #e7d6b5 72%, #d5be92 100%);
            color: #24170e;
            border: 2px solid #9c7834;
            box-shadow: inset 0 0 38px rgba(130, 92, 42, 0.35), 0 8px 24px rgba(0, 0, 0, 0.55);
        }

        .contract-card {
            background: linear-gradient(180deg, #faf3e4 0%, #eadbc0 100%);
            color: #26180f;
            border: 1.5px solid #b48d42;
            box-shadow: 0 4px 12px rgba(0,0,0,0.4), inset 0 0 12px rgba(170,130,70,0.2);
            transition: transform 0.16s ease, box-shadow 0.16s ease;
        }
        .contract-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 18px rgba(212, 175, 55, 0.3);
        }

        .btn-brass {
            background: linear-gradient(180deg, #5d3e1e 0%, #3a240f 100%);
            border: 1px solid #d4af37;
            color: #fce9a8;
            box-shadow: 0 3px 8px rgba(0, 0, 0, 0.45), inset 0 1px 0 rgba(255, 240, 180, 0.25);
            transition: all 0.15s ease;
        }
        .btn-brass:hover:not(:disabled) {
            background: linear-gradient(180deg, #775027 0%, #4d3115 100%);
            border-color: #f7db84;
            transform: translateY(-1px);
            box-shadow: 0 5px 14px rgba(212, 175, 55, 0.35);
        }
        .btn-brass:disabled {
            opacity: 0.42;
            cursor: not-allowed;
        }

        /* SVG Port & Route Interactivity */
        .port-node { cursor: pointer; transition: transform 0.15s ease; }
        .port-node:hover .port-ring { filter: brightness(1.18); }

        @keyframes pulseBeacon {
            0%, 100% { stroke-opacity: 0.95; r: 24; }
            50% { stroke-opacity: 0.35; r: 28; }
        }
        .reachable-beacon {
            animation: pulseBeacon 1.5s infinite ease-in-out;
        }

        @keyframes bobShip {
            0%, 100% { transform: translateY(0px) rotate(-1.5deg); }
            50% { transform: translateY(-2.5px) rotate(1.5deg); }
        }
        .ship-bob {
            animation: bobShip 2.4s infinite ease-in-out;
        }

        /* Wooden Cargo Cube 3D-feel */
        .cargo-cube {
            box-shadow: inset 1px 1px 1px rgba(255,255,255,0.45), inset -1.5px -1.5px 2px rgba(0,0,0,0.45), 0 2px 4px rgba(0,0,0,0.4);
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: rgba(20, 12, 7, 0.6); border-radius: 99px; }
        ::-webkit-scrollbar-thumb { background: rgba(212, 175, 55, 0.42); border-radius: 99px; }
        ::-webkit-scrollbar-thumb:hover { background: rgba(212, 175, 55, 0.78); }
    </style>
</head>
<body class="flex flex-col justify-between">

    <!-- ==================== TOP BRASS & TEAK HEADER BAR ==================== -->
    <header class="teak-panel border-x-0 border-t-0 px-3 sm:px-6 py-2.5 z-20 sticky top-0">
        <div class="max-w-[1480px] mx-auto flex flex-wrap items-center justify-between gap-2">
            <!-- Brand & Round Indicator -->
            <div class="flex items-center gap-3">
                <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-amber-500/30 to-amber-950 border border-amber-400/60 flex items-center justify-center shadow-inner">
                    <svg class="w-5 h-5 text-amber-300" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9">
                        <circle cx="12" cy="12" r="9"/>
                        <polygon points="12 5 14.5 11.5 21 12 14.5 14.5 12 21 9.5 14.5 3 12 9.5 11.5" fill="currentColor" fill-opacity="0.35"/>
                    </svg>
                </div>
                <div>
                    <div class="flex items-center gap-2">
                        <h1 class="font-display text-base sm:text-lg font-black tracking-wider text-amber-300">SPICE & SAILS</h1>
                        <span id="hdr-round-badge" class="hidden text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-amber-950 border border-amber-500/40 text-amber-200">Round 1</span>
                        <span id="hdr-endgame-badge" class="hidden text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-red-950 border border-red-400 text-red-200 animate-pulse">FINAL ROUND!</span>
                    </div>
                    <p id="hdr-subtitle" class="text-[11px] text-amber-200/70 hidden sm:block">Grand Bazaar of the Seven Seas — Eurogame Strategy</p>
                </div>
            </div>

            <!-- Active Captain Status & Action Pips (In-Game) -->
            <div id="in-game-hud" class="hidden flex flex-wrap items-center gap-2 sm:gap-3">
                <div class="flex items-center gap-2 px-3 py-1 rounded-xl bg-stone-950/90 border border-amber-500/50">
                    <span id="hud-captain-dot" class="w-2.5 h-2.5 rounded-full bg-blue-400"></span>
                    <span id="hud-captain-name" class="font-display text-xs sm:text-sm font-bold text-amber-200">Captain</span>
                </div>

                <!-- Action Points (3 AP per turn) -->
                <div class="flex items-center gap-1.5 px-2.5 py-1 rounded-xl bg-amber-950/85 border border-amber-400/50" title="Actions remaining this turn">
                    <span class="text-[11px] font-bold uppercase tracking-wider text-amber-300">Actions</span>
                    <div id="hud-ap-pips" class="flex items-center gap-1"></div>
                </div>

                <!-- Ducats, Prestige & Cargo Hold Count -->
                <div class="flex items-center gap-2.5 sm:gap-3 px-3 py-1 rounded-xl bg-stone-950/85 border border-stone-700/80 text-xs">
                    <div class="flex items-center gap-1" title="Gold Ducats">
                        <span>🪙</span>
                        <span id="hud-ducats" class="font-bold text-amber-300">12</span>
                        <span class="text-[10px] text-stone-400">Ducats</span>
                    </div>
                    <div class="h-3.5 w-[1px] bg-stone-700"></div>
                    <div class="flex items-center gap-1" title="Prestige Victory Points">
                        <span>🏆</span>
                        <span id="hud-prestige" class="font-bold text-yellow-200">0</span>
                        <span id="hud-target-vp" class="text-[10px] text-stone-400">/35 VP</span>
                    </div>
                    <div class="h-3.5 w-[1px] bg-stone-700"></div>
                    <div class="flex items-center gap-1" title="Ship Cargo Hold">
                        <span>📦</span>
                        <span id="hud-cargo-count" class="font-bold text-emerald-300">0/4</span>
                    </div>
                </div>
            </div>

            <!-- Utility Controls -->
            <div class="flex items-center gap-1.5">
                <button onclick="toggleRulesModal()" class="px-2.5 py-1.5 rounded-lg bg-stone-900/90 hover:bg-stone-800 border border-amber-500/35 text-xs font-medium text-amber-200 transition" title="Captain's Logbook & Rules">
                    📖 <span class="hidden sm:inline">Logbook</span>
                </button>
                <button id="btn-ambience" onclick="toggleAmbience()" class="px-2.5 py-1.5 rounded-lg bg-stone-900/90 hover:bg-stone-800 border border-amber-500/35 text-xs text-amber-200 transition" title="Toggle Ocean Waves Ambience">
                    🌊
                </button>
                <button id="btn-sound" onclick="toggleSound()" class="px-2.5 py-1.5 rounded-lg bg-stone-900/90 hover:bg-stone-800 border border-amber-500/35 text-xs text-amber-200 transition" title="Toggle Tabletop Sound Effects">
                    🔊
                </button>
                <button id="btn-lobby" onclick="returnToLobby()" class="hidden px-2.5 py-1.5 rounded-lg bg-stone-900/90 hover:bg-red-950/80 border border-stone-700 hover:border-red-500/50 text-xs text-stone-300 transition" title="Return to Setup">
                    ⌂
                </button>
            </div>
        </div>
    </header>

    <!-- ==================== MAIN CONTAINER ==================== -->
    <main class="flex-grow flex flex-col max-w-[1480px] w-full mx-auto px-2 sm:px-5 py-3 gap-3">

        <!-- ==================== 1. LOBBY & SETUP SCREEN ==================== -->
        <section id="lobby-screen" class="my-auto max-w-4xl w-full mx-auto teak-panel rounded-2xl p-5 sm:p-8">
            <div class="text-center border-b border-amber-500/25 pb-5 mb-6">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-950/85 border border-amber-500/40 text-[11px] font-bold uppercase tracking-widest text-amber-300 mb-2">
                    🧭 Maritime Trading • Route Networks • Guild Contracts
                </div>
                <h2 class="font-display text-2xl sm:text-4xl font-black text-amber-200 tracking-wide">SPICE & SAILS: GRAND BAZAAR</h2>
                <p class="font-lore italic text-base sm:text-lg text-amber-100/80 mt-1">Chart the Seven Seas, exploit shifting port markets, build trading posts, and fulfill royal merchant contracts.</p>
            </div>

            <div class="space-y-6">
                <!-- Mode & Player Count -->
                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-bold uppercase tracking-wider text-amber-300/90 mb-2">1. Choose Game Mode</label>
                        <div class="grid grid-cols-2 gap-2.5" id="mode-btns">
                            <button type="button" onclick="setSetupMode('AI')" data-val="AI" class="setup-mode-btn p-3 rounded-xl border-2 border-amber-400 bg-amber-500/15 text-left transition">
                                <div class="font-display font-bold text-sm text-amber-200">🤖 Vs. AI Captains</div>
                                <div class="text-[11px] text-amber-100/70 mt-0.5">Face 1–3 clever merchant rivals</div>
                            </button>
                            <button type="button" onclick="setSetupMode('PVP')" data-val="PVP" class="setup-mode-btn p-3 rounded-xl border border-stone-700 bg-stone-950/60 hover:border-amber-400/50 text-left transition">
                                <div class="font-display font-bold text-sm text-stone-200">👥 Local Pass & Play</div>
                                <div class="text-[11px] text-stone-400 mt-0.5">2–4 Captains on one tabletop</div>
                            </button>
                        </div>
                    </div>

                    <div>
                        <label class="block text-xs font-bold uppercase tracking-wider text-amber-300/90 mb-2">2. Total Captains at Table</label>
                        <div class="grid grid-cols-3 gap-2" id="count-btns">
                            <button type="button" onclick="setSetupCount(2)" data-val="2" class="setup-count-btn py-2.5 px-2 rounded-xl border border-stone-700 bg-stone-950/60 text-center transition">
                                <div class="font-bold text-xs text-stone-200">2 Captains</div>
                                <div class="text-[10px] text-stone-400">1v1 Duel</div>
                            </button>
                            <button type="button" onclick="setSetupCount(3)" data-val="3" class="setup-count-btn py-2.5 px-2 rounded-xl border-2 border-amber-400 bg-amber-500/15 text-center transition">
                                <div class="font-bold text-xs text-amber-300">3 Captains</div>
                                <div class="text-[10px] text-amber-100/75">Classic Trio</div>
                            </button>
                            <button type="button" onclick="setSetupCount(4)" data-val="4" class="setup-count-btn py-2.5 px-2 rounded-xl border border-stone-700 bg-stone-950/60 text-center transition">
                                <div class="font-bold text-xs text-stone-200">4 Captains</div>
                                <div class="text-[10px] text-stone-400">Grand Bazaar</div>
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Victory Length & Starting Guild Boon -->
                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-bold uppercase tracking-wider text-amber-300/90 mb-2">3. Voyage Length (Prestige Target)</label>
                        <div class="grid grid-cols-2 gap-2.5" id="target-btns">
                            <button type="button" onclick="setSetupTarget(25)" data-val="25" class="setup-target-btn p-2.5 rounded-xl border border-stone-700 bg-stone-950/60 text-left transition">
                                <div class="font-bold text-xs text-stone-200">⚡ Swift Voyage (25 VP)</div>
                                <div class="text-[10px] text-stone-400">or 4 Guild Contracts</div>
                            </button>
                            <button type="button" onclick="setSetupTarget(35)" data-val="35" class="setup-target-btn p-2.5 rounded-xl border-2 border-amber-400 bg-amber-500/15 text-left transition">
                                <div class="font-bold text-xs text-amber-300">👑 Grand Empire (35 VP)</div>
                                <div class="text-[10px] text-amber-100/75">or 5 Guild Contracts</div>
                            </button>
                        </div>
                    </div>

                    <div>
                        <label class="block text-xs font-bold uppercase tracking-wider text-amber-300/90 mb-2">4. Captain Name & Hazard Dice</label>
                        <div class="flex items-center gap-2">
                            <input type="text" id="setup-p1-name" value="Captain Vance" maxlength="16" placeholder="Your Captain Name"
                                class="flex-grow px-3 py-2.5 rounded-xl bg-stone-950/90 border border-stone-700 focus:border-amber-400 focus:outline-none text-xs sm:text-sm text-amber-100">
                            <label class="flex items-center gap-1.5 px-3 py-2.5 rounded-xl bg-stone-950/80 border border-stone-700 text-xs text-amber-200 cursor-pointer shrink-0" title="Roll Sea Event Dice on long voyages (Trade Winds or Pirate Raids)">
                                <input type="checkbox" id="setup-hazards" checked class="accent-amber-500">
                                <span>🎲 Sea Events</span>
                            </label>
                        </div>
                    </div>
                </div>

                <!-- Rival Captains Preview -->
                <div class="p-3.5 rounded-xl bg-stone-950/75 border border-amber-500/20">
                    <div class="text-[11px] font-bold uppercase tracking-wider text-amber-300/80 mb-2">Table Roster Preview</div>
                    <div id="roster-preview" class="grid grid-cols-2 sm:grid-cols-4 gap-2 text-xs">
                        <!-- Dynamically rendered -->
                    </div>
                </div>

                <div class="flex justify-end pt-1">
                    <button onclick="startGame()" class="w-full sm:w-auto px-8 py-3.5 rounded-xl btn-brass font-display font-bold text-sm sm:text-base tracking-wider flex items-center justify-center gap-2 shadow-xl">
                        <span>⛵</span>
                        <span>SET SAIL FOR THE BAZAAR</span>
                    </button>
                </div>
            </div>
        </section>

        <!-- ==================== 2. ACTIVE BOARD GAME TABLETOP ==================== -->
        <section id="board-screen" class="hidden flex-grow flex flex-col lg:grid lg:grid-cols-12 gap-3">

            <!-- LEFT / CENTER: Nautical Sea Chart + Guild Contract Market Row (8 cols) -->
            <div class="lg:col-span-8 xl:col-span-8 flex flex-col gap-3">

                <!-- Live Standings Strip -->
                <div id="standings-bar" class="teak-panel rounded-xl px-3 py-2 flex flex-wrap items-center justify-between gap-2 text-xs">
                    <!-- Captain score pills injected dynamically -->
                </div>

                <!-- Aged Parchment Sea Chart SVG Board -->
                <div class="relative flex-grow min-h-[370px] sm:min-h-[450px] parchment-surface rounded-2xl overflow-hidden p-1">
                    <svg id="sea-chart-svg" class="w-full h-full max-h-[510px]" viewBox="0 0 860 520" preserveAspectRatio="xMidYMid meet">
                        <defs>
                            <filter id="tokenShadow" x="-20%" y="-20%" width="140%" height="140%">
                                <feDropShadow dx="0" dy="2.5" stdDeviation="2" flood-color="#1a0f08" flood-opacity="0.5"/>
                            </filter>
                            <pattern id="seaGrid" width="60" height="60" patternUnits="userSpaceOnUse">
                                <path d="M 60 0 L 0 0 0 60" fill="none" stroke="#8b6f47" stroke-width="0.45" stroke-opacity="0.28"/>
                            </pattern>
                        </defs>
                        <!-- Parchment Lat/Long Grid -->
                        <rect width="860" height="520" fill="url(#seaGrid)" />
                        <!-- Decorative Compass Rose & Rhumb Lines Layer -->
                        <g id="chart-decor-layer"></g>
                        <!-- Sea Lanes Layer -->
                        <g id="chart-lanes-layer"></g>
                        <!-- Archipelago Islands & Ports Layer -->
                        <g id="chart-ports-layer"></g>
                        <!-- Trading Posts & Fleet Ships Layer -->
                        <g id="chart-tokens-layer"></g>
                    </svg>

                    <!-- Sea Region Labels & Legend Overlay -->
                    <div class="hidden sm:flex absolute bottom-2 left-2.5 px-2.5 py-1 rounded-lg bg-amber-950/90 border border-amber-600/40 text-[10px] text-amber-100 items-center gap-3 shadow">
                        <span>⛵ Click glowing port to Sail</span>
                        <span>🏠 Trading Post (+2🪙/turn)</span>
                        <span>💨 Trade Wind (+1 Free Move)</span>
                        <span>🏴‍☠️ Pirate Waters (2+ Cannon safe)</span>
                    </div>
                </div>

                <!-- Guild Contract Market Row (4 Face-Up Contract Cards) -->
                <div class="teak-panel rounded-2xl p-3">
                    <div class="flex items-center justify-between mb-2">
                        <div class="flex items-center gap-2">
                            <span class="text-sm">📜</span>
                            <h3 class="font-display text-xs sm:text-sm font-bold uppercase tracking-wider text-amber-300">Royal Guild Contracts (Deliver Cargo to Target Port)</h3>
                        </div>
                        <span class="text-[11px] text-amber-200/75">Fulfilling a contract costs <strong>0 AP</strong> while docked at the target port!</span>
                    </div>
                    <div id="contracts-row" class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-2.5">
                        <!-- 4 Contract Cards injected dynamically -->
                    </div>
                </div>
            </div>

            <!-- RIGHT SIDEBAR: Port Market, Vessel Hold & Shipyard, Captain's Log (4 cols) -->
            <div class="lg:col-span-4 xl:col-span-4 flex flex-col gap-3">

                <!-- Docked Port Bazaar & Action Panel -->
                <div class="teak-panel rounded-2xl p-3.5">
                    <div class="flex items-center justify-between border-b border-amber-500/25 pb-2 mb-2.5">
                        <div>
                            <span class="text-[10px] font-bold uppercase tracking-wider text-amber-400">Current Harbor</span>
                            <h3 id="port-title" class="font-display text-base font-bold text-amber-100">Port Royal</h3>
                        </div>
                        <span id="port-region-badge" class="text-[10px] px-2 py-0.5 rounded-full bg-amber-950 border border-amber-500/40 text-amber-200">Western Reach</span>
                    </div>

                    <p id="port-desc" class="text-[11px] text-stone-300 mb-2.5 italic">Bustling colonial port famous for sugar plantations and naval shipyards.</p>

                    <!-- Dynamic Supply & Demand Commodity Table -->
                    <div class="mb-3">
                        <div class="flex items-center justify-between text-[10px] font-bold uppercase tracking-wider text-amber-300/80 mb-1.5">
                            <span>Port Bazaar (Buy / Sell = 1 AP)</span>
                            <span>Local Stock</span>
                        </div>
                        <div id="port-market-list" class="space-y-1.5">
                            <!-- 5 Goods rows injected dynamically -->
                        </div>
                    </div>

                    <!-- Port Construction & Vessel Upgrade Actions -->
                    <div class="grid grid-cols-2 gap-2 pt-2 border-t border-amber-500/20">
                        <button id="btn-build-post" onclick="buildTradingPost()" class="p-2 rounded-xl btn-brass text-left text-[11px] flex flex-col justify-between">
                            <span class="font-bold">🏠 Build Trading Post</span>
                            <span id="build-post-cost" class="text-[10px] opacity-85">6🪙 + 1 Timber • 1 AP</span>
                        </button>
                        <button onclick="toggleShipyardModal()" class="p-2 rounded-xl btn-brass text-left text-[11px] flex flex-col justify-between">
                            <span class="font-bold">⚓ Shipyard & Crew</span>
                            <span class="text-[10px] opacity-85">Upgrade Hold, Sails & Officers</span>
                        </button>
                    </div>
                </div>

                <!-- Captain's Vessel & Cargo Hold -->
                <div class="teak-panel rounded-2xl p-3.5">
                    <div class="flex items-center justify-between border-b border-amber-500/25 pb-2 mb-2">
                        <h3 class="font-display text-xs font-bold uppercase tracking-wider text-amber-300">Flagship Hold & Officers</h3>
                        <span id="ship-stats-pill" class="text-[11px] text-amber-200">⛵ Speed 1 • 🛡️ Cannon 1</span>
                    </div>

                    <!-- Visual Wooden Cargo Crates -->
                    <div id="cargo-hold-slots" class="flex flex-wrap items-center gap-1.5 min-h-[38px] p-2 rounded-xl bg-stone-950/80 border border-stone-800 mb-2">
                        <!-- Wooden cargo cubes rendered here -->
                    </div>

                    <!-- Hired Officers & End Turn Button -->
                    <div class="flex items-center justify-between gap-2">
                        <div id="hired-officers-list" class="flex flex-wrap gap-1 text-[10px] text-amber-200/80">
                            <span class="italic text-stone-400">No specialist officers hired</span>
                        </div>
                        <button id="btn-end-turn" onclick="endTurn()" class="px-4 py-2 rounded-xl btn-brass font-display font-bold text-xs tracking-wider shrink-0">
                            ⏳ END TURN
                        </button>
                    </div>
                </div>

                <!-- Voyage Chronicle Log -->
                <div class="teak-panel rounded-2xl flex flex-col flex-grow overflow-hidden min-h-[145px] max-h-[210px]">
                    <div class="px-3.5 py-2 border-b border-amber-500/20 flex items-center justify-between bg-stone-950/50">
                        <span class="font-display text-[11px] font-bold uppercase tracking-wider text-amber-300">Voyage Chronicle</span>
                        <span class="text-[10px] text-stone-400">Live Ledger</span>
                    </div>
                    <div id="voyage-log" class="flex-grow overflow-y-auto p-2.5 space-y-1.5 text-[11px]">
                        <!-- Events injected dynamically -->
                    </div>
                </div>

            </div>
        </section>

        <!-- ==================== 3. VICTORY & FINAL SCORING SCREEN ==================== -->
        <section id="victory-screen" class="hidden my-auto max-w-3xl w-full mx-auto parchment-surface rounded-2xl p-6 sm:p-8 text-center">
            <div class="text-5xl mb-2">🏆</div>
            <div class="inline-block text-xs font-bold uppercase tracking-widest px-3 py-1 rounded-full bg-amber-900 text-amber-100 mb-2">GRAND BAZAAR CHAMPION</div>
            <h2 id="vic-winner-title" class="font-display text-2xl sm:text-4xl font-black text-stone-900">CAPTAIN VANCE CLAIMS THE SEAS!</h2>
            <p id="vic-winner-sub" class="font-lore italic text-base sm:text-lg text-stone-800 mt-1 mb-5">Final round complete — endgame network, contract, and treasury bonuses tallied!</p>

            <div id="final-scoreboard" class="space-y-2.5 mb-6 text-left">
                <!-- Ranked player scorecards injected dynamically -->
            </div>

            <div class="flex flex-wrap justify-center gap-3">
                <button onclick="startGame()" class="px-6 py-3 rounded-xl btn-brass font-display font-bold text-sm tracking-wider">
                    ↻ NEW VOYAGE
                </button>
                <button onclick="returnToLobby()" class="px-5 py-3 rounded-xl bg-stone-800 hover:bg-stone-700 text-amber-100 font-semibold text-sm transition">
                    ⚙️ CHANGE SETTINGS
                </button>
            </div>
        </section>

    </main>

    <!-- ==================== MODALS ==================== -->

    <!-- Shipyard & Crew Hiring Modal -->
    <div id="shipyard-modal" class="hidden fixed inset-0 z-50 bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="teak-panel rounded-2xl max-w-2xl w-full p-5 sm:p-6 max-h-[88vh] overflow-y-auto">
            <div class="flex items-center justify-between border-b border-amber-500/30 pb-3 mb-4">
                <div>
                    <h3 class="font-display text-lg sm:text-xl font-bold text-amber-300">⚓ Royal Shipyard & Tavern Crew</h3>
                    <p class="text-xs text-stone-300">Upgrades and specialist officers permanently empower your flagship. (Costs 1 AP + Ducats)</p>
                </div>
                <button onclick="toggleShipyardModal()" class="text-stone-400 hover:text-white text-xl px-2">✕</button>
            </div>
            <div id="shipyard-options" class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <!-- Upgrades & Crew cards injected dynamically -->
            </div>
        </div>
    </div>

    <!-- Pass & Play Curtain Modal -->
    <div id="pass-modal" class="hidden fixed inset-0 z-50 bg-stone-950/95 backdrop-blur-md flex items-center justify-center p-4">
        <div class="teak-panel rounded-2xl max-w-md w-full p-6 text-center">
            <div class="text-4xl mb-2">🧭</div>
            <h3 id="pass-captain-title" class="font-display text-xl font-bold text-amber-300">Captain's Turn</h3>
            <p class="text-xs text-stone-300 mt-1 mb-5">Pass the helm to the next Merchant Captain before inspecting their cargo hold and ducats.</p>
            <button onclick="dismissPassModal()" class="w-full py-3 rounded-xl btn-brass font-display font-bold text-sm tracking-wider">
                TAKE THE HELM
            </button>
        </div>
    </div>

    <!-- Captain's Logbook / How-To-Play Modal -->
    <div id="rules-modal" class="hidden fixed inset-0 z-50 bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="parchment-surface rounded-2xl max-w-2xl w-full p-5 sm:p-6 max-h-[88vh] overflow-y-auto">
            <div class="flex items-center justify-between border-b border-amber-800/30 pb-3 mb-4">
                <h3 class="font-display text-xl font-bold text-stone-900">📖 Captain's Logbook — Rules & Strategy</h3>
                <button onclick="toggleRulesModal()" class="text-stone-700 hover:text-black text-xl font-bold px-2">✕</button>
            </div>
            <div class="space-y-3.5 text-xs sm:text-sm text-stone-800 leading-relaxed">
                <div>
                    <h4 class="font-display font-bold text-amber-950 text-base">🏆 Objective & Endgame Trigger</h4>
                    <p class="mt-0.5">Race to build the greatest maritime trade empire! When any Captain reaches the <strong>Prestige Target</strong> (25 or 35 VP) OR completes <strong>5 Guild Contracts</strong>, the current round finishes evenly and final bonuses are awarded:</p>
                    <ul class="list-disc pl-5 mt-1 space-y-0.5">
                        <li><strong>Longest Connected Trade Network:</strong> +5 Prestige VP</li>
                        <li><strong>Most Guild Contracts Fulfilled:</strong> +4 Prestige VP</li>
                        <li><strong>Treasury Bonus:</strong> +1 Prestige VP per 10 Gold Ducats</li>
                    </ul>
                </div>
                <div>
                    <h4 class="font-display font-bold text-amber-950 text-base">⚡ Turn Structure (3 Actions per Turn)</h4>
                    <ul class="list-disc pl-5 mt-1 space-y-1">
                        <li><strong>Sail (1 AP):</strong> Click any connected glowing port on the sea chart. Base ships sail 1 sea lane per AP (2 lanes with Rigging Upgrade or Trade Winds!).</li>
                        <li><strong>Trade Goods (1 AP):</strong> Buy or sell wooden cargo crates at your current port. Buying reduces local supply and raises prices; selling increases supply and lowers prices!</li>
                        <li><strong>Build Trading Post (1 AP):</strong> Establish a permanent outpost (6🪙 + 1 Timber crate) for +2 VP immediately, +2🪙 passive income each turn, and connected route network scoring.</li>
                        <li><strong>Shipyard & Crew (1 AP):</strong> Expand your Cargo Hold (up to 8 crates), upgrade Sails/Cannons, or hire specialist officers.</li>
                        <li><strong>Fulfill Guild Contract (0 AP):</strong> Whenever docked at a contract's target port with the required goods in your hold, click <em>Deliver</em> for massive Prestige VP and Ducats!</li>
                    </ul>
                </div>
            </div>
        </div>
    </div>

    <!-- Toast Notification -->
    <div id="toast-box" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 pointer-events-none opacity-0 transition-all duration-300">
        <div id="toast-msg" class="px-4 py-2 rounded-xl bg-stone-950/95 border border-amber-400/70 text-amber-200 text-xs sm:text-sm font-medium shadow-2xl">
            Notification
        </div>
    </div>

    <script>
        /* ==========================================================================
           1. WEB AUDIO API TABLETOP & MARITIME SOUND SYNTHESIZER
           ========================================================================== */
        const AudioEngine = {
            ctx: null,
            muted: false,
            ambienceOn: false,
            ambienceNode: null,
            init() {
                if (!this.ctx) {
                    const AC = window.AudioContext || window.webkitAudioContext;
                    if (AC) this.ctx = new AC();
                }
            },
            play(sfx) {
                if (this.muted) return;
                this.init();
                if (!this.ctx) return;
                if (this.ctx.state === 'suspended') this.ctx.resume();

                const now = this.ctx.currentTime;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.connect(gain);
                gain.connect(this.ctx.destination);

                if (sfx === 'cube') {
                    // Wooden cargo cube clack
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(320, now);
                    osc.frequency.exponentialRampToValueAtTime(110, now + 0.055);
                    gain.gain.setValueAtTime(0.2, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.06);
                    osc.start(now);
                    osc.stop(now + 0.065);
                } else if (sfx === 'coin') {
                    // Brass Ducat clink
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(1320, now);
                    osc.frequency.setValueAtTime(1760, now + 0.05);
                    gain.gain.setValueAtTime(0.14, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.2);
                    osc.start(now);
                    osc.stop(now + 0.21);
                } else if (sfx === 'bell') {
                    // Ship brass bell chime
                    [880, 1318.5].forEach((f, i) => {
                        const o = this.ctx.createOscillator();
                        const g = this.ctx.createGain();
                        o.type = 'sine';
                        o.frequency.setValueAtTime(f, now + i * 0.08);
                        g.gain.setValueAtTime(0.15, now + i * 0.08);
                        g.gain.exponentialRampToValueAtTime(0.001, now + i * 0.08 + 0.45);
                        o.connect(g);
                        g.connect(this.ctx.destination);
                        o.start(now + i * 0.08);
                        o.stop(now + i * 0.08 + 0.46);
                    });
                } else if (sfx === 'sail') {
                    // Parchment & wind whoosh
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(160, now);
                    osc.frequency.exponentialRampToValueAtTime(280, now + 0.14);
                    gain.gain.setValueAtTime(0.12, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.16);
                    osc.start(now);
                    osc.stop(now + 0.17);
                }
            },
            toggleWaves() {
                this.init();
                if (!this.ctx) return;
                if (this.ambienceOn) {
                    if (this.ambienceNode) {
                        this.ambienceNode.stop();
                        this.ambienceNode.disconnect();
                        this.ambienceNode = null;
                    }
                    this.ambienceOn = false;
                } else {
                    if (this.ctx.state === 'suspended') this.ctx.resume();
                    const bufferSize = this.ctx.sampleRate * 3;
                    const buffer = this.ctx.createBuffer(1, bufferSize, this.ctx.sampleRate);
                    const data = buffer.getChannelData(0);
                    for (let i = 0; i < bufferSize; i++) {
                        data[i] = (Math.random() * 2 - 1) * 0.12;
                    }
                    const noise = this.ctx.createBufferSource();
                    noise.buffer = buffer;
                    noise.loop = true;

                    const filter = this.ctx.createBiquadFilter();
                    filter.type = 'lowpass';
                    filter.frequency.value = 340;

                    const gain = this.ctx.createGain();
                    gain.gain.value = 0.08;

                    noise.connect(filter);
                    filter.connect(gain);
                    gain.connect(this.ctx.destination);
                    noise.start();
                    this.ambienceNode = noise;
                    this.ambienceOn = true;
                }
                return this.ambienceOn;
            }
        };

        function toggleSound() {
            AudioEngine.muted = !AudioEngine.muted;
            document.getElementById('btn-sound').textContent = AudioEngine.muted ? '🔇' : '🔊';
            showToast(AudioEngine.muted ? 'Sound effects muted' : 'Sound effects enabled');
        }

        function toggleAmbience() {
            const active = AudioEngine.toggleWaves();
            document.getElementById('btn-ambience').classList.toggle('border-amber-400', active);
            showToast(active ? 'Ocean wave ambience enabled' : 'Ocean wave ambience stopped');
        }

        /* ==========================================================================
           2. GOODS, PORTS, SEA LANES, UPGRADES & AI CAPTAIN DEFINITIONS
           ========================================================================== */
        const GOODS = {
            SPICE: { id: 'SPICE', name: 'Saffron Spice', short: 'Spice', color: '#dc2626', bgClass: 'bg-red-600', textClass: 'text-red-300', basePrice: 4 },
            SILK: { id: 'SILK', name: 'Imperial Silk', short: 'Silk', color: '#9333ea', bgClass: 'bg-purple-600', textClass: 'text-purple-300', basePrice: 5 },
            TEA: { id: 'TEA', name: 'Emerald Tea', short: 'Tea', color: '#059669', bgClass: 'bg-emerald-600', textClass: 'text-emerald-300', basePrice: 3 },
            PEARL: { id: 'PEARL', name: 'Golden Pearls', short: 'Pearls', color: '#d97706', bgClass: 'bg-amber-500', textClass: 'text-amber-300', basePrice: 6 },
            TIMBER: { id: 'TIMBER', name: 'Ironwood Timber', short: 'Timber', color: '#475569', bgClass: 'bg-slate-500', textClass: 'text-slate-300', basePrice: 3 }
        };

        const PORTS = [
            { id: 'PORT_ROYAL', name: 'Port Royal', region: 'Western Reach', x: 115, y: 155, specialty: 'TIMBER', demand: 'SILK', desc: 'Colonial bastion rich in shipwright timber, hungry for eastern silks.' },
            { id: 'IRONHOLD', name: 'Ironhold Bay', region: 'Northern Fjords', x: 245, y: 78, specialty: 'TIMBER', demand: 'SPICE', desc: 'Forested granite harbor exporting sturdy timber and naval iron.' },
            { id: 'MYRRH', name: 'Myrrh Coast', region: 'Western Reach', x: 140, y: 365, specialty: 'SPICE', demand: 'TEA', desc: 'Sun-baked dunes and aromatic bazaars overflowing with rare spices.' },
            { id: 'CORAL_COVE', name: 'Coral Cove', region: 'Emerald Straits', x: 315, y: 245, specialty: 'TEA', demand: 'PEARL', desc: 'Central crossroads archipelago sheltered by emerald reefs.' },
            { id: 'PEARL_ATOLL', name: 'Pearl Atoll', region: 'Southern Lagoon', x: 345, y: 425, specialty: 'PEARL', demand: 'TIMBER', desc: 'Turquoise lagoon divers harvest luminous golden pearls.' },
            { id: 'SAFFRON_ISLE', name: 'Saffron Isle', region: 'Emerald Straits', x: 510, y: 145, specialty: 'SPICE', demand: 'PEARL', desc: 'Terraced volcanic slopes producing the finest crimson saffron.' },
            { id: 'SUNKEN_SHOALS', name: 'Gilded Key', region: 'Southern Lagoon', x: 535, y: 335, specialty: 'PEARL', demand: 'SPICE', desc: 'Merchant freeport where treasure hunters trade pearls for spices.' },
            { id: 'JADE_HARBOR', name: 'Jade Harbor', region: 'Eastern Empire', x: 715, y: 115, specialty: 'SILK', demand: 'TIMBER', desc: 'Grand imperial metropolis famed for royal purple silks.' },
            { id: 'MIST_PAGODA', name: 'Mist Pagoda', region: 'Eastern Empire', x: 745, y: 285, specialty: 'TEA', demand: 'SILK', desc: 'Highland tea terraces shrouded in fragrant morning mist.' },
            { id: 'DRAGON_GATE', name: 'Dragon Gate', region: 'Eastern Empire', x: 695, y: 435, specialty: 'SILK', demand: 'TEA', desc: 'Fortified eastern strait linking distant silk caravans.' }
        ];

        const SEA_LANES = [
            { from: 'PORT_ROYAL', to: 'IRONHOLD', wind: false, pirate: false },
            { from: 'PORT_ROYAL', to: 'MYRRH', wind: true, pirate: false },
            { from: 'PORT_ROYAL', to: 'CORAL_COVE', wind: false, pirate: false },
            { from: 'IRONHOLD', to: 'CORAL_COVE', wind: false, pirate: false },
            { from: 'IRONHOLD', to: 'SAFFRON_ISLE', wind: true, pirate: true },
            { from: 'MYRRH', to: 'CORAL_COVE', wind: false, pirate: false },
            { from: 'MYRRH', to: 'PEARL_ATOLL', wind: false, pirate: true },
            { from: 'CORAL_COVE', to: 'PEARL_ATOLL', wind: false, pirate: false },
            { from: 'CORAL_COVE', to: 'SAFFRON_ISLE', wind: false, pirate: false },
            { from: 'CORAL_COVE', to: 'SUNKEN_SHOALS', wind: true, pirate: false },
            { from: 'PEARL_ATOLL', to: 'SUNKEN_SHOALS', wind: false, pirate: false },
            { from: 'SAFFRON_ISLE', to: 'JADE_HARBOR', wind: false, pirate: false },
            { from: 'SAFFRON_ISLE', to: 'SUNKEN_SHOALS', wind: false, pirate: false },
            { from: 'SUNKEN_SHOALS', to: 'MIST_PAGODA', wind: false, pirate: true },
            { from: 'SUNKEN_SHOALS', to: 'DRAGON_GATE', wind: false, pirate: false },
            { from: 'JADE_HARBOR', to: 'MIST_PAGODA', wind: true, pirate: false },
            { from: 'MIST_PAGODA', to: 'DRAGON_GATE', wind: false, pirate: false }
        ];

        const SHIPYARD_ITEMS = [
            { id: 'HOLD_UPGRADE', type: 'SHIP', name: 'Expanded Cargo Hold', icon: '📦', cost: 6, desc: 'Increases flagship capacity by +2 Cargo Crates (max 8).' },
            { id: 'SAIL_UPGRADE', type: 'SHIP', name: 'Clipper Silk Sails', icon: '⛵', cost: 7, desc: 'Increases Sail Speed to 2 Sea Lanes per 1 Action Point.' },
            { id: 'CANNON_UPGRADE', type: 'SHIP', name: 'Brass Broadside Cannons', icon: '💣', cost: 5, desc: 'Increases Cannon Defense (+1), repelling Pirate Waters.' },
            { id: 'NAVIGATOR', type: 'CREW', name: 'Hire Master Navigator', icon: '🧭', cost: 6, desc: 'Gain +1 Ducat every time you Sail along a Sea Lane.' },
            { id: 'BROKER', type: 'CREW', name: 'Hire Guild Negotiator', icon: '⚖️', cost: 8, desc: 'Gain +2 bonus Ducats whenever you fulfill a Guild Contract.' },
            { id: 'QUARTERMASTER', type: 'CREW', name: 'Hire Quartermaster', icon: '🧰', cost: 7, desc: 'Trading Posts generate +3🪙/turn instead of +2🪙/turn.' }
        ];

        const AI_RIVALS = [
            { name: 'Captain Blackwood', color: '#e11d48', trait: 'Ruthless Privateer' },
            { name: 'Lady Aurelia', color: '#10b981', trait: 'Silk Monopolist' },
            { name: 'Admiral Zheng', color: '#8b5cf6', trait: 'Network Architect' }
        ];

        /* ==========================================================================
           3. SETUP & GAME STATE
           ========================================================================== */
        let setupState = {
            mode: 'AI',
            playerCount: 3,
            targetVP: 35
        };

        let game = null;

        function setSetupMode(mode) {
            AudioEngine.play('cube');
            setupState.mode = mode;
            document.querySelectorAll('.setup-mode-btn').forEach(btn => {
                const active = btn.dataset.val === mode;
                btn.className = active
                    ? 'setup-mode-btn p-3 rounded-xl border-2 border-amber-400 bg-amber-500/15 text-left transition'
                    : 'setup-mode-btn p-3 rounded-xl border border-stone-700 bg-stone-950/60 hover:border-amber-400/50 text-left transition';
                btn.querySelector('div:first-child').className = active
                    ? 'font-display font-bold text-sm text-amber-200'
                    : 'font-display font-bold text-sm text-stone-200';
            });
            renderRosterPreview();
        }

        function setSetupCount(cnt) {
            AudioEngine.play('cube');
            setupState.playerCount = cnt;
            document.querySelectorAll('.setup-count-btn').forEach(btn => {
                const active = parseInt(btn.dataset.val, 10) === cnt;
                btn.className = active
                    ? 'setup-count-btn py-2.5 px-2 rounded-xl border-2 border-amber-400 bg-amber-500/15 text-center transition'
                    : 'setup-count-btn py-2.5 px-2 rounded-xl border border-stone-700 bg-stone-950/60 text-center transition';
                btn.querySelector('div:first-child').className = active
                    ? 'font-bold text-xs text-amber-300'
                    : 'font-bold text-xs text-stone-200';
            });
            renderRosterPreview();
        }

        function setSetupTarget(vp) {
            AudioEngine.play('cube');
            setupState.targetVP = vp;
            document.querySelectorAll('.setup-target-btn').forEach(btn => {
                const active = parseInt(btn.dataset.val, 10) === vp;
                btn.className = active
                    ? 'setup-target-btn p-2.5 rounded-xl border-2 border-amber-400 bg-amber-500/15 text-left transition'
                    : 'setup-target-btn p-2.5 rounded-xl border border-stone-700 bg-stone-950/60 text-left transition';
                btn.querySelector('div:first-child').className = active
                    ? 'font-bold text-xs text-amber-300'
                    : 'font-bold text-xs text-stone-200';
            });
        }

        function renderRosterPreview() {
            const p1Name = document.getElementById('setup-p1-name').value.trim() || 'Captain Vance';
            const colors = ['#3b82f6', '#e11d48', '#10b981', '#8b5cf6'];
            const container = document.getElementById('roster-preview');
            container.innerHTML = '';

            for (let i = 0; i < setupState.playerCount; i++) {
                const isHuman = (i === 0 || setupState.mode === 'PVP');
                const name = i === 0 ? p1Name : (setupState.mode === 'AI' ? AI_RIVALS[i - 1].name : `Captain ${i + 1}`);
                const sub = i === 0 ? 'Human Host' : (setupState.mode === 'AI' ? `AI • ${AI_RIVALS[i - 1].trait}` : 'Human Pass & Play');

                const div = document.createElement('div');
                div.className = 'p-2.5 rounded-lg bg-stone-900 border border-stone-700/80 flex items-center gap-2';
                div.innerHTML = `
                    <span class="w-3 h-3 rounded-full shrink-0" style="background:${colors[i]}"></span>
                    <div class="min-w-0">
                        <div class="font-bold text-amber-100 truncate">${name}</div>
                        <div class="text-[10px] text-stone-400 truncate">${sub}</div>
                    </div>
                `;
                container.appendChild(div);
            }
        }

        document.getElementById('setup-p1-name').addEventListener('input', renderRosterPreview);
        window.onload = () => {
            renderRosterPreview();
        };

        function showToast(msg) {
            const box = document.getElementById('toast-box');
            document.getElementById('toast-msg').textContent = msg;
            box.classList.remove('opacity-0');
            box.classList.add('opacity-100');
            clearTimeout(box._t);
            box._t = setTimeout(() => {
                box.classList.remove('opacity-100');
                box.classList.add('opacity-0');
            }, 2500);
        }

        function returnToLobby() {
            AudioEngine.play('cube');
            document.getElementById('lobby-screen').classList.remove('hidden');
            document.getElementById('board-screen').classList.add('hidden');
            document.getElementById('victory-screen').classList.add('hidden');
            document.getElementById('in-game-hud').classList.add('hidden');
            document.getElementById('hdr-round-badge').classList.add('hidden');
            document.getElementById('hdr-endgame-badge').classList.add('hidden');
            document.getElementById('btn-lobby').classList.add('hidden');
        }

        /* ==========================================================================
           4. INITIALIZE GAME WORLD, PORT MARKETS & GUILD CONTRACTS
           ========================================================================== */
        function startGame() {
            AudioEngine.play('bell');
            const p1Name = document.getElementById('setup-p1-name').value.trim() || 'Captain Vance';
            const hazardsEnabled = document.getElementById('setup-hazards').checked;
            const colors = ['#3b82f6', '#e11d48', '#10b981', '#8b5cf6'];
            const startPorts = ['PORT_ROYAL', 'JADE_HARBOR', 'MYRRH', 'DRAGON_GATE'];

            const players = [];
            for (let i = 0; i < setupState.playerCount; i++) {
                const isAI = (setupState.mode === 'AI' && i > 0);
                players.push({
                    id: i,
                    name: i === 0 ? p1Name : (isAI ? AI_RIVALS[i - 1].name : `Captain ${i + 1}`),
                    isAI,
                    color: colors[i],
                    portId: startPorts[i],
                    ducats: 12 + i, // Slight turn-order compensation in classic Eurogame style
                    prestige: 0,
                    ap: 3,
                    maxAp: 3,
                    cargo: [], // Array of good keys e.g. ['SPICE', 'TIMBER']
                    capacity: 4,
                    speed: 1,
                    cannon: 1,
                    officers: [], // ['NAVIGATOR', 'BROKER', 'QUARTERMASTER']
                    posts: [], // Array of portIds where player built a Trading Post
                    contractsDone: 0
                });
            }

            // Initialize dynamic port supply & demand markets
            const portMarkets = {};
            PORTS.forEach(p => {
                const stock = {};
                Object.keys(GOODS).forEach(gKey => {
                    if (gKey === p.specialty) stock[gKey] = 4; // Abundant -> cheap!
                    else if (gKey === p.demand) stock[gKey] = 0; // Scarce -> high payout!
                    else stock[gKey] = 2; // Balanced
                });
                portMarkets[p.id] = {
                    stock,
                    posts: [] // playerIds who own a trading post here
                };
            });

            game = {
                mode: setupState.mode,
                targetVP: setupState.targetVP,
                targetContracts: setupState.targetVP === 25 ? 4 : 5,
                hazardsEnabled,
                round: 1,
                turnIndex: 0,
                finalRoundTriggered: false,
                players,
                portMarkets,
                contracts: [],
                nextContractId: 1
            };

            // Deal 4 initial Guild Contracts
            for (let i = 0; i < 4; i++) {
                game.contracts.push(generateContract());
            }

            // Switch UI screens
            document.getElementById('lobby-screen').classList.add('hidden');
            document.getElementById('victory-screen').classList.add('hidden');
            document.getElementById('board-screen').classList.remove('hidden');
            document.getElementById('in-game-hud').classList.remove('hidden');
            document.getElementById('hdr-round-badge').classList.remove('hidden');
            document.getElementById('hdr-endgame-badge').classList.add('hidden');
            document.getElementById('btn-lobby').classList.remove('hidden');
            document.getElementById('hud-target-vp').textContent = `/${game.targetVP} VP`;

            document.getElementById('voyage-log').innerHTML = '';
            logVoyage(`⛵ <strong>The Grand Bazaar begins!</strong> First Captain to <strong>${game.targetVP} Prestige VP</strong> or <strong>${game.targetContracts} Guild Contracts</strong> triggers the final round.`, 'amber');

            beginCaptainTurn(0, true);
        }

        function generateContract() {
            const targetPort = PORTS[Math.floor(Math.random() * PORTS.length)];
            // Pick 2 or 3 required goods that are NOT the target port's own specialty
            const validGoods = Object.keys(GOODS).filter(g => g !== targetPort.specialty);
            const isLarge = Math.random() < 0.42;
            const reqCount = isLarge ? 3 : 2;
            const reqs = [];
            for (let i = 0; i < reqCount; i++) {
                reqs.push(validGoods[Math.floor(Math.random() * validGoods.length)]);
            }
            const vpReward = isLarge ? 6 : 4;
            const ducatReward = isLarge ? 8 : 5;

            return {
                id: game.nextContractId++,
                targetPortId: targetPort.id,
                targetPortName: targetPort.name,
                reqs,
                vp: vpReward,
                ducats: ducatReward
            };
        }

        function getGoodBuyPrice(portId, goodKey) {
            const base = GOODS[goodKey].basePrice;
            const stock = game.portMarkets[portId].stock[goodKey];
            // High stock lowers price; low stock raises price
            const delta = 2 - stock;
            return Math.max(1, base + delta);
        }

        function getGoodSellPrice(portId, goodKey) {
            const buy = getGoodBuyPrice(portId, goodKey);
            // Selling pays full market value (or +1 bonus if port specifically demands it)
            const port = PORTS.find(p => p.id === portId);
            return buy + (port.demand === goodKey ? 1 : 0);
        }

        /* ==========================================================================
           5. REACHABLE PORTS, SAILING, TRADING, BUILDING & CONTRACTS
           ========================================================================== */
        function getCurrentPlayer() {
            return game.players[game.turnIndex];
        }

        function getReachablePorts(player) {
            if (player.ap < 1) return [];
            const reachable = new Set();
            const visited = new Set([player.portId]);
            let frontier = [player.portId];

            for (let step = 1; step <= player.speed; step++) {
                const nextFrontier = [];
                frontier.forEach(currId => {
                    SEA_LANES.forEach(lane => {
                        let neighbor = null;
                        if (lane.from === currId) neighbor = lane.to;
                        else if (lane.to === currId) neighbor = lane.from;

                        if (neighbor && !visited.has(neighbor)) {
                            visited.add(neighbor);
                            reachable.add(neighbor);
                            nextFrontier.push(neighbor);

                            // Trade Wind bonus: if lane has wind and this was step 1, allow 1 bonus hop!
                            if (lane.wind && step === player.speed) {
                                SEA_LANES.forEach(wLane => {
                                    const wNext = wLane.from === neighbor ? wLane.to : (wLane.to === neighbor ? wLane.from : null);
                                    if (wNext && wNext !== player.portId) reachable.add(wNext);
                                });
                            }
                        }
                    });
                });
                frontier = nextFrontier;
            }
            return Array.from(reachable);
        }

        function sailToPort(destPortId) {
            const player = getCurrentPlayer();
            if (player.isAI) return;
            const reachable = getReachablePorts(player);
            if (!reachable.includes(destPortId)) {
                if (destPortId === player.portId) showToast('Your flagship is already docked at this port!');
                else showToast('Out of sailing range! Upgrade sails or sail along connected lanes.');
                return;
            }
            executeSail(player, destPortId);
        }

        function executeSail(player, destPortId) {
            const originPort = PORTS.find(p => p.id === player.portId);
            const destPort = PORTS.find(p => p.id === destPortId);
            const directLane = SEA_LANES.find(l =>
                (l.from === player.portId && l.to === destPortId) ||
                (l.to === player.portId && l.from === destPortId)
            );

            AudioEngine.play('sail');
            player.ap -= 1;
            player.portId = destPortId;

            let msg = `⛵ <strong>${player.name}</strong> sailed from ${originPort.name} to <strong>${destPort.name}</strong>.`;

            if (player.officers.includes('NAVIGATOR')) {
                player.ducats += 1;
                msg += ` (+1🪙 Navigator)`;
            }

            // Sea Event check if lane is Pirate Waters and hazards enabled
            if (game.hazardsEnabled && directLane && directLane.pirate) {
                const roll = Math.floor(Math.random() * 6) + 1 + player.cannon;
                if (roll >= 4) {
                    player.ducats += 2;
                    msg += ` 💣 Repelled pirates! (+2🪙 bounty)`;
                } else if (player.ducats >= 2) {
                    player.ducats -= 2;
                    msg += ` 🏴‍☠️ Ambushed by pirates! (-2🪙)`;
                }
            }

            logVoyage(msg, 'blue');
            updateAllUI();
        }

        function buyGood(goodKey) {
            const player = getCurrentPlayer();
            if (player.ap < 1) {
                showToast('Requires 1 Action Point!');
                return;
            }
            if (player.cargo.length >= player.capacity) {
                showToast('Cargo hold is full! Sell goods or upgrade hold at the Shipyard.');
                return;
            }
            const market = game.portMarkets[player.portId];
            if (market.stock[goodKey] <= 0) {
                showToast('Out of stock at this port!');
                return;
            }
            const price = getGoodBuyPrice(player.portId, goodKey);
            if (player.ducats < price) {
                showToast(`Requires ${price} Ducats!`);
                return;
            }

            AudioEngine.play('cube');
            player.ap -= 1;
            player.ducats -= price;
            market.stock[goodKey] -= 1;
            player.cargo.push(goodKey);

            logVoyage(`📦 <strong>${player.name}</strong> bought <strong>${GOODS[goodKey].name}</strong> for ${price}🪙.`, 'stone');
            updateAllUI();
        }

        function sellGood(goodKey) {
            const player = getCurrentPlayer();
            if (player.ap < 1) {
                showToast('Requires 1 Action Point!');
                return;
            }
            const idx = player.cargo.indexOf(goodKey);
            if (idx === -1) return;

            const payout = getGoodSellPrice(player.portId, goodKey);
            const market = game.portMarkets[player.portId];

            AudioEngine.play('coin');
            player.ap -= 1;
            player.cargo.splice(idx, 1);
            player.ducats += payout;
            market.stock[goodKey] = Math.min(5, market.stock[goodKey] + 1);

            logVoyage(`🪙 <strong>${player.name}</strong> sold <strong>${GOODS[goodKey].name}</strong> for <strong>+${payout}🪙</strong>!`, 'emerald');
            updateAllUI();
        }

        function buildTradingPost() {
            const player = getCurrentPlayer();
            const market = game.portMarkets[player.portId];
            if (market.posts.includes(player.id)) {
                showToast('You already operate a Trading Post in this port!');
                return;
            }
            if (player.ap < 1) {
                showToast('Requires 1 Action Point!');
                return;
            }
            const timberIdx = player.cargo.indexOf('TIMBER');
            if (player.ducats < 6 || timberIdx === -1) {
                showToast('Requires 6 Ducats + 1 Ironwood Timber crate in your hold!');
                return;
            }

            AudioEngine.play('bell');
            player.ap -= 1;
            player.ducats -= 6;
            player.cargo.splice(timberIdx, 1);
            market.posts.push(player.id);
            player.posts.push(player.portId);
            player.prestige += 2;

            const port = PORTS.find(p => p.id === player.portId);
            logVoyage(`🏠 <strong>${player.name}</strong> established a <strong>Trading Post</strong> in <strong>${port.name}</strong> (+2 Prestige VP, +2🪙/turn)!`, 'amber');
            checkEndgameTrigger(player);
            updateAllUI();
        }

        function canFulfillContract(player, contract) {
            if (player.portId !== contract.targetPortId) return false;
            const holdCopy = [...player.cargo];
            for (const reqGood of contract.reqs) {
                const foundIdx = holdCopy.indexOf(reqGood);
                if (foundIdx === -1) return false;
                holdCopy.splice(foundIdx, 1);
            }
            return true;
        }

        function fulfillContract(contractId) {
            const player = getCurrentPlayer();
            const cIndex = game.contracts.findIndex(c => c.id === contractId);
            if (cIndex === -1) return;
            const contract = game.contracts[cIndex];

            if (!canFulfillContract(player, contract)) {
                showToast(`Dock at ${contract.targetPortName} with all required cargo crates to deliver!`);
                return;
            }

            AudioEngine.play('bell');
            // Consume required cargo crates
            contract.reqs.forEach(reqGood => {
                const idx = player.cargo.indexOf(reqGood);
                if (idx !== -1) player.cargo.splice(idx, 1);
            });

            const brokerBonus = player.officers.includes('BROKER') ? 2 : 0;
            const totalDucats = contract.ducats + brokerBonus;
            player.ducats += totalDucats;
            player.prestige += contract.vp;
            player.contractsDone += 1;

            logVoyage(`📜 <strong>${player.name}</strong> fulfilled a Guild Contract at <strong>${contract.targetPortName}</strong> (+${contract.vp} 🏆 Prestige, +${totalDucats}🪙)!`, 'purple');

            // Replace fulfilled contract with a fresh one
            game.contracts[cIndex] = generateContract();
            checkEndgameTrigger(player);
            updateAllUI();
        }

        function buyShipyardItem(itemId) {
            const player = getCurrentPlayer();
            const item = SHIPYARD_ITEMS.find(i => i.id === itemId);
            if (!item) return;

            if (player.ap < 1) {
                showToast('Requires 1 Action Point!');
                return;
            }
            if (player.ducats < item.cost) {
                showToast(`Requires ${item.cost} Ducats!`);
                return;
            }
            if (item.id === 'HOLD_UPGRADE' && player.capacity >= 8) return;
            if (item.id === 'SAIL_UPGRADE' && player.speed >= 2) return;
            if (item.id === 'CANNON_UPGRADE' && player.cannon >= 3) return;
            if (item.type === 'CREW' && player.officers.includes(item.id)) return;

            AudioEngine.play('coin');
            player.ap -= 1;
            player.ducats -= item.cost;

            if (item.id === 'HOLD_UPGRADE') player.capacity += 2;
            else if (item.id === 'SAIL_UPGRADE') player.speed += 1;
            else if (item.id === 'CANNON_UPGRADE') player.cannon += 1;
            else player.officers.push(item.id);

            logVoyage(`⚓ <strong>${player.name}</strong> acquired <strong>${item.name}</strong>!`, 'amber');
            renderShipyardModal();
            updateAllUI();
        }

        /* ==========================================================================
           6. TURN CYCLING, PASSIVE INCOME, MARKET DRIFT & SMART AI
           ========================================================================== */
        function beginCaptainTurn(index, isFirstTurnOfGame = false) {
            game.turnIndex = index;
            const player = getCurrentPlayer();

            // Refresh 3 AP & collect passive Trading Post income
            player.ap = player.maxAp;
            if (!isFirstTurnOfGame && player.posts.length > 0) {
                const rate = player.officers.includes('QUARTERMASTER') ? 3 : 2;
                const income = player.posts.length * rate;
                player.ducats += income;
                logVoyage(`🪙 <strong>${player.name}</strong> collected +${income}🪙 from ${player.posts.length} Trading Post${player.posts.length > 1 ? 's' : ''}.`, 'amber');
            }

            updateAllUI();

            if (player.isAI) {
                setTimeout(() => runAICaptainTurn(player), 600);
            } else if (game.mode === 'PVP' && !isFirstTurnOfGame) {
                document.getElementById('pass-captain-title').textContent = `${player.name}'s Turn`;
                document.getElementById('pass-modal').classList.remove('hidden');
            }
        }

        function dismissPassModal() {
            AudioEngine.play('cube');
            document.getElementById('pass-modal').classList.add('hidden');
        }

        function endTurn() {
            AudioEngine.play('cube');
            const nextIndex = (game.turnIndex + 1) % game.players.length;

            // End of full round check
            if (nextIndex === 0) {
                if (game.finalRoundTriggered) {
                    concludeGameAndScore();
                    return;
                }
                game.round += 1;
                // Gentle market restock across ports every round
                PORTS.forEach(p => {
                    const spec = p.specialty;
                    if (game.portMarkets[p.id].stock[spec] < 4) {
                        game.portMarkets[p.id].stock[spec] += 1;
                    }
                });
            }

            beginCaptainTurn(nextIndex, false);
        }

        function checkEndgameTrigger(player) {
            if (!game.finalRoundTriggered && (player.prestige >= game.targetVP || player.contractsDone >= game.targetContracts)) {
                game.finalRoundTriggered = true;
                document.getElementById('hdr-endgame-badge').classList.remove('hidden');
                logVoyage(`🔔 <strong>FINAL ROUND TRIGGERED!</strong> ${player.name} reached ${player.prestige} VP / ${player.contractsDone} Contracts! Finish the round evenly.`, 'red');
            }
        }

        /* ==========================================================================
           7. SMART AI MERCHANT CAPTAIN ENGINE
           ========================================================================== */
        function runAICaptainTurn(ai) {
            if (!game || getCurrentPlayer().id !== ai.id) return;

            const stepInterval = setInterval(() => {
                // First check if AI can fulfill any contract at current port (0 AP)
                const readyContract = game.contracts.find(c => canFulfillContract(ai, c));
                if (readyContract) {
                    fulfillContract(readyContract.id);
                    return;
                }

                if (ai.ap <= 0) {
                    clearInterval(stepInterval);
                    setTimeout(() => endTurn(), 450);
                    return;
                }

                // 1. Sell any cargo in hold that isn't needed for a contract or sells at a profit (>= 4 Ducats)
                const port = PORTS.find(p => p.id === ai.portId);
                const sellableGood = ai.cargo.find(g => g === port.demand || getGoodSellPrice(ai.portId, g) >= 5);
                if (sellableGood) {
                    sellGood(sellableGood);
                    return;
                }

                // 2. Build a Trading Post if AI has >= 9 Ducats + Timber and hasn't built here
                if (ai.ducats >= 9 && ai.cargo.includes('TIMBER') && !game.portMarkets[ai.portId].posts.includes(ai.id)) {
                    buildTradingPost();
                    return;
                }

                // 3. Upgrade Sails or Cargo Hold if wealthy
                if (ai.speed < 2 && ai.ducats >= 11) {
                    buyShipyardItem('SAIL_UPGRADE');
                    return;
                }
                if (ai.capacity < 6 && ai.ducats >= 10) {
                    buyShipyardItem('HOLD_UPGRADE');
                    return;
                }

                // 4. Buy cheap specialty goods or goods needed for an active contract
                if (ai.cargo.length < ai.capacity) {
                    const neededGoods = new Set(game.contracts.flatMap(c => c.reqs));
                    const buyCand = Object.keys(GOODS).find(g =>
                        game.portMarkets[ai.portId].stock[g] > 0 &&
                        ai.ducats >= getGoodBuyPrice(ai.portId, g) &&
                        (neededGoods.has(g) || g === port.specialty) &&
                        g !== port.demand
                    );
                    if (buyCand) {
                        buyGood(buyCand);
                        return;
                    }
                }

                // 5. Sail toward a contract destination or high-demand port
                const reachable = getReachablePorts(ai);
                if (reachable.length > 0) {
                    // Prioritize port matching a fulfillable contract or demand for current cargo
                    let bestDest = reachable[Math.floor(Math.random() * reachable.length)];
                    for (const rId of reachable) {
                        const rPort = PORTS.find(p => p.id === rId);
                        if (game.contracts.some(c => c.targetPortId === rId && ai.cargo.some(g => c.reqs.includes(g)))) {
                            bestDest = rId;
                            break;
                        }
                        if (ai.cargo.includes(rPort.demand)) {
                            bestDest = rId;
                            break;
                        }
                    }
                    executeSail(ai, bestDest);
                    return;
                }

                // No productive action left -> end turn
                ai.ap = 0;
            }, 520);
        }

        /* ==========================================================================
           8. LONGEST CONNECTED TRADE NETWORK & FINAL ENDGAME SCORING
           ========================================================================== */
        function computeLargestNetwork(player) {
            if (player.posts.length === 0) return 0;
            const postSet = new Set(player.posts);
            const visited = new Set();
            let maxComponent = 0;

            player.posts.forEach(startId => {
                if (visited.has(startId)) return;
                let count = 0;
                const queue = [startId];
                visited.add(startId);

                while (queue.length > 0) {
                    const curr = queue.shift();
                    count++;
                    SEA_LANES.forEach(l => {
                        const next = l.from === curr ? l.to : (l.to === curr ? l.from : null);
                        if (next && postSet.has(next) && !visited.has(next)) {
                            visited.add(next);
                            queue.push(next);
                        }
                    });
                }
                if (count > maxComponent) maxComponent = count;
            });
            return maxComponent;
        }

        function concludeGameAndScore() {
            AudioEngine.play('bell');
            const results = game.players.map(p => {
                const networkSize = computeLargestNetwork(p);
                const treasuryVP = Math.floor(p.ducats / 10);
                return {
                    player: p,
                    networkSize,
                    treasuryVP,
                    networkBonus: 0,
                    contractBonus: 0,
                    finalVP: p.prestige + treasuryVP
                };
            });

            // Longest Network Bonus (+5 VP)
            const maxNet = Math.max(...results.map(r => r.networkSize));
            if (maxNet > 0) {
                results.filter(r => r.networkSize === maxNet).forEach(r => {
                    r.networkBonus = 5;
                    r.finalVP += 5;
                });
            }

            // Most Contracts Bonus (+4 VP)
            const maxContracts = Math.max(...results.map(r => r.player.contractsDone));
            if (maxContracts > 0) {
                results.filter(r => r.player.contractsDone === maxContracts).forEach(r => {
                    r.contractBonus = 4;
                    r.finalVP += 4;
                });
            }

            results.sort((a, b) => b.finalVP - a.finalVP || b.player.ducats - a.player.ducats);
            const winner = results[0];

            document.getElementById('vic-winner-title').textContent = `${winner.player.name.toUpperCase()} WINS!`;
            document.getElementById('board-screen').classList.add('hidden');
            document.getElementById('victory-screen').classList.remove('hidden');

            const board = document.getElementById('final-scoreboard');
            board.innerHTML = '';
            results.forEach((r, idx) => {
                const row = document.createElement('div');
                row.className = `p-3.5 rounded-xl border ${idx === 0 ? 'bg-amber-950/20 border-amber-700/60' : 'bg-amber-950/5 border-amber-900/20'} flex flex-wrap items-center justify-between gap-2`;
                row.innerHTML = `
                    <div class="flex items-center gap-3">
                        <span class="font-display font-black text-lg text-amber-900">#${idx + 1}</span>
                        <span class="w-3.5 h-3.5 rounded-full" style="background:${r.player.color}"></span>
                        <div>
                            <div class="font-bold text-stone-900 text-sm">${r.player.name}</div>
                            <div class="text-[11px] text-stone-700">
                                Base: ${r.player.prestige} VP • Treasury: +${r.treasuryVP} VP (${r.player.ducats}🪙)
                                ${r.networkBonus ? ` • Network (${r.networkSize}): +5 VP` : ''}
                                ${r.contractBonus ? ` • Contracts (${r.player.contractsDone}): +4 VP` : ''}
                            </div>
                        </div>
                    </div>
                    <div class="font-display font-black text-xl text-amber-900">${r.finalVP} VP</div>
                `;
                board.appendChild(row);
            });
        }

        /* ==========================================================================
           9. SVG SEA CHART & EUROGAME UI RENDERING
           ========================================================================== */
        function renderSeaChart() {
            const decorLayer = document.getElementById('chart-decor-layer');
            const lanesLayer = document.getElementById('chart-lanes-layer');
            const portsLayer = document.getElementById('chart-ports-layer');
            const tokensLayer = document.getElementById('chart-tokens-layer');

            decorLayer.innerHTML = '';
            lanesLayer.innerHTML = '';
            portsLayer.innerHTML = '';
            tokensLayer.innerHTML = '';

            const activeP = getCurrentPlayer();
            const reachableIds = !activeP.isAI ? getReachablePorts(activeP) : [];

            // 1. Compass Rose & Region Watermarks
            decorLayer.innerHTML = `
                <g transform="translate(86, 455)" opacity="0.55">
                    <circle cx="0" cy="0" r="34" fill="none" stroke="#7c5c32" stroke-width="1.2"/>
                    <circle cx="0" cy="0" r="28" fill="none" stroke="#7c5c32" stroke-width="0.7" stroke-dasharray="3,2"/>
                    <polygon points="0,-32 6,-6 32,0 6,6 0,32 -6,6 -32,0 -6,-6" fill="#8b6532" fill-opacity="0.45" stroke="#5e411d" stroke-width="1"/>
                    <text x="0" y="-37" text-anchor="middle" font-family="Cinzel" font-size="10" font-weight="bold" fill="#5e411d">N</text>
                </g>
                <text x="190" y="265" font-family="Cinzel" font-size="13" font-weight="bold" fill="#7c5e36" opacity="0.28" letter-spacing="3">WESTERN REACH</text>
                <text x="415" y="255" font-family="Cinzel" font-size="13" font-weight="bold" fill="#7c5e36" opacity="0.28" letter-spacing="3">EMERALD STRAITS</text>
                <text x="645" y="220" font-family="Cinzel" font-size="13" font-weight="bold" fill="#7c5e36" opacity="0.28" letter-spacing="3">EASTERN EMPIRE</text>
            `;

            // 2. Sea Lanes
            SEA_LANES.forEach(lane => {
                const pA = PORTS.find(p => p.id === lane.from);
                const pB = PORTS.find(p => p.id === lane.to);
                const isConnectedToActive = (lane.from === activeP.portId || lane.to === activeP.portId);

                const line = document.createElementNS('http://www.w3.org/2000/svg', 'line');
                line.setAttribute('x1', pA.x);
                line.setAttribute('y1', pA.y);
                line.setAttribute('x2', pB.x);
                line.setAttribute('y2', pB.y);
                line.setAttribute('stroke', isConnectedToActive ? '#b45309' : '#57432a');
                line.setAttribute('stroke-width', isConnectedToActive ? '2.8' : '1.8');
                line.setAttribute('stroke-dasharray', lane.wind ? '8,4' : '4,4');
                line.setAttribute('opacity', isConnectedToActive ? '0.88' : '0.48');
                lanesLayer.appendChild(line);

                // Midpoint hazard/wind icon
                if (lane.wind || lane.pirate) {
                    const mx = (pA.x + pB.x) / 2;
                    const my = (pA.y + pB.y) / 2;
                    const badge = document.createElementNS('http://www.w3.org/2000/svg', 'text');
                    badge.setAttribute('x', mx);
                    badge.setAttribute('y', my + 4);
                    badge.setAttribute('text-anchor', 'middle');
                    badge.setAttribute('font-size', '11');
                    badge.textContent = lane.pirate ? '🏴‍☠️' : '💨';
                    lanesLayer.appendChild(badge);
                }
            });

            // 3. Ports & Island Silhouettes
            PORTS.forEach(port => {
                const isCurrent = activeP.portId === port.id;
                const isReachable = reachableIds.includes(port.id);
                const isContractTarget = game.contracts.some(c => c.targetPortId === port.id);

                const g = document.createElementNS('http://www.w3.org/2000/svg', 'g');
                g.setAttribute('class', 'port-node');
                g.onclick = () => sailToPort(port.id);

                // Organic Island Parchment Shading around Port
                const island = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
                island.setAttribute('cx', port.x);
                island.setAttribute('cy', port.y);
                island.setAttribute('r', '30');
                island.setAttribute('fill', '#c4a672');
                island.setAttribute('fill-opacity', '0.45');
                island.setAttribute('stroke', '#8c6b3b');
                island.setAttribute('stroke-width', '1');
                g.appendChild(island);

                // Reachable Pulse Ring
                if (isReachable) {
                    const beacon = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
                    beacon.setAttribute('cx', port.x);
                    beacon.setAttribute('cy', port.y);
                    beacon.setAttribute('r', '25');
                    beacon.setAttribute('fill', '#10b981');
                    beacon.setAttribute('fill-opacity', '0.22');
                    beacon.setAttribute('stroke', '#059669');
                    beacon.setAttribute('stroke-width', '2.5');
                    beacon.setAttribute('class', 'reachable-beacon');
                    g.appendChild(beacon);
                }

                // Main Port Medallion
                const ring = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
                ring.setAttribute('cx', port.x);
                ring.setAttribute('cy', port.y);
                ring.setAttribute('r', '18');
                ring.setAttribute('class', 'port-ring');
                ring.setAttribute('fill', isCurrent ? '#fef3c7' : '#f5ebd6');
                ring.setAttribute('stroke', isCurrent ? '#d97706' : '#5e411d');
                ring.setAttribute('stroke-width', isCurrent ? '3' : '2');
                g.appendChild(ring);

                // Specialty Good Color Dot inside Port
                const specDot = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
                specDot.setAttribute('cx', port.x);
                specDot.setAttribute('cy', port.y);
                specDot.setAttribute('r', '7');
                specDot.setAttribute('fill', GOODS[port.specialty].color);
                g.appendChild(specDot);

                // Contract Scroll Indicator if active contract delivers here
                if (isContractTarget) {
                    const scrollTxt = document.createElementNS('http://www.w3.org/2000/svg', 'text');
                    scrollTxt.setAttribute('x', port.x + 17);
                    scrollTxt.setAttribute('y', port.y - 12);
                    scrollTxt.setAttribute('font-size', '12');
                    scrollTxt.textContent = '📜';
                    g.appendChild(scrollTxt);
                }

                // Port Name Banner
                const labelBg = document.createElementNS('http://www.w3.org/2000/svg', 'rect');
                labelBg.setAttribute('x', port.x - 44);
                labelBg.setAttribute('y', port.y + 21);
                labelBg.setAttribute('width', '88');
                labelBg.setAttribute('height', '16');
                labelBg.setAttribute('rx', '4');
                labelBg.setAttribute('fill', isCurrent ? '#78350f' : '#291a0e');
                labelBg.setAttribute('fill-opacity', '0.9');
                g.appendChild(labelBg);

                const label = document.createElementNS('http://www.w3.org/2000/svg', 'text');
                label.setAttribute('x', port.x);
                label.setAttribute('y', port.y + 32);
                label.setAttribute('text-anchor', 'middle');
                label.setAttribute('font-size', '9.5');
                label.setAttribute('font-weight', 'bold');
                label.setAttribute('fill', isCurrent ? '#fde68a' : '#f5ebd6');
                label.textContent = port.name;
                g.appendChild(label);

                portsLayer.appendChild(g);

                // 4. Trading Post Tokens built at this port
                const postsHere = game.portMarkets[port.id].posts;
                postsHere.forEach((pid, pIdx) => {
                    const owner = game.players[pid];
                    const px = port.x - 24 + pIdx * 13;
                    const py = port.y - 22;

                    const house = document.createElementNS('http://www.w3.org/2000/svg', 'rect');
                    house.setAttribute('x', px);
                    house.setAttribute('y', py);
                    house.setAttribute('width', '11');
                    house.setAttribute('height', '11');
                    house.setAttribute('rx', '2');
                    house.setAttribute('fill', owner.color);
                    house.setAttribute('stroke', '#ffffff');
                    house.setAttribute('stroke-width', '1.2');
                    house.setAttribute('filter', 'url(#tokenShadow)');
                    tokensLayer.appendChild(house);
                });
            });

            // 5. Render Captain Fleet Ships at their docked ports
            PORTS.forEach(port => {
                const shipsHere = game.players.filter(p => p.portId === port.id);
                shipsHere.forEach((p, idx) => {
                    const offsetAngle = (idx * 1.1) - 0.5;
                    const sx = port.x + Math.cos(offsetAngle) * 16;
                    const sy = port.y - 10 + Math.sin(offsetAngle) * 10;

                    const sg = document.createElementNS('http://www.w3.org/2000/svg', 'g');
                    sg.setAttribute('class', `pointer-events-none ${p.id === activeP.id ? 'ship-bob' : ''}`);
                    sg.setAttribute('filter', 'url(#tokenShadow)');

                    const disc = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
                    disc.setAttribute('cx', sx);
                    disc.setAttribute('cy', sy);
                    disc.setAttribute('r', '12');
                    disc.setAttribute('fill', p.color);
                    disc.setAttribute('stroke', p.id === activeP.id ? '#fef08a' : '#ffffff');
                    disc.setAttribute('stroke-width', p.id === activeP.id ? '2.4' : '1.5');
                    sg.appendChild(disc);

                    const shipIcon = document.createElementNS('http://www.w3.org/2000/svg', 'text');
                    shipIcon.setAttribute('x', sx);
                    shipIcon.setAttribute('y', sy + 4);
                    shipIcon.setAttribute('text-anchor', 'middle');
                    shipIcon.setAttribute('font-size', '12');
                    shipIcon.textContent = '⛵';
                    sg.appendChild(shipIcon);

                    tokensLayer.appendChild(sg);
                });
            });
        }

        function updateAllUI() {
            const activeP = getCurrentPlayer();

            // Header HUD
            document.getElementById('hdr-round-badge').textContent = `Round ${game.round}`;
            document.getElementById('hud-captain-dot').style.backgroundColor = activeP.color;
            document.getElementById('hud-captain-name').textContent = activeP.name;
            document.getElementById('hud-ducats').textContent = activeP.ducats;
            document.getElementById('hud-prestige').textContent = activeP.prestige;
            document.getElementById('hud-cargo-count').textContent = `${activeP.cargo.length}/${activeP.capacity}`;

            const apPips = document.getElementById('hud-ap-pips');
            apPips.innerHTML = '';
            for (let i = 0; i < activeP.maxAp; i++) {
                const orb = document.createElement('span');
                orb.className = `w-3 h-3 rounded-full border ${i < activeP.ap ? 'bg-amber-400 border-amber-100 shadow-[0_0_8px_#fbbf24]' : 'bg-stone-900 border-stone-600'}`;
                apPips.appendChild(orb);
            }

            // Live Standings Bar
            const standings = document.getElementById('standings-bar');
            standings.innerHTML = '';
            game.players.forEach(p => {
                const isTurn = p.id === activeP.id;
                const pill = document.createElement('div');
                pill.className = `px-2.5 py-1 rounded-lg border flex items-center gap-2 ${isTurn ? 'bg-amber-950/80 border-amber-400' : 'bg-stone-950/70 border-stone-800'}`;
                pill.innerHTML = `
                    <span class="w-2.5 h-2.5 rounded-full" style="background:${p.color}"></span>
                    <span class="font-bold ${isTurn ? 'text-amber-200' : 'text-stone-300'}">${p.name}</span>
                    <span class="text-yellow-300 font-bold">🏆${p.prestige}</span>
                    <span class="text-amber-300">🪙${p.ducats}</span>
                    <span class="text-stone-400">🏠${p.posts.length}</span>
                    <span class="text-purple-300">📜${p.contractsDone}</span>
                `;
                standings.appendChild(pill);
            });

            // Docked Port Market Panel
            const port = PORTS.find(p => p.id === activeP.portId);
            const market = game.portMarkets[port.id];
            document.getElementById('port-title').textContent = port.name;
            document.getElementById('port-region-badge').textContent = port.region;
            document.getElementById('port-desc').textContent = port.desc;

            const marketList = document.getElementById('port-market-list');
            marketList.innerHTML = '';
            Object.values(GOODS).forEach(g => {
                const stock = market.stock[g.id];
                const buyPrice = getGoodBuyPrice(port.id, g.id);
                const sellPrice = getGoodSellPrice(port.id, g.id);
                const ownedQty = activeP.cargo.filter(c => c === g.id).length;

                const isSpec = port.specialty === g.id;
                const isDemand = port.demand === g.id;

                const row = document.createElement('div');
                row.className = 'p-2 rounded-xl bg-stone-950/80 border border-stone-800 flex items-center justify-between gap-2 text-xs';
                row.innerHTML = `
                    <div class="flex items-center gap-2 min-w-0">
                        <span class="w-3.5 h-3.5 rounded cargo-cube shrink-0 ${g.bgClass}"></span>
                        <div class="truncate">
                            <span class="font-semibold text-stone-200">${g.short}</span>
                            ${isSpec ? `<span class="ml-1 text-[9px] px-1.5 py-0.2 rounded bg-emerald-950 text-emerald-300 border border-emerald-500/30">Export</span>` : ''}
                            ${isDemand ? `<span class="ml-1 text-[9px] px-1.5 py-0.2 rounded bg-amber-950 text-amber-300 border border-amber-500/30">High Demand</span>` : ''}
                        </div>
                    </div>
                    <div class="flex items-center gap-1.5 shrink-0">
                        <span class="text-[10px] text-stone-400 mr-1">Stock:${stock}</span>
                        <button onclick="buyGood('${g.id}')" ${activeP.isAI || activeP.ap < 1 || stock <= 0 || activeP.ducats < buyPrice || activeP.cargo.length >= activeP.capacity ? 'disabled' : ''}
                            class="px-2 py-1 rounded-lg btn-brass text-[11px] font-bold">
                            Buy ${buyPrice}🪙
                        </button>
                        <button onclick="sellGood('${g.id}')" ${activeP.isAI || activeP.ap < 1 || ownedQty <= 0 ? 'disabled' : ''}
                            class="px-2 py-1 rounded-lg bg-emerald-950 hover:bg-emerald-900 disabled:opacity-35 border border-emerald-500/40 text-emerald-200 text-[11px] font-bold transition">
                            Sell +${sellPrice}🪙
                        </button>
                    </div>
                `;
                marketList.appendChild(row);
            });

            // Build Trading Post button state
            const hasPostHere = market.posts.includes(activeP.id);
            const hasTimber = activeP.cargo.includes('TIMBER');
            const buildBtn = document.getElementById('btn-build-post');
            buildBtn.disabled = activeP.isAI || hasPostHere || activeP.ap < 1 || activeP.ducats < 6 || !hasTimber;
            document.getElementById('build-post-cost').textContent = hasPostHere
                ? '✓ Trading Post Established'
                : '6🪙 + 1 Timber Crate • 1 AP';

            // Ship Stats & Cargo Hold Crates
            document.getElementById('ship-stats-pill').textContent = `⛵ Speed ${activeP.speed} • 🛡️ Cannon ${activeP.cannon}`;
            const holdBox = document.getElementById('cargo-hold-slots');
            holdBox.innerHTML = '';
            for (let i = 0; i < activeP.capacity; i++) {
                const goodKey = activeP.cargo[i];
                const slot = document.createElement('div');
                if (goodKey) {
                    const g = GOODS[goodKey];
                    slot.className = `px-2 py-1 rounded-lg ${g.bgClass} cargo-cube text-white font-bold text-[10px] flex items-center gap-1`;
                    slot.textContent = g.short;
                } else {
                    slot.className = 'w-12 h-6 rounded-lg border border-dashed border-stone-700 bg-stone-900/50 flex items-center justify-center text-[9px] text-stone-600';
                    slot.textContent = 'Empty';
                }
                holdBox.appendChild(slot);
            }

            // Hired Officers list
            const offBox = document.getElementById('hired-officers-list');
            if (activeP.officers.length === 0) {
                offBox.innerHTML = `<span class="italic text-stone-400">No specialist officers hired</span>`;
            } else {
                offBox.innerHTML = activeP.officers.map(oid => {
                    const info = SHIPYARD_ITEMS.find(x => x.id === oid);
                    return `<span class="px-2 py-0.5 rounded bg-amber-950/90 border border-amber-500/40 text-amber-200 font-medium">${info.icon} ${info.name.replace('Hire ', '')}</span>`;
                }).join('');
            }

            document.getElementById('btn-end-turn').disabled = activeP.isAI;

            // Render Guild Contracts Row
            renderContractsRow(activeP);
            renderSeaChart();
        }

        function renderContractsRow(activeP) {
            const row = document.getElementById('contracts-row');
            row.innerHTML = '';

            game.contracts.forEach(c => {
                const ready = !activeP.isAI && canFulfillContract(activeP, c);
                const reqBadges = c.reqs.map(gKey => {
                    const g = GOODS[gKey];
                    return `<span class="inline-flex items-center gap-1 px-2 py-0.5 rounded text-[10px] font-bold text-white ${g.bgClass} cargo-cube">${g.short}</span>`;
                }).join('');

                const card = document.createElement('div');
                card.className = `contract-card rounded-xl p-2.5 flex flex-col justify-between gap-2 ${ready ? 'ring-2 ring-emerald-500' : ''}`;
                card.innerHTML = `
                    <div>
                        <div class="flex items-center justify-between border-b border-amber-800/25 pb-1 mb-1.5">
                            <span class="font-display font-bold text-xs text-stone-900">📍 ${c.targetPortName}</span>
                            <span class="text-[11px] font-black text-amber-900">+${c.vp} 🏆 • +${c.ducats}🪙</span>
                        </div>
                        <div class="flex flex-wrap items-center gap-1">${reqBadges}</div>
                    </div>
                    <button onclick="fulfillContract(${c.id})" ${ready ? '' : 'disabled'}
                        class="w-full py-1.5 rounded-lg text-[11px] font-bold transition ${ready ? 'bg-emerald-700 hover:bg-emerald-600 text-white shadow' : 'bg-stone-800/20 text-stone-600 cursor-not-allowed'}">
                        ${ready ? '✨ Deliver Cargo (0 AP)' : `Dock at ${c.targetPortName}`}
                    </button>
                `;
                row.appendChild(card);
            });
        }

        function logVoyage(html, tone = 'stone') {
            const log = document.getElementById('voyage-log');
            const styles = {
                stone: 'bg-stone-900/80 border-stone-800 text-stone-300',
                amber: 'bg-amber-950/60 border-amber-500/40 text-amber-200',
                blue: 'bg-blue-950/60 border-blue-500/40 text-blue-200',
                emerald: 'bg-emerald-950/60 border-emerald-500/40 text-emerald-200',
                purple: 'bg-purple-950/65 border-purple-500/45 text-purple-200',
                red: 'bg-red-950/65 border-red-500/45 text-red-200'
            };
            const div = document.createElement('div');
            div.className = `px-2.5 py-1.5 rounded-lg border leading-snug ${styles[tone] || styles.stone}`;
            div.innerHTML = html;
            log.appendChild(div);
            log.scrollTop = log.scrollHeight;
        }

        /* ==========================================================================
           10. SHIPYARD & LOGBOOK MODALS
           ========================================================================== */
        function toggleShipyardModal() {
            AudioEngine.play('cube');
            const modal = document.getElementById('shipyard-modal');
            if (!modal.classList.contains('hidden')) {
                modal.classList.add('hidden');
                return;
            }
            renderShipyardModal();
            modal.classList.remove('hidden');
        }

        function renderShipyardModal() {
            const player = getCurrentPlayer();
            const container = document.getElementById('shipyard-options');
            container.innerHTML = '';

            SHIPYARD_ITEMS.forEach(item => {
                let maxed = false;
                if (item.id === 'HOLD_UPGRADE' && player.capacity >= 8) maxed = true;
                if (item.id === 'SAIL_UPGRADE' && player.speed >= 2) maxed = true;
                if (item.id === 'CANNON_UPGRADE' && player.cannon >= 3) maxed = true;
                if (item.type === 'CREW' && player.officers.includes(item.id)) maxed = true;

                const card = document.createElement('div');
                card.className = `p-3.5 rounded-xl border ${maxed ? 'bg-emerald-950/35 border-emerald-500/40' : 'bg-stone-950/80 border-stone-700'} flex flex-col justify-between gap-2.5`;
                card.innerHTML = `
                    <div>
                        <div class="flex items-center justify-between mb-1">
                            <span class="font-display font-bold text-sm text-amber-200">${item.icon} ${item.name}</span>
                            <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-stone-800 text-amber-300">${maxed ? '✓ Acquired' : `${item.cost}🪙 + 1 AP`}</span>
                        </div>
                        <p class="text-xs text-stone-300 leading-relaxed">${item.desc}</p>
                    </div>
                    ${!maxed && !player.isAI ? `
                        <button onclick="buyShipyardItem('${item.id}')" ${player.ap < 1 || player.ducats < item.cost ? 'disabled' : ''} class="w-full py-2 rounded-lg btn-brass text-xs font-bold">
                            Acquire (${item.cost}🪙, 1 AP)
                        </button>
                    ` : ''}
                `;
                container.appendChild(card);
            });
        }

        function toggleRulesModal() {
            AudioEngine.play('cube');
            document.getElementById('rules-modal').classList.toggle('hidden');
        }
    </script>
</body>
</html>
