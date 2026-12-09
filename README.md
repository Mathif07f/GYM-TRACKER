[index.html](https://github.com/user-attachments/files/36071025/index.html)
# GYM-TRACKER<!doctype html><html lang="es"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover"><meta name="apple-mobile-web-app-capable" content="yes"><meta name="apple-mobile-web-app-title" content="Gym"><style>:root{padding-top:env(safe-area-inset-top,0px)}body{margin:0}[hidden]{display:none!important}</style></head><body>
<title>Mi Progreso Gym</title>
<meta name="claude:viewport-fit-sides" content="cover">
<style>
/* iOS grouped lists, large titles, bottom tab bar */
:root{--bg:#f2f2f7;--card:#fff;--fg:#000;--mut:#6c6c70;--line:#e3e3e8;--fill:#e9e9ee;--acc:#0066d6;--onacc:#fff;--ok:#1f8a3b;--warn:#b25000;--bad:#d70015;--bar:rgba(249,249,249,.88);--font:-apple-system,BlinkMacSystemFont,"SF Pro Text",system-ui,sans-serif}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#000;--card:#1c1c1e;--fg:#fff;--mut:#98989f;--line:#323234;--fill:#2c2c2e;--acc:#0a84ff;--ok:#30d158;--warn:#ff9f0a;--bad:#ff453a;--bar:rgba(22,22,23,.88);color-scheme:dark}}
:root[data-theme="dark"]{--bg:#000;--card:#1c1c1e;--fg:#fff;--mut:#98989f;--line:#323234;--fill:#2c2c2e;--acc:#0a84ff;--ok:#30d158;--warn:#ff9f0a;--bad:#ff453a;--bar:rgba(22,22,23,.88);color-scheme:dark}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{background:var(--bg);color:var(--fg);font:16px/1.4 var(--font);padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px));padding-block:12px 100px}
main{max-width:520px;margin:0 auto;animation:in .18s ease-out}
@keyframes in{from{transform:translateY(6px);opacity:.4}}
h1{font-size:32px;margin:8px 0 12px;letter-spacing:-.02em}
h2{font-size:13px;font-weight:600;color:var(--mut);text-transform:uppercase;letter-spacing:.04em;margin:22px 4px 8px}
.card{background:var(--card);border-radius:14px;padding:14px;margin-bottom:10px}
.row{display:flex;align-items:center;gap:8px}.grow{flex:1;min-width:0}
.mut{color:var(--mut);font-size:13px}
.big{font-size:22px;font-weight:700;font-variant-numeric:tabular-nums}
button,select,input,textarea{font:inherit;color:inherit}
button{border:0;border-radius:10px;background:var(--fill);padding:10px 12px;font-weight:600;cursor:pointer;touch-action:manipulation;transition:transform .1s}
button:active{transform:scale(.95)}
.p{background:var(--acc);color:var(--onacc)}.link{background:none;color:var(--acc);padding:6px}
:focus-visible{outline:2px solid var(--acc);outline-offset:2px}
.btns{display:flex;gap:8px;margin-top:10px}.btns>*{flex:1}
.tip{font-size:14px;font-weight:600;color:var(--acc);margin:4px 0}
.done{color:var(--ok)}.miss{color:var(--warn)}
.seg{display:flex;background:var(--fill);border-radius:10px;padding:2px;margin:8px 0}
.seg button{flex:1;padding:6px;background:none;font-size:14px}.seg button.on{background:var(--card)}
input,select,textarea{width:100%;background:var(--fill);border:0;border-radius:10px;padding:10px;font-size:16px}
.step{display:flex;align-items:center;gap:8px;margin:8px 0}.step label{width:84px}.step input{text-align:center;font-weight:700;min-width:0;flex:1}.step button{width:48px;font-size:20px;padding:6px}
nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bar);backdrop-filter:blur(20px);-webkit-backdrop-filter:blur(20px);border-top:1px solid var(--line);padding:6px max(8px,env(safe-area-inset-right,0px)) calc(8px + env(safe-area-inset-bottom,0px)) max(8px,env(safe-area-inset-left,0px));z-index:5}
nav button{flex:1;background:none;color:var(--mut);font-size:11px;padding:4px}nav button.on{color:var(--acc)}
nav svg{display:block;margin:0 auto 2px;width:24px;height:24px;fill:none;stroke:currentColor;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}
#sheet{position:fixed;inset:0;background:rgba(0,0,0,.4);z-index:20;display:flex;align-items:flex-end}
#sheet>div{background:var(--card);width:100%;max-width:560px;margin:0 auto;border-radius:20px 20px 0 0;padding:16px 16px calc(20px + env(safe-area-inset-bottom,0px));max-height:90%;overflow:auto;animation:up .22s cubic-bezier(.2,.8,.2,1)}
@keyframes up{from{transform:translateY(60%)}}
.cal{display:grid;grid-template-columns:repeat(7,1fr);gap:4px;text-align:center}
.cal button{padding:8px 0;background:none;font-weight:500;font-variant-numeric:tabular-nums}.cal button.g{background:var(--acc);color:var(--onacc)}.cal button:disabled{opacity:.3}
.dots{display:flex;gap:6px;margin-top:10px}.dots i{flex:1;height:8px;border-radius:4px;background:var(--fill);transition:background .3s}.dots i.on{background:var(--ok)}
svg.ch{width:100%;height:auto;display:block}.ch text{fill:var(--mut);font-size:11px}
#toast{position:fixed;left:50%;bottom:calc(90px + env(safe-area-inset-bottom,0px));transform:translateX(-50%);background:var(--fg);color:var(--bg);padding:8px 16px;border-radius:20px;font-size:14px;z-index:30;white-space:nowrap}
.chips{display:flex;gap:8px;overflow-x:auto;margin:4px 0 12px}.chips button{flex:none;background:var(--card);text-align:left}.chips button.p{background:var(--acc)}.chips small{display:block;font-weight:400;font-size:11px;opacity:.75}
.seg button.p{background:var(--acc);color:var(--onacc)}summary{cursor:pointer}.next{border-top:1px solid var(--line);margin-top:8px;padding-top:8px}
h1{display:flex;align-items:center;justify-content:space-between}.mode{font-size:20px;width:44px;height:44px;border-radius:22px;background:var(--card);padding:0}
.hero{background:var(--acc);color:var(--onacc);padding:18px}.hero .mut{color:inherit;opacity:.85}.hero button{background:#fff;color:#0057b8}.hero .dots i{background:rgba(255,255,255,.3)}.hero .dots i.on{background:#fff}
.badge{width:34px;height:34px;border-radius:10px;display:grid;place-items:center;flex:none}.badge svg{width:20px;height:20px;fill:none;stroke:#fff;stroke-width:2;stroke-linecap:round}
.bar{height:6px;border-radius:3px;background:var(--fill);margin:0 4px 10px;overflow:hidden}.bar i{display:block;height:100%;background:var(--ok);transition:width .3s}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
<main id="app"></main>
<nav id="nav"></nav>
<div id="sheet" hidden></div>
<div id="toast" hidden></div>
<script>
const BASE={
Pecho:["Press de pecho sentado en máquina","Press banca","Press inclinado mancuernas","Press inclinado máquina","Pec deck (aperturas)","Cruce de poleas","Fondos asistidos"],
Espalda:["Jalón al pecho","Remo máquina","Remo en polea baja","Remo con mancuerna","Remo con barra","Dominadas asistidas","Pullover en polea"],
Hombros:["Elevaciones laterales en polea","Elevaciones laterales mancuernas","Press militar máquina","Press hombro mancuernas","Pec deck invertido","Face pull"],
Brazos:["Tríceps en polea","Bíceps en polea","Curl con mancuernas","Curl martillo","Curl predicador","Extensión tríceps sobre cabeza","Press francés"],
Piernas:["Prensa de pierna","Prensa de pantorrilla","Extensión de cuádriceps","Curl femoral sentado","Sentadilla Smith","Hack squat","Peso muerto rumano","Hip thrust","Abductores máquina","Aductores máquina","Pantorrilla de pie","Zancadas"],
Abdomen:["Crunch de abdomen","Crunch en polea","Elevación de piernas","Rueda abdominal"]};
const MINE=["Press de pecho sentado en máquina","Jalón al pecho","Remo máquina","Elevaciones laterales en polea","Tríceps en polea","Bíceps en polea","Prensa de pierna","Prensa de pantorrilla","Extensión de cuádriceps","Curl femoral sentado","Crunch de abdomen"];
const $=s=>document.querySelector(s);
const esc=s=>String(s??"").replace(/[&<>"']/g,c=>"&#"+c.charCodeAt(0)+";");
const iso=d=>d.getFullYear()+"-"+String(d.getMonth()+1).padStart(2,"0")+"-"+String(d.getDate()).padStart(2,"0");
const date=s=>new Date(s+"T12:00");
const add=(s,n)=>{const d=date(s);d.setDate(d.getDate()+n);return iso(d)};
const monday=s=>add(s,-((date(s).getDay()+6)%7));
const today=()=>iso(new Date());
const short=s=>date(s).toLocaleDateString("es-PE",{day:"numeric",month:"short"});
const num=n=>Math.round(n*100)/100;

let S={u:0,split:null,routine:[...MINE],custom:[],cfg:{},days:[],goals:[{from:"2000-01-03",g:4}],unit:"kg",theme:"auto"};
let L={}; // id -> {u,list:[{d,w,r,s,ok,note,t}]}
let tab="hoy",sel=null,metric="w",month=today().slice(0,7),col=null,cloud="local";

const allEx=()=>[...Object.entries(BASE).flatMap(([g,a])=>a.map(n=>({id:n,n,g}))),...S.custom];
const ex=id=>allEx().find(e=>e.id===id)||{id,n:id,g:"Otros"};
function defaults(id){
 const g=ex(id).g,n=ex(id).n,r=(min,max,inc)=>({s:3,min,max,inc});
 if(/Elevaciones laterales|Face pull|Pec deck invertido/.test(n))return r(12,20,2.5);
 if(/pantorrilla/i.test(n))return r(10,20,5);
 if(g==="Abdomen")return r(10,20,5);
 if(/Tríceps|tríceps|Bíceps|Curl|Press francés|Pec deck|Cruce|Pullover/.test(n))return r(10,15,2.5);
 if(/Extensión|Abductores|Aductores/.test(n))return r(10,15,5);
 if(/Prensa|Hack|Hip thrust/.test(n))return r(8,15,10);
 return r(8,12,g==="Piernas"?5:2.5);
}
const cfg=id=>S.cfg[id]||defaults(id);
const logs=id=>L[id]?.list||[];
const WD=["Lun","Mar","Mié","Jue","Vie","Sáb","Dom"];
const wd=()=>(new Date().getDay()+6)%7+1;
let hday=null,rday=null;
function split(){
 if(!S.split){
  const low=S.routine.filter(i=>["Piernas","Abdomen"].includes(ex(i).g)),up=S.routine.filter(i=>!low.includes(i));
  S.split=[{id:"d1",name:"Upper body",dow:[1,4],ex:up},{id:"d2",name:"Lower body",dow:[2,5],ex:low}];
 }
 return S.split;
}
function nextDate(id){
 const done=logs(id).some(x=>x.d===today());
 for(let k=done?1:0;k<=7;k++){const d=add(today(),k);if(split().some(D=>D.ex.includes(id)&&D.dow.includes((date(d).getDay()+6)%7+1)))return d}
 return null;
}
const when=d=>!d?"sin día asignado":d===today()?"hoy":date(d).toLocaleDateString("es-PE",{weekday:"long",day:"numeric",month:"short"});
function nextBox(id){
 const p=plan(id,"9999");if(!p)return"";
 return `<div class="next"><div class="mut">Próxima vez: ${when(nextDate(id))}</div><b>${fmt(p)}</b><div class="tip">${p.msg}</div></div>`;
}
const effort=(id,t)=>t.ok?`<div class="mut">¿Cuántas reps más podías hacer?</div><div class="seg">${[["x","Ninguna"],["j","1 a 2"],["f","3 o más"]].map(([v,n])=>`<button class="${(t.e||"j")===v?"p":""}" data-a="effort" data-id="${esc(id)}" data-v="${v}">${n}</button>`).join("")}</div>`:"";
const allIds=()=>[...new Set(split().flatMap(d=>d.ex))];
const dowText=d=>d.dow.map(n=>WD[n-1]).join(", ")||"Sin día fijo";
const chips=(cur,act)=>`<div class="chips">${split().map(d=>`<button class="${d.id===cur?"p":""}" data-a="${act}" data-v="${d.id}">${esc(d.name)}<small>${dowText(d)}</small></button>`).join("")}${act==="rday"?'<button data-a="newday">+ Día</button>':""}</div>`;

/* Doble progresión: sube reps hasta el máximo del rango, luego sube peso */
function plan(id,before=today()){
 const c=cfg(id),h=logs(id).filter(x=>x.d<before);
 if(!h.length)return null;
 const l=h[h.length-1];
 if(l.ok){
  if(l.e==="x")return{w:l.w,r:l.r,s:c.s,msg:"La última fue al límite: iguálala con más control"};
  if(l.e==="f"&&l.r+2<=c.max)return{w:l.w,r:l.r+2,s:c.s,msg:"Te sobró fuerza: prueba 2 reps más si te sientes bien"};
  if(l.r>=c.max||l.e==="f")return{w:num(l.w+c.inc),r:c.min,s:c.s,msg:"Si te sientes bien, prueba subir +"+c.inc+" "+S.unit};
  return{w:l.w,r:Math.max(c.min,l.r+1),s:c.s,msg:"Iguala o supera: 1 rep más si sale con buena técnica"};
 }
 const t=l.t||{w:l.w,r:l.r,s:c.s};
 let fails=0;for(let i=h.length-1;i>=0&&!h[i].ok&&(h[i].t||h[i]).w===t.w;i--)fails++;
 return{w:t.w,r:t.r,s:t.s,msg:fails>=3?"Llevas varios intentos: revisa descanso y técnica, o baja un poco el peso":"Repetir está bien: busca completarlo con buena técnica"};
}

/* Persistencia: copia local inmediata + nube privada */
function readLocal(){try{const o=JSON.parse(localStorage.getItem("gym1"));if(o){S=Object.assign(S,o.S);L=o.L||{}}}catch(e){}}
function writeLocal(){try{localStorage.setItem("gym1",JSON.stringify({S,L}))}catch(e){}}
const keyOf=id=>"log_"+encodeURIComponent(id).replace(/[^A-Za-z0-9]/g,"_");
const dirty=new Map();let busy=false;
function save(id){
 const o=id?L[id]:S;o.u=Date.now();writeLocal();
 if(col){dirty.set(id?keyOf(id):"state",id?{id,u:o.u,list:o.list}:o);flush()}
}
async function flush(){
 if(busy)return;busy=true;
 while(dirty.size){const[k,v]=dirty.entries().next().value;dirty.delete(k);
  try{await col.doc(k).set(JSON.parse(JSON.stringify(v)));cloud="ok"}catch(e){cloud="error";render();toast("Guardado solo en este dispositivo")}}
 busy=false;
}
async function connect(){
 try{
  if(!window.claude?.use)return;
  const[db,user]=await Promise.all([claude.use("db"),claude.use("user")]);
  const uid=db&&user&&await user.id();if(!uid)return;
  const c=db.collection("data/users/"+uid);
  const snap=await c.get();const seen=new Set();
  for(const d of snap.docs){const v=JSON.parse(JSON.stringify(d.data()));
   if(v.routine){seen.add("state");if(v.u>S.u)S=Object.assign(S,v);else if(v.u<S.u)dirty.set("state",S)}
   else if(v.id){seen.add(keyOf(v.id));const m=L[v.id];if(!m||v.u>m.u)L[v.id]={u:v.u,list:v.list};else if(v.u<m.u)dirty.set(keyOf(v.id),{id:v.id,...m})}}
  col=c;cloud="ok";
  if(!seen.has("state")&&S.u)dirty.set("state",S);
  for(const id in L)if(!seen.has(keyOf(id)))dirty.set(keyOf(id),{id,...L[id]});
  writeLocal();flush();theme();render();
 }catch(e){cloud="error";render()}
}

/* Rachas por semanas (lunes a domingo) */
const goalFor=w=>S.goals.reduce((a,x)=>x.from<=w?x.g:a,S.goals[0].g);
function streak(){
 const days=[...new Set(S.days)].sort(),now=monday(today());
 const count={};days.forEach(d=>{const w=monday(d);count[w]=(count[w]||0)+1});
 let run={d:0,w:0},best={d:0,w:0};
 if(days.length)for(let w=monday(days[0]);w<=now;w=add(w,7)){
  const n=count[w]||0;
  if(n>=goalFor(w)){run.d+=n;run.w++}else if(w===now)run.d+=n;else run={d:0,w:0};
  if(run.d>best.d)best={...run};
 }
 return{...run,best,week:count[now]||0,goal:goalFor(now),pts:run.d*10+run.w*50};
}
function setDay(d,on){S.days=S.days.filter(x=>x!==d);if(on)S.days.push(d);save()}

function log(id,v){
 const p=plan(id),list=logs(id).filter(x=>x.d!==v.d);
 const prev=logs(id).find(x=>x.d===v.d);
 const t=v.d===today()&&p?{w:p.w,r:p.r,s:p.s}:prev?.t||{w:v.w,r:v.r,s:cfg(id).s};
 const ok=v.w>t.w?v.r>=cfg(id).min&&v.s>=t.s:v.w===t.w&&v.r>=t.r&&v.s>=t.s;
 list.push({d:v.d,w:v.w,r:v.r,s:v.s,note:v.note,t,ok,e:prev?.e||"j"});list.sort((a,b)=>a.d<b.d?-1:1);
 L[id]={u:0,list};save(id);
 if(!S.days.includes(v.d))setDay(v.d,true);
 toast(ok?"¡Logrado! Guardado":"Guardado. A por él la próxima");
}
let tt;function toast(m){const t=$("#toast");t.textContent=m;t.hidden=false;clearTimeout(tt);tt=setTimeout(()=>t.hidden=true,1800)}
function theme(){const r=document.documentElement;if(S.theme!=="auto")r.dataset.theme=S.theme;else if(r.dataset.mine)delete r.dataset.theme;r.dataset.mine=S.theme!=="auto"?"1":""}

const seg=(a,cur,act)=>`<div class="seg">${a.map(([v,t])=>`<button class="${v===cur?"on":""}" data-a="${act}" data-v="${v}">${t}</button>`).join("")}</div>`;
const fmt=x=>`${x.s} × ${x.r} · ${x.w} ${S.unit}`;

const GI={Pecho:"#e5484d",Espalda:"#0a84ff",Hombros:"#f08c00",Brazos:"#8e4ec6",Piernas:"#2f9e44",Abdomen:"#0c8599",Otros:"#80838d"};
const DB='<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M6 6v12M18 6v12M3 9v6M21 9v6M6 12h12"/></svg>';
const badge=id=>{const g=ex(id).g;return `<span class="badge" style="background:${GI[g]||GI.Otros}" title="${g}">${DB}</span>`};
function vHoy(){
 const k=streak(),went=S.days.includes(today());
 const planned=split().find(d=>d.dow.includes(wd()));
 const D=split().find(d=>d.id===hday)||planned||null,list=D?D.ex:[];
 const done=list.filter(id=>logs(id).some(x=>x.d===today())).length;
 return `<h1>Hoy</h1><div class="card hero"><div class="row"><div class="grow"><div class="big">🔥 ${k.d} ${k.d===1?"día":"días"} en racha</div><div class="mut">Semana: ${k.week} de ${k.goal} días · ${done}/${list.length} ejercicios hoy</div></div><button data-a="went" class="${went?"":"p"}">${went?"✓ Fui hoy":"Fui hoy"}</button></div><div class="dots">${Array.from({length:k.goal},(_,i)=>`<i class="${i<k.week?"on":""}"></i>`).join("")}</div></div>
 ${chips(D?.id,"hday")}<h2>${D?esc(WD[wd()-1]+" · "+D.name):"Descanso"}</h2>${list.length?`<div class="bar" role="img" aria-label="${done} de ${list.length} ejercicios"><i style="width:${done/list.length*100}%"></i></div>`:""}${list.map(id=>{const p=plan(id),t=logs(id).find(x=>x.d===today()),i=esc(id);
  let body,btn;
  if(t){body=`<div class="big ${t.ok?"done":"miss"}">${t.ok?"✓":"↻"} ${fmt(t)}</div>${t.note?`<div class="mut">📝 ${esc(t.note)}</div>`:""}${effort(id,t)}${nextBox(id)}`;btn=`<button data-a="edit" data-id="${i}">Editar o anotar</button>`}
  else if(p){body=`<div class="tip">${p.msg}</div><div class="big">${fmt(p)}</div>`;btn=`<button class="p" data-a="yes" data-id="${i}">✓ Lo logré</button><button data-a="edit" data-id="${i}">No / otro dato</button>`}
  else{body=`<div class="mut">Registra tu peso actual para empezar a recibir objetivos.</div>`;btn=`<button class="p" data-a="edit" data-id="${i}">Registrar</button>`}
  const n=[...logs(id)].reverse().find(x=>x.note&&x.d<today());
  return `<div class="card"><div class="row">${badge(id)}<b class="grow">${esc(ex(id).n)}</b><button class="link" data-a="see" data-id="${i}">Progreso</button></div>${body}${n&&!t?`<div class="mut">📝 ${short(n.d)}: ${esc(n.note)}</div>`:""}<div class="btns">${btn}</div></div>`}).join("")||(D?'<div class="card mut">Este día no tiene ejercicios. Agrégalos en la pestaña Rutina.</div>':'<div class="card mut">Hoy no tienes entrenamiento programado. Si vas igual, elige un día arriba.</div>')}`;
}
function chart(h){
 const v=h.map(x=>x[metric]),lo=Math.min(...v),hi=Math.max(...v),pad=(hi-lo)*.15||1,a=Math.max(0,lo-pad),b=hi+pad;
 const t0=date(h[0].d),span=date(h[h.length-1].d)-t0;
 const X=x=>span?40+(date(x.d)-t0)/span*290:185,Y=n=>140-(n-a)/(b-a)*125;
 return `<svg class="ch" viewBox="0 0 340 165" role="img" aria-label="Línea de tiempo">${[...new Set([lo,hi])].map(n=>`<line x1="38" x2="332" y1="${Y(n)}" y2="${Y(n)}" stroke="var(--line)"/><text x="0" y="${Y(n)+4}">${n}</text>`).join("")}<polyline fill="none" stroke="var(--acc)" stroke-width="2.5" stroke-linejoin="round" points="${h.map(x=>X(x)+","+Y(x[metric])).join(" ")}"/>${h.map(x=>`<circle cx="${X(x)}" cy="${Y(x[metric])}" r="3.5" fill="var(--${x.ok?"acc":"warn"})"/>`).join("")}<text x="${span?40:185}" y="160" text-anchor="${span?"start":"middle"}">${short(h[0].d)}</text>${span?`<text x="332" y="160" text-anchor="end">${short(h[h.length-1].d)}</text>`:""}</svg>`;
}
function vProg(){
 const ids=[...new Set([...allIds(),...Object.keys(L).filter(i=>logs(i).length)])];
 if(!ids.includes(sel))sel=ids[0];
 const h=sel?logs(sel):[];
 return `<h1>Progreso</h1><select id="pick" aria-label="Ejercicio">${ids.map(i=>`<option value="${esc(i)}" ${i===sel?"selected":""}>${esc(ex(i).n)}</option>`).join("")}</select>
 ${sel&&h.length?'<div class="card">'+nextBox(sel)+'</div>':""}
 ${seg([["w","Peso ("+S.unit+")"],["r","Repeticiones"],["s","Series"]],metric,"metric")}
 <div class="card">${h.length?chart(h)+'<div class="mut">Punto naranja: no llegaste al objetivo.</div>':'<div class="mut">Aún no hay registros. Tu línea de tiempo aparecerá aquí.</div>'}</div>
 ${h.length?"<h2>Historial</h2>"+[...h].reverse().map(x=>`<div class="card row"><div class="grow"><b class="${x.ok?"done":"miss"}">${x.ok?"✓":"↻"}</b> ${short(x.d)} · ${fmt(x)}${x.note?`<div class="mut">📝 ${esc(x.note)}</div>`:""}</div><button class="link" data-a="edit" data-id="${esc(sel)}" data-d="${x.d}">Editar</button></div>`).join(""):""}`;
}
function vRacha(){
 const k=streak(),first=date(month+"-01"),n=new Date(first.getFullYear(),first.getMonth()+1,0).getDate(),off=(first.getDay()+6)%7;
 return `<h1>Racha</h1><div class="card"><div class="mut">Puntuación</div><div style="font-size:48px;font-weight:800">${k.pts}</div><div class="mut">10 por cada día en racha + 50 por cada semana completa</div></div>
 <div class="card row"><div class="grow"><div class="mut">Racha actual</div><div class="big">${k.d} días</div><div class="mut">${k.w} semanas completas</div></div><div class="grow"><div class="mut">Mejor racha 🏆</div><div class="big">${k.best.d} días</div><div class="mut">${k.best.w} semanas completas</div></div></div>
 <h2>Días por semana para mantener la racha</h2>${seg([1,2,3,4,5,6,7].map(i=>[i,i]),k.goal,"goal")}
 <h2>Calendario</h2><div class="card"><div class="row"><button class="link" data-a="mon" data-v="-1" aria-label="Mes anterior">‹</button><b class="grow" style="text-align:center">${first.toLocaleDateString("es-PE",{month:"long",year:"numeric"})}</b><button class="link" data-a="mon" data-v="1" aria-label="Mes siguiente">›</button></div>
 <div class="cal">${["L","M","M","J","V","S","D"].map(d=>`<span class="mut">${d}</span>`).join("")}${"<span></span>".repeat(off)}${Array.from({length:n},(_,i)=>{const d=month+"-"+String(i+1).padStart(2,"0");return `<button data-a="day" data-v="${d}" class="${S.days.includes(d)?"g":""}" ${d>today()?"disabled":""}>${i+1}</button>`}).join("")}</div><div class="mut">Toca un día para marcarlo o quitarlo.</div></div>`;
}
function volume(){
 const v={};split().forEach(D=>D.ex.forEach(id=>{const g=ex(id).g;v[g]=(v[g]||0)+cfg(id).s*D.dow.length}));
 return Object.entries(v).map(([g,n])=>`<div class="row"><span class="grow">${g}</span><b class="${n>=10?"done":"miss"}">${n}</b></div>`).join("");
}
function vRut(){
 const D=split().find(d=>d.id===rday)||split()[0];rday=D.id;
 const out=allEx().filter(e=>!D.ex.includes(e.id));
 return `<h1>Rutina</h1>${chips(D.id,"rday")}
 <div class="card"><label class="mut" for="dname">Nombre del día</label><input id="dname" maxlength="30" value="${esc(D.name)}">
 <div class="mut" style="margin-top:10px">Qué días lo entrenas (${D.dow.length} por semana)</div><div class="seg">${WD.map((t,i)=>`<button class="${D.dow.includes(i+1)?"p":""}" aria-pressed="${D.dow.includes(i+1)}" data-a="dow" data-v="${i+1}">${t}</button>`).join("")}</div>
 ${split().length>1?'<button class="link" data-a="delday">Eliminar este día</button>':""}</div>
 ${D.ex.map((id,i)=>{const c=cfg(id);return `<div class="card row"><div class="grow"><b>${esc(ex(id).n)}</b><div class="mut">${c.s} series · ${c.min}–${c.max} reps · +${c.inc} ${S.unit}</div></div><button class="link" data-a="up" data-v="${i}" aria-label="Subir">↑</button><button class="link" data-a="conf" data-id="${esc(id)}">Ajustar</button></div>`}).join("")}
 <h2>Agregar ejercicio a ${esc(D.name)}</h2>${[...new Set(out.map(e=>e.g))].map(g=>`<details class="card"><summary><b>${g}</b></summary>${out.filter(e=>e.g===g).map(e=>`<div class="row"><span class="grow">${esc(e.n)}</span><button class="link" data-a="addx" data-id="${esc(e.id)}">Agregar</button></div>`).join("")}</details>`).join("")}
 <div class="card"><input id="newx" placeholder="Nombre de otra máquina o ejercicio" maxlength="60" aria-label="Nuevo ejercicio"><div class="btns"><button data-a="custom">Crear y agregar</button></div></div>
 <h2>Series por semana</h2><div class="card">${volume()}<div class="mut">Para ganar músculo apunta a 10 o más series semanales por grupo. Cuenta solo el músculo principal de cada ejercicio.</div></div>
 <h2>Ajustes</h2><div class="card">Apariencia${seg([["auto","Auto"],["light","Día"],["dark","Noche"]],S.theme,"theme")}Unidad (solo cambia la etiqueta)${seg([["kg","kg"],["lb","lb"]],S.unit,"unit")}
 <div class="mut">${cloud==="ok"?"Tus datos se guardan en tu cuenta.":"Tus datos se guardan solo en este navegador."}</div><div class="btns"><button data-a="backup">Copiar respaldo</button><button data-a="restore">Restaurar</button></div></div>
 <div class="card mut">Cómo progresar: no necesitas llegar al fallo; termina cada serie con 1–2 reps en reserva y buena técnica. Sube reps hasta el máximo del rango y recién ahí sube peso. No se avanza en cada sesión y repetir es normal. Si algo duele, detente.</div>`;
}
const ICON={hoy:["Hoy",'<path d="M6 7v10M18 7v10M3 10v4M21 10v4M6 12h12"/>'],prog:["Progreso",'<path d="M4 4v16h16M7 15l4-4 3 3 5-6"/>'],racha:["Racha",'<path d="M12 3c1 4 6 6 6 11a6 6 0 0 1-12 0c0-3 2-4 2-6 2 1 3 2 3 3 1-2 1-5 1-8z"/>'],rut:["Rutina",'<path d="M9 6h11M9 12h11M9 18h11M4 6h.01M4 12h.01M4 18h.01"/>']};
const isDark=()=>{const t=document.documentElement.dataset.theme;return t?t==="dark":matchMedia("(prefers-color-scheme:dark)").matches};
let last="";
function render(){
 const m=$("#app");m.innerHTML={hoy:vHoy,prog:vProg,racha:vRacha,rut:vRut}[tab]();
 const dk=isDark();
 m.querySelector("h1").insertAdjacentHTML("beforeend",`<button class="mode" data-a="mode" aria-label="${dk?"Cambiar a modo claro":"Cambiar a modo noche"}">${dk?"☀️":"🌙"}</button>`);
 if(tab==="hoy")m.insertAdjacentHTML("beforeend",`<p class="mut" style="text-align:center">${cloud==="ok"?"☁️ Guardado en tu cuenta":"📱 Guardado solo en este navegador"}</p>`);
 if(last!==tab){m.style.animation="none";m.offsetWidth;m.style.animation="";scrollTo(0,0);last=tab}
 $("#nav").innerHTML=Object.entries(ICON).map(([k,[t,p]])=>`<button data-a="tab" data-v="${k}" class="${k===tab?"on":""}"><svg viewBox="0 0 24 24">${p}</svg>${t}</button>`).join("");
}
const stepper=(id,label,v,inc)=>`<div class="step"><label for="${id}">${label}</label><button data-a="st" data-id="${id}" data-v="${-inc}" aria-label="Menos">−</button><input id="${id}" type="number" inputmode="decimal" min="0" step="any" value="${v}"><button data-a="st" data-id="${id}" data-v="${inc}" aria-label="Más">+</button></div>`;
let cur={};
function open(h){const s=$("#sheet");s.innerHTML="<div>"+h+"</div>";s.hidden=false}
const close=()=>$("#sheet").hidden=true;
function editSheet(id,d){
 const c=cfg(id),x=logs(id).find(l=>l.d===d),p=d===today()?plan(id):null,prev=logs(id).slice(-1)[0];
 const v=x||p||prev||{w:0,r:c.min,s:c.s};cur={id,d};
 open(`<b>${esc(ex(id).n)}</b><div class="mut">${short(d)}${p?" · objetivo: "+fmt(p):""}. Pon lo que hiciste; en reps, tu serie más baja.</div>${stepper("w","Peso ("+S.unit+")",v.w,c.inc)}${stepper("r","Reps",v.r,1)}${stepper("s","Series",v.s,1)}<textarea id="note" rows="2" maxlength="300" placeholder="Nota: agarre, técnica, asiento…" aria-label="Nota">${esc(x?.note)}</textarea><div class="btns"><button data-a="close">Cancelar</button><button class="p" data-a="savelog">Guardar</button></div>${x?'<div class="btns"><button class="link" data-a="dellog">Borrar este registro</button></div>':""}`);
}
document.addEventListener("click",e=>{
 if(e.target.id==="sheet")return close();
 const b=e.target.closest("[data-a]");if(!b)return;
 const{a,id,v,d}=b.dataset,val=i=>Math.max(0,parseFloat(String($("#"+i).value).replace(",","."))||0);
 if(a==="st"){const i=$("#"+id);i.value=num(Math.max(0,(+i.value||0)+ +v));return}
 if(a==="tab")tab=v;
 if(a==="went"){const on=!S.days.includes(today());setDay(today(),on)}
 if(a==="yes"){const p=plan(id);log(id,{d:today(),w:p.w,r:p.r,s:p.s,note:""})}
 if(a==="edit")return editSheet(id,d||today());
 if(a==="close")return close();
 if(a==="savelog"){const w=val("w"),r=Math.round(val("r")),s=Math.round(val("s"));if(!r||!s)return toast("Pon al menos 1 rep y 1 serie");log(cur.id,{d:cur.d,w,r,s,note:$("#note").value.trim()});close()}
 if(a==="dellog"){L[cur.id]={u:0,list:logs(cur.id).filter(x=>x.d!==cur.d)};save(cur.id);close()}
 if(a==="see"){sel=id;tab="prog"}
 if(a==="metric")metric=v;
 if(a==="goal"){const w=monday(today());if(!S.days.length)S.goals=[{from:"2000-01-03",g:+v}];else S.goals=[...S.goals.filter(x=>x.from!==w),{from:w,g:+v}].sort((a,b)=>a.from<b.from?-1:1);save()}
 if(a==="mon"){const m=date(month+"-15");m.setMonth(m.getMonth()+ +v);month=iso(m).slice(0,7)}
 if(a==="day")setDay(v,!S.days.includes(v));
 const RD=split().find(d=>d.id===rday);
 if(a==="effort"){L[id]={u:0,list:logs(id).map(x=>x.d===today()?{...x,e:v}:x)};save(id)}
 if(a==="hday")hday=v;
 if(a==="rday")rday=v;
 if(a==="newday"){rday="d"+Date.now();split().push({id:rday,name:"Día "+(split().length+1),dow:[],ex:[]});save()}
 if(a==="dow"){const n=+v;RD.dow=RD.dow.includes(n)?RD.dow.filter(x=>x!==n):[...RD.dow,n].sort();save()}
 if(a==="delday"){if(!b.dataset.sure){b.dataset.sure=1;b.textContent="Toca otra vez para eliminar";return}S.split=split().filter(d=>d.id!==rday);rday=null;save()}
 if(a==="up"&&+v>0){const r=RD.ex;[r[v-1],r[v]]=[r[+v],r[v-1]];save()}
 if(a==="addx"){RD.ex.push(id);save();toast("Agregado a "+RD.name)}
 if(a==="custom"){const n=$("#newx").value.trim();if(!n)return toast("Escribe un nombre");if(allEx().some(x=>x.n.toLowerCase()===n.toLowerCase()))return toast("Ya existe en la lista");S.custom.push({id:n,n,g:"Otros"});RD.ex.push(n);save()}
 if(a==="conf"){const c=cfg(id);cur={id};return open(`<b>${esc(ex(id).n)}</b>${stepper("cs","Series",c.s,1)}${stepper("cmin","Reps mín.",c.min,1)}${stepper("cmax","Reps máx.",c.max,1)}${stepper("cinc","Subir de a",c.inc,.5)}<div class="btns"><button data-a="remove">Quitar de este día</button><button class="p" data-a="saveconf">Guardar</button></div>`)}
 if(a==="saveconf"){const mn=Math.max(1,Math.round(val("cmin")));S.cfg[cur.id]={s:Math.max(1,Math.round(val("cs"))),min:mn,max:Math.max(mn,Math.round(val("cmax"))),inc:val("cinc")||2.5};save();close()}
 if(a==="remove"){RD.ex=RD.ex.filter(x=>x!==cur.id);save();close()}
 if(a==="mode"){S.theme=isDark()?"light":"dark";save();theme()}
 if(a==="theme"){S.theme=v;save();theme()}
 if(a==="unit"){S.unit=v;save()}
 if(a==="backup"){const t=JSON.stringify({S,L});const fail=()=>{open(`<b>Copia este texto</b><textarea rows="8" readonly>${esc(t)}</textarea><div class="btns"><button data-a="close">Listo</button></div>`)};try{navigator.clipboard.writeText(t).then(()=>toast("Respaldo copiado"),fail)}catch(x){fail()}return}
 if(a==="restore")return open(`<b>Pega tu respaldo</b><div class="mut">Reemplaza los datos actuales.</div><textarea id="bk" rows="6"></textarea><div class="btns"><button data-a="close">Cancelar</button><button class="p" data-a="dorestore">Restaurar</button></div>`);
 if(a==="dorestore"){try{const o=JSON.parse($("#bk").value);if(!Array.isArray(o.S.routine))throw 0;const old=Object.keys(L);S.split=null;S=Object.assign(S,o.S);const nl=o.L||{};L={};for(const k of new Set([...old,...Object.keys(nl)])){L[k]={u:0,list:nl[k]?.list||[]};save(k)}save();theme();close();toast("Datos restaurados")}catch(x){return toast("Ese texto no es un respaldo válido")}}
 render();
});
document.addEventListener("change",e=>{if(e.target.id==="pick"){sel=e.target.value;render()}
 if(e.target.id==="dname"){const D=split().find(d=>d.id===rday),n=e.target.value.trim();if(D&&n){D.name=n;save();setTimeout(render,150)}}});
readLocal();theme();render();connect();
</script>

</body></html>
