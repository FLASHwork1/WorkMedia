<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#08080c">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<title>⚡ КУРЬЕР ВЕЙПОВ — Москва, СПб и другие города РФ · без паспорта</title>
<meta name="description" content="Курьер по Москве, Санкт-Петербургу и другим городам РФ. Без опыта, без паспорта, устройство за час, дорога оплачивается, смена 2–4 часа, от 10 000 ₽ за смену. Всё через Telegram.">
<style>
:root{
  --yellow:#ffd400;
  --yellow-hot:#ffe761;
  --red:#e10d1c;
  --red-deep:#8c0a14;
  --green:#3ddc84;
  --tg:#29a9eb;
  --tg-deep:#0d7fc0;
  --ink:#08080c;
  --panel:#14141c;
  --panel-2:#1b1b25;
  --line:#2e2e3d;
  --text:#f4f4f7;
  --muted:#a8a8b8;
  --pad:16px;
  --nav-h:52px;
}
*,*::before,*::after{box-sizing:border-box}

html{-webkit-text-size-adjust:100%;scroll-behavior:smooth}
body{
  margin:0;overflow-x:hidden;
  -webkit-tap-highlight-color:rgba(255,212,0,.22);
  background:
    radial-gradient(circle at 1px 1px, rgba(255,255,255,.06) 1px, transparent 0) 0 0/22px 22px,
    var(--ink);
  color:var(--text);
  font-family:"Inter","Helvetica Neue",Arial,"Segoe UI",sans-serif;
  font-size:16px;line-height:1.62;
  -webkit-font-smoothing:antialiased;
}
h1,h2,h3,h4{
  font-family:"Arial Black","Helvetica Neue",Impact,sans-serif;
  letter-spacing:-.02em;line-height:1.06;margin:0;overflow-wrap:break-word;
}
p{margin:0 0 11px}
ul{margin:8px 0 0;padding-left:20px}
li{margin-bottom:8px}
b,strong{color:#fff}
img,svg{max-width:100%}

#prog{
  position:fixed;top:0;left:0;height:4px;width:0;z-index:100;
  background:linear-gradient(90deg,var(--red),var(--yellow));
  box-shadow:0 0 14px var(--yellow);
  transition:width .08s linear;
}

.wrap{
  width:100%;max-width:1100px;margin:0 auto;
  padding-left:max(var(--pad), env(safe-area-inset-left));
  padding-right:max(var(--pad), env(safe-area-inset-right));
}

/* ─── молния ─── */
.bolt{
  display:inline-block;width:14px;height:23px;background:var(--yellow);
  clip-path:polygon(52% 0,100% 0,62% 40%,92% 40%,30% 100%,44% 56%,8% 56%);
  filter:drop-shadow(0 0 6px rgba(255,212,0,.8));
  flex:0 0 auto;
}

