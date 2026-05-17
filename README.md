<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ressourcenplaner</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;500;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #0e0f11;
  --surface: #16181c;
  --surface2: #1e2026;
  --surface3: #26292f;
  --border: #2e3138;
  --border2: #3a3e48;
  --text: #f0f0ee;
  --text2: #8a8d96;
  --text3: #555a63;
  --accent: #e8ff47;
  --accent-dim: rgba(232,255,71,0.12);
  --accent-dim2: rgba(232,255,71,0.05);
  --red: #ff5f5f;
  --red-dim: rgba(255,95,95,0.12);
  --r: 10px;
  --r-sm: 6px;
  --r-lg: 16px;
}
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
body {
  font-family: 'DM Sans', sans-serif;
  background: var(--bg);
  color: var(--text);
  min-height: 100vh;
  overflow-x: hidden;
}
body::before {
  content: '';
  position: fixed; inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='4'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.035'/%3E%3C/svg%3E");
  pointer-events: none; z-index: 0; opacity: 0.7;
}
.app { position: relative; z-index: 1; max-width: 900px; margin: 0 auto; padding: 2rem 1.5rem 5rem; }

/* HEADER */
.header { margin-bottom: 2.5rem; display: flex; align-items: center; gap: 14px; }
.logo-mark {
  width: 42px; height: 42px;
  background: var(--accent);
  border-radius: 10px;
  display: flex; align-items: center; justify-content: center;
  font-family: 'Syne', sans-serif; font-weight: 800; font-size: 15px; color: #0e0f11;
  flex-shrink: 0;
}
.header-text {}
.logo-title { font-family: 'Syne', sans-serif; font-size: 21px; font-weight: 700; letter-spacing: -0.4px; }
.logo-sub { font-size: 12px; color: var(--text3); margin-top: 1px; }

/* TABS */
.tabs { display: flex; gap: 2px; background: var(--surface); border: 1px solid var(--border); border-radius: var(--r); padding: 4px; margin-bottom: 2rem; }
.tab {
  flex: 1; padding: 9px 10px;
  background: none; border: none;
  font-family: 'DM Sans', sans-serif; font-size: 13px; font-weight: 500;
  color: var(--text2); cursor: pointer;
  border-radius: var(--r-sm);
  transition: all 0.18s;
  display: flex; align-items: center; justify-content: center; gap: 6px;
}
.tab:hover { color: var(--text); background: var(--surface2); }
.tab.active { background: var(--surface3); color: var(--text); }
.t-badge {
  background: var(--accent-dim); color: var(--accent);
  font-size: 10px; font-weight: 600;
  padding: 1px 6px; border-radius: 20px; min-width: 18px; text-align: center;
}

/* PANEL */
.panel { display: none; }
.panel.active { display: block; animation: fu 0.22s ease; }
@keyframes fu { from { opacity:0; transform:translateY(5px); } to { opacity:1; transform:translateY(0); } }

/* CARD */
.card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--r-lg); padding: 1.5rem; margin-bottom: 1rem; }

/* SECTION HEAD */
.sec-head { display: flex; align-items: center; justify-content: space-between; margin-bottom: 1.25rem; }
.sec-title { font-family: 'Syne', sans-serif; font-size: 15px; font-weight: 700; }
.sec-ct { font-size: 12px; color: var(--text3); background: var(--surface2); border: 1px solid var(--border); padding: 3px 10px; border-radius: 20px; }

/* FORM */
.field { display: flex; flex-direction: column; gap: 4px; }
.field > label { font-size: 10px; font-weight: 600; color: var(--text3); text-transform: uppercase; letter-spacing: 0.07em; }
input[type=text], input[type=number] {
  background: var(--surface2); border: 1px solid var(--border);
  border-radius: var(--r-sm); color: var(--text);
  font-family: 'DM Sans', sans-serif; font-size: 14px;
  padding: 8px 11px; outline: none; width: 100%;
  transition: border-color 0.15s;
}
input:focus { border-color: var(--accent); }
input::placeholder { color: var(--text3); }
input[type=number] { -moz-appearance: textfield; }
input[type=number]::-webkit-outer-spin-button,
input[type=number]::-webkit-inner-spin-button { -webkit-appearance: none; }

.res-row { display: grid; grid-template-columns: 1fr 90px 80px 34px; gap: 8px; align-items: end; margin-bottom: 8px; }
.part-grid { display: grid; grid-template-columns: 1fr 80px 34px; gap: 8px; align-items: end; }

