<!doctype html><html><head><meta charset=utf8><meta name=viewport content="width=device-width,initial-scale=1,viewport-fit=cover"><style>:root{color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}html{scroll-padding-top:env(safe-area-inset-top,0px)}body{margin:0;padding:0;font:14px -apple-system,BlinkMacSystemFont,sans-serif;background:#fff;color:#000}img{max-width:100%}[hidden]:not([hidden=until-found i]){display:none!important}</style></head><body>
<title>GéoStatLab USTHB</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap">
<style>
/* Layout : barre noire collante avec jauge violette, colonne centrée, rail de chapitres numérotés à droite ; panneaux arrondis à lueur violette */
:root {
  color-scheme: dark;
  --bg: #07060c; --surface: #100d1a; --surface-2: #17122a; --ink: #ede9f8; --muted: #9b93b8; --line: #271f40;
  --edge: #392d63; --hard: #000000; --bar: #000000; --bar-ink: #f4f1fc; --bar-muted: #8f86ad;
  --side: #000000; --side-ink: #f4f1fc;
  --accent: #7c3aed; --accent-ink: #ffffff; --accent-soft: #1f1544; --accent-text: #b79cff;
  --pos: #ff7ac6; --neg: #38bdf8; --ok: #4ade80; --warn: #fbbf24; --bad: #ff7a8a;
  --c1: #a78bfa; --c2: #2dd4bf; --c3: #f472b6; --c4: #fbbf24; --c5: #60a5fa; --c6: #94a3b8;
  --f-display: "Space Grotesk", "Segoe UI", Arial, sans-serif;
  --f-body: "Inter", "Segoe UI", Roboto, Arial, sans-serif;
  --f-mono: "JetBrains Mono", ui-monospace, Menlo, Consolas, monospace;
}
/* Design à thème unique, volontairement sombre : noir et violet */
* { box-sizing: border-box; }
body { background: var(--bg); color: var(--ink); font-family: var(--f-body); font-size: 16px; line-height: 1.5; }
body::before { content: ""; position: fixed; inset: 0 0 auto; height: env(safe-area-inset-top, 0px); z-index: 10; background: var(--bar); }

/* barre d'outils */
header.side { position: sticky; top: env(safe-area-inset-top, 0px); z-index: 8; background: var(--bar); color: var(--bar-ink); display: flex; align-items: center; gap: 18px; padding: 10px max(16px, env(safe-area-inset-right, 0px)) 14px max(16px, env(safe-area-inset-left, 0px)); }
.brand { display: flex; align-items: center; gap: 12px; min-width: 0; }
.brand h1 { font: 700 1.55rem/1 var(--f-display); letter-spacing: 0.1em; text-transform: uppercase; margin: 0; display: flex; align-items: center; gap: 10px; }
.mark { width: 24px; height: 24px; flex: 0 0 auto; background: repeating-linear-gradient(-45deg, var(--accent) 0 5px, #14181b 5px 10px); border: 2px solid var(--accent); }
.brand .sub { color: var(--bar-muted); font-size: 0.88rem; margin: 0; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.ds { margin-left: auto; font: 0.78rem var(--f-mono); color: var(--bar-muted); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; min-width: 0; }
.progress { position: absolute; left: 0; right: 0; bottom: 0; height: 4px; background: color-mix(in srgb, var(--bar-ink) 15%, transparent); }
.progress i { display: block; height: 100%; width: 0; background: var(--accent); }

/* sommaire : rail fixé à droite */
nav.tabs { display: none; }
.tocbtn { display: none; }
.tabs button { font: 600 0.9rem var(--f-display); letter-spacing: 0.08em; text-transform: uppercase; color: var(--ink); background: none; border: 0; cursor: pointer; display: flex; align-items: center; gap: 8px; padding: 0; }
.tabs .k { width: 34px; height: 34px; display: grid; place-items: center; border: 2px solid var(--edge); background: var(--surface); font: 500 0.76rem var(--f-mono); letter-spacing: 0; flex: 0 0 auto; }
.tabs button[aria-current="true"] .k { background: var(--accent); border-color: var(--edge); color: var(--accent-ink); font-weight: 600; }
.tabs .lb { background: var(--bar); color: var(--bar-ink); padding: 5px 9px; white-space: nowrap; }
@media (min-width: 1000px) {
  nav.tabs { display: flex; flex-direction: column; gap: 5px; align-items: flex-end; position: fixed; right: max(14px, env(safe-area-inset-right, 0px)); top: 50%; transform: translateY(-50%); z-index: 6; }
  .tabs button { flex-direction: row-reverse; }
  .tabs .lb { opacity: 0; transform: translateX(8px); pointer-events: none; transition: opacity .12s, transform .12s; }
  .tabs button:hover .lb, .tabs button:focus-visible .lb { opacity: 1; transform: none; }
  main#main { padding-right: 76px; }
}
@media (max-width: 999px) {
  .tocbtn { display: inline-flex; align-items: center; position: fixed; z-index: 9; right: max(16px, env(safe-area-inset-right, 0px)); bottom: calc(16px + env(safe-area-inset-bottom, 0px)); font: 700 0.95rem var(--f-display); letter-spacing: 0.1em; text-transform: uppercase; color: var(--accent-ink); background: var(--accent); border: 2px solid var(--edge); box-shadow: 3px 3px 0 var(--hard); padding: 9px 16px; cursor: pointer; }
  .tocbtn[aria-expanded="true"] { background: var(--bar); color: var(--bar-ink); }
  .side.open nav.tabs { display: flex; flex-direction: column; gap: 6px; position: fixed; z-index: 9; right: max(16px, env(safe-area-inset-right, 0px)); bottom: calc(72px + env(safe-area-inset-bottom, 0px)); background: var(--surface); border: 2px solid var(--edge); box-shadow: 4px 4px 0 var(--hard); padding: 12px; }
  .tabs .lb { background: none; color: var(--ink); padding: 0; }
}

/* page */
main#main { overflow-x: clip; max-width: 1180px; margin: 0 auto; width: 100%; padding-block: 34px 90px; padding-left: max(16px, env(safe-area-inset-left, 0px)); padding-right: max(16px, env(safe-area-inset-right, 0px)); display: grid; gap: 44px; align-content: start; }
.step { display: grid; gap: 22px; min-width: 0; scroll-margin-top: 78px; }
.stephead { display: flex; align-items: center; gap: 14px; font: 700 2rem/1 var(--f-display); text-transform: uppercase; letter-spacing: 0.03em; }
.stephead span { font-size: 3.6rem; color: transparent; -webkit-text-stroke: 2px var(--ink); font-variant-numeric: tabular-nums; line-height: 0.9; }
.stephead::after { content: ""; flex: 1; min-width: 20px; height: 10px; background: repeating-linear-gradient(-45deg, var(--accent) 0 8px, var(--bar) 8px 16px); }
section.panel { background: var(--surface); border: 2px solid var(--edge); box-shadow: 6px 6px 0 var(--hard); padding: 22px; min-width: 0; }
section.panel > h2 { display: inline; overflow-wrap: anywhere; font: 700 1.4rem/1.25 var(--f-display); text-transform: uppercase; letter-spacing: 0.04em; margin: 0; text-wrap: balance; background: linear-gradient(transparent 58%, var(--accent) 58% 92%, transparent 92%); box-decoration-break: clone; -webkit-box-decoration-break: clone; }
section.panel > h2 + p.lead, section.panel > h2 + div, section.panel > h2 + details { margin-top: 12px; }
section.panel > h2 ~ * { }
section.panel > p.lead { color: var(--muted); margin: 12px 0 16px; max-width: 70ch; font-size: 0.97rem; }
.grid2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 26px; }
.grid2 > * { min-width: 0; }
.hero { display: grid; grid-template-columns: minmax(0, 1.1fr) minmax(0, 1fr); gap: 26px; }
.hero > * { min-width: 0; }
.row { display: flex; flex-wrap: wrap; gap: 12px 16px; align-items: end; }
.row > * { min-width: 0; }
label.f { display: grid; gap: 5px; font: 600 0.78rem var(--f-display); letter-spacing: 0.1em; text-transform: uppercase; color: var(--muted); }
select, input[type="text"], input[type="number"], textarea { font: 400 0.95rem var(--f-body); color: var(--ink); background: var(--surface); border: 2px solid var(--edge); border-radius: 0; padding: 6px 9px; min-width: 0; max-width: 100%; }
textarea { width: 100%; font-family: var(--f-mono); font-size: 0.8rem; min-height: 110px; }
select:focus-visible, input:focus-visible, textarea:focus-visible, button:focus-visible { outline: 3px solid var(--accent); outline-offset: 2px; box-shadow: 0 0 0 2px var(--edge); }
button.b, .file { font: 700 0.95rem var(--f-display); letter-spacing: 0.08em; text-transform: uppercase; padding: 8px 16px; cursor: pointer; border: 2px solid var(--edge); background: var(--surface); color: var(--ink); box-shadow: 3px 3px 0 var(--hard); }
button.b:hover, .file:hover { transform: translate(1px, 1px); box-shadow: 2px 2px 0 var(--hard); background: var(--accent-soft); }
button.b:active { transform: translate(3px, 3px); box-shadow: none; }
button.b.primary, .file.primary { background: var(--accent); color: var(--accent-ink); }
button.b.primary:hover, .file.primary:hover { background: var(--accent); filter: brightness(1.06); }
.file { position: relative; display: inline-block; }
.file input { position: absolute; inset: 0; opacity: 0; cursor: pointer; }
.note { color: var(--muted); font-size: 0.88rem; }
.status { font: 0.78rem var(--f-mono); color: var(--muted); }
.err { color: var(--bad); font-weight: 600; }
.checks { display: flex; flex-wrap: wrap; gap: 8px; }
.checks label { display: inline-flex; gap: 7px; align-items: center; font-size: 0.9rem; background: var(--surface-2); border: 2px solid var(--line); padding: 3px 11px 3px 8px; cursor: pointer; }
.checks label:has(input:checked) { background: var(--accent-soft); border-color: var(--edge); }
.checks input { accent-color: var(--bar); width: 16px; height: 16px; }
details > summary { cursor: pointer; font-weight: 600; }

.tw { overflow-x: auto; border: 2px solid var(--edge); }
table.t { border-collapse: collapse; width: 100%; font-size: 0.88rem; }
table.t th, table.t td { padding: 6px 11px; text-align: left; white-space: nowrap; border-bottom: 1px solid var(--line); }
table.t th { background: var(--bar); color: var(--bar-ink); font: 600 0.8rem var(--f-display); letter-spacing: 0.1em; text-transform: uppercase; position: sticky; top: 0; border-bottom: 0; }
table.t td.n, table.t th.n { text-align: right; font-family: var(--f-mono); font-size: 0.82rem; font-variant-numeric: tabular-nums; }
table.t th.n { font-family: var(--f-display); font-size: 0.8rem; }
table.t tbody tr:hover td { background: var(--accent-soft); }
table.t tr:last-child td { border-bottom: 0; }
table.t tr.dim td { opacity: 0.4; text-decoration: line-through; }
table.t td input, table.t td select { padding: 3px 7px; font-size: 0.86rem; border-width: 1px; }
table.t td input[type="text"] { width: 100%; min-width: 110px; }
table.t td input.num { width: 84px; }
table.t code { font-family: var(--f-mono); font-size: 0.82rem; }
.tw.tall { max-height: 440px; overflow: auto; }

.pill { display: inline-block; font: 700 0.76rem var(--f-display); letter-spacing: 0.06em; text-transform: uppercase; padding: 1px 8px; border: 2px solid currentColor; }
.pill.ok { color: var(--ok); } .pill.warn { color: var(--warn); } .pill.bad { color: var(--bad); }
.kpis, .kgrid { display: grid; grid-template-columns: repeat(auto-fit, minmax(130px, 1fr)); gap: 12px; margin: 14px 0 6px; }
.kpis { margin-bottom: 16px; }
.kpi { background: var(--surface-2); border: 2px solid var(--edge); padding: 10px 12px; }
.kpi .v { font: 700 2rem/1.05 var(--f-display); font-variant-numeric: tabular-nums; }
.kpi .v small { font: 500 0.8rem var(--f-body); color: var(--muted); }
.kpi .l { font: 600 0.78rem var(--f-display); letter-spacing: 0.1em; text-transform: uppercase; color: var(--muted); margin-top: 2px; }
.eq { font: 500 0.9rem var(--f-mono); background: var(--accent); color: var(--accent-ink); border: 2px solid var(--edge); padding: 12px 14px; overflow-x: auto; white-space: nowrap; margin: 12px 0 14px; }

.find { display: grid; gap: 12px; margin-top: 14px; }
.find button { display: grid; gap: 2px; text-align: left; font: inherit; color: inherit; background: var(--surface); border: 2px solid var(--edge); padding: 11px 44px 11px 14px; cursor: pointer; position: relative; box-shadow: 3px 3px 0 var(--hard); }
.find button:hover { background: var(--accent-soft); transform: translate(1px, 1px); box-shadow: 2px 2px 0 var(--hard); }
.find button::after { content: "→"; position: absolute; right: 14px; top: 50%; transform: translateY(-50%); font: 700 1.3rem var(--f-display); }
.find .tag { font: 700 0.78rem var(--f-display); letter-spacing: 0.12em; text-transform: uppercase; color: var(--accent-text); }
.find .tx { font-weight: 600; }
.find .nm { font: 0.78rem var(--f-mono); color: var(--muted); }
.verdict { padding: 10px 14px; margin-top: 12px; font-size: 0.95rem; max-width: 90ch; border: 2px solid var(--edge); }
.verdict.yes { background: var(--accent-soft); }
.verdict.no { background: var(--surface-2); border-style: dashed; }
.interp, .predict { margin-top: 20px; }
.interp h3, .predict h3 { font: 700 1.15rem var(--f-display); letter-spacing: 0.05em; text-transform: uppercase; margin: 0 0 8px; }
.interp p { margin: 0 0 6px; max-width: 85ch; }
.predout { margin-top: 12px; }
.predout .big { font: 700 1.9rem var(--f-display); font-variant-numeric: tabular-nums; }
.scale { display: flex; flex-wrap: wrap; margin-top: 10px; font: 0.72rem var(--f-mono); color: var(--muted); }
.scale span { flex: 1 1 0; min-width: 52px; padding-top: 16px; position: relative; text-align: center; }
.scale span::before { content: ""; position: absolute; inset: 0 0 auto; height: 12px; background: var(--sw); border: 1px solid var(--edge); }

.chart { width: 100%; overflow-x: auto; }
.chart svg { display: block; width: 100%; height: auto; min-width: 320px; }
svg text { font-family: var(--f-body); font-size: 12.5px; fill: var(--muted); }
svg .ax { stroke: var(--ink); stroke-width: 1.5; }
svg .grid { stroke: var(--line); stroke-width: 1; }
svg .lbl { font-size: 13.5px; fill: var(--ink); font-weight: 600; }
svg .mono { font-family: var(--f-mono); font-size: 11px; }
.legend { display: flex; flex-wrap: wrap; gap: 4px 16px; font-size: 0.88rem; color: var(--muted); margin-top: 8px; }
.legend i { display: inline-block; width: 11px; height: 11px; margin-right: 6px; border: 1px solid var(--edge); vertical-align: -1px; }
.cap { font-size: 0.9rem; color: var(--muted); margin-top: 8px; max-width: 80ch; }
[data-tip] { cursor: pointer; }
[data-tip]:hover { stroke: var(--ink); stroke-width: 2; }

#report { border: 2px dashed var(--edge); padding: 20px; background: var(--surface-2); margin-top: 16px; }
#report h3 { font: 700 1.15rem var(--f-display); letter-spacing: 0.05em; text-transform: uppercase; margin: 18px 0 6px; }
#report h3:first-child { margin-top: 0; }
#report table { color: #1a1a1a; background: #fff; }
.toast { position: fixed; bottom: calc(18px + env(safe-area-inset-bottom, 0px)); left: max(16px, env(safe-area-inset-left, 0px)); background: var(--accent); color: var(--accent-ink); border: 2px solid var(--edge); box-shadow: 3px 3px 0 var(--hard); padding: 8px 16px; font: 700 0.95rem var(--f-display); letter-spacing: 0.06em; text-transform: uppercase; z-index: 20; }
.tip { position: fixed; z-index: 30; pointer-events: none; background: var(--bar); color: var(--bar-ink); border: 1px solid var(--edge); font: 0.8rem/1.4 var(--f-mono); padding: 7px 10px; white-space: pre-line; max-width: 280px; }

@media (max-width: 999px) {
  .brand .sub { display: none; }
  .stephead { font-size: 1.5rem; } .stephead span { font-size: 2.6rem; }
  .hero { grid-template-columns: minmax(0, 1fr); }
}
@media (max-width: 560px) {
  header.side { gap: 10px; }
  .ds { display: none; }
  section.panel { padding: 16px; box-shadow: 4px 4px 0 var(--hard); }
  main#main { gap: 34px; }
}
@media (prefers-reduced-motion: no-preference) { button.b, .file, .find button { transition: transform .08s, box-shadow .08s, background .12s; } }

/* ===== Identité GéoStatLab : noir profond et violet ===== */
body { background: radial-gradient(1100px 520px at 85% -8%, rgba(124, 58, 237, 0.22), transparent 70%), radial-gradient(800px 400px at -10% 30%, rgba(124, 58, 237, 0.10), transparent 70%), var(--bg); background-attachment: fixed; }
header.side { border-bottom: 1px solid var(--edge); }
.brand h1 { font: 700 1.45rem/1 var(--f-display); letter-spacing: -0.02em; text-transform: none; }
.mark { width: 22px; height: 24px; border: 0; border-radius: 6px; background: linear-gradient(180deg, #ddd0ff 0 24%, #a78bfa 24% 50%, #7c3aed 50% 76%, #3b1a8f 76%); }
.badge { font: 600 0.72rem var(--f-mono); letter-spacing: 0.12em; color: var(--accent-text); border: 1px solid var(--accent); border-radius: 99px; padding: 2px 9px; }
.progress { height: 3px; }
.progress i { background: linear-gradient(90deg, #7c3aed, #c4b5fd); }
.tabs button { font: 600 0.85rem var(--f-body); letter-spacing: 0.02em; text-transform: none; }
.tabs .k { border: 1px solid var(--edge); border-radius: 9px; background: var(--surface); color: var(--muted); }
.tabs button[aria-current="true"] .k { background: var(--accent); border-color: var(--accent); color: #fff; box-shadow: 0 0 16px rgba(124, 58, 237, 0.7); }
.tabs .lb { background: var(--surface-2); color: var(--ink); border: 1px solid var(--edge); border-radius: 8px; }
.stephead { font: 700 1.7rem/1 var(--f-display); letter-spacing: -0.02em; text-transform: none; gap: 16px; }
.stephead span { font-size: 3.4rem; font-weight: 700; background: linear-gradient(180deg, #e4daff, #6d28d9); -webkit-background-clip: text; background-clip: text; color: transparent; -webkit-text-stroke: 0; letter-spacing: -0.04em; }
.stephead::after { height: 1px; background: linear-gradient(90deg, var(--accent), transparent); }
section.panel { border: 1px solid var(--edge); border-radius: 16px; box-shadow: 0 0 0 1px rgba(124, 58, 237, 0.05), 0 18px 50px -24px rgba(124, 58, 237, 0.55); }
section.panel > h2 { display: block; font: 600 1.25rem/1.3 var(--f-display); letter-spacing: -0.01em; text-transform: none; background: none; }
section.panel > h2::before { content: ""; display: inline-block; width: 9px; height: 9px; border-radius: 50%; background: var(--accent); box-shadow: 0 0 12px var(--accent); margin-right: 11px; vertical-align: 2px; }
label.f { font: 600 0.74rem var(--f-body); letter-spacing: 0.09em; }
select, input[type="text"], input[type="number"], textarea { border: 1px solid var(--edge); border-radius: 10px; background: var(--surface-2); }
select:focus-visible, input:focus-visible, textarea:focus-visible, button:focus-visible { outline: 2px solid #a78bfa; outline-offset: 2px; box-shadow: none; }
button.b, .file { font: 600 0.9rem var(--f-body); letter-spacing: 0; text-transform: none; border: 1px solid var(--edge); border-radius: 99px; background: var(--surface-2); color: var(--ink); box-shadow: none; padding: 8px 18px; }
button.b:hover, .file:hover { transform: none; box-shadow: none; background: #221a40; border-color: #7c3aed; }
button.b:active { transform: none; background: #2a2050; }
button.b.primary, .file.primary { background: var(--accent); border-color: #a78bfa; color: #fff; box-shadow: 0 8px 24px -8px rgba(124, 58, 237, 0.9); }
button.b.primary:hover, .file.primary:hover { background: #8b4df4; filter: none; }
.checks label { border: 1px solid var(--line); border-radius: 99px; background: var(--surface-2); }
.checks label:has(input:checked) { background: var(--accent-soft); border-color: var(--accent); }
.checks input { accent-color: #8b5cf6; }
.tw { border: 1px solid var(--edge); border-radius: 12px; }
table.t th { background: #1a1430; color: var(--muted); font: 600 0.72rem var(--f-body); letter-spacing: 0.09em; border-bottom: 1px solid var(--edge); }
table.t th.n { font: 600 0.72rem var(--f-body); }
table.t tbody tr:hover td { background: rgba(124, 58, 237, 0.12); }
table.t td input, table.t td select { border-radius: 8px; }
.pill { border: 0; border-radius: 99px; font: 600 0.74rem var(--f-body); letter-spacing: 0; text-transform: none; padding: 1px 9px; }
.pill.ok { background: color-mix(in srgb, var(--ok) 18%, transparent); } .pill.warn { background: color-mix(in srgb, var(--warn) 20%, transparent); } .pill.bad { background: color-mix(in srgb, var(--bad) 18%, transparent); }
.kpi { border: 1px solid var(--edge); border-radius: 12px; background: var(--surface-2); }
.kpi .v { font: 600 1.8rem/1.1 var(--f-display); letter-spacing: -0.02em; }
.kpi .l { font: 500 0.74rem var(--f-body); letter-spacing: 0.08em; }
.eq { background: var(--accent-soft); color: #efe8ff; border: 1px solid var(--accent); border-radius: 10px; }
.find button { border: 1px solid var(--edge); border-radius: 12px; box-shadow: none; background: var(--surface-2); }
.find button:hover { background: #1d1636; border-color: var(--accent); transform: none; box-shadow: 0 0 0 1px var(--accent); }
.find button::after { font: 600 1.1rem var(--f-body); color: var(--accent-text); }
.find .tag { font: 600 0.72rem var(--f-mono); letter-spacing: 0.1em; }
.verdict { border: 1px solid var(--edge); border-radius: 10px; }
.verdict.yes { background: var(--accent-soft); border-color: var(--accent); }
.interp h3, .predict h3, #report h3 { font: 600 1.05rem var(--f-display); letter-spacing: -0.01em; text-transform: none; }
.predout .big { font: 600 1.8rem var(--f-display); letter-spacing: -0.02em; }
.scale span::before { border: 0; border-radius: 3px; }
.legend i { border: 0; border-radius: 50%; }
svg .grid { stroke-dasharray: 2 4; }
svg .ax { stroke: var(--muted); stroke-width: 1; }
#report { border: 1px dashed var(--edge); border-radius: 12px; }
.toast { background: var(--accent); color: #fff; border: 0; border-radius: 99px; box-shadow: 0 8px 28px -6px rgba(124, 58, 237, 0.9); font: 600 0.9rem var(--f-body); letter-spacing: 0; text-transform: none; }
.tip { background: #1a1430; border: 1px solid var(--edge); border-radius: 8px; }
@media (max-width: 999px) {
  .tocbtn { font: 600 0.9rem var(--f-body); letter-spacing: 0; text-transform: none; color: #fff; background: var(--accent); border: 1px solid #a78bfa; border-radius: 99px; box-shadow: 0 8px 28px -6px rgba(124, 58, 237, 0.9); }
  .tocbtn[aria-expanded="true"] { background: var(--surface-2); border-color: var(--edge); }
  .side.open nav.tabs { background: var(--surface); border: 1px solid var(--edge); border-radius: 14px; box-shadow: 0 18px 50px -10px #000; }
  .tabs .lb { background: none; border: 0; padding: 0; color: var(--ink); }
  .stephead { font-size: 1.35rem; } .stephead span { font-size: 2.5rem; }
  .brand .badge { display: inline-block; }
}
@media (max-width: 560px) { section.panel { box-shadow: 0 12px 36px -22px rgba(124, 58, 237, 0.6); } }
</style>

<header class="side">
  <div class="brand"><h1><span class="mark" aria-hidden="true"></span>GéoStatLab</h1><span class="badge">USTHB</span><p class="sub">Analyse de données en géotechnique et hydrogéologie</p></div>
  <div class="ds" id="dsname">—</div>
  <nav class="tabs" id="tabs" aria-label="Sommaire de l'analyse"></nav>
  <button class="tocbtn" id="tocBtn" aria-expanded="false" aria-controls="tabs">Sommaire</button>
  <div class="progress" aria-hidden="true"><i id="prog"></i></div>
</header>
<main id="main"></main>
<div class="toast" id="toast" hidden></div>

<script type="text/plain" id="sample">id_echantillon;id_sondage;campagne;date_prelevement;x_m;y_m;z_sol_m;profondeur_m;lithologie;teneur_fines_pct;teneur_eau_pct;poids_vol_sec_kn_m3;indice_plasticite_pct;cohesion_kpa;angle_frottement_deg;conductivite_hydraulique_m_s;niveau_piezometrique_m;portance_kpa;methode_essai;qualite
SC01-E1;SC01;C2025;2025-04-11;517160.9;4064526.7;22.59;1.5;sable;21.4;15.1;18.06;0;2.0;32.8;4.48e-05;19.67;294.0;cisaillement direct;ok
SC01-E2;SC01;C2025;2025-04-11;517160.9;4064526.7;22.59;3.0;marne;66.1;22.6;16.54;19.6;30.7;27.4;1.23e-07;19.67;299.0;triaxial UU;ok
SC01-E3;SC01;C2025;2025-04-11;517160.9;4064526.7;22.59;4.5;grave;9.8;9.7;18.37;0;1.7;35.6;2.56e-04;19.67;324.0;cisaillement direct;ok
SC01-E4;SC01;C2025;2025-04-11;517160.9;4064526.7;22.59;6.0;sable;19.6;11.9;17.49;0;6.3;33.9;9.28e-05;19.67;351.0;cisaillement direct;ok
SC01-E5;SC01;C2025;2025-04-11;517160.9;4064526.7;22.59;8.0;sable;10.2;11.9;18.44;0;0.3;34.8;2.86e-04;19.67;325.0;cisaillement direct;ok
SC02-E1;SC02;C2025;2025-04-14;517207.1;4064465.0;16.88;1.5;sable;21.4;12.7;17.56;0;3.3;31.7;2.34e-05;13.75;262.0;cisaillement direct;ok
SC02-E2;SC02;C2025;2025-04-14;517207.1;4064465.0;16.88;3.0;grave;2.9;5.4;18.26;0;0.3;39.2;5.07e-04;13.75;334.0;cisaillement direct;ok
SC02-E3;SC02;C2025;2025-04-14;517207.1;4064465.0;16.88;4.5;argile;81.2;27.4;16.0;26.0;;23.6;6.68e-09;13.75;318.0;triaxial UU;essai non réalisé
SC02-E4;SC02;C2025;2025-04-14;517207.1;4064465.0;16.88;6.0;grave;2.5;10.0;18.24;0;3.0;37.8;5.34e-04;13.75;359.0;cisaillement direct;ok
SC02-E5;SC02;C2025;2025-04-14;517207.1;4064465.0;16.88;8.0;argile;78.1;26.8;15.61;21.6;45.1;23.5;4.99e-08;13.75;355.0;triaxial UU;ok
SC03-E1;SC03;C2025;2025-04-19;516751.6;4064182.8;20.96;1.5;marne;64.0;22.0;16.42;16.1;26.4;24.7;1.34e-07;16.75;298.0;triaxial UU;ok
SC03-E2;SC03;C2025;2025-04-19;516751.6;4064182.8;20.96;3.0;limon;64.5;23.7;15.86;18.0;37.6;25.4;3.89e-07;16.75;280.0;triaxial UU;ok
SC03-E3;SC03;C2025;2025-04-19;516751.6;4064182.8;20.96;4.5;limon;52.6;18.3;16.69;12.1;27.4;28.0;9.94e-07;16.75;323.0;triaxial UU;ok
SC03-E4;SC03;C2025;2025-04-19;516751.6;4064182.8;20.96;6.0;sable;17.9;12.8;17.96;0;1.5;33.1;2.28e-04;16.75;329.0;cisaillement direct;ok
SC03-E5;SC03;C2025;2025-04-19;516751.6;4064182.8;20.96;8.0;sable;10.5;9.3;17.76;0;4.9;34.1;1.17e-04;16.75;317.0;cisaillement direct;ok
SC04-E1;SC04;C2025;2025-04-18;516886.4;4064027.4;23.59;1.5;marne;67.3;20.6;16.25;17.8;37.8;24.8;8.59e-08;17.57;286.0;triaxial UU;ok
SC04-E2;SC04;C2025;2025-04-18;516886.4;4064027.4;23.59;3.0;argile;70.4;25.3;15.62;16.7;43.1;26.3;5.39e-08;17.57;332.0;triaxial UU;ok
SC04-E3;SC04;C2025;2025-04-18;516886.4;4064027.4;23.59;4.5;argile;84.5;28.1;15.07;25.1;47.6;25.4;7.25e-09;17.57;393.0;triaxial UU;ok
SC04-E4;SC04;C2025;2025-04-18;516886.4;4064027.4;23.59;6.0;limon;65.7;26.3;16.35;19.1;38.9;25.2;1.47e-07;17.57;330.0;triaxial UU;ok
SC04-E5;SC04;C2025;2025-04-18;516886.4;4064027.4;23.59;8.0;marne;59.1;20.2;16.5;21.3;28.1;25.7;4.10e-07;17.57;339.0;triaxial UU;ok
SC05-E1;SC05;C2025;2025-04-16;516778.3;4064379.1;21.72;1.5;sable;12.5;14.4;18.75;0;0;33.4;1.10e-04;17.54;263.0;cisaillement direct;ok
SC05-E2;SC05;C2025;2025-04-16;516778.3;4064379.1;21.72;3.0;grave;6.8;11.0;18.1;0;0;35.2;2.66e-04;17.54;293.0;cisaillement direct;ok
SC05-E3;SC05;C2025;2025-04-16;516778.3;4064379.1;21.72;4.5;argile;70.3;26.9;15.22;21.5;44.7;26.2;;17.54;325.0;triaxial UU;échantillon remanié
SC05-E4;SC05;C2025;2025-04-16;516778.3;4064379.1;21.72;6.0;sable;11.4;8.2;18.11;0;1.3;37.7;9.54e-05;17.54;335.0;cisaillement direct;ok
SC05-E5;SC05;C2025;2025-04-16;516778.3;4064379.1;21.72;8.0;sable;16.3;11.8;17.65;0;3.1;37.6;6.51e-05;17.54;368.0;cisaillement direct;ok
SC06-E1;SC06;C2025;2025-04-24;516951.0;4064127.1;15.4;1.5;marne;75.1;27.4;16.35;21.6;33.5;24.2;2.55e-08;8.55;241.0;triaxial UU;ok
SC06-E2;SC06;C2025;2025-04-24;516951.0;4064127.1;15.4;3.0;argile;80.6;26.4;15.64;21.0;39.1;23.3;6.02e-09;8.55;347.0;triaxial UU;ok
SC06-E3;SC06;C2025;2025-04-24;516951.0;4064127.1;15.4;4.5;marne;60.9;29.0;15.9;16.3;26.1;31.0;3.86e-07;8.55;374.0;triaxial UU;ok
SC06-E4;SC06;C2025;2025-04-24;516951.0;4064127.1;15.4;6.0;argile;76.2;27.9;15.68;23.9;40.3;26.4;1.14e-08;8.55;350.0;triaxial UU;ok
SC06-E5;SC06;C2025;2025-04-24;516951.0;4064127.1;15.4;8.0;grave;2.4;9.6;18.82;0;2.5;36.6;5.34e-04;8.55;362.0;cisaillement direct;ok
SC07-E1;SC07;C2026;2026-03-25;516756.8;4065050.0;22.51;1.5;argile;81.4;26.1;16.13;27.4;46.9;22.8;3.26e-08;19.19;270.0;triaxial UU;ok
SC07-E2;SC07;C2026;2026-03-25;516756.8;4065050.0;22.51;3.0;grave;8.7;9.2;18.3;0;2.9;34.5;2.19e-04;19.19;292.0;cisaillement direct;ok
SC07-E3;SC07;C2026;2026-03-25;516756.8;4065050.0;22.51;4.5;limon;48.4;23.0;15.78;11.1;22.2;30.1;1.62e-06;19.19;331.0;triaxial UU;ok
SC07-E4;SC07;C2026;2026-03-25;516756.8;4065050.0;22.51;6.0;limon;48.5;23.6;16.19;14.4;14.7;30.3;1.00e-06;19.19;322.0;triaxial UU;douteux
SC07-E5;SC07;C2026;2026-03-25;516756.8;4065050.0;22.51;8.0;limon;62.1;24.7;17.02;21.5;30.7;29.8;3.61e-07;19.19;408.0;triaxial UU;ok
SC08-E1;SC08;C2026;2026-03-30;516978.9;4064965.3;19.33;1.5;sable;19.8;14.5;18.53;0;1.6;36.7;1.01e-04;15.53;264.0;cisaillement direct;ok
SC08-E2;SC08;C2026;2026-03-30;516978.9;4064965.3;19.33;3.0;argile;72.7;29.2;16.21;20.6;33.4;24.7;2.47e-08;15.53;302.0;triaxial UU;ok
SC08-E3;SC08;C2026;2026-03-30;516978.9;4064965.3;19.33;4.5;sable;18.0;14.8;18.11;0;0.7;35.5;7.79e-06;15.53;319.0;cisaillement direct;ok
SC08-E4;SC08;C2026;2026-03-30;516978.9;4064965.3;19.33;6.0;argile;85.3;25.2;15.28;30.1;49.5;26.4;3.00e-09;15.53;404.0;triaxial UU;ok
SC08-E5;SC08;C2026;2026-03-30;516978.9;4064965.3;19.33;8.0;limon;61.4;25.0;16.78;18.3;36.2;26.5;3.27e-07;15.53;369.0;triaxial UU;ok
SC09-E1;SC09;C2026;2026-04-03;516546.3;4064377.3;15.58;1.5;argile;84.6;29.6;15.88;28.1;43.3;22.1;4.77e-08;8.87;310.0;triaxial UU;ok
SC09-E2;SC09;C2026;2026-04-03;516546.3;4064377.3;15.58;3.0;marne;78.8;27.3;14.94;;46.0;28.8;1.92e-08;8.87;357.0;triaxial UU;ok
SC09-E3;SC09;C2026;2026-04-03;516546.3;4064377.3;15.58;4.5;marne;66.4;21.4;15.86;21.2;27.1;24.5;2.29e-07;8.87;305.0;triaxial UU;ok
SC09-E4;SC09;C2026;2026-04-03;516546.3;4064377.3;15.58;6.0;sable;9.9;9.5;18.34;0;0;36.4;3.45e-04;8.87;333.0;cisaillement direct;ok
SC09-E5;SC09;C2026;2026-04-03;516546.3;4064377.3;15.58;8.0;limon;47.3;18.4;16.77;11.9;23.9;30.9;3.38e-06;8.87;358.0;triaxial UU;ok
SC10-E1;SC10;C2026;2026-03-18;516984.4;4064043.4;14.05;1.5;argile;87.0;29.2;15.53;32.4;45.2;24.6;3.52e-08;8.82;311.0;triaxial UU;ok
SC10-E2;SC10;C2026;2026-03-18;516984.4;4064043.4;14.05;3.0;grave;3.0;8.9;18.06;0;1.8;39.9;2.50e-04;8.82;301.0;cisaillement direct;ok
SC10-E3;SC10;C2026;2026-03-18;516984.4;4064043.4;14.05;4.5;grave;3.5;12.3;17.82;0;1.3;38.8;5.78e-04;8.82;315.0;cisaillement direct;ok
SC10-E4;SC10;C2026;2026-03-18;516984.4;4064043.4;14.05;6.0;grave;2.3;10.4;18.18;0;1.7;34.3;2.87e-04;8.82;299.0;cisaillement direct;ok
SC10-E5;SC10;C2026;2026-03-18;516984.4;4064043.4;14.05;8.0;limon;56.5;22.8;16.67;19.4;30.8;28.1;3.61e-07;8.82;333.0;triaxial UU;ok
SC11-E1;SC11;C2026;2026-03-18;517049.7;4064779.1;23.41;1.5;argile;72.4;28.2;15.63;23.6;39.4;26.0;6.43e-08;18.62;315.0;triaxial UU;ok
SC11-E2;SC11;C2026;2026-03-18;517049.7;4064779.1;23.41;3.0;sable;14.9;9.5;17.79;0;0;31.7;7.25e-05;18.62;312.0;cisaillement direct;ok
SC11-E3;SC11;C2026;2026-03-18;517049.7;4064779.1;23.41;4.5;marne;60.6;22.3;16.26;17.8;26.6;28.3;5.16e-07;18.62;316.0;triaxial UU;ok
SC11-E4;SC11;C2026;2026-03-18;517049.7;4064779.1;23.41;6.0;grave;6.4;14.8;18.37;0;0;36.9;1.05e-03;18.62;336.0;cisaillement direct;ok
SC11-E5;SC11;C2026;2026-03-18;517049.7;4064779.1;23.41;8.0;marne;78.0;25.9;15.94;22.6;42.4;24.4;5.95e-08;18.62;386.0;triaxial UU;ok
SC12-E1;SC12;C2026;2026-03-24;516083.4;4064336.7;17.34;1.5;argile;86.5;31.4;15.18;24.4;40.8;25.7;7.15e-10;13.43;300.0;triaxial UU;ok
SC12-E2;SC12;C2026;2026-03-24;516083.4;4064336.7;17.34;3.0;argile;89.9;31.4;14.73;29.6;52.6;21.7;7.85e-09;13.43;322.0;triaxial UU;ok
SC12-E3;SC12;C2026;2026-03-24;516083.4;4064336.7;17.34;4.5;sable;11.6;9.5;18.45;0;2.7;37.2;6.55e-04;13.43;309.0;cisaillement direct;ok
SC12-E4;SC12;C2026;2026-03-24;516083.4;4064336.7;17.34;6.0;grave;8.7;13.0;18.02;0;4.7;36.2;8.00e-04;13.43;342.0;cisaillement direct;ok
SC12-E5;SC12;C2026;2026-03-24;516083.4;4064336.7;17.34;8.0;argile;78.7;25.8;15.57;26.8;51.0;24.0;7.02e-09;13.43;393.0;triaxial UU;ok
</script>

<script id="gs-stats">
/* ===== Moteur statistique (fonctions pures, testées contre Python/pandas) ===== */
const GS = (() => {
  function lgamma(x) {
    const c = [0.99999999999980993, 676.5203681218851, -1259.1392167224028, 771.32342877765313, -176.61502916214059, 12.507343278686905, -0.13857109526572012, 9.9843695780195716e-6, 1.5056327351493116e-7];
    if (x < 0.5) return Math.log(Math.PI / Math.abs(Math.sin(Math.PI * x))) - lgamma(1 - x);
    x -= 1; let a = c[0]; const t = x + 7.5;
    for (let i = 1; i < 9; i++) a += c[i] / (x + i);
    return 0.5 * Math.log(2 * Math.PI) + (x + 0.5) * Math.log(t) - t + Math.log(a);
  }
  function betacf(a, b, x) {
    const FP = 1e-300; let qab = a + b, qap = a + 1, qam = a - 1, c = 1, d = 1 - qab * x / qap;
    if (Math.abs(d) < FP) d = FP; d = 1 / d; let h = d;
    for (let m = 1; m <= 300; m++) {
      const m2 = 2 * m; let aa = m * (b - m) * x / ((qam + m2) * (a + m2));
      d = 1 + aa * d; if (Math.abs(d) < FP) d = FP; c = 1 + aa / c; if (Math.abs(c) < FP) c = FP; d = 1 / d; h *= d * c;
      aa = -(a + m) * (qab + m) * x / ((a + m2) * (qap + m2));
      d = 1 + aa * d; if (Math.abs(d) < FP) d = FP; c = 1 + aa / c; if (Math.abs(c) < FP) c = FP; d = 1 / d;
      const del = d * c; h *= del; if (Math.abs(del - 1) < 3e-15) break;
    }
    return h;
  }
  function ibeta(a, b, x) {
    if (x <= 0) return 0; if (x >= 1) return 1;
    const bt = Math.exp(lgamma(a + b) - lgamma(a) - lgamma(b) + a * Math.log(x) + b * Math.log(1 - x));
    return x < (a + 1) / (a + b + 2) ? bt * betacf(a, b, x) / a : 1 - bt * betacf(b, a, 1 - x) / b;
  }
  const pT = (t, df) => !isFinite(t) ? 0 : ibeta(df / 2, 0.5, df / (df + t * t));        // bilatéral
  const pF = (F, d1, d2) => !isFinite(F) ? 0 : ibeta(d2 / 2, d1 / 2, d2 / (d2 + d1 * F));

  const finite = a => a.filter(Number.isFinite);
  const mean = a => a.reduce((s, v) => s + v, 0) / a.length;
  function quantile(sorted, p) {
    const h = (sorted.length - 1) * p, lo = Math.floor(h);
    return lo + 1 < sorted.length ? sorted[lo] + (h - lo) * (sorted[lo + 1] - sorted[lo]) : sorted[lo];
  }
  function describe(values) {
    const a = finite(values), n = a.length, missing = values.length - n;
    if (!n) return { n, missing };
    const s = [...a].sort((x, y) => x - y), m = mean(a);
    let m2 = 0, m3 = 0; for (const v of a) { const d = v - m; m2 += d * d; m3 += d * d * d; }
    const sd = n > 1 ? Math.sqrt(m2 / (n - 1)) : NaN;
    const g1 = (m3 / n) / Math.pow(m2 / n, 1.5);
    const skew = n > 2 && m2 > 0 ? Math.sqrt(n * (n - 1)) / (n - 2) * g1 : NaN;
    return { n, missing, mean: m, median: quantile(s, 0.5), sd, cv: m !== 0 ? 100 * sd / Math.abs(m) : NaN,
      min: s[0], q1: quantile(s, 0.25), q3: quantile(s, 0.75), max: s[n - 1], skew, sorted: s };
  }
  function ranks(a) {
    const idx = a.map((v, i) => [v, i]).sort((x, y) => x[0] - y[0]), r = new Array(a.length);
    for (let i = 0; i < idx.length;) {
      let j = i; while (j + 1 < idx.length && idx[j + 1][0] === idx[i][0]) j++;
      const rk = (i + j) / 2 + 1; for (let k = i; k <= j; k++) r[idx[k][1]] = rk; i = j + 1;
    }
    return r;
  }
  function pairs(x, y) { const X = [], Y = []; for (let i = 0; i < x.length; i++) if (Number.isFinite(x[i]) && Number.isFinite(y[i])) { X.push(x[i]); Y.push(y[i]); } return [X, Y]; }
  function pearsonRaw(X, Y) {
    const mx = mean(X), my = mean(Y); let sxy = 0, sxx = 0, syy = 0;
    for (let i = 0; i < X.length; i++) { const a = X[i] - mx, b = Y[i] - my; sxy += a * b; sxx += a * a; syy += b * b; }
    return sxy / Math.sqrt(sxx * syy);
  }
  function corr(x, y, method = "pearson") {
    let [X, Y] = pairs(x, y); const n = X.length;
    if (n < 3) return { r: NaN, n, p: NaN };
    if (method === "spearman") { X = ranks(X); Y = ranks(Y); }
    const r = pearsonRaw(X, Y), t = r * Math.sqrt((n - 2) / Math.max(1e-300, 1 - r * r));
    return { r, n, p: Math.abs(r) >= 1 ? 0 : pT(t, n - 2) };
  }
  function invert(M) {
    const n = M.length, A = M.map((r, i) => [...r, ...r.map((_, j) => (i === j ? 1 : 0))]);
    for (let c = 0; c < n; c++) {
      let p = c; for (let r = c + 1; r < n; r++) if (Math.abs(A[r][c]) > Math.abs(A[p][c])) p = r;
      if (Math.abs(A[p][c]) < 1e-12) return null;
      [A[c], A[p]] = [A[p], A[c]]; const d = A[c][c];
      for (let j = 0; j < 2 * n; j++) A[c][j] /= d;
      for (let r = 0; r < n; r++) if (r !== c) { const f = A[r][c]; if (f) for (let j = 0; j < 2 * n; j++) A[r][j] -= f * A[c][j]; }
    }
    return A.map(r => r.slice(n));
  }
  /* Moindres carrés ordinaires : y ~ b0 + b1 x1 + ... ; xs = tableau de colonnes */
  function ols(y, xs) {
    const keep = [];
    for (let i = 0; i < y.length; i++) if (Number.isFinite(y[i]) && xs.every(c => Number.isFinite(c[i]))) keep.push(i);
    const n = keep.length, p = xs.length + 1;
    if (n <= p) return { error: `Pas assez d'observations complètes (${n}) pour ${p} coefficients.` };
    const X = keep.map(i => [1, ...xs.map(c => c[i])]), Y = keep.map(i => y[i]);
    const XtX = Array.from({ length: p }, (_, a) => Array.from({ length: p }, (_, b) => X.reduce((s, r) => s + r[a] * r[b], 0)));
    const Xty = Array.from({ length: p }, (_, a) => X.reduce((s, r, k) => s + r[a] * Y[k], 0));
    const inv = invert(XtX);
    if (!inv) return { error: "Variables explicatives colinéaires : la matrice X'X n'est pas inversible." };
    const b = inv.map(r => r.reduce((s, v, k) => s + v * Xty[k], 0));
    const fitted = X.map(r => r.reduce((s, v, k) => s + v * b[k], 0)), resid = Y.map((v, k) => v - fitted[k]);
    const my = mean(Y), sse = resid.reduce((s, v) => s + v * v, 0), sst = Y.reduce((s, v) => s + (v - my) ** 2, 0);
    const df = n - p, s2 = sse / df;
    const se = inv.map((r, k) => Math.sqrt(s2 * r[k])), t = b.map((v, k) => v / se[k]), pv = t.map(v => pT(v, df));
    const r2 = 1 - sse / sst, r2adj = 1 - (1 - r2) * (n - 1) / df;
    const F = p > 1 ? ((sst - sse) / (p - 1)) / s2 : NaN;
    return { n, p, df, b, se, t, pv, r2, r2adj, rmse: Math.sqrt(s2), s2, inv, F, pF: p > 1 ? pF(F, p - 1, df) : NaN, fitted, resid, Y, rows: keep };
  }
  /* ANOVA à un facteur */
  function anova(v, g) {
    const G = {}; v.forEach((x, i) => { if (Number.isFinite(x) && g[i] !== "" && g[i] != null) (G[g[i]] = G[g[i]] || []).push(x); });
    const ks = Object.values(G), all = ks.flat(), n = all.length, k = ks.length;
    if (k < 2 || n <= k) return { F: NaN, p: NaN, eta2: NaN, k, n };
    const m = mean(all); let ssb = 0, ssw = 0;
    for (const a of ks) { const ma = mean(a); ssb += a.length * (ma - m) ** 2; for (const x of a) ssw += (x - ma) ** 2; }
    const F = (ssb / (k - 1)) / (ssw / (n - k));
    return { F, p: pF(F, k - 1, n - k), eta2: ssb / (ssb + ssw), k, n };
  }
  /* quantile de Student pour une probabilité bilatérale p2 */
  function tInv(p2, df) { let lo = 0, hi = 1e3; for (let i = 0; i < 200; i++) { const m = (lo + hi) / 2; if (pT(m, df) > p2) lo = m; else hi = m; } return (lo + hi) / 2; }
  /* quantile de la loi normale (algorithme d'Acklam) */
  function normInv(p) {
    const a = [-39.69683028665376, 220.9460984245205, -275.9285104469687, 138.357751867269, -30.66479806614716, 2.506628277459239],
      b = [-54.47609879822406, 161.5858368580409, -155.6989798598866, 66.80131188771972, -13.28068155288572],
      c = [-0.007784894002430293, -0.3223964580411365, -2.400758277161838, -2.549732539343734, 4.374664141464968, 2.938163982698783],
      d = [0.007784695709041462, 0.3224671290700398, 2.445134137142996, 3.754408661907416];
    const tail = q => (((((c[0] * q + c[1]) * q + c[2]) * q + c[3]) * q + c[4]) * q + c[5]) / ((((d[0] * q + d[1]) * q + d[2]) * q + d[3]) * q + 1);
    if (p < 0.02425) return tail(Math.sqrt(-2 * Math.log(p)));
    if (p > 1 - 0.02425) return -tail(Math.sqrt(-2 * Math.log(1 - p)));
    const q = p - 0.5, r = q * q;
    return (((((a[0] * r + a[1]) * r + a[2]) * r + a[3]) * r + a[4]) * r + a[5]) * q / (((((b[0] * r + b[1]) * r + b[2]) * r + b[3]) * r + b[4]) * r + 1);
  }
  function vif(xs) {
    if (xs.length < 2) return xs.map(() => NaN);
    return xs.map((c, j) => { const r = ols(c, xs.filter((_, k) => k !== j)); return r.error ? NaN : 1 / (1 - r.r2); });
  }
  function niceTicks(min, max, count = 5) {
    if (!(max > min)) { const d = Math.abs(min) || 1; min -= d * 0.5; max += d * 0.5; }
    let step = Math.pow(10, Math.floor(Math.log10((max - min) / count)));
    const err = count / (max - min) * step;
    if (err <= 0.15) step *= 10; else if (err <= 0.35) step *= 5; else if (err <= 0.75) step *= 2;
    const lo = Math.floor(min / step) * step, hi = Math.ceil(max / step) * step, ticks = [];
    for (let v = lo; v <= hi + step * 1e-9; v += step) ticks.push(+v.toFixed(12));
    return { lo, hi, ticks, step };
  }
  /* Lecture CSV : détecte ; , ou tabulation, gère les guillemets */
  function parseCSV(text) {
    text = text.replace(/^﻿/, "").replace(/\r\n?/g, "\n").replace(/\n+$/, "");
    const first = text.split("\n")[0], cands = [";", "\t", ","];
    const delim = cands.map(d => [d, first.split(d).length]).sort((a, b) => b[1] - a[1])[0][0];
    const rows = []; let row = [], cell = "", q = false;
    for (let i = 0; i < text.length; i++) {
      const ch = text[i];
      if (q) { if (ch === '"') { if (text[i + 1] === '"') { cell += '"'; i++; } else q = false; } else cell += ch; }
      else if (ch === '"') q = true;
      else if (ch === delim) { row.push(cell); cell = ""; }
      else if (ch === "\n") { row.push(cell); rows.push(row); row = []; cell = ""; }
      else cell += ch;
    }
    row.push(cell); rows.push(row);
    const header = rows.shift().map((h, i) => h.trim() || `col_${i + 1}`);
    const data = rows.filter(r => r.some(c => c.trim() !== "")).map(r => Object.fromEntries(header.map((h, i) => [h, (r[i] ?? "").trim()])));
    return { delim, cols: header, rows: data };
  }
  function toNum(s) {
    if (s === null || s === undefined) return NaN;
    if (typeof s === "number") return s;
    s = String(s).trim().replace(/[\s  ]/g, "");
    if (s === "" || /^(na|nan|null|-|—|nd)$/i.test(s)) return NaN;
    if (/^-?\d+,\d+(e[-+]?\d+)?$/i.test(s)) s = s.replace(",", ".");
    const v = Number(s); return Number.isFinite(v) ? v : NaN;
  }
  return { describe, corr, ols, vif, anova, tInv, normInv, niceTicks, parseCSV, toNum, ranks, pT, pF, quantile };
})();
</script>

<script>
/* ===== Application ===== */
const $ = (s, el = document) => el.querySelector(s);
const esc = s => String(s ?? "").replace(/[&<>"']/g, c => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c]));
const VERSION = "0.5.0";
const after = {};
const TABS = [["synthese", "Synthèse"], ["donnees", "Données"], ["variables", "Variables"], ["stats", "Statistiques"], ["graphes", "Graphiques"], ["correl", "Corrélations"], ["regression", "Régression"], ["rapport", "Rapport"]];
const TYPES = [["quantitative", "Quantitative"], ["qualitative", "Qualitative"], ["identifiant", "Identifiant"], ["date", "Date"], ["coordonnee", "Coordonnée"]];

/* Dictionnaire pré-rempli pour le jeu d'exemple (voir le document du cahier des charges) */
const SAMPLE_DICT = {
  id_echantillon: ["Identifiant de l'échantillon", "identifiant", ""], id_sondage: ["Identifiant du sondage", "qualitative", ""],
  campagne: ["Campagne de reconnaissance", "qualitative", ""], date_prelevement: ["Date de prélèvement", "date", ""],
  x_m: ["Coordonnée Est", "coordonnee", "m"], y_m: ["Coordonnée Nord", "coordonnee", "m"], z_sol_m: ["Cote du terrain naturel", "quantitative", "m NGA", 0, 100],
  profondeur_m: ["Profondeur de l'échantillon", "quantitative", "m", 0, 30], lithologie: ["Faciès décrit", "qualitative", ""],
  teneur_fines_pct: ["Passant à 80 µm", "quantitative", "%", 0, 100], teneur_eau_pct: ["Teneur en eau naturelle w", "quantitative", "%", 0, 60],
  poids_vol_sec_kn_m3: ["Poids volumique sec γd", "quantitative", "kN/m³", 12, 22], indice_plasticite_pct: ["Indice de plasticité Ip", "quantitative", "%", 0, 60],
  cohesion_kpa: ["Cohésion c", "quantitative", "kPa", 0, 150], angle_frottement_deg: ["Angle de frottement φ", "quantitative", "°", 15, 45],
  conductivite_hydraulique_m_s: ["Perméabilité K", "quantitative", "m/s", 1e-11, 1e-2, "log10"], niveau_piezometrique_m: ["Cote piézométrique", "quantitative", "m NGA", 0, 100],
  portance_kpa: ["Capacité portante admissible", "quantitative", "kPa", 50, 1000], methode_essai: ["Essai de cisaillement", "qualitative", ""], qualite: ["Statut de la mesure", "qualitative", ""]
};

const state = { tab: "donnees", name: "", delim: ";", cols: [], rows: [], dict: {}, spatial: {}, filter: { col: "", values: [] }, num: {},
  ui: { group: "", chart: "scatter", cx: "", cy: "", cg: "", cmethod: "pearson", cvars: null, ry: "", rx: [], reg: null, corrRes: null } };

/* ---------- Données ---------- */
function loadText(text, name, dictPreset) {
  const p = GS.parseCSV(text);
  if (!p.cols.length || !p.rows.length) throw new Error("Le fichier ne contient pas de lignes de données.");
  Object.assign(state, { name, delim: p.delim, cols: p.cols, rows: p.rows, num: {}, dict: {}, spatial: {} });
  for (const c of p.cols) state.num[c] = p.rows.map(r => GS.toNum(r[c]));
  for (const c of p.cols) state.dict[c] = inferVar(c, dictPreset);
  guessSpatial();
  const qc = p.cols.find(c => /^(qualit|statut|flag)/i.test(c));
  state.filter = qc ? { col: qc, values: uniq(qc) } : { col: "", values: [] };
  const quant = quantCols();
  state.ui = { ...state.ui, group: qualCols()[0] || "", cx: quant[0] || "", cy: quant[1] || quant[0] || "", cg: "", cvars: null, ry: quant[quant.length - 1] || "", rx: [], reg: null, corrRes: null };
  if (dictPreset) { state.ui.group = "lithologie"; state.ui.cx = "teneur_fines_pct"; state.ui.cy = "angle_frottement_deg"; state.ui.cg = "lithologie"; state.ui.ry = "portance_kpa"; state.ui.rx = ["cohesion_kpa", "angle_frottement_deg", "profondeur_m"]; }
}
function inferVar(c, preset) {
  if (preset && preset[c]) { const [label, type, unit, min, max, transform] = preset[c]; return { label, type, unit, min: min ?? "", max: max ?? "", transform: transform || "" }; }
  const raw = state.rows.map(r => r[c]).filter(v => v !== ""), nums = state.num[c].filter(Number.isFinite);
  let type = "qualitative";
  if (/^id([_\s-]|$)|identifiant/i.test(c) && new Set(raw).size === raw.length) type = "identifiant";
  else if (raw.length && raw.every(v => /^\d{4}-\d{2}-\d{2}/.test(v) || /^\d{2}\/\d{2}\/\d{4}$/.test(v))) type = "date";
  else if (raw.length && nums.length / raw.length >= 0.9) type = /^(x|y|lon|lat|longitude|latitude|est|nord|easting|northing)([_\s].*)?$/i.test(c) ? "coordonnee" : "quantitative";
  const unit = (c.match(/_(m|kpa|mpa|deg|pct|m_s|kn_m3|mg_l|us_cm|ms_cm|c)$/i) || [])[1] || "";
  const U = { m: "m", kpa: "kPa", mpa: "MPa", deg: "°", pct: "%", m_s: "m/s", kn_m3: "kN/m³", mg_l: "mg/L", us_cm: "µS/cm", ms_cm: "mS/cm", c: "°C" };
  return { label: c.replace(/_/g, " "), type, unit: U[unit.toLowerCase()] || "", min: "", max: "", transform: /permea|conductivit|transmissiv/i.test(c) ? "log10" : "" };
}
function guessSpatial() {
  const f = re => state.cols.find(c => re.test(c)) || "";
  state.spatial = { x: f(/^(x|est|easting|lon)/i), y: f(/^(y|nord|northing|lat)/i), z: f(/^(z|cote|altitude|elev)/i), depth: f(/prof|depth/i),
    hole: f(/sondage|forage|puits|borehole|^hole/i), crs: state.spatial.crs || "UTM (à préciser)" };
}
const uniq = c => [...new Set(state.rows.map(r => r[c]).filter(v => v !== ""))].sort((a, b) => String(a).localeCompare(String(b), "fr", { numeric: true }));
const quantCols = () => state.cols.filter(c => state.dict[c]?.type === "quantitative");
const qualCols = () => state.cols.filter(c => ["qualitative"].includes(state.dict[c]?.type));
const idx = () => state.rows.map((r, i) => i).filter(i => !state.filter.col || state.filter.values.includes(state.rows[i][state.filter.col]));
const vals = (c, I = idx()) => I.map(i => state.num[c][i]);
function tvals(c, I = idx()) { const v = vals(c, I); return state.dict[c]?.transform === "log10" ? v.map(x => (x > 0 ? Math.log10(x) : NaN)) : v; }
const tname = c => (state.dict[c]?.transform === "log10" ? `log10(${c})` : c);
const unitOf = c => state.dict[c]?.unit ? ` (${state.dict[c].unit})` : "";

/* ---------- Formatage ---------- */
function fmt(v, d = 2) {
  if (v === undefined || v === null || !Number.isFinite(v)) return "—";
  if (v !== 0 && (Math.abs(v) < 1e-3 || Math.abs(v) >= 1e7)) return v.toExponential(2).replace(".", ",");
  return v.toLocaleString("fr-FR", { minimumFractionDigits: d, maximumFractionDigits: d });
}
const fmtP = p => !Number.isFinite(p) ? "—" : p < 0.001 ? "< 0,001" : fmt(p, 3);
const stars = p => p < 0.001 ? "***" : p < 0.01 ? "**" : p < 0.05 ? "*" : "";
const opt = (v, cur, label = v) => `<option value="${esc(v)}"${v === cur ? " selected" : ""}>${esc(label)}</option>`;
function toast(msg) { const t = $("#toast"); t.textContent = msg; t.hidden = false; clearTimeout(toast.h); toast.h = setTimeout(() => (t.hidden = true), 2200); }
async function copy(text, what, fallbackEl) {
  try { await navigator.clipboard.writeText(text); toast(`${what} copié`); }
  catch { if (fallbackEl) { fallbackEl.hidden = false; fallbackEl.value = text; fallbackEl.select(); } toast("Copie refusée : le texte est sélectionné, faites Ctrl+C"); }
}

/* ---------- Graphiques SVG ---------- */
const COLORS = ["var(--c1)", "var(--c2)", "var(--c3)", "var(--c4)", "var(--c5)", "var(--c6)"];
const W = 680, H = 420, M = { l: 66, r: 18, t: 16, b: 52 };
function axes(x, y, opts = {}) {
  const pw = W - M.l - M.r, ph = H - M.t - M.b;
  const sx = v => M.l + (v - x.lo) / (x.hi - x.lo) * pw;
  const sy = opts.invertY ? v => M.t + (v - y.lo) / (y.hi - y.lo) * ph : v => H - M.b - (v - y.lo) / (y.hi - y.lo) * ph;
  let s = "";
  for (const t of y.ticks) s += `<line class="grid" x1="${M.l}" x2="${W - M.r}" y1="${sy(t)}" y2="${sy(t)}"/><text class="mono" x="${M.l - 8}" y="${sy(t) + 4}" text-anchor="end">${fmtTick(t, y.step)}</text>`;
  if (x.ticks) for (const t of x.ticks) s += `<line class="grid" x1="${sx(t)}" x2="${sx(t)}" y1="${M.t}" y2="${H - M.b}"/><text class="mono" x="${sx(t)}" y="${H - M.b + 18}" text-anchor="middle">${fmtTick(t, x.step)}</text>`;
  s += `<line class="ax" x1="${M.l}" x2="${W - M.r}" y1="${H - M.b}" y2="${H - M.b}"/><line class="ax" x1="${M.l}" x2="${M.l}" y1="${M.t}" y2="${H - M.b}"/>`;
  s += `<text class="lbl" x="${M.l + pw / 2}" y="${H - 10}" text-anchor="middle">${esc(x.label || "")}</text>`;
  s += `<text class="lbl" transform="translate(16 ${M.t + ph / 2}) rotate(-90)" text-anchor="middle">${esc(y.label || "")}</text>`;
  return { sx, sy, s };
}
function fmtTick(v, step) { const d = step >= 1 ? 0 : Math.min(6, Math.ceil(-Math.log10(step))); return Math.abs(v) >= 1e5 ? v.toLocaleString("fr-FR", { maximumFractionDigits: 0 }) : v.toLocaleString("fr-FR", { maximumFractionDigits: d }); }
const svgWrap = inner => `<div class="chart"><svg viewBox="0 0 ${W} ${H}" role="img">${inner}</svg></div>`;
const legend = items => `<div class="legend">${items.map(([l, c]) => `<span><i style="background:${c}"></i>${esc(l)}</span>`).join("")}</div>`;
const rng = a => { const f = a.filter(Number.isFinite); return [Math.min(...f), Math.max(...f)]; };

function chHist(c) {
  const v = vals(c).filter(Number.isFinite); if (v.length < 2) return "<p class='note'>Pas assez de valeurs.</p>";
  const k = Math.ceil(Math.log2(v.length) + 1), [mn, mx] = rng(v), w = (mx - mn) / k || 1, counts = Array(k).fill(0);
  v.forEach(x => counts[Math.min(k - 1, Math.floor((x - mn) / w))]++);
  const X = GS.niceTicks(mn, mx), Y = GS.niceTicks(0, Math.max(...counts));
  const a = axes({ ...X, label: c + unitOf(c) }, { ...Y, lo: 0, label: "Effectif" });
  let s = a.s; counts.forEach((n, i) => { const x0 = a.sx(mn + i * w), x1 = a.sx(mn + (i + 1) * w); s += `<rect x="${x0 + 1}" y="${a.sy(n)}" width="${Math.max(0, x1 - x0 - 2)}" height="${a.sy(0) - a.sy(n)}" fill="var(--c1)" opacity="0.85"><title>${fmt(mn + i * w)} – ${fmt(mn + (i + 1) * w)} : ${n}</title></rect>`; });
  const d = GS.describe(v); s += `<line x1="${a.sx(d.mean)}" x2="${a.sx(d.mean)}" y1="${M.t}" y2="${H - M.b}" stroke="var(--accent)" stroke-width="2" stroke-dasharray="5 4"/>`;
  return svgWrap(s) + `<p class="cap">${k} classes (règle de Sturges), n = ${v.length}. Tirets : moyenne = ${fmt(d.mean)}${unitOf(c)}.</p>`;
}
function chBox(c, g) {
  const I = idx(), groups = g ? uniq(g).filter(gv => I.some(i => state.rows[i][g] === gv)) : ["Ensemble"];
  const stats = groups.map(gv => GS.describe(vals(c, g ? I.filter(i => state.rows[i][g] === gv) : I)));
  const all = vals(c).filter(Number.isFinite); if (!all.length) return "<p class='note'>Pas de valeurs.</p>";
  const Y = GS.niceTicks(...rng(all)), pw = W - M.l - M.r, bw = pw / groups.length;
  const a = axes({ lo: 0, hi: 1, label: g || "" }, { ...Y, label: c + unitOf(c) });
  let s = a.s;
  groups.forEach((gv, k) => {
    const d = stats[k]; if (!d.n) return; const cx = M.l + bw * (k + 0.5), hw = Math.min(34, bw * 0.3), col = COLORS[k % 6];
    const iqr = d.q3 - d.q1, lo = d.sorted.find(v => v >= d.q1 - 1.5 * iqr), hi = [...d.sorted].reverse().find(v => v <= d.q3 + 1.5 * iqr);
    s += `<line x1="${cx}" x2="${cx}" y1="${a.sy(lo)}" y2="${a.sy(hi)}" stroke="var(--muted)"/><line x1="${cx - hw / 2}" x2="${cx + hw / 2}" y1="${a.sy(lo)}" y2="${a.sy(lo)}" stroke="var(--muted)"/><line x1="${cx - hw / 2}" x2="${cx + hw / 2}" y1="${a.sy(hi)}" y2="${a.sy(hi)}" stroke="var(--muted)"/>`;
    s += `<rect x="${cx - hw}" y="${a.sy(d.q3)}" width="${2 * hw}" height="${Math.max(1, a.sy(d.q1) - a.sy(d.q3))}" fill="${col}" fill-opacity="0.25" stroke="${col}" stroke-width="1.5"><title>${esc(gv)} — n=${d.n}, Q1=${fmt(d.q1)}, médiane=${fmt(d.median)}, Q3=${fmt(d.q3)}</title></rect>`;
    s += `<line x1="${cx - hw}" x2="${cx + hw}" y1="${a.sy(d.median)}" y2="${a.sy(d.median)}" stroke="${col}" stroke-width="2.5"/>`;
    d.sorted.filter(v => v < lo || v > hi).forEach(v => (s += `<circle cx="${cx}" cy="${a.sy(v)}" r="3.5" fill="none" stroke="${col}"/>`));
    s += `<text x="${cx}" y="${H - M.b + 18}" text-anchor="middle">${esc(String(gv).slice(0, 14))}</text><text class="mono" x="${cx}" y="${H - M.b + 32}" text-anchor="middle">n=${d.n}</text>`;
  });
  let an = ""; if (g) { const A = GS.anova(vals(c, I), I.map(i => state.rows[i][g]));
    if (Number.isFinite(A.F)) an = `<p class="verdict ${A.p < 0.05 ? "yes" : "no"}"><b>ANOVA à un facteur :</b> F(${A.k - 1} ; ${A.n - A.k}) = ${fmt(A.F, 2)}, p ${fmtP(A.p)}, η² = ${fmt(A.eta2, 2)}. ${A.p < 0.05 ? `Les moyennes de ${esc(c)} diffèrent significativement selon ${esc(g)} ; ce facteur explique ${fmt(100 * A.eta2, 0)} % de la variabilité.` : `Pas de différence significative entre les groupes au seuil de 5 %.`}</p>`; }
  return svgWrap(s) + `<p class="cap">Boîte : Q1 à Q3, trait épais : médiane, moustaches : 1,5 × écart interquartile, cercles : valeurs extrêmes.</p>` + an;
}
function chScatter(cx, cy, g) {
  const I = idx(), x = tvals(cx, I), y = tvals(cy, I), pts = I.map((i, k) => [x[k], y[k], g ? state.rows[i][g] : "", state.rows[i]]).filter(p => Number.isFinite(p[0]) && Number.isFinite(p[1]));
  if (pts.length < 3) return "<p class='note'>Pas assez de couples de valeurs.</p>";
  const X = GS.niceTicks(...rng(pts.map(p => p[0]))), Y = GS.niceTicks(...rng(pts.map(p => p[1])));
  const a = axes({ ...X, label: tname(cx) + unitOf(cx) }, { ...Y, label: tname(cy) + unitOf(cy) });
  const gs = g ? uniq(g) : [], idc = state.cols.find(c => state.dict[c]?.type === "identifiant");
  let s = a.s; const r = GS.ols(pts.map(p => p[1]), [pts.map(p => p[0])]);
  if (!r.error) { const x0 = X.lo, x1 = X.hi; s += `<line x1="${a.sx(x0)}" x2="${a.sx(x1)}" y1="${a.sy(r.b[0] + r.b[1] * x0)}" y2="${a.sy(r.b[0] + r.b[1] * x1)}" stroke="var(--ink)" stroke-width="1.5" stroke-dasharray="6 4" clip-path="url(#clip)"/>`; }
  s = `<defs><clipPath id="clip"><rect x="${M.l}" y="${M.t}" width="${W - M.l - M.r}" height="${H - M.t - M.b}"/></clipPath></defs>` + s;
  for (const p of pts) { const col = g ? COLORS[gs.indexOf(p[2]) % 6] : "var(--c1)"; s += `<circle cx="${a.sx(p[0])}" cy="${a.sy(p[1])}" r="4.5" fill="${col}" fill-opacity="0.8" stroke="var(--surface)"><title>${esc(idc ? p[3][idc] : "")} ${p[2] ? "· " + esc(p[2]) : ""}\n${cx} = ${fmt(p[0])}\n${cy} = ${fmt(p[1])}</title></circle>`; }
  const c = GS.corr(pts.map(p => p[0]), pts.map(p => p[1]));
  return svgWrap(s) + (g ? legend(gs.map((v, k) => [v, COLORS[k % 6]])) : "") +
    (r.error ? "" : `<p class="cap">Droite des moindres carrés : ${esc(tname(cy))} = ${fmt(r.b[0], 3)} ${r.b[1] < 0 ? "−" : "+"} ${fmt(Math.abs(r.b[1]), 4)} × ${esc(tname(cx))} · R² = ${fmt(r.r2, 3)} · r de Pearson = ${fmt(c.r, 3)} (p ${fmtP(c.p)}) · n = ${pts.length}</p>`);
}
function chProfile(c) {
  const { depth, hole } = state.spatial; if (!depth) return "<p class='note'>Choisissez la colonne de profondeur dans l'onglet Variables.</p>";
  const I = idx(), holes = hole ? uniq(hole) : ["Tous"];
  const v = vals(c, I), d = vals(depth, I); const pts = I.map((i, k) => [v[k], d[k], hole ? state.rows[i][hole] : "Tous"]).filter(p => Number.isFinite(p[0]) && Number.isFinite(p[1]));
  if (!pts.length) return "<p class='note'>Pas de valeurs.</p>";
  const X = GS.niceTicks(...rng(pts.map(p => p[0]))), Y = GS.niceTicks(0, Math.max(...pts.map(p => p[1])));
  const a = axes({ ...X, label: c + unitOf(c) }, { ...Y, lo: 0, label: "Profondeur (m)" }, { invertY: true });
  let s = a.s;
  holes.forEach((h, k) => { const hp = pts.filter(p => p[2] === h).sort((p, q) => p[1] - q[1]); if (!hp.length) return; const col = COLORS[k % 6], dash = k >= 6 ? ' stroke-dasharray="5 3"' : "";
    s += `<polyline fill="none" stroke="${col}" stroke-width="1.6"${dash} points="${hp.map(p => `${a.sx(p[0])},${a.sy(p[1])}`).join(" ")}"/>`;
    hp.forEach(p => (s += `<circle cx="${a.sx(p[0])}" cy="${a.sy(p[1])}" r="3.5" fill="${col}"><title>${esc(h)} · ${fmt(p[1], 1)} m : ${fmt(p[0])}</title></circle>`)); });
  return svgWrap(s) + legend(holes.map((h, k) => [h + (k >= 6 ? " (tirets)" : ""), COLORS[k % 6]])) + `<p class="cap">Profil vertical par ${esc(hole || "ensemble")}, profondeur croissante vers le bas.</p>`;
}
function chMap(c) {
  const { x, y, hole } = state.spatial; if (!x || !y) return "<p class='note'>Choisissez les colonnes X et Y dans l'onglet Variables.</p>";
  const I = idx(), keys = hole ? uniq(hole) : I.map(String), pts = [];
  for (const k of keys) { const J = hole ? I.filter(i => state.rows[i][hole] === k) : [Number(k)]; if (!J.length) continue;
    const mv = c ? GS.describe(vals(c, J)).mean : NaN; pts.push([state.num[x][J[0]], state.num[y][J[0]], mv, k]); }
  const ok = pts.filter(p => Number.isFinite(p[0]) && Number.isFinite(p[1])); if (!ok.length) return "<p class='note'>Pas de coordonnées.</p>";
  let [x0, x1] = rng(ok.map(p => p[0])), [y0, y1] = rng(ok.map(p => p[1]));
  const pw = W - M.l - M.r, ph = H - M.t - M.b, span = Math.max((x1 - x0) / pw, (y1 - y0) / ph) * 1.12 || 1, cxm = (x0 + x1) / 2, cym = (y0 + y1) / 2;
  const X = GS.niceTicks(cxm - span * pw / 2, cxm + span * pw / 2), Y = GS.niceTicks(cym - span * ph / 2, cym + span * ph / 2);
  X.lo = cxm - span * pw / 2; X.hi = cxm + span * pw / 2; Y.lo = cym - span * ph / 2; Y.hi = cym + span * ph / 2;
  X.ticks = X.ticks.filter(t => t >= X.lo && t <= X.hi); Y.ticks = Y.ticks.filter(t => t >= Y.lo && t <= Y.hi);
  const a = axes({ ...X, label: `${x} (${state.spatial.crs})` }, { ...Y, label: y });
  const [v0, v1] = c ? rng(ok.map(p => p[2])) : [0, 1];
  let s = a.s;
  for (const p of ok) { const t = Number.isFinite(p[2]) && v1 > v0 ? (p[2] - v0) / (v1 - v0) : 0.5, col = c ? `color-mix(in srgb, var(--accent) ${Math.round(15 + 85 * t)}%, var(--neg))` : "var(--c1)";
    s += `<circle cx="${a.sx(p[0])}" cy="${a.sy(p[1])}" r="${c ? 6 + 6 * t : 6}" fill="${col}" fill-opacity="0.85" stroke="var(--surface)" stroke-width="1.5"><title>${esc(p[3])}${c ? ` · moyenne ${c} = ${fmt(p[2])}` : ""}</title></circle><text x="${a.sx(p[0]) + 11}" y="${a.sy(p[1]) - 8}" class="mono">${esc(hole ? p[3] : "")}</text>`; }
  return svgWrap(s) + (c ? `<p class="cap">Taille et couleur : moyenne de ${esc(c)} par ${esc(hole || "point")}, de ${fmt(v0)} (bleu, petit) à ${fmt(v1)}${unitOf(c)} (ocre, grand). Échelle identique en X et en Y.</p>` : "");
}
function chResid(r) {
  const X = GS.niceTicks(...rng(r.fitted)), Y = GS.niceTicks(...rng(r.resid));
  const a = axes({ ...X, label: "Valeurs ajustées" }, { ...Y, label: "Résidus" });
  let s = a.s + `<line x1="${M.l}" x2="${W - M.r}" y1="${a.sy(0)}" y2="${a.sy(0)}" stroke="var(--accent)" stroke-width="1.5"/>`;
  r.fitted.forEach((f, k) => (s += `<circle cx="${a.sx(f)}" cy="${a.sy(r.resid[k])}" r="4" fill="var(--c1)" fill-opacity="0.75"/>`));
  return svgWrap(s);
}
function chObsPred(r) {
  const all = [...r.fitted, ...r.Y], T = GS.niceTicks(...rng(all));
  const a = axes({ ...T, label: "Valeurs prédites" }, { ...T, label: "Valeurs observées" });
  let s = a.s + `<line x1="${a.sx(T.lo)}" x2="${a.sx(T.hi)}" y1="${a.sy(T.lo)}" y2="${a.sy(T.hi)}" stroke="var(--accent)" stroke-width="1.5" stroke-dasharray="5 4"/>`;
  r.fitted.forEach((f, k) => (s += `<circle cx="${a.sx(f)}" cy="${a.sy(r.Y[k])}" r="4" fill="var(--c1)" fill-opacity="0.75"/>`));
  return svgWrap(s);
}

/* ---------- Analyses ajoutées : synthèse, valeurs atypiques, normalité, interpolation, prédiction ---------- */
const lab = c => { const l = state.dict[c]?.label || c; return /^[A-Z][a-zé]/.test(l) ? l.charAt(0).toLowerCase() + l.slice(1) : l; };
const strength = r => { const a = Math.abs(r); return a >= 0.8 ? "très forte" : a >= 0.6 ? "forte" : a >= 0.4 ? "modérée" : a >= 0.2 ? "faible" : "très faible"; };
const idCol = () => state.cols.find(c => state.dict[c]?.type === "identifiant") || state.cols[0];

function outliers() {
  const I = idx(), out = [], id = idCol();
  for (const c of quantCols()) {
    const v = tvals(c, I), d = GS.describe(v); if (d.n < 5) continue;
    const iqr = d.q3 - d.q1, lo = d.q1 - 1.5 * iqr, hi = d.q3 + 1.5 * iqr;
    v.forEach((x, k) => { if (Number.isFinite(x) && (x < lo || x > hi)) out.push({ c, id: state.rows[I[k]][id], v: x, lo, hi, side: x < lo ? "basse" : "haute" }); });
  }
  return out;
}
function outlierPanel() {
  const o = outliers();
  return `<section class="panel"><h2>Valeurs atypiques</h2>
    <p class="lead">Règle de Tukey : une valeur est atypique si elle sort de [Q1 − 1,5 × IQR ; Q3 + 1,5 × IQR]. Une valeur atypique n'est pas forcément fausse : vérifiez la fiche d'essai avant de l'exclure.</p>
    ${o.length ? `<div class="tw"><table class="t"><thead><tr><th>Échantillon</th><th>Variable</th><th class="n">Valeur</th><th class="n">Borne basse</th><th class="n">Borne haute</th><th>Sens</th></tr></thead><tbody>
      ${o.map(x => `<tr><td>${esc(x.id)}</td><td>${esc(tname(x.c))}</td><td class="n">${fmt(x.v)}</td><td class="n">${fmt(x.lo)}</td><td class="n">${fmt(x.hi)}</td><td><span class="pill warn">${x.side}</span></td></tr>`).join("")}
    </tbody></table></div>` : `<p class="note">Aucune valeur atypique dans les ${idx().length} lignes retenues.</p>`}</section>`;
}
function groupCol() {
  const prefer = qualCols().filter(c => c !== state.filter.col && c !== state.spatial.hole && uniq(c).length >= 2 && uniq(c).length <= 8);
  return prefer.find(c => /litho|facies|faciès|formation|sol/i.test(c)) || prefer[0] || "";
}
function findings() {
  const I = idx(), q = quantCols(), out = [];
  const pairs = [];
  q.forEach((a, i) => q.forEach((b, j) => { if (j > i) { const c = GS.corr(tvals(a, I), tvals(b, I)); if (Number.isFinite(c.r) && c.p < 0.05) pairs.push({ a, b, ...c }); } }));
  pairs.sort((x, y) => Math.abs(y.r) - Math.abs(x.r));
  pairs.slice(0, 3).forEach(p => out.push({ tag: "Corrélation", text: `Liaison ${strength(p.r)} ${p.r < 0 ? "négative" : "positive"} entre ${lab(p.a)}${state.dict[p.a].transform ? " (log)" : ""} et ${lab(p.b)}${state.dict[p.b].transform ? " (log)" : ""}`, num: `r = ${fmt(p.r, 2)} · p ${fmtP(p.p)} · n = ${p.n}`, go: { tab: "graphes", chart: "scatter", cx: p.a, cy: p.b } }));
  const g = groupCol();
  if (g) {
    const res = q.map(c => ({ c, ...GS.anova(vals(c, I), I.map(i => state.rows[i][g])) })).filter(r => r.p < 0.05).sort((x, y) => y.eta2 - x.eta2);
    res.slice(0, 2).forEach(r => out.push({ tag: "Effet du faciès", text: `${lab(g).replace(/^./, m => m.toUpperCase())} explique ${fmt(100 * r.eta2, 0)} % de la variabilité ${/^[aeiouyhéèêàâîô]/i.test(lab(r.c)) ? "d'" : "de "}${lab(r.c)}`, num: `ANOVA : F = ${fmt(r.F, 1)} · p ${fmtP(r.p)} · ${r.k} groupes`, go: { tab: "graphes", chart: "box", cx: r.c, cg: g } }));
  }
  const ds = q.map(c => ({ c, d: GS.describe(vals(c, I)) })).filter(x => x.d.n > 2 && Number.isFinite(x.d.cv) && !state.dict[x.c].transform && x.c !== state.spatial.depth).sort((x, y) => y.d.cv - x.d.cv)[0];
  if (ds) out.push({ tag: "Dispersion", text: `${lab(ds.c).replace(/^./, m => m.toUpperCase())} est la mesure la plus hétérogène`, num: `CV = ${fmt(ds.d.cv, 0)} % · de ${fmt(ds.d.min, 1)} à ${fmt(ds.d.max, 1)}${unitOf(ds.c)}`, go: { tab: "graphes", chart: "hist", cx: ds.c } });
  const o = outliers();
  out.push({ tag: "Contrôle", text: o.length ? `${o.length} valeur${o.length > 1 ? "s" : ""} atypique${o.length > 1 ? "s" : ""} à vérifier` : "Aucune valeur atypique (règle 1,5 × IQR)", num: o.length ? o.slice(0, 3).map(x => `${x.id} · ${tname(x.c)}`).join(" ; ") + (o.length > 3 ? " …" : "") : `${I.length} lignes contrôlées`, go: { tab: "stats" } });
  return out;
}
function synthese() {
  const I = idx(), q = quantCols(), hole = state.spatial.hole, depth = state.spatial.depth;
  const miss = q.reduce((s, c) => s + vals(c, I).filter(v => !Number.isFinite(v)).length, 0);
  const dmax = depth ? Math.max(...vals(depth, I).filter(Number.isFinite)) : NaN;
  const piezo = q.find(c => /piezo|nappe|niveau/i.test(c));
  const F = findings();
  return `<section class="panel"><h2>Synthèse de ${esc(state.name || "l'analyse")}</h2>
    <p class="lead">Lecture automatique des données retenues. Cliquez sur un résultat pour ouvrir le graphique qui le montre.</p>
    <div class="kgrid">
      <div class="kpi"><div class="v">${I.length}<small> / ${state.rows.length}</small></div><div class="l">Échantillons retenus</div></div>
      ${hole ? `<div class="kpi"><div class="v">${new Set(I.map(i => state.rows[i][hole])).size}</div><div class="l">Sondages</div></div>` : ""}
      <div class="kpi"><div class="v">${q.length}</div><div class="l">Variables mesurées</div></div>
      ${Number.isFinite(dmax) ? `<div class="kpi"><div class="v">${fmt(dmax, 1)}<small> m</small></div><div class="l">Profondeur maximale</div></div>` : ""}
      <div class="kpi"><div class="v">${miss}</div><div class="l">Valeurs manquantes</div></div>
    </div></section>
  <div class="hero">
    <section class="panel"><h2>Ce que montrent les données</h2><p class="lead">Résultats significatifs au seuil de 5 %, classés par importance.</p>
      <div class="find">${F.map((f, k) => `<button data-go="${k}"><span class="tag">${esc(f.tag)}</span><span class="tx">${esc(f.text)}</span><span class="nm">${esc(f.num)}</span></button>`).join("")}</div></section>
    <section class="panel"><h2>${piezo ? "Carte piézométrique" : "Implantation des sondages"}</h2><p class="lead">${piezo ? `Interpolation de ${esc(lab(piezo))} entre les sondages.` : "Position des points de mesure."}</p>
      ${piezo ? chIDW(piezo, true) : chMap("")}</section>
  </div>`;
}
after.synthese = () => { const F = findings(); document.querySelectorAll("[data-go]").forEach(b => (b.onclick = () => { const g = F[+b.dataset.go].go; if (g.chart) state.ui.chart = g.chart; if (g.cx) state.ui.cx = g.cx; if (g.cy) state.ui.cy = g.cy; state.ui.cg = g.cg || (g.chart === "scatter" ? state.ui.cg : ""); state.jump = g.tab; render(); })); };

function chQQ(c) {
  const v = tvals(c).filter(Number.isFinite).sort((a, b) => a - b), n = v.length; if (n < 5) return "<p class='note'>Pas assez de valeurs.</p>";
  const z = v.map((_, i) => GS.normInv((i + 1 - 0.375) / (n + 0.25))), d = GS.describe(v);
  const X = GS.niceTicks(z[0], z[n - 1]), Y = GS.niceTicks(v[0], v[n - 1]);
  const a = axes({ ...X, label: "Quantiles théoriques de la loi normale" }, { ...Y, label: tname(c) + (state.dict[c].transform ? "" : unitOf(c)) });
  const slope = (d.q3 - d.q1) / 1.349, mid = (d.q1 + d.q3) / 2, id = idCol(), I = idx(), tv = tvals(c);
  let s = `<defs><clipPath id="clipq"><rect x="${M.l}" y="${M.t}" width="${W - M.l - M.r}" height="${H - M.t - M.b}"/></clipPath></defs>` + a.s;
  s += `<line x1="${a.sx(X.lo)}" x2="${a.sx(X.hi)}" y1="${a.sy(mid + slope * X.lo)}" y2="${a.sy(mid + slope * X.hi)}" stroke="var(--pos)" stroke-width="1.5" stroke-dasharray="6 4" clip-path="url(#clipq)"/>`;
  v.forEach((x, i) => (s += `<circle cx="${a.sx(z[i])}" cy="${a.sy(x)}" r="4" fill="var(--c1)" fill-opacity="0.8"><title>${fmt(x)} (rang ${i + 1}/${n})</title></circle>`));
  const sk = d.skew, verdict = Math.abs(sk) < 0.5 ? "La distribution est à peu près symétrique : l'hypothèse de normalité est raisonnable." : Math.abs(sk) < 1 ? `Asymétrie modérée ${sk > 0 ? "vers les fortes valeurs" : "vers les faibles valeurs"} : interprétez les moyennes avec prudence.` : `Forte asymétrie ${sk > 0 ? "à droite" : "à gauche"} : préférez la médiane, Spearman, ou une transformation log10.`;
  let gap = 0; for (let i = 1; i < n; i++) gap = Math.max(gap, v[i] - v[i - 1]);
  const bimodal = n >= 10 && gap > 0.15 * (v[n - 1] - v[0]);
  const text = bimodal ? `Les points forment deux paliers séparés par un saut de ${fmt(gap, 1)} : la variable n'est pas normale. Les données mélangent probablement deux populations (par exemple sols fins et sols grenus) : analysez-les séparément avec un regroupement ou un filtre.` : verdict;
  return svgWrap(s) + `<p class="cap">Si les points suivent la droite, la variable suit une loi normale. Asymétrie = ${fmt(sk, 2)}, n = ${n}.</p><p class="verdict ${Math.abs(sk) < 0.5 && !bimodal ? "yes" : "no"}">${text}</p>`;
}

function mapPoints(c) {
  const { x, y, hole } = state.spatial, I = idx(), keys = hole ? uniq(hole) : I.map(String), pts = [];
  for (const k of keys) { const J = hole ? I.filter(i => state.rows[i][hole] === k) : [Number(k)]; if (!J.length) continue;
    pts.push([state.num[x][J[0]], state.num[y][J[0]], c ? GS.describe(tvals(c, J)).mean : NaN, k]); }
  return pts.filter(p => Number.isFinite(p[0]) && Number.isFinite(p[1]));
}
function chIDW(c, compact) {
  const { x, y, hole } = state.spatial; if (!x || !y) return "<p class='note'>Choisissez les colonnes X et Y dans l'onglet Variables.</p>";
  const pts = mapPoints(c).filter(p => Number.isFinite(p[2])); if (pts.length < 3) return "<p class='note'>Il faut au moins 3 points avec une valeur pour interpoler.</p>";
  let [x0, x1] = rng(pts.map(p => p[0])), [y0, y1] = rng(pts.map(p => p[1]));
  const pw = W - M.l - M.r, ph = H - M.t - M.b, span = Math.max((x1 - x0) / pw, (y1 - y0) / ph) * 1.15 || 1, cx = (x0 + x1) / 2, cy = (y0 + y1) / 2;
  const X = GS.niceTicks(cx - span * pw / 2, cx + span * pw / 2), Y = GS.niceTicks(cy - span * ph / 2, cy + span * ph / 2);
  X.lo = cx - span * pw / 2; X.hi = cx + span * pw / 2; Y.lo = cy - span * ph / 2; Y.hi = cy + span * ph / 2;
  X.ticks = X.ticks.filter(t => t >= X.lo && t <= X.hi); Y.ticks = Y.ticks.filter(t => t >= Y.lo && t <= Y.hi);
  const a = axes({ ...X, label: `${x} (${state.spatial.crs})` }, { ...Y, label: y });
  const [v0, v1] = rng(pts.map(p => p[2])), NC = 6, step = (v1 - v0) / NC || 1, G = 64, R = Math.round(G * ph / pw), cw = pw / G, chh = ph / R;
  const est = (gx, gy) => { let sw = 0, sv = 0; for (const p of pts) { const d2 = (p[0] - gx) ** 2 + (p[1] - gy) ** 2; if (d2 < 1e-9) return p[2]; const w = 1 / d2; sw += w; sv += w * p[2]; } return sv / sw; };
  const shade = k => `color-mix(in srgb, var(--neg) ${Math.round(100 - k * 100 / (NC - 1))}%, var(--pos))`;
  let cells = "";
  for (let j = 0; j < R; j++) for (let i = 0; i < G; i++) {
    const gx = X.lo + (i + 0.5) / G * (X.hi - X.lo), gy = Y.hi - (j + 0.5) / R * (Y.hi - Y.lo), k = Math.min(NC - 1, Math.max(0, Math.floor((est(gx, gy) - v0) / step)));
    cells += `<rect x="${(M.l + i * cw).toFixed(1)}" y="${(M.t + j * chh).toFixed(1)}" width="${(cw + 0.6).toFixed(1)}" height="${(chh + 0.6).toFixed(1)}" fill="${shade(k)}"/>`;
  }
  let s = `<g opacity="0.55" shape-rendering="crispEdges">${cells}</g>` + a.s;
  for (const p of pts) s += `<circle cx="${a.sx(p[0])}" cy="${a.sy(p[1])}" r="5" fill="var(--surface)" stroke="var(--ink)" stroke-width="1.5"><title>${esc(p[3])}\n${tname(c)} = ${fmt(p[2])}</title></circle><text x="${a.sx(p[0]) + 8}" y="${a.sy(p[1]) - 7}" class="mono" style="fill:var(--ink)">${esc(hole ? p[3] : "")}</text>`;
  const scale = `<div class="scale">${Array.from({ length: NC }, (_, k) => `<span style="--sw:${shade(k)};opacity:.85">${fmt(v0 + k * step, 1)}–${fmt(v0 + (k + 1) * step, 1)}</span>`).join("")}</div>`;
  return svgWrap(s) + scale + `<p class="cap">${compact ? "" : `Moyenne de ${esc(tname(c))}${unitOf(c)} par ${esc(hole || "point")}, interpolée par inverse du carré de la distance (IDW) sur une grille de ${G} × ${R}. `}L'IDW est indicative : elle ne donne pas d'incertitude, contrairement au krigeage, et reste peu fiable loin des sondages.</p>`;
}

function regInterp(r) {
  const yl = lab(r.y) + (state.dict[r.y].transform ? " (en log10)" : ""), uy = state.dict[r.y].transform ? "" : (state.dict[r.y].unit ? " " + state.dict[r.y].unit : ""), multi = r.x.length > 1;
  const q = r.r2 >= 0.7 ? "bon" : r.r2 >= 0.4 ? "moyen" : "faible";
  const parts = [`<p>Le modèle explique <b>${fmt(100 * r.r2, 0)} %</b> de la variance de ${esc(yl)} : pouvoir explicatif ${q}${r.pF < 0.05 ? ", et le modèle est globalement significatif" : ", et le modèle n'est pas significatif"} (p ${fmtP(r.pF)}).</p>`];
  r.x.forEach((c, k) => {
    const b = r.b[k + 1], p = r.pv[k + 1], ux = state.dict[c].transform ? "unité de log10" : (state.dict[c].unit || "unité");
    parts.push(p < 0.05
      ? `<p>Quand ${esc(lab(c))} augmente de 1 ${esc(ux)}, ${esc(yl)} ${b > 0 ? "augmente" : "diminue"} en moyenne de <b>${fmt(Math.abs(b), 3)}${esc(uy)}</b>${multi ? ", les autres variables restant constantes" : ""} (p ${fmtP(p)}).</p>`
      : `<p>${esc(lab(c)).replace(/^./, m => m.toUpperCase())} n'a pas d'effet significatif au seuil de 5 % (p = ${fmtP(p)}) : on peut essayer le modèle sans cette variable.</p>`);
  });
  const col = r.x.filter((_, k) => r.vif[k] > 5);
  if (col.length > 1) parts.push(`<p class="verdict no">${col.map(c => esc(lab(c))).join(" et ")} sont liées entre elles (VIF > 5). Le modèle reste utilisable pour prédire, mais l'effet propre de chacune est mal séparé.</p>`);
  return parts.join("");
}
function predict() {
  const r = state.ui.reg, x0 = [1, ...r.x.map((_, k) => GS.toNum($("#px-" + k).value))], out = $("#predOut");
  if (x0.some(v => !Number.isFinite(v))) { out.innerHTML = `<p class="note">Remplissez toutes les valeurs.</p>`; return; }
  const yh = x0.reduce((s, v, k) => s + v * r.b[k], 0), h = x0.reduce((s, vi, i) => s + vi * x0.reduce((t, vj, j) => t + r.inv[i][j] * vj, 0), 0);
  const half = GS.tInv(0.05, r.df) * Math.sqrt(r.s2 * (1 + h)), u = state.dict[r.y].transform ? "" : (state.dict[r.y].unit ? " " + state.dict[r.y].unit : "");
  const outside = r.x.filter((c, k) => { const [mn, mx] = rng(r.xr[k]); return x0[k + 1] < mn || x0[k + 1] > mx; });
  out.innerHTML = `<div class="big">${esc(tname(r.y))} ≈ ${fmt(yh, 2)}${esc(u)}</div>
    <div class="note">Intervalle de prédiction à 95 % : ${fmt(yh - half, 2)} à ${fmt(yh + half, 2)}${esc(u)}${state.dict[r.y].transform ? ` · soit ${esc(r.y)} ≈ ${fmt(10 ** yh)} (de ${fmt(10 ** (yh - half))} à ${fmt(10 ** (yh + half))})${unitOf(r.y)}` : ""}</div>
    ${outside.length ? `<p class="verdict no">Extrapolation : ${outside.map(c => esc(tname(c))).join(", ")} sort de la plage des données du modèle. La prédiction est peu fiable.</p>` : ""}`;
}

/* info-bulles rapides (remplacent les <title> SVG) */
const TIP = document.createElement("div"); TIP.className = "tip"; TIP.hidden = true; document.body.appendChild(TIP);
function bindTips() {
  document.querySelectorAll("#main svg title").forEach(t => { t.parentNode.setAttribute("data-tip", t.textContent); t.remove(); });
}
document.addEventListener("pointerover", e => { const el = e.target.closest?.("[data-tip]"); if (!el) { TIP.hidden = true; return; } TIP.textContent = el.dataset.tip; TIP.hidden = false; });
document.addEventListener("pointermove", e => { if (TIP.hidden) return; const w = TIP.offsetWidth, h = TIP.offsetHeight; TIP.style.left = Math.min(innerWidth - w - 8, e.clientX + 14) + "px"; TIP.style.top = Math.max(8, e.clientY - h - 12) + "px"; });
document.addEventListener("scroll", () => (TIP.hidden = true), true);

/* ---------- Onglets ---------- */
function renderTabs() {
  $("#tabs").innerHTML = TABS.map(([k, l], i) => `<button data-tab="${k}" aria-current="${state.tab === k}"><span class="k">${String(i + 1).padStart(2, "0")}</span><span class="lb">${l}</span></button>`).join("");
  $("#dsname").textContent = state.name ? `${state.name} · ${idx().length}/${state.rows.length} lignes` : "aucune donnée";
}
const VIEWS = () => ({ synthese, donnees, variables, stats, graphes, correl, regression, rapport });
let anchorId = null, spyObs = null;
function render() {
  renderTabs();
  const a = anchorId && document.getElementById(anchorId), top = a ? a.getBoundingClientRect().top : 0, V = VIEWS();
  $("#main").innerHTML = TABS.map(([k, l], i) => `<div class="step" id="s-${k}"><div class="stephead"><span>${String(i + 1).padStart(2, "0")}</span>${l}</div>${V[k]()}</div>`).join("");
  TABS.forEach(([k]) => after[k]?.()); bindTips(); spy(); progress();
  if (state.jump) { const el = $("#s-" + state.jump); state.jump = null; el?.scrollIntoView({ block: "start" }); }
  else if (a) { const el = document.getElementById(anchorId); if (el) scrollBy(0, el.getBoundingClientRect().top - top); }
}
/* garde la section en cours à la même place quand la page se recalcule */
["pointerdown", "focusin", "input", "change", "click"].forEach(ev => $("#main").addEventListener(ev, e => { const s = e.target.closest?.(".step"); if (s) anchorId = s.id; }, true));
function spy() {
  spyObs?.disconnect();
  spyObs = new IntersectionObserver(es => es.forEach(e => { if (!e.isIntersecting) return; state.tab = e.target.id.slice(2);
    document.querySelectorAll("#tabs [data-tab]").forEach(b => b.setAttribute("aria-current", b.dataset.tab === state.tab ? "true" : "false")); }), { rootMargin: "-25% 0px -65% 0px" });
  document.querySelectorAll(".step").forEach(s => spyObs.observe(s));
}
const progress = () => { const h = document.documentElement.scrollHeight - innerHeight; $("#prog").style.width = (h > 0 ? Math.min(100, 100 * scrollY / h) : 0) + "%"; };
addEventListener("scroll", progress, { passive: true }); addEventListener("resize", progress);
function goTo(k) { const el = $("#s-" + k); if (!el) return; el.scrollIntoView({ block: "start", behavior: matchMedia("(prefers-reduced-motion: reduce)").matches ? "auto" : "smooth" }); }


function donnees() {
  const n = state.rows.length, I = idx(), fc = state.filter.col;
  const qc = state.cols.map(c => {
    const d = state.dict[c], raw = state.rows.map(r => r[c]), miss = raw.filter(v => v === "").length;
    let out = 0; if (d.type === "quantitative") { const lo = d.min === "" ? -Infinity : +d.min, hi = d.max === "" ? Infinity : +d.max; out = state.num[c].filter(v => Number.isFinite(v) && (v < lo || v > hi)).length; }
    let bad = 0; if (d.type === "quantitative") bad = raw.filter((v, i) => v !== "" && !Number.isFinite(state.num[c][i])).length;
    const dup = d.type === "identifiant" ? raw.length - new Set(raw).size : 0;
    return { c, d, miss, out, bad, dup };
  });
  const issues = qc.filter(q => q.miss || q.out || q.bad || q.dup);
  const excluded = state.rows.map((r, i) => i).filter(i => !I.includes(i));
  const idc = state.cols.find(c => state.dict[c]?.type === "identifiant") || state.cols[0];
  return `
  <section class="panel">
    <h2>Importer des données</h2>
    <p class="lead">Fichier CSV (séparateur ; , ou tabulation, décimale point ou virgule) ou Excel (.xlsx). Les données restent dans votre navigateur et ne sont jamais modifiées : les filtres et exclusions sont notés dans le rapport.</p>
    <div class="row">
      <span class="file b primary" role="button">Choisir un fichier…<input type="file" id="file" accept=".csv,.txt,.tsv,.xlsx,.xls"></span>
      <button class="b" id="loadSample">Recharger le jeu d'exemple</button>
      <span class="status">${esc(state.name)} · ${n} lignes × ${state.cols.length} colonnes · séparateur « ${state.delim === "\t" ? "tab" : esc(state.delim)} »</span>
    </div>
    <details style="margin-top:12px"><summary class="note" style="cursor:pointer">Coller des données depuis un tableur</summary>
      <textarea id="paste" placeholder="Collez ici les cellules copiées depuis Excel ou LibreOffice, avec la ligne d'en-tête."></textarea>
      <div class="row" style="margin-top:8px"><button class="b" id="importPaste">Importer le texte collé</button></div>
    </details>
    <p class="err" id="importErr" hidden></p>
  </section>
  <div class="grid2">
    <section class="panel">
      <h2>Filtre des lignes</h2>
      <p class="lead">Seules les lignes retenues entrent dans les calculs. ${I.length} sur ${n} lignes retenues.</p>
      <div class="row"><label class="f">Colonne de filtre<select id="fcol">${opt("", fc, "Aucun filtre")}${qualCols().map(c => opt(c, fc)).join("")}</select></label></div>
      ${fc ? `<div class="checks" style="margin-top:12px">${uniq(fc).map(v => `<label><input type="checkbox" class="fval" value="${esc(v)}"${state.filter.values.includes(v) ? " checked" : ""}> ${esc(v)} <span class="note">(${state.rows.filter(r => r[fc] === v).length})</span></label>`).join("")}</div>` : ""}
      ${excluded.length ? `<p class="note" style="margin-top:12px">Lignes exclues : ${excluded.map(i => esc(state.rows[i][idc])).join(", ")}</p>` : ""}
    </section>
    <section class="panel">
      <h2>Contrôle qualité</h2>
      <p class="lead">${issues.length ? `${issues.length} colonne(s) à vérifier. Les bornes se règlent dans l'onglet Variables.` : "Aucun problème détecté."}</p>
      ${issues.length ? `<div class="tw"><table class="t"><thead><tr><th>Variable</th><th class="n">Manquantes</th><th class="n">Non numériques</th><th class="n">Hors bornes</th><th class="n">Doublons</th></tr></thead><tbody>
        ${issues.map(q => `<tr><td>${esc(q.c)}</td><td class="n">${q.miss || ""}</td><td class="n">${q.bad || ""}</td><td class="n">${q.out ? `<span class="pill warn">${q.out}</span>` : ""}</td><td class="n">${q.dup ? `<span class="pill bad">${q.dup}</span>` : ""}</td></tr>`).join("")}
      </tbody></table></div>` : ""}
    </section>
  </div>
  <section class="panel">
    <h2>Aperçu</h2>
    <p class="lead">Les 25 premières lignes. Les lignes grisées sont exclues par le filtre.</p>
    <div class="tw tall"><table class="t"><thead><tr>${state.cols.map(c => `<th${state.dict[c].type === "quantitative" || state.dict[c].type === "coordonnee" ? ' class="n"' : ""}>${esc(c)}</th>`).join("")}</tr></thead><tbody>
      ${state.rows.slice(0, 25).map((r, i) => `<tr${I.includes(i) ? "" : ' class="dim"'}>${state.cols.map(c => `<td${state.dict[c].type === "quantitative" || state.dict[c].type === "coordonnee" ? ' class="n"' : ""}>${r[c] === "" ? '<span class="pill bad">vide</span>' : esc(r[c])}</td>`).join("")}</tr>`).join("")}
    </tbody></table></div>
  </section>`;
}
after.donnees = () => {
  $("#file").onchange = async e => { const f = e.target.files[0]; if (!f) return; try { await importFile(f); state.jump = "variables"; render(); toast(`${f.name} importé`); } catch (err) { const el = $("#importErr"); el.hidden = false; el.textContent = `Import impossible : ${err.message}`; } };
  $("#loadSample").onclick = () => { loadSample(); render(); toast("Jeu d'exemple rechargé"); };
  $("#importPaste").onclick = () => { try { loadText($("#paste").value, "données collées"); state.jump = "variables"; render(); toast("Données importées"); } catch (err) { const el = $("#importErr"); el.hidden = false; el.textContent = `Import impossible : ${err.message}`; } };
  $("#fcol").onchange = e => { const c = e.target.value; state.filter = { col: c, values: c ? uniq(c) : [] }; render(); };
  document.querySelectorAll(".fval").forEach(cb => (cb.onchange = () => { state.filter.values = [...document.querySelectorAll(".fval:checked")].map(x => x.value); render(); }));
};
async function importFile(f) {
  if (/\.xlsx?$/i.test(f.name)) {
    if (!window.XLSX) await new Promise((ok, ko) => { const s = document.createElement("script"); s.src = "https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"; s.onload = ok; s.onerror = () => ko(new Error("le lecteur Excel n'a pas pu être chargé ; enregistrez le fichier en CSV")); document.head.appendChild(s); });
    const wb = XLSX.read(await f.arrayBuffer(), { type: "array" }); const ws = wb.Sheets[wb.SheetNames[0]];
    loadText(XLSX.utils.sheet_to_csv(ws, { FS: ";", blankrows: false }), f.name);
  } else loadText(await f.text(), f.name);
}

function variables() {
  const sp = state.spatial, all = state.cols;
  const sel = (k, lbl) => `<label class="f">${lbl}<select data-sp="${k}">${opt("", sp[k], "—")}${all.map(c => opt(c, sp[k])).join("")}</select></label>`;
  return `
  <section class="panel">
    <h2>Contexte spatial</h2>
    <p class="lead">Indiquez quelles colonnes situent chaque mesure. Elles servent au profil vertical, à la carte des points et au rapport.</p>
    <div class="row">${sel("hole", "Sondage / forage")}${sel("x", "X (Est)")}${sel("y", "Y (Nord)")}${sel("z", "Z (cote)")}${sel("depth", "Profondeur")}
      <label class="f">Système de coordonnées<input type="text" id="crs" value="${esc(sp.crs)}" placeholder="ex. UTM 31N – Nord Sahara 1959"></label></div>
  </section>
  <section class="panel">
    <h2>Dictionnaire des variables</h2>
    <p class="lead">Le type décide de l'usage de la variable : les quantitatives entrent dans les statistiques, corrélations et régressions, les qualitatives servent au regroupement et au filtrage. La transformation log10 s'applique aux corrélations, régressions et nuages de points.</p>
    <div class="tw tall"><table class="t"><thead><tr><th>Colonne</th><th>Libellé</th><th>Type</th><th>Unité</th><th>Min plausible</th><th>Max plausible</th><th>Transformation</th></tr></thead><tbody>
    ${all.map(c => { const d = state.dict[c]; return `<tr data-col="${esc(c)}"><td><code>${esc(c)}</code></td>
      <td><input type="text" data-k="label" id="lbl-${esc(c)}" value="${esc(d.label)}"></td>
      <td><select data-k="type" id="typ-${esc(c)}">${TYPES.map(([v, l]) => opt(v, d.type, l)).join("")}</select></td>
      <td><input type="text" data-k="unit" id="u-${esc(c)}" value="${esc(d.unit)}" style="min-width:70px;width:80px"></td>
      <td><input type="text" class="num" data-k="min" id="mn-${esc(c)}" value="${esc(d.min)}"${d.type !== "quantitative" ? " disabled" : ""}></td>
      <td><input type="text" class="num" data-k="max" id="mx-${esc(c)}" value="${esc(d.max)}"${d.type !== "quantitative" ? " disabled" : ""}></td>
      <td><select data-k="transform" id="tr-${esc(c)}"${d.type !== "quantitative" ? " disabled" : ""}>${opt("", d.transform, "aucune")}${opt("log10", d.transform, "log10")}</select></td></tr>`; }).join("")}
    </tbody></table></div>
    <div class="row" style="margin-top:12px">
      <button class="b" id="copyDict">Copier le dictionnaire (JSON)</button>
      <span class="file b" role="button">Charger un dictionnaire (JSON)…<input type="file" id="dictFile" accept=".json"></span>
    </div>
    <textarea id="dictOut" hidden readonly></textarea>
  </section>`;
}
after.variables = () => {
  document.querySelectorAll("[data-sp]").forEach(s => (s.onchange = () => { state.spatial[s.dataset.sp] = s.value; }));
  $("#crs").oninput = e => (state.spatial.crs = e.target.value);
  document.querySelectorAll("tr[data-col] [data-k]").forEach(el => (el.onchange = () => {
    const c = el.closest("tr").dataset.col, k = el.dataset.k; let v = el.value;
    if (k === "min" || k === "max") v = v.trim() === "" ? "" : GS.toNum(v);
    state.dict[c][k] = Number.isNaN(v) ? "" : v;
    if (k === "type") { state.ui.cvars = null; render(); } else renderTabs();
  }));
  $("#copyDict").onclick = () => copy(JSON.stringify({ version: VERSION, spatial: state.spatial, variables: state.dict }, null, 2), "Dictionnaire", $("#dictOut"));
  $("#dictFile").onchange = async e => { try { const j = JSON.parse(await e.target.files[0].text()); for (const [c, d] of Object.entries(j.variables || {})) if (state.dict[c]) state.dict[c] = { ...state.dict[c], ...d }; if (j.spatial) state.spatial = { ...state.spatial, ...j.spatial }; render(); toast("Dictionnaire appliqué"); } catch { toast("Fichier JSON illisible"); } };
};

function statRows(cols, I) { return cols.map(c => ({ c, d: GS.describe(vals(c, I)) })); }
function statsCSV() {
  const g = state.ui.group, I = idx(), groups = g ? uniq(g) : [null], head = ["variable", "unite", ...(g ? [g] : []), "n", "manquantes", "moyenne", "mediane", "ecart_type", "cv_pct", "min", "q1", "q3", "max", "asymetrie"];
  const lines = [head.join(";")];
  for (const gv of groups) { const J = gv === null ? I : I.filter(i => state.rows[i][g] === gv);
    for (const { c, d } of statRows(quantCols(), J)) lines.push([c, state.dict[c].unit, ...(g ? [gv] : []), d.n, d.missing, d.mean, d.median, d.sd, d.cv, d.min, d.q1, d.q3, d.max, d.skew].map(v => (typeof v === "number" ? (Number.isFinite(v) ? +v.toPrecision(8) : "") : v ?? "")).join(";")); }
  return lines.join("\n");
}
function statsTable(I, groupLabel) {
  return `<div class="tw"><table class="t"><thead><tr><th>Variable</th>${groupLabel ? "<th>Groupe</th>" : ""}<th class="n">n</th><th class="n">Manq.</th><th class="n">Moyenne</th><th class="n">Médiane</th><th class="n">Écart-type</th><th class="n">CV %</th><th class="n">Min</th><th class="n">Q1</th><th class="n">Q3</th><th class="n">Max</th><th class="n">Asym.</th></tr></thead><tbody>
  ${statRows(quantCols(), I).map(({ c, d }) => `<tr><td>${esc(c)} <span class="note">${esc(state.dict[c].unit)}</span></td>${groupLabel ? `<td>${esc(groupLabel)}</td>` : ""}<td class="n">${d.n}</td><td class="n">${d.missing || ""}</td><td class="n">${fmt(d.mean)}</td><td class="n">${fmt(d.median)}</td><td class="n">${fmt(d.sd)}</td><td class="n">${fmt(d.cv, 1)}</td><td class="n">${fmt(d.min)}</td><td class="n">${fmt(d.q1)}</td><td class="n">${fmt(d.q3)}</td><td class="n">${fmt(d.max)}</td><td class="n">${fmt(d.skew)}</td></tr>`).join("")}
  </tbody></table></div>`;
}
function stats() {
  const g = state.ui.group, I = idx();
  return `
  <section class="panel">
    <h2>Statistiques descriptives</h2>
    <p class="lead">Écart-type et CV calculés sur l'échantillon (n − 1), quartiles par interpolation linéaire, valeurs manquantes exclues variable par variable. ${I.length} lignes retenues.</p>
    <div class="row"><label class="f">Regrouper par<select id="grp">${opt("", g, "Aucun regroupement")}${qualCols().map(c => opt(c, g)).join("")}</select></label>
      <button class="b" id="copyStats">Copier le tableau (CSV)</button></div>
    <textarea id="statsOut" hidden readonly></textarea>
    <div style="margin-top:14px;display:grid;gap:14px">
    ${g ? uniq(g).map(gv => { const J = I.filter(i => state.rows[i][g] === gv); return J.length ? `<div><h3 style="font:600 .95rem var(--f-display);margin:0 0 6px">${esc(g)} = ${esc(gv)} <span class="note">(${J.length} lignes)</span></h3>${statsTable(J)}</div>` : ""; }).join("") : statsTable(I)}
    </div>
  </section>
  ${outlierPanel()}
  <section class="panel">
    <h2>Fréquences des variables qualitatives</h2>
    <div class="grid2">${qualCols().map(c => { const vs = uniq(c), tot = I.length; return `<div><div class="tw"><table class="t"><thead><tr><th>${esc(c)}</th><th class="n">Effectif</th><th class="n">%</th></tr></thead><tbody>${vs.map(v => { const k = I.filter(i => state.rows[i][c] === v).length; return `<tr><td>${esc(v)}</td><td class="n">${k}</td><td class="n">${fmt(100 * k / tot, 1)}</td></tr>`; }).join("")}</tbody></table></div></div>`; }).join("")}</div>
  </section>`;
}
after.stats = () => { $("#grp").onchange = e => { state.ui.group = e.target.value; render(); }; $("#copyStats").onclick = () => copy(statsCSV(), "Tableau", $("#statsOut")); };

function graphes() {
  const u = state.ui, q = quantCols(), types = [["scatter", "Nuage de points"], ["hist", "Histogramme"], ["qq", "Diagramme Q-Q (normalité)"], ["box", "Boîte à moustaches + ANOVA"], ["profile", "Profil vertical"], ["map", "Carte des points"], ["idw", "Carte interpolée (IDW)"]];
  const vsel = (id, cur, lbl, none) => `<label class="f">${lbl}<select id="${id}">${none ? opt("", cur, none) : ""}${q.map(c => opt(c, cur)).join("")}</select></label>`;
  const gsel = `<label class="f">Couleur / groupe<select id="cg">${opt("", u.cg, "Aucun")}${qualCols().map(c => opt(c, u.cg)).join("")}</select></label>`;
  let ctrl = "", body = "";
  if (u.chart === "scatter") { ctrl = vsel("cx", u.cx, "Variable X") + vsel("cy", u.cy, "Variable Y") + gsel; body = chScatter(u.cx, u.cy, u.cg); }
  if (u.chart === "hist") { ctrl = vsel("cx", u.cx, "Variable"); body = chHist(u.cx); }
  if (u.chart === "box") { ctrl = vsel("cx", u.cx, "Variable") + gsel; body = chBox(u.cx, u.cg); }
  if (u.chart === "profile") { ctrl = vsel("cx", u.cx, "Variable"); body = chProfile(u.cx); }
  if (u.chart === "qq") { ctrl = vsel("cx", u.cx, "Variable"); body = chQQ(u.cx); }
  if (u.chart === "idw") { ctrl = vsel("cx", u.cx, "Variable interpolée"); body = chIDW(u.cx); }
  if (u.chart === "map") { ctrl = vsel("cx", u.cx, "Variable représentée", "Aucune (positions seules)"); body = chMap(u.cx); }
  return `<section class="panel"><h2>Graphiques</h2><p class="lead">Survolez un point pour voir l'échantillon et ses valeurs.</p>
    <div class="row"><label class="f">Type<select id="ctype">${types.map(([v, l]) => opt(v, u.chart, l)).join("")}</select></label>${ctrl}</div>
    <div style="margin-top:16px">${body}</div></section>`;
}
after.graphes = () => { ["ctype", "cx", "cy", "cg"].forEach(id => { const el = $("#" + id); if (el) el.onchange = () => { state.ui[id === "ctype" ? "chart" : id] = el.value; render(); }; }); };

function corrCompute() {
  const u = state.ui, vars = u.cvars || quantCols(), M = vars.map(a => vars.map(b => GS.corr(tvals(a), tvals(b), u.cmethod)));
  return { vars, M, method: u.cmethod };
}
function correl() {
  const u = state.ui, q = quantCols(); if (!u.cvars) u.cvars = q.slice();
  const R = (u.corrRes = corrCompute()), V = R.vars, n = V.length;
  const cell = Math.max(30, Math.min(52, 560 / Math.max(1, n))), lab = 170, size = lab + n * cell + 10;
  let s = "";
  V.forEach((a, i) => { s += `<text x="${lab - 8}" y="${lab + i * cell + cell / 2 + 4}" text-anchor="end">${esc(tname(a)).slice(0, 26)}</text>`;
    s += `<text transform="translate(${lab + i * cell + cell / 2 + 4} ${lab - 8}) rotate(-55)" >${esc(tname(a)).slice(0, 26)}</text>`;
    V.forEach((b, j) => { const r = R.M[i][j].r, pct = Number.isFinite(r) ? Math.round(Math.abs(r) * 100) : 0, base = r >= 0 ? "var(--pos)" : "var(--neg)";
      s += `<rect x="${lab + j * cell}" y="${lab + i * cell}" width="${cell - 2}" height="${cell - 2}" fill="color-mix(in srgb, ${base} ${pct}%, var(--surface-2))"><title>${esc(tname(a))} × ${esc(tname(b))}\nr = ${fmt(r, 3)}, p ${fmtP(R.M[i][j].p)}, n = ${R.M[i][j].n}</title></rect>`;
      s += `<text x="${lab + j * cell + cell / 2 - 1}" y="${lab + i * cell + cell / 2 + 4}" text-anchor="middle" class="mono" style="fill:${pct > 55 ? "var(--surface)" : "var(--ink)"};font-size:${cell < 38 ? 9.5 : 11}px">${Number.isFinite(r) ? fmt(r, 2) : ""}</text>`; }); });
  const list = []; V.forEach((a, i) => V.forEach((b, j) => { if (j > i) list.push({ a, b, ...R.M[i][j] }); }));
  list.sort((x, y) => Math.abs(y.r) - Math.abs(x.r));
  return `<section class="panel"><h2>Matrice de corrélation</h2>
    <p class="lead">Coefficients calculés sur les couples complets de chaque paire. Ocre : corrélation positive, bleu : négative. Les variables marquées log10 dans le dictionnaire sont transformées.</p>
    <div class="row"><label class="f">Méthode<select id="cmethod">${opt("pearson", u.cmethod, "Pearson (linéaire)")}${opt("spearman", u.cmethod, "Spearman (rangs)")}</select></label></div>
    <details style="margin-top:10px"><summary class="note" style="cursor:pointer">Variables incluses (${V.length}/${q.length})</summary><div class="checks" style="margin-top:8px">${q.map(c => `<label><input type="checkbox" class="cv" value="${esc(c)}"${V.includes(c) ? " checked" : ""}> ${esc(c)}</label>`).join("")}</div></details>
    <div class="chart" style="margin-top:12px"><svg viewBox="0 0 ${size} ${size}" style="max-width:${size}px;min-width:${Math.min(size, 420)}px">${s}</svg></div>
  </section>
  <section class="panel"><h2>Paires classées par force de liaison</h2>
    <p class="lead">Seuils : * p < 0,05 · ** p < 0,01 · *** p < 0,001. Une corrélation forte n'indique pas une relation de cause à effet.</p>
    <div class="tw tall"><table class="t"><thead><tr><th>Variable 1</th><th>Variable 2</th><th class="n">r</th><th class="n">p</th><th class="n">n</th><th></th></tr></thead><tbody>
    ${list.map(p => `<tr><td>${esc(tname(p.a))}</td><td>${esc(tname(p.b))}</td><td class="n">${fmt(p.r, 3)}</td><td class="n">${fmtP(p.p)}</td><td class="n">${p.n}</td><td>${stars(p.p)}</td></tr>`).join("")}
    </tbody></table></div></section>`;
}
after.correl = () => { $("#cmethod").onchange = e => { state.ui.cmethod = e.target.value; render(); };
  document.querySelectorAll(".cv").forEach(cb => (cb.onchange = () => { state.ui.cvars = [...document.querySelectorAll(".cv:checked")].map(x => x.value); render(); })); };

function runReg() {
  const u = state.ui; if (!u.ry || !u.rx.length) { u.reg = { error: "Choisissez une variable expliquée et au moins une variable explicative." }; return; }
  if (u.rx.includes(u.ry)) { u.reg = { error: "La variable expliquée ne peut pas être aussi explicative." }; return; }
  const xs = u.rx.map(c => tvals(c)), r = GS.ols(tvals(u.ry), xs);
  if (!r.error) { const keep = r.rows; r.xr = xs.map(col => keep.map(i => col[i])); r.vif = GS.vif(r.xr); }
  u.reg = { ...r, y: u.ry, x: u.rx.slice() };
}
function regression() {
  const u = state.ui, q = quantCols(), r = u.reg;
  let out = "";
  if (r && r.error) out = `<p class="err">${esc(r.error)}</p>`;
  else if (r) {
    const names = ["Constante", ...r.x.map(tname)];
    const eq = `${tname(r.y)} = ${fmt(r.b[0], 3)} ` + r.x.map((c, k) => `${r.b[k + 1] < 0 ? "−" : "+"} ${fmt(Math.abs(r.b[k + 1]), 4)} × ${tname(c)}`).join(" ");
    out = `<div class="eq">${esc(eq)}</div>
    <div class="kpis"><div class="kpi"><div class="v">${fmt(r.r2, 3)}</div><div class="l">R²</div></div><div class="kpi"><div class="v">${fmt(r.r2adj, 3)}</div><div class="l">R² ajusté</div></div>
      <div class="kpi"><div class="v">${fmt(r.rmse, 2)}</div><div class="l">Erreur-type résiduelle</div></div><div class="kpi"><div class="v">${fmt(r.F, 2)}</div><div class="l">F (${r.p - 1} ; ${r.df})</div></div>
      <div class="kpi"><div class="v">${fmtP(r.pF)}</div><div class="l">p du modèle</div></div><div class="kpi"><div class="v">${r.n}</div><div class="l">Observations</div></div></div>
    <div class="tw"><table class="t"><thead><tr><th>Terme</th><th class="n">Coefficient</th><th class="n">Erreur-type</th><th class="n">t</th><th class="n">p</th><th></th>${r.x.length > 1 ? '<th class="n">VIF</th>' : ""}</tr></thead><tbody>
      ${names.map((nm, k) => `<tr><td>${esc(nm)}</td><td class="n">${fmt(r.b[k], 4)}</td><td class="n">${fmt(r.se[k], 4)}</td><td class="n">${fmt(r.t[k], 2)}</td><td class="n">${fmtP(r.pv[k])}</td><td>${stars(r.pv[k])}</td>${r.x.length > 1 ? `<td class="n">${k ? (r.vif[k - 1] > 5 ? `<span class="pill warn">${fmt(r.vif[k - 1], 2)}</span>` : fmt(r.vif[k - 1], 2)) : ""}</td>` : ""}</tr>`).join("")}
    </tbody></table></div>
    <p class="cap">${r.x.length > 1 ? "Un VIF supérieur à 5 signale une colinéarité entre variables explicatives. " : ""}Les lignes incomplètes sont exclues (${idx().length - r.n} sur ${idx().length}).</p>
    <div class="interp"><h3>Lecture du modèle</h3>${regInterp(r)}</div>
    <div class="predict"><h3>Prédire une valeur</h3><p class="note">Saisissez des valeurs pour obtenir ${esc(tname(r.y))} estimé et son intervalle de prédiction à 95 %.</p>
      <div class="row">${r.x.map((c, k) => { const m = r.xr[k].reduce((s, v) => s + v, 0) / r.xr[k].length; return `<label class="f">${esc(tname(c))}${esc(state.dict[c].transform ? "" : unitOf(c))}<input type="number" step="any" class="px" id="px-${k}" value="${+m.toPrecision(4)}"></label>`; }).join("")}</div>
      <div id="predOut" class="predout"></div></div>
    <div class="grid2" style="margin-top:14px"><div><h3 style="font:600 .95rem var(--f-display);margin:0 0 6px">Observé / prédit</h3>${chObsPred(r)}</div><div><h3 style="font:600 .95rem var(--f-display);margin:0 0 6px">Résidus / valeurs ajustées</h3>${chResid(r)}<p class="cap">Les résidus doivent se répartir sans forme ni entonnoir autour de zéro.</p></div></div>`;
  }
  return `<section class="panel"><h2>Régression linéaire</h2>
    <p class="lead">Une variable explicative donne une régression simple, plusieurs donnent une régression multiple. Estimation par moindres carrés ordinaires.</p>
    <div class="row"><label class="f">Variable expliquée (Y)<select id="ry">${q.map(c => opt(c, u.ry)).join("")}</select></label></div>
    <div class="note" style="margin:12px 0 6px">Variables explicatives (X)</div>
    <div class="checks">${q.filter(c => c !== u.ry).map(c => `<label><input type="checkbox" class="rx" value="${esc(c)}"${u.rx.includes(c) ? " checked" : ""}> ${esc(tname(c))}</label>`).join("")}</div>
    <div class="row" style="margin-top:12px"><button class="b primary" id="runReg">Calculer la régression</button></div>
    <div style="margin-top:16px">${out}</div></section>`;
}
after.regression = () => {
  $("#ry").onchange = e => { state.ui.ry = e.target.value; state.ui.rx = state.ui.rx.filter(c => c !== e.target.value); state.ui.reg = null; render(); };
  document.querySelectorAll(".rx").forEach(cb => (cb.onchange = () => { state.ui.rx = [...document.querySelectorAll(".rx:checked")].map(x => x.value); }));
  $("#runReg").onclick = () => { runReg(); render(); };
  if (state.ui.reg && !state.ui.reg.error) { document.querySelectorAll(".px").forEach(el => (el.oninput = predict)); predict(); }
};

function reportHTML() {
  const I = idx(), u = state.ui, sp = state.spatial, date = new Date().toLocaleString("fr-FR");
  const T = (head, rows) => `<table style="border-collapse:collapse;font-size:12px;margin:6px 0 12px"><thead><tr>${head.map(h => `<th style="border:1px solid #bbb;padding:3px 6px;background:#eee;text-align:left">${esc(h)}</th>`).join("")}</tr></thead><tbody>${rows.map(r => `<tr>${r.map(c => `<td style="border:1px solid #bbb;padding:3px 6px">${esc(c)}</td>`).join("")}</tr>`).join("")}</tbody></table>`;
  const R = u.corrRes || corrCompute(), pairsL = []; R.vars.forEach((a, i) => R.vars.forEach((b, j) => { if (j > i) pairsL.push([a, b, R.M[i][j]]); }));
  pairsL.sort((x, y) => Math.abs(y[2].r) - Math.abs(x[2].r));
  const r = u.reg && !u.reg.error ? u.reg : null;
  return `<h3>Rapport d'analyse — GéoStatLab USTHB ${VERSION}</h3>
  <p>Fichier : <b>${esc(state.name)}</b> · généré le ${esc(date)}<br>${state.rows.length} lignes importées, ${I.length} retenues${state.filter.col ? ` (filtre : ${esc(state.filter.col)} ∈ {${state.filter.values.map(esc).join(", ")}})` : ""}.<br>
  Contexte spatial : sondage = ${esc(sp.hole || "—")}, X = ${esc(sp.x || "—")}, Y = ${esc(sp.y || "—")}, profondeur = ${esc(sp.depth || "—")}, système = ${esc(sp.crs || "—")}.</p>
  <h3>Principaux résultats</h3><ul>${findings().map(f => `<li>${esc(f.text)} (${esc(f.num)})</li>`).join("")}</ul>
  <h3>Dictionnaire des variables</h3>${T(["Colonne", "Libellé", "Type", "Unité", "Bornes", "Transformation"], state.cols.map(c => { const d = state.dict[c]; return [c, d.label, d.type, d.unit, d.min !== "" || d.max !== "" ? `${d.min} – ${d.max}` : "", d.transform || ""]; }))}
  <h3>Statistiques descriptives</h3>${T(["Variable", "n", "Moyenne", "Médiane", "Écart-type", "CV %", "Min", "Max"], statRows(quantCols(), I).map(({ c, d }) => [`${c}${state.dict[c].unit ? " (" + state.dict[c].unit + ")" : ""}`, d.n, fmt(d.mean), fmt(d.median), fmt(d.sd), fmt(d.cv, 1), fmt(d.min), fmt(d.max)]))}
  <h3>Corrélations (${R.method === "pearson" ? "Pearson" : "Spearman"}) — 10 paires les plus fortes</h3>${T(["Variable 1", "Variable 2", "r", "p", "n"], pairsL.slice(0, 10).map(([a, b, c]) => [tname(a), tname(b), fmt(c.r, 3), fmtP(c.p), c.n]))}
  ${r ? `<h3>Régression linéaire ${r.x.length > 1 ? "multiple" : "simple"}</h3><p>${esc(tname(r.y))} = ${fmt(r.b[0], 3)} ${r.x.map((c, k) => `${r.b[k + 1] < 0 ? "−" : "+"} ${fmt(Math.abs(r.b[k + 1]), 4)} × ${esc(tname(c))}`).join(" ")}<br>R² = ${fmt(r.r2, 3)}, R² ajusté = ${fmt(r.r2adj, 3)}, F = ${fmt(r.F, 2)} (p ${fmtP(r.pF)}), n = ${r.n}.</p>
    ${T(["Terme", "Coefficient", "Erreur-type", "t", "p"], ["Constante", ...r.x.map(tname)].map((nm, k) => [nm, fmt(r.b[k], 4), fmt(r.se[k], 4), fmt(r.t[k], 2), fmtP(r.pv[k])]))}` : "<p><i>Aucune régression calculée (onglet Régression).</i></p>"}`;
}
function rapport() {
  return `<section class="panel"><h2>Rapport</h2>
    <p class="lead">Le rapport reprend le fichier, les filtres, le dictionnaire, les statistiques, les corrélations et la dernière régression calculée. Copiez-le puis collez-le dans Word ou Google Docs : les tableaux sont conservés.</p>
    <div class="row"><button class="b primary" id="copyRep">Copier le rapport</button><button class="b" id="selRep">Sélectionner le rapport</button><button class="b" id="copyCsv">Copier les données filtrées (CSV)</button></div>
    <textarea id="repOut" hidden readonly></textarea>
    <div id="report" style="margin-top:16px">${reportHTML()}</div></section>`;
}
after.rapport = () => {
  $("#copyRep").onclick = async () => { const html = $("#report").innerHTML, text = $("#report").innerText;
    try { await navigator.clipboard.write([new ClipboardItem({ "text/html": new Blob([html], { type: "text/html" }), "text/plain": new Blob([text], { type: "text/plain" }) })]); toast("Rapport copié"); }
    catch { selectReport(); toast("Rapport sélectionné : faites Ctrl+C"); } };
  $("#selRep").onclick = () => { selectReport(); toast("Rapport sélectionné : faites Ctrl+C"); };
  $("#copyCsv").onclick = () => { const I = idx(); copy([state.cols.join(";"), ...I.map(i => state.cols.map(c => state.rows[i][c]).join(";"))].join("\n"), "Données", $("#repOut")); };
};
function selectReport() { const r = document.createRange(); r.selectNodeContents($("#report")); const s = getSelection(); s.removeAllRanges(); s.addRange(r); }

function loadSample() { loadText($("#sample").textContent.trim(), "jeu_donnees_exemple_geotech_hydro.csv", SAMPLE_DICT); state.spatial.crs = "UTM (exemple fictif)"; }
$("#tabs").addEventListener("click", e => { const b = e.target.closest("[data-tab]"); if (b) { $(".side").classList.remove("open"); $("#tocBtn").setAttribute("aria-expanded", "false"); requestAnimationFrame(() => goTo(b.dataset.tab)); } });
$("#tocBtn").onclick = () => { const o = $(".side").classList.toggle("open"); $("#tocBtn").setAttribute("aria-expanded", String(o)); };
loadSample(); state.tab = "synthese"; render();
</script>

</body></html>
