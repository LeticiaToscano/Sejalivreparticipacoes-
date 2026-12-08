<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Seja Livre Participações</title>
<meta name="claude:search" content="Site institucional de uma holding do Rio de Janeiro, com apresentação da empresa, áreas de atuação, forma de trabalho e dados de contato e CNPJ. Visual limpo em branco e azul ultramar, com um diagrama de estrutura societária como imagem principal. Página única no estilo de site corporativo.">
<meta name="description" content="Seja Livre Participações Ltda — holding com sede no Rio de Janeiro. CNPJ 70.070.595/0001-37.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Spectral:ital,wght@0,400;0,500;1,400&family=Inter:wght@400;500;600&display=swap">
<style>
/* VOICE: sóbrio, institucional, confiável — poucas cores e muito ar
   IDEA: um organograma societário, a peça que define uma holding
   PICTURE: diagrama da holding no topo ligando-se às participações
   COLOUR/TYPE: branco, tinta #14110f, ultramar #1d2bd8; Spectral + Inter
   LAYOUT: faixas inteiras; o diagrama ao lado do título no primeiro bloco */
:root{color-scheme:light dark;
  --bg:light-dark(#ffffff,#0d0e18);--soft:light-dark(#f4f5fb,#141626);--ink:light-dark(#14110f,#ecedf5);
  --muted:light-dark(#575a66,#a3a7ba);--line:light-dark(#dfe1ea,#262a40);--blue:light-dark(#1d2bd8,#7c86ff);
  --on-blue:#ffffff;--field:light-dark(#1d2bd8,#151a5c)}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
html{scroll-behavior:smooth;scroll-padding-top:72px}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.6 Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",sans-serif;overflow-x:clip}
h1,h2,h3{font-family:Spectral,Georgia,serif;font-weight:500;margin:0;text-wrap:balance;line-height:1.08}
a{color:inherit}a:focus-visible,button:focus-visible{outline:2px solid var(--blue);outline-offset:3px;border-radius:4px}
.wrap{max-width:1180px;margin:0 auto;padding-inline:max(5vw,18px)}
.band{padding-block:clamp(56px,8vw,104px)}
.kick{font-size:14px;font-weight:600;color:var(--blue);margin:0 0 12px}
.btn{display:inline-flex;align-items:center;justify-content:center;min-height:46px;padding:0 22px;border-radius:999px;font-weight:600;font-size:15px;text-decoration:none;background:var(--blue);color:var(--on-blue);border:1px solid var(--blue);transition:transform .2s}
.btn:hover{transform:translateY(-2px)}.btn.line{background:transparent;color:var(--ink);border-color:var(--line)}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}html{scroll-behavior:auto}}
</style>
</head>
<body>

<style>
header{position:sticky;top:0;z-index:5;background:color-mix(in srgb,var(--bg) 92%,transparent);backdrop-filter:blur(8px);border-bottom:1px solid var(--line)}
header .wrap{display:flex;align-items:center;justify-content:space-between;gap:16px;min-height:68px}
.brand{display:flex;align-items:center;gap:12px;text-decoration:none}
.brand svg{flex:none}
.brand b{display:block;font-family:Spectral,serif;font-weight:500;font-size:19px;line-height:1.1}
.brand small{display:block;font-size:13px;color:var(--muted)}
nav{display:flex;gap:26px;font-size:15px}
nav a{text-decoration:none;color:var(--muted)}nav a:hover{color:var(--ink)}
@media (max-width:760px){nav{display:none}header .btn{min-height:42px;padding:0 16px}}
</style>
<header>
  <div class="wrap">
    <a class="brand" href="#topo" aria-label="Seja Livre Participações — início">
      <svg width="38" height="38" viewBox="0 0 38 38" aria-hidden="true">
        <rect width="38" height="38" rx="9" fill="var(--blue)"/>
        <circle cx="19" cy="11" r="4" fill="#fff"/>
        <path d="M19 15v5M11 20h16M11 20v4M19 20v4M27 20v4" stroke="#fff" stroke-width="2" fill="none"/>
        <circle cx="11" cy="27" r="3" fill="#fff"/><circle cx="19" cy="27" r="3" fill="#fff"/><circle cx="27" cy="27" r="3" fill="#fff"/>
      </svg>
      <span><b>Seja Livre</b><small>Participações</small></span>
    </a>
    <nav aria-label="Principal">
      <a href="#sobre">Sobre</a>
      <a href="#atuacao">Atuação</a>
      <a href="#contato">Contato</a>
    </nav>
    <a class="btn" href="#contato">Fale conosco</a>
  </div>
</header>

<style>
.hero{border-bottom:1px solid var(--line)}
.hero .wrap{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1.05fr);gap:clamp(32px,5vw,72px);align-items:center;padding-block:clamp(48px,7vw,96px)}
.hero h1{font-size:clamp(38px,5.4vw,60px);letter-spacing:-.015em;margin-bottom:22px}
.hero p{font-size:18px;color:var(--muted);max-width:50ch;margin:0 0 30px}
.cta{display:flex;flex-wrap:wrap;gap:12px}
.org{width:100%;height:auto;display:block}
.org .lk{stroke:var(--blue);stroke-width:2;fill:none;stroke-dasharray:6 6;animation:flow 3s linear infinite}
@keyframes flow{to{stroke-dashoffset:-48}}
.org .top{fill:var(--blue)}
.org .node{fill:var(--bg);stroke:var(--line);stroke-width:1.5}
.org .t1{font:600 17px Inter,sans-serif;fill:#fff}
.org .t2{font:400 13px Inter,sans-serif;fill:#dfe2ff}
.org .t3{font:600 14px Inter,sans-serif;fill:var(--ink)}
.org .t4{font:400 12.5px Inter,sans-serif;fill:var(--muted)}
.org .dot{fill:var(--blue)}
@media (max-width:860px){.hero .wrap{grid-template-columns:1fr}}
</style>
<main id="topo">
<section class="hero">
  <div class="wrap">
    <div>
      <p class="kick">Holding · Rio de Janeiro</p>
      <h1>Estrutura sólida para <em>crescer com liberdade</em></h1>
      <p>A Seja Livre Participações é uma holding que detém e administra participações em empresas, com foco na organização patrimonial, na governança e na visão de longo prazo.</p>
      <div class="cta">
        <a class="btn" href="#contato">Quero conversar</a>
        <a class="btn line" href="#sobre">Conheça a holding →</a>
      </div>
    </div>
    <svg class="org" viewBox="0 0 560 400" role="img" aria-label="Diagrama: a holding Seja Livre Participações no topo, ligada às suas participações em empresas">
      <path class="lk" d="M280 118V170M95 170H465M95 170V226M280 170V226M465 170V226"/>
      <rect class="top" x="150" y="30" width="260" height="88" rx="14"/>
      <text class="t1" x="280" y="70" text-anchor="middle">Seja Livre Participações</text>
      <text class="t2" x="280" y="94" text-anchor="middle">Holding</text>
      <g>
        <rect class="node" x="20" y="226" width="150" height="100" rx="12"/>
        <circle class="dot" cx="44" cy="252" r="6"/>
        <text class="t3" x="40" y="286">Participação</text>
        <text class="t4" x="40" y="306">Empresa controlada</text>
      </g>
      <g>
        <rect class="node" x="205" y="226" width="150" height="100" rx="12"/>
        <circle class="dot" cx="229" cy="252" r="6"/>
        <text class="t3" x="225" y="286">Participação</text>
        <text class="t4" x="225" y="306">Empresa coligada</text>
      </g>
      <g>
        <rect class="node" x="390" y="226" width="150" height="100" rx="12"/>
        <circle class="dot" cx="414" cy="252" r="6"/>
        <text class="t3" x="410" y="286">Participação</text>
        <text class="t4" x="410" y="306">Sociedade investida</text>
      </g>
      <text class="t4" x="280" y="376" text-anchor="middle">Uma estrutura, várias participações</text>
    </svg>
  </div>
</section>

<style>
.about{display:grid;grid-template-columns:minmax(0,.9fr) minmax(0,1.1fr);gap:clamp(28px,6vw,80px);align-items:start}
.about h2{font-size:clamp(32px,4.2vw,48px)}
.about .txt{color:var(--muted);max-width:62ch}
.about .txt p{margin:0 0 18px}
.facts{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));margin:30px 0 0;border-top:1px solid var(--line)}
.facts div{padding:16px 12px 0 0}
.facts dt{font-size:13px;color:var(--muted)}
.facts dd{margin:4px 0 0;font-family:Spectral,serif;font-size:22px;color:var(--ink)}
@media (max-width:860px){.about{grid-template-columns:1fr}}
@media (max-width:480px){.facts{grid-template-columns:1fr 1fr}}
</style>
<section id="sobre" class="band">
  <div class="wrap about">
    <div>
      <p class="kick">Quem somos</p>
      <h2>Liberdade começa com uma boa estrutura</h2>
    </div>
    <div class="txt">
      <p>Fundada em 2026 no Rio de Janeiro, a Seja Livre Participações reúne sob uma mesma estrutura a participação em sociedades e a administração desses ativos.</p>
      <p>Atuamos como holding de empresas não financeiras e como sociedade de participação: concentramos as decisões estratégicas, organizamos o patrimônio e acompanhamos cada participação de perto, com clareza e responsabilidade.</p>
      <dl class="facts">
        <div><dt>Constituição</dt><dd>2026</dd></div>
        <div><dt>Sede</dt><dd>Rio de Janeiro</dd></div>
        <div><dt>Situação</dt><dd>Ativa</dd></div>
      </dl>
    </div>
  </div>
