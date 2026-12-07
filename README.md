[index.html](https://github.com/user-attachments/files/35962018/index.html)
<!DOCTYPE html>
<html lang="pt-BR"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Brascord</title>
<meta name="apple-mobile-web-app-capable" content="yes"><meta name="mobile-web-app-capable" content="yes"><meta name="apple-mobile-web-app-title" content="Brascord"><meta name="theme-color" content="#1e1f22">
<style>
:root{--rail:#1e1f22;--side:#2b2d31;--chat:#313338;--hov:#35373c;--act:#404249;--tx:#dbdee1;--hd:#f2f3f5;--mu:#949ba4;--gr:#009c3b;--gr2:#00b34a;--yl:#ffdf00;--bl:#002776;--rd:#da373c;color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-padding-top:env(safe-area-inset-top,0px)}*{box-sizing:border-box}html,body{height:100%;margin:0}
body{background:var(--rail);color:var(--tx);font:15px/1.35 "gg sans","Segoe UI",system-ui,-apple-system,sans-serif;overflow:hidden}
button,input{font:inherit;color:inherit}button{cursor:pointer;border:0;border-radius:4px;background:var(--gr);color:#fff;padding:9px 16px;font-weight:600}
button:hover{background:var(--gr2)}button.g{background:#4e5058}button.g:hover{background:#6d6f78}button.r{background:var(--rd)}button.y{background:var(--yl);color:#1a1a00}
button.ib{background:none;color:var(--mu);padding:6px;border-radius:6px;display:inline-flex}button.ib:hover{background:var(--hov);color:var(--hd)}button.ib.off{color:#f23f43}
input{background:var(--rail);border:0;border-radius:4px;padding:11px;width:100%;outline:0}
#auth{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;padding:16px;z-index:5;overflow:auto}
#auth svg.flag{position:fixed;inset:0;width:100%;height:100%}
.card{position:relative;background:var(--chat);padding:28px;border-radius:6px;width:100%;max-width:440px;box-shadow:0 2px 10px #0006}
.card h1{margin:0 0 6px;font-size:24px;color:var(--hd);text-align:center}.lg{text-align:center;font-weight:800;font-size:30px;margin-bottom:14px;color:var(--hd)}.lg b{color:var(--yl)}
.sub{color:var(--mu);text-align:center;margin:0 0 18px}label{display:block;font-size:12px;font-weight:700;color:var(--mu);text-transform:uppercase;margin:14px 0 8px}
.err{color:#fa777c;font-size:13px;min-height:18px}a{color:#00a8fc;cursor:pointer}
#app{display:none;height:100%;grid-template-columns:72px 240px 1fr auto}
#rail{overflow-y:auto;padding:12px 0;display:flex;flex-direction:column;align-items:center;gap:8px;scrollbar-width:none}
.rw{position:relative;width:72px;display:flex;justify-content:center}.pill{position:absolute;left:0;top:50%;width:4px;height:8px;background:#fff;border-radius:0 4px 4px 0;transform:translateY(-50%);transition:.15s;opacity:0}
.rw:hover .pill{opacity:1;height:20px}.rw.on .pill{opacity:1;height:40px}
.si{width:48px;height:48px;border-radius:50%;background:var(--chat);display:flex;align-items:center;justify-content:center;font-weight:700;font-size:20px;cursor:pointer;transition:.15s;color:var(--hd)}
.rw:hover .si,.rw.on .si{border-radius:16px;background:var(--gr)}.si.ad{color:var(--gr2);font-size:26px}.rw:hover .ad{color:#fff}.sep{width:32px;height:2px;background:var(--chat);border-radius:2px}
#side{background:var(--side);display:flex;flex-direction:column;min-height:0;border-radius:8px 0 0 0}
#sh{height:48px;padding:0 16px;display:flex;align-items:center;justify-content:space-between;font-weight:700;color:var(--hd);box-shadow:0 1px 0 #0003;cursor:pointer;flex:none}#sh:hover{background:var(--hov)}
#chs{flex:1;overflow-y:auto;padding:8px 8px}.cat{font-size:12px;font-weight:700;color:var(--mu);text-transform:uppercase;padding:14px 4px 4px;display:flex;justify-content:space-between;cursor:pointer}.cat:hover{color:var(--hd)}
.ch{display:flex;align-items:center;gap:6px;padding:6px 8px;border-radius:4px;color:var(--mu);cursor:pointer;font-weight:500;margin:1px 0}.ch:hover{background:var(--hov);color:#dbdee1}.ch.on{background:var(--act);color:var(--hd)}
.vu{display:flex;align-items:center;gap:8px;padding:3px 8px 3px 30px;color:var(--mu);font-size:14px}.vu .av{width:22px;height:22px;font-size:11px}
.av{width:40px;height:40px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-weight:700;color:#fff;flex:none;position:relative}
.dot{position:absolute;right:-2px;bottom:-2px;width:12px;height:12px;background:#23a55a;border:3px solid #232428;border-radius:50%}
#vp{background:#232428;border-bottom:1px solid #0004;padding:8px 10px;display:none;align-items:center;gap:8px}#vp b{color:#23a55a;font-size:13px;display:block}#vp span{font-size:12px;color:var(--mu)}
#up{background:#232428;padding:0 8px;height:54px;display:flex;align-items:center;gap:6px;flex:none}#up .u{flex:1;min-width:0;padding:4px;border-radius:4px;cursor:pointer;display:flex;gap:8px;align-items:center}#up .u:hover{background:var(--hov)}
#up .u .av{width:32px;height:32px;font-size:14px}.t1{font-weight:600;font-size:13px;color:var(--hd);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.t2{font-size:11px;color:var(--mu)}
#main{background:var(--chat);display:flex;flex-direction:column;min-width:0;min-height:0}
#top{height:48px;padding:0 12px;display:flex;align-items:center;gap:8px;box-shadow:0 1px 0 #0003;font-weight:700;color:var(--hd);flex:none}
#top .tp{color:var(--mu);font-weight:400;font-size:14px;border-left:1px solid #4e5058;padding-left:10px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}#top .sp{flex:1}.bur{display:none!important}
#msgs{flex:1;overflow-y:auto;padding:0 0 12px}.wel{padding:24px 16px 8px}.wel .ic{width:68px;height:68px;border-radius:50%;background:#41434a;display:flex;align-items:center;justify-content:center;color:#fff;margin-bottom:8px}.wel h2{margin:0;color:var(--hd);font-size:30px}.wel p{color:var(--mu);margin:6px 0 0}
.dv{display:flex;align-items:center;margin:14px 16px 6px;color:var(--mu);font-size:12px;font-weight:600}.dv:before,.dv:after{content:"";flex:1;height:1px;background:#3f4147}.dv span{padding:0 8px}
.m{display:flex;gap:16px;padding:2px 16px 2px 16px;margin-top:16px;position:relative}.m.g{margin-top:0}.m:hover{background:#2e3035}.m .av{margin-top:2px}.m.g .ht{width:40px;flex:none;font-size:11px;color:var(--mu);visibility:hidden;text-align:right;padding-top:4px}.m.g:hover .ht{visibility:visible}
.nm{color:var(--hd);font-weight:600}.t{font-size:12px;color:var(--mu);margin-left:8px}.x{word-break:break-word;white-space:pre-wrap}.mb{min-width:0}
.emb{border-left:4px solid var(--gr);background:#2b2d31;padding:10px 12px;border-radius:0 4px 4px 0;margin-top:4px;max-width:520px}
.tag{background:var(--gr);color:#fff;font-size:10px;font-weight:700;border-radius:3px;padding:1px 5px;margin-left:6px;vertical-align:2px}
.bds{display:inline-flex;gap:2px;margin-left:6px;vertical-align:-1px}
#in{padding:0 16px 24px;flex:none}#ib{background:#383a40;border-radius:8px;display:flex;align-items:center;padding:0 6px}#ib input{background:none;padding:12px 8px}
#stage{flex:1;display:none;flex-direction:column;background:#000;min-height:0}#tiles{flex:1;display:flex;flex-wrap:wrap;gap:10px;padding:14px;align-items:center;justify-content:center;overflow-y:auto}
.tile{background:#1e1f22;border-radius:10px;width:min(260px,44%);aspect-ratio:16/9;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:8px;position:relative;font-weight:600;color:var(--hd);outline:3px solid transparent}.tile.sp{outline-color:#23a55a}.tile .av{width:72px;height:72px;font-size:30px}.tile small{position:absolute;left:8px;bottom:6px;background:#000a;border-radius:4px;padding:2px 6px;font-size:12px}
.tile.big{width:100%;max-width:720px;aspect-ratio:16/9}.tile video{width:100%;height:100%;border-radius:10px;background:#000;object-fit:contain}
#bar{display:flex;justify-content:center;gap:10px;padding:14px;flex-wrap:wrap}#bar button{width:52px;height:52px;border-radius:50%;padding:0;display:flex;align-items:center;justify-content:center;background:#2b2d31}#bar button:hover{background:#404249}#bar .off{background:#fff;color:#111}#bar .lv{background:var(--rd)}#bar .live{background:var(--gr)}
#mem{width:240px;background:var(--side);padding:8px 8px;overflow-y:auto;display:none}#mem .cat{cursor:default}.mr{display:flex;gap:10px;align-items:center;padding:6px 8px;border-radius:4px;cursor:pointer}.mr:hover{background:var(--hov)}.mr .av{width:32px;height:32px;font-size:14px}
#modal{position:fixed;inset:0;background:#000b;display:none;align-items:center;justify-content:center;padding:14px;z-index:9}#modal .card{max-height:92vh;overflow-y:auto;max-width:480px;padding:24px}
.ban{height:90px;margin:-24px -24px 0;background:linear-gradient(120deg,var(--gr),var(--yl) 60%,var(--bl));border-radius:6px 6px 0 0}.pav{width:84px;height:84px;font-size:34px;margin:-42px 0 8px;border:6px solid var(--chat)}
.box{background:var(--rail);border-radius:8px;padding:12px;margin:10px 0}.bg{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin:8px 0}.bg div{background:var(--side);border-radius:8px;padding:8px 2px;text-align:center;font-size:11px}.bg div.lk{opacity:.3;filter:grayscale(1)}.bg i{font-style:normal;font-size:24px;display:block}
.nit{background:linear-gradient(135deg,var(--gr),var(--bl));border-radius:10px;padding:16px;margin:10px 0}.row{display:flex;gap:8px;flex-wrap:wrap;margin-top:10px}
.pf{cursor:pointer}.nm.pf:hover{text-decoration:underline}
#toast{position:fixed;left:50%;bottom:90px;transform:translateX(-50%);background:#111214;border:1px solid #4e5058;padding:10px 16px;border-radius:8px;z-index:20;max-width:90%;display:none;text-align:center}
input[type=color]{height:42px;padding:3px}
#app.mm #mem{display:block}select{background:var(--rail);border:0;border-radius:4px;padding:11px;width:100%;color:inherit}
.xm{display:none}
@media(max-width:999px){#mem{position:fixed;right:0;top:48px;bottom:0;z-index:4;width:min(260px,85vw);box-shadow:-4px 0 16px #000a}.xm{display:block;width:100%;margin-bottom:6px}}
@media(max-width:700px){#app{grid-template-columns:60px 1fr}.rw{width:60px}#side{position:fixed;left:60px;top:0;bottom:0;width:240px;z-index:4;display:none}#app.open #side{display:flex}.bur{display:inline-flex!important}.tile{width:100%}.m{gap:10px}}
</style></head><body>

<div id="auth">
<svg class="flag" viewBox="0 0 720 504" preserveAspectRatio="xMidYMid slice"><rect width="720" height="504" fill="#009c3b"/><polygon points="360,42 678,252 360,462 42,252" fill="#ffdf00"/><circle cx="360" cy="252" r="105" fill="#002776"/><path d="M257 232Q360 200 463 262" stroke="#fff" stroke-width="22" fill="none"/><g fill="#fff"><circle cx="330" cy="285" r="3"/><circle cx="390" cy="300" r="3"/><circle cx="360" cy="270" r="4"/><circle cx="300" cy="260" r="3"/><circle cx="420" cy="270" r="3"/></g></svg>
<div class="card"><div class="lg">Bras<b>cord</b></div><h1 id="at">Bem-vindo de volta!</h1><p class="sub" id="as">Estamos muito animados em te ver novamente!</p>
<label>Nome de usuário</label><input id="u" autocomplete="username"><label>Senha</label><input id="p" type="password" autocomplete="current-password">
<div class="err" id="err"></div><button id="go" style="width:100%;padding:12px;margin-top:6px">Entrar</button>
<p class="mu" style="font-size:13px;color:var(--mu)" id="sw">Precisando de uma conta? <a id="tg">Registre-se</a></p><button class="g" id="inst" style="width:100%;margin-top:6px">📲 Instalar o Brascord</button></div></div>

<div id="app" class="mm"><div id="rail"></div>
<div id="side"><div id="sh"><span id="sn"></span><span id="sa">⌄</span></div><div id="chs"></div>
<div id="vp"><div style="flex:1"><b>Voz conectada</b><span id="vi"></span></div><button class="ib" id="vx" title="Desconectar"></button></div>
<div id="up"><div class="u" id="me"><div class="av" id="mav" style="background:var(--bl)"><i class="dot"></i></div><div style="min-width:0"><div class="t1" id="mnm"></div><div class="t2" id="mst"></div></div></div>
<button class="ib" id="bm"></button><button class="ib" id="bd"></button><button class="ib" id="bg">⚙</button></div></div>
<div id="main"><div id="top"><button class="ib bur" id="bur">☰</button><span id="tic"></span><span id="cn"></span><span class="tp" id="tpc"></span><span class="sp"></span><button class="ib" id="bmem" title="Membros">👥</button></div>
<div id="stage"><div id="tiles"></div><div id="bar"></div></div>
<div id="msgs"></div><div id="in"><div id="ib"><button class="ib" id="bplus"></button><input id="mi" autocomplete="off"><button class="ib" id="bem">😀</button></div></div></div>
<div id="mem"></div></div>
<div id="modal"><div class="card" id="mc"></div></div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
<script>
const $=s=>document.querySelector(s),MES=['Jan','Fev','Mar','Abr','Mai','Jun','Jul','Ago','Set','Out','Nov','Dez'];
const esc=s=>String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const IC={h:'<path d="M5 9h14M4 15h14M10 3L8 21M16 3l-2 18"/>',s:'<path d="M11 5L6 9H2v6h4l5 4zM15.5 8.5a5 5 0 010 7"/>',m:'<rect x="9" y="3" width="6" height="12" rx="3"/><path d="M5 11a7 7 0 0014 0M12 18v3"/>',d:'<path d="M3 18v-6a9 9 0 0118 0v6"/><rect x="3" y="14" width="4" height="6" rx="1"/><rect x="17" y="14" width="4" height="6" rx="1"/>',x:'<path d="M3 4h18v12H3zM8 20h8M12 16v4"/>',p:'<path d="M12 5v14M5 12h14"/>',o:'<path d="M3 15c3-4 15-4 18 0l-3 2-2-2H8l-2 2zM2 2l20 20"/>',v:'<rect x="2" y="6" width="14" height="12" rx="2"/><path d="M16 10l6-3v10l-6-3"/>'};
const ic=(n,z=20)=>'<svg viewBox="0 0 24 24" width="'+z+'" height="'+z+'" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">'+IC[n]+'</svg>';
const PRICE=15,DAY=864e5,Y=new Date().getFullYear();let db={users:{}},me=null,cur={s:'dm',c:'bot'},call=null,muted=false,deaf=false,stream=null,reg=false;
try{db=JSON.parse(localStorage.getItem('bc')||'{"users":{}}')}catch(e){}
const save=()=>{try{localStorage.setItem('bc',JSON.stringify(db))}catch(e){}};
const nowT=()=>new Date().toLocaleTimeString('pt-BR',{hour:'2-digit',minute:'2-digit'});
const key=d=>{d=new Date(d);return 'n-'+d.getFullYear()+'-'+d.getMonth()};
const nitroOn=()=>me.nitroUntil>Date.now()||me.id===OWNER_ID;
const col=u=>{if(u==='Brascord Bot')return'var(--gr)';let h=0;for(const c of u)h=(h*31+c.charCodeAt(0))%360;return'hsl('+h+',55%,42%)'};
const BADGES={novato:{i:'🌱',n:'Novato'},m3:{i:'🥉',n:'3 meses Nitro'},m6:{i:'🥈',n:'6 meses Nitro'},m12:{i:'🏆',n:'1 ano Nitro'}};
for(let y=Y-1;y<=Y+1;y++)for(let m=0;m<12;m++)BADGES['n-'+y+'-'+m]={i:['❄️','🎭','🍂','🌷','🌼','🎪','☀️','🌾','🌸','🎃','🍃','🎄'][m],n:'Nitro '+MES[m]+'/'+y};
$('#bm').innerHTML=ic('m');$('#bd').innerHTML=ic('d');$('#vx').innerHTML=ic('o');$('#bplus').innerHTML=ic('p',22);

// ---- Auth
$('#tg').onclick=()=>{reg=!reg;$('#at').textContent=reg?'Criar uma conta':'Bem-vindo de volta!';$('#as').textContent=reg?'Entre para a maior comunidade do Brasil!':'Estamos muito animados em te ver novamente!';$('#go').textContent=reg?'Continuar':'Entrar';$('#sw').innerHTML=reg?'<a id="tg2">Já tem uma conta?</a>':'Precisando de uma conta? <a id="tg3">Registre-se</a>';$('#sw a').onclick=$('#tg').onclick;$('#err').textContent=''};
function mkUser(n,p){const t=Date.now();return{name:n,pass:p,id:genId(),created:t,nitroUntil:t+30*DAY,badges:['novato',key(t)],
 servers:[{id:'main',name:'Brascord Principal',icon:'🇧🇷',chs:[{id:'bv',n:'boas-vindas',t:'t'},{id:'ge',n:'geral',t:'t'},{id:'me',n:'memes',t:'t'},{id:'v1',n:'Sala de voz 1',t:'v'},{id:'v2',n:'Sala de voz 2',t:'v'}],
 msgs:{bv:[{u:'Brascord Bot',x:'Bem-vindo ao servidor principal do Brascord! Respeite todos e divirta-se 🇧🇷',tm:nowT()}],ge:[],me:[]}}],
 dm:[{u:'Brascord Bot',x:'Bem-vindo ao Brascord, '+n+'! 🎉\nVocê ganhou 1 mês de Nitro grátis e a insígnia Novato 🌱. Depois dele, o Nitro custa R$ '+PRICE+',00/mês.\nJá te coloquei no servidor principal — aproveite!',tm:nowT()}]}}
function login(u){me=u;prep(u);
 if(!u.idMsg){u.idMsg=1;u.dm.push({u:'Brascord Bot',x:'Seu ID Brascord: '+u.id+'\nGuarde esse número: ele identifica você e é com ele que se define o Dono do servidor principal.',tm:nowT()});save()}$('#auth').style.display='none';$('#app').style.display='grid';cur={s:'dm',c:'bot'};if(innerWidth<1000)$('#app').classList.remove('mm');draw()}
$('#go').onclick=()=>{const n=$('#u').value.trim(),p=$('#p').value,k=n.toLowerCase();
 if(reg){if(n.length<3||p.length<4)return $('#err').textContent='Usuário (3+) e senha (4+).';if(db.users[k])return $('#err').textContent='Esse usuário já existe.';const u=mkUser(n,p);db.users[k]=u;save();login(u)}
 else{const u=db.users[k];if(!u||u.pass!==p)return $('#err').textContent='Login ou senha inválidos.';login(u)}};
document.addEventListener('keydown',e=>{if(e.key==='Enter'&&$('#auth').style.display!=='none')$('#go').click()});

// ---- Desenho
const srv=id=>me.servers.find(s=>s.id===(id||cur.s)),chn=()=>srv().chs.find(c=>c.id===cur.c);
function draw(){
 $('#rail').innerHTML='<div class="rw '+(cur.s==='dm'?'on':'')+'" data-s="dm"><b class="pill"></b><div class="si" style="font-size:16px;font-weight:800">DM</div></div><div class="sep"></div>'+me.servers.map(s=>'<div class="rw '+(cur.s===s.id?'on':'')+'" data-s="'+s.id+'" title="'+esc(s.name)+'"><b class="pill"></b><div class="si">'+esc(s.icon)+'</div></div>').join('')+'<div class="rw" data-s="new"><b class="pill"></b><div class="si ad">＋</div></div>'+(isAdmin()?'<div class="rw" data-s="panel"><b class="pill"></b><div class="si ad" style="font-size:20px">🛡</div></div>':'');
 $('#rail').querySelectorAll('.rw').forEach(e=>e.onclick=()=>{const s=e.dataset.s;if(s==='new')return newServer();if(s==='panel')return panel();cur={s,c:s==='dm'?'bot':srv(s).chs.find(c=>c.t==='t').id};$('#app').classList.remove('open');draw()});
 if(cur.s==='dm'){$('#sn').textContent='Encontre uma conversa';$('#sa').textContent='';$('#chs').innerHTML='<div class="ch" id="bn">💎 Nitro</div><div class="cat">Mensagens diretas</div><div class="ch on"><div class="av" style="width:32px;height:32px;background:var(--gr);font-size:14px">🇧🇷</div><span>Brascord Bot</span><span class="tag">BOT</span></div>';$('#bn').onclick=nitro}
 else{const s=srv();$('#sn').textContent=s.name;$('#sa').textContent='⌄';
  const row=c=>'<div class="ch '+(cur.c===c.id?'on':'')+'" data-c="'+c.id+'">'+ic(c.t==='v'?'s':'h',18)+'<span>'+esc(c.n)+'</span></div>'+(c.t==='v'&&call&&call.c===c.id?'<div class="vu"><div class="av" style="background:var(--bl)">'+me.name[0].toUpperCase()+'</div>'+esc(me.name)+'</div><div class="vu"><div class="av" style="background:var(--gr)">🇧🇷</div>Brascord Bot</div>':'');
  $('#chs').innerHTML='<div class="cat">⌄ Canais de texto</div>'+s.chs.filter(c=>c.t==='t').map(row).join('')+'<div class="cat">⌄ Canais de voz</div>'+s.chs.filter(c=>c.t==='v').map(row).join('');
  $('#chs').querySelectorAll('.ch').forEach(e=>e.onclick=()=>{const c=s.chs.find(x=>x.id===e.dataset.c);cur.c=c.id;if(c.t==='v'){if(!can('voice',s)){cur.c=s.chs.find(x=>x.t==='t').id;draw();return toast('Sem permissão para entrar na voz.')}if(!call)startMic();call={s:s.id,c:c.id}}$('#app').classList.remove('open');draw()})}
 $('#mav').setAttribute('style',avSt(me.name));$('#mav').innerHTML=avTx(me.name)+'<i class="dot"></i>';
 $('#mnm').textContent=me.name;$('#mst').textContent=nitroOn()?'💎 Nitro ativo':'Online';
 $('#vp').style.display=call?'flex':'none';if(call)$('#vi').textContent=srv(call.s).chs.find(c=>c.id===call.c).n+' / '+srv(call.s).name;
 $('#bm').className='ib'+(muted?' off':'');$('#bd').className='ib'+(deaf?' off':'');
 const vc=cur.s!=='dm'&&chn().t==='v';$('#stage').style.display=vc?'flex':'none';$('#msgs').style.display=vc?'none':'';$('#in').style.display=vc?'none':'';
 $('#tic').innerHTML=cur.s==='dm'?'@':ic(vc?'s':'h',22);$('#cn').textContent=cur.s==='dm'?'Brascord Bot':chn().n;$('#tpc').textContent=cur.s==='dm'?'':(vc?'':'Bem-vindo ao '+srv().name);
 $('#mi').placeholder='Conversar em '+(cur.s==='dm'?'@Brascord Bot':'#'+chn().n);$('#bmem').style.display=cur.s==='dm'?'none':'';
 setMic();members();if(vc)stg();else msgs()}
function members(){$('#mem').innerHTML='<div class="cat">Online — 2</div><div class="mr"><div class="av" style="background:var(--gr)">🇧🇷<i class="dot"></i></div><span>Brascord Bot</span><span class="tag">BOT</span></div><div class="mr"><div class="av" style="background:var(--bl)">'+esc(me.name[0].toUpperCase())+'<i class="dot"></i></div><span>'+esc(me.name)+(nitroOn()?' 💎':'')+'</span></div>'}
function msgs(){if(cur.s==='dm'&&cur.c==='friends')return friendsView();const l=cur.s==='dm'?dmMsgs():(srv().msgs[cur.c]=srv().msgs[cur.c]||[]);let p=null;
 let h=cur.s==='dm'?dmWel():'<div class="wel"><div class="ic">'+ic('h',38)+'</div><h2>Bem-vindo ao #'+esc(chn().n)+'!</h2><p>Este é o começo do canal #'+esc(chn().n)+'.</p></div>';
 h+='<div class="dv"><span>Hoje</span></div>';
 l.forEach(m=>{const g=p&&p.u===m.u;p=m;const bot=m.u==='Brascord Bot',mine=m.u===me.name;
  h+='<div class="m'+(g?' g':'')+'">'+(g?'<span class="ht">'+m.tm+'</span>':'<div class="av pf" data-u="'+esc(m.u)+'" style="'+avSt(m.u)+'">'+avTx(m.u)+'</div>')+'<div class="mb">'+(g?'':'<div><span class="nm pf" data-u="'+esc(m.u)+'" style="color:'+(bot?'#3ddc84':(mine&&nitroOn()&&me.color)||'')+'">'+esc(m.u)+'</span>'+(bot?'<span class="tag">BOT ✓</span>':'')+(mine?'<span class="bds">'+me.badges.slice(-3).map(b=>BADGES[b]?'<span title="'+BADGES[b].n+'">'+BADGES[b].i+'</span>':'').join('')+'</span>':'')+'<span class="t">Hoje às '+m.tm+'</span></div>')+'<div class="x'+(bot?' emb':'')+'">'+esc(m.x)+'</div>'+(m.inv?'<div class="emb">📨 Convite para <b>'+esc(m.sn)+'</b><div class="row"><button data-inv="'+m.inv+'">Entrar</button></div></div>':'')+'</div></div>'});
 $('#msgs').innerHTML=h;$('#msgs').scrollTop=1e9}
$('#mi').onkeydown=e=>{if(e.key!=='Enter'||!e.target.value.trim())return;const m={u:me.name,x:e.target.value.trim(),tm:nowT()};e.target.value='';
 if(cur.s==='dm'){me.dm.push(m);setTimeout(()=>{me.dm.push({u:'Brascord Bot',x:'Sou só um bot de boas-vindas 🤖 Toque no seu nome embaixo para ver perfil e insígnias, ou em 💎 Nitro!',tm:nowT()});save();if(cur.s==='dm')msgs()},700)}
 else srv().msgs[cur.c].push(m);save();msgs()};
$('#bem').onclick=()=>{$('#mi').value+='🇧🇷';$('#mi').focus()};$('#bplus').onclick=()=>alert('Envio de arquivos virá com o servidor de verdade.');
$('#bur').onclick=()=>$('#app').classList.toggle('open');$('#bmem').onclick=()=>$('#app').classList.toggle('mm');

// ---- Voz / tela
function stg(){const sp=!muted&&!deaf;
 $('#tiles').innerHTML=(stream?'<div class="tile big" id="sv"></div>':'')+'<div class="tile '+(sp?'sp':'')+'"><div class="av" style="background:var(--bl)">'+esc(me.name[0].toUpperCase())+'</div><small>'+esc(me.name)+(muted?' 🔇':'')+'</small></div><div class="tile"><div class="av" style="background:var(--gr)">🇧🇷</div><small>Brascord Bot</small></div>';
 if(stream){const v=document.createElement('video');v.autoplay=v.muted=v.playsInline=true;v.srcObject=stream;$('#sv').appendChild(v)}
 $('#bar').innerHTML='<button id="s1" class="'+(muted?'off':'')+'">'+ic('m',22)+'</button><button id="s2" class="'+(deaf?'off':'')+'">'+ic('d',22)+'</button><button id="s3" class="'+(stream?'live':'')+'" title="Transmitir tela">'+ic('x',22)+'</button><button id="s4" class="lv">'+ic('o',22)+'</button>';
 $('#s1').onclick=tm;$('#s2').onclick=td;$('#s3').onclick=share;$('#s4').onclick=leave}
const tm=()=>{muted=!muted;draw()},td=()=>{deaf=!deaf;if(deaf)muted=true;draw()};$('#bm').onclick=tm;$('#bd').onclick=td;
function endShare(){if(stream){stream.getTracks().forEach(t=>t.stop());stream=null}}
function leave(){call=null;endShare();cur.c=srv().chs.find(c=>c.t==='t').id;draw()}$('#vx').onclick=()=>{endShare();call=null;draw()};
async function share(){if(stream){endShare();return draw()}
 try{stream=await navigator.mediaDevices.getDisplayMedia({video:true});stream.getVideoTracks()[0].onended=()=>{stream=null;draw()};draw()}
 catch(e){alert('O navegador bloqueou a transmissão de tela aqui. No computador, abra o link direto no Chrome/Edge.')}}

// ---- Modais
const modal=h=>{$('#mc').onclick=null;$('#mc').innerHTML=h;$('#modal').style.display='flex'},close=()=>{$('#modal').style.display='none'};$('#modal').onclick=e=>{if(e.target.id==='modal')close()};
function newServer(){modal('<h1>Crie seu servidor</h1><p class="sub">Seu servidor é onde você e seus amigos se reúnem.</p><label>Nome do servidor</label><input id="ns" placeholder="Servidor do '+esc(me.name)+'"><label>Ícone (emoji)</label><input id="ni" maxlength="2" placeholder="⚽"><div class="row"><button class="g" id="cl">Voltar</button><button id="ok">Criar</button></div>');
 $('#cl').onclick=close;$('#ok').onclick=()=>{const n=$('#ns').value.trim()||'Servidor do '+me.name,id='s'+Date.now();
  me.servers.push({id,name:n,icon:$('#ni').value||n[0].toUpperCase(),chs:[{id:'g'+id,n:'geral',t:'t'},{id:'v'+id,n:'Voz',t:'v'}],msgs:{['g'+id]:[]}});cur={s:id,c:'g'+id};save();close();draw()}}
$('#sh').onclick=()=>{if(cur.s==='dm')return;const s=srv();if(s.id==='main'&&!isOwner()){modal('<h1>🔒 Apenas o Dono</h1><p class="sub">Só o Dono do Brascord pode configurar o servidor principal.</p><div class="row"><button class="g" id="cl">Fechar</button></div>');return $('#cl').onclick=close}modal('<h1>Configurações do servidor</h1><label>Nome</label><input id="rn" value="'+esc(s.name)+'"><div class="row"><button id="sv">Salvar</button></div><label>Novo canal</label><input id="cn2" placeholder="nome-do-canal"><div class="row"><button class="g" id="at2">+ Texto</button><button class="g" id="av">+ Voz</button></div>'+(s.id!=='main'?'<div class="row"><button class="r" id="dl">Excluir servidor</button></div>':'')+'<div class="row"><button class="g" id="cl">Fechar</button></div>');
 $('#cl').onclick=close;$('#sv').onclick=()=>{s.name=$('#rn').value.trim()||s.name;save();close();draw()};
 const add=t=>{const n=$('#cn2').value.trim().toLowerCase().replace(/\s+/g,'-');if(!n)return;const id='c'+Date.now();s.chs.push({id,n,t});s.msgs[id]=[];save();close();draw()};$('#at2').onclick=()=>add('t');$('#av').onclick=()=>add('v');
 if($('#dl'))$('#dl').onclick=()=>{me.servers=me.servers.filter(x=>x!==s);cur={s:'dm',c:'bot'};call=null;save();close();draw()}};
function pay(){const base=Math.max(Date.now(),me.nitroUntil);me.nitroUntil=base+30*DAY;me.paid=1;const k=key(Date.now());if(!me.badges.includes(k))me.badges.push(k);
 const c=me.badges.filter(b=>b.startsWith('n-')).length;[[3,'m3'],[6,'m6'],[12,'m12']].forEach(([n,id])=>{if(c>=n&&!me.badges.includes(id))me.badges.push(id)});
 me.dm.push({u:'Brascord Bot',x:'Obrigado por assinar o Nitro! 💎 Nova insígnia: '+BADGES[k].n,tm:nowT()});save();close();draw()}
function nitro(){modal('<h1>💎 Brascord Nitro</h1><div class="nit"><b style="font-size:20px">R$ '+PRICE+',00/mês</b><br>'+(nitroOn()?'Ativo até '+new Date(me.nitroUntil).toLocaleDateString('pt-BR')+(me.paid?'':' — mês grátis de Novato!'):'Seu Nitro expirou. Assine para voltar!')+'<div class="row"><button class="y" id="pay">'+(nitroOn()?'Renovar +1 mês':'Assinar')+'</button></div></div>'+
 '<div class="box">✔ Transmissão de tela em alta qualidade<br>✔ Emojis e figurinhas em qualquer servidor<br>✔ Upload de arquivos maiores<br>✔ Banner e perfil personalizados<br>✔ Insígnia nova a cada mês assinado</div><b>Coleção '+Y+'</b><div class="bg">'+MES.map((n,m)=>{const k='n-'+Y+'-'+m;return'<div class="'+(me.badges.includes(k)?'':'lk')+'"><i>'+BADGES[k].i+'</i>'+n+'</div>'}).join('')+'</div><p class="sub" style="font-size:12px">Marcos: 3, 6 e 12 meses dão insígnias especiais. Pagamento por Pix, confirmado pelo Dono.</p><div class="row"><button class="g" id="cl">Fechar</button></div>');
 $('#cl').onclick=close;$('#pay').onclick=pixModal}
$('#me').onclick=()=>{modal('<div class="ban"></div><div class="av pav" style="background:var(--bl)">'+esc(me.name[0].toUpperCase())+'<i class="dot" style="width:22px;height:22px"></i></div><h1 style="text-align:left;margin:0">'+esc(me.name)+'</h1><div class="t2">Membro desde '+new Date(me.created).toLocaleDateString('pt-BR')+'</div><div class="box"><b>INSÍGNIAS</b><div class="bg">'+me.badges.map(b=>BADGES[b]?'<div><i>'+BADGES[b].i+'</i>'+BADGES[b].n+'</div>':'').join('')+'</div></div><div class="row"><button class="y" id="nt">💎 Nitro</button><button class="g" id="cl">Fechar</button><button class="r" id="lo">Sair da conta</button></div>');
 $('#cl').onclick=close;$('#nt').onclick=nitro;$('#lo').onclick=()=>location.reload()};
$('#bg').onclick=nitro;
// ---- v4: conta do Dono, painel, admins, bans, cargos, entrada/saída
const OWNER_NAME='dono',OWNER_HASH='7f64db43ac82376ffed87993edb880a96aaf008939b46e25e4e747f0c700dbe5',RES=['dono','admin','brascord','brascord bot'];
const sha=async t=>{const b=await crypto.subtle.digest('SHA-256',new TextEncoder().encode(t));return[...new Uint8Array(b)].map(x=>x.toString(16).padStart(2,'0')).join('')};
BADGES.admin={i:'🛡',n:'Admin'};
const PERMS=[['admin','Administrador'],['manage','Gerenciar servidor'],['chan','Gerenciar canais'],['roles','Gerenciar cargos'],['kick','Expulsar membros'],['ban','Banir membros'],['msg','Enviar mensagens'],['voice','Conectar na voz'],['screen','Transmitir tela']];
const isAdm=id=>id===OWNER_ID||(db.admins||[]).includes(id),isAdmin=()=>isAdm(me.id),nitroU=u=>u.nitroUntil>Date.now()||u.id===OWNER_ID;
const findU=id=>Object.values(db.users).find(u=>u.id===id);
const defRoles=()=>[{id:'r_dono',n:'Dono',color:'#f0b232',perms:{admin:1}},{id:'r_adm',n:'Admin',color:'#5865f2',perms:{manage:1,chan:1,roles:1,kick:1,ban:1}},{id:'r_mem',n:'Membro',color:'#3ba55d',perms:{}}];
const defMain=()=>({id:'main',name:'Brascord Principal',icon:'🇧🇷',owner:OWNER_ID,chs:[{id:'bv',n:'boas-vindas',t:'t'},{id:'ge',n:'geral',t:'t'},{id:'me',n:'memes',t:'t'},{id:'v1',n:'Sala de voz 1',t:'v'},{id:'v2',n:'Sala de voz 2',t:'v'}],msgs:{bv:[{u:'Brascord Bot',x:'Bem-vindo ao servidor principal do Brascord! Respeite todos e divirta-se 🇧🇷',tm:nowT()}],ge:[],me:[]},cfg:{join:{on:1,ch:'bv',msg:'👋 {user} entrou no Brascord! Seja bem-vindo(a) 🇧🇷'},leave:{on:1,ch:'ge',msg:'{user} saiu do servidor.'}}});
function ens(s){s.roles=s.roles||[];s.mroles=s.mroles||{};s.members=s.members||[];s.inv=s.inv||Math.random().toString(36).slice(2,10).padEnd(8,'x');s.bans=s.bans||[];s.out=s.out||[];s.everyone=s.everyone||{msg:1,voice:1,screen:1};
 s.cfg=s.cfg||{join:{on:0,ch:'',msg:'👋 {user} entrou no servidor!'},leave:{on:0,ch:'',msg:'{user} saiu do servidor.'}};if(s.id==='main'&&!s.roles.length)s.roles=defRoles();if(!s.owner)s.owner=s.id==='main'?OWNER_ID:me.id;return s}
function prep(u){if(!u.id)u.id=genId();if(u.id===OWNER_ID&&u.name.toLowerCase()!==OWNER_NAME)u.id=genId();
 db.gbans=db.gbans||{};db.admins=db.admins||[];db.bsrv=db.bsrv||[];db.dm=db.dm||{};db.srvs=db.srvs||{};u.friends=u.friends||[];
 if(!db.main)db.main=Object.values(db.users).map(x=>(x.servers||[]).find(v=>v.id==='main')).find(Boolean)||defMain();ens(db.main);
 const i=u.servers.findIndex(v=>v.id==='main');if(i<0)u.servers.unshift(db.main);else u.servers[i]=db.main;
 u.servers=u.servers.map(v=>v.id==='main'?v:(db.srvs[v.id]=db.srvs[v.id]||v));u.servers=u.servers.filter(v=>!db.bsrv.includes(v.id)&&!(v.bans||[]).includes(u.id));u.servers.forEach(ens);
 db.main.out=db.main.out.filter(x=>x!==u.id);if(!u.joined){u.joined=1;post(db.main,'join',u.name)}save()}
function post(s,k,n){const c=s.cfg&&s.cfg[k];if(c&&c.on&&s.msgs[c.ch])s.msgs[c.ch].push({u:'Brascord Bot',x:c.msg.replace(/\{user\}/g,n),tm:nowT()})}
function rolesOf(s,id){const a=new Set(s.mroles[id]||[]);if(s.id==='main'){if(id===OWNER_ID)a.add('r_dono');if((db.admins||[]).includes(id))a.add('r_adm')}return s.roles.filter(r=>a.has(r.id))}
function can(p,s){s=s||srv();if(me.id===OWNER_ID||s.owner===me.id)return true;const r=rolesOf(s,me.id);if(r.some(x=>x.perms.admin||x.perms[p]))return true;return !!s.everyone[p]}
function membersOf(s){if(s.id!=='main')return[s.owner].concat(s.members||[]).map(findU).filter(Boolean);return Object.values(db.users).filter(u=>!s.bans.includes(u.id)&&!s.out.includes(u.id)&&!(db.gbans||{})[u.id])}
function members(){if(cur.s==='dm'){$('#mem').style.display='none';return}$('#mem').style.display='';const s=srv(),g={};
 membersOf(s).forEach(u=>{const r=rolesOf(s,u.id)[0],k=r?r.id:'on';(g[k]=g[k]||[]).push(u)});
 const row=(n,x,c)=>'<div class="mr pf" data-u="'+esc(n)+'"><div class="av" style="'+avSt(n)+'">'+avTx(n)+'<i class="dot"></i></div><span style="'+(c?'color:'+c:'')+'">'+esc(n)+'</span>'+x+'</div>';
 let h='';s.roles.forEach(r=>{if(g[r.id])h+='<div class="cat">'+esc(r.n)+' — '+g[r.id].length+'</div>'+g[r.id].map(u=>row(u.name,u.id===OWNER_ID?' 👑':nitroU(u)?' 💎':'',r.color)).join('')});
 if(g.on)h+='<div class="cat">Online — '+g.on.length+'</div>'+g.on.map(u=>row(u.name,nitroU(u)?' 💎':'')).join('');
 $('#mem').innerHTML='<button class="g xm" id="mx">✕ Fechar lista</button>'+h+'<div class="cat">Bots — 1</div>'+row('Brascord Bot','<span class="tag">BOT ✓</span>')}
// login (Dono tem login próprio)
$('#go').onclick=async()=>{const n=$('#u').value.trim(),p=$('#p').value,k=n.toLowerCase(),er=t=>$('#err').textContent=t;
 if(reg){if(n.length<3||p.length<4)return er('Usuário (3+) e senha (4+).');if(db.users[k]||RES.includes(k))return er('Esse usuário já existe.');const u=mkUser(n,p);db.users[k]=u;save();return login(u)}
 if(k===OWNER_NAME){let h='';try{h=await sha(k+':'+p)}catch(e){}if(h!==OWNER_HASH)return er('Login ou senha inválidos.');
  let u=db.users[k];if(!u){u=mkUser('Dono','');u.pass=null;db.users[k]=u}u.id=OWNER_ID;return login(u)}
 const u=db.users[k];if(!u||u.pass!==p)return er('Login ou senha inválidos.');const b=(db.gbans||{})[u.id];if(b)return er('🔨 Conta banida do Brascord. Motivo: '+(b.why||'não informado'));login(u)};
// mensagens com permissão
$('#mi').onkeydown=e=>{if(e.key!=='Enter'||!e.target.value.trim())return;if(cur.s!=='dm'&&!can('msg'))return toast('Você não tem permissão para enviar mensagens.');
 const m={u:me.name,x:e.target.value.trim(),tm:nowT()};e.target.value='';
 if(cur.s==='dm'){me.dm.push(m);setTimeout(()=>{me.dm.push({u:'Brascord Bot',x:'Sou só um bot de boas-vindas 🤖',tm:nowT()});save();if(cur.s==='dm')msgs()},700)}else srv().msgs[cur.c].push(m);save();msgs()};
async function share(){if(stream){endShare();return draw()}if(!can('screen',srv(call?call.s:cur.s)))return toast('Sem permissão para transmitir tela.');
 try{stream=await navigator.mediaDevices.getDisplayMedia({video:true});stream.getVideoTracks()[0].onended=()=>{stream=null;draw()};draw()}catch(e){toast('O navegador bloqueou a transmissão de tela aqui. No computador, abra o link direto.')}}
function newServer(){modal('<h1>Crie seu servidor</h1><label>Nome</label><input id="ns" placeholder="Servidor do '+esc(me.name)+'"><label>Ícone (emoji)</label><input id="ni" maxlength="2" placeholder="⚽"><div class="row"><button class="g" id="cl">Voltar</button><button id="ok">Criar</button></div><label>Ou entre com um convite</label><input id="ic" placeholder="código ou link do convite"><div class="row"><button class="y" id="jn">Entrar</button></div>');$('#jn').onclick=()=>joinInv($('#ic').value);
 $('#cl').onclick=close;$('#ok').onclick=()=>{const n=$('#ns').value.trim()||'Servidor do '+me.name,id='s'+Date.now(),g='g'+id;
  const v=ens({id,name:n,icon:$('#ni').value||n[0].toUpperCase(),owner:me.id,chs:[{id:g,n:'geral',t:'t'},{id:'v'+id,n:'Voz',t:'v'}],msgs:{[g]:[]}});db.srvs[id]=v;me.servers.push(v);cur={s:id,c:g};save();close();draw()}}
// perfil de qualquer pessoa
function profile0(n){const m=n===me.name,bot=n==='Brascord Bot',u=bot?null:U(n);if(!bot&&!u)return;const nt=u&&nitroU(u),c1=nt&&u.color||'#009c3b',c2=nt&&u.color2||'#002776';
 const ban=u&&u.banner?'background:url('+u.banner+') center/cover':'background:linear-gradient(120deg,'+c1+','+c2+')';
 const bd=u?u.badges.concat(u.id===OWNER_ID?['dono']:[],isAdm(u.id)&&u.id!==OWNER_ID?['admin']:[]):[];
 let h='<div class="ban" style="'+ban+'"></div><div class="av pav" style="'+avSt(n)+'">'+avTx(n)+'<i class="dot" style="width:22px;height:22px"></i></div><h1 style="text-align:left;margin:0;'+(nt&&u.color?'color:'+c1:'')+'">'+esc(n)+(bot?' <span class="tag">BOT ✓</span>':'')+'</h1><div class="t2">'+(u?'Membro desde '+new Date(u.created).toLocaleDateString('pt-BR'):'Bot oficial do Brascord')+'</div>';
 if(nt&&u.bio)h+='<div class="box">'+esc(u.bio)+'</div>';
 h+='<div class="box"><b>ID DO USUÁRIO</b><div style="user-select:all;font-family:monospace;margin-top:4px;word-break:break-all">'+(bot?'000000000000000001':u.id)+'</div><div class="row"><button class="g" id="cp">Copiar ID</button></div></div>';
 if(u&&cur.s!=='dm'){const rs=rolesOf(srv(),u.id);h+='<div class="box"><b>CARGOS</b><div style="margin-top:6px">'+(rs.length?rs.map(r=>'<span style="color:'+r.color+'">● '+esc(r.n)+'</span>').join(' &nbsp; '):'Sem cargos')+'</div></div>'}
 if(bd.length)h+='<div class="box"><b>INSÍGNIAS</b><div class="bg">'+bd.map(b=>BADGES[b]?'<div><i>'+BADGES[b].i+'</i>'+BADGES[b].n+'</div>':'').join('')+'</div></div>';
 if(m){h+='<div class="row"><button class="g" id="pa">🖼 Trocar avatar</button><button class="g" id="pb">🎨 Trocar banner</button></div>';
  h+=nt?'<div class="box"><b>💎 PERSONALIZAÇÃO NITRO</b><label>Cor do perfil</label><input type="color" id="k1" value="'+c1+'"><label>Segunda cor (gradiente)</label><input type="color" id="k2" value="'+c2+'"><label>Biografia</label><input id="bio" maxlength="120" value="'+esc(me.bio||'')+'"><div class="row"><button id="sc">Salvar</button></div></div>':'<div class="box">🔒 Cor do perfil, gradiente e biografia são exclusivos do Nitro.<div class="row"><button class="y" id="nt">💎 Ver Nitro</button></div></div>';
  h+='<div class="row"><button class="g" id="cl">Fechar</button><button class="r" id="lo">Sair da conta</button></div>'}
 else{h+='<div class="row">'+(u&&isAdmin()&&!isAdm(u.id)?'<button class="r" id="gb">🔨 Banir do Brascord</button>':'')+'<button class="g" id="cl">Fechar</button></div>'}
 modal(h);$('#cl').onclick=close;
 $('#cp').onclick=()=>{const id=bot?'000000000000000001':u.id;try{navigator.clipboard.writeText(id).then(()=>toast('ID copiado!'),()=>toast('Toque e segure o número para copiar.'))}catch(e){toast('Toque e segure o número para copiar.')}};
 if($('#gb'))$('#gb').onclick=()=>{gban(u.id,'Banido pelo perfil');close()};
 if(m){$('#pa').onclick=()=>pick('avatar');$('#pb').onclick=()=>pick('banner');$('#lo').onclick=()=>location.reload();
  if($('#nt'))$('#nt').onclick=nitro;if($('#sc'))$('#sc').onclick=()=>{me.color=$('#k1').value;me.color2=$('#k2').value;me.bio=$('#bio').value.trim();save();draw();profile(me.name)}}}
// ações globais
function gban(id,why){if(!/^\d{10,22}$/.test(id))return toast('ID inválido.');if(id===OWNER_ID)return toast('Não dá para banir o Dono.');if(isAdm(id)&&!isOwner())return toast('Só o Dono bane admins.');
 db.gbans[id]={why:why||'',by:me.name,at:Date.now()};db.admins=db.admins.filter(x=>x!==id);save();toast('ID '+id+' banido do Brascord.');draw()}
function delSrv(id,ban){if(id==='main')return toast('O servidor principal não pode ser apagado.');Object.values(db.users).forEach(u=>{u.servers=u.servers.filter(v=>v.id!==id)});delete db.srvs[id];if(ban)db.bsrv.push(id);if(cur.s===id){cur={s:'dm',c:'bot'};call=null}save();draw();toast(ban?'Servidor banido globalmente.':'Servidor apagado.')}
function giveNitro(id,d){const u=findU(id);if(!u)return toast('ID não encontrado neste navegador.');u.nitroUntil=Math.max(Date.now(),u.nitroUntil||0)+d*DAY;const k=key(Date.now());if(!u.badges.includes(k))u.badges.push(k);
 u.dm.push({u:'Brascord Bot',x:'🎁 O Dono te deu '+d+' dias de Nitro! 💎',tm:nowT()});save();draw();toast('Nitro entregue para '+u.name+'.')}
function panel(t){const own=isOwner();t=t||'ban';const T=[['ban','🔨 Banimentos'],['srv','🗂 Servidores']].concat(own?[['adm','🛡 Admins'],['nit','💎 Nitro'],['pix','💰 Pix'],['acc','👥 Contas']]:[]);
 const nm=id=>{const u=findU(id);return u?esc(u.name)+' · ':''};
 let h='<h1>'+(own?'👑 Painel do Dono':'🛡 Painel de Admin')+'</h1><div class="row" style="margin:0 0 8px">'+T.map(x=>'<button class="'+(x[0]===t?'':'g')+'" data-t="'+x[0]+'">'+x[1]+'</button>').join('')+'</div>';
 if(t==='ban')h+='<label>ID do usuário</label><input id="pid" inputmode="numeric"><label>Motivo</label><input id="prs"><div class="row"><button class="r" id="b1">Banir do Brascord</button></div><label>Banidos</label>'+(Object.keys(db.gbans).map(id=>'<div class="box">'+nm(id)+id+'<div class="t2">'+esc(db.gbans[id].why||'sem motivo')+'</div><div class="row"><button class="g" data-un="'+id+'">Desbanir</button></div></div>').join('')||'<p class="sub">Ninguém banido.</p>');
 if(t==='srv'){const all={};Object.values(db.users).forEach(u=>u.servers.forEach(v=>all[v.id]=v));h+=Object.values(all).map(v=>'<div class="box"><b>'+esc(v.icon)+' '+esc(v.name)+'</b><div class="t2">Dono: '+(nm(v.owner).slice(0,-3)||v.owner)+'</div>'+(v.id==='main'?'<div class="t2">Protegido</div>':'<div class="row"><button class="r" data-ds="'+v.id+'">Apagar</button><button class="g" data-bs="'+v.id+'">Banir servidor</button></div>')+'</div>').join('')}
 if(t==='adm'&&own)h+='<label>ID para promover a Admin</label><input id="pid" inputmode="numeric"><div class="row"><button id="a1">Adicionar admin</button></div><label>Admins</label>'+(db.admins.map(id=>'<div class="box">'+nm(id)+id+'<div class="row"><button class="g" data-ra="'+id+'">Remover</button></div></div>').join('')||'<p class="sub">Nenhum admin.</p>');
 if(t==='nit'&&own)h+='<label>ID do usuário</label><input id="pid" inputmode="numeric"><label>Dias de Nitro</label><input id="pd" value="30" inputmode="numeric"><div class="row"><button class="y" id="n1">💎 Dar Nitro</button><button class="g" id="n2">Remover Nitro</button></div>';
 if(t==='pix'&&own)h+=((db.pix||[]).map(p=>'<div class="box"><b>'+esc(p.name)+'</b><div class="t2">ID '+p.uid+' · R$ '+PRICE+',00</div><div class="row"><button data-pc="'+p.at+'">Confirmar +30 dias</button><button class="g" data-pr="'+p.at+'">Recusar</button></div></div>').join('')||'<p class="sub">Nenhum pagamento pendente.</p>');
 if(t==='acc'&&own)h+=Object.values(db.users).map(u=>'<div class="box"><b>'+esc(u.name)+'</b> '+(isAdm(u.id)?'🛡':'')+(db.gbans[u.id]?' 🔨':'')+(nitroU(u)?' 💎':'')+'<div class="t2" style="user-select:all">'+u.id+'</div></div>').join('');
 modal(h+'<div class="row"><button class="g" id="cl">Fechar</button></div>');
 $('#mc').onclick=e=>{const b=e.target.closest('button');if(!b)return;const d=b.dataset,v=id=>($('#pid')||{}).value.trim();
  if(b.id==='cl')return close();if(d.t)return panel(d.t);
  if(b.id==='b1'){gban(v(),$('#prs').value);return panel('ban')}if(d.un){delete db.gbans[d.un];save();return panel('ban')}
  if(d.pc||d.pr){const k=d.pc||d.pr,p=(db.pix||[]).find(x=>String(x.at)===k);if(p){db.pix=db.pix.filter(x=>x!==p);const u=findU(p.uid);if(d.pc){if(u)u.paid=1;giveNitro(p.uid,30)}else{if(u)u.dm.push({u:'Brascord Bot',x:'❌ Seu pagamento Pix não foi confirmado.',tm:nowT()});save()}}return panel('pix')}if(d.ds){delSrv(d.ds,0);return panel('srv')}if(d.bs){delSrv(d.bs,1);return panel('srv')}
  if(b.id==='a1'){const id=v();if(!/^\d{10,22}$/.test(id))return toast('ID inválido.');if(!db.admins.includes(id))db.admins.push(id);save();draw();return panel('adm')}
  if(d.ra){db.admins=db.admins.filter(x=>x!==d.ra);save();draw();return panel('adm')}
  if(b.id==='n1')return giveNitro(v(),parseInt($('#pd').value)||30);
  if(b.id==='n2'){const u=findU(v());if(!u)return toast('ID não encontrado neste navegador.');u.nitroUntil=0;save();draw();toast('Nitro removido.')}}}
// configurações do servidor (cargos, membros, entrada/saída)
let stab='geral';
function rform(rid){const s=srv(),r=rid==='all'?{n:'@todos',color:'#99aab5',perms:s.everyone}:s.roles.find(x=>x.id===rid)||{id:'r'+Date.now(),n:'Novo cargo',color:'#3ba55d',perms:{},_new:1};
 modal('<h1>'+(r._new?'Criar cargo':'Editar cargo')+'</h1>'+(rid==='all'?'':'<label>Nome</label><input id="rn1" value="'+esc(r.n)+'"><label>Cor</label><input type="color" id="rc1" value="'+r.color+'">')+'<label>Permissões</label>'+PERMS.map(p=>'<label style="text-transform:none;font-size:14px;color:var(--tx);display:flex;gap:8px;margin:6px 0"><input type="checkbox" style="width:auto" data-p="'+p[0]+'"'+(r.perms[p[0]]?' checked':'')+'>'+p[1]+'</label>').join('')+'<div class="row"><button id="rs">Salvar</button><button class="g" id="rx">Voltar</button></div>');
 $('#rx').onclick=()=>sset('cargos');$('#rs').onclick=()=>{const pm={};$('#mc').querySelectorAll('[data-p]').forEach(c=>{if(c.checked)pm[c.dataset.p]=1});
  if(rid==='all')s.everyone=pm;else{r.perms=pm;r.n=$('#rn1').value.trim()||r.n;r.color=$('#rc1').value;delete r._new;if(!s.roles.includes(r))s.roles.push(r)}save();draw();sset('cargos')}}
function sset(t){const s=ens(srv());stab=t||stab;const T=[['geral','Geral'],['canais','Canais'],['cargos','Cargos'],['membros','Membros'],['entrada','Entrada/Saída']];
 let h='<h1>'+esc(s.name)+'</h1><div class="row" style="margin:0 0 6px">'+T.map(x=>'<button class="'+(x[0]===stab?'':'g')+'" data-t="'+x[0]+'">'+x[1]+'</button>').join('')+'</div>';
 const lock=p=>can(p,s)?0:(h+='<p class="sub">🔒 Você não tem permissão para isso.</p>',1),tx=s.chs.filter(c=>c.t==='t');
 if(stab==='geral'&&!lock('manage')){h+='<label>Nome</label><input id="rn" value="'+esc(s.name)+'"><label>Ícone</label><input id="ri" maxlength="2" value="'+esc(s.icon)+'"><div class="row"><button class="g" id="si1">🖼 Ícone do servidor</button><button class="g" id="sb1">🎨 Banner do servidor</button></div><div class="row"><button id="sv">Salvar</button>'+(s.id!=='main'&&(s.owner===me.id||isOwner())?'<button class="r" id="dl">Apagar servidor</button>':'')+'</div>'}
 if(stab==='canais'&&!lock('chan')){h+=s.chs.map(c=>'<div class="box">'+(c.t==='v'?'🔊 ':'# ')+esc(c.n)+' <button class="r" style="float:right;padding:3px 10px" data-d="'+c.id+'">×</button></div>').join('')+'<label>Novo canal</label><input id="cn2" placeholder="nome-do-canal"><div class="row"><button class="g" id="ac">+ Texto</button><button class="g" id="av">+ Voz</button></div>'}
 if(stab==='cargos'&&!lock('roles')){h+=s.roles.map((r,i)=>'<div class="box"><b style="color:'+r.color+'">● '+esc(r.n)+'</b><div class="row">'+(i?'<button class="g" data-ru="'+r.id+'">↑</button>':'')+'<button class="g" data-re="'+r.id+'">Editar</button>'+(r.id==='r_dono'?'':'<button class="r" data-rd="'+r.id+'">Apagar</button>')+'</div></div>').join('')+'<div class="box"><b>@todos</b> (permissões padrão)<div class="row"><button class="g" data-re="all">Editar</button></div></div><div class="row"><button id="rnew">+ Criar cargo</button></div>'}
 if(stab==='membros'){h+=membersOf(s).map(u=>{const has=rolesOf(s,u.id).map(r=>r.id);return'<div class="box"><b>'+esc(u.name)+'</b> <span class="t2">'+u.id+'</span><div class="row">'+(can('roles',s)?s.roles.filter(r=>r.id!=='r_dono'||isOwner()).map(r=>'<button class="'+(has.includes(r.id)?'':'g')+'" style="padding:4px 10px;'+(has.includes(r.id)?'background:'+r.color:'')+'" data-mr="'+u.id+'|'+r.id+'">'+esc(r.n)+'</button>').join(''):'')+(u.id!==OWNER_ID&&u.id!==me.id?(can('kick',s)?'<button class="g" data-k="'+u.id+'">Expulsar</button>':'')+(can('ban',s)?'<button class="r" data-b="'+u.id+'">Banir</button>':''):'')+'</div></div>'}).join('')}
 if(stab==='entrada'&&!lock('manage')){const c=s.cfg,op=k=>tx.map(x=>'<option value="'+x.id+'"'+(c[k].ch===x.id?' selected':'')+'>#'+esc(x.n)+'</option>').join('');
  h+=['join','leave'].map(k=>'<div class="box"><b>'+(k==='join'?'🟢 Entrada':'🔴 Saída')+'</b><label style="text-transform:none;display:flex;gap:8px;font-size:14px;color:var(--tx)"><input type="checkbox" style="width:auto" id="o'+k+'"'+(c[k].on?' checked':'')+'>Enviar mensagem</label><label>Canal</label><select id="c'+k+'">'+op(k)+'</select><label>Mensagem ({user} = nome)</label><input id="m'+k+'" value="'+esc(c[k].msg)+'"></div>').join('')+'<div class="row"><button id="se">Salvar</button></div>'}
 modal(h+'<div class="row"><button class="g" id="cl">Fechar</button></div>');
 $('#mc').onclick=e=>{const b=e.target.closest('button');if(!b)return;const d=b.dataset,id=b.id,ch=()=>{save();draw();sset()};
  if(d.t)return sset(d.t);if(id==='cl')return close();
  if(id==='si1')return pickS('icoImg');if(id==='sb1')return pickS('banner');if(id==='sv'){s.name=$('#rn').value.trim()||s.name;s.icon=$('#ri').value||s.icon;return ch()}if(id==='dl'){close();return delSrv(s.id,0)}
  if(id==='ac'||id==='av'){const n=$('#cn2').value.trim().toLowerCase().replace(/\s+/g,'-');if(!n)return;const c={id:'c'+Date.now(),n,t:id==='ac'?'t':'v'};s.chs.push(c);s.msgs[c.id]=[];return ch()}
  if(d.d){const c=s.chs.find(x=>x.id===d.d);if(c.t==='t'&&tx.length<2)return toast('Mantenha ao menos um canal de texto.');s.chs=s.chs.filter(x=>x!==c);if(cur.c===c.id)cur.c=s.chs.find(x=>x.t==='t').id;return ch()}
  if(id==='rnew')return rform('new');if(d.re)return rform(d.re);
  if(d.rd){s.roles=s.roles.filter(r=>r.id!==d.rd);Object.values(s.mroles).forEach(a=>{const i=a.indexOf(d.rd);if(i>=0)a.splice(i,1)});return ch()}
  if(d.ru){const i=s.roles.findIndex(r=>r.id===d.ru);if(i>0)[s.roles[i-1],s.roles[i]]=[s.roles[i],s.roles[i-1]];return ch()}
  if(d.mr){const[u,r]=d.mr.split('|'),a=s.mroles[u]=s.mroles[u]||[],i=a.indexOf(r);if(i>=0)a.splice(i,1);else a.push(r);return ch()}
  if(d.k||d.b){const uid=d.k||d.b,u=findU(uid);(d.b?s.bans:s.out).push(uid);delete s.mroles[uid];if(u)post(s,'leave',u.name);return ch()}
  if(id==='se'){['join','leave'].forEach(k=>{s.cfg[k]={on:$('#o'+k).checked?1:0,ch:$('#c'+k).value,msg:$('#m'+k).value||s.cfg[k].msg}});save();toast('Entrada/saída salvas.')}}}
$('#sh').onclick=()=>{if(cur.s!=='dm')sset('geral')};
// ---- v5: amigos, DM, convites, avatar/banner de servidor
let pendInv=null;try{if(/^#convite-/.test(location.hash))pendInv=location.hash.slice(9)}catch(e){}
const cp=t=>{try{navigator.clipboard.writeText(t).then(()=>toast('Copiado!'),()=>toast('Selecione e copie o texto.'))}catch(e){toast('Selecione e copie o texto.')}};
const dmKey=id=>[me.id,id].sort().join('_');
const dmMsgs=()=>cur.c==='bot'?me.dm:(db.dm[dmKey(cur.c)]=db.dm[dmKey(cur.c)]||[]);
function dmWel(){const t=cur.c==='bot'?{name:'Brascord Bot'}:findU(cur.c)||{name:'?'};return'<div class="wel"><div class="av" style="width:80px;height:80px;font-size:34px;'+(cur.c==='bot'?'background:var(--gr)':avSt(t.name))+'">'+avTx(t.name)+'</div><h2>'+esc(t.name)+'</h2><p>Este é o início da sua conversa com <b>'+esc(t.name)+'</b>.</p></div>'}
function addFriend(q){q=(q||'').trim();if(!q)return;const u=/^\d{10,22}$/.test(q)?findU(q):db.users[q.toLowerCase()];
 if(!u)return toast('Usuário não encontrado neste navegador.');if(u.id===me.id)return toast('Você não pode adicionar a si mesmo.');if(db.gbans[u.id])return toast('Esse usuário está banido.');
 me.friends=me.friends||[];u.friends=u.friends||[];if(me.friends.includes(u.id))return toast('Vocês já são amigos.');
 me.friends.push(u.id);u.friends.push(me.id);u.dm.push({u:'Brascord Bot',x:'👥 '+me.name+' adicionou você como amigo!',tm:nowT()});save();toast(u.name+' adicionado aos amigos!');draw()}
function rmFriend(id){me.friends=(me.friends||[]).filter(x=>x!==id);const u=findU(id);if(u)u.friends=(u.friends||[]).filter(x=>x!==me.id);if(cur.s==='dm'&&cur.c===id)cur.c='friends';save();draw();toast('Amizade removida.')}
function friendsView(){$('#in').style.display='none';const fr=(me.friends||[]).map(findU).filter(Boolean);
 $('#msgs').innerHTML='<div class="wel"><h2>Amigos</h2><label>Adicionar amigo</label><div class="row" style="margin:0"><input id="fq" placeholder="ID ou nome de usuário" style="flex:1;min-width:160px"><button id="fa">➕ Adicionar</button></div><div class="cat" style="padding-left:0">Todos os amigos — '+fr.length+'</div>'+(fr.map(u=>'<div class="mr pf" data-u="'+esc(u.name)+'"><div class="av" style="'+avSt(u.name)+'">'+avTx(u.name)+'<i class="dot"></i></div><span style="flex:1">'+esc(u.name)+'</span><button class="ib" data-msg="'+u.id+'" title="Mensagem">💬</button></div>').join('')||'<p class="sub" style="text-align:left">Você ainda não tem amigos. Adicione pelo ID ou nome de usuário!</p>')+'</div>';
 $('#fa').onclick=()=>addFriend($('#fq').value)}
function dmSide(){const fr=(me.friends||[]).map(findU).filter(Boolean),row=(id,n,x)=>'<div class="ch '+(cur.c===id?'on':'')+'" data-c="'+id+'"><div class="av" style="width:32px;height:32px;font-size:14px;'+(id==='bot'?'background:var(--gr)':avSt(n))+'">'+avTx(n)+'</div><span>'+esc(n)+'</span>'+x+'</div>';
 $('#sn').textContent='DM';$('#sa').textContent='';
 $('#chs').innerHTML='<div class="ch '+(cur.c==='friends'?'on':'')+'" data-c="friends">👥 Amigos</div><div class="ch" id="bn">💎 Nitro</div><div class="ch" id="bi">📲 Instalar app</div><div class="cat">Mensagens diretas</div>'+row('bot','Brascord Bot','<span class="tag">BOT</span>')+fr.map(u=>row(u.id,u.name,'')).join('');
 $('#chs').querySelectorAll('.ch').forEach(e=>e.onclick=()=>{if(e.id==='bn')return nitro();if(e.id==='bi')return instalar();cur.c=e.dataset.c;$('#app').classList.remove('open');draw()});
 const f=cur.c==='friends',t=f?null:cur.c==='bot'?{name:'Brascord Bot'}:findU(cur.c);
 $('#tic').textContent=f?'👥':'@';$('#cn').textContent=f?'Amigos':(t?t.name:'DM');$('#tpc').textContent='';$('#mi').placeholder='Enviar mensagem para @'+(t?t.name:'')}
$('#mi').onkeydown=e=>{if(e.key!=='Enter'||!e.target.value.trim())return;if(cur.s!=='dm'&&!can('msg'))return toast('Você não tem permissão para enviar mensagens.');
 const m={u:me.name,x:e.target.value.trim(),tm:nowT()};e.target.value='';
 if(cur.s==='dm'){dmMsgs().push(m);if(cur.c==='bot')setTimeout(()=>{me.dm.push({u:'Brascord Bot',x:'Sou só um bot de boas-vindas 🤖',tm:nowT()});save();if(cur.s==='dm'&&cur.c==='bot')msgs()},700)}else srv().msgs[cur.c].push(m);save();msgs()};
function profile(n){profile0(n);const u=U(n);if(!u||n===me.name||!$('#mc .ban'))return;const fr=(me.friends||[]).includes(u.id),ban=$('#mc .ban');
 ban.style.position='relative';ban.insertAdjacentHTML('beforeend','<button id="dots" style="position:absolute;right:10px;top:10px;background:#000a;padding:2px 12px;font-size:22px;line-height:1.2">⋯</button><div id="dm1" class="box" style="display:none;position:absolute;right:10px;top:48px;z-index:3;margin:0;min-width:190px;box-shadow:0 4px 16px #000a"><div class="mr" id="d1">📋 Copiar ID</div>'+(fr?'<div class="mr" id="d2" style="color:#fa777c">🚫 Remover amizade</div>':'')+'</div>');
 $('#dots').onclick=e=>{e.stopPropagation();const m=$('#dm1');m.style.display=m.style.display==='none'?'block':'none'};
 $('#d1').onclick=()=>cp(u.id);if($('#d2'))$('#d2').onclick=()=>{rmFriend(u.id);profile(n)};
 $('#cl').parentNode.insertAdjacentHTML('afterbegin',fr?'<button id="fm">💬 Mensagem</button>':'<button id="fa2">➕ Adicionar amigo</button>');
 if($('#fm'))$('#fm').onclick=()=>{close();cur={s:'dm',c:u.id};draw()};if($('#fa2'))$('#fa2').onclick=()=>{addFriend(u.id);profile(n)}}
document.addEventListener('click',e=>{const b=e.target.closest('[data-msg],[data-inv]');if(!b)return;e.stopPropagation();if(b.dataset.msg){cur={s:'dm',c:b.dataset.msg};draw()}else joinInv(b.dataset.inv)},true);
// convites
function joinInv(t){const m=String(t||'').match(/([a-z0-9]{6,12})\s*$/i),c=m&&m[1].toLowerCase();const s=c&&[db.main].concat(Object.values(db.srvs||{})).find(v=>v&&v.inv===c);
 if(!s)return toast('Convite inválido ou servidor não encontrado neste navegador.');if(s.bans.includes(me.id))return toast('Você foi banido desse servidor.');
 if(!me.servers.includes(s)){me.servers.push(s);if(s.id!=='main'&&!s.members.includes(me.id)){s.members.push(me.id);post(s,'join',me.name)}}
 save();close();cur={s:s.id,c:s.chs.find(x=>x.t==='t').id};draw()}
function invModal(){const s=ens(srv()),link=location.href.split('#')[0]+'#convite-'+s.inv,fr=(me.friends||[]).map(findU).filter(Boolean);
 modal('<h1>Convidar para '+esc(s.name)+'</h1><label>Link do convite</label><input id="il" readonly value="'+link+'"><div class="row"><button id="ic1">Copiar link</button><button class="g" id="is">Compartilhar</button><button class="g" id="iw">WhatsApp</button></div><label>Código</label><div class="box" style="font-family:monospace;user-select:all">'+s.inv+'</div><label>Enviar na DM</label>'+(fr.map(u=>'<div class="box"><b>'+esc(u.name)+'</b><div class="row"><button class="g" data-sd="'+u.id+'">Enviar convite</button></div></div>').join('')||'<p class="sub">Adicione amigos para enviar por DM.</p>')+(can('manage',s)?'<div class="row"><button class="g" id="ig">Gerar novo código</button></div>':'')+'<div class="row"><button class="g" id="cl">Fechar</button></div>');
 $('#mc').onclick=e=>{const b=e.target.closest('button');if(!b)return;const txt='Entre no '+s.name+' no Brascord: '+link;
  if(b.id==='cl')return close();if(b.id==='ic1')return cp(link);
  if(b.id==='is'){try{navigator.share({title:'Brascord',text:'Entre no '+s.name,url:link}).catch(()=>{})}catch(x){cp(link)}return}
  if(b.id==='iw')return window.open('https://wa.me/?text='+encodeURIComponent(txt),'_blank');
  if(b.id==='ig'){s.inv=Math.random().toString(36).slice(2,10).padEnd(8,'x');save();return invModal()}
  if(b.dataset.sd){const k=dmKey(b.dataset.sd);(db.dm[k]=db.dm[k]||[]).push({u:me.name,x:'Te convidei para um servidor!',tm:nowT(),inv:s.inv,sn:s.name});save();toast('Convite enviado na DM!')}}}
$('#bmem').insertAdjacentHTML('beforebegin','<button class="ib" id="binv" title="Convidar" style="font-size:14px;font-weight:600;color:#3ddc84">➕ Convidar</button>');$('#binv').onclick=invModal;
// avatar/banner do servidor
function pickS(k){const i=document.createElement('input');i.type='file';i.accept='image/*';i.onchange=()=>{const f=i.files[0];if(!f)return;const im=new Image();im.onload=()=>{const[w,h]=k==='icoImg'?[256,256]:[600,200],c=document.createElement('canvas');c.width=w;c.height=h;const x=c.getContext('2d'),r=Math.max(w/im.width,h/im.height);x.drawImage(im,(w-im.width*r)/2,(h-im.height*r)/2,im.width*r,im.height*r);srv()[k]=c.toDataURL('image/jpeg',.85);save();draw();sset('geral')};im.src=URL.createObjectURL(f)};i.click()}
function extra(){const dm=cur.s==='dm';$('#binv').style.display=dm?'none':'';
 me.servers.forEach(v=>{const e=document.querySelector('.rw[data-s="'+v.id+'"] .si');if(e&&v.icoImg){e.style.background='url('+v.icoImg+') center/cover';e.textContent=''}});
 const sh=$('#sh');if(dm){dmSide();sh.style.cssText=''}else{const v=srv();sh.style.cssText=v.banner?'height:96px;align-items:flex-end;background:linear-gradient(#0000,#000a),url('+v.banner+') center/cover;text-shadow:0 1px 3px #000':''}
 if(pendInv){const c=pendInv;pendInv=null;joinInv(c)}}
{const d0=draw;draw=function(){d0();extra()}}

// ---- Pix
const PIX_KEY='04603bba-a438-4bf4-a320-b835b4674539';
function crc16(t){let c=0xFFFF;for(let i=0;i<t.length;i++){c^=t.charCodeAt(i)<<8;for(let j=0;j<8;j++)c=c&0x8000?((c<<1)^0x1021)&0xFFFF:(c<<1)&0xFFFF}return c.toString(16).toUpperCase().padStart(4,'0')}
const tlv=(i,v)=>i+String(v.length).padStart(2,'0')+v;
function pixCode(val){const p=tlv('00','01')+tlv('01','11')+tlv('26',tlv('00','br.gov.bcb.pix')+tlv('01',PIX_KEY))+tlv('52','0000')+tlv('53','986')+tlv('54',val.toFixed(2))+tlv('58','BR')+tlv('59','BRASCORD')+tlv('60','BRASIL')+tlv('62',tlv('05','***'))+'6304';return p+crc16(p)}
function pixModal(){const code=pixCode(PRICE),pend=(db.pix||[]).some(x=>x.uid===me.id);
 modal('<h1>💎 Pagar Nitro com Pix</h1><div class="nit"><b style="font-size:20px">R$ '+PRICE+',00</b> · 30 dias</div><div id="qr" style="background:#fff;padding:10px;border-radius:8px;display:inline-block"></div><label>Pix Copia e Cola</label><div class="box" style="font-family:monospace;font-size:11px;word-break:break-all;user-select:all">'+code+'</div><div class="row"><button id="pc">Copiar código</button><button class="g" id="pk">Copiar chave Pix</button></div><label>Chave Pix</label><div class="box" style="font-family:monospace;font-size:12px;user-select:all;word-break:break-all">'+PIX_KEY+'</div><p class="sub" style="font-size:13px">Depois de pagar, toque em “Já paguei”. O Dono confirma e seu Nitro é ativado.</p><div class="row"><button class="y" id="pd1">'+(pend?'Pagamento em análise…':'✅ Já paguei')+'</button><button class="g" id="cl">Fechar</button></div>');
 try{new QRCode($('#qr'),{text:code,width:190,height:190,correctLevel:QRCode.CorrectLevel.M})}catch(e){$('#qr').remove()}
 $('#cl').onclick=close;$('#pc').onclick=()=>cp(code);$('#pk').onclick=()=>cp(PIX_KEY);
 $('#pd1').onclick=()=>{if(pend)return;(db.pix=db.pix||[]).push({uid:me.id,name:me.name,at:Date.now()});me.dm.push({u:'Brascord Bot',x:'⏳ Recebi seu aviso de pagamento Pix de R$ '+PRICE+',00. O Dono vai confirmar e ativar seu Nitro.',tm:nowT()});save();toast('Aviso enviado ao Dono!');close();draw()}}
document.addEventListener('click',e=>{if(e.target.closest('#mx'))$('#app').classList.remove('mm')});

// ---- Instalar (PWA)
let dip=null;addEventListener('beforeinstallprompt',e=>{e.preventDefault();dip=e});
function mkIcon(){const c=document.createElement('canvas');c.width=c.height=192;const x=c.getContext('2d');x.fillStyle='#009c3b';x.fillRect(0,0,192,192);x.fillStyle='#ffdf00';x.beginPath();x.moveTo(96,18);x.lineTo(176,96);x.lineTo(96,174);x.lineTo(16,96);x.closePath();x.fill();x.fillStyle='#002776';x.beginPath();x.arc(96,96,44,0,7);x.fill();x.fillStyle='#fff';x.font='bold 54px system-ui';x.textAlign='center';x.textBaseline='middle';x.fillText('B',96,98);return c.toDataURL('image/png')}
try{const ic=mkIcon();['apple-touch-icon','icon'].forEach(r=>{const l=document.createElement('link');l.rel=r;l.href=ic;document.head.appendChild(l)});
 const mf={name:'Brascord',short_name:'Brascord',start_url:location.href.split('#')[0],display:'standalone',background_color:'#1e1f22',theme_color:'#009c3b',icons:[{src:ic,sizes:'192x192',type:'image/png'}]};
 const l=document.createElement('link');l.rel='manifest';l.href=URL.createObjectURL(new Blob([JSON.stringify(mf)],{type:'application/manifest+json'}));document.head.appendChild(l)}catch(e){}
function instalar(){if(dip){dip.prompt();dip=null;return}modal('<h1>📲 Instalar o Brascord</h1><div class="box"><b>iPhone (Safari)</b><br>Toque em Compartilhar ⬆️ e depois em “Adicionar à Tela de Início”.</div><div class="box"><b>Android (Chrome)</b><br>Toque no menu ⋮ e depois em “Instalar app” ou “Adicionar à tela inicial”.</div><div class="box"><b>Computador (Chrome/Edge)</b><br>Clique no ícone de instalar na barra de endereço, ou no menu ⋮ e “Instalar Brascord”.</div><p class="sub" style="font-size:13px">Abra o link do Brascord direto no navegador (não dentro de outro app) para a opção aparecer.</p><div class="row"><button class="g" id="cl">Fechar</button></div>');$('#cl').onclick=close}
$('#inst').onclick=instalar;



// ---- v3: IDs, perfil, cargo de Dono, call com microfone real
const OWNER_ID='179657869545248320';
const genId=()=>String(Date.now())+String(Math.floor(Math.random()*1e5)).padStart(5,'0');
const isOwner=()=>!!OWNER_ID&&me.id===OWNER_ID;
const U=n=>n===me.name?me:db.users[(n||'').toLowerCase()];
const avSt=n=>{const u=U(n);return u&&u.avatar?'background:url('+u.avatar+') center/cover':'background:'+col(n)};
const avTx=n=>{const u=U(n);return n==='Brascord Bot'?'🇧🇷':(u&&u.avatar?'':esc(n[0].toUpperCase()))};
BADGES.dono={i:'👑',n:'Dono'};
const toast=t=>{let e=$('#toast');if(!e){e=document.createElement('div');e.id='toast';document.body.appendChild(e)}e.textContent=t;e.style.display='block';clearTimeout(e._t);e._t=setTimeout(()=>e.style.display='none',5000)};window.alert=toast;
document.addEventListener('click',e=>{const p=e.target.closest('.pf');if(p&&p.dataset.u)profile(p.dataset.u)});
$('#me').onclick=()=>profile(me.name);
function pick(kind){const i=document.createElement('input');i.type='file';i.accept='image/*';i.onchange=()=>{const f=i.files[0];if(!f)return;const im=new Image();im.onload=()=>{const [w,h]=kind==='avatar'?[256,256]:[720,240],c=document.createElement('canvas');c.width=w;c.height=h;const x=c.getContext('2d'),r=Math.max(w/im.width,h/im.height);x.drawImage(im,(w-im.width*r)/2,(h-im.height*r)/2,im.width*r,im.height*r);me[kind]=c.toDataURL('image/jpeg',.85);save();draw();profile(me.name)};im.src=URL.createObjectURL(f)};i.click()}
function profileOld(n){const m=n===me.name,bot=n==='Brascord Bot',nt=m&&nitroOn(),c1=nt&&me.color||'#009c3b',c2=nt&&me.color2||'#002776';
 const ban=m&&me.banner?'background:url('+me.banner+') center/cover':'background:linear-gradient(120deg,'+c1+','+c2+')';
 const bd=m?me.badges.concat(isOwner()?['dono']:[]):[];
 let h='<div class="ban" style="'+ban+'"></div><div class="av pav" style="'+avSt(n)+'">'+avTx(n)+'<i class="dot" style="width:22px;height:22px"></i></div><h1 style="text-align:left;margin:0;'+(nt?'color:'+c1:'')+'">'+esc(n)+(bot?' <span class="tag">BOT ✓</span>':'')+'</h1><div class="t2">'+(m?'Membro desde '+new Date(me.created).toLocaleDateString('pt-BR'):'Bot oficial do Brascord')+'</div>';
 if(m&&nt&&me.bio)h+='<div class="box">'+esc(me.bio)+'</div>';
 h+='<div class="box"><b>ID DO USUÁRIO</b><div style="user-select:all;font-family:monospace;margin-top:4px;word-break:break-all">'+(bot?'000000000000000001':m?me.id:'—')+'</div>'+(m?'<div class="row"><button class="g" id="cp">Copiar ID</button></div>':'')+'</div>';
 h+='<div class="box"><b>CARGOS</b><div style="margin-top:6px">'+(bot?'🤖 Bot oficial':(isOwner()&&m?'👑 Dono · ':'')+'🙂 Membro')+'</div></div>';
 if(bd.length)h+='<div class="box"><b>INSÍGNIAS</b><div class="bg">'+bd.map(b=>BADGES[b]?'<div><i>'+BADGES[b].i+'</i>'+BADGES[b].n+'</div>':'').join('')+'</div></div>';
 if(m){h+='<div class="row"><button class="g" id="pa">🖼 Trocar avatar</button><button class="g" id="pb">🎨 Trocar banner</button></div>';
  h+=nt?'<div class="box"><b>💎 PERSONALIZAÇÃO NITRO</b><label>Cor do perfil</label><input type="color" id="k1" value="'+c1+'"><label>Segunda cor (gradiente)</label><input type="color" id="k2" value="'+c2+'"><label>Biografia</label><input id="bio" maxlength="120" value="'+esc(me.bio||'')+'"><div class="row"><button id="sc">Salvar</button></div></div>':'<div class="box">🔒 Cor do perfil, gradiente e biografia são exclusivos do Nitro.<div class="row"><button class="y" id="nt">💎 Ver Nitro</button></div></div>';
  h+='<div class="row"><button class="g" id="cl">Fechar</button><button class="r" id="lo">Sair da conta</button></div>'}
 else h+='<div class="row"><button class="g" id="cl">Fechar</button></div>';
 modal(h);$('#cl').onclick=close;
 if(m){$('#pa').onclick=()=>pick('avatar');$('#pb').onclick=()=>pick('banner');$('#lo').onclick=()=>location.reload();
  $('#cp').onclick=()=>{try{navigator.clipboard.writeText(me.id).then(()=>toast('ID copiado!'),()=>toast('Toque e segure o número para copiar.'))}catch(e){toast('Toque e segure o número para copiar.')}};
  if($('#nt'))$('#nt').onclick=nitro;if($('#sc'))$('#sc').onclick=()=>{me.color=$('#k1').value;me.color2=$('#k2').value;me.bio=$('#bio').value.trim();save();draw();profile(me.name)}}}
function membersOld(){const row=(n,x)=>'<div class="mr pf" data-u="'+esc(n)+'"><div class="av" style="'+avSt(n)+'">'+avTx(n)+'<i class="dot"></i></div><span>'+esc(n)+'</span>'+x+'</div>';
 $('#mem').innerHTML='<div class="cat">Online — 2</div>'+row('Brascord Bot','<span class="tag">BOT ✓</span>')+row(me.name,(isOwner()?'<span class="tag" style="background:#c99a00">👑 DONO</span>':'')+(nitroOn()?' 💎':''))}

// call: microfone/câmera/tela reais
let micS=null,camS=null,an=null,actx=null,loop=null,lvT=null;
async function startMic(){try{micS=await navigator.mediaDevices.getUserMedia({audio:{echoCancellation:true,noiseSuppression:true}});
 actx=new (window.AudioContext||window.webkitAudioContext)();an=actx.createAnalyser();an.fftSize=256;actx.createMediaStreamSource(micS).connect(an);
 const d=new Uint8Array(an.fftSize);lvT=setInterval(()=>{an.getByteTimeDomainData(d);let v=0;d.forEach(x=>{v=Math.max(v,Math.abs(x-128))});v/=128;const t=$('#mt'),b=$('#lvb');if(t)t.classList.toggle('sp',v>.06&&!muted&&!deaf);if(b)b.style.width=Math.min(100,v*220)+'%'},100);setMic();draw()}
 catch(e){toast('Não consegui acessar o microfone. Permita o acesso no navegador ou abra o link direto numa aba.')}}
function setMic(){if(micS)micS.getAudioTracks().forEach(t=>t.enabled=!muted&&!deaf);if(loop)loop.gain.value=(muted||deaf)?0:1}
function stopMic(){clearInterval(lvT);[micS,camS].forEach(s=>s&&s.getTracks().forEach(t=>t.stop()));micS=camS=loop=null;if(actx)actx.close().catch(()=>{});actx=null}
function testMic(){if(!micS)return toast('Microfone indisponível.');if(loop){loop.disconnect();loop=null;toast('Teste desligado');return draw()}loop=actx.createGain();actx.createMediaStreamSource(micS).connect(loop);loop.connect(actx.destination);toast('Você está se ouvindo. Use fones para evitar eco!');draw()}
async function cam(){if(camS){camS.getTracks().forEach(t=>t.stop());camS=null;return draw()}try{camS=await navigator.mediaDevices.getUserMedia({video:true});draw()}catch(e){toast('Não consegui acessar a câmera.')}}
function leave(){call=null;endShare();stopMic();cur.c=srv().chs.find(c=>c.t==='t').id;draw()}
$('#vx').onclick=()=>{call=null;endShare();stopMic();draw()};
function stg(){
 $('#tiles').innerHTML=(stream?'<div class="tile big" id="sv"></div>':'')+'<div class="tile" id="mt">'+(camS?'<div id="cv" style="width:100%;height:100%"></div>':'<div class="av pf" data-u="'+esc(me.name)+'" style="'+avSt(me.name)+'">'+avTx(me.name)+'</div>')+'<small>'+esc(me.name)+(muted?' 🔇':'')+'</small></div><div class="tile"><div class="av pf" data-u="Brascord Bot" style="background:var(--gr)">🇧🇷</div><small>Brascord Bot</small></div>';
 const at=(id,s)=>{const e=$(id);if(e&&s){const v=document.createElement('video');v.autoplay=v.muted=v.playsInline=true;v.srcObject=s;e.appendChild(v)}};at('#sv',stream);at('#cv',camS);
 $('#bar').innerHTML='<button id="s1" class="'+(muted?'off':'')+'" title="Microfone">'+ic('m',22)+'</button><button id="s2" class="'+(deaf?'off':'')+'" title="Ensurdecer">'+ic('d',22)+'</button><button id="s5" class="'+(camS?'live':'')+'" title="Câmera">'+ic('v',22)+'</button><button id="s3" class="'+(stream?'live':'')+'" title="Transmitir tela">'+ic('x',22)+'</button><button id="s6" class="'+(loop?'live':'')+'" title="Ouvir meu microfone">🔊</button><button id="s4" class="lv" title="Sair">'+ic('o',22)+'</button><div style="flex-basis:100%;text-align:center"><div style="display:inline-block;width:160px;height:6px;background:#333;border-radius:3px;overflow:hidden"><i id="lvb" style="display:block;height:100%;width:0;background:#23a55a"></i></div><div class="t2" style="margin-top:6px">Microfone '+(micS?'ativo':'desligado')+' · modo teste: só você se ouve. Call entre pessoas precisa de servidor.</div></div>';
 $('#s1').onclick=tm;$('#s2').onclick=td;$('#s3').onclick=share;$('#s4').onclick=leave;$('#s5').onclick=cam;$('#s6').onclick=testMic}
</script></body></html>
