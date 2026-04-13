<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no"/>
<title>VOIDFORM</title>
<link href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@400;500;600;700&family=Bebas+Neue&family=Orbitron:wght@700;900&display=swap" rel="stylesheet"/>
<style>
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
html{height:100%}
body{height:100%;background:#07070a;color:#f0f0f0;font-family:'Rajdhani',sans-serif;overflow:hidden}
:root{--bg:#07070a;--s1:#0d0d12;--s2:#12121a;--b:rgba(255,255,255,0.07);--mu:rgba(255,255,255,0.35);--di:rgba(255,255,255,0.08);--neon:#8b5cf6;--neon2:#6d28d9;--red:#ef4444;--ora:#f97316;--blu:#06b6d4;--grn:#22c55e}

/* MINIMAL ANIMATIONS */
@keyframes fadeUp{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:translateY(0)}}
@keyframes fadeIn{from{opacity:0}to{opacity:1}}
@keyframes spin{to{transform:rotate(360deg)}}
@keyframes loadBar{from{width:0}to{width:100%}}
@keyframes dot{0%,100%{opacity:.2;transform:scale(.75)}50%{opacity:1;transform:scale(1)}}

/* SCROLLBAR */
::-webkit-scrollbar{width:2px}
::-webkit-scrollbar-thumb{background:var(--neon);opacity:.3;border-radius:1px}

/* SHELL */
#app{position:fixed;inset:0;overflow:hidden}
.view{position:absolute;inset:0;display:flex;flex-direction:column;opacity:0;pointer-events:none;transition:opacity .3s ease}
.view.active{opacity:1;pointer-events:all}
.scroll{flex:1;overflow-y:auto;-webkit-overflow-scrolling:touch}
.inner{padding:28px 20px 40px;max-width:440px;margin:0 auto}

/* TOAST */
#toast{position:fixed;top:20px;left:50%;transform:translateX(-50%) translateY(-50px);background:#111118;border:1px solid rgba(139,92,246,.3);border-radius:10px;padding:10px 20px;font-size:13px;font-weight:600;z-index:9999;opacity:0;transition:all .28s;pointer-events:none;white-space:nowrap;max-width:90vw;text-align:center}
#toast.on{transform:translateX(-50%) translateY(0);opacity:1}

/* TOPBAR */
.topbar{padding:14px 20px;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid var(--b);flex-shrink:0;background:rgba(7,7,10,.94)}
.brand{font-family:'Orbitron',monospace;font-size:13px;font-weight:900;letter-spacing:5px;color:var(--neon)}
.steps{display:flex;gap:4px}
.step{height:2px;border-radius:1px;background:var(--di);transition:background .3s}
.step.on{background:var(--neon)}

/* TYPE */
.ey{font-size:10px;letter-spacing:3.5px;font-weight:700;color:rgba(139,92,246,.65);margin-bottom:8px}
.H1{font-family:'Bebas Neue',sans-serif;font-size:clamp(36px,9vw,48px);line-height:.95;letter-spacing:2px;margin-bottom:8px}
.H1 em{color:var(--neon);font-style:normal}
.sub{font-size:14px;color:var(--mu);line-height:1.65;margin-bottom:24px}

/* INPUTS */
.field{margin-bottom:14px}
.fl{font-size:10px;letter-spacing:2.5px;font-weight:700;color:var(--mu);margin-bottom:7px;display:block}
.inp{width:100%;background:rgba(255,255,255,.035);border:1px solid var(--b);color:#f0f0f0;padding:14px 16px;border-radius:10px;font-size:16px;font-weight:500;font-family:'Rajdhani',sans-serif;outline:none;transition:border-color .2s;-webkit-appearance:none;appearance:none}
.inp:focus{border-color:rgba(139,92,246,.45)}
.inp::placeholder{color:rgba(255,255,255,.15)}
.iw{position:relative}
.iu{position:absolute;right:14px;top:50%;transform:translateY(-50%);color:var(--mu);font-size:12px;font-weight:700;pointer-events:none}
.ie{position:absolute;right:12px;top:50%;transform:translateY(-50%);background:none;border:none;color:var(--mu);cursor:pointer;font-size:16px;padding:4px;line-height:1}
.err{font-size:12px;color:var(--red);margin-top:-6px;margin-bottom:10px;padding-left:2px;display:none;animation:fadeIn .2s}

/* BUTTONS */
.btn{display:flex;align-items:center;justify-content:center;gap:8px;border:none;cursor:pointer;font-family:'Rajdhani',sans-serif;font-weight:700;letter-spacing:2.5px;font-size:14px;transition:opacity .15s,transform .12s;border-radius:10px}
.btn:active{transform:scale(.96)}
.btn-p{width:100%;padding:15px;background:var(--neon);color:#fff}
.btn-p:disabled{background:var(--di);color:rgba(255,255,255,.2);cursor:not-allowed;transform:none}
.btn-p:not(:disabled):hover{opacity:.85}
.btn-g{padding:13px 18px;background:rgba(255,255,255,.04);border:1px solid var(--b);color:var(--mu)}
.btn-g:hover{border-color:rgba(255,255,255,.2)}
.btn-soc{width:100%;padding:13px;background:rgba(255,255,255,.04);border:1px solid var(--b);color:#f0f0f0;display:flex;align-items:center;justify-content:center;gap:10px;border-radius:10px;cursor:pointer;font-family:'Rajdhani',sans-serif;font-weight:600;font-size:14px;letter-spacing:.5px;transition:border-color .2s;margin-bottom:9px}
.btn-soc:hover{border-color:rgba(139,92,246,.4)}
.brow{display:flex;gap:9px;margin-top:20px}
.brow .btn-p{flex:1}

/* DIVIDER */
.div{display:flex;align-items:center;gap:12px;margin:14px 0;color:var(--mu);font-size:10px;font-weight:700;letter-spacing:2px}
.div::before,.div::after{content:'';flex:1;height:1px;background:var(--b)}

/* OPTS */
.og{display:grid;gap:7px;margin-bottom:16px}
.g2{grid-template-columns:1fr 1fr}
.g3{grid-template-columns:1fr 1fr 1fr}
.opt{border:1px solid var(--b);border-radius:10px;background:rgba(255,255,255,.025);text-align:center;cursor:pointer;transition:border-color .2s,background .2s,color .2s;font-weight:700;font-size:13px;color:var(--mu);padding:13px 6px;user-select:none}
.opt .oe{font-size:20px;display:block;margin-bottom:4px}
.opt .os{font-size:10px;color:rgba(255,255,255,.25);margin-top:2px;font-weight:500}
.opt.sel{border-color:var(--neon);color:var(--neon);background:rgba(139,92,246,.07)}

/* TOGGLE */
.togrow{display:flex;align-items:center;justify-content:space-between;background:rgba(255,255,255,.025);border:1px solid var(--b);border-radius:10px;padding:14px 15px;cursor:pointer;margin-bottom:14px}
.togtrack{width:44px;height:24px;border-radius:12px;background:var(--di);position:relative;transition:background .22s;flex-shrink:0}
.togtrack.on{background:var(--neon)}
.togthumb{position:absolute;top:3px;left:3px;width:18px;height:18px;border-radius:50%;background:#fff;transition:left .22s}
.togtrack.on .togthumb{left:23px}

/* ── SPLASH ── */
#splash{background:#000;align-items:center;justify-content:center;z-index:100}
.sp-bg{position:absolute;inset:0;background:radial-gradient(ellipse at 50% 55%,rgba(139,92,246,.1) 0%,transparent 65%)}
.sp-grid{position:absolute;inset:0;background-image:linear-gradient(rgba(139,92,246,.03) 1px,transparent 1px),linear-gradient(90deg,rgba(139,92,246,.03) 1px,transparent 1px);background-size:44px 44px}
.sp-wrap{text-align:center;z-index:2;padding:24px}
.sp-logo{font-family:'Bebas Neue',sans-serif;font-size:clamp(54px,16vw,90px);letter-spacing:10px;line-height:1;color:#fff}
.sp-logo span{color:var(--neon)}
.sp-q{font-size:14px;color:rgba(255,255,255,.32);letter-spacing:1px;margin-top:18px;line-height:2;font-weight:500}
.sp-q b{color:rgba(255,255,255,.62);font-weight:600}
.sp-bar-wrap{width:100px;height:1px;background:rgba(255,255,255,.07);margin:30px auto 0;border-radius:1px;overflow:hidden}
.sp-bar{height:100%;background:var(--neon);width:0;animation:loadBar 2.3s cubic-bezier(.4,0,.2,1) forwards}

/* ── AUTH ── */
.ab{font-family:'Bebas Neue',sans-serif;font-size:26px;letter-spacing:8px;color:var(--neon);margin-bottom:4px}
.at{font-size:10px;letter-spacing:4px;color:rgba(255,255,255,.2);margin-bottom:26px;font-weight:600}
.asw{text-align:center;font-size:14px;color:var(--mu);margin-top:14px}
.asw a{color:var(--neon);font-weight:700;cursor:pointer}

/* ── CHAR LIST ── */
.clist{display:flex;flex-direction:column;gap:9px;margin-bottom:22px}
.ccard{border:1px solid var(--b);border-radius:12px;background:rgba(255,255,255,.025);padding:15px;cursor:pointer;display:flex;align-items:center;gap:14px;transition:border-color .22s,background .22s;animation:fadeUp .35s both;position:relative;overflow:hidden}
.ccard::before{content:'';position:absolute;left:0;top:0;bottom:0;width:2px;background:var(--cc,var(--neon));opacity:0;transition:opacity .22s}
.ccard.sel{background:rgba(139,92,246,.05)}
.ccard.sel::before{opacity:1}
.cem{font-size:34px;flex-shrink:0;transition:filter .22s}
.ccard.sel .cem{filter:drop-shadow(0 0 8px var(--cc,var(--neon)))}
.cbody{flex:1;min-width:0}
.cnm{font-family:'Bebas Neue',sans-serif;font-size:20px;letter-spacing:1.5px;line-height:1;transition:color .22s}
.ccard.sel .cnm{color:var(--cc,var(--neon))}
.csrc{font-size:10px;color:rgba(255,255,255,.28);letter-spacing:.5px;margin-top:2px}
.cdesc{font-size:11px;color:rgba(255,255,255,.38);margin-top:6px;line-height:1.45}
.ctag{display:inline-block;font-size:9px;font-weight:700;letter-spacing:1px;padding:2px 7px;border-radius:4px;margin-top:6px}
.ctick{width:20px;height:20px;border-radius:50%;border:1px solid var(--b);display:flex;align-items:center;justify-content:center;font-size:10px;flex-shrink:0;transition:all .22s;color:transparent;font-weight:700}

/* ── CONFIRM ── */
.cfcard{border-radius:12px;padding:18px;margin-bottom:20px;animation:fadeIn .3s}
.cfhead{display:flex;align-items:center;gap:13px;margin-bottom:14px;padding-bottom:14px;border-bottom:1px solid var(--b)}
.cfgrid{display:grid;grid-template-columns:1fr 1fr;gap:6px}
.cfcell{background:rgba(0,0,0,.4);border-radius:8px;padding:10px 12px}
.cfl{font-size:9px;color:rgba(255,255,255,.25);letter-spacing:2px;margin-bottom:3px;font-weight:700}
.cfv{font-size:13px;font-weight:700}

/* ── DASHBOARD ── */
#dashboard{background:var(--bg)}
.dhead{flex-shrink:0}
.dtop{display:flex;align-items:center;justify-content:space-between;padding:13px 18px}
.dbrand{font-family:'Orbitron',monospace;font-size:13px;font-weight:900;letter-spacing:4px;color:var(--neon)}
.schip{display:flex;align-items:center;gap:5px;background:rgba(249,115,22,.1);border:1px solid rgba(249,115,22,.25);border-radius:16px;padding:5px 11px}
.snum{font-family:'Orbitron',monospace;font-size:14px;font-weight:700;color:var(--ora)}
.slbl{font-size:9px;color:rgba(255,255,255,.3);letter-spacing:1.5px}

/* Hero */
.hero{display:flex;align-items:flex-start;gap:13px;padding:12px 18px 8px}
.hav{width:54px;height:54px;border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:26px;flex-shrink:0}
.hnm{font-family:'Bebas Neue',sans-serif;font-size:21px;letter-spacing:2px;line-height:1}
.htr{font-size:11px;color:var(--mu);margin-top:3px;line-height:1.4}
.xpblock{margin-top:9px;flex:1}
.xprow{display:flex;justify-content:space-between;margin-bottom:4px}
.xplvl{font-family:'Orbitron',monospace;font-size:10px;font-weight:700;letter-spacing:1px}
.xppts{font-size:10px;color:var(--mu)}
.xptrack{height:3px;background:rgba(255,255,255,.07);border-radius:2px;overflow:hidden}
.xpbar{height:100%;border-radius:2px;transition:width 1s cubic-bezier(.4,0,.2,1)}
.xpnxt{font-size:9px;color:rgba(255,255,255,.18);margin-top:4px}

/* Stats */
.sstrip{display:grid;grid-template-columns:repeat(4,1fr);gap:6px;padding:8px 18px 10px}
.sbox{background:rgba(255,255,255,.03);border:1px solid rgba(255,255,255,.06);border-radius:8px;padding:10px 4px;text-align:center}
.sv{font-family:'Orbitron',monospace;font-size:15px;font-weight:700;line-height:1}
.su2{font-size:8px;font-weight:400}
.sl{font-size:8px;color:var(--mu);letter-spacing:.8px;margin-top:3px}

/* Tabs */
.tbar{display:flex;border-top:1px solid var(--b);overflow-x:auto;-webkit-overflow-scrolling:touch;scrollbar-width:none}
.tbar::-webkit-scrollbar{display:none}
.tb{flex-shrink:0;flex:1;min-width:50px;background:none;border:none;border-bottom:2px solid transparent;color:rgba(255,255,255,.28);font-size:9px;font-weight:700;letter-spacing:.8px;cursor:pointer;padding:10px 3px;transition:color .2s,border-color .2s;display:flex;flex-direction:column;align-items:center;gap:3px;font-family:'Rajdhani',sans-serif}
.tb .ti{font-size:16px;line-height:1}
.tb.act{color:var(--neon);border-bottom-color:var(--neon)}

/* Panels */
.panels{flex:1;overflow:hidden;position:relative}
.panel{position:absolute;inset:0;overflow-y:auto;-webkit-overflow-scrolling:touch;opacity:0;pointer-events:none;transition:opacity .2s;padding-bottom:80px}
.panel.act{opacity:1;pointer-events:all}
.pi{padding:16px 18px;max-width:440px;margin:0 auto}
.slbl{font-size:9px;color:var(--mu);letter-spacing:2.5px;font-weight:700;margin-bottom:12px}

/* ── WORKOUT ── */
.vmsg{background:rgba(139,92,246,.07);border:1px solid rgba(139,92,246,.2);border-radius:10px;padding:14px;margin-bottom:16px}
.vml{font-size:9px;color:var(--neon);letter-spacing:2.5px;font-weight:700;margin-bottom:6px}
.vmt{font-size:14px;color:rgba(255,255,255,.8);line-height:1.7}
.excard{background:rgba(255,255,255,.025);border:1px solid var(--b);border-radius:10px;padding:13px 14px;margin-bottom:7px;display:flex;align-items:center;gap:12px;position:relative;overflow:hidden}
.excard::before{content:'';position:absolute;left:0;top:0;bottom:0;width:2px;background:var(--neon);opacity:.55}
.exn{font-family:'Orbitron',monospace;font-size:11px;font-weight:700;color:var(--neon);width:22px;text-align:center;flex-shrink:0}
.exi{flex:1}
.exname{font-size:15px;font-weight:700;letter-spacing:.3px}
.extip{font-size:11px;color:var(--mu);margin-top:2px}
.exr{text-align:right;flex-shrink:0}
.exrep{font-size:14px;font-weight:700;font-family:'Orbitron',monospace}
.exrest{font-size:9px;color:var(--mu);margin-top:2px;letter-spacing:1px}
.cbox{background:rgba(239,68,68,.05);border:1px solid rgba(239,68,68,.18);border-radius:10px;padding:14px;margin-top:8px}
.cbl{font-size:9px;color:var(--red);letter-spacing:2px;font-weight:700;margin-bottom:6px}
.cbt{font-size:13px;color:rgba(255,255,255,.68);line-height:1.7}

/* ── DIET ── */
.mcard{background:rgba(255,255,255,.025);border:1px solid var(--b);border-radius:10px;padding:14px;margin-bottom:8px}
.mhead{display:flex;align-items:center;gap:8px;margin-bottom:8px}
.mico{font-size:18px;line-height:1}
.mlbl{font-size:9px;color:var(--mu);letter-spacing:2px;font-weight:700}
.mtxt{font-size:14px;color:rgba(255,255,255,.8);line-height:1.6}
.sucard{background:rgba(255,255,255,.025);border:1px solid var(--b);border-radius:10px;padding:12px 14px;margin-bottom:7px;display:flex;justify-content:space-between;align-items:center}
.sunm{font-size:15px;font-weight:700}
.sutm{font-size:11px;color:var(--mu);margin-top:2px}
.sunt{font-size:10px;color:rgba(255,255,255,.25);margin-top:2px}
.sudose{font-family:'Orbitron',monospace;font-size:13px;font-weight:700}

/* ── PROGRESS ── */
.dgrid{display:grid;grid-template-columns:repeat(7,1fr);gap:5px;margin-bottom:20px}
.dcell{aspect-ratio:1;border-radius:6px;display:flex;align-items:center;justify-content:center;font-size:9px;font-weight:700;font-family:'Orbitron',monospace}
.dcell.done{background:linear-gradient(135deg,var(--neon2),var(--neon));color:#fff}
.dcell.today{background:rgba(255,255,255,.06);border:1.5px solid var(--neon);color:var(--neon)}
.dcell.future{background:rgba(255,255,255,.025);color:rgba(255,255,255,.15)}
.logcard{background:rgba(255,255,255,.025);border:1px solid var(--b);border-radius:10px;padding:12px 14px;margin-bottom:7px;display:flex;align-items:center;justify-content:space-between}
.lday{font-size:13px;font-weight:700}
.lstats{display:flex;gap:14px}
.ls{text-align:center}
.lsv{font-family:'Orbitron',monospace;font-size:15px;font-weight:700}
.lsk{font-size:8px;color:var(--mu);letter-spacing:1px;margin-top:2px}
.mkbtn{width:100%;padding:15px;border:none;border-radius:10px;font-family:'Rajdhani',sans-serif;font-weight:700;font-size:14px;letter-spacing:2.5px;cursor:pointer;margin-top:10px;background:var(--neon);color:#fff;transition:opacity .15s}
.mkbtn:active{opacity:.8}
.empty{text-align:center;padding:28px;color:var(--mu)}
.empty .ei{font-size:32px;display:block;margin-bottom:10px}
.empty p{font-size:14px;line-height:1.7}

/* ── WEEK ── */
.wcard{background:rgba(255,255,255,.025);border:1px solid var(--b);border-radius:10px;padding:13px 14px;margin-bottom:7px;display:flex;align-items:center;gap:12px}
.wday{font-family:'Orbitron',monospace;font-size:10px;font-weight:700;width:30px;flex-shrink:0;color:var(--mu)}
.wfoc{flex:1;font-size:14px;font-weight:600}
.wico{font-size:16px}
.phi{border-radius:12px;padding:16px;margin-top:14px}

/* ── CHAT ── */
.chatwrap{display:flex;flex-direction:column;height:100%;overflow:hidden}
.chatmsgs{flex:1;overflow-y:auto;padding:14px 16px;display:flex;flex-direction:column;gap:10px;-webkit-overflow-scrolling:touch}
.cm{max-width:84%;animation:fadeUp .25s}
.cm.ai{align-self:flex-start}
.cm.user{align-self:flex-end}
.cmwho{font-size:9px;letter-spacing:2px;font-weight:700;color:var(--mu);margin-bottom:4px}
.cmbubble{padding:11px 13px;border-radius:10px;font-size:14px;line-height:1.6}
.cm.ai .cmbubble{background:rgba(139,92,246,.1);border:1px solid rgba(139,92,246,.2);border-radius:4px 10px 10px 10px}
.cm.user .cmbubble{background:rgba(255,255,255,.06);border:1px solid var(--b);border-radius:10px 10px 4px 10px}
.chatfoot{padding:10px 14px 18px;border-top:1px solid var(--b);display:flex;gap:8px;flex-shrink:0}
.chatinp{flex:1;background:rgba(255,255,255,.04);border:1px solid var(--b);color:#f0f0f0;padding:11px 14px;border-radius:10px;font-size:15px;font-family:'Rajdhani',sans-serif;outline:none;transition:border-color .2s}
.chatinp:focus{border-color:rgba(139,92,246,.4)}
.chatinp::placeholder{color:rgba(255,255,255,.18)}
.chatsend{background:var(--neon);border:none;border-radius:10px;width:42px;height:42px;display:flex;align-items:center;justify-content:center;cursor:pointer;font-size:18px;flex-shrink:0;transition:opacity .15s;color:#fff}
.chatsend:active{opacity:.75}
.dots span{width:6px;height:6px;border-radius:50%;background:var(--neon);display:inline-block;margin:0 2px;animation:dot 1s infinite}
.dots span:nth-child(2){animation-delay:.18s}
.dots span:nth-child(3){animation-delay:.36s}

/* ── LOOKMAX ── */
.lmcard{background:rgba(255,255,255,.025);border:1px solid var(--b);border-radius:10px;padding:14px;margin-bottom:8px}
.lmhead{display:flex;align-items:center;gap:9px;margin-bottom:10px}
.lmico{font-size:20px}
.lmtitle{font-family:'Bebas Neue',sans-serif;font-size:18px;letter-spacing:1.5px}
.lmtip{font-size:13px;color:rgba(255,255,255,.65);line-height:1.5;padding:8px 10px;background:rgba(255,255,255,.03);border-radius:7px;border-left:2px solid var(--neon);margin-bottom:6px}

/* ── COMMUNITY ── */
.lbcard{background:rgba(255,255,255,.025);border:1px solid var(--b);border-radius:10px;padding:12px 14px;margin-bottom:7px;display:flex;align-items:center;gap:12px}
.lbrank{font-family:'Orbitron',monospace;font-size:13px;font-weight:700;width:22px;flex-shrink:0;text-align:center}
.lbav{width:36px;height:36px;border-radius:8px;display:flex;align-items:center;justify-content:center;font-size:18px;flex-shrink:0;background:rgba(139,92,246,.12)}
.lbinfo{flex:1}
.lbnm{font-size:15px;font-weight:700}
.lbsub{font-size:10px;color:var(--mu);margin-top:2px}
.lbxp{font-family:'Orbitron',monospace;font-size:13px;font-weight:700;color:var(--neon)}
.feedcard{background:rgba(255,255,255,.025);border:1px solid var(--b);border-radius:10px;padding:14px;margin-bottom:8px}
.feedhead{display:flex;align-items:center;gap:10px;margin-bottom:10px}
.feedav{width:32px;height:32px;border-radius:7px;background:rgba(139,92,246,.14);display:flex;align-items:center;justify-content:center;font-size:16px;flex-shrink:0}
.feednm{font-size:14px;font-weight:700}
.feedtime{font-size:10px;color:var(--mu)}
.feedtxt{font-size:14px;color:rgba(255,255,255,.75);line-height:1.65;margin-bottom:10px}
.feedacts{display:flex;gap:10px}
.fact{background:none;border:none;font-family:'Rajdhani',sans-serif;font-size:12px;font-weight:700;color:var(--mu);cursor:pointer;letter-spacing:.5px;display:flex;align-items:center;gap:4px;padding:4px 0;transition:color .2s}
.fact:hover{color:var(--neon)}

/* ── BOTTOM NAV ── */
.bnav{position:fixed;bottom:0;left:0;right:0;background:rgba(7,7,10,.97);border-top:1px solid var(--b);display:none;z-index:50;padding:8px 0 max(14px,env(safe-area-inset-bottom,14px))}
.bnav.show{display:flex;justify-content:space-around}
.nb{background:none;border:none;cursor:pointer;display:flex;flex-direction:column;align-items:center;gap:2px;padding:2px 10px;font-family:'Rajdhani',sans-serif}
.nb .ni{font-size:18px;line-height:1;transition:filter .2s}
.nb:not(.act) .ni{filter:grayscale(1) opacity(.28)}
.nb .nl{font-size:8px;font-weight:700;letter-spacing:1.5px;color:var(--mu);transition:color .2s}
.nb.act .nl{color:var(--neon)}

/* LOADER */
.spin{width:20px;height:20px;border:2px solid rgba(255,255,255,.15);border-top-color:#fff;border-radius:50%;animation:spin .7s linear infinite;display:inline-block;vertical-align:middle}
</style>
</head>
<body>
<div id="app">
<div id="toast"></div>

<!-- SPLASH -->
<div class="view active" id="v-splash">
  <div class="sp-bg"></div><div class="sp-grid"></div>
  <div class="sp-wrap">
    <div class="sp-logo"><span>VOID</span>FORM</div>
    <div class="sp-q"><b>"You are not weak.</b><br>You are unfinished."</div>
    <div class="sp-bar-wrap"><div class="sp-bar"></div></div>
  </div>
</div>

<!-- LOGIN -->
<div class="view" id="v-login">
  <div class="scroll"><div class="inner" style="padding-top:36px">
    <div class="ab">VOIDFORM</div>
    <div class="at">DISCIPLINE · PAIN · EVOLUTION</div>
    <div class="ey">RETURN TO THE VOID</div>
    <div class="H1">SIGN <em>IN</em></div>
    <div class="sub">Continue your transformation. No excuses.</div>
    <button class="btn-soc" id="btn-gl"><span>🅖</span> Continue with Google</button>
    <button class="btn-soc" id="btn-al"><span>🍎</span> Continue with Apple</button>
    <div class="div">OR</div>
    <div class="field"><label class="fl">EMAIL</label><input class="inp" type="email" id="l-em" placeholder="your@email.com" autocomplete="email"/></div>
    <div class="field"><label class="fl">PASSWORD</label>
      <div class="iw"><input class="inp" type="password" id="l-pw" placeholder="Your password" style="padding-right:44px" autocomplete="current-password"/>
      <button class="ie" id="l-eye">👁</button></div>
    </div>
    <div class="err" id="l-err"></div>
    <button class="btn btn-p" id="btn-login" style="margin-top:4px">ENTER VOID →</button>
    <div class="asw">New here? <a id="go-signup">Begin your evolution</a></div>
    <div class="asw" style="margin-top:8px"><a id="go-forgot">Forgot password?</a></div>
  </div></div>
</div>

<!-- SIGNUP -->
<div class="view" id="v-signup">
  <div class="scroll"><div class="inner" style="padding-top:36px">
    <div class="ab">VOIDFORM</div>
    <div class="at">DISCIPLINE · PAIN · EVOLUTION</div>
    <div class="ey">BEGIN YOUR EVOLUTION</div>
    <div class="H1">CREATE <em>ACCOUNT</em></div>
    <div class="sub">30 days. No shortcuts. Real results.</div>
    <button class="btn-soc" id="btn-gs"><span>🅖</span> Sign up with Google</button>
    <div class="div">OR</div>
    <div class="field"><label class="fl">YOUR NAME</label><input class="inp" type="text" id="s-nm" placeholder="Enter your name" autocomplete="name"/></div>
    <div class="field"><label class="fl">EMAIL</label><input class="inp" type="email" id="s-em" placeholder="your@email.com" autocomplete="email"/></div>
    <div class="field"><label class="fl">PASSWORD</label>
      <div class="iw"><input class="inp" type="password" id="s-pw" placeholder="Min 8 characters" style="padding-right:44px" autocomplete="new-password"/>
      <button class="ie" id="s-eye">👁</button></div>
    </div>
    <div class="err" id="s-err"></div>
    <button class="btn btn-p" id="btn-signup" style="margin-top:4px">FORGE YOUR PATH →</button>
    <div class="asw">Already forged? <a id="go-login">Sign in</a></div>
  </div></div>
</div>

<!-- STEP 1: CHARACTER -->
<div class="view" id="v-step1">
  <div class="topbar"><div class="brand">VOIDFORM</div>
    <div class="steps"><div class="step on" style="width:26px"></div><div class="step" style="width:14px"></div><div class="step" style="width:14px"></div><div class="step" style="width:14px"></div></div>
  </div>
  <div class="scroll"><div class="inner">
    <div class="ey">STEP 01 / 04</div>
    <div class="H1">CHOOSE YOUR<br><em>TEMPLATE</em></div>
    <div class="sub">Who do you want to evolve into?</div>
    <div class="clist" id="char-list"></div>
    <button class="btn btn-p" id="btn-s1" disabled>SELECT →</button>
  </div></div>
</div>

<!-- STEP 2: MISSION -->
<div class="view" id="v-step2">
  <div class="topbar"><div class="brand">VOIDFORM</div>
    <div class="steps"><div class="step on" style="width:26px"></div><div class="step on" style="width:14px"></div><div class="step" style="width:14px"></div><div class="step" style="width:14px"></div></div>
  </div>
  <div class="scroll"><div class="inner">
    <div class="ey">STEP 02 / 04</div>
    <div class="H1">SET YOUR<br><em>MISSION</em></div>
    <div class="sub">Define your parameters.</div>
    <div class="field"><div class="fl">PRIMARY GOAL</div>
      <div class="og g3" id="og-goal">
        <div class="opt" data-v="Weight Gain"><span class="oe">💪</span>GAIN<div class="os">Build mass</div></div>
        <div class="opt" data-v="Weight Loss"><span class="oe">🔥</span>CUT<div class="os">Lose fat</div></div>
        <div class="opt" data-v="Aesthetic"><span class="oe">⚡</span>LEAN<div class="os">Recomp</div></div>
      </div>
    </div>
    <div class="field"><div class="fl">DAILY BUDGET</div>
      <div class="og g3" id="og-budget">
        <div class="opt" data-v="low"><span class="oe">💰</span>LOW<div class="os">₹100-200</div></div>
        <div class="opt" data-v="medium"><span class="oe">💳</span>MID<div class="os">₹300-500</div></div>
        <div class="opt" data-v="high"><span class="oe">💎</span>HIGH<div class="os">₹700+</div></div>
      </div>
    </div>
    <div class="field"><div class="fl">TRAINING LOCATION</div>
      <div class="og g2" id="og-loc">
        <div class="opt" data-v="home"><span class="oe">🏠</span>HOME<div class="os">No equipment</div></div>
        <div class="opt" data-v="gym"><span class="oe">🏋️</span>GYM<div class="os">Full access</div></div>
      </div>
    </div>
    <div class="togrow" id="tog-supp">
      <div><div style="font-size:15px;font-weight:700">USE SUPPLEMENTS?</div><div id="supp-sub" style="font-size:12px;color:var(--mu);margin-top:3px">Whey protein, creatine etc.</div></div>
      <div class="togtrack on" id="tog-track"><div class="togthumb"></div></div>
    </div>
    <div class="brow">
      <button class="btn btn-g" id="s2-back">← BACK</button>
      <button class="btn btn-p" id="btn-s2" disabled>CONTINUE →</button>
    </div>
  </div></div>
</div>

<!-- STEP 3: STATS -->
<div class="view" id="v-step3">
  <div class="topbar"><div class="brand">VOIDFORM</div>
    <div class="steps"><div class="step on" style="width:26px"></div><div class="step on" style="width:14px"></div><div class="step on" style="width:14px"></div><div class="step" style="width:14px"></div></div>
  </div>
  <div class="scroll"><div class="inner">
    <div class="ey">STEP 03 / 04</div>
    <div class="H1">YOUR CURRENT<br><em>STATS</em></div>
    <div class="sub">Be honest. No judgment — only data.</div>
    <div class="field"><label class="fl">AGE</label>
      <div class="iw"><input class="inp" type="number" id="i-age" placeholder="e.g. 18" inputmode="numeric" min="13" max="60" style="padding-right:48px"/><span class="iu">years</span></div>
    </div>
    <div class="field"><label class="fl">CURRENT WEIGHT</label>
      <div class="iw"><input class="inp" type="number" id="i-wt" placeholder="e.g. 62" inputmode="decimal" min="30" max="200" style="padding-right:36px"/><span class="iu">kg</span></div>
    </div>
    <div class="field"><label class="fl">HEIGHT</label>
      <div class="iw"><input class="inp" type="number" id="i-ht" placeholder="e.g. 175" inputmode="numeric" min="100" max="230" style="padding-right:36px"/><span class="iu">cm</span></div>
    </div>
    <div class="field"><div class="fl">FITNESS LEVEL</div>
      <div class="og g3" id="og-lvl">
        <div class="opt" data-v="Beginner"><span class="oe">🌱</span>BEGINNER<div class="os">Just starting</div></div>
        <div class="opt" data-v="Intermediate"><span class="oe">⚡</span>MID-LEVEL<div class="os">6+ months</div></div>
        <div class="opt" data-v="Advanced"><span class="oe">🔥</span>ADVANCED<div class="os">1+ years</div></div>
      </div>
    </div>
    <div class="brow">
      <button class="btn btn-g" id="s3-back">← BACK</button>
      <button class="btn btn-p" id="btn-s3">CONTINUE →</button>
    </div>
  </div></div>
</div>

<!-- STEP 4: CONFIRM -->
<div class="view" id="v-step4">
  <div class="topbar"><div class="brand">VOIDFORM</div>
    <div class="steps"><div class="step on" style="width:26px"></div><div class="step on" style="width:14px"></div><div class="step on" style="width:14px"></div><div class="step on" style="width:14px"></div></div>
  </div>
  <div class="scroll"><div class="inner">
    <div class="ey">STEP 04 / 04</div>
    <div class="H1">MISSION<br><em>LOCKED</em></div>
    <div class="sub">Review your blueprint. AI will build your custom plan.</div>
    <div id="confirm-slot"></div>
    <button class="btn btn-p" id="btn-gen">⚡ GENERATE MY PLAN</button>
    <button class="btn btn-g" id="s4-back" style="width:100%;margin-top:9px;border-radius:10px;padding:13px;font-size:13px">← EDIT STATS</button>
  </div></div>
</div>

<!-- DASHBOARD -->
<div class="view" id="v-dash">
  <div class="dhead" id="dhead">
    <div class="dtop">
      <div class="dbrand">VOIDFORM</div>
      <div class="schip"><span style="font-size:14px">🔥</span><span class="snum" id="streak-n">0</span><span class="slbl">STREAK</span></div>
    </div>
    <div class="hero">
      <div class="hav" id="d-av"></div>
      <div style="flex:1;min-width:0">
        <div class="hnm" id="d-nm"></div>
        <div class="htr" id="d-tr"></div>
        <div class="xpblock">
          <div class="xprow"><span class="xplvl" id="xp-l">GENIN</span><span class="xppts" id="xp-p">0 XP</span></div>
          <div class="xptrack"><div class="xpbar" id="xp-b" style="width:0%"></div></div>
          <div class="xpnxt" id="xp-n">Next: Chunin</div>
        </div>
      </div>
    </div>
    <div class="sstrip" id="sstrip"></div>
    <div class="tbar">
      <button class="tb act" data-tab="workout"><span class="ti">💪</span>TRAIN</button>
      <button class="tb" data-tab="diet"><span class="ti">🥗</span>EAT</button>
      <button class="tb" data-tab="progress"><span class="ti">📈</span>TRACK</button>
      <button class="tb" data-tab="week"><span class="ti">📅</span>WEEK</button>
      <button class="tb" data-tab="chat"><span class="ti">🤖</span>COACH</button>
      <button class="tb" data-tab="look"><span class="ti">🪞</span>LOOK</button>
      <button class="tb" data-tab="community"><span class="ti">👥</span>VOID</button>
    </div>
  </div>
  <div class="panels">
    <div class="panel act" id="p-workout"><div class="pi" id="c-workout"></div></div>
    <div class="panel" id="p-diet"><div class="pi" id="c-diet"></div></div>
    <div class="panel" id="p-progress"><div class="pi" id="c-progress"></div></div>
    <div class="panel" id="p-week"><div class="pi" id="c-week"></div></div>
    <div class="panel" id="p-chat"><div class="chatwrap" id="c-chat"></div></div>
    <div class="panel" id="p-look"><div class="pi" id="c-look"></div></div>
    <div class="panel" id="p-community"><div class="pi" id="c-community"></div></div>
  </div>
</div>

<!-- BOTTOM NAV -->
<div class="bnav" id="bnav">
  <button class="nb act" data-tab="workout"><span class="ni">💪</span><span class="nl">TRAIN</span></button>
  <button class="nb" data-tab="diet"><span class="ni">🥗</span><span class="nl">EAT</span></button>
  <button class="nb" data-tab="progress"><span class="ni">📈</span><span class="nl">TRACK</span></button>
  <button class="nb" data-tab="chat"><span class="ni">🤖</span><span class="nl">COACH</span></button>
  <button class="nb" data-tab="look"><span class="ni">🪞</span><span class="nl">LOOK</span></button>
  <button class="nb" data-tab="community"><span class="ni">👥</span><span class="nl">VOID</span></button>
</div>

</div><!-- /app -->

<script>
/* ==============================================
   VOIDFORM — CORE ENGINE
   Clean, working, no DOM hacks
   State → Calculate → Render
============================================== */

// ── CHARACTER DATA ──
const CHARS = {
  goku:    { name:'GOKU',          src:'Dragon Ball Z',   em:'🐉', c:'#f97316', ca:'#ea580c', trait:'LIMITLESS POWER. NEVER STOPS TRAINING.',         desc:'Athletic build · Max power · Elite endurance',      focus:'POWER + ENDURANCE',    quote:'A true warrior never stops. There is always another level.' },
  saitama: { name:'SAITAMA',       src:'One Punch Man',   em:'👊', c:'#eab308', ca:'#ca8a04', trait:'SIMPLE ROUTINE. IMPOSSIBLE RESULTS.',              desc:'Functional strength · Lean build · Unstoppable',    focus:'CALISTHENICS',         quote:'100 push-ups. 100 sit-ups. 100 squats. 10km run. Every day.' },
  toji:    { name:'TOJI FUSHIGURO',src:'Jujutsu Kaisen',  em:'⚔️', c:'#8b5cf6', ca:'#7c3aed', trait:'ZERO CURSED ENERGY. PURE PHYSICAL PERFECTION.',   desc:'Lean muscle · Low body fat · Explosive power',      focus:'STRENGTH + AESTHETICS',quote:'The body is the only weapon that cannot be taken. Forge it.' },
  garou:   { name:'GAROU',         src:'One Punch Man',   em:'🦅', c:'#06b6d4', ca:'#0891b2', trait:'THE MONSTER KING. SURPASSES EVERY LIMIT.',         desc:'Warrior build · Combat muscle · Iron endurance',    focus:'FUNCTIONAL STRENGTH',  quote:'I fight to evolve. Every battle makes me stronger.' },
  zoro:    { name:'RORONOA ZORO',  src:'One Piece',        em:'🗡️', c:'#22c55e', ca:'#16a34a', trait:'NOTHING HELD BACK. ABSOLUTE DEDICATION.',          desc:'Warrior muscle · Thick back · Iron will',           focus:'MASS + STRENGTH',      quote:'I will become the greatest. Nothing else matters until then.' },
  levi:    { name:'CAPTAIN LEVI',  src:'Attack on Titan', em:'⚡', c:'#a3e635', ca:'#65a30d', trait:'HUMANITY\'S STRONGEST. COMPACT. LETHAL.',           desc:'Compact muscle · Agility · Core strength',          focus:'AGILITY + CORE',       quote:'Give up on your dreams and die — or fight.' }
};

const LEVELS = [
  { l:'GENIN',     xp:0,    next:100  },
  { l:'CHUNIN',    xp:100,  next:300  },
  { l:'JONIN',     xp:300,  next:700  },
  { l:'ELITE',     xp:700,  next:1500 },
  { l:'GOD TIER',  xp:1500, next:9999 }
];

// ── SINGLE STATE OBJECT ──
const S = {
  user:       null,   // { name, email }
  char:       null,   // string key
  goal:       null,   // string
  budget:     null,   // string
  loc:        null,   // string
  supp:       true,   // bool
  fitnessLvl: null,   // string
  age:        null,   // number
  weight:     null,   // number
  height:     null,   // number
  bmi:        null,   // number
  bmiStatus:  null,   // string
  plan:       null,   // object
  streak:     0,
  xp:         0,
  logs:       [],
  chat:       []      // { role, content }
};

// ── CHAT SYS PROMPT (module-level var, no DOM storage) ──
let CHAT_SYS = '';

// ── PERSIST ──
function save() {
  try { localStorage.setItem('vf4', JSON.stringify(S)); } catch(e) {}
}
function load() {
  try {
    const d = localStorage.getItem('vf4');
    if (d) Object.assign(S, JSON.parse(d));
  } catch(e) {}
}

// ── CALCULATIONS ──
function calcBMI(w, h) { return parseFloat((w / ((h/100)**2)).toFixed(1)); }
function bmiStatus(b)  { return b<18.5?'Underweight':b<25?'Normal':b<30?'Overweight':'Obese'; }
function calcCal(w, h, age, goal) {
  const bmr  = 10*w + 6.25*h - 5*age + 5;
  const tdee = Math.round(bmr * 1.55);
  return goal==='Weight Gain' ? tdee+500 : goal==='Weight Loss' ? Math.max(tdee-500,1200) : tdee;
}
function calcPro(w, goal) { return goal==='Weight Loss' ? Math.round(w*2.4) : Math.round(w*2.1); }
function calcH2O(w)  { return (w*0.033 + 0.5).toFixed(1); }

// ── WORKOUT ENGINE ──
function buildWorkout() {
  const isHome = S.loc === 'home';
  const g = S.goal;
  const sets = S.fitnessLvl==='Beginner' ? 3 : S.fitnessLvl==='Intermediate' ? 4 : 5;

  const HOME = {
    'Weight Gain': [
      {name:'Pull-ups',         sets,reps:'6-12', rest:'90s', tip:'Full dead hang — chin over bar every rep'},
      {name:'Push-ups',         sets,reps:'15-25',rest:'60s', tip:'Chest touches floor, elbows 45°'},
      {name:'Chair Dips',       sets,reps:'12-15',rest:'75s', tip:'Lean forward slightly for chest'},
      {name:'Pike Push-ups',    sets,reps:'10-15',rest:'60s', tip:'Hips high — head to floor'},
      {name:'Inverted Rows',    sets,reps:'10-15',rest:'75s', tip:'Pull chest to bar, body rigid'},
      {name:'Diamond Push-ups', sets,reps:'10-15',rest:'60s', tip:'Elbows track back, close grip'}
    ],
    'Weight Loss': [
      {name:'Burpees',          sets,reps:'15',   rest:'30s', tip:'Explosive — no half reps'},
      {name:'Mountain Climbers',sets,reps:'40s',  rest:'20s', tip:'Drive knees, hips stay low'},
      {name:'Jump Squats',      sets,reps:'20',   rest:'30s', tip:'Land soft, squat deep'},
      {name:'Push-ups',         sets,reps:'20',   rest:'30s', tip:'Non-stop, control breathing'},
      {name:'High Knees',       sets,reps:'45s',  rest:'15s', tip:'Drive knees to chest, arms pump'},
      {name:'Plank Hold',       sets,reps:'60s',  rest:'30s', tip:'Squeeze glutes and core hard'}
    ],
    'Aesthetic': [
      {name:'Pull-ups',         sets,reps:'8-12', rest:'90s', tip:'Slow 3-second negative'},
      {name:'Push-ups',         sets,reps:'20-25',rest:'60s', tip:'Full range, controlled pace'},
      {name:'Pistol Squats',    sets,reps:'8 each',rest:'75s',tip:'Hold wall if needed — full depth'},
      {name:'Dips',             sets,reps:'15',   rest:'60s', tip:'Full range, lean forward'},
      {name:'Hanging L-Sit',    sets,reps:'20s',  rest:'45s', tip:'Legs parallel to floor, hold'},
      {name:'Hollow Body Hold', sets,reps:'30s',  rest:'30s', tip:'Lower back pressed to floor'}
    ]
  };

  const GYM = {
    'Weight Gain': [
      {name:'Barbell Squat',     sets,reps:'5',    rest:'180s',tip:'Chest up, knees out, break parallel'},
      {name:'Bench Press',       sets,reps:'5-8',  rest:'180s',tip:'Bar to chest, controlled eccentric'},
      {name:'Deadlift',          sets,reps:'3-5',  rest:'180s',tip:'Neutral spine, drive through floor'},
      {name:'Barbell Row',       sets,reps:'6-8',  rest:'120s',tip:'Hinge at hips, pull to navel'},
      {name:'Overhead Press',    sets,reps:'5-8',  rest:'120s',tip:'Full lockout, brace core'},
      {name:'Weighted Pull-ups', sets,reps:'6-10', rest:'120s',tip:'Dead hang start, chin over bar'}
    ],
    'Weight Loss': [
      {name:'DB Thrusters',      sets,reps:'12-15',rest:'45s', tip:'Squat deep, press overhead fast'},
      {name:'Cable Rows',        sets,reps:'15-20',rest:'30s', tip:'Full stretch, hard squeeze'},
      {name:'Leg Press',         sets,reps:'20',   rest:'45s', tip:'Full range, controlled descent'},
      {name:'Lat Pulldown',      sets,reps:'15',   rest:'45s', tip:'Lead elbows, squeeze lats at bottom'},
      {name:'DB Circuit',        sets,reps:'12 each',rest:'45s',tip:'Curl+press+row no rest between'},
      {name:'Battle Ropes',      sets,reps:'30s',  rest:'30s', tip:'Alternating waves, full effort'}
    ],
    'Aesthetic': [
      {name:'Incline DB Press',  sets,reps:'10-12',rest:'90s', tip:'30° angle, stretch at bottom'},
      {name:'Pull-ups',          sets,reps:'8-12', rest:'90s', tip:'Full dead hang each rep'},
      {name:'Cable Lateral Raise',sets,reps:'15-20',rest:'45s',tip:'Lead elbows, pinky up'},
      {name:'Romanian Deadlift', sets,reps:'10-12',rest:'90s', tip:'Hinge deep, feel hamstring stretch'},
      {name:'Chest-Supported Row',sets,reps:'12-15',rest:'75s',tip:'Elbows wide, squeeze at top'},
      {name:'Face Pulls',        sets,reps:'20',   rest:'45s', tip:'Rope to forehead, external rotation'}
    ]
  };

  const pool = isHome ? HOME : GYM;
  return pool[g] || pool['Aesthetic'];
}

// ── DIET ENGINE ──
function buildDiet() {
  const { goal, budget, supp, weight } = S;

  const MEALS = {
    low: {
      'Weight Gain': { breakfast:'6 whole eggs scrambled + 2 banana + 400ml full cream milk', lunch:'200g chicken legs + 2 cups rice + dal tadka + sabzi', snack:'3 tbsp peanut butter + 2 banana + milk', preworkout:'2 banana + black coffee, 30 min before', dinner:'4 eggs + 3 rotis + 1 bowl dahi + salad', beforeBed:'200ml warm milk with haldi' },
      'Weight Loss': { breakfast:'4 boiled eggs + 1 apple + green tea', lunch:'150g grilled chicken breast + 1 cup rice + salad', snack:'1 banana + handful roasted chana', preworkout:'Black coffee, 30 min before', dinner:'3 egg whites omelette + 2 rotis + sabzi', beforeBed:'Green tea (optional)' },
      'Aesthetic':   { breakfast:'5 eggs + 1 cup oats + 1 banana + green tea', lunch:'150g chicken + 1.5 cups rice + dal + sabzi', snack:'2 tbsp peanut butter + 1 apple', preworkout:'Banana + black coffee', dinner:'150g paneer bhurji + 2 rotis + raita', beforeBed:'200ml warm milk' }
    },
    medium: {
      'Weight Gain': { breakfast:'6 eggs + 100g oats + 1 scoop whey + 1 banana', lunch:'250g chicken breast + 2 cups rice + dal + sabzi + salad', snack:'200g Greek yogurt + 30g mixed nuts + 1 banana', preworkout:'1 scoop whey + 2 banana, 45 min before', dinner:'200g paneer or chicken + 3 rotis + curd + salad', beforeBed:'Casein shake or 250ml milk + 1 tbsp PB' },
      'Weight Loss': { breakfast:'5 egg whites + 2 whole eggs + veggies + green tea', lunch:'200g grilled chicken + salad + 1 cup brown rice', snack:'Whey shake + 1 apple', preworkout:'Pre-workout or black coffee', dinner:'150g fish or chicken + steamed veggies + 1 roti', beforeBed:'Curd or casein protein' },
      'Aesthetic':   { breakfast:'Protein pancakes (3 eggs + 1 scoop whey + oats) + fruit', lunch:'200g chicken + 1.5 cups rice + veggies + salad', snack:'Whey shake + 30g mixed nuts', preworkout:'Banana + coffee', dinner:'200g lean protein + 2 rotis + dahi', beforeBed:'Casein or cottage cheese' }
    },
    high: {
      'Weight Gain': { breakfast:'8 eggs + 150g oats + 1 scoop whey + 2 banana', lunch:'300g chicken breast + 3 cups rice + dal + 2 sabzis + salad', snack:'Mass gainer + 50g nuts + fruit', preworkout:'1 scoop whey + creatine + 2 banana', dinner:'250g salmon or chicken + 3 rotis + curd + salad', beforeBed:'Casein protein + 2 tbsp PB + milk' },
      'Weight Loss': { breakfast:'Whey shake + 3 egg white omelette + avocado + coffee', lunch:'250g grilled chicken + large salad + quinoa', snack:'Whey isolate + celery with PB', preworkout:'Pre-workout + 1 banana', dinner:'200g fish + steamed broccoli + sweet potato', beforeBed:'Casein protein shake' },
      'Aesthetic':   { breakfast:'5 eggs + 1 scoop whey + overnight oats + berries', lunch:'250g chicken + 2 cups rice + 2 veg + olive oil', snack:'Whey shake + 40g mixed nuts', preworkout:'Pre-workout + creatine + banana', dinner:'200g salmon + 2 rotis + salad + curd', beforeBed:'Casein protein + banana' }
    }
  };

  const SUPPS = {
    natural: [
      { name:'Whole Eggs',      dose:'6-8/day',     timing:'Morning & post-workout', note:'Complete amino acid profile'     },
      { name:'Peanut Butter',   dose:'3-4 tbsp',    timing:'Between meals',          note:'Healthy fats + protein hit'      },
      { name:'Full Cream Milk', dose:'500ml/day',   timing:'Morning & night',        note:'Protein, fats, and calories'     },
      { name:'Banana',          dose:'2-3 daily',   timing:'Pre & post workout',     note:'Fast carbs + potassium'          }
    ],
    low: [
      { name:'Whey Protein',    dose:'25g',         timing:'Post workout',           note:'Muscle protein synthesis'        },
      { name:'Creatine',        dose:'5g/day',      timing:'Any time with water',    note:'Strength + power output'         }
    ],
    medium: [
      { name:'Whey Protein',    dose:'25-30g',      timing:'Post workout',           note:'Muscle recovery + synthesis'     },
      { name:'Creatine',        dose:'5g/day',      timing:'Any time with water',    note:'Strength gains'                  },
      { name:'Multivitamin',    dose:'1 tablet',    timing:'With breakfast',         note:'Micronutrient coverage'          }
    ],
    high: [
      { name:'Whey Isolate',    dose:'30g',         timing:'Post workout',           note:'Fast absorption, low fat'        },
      { name:'Creatine',        dose:'5g/day',      timing:'Pre workout',            note:'ATP replenishment'               },
      { name:'Omega-3',         dose:'2g',          timing:'With meals',             note:'Joint health + anti-inflammation'},
      { name:'Vitamin D3',      dose:'2000 IU',     timing:'Morning',               note:'Hormone optimization'            }
    ]
  };

  const meals = (MEALS[budget]?.[goal]) || MEALS.medium['Aesthetic'];
  const supplements = supp ? (SUPPS[budget] || SUPPS.medium) : SUPPS.natural;
  return { meals, supplements };
}

// ── WEEK PLAN ENGINE ──
function buildWeek() {
  const W = {
    'Weight Gain': {
      home: ['PUSH — Chest · Shoulders · Triceps','PULL — Back · Biceps','LEGS + Core','PUSH — Heavier Sets','PULL — Volume Day','FULL BODY + Light Cardio','😴 REST & RECOVER'],
      gym:  ['CHEST + Triceps (Strength)','BACK + Biceps (Volume)','LEGS — Squat Focus','SHOULDERS + Arms','UPPER BODY Power','LOWER BODY Volume','😴 REST & RECOVER']
    },
    'Weight Loss': {
      home: ['HIIT Circuit — Full Body','PUSH + Core','HIIT — Lower Body','PULL + Cardio','FULL BODY Circuit','LISS Cardio (45min walk)','😴 REST & RECOVER'],
      gym:  ['UPPER Strength + Cardio','LOWER Strength + Cardio','FULL BODY HIIT','PUSH + 20min Cardio','PULL + 20min Cardio','45min Cardio Only','😴 REST & RECOVER']
    },
    'Aesthetic': {
      home: ['PUSH — Chest focus','PULL — Back + Biceps','LEGS + Glutes','SHOULDERS + Abs','CHEST + Triceps superset','BACK + Core','😴 REST & RECOVER'],
      gym:  ['CHEST (Incline focus)','BACK (Width + Thickness)','LEGS (Quads + Hamstrings)','SHOULDERS (Full)','ARMS (Biceps + Triceps)','WEAK POINT Training','😴 REST & RECOVER']
    }
  };
  return (W[S.goal]?.[S.loc]) || W['Aesthetic']['home'];
}

// ── LOOKMAX ENGINE ──
function buildLookmax() {
  const bmi = S.bmi;
  const bmiTip = bmi < 18.5
    ? 'Your skin and face will sharpen dramatically as you gain muscle mass'
    : bmi > 25
    ? 'Cutting excess body fat will reveal sharper facial features'
    : 'Maintain your training — your face structure will improve with muscle gains';
  return {
    skin: ['Wash face 2x daily with gentle face wash — morning and night', 'SPF 50 sunscreen every morning — prevents aging and pigmentation', `Drink ${S.plan?.water || 3}L water daily — the #1 skin hack that\'s free`, bmiTip, 'Sleep 8 hours — growth hormone peaks during deep sleep, skin repairs itself'],
    hair: ['Hair oil (coconut or almond) 2-3x per week, massage scalp 5 min', 'Fresh haircut every 3-4 weeks — sharp cut is an instant +2 to appearance', 'Cold rinse at end of shower — hot water strips hair', 'High protein diet directly improves hair thickness and growth rate'],
    posture: ['Dead hangs 2 minutes daily — decompresses spine, improves shoulder width look', 'Face pulls 3x/week — fixes forward head posture from phone use', 'Keep chin parallel to floor — never look down at your phone in public', 'Walk with purpose: shoulders back, chest up, controlled pace'],
    grooming: ['Shape facial hair every 2-3 days — even light stubble needs maintenance', 'Signature fragrance — scent is deeply tied to first impressions', 'Trim nails weekly — dirty nails are an instant negative signal', 'Lip balm daily — cracked lips are easily fixed and often ignored']
  };
}

// ── UI HELPERS ──
function showView(id) {
  document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  const isDash = id === 'v-dash';
  document.getElementById('bnav').classList.toggle('show', isDash);
}

let toastT = null;
function toast(msg, dur) {
  dur = dur || 2800;
  clearTimeout(toastT);
  const el = document.getElementById('toast');
  el.textContent = msg;
  el.classList.add('on');
  toastT = setTimeout(function() { el.classList.remove('on'); }, dur);
}

function showErr(id, msg) {
  const el = document.getElementById(id);
  if (!el) return;
  el.textContent = msg;
  el.style.display = 'block';
  setTimeout(function() { el.style.display = 'none'; }, 3500);
}

function toggleEye(inputId, btn) {
  const inp = document.getElementById(inputId);
  if (!inp) return;
  const isPass = inp.type === 'password';
  inp.type = isPass ? 'text' : 'password';
  btn.textContent = isPass ? '🙈' : '👁';
}

// ── AUTH ──
function handleGoogleAuth() {
  toast('🔐 Connecting to Google...');
  setTimeout(function() {
    S.user = { name: 'Trainer', email: 'user@gmail.com' };
    save();
    toast('✅ Signed in with Google!');
    setTimeout(function() {
      S.plan ? launchDash() : showView('v-step1');
    }, 700);
  }, 1100);
}

function handleAppleAuth() {
  toast('🍎 Connecting to Apple...');
  setTimeout(function() {
    S.user = { name: 'Trainer', email: 'user@icloud.com' };
    save();
    toast('✅ Signed in with Apple!');
    setTimeout(function() {
      S.plan ? launchDash() : showView('v-step1');
    }, 700);
  }, 1100);
}

function handleLogin() {
  const email = (document.getElementById('l-em').value || '').trim();
  const pass  = document.getElementById('l-pw').value || '';
  if (!email)                    { showErr('l-err', '⚠️ Email is required'); return; }
  if (!email.includes('@'))      { showErr('l-err', '⚠️ Enter a valid email'); return; }
  if (pass.length < 6)           { showErr('l-err', '⚠️ Password must be 6+ characters'); return; }
  toast('🔐 Signing in...');
  setTimeout(function() {
    S.user = { name: email.split('@')[0], email: email };
    save();
    toast('✅ Welcome back!');
    setTimeout(function() { S.plan ? launchDash() : showView('v-step1'); }, 700);
  }, 900);
}

function handleSignup() {
  const name  = (document.getElementById('s-nm').value || '').trim();
  const email = (document.getElementById('s-em').value || '').trim();
  const pass  = document.getElementById('s-pw').value || '';
  if (!name)                     { showErr('s-err', '⚠️ Name is required'); return; }
  if (!email.includes('@'))      { showErr('s-err', '⚠️ Valid email required'); return; }
  if (pass.length < 8)           { showErr('s-err', '⚠️ Password must be 8+ characters'); return; }
  toast('⚡ Creating account...');
  setTimeout(function() {
    S.user = { name: name, email: email };
    save();
    toast('✅ Account created. Begin your evolution.');
    setTimeout(function() { showView('v-step1'); }, 700);
  }, 900);
}

// ── CHARACTER GRID ──
function renderChars() {
  const list = document.getElementById('char-list');
  list.innerHTML = Object.entries(CHARS).map(function(entry, i) {
    const id = entry[0], c = entry[1];
    return '<div class="ccard" data-char="' + id + '" style="--cc:' + c.c + ';animation-delay:' + (i * 0.07) + 's">' +
      '<div class="cem">' + c.em + '</div>' +
      '<div class="cbody">' +
        '<div class="cnm">' + c.name + '</div>' +
        '<div class="csrc">' + c.src + '</div>' +
        '<div class="cdesc">' + c.desc + '</div>' +
        '<div class="ctag" style="background:' + c.c + '18;color:' + c.c + ';border:1px solid ' + c.c + '35">' + c.focus + '</div>' +
      '</div>' +
      '<div class="ctick" data-char-tick="' + id + '">✓</div>' +
    '</div>';
  }).join('');

  // Attach click listeners
  document.querySelectorAll('.ccard').forEach(function(card) {
    card.addEventListener('click', function() {
      const id = card.dataset.char;
      selectChar(id);
    });
  });
}

function selectChar(id) {
  S.char = id;
  const c = CHARS[id];
  // Reset all
  document.querySelectorAll('.ccard').forEach(function(el) { el.classList.remove('sel'); el.style.borderColor = ''; });
  document.querySelectorAll('[data-char-tick]').forEach(function(el) { el.style.background = ''; el.style.borderColor = ''; el.style.color = 'transparent'; });
  // Select
  const card = document.querySelector('.ccard[data-char="' + id + '"]');
  const tick = document.querySelector('[data-char-tick="' + id + '"]');
  card.classList.add('sel');
  card.style.borderColor = c.c;
  tick.style.background   = c.c;
  tick.style.borderColor  = c.c;
  tick.style.color        = '#000';
  document.getElementById('btn-s1').disabled = false;
}

// ── OPT PICKERS ──
function setupOpts(gridId, stateKey, onChange) {
  document.querySelectorAll('#' + gridId + ' .opt').forEach(function(el) {
    el.addEventListener('click', function() {
      document.querySelectorAll('#' + gridId + ' .opt').forEach(function(o) { o.classList.remove('sel'); });
      el.classList.add('sel');
      S[stateKey] = el.dataset.v;
      if (onChange) onChange();
    });
  });
}

function checkStep2Valid() {
  const ok = !!(S.goal && S.budget && S.loc);
  document.getElementById('btn-s2').disabled = !ok;
}

// ── VALIDATE STATS ──
function validateStats() {
  const age = parseFloat(document.getElementById('i-age').value);
  const wt  = parseFloat(document.getElementById('i-wt').value);
  const ht  = parseFloat(document.getElementById('i-ht').value);
  if (!age || age < 13 || age > 60)  { toast('⚠️ Enter valid age (13-60)');        return; }
  if (!wt  || wt  < 30 || wt  > 200) { toast('⚠️ Enter valid weight (30-200 kg)'); return; }
  if (!ht  || ht  < 100|| ht  > 230) { toast('⚠️ Enter valid height (100-230 cm)');return; }
  S.age = age; S.weight = wt; S.height = ht;
  S.bmi = calcBMI(wt, ht);
  S.bmiStatus = bmiStatus(S.bmi);
  buildConfirmCard();
  showView('v-step4');
}

// ── CONFIRM CARD ──
function buildConfirmCard() {
  const c = CHARS[S.char];
  const bmiColor = S.bmiStatus==='Normal' ? '#22c55e' : S.bmiStatus==='Underweight' ? '#06b6d4' : '#f97316';
  const rows = [
    ['GOAL',     S.goal],
    ['BUDGET',   S.budget],
    ['LOCATION', S.loc==='home' ? '🏠 Home' : '🏋️ Gym'],
    ['SUPPS',    S.supp ? '✅ Yes' : '🌿 Natural'],
    ['AGE',      S.age + ' yrs'],
    ['WEIGHT',   S.weight + ' kg'],
    ['HEIGHT',   S.height + ' cm'],
    ['BMI',      '<span style="color:' + bmiColor + '">' + S.bmi + ' (' + S.bmiStatus + ')</span>']
  ];
  document.getElementById('confirm-slot').innerHTML =
    '<div class="cfcard" style="background:linear-gradient(135deg,' + c.c + '10,' + c.ca + '06);border:1px solid ' + c.c + '30">' +
      '<div class="cfhead">' +
        '<div style="width:50px;height:50px;border-radius:10px;background:linear-gradient(135deg,' + c.c + ',' + c.ca + ');display:flex;align-items:center;justify-content:center;font-size:24px;flex-shrink:0">' + c.em + '</div>' +
        '<div><div style="font-family:\'Bebas Neue\',sans-serif;font-size:20px;letter-spacing:1.5px;color:' + c.c + '">' + c.name + '</div>' +
        '<div style="font-size:11px;color:rgba(255,255,255,.35);margin-top:2px">' + c.desc + '</div></div>' +
      '</div>' +
      '<div class="cfgrid">' +
        rows.map(function(r) {
          return '<div class="cfcell"><div class="cfl">' + r[0] + '</div><div class="cfv">' + r[1] + '</div></div>';
        }).join('') +
      '</div>' +
    '</div>';
}

// ── PLAN GENERATION ──
async function generatePlan() {
  const btn = document.getElementById('btn-gen');
  btn.disabled = true;
  btn.innerHTML = '<span class="spin"></span>&nbsp;GENERATING...';

  // Build all local data first
  const calories    = calcCal(S.weight, S.height, S.age, S.goal);
  const protein     = calcPro(S.weight, S.goal);
  const water       = calcH2O(S.weight);
  const workout     = buildWorkout();
  const dietData    = buildDiet();
  const weekPlan    = buildWeek();
  const lookmax     = buildLookmax();
  const c           = CHARS[S.char];

  // Ask AI only for motivational text
  const prompt = 'You are VOID COACH in VOIDFORM fitness app. Brutal, no-fluff tone like ' + c.name + '.\n' +
    'User: goal=' + S.goal + ', weight=' + S.weight + 'kg, height=' + S.height + 'cm, BMI=' + S.bmi + ' (' + S.bmiStatus + '), character=' + c.name + '.\n' +
    'Write: powerMessage (2 brutal sentences, mention ' + c.name + ', for ' + S.goal + ') and tip30day (1 powerful sentence using ' + c.name + ' philosophy).\n' +
    'Return ONLY valid JSON: {"powerMessage":"...","tip30day":"..."}';

  let aiText = { powerMessage: '', tip30day: '' };
  try {
    const res = await fetch('https://api.anthropic.com/v1/messages', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        model: 'claude-sonnet-4-20250514',
        max_tokens: 200,
        messages: [{ role: 'user', content: prompt }]
      })
    });
    const data = await res.json();
    const txt  = (data.content || []).map(function(i) { return i.text || ''; }).join('');
    aiText = JSON.parse(txt.replace(/```json|```/g, '').trim());
  } catch(e) {
    aiText = {
      powerMessage: c.name + ' built that body through pain you haven\'t imagined yet. Every skip day is a gift to someone trying to surpass you. Get to work.',
      tip30day: c.name + '\'s secret is simple — show up every single day for 30 days without negotiating with yourself.'
    };
  }

  S.plan = {
    calories:     calories,
    protein:      protein,
    water:        water,
    bmi:          S.bmi,
    bmiStatus:    S.bmiStatus,
    powerMessage: aiText.powerMessage,
    tip30day:     aiText.tip30day,
    workout:      workout,
    meals:        dietData.meals,
    supplements:  dietData.supplements,
    weekPlan:     weekPlan,
    lookmax:      lookmax
  };

  S.streak = 0; S.xp = 0; S.logs = []; S.chat = [];
  save();

  btn.disabled = false;
  btn.innerHTML = '⚡ GENERATE MY PLAN';
  launchDash();
}

// ── DASHBOARD ──
function launchDash() {
  showView('v-dash');
  renderDash();
}

function applyCharTheme(c) {
  document.documentElement.style.setProperty('--neon',  c.c);
  document.documentElement.style.setProperty('--neon2', c.ca);
}

function renderDash() {
  const c = CHARS[S.char];
  const p = S.plan;
  if (!c || !p) return;

  applyCharTheme(c);

  // Header
  document.getElementById('dhead').style.background =
    'linear-gradient(160deg,' + c.c + '13 0%,' + c.ca + '06 50%,var(--bg) 100%)';

  // Avatar
  const av = document.getElementById('d-av');
  av.style.background = 'linear-gradient(135deg,' + c.c + ',' + c.ca + ')';
  av.textContent = c.em;

  // Name/trait
  document.getElementById('d-nm').textContent = c.name + ' MODE';
  document.getElementById('d-nm').style.color = c.c;
  document.getElementById('d-tr').textContent = c.trait;

  // Tab colors
  document.querySelectorAll('.tb, .nb').forEach(function(el) {
    el.style.setProperty('--neon', c.c);
  });

  // Chat system prompt
  CHAT_SYS = 'You are VOID COACH in VOIDFORM fitness app. Tone: brutal, honest, like ' + c.name + ' + a Navy SEAL trainer. No fluff. Under 70 words per reply. User data: goal=' + S.goal + ', weight=' + S.weight + 'kg, height=' + S.height + 'cm, BMI=' + S.bmi + ' (' + S.bmiStatus + '), character=' + c.name + '.';

  updateXP();
  renderStats();
  renderWorkout();
  renderDiet();
  renderProgress();
  renderWeek();
  renderChat();
  renderLookmax();
  renderCommunity();

  document.getElementById('streak-n').textContent = S.streak;
}

// XP
function updateXP() {
  const c  = CHARS[S.char];
  const pl = LEVELS.reduce(function(a, l) { return S.xp >= l.xp ? l : a; }, LEVELS[0]);
  const ni = LEVELS.indexOf(pl);
  const nx = LEVELS[ni + 1] || pl;
  const pct = nx !== pl ? Math.min(((S.xp - pl.xp) / (nx.xp - pl.xp)) * 100, 100) : 100;

  document.getElementById('xp-l').textContent = pl.l;
  document.getElementById('xp-l').style.color  = c.c;
  document.getElementById('xp-p').textContent  = S.xp + ' XP';
  document.getElementById('xp-b').style.width  = pct + '%';
  document.getElementById('xp-b').style.background = 'linear-gradient(90deg,' + c.c + ',' + c.ca + ')';
  document.getElementById('xp-n').textContent  = nx !== pl ? 'Next: ' + nx.l : '👑 MAX POWER';
}

// Stats strip
function renderStats() {
  const c = CHARS[S.char], p = S.plan;
  const bmiColor = p.bmiStatus==='Normal' ? '#22c55e' : p.bmiStatus==='Underweight' ? '#06b6d4' : '#f97316';
  document.getElementById('sstrip').innerHTML = [
    { l:'CALORIES', v:p.calories, u:'kcal', col:'#f97316' },
    { l:'PROTEIN',  v:p.protein,  u:'g',    col:c.c       },
    { l:'WATER',    v:p.water,    u:'L',    col:'#06b6d4' },
    { l:'BMI',      v:p.bmi,      u:'',     col:bmiColor  }
  ].map(function(s) {
    return '<div class="sbox" style="border-color:' + s.col + '20">' +
      '<div class="sv" style="color:' + s.col + '">' + s.v + '<span class="su2">' + s.u + '</span></div>' +
      '<div class="sl">' + s.l + '</div>' +
    '</div>';
  }).join('');
}

// WORKOUT
function renderWorkout() {
  const c = CHARS[S.char], p = S.plan;
  document.getElementById('c-workout').innerHTML =
    '<div class="vmsg"><div class="vml">⚡ VOID MESSAGE</div><div class="vmt">' + p.powerMessage + '</div></div>' +
    '<div class="slbl">TODAY\'S EXERCISES — ' + (S.loc==='home'?'🏠 HOME':'🏋️ GYM') + '</div>' +
    p.workout.map(function(e, i) {
      return '<div class="excard">' +
        '<div class="exn">' + String(i+1).padStart(2,'0') + '</div>' +
        '<div class="exi"><div class="exname">' + e.name + '</div><div class="extip">💡 ' + e.tip + '</div></div>' +
        '<div class="exr"><div class="exrep" style="color:' + c.c + '">' + e.sets + '×' + e.reps + '</div><div class="exrest">' + e.rest + ' REST</div></div>' +
      '</div>';
    }).join('') +
    '<div class="cbox"><div class="cbl">🔥 30-DAY VOID CHALLENGE</div><div class="cbt">' + p.tip30day + '</div></div>';
}

// DIET
function renderDiet() {
  const c = CHARS[S.char], p = S.plan;
  const mealDefs = [
    ['🌅','BREAKFAST','breakfast'],
    ['☀️','LUNCH','lunch'],
    ['⚡','PRE-WORKOUT','preworkout'],
    ['🌤','SNACK','snack'],
    ['🌙','DINNER','dinner'],
    ['💤','BEFORE BED','beforeBed']
  ];
  document.getElementById('c-diet').innerHTML =
    '<div class="slbl">' + (S.supp?'MEAL PLAN':'🌿 NATURAL PLAN — ZERO SUPPLEMENTS') + '</div>' +
    '<div class="vmsg" style="margin-bottom:14px"><div class="vml">📊 DAILY TARGETS</div>' +
    '<div class="vmt" style="font-size:13px">🔥 ' + p.calories + ' kcal &nbsp;|&nbsp; 💪 ' + p.protein + 'g protein &nbsp;|&nbsp; 💧 ' + p.water + 'L water &nbsp;|&nbsp; BMI: ' + p.bmi + ' (' + p.bmiStatus + ')</div></div>' +
    mealDefs.filter(function(m) { return p.meals[m[2]]; }).map(function(m) {
      return '<div class="mcard"><div class="mhead"><span class="mico">' + m[0] + '</span><div class="mlbl">' + m[1] + '</div></div><div class="mtxt">' + p.meals[m[2]] + '</div></div>';
    }).join('') +
    '<div class="slbl" style="margin-top:20px">' + (S.supp?'💊 SUPPLEMENTS':'🥦 NATURAL ALTERNATIVES') + '</div>' +
    p.supplements.map(function(s) {
      return '<div class="sucard"><div><div class="sunm">' + s.name + '</div><div class="sutm">' + s.timing + '</div><div class="sunt">' + s.note + '</div></div>' +
        '<div class="sudose" style="color:' + c.c + '">' + s.dose + '</div></div>';
    }).join('');
}

// PROGRESS
function renderProgress() {
  const c = CHARS[S.char];
  const grid = Array.from({ length: 30 }, function(_, i) {
    const cls = i < S.streak ? 'done' : i === S.streak ? 'today' : 'future';
    return '<div class="dcell ' + cls + '">' + (i < S.streak ? '✓' : i+1) + '</div>';
  }).join('');

  const logs = S.logs.length
    ? S.logs.slice(0, 8).map(function(l) {
        return '<div class="logcard"><div class="lday" style="color:' + c.c + '">' + l.d + '</div>' +
          '<div class="lstats">' +
            '<div class="ls"><div class="lsv">' + l.wt + 'kg</div><div class="lsk">WEIGHT</div></div>' +
            '<div class="ls"><div class="lsv">' + l.reps + '</div><div class="lsk">REPS PR</div></div>' +
            '<div class="ls"><div class="lsv">+' + l.xp + '</div><div class="lsk">XP</div></div>' +
          '</div></div>';
      }).join('')
    : '<div class="empty"><span class="ei">📊</span><p>No sessions yet.<br>Complete your first workout to start tracking.</p></div>';

  document.getElementById('c-progress').innerHTML =
    '<div class="slbl">30-DAY JOURNEY</div><div class="dgrid">' + grid + '</div>' +
    '<div class="slbl">PROGRESS LOG</div>' + logs +
    '<button class="mkbtn" id="mark-btn">✅ MARK TODAY COMPLETE &nbsp;+30 XP</button>';

  document.getElementById('mark-btn').addEventListener('click', markDone);
}

function markDone() {
  if (S.streak >= 30) { toast('🎉 30-DAY CHALLENGE COMPLETE. LEGEND.'); return; }
  S.streak++;
  S.xp += 30;
  S.logs.unshift({ d:'DAY ' + S.streak, wt:S.weight, reps:Math.floor(10 + S.streak * 0.8), xp:30 });
  save();
  renderProgress();
  updateXP();
  document.getElementById('streak-n').textContent = S.streak;
  toast('🔥 DAY ' + S.streak + ' COMPLETE — +30 XP');
}

// WEEK
function renderWeek() {
  const c = CHARS[S.char], p = S.plan;
  const days = ['MON','TUE','WED','THU','FRI','SAT','SUN'];
  const today = (new Date().getDay() + 6) % 7;
  document.getElementById('c-week').innerHTML =
    '<div class="slbl">WEEKLY BATTLE PLAN</div>' +
    (p.weekPlan || []).map(function(d, i) {
      const isRest  = d.toLowerCase().includes('rest');
      const isToday = i === today;
      return '<div class="wcard" style="' + (isToday ? 'border-color:' + c.c + '35;background:' + c.c + '09' : isRest ? 'opacity:.55' : '') + '">' +
        '<div class="wday" style="' + (isToday ? 'color:' + c.c : '') + '">' + (days[i]||'') + '</div>' +
        '<div class="wfoc" style="' + (isRest ? 'color:var(--mu)' : '') + '">' + d + '</div>' +
        '<span class="wico">' + (isRest ? '😴' : isToday ? '🔥' : '⚔️') + '</span>' +
      '</div>';
    }).join('') +
    '<div class="phi" style="background:' + c.c + '0d;border:1px solid ' + c.c + '20;margin-top:14px;border-radius:12px;padding:16px">' +
      '<div style="font-size:32px;margin-bottom:8px">' + c.em + '</div>' +
      '<div style="font-family:\'Bebas Neue\',sans-serif;font-size:20px;letter-spacing:1.5px;color:' + c.c + ';margin-bottom:6px">' + c.name + '\'S CODE</div>' +
      '<div style="font-size:13px;color:rgba(255,255,255,.55);line-height:1.7">' + c.quote + '</div>' +
      '<div style="font-size:10px;color:var(--mu);margin-top:8px">Focus: ' + c.focus + '</div>' +
    '</div>';
}

// CHAT
function renderChat() {
  const c = CHARS[S.char];
  const msgHtml = S.chat.filter(function(m) { return m.role === 'user' || m.role === 'assistant'; })
    .map(function(m) {
      const who = m.role === 'user' ? 'YOU' : 'VOID COACH';
      return '<div class="cm ' + (m.role==='user'?'user':'ai') + '">' +
        '<div class="cmwho">' + who + '</div>' +
        '<div class="cmbubble">' + m.content + '</div>' +
      '</div>';
    }).join('');

  document.getElementById('c-chat').innerHTML =
    '<div class="chatmsgs" id="chat-msgs">' +
      '<div class="cm ai"><div class="cmwho">VOID COACH</div>' +
      '<div class="cmbubble">I am your ' + c.name + ' coach. No excuses. Ask me about training, diet, recovery, or mindset. I give truth — not comfort.</div></div>' +
      msgHtml +
    '</div>' +
    '<div class="chatfoot">' +
      '<input class="chatinp" id="chat-inp" placeholder="Ask your coach..." autocomplete="off"/>' +
      '<button class="chatsend" id="chat-send">➤</button>' +
    '</div>';

  document.getElementById('chat-send').addEventListener('click', sendChat);
  document.getElementById('chat-inp').addEventListener('keydown', function(e) {
    if (e.key === 'Enter') { e.preventDefault(); sendChat(); }
  });
  scrollChat();
}

function scrollChat() {
  const el = document.getElementById('chat-msgs');
  if (el) setTimeout(function() { el.scrollTop = el.scrollHeight; }, 50);
}

async function sendChat() {
  const inp = document.getElementById('chat-inp');
  const msg = (inp.value || '').trim();
  if (!msg) return;
  inp.value = '';

  const msgs = document.getElementById('chat-msgs');

  msgs.innerHTML +=
    '<div class="cm user"><div class="cmwho">YOU</div><div class="cmbubble">' + msg + '</div></div>' +
    '<div class="cm ai" id="typing-ind"><div class="cmwho">VOID COACH</div><div class="cmbubble"><div class="dots"><span></span><span></span><span></span></div></div></div>';
  scrollChat();

  S.chat.push({ role: 'user', content: msg });

  try {
    const res = await fetch('https://api.anthropic.com/v1/messages', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        model: 'claude-sonnet-4-20250514',
        max_tokens: 180,
        system: CHAT_SYS,
        messages: S.chat.slice(-12)
      })
    });
    const data  = await res.json();
    const reply = (data.content || []).map(function(i) { return i.text || ''; }).join('');
    S.chat.push({ role: 'assistant', content: reply });
    const ind = document.getElementById('typing-ind');
    if (ind) ind.innerHTML = '<div class="cmwho">VOID COACH</div><div class="cmbubble">' + reply + '</div>';
  } catch(e) {
    const fallbacks = ['Network issue. Train anyway. No excuse.', 'Results come from action. Go lift.', 'Stay consistent. That is the only answer.'];
    const reply = fallbacks[Math.floor(Math.random() * fallbacks.length)];
    S.chat.push({ role: 'assistant', content: reply });
    const ind = document.getElementById('typing-ind');
    if (ind) ind.innerHTML = '<div class="cmwho">VOID COACH</div><div class="cmbubble">' + reply + '</div>';
  }

  save();
  scrollChat();
}

// LOOKMAX
function renderLookmax() {
  const p = S.plan;
  const lm = p.lookmax || buildLookmax();
  const sections = [['🧴','SKIN PROTOCOL',lm.skin],['💈','HAIR PROTOCOL',lm.hair],['🧍','POSTURE & FRAME',lm.posture],['✂️','GROOMING CODE',lm.grooming]];
  document.getElementById('c-look').innerHTML =
    '<div class="vmsg" style="margin-bottom:16px"><div class="vml">THE RULE</div>' +
    '<div class="vmt">Body transformation is 60% of the mission. How you present yourself is the other 40%. Master both — or stay average.</div></div>' +
    sections.map(function(s) {
      return '<div class="lmcard"><div class="lmhead"><span class="lmico">' + s[0] + '</span><div class="lmtitle">' + s[1] + '</div></div>' +
        s[2].map(function(t) { return '<div class="lmtip">→ ' + t + '</div>'; }).join('') +
      '</div>';
    }).join('');
}

// COMMUNITY
function renderCommunity() {
  const board = [
    { nm:'Aryan K.',  ch:'TOJI',   em:'⚔️', streak:23, xp:690,  msg:'Day 23 pull-up PR — 18 clean reps. The void is real.' },
    { nm:'Dev M.',    ch:'GOKU',   em:'🐉', streak:31, xp:930,  msg:'30-day challenge DONE. +9kg gained. Starting month 2.' },
    { nm:'Rahul S.',  ch:'SAITAMA',em:'👊', streak:9,  xp:270,  msg:'Week 2 done. Diet is hard but I\'m not quitting.' },
    { nm:'Karan P.',  ch:'GAROU',  em:'🦅', streak:17, xp:510,  msg:'Calisthenics + void diet = completely different body.' },
    { nm:'Vikram T.', ch:'ZORO',   em:'🗡️', streak:41, xp:1230, msg:'Month 2 complete. People are noticing. The void works.' }
  ];
  const rankColor = function(i) { return i===0?'#ffd700':i===1?'#c0c0c0':i===2?'#cd7f32':'var(--mu)'; };

  document.getElementById('c-community').innerHTML =
    '<div class="slbl">VOID LEADERBOARD</div>' +
    board.map(function(u, i) {
      return '<div class="lbcard">' +
        '<div class="lbrank" style="color:' + rankColor(i) + '">#' + (i+1) + '</div>' +
        '<div class="lbav">' + u.em + '</div>' +
        '<div class="lbinfo"><div class="lbnm">' + u.nm + '</div><div class="lbsub">' + u.ch + ' MODE · 🔥 ' + u.streak + '-DAY STREAK</div></div>' +
        '<div class="lbxp">' + u.xp + ' XP</div>' +
      '</div>';
    }).join('') +
    '<div class="slbl" style="margin-top:6px">VOID FEED</div>' +
    board.map(function(u, i) {
      return '<div class="feedcard">' +
        '<div class="feedhead"><div class="feedav">' + u.em + '</div>' +
        '<div><div class="feednm">' + u.nm + '</div><div class="feedtime">' + u.ch + ' MODE · ' + u.streak + ' days</div></div></div>' +
        '<div class="feedtxt">' + u.msg + '</div>' +
        '<div class="feedacts">' +
          '<button class="fact" data-feed="' + i + '">🔥 Fire</button>' +
          '<button class="fact">💬 Reply</button>' +
          '<button class="fact">📤 Share</button>' +
        '</div>' +
      '</div>';
    }).join('') +
    '<div style="text-align:center;padding:20px;color:var(--mu);font-size:13px">Community grows as more warriors join...</div>';

  // Fire buttons
  document.querySelectorAll('[data-feed]').forEach(function(btn) {
    btn.addEventListener('click', function() { btn.textContent = '🔥 Fired!'; btn.style.color = 'var(--neon)'; });
  });
}

// ── TAB SWITCH ──
function switchTab(tabId) {
  document.querySelectorAll('.tb').forEach(function(t) { t.classList.toggle('act', t.dataset.tab === tabId); });
  document.querySelectorAll('.nb').forEach(function(n) { n.classList.toggle('act', n.dataset.tab === tabId); });
  document.querySelectorAll('.panel').forEach(function(p) { p.classList.toggle('act', p.id === 'p-' + tabId); });
}

// ── EVENT WIRING (called once on boot) ──
function wireEvents() {
  // Auth
  document.getElementById('btn-gl').addEventListener('click', handleGoogleAuth);
  document.getElementById('btn-al').addEventListener('click', handleAppleAuth);
  document.getElementById('btn-gs').addEventListener('click', handleGoogleAuth);
  document.getElementById('btn-login').addEventListener('click', handleLogin);
  document.getElementById('btn-signup').addEventListener('click', handleSignup);
  document.getElementById('l-eye').addEventListener('click', function() { toggleEye('l-pw', this); });
  document.getElementById('s-eye').addEventListener('click', function() { toggleEye('s-pw', this); });
  document.getElementById('go-signup').addEventListener('click', function() { showView('v-signup'); });
  document.getElementById('go-login').addEventListener('click', function() { showView('v-login'); });
  document.getElementById('go-forgot').addEventListener('click', function() { toast('📧 Reset link sent to your email!'); });

  // Step nav
  document.getElementById('btn-s1').addEventListener('click', function() { showView('v-step2'); });
  document.getElementById('s2-back').addEventListener('click', function() { showView('v-step1'); });
  document.getElementById('btn-s2').addEventListener('click', function() { showView('v-step3'); });
  document.getElementById('s3-back').addEventListener('click', function() { showView('v-step2'); });
  document.getElementById('btn-s3').addEventListener('click', validateStats);
  document.getElementById('s4-back').addEventListener('click', function() { showView('v-step3'); });
  document.getElementById('btn-gen').addEventListener('click', generatePlan);

  // Opts
  setupOpts('og-goal', 'goal', checkStep2Valid);
  setupOpts('og-budget', 'budget', checkStep2Valid);
  setupOpts('og-loc', 'loc', checkStep2Valid);
  setupOpts('og-lvl', 'fitnessLvl', null);

  // Supplement toggle
  document.getElementById('tog-supp').addEventListener('click', function() {
    S.supp = !S.supp;
    document.getElementById('tog-track').classList.toggle('on', S.supp);
    document.getElementById('supp-sub').textContent = S.supp ? 'Whey protein, creatine etc.' : '100% natural food only';
  });

  // Dashboard tabs
  document.querySelectorAll('.tb').forEach(function(btn) {
    btn.addEventListener('click', function() { switchTab(btn.dataset.tab); });
  });
  document.querySelectorAll('.nb').forEach(function(btn) {
    btn.addEventListener('click', function() { switchTab(btn.dataset.tab); });
  });
}

// ── BOOT ──
window.addEventListener('DOMContentLoaded', function() {
  load();
  renderChars();
  wireEvents();

  setTimeout(function() {
    const splash = document.getElementById('v-splash');
    splash.style.opacity = '0';
    splash.style.transition = 'opacity .5s';
    setTimeout(function() {
      if (S.user && S.plan) { launchDash(); }
      else if (S.user)      { showView('v-step1'); }
      else                  { showView('v-login'); }
    }, 500);
  }, 2800);
});
</script>
</body>
</html>