/* BUTTONS */
.btn-accent {
  background: var(--accent); color: #0e0f11;
  border: none; border-radius: var(--r-sm);
  font-family: 'DM Sans', sans-serif; font-size: 13px; font-weight: 600;
  padding: 9px 18px; cursor: pointer;
  display: inline-flex; align-items: center; gap: 6px;
  transition: background 0.15s;
}
.btn-accent:hover { background: #d3eb3a; }
.btn-dashed {
  width: 100%; background: none;
  border: 1px dashed var(--border2); border-radius: var(--r-sm);
  color: var(--text3); font-family: 'DM Sans', sans-serif; font-size: 12px;
  padding: 8px; cursor: pointer; margin-top: 8px;
  display: flex; align-items: center; justify-content: center; gap: 5px;
  transition: all 0.15s;
}
.btn-dashed:hover { border-color: var(--accent); color: var(--accent); }
.btn-icon {
  width: 34px; height: 34px; background: var(--surface2);
  border: 1px solid var(--border); border-radius: var(--r-sm);
  color: var(--text3); font-size: 17px; cursor: pointer;
  display: flex; align-items: center; justify-content: center;
  transition: all 0.15s; flex-shrink: 0;
}
.btn-icon:hover { border-color: var(--red); color: var(--red); background: var(--red-dim); }
.btn-row { display: flex; justify-content: flex-end; margin-top: 1.25rem; }

/* ENTRIES */
.entry-item { background: var(--surface); border: 1px solid var(--border); border-radius: var(--r); padding: 1rem 1.25rem; margin-bottom: 8px; transition: border-color 0.18s; }
.entry-item:hover { border-color: var(--border2); }
.entry-head { display: flex; align-items: center; justify-content: space-between; margin-bottom: 10px; }
.entry-name { font-family: 'Syne', sans-serif; font-size: 14px; font-weight: 600; }
.entry-date { font-size: 11px; color: var(--text3); }
.btn-del { background: none; border: none; color: var(--text3); cursor: pointer; font-size: 14px; padding: 2px 4px; border-radius: 4px; transition: color 0.15s; }
.btn-del:hover { color: var(--red); }
.pills { display: flex; flex-wrap: wrap; gap: 5px; }
.pill { background: var(--surface2); border: 1px solid var(--border); border-radius: 20px; padding: 3px 9px; font-size: 12px; color: var(--text2); display: flex; align-items: center; gap: 4px; }
.pill strong { color: var(--text); font-weight: 500; }
.pill .unit { font-size: 10px; color: var(--text3); }

/* EMPTY */
.empty { text-align: center; padding: 3rem; color: var(--text3); font-size: 13px; }
.empty-icon { font-size: 32px; display: block; margin-bottom: 8px; opacity: 0.45; }

/* DIVIDER */
.div { height: 1px; background: var(--border); margin: 1.25rem 0; }

/* PART BOX */
.part-box { background: var(--surface2); border: 1px solid var(--border); border-radius: var(--r); padding: 1rem; margin-bottom: 10px; }
.part-box-label { font-size: 10px; font-weight: 600; text-transform: uppercase; letter-spacing: 0.07em; color: var(--text3); margin: 10px 0 6px; }

/* VEHICLE FORM */
.fz-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-bottom: 14px; }
@media (max-width: 540px) { .fz-grid { grid-template-columns: 1fr; } .res-row { grid-template-columns: 1fr 80px 34px; } }

