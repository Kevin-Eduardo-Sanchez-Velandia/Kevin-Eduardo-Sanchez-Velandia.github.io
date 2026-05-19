<!DOCTYPE html>
<html lang="ca">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kevin Eduardo | Portafoli Hub</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap');
        
        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background: radial-gradient(circle at top right, #1e1b4b 0%, #0f172a 100%);
            min-height: 100vh;
        }

        .glass-card {
            background: rgba(30, 41, 59, 0.7);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.08);
            transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .glass-card:hover {
            border-color: rgba(99, 102, 241, 0.3);
            box-shadow: 0 20px 40px -15px rgba(99, 102, 241, 0.15);
        }

        /* Estil per a les transicions del menú desplegable */
        .dropdown-content {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.4s cubic-bezier(0.4, 0, 0.2, 1), opacity 0.3s ease;
            opacity: 0;
        }

        .dropdown-active .dropdown-content {
            max-height: 300px; /* Suficient espai per als enllaços */
            opacity: 1;
        }

        /* Rotació de la icona indicadora */
        .chevron-icon {
            transition: transform 0.3s ease;
        }

        .dropdown-active .chevron-icon {
            transform: rotate(180deg);
        }
    </style>
</head>
<body class="text-slate-200 flex flex-col justify-between p-6 md:p-12 selection:bg-indigo-500 selection:text-white">

    <!-- Capçalera Principal -->
    <header class="w-full max-w-4xl mx-auto text-center mt-8 md:mt-16">
        <h1 class="text-5xl md:text-7xl font-extrabold tracking-tight bg-clip-text text-transparent bg-gradient-to-r from-white via-slate-200 to-slate-400 mb-4">
            PORTAFOLI
        </h1>
        <p class="text-indigo-400 text-sm md:text-base font-medium uppercase tracking-widest mb-2">
            Kevin Eduardo Sanches Velandia
        </p>
        <p class="text-slate-400 max-w-md mx-auto text-sm md:text-base font-light">
            Selecciona una categoria per a desplegar els accessos directes als meus repositoris i plataformes de distribució.
        </p>
    </header>

    <!-- Secció de Camins amb Desplegables -->
    <main class="w-full max-w-4xl mx-auto my-12 md:my-16">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-8 items-start">
            
            <!-- TARGETA 1: VIDEOJOCS -->
            <div id="card-gaming" class="glass-card rounded-3xl p-8 cursor-pointer group" onclick="toggleDropdown('card-gaming')">
                <div class="flex justify-between items-start mb-6">
                    <div class="w-14 h-14 bg-amber-500/10 rounded-2xl flex items-center justify-center border border-amber-500/20 group-hover:bg-amber-500/20 transition-colors">
                        <span class="text-3xl text-amber-400">🎮</span>
                    </div>
                    <!-- Indicador Desplegable -->
                    <span class="chevron-icon text-amber-400 text-xl p-1 bg-white/5 rounded-full border border-white/10 group-hover:bg-white/10">
                        ▼
                    </span>
                </div>
                
                <h2 class="text-2xl font-bold text-white mb-3 group-hover:text-amber-300 transition-colors">
                    Desenvolupament de Videojocs
                </h2>
                <p class="text-slate-400 text-sm leading-relaxed font-light mb-4">
                    Disseny de mecàniques, mons interactius i prototips jugables. Fes clic aquí per a veure les meves plataformes de publicació.
                </p>

                <!-- Menú Desplegable amb Enllaços -->
                <div class="dropdown-content pt-4 border-t border-slate-800/80 space-y-3">
                    <a href="https://github.com/edwarzzzedzdev-collab" target="_blank" rel="noopener noreferrer" class="flex items-center justify-between p-3 rounded-xl bg-slate-900/50 hover:bg-amber-500/10 border border-white/5 hover:border-amber-500/20 transition-all text-sm font-medium">
                        <span class="flex items-center gap-3">🐙 <span>GitHub Col·laboratiu</span></span>
                        <span class="text-amber-400 text-xs">Anar &rarr;</span>
                    </a>
                    <a href="https://edwarzzzedz.itch.io" target="_blank" rel="noopener noreferrer" class="flex items-center justify-between p-3 rounded-xl bg-slate-900/50 hover:bg-amber-500/10 border border-white/5 hover:border-amber-500/20 transition-all text-sm font-medium">
                        <span class="flex items-center gap-3">🕹️ <span>Itch.io (Prototips)</span></span>
                        <span class="text-amber-400 text-xs">Anar &rarr;</span>
                    </a>
                    <a href="https://play.google.com/store/apps/developer?id=Edwarzzz_EDZDEV&hl=es_CO" target="_blank" rel="noopener noreferrer" class="flex items-center justify-between p-3 rounded-xl bg-slate-900/50 hover:bg-amber-500/10 border border-white/5 hover:border-amber-500/20 transition-all text-sm font-medium">
                        <span class="flex items-center gap-3">🤖 <span>Google Play Store</span></span>
                        <span class="text-amber-400 text-xs">Anar &rarr;</span>
                    </a>
                </div>
            </div>

            <!-- TARGETA 2: PROYECTOS EMPRESARIALES -->
            <div id="card-pro" class="glass-card rounded-3xl p-8 cursor-pointer group" onclick="toggleDropdown('card-pro')">
                <div class="flex justify-between items-start mb-6">
                    <div class="w-14 h-14 bg-indigo-500/10 rounded-2xl flex items-center justify-center border border-indigo-500/20 group-hover:bg-indigo-500/20 transition-colors">
                        <span class="text-3xl text-indigo-400">🚀</span>
                    </div>
                    <!-- Indicador Desplegable -->
                    <span class="chevron-icon text-indigo-400 text-xl p-1 bg-white/5 rounded-full border border-white/10 group-hover:bg-white/10">
                        ▼
                    </span>
                </div>
                
                <h2 class="text-2xl font-bold text-white mb-3 group-hover:text-indigo-300 transition-colors">
                    Solucions i Projectes Digitals
                </h2>
                <p class="text-slate-400 text-sm leading-relaxed font-light mb-4">
                    Aplicacions de programari, gestió del risc comunitari i desenvolupaments web. Fes clic aquí per a obrir els meus repositoris corporatius.
                </p>

                <!-- Menú Desplegable amb Enlaces -->
                <div class="dropdown-content pt-4 border-t border-slate-800/80 space-y-3">
                    <a href="https://github.com/Kevin-Eduardo-Sanchez-V" target="_blank" rel="noopener noreferrer" class="flex items-center justify-between p-3 rounded-xl bg-slate-900/50 hover:bg-indigo-500/10 border border-white/5 hover:border-indigo-500/20 transition-all text-sm font-medium">
                        <span class="flex items-center gap-3">🐙 <span>GitHub Professional</span></span>
                        <span class="text-indigo-400 text-xs">Anar &rarr;</span>
                    </a>
                </div>
            </div>

        </div>
    </main>

    <!-- Footer / Xarxes i Enllaços Directes -->
    <footer class="w-full max-w-4xl mx-auto border-t border-slate-800/60 pt-8 pb-4 text-center">
        <div class="flex flex-wrap justify-center gap-6 text-sm text-slate-400 font-light mb-4">
            <a href="https://github.com/Kevin-Eduardo-Sanchez-V" target="_blank" class="hover:text-white transition-colors flex items-center gap-1">
                <span>🐙</span> GitHub Professional
            </a>
            <a href="https://github.com/edwarzzzedzdev-collab" target="_blank" class="hover:text-white transition-colors flex items-center gap-1">
                <span>🎮</span> GitHub Gaming
            </a>
        </div>
        <p class="text-xs text-slate-500">
            &copy; 2026 Kevin Eduardo Sanches Velandia.
        </p>
    </footer>

    <!-- Lògica d'Interació -->
    <script>
        function toggleDropdown(cardId) {
            const card = document.getElementById(cardId);
            
            // Si el clic ha estat directament en un enllaç intern, no col·lapsem la targeta
            if (event.target.closest('a')) {
                return;
            }

            // Alternem la classe d'activació
            card.classList.toggle('dropdown-active');
        }
    </script>

</body>
</html>
