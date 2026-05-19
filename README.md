<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kevin Eduardo | Portafolio Hub</title>
    <!-- Tailwind CSS para estilizado profesional -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&display=swap');
        
        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background-color: #0b0f19;
            background-image: 
                radial-gradient(circle at 100% 0%, rgba(99, 102, 241, 0.15) 0%, transparent 40%),
                radial-gradient(circle at 0% 100%, rgba(245, 158, 11, 0.08) 0%, transparent 40%);
            min-height: 100vh;
        }

        /* Tarjeta de Cristal Premium (Glassmorphism) */
        .glass-card {
            background: rgba(17, 24, 39, 0.6);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.05);
            transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
        }

        .glass-card:hover {
            transform: translateY(-4px);
            background: rgba(17, 24, 39, 0.8);
            box-shadow: 0 30px 60px -15px rgba(0, 0, 0, 0.8);
        }

        /* Control de altura del menú desplegable */
        .dropdown-content {
            max-height: 0;
            opacity: 0;
            overflow: hidden;
            transition: max-height 0.4s cubic-bezier(0.16, 1, 0.3, 1), opacity 0.3s ease;
        }

        .dropdown-active .dropdown-content {
            opacity: 1;
        }

        /* Giro del indicador chevron */
        .chevron-icon {
            transition: transform 0.3s cubic-bezier(0.16, 1, 0.3, 1);
        }

        .dropdown-active .chevron-icon {
            transform: rotate(180deg);
        }
    </style>