</section>

<style>
.areas{background:var(--soft);border-block:1px solid var(--line)}
.areas-head{display:flex;flex-wrap:wrap;justify-content:space-between;align-items:end;gap:20px;margin-bottom:44px}
.areas-head h2{font-size:clamp(30px,4vw,46px);max-width:20ch}
.areas-head p{color:var(--muted);max-width:44ch;margin:0}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:16px}
.card{background:var(--bg);border:1px solid var(--line);border-radius:16px;padding:28px 24px}
.card svg{display:block;margin-bottom:18px}
.card h3{font-size:22px;margin-bottom:8px}
.card p{margin:0;color:var(--muted);font-size:15px}
</style>
<section id="atuacao" class="band areas">
  <div class="wrap">
    <div class="areas-head">
      <div>
        <p class="kick">Atuação</p>
        <h2>Tudo o que uma holding precisa para funcionar bem</h2>
      </div>
      <p>Nosso trabalho é dar estrutura, governança e continuidade às empresas e ao patrimônio que fazem parte do grupo.</p>
    </div>
    <div class="grid">
      <article class="card">
        <svg width="36" height="36" viewBox="0 0 36 36" aria-hidden="true"><circle cx="18" cy="9" r="5" fill="var(--blue)"/><path d="M18 14v6M8 20h20M8 20v5M28 20v5" stroke="var(--blue)" stroke-width="2.4" fill="none"/><circle cx="8" cy="29" r="4" fill="var(--blue)"/><circle cx="28" cy="29" r="4" fill="var(--blue)"/></svg>
        <h3>Participações societárias</h3>
        <p>Detenção de quotas e ações em empresas não financeiras, como controladora ou sócia.</p>
      </article>
      <article class="card">
        <svg width="36" height="36" viewBox="0 0 36 36" aria-hidden="true"><rect x="5" y="16" width="26" height="15" rx="3" fill="none" stroke="var(--blue)" stroke-width="2.4"/><path d="M11 16v-4a7 7 0 0 1 14 0v4" fill="none" stroke="var(--blue)" stroke-width="2.4"/><circle cx="18" cy="23.5" r="2.6" fill="var(--blue)"/></svg>
        <h3>Organização patrimonial</h3>
        <p>Patrimônio reunido em uma estrutura única, mais simples de administrar e de proteger.</p>
      </article>
      <article class="card">
        <svg width="36" height="36" viewBox="0 0 36 36" aria-hidden="true"><path d="M6 30V6M6 30h24" stroke="var(--blue)" stroke-width="2.4" fill="none"/><path d="M11 24l6-7 5 4 7-9" stroke="var(--blue)" stroke-width="2.4" fill="none" stroke-linejoin="round"/></svg>
        <h3>Gestão estratégica</h3>
        <p>Acompanhamento das participações e decisões alinhadas a uma visão de longo prazo.</p>
      </article>
      <article class="card">
        <svg width="36" height="36" viewBox="0 0 36 36" aria-hidden="true"><path d="M18 4l12 5v8c0 8-5 13-12 15C11 30 6 25 6 17V9z" fill="none" stroke="var(--blue)" stroke-width="2.4" stroke-linejoin="round"/><path d="M12.5 17.5l4 4 7-8" stroke="var(--blue)" stroke-width="2.4" fill="none"/></svg>
        <h3>Governança e continuidade</h3>
        <p>Regras claras entre sócios e planejamento para que o grupo atravesse gerações.</p>
      </article>
    </div>
  </div>
