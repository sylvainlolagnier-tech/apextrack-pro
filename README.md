<!DOCTYPE html>
<html lang="fr" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="ApexTrack Pro">
    <meta name="theme-color" content="#090a0d">
    <title>ApexTrack Pro — GPS Routier, Télémétrie Piste & Paddock</title>

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        asphalt: '#090a0d',
                        carbon: {
                            950: '#0c0e13',
                            900: '#12151d',
                            850: '#181c27',
                            800: '#1f2433',
                            700: '#2b3246'
                        },
                        apex: {
                            red: '#ff2e3b',
                            orange: '#ff7a00',
                            cyan: '#00e5ff',
                            green: '#00e676',
                            gold: '#ffc400'
                        }
                    },
                    fontFamily: {
                        sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
                        mono: ['JetBrains Mono', 'ui-monospace', 'SFMono-Regular', 'monospace']
                    }
                }
            }
        };
    </script>

    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=JetBrains+Mono:wght@500;700;800&display=swap" rel="stylesheet">

    <!-- Leaflet CSS & JS (Cartographie Google Maps / Satellite / Plan / Nuit) -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" crossorigin="" />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" crossorigin=""></script>

    <style>
        :root {
            --safe-top: env(safe-area-inset-top, 0px);
            --safe-bottom: env(safe-area-inset-bottom, 0px);
            --safe-left: env(safe-area-inset-left, 0px);
            --safe-right: env(safe-area-inset-right, 0px);
        }

        html, body {
            background-color: #090a0d;
            color: #f4f4f6;
            font-family: 'Inter', system-ui, -apple-system, sans-serif;
            overflow-x: hidden;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            padding-top: var(--safe-top);
            padding-bottom: calc(5.2rem + var(--safe-bottom));
        }

        .font-mono-tabular {
            font-family: 'JetBrains Mono', monospace;
            font-variant-numeric: tabular-nums;
        }

        /* Cadre de simulation iPhone 16 Pro sur grand écran */
        body.iphone16-frame-active {
            max-width: 430px;
            margin: 14px auto;
            border: 3px solid #27272a;
            border-radius: 48px;
            box-shadow: 0 25px 80px rgba(0, 0, 0, 0.85), 0 0 0 1px rgba(255, 255, 255, 0.08);
            min-height: calc(100vh - 28px);
            position: relative;
            overflow-x: hidden;
        }

        body.iphone16-frame-active::before {
            content: '';
            display: block;
            width: 122px;
            height: 30px;
            background: #000000;
            border-radius: 999px;
            margin: 8px auto 4px auto;
            border: 1px solid #1f1f23;
        }

        /* Cartes Leaflet */
        .leaflet-container {
            background: #0c0e13 !important;
            font-family: 'Inter', sans-serif !important;
        }

        .leaflet-control-attribution {
            background: rgba(9, 10, 13, 0.72) !important;
            color: #9ca3af !important;
            font-size: 9px !important;
            border-top-left-radius: 8px;
        }

        .leaflet-control-attribution a {
            color: #38bdf8 !important;
        }

        /* Scrollbars discrètes */
        ::-webkit-scrollbar {
            width: 5px;
            height: 5px;
        }
        ::-webkit-scrollbar-track {
            background: #0c0e13;
        }
        ::-webkit-scrollbar-thumb {
            background: #2b3246;
            border-radius: 999px;
        }

        /* Animations subtiles */
        @keyframes pulseSlow {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.45; }
        }
        .animate-pulse-slow {
            animation: pulseSlow 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
        }
    </style>
