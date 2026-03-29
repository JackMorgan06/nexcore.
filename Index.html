<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>NEX CORE</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    :root{--bg:#0b0f1a;--card:#12182a;--soft:#1e293b;--hover:#334155;--accent:#22c55e;--text:#e2e8f0;--muted:#94a3b8;--danger:#ef4444}
    *{box-sizing:border-box}
    body{margin:0;font-family:'Segoe UI',Arial,sans-serif;background:var(--bg);color:var(--text)}
    header{padding:16px;text-align:center;font-weight:700;letter-spacing:2px;background:#020617}
    .login{display:flex;flex-direction:column;justify-content:center;align-items:center;height:100vh;gap:12px}
    input,select{padding:12px;border-radius:10px;border:none;outline:none;background:var(--soft);color:#fff}
    button{padding:10px 16px;border:none;border-radius:10px;background:var(--accent);color:#000;font-weight:700;cursor:pointer}
    button.ghost{background:transparent;color:var(--text);border:1px solid var(--soft)}
    .container{display:none;max-width:1100px;margin:auto;padding:16px}
    .grid{display:grid;gap:12px}
    .stats{grid-template-columns:repeat(4,1fr)}
    .card{background:var(--card);padding:14px;border-radius:14px}
    .title{font-size:14px;color:var(--muted)}
    .value{font-size:22px;font-weight:700;margin-top:6px}
    .row{display:flex;gap:10px;flex-wrap:wrap}
    .calendar{display:grid;grid-template-columns:repeat(7,1fr);gap:8px;margin-top:10px}
    .day{padding:12px;background:var(--soft);border-radius:10px;text-align:center;cursor:pointer}
    .day:hover{background:var(--hover)}
    .completed{background:var(--accent)!important;color:#000;font-weight:800}
    canvas{margin-top:14px;background:#020617;border-radius:12px;padding:10px}
    .section{margin-top:16px}
    .habit,.item{display:flex;justify-content:space-between;align-items:center;background:var(--soft);padding:10px;border-radius:10px;margin-top:6px}
    .tabs{display:flex;gap:8px;margin-top:10px}
    .tab{padding:8px 12px;border-radius:10px;background:var(--soft);cursor:pointer}
    .tab.active{background:var(--accent);color:#000;font-weight:700}
    .panel{display:none}
    .panel.active{display:block}
    .list{max-height:240px;overflow:auto}
    .danger{background:var(--danger);color:#fff}
  </style>
</head>
<body>

<div class="login" id="login">
  <h2>NEX CORE</h2>
  <input type="password" id="password" placeholder="Digite a senha">
  <button onclick="login()">Entrar</button>
  <p id="error" style="color:red"></p>
</div>

<div class="container" id="app">
  <header>NEX CORE</header>

  <div class="grid stats">
    <div class="card"><div class="title">🔥 Streak</div><div class="value" id="streak">0</div></div>
    <div class="card"><div class="title">✅ Dias feitos</div><div class="value" id="done">0</div></div>
    <div class="card"><div class="title">📊 Progresso</div><div class="value" id="percent">0%</div></div>
    <div class="card"><div class="title">⭐ XP / Nível</div><div class="value"><span id="xp">0</span> / Lv <span id="level">1</span></div></div>
  </div>

  <div class="section card">
    <div class="row" style="justify-content:space-between">
      <b>Calendário</b>
      <div>
        <button class="ghost" onclick="prevMonth()">◀</button>
        <span id="monthLabel"></span>
        <button class="ghost" onclick="nextMonth()">▶</button>
      </div>
    </div>
    <div class="calendar" id="calendar"></div>
  </div>

  <canvas id="chart"></canvas>

  <div class="tabs">
    <div class="tab active" data-tab="habits">Hábitos</div>
    <div class="tab" data-tab="missions">Missões</div>
    <div class="tab" data-tab="history">Histórico</div>
    <div class="tab" data-tab="settings">Config</div>
  </div>

  <div id="habits" class="panel active section card">
    <input id="newHabit" placeholder="Novo hábito">
    <button onclick="addHabit()">Adicionar</button>
    <div id="habitList"></div>
  </div>

  <div id="missions" class="panel section card">
    <input id="newMission" placeholder="Nova missão">
    <select id="missionType">
      <option value="streak">Streak</option>
      <option value="total">Total</option>
    </select>
    <input id="missionTarget" type="number" placeholder="Meta">
    <button onclick="addMission()">Criar</button>
    <div id="missionList"></div>
  </div>

  <div id="history" class="panel section card">
    <button class="danger" onclick="clearHistory()">Limpar</button>
    <div class="list" id="historyList"></div>
  </div>

  <div id="settings" class="panel section card">
    <button onclick="exportData()">Exportar</button>
    <button onclick="importData()">Importar</button>
    <button class="danger" onclick="resetAll()">Resetar</button>
  </div>
</div>

<script>
const PASSWORD = 'D3lt@f0rc3061311.on';

function login(){
  const v=document.getElementById('password').value;
  if(v===PASSWORD){
    document.getElementById('login').style.display='none';
    document.getElementById('app').style.display='block';
    init();
  }else document.getElementById('error').innerText='Senha incorreta';
}

let days=JSON.parse(localStorage.getItem('days_v3'))||{};
let habits=JSON.parse(localStorage.getItem('habits_v3'))||[];
let missions=JSON.parse(localStorage.getItem('missions_v3'))||[];
let history=JSON.parse(localStorage.getItem('history_v3'))||[];
let xp=JSON.parse(localStorage.getItem('xp_v3'))||0;
let chart;
let currentMonth=new Date();

function init(){bindTabs();renderAll();}

function fmt(d){return d.toISOString().split('T')[0];}
function save(){
  localStorage.setItem('days_v3',JSON.stringify(days));
  localStorage.setItem('habits_v3',JSON.stringify(habits));
  localStorage.setItem('missions_v3',JSON.stringify(missions));
  localStorage.setItem('history_v3',JSON.stringify(history));
  localStorage.setItem('xp_v3',JSON.stringify(xp));
}
function addHistory(t){history.unshift({t:new Date().toLocaleString(),text:t});history=history.slice(0,200)}

function renderAll(){renderCalendar();renderStats();renderChart();renderHabits();renderMissions();renderHistory();}

function renderCalendar(){
  const cal=document.getElementById('calendar');cal.innerHTML='';
  const y=currentMonth.getFullYear(),m=currentMonth.getMonth();
  document.getElementById('monthLabel').innerText=currentMonth.toLocaleString('pt-br',{month:'long',year:'numeric'});
  let first=new Date(y,m,1).getDay();first=(first===0?6:first-1);
  const total=new Date(y,m+1,0).getDate();
  for(let i=0;i<first;i++)cal.appendChild(document.createElement('div'));
  for(let d=1;d<=total;d++){
    const date=new Date(y,m,d),key=fmt(date);
    const el=document.createElement('div');
    el.className='day'+(days[key]?' completed':'');
    el.innerText=d;
    el.onclick=()=>toggleDay(key);
    cal.appendChild(el);
  }
}

function toggleDay(k){
  const was=!!days[k];days[k]=!was;
  if(!was){xp+=10;addHistory('Dia '+k+' concluído');}
  else{xp=Math.max(0,xp-5);addHistory('Dia '+k+' desmarcado');}
  checkMissions();save();renderAll();
}

function calcDone(){return Object.values(days).filter(Boolean).length}
function calcPercent(){return Math.round((calcDone()/Math.max(Object.keys(days).length,1))*100)}
function calcStreak(){let s=0,d=new Date();while(days[fmt(d)]){s++;d.setDate(d.getDate()-1)}return s}
function level(){return Math.floor(xp/100)+1}

function renderStats(){
  document.getElementById('done').innerText=calcDone();
  document.getElementById('percent').innerText=calcPercent()+'%';
  document.getElementById('streak').innerText=calcStreak();
  document.getElementById('xp').innerText=xp;
  document.getElementById('level').innerText=level();
}

function renderChart(){
  if(typeof Chart==='undefined')return;
  const ctx=document.getElementById('chart').getContext('2d');
  if(chart)chart.destroy();
  const data=[];let d=new Date();
  for(let i=29;i>=0;i--){let t=new Date(d);t.setDate(d.getDate()-i);data.push(days[fmt(t)]?1:0)}
  chart=new Chart(ctx,{type:'line',data:{labels:data.map((_,i)=>i+1),datasets:[{data,tension:.3}]},options:{plugins:{legend:{display:false}}}});
}

function renderHabits(){
  const list=document.getElementById('habitList');list.innerHTML='';
  habits.forEach((h,i)=>{
    const el=document.createElement('div');el.className='habit';
    const btn=document.createElement('button');btn.innerText='X';btn.className='danger';
    btn.onclick=(e)=>{e.stopPropagation();removeHabit(i)};
    el.innerHTML='<span>'+h+'</span>';
    el.appendChild(btn);
    el.onclick=()=>{xp+=2;addHistory('Hábito '+h+' feito');save();renderStats()};
    list.appendChild(el);
  });
}

function addHabit(){const i=document.getElementById('newHabit');if(!i.value.trim())return;habits.push(i.value.trim());i.value='';save();renderHabits()}
function removeHabit(i){habits.splice(i,1);save();renderHabits()}

function renderMissions(){
  const list=document.getElementById('missionList');list.innerHTML='';
  missions.forEach((m,i)=>{
    const p=m.type==='streak'?calcStreak():calcDone();
    const done=p>=m.target;
    const el=document.createElement('div');el.className='item';
    el.innerHTML=`${m.name} (${p}/${m.target}) <button class='danger' onclick='removeMission(${i})'>X</button>`;
    list.appendChild(el);
  });
}

function addMission(){
  const n=document.getElementById('newMission').value.trim();
  const t=document.getElementById('missionType').value;
  const g=parseInt(document.getElementById('missionTarget').value||0);
  if(!n||!g)return;
  missions.push({name:n,type:t,target:g,claimed:false});
  save();renderMissions();
}
function removeMission(i){missions.splice(i,1);save();renderMissions()}

function checkMissions(){
  missions.forEach(m=>{
    const p=m.type==='streak'?calcStreak():calcDone();
    if(p>=m.target&&!m.claimed){m.claimed=true;xp+=50;addHistory('Missão '+m.name+' completa')}
  });
}

function renderHistory(){
  const list=document.getElementById('historyList');list.innerHTML='';
  history.forEach(h=>{
    const el=document.createElement('div');el.className='item';
    el.innerText=h.text+' - '+h.t;
    list.appendChild(el);
  });
}
function clearHistory(){history=[];save();renderHistory()}

function exportData(){
  const blob=new Blob([JSON.stringify({days,habits,missions,history,xp})],{type:'application/json'});
  const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='nexcore.json';a.click();
}

function importData(){
  const i=document.createElement('input');i.type='file';i.accept='application/json';
  i.onchange=e=>{
    const f=e.target.files[0];if(!f)return;
    const r=new FileReader();
    r.onload=()=>{
      try{
        const d=JSON.parse(r.result);
        if(typeof d!=='object')throw new Error();
        days=d.days||{};habits=d.habits||[];missions=d.missions||[];history=d.history||[];xp=d.xp||0;
        save();renderAll();
      }catch{alert('Arquivo inválido')}
    };
    r.readAsText(f);
  };
  i.click();
}

function resetAll(){if(confirm('Resetar tudo?')){days={};habits=[];missions=[];history=[];xp=0;save();renderAll()}}

function bindTabs(){
  document.querySelectorAll('.tab').forEach(t=>{
    t.onclick=()=>{
      document.querySelectorAll('.tab').forEach(x=>x.classList.remove('active'));
      document.querySelectorAll('.panel').forEach(x=>x.classList.remove('active'));
      t.classList.add('active');
      document.getElementById(t.dataset.tab).classList.add('active');
    }
  })
}

function prevMonth(){currentMonth.setMonth(currentMonth.getMonth()-1);renderCalendar()}
function nextMonth(){currentMonth.setMonth(currentMonth.getMonth()+1);renderCalendar()}
</script>
</body>
</html>
