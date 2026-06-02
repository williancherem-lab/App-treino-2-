# App-treino-2-<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover, user-scalable=no"/>
<meta name="theme-color" content="#FF6B35"/>
<meta name="apple-mobile-web-app-capable" content="yes"/>
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent"/>
<meta name="apple-mobile-web-app-title" content="TreinoPRO"/>
<meta name="mobile-web-app-capable" content="yes"/>
<link rel="manifest" href="manifest.json"/>
<link rel="icon" href="icon-192.svg"/>
<link rel="apple-touch-icon" href="icon-512.svg"/>
<title>Treino Inteligente PRO</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet"/>
<style>
:root {
  --orange: #FF6B35;
  --orange2: #FF9500;
  --green: #00D264;
  --blue: #0096FF;
  --bg: #0A0A0F;
  --card: rgba(255,255,255,0.04);
  --border: rgba(255,255,255,0.08);
  --text: #ffffff;
  --muted: rgba(255,255,255,0.45);
  --safe-top: env(safe-area-inset-top, 0px);
  --safe-bot: env(safe-area-inset-bottom, 0px);
}
* { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
html, body { height: 100%; background: var(--bg); color: var(--text); font-family: 'DM Sans', -apple-system, sans-serif; overflow: hidden; }

/* ── LAYOUT ── */
#app { display: flex; flex-direction: column; height: 100vh; height: 100dvh; }

/* ── HEADER ── */
#header {
  background: rgba(10,10,15,0.92);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--border);
  padding: calc(var(--safe-top) + 10px) 16px 10px;
  display: flex; align-items: center; justify-content: space-between;
  flex-shrink: 0; z-index: 50;
}
.logo { display:flex; align-items:center; gap:8px; }
.logo-text { font-family:'Bebas Neue',cursive; font-size:20px; letter-spacing:2px; color:var(--orange); }
.logo-badge { font-size:9px; background:linear-gradient(135deg,var(--orange),var(--orange2)); color:#fff; padding:2px 6px; border-radius:4px; font-weight:700; }
.live-dot { width:7px; height:7px; border-radius:50%; background:var(--green); box-shadow:0 0 8px var(--green); animation: pulse 2s infinite; }
@keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.5} }

/* ── SCROLL AREA ── */
#content {
  flex: 1; overflow-y: auto; overflow-x: hidden;
  -webkit-overflow-scrolling: touch;
  scroll-behavior: smooth;
  padding: 16px 14px calc(var(--safe-bot) + 80px);
}
#content::-webkit-scrollbar { display: none; }

/* ── BOTTOM NAV ── */
#nav {
  position: fixed; bottom: 0; left: 0; right: 0;
  padding-bottom: var(--safe-bot);
  background: rgba(10,10,15,0.95);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-top: 1px solid var(--border);
  display: flex; z-index: 50;
}
.nav-btn {
  flex: 1; background: none; border: none; cursor: pointer;
  display: flex; flex-direction: column; align-items: center;
  padding: 8px 4px; gap: 3px; transition: all 0.2s; position: relative;
}
.nav-btn.active { color: var(--orange); }
.nav-btn:not(.active) { color: rgba(255,255,255,0.35); }
.nav-btn .nav-icon { font-size: 18px; line-height: 1; }
.nav-btn .nav-label { font-size: 9px; font-weight: 600; letter-spacing: 0.4px; }
.nav-btn.active::after {
  content:''; position:absolute; top:0; left:25%; right:25%;
  height:2px; background:var(--orange); border-radius:0 0 2px 2px;
}

/* ── CARDS ── */
.card {
  background: var(--card); border: 1px solid var(--border);
  border-radius: 16px; padding: 16px; margin-bottom: 12px;
}
.card-orange { background: rgba(255,107,53,0.07); border-color: rgba(255,107,53,0.2); }
.card-green  { background: rgba(0,210,100,0.07);  border-color: rgba(0,210,100,0.25); }
.card-blue   { background: rgba(0,150,255,0.07);  border-color: rgba(0,150,255,0.2); }

