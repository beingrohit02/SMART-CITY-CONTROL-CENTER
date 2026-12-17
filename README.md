# SMART-CITY-CONTROL-CENTER
Smart City Center Control is an innovative platform designed to make urban management smarter, faster, and more efficient.
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="color-scheme" content="dark">
<meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; img-src data:; connect-src 'none'; form-action 'none'; base-uri 'none'">
<title>CityPulse AI · Greater Noida · Offline demo</title>
<style>
:root{--bg:#0b0e12;--surface:#13171d;--line:#282e37;--faint:#8693a5;--muted:#a4afbf;--fg:#f4f6fa;--gold:#ffd43b;--mono:Consolas,monospace;--accent:#ffd43b;font:15px/1.5 "Segoe UI",system-ui,sans-serif;background:var(--bg);color:var(--fg)}
*{box-sizing:border-box}
body,h1,h2,p,blockquote,figure{margin:0}
button,input,textarea,select{font:inherit;color:inherit}
button,a,select{cursor:pointer}
button{background:none;padding:0;border:none}
button:disabled{cursor:default;opacity:.35}
button:focus-visible,a:focus-visible,select:focus-visible,input:focus-visible,textarea:focus-visible{outline:3px solid #8ccfff;outline-offset:3px}
a{color:inherit;text-decoration:none}
.wrap{max-width:1540px;width:92%;margin:auto}
header{background:#101318;border-bottom:1px solid var(--line)}
.row,.brand,.btn,.kicker,.glyph,.mapLegend,header .wrap,.chip,.metric,.item,.label,.pager,.back,.mark{display:flex;align-items:center;gap:10px}
.between,header .wrap,.pager{justify-content:space-between}
header .wrap{height:72px}
svg{flex-shrink:0;display:block}
.brand{font-size:22px;letter-spacing:-.85px;font-weight:700}
.brand span{color:var(--gold)}
.mark{background:var(--gold);border-radius:10px;width:36px;height:36px;justify-content:center;color:#131516}
.city{border-left:1px solid #343a44;padding-left:20px;margin-left:12px;color:#b8c3d2;font-size:14px;gap:7px}
.btn,.chip{justify-content:center;gap:8px;font-weight:600;font-size:14px;white-space:nowrap;border-radius:9px;min-height:40px;padding:9px 15px;border:1px solid #373e49}
.btn:hover,.item:hover,.metric:hover,.back:hover{background:#20252d;color:white}
.btn.primary{background:var(--gold);border:1px solid var(--gold);color:#101317;font-weight:700}
.btn.primary:hover{background:#ffe577}
.btn.ghost{border:1px solid transparent;color:#bcc5d2}
.btn.square{padding:6px;min-height:32px;width:32px;border-radius:7px}
.chip{font:600 11px/1.4 "Segoe UI",sans-serif;text-transform:uppercase;letter-spacing:1.25px;color:var(--gold);background:#282517;border-color:#514522;min-height:28px;padding:5px 11px;border-radius:20px}
.dot{display:inline-block;border-radius:50%;width:7px;height:7px;background:currentColor;flex:none}
main{min-height:400px}
.intro{margin:28px 0 23px}
h1{font-weight:650;font-size:clamp(26px,2.35vw,36px);letter-spacing:-1.05px;line-height:1.23}
.intro p,.muted{color:var(--muted)}
.intro p{margin-top:5px;font-size:14px}
h2{font-weight:600;letter-spacing:-.35px;font-size:18px}
.metrics{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:14px;margin-bottom:21px}
.metric{border-radius:13px;border:1px solid var(--line);background:var(--surface);padding:15px 19px;gap:15px;text-align:left}
.metric[aria-pressed=true]{border-color:var(--accent);background:color-mix(in srgb,var(--accent) 7%,var(--surface))}
.metric strong{display:block;font-size:27px;line-height:1.17;letter-spacing:-.8px;font-weight:620;font-variant-numeric:tabular-nums}
.metric small{display:block;color:#b6c0ce;font-weight:500;font-size:13px;margin-bottom:2px}
.glyph{width:41px;height:41px;justify-content:center;border-radius:12px;color:var(--accent);background:color-mix(in srgb,var(--accent) 11%,#14171a);flex:none}
.grid{display:grid;grid-template-columns:minmax(0,1.34fr) minmax(415px,1fr);gap:20px;align-items:stretch}
.panel{background:var(--surface);border:1px solid var(--line);border-radius:16px;overflow:hidden;min-width:0}
.panelHead{padding:16px 21px;min-height:62px;border-bottom:1px solid var(--line)}
.panelHead svg,.kicker svg,.back svg{color:var(--muted)}
.kicker,.label{font-size:12px;color:var(--muted);gap:6px}
.mapPanel,.queue,.draftPanel{display:flex;flex-direction:column}
.map{position:relative;isolation:isolate;min-height:375px;flex:1;background:#1c232b;overflow:hidden}
.street{position:absolute;width:100%;height:100%;inset:0;z-index:-1}
.mapText{fill:#98a4b5;font:600 13px "Segoe UI",sans-serif;letter-spacing:1.9px;text-anchor:middle;paint-order:stroke;stroke:#1a2129;stroke-width:3px;stroke-linejoin:round}
.mapText .roadLabel{font:11px "Segoe UI",sans-serif;letter-spacing:1px;fill:#c4cbd4}
.pin{position:absolute;transform:translate(-50%,-50%);border:2px solid #12161c;color:#0e1216;display:grid;place-items:center;width:35px;height:35px;border-radius:50%;background:var(--accent);box-shadow:0 0 0 6px color-mix(in srgb,var(--accent) 18%,transparent),0 2px 8px #0009;transition:transform .15s}
.pin:hover,.pin:focus-visible,.pin.linked{transform:translate(-50%,-50%) scale(1.2);z-index:3;box-shadow:0 0 0 6px #ffffff45,0 2px 10px #0008}
.pin b{position:absolute;top:-7px;right:-10px;border:1px solid var(--accent);padding:1px 4px;border-radius:9px;font:12px var(--mono);background:#101317;color:white}
.mapLegend{border-top:1px solid var(--line);justify-content:center;gap:clamp(12px,1.8vw,27px);min-height:53px;padding:12px}
.mapLegend span,.priority{display:flex;align-items:center;gap:7px;font-size:12px;color:#c0c9d6}
.mapLegend .dot{background:var(--accent);width:8px;height:8px}
.north{position:absolute;right:15px;top:15px;display:grid;place-items:center;gap:1px;background:#0e1319dc;border:1px solid #47505b;border-radius:9px;width:34px;height:47px;font:11px var(--mono);color:#d8dee8}
.queue .panelHead{padding:12px 19px}
.search{display:flex;gap:7px;align-items:center;padding:6px 10px;border:1px solid #313944;border-radius:8px;background:#0e1116;color:var(--faint)}
.search input{background:none;border:0;outline:none;padding:0;width:125px;font-size:13px}
.search:focus-within{border-color:#c1c8d1}
.search input::placeholder{color:#93a0b1}
#queueList{flex:1}
.item{gap:13px;width:100%;text-align:left;border-bottom:1px solid var(--line);padding:14px 19px;min-height:76px}
.item:last-child{border:0}
.item .glyph{width:38px;height:38px;border-radius:10px}
.itemText{min-width:0;flex:1}
.itemText strong{font-size:15px;font-weight:600;display:block;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.itemText small{display:flex;align-items:center;gap:8px;color:var(--muted);margin-top:3px;font-size:12px}
.itemText small i{background:#5e6671;width:3px;height:3px;border-radius:100%}
.item>svg{color:var(--faint)}
.priority{color:var(--accent);font-weight:600;background:color-mix(in srgb,var(--accent) 9%,var(--surface));padding:4px 9px;border-radius:7px;font-size:12px}
.pager{border-top:1px solid var(--line);padding:10px 19px;min-height:53px;font-size:13px;color:var(--muted)}
.empty{margin:34px 20px;color:var(--muted)}
footer{margin:21px 0 0;padding:0 0 24px;color:#94a1b2;font-size:12px}
footer .row{gap:7px}
.mono{font-family:var(--mono);font-size:12px;letter-spacing:.6px}
.back{font-size:14px;margin-top:23px;color:#c4ccd8;gap:7px;width:fit-content;border-radius:4px}
.caseIntro{margin-top:15px;margin-bottom:24px}
.caseIntro p{gap:9px}
.caseIntro .priority{font-size:14px;padding:6px 13px}
.detail{grid-template-columns:minmax(0,1fr) minmax(0,1.15fr)}
.body{padding:21px 23px}
.label{font-weight:600;letter-spacing:1.4px;font-size:11px;text-transform:uppercase}
blockquote{font-size:18px;margin:10px 0 23px;padding-left:15px;border-left:3px solid var(--gold);white-space:pre-wrap;overflow-wrap:anywhere}
.facts{display:grid;grid-template-columns:1fr 1fr;gap:17px;border-top:1px solid var(--line);padding:18px 0 21px}
.facts strong{font-size:15px;display:block;margin-top:5px;font-weight:600}
.track{border-top:1px solid var(--line);padding-top:20px}
.steps{display:flex;justify-content:space-between;gap:9px;margin:16px 0 24px}
.stage{flex:1;color:#909db0;font-size:12px;border-top:4px solid #353b46;padding-top:8px}
.stage.done{border-color:#65ddb0;color:#88e8c3}
.stage.now{border-color:var(--gold);color:var(--gold);font-weight:600}
.draftPanel .body{display:flex;flex:1;flex-direction:column;gap:15px}
textarea,input[type=text],select{width:100%;background:#0d1116;border:1px solid #343c47;padding:10px 12px;border-radius:9px}
textarea{resize:vertical;line-height:1.62;min-height:100px}
#draft{flex:1;min-height:366px;color:#e3e9f0;padding:17px;font-size:15px}
.note{font-size:13px;color:var(--muted)}
#notice{position:fixed;bottom:22px;left:50%;transform:translateX(-50%);background:#edf2fa;color:#10171d;border-radius:9px;padding:12px 20px;font-weight:600;box-shadow:0 10px 30px #0008;z-index:10}
#notice:empty{display:none}
dialog{border:1px solid #3a434f;background:var(--surface);border-radius:16px;padding:0;color:var(--fg);width:min(520px,94vw);max-height:95dvh}
dialog::backdrop{background:#030508bd;backdrop-filter:blur(4px)}
form{display:grid;gap:16px}
form label{display:block;font-size:14px;font-weight:600}
form label :is(select,textarea,input){display:block;margin-top:6px;font-weight:400}
.pair{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.end{justify-content:flex-end}
@media(max-width:1110px){
.wrap{width:94%}.grid{gap:14px}.metric{gap:10px;padding:13px}.metrics{gap:9px}.map{min-height:330px}.item{padding:14px;gap:10px}.metric .glyph{width:34px;height:34px}.mapText{font-size:15px}.panelHead{padding:15px}
}
@media(max-width:920px){
.grid{grid-template-columns:1fr}.map{aspect-ratio:1.8;min-height:0;flex:auto}.metric{display:block;padding:13px 16px}.metric .glyph{display:none}.metric small{font-size:12px}.metric strong{font-size:23px}.city{margin-left:2px;padding-left:12px}.wrap{width:92%}.intro{margin:23px 0 19px}
}
@media(max-width:630px){
.brand{font-size:19px;gap:8px}.mark{width:31px;height:31px;border-radius:8px}.brand svg{width:23px}.city,.resetText,.footBrand,.subtitle,.legendTitle{display:none}.chip{font-size:9px;padding:4px 8px;letter-spacing:.9px;min-height:24px}.btn.ghost{padding:6px}.btn{font-size:13px;min-height:37px;padding:8px 11px}.wrap{width:93%}header .wrap{height:60px}.intro{gap:10px;align-items:center}h1{font-size:22px;line-height:1.2;letter-spacing:-.55px}.intro p{font-size:12px}.metrics{gap:5px;margin-bottom:14px}.metric{padding:10px 2px;text-align:center;border-radius:8px}.metric strong{font-size:20px}.metric small{font-size:clamp(9px,2.55vw,12px);white-space:nowrap}.panelHead,.queue .panelHead{min-height:52px;padding:10px 13px}h2{font-size:16px}.kicker{font-size:11px}.panel{border-radius:12px}.search input{width:95px}.map{aspect-ratio:1.3}.mapText{font-size:18px}.pin{width:27px;height:27px;box-shadow:0 0 0 4px color-mix(in srgb,var(--accent) 18%,transparent)}.pin svg{width:15px}.mapLegend{gap:13px;min-height:43px}.mapLegend span{font-size:11px}.north{right:7px;top:7px;transform:scale(.8);transform-origin:top right}.item{gap:10px;min-height:71px;padding:12px}.item .glyph{width:32px;height:32px}.itemText strong{font-size:14px}.itemText small{font-size:11px;gap:5px;flex-wrap:wrap}.item>svg{display:none}.priority{font-size:11px;padding:3px 6px}.body{padding:16px}.caseIntro{align-items:start;flex-direction:column-reverse}.caseIntro .priority{font-size:12px}.draftActions{display:grid;gap:14px}.pair{grid-template-columns:1fr}.stage{font-size:11px}#draft{min-height:352px}footer{margin-top:16px}.btn.primary{gap:5px}#notice{width:max-content;max-width:85vw}
}
@media(max-width:390px){h1{font-size:20px}.intro .btn{padding:7px}.chip .dot{display:none}.search input{width:74px}.mapLegend{gap:9px}.mapLegend span{gap:4px}.metric small{font-size:9px}.itemText small i{display:none}.itemText small{display:block}.itemText small span{display:block}}
@media(max-width:630px){
 .search input{width:66px}
 .itemText strong{white-space:normal;overflow-wrap:anywhere}
 .mapText .roadLabel{display:none}
}
</style>
</head>
<body>
<header><div class="wrap">
  <div class="row"><a class="brand" href="#overview" aria-label="CityPulse AI overview"><span class="mark" style="color:#131516" data-i="pulse" data-size="28"></span><div>CityPulse <span>AI</span></div></a>
  <span class="row city"><span data-i="location"></span>Greater Noida</span></div>
  <div class="row"><span class="chip"><i class="dot"></i>Offline demo</span><button id="reset" class="btn ghost" aria-label="Reset demo" title="Reset demo"><span data-i="reset"></span><span class="resetText">Reset demo</span></button></div>
</div></header>
<div class="wrap">
  <main id="app"></main>
  <footer class="row between"><div class="row"><span data-i="info" data-size="15"></span>Fictional reports only. Nothing is sent to a government portal. Reloading resets the demo.</div><span class="mono footBrand">GREATER NOIDA · IN</span></footer>
</div>
<div id="notice" role="status" aria-live="polite"></div>
<dialog id="add" aria-labelledby="newHeading">
 <div class="panelHead row between"><h2 id="newHeading">New demo report</h2><button class="btn square" data-close="add" aria-label="Close"><span data-i="close"></span></button></div>
 <form id="newForm" class="body">
   <p class="note">Use a fictional example. Leave out names, phone numbers and private addresses.</p>
   <label>Short title<input type="text" name="title" required maxlength="70" pattern=".*\S.*" placeholder="e.g. Broken streetlight" autofocus></label>
   <label>Area<select name="area"></select></label>
   <div class="pair"><label>Category<select name="category"></select></label><label>Priority<select name="priority"></select></label></div>
   <label>What happened?<textarea name="description" maxlength="550" required placeholder="Describe the issue and a nearby landmark."></textarea></label>
   <div class="row end"><button type="button" data-close="add" class="btn">Cancel</button><button class="btn primary" type="submit">Create demo report</button></div>
 </form>
</dialog>
<dialog id="resetAsk" aria-labelledby="resetHeading">
 <div class="body"><h2 id="resetHeading">Reset the demo?</h2><p class="muted" style="margin:12px 0 22px">This restores the eight sample reports and clears your local edits.</p>
 <div class="row end"><button data-close="resetAsk" class="btn">Cancel</button><button id="confirmReset" class="btn primary">Reset demo</button></div></div>
</dialog>
<template id="mapArt">
<svg class="street" viewBox="0 0 800 500" preserveAspectRatio="none" aria-hidden="true" xmlns="http://www.w3.org/2000/svg">
 <defs>
  <pattern id="blocks" width="143" height="109" patternTransform="rotate(-23)" patternUnits="userSpaceOnUse">
   <rect width="143" height="109" fill="#1a2028"/>
   <path fill="#222932" d="M1 2H42V34H1Z M47 2H96V34H47Z M1 41H67V71H1Z M71 41H96V71H71Z M103 0H141V60H103Z M103 66H141V107H103Z M2 77H96V107H2Z"/>
   <path stroke="#363e49" fill="none" stroke-width="1.3" d="M0 0H143V109H0ZM0 37H100V0M100 37V109M0 74H100M100 63H143M44 0V37M69 37V74M22 74V109M56 74V109M120 0V63"/>
   <path stroke="#303945" fill="none" stroke-width=".9" d="M20 0V37M70 0V37M0 55H69M100 85H143M0 90H100M84 37V74M100 33H143"/>
  </pattern>
  <pattern id="east" href="#blocks" patternTransform="rotate(31) scale(.88)"/>
  <pattern id="west" href="#blocks" patternTransform="rotate(7) scale(.8)"/>
  <path id="arteries" d="M-15 420L195 329Q249 307 303 310L445 310Q484 311 511 290L802 92M268 -25L430 284Q442 309 438 337L410 515M-12 116L138 135Q190 142 216 175L332 307L492 504M555 -10L457 172Q440 200 413 212L-12 376M-20 495L195 400L282 398L417 466L488 454L812 319"/>
  <path id="roads" d="M50 -15L31 124L120 254L80 366L138 512M156 0L138 135L281 116L318 69L422 20L539 36L606 82L799 205M238 0L223 121L254 156L322 134L404 87L498 150L618 228L750 487M-5 243L120 254L199 221L264 239L302 310L269 393L216 496M215 172L340 121L460 349L580 416L662 510M360 -15L408 76L516 132L630 211L695 318L817 270M150 135L103 213L189 329L195 400L299 507M-1 455L174 380L227 357L327 359L534 347L604 307L748 251L830 235M674 -10L628 96L549 238L503 302L554 376L600 524M735 0L705 63L676 126L753 179L820 137M350 86L370 57L441 45L501 -20M8 174L126 188L202 230L234 307L239 391M341 225L387 311L382 363L370 441L344 508M318 306L301 360M490 303L617 471L732 425L765 510M626 85L670 21L840 132"/>
 </defs>
 <rect width="800" height="500" fill="url(#blocks)"/>
 <path fill="url(#east)" d="M550 0H800V500H650L438 311L383 211L475 136Z"/>
 <path fill="url(#west)" d="M0 0H269L317 68L280 117L141 136L220 177L262 239L0 351Z"/>
 <g fill="#20362f" stroke="#2e4a40" stroke-width="2">
  <path d="M57 31L125 42L116 101L62 91Z M157 146L208 137L225 162L192 175Z M354 104L387 86L433 111L419 149L379 154Z M447 369L531 354L555 397L490 431L435 423Z M636 227L741 179L772 231L666 277Z M235 267L265 255L282 293L251 298Z M228 408L268 409L303 429L270 480L207 455Z M594 33L628 51L612 79L575 56Z"/>
 </g>
 <path d="M-20 41C120 77 32 160 69 232S102 289 53 340S56 419 2 510" fill="none" stroke="#214354" stroke-width="13"/>
 <use href="#roads" fill="none" stroke="#11171d" stroke-width="5"/>
 <use href="#roads" fill="none" stroke="#48525e" stroke-width="2.6"/>
 <use href="#arteries" fill="none" stroke="#10161d" stroke-width="10"/>
 <use href="#arteries" fill="none" stroke="#58616b" stroke-width="7"/>
 <use href="#arteries" fill="none" stroke="#333d48" stroke-width="2"/>
 <path d="M-15 420L195 329Q249 307 303 310L445 310Q484 311 511 290L802 92" fill="none" stroke="#b8a069" stroke-width="1.9"/>
 <circle cx="438" cy="310" r="13" fill="#24382f" stroke="#69717b" stroke-width="5"/>
 <g class="mapText">
   <text x="167" y="58">KNOWLEDGE PARK III</text>
   <text x="479" y="46">DELTA I</text>
   <text x="681" y="84">BETA II</text>
   <text x="285" y="179">GAMMA I</text>
   <text x="474" y="191">ALPHA I</text>
   <text x="655" y="293">ALPHA II</text>
   <text x="167" y="273">KP II</text>
   <text x="348" y="382">PARI CHOWK</text>
   <text x="189" y="470">OMEGA I</text>
   <text x="632" y="474">SECTOR 36</text>
   <text class="roadLabel" transform="translate(111 380) rotate(-23)">NOIDA EXPRESSWAY</text>
   <text class="roadLabel" transform="translate(562 246) rotate(-34)">SURAJPUR RD</text>
 </g>
</svg>
<div class="north">N<svg width="17" height="18" viewBox="0 0 18 20" aria-hidden="true"><path d="M9 0 1 19 9 14 17 19Z" fill="#f3f6fc"/><path d="M9 0 9 14 17 19Z" fill="#96a5b4"/></svg></div>
</template>
<script>
'use strict';
const $ = (selector) => document.querySelector(selector);
const paths = {
 pulse:'M1 12h5l3-8 5 16 3-8h6', location:'M20 10c0 5-8 12-8 12S4 15 4 10a8 8 0 1 1 16 0ZM15 10a3 3 0 1 1-6 0 3 3 0 1 1 6 0Z',
 reset:'M3 10a9 9 0 1 1 2 8M3 4v6h6', plus:'M12 5v14M5 12h14', close:'M6 6l12 12M18 6 6 18',
 grid:'M3 3h7v7H3ZM14 3h7v7h-7ZM3 14h7v7H3ZM14 14h7v7h-7Z',
 inbox:'M3 13l3-9h12l3 9v6H3ZM3 13h5l2 3h4l2-3h5', person:'M14 8a4 4 0 1 1-8 0 4 4 0 1 1 8 0ZM3 20v-1a5 5 0 0 1 5-5h3a5 5 0 0 1 5 5v1M16 10l2.3 2.3L22 8',
 clock:'M21 12a9 9 0 1 1-18 0 9 9 0 1 1 18 0ZM12 7v5l3 2',
 check:'M21 12a9 9 0 1 1-18 0 9 9 0 1 1 18 0ZM8 12l3 3 5-6',
 map:'M3 6l6-3 6 3 6-3v15l-6 3-6-3-6 3ZM9 3v15M15 6v15', list:'M4 6h.1M8 6h12M4 12h.1M8 12h12M4 18h.1M8 18h12',
 search:'M18 10.5a7.5 7.5 0 1 1-15 0 7.5 7.5 0 1 1 15 0ZM16 16l5 5',
 left:'M15 6l-6 6 6 6', right:'M9 6l6 6-6 6', back:'M20 12H4m7-7-7 7 7 7', arrow:'M4 12h16m-7-7 7 7-7 7',
 info:'M21 12a9 9 0 1 1-18 0 9 9 0 1 1 18 0ZM12 16v-5M12 7.5v.2',
 drop:'M12 2C10 6 5 10 5 14a7 7 0 0 0 14 0C19 10 14 6 12 2ZM8.5 14q0 3 3 3',
 bulb:'M9 17v-1C9 14 5 13 5 9a7 7 0 0 1 14 0c0 4-4 5-4 7v1ZM10 21h4',
 bin:'M3 6h18M9 6V3h6v3M5 6l1 15h12l1-15M10 10v7M14 10v7',
 road:'M7 3 3 21M17 3l4 18M12 4v3M12 11v3M12 18v3',
 car:'M3 11l3-6h12l3 6v7H3ZM3 11h18M5 18v2M19 18v2M7 14h1M16 14h1',
 drain:'M3 6q3-3 6 0t6 0t6 0M3 12q3-3 6 0t6 0t6 0M3 18q3-3 6 0t6 0t6 0',
 bolt:'M14 2 4 14h7l-1 8 10-12h-7Z',
 wind:'M3 8h10a3 3 0 1 0-3-3M2 12h17a2.5 2.5 0 1 0-2.5-2.5M4 16h8a3 3 0 1 1-3 3',
 file:'M5 3h9l5 5v13H5ZM14 3v6h5M9 13h6M9 17h5',
 copy:'M9 9h12v12H9ZM5 15H3V3h12v2', edit:'M4 20l4-1L21 6l-3-3L5 16ZM14 7l3 3'
};
function icon(name,size=18) {
 return '<svg width="'+size+'" height="'+size+'" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="'+paths[name]+'"/></svg>';
}
document.querySelectorAll('[data-i]').forEach(el=>el.innerHTML=icon(el.dataset.i,el.dataset.size||18));
const statuses = ['Reported','Assigned','In progress','Resolved'];
const filters = ['All reports',...statuses];
const filterColors = ['#ffd43b','#84b7ff','#b89bff','#ffaf5e','#61dfac'];
const filterIcons = ['grid','inbox','person','clock','check'];
const priorities = {Critical:'#ff7777',High:'#ffad5a',Medium:'#f6d65e',Low:'#62dcb3'};
// Schematic positions (percentages). No live geocoding or service connection.
const areas = {
 'Knowledge Park III':[20,23],'Alpha I':[58,47],'Pari Chowk':[46,64],
 'Beta II':[82,29],'Gamma I':[35,45],'Sector 36':[77,81],
 'Omega I':[25,82],'Delta I':[55,21]
};
const types = {
 'Water leakage':['drop','Water services'], 'Streetlight failure':['bulb','Street lighting'],
 'Traffic congestion':['car','Traffic management'], 'Garbage overflow':['bin','Waste collection'],
 'Road damage':['road','Road maintenance'], 'Drainage backup':['drain','Drainage services'],
 'Power outage':['bolt','Electricity services'], 'Air pollution':['wind','Air quality']
};
const examples = [
 ['Water leak near Gate 2',0,0,'High',0,'Water has been leaking from a pipe outside Gate 2 in Knowledge Park III since this morning. It is spreading across the footpath.'],
 ['Traffic signal stuck on red',2,2,'Critical',2,'The signal at the Pari Chowk crossing is stuck on red. Traffic is backing up in both lanes.'],
 ['Streetlights out near market',1,1,'Medium',1,'Three streetlights beside the Alpha I market have been out for two nights.'],
 ['Overflowing community bin',3,3,'Low',0,'The bin by the Beta II community centre is full. Waste has spilled onto the pavement.'],
 ['Pothole near bus stop',4,4,'High',2,'A pothole next to the Gamma I bus stop is forcing cyclists into the traffic lane.'],
 ['Blocked roadside drain',5,5,'Medium',1,'Rainwater has collected above a blocked drain near the Sector 36 park entrance.'],
 ['Power outage on Block A',6,6,'High',3,'The power supply to Block A in Omega I went out after the afternoon rain.'],
 ['Dust near construction site',7,7,'Medium',3,'Dust from a construction site is blowing across the walking track in Delta I.']
];
function seed(){
 return examples.map(([title,a,c,priority,step,description],i)=>({
   id:'GN-'+(1048-i),title,area:Object.keys(areas)[a],category:Object.keys(types)[c],priority,step,description
 }));
}
let reports=seed(), filter=0, page=0, query='', alertTimer;
const limit=5;
function escapeText(s){
 const el=document.createElement('span');el.textContent=s;return el.innerHTML.replaceAll('"','&quot;');
}
function notify(message){
 $('#notice').textContent=message;clearTimeout(alertTimer);
 alertTimer=setTimeout(()=>$('#notice').textContent='',3100);
}
function badge(p){
 return `<span class="priority" style="--accent:${priorities[p]}">${p}</span>`;
}
function matches(){
 return reports.filter(r=>(!filter||r.step===filter-1)&&
   [r.id,r.title,r.area,r.category,r.priority,statuses[r.step]].join(' ').toLowerCase().includes(query.trim().toLowerCase()));
}
function overview(){
 $('#app').innerHTML=`
 <div class="intro row between">
   <div><h1>Incident overview</h1><p>Greater Noida, Uttar Pradesh<span class="subtitle"> · Sample civic reports</span></p></div>
   <button class="btn primary" id="new">${icon('plus',19)} New report</button>
 </div>
 <div class="metrics" role="group" aria-label="Filter by report status">
 ${filters.map((f,i)=>`<button class="metric" style="--accent:${filterColors[i]}" data-filter="${i}" aria-pressed="${i===filter}">
 <span class="glyph">${icon(filterIcons[i],22)}</span><span><small>${f}</small><strong>${i?reports.filter(r=>r.step===i-1).length:reports.length}</strong></span></button>`).join('')}
 </div>
 <div class="grid">
   <section class="panel mapPanel" aria-label="Incident map">
    <div class="row between panelHead"><h2 class="row">${icon('map',19)} Incident map</h2><span class="kicker">Illustrative map</span></div>
    <div class="map">${$('#mapArt').innerHTML}<div id="pins"></div></div>
    <div class="mapLegend"><b class="kicker legendTitle">Priority</b>${Object.entries(priorities).map(([p,color])=>`<span style="--accent:${color}"><i class="dot"></i>${p}</span>`).join('')}</div>
   </section>
   <section class="panel queue">
    <div class="row between panelHead"><h2 class="row">${icon('list',20)} Report queue</h2>
     <label class="search">${icon('search',16)}<input type="search" id="search" aria-label="Search reports" placeholder="Search reports" maxlength="100"></label>
    </div>
    <div id="queueList"></div>
    <div class="pager"><span id="range" role="status"></span><div class="row">
     <button class="btn square" id="prev" aria-label="Previous reports">${icon('left',16)}</button>
     <button class="btn square" id="next" aria-label="Next reports">${icon('right',16)}</button>
    </div></div>
   </section>
 </div>`;
 if(matchMedia('(max-width:630px)').matches)$('#search').placeholder='Search';
 $('#search').value=query;
 $('#new').onclick=()=>$('#add').showModal();
 document.querySelectorAll('[data-filter]').forEach(btn=>btn.onclick=()=>{
   filter=Number(btn.dataset.filter);page=0;
   document.querySelectorAll('[data-filter]').forEach(b=>b.setAttribute('aria-pressed',b===btn?'true':'false'));
   redraw();
 });
 $('#search').oninput=e=>{query=e.target.value;page=0;redraw()};
 $('#prev').onclick=()=>{page--;redraw()};
 $('#next').onclick=()=>{page++;redraw()};
 redraw();
}
function redraw(){
 const items=matches();
 page=Math.max(0,Math.min(page,Math.ceil(items.length/limit)-1));
 const first=page*limit, rows=items.slice(first,first+limit);
 $('#prev').disabled=page===0;$('#next').disabled=first+limit>=items.length;
 $('#range').textContent=items.length?`${first+1}–${first+rows.length} of ${items.length} reports`:'0 reports';
 $('#queueList').innerHTML=rows.map(r=>`
  <a class="item" href="#report/${r.id}" style="--accent:${priorities[r.priority]}">
    <span class="glyph">${icon(types[r.category][0],20)}</span>
    <span class="itemText"><strong>${escapeText(r.title)}</strong>
    <small><span>${r.area}</span><i></i><span>${statuses[r.step]}</span></small></span>
    ${badge(r.priority)}${icon('right',16)}
  </a>`).join('')||'<p class="empty">No reports match. Try a different status or search term.</p>';
 const groups=new Map();
 for(const item of items){
   if(!groups.has(item.area))groups.set(item.area,[]);
   groups.get(item.area).push(item);
 }
 $('#pins').innerHTML=[...groups].map(([area,group])=>{
   const [x,y]=areas[area],r=group[0];
   const title=group.length>1?area+' · '+group.length+' reports':escapeText(r.title)+' · '+r.priority;
   return `<button class="pin" title="${title}" aria-label="${title}" style="left:${x}%;top:${y}%;--accent:${priorities[r.priority]}">${icon(types[r.category][0],18)}${group.length>1?'<b>'+group.length+'</b>':''}</button>`;
 }).join('');
 const pins=[...document.querySelectorAll('.pin')];
 [...groups].forEach(([area,group],i)=>{
   pins[i].onclick=()=>{
     if(group.length===1)location.hash='report/'+group[0].id;
     else {query=area;$('#search').value=area;page=0;redraw();$('#search').focus()}
   };
 });
 document.querySelectorAll('.item').forEach((el,i)=>{
   const pin=pins[[...groups.keys()].indexOf(rows[i].area)];
   for(const event of ['mouseenter','focus','mouseleave','blur'])el.addEventListener(event,()=>pin.classList.toggle('linked',event==='mouseenter'||event==='focus'));
 });
}
function makeDraft(r){
 return `Subject: ${r.title} — ${r.area}

Dear ${types[r.category][1].replace(/\b\w/g,letter=>letter.toUpperCase())} Team,

${r.description}

Please inspect the site and share a reference number so I can follow up.

Thank you,
A resident`;
}
function detail(r){
 const last=r.step===statuses.length-1;
 const actions=['Assign to team','Start work','Mark resolved'];
 $('#app').innerHTML=`
 <a class="back" href="#overview">${icon('back',17)} Back to overview</a>
 <div class="intro row between caseIntro"><div style="min-width:0;overflow-wrap:anywhere"><h1>${escapeText(r.title)}</h1>
 <p class="row"><span class="mono">${r.id}</span> · ${icon('location',15)} ${r.area}</p></div>${badge(r.priority)}</div>
 <div class="grid detail">
  <section class="panel"><div class="row between panelHead"><h2 class="row">${icon('inbox',20)} Incident details</h2>
  <span class="kicker" style="color:${filterColors[r.step+1]}"><i class="dot"></i>${statuses[r.step]}</span></div>
  <div class="body">
   <div class="label">Original report</div>
   <blockquote>${escapeText(r.description)}</blockquote>
   <div class="facts">
     <div><span class="label">Category</span><strong>${r.category}</strong></div>
     <div><span class="label">Suggested team</span><strong>${types[r.category][1]}</strong></div>
   </div>
   <div class="track"><div class="label">Demo progress</div><div class="steps">
    ${statuses.map((s,i)=>`<div class="stage ${r.step===i?'now':r.step>i?'done':''}">${s}</div>`).join('')}
   </div>
   ${last?`<div class="row" style="color:#75e8b9">${icon('check')} Resolved in this demo</div>`:`<button id="advance" class="btn primary">${actions[r.step]} ${icon('arrow')}</button>`}
   </div>
  </div>
  </section>
  <section class="panel draftPanel"><div class="row between panelHead"><h2 class="row">${icon('file',19)} Complaint draft</h2>
   <span class="kicker">Local template</span></div>
   <div class="body"><textarea id="draft" aria-label="Edit complaint draft" spellcheck="false"></textarea>
   <div class="row between draftActions"><p class="note">Edits leave the original report unchanged.</p>
    <button class="btn" id="copy">${icon('copy',16)} Copy draft</button></div>
   </div>
  </section>
 </div>`;
 $('#draft').value=r.draft??makeDraft(r);
 $('#draft').oninput=e=>{r.draft=e.target.value};
 $('#copy').onclick=async()=>{
   const draft=$('#draft');
   if(!draft.value.trim()){notify('The draft is empty.');return}
   try{await navigator.clipboard.writeText(draft.value);notify('Draft copied.')}
   catch{draft.focus();draft.select();notify('Text selected. Use your device’s Copy command.')}
 };
 if(!last)$('#advance').onclick=()=>{
   r.step++;filter=0;query='';page=0;detail(r);
   $('#advance')?.focus({preventScroll:true});
   notify('Demo status updated to '+statuses[r.step]+'.');
 };
}
function route(){
 const report=reports.find(r=>location.hash==='#report/'+r.id);
 if(report)detail(report);else overview();
 document.title=(report?report.title:'Incident overview')+' · CityPulse AI · Offline demo';
 window.scrollTo(0,0);
}
function setOptions(name,values) {
 const target=$('#newForm').elements.namedItem(name);
 for(const value of values)target.add(new Option(value,value));
}
setOptions('category',Object.keys(types));setOptions('area',Object.keys(areas));setOptions('priority',['Medium','Low','High','Critical']);
$('#newForm').onsubmit=e=>{
 e.preventDefault();
 const data=Object.fromEntries(new FormData(e.target));
 if(!data.description.trim()){e.target.elements.namedItem('description').focus();return}
 const id='GN-'+(1041+reports.length);
 reports.unshift({...data,title:data.title.trim(),description:data.description.trim(),step:0,id});
 filter=0;page=0;query='';$('#add').close();e.target.reset();location.hash='report/'+id;
};
document.querySelectorAll('[data-close]').forEach(el=>el.onclick=()=>document.getElementById(el.dataset.close).close());
$('#reset').onclick=()=>$('#resetAsk').showModal();
$('#confirmReset').onclick=()=>{
 reports=seed();page=0;query='';filter=0;$('#newForm').reset();$('#resetAsk').close();
 if(location.hash!=='#overview')location.hash='overview';else overview();
 notify('Sample reports restored.');
};
window.addEventListener('hashchange',route);route();
</script>
</body>
</html>
