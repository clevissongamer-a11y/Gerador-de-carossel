<!DOCTYPE html>
<html lang="pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BHC Hair Studio • Editor Avançado</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <script src="https://cdn.jsdelivr.net/npm/html2canvas@1.4.1/dist/html2canvas.min.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;0,700;1,400&amp;family=Playfair+Display:wght@400;500;600&amp;family=Poppins:wght@300;400;500;600&amp;display=swap');
        
        body { font-family: 'Poppins', system_ui, sans-serif; }
        .serif { font-family: 'Cormorant Garamond', 'Playfair Display', Georgia, serif; }
        
        .studio-slide {
            box-shadow: 0 25px 50px -12px rgb(0 0 0 / 0.6);
            cursor: default;
        }
        
        .sidebar-item.active {
            background-color: #1a1a1a;
            border-left: 3px solid #D4B06A;
        }
        
        .text-layer {
            transition: all 0.05s ease;
        }
        
        .draggable-text {
            cursor: move;
            user-select: none;
        }
        
        .luxury-text {
            text-shadow: 0 2px 10px rgba(0, 0, 0, 0.6);
        }

        .editor-panel {
            scrollbar-width: thin;
            scrollbar-color: #333 #111;
        }

        .prompt-card {
            transition: all 0.1s ease;
        }

        .prompt-card:hover {
            border-color: #D4B06A;
            transform: translateY(-1px);
        }

        .control-label {
            font-size: 10px;
            font-weight: 600;
            letter-spacing: 0.5px;
            text-transform: uppercase;
        }

        .studio-slide .text-content {
            text-shadow: 0 1px 4px rgba(0,0,0,0.5);
        }

        .text-control-group {
            background: #111;
            border: 1px solid #222;
            border-radius: 12px;
            padding: 12px;
        }

        .slider-label {
            font-size: 10px;
            font-weight: 500;
            color: #888;
        }

        /* === MOBILE RESPONSIVE === */
        @media (max-width: 1023px) {
            .studio-slide {
                width: 100% !important;
                max-width: 320px !important;
                height: auto !important;
                aspect-ratio: 4 / 5;
            }
            
            #slide-canvas {
                width: 100% !important;
                max-width: 320px !important;
                height: auto !important;
                aspect-ratio: 4 / 5;
                margin: 0 auto;
            }
            
            #sidebar-panel, #editor-panel {
                display: none;
            }
            
            #preview-panel {
                display: flex;
            }
            
            /* Make text layer more touch friendly on small screens */
            .text-layer {
                padding: 16px 14px !important;
            }
            
            /* Compact controls */
            .control-label {
                font-size: 9px;
            }
            
            .text-control-group {
                padding: 10px;
            }
        }
        
        .mobile-tab-active {
            background-color: #D4B06A !important;
            color: #0a0a0a !important;
            font-weight: 800;
        }

        /* Desktop default preview size */
        #slide-canvas {
            width: 420px;
            height: 525px;
        }
    </style>
