<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>💰 Controle Financeiro Pro</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet"/>
<style>
*{box-sizing:border-box;margin:0;padding:0;-webkit-font-smoothing:antialiased}
:root{
  --glass:rgba(255,255,255,0.07);
  --glass2:rgba(255,255,255,0.12);
  --border:rgba(255,255,255,0.12);
  --blue:#00c6ff;--blue2:#0072ff;
  --green:#00e676;--green2:#34d399;
  --purple:#a78bfa;--purple2:#7c3aed;
  --red:#ff4d4d;--yellow:#ffd700;
  --gold:#F5C842;--gold-dim:#c9a32b;
  --text:#f0f4ff;--muted:rgba(240,244,255,0.5);
  --surface:#12121a;--surface2:#1a1a26;--surface3:#222232;
  --radius:18px;
}
body{min-height:100vh;font-family:'DM Sans',system-ui,sans-serif;color:var(--text);background:#050d1a;overflow-x:hidden;}
 
/* ─── BG ─── */
.bg{position:fixed;inset:0;z-index:0;overflow:hidden}
.bg::before{content:'';position:absolute;inset:0;
  background:radial-gradient(ellipse 80% 60% at 20% 10%,rgba(0,114,255,0.25) 0%,transparent 60%),
    radial-gradient(ellipse 60% 50% at 80% 80%,rgba(167,139,250,0.2) 0%,transparent 55%),
    radial-gradient(ellipse 50% 40% at 60% 30%,rgba(0,198,255,0.12) 0%,transparent 50%),
    linear-gradient(145deg,#050d1a 0%,#0a1628 40%,#0d1f3c 100%);}
.bg-grid{position:absolute;inset:0;background-image:linear-gradient(rgba(255,255,255,0.03) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,0.03) 1px,transparent 1px);background-size:40px 40px;}
.bg-orb1{position:absolute;width:600px;height:600px;border-radius:50%;background:radial-gradient(circle,rgba(0,114,255,0.15) 0%,transparent 70%);top:-200px;left:-200px;animation:float 8s ease-in-out infinite;}
.bg-orb2{position:absolute;width:500px;height:500px;border-radius:50%;background:radial-gradient(circle,rgba(167,139,250,0.12) 0%,transparent 70%);bottom:-150px;right:-100px;animation:float 10s ease-in-out infinite reverse;}
.bg-orb3{position:absolute;width:300px;height:300px;border-radius:50%;background:radial-gradient(circle,rgba(0,230,118,0.08) 0%,transparent 70%);top:40%;left:50%;animation:float 12s ease-in-out infinite;}
@keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-30px)}}
 