/* BOARD */
.board { display: grid; grid-template-columns: repeat(auto-fill, minmax(255px, 1fr)); gap: 12px; }
.bc {
  background: var(--surface); border: 1px solid var(--border);
  border-radius: var(--r-lg); padding: 1.25rem;
  cursor: grab; transition: all 0.2s; user-select: none;
}
.bc:active { cursor: grabbing; }
.bc.dragging { opacity: 0.35; border-color: var(--accent); }
.bc.drag-over { border-color: var(--accent); background: var(--accent-dim2); transform: scale(1.015); }
.bc-header { display: flex; align-items: flex-start; justify-content: space-between; margin-bottom: 12px; }
.bc-typ { font-size: 10px; color: var(--text3); text-transform: uppercase; letter-spacing: 0.07em; margin-bottom: 3px; }
.bc-name { font-family: 'Syne', sans-serif; font-size: 15px; font-weight: 700; }
.drag-h { color: var(--text3); font-size: 18px; cursor: grab; line-height: 1; }
.bc-part-label { font-size: 10px; font-weight: 600; text-transform: uppercase; letter-spacing: 0.07em; color: var(--text3); margin: 10px 0 6px; }
.bc-part {
  background: var(--surface2); border-radius: var(--r-sm);
  padding: 7px 10px; margin-bottom: 4px;
  display: flex; align-items: center; justify-content: space-between;
}
.bc-part-name { font-size: 13px; font-weight: 500; }
.bc-part-qty { font-size: 12px; color: var(--text3); }
.bc-res-chips { display: flex; flex-wrap: wrap; gap: 4px; margin-top: 6px; }
.bc-chip { font-size: 11px; padding: 2px 8px; border-radius: 20px; background: var(--accent-dim); color: var(--accent); font-weight: 500; }

/* LAGER TABLE */
.lager-table { width: 100%; border-collapse: collapse; }
.lager-table th {
  font-size: 10px; font-weight: 600; text-transform: uppercase; letter-spacing: 0.07em;
  color: var(--text3); padding: 8px 12px; text-align: left;
  border-bottom: 1px solid var(--border);
}
.lager-table td { padding: 0; border-bottom: 1px solid var(--border); }
.lager-table tr:last-child td { border-bottom: none; }
.lager-row td { vertical-align: middle; }
.lager-cell { padding: 10px 12px; font-size: 13px; color: var(--text); }
.lager-cell.name { font-weight: 500; font-family: 'Syne', sans-serif; font-size: 13px; }
.lager-cell.muted { color: var(--text3); font-size: 12px; }
.lager-cell.actions { display: flex; align-items: center; gap: 6px; justify-content: flex-end; padding-right: 10px; }
.lager-edit-row td { padding: 8px 10px; background: var(--surface2); }
.lager-edit-grid { display: grid; grid-template-columns: 1fr 100px 100px auto; gap: 8px; align-items: end; }
.qty-badge {
  background: var(--accent-dim); color: var(--accent);
  font-size: 12px; font-weight: 600;
  padding: 3px 9px; border-radius: 20px;
  display: inline-flex; align-items: center; gap: 4px;
}
.btn-edit {
  width: 30px; height: 30px; background: var(--surface2);
  border: 1px solid var(--border); border-radius: var(--r-sm);
  color: var(--text3); font-size: 14px; cursor: pointer;
  display: flex; align-items: center; justify-content: center;
  transition: all 0.15s; flex-shrink: 0;
}
.btn-edit:hover { border-color: var(--accent); color: var(--accent); background: var(--accent-dim); }
.btn-save-inline {
  background: var(--accent); color: #0e0f11;
  border: none; border-radius: var(--r-sm);
  font-family: 'DM Sans', sans-serif; font-size: 12px; font-weight: 600;
  padding: 7px 13px; cursor: pointer; white-space: nowrap;
  transition: background 0.15s;
}
.btn-save-inline:hover { background: #d3eb3a; }
.btn-cancel-inline {
  background: none; border: 1px solid var(--border);
  border-radius: var(--r-sm); color: var(--text3);
  font-family: 'DM Sans', sans-serif; font-size: 12px;
  padding: 7px 12px; cursor: pointer;
  transition: all 0.15s;
}
.btn-cancel-inline:hover { border-color: var(--border2); color: var(--text); }

/* TOAST */
.toast {
  position: fixed; bottom: 2rem; left: 50%;
  transform: translateX(-50%) translateY(8px);
  background: var(--surface3); border: 1px solid var(--border2);
  color: var(--text); font-size: 13px;
  padding: 10px 18px; border-radius: var(--r);
  opacity: 0; pointer-events: none;
  transition: all 0.22s; white-space: nowrap; z-index: 999;
  display: flex; align-items: center; gap: 8px;
}
.toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }
.toast-dot { width: 7px; height: 7px; background: var(--accent); border-radius: 50%; flex-shrink: 0; }
</style>
</head>
<body>
<div class="app">

  <!-- HEADER -->
  <div class="header">
    <div class="logo-mark">RP</div>
    <div class="header-text">
      <div class="logo-title">Ressourcenplaner</div>
      <div class="logo-sub">Ressourcen · Fahrzeuge · Planungsboard</div>
    </div>
  </div>

  <!-- TABS -->
  <div class="tabs">
    <button class="tab active" onclick="sw('res',this)">🗃 Lagerbestand <span class="t-badge" id="b-res">0</span></button>
    <button class="tab" onclick="sw('fz',this)">🚗 Fahrzeuge <span class="t-badge" id="b-fz">0</span></button>
    <button class="tab" onclick="sw('board',this)">🗂 Board</button>
  </div>

  <!-- ── TAB: LAGERBESTAND ── -->
  <div class="panel active" id="p-res">
    <div class="card">
      <div class="sec-head"><span class="sec-title">Ressource hinzufügen</span></div>
      <div style="display:grid;grid-template-columns:1fr 120px 110px;gap:10px;align-items:end">
        <div class="field"><label>Ressourcenname</label><input type="text" id="lb-name" placeholder="z.B. Motoröl, Bremsflüssigkeit …"/></div>
        <div class="field"><label>Menge</label><input type="number" id="lb-qty" placeholder="0" min="0" step="any"/></div>
        <div class="field"><label>Einheit</label><input type="text" id="lb-unit" placeholder="z.B. L, kg, Stk …"/></div>
      </div>
      <div class="btn-row"><button class="btn-accent" onclick="saveLager()">Hinzufügen →</button></div>
    </div>
    <div class="sec-head"><span class="sec-title">Bestand</span><span class="sec-ct" id="res-ct">0 Einträge</span></div>
    <div id="res-list"></div>
  </div>

  <!-- ── TAB: FAHRZEUGE ── -->
  <div class="panel" id="p-fz">
    <div class="card">
      <div class="sec-head"><span class="sec-title">Neues Fahrzeug</span></div>
      <div class="fz-grid">
        <div class="field"><label>Fahrzeugname / Kennzeichen</label><input type="text" id="fz-name" placeholder="z.B. BMW E46, AB-CD-123 …"/></div>
        <div class="field"><label>Typ (optional)</label><input type="text" id="fz-typ" placeholder="z.B. PKW, LKW, Motorrad …"/></div>
      </div>
      <div class="div"></div>
      <p style="font-size:10px;color:var(--text3);text-transform:uppercase;letter-spacing:0.07em;font-weight:600;margin-bottom:10px">Benötigte Teile</p>
      <div id="fz-parts"></div>
      <button class="btn-dashed" onclick="addFzPart()">+ Teil hinzufügen</button>
      <div class="btn-row"><button class="btn-accent" onclick="saveFz()">Fahrzeug speichern →</button></div>
    </div>
    <div class="sec-head"><span class="sec-title">Fahrzeuge</span><span class="sec-ct" id="fz-ct">0 Fahrzeuge</span></div>
    <div id="fz-list"></div>
  </div>

  <!-- ── TAB: BOARD ── -->
  <div class="panel" id="p-board">
    <div class="sec-head">
      <span class="sec-title">Planungsboard</span>
      <span class="sec-ct" style="font-size:11px">Drag &amp; Drop zum Sortieren</span>
    </div>
    <div class="board" id="board"></div>
  </div>

