<title>MEDIBOT</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Manrope:wght@600;700;800&family=Inter:wght@400;500;600&display=swap">
<style>
/* Layout: sticky top bar with tabs; one calm column per section; soft teal/sage palette, medical but not clinical. */
:root{
  --bg:#f3f7f6; --surface:#ffffff; --fg:#1e2f33; --muted:#5b6e72; --line:#d9e3e2;
  --pri:#3d8a85; --pri-d:#2d6d69; --on-pri:#ffffff; --soft:#e2f0ee;
  --info:#4f7fa3; --info-bg:#e6eff6;
  --warn:#a8741c; --warn-bg:#fbf0d9;
  --bad:#b0463d; --bad-bg:#f8e3e0;
  --ok:#3f8556; --ok-bg:#e3f1e7;
  --map-land:#eaf1ee; --map-road:#ffffff; --map-water:#cfe3ee; --map-park:#d6e8d6;
  --display:'Manrope','Segoe UI',sans-serif; --body:'Inter',system-ui,sans-serif;
}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){
  --bg:#1f2c2f; --surface:#2a393c; --fg:#e5eeee; --muted:#a3b5b7; --line:#3b4d50;
  --pri:#6bb4ad; --pri-d:#8ccbc5; --on-pri:#16302d; --soft:#31494b;
  --info:#86b3d4; --info-bg:#2c4252;
  --warn:#e0b25f; --warn-bg:#4a4129;
  --bad:#ee9a91; --bad-bg:#4f3330;
  --ok:#8ccf9f; --ok-bg:#2b4636;
  --map-land:#2f4044; --map-road:#3d5256; --map-water:#2f4a5a; --map-park:#33503f; color-scheme:dark}}
:root[data-theme="dark"]{
  --bg:#1f2c2f; --surface:#2a393c; --fg:#e5eeee; --muted:#a3b5b7; --line:#3b4d50;
  --pri:#6bb4ad; --pri-d:#8ccbc5; --on-pri:#16302d; --soft:#31494b;
  --info:#86b3d4; --info-bg:#2c4252;
  --warn:#e0b25f; --warn-bg:#4a4129;
  --bad:#ee9a91; --bad-bg:#4f3330;
  --ok:#8ccf9f; --ok-bg:#2b4636;
  --map-land:#2f4044; --map-road:#3d5256; --map-water:#2f4a5a; --map-park:#33503f; color-scheme:dark}
*{box-sizing:border-box}
body{background:var(--bg);color:var(--fg);font:16px/1.6 var(--body);margin:0}
.wrap{max-width:960px;margin-inline:auto;padding-inline:max(16px,env(safe-area-inset-left,0px)) max(16px,env(safe-area-inset-right,0px))}
h1,h2,h3{font-family:var(--display);line-height:1.2;margin:0;text-wrap:balance}
h2{font-size:clamp(1.4rem,3.2vw,1.8rem);margin-bottom:6px}
h3{font-size:1.05rem}
p{margin:0}
a{color:var(--pri-d)}
:focus-visible{outline:3px solid var(--pri);outline-offset:2px}
.muted{color:var(--muted)}
.small{font-size:.85rem}

/* top bar */
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);z-index:30;background:var(--surface)}
header.bar{position:sticky;top:env(safe-area-inset-top,0px);z-index:20;background:var(--surface);border-bottom:1px solid var(--line)}
.bar .wrap{display:flex;align-items:center;gap:16px;padding-block:10px}
.logo{font-family:var(--display);font-weight:800;font-size:1.25rem;display:flex;align-items:center;gap:8px;text-decoration:none;color:var(--fg);flex:none}
.logo svg{width:28px;height:28px}
nav.tabs{display:flex;gap:4px;overflow-x:auto;min-width:0;scrollbar-width:none}
nav.tabs a{white-space:nowrap;text-decoration:none;color:var(--muted);font-weight:600;font-size:.92rem;padding:8px 14px;border-radius:999px}
nav.tabs a[aria-current=page]{background:var(--soft);color:var(--pri-d)}
nav.tabs a:hover{color:var(--fg)}

.sos{background:var(--bad-bg);color:var(--bad);font-size:.88rem;font-weight:600}
.sos .wrap{padding-block:7px;display:flex;flex-wrap:wrap;gap:4px 16px;justify-content:center}

section.pane{padding-block:28px 48px}
.card{background:var(--surface);border:1px solid var(--line);border-radius:16px;padding:20px}
.stack{display:grid;gap:16px}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.grid2>*{min-width:0}

/* form bits */
label.l,legend{display:block;font-size:.82rem;font-weight:600;color:var(--muted);margin-bottom:6px;padding:0}
fieldset{border:0;margin:0;padding:0}
input[type=text],input[type=tel],input[type=email],input[type=time],select,textarea{width:100%;font:inherit;color:var(--fg);background:var(--bg);border:1.5px solid var(--line);border-radius:10px;padding:10px 12px}
input.bad{border-color:var(--bad)}
.err{color:var(--bad);font-size:.8rem;margin-top:4px;min-height:1em}
.btn{font:600 .95rem var(--body);background:var(--pri);color:var(--on-pri);border:0;border-radius:10px;padding:11px 18px;cursor:pointer}
.btn:hover{filter:brightness(1.07)}
.btn.ghost{background:transparent;color:var(--pri-d);border:1.5px solid var(--line)}
.btn.small{padding:7px 12px;font-size:.85rem}
.btn[disabled]{opacity:.5;cursor:not-allowed}
.row{display:flex;flex-wrap:wrap;gap:10px;align-items:center}

/* chips */
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chip{position:relative}
.chip input{position:absolute;inset:0;opacity:0;cursor:pointer;margin:0}
.chip span{display:block;border:1.5px solid var(--line);background:var(--surface);border-radius:999px;padding:7px 14px;font-size:.9rem}
.chip input:checked+span{background:var(--soft);border-color:var(--pri);color:var(--pri-d);font-weight:600}
.chip input:focus-visible+span{outline:3px solid var(--pri);outline-offset:2px}
.chip.red input:checked+span{background:var(--bad-bg);border-color:var(--bad);color:var(--bad)}
.group-title{font-size:.78rem;letter-spacing:.08em;text-transform:uppercase;color:var(--muted);font-weight:700;margin:18px 0 8px}

/* alerts */
.alert{border-radius:14px;padding:16px 18px;display:grid;gap:4px}
.alert.bad{background:var(--bad-bg);color:var(--bad);border:1.5px solid var(--bad)}
.alert.warn{background:var(--warn-bg);color:var(--warn)}
.alert.info{background:var(--info-bg);color:var(--info)}
.alert.ok{background:var(--ok-bg);color:var(--ok)}
.alert strong{font-family:var(--display);font-size:1.
