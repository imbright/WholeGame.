<!DOCTYPE html>
<html lang="zh">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>数学益智乐园</title>
<style>
  :root{
    --bg1:#eef4ff;--bg2:#eefaf4;--card:#fff;--line:#e6ebf3;
    --text:#1d2a3a;--muted:#63758b;--primary:#4d6ef3;
    --green:#22b66d;--red:#ea5a55;--gold:#a86d00;
    --shadow:0 16px 36px rgba(24,41,72,.10)
  }
  *{box-sizing:border-box}
  html,body{
    margin:0;min-height:100vh;
    background:linear-gradient(140deg,var(--bg1),var(--bg2));
    color:var(--text);
    font-family:"Segoe UI",Arial,"PingFang SC","Microsoft YaHei",sans-serif
  }
  body{overflow-x:hidden}
  .app{max-width:1220px;margin:0 auto;padding:22px}
  .topbar{
    display:flex;justify-content:space-between;align-items:center;gap:16px;
    background:rgba(255,255,255,.86);border:1px solid rgba(255,255,255,.9);
    border-radius:20px;box-shadow:var(--shadow);padding:14px 18px;
    position:sticky;top:10px;z-index:20;backdrop-filter:blur(10px)
  }
  .brand{font-size:clamp(1.5rem,2vw,2.1rem);font-weight:900;letter-spacing:.02em}
  .top-actions{display:flex;align-items:center;gap:10px;flex-wrap:wrap}
  .pill{
    min-width:130px;text-align:center;padding:10px 14px;
    border:1px solid #f1d289;border-radius:14px;background:#fff9ea;
    color:var(--gold);font-weight:800;white-space:nowrap
  }
  .timer-pill{min-width:80px;background:#fff;border-color:var(--line);color:var(--text)}
  .timer-pill.urgent{color:var(--red);border-color:#f0aaa6}
  .lang-wrap{position:relative}
  .lang-btn{
    min-width:110px;border:1px solid var(--line);background:#fff;color:var(--text);
    border-radius:12px;padding:10px 14px;font-size:.98rem;font-weight:700;cursor:pointer
  }
  .lang-menu{
    position:absolute;right:0;top:calc(100% + 8px);min-width:160px;background:#fff;
    border:1px solid var(--line);border-radius:14px;box-shadow:var(--shadow);
    padding:6px;display:none;z-index:30
  }
  .lang-menu.open{display:grid}
  .lang-option{
    border:0;background:#fff;text-align:left;border-radius:10px;padding:10px 12px;
    cursor:pointer;color:var(--text);font-weight:600
  }
  .lang-option:hover{background:#f3f6ff}
  .page{display:none}
  .page.active{display:block;animation:fade .2s ease}
  @keyframes fade{from{opacity:0;transform:translateY(7px)}to{opacity:1;transform:none}}
  .card{
    padding:24px;border:1px solid var(--line);border-radius:22px;
    background:var(--card);box-shadow:var(--shadow)
  }
  .home-head,.panel-header{
    display:flex;justify-content:space-between;align-items:center;gap:14px;
    flex-wrap:wrap;margin-bottom:16px
  }
  .title{margin:0;font-size:clamp(1.9rem,4vw,2.8rem);font-weight:900}
  .player-box{
    display:flex;gap:16px;flex-wrap:wrap;
    background:linear-gradient(135deg,#f9fbff,#f2f6ff);
    border:1px solid var(--line);border-radius:18px;padding:18px;margin-bottom:20px
  }
  .field{flex:1;min-width:210px;display:flex;flex-direction:column;gap:7px}
  .field label,.difficulty label{color:var(--muted);font-weight:700}
  .field input,.answer-input,.difficulty select{
    width:100%;background:#fff;color:var(--text);border:1px solid var(--line);
    border-radius:12px;padding:12px 14px;font-size:1rem;outline:none
  }
  .field input:focus,.answer-input:focus,.difficulty select:focus{
    border-color:var(--primary);box-shadow:0 0 0 4px rgba(77,110,243,.08)
  }
  .game-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:14px}
  .game-btn{
    width:100%;min-height:82px;border:0;border-radius:18px;color:#fff;
    font-size:1.04rem;font-weight:800;cursor:pointer;
    box-shadow:0 10px 20px rgba(26,45,90,.12);transition:transform .15s,filter .15s
  }
  .game-btn:hover:not(:disabled){transform:translateY(-2px);filter:brightness(1.04)}
  .game-btn:disabled{cursor:not-allowed;opacity:.55;transform:none}
  .btn-blue{background:linear-gradient(135deg,#5575ff,#7d94ff)}
  .btn-green{background:linear-gradient(135deg,#22b66d,#33d188)}
  .btn-orange{background:linear-gradient(135deg,#f39a2c,#ffbb5c)}
  .btn-purple{background:linear-gradient(135deg,#815ef1,#aa82ff)}
  .btn-red{background:linear-gradient(135deg,#eb5a5a,#ff7f7b)}
  .btn-gold{background:linear-gradient(135deg,#cf931b,#efbe53)}
  .header-left{display:flex;align-items:center;gap:12px;flex-wrap:wrap}
  .back-btn,.action-btn{
    border:0;border-radius:12px;padding:11px 16px;font-weight:800;
    cursor:pointer;color:#fff
  }
  .back-btn{background:linear-gradient(135deg,#eb5a5a,#ff7b7b)}
  .action-btn.btn-green{background:linear-gradient(135deg,#1caf69,#2ad97d)}
  .action-btn.btn-blue{background:linear-gradient(135deg,#5575ff,#7d94ff)}
  .action-btn.btn-orange{background:linear-gradient(135deg,#ef9b30,#ffbd5d)}
  .action-btn:disabled{opacity:.5;cursor:not-allowed}
  .mini-score{
    background:#fff9ea;border:1px solid #f1d089;border-radius:12px;
    padding:10px 12px;color:var(--gold);font-weight:800
  }
  .difficulty{display:flex;align-items:center;gap:10px;flex-wrap:wrap}
  .difficulty select{min-width:175px}
  .question-box{
    min-height:84px;margin:15px 0 12px;padding:18px 16px;
    border:1px solid #e4ebff;background:#f8faff;border-radius:16px;
    font-size:clamp(1.05rem,2vw,1.35rem);line-height:1.6;font-weight:800;
    white-space:pre-wrap;word-break:break-word
  }
  .controls{display:flex;gap:10px;flex-wrap:wrap;margin-top:16px}
  .status{min-height:26px;margin-top:12px;font-weight:800}
  .status.success{color:var(--green)}
  .status.error{color:var(--red)}
  .status.info{color:var(--primary)}
  .progress-mini{
    display:grid;grid-template-columns:repeat(20,minmax(0,1fr));
    gap:5px;margin:12px 0 8px;align-items:center
  }
  .dot{width:100%;aspect-ratio:1;border-radius:50%;background:#fff;border:1.5px solid #dfe7f3}
  .dot.correct{background:var(--green);border-color:#1ea764}
  .dot.wrong{background:var(--red);border-color:#d74e48}
  .leaderboard{
    margin-top:18px;padding:16px;border-radius:16px;
    background:#f8faff;border:1px solid var(--line)
  }
  .leaderboard h3{margin:0 0 8px}
  .leaderboard-list{display:grid;gap:7px}
  .leader-row{display:flex;justify-content:space-between;gap:12px;font-weight:800}
  .leader-hint{margin:0;color:var(--muted);font-weight:600}
  .multi-list{display:grid;gap:10px;margin:16px 0}
  .player-row{border:1px solid var(--line);border-radius:14px;padding:12px 14px;background:#fff}
  .player-head{display:flex;justify-content:space-between;gap:8px;font-weight:800;margin-bottom:8px}
  .player-head .mark{font-weight:800;color:var(--muted)}
  .mini-bar{height:8px;background:#edf0f6;border-radius:999px;overflow:hidden}
  .mini-fill{
    height:100%;width:0;background:linear-gradient(90deg,var(--primary),#3bc9a8);
    border-radius:inherit;transition:width .2s
  }
  .hidden{display:none!important}
  .sudoku-board{
    display:grid;grid-template-columns:repeat(9,minmax(0,1fr));gap:3px;
    max-width:430px;margin:16px auto;padding:7px;border:2px solid #ced9ee;
    border-radius:14px;background:#f7f9ff
  }
  .sudoku-cell{
    width:100%;aspect-ratio:1;border:1px solid #dfe7f2;border-radius:5px;
    background:#fff;text-align:center;font-size:1rem;font-weight:800;
    color:var(--text);outline:none
  }
  .sudoku-cell:focus{border-color:var(--primary);box-shadow:0 0 0 2px rgba(77,110,243,.18)}
  .sudoku-cell.fixed{background:#eef3ff;color:var(--muted)}
  .sudoku-cell.gap-r{margin-right:3px}
  .sudoku-cell.gap-b{margin-bottom:3px}

  /* 积分商城 */
  .shop-section{margin-top:22px}
  .shop-section h3{margin:0 0 10px;font-size:1.02rem;letter-spacing:.03em}
  .shop-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:14px}
  .shop-item{
    display:flex;flex-direction:column;gap:4px;
    border:1px solid var(--line);border-radius:16px;padding:16px;background:#f8faff
  }
  .shop-emoji{font-size:1.5rem;line-height:1}
  .shop-item h4{margin:2px 0 0;font-size:1rem}
  .shop-item p{margin:0;color:var(--muted);font-size:.88rem;line-height:1.5;min-height:2.6em}
  .shop-price{font-weight:800;color:var(--gold);margin:8px 0 2px}
  .shop-stock{font-size:.78rem;font-weight:800;color:var(--green)}
  .shop-item .action-btn{width:100%;margin-top:8px;padding:9px 12px;font-size:.92rem}
  .shop-item .action-btn.ghost{background:linear-gradient(135deg,#edf3ff,#eff5ff);color:var(--primary)}

  /* 道具栏 */
  .item-bar{
    position:fixed;right:14px;top:126px;z-index:18;width:162px;
    background:rgba(255,255,255,.94);border:1px solid var(--line);
    border-radius:18px;padding:11px;box-shadow:var(--shadow);backdrop-filter:blur(8px)
  }
  .item-bar h4{margin:0 0 8px;font-size:.85rem;color:var(--muted);letter-spacing:.04em}
  .item-list{display:grid;grid-template-columns:1fr 1fr;gap:6px}
  .item-btn{
    display:flex;align-items:center;justify-content:center;gap:3px;
    padding:8px 4px;border:1px solid var(--line);border-radius:12px;background:#fff;
    font-size:1rem;cursor:pointer;transition:.15s
  }
  .item-btn:hover:not(:disabled){border-color:var(--primary);background:#f6f8ff}
  .item-btn:disabled{opacity:.4;cursor:not-allowed}
  .item-btn .cnt{font-size:.75rem;font-weight:800;color:var(--muted)}
  .item-tip{margin:8px 0 0;font-size:.7rem;line-height:1.45;color:var(--muted);min-height:2.4em}

  .daily-box{
    display:flex;align-items:center;gap:18px;flex-wrap:wrap;
    border:1px dashed #f1d289;background:linear-gradient(135deg,#fffdf6,#fff8e8);
    border-radius:18px;padding:14px 18px;margin-bottom:20px
  }
  .daily-col{flex:1;min-width:210px}
  .daily-title{font-weight:900;color:var(--gold);font-size:1rem}
  .daily-sub{margin:4px 0 0;color:var(--muted);font-size:.9rem;line-height:1.45}
  .daily-box .status{margin-top:6px;min-height:0}
  .daily-progress{height:8px;background:#f2e7c9;border-radius:999px;overflow:hidden;margin-top:8px;max-width:240px}
  .daily-progress i{display:block;height:100%;width:0;background:linear-gradient(90deg,#f0b63c,#ef8f3a);border-radius:inherit;transition:width .2s}
  .icon-btn{
    border:1px solid var(--line);background:#fff;border-radius:12px;width:42px;height:42px;
    font-size:1.05rem;cursor:pointer;line-height:1
  }
  .icon-btn[aria-pressed="false"]{opacity:.5}
  .combo-pill{background:#fff2e2;border-color:#f3c295;color:#c2601c}
  .mistake-list{display:grid;gap:10px;margin-top:6px}
  .mistake-item{border:1px solid var(--line);border-radius:14px;padding:12px 14px;background:#f8faff;display:grid;gap:7px}
  .mistake-head{display:flex;justify-content:space-between;gap:10px;font-size:.78rem;color:var(--muted)}
  .mistake-tag{background:#edf3ff;color:var(--primary);border-radius:999px;padding:3px 9px;font-weight:800}
  .mistake-q{margin:0;font-weight:800;line-height:1.5;word-break:break-word}
  .mistake-meta{margin:0;color:var(--muted);font-size:.88rem}
  .mistake-item .action-btn{justify-self:start;padding:8px 14px;font-size:.9rem}
  .checkin-week{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:6px;flex-basis:100%;margin-top:4px}
  .checkin-day{border:1px solid #f0dcae;border-radius:10px;padding:6px 4px;text-align:center;background:#fff;font-size:.72rem;color:var(--muted)}
  .checkin-day b{display:block;font-size:.8rem;color:#8a6a24;margin-bottom:2px;white-space:nowrap}
  .checkin-day.claimed{background:#f7e8c6;border-color:#e6c37a;color:#8a6a24}
  .checkin-day.next{outline:2px solid #f0a63c;background:#fff7e6}
  .mistake-stats{margin:8px 0 0;color:var(--muted);font-size:.88rem}
  .chips{display:flex;flex-wrap:wrap;gap:7px;margin-top:10px}
  .chip{border:1px solid var(--line);background:#fff;border-radius:999px;padding:6px 12px;font-size:.84rem;cursor:pointer;color:var(--muted);font-weight:700}
  .chip.active{background:var(--primary);border-color:var(--primary);color:#fff}
  .mistake-item{position:relative}
  .del-btn{position:absolute;top:8px;right:10px;border:none;background:transparent;font-size:1rem;cursor:pointer;opacity:.5;line-height:1}
  .del-btn:hover{opacity:1}
  .mistake-actions{display:flex;gap:8px;flex-wrap:wrap}
  .mistake-item .mistake-head{padding-right:24px}
  @keyframes floatUp{
    0%{opacity:0;transform:translate(-50%,0) scale(.7)}
    18%{opacity:1;transform:translate(-50%,-14px) scale(1.15)}
    100%{opacity:0;transform:translate(-50%,-84px) scale(1)}
  }
  .float-score{
    position:fixed;left:50%;transform:translateX(-50%);pointer-events:none;z-index:9999;
    font-weight:900;font-size:1.7rem;animation:floatUp 1.05s cubic-bezier(.2,.7,.3,1) forwards;
    text-shadow:0 3px 10px rgba(0,0,0,.18);letter-spacing:.5px
  }
  @keyframes popIn{
    0%{transform:translateX(-50%) scale(.5);opacity:0}
    60%{transform:translateX(-50%) scale(1.1);opacity:1}
    100%{transform:translateX(-50%) scale(1)}
  }
  .combo-banner{
    position:fixed;left:50%;top:20%;transform:translateX(-50%);z-index:9999;pointer-events:none;
    background:linear-gradient(135deg,#ffb347,#ff6b4a);color:#fff;font-weight:900;font-size:1.35rem;
    padding:12px 28px;border-radius:999px;box-shadow:0 14px 34px rgba(255,107,74,.45);
    animation:popIn .34s ease-out;letter-spacing:1px
  }
  @keyframes shakeX{
    0%,100%{transform:translateX(0)}18%{transform:translateX(-7px)}36%{transform:translateX(7px)}
    54%{transform:translateX(-5px)}72%{transform:translateX(5px)}90%{transform:translateX(-2px)}
  }
  .shake{animation:shakeX .42s ease-in-out}
  @keyframes pulseGood{
    0%{box-shadow:0 0 0 0 rgba(46,180,124,.55)}
    100%{box-shadow:0 0 0 20px rgba(46,180,124,0)}
  }
  .flash-good{animation:pulseGood .65s ease-out}
  .pill.bump{animation:popIn .32s ease-out}
  .timer-pill.urgent{background:#ffe3e3;border-color:#f0a0a0;color:#c0392b;font-weight:900}
  .icon-btn.music-on{background:#eef6ff;border-color:#b9d6ff}

  body.theme-neon{--bg1:#e9fff8;--bg2:#f3eaff;--primary:#8a45e8}
  body.theme-sunset{--bg1:#fff0df;--bg2:#ffe5ec;--primary:#e85b74}
  body.theme-forest{--bg1:#eaf7ec;--bg2:#eefbf5;--primary:#1f8a5b}
  body.theme-ocean{--bg1:#e8f1ff;--bg2:#eafafb;--primary:#1f6fd0}

  @media(max-width:1280px){
    .item-bar{position:static;width:auto;margin:12px 0;top:auto;right:auto}
    .item-list{grid-template-columns:repeat(5,minmax(0,1fr))}
    .item-tip{margin-top:6px}
  }
  @media(max-width:700px){
    .app{padding:12px}
    .topbar{padding:11px 12px}
    .top-actions{gap:7px}
    .pill{min-width:auto;padding:9px 10px}
    .game-grid{grid-template-columns:1fr 1fr}
    .card{padding:16px}
    .progress-mini{gap:3px}
    .dot{border-width:1px}
    .difficulty{width:100%}
    .difficulty select{flex:1;min-width:0}
    .shop-grid{grid-template-columns:1fr 1fr}
    .item-btn{padding:7px;justify-content:center;gap:2px}
    .item-btn .cnt{font-size:.7rem}
  }

  /* ================= v6 · 手机高级版皮肤 ================= */
  html{background:#070a16}
  body{
    display:flex;justify-content:center;align-items:flex-start;min-height:100vh;
    background:
      radial-gradient(900px 620px at 18% -8%,rgba(94,120,255,.34),transparent 62%),
      radial-gradient(760px 560px at 88% 8%,rgba(168,85,247,.24),transparent 60%),
      radial-gradient(700px 520px at 50% 108%,rgba(78,225,176,.16),transparent 62%),
      #070a16;
    font-family:-apple-system,BlinkMacSystemFont,"SF Pro Text","PingFang SC","HarmonyOS Sans SC","Microsoft YaHei",sans-serif;
    -webkit-font-smoothing:antialiased;color:#0f172a
  }
  .app{
    scroll-padding-bottom:130px;
    position:relative;width:100%;max-width:430px;min-height:100vh;margin:0 auto;
    padding:0 14px calc(112px + env(safe-area-inset-bottom));
    background:linear-gradient(180deg,#f7f9ff 0%,#eef2ff 38%,#f8faff 100%);
    overflow-x:hidden
  }
  @media(min-width:900px){
    .app{
      min-height:calc(100vh - 48px);height:calc(100vh - 48px);margin:24px auto;overflow-y:auto;overflow-x:hidden;
      border-radius:42px;
      box-shadow:0 50px 100px rgba(3,6,20,.65),0 0 0 1px rgba(255,255,255,.09),0 0 0 9px rgba(255,255,255,.045);
      scrollbar-width:thin
    }
    .app::-webkit-scrollbar{width:0}
  }
  /* 顶栏 */
  .topbar{
    position:sticky;top:0;z-index:40;margin:0 -14px 12px;padding:14px 14px 10px;
    display:flex;align-items:center;justify-content:space-between;gap:8px;
    background:linear-gradient(180deg,rgba(247,249,255,.97),rgba(247,249,255,.78));
    backdrop-filter:blur(16px);-webkit-backdrop-filter:blur(16px);
    border:0;border-bottom:1px solid rgba(15,23,42,.06);border-radius:0;box-shadow:none
  }
  .brand{
    font-size:1.02rem;font-weight:800;letter-spacing:.01em;display:flex;align-items:center;gap:9px;white-space:nowrap
  }
  .brand::before{
    content:"";width:26px;height:26px;border-radius:9px;flex:none;
    background:conic-gradient(from 200deg,#6d8bff,#a06bff,#4ee1b0,#6d8bff);
    box-shadow:0 6px 14px rgba(109,139,255,.42)
  }
  .top-actions{gap:6px;flex-wrap:nowrap;justify-content:flex-end}
  .pill{
    min-width:auto;padding:7px 11px;border-radius:12px;font-size:.8rem;font-weight:800;
    background:linear-gradient(135deg,#fff7e6,#ffeccd);border:1px solid #f7d99f;color:#a3680a;
    box-shadow:0 4px 10px rgba(240,180,60,.16);font-variant-numeric:tabular-nums
  }
  .timer-pill{background:#fff;border-color:#e7ebf4;color:#334155;min-width:54px;padding:7px 9px;box-shadow:none}
  .timer-pill.urgent{background:#ffecec;border-color:#ffc4c4;color:#dc2626}
  .combo-pill{background:linear-gradient(135deg,#ffe9d6,#ffd8bc);border-color:#ffc7a1;color:#c2560d}
  .icon-btn{
    width:34px;height:34px;border-radius:11px;font-size:.95rem;background:#fff;
    border:1px solid #e8ecf5;box-shadow:0 3px 8px rgba(15,23,42,.06)
  }
  .icon-btn:active{transform:scale(.94)}
  .lang-btn{
    min-width:auto;padding:7px 10px;font-size:.8rem;border-radius:11px;background:#fff;
    border:1px solid #e8ecf5;box-shadow:0 3px 8px rgba(15,23,42,.05)
  }
  .lang-menu{border-radius:16px;box-shadow:0 18px 40px rgba(15,23,42,.16);border-color:#e8ecf5}

  /* 英雄卡（总积分） */
  .home-head{margin:2px 0 14px;display:block}
  .hero{
    position:relative;overflow:hidden;border-radius:26px;padding:18px 20px 16px;color:#fff;
    background:linear-gradient(135deg,#4f6bff 0%,#7b5cff 46%,#a855f7 100%);
    box-shadow:0 18px 38px rgba(91,92,255,.34)
  }
  .hero::after{
    content:"";position:absolute;width:240px;height:240px;right:-80px;top:-110px;border-radius:50%;
    background:radial-gradient(circle,rgba(255,255,255,.34),transparent 66%)
  }
  .hero::before{
    content:"";position:absolute;width:150px;height:150px;left:-60px;bottom:-90px;border-radius:50%;
    background:radial-gradient(circle,rgba(255,255,255,.18),transparent 68%)
  }
  .hero-top{display:flex;justify-content:space-between;align-items:center;font-size:.78rem;letter-spacing:.1em;opacity:.92;font-weight:700}
  .hero-badge{
    background:rgba(255,255,255,.2);border:1px solid rgba(255,255,255,.36);border-radius:999px;
    padding:4px 11px;font-weight:800;font-size:.72rem;letter-spacing:.04em
  }
  .hero-score{display:flex;align-items:baseline;gap:9px;margin-top:8px;position:relative;z-index:1}
  .hero-score strong{font-size:3.2rem;line-height:.95;font-weight:900;letter-spacing:-.03em;font-variant-numeric:tabular-nums}
  .hero-unit{font-size:.72rem;opacity:.82;font-weight:800;letter-spacing:.18em}
  .hero-sub{margin:9px 0 0;font-size:.8rem;opacity:.9;position:relative;z-index:1}
  .title{font-size:1.5rem}

  /* 卡片 / 表单 */
  .card{
    padding:16px;border-radius:24px;background:#fff;
    border:1px solid rgba(15,23,42,.055);box-shadow:0 8px 26px rgba(15,23,42,.055)
  }
  .player-box{
    padding:14px;border-radius:18px;gap:12px;margin-bottom:14px;
    background:linear-gradient(135deg,#f8faff,#f1f5ff);border:1px solid #e9eefb
  }
  .field{min-width:130px;gap:6px}
  .field label,.difficulty label{font-size:.76rem;font-weight:800;letter-spacing:.04em;color:#7c8aa0}
  .field input,.answer-input,.difficulty select{
    border-radius:14px;padding:12px 14px;font-size:16px;border:1px solid #e6ebf5;background:#fff
  }
  .field input:focus,.answer-input:focus,.difficulty select:focus{
    border-color:#7b93ff;box-shadow:0 0 0 4px rgba(99,124,255,.12)
  }

  /* 游戏宫格 */
  .game-grid{grid-template-columns:1fr 1fr;gap:10px;margin-bottom:4px}
  .game-btn{
    position:relative;overflow:hidden;display:flex;flex-direction:column;align-items:flex-start;justify-content:center;
    gap:7px;min-height:94px;padding:14px 15px;border-radius:20px;text-align:left;
    font-size:.95rem;font-weight:800;letter-spacing:.01em;
    box-shadow:0 10px 22px rgba(20,35,80,.15);
    transition:transform .12s ease,filter .15s ease
  }
  .game-btn::after{
    content:"";position:absolute;inset:0;pointer-events:none;
    background:linear-gradient(180deg,rgba(255,255,255,.22),rgba(255,255,255,0) 58%)
  }
  .game-btn:hover:not(:disabled){transform:translateY(-2px)}
  .game-btn:active:not(:disabled){transform:scale(.962)}
  .game-btn:disabled{filter:grayscale(.45);opacity:.6}
  .tile-icon{font-size:1.45rem;line-height:1;position:relative;z-index:1}
  .tile-text{position:relative;z-index:1;font-size:.92rem;line-height:1.25}
  .btn-blue{background:linear-gradient(140deg,#4f7dff,#6f9bff)}
  .btn-green{background:linear-gradient(140deg,#12b981,#3ad6a4)}
  .btn-orange{background:linear-gradient(140deg,#f59331,#ffbf6b)}
  .btn-purple{background:linear-gradient(140deg,#8b5cf6,#b087ff)}
  .btn-red{background:linear-gradient(140deg,#ef4d63,#ff8189)}
  .btn-gold{background:linear-gradient(140deg,#d69a1f,#f4c65c)}

  /* 排行榜 */
  .leaderboard{margin-top:16px;padding:14px;border-radius:20px;background:#f8faff;border:1px solid #eaeefb}
  .leaderboard h3{font-size:.8rem;letter-spacing:.08em;color:#7c8aa0;text-transform:uppercase}

  /* 内页 */
  .panel-header{margin:2px 0 12px;gap:10px}
  .back-btn{
    background:#eef2ff;color:#3f57d6;border-radius:12px;padding:9px 14px;font-size:.82rem;
    box-shadow:none;font-weight:800
  }
  .back-btn:active{transform:scale(.96)}
  .mini-score{
    background:linear-gradient(135deg,#fff7e6,#ffeccd);border:1px solid #f7d99f;border-radius:12px;
    padding:8px 11px;font-size:.8rem;color:#a3680a;box-shadow:0 4px 10px rgba(240,180,60,.14)
  }
  .difficulty{gap:8px}
  .difficulty select{min-width:130px;padding:9px 12px;font-size:.9rem}
  .question-box{
    border-radius:20px;background:#f7f9ff;border:1px solid #e8edfb;padding:20px 16px;
    font-size:1.3rem;line-height:1.55;letter-spacing:.01em
  }
  .answer-input{border-radius:16px;padding:14px 16px}
  .controls{gap:8px}
  .controls .action-btn{flex:1 1 30%;min-width:96px;padding:13px 12px;border-radius:15px;font-size:.86rem;
    box-shadow:0 8px 18px rgba(20,35,80,.14)}
  .action-btn:active{transform:scale(.97)}
  .status{font-size:.86rem;min-height:22px}
  .progress-mini{gap:4px}
  .shop-grid{gap:10px}
  .shop-item{border-radius:18px;padding:12px;border:1px solid #eaeef8}

  /* 道具栏 → 底部抽屉 */
  .item-bar{
    position:fixed;left:50%;bottom:0;transform:translate(-50%,112%);
    width:min(430px,100%);max-height:74vh;overflow:auto;z-index:60;
    margin:0;padding:22px 16px calc(18px + env(safe-area-inset-bottom));
    border-radius:26px 26px 0 0;background:#fff;border:0;
    box-shadow:0 -22px 60px rgba(9,14,30,.28);
    transition:transform .32s cubic-bezier(.2,.85,.25,1);backdrop-filter:none
  }
  .item-bar::before{
    content:"";position:absolute;left:50%;top:8px;transform:translateX(-50%);
    width:40px;height:4px;border-radius:3px;background:#e2e8f5
  }
  body.sheet-open .item-bar{transform:translate(-50%,0)}
  .item-bar h4{font-size:.92rem;color:#0f172a;letter-spacing:0;margin:2px 0 12px}
  .item-list{grid-template-columns:1fr 1fr;gap:8px}
  .item-btn{padding:12px 8px;border-radius:15px;font-size:1.1rem;background:#f8faff;border-color:#e9eef9}
  .item-tip{font-size:.74rem;min-height:2em}
  .sheet-backdrop{
    position:fixed;inset:0;background:rgba(9,14,30,.46);opacity:0;pointer-events:none;
    transition:opacity .26s ease;z-index:55;backdrop-filter:blur(3px)
  }
  body.sheet-open .sheet-backdrop{opacity:1;pointer-events:auto}

  /* 底部 Tab */
  .tabbar{
    position:fixed;left:50%;transform:translateX(-50%);bottom:0;z-index:50;
    width:min(430px,100%);display:grid;grid-template-columns:repeat(4,1fr);
    padding:9px 10px calc(9px + env(safe-area-inset-bottom));
    background:rgba(255,255,255,.88);backdrop-filter:blur(20px);-webkit-backdrop-filter:blur(20px);
    border-top:1px solid rgba(15,23,42,.07);box-shadow:0 -10px 34px rgba(15,23,42,.09)
  }
  @media(min-width:900px){.tabbar{border-radius:0 0 42px 42px}}
  .tab{
    display:flex;flex-direction:column;align-items:center;gap:3px;padding:5px 0;border:0;background:transparent;
    color:#94a0b4;font-size:.64rem;font-weight:800;cursor:pointer;border-radius:14px;letter-spacing:.02em
  }
  .tab i{font-style:normal;font-size:1.22rem;line-height:1;filter:grayscale(.55);opacity:.75;transition:transform .16s,filter .16s,opacity .16s}
  .tab.active{color:#4f6bff}
  .tab.active i{filter:none;opacity:1;transform:translateY(-1px) scale(1.08)}
  .tab:active i{transform:scale(.92)}

  /* 页面切换与动效 */
  .page.active{animation:slidePage .26s cubic-bezier(.2,.8,.2,1)}
  @keyframes slidePage{from{opacity:0;transform:translateY(12px) scale(.995)}to{opacity:1;transform:none}}
  .card{animation:none}
  .checkin-day{
    padding:8px 2px;border-radius:12px;font-size:.64rem;line-height:1.4;white-space:nowrap;
    font-variant-numeric:tabular-nums;overflow:hidden
  }
  .checkin-day b{font-size:.62rem;font-weight:800;letter-spacing:0;margin-bottom:3px}
  .checkin-week{gap:5px}
  .daily-box{
    padding:16px;border-radius:22px;margin-bottom:14px;gap:12px;
    background:linear-gradient(135deg,#fffdf6,#fff6e6);border:1px dashed #f0d59a;
    box-shadow:0 8px 24px rgba(240,190,80,.12)
  }
  .daily-col{min-width:120px}
  .daily-title{font-size:.88rem;letter-spacing:.02em}
  .daily-sub{font-size:.76rem;line-height:1.5}
  .daily-box .action-btn{padding:11px 16px;border-radius:14px;font-size:.84rem;box-shadow:0 8px 18px rgba(240,150,50,.24)}
  .daily-progress{max-width:none;height:6px}
  .timer-pill.idle{display:none}
  .lang-btn{white-space:nowrap;display:inline-flex;align-items:center;gap:4px}
  .cd-val{display:flex;flex-direction:column;align-items:center;gap:1px;line-height:1.2}
  .cd-coins{
    font-size:.66rem;font-weight:800;color:#8a6a24;font-variant-numeric:tabular-nums;white-space:nowrap
  }
  .cd-coins::before{content:"💰";font-size:.58rem;margin-right:1px;font-weight:400}
  .cd-gift{font-size:.6rem;line-height:1}
  .checkin-day{padding:7px 1px}
  .item-btn{
    display:flex;align-items:center;gap:10px;justify-content:flex-start;text-align:left;
    padding:11px 12px;background:#f8faff
  }
  .item-btn .it-emoji{font-size:1.15rem;line-height:1;flex:none}
  .item-btn .it-body{display:flex;flex-direction:column;gap:1px;min-width:0}
  .item-btn .it-name{font-size:.76rem;font-weight:800;color:#334155;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .item-btn .cnt{font-size:.68rem;color:#94a3b8;font-weight:800}
  .item-btn.empty{opacity:.75;background:#fbfcff;border-style:dashed}
  .item-btn.empty .it-emoji{filter:grayscale(1);opacity:.55}
  .item-btn:disabled{opacity:.5}
  /* 窄屏顶栏紧凑化 */
  @media(max-width:460px){
    .topbar{padding:12px 12px 8px;margin:0 -14px 10px;gap:6px}
    .brand{font-size:.96rem;gap:7px}
    .brand::before{width:22px;height:22px;border-radius:8px}
    .top-actions{gap:5px}
    .top-actions .pill{font-size:.76rem;padding:6px 9px;border-radius:10px}
    .top-actions .pill [data-i18n="totalScore"]{display:none}
    .top-actions .pill::before{content:"🪙";margin-right:3px;font-size:.72rem}
    .timer-pill::before{content:none!important}
    .timer-pill{font-size:.72rem;padding:6px 8px}
    .icon-btn{width:30px;height:30px;border-radius:10px;font-size:.82rem}
    .lang-btn{padding:6px 8px;border-radius:10px;min-width:0}
    .lang-btn span{display:none}
    .lang-btn::before{content:"🌐";font-size:.9rem}
    .combo-pill{font-size:.74rem;padding:6px 8px}
    .combo-pill::before{content:none!important}
  }

  /* ================= 电脑版（≥560px 即切换为横向桌面布局） ================= */
  @media(min-width:560px){
    body{align-items:flex-start}
    .app{
      max-width:1180px;width:calc(100% - 28px);
      height:auto;min-height:calc(100vh - 28px);margin:14px auto;
      border-radius:30px;padding:0 20px 40px;overflow:visible;
      box-shadow:0 36px 80px rgba(4,8,24,.5),0 0 0 1px rgba(255,255,255,.08)
    }
    .topbar{
      margin:0 -20px 16px;padding:15px 20px 11px;border-radius:30px 30px 0 0;
      background:linear-gradient(180deg,rgba(247,249,255,.98),rgba(247,249,255,.9))
    }
    .brand{font-size:1.12rem}
    .brand::before{width:28px;height:28px;border-radius:9px}
    .top-actions .pill{font-size:.84rem;padding:8px 12px}
    .top-actions .pill [data-i18n="totalScore"]{display:inline}
    .top-actions .pill::before{content:none!important}
    .icon-btn{width:36px;height:36px;border-radius:12px;font-size:.95rem}
    .lang-btn{padding:8px 12px;font-size:.84rem}
    .lang-btn span{display:inline}
    .lang-btn::before{content:none}

    .hero{padding:26px 30px 22px;border-radius:26px}
    .hero-score strong{font-size:3.6rem}
    .hero-sub{font-size:.86rem}

    .card{padding:20px 22px;border-radius:24px}
    .player-box{padding:16px 18px;margin-bottom:16px}
    .field{max-width:420px}

    .daily-box{display:block;padding:18px 22px}
    .daily-col{min-width:0;margin-top:6px}
    .checkin-week{gap:8px;margin-top:10px}
    .checkin-day{padding:10px 4px}
    .checkin-day b{font-size:.72rem}
    .cd-coins{font-size:.76rem}

    .game-grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}
    .game-btn{min-height:110px;padding:16px}
    .tile-icon{font-size:1.7rem}
    .tile-text{font-size:.98rem}

    .leaderboard{margin-top:18px;padding:16px 18px}

    /* 电脑版：隐藏底部 Tab 与抽屉，道具栏固定为右侧面板 */
    .tabbar{display:none}
    .sheet-backdrop{display:none}
    main{padding-right:196px}
    .item-bar{
      position:fixed;right:max(14px,calc(50% - 566px));top:112px;bottom:auto;left:auto;
      transform:none!important;width:168px;max-height:calc(100vh - 150px);overflow:auto;
      margin:0;border-radius:20px;padding:14px;background:#fff;
      border:1px solid rgba(15,23,42,.07);box-shadow:0 18px 44px rgba(9,14,30,.14);backdrop-filter:none
    }
    .item-bar::before{display:none}
    .item-bar h4{font-size:.86rem;margin:0 0 10px}
    .item-list{grid-template-columns:1fr;gap:7px}
    .item-btn{padding:9px 10px}
    .item-btn .it-name{font-size:.74rem}
    .item-tip{font-size:.68rem}
    .question-box{font-size:1.45rem;padding:24px 22px}
  }
  @media(min-width:980px){
    .app{padding:0 24px 44px;border-radius:34px}
    .topbar{margin:0 -24px 20px;padding:16px 24px 12px;border-radius:34px 34px 0 0}
    .brand{font-size:1.18rem}
    .brand::before{width:30px;height:30px;border-radius:10px}
    .top-actions .pill{font-size:.86rem;padding:8px 13px}
    .icon-btn{width:38px;height:38px;font-size:1rem}
    .hero{padding:28px 34px 24px;border-radius:28px}
    .hero-score strong{font-size:4.2rem}
    .game-grid{grid-template-columns:repeat(4,minmax(0,1fr));gap:16px}
    .game-btn{min-height:124px;padding:18px}
    .tile-icon{font-size:1.9rem}
    .tile-text{font-size:1rem}
    .card{padding:22px 24px;border-radius:26px}
    .daily-box{display:grid;grid-template-columns:minmax(200px,1fr) auto minmax(200px,1fr);align-items:center;gap:20px;padding:20px 24px}
    .daily-col{margin-top:0}
    .checkin-week{grid-column:1 / -1;grid-template-columns:repeat(7,minmax(0,1fr))}
    .daily-box .status{grid-column:1 / -1}
    main{padding-right:248px}
    .item-bar{right:max(20px,calc(50% - 570px));top:126px;width:212px;max-height:calc(100vh - 170px);padding:16px}
    .item-btn{padding:10px 12px}
    .item-btn .it-name{font-size:.78rem}
    .controls .action-btn{max-width:220px}
  }

  /* ===== 真人联机 ===== */
  .btn-cyan{background:linear-gradient(140deg,#0ea5e9,#22d3ee)}
  .online-status{display:flex;align-items:center;gap:6px;font-size:.82rem;font-weight:700;color:#64748b}
  .online-status i{width:8px;height:8px;border-radius:50%;background:#cbd5e1;display:block}
  .online-status.on i{background:#22c55e;box-shadow:0 0 0 4px rgba(34,197,94,.16)}
  .online-status.bad i{background:#ef4444;box-shadow:0 0 0 4px rgba(239,68,68,.16)}
  .online-hero{background:linear-gradient(135deg,#4f46e5,#7c3aed 55%,#db2777);color:#fff;border-radius:20px;padding:20px 22px;margin-bottom:16px;box-shadow:0 14px 30px rgba(79,70,229,.26)}
  .online-hero strong{display:block;font-size:1.3rem;margin-bottom:6px}
  .online-hero p{margin:0;font-size:.88rem;line-height:1.65;opacity:.92}
  .online-name-row{display:flex;align-items:center;gap:10px;margin-bottom:14px}
  .online-name-row label{font-size:.84rem;font-weight:700;color:#475569;white-space:nowrap}
  .online-name-row input{flex:1;min-width:0;border:1px solid #d7dbe7;border-radius:12px;padding:10px 14px;font-size:.95rem;background:#fff;color:#1f2937}
  .online-lobby-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px}
  .online-panel{border:1px solid #e6e9f2;border-radius:18px;padding:18px;background:linear-gradient(180deg,#fff,#f8fafc)}
  .online-panel h3{margin:0 0 6px;font-size:1rem;color:#1f2937}
  .online-panel p{margin:0 0 12px;font-size:.82rem;color:#7b8494;line-height:1.55}
  .online-join-row{display:flex;gap:8px}
  .online-join-row input{flex:1;min-width:0;border:1px solid #d7dbe7;border-radius:12px;padding:10px;font-size:1rem;font-weight:800;letter-spacing:.22em;text-align:center;text-transform:uppercase;color:#4338ca}
  .online-room-head{display:flex;align-items:center;gap:10px;flex-wrap:wrap;margin-bottom:14px}
  .online-code{font-size:.86rem;font-weight:700;color:#475569;background:#eef2ff;border:1px dashed #c7d2fe;border-radius:12px;padding:8px 14px}
  .online-code strong{font-size:1.22rem;letter-spacing:.12em;color:#4338ca;margin-left:4px}
  #onlineProgress{display:flex;align-items:center;gap:8px;white-space:nowrap;margin:4px 0 10px;font-size:.8rem;font-weight:700;color:#64748b}
  #onlineQuestion{min-height:96px;display:flex;align-items:center}
  .mini-btn{border:1px solid #d7dbe7;background:#fff;border-radius:10px;padding:8px 12px;font-size:.8rem;font-weight:700;color:#475569;cursor:pointer;font-family:inherit}
  .mini-btn:hover{background:#f1f5f9}
  .mini-btn.danger{color:#dc2626;border-color:#fecaca;background:#fff5f5}
  .online-cols{display:grid;grid-template-columns:1.6fr 1fr;gap:16px;align-items:start}
  .online-col-side{display:flex;flex-direction:column;gap:12px}
  .online-settings{border:1px solid #e6e9f2;border-radius:16px;padding:14px;display:flex;flex-direction:column;gap:10px;background:#fbfcff}
  .online-settings .action-btn{max-width:none}
  .online-players{border:1px solid #e6e9f2;border-radius:16px;padding:10px;display:flex;flex-direction:column;gap:8px;background:#fff;min-height:56px}
  .online-player{display:grid;grid-template-columns:1fr auto;gap:8px;align-items:center;font-size:.88rem;padding:8px 10px;border-radius:10px;background:#f8fafc}
  .online-player.me{background:#eef2ff;box-shadow:inset 0 0 0 1px #c7d2fe}
  .online-player .op-name{font-weight:700;color:#1f2937;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
  .online-player .op-tag{font-size:.68rem;font-weight:600;color:#94a3b8;margin-left:6px}
  .online-player .op-score{font-weight:800;color:#4338ca;font-variant-numeric:tabular-nums}
  .online-player .op-last{margin-left:6px;font-size:.82rem}
  .online-empty{font-size:.82rem;color:#94a3b8;text-align:center;padding:12px 4px}
  .rank-note{margin:10px 0 0;font-size:.82rem;color:#059669;font-weight:700}
  @media (max-width:760px){
    .online-lobby-grid{grid-template-columns:1fr}
    .online-cols{grid-template-columns:1fr}
  }
  .rank-head{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-bottom:8px}
  .rank-head h3{margin:0}
  .rank-tabs{display:flex;gap:6px}
  .rank-tab{border:1px solid #e2e8f4;background:#fff;border-radius:999px;padding:5px 12px;font-size:.74rem;font-weight:800;color:#7c8aa0;cursor:pointer;font-family:inherit;transition:all .18s}
  .rank-tab:hover{background:#f4f7ff}
  .rank-tab.active{background:#eef2ff;border-color:#c7d2fe;color:#4338ca}
  .rank-stats{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-bottom:10px}
  .rank-stats div{background:#fff;border:1px solid #eaeefb;border-radius:14px;padding:10px 6px;text-align:center}
  .rank-stats b{display:block;font-size:1.15rem;color:#312e81}
  .rank-stats span{font-size:.68rem;color:#8b96a8;font-weight:700}
  .rank-sub{margin:10px 0 6px;font-size:.7rem;letter-spacing:.08em;color:#94a3b8;font-weight:800;text-transform:uppercase}
  .rank-item{display:grid;grid-template-columns:auto 1fr auto;gap:8px;align-items:center;font-size:.78rem;padding:7px 9px;border-radius:10px;background:#fff;border:1px solid #eef1f8;margin-bottom:6px}
  .rank-item .ri-left{font-weight:800;color:#1f2937;white-space:nowrap}
  .rank-item .ri-mid{color:#8b96a8;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
  .rank-item .ri-right{color:#4338ca;font-weight:800;font-variant-numeric:tabular-nums;white-space:nowrap;font-size:.72rem}
  .leader-row.me{color:#4338ca}
</style>
</head>
<body>
<div class="app">
  <header class="topbar">
    <div class="brand" data-i18n="brand">数学乐园</div>
    <div class="top-actions">
      <div class="pill"><span data-i18n="totalScore">总积分</span>: <strong id="topScore">0</strong></div>
      <div class="pill timer-pill" id="timerPill" aria-live="polite"><span id="topTimer">—</span></div>
      <button class="icon-btn" id="soundBtn" type="button" aria-pressed="true" title="音效">🔊</button>
      <button class="icon-btn" id="musicBtn" type="button" aria-pressed="false" title="BGM">🎵</button>
      <div class="pill combo-pill hidden" id="comboPill">🔥 <strong id="comboNum">0</strong></div>
      <div class="lang-wrap">
        <button class="lang-btn" id="langBtn" type="button" aria-expanded="false">
          <span data-i18n="language">语言</span> ▾
        </button>
        <div class="lang-menu" id="langMenu" aria-label="Language menu"></div>
      </div>
    </div>
  </header>

  <!-- ===== 道具栏 ===== -->
  <aside class="item-bar" id="itemBar" data-i18n-aria="itemBar" aria-label="道具栏">
    <h4 data-i18n="itemBar">道具栏</h4>
    <div class="item-list" id="itemList"></div>
    <p class="item-tip" id="itemTip"></p>
  </aside>

  <main>
    <section class="page active" id="homePage">
      <div class="home-head">
        <div class="hero">
          <div class="hero-top">
            <span data-i18n="totalScore">总积分</span>
            <span class="hero-badge" id="heroRank">Lv.1</span>
          </div>
          <div class="hero-score"><strong id="homeScore">0</strong><span class="hero-unit">PTS</span></div>
          <p class="hero-sub" id="heroSub" data-i18n="heroSub">每答对一题都在升级，连击越高加分越多。</p>
        </div>
      </div>
      <div class="card">
        <div class="player-box">
          <div class="field">
            <label for="playerName" data-i18n="playerName">玩家名字</label>
            <input id="playerName" maxlength="24" type="text" data-placeholder="namePlaceholder" placeholder="请输入名字">
          </div>
        </div>
        <div class="daily-box">
          <div class="daily-col">
            <div class="daily-title" data-i18n="dailyTitle">每日签到</div>
            <p class="daily-sub" id="dailySub"></p>
          </div>
          <button class="action-btn btn-orange" id="dailyBtn" type="button" data-i18n="dailyBtn">签到领积分</button>
          <div class="daily-col">
            <div class="daily-title" data-i18n="taskTitle">今日任务</div>
            <p class="daily-sub" id="taskSub"></p>
            <div class="daily-progress"><i id="taskFill"></i></div>
          </div>
          <div class="checkin-week" id="checkinWeek"></div>
          <p class="status" id="dailyMsg" style="flex-basis:100%"></p>
        </div>
        <div class="game-grid">
          <button class="game-btn btn-blue" data-page="page24">
            <span class="tile-icon">🧩</span><span class="tile-text" data-i18n="game24">24 点</span>
          </button>
          <button class="game-btn btn-green" data-page="pageCalc">
            <span class="tile-icon">⚡</span><span class="tile-text" data-i18n="gameCalc">口算</span>
          </button>
          <button class="game-btn btn-orange" data-page="pageWord">
            <span class="tile-icon">📖</span><span class="tile-text" data-i18n="gameWord">应用题</span>
          </button>
          <button class="game-btn btn-purple" data-page="pageSudoku">
            <span class="tile-icon">🔢</span><span class="tile-text" data-i18n="gameSudoku">数独</span>
          </button>
          <button class="game-btn btn-red" data-page="pageMulti">
            <span class="tile-icon">🤖</span><span class="tile-text" data-i18n="gameMulti">多人 BOT 对战</span>
          </button>
          <button class="game-btn btn-cyan" data-page="pageOnline">
            <span class="tile-icon">🌐</span><span class="tile-text" data-ot="nav">真人对战</span>
          </button>
          <button class="game-btn btn-gold" data-page="pageUltimate" id="ultimateBtn">
            <span class="tile-icon">🏆</span><span class="tile-text" data-i18n="ultimateShort">终极测试</span>
          </button>
          <button class="game-btn btn-green" data-page="pageShop">
            <span class="tile-icon">🛒</span><span class="tile-text" data-i18n="shopBtn">积分商城</span>
          </button>
          <button class="game-btn btn-purple" data-page="pageMistakes">
            <span class="tile-icon">📕</span><span class="tile-text" data-i18n="mistakesNav">错题本</span>
          </button>
        </div>
        <div class="leaderboard">
          <div class="rank-head">
            <h3 data-i18n="rankTitle">排行榜</h3>
            <div class="rank-tabs" id="rankTabs">
              <button class="rank-tab active" type="button" data-rank="local" data-ot="rankLocal">本机</button>
              <button class="rank-tab" type="button" data-rank="online" data-ot="rankOnline">联机</button>
              <button class="rank-tab" type="button" data-rank="cloud" data-ot="rankCloud">在线</button>
            </div>
          </div>
          <div class="leaderboard-list" id="leaderboardList"></div>
        </div>
      </div>
    </section>

    <section class="page" id="page24">
      <div class="panel-header">
        <div class="header-left">
          <button class="back-btn" data-back="home" data-i18n="homeBtn">返回主页</button>
          <div class="mini-score"><span data-i18n="singleScore">单项积分</span>: <strong id="score24">0</strong></div>
        </div>
        <div class="difficulty"><label for="diff24" data-i18n="difficulty">难度</label><select id="diff24"></select></div>
      </div>
      <div class="card">
        <div class="progress-mini" id="progress24"></div>
        <div class="question-box" id="q24">—</div>
        <input class="answer-input" id="ans24" type="text" autocomplete="off" data-placeholder="formulaPlaceholder">
        <div class="controls">
          <button class="action-btn btn-green" id="submit24Btn" data-i18n="submitBtn">提交答案</button>
          <button class="action-btn btn-blue" id="next24Btn" data-i18n="nextBtn">下一题</button>
          <button class="action-btn btn-orange" id="show24Btn" data-i18n="showAnswerBtn">查看答案</button>
        </div>
        <div class="status" id="msg24"></div>
        <div class="status info" id="show24Answer"></div>
      </div>
    </section>

    <section class="page" id="pageCalc">
      <div class="panel-header">
        <div class="header-left">
          <button class="back-btn" data-back="home" data-i18n="homeBtn">返回主页</button>
          <div class="mini-score"><span data-i18n="singleScore">单项积分</span>: <strong id="scoreCalc">0</strong></div>
        </div>
        <div class="difficulty"><label for="diffCalc" data-i18n="difficulty">难度</label><select id="diffCalc"></select></div>
      </div>
      <div class="card">
        <div class="progress-mini" id="progressCalc"></div>
        <div class="question-box" id="qCalc">—</div>
        <input class="answer-input" id="ansCalc" type="number" step="any" data-placeholder="answerPlaceholder">
        <div class="controls">
          <button class="action-btn btn-green" id="submitCalcBtn" data-i18n="submitBtn">提交答案</button>
          <button class="action-btn btn-blue" id="nextCalcBtn" data-i18n="nextBtn">下一题</button>
          <button class="action-btn btn-orange" id="showCalcBtn" data-i18n="showAnswerBtn">查看答案</button>
        </div>
        <div class="status" id="msgCalc"></div>
        <div class="status info" id="showCalcAnswer"></div>
      </div>
    </section>

    <section class="page" id="pageWord">
      <div class="panel-header">
        <div class="header-left">
          <button class="back-btn" data-back="home" data-i18n="homeBtn">返回主页</button>
          <div class="mini-score"><span data-i18n="singleScore">单项积分</span>: <strong id="scoreWord">0</strong></div>
        </div>
        <div class="difficulty"><label for="diffWord" data-i18n="difficulty">难度</label><select id="diffWord"></select></div>
      </div>
      <div class="card">
        <div class="progress-mini" id="progressWord"></div>
        <div class="question-box" id="qWord">—</div>
        <input class="answer-input" id="ansWord" type="number" step="any" data-placeholder="answerPlaceholder">
        <div class="controls">
          <button class="action-btn btn-green" id="submitWordBtn" data-i18n="submitBtn">提交答案</button>
          <button class="action-btn btn-blue" id="nextWordBtn" data-i18n="nextBtn">下一题</button>
          <button class="action-btn btn-orange" id="showWordBtn" data-i18n="showAnswerBtn">查看答案</button>
        </div>
        <div class="status" id="msgWord"></div>
        <div class="status info" id="showWordAnswer"></div>
      </div>
    </section>

    <section class="page" id="pageSudoku">
      <div class="panel-header">
        <div class="header-left">
          <button class="back-btn" data-back="home" data-i18n="homeBtn">返回主页</button>
          <div class="mini-score"><span data-i18n="singleScore">单项积分</span>: <strong id="scoreSudoku">0</strong></div>
        </div>
        <div class="difficulty"><label for="diffSudoku" data-i18n="difficulty">难度</label><select id="diffSudoku"></select></div>
      </div>
      <div class="card">
        <div class="progress-mini" id="progressSudoku"></div>
        <div class="sudoku-board" id="sudokuBoard"></div>
        <div class="controls">
          <button class="action-btn btn-green" id="checkSudokuBtn" data-i18n="checkBtn">检查答案</button>
          <button class="action-btn btn-blue" id="newSudokuBtn" data-i18n="newSudokuBtn">新数独</button>
        </div>
        <div class="status" id="msgSudoku"></div>
      </div>
    </section>

    <section class="page" id="pageMulti">
      <div class="panel-header">
        <div class="header-left">
          <button class="back-btn" data-back="home" data-i18n="homeBtn">返回主页</button>
          <div class="mini-score" data-i18n="botMatch">BOT 对战</div>
        </div>
      </div>
      <div class="card">
        <div class="controls" style="margin-top:0">
          <div class="difficulty"><label for="multiType" data-i18n="questionType">题型</label><select id="multiType"></select></div>
          <div class="difficulty"><label for="multiDifficulty" data-i18n="difficulty">难度</label><select id="multiDifficulty"></select></div>
        </div>
        <div class="controls">
          <button class="action-btn btn-blue" id="addBotBtn" data-i18n="addBotBtn">添加 Bot</button>
          <button class="action-btn btn-orange" id="clearPlayersBtn" data-i18n="clearBtn">清空</button>
          <button class="action-btn btn-green" id="startMultiBtn" data-i18n="startBtn">开始</button>
        </div>
        <div class="multi-list" id="multiPlayers"></div>
        <div class="progress-mini" id="progressMulti"></div>
        <div class="question-box" id="multiQuestion">—</div>
        <input class="answer-input" id="multiAns" type="text" autocomplete="off" data-placeholder="answerPlaceholder">
        <div class="controls">
          <button class="action-btn btn-green" id="submitMultiBtn" data-i18n="submitBtn">提交答案</button>
          <button class="action-btn btn-blue" id="nextMultiBtn" data-i18n="nextBtn">下一题</button>
        </div>
        <div class="status" id="msgMulti"></div>
        <div class="leaderboard hidden" id="rankBox"></div>
      </div>
    </section>

    <section class="page" id="pageOnline">
      <div class="panel-header">
        <div class="header-left">
          <button class="back-btn" data-back="home" id="onlineBackBtn" data-i18n="homeBtn">返回主页</button>
          <div class="mini-score" id="onlinePhaseLabel">真人联机</div>
        </div>
        <div class="online-status" id="onlineStatus"><i></i><span id="onlineStatusText">未连接</span></div>
      </div>
      <div class="card">
        <div id="onlineLobby">
          <div class="online-hero">
            <strong data-ot="title">真人联机对战</strong>
            <p data-ot="sub">建房邀请好友，或输入房号加入。同一时间同一题目，比谁答得又快又准。</p>
          </div>
          <div class="online-name-row">
            <label data-ot="nick">昵称</label>
            <input id="onlineName" maxlength="12" type="text" data-ot-ph="nick" placeholder="你的昵称">
          </div>
          <div class="online-lobby-grid">
            <div class="online-panel">
              <h3 data-ot="create">创建房间</h3>
              <p data-ot="createSub">生成房号，把房号发给朋友。</p>
              <button class="action-btn btn-blue" id="createRoomBtn" type="button" data-ot="create">创建房间</button>
            </div>
            <div class="online-panel">
              <h3 data-ot="join">加入房间</h3>
              <p data-ot="joinSub">输入朋友给你的 5 位房号。</p>
              <div class="online-join-row">
                <input id="joinCode" maxlength="5" type="text" autocomplete="off" data-ot-ph="codePh" placeholder="房号">
                <button class="action-btn btn-green" id="joinRoomBtn" type="button" data-ot="joinBtn">加入</button>
              </div>
            </div>
          </div>
          <div class="status" id="onlineMsg"></div>
        </div>

        <div id="onlineRoom" class="hidden">
          <div class="online-room-head">
            <div class="online-code"><span data-ot="code">房号</span><strong id="roomCode">—</strong></div>
            <button class="mini-btn" id="copyCodeBtn" type="button" data-ot="copy">复制房号</button>
            <button class="mini-btn danger" id="leaveRoomBtn" type="button" data-ot="leave">退出房间</button>
          </div>
          <div class="online-cols">
            <div class="online-col-play">
              <div class="progress-mini" id="onlineProgress"></div>
              <div class="question-box" id="onlineQuestion">等待房主开始…</div>
              <input class="answer-input" id="onlineAns" type="text" autocomplete="off" data-ot-ph="answerPh" placeholder="输入答案，回车提交">
              <div class="controls">
                <button class="action-btn btn-green" id="onlineSubmitBtn" type="button" data-ot="submit">提交答案</button>
              </div>
              <div class="status info" id="onlineAnswer"></div>
              <div class="status" id="onlineRoundMsg"></div>
            </div>
            <div class="online-col-side">
              <div class="online-settings" id="onlineSettings">
                <div class="difficulty"><label data-ot="qtype">题型</label>
                  <select id="onlineType">
                    <option value="calc">口算</option>
                    <option value="word">应用题</option>
                    <option value="game24">24 点</option>
                  </select>
                </div>
                <div class="difficulty"><label data-ot="qlvl">难度</label><select id="onlineLevel"></select></div>
                <div class="difficulty"><label data-ot="qnum">题数</label>
                  <select id="onlineTotal"><option value="5">5</option><option value="8" selected>8</option><option value="12">12</option></select>
                </div>
                <button class="action-btn btn-orange" id="onlineStartBtn" type="button" data-ot="startBtn">开始对战</button>
              </div>
              <div class="online-players" id="onlinePlayers"></div>
            </div>
          </div>
          <div class="leaderboard hidden" id="onlineResult"></div>
        </div>
      </div>
    </section>

    <section class="page" id="pageUltimate">
      <div class="panel-header">
        <div class="header-left">
          <button class="back-btn" data-back="home" data-i18n="homeBtn">返回主页</button>
          <div class="mini-score"><span data-i18n="ultimateScore">终极测试</span>: <strong id="scoreUltimate">0</strong></div>
        </div>
        <div class="difficulty"><label for="ultimateType" data-i18n="questionType">题型</label><select id="ultimateType"></select></div>
      </div>
      <div class="card">
        <div class="progress-mini" id="progressUltimate"></div>
        <div class="question-box" id="qUltimate">—</div>
        <input class="answer-input" id="ansUltimate" type="text" autocomplete="off" data-placeholder="answerPlaceholder">
        <div class="controls">
          <button class="action-btn btn-green" id="submitUltimateBtn" data-i18n="submitBtn">提交答案</button>
          <button class="action-btn btn-blue" id="nextUltimateBtn" data-i18n="nextBtn">下一题</button>
          <button class="action-btn btn-orange" id="showUltimateBtn" data-i18n="showAnswerBtn">查看答案</button>
        </div>
        <div class="status" id="msgUltimate"></div>
        <div class="status info" id="showUltimateAnswer"></div>
      </div>
    </section>

    <section class="page" id="pageShop">
      <div class="panel-header">
        <div class="header-left">
          <button class="back-btn" data-back="home" data-i18n="homeBtn">返回主页</button>
          <div class="mini-score"><span data-i18n="shopBalance">商城余额</span>: <strong id="shopBalance">0</strong></div>
        </div>
      </div>
      <div class="card">
        <h2 class="title" style="font-size:1.6rem" data-i18n="shopTitle">积分商城</h2>
        <div class="status info" id="shopMsg"></div>
        <div id="shopItems"></div>
      </div>
    </section>
    <section class="page" id="pageMistakes">
      <div class="panel-header">
        <div class="header-left">
          <button class="back-btn" data-back="home" data-i18n="homeBtn">返回主页</button>
          <div class="mini-score"><span data-i18n="mistakesTitle">错题本</span>: <strong id="mistakeCount">0</strong></div>
        </div>
      </div>
      <div class="card">
        <p class="mistake-stats" id="mistakeStats"></p>
        <div class="chips" id="mistakeChips"></div>
        <p class="status info" id="msgMistakes"></p>
        <div class="mistake-list" id="mistakeList"></div>
        <div class="controls">
          <button class="action-btn btn-blue" id="redoAllBtn" data-i18n="redoAll">重练错题</button>
          <button class="action-btn btn-red" id="clearMistakesBtn" data-i18n="clearBtn">清空</button>
        </div>
      </div>
    </section>
  </main>

  <div class="sheet-backdrop" id="sheetBackdrop"></div>
  <nav class="tabbar" id="tabbar" aria-label="Main navigation">
    <button class="tab active" type="button" data-tab="home"><i>🏠</i><span data-i18n="tabHome">首页</span></button>
    <button class="tab" type="button" data-tab="items"><i>🎒</i><span data-i18n="tabItems">道具</span></button>
    <button class="tab" type="button" data-tab="pageShop"><i>🛒</i><span data-i18n="tabShop">商城</span></button>
    <button class="tab" type="button" data-tab="pageMistakes"><i>📕</i><span data-i18n="tabMistakes">错题</span></button>
  </nav>
</div>

<script src="https://fastly.jsdelivr.net/npm/mqtt@5.10.1/dist/mqtt.min.js"></script>
<script>
(function(){
  'use strict';

  const SAVE_KEY='mathgame_park_v3';
  const LEVELS=['easy','normal','hard','devil'];
  const POINTS={easy:3,normal:6,hard:10,devil:18};
  const SUDOKU_POINTS={easy:6,normal:10,hard:15,devil:20};
  const SUDOKU_LIMIT={easy:300,normal:240,hard:180,devil:150};
  const THEME_CLASSES=['theme-neon','theme-sunset','theme-forest','theme-ocean'];
  const LANGS={zh:'中文',en:'English',es:'Español',ja:'日本語',ko:'한국어',fr:'Français'};

  const T={
    zh:{
      brand:'数学乐园',language:'语言',totalScore:'总积分',homeTitle:'数学益智乐园',
      playerName:'玩家名字',playerId:'玩家 ID',namePlaceholder:'请输入名字',idPlaceholder:'自定义 ID',
      game24:'24 点',gameCalc:'口算',gameWord:'应用题',gameSudoku:'数独',gameMulti:'多人 BOT 对战',
      ultimateBtn:'终极测试（40 分解锁）',shopBtn:'积分商城',rankTitle:'排行榜',homeBtn:'返回主页',
      singleScore:'单项积分',difficulty:'难度',questionType:'题型',submitBtn:'提交答案',nextBtn:'下一题',
      showAnswerBtn:'查看答案',checkBtn:'检查答案',newSudokuBtn:'新数独',addBotBtn:'添加 Bot',
      clearBtn:'清空',startBtn:'开始',botMatch:'BOT 对战',ultimateScore:'终极测试',
      shopBalance:'商城余额',shopTitle:'积分商城',answerPlaceholder:'输入答案',formulaPlaceholder:'输入算式',
      qPrefix:'题目：',correct:'答对！',wrong:'答案错误，再试一次。',invalid:'请输入有效数字答案。',
      invalid24:'算式须用题目中的四个数字各一次，结果为 24。',need40:'总积分达到 40 分后解锁终极测试。',
      timeUp:'时间到！',answerIs:'答案是：',sudokuRule:'每行、每列、每个 3×3 宫都要填入 1~9 且不重复。',
      sudokuIncomplete:'请先把空格填完整。',sudokuWrong:'还有不符合数独规则的地方。',sudokuCorrect:'数独正确！',
      emptyBots:'请至少添加一个 Bot。',roundDone:'本轮结束！',progressLabel:'题目进度',finalRank:'最终排名',
      score:'分数',you:'你',bot:'Bot',easy:'简单',normal:'中等',hard:'困难',devil:'极限',
      pointUnit:'积分',buy:'购买',owned:'已拥有',use:'使用',inUse:'使用中',
      notEnough:'积分不足，先去答题赚积分吧。',noItem:'没有该道具。',needGame:'请先开始一道题再使用道具。',
      needMulti:'该道具只能在 BOT 对战中使用。',itemBar:'道具栏',catItem:'道具',catTheme:'主题',catBadge:'徽章',
      timeAdded:'⏱️ 倒计时 +10 秒',hintUsed:'💡 提示卡已使用，答案已显示',shieldOn:'🛡️ 免错护盾已生效',
      doubleOn:'✨ 双倍积分已生效',tripleOn:'🚀 三倍积分已生效',botWeakOn:'🔻 本轮 BOT 正确率已下降',rerolled:'🔄 已换一道同难度新题。',skipped:'⏭️ 已跳过本题，不记错误。',paused:'⏸️ 倒计时暂停 15 秒。',digitHint:'🔍 答案共有 {n} 位数字。',digitHint24:'🔍 提示：先用 {a} 和 {b} 参与运算。',shieldSaved:'🛡️ 护盾抵消了这次错误，可以继续作答。',
      buyOk:'购买成功：',roundOver:'本轮结束，点击“开始”可再来一局。',stock:'持有',toUnlock:'再得 {n} 分解锁终极测试。',ultimateShort:'终极测试',type24:'24 点',typeCalc:'口算',typeWord:'应用题',tabHome:'首页',tabItems:'道具',tabShop:'商城',tabMistakes:'错题',heroSub:'每答对一题都在升级，连击越高加分越多。',bgmOn:'关闭背景音乐',bgmOff:'开启背景音乐',volHigh:'高',volLow:'低',volMute:'静音',dayShort:'第{n}天',filterAll:'全部',mistakeStats:'共 {n} 条 · 最常错：{m}',redoAll:'重练错题',deleteBtn:'删除',deletedOne:'已删除该条错题。',noRedoable:'当前筛选下没有可重练的题目。',redoQueueDone:'错题重练完成，全部清空！',checkinItem:'并获赠道具：',dailyTitle:'每日签到',dailyBtn:'签到领积分',dailyBtnDone:'今日已签到',dailyDone:'已连续签到 {n} 天，明天再来。',dailyReward:'连续签 {s} 天可得 {n} 积分。',checkinDone:'签到成功，获得 {n} 积分（连续 {s} 天）。',taskTitle:'今日任务',taskSub:'答对 10 题可领 15 积分（{n}/10）',taskDone:'今日任务已完成，明天再战。',taskDoneMsg:'今日任务达成，额外获得 {n} 积分！',comboWord:'连击',mistakesNav:'错题本',mistakesTitle:'错题本',mistakesEmpty:'还没有错题，继续保持！',yourAnswer:'你的答案：',redoBtn:'重做这道',noRedo:'这道题不支持重做。',clearConfirm:'确定清空错题本吗？',cleared:'错题本已清空。',soundOn:'关闭音效',soundOff:'开启音效'
    },
    en:{
      brand:'Math Puzzle Park',language:'Language',totalScore:'Total Score',homeTitle:'Math Puzzle Park',
      playerName:'Player Name',playerId:'Player ID',namePlaceholder:'Enter your name',idPlaceholder:'Custom ID',
      game24:'24 Game',gameCalc:'Mental Math',gameWord:'Word Problems',gameSudoku:'Sudoku',gameMulti:'Bot Match',
      ultimateBtn:'Ultimate Test (40 to unlock)',shopBtn:'Point Shop',rankTitle:'Leaderboard',homeBtn:'Home',
      singleScore:'Score',difficulty:'Difficulty',questionType:'Question type',submitBtn:'Submit',nextBtn:'Next',
      showAnswerBtn:'Show Answer',checkBtn:'Check',newSudokuBtn:'New Sudoku',addBotBtn:'Add Bot',
      clearBtn:'Clear',startBtn:'Start',botMatch:'BOT Match',ultimateScore:'Ultimate Test',
      shopBalance:'Shop balance',shopTitle:'Point Shop',answerPlaceholder:'Enter answer',formulaPlaceholder:'Enter formula',
      qPrefix:'Question: ',correct:'Correct!',wrong:'Wrong answer. Try again.',invalid:'Please enter a valid number.',
      invalid24:'Use each of the four numbers once and make 24.',need40:'Reach 40 points to unlock the ultimate test.',
      timeUp:'Time is up!',answerIs:'Answer: ',sudokuRule:'Each row, column and 3×3 box must contain 1–9 without repetition.',
      sudokuIncomplete:'Fill in all empty cells first.',sudokuWrong:'Some cells break the sudoku rules.',sudokuCorrect:'Sudoku solved!',
      emptyBots:'Add at least one Bot.',roundDone:'Round complete!',progressLabel:'Progress',finalRank:'Final ranking',
      score:'Score',you:'You',bot:'Bot',easy:'Easy',normal:'Normal',hard:'Hard',devil:'Extreme',
      pointUnit:'pts',buy:'Buy',owned:'Owned',use:'Use',inUse:'In use',
      notEnough:'Not enough points — answer more questions.',noItem:'You do not have this item.',needGame:'Start a question before using items.',
      needMulti:'This item only works in Bot Match.',itemBar:'Items',catItem:'Power-ups',catTheme:'Themes',catBadge:'Badges',
      timeAdded:'⏱️ +10 seconds',hintUsed:'💡 Hint used, answer shown',shieldOn:'🛡️ Error shield active',
      doubleOn:'✨ Double points active',tripleOn:'🚀 Triple points active',botWeakOn:'🔻 Bots weakened this round',rerolled:'🔄 New question loaded.',skipped:'⏭️ Question skipped.',paused:'⏸️ Timer paused for 15 seconds.',digitHint:'🔍 The answer has {n} digits.',digitHint24:'🔍 Try {a} and {b} first.',shieldSaved:'🛡️ The shield absorbed that mistake — keep going.',
      buyOk:'Purchased: ',roundOver:'Round over. Press Start to play again.',stock:'Owned',toUnlock:'{n} more points to unlock the ultimate test.',ultimateShort:'Ultimate Test',type24:'24 Game',typeCalc:'Mental Math',typeWord:'Word Problems',tabHome:'Home',tabItems:'Items',tabShop:'Shop',tabMistakes:'Mistakes',heroSub:'Every correct answer levels you up. Combos multiply the reward.',bgmOn:'Music off',bgmOff:'Music on',volHigh:'High',volLow:'Low',volMute:'Mute',dayShort:'Day {n}',filterAll:'All',mistakeStats:'{n} total · most missed: {m}',redoAll:'Practice mistakes',deleteBtn:'Delete',deletedOne:'Entry deleted.',noRedoable:'Nothing to practice in this filter.',redoQueueDone:'All mistakes cleared!',checkinItem:'Bonus item: ',dailyTitle:'Daily Check-in',dailyBtn:'Check in',dailyBtnDone:'Checked in today',dailyDone:'{n}-day streak. See you tomorrow!',dailyReward:'Check in {s} days in a row for {n} points.',checkinDone:'Checked in! +{n} points (day {s}).',taskTitle:'Today\'s Task',taskSub:'Answer 10 correctly for 15 points ({n}/10)',taskDone:'Task complete. Back tomorrow!',taskDoneMsg:'Task complete! +{n} bonus points.',comboWord:'combo',mistakesNav:'Mistakes',mistakesTitle:'Mistake Book',mistakesEmpty:'No mistakes yet — keep it up!',yourAnswer:'Your answer: ',redoBtn:'Redo',noRedo:'This question cannot be redone.',clearConfirm:'Clear the mistake book?',cleared:'Mistake book cleared.',soundOn:'Mute sound',soundOff:'Enable sound'
    },
    es:{
      brand:'Parque de Matemáticas',language:'Idioma',totalScore:'Puntuación total',homeTitle:'Parque de Matemáticas',
      playerName:'Nombre del jugador',playerId:'ID del jugador',namePlaceholder:'Escribe tu nombre',idPlaceholder:'ID personalizado',
      game24:'Juego 24',gameCalc:'Cálculo mental',gameWord:'Problemas',gameSudoku:'Sudoku',gameMulti:'Partida con bots',
      ultimateBtn:'Prueba final (40 para desbloquear)',shopBtn:'Tienda',rankTitle:'Clasificación',homeBtn:'Inicio',
      singleScore:'Puntuación',difficulty:'Dificultad',questionType:'Tipo de pregunta',submitBtn:'Enviar',nextBtn:'Siguiente',
      showAnswerBtn:'Ver respuesta',checkBtn:'Comprobar',newSudokuBtn:'Nuevo sudoku',addBotBtn:'Añadir bot',
      clearBtn:'Limpiar',startBtn:'Iniciar',botMatch:'Partida BOT',ultimateScore:'Prueba final',
      shopBalance:'Saldo',shopTitle:'Tienda de puntos',answerPlaceholder:'Escribe la respuesta',formulaPlaceholder:'Escribe la fórmula',
      qPrefix:'Pregunta: ',correct:'¡Correcto!',wrong:'Respuesta incorrecta.',invalid:'Introduce un número válido.',
      invalid24:'Usa los cuatro números una vez y obtén 24.',need40:'Consigue 40 puntos para la prueba final.',
      timeUp:'¡Se acabó el tiempo!',answerIs:'Respuesta: ',sudokuRule:'Cada fila, columna y bloque 3×3 debe tener 1–9 sin repetir.',
      sudokuIncomplete:'Completa primero las casillas.',sudokuWrong:'Hay casillas que rompen las reglas.',sudokuCorrect:'¡Sudoku resuelto!',
      emptyBots:'Añade al menos un bot.',roundDone:'¡Ronda terminada!',progressLabel:'Progreso',finalRank:'Clasificación final',
      score:'Puntos',you:'Tú',bot:'Bot',easy:'Fácil',normal:'Normal',hard:'Difícil',devil:'Extremo',
      pointUnit:'pts',buy:'Comprar',owned:'Comprado',use:'Usar',inUse:'En uso',
      notEnough:'Puntos insuficientes.',noItem:'No tienes ese objeto.',needGame:'Empieza una pregunta para usar objetos.',
      needMulti:'Solo en partidas BOT.',itemBar:'Objetos',catItem:'Objetos',catTheme:'Temas',catBadge:'Insignias',
      timeAdded:'⏱️ +10 segundos',hintUsed:'💡 Pista usada',shieldOn:'🛡️ Escudo activo',
      doubleOn:'✨ Puntos dobles activos',tripleOn:'🚀 Puntos triples activos',botWeakOn:'🔻 Bots debilitados',rerolled:'🔄 Nueva pregunta.',skipped:'⏭️ Pregunta saltada.',paused:'⏸️ Tiempo en pausa 15 s.',digitHint:'🔍 La respuesta tiene {n} dígitos.',digitHint24:'🔍 Prueba primero {a} y {b}.',shieldSaved:'🛡️ El escudo evitó el fallo, sigue intentando.',
      buyOk:'Comprado: ',roundOver:'Ronda terminada. Pulsa Iniciar.',stock:'Tienes',toUnlock:'{n} puntos más para la prueba final.',ultimateShort:'Prueba final',type24:'24',typeCalc:'Cálculo',typeWord:'Problemas',tabHome:'Inicio',tabItems:'Ítems',tabShop:'Tienda',tabMistakes:'Errores',heroSub:'Cada acierto te sube de nivel. Los combos dan más puntos.',bgmOn:'Música off',bgmOff:'Música on',volHigh:'Alto',volLow:'Bajo',volMute:'Silencio',dayShort:'Día {n}',filterAll:'Todos',mistakeStats:'{n} en total · más fallado: {m}',redoAll:'Practicar errores',deleteBtn:'Borrar',deletedOne:'Entrada borrada.',noRedoable:'Nada que practicar aquí.',redoQueueDone:'¡Errores superados!',checkinItem:'Regalo: ',dailyTitle:'Registro diario',dailyBtn:'Registrarme',dailyBtnDone:'Registrado hoy',dailyDone:'Racha de {n} días. ¡Hasta mañana!',dailyReward:'{s} días seguidos = {n} puntos.',checkinDone:'¡Registrado! +{n} puntos (día {s}).',taskTitle:'Tarea de hoy',taskSub:'Acierta 10 preguntas para 15 puntos ({n}/10)',taskDone:'Tarea completada. ¡Vuelve mañana!',taskDoneMsg:'¡Tarea completada! +{n} puntos.',comboWord:'combo',mistakesNav:'Errores',mistakesTitle:'Cuaderno de errores',mistakesEmpty:'Aún no hay errores, ¡sigue así!',yourAnswer:'Tu respuesta: ',redoBtn:'Repetir',noRedo:'Esta pregunta no se puede repetir.',clearConfirm:'¿Vaciar el cuaderno de errores?',cleared:'Cuaderno vaciado.',soundOn:'Silenciar',soundOff:'Activar sonido'
    },
    ja:{
      brand:'数学パズルパーク',language:'言語',totalScore:'合計スコア',homeTitle:'数学パズルパーク',
      playerName:'プレイヤー名',playerId:'プレイヤー ID',namePlaceholder:'名前を入力',idPlaceholder:'ID を入力',
      game24:'24ゲーム',gameCalc:'暗算',gameWord:'文章題',gameSudoku:'数独',gameMulti:'ボット対戦',
      ultimateBtn:'最終テスト（40点で解放）',shopBtn:'ポイントショップ',rankTitle:'ランキング',homeBtn:'ホーム',
      singleScore:'スコア',difficulty:'難易度',questionType:'問題の種類',submitBtn:'回答する',nextBtn:'次の問題',
      showAnswerBtn:'答えを見る',checkBtn:'確認',newSudokuBtn:'新しい数独',addBotBtn:'ボット追加',
      clearBtn:'クリア',startBtn:'開始',botMatch:'BOT対戦',ultimateScore:'最終テスト',
      shopBalance:'残高',shopTitle:'ポイントショップ',answerPlaceholder:'答えを入力',formulaPlaceholder:'式を入力',
      qPrefix:'問題：',correct:'正解！',wrong:'不正解です。',invalid:'有効な数値を入力してください。',
      invalid24:'4つの数字を1回ずつ使って24にしてください。',need40:'合計40点で最終テストが解放されます。',
      timeUp:'時間切れ！',answerIs:'答え: ',sudokuRule:'各行・列・3×3ブロックに1〜9を重複なく入れます。',
      sudokuIncomplete:'空欄をすべて埋めてください。',sudokuWrong:'ルール違反のマスがあります。',sudokuCorrect:'数独クリア！',
      emptyBots:'ボットを1人以上追加してください。',roundDone:'ラウンド終了！',progressLabel:'進捗',finalRank:'最終順位',
      score:'スコア',you:'あなた',bot:'ボット',easy:'簡単',normal:'普通',hard:'難しい',devil:'極限',
      pointUnit:'pt',buy:'購入',owned:'購入済み',use:'使う',inUse:'使用中',
      notEnough:'ポイントが足りません。',noItem:'そのアイテムを持っていません。',needGame:'問題を始めてから使えます。',
      needMulti:'ボット対戦でのみ使えます。',itemBar:'アイテム',catItem:'アイテム',catTheme:'テーマ',catBadge:'バッジ',
      timeAdded:'⏱️ 残り時間 +10秒',hintUsed:'💡 ヒントを使用しました',shieldOn:'🛡️ ミス防止シールド有効',
      doubleOn:'✨ 2倍ポイント有効',tripleOn:'🚀 3倍ポイント有効',botWeakOn:'🔻 ボットを弱体化しました',rerolled:'🔄 新しい問題に変更しました。',skipped:'⏭️ この問題をスキップしました。',paused:'⏸️ 残り時間を15秒停止しました。',digitHint:'🔍 答えは {n} 桁です。',digitHint24:'🔍 まず {a} と {b} を使ってみましょう。',shieldSaved:'🛡️ シールドがミスを防ぎました。続けてください。',
      buyOk:'購入しました：',roundOver:'終了しました。「開始」でもう一度。',stock:'所持',toUnlock:'あと {n} 点で最終テスト解放。',ultimateShort:'最終テスト',type24:'24ゲーム',typeCalc:'暗算',typeWord:'文章題',tabHome:'ホーム',tabItems:'アイテム',tabShop:'ショップ',tabMistakes:'まちがい',heroSub:'1問ごとにレベルアップ。コンボで加点アップ。',bgmOn:'BGM オフ',bgmOff:'BGM オン',volHigh:'大',volLow:'小',volMute:'消音',dayShort:'{n}日目',filterAll:'すべて',mistakeStats:'全 {n} 件 · 最多ミス：{m}',redoAll:'まとめて復習',deleteBtn:'削除',deletedOne:'削除しました。',noRedoable:'復習できる問題がありません。',redoQueueDone:'苦手を全部クリア！',checkinItem:'プレゼント：',dailyTitle:'デイリーチェックイン',dailyBtn:'チェックイン',dailyBtnDone:'本日チェックイン済み',dailyDone:'{n}日連続チェックイン中。また明日！',dailyReward:'{s}日連続で {n} ポイント。',checkinDone:'チェックイン成功！+{n} ポイント（{s}日連続）。',taskTitle:'今日のタスク',taskSub:'10問正解で15ポイント（{n}/10）',taskDone:'今日のタスク完了。また明日！',taskDoneMsg:'タスク達成！+{n} ポイント。',comboWord:'コンボ',mistakesNav:'間違いノート',mistakesTitle:'間違いノート',mistakesEmpty:'まだ間違いはありません。',yourAnswer:'あなたの答え：',redoBtn:'もう一度',noRedo:'この問題はやり直せません。',clearConfirm:'間違いノートを消去しますか？',cleared:'間違いノートを消去しました。',soundOn:'音を消す',soundOff:'音を出す'
    },
    ko:{
      brand:'수학 퍼즐 파크',language:'언어',totalScore:'총점',homeTitle:'수학 퍼즐 파크',
      playerName:'플레이어 이름',playerId:'플레이어 ID',namePlaceholder:'이름 입력',idPlaceholder:'ID 입력',
      game24:'24 게임',gameCalc:'암산',gameWord:'응용 문제',gameSudoku:'스도쿠',gameMulti:'봇 대결',
      ultimateBtn:'최종 테스트 (40점 해제)',shopBtn:'포인트 상점',rankTitle:'순위',homeBtn:'홈',
      singleScore:'점수',difficulty:'난이도',questionType:'문제 유형',submitBtn:'답 제출',nextBtn:'다음',
      showAnswerBtn:'정답 보기',checkBtn:'확인',newSudokuBtn:'새 스도쿠',addBotBtn:'봇 추가',
      clearBtn:'초기화',startBtn:'시작',botMatch:'봇 대결',ultimateScore:'최종 테스트',
      shopBalance:'잔액',shopTitle:'포인트 상점',answerPlaceholder:'답 입력',formulaPlaceholder:'식 입력',
      qPrefix:'문제: ',correct:'정답!',wrong:'오답입니다.',invalid:'올바른 숫자를 입력하세요.',
      invalid24:'네 숫자를 한 번씩 사용해 24를 만드세요.',need40:'총점 40점이면 최종 테스트가 열립니다.',
      timeUp:'시간 초과!',answerIs:'정답: ',sudokuRule:'각 행, 열, 3×3칸에 1~9를 중복 없이 채우세요.',
      sudokuIncomplete:'빈칸을 먼저 채워 주세요.',sudokuWrong:'규칙에 맞지 않는 칸이 있습니다.',sudokuCorrect:'스도쿠 완성!',
      emptyBots:'봇을 하나 이상 추가하세요.',roundDone:'라운드 종료!',progressLabel:'진행',finalRank:'최종 순위',
      score:'점수',you:'나',bot:'봇',easy:'쉬움',normal:'보통',hard:'어려움',devil:'극한',
      pointUnit:'점',buy:'구매',owned:'보유중',use:'사용',inUse:'사용중',
      notEnough:'포인트가 부족합니다.',noItem:'해당 아이템이 없습니다.',needGame:'문제를 시작한 뒤 사용할 수 있습니다.',
      needMulti:'봇 대결에서만 사용할 수 있습니다.',itemBar:'아이템',catItem:'아이템',catTheme:'테마',catBadge:'배지',
      timeAdded:'⏱️ 남은 시간 +10초',hintUsed:'💡 힌트를 사용했습니다',shieldOn:'🛡️ 실수 방지 실드 활성',
      doubleOn:'✨ 2배 점수 활성',tripleOn:'🚀 3배 점수 활성',botWeakOn:'🔻 봇이 약화되었습니다',rerolled:'🔄 새 문제로 바꿨습니다.',skipped:'⏭️ 이 문제를 건너뛰었습니다.',paused:'⏸️ 남은 시간 15초 정지.',digitHint:'🔍 정답은 {n}자리입니다.',digitHint24:'🔍 먼저 {a}와 {b}를 사용해 보세요.',shieldSaved:'🛡️ 실드를 막았습니다. 계속 도전하세요.',
      buyOk:'구매 완료: ',roundOver:'라운드 종료. 시작을 누르세요.',stock:'보유',toUnlock:'{n}점 더 모으면 최종 테스트 해제.',ultimateShort:'최종 테스트',type24:'24 게임',typeCalc:'암산',typeWord:'응용 문제',tabHome:'홈',tabItems:'아이템',tabShop:'상점',tabMistakes:'오답',heroSub:'한 문제마다 레벨업. 콤보가 쌓이면 더 많은 점수.',bgmOn:'BGM 끄기',bgmOff:'BGM 켜기',volHigh:'크게',volLow:'작게',volMute:'음소거',dayShort:'{n}일차',filterAll:'전체',mistakeStats:'총 {n}개 · 최다 오답: {m}',redoAll:'오답 다시 풀기',deleteBtn:'삭제',deletedOne:'삭제했습니다.',noRedoable:'다시 풀 문제가 없습니다.',redoQueueDone:'오답 정리 완료!',checkinItem:'사은품: ',dailyTitle:'일일 출석',dailyBtn:'출석 체크',dailyBtnDone:'오늘 출석 완료',dailyDone:'{n}일 연속 출석 중. 내일 또 만나요!',dailyReward:'{s}일 연속 출석하면 {n}점.',checkinDone:'출석 완료! +{n}점 ({s}일 연속).',taskTitle:'오늘의 과제',taskSub:'10문제 정답 시 15점 ({n}/10)',taskDone:'오늘 과제 완료. 내일 또!',taskDoneMsg:'과제 달성! +{n}점.',comboWord:'콤보',mistakesNav:'오답 노트',mistakesTitle:'오답 노트',mistakesEmpty:'아직 오답이 없습니다.',yourAnswer:'내 답: ',redoBtn:'다시 풀기',noRedo:'이 문제는 다시 풀 수 없습니다.',clearConfirm:'오답 노트를 비울까요?',cleared:'오답 노트를 비웠습니다.',soundOn:'소리 끄기',soundOff:'소리 켜기'
    },
    fr:{
      brand:'Parc de mathématiques',language:'Langue',totalScore:'Score total',homeTitle:'Parc de mathématiques',
      playerName:'Nom du joueur',playerId:'ID du joueur',namePlaceholder:'Saisissez votre nom',idPlaceholder:'ID personnalisé',
      game24:'Jeu du 24',gameCalc:'Calcul mental',gameWord:'Problèmes',gameSudoku:'Sudoku',gameMulti:'Partie contre bots',
      ultimateBtn:'Test final (40 pour débloquer)',shopBtn:'Boutique',rankTitle:'Classement',homeBtn:'Accueil',
      singleScore:'Score',difficulty:'Difficulté',questionType:'Type de question',submitBtn:'Valider',nextBtn:'Suivant',
      showAnswerBtn:'Voir la réponse',checkBtn:'Vérifier',newSudokuBtn:'Nouveau sudoku',addBotBtn:'Ajouter un bot',
      clearBtn:'Effacer',startBtn:'Commencer',botMatch:'Match contre BOT',ultimateScore:'Test final',
      shopBalance:'Solde',shopTitle:'Boutique de points',answerPlaceholder:'Saisir la réponse',formulaPlaceholder:'Saisir la formule',
      qPrefix:'Question : ',correct:'Bonne réponse !',wrong:'Réponse incorrecte.',invalid:'Saisissez un nombre valide.',
      invalid24:'Utilisez les quatre nombres une fois pour obtenir 24.',need40:'Atteignez 40 points pour le test final.',
      timeUp:'Temps écoulé !',answerIs:'Réponse : ',sudokuRule:'Chaque ligne, colonne et bloc 3×3 doit contenir 1–9 sans répétition.',
      sudokuIncomplete:'Complétez d’abord toutes les cases.',sudokuWrong:'Certaines cases violent les règles.',sudokuCorrect:'Sudoku réussi !',
      emptyBots:'Ajoutez au moins un bot.',roundDone:'Manche terminée !',progressLabel:'Progression',finalRank:'Classement final',
      score:'Points',you:'Vous',bot:'Bot',easy:'Facile',normal:'Moyen',hard:'Difficile',devil:'Extrême',
      pointUnit:'pts',buy:'Acheter',owned:'Acheté',use:'Utiliser',inUse:'En cours',
      notEnough:'Points insuffisants.',noItem:'Vous n’avez pas cet objet.',needGame:'Commencez une question pour utiliser un objet.',
      needMulti:'Uniquement en partie contre bots.',itemBar:'Objets',catItem:'Objets',catTheme:'Thèmes',catBadge:'Badges',
      timeAdded:'⏱️ +10 secondes',hintUsed:'💡 Indice utilisé',shieldOn:'🛡️ Bouclier anti-erreur actif',
      doubleOn:'✨ Points doublés actifs',tripleOn:'🚀 Points triplés actifs',botWeakOn:'🔻 Bots affaiblis',rerolled:'🔄 Nouvelle question chargée.',skipped:'⏭️ Question passée.',paused:'⏸️ Chrono en pause 15 s.',digitHint:'🔍 La réponse a {n} chiffres.',digitHint24:'🔍 Essayez d’abord {a} et {b}.',shieldSaved:'🛡️ Le bouclier a annulé l’erreur, continuez.',
      buyOk:'Acheté : ',roundOver:'Manche terminée. Appuyez sur Commencer.',stock:'Possédé',toUnlock:'Encore {n} points pour le test final.',ultimateShort:'Test final',type24:'Jeu 24',typeCalc:'Calcul',typeWord:'Problèmes',tabHome:'Accueil',tabItems:'Objets',tabShop:'Boutique',tabMistakes:'Erreurs',heroSub:'Chaque bonne réponse te fait monter de niveau. Les combos rapportent plus.',bgmOn:'Musique off',bgmOff:'Musique on',volHigh:'Fort',volLow:'Faible',volMute:'Muet',dayShort:'Jour {n}',filterAll:'Tout',mistakeStats:'{n} au total · plus raté : {m}',redoAll:'Réviser',deleteBtn:'Supprimer',deletedOne:'Entrée supprimée.',noRedoable:'Rien à réviser ici.',redoQueueDone:'Toutes les erreurs surmontées !',checkinItem:'Cadeau : ',dailyTitle:'Connexion quotidienne',dailyBtn:'Pointer',dailyBtnDone:'Déjà pointé',dailyDone:'Série de {n} jours. À demain !',dailyReward:'{s} jours de suite = {n} points.',checkinDone:'Pointage réussi ! +{n} points (jour {s}).',taskTitle:'Défi du jour',taskSub:'10 bonnes réponses = 15 points ({n}/10)',taskDone:'Défi terminé. À demain !',taskDoneMsg:'Défi réussi ! +{n} points.',comboWord:'combo',mistakesNav:'Erreurs',mistakesTitle:'Carnet d’erreurs',mistakesEmpty:'Aucune erreur pour l’instant, continuez !',yourAnswer:'Votre réponse : ',redoBtn:'Refaire',noRedo:'Cette question ne peut pas être refaite.',clearConfirm:'Vider le carnet d’erreurs ?',cleared:'Carnet vidé.',soundOn:'Couper le son',soundOff:'Activer le son'
    }
  };

  /* ===== 商品（精简为真正有用的 12 件） ===== */
  const SHOP_ITEMS=[
    {id:'time_extend',category:'item',consume:true,price:12,emoji:'⏱️',
     name:{zh:'时间延长器',en:'Time Extender'},desc:{zh:'当前题目倒计时 +10 秒。',en:'Add 10 seconds to the current timer.'}},
    {id:'hint_card',category:'item',consume:true,price:16,emoji:'💡',
     name:{zh:'提示卡',en:'Hint Card'},desc:{zh:'直接显示本题完整答案。',en:'Reveal the full answer of this question.'}},
    {id:'digit_hint',category:'item',consume:true,price:6,emoji:'🔍',
     name:{zh:'线索卡',en:'Clue Card'},desc:{zh:'提示答案的位数或起手数字。',en:'Hint the answer length or a starting pair.'}},
    {id:'pause_card',category:'item',consume:true,price:14,emoji:'⏸️',
     name:{zh:'暂停卡',en:'Pause Card'},desc:{zh:'暂停倒计时 15 秒，想清楚再答。',en:'Freeze the timer for 15 seconds.'}},
    {id:'reroll',category:'item',consume:true,price:10,emoji:'🔄',
     name:{zh:'换一题',en:'Reroll'},desc:{zh:'换一道同难度新题，不记对错。',en:'Swap in a new question, no penalty.'}},
    {id:'skip_card',category:'item',consume:true,price:8,emoji:'⏭️',
     name:{zh:'跳过卡',en:'Skip Card'},desc:{zh:'跳过本题，不计错误进度。',en:'Skip this question without a wrong mark.'}},
    {id:'shield_card',category:'item',consume:true,price:20,emoji:'🛡️',
     name:{zh:'免错护盾',en:'Error Shield'},desc:{zh:'本题答错不计错，可以继续作答。',en:'A wrong answer is forgiven; keep trying.'}},
    {id:'double_point',category:'item',consume:true,price:22,emoji:'✨',
     name:{zh:'双倍积分卡',en:'Double Points'},desc:{zh:'本题答对时积分翻倍。',en:'Double the points for this question.'}},
    {id:'triple_point',category:'item',consume:true,price:40,emoji:'🚀',
     name:{zh:'三倍积分卡',en:'Triple Points'},desc:{zh:'本题答对时积分×3。',en:'Triple the points for this question.'}},
    {id:'bot_weak',category:'item',consume:true,price:24,emoji:'🔻',
     name:{zh:'BOT 削弱剂',en:'Weaken Bots'},desc:{zh:'BOT 对战本轮降低所有 BOT 正确率。',en:'Lower every bot’s accuracy this round.'}},

    {id:'neon',category:'theme',price:25,emoji:'🌈',themeId:'theme-neon',
     name:{zh:'霓虹乐园主题',en:'Neon Park Theme'},desc:{zh:'清爽的霓虹配色。',en:'A bright neon color theme.'}},
    {id:'sunset',category:'theme',price:25,emoji:'🌅',themeId:'theme-sunset',
     name:{zh:'夕阳派对主题',en:'Sunset Party Theme'},desc:{zh:'温暖活泼的夕阳配色。',en:'A warm sunset color theme.'}},
    {id:'forest',category:'theme',price:30,emoji:'🌿',themeId:'theme-forest',
     name:{zh:'森林清晨主题',en:'Forest Morning Theme'},desc:{zh:'安静的森林绿配色。',en:'A calm forest green theme.'}},
    {id:'ocean',category:'theme',price:30,emoji:'🌊',themeId:'theme-ocean',
     name:{zh:'深海星夜主题',en:'Deep Ocean Theme'},desc:{zh:'沉静的深海蓝配色。',en:'A deep ocean blue theme.'}},

    {id:'crown',category:'badge',price:15,emoji:'👑',
     name:{zh:'数学王者徽章',en:'Math Champion Badge'},desc:{zh:'名字旁展示王冠。',en:'Show a crown beside your name.'}},
    {id:'rocket',category:'badge',price:10,emoji:'🚀',
     name:{zh:'火箭收藏徽章',en:'Rocket Badge'},desc:{zh:'名字旁展示火箭。',en:'Show a rocket beside your name.'}},
    {id:'trophy',category:'badge',price:22,emoji:'🏆',
     name:{zh:'迷你奖杯',en:'Mini Trophy'},desc:{zh:'名字旁展示奖杯。',en:'Show a trophy beside your name.'}}
  ];
  const ITEM_MAP={};
  SHOP_ITEMS.forEach(item=>{ITEM_MAP[item.id]=item;});
  const CONSUMABLES=SHOP_ITEMS.filter(i=>i.consume);

  const state={
    lang:'zh',totalScore:0,coins:0,owned:{},theme:'default',
    scores:{game24:0,calc:0,word:0,sudoku:0,multi:0,ultimate:0},
    playerName:'',playerId:'',
    progress:{game24:[],calc:[],word:[],sudoku:[],multi:[],ultimate:[]},
    questions:{},
    timer:{id:null,mode:null,left:0,limit:0},
    answered:{},
    buffs:{mult:1,shield:false,botWeak:false},
    soundOn:true,soundVolume:1,musicOn:false,unlockSeen:false,
    combo:0,bestCombo:0,
    mistakeFilter:'all',redoId:null,redoQueue:[],
    checkin:{last:'',streak:0},
    daily:{date:'',correct:0,done:false},
    mistakes:[],
    players:[],
    multi:{round:0,active:false,botsAnswered:false}
  };

  const $=id=>document.getElementById(id);
  const tr=key=>{
    const table=T[state.lang]||T.en;
    return table[key]!==undefined?table[key]:(T.en[key]!==undefined?T.en[key]:key);
  };
  const randomInt=(min,max)=>Math.floor(Math.random()*(max-min+1))+min;
  function shuffle(list){
    const arr=[...list];
    for(let i=arr.length-1;i>0;i--){
      const j=randomInt(0,i);
      [arr[i],arr[j]]=[arr[j],arr[i]];
    }
    return arr;
  }

  /* ===== 存档 ===== */
  function save(){
    try{
      localStorage.setItem(SAVE_KEY,JSON.stringify({
        lang:state.lang,totalScore:state.totalScore,coins:state.coins,
        owned:state.owned,theme:state.theme,scores:state.scores,
        soundOn:state.soundOn,soundVolume:state.soundVolume,musicOn:state.musicOn,unlockSeen:state.unlockSeen,
        checkin:state.checkin,daily:state.daily,mistakes:state.mistakes,
        playerName:state.playerName,playerId:state.playerId,
        rankView:state.rankView,onlineStats:state.onlineStats
      }));
    }catch(e){}
  }
  function load(){
    try{
      const data=JSON.parse(localStorage.getItem(SAVE_KEY)||'{}');
      if(T[data.lang]) state.lang=data.lang;
      state.totalScore=Math.max(0,Math.floor(Number(data.totalScore)||0));
      const coins=Number(data.coins);
      state.coins=Number.isFinite(coins)?Math.max(0,Math.floor(coins)):state.totalScore;

      const owned={};
      const rawOwned=data.owned;
      if(Array.isArray(rawOwned)){
        rawOwned.forEach(id=>{if(ITEM_MAP[id]&&!ITEM_MAP[id].consume) owned[id]=true;});
      }else if(rawOwned&&typeof rawOwned==='object'){
        Object.keys(rawOwned).forEach(id=>{
          const item=ITEM_MAP[id];
          if(!item) return;
          if(item.consume){
            const n=Math.max(0,Math.floor(Number(rawOwned[id])||0));
            if(n>0) owned[id]=n;
          }else if(rawOwned[id]){
            owned[id]=true;
          }
        });
      }
      state.owned=owned;

      state.theme=SHOP_ITEMS.some(i=>i.themeId===data.theme&&owned[i.id])?data.theme:'default';
      if(!SHOP_ITEMS.some(i=>i.themeId===data.theme&&owned[i.id])) state.theme='default';

      if(data.scores&&typeof data.scores==='object'){
        Object.keys(state.scores).forEach(k=>{
          const v=Number(data.scores[k]);
          if(Number.isFinite(v)&&v>0) state.scores[k]=Math.floor(v);
        });
      }
      const vol=Number(data.soundVolume);
      state.soundVolume=data.soundOn===false||vol===0?0:(vol>0?(vol>0.75?1:0.5):1);
      state.soundOn=state.soundVolume>0;
      state.musicOn=!!data.musicOn;
      if(data.checkin&&typeof data.checkin==='object'){
        state.checkin={
          last:typeof data.checkin.last==='string'?data.checkin.last:'',
          streak:Math.max(0,Math.floor(Number(data.checkin.streak)||0))
        };
      }
      if(data.daily&&typeof data.daily==='object'){
        state.daily={
          date:typeof data.daily.date==='string'?data.daily.date:'',
          correct:Math.max(0,Math.floor(Number(data.daily.correct)||0)),
          done:!!data.daily.done
        };
      }
      state.unlockSeen=!!data.unlockSeen||state.totalScore>=40;
      if(Array.isArray(data.mistakes)){
        state.mistakes=data.mistakes.filter(m=>m&&typeof m.mode==='string'&&typeof m.text==='string').slice(0,60);
      }
      state.playerName=typeof data.playerName==='string'?data.playerName.slice(0,24):'';
      state.playerId=(typeof data.playerId==='string'&&data.playerId)
        ?data.playerId
        :('P'+Math.random().toString(36).slice(2,8).toUpperCase());
      state.rankView=['local','online','cloud'].indexOf(data.rankView)>=0?data.rankView:'local';
      if(data.onlineStats&&typeof data.onlineStats==='object'){
        const stats=data.onlineStats;
        state.onlineStats={
          games:Math.max(0,Math.floor(Number(stats.games)||0)),
          wins:Math.max(0,Math.floor(Number(stats.wins)||0)),
          best:Math.max(0,Math.floor(Number(stats.best)||0)),
          total:Math.max(0,Math.floor(Number(stats.total)||0)),
          recent:Array.isArray(stats.recent)?stats.recent.filter(row=>row&&typeof row.at==='number'&&typeof row.rank==='number').slice(0,10):[]
        };
      }
    }catch(e){}
  }

  /* ===== 通用 UI ===== */
  function setStatus(id,text,kind){
    const el=$(id);
    if(!el) return;
    el.textContent=text||'';
    el.className='status'+(kind?' '+kind:'');
  }
  function setTimerText(text,urgent){
    $('topTimer').textContent=text;
    const pill=$('timerPill');
    pill.classList.toggle('urgent',!!urgent);
    pill.classList.toggle('idle',text==='—'||text==='');
  }
  function levelFor(mode){
    if(mode==='game24') return $('diff24').value;
    if(mode==='calc') return $('diffCalc').value;
    if(mode==='word') return $('diffWord').value;
    if(mode==='sudoku') return $('diffSudoku').value;
    if(mode==='multi') return $('multiDifficulty').value;
    return 'devil';
  }
  function badgeText(){
    return SHOP_ITEMS.filter(i=>i.category==='badge'&&state.owned[i.id]).map(i=>i.emoji).join(' ');
  }
  function displayName(){
    return state.playerName.trim()||tr('you');
  }

  /* ===== 音效引擎 v2（WebAudio 实时合成：振荡器 + 噪声 + 滑音 + 和声） ===== */
  let audioCtx=null;
  let masterGain=null;
  let sfgGain=null;
  let musicGain=null;
  let noiseBuf=null;
  function volumeLevel(){
    const v=state.soundVolume;
    return typeof v==='number'?v:1;
  }
  function soundOn(){
    return state.soundOn!==false&&volumeLevel()>0;
  }
  function ensureAudio(){
    if(!soundOn()&&!(state.musicOn&&volumeLevel()>0)) return false;
    try{
      const Ctx=window.AudioContext||window.webkitAudioContext;
      if(!Ctx) return false;
      if(!audioCtx){
        audioCtx=new Ctx();
        masterGain=audioCtx.createGain();
        masterGain.gain.value=1;
        masterGain.connect(audioCtx.destination);
        sfgGain=audioCtx.createGain();
        sfgGain.gain.value=1;
        sfgGain.connect(masterGain);
        musicGain=audioCtx.createGain();
        musicGain.gain.value=0.42;
        musicGain.connect(masterGain);
      }
      if(audioCtx.state==='suspended') audioCtx.resume();
      return true;
    }catch(err){
      return false;
    }
  }
  function midi(n){return 440*Math.pow(2,(n-69)/12);}
  /* 单个振荡器音符：支持频率滑音 */
  function tone(freq,start,dur,opt){
    opt=opt||{};
    if(!audioCtx) return;
    const osc=audioCtx.createOscillator();
    const gain=audioCtx.createGain();
    osc.type=opt.type||'sine';
    const t0=audioCtx.currentTime+start;
    const vol=(opt.vol===undefined?0.12:opt.vol)*volumeLevel();
    osc.frequency.setValueAtTime(freq,t0);
    if(opt.to) osc.frequency.exponentialRampToValueAtTime(Math.max(40,opt.to),t0+dur);
    if(opt.detune) osc.detune.value=opt.detune;
    gain.gain.setValueAtTime(0.0001,t0);
    gain.gain.exponentialRampToValueAtTime(Math.max(0.0002,vol),t0+(opt.attack||0.015));
    gain.gain.exponentialRampToValueAtTime(0.0001,t0+dur);
    osc.connect(gain);
    gain.connect(opt.bus==='music'?musicGain:sfgGain);
    osc.start(t0);
    osc.stop(t0+dur+0.04);
  }
  function noiseHit(start,dur,opt){
    opt=opt||{};
    if(!audioCtx) return;
    if(!noiseBuf){
      const len=Math.floor(audioCtx.sampleRate*0.5);
      noiseBuf=audioCtx.createBuffer(1,len,audioCtx.sampleRate);
      const data=noiseBuf.getChannelData(0);
      for(let i=0;i<len;i++) data[i]=Math.random()*2-1;
    }
    const src=audioCtx.createBufferSource();
    src.buffer=noiseBuf;
    const filter=audioCtx.createBiquadFilter();
    filter.type=opt.filter||'lowpass';
    filter.frequency.setValueAtTime(opt.freq||1200,audioCtx.currentTime+start);
    const gain=audioCtx.createGain();
    const t0=audioCtx.currentTime+start;
    const vol=(opt.vol===undefined?0.08:opt.vol)*volumeLevel();
    gain.gain.setValueAtTime(vol,t0);
    gain.gain.exponentialRampToValueAtTime(0.0001,t0+dur);
    src.connect(filter);
    filter.connect(gain);
    gain.connect(sfgGain);
    src.start(t0);
    src.stop(t0+dur+0.02);
  }
  function chord(notes,start,dur,vol,type){
    notes.forEach((n,i)=>tone(midi(n),start+i*0.006,dur,{type:type||'triangle',vol:vol||0.05}));
  }
  function playSound(kind,shift){
    if(!soundOn()) return;
    if(!ensureAudio()) return;
    const off=shift||0;
    try{
      switch(kind){
        case 'correct': {
          const base=[72,76,79,84];
          const n=Math.min(4,3+Math.max(0,(state.combo||0)-1));
          for(let i=0;i<n;i++) tone(midi(base[i%4])+off,i*0.075,0.16,{type:'triangle',vol:0.13});
          tone(midi(96)+off,0.16,0.3,{type:'sine',vol:0.05});
          tone(midi(100)+off,0.2,0.26,{type:'sine',vol:0.035});
          noiseHit(0.02,0.12,{freq:5200,filter:'highpass',vol:0.03});
          break;
        }
        case 'wrong': {
          tone(240+off,0,0.26,{type:'sawtooth',vol:0.1,to:120});
          tone(196+off,0.02,0.22,{type:'square',vol:0.05,to:98});
          noiseHit(0,0.18,{freq:700,vol:0.12});
          noiseHit(0.14,0.2,{freq:320,vol:0.08});
          break;
        }
        case 'timeout': {
          [69,65,60,53].forEach((n,i)=>tone(midi(n)+off,i*0.14,0.22,{type:'triangle',vol:0.11}));
          tone(60,0.55,0.5,{type:'sine',vol:0.09,to:42});
          noiseHit(0.5,0.35,{freq:400,vol:0.07});
          break;
        }
        case 'coin': {
          [84,88,91,96].forEach((n,i)=>tone(midi(n)+off,i*0.05,0.14,{type:'square',vol:0.055}));
          tone(midi(100),0.2,0.35,{type:'sine',vol:0.05});
          noiseHit(0,0.3,{freq:6000,filter:'highpass',vol:0.025});
          break;
        }
        case 'item':
        case 'powerup': {
          tone(320,0,0.3,{type:'square',vol:0.06,to:1100});
          tone(midi(88),0.12,0.16,{type:'triangle',vol:0.09});
          tone(midi(92),0.2,0.18,{type:'triangle',vol:0.09});
          tone(midi(96),0.28,0.3,{type:'sine',vol:0.06});
          noiseHit(0,0.25,{freq:2600,filter:'bandpass',vol:0.05});
          break;
        }
        case 'shield': {
          tone(1400,0,0.5,{type:'sine',vol:0.07,to:700});
          tone(2100,0,0.35,{type:'sine',vol:0.04,to:1200});
          noiseHit(0,0.18,{freq:4000,filter:'highpass',vol:0.04});
          break;
        }
        case 'pause': {
          tone(midi(79),0,0.2,{type:'sine',vol:0.09});
          tone(midi(72),0.14,0.28,{type:'sine',vol:0.08});
          break;
        }
        case 'checkin':
        case 'levelup': {
          [72,76,79,84,88].forEach((n,i)=>tone(midi(n)+off,i*0.075,0.2,{type:'triangle',vol:0.11}));
          chord([72,76,79],0.34,0.5,0.045,'triangle');
          noiseHit(0.32,0.22,{freq:5000,filter:'highpass',vol:0.03});
          break;
        }
        case 'unlock': {
          [60,64,67,72,76,79].forEach((n,i)=>tone(midi(n)+off,i*0.09,0.24,{type:'square',vol:0.07}));
          chord([60,64,67,72],0.5,0.8,0.05,'triangle');
          noiseHit(0.45,0.4,{freq:3000,filter:'bandpass',vol:0.05});
          break;
        }
        case 'sudoku': {
          [72,76,79,84].forEach((n,i)=>tone(midi(n)+off,i*0.06,0.2,{type:'sine',vol:0.1}));
          chord([64,67,72],0.2,0.6,0.05,'triangle');
          break;
        }
        case 'tick': {
          tone(off?2000:1500,0,0.045,{type:'square',vol:0.05});
          break;
        }
        case 'delete': {
          tone(420,0,0.1,{type:'triangle',vol:0.07,to:220});
          noiseHit(0,0.09,{freq:900,vol:0.04});
          break;
        }
        case 'click': {
          tone(760,0,0.05,{type:'triangle',vol:0.05,to:620});
          break;
        }
        default: break;
      }
    }catch(err){}
  }
  /* 背景音乐：程序化 32 步芯片音乐循环 */
  const MUSIC_MELODY=[
    [72,0],[76,1],[79,2],[84,3],[79,4],[76,5],[74,6],[71,7],
    [69,8],[72,9],[76,10],[81,11],[76,12],[72,13],[71,14],[67,15],
    [74,16],[77,17],[81,18],[86,19],[81,20],[77,21],[76,22],[72,23],
    [67,24],[71,25],[74,26],[79,27],[74,28],[71,29],[69,30],[67,31]
  ];
  const MUSIC_BASS=[[36,0],[45,8],[41,16],[43,24]];
  let musicTimer=null;
  let musicStep=0;
  function musicTick(){
    if(!state.musicOn||!soundOn()){stopMusic();return;}
    if(!ensureAudio()) return;
    const step=musicStep%32;
    MUSIC_MELODY.forEach(n=>{if(n[1]===step) tone(midi(n[0]),0,0.2,{type:'square',vol:0.035,bus:'music'});});
    MUSIC_BASS.forEach(n=>{if(n[1]===step) tone(midi(n[0]),0,0.42,{type:'triangle',vol:0.07,bus:'music'});});
    if(step%4===0) noiseHit(0,0.05,{freq:6000,filter:'highpass',vol:0.012});
    if(step===0||step===16) noiseHit(0,0.12,{freq:180,vol:0.03});
    musicStep+=1;
  }
  function startMusic(){
    if(!state.musicOn||!soundOn()) return;
    if(musicTimer) return;
    if(!ensureAudio()) return;
    musicStep=0;
    musicTick();
    musicTimer=setInterval(musicTick,215);
  }
  function stopMusic(){
    if(musicTimer){clearInterval(musicTimer);musicTimer=null;}
  }
  function renderMusicBtn(){
    const btn=$('musicBtn');
    if(!btn) return;
    btn.classList.toggle('music-on',!!state.musicOn&&soundOn());
    btn.setAttribute('aria-pressed',state.musicOn?'true':'false');
    btn.title=(state.musicOn?tr('bgmOn'):tr('bgmOff'));
  }

  /* ===== 游戏手感：飘分 / 连击横幅 / 抖动 / 闪光 ===== */
  function floatText(text,color,anchor){
    const el=document.createElement('div');
    el.className='float-score';
    el.textContent=text;
    el.style.color=color||'#1f8a5b';
    let top=window.innerHeight*0.42,left=window.innerWidth/2;
    if(anchor&&anchor.getBoundingClientRect){
      const r=anchor.getBoundingClientRect();
      if(r.width){top=r.top+r.height*0.35;left=r.left+r.width/2;}
    }
    el.style.top=top+'px';
    el.style.left=left+'px';
    document.body.appendChild(el);
    setTimeout(()=>el.remove(),1100);
  }
  function comboBanner(n){
    const el=document.createElement('div');
    el.className='combo-banner';
    el.textContent='🔥 '+tr('comboWord')+' ×'+n+'!';
    document.body.appendChild(el);
    setTimeout(()=>el.remove(),1200);
  }
  function bumpPill(id){
    const el=$(id);
    if(!el) return;
    const target=el.classList.contains('pill')?el:(el.closest('.pill')||el);
    target.classList.remove('bump');
    void target.offsetWidth;
    target.classList.add('bump');
  }
  function animateAnswer(mode,ok){
    const ids=modeIds(mode);
    const box=$(ids.q);
    if(!box) return;
    box.classList.remove('shake','flash-good');
    void box.offsetWidth;
    box.classList.add(ok?'flash-good':'shake');
  }
  function playCorrect(){
    const shift=Math.min(6,Math.max(0,(state.combo||0)-1))*35;
    playSound('correct',shift);
  }
  function renderSoundBtn(){
    const btn=$('soundBtn');
    if(!btn) return;
    const v=volumeLevel();
    btn.textContent=v>0.75?'🔊':(v>0?'🔉':'🔇');
    btn.setAttribute('aria-pressed',v>0?'true':'false');
    btn.title=(v>0?tr('soundOn'):tr('soundOff'))+' · '+(v>0.75?tr('volHigh'):(v>0?tr('volLow'):tr('volMute')));
  }

  /* ===== 连击奖励 ===== */
  function registerResult(ok){
    state.combo=ok?state.combo+1:0;
    if(state.combo>state.bestCombo) state.bestCombo=state.combo;
    const pill=$('comboPill');
    if(pill){
      $('comboNum').textContent=state.combo;
      pill.classList.toggle('hidden',state.combo<2);
    }
  }
  function comboBonus(){
    return state.combo>=3?Math.min(5,state.combo-2):0;
  }

  /* ===== 日期工具 / 每日签到 / 每日任务 ===== */
  function dateKey(d){
    return d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0');
  }
  function todayKey(){return dateKey(new Date());}
  function yesterdayKey(){const d=new Date();d.setDate(d.getDate()-1);return dateKey(d);}
  function syncDaily(){
    if(state.daily.date!==todayKey()){
      state.daily={date:todayKey(),correct:0,done:false};
    }
  }
  function renderDaily(){
    syncDaily();
    const sub=$('dailySub'),btn=$('dailyBtn'),taskSub=$('taskSub'),fill=$('taskFill'),msg=$('dailyMsg');
    if(!sub||!btn||!taskSub) return;
    const done=state.checkin.last===todayKey();
    if(done){
      sub.textContent=tr('dailyDone').replace('{n}',String(state.checkin.streak));
      btn.textContent=tr('dailyBtnDone');
      btn.disabled=true;
    }else{
      const nextStreak=state.checkin.last===yesterdayKey()?state.checkin.streak+1:1;
      const reward=10+Math.min(20,Math.max(0,nextStreak-1)*2);
      sub.textContent=tr('dailyReward').replace('{s}',String(nextStreak)).replace('{n}',String(reward));
      btn.textContent=tr('dailyBtn');
      btn.disabled=false;
    }
    renderCheckinWeek();
    taskSub.textContent=state.daily.done?tr('taskDone'):tr('taskSub').replace('{n}',String(state.daily.correct));
    if(fill) fill.style.width=Math.min(100,state.daily.correct/10*100)+'%';
    if(msg&&!msg.textContent) msg.textContent='';
  }
  const CHECKIN_REWARDS=[
    {coins:10},{coins:12},{coins:14,item:'hint_card'},{coins:16},
    {coins:18},{coins:20},{coins:30,item:'double_point'}
  ];
  function rewardOf(dayIndex){return CHECKIN_REWARDS[((dayIndex%7)+7)%7];}
  function addItem(id,count){
    if(!id) return;
    state.owned[id]=(state.owned[id]||0)+(count||1);
    save();
    renderItemBar();
  }
  function renderCheckinWeek(){
    const wrap=$('checkinWeek');
    if(!wrap) return;
    wrap.innerHTML='';
    const done=state.checkin.last===todayKey();
    const streak=state.checkin.streak||0;
    const cycle=streak===0?0:(streak%7===0?7:streak%7);
    const filled=done?(((streak-1)%7)+1):cycle;
    const nextIndex=done?-1:(cycle%7);
    for(let i=0;i<7;i++){
      const reward=CHECKIN_REWARDS[i];
      const cell=document.createElement('div');
      cell.className='checkin-day';
      if(i<filled) cell.classList.add('claimed');
      if(i===nextIndex) cell.classList.add('next');
      const day=document.createElement('b');
      day.textContent=tr('dayShort').replace('{n}',String(i+1));
      const val=document.createElement('span');
      const itemId=reward.item;
      const itemName=itemId&&ITEM_MAP[itemId]?(ITEM_MAP[itemId].name[state.lang]||ITEM_MAP[itemId].name.en):'';
      val.className='cd-val';
      const coin=document.createElement('span');
      coin.className='cd-coins';
      coin.textContent=reward.coins;
      val.appendChild(coin);
      if(itemId){
        const gift=document.createElement('span');
        gift.className='cd-gift';
        gift.textContent='🎁';
        val.appendChild(gift);
      }
      cell.appendChild(day);
      cell.appendChild(val);
      if(itemName) cell.title=itemName;
      wrap.appendChild(cell);
    }
  }
  function doCheckin(){
    if(state.checkin.last===todayKey()) return;
    const streak=state.checkin.last===yesterdayKey()?state.checkin.streak+1:1;
    state.checkin={last:todayKey(),streak:streak};
    const reward=rewardOf(streak-1);
    state.coins+=reward.coins;
    let extra='';
    if(reward.item){
      addItem(reward.item,1);
      const item=ITEM_MAP[reward.item];
      extra=' · 🎁'+(item?(item.name[state.lang]||item.name.en):'');
    }
    updateScores();save();renderDaily();playSound(reward.item?'levelup':'checkin');
    setStatus('dailyMsg',tr('checkinDone').replace('{n}',String(reward.coins)).replace('{s}',String(streak))+extra,'success');
  }
  function trackTask(){
    syncDaily();
    state.daily.correct+=1;
    let bonus=0;
    if(!state.daily.done&&state.daily.correct>=10){
      state.daily.done=true;
      bonus=15;
      state.coins+=bonus;
      state.totalScore+=bonus;
      setStatus('dailyMsg',tr('taskDoneMsg').replace('{n}',String(bonus)),'success');
      playSound('checkin');
    }
    save();renderDaily();updateScores();
    return bonus;
  }

  /* ===== 错题本 ===== */
  const MODE_LABEL={game24:'game24',calc:'gameCalc',word:'gameWord',ultimate:'ultimateScore',sudoku:'gameSudoku'};
  const REDO_PAGES={game24:'page24',calc:'pageCalc',word:'pageWord',ultimate:'pageUltimate'};
  function recordMistake(mode,input){
    if(mode==='multi') return;
    const q=(state.questions&&state.questions[mode])||null;
    const rec={
      id:Date.now().toString(36)+Math.random().toString(36).slice(2,7),
      mode:mode,
      text:(q&&q.text)?q.text:tr('gameSudoku'),
      answer:q?q.answer:null,
      displayAnswer:(q&&q.displayAnswer!==undefined&&q.displayAnswer!==null)?q.displayAnswer:'—',
      numbers:(q&&Array.isArray(q.numbers))?q.numbers.slice(0,4):null,
      input:String(input===undefined||input===null?'':input).slice(0,60),
      at:Date.now()
    };
    state.mistakes.unshift(rec);
    if(state.mistakes.length>60) state.mistakes.length=60;
    save();
    return rec;
  }
  function filteredMistakes(){
    const filter=state.mistakeFilter||'all';
    if(filter==='all') return state.mistakes.slice();
    return state.mistakes.filter(m=>m.mode===filter);
  }
  function mistakeStats(){
    const total=state.mistakes.length;
    const counts={};
    state.mistakes.forEach(m=>{counts[m.mode]=(counts[m.mode]||0)+1;});
    let top='',topN=0;
    Object.keys(counts).forEach(k=>{if(counts[k]>topN){topN=counts[k];top=k;}});
    return {total:total,counts:counts,top:top,topN:topN};
  }
  function renderMistakes(){
    const list=$('mistakeList');
    if(!list) return;
    const stats=mistakeStats();
    const count=$('mistakeCount');
    if(count) count.textContent=String(stats.total);
    const statsEl=$('mistakeStats');
    if(statsEl){
      statsEl.textContent=stats.total
        ?tr('mistakeStats').replace('{n}',String(stats.total)).replace('{m}',tr(MODE_LABEL[stats.top]||'gameCalc')+' '+stats.topN)
        :'';
    }
    const chips=$('mistakeChips');
    if(chips){
      chips.innerHTML='';
      const mk=(key,label,num)=>{
        const btn=document.createElement('button');
        btn.type='button';
        btn.className='chip'+((state.mistakeFilter||'all')===key?' active':'');
        btn.textContent=label+(num?' '+num:'');
        btn.addEventListener('click',()=>{
          state.mistakeFilter=key;
          renderMistakes();
          playSound('click');
        });
        chips.appendChild(btn);
      };
      mk('all',tr('filterAll'),stats.total);
      Object.keys(stats.counts).forEach(mode=>{
        mk(mode,tr(MODE_LABEL[mode]||'gameCalc'),stats.counts[mode]);
      });
    }
    list.innerHTML='';
    const rows=filteredMistakes();
    if(!rows.length){
      const tip=document.createElement('p');
      tip.className='leader-hint';
      tip.textContent=tr('mistakesEmpty');
      list.appendChild(tip);
      return;
    }
    rows.forEach(function(rec){
      const card=document.createElement('div');
      card.className='mistake-item';
      const head=document.createElement('div');
      head.className='mistake-head';
      const tag=document.createElement('span');
      tag.className='mistake-tag';
      tag.textContent=tr(MODE_LABEL[rec.mode]||'gameCalc');
      const time=document.createElement('span');
      time.className='mistake-time';
      time.textContent=new Date(rec.at).toLocaleString();
      head.appendChild(tag);
      head.appendChild(time);
      const del=document.createElement('button');
      del.type='button';
      del.className='del-btn';
      del.title=tr('deleteBtn');
      del.textContent='🗑';
      del.addEventListener('click',()=>{
        state.mistakes=state.mistakes.filter(m=>m!==rec);
        save();renderMistakes();playSound('delete');
        setStatus('msgMistakes',tr('deletedOne'),'info');
      });
      const q=document.createElement('p');
      q.className='mistake-q';
      q.textContent=rec.text;
      const meta=document.createElement('p');
      meta.className='mistake-meta';
      meta.textContent=tr('yourAnswer')+(rec.input||'—')+'  ·  '+tr('answerIs')+rec.displayAnswer;
      card.appendChild(head);
      card.appendChild(del);
      card.appendChild(q);
      card.appendChild(meta);
      if(REDO_PAGES[rec.mode]){
        const acts=document.createElement('div');
        acts.className='mistake-actions';
        const btn=document.createElement('button');
        btn.type='button';
        btn.className='action-btn btn-blue';
        btn.textContent=tr('redoBtn');
        btn.addEventListener('click',function(){redoMistake(rec.id);});
        acts.appendChild(btn);
        card.appendChild(acts);
      }
      list.appendChild(card);
    });
  }
  function redoMistake(id){
    const rec=state.mistakes.find(m=>m.id===id);
    if(!rec) return;
    const page=REDO_PAGES[rec.mode];
    if(!page){setStatus('msgMistakes',tr('noRedo'),'info');return;}
    if(rec.mode==='ultimate'&&state.totalScore<40){
      setStatus('msgMistakes',tr('need40'),'error');
      return;
    }
    showPage(page);
    if(rec.mode==='ultimate'&&$('ultimateType')){
      $('ultimateType').value=rec.numbers?'game24':'calc';
    }
    state.redoId=rec.id;
    setQuestion(rec.mode,{
      text:rec.text,answer:rec.answer,displayAnswer:rec.displayAnswer,numbers:rec.numbers||null
    });
    playSound('click');
  }
  function redoAllMistakes(){
    const queue=filteredMistakes().filter(m=>REDO_PAGES[m.mode]);
    if(!queue.length){setStatus('msgMistakes',tr('noRedoable'),'info');return;}
    state.redoQueue=queue.map(m=>m.id);
    redoNextInQueue();
  }
  function clearRedoRecord(){
    if(!state.redoId) return false;
    const before=state.mistakes.length;
    state.mistakes=state.mistakes.filter(m=>m.id!==state.redoId);
    state.redoId=null;
    const queue=state.redoQueue||[];
    if(queue.length){
      const nextId=queue[0];
      if(state.mistakes.some(m=>m.id===nextId)) setTimeout(()=>redoNextInQueue(),700);
      else state.redoQueue=[];
    }
    save();
    renderMistakes();
    return state.mistakes.length<before;
  }
  function redoNextInQueue(){
    const queue=state.redoQueue||[];
    while(queue.length){
      const id=queue.shift();
      const rec=state.mistakes.find(m=>m.id===id);
      if(!rec) continue;
      state.redoId=id;
      redoMistake(id);
      return true;
    }
    setStatus('msgMistakes',tr('redoQueueDone'),'success');
    playSound('levelup');
    showPage('pageMistakes');
    return false;
  }
  /* ===== 语言 ===== */
  function renderLanguageMenu(){
    const menu=$('langMenu');
    menu.innerHTML='';
    Object.keys(LANGS).forEach(code=>{
      const btn=document.createElement('button');
      btn.type='button';
      btn.className='lang-option';
      btn.textContent=LANGS[code];
      btn.addEventListener('click',()=>{
        setLanguage(code);
        menu.classList.remove('open');
        $('langBtn').setAttribute('aria-expanded','false');
      });
      menu.appendChild(btn);
    });
  }
  function levelOptions(points){
    return LEVELS.map(lv=>`<option value="${lv}">${tr(lv)} (+${points[lv]})</option>`).join('');
  }
  function setLevelSelect(id,points,fallback){
    const el=$(id);
    if(!el) return;
    const old=el.value;
    el.innerHTML=levelOptions(points);
    el.value=LEVELS.indexOf(old)>=0?old:(fallback||'normal');
  }
  function setTypeSelect(id,fallback){
    const el=$(id);
    if(!el) return;
    const old=el.value;
    el.innerHTML=[['game24','type24'],['calc','typeCalc'],['word','typeWord']]
      .map(([value,key])=>`<option value="${value}">${tr(key)}</option>`).join('');
    el.value=['game24','calc','word'].indexOf(old)>=0?old:(fallback||'calc');
  }
  function fillSelects(){
    setLevelSelect('diff24',POINTS,'normal');
    setLevelSelect('diffCalc',POINTS,'normal');
    setLevelSelect('diffWord',POINTS,'normal');
    setLevelSelect('diffSudoku',SUDOKU_POINTS,'normal');
    setLevelSelect('multiDifficulty',POINTS,'normal');
    const ultimate=$('diffUltimate');
    if(ultimate){
      ultimate.innerHTML=`<option value="devil">${tr('devil')} (+${POINTS.devil})</option>`;
      ultimate.disabled=true;
    }
    setTypeSelect('multiType','calc');
    setLevelSelect('onlineLevel',POINTS,'normal');
    setTypeSelect('ultimateType','calc');
  }
  function setLanguage(lang){
    state.lang=T[lang]?lang:'en';
    document.documentElement.lang=state.lang;
    document.querySelectorAll('[data-i18n]').forEach(el=>{
      el.textContent=tr(el.dataset.i18n);
    });
    document.querySelectorAll('[data-placeholder]').forEach(el=>{
      el.placeholder=tr(el.dataset.placeholder);
    });
    fillSelects();
    renderShop();
    renderItemBar();
    renderPlayers();
    initLeaderboard();
    updateScores();
    renderDaily();
    renderMistakes();
    renderSoundBtn();
    renderMusicBtn();
    applyOnlineI18n();
    onlineRenderPlayers();
    save();
  }

  /* ===== 分数 ===== */
  function updateScores(){
    $('topScore').textContent=state.totalScore;
    $('homeScore').textContent=state.totalScore;
    [['score24','game24'],['scoreCalc','calc'],['scoreWord','word'],
     ['scoreSudoku','sudoku'],['scoreUltimate','ultimate']].forEach(([id,key])=>{
      const el=$(id);
      if(el) el.textContent=state.scores[key]||0;
    });
    const heroRank=$('heroRank');
    if(heroRank) heroRank.textContent='Lv.'+(Math.floor(state.totalScore/50)+1);
    const locked=state.totalScore<40;
    if(!locked&&!state.unlockSeen){
      state.unlockSeen=true;
      save();
      playSound('unlock');
    }
    const ultimateBtn=$('ultimateBtn');
    if(ultimateBtn){
      ultimateBtn.disabled=locked;
      ultimateBtn.style.opacity=locked?'.55':'1';
    }
    const balance=$('shopBalance');
    if(balance) balance.textContent=state.coins;
  }
  function grant(mode,base,mult){
    const pts=Math.max(0,Math.round(base*(mult||1)));
    state.totalScore+=pts;
    state.coins+=pts;
    state.scores[mode]=(state.scores[mode]||0)+pts;
    updateScores();
    save();
    return pts;
  }
  function renderProgress(mode){
    const suffix={game24:'24',calc:'Calc',word:'Word',sudoku:'Sudoku',multi:'Multi',ultimate:'Ultimate'}[mode];
    const box=$('progress'+suffix);
    if(!box) return;
    box.innerHTML='';
    const values=state.progress[mode].slice(-20);
    for(let i=0;i<20;i++){
      const dot=document.createElement('div');
      dot.className='dot '+(values[i]||'empty');
      box.appendChild(dot);
    }
  }
  function mark(mode,result){
    state.progress[mode].push(result);
    if(state.progress[mode].length>20) state.progress[mode].shift();
    renderProgress(mode);
  }

  /* ===== 计时器 ===== */
  function stopTicker(){
    const timer=state.timer;
    if(timer.id){clearInterval(timer.id);timer.id=null;}
    if(timer.pauseId){clearTimeout(timer.pauseId);timer.pauseId=null;}
  }
  function clearTimer(){
    stopTicker();
    state.timer={id:null,pauseId:null,mode:null,left:0,limit:0,paused:false};
    setTimerText('—',false);
    renderItemBar();
  }
  function timerLimit(mode){
    if(mode==='sudoku') return SUDOKU_LIMIT[$('diffSudoku').value]||240;
    if(mode==='ultimate') return 90;
    return 40;
  }
  function timerTick(){
    const timer=state.timer;
    if(!timer.mode||timer.paused) return;
    timer.left-=1;
    const left=Math.max(0,timer.left);
    setTimerText(left+'s',left<=10);
    const tpill=$('timerPill');
    if(tpill) tpill.classList.toggle('urgent',left>0&&left<=5);
    if(left>0&&left<=5) playSound('tick',left<=3?450:0);
    if(left<=0){
      const finished=timer.mode;
      clearTimer();
      onTimeout(finished);
    }
  }
  function startTimer(mode){
    stopTicker();
    const limit=timerLimit(mode);
    state.timer={id:null,pauseId:null,mode:mode,left:limit,limit:limit,paused:false};
    setTimerText(limit+'s',false);
    state.timer.id=setInterval(timerTick,1000);
    renderItemBar();
  }
  function pauseTimer(){
    const timer=state.timer;
    if(!timer.mode||timer.paused||!timer.id) return false;
    clearInterval(timer.id);
    timer.id=null;
    timer.paused=true;
    setTimerText('❚❚ '+Math.max(0,timer.left)+'s',false);
    timer.pauseId=window.setTimeout(()=>{
      if(state.timer.mode!==timer.mode||!state.timer.paused) return;
      state.timer.paused=false;
      state.timer.pauseId=null;
      state.timer.id=setInterval(timerTick,1000);
      setTimerText(Math.max(0,state.timer.left)+'s',state.timer.left<=10);
    },15000);
    renderItemBar();
    return true;
  }
  function onTimeout(mode){
    if(!mode||state.answered[mode]) return;
    state.answered[mode]=true;
    mark(mode,'wrong');
    if(mode!=='multi'){
      registerResult(false);
      recordMistake(mode,'—');
      playSound('timeout');
      animateAnswer(mode,false);
    }
    if(mode==='multi'){
      setStatus('msgMulti',tr('timeUp'),'error');
      botsAnswer();
    }else{
      setStatus(modeIds(mode).msg,tr('timeUp'),'error');
      const cells=[...document.querySelectorAll('.sudoku-cell')];
      if(mode==='sudoku') cells.forEach(c=>{c.disabled=true;});
    }
    renderItemBar();
  }
  function resetBuffs(){
    state.buffs.mult=1;
    state.buffs.shield=false;
    state.buffs.botWeak=false;
  }

  /* ===== 题目 ===== */
  function modeIds(mode){
    return {
      game24:{q:'q24',a:'ans24',msg:'msg24',show:'show24Answer'},
      calc:{q:'qCalc',a:'ansCalc',msg:'msgCalc',show:'showCalcAnswer'},
      word:{q:'qWord',a:'ansWord',msg:'msgWord',show:'showWordAnswer'},
      ultimate:{q:'qUltimate',a:'ansUltimate',msg:'msgUltimate',show:'showUltimateAnswer'}
    }[mode];
  }
  function setQuestion(mode,payload){
    state.questions[mode]=payload;
    const ids=modeIds(mode);
    $(ids.q).textContent=payload.text;
    $(ids.a).value='';
    setStatus(ids.msg,'');
    $(ids.show).textContent='';
    state.answered[mode]=false;
    resetBuffs();
    startTimer(mode);
  }
  function solve24(numbers){
    const EPS=1e-6;
    function search(items){
      if(items.length===1) return Math.abs(items[0].value-24)<EPS?items[0].formula:null;
      for(let i=0;i<items.length;i++){
        for(let j=i+1;j<items.length;j++){
          const a=items[i],b=items[j];
          const rest=items.filter((_,k)=>k!==i&&k!==j);
          const candidates=[
            [a.value+b.value,`(${a.formula}+${b.formula})`],
            [a.value-b.value,`(${a.formula}-${b.formula})`],
            [b.value-a.value,`(${b.formula}-${a.formula})`],
            [a.value*b.value,`(${a.formula}*${b.formula})`]
          ];
          if(Math.abs(b.value)>EPS) candidates.push([a.value/b.value,`(${a.formula}/${b.formula})`]);
          if(Math.abs(a.value)>EPS) candidates.push([b.value/a.value,`(${b.formula}/${a.formula})`]);
          for(const [value,formula] of candidates){
            const found=search([...rest,{value:value,formula:formula}]);
            if(found) return found;
          }
        }
      }
      return null;
    }
    return search(numbers.map(n=>({value:n,formula:String(n)})));
  }
  function make24Numbers(level){
    const max=level==='easy'?9:(level==='normal'?10:13);
    for(let attempt=0;attempt<200;attempt++){
      const numbers=[randomInt(1,max),randomInt(1,max),randomInt(1,max),randomInt(1,max)];
      const solution=solve24(numbers);
      if(solution) return {numbers:numbers,solution:solution};
    }
    return {numbers:[3,3,8,8],solution:'(8/(3-(8/3)))'};
  }
  function arithmeticData(level){
    let a,b,c,q,answer;
    if(level==='easy'){
      a=randomInt(5,25);b=randomInt(3,18);
      q=`${a} + ${b}`;answer=a+b;
    }else if(level==='normal'){
      a=randomInt(12,45);b=randomInt(3,15);
      q=`${a} × ${b}`;answer=a*b;
    }else if(level==='hard'){
      a=randomInt(20,90);b=randomInt(5,25);c=randomInt(2,9);
      q=`(${a} - ${b}) × ${c}`;answer=(a-b)*c;
    }else{
      const divisor=[2,3,4,5,6,8,10,12][randomInt(0,7)];
      const quotient=randomInt(8,50);
      const extra=randomInt(1,8);
      q=`(${quotient*divisor} + ${extra*divisor}) ÷ ${divisor}`;
      answer=quotient+extra;
    }
    return {q:q,answer:answer};
  }
  function wordData(level){
    const zh=state.lang==='zh';
    let a,b,c,text,answer;
    if(level==='easy'){
      a=randomInt(8,28);b=randomInt(2,15);
      text=zh?`小明有 ${a} 个苹果，又买来 ${b} 个，一共有多少个？`
             :`Mia has ${a} apples and buys ${b} more. How many apples now?`;
      answer=a+b;
    }else if(level==='normal'){
      a=randomInt(4,16);b=randomInt(3,12);
      text=zh?`每盒有 ${a} 支铅笔，${b} 盒一共有多少支？`
             :`Each box holds ${a} pencils. How many pencils in ${b} boxes?`;
      answer=a*b;
    }else if(level==='hard'){
      a=randomInt(40,120);b=randomInt(5,35);
      text=zh?`商店有 ${a} 个气球，卖出 ${b} 个，还剩多少个？`
             :`A shop has ${a} balloons and sells ${b}. How many are left?`;
      answer=a-b;
    }else{
      a=randomInt(12,35);b=randomInt(3,12);c=randomInt(5,20);
      text=zh?`${a} 辆车每辆坐 ${b} 人，另外还有 ${c} 人步行到达，一共有多少人？`
             :`${a} cars carry ${b} people each, and ${c} more arrive on foot. How many people in total?`;
      answer=a*b+c;
    }
    return {text:text,answer:answer};
  }
  function create24(mode,level){
    const data=make24Numbers(level||'normal');
    setQuestion(mode,{
      text:tr('qPrefix')+data.numbers.join('  ')+' → 24',
      answer:24,displayAnswer:data.solution,numbers:data.numbers
    });
  }
  function createArithmetic(mode,level){
    const data=arithmeticData(level||'normal');
    setQuestion(mode,{text:tr('qPrefix')+data.q+' = ?',answer:data.answer,displayAnswer:data.answer});
  }
  function createWord(mode,level){
    const data=wordData(level||'normal');
    setQuestion(mode,{text:tr('qPrefix')+data.text,answer:data.answer,displayAnswer:data.answer});
  }
  function createByType(mode,type,level){
    if(type==='game24') create24(mode,level);
    else if(type==='word') createWord(mode,level);
    else createArithmetic(mode,level);
  }

  /* ===== 判题 ===== */
  function parseNumber(raw){
    const text=String(raw||'').trim();
    if(!/^[+-]?(\d+(\.\d+)?|\.\d+)$/.test(text)) return null;
    const value=Number(text);
    return Number.isFinite(value)?value:null;
  }
  function parseFormula(input,requiredNumbers){
    if(typeof input!=='string'||!input.trim()) return null;
    const tokens=[];
    let i=0;
    while(i<input.length){
      if(/\s/.test(input[i])){i++;continue;}
      const rest=input.slice(i);
      const number=rest.match(/^\d+(?:\.\d+)?/);
      if(number){
        tokens.push({type:'number',value:Number(number[0])});
        i+=number[0].length;
        continue;
      }
      const op=input[i];
      if('()+-*/'.indexOf(op)>=0){
        tokens.push({type:op});
        i++;
        continue;
      }
      return null;
    }
    if(requiredNumbers){
      const used=tokens.filter(t=>t.type==='number').map(t=>t.value).sort((a,b)=>a-b);
      const required=requiredNumbers.map(Number).sort((a,b)=>a-b);
      if(used.length!==required.length) return null;
      for(let i=0;i<used.length;i++) if(used[i]!==required[i]) return null;
    }
    let pos=0;
    function primary(){
      const token=tokens[pos++];
      if(!token) return null;
      if(token.type==='number') return token.value;
      if(token.type==='('){
        const value=expression();
        if(!tokens[pos]||tokens[pos].type!==')') return null;
        pos++;
        return value;
      }
      return null;
    }
    function unary(){
      if(tokens[pos]&&tokens[pos].type==='+'){pos++;return unary();}
      if(tokens[pos]&&tokens[pos].type==='-'){pos++;const value=unary();return value===null?null:-value;}
      return primary();
    }
    function term(){
      let value=unary();
      if(value===null) return null;
      while(tokens[pos]&&(tokens[pos].type==='*'||tokens[pos].type==='/')){
        const op=tokens[pos++].type;
        const right=unary();
        if(right===null||(op==='/'&&right===0)) return null;
        value=op==='*'?value*right:value/right;
      }
      return value;
    }
    function expression(){
      let value=term();
      if(value===null) return null;
      while(tokens[pos]&&(tokens[pos].type==='+'||tokens[pos].type==='-')){
        const op=tokens[pos++].type;
        const right=term();
        if(right===null) return null;
        value=op==='+'?value+right:value-right;
      }
      return value;
    }
    const result=expression();
    if(pos!==tokens.length||!Number.isFinite(result)) return null;
    return result;
  }
  function submitSingle(mode){
    if(state.answered[mode]) return;
    const question=state.questions[mode];
    if(!question) return;
    const ids=modeIds(mode);
    const raw=$(ids.a).value.trim();
    const isFormula=mode==='game24'||(mode==='ultimate'&&$('ultimateType').value==='game24');
    const value=isFormula?parseFormula(raw,question.numbers):parseNumber(raw);
    if(!raw||value===null){
      setStatus(ids.msg,isFormula?tr('invalid24'):tr('invalid'),'error');
      return;
    }
    if(Math.abs(value-question.answer)<1e-6){
      const pts=grant(mode,POINTS[levelFor(mode)]||3,state.buffs.mult||1);
      state.answered[mode]=true;
      clearTimer();
      mark(mode,'correct');
      registerResult(true);
      const bonus=comboBonus();
      if(bonus){state.totalScore+=bonus;state.coins+=bonus;updateScores();}
      const taskBonus=trackTask();
      const cleared=clearRedoRecord();
      setStatus(ids.msg,tr('correct')+' +'+(pts+bonus+taskBonus)+(bonus?' 🔥'+tr('comboWord')+state.combo:'')+(cleared?' · '+tr('removed'):''),'success');
      playCorrect();
      animateAnswer(mode,true);
      floatText('+'+(pts+bonus+taskBonus),'#1f8a5b',$(ids.q));
      bumpPill('topScore');
      if([3,5,8,12,20].indexOf(state.combo)>=0) comboBanner(state.combo);
      resetBuffs();
    }else{
      if(state.buffs.shield){
        state.buffs.shield=false;
        setStatus(ids.msg,tr('shieldSaved'),'info');
        renderItemBar();
        return;
      }
      state.answered[mode]=true;
      clearTimer();
      mark(mode,'wrong');
      registerResult(false);
      recordMistake(mode,raw);
      setStatus(ids.msg,tr('wrong'),'error');
      playSound('wrong');
      animateAnswer(mode,false);
    }
    renderItemBar();
  }
  function showAnswer(mode){
    const question=state.questions[mode];
    if(!question) return;
    $(modeIds(mode).show).textContent=tr('answerIs')+question.displayAnswer;
  }

  /* ===== 数独 ===== */
  function makeSolvedGrid(){
    const grid=Array.from({length:9},()=>Array(9).fill(0));
    const digits=[1,2,3,4,5,6,7,8,9];
    function allowed(r,c,v){
      for(let i=0;i<9;i++){
        if(grid[r][i]===v||grid[i][c]===v) return false;
      }
      const br=Math.floor(r/3)*3,bc=Math.floor(c/3)*3;
      for(let i=0;i<3;i++)for(let j=0;j<3;j++) if(grid[br+i][bc+j]===v) return false;
      return true;
    }
    function fill(pos){
      if(pos===81) return true;
      const r=Math.floor(pos/9),c=pos%9;
      for(const v of shuffle(digits)){
        if(allowed(r,c,v)){
          grid[r][c]=v;
          if(fill(pos+1)) return true;
          grid[r][c]=0;
        }
      }
      return false;
    }
    fill(0);
    return grid;
  }
  function createSudoku(){
    const level=$('diffSudoku').value;
    const solution=makeSolvedGrid();
    const blanks={easy:40,normal:48,hard:54,devil:59}[level]||48;
    const order=shuffle(Array.from({length:81},(_,i)=>i));
    const removed=new Set(order.slice(0,blanks));
    const puzzle=solution.map((row,r)=>row.map((value,c)=>removed.has(r*9+c)?0:value));
    state.questions.sudoku={solution:solution,puzzle:puzzle};

    const board=$('sudokuBoard');
    board.innerHTML='';
    puzzle.forEach((row,r)=>{
      row.forEach((num,c)=>{
        const input=document.createElement('input');
        input.type='text';
        input.inputMode='numeric';
        input.maxLength=1;
        input.className='sudoku-cell';
        if(c===2||c===5) input.classList.add('gap-r');
        if(r===2||r===5) input.classList.add('gap-b');
        input.setAttribute('aria-label',`${tr('sudokuRule')} ${r+1}-${c+1}`);
        if(num){
          input.value=num;
          input.disabled=true;
          input.classList.add('fixed');
        }else{
          input.addEventListener('input',()=>{
            input.value=input.value.replace(/[^1-9]/g,'').slice(0,1);
          });
        }
        board.appendChild(input);
      });
    });
    setStatus('msgSudoku',tr('sudokuRule'),'info');
    state.answered.sudoku=false;
    resetBuffs();
    startTimer('sudoku');
  }
  function sudokuValid(values){
    const hasAll=arr=>{
      const set=new Set(arr);
      if(set.size!==9) return false;
      for(let v=1;v<=9;v++) if(!set.has(v)) return false;
      return true;
    };
    for(let r=0;r<9;r++){
      const row=[];
      for(let c=0;c<9;c++) row.push(values[r*9+c]);
      if(!hasAll(row)) return false;
    }
    for(let c=0;c<9;c++){
      const col=[];
      for(let r=0;r<9;r++) col.push(values[r*9+c]);
      if(!hasAll(col)) return false;
    }
    for(let br=0;br<9;br+=3){
      for(let bc=0;bc<9;bc+=3){
        const box=[];
        for(let i=0;i<3;i++)for(let j=0;j<3;j++) box.push(values[(br+i)*9+bc+j]);
        if(!hasAll(box)) return false;
      }
    }
    return true;
  }
  function checkSudoku(){
    if(state.answered.sudoku) return;
    const cells=[...document.querySelectorAll('.sudoku-cell')];
    if(!cells.length) return;
    if(cells.some(cell=>!cell.value)){
      setStatus('msgSudoku',tr('sudokuIncomplete'),'error');
      return;
    }
    const values=cells.map(cell=>Number(cell.value));
    if(!sudokuValid(values)){
      setStatus('msgSudoku',tr('sudokuWrong'),'error');
      return;
    }
    const pts=grant('sudoku',SUDOKU_POINTS[levelFor('sudoku')]||10,state.buffs.mult||1);
    state.answered.sudoku=true;
    clearTimer();
    mark('sudoku','correct');
    cells.forEach(cell=>{cell.disabled=true;});
    registerResult(true);
    trackTask();
    setStatus('msgSudoku',tr('sudokuCorrect')+' +'+pts,'success');
    playSound('sudoku');
    floatText('+'+pts,'#1f8a5b',$('scoreSudoku'));
    const grid=$('sudokuGrid');
    if(grid) grid.classList.add('flash-good');
    resetBuffs();
    renderItemBar();
  }

  /* ===== 多人 BOT 对战 ===== */
  function ensureUser(){
    if(!state.players.some(p=>p.isUser)){
      state.players.unshift({isUser:true,score:0,correct:0,last:''});
    }
  }
  function renderPlayers(){
    const list=$('multiPlayers');
    if(!list) return;
    ensureUser();
    list.innerHTML='';
    const badges=badgeText();
    const totalRounds=10;
    state.players.forEach(player=>{
      const row=document.createElement('div');
      row.className='player-row';

      const head=document.createElement('div');
      head.className='player-head';

      const name=document.createElement('span');
      if(player.isUser){
        const label=state.playerName.trim()?`${tr('you')} (${state.playerName.trim()})`:tr('you');
        name.textContent=label+(badges?' '+badges:'');
      }else{
        name.textContent=player.name;
      }

      const right=document.createElement('span');
      right.textContent=`${tr('score')}: ${player.score}`+(player.last?' '+player.last:'');

      head.append(name,right);

      const bar=document.createElement('div');
      bar.className='mini-bar';
      const fill=document.createElement('div');
      fill.className='mini-fill';
      fill.style.width=Math.min(100,Math.round((player.correct||0)/totalRounds*100))+'%';
      bar.appendChild(fill);

      row.append(head,bar);
      list.appendChild(row);
    });
  }
  function addBot(){
    ensureUser();
    if(state.players.filter(p=>!p.isUser).length>=4) return;
    state.players.push({
      isUser:false,
      name:tr('bot')+' '+(state.players.filter(p=>!p.isUser).length+1),
      score:0,correct:0,last:''
    });
    renderPlayers();
  }
  function resetMultiPlayers(){
    state.players=[{isUser:true,score:0,correct:0,last:''}];
    renderPlayers();
  }
  function clearPlayers(){
    state.multi.active=false;
    state.multi.round=0;
    clearTimer();
    resetMultiPlayers();
    $('multiQuestion').textContent='—';
    $('multiAns').value='';
    setStatus('msgMulti','');
    $('rankBox').classList.add('hidden');
    renderProgress('multi');
    renderItemBar();
  }
  function buildMultiQuestion(type,level){
    if(type==='game24'){
      const data=make24Numbers(level);
      return {text:tr('qPrefix')+data.numbers.join('  ')+' → 24',answer:24,
        displayAnswer:data.solution,numbers:data.numbers};
    }
    if(type==='word'){
      const data=wordData(level);
      return {text:tr('qPrefix')+data.text,answer:data.answer,displayAnswer:data.answer};
    }
    const data=arithmeticData(level);
    return {text:tr('qPrefix')+data.q+' = ?',answer:data.answer,displayAnswer:data.answer};
  }
  function startMulti(){
    ensureUser();
    if(!state.players.some(p=>!p.isUser)){
      setStatus('msgMulti',tr('emptyBots'),'error');
      return;
    }
    state.players.forEach(p=>{p.score=0;p.correct=0;p.last='';});
    state.multi.active=true;
    state.multi.round=0;
    $('rankBox').classList.add('hidden');
    setStatus('msgMulti','');
    renderPlayers();
    nextMulti();
  }
  function nextMulti(){
    if(!state.multi.active) return;
    if(state.multi.round>=10){finishMulti();return;}
    state.multi.round++;
    state.multi.botsAnswered=false;
    state.players.forEach(p=>{p.last='';});

    const type=$('multiType').value;
    const level=$('multiDifficulty').value;
    const question=buildMultiQuestion(type,level);
    state.questions.multi=question;

    $('multiQuestion').textContent=tr('progressLabel')+' '+state.multi.round+'/10 · '+question.text;
    $('multiAns').value='';
    setStatus('msgMulti','');
    state.answered.multi=false;
    resetBuffs();
    renderPlayers();
    startTimer('multi');
    renderItemBar();
  }
  function botsAnswer(){
    if(!state.multi.active||state.multi.botsAnswered) return;
    state.multi.botsAnswered=true;
    const level=$('multiDifficulty').value;
    const accuracy={easy:.35,normal:.5,hard:.65,devil:.75}[level]||.5;
    const factor=state.buffs.botWeak?0.5:1;
    const points=POINTS[level]||3;
    state.players.filter(p=>!p.isUser).forEach(bot=>{
      const ok=Math.random()<accuracy*factor;
      bot.last=ok?'✅':'❌';
      if(ok){bot.score+=points;bot.correct++;}
    });
    renderPlayers();
  }
  function scheduleBots(round){
    window.setTimeout(()=>{
      if(!state.multi.active||state.multi.round!==round) return;
      botsAnswer();
    },900);
  }
  function submitMulti(){
    if(!state.multi.active||state.answered.multi) return;
    const question=state.questions.multi;
    if(!question) return;
    const raw=$('multiAns').value.trim();
    const isFormula=$('multiType').value==='game24';
    const value=isFormula?parseFormula(raw,question.numbers):parseNumber(raw);
    if(!raw||value===null){
      setStatus('msgMulti',isFormula?tr('invalid24'):tr('invalid'),'error');
      return;
    }
    const correct=Math.abs(value-question.answer)<1e-6;
    if(!correct&&state.buffs.shield){
      state.buffs.shield=false;
      setStatus('msgMulti',tr('shieldSaved'),'info');
      renderItemBar();
      return;
    }
    state.answered.multi=true;
    clearTimer();
    const level=$('multiDifficulty').value;
    const points=POINTS[level]||3;
    if(correct){
      const user=state.players.find(p=>p.isUser);
      if(user){user.score+=points;user.correct++;user.last='✅';}
      const granted=grant('multi',points,state.buffs.mult||1);
      setStatus('msgMulti',tr('correct')+' +'+granted,'success');
      mark('multi','correct');
    }else{
      setStatus('msgMulti',tr('wrong'),'error');
      mark('multi','wrong');
    }
    resetBuffs();
    renderItemBar();
    renderPlayers();
    scheduleBots(state.multi.round);
  }
  function finishMulti(){
    state.multi.active=false;
    clearTimer();
    const ranked=[...state.players].sort((a,b)=>b.score-a.score||b.correct-a.correct);
    const box=$('rankBox');
    box.innerHTML='';
    const heading=document.createElement('h3');
    heading.textContent=tr('finalRank');
    box.appendChild(heading);
    ranked.forEach((player,index)=>{
      const row=document.createElement('div');
      row.className='leader-row';
      const left=document.createElement('span');
      left.textContent=(index+1)+'. '+(player.isUser?displayName():player.name);
      const right=document.createElement('span');
      right.textContent=tr('score')+': '+player.score;
      row.append(left,right);
      box.appendChild(row);
    });
    box.classList.remove('hidden');
    setStatus('msgMulti',tr('roundOver'),'success');
    renderItemBar();
  }

  /* ===== 道具 ===== */
  function itemCount(id){
    const item=ITEM_MAP[id];
    if(!item) return 0;
    if(item.consume) return Math.max(0,Math.floor(Number(state.owned[id])||0));
    return state.owned[id]?1:0;
  }
  function activeMode(){
    const mode=state.timer.mode;
    return mode&&!state.answered[mode]?mode:null;
  }
  function setItemTip(text){
    $('itemTip').textContent=text||'';
  }
  function renderItemBar(){
    const list=$('itemList');
    if(!list) return;
    const mode=activeMode();
    const canUse=!!mode;
    list.innerHTML='';
    CONSUMABLES.forEach(item=>{
      const count=itemCount(item.id);
      const btn=document.createElement('button');
      btn.type='button';
      btn.className='item-btn';
      btn.disabled=!canUse;
      btn.title=(item.name[state.lang]||item.name.en)+' · '+(item.desc[state.lang]||item.desc.en);
      btn.setAttribute('aria-label',btn.title);

      const emoji=document.createElement('span');
      emoji.className='it-emoji';
      emoji.textContent=item.emoji;
      const body=document.createElement('span');
      body.className='it-body';
      const name=document.createElement('span');
      name.className='it-name';
      name.textContent=item.name[state.lang]||item.name.en;
      const cnt=document.createElement('span');
      cnt.className='cnt';
      cnt.textContent='×'+count;
      body.append(name,cnt);
      btn.append(emoji,body);
      if(count<=0){
        btn.classList.add('empty');
        btn.disabled=false;
        btn.title=(item.name[state.lang]||item.name.en)+' · '+tr('noItem');
        btn.addEventListener('click',()=>{
          toggleSheet(false);
          showPage('pageShop');
          setStatus('shopMsg',tr('noItem'),'info');
        });
      }else{
        btn.addEventListener('click',()=>useItem(item.id));
      }
      list.appendChild(btn);
    });
    setItemTip(canUse?'':tr('needGame'));
  }
  function consumeItem(id){
    const item=ITEM_MAP[id];
    if(!item||!item.consume) return false;
    const count=itemCount(id);
    if(count<=0) return false;
    if(count-1<=0) delete state.owned[id];
    else state.owned[id]=count-1;
    save();
    renderItemBar();
    playSound(id==='shield_card'?'shield':(id==='pause_card'?'pause':'powerup'));
    return true;
  }
  function refreshQuestion(mode){
    if(mode==='game24') create24('game24',$('diff24').value);
    else if(mode==='calc') createArithmetic('calc',$('diffCalc').value);
    else if(mode==='word') createWord('word',$('diffWord').value);
    else if(mode==='ultimate') createByType('ultimate',$('ultimateType').value,'devil');
    else if(mode==='multi') nextMulti();
  }
  function useItem(id){
    const item=ITEM_MAP[id];
    if(!item) return;
    const mode=activeMode();
    if(!mode){setItemTip(tr('needGame'));return;}
    if(itemCount(id)<=0){setItemTip(tr('noItem'));return;}
    if(id==='bot_weak'&&mode!=='multi'){setItemTip(tr('needMulti'));return;}
    if(id==='pause_card'&&state.timer.paused){setItemTip(tr('paused'));return;}

    const msgId=mode==='multi'?'msgMulti':modeIds(mode).msg;
    const question=state.questions[mode];

    if(id==='time_extend'){
      if(!consumeItem(id)) return;
      state.timer.left+=10;
      setTimerText(Math.max(0,state.timer.left)+'s',state.timer.left<=10);
      setStatus(msgId,tr('timeAdded'),'info');
    }else if(id==='hint_card'){
      if(!consumeItem(id)) return;
      if(mode==='sudoku'){
        const puzzle=state.questions.sudoku;
        const cells=[...document.querySelectorAll('.sudoku-cell')];
        cells.forEach((cell,index)=>{
          if(!cell.value) cell.value=puzzle.solution[Math.floor(index/9)][index%9];
        });
        setStatus(msgId,tr('hintUsed'),'info');
      }else{
        showAnswer(mode);
        setStatus(msgId,tr('hintUsed'),'info');
      }
    }else if(id==='digit_hint'){
      if(!consumeItem(id)) return;
      const isFormula=mode==='game24'||(mode==='ultimate'&&$('ultimateType').value==='game24');
      if(isFormula){
        const pair=String(question.displayAnswer).match(/\d+/g)||[];
        setStatus(msgId,tr('digitHint24').replace('{a}',pair[0]||'?').replace('{b}',pair[1]||'?'),'info');
      }else{
        const digits=String(Math.abs(Math.round(Number(question.answer)))).length;
        setStatus(msgId,tr('digitHint').replace('{n}',String(digits)),'info');
      }
    }else if(id==='pause_card'){
      if(!consumeItem(id)) return;
      pauseTimer();
      setStatus(msgId,tr('paused'),'info');
    }else if(id==='reroll'){
      if(!consumeItem(id)) return;
      refreshQuestion(mode);
      setStatus(msgId,tr('rerolled'),'info');
    }else if(id==='skip_card'){
      if(!consumeItem(id)) return;
      refreshQuestion(mode);
      setStatus(msgId,tr('skipped'),'info');
    }else if(id==='shield_card'){
      if(!consumeItem(id)) return;
      state.buffs.shield=true;
      setStatus(msgId,tr('shieldOn'),'info');
    }else if(id==='double_point'){
      if(!consumeItem(id)) return;
      state.buffs.mult=2;
      setStatus(msgId,tr('doubleOn'),'info');
    }else if(id==='triple_point'){
      if(!consumeItem(id)) return;
      state.buffs.mult=3;
      setStatus(msgId,tr('tripleOn'),'info');
    }else if(id==='bot_weak'){
      if(!consumeItem(id)) return;
      state.buffs.botWeak=true;
      setStatus(msgId,tr('botWeakOn'),'info');
    }
  }

  /* ===== 商城 ===== */
  function applyThemeClass(){
    document.body.classList.remove(...THEME_CLASSES);
    if(THEME_CLASSES.indexOf(state.theme)>=0) document.body.classList.add(state.theme);
  }
  function applyTheme(themeId){
    state.theme=themeId||'default';
    applyThemeClass();
    save();
  }
  function buyItem(id){
    const item=ITEM_MAP[id];
    if(!item) return;
    if(state.coins<item.price){setStatus('shopMsg',tr('notEnough'),'error');return;}

    if(item.consume){
      state.coins-=item.price;
      state.owned[id]=itemCount(id)+1;
    }else{
      if(state.owned[id]) return;
      state.coins-=item.price;
      state.owned[id]=true;
      if(item.themeId) state.theme=item.themeId;
    }
    save();
    applyThemeClass();
    updateScores();
    renderShop();
    renderItemBar();
    renderPlayers();
    initLeaderboard();
    setStatus('shopMsg',tr('buyOk')+(item.name[state.lang]||item.name.en),'success');
    playSound('coin');
  }
  function shopCard(item){
    const card=document.createElement('article');
    card.className='shop-item';

    const emoji=document.createElement('div');
    emoji.className='shop-emoji';
    emoji.textContent=item.emoji;

    const title=document.createElement('h4');
    title.textContent=item.name[state.lang]||item.name.en;

    const desc=document.createElement('p');
    desc.textContent=item.desc[state.lang]||item.desc.en;

    const price=document.createElement('div');
    price.className='shop-price';
    price.textContent=item.price+' '+tr('pointUnit');

    card.append(emoji,title,desc,price);

    if(item.consume&&itemCount(item.id)>0){
      const stock=document.createElement('div');
      stock.className='shop-stock';
      stock.textContent=tr('stock')+' ×'+itemCount(item.id);
      card.appendChild(stock);
    }

    const button=document.createElement('button');
    button.type='button';
    button.className='action-btn btn-green';

    if(item.category==='theme'&&state.owned[item.id]){
      if(state.theme===item.themeId){
        button.textContent=tr('inUse');
        button.disabled=true;
      }else{
        button.className='action-btn ghost';
        button.textContent=tr('use');
        button.addEventListener('click',()=>{
          applyTheme(item.themeId);
          renderShop();
          setStatus('shopMsg',tr('use')+' · '+(item.name[state.lang]||item.name.en),'info');
        });
      }
    }else if(!item.consume&&state.owned[item.id]){
      button.textContent=tr('owned');
      button.disabled=true;
    }else{
      button.textContent=tr('buy')+' · '+item.price;
      button.disabled=state.coins<item.price;
      button.addEventListener('click',()=>buyItem(item.id));
    }

    card.appendChild(button);
    return card;
  }
  function renderShop(){
    const box=$('shopItems');
    if(!box) return;
    box.innerHTML='';
    [['item',tr('catItem')],['theme',tr('catTheme')],['badge',tr('catBadge')]].forEach(([category,label])=>{
      const items=SHOP_ITEMS.filter(i=>i.category===category);
      if(!items.length) return;
      const section=document.createElement('section');
      section.className='shop-section';
      const heading=document.createElement('h3');
      heading.textContent=label;
      section.appendChild(heading);
      const grid=document.createElement('div');
      grid.className='shop-grid';
      items.forEach(item=>grid.appendChild(shopCard(item)));
      section.appendChild(grid);
      box.appendChild(section);
    });
    const balance=$('shopBalance');
    if(balance) balance.textContent=state.coins;
  }

  /* ===== 排行榜 ===== */
  const cloudBoard={};
  function rankNote(pid,name,score){
    if(!pid) return;
    const item=cloudBoard[pid]||(cloudBoard[pid]={name:'',score:0,seen:0});
    if(name) item.name=name;
    if((score||0)>(item.score||0)) item.score=score||0;
    item.seen=Date.now();
  }
  function rankRate(){
    const st=state.onlineStats||{games:0,wins:0};
    if(!st.games) return 0;
    return Math.round((st.wins||0)/st.games*100);
  }
  function recordOnlineGame(boardSource){
    if(online.recorded) return;
    const list=(boardSource&&boardSource.length?boardSource:onlinePlayerList()).slice();
    const mine=list.findIndex(item=>item.pid===online.pid);
    if(mine<0) return;
    online.recorded=true;
    if(!state.onlineStats) state.onlineStats={games:0,wins:0,best:0,total:0,recent:[]};
    const st=state.onlineStats;
    st.games=(st.games||0)+1;
    if(mine===0) st.wins=(st.wins||0)+1;
    st.best=Math.max(st.best||0,list[mine].score||0);
    st.total=(st.total||0)+(list[mine].score||0);
    if(!st.recent) st.recent=[];
    st.recent.unshift({at:Date.now(),rank:mine+1,score:list[mine].score||0,total:list.length,
      top:(list[0]&&list[0].name)||'',foes:list.filter((item,i)=>i!==mine).map(item=>item.name).slice(0,3)});
    st.recent=st.recent.slice(0,10);
    save();
  }
  function initLeaderboard(){
    const list=$('leaderboardList');
    if(!list) return;
    const view=state.rankView||'local';
    document.querySelectorAll('.rank-tab').forEach(btn=>{
      btn.classList.toggle('active',btn.dataset.rank===view);
    });
    if(view==='online'){
      const st=state.onlineStats||{games:0,wins:0,best:0,total:0,recent:[]};
      const stats='<div class="rank-stats">'+
        '<div><b>'+(st.games||0)+'</b><span>'+onlineOtk('statGames')+'</span></div>'+
        '<div><b>'+(st.wins||0)+'</b><span>'+onlineOtk('statWins')+'</span></div>'+
        '<div><b>'+rankRate()+'%</b><span>'+onlineOtk('statRate')+'</span></div>'+
        '<div><b>'+(st.best||0)+'</b><span>'+onlineOtk('statBest')+'</span></div></div>';
      const rows=(st.recent||[]).slice(0,8).map(item=>{
        const medal=['🥇','🥈','🥉'][item.rank-1]||(item.rank+'.');
        const date=new Date(item.at);
        const when=(date.getMonth()+1)+'/'+date.getDate()+' '+String(date.getHours()).padStart(2,'0')+':'+String(date.getMinutes()).padStart(2,'0');
        return '<div class="rank-item"><span class="ri-left">'+medal+' '+onlineOtk('rankNo',{n:item.rank})+'</span>'+
          '<span class="ri-mid">'+(item.foes&&item.foes.length?onlineOtk('vsWho')+' '+onlineEsc(item.foes.join(' / ')):onlineEsc(item.top||'—'))+'</span>'+
          '<span class="ri-right">'+item.score+' · '+when+'</span></div>';
      }).join('');
      list.innerHTML=stats+(rows?'<p class="rank-sub">'+onlineOtk('recentTitle')+'</p>'+rows:'<p class="leader-hint">'+onlineOtk('noGames')+'</p>');
      return;
    }
    if(view==='cloud'){
      const board=Object.keys(cloudBoard).map(pid=>({pid:pid,name:cloudBoard[pid].name,score:cloudBoard[pid].score}))
        .sort((a,b)=>b.score-a.score);
      if(!board.length){ list.innerHTML='<p class="leader-hint">'+onlineOtk('cloudEmpty')+'</p>'; return; }
      list.innerHTML='<p class="rank-sub">'+onlineOtk('cloudTotal')+'</p>'+board.slice(0,8).map((item,index)=>
        '<div class="leader-row'+(item.pid===online.pid?' me':'')+'"><span>'+((['🥇','🥈','🥉'][index])||(index+1)+'.')+' '+onlineEsc(item.name||'—')+(item.pid===online.pid?' ('+onlineOtk('you')+')':'')+'</span><span>'+item.score+'</span></div>').join('');
      return;
    }
    list.innerHTML='';
    const row=document.createElement('div');
    row.className='leader-row';
    const left=document.createElement('span');
    const badges=badgeText();
    left.textContent='1. '+displayName()+(badges?' '+badges:'');
    const right=document.createElement('span');
    right.textContent=String(state.totalScore);
    row.append(left,right);
    list.appendChild(row);
    if(state.totalScore<40){
      const hint=document.createElement('p');
      hint.className='leader-hint';
      hint.textContent=tr('toUnlock').replace('{n}',String(40-state.totalScore));
      list.appendChild(hint);
    }
  }

  /* ===== 页面切换 ===== */
  let currentPage='homePage';
  function setTabActive(key){
    document.querySelectorAll('.tab').forEach(tab=>{
      tab.classList.toggle('active',tab.dataset.tab===key);
    });
  }
  function toggleSheet(force){
    const open=force===undefined?!document.body.classList.contains('sheet-open'):!!force;
    document.body.classList.toggle('sheet-open',open);
    const itemTab=document.querySelector('.tab[data-tab="items"]');
    if(itemTab) itemTab.classList.toggle('active',open);
    if(open){setItemTip('');}
  }
  function showPage(id){
    document.body.classList.remove('sheet-open');
    clearTimer();
    if(currentPage==='pageMulti'&&id!=='pageMulti'){
      state.multi.active=false;
      state.multi.round=0;
    }
    document.querySelectorAll('.page').forEach(page=>{
      page.classList.toggle('active',page.id===id);
    });
    currentPage=id;

    if(id==='homePage'){initLeaderboard();updateScores();}
    if(id==='page24') create24('game24',$('diff24').value);
    if(id==='pageCalc') createArithmetic('calc',$('diffCalc').value);
    if(id==='pageWord') createWord('word',$('diffWord').value);
    if(id==='pageSudoku') createSudoku();
    if(id==='pageUltimate'){
      if(state.totalScore<40){
        setStatus('msgUltimate',tr('need40'),'error');
        document.querySelectorAll('.page').forEach(page=>{
          page.classList.toggle('active',page.id==='homePage');
        });
        currentPage='homePage';
        return;
      }
      createByType('ultimate',$('ultimateType').value,'devil');
    }
    if(id==='pageOnline'){onlineEnter();}
    if(id!=='pageOnline') onlineStopTick();
    if(id==='pageShop'){renderShop();setStatus('shopMsg','');}
    if(id==='pageMistakes'){renderMistakes();setStatus('msgMistakes','');}
    setTabActive(id==='homePage'?'home':(id==='pageShop'?'pageShop':(id==='pageMistakes'?'pageMistakes':'')));
    if(id==='pageMulti'){
      ensureUser();
      renderPlayers();
      if(!state.multi.active){$('multiQuestion').textContent='—';}
    }
    renderItemBar();
  }

  /* ===== 真人联机（MQTT over WSS 公共中继） ===== */
  const MQTT_URL='wss://broker.emqx.io:8084/mqtt';
  const ONLINE_BASE='mathpark/v1/room/';
  const ONLINE_MS=22000;
  const CODE_CHARS='ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
  const OT={
    zh:{nav:'真人对战',title:'真人联机对战',sub:'建房邀请好友，或输入房号加入。同一时间同一题目，比谁答得又快又准。',
      nick:'昵称',create:'创建房间',createSub:'生成房号，把房号发给朋友。',join:'加入房间',joinSub:'输入朋友给你的 5 位房号。',joinBtn:'加入',
      codePh:'房号',code:'房号',copy:'复制房号',copied:'房号已复制，发给朋友吧。',leave:'退出房间',
      answerPh:'输入答案，回车提交',submit:'提交答案',qtype:'题型',qlvl:'难度',qnum:'题数',startBtn:'开始对战',
      waiting:'等待房主开始…',needAnswer:'请先输入答案。',finalBoard:'最终排名',rewardNote:'本局奖励 +{n} 金币',
      yourRank:'你的名次：第 {n} 名',hostLeft:'房主已离开，房间已解散。',busy:'这间房已经开局了，换一个房号吧。',
      connecting:'连接中…',connected:'已连接',offline:'未连接',drop:'连接已断开，请退出房间后重连。',
      noLib:'联机组件加载失败，请检查网络后刷新页面。',codeBad:'房号是 5 位字母或数字。',
      waitingPlayers:'等待玩家加入…',host:'房主',you:'你',restart:'再来一局',waitHost:'等房主开下一局…',
      startHint:'把房号发给朋友，人齐了点开始对战。',left:'已离开房间。',joined:'已加入，等待房主开始。',
      rankLocal:'本机',rankOnline:'联机',rankCloud:'在线',statGames:'场次',statWins:'胜场',statRate:'胜率',statBest:'最高单局',
      recentTitle:'最近对局',noGames:'还没有联机战绩，去打一局吧。',cloudEmpty:'进一次联机房间，就会出现在这里。',
      cloudTotal:'累计交锋榜',rankNo:'第 {n} 名',vsWho:'对手'},
    en:{nav:'Live Match',title:'Live multiplayer',sub:'Create a room and invite friends, or join with a room code. Same questions, same clock — fastest and most accurate wins.',
      nick:'Nickname',create:'Create room',createSub:'Generate a code and share it.',join:'Join room',joinSub:'Enter the 5-character room code.',joinBtn:'Join',
      codePh:'Code',code:'Room',copy:'Copy code',copied:'Code copied. Send it to your friend.',leave:'Leave',
      answerPh:'Type your answer, press Enter',submit:'Submit',qtype:'Type',qlvl:'Level',qnum:'Rounds',startBtn:'Start match',
      waiting:'Waiting for the host to start…',needAnswer:'Enter an answer first.',finalBoard:'Final ranking',rewardNote:'Reward +{n} coins',
      yourRank:'Your rank: #{n}',hostLeft:'The host left. Room closed.',busy:'This room is already playing.',
      connecting:'Connecting…',connected:'Connected',offline:'Offline',drop:'Connection lost. Leave the room and retry.',
      noLib:'Multiplayer module failed to load. Check your network and reload.',codeBad:'Room code is 5 letters or digits.',
      waitingPlayers:'Waiting for players…',host:'Host',you:'You',restart:'Play again',waitHost:'Waiting for the host…',
      startHint:'Share the code, then press start when everyone is in.',left:'Left the room.',joined:'Joined. Waiting for the host.',
      rankLocal:'Me',rankOnline:'Matches',rankCloud:'Live',statGames:'Matches',statWins:'Wins',statRate:'Win rate',statBest:'Best game',
      recentTitle:'Recent matches',noGames:'No live matches yet. Go play one!',cloudEmpty:'Join a live room once to appear here.',
      cloudTotal:'Head-to-head board',rankNo:'#{n}',vsWho:'vs'}
  };
  function onlineOtk(key,vars){
    const table=OT[state.lang]||OT.en;
    let out=(table&&table[key])||OT.zh[key]||key;
    if(vars) Object.keys(vars).forEach(name=>{out=out.split('{'+name+'}').join(vars[name]);});
    return out;
  }
  function applyOnlineI18n(){
    document.querySelectorAll('[data-ot]').forEach(el=>{el.textContent=onlineOtk(el.dataset.ot);});
    document.querySelectorAll('[data-ot-ph]').forEach(el=>{el.placeholder=onlineOtk(el.dataset.otPh);});
  }
  const online={client:null,code:'',pid:'',name:'',isHost:false,phase:'idle',seq:0,total:8,type:'calc',level:'normal',
    ms:ONLINE_MS,players:{},q:null,left:0,deadline:0,tickId:null,answered:false,answeredSet:{},
    hostTimer:null,nextTimer:null,pingId:null,watchId:null,rewarded:false,recorded:false,connected:false,hostPid:'',seen:{}};

  function onlineEsc(value){
    return String(value==null?'':value).replace(/[&<>"']/g,ch=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[ch]));
  }
  function onlineStatus(kind,text){
    const box=$('onlineStatus');
    if(!box) return;
    box.classList.remove('on','bad');
    if(kind) box.classList.add(kind);
    $('onlineStatusText').textContent=text||'';
  }
  function onlineSay(where,text,kind){ setStatus(where,text||'',kind||''); }
  function onlineRandomCode(){
    let out='';
    for(let i=0;i<5;i++) out+=CODE_CHARS[Math.floor(Math.random()*CODE_CHARS.length)];
    return out;
  }
  function onlineReadName(){
    const typed=($('onlineName')&&$('onlineName').value||'').trim();
    const fallback=($('playerName')&&$('playerName').value||'').trim()||state.playerName||'';
    return (typed||fallback||'Player').slice(0,12);
  }
  function onlinePublish(msg){
    const client=online.client;
    if(!client||!online.connected) return;
    if(!msg.pid) msg.pid=online.pid;
    try{ client.publish(ONLINE_BASE+online.code,JSON.stringify(msg),{qos:0}); }catch(err){}
  }
  function onlineDisconnect(){
    if(online.pingId){clearInterval(online.pingId);online.pingId=null;}
    if(online.watchId){clearInterval(online.watchId);online.watchId=null;}
    if(online.hostTimer){clearTimeout(online.hostTimer);online.hostTimer=null;}
    if(online.nextTimer){clearTimeout(online.nextTimer);online.nextTimer=null;}
    onlineStopTick();
    const client=online.client;
    online.client=null;
    online.connected=false;
    if(client){ try{client.end(true);}catch(err){} }
  }
  function onlineConnect(code,isHost,done){
    onlineDisconnect();
    if(typeof mqtt==='undefined'){
      onlineStatus('bad',onlineOtk('offline'));
      onlineSay('onlineMsg',onlineOtk('noLib'),'error');
      return;
    }
    online.code=code; online.isHost=isHost; online.hostPid='';
    online.pid=(isHost?'h':'p')+Math.random().toString(36).slice(2,8);
    online.phase='idle'; online.seq=0; online.q=null;
    online.players={}; online.answeredSet={}; online.seen={}; online.rewarded=false;
    onlineStatus('',onlineOtk('connecting'));
    onlineSay('onlineMsg','');
    let client;
    try{
      client=mqtt.connect(MQTT_URL,{clientId:'mpark_'+Math.random().toString(16).slice(2,10),clean:true,
        connectTimeout:9000,reconnectPeriod:0,keepalive:45,protocolVersion:4});
    }catch(err){
      onlineStatus('bad',onlineOtk('offline'));
      onlineSay('onlineMsg',onlineOtk('noLib'),'error');
      return;
    }
    online.client=client;
    client.on('connect',()=>{
      if(online.client!==client) return;
      online.connected=true;
      onlineStatus('on',onlineOtk('connected'));
      client.subscribe(ONLINE_BASE+code,{qos:0});
      onlineStartPing();
      if(typeof done==='function') done();
    });
    client.on('message',(topic,payload)=>{
      if(online.client!==client) return;
      let msg=null;
      try{ msg=JSON.parse(payload.toString()); }catch(err){ return; }
      onlineOnMessage(msg);
    });
    client.on('close',()=>{
      if(online.client!==client) return;
      online.connected=false;
      onlineStatus('bad',onlineOtk('offline'));
      onlineSay('onlineRoundMsg',onlineOtk('drop'),'error');
    });
    window.setTimeout(()=>{
      if(online.client===client&&!online.connected){
        onlineStatus('bad',onlineOtk('offline'));
        onlineSay('onlineMsg',onlineOtk('drop'),'error');
        try{ client.end(true); }catch(err){}
      }
    },10000);
  }
  function onlineStartPing(){
    if(online.pingId) clearInterval(online.pingId);
    online.pingId=setInterval(()=>{
      onlinePublish({t:'ping',name:online.name});
      if(online.isHost) onlinePrunePlayers();
    },12000);
  }
  function onlinePrunePlayers(){
    const now=Date.now();
    let changed=false;
    Object.keys(online.players).forEach(pid=>{
      if(pid===online.pid) return;
      if(now-(online.seen[pid]||now)>42000){
        delete online.players[pid]; delete online.seen[pid]; changed=true;
      }
    });
    if(changed){ onlineBroadcastPlayers(); onlineCheckAllAnswered(); }
  }
  function onlinePlayerList(){
    return Object.keys(online.players).map(pid=>{
      const item=online.players[pid];
      return {pid:item.pid,name:item.name,score:item.score||0,correct:item.correct||0,ready:!!item.ready,host:!!item.host,last:item.last||''};
    });
  }
  function onlineBroadcastPlayers(){
    if(!online.isHost) return;
    onlinePublish({t:'players',list:onlinePlayerList(),phase:online.phase,total:online.total,type:online.type,level:online.level});
  }
  function onlineApplyPlayers(list){
    const map={};
    (list||[]).forEach(item=>{
      if(!item||!item.pid) return;
      map[item.pid]={pid:item.pid,name:item.name||'Player',score:item.score||0,correct:item.correct||0,ready:!!item.ready,host:!!item.host,last:item.last||''};
      rankNote(item.pid,item.name,item.score||0);
      if(item.host) online.hostPid=item.pid;
    });
    online.players=map;
    onlineRenderPlayers();
  }
  function onlineRenderPlayers(){
    const box=$('onlinePlayers');
    if(!box) return;
    const list=onlinePlayerList().sort((a,b)=>(b.score-a.score)||(a.host?-1:1));
    if(!list.length){ box.innerHTML='<div class="online-empty">'+onlineEsc(onlineOtk('waitingPlayers'))+'</div>'; return; }
    box.innerHTML=list.map(item=>{
      const tags=[];
      if(item.host) tags.push(onlineOtk('host'));
      if(item.pid===online.pid) tags.push(onlineOtk('you'));
      return '<div class="online-player'+(item.pid===online.pid?' me':'')+'">'+
        '<span class="op-name">'+onlineEsc(item.name)+(tags.length?'<span class="op-tag">'+tags.join(' · ')+'</span>':'')+'</span>'+
        '<span class="op-score">'+item.score+(item.last?'<span class="op-last">'+item.last+'</span>':'')+'</span></div>';
    }).join('');
  }
  function onlineEnterRoom(){
    $('onlineLobby').classList.add('hidden');
    $('onlineRoom').classList.remove('hidden');
    $('onlineResult').classList.add('hidden');
    $('onlineSettings').classList.toggle('hidden',!online.isHost);
    onlineRenderPlayers();
  }
  function onlineBackToLobby(){
    $('onlineLobby').classList.remove('hidden');
    $('onlineRoom').classList.add('hidden');
    $('onlineResult').classList.add('hidden');
    online.phase='idle';
    onlineStopTick();
    if($('onlineQuestion')) $('onlineQuestion').textContent=onlineOtk('waiting');
    if($('onlineProgress')) $('onlineProgress').textContent='';
    if($('onlineAns')) $('onlineAns').value='';
    if($('onlineAnswer')) $('onlineAnswer').textContent='';
    if($('onlineRoundMsg')) setStatus('onlineRoundMsg','');
  }
  function onlineEnter(){
    if($('onlineName')&&!$('onlineName').value) $('onlineName').value=state.playerName||'';
    applyOnlineI18n();
    onlineRenderPlayers();
  }
  function onlineCreateRoom(){
    ensureUser();
    online.name=onlineReadName();
    const code=onlineRandomCode();
    onlineStatus('',onlineOtk('connecting'));
    onlineConnect(code,true,()=>{
      online.players[online.pid]={pid:online.pid,name:online.name,score:0,correct:0,ready:true,host:true};
      online.seen[online.pid]=Date.now();
      online.total=parseInt($('onlineTotal').value,10)||8;
      online.type=$('onlineType').value;
      online.level=$('onlineLevel').value;
      $('roomCode').textContent=code;
      onlineEnterRoom();
      onlineBroadcastPlayers();
      onlineSay('onlineRoundMsg',onlineOtk('startHint'),'info');
    });
  }
  function onlineJoinRoom(){
    ensureUser();
    const code=($('joinCode').value||'').trim().toUpperCase();
    if(!/^[A-Z0-9]{5}$/.test(code)){ onlineSay('onlineMsg',onlineOtk('codeBad'),'error'); return; }
    online.name=onlineReadName();
    onlineConnect(code,false,()=>{
      $('roomCode').textContent=code;
      onlineEnterRoom();
      onlinePublish({t:'hello',name:online.name});
      onlineSay('onlineRoundMsg',onlineOtk('joined'),'info');
      onlineWatchHost();
      [500,1200,2400,4000].forEach(delay=>{
        window.setTimeout(()=>{
          if(online.client&&!online.isHost&&Object.keys(online.players).length<1){
            onlinePublish({t:'hello',name:online.name});
          }
        },delay);
      });
    });
  }
  function onlineLeave(){
    const client=online.client;
    const roomCode=online.code;
    const sendBye=()=>{
      if(!client) return;
      try{ client.publish(ONLINE_BASE+roomCode,JSON.stringify({t:'bye',pid:online.pid}),{qos:0}); }catch(err){}
    };
    if(client&&online.connected){ sendBye(); window.setTimeout(sendBye,180); }
    online.code=''; online.isHost=false; online.players={}; online.hostPid=''; online.phase='idle';
    onlineStatus('',onlineOtk('offline'));
    onlineBackToLobby();
    onlineSay('onlineMsg',onlineOtk('left'),'info');
    onlineRenderPlayers();
    window.setTimeout(onlineDisconnect,460);
  }
  function onlineWatchHost(){
    if(online.watchId){clearInterval(online.watchId);online.watchId=null;}
    online.watchId=setInterval(()=>{
      if(online.isHost||!online.connected||!online.hostPid) return;
      if(Date.now()-(online.seen[online.hostPid]||Date.now())>32000){
        if(online.watchId){clearInterval(online.watchId);online.watchId=null;}
        onlineSay('onlineRoundMsg',onlineOtk('hostLeft'),'error');
        onlineDisconnect();
        onlineBackToLobby();
        onlineSay('onlineMsg',onlineOtk('hostLeft'),'error');
      }
    },4000);
  }
  function onlineStart(){
    if(!online.isHost||online.phase==='play') return;
    online.total=parseInt($('onlineTotal').value,10)||8;
    online.type=$('onlineType').value;
    online.level=$('onlineLevel').value;
    Object.keys(online.players).forEach(pid=>{online.players[pid].score=0;online.players[pid].correct=0;});
    online.seq=0; online.phase='play'; online.rewarded=false; online.recorded=false; online.answeredSet={};
    $('onlineResult').classList.add('hidden');
    onlinePublish({t:'start',total:online.total,type:online.type,level:online.level,list:onlinePlayerList()});
    onlineRenderPlayers();
    playSound('levelup');
    onlineHostNext();
  }
  function onlineHostNext(){
    if(!online.isHost) return;
    if(online.seq>=online.total){ onlineHostEnd(); return; }
    online.seq++;
    if(!online.answeredSet[online.seq]) online.answeredSet[online.seq]={};
    const question=buildMultiQuestion(online.type,online.level);
    onlinePublish({t:'q',seq:online.seq,total:online.total,type:online.type,level:online.level,ms:ONLINE_MS,q:question});
    onlineApplyQuestion(question,online.seq,ONLINE_MS);
    if(online.hostTimer) clearTimeout(online.hostTimer);
    online.hostTimer=window.setTimeout(()=>{ onlineHostReveal(); },ONLINE_MS+900);
  }
  function onlineHostReveal(){
    if(!online.isHost||online.phase!=='play'||!online.q) return;
    if(online.hostTimer){clearTimeout(online.hostTimer);online.hostTimer=null;}
    const display=online.q.displayAnswer;
    onlinePublish({t:'reveal',seq:online.seq,display:display});
    onlineApplyReveal(online.seq,display);
    if(online.nextTimer) clearTimeout(online.nextTimer);
    online.nextTimer=window.setTimeout(()=>{ onlineHostNext(); },2800);
  }
  function onlineHostEnd(){
    online.phase='end';
    const board=onlinePlayerList().sort((a,b)=>b.score-a.score).map((item,index)=>({
      pid:item.pid,name:item.name,score:item.score,correct:item.correct,host:item.host,rank:index+1
    }));
    onlinePublish({t:'end',board:board});
    onlineShowResult(board);
  }
  function onlineApplyQuestion(question,seq,ms){
    if(!question) return;
    online.q=question; online.seq=seq; online.phase='play'; online.answered=false; online.ms=ms||ONLINE_MS;
    const box=$('onlineQuestion');
    box.textContent=seq+'/'+online.total+' · '+question.text;
    box.classList.remove('flash-good','shake');
    $('onlineAns').value='';
    $('onlineAns').removeAttribute('disabled');
    onlineSay('onlineRoundMsg','');
    if($('onlineAnswer')) $('onlineAnswer').textContent='';
    $('onlineResult').classList.add('hidden');
    Object.keys(online.players).forEach(pid=>{online.players[pid].last='';});
    onlineRenderPlayers();
    online.deadline=Date.now()+online.ms;
    onlineStartTick();
    playSound('click');
  }
  function onlineApplyReveal(seq,display){
    if(seq!==online.seq) return;
    onlineStopTick();
    if($('onlineAnswer')) $('onlineAnswer').textContent=tr('answerIs')+' '+display;
    playSound('unlock');
  }
  function onlineStartTick(){
    onlineStopTick();
    const paint=()=>{
      const left=Math.max(0,(online.deadline-Date.now())/1000);
      online.left=left;
      const sec=Math.ceil(left);
      if($('onlineProgress')) $('onlineProgress').textContent=online.seq+'/'+online.total+' · ⏱ '+sec+'s';
      setTimerText('⏱ '+sec+'s',sec<=5);
      if(left<=0){ onlineStopTick(); onlineTimeUp(); }
    };
    paint();
    online.tickId=setInterval(paint,200);
  }
  function onlineStopTick(){
    if(online.tickId){clearInterval(online.tickId);online.tickId=null;}
    setTimerText('—',false);
  }
  function onlineTimeUp(){
    if(online.phase!=='play'||online.answered||!online.q) return;
    online.answered=true;
    onlineSay('onlineRoundMsg',tr('timeUp'),'error');
    playSound('timeout');
    const me=online.players[online.pid];
    onlinePublish({t:'score',seq:online.seq,score:me?me.score:0,correct:me?me.correct:0,ok:false});
    if(online.isHost) onlineCheckAllAnswered();
  }
  function onlineSubmit(){
    if(online.phase!=='play'||online.answered||!online.q) return;
    const raw=($('onlineAns').value||'').trim();
    if(!raw){ onlineSay('onlineRoundMsg',onlineOtk('needAnswer'),'error'); return; }
    const isFormula=online.type==='game24';
    const value=isFormula?parseFormula(raw,online.q.numbers):parseNumber(raw);
    if(value===null){ onlineSay('onlineRoundMsg',isFormula?tr('invalid24'):tr('invalid'),'error'); return; }
    const ok=Math.abs(value-online.q.answer)<1e-6;
    online.answered=true;
    onlineStopTick();
    const base=POINTS[online.level]||6;
    const speed=ok&&online.left>online.ms/1000*0.5?2:0;
    const gain=ok?base+speed:0;
    const me=online.players[online.pid];
    if(me){ me.score+=gain; if(ok) me.correct++; }
    onlineRenderPlayers();
    if(ok){
      playCorrect();
      const card=$('onlineQuestion');
      card.classList.add('flash-good');
      window.setTimeout(()=>card.classList.remove('flash-good'),460);
      onlineSay('onlineRoundMsg',tr('correct')+' +'+gain,'success');
    }else{
      playSound('wrong');
      const card=$('onlineQuestion');
      card.classList.add('shake');
      window.setTimeout(()=>card.classList.remove('shake'),460);
      onlineSay('onlineRoundMsg',tr('wrong'),'error');
    }
    $('onlineAns').setAttribute('disabled','disabled');
    onlinePublish({t:'score',seq:online.seq,score:me?me.score:0,correct:me?me.correct:0,ok:ok});
    if(online.isHost) onlineCheckAllAnswered();
  }
  function onlineMarkAnswered(seq,pid){
    if(!online.answeredSet[seq]) online.answeredSet[seq]={};
    online.answeredSet[seq][pid]=true;
    onlineCheckAllAnswered();
  }
  function onlineCheckAllAnswered(){
    if(!online.isHost||online.phase!=='play') return;
    const set=online.answeredSet[online.seq]||{};
    const all=Object.keys(online.players).every(pid=>set[pid]);
    if(all) onlineHostReveal();
  }
  function onlineShowResult(board){
    online.phase='end';
    onlineStopTick();
    const rowsSource=(board&&board.length?board:onlinePlayerList());
    recordOnlineGame(rowsSource);
    const mineIndex=rowsSource.findIndex(item=>item.pid===online.pid);
    let reward=0;
    if(mineIndex>=0&&!online.rewarded){
      reward=[30,20,12][mineIndex]||6;
      online.rewarded=true;
      state.coins+=reward;
      save();
      updateScores();
    }
    const rows=rowsSource.map((item,index)=>'<div class="leader-row'+(item.pid===online.pid?' me':'')+'">'+
      '<span>'+((['🥇','🥈','🥉'][index]||(index+1)+'.')+' '+onlineEsc(item.name)+(item.pid===online.pid?' ('+onlineOtk('you')+')':''))+'</span>'+
      '<span>'+item.score+'</span></div>').join('');
    const note=mineIndex>=0?('<p class="rank-note">'+onlineOtk('yourRank',{n:mineIndex+1})+(reward?' · '+onlineOtk('rewardNote',{n:reward}):'')+'</p>'):'';
    const again=online.isHost
      ? '<div class="controls"><button class="action-btn btn-orange" id="onlineAgainBtn" type="button">'+onlineOtk('restart')+'</button></div>'
      : '<p class="rank-note">'+onlineOtk('waitHost')+'</p>';
    $('onlineResult').innerHTML='<h3>'+onlineOtk('finalBoard')+'</h3>'+rows+note+again;
    $('onlineResult').classList.remove('hidden');
    const btn=$('onlineAgainBtn');
    if(btn) btn.addEventListener('click',onlineStart);
    playSound('levelup');
  }
  function onlineOnMessage(msg){
    if(!msg||!msg.t) return;
    if(window.__oLog) window.__oLog.push(msg.t+'|'+Object.keys(msg).join(','));
    if(msg.pid&&msg.pid!==online.pid) online.seen[msg.pid]=Date.now();
    const type=msg.t;
    if(type==='hello'){
      if(!online.isHost) return;
      if(online.phase==='play'){ onlinePublish({t:'busy'}); return; }
      online.players[msg.pid]={pid:msg.pid,name:msg.name||'Player',score:0,correct:0,ready:true,host:false};
      online.seen[msg.pid]=Date.now();
      onlineRenderPlayers();
      onlineBroadcastPlayers();
      playSound('coin');
      window.setTimeout(()=>onlineBroadcastPlayers(),700);
      return;
    }
    if(type==='players'){
      if(online.isHost) return;
      onlineApplyPlayers(msg.list);
      if(msg.total) online.total=msg.total;
      if(msg.type) online.type=msg.type;
      if(msg.level) online.level=msg.level;
      return;
    }
    if(type==='busy'){ onlineSay('onlineMsg',onlineOtk('busy'),'error'); return; }
    if(type==='ping'){
      if(online.isHost&&!online.players[msg.pid]&&online.phase==='idle'){
        online.players[msg.pid]={pid:msg.pid,name:msg.name||'Player',score:0,correct:0,ready:true,host:false};
        online.seen[msg.pid]=Date.now();
        onlineBroadcastPlayers();
      }
      return;
    }
    if(type==='bye'){
      if(online.isHost){
        if(online.players[msg.pid]){ delete online.players[msg.pid]; delete online.seen[msg.pid]; onlineBroadcastPlayers(); }
        return;
      }
      if(msg.pid&&msg.pid===online.hostPid){
        onlineSay('onlineRoundMsg',onlineOtk('hostLeft'),'error');
        onlineDisconnect();
        onlineBackToLobby();
        onlineSay('onlineMsg',onlineOtk('hostLeft'),'error');
      }
      return;
    }
    if(type==='start'){
      online.total=msg.total||online.total;
      online.type=msg.type||online.type;
      online.level=msg.level||online.level;
      online.seq=0; online.phase='play'; online.rewarded=false;
      if(msg.list) onlineApplyPlayers(msg.list);
      $('onlineResult').classList.add('hidden');
      playSound('levelup');
      return;
    }
    if(type==='q'){
      online.total=msg.total||online.total;
      online.type=msg.type||online.type;
      online.level=msg.level||online.level;
      onlineApplyQuestion(msg.q,msg.seq,msg.ms||ONLINE_MS);
      return;
    }
    if(type==='reveal'){ onlineApplyReveal(msg.seq,msg.display); return; }
    if(type==='score'){
      const player=online.players[msg.pid];
      if(player){
        player.score=msg.score||0;
        player.correct=msg.correct||0;
        player.last=msg.ok?'✅':'❌';
        onlineRenderPlayers();
        rankNote(msg.pid,player.name,player.score);
      }
      if(msg.pid!==online.pid&&msg.ok) playSound('coin');
      if(online.isHost) onlineMarkAnswered(msg.seq,msg.pid);
      return;
    }
    if(type==='end'){ onlineShowResult(msg.board||[]); return; }
  }

  /* ===== 绑定 ===== */
  function bind(){
    document.querySelectorAll('[data-page]').forEach(button=>{
      button.addEventListener('click',()=>{
        const page=button.dataset.page;
        if(page==='pageUltimate'&&state.totalScore<40){
          setStatus('msgUltimate',tr('need40'),'error');
          return;
        }
        showPage(page);
      });
    });
    document.querySelectorAll('[data-back]').forEach(button=>{
      button.addEventListener('click',()=>showPage('homePage'));
    });
    $('langBtn').addEventListener('click',()=>{
      const open=$('langMenu').classList.toggle('open');
      $('langBtn').setAttribute('aria-expanded',String(open));
    });
    document.addEventListener('click',event=>{
      if(!event.target.closest('.lang-wrap')){
        $('langMenu').classList.remove('open');
        $('langBtn').setAttribute('aria-expanded','false');
      }
    });

    $('submit24Btn').addEventListener('click',()=>submitSingle('game24'));
    $('next24Btn').addEventListener('click',()=>create24('game24',$('diff24').value));
    $('show24Btn').addEventListener('click',()=>showAnswer('game24'));

    $('submitCalcBtn').addEventListener('click',()=>submitSingle('calc'));
    $('nextCalcBtn').addEventListener('click',()=>createArithmetic('calc',$('diffCalc').value));
    $('showCalcBtn').addEventListener('click',()=>showAnswer('calc'));

    $('submitWordBtn').addEventListener('click',()=>submitSingle('word'));
    $('nextWordBtn').addEventListener('click',()=>createWord('word',$('diffWord').value));
    $('showWordBtn').addEventListener('click',()=>showAnswer('word'));

    $('submitUltimateBtn').addEventListener('click',()=>submitSingle('ultimate'));
    $('nextUltimateBtn').addEventListener('click',()=>createByType('ultimate',$('ultimateType').value,'devil'));
    $('showUltimateBtn').addEventListener('click',()=>showAnswer('ultimate'));

    $('checkSudokuBtn').addEventListener('click',checkSudoku);
    $('newSudokuBtn').addEventListener('click',createSudoku);

    $('addBotBtn').addEventListener('click',addBot);
    $('clearPlayersBtn').addEventListener('click',clearPlayers);
    $('startMultiBtn').addEventListener('click',startMulti);
    $('submitMultiBtn').addEventListener('click',submitMulti);
    $('nextMultiBtn').addEventListener('click',()=>{
      if(!state.multi.active){setStatus('msgMulti',tr('roundOver'),'info');return;}
      nextMulti();
    });

    ['diff24','diffCalc','diffWord'].forEach(id=>{
      $(id).addEventListener('change',()=>{
        if(id==='diff24') create24('game24',$('diff24').value);
        if(id==='diffCalc') createArithmetic('calc',$('diffCalc').value);
        if(id==='diffWord') createWord('word',$('diffWord').value);
      });
    });
    $('diffSudoku').addEventListener('change',createSudoku);
    $('multiType').addEventListener('change',()=>{
      if(state.multi.active) nextMulti();
    });
    $('ultimateType').addEventListener('change',()=>{
      if(state.totalScore>=40) createByType('ultimate',$('ultimateType').value,'devil');
    });

    $('soundBtn').addEventListener('click',()=>{
      const cur=volumeLevel();
      state.soundVolume=cur>0.75?0.5:(cur>0?0:1);
      state.soundOn=state.soundVolume>0;
      save();renderSoundBtn();renderMusicBtn();
      if(state.soundOn){
        playSound('click');
        if(state.musicOn) startMusic(); else stopMusic();
      }else stopMusic();
    });
    $('musicBtn').addEventListener('click',()=>{
      state.musicOn=!state.musicOn;
      save();renderMusicBtn();
      if(state.musicOn){startMusic();playSound('click');}else{stopMusic();}
    });
    document.addEventListener('visibilitychange',()=>{
      if(document.hidden) stopMusic();
      else if(state.musicOn) startMusic();
    });
    document.addEventListener('pointerdown',function once(){
      if(state.musicOn) startMusic();
    },{once:true});
    document.querySelectorAll('.tab').forEach(btn=>{
      btn.addEventListener('click',()=>{
        const key=btn.dataset.tab;
        playSound('click');
        if(key==='items'){toggleSheet();return;}
        toggleSheet(false);
        showPage(key==='home'?'homePage':key);
      });
    });
    const backdrop=$('sheetBackdrop');
    if(backdrop) backdrop.addEventListener('click',()=>toggleSheet(false));
    document.addEventListener('keydown',event=>{
      if(event.key==='Escape') toggleSheet(false);
    });
    $('dailyBtn').addEventListener('click',doCheckin);
    $('redoAllBtn').addEventListener('click',redoAllMistakes);
    $('clearMistakesBtn').addEventListener('click',()=>{
      if(!state.mistakes.length){setStatus('msgMistakes',tr('mistakesEmpty'),'info');return;}
      if(!window.confirm(tr('clearConfirm'))) return;
      state.mistakes=[];
      save();renderMistakes();
      setStatus('msgMistakes',tr('cleared'),'success');
      playSound('click');
    });
    $('playerName').addEventListener('input',event=>{
      state.playerName=event.target.value.slice(0,24);
      save();
      initLeaderboard();
      renderPlayers();
    });

    [[ 'ans24','game24'],['ansCalc','calc'],['ansWord','word'],['ansUltimate','ultimate']]
      .forEach(([inputId,mode])=>{
        $(inputId).addEventListener('keydown',event=>{
          if(event.key==='Enter'){event.preventDefault();submitSingle(mode);}
        });
      });
    const rankTabs=$('rankTabs');
    if(rankTabs) rankTabs.addEventListener('click',event=>{
      const btn=event.target.closest('.rank-tab');
      if(!btn) return;
      state.rankView=btn.dataset.rank;
      save();
      playSound('click');
      initLeaderboard();
    });
    $('createRoomBtn').addEventListener('click',onlineCreateRoom);
    $('joinRoomBtn').addEventListener('click',onlineJoinRoom);
    $('joinCode').addEventListener('keydown',event=>{
      if(event.key==='Enter'){event.preventDefault();onlineJoinRoom();}
    });
    $('leaveRoomBtn').addEventListener('click',onlineLeave);
    $('onlineStartBtn').addEventListener('click',onlineStart);
    $('onlineSubmitBtn').addEventListener('click',onlineSubmit);
    $('onlineAns').addEventListener('keydown',event=>{
      if(event.key==='Enter'){event.preventDefault();onlineSubmit();}
    });
    $('copyCodeBtn').addEventListener('click',()=>{
      const done=()=>{onlineSay('onlineRoundMsg',onlineOtk('copied'),'success');playSound('coin');};
      if(navigator.clipboard&&navigator.clipboard.writeText){
        navigator.clipboard.writeText(online.code).then(done).catch(done);
      }else done();
    });
    ['onlineType','onlineLevel','onlineTotal'].forEach(id=>{
      $(id).addEventListener('change',()=>{
        if(!online.isHost) return;
        online.type=$('onlineType').value;
        online.level=$('onlineLevel').value;
        online.total=parseInt($('onlineTotal').value,10)||8;
        onlineBroadcastPlayers();
      });
    });
    $('multiAns').addEventListener('keydown',event=>{
      if(event.key==='Enter'){event.preventDefault();submitMulti();}
    });
  }

  /* ===== 初始化 ===== */
  function init(){
    load();
    if(!state.rankView) state.rankView='local';
    if(!state.onlineStats) state.onlineStats={games:0,wins:0,best:0,total:0,recent:[]};
    renderLanguageMenu();
    fillSelects();
    bind();

    $('playerName').value=state.playerName;

    setLanguage(state.lang);
    applyThemeClass();
    updateScores();
    initLeaderboard();
    renderShop();

    ['game24','calc','word','sudoku','multi','ultimate'].forEach(renderProgress);
    resetMultiPlayers();
    renderItemBar();
    renderDaily();
    renderMistakes();
    renderSoundBtn();
    renderMusicBtn();
    showPage('homePage');
    setStatus('msgMistakes','');
  }

  init();

  window.MathPark={state:state,SHOP_ITEMS:SHOP_ITEMS,tr:tr,online:online,onlineCreateRoom:onlineCreateRoom,onlineJoinRoom:onlineJoinRoom,onlineStart:onlineStart};
})();
</script>
</body>
</html>
