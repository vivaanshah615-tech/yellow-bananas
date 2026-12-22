<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Chess Master</title>
    <!-- Tailwind CSS for responsive layout and modern UI -->
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        /* Custom font and base styling */
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0f172a;
            color: #f8fafc;
            user-select: none;
            -webkit-user-select: none;
            overflow-x: hidden;
        }

        /* Theme Color Variables */
        .theme-slate {
            --sq-light: #e2e8f0;
            --sq-dark: #475569;
            --sq-selected: rgba(250, 204, 21, 0.55);
            --sq-last-move: rgba(56, 189, 248, 0.4);
            --sq-check: radial-gradient(circle, rgba(239, 68, 68, 0.95) 0%, rgba(220, 38, 38, 0.6) 65%, transparent 100%);
            --dot-color: rgba(15, 23, 42, 0.35);
            --ring-color: rgba(15, 23, 42, 0.35);
            --board-border: #334155;
            --coord-light: #475569;
            --coord-dark: #e2e8f0;
        }

        .theme-wood {
            --sq-light: #f0d9b5;
            --sq-dark: #b58863;
            --sq-selected: rgba(255, 235, 59, 0.55);
            --sq-last-move: rgba(155, 199, 0, 0.45);
            --sq-check: radial-gradient(circle, rgba(239, 68, 68, 0.95) 0%, rgba(185, 28, 28, 0.65) 65%, transparent 100%);
            --dot-color: rgba(0, 0, 0, 0.25);
            --ring-color: rgba(0, 0, 0, 0.28);
            --board-border: #5c3a21;
            --coord-light: #b58863;
            --coord-dark: #f0d9b5;
        }

        /* Responsive Chessboard Grid */
        .chessboard {
            display: grid;
            grid-template-columns: repeat(8, 1fr);
            grid-template-rows: repeat(8, 1fr);
            aspect-ratio: 1 / 1;
            width: 100%;
            max-width: 620px;
            border: 6px solid var(--board-border);
            border-radius: 0.75rem;
            overflow: hidden;
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.5), 0 8px 10px -6px rgba(0, 0, 0, 0.3);
        }

        .square {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: background-color 0.12s ease;
        }

        .square.light {
            background-color: var(--sq-light);
            color: var(--coord-light);
        }

        .square.dark {
            background-color: var(--sq-dark);
            color: var(--coord-dark);
        }

        /* Highlights */
        .square.last-move::before {
            content: '';
            position: absolute;
            inset: 0;
            background-color: var(--sq-last-move);
            pointer-events: none;
        }

        .square.selected::before {
            content: '';
            position: absolute;
            inset: 0;
            background-color: var(--sq-selected);
            pointer-events: none;
        }

        .square.in-check::after {
            content: '';
            position: absolute;
            inset: 0;
            background: var(--sq-check);
            pointer-events: none;
            z-index: 1;
        }

        /* Valid move indicators */
        .move-dot {
            position: absolute;
            width: 28%;
            height: 28%;
            border-radius: 50%;
            background-color: var(--dot-color);
            pointer-events: none;
            z-index: 3;
            transition: transform 0.15s ease;
        }

        .square:hover .move-dot {
            transform: scale(1.2);
        }

        .capture-ring {
            position: absolute;
            width: 84%;
            height: 84%;
            border-radius: 50%;
            border: 5px solid var(--ring-color);
            pointer-events: none;
            z-index: 3;
            box-sizing: border-box;
        }

        /* SVG Piece Styling */
        .piece-svg {
            width: 86%;
            height: 86%;
            position: relative;
            z-index: 2;
            pointer-events: none;
            filter: drop-shadow(0 2px 3px rgba(0, 0, 0, 0.3));
            transition: transform 0.12s ease;
        }

        .square.selected .piece-svg {
            transform: scale(1.07);
        }

        /* Coordinates */
        .coord {
            position: absolute;
            font-size: 0.65rem;
            font-weight: 700;
            line-height: 1;
            pointer-events: none;
            z-index: 2;
            opacity: 0.85;
        }
        .coord-rank {
            top: 4px;
            left: 5px;
        }
        .coord-file {
            bottom: 3px;
            right: 5px;
        }

        /* Custom Scrollbar for move history */
        .custom-scrollbar::-webkit-scrollbar {
            width: 6px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
            background: #1e293b;
            border-radius: 4px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: #475569;
            border-radius: 4px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb:hover {
            background: #64748b;
        }

        /* Tactile Game Buttons */
        .game-btn {
            transition: all 0.15s ease;
            box-shadow: 0 2px 4px rgba(0,0,0,0.2);
        }
        .game-btn:hover:not(:disabled) {
            transform: translateY(-1px);
            box-shadow: 0 4px 8px rgba(0,0,0,0.3);
        }
        .game-btn:active:not(:disabled) {
            transform: translateY(1px);
        }
        .game-btn:disabled {
            opacity: 0.45;
            cursor: not-allowed;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col items-center justify-center p-3 sm:p-6 bg-slate-900 text-slate-100">

    <!-- Main Application Container -->
    <div id="app" class="w-full max-w-6xl flex flex-col lg:flex-row gap-6 items-center lg:items-start justify-center theme-slate">

        <!-- Left / Center: Board Area -->
        <div class="w-full max-w-[620px] flex flex-col gap-3">
            <!-- Top Player Bar (Opponent when not flipped) -->
            <div class="flex items-center justify-between bg-slate-800/90 border border-slate-700 rounded-xl px-4 py-2.5 shadow-md">
                <div class="flex items-center gap-3">
                    <div id="top-player-dot" class="w-3.5 h-3.5 rounded-full bg-slate-500 ring-2 ring-slate-600 transition-colors"></div>
                    <span id="top-player-name" class="font-semibold text-sm sm:text-base tracking-wide">Black</span>
                    <span id="top-advantage" class="text-xs font-bold px-2 py-0.5 rounded bg-slate-700 text-emerald-400 hidden"></span>
                </div>
                <div id="top-captured" class="flex items-center gap-0.5 min-h-[24px] flex-wrap justify-end"></div>
            </div>

            <!-- Chessboard -->
            <div id="board" class="chessboard mx-auto" role="grid" aria-label="Chessboard"></div>

            <!-- Bottom Player Bar -->
            <div class="flex items-center justify-between bg-slate-800/90 border border-slate-700 rounded-xl px-4 py-2.5 shadow-md">
                <div class="flex items-center gap-3">
                    <div id="bottom-player-dot" class="w-3.5 h-3.5 rounded-full bg-emerald-400 ring-2 ring-emerald-500/40 transition-colors"></div>
                    <span id="bottom-player-name" class="font-semibold text-sm sm:text-base tracking-wide">White</span>
                    <span id="bottom-advantage" class="text-xs font-bold px-2 py-0.5 rounded bg-slate-700 text-emerald-400 hidden"></span>
                </div>
                <div id="bottom-captured" class="flex items-center gap-0.5 min-h-[24px] flex-wrap justify-end"></div>
            </div>
        </div>

        <!-- Right: Side Panel -->
        <aside class="w-full max-w-[620px] lg:w-96 flex flex-col gap-4 bg-slate-800/90 border border-slate-700 rounded-2xl p-5 shadow-xl">
            <!-- Header & Theme Toggle -->
            <div class="flex items-center justify-between border-b border-slate-700 pb-3">
                <div>
                    <h1 class="text-xl font-bold text-white tracking-tight">Chess Master</h1>
                    <p class="text-xs text-slate-400">Classic Strategy</p>
                </div>
                <button id="theme-toggle" class="game-btn text-xs font-medium px-3 py-1.5 rounded-lg bg-slate-700 hover:bg-slate-600 border border-slate-600 text-slate-200 flex items-center gap-1.5">
                    <span id="theme-icon">🪵</span>
                    <span id="theme-label">Wood</span>
                </button>
            </div>

            <!-- Mode Selector -->
            <div class="flex flex-col gap-2">
                <label class="text-xs font-semibold uppercase tracking-wider text-slate-400">Game Mode</label>
                <div class="grid grid-cols-2 gap-2">
                    <button id="mode-pvp" class="game-btn py-2 px-3 rounded-lg text-sm font-semibold border border-sky-500 bg-sky-600 text-white">
                        Pass & Play
                    </button>
                    <button id="mode-ai" class="game-btn py-2 px-3 rounded-lg text-sm font-semibold border border-slate-600 bg-slate-700 text-slate-200 hover:bg-slate-600">
                        vs. Computer
                    </button>
                </div>
                <!-- AI Difficulty (shown when vs. Computer is active) -->
                <div id="ai-options" class="hidden flex items-center justify-between mt-1 bg-slate-900/50 rounded-lg px-3 py-2 border border-slate-700/70">
                    <span class="text-xs text-slate-300 font-medium">AI Difficulty</span>
                    <select id="ai-difficulty" class="bg-slate-700 text-white text-xs font-semibold rounded px-2 py-1 border border-slate-600 focus:outline-none focus:ring-2 focus:ring-sky-500">
                        <option value="1">Easy</option>
                        <option value="2" selected>Medium</option>
                    </select>
                </div>
            </div>

            <!-- Status Banner -->
            <div id="status-banner" class="rounded-xl p-3 bg-slate-900/70 border border-slate-700 flex items-center justify-between">
                <div class="flex items-center gap-2.5">
                    <div id="turn-indicator-badge" class="w-4 h-4 rounded-full bg-white border-2 border-slate-400 shadow-sm"></div>
                    <div>
                        <div id="status-title" class="text-sm font-bold text-white">White's Turn</div>
                        <div id="status-subtitle" class="text-xs text-slate-400">Select a piece to move</div>
                    </div>
                </div>
                <span id="ai-thinking" class="hidden text-xs font-semibold text-sky-400 animate-pulse">Thinking...</span>
            </div>

            <!-- Action Controls -->
            <div class="grid grid-cols-3 gap-2">
                <button id="btn-undo" class="game-btn py-2.5 px-2 rounded-xl bg-slate-700 hover:bg-slate-600 border border-slate-600 text-xs sm:text-sm font-semibold text-slate-100 flex items-center justify-center gap-1" title="Undo Last Move">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 10h10a5 5 0 010 10H9m-6-10l4-4m-4 4l4 4"/></svg>
                    Undo
                </button>
                <button id="btn-flip" class="game-btn py-2.5 px-2 rounded-xl bg-slate-700 hover:bg-slate-600 border border-slate-600 text-xs sm:text-sm font-semibold text-slate-100 flex items-center justify-center gap-1" title="Flip Board">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M7 16V4m0 0L3 8m4-4l4 4m6 0v12m0 0l4-4m-4 4l-4-4"/></svg>
                    Flip
                </button>
                <button id="btn-new" class="game-btn py-2.5 px-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 border border-emerald-500 text-xs sm:text-sm font-semibold text-white flex items-center justify-center gap-1" title="New Game">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/></svg>
                    New
                </button>
            </div>

            <!-- Move History -->
            <div class="flex flex-col flex-1 min-h-[180px] max-h-[280px]">
                <div class="flex items-center justify-between mb-2">
                    <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Move History</span>
                    <span id="move-count" class="text-xs text-slate-500 font-medium">0 moves</span>
                </div>
                <div id="move-history" class="flex-1 overflow-y-auto custom-scrollbar bg-slate-900/60 border border-slate-700/80 rounded-xl p-2 text-sm">
                    <div class="text-center text-slate-500 text-xs py-8 italic">No moves yet</div>
                </div>
            </div>
        </aside>
    </div>

    <!-- Pawn Promotion Modal -->
    <div id="promotion-modal" class="fixed inset-0 bg-slate-950/80 backdrop-blur-sm hidden items-center justify-center z-50 p-4">
        <div class="bg-slate-800 border border-slate-600 rounded-2xl p-6 shadow-2xl max-w-sm w-full text-center">
            <h2 class="text-lg font-bold text-white mb-1">Promote Pawn</h2>
            <p class="text-xs text-slate-400 mb-5">Choose a piece to promote to</p>
            <div id="promotion-choices" class="grid grid-cols-4 gap-3"></div>
        </div>
    </div>

    <!-- Game Over Modal -->
    <div id="gameover-modal" class="fixed inset-0 bg-slate-950/75 backdrop-blur-sm hidden items-center justify-center z-50 p-4">
        <div class="bg-slate-800 border border-slate-600 rounded-2xl p-6 shadow-2xl max-w-sm w-full text-center">
            <div id="gameover-icon" class="text-5xl mb-3">🏆</div>
            <h2 id="gameover-title" class="text-2xl font-bold text-white mb-1">Checkmate!</h2>
            <p id="gameover-desc" class="text-sm text-slate-300 mb-6">White wins the game.</p>
            <div class="flex gap-3 justify-center">
                <button id="gameover-close" class="game-btn px-4 py-2.5 rounded-xl bg-slate-700 hover:bg-slate-600 text-sm font-semibold text-slate-200">View Board</button>
                <button id="gameover-new" class="game-btn px-5 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-sm font-semibold text-white">Play Again</button>
            </div>
        </div>
    </div>

    <script>
        /**
         * Inline SVG Chess Pieces (Crisp vector art for both White and Black)
         */
        const PIECE_SVGS = {
            w: {
                k: `<svg viewBox="0 0 45 45" class="piece-svg"><g fill="#fff" stroke="#1e293b" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M22.5 11.63V6M20 8h5" stroke-linejoin="miter"/><path d="M22.5 25s4.5-7.5 3-10.5c0 0-1-2.5-3-2.5s-3 2.5-3 2.5c-1.5 3 3 10.5 3 10.5" fill="#fff" stroke-linecap="butt" stroke-linejoin="miter"/><path d="M11.5 37c5.5 3.5 15.5 3.5 21 0v-7s9-4.5 6-10.5c-4-6.5-13.5-3.5-16 4V27v-3.5c-3.5-7.5-13-10.5-16-4-3 6 5 10 5 10V37z"/><path d="M11.5 30c5.5-3 15.5-3 21 0m-21 3.5c5.5-3 15.5-3 21 0m-21 3.5c5.5-3 15.5-3 21 0" fill="none"/></g></svg>`,
                q: `<svg viewBox="0 0 45 45" class="piece-svg"><g fill="#fff" stroke="#1e293b" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M8 12a2 2 0 1 1-4 0 2 2 0 1 1 4 0zm16.5-4.5a2 2 0 1 1-4 0 2 2 0 1 1 4 0zM41 12a2 2 0 1 1-4 0 2 2 0 1 1 4 0zM16 8.5a2 2 0 1 1-4 0 2 2 0 1 1 4 0zM33 9a2 2 0 1 1-4 0 2 2 0 1 1 4 0z"/><path d="M9 26c8.5-1.5 21-1.5 27 0l2-12-7 11V11l-5.5 13.5-3-15-3 15-5.5-14V25L7 14l2 12z" stroke-linecap="butt"/><path d="M9 26c0 2 1.5 2 2.5 4 1 1.5 1 1 .5 3.5-1.5 1-1.5 2.5-1.5 2.5-1.5 1.5.5 2.5.5 2.5 6.5 1 16.5 1 23 0 0 0 1.5-1 0-2.5 0 0 .5-1.5-1-2.5-.5-2.5-.5-2 .5-3.5 1-2 2.5-2 2.5-4-8.5-1.5-18.5-1.5-27 0z" stroke-linecap="butt"/><path d="M11.5 30c3.5-1 18.5-1 22 0M12 33.5c6-1 15-1 21 0" fill="none"/></g></svg>`,
                r: `<svg viewBox="0 0 45 45" class="piece-svg"><g fill="#fff" stroke="#1e293b" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M9 39h27v-3H9v3zm3-3v-4h21v4H12zm-1-22V9h4v2h5V9h5v2h5V9h4v5" stroke-linecap="butt"/><path d="M34 14l-3 3H14l-3-3"/><path d="M31 17v12.5H14V17" stroke-linecap="butt" stroke-linejoin="miter"/><path d="M31 29.5l1.5 2.5h-20l1.5-2.5"/><path d="M11 14h23" fill="none" stroke-linejoin="miter"/></g></svg>`,
                b: `<svg viewBox="0 0 45 45" class="piece-svg"><g fill="#fff" stroke="#1e293b" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M9 36c3.39-.97 10.11.43 13.5-2 3.39 2.43 10.11 1.03 13.5 2 0 0 1.65.54 3 2-.68.97-1.65.99-3 .5-3.39-.97-10.11.46-13.5-1-3.39 1.46-10.11.03-13.5 1-1.35.49-2.32.47-3-.5 1.35-1.94 3-2 3-2z"/><path d="M15 32c2.5 2.5 12.5 2.5 15 0 .5-1.5 0-2 0-2 0-2.5-2.5-4-2.5-4 5.5-1.5 6-11.5-5-15.5-11 4-10.5 14-5 15.5 0 0-2.5 1.5-2.5 4 0 0-.5.5 0 2z"/><path d="M25 8a2.5 2.5 0 1 1-5 0 2.5 2.5 0 1 1 5 0z"/><path d="M17.5 26h10M15 30h15m-7.5-14.5v5M20 18h5" fill="none" stroke-linejoin="miter"/></g></svg>`,
                n: `<svg viewBox="0 0 45 45" class="piece-svg"><g fill="#fff" stroke="#1e293b" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M22 10c10.5 1 16.5 8 16 29H15c0-9 10-6.5 8-21"/><path d="M24 18c.38 2.91-5.55 7.37-8 9-3 2-2.82 4.34-5 4-1.042-.94 1.41-3.04 0-3-1 0 .19 1.23-1 2-1 0-4.003 1-4-4 0-2 6-12 6-12s1.89-1.9 2-3.5c-.73-.994-.5-2-.5-3 1-1 3 2.5 3 2.5h2s.78-1.992 2.5-3c1 0 1 3 1 3"/><path d="M9.5 25.5a.5.5 0 1 1-1 0 .5.5 0 1 1 1 0zm5.433-9.75a.5 1.5 30 1 1-.866-.5.5 1.5 30 1 1 .866.5z" fill="#1e293b"/></g></svg>`,
                p: `<svg viewBox="0 0 45 45" class="piece-svg"><path d="M22.5 9c-2.21 0-4 1.79-4 4 0 .89.29 1.71.78 2.38C17.33 16.5 16 18.59 16 21c0 2.03.94 3.84 2.41 5.03-3 1.06-7.41 5.55-7.41 13.47h23c0-7.92-4.41-12.41-7.41-13.47 1.47-1.19 2.41-3 2.41-5.03 0-2.41-1.33-4.5-3.28-5.62.49-.67.78-1.49.78-2.38 0-2.21-1.79-4-4-4z" fill="#fff" stroke="#1e293b" stroke-width="1.5" stroke-linecap="round"/></svg>`
            },
            b: {
                k: `<svg viewBox="0 0 45 45" class="piece-svg"><g fill="#1e293b" stroke="#0f172a" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M22.5 11.63V6" stroke-linejoin="miter"/><path d="M22.5 25s4.5-7.5 3-10.5c0 0-1-2.5-3-2.5s-3 2.5-3 2.5c-1.5 3 3 10.5 3 10.5" stroke-linecap="butt" stroke-linejoin="miter"/><path d="M11.5 37c5.5 3.5 15.5 3.5 21 0v-7s9-4.5 6-10.5c-4-6.5-13.5-3.5-16 4V27v-3.5c-3.5-7.5-13-10.5-16-4-3 6 5 10 5 10V37z"/><path d="M20 8h5" stroke-linejoin="miter"/><path d="M32 29.5s8.5-4 6.03-9.65C34.15 14 25 18 22.5 24.5l.01 2.1-.01-2.1C20 18 9.906 14 6.997 19.85c-2.497 5.65 4.853 9 4.853 9" fill="none" stroke="#e2e8f0"/><path d="M11.5 30c5.5-3 15.5-3 21 0m-21 3.5c5.5-3 15.5-3 21 0m-21 3.5c5.5-3 15.5-3 21 0" fill="none" stroke="#e2e8f0"/></g></svg>`,
                q: `<svg viewBox="0 0 45 45" class="piece-svg"><g fill="#1e293b" stroke="#0f172a" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><g stroke="none"><circle cx="6" cy="12" r="2.75"/><circle cx="14" cy="9" r="2.75"/><circle cx="22.5" cy="8" r="2.75"/><circle cx="31" cy="9" r="2.75"/><circle cx="39" cy="12" r="2.75"/></g><path d="M9 26c8.5-1.5 21-1.5 27 0l2.5-12.5L31 25l-.3-14.1-5.2 13.6-3-14.5-3 14.5-5.2-13.6L14 25 6.5 13.5 9 26z" stroke-linecap="butt"/><path d="M9 26c0 2 1.5 2 2.5 4 1 1.5 1 1 .5 3.5-1.5 1-1.5 2.5-1.5 2.5-1.5 1.5.5 2.5.5 2.5 6.5 1 16.5 1 23 0 0 0 1.5-1 0-2.5 0 0 .5-1.5-1-2.5-.5-2.5-.5-2 .5-3.5 1-2 2.5-2 2.5-4-8.5-1.5-18.5-1.5-27 0z" stroke-linecap="butt"/><path d="M11 38.5a35 35 1 0 0 23 0" fill="none" stroke-linecap="butt"/><path d="M11 29a35 35 1 0 1 23 0m-21.5 2.5h20m-21 3a35 35 1 0 0 22 0m-23 3a35 35 1 0 0 24 0" fill="none" stroke="#e2e8f0"/></g></svg>`,
                r: `<svg viewBox="0 0 45 45" class="piece-svg"><g fill="#1e293b" stroke="#0f172a" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M9 39h27v-3H9v3zm3.5-7l1.5-2.5h17l1.5 2.5h-20zm-.5 4v-4h21v4H12z" stroke-linecap="butt"/><path d="M14 29.5v-13h17v13H14z" stroke-linecap="butt" stroke-linejoin="miter"/><path d="M14 16.5L11 14h23l-3 2.5H14zM11 14V9h4v2h5V9h5v2h5V9h4v5H11z" stroke-linecap="butt"/><path d="M12 35.5h21m-20-4h19m-18-2h17m-17-13h17M11 14h23" fill="none" stroke="#e2e8f0" stroke-width="1" stroke-linejoin="miter"/></g></svg>`,
                b: `<svg viewBox="0 0 45 45" class="piece-svg"><g fill="#1e293b" stroke="#0f172a" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M9 36c3.39-.97 10.11.43 13.5-2 3.39 2.43 10.11 1.03 13.5 2 0 0 1.65.54 3 2-.68.97-1.65.99-3 .5-3.39-.97-10.11.46-13.5-1-3.39 1.46-10.11.03-13.5 1-1.35.49-2.32.47-3-.5 1.35-1.94 3-2 3-2z"/><path d="M15 32c2.5 2.5 12.5 2.5 15 0 .5-1.5 0-2 0-2 0-2.5-2.5-4-2.5-4 5.5-1.5 6-11.5-5-15.5-11 4-10.5 14-5 15.5 0 0-2.5 1.5-2.5 4 0 0-.5.5 0 2z"/><path d="M25 8a2.5 2.5 0 1 1-5 0 2.5 2.5 0 1 1 5 0z"/><path d="M17.5 26h10M15 30h15m-7.5-14.5v5M20 18h5" fill="none" stroke="#e2e8f0" stroke-linejoin="miter"/></g></svg>`,
                n: `<svg viewBox="0 0 45 45" class="piece-svg"><g fill="#1e293b" stroke="#0f172a" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M22 10c10.5 1 16.5 8 16 29H15c0-9 10-6.5 8-21"/><path d="M24 18c.38 2.91-5.55 7.37-8 9-3 2-2.82 4.34-5 4-1.042-.94 1.41-3.04 0-3-1 0 .19 1.23-1 2-1 0-4.003 1-4-4 0-2 6-12 6-12s1.89-1.9 2-3.5c-.73-.994-.5-2-.5-3 1-1 3 2.5 3 2.5h2s.78-1.992 2.5-3c1 0 1 3 1 3"/><path d="M9.5 25.5a.5.5 0 1 1-1 0 .5.5 0 1 1 1 0zm5.433-9.75a.5 1.5 30 1 1-.866-.5.5 1.5 30 1 1 .866.5z" fill="#e2e8f0" stroke="#e2e8f0"/><path d="M24.55 10.4l-.45 1.45.5.15c3.15 1 5.65 2.49 7.9 6.75S35.75 29.06 35.25 39l-.05.5h2.25l.05-.5c.5-10.06-.88-16.85-3.25-21.34-2.37-4.49-5.79-6.64-9.19-7.16l-.51-.1z" fill="#e2e8f0" stroke="none"/></g></svg>`,
                p: `<svg viewBox="0 0 45 45" class="piece-svg"><path d="M22.5 9c-2.21 0-4 1.79-4 4 0 .89.29 1.71.78 2.38C17.33 16.5 16 18.59 16 21c0 2.03.94 3.84 2.41 5.03-3 1.06-7.41 5.55-7.41 13.47h23c0-7.92-4.41-12.41-7.41-13.47 1.47-1.19 2.41-3 2.41-5.03 0-2.41-1.33-4.5-3.28-5.62.49-.67.78-1.49.78-2.38 0-2.21-1.79-4-4-4z" fill="#1e293b" stroke="#0f172a" stroke-width="1.5" stroke-linecap="round"/></svg>`
            }
        };

        const PIECE_VALUES = { p: 100, n: 320, b: 330, r: 500, q: 900, k: 20000 };
        const MATERIAL_VAL = { p: 1, n: 3, b: 3, r: 5, q: 9, k: 0 };
        const FILES = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'];

        // Piece-Square Tables (from White's perspective, index 0 = a8, 63 = h1)
        const PST = {
            p: [
                0,  0,  0,  0,  0,  0,  0,  0,
                50, 50, 50, 50, 50, 50, 50, 50,
                10, 10, 20, 30, 30, 20, 10, 10,
                5,  5, 10, 25, 25, 10,  5,  5,
                0,  0,  0, 20, 20,  0,  0,  0,
                5, -5,-10,  0,  0,-10, -5,  5,
                5, 10, 10,-20,-20, 10, 10,  5,
                0,  0,  0,  0,  0,  0,  0,  0
            ],
            n: [
                -50,-40,-30,-30,-30,-30,-40,-50,
                -40,-20,  0,  0,  0,  0,-20,-40,
                -30,  0, 10, 15, 15, 10,  0,-30,
                -30,  5, 15, 20, 20, 15,  5,-30,
                -30,  0, 15, 20, 20, 15,  0,-30,
                -30,  5, 10, 15, 15, 10,  5,-30,
                -40,-20,  0,  5,  5,  0,-20,-40,
                -50,-40,-30,-30,-30,-30,-40,-50
            ],
            b: [
                -20,-10,-10,-10,-10,-10,-10,-20,
                -10,  0,  0,  0,  0,  0,  0,-10,
                -10,  0,  5, 10, 10,  5,  0,-10,
                -10,  5,  5, 10, 10,  5,  5,-10,
                -10,  0, 10, 10, 10, 10,  0,-10,
                -10, 10, 10, 10, 10, 10, 10,-10,
                -10,  5,  0,  0,  0,  0,  5,-10,
                -20,-10,-10,-10,-10,-10,-10,-20
            ],
            r: [
                0,  0,  0,  0,  0,  0,  0,  0,
                5, 10, 10, 10, 10, 10, 10,  5,
                -5,  0,  0,  0,  0,  0,  0, -5,
                -5,  0,  0,  0,  0,  0,  0, -5,
                -5,  0,  0,  0,  0,  0,  0, -5,
                -5,  0,  0,  0,  0,  0,  0, -5,
                -5,  0,  0,  0,  0,  0,  0, -5,
                0,  0,  0,  5,  5,  0,  0,  0
            ],
            q: [
                -20,-10,-10, -5, -5,-10,-10,-20,
                -10,  0,  0,  0,  0,  0,  0,-10,
                -10,  0,  5,  5,  5,  5,  0,-10,
                -5,  0,  5,  5,  5,  5,  0, -5,
                0,  0,  5,  5,  5,  5,  0, -5,
                -10,  5,  5,  5,  5,  5,  0,-10,
                -10,  0,  5,  0,  0,  0,  0,-10,
                -20,-10,-10, -5, -5,-10,-10,-20
            ],
            k: [
                -30,-40,-40,-50,-50,-40,-40,-30,
                -30,-40,-40,-50,-50,-40,-40,-30,
                -30,-40,-40,-50,-50,-40,-40,-30,
                -30,-40,-40,-50,-50,-40,-40,-30,
                -20,-30,-30,-40,-40,-30,-30,-20,
                -10,-20,-20,-20,-20,-20,-20,-10,
                20, 20,  0,  0,  0,  0, 20, 20,
                20, 30, 10,  0,  0, 10, 30, 20
            ]
        };

        /**
         * Game State
         */
        let board = [];
        let turn = 'w';
        let castling = { wK: true, wQ: true, bK: true, bQ: true };
        let enPassant = null; // { r, c }
        let selected = null;  // { r, c }
        let validMoves = [];  // array of move objects for selected piece
        let lastMove = null;  // { from: {r,c}, to: {r,c} }
        let history = [];     // snapshots for Undo & algebraic notation
        let captured = { w: [], b: [] }; // w: white pieces captured by black, b: black pieces captured by white
        let flipped = false;
        let gameMode = 'pvp'; // 'pvp' or 'ai'
        let aiColor = 'b';
        let aiThinking = false;
        let gameOver = false;
        let theme = 'slate'; // 'slate' or 'wood'
        let pendingPromotion = null; // { move, choices }

        // DOM References
        const appEl = document.getElementById('app');
        const boardEl = document.getElementById('board');
        const moveHistoryEl = document.getElementById('move-history');
        const moveCountEl = document.getElementById('move-count');
        const statusTitleEl = document.getElementById('status-title');
        const statusSubtitleEl = document.getElementById('status-subtitle');
        const turnBadgeEl = document.getElementById('turn-indicator-badge');
        const aiThinkingEl = document.getElementById('ai-thinking');
        const btnUndo = document.getElementById('btn-undo');
        const btnFlip = document.getElementById('btn-flip');
        const btnNew = document.getElementById('btn-new');
        const modePvpBtn = document.getElementById('mode-pvp');
        const modeAiBtn = document.getElementById('mode-ai');
        const aiOptionsEl = document.getElementById('ai-options');
        const aiDiffSelect = document.getElementById('ai-difficulty');
        const themeToggleBtn = document.getElementById('theme-toggle');
        const promotionModal = document.getElementById('promotion-modal');
        const promotionChoicesEl = document.getElementById('promotion-choices');
        const gameoverModal = document.getElementById('gameover-modal');

        /**
         * Initialize a fresh game
         */
        function initGame() {
            board = [
                [{t:'r',c:'b'}, {t:'n',c:'b'}, {t:'b',c:'b'}, {t:'q',c:'b'}, {t:'k',c:'b'}, {t:'b',c:'b'}, {t:'n',c:'b'}, {t:'r',c:'b'}],
                [{t:'p',c:'b'}, {t:'p',c:'b'}, {t:'p',c:'b'}, {t:'p',c:'b'}, {t:'p',c:'b'}, {t:'p',c:'b'}, {t:'p',c:'b'}, {t:'p',c:'b'}],
                [null, null, null, null, null, null, null, null],
                [null, null, null, null, null, null, null, null],
                [null, null, null, null, null, null, null, null],
                [null, null, null, null, null, null, null, null],
                [{t:'p',c:'w'}, {t:'p',c:'w'}, {t:'p',c:'w'}, {t:'p',c:'w'}, {t:'p',c:'w'}, {t:'p',c:'w'}, {t:'p',c:'w'}, {t:'p',c:'w'}],
                [{t:'r',c:'w'}, {t:'n',c:'w'}, {t:'b',c:'w'}, {t:'q',c:'w'}, {t:'k',c:'w'}, {t:'b',c:'w'}, {t:'n',c:'w'}, {t:'r',c:'w'}]
            ];
            turn = 'w';
            castling = { wK: true, wQ: true, bK: true, bQ: true };
            enPassant = null;
            selected = null;
            validMoves = [];
            lastMove = null;
            history = [];
            captured = { w: [], b: [] };
            gameOver = false;
            aiThinking = false;
            pendingPromotion = null;
            hideModals();
            renderAll();
        }

        function cloneBoard(b) {
            return b.map(row => row.map(cell => cell ? { t: cell.t, c: cell.c } : null));
        }

        function inBounds(r, c) {
            return r >= 0 && r < 8 && c >= 0 && c < 8;
        }

        /**
         * Find King position for color
         */
        function findKing(b, color) {
            for (let r = 0; r < 8; r++) {
                for (let c = 0; c < 8; c++) {
                    if (b[r][c] && b[r][c].t === 'k' && b[r][c].c === color) {
                        return { r, c };
                    }
                }
            }
            return null;
        }

        /**
         * Check if square (r, c) is attacked by `attackerColor`
         */
        function isSquareAttacked(b, r, c, attackerColor) {
            // Pawn attacks
            const pawnDir = attackerColor === 'w' ? 1 : -1; // Pawns attacking (r,c) come from r + pawnDir
            const pr = r + pawnDir;
            if (inBounds(pr, c - 1) && b[pr][c - 1]?.t === 'p' && b[pr][c - 1]?.c === attackerColor) return true;
            if (inBounds(pr, c + 1) && b[pr][c + 1]?.t === 'p' && b[pr][c + 1]?.c === attackerColor) return true;

            // Knight attacks
            const knightOffsets = [[-2,-1],[-2,1],[-1,-2],[-1,2],[1,-2],[1,2],[2,-1],[2,1]];
            for (const [dr, dc] of knightOffsets) {
                const nr = r + dr, nc = c + dc;
                if (inBounds(nr, nc) && b[nr][nc]?.t === 'n' && b[nr][nc]?.c === attackerColor) return true;
            }

            // King attacks
            for (let dr = -1; dr <= 1; dr++) {
                for (let dc = -1; dc <= 1; dc++) {
                    if (dr === 0 && dc === 0) continue;
                    const nr = r + dr, nc = c + dc;
                    if (inBounds(nr, nc) && b[nr][nc]?.t === 'k' && b[nr][nc]?.c === attackerColor) return true;
                }
            }

            // Rook / Queen straight rays
            const straightDirs = [[-1,0],[1,0],[0,-1],[0,1]];
            for (const [dr, dc] of straightDirs) {
                let nr = r + dr, nc = c + dc;
                while (inBounds(nr, nc)) {
                    const p = b[nr][nc];
                    if (p) {
                        if (p.c === attackerColor && (p.t === 'r' || p.t === 'q')) return true;
                        break;
                    }
                    nr += dr; nc += dc;
                }
            }

            // Bishop / Queen diagonal rays
            const diagDirs = [[-1,-1],[-1,1],[1,-1],[1,1]];
            for (const [dr, dc] of diagDirs) {
                let nr = r + dr, nc = c + dc;
                while (inBounds(nr, nc)) {
                    const p = b[nr][nc];
                    if (p) {
                        if (p.c === attackerColor && (p.t === 'b' || p.t === 'q')) return true;
                        break;
                    }
                    nr += dr; nc += dc;
                }
            }

            return false;
        }

        function isInCheck(b, color) {
            const king = findKing(b, color);
            if (!king) return false;
            return isSquareAttacked(b, king.r, king.c, color === 'w' ? 'b' : 'w');
        }

        /**
         * Generate pseudo-legal moves for a piece at (r, c)
         */
        function generatePseudoMoves(b, r, c, castleRights, epTarget) {
            const piece = b[r][c];
            if (!piece) return [];
            const moves = [];
            const color = piece.c;
            const opp = color === 'w' ? 'b' : 'w';

            const pushMove = (tr, tc, extra = {}) => {
                moves.push({
                    from: { r, c },
                    to: { r: tr, c: tc },
                    piece: piece.t,
                    color,
                    captured: b[tr][tc] ? b[tr][tc].t : null,
                    ...extra
                });
            };

            if (piece.t === 'p') {
                const dir = color === 'w' ? -1 : 1;
                const startRow = color === 'w' ? 6 : 1;
                const promoRow = color === 'w' ? 0 : 7;

                // Single forward
                const nr = r + dir;
                if (inBounds(nr, c) && !b[nr][c]) {
                    if (nr === promoRow) {
                        for (const pt of ['q', 'r', 'b', 'n']) pushMove(nr, c, { promotion: pt });
                    } else {
                        pushMove(nr, c);
                        // Double forward
                        const nr2 = r + dir * 2;
                        if (r === startRow && !b[nr2][c]) {
                            pushMove(nr2, c, { isDoublePawn: true });
                        }
                    }
                }

                // Captures (including En Passant)
                for (const dc of [-1, 1]) {
                    const nc = c + dc;
                    if (!inBounds(nr, nc)) continue;
                    if (b[nr][nc] && b[nr][nc].c === opp) {
                        if (nr === promoRow) {
                            for (const pt of ['q', 'r', 'b', 'n']) pushMove(nr, nc, { promotion: pt });
                        } else {
                            pushMove(nr, nc);
                        }
                    } else if (epTarget && epTarget.r === nr && epTarget.c === nc) {
                        pushMove(nr, nc, { isEnPassant: true, captured: 'p' });
                    }
                }
            } else if (piece.t === 'n') {
                const offsets = [[-2,-1],[-2,1],[-1,-2],[-1,2],[1,-2],[1,2],[2,-1],[2,1]];
                for (const [dr, dc] of offsets) {
                    const nr = r + dr, nc = c + dc;
                    if (inBounds(nr, nc) && (!b[nr][nc] || b[nr][nc].c === opp)) {
                        pushMove(nr, nc);
                    }
                }
            } else if (piece.t === 'b' || piece.t === 'r' || piece.t === 'q') {
                const dirs = [];
                if (piece.t === 'b' || piece.t === 'q') dirs.push([-1,-1],[-1,1],[1,-1],[1,1]);
                if (piece.t === 'r' || piece.t === 'q') dirs.push([-1,0],[1,0],[0,-1],[0,1]);
                for (const [dr, dc] of dirs) {
                    let nr = r + dr, nc = c + dc;
                    while (inBounds(nr, nc)) {
                        if (!b[nr][nc]) {
                            pushMove(nr, nc);
                        } else {
                            if (b[nr][nc].c === opp) pushMove(nr, nc);
                            break;
                        }
                        nr += dr; nc += dc;
                    }
                }
            } else if (piece.t === 'k') {
                for (let dr = -1; dr <= 1; dr++) {
                    for (let dc = -1; dc <= 1; dc++) {
                        if (dr === 0 && dc === 0) continue;
                        const nr = r + dr, nc = c + dc;
                        if (inBounds(nr, nc) && (!b[nr][nc] || b[nr][nc].c === opp)) {
                            pushMove(nr, nc);
                        }
                    }
                }
                // Castling
                if (!isSquareAttacked(b, r, c, opp)) {
                    const row = color === 'w' ? 7 : 0;
                    if (r === row && c === 4) {
                        const kRight = color === 'w' ? castleRights.wK : castleRights.bK;
                        const qRight = color === 'w' ? castleRights.wQ : castleRights.bQ;
                        // Kingside
                        if (kRight && !b[row][5] && !b[row][6] && b[row][7]?.t === 'r' && b[row][7]?.c === color) {
                            if (!isSquareAttacked(b, row, 5, opp) && !isSquareAttacked(b, row, 6, opp)) {
                                pushMove(row, 6, { isCastle: 'K' });
                            }
                        }
                        // Queenside
                        if (qRight && !b[row][3] && !b[row][2] && !b[row][1] && b[row][0]?.t === 'r' && b[row][0]?.c === color) {
                            if (!isSquareAttacked(b, row, 3, opp) && !isSquareAttacked(b, row, 2, opp)) {
                                pushMove(row, 2, { isCastle: 'Q' });
                            }
                        }
                    }
                }
            }

            return moves;
        }

        /**
         * Apply a move to a cloned board and return the new state
         */
        function applyMoveToState(b, castleRights, epTarget, move) {
            const nb = cloneBoard(b);
            const nc = { ...castleRights };
            let nextEp = null;

            const piece = nb[move.from.r][move.from.c];
            nb[move.from.r][move.from.c] = null;

            if (move.isEnPassant) {
                const capRow = move.color === 'w' ? move.to.r + 1 : move.to.r - 1;
                nb[capRow][move.to.c] = null;
            }

            if (move.isCastle === 'K') {
                const row = move.to.r;
                nb[row][5] = nb[row][7];
                nb[row][7] = null;
            } else if (move.isCastle === 'Q') {
                const row = move.to.r;
                nb[row][3] = nb[row][0];
                nb[row][0] = null;
            }

            nb[move.to.r][move.to.c] = move.promotion ? { t: move.promotion, c: move.color } : piece;

            // Update double pawn en passant target
            if (move.isDoublePawn) {
                nextEp = { r: (move.from.r + move.to.r) / 2, c: move.from.c };
            }

            // Update castling rights
            if (piece.t === 'k') {
                if (move.color === 'w') { nc.wK = false; nc.wQ = false; }
                else { nc.bK = false; nc.bQ = false; }
            }
            if (move.from.r === 7 && move.from.c === 0) nc.wQ = false;
            if (move.from.r === 7 && move.from.c === 7) nc.wK = false;
            if (move.from.r === 0 && move.from.c === 0) nc.bQ = false;
            if (move.from.r === 0 && move.from.c === 7) nc.bK = false;
            if (move.to.r === 7 && move.to.c === 0) nc.wQ = false;
            if (move.to.r === 7 && move.to.c === 7) nc.wK = false;
            if (move.to.r === 0 && move.to.c === 0) nc.bQ = false;
            if (move.to.r === 0 && move.to.c === 7) nc.bK = false;

            return { board: nb, castling: nc, enPassant: nextEp };
        }

        /**
         * Generate all strictly legal moves for a color
         */
        function getAllLegalMoves(b, color, castleRights, epTarget) {
            const legal = [];
            for (let r = 0; r < 8; r++) {
                for (let c = 0; c < 8; c++) {
                    if (b[r][c] && b[r][c].c === color) {
                        const pseudo = generatePseudoMoves(b, r, c, castleRights, epTarget);
                        for (const m of pseudo) {
                            const nextState = applyMoveToState(b, castleRights, epTarget, m);
                            if (!isInCheck(nextState.board, color)) {
                                legal.push(m);
                            }
                        }
                    }
                }
            }
            return legal;
        }

        /**
         * Generate algebraic notation (SAN) for a move
         */
        function computeSAN(move, bBefore, castleBefore, epBefore, bAfter, nextColor, castleAfter, epAfter) {
            if (move.isCastle === 'K') {
                const check = isInCheck(bAfter, nextColor);
                const mate = check && getAllLegalMoves(bAfter, nextColor, castleAfter, epAfter).length === 0;
                return 'O-O' + (mate ? '#' : check ? '+' : '');
            }
            if (move.isCastle === 'Q') {
                const check = isInCheck(bAfter, nextColor);
                const mate = check && getAllLegalMoves(bAfter, nextColor, castleAfter, epAfter).length === 0;
                return 'O-O-O' + (mate ? '#' : check ? '+' : '');
            }

            let san = '';
            const dest = FILES[move.to.c] + (8 - move.to.r);
            const isCap = Boolean(move.captured);

            if (move.piece !== 'p') {
                san += move.piece.toUpperCase();
                // Disambiguation
                const others = getAllLegalMoves(bBefore, move.color, castleBefore, epBefore).filter(
                    m => m.piece === move.piece && m.to.r === move.to.r && m.to.c === move.to.c && (m.from.r !== move.from.r || m.from.c !== move.from.c)
                );
                if (others.length > 0) {
                    const sameFile = others.some(m => m.from.c === move.from.c);
                    const sameRank = others.some(m => m.from.r === move.from.r);
                    if (!sameFile) san += FILES[move.from.c];
                    else if (!sameRank) san += (8 - move.from.r);
                    else san += FILES[move.from.c] + (8 - move.from.r);
                }
            } else if (isCap) {
                san += FILES[move.from.c];
            }

            if (isCap) san += 'x';
            san += dest;
            if (move.promotion) san += '=' + move.promotion.toUpperCase();

            const check = isInCheck(bAfter, nextColor);
            if (check) {
                const mate = getAllLegalMoves(bAfter, nextColor, castleAfter, epAfter).length === 0;
                san += mate ? '#' : '+';
            }
            return san;
        }

        /**
         * Commit a move to the live game state
         */
        function executeMove(move) {
            const prevSnapshot = {
                board: cloneBoard(board),
                turn,
                castling: { ...castling },
                enPassant: enPassant ? { ...enPassant } : null,
                lastMove: lastMove ? { from: { ...lastMove.from }, to: { ...lastMove.to } } : null,
                captured: { w: [...captured.w], b: [...captured.b] },
                san: ''
            };

            const nextState = applyMoveToState(board, castling, enPassant, move);
            const nextColor = turn === 'w' ? 'b' : 'w';
            prevSnapshot.san = computeSAN(move, board, castling, enPassant, nextState.board, nextColor, nextState.castling, nextState.enPassant);

            board = nextState.board;
            castling = nextState.castling;
            enPassant = nextState.enPassant;
            lastMove = { from: { ...move.from }, to: { ...move.to } };

            if (move.captured) {
                const capturedColor = move.color === 'w' ? 'b' : 'w';
                captured[capturedColor].push(move.captured);
            }

            history.push(prevSnapshot);
            turn = nextColor;
            selected = null;
            validMoves = [];

            checkGameStatus();
            renderAll();

            // Trigger AI move if needed
            if (!gameOver && gameMode === 'ai' && turn === aiColor) {
                triggerAIMove();
            }
        }

        /**
         * Evaluate Checkmate / Stalemate
         */
        function checkGameStatus() {
            const legal = getAllLegalMoves(board, turn, castling, enPassant);
            const inCheck = isInCheck(board, turn);

            if (legal.length === 0) {
                gameOver = true;
                if (inCheck) {
                    const winner = turn === 'w' ? 'Black' : 'White';
                    showGameOverModal('🏆', 'Checkmate!', `${winner} wins the game.`);
                } else {
                    showGameOverModal('🤝', 'Stalemate!', 'The game ends in a draw.');
                }
            }
        }

        /**
         * Basic Minimax AI with Alpha-Beta Pruning & Piece-Square Tables
         */
        function evaluateBoard(b) {
            let score = 0;
            for (let r = 0; r < 8; r++) {
                for (let c = 0; c < 8; c++) {
                    const p = b[r][c];
                    if (!p) continue;
                    const idx = p.c === 'w' ? (r * 8 + c) : ((7 - r) * 8 + c);
                    const val = PIECE_VALUES[p.t] + (PST[p.t] ? PST[p.t][idx] : 0);
                    score += p.c === 'w' ? val : -val;
                }
            }
            return score;
        }

        function minimax(b, depth, alpha, beta, isMaximizing, castleRights, epTarget) {
            const color = isMaximizing ? 'w' : 'b';
            const moves = getAllLegalMoves(b, color, castleRights, epTarget);

            if (moves.length === 0) {
                if (isInCheck(b, color)) {
                    return isMaximizing ? -100000 - depth : 100000 + depth;
                }
                return 0; // Stalemate
            }

            if (depth === 0) return evaluateBoard(b);

            // Simple move ordering: captures & promotions first for better pruning
            moves.sort((a, bMove) => {
                const scoreA = (a.captured ? PIECE_VALUES[a.captured] : 0) + (a.promotion ? 800 : 0);
                const scoreB = (bMove.captured ? PIECE_VALUES[bMove.captured] : 0) + (bMove.promotion ? 800 : 0);
                return scoreB - scoreA;
            });

            if (isMaximizing) {
                let maxEval = -Infinity;
                for (const m of moves) {
                    const next = applyMoveToState(b, castleRights, epTarget, m);
                    const ev = minimax(next.board, depth - 1, alpha, beta, false, next.castling, next.enPassant);
                    maxEval = Math.max(maxEval, ev);
                    alpha = Math.max(alpha, ev);
                    if (beta <= alpha) break;
                }
                return maxEval;
            } else {
                let minEval = Infinity;
                for (const m of moves) {
                    const next = applyMoveToState(b, castleRights, epTarget, m);
                    const ev = minimax(next.board, depth - 1, alpha, beta, true, next.castling, next.enPassant);
                    minEval = Math.min(minEval, ev);
                    beta = Math.min(beta, ev);
                    if (beta <= alpha) break;
                }
                return minEval;
            }
        }

        function triggerAIMove() {
            aiThinking = true;
            aiThinkingEl.classList.remove('hidden');

            setTimeout(() => {
                if (gameOver || gameMode !== 'ai' || turn !== aiColor) {
                    aiThinking = false;
                    aiThinkingEl.classList.add('hidden');
                    return;
                }

                const depth = parseInt(aiDiffSelect.value, 10) || 2;
                const moves = getAllLegalMoves(board, aiColor, castling, enPassant);

                if (moves.length === 0) {
                    aiThinking = false;
                    aiThinkingEl.classList.add('hidden');
                    return;
                }

                // Add slight randomness for equal moves so games stay varied
                moves.sort(() => Math.random() - 0.5);

                let bestMove = moves[0];
                let bestScore = aiColor === 'w' ? -Infinity : Infinity;

                for (const m of moves) {
                    const next = applyMoveToState(board, castling, enPassant, m);
                    const score = minimax(next.board, depth - 1, -Infinity, Infinity, aiColor !== 'w', next.castling, next.enPassant);
                    if (aiColor === 'w' && score > bestScore) {
                        bestScore = score;
                        bestMove = m;
                    } else if (aiColor === 'b' && score < bestScore) {
                        bestScore = score;
                        bestMove = m;
                    }
                }

                aiThinking = false;
                aiThinkingEl.classList.add('hidden');
                executeMove(bestMove);
            }, 180);
        }

        /**
         * Handle Square Clicks
         */
        function onSquareClick(r, c) {
            if (gameOver || aiThinking || pendingPromotion) return;
            if (gameMode === 'ai' && turn === aiColor) return;

            const clickedPiece = board[r][c];

            // If a square is already selected, try making a move there
            if (selected) {
                const matchingMoves = validMoves.filter(m => m.to.r === r && m.to.c === c);
                if (matchingMoves.length > 0) {
                    // Check for pawn promotion
                    if (matchingMoves.some(m => m.promotion)) {
                        openPromotionModal(matchingMoves);
                        return;
                    }
                    executeMove(matchingMoves[0]);
                    return;
                }
            }

            // Select own piece
            if (clickedPiece && clickedPiece.c === turn) {
                if (selected && selected.r === r && selected.c === c) {
                    selected = null;
                    validMoves = [];
                } else {
                    selected = { r, c };
                    const allLegal = getAllLegalMoves(board, turn, castling, enPassant);
                    validMoves = allLegal.filter(m => m.from.r === r && m.from.c === c);
                }
            } else {
                selected = null;
                validMoves = [];
            }

            renderBoard();
        }

        /**
         * Promotion Modal
         */
        function openPromotionModal(promoMoves) {
            pendingPromotion = promoMoves;
            promotionChoicesEl.innerHTML = '';
            const color = promoMoves[0].color;

            ['q', 'r', 'b', 'n'].forEach(pt => {
                const move = promoMoves.find(m => m.promotion === pt);
                const btn = document.createElement('button');
                btn.className = 'game-btn aspect-square bg-slate-700 hover:bg-slate-600 border border-slate-500 rounded-xl flex items-center justify-center p-2';
                btn.innerHTML = PIECE_SVGS[color][pt];
                btn.addEventListener('click', () => {
                    promotionModal.classList.add('hidden');
                    promotionModal.classList.remove('flex');
                    pendingPromotion = null;
                    executeMove(move);
                });
                promotionChoicesEl.appendChild(btn);
            });

            promotionModal.classList.remove('hidden');
            promotionModal.classList.add('flex');
        }

        function showGameOverModal(icon, title, desc) {
            document.getElementById('gameover-icon').textContent = icon;
            document.getElementById('gameover-title').textContent = title;
            document.getElementById('gameover-desc').textContent = desc;
            gameoverModal.classList.remove('hidden');
            gameoverModal.classList.add('flex');
        }

        function hideModals() {
            promotionModal.classList.add('hidden');
            promotionModal.classList.remove('flex');
            gameoverModal.classList.add('hidden');
            gameoverModal.classList.remove('flex');
        }

        /**
         * Rendering Functions
         */
        function renderAll() {
            renderBoard();
            renderStatus();
            renderCaptured();
            renderMoveHistory();
            btnUndo.disabled = history.length === 0 || aiThinking;
        }

        function renderBoard() {
            boardEl.innerHTML = '';
            const kingInCheck = isInCheck(board, turn) ? findKing(board, turn) : null;

            for (let visualR = 0; visualR < 8; visualR++) {
                for (let visualC = 0; visualC < 8; visualC++) {
                    const r = flipped ? 7 - visualR : visualR;
                    const c = flipped ? 7 - visualC : visualC;

                    const sq = document.createElement('div');
                    const isLight = (r + c) % 2 === 0;
                    sq.className = `square ${isLight ? 'light' : 'dark'}`;

                    // Last move highlight
                    if (lastMove && ((lastMove.from.r === r && lastMove.from.c === c) || (lastMove.to.r === r && lastMove.to.c === c))) {
                        sq.classList.add('last-move');
                    }

                    // Selected square highlight
                    if (selected && selected.r === r && selected.c === c) {
                        sq.classList.add('selected');
                    }

                    // King in check highlight
                    if (kingInCheck && kingInCheck.r === r && kingInCheck.c === c) {
                        sq.classList.add('in-check');
                    }

                    // Coordinates
                    if (visualC === 0) {
                        const rankCoord = document.createElement('span');
                        rankCoord.className = 'coord coord-rank';
                        rankCoord.textContent = 8 - r;
                        sq.appendChild(rankCoord);
                    }
                    if (visualR === 7) {
                        const fileCoord = document.createElement('span');
                        fileCoord.className = 'coord coord-file';
                        fileCoord.textContent = FILES[c];
                        sq.appendChild(fileCoord);
                    }

                    // Piece SVG
                    const piece = board[r][c];
                    if (piece) {
                        sq.insertAdjacentHTML('beforeend', PIECE_SVGS[piece.c][piece.t]);
                    }

                    // Valid move indicator (dot or capture ring)
                    const matching = validMoves.find(m => m.to.r === r && m.to.c === c);
                    if (matching) {
                        const ind = document.createElement('div');
                        ind.className = (piece || matching.isEnPassant) ? 'capture-ring' : 'move-dot';
                        sq.appendChild(ind);
                    }

                    sq.addEventListener('click', () => onSquareClick(r, c));
                    boardEl.appendChild(sq);
                }
            }
        }

        function renderStatus() {
            const inCheck = isInCheck(board, turn);
            const legal = getAllLegalMoves(board, turn, castling, enPassant);

            // Badge color
            turnBadgeEl.className = turn === 'w'
                ? 'w-4 h-4 rounded-full bg-white border-2 border-slate-400 shadow-sm'
                : 'w-4 h-4 rounded-full bg-slate-900 border-2 border-slate-400 shadow-sm';

            if (legal.length === 0) {
                if (inCheck) {
                    const winner = turn === 'w' ? 'Black' : 'White';
                    statusTitleEl.textContent = `Checkmate!`;
                    statusSubtitleEl.textContent = `${winner} wins the game`;
                    statusTitleEl.className = 'text-sm font-bold text-rose-400';
                } else {
                    statusTitleEl.textContent = 'Stalemate';
                    statusSubtitleEl.textContent = 'Draw by stalemate';
                    statusTitleEl.className = 'text-sm font-bold text-amber-400';
                }
            } else {
                statusTitleEl.textContent = turn === 'w' ? "White's Turn" : "Black's Turn";
                statusTitleEl.className = 'text-sm font-bold text-white';
                statusSubtitleEl.textContent = inCheck ? 'Check!' : 'Select a piece to move';
                statusSubtitleEl.className = inCheck ? 'text-xs font-bold text-rose-400' : 'text-xs text-slate-400';
            }

            // Player bars active dot
            const topColor = flipped ? 'w' : 'b';
            const bottomColor = flipped ? 'b' : 'w';

            document.getElementById('top-player-name').textContent = topColor === 'w' ? 'White' : (gameMode === 'ai' ? 'Computer (Black)' : 'Black');
            document.getElementById('bottom-player-name').textContent = bottomColor === 'w' ? 'White' : (gameMode === 'ai' ? 'Computer (Black)' : 'Black');

            document.getElementById('top-player-dot').className = `w-3.5 h-3.5 rounded-full transition-colors ${turn === topColor && !gameOver ? 'bg-emerald-400 ring-2 ring-emerald-500/40' : 'bg-slate-600 ring-2 ring-slate-700'}`;
            document.getElementById('bottom-player-dot').className = `w-3.5 h-3.5 rounded-full transition-colors ${turn === bottomColor && !gameOver ? 'bg-emerald-400 ring-2 ring-emerald-500/40' : 'bg-slate-600 ring-2 ring-slate-700'}`;
        }

        function renderCaptured() {
            const topColor = flipped ? 'w' : 'b';
            const bottomColor = flipped ? 'b' : 'w';

            const renderList = (color) => {
                const opp = color === 'w' ? 'b' : 'w';
                const sorted = [...captured[opp]].sort((a, b) => MATERIAL_VAL[b] - MATERIAL_VAL[a]);
                return sorted.map(pt => `<span class="inline-block w-5 h-5 -mr-1">${PIECE_SVGS[opp][pt].replace('piece-svg', 'w-full h-full')}</span>`).join('');
            };

            document.getElementById('top-captured').innerHTML = renderList(topColor);
            document.getElementById('bottom-captured').innerHTML = renderList(bottomColor);

            // Calculate material advantage
            let wMat = 0, bMat = 0;
            for (let r = 0; r < 8; r++) {
                for (let c = 0; c < 8; c++) {
                    const p = board[r][c];
                    if (p) {
                        if (p.c === 'w') wMat += MATERIAL_VAL[p.t];
                        else bMat += MATERIAL_VAL[p.t];
                    }
                }
            }
            const diff = wMat - bMat;
            const topAdvEl = document.getElementById('top-advantage');
            const botAdvEl = document.getElementById('bottom-advantage');

            topAdvEl.classList.add('hidden');
            botAdvEl.classList.add('hidden');

            if (diff !== 0) {
                const advColor = diff > 0 ? 'w' : 'b';
                const text = `+${Math.abs(diff)}`;
                if (advColor === topColor) {
                    topAdvEl.textContent = text;
                    topAdvEl.classList.remove('hidden');
                } else {
                    botAdvEl.textContent = text;
                    botAdvEl.classList.remove('hidden');
                }
            }
        }

        function renderMoveHistory() {
            moveCountEl.textContent = `${history.length} move${history.length === 1 ? '' : 's'}`;
            if (history.length === 0) {
                moveHistoryEl.innerHTML = '<div class="text-center text-slate-500 text-xs py-8 italic">No moves yet</div>';
                return;
            }

            let html = '<div class="grid grid-cols-[36px_1fr_1fr] gap-y-1 gap-x-2 text-xs sm:text-sm font-mono">';
            for (let i = 0; i < history.length; i += 2) {
                const moveNum = Math.floor(i / 2) + 1;
                const wSan = history[i].san;
                const bSan = history[i + 1] ? history[i + 1].san : '';
                html += `<div class="text-slate-500 font-semibold py-0.5 pl-1">${moveNum}.</div>`;
                html += `<div class="text-slate-100 bg-slate-800/80 rounded px-2 py-0.5 font-medium">${wSan}</div>`;
                html += `<div class="text-slate-200 ${bSan ? 'bg-slate-800/50' : ''} rounded px-2 py-0.5 font-medium">${bSan}</div>`;
            }
            html += '</div>';
            moveHistoryEl.innerHTML = html;
            moveHistoryEl.scrollTop = moveHistoryEl.scrollHeight;
        }

        /**
         * Undo Last Move
         */
        function undoMove() {
            if (history.length === 0 || aiThinking) return;

            const popOne = () => {
                const snap = history.pop();
                board = snap.board;
                turn = snap.turn;
                castling = snap.castling;
                enPassant = snap.enPassant;
                lastMove = snap.lastMove;
                captured = snap.captured;
            };

            popOne();
            // In AI mode, undo both the AI's move and the player's move so it's the player's turn again
            if (gameMode === 'ai' && turn === aiColor && history.length > 0) {
                popOne();
            }

            selected = null;
            validMoves = [];
            gameOver = false;
            hideModals();
            renderAll();
        }

        /**
         * UI Event Listeners
         */
        btnUndo.addEventListener('click', undoMove);

        btnFlip.addEventListener('click', () => {
            flipped = !flipped;
            renderAll();
        });

        btnNew.addEventListener('click', initGame);
        document.getElementById('gameover-new').addEventListener('click', initGame);
        document.getElementById('gameover-close').addEventListener('click', hideModals);

        modePvpBtn.addEventListener('click', () => {
            gameMode = 'pvp';
            modePvpBtn.className = 'game-btn py-2 px-3 rounded-lg text-sm font-semibold border border-sky-500 bg-sky-600 text-white';
            modeAiBtn.className = 'game-btn py-2 px-3 rounded-lg text-sm font-semibold border border-slate-600 bg-slate-700 text-slate-200 hover:bg-slate-600';
            aiOptionsEl.classList.add('hidden');
            initGame();
        });

        modeAiBtn.addEventListener('click', () => {
            gameMode = 'ai';
            modeAiBtn.className = 'game-btn py-2 px-3 rounded-lg text-sm font-semibold border border-sky-500 bg-sky-600 text-white';
            modePvpBtn.className = 'game-btn py-2 px-3 rounded-lg text-sm font-semibold border border-slate-600 bg-slate-700 text-slate-200 hover:bg-slate-600';
            aiOptionsEl.classList.remove('hidden');
            initGame();
        });

        themeToggleBtn.addEventListener('click', () => {
            if (theme === 'slate') {
                theme = 'wood';
                appEl.classList.replace('theme-slate', 'theme-wood');
                document.getElementById('theme-icon').textContent = '🪨';
                document.getElementById('theme-label').textContent = 'Slate';
            } else {
                theme = 'slate';
                appEl.classList.replace('theme-wood', 'theme-slate');
                document.getElementById('theme-icon').textContent = '🪵';
                document.getElementById('theme-label').textContent = 'Wood';
            }
        });

        // Boot the game
        window.onload = initGame;
    </script>
</body>
</html>