/* ═══════════ TOP CONTACT BAR ═══════════ */
.topcontact{
  position:relative;z-index:6;
  padding:10px 0 0;
}
.tg-link{
  display:inline-flex;align-items:center;gap:10px;
  text-decoration:none;
  background:linear-gradient(135deg,var(--tg),var(--tg-deep));
  color:#fff;
  padding:9px 16px 9px 11px;
  border:1px solid rgba(255,255,255,.28);
  box-shadow:4px 4px 0 rgba(0,0,0,.6),0 0 0 0 rgba(41,169,235,.6);
  font-family:"Arial Black",Impact,sans-serif;
  font-size:clamp(13px,3.6vw,15.5px);
  letter-spacing:.01em;text-transform:uppercase;
  transform:skewX(-8deg);
  transition:background .18s,transform .14s,box-shadow .14s;
  animation:tgPulse 2.4s ease-in-out infinite;
  max-width:100%;
}
.tg-link > *{transform:skewX(8deg)}
.tg-link:active{transform:skewX(-8deg) translate(3px,3px);box-shadow:1px 1px 0 rgba(0,0,0,.6)}
@keyframes tgPulse{
  0%,100%{box-shadow:4px 4px 0 rgba(0,0,0,.6),0 0 0 0 rgba(41,169,235,.65)}
  55%{box-shadow:4px 4px 0 rgba(0,0,0,.6),0 0 0 14px rgba(41,169,235,0)}
}
.tg-logo{
  flex:0 0 auto;width:30px;height:30px;border-radius:50%;
  background:#fff;display:grid;place-items:center;
  box-shadow:0 2px 8px rgba(0,0,0,.35);
  animation:tgSpin 5s linear infinite;
}
.tg-logo svg{width:19px;height:19px;display:block}
@keyframes tgSpin{
  0%,80%{transform:rotate(0)}
  90%{transform:rotate(-18deg)}
  100%{transform:rotate(0)}
}
.tg-handle{
  display:inline-block;position:relative;
  animation:handleGlow 2.4s ease-in-out infinite;
}
@keyframes handleGlow{
  0%,100%{text-shadow:0 0 0 rgba(255,255,255,0)}
  50%{text-shadow:0 0 14px rgba(255,255,255,.95),0 0 26px rgba(41,169,235,.9)}
}
.tg-live{
  flex:0 0 auto;width:7px;height:7px;border-radius:50%;background:#7dffb0;
  box-shadow:0 0 0 0 rgba(125,255,176,.8);
  animation:tgLive 1.4s infinite;
}
@keyframes tgLive{
  70%{box-shadow:0 0 0 8px rgba(125,255,176,0)}
  100%{box-shadow:0 0 0 0 rgba(125,255,176,0)}
}
.tg-copy{
  flex:0 0 auto;background:rgba(0,0,0,.3);border:1px solid rgba(255,255,255,.4);
  color:#fff;font-family:"Arial Black",Impact,sans-serif;font-size:10px;
  letter-spacing:.08em;text-transform:uppercase;
  padding:5px 8px;cursor:pointer;line-height:1;
  transition:background .16s,color .16s;
}
.tg-copy:active{background:#fff;color:var(--tg-deep)}

/* ═══════════ HERO ═══════════ */
.hero{
  position:relative;overflow:hidden;
  padding:20px 0 36px;
  background:
    radial-gradient(circle at 15% 0%, rgba(225,13,28,.55), transparent 65%),
    radial-gradient(circle at 95% 100%, rgba(255,212,0,.20), transparent 55%),
    linear-gradient(160deg,#1e0509,#08080c 70%);
}
.fx-rays{
  position:absolute;inset:-45%;z-index:0;pointer-events:none;
  background:repeating-conic-gradient(from 0deg at 50% 50%,
    rgba(255,212,0,.08) 0deg 1deg, transparent 1deg 8deg);
  animation:spin 110s linear infinite;
}
.fx-streaks{
  position:absolute;inset:-30%;z-index:0;pointer-events:none;
  background:repeating-linear-gradient(112deg,
    rgba(255,255,255,.09) 0 2px, transparent 2px 86px);
  animation:streakMove 1.9s linear infinite;opacity:.5;
}
.fx-streaks.fast{
  background:repeating-linear-gradient(112deg,
    rgba(255,212,0,.26) 0 1px, transparent 1px 240px);
  animation-duration:.85s;opacity:.75;
}
@keyframes spin{to{transform:rotate(360deg)}}
@keyframes streakMove{to{transform:translate(-86px,0)}}

.fx-bolts{position:absolute;inset:0;z-index:1;pointer-events:none;overflow:hidden}
.fl-bolt{
  position:absolute;
  background:linear-gradient(180deg,#fff 0%,var(--yellow) 55%,#ffa800 100%);
  clip-path:polygon(52% 0,100% 0,62% 40%,92% 40%,30% 100%,44% 56%,8% 56%);
  filter:drop-shadow(0 0 10px rgba(255,212,0,.9));
  opacity:0;animation:boltFlash 7s infinite;
}
@keyframes boltFlash{
  0%,84%,100%{opacity:0;transform:scale(.85)}
  86%{opacity:1;transform:scale(1.12)}
  88%{opacity:.2;transform:scale(1)}
  90%{opacity:1;transform:scale(1.04)}
  93%{opacity:.45}
  95%{opacity:0;transform:scale(.95)}
}
.fl-bolt:nth-child(n+4){display:none}
.fx-arc{display:none}

.hero-speedbar{
  position:absolute;left:0;right:0;bottom:0;height:10px;z-index:4;
  background:repeating-linear-gradient(115deg,var(--yellow) 0 16px,#0a0a0f 16px 32px);
  background-size:46px 100%;
  animation:stripe 1.1s linear infinite;
  box-shadow:0 0 18px rgba(255,212,0,.55);
}
@keyframes stripe{to{background-position:46px 0}}

.hero-in{position:relative;z-index:5}

.kicker{
  display:inline-flex;align-items:center;gap:8px;
  background:var(--red);color:#fff;font-weight:800;font-size:10.5px;
  letter-spacing:.1em;text-transform:uppercase;padding:8px 12px;
  box-shadow:4px 4px 0 rgba(0,0,0,.6);
  animation:kickerGlow 3s ease-in-out infinite;max-width:100%;
}
@keyframes kickerGlow{
  0%,100%{box-shadow:4px 4px 0 rgba(0,0,0,.6),0 0 0 rgba(225,13,28,0)}
  50%{box-shadow:4px 4px 0 rgba(0,0,0,.6),0 0 22px rgba(225,13,28,.85)}
}

.hero h1{
  margin:20px 0 14px;
  font-size:clamp(36px,11.5vw,92px);
  text-transform:uppercase;
  text-shadow:3px 3px 0 var(--red-deep),8px 8px 0 rgba(0,0,0,.4);
  animation:flicker 9s infinite;
}
@keyframes flicker{
  0%,88%,100%{opacity:1}
  89%{opacity:.5}
  90%{opacity:1}
  93%{opacity:.74}
  94%{opacity:1}
}
.hl{color:var(--yellow);text-shadow:3px 3px 0 #6d1200,8px 8px 0 rgba(0,0,0,.4)}
.outline{color:transparent;-webkit-text-stroke:1.8px var(--yellow);text-shadow:none}

.lead{font-size:16.5px;color:#e6e6ee;margin-bottom:0}
.lead b{color:var(--yellow)}

/* ─── паспорт: зачёркнутый стикер ─── */
.nopass{
  display:inline-flex;align-items:center;gap:9px;margin:16px 0 0;
  background:var(--yellow);color:#000;
  font-family:"Arial Black",Impact,sans-serif;
  font-size:clamp(15px,4.2vw,20px);text-transform:uppercase;letter-spacing:-.01em;
  padding:9px 14px;transform:rotate(-2deg) skewX(-6deg);
  box-shadow:5px 5px 0 rgba(0,0,0,.65),0 0 24px rgba(255,212,0,.5);
  animation:stampIn .7s cubic-bezier(.2,1.5,.4,1) .2s both;
}
.nopass > *{transform:skewX(6deg)}
.nopass s{text-decoration-thickness:3px;text-decoration-color:var(--red);opacity:.72}
@keyframes stampIn{from{opacity:0;transform:rotate(-8deg) skewX(-6deg) scale(.8)}to{opacity:1;transform:rotate(-2deg) skewX(-6deg) scale(1)}}

/* ─── статы ─── */
.stats{display:grid;gap:9px;margin-top:24px}
.stat{
  display:grid;grid-template-columns:auto 1fr;align-items:center;gap:14px;
  background:rgba(0,0,0,.55);border-left:4px solid var(--yellow);
  padding:11px 14px;
}
.stat b{
  font-family:"Arial Black",Impact,sans-serif;
  font-size:28px;line-height:1;color:var(--yellow);
}
.stat small{
  font-size:11.5px;letter-spacing:.05em;text-transform:uppercase;
  color:var(--muted);line-height:1.3;
}
.stat.hot{border-left-color:var(--red)}
.stat.hot b{color:#ff6b70}

/* ─── CTA ─── */
.hero-cta{display:grid;gap:10px;margin-top:22px}
.btn{
  display:inline-flex;align-items:center;justify-content:center;gap:9px;
  font-family:"Arial Black",Impact,sans-serif;
  font-size:16px;text-transform:uppercase;letter-spacing:.02em;
  text-decoration:none;border:0;cursor:pointer;
  padding:17px 22px;min-height:56px;
  transition:transform .14s,box-shadow .14s,background .16s;
  position:relative;
}
.btn-yellow{background:var(--yellow);color:#000;box-shadow:6px 6px 0 var(--red-deep)}
.btn-yellow:active{transform:translate(4px,4px);box-shadow:2px 2px 0 var(--red-deep)}
.btn-tg{background:linear-gradient(135deg,var(--tg),var(--tg-deep));color:#fff;box-shadow:6px 6px 0 rgba(0,0,0,.7)}
.btn-tg:active{transform:translate(4px,4px);box-shadow:2px 2px 0 rgba(0,0,0,.7)}
.btn-line{background:transparent;color:var(--yellow);box-shadow:inset 0 0 0 2px var(--yellow)}
.btn-line:active{background:var(--yellow);color:#000}
.btn-red{background:var(--red);color:#fff;box-shadow:6px 6px 0 #000}
.btn-red:active{transform:translate(4px,4px);box-shadow:2px 2px 0 #000}
.btn-flash{animation:btnFlash 2.2s ease-in-out infinite}
@keyframes btnFlash{
  0%,100%{box-shadow:6px 6px 0 rgba(0,0,0,.7),0 0 0 0 rgba(41,169,235,.55)}
  60%{box-shadow:6px 6px 0 rgba(0,0,0,.7),0 0 0 18px rgba(41,169,235,0)}
}
.tg-icon{font-size:15px;line-height:1}

/* ─── NAV ─── */
nav.chips{
  position:sticky;top:0;z-index:60;
  background:rgba(8,8,12,.97);
  backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);
  border-bottom:1px solid var(--line);
}
nav.chips .wrap{
  display:flex;gap:7px;overflow-x:auto;padding-top:8px;padding-bottom:8px;
  scrollbar-width:none;-webkit-overflow-scrolling:touch;scroll-snap-type:x proximity;
  -webkit-mask-image:linear-gradient(90deg,transparent 0,#000 10px,#000 calc(100% - 22px),transparent 100%);
  mask-image:linear-gradient(90deg,transparent 0,#000 10px,#000 calc(100% - 22px),transparent 100%);
}
nav.chips .wrap::-webkit-scrollbar{display:none}
nav.chips a{
  flex:0 0 auto;scroll-snap-align:center;
  color:var(--muted);text-decoration:none;
  font-size:11.5px;font-weight:800;letter-spacing:.05em;text-transform:uppercase;
  padding:9px 13px;border:1px solid var(--line);
  transition:color .16s,background .16s,border-color .16s;
  white-space:nowrap;min-height:38px;display:flex;align-items:center;
}
nav.chips a:active,nav.chips a.on{color:#000;background:var(--yellow);border-color:var(--yellow)}

main{padding:6px 0 24px}

.sec{padding:38px 0 6px;scroll-margin-top:calc(var(--nav-h) + 8px)}
.sec-head{display:flex;align-items:flex-start;gap:11px;margin-bottom:10px}
.num{
  font-family:"Arial Black",Impact,sans-serif;font-size:12.5px;color:#000;
  background:var(--yellow);padding:5px 9px;flex:0 0 auto;margin-top:4px;
}
.sec-head h2{font-size:clamp(19px,5.4vw,32px);text-transform:uppercase}
.sec-head h2 em{color:var(--yellow);font-style:normal}
.sub{color:var(--muted);font-size:14.5px;margin:0 0 18px}

/* ─── сетки ─── */
.grid{display:grid;gap:13px}
.g2,.g3,.g4{grid-template-columns:1fr}

.card{
  background:linear-gradient(160deg,var(--panel),var(--panel-2));
  border:1px solid var(--line);border-top:3px solid var(--yellow);
  padding:17px 17px 18px;transition:border-color .16s,transform .16s;
}
.card:active{border-color:var(--yellow)}
.card h3{margin:0 0 9px;font-size:15px;text-transform:uppercase}
.card p:last-child{margin-bottom:0}
.card .tag{
  display:inline-block;font-size:10px;font-weight:800;letter-spacing:.11em;
  text-transform:uppercase;color:var(--yellow);margin-bottom:8px;
}
.card .big{
  font-family:"Arial Black",Impact,sans-serif;
  font-size:38px;line-height:.9;color:var(--yellow);display:block;margin-bottom:6px;
}
.card.red{border-top-color:var(--red)}
.card.red h3{color:#ff8f93}
.card.red .tag,.card.red .big{color:#ff6b70}
.card.green{border-top-color:var(--green)}
.card.green h3{color:#8ff0bb}
.card.green .tag,.card.green .big{color:var(--green)}
.card.gold{
  border-top-color:var(--yellow);
  background:linear-gradient(160deg,rgba(255,212,0,.14),rgba(20,20,28,.9));
  box-shadow:inset 0 0 0 1px rgba(255,212,0,.3);
}

/* ─── цепочка шагов ─── */
.chain{display:grid;gap:11px;grid-template-columns:1fr}
.step{
  background:linear-gradient(160deg,#1a1a24,#101018);
  border:1px solid var(--line);border-left:4px solid var(--yellow);
  padding:16px 16px 15px;
  display:grid;grid-template-columns:auto 1fr;gap:13px;align-items:start;
}
.step .sn{
  font-family:"Arial Black",Impact,sans-serif;font-size:34px;
  color:rgba(255,212,0,.28);line-height:.8;
}
.step h3{margin:0 0 6px;font-size:14.5px;text-transform:uppercase}
.step p{margin:0;font-size:14.5px;color:#dcdce6}

/* ─── оплата ─── */
.pay{
  background:linear-gradient(160deg,#1b1b26,#0e0e14);
  border:1px solid var(--line);border-left:4px solid var(--yellow);
  padding:20px 18px;position:relative;overflow:hidden;
}
.pay::after{
  content:"";position:absolute;right:-26px;bottom:-30px;width:86px;height:140px;
  background:rgba(255,212,0,.09);
  clip-path:polygon(52% 0,100% 0,62% 40%,92% 40%,30% 100%,44% 56%,8% 56%);
}
.pay .sum{
  font-family:"Arial Black",Impact,sans-serif;
  font-size:clamp(44px,13vw,84px);line-height:.85;color:var(--yellow);
  text-shadow:3px 3px 0 var(--red-deep),7px 7px 0 rgba(0,0,0,.5);
  transform:skewX(-6deg);
}
.pay .what{
  font-size:11px;font-weight:800;letter-spacing:.11em;text-transform:uppercase;
  color:var(--muted);margin-top:10px;
}
.paylist{list-style:none;padding:0;margin:0;display:grid;gap:9px}
.paylist li{
  display:flex;gap:11px;align-items:center;
  background:var(--panel);border:1px solid var(--line);border-left:3px solid var(--yellow);
  padding:12px 14px;font-size:14.5px;font-weight:800;color:#e8e8f0;
}
.paylist i{
  font-style:normal;flex:0 0 auto;width:9px;height:15px;background:var(--yellow);
  clip-path:polygon(52% 0,100% 0,62% 40%,92% 40%,30% 100%,44% 56%,8% 56%);
}

/* ─── города ─── */
.city{
  position:relative;overflow:hidden;padding:22px 20px;
  border:1px solid var(--line);isolation:isolate;
  transition:transform .18s;
}
.city::before{
  content:"";position:absolute;inset:0;z-index:-1;
  background:linear-gradient(135deg,rgba(225,13,28,.7),rgba(20,20,28,.4));
}
.city.spb::before{background:linear-gradient(135deg,rgba(11,79,158,.75),rgba(20,20,28,.4))}
.city.rf::before{background:linear-gradient(135deg,rgba(140,140,160,.55),rgba(20,20,28,.4))}
.city::after{
  content:"";position:absolute;inset:0;z-index:-1;opacity:.3;
  background:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='90' height='90'%3E%3Ccircle cx='45' cy='45' r='30' fill='none' stroke='%23fff' stroke-opacity='.25' stroke-width='3'/%3E%3C/svg%3E") 0 0/110px;
}
.city h3{
  font-size:clamp(22px,6vw,34px);text-transform:uppercase;color:#fff;margin-bottom:7px;
  text-shadow:2px 2px 0 rgba(0,0,0,.45);
}
.city p{font-size:13.5px;font-weight:700;color:rgba(255,255,255,.92);margin:0}
.city .tag{
  display:inline-block;margin-top:11px;padding:5px 11px;
  background:rgba(0,0,0,.42);border:1px solid rgba(255,255,255,.4);
  font-size:10px;font-weight:900;letter-spacing:.1em;text-transform:uppercase;color:#fff;
}
.city:active{transform:scale(.99)}

.city-wide{grid-column:1/-1}
.city .cities-in{
  display:flex;flex-wrap:wrap;gap:7px;margin-top:12px;
}
.city .cities-in span{
  padding:5px 10px;background:rgba(0,0,0,.38);
  border:1px solid rgba(255,255,255,.28);
  font-size:11px;font-weight:800;letter-spacing:.04em;
  text-transform:uppercase;color:#fff;
}

/* ─── таймлайн ─── */
.timeline{border:1px solid var(--line);background:var(--panel);overflow:hidden}
.tl{
  display:grid;grid-template-columns:1fr auto;
  grid-template-areas:"time dur" "body body";
  gap:3px 12px;padding:13px 15px;
  border-bottom:1px solid rgba(255,255,255,.07);
}
.tl:last-child{border-bottom:0}
.tl .t{grid-area:time;font-family:"Arial Black",Impact,sans-serif;font-size:14px;color:#fff;white-space:nowrap}
.tl .m{grid-area:dur;font-family:"Arial Black",Impact,sans-serif;font-size:13px;color:var(--yellow);text-align:right}
.tl .b{grid-area:body;font-size:14.5px;color:#e4e4ec}
.tl.head{display:none}
.tl.work{border-left:4px solid var(--yellow)}
.tl.dm{border-left:4px solid var(--red)}
.tl.prime{
  background:linear-gradient(90deg,rgba(255,212,0,.22),rgba(225,13,28,.1));
  border-left:4px solid var(--yellow);
  animation:pulse 3.6s ease-in-out infinite;
}
@keyframes pulse{
  0%,100%{box-shadow:inset 0 0 0 rgba(255,212,0,0)}
  50%{box-shadow:inset 0 0 34px rgba(255,212,0,.26)}
}
.tl.total{background:#000;border-top:3px solid var(--yellow);border-left:4px solid var(--yellow)}
.tl.total .t{font-size:12px;color:var(--yellow);letter-spacing:.06em}
.tl.total .m{color:var(--yellow)}

/* ─── KPI ─── */
.kpi{
  background:linear-gradient(160deg,#1b1b26,#0e0e14);
  border:1px solid var(--line);
  padding:15px 16px 14px;
  display:grid;grid-template-columns:auto 1fr;gap:6px 14px;align-items:center;
  position:relative;overflow:hidden;
}
.kpi::after{
  content:"";position:absolute;right:-22px;bottom:-22px;width:64px;height:100px;
  background:rgba(255,212,0,.09);
  clip-path:polygon(52% 0,100% 0,62% 40%,92% 40%,30% 100%,44% 56%,8% 56%);
}
.kpi .n{font-family:"Arial Black",Impact,sans-serif;font-size:24px;color:var(--yellow);line-height:1}
.kpi .lbl{font-size:13.5px;color:#dcdce6;line-height:1.3}
.kpi .note{grid-column:2;font-size:12px;color:#8b8b9a;line-height:1.3}

/* ─── выноски ─── */
.callout{font-size:14.5px;padding:14px 16px;margin-top:15px;
  background:linear-gradient(90deg,rgba(225,13,28,.16),transparent);
  border-left:4px solid var(--red);
}
.callout b{color:var(--yellow)}
.shift{font-size:14.5px;padding:14px 16px;margin-top:15px;
  background:linear-gradient(90deg,rgba(255,212,0,.14),transparent);
  border-left:4px solid var(--yellow);
}

/* ─── FAQ ─── */
details{
  background:var(--panel);border:1px solid var(--line);border-left:4px solid var(--yellow);
  transition:border-color .16s;
}
details+details{margin-top:9px}
details[open]{border-color:var(--yellow)}
summary{
  cursor:pointer;list-style:none;padding:15px 16px;min-height:52px;
  display:flex;justify-content:space-between;align-items:center;gap:12px;
  font-family:"Arial Black",Impact,sans-serif;font-size:13.5px;
  text-transform:uppercase;letter-spacing:-.01em;
}
summary::-webkit-details-marker{display:none}
summary::after{
  content:"+";font-family:"Arial Black",Impact,sans-serif;font-size:22px;
  color:var(--yellow);flex:0 0 auto;transition:transform .28s;
}
details[open] summary::after{transform:rotate(45deg)}
details .ans{padding:0 16px 16px;font-size:14.5px;color:#dcdce6}
details .ans p:last-child{margin:0}

/* ─── форма ─── */
.form-box{
  background:linear-gradient(160deg,#14141c,#0d0d13);
  border:1px solid var(--line);border-top:4px solid var(--yellow);
  padding:20px 17px 22px;
  box-shadow:0 0 0 1px rgba(255,212,0,.12),0 20px 50px rgba(0,0,0,.6);
}
.field{margin-bottom:13px}
.field>label{
  display:block;font-size:10.5px;font-weight:900;letter-spacing:.11em;
  text-transform:uppercase;margin-bottom:6px;color:var(--muted);
}
.field input[type=text],.field select{
  width:100%;padding:14px 15px;min-height:54px;
  background:#000;color:#fff;
  border:1px solid var(--line);border-left:3px solid var(--yellow);
  font-family:inherit;font-size:16px;font-weight:700;outline:none;
  -webkit-appearance:none;appearance:none;
  transition:border-color .16s,box-shadow .16s;
}
.field select{
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='16' height='16' viewBox='0 0 16 16'%3E%3Cpath d='M3 6l5 5 5-5' stroke='%23ffd400' stroke-width='2.4' fill='none' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E");
  background-repeat:no-repeat;background-position:right 15px center;padding-right:42px;
}
.field input:focus,.field select:focus{border-color:var(--yellow);box-shadow:0 0 0 2px rgba(255,212,0,.25)}
.field input.err,.field select.err{border-left-color:var(--red);background:#1a0509}
.field input::placeholder{color:#66667a}
.field.check{display:flex;gap:11px;align-items:flex-start;margin:4px 0 18px}
.field.check input{
  appearance:none;-webkit-appearance:none;width:26px;height:26px;flex:0 0 auto;margin:0;
  border:2px solid var(--yellow);background:transparent;cursor:pointer;position:relative;
}
.field.check input:checked{background:var(--yellow)}
.field.check input:checked::after{
  content:"";position:absolute;left:6px;top:2px;width:8px;height:14px;
  border:solid #000;border-width:0 2.5px 2.5px 0;transform:rotate(43deg);
}
.field.check label{
  font-size:12px;font-weight:600;color:var(--muted);line-height:1.45;
  text-transform:none;letter-spacing:0;margin:0;cursor:pointer;padding-top:2px;
}
.form-msg{
  margin-top:14px;padding:14px 15px;font-size:14.5px;font-weight:800;
  display:none;line-height:1.45;
}
.form-msg.ok{
  display:block;background:rgba(61,220,132,.16);
  border-left:4px solid var(--green);color:#d7ffe9;
  animation:pop .4s cubic-bezier(.2,1.5,.4,1);
}
.form-msg.bad{
  display:block;background:rgba(225,13,28,.18);
  border-left:4px solid var(--red);color:#ffd3d5;
  animation:shake .4s;
}
@keyframes pop{from{transform:scale(.95);opacity:0}to{transform:scale(1);opacity:1}}
@keyframes shake{0%,100%{transform:translateX(0)}20%{transform:translateX(-7px)}45%{transform:translateX(6px)}70%{transform:translateX(-3px)}}

/* ─── telegram-панель ─── */
.tg-panel{
  background:linear-gradient(160deg,#0d1820,#0a0f14);
  border:1px solid var(--line);border-top:4px solid var(--tg);
  padding:16px 15px 17px;
}
.tg-top{display:flex;align-items:center;gap:11px;padding-bottom:13px;border-bottom:1px solid var(--line)}
.tg-ava{
  width:42px;height:42px;flex:0 0 auto;border-radius:50%;
  background:linear-gradient(135deg,var(--tg),var(--tg-deep));
  display:grid;place-items:center;
  box-shadow:0 0 0 2px rgba(41,169,235,.35),0 6px 16px rgba(0,0,0,.5);
}
.tg-bolt{
  width:11px;height:19px;background:#fff;
  clip-path:polygon(52% 0,100% 0,62% 40%,92% 40%,30% 100%,44% 56%,8% 56%);
}
.tg-name{font-family:"Arial Black",Impact,sans-serif;font-size:13.5px;text-transform:uppercase;letter-spacing:-.01em}
.tg-status{font-size:11px;font-weight:700;color:var(--muted);display:flex;align-items:center;gap:6px;margin-top:2px}
.tg-status i{width:7px;height:7px;border-radius:50%;background:var(--green);flex:0 0 auto;animation:tgLive 1.4s infinite}
.tg-msgs{display:grid;gap:7px;padding:14px 0 0}
.tg-msg{
  font-size:13.5px;line-height:1.45;padding:9px 12px;max-width:88%;
  border-radius:12px;
}
.tg-msg.in{
  background:var(--panel-2);color:#e4e4ec;
  border-bottom-left-radius:4px;justify-self:start;
}
.tg-msg.out{
  background:linear-gradient(135deg,rgba(41,169,235,.9),rgba(13,127,192,.95));
  color:#fff;border-bottom-right-radius:4px;justify-self:end;
}
.tg-copy-inline{
  display:block;font-family:"Arial Black",Impact,sans-serif;
  font-size:clamp(17px,5vw,23px);letter-spacing:.01em;
  color:var(--tg);text-decoration:none;margin-top:14px;
  word-break:break-all;
}
.tg-copy-inline:active{color:#fff}

/* ─── footer ─── */
footer{
  margin-top:40px;padding:34px 0 calc(46px + env(safe-area-inset-bottom));
  border-top:5px solid var(--yellow);
  background:linear-gradient(180deg,#0d0d13,#000);
}
footer h3{font-size:13px;text-transform:uppercase;letter-spacing:.09em;color:var(--yellow);margin:0 0 11px}
footer p{font-size:14px;color:var(--muted)}
.foot-note{font-size:12px;color:#6d6d7c;margin-top:18px}

/* ─── sticky CTA ─── */
.bottombar{
  position:fixed;left:0;right:0;bottom:0;z-index:70;
  display:flex;gap:9px;padding:10px 12px calc(10px + env(safe-area-inset-bottom));
  background:rgba(8,8,12,.96);
  backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);
  border-top:3px solid var(--tg);
  transform:translateY(120%);transition:transform .34s cubic-bezier(.2,.8,.3,1);
}
.bottombar.show{transform:translateY(0)}
.bottombar .btn{flex:1;padding:14px 10px;min-height:50px;font-size:13px}

/* ═══════════ ПЛАНШЕТ ═══════════ */
@media (min-width:560px){
  :root{--pad:20px}
  .g3,.g4{grid-template-columns:repeat(2,1fr)}
  .stats{grid-template-columns:repeat(2,1fr)}
  .hero-cta{grid-template-columns:1fr 1fr;max-width:540px}
}

/* ═══════════ ДЕСКТОП ═══════════ */
@media (min-width:760px){
  :root{--pad:22px;--nav-h:60px}
  body{font-size:16.5px}

  .topcontact{padding:14px 0 0}
  .tg-link{font-size:15.5px;padding:10px 18px 10px 12px;gap:12px;transform:skewX(-10deg)}
  .tg-logo{width:34px;height:34px}
  .tg-logo svg{width:22px;height:22px}

  .hero{padding:34px 0 56px}
  .kicker{font-size:12px;letter-spacing:.16em;padding:9px 16px;transform:skewX(-10deg)}
  .hero h1{
    font-size:clamp(44px,8vw,92px);
    transform:skewX(-6deg);
    text-shadow:5px 5px 0 var(--red-deep),13px 13px 0 rgba(0,0,0,.45);
  }
  .hl{text-shadow:5px 5px 0 #6d1200,13px 13px 0 rgba(0,0,0,.45)}
  .outline{-webkit-text-stroke:2.5px var(--yellow)}
  .nopass{font-size:20px;padding:11px 18px;margin-top:20px}
  .lead{font-size:18px;max-width:640px}
  .hero-speedbar{height:14px}
  .fl-bolt:nth-child(n+4){display:block}
  .fx-arc{
    display:block;position:absolute;inset:0;z-index:2;width:100%;height:100%;
    pointer-events:none;opacity:.55;
  }
  .fx-arc path{
    fill:none;stroke:var(--yellow);stroke-width:2.5;
    stroke-dasharray:70 220;stroke-dashoffset:0;
    filter:drop-shadow(0 0 8px rgba(255,212,0,.95));
    animation:arcRun 2.4s linear infinite;
    vector-effect:non-scaling-stroke;
  }
  @keyframes arcRun{to{stroke-dashoffset:-1450}}

  .stats{display:flex;flex-wrap:wrap;gap:14px;margin-top:30px}
  .stat{
    display:block;min-width:158px;padding:14px 20px 16px;
    border-left-width:5px;transform:skewX(-8deg);
  }
  .stat b{display:block;font-size:33px;transform:skewX(8deg)}
  .stat small{display:block;margin-top:7px;transform:skewX(8deg)}

  nav.chips .wrap{padding-top:10px;padding-bottom:10px;gap:8px;-webkit-mask-image:none;mask-image:none}
  nav.chips a{font-size:12px;padding:7px 13px;min-height:0;display:block}
  nav.chips a:hover{color:var(--yellow);border-color:var(--yellow)}

  .sec{padding:52px 0 10px}
  .sec-head{gap:15px;margin-bottom:12px}
  .num{font-size:14px;padding:6px 11px;transform:skewX(-10deg);margin-top:5px}
  .sec-head h2{transform:skewX(-4deg)}
  .sub{font-size:15.5px;margin-bottom:22px}

  .grid{gap:16px}
  .g2{grid-template-columns:repeat(2,1fr)}
  .g3{grid-template-columns:repeat(3,1fr)}
  .g4{grid-template-columns:repeat(4,1fr)}
  .card{padding:20px 22px 22px;border-top-width:4px}
  .card:hover{transform:translateY(-3px);box-shadow:0 16px 34px rgba(0,0,0,.5);border-color:var(--yellow)}
  .card h3{font-size:16px}
  .card .big{font-size:46px}

  .chain{grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:14px}
  .step{display:block;padding:22px 20px 20px}
  .step .sn{font-size:44px;margin-bottom:6px}
  .step h3{font-size:15.5px}
  .step p{font-size:15px}

  .timeline{overflow:visible}
  .tl{
    display:grid;grid-template-columns:130px 60px 1fr;
    grid-template-areas:"time dur body";align-items:center;gap:14px;padding:14px 18px;
  }
  .tl .t{font-size:14.5px}
  .tl .m{font-size:14px;text-align:center}
  .tl .b{font-size:15px}
  .tl.head{
    display:grid;background:#000;padding:11px 18px;
    font-size:11px;letter-spacing:.13em;text-transform:uppercase;
    color:var(--muted);font-weight:800;
  }
  .tl.head .t,.tl.head .m{font-family:inherit;font-size:11px;color:var(--muted);text-align:left}

  .pay{padding:26px 24px}
  .pay .sum{font-size:clamp(56px,7vw,84px)}
  .shift,.callout{padding:16px 20px;margin-top:18px;font-size:15.5px}

  .kpi{display:block;padding:18px 18px 16px}
  .kpi .n{font-size:29px}
  .kpi .lbl{margin-top:8px;font-size:13.5px}
  .kpi .note{margin-top:6px;font-size:12.5px}

  .city{padding:28px 24px}
  .form-box{padding:28px 26px 30px}
  .tg-panel{padding:20px 20px 22px}
  .tg-msgs{padding-top:18px}
  .tg-msg{font-size:14px}

  .bottombar{display:none}
}

/* очень маленькие экраны */
@media (max-width:360px){
  :root{--pad:12px}
  .hero h1{font-size:clamp(31px,10.5vw,44px)}
  .kicker{font-size:9.5px;padding:7px 10px;letter-spacing:.06em}
  .sec-head h2{font-size:18px}
  .card{padding:15px}
  .tl{padding:12px 13px}
  .tg-link{font-size:11.5px;padding:8px 11px 8px 9px;gap:8px}
  .tg-logo{width:25px;height:25px}
  .tg-logo svg{width:16px;height:16px}
  .tg-copy{display:none}
}

@media (prefers-reduced-motion:reduce){
  *{animation:none!important;transition:none!important}
  html{scroll-behavior:auto}
  .fx-bolts,.fx-streaks.fast{display:none}
}

@media print{
  body{background:#fff;color:#111}
  nav.chips,#prog,.fx-rays,.fx-streaks,.fx-bolts,.fx-arc,.hero-speedbar,.bottombar,.topcontact{display:none!important}
  .hero{background:#fff;color:#111;border-bottom:4px solid #c99f00;padding:20px 0}
  .hero h1{text-shadow:none;color:#111;animation:none;font-size:34px;transform:none}
  .outline{-webkit-text-stroke:1.5px #c99f00;color:transparent}
  .lead,.stat small,.sub{color:#333}
  .stat{background:#f6f6f6;border-left-color:#c99f00;transform:none;display:block}
  .stat b{color:#a37d00;transform:none}
  .card,.kpi,.timeline,.step,.pay,.form-box,details,.tg-panel{background:#fff;border-color:#ccc}
}
</style>
</head>
<body>

<div id="prog"></div>

<!-- ══════════ HERO ══════════ -->
<header class="hero">
  <div class="fx-rays"></div>
  <div class="fx-streaks"></div>
  <div class="fx-streaks fast"></div>

  <div class="fx-bolts">
    <span class="fl-bolt" style="left:7%;top:14%;width:18px;height:30px;animation-delay:0s"></span>
    <span class="fl-bolt" style="left:76%;top:8%;width:22px;height:38px;animation-delay:1.6s"></span>
    <span class="fl-bolt" style="left:88%;top:58%;width:13px;height:22px;animation-delay:3.1s"></span>
    <span class="fl-bolt" style="left:38%;top:3%;width:13px;height:22px;animation-delay:3.8s"></span>
    <span class="fl-bolt" style="left:22%;top:70%;width:18px;height:30px;animation-delay:4.6s"></span>
    <span class="fl-bolt" style="left:60%;top:76%;width:22px;height:38px;animation-delay:5.4s"></span>
    <span class="fl-bolt" style="left:93%;top:22%;width:11px;height:18px;animation-delay:2.1s"></span>
    <span class="fl-bolt" style="left:48%;top:46%;width:10px;height:17px;animation-delay:6.2s"></span>
  </div>

  <svg class="fx-arc" viewBox="0 0 1200 420" preserveAspectRatio="none" aria-hidden="true">
    <path d="M-40 330 L150 250 L108 288 L300 190 L258 232 L430 150 L390 190 L580 100
             L540 142 L720 62 L682 104 L880 26 L840 68 L1060 0 L1030 22 L1240 -30"></path>
  </svg>

  <div class="wrap hero-in">

    <!-- ═══ контакт в шапке ═══ -->
    <div class="topcontact">
      <a class="tg-link" href="https://t.me/VAPES_FLAS" target="_blank" rel="noopener">
        <span class="tg-logo" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M21.9 4.3 2.9 11.6c-1.1.4-1.1 1.1-.2 1.4l4.8 1.5 1.8 5.6c.2.6.4.8.8.8.4 0 .6-.2.8-.4l2.3-2.2 4.7 3.5c.9.5 1.5.2 1.7-.8l3.1-14.4c.3-1.2-.4-1.8-1.8-1.3Zm-4.6 3.9-7.6 6.9-.3 3.1-1.4-4.4 9.3-5.6Z" fill="#29a9eb"/>
          </svg>
        </span>
        <span class="tg-live" aria-hidden="true"></span>
        <span>Пиши в Telegram: <span class="tg-handle">@VAPES_FLAS</span></span>
        <button class="tg-copy" type="button" id="copyHandle" aria-label="Скопировать @VAPES_FLAS">копировать</button>
      </a>
    </div>

    <div class="kicker" style="margin-top:20px"><span class="bolt"></span><span>Москва · СПб · другие города РФ</span></div>

    <h1><span class="hl">КУРЬЕР</span><br>ВЕЙПОВ<br><span class="outline">ЗА 30 МИНУТ</span></h1>

    <div class="nopass"><s>Паспорт</s><span>не нужен ⚡</span></div>

    <p class="lead" style="margin-top:16px">
      Опыт не нужен. Устройство за час.<br><b>Смена 2–4 часа. От 10 000 ₽.</b> Всё в Telegram.
    </p>

    <div class="hero-cta">
      <a href="https://t.me/VAPES_FLAS" target="_blank" rel="noopener" class="btn btn-tg btn-flash"><span class="tg-icon">✈</span> Написать в Telegram</a>
      <a href="#terms" class="btn btn-line">Условия</a>
    </div>

    <div class="stats">
      <div class="stat"><b>10 000 ₽</b><small>фикс за смену</small></div>
      <div class="stat"><b>2–4 ч</b><small>длительность</small></div>
      <div class="stat"><b>1 день</b><small>оформление</small></div>
      <div class="stat hot"><b>0 ₽</b><small>дорога</small></div>
    </div>
  </div>

  <div class="hero-speedbar"></div>
</header>

<!-- ══════════ NAV ══════════ -->
<nav class="chips">
  <div class="wrap">
    <a href="#terms">Условия</a>
    <a href="#pay">Оплата</a>
    <a href="#start">Старт</a>
    <a href="#cities">Города</a>
    <a href="#numbers">Цифры</a>
    <a href="#faq">Вопросы</a>
    <a href="#apply">Заявка</a>
  </div>
</nav>

<main class="wrap">

<!-- 01 -->
<section class="sec" id="terms">
  <div class="sec-head">
    <span class="num">01</span>
    <h2>Устройство за <em>1 час</em><br>и 10 тысяч рублей <em>за 2 часа</em> доставки</h2>
  </div>
  <p class="sub">Всё, что важно, — здесь. Остальное не спрятано.</p>

  <div class="grid g3">
    <div class="card">
      <span class="tag">01</span>
      <h3>Без опыта</h3>
      <p>Маршрут показываем за 20 минут перед первой сменой.</p>
    </div>

    <div class="card gold">
      <span class="tag">02 · главное</span>
      <h3 style="color:#000">Без паспорта</h3>
      <p style="color:#2a2a12">Только телефон и 18+. Всё.</p>
    </div>

    <div class="card">
      <span class="tag">03</span>
      <h3>Устройство за 1 час</h3>
      <p>Написал в Telegram — через час уже на линии.</p>
    </div>

    <div class="card">
      <span class="tag">04</span>
      <h3>Дорога — за наш счёт</h3>
      <p>Метро, транспорт, такси по маршруту. Чек — деньги в тот же день.</p>
    </div>

    <div class="card">
      <span class="tag">05</span>
      <h3>2 часа — 10 000 ₽</h3>
      <p>Короткая смена — и деньги за неё уже твои.</p>
    </div>

    <div class="card">
      <span class="tag">06</span>
      <h3>Фикс 10 000 ₽</h3>
      <p>Не зависит от числа заказов и погоды.</p>
    </div>
  </div>

  <div class="callout">
    <b>Без паспорта</b> — это не оговорка. Для выхода нужны телефон и возраст 18+.
    Всё остальное оформляем на месте, за один визит.
  </div>
</section>

<!-- 02 -->
<section class="sec" id="pay">
  <div class="sec-head"><span class="num">02</span><h2>Сколько <em>платим</em></h2></div>
  <p class="sub">Ставка фиксированная. Не сделка, не проценты — сумма за выход.</p>

  <div class="grid g2">
    <div class="pay">
      <div class="sum">10 000 ₽</div>
      <div class="what">Фикс за смену · выплата в день выхода</div>
      <a href="https://t.me/VAPES_FLAS" target="_blank" rel="noopener" class="btn btn-tg" style="margin-top:18px;width:100%"><span class="tg-icon">✈</span> Написать в Telegram</a>
    </div>

    <ul class="paylist">
      <li><i></i>Фикс, а не сделка</li>
      <li><i></i>Дорога — за наш счёт</li>
      <li><i></i>Выплата в день смены</li>
      <li><i></i>Бонус за скорость</li>
      <li><i></i>Смена до 4 часов — по желанию</li>
    </ul>
  </div>

  <div class="timeline" style="margin-top:18px">
    <div class="tl head"><span class="t">Когда</span><span class="m">₽</span><span class="b">Что происходит с деньгами</span></div>

    <div class="tl work">
      <span class="t">Выход</span><span class="m">10 000</span>
      <span class="b">Пришёл на смену — ставка уже твоя, независимо от числа заказов</span>
    </div>

    <div class="tl work">
      <span class="t">Дорога</span><span class="m">+ чек</span>
      <span class="b">Метро, наземный транспорт, такси по маршруту — компенсируем полностью</span>
    </div>

    <div class="tl prime">
      <span class="t">Конец смены</span><span class="m">выплата</span>
      <span class="b">⚡ Перевод на карту или наличными в точке — в тот же день</span>
    </div>

    <div class="tl dm">
      <span class="t">Бонус</span><span class="m">+ к ставке</span>
      <span class="b">Довёз раньше окна и клиент доволен — доплата сверху. Не обязаловка</span>
    </div>

    <div class="tl total">
      <span class="t">ИТОГО</span><span class="m">10 000 ₽+</span>
      <span class="b">Фикс + дорога + бонус за скорость</span>
    </div>
  </div>
</section>

<!-- 03 -->
<section class="sec" id="start">
  <div class="sec-head"><span class="num">03</span><h2>Старт за <em>один час</em></h2></div>
  <p class="sub">Четыре шага. От сообщения до первой выплаты.</p>

  <div class="chain">
    <div class="step">
      <div class="sn">1</div>
      <div>
        <h3>Сообщение в Telegram</h3>
        <p>Имя и город. Две минуты.</p>
      </div>
    </div>
    <div class="step">
      <div class="sn">2</div>
      <div>
        <h3>Ответ в чате</h3>
        <p>Куратор пишет в течение часа, уточняет город, район и время.</p>
      </div>
    </div>
    <div class="step">
      <div class="sn">3</div>
      <div>
        <h3>Выход</h3>
        <p>В тот же день — первая смена с наставником.</p>
      </div>
    </div>
    <div class="step">
      <div class="sn">4</div>
      <div>
        <h3>Оплата</h3>
        <p>В тот же день, на карту или наличными.</p>
      </div>
    </div>
  </div>

  <div class="shift">
    <b>Почему так быстро:</b> собирать нечего — заказ уже готов и лежит в точке.
    Тебе нужно только забрать и отдать. Маршрут показываем один раз, дальше — сам.
  </div>
</section>

<!-- 04 -->
<section class="sec" id="cities">
  <div class="sec-head"><span class="num">04</span><h2>Где <em>работаем</em></h2></div>
  <p class="sub">Москва, Санкт-Петербург и другие города РФ. Стартуешь с точки рядом с домом.</p>

  <div class="grid g2">
    <div class="city">
      <h3>Москва</h3>
      <p>Все округа · 12 точек у метро</p>
      <span class="tag">Смены 9:00 — 22:00</span>
    </div>
    <div class="city spb">
      <h3>Санкт-Петербург</h3>
      <p>5 районов · центр и Приморский</p>
      <span class="tag">Смены 10:00 — 21:00</span>
    </div>

    <div class="city rf city-wide">
      <h3>Другие города РФ</h3>
      <p>Подключаем новые города постоянно. Напиши свой — скажем, есть ли там смены сейчас.</p>
      <div class="cities-in">
        <span>Екатеринбург</span>
        <span>Новосибирск</span>
        <span>Казань</span>
        <span>Нижний Новгород</span>
        <span>Краснодар</span>
        <span>Ростов-на-Дону</span>
        <span>Самара</span>
        <span>и другие</span>
      </div>
      <span class="tag">График — по городу</span>
    </div>
  </div>

  <div class="shift">
    <b>Нет твоего города в списке?</b> Это не отказ — просто напиши его в Telegram,
    и мы ответим, когда там появятся точки и смены.
  </div>
</section>

<!-- 05 -->
<section class="sec" id="numbers">
  <div class="sec-head"><span class="num">05</span><h2>Что <em>по цифрам</em></h2></div>
  <p class="sub">План на день. Без гонки — но и без простоя.</p>

  <div class="grid g4">
    <div class="kpi"><div class="n">10 000 ₽</div><div class="lbl">гарантированная ставка</div><div class="note">за любую смену</div></div>
    <div class="kpi"><div class="n">1 час</div><div class="lbl">на устройство</div><div class="note">от сообщения до линии</div></div>
    <div class="kpi"><div class="n">2–4 ч</div><div class="lbl">длительность смены</div><div class="note">выбираешь сам</div></div>
    <div class="kpi"><div class="n">0 ₽</div><div class="lbl">расходы на дорогу</div><div class="note">чеки возвращаем</div></div>
    <div class="kpi"><div class="n">8–15</div><div class="lbl">доставок за смену</div><div class="note">по району</div></div>
    <div class="kpi"><div class="n">100%</div><div class="lbl">ставка не падает</div><div class="note">даже если заказов меньше</div></div>
    <div class="kpi"><div class="n">18+</div><div class="lbl">единственное требование</div><div class="note">и телефон</div></div>
    <div class="kpi" style="border-color:var(--yellow)"><div class="n">10+</div><div class="lbl">городов РФ в работе</div><div class="note">список растёт</div></div>
  </div>

  <div class="callout">
    <b>Цифры — наши внутренние условия.</b> «Фикс» означает, что ставка не зависит от количества заказов.
    «2–4 часа» — границы смены, точное время согласуем в чате.
  </div>
</section>

<!-- 06 -->
<section class="sec" id="faq">
  <div class="sec-head"><span class="num">06</span><h2>Вопросы <em>коротко</em></h2></div>
  <p class="sub">Без воды. Один вопрос — один ответ.</p>

  <details open>
    <summary>Паспорт правда не нужен?</summary>
    <div class="ans"><p>Да. Достаточно телефона и возраста 18+.</p></div>
  </details>

  <details>
    <summary>А в моём городе есть работа?</summary>
    <div class="ans"><p>Точно есть в Москве и Санкт-Петербурге, и список городов постоянно растёт. Напиши свой город в Telegram — ответим, открыты ли там смены сейчас или когда появятся.</p></div>
  </details>

  <details>
    <summary>Что за товар вожу?</summary>
    <div class="ans"><p>Легальные вейпы и расходники 18+ из лицензированных точек. Заказ собирает склад — ты только забираешь и отдаёшь.</p></div>
  </details>

  <details>
    <summary>Опыт нужен?</summary>
    <div class="ans"><p>Нет. Маршрут показываем перед первой сменой, дальше — сам.</p></div>
  </details>

  <details>
    <summary>Как связаться, если не люблю звонки?</summary>
    <div class="ans"><p>Всё общение — только в Telegram: <b>@VAPES_FLAS</b>. Ни звонков, ни СМС: заявка, вопросы, оформление и выплата согласуются в чате.</p></div>
  </details>

  <details>
    <summary>Когда деньги?</summary>
    <div class="ans"><p>В день смены: перевод на карту или наличными в точке.</p></div>
  </details>

  <details>
    <summary>Можно ли больше 4 часов?</summary>
    <div class="ans"><p>Максимум смены — 4 часа. Хочешь больше — берёшь вторую смену в другой день.</p></div>
  </details>

  <details>
    <summary>Если станет меньше заказов — ставка упадёт?</summary>
    <div class="ans"><p>Нет. Ставка фиксированная: выходишь — получаешь 10 000 ₽ независимо от числа доставок.</p></div>
  </details>
</section>

<!-- 07 -->
<section class="sec" id="apply">
  <div class="sec-head"><span class="num">07</span><h2>Напиши <em>в Telegram</em></h2></div>
  <p class="sub">Ответим в течение часа. Мест на неделю ограничено. Без звонков — только чат.</p>

  <div class="grid g2">
    <div class="tg-panel">
      <div class="tg-top">
        <div class="tg-ava"><span class="tg-bolt"></span></div>
        <div>
          <div class="tg-name">Flash Delivery · Куратор</div>
          <div class="tg-status"><i></i>онлайн · отвечает за минуты</div>
        </div>
      </div>
      <div class="tg-msgs">
        <div class="tg-msg in">Привет! Хочу на смену в Москве</div>
        <div class="tg-msg out">Привет! Отлично, берём ⚡ Напиши район и удобные часы — свободные смены ещё есть</div>
        <div class="tg-msg in">ЮЗАО, после 18:00</div>
        <div class="tg-msg out">Есть. Первая смена — сегодня, 10 000 ₽ фикс. Оформлю за час, паспорт не нужен</div>
      </div>
      <a href="https://t.me/VAPES_FLAS" target="_blank" rel="noopener" class="tg-copy-inline">@VAPES_FLAS</a>
      <a href="https://t.me/VAPES_FLAS" target="_blank" rel="noopener" class="btn btn-tg" style="width:100%;margin-top:12px"><span class="tg-icon">✈</span> Открыть чат</a>
    </div>

    <div>
      <form class="form-box" id="jobForm" novalidate>
        <div class="field">
          <label for="name">Имя</label>
          <input type="text" id="name" name="name" placeholder="Как тебя зовут" required autocomplete="given-name" enterkeyhint="next">
        </div>

        <div class="field">
          <label for="contact">Твой Telegram-ник</label>
          <input type="text" id="contact" name="contact" placeholder="@username" required autocomplete="off" enterkeyhint="next">
        </div>

        <div class="field">
          <label for="city">Город</label>
          <select id="city" name="city" required>
            <option value="">Выбери</option>
            <option value="moscow">Москва</option>
            <option value="spb">Санкт-Петербург</option>
            <option value="ekb">Екатеринбург</option>
            <option value="nsk">Новосибирск</option>
            <option value="kzn">Казань</option>
            <option value="nnv">Нижний Новгород</option>
            <option value="krd">Краснодар</option>
            <option value="rnd">Ростов-на-Дону</option>
            <option value="sam">Самара</option>
            <option value="other">Другой город РФ</option>
          </select>
        </div>

        <div class="field">
          <label for="shift">Смена</label>
          <select id="shift" name="shift">
            <option value="2">2 часа</option>
            <option value="3">3 часа</option>
            <option value="4">4 часа</option>
          </select>
        </div>

        <div class="field check">
          <input type="checkbox" id="agree" required>
          <label for="agree">Мне 18+, согласен на обработку данных и сообщение куратора в Telegram.</label>
        </div>

        <button type="submit" class="btn btn-red" style="width:100%"><span class="tg-icon">✈</span> Отправить в Telegram</button>
        <div class="form-msg" id="formMsg" role="status" aria-live="polite"></div>
      </form>

      <div class="shift" style="margin-top:16px">
        <b>Документов для старта — ноль.</b> Ни паспорта, ни резюме, ни справок. Связь — только в чате.
      </div>
    </div>
  </div>
</section>

</main>

<footer>
  <div class="wrap">
    <h3>⚡ Запомни одну фразу</h3>
    <p>Сообщение в Telegram → ответ в течение часа → первая смена сегодня → фикс 10 000 ₽ в тот же день. Дорога — за наш счёт, паспорт — не нужен, звонков — нет.</p>
    <p class="foot-note">Flash Delivery · Москва, Санкт-Петербург и другие города РФ · @VAPES_FLAS · 18+ · Демо-страница: заявки не уходят на сервер</p>
  </div>
</footer>

<div class="bottombar" id="bottombar">
  <a href="https://t.me/VAPES_FLAS" target="_blank" rel="noopener" class="btn btn-tg"><span class="tg-icon">✈</span> @VAPES_FLAS</a>
  <a href="#faq" class="btn btn-line">Вопросы</a>
</div>

<script>
var TG = '@VAPES_FLAS';
var TG_URL = 'https://t.me/VAPES_FLAS';

var prog = document.getElementById('prog');
var raf = false;
function upd(){
  var d = document.documentElement;
  var max = d.scrollHeight - d.clientHeight;
  prog.style.width = (max > 0 ? (d.scrollTop / max) * 100 : 0) + '%';
  raf = false;
}
window.addEventListener('scroll', function(){
  if(!raf){ raf = true; requestAnimationFrame(upd); }
}, {passive:true});
window.addEventListener('resize', upd);
upd();

/* ─── копирование ника ─── */
var copyBtn = document.getElementById('copyHandle');
copyBtn.addEventListener('click', function(ev){
  ev.preventDefault();
  ev.stopPropagation();
  var done = function(){
    var old = copyBtn.textContent;
    copyBtn.textContent = 'скопировано';
    setTimeout(function(){ copyBtn.textContent = old; }, 1600);
  };
  if(navigator.clipboard && navigator.clipboard.writeText){
    navigator.clipboard.writeText(TG).then(done).catch(done);
  } else {
    var ta = document.createElement('textarea');
    ta.value = TG;
    ta.style.position = 'fixed';
    ta.style.opacity = '0';
    document.body.appendChild(ta);
    ta.select();
    try{ document.execCommand('copy'); }catch(e){}
    document.body.removeChild(ta);
    done();
  }
});

/* ─── sticky CTA ─── */
var bottombar = document.getElementById('bottombar');
var applySec = document.getElementById('apply');
var barTick = false;
function barUpd(){
  if(barTick) return;
  barTick = true;
  requestAnimationFrame(function(){
    var r = applySec.getBoundingClientRect();
    var formVisible = r.top < window.innerHeight * 0.9;
    if(window.scrollY > 420 && !formVisible) bottombar.classList.add('show');
    else bottombar.classList.remove('show');
    barTick = false;
  });
}
window.addEventListener('scroll', barUpd, {passive:true});
barUpd();

/* ─── активный чип ─── */
var chips = Array.prototype.slice.call(document.querySelectorAll('nav.chips a'));
var secs = chips.map(function(a){ return document.querySelector(a.getAttribute('href')); });
var chipTick = false;
function chipUpd(){
  if(chipTick) return;
  chipTick = true;
  requestAnimationFrame(function(){
    var idx = 0;
    for(var i = 0; i < secs.length; i++){
      if(secs[i] && secs[i].getBoundingClientRect().top < window.innerHeight * 0.42) idx = i;
    }
    chips.forEach(function(a,i){ a.classList.toggle('on', i === idx); });
    var act = chips[idx];
    if(act){
      var box = act.parentNode;
      var want = act.offsetLeft - (box.clientWidth - act.offsetWidth) / 2;
      if(Math.abs(box.scrollLeft - want) > 40) box.scrollTo({left:want, behavior:'smooth'});
    }
    chipTick = false;
  });
}
window.addEventListener('scroll', chipUpd, {passive:true});

/* ─── форма ─── */
var form = document.getElementById('jobForm');
var msg = document.getElementById('formMsg');
var nameI = document.getElementById('name');
var contactI = document.getElementById('contact');
var cityS = document.getElementById('city');
var agree = document.getElementById('agree');
var btn = form.querySelector('button[type=submit]');

function show(text, kind){
  msg.textContent = text;
  msg.className = 'form-msg ' + kind;
  msg.scrollIntoView({behavior:'smooth', block:'nearest'});
}
function mark(el, bad){ el.classList.toggle('err', bad); }

form.addEventListener('submit', function(e){
  e.preventDefault();
  var name = nameI.value.trim();
  var contact = contactI.value.trim();
  var okContact = /^@[A-Za-z0-9_]{4,32}$/.test(contact);

  mark(nameI, name.length < 2);
  mark(contactI, !okContact);
  mark(cityS, !cityS.value);

  if(name.length < 2) return show('Напиши имя.', 'bad');
  if(!okContact) return show('Укажи Telegram-ник вида @username.', 'bad');
  if(!cityS.value) return show('Выбери город.', 'bad');
  if(!agree.checked) return show('Подтверди 18+ и согласие на обработку.', 'bad');

  btn.disabled = true;
  btn.textContent = 'Отправляем…';

  setTimeout(function(){
    form.reset();
    btn.disabled = false;
    btn.innerHTML = '<span class="tg-icon">✈</span> Отправить в Telegram';
    show('⚡ Готово, ' + name + '! Куратор ' + TG + ' напишет тебе в Telegram в течение часа.', 'ok');
    bottombar.classList.remove('show');
  }, 900);
});

[nameI, contactI, cityS].forEach(function(el){
  el.addEventListener('input', function(){ mark(el, false); });
  el.addEventListener('change', function(){ mark(el, false); });
});

/* ─── плавные якоря ─── */
document.querySelectorAll('a[href^="#"]').forEach(function(a){
  a.addEventListener('click', function(ev){
    var id = a.getAttribute('href');
    if(id.length < 2) return;
    var t = document.querySelector(id);
    if(!t) return;
    ev.preventDefault();
    var navH = document.querySelector('nav.chips').offsetHeight || 0;
    window.scrollTo({top: t.getBoundingClientRect().top + window.scrollY - navH - 6, behavior:'smooth'});
    if(id === '#apply') setTimeout(function(){ nameI.focus({preventScroll:true}); }, 700);
  });
});
</script>

</body>
</html>
