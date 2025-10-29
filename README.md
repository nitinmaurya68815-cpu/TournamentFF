# TournamentFF
free fire 
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>FF Tournament — Single File</title>
<style>
  /* --- NEON THEME CSS (compact & responsive) --- */
  :root{
    --bg:#040405;
    --card:#0f0f14;
    --accent:#00ffff; /* #0ff neon */
    --accent2:#6b6bff;
    --muted:#bfc3d6;
    --success:#7ef07e;
  }
  *{box-sizing:border-box}
  body{margin:0;font-family:Inter,system-ui,-apple-system,"Segoe UI",Roboto,"Helvetica Neue";background:linear-gradient(180deg,#020203 0%, #07070a 50%);color:#fff;min-height:100vh}
  header{display:flex;align-items:center;justify-content:space-between;padding:12px 18px;background:rgba(0,0,0,0.25);backdrop-filter:blur(6px);border-bottom:1px solid rgba(255,255,255,0.03)}
  .brand{display:flex;gap:12px;align-items:center}
  .logo{width:44px;height:44px;border-radius:8px;background:linear-gradient(135deg,var(--accent),var(--accent2));display:flex;align-items:center;justify-content:center;font-weight:700;color:#000}
  nav a{color:var(--muted);text-decoration:none;margin-left:14px;font-weight:600}
  nav a.active{color:var(--accent);text-shadow:0 0 8px rgba(0,255,255,0.15)}
  main{padding:18px;max-width:1100px;margin:18px auto}
  .grid{display:grid;grid-template-columns:1fr 360px;gap:18px}
  @media(max-width:900px){.grid{grid-template-columns:1fr}nav{display:none}}
  /* hero */
  .hero{background:linear-gradient(90deg,rgba(0,255,255,0.08),rgba(107,107,255,0.06));padding:28px;border-radius:12px;border:1px solid rgba(0,255,255,0.06)}
  .hero h1{margin:0 0 6px;font-size:28px;color:var(--accent)}
  .hero p{margin:0;color:var(--muted)}
  .btn{background:var(--accent);color:#000;padding:10px 14px;border-radius:10px;border:none;font-weight:700;cursor:pointer;margin-top:12px}
  .btn.outline{background:transparent;color:var(--accent);border:1px solid rgba(0,255,255,0.12)}
  /* cards & forms */
  .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:14px;border-radius:10px;border:1px solid rgba(255,255,255,0.03)}
  .small{font-size:13px;color:var(--muted)}
  input,select,textarea{width:100%;padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:#fff;margin-top:8px}
  label{font-weight:600;font-size:13px;color:var(--muted)}
  .form-row{margin-bottom:10px}
  ul{padding-left:16px}
  .t-list{list-style:none;padding:0;margin:0}
  .t-item{display:flex;justify-content:space-between;align-items:center;padding:10px;border-radius:8px;margin-bottom:8px;background:linear-gradient(90deg, rgba(255,255,255,0.01), rgba(255,255,255,0.00));border:1px solid rgba(255,255,255,0.02)}
  .muted{color:var(--muted);font-size:13px}
  .chip{padding:6px 10px;border-radius:999px;font-weight:700}
  .tag-open{background:rgba(0,255,255,0.08);color:var(--accent)}
  .tag-closed{background:rgba(255,255,255,0.03);color:var(--muted)}
  .center{display:flex;align-items:center;gap:8px}
  .right{display:flex;gap:8px}
  .small-btn{padding:6px 8px;border-radius:8px;border:none;cursor:pointer;font-weight:700}
  .danger{background:rgba(255,80,80,0.08);color:#ffb3b3}
  .success{background:rgba(126,240,126,0.08);color:var(--success)}
  footer{padding:14px;text-align:center;color:var(--muted);font-size:13px;margin-top:18px}
  /* login modal area */
  .panel{position:sticky;top:18px}
  .hidden{display:none}
  .hr{height:1px;background:rgba(255,255,255,0.02);margin:12px 0;border-radius:2px}
  .note{font-size:12px;color:var(--muted);margin-top:8px}
  /* responsive tweaks */
  @media(max-width:420px){header{padding:10px} .brand span{display:none} .logo{width:40px;height:40px}}
</style>
</head>
<body>
<header>
  <div class="brand">
    <div class="logo">FF</div>
    <div><span style="font-weight:800;color:var(--accent)">FF Tournament</span><div class="small">Solo / Squad • Neon Battles</div></div>
  </div>
  <nav>
    <a href="#" data-view="home" class="active">Home</a>
    <a href="#" data-view="play">Play</a>
    <a href="#" data-view="admin">Admin</a>
  </nav>
</header>

<main>
  <div class="grid">
    <section id="content">
      <!-- HOME -->
      <div id="view-home" class="view">
        <div class="hero card">
          <h1>Join the Ultimate FF Neon Battle!</h1>
          <p>Register your squad, compete in tournaments, and climb the leaderboard. Fast, fair, neon.</p>
          <button class="btn" onclick="navigateTo('play')">Register / Login</button>
        </div>

        <div style="height:18px"></div>

        <div class="card">
          <h3 style="margin:0 0 6px;color:var(--accent)">Upcoming Tournaments</h3>
          <div id="upcoming-list" class="small muted">Loading...</div>
        </div>

        <div style="height:12px"></div>

        <div class="card">
          <h3 style="margin:0 0 6px;color:var(--accent)">Leaderboard</h3>
          <ol id="leaderboard" class="small muted" style="margin:0;padding-left:16px">Loading...</ol>
        </div>
      </div>

      <!-- PLAY (Signup / Login / Register for tournament) -->
      <div id="view-play" class="view hidden">
        <div class="card">
          <h2 style="margin-top:0;color:var(--accent)">Player Area</h2>

          <!-- Signup -->
          <div id="signup-area">
            <h4 style="margin-bottom:6px">Create Account</h4>
            <div class="form-row">
              <label>Username</label>
              <input id="su-username" placeholder="username (unique)" />
            </div>
            <div class="form-row">
              <label>Name</label>
              <input id="su-name" placeholder="Your display name" />
            </div>
            <div class="form-row">
              <label>Password</label>
              <input id="su-pass" placeholder="password" type="password" />
            </div>
            <button class="btn" onclick="signup()">Create Account</button>
            <div class="hr"></div>
          </div>

          <!-- Login -->
          <div id="login-area">
            <h4 style="margin-bottom:6px">Login</h4>
            <div class="form-row">
              <label>Username</label>
              <input id="li-username" placeholder="username" />
            </div>
            <div class="form-row">
              <label>Password</label>
              <input id="li-pass" placeholder="password" type="password" />
            </div>
            <button class="btn outline" onclick="loginPlayer()">Login</button>
            <div class="note">Admin ke liye admin/login use karo (default admin: <code>admin</code> / pass: <code>admin123</code>)</div>
            <div class="hr"></div>
          </div>

          <!-- Player dashboard when logged-in -->
          <div id="player-dashboard" class="hidden">
            <div class="center" style="justify-content:space-between">
              <div>
                <div style="font-weight:800" id="player-welcome"></div>
                <div class="small muted" id="player-username"></div>
              </div>
              <div class="right">
                <button class="small-btn outline" onclick="logout()">Logout</button>
              </div>
            </div>

            <div style="height:12px"></div>
            <div>
              <h4>Available Tournaments</h4>
              <ul id="player-tournaments" class="t-list small muted">Loading...</ul>
            </div>
            <div style="height:10px"></div>
            <div>
              <h4>Your Registrations</h4>
              <ul id="my-registrations" class="t-list small muted">None yet</ul>
            </div>
          </div>
        </div>
      </div>

      <!-- ADMIN (login + dashboard) -->
      <div id="view-admin" class="view hidden">
        <div class="card" id="admin-login-card">
          <h2 style="margin-top:0;color:var(--accent)">Admin Login</h2>
          <div class="form-row">
            <label>Admin Username</label>
            <input id="ad-user" placeholder="admin" />
          </div>
          <div class="form-row">
            <label>Password</label>
            <input id="ad-pass" type="password" placeholder="password" />
          </div>
          <button class="btn" onclick="adminLogin()">Login as Admin</button>
          <div class="note">Default admin: <b>admin</b> / <b>admin123</b>. After login, you can add/edit tournaments.</div>
        </div>

        <div id="admin-panel" class="card hidden">
          <div style="display:flex;justify-content:space-between;align-items:center">
            <div>
              <h2 style="margin:0;color:var(--accent)">Admin Dashboard</h2>
              <div class="small muted">Manage tournaments & view registrations</div>
            </div>
            <div>
              <button class="btn outline" onclick="adminLogout()">Logout</button>
            </div>
          </div>

          <div class="hr"></div>

          <!-- Add tournament -->
          <div>
            <h4>Add Tournament</h4>
            <div class="form-row">
              <label>Title</label>
              <input id="t-title" placeholder="Tournament name (e.g. Neon Clash #1)" />
            </div>
            <div class="form-row">
              <label>Date</label>
              <input id="t-date" type="date" />
            </div>
            <div class="form-row">
              <label>Fee (₹)</label>
              <input id="t-fee" type="number" placeholder="0" />
            </div>
            <div class="form-row">
              <label>Slots</label>
              <input id="t-slots" type="number" placeholder="e.g. 50" />
            </div>
            <div class="form-row">
              <label>Description</label>
              <textarea id="t-desc" rows="2" placeholder="Short info"></textarea>
            </div>
            <button class="btn" onclick="addTournamentAdmin()">Add Tournament</button>
          </div>

          <div class="hr"></div>

          <div>
            <h4>Existing Tournaments</h4>
            <ul id="admin-t-list" class="t-list small muted">No tournaments</ul>
          </div>

          <div class="hr"></div>

          <div>
            <h4>All Registrations</h4>
            <div id="all-registrations" class="small muted">No registrations yet</div>
          </div>
        </div>
      </div>
    </section>

    <!-- RIGHT PANEL -->
    <aside class="panel">
      <div class="card">
        <h3 style="margin-top:0;color:var(--accent)">Quick Info</h3>
        <div class="small muted">This single-file demo stores data in your browser (localStorage). Use "Export" and "Import" to backup.</div>
        <div style="height:10px"></div>
        <div class="hr"></div>
        <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:10px">
          <button class="btn small-btn" onclick="exportData()">Export</button>
          <button class="btn outline small-btn" onclick="importData()">Import</button>
          <button class="small-btn danger" onclick="resetAll()">Reset All</button>
        </div>
        <div class="hr"></div>
        <div style="margin-top:8px">
          <div class="small muted">Site tips</div>
          <ul class="small muted">
            <li>Admin default: <code>admin/admin123</code></li>
            <li>Player usernames must be unique</li>
            <li>Data persists on same browser until you reset</li>
          </ul>
        </div>
      </div>

      <div style="height:12px"></div>

      <div class="card">
        <h4 style="margin:0 0 6px;color:var(--accent)">Status</h4>
        <div class="small muted" id="status">Initializing...</div>
      </div>
    </aside>
  </div>
</main>

<footer>© <span id="yr"></span> FF Tournament — Single file demo • Save as <code>index.html</code> and open in browser</footer>

<script>
/* ---------------------------
  Single-file app logic
  - Data stored in localStorage under key: ff_tournaments_app
  - Structure:
    { users: {username:{name,pass,score,registrations:[]}}, tournaments: [{id,title,date,fee,slots,desc,registrations:[]}], settings:{} }
----------------------------*/
const LS_KEY = 'ff_tournaments_app';
const defaultData = () => ({
  users: {
    // example admin is not stored as regular user, separate auth
    'player1': { name: 'AcePlayer', pass: 'pass1', score: 120, registrations: [] }
  },
  tournaments: [
    { id: genId(), title: 'Neon Clash #1', date: futureDate(5), fee: 50, slots: 50, desc: 'Solo squads. Quick matches', registrations: []},
    { id: genId(), title: 'Night Raid #2', date: futureDate(12), fee: 100, slots: 80, desc: 'Squad battles', registrations: []}
  ],
  settings: { createdAt: new Date().toISOString() }
});

// Admin credentials (default)
const ADMIN_CRED = { user: 'admin', pass: 'admin123' };

/* ------------------ Helpers ------------------ */
function readData(){ try { const raw = localStorage.getItem(LS_KEY); return raw ? JSON.parse(raw) : defaultData(); } catch(e){ console.error(e); return defaultData(); } }
function writeData(d){ localStorage.setItem(LS_KEY, JSON.stringify(d)); refreshAll(); }
function genId(){ return 'id'+Math.random().toString(36).slice(2,9); }
function futureDate(days){ const d=new Date(); d.setDate(d.getDate()+days); return d.toISOString().slice(0,10); }
function el(q){ return document.querySelector(q); }
function els(q){ return Array.from(document.querySelectorAll(q)); }

/* ------------------ Navigation ------------------ */
function navigateTo(view){
  els('.view').forEach(v=>v.classList.add('hidden'));
  el('#view-'+view).classList.remove('hidden');
  els('nav a').forEach(a=>a.classList.remove('active'));
  const navA = Array.from(document.querySelectorAll('nav a')).find(a=>a.dataset.view===view);
  if(navA) navA.classList.add('active');
}

/* ------------------ Player flows ------------------ */
function signup(){
  const u = el('#su-username').value.trim();
  const name = el('#su-name').value.trim();
  const pass = el('#su-pass').value.trim();
  if(!u || !pass || !name){ alert('Sab fields bhar do.'); return; }
  const data = readData();
  if(data.users[u]){ alert('Username already taken.'); return; }
  data.users[u] = { name, pass, score: 0, registrations: [] };
  writeData(data);
  el('#su-username').value=''; el('#su-name').value=''; el('#su-pass').value='';
  alert('Account created! Login now.');
  navigateTo('play');
  showLoginArea();
}

function loginPlayer(){
  const u = el('#li-username').value.trim();
  const p = el('#li-pass').value.trim();
  if(!u || !p){ alert('Enter credentials'); return; }
  // admin shortcut (admin panel separate) - treat admin as admin only
  if(u === ADMIN_CRED.user && p === ADMIN_CRED.pass){
    alert('Use Admin login on Admin tab.');
    return;
  }
  const data = readData();
  const user = data.users[u];
  if(!user || user.pass !== p){ alert('Invalid username/password'); return; }
  // set session
  sessionStorage.setItem('ff_user', u);
  el('#li-username').value=''; el('#li-pass').value='';
  showPlayerDashboard();
}

function logout(){
  sessionStorage.removeItem('ff_user');
  showLoginArea();
}

/* ------------------ Admin flows ------------------ */
function adminLogin(){
  const u = el('#ad-user').value.trim();
  const p = el('#ad-pass').value.trim();
  if(u===ADMIN_CRED.user && p===ADMIN_CRED.pass){
    sessionStorage.setItem('ff_admin', '1');
    el('#ad-user').value=''; el('#ad-pass').value='';
    showAdminPanel();
  } else alert('Invalid admin credentials');
}
function adminLogout(){ sessionStorage.removeItem('ff_admin'); showAdminLogin(); }

/* ------------------ Tournament management ------------------ */
function addTournamentAdmin(){
  const title = el('#t-title').value.trim();
  const date = el('#t-date').value;
  const fee = parseInt(el('#t-fee').value||0,10);
  const slots = parseInt(el('#t-slots').value||0,10);
  const desc = el('#t-desc').value.trim();
  if(!title || !date || !slots){ alert('Title, date, slots required'); return; }
  const data = readData();
  data.tournaments.push({ id: genId(), title, date, fee, slots, desc, registrations: [] });
  writeData(data);
  // clear form
  el('#t-title').value=''; el('#t-date').value=''; el('#t-fee').value=''; el('#t-slots').value=''; el('#t-desc').value='';
  showAdminPanel();
}

function deleteTournament(id){
  if(!confirm('Delete this tournament?')) return;
  const data = readData();
  data.tournaments = data.tournaments.filter(t=>t.id!==id);
  // remove registrations from users
  Object.values(data.users).forEach(u=>{
    u.registrations = (u.registrations||[]).filter(rid=>rid!==id);
  });
  writeData(data);
}

/* ------------------ Player register for tournament ------------------ */
function registerForTournament(tid){
  const cur = sessionStorage.getItem('ff_user');
  if(!cur){ alert('Login first to register'); navigateTo('play'); return; }
  const data = readData();
  const t = data.tournaments.find(x=>x.id===tid);
  if(!t){ alert('Tournament not found'); return; }
  if(t.registrations.length >= t.slots){ alert('Slots full'); return; }
  if(t.registrations.includes(cur)){ alert('You already registered'); return; }
  t.registrations.push(cur);
  data.users[cur].registrations = data.users[cur].registrations || [];
  data.users[cur].registrations.push(tid);
  writeData(data);
  alert('Registered successfully!');
  showPlayerDashboard();
}

/* ------------------ UI Renderers ------------------ */
function renderUpcoming(){
  const data = readData();
  const now = new Date().toISOString().slice(0,10);
  const upcoming = data.tournaments
    .filter(t=>t.date >= now)
    .sort((a,b)=>a.date.localeCompare(b.date));
  if(upcoming.length===0){ el('#upcoming-list').innerText='No upcoming tournaments'; return; }
  el('#upcoming-list').innerHTML = '<ul style="margin:0;padding-left:16px" class="small muted">' +
    upcoming.map(t=>`<li style="margin-bottom:8px"><strong>${t.title}</strong> — <span class="muted">${t.date}</span> • <span class="chip tag-open">${t.slots - t.registrations.length} slots</span></li>`).join('') + '</ul>';
}

function renderLeaderboard(){
  const data = readData();
  const users = Object.entries(data.users).sort((a,b)=> (b[1].score||0) - (a[1].score||0)).slice(0,10);
  if(users.length===0){ el('#leaderboard').innerText='No players yet'; return; }
  el('#leaderboard').innerHTML = users.map(([u,info],i)=>`<li style="margin-bottom:6px"><strong>${info.name}</strong> <span class="muted">(@${u})</span> — ${info.score} pts</li>`).join('');
}

function renderAdminTList(){
  const data = readData();
  if(data.tournaments.length===0){ el('#admin-t-list').innerText='No tournaments'; return; }
  el('#admin-t-list').innerHTML = data.tournaments.map(t=>{
    const status = (t.date >= new Date().toISOString().slice(0,10)) ? `<span class="chip tag-open">${t.slots - t.registrations.length} slots</span>` : `<span class="chip tag-closed">closed</span>`;
    return `<li class="t-item">
      <div style="flex:1;text-align:left">
        <div style="font-weight:800">${t.title}</div>
        <div class="small muted">${t.date} • ₹${t.fee} • ${t.desc}</div>
      </div>
      <div style="margin-left:10px;text-align:right">
        ${status}
        <div style="height:8px"></div>
        <button class="small-btn success" onclick="viewRegistrations('${t.id}')">View</button>
        <button class="small-btn danger" onclick="deleteTournament('${t.id}')">Delete</button>
      </div>
    </li>`;
  }).join('');
}

function viewRegistrations(tid){
  const data = readData();
  const t = data.tournaments.find(x=>x.id===tid);
  if(!t) return alert('Not found');
  if(t.registrations.length===0) return alert('No registrations yet');
  const names = t.registrations.map(u=> (data.users[u] ? `${data.users[u].name} (@${u})` : u) );
  alert(`Registrations for ${t.title}:\n\n` + names.join('\n'));
}

function renderPlayerTournaments(){
  const data = readData();
  const now = new Date().toISOString().slice(0,10);
  const list = data.tournaments
    .filter(t=>t.date >= now)
    .sort((a,b)=>a.date.localeCompare(b.date))<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>FF Tournament — Single File</title>
<style>
  /* --- NEON THEME CSS (compact & responsive) --- */
  :root{
    --bg:#040405;
    --card:#0f0f14;
    --accent:#00ffff; /* #0ff neon */
    --accent2:#6b6bff;
    --muted:#bfc3d6;
    --success:#7ef07e;
  }
  *{box-sizing:border-box}
  body{margin:0;font-family:Inter,system-ui,-apple-system,"Segoe UI",Roboto,"Helvetica Neue";background:linear-gradient(180deg,#020203 0%, #07070a 50%);color:#fff;min-height:100vh}
  header{display:flex;align-items:center;justify-content:space-between;padding:12px 18px;background:rgba(0,0,0,0.25);backdrop-filter:blur(6px);border-bottom:1px solid rgba(255,255,255,0.03)}
  .brand{display:flex;gap:12px;align-items:center}
  .logo{width:44px;height:44px;border-radius:8px;background:linear-gradient(135deg,var(--accent),var(--accent2));display:flex;align-items:center;justify-content:center;font-weight:700;color:#000}
  nav a{color:var(--muted);text-decoration:none;margin-left:14px;font-weight:600}
  nav a.active{color:var(--accent);text-shadow:0 0 8px rgba(0,255,255,0.15)}
  main{padding:18px;max-width:1100px;margin:18px auto}
  .grid{display:grid;grid-template-columns:1fr 360px;gap:18px}
  @media(max-width:900px){.grid{grid-template-columns:1fr}nav{display:none}}
  /* hero */
  .hero{background:linear-gradient(90deg,rgba(0,255,255,0.08),rgba(107,107,255,0.06));padding:28px;border-radius:12px;border:1px solid rgba(0,255,255,0.06)}
  .hero h1{margin:0 0 6px;font-size:28px;color:var(--accent)}
  .hero p{margin:0;color:var(--muted)}
  .btn{background:var(--accent);color:#000;padding:10px 14px;border-radius:10px;border:none;font-weight:700;cursor:pointer;margin-top:12px}
  .btn.outline{background:transparent;color:var(--accent);border:1px solid rgba(0,255,255,0.12)}
  /* cards & forms */
  .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:14px;border-radius:10px;border:1px solid rgba(255,255,255,0.03)}
  .small{font-size:13px;color:var(--muted)}
  input,select,textarea{width:100%;padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:#fff;margin-top:8px}
  label{font-weight:600;font-size:13px;color:var(--muted)}
  .form-row{margin-bottom:10px}
  ul{padding-left:16px}
  .t-list{list-style:none;padding:0;margin:0}
  .t-item{display:flex;justify-content:space-between;align-items:center;padding:10px;border-radius:8px;margin-bottom:8px;background:linear-gradient(90deg, rgba(255,255,255,0.01), rgba(255,255,255,0.00));border:1px solid rgba(255,255,255,0.02)}
  .muted{color:var(--muted);font-size:13px}
  .chip{padding:6px 10px;border-radius:999px;font-weight:700}
  .tag-open{background:rgba(0,255,255,0.08);color:var(--accent)}
  .tag-closed{background:rgba(255,255,255,0.03);color:var(--muted)}
  .center{display:flex;align-items:center;gap:8px}
  .right{display:flex;gap:8px}
  .small-btn{padding:6px 8px;border-radius:8px;border:none;cursor:pointer;font-weight:700}
  .danger{background:rgba(255,80,80,0.08);color:#ffb3b3}
  .success{background:rgba(126,240,126,0.08);color:var(--success)}
  footer{padding:14px;text-align:center;color:var(--muted);font-size:13px;margin-top:18px}
  /* login modal area */
  .panel{position:sticky;top:18px}
  .hidden{display:none}
  .hr{height:1px;background:rgba(255,255,255,0.02);margin:12px 0;border-radius:2px}
  .note{font-size:12px;color:var(--muted);margin-top:8px}
  /* responsive tweaks */
  @media(max-width:420px){header{padding:10px} .brand span{display:none} .logo{width:40px;height:40px}}
</style>
</head>
<body>
<header>
  <div class="brand">
    <div class="logo">FF</div>
    <div><span style="font-weight:800;color:var(--accent)">FF Tournament</span><div class="small">Solo / Squad • Neon Battles</div></div>
  </div>
  <nav>
    <a href="#" data-view="home" class="active">Home</a>
    <a href="#" data-view="play">Play</a>
    <a href="#" data-view="admin">Admin</a>
  </nav>
</header>

<main>
  <div class="grid">
    <section id="content">
      <!-- HOME -->
      <div id="view-home" class="view">
        <div class="hero card">
          <h1>Join the Ultimate FF Neon Battle!</h1>
          <p>Register your squad, compete in tournaments, and climb the leaderboard. Fast, fair, neon.</p>
          <button class="btn" onclick="navigateTo('play')">Register / Login</button>
        </div>

        <div style="height:18px"></div>

        <div class="card">
          <h3 style="margin:0 0 6px;color:var(--accent)">Upcoming Tournaments</h3>
          <div id="upcoming-list" class="small muted">Loading...</div>
        </div>

        <div style="height:12px"></div>

        <div class="card">
          <h3 style="margin:0 0 6px;color:var(--accent)">Leaderboard</h3>
          <ol id="leaderboard" class="small muted" style="margin:0;padding-left:16px">Loading...</ol>
        </div>
      </div>

      <!-- PLAY (Signup / Login / Register for tournament) -->
      <div id="view-play" class="view hidden">
        <div class="card">
          <h2 style="margin-top:0;color:var(--accent)">Player Area</h2>

          <!-- Signup -->
          <div id="signup-area">
            <h4 style="margin-bottom:6px">Create Account</h4>
            <div class="form-row">
              <label>Username</label>
              <input id="su-username" placeholder="username (unique)" />
            </div>
            <div class="form-row">
              <label>Name</label>
              <input id="su-name" placeholder="Your display name" />
            </div>
            <div class="form-row">
              <label>Password</label>
              <input id="su-pass" placeholder="password" type="password" />
            </div>
            <button class="btn" onclick="signup()">Create Account</button>
            <div class="hr"></div>
          </div>

          <!-- Login -->
          <div id="login-area">
            <h4 style="margin-bottom:6px">Login</h4>
            <div class="form-row">
              <label>Username</label>
              <input id="li-username" placeholder="username" />
            </div>
            <div class="form-row">
              <label>Password</label>
              <input id="li-pass" placeholder="password" type="password" />
            </div>
            <button class="btn outline" onclick="loginPlayer()">Login</button>
            <div class="note">Admin ke liye admin/login use karo (default admin: <code>admin</code> / pass: <code>admin123</code>)</div>
            <div class="hr"></div>
          </div>

          <!-- Player dashboard when logged-in -->
          <div id="player-dashboard" class="hidden">
            <div class="center" style="justify-content:space-between">
              <div>
                <div style="font-weight:800" id="player-welcome"></div>
                <div class="small muted" id="player-username"></div>
              </div>
              <div class="right">
                <button class="small-btn outline" onclick="logout()">Logout</button>
              </div>
            </div>

            <div style="height:12px"></div>
            <div>
              <h4>Available Tournaments</h4>
              <ul id="player-tournaments" class="t-list small muted">Loading...</ul>
            </div>
            <div style="height:10px"></div>
            <div>
              <h4>Your Registrations</h4>
              <ul id="my-registrations" class="t-list small muted">None yet</ul>
            </div>
          </div>
        </div>
      </div>

      <!-- ADMIN (login + dashboard) -->
      <div id="view-admin" class="view hidden">
        <div class="card" id="admin-login-card">
          <h2 style="margin-top:0;color:var(--accent)">Admin Login</h2>
          <div class="form-row">
            <label>Admin Username</label>
            <input id="ad-user" placeholder="admin" />
          </div>
          <div class="form-row">
            <label>Password</label>
            <input id="ad-pass" type="password" placeholder="password" />
          </div>
          <button class="btn" onclick="adminLogin()">Login as Admin</button>
          <div class="note">Default admin: <b>admin</b> / <b>admin123</b>. After login, you can add/edit tournaments.</div>
        </div>

        <div id="admin-panel" class="card hidden">
          <div style="display:flex;justify-content:space-between;align-items:center">
            <div>
              <h2 style="margin:0;color:var(--accent)">Admin Dashboard</h2>
              <div class="small muted">Manage tournaments & view registrations</div>
            </div>
            <div>
              <button class="btn outline" onclick="adminLogout()">Logout</button>
            </div>
          </div>

          <div class="hr"></div>

          <!-- Add tournament -->
          <div>
            <h4>Add Tournament</h4>
            <div class="form-row">
              <label>Title</label>
              <input id="t-title" placeholder="Tournament name (e.g. Neon Clash #1)" />
            </div>
            <div class="form-row">
              <label>Date</label>
              <input id="t-date" type="date" />
            </div>
            <div class="form-row">
              <label>Fee (₹)</label>
              <input id="t-fee" type="number" placeholder="0" />
            </div>
            <div class="form-row">
              <label>Slots</label>
              <input id="t-slots" type="number" placeholder="e.g. 50" />
            </div>
            <div class="form-row">
              <label>Description</label>
              <textarea id="t-desc" rows="2" placeholder="Short info"></textarea>
            </div>
            <button class="btn" onclick="addTournamentAdmin()">Add Tournament</button>
          </div>

          <div class="hr"></div>

          <div>
            <h4>Existing Tournaments</h4>
            <ul id="admin-t-list" class="t-list small muted">No tournaments</ul>
          </div>

          <div class="hr"></div>

          <div>
            <h4>All Registrations</h4>
            <div id="all-registrations" class="small muted">No registrations yet</div>
          </div>
        </div>
      </div>
    </section>

    <!-- RIGHT PANEL -->
    <aside class="panel">
      <div class="card">
        <h3 style="margin-top:0;color:var(--accent)">Quick Info</h3>
        <div class="small muted">This single-file demo stores data in your browser (localStorage). Use "Export" and "Import" to backup.</div>
        <div style="height:10px"></div>
        <div class="hr"></div>
        <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:10px">
          <button class="btn small-btn" onclick="exportData()">Export</button>
          <button class="btn outline small-btn" onclick="importData()">Import</button>
          <button class="small-btn danger" onclick="resetAll()">Reset All</button>
        </div>
        <div class="hr"></div>
        <div style="margin-top:8px">
          <div class="small muted">Site tips</div>
          <ul class="small muted">
            <li>Admin default: <code>admin/admin123</code></li>
            <li>Player usernames must be unique</li>
            <li>Data persists on same browser until you reset</li>
          </ul>
        </div>
      </div>

      <div style="height:12px"></div>

      <div class="card">
        <h4 style="margin:0 0 6px;color:var(--accent)">Status</h4>
        <div class="small muted" id="status">Initializing...</div>
      </div>
    </aside>
  </div>
</main>

<footer>© <span id="yr"></span> FF Tournament — Single file demo • Save as <code>index.html</code> and open in browser</footer>

<script>
/* ---------------------------
  Single-file app logic
  - Data stored in localStorage under key: ff_tournaments_app
  - Structure:
    { users: {username:{name,pass,score,registrations:[]}}, tournaments: [{id,title,date,fee,slots,desc,registrations:[]}], settings:{} }
----------------------------*/
const LS_KEY = 'ff_tournaments_app';
const defaultData = () => ({
  users: {
    // example admin is not stored as regular user, separate auth
    'player1': { name: 'AcePlayer', pass: 'pass1', score: 120, registrations: [] }
  },
  tournaments: [
    { id: genId(), title: 'Neon Clash #1', date: futureDate(5), fee: 50, slots: 50, desc: 'Solo squads. Quick matches', registrations: []},
    { id: genId(), title: 'Night Raid #2', date: futureDate(12), fee: 100, slots: 80, desc: 'Squad battles', registrations: []}
  ],
  settings: { createdAt: new Date().toISOString() }
});

// Admin credentials (default)
const ADMIN_CRED = { user: 'admin', pass: 'admin123' };

/* ------------------ Helpers ------------------ */
function readData(){ try { const raw = localStorage.getItem(LS_KEY); return raw ? JSON.parse(raw) : defaultData(); } catch(e){ console.error(e); return defaultData(); } }
function writeData(d){ localStorage.setItem(LS_KEY, JSON.stringify(d)); refreshAll(); }
function genId(){ return 'id'+Math.random().toString(36).slice(2,9); }
function futureDate(days){ const d=new Date(); d.setDate(d.getDate()+days); return d.toISOString().slice(0,10); }
function el(q){ return document.querySelector(q); }
function els(q){ return Array.from(document.querySelectorAll(q)); }

/* ------------------ Navigation ------------------ */
function navigateTo(view){
  els('.view').forEach(v=>v.classList.add('hidden'));
  el('#view-'+view).classList.remove('hidden');
  els('nav a').forEach(a=>a.classList.remove('active'));
  const navA = Array.from(document.querySelectorAll('nav a')).find(a=>a.dataset.view===view);
  if(navA) navA.classList.add('active');
}

/* ------------------ Player flows ------------------ */
function signup(){
  const u = el('#su-username').value.trim();
  const name = el('#su-name').value.trim();
  const pass = el('#su-pass').value.trim();
  if(!u || !pass || !name){ alert('Sab fields bhar do.'); return; }
  const data = readData();
  if(data.users[u]){ alert('Username already taken.'); return; }
  data.users[u] = { name, pass, score: 0, registrations: [] };
  writeData(data);
  el('#su-username').value=''; el('#su-name').value=''; el('#su-pass').value='';
  alert('Account created! Login now.');
  navigateTo('play');
  showLoginArea();
}

function loginPlayer(){
  const u = el('#li-username').value.trim();
  const p = el('#li-pass').value.trim();
  if(!u || !p){ alert('Enter credentials'); return; }
  // admin shortcut (admin panel separate) - treat admin as admin only
  if(u === ADMIN_CRED.user && p === ADMIN_CRED.pass){
    alert('Use Admin login on Admin tab.');
    return;
  }
  const data = readData();
  const user = data.users[u];
  if(!user || user.pass !== p){ alert('Invalid username/password'); return; }
  // set session
  sessionStorage.setItem('ff_user', u);
  el('#li-username').value=''; el('#li-pass').value='';
  showPlayerDashboard();
}

function logout(){
  sessionStorage.removeItem('ff_user');
  showLoginArea();
}

/* ------------------ Admin flows ------------------ */
function adminLogin(){
  const u = el('#ad-user').value.trim();
  const p = el('#ad-pass').value.trim();
  if(u===ADMIN_CRED.user && p===ADMIN_CRED.pass){
    sessionStorage.setItem('ff_admin', '1');
    el('#ad-user').value=''; el('#ad-pass').value='';
    showAdminPanel();
  } else alert('Invalid admin credentials');
}
function adminLogout(){ sessionStorage.removeItem('ff_admin'); showAdminLogin(); }

/* ------------------ Tournament management ------------------ */
function addTournamentAdmin(){
  const title = el('#t-title').value.trim();
  const date = el('#t-date').value;
  const fee = parseInt(el('#t-fee').value||0,10);
  const slots = parseInt(el('#t-slots').value||0,10);
  const desc = el('#t-desc').value.trim();
  if(!title || !date || !slots){ alert('Title, date, slots required'); return; }
  const data = readData();
  data.tournaments.push({ id: genId(), title, date, fee, slots, desc, registrations: [] });
  writeData(data);
  // clear form
  el('#t-title').value=''; el('#t-date').value=''; el('#t-fee').value=''; el('#t-slots').value=''; el('#t-desc').value='';
  showAdminPanel();
}

function deleteTournament(id){
  if(!confirm('Delete this tournament?')) return;
  const data = readData();
  data.tournaments = data.tournaments.filter(t=>t.id!==id);
  // remove registrations from users
  Object.values(data.users).forEach(u=>{
    u.registrations = (u.registrations||[]).filter(rid=>rid!==id);
  });
  writeData(data);
}

/* ------------------ Player register for tournament ------------------ */
function registerForTournament(tid){
  const cur = sessionStorage.getItem('ff_user');
  if(!cur){ alert('Login first to register'); navigateTo('play'); return; }
  const data = readData();
  const t = data.tournaments.find(x=>x.id===tid);
  if(!t){ alert('Tournament not found'); return; }
  if(t.registrations.length >= t.slots){ alert('Slots full'); return; }
  if(t.registrations.includes(cur)){ alert('You already registered'); return; }
  t.registrations.push(cur);
  data.users[cur].registrations = data.users[cur].registrations || [];
  data.users[cur].registrations.push(tid);
  writeData(data);
  alert('Registered successfully!');
  showPlayerDashboard();
}

/* ------------------ UI Renderers ------------------ */
function renderUpcoming(){
  const data = readData();
  const now = new Date().toISOString().slice(0,10);
  const upcoming = data.tournaments
    .filter(t=>t.date >= now)
    .sort((a,b)=>a.date.localeCompare(b.date));
  if(upcoming.length===0){ el('#upcoming-list').innerText='No upcoming tournaments'; return; }
  el('#upcoming-list').innerHTML = '<ul style="margin:0;padding-left:16px" class="small muted">' +
    upcoming.map(t=>`<li style="margin-bottom:8px"><strong>${t.title}</strong> — <span class="muted">${t.date}</span> • <span class="chip tag-open">${t.slots - t.registrations.length} slots</span></li>`).join('') + '</ul>';
}

function renderLeaderboard(){
  const data = readData();
  const users = Object.entries(data.users).sort((a,b)=> (b[1].score||0) - (a[1].score||0)).slice(0,10);
  if(users.length===0){ el('#leaderboard').innerText='No players yet'; return; }
  el('#leaderboard').innerHTML = users.map(([u,info],i)=>`<li style="margin-bottom:6px"><strong>${info.name}</strong> <span class="muted">(@${u})</span> — ${info.score} pts</li>`).join('');
}

function renderAdminTList(){
  const data = readData();
  if(data.tournaments.length===0){ el('#admin-t-list').innerText='No tournaments'; return; }
  el('#admin-t-list').innerHTML = data.tournaments.map(t=>{
    const status = (t.date >= new Date().toISOString().slice(0,10)) ? `<span class="chip tag-open">${t.slots - t.registrations.length} slots</span>` : `<span class="chip tag-closed">closed</span>`;
    return `<li class="t-item">
      <div style="flex:1;text-align:left">
        <div style="font-weight:800">${t.title}</div>
        <div class="small muted">${t.date} • ₹${t.fee} • ${t.desc}</div>
      </div>
      <div style="margin-left:10px;text-align:right">
        ${status}
        <div style="height:8px"></div>
        <button class="small-btn success" onclick="viewRegistrations('${t.id}')">View</button>
        <button class="small-btn danger" onclick="deleteTournament('${t.id}')">Delete</button>
      </div>
    </li>`;
  }).join('');
}

function viewRegistrations(tid){
  const data = readData();
  const t = data.tournaments.find(x=>x.id===tid);
  if(!t) return alert('Not found');
  if(t.registrations.length===0) return alert('No registrations yet');
  const names = t.registrations.map(u=> (data.users[u] ? `${data.users[u].name} (@${u})` : u) );
  alert(`Registrations for ${t.title}:\n\n` + names.join('\n'));
}

function renderPlayerTournaments(){
  const data = readData();
  const now = new Date().toISOString().slice(0,10);
  const list = data.tournaments
    .filter(t=>t.date >= now)
    .sort((a,b)=>a.date.localeCompare(b.date))