</div>

<div class="toast" id="toast"><span class="toast-dot"></span><span id="toast-msg"></span></div>

<script>
let resData  = JSON.parse(localStorage.getItem('rp-res')   || '[]');
let fzData   = JSON.parse(localStorage.getItem('rp-fz')    || '[]');
let boardOrd = JSON.parse(localStorage.getItem('rp-bord')  || '[]');
let fpc = 0;

function save() {
  localStorage.setItem('rp-res',  JSON.stringify(resData));
  localStorage.setItem('rp-fz',   JSON.stringify(fzData));
  localStorage.setItem('rp-bord', JSON.stringify(boardOrd));
}

// TABS
function sw(id, btn) {
  document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  document.getElementById('p-' + id).classList.add('active');
  btn.classList.add('active');
  if (id === 'board') renderBoard();
}

// TOAST
function toast(m) {
  const t = document.getElementById('toast');
  document.getElementById('toast-msg').textContent = m;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2500);
}

// ESC
function esc(s) {
  return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
}
function now() {
  return new Date().toLocaleString('de-DE',{day:'2-digit',month:'2-digit',year:'numeric',hour:'2-digit',minute:'2-digit'});
}

// ══ LAGERBESTAND ══
function saveLager() {
  const name = document.getElementById('lb-name').value.trim();
  const qty  = document.getElementById('lb-qty').value.trim();
  const unit = document.getElementById('lb-unit').value.trim();
  if (!name) { toast('Bitte Ressourcenname eintragen.'); return; }
  // prevent duplicates by name (case-insensitive)
  if (resData.find(e => e.name.toLowerCase() === name.toLowerCase())) {
    toast('Diese Ressource existiert bereits – bitte direkt bearbeiten.'); return;
  }
  resData.push({ id: Date.now(), name, qty: qty||'0', unit, date: now() });
  resData.sort((a,b) => a.name.localeCompare(b.name, 'de'));
  save(); renderRes();
  document.getElementById('lb-name').value='';
  document.getElementById('lb-qty').value='';
  document.getElementById('lb-unit').value='';
  toast('Ressource hinzugefügt ✓');
}

