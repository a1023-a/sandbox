# sandbox
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>财富沙盘 · 穿越经济周期</title>
<style>
:root{
  --ink:#17342e;
  --muted:#677972;
  --green:#246852;
  --green-deep:#153b30;
  --mint:#e7f1eb;
  --mint-2:#d9e9e0;
  --gold:#d5a454;
  --gold-soft:#f6ebd4;
  --paper:#f5f6f0;
  --white:#ffffff;
  --line:#e1e7df;
  --red:#b85649;
  --red-soft:#fbeae7;
  --shadow:0 14px 36px rgba(20,56,43,.07);
  --shadow-lg:0 24px 60px rgba(18,48,37,.14);
  --ease:cubic-bezier(.22,1,.36,1);
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  margin:0;
  background:
    radial-gradient(900px 420px at 88% -8%, rgba(36,104,82,.09), transparent 65%),
    radial-gradient(700px 360px at 8% 12%, rgba(213,164,84,.08), transparent 60%),
    var(--paper);
  color:var(--ink);
  font-family:Inter,-apple-system,BlinkMacSystemFont,"PingFang SC","Microsoft YaHei",sans-serif;
  -webkit-font-smoothing:antialiased;
}
button,input{font:inherit}
button{cursor:pointer;border:0;transition:transform .18s var(--ease),background-color .2s var(--ease),box-shadow .2s var(--ease),opacity .2s var(--ease),border-color .2s var(--ease)}
button:active:not(:disabled){transform:scale(.98)}

.shell{max-width:1120px;margin:auto;padding:24px 22px 68px}

