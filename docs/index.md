---
title: Rete scolastica Cisco
description: Pagina visiva e interattiva della rete scolastica Cisco con VLAN, routing inter-VLAN, DHCP, OSPF e ACL.
---

<style>
:root {
--bg:#eef3f7;
--surface:#ffffff;
--text:#17212b;
--muted:#64748b;
--brand:#0b5cad;
--brand-dark:#073b73;
--cyan:#00a6c8;
--green:#16834b;
--red:#b42318;
--border:#d7e2ec;
--shadow:0 16px 40px rgba(15,45,75,.12);
}
body { background:var(--bg); color:var(--text); font-family:Inter,ui-sans-serif,system-ui,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif; }
.page-header { display:none; }
.main-content { max-width:1180px; padding:34px 18px 64px; }
.main-content h1,.main-content h2,.main-content h3 { color:var(--text); }
.hero {
padding:clamp(30px,6vw,64px);
border-radius:30px;
background:linear-gradient(135deg,#062f5c,#0b5cad 58%,#00a6c8);
color:white;
box-shadow:var(--shadow);
}
.eyebrow { margin:0 0 10px; color:#8be3f5; font-size:.82rem; font-weight:850; letter-spacing:.14em; text-transform:uppercase; }
.hero h1 { margin:0 0 16px; color:white; font-size:clamp(2.4rem,6vw,4.8rem); line-height:1.02; letter-spacing:-.04em; }
.hero p { max-width:760px; font-size:1.12rem; }
.actions { display:flex; flex-wrap:wrap; gap:12px; margin-top:26px; }
.button {
display:inline-flex; align-items:center; justify-content:center; min-height:44px; padding:10px 18px;
border-radius:999px; background:white; color:var(--brand-dark)!important; font-weight:800; text-decoration:none!important;
}
.button.secondary { background:transparent; color:white!important; box-shadow:inset 0 0 0 1px rgba(255,255,255,.7); }
.stats { display:grid; grid-template-columns:repeat(4,1fr); gap:14px; margin:24px 0; }
.stats article,.panel,.device,.vlan-card {
background:var(--surface); border:1px solid var(--border); border-radius:22px; box-shadow:var(--shadow);
}
.stats article { padding:22px; }
.stats strong { display:block; font-size:2.15rem; line-height:1; }
.stats span,.muted { color:var(--muted); }
.section-title { margin:46px 0 18px; }
.section-title h2 { margin-bottom:6px; font-size:clamp(1.9rem,4vw,2.8rem); letter-spacing:-.03em; }
.panel { padding:clamp(20px,4vw,32px); }
.topology { display:grid; grid-template-columns:1fr auto 1fr auto 1fr; align-items:stretch; gap:14px; }
.device { padding:24px; text-align:center; }
.device .icon { font-size:2.7rem; }
.device h3 { margin:8px 0; }
.device p { color:var(--muted); }
.link {
display:flex; flex-direction:column; align-items:center; justify-content:center; min-width:92px;
color:var(--brand-dark); font-size:.82rem; font-weight:800; text-align:center;
}
.link::before { content:""; width:100%; height:4px; margin-bottom:8px; border-radius:999px; background:linear-gradient(90deg,var(--brand),var(--cyan)); }
.vlan-buttons { display:flex; flex-wrap:wrap; gap:9px; margin-bottom:18px; }
.vlan-buttons button,.simulator button {
min-height:42px; padding:9px 15px; border:1px solid var(--border); border-radius:999px;
background:white; color:var(--text); font:inherit; font-weight:800; cursor:pointer;
}
.vlan-buttons button.active { background:var(--brand); border-color:var(--brand); color:white; }
.vlan-grid { display:grid; grid-template-columns:repeat(3,1fr); gap:14px; }
.vlan-card { padding:20px; }
.vlan-card.active { outline:3px solid rgba(11,92,173,.22); border-color:var(--brand); }
.vlan-number { display:inline-flex; padding:4px 10px; border-radius:999px; background:#e4f1fb; color:var(--brand-dark); font-weight:850; }
.vlan-card h3 { margin:12px 0 6px; }
code { overflow-wrap:anywhere; }
.table-wrap { overflow-x:auto; }
table { width:100%; min-width:760px; border-collapse:collapse; }
th,td { padding:13px 12px; border-bottom:1px solid var(--border); text-align:left; }
th { color:var(--muted); font-size:.82rem; letter-spacing:.04em; text-transform:uppercase; }
.two-columns { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:20px; }
.simulator label { display:block; margin:18px 0 7px; font-weight:800; }
.simulator select {
width:100%; min-height:46px; padding:10px 13px; border:1px solid #b8c7d6; border-radius:12px;
background:white; color:var(--text); font:inherit;
}
.simulator button { width:100%; margin-top:22px; background:var(--brand); border-color:var(--brand); color:white; }
.result { display:none; margin-top:18px; padding:15px; border-radius:14px; font-weight:750; }
.result.allow { display:block; background:#e7f4ec; color:var(--green); }
.result.deny { display:block; background:#fdecec; color:var(--red); }
.config-grid { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:14px; }
.config-grid a {
display:block; padding:20px; border:1px solid var(--border); border-radius:18px; background:white;
color:var(--text)!important; text-decoration:none!important; box-shadow:var(--shadow);
}
.config-grid strong { display:block; margin-bottom:5px; color:var(--brand-dark); }
.footer-note { margin-top:34px; color:var(--muted); text-align:center; }
@media (max-width:900px) {
.stats { grid-template-columns:repeat(2,1fr); }
.topology { grid-template-columns:1fr; }
.link { min-height:64px; }
.link::before { width:4px; height:34px; background:linear-gradient(var(--brand),var(--cyan)); }
.vlan-grid,.two-columns,.config-grid { grid-template-columns:1fr; }
}
</style>

<section class="hero">
<p class="eyebrow">Cisco IOS · VLAN · OSPF · ACL</p>
<h1>Rete scolastica Cisco</h1>
<p>Una rete segmentata per segreteria, laboratori, Wi-Fi e server, con routing inter-VLAN, DHCP relay, OSPF area 0 e regole di sicurezza.</p>
<div class="actions">
<a class="button" href="#topologia">Vedi la topologia</a>
<a class="button secondary" href="https://github.com/pakotocci-ux/rete-scolastica-cisco">Apri il codice su GitHub</a>
</div>
</section>

<section class="stats" aria-label="Numeri principali">
<article><strong>6</strong><span>VLAN principali</span></article>
<article><strong>3</strong><span>Dispositivi configurati</span></article>
<article><strong>2</strong><span>ACL di sicurezza</span></article>
<article><strong>OSPF</strong><span>Area 0 tra R1 e R2</span></article>
</section>

<section id="topologia">
<div class="section-title">
<p class="eyebrow">Topologia</p>
<h2>Come sono collegati i dispositivi</h2>
<p class="muted">R1 è il centro del routing inter-VLAN. SW-CORE trasporta le VLAN tramite trunk 802.1Q, mentre R2 gestisce la rete locale della succursale.</p>
</div>
<div class="topology">
<article class="device">
<div class="icon" aria-hidden="true">🌐</div>
<h3>Router R2</h3>
<p>Rete locale <code>172.16.0.128/26</code><br>Gateway <code>172.16.0.129</code><br>Pool DHCP <strong>SUCC</strong></p>
</article>
<div class="link">Seriale<br>172.16.1.72/30<br>OSPF area 0</div>
<article class="device">
<div class="icon" aria-hidden="true">🧭</div>
<h3>Router R1</h3>
<p>Routing inter-VLAN<br>DHCP relay verso <code>172.16.1.66</code><br>ACL Wi-Fi e laboratori</p>
</article>
<div class="link">Trunk 802.1Q<br>GigabitEthernet</div>
<article class="device">
<div class="icon" aria-hidden="true">🔀</div>
<h3>SW-CORE</h3>
<p>Switch centrale<br>VLAN 10, 20, 30, 40, 50 e 99<br>Porte segreteria e server</p>
</article>
</div>
</section>

<section id="vlan">
<div class="section-title">
<p class="eyebrow">Segmentazione</p>
<h2>Le VLAN della scuola</h2>
<p class="muted">Tocca una VLAN per evidenziarla. Ogni rete ha il proprio gateway sulle sottointerfacce di R1.</p>
</div>
<div class="vlan-buttons" id="vlan-buttons"></div>
<div class="vlan-grid" id="vlan-grid"></div>
</section>

<section id="indirizzi">
<div class="section-title">
<p class="eyebrow">Indirizzamento IPv4</p>
<h2>Reti e gateway</h2>
</div>
<div class="panel table-wrap">
<table>
<thead><tr><th>VLAN</th><th>Nome</th><th>Rete</th><th>Gateway su R1</th><th>Servizi</th></tr></thead>
<tbody>
<tr><td>10</td><td>Segreteria</td><td><code>172.16.1.32/27</code></td><td><code>172.16.1.33</code></td><td>DHCP relay</td></tr>
<tr><td>20</td><td>LAB1</td><td><code>172.16.0.192/27</code></td><td><code>172.16.0.193</code></td><td>DHCP relay · ACL web</td></tr>
<tr><td>30</td><td>LAB2</td><td><code>172.16.0.224/27</code></td><td><code>172.16.0.225</code></td><td>DHCP relay · ACL web</td></tr>
<tr><td>40</td><td>LAB3</td><td><code>172.16.1.0/27</code></td><td><code>172.16.1.1</code></td><td>DHCP relay · ACL web</td></tr>
<tr><td>50</td><td>Wi-Fi</td><td><code>172.16.0.0/25</code></td><td><code>172.16.0.1</code></td><td>DHCP relay · ACL segreteria</td></tr>
<tr><td>99</td><td>Server</td><td><code>172.16.1.64/29</code></td><td><code>172.16.1.65</code></td><td>DHCP/DNS e server web</td></tr>
</tbody>
</table>
</div>
</section>

<section id="acl">
<div class="section-title">
<p class="eyebrow">Sicurezza</p>
<h2>Prova le regole ACL</h2>
<p class="muted">Questa è una simulazione visiva delle due ACL configurate su R1. Le configurazioni Cisco reali restano nei file del repository.</p>
</div>
<div class="two-columns">
<article class="panel">
<h3><code>WIFI-NO-SEGR</code></h3>
<p>La rete Wi-Fi <code>172.16.0.0/25</code> non può raggiungere la segreteria <code>172.16.1.32/27</code>. Il restante traffico è consentito.</p>
<h3><code>LAB-WEB</code></h3>
<p>I laboratori possono raggiungere il server web <code>172.16.1.68</code> soltanto con HTTP sulla porta 80 e HTTPS sulla porta 443.</p>
</article>
<article class="panel simulator">
<h3>Simulatore traffico</h3>
<form id="acl-form">
<label for="source">Da dove parte il traffico?</label>
<select id="source">
<option value="wifi">Wi-Fi</option>
<option value="lab">Laboratorio</option>
<option value="segreteria">Segreteria</option>
</select>
<label for="destination">Dove deve arrivare?</label>
<select id="destination">
<option value="segreteria">Segreteria</option>
<option value="web">Server web 172.16.1.68</option>
<option value="altro">Altra destinazione</option>
</select>
<label for="service">Servizio</label>
<select id="service">
<option value="https">HTTPS · porta 443</option>
<option value="http">HTTP · porta 80</option>
<option value="altro">Altro servizio</option>
</select>
<button type="submit">Verifica il traffico</button>
<div class="result" id="acl-result" role="status"></div>
</form>
</article>
</div>
</section>

<section id="configurazioni">
<div class="section-title">
<p class="eyebrow">File Cisco IOS</p>
<h2>Configurazioni del progetto</h2>
<p class="muted">Apri direttamente i file originali salvati nella repository GitHub.</p>
</div>
<div class="config-grid">
<a href="https://github.com/pakotocci-ux/rete-scolastica-cisco/blob/main/configurazioni/switch-core.cfg"><strong>SW-CORE</strong>VLAN, trunk e porte di accesso.</a>
<a href="https://github.com/pakotocci-ux/rete-scolastica-cisco/blob/main/configurazioni/router-r1.cfg"><strong>Router R1</strong>Sottointerfacce, DHCP relay, seriale e OSPF.</a>
<a href="https://github.com/pakotocci-ux/rete-scolastica-cisco/blob/main/configurazioni/router-r2.cfg"><strong>Router R2</strong>Rete locale, pool DHCP e OSPF.</a>
<a href="https://github.com/pakotocci-ux/rete-scolastica-cisco/blob/main/configurazioni/acl-r1.cfg"><strong>ACL su R1</strong>Regole Wi-Fi, laboratori e server web.</a>
</div>
</section>

<p class="footer-note">Progetto didattico Cisco IOS · Le configurazioni vanno adattate prima dell’uso su apparati reali.</p>
<p class="footer-note">© 2026 Pasquale Tocci. Tutti i diritti riservati. Copia, modifica e riutilizzo richiedono autorizzazione scritta.</p>

<script>
const vlans = [
{ id: 10, name: 'Segreteria', network: '172.16.1.32/27', gateway: '172.16.1.33', note: 'Uffici e servizi amministrativi.' },
{ id: 20, name: 'LAB1', network: '172.16.0.192/27', gateway: '172.16.0.193', note: 'Primo laboratorio informatico.' },
{ id: 30, name: 'LAB2', network: '172.16.0.224/27', gateway: '172.16.0.225', note: 'Secondo laboratorio informatico.' },
{ id: 40, name: 'LAB3', network: '172.16.1.0/27', gateway: '172.16.1.1', note: 'Terzo laboratorio informatico.' },
{ id: 50, name: 'Wi-Fi', network: '172.16.0.0/25', gateway: '172.16.0.1', note: 'Rete wireless separata dalla segreteria.' },
{ id: 99, name: 'Server', network: '172.16.1.64/29', gateway: '172.16.1.65', note: 'Server DHCP, DNS e web.' }
];

let selectedVlan = 10;
const buttons = document.querySelector('#vlan-buttons');
const grid = document.querySelector('#vlan-grid');

function renderVlans() {
buttons.innerHTML = vlans.map((vlan) =>
'<button type="button" data-vlan="' + vlan.id + '" class="' + (vlan.id === selectedVlan ? 'active' : '') + '">VLAN ' + vlan.id + ' · ' + vlan.name + '</button>'
).join('');
grid.innerHTML = vlans.map((vlan) =>
'<article class="vlan-card ' + (vlan.id === selectedVlan ? 'active' : '') + '">' +
'<span class="vlan-number">VLAN ' + vlan.id + '</span>' +
'<h3>' + vlan.name + '</h3>' +
'<p class="muted">' + vlan.note + '</p>' +
'<p>Rete <code>' + vlan.network + '</code><br>Gateway <code>' + vlan.gateway + '</code></p>' +
'</article>'
).join('');
buttons.querySelectorAll('button').forEach((button) => {
button.addEventListener('click', () => {
selectedVlan = Number(button.dataset.vlan);
renderVlans();
});
});
}

document.querySelector('#acl-form').addEventListener('submit', (event) => {
event.preventDefault();
const source = document.querySelector('#source').value;
const destination = document.querySelector('#destination').value;
const service = document.querySelector('#service').value;
const result = document.querySelector('#acl-result');
let allowed = true;
let text = 'Traffico consentito dalle regole del progetto.';

if (source === 'wifi' && destination === 'segreteria') {
allowed = false;
text = 'Traffico bloccato da WIFI-NO-SEGR: il Wi-Fi non può raggiungere la segreteria.';
} else if (source === 'lab' && destination === 'web' && service === 'altro') {
allowed = false;
text = 'Traffico bloccato da LAB-WEB: verso il server web sono consentiti solo HTTP e HTTPS.';
} else if (source === 'lab' && destination === 'web') {
text = 'Traffico consentito da LAB-WEB: il laboratorio può usare HTTP e HTTPS verso il server web.';
}

result.textContent = (allowed ? '✅ ' : '⛔ ') + text;
result.className = 'result ' + (allowed ? 'allow' : 'deny');
});

renderVlans();
</script>
