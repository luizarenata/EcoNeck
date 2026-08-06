# EcoNeck[index.html](https://github.com/user-attachments/files/30804674/index.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>EcoNeck - Logística Reversa para o Consumidor</title>
  
  <!-- Tailwind CSS & Lucide Icons -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/lucide@latest"></script>
  <!-- Leitor de Câmera HTML5-QRCode -->
  <script src="https://unpkg.com/html5-qrcode"></script>

  <style>
    .active-tab { border-bottom: 3px solid #059669; color: #065F46; font-weight: 700; }
  </style>
</head>
<body class="bg-stone-50 font-sans text-stone-800 min-h-screen flex flex-col justify-between">

  <!-- TELA DE AUTENTICAÇÃO (LOGIN DO CONSUMIDOR) -->
  <div id="auth-screen" class="fixed inset-0 bg-emerald-950 flex items-center justify-center p-4 z-50">
    <div class="bg-white p-8 rounded-3xl shadow-2xl max-w-md w-full">
      <div class="flex flex-col items-center justify-center gap-2 mb-6">
        <div class="w-16 h-16 bg-emerald-100 rounded-full flex items-center justify-center text-emerald-600">
          <i data-lucide="wine" class="w-10 h-10"></i>
        </div>
        <span class="text-3xl font-black tracking-tight text-emerald-950">EcoNeck</span>
        <span class="text-xs bg-emerald-100 text-emerald-800 px-3 py-1 rounded-full font-bold uppercase tracking-wider">Portal do Consumidor</span>
      </div>

      <!-- Formulário de Login -->
      <form id="form-auth" onsubmit="handleLogin(event)" class="space-y-4">
        <div>
          <label class="block text-xs font-bold uppercase text-stone-600 mb-1">Seu CPF / E-mail</label>
          <input type="text" id="login-email" required class="w-full p-3 border rounded-xl focus:ring-2 focus:ring-emerald-500 outline-none text-sm" placeholder="seuemail@gmail.com">
        </div>
        <div>
          <label class="block text-xs font-bold uppercase text-stone-600 mb-1">Senha</label>
          <input type="password" id="login-password" required class="w-full p-3 border rounded-xl focus:ring-2 focus:ring-emerald-500 outline-none text-sm" placeholder="******">
        </div>
        <button type="submit" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-bold py-3 rounded-xl transition-all shadow-lg shadow-emerald-600/30">
          Entrar e Reciclar
        </button>
      </form>

      <div class="mt-6 text-center border-t pt-4">
        <p class="text-xs text-stone-400">Acesso de teste rápido:<br><strong class="text-emerald-800">consumidor@econeck.com</strong> / <strong class="text-emerald-800">123456</strong></p>
      </div>
    </div>
  </div>

  <!-- APLICAÇÃO PRINCIPAL -->
  <div id="app-screen" class="hidden flex-1 flex flex-col">
    <!-- Header -->
    <header class="bg-emerald-900 text-stone-100 shadow-md sticky top-0 z-40">
      <div class="max-w-7xl mx-auto px-4 py-3 flex justify-between items-center">
        <div class="flex items-center space-x-2">
          <i data-lucide="wine" class="w-7 h-7 text-emerald-300"></i>
          <span class="text-2xl font-black tracking-tight">EcoNeck</span>
        </div>
        <div class="flex items-center gap-3">
          <div class="text-xs bg-emerald-950 px-3 py-1.5 rounded-full flex items-center gap-2 border border-emerald-800">
            <i data-lucide="user" class="w-3.5 h-3.5 text-emerald-400"></i>
            <span id="user-display-email" class="font-medium">consumidor@econeck.com</span>
          </div>
          <button onclick="handleLogout()" class="text-xs bg-red-600/80 hover:bg-red-600 text-white px-3 py-1.5 rounded-lg transition-all flex items-center gap-1">
            <i data-lucide="log-out" class="w-3.5 h-3.5"></i> Sair
          </button>
        </div>
      </div>

      <!-- Navegação por Abas -->
      <nav class="bg-white border-b flex justify-center text-stone-600 text-sm overflow-x-auto">
        <button onclick="switchTab('dashboard')" id="tab-dashboard" class="px-5 py-3 active-tab flex items-center gap-2 hover:bg-emerald-50 whitespace-nowrap">
          <i data-lucide="layout-dashboard" class="w-4 h-4"></i> Meu Painel
        </button>
        <button onclick="switchTab('recycle')" id="tab-recycle" class="px-5 py-3 flex items-center gap-2 hover:bg-emerald-50 whitespace-nowrap">
          <i data-lucide="qr-code" class="w-4 h-4"></i> Entregar Garrafas
        </button>
        <button onclick="switchTab('rewards')" id="tab-rewards" class="px-5 py-3 flex items-center gap-2 hover:bg-emerald-50 whitespace-nowrap">
          <i data-lucide="gift" class="w-4 h-4"></i> Prêmios & Cupons
        </button>
        <button onclick="switchTab('locations')" id="tab-locations" class="px-5 py-3 flex items-center gap-2 hover:bg-emerald-50 whitespace-nowrap">
          <i data-lucide="map-pin" class="w-4 h-4"></i> Pontos de Coleta
        </button>
      </nav>
    </header>

    <!-- Conteúdo Principal -->
    <main class="max-w-7xl mx-auto p-4 md:p-6 flex-1 w-full">

      <!-- ABA 1: PAINEL DO CONSUMIDOR -->
      <section id="sec-dashboard" class="space-y-6">
        <!-- Banner Boas-Vindas & Saldo -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          
          <!-- Carteira do Consumidor -->
          <div class="bg-emerald-600 text-white p-6 rounded-3xl shadow-lg flex flex-col justify-between relative overflow-hidden">
            <div class="absolute -right-4 -bottom-4 opacity-10">
              <i data-lucide="award" class="w-48 h-48"></i>
            </div>
            <div>
              <span class="text-xs font-bold uppercase tracking-wider text-emerald-200">Seu Saldo EcoPoints</span>
              <div class="flex items-baseline mt-2">
                <span id="user-points" class="text-5xl font-black">0</span>
                <span class="ml-2 text-emerald-200 font-bold">pts</span>
              </div>
              <p class="text-xs text-emerald-100 mt-2">Cada garrafa Long Neck devolvida gera <strong>10 EcoPoints</strong>.</p>
            </div>
            <div class="mt-6 border-t border-emerald-500/50 pt-3 flex justify-between items-center text-xs">
              <span>Garrafas Recicladas: <strong id="user-bottles-count" class="text-white text-base">0</strong></span>
              <button onclick="switchTab('rewards')" class="bg-white text-emerald-900 font-bold px-3 py-1.5 rounded-xl hover:bg-emerald-50 transition-all">Resgatar Prêmios</button>
            </div>
          </div>

          <!-- Impacto Ambiental do Consumidor -->
          <div class="bg-white p-6 rounded-3xl shadow-sm border border-stone-100 flex flex-col justify-between">
            <div>
              <h2 class="text-sm font-bold text-stone-800 mb-3 flex items-center gap-2">
                <i data-lucide="leaf" class="w-4 h-4 text-emerald-600"></i> Seu Impacto Ecológico
              </h2>
              <div class="grid grid-cols-2 gap-3">
                <div class="bg-emerald-50 p-3 rounded-2xl border border-emerald-100">
                  <span class="block text-[10px] text-stone-500 font-bold uppercase">Vidro Salvo</span>
                  <span id="stat-glass" class="text-xl font-black text-emerald-800">0.0 kg</span>
                </div>
                <div class="bg-emerald-50 p-3 rounded-2xl border border-emerald-100">
                  <span class="block text-[10px] text-stone-500 font-bold uppercase">CO₂ Evitado</span>
                  <span id="stat-co2" class="text-xl font-black text-emerald-800">0.0 kg</span>
                </div>
              </div>
            </div>
            <p class="text-[11px] text-stone-400 mt-4">Evita que embalagens de vidro Long Neck fiquem centenas de anos na natureza.</p>
          </div>

          <!-- Dica EcoNeck -->
          <div class="bg-amber-50 p-6 rounded-3xl shadow-sm border border-amber-200/60 flex flex-col justify-between">
            <div>
              <div class="flex items-center gap-2 text-amber-800 font-bold text-sm mb-2">
                <i data-lucide="sparkles" class="w-5 h-5 text-amber-600"></i> Dica de Reciclagem
              </div>
              <p class="text-xs text-amber-900 leading-relaxed">
                Entregue suas garrafas limpas e sem lacres metálicos no totem. Garrafas intactas são 100% reaproveitadas pelas cervejarias parceiras!
              </p>
            </div>
            <button onclick="switchTab('locations')" class="mt-4 w-full bg-amber-600 hover:bg-amber-700 text-white font-bold py-2 rounded-xl text-xs transition-all">
              Ver Totens Mais Próximos
            </button>
          </div>
        </div>

        <!-- Histórico de Devoluções do Consumidor -->
        <div class="bg-white p-6 rounded-3xl shadow-sm border border-stone-100">
          <h2 class="text-base font-bold text-stone-800 mb-4 flex items-center gap-2">
            <i data-lucide="history" class="w-5 h-5 text-emerald-600"></i> Seu Histórico de Devoluções
          </h2>
          <div class="overflow-x-auto">
            <table class="w-full text-left text-sm text-stone-600">
              <thead class="bg-stone-50 text-stone-700 font-semibold border-b">
                <tr>
                  <th class="p-3">Data</th>
                  <th class="p-3">Local de Coleta / Totem</th>
                  <th class="p-3">Garrafas Entregues</th>
                  <th class="p-3 text-right">Pontos Ganhos</th>
                </tr>
              </thead>
              <tbody id="history-table-body">
                <!-- Injetado via JS -->
              </tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- ABA 2: LEITOR E SIMULADOR DE ENTREGA (TOTEM INTELIGENTE) -->
      <section id="sec-recycle" class="hidden space-y-6">
        <div class="max-w-xl mx-auto bg-white p-6 md:p-8 rounded-3xl shadow-sm border border-stone-100 text-center">
          <h2 class="text-xl font-bold text-stone-800 mb-2">Validar Devolução no Totem EcoNeck</h2>
          <p class="text-xs text-stone-500 mb-6">Escaneie o QR Code exibido na tela do Totem do bar parceiro ou simule a entrega de garrafas abaixo.</p>

          <!-- Leitor de Câmera Real -->
          <div id="reader" class="overflow-hidden rounded-2xl border-2 border-emerald-500 mb-6"></div>

          <!-- Ou Simulação de Entrega Direta -->
          <div class="border-t pt-6 text-left">
            <label class="block text-xs font-bold uppercase text-stone-600 mb-2">Simulador de Descarte no Totem</label>
            <div class="flex gap-2">
              <input type="number" id="manual-bottles" min="1" placeholder="Qtd. de Garrafas inseridas" class="flex-1 p-3 border rounded-xl text-sm outline-none focus:ring-2 focus:ring-emerald-500">
              <button onclick="simulateRecycle()" class="bg-emerald-600 hover:bg-emerald-700 text-white px-5 py-3 rounded-xl text-xs font-bold flex items-center gap-2 transition-all">
                <i data-lucide="plus-circle" class="w-4 h-4"></i> Confirmar Descarte
              </button>
            </div>
            <span class="text-[11px] text-stone-400 mt-2 block">* Cada garrafa Long Neck descartada concede +10 pontos instantâneos.</span>
          </div>
        </div>
      </section>

      <!-- ABA 3: CATÁLOGO DE PRÊMIOS E RESGATE -->
      <section id="sec-rewards" class="hidden space-y-6">
        <div>
          <h2 class="text-xl font-black text-stone-800">Catálogo de Prêmios</h2>
          <p class="text-xs text-stone-500">Troque seus EcoPoints por prêmios e benefícios exclusivos em parceiros.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          
          <!-- Prêmio 1 -->
          <div class="bg-white rounded-3xl border border-stone-100 overflow-hidden shadow-sm flex flex-col justify-between">
            <div class="p-6">
              <div class="w-12 h-12 bg-emerald-100 text-emerald-700 rounded-2xl flex items-center justify-center mb-4">
                <i data-lucide="beer" class="w-6 h-6"></i>
              </div>
              <span class="text-[10px] font-bold uppercase text-emerald-600 bg-emerald-50 px-2 py-1 rounded-md">Bares Parceiros</span>
              <h3 class="font-bold text-stone-800 mt-2">1 Chopp/Cerveja Grátis</h3>
              <p class="text-xs text-stone-500 mt-1">Valido em qualquer bar parceiro EcoNeck ao entregar garrafas.</p>
            </div>
            <div class="p-6 bg-stone-50 border-t flex justify-between items-center">
              <span class="font-extrabold text-emerald-700 text-lg">50 pts</span>
              <button onclick="redeemReward('Chopp Grátis', 50)" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold px-4 py-2 rounded-xl transition-all">Resgatar</button>
            </div>
          </div>

          <!-- Prêmio 2 -->
          <div class="bg-white rounded-3xl border border-stone-100 overflow-hidden shadow-sm flex flex-col justify-between">
            <div class="p-6">
              <div class="w-12 h-12 bg-amber-100 text-amber-700 rounded-2xl flex items-center justify-center mb-4">
                <i data-lucide="ticket" class="w-6 h-6"></i>
              </div>
              <span class="text-[10px] font-bold uppercase text-amber-600 bg-amber-50 px-2 py-1 rounded-md">Eventos</span>
              <h3 class="font-bold text-stone-800 mt-2">Desconto de R$ 20 em Ingressos</h3>
              <p class="text-xs text-stone-500 mt-1">Válido para shows e festas parceiras da rede de logística reversa.</p>
            </div>
            <div class="p-6 bg-stone-50 border-t flex justify-between items-center">
              <span class="font-extrabold text-emerald-700 text-lg">120 pts</span>
              <button onclick="redeemReward('Cupom R$ 20 Ingressos', 120)" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold px-4 py-2 rounded-xl transition-all">Resgatar</button>
            </div>
          </div>

          <!-- Prêmio 3 -->
          <div class="bg-white rounded-3xl border border-stone-100 overflow-hidden shadow-sm flex flex-col justify-between">
            <div class="p-6">
              <div class="w-12 h-12 bg-emerald-100 text-emerald-700 rounded-2xl flex items-center justify-center mb-4">
                <i data-lucide="shopping-bag" class="w-6 h-6"></i>
              </div>
              <span class="text-[10px] font-bold uppercase text-emerald-600 bg-emerald-50 px-2 py-1 rounded-md">Alimentação</span>
              <h3 class="font-bold text-stone-800 mt-2">Cupom iFood R$ 15</h3>
              <p class="text-xs text-stone-500 mt-1">Voucher de desconto aplicável em compras no aplicativo iFood.</p>
            </div>
            <div class="p-6 bg-stone-50 border-t flex justify-between items-center">
              <span class="font-extrabold text-emerald-700 text-lg">100 pts</span>
              <button onclick="redeemReward('Cupom iFood R$ 15', 100)" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold px-4 py-2 rounded-xl transition-all">Resgatar</button>
            </div>
          </div>

        </div>
      </section>

      <!-- ABA 4: MAPA DE TOTENS / ECOPONTOS -->
      <section id="sec-locations" class="hidden space-y-6">
        <div>
          <h2 class="text-xl font-black text-stone-800">Totens & Pontos de Coleta</h2>
          <p class="text-xs text-stone-500">Encontre o bar ou EcoPonto parceiro mais próximo para descartar suas garrafas Long Neck.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div class="bg-white p-5 rounded-2xl border border-stone-100 flex items-center justify-between">
            <div class="flex items-center gap-3">
              <div class="p-3 bg-emerald-50 text-emerald-700 rounded-xl">
                <i data-lucide="store" class="w-6 h-6"></i>
              </div>
              <div>
                <h4 class="font-bold text-sm text-stone-800">Bar & Espetaria Central</h4>
                <p class="text-xs text-stone-400">Av. Principal, 1020 - Centro</p>
                <span class="text-[10px] font-bold text-emerald-600">Totem Disponível (Funcionando)</span>
              </div>
            </div>
            <span class="text-xs font-bold bg-stone-100 text-stone-600 px-2.5 py-1 rounded-lg">500m</span>
          </div>

          <div class="bg-white p-5 rounded-2xl border border-stone-100 flex items-center justify-between">
            <div class="flex items-center gap-3">
              <div class="p-3 bg-emerald-50 text-emerald-700 rounded-xl">
                <i data-lucide="store" class="w-6 h-6"></i>
              </div>
              <div>
                <h4 class="font-bold text-sm text-stone-800">Pub EcoBeer</h4>
                <p class="text-xs text-stone-400">Rua das Flores, 45 - Bairro Verde</p>
                <span class="text-[10px] font-bold text-emerald-600">Totem Disponível (Funcionando)</span>
              </div>
            </div>
            <span class="text-xs font-bold bg-stone-100 text-stone-600 px-2.5 py-1 rounded-lg">1.2 km</span>
          </div>
        </div>
      </section>

    </main>

    <footer class="bg-white border-t py-4 text-center text-xs text-stone-400">
      EcoNeck © 2026 - Logística Reversa Inteligente de Garrafas Long Neck
    </footer>
  </div>

  <!-- LÓGICA EM JAVASCRIPT -->
  <script>
    let html5QrcodeScanner = null;

    // BANCO DE DADOS LOCAL DO CONSUMIDOR
    function getUserData() {
      const defaultUser = {
        email: "consumidor@econeck.com",
        password: "123456",
        points: 0,
        bottles: 0,
        history: []
      };
      const stored = localStorage.getItem('econeck_consumer_data');
      if (!stored) {
        localStorage.setItem('econeck_consumer_data', JSON.stringify(defaultUser));
        return defaultUser;
      }
      return JSON.parse(stored);
    }

    function saveUserData(data) {
      localStorage.setItem('econeck_consumer_data', JSON.stringify(data));
    }

    // AUTENTICAÇÃO
    function handleLogin(e) {
      e.preventDefault();
      const emailInput = document.getElementById('login-email').value.trim();
      const passInput = document.getElementById('login-password').value.trim();
      const user = getUserData();

      if (emailInput === user.email && passInput === user.password) {
        document.getElementById('auth-screen').classList.add('hidden');
        document.getElementById('app-screen').classList.remove('hidden');
        document.getElementById('user-display-email').innerText = user.email;
        loadDashboard();
      } else {
        alert("Dados incorretos! Use:\nE-mail: consumidor@econeck.com\nSenha: 123456");
      }
    }

    function handleLogout() {
      document.getElementById('auth-screen').classList.remove('hidden');
      document.getElementById('app-screen').classList.add('hidden');
      stopCameraScanner();
    }

    // ATUALIZAR DASHBOARD DO CONSUMIDOR
    function loadDashboard() {
      const user = getUserData();
      
      document.getElementById('user-points').innerText = user.points;
      document.getElementById('user-bottles-count').innerText = user.bottles;

      // Cálculo de vidro (aprox. 200g por garrafa long neck) e CO2
      const totalGlass = user.bottles * 0.20; 
      const totalCO2 = user.bottles * 0.15;

      document.getElementById('stat-glass').innerText = `${totalGlass.toFixed(1)} kg`;
      document.getElementById('stat-co2').innerText = `${totalCO2.toFixed(1)} kg`;

      renderHistory(user.history);
    }

    function renderHistory(history) {
      const tbody = document.getElementById('history-table-body');
      if (!history || history.length === 0) {
        tbody.innerHTML = `<tr><td colspan="4" class="p-4 text-center text-xs text-stone-400">Você ainda não devolveu garrafas. Vá até a aba "Entregar Garrafas" e pontue!</td></tr>`;
        return;
      }

      tbody.innerHTML = history.slice().reverse().map(item => `
        <tr class="border-b text-xs">
          <td class="p-3 text-stone-500">${item.date}</td>
          <td class="p-3 font-bold text-stone-800">${item.location}</td>
          <td class="p-3 font-bold text-emerald-700">${item.bottles} garrafa(s)</td>
          <td class="p-3 text-right font-black text-emerald-600">+${item.points} pts</td>
        </tr>
      `).join('');
    }

    // NAVEGAÇÃO ENTRE ABAS
    function switchTab(tab) {
      document.querySelectorAll('main > section').forEach(s => s.classList.add('hidden'));
      document.querySelectorAll('nav button').forEach(b => b.classList.remove('active-tab'));

      document.getElementById(`sec-${tab}`).classList.remove('hidden');
      document.getElementById(`tab-${tab}`).classList.add('active-tab');

      if (tab === 'recycle') startCameraScanner();
      else stopCameraScanner();
    }

    // LEITOR DE CÂMERA DE QR CODE
    function startCameraScanner() {
      if (!html5QrcodeScanner) {
        html5QrcodeScanner = new Html5QrcodeScanner("reader", { fps: 10, qrbox: 250 });
        html5QrcodeScanner.render(onScanSuccess);
      }
    }

    function stopCameraScanner() {
      if (html5QrcodeScanner) {
        html5QrcodeScanner.clear();
        html5QrcodeScanner = null;
      }
    }

    function onScanSuccess(decodedText) {
      // Simula leitura de um totem específico
      processRecycle(1, "Totem Bar Central (QR Code)");
      stopCameraScanner();
    }

    // SIMULAR DESCARTE NO TOTEM
    function simulateRecycle() {
      const input = document.getElementById('manual-bottles');
      const qty = parseInt(input.value);
      if (!qty || qty <= 0) return alert("Digite a quantidade de garrafas inseridas.");

      processRecycle(qty, "Totem Parceiro - Centro");
      input.value = "";
    }

    function processRecycle(qty, locationName) {
      let user = getUserData();
      const pointsEarned = qty * 10;

      user.bottles += qty;
      user.points += pointsEarned;
      user.history.push({
        date: new Date().toLocaleDateString('pt-BR') + ' ' + new Date().toLocaleTimeString('pt-BR', {hour: '2-digit', minute:'2-digit'}),
        location: locationName,
        bottles: qty,
        points: pointsEarned
      });

      saveUserData(user);
      alert(`🎉 SUCESSO!\nVocê descartou ${qty} garrafa(s) Long Neck.\nGanhou +${pointsEarned} EcoPoints!`);
      loadDashboard();
      switchTab('dashboard');
    }

    // RESGATE DE PRÊMIOS
    function redeemReward(rewardName, cost) {
      let user = getUserData();
      if (user.points < cost) {
        return alert(`Pontos insuficientes! Você precisa de ${cost} pts para resgatar "${rewardName}".`);
      }

      user.points -= cost;
      saveUserData(user);
      loadDashboard();
      alert(`🎟️ PRÊMIO RESGATADO COM SUCESSO!\nVocê resgatou: ${rewardName}.\nApresente o seu voucher no estabelecimento parceiro!`);
    }

    // Inicializar ícones
    lucide.createIcons();
  </script>
</body>
</html>