</section>

<style>
.steps{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:0;border-top:2px solid var(--blue);margin-top:36px}
.step{padding:26px 26px 0 0}
.step+.step{padding-left:26px;border-left:1px solid var(--line)}
.step h3{font-size:22px;margin-bottom:8px}
.step p{margin:0;color:var(--muted);font-size:15px;max-width:36ch}
.how h2{font-size:clamp(30px,4vw,46px);max-width:22ch}
@media (max-width:760px){.steps{grid-template-columns:1fr}.step,.step+.step{padding:22px 0 0;border-left:0}.step+.step{border-top:1px solid var(--line);margin-top:22px}}
</style>
<section class="band how">
  <div class="wrap">
    <p class="kick">Como atuamos</p>
    <h2>Decisões conscientes, com visão de longo prazo</h2>
    <div class="steps">
      <div class="step"><h3>Clareza</h3><p>Estrutura simples e transparente, em que cada participação tem papel definido.</p></div>
      <div class="step"><h3>Responsabilidade</h3><p>Administração cuidadosa do patrimônio e respeito às obrigações legais e societárias.</p></div>
      <div class="step"><h3>Perenidade</h3><p>Planejamento pensado para durar e para dar segurança a quem faz parte do grupo.</p></div>
    </div>
  </div>
</section>