function startEdit(id) {
  // close any other open edits first
  document.querySelectorAll('.lager-edit-row').forEach(r => {
    const eid = parseInt(r.dataset.editFor);
    cancelEdit(eid, false);
  });
  const e = resData.find(x => x.id === id);
  if (!e) return;
  const viewRow = document.getElementById('lr-'+id);
  if (!viewRow) return;
  const editRow = document.createElement('tr');
  editRow.className = 'lager-edit-row';
  editRow.dataset.editFor = id;
  editRow.id = 'le-'+id;
  editRow.innerHTML = `
    <td colspan="5">
      <div class="lager-edit-grid">
        <div class="field"><label>Name</label><input type="text" id="e-name-${id}" value="${esc(e.name)}"/></div>
        <div class="field"><label>Menge</label><input type="number" id="e-qty-${id}" value="${esc(e.qty)}" min="0" step="any"/></div>
        <div class="field"><label>Einheit</label><input type="text" id="e-unit-${id}" value="${esc(e.unit)}"/></div>
        <div style="display:flex;gap:6px;margin-top:auto">
          <button class="btn-save-inline" onclick="applyEdit(${id})">Speichern</button>
          <button class="btn-cancel-inline" onclick="cancelEdit(${id}, true)">Abbrechen</button>
        </div>
      </div>
    </td>`;
  viewRow.after(editRow);
  viewRow.style.opacity = '0.4';
  document.getElementById('e-name-'+id).focus();
}

function applyEdit(id) {
  const e = resData.find(x => x.id === id);
  if (!e) return;
  const newName = document.getElementById('e-name-'+id)?.value.trim();
  const newQty  = document.getElementById('e-qty-'+id)?.value.trim();
  const newUnit = document.getElementById('e-unit-'+id)?.value.trim();
  if (!newName) { toast('Name darf nicht leer sein.'); return; }
  e.name = newName;
  e.qty  = newQty || '0';
  e.unit = newUnit;
  e.date = now();
  resData.sort((a,b) => a.name.localeCompare(b.name, 'de'));
  save(); renderRes();
  toast('Bestand aktualisiert ✓');
}

function cancelEdit(id, doRender) {
  const editRow = document.getElementById('le-'+id);
  if (editRow) editRow.remove();
  const viewRow = document.getElementById('lr-'+id);
  if (viewRow) viewRow.style.opacity = '1';
  if (doRender) renderRes();
}

function delRes(id) {
  if (!confirm('Ressource löschen?')) return;
  resData = resData.filter(e => e.id !== id);
  save(); renderRes();
}

function renderRes() {
  const l = document.getElementById('res-list');
  const n = resData.length;
  document.getElementById('res-ct').textContent = n + (n===1?' Eintrag':' Einträge');
  document.getElementById('b-res').textContent = n;
  if (!n) {
    l.innerHTML = '<div class="empty"><span class="empty-icon">🗃</span>Noch keine Ressourcen im Lager</div>';
    return;
  }
  l.innerHTML = `
    <div class="card" style="padding:0;overflow:hidden">
      <table class="lager-table">
        <thead>
          <tr>
            <th style="width:40%">Ressource</th>
            <th>Menge</th>
            <th>Einheit</th>
            <th>Geändert</th>
            <th></th>
          </tr>
        </thead>
        <tbody id="lager-tbody">
          ${resData.map(e=>`
            <tr class="lager-row" id="lr-${e.id}">
              <td><div class="lager-cell name">${esc(e.name)}</div></td>
              <td><div class="lager-cell"><span class="qty-badge">${esc(e.qty)}</span></div></td>
              <td><div class="lager-cell muted">${esc(e.unit)}</div></td>
              <td><div class="lager-cell muted">${e.date}</div></td>
              <td><div class="lager-cell actions">
                <button class="btn-edit" onclick="startEdit(${e.id})" title="Bearbeiten">✏️</button>
                <button class="btn-icon" onclick="delRes(${e.id})" title="Löschen" style="width:30px;height:30px;font-size:13px">🗑</button>
              </div></td>
            </tr>`).join('')}
        </tbody>
      </table>
    </div>`;
}

