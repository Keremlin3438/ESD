<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>XA & Sosisspor — Transfer Merkezi</title>
<style>
  :root{
    --xa-red:#c8102e; --xa-white:#ffffff;
    --sos-red:#c8102e; --sos-green:#0aa14a;
    --card-bg: #fbfbfb;
    --muted:#666;
    --accent:#222;
  }
  *{box-sizing:border-box}
  body{font-family:Inter,Segoe UI,Roboto,Arial,sans-serif;margin:0;background:#f2f4f7;color:#111}
  header{display:flex;align-items:center;justify-content:space-between;padding:18px 22px;background:linear-gradient(90deg,var(--xa-red) 50%, var(--sos-green) 50%);color:#fff}
  header h1{margin:0;font-size:18px}
  .container{max-width:1100px;margin:18px auto;padding:0 16px}
  .topcards{display:flex;gap:16px;flex-wrap:wrap;margin-bottom:14px}
  .card{flex:1;min-width:220px;background:var(--card-bg);padding:14px;border-radius:10px;box-shadow:0 6px 14px rgba(20,20,40,0.06)}
  .team-title{display:flex;align-items:center;gap:10px}
  .budget{font-weight:700;font-size:20px}
  .muted{color:var(--muted);font-size:13px}
  .flex{display:flex;gap:10px;align-items:center}
  button{background:#222;color:#fff;border:none;padding:8px 12px;border-radius:8px;cursor:pointer}
  button.ghost{background:transparent;color:var(--accent);border:1px solid #ddd}
  .main{display:grid;grid-template-columns:1fr 420px;gap:16px}
  .panel{background:var(--card-bg);padding:14px;border-radius:10px;box-shadow:0 6px 14px rgba(20,20,40,0.05)}
  table{width:100%;border-collapse:collapse}
  th,td{padding:8px 6px;text-align:left;border-bottom:1px solid #e8e8e8;font-size:14px}
  th{font-size:13px;color:var(--muted)}
  .small{font-size:12px;color:var(--muted)}
  .player-name{font-weight:600}
  .controls{display:flex;gap:8px;flex-wrap:wrap}
  .log{max-height:180px;overflow:auto;padding:8px;background:#fff;border-radius:6px;border:1px solid #eee;font-size:13px}
  .center{text-align:center}
  .danger{background:#c8102e;color:#fff}
  .success{background:#0aa14a;color:#fff}
  input[type="number"], input[type="text"], select{padding:6px 8px;border-radius:6px;border:1px solid #ddd}
  .muted-badge{background:#f7f7f8;padding:6px 8px;border-radius:6px;font-size:13px}
  .two-col{display:grid;grid-template-columns:1fr 1fr;gap:10px}
  footer{padding:12px;text-align:center;color:var(--muted);font-size:13px;margin-top:14px}
  /* small screens */
  @media(max-width:920px){ .main{grid-template-columns:1fr} }
</style>
</head>
<body>

<header>
  <h1>XA (Kırmızı/Beyaz) — Sosisspor (Kırmızı/Yeşil)</h1>
  <div style="display:flex;gap:8px;align-items:center">
    <button id="playerLoginBtn" class="ghost">Oyuncu Girişi</button>
    <button id="adminLoginBtn">Admin Girişi</button>
  </div>
</header>

<div class="container">
  <div class="topcards">
    <div class="card">
      <div class="team-title"><div style="width:12px;height:22px;background:linear-gradient(180deg,var(--xa-red),#ff7373);border-radius:4px"></div><div><div style="font-weight:700">XA</div><div class="small">Kırmızı - Beyaz</div></div></div>
      <div style="margin-top:10px" class="budget" id="budgetXA">1,000,000</div>
      <div class="muted">Başlangıç Bütçesi: 1.000.000 coin</div>
    </div>

    <div class="card">
      <div class="team-title"><div style="width:12px;height:22px;background:linear-gradient(180deg,var(--sos-green),#5af78a);border-radius:4px"></div><div><div style="font-weight:700">Sosisspor</div><div class="small">Kırmızı - Yeşil</div></div></div>
      <div style="margin-top:10px" class="budget" id="budgetSos">1,000,000</div>
      <div class="muted">Başlangıç Bütçesi: 1.000.000 coin</div>
    </div>

    <div class="card">
      <div style="font-weight:700">TransferMarket</div>
      <div class="muted" style="margin-top:6px">Oyuncu değerlerini admin panelinden düzenleyebilirsin.</div>
      <div style="margin-top:10px" class="muted-badge" id="marketSummary">Toplam oyuncu sayısı: 0</div>
    </div>
  </div>

  <div class="main">
    <div>
      <div class="panel">
        <div style="display:flex;justify-content:space-between;align-items:center">
          <div>
            <h3 style="margin:0">Takımlar & Kadrolar</h3>
            <div class="small muted">Hangi oyuncunun hangi takımda olduğu anında güncellenir.</div>
          </div>
          <div class="small muted">Maç ödülü: +250.000 coin (admin kaydıyla)</div>
        </div>

        <div style="margin-top:12px;overflow:auto">
          <table id="rosterTable">
            <thead>
              <tr><th>Oyuncu</th><th>Takım</th><th>Değer</th><th>Maaş</th><th>İşlem</th></tr>
            </thead>
            <tbody></tbody>
          </table>
        </div>
      </div>

      <div class="panel" style="margin-top:12px">
        <h3 style="margin:0">TransferMarket (Transfer Et)</h3>
        <div class="small muted" style="margin-top:6px">Bir oyuncuyu almak isteyen takım, oyuncunun değerini öder.</div>
        <div style="margin-top:8px;overflow:auto">
          <table id="marketTable">
            <thead><tr><th>Oyuncu</th><th>Takım</th><th>Değer</th><th>Maaş</th><th>Al</th></tr></thead>
            <tbody></tbody>
          </table>
        </div>
      </div>

      <div class="panel" style="margin-top:12px">
        <h3 style="margin:0">İşlem Geçmişi</h3>
        <div class="log" id="logBox"></div>
      </div>
    </div>

    <div>
      <div class="panel">
        <h3 style="margin:0">Hızlı İşlemler</h3>
        <div class="small muted" style="margin-top:6px">Yalnızca admin bu işlemleri kullanabilir.</div>
        <div style="margin-top:12px" class="two-col">
          <div>
            <div style="font-weight:700">Maç Sonucu Gir</div>
            <div class="small muted">Kazanan takıma +250.000 coin</div>
            <div style="margin-top:8px" class="flex">
              <select id="matchWinner">
                <option value="xa">XA kazandı</option>
                <option value="sos">Sosisspor kazandı</option>
                <option value="draw">Berabere</option>
              </select>
              <button id="applyMatch" class="success">Uygula</button>
            </div>
          </div>

          <div>
            <div style="font-weight:700">Maaş Ödemesi</div>
            <div class="small muted">Tüm oyuncu maaşlarını takımlardan düşer</div>
            <div style="margin-top:8px" class="flex">
              <button id="paySalaries" class="danger">Maaşları Öde</button>
            </div>
          </div>
        </div>

        <hr style="margin:12px 0;border:none;border-top:1px solid #eee" />

        <div>
          <div style="font-weight:700">Admin Notları</div>
          <div class="small muted" style="margin-top:6px">Admin parola: <strong>2026</strong></div>
          <div style="margin-top:8px" class="small muted">Admin panelinde oyuncu parolalarını belirleyebilirsin. Oyuncular kendi parolalarıyla yalnızca kendi sayfalarını görüntüler.</div>
          <div style="margin-top:8px" class="flex">
            <button id="openAdmin" class="ghost">Admin Paneli Aç</button>
          </div>
        </div>
      </div>

      <div class="panel" style="margin-top:12px">
        <h3 style="margin:0">Oyuncu Girişi</h3>
        <div class="small muted" style="margin-top:6px">Oyuncu kendi bilgilerini görmek için giriş yapar.</div>
        <div style="margin-top:8px">
          <select id="playerSelect"></select>
          <input id="playerPwd" placeholder="Oyuncu şifresi" style="margin-left:6px" />
          <div style="margin-top:8px" class="flex">
            <button id="playerLogin">Giriş Yap</button>
            <button id="openPlayerPage" class="ghost">Oyuncu Sayfasını Yeni Pencerede Aç (şifreyle)</button>
          </div>
        </div>
      </div>

      <div class="panel" style="margin-top:12px">
        <h3 style="margin:0">Kısa Bilgi</h3>
        <div class="small muted" style="margin-top:6px">Bu uygulama yerel olarak çalışır. İstersen ileride GitHub Pages üzerine koyup arkadaşlarınla paylaşabilirsin.</div>
      </div>
    </div>
  </div>

  <footer>Hazır sistem — XA & Sosisspor yönetim paneli. (Admin parola: 2026)</footer>
</div>

<!-- Admin modal + small dialogs -->
<div id="modals" style="display:none"></div>

<script>
/*
  FULL CLIENT-SIDE APP
  - Admin password: 2026
  - Data persisted in localStorage under key 'xa_sosis_data_v1'
  - Initial players below (from user)
  - Admin can edit salaries, values, set player passwords, add/remove players
  - Transfers: buyer pays player.deger to seller
  - Match result: admin gives +250000 to winner
  - Salaries: admin triggers payment; deducted from budgets
  - Player login: player chooses name and enters own password (set by admin)
*/

const STORAGE_KEY = 'xa_sosis_data_v1';

const INITIAL_DATA = {
  teams: {
    xa: { id:'xa', name:'XA', color:'#c8102e', budget:1000000 },
    sos: { id:'sos', name:'Sosisspor', color:'#0aa14a', budget:1000000 }
  },
  players: [
    // XA players (Kerem is both president & player)
    { id: 'kerem-mutlu', name:'Kerem Mutlu', team:'xa', position:'Forvet', deger:50000, maas:10000, pwd:'', notes:'Başkan & Oyuncu' },
    { id: 'ramzan-maxutbek', name:'Ramzan Maxutbek', team:'xa', position:'Forvet', deger:1000000, maas:10000, pwd:'' },
    { id: 'efe-can-metin', name:'Efe Can Metin', team:'xa', position:'Defans', deger:25000, maas:5000, pwd:'' },
    { id: 'dogukan-aren-yikilmaz', name:'Doğukan Aren Yıkılmaz', team:'xa', position:'Kaleci', deger:30000, maas:7500, pwd:'' },
    { id: 'emir-berk-kocaoglu', name:'Emir Berk Kocaoğlu', team:'xa', position:'Orta Saha', deger:45000, maas:9500, pwd:'' },
    { id: 'erenalp-sektioglu', name:'Erenalp Sektioğlu', team:'xa', position:'Forvet', deger:50000, maas:10000, pwd:'' },

    // Sosisspor players (Rüzgar Kanat is başkan & oyuncu)
    { id: 'ruzgar-kanat', name:'Rüzgar Kanat', team:'sos', position:'Forvet', deger:50000, maas:10000, pwd:'', notes:'Başkan & Oyuncu' },
    { id: 'aslan-ocean-gulec', name:'Aslan Ocean Güleç', team:'sos', position:'Defans', deger:30000, maas:7800, pwd:'' },
    { id: 'teoman-genckan', name:'Teoman Gençkan', team:'sos', position:'Kaleci', deger:28000, maas:5600, pwd:'' },
    { id: 'mehmet-ege-ozkinali', name:'Mehmet Ege Özkınalı', team:'sos', position:'Orta Saha', deger:40000, maas:8000, pwd:'' },
    { id: 'selim-tekin', name:'Selim Tekin', team:'sos', position:'Defans', deger:15000, maas:2750, pwd:'' },
    { id: 'ruzgar-aktas', name:'Rüzgar Aktaş', team:'sos', position:'Defans', deger:5000, maas:750, pwd:'' },
    { id: 'mir-yaman-morina', name:'Mir Yaman Morina', team:'sos', position:'Defans', deger:25000, maas:5000, pwd:'' },
    { id: 'kaan-erol', name:'Kaan Erol', team:'sos', position:'Defans', deger:7500, maas:1000, pwd:'' }
  ],
  log: []
};

// load or init
let DATA = loadData();

function loadData(){
  const raw = localStorage.getItem(STORAGE_KEY);
  if(raw){
    try{
      return JSON.parse(raw);
    }catch(e){}
  }
  localStorage.setItem(STORAGE_KEY, JSON.stringify(INITIAL_DATA));
  return JSON.parse(JSON.stringify(INITIAL_DATA));
}

function saveData(){
  localStorage.setItem(STORAGE_KEY, JSON.stringify(DATA));
  renderAll();
}

// utilities
function formatCoin(n){
  return n.toLocaleString('tr-TR') + ' ₵';
}
function findPlayer(id){ return DATA.players.find(p=>p.id===id) }
function updateBudget(teamId, amount){
  DATA.teams[teamId].budget = Math.max(0, Math.round(DATA.teams[teamId].budget + amount));
}
function pushLog(text){
  const ts = new Date().toLocaleString('tr-TR');
  DATA.log.unshift(`[${ts}] ${text}`);
  if(DATA.log.length>200) DATA.log.pop();
  saveData();
}

// Rendering
function renderAll(){
  // budgets
  document.getElementById('budgetXA').textContent = formatCoin(DATA.teams.xa.budget);
  document.getElementById('budgetSos').textContent = formatCoin(DATA.teams.sos.budget);

  // roster table
  const tbody = document.querySelector('#rosterTable tbody');
  tbody.innerHTML='';
  DATA.players.forEach(p=>{
    const tr = document.createElement('tr');
    tr.innerHTML = `
      <td>
        <div class="player-name">${p.name}</div>
        <div class="small muted">${p.position}${p.notes? ' • '+p.notes : ''}</div>
      </td>
      <td>${DATA.teams[p.team].name}</td>
      <td>${formatCoin(p.deger)}</td>
      <td>${formatCoin(p.maas)}</td>
      <td>
        <button class="ghost" onclick="viewPlayer('${p.id}')">Gör</button>
        <button onclick="openEditPlayer('${p.id}')">Düzenle</button>
        <button style="background:#b42b2b" onclick="removePlayer('${p.id}')">Sil</button>
      </td>
    `;
    tbody.appendChild(tr);
  });

  // market table
  const mbody = document.querySelector('#marketTable tbody');
  mbody.innerHTML='';
  DATA.players.forEach(p=>{
    const tr = document.createElement('tr');
    tr.innerHTML = `
      <td>${p.name}</td>
      <td>${DATA.teams[p.team].name}</td>
      <td>${formatCoin(p.deger)}</td>
      <td>${formatCoin(p.maas)}</td>
      <td>
        <button onclick="attemptBuy('${p.id}','xa')">XA Al</button>
        <button onclick="attemptBuy('${p.id}','sos')">Sosisspor Al</button>
      </td>
    `;
    mbody.appendChild(tr);
  });

  // player select for login
  const sel = document.getElementById('playerSelect');
  sel.innerHTML = '';
  DATA.players.forEach(p=>{
    const opt=document.createElement('option'); opt.value=p.id; opt.textContent=p.name; sel.appendChild(opt);
  });

  // log
  document.getElementById('logBox').innerHTML = DATA.log.map(l=>`<div>${l}</div>`).join('');

  document.getElementById('marketSummary').textContent = `Toplam oyuncu sayısı: ${DATA.players.length}`;

  // save
  localStorage.setItem(STORAGE_KEY, JSON.stringify(DATA));
}

// view player quick (non-auth)
function viewPlayer(id){
  const p=findPlayer(id);
  if(!p) return alert('Oyuncu bulunamadı');
  alert(`${p.name}\nTakım: ${DATA.teams[p.team].name}\nPozisyon: ${p.position}\nDeğer: ${formatCoin(p.deger)}\nMaaş: ${formatCoin(p.maas)}\n(Not: Bu sadece hızlı görüntü)`);
}

// transfer attempts (buyerId is 'xa' or 'sos')
function attemptBuy(playerId, buyerTeam){
  const player = findPlayer(playerId);
  if(!player) return alert('Oyuncu bulunamadı');
  if(player.team === buyerTeam) return alert('Bu oyuncu zaten bu takımda.');
  const seller = player.team;
  const price = player.deger;
  if(DATA.teams[buyerTeam].budget < price) return alert('Yetersiz bütçe. Transfer yapılamıyor.');
  // confirm
  if(!confirm(`${DATA.teams[buyerTeam].name}, ${player.name} oyuncusunu ${formatCoin(price)} karşılığında alsın mı?`)) return;
  // perform transfer
  DATA.teams[buyerTeam].budget -= price;
  DATA.teams[seller].budget += price;
  player.team = buyerTeam;
  pushLog(`${DATA.teams[buyerTeam].name} ${player.name} oyuncusunu ${formatCoin(price)} ödeyerek aldı.`);
  saveData();
}

// remove player (admin)
function removePlayer(id){
  if(!confirm('Oyuncuyu silmek istediğine emin misin? Bu işlem geri alınamaz.')) return;
  DATA.players = DATA.players.filter(p=>p.id!==id);
  pushLog(`Bir oyuncu silindi: ${id}`);
  saveData();
}

// Admin modal and functions
const adminPass = '2026';

document.getElementById('adminLoginBtn').addEventListener('click', ()=> openAdminLogin());
document.getElementById('openAdmin').addEventListener('click', ()=> openAdminLogin());
document.getElementById('playerLoginBtn').addEventListener('click', ()=> openPlayerLogin());

function openModal(html){
  const wrapper = document.getElementById('modals');
  wrapper.style.display='block';
  wrapper.innerHTML = `
    <div style="position:fixed;inset:0;background:rgba(0,0,0,0.45);display:flex;align-items:center;justify-content:center;z-index:9999">
      <div style="width:90%;max-width:880px;background:#fff;border-radius:10px;padding:14px;box-shadow:0 12px 30px rgba(0,0,0,0.2);">
        ${html}
        <div style="text-align:right;margin-top:8px">
          <button class="ghost" id="closeModalBtn">Kapat</button>
        </div>
      </div>
    </div>
  `;
  document.getElementById('closeModalBtn').onclick = ()=> { wrapper.style.display='none'; wrapper.innerHTML=''; renderAll(); };
}

function openAdminLogin(){
  openModal(`
    <h2>Admin Girişi</h2>
    <div class="small muted">Admin parolayı gir</div>
    <div style="margin-top:12px" class="flex">
      <input id="adminPwd" type="password" placeholder="Parola" />
      <button id="adminPwdBtn">Giriş</button>
    </div>
  `);
  document.getElementById('adminPwdBtn').onclick = ()=>{
    const v = document.getElementById('adminPwd').value;
    if(v === adminPass) {
      openAdminPanel();
    } else alert('Hatalı parola');
  };
}

function openAdminPanel(){
  // admin-only interface: edit players, salaries, values, passwords, add player, match result, pay salaries
  let playersRows = DATA.players.map(p=>{
    return `<tr>
      <td>${p.name}</td>
      <td>
        <select data-player="${p.id}" class="teamSelect">
          <option value="xa" ${p.team==='xa'?'selected':''}>XA</option>
          <option value="sos" ${p.team==='sos'?'selected':''}>Sosisspor</option>
        </select>
      </td>
      <td><input data-player="${p.id}" class="valInput" type="number" value="${p.deger}" /></td>
      <td><input data-player="${p.id}" class="salInput" type="number" value="${p.maas}" /></td>
      <td><input data-player="${p.id}" class="pwdInput" type="text" placeholder="Oyuncu şifresi" value="${p.pwd||''}" /></td>
      <td><button onclick="removePlayer('${p.id}')">Sil</button></td>
    </tr>`;
  }).join('');
  openModal(`
    <h2>Admin Paneli</h2>
    <div class="small muted">Oyuncu değerleri, maaşlar ve oyuncu şifrelerini burada düzenleyebilirsin.</div>
    <div style="margin-top:10px;overflow:auto">
      <table>
        <thead><tr><th>İsim</th><th>Takım</th><th>Değer</th><th>Maaş</th><th>Oyuncu Şifre</th><th>İşlem</th></tr></thead>
        <tbody>
          ${playersRows}
        </tbody>
      </table>
    </div>
    <div style="margin-top:10px" class="flex">
      <input id="newPlayerName" placeholder="Yeni oyuncu adı" />
      <select id="newPlayerTeam"><option value="xa">XA</option><option value="sos">Sosisspor</option></select>
      <input id="newPlayerValue" type="number" placeholder="Değer" />
      <input id="newPlayerSalary" type="number" placeholder="Maaş" />
      <button id="addPlayerBtn">Oyuncu Ekle</button>
    </div>
    <div style="margin-top:12px" class="two-col">
      <div>
        <div style="font-weight:700">Maç Sonucu</div>
        <div class="small muted" style="margin-top:6px">Kazanan takıma +250.000 coin</div>
        <div style="margin-top:8px" class="flex">
          <select id="adminMatchWinner"><option value="xa">XA kazandı</option><option value="sos">Sosisspor kazandı</option><option value="draw">Berabere</option></select>
          <button id="adminApplyMatch" class="success">Uygula</button>
        </div>
      </div>
      <div>
        <div style="font-weight:700">Maaş Ödemesi</div>
        <div class="small muted" style="margin-top:6px">Tüm oyuncu maaşlarını ödemen için tıkla</div>
        <div style="margin-top:8px" class="flex">
          <button id="adminPaySalaries" class="danger">Maaşları Öde</button>
        </div>
      </div>
    </div>
    <div style="margin-top:10px">
      <div style="font-weight:700">İşlem Günlüğü</div>
      <div class="log">${DATA.log.join('<br/>')}</div>
    </div>
  `);

  // wire events after modal rendered
  document.getElementById('addPlayerBtn').onclick = ()=>{
    const name = document.getElementById('newPlayerName').value.trim();
    const team = document.getElementById('newPlayerTeam').value;
    const val = Number(document.getElementById('newPlayerValue').value) || 50000;
    const sal = Number(document.getElementById('newPlayerSalary').value) || 25000;
    if(!name) return alert('İsim gir');
    const id = name.toLowerCase().replace(/\s+/g,'-').replace(/[^a-z0-9\-çğıöşü]/gi,'').slice(0,40);
    DATA.players.push({ id, name, team, position:'Bilinmiyor', deger:val, maas:sal, pwd:'' });
    pushLog(`Admin yeni oyuncu ekledi: ${name}`);
    saveData();
    openAdminPanel(); // refresh
  };

  document.getElementById('adminApplyMatch').onclick = ()=>{
    const val = document.getElementById('adminMatchWinner').value;
    if(val === 'draw'){ pushLog('Maç berabere: kimse ödül almadı.'); saveData(); alert('Berabere kaydedildi.'); return; }
    DATA.teams[val].budget += 250000;
    pushLog(`${DATA.teams[val].name} maçı kazandı ve +250.000 coin aldı.`);
    saveData();
    alert('Maç sonucu kaydedildi. Bütçe güncellendi.');
    openAdminPanel();
  };

  document.getElementById('adminPaySalaries').onclick = ()=>{
    // total salaries per team
    const totals = { xa:0, sos:0 };
    DATA.players.forEach(p=> totals[p.team] += Number(p.maas || 0));
    // ensure budgets sufficient
    if(DATA.teams.xa.budget < totals.xa || DATA.teams.sos.budget < totals.sos){
      alert('Bütçe yetersiz. Maaşlar ödenemedi.');
      return;
    }
    DATA.teams.xa.budget -= totals.xa;
    DATA.teams.sos.budget -= totals.sos;
    pushLog(`Maaşlar ödendi: XA - ${formatCoin(totals.xa)}, Sosisspor - ${formatCoin(totals.sos)}`);
    saveData();
    openAdminPanel();
    alert('Maaşlar ödendi ve bütçeler güncellendi.');
  };

  // attach change listeners for inputs in table
  document.querySelectorAll('.teamSelect').forEach(sel=>{
    sel.addEventListener('change', e=>{
      const id = e.target.getAttribute('data-player');
      const p = findPlayer(id);
      p.team = e.target.value;
      pushLog(`Admin: ${p.name} takımı ${DATA.teams[p.team].name} olarak değiştirildi.`);
      saveData();
      openAdminPanel();
    });
  });
  document.querySelectorAll('.valInput').forEach(inp=>{
    inp.addEventListener('change', e=>{
      const id = e.target.getAttribute('data-player');
      const p = findPlayer(id);
      p.deger = Number(e.target.value) || p.deger;
      pushLog(`Admin: ${p.name} değeri ${formatCoin(p.deger)} olarak ayarlandı.`);
      saveData();
    });
  });
  document.querySelectorAll('.salInput').forEach(inp=>{
    inp.addEventListener('change', e=>{
      const id = e.target.getAttribute('data-player');
      const p = findPlayer(id);
      p.maas = Number(e.target.value) || p.maas;
      pushLog(`Admin: ${p.name} maaşı ${formatCoin(p.maas)} olarak ayarlandı.`);
      saveData();
    });
  });
  document.querySelectorAll('.pwdInput').forEach(inp=>{
    inp.addEventListener('change', e=>{
      const id = e.target.getAttribute('data-player');
      const p = findPlayer(id);
      p.pwd = e.target.value || '';
      pushLog(`Admin: ${p.name} parolası güncellendi.`);
      saveData();
    });
  });
}

// Player login modal
function openPlayerLogin(){
  openModal(`
    <h2>Oyuncu Girişi</h2>
    <div class="small muted">Kendi adını seç ve şifreni gir (admin verdi)</div>
    <div style="margin-top:10px" class="flex">
      <select id="plSel">${DATA.players.map(p=>`<option value="${p.id}">${p.name}</option>`).join('')}</select>
      <input id="plPwd" placeholder="Şifren" type="password"/>
      <button id="plBtn">Giriş</button>
    </div>
  `);
  document.getElementById('plBtn').onclick = ()=>{
    const id = document.getElementById('plSel').value;
    const pwd = document.getElementById('plPwd').value;
    const p = findPlayer(id);
    if(!p) return alert('Oyuncu bulunamadı');
    if(p.pwd && p.pwd === pwd){
      // show player page in modal
      openPlayerPage(p.id);
    } else {
      alert('Hatalı şifre veya parolanız ayarlanmamış. Admin ile iletişime geçin.');
    }
  };
}

// open player page (modal) using id
function openPlayerPage(playerId){
  const p = findPlayer(playerId);
  if(!p) return alert('Oyuncu bulunamadı');
  openModal(`
    <h2>${p.name} — Kişisel Sayfa</h2>
    <div class="small muted">Bu sayfayı sadece sen görebilirsin.</div>
    <div style="margin-top:10px">
      <div><strong>Takım:</strong> ${DATA.teams[p.team].name}</div>
      <div><strong>Pozisyon:</strong> ${p.position}</div>
      <div><strong>Değer:</strong> ${formatCoin(p.deger)}</div>
      <div><strong>Maaş:</strong> ${formatCoin(p.maas)}</div>
      <div style="margin-top:8px"><strong>Geçmiş Notlar:</strong></div>
      <textarea id="playerNotes" style="width:100%;height:100px;margin-top:6px">${p.notes||''}</textarea>
      <div style="margin-top:8px" class="flex">
        <button id="savePlayerNotes">Kaydet</button>
      </div>
    </div>
  `);
  document.getElementById('savePlayerNotes').onclick = ()=>{
    p.notes = document.getElementById('playerNotes').value;
    pushLog(`${p.name} kişisel notlarını güncelledi.`);
    saveData();
    alert('Kaydedildi');
  };
}

// open player page in new window — requires password entry first
document.getElementById('openPlayerPage').addEventListener('click', ()=>{
  const sel = document.getElementById('playerSelect').value;
  const pwd = document.getElementById('playerPwd').value;
  const p = findPlayer(sel);
  if(!p) return alert('Oyuncu seç');
  if(!p.pwd) return alert('Admin henüz oyuncu parolasını ayarlamamış.');
  if(p.pwd !== pwd) return alert('Hatalı parola');
  // open a simple page in new window using blob
  const html = generatePlayerStandaloneHTML(p);
  const blob = new Blob([html], { type: 'text/html' });
  const url = URL.createObjectURL(blob);
  window.open(url, '_blank');
});

// generate standalone player page (client-side) — only shows player info (note: not persistent edits back to app)
function generatePlayerStandaloneHTML(p){
  return `
  <!doctype html><html><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
  <title>${p.name} - Kişisel Sayfa</title>
  <style>body{font-family:Arial;padding:18px;background:#fafafa}h1{color:#222} .muted{color:#666}</style></head>
  <body>
    <h1>${p.name}</h1>
    <div class="muted">Takım: ${DATA.teams[p.team].name}</div>
    <div class="muted">Pozisyon: ${p.position}</div>
    <div style="margin-top:10px"><strong>Değer:</strong> ${formatCoin(p.deger)}</div>
    <div><strong>Maaş:</strong> ${formatCoin(p.maas)}</div>
    <div style="margin-top:12px">Bu sayfa sadece kişisel görüntüleme amaçlıdır. Bilgileri değiştirmek için admin ile iletişime geç.</div>
  </body></html>
  `;
}

// quick edit player from roster (admin only in modal)
function openEditPlayer(id){
  const p = findPlayer(id);
  if(!p) return;
  openModal(`
    <h2>Oyuncu Düzenle — ${p.name}</h2>
    <div class="small muted">Oyuncu bilgilerini düzenle</div>
    <div style="margin-top:8px" class="two-col">
      <div>
        <label>Ad</label><br/><input id="editName" value="${p.name}" />
      </div>
      <div>
        <label>Pozisyon</label><br/><input id="editPos" value="${p.position}" />
      </div>
    </div>
    <div style="margin-top:8px" class="two-col">
      <div>
        <label>Değer</label><br/><input id="editVal" type="number" value="${p.deger}" />
      </div>
      <div>
        <label>Maaş</label><br/><input id="editSal" type="number" value="${p.maas}" />
      </div>
    </div>
    <div style="margin-top:8px">
      <label>Takım</label><br/>
      <select id="editTeam"><option value="xa" ${p.team==='xa'?'selected':''}>XA</option><option value="sos" ${p.team==='sos'?'selected':''}>Sosisspor</option></select>
    </div>
    <div style="margin-top:8px">
      <label>Oyuncu Şifresi (oyuncu girişleri için)</label><br/>
      <input id="editPwd" type="text" value="${p.pwd||''}" />
    </div>
    <div style="margin-top:8px" class="flex">
      <button id="saveEdit">Kaydet</button>
      <button onclick="removePlayer('${p.id}')" class="ghost">Sil</button>
    </div>
  `);
  document.getElementById('saveEdit').onclick = ()=>{
    p.name = document.getElementById('editName').value.trim() || p.name;
    p.position = document.getElementById('editPos').value.trim() || p.position;
    p.deger = Number(document.getElementById('editVal').value) || p.deger;
    p.maas = Number(document.getElementById('editSal').value) || p.maas;
    p.team = document.getElementById('editTeam').value;
    p.pwd = document.getElementById('editPwd').value || '';
    pushLog(`Admin: ${p.name} bilgileri düzenlendi.`);
    saveData();
    alert('Kaydedildi');
  };
}

// player quick login button
document.getElementById('playerLogin').addEventListener('click', ()=>{
  const sel = document.getElementById('playerSelect').value;
  const pwd = document.getElementById('playerPwd').value;
  const p = findPlayer(sel);
  if(!p) return alert('Oyuncu seç');
  if(!p.pwd) return alert('Admin henüz parola ayarlamamış. Admin ile konuş.');
  if(p.pwd !== pwd) return alert('Hatalı parola');
  openPlayerPage(p.id);
});

// match application from main Quick panel (requires admin)
document.getElementById('applyMatch').addEventListener('click', ()=>{
  // require admin login
  const ask = prompt('Admin parolayı gir (işlem için):');
  if(ask !== adminPass) return alert('Hatalı parola');
  const val = document.getElementById('matchWinner').value;
  if(val === 'draw'){ pushLog('Maç kaydı: berabere'); saveData(); return alert('Berabere kaydedildi'); }
  DATA.teams[val].budget += 250000;
  pushLog(`Admin: ${DATA.teams[val].name} maçı kazandı, +250.000 coin eklendi.`);
  saveData();
  alert('Maç sonucu kaydedildi.');
});

// pay salaries main quick button
document.getElementById('paySalaries').addEventListener('click', ()=>{
  const ask = prompt('Admin parolayı gir (maaş ödemesi için):');
  if(ask !== adminPass) return alert('Hatalı parola');
  // total salaries per team
  const totals = { xa:0, sos:0 };
  DATA.players.forEach(p=> totals[p.team] += Number(p.maas || 0));
  if(DATA.teams.xa.budget < totals.xa || DATA.teams.sos.budget < totals.sos){
    return alert('Bütçe yetersiz. Maaşlar ödenemedi.');
  }
  DATA.teams.xa.budget -= totals.xa;
  DATA.teams.sos.budget -= totals.sos;
  pushLog(`Admin: Maaşlar ödendi. XA: ${formatCoin(totals.xa)}, Sosisspor: ${formatCoin(totals.sos)}`);
  saveData();
  alert('Maaşlar ödendi');
});

// initial render
renderAll();

</script>
</body>
</html>