</head>
<body class="bg-[#0a0a0a] text-slate-200">
    <!-- Top Bar -->
    <div class="bg-[#111111] border-b border-[#222222] px-6 py-3 flex items-center justify-between">
        <div class="flex items-center gap-3">
            <div class="flex items-center gap-2">
                <div class="bg-gradient-to-tr from-[#D4B06A] to-[#A67C3D] p-2 rounded-xl text-[#0a0a0a]">
                    <i class="fa-solid fa-gem"></i>
                </div>
                <span class="font-extrabold text-lg">BHC Hair Studio</span>
            </div>
            <div class="px-3 py-1 bg-[#1a1a1a] rounded-full text-xs text-[#D4B06A] font-medium">EDITOR PRO</div>
        </div>
        
        <div class="flex items-center gap-3">
            <button onclick="saveProject()" class="px-4 py-2 text-sm font-medium flex items-center gap-2 bg-[#1a1a1a] hover:bg-[#222] rounded-xl border border-[#333]">
                <i class="fa-solid fa-save"></i>
                <span>Salvar Projeto</span>
            </button>
            <button onclick="exportCurrentSlide()" class="px-4 py-2 text-sm font-extrabold flex items-center gap-2 bg-[#D4B06A] text-[#0a0a0a] hover:brightness-110 rounded-xl">
                <i class="fa-solid fa-download"></i>
                <span>Exportar PNG</span>
            </button>
            <button onclick="exportAllSlides()" class="px-4 py-2 text-sm font-medium flex items-center gap-2 bg-[#1a1a1a] hover:bg-[#222] rounded-xl border border-[#333]">
                <i class="fa-solid fa-images"></i>
                <span>Exportar Tudo</span>
            </button>
        </div>
    </div>

    <!-- MOBILE TABS: CARROSSEL / PREVIEW / EDITAR (only on phone) -->
    <div id="mobile-tabs" class="lg:hidden bg-[#111111] border-b border-[#222222] px-1 py-1 flex text-xs font-medium">
        <button onclick="switchMobileTab('carousel')" id="tab-carousel"
                class="flex-1 py-2 rounded-lg text-center text-slate-300 hover:text-white transition-colors">CARROSSEL</button>
        <button onclick="switchMobileTab('preview')" id="tab-preview"
                class="flex-1 py-2 rounded-lg text-center text-slate-300 hover:text-white transition-colors bg-[#D4B06A] text-[#0a0a0a] font-extrabold">PREVIEW</button>
        <button onclick="switchMobileTab('editar')" id="tab-editar"
                class="flex-1 py-2 rounded-lg text-center text-slate-300 hover:text-white transition-colors">EDITAR</button>
    </div>

    <div class="flex h-[calc(100vh-57px)] flex-col lg:flex-row" id="main-container">
        
        <!-- LEFT SIDEBAR: SLIDES LIST -->
        <div id="sidebar-panel" class="lg:w-64 w-full bg-[#111111] border-r border-[#222222] flex flex-col">
            <div class="p-4 border-b border-[#222222]">
                <div class="flex items-center justify-between">
                    <span class="font-bold text-sm tracking-wider">CARROSSEL</span>
                    <button onclick="addNewSlide()" class="px-3 py-1 text-xs font-bold bg-[#D4B06A] text-[#0a0a0a] rounded-lg flex items-center gap-1.5 hover:brightness-105">
                        <i class="fa-solid fa-plus"></i>
                        <span>Novo</span>
                    </button>
                </div>
            </div>
            
            <div class="flex-1 overflow-auto p-3 space-y-1.5" id="slides-list">
                <!-- Populated by JS -->
            </div>
            
            <div class="p-3 border-t border-[#222222]">
                <button onclick="generateFullCarousel()" class="w-full py-2 text-xs font-bold bg-[#1a1a1a] hover:bg-[#222] border border-[#333] rounded-xl flex items-center justify-center gap-2">
                    <i class="fa-solid fa-magic"></i>
                    <span>Gerar Carrossel com IA</span>
                </button>
            </div>
        </div>
        
        <!-- CENTER: LARGE PREVIEW -->
        <div id="preview-panel" class="flex-1 flex flex-col bg-[#0a0a0a]">
            <div class="px-6 py-3 border-b border-[#222222] flex items-center justify-between">
                <div class="flex items-center gap-4">
                    <span class="text-sm font-medium">Visualização • 4:5</span>
                    <span id="slide-counter" class="text-xs bg-[#1a1a1a] px-2.5 py-0.5 rounded-full">1 / 5</span>
                </div>
                
                <div class="flex items-center gap-2">
                    <!-- Mobile IA button -->
                    <button onclick="generateBeautifulTexts()" 
                            class="lg:hidden px-3 py-1 bg-[#D4B06A] text-[#0a0a0a] text-xs font-extrabold rounded-lg flex items-center gap-1.5">
                        <i class="fa-solid fa-magic text-xs"></i>
                        <span>IA</span>
                    </button>
                    
                    <button onclick="prevSlide()" class="px-3 py-1.5 bg-[#1a1a1a] hover:bg-[#222] rounded-lg transition-colors"><i class="fa-solid fa-chevron-left"></i></button>
                    <button onclick="nextSlide()" class="px-3 py-1.5 bg-[#1a1a1a] hover:bg-[#222] rounded-lg transition-colors"><i class="fa-solid fa-chevron-right"></i></button>
                </div>
            </div>
            
            <div class="flex-1 flex items-center justify-center p-4 lg:p-8 bg-[#0a0a0a] preview-inner" style="min-height: 420px;">
                <div id="slide-canvas" 
                     class="studio-slide relative overflow-hidden rounded-2xl border border-[#222222]"
                     style="background: #111111;">
                    
                    <!-- Background Image -->
                    <div id="slide-background" 
                         class="absolute inset-0 bg-cover bg-center transition-all"
                         style="background-size: 100%; background-position: 50% 50%;"></div>
                    
                    <!-- Text Overlay Layer -->
                    <div id="text-layer" 
                         class="text-layer absolute draggable-text"
                         style="top: 22%; left: 7%; width: 86%; padding: 20px 18px; box-sizing: border-box;">
                        
                        <div id="slide-content" class="text-content">
                            <!-- Populated dynamically -->
                        </div>
                    </div>
                    
                    <!-- Brand Footer - fixed at bottom (editable) -->
                    <div id="brand-footer" 
                         class="absolute left-0 right-0 flex justify-center z-30 pointer-events-auto"
                         style="bottom: 14px;">
                        <div id="brand-text" 
                             class="brand-footer-text px-4 py-px text-[11px] font-medium tracking-[3.5px] cursor-move select-none"
                             style="color: #D4B06A; text-shadow: 0 1px 4px rgba(0,0,0,0.7);">
                            BHC HAIR
                        </div>
                    </div>
                    
                    <!-- Subtle overlay for readability (optional) -->
                    <div id="text-overlay-gradient" class="absolute inset-0 pointer-events-none" 
                         style="background: linear-gradient(to bottom, rgba(0,0,0,0.1) 0%, rgba(0,0,0,0.15) 60%, rgba(0,0,0,0.3) 100%);"></div>
                </div>
            </div>
            
            <div class="px-6 py-3 border-t border-[#222222] bg-[#111111] flex items-center justify-center gap-2 text-xs">
                <div class="flex items-center gap-1.5 text-[#D4B06A]">
                    <i class="fa-solid fa-info-circle"></i>
                    <span class="font-medium">Arraste o texto para reposicionar • Use os controles à direita</span>
                </div>
            </div>
        </div>
        
        <!-- RIGHT PANEL: FULL EDITOR -->
        <div id="editor-panel" class="w-full lg:w-80 bg-[#111111] border-l border-[#222222] flex flex-col">
            <div class="p-4 border-b border-[#222222]">
                <span class="font-bold text-sm tracking-wider">EDITAR LÂMINA</span>
            </div>
            
            <div class="flex-1 overflow-auto editor-panel p-4 space-y-6">
                
                <!-- TEXTOS -->
                <div>
                    <div class="flex items-center justify-between mb-2">
                        <div class="text-xs font-medium text-slate-400">TEXTOS</div>
                        <button onclick="generateBeautifulTexts()" 
                                class="text-[10px] px-2.5 py-1 bg-[#D4B06A] text-[#0a0a0a] font-bold rounded-lg flex items-center gap-1 hover:brightness-105">
                            <i class="fa-solid fa-magic text-xs"></i>
                            <span class="font-extrabold">IA</span>
                        </button>
                    </div>
                    
                    <div class="space-y-3">
                        <div>
                            <label class="control-label text-slate-400">Título</label>
                            <input id="edit-title" oninput="updateCurrentSlide()" 
                                   class="w-full bg-[#1a1a1a] border border-[#333] px-3 py-2 text-sm rounded-xl focus:border-[#D4B06A]">
                        </div>
                        
                        <div>
                            <label class="control-label text-slate-400">Subtítulo</label>
                            <input id="edit-subtitle" oninput="updateCurrentSlide()" 
                                   class="w-full bg-[#1a1a1a] border border-[#333] px-3 py-2 text-sm rounded-xl focus:border-[#D4B06A]">
                        </div>
                        
                        <div>
                            <label class="control-label text-slate-400">Corpo do texto</label>
                            <textarea id="edit-body" oninput="updateCurrentSlide()" rows="3" 
                                      class="w-full bg-[#1a1a1a] border border-[#333] px-3 py-2 text-sm rounded-xl focus:border-[#D4B06A]"></textarea>
                        </div>
                    </div>
                </div>
                
                <!-- TEXT ADJUSTMENTS - ALL OPTIONS -->
                <div class="text-control-group">
                    <div class="text-xs font-medium text-slate-400 mb-3 flex items-center justify-between">
                        <span>AJUSTES DE TEXTO</span>
                        <button onclick="resetAllTextSettings()" class="text-[10px] text-[#D4B06A] hover:underline">Resetar</button>
                    </div>
                    
                    <!-- Color -->
                    <div class="mb-3">
                        <label class="control-label text-slate-400">Cor do Texto</label>
                        <div class="flex items-center gap-2 mt-1.5">
                            <input type="color" id="text-color" value="#ffffff" 
                                   class="w-9 h-9 bg-transparent border border-[#333] rounded-xl cursor-pointer p-0.5" 
                                   onchange="updateCurrentSlide()">
                            
                            <div class="flex gap-1 flex-wrap">
                                <button onclick="setTextColor('#ffffff')" class="w-6 h-6 bg-white border border-slate-300 rounded-md" title="Branco"></button>
                                <button onclick="setTextColor('#D4B06A')" class="w-6 h-6 bg-[#D4B06A] border border-[#A67C3D] rounded-md" title="Dourado"></button>
                                <button onclick="setTextColor('#E8D5B7')" class="w-6 h-6 bg-[#E8D5B7] border border-[#C9A26A] rounded-md" title="Champanhe"></button>
                                <button onclick="setTextColor('#000000')" class="w-6 h-6 bg-black border border-[#444] rounded-md" title="Preto"></button>
                                <button onclick="setTextColor('#C5A25F')" class="w-6 h-6 bg-[#C5A25F] border border-[#8A6F3C] rounded-md" title="Ouro escuro"></button>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Position -->
                    <div class="mb-3">
                        <label class="control-label text-slate-400">Posição (X / Y)</label>
                        <div class="grid grid-cols-2 gap-3 mt-1.5">
                            <div>
                                <div class="flex justify-between items-center mb-1">
                                    <span class="slider-label">Vertical</span>
                                    <span id="text-top-value" class="text-xs font-mono text-[#D4B06A]">22%</span>
                                </div>
                                <input type="range" id="text-top-slider" min="3" max="75" step="1" value="22" 
                                       class="w-full accent-[#D4B06A]" oninput="updateTextPosition()">
                            </div>
                            <div>
                                <div class="flex justify-between items-center mb-1">
                                    <span class="slider-label">Horizontal</span>
                                    <span id="text-left-value" class="text-xs font-mono text-[#D4B06A]">7%</span>
                                </div>
                                <input type="range" id="text-left-slider" min="0" max="55" step="1" value="7" 
                                       class="w-full accent-[#D4B06A]" oninput="updateTextPosition()">
                            </div>
                        </div>
                        <div class="mt-1 flex gap-2">
                            <button onclick="centerText()" class="flex-1 text-[10px] py-1 bg-[#1a1a1a] hover:bg-[#222] rounded-lg border border-[#333] text-xs">Centralizar</button>
                            <button onclick="resetTextPosition()" class="flex-1 text-[10px] py-1 bg-[#1a1a1a] hover:bg-[#222] rounded-lg border border-[#333] text-xs">Padrão</button>
                        </div>
                    </div>
                    
                    <!-- Size & Scale -->
                    <div class="mb-3">
                        <label class="control-label text-slate-400">Tamanho do Texto</label>
                        <div class="flex items-center gap-3 mt-1">
                            <input type="range" id="text-size-slider" min="60" max="160" value="100" step="5"
                                   class="flex-1 accent-[#D4B06A]" oninput="updateTextSettings()">
                            <span id="text-size-value" class="text-xs w-9 text-right font-mono text-[#D4B06A]">100%</span>
                        </div>
                    </div>
                    
                    <!-- Alignment -->
                    <div class="mb-3">
                        <label class="control-label text-slate-400">Alinhamento</label>
                        <div class="flex gap-1 mt-1">
                            <button onclick="setTextAlignment('left')" id="align-left"
                                    class="flex-1 text-xs py-1.5 rounded-lg bg-[#1a1a1a] hover:bg-[#222] border border-[#333] flex justify-center items-center">
                                <i class="fa-solid fa-align-left"></i>
                            </button>
                            <button onclick="setTextAlignment('center')" id="align-center"
                                    class="flex-1 text-xs py-1.5 rounded-lg bg-[#D4B06A] text-black flex justify-center items-center">
                                <i class="fa-solid fa-align-center"></i>
                            </button>
                            <button onclick="setTextAlignment('right')" id="align-right"
                                    class="flex-1 text-xs py-1.5 rounded-lg bg-[#1a1a1a] hover:bg-[#222] border border-[#333] flex justify-center items-center">
                                <i class="fa-solid fa-align-right"></i>
                            </button>
                        </div>
                    </div>
                    
                    <!-- Text Opacity -->
                    <div class="mb-3">
                        <label class="control-label text-slate-400">Opacidade do Texto</label>
                        <div class="flex items-center gap-3 mt-1">
                            <input type="range" id="text-opacity-slider" min="10" max="100" value="100" step="5"
                                   class="flex-1 accent-[#D4B06A]" oninput="updateTextSettings()">
                            <span id="text-opacity-value" class="text-xs w-9 text-right font-mono text-[#D4B06A]">100%</span>
                        </div>
                    </div>
                    
                    <!-- Advanced -->
                    <div class="grid grid-cols-2 gap-3">
                        <!-- Letter Spacing -->
                        <div>
                            <label class="control-label text-slate-400">Espaçamento</label>
                            <div class="flex items-center gap-2 mt-1">
                                <input type="range" id="letter-spacing-slider" min="0" max="8" value="1" step="0.5"
                                       class="flex-1 accent-[#D4B06A]" oninput="updateTextSettings()">
                                <span id="letter-spacing-value" class="text-xs w-6 text-right font-mono text-[#D4B06A]">1</span>
                            </div>
                        </div>
                        
                        <!-- Text Shadow -->
                        <div>
                            <label class="control-label text-slate-400">Sombra</label>
                            <div class="flex items-center gap-2 mt-1">
                                <button onclick="toggleTextShadow()" id="shadow-toggle"
                                        class="flex-1 text-[10px] px-2 py-1 bg-[#1a1a1a] hover:bg-[#222] rounded-lg border border-[#333]">
                                    <span id="shadow-status">ON</span>
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- RODAPÉ / BRAND (BHC HAIR) -->
                <div class="pt-2 border-t border-[#222]">
                    <div class="text-xs font-medium text-slate-400 mb-2 flex items-center justify-between">
                        <span>RODAPÉ (BHC HAIR)</span>
                        <button onclick="resetBrand()" class="text-[9px] text-[#D4B06A] hover:underline">Reset</button>
                    </div>
                    
                    <div class="space-y-2.5">
                        <!-- Brand Text -->
                        <div>
                            <label class="control-label text-slate-400">Texto do rodapé</label>
                            <input id="brand-text-input" oninput="updateBrand()" 
                                   class="w-full bg-[#1a1a1a] border border-[#333] px-3 py-1.5 text-sm rounded-xl" 
                                   placeholder="BHC HAIR">
                        </div>
                        
                        <div class="grid grid-cols-2 gap-2">
                            <!-- Brand Color -->
                            <div>
                                <label class="control-label text-slate-400">Cor</label>
                                <div class="flex gap-1 mt-1">
                                    <input type="color" id="brand-color" value="#D4B06A" 
                                           class="w-7 h-7 bg-transparent border border-[#333] rounded cursor-pointer" 
                                           onchange="updateBrand()">
                                    <button onclick="setBrandColor('#D4B06A')" class="px-1.5 text-[9px] bg-[#D4B06A] text-black rounded">Dourado</button>
                                </div>
                            </div>
                            
                            <!-- Brand Size -->
                            <div>
                                <div class="flex justify-between text-[10px]">
                                    <span class="text-slate-400">Tamanho</span>
                                    <span id="brand-size-value" class="font-mono text-[#D4B06A]">11px</span>
                                </div>
                                <input type="range" id="brand-size-slider" min="8" max="18" step="0.5" value="11" 
                                       class="w-full accent-[#D4B06A]" oninput="updateBrand()">
                            </div>
                        </div>
                        
                        <!-- Brand Position (bottom) -->
                        <div>
                            <div class="flex justify-between text-[10px]">
                                <span class="text-slate-400">Posição (do fundo)</span>
                                <span id="brand-bottom-value" class="font-mono text-[#D4B06A]">14px</span>
                            </div>
                            <input type="range" id="brand-bottom-slider" min="2" max="60" step="1" value="14" 
                                   class="w-full accent-[#D4B06A]" oninput="updateBrand()">
                        </div>
                    </div>
                </div>
                
                <!-- BACKGROUND IMAGE -->
                <div>
                    <div class="text-xs font-medium text-slate-400 mb-2">IMAGEM DE FUNDO</div>
                    
                    <div class="space-y-3">
                        <label class="flex items-center justify-center border border-dashed border-[#333] hover:border-[#D4B06A] rounded-xl py-3 cursor-pointer text-xs font-medium transition-colors">
                            <div class="text-center">
                                <i class="fa-solid fa-image mb-1 text-[#D4B06A]"></i>
                                <div>Upload Imagem (Gemini / Foto)</div>
                            </div>
                            <input type="file" id="bg-upload" accept="image/*" class="hidden" onchange="setBackgroundImage(event)">
                        </label>
                        
                        <!-- Image Controls -->
                        <div class="space-y-2">
                            <div>
                                <div class="flex justify-between text-xs mb-1">
                                    <span class="text-slate-400">Zoom</span>
                                    <span id="zoom-value" class="font-mono text-[#D4B06A]">100%</span>
                                </div>
                                <input type="range" id="zoom-slider" min="40" max="220" value="100" step="5" 
                                       class="w-full accent-[#D4B06A]" oninput="updateImageSettings()">
                            </div>
                            
                            <div class="grid grid-cols-2 gap-2">
                                <div>
                                    <div class="flex justify-between text-xs mb-1">
                                        <span class="text-slate-400">X</span>
                                        <span id="pos-x-value" class="font-mono text-[#D4B06A]">50%</span>
                                    </div>
                                    <input type="range" id="pos-x-slider" min="0" max="100" value="50" 
                                           class="w-full accent-[#D4B06A]" oninput="updateImageSettings()">
                                </div>
                                <div>
                                    <div class="flex justify-between text-xs mb-1">
                                        <span class="text-slate-400">Y</span>
                                        <span id="pos-y-value" class="font-mono text-[#D4B06A]">50%</span>
                                    </div>
                                    <input type="range" id="pos-y-slider" min="0" max="100" value="50" 
                                           class="w-full accent-[#D4B06A]" oninput="updateImageSettings()">
                                </div>
                            </div>
                            
                            <!-- Image Opacity -->
                            <div>
                                <div class="flex justify-between text-xs mb-1">
                                    <span class="text-slate-400">Opacidade</span>
                                    <span id="opacity-value" class="font-mono text-[#D4B06A]">100%</span>
                                </div>
                                <input type="range" id="opacity-slider" min="0" max="100" value="100" step="5" 
                                       class="w-full accent-[#D4B06A]" oninput="updateImageSettings()">
                            </div>
                        </div>
                        
                        <div class="flex gap-2">
                            <button onclick="resetImagePosition()" class="flex-1 text-xs py-1.5 bg-[#1a1a1a] hover:bg-[#222] border border-[#333] rounded-lg">Resetar Posição</button>
                            <button onclick="removeBackground()" class="flex-1 text-xs py-1.5 bg-red-900/30 hover:bg-red-900/40 border border-red-900/30 text-red-300 rounded-lg">Remover</button>
                        </div>
                    </div>
                </div>
                
                <!-- PROMPT GENERATOR - CRITICAL -->
                <div class="pt-3 border-t border-[#222]">
                    <div class="flex items-center justify-between mb-2">
                        <div>
                            <span class="text-xs font-medium text-slate-400">PROMPTS PARA FUNDO</span>
                            <span class="text-[10px] bg-emerald-900/50 text-emerald-300 px-1.5 py-px rounded ml-1 font-bold">SÓ IMAGEM</span>
                        </div>
                        <button onclick="generateUniquePrompts()" 
                                class="text-[10px] px-2.5 py-1 bg-emerald-900/70 hover:bg-emerald-800 text-emerald-300 font-bold rounded-lg flex items-center gap-1">
                            <i class="fa-solid fa-sync text-xs"></i>
                            <span>Gerar</span>
                        </button>
                    </div>
                    
                    <div id="prompts-container" class="space-y-2 max-h-[190px] overflow-auto pr-1 text-xs">
                        <!-- Prompts populated dynamically -->
                    </div>
                    
                    <div class="text-[10px] text-center text-emerald-300/90 mt-1.5 bg-emerald-950/40 border border-emerald-900/40 py-1.5 rounded-lg">
                        <strong>⚠️ IMPORTANTE:</strong> Gere no Gemini <strong>APENAS A IMAGEM</strong><br>
                        <span class="font-semibold text-emerald-200">SEM TEXTO • SEM PALAVRAS • SEM TÍTULOS • SEM LETRAS</span><br>
                        <span class="text-[9px]">Copie o prompt → Cole no Gemini → Gere → Faça upload</span>
                    </div>
                </div>
                
            </div>
            
            <div class="p-3 border-t border-[#222222] bg-[#111111]">
                <div class="flex gap-2">
                    <button onclick="duplicateCurrentSlide()" class="flex-1 text-xs py-2 bg-[#1a1a1a] hover:bg-[#222] border border-[#333] rounded-xl">
                        Duplicar
                    </button>
                    <button onclick="deleteCurrentSlide()" class="flex-1 text-xs py-2 bg-red-900/20 hover:bg-red-900/30 border border-red-900/40 text-red-300 rounded-xl">
                        Excluir
                    </button>
                </div>
            </div>
        </div>
    </div>

    <script>
        let slides = [];
        let activeSlideIndex = 0;
        
        // Rich BHC Hair product data for prompts and text generation
        const PRODUCT_DATA = {
            name: "BHC Hair",
            category: "Suplemento Alimentar em Cápsulas",
            description: "Reduz a queda capilar, acelera o crescimento saudável e restaura a vitalidade dos cabelos, unhas e pele.",
            
            // === INFORMAÇÕES PROFISSIONAIS COMPLETAS ===
            benefits: [
                "Reduz a queda capilar",
                "Acelera o crescimento saudável dos fios",
                "Fortalece desde o bulbo capilar",
                "Melhora a densidade e o volume",
                "Devolve brilho e maciez natural",
                "Fortalece unhas e revitaliza a pele"
            ],
            
            composition: "Biotina (B7), MSM, Colágeno Hidrolisado, Silício Orgânico, Cisteína, Metionina, Ácido Hialurônico, Trans-Resveratrol, Vitamina E, Vitamina C, Complexo B completo (B1, B3, B5, B6, B9, B12), Vitamina D, Zinco, Ferro, Cobre, Cromo e Selênio",
            
            timeline: {
                "3-4 semanas": "Redução significativa da queda",
                "60 dias": "Crescimento acelerado + volume visível",
                "uso prolongado": "Fios mais densos, fortes e brilhantes"
            },
            
            modeOfUse: "2 cápsulas ao dia, antes das principais refeições. Uso contínuo para melhores resultados.",
            
            science: "Nutrição de dentro para fora que age diretamente no bulbo capilar, estimulando a produção de queratina e colágeno.",
            
            keyClaims: [
                "Redução da queda em até 3-4 semanas",
                "Crescimento 2x mais rápido",
                "Fios 40% mais fortes",
                "Melhora unhas e pele"
            ]
        };
        
        const PROMPT_TEMPLATES = [
            "Fotorealista editorial de luxo, fundo preto profundo elegante com partículas douradas sutis flutuando, iluminação suave e dramática, composição minimalista pura, APENAS A IMAGEM SEM NENHUM TEXTO, SEM PALAVRAS, SEM LETRAS, SEM TÍTULOS, SEM QUALQUER TEXTO, sem logos, sem elementos tipográficos, espaço negativo generoso, estilo premium BHC Hair, alta resolução, proporção 4:5 vertical",
            
            "Mulher brasileira elegante com cabelo longo brilhante e volumoso, fundo luxuoso de mármore escuro com reflexos dourados sutis, iluminação cinematográfica suave, APENAS A IMAGEM DE FUNDO SEM NENHUM TEXTO, SEM PALAVRAS, SEM LETRAS, SEM TÍTULOS, composição elegante com muito espaço negativo, estilo revista de moda, proporção 4:5",
            
            "Composição científica sofisticada: cápsulas BHC Hair magenta em close-up com partículas de vitaminas e moléculas douradas flutuando, fundo escuro texturizado elegante, luzes dramáticas, APENAS IMAGEM SEM TEXTO, SEM PALAVRAS, SEM LETRAS, SEM TÍTULOS, SEM QUALQUER TEXTO, espaço negativo ideal, alta qualidade, proporção 4:5",
            
            "Frasco de BHC Hair em pedestal de mármore preto, fundo escuro luxuoso com brilhos e partículas douradas sutis, iluminação premium sofisticada, APENAS A IMAGEM SEM NENHUM TEXTO, SEM PALAVRAS, SEM LETRAS, SEM TÍTULOS, sem elementos gráficos de texto, composição elegante de luxo, proporção 4:5",
            
            "Mulher em ritual de beleza noturno segurando frasco BHC Hair, espelho de luxo, fundo de banheiro sofisticado com iluminação quente dourada, composição fotorealista, APENAS A IMAGEM SEM NENHUM TEXTO, SEM PALAVRAS, SEM LETRAS, SEM TÍTULOS, espaço negativo na parte superior, proporção 4:5",
            
            "Close-up artístico de cabelo saudável brilhante com fundo preto profundo e detalhes dourados sutis, partículas de nutrientes flutuando, composição minimalista e elegante, APENAS A IMAGEM SEM NENHUM TEXTO, SEM PALAVRAS, SEM LETRAS, SEM TÍTULOS, perfeita para carrossel, alta resolução, proporção 4:5",
            
            "Cápsulas BHC Hair flutuando com fundo preto luxuoso e gradiente dourado sutil, estilo de produto premium, APENAS A IMAGEM SEM NENHUM TEXTO, SEM PALAVRAS, SEM LETRAS, SEM TÍTULOS, composição minimalista com espaço negativo generoso, iluminação suave e dramática, proporção 4:5",
            
            "Cena editorial de luxo: mulher com cabelo transformado em frente a um fundo de mármore escuro, luz natural suave, partículas douradas sutis, APENAS A IMAGEM SEM NENHUM TEXTO, SEM PALAVRAS, SEM LETRAS, SEM TÍTULOS, composição com muito espaço negativo, estilo BHC Hair premium, proporção 4:5"
        ];
        
        function getInitialSlides() {
            return [
                {
                    id: 1,
                    title: "SEU CABELO MERECE MAIS.",
                    subtitle: "VOCÊ SABIA?",
                    body: "Cansada da queda, fraqueza e crescimento lento? Descubra a solução definitiva.",
                    backgroundImage: null,
                    zoom: 100,
                    posX: 50,
                    posY: 50,
                    textTop: 22,
                    textLeft: 7,
                    textColor: "#ffffff",
                    imageOpacity: 100,
                    textSize: 100,
                    textAlignment: "left",
                    textOpacity: 100,
                    letterSpacing: 1,
                    textShadow: true
                },
                {
                    id: 2,
                    title: "A CIÊNCIA QUE TRANSFORMA.",
                    subtitle: "NUTRIÇÃO DE DENTRO PARA FORA",
                    body: "O BHC Hair foi desenvolvido para nutrir o bulbo capilar e restaurar a vitalidade dos fios.",
                    backgroundImage: null,
                    zoom: 100,
                    posX: 50,
                    posY: 50,
                    textTop: 18,
                    textLeft: 7,
                    textColor: "#ffffff",
                    imageOpacity: 100,
                    textSize: 100,
                    textAlignment: "left",
                    textOpacity: 100,
                    letterSpacing: 1,
                    textShadow: true
                },
                {
                    id: 3,
                    title: "RESULTADOS VISÍVEIS.",
                    subtitle: "EM POUCAS SEMANAS",
                    body: "Redução da queda • Fios mais fortes e brilhantes • Crescimento acelerado",
                    backgroundImage: null,
                    zoom: 100,
                    posX: 50,
                    posY: 50,
                    textTop: 25,
                    textLeft: 7,
                    textColor: "#ffffff",
                    imageOpacity: 100,
                    textSize: 100,
                    textAlignment: "left",
                    textOpacity: 100,
                    letterSpacing: 1.5,
                    textShadow: true
                },
                {
                    id: 4,
                    title: "FÓRMULA COMPLETA.",
                    subtitle: "INGREDIENTES PREMIUM",
                    body: "Biotina • MSM • Colágeno • Silício Orgânico • Vitaminas B • Zinco • Ferro",
                    backgroundImage: null,
                    zoom: 100,
                    posX: 50,
                    posY: 50,
                    textTop: 20,
                    textLeft: 7,
                    textColor: "#D4B06A",
                    imageOpacity: 100,
                    textSize: 100,
                    textAlignment: "left",
                    textOpacity: 100,
                    letterSpacing: 1,
                    textShadow: true
                }
            ];
        }
        
        function init() {
            loadSavedData();
            if (slides.length === 0) {
                slides = getInitialSlides();
            }
            
            // Ensure every slide has brand properties
            slides.forEach(slide => {
                if (!slide.brandText) slide.brandText = 'BHC HAIR';
                if (!slide.brandColor) slide.brandColor = '#D4B06A';
                if (!slide.brandSize) slide.brandSize = 11;
                if (!slide.brandBottom) slide.brandBottom = 14;
            });
            
            renderSlidesList();
            renderSlide();
            makeTextDraggable();
            
            // Generate initial prompts
            setTimeout(() => {
                generateUniquePrompts();
            }, 600);
            
            setInterval(saveData, 12000);
        }
        
        function loadSavedData() {
            try {
                const saved = localStorage.getItem('bhc_studio_complete_v4');
                if (saved) {
                    const data = JSON.parse(saved);
                    if (data.slides && data.slides.length > 0) slides = data.slides;
                    if (data.activeSlideIndex !== undefined) activeSlideIndex = data.activeSlideIndex;
                }
            } catch(e) {}
        }
        
        function saveData() {
            localStorage.setItem('bhc_studio_complete_v4', JSON.stringify({
                slides: slides,
                activeSlideIndex: activeSlideIndex
            }));
        }
        
        function renderSlidesList() {
            const container = document.getElementById('slides-list');
            container.innerHTML = '';
            
            slides.forEach((slide, index) => {
                const div = document.createElement('div');
                div.className = `sidebar-item flex gap-3 p-2.5 rounded-xl cursor-pointer ${index === activeSlideIndex ? 'active' : 'hover:bg-[#1a1a1a]'}`;
                
                const shortTitle = slide.title.length > 22 ? slide.title.substring(0, 22) + '...' : slide.title;
                
                div.innerHTML = `
                    <div class="w-11 h-11 bg-[#1a1a1a] rounded-lg flex-shrink-0 overflow-hidden border border-[#333]">
                        ${slide.backgroundImage ? 
                            `<img src="${slide.backgroundImage}" class="w-full h-full object-cover">` : 
                            `<div class="w-full h-full bg-gradient-to-br from-[#222] to-[#111] flex items-center justify-center text-xs text-[#D4B06A] font-bold">BHC</div>`
                        }
                    </div>
                    <div class="flex-1 min-w-0">
                        <div class="text-xs font-medium text-[#D4B06A] mb-0.5">Lâmina ${index + 1}</div>
                        <div class="text-xs leading-tight text-slate-300 line-clamp-2">${shortTitle}</div>
                    </div>
                `;
                
                div.onclick = () => {
                    activeSlideIndex = index;
                    renderSlidesList();
                    renderSlide();
                };
                
                container.appendChild(div);
            });
        }
        
        function renderSlide() {
            const canvas = document.getElementById('slide-canvas');
            const content = document.getElementById('slide-content');
            const bg = document.getElementById('slide-background');
            const textLayer = document.getElementById('text-layer');
            const slide = slides[activeSlideIndex];
            if (!slide) return;
            
            // === Background ===
            if (slide.backgroundImage) {
                bg.style.backgroundImage = `url(${slide.backgroundImage})`;
                bg.style.backgroundSize = `${slide.zoom || 100}%`;
                bg.style.backgroundPosition = `${slide.posX || 50}% ${slide.posY || 50}%`;
                bg.style.opacity = (slide.imageOpacity || 100) / 100;
            } else {
                bg.style.backgroundImage = 'linear-gradient(135deg, #1a1a1a, #0a0a0a)';
                bg.style.backgroundSize = 'cover';
                bg.style.backgroundPosition = 'center';
                bg.style.opacity = 1;
            }
            
            // === Text Layer Position ===
            textLayer.style.top = `${slide.textTop || 22}%`;
            textLayer.style.left = `${slide.textLeft || 7}%`;
            textLayer.style.width = `86%`;
            
            // === Text Styling ===
            const textColor = slide.textColor || '#ffffff';
            const textSize = slide.textSize || 100;
            const textAlign = slide.textAlignment || 'left';
            const textOpacity = slide.textOpacity || 100;
            const letterSpacing = slide.letterSpacing || 1;
            const hasShadow = slide.textShadow !== false;
            
            // Apply to the container
            textLayer.style.color = textColor;
            textLayer.style.textAlign = textAlign;
            textLayer.style.opacity = textOpacity / 100;
            
            // === Build content ===
            let html = `
                <div style="font-size: ${textSize * 0.94}%; line-height: 1.05; letter-spacing: ${letterSpacing}px; text-align: ${textAlign};">
                    ${slide.subtitle ? `<div class="text-xs tracking-[2.5px] font-medium mb-1.5" style="opacity: 0.9; color: ${textColor};">${slide.subtitle}</div>` : ''}
                    
                    <div class="serif luxury-text" style="font-size: ${textSize * 0.88}%; line-height: 1.02; font-weight: 500; margin-bottom: 13px; color: ${textColor};">
                        ${slide.title}
                    </div>
                    
                    <div style="font-size: ${textSize * 0.68}%; line-height: 1.35; opacity: 0.92; margin-bottom: 2px; color: ${textColor};">
                        ${slide.body}
                    </div>
                    

                </div>
            `;
            
            content.innerHTML = html;
            
            // Apply shadow if enabled
            const textContent = content.querySelector('.serif') || content;
            if (hasShadow) {
                textContent.style.textShadow = '0 2px 8px rgba(0,0,0,0.6), 0 1px 3px rgba(0,0,0,0.5)';
            } else {
                textContent.style.textShadow = 'none';
            }
            
            // Update counter
            document.getElementById('slide-counter').innerText = `${activeSlideIndex + 1} / ${slides.length}`;
            
            // === Brand footer (BHC HAIR at bottom) - always visible and editable ===
            const brandFooter = document.getElementById('brand-footer');
            const brandTextEl = document.getElementById('brand-text');
            if (brandFooter && brandTextEl) {
                const bText = slide.brandText || 'BHC HAIR';
                const bColor = slide.brandColor || '#D4B06A';
                const bSize = slide.brandSize || 11;
                const bBottom = slide.brandBottom || 14;

                brandTextEl.textContent = bText;
                brandTextEl.style.color = bColor;
                brandTextEl.style.fontSize = bSize + 'px';
                brandFooter.style.bottom = bBottom + 'px';
            }
            
            // Sync editor fields
            updateEditorFields();
        }
        
        function updateEditorFields() {
            const slide = slides[activeSlideIndex];
            if (!slide) return;
            
            // Basic text
            document.getElementById('edit-title').value = slide.title || '';
            document.getElementById('edit-subtitle').value = slide.subtitle || '';
            document.getElementById('edit-body').value = slide.body || '';
            
            // Color
            const colorPicker = document.getElementById('text-color');
            if (colorPicker) colorPicker.value = slide.textColor || '#ffffff';
            
            // Text position
            const topVal = slide.textTop || 22;
            const leftVal = slide.textLeft || 7;
            
            const topSlider = document.getElementById('text-top-slider');
            const leftSlider = document.getElementById('text-left-slider');
            
            if (topSlider) topSlider.value = topVal;
            if (leftSlider) leftSlider.value = leftVal;
            
            document.getElementById('text-top-value').textContent = topVal + '%';
            document.getElementById('text-left-value').textContent = leftVal + '%';
            
            // Image
            const zoom = slide.zoom || 100;
            const posX = slide.posX || 50;
            const posY = slide.posY || 50;
            const opacity = slide.imageOpacity || 100;
            
            document.getElementById('zoom-slider').value = zoom;
            document.getElementById('pos-x-slider').value = posX;
            document.getElementById('pos-y-slider').value = posY;
            document.getElementById('opacity-slider').value = opacity;
            
            document.getElementById('zoom-value').textContent = zoom + '%';
            document.getElementById('pos-x-value').textContent = posX + '%';
            document.getElementById('pos-y-value').textContent = posY + '%';
            document.getElementById('opacity-value').textContent = opacity + '%';
            
            // Advanced text settings
            const sizeSlider = document.getElementById('text-size-slider');
            const sizeVal = document.getElementById('text-size-value');
            if (sizeSlider) {
                sizeSlider.value = slide.textSize || 100;
                if (sizeVal) sizeVal.textContent = (slide.textSize || 100) + '%';
            }
            
            const opacityTextSlider = document.getElementById('text-opacity-slider');
            const opacityTextVal = document.getElementById('text-opacity-value');
            if (opacityTextSlider) {
                opacityTextSlider.value = slide.textOpacity || 100;
                if (opacityTextVal) opacityTextVal.textContent = (slide.textOpacity || 100) + '%';
            }
            
            const letterSlider = document.getElementById('letter-spacing-slider');
            const letterVal = document.getElementById('letter-spacing-value');
            if (letterSlider) {
                letterSlider.value = slide.letterSpacing || 1;
                if (letterVal) letterVal.textContent = slide.letterSpacing || 1;
            }
            
            // Alignment buttons
            updateAlignmentButtons(slide.textAlignment || 'left');
            
            // Shadow button
            const shadowBtn = document.getElementById('shadow-toggle');
            if (shadowBtn) {
                const status = document.getElementById('shadow-status');
                if (slide.textShadow === false) {
                    shadowBtn.style.background = '#1a1a1a';
                    if (status) status.textContent = 'OFF';
                } else {
                    shadowBtn.style.background = '#222';
                    if (status) status.textContent = 'ON';
                }
            }
            
            // === Sync Brand / Rodapé controls ===
            const brandTextInput = document.getElementById('brand-text-input');
            const brandColorInput = document.getElementById('brand-color');
            const brandSizeSlider = document.getElementById('brand-size-slider');
            const brandBottomSlider = document.getElementById('brand-bottom-slider');
            const brandSizeVal = document.getElementById('brand-size-value');
            const brandBottomVal = document.getElementById('brand-bottom-value');
            
            if (brandTextInput) brandTextInput.value = slide.brandText || 'BHC HAIR';
            if (brandColorInput) brandColorInput.value = slide.brandColor || '#D4B06A';
            if (brandSizeSlider) brandSizeSlider.value = slide.brandSize || 11;
            if (brandBottomSlider) brandBottomSlider.value = slide.brandBottom || 14;
            
            if (brandSizeVal) brandSizeVal.textContent = (slide.brandSize || 11) + 'px';
            if (brandBottomVal) brandBottomVal.textContent = (slide.brandBottom || 14) + 'px';
        }
        
        function updateAlignmentButtons(alignment) {
            const left = document.getElementById('align-left');
            const center = document.getElementById('align-center');
            const right = document.getElementById('align-right');
            
            if (!left || !center || !right) return;
            
            left.className = `flex-1 text-xs py-1.5 rounded-lg bg-[#1a1a1a] hover:bg-[#222] border border-[#333] flex justify-center items-center ${alignment === 'left' ? 'bg-[#D4B06A] text-black' : ''}`;
            center.className = `flex-1 text-xs py-1.5 rounded-lg bg-[#1a1a1a] hover:bg-[#222] border border-[#333] flex justify-center items-center ${alignment === 'center' ? 'bg-[#D4B06A] text-black' : ''}`;
            right.className = `flex-1 text-xs py-1.5 rounded-lg bg-[#1a1a1a] hover:bg-[#222] border border-[#333] flex justify-center items-center ${alignment === 'right' ? 'bg-[#D4B06A] text-black' : ''}`;
        }
        
        function updateCurrentSlide() {
            const slide = slides[activeSlideIndex];
            if (!slide) return;
            
            slide.title = document.getElementById('edit-title').value;
            slide.subtitle = document.getElementById('edit-subtitle').value;
            slide.body = document.getElementById('edit-body').value;
            
            // Text color from picker
            const colorInput = document.getElementById('text-color');
            if (colorInput) slide.textColor = colorInput.value;
            
            renderSlide();
            renderSlidesList();
            saveData();
        }
        
        // ========== BRAND / RODAPÉ EDITING ==========
        function updateBrand() {
            const slide = slides[activeSlideIndex];
            if (!slide) return;
            
            const textInput = document.getElementById('brand-text-input');
            const colorInput = document.getElementById('brand-color');
            const sizeSlider = document.getElementById('brand-size-slider');
            const bottomSlider = document.getElementById('brand-bottom-slider');
            
            slide.brandText = textInput ? textInput.value.trim() || 'BHC HAIR' : 'BHC HAIR';
            slide.brandColor = colorInput ? colorInput.value : '#D4B06A';
            slide.brandSize = sizeSlider ? parseFloat(sizeSlider.value) : 11;
            slide.brandBottom = bottomSlider ? parseInt(bottomSlider.value) : 14;
            
            // Update live values
            const sizeVal = document.getElementById('brand-size-value');
            const bottomVal = document.getElementById('brand-bottom-value');
            if (sizeVal) sizeVal.textContent = slide.brandSize + 'px';
            if (bottomVal) bottomVal.textContent = slide.brandBottom + 'px';
            
            // Update DOM directly for responsiveness
            const brandTextEl = document.getElementById('brand-text');
            const brandFooter = document.getElementById('brand-footer');
            if (brandTextEl) {
                brandTextEl.textContent = slide.brandText;
                brandTextEl.style.color = slide.brandColor;
                brandTextEl.style.fontSize = slide.brandSize + 'px';
            }
            if (brandFooter) {
                brandFooter.style.bottom = slide.brandBottom + 'px';
            }
            
            saveData();
        }
        
        function setBrandColor(color) {
            const slide = slides[activeSlideIndex];
            if (!slide) return;
            
            slide.brandColor = color;
            document.getElementById('brand-color').value = color;
            
            const brandTextEl = document.getElementById('brand-text');
            if (brandTextEl) brandTextEl.style.color = color;
            
            saveData();
        }
        
        function resetBrand() {
            const slide = slides[activeSlideIndex];
            if (!slide) return;
            
            slide.brandText = 'BHC HAIR';
            slide.brandColor = '#D4B06A';
            slide.brandSize = 11;
            slide.brandBottom = 14;
            
            // Reset UI
            document.getElementById('brand-text-input').value = 'BHC HAIR';
            document.getElementById('brand-color').value = '#D4B06A';
            document.getElementById('brand-size-slider').value = 11;
            document.getElementById('brand-bottom-slider').value = 14;
            
            document.getElementById('brand-size-value').textContent = '11px';
            document.getElementById('brand-bottom-value').textContent = '14px';
            
            const brandTextEl = document.getElementById('brand-text');
            const brandFooter = document.getElementById('brand-footer');
            
            if (brandTextEl) {
                brandTextEl.textContent = 'BHC HAIR';
                brandTextEl.style.color = '#D4B06A';
                brandTextEl.style.fontSize = '11px';
            }
            if (brandFooter) brandFooter.style.bottom = '14px';
            
            saveData();
        }
        
        function makeBrandDraggable(footer, textEl) {
            let isDragging = false;
            let startY;
            
            textEl.addEventListener('mousedown', function(e) {
                isDragging = true;
                startY = e.clientY;
                e.stopImmediatePropagation();
            });
            
            document.addEventListener('mousemove', function(e) {
                if (!isDragging) return;
                const slide = slides[activeSlideIndex];
                if (!slide) return;
                
                const rect = document.getElementById('slide-canvas').getBoundingClientRect();
                const deltaY = ((e.clientY - startY) / rect.height) * 100;
                
                // Convert to bottom position (in pixels)
                let newBottom = (slide.brandBottom || 14) - (deltaY * 0.55);
                newBottom = Math.max(2, Math.min(60, newBottom));
                
                slide.brandBottom = Math.round(newBottom);
                
                footer.style.bottom = slide.brandBottom + 'px';
                
                // Update slider
                const bottomSlider = document.getElementById('brand-bottom-slider');
                const bottomVal = document.getElementById('brand-bottom-value');
                if (bottomSlider) bottomSlider.value = slide.brandBottom;
                if (bottomVal) bottomVal.textContent = slide.brandBottom + 'px';
                
                startY = e.clientY;
            });
            
            document.addEventListener('mouseup', function() {
                if (isDragging) {
                    isDragging = false;
                    saveData();
                }
            });
            
            // Touch support
            textEl.addEventListener('touchstart', function(e) {
                isDragging = true;
                startY = e.touches[0].clientY;
                e.stopImmediatePropagation();
            }, { passive: true });
        }
        
        function updateTextPosition() {
            const slide = slides[activeSlideIndex];
            if (!slide) return;
            
            const topSlider = document.getElementById('text-top-slider');
            const leftSlider = document.getElementById('text-left-slider');
            
            slide.textTop = parseFloat(topSlider.value);
            slide.textLeft = parseFloat(leftSlider.value);
            
            document.getElementById('text-top-value').textContent = slide.textTop + '%';
            document.getElementById('text-left-value').textContent = slide.textLeft + '%';
            
            const textLayer = document.getElementById('text-layer');
            textLayer.style.top = `${slide.textTop}%`;
            textLayer.style.left = `${slide.textLeft}%`;
            
            saveData();
        }
        
        function updateTextSettings() {
            const slide = slides[activeSlideIndex];
            if (!slide) return;
            
            // Size
            const sizeSlider = document.getElementById('text-size-slider');
            if (sizeSlider) {
                slide.textSize = parseInt(sizeSlider.value);
                document.getElementById('text-size-value').textContent = slide.textSize + '%';
            }
            
            // Text opacity
            const textOpacitySlider = document.getElementById('text-opacity-slider');
            if (textOpacitySlider) {
                slide.textOpacity = parseInt(textOpacitySlider.value);
                document.getElementById('text-opacity-value').textContent = slide.textOpacity + '%';
            }
            
            // Letter spacing
            const letterSlider = document.getElementById('letter-spacing-slider');
            if (letterSlider) {
                slide.letterSpacing = parseFloat(letterSlider.value);
                document.getElementById('letter-spacing-value').textContent = slide.letterSpacing;
            }
            
            renderSlide();
            saveData();
        }
        
        function setTextColor(color) {
            const slide = slides[activeSlideIndex];
            if (!slide) return;
            
            slide.textColor = color;
            
            const colorPicker = document.getElementById('text-color');
            if (colorPicker) colorPicker.value = color;
            
            renderSlide();
            saveData();
        }
        
        function setTextAlignment(align) {
            const slide = slides[activeSlideIndex];
            if (!slide) return;
            
            slide.textAlignment = align;
            
            updateAlignmentButtons(align);
            renderSlide();
            saveData();
        }
        
        function toggleTextShadow() {
            const slide = slides[activeSlideIndex];
            if (!slide) return;
            
            slide.textShadow = !slide.textShadow;
            
            const status = document.getElementById('shadow-status');
            const btn = document.getElementById('shadow-toggle');
            
            if (slide.textShadow === false) {
                if (btn) btn.style.background = '#1a1a1a';
                if (status) status.textContent = 'OFF';
            } else {
                if (btn) btn.style.background = '#222';
                if (status) status.textContent = 'ON';
            }
            
            renderSlide();
            saveData();
        }
        
        function updateImageSettings() {
            const slide = slides[activeSlideIndex];
            if (!slide) return;
            
            const zoom = document.getElementById('zoom-slider').value;
            const posX = document.getElementById('pos-x-slider').value;
            const posY = document.getElementById('pos-y-slider').value;
            const opacity = document.getElementById('opacity-slider').value;
            
            slide.zoom = parseInt(zoom);
            slide.posX = parseInt(posX);
            slide.posY = parseInt(posY);
            slide.imageOpacity = parseInt(opacity);
            
            document.getElementById('zoom-value').textContent = slide.zoom + '%';
            document.getElementById('pos-x-value').textContent = slide.posX + '%';
            document.getElementById('pos-y-value').textContent = slide.posY + '%';
            document.getElementById('opacity-value').textContent = slide.imageOpacity + '%';
            
            const bg = document.getElementById('slide-background');
            if (slide.backgroundImage) {
                bg.style.backgroundSize = `${slide.zoom}%`;
                bg.style.backgroundPosition = `${slide.posX}% ${slide.posY}%`;
                bg.style.opacity = slide.imageOpacity / 100;
            }
            
            saveData();
        }
        
        function setBackgroundImage(e) {
            const file = e.target.files[0];
            if (!file) return;
            
            const reader = new FileReader();
            reader.onload = function(ev) {
                const slide = slides[activeSlideIndex];
                slide.backgroundImage = ev.target.result;
                slide.zoom = 100;
                slide.posX = 50;
                slide.posY = 50;
                slide.imageOpacity = 100;
                
                renderSlide();
                renderSlidesList();
                saveData();
            };
            reader.readAsDataURL(file);
        }
        
        function updateImagePosition() {
            // Kept for legacy compatibility; now uses updateImageSettings
            updateImageSettings();
        }
        
        function resetImagePosition() {
            const slide = slides[activeSlideIndex];
            if (!slide) return;
            
            slide.zoom = 100;
            slide.posX = 50;
            slide.posY = 50;
            
            document.getElementById('zoom-slider').value = 100;
            document.getElementById('pos-x-slider').value = 50;
            document.getElementById('pos-y-slider').value = 50;
            
            document.getElementById('zoom-value').textContent = '100%';
            document.getElementById('pos-x-value').textContent = '50%';
            document.getElementById('pos-y-value').textContent = '50%';
            
            const bg = document.getElementById('slide-background');
            if (slide.backgroundImage) {
                bg.style.backgroundSize = '100%';
                bg.style.backgroundPosition = '50% 50%';
            }
            
            saveData();
        }
        
        function removeBackground() {
            const slide = slides[activeSlideIndex];
            if (!slide) return;
            
            slide.backgroundImage = null;
            slide.imageOpacity = 100;
            
            renderSlide();
            renderSlidesList();
            saveData();
        }
        
        function makeTextDraggable() {
            const textLayer = document.getElementById('text-layer');
            const canvas = document.getElementById('slide-canvas');
            
            let isDragging = false;
            let startX, startY;
            
            function startDrag(e) {
                isDragging = true;
                const clientX = e.clientX || (e.touches && e.touches[0].clientX);
                const clientY = e.clientY || (e.touches && e.touches[0].clientY);
                startX = clientX;
                startY = clientY;
            }
            
            function doDrag(e) {
                if (!isDragging) return;
                
                const slide = slides[activeSlideIndex];
                if (!slide) return;
                
                const clientX = e.clientX || (e.touches && e.touches[0].clientX);
                const clientY = e.clientY || (e.touches && e.touches[0].clientY);
                
                const rect = canvas.getBoundingClientRect();
                const deltaX = ((clientX - startX) / rect.width) * 100;
                const deltaY = ((clientY - startY) / rect.height) * 100;
                
                slide.textLeft = Math.max(0, Math.min(55, (slide.textLeft || 7) + deltaX));
                slide.textTop = Math.max(3, Math.min(75, (slide.textTop || 22) + deltaY));
                
                textLayer.style.left = `${slide.textLeft}%`;
                textLayer.style.top = `${slide.textTop}%`;
                
                // Sync sliders
                const leftSlider = document.getElementById('text-left-slider');
                const topSlider = document.getElementById('text-top-slider');
                
                if (leftSlider) leftSlider.value = Math.round(slide.textLeft);
                if (topSlider) topSlider.value = Math.round(slide.textTop);
                
                document.getElementById('text-left-value').textContent = Math.round(slide.textLeft) + '%';
                document.getElementById('text-top-value').textContent = Math.round(slide.textTop) + '%';
                
                startX = clientX;
                startY = clientY;
            }
            
            function endDrag() {
                if (isDragging) {
                    isDragging = false;
                    saveData();
                }
            }
            
            // Mouse
            textLayer.addEventListener('mousedown', startDrag);
            document.addEventListener('mousemove', doDrag);
            document.addEventListener('mouseup', endDrag);
            
            // Touch
            textLayer.addEventListener('touchstart', startDrag, { passive: true });
            document.addEventListener('touchmove', doDrag, { passive: false });
            document.addEventListener('touchend', endDrag);
            
            // Prevent context menu on long press
            textLayer.addEventListener('contextmenu', e => e.preventDefault());
        }
        
        function centerText() {
            const slide = slides[activeSlideIndex];
            if (!slide) return;
            
            slide.textTop = 35;
            slide.textLeft = 7;
            
            const textLayer = document.getElementById('text-layer');
            textLayer.style.top = '35%';
            textLayer.style.left = '7%';
            
            document.getElementById('text-top-slider').value = 35;
            document.getElementById('text-left-slider').value = 7;
            document.getElementById('text-top-value').textContent = '35%';
            document.getElementById('text-left-value').textContent = '7%';
            
            saveData();
        }
        
        function resetTextPosition() {
            const slide = slides[activeSlideIndex];
            if (!slide) return;
            
            slide.textTop = 22;
            slide.textLeft = 7;
            
            const textLayer = document.getElementById('text-layer');
            textLayer.style.top = '22%';
            textLayer.style.left = '7%';
            
            document.getElementById('text-top-slider').value = 22;
            document.getElementById('text-left-slider').value = 7;
            document.getElementById('text-top-value').textContent = '22%';
            document.getElementById('text-left-value').textContent = '7%';
            
            saveData();
        }
        
        function resetAllTextSettings() {
            const slide = slides[activeSlideIndex];
            if (!slide) return;
            
            slide.textTop = 22;
            slide.textLeft = 7;
            slide.textSize = 100;
            slide.textAlignment = 'left';
            slide.textOpacity = 100;
            slide.letterSpacing = 1;
            slide.textShadow = true;
            
            // Reset UI
            document.getElementById('text-top-slider').value = 22;
            document.getElementById('text-left-slider').value = 7;
            document.getElementById('text-top-value').textContent = '22%';
            document.getElementById('text-left-value').textContent = '7%';
            
            document.getElementById('text-size-slider').value = 100;
            document.getElementById('text-size-value').textContent = '100%';
            
            document.getElementById('text-opacity-slider').value = 100;
            document.getElementById('text-opacity-value').textContent = '100%';
            
            document.getElementById('letter-spacing-slider').value = 1;
            document.getElementById('letter-spacing-value').textContent = '1';
            
            updateAlignmentButtons('left');
            
            const shadowBtn = document.getElementById('shadow-toggle');
            const status = document.getElementById('shadow-status');
            if (shadowBtn) shadowBtn.style.background = '#222';
            if (status) status.textContent = 'ON';
            
            const textLayer = document.getElementById('text-layer');
            textLayer.style.top = '22%';
            textLayer.style.left = '7%';
            
            renderSlide();
            saveData();
        }
        
        function generateBeautifulTexts() {
            const slide = slides[activeSlideIndex];
            if (!slide) return;
            
            // === HOOKS DE ALTO IMPACTO (baseado nos 600+ hooks fornecidos) ===
            // TODOS os textos usam dados REAIS e precisos do BHC Hair:
            // • Reduz queda capilar em 3-4 semanas
            // • Crescimento acelerado + densidade em 60 dias
            // • 2 cápsulas ao dia (antes das principais refeições)
            // • Fórmula com 18 ativos: Cisteína, Metionina, Silício Orgânico, Colágeno Hidrolisado, Ácido Hialurônico, MSM, Trans-Resveratrol, Biotina (B7), Complexo B completo, Vitamina C/D/E, Zinco, Ferro + minerais
            // • Age no bulbo capilar • Estimula queratina e colágeno • Nutrição de dentro para fora
            // • Restaura vitalidade de cabelos, unhas e pele
            // Estilo: curto, elegante, luxuoso, científico e persuasivo. Perfeito para carrossel 4:5.
            
            const options = [
                // === CURIOSIDADE + DOR (1-60 adaptados) ===
                {
                    title: "O QUE NINGUÉM TE CONTA.",
                    subtitle: "SOBRE O SEU CABELO",
                    body: "A queda não é só externa. A solução está no bulbo. Reduza em 3-4 semanas com BHC Hair."
                },
                {
                    title: "PARE TUDO E VEJA ISSO.",
                    subtitle: "ANTES DE DESISTIR",
                    body: "Você está focando na coisa errada. Nutrição interna com 18 ativos: Cisteína + Metionina."
                },
                {
                    title: "ESSE DETALHE MUDA TUDO.",
                    subtitle: "O SEGREDO ESTÁ AQUI",
                    body: "Não é shampoo. É 2 cápsulas ao dia. Reduza a queda em 3-4 semanas e ganhe densidade."
                },
                {
                    title: "VOCÊ ESTÁ CANSADA",
                    subtitle: "DE TENTAR E NÃO VER?",
                    body: "O problema não é esforço. É falta de nutrição profunda. BHC Hair restaura em 60 dias."
                },
                {
                    title: "PROVAVELMENTE",
                    subtitle: "ESTÁ FAZENDO ERRADO",
                    body: "Seu cabelo precisa de nutrição do bulbo. Silício Orgânico + Colágeno + 16 outros ativos."
                },
                {
                    title: "A VERDADE",
                    subtitle: "QUE NINGUÉM FALA",
                    body: "A maioria ignora: a transformação vem de dentro. 2 cápsulas antes das refeições."
                },
                {
                    title: "SE VOCÊ SENTE QUE",
                    subtitle: "FAZ TUDO CERTO...",
                    body: "Mas ainda perde fios. O problema pode estar na nutrição. BHC Hair age diretamente no bulbo."
                },
                {
                    title: "SEUS POSTS NÃO",
                    subtitle: "TRAZEM RESULTADOS?",
                    body: "Talvez a mensagem esteja fraca. Mostre a ciência: redução da queda em 3-4 semanas."
                },
                
                // === BENEFÍCIO + RESULTADO (61-90) ===
                {
                    title: "RESULTADOS EM 3-4 SEMANAS.",
                    subtitle: "CABELO MAIS FORTE",
                    body: "Reduza a queda. Acelere o crescimento. Fios 40% mais fortes com a fórmula completa."
                },
                {
                    title: "COMO TER VOLUME",
                    subtitle: "E DENSIDADE EM 60 DIAS",
                    body: "Nutrição de dentro para fora. Biotina, Zinco, Ferro + 15 ativos. Transformação real."
                },
                {
                    title: "FORTALEÇA DESDE O BULBO.",
                    subtitle: "SEM COMPLICAÇÃO",
                    body: "2 cápsulas ao dia antes das refeições. Menos queda em 3-4 semanas. Brilho em 60 dias."
                },
                {
                    title: "CABELO, UNHAS E PELE.",
                    subtitle: "RENASCIDOS",
                    body: "Restaure a vitalidade completa com Colágeno Hidrolisado, Ácido Hialurônico e MSM."
                },
                {
                    title: "COMO CRIAR",
                    subtitle: "DESEJO PELO SEU CABELO",
                    body: "Mostre a transformação: menos queda + mais volume. BHC Hair com 18 ativos premium."
                },
                {
                    title: "AUMENTE O VALOR",
                    subtitle: "PERCEBIDO DOS SEUS FIOS",
                    body: "Fios densos e brilhantes em 60 dias. A ciência por trás do BHC Hair."
                },
                
                // === "SEM" + ERROS (91-130) ===
                {
                    title: "SEM MAIS PRODUTOS",
                    subtitle: "NA PRATELEIRA",
                    body: "BHC Hair resolve de dentro: Cisteína + Metionina + Silício Orgânico. Resultados em 60 dias."
                },
                {
                    title: "O ERRO QUE ESTÁ",
                    subtitle: "TRAVANDO SEU CABELO",
                    body: "Você trata só o fio. BHC age no bulbo estimulando queratina e colágeno."
                },
                {
                    title: "PARE DE COMETER",
                    subtitle: "ESSE ERRO",
                    body: "Não venda características. Venda transformação: densidade e brilho em 60 dias."
                },
                {
                    title: "SEU CABELO",
                    subtitle: "NÃO PRECISA DE MAIS",
                    body: "Precisa de 18 ativos científicos. Reduza a queda em 3-4 semanas com 2 cápsulas diárias."
                },
                {
                    title: "NÃO É FALTA DE",
                    subtitle: "SHAMPOO CARO",
                    body: "É falta de nutrição interna. BHC Hair: Cisteína, Metionina, Colágeno e 15 minerais."
                },
                
                // === LISTA + AUTORIDADE (131-170) ===
                {
                    title: "5 ATIVOS QUE",
                    subtitle: "TRANSFORMAM SEU CABELO",
                    body: "Cisteína • Metionina • Silício Orgânico • Colágeno • Ácido Hialurônico. Em 3-4 semanas."
                },
                {
                    title: "DEPOIS DE ANALISAR",
                    subtitle: "A CIÊNCIA",
                    body: "18 ativos + 2 cápsulas/dia = redução da queda em 3-4 semanas e volume visível em 60 dias."
                },
                {
                    title: "3 MOTIVOS PARA",
                    subtitle: "ESCOLHER BHC",
                    body: "1. Age no bulbo 2. 18 ativos premium 3. Resultados reais em 60 dias."
                },
                {
                    title: "7 SINAIS DE QUE",
                    subtitle: "SEU CABELO PRECISA DISSO",
                    body: "Queda excessiva • Fios finos • Sem brilho. BHC Hair com nutrição completa."
                },
                
                // === COMPARAÇÃO + TRANSFORMAÇÃO (171-190 + 251-270) ===
                {
                    title: "NÃO É SOBRE",
                    subtitle: "MAIS SHAMPOO",
                    body: "É sobre nutrição de dentro para fora. Cisteína, Metionina e minerais que fortalecem desde o bulbo."
                },
                {
                    title: "DE QUEDA CONSTANTE",
                    subtitle: "PARA FIOS FORTES",
                    body: "Reduza a queda em 3-4 semanas. Crescimento acelerado + densidade em 60 dias."
                },
                {
                    title: "NÃO É FALTA DE",
                    subtitle: "PRODUTOS EXTERNOS",
                    body: "É falta de nutrição interna. BHC Hair: Colágeno, MSM, Biotina, Zinco e muito mais."
                },
                {
                    title: "DE FIOS FRACOS",
                    subtitle: "PARA CABELOS DENSOS",
                    body: "2 cápsulas ao dia. 18 ativos que estimulam queratina e colágeno. Resultados em 60 dias."
                },
                
                // === URGÊNCIA + PROVA (191-230) ===
                {
                    title: "NÃO ESPERE MAIS.",
                    subtitle: "COMECE HOJE",
                    body: "Redução da queda em 3-4 semanas. 2 cápsulas ao dia. Fios densos e brilhantes em 60 dias."
                },
                {
                    title: "SEU CABELO",
                    subtitle: "NÃO PODE ESPERAR",
                    body: "Fortaleça com a fórmula completa: Cisteína, Metionina, Silício Orgânico e 15 outros."
                },
                {
                    title: "A PRIMEIRA FRASE",
                    subtitle: "QUE MUDA TUDO",
                    body: "Seu cabelo merece mais. BHC Hair: nutrição científica que age no bulbo capilar."
                },
                
                // === CARROSSEL + REELS STYLE (271-310 adaptados) ===
                {
                    title: "SE VOCÊ CUIDA",
                    subtitle: "DO SEU CABELO",
                    body: "5 coisas que impedem resultados. A solução: BHC Hair com 18 ativos e ação no bulbo."
                },
                {
                    title: "O CHECKLIST DO",
                    subtitle: "CAB ELO QUE VENDE",
                    body: "1. 2 cápsulas/dia 2. 18 ativos 3. Resultados em 3-4 semanas. Transforme seus fios."
                },
                {
                    title: "COMO CRIAR",
                    subtitle: "DESEJO PELO SEU CABELO",
                    body: "Mostre a transformação: menos queda + mais volume em 60 dias com a ciência do BHC Hair."
                },
                {
                    title: "VOCÊ TEM 3 SEGUNDOS",
                    subtitle: "PARA CHAMAR ATENÇÃO",
                    body: "Reduza a queda em 3-4 semanas. BHC Hair: 18 ativos premium que agem no bulbo."
                },
                
                // === OFERTA + TRANSFORMAÇÃO (411-430 + 251-270) ===
                {
                    title: "SE VOCÊ QUER",
                    subtitle: "RESULTADOS REAIS",
                    body: "Essa é a solução: 2 cápsulas ao dia. Redução da queda em 3-4 semanas. Densidade em 60 dias."
                },
                {
                    title: "EU CRIEI ISSO",
                    subtitle: "PARA QUEM ESTÁ CANSADA",
                    body: "Da queda constante. BHC Hair: nutrição científica com Cisteína, Metionina e 16 outros."
                },
                {
                    title: "A TRANSFORMAÇÃO",
                    subtitle: "QUE VOCÊ PROCURA",
                    body: "De fios fracos para densos e brilhantes. 18 ativos. Resultados em 60 dias."
                },
                
                // === ESCASSEZ + NÚMEROS FORTES ===
                {
                    title: "RESULTADOS EM",
                    subtitle: "3-4 SEMANAS",
                    body: "Reduza a queda. 2 cápsulas ao dia. 18 ativos que fortalecem desde o bulbo capilar."
                },
                {
                    title: "60 DIAS PARA",
                    subtitle: "TRANSFORMAR SEU CABELO",
                    body: "Volume • Densidade • Brilho. BHC Hair com a fórmula mais completa do mercado."
                },
                {
                    title: "18 ATIVOS",
                    subtitle: "EM UMA CÁPSULA",
                    body: "Cisteína • Metionina • Silício • Colágeno • Ácido Hialurônico • MSM • Biotina + 11 mais."
                }
            ];
            
            const random = options[Math.floor(Math.random() * options.length)];
            
            slide.title = random.title;
            slide.subtitle = random.subtitle;
            slide.body = random.body;
            
            renderSlide();
            renderSlidesList();
            saveData();
            
            showToast("Textos profissionais gerados com IA");
        }
        
        function generateFullCarousel() {
            if (!confirm("Substituir o carrossel atual por um novo?")) return;
            
            slides = [
                { 
                    id: Date.now(), 
                    title: "O QUE NINGUÉM TE CONTA.", 
                    subtitle: "SOBRE O SEU CABELO", 
                    body: "A queda não é só externa. A solução está no bulbo. Reduza em 3-4 semanas com BHC Hair.", 
                    backgroundImage: null, zoom: 100, posX: 50, posY: 50, textTop: 22, textLeft: 7, textColor: "#ffffff", imageOpacity: 100, textSize: 100, textAlignment: "left", textOpacity: 100, letterSpacing: 1, textShadow: true,
                    brandText: "BHC HAIR", brandColor: "#D4B06A", brandBottom: 14, brandSize: 11
                },
                { 
                    id: Date.now()+1, 
                    title: "FORTALEÇA DESDE O BULBO.", 
                    subtitle: "SEM COMPLICAÇÃO", 
                    body: "2 cápsulas ao dia antes das refeições. Menos queda em 3-4 semanas. Brilho em 60 dias.", 
                    backgroundImage: null, zoom: 100, posX: 50, posY: 50, textTop: 18, textLeft: 7, textColor: "#ffffff", imageOpacity: 100, textSize: 100, textAlignment: "left", textOpacity: 100, letterSpacing: 1, textShadow: true,
                    brandText: "BHC HAIR", brandColor: "#D4B06A", brandBottom: 14, brandSize: 11
                },
                { 
                    id: Date.now()+2, 
                    title: "RESULTADOS EM 3-4 SEMANAS.", 
                    subtitle: "CABELO MAIS FORTE", 
                    body: "Reduza a queda. Acelere o crescimento. Fios 40% mais fortes com a fórmula completa.", 
                    backgroundImage: null, zoom: 100, posX: 50, posY: 50, textTop: 25, textLeft: 7, textColor: "#ffffff", imageOpacity: 100, textSize: 100, textAlignment: "left", textOpacity: 100, letterSpacing: 1.5, textShadow: true,
                    brandText: "BHC HAIR", brandColor: "#D4B06A", brandBottom: 14, brandSize: 11
                },
                { 
                    id: Date.now()+3, 
                    title: "18 ATIVOS", 
                    subtitle: "EM UMA CÁPSULA", 
                    body: "Cisteína • Metionina • Silício • Colágeno • Ácido Hialurônico • MSM • Biotina + 11 mais.", 
                    backgroundImage: null, zoom: 100, posX: 50, posY: 50, textTop: 20, textLeft: 7, textColor: "#D4B06A", imageOpacity: 100, textSize: 100, textAlignment: "left", textOpacity: 100, letterSpacing: 1, textShadow: true,
                    brandText: "BHC HAIR", brandColor: "#D4B06A", brandBottom: 14, brandSize: 11
                },
                { 
                    id: Date.now()+4, 
                    title: "60 DIAS PARA", 
                    subtitle: "TRANSFORMAR SEU CABELO", 
                    body: "Volume • Densidade • Brilho. BHC Hair com a fórmula mais completa do mercado.", 
                    backgroundImage: null, zoom: 100, posX: 50, posY: 50, textTop: 28, textLeft: 7, textColor: "#ffffff", imageOpacity: 100, textSize: 100, textAlignment: "left", textOpacity: 100, letterSpacing: 1, textShadow: true,
                    brandText: "BHC HAIR", brandColor: "#D4B06A", brandBottom: 14, brandSize: 11
                }
            ];
            
            activeSlideIndex = 0;
            renderSlidesList();
            renderSlide();
            saveData();
            
            showToast("Novo carrossel profissional gerado");
        }
        
        // ===== FULL PROMPT GENERATOR =====
        function generateUniquePrompts() {
            const container = document.getElementById('prompts-container');
            container.innerHTML = '';
            
            // Generate 6 unique prompts (shuffle + use templates)
            const shuffled = [...PROMPT_TEMPLATES].sort(() => 0.5 - Math.random()).slice(0, 6);
            
            shuffled.forEach((prompt, index) => {
                const div = document.createElement('div');
                div.className = `prompt-card bg-[#1a1a1a] border border-[#333] rounded-xl p-2.5 text-xs`;
                
                div.innerHTML = `
                    <div class="flex justify-between items-center mb-1">
                        <span class="font-bold text-emerald-300 text-[10px]">Prompt ${index + 1} <span class="text-[8px] font-normal text-emerald-400">(só imagem)</span></span>
                        <div class="flex gap-1">
                            <button onclick="copyPrompt(this, '${prompt.replace(/'/g, "\\'")}')" 
                                    class="text-[9px] px-1.5 py-px bg-[#D4B06A] hover:bg-[#c49a5a] text-black font-bold rounded">
                                Copiar
                            </button>
                        </div>
                    </div>
                    <div class="text-slate-300 leading-tight text-[10.2px] line-clamp-4">${prompt}</div>
                `;
                
                container.appendChild(div);
            });
        }
        
        function copyPrompt(element, promptText) {
            navigator.clipboard.writeText(promptText).then(() => {
                const original = element.innerText;
                element.innerText = 'Copiado!';
                element.style.background = '#4ade80';
                element.style.color = '#000';
                
                setTimeout(() => {
                    element.innerText = original;
                    element.style.background = '#D4B06A';
                    element.style.color = '#000';
                }, 1400);
            });
        }
        
        function addNewSlide() {
            const newSlide = {
                id: Date.now(),
                title: "Novo Slide",
                subtitle: "BHC HAIR",
                body: "Descreva o benefício ou mensagem aqui.",
                backgroundImage: null,
                zoom: 100,
                posX: 50,
                posY: 50,
                textTop: 22,
                textLeft: 7,
                textColor: "#ffffff",
                imageOpacity: 100,
                textSize: 100,
                textAlignment: "left",
                textOpacity: 100,
                letterSpacing: 1,
                textShadow: true,
                brandText: "BHC HAIR",
                brandColor: "#D4B06A",
                brandBottom: 14,
                brandSize: 11
            };
            
            slides.push(newSlide);
            activeSlideIndex = slides.length - 1;
            
            renderSlidesList();
            renderSlide();
            saveData();
        }
        
        function duplicateCurrentSlide() {
            const current = slides[activeSlideIndex];
            const copy = JSON.parse(JSON.stringify(current));
            copy.id = Date.now();
            
            slides.splice(activeSlideIndex + 1, 0, copy);
            activeSlideIndex++;
            
            renderSlidesList();
            renderSlide();
            saveData();
        }
        
        function deleteCurrentSlide() {
            if (slides.length <= 1) {
                alert("É necessário ter pelo menos uma lâmina.");
                return;
            }
            
            slides.splice(activeSlideIndex, 1);
            activeSlideIndex = Math.max(0, activeSlideIndex - 1);
            
            renderSlidesList();
            renderSlide();
            saveData();
        }
        
        function prevSlide() {
            if (activeSlideIndex > 0) {
                activeSlideIndex--;
                renderSlidesList();
                renderSlide();
            }
        }
        
        function nextSlide() {
            if (activeSlideIndex < slides.length - 1) {
                activeSlideIndex++;
                renderSlidesList();
                renderSlide();
            }
        }
        
        function exportCurrentSlide() {
            const canvas = document.getElementById('slide-canvas');
            
            html2canvas(canvas, {
                scale: 3,
                backgroundColor: null,
                logging: false
            }).then(c => {
                const link = document.createElement('a');
                link.download = `BHC_Hair_Slide_${activeSlideIndex + 1}.png`;
                link.href = c.toDataURL('image/png');
                link.click();
            });
        }
        
        function exportAllSlides() {
            const originalIndex = activeSlideIndex;
            let i = 0;
            
            const nextExport = () => {
                if (i >= slides.length) {
                    activeSlideIndex = originalIndex;
                    renderSlidesList();
                    renderSlide();
                    showToast("Todos os slides exportados!");
                    return;
                }
                
                activeSlideIndex = i;
                renderSlidesList();
                renderSlide();
                
                setTimeout(() => {
                    const canvas = document.getElementById('slide-canvas');
                    html2canvas(canvas, { scale: 3, backgroundColor: null }).then(c => {
                        const link = document.createElement('a');
                        link.download = `BHC_Hair_Slide_${i + 1}.png`;
                        link.href = c.toDataURL('image/png');
                        link.click();
                        
                        i++;
                        setTimeout(nextExport, 650);
                    });
                }, 280);
            };
            
            nextExport();
        }
        
        function saveProject() {
            saveData();
            showToast("Projeto salvo com sucesso!");
        }
        
        function showToast(msg) {
            const toast = document.createElement('div');
            toast.className = `fixed bottom-4 left-1/2 -translate-x-1/2 px-5 py-2.5 bg-[#1a1a1a] border border-[#D4B06A]/30 text-[#D4B06A] rounded-2xl text-sm font-bold flex items-center gap-2 z-50`;
            toast.innerHTML = `<i class="fa-solid fa-check"></i> <span>${msg}</span>`;
            document.body.appendChild(toast);
            
            setTimeout(() => {
                toast.style.transition = 'all 0.2s';
                toast.style.opacity = '0';
                setTimeout(() => toast.remove(), 180);
            }, 1900);
        }

        // ========== MOBILE TABS FUNCTIONALITY ==========
        let currentMobileTab = 'preview';

        function switchMobileTab(tab) {
            const sidebar = document.getElementById('sidebar-panel');
            const preview = document.getElementById('preview-panel');
            const editor = document.getElementById('editor-panel');
            
            const tabCarousel = document.getElementById('tab-carousel');
            const tabPreview = document.getElementById('tab-preview');
            const tabEditar = document.getElementById('tab-editar');
            
            // Reset all tabs
            [tabCarousel, tabPreview, tabEditar].forEach(t => {
                if (t) {
                    t.classList.remove('mobile-tab-active', 'bg-[#D4B06A]', 'text-[#0a0a0a]', 'font-extrabold');
                    t.classList.add('text-slate-300');
                }
            });
            
            if (window.innerWidth >= 1024) {
                // On desktop always show everything
                if (sidebar) sidebar.style.display = 'flex';
                if (preview) preview.style.display = 'flex';
                if (editor) editor.style.display = 'flex';
                return;
            }
            
            // Mobile logic
            if (tab === 'carousel') {
                if (sidebar) sidebar.style.display = 'flex';
                if (preview) preview.style.display = 'none';
                if (editor) editor.style.display = 'none';
                
                if (tabCarousel) {
                    tabCarousel.classList.add('mobile-tab-active', 'bg-[#D4B06A]', 'text-[#0a0a0a]', 'font-extrabold');
                    tabCarousel.classList.remove('text-slate-300');
                }
            } else if (tab === 'preview') {
                if (sidebar) sidebar.style.display = 'none';
                if (preview) preview.style.display = 'flex';
                if (editor) editor.style.display = 'none';
                
                if (tabPreview) {
                    tabPreview.classList.add('mobile-tab-active', 'bg-[#D4B06A]', 'text-[#0a0a0a]', 'font-extrabold');
                    tabPreview.classList.remove('text-slate-300');
                }
            } else if (tab === 'editar') {
                if (sidebar) sidebar.style.display = 'none';
                if (preview) preview.style.display = 'none';
                if (editor) editor.style.display = 'flex';
                
                if (tabEditar) {
                    tabEditar.classList.add('mobile-tab-active', 'bg-[#D4B06A]', 'text-[#0a0a0a]', 'font-extrabold');
                    tabEditar.classList.remove('text-slate-300');
                }
            }
            
            currentMobileTab = tab;
            
            // Re-render on tab change to ensure layout
            setTimeout(() => {
                if (tab === 'preview') {
                    const canvas = document.getElementById('slide-canvas');
                    if (canvas) {
                        // ensure aspect ratio
                        canvas.style.width = '100%';
                        canvas.style.maxWidth = '320px';
                        canvas.style.height = 'auto';
                        canvas.style.aspectRatio = '4 / 5';
                    }
                }
            }, 50);
        }

        function setupMobileResponsive() {
            // Handle resize: reset to desktop layout on large screens
            window.addEventListener('resize', () => {
                const sidebar = document.getElementById('sidebar-panel');
                const preview = document.getElementById('preview-panel');
                const editor = document.getElementById('editor-panel');
                
                if (window.innerWidth >= 1024) {
                    // Desktop: show all panels
                    if (sidebar) sidebar.style.display = 'flex';
                    if (preview) preview.style.display = 'flex';
                    if (editor) editor.style.display = 'flex';
                    
                    // Remove mobile active states
                    ['tab-carousel', 'tab-preview', 'tab-editar'].forEach(id => {
                        const el = document.getElementById(id);
                        if (el) {
                            el.classList.remove('mobile-tab-active', 'bg-[#D4B06A]', 'text-[#0a0a0a]', 'font-extrabold');
                            el.classList.add('text-slate-300');
                        }
                    });
                } else {
                    // Mobile: restore last tab or default to preview
                    if (!currentMobileTab) currentMobileTab = 'preview';
                    switchMobileTab(currentMobileTab);
                }
            });
            
            // Initial mobile state: default to preview tab
            setTimeout(() => {
                if (window.innerWidth < 1024) {
                    switchMobileTab('preview');
                }
            }, 180);
            
            // Make sure all sliders respond to touch (already handled in makeTextDraggable)
            // Add extra touch-friendly styling to sliders on mobile
            const sliders = document.querySelectorAll('input[type="range"]');
            sliders.forEach(slider => {
                slider.style.height = '28px'; // easier touch target on mobile
            });
        }
        
        // Keyboard shortcuts
        function setupKeyboard() {
            document.addEventListener('keydown', function(e) {
                if (e.key === 'ArrowRight') nextSlide();
                if (e.key === 'ArrowLeft') prevSlide();
                
                if (e.key.toLowerCase() === 'g' && document.activeElement.tagName === 'BODY') {
                    e.preventDefault();
                    generateBeautifulTexts();
                }
                
                if (e.key === '?' && document.activeElement.tagName === 'BODY') {
                    e.preventDefault();
                    generateUniquePrompts();
                }
            });
            
            // Double click on preview to center text
            const canvas = document.getElementById('slide-canvas');
            if (canvas) {
                canvas.addEventListener('dblclick', () => {
                    centerText();
                });
            }
        }
        
        window.onload = function() {
            init();
            setupKeyboard();
            setupMobileResponsive();
            
            // Make sure prompts are generated
            setTimeout(() => {
                const container = document.getElementById('prompts-container');
                if (container && container.children.length < 2) {
                    generateUniquePrompts();
                }
            }, 900);
            
            // Initial toast tip
            setTimeout(() => {
                // Only show if first time
                if (!localStorage.getItem('bhc_studio_complete_v4')) {
                    // no toast on first load
                }
            }, 3000);
        };
    </script>
</body>
</html>