function resetResForm() {
  document.getElementById('lb-name').value='';
  document.getElementById('lb-qty').value='';
  document.getElementById('lb-unit').value='';
}

// ══ FAHRZEUGE ══
function rmEl(id) { const el=document.getElementById(id); if(el) el.remove(); }
function addFzPart() {
  const pid = 'fp'+fpc++;
  const wrap = document.getElementById('fz-parts');
  const d = document.createElement('div');
  d.className='part-box'; d.id=pid;
  d.innerHTML=`
    <div class="part-grid" style="margin-bottom:10px">
      <div class="field"><label>Teilname</label><input type="text" class="pn" placeholder="z.B. Bremsscheibe, Ölfilter …"/></div>
      <div class="field"><label>Menge</label><input type="number" class="pq" placeholder="1" min="1"/></div>
      <button class="btn-icon" onclick="rmEl('${pid}')" style="margin-top:auto" title="Entfernen">×</button>
    </div>
    <p class="part-box-label">Ressourcen für dieses Teil</p>
    <div id="${pid}-pr"></div>
    <button class="btn-dashed" style="font-size:11px;padding:6px;margin-top:6px" onclick="addPartRes('${pid}')">+ Ressource</button>`;
  wrap.appendChild(d);
  addPartRes(pid);
}

function addPartRes(pid) {
  const wrap = document.getElementById(pid+'-pr');
  const d = document.createElement('div');
  d.style.cssText='display:grid;grid-template-columns:1fr 110px 34px;gap:8px;align-items:end;margin-bottom:7px';
  const rid='pr'+Date.now()+Math.random().toString(36).slice(2);
  d.id=rid;
  d.innerHTML=`
    <div class="field"><label>Ressource</label><input type="text" class="prn" placeholder="z.B. Arbeitszeit, Material …"/></div>
    <div class="field"><label>Menge + Einheit</label><input type="text" class="pru" placeholder="z.B. 2h, 500ml …"/></div>
    <button class="btn-icon" onclick="rmEl('${rid}')" style="margin-top:auto" title="Entfernen">×</button>`;
  wrap.appendChild(d);
}

function saveFz() {
  const name = document.getElementById('fz-name').value.trim();
  if (!name) { toast('Bitte Fahrzeugname eintragen.'); return; }
  const typ = document.getElementById('fz-typ').value.trim();
  const parts=[];
  document.querySelectorAll('#fz-parts .part-box').forEach(pEl=>{
    const pname=pEl.querySelector('.pn')?.value.trim()||'';
    const qty=pEl.querySelector('.pq')?.value.trim()||'';
    if (!pname) return;
    const res=[];
    pEl.querySelectorAll('[id$="-pr"] > div').forEach(r=>{
      const rn=r.querySelector('.prn')?.value.trim()||'';
      const ru=r.querySelector('.pru')?.value.trim()||'';
      if(rn) res.push({rn,ru});
    });
    parts.push({pname,qty,res});
  });
  if (!parts.length) { toast('Mindestens ein Teil eintragen.'); return; }
  const entry={id:Date.now(), name, typ, parts, date:now()};
  fzData.unshift(entry);
  boardOrd.unshift(entry.id);
  save(); renderFz(); resetFzForm();
  toast('Fahrzeug gespeichert ✓');
}

function delFz(id) {
  if (!confirm('Fahrzeug löschen?')) return;
  fzData=fzData.filter(e=>e.id!==id);
  boardOrd=boardOrd.filter(i=>i!==id);
  save(); renderFz();
}