/* ── STAT GRID ── */
.stat-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; margin-bottom: 12px; }
.stat-card { background:var(--card); border:1px solid var(--border); border-radius:14px; padding:14px; }
.stat-emoji { font-size:20px; margin-bottom:4px; }
.stat-val { font-family:'Bebas Neue',cursive; font-size:24px; letter-spacing:1px; }
.stat-label { font-size:10px; color:var(--muted); text-transform:uppercase; letter-spacing:0.8px; margin-top:2px; }
.stat-sub { font-size:10px; margin-top:3px; }

/* ── SECTION TITLE ── */
.sec-title { font-family:'Bebas Neue',cursive; font-size:26px; letter-spacing:3px; color:var(--orange); margin-bottom:4px; }
.sec-sub { font-size:12px; color:var(--muted); margin-bottom:16px; }

/* ── PROGRESS BAR ── */
.prog-wrap { margin: 6px 0; }
.prog-label { font-size:10px; color:var(--muted); margin-bottom:4px; }
.prog-track { background:rgba(255,255,255,0.08); border-radius:99px; height:7px; overflow:hidden; }
.prog-fill { height:100%; border-radius:99px; transition:width 0.8s cubic-bezier(.4,0,.2,1); }

/* ── INPUT ── */
.inp { width:100%; background:rgba(255,255,255,0.06); border:1px solid rgba(255,255,255,0.12); border-radius:10px; padding:10px 12px; color:#fff; font-size:15px; font-weight:600; font-family:'DM Sans',sans-serif; }
.inp:focus { outline:none; border-color:rgba(255,107,53,0.5); }
.inp-label { font-size:10px; color:var(--muted); margin-bottom:5px; text-transform:uppercase; letter-spacing:0.6px; }
.inp-group { margin-bottom:12px; }

/* ── BUTTONS ── */
.btn-primary { width:100%; padding:14px; background:linear-gradient(135deg,var(--orange),var(--orange2)); border:none; border-radius:14px; color:#fff; font-size:15px; font-weight:700; font-family:'DM Sans',sans-serif; cursor:pointer; letter-spacing:0.5px; active-transform:scale(0.98); }
.btn-primary:active { transform:scale(0.98); opacity:0.9; }
.btn-secondary { width:100%; padding:13px; background:rgba(255,255,255,0.06); border:1px solid rgba(255,255,255,0.1); border-radius:14px; color:#fff; font-size:14px; font-weight:600; font-family:'DM Sans',sans-serif; cursor:pointer; }
.btn-green { background:linear-gradient(135deg,#00D264,#00A84F); border:none; }

/* ── EXERCISE CARD ── */
.ex-card {
  background: var(--card); border: 1px solid var(--border);
  border-radius: 18px; overflow: hidden; margin-bottom: 12px;
  transition: border-color 0.3s;
}
.ex-card.done { background:rgba(0,210,100,0.06); border-color:rgba(0,210,100,0.3); }
.ex-header { display:flex; gap:12px; padding:14px; cursor:pointer; align-items:flex-start; }
.ex-svg-wrap { width:82px; height:68px; flex-shrink:0; border-radius:11px; overflow:hidden; border:1.5px solid rgba(255,255,255,0.1); background:#0d0d1f; }
.ex-info { flex:1; min-width:0; }
.ex-name { font-weight:700; font-size:15px; line-height:1.2; }
.ex-muscle { font-size:11px; font-weight:600; margin-top:3px; }
.ex-tags { display:flex; gap:5px; margin-top:8px; flex-wrap:wrap; }
.ex-tag { font-size:10px; background:rgba(255,107,53,0.13); color:var(--orange); padding:2px 8px; border-radius:99px; font-weight:600; }
.ex-chevron { color:rgba(255,255,255,0.25); font-size:14px; align-self:center; flex-shrink:0; transition:transform 0.2s; }
.ex-chevron.open { transform:rotate(180deg); }

.ex-body { display:none; padding:0 14px 14px; border-top:1px solid rgba(255,255,255,0.05); }
.ex-body.open { display:block; }
.ex-svg-big { width:100%; height:150px; border-radius:12px; overflow:hidden; border:1px solid rgba(255,255,255,0.08); background:#0d0d1f; margin:12px 0; }
.ex-tip { background:rgba(255,107,53,0.08); border-radius:10px; padding:10px; font-size:12px; color:rgba(255,255,255,0.75); line-height:1.5; margin-bottom:8px; }
.ex-err { background:rgba(255,50,50,0.06); border-radius:10px; padding:10px; font-size:12px; color:rgba(255,255,255,0.65); line-height:1.5; margin-bottom:10px; }

/* ── SERIES BUTTONS ── */
.series-wrap { display:flex; gap:8px; flex-wrap:wrap; margin:8px 0; }
.serie-btn { width:46px; height:46px; border-radius:10px; border:1.5px solid rgba(255,255,255,0.18); background:rgba(255,255,255,0.04); color:#fff; font-weight:700; font-size:14px; cursor:pointer; transition:all 0.2s; }
.serie-btn.done { background:linear-gradient(135deg,#00D264,#00A84F); border-color:transparent; }

/* ── CARDIO ── */
.cardio-grid { display:grid; grid-template-columns:repeat(5,1fr); gap:6px; margin-bottom:14px; }
.cardio-btn { background:rgba(255,255,255,0.05); border:1px solid rgba(255,255,255,0.1); border-radius:10px; padding:9px 3px; color:#fff; cursor:pointer; display:flex; flex-direction:column; align-items:center; gap:3px; transition:all 0.2s; }
.cardio-btn.active { background:linear-gradient(135deg,var(--orange),var(--orange2)); border-color:transparent; }
.cardio-icon { font-size:18px; }
.cardio-label { font-size:9px; font-weight:600; }

/* ── INPUT ROW ── */
.input-row { display:grid; grid-template-columns:1fr 1fr; gap:10px; margin-bottom:12px; }

/* ── CALC GRID ── */
.calc-grid { display:grid; grid-template-columns:repeat(3,1fr); gap:7px; }
.calc-cell { background:rgba(255,107,53,0.08); border:1px solid rgba(255,107,53,0.2); border-radius:10px; padding:10px 6px; text-align:center; }
.calc-kg { font-family:'Bebas Neue',cursive; font-size:20px; color:var(--orange); }
.calc-pct { font-size:9px; color:var(--muted); margin-top:2px; }

/* ── CHART ── */
.chart-wrap { display:flex; gap:5px; align-items:flex-end; height:70px; padding-top:20px; position:relative; }
.chart-bar-wrap { flex:1; display:flex; flex-direction:column; align-items:center; gap:3px; }
.chart-val { font-size:8px; color:var(--orange); font-weight:700; height:14px; display:flex; align-items:center; justify-content:center; }
.chart-bar { width:100%; border-radius:4px 4px 0 0; background:linear-gradient(180deg,var(--orange),var(--orange2)); min-height:3px; }
.chart-day { font-size:8px; color:var(--muted); }

/* ── AI TIPS ── */
.ai-tip { display:flex; gap:10px; background:var(--card); border:1px solid var(--border); border-radius:14px; padding:13px; margin-bottom:8px; transition:all 0.4s; }
.ai-tip.active { background:rgba(255,107,53,0.1); border-color:rgba(255,107,53,0.3); }
.ai-dot { font-size:9px; color:var(--orange); font-weight:700; margin-top:5px; }

/* ── TOAST ── */
#toast {
  position:fixed; top:80px; left:50%; transform:translateX(-50%) translateY(-20px);
  background:linear-gradient(135deg,#00D264,#00A84F);
  border-radius:16px; padding:14px 28px; text-align:center;
  box-shadow:0 20px 60px rgba(0,210,100,0.4); z-index:200;
  opacity:0; transition:all 0.4s; pointer-events:none; white-space:nowrap;
}
#toast.show { opacity:1; transform:translateX(-50%) translateY(0); }
#toast-icon { font-size:28px; }
#toast-text { font-family:'Bebas Neue',cursive; font-size:20px; letter-spacing:2px; margin-top:2px; }

/* ── INSTALL BANNER ── */
#install-banner {
  display:none; position:fixed; bottom:calc(70px + var(--safe-bot)); left:12px; right:12px;
  background:linear-gradient(135deg,rgba(255,107,53,0.95),rgba(255,149,0,0.95));
  border-radius:16px; padding:14px 16px; z-index:100;
  backdrop-filter:blur(10px); box-shadow:0 8px 32px rgba(255,107,53,0.4);
  flex-direction:column; gap:10px;
}
#install-banner.visible { display:flex; }
.install-row { display:flex; justify-content:space-between; align-items:center; gap:10px; }
.install-title { font-weight:700; font-size:14px; }
.install-sub { font-size:11px; opacity:0.85; }
.install-btns { display:flex; gap:8px; }
.install-ok { background:#fff; color:var(--orange); border:none; border-radius:10px; padding:8px 16px; font-weight:700; font-size:13px; cursor:pointer; }
.install-no { background:rgba(255,255,255,0.2); color:#fff; border:none; border-radius:10px; padding:8px 12px; font-size:12px; cursor:pointer; }

/* ── AMBIENT ── */
.ambient-top { position:fixed; top:-150px; right:-150px; width:350px; height:350px; background:radial-gradient(circle,rgba(255,107,53,0.1) 0%,transparent 70%); pointer-events:none; z-index:0; }
.ambient-bot { position:fixed; bottom:-150px; left:-150px; width:350px; height:350px; background:radial-gradient(circle,rgba(0,150,255,0.07) 0%,transparent 70%); pointer-events:none; z-index:0; }

/* ── UTILS ── */
.flex { display:flex; } .gap-8 { gap:8px; } .gap-10 { gap:10px; }
.items-center { align-items:center; } .justify-between { justify-content:space-between; }
.mt-8 { margin-top:8px; } .mt-12 { margin-top:12px; } .mt-16 { margin-top:16px; }
.mb-8 { margin-bottom:8px; } .mb-12 { margin-bottom:12px; }
.bold { font-weight:700; } .small { font-size:12px; } .muted { color:var(--muted); }
.orange { color:var(--orange); } .green { color:var(--green); } .blue { color:var(--blue); }
strong.o { color:var(--orange); } strong.g { color:var(--green); }

/* Haptic feel */
button:active { transform:scale(0.96); }
</style>
</head>
<body>
<div class="ambient-top"></div>
<div class="ambient-bot"></div>

<div id="app">
  <div id="header">
    <div class="logo">
      <span style="font-size:20px">⚡</span>
      <span class="logo-text">TREINO INTELIGENTE</span>
      <span class="logo-badge">PRO</span>
    </div>
    <div class="flex items-center gap-8">
      <div class="live-dot"></div>
      <span style="font-size:11px;color:var(--muted)">Ao vivo</span>
    </div>
  </div>

  <div id="content"></div>

  <nav id="nav">
    <button class="nav-btn active" onclick="showTab('dashboard')" id="nav-dashboard">
      <span class="nav-icon">📊</span><span class="nav-label">Dashboard</span>
    </button>
    <button class="nav-btn" onclick="showTab('A')" id="nav-A">
      <span class="nav-icon">💪</span><span class="nav-label">Treino A</span>
    </button>
    <button class="nav-btn" onclick="showTab('B')" id="nav-B">
      <span class="nav-icon">🚣</span><span class="nav-label">Treino B</span>
    </button>
    <button class="nav-btn" onclick="showTab('C')" id="nav-C">
      <span class="nav-icon">🦵</span><span class="nav-label">Treino C</span>
    </button>
    <button class="nav-btn" onclick="showTab('cardio')" id="nav-cardio">
      <span class="nav-icon">🏃</span><span class="nav-label">Cardio</span>
    </button>
    <button class="nav-btn" onclick="showTab('calc')" id="nav-calc">
      <span class="nav-icon">⚖️</span><span class="nav-label">Cargas</span>
    </button>
    <button class="nav-btn" onclick="showTab('ai')" id="nav-ai">
      <span class="nav-icon">🤖</span><span class="nav-label">IA</span>
    </button>
  </nav>
</div>

<div id="toast"><div id="toast-icon">🏆</div><div id="toast-text"></div></div>
<div id="install-banner">
  <div>
    <div class="install-title">⚡ Instalar Treino Inteligente PRO</div>
    <div class="install-sub">Adicione à tela inicial para acesso rápido sem internet</div>
  </div>
  <div class="install-btns">
    <button class="install-ok" onclick="installApp()">Instalar</button>
    <button class="install-no" onclick="dismissInstall()">Agora não</button>
  </div>
</div>

<script>
// ─── STATE ───────────────────────────────────────────────────────────────────
let state = JSON.parse(localStorage.getItem('treinopro') || 'null') || {
  tab: 'dashboard',
  profile: { weight:80, height:175, age:28, sex:'M', goalWeight:72, bodyFat:20, muscle:35 },
  checks: {},
  weights: {},
  completedWorkouts: [],
  cardioType: 'run',
  cardioTime: 30, cardioDist: 5, cardioWeight: 70,
  loadW: 0, loadReps: 0,
  aiIdx: 0,
};
let cardioCals = null;

function save() { localStorage.setItem('treinopro', JSON.stringify(state)); }

// ─── DATA ────────────────────────────────────────────────────────────────────
const EXERCISES = {
  A: [
    { id:'a1', name:'Supino Reto', muscle:'Peitoral Maior', sets:4, reps:12, rest:60, pct:70,
      tip:'Mantenha os cotovelos a 45° do corpo. Desça a barra até tocar levemente o peitoral.',
      errors:'Não arqueie excessivamente a lombar. Evite bater a barra no peito.', color:'#FF6B35',
      svg: supSVG },
    { id:'a2', name:'Supino Inclinado', muscle:'Peitoral Superior', sets:3, reps:10, rest:60, pct:65,
      tip:'Banco a 30-45°. Controle a descida em 3 segundos.',
      errors:'Não eleve os ombros. Mantenha as escápulas retraídas.', color:'#FF8C42',
      svg: supIncSVG },
    { id:'a3', name:'Crucifixo', muscle:'Peitoral Médio', sets:3, reps:15, rest:45, pct:55,
      tip:'Abra os braços em arco, como se abraçasse uma árvore grande.',
      errors:'Não bloqueie os cotovelos. Sinta o alongamento completo.', color:'#FFA45B',
      svg: crucSVG },
    { id:'a4', name:'Desenvolvimento Militar', muscle:'Deltóide Anterior', sets:4, reps:10, rest:60, pct:70,
      tip:'Pressione a barra verticalmente acima da cabeça. Core ativado.',
      errors:'Não incline o tronco para trás. Não bloqueie o pescoço.', color:'#FF6B35',
      svg: devSVG },
    { id:'a5', name:'Elevação Lateral', muscle:'Deltóide Lateral', sets:3, reps:15, rest:45, pct:50,
      tip:'Eleve os halteres até a altura dos ombros com leve rotação externa.',
      errors:'Não use impulso. Não eleve além dos ombros.', color:'#E85D04',
      svg: elevSVG },
    { id:'a6', name:'Tríceps Corda', muscle:'Tríceps Braquial', sets:3, reps:15, rest:45, pct:60,
      tip:'Cotovelos fixos ao lado do corpo. Extensão completa no final.',
      errors:'Não balance o tronco. Mantenha punhos neutros.', color:'#DC4B00',
      svg: tricSVG },
  ],
  B: [
    { id:'b1', name:'Puxada Frontal', muscle:'Grande Dorsal', sets:4, reps:12, rest:60, pct:70,
      tip:'Puxe a barra até o queixo, cotovelos apontando para baixo.',
      errors:'Não balance o tronco para trás. Não encurte o movimento.', color:'#0096FF',
      svg: puxSVG },
    { id:'b2', name:'Remada Curvada', muscle:'Rombóides / Dorsal', sets:4, reps:10, rest:60, pct:70,
      tip:'Tronco a 45°. Puxe a barra em direção ao abdômen.',
      errors:'Não arredonde a lombar. Mantenha o pescoço neutro.', color:'#0077CC',
      svg: remCurvSVG },
    { id:'b3', name:'Remada Baixa', muscle:'Trapézio / Rombóides', sets:3, reps:12, rest:60, pct:65,
      tip:'Sente ereto. Puxe o cabo até o abdômen, cotovelos atrás do corpo.',
      errors:'Não curve as costas. Não use somente os braços.', color:'#005FA3',
      svg: remBaixSVG },
    { id:'b4', name:'Rosca Direta', muscle:'Bíceps Braquial', sets:3, reps:12, rest:45, pct:65,
      tip:'Cotovelos fixos. Supine o punho no topo do movimento.',
      errors:'Não balance o tronco. Não traga os cotovelos para frente.', color:'#0096FF',
      svg: roscSVG },
    { id:'b5', name:'Rosca Martelo', muscle:'Braquial / Bíceps', sets:3, reps:12, rest:45, pct:60,
      tip:'Punho neutro durante todo o movimento. Controle a descida.',
      errors:'Não incline os ombros. Extensão completa na descida.', color:'#00B4D8',
      svg: roscMSVG },
  ],
  C: [
    { id:'c1', name:'Agachamento Livre', muscle:'Quadríceps / Glúteos', sets:4, reps:12, rest:90, pct:75,
      tip:'Pés na largura dos ombros. Desça até as coxas ficarem paralelas ao chão.',
      errors:'Não deixe os joelhos passarem da ponta dos pés. Não arredonde a lombar.', color:'#00D264',
      svg: agaSVG },
    { id:'c2', name:'Leg Press', muscle:'Quadríceps / Posteriores', sets:4, reps:15, rest:60, pct:70,
      tip:'Pés na largura dos quadris. Desça até 90° de flexão no joelho.',
      errors:'Não deixe os joelhos colapsarem. Não bloqueie totalmente os joelhos.', color:'#00B853',
      svg: legSVG },
    { id:'c3', name:'Cadeira Extensora', muscle:'Quadríceps', sets:3, reps:15, rest:45, pct:60,
      tip:'Extensão completa no topo. Controle lento na descida.',
      errors:'Não use impulso. Ajuste o banco corretamente para o joelho.', color:'#00A84F',
      svg: cadSVG },
    { id:'c4', name:'Mesa Flexora', muscle:'Isquiotibiais', sets:3, reps:12, rest:45, pct:60,
      tip:'Flexione até os calcanhares tocarem os glúteos. Controle a descida.',
      errors:'Não deixe o quadril levantar. Não use impulso.', color:'#009B3A',
      svg: mesSVG },
    { id:'c5', name:'Panturrilha em Pé', muscle:'Gastrocnêmio', sets:4, reps:20, rest:30, pct:65,
      tip:'Amplitude máxima. Segure 1 segundo no topo.',
      errors:'Não salte. Não curve os joelhos.', color:'#007A2E',
      svg: panSVG },
    { id