<style>
.contact{background:var(--field);color:var(--on-blue)}
.contact .wrap{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:clamp(32px,6vw,72px);align-items:start}
.contact .kick{color:#c9cdff}
.contact h2{font-size:clamp(34px,4.6vw,54px);margin-bottom:18px}
.contact .lead{color:#dfe2ff;max-width:44ch;margin:0 0 28px}
.contact .btn{background:#fff;color:#1d2bd8;border-color:#fff}
.cards{display:grid;gap:12px}
.ct{display:flex;justify-content:space-between;align-items:center;gap:14px;padding:18px 20px;border:1px solid rgba(255,255,255,.28);border-radius:14px;background:rgba(255,255,255,.06)}
.ct small{display:block;font-size:13px;color:#c9cdff;margin-bottom:2px}
.ct .v{font-size:18px;font-weight:500;overflow-wrap:anywhere;font-variant-numeric:tabular-nums}
.ct .addr{font-size:16px;font-weight:400;line-height:1.5}
.copy{flex:none;min-height:40px;padding:0 16px;border-radius:999px;border:1px solid rgba(255,255,255,.4);background:transparent;color:#fff;font:600 13px Inter,sans-serif;cursor:pointer}
.copy:hover{background:#fff;color:#1d2bd8}
@media (max-width:860px){.contact .wrap{grid-template-columns:1fr}}
</style>
<section id="contato" class="band contact">
  <div class="wrap">
    <div>
      <p class="kick">Contato</p>
      <h2>Vamos conversar?</h2>
      <p class="lead">Fale com a Seja Livre Participações por e-mail ou telefone. Teremos prazer em atender você.</p>
      <a class="btn" href="mailto:p2servicos@outlook.com">Enviar e-mail</a>
    </div>
    <div class="cards">
      <div class="ct"><div><small>E-mail</small><div class="v" id="v-mail">p2servicos@outlook.com</div></div><button class="copy" type="button" data-t="v-mail">Copiar</button></div>
      <div class="ct"><div><small>Telefone</small><div class="v" id="v-tel">(21) 99457-5654</div></div><button class="copy" type="button" data-t="v-tel">Copiar</button></div>
      <div class="ct"><div><small>Endereço</small><div class="v addr">R. Luiz Carlos Sarolli, 1355<br>Apto 802, Bloco 005 · Recreio dos Bandeirantes<br>Rio de Janeiro – RJ · CEP 22.790-880</div></div></div>
    </div>
  </div>
</section>
</main>

<style>
footer{border-top:1px solid var(--line);font-size:14px;color:var(--muted)}
footer .wrap{display:flex;flex-wrap:wrap;justify-content:space-between;gap:10px 28px;padding-block:26px}
footer a{text-decoration:none}footer a:hover{color:var(--ink)}
</style>
<footer>
  <div class="wrap">
    <span>© 2026 SEJA LIVRE PARTICIPACOES LTDA · CNPJ 70.070.595/0001-37</span>
    <span><a href="#sobre">Sobre</a> · <a href="#atuacao">Atuação</a> · <a href="#contato">Contato</a></span>
  </div>
</footer>

<script>
{
  document.querySelectorAll('.copy').forEach(b=>{
    b.addEventListener('click',()=>{
      const el=document.getElementById(b.dataset.t);const txt=el.textContent.trim();
      const done=()=>{b.textContent='Copiado';setTimeout(()=>{b.textContent='Copiar'},1600)};
      const sel=()=>{const r=document.createRange();r.selectNodeContents(el);const s=getSelection();s.removeAllRanges();s.addRange(r);b.textContent='Selecionado'};
      try{navigator.clipboard.writeText(txt).then(done,sel)}catch(e){sel()}
    });
  });
}
</script>
</body>
</html>