function renderFz() {
  const l=document.getElementById('fz-list');
  const n=fzData.length;
  document.getElementById('fz-ct').textContent=n+(n===1?' Fahrzeug':' Fahrzeuge');
  document.getElementById('b-fz').textContent=n;
  if(!n){l.innerHTML='<div class="empty"><span class="empty-icon">🚘</span>Noch keine Fahrzeuge</div>';return;}
  l.innerHTML=fzData.map(e=>`
    <div class="entry-item">
      <div class="entry-head">
        <div class="entry-name">${esc(e.name)}${e.typ?` <span style="font-size:11px;color:var(--text3);font-weight:400;font-family:'DM Sans'">${esc(e.typ)}</span>`:''}</div>
        <div style="display:flex;align-items:center;gap:10px">
          <span class="entry-date">${e.date}</span>
          <button class="btn-del" onclick="delFz(${e.id})">🗑</button>
        </div>
      </div>
      <div class="pills">
        ${e.parts.map(p=>`
          <span class="pill">
            <strong>${esc(p.pname)}</strong>
            ${p.qty?`<span>× ${esc(p.qty)}</span>`:''}
            ${p.res.map(r=>`<span class="unit">[${esc(r.rn)}${r.ru?' '+esc(r.ru):''}]</span>`).join('')}
          </span>`).join('')}
      </div>
    </div>`).join('');
}

function resetFzForm() {
  document.getElementById('fz-name').value='';
  document.getElementById('fz-typ').value='';
  document.getElementById('fz-parts').innerHTML='';
  fpc=0; addFzPart();
}

// ══ BOARD ══
let dragSrc=null;

function renderBoard() {
  const board=document.getElementById('board');
  if(!fzData.length){
    board.innerHTML='<div style="grid-column:1/-1" class="empty"><span class="empty-icon">🗂</span>Füge zuerst Fahrzeuge im Tab "Fahrzeuge" hinzu.</div>';
    return;
  }
  const sorted=[...fzData].sort((a,b)=>{
    const ai=boardOrd.indexOf(a.id), bi=boardOrd.indexOf(b.id);
    return (ai===-1?9999:ai)-(bi===-1?9999:bi);
  });
  board.innerHTML=sorted.map(e=>`
    <div class="bc" draggable="true" data-id="${e.id}"
      ondragstart="dStart(event,${e.id})"
      ondragover="dOver(event)"
      ondragleave="dLeave(event)"
      ondrop="dDrop(event,${e.id})"
      ondragend="dEnd()">
      <div class="bc-header">
        <div>
          <div class="bc-typ">${e.typ?esc(e.typ):'Fahrzeug'}</div>
          <div class="bc-name">${esc(e.name)}</div>
        </div>
        <span class="drag-h" title="Ziehen zum Sortieren">⠿</span>
      </div>
      ${e.parts.map(p=>`
        <div>
          <div class="bc-part-label">Teil</div>
          <div class="bc-part">
            <span class="bc-part-name">${esc(p.pname)}</span>
            ${p.qty?`<span class="bc-part-qty">× ${esc(p.qty)}</span>`:''}
          </div>
          ${p.res.length?`<div class="bc-res-chips">${p.res.map(r=>`<span class="bc-chip">${esc(r.rn)}${r.ru?' · '+esc(r.ru):''}</span>`).join('')}</div>`:''}
        </div>`).join('')}
    </div>`).join('');
}

function dStart(e,id){ dragSrc=id; e.currentTarget.classList.add('dragging'); e.dataTransfer.effectAllowed='move'; }
function dOver(e){ e.preventDefault(); e.dataTransfer.dropEffect='move'; e.currentTarget.classList.add('drag-over'); }
function dLeave(e){ e.currentTarget.classList.remove('drag-over'); }
function dDrop(e,tid){
  e.preventDefault();
  e.currentTarget.classList.remove('drag-over');
  if(dragSrc===tid) return;
  const sorted=[...fzData].sort((a,b)=>{
    const ai=boardOrd.indexOf(a.id),bi=boardOrd.indexOf(b.id);
    return (ai===-1?9999:ai)-(bi===-1?9999:bi);
  });
  const ids=sorted.map(x=>x.id);
  const si=ids.indexOf(dragSrc), ti=ids.indexOf(tid);
  if(si===-1||ti===-1) return;
  ids.splice(si,1); ids.splice(ti,0,dragSrc);
  boardOrd=ids; save(); renderBoard();
}
function dEnd(){ document.querySelectorAll('.bc').forEach(c=>c.classList.remove('dragging','drag-over')); }

// ══ INIT ══
renderRes();
renderFz();
addFzPart();
</script>
</body>
</html>