/* ─── WELCOME SCREEN ─── */
#welcomeScreen{position:relative;z-index:10;display:flex;align-items:center;justify-content:center;min-height:100vh;padding:20px;}
.welcome-wrap{width:100%;max-width:520px;animation:fadeUp .6s ease;}
@keyframes fadeUp{from{opacity:0;transform:translateY(24px)}to{opacity:1;transform:translateY(0)}}
.welcome-logo{text-align:center;margin-bottom:32px;}
.welcome-logo-icon{width:72px;height:72px;border-radius:20px;background:linear-gradient(135deg,var(--blue),var(--blue2));display:flex;align-items:center;justify-content:center;font-size:36px;margin:0 auto 16px;box-shadow:0 8px 40px rgba(0,114,255,0.5);}
.welcome-logo h1{font-family:'Syne',sans-serif;font-size:28px;font-weight:900;letter-spacing:.5px}
.welcome-logo p{font-size:14px;color:var(--muted);margin-top:6px}
.welcome-card{background:rgba(255,255,255,0.06);border:1px solid rgba(255,255,255,0.14);border-radius:24px;padding:36px;backdrop-filter:blur(20px);box-shadow:0 20px 60px rgba(0,0,0,0.4);}
.wtabs{display:flex;background:rgba(255,255,255,0.05);border-radius:12px;padding:4px;margin-bottom:28px;gap:4px;}
.wtab{flex:1;padding:11px;border:none;border-radius:9px;background:transparent;color:var(--muted);font-weight:700;font-size:13px;cursor:pointer;transition:.2s;font-family:'DM Sans',sans-serif;}
.wtab.active{background:linear-gradient(135deg,var(--blue),var(--blue2));color:#fff;box-shadow:0 4px 15px rgba(0,114,255,0.35);}
.wform{display:none;flex-direction:column;gap:16px;}
.wform.active{display:flex;}
.fgroup-w{display:flex;flex-direction:column;gap:6px;}
.fgroup-w label{font-size:11px;font-weight:700;color:var(--muted);text-transform:uppercase;letter-spacing:.5px;}
.inp-wrap{position:relative;}
.inp-wrap .ico{position:absolute;left:14px;top:50%;transform:translateY(-50%);font-size:15px;opacity:.6;pointer-events:none;}
.inp-w{width:100%;padding:13px 14px 13px 42px;border-radius:11px;border:1px solid var(--border);background:rgba(255,255,255,0.06);color:var(--text);font-size:14px;outline:none;transition:.2s;font-family:'DM Sans',sans-serif;}
.inp-w:focus{border-color:rgba(0,198,255,0.5);background:rgba(0,198,255,0.05);box-shadow:0 0 0 3px rgba(0,198,255,0.1);}
.inp-w::placeholder{color:rgba(240,244,255,0.25);}
.wdivider{display:flex;align-items:center;gap:12px;color:var(--muted);font-size:12px;}
.wdivider::before,.wdivider::after{content:'';flex:1;height:1px;background:var(--border);}
.btn-primary{padding:14px;border-radius:11px;border:none;background:linear-gradient(135deg,var(--blue),var(--blue2));color:#fff;font-weight:800;font-size:15px;cursor:pointer;transition:.2s;box-shadow:0 6px 20px rgba(0,114,255,0.4);letter-spacing:.3px;font-family:'DM Sans',sans-serif;}
.btn-primary:hover{opacity:.9;transform:translateY(-1px);box-shadow:0 8px 25px rgba(0,114,255,0.5);}
.btn-primary:active{transform:scale(.98);}
.btn-secondary{padding:14px;border-radius:11px;border:none;background:linear-gradient(135deg,var(--purple),var(--purple2));color:#fff;font-weight:800;font-size:15px;cursor:pointer;transition:.2s;box-shadow:0 6px 20px rgba(124,58,237,0.4);letter-spacing:.3px;font-family:'DM Sans',sans-serif;}
.btn-secondary:hover{opacity:.9;transform:translateY(-1px);}
.btn-demo{padding:14px;border-radius:11px;border:none;background:rgba(255,255,255,0.06);border:1px solid var(--border);color:var(--text);font-weight:700;font-size:14px;cursor:pointer;transition:.2s;font-family:'DM Sans',sans-serif;}
.btn-demo:hover{background:rgba(255,255,255,0.1);}
.wmsg{border-radius:10px;padding:10px 14px;font-size:13px;font-weight:600;text-align:center;}
.wmsg.err{background:rgba(255,77,77,0.12);border:1px solid rgba(255,77,77,0.3);color:#ff8080;}
.wmsg.ok{background:rgba(0,230,118,0.1);border:1px solid rgba(0,230,118,0.25);color:var(--green);}
.terms-txt{font-size:11px;color:var(--muted);text-align:center;line-height:1.6;}
.welcome-footer{text-align:center;margin-top:18px;font-size:12px;color:var(--muted);}
 
/* ─── SETUP SCREEN ─── */
#setupScreen{position:relative;z-index:10;display:none;align-items:center;justify-content:center;min-height:100vh;padding:20px;}
.setup-wrap{width:100%;max-width:560px;animation:fadeUp .5s ease;}
.setup-card{background:rgba(255,255,255,0.06);border:1px solid rgba(255,255,255,0.14);border-radius:24px;padding:36px;backdrop-filter:blur(20px);box-shadow:0 20px 60px rgba(0,0,0,0.4);}
.setup-title{font-family:'Syne',sans-serif;font-size:22px;font-weight:800;margin-bottom:6px;}
.setup-sub{font-size:14px;color:var(--muted);margin-bottom:28px;}
.setup-section{margin-bottom:24px;}
.setup-section-title{font-size:13px;font-weight:700;color:var(--blue);text-transform:uppercase;letter-spacing:.5px;margin-bottom:12px;}
.setup-row{display:grid;grid-template-columns:1fr 1fr;gap:12px;}
.setup-inp{width:100%;padding:12px 14px;border-radius:11px;border:1px solid var(--border);background:rgba(255,255,255,0.06);color:var(--text);font-size:14px;outline:none;transition:.2s;font-family:'DM Sans',sans-serif;}
.setup-inp:focus{border-color:rgba(0,198,255,0.5);background:rgba(0,198,255,0.05);box-shadow:0 0 0 3px rgba(0,198,255,0.1);}
.setup-inp::placeholder{color:rgba(240,244,255,0.25);}
.cat-chips{display:flex;flex-wrap:wrap;gap:8px;margin-top:8px;}
.cat-chip{padding:6px 14px;border-radius:20px;border:1px solid var(--border);background:rgba(255,255,255,0.05);font-size:12px;font-weight:600;cursor:pointer;transition:.2s;display:flex;align-items:center;gap:5px;color:var(--muted);}
.cat-chip.on{background:rgba(0,198,255,0.12);border-color:rgba(0,198,255,0.35);color:var(--blue);}
.cat-chip:hover{background:rgba(255,255,255,0.1);}
.new-cat-row{display:flex;gap:8px;margin-top:10px;}
.new-cat-inp{flex:1;padding:10px 14px;border-radius:10px;border:1px solid var(--border);background:rgba(255,255,255,0.06);color:var(--text);font-size:13px;outline:none;transition:.2s;font-family:'DM Sans',sans-serif;}
.new-cat-inp:focus{border-color:rgba(0,198,255,0.5);}
.new-cat-inp::placeholder{color:rgba(240,244,255,0.25);}
.btn-cat-add{padding:10px 16px;border-radius:10px;border:none;background:linear-gradient(135deg,var(--blue),var(--blue2));color:#fff;font-weight:700;font-size:13px;cursor:pointer;transition:.2s;white-space:nowrap;}
.btn-cat-add:hover{opacity:.9;}
 
/* ─── APP SCREEN ─── */
#appScreen{display:none;position:relative;z-index:1;flex-direction:column;min-height:100vh;}
header{background:rgba(5,13,26,0.7);backdrop-filter:blur(20px);border-bottom:1px solid var(--border);padding:0 32px;display:flex;align-items:center;justify-content:space-between;height:68px;position:sticky;top:0;z-index:100;}
.logo{display:flex;align-items:center;gap:12px}
.logo-icon{width:38px;height:38px;border-radius:10px;background:linear-gradient(135deg,var(--blue),var(--blue2));display:flex;align-items:center;justify-content:center;font-size:20px;box-shadow:0 4px 15px rgba(0,114,255,0.4);}
.logo-text h1{font-family:'Syne',sans-serif;font-size:17px;font-weight:800;letter-spacing:.5px}
.logo-text p{font-size:11px;color:var(--muted);margin-top:1px}
.header-right{display:flex;align-items:center;gap:10px}
.badge{background:linear-gradient(135deg,rgba(0,198,255,0.15),rgba(0,114,255,0.15));border:1px solid rgba(0,198,255,0.25);border-radius:20px;padding:5px 13px;font-size:12px;font-weight:600;}
.user-chip{display:flex;align-items:center;gap:8px;background:var(--glass);border:1px solid var(--border);border-radius:20px;padding:5px 14px 5px 8px;font-size:12px;font-weight:600;cursor:pointer;transition:.2s;}
.user-chip:hover{background:var(--glass2);}
.user-avatar{width:26px;height:26px;border-radius:50%;background:linear-gradient(135deg,var(--purple),var(--blue2));display:flex;align-items:center;justify-content:center;font-size:13px;font-weight:800;}
.btn-logout{padding:6px 14px;border-radius:8px;border:1px solid rgba(255,77,77,0.25);background:rgba(255,77,77,0.08);color:#ff8080;font-size:12px;font-weight:700;cursor:pointer;transition:.2s;}
.btn-logout:hover{background:rgba(255,77,77,0.15);}
 
nav{display:flex;gap:4px;padding:20px 32px 0;border-bottom:1px solid var(--border);overflow-x:auto;}
nav::-webkit-scrollbar{height:0}
.nav-btn{display:flex;align-items:center;gap:7px;padding:11px 20px;border-radius:10px 10px 0 0;border:none;cursor:pointer;font-weight:600;font-size:13px;color:var(--muted);background:transparent;border-bottom:2px solid transparent;transition:.2s;white-space:nowrap;font-family:'DM Sans',sans-serif;}
.nav-btn:hover{color:var(--text);background:var(--glass)}
.nav-btn.active{color:var(--text);background:var(--glass2);border-bottom:2px solid var(--blue);box-shadow:0 0 20px rgba(0,198,255,0.1)}
 
.content{padding:28px 32px;flex:1}
.tab{display:none}.tab.active{display:block}
 
/* Cards */
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:16px;margin-bottom:24px}
.card{background:var(--glass);border:1px solid var(--border);border-radius:16px;padding:20px;backdrop-filter:blur(12px);transition:.2s;position:relative;overflow:hidden;}
.card:hover{background:var(--glass2);transform:translateY(-2px)}
.card-icon{font-size:26px;margin-bottom:8px}
.card-label{font-size:11px;color:var(--muted);font-weight:500;text-transform:uppercase;letter-spacing:.5px}
.card-value{font-size:20px;font-weight:800;margin-top:4px;font-family:'Syne',sans-serif;}
 
.box{background:var(--glass);border:1px solid var(--border);border-radius:18px;padding:24px;margin-bottom:20px;backdrop-filter:blur(12px);}
.box-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:18px;flex-wrap:wrap;gap:8px;}
.box-title{font-size:15px;font-weight:700;display:flex;align-items:center;gap:8px;font-family:'Syne',sans-serif;}
.box-badge{font-size:11px;background:var(--glass2);border:1px solid var(--border);border-radius:20px;padding:3px 10px;color:var(--muted);font-weight:600}
 
/* Period selector */
.period-row{display:flex;align-items:center;justify-content:space-between;margin-bottom:22px;flex-wrap:wrap;gap:12px;}
.period-selector{display:flex;gap:4px;background:rgba(255,255,255,0.05);border-radius:100px;padding:4px;border:1px solid var(--border);}
.period-btn{padding:6px 18px;border-radius:100px;border:none;background:transparent;color:var(--muted);font-family:'DM Sans',sans-serif;font-size:12px;font-weight:600;cursor:pointer;transition:.2s;}
.period-btn.active{background:linear-gradient(135deg,var(--blue),var(--blue2));color:#fff;}
 
/* Hero saldo */
.saldo-hero{background:linear-gradient(135deg,rgba(0,198,255,0.1),rgba(0,114,255,0.08));border:1px solid rgba(0,198,255,0.2);border-radius:18px;padding:24px 28px;display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:16px;margin-bottom:20px;}
.saldo-hero-left .label{font-size:12px;color:var(--muted);font-weight:600;text-transform:uppercase;letter-spacing:.5px;margin-bottom:6px}
.saldo-hero-left .valor{font-size:38px;font-weight:900;line-height:1;font-family:'Syne',sans-serif;}
.saldo-hero-right{display:flex;gap:24px;flex-wrap:wrap}
.sh-item .l{font-size:11px;color:var(--muted);font-weight:600}
.sh-item .v{font-size:18px;font-weight:800;margin-top:2px;font-family:'Syne',sans-serif;}
 
/* Progress bar */
.barra-wrap{margin-bottom:6px}
.barra-top{display:flex;justify-content:space-between;font-size:13px;font-weight:600;margin-bottom:8px}
.barra-bg{background:rgba(255,255,255,0.08);border-radius:99px;height:10px;overflow:hidden}
.barra-fill{height:10px;border-radius:99px;transition:width .8s cubic-bezier(.4,0,.2,1);background:linear-gradient(90deg,var(--blue),var(--blue2));}
.barra-bottom{display:flex;justify-content:space-between;font-size:11px;color:var(--muted);margin-top:6px}
 
/* Meta */
.meta-box{background:var(--glass);border:1px solid var(--border);border-radius:18px;padding:22px;margin-bottom:20px;backdrop-filter:blur(12px);}
.meta-title-row{display:flex;justify-content:space-between;align-items:center;margin-bottom:14px;flex-wrap:wrap;gap:8px;}
.meta-title{font-family:'Syne',sans-serif;font-size:15px;font-weight:700;}
.meta-status{font-size:12px;color:var(--muted);}
.bar-track{width:100%;height:8px;background:rgba(255,255,255,0.08);border-radius:100px;overflow:hidden}
.bar-fill{height:100%;background:linear-gradient(90deg,var(--blue2),var(--blue));border-radius:100px;transition:width .8s cubic-bezier(.4,0,.2,1);}
.meta-info{display:flex;justify-content:space-between;font-size:12px;color:var(--muted);margin-top:8px;}
 
/* Charts */
.charts-grid{display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-bottom:20px;}
.chart-card{background:var(--glass);border:1px solid var(--border);border-radius:18px;padding:22px;backdrop-filter:blur(12px);}
.chart-title{font-family:'Syne',sans-serif;font-size:12px;font-weight:700;color:var(--muted);text-transform:uppercase;letter-spacing:.06em;margin-bottom:16px;}
.chart-wrap{position:relative;height:210px;}
 
/* Cat list */
.cat-list-display{margin-top:16px;display:flex;flex-direction:column;gap:10px;}
.cat-item-d{display:flex;align-items:center;gap:12px;}
.cat-dot-d{width:10px;height:10px;border-radius:50%;flex-shrink:0;}
.cat-info-d{flex:1;}
.cat-name-d{font-size:13px;font-weight:500;display:flex;justify-content:space-between;}
.cat-bar-track-d{height:4px;background:rgba(255,255,255,0.08);border-radius:100px;margin-top:5px;overflow:hidden;}
.cat-bar-fill-d{height:100%;border-radius:100px;transition:width .8s;}
.cat-pct-d{font-size:11px;color:var(--muted);}
 
/* Forms */
.two-col{display:grid;grid-template-columns:1fr 1.6fr;gap:20px}
.form-section{display:flex;flex-direction:column;gap:14px}
.fgroup{display:flex;flex-direction:column;gap:5px}
.fgroup label{font-size:11px;color:var(--muted);font-weight:600;text-transform:uppercase;letter-spacing:.4px}
.fgroup input,.fgroup select{width:100%;padding:11px 14px;border-radius:10px;border:1px solid var(--border);background:rgba(255,255,255,0.06);color:var(--text);font-size:13px;transition:.2s;outline:none;font-family:'DM Sans',sans-serif;}
.fgroup input:focus,.fgroup select:focus{border-color:rgba(0,198,255,0.5);background:rgba(0,198,255,0.05);box-shadow:0 0 0 3px rgba(0,198,255,0.08)}
.fgroup select option{background:#0d1f3c}
.check-row{display:flex;align-items:center;gap:10px;font-size:13px;cursor:pointer;color:var(--muted)}
.check-row input[type=checkbox]{width:16px;height:16px;accent-color:var(--blue);cursor:pointer}
.divider{height:1px;background:var(--border);margin:4px 0 12px}
.btn{padding:12px 18px;border-radius:10px;border:none;color:#fff;font-weight:700;cursor:pointer;font-size:13px;width:100%;display:flex;align-items:center;justify-content:center;gap:7px;transition:.2s;letter-spacing:.3px;font-family:'DM Sans',sans-serif;}
.btn:hover{opacity:.88;transform:translateY(-1px)}
.btn:active{transform:scale(.98)}
.btn-blue{background:linear-gradient(135deg,var(--blue),var(--blue2));box-shadow:0 4px 15px rgba(0,114,255,0.3)}
.btn-green{background:linear-gradient(135deg,var(--green2),#059669);box-shadow:0 4px 15px rgba(52,211,153,0.3)}
.btn-purple{background:linear-gradient(135deg,var(--purple),var(--purple2));box-shadow:0 4px 15px rgba(167,139,250,0.3)}
.btn-ghost{background:transparent;border:1px solid var(--border);color:var(--muted)}
.btn-ghost:hover{border-color:rgba(255,255,255,0.25);color:var(--text)}
.btn-sm{padding:5px 10px;border-radius:7px;border:none;cursor:pointer;font-size:12px;font-weight:600;transition:.15s;}
.btn-sm:hover{opacity:.8}
.btn-edit-sm{background:rgba(0,198,255,0.12);color:var(--blue);border:1px solid rgba(0,198,255,0.2)}
.btn-del-sm{background:rgba(255,77,77,0.12);color:#ff8080;border:1px solid rgba(255,77,77,0.2)}
.btn-paga{background:rgba(255,255,255,0.07);color:var(--muted);border:1px solid var(--border)}
.btn-paga.on{background:rgba(0,230,118,0.12);color:var(--green);border:1px solid rgba(0,230,118,0.25)}
 
/* Items */
.item{display:flex;justify-content:space-between;align-items:center;padding:13px 0;border-bottom:1px solid rgba(255,255,255,0.06);transition:.15s;animation:fadeIn .3s ease;}
.item:last-child{border-bottom:none}
.item:hover{background:rgba(255,255,255,0.02);margin:0 -8px;padding:13px 8px;border-radius:8px;border-bottom:none}
@keyframes fadeIn{from{opacity:0;transform:translateY(6px)}to{opacity:1;transform:translateY(0)}}
.i-left{flex:1;min-width:0}
.i-desc{font-weight:600;font-size:13px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.i-sub{font-size:11px;color:var(--muted);margin-top:3px}
.i-status{font-size:11px;font-weight:700;margin-top:3px}
.i-right{display:flex;align-items:center;gap:8px;flex-shrink:0;margin-left:12px}
.i-val{font-weight:800;font-size:14px;min-width:80px;text-align:right;font-family:'Syne',sans-serif;}
 
/* Expense item */
.expense-item{display:flex;align-items:center;gap:14px;padding:12px 0;border-bottom:1px solid rgba(255,255,255,0.06);animation:fadeIn .3s ease;}
.expense-item:last-child{border-bottom:none}
.exp-icon{width:40px;height:40px;border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:1.2rem;flex-shrink:0;}
.exp-info{flex:1}
.exp-name{font-size:13px;font-weight:600;}
.exp-date{font-size:11px;color:var(--muted);margin-top:2px;}
.exp-right{text-align:right;display:flex;flex-direction:column;align-items:flex-end;gap:4px;}
.exp-value{font-family:'Syne',sans-serif;font-size:14px;font-weight:700;}
.exp-pct{font-size:11px;color:var(--muted);}
.btn-del-exp{background:transparent;border:none;color:var(--muted);cursor:pointer;font-size:14px;padding:4px 8px;border-radius:8px;transition:.2s;}
.btn-del-exp:hover{background:rgba(255,90,90,0.12);color:var(--red);}
 
/* Salary section */
.sal-display{display:flex;align-items:center;gap:20px;flex-wrap:wrap}
.sal-big{font-size:36px;font-weight:900;background:linear-gradient(135deg,var(--purple),var(--blue));-webkit-background-clip:text;-webkit-text-fill-color:transparent;font-family:'Syne',sans-serif;}
.sal-label{font-size:11px;color:var(--muted);font-weight:600;text-transform:uppercase;letter-spacing:.4px;margin-bottom:4px}
.btn-sal{padding:9px 16px;border-radius:9px;border:1px solid rgba(167,139,250,0.3);background:rgba(167,139,250,0.1);color:var(--purple);cursor:pointer;font-weight:700;font-size:12px;transition:.2s;font-family:'DM Sans',sans-serif;}
.btn-sal:hover{background:rgba(167,139,250,0.2)}
.sal-form{display:flex;gap:10px;align-items:flex-end;flex-wrap:wrap;margin-top:16px;padding-top:16px;border-top:1px solid var(--border)}
.sal-form input{padding:12px 16px;border-radius:10px;border:1px solid rgba(167,139,250,0.3);background:rgba(167,139,250,0.06);color:var(--text);font-size:16px;font-weight:700;width:200px;outline:none;font-family:'DM Sans',sans-serif;}
.sal-form input:focus{border-color:rgba(167,139,250,0.6);box-shadow:0 0 0 3px rgba(167,139,250,0.1)}
 
/* Resumo */
.resumo-box{background:linear-gradient(135deg,rgba(52,211,153,0.08),rgba(0,198,255,0.06));border:1px solid rgba(52,211,153,0.2);border-radius:18px;padding:22px;margin-top:20px;}
.resumo-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:16px;margin-top:14px}
.r-item .rl{font-size:11px;color:var(--muted);font-weight:600;text-transform:uppercase;letter-spacing:.4px}
.r-item .rv{font-size:20px;font-weight:900;margin-top:4px;font-family:'Syne',sans-serif;}
 
/* Alertas */
#alertas{padding:16px 32px 0}
.alerta{border-radius:12px;padding:12px 18px;margin-bottom:8px;display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;backdrop-filter:blur(10px);font-size:13px;}
.alerta.vencida{background:rgba(255,77,77,0.12);border:1px solid rgba(255,77,77,0.35)}
.alerta.avencer{background:rgba(255,215,0,0.1);border:1px solid rgba(255,215,0,0.3)}
.aval{font-weight:800;font-size:14px;flex-shrink:0;font-family:'Syne',sans-serif;}
.alerta.vencida .aval{color:#ff8080}
.alerta.avencer .aval{color:var(--yellow)}
 
/* Sort buttons */
.sort-btns{display:flex;gap:6px;}
.sort-btn{background:rgba(255,255,255,0.05);color:var(--muted);border:1px solid var(--border);border-radius:8px;padding:5px 12px;font-size:12px;cursor:pointer;font-family:'DM Sans',sans-serif;transition:.2s;}
.sort-btn.active{background:rgba(0,198,255,0.12);color:var(--blue);border-color:rgba(0,198,255,0.3);}
 
/* Configurações */
.config-grid{display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-bottom:20px;}
.config-tag{font-size:10px;font-weight:600;background:rgba(0,198,255,0.1);border:1px solid rgba(0,198,255,0.2);border-radius:20px;padding:3px 10px;color:var(--blue);cursor:pointer;display:flex;align-items:center;gap:5px;transition:.2s;}
.config-tag:hover{background:rgba(0,198,255,0.2);}
.config-tag .rm{color:var(--red);font-weight:800;margin-left:2px;}
.cats-display{display:flex;flex-wrap:wrap;gap:8px;margin-top:8px;}
 
/* Toast */
.toast{position:fixed;bottom:24px;left:50%;transform:translateX(-50%) translateY(80px);background:linear-gradient(135deg,var(--blue),var(--blue2));color:#fff;padding:12px 24px;border-radius:100px;font-weight:700;font-size:13px;transition:transform .3s;z-index:9999;box-shadow:0 8px 30px rgba(0,114,255,0.4);font-family:'DM Sans',sans-serif;}
.toast.show{transform:translateX(-50%) translateY(0);}
 
.empty{color:var(--muted);font-size:13px;padding:20px 0;text-align:center}
.empty-icon{font-size:32px;margin-bottom:8px}
 
/* ─── RESPONSIVE ─── */
@media(max-width:768px){
  header{padding:0 16px;height:60px;}
  .logo-text p{display:none;}
  nav{padding:12px 16px 0}
  .content{padding:16px}
  .two-col{grid-template-columns:1fr}
  .charts-grid{grid-template-columns:1fr}
  .config-grid{grid-template-columns:1fr}
  .cards{grid-template-columns:repeat(2,1fr)}
  .sal-big{font-size:26px}
  .saldo-hero-left .valor{font-size:26px}
  #alertas{padding:12px 16px 0}
  .setup-row{grid-template-columns:1fr}
  .welcome-card{padding:24px}
  .setup-card{padding:24px}
}
@media(max-width:480px){
  .cards{grid-template-columns:1fr}
  .saldo-hero{flex-direction:column;align-items:flex-start;}
  .header-right .badge{display:none;}
}
</style>
</head>
<body>
 
<!-- BG -->
<div class="bg">
  <div class="bg-grid"></div>
  <div class="bg-orb1"></div>
  <div class="bg-orb2"></div>
  <div class="bg-orb3"></div>
</div>
 
<!-- ═══════════ WELCOME SCREEN ═══════════ -->
<div id="welcomeScreen">
  <div class="welcome-wrap">
    <div class="welcome-logo">
      <div class="welcome-logo-icon">💰</div>
      <h1>Controle Financeiro Pro</h1>
      <p>Sua gestão financeira pessoal completa</p>
    </div>
    <div class="welcome-card">
      <div class="wtabs">
        <button class="wtab active" onclick="switchAuth('login')">Entrar</button>
        <button class="wtab" onclick="switchAuth('register')">Criar Conta</button>
      </div>
 
      <!-- LOGIN -->
      <form id="formLogin" onsubmit="doLogin(event)" class="wform active">
        <div id="msgLogin"></div>
        <div class="fgroup-w">
          <label>E-mail</label>
          <div class="inp-wrap"><span class="ico">📧</span>
            <input id="lEmail" class="inp-w" type="email" placeholder="seu@email.com" required/>
          </div>
        </div>
        <div class="fgroup-w">
          <label>Senha</label>
          <div class="inp-wrap"><span class="ico">🔒</span>
            <input id="lSenha" class="inp-w" type="password" placeholder="••••••••" required/>
          </div>
        </div>
        <button type="submit" class="btn-primary">🚀 Entrar na conta</button>
        <div class="wdivider">ou</div>
        <button type="button" class="btn-demo" onclick="entrarDemo()">👀 Entrar como demo</button>
      </form>
 
      <!-- CADASTRO -->
      <form id="formRegister" onsubmit="doRegister(event)" class="wform">
        <div id="msgRegister"></div>
        <div class="fgroup-w">
          <label>Nome completo</label>
          <div class="inp-wrap"><span class="ico">👤</span>
            <input id="rNome" class="inp-w" type="text" placeholder="Seu nome" required/>
          </div>
        </div>
        <div class="fgroup-w">
          <label>E-mail</label>
          <div class="inp-wrap"><span class="ico">📧</span>
            <input id="rEmail" class="inp-w" type="email" placeholder="seu@email.com" required/>
          </div>
        </div>
        <div class="fgroup-w">
          <label>Senha</label>
          <div class="inp-wrap"><span class="ico">🔒</span>
            <input id="rSenha" class="inp-w" type="password" placeholder="Mínimo 6 caracteres" minlength="6" required/>
          </div>
        </div>
        <div class="fgroup-w">
          <label>Confirmar senha</label>
          <div class="inp-wrap"><span class="ico">🔒</span>
            <input id="rSenha2" class="inp-w" type="password" placeholder="Repita a senha" required/>
          </div>
        </div>
        <p class="terms-txt">Ao se cadastrar você concorda com os termos de uso e política de privacidade. Seus dados ficam salvos localmente no seu dispositivo.</p>
        <button type="submit" class="btn-secondary">✨ Criar minha conta</button>
      </form>
    </div>
    <div class="welcome-footer">Controle Financeiro Pro © 2026 — 100% privado, dados locais</div>
  </div>
</div>
 
<!-- ═══════════ SETUP SCREEN ═══════════ -->
<div id="setupScreen">
  <div class="setup-wrap">
    <div class="welcome-logo">
      <div class="welcome-logo-icon">⚙️</div>
      <h1>Configuração Inicial</h1>
      <p>Personalize sua experiência — feito uma vez!</p>
    </div>
    <div class="setup-card">
      <div class="setup-section">
        <div class="setup-section-title">💰 Dados Financeiros</div>
        <div class="setup-row">
          <div class="fgroup-w">
            <label>Salário mensal (R$)</label>
            <input id="setupSalario" class="setup-inp" type="number" step="0.01" min="0" placeholder="Ex: 5000,00"/>
          </div>
          <div class="fgroup-w">
            <label>Meta de economia (R$)</label>
            <input id="setupMeta" class="setup-inp" type="number" step="0.01" min="0" placeholder="Ex: 1000,00"/>
          </div>
        </div>
      </div>
      <div class="setup-section">
        <div class="setup-section-title">🏷️ Categorias de Gastos</div>
        <p style="font-size:12px;color:var(--muted);margin-bottom:12px;">Clique para ativar/desativar. Adicione suas próprias!</p>
        <div class="cat-chips" id="setupCatChips"></div>
        <div class="new-cat-row">
          <input id="newCatInput" class="new-cat-inp" type="text" placeholder="➕ Nova categoria..."/>
          <button class="btn-cat-add" onclick="addNewCat()">Adicionar</button>
        </div>
      </div>
      <button class="btn-primary" onclick="finishSetup()" style="margin-top:8px;">🚀 Começar a usar!</button>
    </div>
  </div>
</div>
 
<!-- ═══════════ APP SCREEN ═══════════ -->
<div id="appScreen">
  <header>
    <div class="logo">
      <div class="logo-icon">💰</div>
      <div class="logo-text">
        <h1>Controle Financeiro Pro</h1>
        <p>Gestão financeira pessoal</p>
      </div>
    </div>
    <div class="header-right">
      <div class="badge" id="headerMes"></div>
      <div class="user-chip" id="userChip"></div>
      <button class="btn-logout" onclick="doLogout()">Sair</button>
    </div>
  </header>
 
  <div id="alertas"></div>
 
  <nav>
    <button class="nav-btn active" onclick="setTab('dashboard')"><span>📊</span>Dashboard</button>
    <button class="nav-btn" onclick="setTab('gastos')"><span>💸</span>Gastos</button>
    <button class="nav-btn" onclick="setTab('renda')"><span>💼</span>Renda</button>
    <button class="nav-btn" onclick="setTab('contas')"><span>📅</span>Contas</button>
    <button class="nav-btn" onclick="setTab('config')"><span>⚙️</span>Config</button>
  </nav>
 
  <div class="content">
 
    <!-- ── DASHBOARD ── -->
    <div id="tab-dashboard" class="tab active">
      <div class="period-row">
        <div style="font-size:13px;color:var(--muted);font-weight:600;">Período de análise</div>
        <div class="period-selector">
          <button class="period-btn" data-p="semana">Semana</button>
          <button class="period-btn active" data-p="mes">Mês</button>
          <button class="period-btn" data-p="ano">Ano</button>
        </div>
      </div>
 
      <div class="saldo-hero" id="saldoHero"></div>
 
      <div class="cards" id="cards"></div>
 
      <div class="meta-box" id="metaBox" style="display:none">
        <div class="meta-title-row">
          <div class="meta-title">🎯 Meta de Economia</div>
          <div class="meta-status" id="metaStatusText"></div>
        </div>
        <div class="bar-track"><div class="bar-fill" id="metaBar" style="width:0%"></div></div>
        <div class="meta-info">
          <span id="metaEcon"></span>
          <span id="metaFalta"></span>
        </div>
      </div>
 
      <div class="charts-grid">
        <div class="chart-card">
          <div class="chart-title">Por Categoria</div>
          <div class="chart-wrap"><canvas id="chartDonut"></canvas></div>
          <div class="cat-list-display" id="catListDisplay"></div>
        </div>
        <div class="chart-card">
          <div class="chart-title">Evolução Mensal</div>
          <div class="chart-wrap"><canvas id="chartBar"></canvas></div>
        </div>
      </div>
 
      <div class="box">
        <div class="box-header">
          <span class="box-title">🕐 Últimos Lançamentos</span>
          <div class="sort-btns">
            <button class="sort-btn active" onclick="setSort('data',this)">Por data</button>
            <button class="sort-btn" onclick="setSort('valor',this)">Por valor</button>
          </div>
        </div>
        <div id="historyList"></div>
      </div>
    </div>
 
    <!-- ── GASTOS ── -->
    <div id="tab-gastos" class="tab">
      <div class="two-col">
        <div class="box">
          <div class="box-header"><span class="box-title" id="gastoFormTit">➕ Registrar Gasto</span></div>
          <form onsubmit="salvarGasto(event)" class="form-section">
            <div class="fgroup"><label>Descrição</label><input id="gDesc" placeholder="Ex: Supermercado..." required/></div>
            <div class="fgroup"><label>Valor (R$)</label><input id="gValor" type="number" step="0.01" min="0.01" placeholder="0,00" required/></div>
            <div class="fgroup"><label>Categoria</label><select id="gCat"></select></div>
            <div class="fgroup"><label>Data</label><input id="gData" type="date" required/></div>
            <div class="divider"></div>
            <button type="submit" class="btn btn-blue" id="btnSalGasto">💸 Registrar</button>
            <button type="button" class="btn btn-ghost" id="btnCancGasto" style="display:none" onclick="cancGasto()">Cancelar</button>
          </form>
        </div>
        <div class="box">
          <div class="box-header">
            <span class="box-title">📋 Histórico de Gastos</span>
            <span id="totalGastosBadge" class="box-badge"></span>
          </div>
          <div id="listaGastos"></div>
        </div>
      </div>
    </div>
 
    <!-- ── RENDA ── -->
    <div id="tab-renda" class="tab">
      <div class="box">
        <div class="box-header"><span class="box-title">💼 Salário Mensal</span></div>
        <div id="salDisplay" class="sal-display">
          <div>
            <div class="sal-label">Salário cadastrado</div>
            <div id="salValor" class="sal-big"></div>
          </div>
          <button class="btn-sal" onclick="abrirSal()">✏️ Editar</button>
        </div>
        <form id="salForm" style="display:none" onsubmit="salvarSalario(event)">
          <div class="sal-form">
            <div>
              <div style="font-size:11px;color:var(--muted);font-weight:600;margin-bottom:6px">VALOR (R$)</div>
              <input id="salInput" type="number" step="0.01" min="0" placeholder="0,00" required/>
            </div>
            <button type="submit" class="btn btn-purple" style="width:auto;padding:12px 22px">💾 Salvar</button>
            <button type="button" class="btn btn-ghost" style="width:auto;padding:12px 18px" onclick="fecharSal()">Cancelar</button>
          </div>
        </form>
      </div>
      <div class="two-col">
        <div class="box">
          <div class="box-header"><span class="box-title" id="rendaFormTit">➕ Novo Ganho Extra</span></div>
          <form onsubmit="salvarRenda(event)" class="form-section">
            <div class="fgroup"><label>Descrição</label><input id="rDesc" placeholder="Ex: Freela, Bônus..." required/></div>
            <div class="fgroup"><label>Valor (R$)</label><input id="rValor" type="number" step="0.01" min="0.01" placeholder="0,00" required/></div>
            <div class="fgroup"><label>Data</label><input id="rData" type="date" required/></div>
            <div class="divider"></div>
            <button type="submit" class="btn btn-green" id="btnSalRenda">✅ Adicionar</button>
            <button type="button" class="btn btn-ghost" id="btnCancRenda" style="display:none" onclick="cancRenda()">Cancelar</button>
          </form>
        </div>
        <div class="box">
          <div class="box-header">
            <span class="box-title">📋 Ganhos Extras</span>
            <span id="totalExtras" class="box-badge"></span>
          </div>
          <div id="listaRendas"></div>
        </div>
      </div>
      <div class="resumo-box">
        <div class="box-title">📊 Resumo do Mês</div>
        <div class="resumo-grid" id="resumoGrid"></div>
      </div>
    </div>
 
    <!-- ── CONTAS ── -->
    <div id="tab-contas" class="tab">
      <div class="two-col">
        <div class="box">
          <div class="box-header"><span class="box-title" id="contaFormTit">➕ Nova Conta</span></div>
          <form onsubmit="salvarConta(event)" class="form-section">
            <div class="fgroup"><label>Descrição</label><input id="cDesc" placeholder="Ex: Aluguel, Energia..." required/></div>
            <div class="fgroup"><label>Valor (R$)</label><input id="cValor" type="number" step="0.01" min="0.01" placeholder="0,00" required/></div>
            <div class="fgroup"><label>Vencimento</label><input id="cVenc" type="date" required/></div>
            <label class="check-row"><input type="checkbox" id="cRec"/> Conta recorrente mensal</label>
            <div class="divider"></div>
            <button type="submit" class="btn btn-blue" id="btnSalConta">📅 Adicionar</button>
            <button type="button" class="btn btn-ghost" id="btnCancConta" style="display:none" onclick="cancConta()">Cancelar</button>
          </form>
        </div>
        <div class="box">
          <div class="box-header">
            <span class="box-title">📋 Contas a Pagar</span>
            <span id="totalContasBadge" class="box-badge"></span>
          </div>
          <div id="listaContas"></div>
        </div>
      </div>
    </div>
 
    <!-- ── CONFIGURAÇÕES ── -->
    <div id="tab-config" class="tab">
      <div class="config-grid">
        <div class="box">
          <div class="box-header"><span class="box-title">💰 Salário & Meta</span></div>
          <div class="form-section">
            <div class="fgroup">
              <label>Salário mensal (R$)</label>
              <input id="cfgSalario" type="number" step="0.01" min="0" placeholder="0,00"/>
            </div>
            <div class="fgroup">
              <label>Meta de economia (R$)</label>
              <input id="cfgMeta" type="number" step="0.01" min="0" placeholder="0,00"/>
            </div>
            <button class="btn btn-blue" onclick="salvarConfig()">💾 Salvar configurações</button>
          </div>
        </div>
        <div class="box">
          <div class="box-header"><span class="box-title">🏷️ Categorias</span></div>
          <p style="font-size:12px;color:var(--muted);margin-bottom:12px;">Clique no ✕ para remover. Adicione novas abaixo.</p>
          <div class="cats-display" id="cfgCatsDisplay"></div>
          <div class="new-cat-row" style="margin-top:14px;">
            <input id="cfgNewCat" class="new-cat-inp" type="text" placeholder="Nova categoria..."/>
            <button class="btn-cat-add" onclick="cfgAddCat()">Adicionar</button>
          </div>
        </div>
      </div>
      <div class="box">
        <div class="box-header"><span class="box-title">🗂️ Dados</span></div>
        <div style="display:flex;gap:12px;flex-wrap:wrap;">
          <button class="btn btn-ghost" style="width:auto;padding:10px 20px;" onclick="exportarDados()">📤 Exportar dados (JSON)</button>
          <button class="btn btn-ghost" style="width:auto;padding:10px 20px;border-color:rgba(255,77,77,0.3);color:#ff8080;" onclick="limparDados()">🗑️ Limpar todos os dados</button>
        </div>
      </div>
    </div>
 
  </div><!-- /content -->
</div><!-- /appScreen -->
 
<div class="toast" id="toast"></div>
 
<script>
// ═══════════════════════ CONSTANTES ═══════════════════════
const DEFAULT_CATS = [
  {e:'🍔',n:'Alimentação'},{e:'🚗',n:'Transporte'},{e:'🏠',n:'Moradia'},
  {e:'❤️',n:'Saúde'},{e:'🎮',n:'Lazer'},{e:'📚',n:'Educação'},
  {e:'👕',n:'Vestuário'},{e:'📱',n:'Telecomunicações'},{e:'🙏',n:'Dízimo'},
  {e:'💳',n:'Cartão de Crédito'},{e:'📦',n:'Outros'}
];
 
const PALETTE = [
  '#00c6ff','#a78bfa','#00e676','#ffd700','#FF6B6B',
  '#4ECDC4','#F5C842','#A8E6CF','#C3A6FF','#FFD3A5','#84C5F4'
];
 
const CATICONS = {};
DEFAULT_CATS.forEach(c => CATICONS[c.n] = c.e);
 
// ═══════════════════════ ESTADO ═══════════════════════
let currentUser = null;
let sortBy = 'data';
let activePeriod = 'mes';
let eGasto = null, eRenda = null, eConta = null;
let donutChart, barChart;
 
// ═══════════════════════ UTIL ═══════════════════════
const fmt = v => 'R$ ' + Number(v).toLocaleString('pt-BR',{minimumFractionDigits:2,maximumFractionDigits:2});
const hoje = () => new Date().toISOString().split('T')[0];
const mesat = () => new Date().toISOString().slice(0,7);
const fmtD = s => new Date(s+'T00:00:00').toLocaleDateString('pt-BR',{day:'2-digit',month:'short',year:'numeric'});
const dias = s => Math.round((new Date(s+'T00:00:00') - new Date(hoje()+'T00:00:00')) / 86400000);
 
function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2600);
}
 
// ═══════════════════════ STORAGE POR USUÁRIO ═══════════════════════
function userKey(email) { return 'fcp_' + email.replace(/[^a-z0-9]/gi,'_'); }
 
function loadData() {
  if (!currentUser) return;
  const raw = localStorage.getItem(userKey(currentUser.email));
  return raw ? JSON.parse(raw) : null;
}
 
function saveData(data) {
  if (!currentUser) return;
  localStorage.setItem(userKey(currentUser.email), JSON.stringify(data));
}
 
function getData() {
  return loadData() || {
    salario: 0,
    meta: 0,
    categorias: DEFAULT_CATS.map(c => c.n),
    gastos: [],
    rendas: [],
    contas: []
  };
}
 
// ═══════════════════════ AUTH ═══════════════════════
function switchAuth(mode) {
  document.querySelectorAll('.wtab').forEach(t => t.classList.remove('active'));
  document.querySelectorAll('.wform').forEach(f => f.classList.remove('active'));
  if (mode === 'login') {
    document.querySelectorAll('.wtab')[0].classList.add('active');
    document.getElementById('formLogin').classList.add('active');
  } else {
    document.querySelectorAll('.wtab')[1].classList.add('active');
    document.getElementById('formRegister').classList.add('active');
  }
}
 
function getUsers() { return JSON.parse(localStorage.getItem('fcp_users') || '[]'); }
function saveUsers(u) { localStorage.setItem('fcp_users', JSON.stringify(u)); }
 
function showMsg(id, txt, type) {
  const el = document.getElementById(id);
  if (!txt) { el.innerHTML = ''; return; }
  el.innerHTML = `<div class="wmsg ${type}">${txt}</div>`;
}
 
function doLogin(e) {
  e.preventDefault();
  const email = document.getElementById('lEmail').value.trim().toLowerCase();
  const senha = document.getElementById('lSenha').value;
  const users = getUsers();
  const user = users.find(u => u.email === email && u.senha === senha);
  if (!user) { showMsg('msgLogin','E-mail ou senha incorretos.','err'); return; }
  loginSuccess(user);
}
 
function doRegister(e) {
  e.preventDefault();
  const nome = document.getElementById('rNome').value.trim();
  const email = document.getElementById('rEmail').value.trim().toLowerCase();
  const s1 = document.getElementById('rSenha').value;
  const s2 = document.getElementById('rSenha2').value;
  if (s1 !== s2) { showMsg('msgRegister','As senhas não coincidem.','err'); return; }
  const users = getUsers();
  if (users.find(u => u.email === email)) { showMsg('msgRegister','E-mail já cadastrado.','err'); return; }
  const user = { nome, email, senha: s1 };
  users.push(user);
  saveUsers(users);
  showMsg('msgRegister','Conta criada! Agora configure sua conta 🎉','ok');
  setTimeout(() => { loginSuccess(user, true); }, 1000);
}
 
function entrarDemo() {
  const users = getUsers();
  let demo = users.find(u => u.email === 'demo@demo.com');
  if (!demo) {
    demo = { nome: 'Usuário Demo', email: 'demo@demo.com', senha: 'demo123' };
    users.push(demo);
    saveUsers(users);
  }
  loginSuccess(demo);
}
 
function loginSuccess(user, isNew = false) {
  currentUser = user;
  localStorage.setItem('fcp_current', JSON.stringify(user));
  document.getElementById('welcomeScreen').style.display = 'none';
 
  const data = getData();
  // se novo usuário ou nunca configurou, vai pra setup
  if (isNew || data.salario === 0) {
    showSetup();
  } else {
    showApp();
  }
}
 
function doLogout() {
  currentUser = null;
  localStorage.removeItem('fcp_current');
  document.getElementById('appScreen').style.display = 'none';
  document.getElementById('setupScreen').style.display = 'none';
  document.getElementById('welcomeScreen').style.display = 'flex';
  document.getElementById('lEmail').value = '';
  document.getElementById('lSenha').value = '';
  showMsg('msgLogin','','');
}
 
// ═══════════════════════ SETUP ═══════════════════════
let setupActiveCats = [];
 
function showSetup() {
  document.getElementById('setupScreen').style.display = 'flex';
  setupActiveCats = [...DEFAULT_CATS.map(c=>c.n)];
  renderSetupChips();
}
 
function renderSetupChips() {
  const wrap = document.getElementById('setupCatChips');
  wrap.innerHTML = '';
  setupActiveCats.forEach((cat, i) => {
    const ico = CATICONS[cat] || '📦';
    const chip = document.createElement('div');
    chip.className = 'cat-chip on';
    chip.textContent = ico + ' ' + cat;
    chip.onclick = () => {
      if (setupActiveCats.includes(cat)) {
        setupActiveCats = setupActiveCats.filter(c => c !== cat);
      } else {
        setupActiveCats.push(cat);
      }
      renderSetupChips();
    };
    wrap.appendChild(chip);
  });
  // also show defaults not selected
  DEFAULT_CATS.forEach(c => {
    if (!setupActiveCats.includes(c.n)) {
      const chip = document.createElement('div');
      chip.className = 'cat-chip';
      chip.textContent = c.e + ' ' + c.n;
      chip.onclick = () => { setupActiveCats.push(c.n); renderSetupChips(); };
      wrap.appendChild(chip);
    }
  });
}
 
function addNewCat() {
  const inp = document.getElementById('newCatInput');
  const val = inp.value.trim();
  if (!val || setupActiveCats.includes(val)) return;
  setupActiveCats.push(val);
  inp.value = '';
  renderSetupChips();
}
 
function finishSetup() {
  const sal = parseFloat(document.getElementById('setupSalario').value) || 0;
  const meta = parseFloat(document.getElementById('setupMeta').value) || 0;
  const data = getData();
  data.salario = sal;
  data.meta = meta;
  data.categorias = setupActiveCats.length ? setupActiveCats : DEFAULT_CATS.map(c=>c.n);
  saveData(data);
  document.getElementById('setupScreen').style.display = 'none';
  showApp();
  showToast('Configuração salva! Bem-vindo 🎉');
}
 
// ═══════════════════════ APP ═══════════════════════
function showApp() {
  const appEl = document.getElementById('appScreen');
  appEl.style.display = 'flex';
  const data = getData();
  // Header
  const d = new Date();
  document.getElementById('headerMes').textContent = d.toLocaleString('pt-BR',{month:'long',year:'numeric'});
  document.getElementById('userChip').innerHTML = `<div class="user-avatar">${currentUser.nome[0].toUpperCase()}</div>${currentUser.nome.split(' ')[0]}`;
  // Default dates
  document.getElementById('gData').value = hoje();
  document.getElementById('rData').value = hoje();
  // Load config
  document.getElementById('cfgSalario').value = data.salario || '';
  document.getElementById('cfgMeta').value = data.meta || '';
  renderCatSelect();
  renderCfgCats();
  render();
  setTab('dashboard');
}
 
function setTab(name) {
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
  document.getElementById('tab-'+name).classList.add('active');
  document.querySelector(`.nav-btn[onclick="setTab('${name}')"]`).classList.add('active');
}
 
function setSort(s, el) {
  sortBy = s;
  document.querySelectorAll('.sort-btn').forEach(b => b.classList.remove('active'));
  if (el) el.classList.add('active');
  render();
}
 
// ═══════════════════════ CATEGORIAS ═══════════════════════
function renderCatSelect() {
  const data = getData();
  const sel = document.getElementById('gCat');
  sel.innerHTML = data.categorias.map(c => {
    const ico = CATICONS[c] || '📦';
    return `<option value="${c}">${ico} ${c}</option>`;
  }).join('');
}
 
function renderCfgCats() {
  const data = getData();
  const wrap = document.getElementById('cfgCatsDisplay');
  wrap.innerHTML = data.categorias.map((c,i) => {
    const ico = CATICONS[c] || '📦';
    return `<div class="config-tag">${ico} ${c} <span class="rm" onclick="removeCat(${i})">✕</span></div>`;
  }).join('');
}
 
function removeCat(i) {
  const data = getData();
  if (data.categorias.length <= 1) { showToast('Deve ter ao menos 1 categoria!'); return; }
  data.categorias.splice(i,1);
  saveData(data);
  renderCatSelect();
  renderCfgCats();
  showToast('Categoria removida!');
}
 
function cfgAddCat() {
  const inp = document.getElementById('cfgNewCat');
  const val = inp.value.trim();
  if (!val) return;
  const data = getData();
  if (data.categorias.includes(val)) { showToast('Categoria já existe!'); return; }
  data.categorias.push(val);
  saveData(data);
  inp.value = '';
  renderCatSelect();
  renderCfgCats();
  showToast('Categoria adicionada! 🏷️');
}
 
// ═══════════════════════ CONFIG ═══════════════════════
function salvarConfig() {
  const data = getData();
  const sal = parseFloat(document.getElementById('cfgSalario').value);
  const meta = parseFloat(document.getElementById('cfgMeta').value);
  if (!isNaN(sal)) data.salario = sal;
  if (!isNaN(meta)) data.meta = meta;
  saveData(data);
  render();
  showToast('Configurações salvas! 💰');
}
 
function exportarDados() {
  const data = getData();
  const blob = new Blob([JSON.stringify(data, null, 2)], {type:'application/json'});
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = `financecontrol_${currentUser.email}_${hoje()}.json`;
  a.click();
  showToast('Dados exportados! 📤');
}
 
function limparDados() {
  if (!confirm('Isso vai apagar TODOS os seus dados financeiros. Tem certeza?')) return;
  localStorage.removeItem(userKey(currentUser.email));
  render();
  showToast('Dados limpos! 🗑️');
}
 
// ═══════════════════════ RENDER PRINCIPAL ═══════════════════════
function render() {
  const data = getData();
  const now = new Date();
  const mes = now.getMonth();
  const ano = now.getFullYear();
 
  // Filtra gastos por período
  const gastosFiltrados = data.gastos.filter(g => {
    const d = new Date(g.data+'T00:00:00');
    if (activePeriod === 'semana') {
      const start = new Date(now); start.setDate(now.getDate()-now.getDay()); start.setHours(0,0,0,0);
      return d >= start;
    }
    if (activePeriod === 'mes') return d.getMonth()===mes && d.getFullYear()===ano;
    if (activePeriod === 'ano') return d.getFullYear()===ano;
    return true;
  });
 
  const rendaMes = data.rendas.filter(r => {
    const d = new Date(r.data+'T00:00:00');
    return d.getMonth()===mes && d.getFullYear()===ano;
  }).reduce((a,b) => a+b.valor, 0);
 
  const totalGastos = gastosFiltrados.reduce((a,b) => a+b.valor, 0);
  const rendaTotal = data.salario + rendaTotal_renda(data);
  const saldo = data.salario + rendaMes - totalGastos;
 
  // Saldo hero
  document.getElementById('saldoHero').innerHTML = `
    <div class="saldo-hero-left">
      <div class="label">Saldo disponível</div>
      <div class="valor" style="color:${saldo>=0?'var(--green)':'var(--red)'}">${fmt(saldo)}</div>
    </div>
    <div class="saldo-hero-right">
      <div class="sh-item"><div class="l">Salário</div><div class="v" style="color:var(--blue)">${fmt(data.salario)}</div></div>
      <div class="sh-item"><div class="l">Extras</div><div class="v" style="color:var(--green)">${fmt(rendaMes)}</div></div>
      <div class="sh-item"><div class="l">Gastos</div><div class="v" style="color:var(--red)">${fmt(totalGastos)}</div></div>
    </div>`;
 
  // Cards
  const pct = (data.salario+rendaMes) > 0 ? ((totalGastos/(data.salario+rendaMes))*100).toFixed(1) : 0;
  document.getElementById('cards').innerHTML = `
    <div class="card"><div class="card-icon">💸</div><div class="card-label">Total gasto</div><div class="card-value" style="color:var(--red)">${fmt(totalGastos)}</div></div>
    <div class="card"><div class="card-icon">💼</div><div class="card-label">Renda total</div><div class="card-value" style="color:var(--blue)">${fmt(data.salario+rendaMes)}</div></div>
    <div class="card"><div class="card-icon">📊</div><div class="card-label">% comprometida</div><div class="card-value" style="color:${pct>80?'var(--red)':pct>50?'var(--yellow)':'var(--green)'}">${pct}%</div></div>
    <div class="card"><div class="card-icon">📋</div><div class="card-label">Lançamentos</div><div class="card-value" style="color:var(--purple)">${gastosFiltrados.length}</div></div>`;
 
  // Meta
  if (data.meta > 0) {
    document.getElementById('metaBox').style.display = 'block';
    const pctMeta = Math.max(0,Math.min(100,(saldo/data.meta)*100));
    document.getElementById('metaBar').style.width = pctMeta+'%';
    document.getElementById('metaEcon').textContent = `Economia: ${fmt(saldo)}`;
    document.getElementById('metaStatusText').textContent = saldo>=data.meta?'✅ Meta atingida!':pctMeta.toFixed(0)+'% da meta';
    document.getElementById('metaFalta').textContent = saldo<data.meta?`Faltam ${fmt(data.meta-saldo)}`:'';
  } else {
    document.getElementById('metaBox').style.display = 'none';
  }
 
  renderCharts(gastosFiltrados, totalGastos, data);
  renderHistory(gastosFiltrados, totalGastos);
  renderGastosList(data);
  renderRendas(data, mes, ano);
  renderContas(data);
  renderSalario(data);
  renderAlertas(data);
}
 
function rendaTotal_renda(data) {
  const now = new Date();
  return data.rendas.filter(r => {
    const d = new Date(r.data+'T00:00:00');
    return d.getMonth()===now.getMonth() && d.getFullYear()===now.getFullYear();
  }).reduce((a,b) => a+b.valor, 0);
}
 
// ═══════════════════════ GRÁFICOS ═══════════════════════
function renderCharts(gastos, total, data) {
  const cats = {};
  gastos.forEach(g => { cats[g.categoria] = (cats[g.categoria]||0)+g.valor; });
  const catLabels = Object.keys(cats);
  const catValues = Object.values(cats);
  const colors = catLabels.map((_,i) => PALETTE[i%PALETTE.length]);
 
  // Donut
  if (donutChart) donutChart.destroy();
  const ctx1 = document.getElementById('chartDonut').getContext('2d');
  if (catLabels.length > 0) {
    donutChart = new Chart(ctx1, {
      type:'doughnut',
      data:{ labels:catLabels, datasets:[{data:catValues,backgroundColor:colors,borderWidth:0,hoverOffset:8}] },
      options:{
        cutout:'68%',
        plugins:{
          legend:{display:false},
          tooltip:{backgroundColor:'#1a1a26',titleColor:'#f0f4ff',bodyColor:'#00c6ff',borderColor:'rgba(0,198,255,0.2)',borderWidth:1,padding:12,
            callbacks:{label:ctx=>` ${fmt(ctx.parsed)} (${total>0?((ctx.parsed/total)*100).toFixed(1):0}%)`}}
        },
        animation:{animateRotate:true,duration:700}
      }
    });
  }
 
  // Cat list
  document.getElementById('catListDisplay').innerHTML = catLabels.map((cat,i) => {
    const pct = total>0?((cats[cat]/total)*100).toFixed(1):0;
    const ico = CATICONS[cat]||'📦';
    return `<div class="cat-item-d">
      <div class="cat-dot-d" style="background:${colors[i]}"></div>
      <div class="cat-info-d">
        <div class="cat-name-d">
          <span>${ico} ${cat}</span>
          <span class="cat-pct-d">${pct}% · ${fmt(cats[cat])}</span>
        </div>
        <div class="cat-bar-track-d"><div class="cat-bar-fill-d" style="width:${pct}%;background:${colors[i]}"></div></div>
      </div></div>`;
  }).join('') || '<div class="empty"><div class="empty-icon">📊</div>Nenhum dado no período</div>';
 
  // Bar chart mensal
  const months = {};
  data.gastos.forEach(g => {
    const d = new Date(g.data+'T00:00:00');
    const key = d.toLocaleString('pt-BR',{month:'short',year:'2-digit'});
    months[key] = (months[key]||0)+g.valor;
  });
  const mLabels = Object.keys(months).slice(-6);
  const mValues = mLabels.map(k => months[k]);
 
  if (barChart) barChart.destroy();
  const ctx2 = document.getElementById('chartBar').getContext('2d');
  const grad = ctx2.createLinearGradient(0,0,0,210);
  grad.addColorStop(0,'rgba(0,198,255,0.8)');
  grad.addColorStop(1,'rgba(0,198,255,0.05)');
  barChart = new Chart(ctx2, {
    type:'bar',
    data:{labels:mLabels,datasets:[{data:mValues,backgroundColor:grad,borderRadius:8,borderSkipped:false}]},
    options:{
      plugins:{legend:{display:false},tooltip:{backgroundColor:'#1a1a26',titleColor:'#f0f4ff',bodyColor:'#00c6ff',borderColor:'rgba(0,198,255,0.2)',borderWidth:1,padding:12,callbacks:{label:ctx=>` ${fmt(ctx.parsed.y)}`}}},
      scales:{
        x:{grid:{display:false},ticks:{color:'rgba(240,244,255,0.4)',font:{size:11}}},
        y:{grid:{color:'rgba(255,255,255,0.04)'},ticks:{color:'rgba(240,244,255,0.4)',font:{size:11},callback:v=>'R$'+v}}
      },
      animation:{duration:700}
    }
  });
}
 
// ═══════════════════════ HISTORY ═══════════════════════
function renderHistory(gastos, total) {
  const sorted = [...gastos].sort((a,b) => {
    if (sortBy==='valor') return b.valor-a.valor;
    return new Date(b.data)-new Date(a.data);
  });
  const el = document.getElementById('historyList');
  if (!sorted.length) {
    el.innerHTML = '<div class="empty"><div class="empty-icon">📋</div>Nenhum lançamento neste período.</div>';
    return;
  }
  el.innerHTML = sorted.map(g => {
    const ico = CATICONS[g.categoria]||'📦';
    const catIdx = [...new Set(gastos.map(x=>x.categoria))].indexOf(g.categoria);
    const color = PALETTE[catIdx%PALETTE.length]||PALETTE[0];
    const pct = total>0?((g.valor/total)*100).toFixed(1):0;
    return `<div class="expense-item">
      <div class="exp-icon" style="background:${color}20">${ico}</div>
      <div class="exp-info">
        <div class="exp-name">${g.descricao}</div>
        <div class="exp-date">${g.categoria} · ${fmtD(g.data)}</div>
      </div>
      <div class="exp-right">
        <div class="exp-value" style="color:${color}">${fmt(g.valor)}</div>
        <div class="exp-pct">${pct}% do total</div>
      </div>
      <button class="btn-del-exp" onclick="delGasto_id(${g.id})" title="Remover">✕</button>
    </div>`;
  }).join('');
}
 
// ═══════════════════════ GASTOS ═══════════════════════
function salvarGasto(e) {
  e.preventDefault();
  const data = getData();
  const o = {
    id: Date.now(),
    descricao: document.getElementById('gDesc').value,
    valor: Number(document.getElementById('gValor').value),
    categoria: document.getElementById('gCat').value,
    data: document.getElementById('gData').value
  };
  eGasto !== null ? data.gastos[eGasto] = {...data.gastos[eGasto],...o} : data.gastos.push(o);
  saveData(data); cancGasto(); render();
  showToast(eGasto!==null?'Gasto atualizado! ✏️':'Gasto registrado! 💸');
  eGasto = null;
}
 
function delGasto(i) {
  if (!confirm('Excluir este gasto?')) return;
  const data = getData(); data.gastos.splice(i,1); saveData(data); render();
  showToast('Removido! 🗑️');
}
 
function delGasto_id(id) {
  const data = getData(); data.gastos = data.gastos.filter(g=>g.id!==id); saveData(data); render();
  showToast('Removido! 🗑️');
}
 
function editGasto(i) {
  eGasto = i;
  const data = getData(); const g = data.gastos[i];
  document.getElementById('gDesc').value = g.descricao;
  document.getElementById('gValor').value = g.valor;
  document.getElementById('gCat').value = g.categoria;
  document.getElementById('gData').value = g.data;
  document.getElementById('gastoFormTit').textContent = '✏️ Editar Gasto';
  document.getElementById('btnSalGasto').textContent = '💾 Salvar';
  document.getElementById('btnCancGasto').style.display = '';
  setTab('gastos');
}
 
function cancGasto() {
  eGasto = null;
  document.getElementById('gDesc').value = '';
  document.getElementById('gValor').value = '';
  document.getElementById('gData').value = hoje();
  document.getElementById('gastoFormTit').textContent = '➕ Registrar Gasto';
  document.getElementById('btnSalGasto').textContent = '💸 Registrar';
  document.getElementById('btnCancGasto').style.display = 'none';
}
 
function renderGastosList(data) {
  const el = document.getElementById('listaGastos');
  const mes = new Date().getMonth(), ano = new Date().getFullYear();
  const lista = [...data.gastos].filter(g => {
    const d = new Date(g.data+'T00:00:00');
    return d.getMonth()===mes && d.getFullYear()===ano;
  }).sort((a,b) => new Date(b.data)-new Date(a.data));
 
  const total = lista.reduce((a,b)=>a+b.valor,0);
  document.getElementById('totalGastosBadge').textContent = fmt(total);
 
  if (!lista.length) { el.innerHTML='<div class="empty"><div class="empty-icon">💸</div>Nenhum gasto este mês</div>'; return; }
  el.innerHTML = lista.map((g,i) => {
    const idx = data.gastos.indexOf(g);
    const ico = CATICONS[g.categoria]||'📦';
    return `<div class="item">
      <div class="i-left">
        <div class="i-desc">${ico} ${g.descricao}</div>
        <div class="i-sub">${g.categoria} · ${fmtD(g.data)}</div>
      </div>
      <div class="i-right">
        <span class="i-val" style="color:var(--red)">${fmt(g.valor)}</span>
        <button class="btn-sm btn-edit-sm" onclick="editGasto(${idx})">✏️</button>
        <button class="btn-sm btn-del-sm" onclick="delGasto(${idx})">🗑️</button>
      </div></div>`;
  }).join('');
}
 
// ═══════════════════════ RENDA ═══════════════════════
function salvarSalario(e) {
  e.preventDefault();
  const data = getData();
  data.salario = Number(document.getElementById('salInput').value);
  saveData(data);
  document.getElementById('cfgSalario').value = data.salario;
  fecharSal(); render();
  showToast('Salário atualizado! 💼');
}
 
function abrirSal() {
  const data = getData();
  document.getElementById('salDisplay').style.display = 'none';
  document.getElementById('salForm').style.display = 'flex';
  document.getElementById('salInput').value = data.salario;
  document.getElementById('salInput').focus();
}
 
function fecharSal() {
  document.getElementById('salDisplay').style.display = 'flex';
  document.getElementById('salForm').style.display = 'none';
}
 
function salvarRenda(e) {
  e.preventDefault();
  const data = getData();
  const o = {
    id: Date.now(),
    descricao: document.getElementById('rDesc').value,
    valor: Number(document.getElementById('rValor').value),
    data: document.getElementById('rData').value
  };
  eRenda !== null ? data.rendas[eRenda] = {...data.rendas[eRenda],...o} : data.rendas.push(o);
  saveData(data); cancRenda(); render();
  showToast(eRenda!==null?'Ganho atualizado! ✏️':'Ganho registrado! ✅');
  eRenda = null;
}
 
function delRenda(i) {
  if (!confirm('Excluir este ganho?')) return;
  const data = getData(); data.rendas.splice(i,1); saveData(data); render();
  showToast('Removido! 🗑️');
}
 
function editRenda(i) {
  eRenda = i;
  const data = getData(); const r = data.rendas[i];
  document.getElementById('rDesc').value = r.descricao;
  document.getElementById('rValor').value = r.valor;
  document.getElementById('rData').value = r.data;
  document.getElementById('rendaFormTit').textContent = '✏️ Editar Ganho';
  document.getElementById('btnSalRenda').textContent = '💾 Salvar';
  document.getElementById('btnCancRenda').style.display = '';
  setTab('renda');
}
 
function cancRenda() {
  eRenda = null;
  document.getElementById('rDesc').value = '';
  document.getElementById('rValor').value = '';
  document.getElementById('rData').value = hoje();
  document.getElementById('rendaFormTit').textContent = '➕ Novo Ganho Extra';
  document.getElementById('btnSalRenda').textContent = '✅ Adicionar';
  document.getElementById('btnCancRenda').style.display = 'none';
}
 
function renderSalario(data) {
  document.getElementById('salValor').textContent = fmt(data.salario);
}
 
function renderRendas(data, mes, ano) {
  const lista = data.rendas.filter(r => {
    const d = new Date(r.data+'T00:00:00');
    return d.getMonth()===mes && d.getFullYear()===ano;
  }).sort((a,b)=>new Date(b.data)-new Date(a.data));
 
  const total = lista.reduce((a,b)=>a+b.valor,0);
  document.getElementById('totalExtras').textContent = fmt(total);
 
  const el = document.getElementById('listaRendas');
  if (!lista.length) { el.innerHTML='<div class="empty"><div class="empty-icon">💼</div>Nenhum ganho extra este mês</div>'; }
  else el.innerHTML = lista.map(r => {
    const i = data.rendas.indexOf(r);
    return `<div class="item">
      <div class="i-left">
        <div class="i-desc">💼 ${r.descricao}</div>
        <div class="i-sub">${fmtD(r.data)}</div>
      </div>
      <div class="i-right">
        <span class="i-val" style="color:var(--green)">${fmt(r.valor)}</span>
        <button class="btn-sm btn-edit-sm" onclick="editRenda(${i})">✏️</button>
        <button class="btn-sm btn-del-sm" onclick="delRenda(${i})">🗑️</button>
      </div></div>`;
  }).join('');
 
  // Resumo
  const totalGastosMes = data.gastos.filter(g=>{const d=new Date(g.data+'T00:00:00');return d.getMonth()===mes&&d.getFullYear()===ano;}).reduce((a,b)=>a+b.valor,0);
  const rendaTotal = data.salario + total;
  const saldo = rendaTotal - totalGastosMes;
  document.getElementById('resumoGrid').innerHTML = `
    <div class="r-item"><div class="rl">Salário</div><div class="rv" style="color:var(--blue)">${fmt(data.salario)}</div></div>
    <div class="r-item"><div class="rl">Extras</div><div class="rv" style="color:var(--green)">${fmt(total)}</div></div>
    <div class="r-item"><div class="rl">Total renda</div><div class="rv" style="color:var(--purple)">${fmt(rendaTotal)}</div></div>
    <div class="r-item"><div class="rl">Gastos mês</div><div class="rv" style="color:var(--red)">${fmt(totalGastosMes)}</div></div>
    <div class="r-item"><div class="rl">Saldo</div><div class="rv" style="color:${saldo>=0?'var(--green)':'var(--red)'}">${fmt(saldo)}</div></div>`;
}
 
// ═══════════════════════ CONTAS ═══════════════════════
function salvarConta(e) {
  e.preventDefault();
  const data = getData();
  const o = {
    id: Date.now(),
    descricao: document.getElementById('cDesc').value,
    valor: Number(document.getElementById('cValor').value),
    vencimento: document.getElementById('cVenc').value,
    recorrente: document.getElementById('cRec').checked,
    paga: eConta!==null ? data.contas[eConta].paga : false
  };
  eConta !== null ? data.contas[eConta] = {...data.contas[eConta],...o} : data.contas.push(o);
  saveData(data); cancConta(); render();
  showToast(eConta!==null?'Conta atualizada! ✏️':'Conta adicionada! 📅');
  eConta = null;
}
 
function delConta(i) {
  if (!confirm('Excluir esta conta?')) return;
  const data = getData(); data.contas.splice(i,1); saveData(data); render();
  showToast('Conta removida! 🗑️');
}
 
function editConta(i) {
  eConta = i;
  const data = getData(); const c = data.contas[i];
  document.getElementById('cDesc').value = c.descricao;
  document.getElementById('cValor').value = c.valor;
  document.getElementById('cVenc').value = c.vencimento;
  document.getElementById('cRec').checked = c.recorrente;
  document.getElementById('contaFormTit').textContent = '✏️ Editar Conta';
  document.getElementById('btnSalConta').textContent = '💾 Salvar';
  document.getElementById('btnCancConta').style.display = '';
  setTab('contas');
}
 
function cancConta() {
  eConta = null;
  document.getElementById('cDesc').value = '';
  document.getElementById('cValor').value = '';
  document.getElementById('cVenc').value = '';
  document.getElementById('cRec').checked = false;
  document.getElementById('contaFormTit').textContent = '➕ Nova Conta';
  document.getElementById('btnSalConta').textContent = '📅 Adicionar';
  document.getElementById('btnCancConta').style.display = 'none';
}
 
function togglePaga(i) {
  const data = getData(); data.contas[i].paga = !data.contas[i].paga; saveData(data); render();
}
 
function renderContas(data) {
  const el = document.getElementById('listaContas');
  const lista = [...data.contas].map((c,i)=>({...c,_i:i})).sort((a,b)=>a.vencimento>b.vencimento?1:-1);
  const pendentes = lista.filter(c=>!c.paga).reduce((a,b)=>a+b.valor,0);
  document.getElementById('totalContasBadge').textContent = `Pendente: ${fmt(pendentes)}`;
 
  if (!lista.length) { el.innerHTML='<div class="empty"><div class="empty-icon">📅</div>Nenhuma conta cadastrada</div>'; return; }
  el.innerHTML = lista.map(c => {
    const i = c._i, dv = dias(c.vencimento);
    let sc='var(--muted)', st='';
    if (c.paga) { sc='var(--green)'; st='✅ Paga'; }
    else if (dv<0) { sc='var(--red)'; st=`🔴 Vencida há ${Math.abs(dv)}d`; }
    else if (dv===0) { sc='var(--yellow)'; st='⚠️ Vence HOJE!'; }
    else if (dv<=7) { sc='var(--yellow)'; st=`⚠️ Vence em ${dv}d`; }
    else { st=`📅 em ${dv} dias`; }
    return `<div class="item" style="opacity:${c.paga?.5:1}">
      <div class="i-left">
        <div class="i-desc" style="text-decoration:${c.paga?'line-through':'none'}">${c.descricao}${c.recorrente?' <span style="font-size:10px">🔁</span>':''}</div>
        <div class="i-sub">Vence: ${fmtD(c.vencimento)}</div>
        <div class="i-status" style="color:${sc}">${st}</div>
      </div>
      <div class="i-right">
        <span class="i-val" style="color:${c.paga?'var(--green)':'var(--yellow)'}">${fmt(c.valor)}</span>
        <button class="btn-sm btn-paga ${c.paga?'on':''}" onclick="togglePaga(${i})">${c.paga?'✅':'○'}</button>
        <button class="btn-sm btn-edit-sm" onclick="editConta(${i})">✏️</button>
        <button class="btn-sm btn-del-sm" onclick="delConta(${i})">🗑️</button>
      </div></div>`;
  }).join('');
}
 
// ═══════════════════════ ALERTAS ═══════════════════════
function renderAlertas(data) {
  const el = document.getElementById('alertas');
  const alertas = data.contas.filter(c => !c.paga).map(c => {
    const dv = dias(c.vencimento);
    if (dv < 0) return {c, tipo:'vencida', dv};
    if (dv <= 3) return {c, tipo:'avencer', dv};
    return null;
  }).filter(Boolean);
 
  el.innerHTML = alertas.map(a => `
    <div class="alerta ${a.tipo}">
      <span>${a.tipo==='vencida'?'🔴':'⚠️'} ${a.c.descricao}</span>
      <span class="aval">${fmt(a.c.valor)}</span>
      <span style="font-size:12px;color:var(--muted)">${a.tipo==='vencida'?`Vencida há ${Math.abs(a.dv)} dia(s)`:`Vence em ${a.dv} dia(s)`}</span>
    </div>`).join('');
}
 
// ═══════════════════════ PERIOD SELECTOR ═══════════════════════
document.querySelectorAll('.period-btn').forEach(btn => {
  btn.addEventListener('click', () => {
    document.querySelectorAll('.period-btn').forEach(b=>b.classList.remove('active'));
    btn.classList.add('active');
    activePeriod = btn.dataset.p;
    render();
  });
});
 
// ═══════════════════════ INIT ═══════════════════════
const saved = localStorage.getItem('fcp_current');
if (saved) {
  currentUser = JSON.parse(saved);
  loginSuccess(currentUser);
}
</script>
</body>
</html>
