# TrocaHora
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TrocaHora - Comunidade de Banco de Horas</title>
  <!-- Tailwind CSS via CDN para layout responsivo mobile-first e utilitários visuais -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Tipografia Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Inter', sans-serif;
      background-color: #e2e8f0;
    }

    /* Barra de rolagem discreta */
    .app-scroll::-webkit-scrollbar {
      width: 5px;
      height: 5px;
    }
    .app-scroll::-webkit-scrollbar-track {
      background: transparent;
    }
    .app-scroll::-webkit-scrollbar-thumb {
      background-color: rgba(148, 163, 184, 0.5);
      border-radius: 9999px;
    }

    /* Oculta barra de rolagem horizontal mantendo gesto de deslizar */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Animação suave do mascote */
    @keyframes mascotFloat {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-4px); }
    }
    .mascot-float {
      animation: mascotFloat 3.2s ease-in-out infinite;
    }
  </style>
</head>
<body class="min-h-screen flex items-center justify-center p-0 sm:p-4 text-slate-800">

  <!-- Container Principal Mobile-First -->
  <div class="w-full sm:max-w-[440px] h-[100dvh] sm:h-[850px] bg-slate-50 sm:rounded-[2.25rem] sm:shadow-2xl sm:border-[6px] sm:border-slate-900 flex flex-col overflow-hidden relative">

    <!-- ==================== TELA DE ENTRADA (ENTRAR / CRIAR CONTA) ==================== -->
    <section id="authScreen" class="hidden absolute inset-0 z-30 bg-gradient-to-b from-blue-700 via-indigo-700 to-slate-50 flex flex-col justify-between overflow-y-auto app-scroll p-5">
      <div class="pt-3 pb-2 text-center text-white">
        <div id="authMascotWrap" class="w-24 h-24 mx-auto flex items-center justify-center mb-1">
          <div id="authMascotSlot" class="w-24 h-24 flex items-center justify-center mascot-float"></div>
        </div>
        <h1 id="authAppTitle" class="text-2xl font-extrabold tracking-tight">TrocaHora</h1>
        <p id="authAppSubtitle" class="text-xs text-blue-100 mt-1 max-w-[290px] mx-auto leading-relaxed">
          Ensine o que você sabe, ganhe créditos de tempo e troque por ajuda na comunidade.
        </p>
        <div class="mt-2.5 inline-flex items-center gap-1.5 bg-emerald-500/25 border border-emerald-300/40 text-emerald-100 text-[11px] font-bold px-3 py-1 rounded-full">
          <span id="authBonusTag">🎁 Novo cadastro ganha +5 horas grátis</span>
        </div>
      </div>

      <!-- Card de Login e Cadastro -->
      <div class="bg-white rounded-3xl p-5 shadow-xl border border-slate-100 my-auto">
        <div class="grid grid-cols-2 bg-slate-100 p-1 rounded-2xl mb-4">
          <button type="button" id="tabLoginBtn" onclick="switchAuthTab('login')" class="py-2 text-xs font-bold rounded-xl bg-white text-blue-700 shadow-2xs transition">
            Entrar
          </button>
          <button type="button" id="tabRegisterBtn" onclick="switchAuthTab('register')" class="py-2 text-xs font-bold rounded-xl text-slate-500 hover:text-slate-800 transition">
            Criar Conta
          </button>
        </div>

        <form id="authForm" onsubmit="submitAuthForm(event)" class="space-y-3">
          <div id="registerExtraFields" class="hidden space-y-3">
            <div>
              <label for="regName" class="block text-xs font-bold text-slate-700 mb-1">Nome completo</label>
              <input type="text" id="regName" placeholder="Ex: Camila Souza" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:bg-white" />
            </div>
            <div>
              <label for="regSkills" class="block text-xs font-bold text-slate-700 mb-1">Habilidades iniciais</label>
              <input type="text" id="regSkills" placeholder="Ex: Excel, Revisão de texto, Violão" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:bg-white" />
            </div>
          </div>

          <div>
            <label for="authEmail" class="block text-xs font-bold text-slate-700 mb-1">E-mail</label>
            <input type="email" id="authEmail" required placeholder="seuemail@exemplo.com" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:bg-white" />
          </div>

          <div>
            <label for="authPassword" class="block text-xs font-bold text-slate-700 mb-1">Senha</label>
            <input type="password" id="authPassword" required placeholder="Crie ou digite sua senha" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:bg-white" />
          </div>

          <!-- Consentimento Legal e Ciência das Regras no Cadastro -->
          <div id="registerConsentBox" class="hidden bg-blue-50/80 border border-blue-200 rounded-2xl p-3 space-y-2">
            <label class="flex items-start gap-2.5 cursor-pointer select-none">
              <input type="checkbox" id="consentCheckbox" class="mt-0.5 w-4 h-4 rounded border-blue-400 text-blue-600 focus:ring-blue-500 shrink-0" />
              <span class="text-[11px] text-slate-700 leading-snug">
                Declaro ciência e concordo com os
                <button type="button" onclick="openLegalModal()" class="font-bold text-blue-700 underline hover:text-blue-900">
                  Termos de Uso, Política de Privacidade (LGPD) e Regras da Comunidade
                </button>
                (troca voluntária sem vínculo trabalhista, proibição de atividades ilícitas e respeito mútuo).
              </span>
            </label>
            <div class="flex justify-end">
              <button type="button" onclick="openLegalModal()" class="text-[11px] font-bold text-emerald-700 hover:underline">
                📄 Ler Termos e Leis completos
              </button>
            </div>
          </div>

          <button type="submit" id="authSubmitButton" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-extrabold text-sm py-3 rounded-2xl shadow-md transition active:scale-[0.99]">
            Entrar
          </button>
        </form>
      </div>

      <p class="text-center text-[11px] text-slate-500 py-2">
        Comunidade colaborativa • 1 hora ajudando = 1 crédito
      </p>
    </section>

    <!-- ==================== CABEÇALHO FIXO DO APP ==================== -->
    <header id="appHeader" class="bg-gradient-to-r from-blue-700 via-blue-600 to-emerald-600 text-white px-4 pt-3.5 pb-3 shrink-0 shadow-md z-10">
      <div class="flex items-center justify-between gap-2">
        <div class="flex items-center gap-2.5 min-w-0">
          <!-- Mascote no Cabeçalho ao lado da Logo -->
          <div id="headerMascotWrap" class="w-11 h-11 rounded-2xl bg-white/15 border border-white/25 flex items-center justify-center shrink-0 overflow-hidden p-0.5">
            <div id="headerMascotSlot" class="w-10 h-10 flex items-center justify-center"></div>
          </div>
          <div class="min-w-0">
            <div class="flex items-center gap-1.5">
              <h1 id="headerAppName" class="font-extrabold text-lg tracking-tight leading-none truncate">TrocaHora</h1>
              <span id="headerRoleBadge" class="hidden text-[9px] font-black uppercase px-1.5 py-0.5 rounded-md"></span>
            </div>
            <p id="headerGreeting" class="text-[11px] text-blue-100 mt-1 font-medium truncate">Olá!</p>
          </div>
        </div>

        <!-- Badge de Saldo Disponível / Infinito -->
        <button type="button" onclick="switchTab('perfil')" class="bg-white text-slate-900 px-3 py-1.5 rounded-2xl shadow-2xs flex items-center gap-1.5 hover:bg-blue-50 transition shrink-0">
          <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
          <span id="headerWalletBadge" class="text-[11px] font-extrabold text-blue-950">5h livres</span>
        </button>
      </div>

      <!-- Aviso Global Configurável pelo Admin -->
      <div id="globalNoticeBar" class="hidden mt-2.5 bg-white/15 border border-white/25 rounded-xl px-3 py-1.5 text-[11px] text-white font-medium"></div>
    </header>

    <!-- Notificações Flutuantes (Toasts) -->
    <div id="toastArea" class="pointer-events-none fixed sm:absolute top-20 left-1/2 -translate-x-1/2 w-[92%] max-w-[390px] z-50 flex flex-col gap-2"></div>

    <!-- Área Principal Rolável -->
    <main id="appMain" class="flex-1 overflow-y-auto app-scroll px-4 pt-4 pb-28"></main>

    <!-- ==================== WIDGET FLUTUANTE INTERATIVO DO MASCOTE ==================== -->
    <div id="mascotHelperWidget" class="hidden fixed sm:absolute bottom-[74px] right-3 z-20 flex flex-col items-end max-w-[295px]">
      <div id="mascotBubble" class="hidden mb-2 bg-white border-2 border-indigo-200 rounded-3xl p-3.5 shadow-xl text-slate-800">
        <div class="flex items-start justify-between gap-2">
          <span class="text-[10px] font-extrabold uppercase tracking-wider bg-indigo-100 text-indigo-700 px-2 py-0.5 rounded-full">
            Guia TrocaHora
          </span>
          <button type="button" onclick="closeMascotBubble()" aria-label="Fechar dica" class="w-6 h-6 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-500 text-xs font-bold flex items-center justify-center">
            ✕
          </button>
        </div>
        <p id="mascotTipText" class="text-xs text-slate-700 mt-2 leading-relaxed font-medium">
          Oi! Eu sou o guia do TrocaHora. Ensine 1h do que você sabe para ganhar créditos e trocar por ajuda!
        </p>
        <div class="mt-2.5 flex items-center justify-between gap-2 pt-2 border-t border-slate-100">
          <button type="button" onclick="nextMascotTip()" class="text-[11px] font-extrabold text-indigo-600 hover:text-indigo-800">
            ✨ Próxima dica
          </button>
          <button type="button" onclick="hideMascotWidget()" class="text-[10px] font-semibold text-slate-400 hover:text-slate-600">
            Ocultar mascote
          </button>
        </div>
      </div>

      <button
        type="button"
        onclick="toggleMascotBubble()"
        title="Dicas do Mascote TrocaHora"
        class="group relative w-14 h-14 rounded-full bg-gradient-to-tr from-indigo-600 via-sky-500 to-emerald-400 p-1 shadow-lg border-2 border-white hover:scale-105 active:scale-95 transition flex items-center justify-center"
      >
        <div id="widgetMascotSlot" class="w-12 h-12 flex items-center justify-center mascot-float"></div>
        <span class="absolute -top-1 -left-1 bg-emerald-500 text-white text-[9px] font-extrabold px-1.5 py-0.5 rounded-full shadow-2xs border border-white">
          Dica
        </span>
      </button>
    </div>

    <!-- ==================== BARRA DE NAVEGAÇÃO INFERIOR FIXA ==================== -->
    <nav id="bottomNav" class="bg-white border-t border-slate-200 px-1 py-2 flex items-center justify-around shrink-0 z-10">
      <button type="button" onclick="switchTab('vitrine')" id="nav-vitrine" class="nav-tab flex flex-col items-center justify-center py-1.5 px-1 rounded-2xl transition flex-1 text-blue-600 bg-blue-50">
        <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5 mb-0.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
          <rect x="3" y="3" width="7" height="7" rx="1"></rect>
          <rect x="14" y="3" width="7" height="7" rx="1"></rect>
          <rect x="14" y="14" width="7" height="7" rx="1"></rect>
          <rect x="3" y="14" width="7" height="7" rx="1"></rect>
        </svg>
        <span class="text-[10px] font-bold">Vitrine</span>
      </button>

      <button type="button" onclick="switchTab('forum')" id="nav-forum" class="nav-tab flex flex-col items-center justify-center py-1.5 px-1 rounded-2xl transition flex-1 text-slate-500 hover:text-slate-800">
        <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5 mb-0.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
          <path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"></path>
        </svg>
        <span class="text-[10px] font-bold">Fórum</span>
      </button>

      <button type="button" onclick="switchTab('criar')" id="nav-criar" class="nav-tab flex flex-col items-center justify-center py-1.5 px-1 rounded-2xl transition flex-1 text-slate-500 hover:text-slate-800">
        <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5 mb-0.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
          <circle cx="12" cy="12" r="10"></circle>
          <line x1="12" y1="8" x2="12" y2="16"></line>
          <line x1="8" y1="12" x2="16" y2="12"></line>
        </svg>
        <span class="text-[10px] font-bold">Criar</span>
      </button>

      <button type="button" onclick="switchTab('trocas')" id="nav-trocas" class="nav-tab relative flex flex-col items-center justify-center py-1.5 px-1 rounded-2xl transition flex-1 text-slate-500 hover:text-slate-800">
        <span id="trocasCounterBadge" class="hidden absolute top-1 right-2 min-w-[16px] h-4 px-1 rounded-full bg-emerald-600 text-white text-[10px] font-extrabold flex items-center justify-center">0</span>
        <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5 mb-0.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
          <polyline points="17 1 21 5 17 9"></polyline>
          <path d="M3 11V9a4 4 0 0 1 4-4h14"></path>
          <polyline points="7 23 3 19 7 15"></polyline>
          <path d="M21 13v2a4 4 0 0 1-4 4H3"></path>
        </svg>
        <span class="text-[10px] font-bold">Trocas</span>
      </button>

      <button type="button" onclick="switchTab('loja')" id="nav-loja" class="nav-tab flex flex-col items-center justify-center py-1.5 px-1 rounded-2xl transition flex-1 text-slate-500 hover:text-slate-800">
        <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5 mb-0.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
          <polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"></polygon>
        </svg>
        <span class="text-[10px] font-bold">Plus</span>
      </button>

      <button type="button" onclick="switchTab('perfil')" id="nav-perfil" class="nav-tab flex flex-col items-center justify-center py-1.5 px-1 rounded-2xl transition flex-1 text-slate-500 hover:text-slate-800">
        <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5 mb-0.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
          <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path>
          <circle cx="12" cy="7" r="4"></circle>
        </svg>
        <span class="text-[10px] font-bold">Perfil</span>
      </button>

      <!-- Aba Exclusiva do Administrador Master (Enairar19@gmail.com) -->
      <button type="button" onclick="switchTab('admin')" id="nav-admin" class="nav-tab hidden flex-col items-center justify-center py-1.5 px-1 rounded-2xl transition flex-1 text-amber-700 hover:bg-amber-50">
        <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5 mb-0.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
          <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"></path>
        </svg>
        <span class="text-[10px] font-extrabold">Admin</span>
      </button>
    </nav>

    <!-- ==================== MODAL DINÂMICO ==================== -->
    <div id="appModal" class="hidden fixed sm:absolute inset-0 bg-slate-900/60 backdrop-blur-[2px] z-40 flex items-end sm:items-center justify-center p-2 sm:p-4">
      <div id="appModalContent" class="bg-white w-full max-w-[400px] max-h-[88dvh] rounded-3xl shadow-2xl flex flex-col overflow-hidden"></div>
    </div>

  </div>

  <script>
    // =========================================================================
    // CONSTANTES E CONFIGURAÇÃO DO ADMINISTRADOR MASTER
    // =========================================================================
    const STORAGE_KEY = 'trocahora_github_v1';
    const MASTER_ADMIN_EMAIL = 'enairar19@gmail.com';

    const MASCOT_TIPS = [
      'Oi! Eu sou o guia do TrocaHora. Aqui 1 hora ajudando vale 1 crédito para você pedir ajuda na comunidade!',
      'Dica de ouro: use o chat da troca para combinar exatamente o que será entregue dentro de 1 hora.',
      'Precisa aparecer primeiro? Use o Impulsionamento na Vitrine ou ative o TrocaHora Pro na aba Plus!',
      'Ao concluir uma troca, lembre-se da confirmação dupla: as horas só mudam quando os dois confirmam.'
    ];

    let isBusy = false;
    let activeTab = 'vitrine';
    let authTab = 'login';
    let vitrineFilter = 'Todos';
    let vitrineSearch = '';
    let selectedStars = 5;
    let adminSubTab = 'app';
    let mascotTipIndex = 0;
    let mascotBubbleOpen = false;
    let mascotWidgetHiddenSession = false;

    function buildInitialData() {
      return {
        currentUserId: null,
        config: {
          appName: 'TrocaHora',
          appSubtitle: 'Ensine o que você sabe, ganhe créditos de tempo e troque por ajuda na comunidade.',
          globalNotice: '',
          headerGradient: 'from-blue-700 via-blue-600 to-emerald-600',
          initialBonusHours: 5,
          freeOfferLimit: 2,
          monthlyExtraCap: 4,
          proPriceLabel: 'R$ 14,90/mês',
          boost24hPriceLabel: 'R$ 3,90 (24h)',
          boost48hPriceLabel: 'R$ 6,50 (48h)',
          extra1hPriceLabel: 'R$ 6,90 (+1h)',
          extra2hPriceLabel: 'R$ 11,90 (+2h)',
          mascotEnabled: true,
          mascotCustomUrl: '',
          legalText:
            '1. Troca Voluntária Sem Vínculo Trabalhista: O TrocaHora é uma rede colaborativa de troca de tempo e habilidades. Os créditos de horas têm uso exclusivo na plataforma, sem valor monetário direto entre usuários e sem vínculo empregatício.\n\n' +
            '2. LGPD (Lei nº 13.709/2018): Seus dados cadastrais e histórico de trocas são utilizados exclusivamente para funcionamento da comunidade, transparência e segurança entre membros.\n\n' +
            '3. Regras de Conduta: É obrigatório manter respeito mútuo, alinhar o escopo no chat antes de iniciar e não oferecer nem solicitar atividades ilícitas ou ilegais.\n\n' +
            '4. Recursos Digitais Opcionais (Plus): Assinatura Pro, Impulsionamento na Vitrine (24h/48h) e Pacotes de Horas Extras referem-se exclusivamente a recursos digitais da plataforma.'
        },
        users: {
          'u-admin': {
            id: 'u-admin',
            name: 'Enaira (Admin)',
            email: 'Enairar19@gmail.com',
            password: '123',
            isAdmin: true,
            isPro: true,
            banned: false,
            avatarColor: 'bg-indigo-600 text-white',
            bio: 'Administradora oficial do TrocaHora. Gerenciando a comunidade de troca de tempo e habilidades!',
            availableHours: 999999,
            extraHoursBoughtThisMonth: 0,
            skills: ['Gestão da Comunidade', 'Mentoria', 'Organização'],
            legalConsent: { accepted: true, acceptedAt: '10/12/2026 08:00' },
            reviews: [],
            history: [
              { id: 'h-adm', label: 'Conta Administrador Master (Créditos Infinitos ∞)', delta: '∞h', date: '10/12/2026' }
            ]
          },
          'u-ana': {
            id: 'u-ana',
            name: 'Ana Clara',
            email: 'ana@trocahora.com',
            password: '123',
            isAdmin: false,
            isPro: true,
            banned: false,
            avatarColor: 'bg-emerald-600 text-white',
            bio: 'Revisora de textos e estudante de Letras. Adoro ajudar com redação, gramática e normas ABNT.',
            availableHours: 6,
            extraHoursBoughtThisMonth: 0,
            skills: ['Revisão de texto', 'Normas ABNT', 'Redação'],
            legalConsent: { accepted: true, acceptedAt: '10/12/2026 09:30' },
            reviews: [
              {
                id: 'r-1',
                fromName: 'Lucas Mendes',
                rating: 5,
                comment: 'Revisão impecável e entregue dentro de 1 hora!',
                title: 'Revisão de texto e normas ABNT',
                date: '11/12/2026'
              }
            ],
            history: [
              { id: 'h-1', label: 'Bônus inicial da comunidade', delta: '+5h', date: '10/12/2026' },
              { id: 'h-2', label: 'Ajudou Lucas com Revisão de texto', delta: '+1h', date: '11/12/2026' }
            ]
          },
          'u-lucas': {
            id: 'u-lucas',
            name: 'Lucas Mendes',
            email: 'lucas@trocahora.com',
            password: '123',
            isAdmin: false,
            isPro: false,
            banned: false,
            avatarColor: 'bg-blue-600 text-white',
            bio: 'Analista administrativo. Ensino planilhas no Excel/Google Sheets e organização financeira.',
            availableHours: 5,
            extraHoursBoughtThisMonth: 0,
            skills: ['Organização de planilha', 'Excel básico', 'Controle financeiro'],
            legalConsent: { accepted: true, acceptedAt: '10/12/2026 10:15' },
            reviews: [
              {
                id: 'r-2',
                fromName: 'Mariana Costa',
                rating: 5,
                comment: 'Muito paciente para ensinar fórmulas do zero!',
                title: 'Organização de planilha financeira',
                date: '12/12/2026'
              }
            ],
            history: [
              { id: 'h-3', label: 'Bônus inicial da comunidade', delta: '+5h', date: '10/12/2026' }
            ]
          },
          'u-mariana': {
            id: 'u-mariana',
            name: 'Mariana Costa',
            email: 'mariana@trocahora.com',
            password: '123',
            isAdmin: false,
            isPro: false,
            banned: false,
            avatarColor: 'bg-sky-600 text-white',
            bio: 'Designer visual. Crio apresentações limpas e slides profissionais para aulas e reuniões.',
            availableHours: 5,
            extraHoursBoughtThisMonth: 0,
            skills: ['Design de slides', 'Canva', 'Identidade visual'],
            legalConsent: { accepted: true, acceptedAt: '11/12/2026 14:00' },
            reviews: [],
            history: [
              { id: 'h-4', label: 'Bônus inicial da comunidade', delta: '+5h', date: '11/12/2026' }
            ]
          }
        },
        listings: [
          {
            id: 'lst-1',
            authorId: 'u-ana',
            type: 'oferta',
            modality: 'Online',
            boosted: true,
            boostDuration: '24h',
            title: 'Revisão de texto e normas ABNT',
            description: 'Reviso até 5 páginas de trabalho acadêmico, artigo ou currículo com foco em clareza e ortografia.',
            hours: 1
          },
          {
            id: 'lst-2',
            authorId: 'u-mariana',
            type: 'oferta',
            modality: 'Online',
            boosted: false,
            boostDuration: '',
            title: 'Design de slides para apresentação',
            description: 'Transformo seu rascunho em até 8 slides modernos, organizados e fáceis de apresentar.',
            hours: 2
          },
          {
            id: 'lst-3',
            authorId: 'u-lucas',
            type: 'oferta',
            modality: 'Online',
            boosted: false,
            boostDuration: '',
            title: 'Organização de planilha pessoal ou de estudos',
            description: 'Monto uma planilha pronta com somas automáticas e categorias para facilitar sua rotina.',
            hours: 1
          },
          {
            id: 'lst-4',
            authorId: 'u-ana',
            type: 'pedido',
            modality: 'Presencial',
            boosted: false,
            boostDuration: '',
            title: 'Preciso de ajuda para organizar estante de livros',
            description: 'Busco alguém para ajudar a separar e catalogar meus livros por gênero em 1 hora.',
            hours: 1
          }
        ],
        exchanges: [],
        forumPosts: [
          {
            id: 'fp-1',
            authorId: 'u-ana',
            tag: 'Regras e Dicas',
            title: 'Como combinar o que cabe dentro de 1 hora?',
            body: 'Dica prática: antes de aceitar uma troca, sempre uso o chat da troca para combinar exatamente o que será entregue naquela 1 hora. Assim fica justo e claro para os dois!',
            likes: ['u-lucas', 'u-mariana'],
            createdAt: '12/12/2026 10:15',
            comments: [
              {
                id: 'fc-1',
                authorId: 'u-lucas',
                text: 'Concordo totalmente! Alinhar o escopo no chat evita qualquer mal-entendido.',
                createdAt: '12/12/2026 10:42'
              }
            ]
          }
        ]
      };
    }

    function loadState() {
      try {
        const raw = window.localStorage.getItem(STORAGE_KEY);
        if (!raw) return buildInitialData();
        const parsed = JSON.parse(raw);
        if (!parsed || typeof parsed !== 'object' || !parsed.users) return buildInitialData();
        const defaults = buildInitialData();
        parsed.config = Object.assign({}, defaults.config, parsed.config || {});
        return parsed;
      } catch (err) {
        return buildInitialData();
      }
    }

    let state = loadState();

    function saveState() {
      try {
        window.localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (err) {
        // Continua operando em memória caso localStorage esteja bloqueado
      }
    }

    // =========================================================================
    // HELPERS DE ADMINISTRADOR, MASCOTE SVG E UTILITÁRIOS
    // =========================================================================
    function isMasterAdmin(user) {
      if (!user) return false;
      return Boolean(user.isAdmin) || String(user.email || '').trim().toLowerCase() === MASTER_ADMIN_EMAIL;
    }

    function ensureMasterAdminPrivileges(user) {
      if (!user) return;
      if (String(user.email || '').trim().toLowerCase() === MASTER_ADMIN_EMAIL) {
        user.isAdmin = true;
        user.isPro = true;
        user.banned = false;
        user.availableHours = 999999;
      }
    }

    function formatHoursLabel(user) {
      if (isMasterAdmin(user)) return '∞h';
      return `${Number(user.availableHours || 0)}h`;
    }

    function formatNow() {
      const now = new Date();
      return now.toLocaleDateString('pt-BR') + ' ' + now.toLocaleTimeString('pt-BR', { hour: '2-digit', minute: '2-digit' });
    }

    function formatTime() {
      return new Date().toLocaleTimeString('pt-BR', { hour: '2-digit', minute: '2-digit' });
    }

    function escapeHtml(str) {
      return String(str || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    function getInitials(name) {
      return (name || 'U')
        .trim()
        .split(/\s+/)
        .map((p) => p[0])
        .slice(0, 2)
        .join('')
        .toUpperCase();
    }

    function getCurrentUser() {
      if (!state.currentUserId) return null;
      const u = state.users[state.currentUserId] || null;
      if (u) ensureMasterAdminPrivileges(u);
      return u;
    }

    function getUser(id) {
      const u = state.users[id];
      if (u) {
        ensureMasterAdminPrivileges(u);
        return u;
      }
      return {
        id,
        name: 'Membro',
        email: '',
        isAdmin: false,
        isPro: false,
        avatarColor: 'bg-slate-600 text-white',
        bio: '',
        availableHours: 5,
        skills: [],
        reviews: [],
        history: []
      };
    }

    function getReservedHours(userId) {
      const u = getUser(userId);
      if (isMasterAdmin(u)) return 0;
      return state.exchanges
        .filter((ex) => ex.requesterId === userId && (ex.status === 'aguardando_aceite' || ex.status === 'em_andamento'))
        .reduce((sum, ex) => sum + Number(ex.hours || 0), 0);
    }

    function getRatingSummary(userId) {
      const user = getUser(userId);
      const list = Array.isArray(user.reviews) ? user.reviews : [];
      if (list.length === 0) return { label: 'Novo', count: 0 };
      const avg = list.reduce((acc, r) => acc + Number(r.rating || 5), 0) / list.length;
      return { label: avg.toFixed(1), count: list.length };
    }

    // Mascote ilustrado em SVG inline (autocontido no index.html para GitHub)
    function buildMascotSvgHtml(sizePxClass = 'w-12 h-12') {
      return `
        <svg viewBox="0 0 120 120" class="${sizePxClass} overflow-visible select-none" xmlns="http://www.w3.org/2000/svg" aria-label="Mascote TrocaHora">
          <defs>
            <linearGradient id="mascotBodyGrad" x1="15%" y1="10%" x2="85%" y2="95%">
              <stop offset="0%" stop-color="#93c5fd" />
              <stop offset="50%" stop-color="#60a5fa" />
              <stop offset="100%" stop-color="#c4b5fd" />
            </linearGradient>
            <linearGradient id="mascotAntLeft" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stop-color="#bae6fd" />
              <stop offset="100%" stop-color="#818cf8" />
            </linearGradient>
            <linearGradient id="mascotAntRight" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stop-color="#fde68a" />
              <stop offset="100%" stop-color="#f472b6" />
            </linearGradient>
          </defs>
          <!-- Antenas -->
          <path d="M46 32 Q40 16 32 14" fill="none" stroke="#6366f1" stroke-width="4" stroke-linecap="round" />
          <circle cx="31" cy="13" r="6.5" fill="url(#mascotAntLeft)" stroke="#4338ca" stroke-width="2" />
          <path d="M74 32 Q80 16 88 14" fill="none" stroke="#6366f1" stroke-width="4" stroke-linecap="round" />
          <circle cx="89" cy="13" r="6.5" fill="url(#mascotAntRight)" stroke="#4338ca" stroke-width="2" />
          <!-- Braços abertos acolhedores -->
          <path d="M31 62 Q14 54 12 43 Q11 38 16 38 Q20 38 21 43 Q23 49 33 54" fill="url(#mascotBodyGrad)" stroke="#4338ca" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" />
          <path d="M89 62 Q106 54 108 43 Q109 38 104 38 Q100 38 99 43 Q97 49 87 54" fill="url(#mascotBodyGrad)" stroke="#4338ca" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" />
          <!-- Corpo -->
          <path d="M30 62 C30 34 42 26 60 26 C78 26 90 34 90 62 C90 84 82 96 68 97 L68 106 C68 110 56 110 56 106 L56 97 C42 96 30 84 30 62 Z" fill="url(#mascotBodyGrad)" stroke="#4338ca" stroke-width="2.6" stroke-linejoin="round" />
          <!-- Pezinho direito -->
          <path d="M68 96 L79 97 C83 97 84 106 79 107 L68 107 Z" fill="#fbcfe8" stroke="#4338ca" stroke-width="2.4" stroke-linejoin="round" />
          <!-- Brilho superior -->
          <ellipse cx="44" cy="36" rx="5" ry="3" transform="rotate(-25 44 36)" fill="#ffffff" opacity="0.65" />
          <!-- Sobrancelhas e olhos -->
          <path d="M42 46 Q46 43 50 45" fill="none" stroke="#312e81" stroke-width="2.2" stroke-linecap="round" />
          <path d="M70 45 Q74 43 78 46" fill="none" stroke="#312e81" stroke-width="2.2" stroke-linecap="round" />
          <circle cx="46" cy="54" r="7" fill="#312e81" />
          <circle cx="44" cy="51.5" r="2.5" fill="#ffffff" />
          <circle cx="48.5" cy="56" r="1.2" fill="#ffffff" />
          <circle cx="74" cy="54" r="7" fill="#312e81" />
          <circle cx="72" cy="51.5" r="2.5" fill="#ffffff" />
          <circle cx="76.5" cy="56" r="1.2" fill="#ffffff" />
          <!-- Bochechas -->
          <ellipse cx="37" cy="61" rx="4.5" ry="2.5" fill="#fda4af" opacity="0.75" />
          <ellipse cx="83" cy="61" rx="4.5" ry="2.5" fill="#fda4af" opacity="0.75" />
          <!-- Sorriso -->
          <path d="M52 63 Q60 73 68 63 Z" fill="#e11d48" stroke="#312e81" stroke-width="2" stroke-linejoin="round" />
          <path d="M55 68 Q60 72 65 68" fill="#fda4af" />
        </svg>
      `;
    }

    function renderMascotIntoSlot(slotEl, sizeClass) {
      if (!slotEl) return;
      const cfg = state.config;
      if (cfg.mascotEnabled === false) {
        slotEl.innerHTML = '';
        return;
      }
      const customUrl = String(cfg.mascotCustomUrl || '').trim();
      if (customUrl) {
        const safeUrl = escapeHtml(customUrl);
        slotEl.innerHTML = `
          <img
            src="${safeUrl}"
            alt="Mascote ${escapeHtml(cfg.appName)}"
            onerror="this.replaceWith(Object.assign(document.createElement('div'), { innerHTML: buildMascotSvgHtml('${sizeClass}') }))"
            class="${sizeClass} object-contain"
          />
        `;
      } else {
        slotEl.innerHTML = buildMascotSvgHtml(sizeClass);
      }
    }

    function getMascotEmptyStateHtml() {
      if (state.config.mascotEnabled === false) return '';
      return `<div class="flex justify-center mascot-float">${buildMascotSvgHtml('w-20 h-20')}</div>`;
    }

    function syncMascotVisuals() {
      const enabled = state.config.mascotEnabled !== false;
      const authWrap = document.getElementById('authMascotWrap');
      const headerWrap = document.getElementById('headerMascotWrap');
      const widget = document.getElementById('mascotHelperWidget');
      const me = getCurrentUser();

      if (authWrap) {
        authWrap.classList.toggle('hidden', !enabled);
        renderMascotIntoSlot(document.getElementById('authMascotSlot'), 'w-24 h-24');
      }
      if (headerWrap) {
        headerWrap.classList.toggle('hidden', !enabled);
        renderMascotIntoSlot(document.getElementById('headerMascotSlot'), 'w-10 h-10');
      }
      if (widget) {
        if (enabled && me && !mascotWidgetHiddenSession) {
          widget.classList.remove('hidden');
          renderMascotIntoSlot(document.getElementById('widgetMascotSlot'), 'w-12 h-12');
        } else {
          widget.classList.add('hidden');
        }
      }
    }

    window.toggleMascotBubble = function () {
      mascotBubbleOpen = !mascotBubbleOpen;
      const bubble = document.getElementById('mascotBubble');
      if (!bubble) return;
      if (mascotBubbleOpen) {
        document.getElementById('mascotTipText').textContent = MASCOT_TIPS[mascotTipIndex % MASCOT_TIPS.length];
        bubble.classList.remove('hidden');
      } else {
        bubble.classList.add('hidden');
      }
    };

    window.closeMascotBubble = function () {
      mascotBubbleOpen = false;
      const bubble = document.getElementById('mascotBubble');
      if (bubble) bubble.classList.add('hidden');
    };

    window.nextMascotTip = function () {
      mascotTipIndex = (mascotTipIndex + 1) % MASCOT_TIPS.length;
      document.getElementById('mascotTipText').textContent = MASCOT_TIPS[mascotTipIndex];
    };

    window.hideMascotWidget = function () {
      mascotWidgetHiddenSession = true;
      mascotBubbleOpen = false;
      const widget = document.getElementById('mascotHelperWidget');
      if (widget) widget.classList.add('hidden');
      showToast('Mascote ocultado', 'Você pode reativá-lo a qualquer momento no Perfil.', 'blue');
    };

    window.restoreMascotWidget = function () {
      mascotWidgetHiddenSession = false;
      mascotBubbleOpen = true;
      syncMascotVisuals();
      const bubble = document.getElementById('mascotBubble');
      if (bubble) {
        document.getElementById('mascotTipText').textContent = MASCOT_TIPS[mascotTipIndex % MASCOT_TIPS.length];
        bubble.classList.remove('hidden');
      }
    };

    function showToast(title, subtitle, tone = 'blue') {
      const area = document.getElementById('toastArea');
      if (!area) return;
      const styles = {
        blue: 'bg-blue-950 border-blue-700 text-white',
        emerald: 'bg-emerald-950 border-emerald-700 text-white',
        amber: 'bg-amber-950 border-amber-700 text-white',
        rose: 'bg-rose-950 border-rose-700 text-white'
      };
      const el = document.createElement('div');
      el.className = `${styles[tone] || styles.blue} border rounded-2xl px-4 py-3 shadow-xl pointer-events-auto transition-opacity duration-200`;
      el.innerHTML = `
        <p class="text-xs font-extrabold">${escapeHtml(title)}</p>
        <p class="text-[11px] opacity-90 mt-0.5">${escapeHtml(subtitle)}</p>
      `;
      area.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        setTimeout(() => el.remove(), 220);
      }, 3000);
    }

    function openModal(html) {
      const modal = document.getElementById('appModal');
      const content = document.getElementById('appModalContent');
      content.innerHTML = html;
      modal.classList.remove('hidden');
    }

    window.closeModal = function () {
      document.getElementById('appModal').classList.add('hidden');
      document.getElementById('appModalContent').innerHTML = '';
    };

    // =========================================================================
    // 1. AUTENTICAÇÃO (ENTRAR / CRIAR CONTA COM ACEITE LEGAL)
    // =========================================================================
    window.switchAuthTab = function (tab) {
      authTab = tab;
      const loginBtn = document.getElementById('tabLoginBtn');
      const regBtn = document.getElementById('tabRegisterBtn');
      const extraFields = document.getElementById('registerExtraFields');
      const consentBox = document.getElementById('registerConsentBox');
      const submitBtn = document.getElementById('authSubmitButton');

      if (tab === 'login') {
        loginBtn.className = 'py-2 text-xs font-bold rounded-xl bg-white text-blue-700 shadow-2xs transition';
        regBtn.className = 'py-2 text-xs font-bold rounded-xl text-slate-500 hover:text-slate-800 transition';
        extraFields.classList.add('hidden');
        consentBox.classList.add('hidden');
        submitBtn.textContent = 'Entrar';
      } else {
        regBtn.className = 'py-2 text-xs font-bold rounded-xl bg-white text-emerald-700 shadow-2xs transition';
        loginBtn.className = 'py-2 text-xs font-bold rounded-xl text-slate-500 hover:text-slate-800 transition';
        extraFields.classList.remove('hidden');
        consentBox.classList.remove('hidden');
        submitBtn.textContent = `Criar Conta e Ganhar +${state.config.initialBonusHours}h`;
      }
    };

    window.submitAuthForm = function (event) {
      event.preventDefault();
      if (isBusy) return;
      isBusy = true;

      try {
        const email = document.getElementById('authEmail').value.trim().toLowerCase();
        const password = document.getElementById('authPassword').value.trim();
        if (!email || !password) return;

        if (authTab === 'login') {
          const found = Object.values(state.users).find((u) => String(u.email || '').toLowerCase() === email);
          if (!found) {
            showToast('E-mail não encontrado', 'Clique em "Criar Conta" para cadastrar seu perfil.', 'amber');
            return;
          }
          if (found.banned && !isMasterAdmin(found)) {
            showToast('Conta suspensa', 'Entre em contato com a administração da comunidade.', 'rose');
            return;
          }
          if (found.password !== password && email !== MASTER_ADMIN_EMAIL) {
            showToast('Senha incorreta', 'Verifique sua senha e tente novamente.', 'rose');
            return;
          }

          ensureMasterAdminPrivileges(found);
          state.currentUserId = found.id;
          mascotBubbleOpen = true;
          saveState();
          document.getElementById('authScreen').classList.add('hidden');
          renderApp();

          if (isMasterAdmin(found)) {
            showToast('Bem-vinda, Admin Master! 👑', 'Você tem créditos infinitos (∞) e acesso total ao painel Admin.', 'emerald');
          } else {
            showToast(`Olá, ${found.name.split(' ')[0]}!`, `Você tem ${found.availableHours}h livres na carteira.`, 'emerald');
          }
        } else {
          const name = document.getElementById('regName').value.trim();
          const skillsRaw = document.getElementById('regSkills').value.trim();
          const consentChecked = document.getElementById('consentCheckbox').checked;

          if (!name) {
            showToast('Informe seu nome', 'Digite seu nome completo para criar a conta.', 'amber');
            return;
          }
          if (!consentChecked) {
            showToast('Aceite obrigatório', 'Concorde com os Termos de Uso, LGPD e Regras da Comunidade.', 'amber');
            openLegalModal();
            return;
          }
          const exists = Object.values(state.users).find((u) => String(u.email || '').toLowerCase() === email);
          if (exists) {
            showToast('E-mail já cadastrado', 'Use a aba "Entrar" para acessar sua conta.', 'amber');
            return;
          }

          const isMaster = email === MASTER_ADMIN_EMAIL;
          const newId = 'u-' + Date.now();
          const nowStr = formatNow();
          const bonus = Number(state.config.initialBonusHours || 5);
          const skills = skillsRaw
            ? skillsRaw.split(',').map((s) => s.trim()).filter(Boolean)
            : ['Colaboração na comunidade'];

          state.users[newId] = {
            id: newId,
            name,
            email: isMaster ? 'Enairar19@gmail.com' : email,
            password,
            isAdmin: isMaster,
            isPro: isMaster,
            banned: false,
            avatarColor: isMaster ? 'bg-indigo-600 text-white' : 'bg-blue-600 text-white',
            bio: isMaster
              ? 'Administradora oficial do TrocaHora!'
              : `Membro do ${state.config.appName} pronto para ensinar e aprender!`,
            availableHours: isMaster ? 999999 : bonus,
            extraHoursBoughtThisMonth: 0,
            skills,
            legalConsent: { accepted: true, acceptedAt: nowStr },
            reviews: [],
            history: [
              {
                id: 'h-' + Date.now(),
                label: isMaster ? 'Conta Administrador Master (∞)' : 'Bônus de boas-vindas ao criar conta',
                delta: isMaster ? '∞h' : `+${bonus}h`,
                date: nowStr
              }
            ]
          };

          state.currentUserId = newId;
          mascotBubbleOpen = true;
          saveState();
          document.getElementById('authScreen').classList.add('hidden');
          renderApp();
          showToast(
            isMaster ? 'Conta Admin criada! 👑' : `Conta criada! +${bonus}h na carteira 🎉`,
            'Seu aceite dos termos e leis foi registrado.',
            'emerald'
          );
        }
      } finally {
        isBusy = false;
      }
    };

    window.logoutUser = function () {
      state.currentUserId = null;
      activeTab = 'vitrine';
      saveState();
      closeModal();
      document.getElementById('authForm').reset();
      switchAuthTab('login');
      syncBranding();
      document.getElementById('authScreen').classList.remove('hidden');
    };

    // =========================================================================
    // MODAL DE TERMOS DE USO, LGPD E REGRAS
    // =========================================================================
    window.openLegalModal = function () {
      const me = getCurrentUser();
      const alreadyAccepted = Boolean(me && me.legalConsent && me.legalConsent.accepted);
      const paragraphs = String(state.config.legalText || '')
        .split(/\n+/)
        .filter(Boolean)
        .map((p) => `<div class="bg-slate-50 border border-slate-200 rounded-2xl p-3 text-xs text-slate-700 leading-relaxed">${escapeHtml(p)}</div>`)
        .join('');

      openModal(`
        <div class="flex flex-col max-h-[85dvh]">
          <div class="p-4 bg-gradient-to-r from-blue-700 to-emerald-600 text-white flex items-center justify-between shrink-0">
            <div>
              <h2 class="text-sm font-extrabold">Termos de Uso, LGPD e Regras</h2>
              <p class="text-[10px] text-blue-100">Transparência, segurança e conformidade legal</p>
            </div>
            <button type="button" onclick="closeModal()" class="w-8 h-8 rounded-full bg-white/15 hover:bg-white/25 text-white font-bold">✕</button>
          </div>
          <div class="p-4 overflow-y-auto app-scroll space-y-2.5">
            ${paragraphs}
          </div>
          <div class="p-3.5 border-t border-slate-200 bg-white shrink-0">
            ${
              me && !alreadyAccepted
                ? `<button type="button" onclick="confirmLegalConsent()" class="w-full py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-extrabold">
                    Li e Concordo com os Termos e Leis
                   </button>`
                : `<button type="button" onclick="confirmLegalFromSignup()" class="w-full py-2.5 rounded-xl bg-blue-600 hover:bg-blue-700 text-white text-xs font-extrabold">
                    Entendi e Concordo
                   </button>`
            }
          </div>
        </div>
      `);
    };

    window.confirmLegalFromSignup = function () {
      const box = document.getElementById('consentCheckbox');
      if (box) box.checked = true;
      closeModal();
    };

    window.confirmLegalConsent = function () {
      const me = getCurrentUser();
      if (me) {
        me.legalConsent = { accepted: true, acceptedAt: formatNow() };
        saveState();
        renderApp();
        showToast('Termos aceitos!', 'Data e hora registradas no seu perfil.', 'emerald');
      }
      closeModal();
    };

    // =========================================================================
    // SINCRONIZAÇÃO VISUAL, CABEÇALHO E NAVEGAÇÃO
    // =========================================================================
    function syncBranding() {
      const cfg = state.config;
      document.title = `${cfg.appName} - Comunidade de Banco de Horas`;
      document.getElementById('authAppTitle').textContent = cfg.appName;
      document.getElementById('authAppSubtitle').textContent = cfg.appSubtitle;
      document.getElementById('authBonusTag').textContent = `🎁 Novo cadastro ganha +${cfg.initialBonusHours} horas grátis`;
      document.getElementById('headerAppName').textContent = cfg.appName;

      const header = document.getElementById('appHeader');
      header.className = `bg-gradient-to-r ${cfg.headerGradient} text-white px-4 pt-3.5 pb-3 shrink-0 shadow-md z-10`;

      const noticeBar = document.getElementById('globalNoticeBar');
      if (cfg.globalNotice && cfg.globalNotice.trim()) {
        noticeBar.textContent = '📢 ' + cfg.globalNotice.trim();
        noticeBar.classList.remove('hidden');
      } else {
        noticeBar.classList.add('hidden');
      }

      syncMascotVisuals();
    }

    window.switchTab = function (tab) {
      const me = getCurrentUser();
      if (tab === 'admin' && !isMasterAdmin(me)) return;
      activeTab = tab;

      document.querySelectorAll('.nav-tab').forEach((btn) => {
        btn.classList.remove('text-blue-600', 'bg-blue-50', 'bg-amber-50');
        if (btn.id === 'nav-admin') btn.classList.add('text-amber-700');
        else btn.classList.add('text-slate-500');
      });

      const currentBtn = document.getElementById(`nav-${tab}`);
      if (currentBtn) {
        if (tab === 'admin') {
          currentBtn.classList.add('bg-amber-50', 'text-amber-800');
        } else {
          currentBtn.classList.remove('text-slate-500');
          currentBtn.classList.add('text-blue-600', 'bg-blue-50');
        }
      }
      renderApp();
    };

    function updateHeader() {
      const me = getCurrentUser();
      if (!me) return;
      syncBranding();

      const adminNav = document.getElementById('nav-admin');
      const roleBadge = document.getElementById('headerRoleBadge');

      if (isMasterAdmin(me)) {
        adminNav.classList.remove('hidden');
        adminNav.classList.add('flex');
        roleBadge.textContent = 'ADMIN';
        roleBadge.className = 'text-[9px] font-black uppercase px-1.5 py-0.5 rounded-md bg-amber-400 text-slate-950';
      } else {
        adminNav.classList.add('hidden');
        adminNav.classList.remove('flex');
        if (me.isPro) {
          roleBadge.textContent = 'PRO';
          roleBadge.className = 'text-[9px] font-black uppercase px-1.5 py-0.5 rounded-md bg-emerald-400 text-slate-950';
        } else {
          roleBadge.className = 'hidden';
        }
      }

      const reserved = getReservedHours(me.id);
      document.getElementById('headerGreeting').textContent = `Olá, ${me.name.split(' ')[0]}`;
      document.getElementById('headerWalletBadge').textContent = isMasterAdmin(me)
        ? '∞h ilimitadas'
        : `${me.availableHours}h livres · ${reserved}h res.`;

      const activeExchangesCount = state.exchanges.filter((ex) => {
        const mine = ex.requesterId === me.id || ex.providerId === me.id;
        if (!mine) return false;
        if (ex.status === 'aguardando_aceite' || ex.status === 'em_andamento') return true;
        if (ex.status === 'concluida') {
          if (ex.requesterId === me.id && !ex.requesterReviewed) return true;
          if (ex.providerId === me.id && !ex.providerReviewed) return true;
        }
        return false;
      }).length;

      const badge = document.getElementById('trocasCounterBadge');
      if (activeExchangesCount > 0) {
        badge.textContent = activeExchangesCount;
        badge.classList.remove('hidden');
      } else {
        badge.classList.add('hidden');
      }
    }

    function renderApp() {
      const me = getCurrentUser();
      if (!me) {
        syncBranding();
        document.getElementById('authScreen').classList.remove('hidden');
        return;
      }
      document.getElementById('authScreen').classList.add('hidden');
      updateHeader();

      const main = document.getElementById('appMain');
      if (activeTab === 'vitrine') renderVitrine(main);
      else if (activeTab === 'forum') renderForum(main);
      else if (activeTab === 'criar') renderCriar(main);
      else if (activeTab === 'trocas') renderTrocas(main);
      else if (activeTab === 'loja') renderLoja(main);
      else if (activeTab === 'perfil') renderPerfil(main);
      else if (activeTab === 'admin' && isMasterAdmin(me)) renderAdmin(main);
    }

    // =========================================================================
    // 2. ABA VITRINE (COM IMPULSIONAMENTO 24h/48h E MASCOTE NOS ESTADOS VAZIOS)
    // =========================================================================
    function renderVitrine(container) {
      const filters = ['Todos', 'Destaques', 'Ofertas', 'Pedidos', 'Online', 'Presencial'];
      const q = vitrineSearch.toLowerCase();

      const sorted = [...state.listings].sort((a, b) => (b.boosted ? 1 : 0) - (a.boosted ? 1 : 0));

      const items = sorted.filter((item) => {
        const author = getUser(item.authorId);
        if (vitrineFilter === 'Destaques' && !item.boosted) return false;
        if (vitrineFilter === 'Ofertas' && item.type !== 'oferta') return false;
        if (vitrineFilter === 'Pedidos' && item.type !== 'pedido') return false;
        if (vitrineFilter === 'Online' && item.modality !== 'Online') return false;
        if (vitrineFilter === 'Presencial' && item.modality !== 'Presencial') return false;
        if (!q) return true;
        return (
          item.title.toLowerCase().includes(q) ||
          item.description.toLowerCase().includes(q) ||
          author.name.toLowerCase().includes(q)
        );
      });

      container.innerHTML = `
        <div class="space-y-4">
          <div class="relative">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
              <circle cx="11" cy="11" r="8"></circle>
              <line x1="21" y1="21" x2="16.65" y2="16.65"></line>
            </svg>
            <input
              type="text"
              value="${escapeHtml(vitrineSearch)}"
              oninput="onVitrineSearch(this.value)"
              placeholder="Buscar habilidade, pessoa ou favor..."
              class="w-full bg-white border border-slate-200 rounded-2xl pl-10 pr-4 py-2.5 text-sm shadow-2xs focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div class="flex gap-1.5 overflow-x-auto pb-1 no-scrollbar">
            ${filters
              .map(
                (f) => `
                <button
                  type="button"
                  onclick="setVitrineFilter('${f}')"
                  class="px-3 py-1.5 rounded-full text-xs font-bold whitespace-nowrap transition ${
                    vitrineFilter === f
                      ? 'bg-blue-600 text-white shadow-2xs'
                      : 'bg-white text-slate-600 border border-slate-200 hover:bg-slate-100'
                  }"
                >
                  ${f === 'Destaques' ? '⚡ Destaques' : f}
                </button>
              `
              )
              .join('')}
          </div>

          <div class="space-y-3">
            ${
              items.length === 0
                ? `<div class="bg-white rounded-3xl p-7 text-center border border-slate-200 space-y-2">
                    ${getMascotEmptyStateHtml()}
                    <p class="text-sm font-extrabold text-slate-800">Nenhum resultado encontrado</p>
                    <p class="text-xs text-slate-500">Tente outro filtro ou publique sua habilidade na aba Criar!</p>
                   </div>`
                : items
                    .map((item) => {
                      const author = getUser(item.authorId);
                      const rating = getRatingSummary(author.id);
                      const isOffer = item.type === 'oferta';
                      const isOnline = item.modality === 'Online';
                      const isMine = item.authorId === state.currentUserId;
                      const iAmAdmin = isMasterAdmin(getCurrentUser());

                      return `
                        <article class="bg-white rounded-2xl p-4 border ${
                          item.boosted ? 'border-amber-400 ring-2 ring-amber-200/60' : 'border-slate-200/90'
                        } shadow-2xs space-y-2.5">
                          ${
                            item.boosted
                              ? `<div class="flex items-center justify-between text-[10px] font-extrabold text-amber-800 bg-amber-50 border border-amber-200 px-2.5 py-1 rounded-xl">
                                  <span>⚡ DESTAQUE (${escapeHtml(item.boostDuration || '24h')})</span>
                                  <span>Topo prioritário</span>
                                 </div>`
                              : ''
                          }

                          <div class="flex items-start justify-between gap-2">
                            <button type="button" onclick="openPublicProfile('${author.id}')" class="flex items-center gap-2.5 text-left group">
                              <div class="w-10 h-10 rounded-full ${author.avatarColor} font-extrabold text-xs flex items-center justify-center shrink-0">
                                ${getInitials(author.name)}
                              </div>
                              <div>
                                <div class="flex items-center gap-1.5 flex-wrap">
                                  <span class="text-xs font-extrabold text-slate-800 group-hover:text-blue-600 group-hover:underline">
                                    ${escapeHtml(author.name)}
                                  </span>
                                  ${
                                    isMasterAdmin(author)
                                      ? `<span class="text-[9px] font-black bg-indigo-100 text-indigo-800 px-1.5 py-0.5 rounded">ADMIN</span>`
                                      : author.isPro
                                      ? `<span class="text-[9px] font-black bg-emerald-100 text-emerald-800 px-1.5 py-0.5 rounded">PRO</span>`
                                      : ''
                                  }
                                  <span class="text-[10px] font-bold text-amber-600 bg-amber-50 px-1.5 py-0.5 rounded-md">
                                    ★ ${rating.label}
                                  </span>
                                </div>
                                <div class="flex items-center gap-1.5 mt-0.5">
                                  <span class="text-[10px] font-bold px-2 py-0.5 rounded-md ${
                                    isOffer ? 'bg-blue-50 text-blue-700' : 'bg-emerald-50 text-emerald-700'
                                  }">
                                    ${isOffer ? 'Oferta' : 'Pedido'}
                                  </span>
                                  <span class="text-[10px] font-semibold px-2 py-0.5 rounded-md ${
                                    isOnline ? 'bg-sky-50 text-sky-700' : 'bg-indigo-50 text-indigo-700'
                                  }">
                                    ${isOnline ? '🌐 Online' : '📍 Presencial'}
                                  </span>
                                </div>
                              </div>
                            </button>

                            <span class="bg-emerald-50 text-emerald-700 border border-emerald-200 font-extrabold text-xs px-2.5 py-1 rounded-xl shrink-0">
                              ${item.hours}h
                            </span>
                          </div>

                          <div>
                            <h3 class="font-bold text-sm text-slate-900">${escapeHtml(item.title)}</h3>
                            <p class="text-xs text-slate-600 mt-1 leading-relaxed">${escapeHtml(item.description)}</p>
                          </div>

                          <div class="pt-2.5 border-t border-slate-100 flex items-center justify-between gap-2">
                            <span class="text-[11px] text-slate-400 font-medium">Toque no nome para ver perfil</span>
                            <div class="flex items-center gap-2">
                              ${
                                isMine && !item.boosted
                                  ? `<button type="button" onclick="boostListing('${item.id}', '24h')" class="bg-amber-100 hover:bg-amber-200 text-amber-900 text-[11px] font-extrabold px-2.5 py-1.5 rounded-xl">
                                      ⚡ Destacar
                                     </button>`
                                  : ''
                              }
                              ${
                                isMine || iAmAdmin
                                  ? `<button type="button" onclick="deleteListing('${item.id}')" class="text-xs font-bold text-rose-600 hover:underline px-2 py-1">
                                      Remover
                                     </button>`
                                  : ''
                              }
                              ${
                                !isMine
                                  ? `<button type="button" onclick="openRequestRuleModal('${item.id}')" class="${
                                      isOffer ? 'bg-blue-600 hover:bg-blue-700' : 'bg-emerald-600 hover:bg-emerald-700'
                                    } text-white text-xs font-bold px-3.5 py-2 rounded-xl shadow-2xs transition active:scale-95">
                                      ${isOffer ? 'Solicitar Troca' : 'Oferecer Ajuda'}
                                     </button>`
                                  : ''
                              }
                            </div>
                          </div>
                        </article>
                      `;
                    })
                    .join('')
            }
          </div>
        </div>
      `;
    }

    window.onVitrineSearch = function (val) {
      vitrineSearch = val;
      renderVitrine(document.getElementById('appMain'));
    };

    window.setVitrineFilter = function (f) {
      vitrineFilter = f;
      renderVitrine(document.getElementById('appMain'));
    };

    window.boostListing = function (id, duration = '24h') {
      const item = state.listings.find((l) => l.id === id);
      if (!item) return;
      const me = getCurrentUser();
      item.boosted = true;
      item.boostDuration = duration;
      saveState();
      renderApp();
      const priceLabel = duration === '48h' ? state.config.boost48hPriceLabel : state.config.boost24hPriceLabel;
      showToast(
        isMasterAdmin(me) ? `Impulsionado ${duration} grátis (Admin)! ⚡` : `Destaque ${duration} ativado! ⚡`,
        `Sua publicação subiu para o topo (${priceLabel}).`,
        'amber'
      );
    };

    window.deleteListing = function (id) {
      state.listings = state.listings.filter((item) => item.id !== id);
      saveState();
      renderApp();
      showToast('Publicação removida', 'O cartão foi retirado da Vitrine.', 'blue');
    };

    window.openRequestRuleModal = function (listingId) {
      const item = state.listings.find((l) => l.id === listingId);
      if (!item) return;

      const partner = getUser(item.authorId);
      const me = getCurrentUser();
      const isOffer = item.type === 'oferta';
      const adminUnlimited = isMasterAdmin(me);

      if (isOffer && !adminUnlimited && me.availableHours < item.hours) {
        showToast('Saldo insuficiente', `Você precisa de ${item.hours}h livres (tem ${me.availableHours}h).`, 'rose');
        return;
      }

      openModal(`
        <div class="p-5 space-y-4 overflow-y-auto app-scroll">
          <div class="flex items-center justify-between">
            <h2 class="font-extrabold text-base text-slate-900">
              ${isOffer ? 'Solicitar Troca' : 'Oferecer Ajuda'}
            </h2>
            <button type="button" onclick="closeModal()" class="w-8 h-8 rounded-full bg-slate-100 text-slate-500 font-bold">✕</button>
          </div>

          <div class="bg-blue-50/80 border border-blue-100 rounded-2xl p-3.5">
            <p class="text-[11px] text-slate-500">${isOffer ? 'Você vai pedir ajuda para:' : 'Você vai ajudar:'}</p>
            <p class="font-bold text-sm text-slate-900 mt-0.5">${escapeHtml(partner.name)} • ${escapeHtml(item.title)}</p>
            <div class="mt-2 flex items-center gap-2">
              <span class="bg-emerald-100 text-emerald-800 text-xs font-bold px-2.5 py-0.5 rounded-lg">${item.hours}h</span>
              <span class="bg-sky-100 text-sky-800 text-xs font-semibold px-2.5 py-0.5 rounded-lg">${item.modality}</span>
            </div>
          </div>

          <div class="bg-emerald-50/80 border border-emerald-200 rounded-2xl p-3 space-y-1.5">
            <p class="text-xs font-extrabold text-emerald-950">Ciência Rápida das Regras</p>
            <ul class="text-[11px] text-slate-700 list-disc pl-4 space-y-1">
              <li>Troca voluntária entre membros, sem vínculo trabalhista.</li>
              <li>Alinhem previamente no chat o que será entregue dentro de ${item.hours}h.</li>
              <li>Respeito mútuo e proibição total de atividades ilícitas.</li>
            </ul>
            <label class="flex items-start gap-2 pt-1.5 cursor-pointer select-none">
              <input type="checkbox" id="quickRuleCheckbox" class="mt-0.5 w-4 h-4 rounded border-emerald-500 text-emerald-600 shrink-0" />
              <span class="text-[11px] font-bold text-slate-800">
                Estou ciente das regras e concordo em seguir o combinado.
              </span>
            </label>
          </div>

          <p class="text-xs text-slate-600">
            ${
              adminUnlimited
                ? 'Modo Admin Master: seus créditos são infinitos (∞).'
                : isOffer
                ? `Ao confirmar, <strong>${item.hours}h</strong> ficarão reservadas até a conclusão dupla.`
                : `Ao confirmar, você combinará pelo chat e ganhará <strong>+${item.hours}h</strong> ao concluir.`
            }
          </p>

          <div class="grid grid-cols-2 gap-2.5">
            <button type="button" onclick="closeModal()" class="py-2.5 rounded-xl border border-slate-200 text-xs font-bold text-slate-600">
              Cancelar
            </button>
            <button type="button" onclick="confirmCreateExchange('${item.id}')" class="py-2.5 rounded-xl bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold">
              Confirmar Troca
            </button>
          </div>
        </div>
      `);
    };

    window.confirmCreateExchange = function (listingId) {
      if (isBusy) return;
      isBusy = true;
      try {
        const check = document.getElementById('quickRuleCheckbox');
        if (!check || !check.checked) {
          showToast('Confirme as regras', 'Marque a caixa de ciência antes de continuar.', 'amber');
          return;
        }

        const item = state.listings.find((l) => l.id === listingId);
        if (!item) return;

        const me = getCurrentUser();
        const isOffer = item.type === 'oferta';
        const adminUnlimited = isMasterAdmin(me);

        if (isOffer && !adminUnlimited) {
          if (me.availableHours < item.hours) {
            closeModal();
            return;
          }
          me.availableHours -= item.hours;
          me.history.unshift({
            id: 'h-' + Date.now(),
            label: `Reserva para "${item.title}"`,
            delta: `-${item.hours}h`,
            date: formatNow()
          });
        }

        state.exchanges.unshift({
          id: 'ex-' + Date.now(),
          title: item.title,
          modality: item.modality,
          hours: item.hours,
          requesterId: isOffer ? me.id : item.authorId,
          providerId: isOffer ? item.authorId : me.id,
          status: 'aguardando_aceite',
          requesterConfirmed: false,
          providerConfirmed: false,
          requesterReviewed: false,
          providerReviewed: false,
          messages: [
            {
              id: 'm-' + Date.now(),
              senderId: me.id,
              text: `Olá! Acabei de solicitar a troca "${item.title}" (${item.hours}h). Podemos combinar por aqui?`,
              time: formatTime()
            }
          ]
        });

        saveState();
        closeModal();
        switchTab('trocas');
        showToast('Troca criada!', 'Acompanhe e combine os detalhes na aba Trocas.', 'emerald');
      } finally {
        isBusy = false;
      }
    };

    // =========================================================================
    // 3. ABA FÓRUM DA COMUNIDADE
    // =========================================================================
    function renderForum(container) {
      const iAmAdmin = isMasterAdmin(getCurrentUser());

      container.innerHTML = `
        <div class="space-y-4">
          <div class="bg-gradient-to-r from-blue-600 to-indigo-600 rounded-3xl p-4 text-white flex items-center justify-between gap-3 shadow-2xs">
            <div>
              <h2 class="font-extrabold text-base">Fórum da Comunidade</h2>
              <p class="text-[11px] text-blue-100 mt-0.5">Tire dúvidas, peça recomendações e discuta regras.</p>
            </div>
            <button type="button" onclick="openNewPostModal()" class="bg-emerald-500 hover:bg-emerald-400 text-white font-extrabold text-xs px-3.5 py-2.5 rounded-2xl shrink-0 transition active:scale-95">
              + Novo Tópico
            </button>
          </div>

          <div class="space-y-3">
            ${
              state.forumPosts.length === 0
                ? `<div class="bg-white rounded-3xl p-7 text-center border border-slate-200 space-y-2">
                    ${getMascotEmptyStateHtml()}
                    <p class="text-sm font-extrabold text-slate-800">Nenhuma discussão ainda</p>
                    <p class="text-xs text-slate-500">Crie o primeiro tópico para conversar com a comunidade!</p>
                   </div>`
                : state.forumPosts
                    .map((post) => {
                      const author = getUser(post.authorId);
                      const liked = (post.likes || []).includes(state.currentUserId);
                      const comments = post.comments || [];

                      return `
                        <article class="bg-white rounded-2xl p-4 border border-slate-200/90 shadow-2xs space-y-2.5">
                          <div class="flex items-center justify-between gap-2">
                            <button type="button" onclick="openPublicProfile('${author.id}')" class="flex items-center gap-2 text-left group">
                              <div class="w-8 h-8 rounded-full ${author.avatarColor} text-[11px] font-extrabold flex items-center justify-center">
                                ${getInitials(author.name)}
                              </div>
                              <div>
                                <p class="text-xs font-bold text-slate-800 group-hover:text-blue-600 group-hover:underline">${escapeHtml(author.name)}</p>
                                <p class="text-[10px] text-slate-400">${escapeHtml(post.createdAt)}</p>
                              </div>
                            </button>
                            <div class="flex items-center gap-1.5">
                              <span class="bg-blue-50 text-blue-700 text-[10px] font-bold px-2.5 py-1 rounded-full">${escapeHtml(post.tag)}</span>
                              ${
                                iAmAdmin || post.authorId === state.currentUserId
                                  ? `<button type="button" onclick="deleteForumPost('${post.id}')" class="text-[11px] font-bold text-rose-500 px-1.5">✕</button>`
                                  : ''
                              }
                            </div>
                          </div>

                          <div>
                            <h3 class="font-extrabold text-sm text-slate-900">${escapeHtml(post.title)}</h3>
                            <p class="text-xs text-slate-600 mt-1 leading-relaxed">${escapeHtml(post.body)}</p>
                          </div>

                          <div class="pt-2.5 border-t border-slate-100 flex items-center justify-between">
                            <div class="flex items-center gap-2">
                              <button type="button" onclick="togglePostLike('${post.id}')" class="flex items-center gap-1 text-xs font-bold px-2.5 py-1 rounded-xl ${
                                liked ? 'bg-rose-50 text-rose-600' : 'bg-slate-50 text-slate-600 hover:bg-slate-100'
                              }">
                                <span>${liked ? '❤️' : '🤍'}</span>
                                <span>${(post.likes || []).length}</span>
                              </button>
                              <button type="button" onclick="openPostCommentsModal('${post.id}')" class="flex items-center gap-1 text-xs font-bold bg-slate-50 hover:bg-blue-50 text-slate-600 hover:text-blue-700 px-2.5 py-1 rounded-xl">
                                <span>💬</span>
                                <span>${comments.length} ${comments.length === 1 ? 'comentário' : 'comentários'}</span>
                              </button>
                            </div>
                            <button type="button" onclick="openPostCommentsModal('${post.id}')" class="text-xs font-bold text-blue-600 hover:underline">
                              Comentar →
                            </button>
                          </div>
                        </article>
                      `;
                    })
                    .join('')
            }
          </div>
        </div>
      `;
    }

    window.deleteForumPost = function (postId) {
      state.forumPosts = state.forumPosts.filter((p) => p.id !== postId);
      saveState();
      renderApp();
      showToast('Tópico excluído', 'A discussão foi removida do fórum.', 'blue');
    };

    window.togglePostLike = function (postId) {
      const post = state.forumPosts.find((p) => p.id === postId);
      if (!post) return;
      if (!post.likes) post.likes = [];
      const idx = post.likes.indexOf(state.currentUserId);
      if (idx >= 0) post.likes.splice(idx, 1);
      else post.likes.push(state.currentUserId);
      saveState();
      renderForum(document.getElementById('appMain'));
    };

    window.openNewPostModal = function () {
      openModal(`
        <div class="p-5 space-y-4">
          <div class="flex items-center justify-between">
            <h2 class="font-extrabold text-base text-slate-900">Novo Tópico no Fórum</h2>
            <button type="button" onclick="closeModal()" class="w-8 h-8 rounded-full bg-slate-100 text-slate-500 font-bold">✕</button>
          </div>
          <form onsubmit="createForumPost(event)" class="space-y-3">
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Assunto</label>
              <select id="newPostTag" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2.5 text-xs font-semibold">
                <option value="Dúvidas">Dúvidas</option>
                <option value="Recomendações">Recomendações</option>
                <option value="Regras e Dicas">Regras e Dicas</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Título</label>
              <input type="text" id="newPostTitle" required placeholder="Ex: Dicas para primeira troca online" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Mensagem</label>
              <textarea id="newPostBody" rows="4" required placeholder="Escreva sua pergunta ou ideia..." class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"></textarea>
            </div>
            <button type="submit" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-extrabold text-sm py-3 rounded-2xl">
              Publicar Tópico
            </button>
          </form>
        </div>
      `);
    };

    window.createForumPost = function (event) {
      event.preventDefault();
      const tag = document.getElementById('newPostTag').value;
      const title = document.getElementById('newPostTitle').value.trim();
      const body = document.getElementById('newPostBody').value.trim();
      if (!title || !body) return;

      state.forumPosts.unshift({
        id: 'fp-' + Date.now(),
        authorId: state.currentUserId,
        tag,
        title,
        body,
        likes: [],
        createdAt: formatNow(),
        comments: []
      });

      saveState();
      closeModal();
      renderForum(document.getElementById('appMain'));
      showToast('Tópico criado!', 'Sua discussão já está visível no fórum.', 'emerald');
    };

    window.openPostCommentsModal = function (postId) {
      const post = state.forumPosts.find((p) => p.id === postId);
      if (!post) return;
      const author = getUser(post.authorId);
      const comments = post.comments || [];

      openModal(`
        <div class="flex flex-col max-h-[82dvh]">
          <div class="p-4 border-b border-slate-100 flex items-center justify-between shrink-0">
            <span class="bg-blue-50 text-blue-700 text-[11px] font-bold px-2.5 py-1 rounded-full">${escapeHtml(post.tag)}</span>
            <button type="button" onclick="closeModal()" class="w-8 h-8 rounded-full bg-slate-100 text-slate-600 font-bold">✕</button>
          </div>
          <div class="p-4 overflow-y-auto app-scroll space-y-4 flex-1">
            <div>
              <p class="text-[11px] font-bold text-blue-700">${escapeHtml(author.name)} • ${escapeHtml(post.createdAt)}</p>
              <h3 class="font-extrabold text-base text-slate-900 mt-0.5">${escapeHtml(post.title)}</h3>
              <p class="text-xs text-slate-700 mt-1.5 leading-relaxed">${escapeHtml(post.body)}</p>
            </div>
            <div class="border-t border-slate-100 pt-3 space-y-2.5">
              <p class="text-xs font-extrabold text-slate-700">Comentários (${comments.length})</p>
              ${
                comments.length === 0
                  ? `<p class="text-xs text-slate-400 italic">Nenhum comentário ainda. Participe abaixo!</p>`
                  : comments
                      .map((c) => {
                        const cUser = getUser(c.authorId);
                        return `
                          <div class="bg-slate-50 rounded-2xl p-3 border border-slate-100">
                            <div class="flex items-center justify-between mb-1">
                              <span class="text-xs font-bold text-slate-800">${escapeHtml(cUser.name)}</span>
                              <span class="text-[10px] text-slate-400">${escapeHtml(c.createdAt)}</span>
                            </div>
                            <p class="text-xs text-slate-700">${escapeHtml(c.text)}</p>
                          </div>
                        `;
                      })
                      .join('')
              }
            </div>
          </div>
          <form onsubmit="addForumComment(event, '${post.id}')" class="p-3 border-t border-slate-200 bg-white flex gap-2 shrink-0">
            <input type="text" id="forumCommentInput" required placeholder="Escreva um comentário..." class="flex-1 bg-slate-100 rounded-xl px-3 py-2 text-xs focus:outline-none focus:ring-2 focus:ring-blue-500" />
            <button type="submit" class="bg-blue-600 hover:bg-blue-700 text-white font-bold text-xs px-4 py-2 rounded-xl">
              Enviar
            </button>
          </form>
        </div>
      `);
    };

    window.addForumComment = function (event, postId) {
      event.preventDefault();
      const input = document.getElementById('forumCommentInput');
      const text = input.value.trim();
      if (!text) return;
      const post = state.forumPosts.find((p) => p.id === postId);
      if (!post) return;
      if (!post.comments) post.comments = [];
      post.comments.push({
        id: 'fc-' + Date.now(),
        authorId: state.currentUserId,
        text,
        createdAt: formatNow()
      });
      saveState();
      renderForum(document.getElementById('appMain'));
      openPostCommentsModal(postId);
    };

    // =========================================================================
    // 4. ABA CRIAR (COM LIMITE GRATUITO / PRO / ADMIN E OPÇÃO DE DESTAQUE 24h)
    // =========================================================================
    function renderCriar(container) {
      const me = getCurrentUser();
      const myOffersCount = state.listings.filter((l) => l.authorId === me.id).length;
      const unlimited = isMasterAdmin(me) || me.isPro;
      const limit = Number(state.config.freeOfferLimit || 2);
      const blockedByLimit = !unlimited && myOffersCount >= limit;

      container.innerHTML = `
        <div class="bg-white rounded-3xl p-5 border border-slate-200/90 shadow-2xs space-y-4">
          <div class="flex items-start justify-between gap-2">
            <div>
              <h2 class="font-extrabold text-base text-slate-900">Publicar na Vitrine</h2>
              <p class="text-xs text-slate-500 mt-0.5">Ofereça o que você sabe ou peça ajuda para a comunidade.</p>
            </div>
            <span class="text-[10px] font-extrabold px-2.5 py-1 rounded-full ${
              unlimited ? 'bg-emerald-50 text-emerald-700' : 'bg-blue-50 text-blue-700'
            }">
              ${unlimited ? 'Publicações ilimitadas' : `${myOffersCount}/${limit} ativas`}
            </span>
          </div>

          ${
            blockedByLimit
              ? `<div class="bg-amber-50 border border-amber-200 rounded-2xl p-4 space-y-2">
                  <p class="text-xs font-extrabold text-amber-900">Limite do plano gratuito atingido (${limit} ativas)</p>
                  <p class="text-[11px] text-amber-800 leading-relaxed">
                    Remova uma publicação antiga na Vitrine ou ative o <strong>TrocaHora Pro</strong> na aba Plus para publicar sem limites!
                  </p>
                  <button type="button" onclick="switchTab('loja')" class="bg-blue-600 text-white text-xs font-extrabold px-3.5 py-2 rounded-xl">
                    Conhecer TrocaHora Pro
                  </button>
                 </div>`
              : `<form onsubmit="submitNewListing(event)" class="space-y-4">
                  <div class="grid grid-cols-2 gap-2">
                    <label class="cursor-pointer">
                      <input type="radio" name="lType" value="oferta" checked class="peer sr-only" />
                      <div class="text-center py-2.5 px-2 rounded-2xl border-2 border-slate-200 text-xs font-bold text-slate-600 peer-checked:border-blue-600 peer-checked:bg-blue-50 peer-checked:text-blue-700 transition">
                        🎁 Eu ensino / faço
                      </div>
                    </label>
                    <label class="cursor-pointer">
                      <input type="radio" name="lType" value="pedido" class="peer sr-only" />
                      <div class="text-center py-2.5 px-2 rounded-2xl border-2 border-slate-200 text-xs font-bold text-slate-600 peer-checked:border-emerald-600 peer-checked:bg-emerald-50 peer-checked:text-emerald-700 transition">
                        🙋 Eu preciso de ajuda
                      </div>
                    </label>
                  </div>

                  <div>
                    <label for="lTitle" class="block text-xs font-bold text-slate-700 mb-1">Título</label>
                    <input type="text" id="lTitle" required placeholder="Ex: Aula básica de Excel ou revisão de currículo" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:bg-white" />
                  </div>

                  <div>
                    <label for="lDesc" class="block text-xs font-bold text-slate-700 mb-1">Descrição do combinado</label>
                    <textarea id="lDesc" rows="3" required placeholder="Explique o que será feito ou aprendido dentro desse tempo..." class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:bg-white"></textarea>
                  </div>

                  <div class="grid grid-cols-2 gap-2.5">
                    <div>
                      <label for="lHours" class="block text-xs font-bold text-slate-700 mb-1">Duração</label>
                      <select id="lHours" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2.5 text-xs font-bold">
                        <option value="1">1 hora (1h)</option>
                        <option value="2">2 horas (2h)</option>
                        <option value="3">3 horas (3h)</option>
                      </select>
                    </div>
                    <div>
                      <label for="lModality" class="block text-xs font-bold text-slate-700 mb-1">Modalidade</label>
                      <select id="lModality" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2.5 text-xs font-bold">
                        <option value="Online">🌐 Online</option>
                        <option value="Presencial">📍 Presencial</option>
                      </select>
                    </div>
                  </div>

                  <label class="flex items-center justify-between gap-2 bg-amber-50/80 border border-amber-200 rounded-2xl p-3 cursor-pointer">
                    <div>
                      <p class="text-xs font-extrabold text-amber-950">⚡ Impulsionar no topo da Vitrine (24h)</p>
                      <p class="text-[10px] text-amber-800">${isMasterAdmin(me) ? 'Grátis no modo Admin Master' : escapeHtml(state.config.boost24hPriceLabel)}</p>
                    </div>
                    <input type="checkbox" id="lBoostCheck" class="w-4 h-4 rounded border-amber-500 text-amber-600" />
                  </label>

                  <button type="submit" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-extrabold text-sm py-3 rounded-2xl shadow-md transition active:scale-[0.99]">
                    Publicar Agora
                  </button>
                </form>`
          }
        </div>
      `;
    }

    window.submitNewListing = function (event) {
      event.preventDefault();
      if (isBusy) return;
      isBusy = true;
      try {
        const type = document.querySelector('input[name="lType"]:checked').value;
        const title = document.getElementById('lTitle').value.trim();
        const description = document.getElementById('lDesc').value.trim();
        const hours = parseInt(document.getElementById('lHours').value, 10) || 1;
        const modality = document.getElementById('lModality').value;
        const boosted = Boolean(document.getElementById('lBoostCheck') && document.getElementById('lBoostCheck').checked);

        if (!title || !description) return;

        state.listings.unshift({
          id: 'lst-' + Date.now(),
          authorId: state.currentUserId,
          type,
          modality,
          boosted,
          boostDuration: boosted ? '24h' : '',
          title,
          description,
          hours
        });

        saveState();
        switchTab('vitrine');
        showToast(
          boosted ? 'Publicado em Destaque (24h)! ⚡' : 'Publicado na Vitrine!',
          'Seu cartão já está disponível para troca.',
          'emerald'
        );
      } finally {
        isBusy = false;
      }
    };

    // =========================================================================
    // 5. ABA TROCAS (CHAT, ACEITE COM CIÊNCIA, CONFIRMAÇÃO DUPLA E AVALIAÇÃO)
    // =========================================================================
    function renderTrocas(container) {
      const myExchanges = state.exchanges.filter(
        (ex) => ex.requesterId === state.currentUserId || ex.providerId === state.currentUserId
      );

      container.innerHTML = `
        <div class="space-y-4">
          <div class="bg-blue-50 border border-blue-100 rounded-2xl p-3.5 flex items-start gap-2.5">
            <span class="text-base">🤝</span>
            <p class="text-xs text-blue-950 leading-relaxed">
              <strong>Confirmação Dupla:</strong> combine pelo chat e confirme quando terminarem. Assim que ambos confirmam, as horas são transferidas e a avaliação é liberada.
            </p>
          </div>

          <div class="space-y-3">
            ${
              myExchanges.length === 0
                ? `<div class="bg-white rounded-3xl p-7 text-center border border-slate-200 space-y-2">
                    ${getMascotEmptyStateHtml()}
                    <p class="text-sm font-extrabold text-slate-800">Nenhuma troca ainda</p>
                    <p class="text-xs text-slate-500">Vá até a Vitrine e clique em "Solicitar Troca" ou "Oferecer Ajuda".</p>
                   </div>`
                : myExchanges
                    .map((ex) => {
                      const isProvider = ex.providerId === state.currentUserId;
                      const partner = getUser(isProvider ? ex.requesterId : ex.providerId);
                      const myConfirmed = isProvider ? ex.providerConfirmed : ex.requesterConfirmed;
                      const partnerConfirmed = isProvider ? ex.requesterConfirmed : ex.providerConfirmed;
                      const alreadyReviewed = isProvider ? ex.providerReviewed : ex.requesterReviewed;
                      const msgs = ex.messages || [];

                      let badge = '';
                      if (ex.status === 'aguardando_aceite') {
                        badge = `<span class="bg-amber-100 text-amber-800 text-[10px] font-bold px-2.5 py-1 rounded-full">Aguardando aceite</span>`;
                      } else if (ex.status === 'em_andamento') {
                        badge = `<span class="bg-blue-100 text-blue-800 text-[10px] font-bold px-2.5 py-1 rounded-full">Em andamento</span>`;
                      } else if (ex.status === 'concluida') {
                        badge = `<span class="bg-emerald-100 text-emerald-800 text-[10px] font-bold px-2.5 py-1 rounded-full">Concluída ✓</span>`;
                      } else {
                        badge = `<span class="bg-slate-200 text-slate-600 text-[10px] font-bold px-2.5 py-1 rounded-full">Cancelada</span>`;
                      }

                      let bottomBlock = '';
                      if (ex.status === 'aguardando_aceite') {
                        if (isProvider) {
                          bottomBlock = `
                            <div class="grid grid-cols-2 gap-2 pt-1">
                              <button type="button" onclick="cancelExchange('${ex.id}')" class="py-2 rounded-xl border border-slate-200 text-xs font-bold text-slate-600 hover:bg-slate-50">
                                Recusar
                              </button>
                              <button type="button" onclick="openAcceptRuleModal('${ex.id}')" class="py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold">
                                Aceitar Troca
                              </button>
                            </div>
                          `;
                        } else {
                          bottomBlock = `
                            <div class="flex items-center justify-between pt-1">
                              <span class="text-[11px] font-semibold text-amber-700">⏳ ${ex.hours}h reservadas</span>
                              <button type="button" onclick="cancelExchange('${ex.id}')" class="text-xs font-bold text-rose-600 hover:underline">
                                Cancelar
                              </button>
                            </div>
                          `;
                        }
                      } else if (ex.status === 'em_andamento') {
                        bottomBlock = `
                          <div class="bg-slate-50 rounded-xl p-3 border border-slate-200/80 space-y-2">
                            <div class="flex items-center justify-between text-[11px]">
                              <span class="text-slate-600">Você confirmou:</span>
                              <span class="font-bold ${myConfirmed ? 'text-emerald-600' : 'text-slate-400'}">
                                ${myConfirmed ? 'Sim ✓' : 'Pendente'}
                              </span>
                            </div>
                            <div class="flex items-center justify-between text-[11px]">
                              <span class="text-slate-600">${escapeHtml(partner.name)} confirmou:</span>
                              <span class="font-bold ${partnerConfirmed ? 'text-emerald-600' : 'text-slate-400'}">
                                ${partnerConfirmed ? 'Sim ✓' : 'Pendente'}
                              </span>
                            </div>

                            ${
                              !myConfirmed
                                ? `<button type="button" onclick="confirmMyCompletion('${ex.id}')" class="w-full py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold">
                                    Confirmar Conclusão
                                   </button>`
                                : `<p class="text-[11px] text-center font-semibold text-blue-700">Você já confirmou! Falta a outra pessoa.</p>`
                            }

                            ${
                              !partnerConfirmed
                                ? `<button type="button" onclick="simulatePartnerCompletion('${ex.id}')" class="w-full py-1.5 rounded-xl bg-white border border-slate-200 hover:bg-slate-100 text-slate-600 text-[11px] font-semibold">
                                    Simular confirmação da outra pessoa
                                   </button>`
                                : ''
                            }
                          </div>
                        `;
                      } else if (ex.status === 'concluida') {
                        bottomBlock = `
                          <div class="flex items-center justify-between pt-1">
                            <span class="text-xs font-bold ${isProvider ? 'text-emerald-700' : 'text-blue-700'}">
                              ${isProvider ? `Você ganhou +${ex.hours}h` : `Você usou -${ex.hours}h`}
                            </span>
                            ${
                              alreadyReviewed
                                ? `<span class="text-[11px] font-bold text-amber-700 bg-amber-50 px-2.5 py-1 rounded-xl">★ Avaliado</span>`
                                : `<button type="button" onclick="openReviewModal('${ex.id}')" class="bg-amber-500 hover:bg-amber-600 text-white text-xs font-extrabold px-3.5 py-1.5 rounded-xl">
                                    ★ Avaliar
                                   </button>`
                            }
                          </div>
                        `;
                      }

                      return `
                        <article class="bg-white rounded-2xl p-4 border border-slate-200/90 shadow-2xs space-y-2.5">
                          <div class="flex items-center justify-between">
                            ${badge}
                            <span class="text-xs font-extrabold ${isProvider ? 'text-emerald-600' : 'text-blue-600'}">
                              ${isProvider ? `+${ex.hours}h (Você ajuda)` : `-${ex.hours}h (Você recebe)`}
                            </span>
                          </div>

                          <div>
                            <h3 class="font-bold text-sm text-slate-900">${escapeHtml(ex.title)}</h3>
                            <button type="button" onclick="openPublicProfile('${partner.id}')" class="text-xs text-slate-600 hover:text-blue-600 mt-0.5">
                              Com: <strong class="hover:underline">${escapeHtml(partner.name)}</strong> • ${escapeHtml(ex.modality)}
                            </button>
                          </div>

                          <button type="button" onclick="openChatModal('${ex.id}')" class="w-full bg-blue-50 hover:bg-blue-100 text-blue-700 border border-blue-200/80 font-bold text-xs py-2 px-3 rounded-xl flex items-center justify-between transition">
                            <span>💬 Abrir Chat / Combinado</span>
                            <span class="bg-blue-600 text-white text-[10px] font-extrabold px-2 py-0.5 rounded-full">${msgs.length}</span>
                          </button>

                          ${bottomBlock}
                        </article>
                      `;
                    })
                    .join('')
            }
          </div>
        </div>
      `;
    }

    window.openAcceptRuleModal = function (exId) {
      const ex = state.exchanges.find((e) => e.id === exId);
      if (!ex) return;
      const partner = getUser(ex.requesterId);

      openModal(`
        <div class="p-5 space-y-4">
          <div class="flex items-center justify-between">
            <h2 class="font-extrabold text-base text-slate-900">Aceitar Troca</h2>
            <button type="button" onclick="closeModal()" class="w-8 h-8 rounded-full bg-slate-100 text-slate-500 font-bold">✕</button>
          </div>
          <div class="bg-emerald-50/80 border border-emerald-200 rounded-2xl p-3.5 space-y-2">
            <p class="text-xs font-extrabold text-emerald-950">Ciência das Regras do Combinado</p>
            <p class="text-[11px] text-slate-700 leading-relaxed">
              Você está aceitando ajudar <strong>${escapeHtml(partner.name)}</strong> em <strong>"${escapeHtml(ex.title)}"</strong> (${ex.hours}h). Confirme que está ciente:
            </p>
            <ul class="text-[11px] text-slate-700 list-disc pl-4 space-y-1">
              <li>Atividade voluntária sem vínculo empregatício.</li>
              <li>Respeito mútuo, escopo combinado no chat e proibição de atos ilícitos.</li>
            </ul>
            <label class="flex items-start gap-2 pt-1 cursor-pointer select-none">
              <input type="checkbox" id="acceptAckCheck" class="mt-0.5 w-4 h-4 rounded border-emerald-500 text-emerald-600 shrink-0" />
              <span class="text-[11px] font-bold text-slate-800">Estou ciente e aceito realizar esta troca.</span>
            </label>
          </div>
          <div class="grid grid-cols-2 gap-2.5">
            <button type="button" onclick="closeModal()" class="py-2.5 rounded-xl border border-slate-200 text-xs font-bold text-slate-600">Voltar</button>
            <button type="button" onclick="confirmAcceptExchange('${ex.id}')" class="py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold">Confirmar Aceite</button>
          </div>
        </div>
      `);
    };

    window.confirmAcceptExchange = function (exId) {
      if (isBusy) return;
      isBusy = true;
      try {
        const check = document.getElementById('acceptAckCheck');
        if (!check || !check.checked) {
          showToast('Confirme a ciência', 'Marque a caixa antes de aceitar a troca.', 'amber');
          return;
        }
        const ex = state.exchanges.find((e) => e.id === exId);
        if (!ex) return;
        ex.status = 'em_andamento';
        saveState();
        closeModal();
        renderApp();
        showToast('Troca aceita!', 'Combine o horário pelo chat e conclua quando terminarem.', 'blue');
      } finally {
        isBusy = false;
      }
    };

    window.cancelExchange = function (exId) {
      const ex = state.exchanges.find((e) => e.id === exId);
      if (!ex) return;
      if (ex.status === 'aguardando_aceite' || ex.status === 'em_andamento') {
        const requester = getUser(ex.requesterId);
        if (!isMasterAdmin(requester)) {
          requester.availableHours += ex.hours;
          requester.history.unshift({
            id: 'h-' + Date.now(),
            label: `Estorno por cancelamento: "${ex.title}"`,
            delta: `+${ex.hours}h`,
            date: formatNow()
          });
        }
      }
      ex.status = 'cancelada';
      saveState();
      renderApp();
      showToast('Troca cancelada', 'As horas reservadas foram devolvidas.', 'blue');
    };

    function finalizeExchangeIfBothConfirmed(ex) {
      if (ex.providerConfirmed && ex.requesterConfirmed && ex.status === 'em_andamento') {
        ex.status = 'concluida';
        const provider = getUser(ex.providerId);
        const requester = getUser(ex.requesterId);

        if (!isMasterAdmin(provider)) {
          provider.availableHours += ex.hours;
        }
        provider.history.unshift({
          id: 'h-' + Date.now() + 'p',
          label: `Concluiu ajuda: "${ex.title}"`,
          delta: isMasterAdmin(provider) ? '∞h' : `+${ex.hours}h`,
          date: formatNow()
        });
        requester.history.unshift({
          id: 'h-' + Date.now() + 'r',
          label: `Troca concluída: "${ex.title}"`,
          delta: isMasterAdmin(requester) ? '∞h' : `-${ex.hours}h (efetivada)`,
          date: formatNow()
        });

        showToast('Troca concluída! 🎉', `As ${ex.hours}h foram transferidas. Avaliação liberada!`, 'emerald');
      }
    }

    window.confirmMyCompletion = function (exId) {
      if (isBusy) return;
      isBusy = true;
      try {
        const ex = state.exchanges.find((e) => e.id === exId);
        if (!ex || ex.status !== 'em_andamento') return;
        if (ex.providerId === state.currentUserId) ex.providerConfirmed = true;
        if (ex.requesterId === state.currentUserId) ex.requesterConfirmed = true;
        finalizeExchangeIfBothConfirmed(ex);
        saveState();
        renderApp();
      } finally {
        isBusy = false;
      }
    };

    window.simulatePartnerCompletion = function (exId) {
      if (isBusy) return;
      isBusy = true;
      try {
        const ex = state.exchanges.find((e) => e.id === exId);
        if (!ex || ex.status !== 'em_andamento') return;
        if (ex.providerId === state.currentUserId) ex.requesterConfirmed = true;
        else ex.providerConfirmed = true;
        finalizeExchangeIfBothConfirmed(ex);
        saveState();
        renderApp();
        if (ex.status !== 'concluida') {
          showToast('A outra pessoa confirmou!', 'Agora clique em "Confirmar Conclusão" para finalizar.', 'blue');
        }
      } finally {
        isBusy = false;
      }
    };

    window.openChatModal = function (exId) {
      const ex = state.exchanges.find((e) => e.id === exId);
      if (!ex) return;
      const isProvider = ex.providerId === state.currentUserId;
      const partner = getUser(isProvider ? ex.requesterId : ex.providerId);
      const messages = ex.messages || [];

      openModal(`
        <div class="flex flex-col h-[76dvh] sm:h-[580px]">
          <div class="p-4 bg-gradient-to-r from-blue-700 to-blue-600 text-white flex items-center justify-between shrink-0">
            <div class="flex items-center gap-2.5">
              <div class="w-9 h-9 rounded-full bg-white/20 font-bold text-xs flex items-center justify-center">
                ${getInitials(partner.name)}
              </div>
              <div>
                <p class="text-xs font-extrabold">${escapeHtml(partner.name)}</p>
                <p class="text-[10px] text-blue-100 truncate max-w-[210px]">${escapeHtml(ex.title)} (${ex.hours}h)</p>
              </div>
            </div>
            <button type="button" onclick="closeModal()" class="w-8 h-8 rounded-full bg-white/15 text-white font-bold">✕</button>
          </div>
          <div id="chatScrollArea" class="flex-1 overflow-y-auto app-scroll p-4 space-y-2.5 bg-slate-50">
            ${messages
              .map((m) => {
                const isMe = m.senderId === state.currentUserId;
                return `
                  <div class="flex flex-col ${isMe ? 'items-end' : 'items-start'}">
                    <div class="max-w-[82%] px-3.5 py-2 rounded-2xl text-xs leading-relaxed ${
                      isMe ? 'bg-blue-600 text-white rounded-br-sm' : 'bg-white text-slate-800 border border-slate-200 rounded-bl-sm'
                    }">
                      ${escapeHtml(m.text)}
                    </div>
                    <span class="text-[9px] text-slate-400 mt-0.5 px-1">${escapeHtml(m.time)}</span>
                  </div>
                `;
              })
              .join('')}
          </div>
          <div class="px-3 py-1.5 bg-white border-t border-slate-100 flex gap-1.5 overflow-x-auto no-scrollbar shrink-0">
            <button type="button" onclick="insertQuickChat('Podemos combinar hoje às 19h?')" class="text-[10px] font-semibold bg-slate-100 hover:bg-blue-50 text-slate-700 px-2.5 py-1 rounded-full whitespace-nowrap">📅 Hoje às 19h?</button>
            <button type="button" onclick="insertQuickChat('Link da chamada: meet.google.com/trocahora-sala')" class="text-[10px] font-semibold bg-slate-100 hover:bg-blue-50 text-slate-700 px-2.5 py-1 rounded-full whitespace-nowrap">🔗 Enviar link online</button>
            <button type="button" onclick="insertQuickChat('Tudo certo por aqui, vou confirmar a conclusão!')" class="text-[10px] font-semibold bg-slate-100 hover:bg-emerald-50 text-slate-700 px-2.5 py-1 rounded-full whitespace-nowrap">✅ Tudo concluído!</button>
          </div>
          <form onsubmit="sendChatMessage(event, '${ex.id}')" class="p-3 bg-white border-t border-slate-200 flex gap-2 shrink-0">
            <input type="text" id="chatTextInput" required placeholder="Escreva para combinar..." class="flex-1 bg-slate-100 rounded-xl px-3.5 py-2 text-xs focus:outline-none focus:ring-2 focus:ring-blue-500" />
            <button type="submit" class="bg-blue-600 hover:bg-blue-700 text-white font-bold text-xs px-4 py-2 rounded-xl">Enviar</button>
          </form>
        </div>
      `);

      const area = document.getElementById('chatScrollArea');
      if (area) area.scrollTop = area.scrollHeight;
    };

    window.insertQuickChat = function (txt) {
      const input = document.getElementById('chatTextInput');
      if (input) {
        input.value = txt;
        input.focus();
      }
    };

    window.sendChatMessage = function (event, exId) {
      event.preventDefault();
      const input = document.getElementById('chatTextInput');
      const text = input.value.trim();
      if (!text) return;
      const ex = state.exchanges.find((e) => e.id === exId);
      if (!ex) return;
      if (!ex.messages) ex.messages = [];
      ex.messages.push({ id: 'm-' + Date.now(), senderId: state.currentUserId, text, time: formatTime() });
      saveState();
      renderApp();
      openChatModal(exId);
    };

    window.openReviewModal = function (exId) {
      const ex = state.exchanges.find((e) => e.id === exId);
      if (!ex) return;
      const isProvider = ex.providerId === state.currentUserId;
      const partner = getUser(isProvider ? ex.requesterId : ex.providerId);
      selectedStars = 5;

      openModal(`
        <div class="p-5 space-y-4">
          <div class="flex items-center justify-between">
            <h2 class="font-extrabold text-base text-slate-900">Avaliar Troca</h2>
            <button type="button" onclick="closeModal()" class="w-8 h-8 rounded-full bg-slate-100 text-slate-500 font-bold">✕</button>
          </div>
          <div class="bg-slate-50 rounded-2xl p-4 text-center border border-slate-100">
            <div class="w-12 h-12 mx-auto rounded-full ${partner.avatarColor} font-extrabold text-sm flex items-center justify-center mb-2">
              ${getInitials(partner.name)}
            </div>
            <p class="font-extrabold text-sm text-slate-900">${escapeHtml(partner.name)}</p>
            <p class="text-[11px] text-blue-600 font-semibold">${escapeHtml(ex.title)}</p>
            <div id="starsBox" class="flex items-center justify-center gap-2 mt-3">
              ${[1, 2, 3, 4, 5]
                .map((n) => `<button type="button" onclick="chooseStars(${n})" class="star-item text-2xl text-amber-400">★</button>`)
                .join('')}
            </div>
          </div>
          <form onsubmit="submitReviewForm(event, '${ex.id}')" class="space-y-3">
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Comentário para o perfil</label>
              <textarea id="reviewText" rows="3" required placeholder="Conte como foi a experiência..." class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2.5 text-xs focus:outline-none focus:ring-2 focus:ring-blue-500"></textarea>
            </div>
            <button type="submit" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-sm py-3 rounded-2xl">
              Salvar Avaliação
            </button>
          </form>
        </div>
      `);
    };

    window.chooseStars = function (count) {
      selectedStars = count;
      document.querySelectorAll('#starsBox .star-item').forEach((el, idx) => {
        el.classList.toggle('text-amber-400', idx < count);
        el.classList.toggle('text-slate-300', idx >= count);
      });
    };

    window.submitReviewForm = function (event, exId) {
      event.preventDefault();
      if (isBusy) return;
      isBusy = true;
      try {
        const ex = state.exchanges.find((e) => e.id === exId);
        if (!ex) return;
        const comment = document.getElementById('reviewText').value.trim();
        if (!comment) return;

        const isProvider = ex.providerId === state.currentUserId;
        const targetUser = getUser(isProvider ? ex.requesterId : ex.providerId);
        const me = getCurrentUser();

        if (!targetUser.reviews) targetUser.reviews = [];
        targetUser.reviews.unshift({
          id: 'r-' + Date.now(),
          fromName: me.name,
          rating: selectedStars,
          comment,
          title: ex.title,
          date: formatNow()
        });

        if (isProvider) ex.providerReviewed = true;
        else ex.requesterReviewed = true;

        saveState();
        closeModal();
        renderApp();
        showToast('Avaliação salva! ★', `Registrada no perfil de ${targetUser.name}.`, 'emerald');
      } finally {
        isBusy = false;
      }
    };

    // =========================================================================
    // 6. ABA PLUS / LOJA (MONETIZAÇÃO: PRO, DESTAQUE 24h/48h E HORAS EXTRAS)
    // =========================================================================
    function renderLoja(container) {
      const me = getCurrentUser();
      const cfg = state.config;
      const cap = Number(cfg.monthlyExtraCap || 4);
      const bought = Number(me.extraHoursBoughtThisMonth || 0);
      const pct = Math.min(100, Math.round((bought / cap) * 100));
      const myListings = state.listings.filter((l) => l.authorId === me.id);

      container.innerHTML = `
        <div class="space-y-4">
          <!-- 1. Plano TrocaHora Pro -->
          <div class="bg-gradient-to-br from-blue-700 via-indigo-700 to-blue-800 rounded-3xl p-5 text-white shadow-md space-y-3">
            <div class="flex items-center justify-between">
              <span class="bg-emerald-400 text-slate-950 text-[10px] font-black uppercase px-2.5 py-1 rounded-full">
                ${escapeHtml(cfg.appName)} Pro
              </span>
              <span class="text-sm font-extrabold text-emerald-300">${escapeHtml(cfg.proPriceLabel)}</span>
            </div>
            <div>
              <h2 class="text-base font-extrabold">Mais alcance e trocas ilimitadas</h2>
              <p class="text-xs text-blue-100 mt-1 leading-relaxed">
                Publique quantas ofertas quiser (sem limite de ${cfg.freeOfferLimit} ativas), receba o selo PRO no perfil e ganhe prioridade nas buscas.
              </p>
            </div>
            ${
              me.isPro || isMasterAdmin(me)
                ? `<div class="bg-white/15 border border-white/25 rounded-2xl px-3.5 py-2.5 text-xs font-extrabold text-emerald-200 flex items-center justify-between">
                    <span>✓ Plano Pro Ativo ${isMasterAdmin(me) ? '(Admin Master)' : ''}</span>
                    ${!isMasterAdmin(me) ? `<button type="button" onclick="toggleProPlan(false)" class="text-[11px] underline text-white/80">Cancelar</button>` : ''}
                   </div>`
                : `<button type="button" onclick="toggleProPlan(true)" class="w-full bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-extrabold text-xs py-3 rounded-2xl shadow-2xs transition">
                    Ativar ${escapeHtml(cfg.appName)} Pro
                   </button>`
            }
          </div>

          <!-- 2. Impulsionar Ofertas na Vitrine (24h / 48h) -->
          <div class="bg-white rounded-3xl p-4 border border-slate-200/90 shadow-2xs space-y-3">
            <div>
              <h3 class="font-extrabold text-sm text-slate-900">⚡ Destaque na Vitrine (24h ou 48h)</h3>
              <p class="text-[11px] text-slate-500">Coloque sua publicação no topo: <strong>${escapeHtml(cfg.boost24hPriceLabel)}</strong> ou <strong>${escapeHtml(cfg.boost48hPriceLabel)}</strong>.</p>
            </div>
            ${
              myListings.length === 0
                ? `<p class="text-xs text-slate-400 bg-slate-50 p-3 rounded-2xl">Crie uma oferta na aba Criar para poder impulsionar.</p>`
                : `<div class="space-y-2">
                    ${myListings
                      .map(
                        (l) => `
                        <div class="flex items-center justify-between gap-2 bg-slate-50 rounded-2xl p-3 border border-slate-100">
                          <div class="min-w-0">
                            <p class="text-xs font-bold text-slate-800 truncate">${escapeHtml(l.title)}</p>
                            <p class="text-[10px] text-slate-500">${l.hours}h • ${l.modality}</p>
                          </div>
                          ${
                            l.boosted
                              ? `<span class="text-[10px] font-extrabold bg-amber-100 text-amber-800 px-2.5 py-1 rounded-xl shrink-0">⚡ ${escapeHtml(l.boostDuration || '24h')}</span>`
                              : `<div class="flex items-center gap-1 shrink-0">
                                  <button type="button" onclick="boostListing('${l.id}', '24h')" class="bg-amber-500 hover:bg-amber-600 text-white text-[10px] font-extrabold px-2.5 py-1.5 rounded-xl">24h</button>
                                  <button type="button" onclick="boostListing('${l.id}', '48h')" class="bg-amber-600 hover:bg-amber-700 text-white text-[10px] font-extrabold px-2.5 py-1.5 rounded-xl">48h</button>
                                 </div>`
                          }
                        </div>
                      `
                      )
                      .join('')}
                   </div>`
            }
          </div>

          <!-- 3. Pacotes de Horas Extras com Teto Mensal -->
          <div class="bg-white rounded-3xl p-4 border border-slate-200/90 shadow-2xs space-y-3">
            <div>
              <h3 class="font-extrabold text-sm text-slate-900">⏱️ Pacote de Horas Extras</h3>
              <p class="text-[11px] text-slate-500 mt-0.5">
                Para emergências antes de conseguir ensinar. Limite de <strong>${cap}h/mês</strong> para manter o equilíbrio da comunidade.
              </p>
            </div>

            ${
              isMasterAdmin(me)
                ? `<div class="bg-indigo-50 border border-indigo-200 rounded-2xl p-3 text-xs font-bold text-indigo-900">
                    👑 Conta Admin Master: seus créditos já são infinitos (∞h).
                   </div>`
                : `<div class="bg-slate-50 rounded-2xl p-3 border border-slate-100 space-y-1.5">
                    <div class="flex justify-between text-[11px] font-bold">
                      <span class="text-slate-600">Uso do teto mensal:</span>
                      <span class="text-blue-700">${bought}h de ${cap}h utilizadas</span>
                    </div>
                    <div class="w-full h-2 bg-slate-200 rounded-full overflow-hidden">
                      <div class="h-full bg-blue-600 rounded-full" style="width: ${pct}%"></div>
                    </div>
                   </div>
                   <div class="grid grid-cols-2 gap-2.5">
                    <button type="button" onclick="buyExtraHours(1)" class="p-3 rounded-2xl border-2 border-emerald-200 bg-emerald-50/60 hover:bg-emerald-100/70 text-left transition">
                      <span class="text-sm font-black text-emerald-700">+1 hora</span>
                      <p class="text-[11px] font-bold text-slate-700 mt-0.5">${escapeHtml(cfg.extra1hPriceLabel)}</p>
                    </button>
                    <button type="button" onclick="buyExtraHours(2)" class="p-3 rounded-2xl border-2 border-blue-200 bg-blue-50/60 hover:bg-blue-100/70 text-left transition">
                      <span class="text-sm font-black text-blue-700">+2 horas</span>
                      <p class="text-[11px] font-bold text-slate-700 mt-0.5">${escapeHtml(cfg.extra2hPriceLabel)}</p>
                    </button>
                   </div>`
            }
          </div>
        </div>
      `;
    }

    window.toggleProPlan = function (active) {
      const me = getCurrentUser();
      me.isPro = active;
      saveState();
      renderApp();
      showToast(
        active ? `${state.config.appName} Pro ativado! 🌟` : 'Plano Pro cancelado',
        active ? 'Agora você tem selo PRO e publicações ilimitadas.' : 'Você voltou ao plano gratuito.',
        active ? 'emerald' : 'blue'
      );
    };

    window.buyExtraHours = function (qty) {
      const me = getCurrentUser();
      const cap = Number(state.config.monthlyExtraCap || 4);
      const bought = Number(me.extraHoursBoughtThisMonth || 0);
      if (bought + qty > cap) {
        showToast('Teto mensal atingido', `Você só pode adquirir até ${cap}h extras por mês (restam ${Math.max(0, cap - bought)}h).`, 'amber');
        return;
      }
      me.extraHoursBoughtThisMonth = bought + qty;
      me.availableHours += qty;
      me.history.unshift({
        id: 'h-' + Date.now(),
        label: `Pacote avulso adquirido (+${qty}h)`,
        delta: `+${qty}h`,
        date: formatNow()
      });
      saveState();
      renderApp();
      showToast(`+${qty}h adicionadas! ⏱️`, 'Créditos disponíveis imediatamente na carteira.', 'emerald');
    };

    // =========================================================================
    // PERFIL PÚBLICO E ABA PERFIL PESSOAL
    // =========================================================================
    window.openPublicProfile = function (userId) {
      const user = getUser(userId);
      const rating = getRatingSummary(userId);
      const doneCount = state.exchanges.filter(
        (ex) => ex.status === 'concluida' && (ex.requesterId === userId || ex.providerId === userId)
      ).length;
      const reviews = user.reviews || [];

      openModal(`
        <div class="flex flex-col max-h-[84dvh]">
          <div class="p-4 bg-gradient-to-r from-blue-700 to-indigo-600 text-white flex items-center justify-between shrink-0">
            <span class="text-xs font-extrabold uppercase tracking-wider text-blue-100">Perfil Público</span>
            <button type="button" onclick="closeModal()" class="w-8 h-8 rounded-full bg-white/15 text-white font-bold">✕</button>
          </div>
          <div class="p-5 overflow-y-auto app-scroll space-y-4">
            <div class="flex items-center gap-3.5">
              <div class="w-14 h-14 rounded-2xl ${user.avatarColor} font-extrabold text-lg flex items-center justify-center shrink-0">
                ${getInitials(user.name)}
              </div>
              <div>
                <h2 class="font-extrabold text-base text-slate-900">${escapeHtml(user.name)}</h2>
                <div class="flex items-center gap-1.5 mt-1 flex-wrap">
                  <span class="bg-amber-50 text-amber-700 border border-amber-200 text-xs font-extrabold px-2 py-0.5 rounded-lg">
                    ★ ${rating.label} (${rating.count})
                  </span>
                  <span class="bg-emerald-50 text-emerald-700 text-xs font-bold px-2 py-0.5 rounded-lg">
                    ${doneCount} ${doneCount === 1 ? 'troca' : 'trocas'}
                  </span>
                </div>
              </div>
            </div>
            <p class="text-xs text-slate-600 bg-slate-50 p-3 rounded-2xl border border-slate-100 leading-relaxed">${escapeHtml(user.bio)}</p>
            <div>
              <h3 class="text-xs font-extrabold text-slate-800 mb-2">Habilidades</h3>
              <div class="flex flex-wrap gap-1.5">
                ${(user.skills || []).map((s) => `<span class="bg-blue-50 text-blue-700 text-xs font-semibold px-3 py-1 rounded-full">${escapeHtml(s)}</span>`).join('')}
              </div>
            </div>
            <div class="border-t border-slate-100 pt-3">
              <h3 class="text-xs font-extrabold text-slate-800 mb-2">Avaliações recebidas (${reviews.length})</h3>
              <div class="space-y-2">
                ${
                  reviews.length === 0
                    ? `<p class="text-xs text-slate-400 italic text-center py-2">Ainda sem avaliações.</p>`
                    : reviews
                        .map(
                          (r) => `
                          <div class="bg-slate-50 rounded-2xl p-3 border border-slate-100 space-y-1">
                            <div class="flex items-center justify-between">
                              <span class="text-xs font-bold text-slate-800">${escapeHtml(r.fromName)}</span>
                              <span class="text-xs font-extrabold text-amber-500">${'★'.repeat(r.rating)}</span>
                            </div>
                            <p class="text-xs text-slate-600">"${escapeHtml(r.comment)}"</p>
                            <p class="text-[10px] text-slate-400">${escapeHtml(r.title)} • ${escapeHtml(r.date)}</p>
                          </div>
                        `
                        )
                        .join('')
                }
              </div>
            </div>
          </div>
        </div>
      `);
    };

    function renderPerfil(container) {
      const me = getCurrentUser();
      const reserved = getReservedHours(me.id);
      const rating = getRatingSummary(me.id);
      const consentDate = me.legalConsent && me.legalConsent.acceptedAt ? me.legalConsent.acceptedAt : 'Data registrada';

      container.innerHTML = `
        <div class="space-y-4">
          <div class="bg-white rounded-3xl p-5 border border-slate-200/90 shadow-2xs space-y-4">
            <div class="flex items-center gap-3.5">
              <div class="w-14 h-14 rounded-2xl ${me.avatarColor} font-extrabold text-lg flex items-center justify-center shrink-0">
                ${getInitials(me.name)}
              </div>
              <div>
                <div class="flex items-center gap-1.5 flex-wrap">
                  <h2 class="font-extrabold text-base text-slate-900">${escapeHtml(me.name)}</h2>
                  ${isMasterAdmin(me) ? `<span class="text-[10px] font-black bg-indigo-100 text-indigo-800 px-2 py-0.5 rounded-md">ADMIN MASTER</span>` : ''}
                </div>
                <p class="text-[11px] text-slate-500">${escapeHtml(me.email)}</p>
                <span class="inline-block mt-1 bg-amber-50 text-amber-700 border border-amber-200 text-[11px] font-extrabold px-2 py-0.5 rounded-lg">
                  ★ ${rating.label} (${rating.count} ${rating.count === 1 ? 'avaliação' : 'avaliações'})
                </span>
              </div>
            </div>

            <div class="grid grid-cols-2 gap-2.5">
              <div class="bg-emerald-50 border border-emerald-200 rounded-2xl p-3">
                <span class="text-[11px] font-semibold text-emerald-800">Horas livres</span>
                <p class="text-2xl font-extrabold text-emerald-700 mt-0.5">${formatHoursLabel(me)}</p>
              </div>
              <div class="bg-amber-50 border border-amber-200 rounded-2xl p-3">
                <span class="text-[11px] font-semibold text-amber-800">Horas reservadas</span>
                <p class="text-2xl font-extrabold text-amber-700 mt-0.5">${reserved}h</p>
              </div>
            </div>

            <div class="bg-slate-50 rounded-2xl p-3 border border-slate-100">
              <div class="flex items-center justify-between mb-1">
                <span class="text-[11px] font-bold text-slate-600">Minha bio</span>
                <button type="button" onclick="openEditBioModal()" class="text-[11px] font-bold text-blue-600 hover:underline">Editar</button>
              </div>
              <p class="text-xs text-slate-700 leading-relaxed">${escapeHtml(me.bio)}</p>
            </div>
          </div>

          <!-- Minhas Habilidades -->
          <div class="bg-white rounded-3xl p-5 border border-slate-200/90 shadow-2xs space-y-3">
            <h3 class="font-extrabold text-sm text-slate-900">Minhas habilidades</h3>
            <div class="flex flex-wrap gap-1.5">
              ${(me.skills || [])
                .map(
                  (s, i) => `
                  <span class="inline-flex items-center gap-1.5 bg-blue-50 text-blue-700 text-xs font-semibold px-3 py-1.5 rounded-full">
                    ${escapeHtml(s)}
                    <button type="button" onclick="removeMySkill(${i})" class="text-blue-400 hover:text-rose-600 font-bold">×</button>
                  </span>
                `
                )
                .join('')}
            </div>
            <form onsubmit="addMySkill(event)" class="flex gap-2">
              <input type="text" id="mySkillInput" placeholder="Nova habilidade..." class="flex-1 bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-xs focus:outline-none focus:ring-2 focus:ring-blue-500" />
              <button type="submit" class="bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold px-3.5 py-2 rounded-xl">+ Add</button>
            </form>
          </div>

          <!-- Histórico -->
          <div class="bg-white rounded-3xl p-5 border border-slate-200/90 shadow-2xs space-y-2.5">
            <h3 class="font-extrabold text-sm text-slate-900">Histórico de horas</h3>
            <div class="space-y-2">
              ${(me.history || [])
                .map(
                  (h) => `
                  <div class="flex items-center justify-between gap-2 bg-slate-50 rounded-xl px-3 py-2 border border-slate-100">
                    <div>
                      <p class="text-xs font-semibold text-slate-800">${escapeHtml(h.label)}</p>
                      <p class="text-[10px] text-slate-400">${escapeHtml(h.date)}</p>
                    </div>
                    <span class="text-xs font-extrabold ${String(h.delta).startsWith('+') || h.delta === '∞h' ? 'text-emerald-600' : 'text-amber-700'} shrink-0">
                      ${escapeHtml(h.delta)}
                    </span>
                  </div>
                `
                )
                .join('')}
            </div>
          </div>

          <!-- Conformidade Legal e Reativar Mascote -->
          <div class="bg-white rounded-3xl p-4 border border-slate-200/90 shadow-2xs space-y-2.5">
            <div class="inline-flex items-center gap-1.5 bg-emerald-50 text-emerald-700 border border-emerald-200 text-[11px] font-extrabold px-3 py-1 rounded-full">
              <span>✓ Termos e leis aceitos em ${escapeHtml(consentDate)}</span>
            </div>
            <button type="button" onclick="openLegalModal()" class="w-full py-2.5 rounded-xl bg-emerald-50 hover:bg-emerald-100 text-emerald-800 border border-emerald-200 text-xs font-bold">
              📄 Ler Termos e Regras
            </button>
            ${
              state.config.mascotEnabled && mascotWidgetHiddenSession
                ? `<button type="button" onclick="restoreMascotWidget()" class="w-full py-2 rounded-xl bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-xs font-bold">
                    ✨ Mostrar mascote guia novamente
                   </button>`
                : ''
            }
          </div>

          <button type="button" onclick="logoutUser()" class="w-full py-3 rounded-2xl bg-blue-600 hover:bg-blue-700 text-white text-xs font-extrabold shadow-2xs">
            Sair da conta
          </button>
        </div>
      `;
    }

    window.addMySkill = function (event) {
      event.preventDefault();
      const input = document.getElementById('mySkillInput');
      const val = input.value.trim();
      if (!val) return;
      const me = getCurrentUser();
      if (!me.skills) me.skills = [];
      me.skills.push(val);
      saveState();
      renderPerfil(document.getElementById('appMain'));
    };

    window.removeMySkill = function (idx) {
      const me = getCurrentUser();
      me.skills.splice(idx, 1);
      saveState();
      renderPerfil(document.getElementById('appMain'));
    };

    window.openEditBioModal = function () {
      const me = getCurrentUser();
      openModal(`
        <div class="p-5 space-y-4">
          <div class="flex items-center justify-between">
            <h2 class="font-extrabold text-base text-slate-900">Editar Perfil</h2>
            <button type="button" onclick="closeModal()" class="w-8 h-8 rounded-full bg-slate-100 text-slate-500 font-bold">✕</button>
          </div>
          <form onsubmit="saveBioModal(event)" class="space-y-3">
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Nome</label>
              <input type="text" id="bioNameInput" required value="${escapeHtml(me.name)}" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-sm" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Sobre você</label>
              <textarea id="bioTextInput" rows="3" required class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-xs">${escapeHtml(me.bio)}</textarea>
            </div>
            <button type="submit" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold text-xs py-3 rounded-xl">Salvar</button>
          </form>
        </div>
      `);
    };

    window.saveBioModal = function (event) {
      event.preventDefault();
      const me = getCurrentUser();
      me.name = document.getElementById('bioNameInput').value.trim() || me.name;
      me.bio = document.getElementById('bioTextInput').value.trim() || me.bio;
      saveState();
      closeModal();
      renderApp();
      showToast('Perfil atualizado!', 'Suas alterações foram salvas.', 'emerald');
    };

    // =========================================================================
    // 7. PAINEL ADMIN MASTER EXCLUSIVO (Enairar19@gmail.com)
    // =========================================================================
    window.setAdminSubTab = function (sub) {
      adminSubTab = sub;
      renderAdmin(document.getElementById('appMain'));
    };

    function renderAdmin(container) {
      const cfg = state.config;
      const usersList = Object.values(state.users);

      container.innerHTML = `
        <div class="space-y-4">
          <div class="bg-gradient-to-r from-indigo-900 via-blue-900 to-slate-900 rounded-3xl p-4 text-white shadow-md">
            <div class="flex items-center justify-between">
              <div>
                <span class="text-[10px] font-black uppercase bg-amber-400 text-slate-950 px-2 py-0.5 rounded-md">Painel Admin Master</span>
                <h2 class="font-extrabold text-base mt-1">Controle Total do Aplicativo</h2>
              </div>
              <span class="text-xl font-black text-emerald-300">∞h</span>
            </div>
            <p class="text-[11px] text-blue-200 mt-1">Logada como Enairar19@gmail.com • Edite textos, mascote, preços, leis e usuários.</p>
          </div>

          <div class="grid grid-cols-4 gap-1 bg-white p-1 rounded-2xl border border-slate-200">
            <button type="button" onclick="setAdminSubTab('app')" class="py-2 text-[11px] font-extrabold rounded-xl ${adminSubTab === 'app' ? 'bg-blue-600 text-white' : 'text-slate-600'}">App & Mascote</button>
            <button type="button" onclick="setAdminSubTab('loja')" class="py-2 text-[11px] font-extrabold rounded-xl ${adminSubTab === 'loja' ? 'bg-blue-600 text-white' : 'text-slate-600'}">Preços</button>
            <button type="button" onclick="setAdminSubTab('users')" class="py-2 text-[11px] font-extrabold rounded-xl ${adminSubTab === 'users' ? 'bg-blue-600 text-white' : 'text-slate-600'}">Usuários</button>
            <button type="button" onclick="setAdminSubTab('leis')" class="py-2 text-[11px] font-extrabold rounded-xl ${adminSubTab === 'leis' ? 'bg-blue-600 text-white' : 'text-slate-600'}">Leis/Mod</button>
          </div>

          ${
            adminSubTab === 'app'
              ? `<form onsubmit="saveAdminAppConfig(event)" class="bg-white rounded-3xl p-4 border border-slate-200 space-y-3">
                  <h3 class="font-extrabold text-sm text-slate-900">Identidade, Mascote e Regras</h3>
                  <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Nome do Aplicativo</label>
                    <input type="text" id="admAppName" value="${escapeHtml(cfg.appName)}" required class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-xs font-semibold" />
                  </div>
                  <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Subtítulo de Boas-Vindas</label>
                    <input type="text" id="admAppSub" value="${escapeHtml(cfg.appSubtitle)}" required class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-xs" />
                  </div>
                  <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Aviso Global no Topo (opcional)</label>
                    <input type="text" id="admNotice" value="${escapeHtml(cfg.globalNotice)}" placeholder="Ex: Bem-vindos à semana de trocas!" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-xs" />
                  </div>
                  <div class="grid grid-cols-2 gap-2">
                    <div>
                      <label class="block text-xs font-bold text-slate-700 mb-1">Bônus Cadastro (h)</label>
                      <input type="number" id="admBonus" min="0" max="100" value="${Number(cfg.initialBonusHours)}" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-xs font-bold" />
                    </div>
                    <div>
                      <label class="block text-xs font-bold text-slate-700 mb-1">Tema de Cores</label>
                      <select id="admTheme" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-2 py-2 text-xs font-bold">
                        <option value="from-blue-700 via-blue-600 to-emerald-600" ${cfg.headerGradient.includes('emerald-600') ? 'selected' : ''}>Azul & Esmeralda</option>
                        <option value="from-blue-700 via-blue-600 to-indigo-600" ${cfg.headerGradient.includes('indigo-600') ? 'selected' : ''}>Azul & Índigo</option>
                        <option value="from-indigo-700 via-purple-600 to-blue-600" ${cfg.headerGradient.includes('purple-600') ? 'selected' : ''}>Roxo & Azul Mascote</option>
                      </select>
                    </div>
                  </div>

                  <div class="bg-indigo-50/70 border border-indigo-200 rounded-2xl p-3 space-y-2.5">
                    <div class="flex items-center justify-between">
                      <span class="text-xs font-extrabold text-indigo-950">Mascote do Aplicativo</span>
                      <label class="inline-flex items-center gap-1.5 text-xs font-bold text-indigo-800 cursor-pointer">
                        <input type="checkbox" id="admMascotEnabled" ${cfg.mascotEnabled !== false ? 'checked' : ''} class="w-4 h-4 rounded text-indigo-600" />
                        Exibir mascote
                      </label>
                    </div>
                    <div>
                      <label class="block text-[11px] font-bold text-slate-700 mb-1">URL externa opcional do mascote (vazio = ilustração embutida)</label>
                      <input type="text" id="admMascotUrl" value="${escapeHtml(cfg.mascotCustomUrl || '')}" placeholder="https://..." class="w-full bg-white border border-indigo-200 rounded-xl px-3 py-2 text-xs" />
                    </div>
                  </div>

                  <button type="submit" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-extrabold text-xs py-3 rounded-2xl">
                    Salvar Alterações do App
                  </button>
                </form>`
              : ''
          }

          ${
            adminSubTab === 'loja'
              ? `<form onsubmit="saveAdminStoreConfig(event)" class="bg-white rounded-3xl p-4 border border-slate-200 space-y-3">
                  <h3 class="font-extrabold text-sm text-slate-900">Configurar Monetização e Limites</h3>
                  <div class="grid grid-cols-2 gap-2">
                    <div>
                      <label class="block text-xs font-bold text-slate-700 mb-1">Limite Ofertas Grátis</label>
                      <input type="number" id="admFreeLimit" min="1" max="50" value="${Number(cfg.freeOfferLimit)}" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-xs font-bold" />
                    </div>
                    <div>
                      <label class="block text-xs font-bold text-slate-700 mb-1">Teto Horas Extras/Mês</label>
                      <input type="number" id="admExtraCap" min="1" max="50" value="${Number(cfg.monthlyExtraCap)}" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-xs font-bold" />
                    </div>
                  </div>
                  <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Preço Plano Pro</label>
                    <input type="text" id="admProPrice" value="${escapeHtml(cfg.proPriceLabel)}" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-xs" />
                  </div>
                  <div class="grid grid-cols-2 gap-2">
                    <div>
                      <label class="block text-xs font-bold text-slate-700 mb-1">Destaque 24h</label>
                      <input type="text" id="admBoost24" value="${escapeHtml(cfg.boost24hPriceLabel)}" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-xs" />
                    </div>
                    <div>
                      <label class="block text-xs font-bold text-slate-700 mb-1">Destaque 48h</label>
                      <input type="text" id="admBoost48" value="${escapeHtml(cfg.boost48hPriceLabel)}" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-xs" />
                    </div>
                  </div>
                  <div class="grid grid-cols-2 gap-2">
                    <div>
                      <label class="block text-xs font-bold text-slate-700 mb-1">Pacote +1h</label>
                      <input type="text" id="admExtra1" value="${escapeHtml(cfg.extra1hPriceLabel)}" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-xs" />
                    </div>
                    <div>
                      <label class="block text-xs font-bold text-slate-700 mb-1">Pacote +2h</label>
                      <input type="text" id="admExtra2" value="${escapeHtml(cfg.extra2hPriceLabel)}" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-xs" />
                    </div>
                  </div>
                  <button type="submit" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-xs py-3 rounded-2xl">
                    Salvar Preços e Limites
                  </button>
                </form>`
              : ''
          }

          ${
            adminSubTab === 'users'
              ? `<div class="bg-white rounded-3xl p-4 border border-slate-200 space-y-3">
                  <h3 class="font-extrabold text-sm text-slate-900">Gerenciar Membros (${usersList.length})</h3>
                  <div class="space-y-2.5">
                    ${usersList
                      .map((u) => {
                        const master = isMasterAdmin(u);
                        return `
                          <div class="bg-slate-50 rounded-2xl p-3 border border-slate-200/80 space-y-2">
                            <div class="flex items-center justify-between gap-2">
                              <div>
                                <p class="text-xs font-extrabold text-slate-900">${escapeHtml(u.name)} ${master ? '👑' : ''}</p>
                                <p class="text-[10px] text-slate-500">${escapeHtml(u.email)}</p>
                              </div>
                              <span class="text-xs font-black text-emerald-700 bg-emerald-50 px-2.5 py-1 rounded-xl">
                                ${master ? '∞h' : `${u.availableHours}h`}
                              </span>
                            </div>
                            ${
                              master
                                ? `<p class="text-[10px] font-bold text-indigo-700">Administrador Master protegido • Saldo infinito</p>`
                                : `<div class="flex flex-wrap gap-1.5 pt-1">
                                    <button type="button" onclick="adminAdjustUserHours('${u.id}', 5)" class="text-[10px] font-bold bg-emerald-100 text-emerald-800 px-2.5 py-1 rounded-lg">+5h</button>
                                    <button type="button" onclick="adminAdjustUserHours('${u.id}', -1)" class="text-[10px] font-bold bg-amber-100 text-amber-800 px-2.5 py-1 rounded-lg">-1h</button>
                                    <button type="button" onclick="adminToggleUserPro('${u.id}')" class="text-[10px] font-bold bg-blue-100 text-blue-800 px-2.5 py-1 rounded-lg">
                                      ${u.isPro ? 'Remover Pro' : 'Dar Pro'}
                                    </button>
                                    <button type="button" onclick="adminToggleUserBan('${u.id}')" class="text-[10px] font-bold ${u.banned ? 'bg-slate-800 text-white' : 'bg-rose-100 text-rose-700'} px-2.5 py-1 rounded-lg">
                                      ${u.banned ? 'Desbloquear' : 'Suspender'}
                                    </button>
                                   </div>`
                            }
                          </div>
                        `;
                      })
                      .join('')}
                  </div>
                </div>`
              : ''
          }

          ${
            adminSubTab === 'leis'
              ? `<div class="space-y-3">
                  <form onsubmit="saveAdminLegalText(event)" class="bg-white rounded-3xl p-4 border border-slate-200 space-y-3">
                    <h3 class="font-extrabold text-sm text-slate-900">Editar Termos de Uso e LGPD</h3>
                    <textarea id="admLegalTextarea" rows="7" class="w-full bg-slate-50 border border-slate-200 rounded-2xl p-3 text-xs leading-relaxed">${escapeHtml(cfg.legalText)}</textarea>
                    <button type="submit" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-extrabold text-xs py-2.5 rounded-xl">
                      Atualizar Texto Legal
                    </button>
                  </form>

                  <div class="bg-white rounded-3xl p-4 border border-slate-200 space-y-2">
                    <h3 class="font-extrabold text-sm text-slate-900">Moderação Rápida</h3>
                    <p class="text-[11px] text-slate-500">
                      Vitrine: <strong>${state.listings.length}</strong> publicações • Fórum: <strong>${state.forumPosts.length}</strong> tópicos.
                      Você também pode remover qualquer item diretamente na Vitrine ou no Fórum.
                    </p>
                  </div>
                </div>`
              : ''
          }
        </div>
      `;
    }

    window.saveAdminAppConfig = function (event) {
      event.preventDefault();
      state.config.appName = document.getElementById('admAppName').value.trim() || 'TrocaHora';
      state.config.appSubtitle = document.getElementById('admAppSub').value.trim();
      state.config.globalNotice = document.getElementById('admNotice').value.trim();
      state.config.initialBonusHours = Math.max(0, parseInt(document.getElementById('admBonus').value, 10) || 5);
      state.config.headerGradient = document.getElementById('admTheme').value;
      state.config.mascotEnabled = document.getElementById('admMascotEnabled').checked;
      state.config.mascotCustomUrl = document.getElementById('admMascotUrl').value.trim();
      mascotWidgetHiddenSession = false;
      saveState();
      renderApp();
      showToast('Configurações salvas! 👑', 'As alterações já estão ativas em todo o app.', 'emerald');
    };

    window.saveAdminStoreConfig = function (event) {
      event.preventDefault();
      state.config.freeOfferLimit = Math.max(1, parseInt(document.getElementById('admFreeLimit').value, 10) || 2);
      state.config.monthlyExtraCap = Math.max(1, parseInt(document.getElementById('admExtraCap').value, 10) || 4);
      state.config.proPriceLabel = document.getElementById('admProPrice').value.trim();
      state.config.boost24hPriceLabel = document.getElementById('admBoost24').value.trim();
      state.config.boost48hPriceLabel = document.getElementById('admBoost48').value.trim();
      state.config.extra1hPriceLabel = document.getElementById('admExtra1').value.trim();
      state.config.extra2hPriceLabel = document.getElementById('admExtra2').value.trim();
      saveState();
      renderApp();
      showToast('Preços atualizados!', 'A aba Plus já exibe os novos valores.', 'emerald');
    };

    window.saveAdminLegalText = function (event) {
      event.preventDefault();
      state.config.legalText = document.getElementById('admLegalTextarea').value.trim();
      saveState();
      showToast('Termos legais atualizados!', 'O novo texto já aparece no modal de leis.', 'emerald');
    };

    window.adminAdjustUserHours = function (userId, delta) {
      const u = state.users[userId];
      if (!u || isMasterAdmin(u)) return;
      u.availableHours = Math.max(0, Number(u.availableHours || 0) + delta);
      u.history.unshift({
        id: 'h-' + Date.now(),
        label: 'Ajuste pela Administração',
        delta: delta > 0 ? `+${delta}h` : `${delta}h`,
        date: formatNow()
      });
      saveState();
      renderAdmin(document.getElementById('appMain'));
      showToast('Saldo atualizado', `${u.name} agora tem ${u.availableHours}h.`, 'blue');
    };

    window.adminToggleUserPro = function (userId) {
      const u = state.users[userId];
      if (!u || isMasterAdmin(u)) return;
      u.isPro = !u.isPro;
      saveState();
      renderAdmin(document.getElementById('appMain'));
      showToast('Status Pro alterado', `${u.name}: ${u.isPro ? 'Pro ativado' : 'Plano gratuito'}.`, 'blue');
    };

    window.adminToggleUserBan = function (userId) {
      const u = state.users[userId];
      if (!u || isMasterAdmin(u)) return;
      u.banned = !u.banned;
      saveState();
      renderAdmin(document.getElementById('appMain'));
      showToast(u.banned ? 'Usuário suspenso' : 'Usuário desbloqueado', u.name, u.banned ? 'rose' : 'emerald');
    };

    // =========================================================================
    // INICIALIZAÇÃO
    // =========================================================================
    window.addEventListener('DOMContentLoaded', () => {
      renderApp();
    });
  </script>
</body>
</html>