</head>
<body class="text-slate-100 flex flex-col justify-between min-h-screen p-6 md:p-12 selection:bg-indigo-500 selection:text-white">

    <!-- Efecto de Luz de Fondo Sutil -->
    <div class="absolute top-1/4 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[350px] md:w-[600px] h-[250px] bg-indigo-600/10 blur-[120px] rounded-full pointer-events-none -z-10"></div>

    <!-- Encabezado Principal -->
    <header class="w-full max-w-4xl mx-auto text-center mt-6 md:mt-12">
        <!-- Badge de Disponibilidad -->
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-500/10 border border-emerald-500/20 text-emerald-400 text-xs font-medium tracking-wide mb-6 animate-pulse">
            <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
            Disponible para colaborar
        </div>
        
        <!-- Nombre de marca o Iniciales -->
        <div class="w-16 h-16 mx-auto bg-gradient-to-br from-indigo-500 to-amber-500 rounded-2xl flex items-center justify-center font-bold text-xl text-white shadow-xl shadow-indigo-500/10 mb-6">
            KE
        </div>

        <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight bg-clip-text text-transparent bg-gradient-to-r from-white via-slate-100 to-slate-400 mb-3">
            PORTAFOLIO
        </h1>
        <p class="text-indigo-400 text-xs md:text-sm font-semibold uppercase tracking-[0.25em] mb-3">
            Kevin Eduardo Sanches Velandia
        </p>
        <p class="text-slate-400 max-w-lg mx-auto text-sm md:text-base font-light leading-relaxed">
            Explora mis proyectos y repositorios clasificados por enfoque técnico. Presiona una sección para ver los accesos.
        </p>
    </header>

    <!-- Sección de Enfoques con Desplegables -->
    <main class="w-full max-w-4xl mx-auto my-10 md:my-16">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 items-start">
            
            <!-- ENFOQUE 1: VIDEOJUEGOS -->
            <div id="card-gaming" class="glass-card rounded-[2rem] p-8 cursor-pointer group hover:border-amber-500/30" onclick="toggleDropdown('card-gaming')">
                <div class="flex justify-between items-start mb-6">
                    <div class="w-12 h-12 bg-amber-500/10 rounded-xl flex items-center justify-center border border-amber-500/20 group-hover:bg-amber-500/20 transition-all duration-300">
                        <!-- Icono de Control de Consola SVG -->
                        <svg class="w-6 h-6 text-amber-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M15 5v2m0 4v2m0 4v2M5 5a2 2 0 00-2 2v3a2 2 0 110 4v3a2 2 0 002 2h14a2 2 0 002-2v-3a2 2 0 110-4V7a2 2 0 00-2-2H5z"></path>
                        </svg>
                    </div>
                    <!-- Indicador Desplegable -->
                    <span class="chevron-icon text-amber-400 p-2 bg-white/5 rounded-full border border-white/5 group-hover:bg-white/10">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
                        </svg>
                    </span>
                </div>
                
                <h2 class="text-xl md:text-2xl font-bold text-white mb-2 group-hover:text-amber-300 transition-colors">
                    Desarrollo de Videojuegos
                </h2>
                <p class="text-slate-400 text-sm leading-relaxed font-light mb-4">
                    Diseño de mecánicas interactivas, creación de mundos e integración de interfaces fluidas. Presiona para abrir enlaces de distribución.
                </p>

                <!-- Enlaces desplegables -->
                <div class="dropdown-content pt-4 border-t border-slate-800/80 space-y-2.5">
                    <a href="https://github.com/edwarzzzedzdev-collab" target="_blank" rel="noopener noreferrer" class="flex items-center justify-between p-3.5 rounded-2xl bg-slate-900/40 hover:bg-amber-500/10 border border-white/5 hover:border-amber-500/20 transition-all text-sm font-medium">
                        <span class="flex items-center gap-3">
                            <!-- Icono de GitHub SVG -->
                            <svg class="w-5 h-5 text-amber-400" fill="currentColor" viewBox="0 0 24 24"><path fill-rule="evenodd" clip-rule="evenodd" d="M12 2C6.477 2 2 6.477 2 12c0 4.42 2.865 8.166 6.839 9.489.5.092.682-.217.682-.483 0-.237-.008-.866-.013-1.7-2.782.603-3.369-1.34-3.369-1.34-.454-1.156-1.11-1.464-1.11-1.464-.908-.62.069-.608.069-.608 1.003.07 1.531 1.03 1.531 1.03.892 1.529 2.341 1.087 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.11-4.555-4.943 0-1.091.39-1.984 1.029-2.683-.103-.253-.446-1.27.098-2.647 0 0 .84-.269 2.75 1.025A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.294 2.747-1.025 2.747-1.025.546 1.377.203 2.394.1 2.647.64.699 1.028 1.592 1.028 2.683 0 3.842-2.339 4.687-4.566 4.935.359.309.678.919.678 1.852 0 1.336-.012 2.415-.012 2.743 0 .267.18.579.688.481C19.137 20.162 22 16.418 22 12c0-5.523-4.477-10-10-10z"/></svg>
                            <span>GitHub Colaborativo</span>
                        </span>
                        <span class="text-amber-400 text-xs flex items-center gap-1">Visitar <span class="font-bold">&rarr;</span></span>
                    </a>
                    <a href="https://edwarzzzedz.itch.io" target="_blank" rel="noopener noreferrer" class="flex items-center justify-between p-3.5 rounded-2xl bg-slate-900/40 hover:bg-amber-500/10 border border-white/5 hover:border-amber-500/20 transition-all text-sm font-medium">
                        <span class="flex items-center gap-3">
                            <!-- Icono de Itch.io SVG -->
                            <svg class="w-5 h-5 text-amber-400" fill="currentColor" viewBox="0 0 24 24">
                                <path d="M11.232.146a2.031 2.031 0 0 0-2.464 0l-8 5.6A1.97 1.97 0 0 0 0 7.398V17a7 7 0 0 0 7 7h10a7 7 0 0 0 7-7V7.398a1.97 1.97 0 0 0-.768-1.652zm-.504 5.373a1.5 1.5 0 1 1 2.544 0 1.5 1.5 0 0 1-2.544 0zm-5 4a1.5 1.5 0 1 1 0-3 1.5 1.5 0 0 1 0 3zm12.5.5a1.5 1.5 0 1 1 0-3 1.5 1.5 0 0 1 0 3z"/>
                            </svg>
                            <span>Itch.io (Prototipos)</span>
                        </span>
                        <span class="text-amber-400 text-xs flex items-center gap-1">Jugar <span class="font-bold">&rarr;</span></span>
                    </a>
                    <a href="https://play.google.com/store/apps/developer?id=Edwarzzz_EDZDEV&hl=es_CO" target="_blank" rel="noopener noreferrer" class="flex items-center justify-between p-3.5 rounded-2xl bg-slate-900/40 hover:bg-amber-500/10 border border-white/5 hover:border-amber-500/20 transition-all text-sm font-medium">
                        <span class="flex items-center gap-3">
                            <!-- Icono de Play Store SVG -->
                            <svg class="w-5 h-5 text-amber-400" fill="currentColor" viewBox="0 0 24 24">
                                <path d="M17.523 15.3l-2.038-2.038L3.13 23.953c.47.41 1.13.447 1.74.13l12.653-7.3a1.865 1.865 0 0 0 0-1.483zM18.8 14.56a1.865 1.865 0 0 0 0-1.12l-2.52-1.45-2.27 2.27 2.27 2.27zm-5.74-2.29L3.13.047a1.86 1.86 0 0 0-1.74.13L11.022 10.82l2.038 1.45zm-1.18.84a1.8 1.8 0 0 0-.01.01l.01-.01z"/>
                            </svg>
                            <span>Google Play Store</span>
                        </span>
                        <span class="text-amber-400 text-xs flex items-center gap-1">Ver Apps <span class="font-bold">&rarr;</span></span>
                    </a>
                </div>
            </div>

            <!-- ENFOQUE 2: PROYECTOS CORPORATIVOS -->
            <div id="card-pro" class="glass-card rounded-[2rem] p-8 cursor-pointer group hover:border-indigo-500/30" onclick="toggleDropdown('card-pro')">
                <div class="flex justify-between items-start mb-6">
                    <div class="w-12 h-12 bg-indigo-500/10 rounded-xl flex items-center justify-center border border-indigo-500/20 group-hover:bg-indigo-500/20 transition-all duration-300">
                        <!-- Icono de Código SVG -->
                        <svg class="w-6 h-6 text-indigo-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"></path>
                        </svg>
                    </div>
                    <!-- Indicador Desplegable -->
                    <span class="chevron-icon text-indigo-400 p-2 bg-white/5 rounded-full border border-white/5 group-hover:bg-white/10">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
                        </svg>
                    </span>
                </div>
                
                <h2 class="text-xl md:text-2xl font-bold text-white mb-2 group-hover:text-indigo-300 transition-colors">
                    Soluciones & Proyectos Digitales
                </h2>
                <p class="text-slate-400 text-sm leading-relaxed font-light mb-4">
                    Sistemas web eficientes, desarrollo backend y software empresarial a medida. Presiona para abrir mi repositorio principal.
                </p>

                <!-- Enlaces desplegables -->
                <div class="dropdown-content pt-4 border-t border-slate-800/80 space-y-2.5">
                    <a href="https://github.com/Kevin-Eduardo-Sanchez-V" target="_blank" rel="noopener noreferrer" class="flex items-center justify-between p-3.5 rounded-2xl bg-slate-900/40 hover:bg-indigo-500/10 border border-white/5 hover:border-indigo-500/20 transition-all text-sm font-medium">
                        <span class="flex items-center gap-3">
                            <!-- Icono de GitHub SVG -->
                            <svg class="w-5 h-5 text-indigo-400" fill="currentColor" viewBox="0 0 24 24"><path fill-rule="evenodd" clip-rule="evenodd" d="M12 2C6.477 2 2 6.477 2 12c0 4.42 2.865 8.166 6.839 9.489.5.092.682-.217.682-.483 0-.237-.008-.866-.013-1.7-2.782.603-3.369-1.34-3.369-1.34-.454-1.156-1.11-1.464-1.11-1.464-.908-.62.069-.608.069-.608 1.003.07 1.531 1.03 1.531 1.03.892 1.529 2.341 1.087 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.11-4.555-4.943 0-1.091.39-1.984 1.029-2.683-.103-.253-.446-1.27.098-2.647 0 0 .84-.269 2.75 1.025A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.294 2.747-1.025 2.747-1.025.546 1.377.203 2.394.1 2.647.64.699 1.028 1.592 1.028 2.683 0 3.842-2.339 4.687-4.566 4.935.359.309.678.919.678 1.852 0 1.336-.012 2.415-.012 2.743 0 .267.18.579.688.481C19.137 20.162 22 16.418 22 12c0-5.523-4.477-10-10-10z"/></svg>
                            <span>GitHub Profesional</span>
                        </span>
                        <span class="text-indigo-400 text-xs flex items-center gap-1">Visitar <span class="font-bold">&rarr;</span></span>
                    </a>
                </div>
            </div>

        </div>
    </main>

    <!-- Pie de página con Enlaces Directos -->
    <footer class="w-full max-w-4xl mx-auto border-t border-slate-800/20 pt-8 pb-4 text-center">
        <div class="flex flex-wrap justify-center gap-6 text-xs md:text-sm text-slate-500 font-medium mb-4">
            <a href="https://github.com/Kevin-Eduardo-Sanchez-V" target="_blank" rel="noopener noreferrer" class="hover:text-indigo-400 transition-colors flex items-center gap-1.5">
                <span class="w-1.5 h-1.5 bg-slate-600 rounded-full"></span> GitHub Profesional
            </a>
            <a href="https://github.com/edwarzzzedzdev-collab" target="_blank" rel="noopener noreferrer" class="hover:text-amber-400 transition-colors flex items-center gap-1.5">
                <span class="w-1.5 h-1.5 bg-slate-600 rounded-full"></span> GitHub Gaming
            </a>
        </div>
        <p class="text-[11px] text-slate-600 tracking-wider">
            &copy; 2026 KEVIN EDUARDO SANCHES VELANDIA. TODOS LOS DERECHOS RESERVADOS.
        </p>
    </footer>

    <!-- Script de Control del Desplegable (Cálculo Dinámico de Altura) -->
    <script>
        function toggleDropdown(cardId) {
            const card = document.getElementById(cardId);
            const content = card.querySelector('.dropdown-content');
            
            // Si el clic ocurrió directamente dentro de un enlace, prevenimos alternar el estado
            if (event.target.closest('a')) {
                return;
            }

            // Alternar estado activo en la tarjeta
            const isActive = card.classList.toggle('dropdown-active');

            // Calcular y asignar la altura dinámicamente para lograr una transición ultra fluida
            if (isActive) {
                content.style.maxHeight = content.scrollHeight + "px";
                content.style.marginTop = "1rem";
            } else {
                content.style.maxHeight = "0px";
                content.style.marginTop = "0px";
            }

            // Opcional: Cerrar la otra tarjeta si está abierta
            const otherCardId = cardId === 'card-gaming' ? 'card-pro' : 'card-gaming';
            const otherCard = document.getElementById(otherCardId);
            if (otherCard.classList.contains('dropdown-active')) {
                otherCard.classList.remove('dropdown-active');
                const otherContent = otherCard.querySelector('.dropdown-content');
                otherContent.style.maxHeight = "0px";
                otherContent.style.marginTop = "0px";
            }
        }
    </script>

</body>
</html>
