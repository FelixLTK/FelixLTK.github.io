<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Krillion Question Maker</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & Space Grotesk -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Space+Grotesk:wght@600;700&display=swap" rel="stylesheet">
    <!-- Tone.js for Game Show Sound Effects -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>
    <!-- Lucide Icons via SVG CDN -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Space Grotesk', 'sans-serif'],
                    },
                    colors: {
                        krillion: {
                            bg: '#090612',
                            card: '#130d24',
                            cardLight: '#1c1433',
                            purple: '#9333ea',
                            purpleGlow: '#c084fc',
                            gold: '#f59e0b',
                            goldLight: '#fde68a',
                            cyan: '#06b6d4',
                            pink: '#ec4899',
                        }
                    },
                    boxShadow: {
                        'neon-purple': '0 0 20px rgba(147, 51, 234, 0.45)',
                        'neon-gold': '0 0 20px rgba(245, 158, 11, 0.45)',
                        'neon-cyan': '0 0 20px rgba(6, 182, 212, 0.45)',
                        'neon-green': '0 0 25px rgba(34, 197, 94, 0.6)',
                        'neon-red': '0 0 25px rgba(239, 68, 68, 0.6)',
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #090612;
            background-image: 
                radial-gradient(circle at 15% 15%, rgba(147, 51, 234, 0.16) 0%, transparent 40%),
                radial-gradient(circle at 85% 85%, rgba(245, 158, 11, 0.12) 0%, transparent 40%),
                radial-gradient(circle at 50% 50%, rgba(6, 182, 212, 0.06) 0%, transparent 60%);
            background-attachment: fixed;
            color: #f8fafc;
        }

        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #090612;
        }
        ::-webkit-scrollbar-thumb {
            background: #2e1065;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #9333ea;
        }

        /* Game show animations */
        @keyframes pulseGlow {
            0%, 100% { box-shadow: 0 0 15px rgba(147, 51, 234, 0.4); }
            50% { box-shadow: 0 0 30px rgba(192, 132, 252, 0.8); }
        }

        @keyframes correctPop {
            0% { transform: scale(1); }
            40% { transform: scale(1.03); }
            100% { transform: scale(1); }
        }

        @keyframes wrongShake {
            0%, 100% { transform: translateX(0); }
            20% { transform: translateX(-8px); }
            40% { transform: translateX(8px); }
            60% { transform: translateX(-5px); }
            80% { transform: translateX(5px); }
        }

        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(14px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .animate-correct {
            animation: correctPop 0.45s ease-out;
        }
        .animate-wrong {
            animation: wrongShake 0.45s ease-out;
        }
        .animate-fade-in {
            animation: fadeInUp 0.35s ease-out forwards;
        }

        /* Diamond Game Show Option Styling */
        .option-btn {
            transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .option-btn:hover:not(:disabled) {
            transform: translateY(-2px);
            border-color: #c084fc;
            box-shadow: 0 0 16px rgba(147, 51, 234, 0.35);
        }
        .option-btn:active:not(:disabled) {
            transform: translateY(0);
        }

        /* Sound-wave equalizer bar animation */
        @keyframes eqBar {
            0%, 100% { height: 6px; }
            50% { height: 22px; }
        }
        .eq-bar {
            width: 4px;
            border-radius: 2px;
            animation: eqBar 0.8s ease-in-out infinite;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col font-sans antialiased selection:bg-purple-600 selection:text-white">

    <!-- Toast Notification Container (Replaces alert()) -->
    <div id="toast-container" class="fixed top-5 right-5 z-50 flex flex-col gap-3 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

    <!-- Custom Confirm Modal (Replaces confirm()) -->
    <div id="confirm-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-4">
        <div class="bg-krillion-card border border-purple-500/40 rounded-2xl max-w-md w-full p-6 shadow-neon-purple animate-fade-in">
            <h3 id="confirm-title" class="text-xl font-display font-bold text-white mb-2">Confirm Action</h3>
            <p id="confirm-message" class="text-slate-300 text-sm mb-6">Are you sure you want to proceed?</p>
            <div class="flex justify-end gap-3">
                <button id="confirm-cancel-btn" class="px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 font-medium transition">Cancel</button>
                <button id="confirm-ok-btn" class="px-4 py-2 rounded-xl bg-gradient-to-r from-red-600 to-pink-600 hover:from-red-500 hover:to-pink-500 text-white font-semibold shadow-lg transition">Confirm</button>
            </div>
        </div>
    </div>

    <!-- Header Navigation -->
    <header class="sticky top-0 z-40 border-b border-purple-500/20 bg-krillion-bg/85 backdrop-blur-md">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col sm:flex-row items-center justify-between py-3 gap-3">
                <!-- Brand Logo -->
                <div class="flex items-center gap-3 cursor-pointer" onclick="switchTab('creator')">
                    <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-purple-600 via-fuchsia-500 to-amber-500 flex items-center justify-center shadow-neon-purple">
                        <span class="font-display font-black text-xl text-white">K</span>
                    </div>
                    <div>
                        <h1 class="font-display font-bold text-xl tracking-tight bg-gradient-to-r from-purple-300 via-amber-300 to-cyan-300 bg-clip-text text-transparent">
                            KRILLION MAKER
                        </h1>
                        <p class="text-[11px] uppercase tracking-widest text-purple-300/80 font-semibold -mt-0.5">Custom Trivia Studio</p>
                    </div>
                </div>

                <!-- Navigation Tabs -->
                <nav class="flex items-center gap-1.5 bg-krillion-card p-1.5 rounded-2xl border border-purple-500/25 w-full sm:w-auto justify-center">
                    <button onclick="switchTab('creator')" id="tab-creator" class="tab-btn flex items-center gap-2 px-4 py-2 rounded-xl text-sm font-semibold transition-all">
                        <i data-lucide="plus-circle" class="w-4 h-4"></i>
                        <span>Creator</span>
                    </button>
                    <button onclick="switchTab('bank')" id="tab-bank" class="tab-btn flex items-center gap-2 px-4 py-2 rounded-xl text-sm font-semibold transition-all">
                        <i data-lucide="layers" class="w-4 h-4"></i>
                        <span>Bank</span>
                        <span id="bank-count-badge" class="ml-1 px-2 py-0.5 text-xs rounded-full bg-purple-600/40 text-purple-200 border border-purple-400/30">0</span>
                    </button>
                    <button onclick="switchTab('play')" id="tab-play" class="tab-btn flex items-center gap-2 px-4 py-2 rounded-xl text-sm font-semibold transition-all">
                        <i data-lucide="play" class="w-4 h-4"></i>
                        <span>Play Mode</span>
                    </button>
                </nav>

                <!-- Sound Toggle -->
                <div class="hidden sm:flex items-center gap-2">
                    <button id="sound-toggle-btn" onclick="toggleSound()" class="p-2.5 rounded-xl bg-krillion-card border border-purple-500/25 text-purple-200 hover:text-amber-300 hover:border-amber-400/40 transition" title="Toggle Game Sounds">
                        <i id="sound-icon" data-lucide="volume-2" class="w-5 h-5"></i>
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- Main Content Container -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8">

        <!-- ==================== 1. QUESTION CREATOR VIEW ==================== -->
        <section id="view-creator" class="view-section animate-fade-in">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
                <!-- Left: Form -->
                <div class="lg:col-span-7 bg-krillion-card border border-purple-500/30 rounded-3xl p-5 sm:p-7 shadow-xl">
                    <div class="flex items-center justify-between mb-6">
                        <div>
                            <h2 id="form-heading" class="font-display text-2xl font-bold text-white">Create New Question</h2>
                            <p class="text-slate-400 text-sm mt-0.5">Design a question worthy of a Krillion prize pool.</p>
                        </div>
                        <button id="cancel-edit-btn" onclick="resetForm()" class="hidden px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300 text-xs font-semibold transition">
                            Cancel Edit
                        </button>
                    </div>

                    <form id="question-form" onsubmit="handleSaveQuestion(event)" class="space-y-5">
                        <input type="hidden" id="edit-id" value="">

                        <!-- Question Prompt -->
                        <div>
                            <label for="q-text" class="block text-sm font-semibold text-purple-200 mb-2">Question Prompt *</label>
                            <textarea id="q-text" rows="3" required placeholder="e.g., Which planet in our solar system has the most moons?"
                                class="w-full rounded-2xl bg-krillion-bg border border-purple-500/30 px-4 py-3 text-white placeholder-slate-500 focus:outline-none focus:border-amber-400 focus:ring-2 focus:ring-amber-400/20 transition resize-none"></textarea>
                        </div>

                        <!-- Difficulty / Value Tier -->
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label for="q-value-preset" class="block text-sm font-semibold text-purple-200 mb-2">Krillion Value Tier</label>
                                <select id="q-value-preset" onchange="syncCustomValue(this.value)"
                                    class="w-full rounded-2xl bg-krillion-bg border border-purple-500/30 px-4 py-3 text-amber-300 font-semibold focus:outline-none focus:border-amber-400 transition">
                                    <option value="100">100 Krillion (Warm-Up)</option>
                                    <option value="500">500 Krillion (Easy)</option>
                                    <option value="1000" selected>1,000 Krillion (Standard)</option>
                                    <option value="5000">5,000 Krillion (Tricky)</option>
                                    <option value="25000">25,000 Krillion (Hard)</option>
                                    <option value="100000">100,000 Krillion (Expert)</option>
                                    <option value="1000000">1,000,000 Krillion (Jackpot)</option>
                                    <option value="custom">Custom Value...</option>
                                </select>
                            </div>
                            <div>
                                <label for="q-value-custom" class="block text-sm font-semibold text-purple-200 mb-2">Custom Points</label>
                                <input type="number" id="q-value-custom" min="1" step="1" value="1000" required
                                    class="w-full rounded-2xl bg-krillion-bg border border-purple-500/30 px-4 py-3 text-white font-semibold focus:outline-none focus:border-amber-400 transition"
                                    placeholder="Enter custom value">
                            </div>
                        </div>

                        <!-- 4 Multiple Choice Options -->
                        <div>
                            <div class="flex items-center justify-between mb-2">
                                <label class="block text-sm font-semibold text-purple-200">Answer Options (Select the correct one) *</label>
                                <span class="text-xs text-amber-300 font-medium">Click radio badge to mark correct</span>
                            </div>

                            <div class="grid grid-cols-1 gap-3">
                                <!-- Option A -->
                                <div class="flex items-center gap-3 bg-krillion-bg p-2 rounded-2xl border border-purple-500/25 focus-within:border-purple-400 transition">
                                    <label class="flex items-center gap-2 cursor-pointer pl-2 shrink-0">
                                        <input type="radio" name="correct-answer" value="0" checked class="w-4 h-4 accent-emerald-400">
                                        <span class="w-8 h-8 rounded-xl bg-purple-600/30 text-purple-200 font-display font-bold flex items-center justify-center">A</span>
                                    </label>
                                    <input type="text" id="opt-0" required placeholder="Option A..." oninput="updatePreview()"
                                        class="w-full bg-transparent text-white placeholder-slate-500 py-2 pr-3 focus:outline-none">
                                </div>

                                <!-- Option B -->
                                <div class="flex items-center gap-3 bg-krillion-bg p-2 rounded-2xl border border-purple-500/25 focus-within:border-purple-400 transition">
                                    <label class="flex items-center gap-2 cursor-pointer pl-2 shrink-0">
                                        <input type="radio" name="correct-answer" value="1" class="w-4 h-4 accent-emerald-400">
                                        <span class="w-8 h-8 rounded-xl bg-purple-600/30 text-purple-200 font-display font-bold flex items-center justify-center">B</span>
                                    </label>
                                    <input type="text" id="opt-1" required placeholder="Option B..." oninput="updatePreview()"
                                        class="w-full bg-transparent text-white placeholder-slate-500 py-2 pr-3 focus:outline-none">
                                </div>

                                <!-- Option C -->
                                <div class="flex items-center gap-3 bg-krillion-bg p-2 rounded-2xl border border-purple-500/25 focus-within:border-purple-400 transition">
                                    <label class="flex items-center gap-2 cursor-pointer pl-2 shrink-0">
                                        <input type="radio" name="correct-answer" value="2" class="w-4 h-4 accent-emerald-400">
                                        <span class="w-8 h-8 rounded-xl bg-purple-600/30 text-purple-200 font-display font-bold flex items-center justify-center">C</span>
                                    </label>
                                    <input type="text" id="opt-2" required placeholder="Option C..." oninput="updatePreview()"
                                        class="w-full bg-transparent text-white placeholder-slate-500 py-2 pr-3 focus:outline-none">
                                </div>

                                <!-- Option D -->
                                <div class="flex items-center gap-3 bg-krillion-bg p-2 rounded-2xl border border-purple-500/25 focus-within:border-purple-400 transition">
                                    <label class="flex items-center gap-2 cursor-pointer pl-2 shrink-0">
                                        <input type="radio" name="correct-answer" value="3" class="w-4 h-4 accent-emerald-400">
                                        <span class="w-8 h-8 rounded-xl bg-purple-600/30 text-purple-200 font-display font-bold flex items-center justify-center">D</span>
                                    </label>
                                    <input type="text" id="opt-3" required placeholder="Option D..." oninput="updatePreview()"
                                        class="w-full bg-transparent text-white placeholder-slate-500 py-2 pr-3 focus:outline-none">
                                </div>
                            </div>
                        </div>

                        <!-- Optional Hint / Explanation -->
                        <div>
                            <label for="q-hint" class="block text-sm font-semibold text-purple-200 mb-2">Hint / Explanation <span class="text-slate-400 font-normal">(Optional)</span></label>
                            <textarea id="q-hint" rows="2" placeholder="Provide a helpful clue for players using the Hint lifeline..."
                                class="w-full rounded-2xl bg-krillion-bg border border-purple-500/30 px-4 py-3 text-white placeholder-slate-500 focus:outline-none focus:border-cyan-400 transition resize-none"></textarea>
                        </div>

                        <!-- Submit Button -->
                        <div class="pt-2 flex flex-col sm:flex-row gap-3">
                            <button type="submit" id="save-btn" class="flex-1 py-3.5 px-6 rounded-2xl bg-gradient-to-r from-purple-600 via-fuchsia-600 to-amber-500 hover:from-purple-500 hover:to-amber-400 text-white font-display font-bold text-base shadow-neon-purple transition transform active:scale-[0.98] flex items-center justify-center gap-2">
                                <i data-lucide="save" class="w-5 h-5"></i>
                                <span id="save-btn-text">Save to Question Bank</span>
                            </button>
                            <button type="button" onclick="resetForm()" class="py-3.5 px-5 rounded-2xl bg-slate-800/80 hover:bg-slate-700 text-slate-300 font-semibold transition">
                                Clear
                            </button>
                        </div>
                    </form>
                </div>

                <!-- Right: Live Stage Preview -->
                <div class="lg:col-span-5 lg:sticky lg:top-24">
                    <div class="bg-krillion-card border border-amber-500/30 rounded-3xl p-5 sm:p-6 shadow-xl relative overflow-hidden">
                        <div class="absolute -top-20 -right-20 w-44 h-44 bg-purple-600/20 rounded-full blur-3xl pointer-events-none"></div>
                        <div class="flex items-center justify-between mb-4">
                            <span class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-cyan-300 bg-cyan-500/10 border border-cyan-500/30 px-3 py-1 rounded-full">
                                <span class="w-2 h-2 rounded-full bg-cyan-400 animate-pulse"></span>
                                Live Stage Preview
                            </span>
                            <span id="preview-value" class="font-display font-bold text-amber-300 bg-amber-500/10 border border-amber-500/30 px-3 py-1 rounded-full text-sm">
                                1,000 K
                            </span>
                        </div>

                        <div class="bg-krillion-bg/90 border border-purple-500/30 rounded-2xl p-5 text-center mb-4 min-h-[110px] flex items-center justify-center">
                            <p id="preview-question" class="font-display text-lg font-bold text-white leading-snug">
                                Your question prompt will appear here on the Krillion stage...
                            </p>
                        </div>

                        <div class="grid grid-cols-1 gap-2.5">
                            <div id="prev-opt-0" class="flex items-center gap-3 p-3 rounded-xl bg-krillion-cardLight border border-purple-500/25 text-sm">
                                <span class="font-display font-bold text-amber-400">A:</span>
                                <span class="text-slate-300 truncate">Option A</span>
                            </div>
                            <div id="prev-opt-1" class="flex items-center gap-3 p-3 rounded-xl bg-krillion-cardLight border border-purple-500/25 text-sm">
                                <span class="font-display font-bold text-amber-400">B:</span>
                                <span class="text-slate-300 truncate">Option B</span>
                            </div>
                            <div id="prev-opt-2" class="flex items-center gap-3 p-3 rounded-xl bg-krillion-cardLight border border-purple-500/25 text-sm">
                                <span class="font-display font-bold text-amber-400">C:</span>
                                <span class="text-slate-300 truncate">Option C</span>
                            </div>
                            <div id="prev-opt-3" class="flex items-center gap-3 p-3 rounded-xl bg-krillion-cardLight border border-purple-500/25 text-sm">
                                <span class="font-display font-bold text-amber-400">D:</span>
                                <span class="text-slate-300 truncate">Option D</span>
                            </div>
                        </div>

                        <div id="preview-hint-box" class="hidden mt-4 p-3 rounded-xl bg-cyan-500/10 border border-cyan-500/30 text-xs text-cyan-200 flex items-start gap-2">
                            <i data-lucide="lightbulb" class="w-4 h-4 text-cyan-400 shrink-0 mt-0.5"></i>
                            <span id="preview-hint-text"></span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== 2. QUESTION BANK VIEW ==================== -->
        <section id="view-bank" class="view-section hidden animate-fade-in">
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-6">
                <div>
                    <h2 class="font-display text-2xl sm:text-3xl font-bold text-white">Question Bank</h2>
                    <p class="text-slate-400 text-sm">Manage, reorder, edit, or export your custom Krillion deck.</p>
                </div>

                <!-- Import / Export / Start Actions -->
                <div class="flex flex-wrap items-center gap-2.5">
                    <label class="cursor-pointer px-4 py-2.5 rounded-xl bg-krillion-card hover:bg-krillion-cardLight border border-purple-500/30 text-purple-200 text-sm font-semibold flex items-center gap-2 transition">
                        <i data-lucide="upload" class="w-4 h-4"></i>
                        <span>Import JSON</span>
                        <input type="file" accept=".json,application/json" onchange="importQuestionsJSON(event)" class="hidden">
                    </label>
                    <button onclick="exportQuestionsJSON()" class="px-4 py-2.5 rounded-xl bg-krillion-card hover:bg-krillion-cardLight border border-amber-500/30 text-amber-300 text-sm font-semibold flex items-center gap-2 transition">
                        <i data-lucide="download" class="w-4 h-4"></i>
                        <span>Export JSON</span>
                    </button>
                    <button onclick="switchTab('play')" class="px-4 py-2.5 rounded-xl bg-gradient-to-r from-purple-600 to-amber-500 hover:from-purple-500 hover:to-amber-400 text-white text-sm font-bold flex items-center gap-2 shadow-neon-purple transition">
                        <i data-lucide="play" class="w-4 h-4"></i>
                        <span>Play Deck</span>
                    </button>
                </div>
            </div>

            <!-- Question List Container -->
            <div id="bank-list" class="grid grid-cols-1 gap-4">
                <!-- Populated dynamically via JS -->
            </div>

            <!-- Empty State -->
            <div id="bank-empty" class="hidden text-center py-16 bg-krillion-card border border-dashed border-purple-500/30 rounded-3xl">
                <div class="w-16 h-16 rounded-2xl bg-purple-600/20 text-purple-300 flex items-center justify-center mx-auto mb-4">
                    <i data-lucide="inbox" class="w-8 h-8"></i>
                </div>
                <h3 class="font-display text-xl font-bold text-white mb-1">Your Question Bank is empty</h3>
                <p class="text-slate-400 text-sm mb-5">Create your first question or import a JSON deck to get started.</p>
                <button onclick="switchTab('creator')" class="px-5 py-2.5 rounded-xl bg-purple-600 hover:bg-purple-500 text-white font-semibold transition">
                    Create a Question
                </button>
            </div>
        </section>

        <!-- ==================== 3. PLAY MODE VIEW ==================== -->
        <section id="view-play" class="view-section hidden animate-fade-in">
            <!-- Start Screen -->
            <div id="play-start-screen" class="max-w-2xl mx-auto text-center py-10 px-6 bg-krillion-card border border-purple-500/30 rounded-3xl shadow-2xl relative overflow-hidden">
                <div class="absolute inset-0 bg-gradient-to-b from-purple-600/10 via-transparent to-amber-500/10 pointer-events-none"></div>
                <div class="relative">
                    <div class="w-20 h-20 rounded-3xl bg-gradient-to-br from-purple-600 via-fuchsia-500 to-amber-400 flex items-center justify-center mx-auto mb-5 shadow-neon-purple">
                        <i data-lucide="trophy" class="w-10 h-10 text-white"></i>
                    </div>
                    <h2 class="font-display text-3xl sm:text-4xl font-extrabold text-white mb-3">Ready for Krillion?</h2>
                    <p class="text-slate-300 mb-6 max-w-md mx-auto">
                        Test your knowledge with <span id="play-total-preview" class="font-bold text-amber-300">0</span> custom questions. Use your lifelines wisely before the clock runs out!
                    </p>

                    <div class="grid grid-cols-3 gap-3 max-w-sm mx-auto mb-8 text-xs font-semibold">
                        <div class="p-3 rounded-2xl bg-krillion-bg border border-purple-500/30 text-purple-200">
                            <span class="block text-base font-display font-bold text-amber-300">50:50</span>
                            Eliminate 2
                        </div>
                        <div class="p-3 rounded-2xl bg-krillion-bg border border-purple-500/30 text-purple-200">
                            <span class="block text-base font-display font-bold text-cyan-300">Hint</span>
                            Reveal Clue
                        </div>
                        <div class="p-3 rounded-2xl bg-krillion-bg border border-purple-500/30 text-purple-200">
                            <span class="block text-base font-display font-bold text-pink-300">Skip</span>
                            Next Q
                        </div>
                    </div>

                    <button onclick="startGame()" class="px-8 py-4 rounded-2xl bg-gradient-to-r from-purple-600 via-fuchsia-600 to-amber-500 hover:from-purple-500 hover:to-amber-400 text-white font-display font-bold text-lg shadow-neon-purple transition transform hover:scale-105 active:scale-95">
                        Start Show Now
                    </button>
                </div>
            </div>

            <!-- Active Game Stage -->
            <div id="play-stage" class="hidden max-w-4xl mx-auto space-y-5">
                <!-- Top HUD: Score, Progress, Timer -->
                <div class="grid grid-cols-3 gap-3 sm:gap-4 items-center bg-krillion-card border border-purple-500/30 rounded-2xl p-4">
                    <div>
                        <p class="text-[11px] uppercase tracking-wider text-slate-400 font-semibold">Question</p>
                        <p id="hud-progress" class="font-display font-bold text-lg sm:text-xl text-white">1 / 3</p>
                    </div>
                    <div class="text-center">
                        <p class="text-[11px] uppercase tracking-wider text-slate-400 font-semibold">Time Left</p>
                        <div class="inline-flex items-center justify-center gap-2">
                            <span id="hud-timer" class="font-display font-extrabold text-2xl sm:text-3xl text-cyan-300">30</span>
                            <span class="text-xs text-slate-400">s</span>
                        </div>
                    </div>
                    <div class="text-right">
                        <p class="text-[11px] uppercase tracking-wider text-slate-400 font-semibold">Score</p>
                        <p id="hud-score" class="font-display font-bold text-lg sm:text-xl text-amber-300">0 K</p>
                    </div>
                </div>

                <!-- Timer Progress Bar -->
                <div class="w-full h-2 bg-krillion-card rounded-full overflow-hidden border border-purple-500/20">
                    <div id="timer-bar" class="h-full bg-gradient-to-r from-cyan-400 via-purple-500 to-amber-400 transition-all duration-1000 linear" style="width: 100%"></div>
                </div>

                <!-- Lifelines Bar -->
                <div class="flex flex-wrap items-center justify-between gap-3">
                    <div class="flex items-center gap-2">
                        <button id="ll-5050" onclick="useLifeline5050()" class="px-4 py-2 rounded-xl bg-krillion-card border border-amber-500/40 hover:bg-amber-500/20 text-amber-300 font-display font-bold text-sm transition flex items-center gap-1.5 disabled:opacity-35 disabled:cursor-not-allowed">
                            <span>50:50</span>
                        </button>
                        <button id="ll-hint" onclick="useLifelineHint()" class="px-4 py-2 rounded-xl bg-krillion-card border border-cyan-500/40 hover:bg-cyan-500/20 text-cyan-300 font-display font-bold text-sm transition flex items-center gap-1.5 disabled:opacity-35 disabled:cursor-not-allowed">
                            <i data-lucide="lightbulb" class="w-4 h-4"></i>
                            <span>Hint</span>
                        </button>
                        <button id="ll-skip" onclick="useLifelineSkip()" class="px-4 py-2 rounded-xl bg-krillion-card border border-pink-500/40 hover:bg-pink-500/20 text-pink-300 font-display font-bold text-sm transition flex items-center gap-1.5 disabled:opacity-35 disabled:cursor-not-allowed">
                            <i data-lucide="skip-forward" class="w-4 h-4"></i>
                            <span>Skip</span>
                        </button>
                    </div>

                    <!-- Equalizer Visual Feedback -->
                    <div id="eq-visualizer" class="hidden sm:flex items-center gap-1 h-6 px-3 rounded-full bg-krillion-card border border-purple-500/20">
                        <div class="eq-bar bg-purple-400" style="animation-delay: 0s"></div>
                        <div class="eq-bar bg-amber-400" style="animation-delay: 0.2s"></div>
                        <div class="eq-bar bg-cyan-400" style="animation-delay: 0.4s"></div>
                        <div class="eq-bar bg-pink-400" style="animation-delay: 0.1s"></div>
                    </div>
                </div>

                <!-- Question Stage Card -->
                <div id="stage-card" class="bg-krillion-card border-2 border-purple-500/40 rounded-3xl p-6 sm:p-10 text-center shadow-neon-purple relative overflow-hidden">
                    <span id="stage-value-badge" class="inline-block mb-4 px-4 py-1 rounded-full bg-amber-500/15 border border-amber-400/40 text-amber-300 font-display font-bold text-sm tracking-wide">
                        For 1,000 Krillion Points
                    </span>
                    <h3 id="stage-question" class="font-display text-2xl sm:text-3xl font-bold text-white leading-snug">
                        Question text goes here?
                    </h3>
                </div>

                <!-- Hint Banner -->
                <div id="stage-hint-banner" class="hidden p-4 rounded-2xl bg-cyan-500/10 border border-cyan-500/40 text-cyan-200 flex items-center gap-3 animate-fade-in">
                    <i data-lucide="sparkles" class="w-5 h-5 text-cyan-400 shrink-0"></i>
                    <div>
                        <span class="text-xs uppercase font-bold tracking-wider text-cyan-400 block">Hint</span>
                        <p id="stage-hint-text" class="text-sm font-medium"></p>
                    </div>
                </div>

                <!-- 4 Answer Options Grid -->
                <div id="stage-options" class="grid grid-cols-1 sm:grid-cols-2 gap-3.5 sm:gap-4">
                    <!-- Populated via JS -->
                </div>

                <!-- Instant Feedback & Next Button -->
                <div id="stage-feedback" class="hidden flex flex-col sm:flex-row items-center justify-between gap-4 p-4 rounded-2xl border animate-fade-in">
                    <div class="flex items-center gap-3">
                        <div id="feedback-icon" class="w-10 h-10 rounded-xl flex items-center justify-center font-bold text-xl"></div>
                        <div>
                            <p id="feedback-title" class="font-display font-bold text-lg"></p>
                            <p id="feedback-sub" class="text-sm opacity-90"></p>
                        </div>
                    </div>
                    <button id="next-q-btn" onclick="nextQuestion()" class="w-full sm:w-auto px-6 py-3 rounded-xl bg-white text-krillion-bg font-display font-bold hover:bg-amber-300 transition flex items-center justify-center gap-2">
                        <span>Next Question</span>
                        <i data-lucide="arrow-right" class="w-4 h-4"></i>
                    </button>
                </div>
            </div>

            <!-- Game Over Summary Screen -->
            <div id="play-summary" class="hidden max-w-2xl mx-auto text-center py-10 px-6 bg-krillion-card border border-amber-500/40 rounded-3xl shadow-neon-gold animate-fade-in">
                <div class="w-20 h-20 rounded-full bg-gradient-to-br from-amber-400 to-purple-600 flex items-center justify-center mx-auto mb-5 shadow-neon-gold">
                    <i data-lucide="award" class="w-10 h-10 text-white"></i>
                </div>
                <h2 class="font-display text-3xl sm:text-4xl font-extrabold text-white mb-2">Show Complete!</h2>
                <p class="text-slate-300 mb-6">Here is your final Krillion haul:</p>

                <div class="bg-krillion-bg border border-purple-500/30 rounded-2xl p-6 mb-6">
                    <p class="text-xs uppercase tracking-widest text-purple-300 font-bold mb-1">Total Score</p>
                    <p id="summary-score" class="font-display text-4xl sm:text-5xl font-extrabold bg-gradient-to-r from-amber-300 via-yellow-200 to-amber-500 bg-clip-text text-transparent">
                        0 K
                    </p>
                    <div class="mt-4 pt-4 border-t border-purple-500/20 flex justify-center gap-8 text-sm">
                        <div>
                            <span class="text-slate-400 block">Correct</span>
                            <span id="summary-correct" class="font-bold text-emerald-400 text-lg">0 / 0</span>
                        </div>
                        <div>
                            <span class="text-slate-400 block">Accuracy</span>
                            <span id="summary-accuracy" class="font-bold text-cyan-400 text-lg">0%</span>
                        </div>
                    </div>
                </div>

                <div class="flex flex-col sm:flex-row justify-center gap-3">
                    <button onclick="startGame()" class="px-6 py-3.5 rounded-2xl bg-gradient-to-r from-purple-600 to-amber-500 hover:from-purple-500 hover:to-amber-400 text-white font-display font-bold shadow-neon-purple transition">
                        Play Again
                    </button>
                    <button onclick="switchTab('bank')" class="px-6 py-3.5 rounded-2xl bg-slate-800 hover:bg-slate-700 text-slate-200 font-semibold transition">
                        Edit Question Bank
                    </button>
                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="border-t border-purple-500/15 py-5 text-center text-xs text-slate-500">
        <p>Krillion Question Maker &bull; All questions saved locally in your browser.</p>
    </footer>

    <script>
        // ==================== STATE & CONSTANTS ====================
        const STORAGE_KEY = 'krillion_questions_v1';
        const LETTERS = ['A', 'B', 'C', 'D'];
        const QUESTION_TIME_LIMIT = 30;

        // Pre-populated sample questions so Play Mode works immediately
        const DEFAULT_QUESTIONS = [
            {
                id: 'sample-1',
                question: 'Which planet in our solar system rotates on its side at nearly a 98-degree angle?',
                options: ['Mars', 'Uranus', 'Neptune', 'Venus'],
                correctIndex: 1,
                value: 1000,
                hint: 'It is an ice giant famous for its pale cyan color.'
            },
            {
                id: 'sample-2',
                question: 'In computing, what does the acronym "HTTP" stand for?',
                options: [
                    'HyperText Transfer Protocol',
                    'High-Tech Transmission Process',
                    'Hyperlink Terminal Transfer Path',
                    'Host Transfer Text Protocol'
                ],
                correctIndex: 0,
                value: 5000,
                hint: 'It is the foundation of data communication on the World Wide Web.'
            },
            {
                id: 'sample-3',
                question: 'What is the only mammal capable of true sustained flight?',
                options: ['Flying Squirrel', 'Sugar Glider', 'Bat', 'Colugo'],
                correctIndex: 2,
                value: 25000,
                hint: 'Other "flying" mammals only glide; this one flaps its wings.'
            }
        ];

        let questions = [];
        let soundEnabled = true;
        let synth = null;

        // Play mode state
        let gameDeck = [];
        let currentQIndex = 0;
        let score = 0;
        let correctCount = 0;
        let timerInterval = null;
        let timeRemaining = QUESTION_TIME_LIMIT;
        let isAnswered = false;
        let lifelines = { fiftyFifty: true, hint: true, skip: true };

        // ==================== INITIALIZATION ====================
        window.addEventListener('DOMContentLoaded', () => {
            loadQuestions();
            updateBankUI();
            switchTab('creator');
            bindCreatorPreviewListeners();
            lucide.createIcons();
        });

        // ==================== LOCAL STORAGE ====================
        function loadQuestions() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (raw) {
                    const parsed = JSON.parse(raw);
                    if (Array.isArray(parsed)) {
                        questions = parsed;
                        return;
                    }
                }
            } catch (e) {
                console.error('Failed to load questions from localStorage:', e);
            }
            questions = [...DEFAULT_QUESTIONS];
            saveQuestionsToStorage();
        }

        function saveQuestionsToStorage() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(questions));
                updateBankBadge();
            } catch (e) {
                showToast('Could not save to localStorage.', 'error');
            }
        }

        function updateBankBadge() {
            const badge = document.getElementById('bank-count-badge');
            const previewCount = document.getElementById('play-total-preview');
            if (badge) badge.textContent = questions.length;
            if (previewCount) previewCount.textContent = questions.length;
        }

        // ==================== SOUND EFFECTS (Tone.js) ====================
        function initSound() {
            if (!synth && typeof Tone !== 'undefined') {
                synth = new Tone.PolySynth(Tone.Synth).toDestination();
                synth.volume.value = -8;
            }
        }

        function toggleSound() {
            soundEnabled = !soundEnabled;
            const icon = document.getElementById('sound-icon');
            icon.setAttribute('data-lucide', soundEnabled ? 'volume-2' : 'volume-x');
            lucide.createIcons();
            showToast(soundEnabled ? 'Sound effects enabled' : 'Sound effects muted', 'info');
        }

        function playTone(type) {
            if (!soundEnabled) return;
            try {
                initSound();
                if (Tone.context.state !== 'running') {
                    Tone.context.resume();
                }
                const now = Tone.now();
                if (type === 'correct') {
                    synth.triggerAttackRelease('C5', '8n', now);
                    synth.triggerAttackRelease('E5', '8n', now + 0.1);
                    synth.triggerAttackRelease('G5', '4n', now + 0.2);
                } else if (type === 'wrong') {
                    synth.triggerAttackRelease('E3', '8n', now);
                    synth.triggerAttackRelease('C3', '4n', now + 0.15);
                } else if (type === 'lifeline') {
                    synth.triggerAttackRelease('A4', '16n', now);
                    synth.triggerAttackRelease('E5', '8n', now + 0.08);
                } else if (type === 'click') {
                    synth.triggerAttackRelease('G4', '32n', now);
                }
            } catch (e) {
                // Gracefully ignore audio context errors
            }
        }

        // ==================== TOAST & CONFIRM MODAL ====================
        function showToast(message, type = 'success') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            const colors = {
                success: 'bg-emerald-950/90 border-emerald-500/50 text-emerald-200',
                error: 'bg-red-950/90 border-red-500/50 text-red-200',
                info: 'bg-purple-950/90 border-purple-500/50 text-purple-200'
            };
            toast.className = `pointer-events-auto p-3.5 rounded-2xl border backdrop-blur-md shadow-xl text-sm font-medium flex items-center gap-2.5 animate-fade-in ${colors[type] || colors.info}`;
            toast.textContent = message;
            container.appendChild(toast);
            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transition = 'opacity 0.3s ease';
                setTimeout(() => toast.remove(), 300);
            }, 3000);
        }

        function showConfirm(title, message, onConfirm) {
            const modal = document.getElementById('confirm-modal');
            document.getElementById('confirm-title').textContent = title;
            document.getElementById('confirm-message').textContent = message;
            modal.classList.remove('hidden');
            modal.classList.add('flex');

            const okBtn = document.getElementById('confirm-ok-btn');
            const cancelBtn = document.getElementById('confirm-cancel-btn');

            const close = () => {
                modal.classList.add('hidden');
                modal.classList.remove('flex');
                okBtn.onclick = null;
                cancelBtn.onclick = null;
            };

            okBtn.onclick = () => { close(); onConfirm(); };
            cancelBtn.onclick = close;
        }

        // ==================== NAVIGATION TABS ====================
        function switchTab(tabName) {
            clearInterval(timerInterval);
            document.querySelectorAll('.view-section').forEach(el => el.classList.add('hidden'));
            document.getElementById(`view-${tabName}`).classList.remove('hidden');

            document.querySelectorAll('.tab-btn').forEach(btn => {
                btn.className = 'tab-btn flex items-center gap-2 px-4 py-2 rounded-xl text-sm font-semibold text-slate-400 hover:text-white transition-all';
            });
            const activeBtn = document.getElementById(`tab-${tabName}`);
            activeBtn.className = 'tab-btn flex items-center gap-2 px-4 py-2 rounded-xl text-sm font-semibold bg-gradient-to-r from-purple-600/80 to-fuchsia-600/80 text-white shadow-neon-purple transition-all';

            if (tabName === 'bank') updateBankUI();
            if (tabName === 'play') resetPlayScreen();
            lucide.createIcons();
        }

        // ==================== CREATOR LOGIC ====================
        function bindCreatorPreviewListeners() {
            document.getElementById('q-text').addEventListener('input', updatePreview);
            document.getElementById('q-hint').addEventListener('input', updatePreview);
            document.getElementById('q-value-custom').addEventListener('input', updatePreview);
            document.querySelectorAll('input[name="correct-answer"]').forEach(r => r.addEventListener('change', updatePreview));
            updatePreview();
        }

        function syncCustomValue(presetVal) {
            const customInput = document.getElementById('q-value-custom');
            if (presetVal !== 'custom') {
                customInput.value = presetVal;
            } else {
                customInput.focus();
            }
            updatePreview();
        }

        function updatePreview() {
            const qText = document.getElementById('q-text').value.trim();
            const qVal = parseInt(document.getElementById('q-value-custom').value, 10) || 1000;
            const hint = document.getElementById('q-hint').value.trim();
            const correctIdx = parseInt(document.querySelector('input[name="correct-answer"]:checked').value, 10);

            document.getElementById('preview-question').textContent = qText || 'Your question prompt will appear here on the Krillion stage...';
            document.getElementById('preview-value').textContent = `${qVal.toLocaleString()} K`;

            for (let i = 0; i < 4; i++) {
                const val = document.getElementById(`opt-${i}`).value.trim() || `Option ${LETTERS[i]}`;
                const el = document.getElementById(`prev-opt-${i}`);
                el.innerHTML = `<span class="font-display font-bold ${i === correctIdx ? 'text-emerald-400' : 'text-amber-400'}">${LETTERS[i]}:</span><span class="text-slate-200 truncate flex-1">${escapeHTML(val)}</span>${i === correctIdx ? '<span class="text-[10px] uppercase font-bold text-emerald-400 bg-emerald-500/15 px-2 py-0.5 rounded-full">Correct</span>' : ''}`;
                el.className = `flex items-center gap-3 p-3 rounded-xl border text-sm transition ${i === correctIdx ? 'bg-emerald-950/30 border-emerald-500/50' : 'bg-krillion-cardLight border-purple-500/25'}`;
            }

            const hintBox = document.getElementById('preview-hint-box');
            if (hint) {
                hintBox.classList.remove('hidden');
                document.getElementById('preview-hint-text').textContent = hint;
            } else {
                hintBox.classList.add('hidden');
            }
        }

        function handleSaveQuestion(e) {
            e.preventDefault();
            const editId = document.getElementById('edit-id').value;
            const questionText = document.getElementById('q-text').value.trim();
            const options = [
                document.getElementById('opt-0').value.trim(),
                document.getElementById('opt-1').value.trim(),
                document.getElementById('opt-2').value.trim(),
                document.getElementById('opt-3').value.trim()
            ];
            const correctIndex = parseInt(document.querySelector('input[name="correct-answer"]:checked').value, 10);
            const value = Math.max(1, parseInt(document.getElementById('q-value-custom').value, 10) || 1000);
            const hint = document.getElementById('q-hint').value.trim();

            if (!questionText || options.some(o => !o)) {
                showToast('Please fill in the question and all 4 options.', 'error');
                return;
            }

            const newEntry = {
                id: editId || 'q-' + Date.now() + '-' + Math.random().toString(36).substring(2, 6),
                question: questionText,
                options,
                correctIndex,
                value,
                hint
            };

            if (editId) {
                const idx = questions.findIndex(q => q.id === editId);
                if (idx !== -1) questions[idx] = newEntry;
                showToast('Question updated in your bank!', 'success');
            } else {
                questions.push(newEntry);
                showToast('Question saved to your Krillion bank!', 'success');
            }

            saveQuestionsToStorage();
            playTone('click');
            resetForm();
            updateBankUI();
        }

        function resetForm() {
            document.getElementById('question-form').reset();
            document.getElementById('edit-id').value = '';
            document.getElementById('q-value-preset').value = '1000';
            document.getElementById('q-value-custom').value = '1000';
            document.getElementById('form-heading').textContent = 'Create New Question';
            document.getElementById('save-btn-text').textContent = 'Save to Question Bank';
            document.getElementById('cancel-edit-btn').classList.add('hidden');
            updatePreview();
        }

        // ==================== QUESTION BANK LOGIC ====================
        function updateBankUI() {
            updateBankBadge();
            const list = document.getElementById('bank-list');
            const empty = document.getElementById('bank-empty');
            list.innerHTML = '';

            if (questions.length === 0) {
                empty.classList.remove('hidden');
                return;
            }
            empty.classList.add('hidden');

            questions.forEach((q, idx) => {
                const card = document.createElement('div');
                card.className = 'bg-krillion-card border border-purple-500/25 hover:border-purple-400/50 rounded-2xl p-5 transition flex flex-col gap-4';
                card.innerHTML = `
                    <div class="flex flex-col sm:flex-row sm:items-start justify-between gap-3">
                        <div class="flex items-start gap-3">
                            <span class="w-8 h-8 rounded-xl bg-purple-600/25 border border-purple-500/30 text-purple-200 font-display font-bold text-sm flex items-center justify-center shrink-0">
                                ${idx + 1}
                            </span>
                            <div>
                                <div class="flex flex-wrap items-center gap-2 mb-1.5">
                                    <span class="px-2.5 py-0.5 rounded-full text-xs font-display font-bold bg-amber-500/15 border border-amber-500/30 text-amber-300">
                                        ${q.value.toLocaleString()} K
                                    </span>
                                    ${q.hint ? '<span class="px-2.5 py-0.5 rounded-full text-xs font-medium bg-cyan-500/15 border border-cyan-500/30 text-cyan-300">Has Hint</span>' : ''}
                                </div>
                                <h3 class="font-display font-bold text-lg text-white leading-snug">${escapeHTML(q.question)}</h3>
                            </div>
                        </div>

                        <!-- Actions -->
                        <div class="flex items-center gap-1.5 self-end sm:self-start shrink-0">
                            <button onclick="moveQuestion(${idx}, -1)" ${idx === 0 ? 'disabled' : ''} class="p-2 rounded-lg bg-krillion-bg hover:bg-purple-600/30 text-slate-300 disabled:opacity-30 transition" title="Move Up">
                                <i data-lucide="arrow-up" class="w-4 h-4"></i>
                            </button>
                            <button onclick="moveQuestion(${idx}, 1)" ${idx === questions.length - 1 ? 'disabled' : ''} class="p-2 rounded-lg bg-krillion-bg hover:bg-purple-600/30 text-slate-300 disabled:opacity-30 transition" title="Move Down">
                                <i data-lucide="arrow-down" class="w-4 h-4"></i>
                            </button>
                            <button onclick="editQuestion('${q.id}')" class="p-2 rounded-lg bg-krillion-bg hover:bg-amber-500/20 text-amber-300 transition" title="Edit">
                                <i data-lucide="pencil" class="w-4 h-4"></i>
                            </button>
                            <button onclick="deleteQuestion('${q.id}')" class="p-2 rounded-lg bg-krillion-bg hover:bg-red-500/20 text-red-400 transition" title="Delete">
                                <i data-lucide="trash-2" class="w-4 h-4"></i>
                            </button>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-2">
                        ${q.options.map((opt, oIdx) => `
                            <div class="px-3 py-2 rounded-xl text-xs border flex items-center gap-2 ${oIdx === q.correctIndex ? 'bg-emerald-950/35 border-emerald-500/40 text-emerald-200 font-semibold' : 'bg-krillion-bg border-purple-500/15 text-slate-400'}">
                                <span class="font-display font-bold ${oIdx === q.correctIndex ? 'text-emerald-400' : 'text-purple-400'}">${LETTERS[oIdx]}</span>
                                <span class="truncate">${escapeHTML(opt)}</span>
                            </div>
                        `).join('')}
                    </div>
                `;
                list.appendChild(card);
            });
            lucide.createIcons();
        }

        function moveQuestion(index, direction) {
            const newIndex = index + direction;
            if (newIndex < 0 || newIndex >= questions.length) return;
            const temp = questions[index];
            questions[index] = questions[newIndex];
            questions[newIndex] = temp;
            saveQuestionsToStorage();
            updateBankUI();
        }

        function editQuestion(id) {
            const q = questions.find(item => item.id === id);
            if (!q) return;
            switchTab('creator');
            document.getElementById('edit-id').value = q.id;
            document.getElementById('q-text').value = q.question;
            document.getElementById('q-value-custom').value = q.value;
            const preset = document.getElementById('q-value-preset');
            const matchingOption = Array.from(preset.options).some(o => o.value === String(q.value));
            preset.value = matchingOption ? String(q.value) : 'custom';

            q.options.forEach((opt, i) => {
                document.getElementById(`opt-${i}`).value = opt;
            });
            const radio = document.querySelector(`input[name="correct-answer"][value="${q.correctIndex}"]`);
            if (radio) radio.checked = true;
            document.getElementById('q-hint').value = q.hint || '';

            document.getElementById('form-heading').textContent = 'Edit Question';
            document.getElementById('save-btn-text').textContent = 'Update Question';
            document.getElementById('cancel-edit-btn').classList.remove('hidden');
            updatePreview();
        }

        function deleteQuestion(id) {
            showConfirm('Delete Question', 'Are you sure you want to remove this question from your bank?', () => {
                questions = questions.filter(q => q.id !== id);
                saveQuestionsToStorage();
                updateBankUI();
                showToast('Question deleted.', 'info');
            });
        }

        // ==================== IMPORT / EXPORT JSON ====================
        function exportQuestionsJSON() {
            if (questions.length === 0) {
                showToast('Nothing to export — your bank is empty.', 'error');
                return;
            }
            const blob = new Blob([JSON.stringify(questions, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `krillion-questions-${new Date().toISOString().slice(0, 10)}.json`;
            a.click();
            URL.revokeObjectURL(url);
            showToast(`Exported ${questions.length} questions as JSON!`, 'success');
        }

        function importQuestionsJSON(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (e) => {
                try {
                    const imported = JSON.parse(e.target.result);
                    if (!Array.isArray(imported)) throw new Error('Invalid JSON structure');
                    const valid = imported.filter(q => q && q.question && Array.isArray(q.options) && q.options.length === 4 && typeof q.correctIndex === 'number');
                    if (valid.length === 0) throw new Error('No valid questions found in file');

                    valid.forEach(q => {
                        if (!q.id) q.id = 'q-' + Date.now() + '-' + Math.random().toString(36).substring(2, 6);
                        if (!q.value) q.value = 1000;
                    });
                    questions = [...questions, ...valid];
                    saveQuestionsToStorage();
                    updateBankUI();
                    showToast(`Imported ${valid.length} questions successfully!`, 'success');
                } catch (err) {
                    showToast('Invalid JSON file format.', 'error');
                }
                event.target.value = '';
            };
            reader.readAsText(file);
        }

        // ==================== PLAY MODE LOGIC ====================
        function resetPlayScreen() {
            document.getElementById('play-start-screen').classList.remove('hidden');
            document.getElementById('play-stage').classList.add('hidden');
            document.getElementById('play-summary').classList.add('hidden');
            updateBankBadge();
        }

        function startGame() {
            if (questions.length === 0) {
                showToast('Add at least one question before playing!', 'error');
                switchTab('creator');
                return;
            }
            gameDeck = [...questions];
            currentQIndex = 0;
            score = 0;
            correctCount = 0;
            lifelines = { fiftyFifty: true, hint: true, skip: true };

            document.getElementById('play-start-screen').classList.add('hidden');
            document.getElementById('play-summary').classList.add('hidden');
            document.getElementById('play-stage').classList.remove('hidden');

            document.getElementById('ll-5050').disabled = false;
            document.getElementById('ll-hint').disabled = false;
            document.getElementById('ll-skip').disabled = false;

            loadQuestion();
        }

        function loadQuestion() {
            clearInterval(timerInterval);
            isAnswered = false;
            const q = gameDeck[currentQIndex];

            document.getElementById('hud-progress').textContent = `${currentQIndex + 1} / ${gameDeck.length}`;
            document.getElementById('hud-score').textContent = `${score.toLocaleString()} K`;
            document.getElementById('stage-value-badge').textContent = `For ${q.value.toLocaleString()} Krillion Points`;
            document.getElementById('stage-question').textContent = q.question;

            document.getElementById('stage-hint-banner').classList.add('hidden');
            document.getElementById('stage-feedback').classList.add('hidden');
            document.getElementById('stage-card').className = 'bg-krillion-card border-2 border-purple-500/40 rounded-3xl p-6 sm:p-10 text-center shadow-neon-purple relative overflow-hidden';

            // Hide Hint lifeline if no hint exists for current question
            const hintBtn = document.getElementById('ll-hint');
            hintBtn.disabled = !lifelines.hint || !q.hint;

            const optsContainer = document.getElementById('stage-options');
            optsContainer.innerHTML = '';
            q.options.forEach((opt, i) => {
                const btn = document.createElement('button');
                btn.id = `stage-opt-${i}`;
                btn.className = 'option-btn w-full text-left p-4 sm:p-5 rounded-2xl bg-krillion-card border-2 border-purple-500/35 text-white font-semibold flex items-center gap-3.5';
                btn.innerHTML = `
                    <span class="w-9 h-9 rounded-xl bg-purple-600/30 text-amber-300 font-display font-bold flex items-center justify-center shrink-0 border border-purple-400/30">${LETTERS[i]}</span>
                    <span class="text-sm sm:text-base leading-snug">${escapeHTML(opt)}</span>
                `;
                btn.onclick = () => selectAnswer(i);
                optsContainer.appendChild(btn);
            });

            startTimer();
            lucide.createIcons();
        }

        function startTimer() {
            timeRemaining = QUESTION_TIME_LIMIT;
            const timerEl = document.getElementById('hud-timer');
            const bar = document.getElementById('timer-bar');
            timerEl.textContent = timeRemaining;
            timerEl.className = 'font-display font-extrabold text-2xl sm:text-3xl text-cyan-300';
            bar.style.width = '100%';

            timerInterval = setInterval(() => {
                timeRemaining--;
                timerEl.textContent = Math.max(0, timeRemaining);
                bar.style.width = `${(timeRemaining / QUESTION_TIME_LIMIT) * 100}%`;

                if (timeRemaining <= 10) {
                    timerEl.className = 'font-display font-extrabold text-2xl sm:text-3xl text-red-400 animate-pulse';
                }

                if (timeRemaining <= 0) {
                    clearInterval(timerInterval);
                    handleTimeout();
                }
            }, 1000);
        }

        function selectAnswer(selectedIndex) {
            if (isAnswered) return;
            isAnswered = true;
            clearInterval(timerInterval);

            const q = gameDeck[currentQIndex];
            const isCorrect = selectedIndex === q.correctIndex;
            const stageCard = document.getElementById('stage-card');

            // Disable all buttons and reveal correct
            for (let i = 0; i < 4; i++) {
                const btn = document.getElementById(`stage-opt-${i}`);
                btn.disabled = true;
                if (i === q.correctIndex) {
                    btn.className = 'w-full text-left p-4 sm:p-5 rounded-2xl bg-emerald-950/60 border-2 border-emerald-400 text-emerald-100 font-semibold flex items-center gap-3.5 shadow-neon-green';
                } else if (i === selectedIndex && !isCorrect) {
                    btn.className = 'w-full text-left p-4 sm:p-5 rounded-2xl bg-red-950/60 border-2 border-red-400 text-red-100 font-semibold flex items-center gap-3.5 shadow-neon-red';
                } else {
                    btn.classList.add('opacity-40');
                }
            }

            if (isCorrect) {
                score += q.value;
                correctCount++;
                document.getElementById('hud-score').textContent = `${score.toLocaleString()} K`;
                stageCard.classList.add('animate-correct', 'border-emerald-400');
                playTone('correct');
                showFeedback(true, `Correct! +${q.value.toLocaleString()} K`, 'Great job locking in the right answer.');
            } else {
                stageCard.classList.add('animate-wrong', 'border-red-400');
                playTone('wrong');
                showFeedback(false, 'Not quite!', `The correct answer was ${LETTERS[q.correctIndex]}: ${q.options[q.correctIndex]}`);
            }
        }

        function handleTimeout() {
            if (isAnswered) return;
            isAnswered = true;
            const q = gameDeck[currentQIndex];
            for (let i = 0; i < 4; i++) {
                const btn = document.getElementById(`stage-opt-${i}`);
                btn.disabled = true;
                if (i === q.correctIndex) {
                    btn.className = 'w-full text-left p-4 sm:p-5 rounded-2xl bg-emerald-950/60 border-2 border-emerald-400 text-emerald-100 font-semibold flex items-center gap-3.5';
                } else {
                    btn.classList.add('opacity-40');
                }
            }
            playTone('wrong');
            showFeedback(false, 'Time is up!', `Correct answer: ${LETTERS[q.correctIndex]}: ${q.options[q.correctIndex]}`);
        }

        function showFeedback(isSuccess, title, subtitle) {
            const box = document.getElementById('stage-feedback');
            const icon = document.getElementById('feedback-icon');
            box.classList.remove('hidden');
            if (isSuccess) {
                box.className = 'flex flex-col sm:flex-row items-center justify-between gap-4 p-4 rounded-2xl border bg-emerald-950/50 border-emerald-500/50 text-emerald-100 animate-fade-in';
                icon.className = 'w-10 h-10 rounded-xl bg-emerald-500/20 text-emerald-300 flex items-center justify-center font-bold text-xl';
                icon.textContent = '✓';
            } else {
                box.className = 'flex flex-col sm:flex-row items-center justify-between gap-4 p-4 rounded-2xl border bg-red-950/50 border-red-500/50 text-red-100 animate-fade-in';
                icon.className = 'w-10 h-10 rounded-xl bg-red-500/20 text-red-300 flex items-center justify-center font-bold text-xl';
                icon.textContent = '✕';
            }
            document.getElementById('feedback-title').textContent = title;
            document.getElementById('feedback-sub').textContent = subtitle;

            const nextBtn = document.getElementById('next-q-btn');
            nextBtn.querySelector('span').textContent = currentQIndex + 1 < gameDeck.length ? 'Next Question' : 'See Final Results';
        }

        function nextQuestion() {
            currentQIndex++;
            if (currentQIndex < gameDeck.length) {
                loadQuestion();
            } else {
                showSummary();
            }
        }

        function showSummary() {
            clearInterval(timerInterval);
            document.getElementById('play-stage').classList.add('hidden');
            document.getElementById('play-summary').classList.remove('hidden');

            const accuracy = gameDeck.length > 0 ? Math.round((correctCount / gameDeck.length) * 100) : 0;
            document.getElementById('summary-score').textContent = `${score.toLocaleString()} K`;
            document.getElementById('summary-correct').textContent = `${correctCount} / ${gameDeck.length}`;
            document.getElementById('summary-accuracy').textContent = `${accuracy}%`;
            playTone('correct');
        }

        // ==================== LIFELINES ====================
        function useLifeline5050() {
            if (!lifelines.fiftyFifty || isAnswered) return;
            lifelines.fiftyFifty = false;
            document.getElementById('ll-5050').disabled = true;
            playTone('lifeline');

            const q = gameDeck[currentQIndex];
            const wrongIndices = [0, 1, 2, 3].filter(i => i !== q.correctIndex);
            // Shuffle wrong indices and hide 2
            wrongIndices.sort(() => Math.random() - 0.5);
            wrongIndices.slice(0, 2).forEach(i => {
                const btn = document.getElementById(`stage-opt-${i}`);
                btn.disabled = true;
                btn.classList.add('opacity-20', 'line-through');
            });
            showToast('50:50 used — 2 wrong options removed!', 'info');
        }

        function useLifelineHint() {
            const q = gameDeck[currentQIndex];
            if (!lifelines.hint || !q.hint || isAnswered) return;
            lifelines.hint = false;
            document.getElementById('ll-hint').disabled = true;
            playTone('lifeline');

            document.getElementById('stage-hint-text').textContent = q.hint;
            document.getElementById('stage-hint-banner').classList.remove('hidden');
        }

        function useLifelineSkip() {
            if (!lifelines.skip || isAnswered) return;
            lifelines.skip = false;
            document.getElementById('ll-skip').disabled = true;
            playTone('lifeline');
            showToast('Question skipped!', 'info');
            nextQuestion();
        }

        // ==================== UTILS ====================
        function escapeHTML(str) {
            return String(str).replace(/[&<>"']/g, s => ({
                '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
            }[s]));
        }
    </script>
</body>
</html>