</head>
<body class="bg-asphalt text-zinc-100 min-h-screen selection:bg-apex-red selection:text-white">

    <!-- ===================================================================== -->
    <!-- 1. MODALE OBLIGATOIRE DE SÉCURITÉ ROUTIÈRE & CHARTE D'UTILISATION     -->
    <!-- ===================================================================== -->
    <div id="safety-gate-modal" class="fixed inset-0 z-[100] bg-black/95 backdrop-blur-xl flex items-center justify-center p-4 overflow-y-auto">
        <div class="w-full max-w-lg bg-carbon-900 border border-zinc-800 rounded-3xl p-5 sm:p-7 shadow-2xl space-y-5 my-auto">
            <div class="flex items-center gap-3.5">
                <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-apex-red to-apex-orange flex items-center justify-center text-white text-2xl font-black shadow-lg shadow-red-600/30 shrink-0">
                    ⚠️
                </div>
                <div>
                    <div class="text-[11px] font-extrabold uppercase tracking-widest text-apex-orange">Avertissement Sécurité Routière</div>
                    <h1 class="text-xl sm:text-2xl font-black tracking-tight text-white">La route n'est pas un circuit</h1>
                </div>
            </div>

            <div class="bg-carbon-950/90 border border-red-500/25 rounded-2xl p-4 space-y-2.5 text-xs sm:text-sm text-zinc-300 leading-relaxed">
                <p class="font-semibold text-white">
                    ApexTrack Pro est un outil d'aide à la navigation routière, de télémétrie sur circuit fermé et d'analyse de pilotage.
                </p>
                <ul class="space-y-1.5 text-zinc-300">
                    <li class="flex items-start gap-2">
                        <span class="text-apex-red font-bold mt-0.5">•</span>
                        <span><strong>Respect strict du Code de la route :</strong> sur route ouverte, respectez en toutes circonstances les limitations de vitesse, la signalisation et les autres usagers.</span>
                    </li>
                    <li class="flex items-start gap-2">
                        <span class="text-apex-red font-bold mt-0.5">•</span>
                        <span><strong>Usage chronométré réservé :</strong> les fonctions de chronométrage de performance et d'attaque ne doivent être utilisées que sur <strong>circuit homologué</strong> ou <strong>route fermée</strong> encadrée.</span>
                    </li>
                    <li class="flex items-start gap-2">
                        <span class="text-apex-red font-bold mt-0.5">•</span>
                        <span><strong>Sécurité & Vie privée :</strong> aucune vidéo filmée en roulant n'est autorisée, et vos trajets privés ne sont jamais divulgués publiquement.</span>
                    </li>
                </ul>
            </div>

            <!-- Case d'acceptation cliquable sur toute la surface -->
            <label for="safety-agree-checkbox" id="safety-agree-label" class="flex items-start gap-3 p-3.5 rounded-2xl bg-carbon-850 border border-zinc-700/80 hover:border-apex-cyan/60 transition cursor-pointer select-none">
                <input id="safety-agree-checkbox" type="checkbox" class="mt-0.5 w-5 h-5 rounded accent-emerald-500 cursor-pointer shrink-0">
                <span class="text-xs sm:text-sm text-zinc-200 font-medium leading-snug">
                    Je m'engage à respecter le Code de la route sur voie ouverte, à réserver le chronométrage aux circuits ou routes fermées, et j'accepte les
                    <button type="button" onclick="event.preventDefault(); event.stopPropagation(); openLegalModal();" class="text-cyan-400 underline font-semibold hover:text-cyan-300">CGU & Politique de confidentialité</button>.
                </span>
            </label>

            <div class="flex flex-col sm:flex-row gap-2.5 pt-1">
                <button id="enter-app-btn" type="button" disabled onclick="enterApexTrackApp()" class="flex-1 py-3.5 px-5 rounded-2xl bg-zinc-800 text-zinc-500 font-extrabold text-sm tracking-wide transition cursor-not-allowed">
                    Entrer dans ApexTrack Pro
                </button>
                <button type="button" onclick="resetAllDataCleanly()" title="Réinitialiser les données locales si besoin" class="py-3 px-4 rounded-2xl bg-carbon-850 hover:bg-carbon-800 border border-zinc-800 text-[11px] text-zinc-400 hover:text-zinc-200 font-semibold transition">
                    Reset cache
                </button>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- 2. MODALE DE CONNEXION / INSCRIPTION PAR EMAIL & DÉMO 1 CLIC          -->
    <!-- ===================================================================== -->
    <div id="auth-modal" class="hidden fixed inset-0 z-[90] bg-black/90 backdrop-blur-xl flex items-center justify-center p-4 overflow-y-auto">
        <div class="w-full max-w-md bg-carbon-900 border border-zinc-800 rounded-3xl p-6 shadow-2xl space-y-5 my-auto">
            <div class="flex items-center justify-between">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-2xl bg-gradient-to-br from-apex-red to-apex-orange flex items-center justify-center font-black text-white text-lg">
                        AT
                    </div>
                    <div>
                        <h2 class="text-lg font-black text-white">Espace Pilote ApexTrack</h2>
                        <p class="text-xs text-zinc-400">Profil personnel, garage privé & amis</p>
                    </div>
                </div>
                <span class="px-2.5 py-1 rounded-full bg-cyan-500/10 border border-cyan-500/30 text-cyan-300 text-[10px] font-bold">BÊTA v2.5</span>
            </div>

            <!-- Onglets Connexion / Inscription -->
            <div class="grid grid-cols-2 gap-1.5 p-1 bg-carbon-950 rounded-2xl border border-zinc-800">
                <button type="button" id="auth-tab-login" onclick="switchAuthTab('login')" class="py-2 rounded-xl bg-carbon-800 text-white text-xs font-extrabold transition">Connexion</button>
                <button type="button" id="auth-tab-register" onclick="switchAuthTab('register')" class="py-2 rounded-xl text-zinc-400 hover:text-white text-xs font-bold transition">Créer un compte</button>
            </div>

            <!-- Formulaire Connexion -->
            <form id="login-form" onsubmit="handleEmailLogin(event)" class="space-y-3">
                <div>
                    <label class="block text-[11px] font-bold text-zinc-400 uppercase mb-1">Email du pilote</label>
                    <input id="login-email" type="email" required placeholder="pilote@apextrack.fr" class="w-full px-3.5 py-2.5 rounded-xl bg-carbon-950 border border-zinc-800 focus:border-apex-cyan outline-none text-sm text-white">
                </div>
                <div>
                    <label class="block text-[11px] font-bold text-zinc-400 uppercase mb-1">Mot de passe</label>
                    <input id="login-password" type="password" required placeholder="••••••••" class="w-full px-3.5 py-2.5 rounded-xl bg-carbon-950 border border-zinc-800 focus:border-apex-cyan outline-none text-sm text-white">
                </div>
                <button type="submit" class="w-full py-3 rounded-2xl bg-gradient-to-r from-apex-red to-apex-orange hover:opacity-95 text-white font-extrabold text-sm shadow-lg shadow-red-600/20 transition">
                    Se connecter
                </button>
            </form>

            <!-- Formulaire Inscription -->
            <form id="register-form" onsubmit="handleEmailRegister(event)" class="hidden space-y-3">
                <div>
                    <label class="block text-[11px] font-bold text-zinc-400 uppercase mb-1">Pseudo Pilote</label>
                    <input id="reg-pseudo" type="text" required placeholder="Ex: Alex_RS4" class="w-full px-3.5 py-2.5 rounded-xl bg-carbon-950 border border-zinc-800 focus:border-apex-cyan outline-none text-sm text-white">
                </div>
                <div>
                    <label class="block text-[11px] font-bold text-zinc-400 uppercase mb-1">Email</label>
                    <input id="reg-email" type="email" required placeholder="alex@exemple.fr" class="w-full px-3.5 py-2.5 rounded-xl bg-carbon-950 border border-zinc-800 focus:border-apex-cyan outline-none text-sm text-white">
                </div>
                <div>
                    <label class="block text-[11px] font-bold text-zinc-400 uppercase mb-1">Mot de passe</label>
                    <input id="reg-password" type="password" required minlength="4" placeholder="Minimum 4 caractères" class="w-full px-3.5 py-2.5 rounded-xl bg-carbon-950 border border-zinc-800 focus:border-apex-cyan outline-none text-sm text-white">
                </div>
                <button type="submit" class="w-full py-3 rounded-2xl bg-emerald-500 hover:bg-emerald-400 text-zinc-950 font-extrabold text-sm shadow-lg transition">
                    Créer mon profil & entrer
                </button>
            </form>

            <!-- Accès rapide démo -->
            <div class="pt-2 border-t border-zinc-800/80 space-y-2">
                <div class="text-[11px] text-center text-zinc-400 font-medium">Ou tester immédiatement sans créer de compte :</div>
                <button type="button" onclick="loginWithDemoAccount()" class="w-full py-2.5 px-4 rounded-2xl bg-carbon-850 hover:bg-carbon-800 border border-cyan-500/40 text-cyan-300 font-extrabold text-xs transition flex items-center justify-center gap-2">
                    <span>⚡</span> Connexion Démo 1 Clic (Profil + Garage + Amis prêts)
                </button>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- 3. BARRE SUPÉRIEURE & BANNIÈRE SÉCURITÉ ROUTIÈRE                      -->
    <!-- ===================================================================== -->
    <header class="sticky top-0 z-40 bg-asphalt/90 backdrop-blur-xl border-b border-zinc-800/90">
        <!-- Bannière rappel sécurité (masquable au clic sur "J'ai compris") -->
        <div id="safety-top-banner" class="bg-gradient-to-r from-red-950/90 via-amber-950/85 to-red-950/90 border-b border-red-500/30 px-3 py-1.5 flex items-center justify-between gap-2 text-[11px]">
            <div class="flex items-center gap-1.5 text-amber-200 font-medium truncate">
                <span>⚠️</span>
                <span class="truncate"><strong>Code de la route obligatoire :</strong> la route ouverte n'est pas un circuit.</span>
            </div>
            <button type="button" onclick="dismissSafetyBanner()" class="px-2.5 py-0.5 rounded-lg bg-amber-400 text-zinc-950 font-extrabold text-[10px] hover:bg-amber-300 transition shrink-0">
                J'ai compris
            </button>
        </div>

        <!-- Header principal -->
        <div class="max-w-6xl mx-auto px-3 sm:px-5 py-2.5 flex items-center justify-between gap-2">
            <div class="flex items-center gap-2.5 min-w-0">
                <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-apex-red to-apex-orange flex items-center justify-center font-black text-white text-sm shadow-md shadow-red-600/25 shrink-0">
                    AT
                </div>
                <div class="min-w-0">
                    <div class="flex items-center gap-1.5">
                        <span class="font-black text-sm sm:text-base tracking-tight text-white truncate">ApexTrack</span>
                        <span class="px-1.5 py-0.5 rounded bg-apex-red/20 border border-apex-red/40 text-apex-red text-[9px] font-extrabold">PRO</span>
                    </div>
                    <div id="header-active-car-label" class="text-[10px] text-zinc-400 truncate">Aucun véhicule sélectionné</div>
                </div>
            </div>

            <!-- Actions rapides en haut à droite -->
            <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
                <!-- Bouton discret pour réafficher la bannière sécurité si masquée -->
                <button id="reopen-safety-pill" type="button" onclick="showSafetyBanner()" title="Rappel sécurité routière" class="hidden px-2 py-1.5 rounded-xl bg-amber-500/15 border border-amber-500/30 text-amber-300 text-[10px] font-bold">
                    ⚠️
                </button>

                <!-- Mode Bêta iPhone 16 Pro -->
                <button type="button" onclick="openIphoneBetaModal()" class="px-2.5 py-1.5 rounded-xl bg-carbon-850 hover:bg-carbon-800 border border-zinc-700/80 text-zinc-200 text-[11px] font-bold flex items-center gap-1 transition">
                    <span>📱</span>
                    <span class="hidden sm:inline">Bêta 16 Pro</span>
                </button>

                <!-- Cloche Notifications (Amis uniquement) -->
                <button type="button" onclick="toggleNotificationsDrawer()" class="relative p-2 rounded-xl bg-carbon-850 hover:bg-carbon-800 border border-zinc-700/80 text-zinc-200 transition" title="Notifications amis">
                    <span class="text-sm">🔔</span>
                    <span id="notif-badge" class="hidden absolute -top-1 -right-1 min-w-[18px] h-[18px] px-1 rounded-full bg-apex-red text-white text-[10px] font-black flex items-center justify-center">0</span>
                </button>

                <!-- Avatar / Profil Pilote -->
                <button type="button" onclick="switchMainTab('profile')" class="flex items-center gap-2 pl-1.5 pr-2.5 py-1 rounded-xl bg-carbon-850 hover:bg-carbon-800 border border-zinc-700/80 transition">
                    <div id="header-avatar-slot" class="w-7 h-7 rounded-lg overflow-hidden bg-carbon-950 flex items-center justify-center shrink-0"></div>
                    <span id="header-user-pseudo" class="text-xs font-bold text-white max-w-[78px] truncate">Pilote</span>
                </button>
            </div>
        </div>
    </header>

    <!-- ===================================================================== -->
    <!-- 4. TIROIR DES NOTIFICATIONS CLIQUABLES (FILTRÉES AMIS UNIQUEMENT)     -->
    <!-- ===================================================================== -->
    <div id="notifications-drawer" class="hidden fixed inset-0 z-50 bg-black/70 backdrop-blur-sm flex justify-end">
        <div class="w-full max-w-md bg-carbon-900 border-l border-zinc-800 h-full flex flex-col shadow-2xl">
            <div class="p-4 border-b border-zinc-800 flex items-center justify-between">
                <div>
                    <h3 class="font-black text-base text-white flex items-center gap-2">
                        <span>🔔</span> Activité de vos Amis
                    </h3>
                    <p class="text-[11px] text-zinc-400">Filtré sur vos amis uniquement (aucun spam mondial)</p>
                </div>
                <button type="button" onclick="toggleNotificationsDrawer()" class="w-8 h-8 rounded-xl bg-carbon-800 text-zinc-300 hover:text-white font-bold">✕</button>
            </div>

            <!-- Réglages anti-spam notifications -->
            <div class="p-3 bg-carbon-950 border-b border-zinc-800/80 space-y-2 text-xs">
                <div class="flex items-center justify-between">
                    <span class="font-bold text-zinc-300">Filtres anti-spam (Amis uniquement)</span>
                    <button type="button" onclick="markAllNotificationsRead()" class="text-[11px] text-cyan-400 hover:underline font-semibold">Tout marquer lu</button>
                </div>
                <div class="grid grid-cols-2 gap-1.5 text-[11px]">
                    <label class="flex items-center gap-1.5 bg-carbon-900 px-2.5 py-1.5 rounded-lg border border-zinc-800 cursor-pointer">
                        <input id="notif-pref-records" type="checkbox" checked onchange="saveNotifPrefs()" class="accent-cyan-400">
                        <span>Records battus</span>
                    </label>
                    <label class="flex items-center gap-1.5 bg-carbon-900 px-2.5 py-1.5 rounded-lg border border-zinc-800 cursor-pointer">
                        <input id="notif-pref-tracks" type="checkbox" checked onchange="saveNotifPrefs()" class="accent-cyan-400">
                        <span>Nouveaux tracés</span>
                    </label>
                    <label class="flex items-center gap-1.5 bg-carbon-900 px-2.5 py-1.5 rounded-lg border border-zinc-800 cursor-pointer">
                        <input id="notif-pref-posts" type="checkbox" checked onchange="saveNotifPrefs()" class="accent-cyan-400">
                        <span>Photos & Garage</span>
                    </label>
                    <label class="flex items-center gap-1.5 bg-carbon-900 px-2.5 py-1.5 rounded-lg border border-zinc-800 cursor-pointer">
                        <input id="notif-pref-proximity" type="checkbox" checked onchange="saveNotifPrefs()" class="accent-cyan-400">
                        <span>Zones proches</span>
                    </label>
                </div>
            </div>

            <!-- Liste des notifications cliquables -->
            <div id="notifications-list" class="flex-1 overflow-y-auto p-3 space-y-2"></div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- 5. CONTENU PRINCIPAL PAR ONGLETS                                      -->
    <!-- ===================================================================== -->
    <main class="max-w-6xl mx-auto px-3 sm:px-5 pt-4 space-y-5">

        <!-- ================================================================= -->
        <!-- ONGLET 1 : GPS ROUTIER (FAÇON GOOGLE MAPS / WAZE)                 -->
        <!-- ================================================================= -->
        <section id="view-gps" class="space-y-4">
            <!-- Barre de recherche façon Google Maps -->
            <div class="bg-carbon-900 border border-zinc-800 rounded-3xl p-3.5 sm:p-4 shadow-xl space-y-3">
                <div class="flex flex-wrap items-center justify-between gap-2">
                    <div class="flex items-center gap-2">
                        <span class="px-2.5 py-1 rounded-xl bg-cyan-500/15 border border-cyan-500/30 text-cyan-300 text-[11px] font-extrabold">🧭 GPS ROUTIER</span>
                        <span id="gps-signal-status" class="text-[11px] text-zinc-400 font-medium">Position prête</span>
                    </div>
                    <div class="flex items-center gap-1.5">
                        <button type="button" onclick="requestRealPhoneGeolocation()" class="px-3 py-1.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-zinc-950 font-extrabold text-[11px] transition flex items-center gap-1">
                            <span>📍</span> GPS Téléphone
                        </button>
                        <button type="button" onclick="openExternalGoogleMaps()" class="px-2.5 py-1.5 rounded-xl bg-carbon-850 hover:bg-carbon-800 border border-zinc-700 text-zinc-200 font-bold text-[11px] transition">
                            Google Maps ↗
                        </button>
                    </div>
                </div>

                <!-- Champ de recherche d'adresse / destination -->
                <div class="relative">
                    <div class="flex items-center gap-2 bg-carbon-950 border border-zinc-700 focus-within:border-apex-cyan rounded-2xl px-3.5 py-2.5">
                        <span class="text-zinc-400">🔍</span>
                        <input id="gps-search-input" type="text" oninput="handleGpsSearchInput(this.value)" placeholder="Rechercher une adresse, un col, un circuit (ex: Circuit du Luc, Col du Turini, Lyon...)" class="w-full bg-transparent text-sm text-white placeholder-zinc-500 outline-none">
                        <button type="button" onclick="clearGpsSearch()" class="text-xs text-zinc-500 hover:text-white px-1">✕</button>
                    </div>
                    <!-- Suggestions d'autocomplétion -->
                    <div id="gps-search-results" class="hidden absolute left-0 right-0 top-full mt-1.5 z-30 bg-carbon-900 border border-zinc-700 rounded-2xl shadow-2xl overflow-hidden max-h-64 overflow-y-auto"></div>
                </div>

                <!-- Destinations rapides intégrées -->
                <div class="flex items-center gap-1.5 overflow-x-auto pb-1">
                    <span class="text-[10px] font-bold uppercase text-zinc-500 shrink-0">Rapide :</span>
                    <button type="button" onclick="selectPresetDestination('Circuit Paul Ricard, Le Castellet', 43.2506, 5.7917)" class="px-2.5 py-1 rounded-xl bg-carbon-850 hover:bg-carbon-800 border border-zinc-800 text-[11px] text-zinc-200 font-semibold shrink-0">🏁 Paul Ricard</button>
                    <button type="button" onclick="selectPresetDestination('Spéciale Col du Turini', 43.9772, 7.3917)" class="px-2.5 py-1 rounded-xl bg-carbon-850 hover:bg-carbon-800 border border-zinc-800 text-[11px] text-zinc-200 font-semibold shrink-0">⛰️ Col du Turini</button>
                    <button type="button" onclick="selectPresetDestination('Circuit de Lédenon', 43.9219, 4.5067)" class="px-2.5 py-1 rounded-xl bg-carbon-850 hover:bg-carbon-800 border border-zinc-800 text-[11px] text-zinc-200 font-semibold shrink-0">🏁 Lédenon</button>
                    <button type="button" onclick="selectPresetDestination('Spéciale Saint-Agrève — Lalouvesc', 45.0114, 4.3961)" class="px-2.5 py-1 rounded-xl bg-carbon-850 hover:bg-carbon-800 border border-zinc-800 text-[11px] text-zinc-200 font-semibold shrink-0">🌲 Ardèche Rallye</button>
                </div>

                <!-- Bandeau de guidage Turn-by-Turn actif -->
                <div id="gps-turn-banner" class="hidden bg-gradient-to-r from-emerald-950/90 to-cyan-950/90 border border-emerald-500/40 rounded-2xl p-3 flex items-center justify-between gap-3">
                    <div class="flex items-center gap-3 min-w-0">
                        <div id="gps-turn-icon" class="w-11 h-11 rounded-2xl bg-emerald-500 text-zinc-950 font-black text-xl flex items-center justify-center shrink-0">↱</div>
                        <div class="min-w-0">
                            <div id="gps-turn-distance" class="text-xs font-black text-emerald-300 font-mono-tabular">Dans 350 m</div>
                            <div id="gps-turn-instruction" class="text-sm font-extrabold text-white truncate">Suivre la route principale vers destination</div>
                            <div id="gps-route-eta" class="text-[11px] text-zinc-300 font-mono-tabular">Distance : -- km • Arrivée : --:--</div>
                        </div>
                    </div>
                    <div class="flex flex-col gap-1 shrink-0">
                        <button type="button" id="gps-voice-toggle" onclick="toggleGpsVoice()" class="px-2.5 py-1 rounded-lg bg-carbon-900/90 border border-zinc-700 text-[10px] font-bold text-cyan-300">🔊 Voix ON</button>
                        <button type="button" onclick="stopGpsNavigation()" class="px-2.5 py-1 rounded-lg bg-red-500/20 border border-red-500/40 text-[10px] font-bold text-red-300">Arrêter</button>
                    </div>
                </div>
            </div>

            <!-- Carte GPS Interactive avec Vue Rapprochée type Waze / Google Maps -->
            <div class="relative bg-carbon-900 border border-zinc-800 rounded-3xl overflow-hidden shadow-2xl">
                <!-- Barre flottante de contrôles carte (Calques Google + Zoom Waze) -->
                <div class="p-2.5 bg-carbon-950/95 border-b border-zinc-800 flex flex-wrap items-center justify-between gap-2">
                    <!-- Sélecteur de calque Google Maps -->
                    <div class="flex items-center gap-1 bg-carbon-900 p-1 rounded-xl border border-zinc-800 text-[11px]">
                        <button type="button" onclick="setMapBasemap('gps', 'roadmap')" id="gps-layer-roadmap" class="px-2.5 py-1 rounded-lg bg-cyan-500 text-zinc-950 font-extrabold transition">Google Plan</button>
                        <button type="button" onclick="setMapBasemap('gps', 'hybrid')" id="gps-layer-hybrid" class="px-2.5 py-1 rounded-lg text-zinc-300 hover:text-white font-bold transition">Satellite</button>
                        <button type="button" onclick="setMapBasemap('gps', 'dark')" id="gps-layer-dark" class="px-2.5 py-1 rounded-lg text-zinc-300 hover:text-white font-bold transition">Nuit</button>
                    </div>

                    <!-- Sélecteur de Vue Rapprochée type Waze / Intersections -->
                    <div class="flex items-center gap-1 bg-carbon-900 p-1 rounded-xl border border-zinc-800 text-[11px]">
                        <button type="button" onclick="setGpsCameraMode('waze')" id="cam-mode-waze" class="px-2.5 py-1 rounded-lg bg-amber-400 text-zinc-950 font-extrabold transition" title="Zoom rapproché pour bien voir les intersections">🔍 Intersections (Waze)</button>
                        <button type="button" onclick="setGpsCameraMode('follow')" id="cam-mode-follow" class="px-2.5 py-1 rounded-lg text-zinc-300 hover:text-white font-bold transition">Suivi</button>
                        <button type="button" onclick="setGpsCameraMode('overview')" id="cam-mode-overview" class="px-2.5 py-1 rounded-lg text-zinc-300 hover:text-white font-bold transition">Global</button>
                    </div>
                </div>

                <!-- Conteneur Carte -->
                <div class="relative h-[360px] sm:h-[430px] w-full">
                    <div id="gps-map-canvas" class="w-full h-full z-10"></div>

                    <!-- Compteur de vitesse instantanée en bas à gauche (style Waze) -->
                    <div class="absolute bottom-3 left-3 z-20 bg-carbon-950/90 backdrop-blur-md border border-zinc-700/90 rounded-2xl px-3.5 py-2 shadow-xl flex items-center gap-3">
                        <div>
                            <div id="gps-live-speed" class="text-2xl font-black text-white font-mono-tabular leading-none">0</div>
                            <div class="text-[9px] font-bold uppercase text-zinc-400 mt-0.5">km/h GPS</div>
                        </div>
                        <div class="h-7 w-px bg-zinc-800"></div>
                        <div class="text-[11px]">
                            <div class="text-zinc-400">Précision</div>
                            <div id="gps-accuracy-val" class="font-mono-tabular font-bold text-emerald-400">± 5 m</div>
                        </div>
                    </div>

                    <!-- Boutons Zoom + / - et Recentrage à droite -->
                    <div class="absolute bottom-3 right-3 z-20 flex flex-col gap-1.5">
                        <button type="button" onclick="adjustGpsZoom(1)" class="w-10 h-10 rounded-xl bg-carbon-950/90 hover:bg-carbon-800 border border-zinc-700 text-white font-black text-lg shadow-lg">+</button>
                        <button type="button" onclick="adjustGpsZoom(-1)" class="w-10 h-10 rounded-xl bg-carbon-950/90 hover:bg-carbon-800 border border-zinc-700 text-white font-black text-lg shadow-lg">−</button>
                        <button type="button" onclick="recenterGpsMap()" title="Recentrer sur ma position" class="w-10 h-10 rounded-xl bg-cyan-500 hover:bg-cyan-400 text-zinc-950 font-black text-sm shadow-lg">🎯</button>
                    </div>
                </div>

                <!-- Barre d'actions simulation trajet routier -->
                <div class="p-3 bg-carbon-950 border-t border-zinc-800 flex flex-wrap items-center justify-between gap-2 text-xs">
                    <span class="text-zinc-400">Tester le guidage routier sans bouger :</span>
                    <div class="flex items-center gap-2">
                        <button type="button" id="btn-sim-road-nav" onclick="toggleRoadNavigationSimulation()" class="px-3.5 py-2 rounded-xl bg-cyan-500/20 hover:bg-cyan-500/30 border border-cyan-500/40 text-cyan-300 font-extrabold transition">
                            ▶ Simuler le guidage GPS
                        </button>
                        <button type="button" onclick="switchMainTab('telemetry')" class="px-3.5 py-2 rounded-xl bg-carbon-850 hover:bg-carbon-800 border border-zinc-700 text-zinc-200 font-bold transition">
                            🏁 Passer en Chrono / Reco Tracé
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- ONGLET 2 : CHRONO PISTE/RALLYE & CAPTURE/DÉCOUPE DE TRACÉS        -->
        <!-- ================================================================= -->
        <section id="view-telemetry" class="hidden space-y-4">
            <!-- Sélecteur de sous-mode : Chronomètre vs Enregistrer un Tracé & Portions -->
            <div class="grid grid-cols-2 gap-2 p-1.5 bg-carbon-900 border border-zinc-800 rounded-2xl">
                <button type="button" id="subtab-chrono-btn" onclick="switchTelemetrySubMode('chrono')" class="py-2.5 px-3 rounded-xl bg-gradient-to-r from-apex-red to-apex-orange text-white font-extrabold text-xs transition">
                    ⏱️ Chrono Circuit / Spéciale
                </button>
                <button type="button" id="subtab-capture-btn" onclick="switchTelemetrySubMode('capture')" class="py-2.5 px-3 rounded-xl text-zinc-400 hover:text-white font-extrabold text-xs transition">
                    ✍️ Enregistrer Tracé & Portions
                </button>
            </div>

            <!-- SOUS-VUE A : CHRONOMÈTRE TÉLÉMÉTRIE -->
            <div id="telemetry-chrono-panel" class="space-y-4">
                <div class="bg-carbon-900 border border-zinc-800 rounded-3xl p-4 sm:p-5 shadow-xl space-y-4">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <div>
                            <div class="text-[10px] font-extrabold uppercase tracking-wider text-apex-orange">Télémétrie Piste / Spéciale Fermée</div>
                            <h2 class="text-lg font-black text-white">Chronomètre GPS Haute Précision</h2>
                        </div>
                        <select id="telemetry-track-select" onchange="onSelectTelemetryTrack(this.value)" class="px-3 py-2 rounded-xl bg-carbon-950 border border-zinc-700 text-xs font-bold text-white outline-none max-w-[230px]"></select>
                    </div>

                    <!-- Affichage Chrono principal -->
                    <div class="bg-carbon-950 border border-zinc-800 rounded-2xl p-4 text-center space-y-2">
                        <div class="text-[11px] font-bold uppercase tracking-widest text-zinc-400" id="chrono-mode-badge">PRÊT AU DÉPART</div>
                        <div id="chrono-main-display" class="text-4xl sm:text-5xl font-black text-white font-mono-tabular tracking-tight">00:00.000</div>
                        <div class="grid grid-cols-3 gap-2 pt-2 border-t border-zinc-800/80 text-xs">
                            <div>
                                <div class="text-[10px] text-zinc-500 uppercase">Vitesse</div>
                                <div id="chrono-speed-val" class="font-mono-tabular font-extrabold text-cyan-400 text-base">0 km/h</div>
                            </div>
                            <div>
                                <div class="text-[10px] text-zinc-500 uppercase">V-Max</div>
                                <div id="chrono-vmax-val" class="font-mono-tabular font-extrabold text-amber-400 text-base">0 km/h</div>
                            </div>
                            <div>
                                <div class="text-[10px] text-zinc-500 uppercase">Distance</div>
                                <div id="chrono-dist-val" class="font-mono-tabular font-extrabold text-emerald-400 text-base">0.00 km</div>
                            </div>
                        </div>
                    </div>

                    <!-- Secteurs / Portions S1, S2, S3 -->
                    <div id="chrono-sectors-grid" class="grid grid-cols-3 gap-2 text-center font-mono-tabular text-xs">
                        <div class="bg-carbon-950 border border-zinc-800 rounded-xl p-2.5">
                            <div class="text-[10px] text-zinc-500">PORTION S1</div>
                            <div id="sector-time-1" class="font-bold text-zinc-200 mt-0.5">--.---</div>
                        </div>
                        <div class="bg-carbon-950 border border-zinc-800 rounded-xl p-2.5">
                            <div class="text-[10px] text-zinc-500">PORTION S2</div>
                            <div id="sector-time-2" class="font-bold text-zinc-200 mt-0.5">--.---</div>
                        </div>
                        <div class="bg-carbon-950 border border-zinc-800 rounded-xl p-2.5">
                            <div class="text-[10px] text-zinc-500">PORTION S3</div>
                            <div id="sector-time-3" class="font-bold text-zinc-200 mt-0.5">--.---</div>
                        </div>
                    </div>

                    <!-- Boutons de contrôle Chrono -->
                    <div class="grid grid-cols-2 sm:grid-cols-3 gap-2.5">
                        <button type="button" id="btn-start-chrono" onclick="toggleChronoRecording(false)" class="py-3 px-4 rounded-2xl bg-emerald-500 hover:bg-emerald-400 text-zinc-950 font-extrabold text-xs sm:text-sm transition">
                            ▶ Démarrer GPS Réel
                        </button>
                        <button type="button" id="btn-sim-chrono" onclick="toggleChronoRecording(true)" class="py-3 px-4 rounded-2xl bg-cyan-500 hover:bg-cyan-400 text-zinc-950 font-extrabold text-xs sm:text-sm transition">
                            ⚡ Simuler un Run
                        </button>
                        <button type="button" id="btn-stop-chrono" onclick="stopAndSaveChronoRun()" disabled class="col-span-2 sm:col-span-1 py-3 px-4 rounded-2xl bg-apex-red/20 border border-apex-red/40 text-apex-red font-extrabold text-xs sm:text-sm disabled:opacity-40 transition">
                            ⏹ Terminer & Analyser
                        </button>
                    </div>
                </div>
            </div>

            <!-- SOUS-VUE B : ENREGISTRER UN NOUVEAU TRACÉ & DÉCOUPE AUTOMATIQUE DES PORTIONS -->
            <div id="telemetry-capture-panel" class="hidden space-y-4">
                <div class="bg-carbon-900 border border-cyan-500/30 rounded-3xl p-4 sm:p-5 shadow-xl space-y-4">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <div>
                            <span class="px-2 py-0.5 rounded bg-cyan-500/15 text-cyan-300 text-[10px] font-extrabold uppercase">Mode Reconnaissance GPS</span>
                            <h2 class="text-lg font-black text-white mt-0.5">Créer un Tracé & Découper les Portions</h2>
                        </div>
                        <span id="capture-points-counter" class="px-3 py-1 rounded-xl bg-carbon-950 border border-zinc-800 font-mono-tabular text-xs font-bold text-cyan-300">0 pts GPS</span>
                    </div>

                    <p class="text-xs text-zinc-300 leading-relaxed">
                        Enregistrez un parcours en reconnaissance (GPS téléphone ou simulateur de courbe) ou placez vos points directement sur la carte. L'algorithme détecte automatiquement <strong>les courbes exactes</strong>, <strong>les virages</strong> et découpe le tracé en <strong>portions chronométrées (S1, S2, S3...)</strong>.
                    </p>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                        <div>
                            <label class="block text-[10px] font-bold uppercase text-zinc-400 mb-1">Nom du tracé / spéciale</label>
                            <input id="new-track-name" type="text" placeholder="Ex: Spéciale Monts d'Ardèche" class="w-full px-3 py-2 rounded-xl bg-carbon-950 border border-zinc-700 text-xs text-white outline-none focus:border-cyan-400">
                        </div>
                        <div>
                            <label class="block text-[10px] font-bold uppercase text-zinc-400 mb-1">Discipline & Nombre de portions</label>
                            <div class="grid grid-cols-2 gap-2">
                                <select id="new-track-type" class="px-2.5 py-2 rounded-xl bg-carbon-950 border border-zinc-700 text-xs text-white outline-none">
                                    <option value="Rallye">Rallye (A → B)</option>
                                    <option value="Circuit">Circuit (Boucle)</option>
                                </select>
                                <select id="new-track-sectors-count" class="px-2.5 py-2 rounded-xl bg-carbon-950 border border-zinc-700 text-xs text-white outline-none">
                                    <option value="3">3 Portions</option>
                                    <option value="4">4 Portions</option>
                                    <option value="5">5 Portions</option>
                                </select>
                            </div>
                        </div>
                    </div>

                    <div class="flex flex-wrap gap-2">
                        <button type="button" id="btn-record-track-gps" onclick="toggleTrackCapture(false)" class="flex-1 py-2.5 px-3 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-zinc-950 font-extrabold text-xs transition">
                            📡 Capturer avec GPS Téléphone
                        </button>
                        <button type="button" id="btn-record-track-sim" onclick="toggleTrackCapture(true)" class="flex-1 py-2.5 px-3 rounded-xl bg-cyan-500 hover:bg-cyan-400 text-zinc-950 font-extrabold text-xs transition">
                            🛣️ Simuler Reco Sinueuse
                        </button>
                        <button type="button" onclick="toggleMapClickDrawing()" id="btn-map-click-draw" class="py-2.5 px-3 rounded-xl bg-carbon-850 hover:bg-carbon-800 border border-zinc-700 text-amber-300 font-bold text-xs transition">
                            🖱️ Cliquer sur Carte
                        </button>
                    </div>

                    <div class="flex items-center justify-between gap-2 pt-1">
                        <button type="button" onclick="clearCapturedTrackDraft()" class="px-3 py-2 rounded-xl bg-carbon-950 border border-zinc-800 text-xs text-zinc-400 hover:text-white">
                            Effacer brouillon
                        </button>
                        <button type="button" onclick="finalizeCapturedTrackAndSplitPortions()" class="px-4 py-2.5 rounded-xl bg-gradient-to-r from-apex-red to-apex-orange text-white font-extrabold text-xs shadow-lg transition">
                            ✨ Découper Portions & Enregistrer Tracé
                        </button>
                    </div>
                </div>
            </div>

            <!-- Carte Live de Télémétrie & Capture -->
            <div class="bg-carbon-900 border border-zinc-800 rounded-3xl overflow-hidden shadow-xl">
                <div class="px-3.5 py-2.5 bg-carbon-950 border-b border-zinc-800 flex items-center justify-between text-xs">
                    <span class="font-bold text-zinc-300">Tracé GPS en direct & Portions</span>
                    <div class="flex items-center gap-1">
                        <button type="button" onclick="setMapBasemap('live', 'hybrid')" class="px-2 py-1 rounded-lg bg-carbon-850 text-zinc-200 text-[10px] font-bold">Satellite</button>
                        <button type="button" onclick="setMapBasemap('live', 'roadmap')" class="px-2 py-1 rounded-lg bg-carbon-850 text-zinc-200 text-[10px] font-bold">Plan</button>
                        <button type="button" onclick="setMapBasemap('live', 'dark')" class="px-2 py-1 rounded-lg bg-carbon-850 text-zinc-200 text-[10px] font-bold">Sombre</button>
                    </div>
                </div>
                <div id="live-telemetry-map" class="h-[290px] sm:h-[340px] w-full"></div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- ONGLET 3 : STUDIO D'ANALYSE DES VIRAGES (APEX) & TRACÉS           -->
        <!-- ================================================================= -->
        <section id="view-analysis" class="hidden space-y-4">
            <div class="bg-carbon-900 border border-zinc-800 rounded-3xl p-4 sm:p-5 shadow-xl space-y-4">
                <div class="flex flex-wrap items-center justify-between gap-2">
                    <div>
                        <div class="text-[10px] font-extrabold uppercase tracking-wider text-cyan-400">Studio Post-Session</div>
                        <h2 class="text-lg font-black text-white">Analyse des Virages & Vitesse de Passage</h2>
                    </div>
                    <div class="flex items-center gap-2">
                        <select id="analysis-run-select" onchange="loadRunIntoAnalysis(this.value)" class="px-3 py-2 rounded-xl bg-carbon-950 border border-zinc-700 text-xs font-bold text-white outline-none max-w-[210px]"></select>
                        <button type="button" onclick="exportCurrentRunGpx()" class="px-3 py-2 rounded-xl bg-carbon-850 hover:bg-carbon-800 border border-zinc-700 text-xs font-bold text-cyan-300">
                            ⬇ GPX
                        </button>
                    </div>
                </div>

                <!-- Résumé chiffré du run analysé -->
                <div id="analysis-summary-cards" class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 text-center font-mono-tabular"></div>

                <!-- Carte thermique colorée par vitesse + Points de corde (Apex) -->
                <div class="bg-carbon-950 border border-zinc-800 rounded-2xl overflow-hidden">
                    <div class="px-3 py-2 border-b border-zinc-800 flex flex-wrap items-center justify-between gap-2 text-[11px]">
                        <div class="flex items-center gap-2">
                            <span class="font-bold text-zinc-300">Tracé Thermique :</span>
                            <span class="px-1.5 py-0.5 rounded bg-red-500/20 text-red-400 font-bold">Freinage / Virage</span>
                            <span class="px-1.5 py-0.5 rounded bg-amber-500/20 text-amber-300 font-bold">Relance</span>
                            <span class="px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-400 font-bold">Pleine charge</span>
                        </div>
                        <div class="flex items-center gap-1">
                            <button type="button" onclick="setMapBasemap('analysis', 'hybrid')" class="px-2 py-0.5 rounded bg-carbon-800 text-zinc-200 font-bold">Satellite</button>
                            <button type="button" onclick="setMapBasemap('analysis', 'dark')" class="px-2 py-0.5 rounded bg-carbon-800 text-zinc-200 font-bold">Sombre</button>
                        </div>
                    </div>
                    <div id="analysis-map-canvas" class="h-[280px] sm:h-[330px] w-full"></div>
                </div>

                <!-- Graphique Télémétrique Canvas -->
                <div class="bg-carbon-950 border border-zinc-800 rounded-2xl p-3 space-y-2">
                    <div class="flex items-center justify-between text-xs">
                        <span class="font-bold text-zinc-300">Courbe de vitesse (km/h) & Points de corde détectés</span>
                        <span id="analysis-hover-readout" class="font-mono-tabular text-cyan-300 font-bold">Touchez la courbe</span>
                    </div>
                    <canvas id="telemetry-chart-canvas" class="w-full h-36 rounded-xl bg-carbon-900"></canvas>
                </div>

                <!-- Tableau des virages détectés -->
                <div class="space-y-2">
                    <div class="flex items-center justify-between">
                        <h3 class="text-sm font-extrabold text-white">Vitesse de passage par virage (Apex)</h3>
                        <button type="button" onclick="openShareRunModal()" class="px-3.5 py-2 rounded-xl bg-gradient-to-r from-apex-red to-apex-orange text-white font-extrabold text-xs shadow-md">
                            📤 Partager ce chrono au Paddock
                        </button>
                    </div>
                    <div id="analysis-corners-list" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-2.5"></div>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- ONGLET 4 : GARAGE VÉHICULES, PHOTOS & MODIFICATIONS               -->
        <!-- ================================================================= -->
        <section id="view-garage" class="hidden space-y-4">
            <div class="bg-carbon-900 border border-zinc-800 rounded-3xl p-4 sm:p-5 shadow-xl space-y-4">
                <div class="flex flex-wrap items-center justify-between gap-2">
                    <div>
                        <div class="text-[10px] font-extrabold uppercase tracking-wider text-apex-orange">Parc Automobile Personnel</div>
                        <h2 class="text-lg font-black text-white">Mon Garage & Préparations</h2>
                    </div>
                    <button type="button" onclick="openVehicleModal(null)" class="px-4 py-2.5 rounded-2xl bg-emerald-500 hover:bg-emerald-400 text-zinc-950 font-extrabold text-xs shadow-lg transition">
                        + Ajouter un véhicule
                    </button>
                </div>

                <!-- Grille des véhicules du garage -->
                <div id="garage-vehicles-grid" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- ONGLET 5 : PADDOCK COMMUNAUTAIRE, CLASSEMENTS & ZONES POPULAIRES   -->
        <!-- ================================================================= -->
        <section id="view-paddock" class="hidden space-y-4">
            <!-- Sous-navigation Paddock -->
            <div class="grid grid-cols-3 gap-1.5 p-1.5 bg-carbon-900 border border-zinc-800 rounded-2xl text-xs">
                <button type="button" id="paddock-tab-feed" onclick="switchPaddockSubTab('feed')" class="py-2 px-2 rounded-xl bg-carbon-800 text-white font-extrabold transition">📸 Fil & Garage</button>
                <button type="button" id="paddock-tab-leaderboard" onclick="switchPaddockSubTab('leaderboard')" class="py-2 px-2 rounded-xl text-zinc-400 hover:text-white font-bold transition">🏆 Classements</button>
                <button type="button" id="paddock-tab-zones" onclick="switchPaddockSubTab('zones')" class="py-2 px-2 rounded-xl text-zinc-400 hover:text-white font-bold transition">🗺️ Zones Populaires</button>
            </div>

            <!-- SOUS-ONGLET 5A : FIL D'ACTUALITÉ (STYLE RÉSEAU AUTO) -->
            <div id="paddock-feed-panel" class="space-y-4">
                <!-- Filtre Amis uniquement vs Monde entier -->
                <div class="bg-carbon-900 border border-zinc-800 rounded-2xl p-3 flex flex-wrap items-center justify-between gap-2 text-xs">
                    <div class="flex items-center gap-1.5">
                        <button type="button" id="feed-filter-all" onclick="setFeedVisibilityFilter('all')" class="px-3 py-1.5 rounded-xl bg-cyan-500 text-zinc-950 font-extrabold">🌍 Monde entier</button>
                        <button type="button" id="feed-filter-friends" onclick="setFeedVisibilityFilter('friends')" class="px-3 py-1.5 rounded-xl bg-carbon-850 text-zinc-300 font-bold">👥 Mes Amis uniquement</button>
                    </div>
                    <button type="button" onclick="openNewPhotoPostModal()" class="px-3.5 py-1.5 rounded-xl bg-gradient-to-r from-apex-red to-apex-orange text-white font-extrabold">
                        + Publier photo véhicule
                    </button>
                </div>

                <div id="paddock-posts-list" class="space-y-4"></div>
            </div>

            <!-- SOUS-ONGLET 5B : CLASSEMENTS PAR CIRCUIT & RALLYE -->
            <div id="paddock-leaderboard-panel" class="hidden bg-carbon-900 border border-zinc-800 rounded-3xl p-4 sm:p-5 space-y-4">
                <div class="flex flex-wrap items-center justify-between gap-2">
                    <div>
                        <h3 class="text-base font-black text-white">Classements par Circuit & Spéciale</h3>
                        <p class="text-xs text-zinc-400">Comparez vos chronos avec vos amis et la communauté</p>
                    </div>
                    <div class="flex items-center gap-2">
                        <select id="leaderboard-track-select" onchange="renderLeaderboard()" class="px-3 py-2 rounded-xl bg-carbon-950 border border-zinc-700 text-xs font-bold text-white outline-none"></select>
                        <select id="leaderboard-scope-select" onchange="renderLeaderboard()" class="px-3 py-2 rounded-xl bg-carbon-950 border border-zinc-700 text-xs font-bold text-cyan-300 outline-none">
                            <option value="all">Monde entier</option>
                            <option value="friends">Mes Amis</option>
                        </select>
                    </div>
                </div>
                <div id="leaderboard-rows" class="space-y-2"></div>
            </div>

            <!-- SOUS-ONGLET 5C : CARTE DES ZONES POPULAIRES (VIE PRIVÉE PROTÉGÉE) -->
            <div id="paddock-zones-panel" class="hidden bg-carbon-900 border border-zinc-800 rounded-3xl p-4 sm:p-5 space-y-4">
                <div class="flex flex-wrap items-center justify-between gap-2">
                    <div>
                        <div class="text-[10px] font-extrabold uppercase text-emerald-400">Confidentialité & Vie Privée Protégées</div>
                        <h3 class="text-base font-black text-white">Zones & Parcours Populaires à Proximité</h3>
                    </div>
                    <button type="button" onclick="simulateProximityAlert()" class="px-3 py-1.5 rounded-xl bg-amber-500/20 border border-amber-500/40 text-amber-300 text-xs font-bold">
                        🔔 Tester alerte proximité
                    </button>
                </div>
                <p class="text-xs text-zinc-400 leading-relaxed">
                    Pour protéger la vie privée des pilotes, <strong>aucune trace exacte ni adresse personnelle</strong> n'est affichée : seules des zones de tendance régionales sont visibles.
                </p>
                <div id="popular-zones-map" class="h-[260px] rounded-2xl overflow-hidden border border-zinc-800"></div>
                <div id="popular-zones-cards" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5"></div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- ONGLET 6 : AMIS, RECHERCHE PILOTES & MESSAGERIE PRIVÉE            -->
        <!-- ================================================================= -->
        <section id="view-friends" class="hidden space-y-4">
            <div class="bg-carbon-900 border border-zinc-800 rounded-3xl p-4 sm:p-5 shadow-xl space-y-4">
                <!-- En-tête code invitation -->
                <div class="flex flex-wrap items-center justify-between gap-3 bg-carbon-950 border border-zinc-800 rounded-2xl p-3.5">
                    <div>
                        <div class="text-[10px] font-bold uppercase text-zinc-400">Mon Code Pilote à partager</div>
                        <div id="my-friend-code" class="font-mono-tabular text-base font-black text-cyan-400">APEX-7492</div>
                    </div>
                    <button type="button" onclick="copyMyFriendCode()" class="px-3.5 py-2 rounded-xl bg-cyan-500/20 hover:bg-cyan-500/30 border border-cyan-500/40 text-cyan-300 font-extrabold text-xs">
                        📋 Copier mon code
                    </button>
                </div>

                <!-- Ajouter un ami par pseudo / email / code -->
                <div class="flex gap-2">
                    <input id="friend-search-input" type="text" placeholder="Ajouter un ami (pseudo, email ou code APEX-XXXX)..." class="flex-1 px-3.5 py-2.5 rounded-xl bg-carbon-950 border border-zinc-700 text-xs sm:text-sm text-white outline-none focus:border-cyan-400">
                    <button type="button" onclick="addFriendByQuery()" class="px-4 py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-zinc-950 font-extrabold text-xs shrink-0">
                        + Ajouter
                    </button>
                </div>

                <!-- Sous-onglets Amis vs Messages -->
                <div class="grid grid-cols-2 gap-2 p-1 bg-carbon-950 rounded-2xl border border-zinc-800 text-xs">
                    <button type="button" id="friends-sub-list" onclick="switchFriendsSubTab('list')" class="py-2 rounded-xl bg-carbon-800 text-white font-extrabold">👥 Mes Amis (<span id="friends-count-badge">0</span>)</button>
                    <button type="button" id="friends-sub-chat" onclick="switchFriendsSubTab('chat')" class="py-2 rounded-xl text-zinc-400 hover:text-white font-bold">💬 Discussion Privée</button>
                </div>

                <!-- Liste des amis -->
                <div id="friends-list-container" class="space-y-2.5"></div>

                <!-- Messagerie directe entre amis -->
                <div id="friends-chat-container" class="hidden space-y-3">
                    <div class="flex items-center gap-2">
                        <label class="text-xs text-zinc-400 font-bold">Discuter avec :</label>
                        <select id="chat-friend-select" onchange="renderChatMessages()" class="flex-1 px-3 py-2 rounded-xl bg-carbon-950 border border-zinc-700 text-xs font-bold text-white outline-none"></select>
                    </div>
                    <div id="chat-messages-box" class="h-64 overflow-y-auto bg-carbon-950 border border-zinc-800 rounded-2xl p-3 space-y-2.5"></div>
                    <form onsubmit="sendDirectMessage(event)" class="flex gap-2">
                        <input id="chat-message-input" type="text" required placeholder="Écrire un message à votre ami..." class="flex-1 px-3.5 py-2.5 rounded-xl bg-carbon-950 border border-zinc-700 text-xs sm:text-sm text-white outline-none focus:border-cyan-400">
                        <button type="submit" class="px-4 py-2.5 rounded-xl bg-cyan-500 hover:bg-cyan-400 text-zinc-950 font-extrabold text-xs">Envoyer</button>
                    </form>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- ONGLET 7 : PROFIL PILOTE, STUDIO AVATARS MULTI-STYLES & CGU       -->
        <!-- ================================================================= -->
        <section id="view-profile" class="hidden space-y-4">
            <div class="bg-carbon-900 border border-zinc-800 rounded-3xl p-4 sm:p-6 shadow-xl space-y-5">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pb-4 border-b border-zinc-800">
                    <div class="flex items-center gap-4">
                        <div id="profile-main-avatar" class="w-20 h-20 rounded-3xl overflow-hidden bg-carbon-950 border-2 border-cyan-500/40 flex items-center justify-center shrink-0"></div>
                        <div>
                            <h2 id="profile-display-pseudo" class="text-xl font-black text-white">Pilote</h2>
                            <div id="profile-display-email" class="text-xs text-zinc-400">pilote@apextrack.fr</div>
                            <div id="profile-display-bio" class="text-xs text-zinc-300 mt-1">Passionné de trajectoires propres et de rallye.</div>
                        </div>
                    </div>
                    <button type="button" onclick="logoutCurrentUser()" class="px-3.5 py-2 rounded-xl bg-red-500/15 hover:bg-red-500/25 border border-red-500/30 text-red-300 font-bold text-xs self-start">
                        Déconnexion
                    </button>
                </div>

                <!-- Édition des infos du profil -->
                <div class="space-y-3">
                    <h3 class="text-sm font-extrabold text-white">Modifier mon Profil Pilote</h3>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div>
                            <label class="block text-[10px] font-bold uppercase text-zinc-400 mb-1">Pseudo</label>
                            <input id="edit-profile-pseudo" type="text" class="w-full px-3.5 py-2.5 rounded-xl bg-carbon-950 border border-zinc-700 text-xs sm:text-sm text-white outline-none focus:border-cyan-400">
                        </div>
                        <div>
                            <label class="block text-[10px] font-bold uppercase text-zinc-400 mb-1">Spécialité / Style</label>
                            <select id="edit-profile-style" class="w-full px-3.5 py-2.5 rounded-xl bg-carbon-950 border border-zinc-700 text-xs sm:text-sm text-white outline-none">
                                <option value="Trackday & Grip">Trackday & Grip</option>
                                <option value="Rallye Asphalte">Rallye Asphalte</option>
                                <option value="Balade Sportive & Cols">Balade Sportive & Cols</option>
                                <option value="Time Attack">Time Attack</option>
                            </select>
                        </div>
                    </div>
                    <div>
                        <label class="block text-[10px] font-bold uppercase text-zinc-400 mb-1">Bio Pilote</label>
                        <input id="edit-profile-bio" type="text" placeholder="Votre voiture de rêve, votre circuit favori..." class="w-full px-3.5 py-2.5 rounded-xl bg-carbon-950 border border-zinc-700 text-xs sm:text-sm text-white outline-none focus:border-cyan-400">
                    </div>
                </div>

                <!-- Studio d'Avatars Multi-Styles (Réaliste, Manga, Fantasy, Casque ou Photo Pilote) -->
                <div class="bg-carbon-950 border border-zinc-800 rounded-2xl p-4 space-y-3">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <div>
                            <h4 class="text-sm font-extrabold text-white">Studio d'Avatar & Photo Pilote</h4>
                            <p class="text-[11px] text-zinc-400">Choisissez un style illustré ou importez votre propre photo</p>
                        </div>
                        <label class="px-3 py-1.5 rounded-xl bg-cyan-500/20 hover:bg-cyan-500/30 border border-cyan-500/40 text-cyan-300 font-bold text-xs cursor-pointer">
                            📷 Importer ma photo
                            <input type="file" accept="image/*" onchange="handleProfilePhotoUpload(event)" class="hidden">
                        </label>
                    </div>

                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 text-xs">
                        <button type="button" onclick="selectAvatarStyle('realistic')" id="avatar-style-realistic" class="p-2.5 rounded-xl bg-carbon-900 border border-zinc-700 hover:border-cyan-400 font-bold text-zinc-200">🧑 Réaliste</button>
                        <button type="button" onclick="selectAvatarStyle('manga')" id="avatar-style-manga" class="p-2.5 rounded-xl bg-carbon-900 border border-zinc-700 hover:border-cyan-400 font-bold text-zinc-200">⚡ Manga / Anime</button>
                        <button type="button" onclick="selectAvatarStyle('fantasy')" id="avatar-style-fantasy" class="p-2.5 rounded-xl bg-carbon-900 border border-zinc-700 hover:border-cyan-400 font-bold text-zinc-200">🐉 Fantasy / Cyber</button>
                        <button type="button" onclick="selectAvatarStyle('helmet')" id="avatar-style-helmet" class="p-2.5 rounded-xl bg-carbon-900 border border-zinc-700 hover:border-cyan-400 font-bold text-zinc-200">🪖 Casque Racing</button>
                    </div>

                    <div class="flex flex-wrap items-center gap-3 pt-1">
                        <span class="text-[11px] text-zinc-400 font-bold">Couleur thème :</span>
                        <button type="button" onclick="setAvatarAccent('#ff2e3b')" class="w-6 h-6 rounded-full bg-[#ff2e3b] border-2 border-white/40"></button>
                        <button type="button" onclick="setAvatarAccent('#00e5ff')" class="w-6 h-6 rounded-full bg-[#00e5ff] border-2 border-white/40"></button>
                        <button type="button" onclick="setAvatarAccent('#00e676')" class="w-6 h-6 rounded-full bg-[#00e676] border-2 border-white/40"></button>
                        <button type="button" onclick="setAvatarAccent('#ffc400')" class="w-6 h-6 rounded-full bg-[#ffc400] border-2 border-white/40"></button>
                        <button type="button" onclick="setAvatarAccent('#a855f7')" class="w-6 h-6 rounded-full bg-[#a855f7] border-2 border-white/40"></button>
                    </div>
                </div>

                <div class="flex flex-wrap items-center justify-between gap-2 pt-2">
                    <button type="button" onclick="openLegalModal()" class="text-xs text-cyan-400 hover:underline font-semibold">
                        📜 Consulter les CGU & Politique de Confidentialité
                    </button>
                    <button type="button" onclick="saveProfileEdits()" class="px-5 py-2.5 rounded-2xl bg-emerald-500 hover:bg-emerald-400 text-zinc-950 font-extrabold text-xs shadow-lg">
                        💾 Enregistrer mon profil
                    </button>
                </div>
            </div>
        </section>
    </main>

    <!-- ===================================================================== -->
    <!-- 6. BARRE DE NAVIGATION INFÉRIEURE (STYLE APPLICATION MOBILE)          -->
    <!-- ===================================================================== -->
    <nav class="fixed bottom-0 left-0 right-0 z-40 bg-carbon-950/95 backdrop-blur-xl border-t border-zinc-800/90" style="padding-bottom: var(--safe-bottom);">
        <div class="max-w-3xl mx-auto grid grid-cols-6 gap-0.5 px-1.5 py-1.5 text-center">
            <button type="button" id="nav-btn-gps" onclick="switchMainTab('gps')" class="flex flex-col items-center justify-center py-1.5 rounded-xl bg-cyan-500/15 text-cyan-300 font-extrabold transition">
                <span class="text-base leading-none">🧭</span>
                <span class="text-[10px] mt-1">GPS</span>
            </button>
            <button type="button" id="nav-btn-telemetry" onclick="switchMainTab('telemetry')" class="flex flex-col items-center justify-center py-1.5 rounded-xl text-zinc-400 hover:text-white font-bold transition">
                <span class="text-base leading-none">⏱️</span>
                <span class="text-[10px] mt-1">Chrono</span>
            </button>
            <button type="button" id="nav-btn-analysis" onclick="switchMainTab('analysis')" class="flex flex-col items-center justify-center py-1.5 rounded-xl text-zinc-400 hover:text-white font-bold transition">
                <span class="text-base leading-none">📈</span>
                <span class="text-[10px] mt-1">Virages</span>
            </button>
            <button type="button" id="nav-btn-garage" onclick="switchMainTab('garage')" class="flex flex-col items-center justify-center py-1.5 rounded-xl text-zinc-400 hover:text-white font-bold transition">
                <span class="text-base leading-none">🏎️</span>
                <span class="text-[10px] mt-1">Garage</span>
            </button>
            <button type="button" id="nav-btn-paddock" onclick="switchMainTab('paddock')" class="flex flex-col items-center justify-center py-1.5 rounded-xl text-zinc-400 hover:text-white font-bold transition">
                <span class="text-base leading-none">🏆</span>
                <span class="text-[10px] mt-1">Paddock</span>
            </button>
            <button type="button" id="nav-btn-friends" onclick="switchMainTab('friends')" class="flex flex-col items-center justify-center py-1.5 rounded-xl text-zinc-400 hover:text-white font-bold transition">
                <span class="text-base leading-none">👥</span>
                <span class="text-[10px] mt-1">Amis</span>
            </button>
        </div>
    </nav>

    <!-- ===================================================================== -->
    <!-- 7. MODALE AJOUT / MODIFICATION VÉHICULE (GARAGE + PHOTO + MODIFS)     -->
    <!-- ===================================================================== -->
    <div id="vehicle-modal" class="hidden fixed inset-0 z-50 bg-black/85 backdrop-blur-md flex items-center justify-center p-4 overflow-y-auto">
        <div class="w-full max-w-lg bg-carbon-900 border border-zinc-800 rounded-3xl p-5 sm:p-6 shadow-2xl space-y-4 my-auto">
            <div class="flex items-center justify-between">
                <h3 id="vehicle-modal-title" class="text-lg font-black text-white">Ajouter un véhicule au Garage</h3>
                <button type="button" onclick="closeVehicleModal()" class="w-8 h-8 rounded-xl bg-carbon-800 text-zinc-300 font-bold">✕</button>
            </div>

            <form onsubmit="saveVehicleFromModal(event)" class="space-y-3 text-xs">
                <input id="veh-edit-id" type="hidden">

                <!-- Photo du véhicule -->
                <div class="bg-carbon-950 border border-zinc-800 rounded-2xl p-3 flex items-center justify-between gap-3">
                    <div class="flex items-center gap-3 min-w-0">
                        <img id="veh-photo-preview" src="https://placehold.co/160x100/12151d/00e5ff?text=Photo+Auto" alt="Aperçu" class="w-20 h-14 object-cover rounded-xl border border-zinc-700 shrink-0">
                        <div class="min-w-0">
                            <div class="font-bold text-white">Photo de votre voiture</div>
                            <div class="text-[11px] text-zinc-400 truncate">Compression automatique intégrée</div>
                        </div>
                    </div>
                    <label class="px-3 py-2 rounded-xl bg-cyan-500/20 hover:bg-cyan-500/30 border border-cyan-500/40 text-cyan-300 font-bold cursor-pointer shrink-0">
                        📷 Choisir
                        <input type="file" accept="image/*" onchange="handleVehiclePhotoUpload(event)" class="hidden">
                    </label>
                </div>

                <div class="grid grid-cols-2 gap-2.5">
                    <div>
                        <label class="block text-[10px] font-bold uppercase text-zinc-400 mb-1">Marque & Modèle *</label>
                        <input id="veh-name" type="text" required placeholder="Ex: Alpine A110 S" class="w-full px-3 py-2 rounded-xl bg-carbon-950 border border-zinc-700 text-white outline-none">
                    </div>
                    <div>
                        <label class="block text-[10px] font-bold uppercase text-zinc-400 mb-1">Année / Catégorie</label>
                        <input id="veh-year" type="text" placeholder="Ex: 2023 • Trackday" class="w-full px-3 py-2 rounded-xl bg-carbon-950 border border-zinc-700 text-white outline-none">
                    </div>
                </div>

                <div class="grid grid-cols-3 gap-2">
                    <div>
                        <label class="block text-[10px] font-bold uppercase text-zinc-400 mb-1">Puissance (ch)</label>
                        <input id="veh-hp" type="number" required value="300" min="40" max="2000" class="w-full px-3 py-2 rounded-xl bg-carbon-950 border border-zinc-700 text-white font-mono-tabular outline-none">
                    </div>
                    <div>
                        <label class="block text-[10px] font-bold uppercase text-zinc-400 mb-1">Couple (Nm)</label>
                        <input id="veh-torque" type="number" value="340" min="50" max="2500" class="w-full px-3 py-2 rounded-xl bg-carbon-950 border border-zinc-700 text-white font-mono-tabular outline-none">
                    </div>
                    <div>
                        <label class="block text-[10px] font-bold uppercase text-zinc-400 mb-1">Poids (kg)</label>
                        <input id="veh-weight" type="number" required value="1114" min="400" max="3500" class="w-full px-3 py-2 rounded-xl bg-carbon-950 border border-zinc-700 text-white font-mono-tabular outline-none">
                    </div>
                </div>

                <div class="grid grid-cols-2 gap-2.5">
                    <div>
                        <label class="block text-[10px] font-bold uppercase text-zinc-400 mb-1">0-100 km/h (s)</label>
                        <input id="veh-zero100" type="text" value="4.2s" class="w-full px-3 py-2 rounded-xl bg-carbon-950 border border-zinc-700 text-white font-mono-tabular outline-none">
                    </div>
                    <div>
                        <label class="block text-[10px] font-bold uppercase text-zinc-400 mb-1">Transmission / Pneus</label>
                        <input id="veh-drivetrain" type="text" value="Propulsion • Semi-slicks" class="w-full px-3 py-2 rounded-xl bg-carbon-950 border border-zinc-700 text-white outline-none">
                    </div>
                </div>

                <div>
                    <label class="block text-[10px] font-bold uppercase text-zinc-400 mb-1">Modifications & Préparation (séparées par des virgules)</label>
                    <textarea id="veh-mods" rows="2" placeholder="Ex: Combinés filetés Öhlins, Plaquettes Pagid RSL29, Cartographie Stage 1..." class="w-full px-3 py-2 rounded-xl bg-carbon-950 border border-zinc-700 text-white outline-none"></textarea>
                </div>

                <label class="flex items-center gap-2 bg-carbon-950 p-2.5 rounded-xl border border-zinc-800 cursor-pointer">
                    <input id="veh-share-paddock-check" type="checkbox" checked class="accent-emerald-500">
                    <span class="text-zinc-300">Publier automatiquement une photo de ce véhicule dans le Paddock</span>
                </label>

                <div class="flex justify-end gap-2 pt-2">
                    <button type="button" onclick="closeVehicleModal()" class="px-4 py-2.5 rounded-xl bg-carbon-850 text-zinc-300 font-bold">Annuler</button>
                    <button type="submit" class="px-5 py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-zinc-950 font-extrabold">Enregistrer le véhicule</button>
                </div>
            </form>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- 8. MODALE PARTAGE CHRONO OU PHOTO VÉHICULE (AMIS VS MONDE ENTIER)     -->
    <!-- ===================================================================== -->
    <div id="share-post-modal" class="hidden fixed inset-0 z-50 bg-black/85 backdrop-blur-md flex items-center justify-center p-4">
        <div class="w-full max-w-md bg-carbon-900 border border-zinc-800 rounded-3xl p-5 shadow-2xl space-y-4">
            <div class="flex items-center justify-between">
                <h3 id="share-modal-title" class="text-base font-black text-white">Publier dans le Paddock</h3>
                <button type="button" onclick="closeSharePostModal()" class="w-8 h-8 rounded-xl bg-carbon-800 text-zinc-300 font-bold">✕</button>
            </div>

            <div class="space-y-3 text-xs">
                <div>
                    <label class="block text-[10px] font-bold uppercase text-zinc-400 mb-1">Visibilité de la publication</label>
                    <div class="grid grid-cols-2 gap-2">
                        <label class="flex items-center gap-2 p-2.5 rounded-xl bg-carbon-950 border border-zinc-700 cursor-pointer">
                            <input type="radio" name="post-visibility" value="friends" checked class="accent-cyan-400">
                            <span class="font-bold text-white">👥 Mes Amis uniquement</span>
                        </label>
                        <label class="flex items-center gap-2 p-2.5 rounded-xl bg-carbon-950 border border-zinc-700 cursor-pointer">
                            <input type="radio" name="post-visibility" value="world" class="accent-emerald-400">
                            <span class="font-bold text-white">🌍 Monde entier</span>
                        </label>
                    </div>
                </div>

                <div>
                    <label class="block text-[10px] font-bold uppercase text-zinc-400 mb-1">Légende / Ressenti piste</label>
                    <textarea id="share-post-caption" rows="3" placeholder="Super grip dans les enchaînements, freinage tardif au virage 3..." class="w-full px-3 py-2 rounded-xl bg-carbon-950 border border-zinc-700 text-white outline-none"></textarea>
                </div>

                <div class="bg-amber-500/10 border border-amber-500/30 rounded-xl p-2.5 text-[11px] text-amber-200">
                    ⚠️ Rappel : les chronos partagés doivent provenir exclusivement de circuits ou spéciales fermées. Aucune vidéo en roulant autorisée.
                </div>

                <button type="button" onclick="confirmPublishPost()" class="w-full py-3 rounded-2xl bg-gradient-to-r from-apex-red to-apex-orange text-white font-extrabold text-sm">
                    Publier maintenant
                </button>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- 9. MODALE BÊTA IPHONE 16 PRO & EXPORT FICHIER                         -->
    <!-- ===================================================================== -->
    <div id="iphone-beta-modal" class="hidden fixed inset-0 z-50 bg-black/85 backdrop-blur-md flex items-center justify-center p-4 overflow-y-auto">
        <div class="w-full max-w-lg bg-carbon-900 border border-zinc-800 rounded-3xl p-5 sm:p-6 shadow-2xl space-y-4 my-auto">
            <div class="flex items-center justify-between">
                <div>
                    <span class="px-2 py-0.5 rounded bg-cyan-500/15 text-cyan-300 text-[10px] font-extrabold">TEST MOBILE & PWA</span>
                    <h3 class="text-lg font-black text-white mt-0.5">Bêta iPhone 16 Pro & Installation</h3>
                </div>
                <button type="button" onclick="closeIphoneBetaModal()" class="w-8 h-8 rounded-xl bg-carbon-800 text-zinc-300 font-bold">✕</button>
            </div>

            <div id="iphone-beta-diagnostics" class="grid grid-cols-3 gap-2 text-center font-mono-tabular text-xs"></div>

            <!-- Aperçu Cadre iPhone 16 Pro sur grand écran -->
            <div class="bg-carbon-950 border border-zinc-800 rounded-2xl p-3.5 flex items-center justify-between gap-3 text-xs">
                <div>
                    <div class="font-extrabold text-white">Simulateur gabarit iPhone 16 Pro</div>
                    <div class="text-[11px] text-zinc-400">Affiche l'interface au format 430px avec Dynamic Island</div>
                </div>
                <button type="button" id="btn-toggle-iphone-frame" onclick="toggleIphone16Frame()" class="px-3.5 py-2 rounded-xl bg-cyan-500 text-zinc-950 font-extrabold shrink-0">
                    Activer Cadre 16 Pro
                </button>
            </div>

            <!-- Téléchargement & Copie -->
            <div class="bg-carbon-950 border border-emerald-500/30 rounded-2xl p-3.5 space-y-2.5 text-xs">
                <div class="font-extrabold text-white">⚡ 100 % Gratuit : Tester sur CodePen ou GitHub Pages</div>
                <div id="beta-protocol-info" class="text-[11px] text-zinc-400">Solutions totalement gratuites (sans carte bancaire ni abonnement) : CodePen ou GitHub Pages.</div>
                <div class="flex flex-wrap gap-2">
                    <button type="button" onclick="copyCodeAndOpenCodePen()" class="px-3.5 py-2 rounded-xl bg-gradient-to-r from-emerald-500 to-cyan-500 hover:opacity-95 text-zinc-950 font-extrabold shadow-md">
                        🚀 Copier & Ouvrir CodePen (Gratuit)
                    </button>
                    <button type="button" onclick="window.open('https://github.com/new', '_blank')" class="px-3.5 py-2 rounded-xl bg-carbon-850 hover:bg-carbon-800 border border-zinc-700 text-emerald-300 font-bold">
                        🐙 GitHub Pages (Gratuit)
                    </button>
                    <button type="button" onclick="copyFullAppSourceCode()" class="px-3.5 py-2 rounded-xl bg-carbon-850 hover:bg-carbon-800 border border-zinc-700 text-cyan-300 font-bold">
                        📋 Copier le code seul
                    </button>
                    <button type="button" onclick="downloadStandaloneHtmlFile()" class="px-3.5 py-2 rounded-xl bg-carbon-850 hover:bg-carbon-800 border border-zinc-700 text-zinc-300 font-bold">
                        ⬇ index.html
                    </button>
                </div>
            </div>

            <!-- Guide Safari iOS -->
            <div class="bg-carbon-950 border border-zinc-800 rounded-2xl p-3.5 space-y-1.5 text-xs text-zinc-300">
                <div class="font-extrabold text-white">📲 Étapes 100 % gratuites sur votre iPhone 16 Pro :</div>
                <ol class="list-decimal list-inside space-y-1 text-[11px] text-zinc-400">
                    <li>Appuyez sur <strong class="text-emerald-300">« Copier & Ouvrir CodePen (Gratuit) »</strong> ci-dessus (tout le code est déjà copié).</li>
                    <li>Sur CodePen, touchez la zone <strong class="text-white">HTML</strong> et appuyez sur <strong class="text-white">Coller</strong>.</li>
                    <li>Appuyez sur <strong class="text-white">Change View → Full Page View</strong> pour profiter du plein écran et du GPS de votre iPhone gratuitement.</li>
                </ol>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- 10. MODALE CGU & CONFIDENTIALITÉ                                      -->
    <!-- ===================================================================== -->
    <div id="legal-modal" class="hidden fixed inset-0 z-[110] bg-black/90 backdrop-blur-md flex items-center justify-center p-4 overflow-y-auto">
        <div class="w-full max-w-lg bg-carbon-900 border border-zinc-800 rounded-3xl p-6 shadow-2xl space-y-4 my-auto">
            <div class="flex items-center justify-between">
                <h3 class="text-lg font-black text-white">CGU & Politique de Confidentialité</h3>
                <button type="button" onclick="closeLegalModal()" class="w-8 h-8 rounded-xl bg-carbon-800 text-zinc-300 font-bold">✕</button>
            </div>
            <div class="space-y-3 text-xs text-zinc-300 leading-relaxed max-h-80 overflow-y-auto pr-1">
                <p><strong class="text-white">1. Sécurité & Responsabilité :</strong> L'utilisateur s'engage à respecter strictement le Code de la route sur voie ouverte. Les fonctions de chronométrage sont destinées uniquement aux circuits fermés et épreuves encadrées.</p>
                <p><strong class="text-white">2. Protection des données personnelles :</strong> Vos identifiants, votre adresse email, votre position GPS en temps réel et vos trajets privés ne sont jamais revendus ni divulgués à des tiers. Vos données sont stockées localement sur votre appareil.</p>
                <p><strong class="text-white">3. Contrôle de visibilité :</strong> Vous choisissez à chaque publication si votre contenu est visible uniquement par vos amis validés ou par la communauté. Les zones populaires sont anonymisées sans trace GPS individuelle.</p>
            </div>
            <button type="button" onclick="closeLegalModal()" class="w-full py-2.5 rounded-2xl bg-cyan-500 text-zinc-950 font-extrabold text-xs">
                Fermer et revenir
            </button>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- 11. CONTENEUR NOTIFICATIONS TOAST                                     -->
    <!-- ===================================================================== -->
    <div id="toast-container" class="fixed top-20 right-3 left-3 sm:left-auto sm:w-80 z-[120] space-y-2 pointer-events-none"></div>

    <!-- ===================================================================== -->
    <!-- SCRIPT APPLICATIF COMPLET                                             -->
    <!-- ===================================================================== -->
    <script>
        // =====================================================================
        // UTILITAIRES GLOBAUX IMMÉDIATS (EXPORT / COPIE / TOASTS)
        // =====================================================================
        function showToast(message, type = 'info') {
            const container = document.getElementById('toast-container');
            if (!container) return;
            const colors = {
                success: 'bg-emerald-950/95 border-emerald-500/60 text-emerald-200',
                warning: 'bg-amber-950/95 border-amber-500/60 text-amber-200',
                error: 'bg-red-950/95 border-red-500/60 text-red-200',
                info: 'bg-carbon-900/95 border-cyan-500/60 text-cyan-200'
            };
            const el = document.createElement('div');
            el.className = `pointer-events-auto px-3.5 py-2.5 rounded-2xl border shadow-xl text-xs font-semibold transition-all duration-300 ${colors[type] || colors.info}`;
            el.textContent = message;
            container.appendChild(el);
            setTimeout(() => {
                el.style.opacity = '0';
                setTimeout(() => el.remove(), 300);
            }, 3400);
        }

        window.downloadStandaloneHtmlFile = function () {
            try {
                const htmlContent = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
                const blob = new Blob([htmlContent], { type: 'text/html;charset=utf-8' });
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = 'index.html';
                document.body.appendChild(a);
                a.click();
                document.body.removeChild(a);
                setTimeout(() => URL.revokeObjectURL(url), 1000);
                showToast('Fichier index.html téléchargé !', 'success');
            } catch (e) {
                showToast('Utilisez « Copier le code complet » si le téléchargement est bloqué.', 'warning');
            }
        };

        window.copyFullAppSourceCode = function () {
            try {
                const htmlContent = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
                const ta = document.createElement('textarea');
                ta.value = htmlContent;
                document.body.appendChild(ta);
                ta.select();
                document.execCommand('copy');
                document.body.removeChild(ta);
                showToast('Code complet copié ! Prêt à coller dans CodePen.', 'success');
                return true;
            } catch (e) {
                showToast('Impossible de copier automatiquement.', 'error');
                return false;
            }
        };

        window.copyCodeAndOpenCodePen = function () {
            window.copyFullAppSourceCode();
            window.open('https://codepen.io/pen/', '_blank');
        };

        // =====================================================================
        // ÉTAT GLOBAL & BASE DE DONNÉES LOCALE PERSISTANTE
        // =====================================================================
        const STORAGE_KEY = 'apextrack_pro_v3_db';

        let db = {
            safetyAccepted: false,
            currentUser: null,
            users: [],
            tracks: [],
            runs: [],
            posts: [],
            notifications: [],
            notifPrefs: { records: true, tracks: true, posts: true, proximity: true },
            chats: {}
        };

        // Références Cartes Leaflet
        let gpsMap = null;
        let gpsBasemapLayer = null;
        let gpsUserMarker = null;
        let gpsAccuracyCircle = null;
        let gpsDestMarker = null;
        let gpsRoutePolyline = null;
        let gpsCameraMode = 'waze';
        let gpsVoiceEnabled = true;
        let gpsWatchId = null;
        let gpsSimTimer = null;
        let gpsCurrentPos = { lat: 44.9334, lng: 4.8924 }; // Valence / Saint-Péray
        let gpsDestination = null;
        let gpsRoutePoints = [];

        let liveMap = null;
        let liveBasemapLayer = null;
        let liveTrackPolyline = null;
        let liveMarkersGroup = null;

        let analysisMap = null;
        let analysisBasemapLayer = null;
        let analysisSegmentsGroup = null;
        let analysisHoverMarker = null;

        let zonesMap = null;

        // États Chrono & Capture
        let chronoInterval = null;
        let chronoRunning = false;
        let chronoStartTime = 0;
        let chronoPoints = [];
        let selectedTrackId = null;

        let captureRunning = false;
        let captureInterval = null;
        let captureDraftPoints = [];
        let mapClickDrawMode = false;

        let pendingVehiclePhotoData = null;
        let shareContextType = 'photo'; // 'run' | 'photo'
        let activeAnalyzedRunId = null;
        let feedVisibilityFilter = 'all';

        function seedInitialDatabase() {
            const defaultTracks = [
                {
                    id: 'trk-paul-ricard',
                    name: 'Circuit Paul Ricard (5.8 km)',
                    type: 'Circuit',
                    sectorsCount: 3,
                    distanceKm: 5.84,
                    points: [
                        { lat: 43.2506, lng: 5.7917 }, { lat: 43.2528, lng: 5.7995 },
                        { lat: 43.2542, lng: 5.8031 }, { lat: 43.2512, lng: 5.8045 },
                        { lat: 43.2485, lng: 5.7982 }, { lat: 43.2471, lng: 5.7924 },
                        { lat: 43.2491, lng: 5.7885 }, { lat: 43.2506, lng: 5.7917 }
                    ]
                },
                {
                    id: 'trk-turini',
                    name: 'Spéciale Col du Turini (ES1)',
                    type: 'Rallye',
                    sectorsCount: 3,
                    distanceKm: 7.42,
                    points: [
                        { lat: 43.9620, lng: 7.3750 }, { lat: 43.9665, lng: 7.3812 },
                        { lat: 43.9702, lng: 7.3788 }, { lat: 43.9741, lng: 7.3865 },
                        { lat: 43.9772, lng: 7.3917 }, { lat: 43.9815, lng: 7.3960 }
                    ]
                },
                {
                    id: 'trk-ardeche',
                    name: 'Spéciale Saint-Agrève — Lalouvesc',
                    type: 'Rallye',
                    sectorsCount: 4,
                    distanceKm: 9.15,
                    points: [
                        { lat: 45.0114, lng: 4.3961 }, { lat: 45.0220, lng: 4.4120 },
                        { lat: 45.0355, lng: 4.4280 }, { lat: 45.0490, lng: 4.4495 },
                        { lat: 45.0630, lng: 4.4690 }
                    ]
                }
            ];

            const samplePoints = generateRealisticTelemetryPoints(defaultTracks[1].points, 128450);
            const sampleRun = {
                id: 'run-demo-1',
                userId: 'user-demo',
                userPseudo: 'Maxime_GT3',
                carName: 'Alpine A110 S Track',
                trackId: 'trk-turini',
                trackName: 'Spéciale Col du Turini (ES1)',
                totalMs: 128450,
                maxSpeed: 164,
                avgSpeed: 98,
                distanceKm: 7.42,
                sectorsMs: [41200, 44800, 42450],
                points: samplePoints,
                createdAt: 'Aujourd’hui, 09:15'
            };

            const demoUser = {
                id: 'user-demo',
                pseudo: 'Maxime_GT3',
                email: 'pilote@apextrack.fr',
                password: 'demo',
                code: 'APEX-7492',
                style: 'Trackday & Grip',
                bio: 'Adepte de trajectoires propres, freinages dégressifs et spéciales asphalte.',
                avatarStyle: 'helmet',
                avatarAccent: '#00e5ff',
                avatarPhoto: null,
                activeCarId: 'car-1',
                cars: [
                    {
                        id: 'car-1',
                        name: 'Alpine A110 S',
                        year: '2023 • Trackday',
                        hp: 300,
                        torque: 340,
                        weight: 1114,
                        zero100: '4.2s',
                        drivetrain: 'Propulsion • Michelin Cup 2',
                        mods: ['Combinés filetés Öhlins R&T', 'Plaquettes Pagid RSL29', 'Géométrie piste -2.4°'],
                        photo: 'https://placehold.co/640x360/12151d/00e5ff?text=Alpine+A110+S+Track'
                    },
                    {
                        id: 'car-2',
                        name: 'GR Yaris Circuit Pack',
                        year: '2022 • Rallye Asphalte',
                        hp: 295,
                        torque: 410,
                        weight: 1280,
                        zero100: '4.8s',
                        drivetrain: '4x4 Torsen • Advan A052',
                        mods: ['Échappement Titane', 'Admission Eventuri', 'Durites aviation + RBF660'],
                        photo: 'https://placehold.co/640x360/12151d/ff2e3b?text=Toyota+GR+Yaris+Rallye'
                    }
                ],
                friends: [
                    { id: 'fr-lucas', pseudo: 'Lucas_RS', email: 'lucas@rallye.fr', code: 'APEX-3104', car: 'Mégane 4 RS Trophy-R', avatarStyle: 'manga', avatarAccent: '#ff2e3b' },
                    { id: 'fr-chloe', pseudo: 'Chloé_Apex', email: 'chloe@track.fr', code: 'APEX-8821', car: 'Porsche 718 Cayman GT4', avatarStyle: 'realistic', avatarAccent: '#00e676' }
                ]
            };

            db.users = [demoUser];
            db.currentUser = demoUser;
            db.tracks = defaultTracks;
            db.runs = [sampleRun];
            db.posts = [
                {
                    id: 'post-1',
                    authorId: 'fr-lucas',
                    authorPseudo: 'Lucas_RS',
                    authorAvatarStyle: 'manga',
                    authorAccent: '#ff2e3b',
                    visibility: 'friends',
                    type: 'record',
                    carName: 'Mégane 4 RS Trophy-R',
                    trackName: 'Spéciale Col du Turini (ES1)',
                    chronoText: '02:06.840',
                    caption: 'Nouveau setup de géométrie validé dans les épingles, la motricité en sortie est folle !',
                    photo: 'https://placehold.co/720x400/12151d/ff7a00?text=Megane+RS+Trophy-R+•+02:06.840',
                    likes: 14,
                    liked: false,
                    timeAgo: 'Il y a 22 min'
                },
                {
                    id: 'post-2',
                    authorId: 'fr-chloe',
                    authorPseudo: 'Chloé_Apex',
                    authorAvatarStyle: 'realistic',
                    authorAccent: '#00e676',
                    visibility: 'world',
                    type: 'garage',
                    carName: 'Porsche 718 Cayman GT4',
                    trackName: 'Nouveau projet au Garage',
                    chronoText: '420 ch • 1420 kg',
                    caption: 'Montage des semi-slicks terminé avant la sortie circuit de dimanche matin.',
                    photo: 'https://placehold.co/720x400/12151d/00e676?text=Porsche+718+Cayman+GT4',
                    likes: 31,
                    liked: true,
                    timeAgo: 'Il y a 2 h'
                }
            ];

            db.notifications = [
                {
                    id: 'notif-1',
                    category: 'records',
                    read: false,
                    title: 'Lucas_RS a battu votre chrono !',
                    body: '02:06.840 sur Spéciale Col du Turini (-1.61s). Cliquez pour voir le classement.',
                    targetTab: 'paddock',
                    targetSub: 'leaderboard',
                    time: 'Il y a 22 min'
                },
                {
                    id: 'notif-2',
                    category: 'posts',
                    read: false,
                    title: 'Nouvelle photo de Chloé_Apex',
                    body: 'A publié sa Porsche 718 Cayman GT4 dans le Paddock.',
                    targetTab: 'paddock',
                    targetSub: 'feed',
                    time: 'Il y a 2 h'
                },
                {
                    id: 'notif-3',
                    category: 'tracks',
                    read: true,
                    title: 'Lucas_RS a ajouté un tracé',
                    body: 'Spéciale Saint-Agrève — Lalouvesc (4 portions).',
                    targetTab: 'telemetry',
                    targetSub: 'chrono',
                    time: 'Hier'
                }
            ];

            db.chats = {
                'fr-lucas': [
                    { sender: 'them', text: 'Salut ! Tu viens rouler dimanche matin sur le circuit ?', time: '09:10' },
                    { sender: 'me', text: 'Yes, je viens de monter les plaquettes Pagid sur l’Alpine !', time: '09:14' }
                ],
                'fr-chloe': [
                    { sender: 'them', text: 'Regarde la télémétrie du virage 3, on passe 8 km/h plus fort en trajectoire tardive.', time: 'Hier' }
                ]
            };
        }

        function restoreDatabase() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (!raw) {
                    seedInitialDatabase();
                    persistDatabase();
                    return;
                }
                const parsed = JSON.parse(raw);
                if (!parsed || !Array.isArray(parsed.tracks) || parsed.tracks.length === 0) {
                    seedInitialDatabase();
                    persistDatabase();
                    return;
                }
                db = { ...db, ...parsed };
            } catch (e) {
                seedInitialDatabase();
                persistDatabase();
            }
        }

        function persistDatabase() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(db));
            } catch (e) {
                // Ignorer si quota plein
            }
        }

        // =====================================================================
        // SÉCURITÉ ROUTIÈRE, MENTIONS LÉGALES & RESET
        // =====================================================================
        function syncSafetyButtonState() {
            const cb = document.getElementById('safety-agree-checkbox');
            const btn = document.getElementById('enter-app-btn');
            if (!cb || !btn) return;
            if (cb.checked) {
                btn.disabled = false;
                btn.className = 'flex-1 py-3.5 px-5 rounded-2xl bg-gradient-to-r from-emerald-500 to-cyan-500 hover:opacity-95 text-zinc-950 font-extrabold text-sm tracking-wide shadow-lg shadow-emerald-500/25 transition cursor-pointer';
            } else {
                btn.disabled = true;
                btn.className = 'flex-1 py-3.5 px-5 rounded-2xl bg-zinc-800 text-zinc-500 font-extrabold text-sm tracking-wide transition cursor-not-allowed';
            }
        }

        function enterApexTrackApp() {
            const cb = document.getElementById('safety-agree-checkbox');
            if (cb && !cb.checked) {
                showToast('Veuillez cocher l’engagement de sécurité routière.', 'warning');
                return;
            }
            db.safetyAccepted = true;
            persistDatabase();
            const gate = document.getElementById('safety-gate-modal');
            if (gate) gate.classList.add('hidden');

            if (!db.currentUser) {
                document.getElementById('auth-modal').classList.remove('hidden');
            } else {
                bootstrapAuthenticatedApp();
            }
        }

        function dismissSafetyBanner() {
            const banner = document.getElementById('safety-top-banner');
            const pill = document.getElementById('reopen-safety-pill');
            if (banner) banner.classList.add('hidden');
            if (pill) pill.classList.remove('hidden');
            showToast('Rappel sécurité masqué. Respectez toujours le Code de la route.', 'info');
        }

        function showSafetyBanner() {
            const banner = document.getElementById('safety-top-banner');
            const pill = document.getElementById('reopen-safety-pill');
            if (banner) banner.classList.remove('hidden');
            if (pill) pill.classList.add('hidden');
        }

        function openLegalModal() {
            document.getElementById('legal-modal').classList.remove('hidden');
        }

        function closeLegalModal() {
            document.getElementById('legal-modal').classList.add('hidden');
        }

        function resetAllDataCleanly() {
            localStorage.removeItem(STORAGE_KEY);
            seedInitialDatabase();
            persistDatabase();
            const cb = document.getElementById('safety-agree-checkbox');
            if (cb) cb.checked = true;
            syncSafetyButtonState();
            showToast('Cache réinitialisé proprement !', 'success');
        }

        // =====================================================================
        // AUTHENTIFICATION EMAIL & DÉMO 1 CLIC
        // =====================================================================
        function switchAuthTab(mode) {
            const loginForm = document.getElementById('login-form');
            const regForm = document.getElementById('register-form');
            const tabLogin = document.getElementById('auth-tab-login');
            const tabReg = document.getElementById('auth-tab-register');
            if (mode === 'login') {
                loginForm.classList.remove('hidden');
                regForm.classList.add('hidden');
                tabLogin.className = 'py-2 rounded-xl bg-carbon-800 text-white text-xs font-extrabold transition';
                tabReg.className = 'py-2 rounded-xl text-zinc-400 hover:text-white text-xs font-bold transition';
            } else {
                loginForm.classList.add('hidden');
                regForm.classList.remove('hidden');
                tabReg.className = 'py-2 rounded-xl bg-carbon-800 text-white text-xs font-extrabold transition';
                tabLogin.className = 'py-2 rounded-xl text-zinc-400 hover:text-white text-xs font-bold transition';
            }
        }

        function handleEmailLogin(e) {
            e.preventDefault();
            const email = document.getElementById('login-email').value.trim().toLowerCase();
            const pass = document.getElementById('login-password').value;
            let user = db.users.find(u => u.email.toLowerCase() === email);
            if (!user) {
                // Création automatique fluide si compte inconnu en local
                user = createNewPilotAccount(email.split('@')[0], email, pass);
            }
            db.currentUser = user;
            persistDatabase();
            document.getElementById('auth-modal').classList.add('hidden');
            bootstrapAuthenticatedApp();
            showToast(`Bienvenue ${user.pseudo} !`, 'success');
        }

        function handleEmailRegister(e) {
            e.preventDefault();
            const pseudo = document.getElementById('reg-pseudo').value.trim();
            const email = document.getElementById('reg-email').value.trim().toLowerCase();
            const pass = document.getElementById('reg-password').value;
            const user = createNewPilotAccount(pseudo, email, pass);
            db.currentUser = user;
            persistDatabase();
            document.getElementById('auth-modal').classList.add('hidden');
            bootstrapAuthenticatedApp();
            showToast(`Compte pilote ${user.pseudo} créé !`, 'success');
        }

        function createNewPilotAccount(pseudo, email, password) {
            const newUser = {
                id: 'user-' + Date.now(),
                pseudo: pseudo || 'Pilote_Apex',
                email,
                password,
                code: 'APEX-' + Math.floor(1000 + Math.random() * 9000),
                style: 'Trackday & Grip',
                bio: 'Nouveau pilote sur ApexTrack Pro.',
                avatarStyle: 'helmet',
                avatarAccent: '#00e5ff',
                avatarPhoto: null,
                activeCarId: null,
                cars: [],
                friends: [
                    { id: 'fr-lucas', pseudo: 'Lucas_RS', email: 'lucas@rallye.fr', code: 'APEX-3104', car: 'Mégane 4 RS Trophy-R', avatarStyle: 'manga', avatarAccent: '#ff2e3b' }
                ]
            };
            db.users.push(newUser);
            return newUser;
        }

        function loginWithDemoAccount() {
            if (!db.users.length) seedInitialDatabase();
            db.currentUser = db.users[0];
            persistDatabase();
            document.getElementById('auth-modal').classList.add('hidden');
            bootstrapAuthenticatedApp();
            showToast('Mode Démo activé : GPS, Garage et Amis prêts !', 'success');
        }

        function logoutCurrentUser() {
            db.currentUser = null;
            persistDatabase();
            document.getElementById('auth-modal').classList.remove('hidden');
        }

        // =====================================================================
        // INITIALISATION POST-CONNEXION & NAVIGATION ONGLETS
        // =====================================================================
        function bootstrapAuthenticatedApp() {
            refreshHeaderAndProfileUi();
            renderGarage();
            populateTrackSelectors();
            renderPaddockPosts();
            renderLeaderboard();
            renderFriendsList();
            renderNotificationsList();

            setTimeout(() => {
                initAllLeafletMaps();
                switchMainTab('gps');
            }, 80);
        }

        function switchMainTab(tabName) {
            const tabs = ['gps', 'telemetry', 'analysis', 'garage', 'paddock', 'friends', 'profile'];
            tabs.forEach(t => {
                const sec = document.getElementById('view-' + t);
                if (sec) sec.classList.toggle('hidden', t !== tabName);
                const btn = document.getElementById('nav-btn-' + t);
                if (btn) {
                    if (t === tabName) {
                        btn.className = 'flex flex-col items-center justify-center py-1.5 rounded-xl bg-cyan-500/15 text-cyan-300 font-extrabold transition';
                    } else {
                        btn.className = 'flex flex-col items-center justify-center py-1.5 rounded-xl text-zinc-400 hover:text-white font-bold transition';
                    }
                }
            });

            // Rafraîchissement des tailles de cartes Leaflet lorsqu'elles deviennent visibles
            setTimeout(() => {
                if (tabName === 'gps' && gpsMap) gpsMap.invalidateSize();
                if (tabName === 'telemetry' && liveMap) {
                    liveMap.invalidateSize();
                    drawSelectedTrackOnLiveMap();
                }
                if (tabName === 'analysis' && analysisMap) {
                    analysisMap.invalidateSize();
                    if (db.runs.length > 0) {
                        loadRunIntoAnalysis(activeAnalyzedRunId || db.runs[0].id);
                    }
                }
                if (tabName === 'paddock') {
                    initZonesMapIfNeeded();
                    if (zonesMap) zonesMap.invalidateSize();
                }
            }, 60);
        }

        // =====================================================================
        // CARTOGRAPHIE GOOGLE MAPS / SATELLITE / WAZE ZOOM & GÉOLOCALISATION
        // =====================================================================
        function createBasemapTileLayer(style) {
            if (style === 'hybrid') {
                return L.tileLayer('https://mt1.google.com/vt/lyrs=y&x={x}&y={y}&z={z}', {
                    maxZoom: 20,
                    attribution: 'Google Satellite Hybride'
                });
            }
            if (style === 'roadmap') {
                return L.tileLayer('https://mt1.google.com/vt/lyrs=m&x={x}&y={y}&z={z}', {
                    maxZoom: 20,
                    attribution: 'Google Maps'
                });
            }
            return L.tileLayer('https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png', {
                maxZoom: 20,
                attribution: 'ApexTrack Dark'
            });
        }

        function initAllLeafletMaps() {
            if (!gpsMap && document.getElementById('gps-map-canvas')) {
                gpsMap = L.map('gps-map-canvas', { zoomControl: false }).setView([gpsCurrentPos.lat, gpsCurrentPos.lng], 17);
                gpsBasemapLayer = createBasemapTileLayer('roadmap').addTo(gpsMap);

                const carIcon = L.divIcon({
                    className: '',
                    html: '<div style="width:26px;height:26px;border-radius:999px;background:#00e5ff;border:3px solid #090a0d;box-shadow:0 0 16px #00e5ff;display:flex;align-items:center;justify-content:center;font-size:13px;">▲</div>',
                    iconSize: [26, 26],
                    iconAnchor: [13, 13]
                });
                gpsUserMarker = L.marker([gpsCurrentPos.lat, gpsCurrentPos.lng], { icon: carIcon }).addTo(gpsMap);
                gpsAccuracyCircle = L.circle([gpsCurrentPos.lat, gpsCurrentPos.lng], {
                    radius: 18,
                    color: '#00e5ff',
                    fillColor: '#00e5ff',
                    fillOpacity: 0.12,
                    weight: 1
                }).addTo(gpsMap);
            }

            if (!liveMap && document.getElementById('live-telemetry-map')) {
                liveMap = L.map('live-telemetry-map', { zoomControl: false }).setView([43.9702, 7.3788], 14);
                liveBasemapLayer = createBasemapTileLayer('hybrid').addTo(liveMap);
                liveMarkersGroup = L.layerGroup().addTo(liveMap);
                liveMap.on('click', function (e) {
                    if (!mapClickDrawMode) return;
                    captureDraftPoints.push({ lat: e.latlng.lat, lng: e.latlng.lng });
                    updateCaptureDraftVisuals();
                });
            }

            if (!analysisMap && document.getElementById('analysis-map-canvas')) {
                analysisMap = L.map('analysis-map-canvas', { zoomControl: false }).setView([43.9702, 7.3788], 14);
                analysisBasemapLayer = createBasemapTileLayer('hybrid').addTo(analysisMap);
                analysisSegmentsGroup = L.layerGroup().addTo(analysisMap);
            }
        }

        function setMapBasemap(target, style) {
            if (target === 'gps' && gpsMap) {
                if (gpsBasemapLayer) gpsMap.removeLayer(gpsBasemapLayer);
                gpsBasemapLayer = createBasemapTileLayer(style).addTo(gpsMap);
                ['roadmap', 'hybrid', 'dark'].forEach(s => {
                    const btn = document.getElementById('gps-layer-' + s);
                    if (btn) {
                        btn.className = s === style
                            ? 'px-2.5 py-1 rounded-lg bg-cyan-500 text-zinc-950 font-extrabold transition'
                            : 'px-2.5 py-1 rounded-lg text-zinc-300 hover:text-white font-bold transition';
                    }
                });
            } else if (target === 'live' && liveMap) {
                if (liveBasemapLayer) liveMap.removeLayer(liveBasemapLayer);
                liveBasemapLayer = createBasemapTileLayer(style).addTo(liveMap);
            } else if (target === 'analysis' && analysisMap) {
                if (analysisBasemapLayer) analysisMap.removeLayer(analysisBasemapLayer);
                analysisBasemapLayer = createBasemapTileLayer(style).addTo(analysisMap);
            }
        }

        function setGpsCameraMode(mode) {
            gpsCameraMode = mode;
            ['waze', 'follow', 'overview'].forEach(m => {
                const btn = document.getElementById('cam-mode-' + m);
                if (btn) {
                    btn.className = m === mode
                        ? 'px-2.5 py-1 rounded-lg bg-amber-400 text-zinc-950 font-extrabold transition'
                        : 'px-2.5 py-1 rounded-lg text-zinc-300 hover:text-white font-bold transition';
                }
            });
            if (!gpsMap) return;
            if (mode === 'waze') {
                gpsMap.setView([gpsCurrentPos.lat, gpsCurrentPos.lng], 17);
            } else if (mode === 'follow') {
                gpsMap.setView([gpsCurrentPos.lat, gpsCurrentPos.lng], 15);
            } else if (mode === 'overview' && gpsRoutePolyline) {
                gpsMap.fitBounds(gpsRoutePolyline.getBounds(), { padding: [35, 35] });
            }
        }

        function adjustGpsZoom(delta) {
            if (!gpsMap) return;
            gpsMap.setZoom(gpsMap.getZoom() + delta);
        }

        function recenterGpsMap() {
            if (!gpsMap) return;
            const z = gpsCameraMode === 'waze' ? 17 : 15;
            gpsMap.setView([gpsCurrentPos.lat, gpsCurrentPos.lng], z);
        }

        function requestRealPhoneGeolocation() {
            const statusEl = document.getElementById('gps-signal-status');
            if (!('geolocation' in navigator)) {
                showToast('Géolocalisation non supportée par ce navigateur.', 'error');
                return;
            }
            if (statusEl) statusEl.textContent = 'Recherche satellites GPS...';
            if (gpsWatchId !== null) navigator.geolocation.clearWatch(gpsWatchId);

            gpsWatchId = navigator.geolocation.watchPosition(
                (pos) => {
                    gpsCurrentPos = { lat: pos.coords.latitude, lng: pos.coords.longitude };
                    const speedKmh = pos.coords.speed ? Math.round(pos.coords.speed * 3.6) : 0;
                    const acc = pos.coords.accuracy ? Math.round(pos.coords.accuracy) : 8;

                    if (statusEl) statusEl.textContent = 'GPS Téléphone Actif';
                    document.getElementById('gps-live-speed').textContent = speedKmh;
                    document.getElementById('gps-accuracy-val').textContent = `± ${acc} m`;

                    if (gpsUserMarker) gpsUserMarker.setLatLng([gpsCurrentPos.lat, gpsCurrentPos.lng]);
                    if (gpsAccuracyCircle) {
                        gpsAccuracyCircle.setLatLng([gpsCurrentPos.lat, gpsCurrentPos.lng]);
                        gpsAccuracyCircle.setRadius(acc);
                    }
                    if (gpsMap && gpsCameraMode !== 'overview') {
                        gpsMap.panTo([gpsCurrentPos.lat, gpsCurrentPos.lng]);
                    }
                    if (gpsDestination && gpsRoutePoints.length === 0) {
                        computeRoadRouteToDestination(gpsDestination);
                    }
                },
                (err) => {
                    if (statusEl) statusEl.textContent = 'GPS bloqué (vérifiez HTTPS / Safari)';
                    showToast('Autorisez la position dans Réglages > Safari > Position (ou ouvrez via HTTPS).', 'warning');
                },
                { enableHighAccuracy: true, maximumAge: 1000, timeout: 10000 }
            );
            showToast('Connexion au GPS du téléphone demandée...', 'info');
        }

        let searchDebounceTimer = null;
        function handleGpsSearchInput(query) {
            clearTimeout(searchDebounceTimer);
            const box = document.getElementById('gps-search-results');
            if (!query || query.trim().length < 2) {
                box.classList.add('hidden');
                return;
            }
            searchDebounceTimer = setTimeout(async () => {
                const q = query.trim();
                const localMatches = db.tracks
                    .filter(t => t.name.toLowerCase().includes(q.toLowerCase()))
                    .map(t => ({ label: '🏁 ' + t.name, lat: t.points[0].lat, lng: t.points[0].lng }));

                let remoteMatches = [];
                try {
                    const resp = await fetch(`https://photon.komoot.io/api/?q=${encodeURIComponent(q)}&limit=5&lang=fr`);
                    const data = await resp.json();
                    if (data && Array.isArray(data.features)) {
                        remoteMatches = data.features.map(f => {
                            const p = f.properties || {};
                            const label = [p.name, p.street, p.city || p.county, p.country].filter(Boolean).join(', ');
                            return {
                                label: '📍 ' + (label || q),
                                lat: f.geometry.coordinates[1],
                                lng: f.geometry.coordinates[0]
                            };
                        });
                    }
                } catch (e) {
                    // Fallback silencieux si hors-ligne
                }

                const combined = [...localMatches, ...remoteMatches];
                if (!combined.length) {
                    box.innerHTML = `<div class="p-3 text-xs text-zinc-400">Aucun résultat trouvé pour « ${q} »</div>`;
                } else {
                    box.innerHTML = combined.map(item => `
                        <button type="button" onclick="selectPresetDestination('${item.label.replace(/'/g, "\\'")}', ${item.lat}, ${item.lng})" class="w-full text-left px-3.5 py-2.5 hover:bg-carbon-800 border-b border-zinc-800/70 text-xs text-zinc-200 font-medium transition">
                            ${item.label}
                        </button>
                    `).join('');
                }
                box.classList.remove('hidden');
            }, 300);
        }

        function clearGpsSearch() {
            document.getElementById('gps-search-input').value = '';
            document.getElementById('gps-search-results').classList.add('hidden');
        }

        function selectPresetDestination(name, lat, lng) {
            document.getElementById('gps-search-input').value = name;
            document.getElementById('gps-search-results').classList.add('hidden');
            gpsDestination = { name, lat, lng };
            computeRoadRouteToDestination(gpsDestination);
        }

        async function computeRoadRouteToDestination(dest) {
            if (!gpsMap || !dest) return;
            if (gpsDestMarker) gpsMap.removeLayer(gpsDestMarker);
            gpsDestMarker = L.marker([dest.lat, dest.lng]).addTo(gpsMap).bindPopup(dest.name).openPopup();

            let coords = [
                [gpsCurrentPos.lat, gpsCurrentPos.lng],
                [(gpsCurrentPos.lat + dest.lat) / 2 + 0.01, (gpsCurrentPos.lng + dest.lng) / 2 - 0.01],
                [dest.lat, dest.lng]
            ];
            let distKm = haversineKm(gpsCurrentPos, dest).toFixed(1);
            let durationMin = Math.max(2, Math.round(distKm * 1.1));
            let firstStepText = `Direction ${dest.name}`;

            try {
                const url = `https://router.project-osrm.org/route/v1/driving/${gpsCurrentPos.lng},${gpsCurrentPos.lat};${dest.lng},${dest.lat}?overview=full&geometries=geojson&steps=true`;
                const res = await fetch(url);
                const data = await res.json();
                if (data.routes && data.routes.length > 0) {
                    const r = data.routes[0];
                    coords = r.geometry.coordinates.map(c => [c[1], c[0]]);
                    distKm = (r.distance / 1000).toFixed(1);
                    durationMin = Math.max(1, Math.round(r.duration / 60));
                    if (r.legs && r.legs[0] && r.legs[0].steps && r.legs[0].steps[0]) {
                        firstStepText = r.legs[0].steps[0].name ? `Prendre ${r.legs[0].steps[0].name}` : firstStepText;
                    }
                }
            } catch (e) {
                // Fallback direct si hors-ligne
            }

            gpsRoutePoints = coords;
            if (gpsRoutePolyline) gpsMap.removeLayer(gpsRoutePolyline);
            gpsRoutePolyline = L.polyline(coords, {
                color: '#00e5ff',
                weight: 6,
                opacity: 0.9
            }).addTo(gpsMap);

            const banner = document.getElementById('gps-turn-banner');
            banner.classList.remove('hidden');
            document.getElementById('gps-turn-instruction').textContent = firstStepText;
            document.getElementById('gps-turn-distance').textContent = `Dans 300 m • Vue rapprochée`;
            const etaDate = new Date(Date.now() + durationMin * 60000);
            const etaStr = etaDate.toTimeString().slice(0, 5);
            document.getElementById('gps-route-eta').textContent = `Distance : ${distKm} km • ${durationMin} min • Arrivée ${etaStr}`;

            if (gpsCameraMode === 'overview') {
                gpsMap.fitBounds(gpsRoutePolyline.getBounds(), { padding: [35, 35] });
            } else {
                setGpsCameraMode('waze');
            }
            speakGpsInstruction(`Itinéraire calculé vers ${dest.name}. Distance ${distKm} kilomètres.`);
        }

        function toggleGpsVoice() {
            gpsVoiceEnabled = !gpsVoiceEnabled;
            const btn = document.getElementById('gps-voice-toggle');
            btn.textContent = gpsVoiceEnabled ? '🔊 Voix ON' : '🔇 Voix OFF';
        }

        function speakGpsInstruction(text) {
            if (!gpsVoiceEnabled || !('speechSynthesis' in window)) return;
            try {
                window.speechSynthesis.cancel();
                const u = new SpeechSynthesisUtterance(text);
                u.lang = 'fr-FR';
                u.rate = 1.05;
                window.speechSynthesis.speak(u);
            } catch (e) {}
        }

        function stopGpsNavigation() {
            if (gpsSimTimer) {
                clearInterval(gpsSimTimer);
                gpsSimTimer = null;
            }
            document.getElementById('btn-sim-road-nav').textContent = '▶ Simuler le guidage GPS';
            document.getElementById('gps-turn-banner').classList.add('hidden');
            if (gpsRoutePolyline && gpsMap) {
                gpsMap.removeLayer(gpsRoutePolyline);
                gpsRoutePolyline = null;
            }
            if (gpsDestMarker && gpsMap) {
                gpsMap.removeLayer(gpsDestMarker);
                gpsDestMarker = null;
            }
            gpsDestination = null;
            gpsRoutePoints = [];
        }

        function toggleRoadNavigationSimulation() {
            const btn = document.getElementById('btn-sim-road-nav');
            if (gpsSimTimer) {
                clearInterval(gpsSimTimer);
                gpsSimTimer = null;
                btn.textContent = '▶ Simuler le guidage GPS';
                document.getElementById('gps-live-speed').textContent = '0';
                return;
            }
            if (!gpsRoutePoints.length) {
                selectPresetDestination('Spéciale Saint-Agrève — Lalouvesc', 45.0114, 4.3961);
            }
            let idx = 0;
            btn.textContent = '⏹ Arrêter simulation GPS';
            setGpsCameraMode('waze');
            gpsSimTimer = setInterval(() => {
                if (!gpsRoutePoints.length) return;
                idx = (idx + 1) % gpsRoutePoints.length;
                const pt = gpsRoutePoints[idx];
                gpsCurrentPos = { lat: pt[0], lng: pt[1] };
                if (gpsUserMarker) gpsUserMarker.setLatLng(pt);
                if (gpsAccuracyCircle) gpsAccuracyCircle.setLatLng(pt);
                if (gpsMap && gpsCameraMode !== 'overview') gpsMap.panTo(pt);
                const simSpeed = Math.round(52 + Math.sin(idx * 0.4) * 24);
                document.getElementById('gps-live-speed').textContent = simSpeed;
            }, 700);
        }

        function openExternalGoogleMaps() {
            const url = gpsDestination
                ? `https://www.google.com/maps/dir/?api=1&destination=${gpsDestination.lat},${gpsDestination.lng}`
                : `https://www.google.com/maps/@${gpsCurrentPos.lat},${gpsCurrentPos.lng},16z`;
            window.open(url, '_blank');
        }

        // =====================================================================
        // CHRONOMÈTRE & CAPTURE / DÉCOUPE AUTOMATIQUE DE TRACÉS ET PORTIONS
        // =====================================================================
        function switchTelemetrySubMode(sub) {
            const chronoPanel = document.getElementById('telemetry-chrono-panel');
            const capturePanel = document.getElementById('telemetry-capture-panel');
            const btnChrono = document.getElementById('subtab-chrono-btn');
            const btnCapture = document.getElementById('subtab-capture-btn');

            if (sub === 'chrono') {
                chronoPanel.classList.remove('hidden');
                capturePanel.classList.add('hidden');
                btnChrono.className = 'py-2.5 px-3 rounded-xl bg-gradient-to-r from-apex-red to-apex-orange text-white font-extrabold text-xs transition';
                btnCapture.className = 'py-2.5 px-3 rounded-xl text-zinc-400 hover:text-white font-extrabold text-xs transition';
                drawSelectedTrackOnLiveMap();
            } else {
                chronoPanel.classList.add('hidden');
                capturePanel.classList.remove('hidden');
                btnCapture.className = 'py-2.5 px-3 rounded-xl bg-cyan-500 text-zinc-950 font-extrabold text-xs transition';
                btnChrono.className = 'py-2.5 px-3 rounded-xl text-zinc-400 hover:text-white font-extrabold text-xs transition';
                updateCaptureDraftVisuals();
            }
        }

        function populateTrackSelectors() {
            const optionsHtml = db.tracks.map(t => `<option value="${t.id}">${t.name} (${t.sectorsCount} portions)</option>`).join('');
            const sel1 = document.getElementById('telemetry-track-select');
            const sel2 = document.getElementById('leaderboard-track-select');
            if (sel1) sel1.innerHTML = optionsHtml;
            if (sel2) sel2.innerHTML = optionsHtml;
            if (!selectedTrackId && db.tracks.length > 0) selectedTrackId = db.tracks[0].id;

            const runSel = document.getElementById('analysis-run-select');
            if (runSel) {
                runSel.innerHTML = db.runs.map(r => `<option value="${r.id}">${r.trackName} • ${formatChronoMs(r.totalMs)}</option>`).join('');
            }
        }

        function onSelectTelemetryTrack(trackId) {
            selectedTrackId = trackId;
            drawSelectedTrackOnLiveMap();
        }

        function drawSelectedTrackOnLiveMap() {
            if (!liveMap || !liveMarkersGroup) return;
            liveMarkersGroup.clearLayers();
            if (liveTrackPolyline) {
                liveMap.removeLayer(liveTrackPolyline);
                liveTrackPolyline = null;
            }
            const trk = db.tracks.find(t => t.id === selectedTrackId) || db.tracks[0];
            if (!trk || !trk.points.length) return;

            const latlngs = trk.points.map(p => [p.lat, p.lng]);
            liveTrackPolyline = L.polyline(latlngs, { color: '#ff7a00', weight: 5 }).addTo(liveMap);

            // Afficher les découpages de portions S1, S2, S3...
            const step = Math.max(1, Math.floor(latlngs.length / trk.sectorsCount));
            for (let s = 0; s < trk.sectorsCount; s++) {
                const idx = Math.min(latlngs.length - 1, s * step);
                const badge = L.divIcon({
                    className: '',
                    html: `<div style="padding:2px 6px;border-radius:8px;background:#090a0d;border:1px solid #00e5ff;color:#00e5ff;font-size:10px;font-weight:800;">S${s + 1}</div>`
                });
                L.marker(latlngs[idx], { icon: badge }).addTo(liveMarkersGroup);
            }
            liveMap.fitBounds(liveTrackPolyline.getBounds(), { padding: [28, 28] });
        }

        function toggleChronoRecording(isSimulated) {
            if (chronoRunning) return;
            const trk = db.tracks.find(t => t.id === selectedTrackId) || db.tracks[0];
            chronoRunning = true;
            chronoStartTime = performance.now();
            chronoPoints = [];

            document.getElementById('chrono-mode-badge').textContent = isSimulated ? '⚡ SIMULATION TÉLÉMÉTRIE EN COURS' : '📡 ENREGISTREMENT GPS PISTE';
            document.getElementById('btn-stop-chrono').disabled = false;

            const basePts = trk.points;
            let stepIdx = 0;

            chronoInterval = setInterval(() => {
                const elapsed = performance.now() - chronoStartTime;
                document.getElementById('chrono-main-display').textContent = formatChronoMs(elapsed);

                const pA = basePts[stepIdx % basePts.length];
                const pB = basePts[(stepIdx + 1) % basePts.length];
                const frac = (elapsed % 1200) / 1200;
                const lat = pA.lat + (pB.lat - pA.lat) * frac;
                const lng = pA.lng + (pB.lng - pA.lng) * frac;
                const speed = Math.round(95 + Math.sin(elapsed / 900) * 58);

                chronoPoints.push({ lat, lng, speed, t: elapsed });
                if (frac > 0.9) stepIdx++;

                const vmax = Math.max(...chronoPoints.map(p => p.speed));
                const dist = ((elapsed / 1000) * (105 / 3600)).toFixed(2);
                document.getElementById('chrono-speed-val').textContent = `${speed} km/h`;
                document.getElementById('chrono-vmax-val').textContent = `${vmax} km/h`;
                document.getElementById('chrono-dist-val').textContent = `${dist} km`;

                if (elapsed > 3000) document.getElementById('sector-time-1').textContent = formatChronoMs(elapsed * 0.33);
                if (elapsed > 6000) document.getElementById('sector-time-2').textContent = formatChronoMs(elapsed * 0.34);
            }, 100);
        }

        function stopAndSaveChronoRun() {
            if (!chronoRunning) return;
            clearInterval(chronoInterval);
            chronoRunning = false;
            const totalMs = Math.max(12000, Math.round(performance.now() - chronoStartTime));
            document.getElementById('btn-stop-chrono').disabled = true;
            document.getElementById('chrono-mode-badge').textContent = 'SESSION ENREGISTRÉE';

            const trk = db.tracks.find(t => t.id === selectedTrackId) || db.tracks[0];
            const activeCar = getActiveUserCar();
            const fullPoints = generateRealisticTelemetryPoints(trk.points, totalMs);

            const newRun = {
                id: 'run-' + Date.now(),
                userId: db.currentUser.id,
                userPseudo: db.currentUser.pseudo,
                carName: activeCar ? activeCar.name : 'Véhicule Pilote',
                trackId: trk.id,
                trackName: trk.name,
                totalMs,
                maxSpeed: Math.max(...fullPoints.map(p => p.speed)),
                avgSpeed: Math.round(fullPoints.reduce((a, b) => a + b.speed, 0) / fullPoints.length),
                distanceKm: trk.distanceKm,
                sectorsMs: [Math.round(totalMs * 0.32), Math.round(totalMs * 0.35), Math.round(totalMs * 0.33)],
                points: fullPoints,
                createdAt: 'À l’instant'
            };

            db.runs.unshift(newRun);
            persistDatabase();
            populateTrackSelectors();
            activeAnalyzedRunId = newRun.id;
            showToast(`Chrono ${formatChronoMs(totalMs)} enregistré ! Ouverture de l'analyse...`, 'success');
            switchMainTab('analysis');
        }

        // Capture de tracé et découpe automatique de portions
        function toggleTrackCapture(isSim) {
            if (captureRunning) {
                clearInterval(captureInterval);
                captureRunning = false;
                document.getElementById('btn-record-track-gps').textContent = '📡 Capturer avec GPS Téléphone';
                document.getElementById('btn-record-track-sim').textContent = '🛣️ Simuler Reco Sinueuse';
                showToast('Capture mise en pause. Cliquez sur « Découper Portions & Enregistrer ».', 'info');
                return;
            }

            captureRunning = true;
            if (isSim) {
                document.getElementById('btn-record-track-sim').textContent = '⏸ Pause Simulation Reco';
                let step = 0;
                const startLat = gpsCurrentPos.lat;
                const startLng = gpsCurrentPos.lng;
                captureInterval = setInterval(() => {
                    step++;
                    const lat = startLat + step * 0.0014 + Math.sin(step * 0.55) * 0.0018;
                    const lng = startLng + step * 0.0016 + Math.cos(step * 0.45) * 0.0021;
                    captureDraftPoints.push({ lat, lng });
                    updateCaptureDraftVisuals();
                }, 450);
            } else {
                document.getElementById('btn-record-track-gps').textContent = '⏸ Pause GPS Téléphone';
                requestRealPhoneGeolocation();
                captureInterval = setInterval(() => {
                    captureDraftPoints.push({ lat: gpsCurrentPos.lat, lng: gpsCurrentPos.lng });
                    updateCaptureDraftVisuals();
                }, 1000);
            }
        }

        function toggleMapClickDrawing() {
            mapClickDrawMode = !mapClickDrawMode;
            const btn = document.getElementById('btn-map-click-draw');
            btn.className = mapClickDrawMode
                ? 'py-2.5 px-3 rounded-xl bg-amber-400 text-zinc-950 font-extrabold text-xs transition'
                : 'py-2.5 px-3 rounded-xl bg-carbon-850 hover:bg-carbon-800 border border-zinc-700 text-amber-300 font-bold text-xs transition';
            if (mapClickDrawMode) showToast('Cliquez directement sur la carte ci-dessous pour tracer les courbes !', 'info');
        }

        function updateCaptureDraftVisuals() {
            document.getElementById('capture-points-counter').textContent = `${captureDraftPoints.length} pts GPS`;
            if (!liveMap || !liveMarkersGroup) return;
            liveMarkersGroup.clearLayers();
            if (liveTrackPolyline) {
                liveMap.removeLayer(liveTrackPolyline);
                liveTrackPolyline = null;
            }
            if (captureDraftPoints.length > 0) {
                const latlngs = captureDraftPoints.map(p => [p.lat, p.lng]);
                liveTrackPolyline = L.polyline(latlngs, { color: '#00e5ff', weight: 5, dashArray: '6,6' }).addTo(liveMap);
                if (latlngs.length > 1) liveMap.fitBounds(liveTrackPolyline.getBounds(), { padding: [25, 25] });
            }
        }

        function clearCapturedTrackDraft() {
            captureDraftPoints = [];
            updateCaptureDraftVisuals();
        }

        function finalizeCapturedTrackAndSplitPortions() {
            if (captureRunning) {
                clearInterval(captureInterval);
                captureRunning = false;
            }
            if (captureDraftPoints.length < 4) {
                showToast('Enregistrez au moins 4 points GPS (ou utilisez « Simuler Reco Sinueuse »).', 'warning');
                return;
            }
            const nameInput = document.getElementById('new-track-name').value.trim();
            const type = document.getElementById('new-track-type').value;
            const sectorsCount = parseInt(document.getElementById('new-track-sectors-count').value, 10) || 3;

            let totalKm = 0;
            for (let i = 1; i < captureDraftPoints.length; i++) {
                totalKm += haversineKm(captureDraftPoints[i - 1], captureDraftPoints[i]);
            }

            const newTrack = {
                id: 'trk-' + Date.now(),
                name: nameInput || `${type} Perso (${totalKm.toFixed(1)} km)`,
                type,
                sectorsCount,
                distanceKm: Math.max(0.8, Number(totalKm.toFixed(2))),
                points: [...captureDraftPoints]
            };

            db.tracks.unshift(newTrack);
            selectedTrackId = newTrack.id;
            captureDraftPoints = [];
            persistDatabase();
            populateTrackSelectors();
            switchTelemetrySubMode('chrono');
            showToast(`Tracé « ${newTrack.name} » créé et découpé en ${sectorsCount} portions !`, 'success');
        }

        // =====================================================================
        // STUDIO D'ANALYSE DES VIRAGES (APEX) & GRAPHIQUE TÉLÉMÉTRIQUE
        // =====================================================================
        function generateRealisticTelemetryPoints(basePoints, totalMs) {
            const result = [];
            const subdivisions = 8;
            for (let i = 0; i < basePoints.length - 1; i++) {
                const a = basePoints[i];
                const b = basePoints[i + 1];
                for (let s = 0; s < subdivisions; s++) {
                    const t = s / subdivisions;
                    const lat = a.lat + (b.lat - a.lat) * t;
                    const lng = a.lng + (b.lng - a.lng) * t;
                    // Ralentissement réaliste à l'approche des sommets (virages)
                    const cornerFactor = Math.abs(t - 0.5) * 2; // 0 au virage, 1 en ligne droite
                    const speed = Math.round(58 + cornerFactor * 95 + (i % 2) * 14);
                    result.push({ lat, lng, speed });
                }
            }
            return result;
        }

        function loadRunIntoAnalysis(runId) {
            const run = db.runs.find(r => r.id === runId) || db.runs[0];
            if (!run) return;
            activeAnalyzedRunId = run.id;

            // Cartes de synthèse
            const cardsEl = document.getElementById('analysis-summary-cards');
            cardsEl.innerHTML = `
                <div class="bg-carbon-950 border border-zinc-800 rounded-2xl p-3">
                    <div class="text-[10px] text-zinc-500 uppercase">Chrono Total</div>
                    <div class="text-base font-black text-white mt-0.5">${formatChronoMs(run.totalMs)}</div>
                </div>
                <div class="bg-carbon-950 border border-zinc-800 rounded-2xl p-3">
                    <div class="text-[10px] text-zinc-500 uppercase">Vitesse Max</div>
                    <div class="text-base font-black text-amber-400 mt-0.5">${run.maxSpeed} km/h</div>
                </div>
                <div class="bg-carbon-950 border border-zinc-800 rounded-2xl p-3">
                    <div class="text-[10px] text-zinc-500 uppercase">Moyenne</div>
                    <div class="text-base font-black text-cyan-400 mt-0.5">${run.avgSpeed} km/h</div>
                </div>
                <div class="bg-carbon-950 border border-zinc-800 rounded-2xl p-3">
                    <div class="text-[10px] text-zinc-500 uppercase">Véhicule</div>
                    <div class="text-xs font-extrabold text-emerald-400 mt-1 truncate">${run.carName}</div>
                </div>
            `;

            // Détection des virages (minima locaux de vitesse)
            const corners = [];
            for (let i = 2; i < run.points.length - 2; i++) {
                const prev = run.points[i - 1].speed;
                const curr = run.points[i].speed;
                const next = run.points[i + 1].speed;
                if (curr <= prev && curr < next && curr < 115) {
                    corners.push({
                        index: i,
                        num: corners.length + 1,
                        apexSpeed: curr,
                        entrySpeed: Math.min(185, curr + 34),
                        exitSpeed: Math.min(185, curr + 29),
                        lat: run.points[i].lat,
                        lng: run.points[i].lng
                    });
                }
            }

            // Dessin tracé thermique sur carte
            if (analysisMap && analysisSegmentsGroup) {
                analysisSegmentsGroup.clearLayers();
                for (let i = 1; i < run.points.length; i++) {
                    const p1 = run.points[i - 1];
                    const p2 = run.points[i];
                    const color = p2.speed < 80 ? '#ff2e3b' : (p2.speed < 125 ? '#ffc400' : '#00e676');
                    L.polyline([[p1.lat, p1.lng], [p2.lat, p2.lng]], { color, weight: 6 }).addTo(analysisSegmentsGroup);
                }

                corners.forEach(c => {
                    const icon = L.divIcon({
                        className: '',
                        html: `<div style="padding:2px 6px;border-radius:999px;background:#ff2e3b;color:#fff;font-size:10px;font-weight:900;border:2px solid #090a0d;">V${c.num} • ${c.apexSpeed}</div>`
                    });
                    L.marker([c.lat, c.lng], { icon }).addTo(analysisSegmentsGroup);
                });

                const bounds = L.latLngBounds(run.points.map(p => [p.lat, p.lng]));
                analysisMap.fitBounds(bounds, { padding: [25, 25] });
            }

            // Liste détaillée des virages
            const listEl = document.getElementById('analysis-corners-list');
            listEl.innerHTML = corners.slice(0, 6).map(c => `
                <div class="bg-carbon-950 border border-zinc-800 rounded-2xl p-3 flex items-center justify-between text-xs">
                    <div>
                        <span class="px-2 py-0.5 rounded bg-red-500/20 text-red-400 font-black">Virage V${c.num}</span>
                        <div class="text-[11px] text-zinc-400 mt-1">Entrée ${c.entrySpeed} → Sortie ${c.exitSpeed} km/h</div>
                    </div>
                    <div class="text-right font-mono-tabular">
                        <div class="text-base font-black text-white">${c.apexSpeed}</div>
                        <div class="text-[10px] text-cyan-400">km/h Apex</div>
                    </div>
                </div>
            `).join('');

            drawTelemetrySpeedChart(run.points);
        }

        function drawTelemetrySpeedChart(points) {
            const canvas = document.getElementById('telemetry-chart-canvas');
            if (!canvas || !points.length) return;
            const rect = canvas.getBoundingClientRect();
            canvas.width = Math.max(300, rect.width * (window.devicePixelRatio || 1));
            canvas.height = 144 * (window.devicePixelRatio || 1);
            const ctx = canvas.getContext('2d');
            ctx.scale(window.devicePixelRatio || 1, window.devicePixelRatio || 1);

            const w = rect.width || 320;
            const h = 144;
            ctx.clearRect(0, 0, w, h);

            const maxS = Math.max(...points.map(p => p.speed), 160);
            ctx.beginPath();
            points.forEach((p, idx) => {
                const x = (idx / (points.length - 1)) * w;
                const y = h - 16 - ((p.speed / maxS) * (h - 32));
                if (idx === 0) ctx.moveTo(x, y);
                else ctx.lineTo(x, y);
            });
            ctx.strokeStyle = '#00e5ff';
            ctx.lineWidth = 2.5;
            ctx.stroke();

            canvas.onmousemove = canvas.ontouchmove = function (ev) {
                const clientX = ev.touches ? ev.touches[0].clientX : ev.clientX;
                const r = canvas.getBoundingClientRect();
                const ratio = Math.max(0, Math.min(1, (clientX - r.left) / r.width));
                const idx = Math.floor(ratio * (points.length - 1));
                const pt = points[idx];
                if (!pt) return;
                document.getElementById('analysis-hover-readout').textContent = `${pt.speed} km/h (Pt #${idx + 1})`;
                if (analysisMap) {
                    if (!analysisHoverMarker) {
                        analysisHoverMarker = L.circleMarker([pt.lat, pt.lng], { radius: 7, color: '#fff', fillColor: '#00e5ff', fillOpacity: 1 }).addTo(analysisMap);
                    } else {
                        analysisHoverMarker.setLatLng([pt.lat, pt.lng]);
                    }
                }
            };
        }

        function exportCurrentRunGpx() {
            const run = db.runs.find(r => r.id === activeAnalyzedRunId) || db.runs[0];
            if (!run) return;
            const trkpts = run.points.map(p => `<trkpt lat="${p.lat}" lon="${p.lng}"></trkpt>`).join('\n');
            const gpx = `<?xml version="1.0" encoding="UTF-8"?>\n<gpx version="1.1" creator="ApexTrack Pro"><trk><name>${run.trackName}</name><trkseg>\n${trkpts}\n</trkseg></trk></gpx>`;
            const blob = new Blob([gpx], { type: 'application/gpx+xml' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `apextrack-${run.id}.gpx`;
            a.click();
            showToast('Trace GPX exportée !', 'success');
        }

        // =====================================================================
        // GARAGE VÉHICULES, COMPRESSION PHOTO & MODIFICATIONS
        // =====================================================================
        function getActiveUserCar() {
            if (!db.currentUser || !db.currentUser.cars.length) return null;
            return db.currentUser.cars.find(c => c.id === db.currentUser.activeCarId) || db.currentUser.cars[0];
        }

        function renderGarage() {
            const grid = document.getElementById('garage-vehicles-grid');
            if (!grid || !db.currentUser) return;
            const cars = db.currentUser.cars || [];
            if (!cars.length) {
                grid.innerHTML = `<div class="col-span-full bg-carbon-950 border border-dashed border-zinc-700 rounded-2xl p-8 text-center text-xs text-zinc-400">Votre garage est vide. Ajoutez votre premier véhicule pour associer vos chronos et photos !</div>`;
                return;
            }

            grid.innerHTML = cars.map(car => {
                const isActive = db.currentUser.activeCarId === car.id;
                const pwrRatio = car.weight ? Math.round((car.hp / car.weight) * 1000) : 0;
                const modsHtml = (car.mods || []).map(m => `<span class="px-2 py-0.5 rounded-lg bg-carbon-900 border border-zinc-800 text-[10px] text-zinc-300">${m}</span>`).join('');
                return `
                    <div class="bg-carbon-950 border ${isActive ? 'border-emerald-500/60' : 'border-zinc-800'} rounded-3xl overflow-hidden flex flex-col justify-between">
                        <div>
                            <div class="relative h-44 bg-carbon-900">
                                <img src="${car.photo}" alt="${car.name}" class="w-full h-full object-cover">
                                <div class="absolute top-2.5 left-2.5 flex gap-1.5">
                                    ${isActive ? '<span class="px-2.5 py-1 rounded-full bg-emerald-500 text-zinc-950 text-[10px] font-black">✓ VÉHICULE ACTIF</span>' : ''}
                                </div>
                                <div class="absolute bottom-2.5 right-2.5 px-2.5 py-1 rounded-xl bg-black/75 backdrop-blur-md text-xs font-black text-cyan-300 font-mono-tabular">
                                    ${pwrRatio} ch/tonne
                                </div>
                            </div>
                            <div class="p-4 space-y-2.5">
                                <div>
                                    <h3 class="text-base font-black text-white">${car.name}</h3>
                                    <div class="text-[11px] text-zinc-400">${car.year} • ${car.drivetrain}</div>
                                </div>
                                <div class="grid grid-cols-3 gap-2 text-center font-mono-tabular text-xs bg-carbon-900 p-2 rounded-xl border border-zinc-800">
                                    <div><div class="text-[9px] text-zinc-500">PUISSANCE</div><div class="font-bold text-white">${car.hp} ch</div></div>
                                    <div><div class="text-[9px] text-zinc-500">POIDS</div><div class="font-bold text-white">${car.weight} kg</div></div>
                                    <div><div class="text-[9px] text-zinc-500">0-100 KM/H</div><div class="font-bold text-amber-400">${car.zero100}</div></div>
                                </div>
                                <div class="flex flex-wrap gap-1">${modsHtml}</div>
                            </div>
                        </div>
                        <div class="px-4 pb-4 pt-2 flex items-center justify-between gap-2 text-xs">
                            <button type="button" onclick="selectActiveCar('${car.id}')" class="px-3 py-2 rounded-xl ${isActive ? 'bg-emerald-500/20 text-emerald-300 border border-emerald-500/40' : 'bg-carbon-850 hover:bg-carbon-800 text-white border border-zinc-700'} font-bold">
                                ${isActive ? 'Sélectionné' : 'Utiliser ce véhicule'}
                            </button>
                            <div class="flex gap-1.5">
                                <button type="button" onclick="openVehicleModal('${car.id}')" class="px-3 py-2 rounded-xl bg-carbon-850 hover:bg-carbon-800 border border-zinc-700 text-cyan-300 font-bold">Modifier</button>
                                <button type="button" onclick="deleteVehicle('${car.id}')" class="px-2.5 py-2 rounded-xl bg-red-500/15 hover:bg-red-500/25 text-red-400 font-bold">🗑️</button>
                            </div>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function selectActiveCar(carId) {
            db.currentUser.activeCarId = carId;
            persistDatabase();
            refreshHeaderAndProfileUi();
            renderGarage();
            showToast('Véhicule actif mis à jour !', 'success');
        }

        function openVehicleModal(carId) {
            pendingVehiclePhotoData = null;
            const modal = document.getElementById('vehicle-modal');
            const title = document.getElementById('vehicle-modal-title');
            if (carId) {
                const car = db.currentUser.cars.find(c => c.id === carId);
                if (!car) return;
                title.textContent = 'Modifier le véhicule';
                document.getElementById('veh-edit-id').value = car.id;
                document.getElementById('veh-name').value = car.name;
                document.getElementById('veh-year').value = car.year;
                document.getElementById('veh-hp').value = car.hp;
                document.getElementById('veh-torque').value = car.torque || 350;
                document.getElementById('veh-weight').value = car.weight;
                document.getElementById('veh-zero100').value = car.zero100;
                document.getElementById('veh-drivetrain').value = car.drivetrain;
                document.getElementById('veh-mods').value = (car.mods || []).join(', ');
                document.getElementById('veh-photo-preview').src = car.photo;
                document.getElementById('veh-share-paddock-check').checked = false;
            } else {
                title.textContent = 'Ajouter un véhicule au Garage';
                document.getElementById('veh-edit-id').value = '';
                document.getElementById('veh-name').value = '';
                document.getElementById('veh-year').value = '2024 • Sport';
                document.getElementById('veh-hp').value = 300;
                document.getElementById('veh-torque').value = 400;
                document.getElementById('veh-weight').value = 1350;
                document.getElementById('veh-zero100').value = '4.9s';
                document.getElementById('veh-drivetrain').value = 'Propulsion / 4x4';
                document.getElementById('veh-mods').value = '';
                document.getElementById('veh-photo-preview').src = 'https://placehold.co/640x360/12151d/00e5ff?text=Photo+Vehicule';
                document.getElementById('veh-share-paddock-check').checked = true;
            }
            modal.classList.remove('hidden');
        }

        function closeVehicleModal() {
            document.getElementById('vehicle-modal').classList.add('hidden');
        }

        function compressImageFileToDataUrl(file, maxW, callback) {
            const reader = new FileReader();
            reader.onload = function (e) {
                const img = new Image();
                img.onload = function () {
                    const scale = Math.min(1, maxW / img.width);
                    const canvas = document.createElement('canvas');
                    canvas.width = Math.round(img.width * scale);
                    canvas.height = Math.round(img.height * scale);
                    const ctx = canvas.getContext('2d');
                    ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
                    callback(canvas.toDataURL('image/jpeg', 0.8));
                };
                img.src = e.target.result;
            };
            reader.readAsDataURL(file);
        }

        function handleVehiclePhotoUpload(e) {
            const file = e.target.files && e.target.files[0];
            if (!file) return;
            compressImageFileToDataUrl(file, 720, (dataUrl) => {
                pendingVehiclePhotoData = dataUrl;
                document.getElementById('veh-photo-preview').src = dataUrl;
            });
        }

        function saveVehicleFromModal(e) {
            e.preventDefault();
            const editId = document.getElementById('veh-edit-id').value;
            const name = document.getElementById('veh-name').value.trim();
            const year = document.getElementById('veh-year').value.trim();
            const hp = parseInt(document.getElementById('veh-hp').value, 10) || 200;
            const torque = parseInt(document.getElementById('veh-torque').value, 10) || 300;
            const weight = parseInt(document.getElementById('veh-weight').value, 10) || 1300;
            const zero100 = document.getElementById('veh-zero100').value.trim() || '5.2s';
            const drivetrain = document.getElementById('veh-drivetrain').value.trim();
            const mods = document.getElementById('veh-mods').value.split(',').map(s => s.trim()).filter(Boolean);
            const shareAuto = document.getElementById('veh-share-paddock-check').checked;

            if (editId) {
                const car = db.currentUser.cars.find(c => c.id === editId);
                if (car) {
                    Object.assign(car, { name, year, hp, torque, weight, zero100, drivetrain, mods });
                    if (pendingVehiclePhotoData) car.photo = pendingVehiclePhotoData;
                }
                showToast('Véhicule mis à jour !', 'success');
            } else {
                const newCar = {
                    id: 'car-' + Date.now(),
                    name,
                    year,
                    hp,
                    torque,
                    weight,
                    zero100,
                    drivetrain,
                    mods,
                    photo: pendingVehiclePhotoData || `https://placehold.co/640x360/12151d/00e5ff?text=${encodeURIComponent(name)}`
                };
                db.currentUser.cars.push(newCar);
                db.currentUser.activeCarId = newCar.id;

                if (shareAuto) {
                    db.posts.unshift({
                        id: 'post-' + Date.now(),
                        authorId: db.currentUser.id,
                        authorPseudo: db.currentUser.pseudo,
                        authorAvatarStyle: db.currentUser.avatarStyle,
                        authorAccent: db.currentUser.avatarAccent,
                        visibility: 'friends',
                        type: 'garage',
                        carName: newCar.name,
                        trackName: 'Nouveau véhicule au Garage',
                        chronoText: `${newCar.hp} ch • ${newCar.weight} kg`,
                        caption: `Nouvelle arrivée dans mon garage : ${newCar.name} (${mods.join(', ') || 'Configuration origine'}).`,
                        photo: newCar.photo,
                        likes: 1,
                        liked: true,
                        timeAgo: 'À l’instant'
                    });
                }
                showToast(`${name} ajouté au Garage !`, 'success');
            }

            persistDatabase();
            closeVehicleModal();
            refreshHeaderAndProfileUi();
            renderGarage();
            renderPaddockPosts();
        }

        function deleteVehicle(carId) {
            db.currentUser.cars = db.currentUser.cars.filter(c => c.id !== carId);
            if (db.currentUser.activeCarId === carId) {
                db.currentUser.activeCarId = db.currentUser.cars[0] ? db.currentUser.cars[0].id : null;
            }
            persistDatabase();
            refreshHeaderAndProfileUi();
            renderGarage();
            showToast('Véhicule retiré du garage.', 'info');
        }

        // =====================================================================
        // PADDOCK COMMUNAUTAIRE, CLASSEMENTS & ZONES POPULAIRES ANONYMISÉES
        // =====================================================================
        function switchPaddockSubTab(sub) {
            ['feed', 'leaderboard', 'zones'].forEach(s => {
                document.getElementById(`paddock-${s}-panel`).classList.toggle('hidden', s !== sub);
                const btn = document.getElementById(`paddock-tab-${s}`);
                btn.className = s === sub
                    ? 'py-2 px-2 rounded-xl bg-carbon-800 text-white font-extrabold transition'
                    : 'py-2 px-2 rounded-xl text-zinc-400 hover:text-white font-bold transition';
            });
            if (sub === 'zones') {
                setTimeout(() => {
                    initZonesMapIfNeeded();
                    if (zonesMap) zonesMap.invalidateSize();
                }, 60);
            }
        }

        function setFeedVisibilityFilter(filter) {
            feedVisibilityFilter = filter;
            document.getElementById('feed-filter-all').className = filter === 'all'
                ? 'px-3 py-1.5 rounded-xl bg-cyan-500 text-zinc-950 font-extrabold'
                : 'px-3 py-1.5 rounded-xl bg-carbon-850 text-zinc-300 font-bold';
            document.getElementById('feed-filter-friends').className = filter === 'friends'
                ? 'px-3 py-1.5 rounded-xl bg-cyan-500 text-zinc-950 font-extrabold'
                : 'px-3 py-1.5 rounded-xl bg-carbon-850 text-zinc-300 font-bold';
            renderPaddockPosts();
        }

        function renderPaddockPosts() {
            const list = document.getElementById('paddock-posts-list');
            if (!list || !db.currentUser) return;
            const friendIds = new Set([db.currentUser.id, ...(db.currentUser.friends || []).map(f => f.id)]);
            const filtered = db.posts.filter(p => {
                if (feedVisibilityFilter === 'friends') return friendIds.has(p.authorId);
                return p.visibility === 'world' || friendIds.has(p.authorId);
            });

            list.innerHTML = filtered.map(post => `
                <article class="bg-carbon-900 border border-zinc-800 rounded-3xl overflow-hidden shadow-lg">
                    <div class="p-3.5 flex items-center justify-between">
                        <div class="flex items-center gap-2.5">
                            <div class="w-9 h-9 rounded-xl overflow-hidden bg-carbon-950 flex items-center justify-center">
                                ${buildAvatarSvg(post.authorAvatarStyle || 'helmet', post.authorAccent || '#00e5ff')}
                            </div>
                            <div>
                                <div class="text-xs font-extrabold text-white flex items-center gap-1.5">
                                    <span>${post.authorPseudo}</span>
                                    <span class="px-1.5 py-0.5 rounded bg-carbon-850 text-[9px] text-zinc-400">${post.visibility === 'friends' ? '👥 Amis' : '🌍 Public'}</span>
                                </div>
                                <div class="text-[11px] text-zinc-400">${post.carName} • ${post.timeAgo}</div>
                            </div>
                        </div>
                        <span class="px-2.5 py-1 rounded-xl bg-carbon-950 border border-zinc-800 font-mono-tabular text-xs font-black text-cyan-300">${post.chronoText}</span>
                    </div>
                    <img src="${post.photo}" alt="${post.carName}" class="w-full h-52 sm:h-64 object-cover bg-carbon-950">
                    <div class="p-4 space-y-2.5">
                        <div class="text-xs font-bold text-amber-300">📍 ${post.trackName}</div>
                        <p class="text-xs sm:text-sm text-zinc-200">${post.caption}</p>
                        <div class="pt-2 border-t border-zinc-800/80 flex items-center justify-between text-xs">
                            <button type="button" onclick="togglePostLike('${post.id}')" class="px-3 py-1.5 rounded-xl ${post.liked ? 'bg-apex-red/20 text-apex-red border border-apex-red/40' : 'bg-carbon-850 text-zinc-300'} font-bold">
                                ❤️ Bravo (${post.likes})
                            </button>
                            <span class="text-[10px] text-zinc-500">Photo statique vérifiée</span>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        function togglePostLike(postId) {
            const post = db.posts.find(p => p.id === postId);
            if (!post) return;
            post.liked = !post.liked;
            post.likes += post.liked ? 1 : -1;
            persistDatabase();
            renderPaddockPosts();
        }

        function openShareRunModal() {
            shareContextType = 'run';
            document.getElementById('share-modal-title').textContent = 'Partager ce chrono au Paddock';
            document.getElementById('share-post-caption').value = '';
            document.getElementById('share-post-modal').classList.remove('hidden');
        }

        function openNewPhotoPostModal() {
            shareContextType = 'photo';
            document.getElementById('share-modal-title').textContent = 'Publier une photo de mon véhicule';
            document.getElementById('share-post-caption').value = '';
            document.getElementById('share-post-modal').classList.remove('hidden');
        }

        function closeSharePostModal() {
            document.getElementById('share-post-modal').classList.add('hidden');
        }

        function confirmPublishPost() {
            const visibility = document.querySelector('input[name="post-visibility"]:checked').value;
            const caption = document.getElementById('share-post-caption').value.trim() || 'Session propre et trajectoires appliquées !';
            const car = getActiveUserCar();

            if (shareContextType === 'run') {
                const run = db.runs.find(r => r.id === activeAnalyzedRunId) || db.runs[0];
                db.posts.unshift({
                    id: 'post-' + Date.now(),
                    authorId: db.currentUser.id,
                    authorPseudo: db.currentUser.pseudo,
                    authorAvatarStyle: db.currentUser.avatarStyle,
                    authorAccent: db.currentUser.avatarAccent,
                    visibility,
                    type: 'record',
                    carName: run.carName,
                    trackName: run.trackName,
                    chronoText: formatChronoMs(run.totalMs),
                    caption,
                    photo: car ? car.photo : 'https://placehold.co/720x400/12151d/00e5ff?text=Chrono+ApexTrack',
                    likes: 1,
                    liked: true,
                    timeAgo: 'À l’instant'
                });
            } else {
                db.posts.unshift({
                    id: 'post-' + Date.now(),
                    authorId: db.currentUser.id,
                    authorPseudo: db.currentUser.pseudo,
                    authorAvatarStyle: db.currentUser.avatarStyle,
                    authorAccent: db.currentUser.avatarAccent,
                    visibility,
                    type: 'garage',
                    carName: car ? car.name : 'Véhicule Pilote',
                    trackName: 'Garage & Setup',
                    chronoText: car ? `${car.hp} ch • ${car.weight} kg` : 'Prêt pour la piste',
                    caption,
                    photo: car ? car.photo : 'https://placehold.co/720x400/12151d/ff7a00?text=Garage+ApexTrack',
                    likes: 1,
                    liked: true,
                    timeAgo: 'À l’instant'
                });
            }

            persistDatabase();
            closeSharePostModal();
            renderPaddockPosts();
            switchMainTab('paddock');
            switchPaddockSubTab('feed');
            showToast(`Publié (${visibility === 'friends' ? 'Amis uniquement' : 'Monde entier'}) !`, 'success');
        }

        function renderLeaderboard() {
            const trackId = document.getElementById('leaderboard-track-select').value || db.tracks[0].id;
            const scope = document.getElementById('leaderboard-scope-select').value;
            const friendIds = new Set([db.currentUser.id, ...(db.currentUser.friends || []).map(f => f.id)]);

            const baseEntries = [
                { userId: 'fr-lucas', pseudo: 'Lucas_RS', car: 'Mégane 4 RS Trophy-R', ms: 126840 },
                { userId: 'fr-chloe', pseudo: 'Chloé_Apex', car: 'Porsche 718 Cayman GT4', ms: 127410 },
                { userId: 'world-1', pseudo: 'Sébastien_WRC', car: 'GR Yaris Rallye', ms: 125190 }
            ];

            db.runs.filter(r => r.trackId === trackId).forEach(r => {
                baseEntries.push({ userId: r.userId, pseudo: r.userPseudo, car: r.carName, ms: r.totalMs });
            });

            const rows = baseEntries
                .filter(e => scope === 'all' || friendIds.has(e.userId))
                .sort((a, b) => a.ms - b.ms);

            document.getElementById('leaderboard-rows').innerHTML = rows.map((row, idx) => `
                <div class="bg-carbon-950 border ${row.userId === db.currentUser.id ? 'border-cyan-500/50' : 'border-zinc-800'} rounded-2xl p-3 flex items-center justify-between text-xs">
                    <div class="flex items-center gap-3">
                        <span class="w-7 h-7 rounded-xl ${idx === 0 ? 'bg-amber-400 text-zinc-950' : 'bg-carbon-850 text-zinc-300'} font-black flex items-center justify-center">#${idx + 1}</span>
                        <div>
                            <div class="font-extrabold text-white">${row.pseudo}</div>
                            <div class="text-[11px] text-zinc-400">${row.car}</div>
                        </div>
                    </div>
                    <div class="font-mono-tabular font-black text-sm text-emerald-400">${formatChronoMs(row.ms)}</div>
                </div>
            `).join('');
        }

        function initZonesMapIfNeeded() {
            if (zonesMap || !document.getElementById('popular-zones-map')) return;
            zonesMap = L.map('popular-zones-map', { zoomControl: false }).setView([44.65, 5.2], 7);
            createBasemapTileLayer('dark').addTo(zonesMap);

            const zones = [
                { name: 'Massif du Turini & Vésubie', lat: 43.97, lng: 7.39, count: 42, radius: 9500 },
                { name: 'Plateau Ardéchois & Lalouvesc', lat: 45.03, lng: 4.43, count: 36, radius: 11000 },
                { name: 'Secteur Castellet / Sainte-Baume', lat: 43.26, lng: 5.79, count: 58, radius: 8500 }
            ];

            zones.forEach(z => {
                L.circle([z.lat, z.lng], {
                    radius: z.radius,
                    color: '#00e5ff',
                    fillColor: '#00e5ff',
                    fillOpacity: 0.18,
                    weight: 2
                }).addTo(zonesMap).bindPopup(`<strong>${z.name}</strong><br>${z.count} pilotes actifs (zone anonymisée)`);
            });

            document.getElementById('popular-zones-cards').innerHTML = zones.map(z => `
                <div class="bg-carbon-950 border border-zinc-800 rounded-2xl p-3 flex items-center justify-between text-xs">
                    <div>
                        <div class="font-extrabold text-white">${z.name}</div>
                        <div class="text-[11px] text-zinc-400">${z.count} sessions récentes • Zone floutée</div>
                    </div>
                    <button type="button" onclick="switchMainTab('gps'); selectPresetDestination('${z.name}', ${z.lat}, ${z.lng})" class="px-3 py-1.5 rounded-xl bg-cyan-500/20 text-cyan-300 font-bold">
                        🧭 Y aller
                    </button>
                </div>
            `).join('');
        }

        function simulateProximityAlert() {
            showToast('📍 Suggestion proximité : vous approchez de la zone « Plateau Ardéchois » (3 parcours communautaires).', 'info');
        }

        // =====================================================================
        // AMIS, MESSAGERIE PRIVÉE & NOTIFICATIONS CLIQUABLES
        // =====================================================================
        function copyMyFriendCode() {
            const code = db.currentUser ? db.currentUser.code : 'APEX-7492';
            const ta = document.createElement('textarea');
            ta.value = code;
            document.body.appendChild(ta);
            ta.select();
            document.execCommand('copy');
            document.body.removeChild(ta);
            showToast(`Code pilote ${code} copié !`, 'success');
        }

        function addFriendByQuery() {
            const input = document.getElementById('friend-search-input');
            const val = input.value.trim();
            if (!val) return;
            const newFriend = {
                id: 'fr-' + Date.now(),
                pseudo: val.includes('@') ? val.split('@')[0] : val,
                email: val.includes('@') ? val : `${val.toLowerCase()}@apextrack.fr`,
                code: 'APEX-' + Math.floor(1000 + Math.random() * 9000),
                car: 'BMW M2 Compétition',
                avatarStyle: 'fantasy',
                avatarAccent: '#ffc400'
            };
            db.currentUser.friends.push(newFriend);
            db.chats[newFriend.id] = [
                { sender: 'them', text: `Salut ${db.currentUser.pseudo} ! Merci pour l'ajout sur ApexTrack.`, time: 'Maintenant' }
            ];
            input.value = '';
            persistDatabase();
            renderFriendsList();
            showToast(`${newFriend.pseudo} ajouté à vos amis !`, 'success');
        }

        function switchFriendsSubTab(sub) {
            document.getElementById('friends-list-container').classList.toggle('hidden', sub !== 'list');
            document.getElementById('friends-chat-container').classList.toggle('hidden', sub !== 'chat');
            document.getElementById('friends-sub-list').className = sub === 'list'
                ? 'py-2 rounded-xl bg-carbon-800 text-white font-extrabold'
                : 'py-2 rounded-xl text-zinc-400 hover:text-white font-bold';
            document.getElementById('friends-sub-chat').className = sub === 'chat'
                ? 'py-2 rounded-xl bg-carbon-800 text-white font-extrabold'
                : 'py-2 rounded-xl text-zinc-400 hover:text-white font-bold';
            if (sub === 'chat') renderChatMessages();
        }

        function renderFriendsList() {
            const friends = (db.currentUser && db.currentUser.friends) || [];
            document.getElementById('friends-count-badge').textContent = friends.length;

            document.getElementById('friends-list-container').innerHTML = friends.map(f => `
                <div class="bg-carbon-950 border border-zinc-800 rounded-2xl p-3 flex items-center justify-between gap-2 text-xs">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-xl overflow-hidden bg-carbon-900 flex items-center justify-center">
                            ${buildAvatarSvg(f.avatarStyle, f.avatarAccent)}
                        </div>
                        <div>
                            <div class="font-extrabold text-white">${f.pseudo} <span class="text-[10px] text-zinc-500 font-mono-tabular">${f.code}</span></div>
                            <div class="text-[11px] text-zinc-400">🏎️ ${f.car}</div>
                        </div>
                    </div>
                    <button type="button" onclick="openChatWithFriend('${f.id}')" class="px-3 py-2 rounded-xl bg-cyan-500/20 hover:bg-cyan-500/30 text-cyan-300 font-bold">
                        💬 Message
                    </button>
                </div>
            `).join('');

            const chatSel = document.getElementById('chat-friend-select');
            if (chatSel) {
                chatSel.innerHTML = friends.map(f => `<option value="${f.id}">${f.pseudo}</option>`).join('');
            }
        }

        function openChatWithFriend(friendId) {
            switchFriendsSubTab('chat');
            const sel = document.getElementById('chat-friend-select');
            if (sel) sel.value = friendId;
            renderChatMessages();
        }

        function renderChatMessages() {
            const sel = document.getElementById('chat-friend-select');
            const box = document.getElementById('chat-messages-box');
            if (!sel || !box) return;
            const fid = sel.value;
            const msgs = db.chats[fid] || [];
            box.innerHTML = msgs.map(m => `
                <div class="flex ${m.sender === 'me' ? 'justify-end' : 'justify-start'}">
                    <div class="max-w-[80%] px-3 py-2 rounded-2xl text-xs ${m.sender === 'me' ? 'bg-cyan-500 text-zinc-950 font-semibold' : 'bg-carbon-850 text-zinc-200'}">
                        <div>${m.text}</div>
                        <div class="text-[9px] opacity-70 mt-0.5 text-right">${m.time}</div>
                    </div>
                </div>
            `).join('');
            box.scrollTop = box.scrollHeight;
        }

        function sendDirectMessage(e) {
            e.preventDefault();
            const sel = document.getElementById('chat-friend-select');
            const input = document.getElementById('chat-message-input');
            const fid = sel.value;
            const text = input.value.trim();
            if (!fid || !text) return;

            if (!db.chats[fid]) db.chats[fid] = [];
            db.chats[fid].push({ sender: 'me', text, time: 'Maintenant' });
            input.value = '';
            persistDatabase();
            renderChatMessages();

            setTimeout(() => {
                db.chats[fid].push({ sender: 'them', text: 'Bien reçu ! On se retrouve au paddock.', time: 'Maintenant' });
                persistDatabase();
                renderChatMessages();
            }, 900);
        }

        // Notifications cliquables
        function toggleNotificationsDrawer() {
            const drawer = document.getElementById('notifications-drawer');
            drawer.classList.toggle('hidden');
            renderNotificationsList();
        }

        function saveNotifPrefs() {
            db.notifPrefs = {
                records: document.getElementById('notif-pref-records').checked,
                tracks: document.getElementById('notif-pref-tracks').checked,
                posts: document.getElementById('notif-pref-posts').checked,
                proximity: document.getElementById('notif-pref-proximity').checked
            };
            persistDatabase();
            renderNotificationsList();
        }

        function renderNotificationsList() {
            const list = document.getElementById('notifications-list');
            const badge = document.getElementById('notif-badge');
            const visible = db.notifications.filter(n => db.notifPrefs[n.category] !== false);
            const unreadCount = visible.filter(n => !n.read).length;

            if (badge) {
                badge.textContent = unreadCount;
                badge.classList.toggle('hidden', unreadCount === 0);
            }
            if (!list) return;

            list.innerHTML = visible.map(n => `
                <button type="button" onclick="handleNotificationClick('${n.id}')" class="w-full text-left p-3 rounded-2xl border ${n.read ? 'bg-carbon-950/60 border-zinc-800/80' : 'bg-carbon-850 border-cyan-500/40'} hover:border-cyan-400 transition space-y-1">
                    <div class="flex items-center justify-between text-[11px]">
                        <span class="font-extrabold text-white">${n.title}</span>
                        <span class="text-zinc-500">${n.time}</span>
                    </div>
                    <p class="text-xs text-zinc-300 leading-snug">${n.body}</p>
                    <div class="text-[10px] text-cyan-400 font-bold">Cliquer pour ouvrir →</div>
                </button>
            `).join('');
        }

        function handleNotificationClick(notifId) {
            const n = db.notifications.find(item => item.id === notifId);
            if (!n) return;
            n.read = true;
            persistDatabase();
            renderNotificationsList();
            document.getElementById('notifications-drawer').classList.add('hidden');
            switchMainTab(n.targetTab || 'paddock');
            if (n.targetTab === 'paddock' && n.targetSub) switchPaddockSubTab(n.targetSub);
            if (n.targetTab === 'telemetry' && n.targetSub) switchTelemetrySubMode(n.targetSub);
        }

        function markAllNotificationsRead() {
            db.notifications.forEach(n => n.read = true);
            persistDatabase();
            renderNotificationsList();
        }

        // =====================================================================
        // PROFIL PILOTE & STUDIO AVATARS MULTI-STYLES
        // =====================================================================
        function buildAvatarSvg(style, accent) {
            if (style === 'manga') {
                return `<svg viewBox="0 0 64 64" class="w-full h-full"><rect width="64" height="64" fill="#181c27"/><circle cx="32" cy="34" r="16" fill="#fed7aa"/><path d="M14 28 L22 12 L32 20 L42 10 L50 28 Z" fill="${accent}"/><circle cx="26" cy="34" r="2.5" fill="#090a0d"/><circle cx="38" cy="34" r="2.5" fill="#090a0d"/><path d="M27 42 Q32 46 37 42" stroke="#090a0d" stroke-width="2" fill="none"/></svg>`;
            }
            if (style === 'fantasy') {
                return `<svg viewBox="0 0 64 64" class="w-full h-full"><rect width="64" height="64" fill="#12151d"/><polygon points="32,8 50,24 44,54 20,54 14,24" fill="${accent}" opacity="0.85"/><rect x="20" y="28" width="24" height="7" rx="3" fill="#00e5ff"/><circle cx="32" cy="44" r="4" fill="#090a0d"/></svg>`;
            }
            if (style === 'realistic') {
                return `<svg viewBox="0 0 64 64" class="w-full h-full"><rect width="64" height="64" fill="#1f2433"/><circle cx="32" cy="26" r="12" fill="#f1c27d"/><path d="M14 58 C14 43 50 43 50 58" fill="${accent}"/><path d="M20 22 Q32 10 44 22" stroke="#27272a" stroke-width="6" fill="none"/></svg>`;
            }
            // Casque Racing par défaut
            return `<svg viewBox="0 0 64 64" class="w-full h-full"><rect width="64" height="64" fill="#0c0e13"/><circle cx="32" cy="32" r="21" fill="${accent}"/><path d="M18 28 H48 L44 37 H20 Z" fill="#090a0d"/><path d="M21 30 H45" stroke="#00e5ff" stroke-width="2"/></svg>`;
        }

        function refreshHeaderAndProfileUi() {
            const u = db.currentUser;
            if (!u) return;
            const avatarHtml = u.avatarPhoto
                ? `<img src="${u.avatarPhoto}" alt="${u.pseudo}" class="w-full h-full object-cover">`
                : buildAvatarSvg(u.avatarStyle, u.avatarAccent);

            document.getElementById('header-avatar-slot').innerHTML = avatarHtml;
            document.getElementById('header-user-pseudo').textContent = u.pseudo;
            document.getElementById('profile-main-avatar').innerHTML = avatarHtml;
            document.getElementById('profile-display-pseudo').textContent = u.pseudo;
            document.getElementById('profile-display-email').textContent = u.email;
            document.getElementById('profile-display-bio').textContent = u.bio || '';
            document.getElementById('my-friend-code').textContent = u.code;

            document.getElementById('edit-profile-pseudo').value = u.pseudo;
            document.getElementById('edit-profile-style').value = u.style;
            document.getElementById('edit-profile-bio').value = u.bio || '';

            const activeCar = getActiveUserCar();
            document.getElementById('header-active-car-label').textContent = activeCar
                ? `🏎️ ${activeCar.name} (${activeCar.hp} ch)`
                : 'Aucun véhicule sélectionné';
        }

        function selectAvatarStyle(style) {
            db.currentUser.avatarStyle = style;
            db.currentUser.avatarPhoto = null;
            persistDatabase();
            refreshHeaderAndProfileUi();
        }

        function setAvatarAccent(color) {
            db.currentUser.avatarAccent = color;
            db.currentUser.avatarPhoto = null;
            persistDatabase();
            refreshHeaderAndProfileUi();
        }

        function handleProfilePhotoUpload(e) {
            const file = e.target.files && e.target.files[0];
            if (!file) return;
            compressImageFileToDataUrl(file, 320, (dataUrl) => {
                db.currentUser.avatarPhoto = dataUrl;
                persistDatabase();
                refreshHeaderAndProfileUi();
                showToast('Photo de pilote mise à jour !', 'success');
            });
        }

        function saveProfileEdits() {
            db.currentUser.pseudo = document.getElementById('edit-profile-pseudo').value.trim() || db.currentUser.pseudo;
            db.currentUser.style = document.getElementById('edit-profile-style').value;
            db.currentUser.bio = document.getElementById('edit-profile-bio').value.trim();
            persistDatabase();
            refreshHeaderAndProfileUi();
            showToast('Profil pilote enregistré !', 'success');
        }

        // =====================================================================
        // MODE BÊTA IPHONE 16 PRO
        // =====================================================================
        function openIphoneBetaModal() {
            const modal = document.getElementById('iphone-beta-modal');
            modal.classList.remove('hidden');

            const diag = document.getElementById('iphone-beta-diagnostics');
            diag.innerHTML = `
                <div class="bg-carbon-950 border border-zinc-800 rounded-xl p-2.5">
                    <div class="text-[10px] text-zinc-500">ÉCRAN</div>
                    <div class="font-bold text-white mt-0.5">${window.innerWidth}×${window.innerHeight}</div>
                </div>
                <div class="bg-carbon-950 border border-zinc-800 rounded-xl p-2.5">
                    <div class="text-[10px] text-zinc-500">PROTOCOLE</div>
                    <div class="font-bold text-cyan-300 mt-0.5">${window.location.protocol.replace(':', '')}</div>
                </div>
                <div class="bg-carbon-950 border border-zinc-800 rounded-xl p-2.5">
                    <div class="text-[10px] text-zinc-500">GPS API</div>
                    <div class="font-bold text-emerald-400 mt-0.5">${'geolocation' in navigator ? 'Prêt' : 'Absent'}</div>
                </div>
            `;

            const protoInfo = document.getElementById('beta-protocol-info');
            if (window.location.protocol === 'file:') {
                protoInfo.textContent = 'Ouvert en fichier local (file://) : utilisez CodePen ou GitHub Pages (100 % gratuits) pour activer le GPS réel sur iPhone.';
            } else {
                protoInfo.textContent = 'Contexte web actif : prêt pour le GPS téléphone et l’ajout à l’écran d’accueil Safari.';
            }
        }

        function closeIphoneBetaModal() {
            document.getElementById('iphone-beta-modal').classList.add('hidden');
        }

        function toggleIphone16Frame() {
            document.body.classList.toggle('iphone16-frame-active');
            const active = document.body.classList.contains('iphone16-frame-active');
            document.getElementById('btn-toggle-iphone-frame').textContent = active ? 'Quitter Cadre 16 Pro' : 'Activer Cadre 16 Pro';
            setTimeout(() => {
                if (gpsMap) gpsMap.invalidateSize();
                if (liveMap) liveMap.invalidateSize();
                if (analysisMap) analysisMap.invalidateSize();
            }, 120);
        }

        // =====================================================================
        // UTILITAIRES MATH / TEMPS & DÉMARRAGE
        // =====================================================================
        function formatChronoMs(ms) {
            const total = Math.max(0, Math.round(ms));
            const mins = Math.floor(total / 60000);
            const secs = Math.floor((total % 60000) / 1000);
            const millis = total % 1000;
            return `${String(mins).padStart(2, '0')}:${String(secs).padStart(2, '0')}.${String(millis).padStart(3, '0')}`;
        }

        function haversineKm(p1, p2) {
            const R = 6371;
            const dLat = ((p2.lat - p1.lat) * Math.PI) / 180;
            const dLng = ((p2.lng - p1.lng) * Math.PI) / 180;
            const a = Math.sin(dLat / 2) ** 2 + Math.cos((p1.lat * Math.PI) / 180) * Math.cos((p2.lat * Math.PI) / 180) * Math.sin(dLng / 2) ** 2;
            return R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
        }

        window.addEventListener('DOMContentLoaded', () => {
            restoreDatabase();
            const cb = document.getElementById('safety-agree-checkbox');
            if (cb) {
                cb.addEventListener('change', syncSafetyButtonState);
                syncSafetyButtonState();
            }
        });
    </script>
</body>
</html>