/* Top bar */
.top{display:flex;align-items:center;justify-content:space-between;gap:12px;margin-bottom:22px}
.brand{display:inline-flex;align-items:center;gap:8px;font-weight:800;letter-spacing:2.2px;font-size:15px}
.brand-dot{width:8px;height:8px;border-radius:50%;background:var(--gold);box-shadow:0 0 0 4px rgba(213,164,84,.22)}
.top-right{display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.tag{font-size:12px;color:var(--muted);background:#ecf0ea;border:1px solid var(--line);padding:7px 12px;border-radius:999px}
.mini-btn{font-size:12px;font-weight:650;color:var(--green);background:var(--white);border:1px solid var(--line);padding:7px 13px;border-radius:999px}
.mini-btn:hover{border-color:#bfd0c6;background:var(--mint)}

/* Panels & motion */
.panel{display:none}
.panel.active{display:block;animation:panelIn .34s var(--ease) both}
@keyframes panelIn{
  from{opacity:0;transform:translateY(10px)}
  to{opacity:1;transform:translateY(0)}
}

/* Hero */
.hero{
  background:linear-gradient(125deg,#13382d 0%,#23654f 58%,#2d785e 100%);
  color:#fff;
  border-radius:26px;
  padding:48px 46px;
  position:relative;
  overflow:hidden;
  box-shadow:var(--shadow-lg);
}
.hero::before{
  content:"";
  position:absolute;
  width:420px;height:420px;
  border:1px solid rgba(255,255,255,.15);
  border-radius:50%;
  right:-85px;top:-175px;
  box-shadow:0 0 0 42px rgba(255,255,255,.05),0 0 0 88px rgba(255,255,255,.03);
  pointer-events:none;
}
.hero::after{
  content:"";
  position:absolute;
  inset:0;
  background:radial-gradient(circle at 18% 85%, rgba(213,164,84,.16), transparent 45%);
  pointer-events:none;
}
.eyebrow{position:relative;font-size:12px;letter-spacing:3px;color:#e3c892;font-weight:650}
.hero h1{position:relative;font-size:clamp(32px,5vw,50px);margin:14px 0 12px;letter-spacing:3px;line-height:1.12}
.hero p{position:relative;color:#dce9e1;line-height:1.85;margin:0;max-width:580px;font-size:15px}
.hero-bottom{position:relative;display:flex;gap:14px;align-items:center;margin-top:30px;flex-wrap:wrap}

.primary{
  background:linear-gradient(180deg,#dfb364,#cf9c49);
  color:#1f3229;
  padding:13px 26px;
  border-radius:13px;
  font-weight:750;
  box-shadow:0 8px 20px rgba(207,156,73,.28);
}
.primary:hover:not(:disabled){transform:translateY(-2px);box-shadow:0 12px 24px rgba(207,156,73,.36)}
.primary:disabled{opacity:.42;cursor:not-allowed;box-shadow:none}

.secondary{
  background:#edf1eb;
  color:var(--ink);
  padding:12px 20px;
  border-radius:12px;
  font-weight:650;
  border:1px solid #dde4da;
}
.secondary:hover:not(:disabled){background:#e2e8df}

.ghost{
  background:rgba(255,255,255,.12);
  color:#fff;
  padding:13px 20px;
  border-radius:13px;
  border:1px solid rgba(255,255,255,.28);
  backdrop-filter:blur(6px);
}
.ghost:hover{background:rgba(255,255,255,.2)}

/* Cards & grids */
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin:20px 0}
.stat,.card{
  background:var(--white);
  border:1px solid var(--line);
  border-radius:20px;
  padding:22px;
  box-shadow:var(--shadow);
}
.stat small{color:var(--muted);font-size:12.5px}
.stat strong{display:block;font-size:25px;margin-top:8px;letter-spacing:.3px;font-variant-numeric:tabular-nums}
.stat-sub{display:block;margin-top:6px;font-size:12px;color:var(--green)}

.section-title{font-size:20px;margin:32px 0 14px;letter-spacing:.4px}
.steps{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}
.step{
  background:var(--white);
  border:1px solid var(--line);
  padding:22px;
  border-radius:18px;
  box-shadow:var(--shadow);
  transition:transform .22s var(--ease),border-color .22s var(--ease);
}
.step:hover{transform:translateY(-3px);border-color:#c9d8cf}
.step b{display:inline-block;font-size:12px;color:#9b6d22;background:var(--gold-soft);padding:4px 10px;border-radius:999px;margin-bottom:12px;letter-spacing:1px}
.step h3{margin:0 0 8px;font-size:17px}
.step p{font-size:13.5px;color:var(--muted);line-height:1.75;margin:0}

.disclaimer{font-size:12px;color:#85928c;text-align:center;margin-top:26px;line-height:1.75}

/* Stepper & page head */
.progress{display:flex;gap:8px;margin:0 0 22px}
.progress span{height:6px;flex:1;background:#dfe6de;border-radius:999px;overflow:hidden;position:relative}
.progress span.on{background:linear-gradient(90deg,var(--green),#388c70)}
.page-head{display:flex;align-items:flex-end;justify-content:space-between;gap:14px;margin:18px 0 20px}
.page-head h2{margin:0;font-size:clamp(22px,3vw,28px);letter-spacing:.3px}
.page-head p{margin:7px 0 0;color:var(--muted);font-size:14px}
.pill{background:var(--mint);color:var(--green);border:1px solid #cce0d4;padding:7px 13px;border-radius:999px;font-size:12px;font-weight:650;white-space:nowrap}

/* Quiz */
.question{padding:22px 0;border-bottom:1px solid var(--line)}
.question:first-child{padding-top:4px}
.question:last-child{border:0;padding-bottom:4px}
.question h3{font-size:16px;margin:0 0 14px;line-height:1.5}
.options{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}
.option{
  display:flex;align-items:center;gap:10px;
  padding:14px 15px;border:1px solid var(--line);border-radius:13px;
  background:var(--white);text-align:left;color:var(--ink);font-size:14px;
}
.option:hover{border-color:#bdd0c5;background:#f8fbf9}
.option .opt-key{
  width:24px;height:24px;border-radius:8px;flex-shrink:0;
  display:grid;place-items:center;font-size:12px;font-weight:700;
  background:#eff3ee;color:var(--muted);
}
.option.selected{
  border-color:var(--green);
  background:var(--mint);
  box-shadow:inset 0 0 0 1px var(--green);
}
.option.selected .opt-key{background:var(--green);color:#fff}

.actions{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-top:22px;flex-wrap:wrap}

/* Profile */
.profile{
  display:flex;gap:18px;align-items:center;
  background:linear-gradient(135deg,var(--mint),#eff6f1);
  border:1px solid #cde0d4;
  border-radius:18px;padding:20px 22px;margin-bottom:18px;
}
.profile .badge{
  width:56px;height:56px;border-radius:16px;background:#fff;
  display:grid;place-items:center;font-size:28px;flex-shrink:0;
  box-shadow:0 6px 16px rgba(23,52,46,.08);
}
.profile h3{margin:0 0 5px;font-size:19px}
.profile p{margin:0;color:#4a6359;font-size:13.5px;line-height:1.65}

/* Macro & Allocation */
.macro-grid{display:grid;grid-template-columns:1.22fr .88fr;gap:14px}
.macro{
  background:linear-gradient(135deg,#ecf3ed,#e2ede5);
  border:1px solid #d5e3d8;
  border-radius:20px;padding:24px;
}
.macro-tag{display:inline-block;font-size:11px;font-weight:700;letter-spacing:1.2px;color:var(--green);background:#fff;padding:4px 10px;border-radius:999px;margin-bottom:10px}
.macro h3{margin:0 0 10px;font-size:21px}
.macro p{line-height:1.82;color:#475d54;font-size:14px;margin:0}
.indicators{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.indicator{background:var(--white);border:1px solid var(--line);border-radius:15px;padding:15px 16px;box-shadow:var(--shadow)}
.indicator small{color:var(--muted);font-size:12px}
.indicator b{display:block;margin-top:6px;font-size:15px}

.alloc-head{display:flex;justify-content:space-between;align-items:flex-end;gap:12px;margin:24px 0 12px;flex-wrap:wrap}
.alloc-tools{display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.total{
  font-weight:800;font-size:14px;padding:7px 14px;border-radius:999px;
  background:var(--mint);color:var(--green);border:1px solid #c6ddd0;
  font-variant-numeric:tabular-nums;
}
.total.bad{background:var(--red-soft);color:var(--red);border-color:#efc7c1}

/* Live exposure bar */
.exposure-card{
  background:var(--white);border:1px solid var(--line);border-radius:16px;
  padding:14px 18px;margin-bottom:14px;box-shadow:var(--shadow);
}
.exposure-top{display:flex;justify-content:space-between;align-items:center;gap:10px;font-size:12.5px;margin-bottom:10px;flex-wrap:wrap}
.exposure-legend{display:flex;gap:14px;color:var(--muted);flex-wrap:wrap}
.exposure-legend span{display:inline-flex;align-items:center;gap:6px}
.exposure-legend i{width:9px;height:9px;border-radius:3px;display:inline-block}
.stack-bar{height:11px;border-radius:999px;background:#eef2ec;overflow:hidden;display:flex}
.stack-seg{height:100%;transition:width .25s var(--ease)}

.asset-list{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.asset{
  border:1px solid var(--line);background:var(--white);border-radius:16px;
  padding:15px 16px;box-shadow:var(--shadow);
  transition:border-color .2s var(--ease),box-shadow .2s var(--ease);
}
.asset:hover{border-color:#c8d8ce}
.asset.active-asset{border-color:#b5cfc0;background:linear-gradient(180deg,#ffffff,#fbfdfb)}
.asset-top{display:flex;justify-content:space-between;align-items:flex-start;gap:12px}
.asset-name{font-weight:750;font-size:14.5px;display:flex;align-items:center;gap:7px}
.asset-cat{font-size:11px;padding:2px 8px;border-radius:999px;font-weight:600}
.cat-def{background:#e7f2ec;color:#236852}
.cat-eq{background:#fdf0d8;color:#986719}
.cat-alt{background:#eef0f6;color:#4a5875}
.asset-desc{font-size:12px;color:var(--muted);margin-top:4px;line-height:1.45}
.asset-input-wrap{display:flex;align-items:center;gap:4px;flex-shrink:0}
.asset input[type="number"]{
  width:68px;border:1px solid #d4dcd3;border-radius:10px;
  padding:7px 8px;text-align:right;color:var(--ink);font-weight:750;font-size:14px;
  font-variant-numeric:tabular-nums;background:#fafbf9;
}
.asset input[type="number"]:focus{outline:none;border-color:var(--green);background:#fff;box-shadow:0 0 0 3px rgba(36,104,82,.12)}
.asset-input-wrap em{font-size:12px;color:var(--muted);font-style:normal;font-weight:600}

.asset-slider-row{display:flex;align-items:center;gap:10px;margin-top:12px}
input[type="range"]{
  flex:1;accent-color:var(--green);height:6px;border-radius:999px;
  background:#e6ece5;cursor:pointer;margin:0;
}
.quick-nudge{
  font-size:11px;font-weight:700;color:var(--muted);background:#f2f5f0;
  border:1px solid #e1e7df;border-radius:7px;padding:3px 7px;
}
.quick-nudge:hover{color:var(--green);background:var(--mint);border-color:#c6ddd0}

/* Event & Dice */
.event-box{text-align:center;padding:34px 24px}
.dice-stage{display:inline-grid;place-items:center;width:96px;height:96px;border-radius:26px;background:linear-gradient(145deg,#fafbf8,#edf2ec);border:1px solid #dce4da;box-shadow:inset 0 1px 0 #fff,0 10px 24px rgba(23,52,46,.08);margin:6px auto 12px}
.dice{font-size:56px;line-height:1;user-select:none}
.dice.rolling{animation:diceSpin .45s linear infinite}
@keyframes diceSpin{
  0%{transform:rotate(0deg) scale(1)}
  50%{transform:rotate(14deg) scale(1.12)}
  100%{transform:rotate(0deg) scale(1)}
}
.event-result{
  background:#f7f3e8;border:1px solid #ebe1c8;border-radius:16px;
  padding:18px 22px;margin:16px auto;max-width:640px;line-height:1.8;font-size:14.5px;color:#3d4942;
}
.year-summary{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-top:20px;text-align:left}
.year-summary>div{background:#f5f8f5;border:1px solid #e5ece4;padding:16px;border-radius:14px}
.year-summary small{color:var(--muted);font-size:12px}
.year-summary b{display:block;font-size:21px;margin-top:6px;font-variant-numeric:tabular-nums}

/* Chart & Tables */
.chart-wrap{
  margin:18px 0 8px;
  background:#fafcf9;border:1px solid #e3eae2;border-radius:16px;padding:16px;
}
.chart-head{display:flex;justify-content:space-between;align-items:center;gap:10px;font-size:12px;color:var(--muted);margin-bottom:8px;flex-wrap:wrap}
.chart-legend{display:flex;gap:14px;align-items:center}
.chart-legend span{display:inline-flex;align-items:center;gap:6px}
.line-sample{width:14px;height:2.5px;border-radius:999px;display:inline-block}
svg.line-chart{width:100%;height:210px;display:block;overflow:visible}

.table-wrap{overflow:auto;margin-top:12px}
.history{width:100%;border-collapse:collapse;font-size:13.5px}
.history th,.history td{padding:13px 12px;border-bottom:1px solid var(--line);text-align:right;white-space:nowrap;font-variant-numeric:tabular-nums}
.history th:first-child,.history td:first-child{text-align:left}
.history th{color:var(--muted);font-weight:650;font-size:12px;background:#fafbf9}
.positive{color:#1f7a56;font-weight:700}
.negative{color:var(--red);font-weight:700}

/* Final */
.final-hero{
  background:linear-gradient(125deg,#13382d 0%,#23654f 62%,#2e7a60 100%);
  color:#fff;padding:32px;border-radius:22px;box-shadow:var(--shadow-lg);
}
.final-hero small{color:#cde0d4;letter-spacing:.8px}
.final-hero h2{font-size:clamp(32px,5vw,44px);margin:8px 0 10px;font-variant-numeric:tabular-nums}
.final-hero p{margin:0;color:#e0ede5;line-height:1.75;max-width:680px;font-size:14.5px}
.final-badges{display:flex;gap:8px;flex-wrap:wrap;margin-top:16px}
.final-badge{font-size:12px;padding:5px 12px;border-radius:999px;background:rgba(255,255,255,.14);border:1px solid rgba(255,255,255,.22);color:#fff}

.final-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin-top:14px}
.final-grid .stat{box-shadow:var(--shadow)}
.final-grid strong{font-size:23px}

.barrow{display:grid;grid-template-columns:108px 1fr 96px;gap:12px;align-items:center;margin:13px 0;font-size:13.5px;font-variant-numeric:tabular-nums}
.bar{height:10px;background:#edf1eb;border-radius:999px;overflow:hidden}
.bar i{display:block;height:100%;background:linear-gradient(90deg,var(--green),#36886c);border-radius:999px;transition:width .45s var(--ease)}
.barrow b{text-align:right}

/* Modal */
.modal-backdrop{
  position:fixed;inset:0;background:rgba(15,34,27,.46);backdrop-filter:blur(5px);
  display:none;align-items:center;justify-content:center;padding:20px;z-index:100;
}
.modal-backdrop.open{display:flex;animation:fadeIn .2s ease}
@keyframes fadeIn{from{opacity:0}to{opacity:1}}
.modal{
  background:var(--white);border:1px solid var(--line);border-radius:22px;
  max-width:540px;width:100%;padding:26px;box-shadow:var(--shadow-lg);
  animation:modalUp .26s var(--ease);
}
@keyframes modalUp{from{opacity:0;transform:translateY(12px) scale(.98)}to{opacity:1;transform:translateY(0) scale(1)}}
.modal-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:14px}
.modal-head h3{margin:0;font-size:19px}
.close-x{width:32px;height:32px;border-radius:10px;background:#f0f4ef;color:var(--ink);font-size:16px;font-weight:700}
.close-x:hover{background:#e3e9e2}
.modal-list{margin:0;padding-left:18px;color:#465b52;line-height:1.85;font-size:14px}
.modal-list li+li{margin-top:8px}
.modal-foot{display:flex;justify-content:flex-end;margin-top:22px}

.toast{
  position:fixed;bottom:24px;left:50%;transform:translateX(-50%) translateY(16px);
  background:#17342e;color:#fff;padding:10px 18px;border-radius:999px;font-size:13px;
  box-shadow:var(--shadow-lg);opacity:0;pointer-events:none;transition:opacity .22s ease,transform .22s var(--ease);z-index:120;
}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0)}

@media(max-width:760px){
  .shell{padding:18px 14px 48px}
  .hero{padding:34px 24px;border-radius:22px}
  .stats,.steps,.macro-grid,.asset-list,.final-grid{grid-template-columns:1fr}
  .options{grid-template-columns:1fr}
  .page-head{align-items:flex-start;flex-direction:column}
  .year-summary{grid-template-columns:1fr}
  .stat strong{font-size:21px}
  .barrow{grid-template-columns:88px 1fr 84px;gap:8px;font-size:12.5px}
}
</style>
</head>
<body>
<div class="shell">
  <header class="top">
    <div class="brand"><span class="brand-dot"></span>WEALTH <span>·</span> LAB</div>
    <div class="top-right">
      <div class="tag">投资教育模拟器 · V2</div>
      <button class="mini-btn" onclick="openRules()">玩法说明</button>
    </div>
  </header>

  <!-- 首页 -->
  <section id="home" class="panel active">
    <div class="hero">
      <div class="eyebrow">WEALTH SANDBOX / 01</div>
      <h1>财富沙盘</h1>
      <p>穿越五年经济周期，在复苏、繁荣、滞胀与衰退之间动态调仓。体验宏观环境与突发事件如何影响组合净值，找到属于你的风险节奏。</p>
      <div class="hero-bottom">
        <button class="primary" onclick="startGame()">开启风险测评 →</button>
        <button class="ghost" onclick="openRules()">了解游戏规则</button>
      </div>
    </div>

    <div class="stats">
      <div class="stat">
        <small>初始模拟本金</small>
        <strong>¥1,000,000</strong>
        <span class="stat-sub">全额可用模拟资金</span>
      </div>
      <div class="stat">
        <small>模拟投资周期</small>
        <strong>5 年</strong>
        <span class="stat-sub">逐年审视宏观与仓位</span>
      </div>
      <div class="stat">
        <small>可选资产类别</small>
        <strong>10 类</strong>
        <span class="stat-sub">覆盖固收、权益、商品与另类</span>
      </div>
    </div>

    <h2 class="section-title">你的五年旅程</h2>
    <div class="steps">
      <div class="step">
        <b>01 / 风险测评</b>
        <h3>认识自己</h3>
        <p>完成 4 道偏好选择题，生成风险画像与一套可随时调整的初始参考仓位。</p>
      </div>
      <div class="step">
        <b>02 / 穿越周期</b>
        <h3>动态配置</h3>
        <p>观察每年宏观指标与周期阶段，在 10 类资产间分配 100% 仓位并掷骰子迎击市场事件。</p>
      </div>
      <div class="step">
        <b>03 / 检阅终局</b>
        <h3>复盘策略</h3>
        <p>通过净值曲线、最大回撤与年度明细，复盘自己在逆风与顺风中的决策表现。</p>
      </div>
    </div>

    <div class="disclaimer">本作品仅用于投资概念学习与策略交互体验，所有周期参数、收益表现及事件均为虚构模拟，不构成任何投资建议。</div>
  </section>

  <!-- 风险测评 -->
  <section id="quiz" class="panel">
    <div class="progress"><span class="on"></span><span></span><span></span></div>
    <div class="page-head">
      <div>
        <h2>风险承受能力测评</h2>
        <p>没有标准答案，按你面对波动时的真实倾向作答即可。</p>
      </div>
      <span class="pill" id="quizProgressPill">已答 0 / 4 题</span>
    </div>
    <div class="card" id="questions"></div>
    <div class="actions">
      <button class="secondary" onclick="goHome()">返回首页</button>
      <button class="primary" id="quizNext" onclick="finishQuiz()" disabled>查看我的风险画像 →</button>
    </div>
  </section>

  <!-- 风险画像 -->
  <section id="profile" class="panel">
    <div class="progress"><span class="on"></span><span class="on"></span><span></span></div>
    <div class="page-head">
      <div>
        <h2>你的风险画像</h2>
        <p>基于测评得分生成的初始参考组合，进入每年后仍可自由调仓。</p>
      </div>
      <span class="pill">测评完成</span>
    </div>
    <div class="profile">
      <div class="badge" id="profileIcon">🌿</div>
      <div>
        <h3 id="profileName">稳健型</h3>
        <p id="profileDesc"></p>
      </div>
    </div>
    <div class="card">
      <h3>初始参考资产配置</h3>
      <p style="color:var(--muted);font-size:13px;margin-top:4px">各资产权重合计 100%，第一年默认以此为起点。</p>
      <div id="profileBars"></div>
    </div>
    <div class="actions">
      <button class="secondary" onclick="show('quiz')">重新测评</button>
      <button class="primary" onclick="beginYears()">进入第一年 →</button>
    </div>
  </section>

  <!-- 年度配置 -->
  <section id="year" class="panel">
    <div class="progress"><span class="on"></span><span class="on"></span><span class="on"></span></div>
    <div class="page-head">
      <div>
        <h2 id="yearTitle">第一年 · 温和复苏</h2>
        <p id="yearSub">当前可用资金：<strong id="yearWealthLabel">¥1,000,000</strong> · 先读懂宏观环境，再分配仓位。</p>
      </div>
      <span class="pill" id="yearPill">YEAR 1 / 5</span>
    </div>

    <div class="macro-grid">
      <div class="macro">
        <span class="macro-tag">MACRO REGIME</span>
        <h3 id="macroTitle">温和复苏</h3>
        <p id="macroText"></p>
      </div>
      <div class="indicators" id="indicators"></div>
    </div>

    <div class="alloc-head">
      <div>
        <h3 style="margin:0;font-size:18px">调整你的资产组合</h3>
        <small style="color:var(--muted)">拖动滑块或输入比例，使 10 类资产总和恰好为 100%</small>
      </div>
      <div class="alloc-tools">
        <button class="mini-btn" onclick="normalizeAllocation()">按比例归 100%</button>
        <div class="total" id="totalPct">合计 100%</div>
      </div>
    </div>

    <div class="exposure-card">
      <div class="exposure-top">
        <div class="exposure-legend">
          <span><i style="background:#246852"></i>防御/固收类 <b id="expDef">0%</b></span>
          <span><i style="background:#d5a454"></i>权益/成长类 <b id="expEq">0%</b></span>
          <span><i style="background:#66789c"></i>商品/另类类 <b id="expAlt">0%</b></span>
        </div>
        <span id="allocHint" style="color:var(--green);font-weight:650">仓位已就绪</span>
      </div>
      <div class="stack-bar">
        <div class="stack-seg" id="barDef" style="width:0%;background:#246852"></div>
        <div class="stack-seg" id="barEq" style="width:0%;background:#d5a454"></div>
        <div class="stack-seg" id="barAlt" style="width:0%;background:#66789c"></div>
      </div>
    </div>

    <div class="asset-list" id="assets"></div>

    <div class="actions">
      <button class="secondary" onclick="resetAllocation()">恢复参考配置</button>
      <button class="primary" id="rollBtn" onclick="rollEvent()">确认配置，掷骰子 →</button>
    </div>
  </section>

  <!-- 年度事件揭晓 -->
  <section id="event" class="panel">
    <div class="page-head">
      <div>
        <h2 id="eventTitle">第 1 年 · 市场事件</h2>
        <p>宏观底色叠加突发事件，看看这一年组合表现如何。</p>
      </div>
      <span class="pill" id="eventYear">YEAR 1</span>
    </div>
    <div class="card event-box">
      <div style="color:var(--muted);font-size:12.5px;letter-spacing:.6px">年度运势骰子</div>
      <div class="dice-stage"><div class="dice" id="dice">🎲</div></div>
      <h2 id="eventName" style="margin:6px 0 8px;font-size:24px">市场风向正在揭晓…</h2>
      <div class="event-result" id="eventText"></div>
      <div class="year-summary" id="yearResult"></div>
    </div>
    <div class="actions">
      <button class="secondary" onclick="show('year')">查看本年配置</button>
      <button class="primary" id="toRecapBtn" onclick="showRecap()">查看年度复盘 →</button>
    </div>
  </section>

  <!-- 年度复盘 -->
  <section id="recap" class="panel">
    <div class="page-head">
      <div>
        <h2 id="recapTitle">第 1 年 · 年度复盘</h2>
        <p>每一次涨跌都是仓位结构与市场环境的碰撞。</p>
      </div>
      <span class="pill">年度报告</span>
    </div>
    <div class="card">
      <div class="year-summary" id="recapStats"></div>
      <div class="chart-wrap">
        <div class="chart-head">
          <span>模拟净值曲线（含初始本金参考线）</span>
          <div class="chart-legend">
            <span><i class="line-sample" style="background:var(--green)"></i>组合资产</span>
            <span><i class="line-sample" style="background:#c49a52"></i>初始 ¥1,000,000</span>
          </div>
        </div>
        <div id="recapChart"></div>
      </div>
      <h3 style="margin:22px 0 6px;font-size:16px">历年表现明细</h3>
      <div class="table-wrap">
        <table class="history">
          <thead>
            <tr><th>年份</th><th>市场环境</th><th>年度事件</th><th>年度收益</th><th>期末资产</th></tr>
          </thead>
          <tbody id="historyBody"></tbody>
        </table>
      </div>
    </div>
    <div class="actions">
      <button class="secondary" onclick="show('year')">返回当前年度</button>
      <button class="primary" id="nextYearBtn" onclick="nextYear()">进入下一年 →</button>
    </div>
  </section>

  <!-- 终局报告 -->
  <section id="final" class="panel">
    <div class="page-head">
      <div>
        <h2>五年投资终局</h2>
        <p>五轮周期走完，来看看你的配置策略与风险控制。</p>
      </div>
      <span class="pill">FINAL REPORT</span>
    </div>

    <div class="final-hero">
      <small>五年后 · 模拟总资产</small>
      <h2 id="finalValue">¥0</h2>
      <p id="finalSentence"></p>
      <div class="final-badges" id="finalBadges"></div>
    </div>

    <div class="final-grid">
      <div class="stat">
        <small>累计收益率</small>
        <strong id="finalReturn">0%</strong>
        <span class="stat-sub" id="finalAnnualSub">年化 0%</span>
      </div>
      <div class="stat">
        <small>模拟最大回撤</small>
        <strong id="finalDrawdown">0%</strong>
        <span class="stat-sub">峰值到谷底最大跌幅</span>
      </div>
      <div class="stat">
        <small>资产增减金额</small>
        <strong id="finalGain">¥0</strong>
        <span class="stat-sub" id="finalBestYear">最佳年份 —</span>
      </div>
    </div>

    <div class="card" style="margin-top:15px">
      <h3 style="margin:0 0 4px;font-size:17px">五年净值走势</h3>
      <div class="chart-wrap">
        <div class="chart-head">
          <span>Year 0 至 Year 5 资产变化</span>
          <div class="chart-legend">
            <span><i class="line-sample" style="background:var(--green)"></i>组合资产</span>
            <span><i class="line-sample" style="background:#c49a52"></i>初始 ¥1,000,000</span>
          </div>
        </div>
        <div id="finalChart"></div>
      </div>

      <h3 style="margin:24px 0 8px;font-size:17px">各年末资产对比</h3>
      <div id="finalBars"></div>

      <div class="table-wrap" style="margin-top:20px">
        <table class="history">
          <thead>
            <tr><th>年份</th><th>市场环境</th><th>年度事件</th><th>年度收益</th><th>期末资产</th></tr>
          </thead>
          <tbody id="finalHistory"></tbody>
        </table>
      </div>
    </div>

    <div class="disclaimer">模拟结果由预设周期参数、事件修正及随机扰动生成，仅供学习与交互展示，不代表真实投资表现。</div>
    <div class="actions">
      <button class="secondary" onclick="copySummary()">复制终局摘要</button>
      <div style="display:flex;gap:10px;flex-wrap:wrap">
        <button class="secondary" onclick="goHome()">返回首页</button>
        <button class="primary" onclick="restart()">再玩一次 ↻</button>
      </div>
    </div>
  </section>
</div>

<!-- 规则弹窗 -->
<div class="modal-backdrop" id="rulesModal" onclick="handleBackdropClick(event)">
  <div class="modal" role="dialog" aria-modal="true" aria-labelledby="rulesTitle">
    <div class="modal-head">
      <h3 id="rulesTitle">财富沙盘 · 游戏规则</h3>
      <button class="close-x" onclick="closeRules()" aria-label="关闭">✕</button>
    </div>
    <ol class="modal-list">
      <li><strong>初始资金与周期：</strong>从 <strong>¥1,000,000</strong> 起步，依次经历 <strong>5 个模拟年度</strong>，每年对应不同的宏观经济阶段。</li>
      <li><strong>风险测评与参考仓位：</strong>完成 4 道测评题后会得到风险画像与初始比例；每一年你都可以自由调整 10 类资产，但总和必须为 <strong>100%</strong>。</li>
      <li><strong>事件掷骰与收益结算：</strong>确认配置后掷骰子触发年度市场事件，组合收益由资产基准属性、当期宏观周期、事件修正以及适度随机波动共同决定。</li>
      <li><strong>终局复盘：</strong>五年结束后将展示累计收益、年化收益、最大回撤、净值曲线与逐年明细。</li>
    </ol>
    <div class="modal-foot">
      <button class="primary" onclick="closeRules()">我知道了</button>
    </div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
// cat: 'def' (防御/固收), 'eq' (权益/成长), 'alt' (商品/另类)
const assets = [
  ['现金及货币类', '高流动性、低波动，在避险与高利率期具防御价值', 0.025, 'def'],
  ['债券类', '以票息与久期表现为主，对利率与通胀变化敏感', 0.045, 'def'],
  ['黄金', '常受实际利率、避险情绪与通胀预期驱动', 0.055, 'alt'],
  ['A股权益', '受国内经济景气、政策节奏与风险偏好影响', 0.085, 'eq'],
  ['港股权益', '估值弹性较高，受流动性与外部环境影响显著', 0.090, 'eq'],
  ['美股权益', '受海外经济、科技与企业盈利驱动，波动特征鲜明', 0.090, 'eq'],
  ['商品', '与全球供需、能源原材料及通胀周期高度相关', 0.065, 'alt'],
  ['REITs', '依赖底层物业租金现金流与利率水平', 0.060, 'alt'],
  ['可转债', '兼具债券底线与正股弹性，适合震荡与结构行情', 0.060, 'eq'],
  ['另类策略', '依赖策略alpha与低相关性，表现分散', 0.055, 'alt']
];

const questions = [
  {
    q: '如果你的投资组合在一个月内下跌 10%，你更可能？',
    a: ['立即卖出，避免进一步损失', '卖出一部分，降低风险', '暂时持有，观察后续变化', '考虑补仓，等待长期修复'],
    s: [1, 2, 3, 4]
  },
  {
    q: '这笔资金预计多久不会动用？',
    a: ['1 年以内', '1—3 年', '3—5 年', '5 年以上'],
    s: [1, 2, 3, 4]
  },
  {
    q: '在投资目标上，你更看重哪一项？',
    a: ['本金安全和随时取用', '收益稳定，接受小幅波动', '争取较高收益，能接受明显波动', '长期回报，能承受较大回撤'],
    s: [1, 2, 3, 4]
  },
  {
    q: '假设有两种方案摆在面前，你更倾向于？',
    a: ['收益较低但基本稳定', '收益适中、波动可控', '收益较高但可能亏损', '追求高回报，接受较大不确定性'],
    s: [1, 2, 3, 4]
  }
];

const profiles = [
  {name: '保守型', icon: '🛡️', desc: '你更重视资金安全与流动性，倾向于用较高比例的现金与固收平滑波动。', w: [35, 30, 5, 5, 3, 4, 3, 5, 5, 5]},
  {name: '稳健型', icon: '🌿', desc: '你希望在控制回撤的同时争取稳步增值，重视多类资产的均衡搭配。', w: [20, 25, 8, 10, 6, 8, 5, 6, 7, 5]},
  {name: '平衡型', icon: '⚖️', desc: '你能够接受适度起伏，希望在防御底线与成长弹性之间取得平衡。', w: [10, 18, 8, 16, 9, 12, 7, 7, 7, 6]},
  {name: '成长型', icon: '🚀', desc: '你愿意承担较高波动以换取长期资本增值，更看重权益与进攻仓位。', w: [5, 10, 7, 20, 12, 17, 8, 5, 8, 8]}
];

const cycles = [
  {name: '温和复苏', text: '经济活动逐步回暖，企业盈利预期改善，市场风险偏好有所回升。复苏过程仍可能反复，适合关注资产之间的分散与平衡。', g: 'GDP +3.2%', i: '通胀温和', r: '利率平稳', m: '信心回升', adj: [0, .005, .005, .035, .025, .03, .015, .01, .015, .01]},
  {name: '扩张繁荣', text: '需求保持活跃，企业盈利增长，权益市场情绪较为积极。但部分资产估值可能偏高，需留意过热与估值回调风险。', g: 'GDP +5.1%', i: '通胀抬升', r: '利率上行', m: '景气较高', adj: [-.005, -.005, .005, .045, .04, .05, .035, .02, .025, .02]},
  {name: '滞胀承压', text: '经济增长放缓而物价压力仍在，企业成本上升，传统股债资产可能同时承压。资产分散和流动性管理更加重要。', g: 'GDP +0.8%', i: '通胀偏高', r: '利率偏高', m: '信心走弱', adj: [.015, -.025, .04, -.055, -.045, -.04, .035, -.025, -.02, .005]},
  {name: '衰退筑底', text: '经济需求走弱，市场对未来盈利较为谨慎，避险情绪上升。政策支持可能逐渐显现，但市场修复需要时间。', g: 'GDP -1.2%', i: '通胀回落', r: '利率下行', m: '信心低位', adj: [.025, .025, .035, -.07, -.065, -.055, -.025, -.01, -.015, .015]},
  {name: '复苏再启', text: '政策效果逐步显现，经济活动出现企稳迹象。不同市场修复节奏可能并不一致，长期配置纪律仍然重要。', g: 'GDP +2.6%', i: '通胀回归', r: '利率趋稳', m: '信心修复', adj: [.005, .015, .01, .03, .035, .04, .02, .02, .02, .015]}
];

const events = [
  {name: '政策暖风', text: '宏观政策释放积极信号，市场风险偏好回升，权益与可转债资产获得额外提振。', mods: {3: .035, 4: .03, 5: .035, 8: .02}},
  {name: '避险升温', text: '外部不确定性增加，避险需求上升，黄金与现金类资产相对受益，权益资产承压。', mods: {0: .015, 2: .045, 3: -.04, 4: -.035, 5: -.04}},
  {name: '科技突破', text: '产业技术进展超预期，成长板块情绪升温，部分权益资产与另类策略表现较好。', mods: {3: .04, 4: .025, 5: .045, 9: .025}},
  {name: '通胀超预期', text: '能源与原材料价格走高，通胀预期抬升，商品与黄金获得支撑，债券资产面临压力。', mods: {1: -.025, 2: .025, 6: .05, 7: -.015}},
  {name: '流动性宽松', text: '市场流动性环境改善，风险资产估值获得一定支持。', mods: {1: .015, 3: .025, 4: .025, 5: .03, 7: .02, 8: .02}},
  {name: '黑天鹅扰动', text: '突发风险事件引发短期波动，多数风险资产回撤，分散配置体现价值。', mods: {0: .01, 1: -.015, 2: .015, 3: -.06, 4: -.055, 5: -.06, 6: -.035, 7: -.03, 8: -.035, 9: -.02}},
  {name: '盈利超预期', text: '企业经营数据好于预期，市场重新评估盈利前景，权益资产获得支持。', mods: {3: .03, 4: .025, 5: .035, 8: .015}},
  {name: '市场平静', text: '这一年没有明显的额外冲击，资产表现主要由经济周期与自身波动决定。', mods: {}}
];

const INITIAL_WEALTH = 1000000;
const DICE_FACES = ['⚀', '⚁', '⚂', '⚃', '⚄', '⚅'];

let answers = [];
let score = 0;
let profile = profiles[1];
let allocation = [...profiles[1].w];
let year = 0;
let wealth = INITIAL_WEALTH;
let history = [];
let currentCycle = null;
let currentEvent = null;
let lastReturn = 0;
let isRolling = false;

const $ = id => document.getElementById(id);

function show(id) {
  document.querySelectorAll('.panel').forEach(x => x.classList.remove('active'));
  $(id).classList.add('active');
  window.scrollTo({top: 0, behavior: 'smooth'});
}

function goHome() { show('home'); }

function openRules() { $('rulesModal').classList.add('open'); }
function closeRules() { $('rulesModal').classList.remove('open'); }
function handleBackdropClick(e) { if (e.target.id === 'rulesModal') closeRules(); }
document.addEventListener('keydown', e => { if (e.key === 'Escape') closeRules(); });

function showToast(msg) {
  const el = $('toast');
  el.textContent = msg;
  el.classList.add('show');
  clearTimeout(showToast._t);
  showToast._t = setTimeout(() => el.classList.remove('show'), 2200);
}

/* Quiz */
function startGame() {
  answers = [];
  renderQuestions();
  show('quiz');
}

function renderQuestions() {
  const keys = ['A', 'B', 'C', 'D'];
  $('questions').innerHTML = questions.map((q, i) => `
    <div class="question">
      <h3>${i + 1}. ${q.q}</h3>
      <div class="options">
        ${q.a.map((a, j) => `
          <button type="button" class="option ${answers[i] === j ? 'selected' : ''}" onclick="choose(${i},${j})">
            <span class="opt-key">${keys[j]}</span>
            <span>${a}</span>
          </button>
        `).join('')}
      </div>
    </div>
  `).join('');
  const count = answers.filter(v => v !== undefined).length;
  $('quizProgressPill').textContent = `已答 ${count} / 4 题`;
  $('quizNext').disabled = count !== 4;
}

function choose(i, j) {
  answers[i] = j;
  renderQuestions();
}

function finishQuiz() {
  const count = answers.filter(v => v !== undefined).length;
  if (count !== 4) return;
  score = answers.reduce((s, a, i) => s + questions[i].s[a], 0);
  const idx = score <= 7 ? 0 : score <= 10 ? 1 : score <= 13 ? 2 : 3;
  profile = profiles[idx];
  allocation = [...profile.w];
  $('profileIcon').textContent = profile.icon;
  $('profileName').textContent = `${profile.name} · 测评 ${score} 分`;
  $('profileDesc').textContent = profile.desc;
  $('profileBars').innerHTML = assets.map((a, i) => `
    <div class="barrow">
      <span>${a[0]}</span>
      <div class="bar"><i style="width:${profile.w[i]}%"></i></div>
      <b>${profile.w[i]}%</b>
    </div>
  `).join('');
  show('profile');
}

/* Year Setup & Allocation */
function beginYears() {
  year = 0;
  wealth = INITIAL_WEALTH;
  history = [];
  nextYearSetup();
}

function nextYearSetup() {
  currentCycle = cycles[year];
  $('yearTitle').textContent = `第 ${year + 1} 年 · ${currentCycle.name}`;
  $('yearWealthLabel').textContent = fmtMoney(wealth);
  $('yearPill').textContent = `YEAR ${year + 1} / 5`;
  $('macroTitle').textContent = currentCycle.name;
  $('macroText').textContent = currentCycle.text;
  $('indicators').innerHTML = [
    ['经济增长', currentCycle.g],
    ['通胀水平', currentCycle.i],
    ['利率环境', currentCycle.r],
    ['市场情绪', currentCycle.m]
  ].map(x => `<div class="indicator"><small>${x[0]}</small><b>${x[1]}</b></div>`).join('');
  renderAssets();
  show('year');
}

function catBadge(cat) {
  if (cat === 'def') return '<span class="asset-cat cat-def">防御/固收</span>';
  if (cat === 'eq') return '<span class="asset-cat cat-eq">权益/弹性</span>';
  return '<span class="asset-cat cat-alt">商品/另类</span>';
}

function renderAssets() {
  $('assets').innerHTML = assets.map((a, i) => {
    const w = allocation[i];
    return `
      <div class="asset ${w > 0 ? 'active-asset' : ''}">
        <div class="asset-top">
          <div>
            <div class="asset-name">${a[0]} ${catBadge(a[3])}</div>
            <div class="asset-desc">${a[1]}</div>
          </div>
          <div class="asset-input-wrap">
            <input type="number" id="num-${i}" min="0" max="100" step="1" value="${w}" oninput="setWeight(${i},this.value)">
            <em>%</em>
          </div>
        </div>
        <div class="asset-slider-row">
          <input type="range" id="rng-${i}" min="0" max="100" step="1" value="${w}" oninput="setWeight(${i},this.value)">
          <button type="button" class="quick-nudge" onclick="nudgeWeight(${i},-5)">-5%</button>
          <button type="button" class="quick-nudge" onclick="nudgeWeight(${i},5)">+5%</button>
        </div>
      </div>
    `;
  }).join('');
  updateTotal();
}

function setWeight(i, v) {
  const clean = Math.max(0, Math.min(100, Math.round(Number(v) || 0)));
  allocation[i] = clean;
  const numEl = $(`num-${i}`);
  const rngEl = $(`rng-${i}`);
  if (numEl && Number(numEl.value) !== clean) numEl.value = clean;
  if (rngEl && Number(rngEl.value) !== clean) rngEl.value = clean;
  const card = numEl ? numEl.closest('.asset') : null;
  if (card) card.classList.toggle('active-asset', clean > 0);
  updateTotal();
}

function nudgeWeight(i, delta) {
  setWeight(i, allocation[i] + delta);
}

function normalizeAllocation() {
  const sum = allocation.reduce((a, b) => a + b, 0);
  if (sum === 0) {
    allocation = [...profile.w];
    renderAssets();
    showToast('当前总和为 0%，已恢复参考配置');
    return;
  }
  const raw = allocation.map(w => (w / sum) * 100);
  const floored = raw.map(x => Math.floor(x));
  let rem = 100 - floored.reduce((a, b) => a + b, 0);
  const order = raw
    .map((x, idx) => ({idx, frac: x - floored[idx]}))
    .sort((a, b) => b.frac - a.frac);
  for (let k = 0; k < rem; k++) floored[order[k].idx] += 1;
  allocation = floored;
  renderAssets();
  showToast('已按当前比例自动调整为 100%');
}

function updateTotal() {
  const sum = allocation.reduce((a, b) => a + b, 0);
  const diff = 100 - sum;
  const totalEl = $('totalPct');
  const hintEl = $('allocHint');
  totalEl.textContent = `合计 ${sum}%`;
  totalEl.className = 'total ' + (sum === 100 ? '' : 'bad');
  $('rollBtn').disabled = sum !== 100 || isRolling;

  if (sum === 100) {
    hintEl.textContent = '仓位合计 100%，可以掷骰子';
    hintEl.style.color = 'var(--green)';
  } else if (diff > 0) {
    hintEl.textContent = `还差 ${diff}% 凑满 100%`;
    hintEl.style.color = 'var(--red)';
  } else {
    hintEl.textContent = `超出 ${Math.abs(diff)}%，请调低比例`;
    hintEl.style.color = 'var(--red)';
  }

  let defPct = 0, eqPct = 0, altPct = 0;
  allocation.forEach((w, i) => {
    const c = assets[i][3];
    if (c === 'def') defPct += w;
    else if (c === 'eq') eqPct += w;
    else altPct += w;
  });
  $('expDef').textContent = `${defPct}%`;
  $('expEq').textContent = `${eqPct}%`;
  $('expAlt').textContent = `${altPct}%`;
  $('barDef').style.width = `${defPct}%`;
  $('barEq').style.width = `${eqPct}%`;
  $('barAlt').style.width = `${altPct}%`;
}

function resetAllocation() {
  allocation = [...profile.w];
  renderAssets();
  showToast('已恢复测评参考配置');
}

/* Roll & Event */
function rollEvent() {
  if (allocation.reduce((a, b) => a + b, 0) !== 100 || isRolling) return;
  isRolling = true;
  $('rollBtn').disabled = true;

  const roll = 1 + Math.floor(Math.random() * 6);
  currentEvent = events[Math.floor(Math.random() * events.length)];

  $('eventTitle').textContent = `第 ${year + 1} 年 · 市场事件`;
  $('eventYear').textContent = `YEAR ${year + 1}`;
  $('eventName').textContent = '正在投掷年度骰子…';
  $('eventText').textContent = '市场风向与突发事件即将揭晓，请稍候…';
  $('yearResult').innerHTML = '';
  $('toRecapBtn').disabled = true;

  const diceEl = $('dice');
  diceEl.classList.add('rolling');
  show('event');

  let tick = 0;
  const spinTimer = setInterval(() => {
    diceEl.textContent = DICE_FACES[tick % 6];
    tick++;
  }, 75);

  setTimeout(() => {
    clearInterval(spinTimer);
    diceEl.classList.remove('rolling');
    diceEl.textContent = DICE_FACES[roll - 1];

    let base = 0;
    allocation.forEach((w, i) => {
      const noise = (Math.random() - .5) * .12;
      const r = assets[i][2] + currentCycle.adj[i] + (currentEvent.mods[i] || 0) + noise;
      base += (w / 100) * r;
    });
    base += (roll - 3.5) * .002;
    lastReturn = base;

    const before = wealth;
    wealth = Math.max(0, wealth * (1 + base));

    history.push({
      year: year + 1,
      cycle: currentCycle.name,
      ret: base,
      before,
      value: wealth,
      event: currentEvent.name,
      allocation: [...allocation]
    });

    $('eventName').textContent = currentEvent.name;
    $('eventText').textContent = `${currentEvent.text}（骰子点数：${roll} 点 · ${DICE_FACES[roll - 1]}）`;
    $('yearResult').innerHTML = [
      ['年度收益率', `<span class="${base >= 0 ? 'positive' : 'negative'}">${fmtPct(base)}</span>`],
      ['期初资产', fmtMoney(before)],
      ['期末资产', fmtMoney(wealth)]
    ].map(x => `<div><small>${x[0]}</small><b>${x[1]}</b></div>`).join('');

    $('toRecapBtn').disabled = false;
    isRolling = false;
  }, 540);
}

/* Recap & Chart */
function showRecap() {
  $('recapTitle').textContent = `第 ${year + 1} 年 · 年度复盘`;
  $('recapStats').innerHTML = [
    ['本年事件', currentEvent.name],
    ['年度收益率', `<span class="${lastReturn >= 0 ? 'positive' : 'negative'}">${fmtPct(lastReturn)}</span>`],
    ['期末总资产', fmtMoney(wealth)]
  ].map(x => `<div><small>${x[0]}</small><b>${x[1]}</b></div>`).join('');

  $('recapChart').innerHTML = buildLineChart(history);
  $('historyBody').innerHTML = renderHistoryRows(history);
  $('nextYearBtn').textContent = year === 4 ? '查看五年总报告 →' : '进入下一年 →';
  show('recap');
}

function nextYear() {
  if (year === 4) {
    finalReport();
    return;
  }
  year++;
  nextYearSetup();
}

function renderHistoryRows(rows) {
  return rows.map(row => `
    <tr>
      <td>第 ${row.year} 年</td>
      <td>${row.cycle}</td>
      <td>${row.event}</td>
      <td class="${row.ret >= 0 ? 'positive' : 'negative'}">${fmtPct(row.ret)}</td>
      <td><strong>${fmtMoney(row.value)}</strong></td>
    </tr>
  `).join('');
}

function buildLineChart(rows) {
  const points = [
    {label: '起点', val: INITIAL_WEALTH, sub: '初始本金'},
    ...rows.map(r => ({label: `Y${r.year}`, val: r.value, sub: `${r.cycle} · ${fmtPct(r.ret)}`}))
  ];
  const W = 760, H = 200;
  const padL = 68, padR = 24, padT = 18, padB = 30;
  const plotW = W - padL - padR;
  const plotH = H - padT - padB;

  const vals = points.map(p => p.val).concat(INITIAL_WEALTH);
  let minV = Math.min(...vals);
  let maxV = Math.max(...vals);
  if (maxV === minV) { maxV += 100000; minV -= 100000; }
  const span = maxV - minV;
  minV -= span * 0.12;
  maxV += span * 0.12;

  const xAt = idx => points.length === 1 ? padL + plotW / 2 : padL + (idx / (points.length - 1)) * plotW;
  const yAt = val => padT + (1 - (val - minV) / (maxV - minV)) * plotH;

  const baseY = yAt(INITIAL_WEALTH);
  const coords = points.map((p, i) => ({x: xAt(i), y: yAt(p.val), ...p}));
  const linePath = coords.map((c, i) => `${i === 0 ? 'M' : 'L'}${c.x.toFixed(1)},${c.y.toFixed(1)}`).join(' ');
  const areaPath = `${linePath} L${coords[coords.length - 1].x.toFixed(1)},${(padT + plotH).toFixed(1)} L${coords[0].x.toFixed(1)},${(padT + plotH).toFixed(1)} Z`;

  const yTicks = [0, 0.5, 1].map(t => {
    const v = minV + t * (maxV - minV);
    const y = yAt(v);
    return `
      <line x1="${padL}" y1="${y.toFixed(1)}" x2="${W - padR}" y2="${y.toFixed(1)}" stroke="#e6ece4" stroke-dasharray="3,3"/>
      <text x="${padL - 10}" y="${(y + 4).toFixed(1)}" text-anchor="end" font-size="11" fill="#73847d">${fmtCompact(v)}</text>
    `;
  }).join('');

  const dots = coords.map(c => `
    <g>
      <circle cx="${c.x.toFixed(1)}" cy="${c.y.toFixed(1)}" r="5" fill="#ffffff" stroke="#246852" stroke-width="2.5">
        <title>${c.label}：${fmtMoney(c.val)}（${c.sub}）</title>
      </circle>
      <text x="${c.x.toFixed(1)}" y="${H - 8}" text-anchor="middle" font-size="11.5" fill="#5e7068" font-weight="600">${c.label}</text>
    </g>
  `).join('');

  return `
    <svg class="line-chart" viewBox="0 0 ${W} ${H}" role="img" aria-label="模拟净值曲线">
      <defs>
        <linearGradient id="areaGrad" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="#246852" stop-opacity="0.22"/>
          <stop offset="100%" stop-color="#246852" stop-opacity="0.01"/>
        </linearGradient>
      </defs>
      ${yTicks}
      <line x1="${padL}" y1="${baseY.toFixed(1)}" x2="${W - padR}" y2="${baseY.toFixed(1)}" stroke="#c99e52" stroke-width="1.5" stroke-dasharray="5,4"/>
      <path d="${areaPath}" fill="url(#areaGrad)"/>
      <path d="${linePath}" fill="none" stroke="#246852" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
      ${dots}
    </svg>
  `;
}

/* Final Report */
function calcMaxDrawdown(rows) {
  let peak = INITIAL_WEALTH;
  let maxDd = 0;
  for (const r of rows) {
    if (r.value > peak) peak = r.value;
    const dd = peak > 0 ? (peak - r.value) / peak : 0;
    if (dd > maxDd) maxDd = dd;
  }
  return maxDd;
}

function finalReport() {
  const total = wealth / INITIAL_WEALTH - 1;
  const annual = Math.pow(Math.max(0, wealth) / INITIAL_WEALTH, 1 / 5) - 1;
  const gain = wealth - INITIAL_WEALTH;
  const maxDd = calcMaxDrawdown(history);

  const bestRow = history.reduce((best, r) => (!best || r.ret > best.ret ? r : best), null);
  const worstRow = history.reduce((worst, r) => (!worst || r.ret < worst.ret ? r : worst), null);

  $('finalValue').textContent = fmtMoney(wealth);
  $('finalReturn').innerHTML = `<span class="${total >= 0 ? 'positive' : 'negative'}">${fmtPct(total)}</span>`;
  $('finalAnnualSub').textContent = `年化 ${fmtPct(annual)}`;
  $('finalDrawdown').innerHTML = `<span class="negative">-${(maxDd * 100).toFixed(2)}%</span>`;
  $('finalGain').innerHTML = `<span class="${gain >= 0 ? 'positive' : 'negative'}">${gain >= 0 ? '+' : '-'}${fmtMoney(Math.abs(gain))}</span>`;
  $('finalBestYear').textContent = bestRow ? `最佳：第 ${bestRow.year} 年 (${fmtPct(bestRow.ret)})` : '最佳年份 —';

  $('finalSentence').textContent = gain >= 0
    ? `五年模拟结束，你的组合较初始本金增长了 ${fmtMoney(gain)}。在 ${worstRow ? `第 ${worstRow.year} 年（${worstRow.cycle}）` : '市场起伏'} 中依然守住了正收益，体现了配置纪律的价值。`
    : `五年模拟结束，组合较初始本金回撤 ${fmtMoney(Math.abs(gain))}。逆风周期与集中暴露放大了波动，这正是沙盘复盘风险边界的意义。`;

  $('finalBadges').innerHTML = [
    `初始画像：${profile.name}`,
    bestRow ? `最佳年份：第 ${bestRow.year} 年 ${fmtPct(bestRow.ret)}` : '',
    worstRow ? `承压年份：第 ${worstRow.year} 年 ${fmtPct(worstRow.ret)}` : ''
  ].filter(Boolean).map(t => `<span class="final-badge">${t}</span>`).join('');

  $('finalChart').innerHTML = buildLineChart(history);

  const ceiling = Math.max(INITIAL_WEALTH, wealth, ...history.map(r => r.value));
  $('finalBars').innerHTML = history.map(r => {
    const pct = Math.max(2, Math.min(100, (r.value / ceiling) * 100));
    return `
      <div class="barrow">
        <span>第 ${r.year} 年</span>
        <div class="bar"><i style="width:${pct}%"></i></div>
        <b>${fmtMoney(r.value)}</b>
      </div>
    `;
  }).join('');

  $('finalHistory').innerHTML = renderHistoryRows(history);
  show('final');
}

function copySummary() {
  const total = wealth / INITIAL_WEALTH - 1;
  const annual = Math.pow(Math.max(0, wealth) / INITIAL_WEALTH, 1 / 5) - 1;
  const maxDd = calcMaxDrawdown(history);
  const text = [
    `【财富沙盘 · 五年终局战绩】`,
    `风险画像：${profile.name}`,
    `期末总资产：${fmtMoney(wealth)}`,
    `累计收益：${fmtPct(total)}｜年化：${fmtPct(annual)}｜最大回撤：-${(maxDd * 100).toFixed(2)}%`
  ].join('\n');

  if (navigator.clipboard && navigator.clipboard.writeText) {
    navigator.clipboard.writeText(text).then(() => showToast('终局战绩摘要已复制到剪贴板')).catch(() => showToast('复制失败，请手动选取文字'));
  } else {
    showToast('当前环境不支持自动复制');
  }
}

function restart() {
  answers = [];
  score = 0;
  profile = profiles[1];
  allocation = [...profile.w];
  year = 0;
  wealth = INITIAL_WEALTH;
  history = [];
  isRolling = false;
  show('home');
}

function fmtMoney(n) {
  return '¥' + Math.round(n).toLocaleString('zh-CN');
}

function fmtPct(n) {
  return (n >= 0 ? '+' : '') + (n * 100).toFixed(2) + '%';
}

function fmtCompact(n) {
  const abs = Math.abs(n);
  const sign = n < 0 ? '-' : '';
  if (abs >= 10000) return `${sign}¥${(abs / 10000).toFixed(0)}万`;
  return `${sign}¥${Math.round(abs)}`;
}
</script>
</body>
</html>
